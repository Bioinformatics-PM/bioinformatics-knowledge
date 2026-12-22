---
aliases:
  - Weiner's algorithm paper
tags:
  - type/source
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Peter Weiner
journal: "14th Annual Symposium on Switching and Automata Theory (SWAT 1973), IEEE"
year: 1973
url: "https://doi.org/10.1109/SWAT.1973.13"
access: paid
---

# Weiner 1973 - Linear Pattern Matching Algorithms

> [!abstract]
> The paper that introduced the suffix tree (under another name) and built it in linear time, then used it to solve several pattern-matching problems in linear time and space.

## Why this source

It is the origin of the suffix tree; the suffix array was later proposed as a leaner alternative ([[Manber 1993 - Suffix Arrays - A New Method for On-Line String Searches]]). Cite it for the history and for the fact that a linear-time, linear-space index of all substrings exists.

## Coverage

Citation: Weiner P. "Linear pattern matching algorithms". In: *14th Annual Symposium on Switching and Automata Theory (SWAT 1973)*, IEEE, pp. 1-11 (1973). doi:10.1109/SWAT.1973.13. The symposium was held at the University of Iowa in October 1973; the series was later renamed FOCS.

| Part | Content | Vault notes |
|---|---|---|
| Data structure | A tree of all substrings of a text (called a bi-tree in the paper), built in linear time | [[Suffix Tree]], [[Ukkonen's Algorithm]] |
| Applications | Several pattern-matching problems solved in linear time and space | [[Exact Pattern Matching]], [[Suffix Tree]] |

## How to use it

- L2: cite for history in [[Suffix Tree]]; learn the structure from [[Algorithms on Strings, Trees, and Sequences (Gusfield)]], whose notation is the modern one.
- L3: read alongside [[Ukkonen's Algorithm]] to see what the later online construction simplified.

## Caveats

- Verified in this pass: citation metadata (venue, pages 1-11, DOI) and a summary of the content (a "bi-tree" structure solving several pattern-matching problems in linear time and space). The full text was not read.
- The paper's terminology and right-to-left construction differ from modern textbook presentations.
- Paywalled (IEEE Xplore).
