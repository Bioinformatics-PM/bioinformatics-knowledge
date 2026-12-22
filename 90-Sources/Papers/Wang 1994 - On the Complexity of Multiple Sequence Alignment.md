---
aliases:
  - Wang and Jiang 1994
  - SP alignment NP-completeness
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Lusheng Wang
  - Tao Jiang
journal: Journal of Computational Biology
year: 1994
url: "https://doi.org/10.1089/cmb.1994.1.337"
access: paid
---

# Wang 1994 - On the Complexity of Multiple Sequence Alignment

> [!abstract]
> The paper that proved multiple sequence alignment under the sum-of-pairs score NP-complete, and tree alignment MAX SNP-hard.

## Why this source

It is the standard reference for the statement that exact multiple alignment is intractable, which is why every practical aligner is a heuristic. The proof is a reduction from the shortest common supersequence problem.

## Coverage

Citation: Wang L, Jiang T. "On the complexity of multiple sequence alignment". *Journal of Computational Biology* 1(4):337-348 (1994). doi:10.1089/cmb.1994.1.337.

| Part | Content | Vault notes |
|---|---|---|
| Main result | Multiple alignment with sum-of-pairs (SP) score is NP-complete (reduction from shortest common supersequence) | [[Multiple Sequence Alignment]], [[NP-Completeness]] |
| Tree alignment | Tree alignment is MAX SNP-hard: no polynomial-time approximation scheme unless P = NP | [[Multiple Sequence Alignment]], [[Phylogenetic Tree]] |

## How to use it

- L2: quote the result when explaining why aligners are heuristics ([[Multiple Sequence Alignment]]).
- L3: read the reduction after an introduction to [[NP-Completeness]].

## Caveats

- The scoring scheme used in the proof is not a metric, unlike the matrices used in practice; later work (notably by W. Just) extended hardness to more realistic scoring schemes. That later work is not a vault source.
- Verified in this pass (web search): authors, title, journal, volume, issue, pages, year, DOI, the two hardness results and the reduction. Full text not read.
