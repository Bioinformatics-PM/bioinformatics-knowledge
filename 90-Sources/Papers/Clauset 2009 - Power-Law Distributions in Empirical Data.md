---
aliases:
  - Clauset, Shalizi and Newman 2009
  - Power-law fitting
tags:
  - type/source
  - domain/statistics
  - domain/mathematics
  - level/L2
  - level/L3
  - level/M1
kind: paper
tier: A
authors:
  - Aaron Clauset
  - Cosma Rohilla Shalizi
  - M. E. J. Newman
journal: SIAM Review
year: 2009
url: "https://doi.org/10.1137/070710111"
access: free
---

# Clauset 2009 - Power-Law Distributions in Empirical Data

> [!abstract]
> The standard reference on how to fit and test power-law distributions: maximum-likelihood estimation of the exponent, a Kolmogorov-Smirnov criterion for the lower cutoff, a goodness-of-fit test, and a reanalysis of 24 data sets claimed to follow power laws.

## Why this source

It explains why least-squares fits on log-log plots give biased exponents and no test of fit, and replaces them with a complete, reproducible procedure. Free on arXiv (0706.1062), with the authors' code linked there.

## Coverage

Citation: Clauset A, Shalizi CR, Newman MEJ. "Power-law distributions in empirical data". *SIAM Review* 51(4):661-703 (2009). doi:10.1137/070710111. Preprint arXiv:0706.1062.

| Part | Content | Vault notes |
|---|---|---|
| Problem | Least-squares fitting of power-law data can give substantially inaccurate exponents and no indication of whether a power law fits | [[Power Law]], [[Least Squares]] |
| Method | Maximum-likelihood estimation of the exponent, Kolmogorov-Smirnov statistic to choose the lower bound $x_{\min}$, goodness-of-fit test, comparison with alternative distributions | [[Power Law]], [[Maximum Likelihood Estimation]], [[Model Selection]] |
| Applications | 24 real-world data sets previously conjectured to follow power laws: some consistent with a power law, others not | [[Power Law]], [[Degree Distribution]] |

Cited in [[Power Law]].

## How to use it

- L2: read the introduction and the section on fitting, alongside [[Power Law]].
- L3 to M1: implement the full procedure (estimate $x_{\min}$, test fit, compare with a log-normal) on a real degree distribution.

## Caveats

- Long and technical; the appendices hold the derivations.
- Verified in this pass: authors, title, journal, volume, issue, pages, DOI, arXiv number and the main claims of the abstract. Section titles were not checked.
