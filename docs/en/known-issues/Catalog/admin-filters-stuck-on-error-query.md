---
title: 'Admin filters stuck on error query'
slug: admin-filters-stuck-on-error-query
status: PUBLISHED
createdAt: 2021-02-19T21:47:34.000Z
updatedAt: 2026-12-11T14:56:33.000Z
contentType: knownIssue
productTeam: Catalog
author: 2mXZkbi0oi061KicTExNjo
tag: Catalog
slugEN: admin-filters-stuck-on-error-query
locale: en
kiStatus: Fixed
internalReference: 336435
---

## Summary

Currently, some users, when using the catalog's persistent filters, if the data you are filtered for is moved, you'll receive an error response that will impede the UI from loading.

## Simulation

1) Filter, using the catalog's top filters, for any kind of data, such as a Product name.

2) Change this product name.

3) Access the same UI once again, you'll be prompted with an error message.

## Workaround

Using different users and/or using the catalog APIs to fetch the data and/or returning the altered data to its previous value.