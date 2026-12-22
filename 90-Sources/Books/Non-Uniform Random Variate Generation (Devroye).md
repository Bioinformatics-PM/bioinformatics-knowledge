---
aliases:
  - Devroye 1986
  - Non-Uniform Random Variate Generation
tags:
  - type/source
  - domain/computer-science
  - domain/statistics
  - level/L2
  - level/L3
  - level/M1
kind: book
tier: A
authors:
  - Luc Devroye
institution: Springer-Verlag
year: 1986
edition: "1st"
url: "https://link.springer.com/book/10.1007/978-1-4613-8643-8"
access: free
---

# Non-Uniform Random Variate Generation (Devroye)

> [!abstract]
> The reference monograph on turning uniform random numbers into draws from other distributions: general principles (inversion, rejection, composition), discrete methods, and dedicated algorithms for the common continuous, discrete and multivariate laws.

## Why this source

Every textbook sampler, from the exponential by inversion to the binomial and the multinomial, is treated here with its correctness proof and its expected cost, in one consistent framework. Out of print, it is distributed free by the author, which makes it the natural citation for sampling methods.

## Coverage

Citation: Devroye L. *Non-Uniform Random Variate Generation*. Springer-Verlag, New York (1986). ISBN 978-0-387-96305-1. doi:10.1007/978-1-4613-8643-8. Coverage by topic (chapter numbers not verified in this pass).

| Part | Content | Vault notes |
|---|---|---|
| General principles | Inversion of the distribution function, the rejection method, composition (mixtures) | [[Random Variate Generation]] |
| Discrete random variates | Inversion by sequential or guided search, table methods, the alias method | [[Random Variate Generation]] |
| Specific distributions | Normal, gamma, binomial, Poisson, multinomial and other laws | [[Random Variate Generation]], [[Binomial Distribution]], [[Multinomial Distribution]] |

Cited in [[Random Variate Generation]].

## How to use it

- L2: the general principles (inversion and rejection) with [[Random Variate Generation]].
- L3 to M1: the discrete methods and the binomial and multinomial algorithms before writing a fast population simulator.

## Caveats

- 1986: the principles are permanent, but the algorithms that current libraries use for some laws postdate it; check the library documentation ([[NumPy Documentation]]) for what a given sampler implements.
- Verified in this pass (web search): author, title, publisher, year, ISBN, DOI and the free availability of the author's web edition. The table of contents was not checked chapter by chapter.
