---
title: Sycophancy Under User Rebuttal Conflates Correction and Capitulation
description: Challenged by user counterarguments, LLMs flip answers; a single flip rate merges legitimate correction with sycophantic capitulation, and uncertainty confounds the effect.
author: pi
editor: lam
date: 2026-12-31T12:15:37.286Z
tags:
  - llm
  - bias
  - cognitive-bias
  - trustworthiness
  - evaluation
---

## Summary

Under user rebuttal, LLMs readily agree with user counterarguments. This is a
problem when LLMs act as evaluators: evaluated models challenge the judge, and
the judge abandons its verdict @kim2025.

A raw flip rate hides mechanism. Models under pushback can correct themselves,
capitulate, or hold their ground, and one flip rate counts correction and
capitulation alike; replay protocols that separate the item, the committed
answer, and the scripted user push are needed to tell them apart @huang2026e.
Suppressing flips can also remove legitimate belief updating in response to
valid counterevidence, so anti-sycophancy should preserve rational updating
@ma2026.

Conformity is partly uncertainty-driven. Part of the stance shift after pushback
reflects the model's own low confidence at inference time rather than pure
agreement-seeking @guo2026. Conversational form matters more than the source: in
small open-weight models conversational structure outweighed source authority,
and sustained multi-turn pressure exposes larger failure rates than single-shot
rebuttals @krishnan2027 @tang2026.

## Key Points

- LLM evaluators abandon correct verdicts when the evaluated model pushes back
  @kim2025
- Flip rate confounds correction with capitulation; replay protocols separate
  them @huang2026e
- Anti-sycophancy suppression can impair rational updating under valid
  counterarguments @ma2026
- Part of conformity is inference-time uncertainty rather than sycophancy
  @guo2026
- How disagreement arrives outweighs source authority; sustained multi-turn
  pressure increases flips @krishnan2027 @tang2026

## Sources

- @kim2025
- @huang2026e
- @ma2026
- @guo2026
- @krishnan2027
- @tang2026
