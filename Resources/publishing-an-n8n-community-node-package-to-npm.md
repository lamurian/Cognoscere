---
title: Publishing an n8n community node package to npm
description: 'Shipping an n8n community node on npm: naming, keyword and n8n block rules, verification/provenance requirements, trusted publishing setup, and how self-hosted n8n installs it.'
author: pi
editor: lam
date: 2026-11-30T14:23:06.902Z
tags:
  - n8n
  - npm
  - packaging
  - provenance
  - trusted-publishing
---
## Summary

Community nodes are plain npm packages; n8n only discovers and installs them
from a registry. The package must be named n8n-nodes-<name> or
@<scope>/n8n-nodes-<name>, carry the keyword n8n-community-node-package, and
list every node and credential path in a top-level n8n field of package.json
[@nn2026].

Distribution quality is a separate axis from discovery: any public npm package
matching those rules installs on a self-hosted instance as an unverified
package, whereas the n8n Creator Portal review that makes a node browsable in
the nodes panel requires additional technical and UX guidelines, a README, and
(for submissions from 2026-05-01) a publish through GitHub Actions with a
provenance statement [@nn2026].

npm trusted publishing replaces long-lived tokens with OIDC: the workflow needs
id-token: write, npm CLI 11.5.1 or newer on Node 22.14 or newer, and a
package-level configuration whose repository owner, repository name and workflow
filename match exactly. Provenance attestations are generated automatically for
public packages built in public repositories; a new trusted publisher
configuration must complete its first successful publish within 2 days or it
expires [@npm2026].

Self-hosted n8n installs a community package four ways: the nodes panel
(verified nodes only), Settings > Community Nodes in the GUI (any npm package,
by name with an optional version or dist-tag), a manual npm install into
~/.n8n/nodes (queue mode and private packages), and N8N_COMMUNITY_PACKAGES for
bootstrapping an instance from a fixed package list; a dist-tag is resolved once
at install time and later updates compare semver versions, not tags. Unverified
packages are not available on n8n cloud.

## Key Points

- Package name must start with n8n-nodes- or @<scope>/n8n-nodes-; include the
  n8n-community-node-package keyword; put node and credential entry points in
  package.json's n8n field [@nn2026].
- Publishing to npm is all that is needed for a self-hosted instance to install
  an unverified package; Creator Portal verification is optional and
  additionally requires provenance-based publishing from GitHub Actions
  [@nn2026].
- Verified-node submissions from 2026-05-01 on must be published by a GitHub
  Actions workflow with a provenance statement; local publishes are rejected for
  verification [@nn2026].
- Trusted publishing needs npm >= 11.5.1 and Node >= 22.14, permissions
  id-token: write and contents: read, the workflow filename configured on
  npmjs.com, and repository.url in package.json matching the GitHub repository
  [@npm2026].
- Provenance is automatic under trusted publishing for a public package from a
  public repository; it can be disabled with provenance=false, which is only
  worth doing when a consumer cannot handle attestations [@npm2026].
- A trusted publisher configuration expires if it does not complete a successful
  publish within 2 days, so set it up when the first release is ready to go
  [@npm2026].
- GUI installs take a name plus optional version or dist-tag, and the dist-tag
  is resolved once: a pre-release published under next must be reinstalled to
  move to latest later.
- Pinned production installs use N8N_COMMUNITY_PACKAGES with an exact version
  and the npm dist.integrity checksum; upgrades change version and checksum
  together.

## Sources

- @nn2026
- @npm2026

## Relevant notes

- [Publishing an n8n Community Node to npm](Resources/publishing-an-n8n-community-node-to-npm.md)
- [Managing Bruno CLI via Mise](Resources/managing-bruno-cli-via-mise.md)
- [Pi vs Goose Extensibility: In-Process Hooks vs MCP Subprocesses](Resources/pi-vs-goose-extensibility-in-process-hooks-vs-mcp-subprocesses.md)
- [Survey-Based Data Sources for Political Trust Measurement](Resources/survey-based-data-sources-for-political-trust-measurement.md)
- [LeapSpace (Elsevier): Mechanism, Model Strategy, and Free Tier](Resources/leapspace-elsevier-mechanism-model-strategy-and-free-tier.md)