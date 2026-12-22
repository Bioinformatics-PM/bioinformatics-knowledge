---
aliases:
  - Genomic control paper
  - Devlin and Roeder 1999
tags:
  - type/source
  - domain/statistics
  - domain/bioinformatics
  - level/L3
  - level/M1
kind: paper
tier: A
authors:
  - Bernie Devlin
  - Kathryn Roeder
journal: Biometrics
year: 1999
url: "https://www.biostat.jhsph.edu/~iruczins/teaching/misc/gwas/papers/devlin1999.pdf"
access: free
---

# Devlin 1999 - Genomic Control for Association Studies

> [!abstract]
> The paper that introduced genomic control: in a case-control association study, population structure and cryptic relatedness inflate test statistics by a roughly constant factor $\lambda$, which can be estimated from many markers and divided out.

## Why this source

It is the origin of the inflation factor $\lambda$ reported with every genome-wide association study and read off its Q-Q plot. The idea is that confounding by ancestry or relatedness affects all markers alike, so the bulk of the test statistics, mostly from null markers, measures the inflation.

## Coverage

Citation: Devlin B, Roeder K. "Genomic control for association studies". *Biometrics* 55(4):997-1004 (1999).

| Part | Content | Vault notes |
|---|---|---|
| Problem | Population substructure and cryptic relatedness make association test statistics larger than their null distribution predicts | [[Population Stratification]], [[Genome-Wide Association Study]] |
| Method | Estimate the inflation factor $\lambda$ from the test statistics of many markers and rescale the statistics by it | [[Q-Q Plot]], [[Chi-Square Distribution]] |

## How to use it

- L3: read the introduction with [[Q-Q Plot]] and [[Population Stratification]].
- M1: compare with principal-component correction ([[Price 2006 - Principal Components Analysis Corrects for Stratification in Genome-Wide Association Studies]]) and with LD score regression ([[Bulik-Sullivan 2015 - LD Score Regression Distinguishes Confounding from Polygenicity in Genome-Wide Association Studies]]).

## Caveats

- Verified in this pass (web search): authors, title, journal, volume, issue, pages and year. The robust estimate of $\lambda$ as the median of the observed 1-df chi-square statistics divided by the null median (about 0.455) is described this way in later literature; some authors attribute the median form to follow-up papers by the same group, so cite this paper for the genomic-control principle. The URL is a course-hosted copy of the article; the publisher's DOI was not verified.
