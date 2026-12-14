---
name: sales-report
description: "Report on a Magento 2 store's sales with Store Assistant. Use when the person asks how the store is selling, for revenue or order counts over a period, bestsellers, sales by category, abandoned carts, top customers, coupon performance, new versus returning customers, or Google Analytics 4 conversion and traffic reports."
argument-hint: "[period or question, e.g. 'last 30 days by week']"
version: 1.0.2
---

# Report on store sales

Question or period, if one was given with the command: $ARGUMENTS

Use the Store Assistant connector's tools. If they are not available, tell the person to connect Store
Assistant for Magento 2 (Customize, then Connectors) and sign in to their Ayasoftware account, then stop.
If a tool answers that no store is connected, tell them to connect their store at
https://www.ayasoftware.com/dashboard with its URL and a Magento integration access token, then stop.

## Steps

1. Work out the period. If none was given, use the last 30 days and say so. For long periods, group by
   week or month rather than day.
2. Pick the report that answers the question:
   - Revenue and order counts over time: `mg_report_sales_summary`
   - Best-selling products: `mg_get_bestsellers` or `mg_report_top_products`
   - Sales by category: `mg_report_sales_by_category`
   - Abandoned carts: `mg_report_abandoned_carts`
   - Top customers by spend: `mg_report_customer_lifetime_value`
   - New versus returning customers: `mg_report_customer_retention`
   - Coupon usage and revenue: `mg_report_coupon_performance`
   - Conversion rate, key events, events and traffic sources: `mg_report_conversion_rate`,
     `mg_report_ga4_key_events`, `mg_report_ga4_events`, `mg_report_ga4_traffic_sources`
3. For a general "how is the store doing", start with the sales summary and the bestsellers.
4. Answer with the headline figures first (revenue, orders, average order value when it can be worked
   out), then the breakdown. Use the store's currency from the results.

## Rules that always hold

- These reports only read data. Do not change anything in the store while reporting.
- The GA4 reports need a Google Analytics 4 property connected in the Ayasoftware dashboard. If one
  answers that GA4 is not connected, say so and report what the Magento data alone can show.
- Report the figures the tools return. Do not estimate missing periods or fill gaps.
- Abandoned-cart and customer reports contain shopper details. Show only what the question needs.
