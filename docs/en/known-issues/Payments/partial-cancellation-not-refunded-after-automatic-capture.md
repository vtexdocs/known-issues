---
title: 'Partial cancellation not refunded after automatic capture'
slug: partial-cancellation-not-refunded-after-automatic-capture
status: PUBLISHED
createdAt: 2026-12-04T21:29:31.000Z
updatedAt: 2026-12-08T16:30:31.000Z
contentType: knownIssue
productTeam: Payments
author: 2mXZkbi0oi061KicTExNjo
tag: Payments
slugEN: partial-cancellation-not-refunded-after-automatic-capture
locale: en
kiStatus: Backlog
internalReference: 1492577
---

## Summary

In Payment Provider Protocol redirect flows, the shopper comes back from the provider page through the return URL. If that return happens while the automatic settlement is running, the return handler saves an outdated copy of the payment over the one the automatic settlement just saved. The auto-settlement action is lost, so the gateway has no record that the provider already captured the full amount. A later partial cancellation then updates only the gateway's records, without calling the connector, so no refund is created.

## Simulation

1. Set up a Payment Provider Protocol connector that approves payments with `delayToAutoSettle: 1`. When the connector receives the automatic settlement request, it calls the `returnUrl` from the authorization request and then approves the settlement.
2. Place an order paid through that connector and wait about 10 seconds.
3. In the transaction interactions, `Settlement response received: [200 OK]` and `Auto settlement worker processed payment … without errors` appear, but the transaction's settlements show no `auto-settlement` action.
4. Cancel part of the order before invoicing. The interactions show `value Cancelled: X`, no request is sent to the connector, and no refund is created, although the provider has already captured the full amount.


The race depends on timing. If the `auto-settlement` action is recorded, repeat the test.

## Workaround

If the provider's affiliation shows the automatic settlement option, replace "Automatic capture immediately after payment authorization" (or "Use behavior recommended by the payment processor") with a scheduled capture (minimum 1 hour). This prevents the automatic settlement from running at the same time as the shopper's return from the provider page. Partial cancellations made before the scheduled capture runs may still not be refunded automatically.
If the affiliation does not show this option, there is no workaround on the merchant side.
In all cases, refund the cancelled amount directly at the provider for orders already affected.