---
title: 'Scheduled Site Editor content can take hours to appear on the storefront after its start date'
slug: scheduled-site-editor-content-can-take-hours-to-appear-on-the-storefront-after-its-start-date
status: PUBLISHED
createdAt: 2026-12-02T17:10:56.000Z
updatedAt: 2026-12-02T17:10:56.000Z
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

When a Site Editor block has a content version scheduled to start at a given date and time, the storefront can keep showing the previous version for several hours after that time (up to about 6 to 7 hours). The behavior is intermittent:

- some requests, devices, or browsers show the new version while others still show the old one;
- the page recovers on its own after a few hours;
- it recovers right away when any content is saved on the page in Site Editor.

The scheduling itself is correct. Site Editor and the myvtex environment show the new version at the scheduled time.

## Simulation

1. In Site Editor, open a page in master (for example, the Home) and select a block that supports content versions.
2. Create version A, active now, with an end date about 30 minutes ahead.
3. Create version B with a start date equal to version A’s end date.
4. Before the switch, open the public storefront page a few times so it gets rendered with version A.
5. After the switch time, repeatedly open the public page over the following hours in incognito windows and on different devices. Some responses keep showing version A, even with `x-router-cache: MISS` and a low age, while others show version B.
6. In Site Editor, open version B and click Save without changes. Within a few minutes, every response shows version B.

## Workaround

After each scheduled switch:


1. In Site Editor, open the block and its versions list.
2. Open the version that just started (shown as ACTIVE) and click Save without making changes. This keeps the version’s dates and refreshes the page.
3. Check the public page in an incognito window and allow up to 10 minutes.


Do not use Activate from the three-dot menu. It removes the version’s start and end dates, so the version never expires and the rest of the schedule is affected.