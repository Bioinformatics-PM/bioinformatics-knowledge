---
aliases:
  - Hirschberg paper
tags:
  - type/source
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Daniel S. Hirschberg
journal: Communications of the ACM
year: 1975
url: "https://doi.org/10.1145/360825.360861"
access: free
---

# Hirschberg 1975 - A Linear Space Algorithm for Computing Maximal Common Subsequences

> [!abstract]
> The paper that computes a longest common subsequence of two strings in quadratic time but only linear space, by divide and conquer: the origin of the Hirschberg algorithm used for linear-space alignment.

## Why this source

The original linear-space method. Its abstract states the problem plainly: the longest common subsequence had been solved in quadratic time and space; this algorithm keeps quadratic time and uses linear space. The same divide-and-conquer idea recovers edit-distance and alignment paths in linear space ([[Hirschberg Algorithm]]).

## Coverage

Citation: Hirschberg DS. "A linear space algorithm for computing maximal common subsequences". *Communications of the ACM* 18(6):341-343 (1975). doi:10.1145/360825.360861. A PDF is hosted on the author's University of California, Irvine page.

| Part | Content | Vault notes |
|---|---|---|
| Abstract | Longest common subsequence in quadratic time and linear space | [[Longest Common Subsequence]], [[Space Complexity]] |
| Method | Divide and conquer on the middle row of the dynamic programming table | [[Hirschberg Algorithm]], [[Divide and Conquer]], [[Edit Distance]] |

Cited in [[Edit Distance]] and [[Longest Common Subsequence]].

## How to use it

- L2: read the abstract and the algorithm after implementing the quadratic-space version of [[Longest Common Subsequence]].
- L3: adapt it to [[Edit Distance]] and to scored alignment ([[Needleman-Wunsch Algorithm]]).

## Caveats

- Framed for the longest common subsequence; its adaptation to edit distance and alignment is due to later work and textbooks.
- Verified in this pass: author, title, journal, volume, issue, pages, DOI, the abstract statement (quadratic time, linear space) and the author-hosted PDF.
