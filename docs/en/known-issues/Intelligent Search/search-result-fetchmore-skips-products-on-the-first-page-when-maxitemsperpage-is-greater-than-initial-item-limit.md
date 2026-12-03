---
title: 'Search result "fetchMore" skips products on the first page when "maxItemsPerPage" is greater than initial item limit'
slug: search-result-fetchmore-skips-products-on-the-first-page-when-maxitemsperpage-is-greater-than-initial-item-limit
status: PUBLISHED
createdAt: 2026-12-03T21:20:19.000Z
updatedAt: 2026-12-03T21:20:19.000Z
contentType: knownIssue
productTeam: Intelligent Search
author: 2mXZkbi0oi061KicTExNjo
tag: Intelligent Search
slugEN: search-result-fetchmore-skips-products-on-the-first-page-when-maxitemsperpage-is-greater-than-initial-item-limit
locale: en
kiStatus: Backlog
internalReference: 1492109
---

## Summary

When the first page uses `fetchMore` to render a PLP, `vtex.search-result` first runs a search limited to the predefined item limit of 18, then runs a second search to fetch the remaining products up to the value set in maxItemsPerPage.

The problem appears when maxItemsPerPage is greater than 18 and the search returns more than 18 products: the second search switches to a different pagination scheme. For example, a range of from: 18, to: 47 becomes page=2&count=30, so products at positions 18 through 29 are never returned and are missing from the listing.

## Simulation

1. Open PLP where `maxItemsPerPage` is `50`.
2. Execute the same search via Intelligent Search v1 API.
3. Compare the results.



- **Expected behavior:** In the PLP, search result returns the products from position `18` to `50`, to complete the first page.
- **Actual behavior:** PLP returns products from the position 32. Products from position `18` to `49` are not returned.

## Workaround

The workaround is to set `maxItemsPerPage` to `18` or `36` in the store theme.