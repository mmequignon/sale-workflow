# Technical Documentation — `pricelist_cache`

## Purpose

Standard Odoo pricelist price computation (`_compute_price_rule`) is evaluated at query time for each product. On large catalogs with complex pricelist hierarchies, this can take several minutes. This module eliminates that cost by **pre-computing and storing** all `(pricelist, product) → price` pairs in a dedicated flat table, making full catalog retrieval for a given customer a simple indexed SQL `SELECT` — typically in milliseconds.

---

## How Price Computation Scales

The key insight behind this module's performance is **inheritance-aware computation**.

In a typical pricelist setup, most pricelists are *child* pricelists: they reference a parent and only override prices for a small subset of products via explicit pricelist items. For any product that has no item on a child pricelist, the price is inherited from the parent — so there is nothing to recompute. The cache respects this: when updating a child pricelist, only products with explicit variant-level items are recomputed; everything else is served from the parent's cache at read time (see `get_cached_prices_for_pricelist`).

This is what makes it possible to populate the full price matrix — e.g. 20,000 products × 3,000 pricelists — in approximately 30 minutes, despite standard Odoo taking ~10 minutes to compute prices for a single pricelist from scratch. The vast majority of `(pricelist, product)` pairs simply don't require computation: their price is already covered by an ancestor in the pricelist tree.

Root pricelists are the exception — they have no parent to fall back on, so their entire product set must be computed. Factor pricelists also require a full recompute across all products: although they do inherit prices from a parent, they apply a discount or surcharge on top, meaning every price is different from the parent's and cannot be reused from the parent's cache. Both types are therefore treated as *global* pricelists and each gets its own dedicated job.

---

## Data Model

### `product.pricelist.cache`

The central table. Each row represents a single computed price:

| Field | Type | Description |
|---|---|---|
| `pricelist_id` | Many2one | The pricelist (indexed, cascade delete) |
| `product_id` | Many2one | The product variant (indexed) |
| `price` | Float | The computed price for qty=1, today's date |

Prices are written using raw SQL (`psycopg2.sql`) rather than the ORM, to avoid the overhead of individual `INSERT`/`UPDATE` calls at scale.

### Fields added to `product.pricelist`

| Field | Description |
|---|---|
| `parent_pricelist_ids` | Computed M2M: parent pricelists referenced via global items |
| `is_pricelist_cache_computed` | Boolean flag set to `True` once the cache has been populated |
| `is_pricelist_cache_available` | Computed: `True` if the pricelist **and all its parents** are fully cached |

### Fields added to `product.pricelist.item`

| Field | Description |
|---|---|
| `pricelist_cache_update_skipped` | Set to `True` when a cache update is deferred (date-range items) |

### Fields added to `res.partner`

| Field | Description |
|---|---|
| `is_pricelist_cache_available` | Related to the partner's pricelist `is_pricelist_cache_available` |
| `pricelist_cache_product_filter_id` | An `ir.filters` record scoping which products appear in the partner's price view |

---

## Pricelist Hierarchy Concepts

The module distinguishes three pricelist types, which affect how cache updates are scoped:

- **Root pricelist**: has no item referencing another pricelist. All products must be updated when it changes.
- **Factor pricelist**: references a parent pricelist globally, and applies a `price_discount` or `price_surcharge` on top. All products must be recomputed since every price differs from the parent.
- **Child pricelist**: references a parent but only overrides specific product variants. Only those products need updating; the rest fall through to the parent pricelist's cache at read time.

The parent tree is resolved recursively via a CTE SQL query (`_get_parent_list_tree`).

---

## Cache Update Triggers

| Event | Trigger location | Behaviour |
|---|---|---|
| New **product variant** created | `product_product.py::create` | Async job: cache for global/root pricelists only (see note below) |
| New **pricelist** created | `product_pricelist.py::create` | Async job: full cache for that pricelist |
| **Pricelist item** created | `product_pricelist_item.py::create` | Async job: cache for the affected product/pricelist pair (skipped if date-range) |
| **Daily cron** | `cron_reset_pricelist_cache` | Truncates the table, resets the sequence, rebuilds from scratch |

> **Why only global/root pricelists on product creation?** A brand-new product cannot yet have explicit variant-level items on any child pricelist — those only exist once someone manually creates them. Therefore, child pricelists have nothing to recompute: they will simply fall through to the parent's cache at read time. Only root and factor pricelists cover all products unconditionally, so they are the only ones that need updating immediately. When a pricelist item is later added for the new product on a child pricelist, the `product_pricelist_item.py::create` trigger handles that update.

> **Note on the cron:** The cron is installed as **inactive** by default. It must be manually activated. The default scheduled time is 01:00 the following day.

### Date-range item handling

If any item in the pricelist item tree for a given product has a `date_start` or `date_end`, the update is **skipped** and `pricelist_cache_update_skipped` is set to `True` on the item. These skipped entries are caught lazily in `get_cached_prices_for_pricelist` and also cleaned up by the daily cron.

---

## Async Job Architecture

All cache writes are dispatched as `queue_job` background jobs via `.with_delay()`. A dedicated channel `pricelist_cache` is registered (child of `root`) so throughput can be tuned independently.

The `create_full_cache` method batches jobs intelligently:

- Global/factor pricelists get **one job each** (they are expensive).
- Remaining pricelists are grouped **3 per job** to reduce job count.

---

## Key Methods

| Method | Location | Description |
|---|---|---|
| `update_product_pricelist_cache` | `PricelistCache` | Main entry point: computes and upserts prices for given products/pricelists |
| `get_cached_prices_for_pricelist` | `PricelistCache` | Reads cache, handles lazy updates for skipped items, walks parent pricelist tree recursively |
| `create_full_cache` | `PricelistCache` | Spawns jobs to populate the entire cache |
| `flush_pricelist_cache` | `PricelistCache` | `TRUNCATE` + sequence reset + flag reset |
| `cron_reset_pricelist_cache` | `PricelistCache` | Called by the cron: flush then full rebuild |
| `_get_product_prices` | `Pricelist` | Calls `_compute_price_rule` for qty=1, date=today |
| `_get_parent_pricelists` | `Pricelist` | Raw SQL: returns direct parent pricelists |
| `_get_global_pricelist_ids` | `Pricelist` | Returns root + factor pricelist IDs |

---

## Installation Notes

- Depends on: `partner_pricelist_search`, `product`, `sale`, `queue_job`.
- A `post_init_hook` (`set_default_partner_product_filter`) assigns the default product filter to all existing partners after install, because the XML filter record does not exist yet when the field default is first evaluated.
- After installation, **manually activate the cron** and trigger an initial `create_full_cache` (or use the provided wizard) before the cache is usable.

---

## Wizard

`product.pricelist.cache.wizard` allows developers/administrators to inspect cached prices interactively: select a partner (auto-fills pricelist), optionally a product, and the wizard displays matching cache records with a link to open them in a tree view.
