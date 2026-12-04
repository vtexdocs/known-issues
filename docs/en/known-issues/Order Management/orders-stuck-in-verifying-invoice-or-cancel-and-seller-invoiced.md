---
title: 'Orders stuck in “Verifying Invoice” or "Cancel" and Seller Invoiced'
slug: orders-stuck-in-verifying-invoice-or-cancel-and-seller-invoiced
status: PUBLISHED
createdAt: 2026-09-23T17:44:32.000Z
updatedAt: 2026-12-04T20:47:32.000Z
contentType: knownIssue
productTeam: Order Management
author: 2mXZkbi0oi061KicTExNjo
tag: Order Management
slugEN: orders-stuck-in-verifying-invoice-or-cancel-and-seller-invoiced
locale: en
kiStatus: No Fix
internalReference: 1465086
---

## Summary

In scenarios where the seller submits the invoice, the seller's order moves directly to the "Invoiced" status, while the marketplace order remains in the "Verifying Invoice" status. This happens because the marketplace needs to receive confirmation from the gateway that the order has been settled; if a gateway error prevents invoicing, the marketplace order gets stuck in "Verifying Invoice" while the seller's order remains "Invoiced." This makes it impossible to adjust the orders, as we are unable to either cancel or invoice the marketplace order in this situation.

In the second scenario, the marketplace (MKP) requests a cancellation from the seller; however, the seller issues an invoice, effectively overriding the marketplace's cancellation request. The marketplace is then unable to perform a rollback or maintain the billing record, leaving the orders in a stuck state: "Canceling" on the marketplace side and "Invoiced" on the seller side.

## Simulation

There is not an easy way to reproduce the scenario.

## Workaround

We don't have a workaround for this scenario!