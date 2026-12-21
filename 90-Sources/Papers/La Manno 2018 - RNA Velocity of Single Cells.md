---
aliases:
  - La Manno 2018
  - RNA velocity paper
  - velocyto paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/biology
  - level/M1
kind: paper
tier: S
authors:
  - Gioele La Manno
  - Ruslan Soldatov
  - Amit Zeisel
  - et al.
  - Sten Linnarsson
  - Peter V. Kharchenko
journal: Nature
year: 2018
url: "https://doi.org/10.1038/s41586-018-0414-6"
access: free
---

# La Manno 2018 - RNA Velocity of Single Cells

> [!abstract]
> The paper that introduced RNA velocity: from the unspliced and spliced mRNA reads of a single-cell RNA-seq experiment, a first-order kinetic model of transcription, splicing and degradation estimates where each cell's expression is heading.

## Why this source

It is the primary reference for RNA velocity. Standard single-cell RNA-seq protocols capture intronic (unspliced) reads as a by-product: across the SMART-seq2, STRT/C1, inDrop and 10x Chromium datasets the authors examined, 15-25 % of reads contained unspliced intronic sequence. A kinetic model in which the time derivative of spliced mRNA (the RNA velocity) depends on the balance between unspliced and spliced abundance, with rates for transcription ($\alpha$), splicing ($\beta$) and degradation ($\gamma$), turns these counts into a predicted future state of each cell on a time scale of hours. The method was validated, among other systems, on the differentiation of chromaffin cells from Schwann cell precursors in the E12.5 mouse.

## Coverage

Citation: La Manno G, Soldatov R, Zeisel A, et al. (corresponding authors Linnarsson S, Kharchenko PV). "RNA velocity of single cells". *Nature* 560(7719):494-498 (2018). Full text free in PubMed Central (PMC6130801).

| Part | Content | Vault notes |
|---|---|---|
| Observation | 15-25 % unspliced reads in common scRNA-seq protocols | [[Single-Cell RNA Sequencing]], [[RNA Processing]] |
| Model | Unspliced $u$ and spliced $s$ mRNA: $du/dt = \alpha - \beta u$, $ds/dt = \beta u - \gamma s$; velocity $ds/dt$ | [[Linear Differential Equation]], [[RNA Velocity]] |
| Validation | Chromaffin differentiation (E12.5 mouse) and other systems; predictions on a time scale of hours | [[RNA Velocity]], [[Trajectory Inference]] |

## How to use it

- M1: read the main text and the model description in the Methods and Supplementary Information, after [[Linear Differential Equation]] and [[Single-Cell RNA Sequencing]].
- Re-derive the steady-state relation between $u$ and $s$ before reading how the degradation rate is estimated.

## Caveats

- Verified in this pass: title, journal, volume, issue, pages, year, DOI, first and corresponding authors, the 15-25 % unspliced fraction, the naming of the three rates, the chromaffin validation and the time scale of hours. The two equations are the model as usually written; the search did not display them verbatim, so check them against the paper's Methods.
- The model assumes rates that are constant for each gene and shared by the cells compared; where these assumptions fail, velocities can be misleading.
