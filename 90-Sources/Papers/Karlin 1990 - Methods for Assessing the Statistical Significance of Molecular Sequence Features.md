---
aliases:
  - Karlin-Altschul statistics paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L3
kind: paper
tier: S
authors:
  - Samuel Karlin
  - Stephen F. Altschul
journal: Proceedings of the National Academy of Sciences of the United States of America
year: 1990
url: "https://doi.org/10.1073/pnas.87.6.2264"
access: free
---

# Karlin 1990 - Methods for Assessing the Statistical Significance of Molecular Sequence Features

> [!abstract]
> The paper behind BLAST statistics: under a random sequence model with a general scoring scheme, it gives precise formulas for the significance of high-scoring segments and describes their letter composition.

## Why this source

- The theoretical basis of the significance of ungapped local alignment scores, cited by the BLAST paper for the statistics of maximal segment pair scores ([[Altschul 1990 - Basic Local Alignment Search Tool]]).
- Short (5 pages), free, and the standard reference for the parameters $\lambda$ and $K$ reported by BLAST.

## Coverage

Citation: Karlin S, Altschul SF. "Methods for assessing the statistical significance of molecular sequence features by using general scoring schemes". *Proc Natl Acad Sci USA* 87(6):2264-2268 (1990). doi:10.1073/pnas.87.6.2264. PMID 2315319. Free full text at PMC53667.

| Part | Content | Vault notes |
|---|---|---|
| Random model | Letters drawn independently from background frequencies and scored by a general scoring scheme; the expected score must be negative and a positive score must be possible | [[Random Walk]], [[Substitution Matrix]] |
| Significance | Formulas for the significance of segments with high aggregate score: $\lambda$ is the positive solution of $\sum_{i,j} p_ip_j e^{\lambda s_{ij}} = 1$, and the expected number of segments scoring at least $S$ is about $Kmn\,e^{-\lambda S}$ | [[E-Value]], [[Extreme Value Distribution]], [[BLAST]] |
| Composition | Letter composition of high-scoring segments, used to choose scoring systems that are optimal for a given kind of pattern | [[Substitution Matrix]] |
| Applications | High-scoring segments with unusual features in protein sequences | [[Sequence Analysis]] |

Cited in [[Random Walk]].

## How to use it

- L3: after [[Random Walk]] (drift and hitting probabilities), read the statement of the main results; compute $\lambda$ for a simple DNA scoring scheme yourself.
- M1: with [[Altschul 1991 - Amino Acid Substitution Matrices from an Information Theoretic Perspective]] for the link between scoring matrices and target frequencies, and later papers on the statistics of gapped alignments.

## Caveats

- Ungapped segments only; the statistics of gapped alignments were studied later, largely by simulation.
- Verified in this pass: authors, title, journal, volume, issue, pages, year, DOI, PMID, PMC identifier and the abstract (precise formulas for the significance of high-scoring regions; composition of high-scoring segments; optimal scoring; protein applications). The negative-expected-score requirement, the equation for $\lambda$ and the $Kmn\,e^{-\lambda S}$ form were checked against secondary descriptions (NCBI's BLAST statistics tutorial, lecture material and implementations), not line by line in the paper.
- A 1993 companion paper by the same authors extends the theory to sums of several high-scoring segments.
