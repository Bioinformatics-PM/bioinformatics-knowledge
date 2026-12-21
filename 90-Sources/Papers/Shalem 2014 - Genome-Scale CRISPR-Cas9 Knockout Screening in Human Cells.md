---
aliases:
  - GeCKO screen
tags:
  - type/source
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Ophir Shalem
  - Neville E. Sanjana
  - et al.
  - Feng Zhang
journal: Science
year: 2014
url: "https://doi.org/10.1126/science.1247005"
access: free
---

# Shalem 2014 - Genome-Scale CRISPR-Cas9 Knockout Screening in Human Cells

> [!abstract]
> One of the first genome-wide pooled CRISPR-Cas9 knockout screens: a lentiviral library of guide RNAs against most human genes, read out by sequencing guide abundance before and after selection.

## Why this source

It shows reverse genetics run at the scale of a forward screen: every gene is disrupted on purpose, a selection is applied, and the phenotype is read as the change in guide counts. The analysis is a counting problem (normalization, fold changes, agreement between guides of one gene), which is why it belongs in a bioinformatics curriculum.

## Coverage

Citation: Shalem O, Sanjana NE, Hartenian E, et al., Zhang F. "Genome-scale CRISPR-Cas9 knockout screening in human cells". *Science* 343(6166):84-87 (3 January 2014; online 12 December 2013). doi:10.1126/science.1247005. PMID 24336571. Free author manuscript at PMC4089965.

| Part | Content | Vault notes |
|---|---|---|
| Library | GeCKO library: 64,751 unique guide sequences targeting 18,080 human genes | [[Genetic Screen]], [[CRISPR-Cas9]] |
| Screens | Negative selection (essential genes) and positive selection screens in human cell lines | [[Genetic Screen]], [[High-Throughput Screening]] |
| Drug resistance | Positive selection for resistance to the BRAF inhibitor vemurafenib in A375 melanoma cells (BRAF V600E) | [[Genetic Screen]], [[Cancer]] |
| Hits | Previously validated NF1 and MED12, and new hits NF2, CUL3, TADA2B and TADA1 | [[Genetic Screen]] |
| Validation | High consistency between independent guides targeting the same gene, high rate of hit confirmation | [[Genetic Screen]] |

Cited in [[Genetic Screen]].

## How to use it

- L2: read the abstract and the screen design figure after the forward/reverse genetics part of [[Genetic Screen]].
- L3: read how guide counts are turned into gene rankings, then redo the logic on toy counts (Exercise 5 of [[Genetic Screen]]).

## Caveats

- A 2014 design: later libraries, CRISPR interference and activation screens and single-cell readouts are not covered.
- Verified in this pass (web search): first, second and last authors (PMC record; Hartenian appears in the MIT repository record), title, journal, volume, issue, pages, dates, DOI, PMID, PMC record, library size, the vemurafenib screen in A375 cells and the listed hits. The full methods were not read.
