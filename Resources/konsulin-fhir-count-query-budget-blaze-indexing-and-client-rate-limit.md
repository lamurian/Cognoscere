---
title: 'Konsulin FHIR Count-Query Budget: Blaze Indexing and Client Rate Limit'
description: Blaze indexes QuestionnaireResponse _tag and authored, so count queries are cheap server-side; the real constraint is a 10 req/s edge limit and the frontend's own 5 req/s limiter.
author: pi
editor: lam
date: 2026-12-10T15:47:07.107Z
tags:
  - fhir
  - blaze
  - performance
  - rate-limiting
  - konsulin
---
## Summary

Verified against the production stack (api.konsulin.care, Blaze 1.11.0) and a
local Blaze 1.7.0 container that the FHIR search parameters the researcher
dashboard relies on are declared and therefore indexed: _tag (token, meta.tag)
is a rest-level global search parameter, authored (date) is declared per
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

## Key Points

- Adding weekly buckets to a trend query is O(weeks) in requests, not O(weeks x
  studies), because study ids are joined into one _tag comma OR-list.
- Each bucket is a narrower authored window than the existing this-week query,
  so per-request server cost is equal or lower than what the page already pays.
- A teacher-page cost model: an 8-card researcher home already issues roughly 26
  count queries (2 trend plus 3 per card) and takes about 5.2 s to fill at the
  client's sustained 5 req/s; an 8-week sparkline adds 6 requests, about 1.2 s
  more.
- Client budget, not backend load, is the reason to prefer a single aggregated
  history query over per-week count requests.
- Deployment drift: docker-compose.yml and docker-compose.ci.yml both pin
  samply/blaze:latest while production reports 1.11.0; the local dev container
  reported 1.7.0.
- Production declares the _total search parameter, so exact totals are available
  and no estimate-mode handling is needed.

## Sources

- @thesamplycommunity2026

## Relevant notes

- [Vitest isolate:false breaks module mocks (Konsulin frontend)](Resources/vitest-isolate-false-breaks-module-mocks-konsulin-frontend.md)
- [SATUSEHAT Platform FHIR API — Kemenkes HIE](Resources/satusehat-platform-fhir-api-kemenkes-hie.md)
- [Crossref REST API: Endpoints, Metadata, and Redistribution Licensing](Resources/crossref-rest-api-endpoints-metadata-and-redistribution-licensing.md)
- [OpenCitations Index API v2: Citation-Graph Operations, Records, and Access](Resources/opencitations-index-api-v2-citation-graph-operations-records-and-access.md)
- [FHIR CBOR Serialization for Constrained Networks](Resources/fhir-cbor-serialization-for-constrained-networks.md)