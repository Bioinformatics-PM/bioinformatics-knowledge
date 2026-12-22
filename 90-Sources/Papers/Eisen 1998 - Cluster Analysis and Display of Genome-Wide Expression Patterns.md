---
aliases:
  - Eisen 1998
  - Eisen clustered heatmap paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Michael B. Eisen
  - Paul T. Spellman
  - Patrick O. Brown
  - David Botstein
journal: Proceedings of the National Academy of Sciences of the USA
year: 1998
url: "https://doi.org/10.1073/pnas.95.25.14863"
access: free
---

# Eisen 1998 - Cluster Analysis and Display of Genome-Wide Expression Patterns

> [!abstract]
> An early, influential paper on the clustered heatmap of expression data: genes are grouped by average-linkage hierarchical clustering on a correlation-based similarity, the tree orders the rows of the data table, and every measurement is shown as a colored cell.

## Why this source

It introduced, for genome-wide expression data, the figure many studies still draw: a matrix of colored cells whose rows are ordered by a clustering tree, shown next to the tree, so that the grouping and the underlying data are seen together. The authors applied it to yeast expression data and found that genes of known similar function cluster together, with a similar tendency in human data. Short, open access in PubMed Central, and written for biologists.

## Coverage

Citation: Eisen MB, Spellman PT, Brown PO, Botstein D. "Cluster analysis and display of genome-wide expression patterns". *Proceedings of the National Academy of Sciences of the USA* 95(25):14863-14868 (8 December 1998). doi:10.1073/pnas.95.25.14863. PMID 9843981, free full text at PMC24541.

| Part | Content | Vault notes |
|---|---|---|
| Clustering | Pairwise average-linkage cluster analysis, a form of hierarchical clustering, with a gene similarity metric that is a form of correlation coefficient | [[Hierarchical Clustering]], [[Correlation]] |
| Display | The tree orders the genes of the original data table; each data point is shown as a color reflecting the measured value | [[Heatmap]] |
| Results | Genes of known similar function cluster together in yeast; a similar tendency in human data | [[Gene Expression]], [[Clustering]] |

Cited in [[Heatmap]].

## How to use it

- L2: read the abstract and look at the figures after [[Heatmap#Core (L2)]]: they show what ordering by a tree does to a large table.
- L3: read the methods with [[Hierarchical Clustering]], then compare the choices made in 1998 (metric, linkage, color scale) with the defaults of current tools.

## Caveats

- 1998 two-color microarray data (log ratios); the display logic carries over to RNA-seq, the preprocessing does not.
- A 1999 erratum (PMC56171) adds two references that were omitted from the original article.
- Verified in this pass (web search): authors, title, journal, volume, issue, pages, date, DOI, PMID, PMC record, the use of pairwise average-linkage clustering, a correlation-based similarity metric, the tree used to order the genes, the display of each data point as a color, and the main results. The exact color scheme and whether the correlation is centered were not checked in the full text.
