---
aliases:
  - HYDROPRO paper
  - García de la Torre 2000
tags:
  - type/source
  - domain/physics
  - domain/bioinformatics
  - level/L3
  - level/M1
kind: paper
tier: A
authors:
  - José García de la Torre
  - María L. Huertas
  - Beatriz Carrasco
journal: Biophysical Journal
year: 2000
url: "https://doi.org/10.1016/S0006-3495(00)76630-6"
access: free
---

# Garcia de la Torre 2000 - Calculation of Hydrodynamic Properties of Globular Proteins from Their Atomic-Level Structure

> [!abstract]
> The primary reference for HYDROPRO, a program that predicts the hydrodynamic properties of a protein from the atomic coordinates of its structure with a bead model.

## Why this source

It connects structure files to solution experiments: a PDB entry goes in, predicted diffusion and related hydrodynamic quantities come out, ready to compare with measurements. It is the standard citation when such predictions are used to test an oligomeric state or a structural model.

## Coverage

Citation: García de la Torre J, Huertas ML, Carrasco B. "Calculation of hydrodynamic properties of globular proteins from their atomic-level structure." *Biophysical Journal* 78(2):719-730 (2000). doi:10.1016/S0006-3495(00)76630-6. Free full text on PubMed Central (PMC1300675).

| Part | Content | Vault notes |
|---|---|---|
| Model | Atomic coordinates are turned into a primary hydrodynamic model in which each non-hydrogen atom is replaced by a spherical element of fixed radius | [[Stokes-Einstein Relation]] |
| Calibration | The element radius fitted against experimental data is close to 3 Å; predictions agree with experiment within its error | [[Stokes-Einstein Relation]] |
| Program | Primary reference for HYDROPRO up to version 7C; later versions keep the same fundamentals | [[Protein Structure]] |

## How to use it

- L3: read the introduction and the model section after [[Stokes-Einstein Relation]] to see why a bead model improves on a single sphere.
- M1: use HYDROPRO on a structure and compare with a measured diffusion or sedimentation coefficient; see the later HYDROPRO paper (2011) for residue-level models.

## Caveats

- Verified in this pass by web search: authors, title, journal, volume, pages, year, DOI, the bead model with non-hydrogen atoms, the fitted element radius close to 3 Å and the program's version history from its distribution page. The full text was not read.
- Designed for rigid globular proteins; flexible or disordered regions are outside the model.
