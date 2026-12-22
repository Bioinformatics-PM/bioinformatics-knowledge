---
aliases:
  - Wagner-Fischer paper
tags:
  - type/source
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Robert A. Wagner
  - Michael J. Fischer
journal: Journal of the ACM
year: 1974
url: "https://doi.org/10.1145/321796.321811"
access: paid
---

# Wagner 1974 - The String-to-String Correction Problem

> [!abstract]
> The paper that states the string-to-string correction problem (the minimum cost of edit operations that change one string into another) and solves it by dynamic programming in time proportional to the product of the two lengths.

## Why this source

The standard reference for the dynamic programming algorithm of the edit distance, often called the Wagner-Fischer algorithm. The edit operations it studies are exactly those of the [[Edit Distance]]: change one symbol into another, delete one symbol, insert one symbol.

## Coverage

Citation: Wagner RA, Fischer MJ. "The string-to-string correction problem". *Journal of the ACM* 21(1):168-173 (January 1974). doi:10.1145/321796.321811.

| Part | Content | Vault notes |
|---|---|---|
| Problem | Distance between two strings as the minimum cost of a sequence of edit operations (substitution, deletion, insertion) | [[Edit Distance]] |
| Algorithm | Dynamic programming in time proportional to the product of the string lengths | [[Dynamic Programming]], [[Edit Distance]] |

Cited in [[Edit Distance]].

## How to use it

- L2: read the problem statement and the algorithm with [[Edit Distance]]; compare its recurrence with [[Needleman-Wunsch Algorithm]].
- L3: its relation to the longest common subsequence ([[Longest Common Subsequence]]).

## Caveats

- Paid (ACM Digital Library).
- Verified in this pass: authors, title, journal, volume, issue, pages, month, DOI, and the abstract (edit operations, time proportional to the product of the lengths). Section content not verified.
