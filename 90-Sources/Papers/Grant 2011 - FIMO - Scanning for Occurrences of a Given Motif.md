---
aliases:
  - FIMO paper
  - Grant 2011
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Charles E. Grant
  - Timothy L. Bailey
  - William Stafford Noble
journal: Bioinformatics
year: 2011
url: "https://pmc.ncbi.nlm.nih.gov/articles/PMC3065696"
access: free
---

# Grant 2011 - FIMO - Scanning for Occurrences of a Given Motif

> [!abstract]
> The paper describing FIMO (Find Individual Motif Occurrences), the MEME Suite scanner that scores every position with a log-likelihood ratio and converts scores to p-values and q-values.

## Why this source

It is the standard reference for scanning sequences with a motif matrix in a statistically explicit way: score, exact p-value by dynamic programming, then false discovery rate.

## Coverage

Citation: Grant CE, Bailey TL, Noble WS. "FIMO: scanning for occurrences of a given motif". *Bioinformatics* 27(7):1017-1018 (2011). PMID 21330290, free at PMC3065696.

| Part | Content | Vault notes |
|---|---|---|
| Score | Log-likelihood ratio score at each position of DNA or protein sequences | [[Position Weight Matrix]] |
| p-value | Score converted to a p-value with established dynamic programming methods (zero-order background) | [[Position Weight Matrix]], [[P-Value]] |
| Multiple testing | q-value for each position by false discovery rate analysis | [[False Discovery Rate]] |

## How to use it

- L2: read with [[Position Weight Matrix]].
- L3: reproduce the score-to-p-value conversion on a toy matrix.

## Caveats

- Verified in this pass (web search): citation, PMID, PMC record and the abstract-level description (log-likelihood ratio, dynamic programming p-values, q-values; zero-order background per the MEME Suite documentation). Full text not read.
