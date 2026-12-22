---
aliases:
  - RMA paper
  - Robust Multi-array Average
  - Irizarry et al. 2003
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Rafael A. Irizarry
  - Bridget Hobbs
  - Francois Collin
  - et al.
journal: Biostatistics
year: 2003
url: "https://doi.org/10.1093/biostatistics/4.2.249"
access: free
---

# Irizarry 2003 - Exploration, Normalization, and Summaries of High Density Oligonucleotide Array Probe Level Data

> [!abstract]
> The paper that introduced RMA (robust multi-array average), the standard summary of Affymetrix probe-level data: background-adjusted, normalized, log-transformed perfect-match intensities combined across arrays with a model that removes probe-specific affinities.

## Why this source

High-density oligonucleotide arrays measure each gene with a set of short probes, each paired with a mismatch probe meant to measure non-specific binding. Irizarry and colleagues explored the probe-level data, showed the weaknesses of the summaries in use (including those based on perfect-match minus mismatch differences) and proposed RMA, which uses perfect-match values only. It is the reference for how probe-level array data are turned into one expression value per gene and sample.

## Coverage

Citation: Irizarry RA, Hobbs B, Collin F, Beazer-Barclay YD, Antonellis KJ, Scherf U, Speed TP. "Exploration, normalization, and summaries of high density oligonucleotide array probe level data". *Biostatistics* 4(2):249-264 (2003). doi:10.1093/biostatistics/4.2.249. PubMed 12925520.

| Part | Content | Vault notes |
|---|---|---|
| Probe design | Mismatch (MM) probes made by changing the middle (13th) base of the perfect-match (PM) probe, to measure non-specific binding | [[Microarray]], [[Nucleic Acid Hybridization]] |
| Exploration | Behaviour of PM and MM intensities; existing summaries (average difference, MAS 5.0 signal, Li and Wong model-based index) assessed | [[Microarray]] |
| RMA | Robust multi-array average of background-adjusted, normalized and log-transformed PM values, with a linear model removing probe-specific affinities | [[Microarray]], [[Quantile]], [[Linear Models\|Linear Model]] |

## How to use it

- L2: read the definition of RMA after [[Microarray]]: background, then normalization ([[Bolstad 2003 - A Comparison of Normalization Methods for High Density Oligonucleotide Array Data]]), then summary on the log scale.
- L3: read the exploratory analysis as a model of how to look at raw data before choosing a method.

## Caveats

- Verified in this pass (web search): title, journal, volume, issue, pages, year, DOI, PubMed identifier, the abstract (RMA definition, standard error from a linear model removing probe-specific affinities), the 13th-base construction of MM probes and the three summaries assessed. The author list beyond the first three is given as usually cited, and the details of the background model and of median polish were not read in the full text. A free copy is on the first author's site; the access status of the journal version was not checked.
