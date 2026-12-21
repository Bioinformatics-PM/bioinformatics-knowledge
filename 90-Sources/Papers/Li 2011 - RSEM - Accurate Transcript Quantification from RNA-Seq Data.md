---
aliases:
  - RSEM
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L3
kind: paper
tier: A
authors:
  - Bo Li
  - Colin N. Dewey
journal: BMC Bioinformatics
year: 2011
url: "https://doi.org/10.1186/1471-2105-12-323"
access: free
---

# Li 2011 - RSEM - Accurate Transcript Quantification from RNA-Seq Data

> [!abstract]
> RSEM, a method and tool that estimates isoform- and gene-level abundances from RNA-seq with a generative model of reads and the expectation-maximization algorithm, keeping the reads that map to several genes or isoforms.

## Why this source

It states the central problem of isoform quantification, reads compatible with several transcripts, and solves it with a likelihood model and EM rather than by discarding ambiguous reads. The same principle underlies later fast quantifiers.

## Coverage

Citation: Li B, Dewey CN. "RSEM: accurate transcript quantification from RNA-Seq data with or without a reference genome". *BMC Bioinformatics* 12:323 (2011). doi:10.1186/1471-2105-12-323. Free at PMC3163565.

| Part | Content | Vault notes |
|---|---|---|
| Problem | Handling reads that map to multiple genes or isoforms is a key challenge of quantification | [[Alternative Splicing]], [[Transcript Quantification]] |
| Method | Generative model of RNA-seq reads; EM estimates abundances at isoform and gene levels | [[Expectation-Maximization Algorithm]], [[Maximum Likelihood Estimation]] |
| No reference genome | Combined with a de novo transcriptome assembler, quantification for species without a sequenced genome | [[Transcriptome Assembly]] |

Cited in [[Alternative Splicing]].

## How to use it

- L3: read the background and the model section after [[Alternative Splicing]], then [[Transcript Quantification]].

## Caveats

- Alignment-based and slower than later pseudoalignment tools ([[Pseudoalignment]]); the statistical model is the durable contribution.
- Verified in this pass: authors, title, journal, volume, article number, year, DOI, PMC record and the abstract points listed above.
