---
aliases:
  - Tarjan union-find analysis
tags:
  - type/source
  - domain/computer-science
  - level/L3
  - level/M1
kind: paper
tier: S
authors:
  - Robert Endre Tarjan
journal: Journal of the ACM
year: 1975
url: "https://doi.org/10.1145/321879.321884"
access: paid
---

# Tarjan 1975 - Efficiency of a Good But Not Linear Set Union Algorithm

> [!abstract]
> The landmark analysis of the union-find algorithm with weighted union and path compression, bounding its running time with a functional inverse of Ackermann's function.

## Why this source

The original proof that the disjoint-set forest with both heuristics is almost, but not exactly, linear. Textbook treatments of the inverse-Ackermann bound descend from it.

## Coverage

Citation: Tarjan RE. "Efficiency of a good but not linear set union algorithm". *Journal of the ACM* 22(2):215-225 (April 1975). doi:10.1145/321879.321884. Earlier versions: a Cornell technical report (1972) and the Berkeley report UCB/ERL M434 (1974).

| Part | Content | Vault notes |
|---|---|---|
| Problem | A sequence of $m$ FIND operations and $n - 1$ intermixed UNION operations on $n$ elements | [[Disjoint-Set Data Structure]] |
| Algorithm | Tree representation with weighted union and path compression | [[Disjoint-Set Data Structure]] |
| Result | Running time bounded using a functional inverse of Ackermann's function, which grows very slowly; the algorithm is not linear | [[Disjoint-Set Data Structure]], [[Amortized Analysis]] |

## How to use it

- L3-M1: read after the textbook proof in [[Introduction to Algorithms (Cormen)]] (chapter "Data Structures for Disjoint Sets"), for the history and the original argument.

## Caveats

- Verified in this pass (web search): authors, title, journal, volume, issue, pages, month, DOI, the earlier technical reports, and the abstract-level statement of the algorithm and bound. The full text was not read.
- The paper's weighted union merges by size; modern textbooks usually present union by rank, with the same asymptotic bound.
