---
aliases:
  - Yang 1994
  - Discrete gamma model paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L3
  - level/M1
kind: paper
tier: S
authors:
  - Ziheng Yang
journal: Journal of Molecular Evolution
year: 1994
url: "https://doi.org/10.1007/BF00160154"
access: paid
---

# Yang 1994 - Maximum Likelihood Phylogenetic Estimation with Variable Rates over Sites

> [!abstract]
> "Maximum likelihood phylogenetic estimation from DNA sequences with variable rates over sites: approximate methods": the paper that introduced the discrete gamma model of rate variation among sites, the "+G" of modern substitution models.

## Why this source

Rates of substitution differ between sites of a sequence, and a gamma distribution of rates fits this variation, but integrating the likelihood of every site over a continuous gamma was too slow for more than a few species. This paper replaced the continuous gamma by a few equal-probability rate categories, which made gamma rate variation practical in maximum likelihood phylogenetics. It is the primary source for the "+G" (or "+Γ") suffix of model names such as GTR+G.

## Coverage

Citation: Yang Z. "Maximum likelihood phylogenetic estimation from DNA sequences with variable rates over sites: approximate methods". *Journal of Molecular Evolution* 39(3):306-314 (1994). doi:10.1007/BF00160154. PMID 7932792.

| Part | Content | Vault notes |
|---|---|---|
| Problem | Exact likelihood under a continuous gamma distribution of rates over sites is computationally intensive | [[Gamma Distribution]], [[Among-Site Rate Variation]] |
| Discrete gamma | Several categories approximate the continuous gamma distribution of rates | [[Gamma Distribution]], [[Among-Site Rate Variation]] |
| Application | Approximate methods for maximum likelihood phylogenetic estimation | [[Maximum Likelihood Phylogenetics]], [[Nucleotide Substitution Model]] |

Cited in [[Gamma Distribution]].

## How to use it

- L3: read the abstract and the description of the discrete gamma after the Core section of [[Gamma Distribution]]; [[Molecular Evolution (Yang)]] gives the textbook treatment.
- M1: before implementing rate categories in a likelihood program ([[Among-Site Rate Variation]]).

## Caveats

- Paid (Springer).
- Verified in this pass (web search): author, title, journal, volume, issue, pages, year, DOI, PubMed record, and from the abstract that two approximate methods are proposed and that the first uses several categories to approximate the continuous gamma distribution. The full text, the second method and the numerical results were not read.
