---
name: create-promotion
description: "Create and manage discounts in a Magento 2 store with Store Assistant. Use when the person wants to create a cart price rule or sale, generate coupon codes, change or disable a promotion, or see existing rules and coupons."
argument-hint: "[e.g. '15% off, Spring Sale, 20 coupons']"
version: 1.0.1
---

# Create and manage a promotion

Promotion details, if given with the command: $ARGUMENTS

Use the Store Assistant connector's tools. If they are not available, tell the person to connect Store
Assistant for Magento 2 (Customize, then Connectors) and sign in to their Ayasoftware account, then stop.
If a tool answers that no store is connected, tell them to connect their store at
https://www.ayasoftware.com/dashboard with its URL and a Magento integration access token, then stop.

## Steps

1. See what exists: `mg_list_cart_rules`, and `mg_get_cart_rule` for one rule's conditions.
2. Collect what the rule needs: name, discount type (percent or fixed amount), amount, start and end
   dates, customer groups, and whether it needs a coupon. Ask for anything missing that changes what
   shoppers pay; use the store's defaults for the rest and say which.
3. Summarise the rule and wait for the person to confirm, then create it with `mg_create_cart_rule`.
4. For coupon codes, call `mg_generate_coupons` with the count and any prefix or suffix, then list the
   codes. `mg_list_coupons` and `mg_get_coupon` show codes and their usage later.
5. To change or switch off a rule use `mg_update_cart_rule`; to change a coupon's limits or expiry use
   `mg_update_coupon`.

## Rules that always hold

- An active rule changes prices at checkout straight away. Confirm before creating or changing one.
- Deleting a coupon (`mg_delete_coupon`) cannot be undone. Name the code and confirm first.
- To see how a promotion performed, use the sales-report skill's coupon performance report.
