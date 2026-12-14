---
title: 'GitHub REST: Fork Sync, Branch Merge, and Cheap Head-SHA Checks'
description: Semantics and status codes of merge-upstream and merges endpoints, 304 rate-limit rules, and cheapest ways to read a branch head SHA.
author: pi
editor: lam
date: 2026-12-11T18:20:52.167Z
tags:
  - github
  - rest-api
  - rate-limit
  - git
---
## Summary

POST /repos/{owner}/{repo}/merge-upstream syncs a branch of a fork with the
upstream repository @github2026. The required body field branch names the fork
branch to update; it is merged from the same-named upstream branch. A 200
returns message, merge_type (fast-forward, merge, or none when already up to
date) and base_branch (upstream owner:branch). A conflict returns 409; other
failures, including a repo that is not a fork, return 422.

POST /repos/{owner}/{repo}/merges merges head into base inside one repository
@github2026. base is the target branch name; head is a branch name or commit
SHA. It returns 201 with the new merge commit, 204 when head is already merged
into base, 409 on merge conflict and 404 when base or head is missing. There is
no owner:branch cross-repo syntax; an upstream SHA only resolves if the object
already exists in the fork, which is why gh repo sync moved to merge-upstream
after 404s @marohni2022.

An authenticated conditional request (If-None-Match with a stored ETag) that
returns 304 does not count against the primary rate limit @docs2026.
Unauthenticated 304s still decrement the limit @unknown2026e.

For a head SHA, GET git/ref/heads/{branch} returns only ref and object.sha,
while GET branches/{branch} also returns the full commit and protection data.
Both cost one request, or nothing on an authenticated 304. git ls-remote over
smart HTTP sits outside the REST quota but needs git credentials for private
repos.

## Key Points

- merge-upstream: branch = fork branch; merge_type fast-forward/merge/none; 409
  conflict; 422 otherwise.
- merges: 201 merged, 204 already merged, 409 conflict, 404 missing base/head;
  same repo only.
- Authenticated 304 responses are free against the primary rate limit.
- Prefer git/ref/heads/{branch} with ETag caching for head-SHA polling.

## Sources

- @github2026
- @marohni2022
- @docs2026
- @unknown2026e

## Relevant notes

- [Paseo Workflow Fit: ADR-Driven TDD Pipeline with Quality Gates — Executive Summary](Resources/paseo-workflow-fit-adr-driven-tdd-pipeline-with-quality-gates-executive-summary.md)
- [Paseo Workflow: PR Revision Cycle with Agents](Resources/paseo-workflow-pr-revision-cycle-with-agents.md)
- [Open-Source Reference Implementations for Citation-Graph Literature Mapping](Resources/open-source-reference-implementations-for-citation-graph-literature-mapping.md)
- [Scaling R Analytics to Production](Resources/scaling-r-analytics-to-production.md)
- [Exporting a Single GGUF Model from Fine-Tuned Checkpoints](Resources/exporting-a-single-gguf-model-from-fine-tuned-checkpoints.md)