---
aliases:
  - Boyer-Moore paper
tags:
  - type/source
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Robert S. Boyer
  - J Strother Moore
journal: Communications of the ACM
year: 1977
url: "https://www.cs.utexas.edu/~moore/publications/fstrpos.pdf"
access: free
---

# Boyer 1977 - A Fast String Searching Algorithm

> [!abstract]
> The paper that introduced the Boyer-Moore algorithm: compare the pattern with the text from right to left and use two precomputed tables to skip alignments, so that fewer text characters are inspected on average as the pattern gets longer.

## Why this source

The original description of the method that became the practical benchmark for exact string search. Its abstract states the counter-intuitive property that makes Boyer-Moore interesting: longer patterns are found faster.

## Coverage

Citation: Boyer RS, Moore JS. "A fast string searching algorithm". *Communications of the ACM* 20(10):762-772 (October 1977). Full text made available by the University of Texas at Austin (URL above).

| Part | Content | Vault notes |
|---|---|---|
| Problem | Find the first occurrence of a pattern string in a text string | [[Exact Pattern Matching]] |
| Algorithm | Right-to-left comparison with two shift tables (the bad-character and good-suffix heuristics of later textbooks) | [[Boyer-Moore Algorithm]] |
| Behaviour | Average number of characters inspected decreases as the pattern length increases | [[Boyer-Moore Algorithm]] |

## How to use it

- L3: after [[Boyer-Moore Algorithm]], read the description of the two tables and compare it with the textbook treatment in [[Algorithms on Strings, Trees, and Sequences (Gusfield)]] (ch. 2).

## Caveats

- Verified in this pass: authors, title, journal, volume, issue, pages, month, the UT Austin full text and the abstract's claims (first occurrence of a pattern; characters inspected decrease on average as the pattern length increases). The DOI was not verified.
- The paper searches for the first occurrence; reporting all occurrences and the linear worst-case refinements came later (see Gusfield).
- Secondary sources note that the paper gives its shift tables without a full construction procedure; textbooks supply it.
