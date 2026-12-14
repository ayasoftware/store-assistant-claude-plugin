# Store Assistant for Magento 2 — plugin for Claude

Manage your Magento 2 store in a conversation with Claude: sales reports, orders, stock, promotions and SEO.

The plugin bundles the Store Assistant connector (`https://www.ayasoftware.com/mcp`) with five skills:

| Skill | Use it to |
| --- | --- |
| `/magento-store-assistant:sales-report` | Revenue and orders over a period, bestsellers, sales by category, abandoned carts, top customers, coupon performance and optional Google Analytics 4 reports |
| `/magento-store-assistant:order-lookup` | Find orders by number, customer or status, see why orders failed, and invoice, ship, cancel, refund or comment on an order |
| `/magento-store-assistant:stock-check` | See which products are running low and update stock for one SKU or many |
| `/magento-store-assistant:seo-audit` | Audit meta titles, meta descriptions and URL keys, then write and save the missing ones |
| `/magento-store-assistant:create-promotion` | Create cart price rules, generate coupon codes and change existing promotions |

Claude also uses the skills on its own when you ask about your store. The connector has more tools than the
skills cover, such as products, customers, CMS pages and blocks, product reviews, cache and indexers.

## Setup

1. Create an Ayasoftware account at https://www.ayasoftware.com and connect your store in the dashboard with
   its URL and a Magento integration access token.
2. Install the plugin.
3. The first time a skill runs, Claude asks you to connect Store Assistant. Sign in to your Ayasoftware
   account on the page that opens, then choose Allow.

Works with Magento Open Source and Adobe Commerce 2.4.

## What it can change

Read-only tools run freely. Claude asks before any change, and some changes reach your shoppers:

- **Send**: invoices, shipments, cancellations, credit memos and customer-visible order comments can email
  the shopper.
- **Publish**: CMS pages and blocks, product changes, stock, SEO metadata and review approvals show on the
  storefront.
- **Delete or cancel**: cancelling an order and deleting a coupon cannot be undone. No tool deletes orders,
  products or customers.
- **Money**: invoices and credit memos are recorded offline in Magento. The plugin never captures a payment
  or sends a refund.

Payment card details are never returned to Claude.

- Documentation: https://www.ayasoftware.com/docs
- Privacy policy: https://www.ayasoftware.com/our-privacy-policy
- Terms: https://www.ayasoftware.com/terms-conditions
- Support: https://www.ayasoftware.com/contact-us
