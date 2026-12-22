---
aliases:
  - Cutadapt paper
  - cutadapt
tags:
  - type/source
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Marcel Martin
journal: EMBnet.journal
year: 2011
url: "https://doi.org/10.14806/ej.17.1.200"
access: free
---

# Martin 2011 - Cutadapt Removes Adapter Sequences from High-Throughput Sequencing Reads

> [!abstract]
> The short paper that introduced cutadapt, a tool that finds and removes adapter sequence from reads, written first for small-RNA reads that are longer than the RNA they read.

## Why this source

It states the read-through problem in its simplest form (a read longer than its insert runs into the 3' adapter) and describes the tool that became one of the standard adapter trimmers. The project's documentation, maintained with the software, describes its algorithms precisely, including the 3' quality-trimming rule it shares with BWA.

## Coverage

Citation: Martin M. "Cutadapt removes adapter sequences from high-throughput sequencing reads". *EMBnet.journal* 17(1):10-12 (May 2011). doi:10.14806/ej.17.1.200.

| Part | Content | Vault notes |
|---|---|---|
| Paper | Small RNA reads are usually longer than the RNA and therefore contain part of the 3' adapter; cutadapt finds and removes it | [[Read Trimming]], [[Sequencing Library Preparation]] |
| Documentation, "Algorithm details" | Quality trimming: the BWA algorithm, applied to each requested end; subtract the cutoff from every quality, compute partial sums towards the end, cut where the sum is minimal, stop early once the sum is positive; worked example with cutoff 10 on qualities 42, 40, 26, 27, 8, 7, 11, 4, 2, 3 (four bases kept) | [[Read Trimming]] |

## How to use it

- L2: read the paper (three pages), then the "Algorithm details" page of the documentation with [[Read Trimming]].
- L3: compare its adapter search (alignment with an allowed error rate) with [[Semi-Global Alignment]].

## Caveats

- Verified in this pass (web search): author, title, journal, volume, issue, pages, month, DOI, the abstract's statement on small-RNA reads, and the documented quality-trimming algorithm with its example (documentation versions 2.x to 5.0 describe the same rule).
- The software has changed a lot since 2011 (paired-end support, many options); cite the documentation version for parameter defaults, which were not checked here.
