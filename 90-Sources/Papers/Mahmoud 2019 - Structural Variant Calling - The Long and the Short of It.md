---
aliases:
  - Structural variant calling review
tags:
  - type/source
  - domain/bioinformatics
  - domain/biology
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Medhat Mahmoud
  - Nastassia Gobet
  - Diana Ivette Cruz-Dávalos
  - Ninon Mounier
  - Christophe Dessimoz
  - Fritz J. Sedlazeck
journal: Genome Biology
year: 2019
url: "https://doi.org/10.1186/s13059-019-1828-7"
access: free
---

# Mahmoud 2019 - Structural Variant Calling - The Long and the Short of It

> [!abstract]
> An open-access review of how structural variants are detected from short reads, long reads, hybrid strategies and RNA-seq, with practical guidance on choosing a method.

## Why this source

A recent, freely available overview written for analysts: it fixes the working definition of a structural variant (large alteration, "large" being typically and somewhat arbitrarily at least 50 bp), surveys the main detection methods by data type in a summary table, and gives guidance on which approach suits a given study. Good entry point before reading individual caller papers.

## Coverage

Citation: Mahmoud M, Gobet N, Cruz-Dávalos DI, Mounier N, Dessimoz C, Sedlazeck FJ. "Structural variant calling: the long and the short of it". *Genome Biology* 20:246 (2019). doi:10.1186/s13059-019-1828-7. PMID 31747936. Free at PMC6868818 (CC BY 4.0).

| Part | Content | Vault notes |
|---|---|---|
| Definition | SVs as large genomic alterations, typically at least 50 bp | [[Structural Variant]] |
| Methods | Short-read, long-read, hybrid and RNA-seq approaches; summary table of methods | [[Structural Variant Calling]], [[Long-Read Sequencing]] |
| Guidance | Which approach fits which study | [[Structural Variant Calling]] |

Cited in [[Structural Variant]].

## How to use it

- L2: read the introduction for the definition and the classes of SVs, with [[Structural Variant]].
- L3: read the method sections and the summary table before [[Structural Variant Calling]].

## Caveats

- A 2019 snapshot: long-read accuracy and tools have improved fast since; check current benchmarks.
- Verified in this pass: authors, title, journal, volume, article number, DOI, PMID, PMC record, license, the 50 bp definition and the scope (short-read, long-read, hybrid, RNA-seq; summary table; guidance). The content of individual method sections was not checked line by line.
