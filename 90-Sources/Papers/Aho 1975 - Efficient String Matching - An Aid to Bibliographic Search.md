---
aliases:
  - Aho-Corasick paper
tags:
  - type/source
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Alfred V. Aho
  - Margaret J. Corasick
journal: Communications of the ACM
year: 1975
url: "https://doi.org/10.1145/360825.360855"
access: partial
---

# Aho 1975 - Efficient String Matching - An Aid to Bibliographic Search

> [!abstract]
> The paper that introduced the Aho-Corasick algorithm: a finite-state machine built from a set of keywords locates all their occurrences in a text in a single pass, in time independent of the number of keywords.

## Why this source

The original description of multi-pattern exact matching with a keyword automaton, the method behind tools that search a text for a whole dictionary of words at once (primers, adapters, barcodes, restriction sites in bioinformatics).

## Coverage

Citation: Aho AV, Corasick MJ. "Efficient string matching: an aid to bibliographic search". *Communications of the ACM* 18(6):333-340 (June 1975). doi:10.1145/360825.360855.

| Part | Content | Vault notes |
|---|---|---|
| Problem | Locate all occurrences of any of a finite set of keywords in a text string | [[Aho-Corasick Algorithm]], [[Exact Pattern Matching]] |
| Method | A pattern-matching machine (finite-state machine) constructed from the keywords | [[Aho-Corasick Algorithm]], [[State Machine]], [[Trie]] |
| Complexity | Construction time proportional to the total length of the keywords; processing time independent of the number of keywords | [[Aho-Corasick Algorithm]] |
| Application | A library bibliographic search program sped up by a factor of 5 to 10 | [[Aho-Corasick Algorithm]] |

## How to use it

- L3: after [[Aho-Corasick Algorithm]], read the construction of the goto, failure and output functions and the complexity argument.

## Caveats

- Verified in this pass: authors, affiliations (Bell Laboratories; The MITRE Corporation), title, journal, volume, issue, pages, DOI and the abstract's claims quoted above.
- Paywalled at the ACM Digital Library; copies circulate in course materials.
