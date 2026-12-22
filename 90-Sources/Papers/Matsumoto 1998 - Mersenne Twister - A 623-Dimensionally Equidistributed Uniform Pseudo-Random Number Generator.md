---
aliases:
  - Mersenne Twister paper
  - MT19937
tags:
  - type/source
  - domain/computer-science
  - domain/mathematics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Makoto Matsumoto
  - Takuji Nishimura
journal: ACM Transactions on Modeling and Computer Simulation
year: 1998
url: "https://doi.org/10.1145/272991.272995"
access: partial
---

# Matsumoto 1998 - Mersenne Twister - A 623-Dimensionally Equidistributed Uniform Pseudo-Random Number Generator

> [!abstract]
> The original paper of the Mersenne Twister, the pseudo-random number generator behind Python's `random` module and NumPy's legacy `RandomState`.

## Why this source

It is the primary reference for the generator most scientific code used for two decades: its recurrence, its period $2^{19937} - 1$ and its 623-dimensional equidistribution, the properties that made it the default of many languages. Cite it for these properties rather than a secondary description.

## Coverage

Citation: Matsumoto M, Nishimura T. "Mersenne twister: a 623-dimensionally equidistributed uniform pseudo-random number generator". *ACM Transactions on Modeling and Computer Simulation* 8(1):3-30 (January 1998). doi:10.1145/272991.272995.

| Part | Content | Vault notes |
|---|---|---|
| Algorithm | A new uniform pseudo-random generator, the Mersenne Twister, with a reference C implementation MT19937 | [[Random Number Generation]] |
| Properties | Period $2^{19937} - 1$ (a Mersenne prime) and 623-dimensional equidistribution | [[Random Number Generation]] |

Cited in [[Random Number Generation]].

## How to use it

- L3: read the introduction and the statement of the properties after the L3 section of [[Random Number Generation]]; the equidistribution proofs assume linear algebra over the two-element field.

## Caveats

- Not cryptographically secure: the generator is linear, and the [[Python Documentation]] warns against using `random` for security purposes.
- Open access status on the publisher's site was not checked.
- Verified in this pass (web search): authors, title, journal, volume, issue, pages, date and DOI; the period and the 623-dimensional equidistribution of MT19937. A later reprint in a Springer book with other page numbers exists; it is not the paper cited here.
