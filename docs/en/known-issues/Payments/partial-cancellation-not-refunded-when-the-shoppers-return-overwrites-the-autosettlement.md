---
title: "Partial cancellation not refunded when the shopper's return overwrites the auto-settlement"
slug: partial-cancellation-not-refunded-when-the-shoppers-return-overwrites-the-autosettlement
status: PUBLISHED
createdAt: 2026-12-04T21:29:31.000Z
updatedAt: 2026-12-04T21:29:31.000Z
contentType: knownIssue
productTeam: Payments
author: 2mXZkbi0oi061KicTExNjo
tag: Payments
slugEN: partial-cancellation-not-refunded-when-the-shoppers-return-overwrites-the-autosettlement
locale: en
kiStatus: Backlog
internalReference: 1492577
---

## Summary

In Payment Provider Protocol redirect flows, the shopper comes back from the provider page through the return URL. If that return happens while the auto-settlement is running, the return handler saves an outdated copy of the payment over the one the auto-settle just saved. The auto-settlement action is lost, and the payment goes back to `Authorized` even though the provider already captured the full amount. A later partial cancellation then updates only the gateway's records, without calling the connector, so no refund is created.

## Simulation

It is not possible to simulate.

## Workaround

No workaround available at this time. The merchant can refund the cancelled amount directly at the provider.