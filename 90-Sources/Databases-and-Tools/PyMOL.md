---
aliases:
  - PyMOL Molecular Graphics System
  - PyMOL Wiki
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: tool
tier: C
authors:
  - Schrödinger, Inc.
  - PyMOL Wiki contributors
institution: Schrödinger, Inc.
url: "https://wiki.pymol.org"
access: free
---

# PyMOL

> [!abstract]
> A widely used molecular graphics program with a command line and Python scripting; its wiki documents each command.

## Why this source

PyMOL is the other viewer named in [[Molecular Visualization]]. Its command pages say exactly what a command computes, which matters when a reported number, such as the RMSD printed by `align`, depends on hidden defaults.

## Coverage

| Part | Content | Vault notes |
|---|---|---|
| `align` page | Sequence alignment, then structural superposition, then refinement cycles that reject outlier pairs (defaults: cutoff 2.0 Å, 5 cycles); the printed "RMS" is an RMSD in Å computed after outlier rejection; `cycles=0` gives the RMSD over all aligned atoms | [[Molecular Visualization]], [[Root-Mean-Square Deviation]], [[Kabsch Algorithm]] |
| `super` page | Superposition more robust than `align` for proteins of low sequence similarity | [[Structural Alignment]] |
| Other command pages | `fetch`, `select` (with `within`, `byres`, `organic`, `polymer`), `show`, `hide`, `distance` (`mode=2` for polar contacts), `png` | [[Molecular Visualization]] |

Cited in [[Molecular Visualization]], [[Root-Mean-Square Deviation]] and [[Kabsch Algorithm]].

## How to use it

- L2: look up each command before trusting its output; run `align` with default and with `cycles=0` on the same pair and compare the RMSD and atom counts.

## Caveats

- Tier C: tool documentation, community-maintained wiki (the site found is a read-only mirror of pymolwiki.org). Use it for command syntax, not as the only support for scientific claims.
- Verified in this pass (web search): the `align` and `super` pages as summarized above, also described in a university PyMOL tutorial (Leipzig). The other command pages were not opened; those commands are cited at tool level.
