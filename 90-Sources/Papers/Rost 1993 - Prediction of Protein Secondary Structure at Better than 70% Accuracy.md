---
aliases:
  - PHD paper
  - Rost and Sander 1993
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L3
kind: paper
tier: S
authors:
  - Burkhard Rost
  - Chris Sander
journal: Journal of Molecular Biology
year: 1993
url: "https://doi.org/10.1006/jmbi.1993.1413"
access: partial
---

# Rost 1993 - Prediction of Protein Secondary Structure at Better than 70% Accuracy

> [!abstract]
> The PHD paper: neural networks fed with multiple sequence alignment profiles instead of single sequences, the step that took three-state secondary structure prediction above 70 % accuracy.

## Why this source

It marks the change of generation in secondary structure prediction: the main information gain came from evolutionary information, the residue frequencies of aligned homologs, rather than from a better reading of one sequence. Every later profile-based predictor, including [[Jones 1999 - Protein Secondary Structure Prediction Based on Position-Specific Scoring Matrices]], follows this idea.

## Coverage

Citation: Rost B, Sander C. "Prediction of protein secondary structure at better than 70% accuracy". *Journal of Molecular Biology* 232(2):584-599 (1993). doi:10.1006/jmbi.1993.1413.

| Part | Content | Vault notes |
|---|---|---|
| Input | Profiles from multiple sequence alignments of homologous proteins | [[Secondary Structure Prediction]], [[Multiple Sequence Alignment]] |
| Model | Neural networks | [[Secondary Structure Prediction]], [[Neural Network]] |
| Result | Three-state accuracy above 70 %, as stated in the title | [[Secondary Structure Prediction]] |

## How to use it

- **L3**: read it for the argument that profiles carry structural information, then compare with PSIPRED's use of PSI-BLAST matrices.

## Caveats

- Verified in this pass: authors, title, journal, volume, issue, pages, year and DOI (citing records), and its subject (multiple sequence alignments and neural networks, indexing keywords). The abstract and full text were not read; the vault cites the paper only for these points.
