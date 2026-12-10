---
title: 'Konsulin FHIR Count-Query Budget: Blaze Indexing and Client Rate Limit'
description: Blaze indexes QR _tag and authored, so counts are cheap server-side; limits are 10 req/s at the edge and 5 req/s client-side. A batch bundle collapses N counts into one token.
author: pi
editor: lam
date: 2026-12-10T16:03:17.414Z
tags:
  - fhir
  - blaze
  - performance
  - rate-limiting
  - konsulin
---
## Summary

Verified against the production stack (api.konsulin.care, Blaze 1.11.0) and a
local Blaze 1.7.0 container that the search parameters the researcher dashboard
relies on are declared and therefore indexed: _tag (token, meta.tag) is a
rest-level global search parameter, authored (date) is declared per
QuestionnaireResponse, and _summary is supported. The Konsulin Go API does not
store QuestionnaireResponses itself;
internal/app/services/fhir_spark/questionnaire_responses is a thin HTTP proxy to
Blaze, so there is no ORM table or missing index to add on the application side.

Server-side cost of a count query scales with the number of matching resources,
not with store size. Blaze documents counting at roughly 1 to 8 million
resources per second, independent of the total number of resources held in the
database [@thesamplycommunity2026]. Local counts returned in 1 to 3 ms;
production round trips measured 280 to 450 ms, dominated by network and the
edge.

The binding constraint is not Blaze but the 10 requests per second per client
limit at the edge. A burst of 12 parallel count queries against production
produced 10 successes and 2 HTTP 429 responses, with x-ratelimit-limit 10,
x-ratelimit-remaining decrementing per request and x-ratelimit-reset equal to
the current second. The frontend already compensates: src/lib/request-limiter.ts
self-throttles to a 5 request burst, 5 per second sustained, 3 in flight, and
marks every _summary=count URL as background priority so aggregate counts never
delay interactive requests; src/services/api.tsx pauses the whole queue on a
429.

Because a FHIR batch bundle is one HTTP request, it collapses N per-week count
queries into a single rate-limit token: the same eight weeks that would cost six
extra tokens as separate GETs cost one as a batch. The tradeoff is an
all-or-nothing transport, since the existing GET retry policy does not cover
POST, and Blaze still performs the full server-side work.

## Key Points

- Adding weekly buckets to a trend query is O(weeks) in requests, not O(weeks x
  studies), because study ids are joined into one _tag comma OR-list.
- Each bucket is a narrower authored window than the existing this-week query,
  so per-request server cost is equal or lower than what the page already pays.
- A cost model for the researcher home: an 8-card page already issues roughly 26
  count queries (2 trend plus 3 per card) and takes about 5.2 s to fill at the
  client's sustained 5 req/s; an 8-week sparkline as per-week GETs adds 6
  requests (about 1.2 s), but as a single batch bundle it adds exactly 1.
- FHIR batch bundles are declared on both dev and production Blaze (rest
  interactions include batch and transaction), and POST /fhir is already the
  established write path in the frontend (research/edit/submit-helpers.ts,
  profile/multi-role-sync.ts), so a read-only batch needs no new transport.
- Measured on production: 8 and 9 GET entries with _summary=count inside one
  batch returned 200 batch-response with per-entry total values, consumed one
  x-ratelimit token, and took 320 to 540 ms for a 7 to 8 KB response. Entry
  order is preserved, so week windows align by index.
- An entry with an invalid search value returns a per-entry 400 plus
  OperationOutcome inside a 200 batch-response, but an entry naming an unknown
  resource type fails the whole request with 401 from the Go auth middleware
  (internal/app/delivery/http/middlewares/auth.go), because the proxy resolves
  the caller role from the entry URLs before forwarding.
- Batch is a POST, so shouldRetryRequest in src/lib/api-retry.ts never retries
  it: only method GET qualifies for the 429 and 5xx backoff. One transient proxy
  500 with dev_message 'Post http://blaze:8080/fhir: EOF' was observed and did
  not reproduce, so a batch-backed widget needs its own failure handling.
- priorityOf in src/services/api.tsx marks a request background only when the
  URL contains _summary=count, so a batch goes to POST /fhir with no such marker
  and would run at interactive priority ahead of the card counts.
- Deployment drift: docker-compose.yml and docker-compose.ci.yml both pin
  samply/blaze:latest while production reports 1.11.0; the local dev container
  reported 1.7.0.

## Sources

- @thesamplycommunity2026

## Relevant notes

- [Vitest isolate:false breaks module mocks (Konsulin frontend)](Resources/vitest-isolate-false-breaks-module-mocks-konsulin-frontend.md)
- [SATUSEHAT Platform FHIR API — Kemenkes HIE](Resources/satusehat-platform-fhir-api-kemenkes-hie.md)
- [Crossref REST API: Endpoints, Metadata, and Redistribution Licensing](Resources/crossref-rest-api-endpoints-metadata-and-redistribution-licensing.md)
- [OpenCitations Index API v2: Citation-Graph Operations, Records, and Access](Resources/opencitations-index-api-v2-citation-graph-operations-records-and-access.md)
- [FHIR CBOR Serialization for Constrained Networks](Resources/fhir-cbor-serialization-for-constrained-networks.md)