---
title: Excluding test files from SonarCloud automatic analysis and Codacy
description: SonarCloud automatic analysis ignores sonar-project.properties; use .sonarcloud.properties or Analysis Scope UI. Codacy reads .codacy.yaml exclude_paths and then UI ignore rules stop applying.
author: pi
editor: lam
date: 2026-12-14T12:27:28.082Z
tags:
  - sonarcloud
  - codacy
  - static-analysis
  - go
  - ci
---
## Summary

SonarCloud analyzes the konsulin-api repo through automatic analysis (GitHub
App, no sonar-scanner step in pr.yml). In that mode sonar-project.properties is
ignored and analysis scope comes either from a .sonarcloud.properties file on
the default branch or from Administration > General Settings > Analysis Scope >
Files in the project UI; when both exist the file wins.

The automatic-analysis limitation phrase "wildcard patterns are not allowed"
applies to sonar.sources and sonar.tests, which take comma-separated
directories. Exclusion and inclusion patterns such as **/*_test.go do support
glob wildcards.

Sonar classifies files by project index: api/components/tree?qualifiers=UTS
returned 0 entries for the project while *_test.go files appear under the FIL
(source) qualifier, so test files must be dropped with sonar.exclusions, not
sonar.test.exclusions.

Codacy reads .codacy.yml/.codacy.yaml from the default branch (file must start
with ---). exclude_paths uses Java glob syntax and, per the docs, once the file
exists the ignore rules configured in the Codacy UI no longer apply, so existing
UI ignores must be mirrored into the file.

Sonar security rating maps to vulnerabilities only, not code smells: the
konsulin-api gate failed at D because of one CRITICAL docker:S6470
recursive-COPY finding, while the 33 new code smells and the A maintainability
rating never blocked the gate. Minor vulnerabilities (go:S5332 http://
canonicals) still prevent an A rating, so they must be resolved or marked false
positive to satisfy an "A on new code" gate.

## Key Points

- sonar-project.properties is dead weight under automatic analysis; either
  commit .sonarcloud.properties on the default branch or set Analysis Scope in
  the UI, and keep the two identical because the file overrides the UI.
- Codacy cannot analyze-but-not-gate a path: a 0-new-issues quality gate can
  only be satisfied by exclude_paths (or a relaxed gate threshold), because
  per-engine ignore rules do not remove issues from the gate count.
- Config files only take effect from the default branch, so a PR cannot green
  its own Sonar/Codacy checks by adding them; configure the UI for immediate
  effect and commit the files for durability.
- Sonar issue-level suppression (false positive / won't fix) lives in the UI
  audit trail; .sonarcloud.properties does not support
  sonar.issue.ignore.multicriteria.
- //NOSONAR comment suppresses every issue on a line and is discouraged by
  Sonar's own docs for anything but narrow, documented false positives.

## Relevant notes

- [govulncheck remediation playbook for the Konsulin backend](Areas/govulncheck-remediation-playbook-for-the-konsulin-backend.md)
- [Vite-Based Single-Page Applications: Definition and Architecture](Resources/vite-based-single-page-applications-definition-and-architecture.md)
- [Bruno CLI External Environment Variable Injection](Resources/bruno-cli-external-environment-variable-injection.md)
- [Go Stdlib CVEs in Static Binaries vs Builder Image CVEs](Resources/go-stdlib-cves-in-static-binaries-vs-builder-image-cves.md)
- [Go Pre-commit Hooks](Resources/go-pre-commit-hooks.md)