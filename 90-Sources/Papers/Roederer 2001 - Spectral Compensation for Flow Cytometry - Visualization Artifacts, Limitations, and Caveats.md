---
aliases:
  - Roederer 2001
tags:
  - type/source
  - domain/biology
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Roederer M
journal: Cytometry
year: 2001
url: "https://doi.org/10.1002/1097-0320(20011101)45:3<194::AID-CYTO1163>3.0.CO;2-C"
access: paid
---

# Roederer 2001 - Spectral Compensation for Flow Cytometry - Visualization Artifacts, Limitations, and Caveats

> [!abstract]
> The reference paper on fluorescence compensation in multicolour flow cytometry: what compensation does, the display artifacts it creates, and the controls needed to gate compensated data.

## Why this source

Compensation is the linear-algebra step behind every multicolour gating plot, and its artifacts are a classic source of wrong conclusions. This paper is the standard citation for both, and for the fluorescence-minus-one (FMO) control.

## Coverage

Citation: Roederer M. "Spectral compensation for flow cytometry: visualization artifacts, limitations, and caveats". *Cytometry* 45(3):194-205 (2001).

| Part | Content | Vault notes |
|---|---|---|
| Compensation | Correcting the spillover of each dye's emission into other detectors | [[Flow Cytometry]], [[Inverse Matrix]] |
| Artifacts | Compensated data displayed on logarithmic axes produce visualization artifacts that can be misread, for example as "undercompensation" | [[Flow Cytometry]], [[Data Visualization]] |
| Controls | Fluorescence-minus-one (FMO) controls to identify positive cells in fully stained samples | [[Flow Cytometry]] |

## How to use it

- L2: the compensation principle and the FMO control, with the gating section of [[Flow Cytometry]].
- L3: the artifacts section, before analysing multicolour data computationally.

## Caveats

- Written for conventional (filter-based) cytometers; the same reasoning extends to spectral unmixing.
- Verified in this pass: author, title, journal, volume, issue, pages, year, DOI, the abstract's statements on visualization artifacts and "undercompensation", and the mention of FMO controls. Section-level details were not re-read in the full text: cite at article level.
