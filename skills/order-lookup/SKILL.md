---
name: order-lookup
description: "Find and handle Magento 2 orders with Store Assistant. Use when the person asks about an order by number, a customer's orders, orders in a status or date range, why orders failed, or wants to invoice, ship, cancel, refund or comment on an order."
argument-hint: "[order number, customer email or status]"
version: 1.0.1
---

# Look up and handle an order

Order, customer or status, if given with the command: $ARGUMENTS

Use the Store Assistant connector's tools. If they are not available, tell the person to connect Store
Assistant for Magento 2 (Customize, then Connectors) and sign in to their Ayasoftware account, then stop.
If a tool answers that no store is connected, tell them to connect their store at
https://www.ayasoftware.com/dashboard with its URL and a Magento integration access token, then stop.

## Finding orders

- An order number like 000000123: `mg_get_order_by_increment_id`.
- Orders by status, customer email or date range: `mg_list_orders`.
- Orders that failed in a period, and why: `mg_analyze_failed_order`.
- Ask for the customer's email, addresses or payment details (`includeAddresses`, `includePayment`) only
  when the person asks for them. Otherwise the order summary is enough.

## Changing an order

These actions change the order in Magento and can email the shopper:

- Invoice: `mg_create_invoice`. It is recorded offline and never captures a payment.
- Ship, with optional tracking: `mg_create_shipment`.
- Cancel: `mg_cancel_order`. This cannot be undone.
- Refund record: `mg_create_credit_memo`. It is recorded offline and never sends money back to the
  shopper; the person refunds through their payment provider.
- Comment: `mg_add_order_comment`. Say whether the comment is visible to the customer.

Before any of them, state the order number, what will happen and whether the shopper is notified, and
wait for the person to confirm. Act on one order at a time unless they list the orders.

## Rules that always hold

- There is no tool that deletes orders. If asked, say so and offer to cancel a named order instead.
- Payment card details are never available. Do not try to retrieve them.
