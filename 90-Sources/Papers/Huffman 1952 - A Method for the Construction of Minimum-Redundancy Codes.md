---
aliases:
  - Huffman paper
tags:
  - type/source
  - domain/computer-science
  - domain/mathematics
  - level/L2
kind: paper
tier: S
authors:
  - David A. Huffman
journal: Proceedings of the IRE
year: 1952
url: "https://doi.org/10.1109/JRPROC.1952.273898"
access: paid
---

# Huffman 1952 - A Method for the Construction of Minimum-Redundancy Codes

> [!abstract]
> The paper that introduced Huffman coding: a construction of an optimal (minimum-redundancy) prefix code for a finite set of messages with known probabilities.

## Why this source

It is the original statement of the merge-the-two-least-probable rule, the standard first example of a greedy algorithm proved optimal by an exchange argument, and the basis of the symbol codes taught before entropy coding.

## Coverage

Citation: Huffman DA. "A method for the construction of minimum-redundancy codes". *Proceedings of the IRE* 40(9):1098-1101 (September 1952). doi:10.1109/JRPROC.1952.273898.

| Part | Content | Vault notes |
|---|---|---|
| Problem | Code a finite ensemble of messages with minimum expected number of coding digits, without ambiguity | [[Greedy Algorithm]], [[Data Compression]] |
| Method | Repeatedly combine the least probable messages; the procedure yields an optimal code | [[Greedy Algorithm]] |

## How to use it

- L2: read after implementing the algorithm; the textbook proofs (two exchange lemmas) are easier to follow than the original presentation.

## Caveats

- Verified in this pass (web search): author, title, journal, volume, issue, pages and DOI (IEEE Xplore record). One reference list gives the issue as 10; the IEEE Xplore record gives 9.
- Paid on IEEE Xplore; the method details were not checked in the full text.
