---
aliases:
  - Bhatia 2013
  - Estimating and interpreting FST
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - domain/biology
  - level/L3
kind: paper
tier: A
authors:
  - Gaurav Bhatia
  - Nick Patterson
  - Sriram Sankararaman
  - Alkes L. Price
journal: Genome Research
year: 2013
url: "https://doi.org/10.1101/gr.154831.113"
access: free
---

# Bhatia 2013 - Estimating and Interpreting FST - The Impact of Rare Variants

> [!abstract]
> A methods paper comparing the definitions and estimators of $F_{ST}$ used in genomics, showing that the choice of estimator and of SNPs changes the values reported, and recommending an estimator motivated by Hudson and colleagues (1992).

## Why this source

$F_{ST}$ has several definitions and estimators (Nei, Weir and Cockerham, Hudson), and published values are often compared without checking which one was used. This paper explains why they disagree on modern sequence data, rich in rare variants and with unequal sample sizes, and gives a practical recommendation. It is the reference for choosing and reporting an $F_{ST}$ estimator in a population genomics analysis.

## Coverage

Citation: Bhatia G, Patterson N, Sankararaman S, Price AL. "Estimating and interpreting FST: the impact of rare variants". *Genome Research* 23(9):1514-1521 (2013). doi:10.1101/gr.154831.113. Free full text at PMC3759727.

| Part | Content | Vault notes |
|---|---|---|
| Estimators | Nei, Weir-Cockerham and Hudson estimators compared; the Hudson estimator gives estimates that do not depend on sample sizes, while the Nei estimator overestimates $F_{ST}$ under the definition the authors adopt | [[Fixation Index]], [[Estimator]] |
| Single SNPs | With very different sample sizes, the Weir-Cockerham estimator can inflate single-SNP $F_{ST}$, producing false-positive signals of selection | [[Selection Scan]] |
| Human data | After correcting for differences in estimation method, $F_{ST}$ estimates of 0.106 between Europeans and East Asians and 0.139 between Europeans and West Africans, much closer to HapMap3 estimates | [[Fixation Index]], [[Population Structure]] |

Cited in [[Fixation Index]].

## How to use it

- L3: read the abstract and the comparison of estimators with [[Fixation Index]]; reproduce the sample-size effects by simulation.
- M1: read the discussion of rare variants and SNP ascertainment before comparing $F_{ST}$ values across studies.

## Caveats

- Verified in this pass (web search): authors, title, journal, volume, issue, pages, year, DOI and PMCID, and the statements summarized in the table (abstract and journal page). The recommendation on how to combine SNPs (ratio of averages versus average of ratios) was not checked in the text.
- The definitions of $F_{ST}$ differ between papers; read which definition the paper adopts before comparing its numbers with others.
