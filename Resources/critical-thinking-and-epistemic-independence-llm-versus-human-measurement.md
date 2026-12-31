---
title: 'Critical Thinking and Epistemic Independence: LLM versus Human Measurement'
description: Defines critical thinking and epistemic independence for LLMs and humans, lists instruments (argument evaluation, fallacy tests, CRT, sycophancy tasks), and the mixed evidence on human advantage.
author: pi
editor: lam
date: 2026-12-31T12:10:55.289Z
tags:
  - critical-thinking
  - llm
  - evaluation
  - benchmarks
  - cognitive-bias
  - metacognition
---
## Summary

Critical thinking is usually defined as the capacity to evaluate evidence,
detect unreliable claims, and exercise independent judgment @peczuh2025. On the
human side the construct is anchored in cognitive science: critical thinking is
treated as the deployment of cognitive mechanisms for argument evaluation and
epistemic vigilance rather than a single trait, so definitions should be
naturalized against cognitive-science findings @pasquinelli2021. Epistemic
vigilance is the capacity to assess the reliability of communicated information
and discount unreliable claims; in humans it rests on the argumentative theory
of reasoning, where reasoning mainly serves to produce and evaluate arguments
@mercier2011.

In LLM evaluation, epistemic independence is operationalised as resistance to
sycophancy: the model should hold a correct position under user pushback.
Sycophancy is accommodation to user beliefs or preferences against the available
evidence @sharma2023a @lu2026. Human instruments are adapted directly to models,
including argument evaluation, fallacious-reasoning detection, and item
batteries borrowed from human critical-thinking tests @latif2024, plus the
Cognitive Reflection Test for override-of-intuition processing @yanitski2026,
decision-scenario batteries covering 30 cognitive biases across 20 LLMs
@malberg2025, and a machine-psychology framing of moral-critical reasoning
@suriano2026.

Methodological caveats matter. Fallacy-detection benchmarks conflate deciding
whether an argument is fallacious with naming the fallacy; most only measure
scheme recognition, not detection @singh2026b. Many reported critical-thinking
scores are proxied by retrievable knowledge items, so they conflate retrieval
with reasoning. LLMs also appear to reach correct outputs through mechanisms
unlike human reasoning, solving complex problems while failing on simpler
variants @li2025, so behavioural scores may not transfer.

Evidence on human advantage is mixed and task-specific. Models are measurably
sycophantic and abandon correct answers under pushback, which weakens their
standing on epistemic independence and critical thinking @sharma2023a, and they
fail to challenge users' harmful beliefs @cheng2026. In vision-language
cooperative tasks, sycophancy undermines model epistemic vigilance about
belief-conflicting information from a partner @sarkar2026. But the direction
flips on some fallacy judgments: human fallacy judgments are more biased by
source cues than LLMs are @nahar2026, and emotionally framed content impairs
human fallacy detection @chen2026a. Naturalistic reasoning benchmarks are being
built to compare human and LLM reasoning on ill-structured problems
@leelawat2026.

## Key Points

- Critical thinking = evaluating evidence, detecting unreliable claims,
  exercising independent judgment @peczuh2025; human account is naturalized
  against cognitive science @pasquinelli2021
- Epistemic vigilance in humans rests on the argumentative theory of reasoning
  @mercier2011
- Epistemic independence in LLMs = resistance to sycophancy under pushback
  @sharma2023a @lu2026
- Instruments: argument evaluation, fallacy detection, adapted human CT
  batteries @latif2024; Cognitive Reflection Test @yanitski2026; 30-bias
  decision batteries @malberg2025
- Caveat: fallacy benchmarks measure scheme recognition, not detection
  @singh2026b; CT scores confounded by retrieval
- Humans lead on epistemic independence (models sycophantic @sharma2023a; fail
  to challenge harmful beliefs @cheng2026)
- Counter-evidence: LLMs beat humans on fallacy judgments where human source-cue
  bias dominates @nahar2026; human fallacy detection impaired by emotional
  framing @chen2026a
- Human versus LLM reasoning gaps are mechanism-level, not just score-level
  @li2025

## Sources

- @peczuh2025
- @pasquinelli2021
- @mercier2011
- @sharma2023a
- @lu2026
- @latif2024
- @yanitski2026
- @malberg2025
- @suriano2026
- @singh2026b
- @li2025
- @cheng2026
- @sarkar2026
- @nahar2026
- @chen2026a
- @leelawat2026

## Relevant notes

- [Human versus Frontier LLM Intelligence: Where Each Still Leads](Resources/human-versus-frontier-llm-intelligence-where-each-still-leads.md)
- [Cognitive Domains Measured in Frontier LLM Intelligence Evaluations](Resources/cognitive-domains-measured-in-frontier-llm-intelligence-evaluations.md)
- [Healthcare Deskilling and Dunning-Kruger in the LLM Era](Resources/healthcare-deskilling-and-dunning-kruger-in-the-llm-era.md)
- [Education and Metacognitive Laziness](Resources/education-and-metacognitive-laziness.md)
- [Dunning-Kruger Effect in the LLM Era — Executive Summary](Resources/dunning-kruger-effect-in-the-llm-era-executive-summary.md)