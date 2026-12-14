---
title: GitHub REST API Rate Limits for User Access Tokens and the Compare Endpoint
description: Primary/secondary REST rate limits for GitHub App user access tokens, 304 conditional request behavior, and compare-commits caps and pagination.
author: pi
editor: lam
date: 2026-12-12T15:00:45.299Z
tags:
  - github
  - rest-api
  - rate-limiting
  - api
  - best-practices
---
## Summary

Requests a GitHub App makes with a user access token (user-to-server) count
against the authorizing user's personal primary limit of 5,000 requests per
hour. That bucket is per user and shared with the user's PATs and other
OAuth/GitHub Apps acting for that user; it is not per app or per IP.
Unauthenticated requests are the only ones keyed to IP (60/hour). Apps owned by
a GitHub Enterprise Cloud org get 15,000/hour for user-to-server calls
@github2026 @githubapps2026.

Conditional GET requests (If-None-Match with ETag, or If-Modified-Since) that
return 304 Not Modified do not count against the primary limit, but only when
sent with a valid Authorization header; unauthenticated 304s still decrement the
quota @github2026 @githubrestcommits2026.

Secondary limits: at most 100 concurrent requests (shared REST and GraphQL); at
most 900 points per minute per REST endpoint (2,000 for GraphQL); at most 90 s
CPU time per 60 s real time (60 s for GraphQL); about 80 content-creating
requests per minute and 500 per hour. GET, HEAD and OPTIONS cost 1 point; POST,
PATCH, PUT and DELETE cost 5. Some endpoints have undisclosed costs. When you
hit one, you get 403 or 429. Honor retry-after if present. Otherwise, if
x-ratelimit-remaining is 0, wait until x-ratelimit-reset. Otherwise wait at
least 1 minute, then back off exponentially @github2026.

GET /repos/{owner}/{repo}/compare/{basehead} has no published special point
cost; it is a 1-point GET. Without page or per_page it returns at most 250
commits. Since 2021 it supports commit pagination via page and per_page. The
files array is capped at 300 changed files and appears only on the first page
when paginating. Large comparisons can time out @githubrestcommits2026
@github2021.

## Key Points

- User-to-server 5,000/h is per user, shared across all apps and tokens for that
  user.
- Authenticated 304 responses are free against the primary limit;
  unauthenticated ones are not.
- Secondary: 100 concurrent, 900 points/min per endpoint, 90 s CPU per minute,
  80 writes/min.
- Compare: 250-commit cap unpaginated, 300-file cap, files only on page 1.

## Sources

- @github2026
- @githubapps2026
- @githubrestcommits2026
- @github2021

## Relevant notes

- [OpenCitations Index API v2: Citation-Graph Operations, Records, and Access](Resources/opencitations-index-api-v2-citation-graph-operations-records-and-access.md)
- [Crossref REST API: Endpoints, Metadata, and Redistribution Licensing](Resources/crossref-rest-api-endpoints-metadata-and-redistribution-licensing.md)
- [Official NotebookLM REST API is enterprise only](Resources/official-notebooklm-rest-api-is-enterprise-only.md)
- [Open-Source Reference Implementations for Citation-Graph Literature Mapping](Resources/open-source-reference-implementations-for-citation-graph-literature-mapping.md)
- [Deploying GGUF Models via Go REST API](Resources/deploying-gguf-models-via-go-rest-api.md)