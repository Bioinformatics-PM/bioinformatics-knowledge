---
aliases:
  - Patterson 2006
  - Population structure and eigenanalysis
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Nick Patterson
  - Alkes L. Price
  - David Reich
journal: PLoS Genetics
year: 2006
url: "https://doi.org/10.1371/journal.pgen.0020190"
access: free
---

# Patterson 2006 - Population Structure and Eigenanalysis

> [!abstract]
> The paper that put principal component analysis of genotypes on a formal statistical footing: a test, based on Tracy-Widom theory, of whether each eigenvalue reflects real population structure, and the discovery of a "phase change" in the ability to detect structure as a function of dataset size and divergence.

## Why this source

Earlier methods for inferring population structure from genetic data gave no formal significance test for differentiation. This paper supplies one for PCA, which makes it the methodological reference (with the EIGENSOFT software) for deciding how many components of a genotype PCA are real. Its phase-change result explains why weak structure is invisible in small datasets and obvious in larger ones, and it applies to model-based clustering as well as to PCA.

## Coverage

Citation: Patterson N, Price AL, Reich D. "Population structure and eigenanalysis". *PLoS Genetics* 2(12):e190 (22 December 2006). doi:10.1371/journal.pgen.0020190. Free at PMC1713260.

| Part | Content | Vault notes |
|---|---|---|
| Test | Combining PCA with Tracy-Widom theory to test whether eigenvectors reflect structure or noise | [[Population Structure]], [[Principal Component Analysis]] |
| Phase change | Below a threshold of divergence (measured by $F_{ST}$) for a given dataset size, structure is essentially undetectable; above it, detection becomes easy | [[Population Structure]], [[Fixation Index]] |
| STRUCTURE | The phase change appears at the same dataset size for PCA and for the model-based method STRUCTURE | [[Ancestry Inference]] |
| Design | Estimating how much data is needed to detect structure at a given $F_{ST}$ | [[Experimental Design]] |

Cited in [[Population Structure]].

## How to use it

- L2: read the abstract and introduction with [[Population Structure]]; reproduce the phase change by simulation.
- L3: the Tracy-Widom test and the normalization of the genotype matrix, after [[Principal Component Analysis]] and [[Eigenvalues and Eigenvectors]].

## Caveats

- Verified in this pass (web search): authors, title, journal, volume, issue, article number, date, DOI and PMCID, and the claims summarized in the table (abstract and article summaries). The exact threshold formula and the details of the normalization were not read in the full text.
- Later work extended the methods (EIGENSOFT updates, mixed models); read it as the foundation of PCA-based structure analysis.
