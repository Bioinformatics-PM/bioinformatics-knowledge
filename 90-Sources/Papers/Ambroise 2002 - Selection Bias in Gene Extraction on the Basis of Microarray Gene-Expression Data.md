---
aliases:
  - Ambroise and McLachlan 2002
  - Selection bias in gene extraction
tags:
  - type/source
  - domain/statistics
  - domain/bioinformatics
  - level/L3
kind: paper
tier: A
authors:
  - Christophe Ambroise
  - Geoffrey J. McLachlan
journal: Proceedings of the National Academy of Sciences of the USA
year: 2002
url: "https://pmc.ncbi.nlm.nih.gov/articles/PMC124442/"
access: free
---

# Ambroise 2002 - Selection Bias in Gene Extraction on the Basis of Microarray Gene-Expression Data

> [!abstract]
> Shows that selecting genes on all samples before cross-validating a classifier gives optimistically biased error rates, and that cross-validation or the bootstrap must be applied outside the gene-selection step.

## Why this source

The reference paper for **selection bias** in omics classifiers: the "wrong way" to cross-validate, demonstrated on real microarray data. It is the standard citation for performing feature selection inside each cross-validation fold.

## Coverage

Citation: Ambroise C, McLachlan GJ. *PNAS* 99(10):6562-6566 (2002). doi:10.1073/pnas.102102699. PMC124442.

| Part | Content | Vault notes |
|---|---|---|
| Problem | Gene selection performed on all tissue samples before cross-validation biases the error estimate downward | [[Overfitting]], [[Cross-Validation]], [[Feature Selection]] |
| Correction | Cross-validation or the bootstrap applied externally to the gene-selection process | [[Cross-Validation]], [[Bootstrap]] |
| Data | Colon cancer and leukemia microarray data sets; corrected prediction error estimated at about 15 % and 5 % | [[Microarray]], [[Data Leakage]] |

## How to use it

- L3: read after [[Cross-Validation]]; reproduce the wrong and right procedures on simulated noise before applying them to real data.
- Cite it whenever a pipeline selects genes or variants before estimating predictive performance.

## Caveats

- Verified in this pass (web search): authors, journal, volume, pages, DOI, PMC number and the main conclusions of the abstract. The full text (classifiers used, exact tables) was not read.
