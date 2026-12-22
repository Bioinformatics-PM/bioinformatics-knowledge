---
aliases:
  - Loven 2012
  - Lovén et al. 2012
tags:
  - type/source
  - domain/bioinformatics
  - domain/biology
  - level/L3
kind: paper
tier: A
authors:
  - Jakob Lovén
  - David A. Orlando
  - Alla A. Sigova
  - Charles Y. Lin
  - Peter B. Rahl
  - Christopher B. Burge
  - David L. Levens
  - Tong Ihn Lee
  - Richard A. Young
journal: Cell
year: 2012
url: "https://pmc.ncbi.nlm.nih.gov/articles/PMC3505597"
access: free
---

# Lovén 2012 - Revisiting Global Gene Expression Analysis

> [!abstract]
> A demonstration that standard expression analyses silently assume equal total mRNA per cell, so a global increase in transcription (here in cells with high c-Myc) is normalized away; spike-in RNAs added per cell restore it.

## Why this source

It is the classic case where a missing control changed the biological conclusion. Cells with high levels of the transcription factor c-Myc can contain two to three times more total RNA, which conventional normalization masks; the authors propose synthetic spike-ins as a standard that makes samples comparable without the equal-total assumption, a remedy they apply to the three platforms they tested. They also note that most public expression datasets lack the cell numbers needed to re-examine them.

## Coverage

Citation: Lovén J, Orlando DA, Sigova AA, Lin CY, Rahl PB, Burge CB, Levens DL, Lee TI, Young RA. "Revisiting global gene expression analysis". *Cell* 151(3):476-482 (2012). PMID 23101621, free full text at PMC3505597.

| Part | Content | Vault notes |
|---|---|---|
| The assumption | Standard normalization assumes similar total mRNA per cell | [[Count Normalization]], [[Size Factor Estimation]] |
| The case | High c-Myc cells: two- to threefold more total RNA, masked by conventional analysis | [[Experimental Control]], [[Gene Expression]] |
| The remedy | Spike-in RNA standards, added relative to cell number | [[Experimental Control]] |

## How to use it

- L3: read it after [[Count Normalization]] and [[Experimental Control]]; then simulate a global shift and compare median-of-ratios with spike-in normalization.

## Caveats

- The remedy needs spike-ins added in proportion to cell number, which few datasets record.
- Verified in this pass (web search): authors, title, journal, volume, issue, pages, year, PMID, PMCID, the equal-total-mRNA assumption, the two- to threefold total RNA of high c-Myc cells, the spike-in remedy across three platforms. The DOI and the exact normalization procedure of the methods were not checked.
