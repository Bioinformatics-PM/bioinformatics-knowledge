---
aliases:
  - Bowtie 2 paper
  - Bowtie2
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Ben Langmead
  - Steven L. Salzberg
journal: Nature Methods
year: 2012
url: "https://doi.org/10.1038/nmeth.1923"
access: free
---

# Langmead 2012 - Fast Gapped-Read Alignment with Bowtie 2

> [!abstract]
> The Bowtie 2 paper: an FM-index read aligner that finds ungapped seeds in the index and extends them with hardware-accelerated (SIMD) dynamic programming, so that it aligns reads with gaps quickly and with little memory.

## Why this source

[[Langmead 2009 - Ultrafast and Memory-Efficient Alignment of Short DNA Sequences to the Human Genome|Bowtie]] was fast but limited to ungapped alignment. Bowtie 2 is the clearest published example of the seed-and-extend design that most short-read mappers now share: an index for the seeds, dynamic programming for the rest.

## Coverage

Citation: Langmead B, Salzberg SL. "Fast gapped-read alignment with Bowtie 2". *Nature Methods* 9(4):357-359 (2012). doi:10.1038/nmeth.1923. Free author manuscript at PMC3322381.

| Part | Content | Vault notes |
|---|---|---|
| Problem | The full-text minute index (FM-index) makes alignment fast and memory-efficient but is ill-suited to longer, gapped alignments | [[FM-Index]], [[Read Mapping]] |
| Method | Two stages: ungapped seed search in the index, then gapped extension by SIMD-accelerated dynamic programming | [[Seed and Extend]], [[Semi-Global Alignment]] |
| Manual | End-to-end mode (default, every read base must align) and local mode (read ends may be soft-clipped if that raises the score; match bonus +2 by default); one best alignment reported with a MAPQ | [[Read Mapping]], [[Mapping Quality]], [[SAM Format]] |

## How to use it

- L2: read the abstract and the overview figure with [[Read Mapping]]; read the manual's "end-to-end versus local" section.
- L3: read the methods with [[FM-Index]] and [[Seed and Extend]].

## Caveats

- Verified in this pass (web search): authors, title, journal, volume, issue, pages, year, DOI, the two-stage method and the FM-index plus SIMD dynamic programming design; the end-to-end and local modes and the local match bonus come from the Bowtie 2 manual, not the paper. The PMC record was seen in search results only.
- The paper's own description of how MAPQ is computed was not read.
