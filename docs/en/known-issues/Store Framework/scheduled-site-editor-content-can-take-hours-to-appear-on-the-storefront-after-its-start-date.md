---
title: 'Scheduled Site Editor content can take hours to appear on the storefront after its start date'
slug: scheduled-site-editor-content-can-take-hours-to-appear-on-the-storefront-after-its-start-date
status: PUBLISHED
createdAt: 2026-12-02T17:10:56.000Z
updatedAt: 2026-12-02T20:30:02.000Z
contentType: knownIssue
productTeam: Store Framework
author: 2mXZkbi0oi061KicTExNjo
tag: Store Framework
slugEN: scheduled-site-editor-content-can-take-hours-to-appear-on-the-storefront-after-its-start-date
locale: en
kiStatus: Backlog
internalReference: 1491333
---

## Summary

When a Site Editor block has a content version scheduled to start at a given date and time, the storefront can keep showing the previous version for several hours after that time (up to about 6 to 7 hours).

The behavior is intermittent: some requests, devices, or browsers show the new version while others still show the old one. The page stays stale until content on that page is saved in Site Editor. In the cases we could check, the page was fixed after a save, not on its own. The scheduling itself is correct. Site Editor and the myvtex environment show the new version at the scheduled time. The delay happens on the store's own domain.

## Simulation

We could not reproduce this in a test store: on myvtex and in workspaces the switch happens on time. The steps below describe what is observed on affected stores with their own domain and regular traffic.


1. In Site Editor, open a page in master (for example, the Home) and select a block that supports content versions.
2. Create version A, active now, with an end date about 30 minutes ahead.
3. Create version B with a start date equal to version A’s end date.
4. Before the switch, open the public storefront page a few times so it gets rendered with version A.
5. After the switch time, repeatedly open the public page over the following hours in incognito windows and on different devices. Some responses keep showing version A, even with `x-router-cache: MISS` and a low age, while others show version B.
6. In Site Editor, open version B, change its name and click Save. Expected: the public page moves to version B. The time this takes has not been measured yet.

## Workaround

After each scheduled switch:


1. In Site Editor, reload the page, open the block and its versions list.
2. Click the card of the version that just started (shown as ACTIVE) to open its form.
3. Change the version name, the field at the top of the form. Save is only enabled after a real change; typing and deleting a character in the content is not enough.
4. Click Save. Do not change anything in the Visibility section. The version keeps its start and end dates.
5. Check the public page in an incognito window and allow up to 10 minutes. If another block is still old, repeat on that block.


Do not use Activate from the three-dot menu on a scheduled version. It removes the version's start and end dates, puts it live immediately and deactivates the version that was live. The deactivated version keeps showing as SCHEDULED in the versions list, but it is no longer shown to visitors.

Notes:

On the version that is ACTIVE by date, Activate is disabled. That is expected.
The save sets other versions of the same block that had already started to inactive. This has no effect on the version that just ended. If the block has a version with no dates used as a fallback, check it after the save.