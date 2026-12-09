---
title: 'Pickup point options in the checkout shows even inactive or invalid options'
slug: pickup-point-options-in-the-checkout-shows-even-inactive-or-invalid-options
status: PUBLISHED
createdAt: 2021-01-27T19:32:01.000Z
updatedAt: 2026-12-10T00:10:27.000Z
contentType: knownIssue
productTeam: Logistics
author: 2mXZkbi0oi061KicTExNjo
tag: Logistics
slugEN: pickup-point-options-in-the-checkout-shows-even-inactive-or-invalid-options
locale: en
kiStatus: Fixed
internalReference: 328464
---

## Summary

In the checkout pickup point modal, the options shown in gray are pickup points near the shopper's address that weren't calculated as a shipping option for the cart. This list used to include pickup points that had been deactivated in the store's Logistics settings, so shoppers could see options the store had turned off.

Now the checkout pickup point list returns **only** active pickup points. Deactivated ones are no longer shown in the modal.

**Note**: the pickup point list in the modal doesn't consider the sales channel. Active pickup points near the shopper's address can be listed in gray even if they aren't available for the current sales channel.

## Simulation

To have a store with some pickups deactivated and/or unrelated to the current sales channel.

## Workaround

No action is required from the store.