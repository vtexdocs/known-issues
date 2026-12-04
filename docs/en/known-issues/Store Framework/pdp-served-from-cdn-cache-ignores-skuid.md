---
title: 'PDP served from CDN cache ignores skuId'
slug: pdp-served-from-cdn-cache-ignores-skuid
status: PUBLISHED
createdAt: 2026-12-04T17:51:40.000Z
updatedAt: 2026-12-04T17:51:40.000Z
contentType: knownIssue
productTeam: Store Framework
author: 2mXZkbi0oi061KicTExNjo
tag: Store Framework
slugEN: pdp-served-from-cdn-cache-ignores-skuid
locale: en
kiStatus: Backlog
internalReference: 1492392
---

## Summary

On Store Framework product pages (PDP), the cached page is the same for any `?skuId=` value. After loading, the SKU selector keeps the highlight from the cached page. The product context and the Add to Cart button use the SKU from the visitor's URL. The shopper sees one color or size selected, but a different SKU is added to the cart.

It is intermittent. It depends on which cached copy of the page is served at that moment, and copies rotate about every 10 minutes. The same URL can look correct on one load and incorrect on the next. Without `skuId` it can also diverge: the page can be served from a copy with another SKU highlighted, while the button uses the first available SKU.

## Simulation

Reproduced on the default store theme, so no customization is involved.

1. Open `https://storetheme.vtex.com/alternative-shoes/p` (without `skuId`) first. This loads the cached copy of the page. Note which color and size are highlighted in the SKU selector (for example, Pink / 40).
2. Then open `https://storetheme.vtex.com/alternative-shoes/p?skuId=310124232` (Green / 41). Use an SKU that is not the product's default. The default SKU (`310124230`) does not reproduce it.
3. Look at the SKU selector. It keeps the highlight of the cached copy from step 1 (Pink / 40). With JavaScript, the label can change to "Green" while the Pink color and size 40 stay highlighted.
4. Click "Add to cart". The cart receives Green / 41, the SKU from the URL, not the one highlighted on screen.
5. If the result does not reproduce, try again after a few minutes or with another `skuId`, because it depends on the cached copy being served.

## Workaround

There is no workaround available.