---
aliases:
  - scmap
  - Kiselev Yiu Hemberg 2018
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L3
  - level/M1
kind: paper
tier: B
authors:
  - Vladimir Yu. Kiselev
  - Andrew Yiu
  - Martin Hemberg
journal: Nature Methods
year: 2018
url: "https://www.nature.com/articles/nmeth.4644"
access: partial
---

# Kiselev 2018 - scmap - Projection of Single-Cell RNA-Seq Data Across Data Sets

> [!abstract]
> Introduces scmap, a method that annotates the cells of a new single-cell RNA-seq data set by projecting them onto the cell types or the individual cells of an annotated reference.

## Why this source

An early, simple and widely used example of **reference-based cell-type annotation** (label transfer), built on nearest-centroid and nearest-neighbour ideas. It makes the link between classic classifiers and single-cell atlases concrete.

## Coverage

Citation: Kiselev VY, Yiu A, Hemberg M. *Nature Methods* (2018). doi:10.1038/nmeth.4644. Preprint: bioRxiv 150292.

| Part | Content | Vault notes |
|---|---|---|
| Task | Project cells from one scRNA-seq data set onto cell types or individual cells of another experiment | [[Cell Type Annotation]], [[K-Nearest Neighbors Algorithm]] |
| Cluster projection | Each reference cell type is summarized by a centroid (median expression over its cells); each query cell is compared with all centroids on selected genes, using Pearson, Spearman and cosine similarities | [[K-Nearest Neighbors Algorithm]], [[Distance Metric]] |
| Software | Bioconductor package `scmap` | [[Bioconductor]] |

## How to use it

- L3: read after [[K-Nearest Neighbors Algorithm]] as an example of nearest-centroid label transfer.
- M1: compare with later reference-mapping methods when annotating a real data set.

## Caveats

- Verified in this pass (web search): authors, journal, year, DOI, the abstract's description of the task, and the description of cluster-level projection in the bioRxiv preprint. The exact algorithm of cell-level projection (scmap-cell) and the published volume and pages were not verified.
