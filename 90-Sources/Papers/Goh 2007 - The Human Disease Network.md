---
aliases:
  - Human disease network
  - Diseasome paper
  - Goh et al. 2007
tags:
  - type/source
  - domain/bioinformatics
  - domain/biology
  - domain/mathematics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Kwang-Il Goh
  - Michael E. Cusick
  - David Valle
  - Barton Childs
  - Marc Vidal
  - Albert-László Barabási
journal: Proceedings of the National Academy of Sciences of the USA
year: 2007
url: "https://doi.org/10.1073/pnas.0701361104"
access: free
---

# Goh 2007 - The Human Disease Network

> [!abstract]
> The "diseasome": a bipartite graph of human genetic disorders and the genes associated with them, and its two projections, a network of disorders sharing genes and a network of genes sharing disorders.

## Why this source

The textbook example of a biological bipartite graph and of projecting it onto each side. It shows what the projections reveal (disorders clustered by shared genes) and is a natural case study for the pitfalls of projection.

## Coverage

Citation: Goh K-I, Cusick ME, Valle D, Childs B, Vidal M, Barabási A-L. "The human disease network". *PNAS* 104(21):8685-8690 (May 2007). doi:10.1073/pnas.0701361104.

| Part | Content | Vault notes |
|---|---|---|
| Data | Known disorder-gene associations as of December 2005: 1,284 disorders and 1,777 disease genes | [[Gene-Disease Association]] |
| Bipartite graph | The diseasome: disorders and genes as the two vertex sets, an edge for each association | [[Bipartite Graph]] |
| Projections | Human disease network (disorders linked when they share a gene) and disease gene network (genes linked when they share a disorder) | [[Bipartite Graph]], [[Biological Network]] |

## How to use it

- L2: read the introduction and the first figure alongside [[Bipartite Graph]]: the construction of the two projections is the point.
- L3: read the analysis of the projections critically, with the projection pitfalls in mind (one gene of high degree creates a clique of disorders).

## Caveats

- Data frozen in December 2005: disease-gene catalogues have grown greatly since, so use the counts as historical.
- A secondary summary of the issue reports 1,286 disorders; the 1,284 figure is the one given by the paper.
- Verified in this pass (web search): authors, title, journal, volume, issue, pages, month, DOI, the counts and their date, and the definitions of the bipartite graph and its two projections. The full text was not read.
