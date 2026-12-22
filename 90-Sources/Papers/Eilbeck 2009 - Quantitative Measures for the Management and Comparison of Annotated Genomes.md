---
aliases:
  - Annotation Edit Distance paper
  - AED
tags:
  - type/source
  - domain/bioinformatics
  - level/L3
kind: paper
tier: A
authors:
  - Karen Eilbeck
  - Barry Moore
  - Carson Holt
  - Mark Yandell
journal: BMC Bioinformatics
year: 2009
url: "https://doi.org/10.1186/1471-2105-10-67"
access: free
---

# Eilbeck 2009 - Quantitative Measures for the Management and Comparison of Annotated Genomes

> [!abstract]
> The paper that introduced Annotation Edit Distance (AED) and Annotation Turnover to quantify how the gene annotations of a genome change from release to release.

## Why this source

Genome annotations are revised continuously, yet a release is usually summarized by its gene count. Eilbeck and colleagues proposed per-annotation measures of change, AED being the one later built into annotation pipelines for quality control.

## Coverage

Citation: Eilbeck K, Moore B, Holt C, Yandell M. "Quantitative measures for the management and comparison of annotated genomes". *BMC Bioinformatics* 10:67 (2009). doi:10.1186/1471-2105-10-67. Free at PMC2653490.

| Part | Content | Vault notes |
|---|---|---|
| Measures | Annotation Edit Distance, to quantify changes to individual annotations between releases; Annotation Turnover | [[Gene Annotation]] |
| Relation to prediction accuracy | AED resembles the sensitivity and specificity measures of the gene-prediction community but accounts for aspects such as alternative splicing | [[Gene Annotation]] |

## How to use it

- L3: read the definition of AED before interpreting per-gene quality scores of an annotation pipeline ([[Gene Annotation]]).

## Caveats

- Verified in this pass (web search): authors, title, journal, volume, article number, DOI, PMC record, the purpose of AED and Annotation Turnover, and the comparison with sensitivity and specificity. The exact formula of AED was not checked in the paper; the vault does not attribute one to it.
