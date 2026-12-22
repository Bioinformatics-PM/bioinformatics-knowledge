---
aliases:
  - Myers diff paper
  - O(ND) difference algorithm
tags:
  - type/source
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Eugene W. Myers
journal: Algorithmica
year: 1986
url: "https://doi.org/10.1007/BF01840446"
access: paid
---

# Myers 1986 - An O(ND) Difference Algorithm and Its Variations

> [!abstract]
> The paper that treats the longest common subsequence and the shortest edit script as dual problems, solves them as shortest and longest paths in an edit graph, and gives an algorithm whose time is proportional to the input length times the size of the difference.

## Why this source

The reference algorithm behind line-based diff tools: when two files are similar, the size $D$ of the minimal edit script is small, and an $O(ND)$ algorithm is far faster than the quadratic dynamic programming table. The paper also explains why a diff and a longest common subsequence are the same computation seen from two sides.

## Coverage

Citation: Myers EW. "An O(ND) difference algorithm and its variations". *Algorithmica* 1(2):251-266 (1986). doi:10.1007/BF01840446.

| Part | Content | Vault notes |
|---|---|---|
| Edit graph | Longest common subsequence and shortest edit script as dual problems; paths in an edit graph | [[Longest Common Subsequence]], [[Edit Distance]], [[Directed Acyclic Graph]] |
| Basic algorithm | $O(ND)$ time and space, $N$ the sum of the lengths and $D$ the size of the minimal edit script; expected $O(N + D^2)$ under a stochastic model | [[Longest Common Subsequence]], [[Big O Notation]] |
| Variations | A refinement in $O(N)$ space; a suffix-tree variant in $O(N \log N + D^2)$ time | [[Space Complexity]], [[Suffix Tree]] |
| Application | The basic algorithm became the basis of a new UNIX `diff` implementation | [[Version Control]] |

Cited in [[Longest Common Subsequence]].

## How to use it

- L2: read the abstract and the edit-graph section with [[Longest Common Subsequence]]; implement the greedy algorithm and compare its work with the full table.
- L3: the linear-space refinement, after [[Hirschberg 1975 - A Linear Space Algorithm for Computing Maximal Common Subsequences]].

## Caveats

- Paid (Springer); copies circulate on university course pages.
- Verified in this pass: author, title, journal, volume, issue, pages, DOI, the abstract (duality, edit graph, $O(ND)$, expected $O(N + D^2)$, linear-space refinement, suffix-tree variant) and the note that the algorithm became the basis of a UNIX `diff`. Section numbers not verified.
