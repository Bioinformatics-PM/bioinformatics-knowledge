---
aliases:
  - SEG paper
  - Wootton and Federhen 1993
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - John C. Wootton
  - Scott Federhen
journal: Computers & Chemistry
year: 1993
url: "https://doi.org/10.1016/0097-8485(93)85006-X"
access: paid
---

# Wootton 1993 - Statistics of Local Complexity in Amino Acid Sequences and Sequence Databases

> [!abstract]
> The paper behind the SEG program: protein sequences contain surprisingly many local regions of low compositional complexity, and formal measures of local complexity can segment sequences automatically into low- and high-complexity parts.

## Why this source

It is the origin of SEG, the low-complexity filter that BLAST+ applies by default to translated searches (segmasker). It frames low complexity as a statistical property of a window's composition, which is exactly what makes such regions a problem for search statistics ([[Low-Complexity Region]]).

## Coverage

Citation: Wootton JC, Federhen S. "Statistics of local complexity in amino acid sequences and sequence databases". *Computers & Chemistry* 17(2):149-163 (1993). doi:10.1016/0097-8485(93)85006-X.

| Part | Content | Vault notes |
|---|---|---|
| Observation | Protein sequences contain surprisingly many local regions of low compositional complexity | [[Low-Complexity Region]], [[Protein]] |
| Measures | Several formal definitions of local compositional complexity and of the probability of a composition are compared | [[Shannon Entropy]], [[Multinomial Distribution]] |
| SEG | An algorithm that segments amino acid sequences fully automatically into subsequences of contrasting complexity | [[Low-Complexity Region]], [[BLAST]] |

## How to use it

- L2: read the introduction with [[Low-Complexity Region]], then run `segmasker` (BLAST+) on a protein with a homopolymer run.
- L3: compare the complexity measures with the window entropy of [[Shannon Entropy]].

## Caveats

- Verified in this pass: authors, title, journal, volume, issue, pages, year and DOI, and the abstract-level content (many low-complexity regions in proteins, comparison of complexity definitions, the SEG segmentation algorithm). The SEG parameters quoted in the vault (window 12, cut-offs 2.2 and 2.5) come from the BLAST+ 2.12.0 programs, not from the paper.
- Proteins only; DNA low-complexity filtering uses other programs (DUST).
