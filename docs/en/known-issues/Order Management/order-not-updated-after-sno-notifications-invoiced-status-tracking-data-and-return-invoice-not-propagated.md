---
title: 'Order not updated after SNO notifications: invoiced status, tracking data and return invoice not propagated'
slug: order-not-updated-after-sno-notifications-invoiced-status-tracking-data-and-return-invoice-not-propagated
status: PUBLISHED
createdAt: 2026-03-03T22:42:44.000Z
updatedAt: 2026-12-16T22:39:42.000Z
contentType: knownIssue
productTeam: Order Management
author: 2mXZkbi0oi061KicTExNjo
tag: Order Management
slugEN: order-not-updated-after-sno-notifications-invoiced-status-tracking-data-and-return-invoice-not-propagated
locale: en
kiStatus: Backlog
internalReference: 1372902
---

## Summary

We've identified that in some scenarios, notifications generated in SNO are not reflected in the Marketplace order, even though the seller (or fulfillment) order is correct. Known manifestations:


1. The Marketplace order doesn't reach the "invoiced" status, remaining in "payment approved" or another status that isn't invoiced, even though the invoice is correctly filled out and the value matches the total order amount. The seller's order correctly progresses to the invoiced status. We've seen that this scenario occurs due to contention when saving the invoice in SNO.
2. Tracking data (e.g. tracking URL) sent after the invoice is created, via invoice update or tracking update, is saved on the seller/fulfillment order but the Marketplace order keeps it empty, although the API calls return success. Tracking status events (e.g. "collected", "delivered") may still reach the Marketplace order.
3. The return invoice (invoice of type Input, issued when a customer returns items) is saved in the seller order but doesn't reach the Marketplace order, so the Marketplace order doesn't show the return invoice and further return processing on it is blocked.

## Simulation

There's no easy way to reproduce the scenario.

## Workaround

We'll manually reindex the invoice in the SNO!