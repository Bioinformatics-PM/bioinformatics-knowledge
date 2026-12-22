---
aliases:
  - Holm 1979
  - Holm-Bonferroni paper
tags:
  - type/source
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Sture Holm
journal: Scandinavian Journal of Statistics
year: 1979
url: "https://www.jstor.org/stable/4615733"
access: paid
---

# Holm 1979 - A Simple Sequentially Rejective Multiple Test Procedure

> [!abstract]
> The paper that introduced the step-down "sequentially rejective Bonferroni test", now called the Holm or Holm-Bonferroni procedure: it controls the probability of at least one false rejection and rejects at least as much as Bonferroni.

## Why this source

It is the primary reference for the Holm procedure, the default replacement for the plain Bonferroni correction when the family-wise error rate must be controlled. It shows that the procedure keeps the prescribed level of protection against errors of the first kind for any combination of true hypotheses (strong control), with no assumption on the dependence between tests.

## Coverage

Citation: Holm S. "A simple sequentially rejective multiple test procedure". *Scandinavian Journal of Statistics* 6(2):65-70 (1979). JSTOR 4615733. Author affiliation: Chalmers University of Technology, Göteborg.

| Part | Content | Vault notes |
|---|---|---|
| Procedure | Sequentially rejective (step-down) Bonferroni test on ordered p-values | [[Family-Wise Error Rate]], [[Multiple Testing Correction]] |
| Guarantee | Prescribed level of protection against type I error for any combination of true hypotheses | [[Family-Wise Error Rate]] |
| Power | Uniformly more powerful than the classical Bonferroni test | [[Statistical Power]] |

## How to use it

- L2: read with [[Family-Wise Error Rate]] and implement the procedure on a vector of p-values.

## Caveats

- Verified in this pass: author, title, journal, volume, issue, pages, year, JSTOR identifier and the three points above through bibliographic records and secondary descriptions; the full text was not read.
- Holm called it the "sequentially rejective Bonferroni test"; the name Holm-Bonferroni came later.
