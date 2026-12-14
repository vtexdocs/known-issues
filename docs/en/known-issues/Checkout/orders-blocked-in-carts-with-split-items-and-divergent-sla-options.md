---
title: 'Orders blocked in carts with split items and divergent SLA options'
slug: orders-blocked-in-carts-with-split-items-and-divergent-sla-options
status: PUBLISHED
createdAt: 2026-12-15T00:37:26.000Z
updatedAt: 2026-12-15T00:37:25.000Z
contentType: knownIssue
productTeam: Checkout
author: 2mXZkbi0oi061KicTExNjo
tag: Checkout
slugEN: orders-blocked-in-carts-with-split-items-and-divergent-sla-options
locale: en
kiStatus: Backlog
internalReference: 1496069
---

## Summary

When a cart has split items lines followed by a different item that shares **no** **common** SLA with the split item the `"Freight type has changed"` is displayed at every checkout pipeline run. Users can't finish the purchase with this cart state.

This is an example cart configuration:


**Item** **SLAs**
ABC  Example_1
ABC (split item) Example_1
XYZ Example_2, Example 3


If the split item is only followed by items that share a common SLA option the problem will not manifest itself.

## Simulation

- Add an item to the cart and force an item split (for example by applying a promotion);
- Add another item that that doesn't share a common SLA;
- Add shipping details making sure that SLA divergency are kept.

## Workaround

Insert cart items in an order that ensures only items with a common SLA option follow the split items.