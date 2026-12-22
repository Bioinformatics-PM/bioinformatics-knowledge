---
aliases:
  - Chou-Fasman
  - Chou and Fasman 1974
  - Chou-Fasman method
tags:
  - type/source
  - domain/bioinformatics
  - domain/chemistry
  - level/L2
kind: paper
tier: S
authors:
  - Peter Y. Chou
  - Gerald D. Fasman
journal: Biochemistry
year: 1974
url: "https://doi.org/10.1021/bi00699a002"
access: partial
---

# Chou 1974 - Prediction of Protein Conformation

> [!abstract]
> The paper of the Chou-Fasman method: residue conformational parameters counted in proteins of known structure, and rules that locate helix and strand nuclei from local clusters of favourable residues and extend them until unfavourable residues stop them.

## Why this source

It is the classic first-generation secondary structure predictor, built on single-residue statistics. Studying it shows what residue preferences can and cannot do, and why later methods added windows, evolutionary profiles and machine learning.

## Coverage

Citation: Chou PY, Fasman GD. "Prediction of protein conformation". *Biochemistry* 13(2):222-245 (1974). doi:10.1021/bi00699a002.

| Part | Content | Vault notes |
|---|---|---|
| Conformational parameters | Helix, strand and coil preferences of each amino acid, from proteins of known structure | [[Secondary Structure Prediction]], [[Protein Secondary Structure]] |
| Prediction rules | Local clusters of helix or strand formers define nucleation sites, which are extended toward both termini according to the averaged parameters | [[Secondary Structure Prediction]] |

## How to use it

- **L2**: learn the idea (preferences, nucleation, extension) and implement a simplified window version on a toy sequence ([[Secondary Structure Prediction#Computational representation]]).
- **L3**: compare its logic with profile-based predictors ([[Jones 1999 - Protein Secondary Structure Prediction Based on Position-Specific Scoring Matrices]]).

## Caveats

- Verified in this pass: authors, title, journal, volume, issue, pages, year and DOI (several citing records); the principle of nucleation from local clusters of formers and extension (secondary descriptions). The exact numerical rules (window lengths, thresholds) and the parameter table were not verified and are not cited from it.
- Accuracy figures for the method vary between sources (the authors' own retrospective estimate is high); do not quote one without a source that measured it on a stated test set.
