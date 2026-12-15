---
title: 'Shopee Stock update rejected due to "reserve stock number" (campaign)'
slug: shopee-stock-update-rejected-due-to-reserve-stock-number-campaign
status: PUBLISHED
createdAt: 2026-12-15T22:11:25.000Z
updatedAt: 2026-12-15T22:11:25.000Z
contentType: knownIssue
productTeam: Marketplace Out
author: 2mXZkbi0oi061KicTExNjo
tag: Marketplace Out
slugEN: shopee-stock-update-rejected-due-to-reserve-stock-number-campaign
locale: en
kiStatus: Backlog
internalReference: 1496761
---

## Summary

When a SKU is part of a campaign or commercial agreement in Shopee, Shopee keeps a reserved stock for it. If the connector sends a stock value lower than that reservation (including 0), Shopee rejects the update with:
_"Stock should be larger than N (reserve stock number) for model UNICA"_
The listing keeps the previous stock and stays available for sale in Shopee. Because of that, orders can be placed for SKUs that are already out of stock in VTEX, and they arrive with no SLA available ("Não há SLA de entrega… Quantidade: 0").

## Simulation

1. Search for the SKU in the Bridge (Inventory).
2. Check the error "Stock should be larger than N (reserve stock number)".
3. Confirm in Shopee Seller Center that the SKU is in an active campaign/promotion.

## Workaround

Remove the product from the campaign/promotion directly in **Shopee Seller Center**. Once the promotion is removed, inventory updates sent by the connector will be accepted again by Shopee.