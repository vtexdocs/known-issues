---
title: 'Organization search by custom field fails when the custom field name has spaces'
slug: organization-search-by-custom-field-fails-when-the-custom-field-name-has-spaces
status: PUBLISHED
createdAt: 2026-12-01T23:53:27.000Z
updatedAt: 2026-12-01T23:53:27.000Z
contentType: knownIssue
productTeam: B2B
author: 2mXZkbi0oi061KicTExNjo
tag: B2B
slugEN: organization-search-by-custom-field-fails-when-the-custom-field-name-has-spaces
locale: en
kiStatus: Backlog
internalReference: 1491086
---

## Summary

In the B2B Organizations admin (Organizations list), searching organizations by a custom field fails when the custom field's name contains spaces (e.g., "ID SAP"). No results are returned. The `getOrganizations` query responds with the error _"The 'AND' command is invalid in the filter"._

## Simulation

1. Install `vtex.b2b-organizations-graphql` 2.8.0 or later and the corresponding version of `vtex.b2b-organizations`.
2. In the B2B settings, define an organization custom field whose name contains a space (e.g., "ID SAP").
3. Set a value for this custom field on any organization.
4. Go to **Admin > B2B Organizations > Organizations**.
5. Select the custom field in the custom field filter and type any value in the search box.
6. The list returns no results and the `getOrganizations` request fails with _"The 'AND' command is invalid in the filter"_.

## Workaround

Use custom field names without spaces (e.g., "IDSAP" or "id_sap") for fields that need to be searchable.