---
aliases:
  - Miller Koren Sutton 2010
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Jason R. Miller
  - Sergey Koren
  - Granger Sutton
journal: Genomics
year: 2010
url: "https://doi.org/10.1016/j.ygeno.2010.03.001"
access: free
---

# Miller 2010 - Assembly Algorithms for Next-Generation Sequencing Data

> [!abstract]
> A review of de novo whole-genome shotgun assembly algorithms for short reads, organized around greedy, overlap-layout-consensus and de Bruijn graph approaches.

## Why this source

A peer-reviewed overview that places the assembly paradigms side by side, with the published assemblers of the time as examples. It is the bridge between textbook graph models and real assembler design.

## Coverage

Citation: Miller JR, Koren S, Sutton G. *Genomics* 95(6):315-327 (2010). doi:10.1016/j.ygeno.2010.03.001. PMID 20211242; free author manuscript PMC2874646.

| Part | Content | Vault notes |
|---|---|---|
| Problem | De novo whole-genome shotgun assembly of next-generation reads | [[Genome Assembly]], [[Shotgun Sequencing]] |
| Paradigms | The overlap/layout/consensus approach compared with the de Bruijn graph approach | [[Overlap-Layout-Consensus]], [[De Bruijn Graph]] |
| Assemblers | Published descriptions of assembler packages, including SSAKE, SHARCGS, VCAKE, Newbler and the Celera Assembler | [[Genome Assembly]] |

## How to use it

- L2: read the introduction and the comparison of the two graph approaches after [[Overlap-Layout-Consensus]] and [[De Bruijn Graph]].
- L3: use the assembler descriptions as case studies; check each tool's current documentation, since all have evolved.

## Caveats

- Only the citation and the abstract-level content above were verified in this pass (web search of the PubMed and publisher records).
- Written in 2010: long-read assembly is not covered.
