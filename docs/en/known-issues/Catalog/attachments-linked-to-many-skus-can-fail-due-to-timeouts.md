---
title: 'Attachments linked to many SKUs can fail due to timeouts'
slug: attachments-linked-to-many-skus-can-fail-due-to-timeouts
status: PUBLISHED
createdAt: 2026-12-02T22:09:23.000Z
updatedAt: 2026-12-02T22:10:02.000Z
contentType: knownIssue
productTeam: Catalog
author: 2mXZkbi0oi061KicTExNjo
tag: Catalog
slugEN: attachments-linked-to-many-skus-can-fail-due-to-timeouts
locale: en
kiStatus: Backlog
internalReference: 1491544
---

## Summary

When updating or linking more SKUs in an attachment, the Catalog APIs can throw an internal server error and not complete the operation. The error is classified as a timeout from the catalog system not being able to fully process all the SKUs in the list due to this high number of SKUs linked.

## Simulation

Create an attachment and link it to as many SKUs possible. When reaching a real high number of SKUs linked, try to link another SKU, and it may fail with a 500 response code on the API.

## Workaround

Split the products into different attachments, reducing the number of SKUs for a single attachment.