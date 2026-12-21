---
aliases:
  - Felsenstein 1985
  - Phylogenetic bootstrap paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - domain/biology
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Joseph Felsenstein
journal: Evolution
year: 1985
url: "https://pubmed.ncbi.nlm.nih.gov/28561359/"
access: paid
---

# Felsenstein 1985 - Confidence Limits on Phylogenies - An Approach Using the Bootstrap

> [!abstract]
> The paper that brought the bootstrap to phylogenetics: resample the characters (alignment columns) with replacement, rebuild the tree each time, and report how often each group appears.

## Why this source

It is the origin of the bootstrap support values printed on almost every published phylogenetic tree. It fixes the resampling unit (characters, not species), summarizes the replicate trees with a majority-rule consensus, and proposes reading a group found in at least 95 % of the bootstrap samples as statistically significant.

## Coverage

Citation: Felsenstein J. "Confidence limits on phylogenies: an approach using the bootstrap". *Evolution* 39(4):783-791 (July 1985). doi:10.1111/j.1558-5646.1985.tb00420.x. PMID 28561359.

| Part | Content | Vault notes |
|---|---|---|
| Resampling | Keep every species, resample characters with replacement, rebuild the tree | [[Bootstrap]], [[Phylogenetic Bootstrap]] |
| Summary | Majority-rule consensus tree of the bootstrap trees; the frequency of each group | [[Consensus Tree]], [[Phylogenetic Tree]] |
| Significance | A group appearing in at least 95 % of bootstrap samples treated as significant | [[Phylogenetic Bootstrap]], [[Hypothesis Testing]] |

## How to use it

- L2: read the method section with [[Bootstrap]]; compute support on a toy alignment.
- L3: with [[Phylogenetic Bootstrap]], read the later debate on what a support value means.

## Caveats

- Its probabilistic reading of support values was debated and refined later (for example by Efron, Halloran and Holmes in 1996); use the method, and read the interpretation with care.
- Verified in this pass: author, title, journal, volume, issue, pages, date, DOI, PMID and the main points above through the PubMed record and a full-text copy found by search.
