---
aliases:
  - Akey et al. 2007
  - Batch confounding in HapMap expression data
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - domain/scientific-practice
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Joshua M. Akey
  - Shameek Biswas
  - Jeffrey T. Leek
  - John D. Storey
journal: Nature Genetics
year: 2007
url: "https://doi.org/10.1038/ng0707-807"
access: paid
---

# Akey 2007 - On the Design and Analysis of Gene Expression Studies in Human Populations

> [!abstract]
> A correspondence showing that a reported gene expression difference between HapMap populations of European and Asian ancestry could be a batch effect, because the arrays of each population were processed at different times.

## Why this source

It is a compact, real case of design confounding in genomics: population (the variable of interest) was highly correlated with processing date (a technical batch), so the two could not be separated. The authors' advice, to balance or randomize the design with respect to processing, is the lesson of [[Confounding]] and [[Randomization]] in one page.

## Coverage

Citation: Akey JM, Biswas S, Leek JT, Storey JD. "On the design and analysis of gene expression studies in human populations". *Nature Genetics* 39(7):807-808 (2007). doi:10.1038/ng0707-807. Comments on Spielman RS et al., *Nature Genetics* 39:226-231 (2007).

| Part | Content | Vault notes |
|---|---|---|
| Problem | Processing dates of the expression arrays were highly correlated with population (CEU versus CHB and JPT), so expression differences could reflect batch | [[Confounding]], [[Batch Effect]] |
| Recommendation | Balance or randomize the study design with respect to sex, time of sample preparation and processing, and array batch | [[Randomization]], [[Randomized Block Design]] |

## How to use it

- L2: read it as the worked case for [[Confounding]]; then read [[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]], which generalizes the problem.

## Caveats

- Paid; two pages. The reanalysis figures (share of genes varying with processing year) come from related work by the same group and were not checked in this letter.
- Verified in this pass (web search): authors' surnames, title, journal, volume, pages, year, DOI, the commented paper, the main argument and the design recommendation, through secondary sources and a reanalysis by the same group. Authors' first names and the issue number (7, from the DOI) were not checked against the publisher's page.
