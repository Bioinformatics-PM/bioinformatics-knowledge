---
aliases:
  - Feng 2014
  - DSS
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L3
  - level/M1
kind: paper
tier: A
authors:
  - Hao Feng
  - Karen N. Conneely
  - Hao Wu
journal: Nucleic Acids Research
year: 2014
url: "https://doi.org/10.1093/nar/gku154"
access: free
---

# Feng 2014 - A Bayesian Hierarchical Model to Detect Differentially Methylated Loci

> [!abstract]
> "A Bayesian hierarchical model to detect differentially methylated loci from single nucleotide resolution sequencing data": the beta-binomial model behind the DSS package for bisulfite sequencing.

## Why this source

Bisulfite sequencing gives, at each CpG and in each replicate, a count of methylated reads out of the reads covering the site. This paper models those counts with a binomial layer for read sampling and a beta layer for biological variation between replicates, and shares information across CpG sites to stabilize the dispersion when replicates are few. It is a clear, widely used example of the beta-binomial model applied to genomic counts.

## Coverage

Citation: Feng H, Conneely KN, Wu H. "A Bayesian hierarchical model to detect differentially methylated loci from single nucleotide resolution sequencing data". *Nucleic Acids Research* 42(8):e69 (2014). doi:10.1093/nar/gku154. PMID 24561809, free full text at PMC4005660.

| Part | Content | Vault notes |
|---|---|---|
| Problem | Few replicates make variance estimates unstable, which reduces the accuracy of differentially methylated locus detection | [[Bisulfite Sequencing]], [[DNA Methylation]] |
| Model | Counts follow a hierarchical (lognormal-beta-binomial) model: binomial for the random sampling of DNA fragments, beta for biological variation among replicates; the hierarchy shares information across CpG sites | [[Beta-Binomial Model]], [[Bayesian Hierarchical Model]], [[Empirical Bayes]] |
| Test | Wald test at each CpG site; improved detection in simulations, especially with few replicates | [[Hypothesis Testing]] |
| Software | Implemented in the Bioconductor package DSS | [[Bioconductor]] |

Cited in [[Beta-Binomial Model]].

## How to use it

- L3: read the model section after [[Beta-Binomial Model]] and [[Overdispersion]]; note which parameter is shared across sites.
- M1: compare with negative binomial models of RNA-seq counts ([[Differential Expression Analysis]]), which solve the same small-sample problem for unbounded counts.

## Caveats

- Verified in this pass (web search): authors, title, journal, volume, issue, article number, year, DOI, PMID, PMC record, and the abstract's description of the model (beta for biological variation, binomial for sequencing sampling, information sharing across CpGs, Wald test, DSS). The full methods section was not read.
