---
title: 'When deleting routes from the routes.json file they are not deleted from the UI'
slug: when-deleting-routes-from-the-routesjson-file-they-are-not-deleted-from-the-ui
status: PUBLISHED
createdAt: 2025-01-31T23:06:29.000Z
updatedAt: 2026-12-22T17:13:38.000Z
contentType: knownIssue
productTeam: CMS
author: 2mXZkbi0oi061KicTExNjo
tag: CMS
slugEN: when-deleting-routes-from-the-routesjson-file-they-are-not-deleted-from-the-ui
locale: en
kiStatus: Backlog
internalReference: 1172460
---

## Summary

When a route declared in the theme's `routes.json` file is removed or renamed, it may still be listed in ****Admin > CMS > Pages**** if the page was previously saved through the admin. The page cannot be deleted through the UI, since the delete option is not available for routes declared by apps.

## Simulation

1. Declare a route in your theme's `routes.json` file and release the theme.
2. In the admin, open the page under **CMS > Pages**, change its title or meta tags, and save.
3. Remove the route from `routes.json`, or rename its key while keeping the same path, then release and install the new theme version.
4. Go back to **CMS > Pages**: the old route is still listed. If the key was renamed, both the old and new routes are listed under the same path.



The new route does not inherit the title and meta tags saved in the old one.

## Workaround

Open a ticket with VTEX Support requesting the removal of the outdated route, informing:
- The URL of the page in the admin.


If the route was renamed, save a copy of the old page's title and meta tags so you can apply them to the new one after removal.