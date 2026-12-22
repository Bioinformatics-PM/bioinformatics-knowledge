---
aliases:
  - MACS paper
  - Zhang 2008
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L3
kind: paper
tier: A
authors:
  - Yong Zhang
  - Tao Liu
  - Clifford A. Meyer
  - Jérôme Eeckhoute
  - David S. Johnson
  - Bradley E. Bernstein
  - Chad Nusbaum
  - Richard M. Myers
  - Myles Brown
  - Wei Li
  - X. Shirley Liu
journal: Genome Biology
year: 2008
url: "https://doi.org/10.1186/gb-2008-9-9-r137"
access: free
---

# Zhang 2008 - Model-Based Analysis of ChIP-Seq (MACS)

> [!abstract]
> The paper describing MACS, the most used ChIP-seq peak caller, including its empirical false discovery rate: call peaks of ChIP over control, then of control over ChIP, and take the ratio of the two counts.

## Why this source

Peak calling tests a very large number of genomic windows for enrichment, so it needs a multiple-testing criterion. MACS estimates the FDR empirically for each p-value threshold: the same calling is run with the samples swapped (control over ChIP), and since the control should show no real enrichment, the peaks found that way count as false positives. The empirical FDR is the number of control peaks divided by the number of ChIP peaks.

## Coverage

Citation: Zhang Y, Liu T, Meyer CA, et al. "Model-based analysis of ChIP-Seq (MACS)". *Genome Biology* 9(9):R137 (2008). doi:10.1186/gb-2008-9-9-r137. PMID 18798982. Free full text at PMC2592715.

| Part | Content | Vault notes |
|---|---|---|
| Peak calling | Enrichment of ChIP reads over a control, with a statistical model of background counts | [[Peak Calling]], [[ChIP-Seq]] |
| Empirical FDR | Sample swap: FDR = control peaks / ChIP peaks at each p-value threshold | [[False Discovery Rate]] |
| Limit | The swap cannot be used when the "control" is another condition (differential binding) | [[False Discovery Rate]] |

## How to use it

- L3: with [[Peak Calling]] and [[False Discovery Rate]]; compare the empirical FDR with a Benjamini-Hochberg adjustment of the same p-values.

## Caveats

- MACS has evolved (MACS2, MACS3) and later versions also report q-values; check the version used.
- Verified in this pass: authors, title, journal, volume, issue, article number, DOI, PMID, PMC identifier and the empirical FDR procedure, through the article record and a later protocol describing it; the model section was not read in full.
