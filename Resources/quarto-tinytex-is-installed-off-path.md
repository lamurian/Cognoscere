---
title: Quarto TinyTeX Is Installed Off PATH
description: Quarto installs TinyTeX without touching PATH, so scripts calling lualatex or pdflatex directly must locate the TinyTeX bin directory themselves; mise task deps and --update-path do not help.
author: pi
editor: lam
date: 2026-12-12T15:07:32.101Z
tags:
  - quarto
  - tinytex
  - latex
  - ci
  - shell-scripts
  - mise
  - path
review_interval: 180
---
## Summary

`quarto install tinytex` deliberately leaves TinyTeX off the system PATH so it
does not shadow another TeX installation. The documented opt-in is `quarto
install tinytex --update-path`, which writes to shell startup files
[@unknown2026e].

That opt-in cannot fix a CI step: `--update-path` edits
`~/.bashrc`/`~/.profile`, which only affect future login shells, and the install
usually runs inside the same step or process as the failing command. Quarto's
own `quarto render` finds the managed TinyTeX internally, so only direct engine
invocations break.

A mise task dependency (`depends = ["setup:tinytex"]`) cannot export PATH to the
tasks that follow it either: each task runs as its own process. Installing
TinyTeX in a setup task therefore proves nothing about the PATH of the render
task.

The robust pattern is to resolve the engine inside every consumer script: probe
PATH first, then glob `<root>/bin/*/<engine>` for the TinyTeX root candidates
(`$HOME/.TinyTeX`, `$HOME/Library/TinyTeX`, `$XDG_DATA_HOME/quarto/tinytex`),
and prepend the directory to PATH only when the engine is not already
resolvable. Globbing the arch directory (`x86_64-linux`, `arm64-darwin`) keeps
it portable, and an explicit root override variable keeps tests independent of a
real installation.

Pinning a TeX engine through mise is not practical: mise has no core TeX tool
(only a `conda:` backend such as texlive-core, which is very large) and `quarto
install tinytex` has no version flag, so the TinyTeX version stays unpinned and
a CI cache keyed on the lockfile never invalidates.

## Key Points

- Quarto keeps its TinyTeX off PATH on purpose; `--update-path` edits shell rc
  files and cannot affect the running step [@unknown2026e].
- mise task `depends` runs each task in a separate process, so PATH exports from
  a setup task are lost.
- Direct `lualatex`/`pdflatex` calls in scripts must self-resolve: PATH first,
  then `<TinyTeX root>/bin/*/<engine>`, then fail with a message naming the
  setup task.
- A `quarto list tools` text probe can report TinyTeX installed while no engine
  is reachable; probe the binary instead.
- Cache `~/.TinyTeX` in CI to skip reinstall, but never rely on the cache to
  supply PATH.

## Sources

- @unknown2026e

## Relevant notes

- [Pixi and Quarto Python Integration](Resources/pixi-and-quarto-python-integration.md)
- [Quarto Python Code Block Execution via Jupyter Kernels](Resources/quarto-python-code-block-execution-via-jupyter-kernels.md)
- [Quarto Multi-File Inclusion Patterns for Splitting Large Documents](Resources/quarto-multi-file-inclusion-patterns-for-splitting-large-documents.md)
- [Managing Bruno CLI via Mise](Resources/managing-bruno-cli-via-mise.md)
- [Quarto Include Shortcode Best Practices for Content Reuse](Resources/quarto-include-shortcode-best-practices-for-content-reuse.md)