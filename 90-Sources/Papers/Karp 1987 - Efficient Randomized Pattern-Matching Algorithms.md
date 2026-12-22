---
aliases:
  - Karp-Rabin paper
  - Rabin-Karp paper
tags:
  - type/source
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Richard M. Karp
  - Michael O. Rabin
journal: IBM Journal of Research and Development
year: 1987
url: "https://ieeexplore.ieee.org/document/5390135"
access: paid
---

# Karp 1987 - Efficient Randomized Pattern-Matching Algorithms

> [!abstract]
> The paper that introduced fingerprint-based string matching: strings are represented by much shorter fingerprints, and the algorithms compare fingerprints instead of the strings themselves.

## Why this source

The origin of the [[Rabin-Karp Algorithm]] and a landmark of randomized algorithm design applied to strings. Its abstract states the two properties that make the method attractive: a constant number of storage locations and essentially real-time operation.

## Coverage

Citation: Karp RM, Rabin MO. "Efficient randomized pattern-matching algorithms". *IBM Journal of Research and Development* 31(2):249-260 (March 1987). An earlier version appeared as a 1981 Harvard technical report with the same title.

| Part | Content | Vault notes |
|---|---|---|
| Abstract | Strings of length $n$ represented by short fingerprints; efficiency from manipulating fingerprints; constant storage, essentially real time | [[Rabin-Karp Algorithm]], [[Rolling Hash]] |
| Method | Randomized fingerprint functions for pattern matching | [[Randomized Algorithm]], [[Hash Function]] |

Cited in [[Rabin-Karp Algorithm]].

## How to use it

- L2: read the abstract and the definition of fingerprints with [[Rabin-Karp Algorithm]]; the textbook presentation in [[Introduction to Algorithms (Cormen)]], ch. 32, is easier for a first reading.
- L3: read the probabilistic analysis with [[Randomized Algorithm]].

## Caveats

- Paid (IEEE Xplore).
- Verified in this pass: authors, title, journal, volume, issue, pages, year, the 1981 technical report, and the abstract's statements (fingerprints, constant storage, essentially real time). Section numbers were not verified.
