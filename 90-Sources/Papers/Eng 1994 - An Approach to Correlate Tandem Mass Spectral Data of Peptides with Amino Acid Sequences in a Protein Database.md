---
aliases:
  - SEQUEST paper
  - Eng, McCormack and Yates 1994
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Jimmy K. Eng
  - Ashley L. McCormack
  - John R. Yates III
journal: Journal of the American Society for Mass Spectrometry
year: 1994
url: "https://doi.org/10.1016/1044-0305(94)80016-2"
access: partial
---

# Eng 1994 - An Approach to Correlate Tandem Mass Spectral Data of Peptides with Amino Acid Sequences in a Protein Database

> [!abstract]
> The SEQUEST paper: uninterpreted MS/MS spectra of peptides are identified by converting each database sequence into its predicted fragmentation pattern and scoring how well it matches the observed fragment ions.

## Why this source

The founding paper of MS/MS database search, the approach that underlies shotgun proteomics. It is the reference for the idea that a theoretical spectrum is generated from every candidate sequence and compared with the observed one.

## Coverage

Citation: Eng JK, McCormack AL, Yates JR III. *Journal of the American Society for Mass Spectrometry* 5(11):976-989 (1994).

| Part | Content | Vault notes |
|---|---|---|
| Method | Converts the amino acid sequences of a protein database (Genpept) into fragmentation patterns that are matched against the fragment ions of uninterpreted tandem mass spectra obtained by low-energy (10-50 eV) collisions | [[Theoretical Spectrum]], [[Peptide-Spectrum Match]] |
| Scoring | A fast preliminary score (Sp) selects candidates, which are then scored by cross-correlation of the observed and predicted spectra (XCorr) | [[Peptide-Spectrum Match]] |

## How to use it

- L3: read the method with [[Theoretical Spectrum]] and [[Peptide-Spectrum Match]].
- M1: compare XCorr with later probabilistic scores and their calibration.

## Caveats

- Verified in this pass: authors, title, journal, volume, pages, year, DOI and the method row (search-engine extracts of the abstract). The scoring row (Sp, then XCorr) is described by later papers about SEQUEST, not checked in the 1994 text; the number of candidates passed from Sp to XCorr was not verified. Cite at article level.
- SEQUEST evolved after 1994; later versions and reimplementations differ from the original.
