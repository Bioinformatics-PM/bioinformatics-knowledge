---
aliases:
  - Bioconductor 2015 paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Wolfgang Huber
  - Vincent J. Carey
  - Robert Gentleman
  - et al.
journal: Nature Methods
year: 2015
url: "https://doi.org/10.1038/nmeth.3252"
access: free
---

# Huber 2015 - Orchestrating High-Throughput Genomic Analysis with Bioconductor

> [!abstract]
> A perspective by the Bioconductor project leaders describing the project for users and contributors: an ecosystem of interoperable R packages built on shared data structures for genomic intervals and multi-sample experiments.

## Why this source

It is the reference description of Bioconductor's design, peer-reviewed and written by its core developers, and it explains why packages interoperate: they share containers such as the genomic ranges classes and `SummarizedExperiment`. The [[Bioconductor]] tool note (tier C) points to it; concept notes cite this paper instead.

## Coverage

Citation: Huber W, Carey VJ, Gentleman R, et al. "Orchestrating high-throughput genomic analysis with Bioconductor". *Nature Methods* 12(2):115-121 (2015). doi:10.1038/nmeth.3252. Free author manuscript: PMC4509590.

| Part | Content | Vault notes |
|---|---|---|
| The project | Bioconductor as interoperable packages based on the R language (934 packages at the time of writing) | [[R Programming]] |
| Ranges infrastructure | Data structures, algorithms and utilities for genomic intervals: arithmetic, set operations, summarization; the `GenomicRanges` classes | [[R Programming]], [[Genomic Interval Arithmetic]] |
| Multi-sample experiments | The `SummarizedExperiment` class for experiments and studies with multiple samples | [[R Programming]], [[Data Frame]] |

## How to use it

- L2: read it when starting the Bioconductor part of [[Coursera JHU - Genomic Data Science Specialization]] or [[HarvardX PH525x - Data Analysis for the Life Sciences]], to see how the packages fit together.
- L3: return to it before choosing data structures for a transcriptomics project.

## Caveats

- A 2015 snapshot: package counts and some class names have evolved; check current package documentation and vignettes.
- Verified in this pass: authors (first three), title, journal, volume, issue, pages, DOI, PMC record, the ranges infrastructure and `SummarizedExperiment` statements, and the package count at the time.
