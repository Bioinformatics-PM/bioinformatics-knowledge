---
aliases:
  - LD score regression paper
  - LDSC
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/M1
kind: paper
tier: A
authors:
  - Brendan K. Bulik-Sullivan
  - Po-Ru Loh
  - Hilary K. Finucane
  - et al.
journal: Nature Genetics
year: 2015
url: "https://doi.org/10.1038/ng.3211"
access: free
---

# Bulik-Sullivan 2015 - LD Score Regression Distinguishes Confounding from Polygenicity in Genome-Wide Association Studies

> [!abstract]
> The paper that introduced LD score regression: regressing association chi-square statistics on each variant's linkage-disequilibrium score separates inflation due to many small true effects (polygenicity) from inflation due to confounding.

## Why this source

Both polygenicity and confounding biases (cryptic relatedness, population stratification) inflate the distribution of GWAS test statistics, so an inflated Q-Q plot alone cannot say which is present. The paper shows that, in many large GWAS, polygenicity accounts for most of the inflation, and that the intercept of the regression measures confounding.

## Coverage

Citation: Bulik-Sullivan BK, Loh P-R, Finucane HK, et al. "LD Score regression distinguishes confounding from polygenicity in genome-wide association studies". *Nature Genetics* 47(3):291-295 (2015). doi:10.1038/ng.3211. Free at PMC4495769.

| Part | Content | Vault notes |
|---|---|---|
| Problem | Polygenicity and confounding both inflate GWAS test statistics | [[Q-Q Plot]], [[Genome-Wide Association Study]], [[Population Stratification]] |
| Method | Regression of chi-square statistics on LD scores; the intercept minus one estimates the mean contribution of confounding | [[Linkage Disequilibrium]], [[Linear Regression]] |
| Result | In many large GWAS, polygenicity explains most of the inflation; the intercept is proposed as a more powerful and accurate correction factor than genomic control | [[Heritability]] |

## How to use it

- M1: read after [[Genome-Wide Association Study]], [[Linkage Disequilibrium]] and [[Devlin 1999 - Genomic Control for Association Studies]].

## Caveats

- Verified in this pass (web search): authors (first three), title, journal, volume, issue, pages, year, DOI, PMC identifier, the abstract's claims (polygenicity accounts for most inflation in many large GWAS; intercept as correction factor) and the interpretation of the intercept. Simulation details not read; the intercept is biased if the reference LD scores do not match the study population.
