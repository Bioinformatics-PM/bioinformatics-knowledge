---
aliases:
  - Pfaffl method
  - Efficiency-corrected relative quantification
tags:
  - type/source
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Michael W. Pfaffl
journal: Nucleic Acids Research
year: 2001
url: "https://doi.org/10.1093/nar/29.9.e45"
access: free
---

# Pfaffl 2001 - A New Mathematical Model for Relative Quantification in Real-Time RT-PCR

> [!abstract]
> The efficiency-corrected alternative to the $2^{-\Delta\Delta C_T}$ method: the expression ratio of a target gene, normalized to a reference gene, is computed from the amplification efficiency of each assay and the crossing-point difference between a sample and a control.

## Why this source

The $2^{-\Delta\Delta C_T}$ method assumes that both assays double their product every cycle ([[Livak 2001 - Analysis of Relative Gene Expression Data Using Real-Time Quantitative PCR]]). Pfaffl's model drops that assumption: each gene keeps its own measured efficiency, and no calibration curve is needed for the samples themselves. It is the usual citation for efficiency-corrected relative quantification.

## Coverage

Citation: Pfaffl MW. "A new mathematical model for relative quantification in real-time RT-PCR". *Nucleic Acids Research* 29(9):e45 (1 May 2001). doi:10.1093/nar/29.9.e45. PubMed 11328886. Free at PMC55695.

| Part | Content | Vault notes |
|---|---|---|
| Model | Relative expression ratio from the real-time PCR efficiencies and the crossing-point deviation of an unknown sample versus a control, normalized to a reference gene, without a calibration curve | [[Quantitative Polymerase Chain Reaction]] |
| Efficiency | Per-cycle amplification $E = 10^{-1/\text{slope}}$ from the slope of a dilution series | [[Exponential Growth]], [[Linear Regression]] |
| Application | Reference-gene control levels to standardize runs for RNA integrity, loading and inter-PCR variation; reproducibility reported on LightCycler instruments | [[Quantitative Polymerase Chain Reaction]] |

## How to use it

- L2: derive the ratio yourself from $N_c = N_0 (1 + E)^c$ ([[Exponential Growth]]), then compare with the paper's formula.
- Notation: Pfaffl's $E$ is the amplification factor per cycle (2 for perfect doubling); the vault writes it $1 + E$, with $E$ the efficiency (1 for perfect doubling).

## Caveats

- Verified in this pass (web search): author, title, journal, volume, issue, article number, date, DOI, PubMed and PMC identifiers, the abstract's description of the model (efficiencies and crossing-point deviation, no calibration curve), the efficiency equation from the slope, and the use of control levels for standardization. The final ratio equation was not read in the full text; the vault derives it.
