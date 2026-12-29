---
title: 'Shopee Stock and price not updated on active listings: "Produto em status inválido na Shopee"'
slug: shopee-stock-and-price-not-updated-on-active-listings-produto-em-status-invalido-na-shopee
status: PUBLISHED
createdAt: 2026-12-29T20:48:20.000Z
updatedAt: 2026-12-29T20:48:20.000Z
contentType: knownIssue
productTeam: Marketplace Out
author: 2mXZkbi0oi061KicTExNjo
tag: Marketplace Out
slugEN: shopee-stock-and-price-not-updated-on-active-listings-produto-em-status-invalido-na-shopee
locale: en
kiStatus: Backlog
internalReference: 1500399
---

## Summary

In some cases, stock and price updates for a SKU are rejected even though its listing is active on Shopee. The Admin shows the error below, while the same SKU appears as successful in the Products tab:`Produto em status inválido na Shopee. Para mais detalhes, verifique no painel do marketplace.`
As a result, the listing may appear as sold out on Shopee even when there is stock available in VTEX.

## Simulation

There's no easy way to reproduce this. When it occurs, the pattern observed is:

- In Marketplace > Connections > Inventory or Price, the SKU shows the error above for the Shopee channel.
- In Marketplace > Connections > Products, the same SKU shows success for the Shopee channel.
- In Shopee Seller Center, the listing is active.


 ![](https://vtexhelp.zendesk.com/attachments/token/vTE1FkFNn2lDDG9EllcT5jA3F/?name=image.png)

## Workaround

Open a ticket with VTEX Support, informing the SKU and the Shopee item ID. Do not delete or recreate the listing, as this may create a duplicate.