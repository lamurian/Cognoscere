---
title: govulncheck remediation playbook for the Konsulin backend
description: 'How stdlib and indirect-module findings from the blocking govulncheck gate are cleared: go.mod go directive is the toolchain source of truth, indirect deps need explicit go get.'
author: pi
editor: lam
date: 2026-12-13T15:47:14.816Z
tags:
  - go
  - security
  - govulncheck
  - dependencies
  - ci
---
## Summary

The blocking govulncheck gate reports two distinct classes of finding: Go
standard library vulnerabilities tied to the toolchain patch version, and module
vulnerabilities in imported packages. Fixing only one class never clears the
gate, because stdlib findings carry their own Fixed-in version (for example
go1.27.5 versus go1.27.4).

In this repository the Go version lives only in the go.mod go directive; mise
follows it through idiomatic_version_file_enable_tools, and CI installs tools
via .github/actions/setup-tools, so no workflow file carries a Go version.
Clearing stdlib findings therefore means bumping the go directive, the second
module's go directive, the Dockerfile-vendor golang base image, and re-locking
mise.lock.

Renovate is configured with matchDepTypes indirect disabled, on the assumption
that indirect versions move with direct dependencies. That assumption fails for
security bumps of purely transitive modules such as phonenumbers or
golang.org/x/net, so those versions must be raised by hand with go get
module@fixed.

## Key Points

- Stdlib findings (#3-#6 in the reported scan) need the toolchain patch bump;
  module findings (#1-#2) need go get on the transitive module. Neither fix
  covers the other.
- go.mod's go directive is the single source of truth for the toolchain: bump
  it, test/e2e/go.mod, Dockerfile-vendor FROM golang:<x.y.z>, then run mise lock
  go so mise.lock specifiers and checksums match.
- Renovate skips indirect deps by config, so an indirect module CVE bump is
  always a manual go get followed by go mod tidy.
- Order matters: install the new toolchain (mise install go@<version>) before
  running go commands, otherwise the go command refuses with 'requires go >=
  <version>'.
- Nothing in .trivyignore should be used to suppress reachable findings;
  govulncheck reachability is static, so a finding may still be unexploitable at
  runtime but is still worth the cheap bump.

## Relevant notes

- [Go Stdlib CVEs in Static Binaries vs Builder Image CVEs](Resources/go-stdlib-cves-in-static-binaries-vs-builder-image-cves.md)
- [Vitest isolate:false breaks module mocks (Konsulin frontend)](Resources/vitest-isolate-false-breaks-module-mocks-konsulin-frontend.md)
- [Konsulin FHIR Count-Query Budget: Blaze Indexing and Client Rate Limit](Resources/konsulin-fhir-count-query-budget-blaze-indexing-and-client-rate-limit.md)
- [Go go.mod go/toolchain Directives and GOTOOLCHAIN Auto-Switching](Resources/go-go-mod-go-toolchain-directives-and-gotoolchain-auto-switching.md)
- [Paseo Alternatives in Rust and Go — Executive Summary](Resources/paseo-alternatives-in-rust-and-go-executive-summary.md)