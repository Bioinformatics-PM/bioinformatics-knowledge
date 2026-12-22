---
aliases:
  - Amdahl 1967
  - Amdahl's law paper
tags:
  - type/source
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Gene M. Amdahl
journal: AFIPS Conference Proceedings, Spring Joint Computer Conference
year: 1967
url: "https://doi.org/10.1145/1465482.1465560"
access: paid
---

# Amdahl 1967 - Validity of the Single Processor Approach to Achieving Large Scale Computing Capabilities

> [!abstract]
> Gene Amdahl's three-page conference paper arguing that the sequential part of a workload limits what adding parallel processors can achieve, the argument now stated as Amdahl's law.

## Why this source

Amdahl's law is the first tool for deciding whether parallelizing a program is worth it; this is its origin. It is cited for the history and the idea; the formula itself is derived in [[Parallel Computing]].

## Coverage

Citation: Amdahl GM. "Validity of the single processor approach to achieving large scale computing capabilities". *AFIPS Spring Joint Computer Conference* (Atlantic City, NJ, 18-20 April 1967), AFIPS Conference Proceedings vol. 30, pp. 483-485. doi:10.1145/1465482.1465560. The author was at IBM, Sunnyvale, California.

| Part | Content | Vault notes |
|---|---|---|
| Argument | The fraction of the work that must run sequentially bounds the speed-up obtainable from parallel processors | [[Parallel Computing]] |

## How to use it

- L2: read it after the derivation in [[Parallel Computing]]; the paper argues in words and numbers, and the modern formula is the conventional statement of that argument.
- L3: read it together with [[Gustafson 1988 - Reevaluating Amdahl's Law]], which questions its fixed-problem-size assumption.

## Caveats

- Verified in this pass (web search): author, affiliation, title, conference, dates, place, volume, pages and DOI; it is described as Amdahl's first publication on what became known as Amdahl's law. The full text was not read, so no wording or number from it is quoted in the vault.
- Access marked paid: the ACM Digital Library record is behind a subscription, although copies circulate on course websites.
