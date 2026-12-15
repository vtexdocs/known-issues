---
title: 'Shopee Tracking/invoice not sent while order logistics has not started'
slug: shopee-trackinginvoice-not-sent-while-order-logistics-has-not-started
status: PUBLISHED
createdAt: 2026-12-15T20:58:48.000Z
updatedAt: 2026-12-15T20:58:47.000Z
contentType: knownIssue
productTeam: Marketplace Out
author: 2mXZkbi0oi061KicTExNjo
tag: Marketplace Out
slugEN: shopee-trackinginvoice-not-sent-while-order-logistics-has-not-started
locale: en
kiStatus: Backlog
internalReference: 1496599
---

## Summary

Some Shopee orders stay with logistics not started on Shopee's side after payment. These orders are integrated into VTEX normally, but their tracking is not updated on Shopee. Every time the integration sends the invoice, Shopee rejects it with `This order cannot accept invoices yet`.
On VTEX the order is invoiced normally, with a valid invoice and tracking. In Bridge, the order's tracking shows that error from the first attempt and stays in retry.
The integration doesn't yet handle this Shopee scenario. This isn't tied to the payment method or to the logistics type (Shopee logistics or seller logistics).

## Simulation

There's no easy way to reproduce this, because the behavior comes from Shopee. When it happens:

1. A Shopee order is paid and integrated into VTEX.
2. The order is invoiced in VTEX.
3. In Bridge, the order's tracking shows `This order cannot accept invoices yet` and stays in retry.
4. Reprocessing the tracking in Bridge returns the same error.

## Workaround

Open a ticket with Shopee to find out which flow to follow to update the order, and handle it manually, only through Shopee Seller Center. Reprocessing in Bridge won't help while the order's logistics has not started at Shopee.