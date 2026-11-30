---
title: 'Delivery option reverts to the cheapest one in split carts when Lean Shipping is enabled'
slug: delivery-option-reverts-to-the-cheapest-one-in-split-carts-when-lean-shipping-is-enabled
status: PUBLISHED
createdAt: 2026-11-30T14:43:55.000Z
updatedAt: 2026-11-30T14:43:55.000Z
contentType: knownIssue
productTeam: Checkout
author: 2mXZkbi0oi061KicTExNjo
tag: Checkout
slugEN: delivery-option-reverts-to-the-cheapest-one-in-split-carts-when-lean-shipping-is-enabled
locale: en
kiStatus: Backlog
internalReference: 1490046
---

## Summary

In stores with Lean Shipping enabled, shoppers can't change the delivery option (SLA) in a cart that is split between pickup and delivery. When they click a different delivery option, the selection reverts to the cheapest option, which the platform selected by default, and that's the option saved to the cart.

This happens when each SLA of the split cart has a different seller. For example:

- Seller X: pickup
- Seller Y: delivery

## Simulation

1. Use a store with Lean Shipping enabled (Checkout setting "Optimize the display of delivery options").
2. Build a cart that splits into a pickup and delivery — for example, one item fulfilled by a seller that offers pickup, plus a second item from a different seller that can only be delivered.
3. Go to the shipping step and enter a postal code that returns more than one delivery option for the delivery item, with different prices.
4. Select the pickup option for the first package of items. The delivery item will have the cheapest delivery option automatically selected.
5. For the delivery item, click a different (more expensive) delivery option.

## Workaround

N/A