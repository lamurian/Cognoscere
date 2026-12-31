---
title: Literal versus Functional Theory of Mind in Large Language Models
description: Static Q&A benchmarks test literal mental-state attribution; interactive, first-person tasks show a gap between describing beliefs and acting on them.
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

Theory of Mind (ToM) evaluation in LLMs splits into literal and functional
tests. Literal tests ask direct belief questions about vignettes; functional
tests require the model to act on another agent's epistemic state in an
interactive task. Surveys distinguish behavioural and representational ToM, and
recent work explicitly contrasts tests of whether a model can describe beliefs
with tests of whether its actions track them @nguyen2025 @juneja2026 @bempt2026.

Evidence points to a knowing-doing gap. In multi-step persuasion (MindGames),
models produce effective persuasive arguments without the planning ToM that
humans use to infer what the persuadee perceives, knows, and wants; a follow-up
analysis concludes LLMs persuade without planning ToM @moore2025 @moore2026.
Related work on negotiators asks whether bargaining outcomes are predicted by
functional ToM-like behaviour rather than belief talk @bempt2026, and the ToM
knowing-doing gap has been formalized as a distinct failure mode @kang2026.

Benchmark aggregation also masks the split. Aggregate ToM scores conflate
explicit ToM knowledge with applied ToM use in a task, so high benchmark
accuracy can coexist with poor applied performance @saxena2026.

## Key Points

- Literal ToM: direct questions about a character's belief in a static vignette
  @nguyen2025
- Functional ToM: infer-and-apply in an interactive task where mental-state
  inference changes the action taken @juneja2026
- LLMs persuade without planning ToM; persuadee perception/knowledge/desire
  reasoning is not required for persuasive output @moore2025 @moore2026
- Bargaining asymmetry across models is tested against functional ToM-like
  behaviour, not verbal belief attribution @bempt2026
- The ToM knowing-doing gap: correct ToM judgement fails to translate into
  strategic action @kang2026
- Aggregate scores confound explicit and applied ToM @saxena2026

## Sources

- @nguyen2025
- @juneja2026
- @bempt2026
- @moore2025
- @moore2026
- @kang2026
- @saxena2026

## Relevant notes

- [Cognitive Domains Measured in Frontier LLM Intelligence Evaluations](Resources/cognitive-domains-measured-in-frontier-llm-intelligence-evaluations.md)
- [Human versus Frontier LLM Intelligence: Where Each Still Leads](Resources/human-versus-frontier-llm-intelligence-where-each-still-leads.md)
- [Executive Summary: ABM Approaches to Psychological Resilience](Resources/executive-summary-abm-approaches-to-psychological-resilience.md)
- [Critical Thinking and Epistemic Independence: LLM versus Human Measurement](Resources/critical-thinking-and-epistemic-independence-llm-versus-human-measurement.md)
- [Decision-Theoretic Agents for Cognitive Reappraisal and Coping](Resources/decision-theoretic-agents-for-cognitive-reappraisal-and-coping.md)