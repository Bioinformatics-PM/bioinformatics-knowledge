---
aliases:
  - geNorm paper
  - Vandesompele et al. 2002
tags:
  - type/source
  - domain/biology
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Jo Vandesompele
  - et al.
journal: Genome Biology
year: 2002
url: "https://pmc.ncbi.nlm.nih.gov/articles/PMC126239"
access: free
---

# Vandesompele 2002 - Accurate Normalization of Real-Time Quantitative RT-PCR Data by Geometric Averaging of Multiple Internal Control Genes

> [!abstract]
> The paper behind geNorm: normalize RT-qPCR data to the geometric mean of several reference (internal control) genes instead of a single one, and choose those genes by how stable their expression ratios are across samples.

## Why this source

Relative quantification divides by a reference gene, so any change of that gene becomes a false change of the target. This paper made the case for using several validated reference genes and combining them by a geometric mean, and its software (geNorm) became a standard way to choose them.

## Coverage

Citation: Vandesompele J, et al. "Accurate normalization of real-time quantitative RT-PCR data by geometric averaging of multiple internal control genes". *Genome Biology* 3(7):research0034 (2002). Free at PMC126239.

| Part | Content | Vault notes |
|---|---|---|
| Normalization | Normalization factor as the geometric mean of several internal control genes | [[Quantitative Polymerase Chain Reaction]], [[Geometric Mean]] |
| Gene stability | A stability measure for candidate reference genes based on pairwise variation of their expression ratios (geNorm) | [[Quantitative Polymerase Chain Reaction]] |

## How to use it

- L2: understand why a geometric mean of reference genes is used (it is an arithmetic mean of their Cq values).
- L3: read the stability measure before choosing reference genes for a new tissue or treatment.

## Caveats

- Verified in this pass (web search): title, journal, volume, issue, article number, year and PMC record. The description of the stability measure (average pairwise variation, lower is more stable) and the commonly quoted thresholds come from secondary sources that describe the paper, not from its full text; the vault does not quote the thresholds. The full author list was not checked.
