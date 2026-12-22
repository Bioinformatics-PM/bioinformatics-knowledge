---
aliases:
  - Costello et al. 2018
  - Index hopping paper
tags:
  - type/source
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Maura Costello
journal: BMC Genomics
year: 2018
url: "https://doi.org/10.1186/s12864-018-4703-0"
access: free
---

# Costello 2018 - Characterization and Remediation of Sample Index Swaps by Non-Redundant Dual Indexing

> [!abstract]
> On Illumina instruments with patterned flow cells and ExAmp chemistry, reads of pooled libraries swap sample indexes at 0.2 % to 6 %; giving every library its own unique pair of indexes (non-redundant dual indexing) lets the swapped reads be flagged and removed.

## Why this source

It quantified "index hopping", a mechanism of sample misassignment that appeared after [[Kircher 2012 - Double Indexing Overcomes Inaccuracies in Multiplex Sequencing on the Illumina Platform|Kircher 2012]], and showed why combinatorial dual indexes are not enough: only unique index pairs make a swap detectable ([[Demultiplexing]]).

## Coverage

Citation: Costello M, et al. "Characterization and remediation of sample index swaps by non-redundant dual indexing on massively parallel sequencing platforms". *BMC Genomics* 19:332 (2018). doi:10.1186/s12864-018-4703-0. PMID 29739332, open access at PMC5941783.

| Part | Content | Vault notes |
|---|---|---|
| Measurement | Index swapping in pooled libraries at 0.2 % to 6 % on HiSeq X, HiSeq 3000/4000 and NovaSeq (patterned flow cells, ExAmp); trace levels on non-ExAmp instruments | [[Demultiplexing]], [[Next-Generation Sequencing]] |
| Remedy | Non-redundant (unique) dual indexing; 96 unique i7 and 96 unique i5 indexes, validated across sample-preparation workflows and instruments | [[Demultiplexing]], [[Sequencing Library Preparation]] |
| Stakes | Sensitive applications: RNA-seq, single-cell, circulating tumour DNA, clinical sequencing | [[Somatic Variant Calling]], [[Single-Cell RNA Sequencing]] |

## How to use it

- L2: read the abstract with [[Demultiplexing]]; compare with the mixed-cluster mechanism of Kircher 2012.
- L3: read the methods before designing the pooling of samples for low-frequency variant detection.

## Caveats

- Instrument names and rates are those of 2018; check the current vendor guidance for newer instruments.
- Verified in this pass (web search): title, journal, volume, article number, year, DOI, PMID, PMC record and the abstract's statements in the table. Only the first author was checked: cite as "Costello et al.".
