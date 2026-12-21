---
aliases:
  - Alter 2000
  - Eigengenes paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/mathematics
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Orly Alter
  - Patrick O. Brown
  - David Botstein
journal: Proceedings of the National Academy of Sciences of the USA
year: 2000
url: "https://doi.org/10.1073/pnas.97.18.10101"
access: free
---

# Alter 2000 - Singular Value Decomposition for Genome-Wide Expression Data Processing and Modeling

> [!abstract]
> The landmark paper that applied the singular value decomposition to a genes × arrays expression matrix, showing that a few "eigengenes" capture most of the expression information and that components representing noise or artifacts can be filtered out.

## Why this source

It is the classic demonstration that expression matrices have a low effective rank, and the origin of the eigengene vocabulary. It also states the equivalence between the SVD, the Karhunen-Loève expansion and principal component analysis, which links the linear algebra of this vault to [[Principal Component Analysis]].

## Coverage

Citation: Alter O, Brown PO, Botstein D. "Singular value decomposition for genome-wide expression data processing and modeling". *PNAS* 97(18):10101-10106 (2000). doi:10.1073/pnas.97.18.10101. PMID 10963673. Free full text: PubMed Central PMC27718.

| Part | Content | Vault notes |
|---|---|---|
| Method | SVD as a linear transformation of the expression data from the genes × arrays space to the reduced "eigengenes" × "eigenarrays" space; SVD is also known as the Karhunen-Loève expansion and, in statistics, as principal component analysis | [[Singular Value Decomposition]], [[Linear Transformation]], [[Principal Component Analysis]] |
| Low effective rank | A few significant eigengenes and their eigenarrays capture most of the expression information | [[Matrix Rank]], [[Low-Rank Approximation]] |
| Filtering | Removing the eigengenes (and eigenarrays) inferred to represent noise or experimental artifacts normalizes the data and allows comparison across arrays and experiments | [[Orthogonal Projection]], [[Batch Effect Correction]] |

## How to use it

- L2: read the abstract and the introduction while studying [[Matrix Rank]] and [[Orthogonal Projection]]; the filtering step is a projection.
- L3: read the full paper with [[Singular Value Decomposition]], then redo the decomposition on a public expression matrix.

## Caveats

- Verified in this pass (web search): authors, title, journal, volume, issue, pages, year (August 2000), DOI, PMID, PMC identifier, and the abstract statements summarized above. The data sets analyzed and the figures were not checked.
- Microarray-era data; the linear algebra carries over unchanged to other expression matrices.
