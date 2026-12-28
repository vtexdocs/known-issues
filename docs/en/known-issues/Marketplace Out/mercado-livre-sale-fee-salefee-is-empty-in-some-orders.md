---
title: 'Mercado Livre Sale fee (saleFee) is empty in some orders'
slug: mercado-livre-sale-fee-salefee-is-empty-in-some-orders
status: PUBLISHED
createdAt: 2026-12-28T19:10:01.000Z
updatedAt: 2026-12-28T19:10:01.000Z
contentType: knownIssue
productTeam: Marketplace Out
author: 2mXZkbi0oi061KicTExNjo
tag: Marketplace Out
slugEN: mercado-livre-sale-fee-salefee-is-empty-in-some-orders
locale: en
kiStatus: Backlog
internalReference: 1499973
---

## Summary

Some Mercado Livre orders are created in VTEX with the sale fee (saleFee) empty in the order's additional information (orders_prices_and_fees).

Mercado Livre may provide the fee only after the order has been created in VTEX. When this happens, the field remains empty in the VTEX order, even after the fee becomes available in Mercado Livre.

The order is still created in VTEX. The impact is on merchants who use this field to track Mercado Livre commissions.

## Simulation

This scenario can't be reproduced on demand, because it depends on when Mercado Livre provides the fee. To identify an affected order:


1. Open a Mercado Livre order in VTEX.
2. In the additional information, find orders_prices_and_fees.
3. Check that saleFee has no value. Example:
orderId:0000000000000000-itemId:000-unitPrice:100.00-grossPrice:100.00-saleFee:-quantity:1

## Workaround

Check the sale fee in the monthly spreadsheet that Mercado Livre provides to the merchant.

This doesn't fill in the field in the VTEX order.