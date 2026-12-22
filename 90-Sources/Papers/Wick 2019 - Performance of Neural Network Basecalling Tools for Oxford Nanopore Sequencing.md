---
aliases:
  - Wick et al. 2019
  - Nanopore basecaller comparison
tags:
  - type/source
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Ryan R. Wick
  - Louise M. Judd
  - Kathryn E. Holt
journal: Genome Biology
year: 2019
url: "https://doi.org/10.1186/s13059-019-1727-y"
access: free
---

# Wick 2019 - Performance of Neural Network Basecalling Tools for Oxford Nanopore Sequencing

> [!abstract]
> A benchmark of the neural-network base callers for Oxford Nanopore reads, which separates read accuracy from consensus accuracy and shows that the errors that matter are the systematic ones, such as those at methylation motifs, because they survive any depth.

## Why this source

It makes the distinction between random and systematic sequencing errors concrete on real data, explains why the same raw signal gives different reads with different base callers and training data, and is a model of how to evaluate a base caller ([[Base Calling]]).

## Coverage

Citation: Wick RR, Judd LM, Holt KE. "Performance of neural network basecalling tools for Oxford Nanopore sequencing". *Genome Biology* 20:129 (2019). doi:10.1186/s13059-019-1727-y. Open access (CC BY), PMC6591954.

| Part | Content | Vault notes |
|---|---|---|
| Tools | ONT base callers (Albacore, Guppy, Scrappie, Flappie) and the third-party Chiron, on R9.4 reads | [[Base Calling]] |
| Metrics | Read accuracy versus consensus accuracy (identity of a consensus built from overlapping reads of one locus) | [[Base Calling]], [[Phred Quality Score]] |
| Error types | Random read errors rarely reach the consensus; systematic errors give an imperfect consensus whatever the depth | [[Base Calling]] |
| Training | Training on taxon-specific data boosts consensus accuracy, mostly by reducing errors in methylation motifs; larger networks are more accurate but slower | [[Base Calling]], [[DNA Methylation]] |
| Example | Guppy v2.2.3 (January 2019): lower read accuracy (Q8.9) but better consensus accuracy (Q22.8) with its default model; a transducer in later models improved homopolymer calls | [[Base Calling]] |
| Polishing | Polishing the consensus with the raw signal (Nanopolish) reduces, but does not remove, differences between base callers | [[Long-Read Sequencing]] |

## How to use it

- L2: read the abstract and the definitions of read and consensus accuracy, with [[Base Calling]].
- L3: read the error-profile results before choosing a base-calling model or a polishing strategy for [[Long-Read Assembly]].

## Caveats

- R9.4 pores and 2019 software: the tools and accuracies are obsolete, the method of evaluation and the random-versus-systematic lesson are not.
- Verified in this pass (web search): authors, title, journal, article number, year, DOI, license, PMC record, the abstract's statements and the excerpts summarized in the table. The detailed breakdown of error types (homopolymer lengths, deletions) was not read in the full text.
