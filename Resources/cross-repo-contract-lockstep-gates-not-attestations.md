---
title: 'Cross-Repo Contract Lockstep: Gates, Not Attestations'
description: 'How to enforce wire-contract lockstep between a contract-owning service repo and a separate client SDK repo: machine-checkable gates over free-text PR-body attestations.'
author: pi
editor: lam
date: 2026-12-19T22:35:08.115Z
tags:
  - api
  - compatibility
  - governance
  - ci
  - testing
  - release
  - best-practices
reviewed: 2026-12-19
review_interval: 180
---
## Summary

When a service repo owns a wire contract that a separate client SDK repo
consumes, the contract is a versioned public interface and the only reliable way
to keep both sides in lockstep is a machine-checkable gate on the contract
artefacts. Empirical studies of microservice API evolution show that
breaking-change drift is the dominant failure mode in practice, and that
organisations relying on social coordination rather than automated detection
accumulate latent incompatibilities @lercher2024 @brito2018.

A free-text 'SDK: <link>' line in a PR body is a documentation convention, not a
gate. It is unverified (a reviewer cannot confirm the link points at a
compatible change), unenforceable (trivially satisfied by prose), non-binding
(nothing fails when the underlying contract breaks), and invisible to the SDK
side. Its one legitimate role is as a lightweight human prompt for coordination,
the same category as a PR checklist — a category practitioners consistently
report as insufficient once release cadence diverges @erigha2021 @waseem2021.

The recommended stack is layered, cheapest gate first: (1) contract diffing on
every PR that rejects incompatible schema changes; (2) contract/conformance
testing in CI where the SDK repo replays golden vectors against the current
contract; (3) a deployability guard that blocks release of one side until the
other side reports a passing state; (4) linked-PR automation that makes the
relationship mechanical — required cross-repo status checks, auto-opened
counterpart PRs, or a monorepo for the contract only.

## Key Points

- Contract diff gate: fail the PR when the OpenAPI diff is incompatible. Failing
  the build is the correct default, with an explicit version-bump or deprecation
  path as the only escape hatch. Static analysis over OpenAPI can validate
  design and interoperability requirements directly, which makes the requirement
  machine-checkable rather than reviewer-checkable @unknown2025h.
- Conformance / golden-vector gate: the contract owner publishes specs plus
  golden request/response vectors; the SDK repo regenerates and replays them in
  CI. Consumer-driven contract testing is the studied, standard mechanism for
  catching syntactic non-interoperability that compilers cannot catch
  @schwarz2025 @lehv2019.
- Deployability guard over binary pass/fail: record which contract version each
  side was verified against and gate deployment — release the provider only when
  consumers report compatible verification, and vice versa. This decouples merge
  order and avoids the deadlock of both sides waiting on each other
  @lercher2024.
- Cross-repo required status checks: a required check whose context comes from a
  job that actually exercises the contract belongs in branch protection; a check
  that only greps the PR body does not, because it attests to text rather than
  to behaviour @erigha2021.
- Linked-PR automation beats linked-PR prose: automate the counterpart PR or the
  cross-repo status so the linkage is created and verified by tooling. The
  moment a human has to remember to paste a link, the gate is advisory, and
  enforcement questions like 'can I require a fixed text in a PR before merge is
  enabled' are a known symptom of trying to make free text load-bearing rather
  than evidence of a working gate @unknown2024b.
- Release trains and contract-first: when the two repos cannot be verified
  independently, falling back to a coordinated release train or a shared
  contract-first artefact (spec repo, versioned package, or monorepo for the
  contract alone) is the recognised escape hatch; cross-team
  contract-and-versioning studies treat a single authoritative contract source
  as the precondition for any of the gates above @erigha2021 @waseem2021.
- Where the free-text line fits: keep it, if at all, as a review aid that points
  at the SDK change, and place the real enforcement in a required check that
  fails on an incompatible contract. An attestation line should never be the
  check that satisfies branch protection, because it can pass while the contract
  is broken @brito2018.

## Sources

- @lercher2024
- @brito2018
- @erigha2021
- @waseem2021
- @unknown2025h
- @schwarz2025
- @lehv2019
- @unknown2024b

## Relevant notes

- [npm trusted publishing versus granular token for CI releases](Resources/npm-trusted-publishing-versus-granular-token-for-ci-releases.md)
- [HyperFrames Determinism Contract for Agent-Authored Video](Resources/hyperframes-determinism-contract-for-agent-authored-video.md)
- [Intent Formalization for Bridging the Local-Global Correctness Gap](Resources/intent-formalization-for-bridging-the-local-global-correctness-gap.md)
- [Citizen Science Initiative Launch Checklist: Phase-Gated Guide](Resources/citizen-science-initiative-launch-checklist-phase-gated-guide.md)
- [Executive Summary: Harness Engineering for pi Agent Coding](Resources/executive-summary-harness-engineering-for-pi-agent-coding.md)