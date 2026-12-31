---
title: Perspective-Taking Prompting Improves LLM Theory-of-Mind Scores
description: Asking a model to reason from another agent's viewpoint before answering raises ToM benchmark accuracy across several models and benchmarks.
author: pi
editor: lam
date: 2026-12-31T12:15:37.286Z
tags:
  - theory-of-mind
  - llm
  - prompt-engineering
  - evaluation
---
## Summary

Prompt-level interventions raise LLM ToM scores. A perspective-taking prompt
that makes the model represent the other agent's viewpoint explicitly, then
answer, improves performance across ToM tasks and models compared with direct
answering @wilf2023.

Benchmark work integrates perspective-taking into the task design itself.
UniToMBench embeds perspective-taking into a unified ToM benchmark and reports
that perspective-taking scaffolding improves LLM mental-state prediction
@thiyagarajan2025.

The gains need a cautious reading. Most prompting results are measured on
static, non-interactive benchmarks, the same format that perturbation studies
show to be brittle @pi2024 @nickel2026, and models that score better on these
items still fail to use the inferred state in interactive tasks @moore2026.

## Key Points

- Multi-step perspective-taking prompt improves ToM accuracy over direct
  answering @wilf2023
- UniToMBench integrates perspective-taking into benchmark structure and reports
  gains @thiyagarajan2025
- Prompting gains are measured on static benchmarks whose fragility is
  documented by perturbation studies @pi2024 @nickel2026
- Improved static ToM scores do not guarantee functional transfer to interactive
  tasks @moore2026

## Sources

- @wilf2023
- @thiyagarajan2025
- @pi2024
- @nickel2026
- @moore2026

## Relevant notes

- [Visuospatial Perspective-Taking Deficits in Multimodal Language Models](Resources/visuospatial-perspective-taking-deficits-in-multimodal-language-models.md)
- [Literal versus Functional Theory of Mind in Large Language Models](Resources/literal-versus-functional-theory-of-mind-in-large-language-models.md)
- [Cognitive Domains Measured in Frontier LLM Intelligence Evaluations](Resources/cognitive-domains-measured-in-frontier-llm-intelligence-evaluations.md)
- [LLM False-Belief Competence Is Brittle to Trivial Perturbations](Resources/llm-false-belief-competence-is-brittle-to-trivial-perturbations.md)
- [Prompt Caching Strategies for AI Coding Agents](Resources/prompt-caching-strategies-for-ai-coding-agents.md)