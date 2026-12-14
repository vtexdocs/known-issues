---
title: 'XML files with multi-language feature create wrong URL links'
slug: xml-files-with-multilanguage-feature-create-wrong-url-links
status: PUBLISHED
createdAt: 2021-06-28T15:30:31.000Z
updatedAt: 2026-12-14T18:49:17.000Z
contentType: knownIssue
productTeam: Catalog
author: 2mXZkbi0oi061KicTExNjo
tag: Catalog
slugEN: xml-files-with-multilanguage-feature-create-wrong-url-links
locale: en
kiStatus: No Fix
internalReference: 387383
---

## Summary

XML files with multi-language feature create wrong URL links with double `//`.

## Simulation

- Open a XML from the custom domain. Example: `https://storeexample.com/XMLData/file.xml`
- Open the same XML with the `myvtex` domain. Example: `https://storeexample.myvtex.com/XMLData/file.xml`
- Compare the `link` field of the products in both files.



- **Expected behavior:** The field `link` show `/` after the custom domain. Example: `https://storeexample.com/product-name-478/p?idsku=479`
- **Actual behavior:**The field `link` show `//` after the custom domain. Example: `https://storeexample.com//product-name-478/p?idsku=479`

## Workaround

N/A