---
aliases:
  - Ewels et al. 2016
  - MultiQC paper
  - MultiQC
tags:
  - type/source
  - domain/bioinformatics
  - level/L2
kind: paper
tier: A
authors:
  - Philip Ewels
  - Måns Magnusson
  - Sverker Lundin
  - Max Käller
journal: Bioinformatics
year: 2016
url: "https://doi.org/10.1093/bioinformatics/btw354"
access: free
---

# Ewels 2016 - MultiQC - Summarize Analysis Results for Multiple Tools and Samples in a Single Report

> [!abstract]
> MultiQC scans analysis directories for the logs and reports of many bioinformatics tools and compiles them into one HTML report across all samples, so that batch effects and outlier samples become visible.

## Why this source

Per-sample QC reports do not show the one sample that differs from the others; a cross-sample summary does. This is the reference for that step of [[Read Quality Control]] and for the reports that [[10-genomic-pipeline]] should produce.

## Coverage

Citation: Ewels P, Magnusson M, Lundin S, Käller M. "MultiQC: summarize analysis results for multiple tools and samples in a single report". *Bioinformatics* 32(19):3047-3048 (2016). doi:10.1093/bioinformatics/btw354. PMID 27312411, free at PMC5039924.

| Part | Content | Vault notes |
|---|---|---|
| Input | Log files and QC reports found by scanning analysis directories | [[Read Quality Control]] |
| Output | A single self-contained HTML report visualizing the results of all samples | [[Read Quality Control]] |
| Purpose | Catch subtle problems such as batch effects and outlier samples | [[Read Quality Control]], [[Batch Effect]] |
| Scope (2016) | 22 supported tools at the time of writing: aligners, processing tools and QC programs | [[Bioinformatics Pipeline]] |

## How to use it

- L2: read the abstract, then run MultiQC on the FastQC reports of a few samples and compare them side by side ([[Read Quality Control]]).

## Caveats

- The list of supported tools has grown far beyond 2016; see the tool documentation for current modules (tier C).
- Verified in this pass (web search): authors, title, journal, volume, issue, pages, year, DOI, PubMed and PMC identifiers, and the abstract's statements in the table.
