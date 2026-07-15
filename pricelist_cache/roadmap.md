# Roadmap — `pricelist_cache`

## Support for template-level and category-level pricelist items

Currently, the module only handles pricelist items configured at the **product variant** level (`applied_on = "0_product_variant"`). Items applied at the **product template** level (`"1_product"`) or **product category** level (`"2_product_category"`) are silently ignored in `update_product_pricelist_cache` — they are simply filtered out and never trigger a cache update.

This is a known limitation. The customer this module was built for exclusively uses variant-level pricing, so this was never a blocker.

To add support for template- and category-level items, the trigger logic in `product_pricelist_item.py::update_product_pricelist_cache` and `_get_pricelist_products_group` would need to be extended to resolve the affected product variants and enqueue the appropriate cache updates. Care must be taken to follow Odoo's native item priority order (variant > template > category) to avoid redundant recomputations.
