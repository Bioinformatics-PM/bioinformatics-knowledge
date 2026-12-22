---
aliases:
  - Ebbert et al. 2016
  - PCR duplicate removal evaluation
tags:
  - type/source
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Mark T. W. Ebbert
  - Mark E. Wadsworth
  - Lyndsay A. Staley
  - et al.
journal: BMC Bioinformatics
year: 2016
url: "https://doi.org/10.1186/s12859-016-1097-3"
access: free
---

# Ebbert 2016 - Evaluating the Necessity of PCR Duplicate Removal from Next-Generation Sequencing Data and a Comparison of Approaches

> [!abstract]
> An empirical test of whether removing PCR duplicates changes variant calls: on whole-genome data at about 37x mean depth, removal with Picard changed little, and the two common tools (Picard MarkDuplicates, SAMtools rmdup) were compared.

## Why this source

Duplicate removal is a default step of variant-calling pipelines, justified by the risk of false positives. This paper measures the effect on real whole-genome data with SNP-chip genotypes as a check, which makes it the reference for "how much does it matter" rather than "why could it matter".

## Coverage

Citation: Ebbert MTW, Wadsworth ME, Staley LA, et al. "Evaluating the necessity of PCR duplicate removal from next-generation sequencing data and a comparison of approaches". *BMC Bioinformatics* 17(Suppl 7):239 (2016). doi:10.1186/s12859-016-1097-3. PMID 27454357. Free at PMC4965708.

| Part | Content | Vault notes |
|---|---|---|
| Background | PCR duplicates arise when several PCR products of one template molecule bind the flow cell; they are commonly removed because they may produce false-positive variant calls | [[Duplicate Read]], [[Sequencing Library Preparation]] |
| Data | 100 whole-genome samples drawn at random from 809 (average coverage about 37x), one excluded for quality; SNP-chip genotypes for comparison | [[Variant Calling]] |
| Result | About 92 % of the more than 17 million variants were called whether or not duplicates were removed with Picard; removal had little effect on accuracy | [[Duplicate Read]] |
| Tools | Picard MarkDuplicates and SAMtools rmdup, the two main tools, use similar approaches with some differences | [[Duplicate Read]], [[Picard]] |

## How to use it

- L2: read the background and the main result with [[Duplicate Read]].
- L3: read the comparison of tools and the discussion of when the conclusion may not hold (other designs, depths and library types).

## Caveats

- Verified in this pass (web search): first three authors, title, journal, supplement, article number, year, DOI, PubMed and PMC records, and the statements in the table. The full author list was not checked.
- The result is for deep, PCR-amplified human whole genomes; it does not transfer automatically to low-input, amplicon or targeted libraries.
