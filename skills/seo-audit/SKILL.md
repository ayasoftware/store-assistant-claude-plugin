---
name: seo-audit
description: "Audit and fix SEO metadata in a Magento 2 store with Store Assistant. Use when the person asks to audit a product's or category's SEO, find products or categories with missing meta titles or descriptions, or write and save meta titles, meta descriptions or URL keys."
argument-hint: "[SKU, category, or 'whole catalog']"
version: 1.0.0
---

# Audit and fix SEO metadata

Product, category or scope, if given with the command: $ARGUMENTS

Use the Store Assistant connector's tools. If they are not available, tell the person to connect Store
Assistant for Magento 2 (Customize, then Connectors) and sign in to their Ayasoftware account, then stop.
If a tool answers that no store is connected, tell them to connect their store at
https://www.ayasoftware.com/dashboard with its URL and a Magento integration access token, then stop.

## Steps

1. One product: `mg_seo_audit_product` with its SKU. One category: `mg_seo_audit_category`.
2. Many items: `mg_detect_missing_meta_tags` to find what is missing, then audit the worst cases.
3. Report the findings by severity, highest first.
4. If the person wants fixes, write them from the product or category data (`mg_get_product`,
   `mg_list_categories`): meta titles up to about 60 characters, meta descriptions up to about 155,
   URL keys in lowercase words joined by hyphens. Show the proposed text as a table.
5. Save only after the person approves: `mg_update_meta_title`, `mg_update_meta_description`,
   `mg_update_url_key`.

## Rules that always hold

- Saved metadata is public on the storefront. Never save text the person has not seen and approved.
- Changing a URL key changes the page's address. Magento adds a 301 redirect from the old one; say so
  before changing it.
- Describe the product from its own data. Do not invent features, claims or prices.
