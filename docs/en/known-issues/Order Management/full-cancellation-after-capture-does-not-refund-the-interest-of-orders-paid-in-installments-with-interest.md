---
title: 'Full cancellation after capture does not refund the interest of orders paid in installments with interest'
slug: full-cancellation-after-capture-does-not-refund-the-interest-of-orders-paid-in-installments-with-interest
status: PUBLISHED
createdAt: 2026-12-15T18:09:17.000Z
updatedAt: 2026-12-15T18:09:17.000Z
contentType: knownIssue
productTeam: Order Management
author: 2mXZkbi0oi061KicTExNjo
tag: Order Management
slugEN: full-cancellation-after-capture-does-not-refund-the-interest-of-orders-paid-in-installments-with-interest
locale: en
kiStatus: Backlog
internalReference: 1496400
---

## Summary

When an order paid in installments with interest is fully cancelled after the payment was captured, the amount refunded to the shopper does not include the interest. The captured amount is the order value plus interest, but the refund request sent by the order system to the payment gateway is limited to the order value (items, shipping and other order totals), which does not contain the interest. The difference stays captured and is not returned to the shopper.

The refund amount is calculated by the Sales Order System (SOS), not by the payment gateway or the provider. The gateway only processes the amount it receives in the request. When the order has more than one payment, the gateway distributes the received amount between them according to its own rule, which can leave each payment partially refunded.

The fix touches the refund calculation logic and there is no ETA at the moment.

## Simulation

Create an order paid in installments with interest (for example, two cards with different installment plans), let the payment be captured (invoice the order, or use a connector with automatic capture), and then cancel the whole order. In the transaction details on the gateway, compare the total captured amount with the total refunded amount: the refund will be equal to the order value without interest.

## Workaround

For orders already affected: ask Payments to manually refund the remaining amount (captured minus refunded, which corresponds to the interest) directly on the gateway transaction.
There is no workaround to prevent new cases.