---
aliases:
  - TRIBE-MCL
  - TribeMCL paper
  - Enright, Van Dongen and Ouzounis 2002
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Anton J. Enright
  - Stijn Van Dongen
  - Christos A. Ouzounis
journal: Nucleic Acids Research
year: 2002
url: "https://doi.org/10.1093/nar/30.7.1575"
access: free
---

# Enright 2002 - An Efficient Algorithm for Large-Scale Detection of Protein Families

> [!abstract]
> The TRIBE-MCL paper: protein families detected by clustering a graph of precomputed sequence similarities with the Markov cluster (MCL) algorithm, instead of taking its connected components.

## Why this source

The reference paper for graph-based protein family detection. It states the problems that make naive clustering of similarity graphs fail (multi-domain proteins, promiscuous domains, fragments) and proposes a clustering that resists them. It is the natural follow-up once you know that connected components of a similarity graph chain unrelated families together.

## Coverage

Citation: Enright AJ, Van Dongen S, Ouzounis CA. "An efficient algorithm for large-scale detection of protein families". *Nucleic Acids Research* 30(7):1575-1584 (2002). doi:10.1093/nar/30.7.1575. PMID 11917018.

| Part | Content | Vault notes |
|---|---|---|
| Input | Precomputed all-against-all sequence similarity, represented as a matrix | [[Adjacency Matrix]], [[Sequence Homology]] |
| Method | Markov cluster (MCL) algorithm assigning proteins to families | [[Graph-Based Clustering]], [[Markov Chain]] |
| Motivation | Avoids the problems that hinder other sequence clustering methods: multi-domain proteins, promiscuous domains and fragmented proteins | [[Connected Component]], [[Protein Family]], [[Protein Domain]] |
| Validation | Tested on large databases (SwissProt, InterPro, SCOP) and the draft human genome | [[Protein Family]] |

## How to use it

- L2: read the abstract and introduction after [[Connected Component]], to see why components of a similarity graph are not families.
- L3: read the method once [[Markov Chain|Markov chains]] and matrix powers ([[Adjacency Matrix]]) are familiar.

## Caveats

- 2002 benchmarks: later methods outperform TRIBE-MCL on some datasets, and current pipelines combine graph clustering with domain-level analysis.
- Verified in this pass (web search): authors, title, journal, volume, issue, first page, DOI, PMID, and the abstract's statements on MCL, precomputed similarity and the multi-domain, promiscuous-domain and fragment problems. The page range varies between records (1575-1584 is the usual one); the full text was not read.
