---
aliases:
  - Blainey et al. 2014
  - Points of Significance - Replication
tags:
  - type/source
  - domain/statistics
  - domain/scientific-practice
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Paul Blainey
  - Martin Krzywinski
  - Naomi Altman
journal: Nature Methods
year: 2014
url: "https://doi.org/10.1038/nmeth.3091"
access: partial
---

# Blainey 2014 - Points of Significance - Replication

> [!abstract]
> A two-page *Nature Methods* column on replication in multilevel designs: technical replication reveals technical variation, while biological replication is required for biological inference.

## Why this source

The "Points of Significance" columns explain one statistical idea per issue with simulations and figures, for experimental biologists. This one simulates a multilevel design (the expression of one gene measured in liver cells of mice, with three levels of replication: animals, cells and measurements) and shows how variation at each level reaches the estimate and why replicates at the right level matter more than many replicates ("quality is often more important than quantity").

## Coverage

Citation: Blainey P, Krzywinski M, Altman N. "Points of significance: Replication". *Nature Methods* 11(9):879-880 (2014). doi:10.1038/nmeth.3091.

| Part | Content | Vault notes |
|---|---|---|
| Levels | Replication at the level of animals, cells and measurements, simulated | [[Biological Replicate]], [[Technical Replicate]], [[Experimental Unit]] |
| Message | Technical replicates measure technical variation; biological replicates are needed to generalize | [[Biological Replicate]], [[Pseudoreplication]] |

## How to use it

- L2: read it with [[Sampling Distribution#Which replicates count: variance components]], then redo its three-level simulation in Python.
- L3: use its logic to allocate a fixed budget between animals, cells and repeated measurements.

## Caveats

- Paywalled at the journal; author copies circulate on course pages.
- Verified in this pass (web search): authors, title, journal, volume, issue, pages, year, DOI (from the bibliographic index), the subtitle, the three-level single-cell mouse liver example, and the summary sentence on technical versus biological replication. Figures and formulas were not checked.
