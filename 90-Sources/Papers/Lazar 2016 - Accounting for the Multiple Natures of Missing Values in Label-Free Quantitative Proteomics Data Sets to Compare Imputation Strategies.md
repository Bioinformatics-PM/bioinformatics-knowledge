---
aliases:
  - Lazar 2016
  - Missing values in label-free proteomics
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L3
  - level/M1
kind: paper
tier: A
authors:
  - Cosmin Lazar
  - Laurent Gatto
  - Myriam Ferro
  - Christophe Bruley
  - Thomas Burger
journal: Journal of Proteome Research
year: 2016
url: "https://doi.org/10.1021/acs.jproteome.5b00981"
access: free
---

# Lazar 2016 - Accounting for the Multiple Natures of Missing Values in Label-Free Quantitative Proteomics Data Sets to Compare Imputation Strategies

> [!abstract]
> A benchmark showing that missing values in label-free proteomics are a mixture of values missing completely at random and values missing not at random (abundances too low to be detected), and that the right imputation method depends on that mixture.

## Why this source

Mass spectrometry proteomics data have many missing intensities, and every quantitative pipeline must decide what to do with them. This paper names the two natures of these missing values, compares imputation methods designed for each on simulated and real datasets, and concludes that the question is not which method is most accurate in general but which is most appropriate for a given dataset. Written by proteomics and statistics groups; open copies are available.

## Coverage

Citation: Lazar C, Gatto L, Ferro M, Bruley C, Burger T. "Accounting for the multiple natures of missing values in label-free quantitative proteomics data sets to compare imputation strategies". *Journal of Proteome Research* 15(4):1116-1125 (2016). doi:10.1021/acs.jproteome.5b00981. Open copies in the University of Cambridge repository and on Zenodo.

| Part | Content | Vault notes |
|---|---|---|
| Natures of missing values | Missing completely at random versus missing not at random (values below the detection limit, left-censored) in label-free data | [[Missing Data]], [[Label-Free Quantification]] |
| Methods compared | MCAR-oriented imputation (k-nearest neighbors, SVD-based, maximum likelihood) and MNAR-oriented imputation (deterministic and probabilistic minimum: MinDet, MinProb) | [[Missing Data]] |
| Benchmark | Simulated datasets varying the missing-value rate and the MNAR proportion, plus real datasets; performance degrades as missingness grows | [[Missing Data]], [[Differential Abundance Analysis]] |
| Conclusion | The appropriate method depends on the data and on the step of the pipeline where it is applied | [[Missing Data]] |

Cited in [[Missing Data]].

## How to use it

- L3: read the introduction on the natures of missing values after [[Missing Data]], then the comparison of methods.
- M1: use its simulation design (varying the MNAR proportion) to test the imputation step of a proteomics pipeline before trusting it.

## Caveats

- Benchmarks of 2016 methods; later proteomics tools model missingness inside the statistical test rather than imputing first.
- Verified in this pass (web search): authors, title, journal, volume, pages, year, DOI, open copies, the MCAR/MNAR framing, the five methods compared, the simulation design and the main conclusion. Detailed numerical results were not checked; issue number 4 is the April 2016 issue in which the article appeared.
