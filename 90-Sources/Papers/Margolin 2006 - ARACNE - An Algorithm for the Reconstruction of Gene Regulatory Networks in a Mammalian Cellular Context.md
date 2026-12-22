---
aliases:
  - Margolin 2006
  - ARACNE
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L3
  - level/M1
kind: paper
tier: S
authors:
  - Adam A. Margolin
  - Ilya Nemenman
  - Katia Basso
  - Chris Wiggins
  - Gustavo Stolovitzky
  - Riccardo Dalla Favera
  - Andrea Califano
journal: BMC Bioinformatics
year: 2006
url: "https://doi.org/10.1186/1471-2105-7-S1-S7"
access: free
---

# Margolin 2006 - ARACNE - An Algorithm for the Reconstruction of Gene Regulatory Networks in a Mammalian Cellular Context

> [!abstract]
> The paper that introduced ARACNE, an information-theoretic method that infers transcriptional networks from expression profiles by computing pairwise mutual information and pruning indirect edges with the data processing inequality.

## Why this source

It is the reference example of mutual information used on expression data, and it shows the main weakness of pairwise dependence measures (indirect interactions) together with a principled fix. Open access.

## Coverage

Citation: Margolin AA, Nemenman I, Basso K, Wiggins C, Stolovitzky G, Dalla Favera R, Califano A. "ARACNE: an algorithm for the reconstruction of gene regulatory networks in a mammalian cellular context". *BMC Bioinformatics* 7(Suppl 1):S7 (2006). doi:10.1186/1471-2105-7-S1-S7. Preprint arXiv:q-bio/0410037.

| Part | Content | Vault notes |
|---|---|---|
| Method | Pairwise mutual information between expression profiles; edges kept above a threshold $I_0$ | [[Mutual Information]], [[Gene Co-Expression Network]] |
| Pruning | Data processing inequality: in every triplet of connected genes, the edge with the smallest mutual information is removed as likely indirect | [[Mutual Information]], [[Gene Regulatory Network Inference]] |
| Validation | Synthetic networks (outperforming relevance networks and Bayesian networks) and human B-cell microarray data | [[Gene Regulatory Network Inference]] |

Cited in [[Mutual Information]].

## How to use it

- L3: read the method section after [[Mutual Information]] (data processing inequality).
- M1: read the validation and the discussion of assumptions with [[Gene Regulatory Network Inference]].

## Caveats

- Written for microarray data; the estimator of mutual information for continuous expression values and its parameters were not checked in this pass.
- Verified in this pass (web search): journal, supplement, article number, DOI, publication date (March 2006), the use of the data processing inequality to remove the edge with the smallest mutual information in each triplet, and the validation on synthetic and B-cell data. The author list follows the published article as commonly cited; it was not re-checked line by line.
