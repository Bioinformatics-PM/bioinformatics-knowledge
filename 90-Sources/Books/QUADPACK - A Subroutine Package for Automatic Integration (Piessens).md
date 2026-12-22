---
aliases:
  - QUADPACK
tags:
  - type/source
  - domain/computer-science
  - domain/mathematics
  - level/L3
  - level/M1
kind: book
tier: A
authors:
  - Robert Piessens
  - Elise de Doncker-Kapenga
  - Christoph W. Überhuber
  - David K. Kahaner
institution: Springer
year: 1983
edition: "1st (Springer Series in Computational Mathematics, vol. 1)"
url: "https://doi.org/10.1007/978-3-642-61786-7"
access: paid
---

# QUADPACK - A Subroutine Package for Automatic Integration (Piessens)

> [!abstract]
> The book that documents QUADPACK, the Fortran library of automatic one-dimensional integrators (adaptive Gauss-Kronrod quadrature) that SciPy's `quad` still calls.

## Why this source

The primary reference for what `scipy.integrate.quad` does: QUADPACK routines estimate an integral and its error automatically, subdividing the interval where the error estimate is largest. SciPy's own history names QUADPACK among the Fortran libraries it wrapped from the start ([[Virtanen 2020 - SciPy 1.0 - Fundamental Algorithms for Scientific Computing in Python]]).

## Coverage

Piessens R, de Doncker-Kapenga E, Überhuber CW, Kahaner DK. *QUADPACK: A Subroutine Package for Automatic Integration*. Springer Series in Computational Mathematics 1, Springer-Verlag, Berlin Heidelberg (1983). ISBN 978-3-540-12553-2. doi:10.1007/978-3-642-61786-7. The Fortran code is public domain and distributed by netlib.

| Part | Content | Vault notes |
|---|---|---|
| Quadrature rules | Gauss and Gauss-Kronrod quadrature rules, the building blocks of the integrators | [[Numerical Integration]] |
| Automatic integrators | Globally adaptive subdivision (QAG, with a choice of 6 Gauss-Kronrod pairs) and variants for singular integrands and infinite intervals | [[Numerical Integration]], [[Improper Integral]] |

## How to use it

- L3: read the description of the automatic integrators once, then interpret `quad`'s error estimate and warnings with it.
- M1: the rules and error estimation chapters, when an integrand defeats the defaults.

## Caveats

- Paid (Springer); the netlib documentation of each routine is free.
- Verified in this pass (web search): authors, title, series and volume, year, ISBN, DOI, and from the netlib documentation that QAG uses a globally adaptive strategy with a choice of 6 Gauss-Kronrod pairs. Chapter titles were not verified, so rows are by topic.
