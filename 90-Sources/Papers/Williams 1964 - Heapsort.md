---
aliases:
  - Williams 1964
  - Algorithm 232
tags:
  - type/source
  - domain/computer-science
  - level/L2
kind: paper
tier: S
authors:
  - J. W. J. Williams
journal: Communications of the ACM
year: 1964
url: "https://doi.org/10.1145/512274.512284"
access: paid
---

# Williams 1964 - Heapsort

> [!abstract]
> "Algorithm 232: Heapsort", the one-page *Communications of the ACM* algorithm that introduced heapsort and, with it, the binary heap stored in an array.

## Why this source

It is the original description of the array-embedded binary heap, the structure behind standard-library priority queues such as Python's `heapq`. Cite it for the history of the heap; learn the analysis from a textbook.

## Coverage

Citation: Williams JWJ. "Algorithm 232: Heapsort". *Communications of the ACM* 7(6):347-348 (June 1964). doi:10.1145/512274.512284

| Part | Content | Vault notes |
|---|---|---|
| Heapsort | Sorting by repeatedly extracting the extreme element of a heap kept in an array | [[Heap]], [[Sorting]] |

## How to use it

- L2: read after the heap chapter of [[Introduction to Algorithms (Cormen)]], as historical context for [[Heap]] and the heapsort of [[Sorting]].

## Caveats

- A short entry of the CACM algorithms section: a procedure, without the modern asymptotic analysis.
- Floyd's linear-time heap construction appeared separately later in 1964 (not covered by this note).
- Verified in this pass: authors, title, journal, volume, issue, pages and year from bibliographic records; the DOI is the one listed by secondary references and was not opened in the ACM Digital Library.
