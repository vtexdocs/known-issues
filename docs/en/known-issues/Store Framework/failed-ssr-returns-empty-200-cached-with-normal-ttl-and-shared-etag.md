---
title: 'Failed SSR returns empty 200 cached with normal TTL and shared ETag'
slug: failed-ssr-returns-empty-200-cached-with-normal-ttl-and-shared-etag
status: PUBLISHED
createdAt: 2026-11-30T22:50:58.000Z
updatedAt: 2026-11-30T22:51:48.000Z
contentType: knownIssue
productTeam: Store Framework
author: 2mXZkbi0oi061KicTExNjo
tag: Store Framework
slugEN: failed-ssr-returns-empty-200-cached-with-normal-ttl-and-shared-etag
locale: en
kiStatus: Backlog
internalReference: 1490459
---

## Summary

When server-side rendering (SSR) fails in vtex.render-server, the response is still HTTP 200, but the render container is empty and the SEO head tags (title, canonical, meta robots) are missing. This response is cached as a normal page:


- **Cache TTL:** the response gets the standard public cache headers (for example, s-maxage=60, stale-while-revalidate=1200) instead of the shorter fallback TTL. The cache middleware runs before render, and headers are sent before SSR finishes, so the fallback flag is never applied. The router and CloudFront keep the empty shell, including as stale content, after SSR recovers. In observed cases, it lasted about 19 minutes.
- **ETag:** the empty shell and the full page share the same ETag, because the ETag comes from dependency versions, not the body. A conditional request can then get a 304 and keep the empty copy.


Search engines can index these pages, which causes "Duplicate, user did not select canonical" in Search Console.

Expected: a failed SSR response should not be cached as a regular 200. It should not be cached, or it should get a minimal TTL and its own ETag.

## Simulation

1. On an account using vtex.render-server with render-to-string, request a product or category page repeatedly without cookies. SSR failures are intermittent.
2. When a response falls back, confirm: the render container is empty, the title and canonical tags are missing, Cache-Control is public with s-maxage=60, and the ETag matches the full page.
3. Check x-router-cache and x-cache on later requests. The empty shell is served from cache, including as STALE_WHILE_REVALIDATE.
4. Send a request with If-None-Match set to that ETag. The response is 304.
5. In a test environment, force the fallback by making render exceed the SSR timeout.

## Workaround

Invalidating the affected URLs clears the empty shell. This is temporary, because the problem returns when SSR fails again. Also add folds to the store theme code would help SSR.