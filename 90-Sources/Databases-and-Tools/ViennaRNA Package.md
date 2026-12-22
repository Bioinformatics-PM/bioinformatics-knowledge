---
aliases:
  - ViennaRNA
  - Vienna RNA package
  - Hofacker 1994
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: tool
tier: A
authors:
  - Ivo L. Hofacker
  - Walter Fontana
  - Peter F. Stadler
  - L. Sebastian Bonhoeffer
  - Manfred Tacker
  - Peter Schuster
institution: University of Vienna, Institute for Theoretical Chemistry
year: 1994
url: "https://www.tbi.univie.ac.at/RNA/"
access: free
---

# ViennaRNA Package

> [!abstract]
> A library and set of programs for predicting and comparing RNA secondary structures, whose dot-bracket notation became the common text format for those structures.

## Why this source

ViennaRNA reads and writes structures in dot-bracket notation, and its reference manual defines that notation and its extension to pseudoknots. Its founding paper is the reference for the package's algorithms.

## Coverage

Key publication: Hofacker IL, Fontana W, Stadler PF, Bonhoeffer LS, Tacker M, Schuster P. "Fast folding and comparison of RNA secondary structures". *Monatshefte für Chemie* 125(2):167-188 (1994). doi:10.1007/BF00818163. The abstract presents the package as computer codes for computing and comparing RNA secondary structures, based on dynamic programming for minimum free energy structures and partition functions, with an inverse folding heuristic and structure comparison by tree editing and alignment.

| Part | Content | Vault notes |
|---|---|---|
| Key publication | Minimum free energy folding, partition function, inverse folding, structure comparison | [[RNA Secondary Structure Prediction]], [[RNA Secondary Structure]] |
| Reference manual, "Dot-Bracket Notation of Secondary Structures" | Base pairs as matching parentheses `()`, unpaired nucleotides as dots `.`, a notation used since the early versions of the package | [[RNA Secondary Structure]] |
| Reference manual, "RNA Structures" | Extended notation with further bracket pairs (`[]`, `{}`, `<>`) and matching upper/lowercase letters; different bracket types need not nest with each other, so pseudoknots can be annotated | [[RNA Secondary Structure]] |

Cited in [[RNA Secondary Structure]].

## How to use it

- L2: read the dot-bracket pages with [[RNA Secondary Structure]].
- L3: run its folding program on a sequence after [[Nussinov Algorithm]], and compare minimum free energy structures with [[RNA Secondary Structure Prediction]].

## Caveats

- The 1994 paper is paywalled (Springer); the reference manual is free.
- Verified in this pass (web search): the paper's metadata and abstract; the two reference manual pages as summarized above. Output formats of individual programs were not checked.
