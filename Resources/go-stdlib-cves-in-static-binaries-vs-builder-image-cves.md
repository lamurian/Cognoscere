---
title: Go Stdlib CVEs in Static Binaries vs Builder Image CVEs
description: Multi-stage builds keep the builder image's OS packages out of the final image, but the Go standard library is compiled into the binary, so toolchain stdlib CVEs reach production and need a rebuild.
author: pi
editor: lam
date: 2026-12-10T23:08:21.521Z
tags:
  - go
  - golang
  - security
  - docker
  - vulnerability-scanning
  - container-image
---
## Summary

Two different vulnerability populations get confused here. OS packages and
userland of a golang:1.27 build stage do not ship when the final stage is
scratch or distroless, so a CVE in that layer is not in the delivered artifact,
although it can still be exploited inside CI and it pollutes any scan of the
builder image.

The Go standard library is different: it is compiled into the binary, and the
binary records the exact Go release that built it (visible via go version -m or
debug.ReadBuildInfo). Scanners such as Trivy and Grype read that recorded
version and attribute standard library advisories to the binary, so a stdlib CVE
present in the toolchain that produced the binary does affect the shipped static
binary even when there are no dynamic dependencies at all.

The only remediation is rebuilding with a patched toolchain, which is why Go
security releases are framed as 'rebuild your binaries'. Scanners may
over-report: stdlib packages that were never linked or executed can still be
flagged from the version string, so triage the advisory against the linked
symbols before treating it as exploitable. For determinism, pin the builder by
exact patch tag or digest and bump it deliberately, because a moving golang:1.27
tag silently changes the compiler and therefore the recorded stdlib version.

## Key Points

- Builder-stage OS CVEs: not in a scratch/distroless final image, but still live
  in CI and in builder image scans.
- Stdlib CVEs: baked into the binary together with the recorded Go version, so
  they reach production and are fixed only by rebuilding.
- Trivy/Grype detect Go stdlib findings from embedded build info, not from the
  builder image layer.
- Expect false positives when the vulnerable stdlib package was never linked or
  used; verify against symbols before escalating.
- Pinning golang:1.27.x by exact patch or digest is what makes the recorded
  stdlib version reproducible; the moving minor tag is not a pin.
- Track Go security releases and rebuild on patch bumps rather than waiting for
  application dependency upgrades.

## Relevant notes

- [Kandev Resource Tuning and Limits](Resources/kandev-resource-tuning-and-limits.md)
- [Go go.mod go/toolchain Directives and GOTOOLCHAIN Auto-Switching](Resources/go-go-mod-go-toolchain-directives-and-gotoolchain-auto-switching.md)
- [Kandev Resource Consumption Profile](Resources/kandev-resource-consumption-profile.md)
- [Minimizing Resource Consumption in Analytics Production Pipelines](Resources/minimizing-resource-consumption-in-analytics-production-pipelines.md)
- [Prompt Injection Is an Architectural Problem](Resources/prompt-injection-is-an-architectural-problem.md)