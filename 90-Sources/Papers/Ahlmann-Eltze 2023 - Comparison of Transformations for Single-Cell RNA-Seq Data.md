---
aliases:
  - Ahlmann-Eltze and Huber 2023
  - transformGamPoi paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L3
  - level/M1
kind: paper
tier: A
authors:
  - Constantin Ahlmann-Eltze
  - Wolfgang Huber
journal: Nature Methods
year: 2023
url: "https://doi.org/10.1038/s41592-023-01814-1"
access: free
---

# Ahlmann-Eltze 2023 - Comparison of Transformations for Single-Cell RNA-Seq Data

> [!abstract]
> A benchmark of the transformations applied to single-cell count matrices before dimensionality reduction (delta-method transformations such as the shifted logarithm, model residuals, latent-expression and factor-analysis approaches), finding that the shifted logarithm followed by PCA performs as well as or better than more sophisticated alternatives.

## Why this source

It is the reference for choosing a transformation of single-cell counts, and for the role of the pseudo-count in $\log(y + y_0)$. It shows that the pseudo-count and the scaling of counts by size factors interact, and gives a principled choice of $y_0$ from the overdispersion.

## Coverage

Citation: Ahlmann-Eltze C, Huber W. "Comparison of transformations for single-cell RNA-seq data". *Nature Methods* 20(5):665-672 (2023). doi:10.1038/s41592-023-01814-1. Free at PMC10172138; bioRxiv preprint 10.1101/2021.06.24.449781.

| Part | Content | Vault notes |
|---|---|---|
| Transformations | Shifted logarithm $\log(y + y_0)$ and other delta-method transformations, residual-based, latent-expression and factor-analysis approaches | [[Data Transformation]], [[Variance-Stabilizing Transformation]], [[Single-Cell Normalization]] |
| Pseudo-count | Recommended $y_0 = 1/(4\alpha)$, with $\alpha$ the typical overdispersion, instead of a fixed $y_0 = 1$; the size-factor scaling constant $L$ changes the effective pseudo-count (for about 5,000 UMIs per cell, $L = 10^6$ amounts to a pseudo-count of about 0.005) | [[Data Transformation]], [[Overdispersion]] |
| Benchmark | Simulated and real data; the shifted logarithm with PCA performed as well as or better than the alternatives | [[Principal Component Analysis]], [[Single-Cell RNA Sequencing]] |
| Software | Residual and delta-method transformations in the R/Bioconductor package transformGamPoi | [[Bioconductor]] |

## How to use it

- L3: read the introduction and the description of the shifted logarithm with [[Data Transformation]].
- M1: read the benchmark design before choosing a preprocessing pipeline for a single-cell project.

## Caveats

- Verified in this pass (web search): authors, title, journal, volume, issue, pages, year, DOI, PMC identifier, preprint DOI, the main conclusion, the form of the shifted logarithm, the recommended pseudo-count $1/(4\alpha)$, the example on the scaling constant $L$, and the software. The details of the benchmark metrics were not read.
