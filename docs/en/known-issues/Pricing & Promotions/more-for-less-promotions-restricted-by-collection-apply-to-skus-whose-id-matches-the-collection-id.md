---
title: 'More for Less promotions restricted by collection apply to SKUs whose ID matches the collection ID'
slug: more-for-less-promotions-restricted-by-collection-apply-to-skus-whose-id-matches-the-collection-id
status: PUBLISHED
createdAt: 2026-12-30T14:40:10.000Z
updatedAt: 2026-12-30T14:46:28.000Z
contentType: knownIssue
productTeam: Pricing & Promotions
author: 2mXZkbi0oi061KicTExNjo
tag: Pricing & Promotions
slugEN: more-for-less-promotions-restricted-by-collection-apply-to-skus-whose-id-matches-the-collection-id
locale: en
kiStatus: Backlog
internalReference: 1500588
---

## Summary

More for Less promotions that use a collection as a condition may also apply to SKUs that are not in that collection. This happens when a SKU doesn't belong to any collection and its SKU ID is the same number as the ID of a collection configured in the promotion. In this case, the promotion treats the SKU as part of the collection and applies the discount.
SKUs that belong to at least one collection are not affected. The issue doesn't happen in other promotion types with collection conditions, such as Progressive Discount.

## Simulation

1. Create a More for Less promotion whose only condition is a collection, for example, collection 2867.
2. Make sure there is a SKU whose ID is the same as the collection ID (SKU 2867) and that this SKU isn't in collection 2867 or in any other collection.
3. Add the minimum quantity of SKU 2867 to the cart.
4. The promotion is applied to SKU 2867, even though it isn't part of the collection.

## Workaround

- In the promotion, use a list of SKUs instead of a collection.
- Or make sure every SKU sold in the store belongs to at least one collection, so the promotion checks the SKU's real collections instead of its ID.