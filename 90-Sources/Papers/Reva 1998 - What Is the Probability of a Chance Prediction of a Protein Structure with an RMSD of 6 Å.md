---
aliases:
  - Reva 1998
tags:
  - type/source
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Boris A. Reva
  - Alexei V. Finkelstein
  - Jeffrey Skolnick
journal: Folding & Design
year: 1998
url: "https://doi.org/10.1016/S1359-0278(98)00019-4"
access: partial
---

# Reva 1998 - What Is the Probability of a Chance Prediction of a Protein Structure with an RMSD of 6 Å

> [!abstract]
> A statistical study of RMSD between unrelated compact protein structures, showing that the RMSD expected by chance grows with chain size and estimating how many random structures one would need to reach 6 Å.

## Why this source

It turns "is 6 Å good?" into a quantitative question: the meaning of an RMSD value depends on the length of the chains compared. It is the reference for the length dependence of RMSD discussed in [[Root-Mean-Square Deviation]].

## Coverage

Citation: Reva BA, Finkelstein AV, Skolnick J. "What is the probability of a chance prediction of a protein structure with an rmsd of 6 Å?". *Folding & Design* 3(2):141-147 (1998). doi:10.1016/S1359-0278(98)00019-4.

| Part | Content | Vault notes |
|---|---|---|
| Data | RMSD between the native structures of 142 proteins and compact structures obtained by threading them onto 364 non-homologous structures | [[Root-Mean-Square Deviation]], [[Protein Threading]] |
| Distribution | RMSD distributions of Gaussian form; average RMSD approximately proportional to the radius of gyration | [[Root-Mean-Square Deviation]] |
| Estimate | About $10^4$ to $10^5$ protein-like structures needed to reach 6 Å by chance for chains of 60-80 residues, $10^{11}$ to $10^{12}$ for 160-200 residues | [[Root-Mean-Square Deviation]], [[Protein Structure Prediction]] |
| Conclusion | Reaching 6 Å by chance is so improbable that a prediction at that level should be considered quite successful | [[Structure Model Quality Assessment]] |

Cited in [[Root-Mean-Square Deviation]].

## How to use it

- L2: read the abstract after the Core of [[Root-Mean-Square Deviation]].
- L3: compare its conclusion with length-normalized scores ([[TM-Score]]).

## Caveats

- Verified in this pass (web search): authors, journal, volume, issue, pages, DOI and the abstract's numbers above. Full text not read; figures and methods details are not cited.
