---
aliases:
  - WebLogo paper
  - Crooks 2004
tags:
  - type/source
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Gavin E. Crooks
  - Gary Hon
  - John-Marc Chandonia
  - Steven E. Brenner
journal: Genome Research
year: 2004
url: "https://pmc.ncbi.nlm.nih.gov/articles/PMC419797"
access: free
---

# Crooks 2004 - WebLogo - A Sequence Logo Generator

> [!abstract]
> The paper describing WebLogo, a widely used generator of sequence logos, including its default small-sample correction and error bars.

## Why this source

It documents the practical conventions of logos as drawn by a standard tool, in particular when the entropy of a column is underestimated because there are few sequences.

## Coverage

Citation: Crooks GE, Hon G, Chandonia JM, Brenner SE. "WebLogo: a sequence logo generator". *Genome Research* 14(6):1188-1190 (2004). PMID 15173120, free at PMC419797.

| Part | Content | Vault notes |
|---|---|---|
| Small samples | Limited data underestimates entropy; significant below about 20 nucleotide or 40 protein sequences; corrected by default | [[Sequence Logo]], [[Shannon Entropy]] |
| Error bars | Optional bars of twice the correction; their height depends on the symbols observed per position | [[Sequence Logo]] |

## How to use it

- L2: read with [[Sequence Logo]] after [[Schneider 1990 - Sequence Logos - A New Way to Display Consensus Sequences]].

## Caveats

- Later WebLogo versions (WebLogo 3) changed the correction (pseudocounts proportional to the background); the 2004 paper describes the original tool.
- Verified in this pass (web search): citation, PMID and PMC record, the statements on small-sample bias, the default correction and the error bars.
