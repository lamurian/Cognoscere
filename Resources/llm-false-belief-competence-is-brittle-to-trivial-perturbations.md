---
title: LLM False-Belief Competence Is Brittle to Trivial Perturbations
description: LLMs pass standard false-belief items but fail trivial surface alterations and task perturbations, indicating shallow rather than robust mental-state reasoning.
author: pi
editor: lam
date: 2026-12-31T12:15:37.286Z
tags:
  - theory-of-mind
  - llm
  - evaluation
  - benchmarks
---
## Summary

Classic false-belief tasks place the model in a spectatorial role, predicting a
character's belief in a fixed vignette. LLMs score above chance on these items,
which fuelled claims of emergent ToM @nguyen2025.

Trivial changes break the competence. Making minimal edits to the standard
Ullman variations of the false-belief task, such as reordering or rephrasing
that preserves the logical structure, causes LLMs to fail @pi2024. Perturbation
studies of ToM tasks report the same fragility, with accuracy dropping under
controlled task perturbations while reasoning traces do not reliably recover the
mental-state structure @nickel2026.

Two other results reinforce the brittleness reading. Aggregate benchmark scores
are conflated with retrieval of recognizable task templates @saxena2026, and
explicit-to-applied analysis finds models that answer belief questions correctly
still act as if they do not know the other's epistemic state @kang2026.

## Key Points

- Standard false-belief accuracy overstates competence @nguyen2025
- Trivial, logically irrelevant alterations to false-belief items break LLM
  performance @pi2024
- Perturbed task variants reduce ToM accuracy; added reasoning does not restore
  it @nickel2026
- Explicit belief answers and applied epistemic behaviour diverge in the same
  model @kang2026 @saxena2026

## Sources

- @nguyen2025
- @pi2024
- @nickel2026
- @saxena2026
- @kang2026

## Relevant notes

- [Literal versus Functional Theory of Mind in Large Language Models](Resources/literal-versus-functional-theory-of-mind-in-large-language-models.md)
- [Cognitive Domains Measured in Frontier LLM Intelligence Evaluations](Resources/cognitive-domains-measured-in-frontier-llm-intelligence-evaluations.md)
- [Human versus Frontier LLM Intelligence: Where Each Still Leads](Resources/human-versus-frontier-llm-intelligence-where-each-still-leads.md)
- [Executive Summary: ABM Approaches to Psychological Resilience](Resources/executive-summary-abm-approaches-to-psychological-resilience.md)
- [Critical Thinking and Epistemic Independence: LLM versus Human Measurement](Resources/critical-thinking-and-epistemic-independence-llm-versus-human-measurement.md)