---
aliases:
  - Hamady et al. 2008
  - Error-correcting barcodes paper
tags:
  - type/source
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Micah Hamady
  - Jeffrey J. Walker
  - J. Kirk Harris
  - Nicholas J. Gold
  - Rob Knight
journal: Nature Methods
year: 2008
url: "https://doi.org/10.1038/nmeth.1184"
access: free
---

# Hamady 2008 - Error-Correcting Barcoded Primers for Pyrosequencing Hundreds of Samples in Multiplex

> [!abstract]
> Sample barcodes designed as an error-correcting (Hamming) code let one pyrosequencing run carry up to 1,544 samples, and in a test on 286 environmental samples they corrected 92 % of the sample-assignment errors.

## Why this source

It brought coding theory into sample multiplexing: choose barcodes far apart in Hamming distance, and a sequencing error in the barcode is corrected instead of sending the read to the wrong sample. The principle is used by every barcode set since ([[Demultiplexing]], [[Hamming Distance]]).

## Coverage

Citation: Hamady M, Walker JJ, Harris JK, Gold NJ, Knight R. "Error-correcting barcoded primers for pyrosequencing hundreds of samples in multiplex". *Nature Methods* 5(3):235-237 (March 2008). doi:10.1038/nmeth.1184. PMID 18264105, free at PMC3439997.

| Part | Content | Vault notes |
|---|---|---|
| Design | Barcodes built on Hamming error-correcting codes, placed in the primers | [[Demultiplexing]], [[Hamming Distance]] |
| Scale | Up to 1,544 samples in one run of a massively parallel pyrosequencer | [[Demultiplexing]] |
| Test | 286 environmental samples; 92 % of sample assignment errors corrected | [[Demultiplexing]] |

## How to use it

- L2: read it after the barcode-design part of [[Hamming Distance]], then build a barcode set in the [[Demultiplexing]] exercises.

## Caveats

- Written for 454 pyrosequencing of amplicons, whose dominant errors are homopolymer indels; Hamming codes correct substitutions only.
- Verified in this pass (web search): author surnames and order, title, journal, volume, issue, pages, date, DOI, PubMed and PMC identifiers, and the abstract's statements in the table. Given names and initials were not re-checked.
