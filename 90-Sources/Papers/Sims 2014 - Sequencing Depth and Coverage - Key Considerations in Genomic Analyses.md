---
aliases:
  - Sims et al. 2014
  - Sequencing depth and coverage review
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - David Sims
  - Ian Sudbery
  - Nicholas E. Ilott
  - Andreas Heger
  - Chris P. Ponting
journal: Nature Reviews Genetics
year: 2014
url: "https://doi.org/10.1038/nrg3642"
access: paid
---

# Sims 2014 - Sequencing Depth and Coverage - Key Considerations in Genomic Analyses

> [!abstract]
> A review of how much sequencing is enough: definitions of depth and breadth of coverage, the theoretical average depth $LN/G$, and the depth needed for de novo assembly, resequencing, transcriptome sequencing and genomic location analyses.

## Why this source

It fixes the vocabulary (depth or redundancy versus breadth) and connects the textbook formula to practice, including why real depth is uneven (mappability) and how depth must be balanced against replicates and controls.

## Coverage

Citation: Sims D, Sudbery I, Ilott NE, Heger A, Ponting CP. "Sequencing depth and coverage: key considerations in genomic analyses". *Nature Reviews Genetics* 15(2):121-132 (February 2014). doi:10.1038/nrg3642. PMID 24434847.

| Part | Content | Vault notes |
|---|---|---|
| Definitions | Depth (redundancy of coverage): average number of times a nucleotide is represented in the reads; "coverage" also used for breadth, the percentage of target bases sequenced a given number of times (example: a genome at 30x average depth with 95 % of bases covered by at least ten reads) | [[Sequencing Coverage]] |
| Theory | Theoretical average depth $LN/G$ ($L$ read length, $N$ number of reads, $G$ haploid genome length) | [[Sequencing Coverage]], [[Lander-Waterman Model]] |
| Practice | Mappability affects depth; depth must be balanced against replicates and control samples; four designs: de novo genome sequencing, resequencing, transcriptome sequencing, genomic location analyses (ChIP-seq, 3C) | [[Sequencing Experiment Design]], [[Sequencing Coverage]] |

## How to use it

- L2: read the key points, the glossary and the resequencing section with [[Sequencing Coverage]].
- L3: read the RNA-seq and ChIP-seq sections with [[Sequencing Experiment Design]].

## Caveats

- Verified in this pass (web search): authors, title, journal, volume, issue, pages, month, DOI, PubMed record, the definitions and the 30x / 95 % example, the $LN/G$ formula and the key points on mappability and replicates. Paywalled; the abstract is free at PubMed.
- 2014 platforms and costs; the definitions and reasoning remain current.
