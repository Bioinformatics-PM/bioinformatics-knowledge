---
aliases:
  - Subramanian 2005
  - GSEA paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L3
kind: paper
tier: S
authors:
  - Aravind Subramanian
  - Pablo Tamayo
  - Vamsi K. Mootha
  - Sayan Mukherjee
  - Benjamin L. Ebert
  - Michael A. Gillette
  - Amanda Paulovich
  - Scott L. Pomeroy
  - Todd R. Golub
  - Eric S. Lander
  - Jill P. Mesirov
journal: Proceedings of the National Academy of Sciences of the USA
year: 2005
url: "https://doi.org/10.1073/pnas.0506580102"
access: free
---

# Subramanian 2005 - Gene Set Enrichment Analysis

> [!abstract]
> "Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles": the GSEA method, which asks whether the genes of a predefined set sit toward the top or bottom of a ranked gene list, with significance from permutations of the phenotype labels.

## Why this source

It is the reference for GSEA, one of the most used tools for interpreting expression data at the level of pathways. It is also a textbook case of how to design a permutation test on structured data: by permuting the sample (phenotype) labels rather than the genes, the null distribution keeps the correlation between genes.

## Coverage

Citation: Subramanian A, Tamayo P, Mootha VK, et al. "Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles". *PNAS* 102(43):15545-15550 (2005). doi:10.1073/pnas.0506580102. PMID 16199517. Free full text at PMC1239896.

| Part | Content | Vault notes |
|---|---|---|
| Ranking | Genes ranked by the correlation of their expression with the class distinction | [[Gene Set Enrichment Analysis]] |
| Statistic | Enrichment score: maximum deviation from zero of a running sum, a weighted Kolmogorov-Smirnov-like statistic | [[Kolmogorov-Smirnov Test]], [[Gene Set Enrichment Analysis]] |
| Significance | Phenotype labels permuted and the score recomputed to build its null distribution; this preserves gene-gene correlation | [[Permutation Test]] |
| Resources | Software and an initial database of 1,325 gene sets | [[Gene Set Enrichment Analysis]] |

## How to use it

- L2: the significance section, with [[Permutation Test]].
- L3: the whole method, with [[Gene Set Enrichment Analysis]] and [[Kolmogorov-Smirnov Test]].

## Caveats

- Verified in this pass: authors, title, journal, volume, issue, pages, DOI, PMID, PMC identifier, and the points above through the abstract and search excerpts of the full text; the methods section was not read line by line.
- The multiple-testing part of GSEA (FDR across gene sets) is not covered here.
