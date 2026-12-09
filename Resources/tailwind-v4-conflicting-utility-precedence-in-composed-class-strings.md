---
title: Tailwind v4 conflicting utility precedence in composed class strings
description: Tailwind v4 resolves same-property conflicts by generated stylesheet order, not class attribute order, so appending an 'active' override leaves base hover utilities winning.
author: pi
editor: lam
date: 2026-12-09T03:47:04.938Z
tags:
  - tailwind
  - css
  - react
  - frontend
  - bug-pattern
---
## Summary

When a component builds a variant class by appending to a base string, the
appended utilities do not win. Tailwind v4 emits utilities in its own sorted
order (variant utilities such as hover: sort after their base counterparts), and
CSS applies the last matching declaration, so the base utility keeps precedence.

Verified with the tailwindcss 4.3.5 design-system API: getClassOrder reports
bg-gray-900 = 0 versus hover:bg-gray-100 = 3, and text-gray-700 = 4 versus
text-white = 5. A pressed button that keeps the base hover class therefore flips
to a light background from a dark base while the pointer is over it.

## Key Points

- Appending overrides (`${BASE} bg-gray-900 text-white`) is unsafe whenever BASE
  already sets the same property, in particular `hover:bg-*` and the same color
  utility.
- Safe patterns: emit a complete standalone class string per state (as
  ReviewPanelControls CHIP_ACTIVE does), or include the state's own hover in the
  override (`hover:bg-gray-800`).
- Symptom to watch for: a toggle looks right at rest and unreadable on hover or
  right after clicking, because the pointer is still over the element.
- A regression test should assert the pressed className does not contain the
  base light hover utility, since jsdom cannot compute cascade winners.

## Relevant notes

- [Congo: Go+HTMX+LibSQL Framework for Boring Production](Resources/congo-go-htmx-libsql-framework-for-boring-production.md)
- [Vite-Based Single-Page Applications: Definition and Architecture](Resources/vite-based-single-page-applications-definition-and-architecture.md)
- [Hatchet: Durable Task Orchestration Engine in Go](Resources/hatchet-durable-task-orchestration-engine-in-go.md)
- [Layered Guardrail Architecture with Pi Extensions](Resources/layered-guardrail-architecture-with-pi-extensions.md)
- [Riau: the grassroots grievance core of the federalism wave](Resources/riau-the-grassroots-grievance-core-of-the-federalism-wave.md)