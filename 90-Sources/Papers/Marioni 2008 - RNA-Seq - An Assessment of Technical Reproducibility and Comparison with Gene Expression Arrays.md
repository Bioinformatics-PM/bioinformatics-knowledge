---
aliases:
  - Marioni et al. 2008
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - John C. Marioni
  - Christopher E. Mason
  - Shrikant M. Mane
  - Matthew Stephens
  - Yoav Gilad
journal: Genome Research
year: 2008
url: "https://doi.org/10.1101/gr.079558.108"
access: free
---

# Marioni 2008 - RNA-Seq - An Assessment of Technical Reproducibility and Comparison with Gene Expression Arrays

> [!abstract]
> An early RNA-seq study that sequenced the same liver and kidney RNA samples in seven lanes each and found that technical replicate variation is captured by a Poisson model, with only about 0.5 % of genes deviating clearly.

## Why this source

It is the reference for what technical replicates of sequencing look like. Because lane-to-lane variation of one library was so close to Poisson sampling, the authors concluded that Illumina data are highly replicable and that, for many purposes, sequencing each sample once (one lane) may suffice. The same Poisson model identified 30 % more differentially expressed genes than arrays on the same samples. Later count models add a biological dispersion on top of this Poisson floor ([[Robinson 2010 - edgeR - A Bioconductor Package for Differential Expression Analysis of Digital Gene Expression Data]]).

## Coverage

Citation: Marioni JC, Mason CE, Mane SM, Stephens M, Gilad Y. "RNA-seq: an assessment of technical reproducibility and comparison with gene expression arrays". *Genome Research* 18(9):1509-1517 (2008). doi:10.1101/gr.079558.108. PMID 18550803, free full text at PMC2527709.

| Part | Content | Vault notes |
|---|---|---|
| Design | Liver and kidney RNA, each sequenced in seven lanes, at two loading concentrations; arrays on the same samples | [[Technical Replicate]], [[RNA Sequencing]] |
| Model | Lane replicates fit a Poisson model, about 0.5 % of genes deviate | [[Poisson Distribution]], [[Overdispersion]] |
| Comparison | One lane comparable to one array for detecting differential expression | [[Microarray]], [[Differential Expression Analysis]] |

## How to use it

- L2: read the abstract and the Poisson goodness-of-fit result with [[Technical Replicate]].
- L3: contrast it with biological replicates, whose counts are overdispersed ([[Negative Binomial Distribution]]).

## Caveats

- Technical replicates here are lanes of the same library: library preparation, a larger source of technical noise, was not replicated. 2008 read lengths and depths.
- Verified in this pass (web search): authors, title, journal, volume, issue, pages, year, DOI, PMID, PMCID, the seven-lane design, the Poisson result and its 0.5 % exception, the one-lane conclusion and the 30 % comparison with arrays.
