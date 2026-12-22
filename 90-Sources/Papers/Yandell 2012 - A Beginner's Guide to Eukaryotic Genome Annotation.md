---
aliases:
  - Yandell and Ence 2012
  - Eukaryotic genome annotation primer
tags:
  - type/source
  - domain/bioinformatics
  - domain/biology
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Mark Yandell
  - Daniel Ence
journal: Nature Reviews Genetics
year: 2012
url: "https://doi.org/10.1038/nrg3174"
access: paid
---

# Yandell 2012 - A Beginner's Guide to Eukaryotic Genome Annotation

> [!abstract]
> A review that walks through the eukaryotic genome annotation process, the available toolsets and best practices, written by the developers of the MAKER annotation pipeline.

## Why this source

Most courses teach gene prediction as an algorithm; this review treats annotation as a workflow on a new genome: repeats first, then evidence and predictions, then quality control. It is the usual entry point for students who must annotate a genome rather than study a predictor.

## Coverage

Citation: Yandell M, Ence D. "A beginner's guide to eukaryotic genome annotation". *Nature Reviews Genetics* 13:329-342 (2012). doi:10.1038/nrg3174.

| Part | Content | Vault notes |
|---|---|---|
| Scope | Overview of the annotation process, toolsets and best practices; beyond protein-coding genes, annotation of transposons, regulatory regions, pseudogenes and non-coding RNA genes | [[Gene Annotation]] |
| Repeats | Eukaryotic genomes can be very repeat rich (about 47 % of the human genome thought to be repeats, a lower limit) | [[Repeat Masking]], [[Transposable Element]] |

## How to use it

- L2: read it after [[Repeat Masking]] and with [[Gene Annotation]], as the workflow view of annotation.
- L3: use its tool discussion to choose a pipeline for a real genome, then check the current versions of the tools.

## Caveats

- A 2012 snapshot: long-read transcript evidence and newer pipelines (BRAKER3, Funannotate) came later; the [[Galaxy Training Network - Training Material]] annotation tutorials show current practice.
- Verified in this pass (web search): authors, title, journal, volume, pages, year, DOI, the stated scope and the repeat-content statement. The sections on ab initio prediction, evidence types and quality metrics were not read, and are not cited from this source in the vault.
