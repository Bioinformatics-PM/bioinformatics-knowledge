---
aliases:
  - PRIDE
  - PRIDE Archive
  - PRoteomics IDEntifications database
tags:
  - type/source
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: database
tier: A
authors:
  - Yasset Perez-Riverol
  - Juan Antonio Vizcaíno
  - et al.
institution: EMBL-EBI
year: 2025
edition:
url: "https://www.ebi.ac.uk/pride/"
access: free
---

# PRIDE Database

> [!abstract]
> EMBL-EBI's repository for mass spectrometry-based proteomics data, a founding member of the ProteomeXchange consortium, where datasets receive a PXD identifier.

## Why this source

The proteomics counterpart of SRA and GEO: when a paper reports protein identifications or quantities, its raw spectra and results are expected in PRIDE or another ProteomeXchange member, under a PXD accession that a reanalysis starts from.

## Coverage

Key publication: Perez-Riverol Y, Vizcaíno JA, et al. "The PRIDE database at 20 years: 2025 update". *Nucleic Acids Research* 53(D1):D543-D553 (2025; online 4 November 2024). doi:10.1093/nar/gkae1011.

| Part | Content | Vault notes |
|---|---|---|
| 2025 update, abstract | The world's leading mass spectrometry-based proteomics data repository and one of the founding members of ProteomeXchange; about 534 datasets submitted per month on average over the preceding three years; an open-source LLM-based chatbot; better support for crosslinking datasets; support for the SDRF-Proteomics sample metadata format, ProForma 2.0 and Universal Spectrum Identifiers | [[Data Repository]], [[Metadata]] |
| ProteomeXchange and PRIDE submission documentation (via search) | Every dataset submitted to a ProteomeXchange resource receives a universal identifier of the form `PXD` followed by six digits; PRIDE submitters provide the raw files, the processed result files and metadata for each dataset | [[Data Repository]], [[Data Submission]] |

Cited in [[Data Repository]].

## How to use it

- L2: find the PXD accession of a proteomics paper you read, and list which raw and result files are in the dataset.
- L3: read the SDRF-Proteomics format before submitting, so that sample metadata are machine-readable ([[Metadata]]).

## Caveats

- Monthly submission figures are averages for the period covered by the 2025 update; quote them with their date.
- Details of submission types and accepted result formats have changed over the years; check the current submission guidelines.
- Verified in this pass (web search): the 2025 paper (authors listed, journal, volume, pages, dates, DOI, abstract statements), the PXD identifier format and the raw files, results and metadata requirement (from ProteomeXchange and PRIDE papers and the PRIDE submission tutorial as shown in search results).
