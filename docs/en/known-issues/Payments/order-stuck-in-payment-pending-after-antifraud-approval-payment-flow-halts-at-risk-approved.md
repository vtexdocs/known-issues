---
title: 'Order stuck in Payment Pending after antifraud approval (payment flow halts at Risk Approved)'
slug: order-stuck-in-payment-pending-after-antifraud-approval-payment-flow-halts-at-risk-approved
status: PUBLISHED
createdAt: 2026-12-15T15:43:32.000Z
updatedAt: 2026-12-15T15:43:32.000Z
contentType: knownIssue
productTeam: Payments
author: 2mXZkbi0oi061KicTExNjo
tag: Payments
slugEN: order-stuck-in-payment-pending-after-antifraud-approval-payment-flow-halts-at-risk-approved
locale: en
kiStatus: Backlog
internalReference: 1496241
---

## Summary

The order stays in "Payment pending" indefinitely, even though the payment provider authorized the payment and the antifraud provider approved it. This happens when the step that takes the transaction from antifraud approval to final approval fails once. The automatic retries cannot resume from that point and stop after a few attempts.
Transaction status in Admin stays at "RiskApproved" and never changes to "Approved"
Payment status is "Authorized" and the antifraud interaction shows the approval
Transaction interactions show repeated failures: "cannot advance from RiskApproved to Authorized"

## Simulation

Not reproducible on demand: the issue depends on an intermittent concurrency failure in internal processing. To confirm a case:

1. The transaction status is RiskApproved, with no later status change.
2. The payment is Authorized, with an approved response from the payment provider.
3. The antifraud interaction shows the approval.

Obs: The transaction never reached Approved. If it did, see KI 1456295 instead.

## Workaround

Open a ticket with the Payments technical team (Product Support - Payments) to resume the approval of the transaction.