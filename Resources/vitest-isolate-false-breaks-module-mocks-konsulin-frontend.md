---
title: Vitest isolate:false breaks module mocks (Konsulin frontend)
description: Measured evidence that isolate:false makes vi.mock on shared modules desync from the cached module graph, plus the run-time cost profile of the 536-file suite.
author: pi
editor: lam
date: 2026-12-04T01:47:12.664Z
tags:
  - testing
  - javascript
  - typescript
  - performance
  - nextjs
review_interval: 180
---
## Summary

Konsulin frontend runs 536 Vitest files (341 jsdom, 195 node). The unit project
in vitest.config.ts sets isolate: false for speed. That option shares the module
registry across test files while vi.mock factories stay per-file, so a file that
mocks a module already imported by a cached module gets a fresh mock instance
while the cached module keeps the first one.

Deterministic repro on this repo: running
src/services/__tests__/role-profiles.test.ts and
role-profiles.role-coded.test.ts in one worker fails the second file with
TypeError reading 'post' of undefined, because role-profiles.ts holds the first
file's getAPI mock while the test sets a return value on its own instance. The
same mechanism breaks resolveActiveRole.test.ts (redirect-intent and
services/api mocks) and indexeddb-clear.test.ts. Which file loses depends on
worker scheduling, so the failure looks flaky.

Full suite with isolate enabled: 3815 tests, 0 failures. Unit project cost of
restoring isolation is 10.4s to 36.2s (import 47s to 143s cumulative); roughly
+26s on a 5 minute run. Running the dom project with --no-isolate is not an
option: 106 failures.

## Key Points

- Measured full run: 317s wall on 8 cores, 34m39s user. Cumulative phases:
  environment 859s, import 851s, setup 95s, transform 41s, tests 208s. About 90
  percent is per-file fixed cost, not assertions.
- jsdom environment costs about 0.76s per file alone (node import of jsdom
  766ms, DOM creation 144ms) and about 2.3s per file under 8-way contention (67s
  over 29 files in src/components/__tests__). 341 jsdom files times that is
  roughly the whole environment bucket.
- Worker scaling on the same 29 dom files: 1 worker 96.6s, 4 workers 39.9s, 8
  workers 32.3s. pool=threads was slower (44.7s vs 32.3s), so forks plus more
  workers wins.
- Only 11 of 341 .tsx tests do not call render or renderHook, so moving non-DOM
  tests to the node project recovers about 25s of CPU, not minutes.
- Median per-file span is 216ms and the top 10 files are 12 percent of the total
  span, so no single slow test explains the run: file count times fixed overhead
  does.
- Secondary options to measure: happy-dom for the dom project, fewer jsdom
  files, and CI sharding (vitest --shard) for the full gate.

## Relevant notes

- [CJS-ESM Interop Double-Wrapping Fix in Next.js Dynamic Import](Resources/cjs-esm-interop-double-wrapping-fix-in-next-js-dynamic-import.md)
- [Vite-Based Single-Page Applications: Definition and Architecture](Resources/vite-based-single-page-applications-definition-and-architecture.md)
- [ThunderHooks: Go+HTMX+SQLite SaaS on a Free-Tier VM](Resources/thunderhooks-go-htmx-sqlite-saas-on-a-free-tier-vm.md)
- [SuperTokens: Open-Source Authentication Architecture](Resources/supertokens-open-source-authentication-architecture.md)
- [Hatchet: Durable Task Orchestration Engine in Go](Resources/hatchet-durable-task-orchestration-engine-in-go.md)