---
aliases:
  - KMP paper
tags:
  - type/source
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Donald E. Knuth
  - James H. Morris Jr.
  - Vaughan R. Pratt
journal: SIAM Journal on Computing
year: 1977
url: "https://doi.org/10.1137/0206024"
access: partial
---

# Knuth 1977 - Fast Pattern Matching in Strings

> [!abstract]
> The paper that published the Knuth-Morris-Pratt algorithm: all occurrences of one string in another, found in time proportional to the sum of their lengths.

## Why this source

The original statement of the linear-time, left-to-right exact matcher that textbooks present through the failure (prefix) function. Read it after the textbook version for the authors' own derivation and its theoretical applications.

## Coverage

Citation: Knuth DE, Morris JH Jr, Pratt VR. "Fast pattern matching in strings". *SIAM Journal on Computing* 6(2):323-350 (1977). doi:10.1137/0206024.

| Part | Content | Vault notes |
|---|---|---|
| Algorithm | Finding all occurrences of a pattern in a text in time proportional to the sum of the lengths | [[Knuth-Morris-Pratt Algorithm]], [[Exact Pattern Matching]] |
| Theory | A theoretical application: recognizing concatenations of even palindromes in linear time | [[State Machine]] |

## How to use it

- L3: after [[Knuth-Morris-Pratt Algorithm]] and the textbook chapter in [[Introduction to Algorithms (Cormen)]] (ch. 32), read the presentation of the algorithm and its analysis.

## Caveats

- Verified in this pass: authors, title, journal, volume, issue, pages, DOI and the abstract's claims (all occurrences, time proportional to the sum of the lengths; the palindrome application).
- The history of the method (an earlier report by Morris and Pratt, Knuth's independent derivation) is described in secondary sources and was not verified here.
- Paywalled at SIAM; access through an institution.
