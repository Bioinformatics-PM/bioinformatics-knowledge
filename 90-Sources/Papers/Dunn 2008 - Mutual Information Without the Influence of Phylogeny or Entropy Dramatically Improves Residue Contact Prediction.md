---
aliases:
  - Dunn 2008
  - Average Product Correction
  - APC
  - MIp
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L3
  - level/M1
kind: paper
tier: S
authors:
  - Stanley D. Dunn
  - Lindi M. Wahl
  - Gregory B. Gloor
journal: Bioinformatics
year: 2008
url: "https://doi.org/10.1093/bioinformatics/btm604"
access: paid
---

# Dunn 2008 - Mutual Information Without the Influence of Phylogeny or Entropy Dramatically Improves Residue Contact Prediction

> [!abstract]
> The paper that introduced the average product correction (APC), which subtracts from the mutual information of two alignment columns the background expected from each column's average mutual information, removing much of the signal due to shared phylogeny and column entropy and improving the detection of coevolving, contacting residues.

## Why this source

Raw mutual information between alignment columns contains a background due to phylogeny and to high-entropy columns. APC is a simple correction, computed from the alignment itself, that turns mutual information into a much better contact predictor.

## Coverage

Citation: Dunn SD, Wahl LM, Gloor GB. "Mutual information without the influence of phylogeny or entropy dramatically improves residue contact prediction". *Bioinformatics* 24(3):333-340 (2008). doi:10.1093/bioinformatics/btm604.

| Part | Content | Vault notes |
|---|---|---|
| Problem | Mutual information between columns includes background from phylogeny and entropy | [[Mutual Information]], [[Coevolution]] |
| Correction | APC: the product of the two columns' average mutual information with all other columns, divided by the overall average, is subtracted (MIp) | [[Mutual Information]] |
| Result | MIp identifies substantially more coevolving positions in protein families than previous methods | [[Contact Map]], [[Direct Coupling Analysis]] |

Cited in [[Mutual Information]].

## How to use it

- L3: read the definition of APC after [[Mutual Information]]; implement it on a small alignment.
- M1: compare with [[Direct Coupling Analysis]], which removes indirect correlations with a global model instead.

## Caveats

- Paid (Oxford University Press); a free copy may be available through the publisher's archive policy, not checked.
- Verified in this pass (web search): authors, title, journal, volume, issue, pages, date, DOI, the definition of APC from the average mutual information of each position and the overall average, and the abstract's main claim. The exact equations were not read from the full text.
