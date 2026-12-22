---
aliases:
  - Scanpy paper
  - Wolf 2018
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - F. Alexander Wolf
  - Philipp Angerer
  - Fabian J. Theis
journal: Genome Biology
year: 2018
url: "https://doi.org/10.1186/s13059-017-1382-0"
access: free
---

# Wolf 2018 - SCANPY - Large-Scale Single-Cell Gene Expression Data Analysis

> [!abstract]
> The paper that introduced Scanpy, a Python toolkit for single-cell gene expression analysis that scales to more than one million cells, and AnnData, its class for annotated data matrices.

## Why this source

The reference for the Python single-cell stack: it shows that analyses of million-cell data sets run on ordinary hardware when the count matrix and its annotations are stored efficiently, which is why [[Sparse Matrix|sparse matrices]] matter in single-cell work.

## Coverage

Citation: Wolf FA, Angerer P, Theis FJ. "SCANPY: large-scale single-cell gene expression data analysis". *Genome Biology* 19:15 (2018), published 6 February 2018. doi:10.1186/s13059-017-1382-0. Free at PMC5802054.

| Part | Content | Vault notes |
|---|---|---|
| Scale | A Python implementation that handles data sets of more than one million cells; clustering and visualization of 1.3 million brain cells from E18 mice, a data set made public by 10x Genomics | [[Sparse Matrix]], [[Single-Cell RNA Sequencing]] |
| Data structure | AnnData, a generic class for annotated data matrices (observations by variables, with their annotations) | [[Sparse Matrix]], [[Count Matrix]] |
| Toolkit | Preprocessing, visualization, clustering, pseudotime and trajectory inference, differential expression | [[Single-Cell Clustering]] |

## How to use it

- L2: read the abstract and the overview figure to see the shape of a single-cell analysis in Python.
- L3: read the benchmarks and the AnnData description before writing code that must scale to atlases.

## Caveats

- Software moves fast: Scanpy and AnnData are now maintained by the scverse community, and APIs changed after 2018.
- Verified in this pass (web search): citation, DOI, publication date, PMC record, the abstract's claims (more than one million cells, AnnData introduced alongside Scanpy) and the figure legend on 1.3 million E18 mouse brain cells from 10x Genomics. The methods section (how AnnData stores sparse data) was not read.
