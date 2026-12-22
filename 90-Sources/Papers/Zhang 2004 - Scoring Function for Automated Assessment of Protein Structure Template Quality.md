---
aliases:
  - TM-score paper
  - Zhang and Skolnick 2004
tags:
  - type/source
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Yang Zhang
  - Jeffrey Skolnick
journal: Proteins
year: 2004
url: "https://pubmed.ncbi.nlm.nih.gov/15476259/"
access: free
---

# Zhang 2004 - Scoring Function for Automated Assessment of Protein Structure Template Quality

> [!abstract]
> The paper that introduced the TM-score, a structure similarity score that weights residue distances on a length-dependent scale $d_0(L)$ so that scores of unrelated pairs do not depend on protein size.

## Why this source

RMSD between two structures grows with their length even when they are unrelated. The TM-score fixes this by construction and became a standard measure of structural similarity and model quality, building on the GDT and MaxSub ideas. It is the primary reference for [[TM-Score]] and for the remedy discussed in [[Root-Mean-Square Deviation]].

## Coverage

Citation: Zhang Y, Skolnick J. "Scoring function for automated assessment of protein structure template quality". *Proteins* 57(4):702-710 (2004). PubMed 15476259. The authors host a PDF on the Zhang lab website.

| Part | Content | Vault notes |
|---|---|---|
| Score | TM-score as a template-quality score extending GDT and MaxSub | [[TM-Score]], [[Structure Model Quality Assessment]] |
| Length scale | $d_0(L) = 1.24\sqrt[3]{L - 15} - 1.8$ Å, chosen so that the average score of random structure pairs is independent of size | [[TM-Score]], [[Root-Mean-Square Deviation]] |
| Range | Scores in $(0, 1]$, 1 for identical structures | [[TM-Score]] |

Cited in [[Root-Mean-Square Deviation]].

## How to use it

- L2: read the motivation (why RMSD is length dependent) with [[Root-Mean-Square Deviation]].
- L3: read the definition and thresholds with [[TM-Score]] and [[Structural Alignment]].

## Caveats

- Verified in this pass (web search): authors, title, journal, volume, issue, pages, PubMed record, the author-hosted PDF, the purpose of the length normalization and the range. The coefficients of $d_0$ were checked through the same formula as restated by the authors' later TM-align paper; the "same fold above 0.5" threshold comes from a later paper (Xu and Zhang 2010) and is not attributed to this one.
