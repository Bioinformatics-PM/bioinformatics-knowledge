---
aliases:
  - Bottleneck paper
  - Yu et al. 2007
tags:
  - type/source
  - domain/bioinformatics
  - domain/biology
  - level/L3
kind: paper
tier: A
authors:
  - Haiyuan Yu
  - Philip M. Kim
  - Emmett Sprecher
  - Valery Trifonov
  - Mark Gerstein
journal: PLoS Computational Biology
year: 2007
url: "https://pmc.ncbi.nlm.nih.gov/articles/PMC1853125"
access: free
---

# Yu 2007 - The Importance of Bottlenecks in Protein Networks

> [!abstract]
> Defines bottlenecks as proteins of high betweenness centrality and shows that, in yeast networks, they tend to be essential; in the directed regulatory network, betweenness predicts essentiality better than degree.

## Why this source

It separates two ideas often merged under "hub": many partners (degree) and lying on many shortest paths (betweenness). It is the reference for the word "bottleneck" in network biology.

## Coverage

Citation: Yu H, Kim PM, Sprecher E, Trifonov V, Gerstein M. "The importance of bottlenecks in protein networks: correlation with gene essentiality and expression dynamics". *PLoS Computational Biology* 3(4):e59 (2007). Open access (PMC1853125).

| Part | Content | Vault notes |
|---|---|---|
| Definition | Bottlenecks: proteins with high betweenness centrality, key connectors | [[Network Centrality]] |
| Essentiality | Bottlenecks are more likely to be essential; in the regulatory network, betweenness rather than degree is the stronger determinant of essentiality | [[Network Centrality]], [[Gene Regulatory Network]] |
| Correlation with degree | Betweenness is correlated with degree, which motivates testing bottlenecks separately from hubs | [[Network Centrality]] |
| Expression dynamics | Bottlenecks are less coexpressed with their neighbours than non-bottlenecks | [[Gene Co-Expression Network]] |

## How to use it

- L3: read the abstract and introduction after [[Network Centrality]]; compare its claims with [[Jeong 2001 - Lethality and Centrality in Protein Networks]].

## Caveats

- Yeast networks of 2007; the thresholds that define a "bottleneck" are a choice of the authors.
- Verified in this pass (web search): authors, title, journal, volume, issue, article number, PMC record, and the findings quoted above (from the abstract and introduction).
