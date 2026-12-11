---
title: 'Approved payments cancelled after redirect when Checkout cannot read the transaction (intermittent ConnectionRefused to Payment Gateway)'
slug: approved-payments-cancelled-after-redirect-when-checkout-cannot-read-the-transaction-intermittent-connectionrefused-to-payment-gateway
status: PUBLISHED
createdAt: 2026-12-11T18:00:34.000Z
updatedAt: 2026-12-11T20:57:05.000Z
contentType: knownIssue
productTeam: Payments
author: 2mXZkbi0oi061KicTExNjo
tag: Payments
slugEN: approved-payments-cancelled-after-redirect-when-checkout-cannot-read-the-transaction-intermittent-connectionrefused-to-payment-gateway
locale: en
kiStatus: Backlog
internalReference: 1495197
---

## Summary

A redirect payment approved by the payment provider receives, a few seconds later, a cancellation request from the platform. In the transaction interactions (Admin > Transactions):



```
An external application called to cancel this transaction Id = with Value RequestId = CANCELED_ORDER. Priority: default.Author: vtex-service::sos-wrk::stable.
```




This happens when the platform fails to communicate with the Payment Gateway as the shopper returns from the payment page. The order is cancelled even though the payment was approved.

## Simulation

It is not possible to simulate.

## Workaround

No workaround available.