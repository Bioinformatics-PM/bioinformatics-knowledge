---
aliases:
  - Storey and Tibshirani 2003
  - q-value paper
tags:
  - type/source
  - domain/statistics
  - domain/bioinformatics
  - level/L3
kind: paper
tier: S
authors:
  - John D. Storey
  - Robert Tibshirani
journal: Proceedings of the National Academy of Sciences of the USA
year: 2003
url: "https://pubmed.ncbi.nlm.nih.gov/12883005/"
access: free
---

# Storey 2003 - Statistical Significance for Genomewide Studies

> [!abstract]
> The paper that brought the q-value to genomics: a per-feature measure of significance in terms of the false discovery rate, as the p-value is in terms of the false positive rate.

## Why this source

Genome-wide studies test thousands of features, so the usual p-value cutoffs of 0.01 or 0.05 let through many false positives. This paper proposes attaching a q-value to each feature: calling significant all features with q-value at most 5 % gives a false discovery rate of 5 % among the significant features. It is the reference for the `qvalue` approach and for estimating the proportion of true nulls from the p-value histogram.

## Coverage

Citation: Storey JD, Tibshirani R. "Statistical significance for genomewide studies". *PNAS* 100(16):9440-9445 (2003). PMID 12883005. Free full text at PMC170937.

| Part | Content | Vault notes |
|---|---|---|
| Problem | Thousands of simultaneous tests; standard p-value cutoffs give many false positives | [[Multiple Testing Correction]] |
| q-value | Significance measured in terms of the false discovery rate rather than the false positive rate | [[Q-Value]], [[False Discovery Rate]] |
| Reading | Features with q-value at most 5 % called significant: an FDR of 5 % among them | [[False Discovery Rate]] |

## How to use it

- L3: with [[Q-Value]], after [[False Discovery Rate]] and [[Benjamini-Hochberg Procedure]].

## Caveats

- Verified in this pass: authors, title, journal, volume, issue, first page, PMID, PMC identifier, and the points above through the abstract and search excerpts; the estimator of the null proportion was not checked in the full text.
