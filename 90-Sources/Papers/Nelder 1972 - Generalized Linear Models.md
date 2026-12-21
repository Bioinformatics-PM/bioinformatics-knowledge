---
aliases:
  - Nelder and Wedderburn 1972
  - GLM paper
tags:
  - type/source
  - domain/statistics
  - domain/mathematics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - John A. Nelder
  - Robert W. M. Wedderburn
journal: Journal of the Royal Statistical Society, Series A
year: 1972
url: "https://doi.org/10.2307/2344614"
access: partial
---

# Nelder 1972 - Generalized Linear Models

> [!abstract]
> The paper that introduced generalized linear models: one framework for linear, logistic, Poisson and other regressions on exponential-family data, fitted by maximum likelihood through iterative weighted linear regression.

## Why this source

The landmark origin of the GLM framework used by every RNA-seq count model and every logistic regression, and of the fitting algorithm (iteratively reweighted least squares) that statistical software still runs by default.

## Coverage

Citation: Nelder JA, Wedderburn RWM. "Generalized linear models". *Journal of the Royal Statistical Society, Series A* 135(3):370-384 (1972). doi:10.2307/2344614.

| Part | Content | Vault notes |
|---|---|---|
| Model | Observations from an exponential family whose systematic effects can be made linear through a link function | [[Generalized Linear Model]] |
| Fitting | Maximum likelihood estimates computed by iterative weighted linear regression | [[Newton's Method]], [[Maximum Likelihood Estimation]] |

## How to use it

- L3: read after logistic and Poisson regression, for the unifying idea and the fitting algorithm; modern textbooks give the same material with more examples.

## Caveats

- Verified in this pass (web search): authors, title, journal, volume, issue, pages, year, DOI, and the abstract's description of the method (iterative weighted linear regression giving maximum likelihood estimates for exponential-family observations with linear systematic effects). The full text was not opened.
- Access: the publisher page is behind a paywall; copies circulate on course websites.
