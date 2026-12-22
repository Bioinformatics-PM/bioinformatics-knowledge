---
aliases:
  - Sved 1971
  - Sved formula
tags:
  - type/source
  - domain/biology
  - domain/mathematics
  - level/L3
kind: paper
tier: A
authors:
  - John A. Sved
journal: Theoretical Population Biology
year: 1971
url: "https://doi.org/10.1016/0040-5809(71)90011-6"
access: paid
---

# Sved 1971 - Linkage Disequilibrium and Homozygosity of Chromosome Segments in Finite Populations

> [!abstract]
> The paper that related linkage disequilibrium in a finite population to the probability that a chromosome segment is identical by descent, giving the classical approximation $E[r^2] \approx 1/(1 + 4Nc)$ for loci separated by recombination fraction $c$ in a population of size $N$.

## Why this source

It is the origin of the most quoted result on the balance between drift, which creates linkage disequilibrium, and recombination, which destroys it. Inverting the approximation turns observed $r^2$ at known distances into an estimate of the effective population size, which is why the formula is still used in LD-based estimators of $N_e$.

## Coverage

Citation: Sved JA. "Linkage disequilibrium and homozygosity of chromosome segments in finite populations". *Theoretical Population Biology* 2(2):125-141 (June 1971). doi:10.1016/0040-5809(71)90011-6.

| Part | Content | Vault notes |
|---|---|---|
| Identity of segments | Probability that a chromosome segment is homozygous (identical by descent) in a finite population | [[Identity by Descent]], [[Inbreeding]] |
| Expected LD | Approximation $E[r^2] \approx 1/(1 + 4Nc)$, $c$ the recombination fraction (segment length in Morgans) | [[Linkage Disequilibrium]] |
| Use | Estimating effective population size from LD | [[Effective Population Size]] |

Cited in [[Linkage Disequilibrium]].

## How to use it

- L3: use the result with [[Linkage Disequilibrium]] and [[Effective Population Size]]; the derivation is easier to follow in later reformulations than in the original.

## Caveats

- Paid (Elsevier); the journal record has no abstract, and the full text was not read.
- Verified in this pass (web search): author, title, journal, volume, issue, pages, year and DOI from the journal record; the formula and its use for $N_e$ from secondary sources (a 2013 reassessment and a 2009 paper by the same author). Some reference lists misdate the paper to 1977.
- The derivation was later revisited: the approximation holds for small $c$, large populations and with $N$ read as the effective size; it is an approximation, not an exact expectation.
