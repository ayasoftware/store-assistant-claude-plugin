---
name: stock-check
description: "Check and update stock in a Magento 2 store with Store Assistant. Use when the person asks which products are running low, the stock level of a SKU, or wants to change stock quantities or in-stock status for one or several SKUs."
argument-hint: "[SKU, or a threshold like 'below 5']"
version: 1.0.2
---

# Check and update stock

SKU or threshold, if given with the command: $ARGUMENTS

Use the Store Assistant connector's tools. If they are not available, tell the person to connect Store
Assistant for Magento 2 (Customize, then Connectors) and sign in to their Ayasoftware account, then stop.
If a tool answers that no store is connected, tell them to connect their store at
https://www.ayasoftware.com/dashboard with its URL and a Magento integration access token, then stop.

## Steps

1. For one SKU, call `mg_get_stock_status`. To find a SKU from a product name, use `mg_list_products`
   first.
2. For products running low, call `mg_get_low_stock`. If no threshold was given, use 10 and say so.
   Sort the answer by quantity, lowest first.
3. To change stock, use `mg_update_stock` for one SKU or `mg_bulk_update_stock` for several.

## Rules that always hold

- Stock changes show on the storefront straight away. Before updating, list each SKU with its current
  and new quantity and in-stock status, and wait for the person to confirm.
- Set the quantity the person gave. Do not add to or subtract from it unless they asked for that.
- After a bulk update, report which SKUs failed, if any, and why.
