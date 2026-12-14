---
title: npm trusted publishing versus granular token for CI releases
description: Requirements, gotchas and sunset rules when choosing npm OIDC trusted publishing or a granular token for GitHub Actions releases.
author: pi
editor: lam
date: 2026-12-14T00:51:24.087Z
tags:
  - npm
  - release-automation
  - supply-chain
  - github-actions
  - provenance
---
## Summary

Trusted publishing (OIDC) and a granular token plus --provenance both produce
provenance attestations, but they differ in setup cost, failure modes and
remaining lifetime. Prefer trusted publishing for a public package built from a
public repository on GitHub-hosted runners.

Trusted publishing needs npm CLI 11.5.1+ and Node 22.14.0+, so the publish job
pins a newer Node than the package engines floor. The npm CLI detects an OIDC
environment before falling back to traditional tokens, so setup-node with
registry-url is not by itself a blocker.

Token publishing is on a retirement path: legacy tokens were removed in November
2025 and direct publishing with granular bypass-2FA tokens is scheduled for
removal in January 2027 in favour of stage-only tokens plus maintainer approval.

## Key Points

- Provenance is generated automatically under trusted publishing; the
  --provenance flag belongs to the token path (npm CLI 9.5.0+, id-token: write,
  public repository).
- Provenance requires a public repository even for a public package; private
  repositories get no attestation on either path.
- Trusted publishing binds to organisation, repository and the exact workflow
  filename including the .yml extension; a mismatch surfaces only at publish
  time as ENEEDAUTH.
- A new trusted publisher configuration must complete its first successful
  publish within 2 days or it expires and must be deleted and recreated;
  existing connections cannot be edited.
- Configurations created after September 2026 default to stage-publish-only, so
  'npm publish' must be explicitly allowed on the trusted publisher before a
  tag-triggered direct publish works.
- Workflows using workflow_call or workflow_dispatch are validated against the
  calling workflow's name, which commonly breaks the filename match.
- The package repository.url must exactly match the GitHub repository or the
  publish is rejected.
- Under trusted publishing, restrict token access afterwards: set package
  publishing access to disallow tokens and revoke unused automation tokens.
- Granular tokens expire, can leak into logs and grant broader access than
  needed; they also cannot be narrowed to a single workflow.
- Self-hosted runners are unsupported for trusted publishing, and CircleCI gets
  no provenance even under trusted publishing.

## Relevant notes

- [Publishing an n8n Community Node to npm](Resources/publishing-an-n8n-community-node-to-npm.md)
- [Publishing an n8n community node package to npm](Resources/publishing-an-n8n-community-node-package-to-npm.md)
- [Paseo Workflow Fit: ADR-Driven TDD Pipeline with Quality Gates — Executive Summary](Resources/paseo-workflow-fit-adr-driven-tdd-pipeline-with-quality-gates-executive-summary.md)
- [LeapSpace (Elsevier): Mechanism, Model Strategy, and Free Tier](Resources/leapspace-elsevier-mechanism-model-strategy-and-free-tier.md)
- [Managing Bruno CLI via Mise](Resources/managing-bruno-cli-via-mise.md)