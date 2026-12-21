---
aliases:
  - Benjamini and Yekutieli 2001
  - BY procedure paper
tags:
  - type/source
  - domain/statistics
  - level/L3
  - level/M1
kind: paper
tier: S
authors:
  - Yoav Benjamini
  - Daniel Yekutieli
journal: The Annals of Statistics
year: 2001
url: "https://doi.org/10.1214/aos/1013699998"
access: free
---

# Benjamini 2001 - The Control of the False Discovery Rate in Multiple Testing Under Dependency

> [!abstract]
> Shows that the Benjamini-Hochberg procedure still controls the false discovery rate when the test statistics have positive regression dependency on the true nulls (PRDS), and gives a more conservative version that controls it under any dependence.

## Why this source

The 1995 proof of the Benjamini-Hochberg procedure assumes independent test statistics, which genes, variants and peaks are not. This paper extends the guarantee to positive dependence, a condition that covers many practical cases (such as comparisons of many treatments with one control, or multivariate normal statistics with positive correlations), and proposes the Benjamini-Yekutieli procedure, BH at level $q / \sum_{i=1}^m 1/i$, valid for arbitrary dependence.

## Coverage

Citation: Benjamini Y, Yekutieli D. "The control of the false discovery rate in multiple testing under dependency". *The Annals of Statistics* 29(4):1165-1188 (2001). doi:10.1214/aos/1013699998.

| Part | Content | Vault notes |
|---|---|---|
| PRDS | BH controls the FDR under positive regression dependency on the subset of true nulls | [[Benjamini-Hochberg Procedure]], [[False Discovery Rate]] |
| Examples | Many treatments against one control; positively correlated multivariate normal and multivariate t statistics | [[Benjamini-Hochberg Procedure]] |
| Arbitrary dependence | BH at level $q / \sum_{i=1}^m 1/i$ (the BY procedure) | [[Benjamini-Hochberg Procedure]] |

## How to use it

- L3: the statement of the two theorems, after [[Benjamini-Hochberg Procedure]]; skip the proofs on first reading.

## Caveats

- The BY correction is much more conservative than BH and is rarely needed in practice.
- Verified in this pass: authors, title, journal, volume, issue, pages, DOI, and the two results through the publisher's record and secondary sources; the theorem statements were not read in the full text.
