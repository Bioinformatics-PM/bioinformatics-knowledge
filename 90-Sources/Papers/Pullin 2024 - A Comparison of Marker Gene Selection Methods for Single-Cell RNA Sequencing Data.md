---
aliases:
  - Pullin and McCarthy 2024
  - Marker gene selection benchmark
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L3
  - level/M1
kind: paper
tier: A
authors:
  - Jeffrey M. Pullin
  - Davis J. McCarthy
journal: Genome Biology
year: 2024
url: "https://doi.org/10.1186/s13059-024-03183-0"
access: free
---

# Pullin 2024 - A Comparison of Marker Gene Selection Methods for Single-Cell RNA Sequencing Data

> [!abstract]
> A benchmark of 59 methods for selecting marker genes of single-cell clusters, concluding that simple methods, especially the Wilcoxon rank-sum test, Student's t-test and logistic regression, perform well.

## Why this source

Marker genes are how clusters are turned into cell types, and every single-cell toolkit has a default method for them. This paper compares those methods on real and simulated data and explains why marker selection is a different task from differential expression between conditions.

## Coverage

Citation: Pullin JM, McCarthy DJ. "A comparison of marker gene selection methods for single-cell RNA sequencing data". *Genome Biology* 25:56 (2024), published 26 February 2024. doi:10.1186/s13059-024-03183-0. Free full text at PMC10895860.

| Part | Content | Vault notes |
|---|---|---|
| Benchmark | 59 marker selection methods, 14 real scRNA-seq datasets and over 170 simulated datasets | [[Bioinformatics Tool Benchmarking]], [[Single-Cell Clustering]] |
| Main result | Simple methods, especially the Wilcoxon rank-sum test, Student's t-test and logistic regression, perform well | [[Wilcoxon Rank-Sum Test]], [[Student's t-Test]], [[Logistic Regression]] |
| Strategies | Seurat and Scanpy compare each cluster with all other cells (one-vs-rest); scran uses pairwise comparisons between clusters | [[Cell Type Annotation]] |
| Scope | Marker selection is conceptually and practically distinct from general differential expression, and leads to different recommendations | [[Differential Expression Analysis]] |

## How to use it

- L3: read the abstract and the results figures with [[Wilcoxon Rank-Sum Test]] before choosing a marker method.
- M1: read the discussion of one-vs-rest versus pairwise strategies when annotating clusters ([[Cell Type Annotation]]).

## Caveats

- Toolkit defaults change between versions; check the documentation of the version used.
- Verified in this pass (web search): authors, title, journal, volume, article number, publication date, DOI, PMC identifier, and the statements in the coverage table (abstract and summary level).
