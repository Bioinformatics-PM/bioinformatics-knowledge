---
aliases:
  - Wright 1990
  - ENC paper
  - Nc
tags:
  - type/source
  - domain/bioinformatics
  - domain/biology
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Frank Wright
journal: Gene
year: 1990
url: "https://doi.org/10.1016/0378-1119(90)90491-9"
access: paid
---

# Wright 1990 - The Effective Number of Codons Used in a Gene

> [!abstract]
> The paper that defined the effective number of codons (ENC, Nc), a codon bias measure from 20 (one codon per amino acid) to 61 (all synonymous codons used equally).

## Why this source

ENC needs no reference set, is computed from a gene's codon counts alone and is independent of gene length and amino acid composition, so it complements the codon adaptation index.

## Coverage

Citation: Wright F. "The 'effective number of codons' used in a gene". *Gene* 87(1):23-29 (1990). doi:10.1016/0378-1119(90)90491-9. PMID 2110097.

| Part | Content | Vault notes |
|---|---|---|
| Definition | Effective number of codons from codon usage data, range 20 to 61 | [[Codon Usage Bias]] |
| Null expectation | ENC expected from third-position GC composition alone | [[Codon Usage Bias]], [[GC Content]] |

## How to use it

- L2: compute ENC for a gene with [[Codon Usage Bias]].
- L3: plot ENC against GC3s with the expected curve to separate composition from other biases.

## Caveats

- Later work showed that estimators sampling without replacement are more accurate for short genes than Wright's original estimator.
- Verified in this pass (web search): citation, DOI, PMID, the 20 to 61 range, independence from gene length and amino acid composition. The formulas used in the vault (homozygosity per degeneracy class and the GC3s expectation) are the standard ones attributed to this paper; their exact typography in the paper was not checked.
