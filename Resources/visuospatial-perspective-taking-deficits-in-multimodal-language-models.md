---
title: Visuospatial Perspective-Taking Deficits in Multimodal Language Models
description: Multimodal models show egocentric bias and fail Level-2 visual perspective taking, even when they infer what an agent wants.
author: pi
editor: lam
date: 2026-12-31T12:15:37.286Z
tags:
  - theory-of-mind
  - llm
  - vision-language-model
  - spatial
  - benchmarks
---
## Summary

Spatial perspective taking is a visual analogue of false-belief competence:
inferring how the world appears from another viewpoint. Multimodal language
models (MLMs) are weak here. Benchmarks that move beyond text vignettes and
static scene description show limited visuospatial perspective-taking ability
@prunty2026.

The dominant failure is egocentric anchoring. FlipSet, a diagnostic benchmark
for Level-2 visual perspective taking, reveals egocentric bias in
vision-language models: they report the scene as seen from their own camera or
default viewpoint rather than the prompted agent's viewpoint @wang2026. Related
VLM work separates intention inference from perspective taking and finds models
do what you want but not what you see, that is, they infer goals but not the
other's visual perspective @gao2024.

Neuropsychological testing broadens the picture. Visual language models show
widespread visual deficits on human neuropsychological tests, including spatial
and constructional items, which is consistent with a general spatial-cognition
weakness rather than a single ToM-specific failure @tangtartharakul2026.

## Key Points

- Text vignettes hide the deficit; image-grounded perspective tests expose it
  @prunty2026
- FlipSet measures Level-2 visual perspective taking and finds egocentric bias
  @wang2026
- VLMs infer intentions but fail to adopt another's visual viewpoint @gao2024
- Model performance on human neuropsychological visual tests shows broad spatial
  deficits @tangtartharakul2026

## Sources

- @prunty2026
- @wang2026
- @gao2024
- @tangtartharakul2026

## Relevant notes

- [LLM Clinical Capabilities in Medicine and Health Informatics](Resources/llm-clinical-capabilities-in-medicine-and-health-informatics.md)
- [Literal versus Functional Theory of Mind in Large Language Models](Resources/literal-versus-functional-theory-of-mind-in-large-language-models.md)
- [Cognitive Domains Measured in Frontier LLM Intelligence Evaluations](Resources/cognitive-domains-measured-in-frontier-llm-intelligence-evaluations.md)
- [Vision-Language Models for Object Detection and Segmentation](Resources/vision-language-models-for-object-detection-and-segmentation.md)
- [Critical Thinking and Epistemic Independence: LLM versus Human Measurement](Resources/critical-thinking-and-epistemic-independence-llm-versus-human-measurement.md)