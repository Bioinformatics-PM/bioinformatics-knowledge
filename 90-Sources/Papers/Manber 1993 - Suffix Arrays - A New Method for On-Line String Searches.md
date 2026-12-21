---
aliases:
  - Suffix array paper
  - Manber and Myers
tags:
  - type/source
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Udi Manber
  - Gene Myers
journal: SIAM Journal on Computing
year: 1993
url: "https://doi.org/10.1137/0222058"
access: partial
---

# Manber 1993 - Suffix Arrays - A New Method for On-Line String Searches

> [!abstract]
> The paper that introduced the suffix array: the sorted list of the suffixes of a text, searched by binary search, as a space-efficient alternative to the suffix tree.

## Why this source

It defines the structure, states its trade-off against suffix trees (much less space, search competitive, construction slower in the worst case) and introduces the use of longest-common-prefix information to speed up search. It is the primary reference for the suffix arrays used in genome indexing.

## Coverage

Citation: Manber U, Myers G. "Suffix arrays: a new method for on-line string searches". *SIAM Journal on Computing* 22(5):935-948 (1993). doi:10.1137/0222058. A conference version appeared at SODA 1990.

| Part | Content | Vault notes |
|---|---|---|
| Abstract | Suffix arrays use three to five times less space than suffix trees in practice; a query "is W a substring of A?" is answered in $O(P + \log N)$ time ($P = \lvert W \rvert$, $N = \lvert A \rvert$) | [[Suffix Array]], [[Suffix Tree]] |
| Construction | $O(N \log N)$ worst-case construction, and an augmented algorithm in $O(N)$ expected time; suffix trees build in $O(N)$ worst case for a small fixed alphabet | [[Suffix Array Construction]] |
| Search | Binary search over the sorted suffixes, accelerated by longest-common-prefix information | [[Binary Search]], [[Longest Common Prefix Array]] |

## How to use it

- L2: read the abstract and introduction with [[Suffix Array]].
- L3: read the search with LCP information together with [[Longest Common Prefix Array]], and the construction with [[Suffix Array Construction]].

## Caveats

- Verified in this pass: citation metadata (volume, issue, pages, DOI), the abstract's space ratio (three to five times less space than suffix trees in practice), the $O(P + \log N)$ query bound, and the construction bounds stated in the abstract. The conference version also reports construction three to ten times slower than for suffix trees; the body of the journal paper was not read.
- Space ratios refer to the implementations of that time; modern suffix tree and suffix array implementations differ.
