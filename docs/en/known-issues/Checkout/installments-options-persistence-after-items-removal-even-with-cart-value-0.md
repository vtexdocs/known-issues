---
title: 'Installments Options persistence after items removal even with cart value 0'
slug: installments-options-persistence-after-items-removal-even-with-cart-value-0
status: PUBLISHED
createdAt: 2026-12-08T23:52:20.000Z
updatedAt: 2026-12-08T23:52:20.000Z
contentType: knownIssue
productTeam: Checkout
author: 2mXZkbi0oi061KicTExNjo
tag: Checkout
slugEN: installments-options-persistence-after-items-removal-even-with-cart-value-0
locale: en
kiStatus: Backlog
internalReference: 1493893
---

## Summary

When all items are removed from a cart, installment options (`paymentData.installmentsOptions`) are persisted in the cart with even if the current cart total value is `0`.

## Simulation

- Create an empty cart;
- Add any number of items;
- Using POST Update Cart Items set all the item's quantity to `0`;
- The installment options will be persisted on the cart.

## Workaround

N/A