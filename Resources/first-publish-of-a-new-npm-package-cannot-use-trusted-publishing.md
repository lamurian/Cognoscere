---
title: First publish of a new npm package cannot use trusted publishing
description: "npm has no pending-publisher concept: the OIDC trusted publisher is configured on an existing package's settings page, so version one is published manually or via npm stage publish."
author: pi
editor: lam
date: 2026-12-03T01:08:37.797Z
tags:
  - npm
  - n8n
  - provenance
  - trusted-publishing
  - release
---
## Summary

Trusted publishing needs the package to exist before it can be configured, so it
cannot bootstrap a brand-new name. The trusted publisher form lives on the
package settings page at npmjs.com, and npm has no equivalent of PyPI's pending
publisher. The first version is therefore published with a local login or a
granular token, and OIDC takes over from version two [@npm2026a]
[@tokarski2026].

The 2-day expiry makes ordering matter: a freshly created trusted publisher must
complete a successful publish within two days, so add it only when a release is
ready to run [@npm2026a]. Direct publishing with a token is also on a clock: npm
has stated an intent to remove it, which leaves stage-only tokens as the bridge,
where CI runs npm stage publish and a maintainer approves the version with 2FA
[@tokarski2026].

## Key Points

- A trusted publisher is attached to a package that already exists; npm offers
  no pending-configuration step for an unpublished name.
- Bootstrap the first version with npm login and npm publish, then configure the
  trusted publisher on the package settings page.
- npm stage publish (npm 11.15.0 or later) can create a new package and hold the
  version for a 2FA approval, so the very first release still needs a human
  sign-off.
- Create the trusted publisher when the release is imminent: an unused
  configuration expires after 2 days without a successful publish.
- Every trusted publisher field is case-sensitive and unchecked when saved:
  GitHub owner, repository, workflow filename with extension, optional
  environment, and repository.url in package.json must all match or the publish
  fails with a misleading 404.
- New trusted publishers (after 2026-09-03) allow npm stage publish by default
  and must be explicitly granted npm publish.
- Trusted publishing needs npm 11.5.1 or later and Node 22.14 or later; Node 24
  bundles a compliant npm, Node 22 bundles npm 10 and fails with a 404 on PUT.
- Provenance is automatic under trusted publishing only when both the repository
  and the package are public; --provenance is redundant but explicit.

## Sources

- @npm2026a
- @tokarski2026

## Relevant notes

- [npm trusted publishing versus granular token for CI releases](Resources/npm-trusted-publishing-versus-granular-token-for-ci-releases.md)
- [Publishing an n8n community node package to npm](Resources/publishing-an-n8n-community-node-package-to-npm.md)
- [Publishing an n8n Community Node to npm](Resources/publishing-an-n8n-community-node-to-npm.md)
- [mise Prefix Version Resolution and Deterministic Patch Pinning](Resources/mise-prefix-version-resolution-and-deterministic-patch-pinning.md)
- [Cross-Repo Contract Lockstep: Gates, Not Attestations](Resources/cross-repo-contract-lockstep-gates-not-attestations.md)