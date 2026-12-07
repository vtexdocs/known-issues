---
title: 'Payment back to Authorizing after authorization timeout'
slug: payment-back-to-authorizing-after-authorization-timeout
status: PUBLISHED
createdAt: 2026-12-07T19:16:14.000Z
updatedAt: 2026-12-07T19:21:50.000Z
contentType: knownIssue
productTeam: Payments
author: 2mXZkbi0oi061KicTExNjo
tag: Payments
slugEN: payment-back-to-authorizing-after-authorization-timeout
locale: en
kiStatus: Backlog
internalReference: 1493318
---

## Summary

In Payment Provider Protocol flows, the connector can send the `approved` callback while the gateway's authorization request is still waiting for the connector's response. The callback moves the payment to `Authorized` and the transaction to `Approved`. If the original request then times out (30 s), the gateway saves an outdated copy of the payment over the callback's update. The payment goes back to `Authorizing` without `tid`/`nsu`, while the transaction stays `Approved`, so the invoice never triggers the capture.

## Simulation

It is not possible to simulate.

## Workaround

No workaround available at this time.