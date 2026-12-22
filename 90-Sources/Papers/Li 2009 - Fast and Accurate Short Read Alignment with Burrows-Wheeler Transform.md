---
aliases:
  - BWA paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Heng Li
  - Richard Durbin
journal: Bioinformatics
year: 2009
url: "https://doi.org/10.1093/bioinformatics/btp324"
access: free
---

# Li 2009 - Fast and Accurate Short Read Alignment with Burrows-Wheeler Transform

> [!abstract]
> The BWA paper: a short-read aligner that searches a Burrows-Wheeler index of the reference by backward search, allowing mismatches and gaps against genomes as large as the human genome.

## Why this source

With [[Langmead 2009 - Ultrafast and Memory-Efficient Alignment of Short DNA Sequences to the Human Genome|Bowtie]], it is the landmark that moved short-read mapping from hash tables of reads or k-mers to compressed Burrows-Wheeler indexes of the reference. BWA also supports gapped alignment and writes SAM output, which made it a standard tool of resequencing pipelines.

## Coverage

Citation: Li H, Durbin R. "Fast and accurate short read alignment with Burrows-Wheeler transform". *Bioinformatics* 25(14):1754-1760 (2009). doi:10.1093/bioinformatics/btp324. Free at PMC2705234 (PMID 19451168).

| Part | Content | Vault notes |
|---|---|---|
| Method | Backward search over the Burrows-Wheeler transform of the reference, with mismatches and gaps | [[Burrows-Wheeler Transform]], [[FM-Index]] |
| Motivation | Earlier hash-table aligners (such as MAQ) did not support gapped alignment of single-end reads | [[Read Mapping]] |
| Output | Alignments in the SAM format | [[SAM Format]] |

## How to use it

- L2: read the abstract and introduction with [[Burrows-Wheeler Transform]], to see why read mappers index the reference with it.
- L3: read the methods with [[FM-Index]] and [[Read Mapping]].

## Caveats

- Verified in this pass: citation metadata, open access at PMC, the method summary (backward search over the BWT with mismatches and gaps), the motivation and SAM output. Performance figures were not checked.
- 2009, for the short reads of the time; later versions (BWA-MEM) use a different seeding strategy.
