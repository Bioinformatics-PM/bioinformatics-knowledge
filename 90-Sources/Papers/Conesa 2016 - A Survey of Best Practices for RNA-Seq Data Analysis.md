---
aliases:
  - RNA-seq best practices review
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Ana Conesa
  - et al.
journal: Genome Biology
year: 2016
url: "https://doi.org/10.1186/s13059-016-0881-8"
access: free
---

# Conesa 2016 - A Survey of Best Practices for RNA-Seq Data Analysis

> [!abstract]
> "A survey of best practices for RNA-seq data analysis": a review of every major step of an RNA-seq study, from experimental design and library choice to alignment, quantification, differential expression and splicing.

## Why this source

A single, open-access review that walks through the decisions of an RNA-seq project in the order they are taken, with the trade-offs of each. It is the natural companion of the [[Transcriptomics]] learning path at L2, before the method papers of each step.

## Coverage

Citation: Conesa A, et al. "A survey of best practices for RNA-seq data analysis". *Genome Biology* 17:13 (published 26 January 2016). doi:10.1186/s13059-016-0881-8. Free at PMC4728800.

| Part | Content | Vault notes |
|---|---|---|
| RNA composition | Ribosomal RNA typically more than 90 % of total RNA, mRNA 1 to 2 % | [[Transcriptome]], [[RNA Sequencing]] |
| Library choice | In eukaryotes, enrich mRNA by poly(A) selection or deplete rRNA; poly(A) selection needs a high proportion of intact mRNA (RNA integrity number) and usually gives a higher fraction of reads on known exons; samples such as biopsies with too little or degraded RNA need ribosomal depletion | [[RNA Sequencing]] |
| Scope | Experimental design, quality control, read alignment, gene and transcript quantification, visualization, differential expression, alternative splicing, functional analysis | [[Spliced Read Alignment]], [[Count Matrix]], [[Count Normalization]], [[Differential Expression Analysis]] |

Cited in [[Transcriptome]] and [[RNA Sequencing]].

## How to use it

- L2: read the experimental design and library sections before [[RNA Sequencing]], then the alignment and quantification sections with [[Spliced Read Alignment]] and [[Count Matrix]].
- L3: use its tool tables as a map, then go to the method papers ([[Dobin 2013 - STAR - Ultrafast Universal RNA-Seq Aligner]], [[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]]).

## Caveats

- The authors state that they do not aim at an exhaustive list of tools nor at a single best pipeline; tool versions and defaults have moved since 2016.
- An erratum was published (PMC5000515); its content was not checked in this pass.
- Verified in this pass (web search): title, journal, volume, article number, publication date, DOI, PMC record, the scope of the review, and the statements listed in the Coverage table (rRNA and mRNA proportions, poly(A) selection versus rRNA depletion). The full author list and the other sections were not checked.
