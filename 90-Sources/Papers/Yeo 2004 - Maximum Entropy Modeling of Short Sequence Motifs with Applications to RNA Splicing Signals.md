---
aliases:
  - MaxEntScan paper
  - Yeo and Burge 2004
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L3
  - level/M1
kind: paper
tier: A
authors:
  - Gene Yeo
  - Christopher B. Burge
journal: Journal of Computational Biology
year: 2004
url: "https://doi.org/10.1089/1066527041410418"
access: partial
---

# Yeo 2004 - Maximum Entropy Modeling of Short Sequence Motifs with Applications to RNA Splicing Signals

> [!abstract]
> Models short sequence motifs by the maximum entropy distribution consistent with low-order marginal constraints estimated from data, and applies it to human 5' and 3' splice sites (the basis of the MaxEntScan scores).

## Why this source

A widely used bioinformatics application of the maximum entropy principle: it shows how constraints on single-position and pairwise frequencies define a motif model between the independent-position weight matrix and the full joint distribution.

## Coverage

Citation: Yeo G, Burge CB. "Maximum entropy modeling of short sequence motifs with applications to RNA splicing signals". *Journal of Computational Biology* 11(2-3):377-394 (2004). doi:10.1089/1066527041410418. PubMed 15285897. An earlier version appeared at RECOMB 2003.

| Part | Content | Vault notes |
|---|---|---|
| Method | Maximum entropy distribution consistent with low-order marginal constraints estimated from available data | [[Lagrange Multiplier]], [[Shannon Entropy]], [[Position Weight Matrix]] |
| Application | The 9-base motif of the 5' splice site and the 23-base motif of the 3' splice site of human introns | [[RNA Processing]], [[Alternative Splicing]] |

## How to use it

- L3/M1: read the method section after maximum likelihood and Lagrange multipliers; compare with a position weight matrix on the same splice sites.

## Caveats

- Verified in this pass (web search): authors, title, journal, volume, issue, pages (PubMed: 377-94), year, DOI and the abstract-level content above. Performance results were not checked.
