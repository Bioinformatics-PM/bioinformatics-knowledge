---
aliases:
  - Squair et al. 2021
  - Pseudobulk versus single-cell differential expression
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L3
  - level/M1
kind: paper
tier: A
authors:
  - Jordan W. Squair
  - Grégoire Courtine
journal: Nature Communications
year: 2021
url: "https://doi.org/10.1038/s41467-021-25960-2"
access: free
---

# Squair 2021 - Confronting False Discoveries in Single-Cell Differential Expression

> [!abstract]
> A benchmark showing that differential expression methods which treat individual cells as independent replicates can report hundreds of false discoveries, and that pseudobulk methods, which account for variation between biological replicates, avoid them.

## Why this source

It is the reference for the pseudoreplication problem in single-cell RNA-seq: cells from the same individual are not independent samples of a condition, and ignoring this makes tests (whatever their distributional assumptions) far too confident. It uses ground-truth datasets rather than simulations alone.

## Coverage

Citation: Squair JW et al. (last author Courtine G). "Confronting false discoveries in single-cell differential expression". *Nature Communications* 12 (2021), published 28 September 2021. doi:10.1038/s41467-021-25960-2. Free full text at PMC8479118.

| Part | Content | Vault notes |
|---|---|---|
| Benchmark | Eighteen ground-truth datasets and fourteen widely used differential expression methods | [[Differential Expression Analysis]], [[Bioinformatics Tool Benchmarking]] |
| Main result | Pseudobulk methods outperform single-cell methods; the most widely used methods can find hundreds of differentially expressed genes in the absence of biological differences | [[Pseudobulk Differential Expression]], [[Pseudoreplication]] |
| Bias | Single-cell methods are biased toward highly expressed genes | [[Single-Cell RNA Sequencing]] |
| Remedy | Methods that account for between-replicate variation avoid the false discoveries | [[Biological Replicate]], [[Nonparametric Statistics]], [[Wilcoxon Rank-Sum Test]] |

## How to use it

- L3: read the abstract and main figures before running a cell-level test between conditions ([[Pseudobulk Differential Expression]]).
- M1: the methods section for the ground-truth design.

## Caveats

- Concerns comparisons between conditions with biological replicates (donors, animals); comparing clusters within one dataset (marker genes) is a different task.
- Verified in this pass (web search): title, first and last authors, journal, year, publication date, DOI, PMC identifier, and the statements in the coverage table (abstract level). Which individual tests (for example the Wilcoxon test) behave how was not checked in the full text.
