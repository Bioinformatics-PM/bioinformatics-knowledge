---
aliases:
  - BITS
  - Binary Interval Search
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L3
kind: paper
tier: A
authors:
  - Ryan M. Layer
  - Kevin Skadron
  - Gabriel Robins
  - Ira M. Hall
  - Aaron R. Quinlan
journal: "arXiv preprint 1208.3407; published as Bioinformatics 29(1):1-7 (2013), doi:10.1093/bioinformatics/bts652"
year: 2012
url: "https://arxiv.org/abs/1208.3407"
access: free
---

# Layer 2012 - Binary Interval Search

> [!abstract]
> The paper (arXiv title "Binary Interval Search (BITS): A Scalable Algorithm for Counting Interval Intersections"; journal title "Binary Interval Search: a scalable algorithm for counting interval intersections") introducing Binary Interval Search (BITS), which counts the intersections between genomic interval sets with binary searches on sorted start and end coordinates instead of enumerating candidate intervals.

## Why this source

It compares the overlap strategies of genomics tools (binning, sweeping, binary search) and explains why counting overlaps needs a different structure from reporting them. It is the bioinformatics source for the "sorted array plus binary search" approach.

## Coverage

Citation: Layer R et al. "Binary Interval Search: a scalable algorithm for counting interval intersections". arXiv:1208.3407 (2012).

| Part | Content | Vault notes |
|---|---|---|
| Method | Counting the intervals of a set that intersect a query with binary searches on sorted coordinates | [[Interval Tree]], [[Binary Search]] |
| Related work | BEDTools, the UCSC Genome Browser and SAMtools use binning, inefficient for counting because every interval in each candidate bin must be enumerated | [[Interval Tree]], [[Genomic File Indexing]] |
| Related work | Recent versions of BEDTools and BEDOPS sweep linearly through pre-sorted datasets, maintaining an auxiliary data structure of the intervals in progress | [[Interval Tree]], [[Genomic Interval Arithmetic]] |

## How to use it

- L3: read the introduction and the description of the counting method after [[Interval Tree]]; it shows how one access pattern (counting) changes the best structure.

## Caveats

- Verified in this pass (web search): the arXiv identifier, the first author, the year and the statements in the table. The full author list, the journal version and its bibliographic details were not checked; cite the preprint.
- The algorithm counts intersections; reporting them still needs an enumeration structure.
