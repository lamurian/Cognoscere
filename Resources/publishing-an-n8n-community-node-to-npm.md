---
title: Publishing an n8n Community Node to npm
description: Requirements, verified vs unverified review, npm publish and provenance from GitHub Actions, and the three ways a self-hosted n8n installs community packages.
author: pi
editor: lam
date: 2026-11-30T14:12:19.206Z
tags:
  - n8n
  - npm
  - nodejs
  - automation
  - self-hosting
  - github-actions
  - environment-variables
---
## Summary

A community node is an ordinary npm package that n8n recognises through its name
convention, the n8n-community-node-package keyword, and an n8n block in
package.json pointing at compiled node and credential files. Verification,
provenance and install flags layer on top of those four facts.

The unverified path is open: publish to npm and tell the self-hosted user the
name. The verified path is an n8n review submitted through creators.n8n.io and
imposes strict mode, clean lint and scan runs, zero runtime dependencies, MIT
licence, a public repository and publication from GitHub Actions with
provenance.

Self-hosted installation is either GUI-based or declarative via
N8N_COMMUNITY_PACKAGES, which reconciles on every startup and can pin a SHA-512
tarball checksum. Recent n8n releases flipped unverified packages to off by
default.

## Key Points

- Name must be n8n-nodes-<name>, or scope-prefixed n8n-nodes-<name>; lowercase,
  digits, hyphens, unique.
- Keyword n8n-community-node-package is mandatory; without it n8n never lists
  the package.
- package.json n8n block: n8nNodesApiVersion 1, nodes and credentials arrays of
  dist/*.node.js and *.credentials.js paths, plus strict.
- strict enforces community ESLint rules and verification constraints; the
  n8n-node CLI scaffold sets it.
- n8n-workflow goes in peerDependencies; verified nodes need zero runtime
  dependencies and no runtime env or file access.
- Build so dist/ is in the tarball; check with npm pack --dry-run before
  releasing.
- Scoped names are allowed but default to restricted, so publish with --access
  public or n8n cannot fetch the package.
- Pre-releases: --tag beta plus a prerelease semver; some 2.x builds reject a
  bare dist-tag with Invalid version.
- A GUI install using a dist-tag resolves it once to a semver; later updates
  compare semver, not the tag.
- Promote with npm dist-tag add instead of re-publishing.
- Verification requires GitHub Actions: contents read, id-token write, then npm
  publish --access public --provenance.
- Prefer an npm Trusted Publisher over a token and leave NODE_AUTH_TOKEN unset,
  or npm takes the legacy path.
- n8n-io/n8n-nodes-starter ships a publish.yml covering both token and OIDC
  variants.
- Verified nodes are reviewed via creators.n8n.io, appear in the nodes panel and
  install on n8n Cloud; unverified ones live only on npm and only self-hosted.
- Self-check with npm run lint and the scan-community-package scanner before
  releasing.
- GUI install needs N8N_COMMUNITY_PACKAGES_ENABLED plus
  N8N_UNVERIFIED_PACKAGES_ENABLED=true for unverified packages; the not vetted
  error is that missing flag.
- N8N_COMMUNITY_PACKAGES is a JSON array of name plus optional version and
  checksum; inline name@version is allowed but conflicting versions are
  rejected.
- checksum is the SHA-512 of the resolved tarball (npm dist.integrity), needs
  version set, and mismatch fails with Checksum verification failed.
- Unverified packages need an explicit checksum; only verified ones get it
  auto-resolved from the vetted registry.
- MANAGED_BY_ENV=true makes the list authoritative, uninstalling anything not
  listed and making the GUI page read-only.
- Fallback: npm install inside ~/.n8n/nodes, which bypasses version and checksum
  handling.
- n8n 3.x disables unverified community nodes by default, so they stop loading
  until the opt-in flag is set.

## Relevant notes

- [Paseo Workflow Fit: ADR-Driven TDD Pipeline with Quality Gates — Executive Summary](Resources/paseo-workflow-fit-adr-driven-tdd-pipeline-with-quality-gates-executive-summary.md)
- [Kandev: Go Server-First ADE with Phone Access](Resources/kandev-go-server-first-ade-with-phone-access.md)
- [Managing Bruno CLI via Mise](Resources/managing-bruno-cli-via-mise.md)
- [Firecrawl Memory Limits Under Heavy Load](Resources/firecrawl-memory-limits-under-heavy-load.md)
- [remote-pi: Native Mobile App for Pi Coding Agent](Resources/remote-pi-native-mobile-app-for-pi-coding-agent.md)