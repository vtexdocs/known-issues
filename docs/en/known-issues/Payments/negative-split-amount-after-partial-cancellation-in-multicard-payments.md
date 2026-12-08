---
title: 'Negative split amount after partial cancellation in multi-card payments'
slug: negative-split-amount-after-partial-cancellation-in-multicard-payments
status: PUBLISHED
createdAt: 2026-12-08T23:21:01.000Z
updatedAt: 2026-12-08T23:21:01.000Z
contentType: knownIssue
productTeam: Payments
author: 2mXZkbi0oi061KicTExNjo
tag: Payments
slugEN: negative-split-amount-after-partial-cancellation-in-multicard-payments
locale: en
kiStatus: Backlog
internalReference: 1493881
---

## Summary

In transactions with payout split on capture paid with more than one card, a partial cancellation before capture is deducted from the smaller card. When the gateway divides each recipient's amount between the cards, it still uses the cards' original values. The last card can then get a negative amount for a recipient, the connector does not capture it, and the transaction stays in `Settling`.

## Simulation

1. Use a Payment Provider Protocol connector with `allowsSplit: onCapture` and payout split enabled.
2. Place a marketplace order with items from the marketplace and from a seller, paid with two cards (e.g. marketplace item 130.00 and seller item 70.00, paid with 120.00 and 80.00).
3. Before capture, partially cancel the order (e.g. 60.00 of the marketplace item). The cancellation is deducted from the smaller card.
4. Invoice the order and check the settlement requests sent to the connector. The smaller card carries a negative amount for one recipient (e.g. 42.00 / 78.00 on the 120.00 card and 28.00 / -8.00 on the remaining 20.00).


The negative amount depends on the values: it appears when a recipient's share on the larger card exceeds its total after the cancellation.

## Workaround

No workaround available at this time.