---
title: "Changing an attachment name won't update it"
slug: changing-an-attachment-name-wont-update-it
status: PUBLISHED
createdAt: 2026-12-02T22:37:18.000Z
updatedAt: 2026-12-02T22:37:18.000Z
contentType: knownIssue
productTeam: Catalog
author: 2mXZkbi0oi061KicTExNjo
tag: Catalog
slugEN: changing-an-attachment-name-wont-update-it
locale: en
kiStatus: Backlog
internalReference: 1491587
---

## Summary

When performing an update on an attachment, if you only change its name, it won't update the attachment.

## Simulation

Create or edit an attachment and only change the attachment's name. If you press to save (or run the API request), it won't update the attachment's name.

## Workaround

Change one more field alongside the attachment's name.