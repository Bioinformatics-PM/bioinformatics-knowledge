---
aliases:
  - Thompson 1994
  - ClustalW paper
  - CLUSTAL W
tags:
  - type/source
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Julie D. Thompson
  - Desmond G. Higgins
  - Toby J. Gibson
journal: Nucleic Acids Research
year: 1994
url: "https://doi.org/10.1093/nar/22.22.4673"
access: free
---

# Thompson 1994 - CLUSTAL W - Improving the Sensitivity of Progressive Multiple Sequence Alignment

> [!abstract]
> The CLUSTAL W paper: a progressive multiple aligner improved by sequence weighting, position-specific gap penalties and a choice of substitution matrix adapted to the divergence of the sequences being aligned.

## Why this source

ClustalW was for years the default multiple aligner, and its three improvements are the textbook answers to the weaknesses of naive progressive alignment.

## Coverage

Citation: Thompson JD, Higgins DG, Gibson TJ. "CLUSTAL W: improving the sensitivity of progressive multiple sequence alignment through sequence weighting, position-specific gap penalties and weight matrix choice". *Nucleic Acids Research* 22(22):4673-4680 (1994). doi:10.1093/nar/22.22.4673. Free at PMC308517.

| Part | Content | Vault notes |
|---|---|---|
| Sequence weighting | Weights computed from the branch lengths of the guide tree, to down-weight near-duplicate sequences | [[Progressive Alignment]] |
| Gap penalties | Positions where early alignments opened gaps get locally reduced gap penalties | [[Gap Penalty]] |
| Matrix choice | Substitution matrices varied across alignment stages according to divergence | [[Substitution Matrix]] |

## How to use it

- L2: read the abstract and the overview of the method with [[Progressive Alignment]].
- L3: compare its fixes with the iterative refinement of MUSCLE ([[Edgar 2004 - MUSCLE - Multiple Sequence Alignment with High Accuracy and High Throughput]]).

## Caveats

- 1994: superseded in practice by Clustal Omega, MUSCLE and MAFFT; still the clearest account of the progressive design.
- Verified in this pass (web search): citation, sequence weighting from guide-tree branch lengths, locally reduced gap penalties where gaps were opened, matrices varied by divergence, greatly improved sensitivity on divergent protein sequences. Full text not read.
