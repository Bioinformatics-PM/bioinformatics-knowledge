---
aliases:
  - Centrality-lethality paper
  - Jeong et al. 2001
tags:
  - type/source
  - domain/bioinformatics
  - domain/biology
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Hawoong Jeong
  - Sean P. Mason
  - Albert-László Barabási
  - Zoltán N. Oltvai
journal: Nature
year: 2001
url: "https://doi.org/10.1038/35075138"
access: paid
---

# Jeong 2001 - Lethality and Centrality in Protein Networks

> [!abstract]
> A short paper on the yeast protein interaction network reporting that highly connected proteins are more often essential than poorly connected ones (the "centrality-lethality" rule), and that the network is robust to random but not to targeted removal of hubs.

## Why this source

The founding observation linking a network measure (degree) to a biological property (essentiality). It is the starting point of the hub and bottleneck literature in network biology.

## Coverage

Citation: Jeong H, Mason SP, Barabási A-L, Oltvai ZN. "Lethality and centrality in protein networks". *Nature* 411:41-42 (2001), brief communication. doi:10.1038/35075138. Preprint arXiv:cond-mat/0105306.

| Part | Content | Vault notes |
|---|---|---|
| Data | *Saccharomyces cerevisiae* protein interaction network: 1,870 proteins, 2,240 identified direct physical interactions | [[Protein-Protein Interaction Network]], [[Degree Distribution]] |
| Centrality and lethality | About 62% of proteins with more than 15 links are lethal when deleted, against 7% lethal (93% non-lethal) among proteins with 5 or fewer links | [[Network Centrality]] |
| Robustness | Random removal of proteins leaves the topology almost unchanged; removing the most connected proteins rapidly increases the network diameter | [[Network Centrality]], [[Scale-Free Network]] |

## How to use it

- L2: read it after [[Network Centrality]] to see degree used as a predictor.
- L3: read it with [[Yu 2007 - The Importance of Bottlenecks in Protein Networks]] and think about confounders (how interaction data were collected).

## Caveats

- 2001 data: an early, incomplete yeast interactome; use the numbers as historical.
- Verified in this pass (web search): authors, journal, volume, pages, DOI, arXiv identifier, network size, the 62% and 93% figures and the robustness result. The full text was not read.
