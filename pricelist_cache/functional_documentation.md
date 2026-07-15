# Functional Documentation — `pricelist_cache`

## Overview

This module pre-computes and stores all product prices for all pricelists, so that retrieving a complete price catalog for a given customer is near-instant. It is a critical component of the customer's shop: the shop displays prices served directly from this cache. **If the cache is outdated or unavailable, prices shown on the shop may be wrong or stale.**

---

## Impact on the shop

The customer's online shop (Shopinvader) relies on the prices stored in this cache. Every night at 01:00, the cache is fully rebuilt. If this nightly job fails or is delayed:

- Prices on the shop will reflect the **previous day's computation** until the cache is successfully rebuilt.
- Any pricelist changes made during the day (new items, new pricelists) **will** be reflected in near real-time via background jobs — but only for newly created items, not modifications to existing ones.

Monitoring the nightly cron and the job queue is therefore important.

---

## Where to find things in the UI

### Check cached prices for a customer
On any **partner form**, a **"Display Customer Prices"** button (💲 icon) opens a list of all cached prices for that customer's assigned pricelist, filtered by the partner's product filter.

### Check cached prices for a pricelist
On any **pricelist form**, a **"Display Pricelist Prices"** button opens the full list of cached prices for that pricelist.

### Inspect prices via the wizard
Go to **Sales → Configuration → Pricelist Cache**.

A wizard opens where you can:
- Select a **partner** (auto-fills the pricelist)
- Select a **pricelist** directly
- Optionally filter by a specific **product**

The wizard displays the matching cached prices inline, with an **Open** button to view the full list in a dedicated screen.

### REST API (module `pricelist_cache_rest`)
The companion module `pricelist_cache_rest` exposes an HTTP endpoint for **external services** that need to retrieve prices programmatically:

```
GET /pricelist/{partner_id}
```

Returns a JSON object mapping product IDs to their cached price for the given partner's pricelist:

```json
{
  "1234": 42.00,
  "5678": 17.50,
  ...
}
```

> **Note:** The Shopinvader shop accesses the cache directly via the ORM and does not use this endpoint.

### Scheduled task
Go to **Settings → Technical → Automation → Scheduled Actions** and search for **Reset pricelist cache**.

This is the nightly job that rebuilds the entire cache. It is **inactive by default** and must be manually activated after installation.

---

## Product filter per partner

Each partner has a **Pricelist Cache Product Filter** field (visible on the partner form, in the Sales tab). This controls which products are included when viewing that partner's cached prices via the **"Display Customer Prices"** button. By default, all products are included. It can be adjusted per partner to restrict the view to a relevant subset.

---

## When are prices updated?

Prices are computed every night at 01:00 and reflect pricelist rules as of that moment. **This is the authoritative price refresh** — it is the only time existing prices are recomputed.

During the day, the cache is partially kept up to date when new records are created (new product, new pricelist, new pricelist item). However, **modifications to existing pricelist items are intentionally not handled in real time.** On a catalog of this size, a single pricelist item change could potentially affect thousands of products across thousands of pricelists, which would flood the job queue. The nightly rebuild is the deliberate solution to this.

| Event | When is the cache updated? |
|---|---|
| Nightly cron runs | Full rebuild — all prices for all pricelists |
| New product created | Near real-time (background job) |
| New pricelist created | Near real-time (background job) |
| New pricelist item created | Near real-time (background job) |
| Existing pricelist item **modified** | **Next nightly rebuild only — by design** |
| Time-limited pricelist item becomes active/expired | **Next nightly rebuild only — by design** |

---

## Troubleshooting

### Prices on the shop look outdated
1. Check that the nightly cron (**Reset pricelist cache**) ran successfully and at the expected time: **Settings → Technical → Automation → Scheduled Actions**.
2. Check the job queue for failed jobs: **Settings → Technical → Queue Jobs**. Filter by channel `pricelist_cache` and look for jobs in error state.
3. If a full rebuild is needed: cancel all running or stuck jobs in the `pricelist_cache` channel, then go to **Settings → Technical → Automation → Scheduled Actions**, open **Reset pricelist cache** and click **Run Manually**. The rebuild will take approximately 30 minutes on large catalogs.

### Cache shows "computation in progress" / prices unavailable
The `is_pricelist_cache_available` flag on the pricelist (and on the partner) is `False` when the cache has not yet been fully computed for that pricelist or one of its parents. This happens:
- Right after installation before the first full rebuild
- After a manual flush
- While background jobs are still running

Wait for the jobs to complete, or check the queue for errors.

### A specific product's price is wrong
- If the product has a **time-limited pricelist item** (with start/end dates), its cached price is only updated by the nightly cron. Check if a date-based rule has recently become active or expired.
- Otherwise, check whether the relevant pricelist item was **modified** (not created) — modifications to existing items are not picked up in real time, by design.
