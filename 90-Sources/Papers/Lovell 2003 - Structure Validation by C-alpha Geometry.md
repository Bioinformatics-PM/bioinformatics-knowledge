---
aliases:
  - Lovell et al. 2003
  - "Structure validation by Cα geometry: φ,ψ and Cβ deviation"
  - MolProbity Ramachandran contours
tags:
  - type/source
  - domain/bioinformatics
  - domain/chemistry
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Simon C. Lovell
  - Ian W. Davis
  - W. Bryan Arendall III
  - Paul I. W. de Bakker
  - J. Michael Word
  - Michael G. Prisant
  - Jane S. Richardson
  - David C. Richardson
journal: "Proteins: Structure, Function, and Bioinformatics"
year: 2003
url: "https://doi.org/10.1002/prot.10286"
access: partial
---

# Lovell 2003 - Structure Validation by C-alpha Geometry

> [!abstract]
> The paper that rebuilt the Ramachandran plot from high-quality structures, with separate favored and allowed regions for general residues, glycine, proline and pre-proline, and added the Cβ deviation as a second backbone-geometry check.

## Why this source

The original plot was a steric calculation ([[Ramachandran 1963 - Stereochemistry of Polypeptide Chain Configurations]]). This paper replaced it with contours drawn from carefully filtered experimental data, the basis of the Ramachandran analysis in MolProbity validation reports. It is the reference for what "favored", "allowed" and "outlier" mean in a validation report.

## Coverage

Citation: Lovell SC, Davis IW, Arendall WB 3rd, de Bakker PIW, Word JM, Prisant MG, Richardson JS, Richardson DC. "Structure validation by Cα geometry: φ,ψ and Cβ deviation". *Proteins* 50(3):437-450 (2003). doi:10.1002/prot.10286. PMID 12557186.

| Part | Content | Vault notes |
|---|---|---|
| Reference data | 81,234 non-Gly, non-Pro, non-prePro residues with B < 30 from 500 high-resolution proteins | [[Ramachandran Plot]] |
| General-case plot | Sharp boundaries at the critical edges; clear separation between empty areas and areas that are allowed but disfavored | [[Ramachandran Plot]] |
| γ-turn region | The conformation near φ = +75°, ψ = −60°, counted as forbidden by common validation programs, occurs in well-ordered parts of good structures | [[Ramachandran Plot]] |
| Special residues | Favored and allowed regions also defined for Gly (more permissive, less accurately determined), Pro and pre-Pro | [[Ramachandran Plot]] |
| Cβ deviation | A measure of incompatibility between side chain and backbone, caused by misfit conformations or inappropriate refinement restraints | [[Ramachandran Plot]], [[Structure Model Quality Assessment]] |

## How to use it

- **L2**: read the abstract after [[Ramachandran Plot]], then look at the Ramachandran section of a validation report of a structure from the [[RCSB Protein Data Bank]].
- **L3**: compare its general, Gly, Pro and pre-Pro plots with the residues of a model you built or predicted ([[Structure Model Quality Assessment]]).

## Caveats

- Verified in this pass: authors, title, journal, volume, issue, pages, year, DOI and PMID; the size and filtering of the reference data, the separate residue classes, the γ-turn remark and the Cβ deviation (abstract and indexing records). MolProbity reports label their favored regions as the 98 % level (validation course material and example reports); the exact percentage enclosed by the allowed contour was not verified.
- Validation software evolves after the paper: when comparing reports, note the program and version that produced each one.
