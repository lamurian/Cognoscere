---
title: mise Prefix Version Resolution and Deterministic Patch Pinning
description: 'How mise resolves a prefix like go = "1.27": an installed match wins over newer patches; upgrade, exact pins or a committed mise.lock are needed for deterministic patches.'
author: pi
editor: lam
date: 2026-12-10T23:08:21.521Z
tags:
  - mise
  - version-pinning
  - determinism
  - devtools
  - cicd
  - tooling
---
## Summary

mise resolves a version request in a fixed order: a matching lockfile entry
wins, then alias expansion, then an already installed version that matches the
request, and only then a registry lookup for the newest matching release. A
prefix such as go = "1.27" therefore resolves to whatever 1.27.x is already
installed; a release published later does not change the environment.

The official FAQ example makes the split explicit: mise latest --installed
node@20 reports the installed 20.x mise actually uses, mise latest node@20
reports the newest 20.x available, and mise upgrade node installs that release
and switches to it. mise upgrade without --bump keeps the declared range (newest
1.27.x), while --bump moves the range itself and rewrites mise.toml.

Determinism comes from mise.lock, which records the exact resolved versions plus
download URLs and checksums where the backend provides them. Committing it and
running mise install --locked (or enabling the locked setting) forces resolution
purely from lockfile entries; a request with no entry becomes an error instead
of a silent registry lookup. mise lock --bump re-resolves fuzzy selectors in the
lockfile without installing anything and without touching mise.toml.

## Key Points

- Prefix resolution order: lockfile -> aliases -> installed match -> newest
  matching release.
- mise install does not chase a newer patch while an installed version already
  satisfies the range.
- mise upgrade keeps the range and installs the newest 1.27.x; mise upgrade
  --bump changes the range in mise.toml.
- Exact pin ("1.27.5") or a committed mise.lock with locked mode is what makes
  patch versions reproducible.
- mise lock --bump refreshes the lockfile only; review the diff, then mise
  install --locked.
- Caveat: lockfile support is backend dependent; operations that rely on
  lockfile URLs can still fail for some backends.

## Relevant notes

- [Managing Bruno CLI via Mise](Resources/managing-bruno-cli-via-mise.md)
- [Quarto TinyTeX Is Installed Off PATH](Resources/quarto-tinytex-is-installed-off-path.md)
- [Publishing an n8n Community Node to npm](Resources/publishing-an-n8n-community-node-to-npm.md)
- [Scaling Python Analytics to Production](Resources/scaling-python-analytics-to-production.md)
- [Publishing an n8n community node package to npm](Resources/publishing-an-n8n-community-node-package-to-npm.md)