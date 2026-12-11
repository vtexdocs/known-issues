---
title: 'Approved payments cancelled after redirect when Checkout cannot read the transaction (intermittent ConnectionRefused to Payment Gateway)'
slug: approved-payments-cancelled-after-redirect-when-checkout-cannot-read-the-transaction-intermittent-connectionrefused-to-payment-gateway
status: PUBLISHED
createdAt: 2026-12-11T18:00:34.000Z
updatedAt: 2026-12-11T18:00:34.000Z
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

After a redirect payment is approved by the connector, Checkout's gatewayCallback reads the transaction from the Payment Gateway (`GET /api/payments/pvt/transactions/{id}`). During intermittent episodes, this request is refused before reaching the gateway (Janus logs `ProxyError / ConnectionRefused` for app `payment`). Checkout has no retry for this read (`GetConnectorTransactionAsync`), so it treats the order as a creation error and sends it to cancellation; Order Orchestration (`sos-wrk`) then cancels the already-approved transaction.
Expected: order is created with the approved payment. Actual: order and payment are cancelled seconds after approval.

## Simulation

It is not possible to simulate.

## Workaround

No workaround available.