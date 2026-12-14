---
title: 'Shopee Stock update rejected due to "reserve stock number" (campaign) may generate orders without SLA'
slug: shopee-stock-update-rejected-due-to-reserve-stock-number-campaign-may-generate-orders-without-sla
status: PUBLISHED
createdAt: 2026-12-14T18:21:03.000Z
updatedAt: 2026-12-14T18:21:03.000Z
contentType: knownIssue
productTeam: Marketplace Out
author: 2mXZkbi0oi061KicTExNjo
tag: Marketplace Out
slugEN: shopee-stock-update-rejected-due-to-reserve-stock-number-campaign-may-generate-orders-without-sla
locale: en
kiStatus: Backlog
internalReference: 1495711
---

## Summary

When a SKU is part of a campaign or commercial agreement in Shopee, Shopee keeps a reserved stock quantity for it. If the integration sends a stock value lower than that reserve, including 0, Shopee rejects the update and the error is logged in the Bridge. The listing keeps its previous stock and can still be sold on Shopee. If the SKU no longer has stock in VTEX, those orders are created without an available SLA and are usually canceled.

## Simulation

1. Have a SKU listed on Shopee that is in an active campaign with reserved stock.
2. Reduce the SKU's stock in VTEX to a value below the reserved quantity, or to 0.
3. Check the stock record in the Bridge. It shows the error `Stock should be larger than N (reserve stock number) for model ...`.
4. The listing stays available on Shopee with the previous stock. New orders for that SKU reach VTEX without SLA.

## Workaround

Remove the SKU from the campaign in Shopee Seller Center, or wait for the campaign to end. Then resend the stock update from the Bridge.