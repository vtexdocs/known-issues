---
title: "Amazon Shipping confirmation is not sent and no error is shown in Bridge when the invoice items don't match the order items"
slug: amazon-shipping-confirmation-is-not-sent-and-no-error-is-shown-in-bridge-when-the-invoice-items-dont-match-the-order-items
status: PUBLISHED
createdAt: 2026-11-07T00:20:16.000Z
updatedAt: 2026-12-29T22:43:25.000Z
contentType: knownIssue
productTeam: Marketplace Out
author: 2mXZkbi0oi061KicTExNjo
tag: Marketplace Out
slugEN: amazon-shipping-confirmation-is-not-sent-and-no-error-is-shown-in-bridge-when-the-invoice-items-dont-match-the-order-items
locale: en
kiStatus: Backlog
internalReference: 1482337
---

## Summary

In Amazon self-ship orders, when the invoice registered in VTEX has at least one item that is in the Amazon order and at least one that is not, the shipping confirmation is not sent to Amazon. The order shows as invoiced in VTEX, with invoice and tracking filled in, but stays pending shipment on Amazon. No tracking record or error message is displayed in Bridge. The failure is recorded only in the integration logs, with the following messages:


```
The VTEX invoiced item does not exist in the corresponding Amazon order
```




```
item not found in order
```



Orders whose invoice lists the same items as the Amazon order are sent normally, with their status displayed in Bridge.

## Simulation

1. Receive an Amazon self-ship order.
2. Invoice the order in VTEX, listing at least one item that is in the Amazon order and at least one that is not (for example, the components of a kit instead of the kit SKU, the reference code instead of the SKU code, or extra items that are not in the order).
3. The order is invoiced in VTEX, but Amazon doesn't receive the shipping confirmation.
4. In Bridge, no tracking message is displayed for the order.

## Workaround

When invoicing the order, list only the items in the Amazon order, using the SKU code of each product. For orders with a kit, list the kit SKU instead of its components.
For orders already invoiced, confirm the shipment manually in Amazon Seller Central.