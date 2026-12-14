---
title: Go go.mod go/toolchain Directives and GOTOOLCHAIN Auto-Switching
description: Since Go 1.21 the go line is a hard minimum and toolchain names the preferred toolchain; GOTOOLCHAIN=auto (default) downloads a newer toolchain, so a pinned builder image does not pin the compiler.
author: pi
editor: lam
date: 2026-12-10T23:08:21.521Z
tags:
  - go
  - golang
  - toolchain
  - build-reproducibility
  - best-practices
---
## Summary

Since Go 1.21 the go line in go.mod is a minimum requirement that the go command
checks, not a note about the author's installation; it may carry a full patch
version such as go 1.27.5. The toolchain line names the toolchain the main
module prefers, is ignored when the module is only a dependency, and cannot name
a version older than the go line.

GOTOOLCHAIN defaults to auto, which is shorthand for local+auto: when the go or
toolchain line is newer than the bundled toolchain, the go command fetches that
toolchain (distributed as the golang.org/toolchain module through the module
proxy) and re-executes itself under it. Setting GOTOOLCHAIN=local disables
switching, and then the go command refuses to run in a module whose go line
requires something newer.

The practical consequence for container builds is that the builder image is not
a compiler pin: a golang:1.27 image running 1.27.4 will silently download and
use 1.27.5 when go.mod says go 1.27.5 or toolchain go1.27.5, and will fail
loudly in an offline or GOTOOLCHAIN=local build. Determinism therefore needs
either an exact builder patch or digest plus GOTOOLCHAIN=local, or an explicit
toolchain download that is allowed and cached.

## Key Points

- go line = minimum required version; always enforced, including for
  dependencies during graph resolution.
- toolchain line = preferred toolchain; only honoured for the main module, never
  below the go line.
- GOTOOLCHAIN=auto (default) downloads a newer toolchain from the module proxy
  and re-executes the build with it.
- GOTOOLCHAIN=local turns a too-old toolchain into a hard error: go.mod requires
  go >= X (running go Y; GOTOOLCHAIN=local).
- A go line without a patch version means the .0 release of that minor, so it
  does not pin a patch either.
- In CI, decide explicitly between 'follow go.mod and download' and 'pin locally
  and fail fast'.

## Relevant notes

- [Go Pre-commit Hooks](Resources/go-pre-commit-hooks.md)
- [Kandev Resource Tuning and Limits](Resources/kandev-resource-tuning-and-limits.md)
- [Go Cognitive Complexity Enforcement with Gocognit](Resources/go-cognitive-complexity-enforcement-with-gocognit.md)
- [Scaling R Analytics to Production](Resources/scaling-r-analytics-to-production.md)
- [When to Use Client-Side SQLite with a Go Backend-for-Frontend](Resources/when-to-use-client-side-sqlite-with-a-go-backend-for-frontend.md)