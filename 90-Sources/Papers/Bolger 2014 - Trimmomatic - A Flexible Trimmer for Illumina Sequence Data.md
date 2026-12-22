---
aliases:
  - Trimmomatic paper
  - Trimmomatic
tags:
  - type/source
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Anthony M. Bolger
  - Marc Lohse
  - Björn Usadel
journal: Bioinformatics
year: 2014
url: "https://doi.org/10.1093/bioinformatics/btu170"
access: free
---

# Bolger 2014 - Trimmomatic - A Flexible Trimmer for Illumina Sequence Data

> [!abstract]
> The Trimmomatic paper: a configurable trimmer for Illumina single and paired-end reads that chains processing steps, whose main algorithmic contributions are adapter identification and quality filtering.

## Why this source

A widely used, paired-end-aware trimmer whose steps (adapter clipping, sliding-window quality trimming, minimum length) map one to one onto the concepts of read trimming. It is the reference for the sliding-window rule and for treating the two reads of a pair together.

## Coverage

Citation: Bolger AM, Lohse M, Usadel B. "Trimmomatic: a flexible trimmer for Illumina sequence data". *Bioinformatics* 30(15):2114-2120 (2014; online 1 April 2014). doi:10.1093/bioinformatics/btu170. PMID 24695404. Free at PMC4103590.

| Part | Content | Vault notes |
|---|---|---|
| Design | A pipeline of trimming and filtering steps for Illumina reads, keeping the reads of a pair in step | [[Read Trimming]], [[Paired-End Read]] |
| Adapters | Identification of adapter sequence, including read-through detected in pairs ("palindrome" mode) | [[Read Trimming]] |
| Quality | Quality filtering: a sliding window scanned along the read, cut when the window's mean quality falls below a threshold; a newer information-based mode (MAXINFO) | [[Read Trimming]], [[Phred Quality Score]] |

## How to use it

- L2: read the introduction and the description of the processing steps with [[Read Trimming]].
- L3: read the adapter-detection and quality-filtering algorithms, then compare them with the BWA rule documented by cutadapt ([[Martin 2011 - Cutadapt Removes Adapter Sequences from High-Throughput Sequencing Reads]]).

## Caveats

- Verified in this pass (web search): authors, title, journal, volume, issue, pages, dates, DOI, PubMed and PMC records, and the statement that adapter identification and quality filtering are the main algorithmic innovations. The sliding-window rule, the palindrome mode and the paired-end handling were confirmed from software descriptions (manual parameter names, third-party module pages), not by reading the paper's methods in full.
- Benchmarks are from 2014 data and tools.
