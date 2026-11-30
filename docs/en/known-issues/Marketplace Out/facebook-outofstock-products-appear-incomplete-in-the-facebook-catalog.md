---
title: 'Facebook Out-of-stock products appear incomplete in the Facebook catalog'
slug: facebook-outofstock-products-appear-incomplete-in-the-facebook-catalog
status: PUBLISHED
createdAt: 2026-11-30T19:54:26.000Z
updatedAt: 2026-11-30T19:54:26.000Z
contentType: knownIssue
productTeam: Marketplace Out
author: 2mXZkbi0oi061KicTExNjo
tag: Marketplace Out
slugEN: facebook-outofstock-products-appear-incomplete-in-the-facebook-catalog
locale: en
kiStatus: Backlog
internalReference: 1490278
---

## Summary

In the Facebook integration, active products that are out of stock may appear in the Meta catalog without a name, price, and brand, and in some cases without a link and image. These items are shown as "out of stock". When they are manually deleted from the Meta catalog, they reappear incomplete after a new product update or a product load to Facebook.

## Simulation

1. Have an active, out-of-stock product in the trade policy used by the Facebook integration that does not exist with complete data in the Meta catalog.
2. Update the product or run a product load to Facebook.
3. In the Meta catalog, the item appears with only its ID and the availability "out of stock", without a name, price, or brand.
4. Delete the item in the Meta catalog and update the product again: the item reappears incomplete.

## Workaround

• Instead of deleting the incomplete items, archive them in the Meta catalog. According to Meta's documentation, only active items are shown in ads and shops, and Meta recommends archiving instead of deleting (Catalog Fields, Inventory). We recommend testing with one item before applying this in bulk, confirming that it stays archived after a new product update.
• Do not delete these items in the Meta catalog and do not request a product load to Facebook, as the items will be created again incomplete.
• For products that will no longer be sold, deactivate the SKU in VTEX. It is removed from the Meta catalog on the next update.