---
title: 'Loyalty credit includes only one cumulative reward value promotion (values overwritten, not summed)'
slug: loyalty-credit-includes-only-one-cumulative-reward-value-promotion-values-overwritten-not-summed
status: PUBLISHED
createdAt: 2026-12-09T17:07:59.000Z
updatedAt: 2026-12-09T17:07:59.000Z
contentType: knownIssue
productTeam: Payments
author: 2mXZkbi0oi061KicTExNjo
tag: Payments
slugEN: loyalty-credit-includes-only-one-cumulative-reward-value-promotion-values-overwritten-not-summed
locale: en
kiStatus: Backlog
internalReference: 1494080
---

## Summary

Shoppers receive a smaller loyalty (cashback) credit than the store promised: when two or more cumulative reward value promotions apply to the same item, only one of their percentages is credited instead of the sum. It happens only when more than one reward value promotion matches the same item; a single reward value promotion is credited correctly. The Checkout keeps a single reward value per item and overwrites it with each promotion instead of adding them, so the last one processed wins, regardless of which is larger.
All matching reward value promotions are listed as applied to the cart and to the order.
The item reward value in the cart matches only one of those promotions.
The order interaction "<value> added to card Loyalty Program" corresponds to that single percentage.

## Simulation

1. Create two regular promotions with the Reward value effect (percentage), for example 10% and 2%, both marked as cumulative, for the same SKU and trade policy.
2. Wait about 10 minutes for the promotions to take effect.
3. Add one unit of that SKU to a new cart.
4. Both promotions appear as applied, but the item reward value is 2% of the price instead of 12%.
5. Optional: place and invoice the order; the Loyalty Program credit in the order interactions is 2% of the item value.

## Workaround

There is no workaround available.