---
aliases:
  - Anscombe transform
  - Anscombe 1948
tags:
  - type/source
  - domain/statistics
  - level/L3
  - level/M1
kind: paper
tier: A
authors:
  - Francis J. Anscombe
journal: Biometrika
year: 1948
url: "https://doi.org/10.1093/biomet/35.3-4.246"
access: paid
---

# Anscombe 1948 - The Transformation of Poisson, Binomial and Negative-Binomial Data

> [!abstract]
> The paper that derived variance-stabilizing transformations for counts: a square root with an added constant for Poisson data, an arcsine form for binomial proportions and an inverse hyperbolic sine form for negative binomial data.

## Why this source

Count data have a variance that grows with the mean, which breaks methods that assume constant variance. Anscombe gave the transformations that make the variance approximately constant, including the Poisson form $2\sqrt{x + 3/8}$ now called the Anscombe transform. They are the ancestors of the variance-stabilizing transformations applied to sequencing counts.

## Coverage

Citation: Anscombe FJ. "The transformation of Poisson, binomial and negative-binomial data". *Biometrika* 35(3-4):246-254 (1948). doi:10.1093/biomet/35.3-4.246.

| Part | Content | Vault notes |
|---|---|---|
| Poisson | Square-root transformation with constant 3/8: $2\sqrt{x + 3/8}$ has variance close to 1 for large enough means | [[Data Transformation]], [[Poisson Distribution]] |
| Binomial | Arcsine-square-root transformation with corrections | [[Data Transformation]], [[Binomial Distribution]] |
| Negative binomial | Inverse hyperbolic sine transformation | [[Data Transformation]], [[Negative Binomial Distribution]], [[Variance-Stabilizing Transformation]] |

## How to use it

- L3: read after the delta method ([[Taylor Series]]) and [[Data Transformation]]; the derivations are short.

## Caveats

- Verified in this pass (web search): author, title, journal, volume, issue, pages, year and DOI; the Poisson form $2\sqrt{x + 3/8}$ (variance about 1 for large means), the arcsine form for binomial data and the inverse hyperbolic sine form for negative binomial data, through secondary descriptions and software documentation. Exact constants of the binomial and negative binomial forms not checked in the paper.
