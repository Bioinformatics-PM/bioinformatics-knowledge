---
aliases:
  - Navarro survey
tags:
  - type/source
  - domain/computer-science
  - level/L3
  - level/M1
kind: paper
tier: S
authors:
  - Gonzalo Navarro
journal: ACM Computing Surveys
year: 2001
url: "https://doi.org/10.1145/375360.375365"
access: free
---

# Navarro 2001 - A Guided Tour to Approximate String Matching

> [!abstract]
> The reference survey of string matching allowing errors: the problem, its relevance, its statistical behavior, its history, and the central ideas and complexities of the algorithms, focused on online searching and mostly on the edit distance.

## Why this source

One survey that organizes decades of algorithms for finding a pattern in a text with errors, with their complexities side by side. It is the natural next reading after [[Approximate Pattern Matching]], before the original papers.

## Coverage

Citation: Navarro G. "A guided tour to approximate string matching". *ACM Computing Surveys* 33(1):31-88 (2001). doi:10.1145/375360.375365. A PDF is hosted on the author's University of Chile page and in the university repository.

| Part | Content | Vault notes |
|---|---|---|
| Problem | String matching allowing errors, mostly under the edit distance; online searching (the text is not preprocessed) | [[Approximate Pattern Matching]], [[Edit Distance]] |
| Analysis | Statistical behavior of the problem, history and current developments | [[Approximate Pattern Matching]] |
| Algorithms | Central ideas of the algorithms and their complexities | [[Approximate Pattern Matching]], [[Bit-Parallel String Matching]] |

Cited in [[Approximate Pattern Matching]].

## How to use it

- L3: read the problem statement and the overview after implementing the dynamic programming search of [[Approximate Pattern Matching]].
- M1: use it as a map of the literature on filtering, automata and bit-parallel algorithms before reading the original papers.

## Caveats

- Verified in this pass: author, title, journal, volume, issue, pages, DOI, the author-hosted PDF and the abstract's scope (online searching, mostly edit distance, statistical behavior, history, algorithms and their complexities). The content of individual sections was not verified; cite the survey as a whole.
- 2001: predates the compressed indexes used by modern read mappers ([[FM-Index]]); indexed approximate search is outside its focus on online searching.
