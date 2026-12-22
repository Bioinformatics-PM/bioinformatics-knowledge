---
aliases:
  - BEDTools paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Aaron Quinlan
  - Ira Hall
journal: Bioinformatics
year: 2010
url: "https://doi.org/10.1093/bioinformatics/btq033"
access: free
---

# Quinlan 2010 - BEDTools - A Flexible Suite of Utilities for Comparing Genomic Features

> [!abstract]
> The application note introducing BEDTools, a suite of fast command-line utilities for the common operations on genomic intervals (overlaps above all) between annotation tracks and large sequencing datasets.

## Why this source

BEDTools is the standard command-line toolbox for genomic interval arithmetic, and this note describes its aim and its original overlap algorithm. It anchors interval structures in the tool bioinformaticians actually run.

## Coverage

Citation: Quinlan AR, Hall IM. "BEDTools: a flexible suite of utilities for comparing genomic features". *Bioinformatics* 26(6):841-842 (2010). doi:10.1093/bioinformatics/btq033. PMID 20110278; free full text at PMC2832824.

| Part | Content | Vault notes |
|---|---|---|
| Aim | Fast and flexible utilities for common operations on genomic features, comparing large datasets (e.g. next-generation sequencing data) with public and custom annotation tracks, without installing the UCSC or Galaxy browsers | [[Genomic Interval Arithmetic]], [[BED Format]] |
| Algorithm | Overlaps found with the genome-binning approach of the UCSC Genome Browser (Kent et al. 2002) | [[Interval Tree]], [[Genomic File Indexing]] |
| Tools | `intersectBed` returns the overlaps between two BED files; several utilities were checked against Galaxy and gave identical results | [[Genomic Interval Arithmetic]] |

## How to use it

- L2: read it (two pages) with [[Interval Tree]] and [[Genomic Interval Arithmetic]], then use the current BEDTools documentation for the commands.

## Caveats

- Describes the 2010 version: the command names have since changed (`bedtools intersect`), and later versions also sweep through pre-sorted inputs (see [[Layer 2012 - Binary Interval Search]]).
- Verified in this pass (web search): authors, title, journal, volume, issue, pages, DOI, PMID, PMC identifier, the abstract's statements, and, from a summary of the full text, the use of the UCSC binning approach and the description of `intersectBed`. The full text was not read; the authors' middle initials were not checked.
