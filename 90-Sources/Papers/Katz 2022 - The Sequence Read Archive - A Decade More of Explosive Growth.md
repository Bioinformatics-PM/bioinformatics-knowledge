---
aliases:
  - SRA 2022 update
tags:
  - type/source
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Kenneth Katz
journal: Nucleic Acids Research
year: 2022
url: "https://pmc.ncbi.nlm.nih.gov/articles/PMC8728234"
access: free
---

# Katz 2022 - The Sequence Read Archive - A Decade More of Explosive Growth

> [!abstract]
> NCBI's database-issue update on the Sequence Read Archive, describing its growth and the two-year effort that made SRA data and metadata available on two commercial cloud platforms.

## Why this source

It is the primary statement, by the archive itself, of how the largest public repository of raw sequencing reads moved to the cloud: where the data are, how the metadata can be queried, and which files are freely accessible there.

## Coverage

Citation: Katz K, et al. "The Sequence Read Archive: a decade more of explosive growth". *Nucleic Acids Research* 50(D1):D387-D390 (2022; online November 2021). PMC8728234.

| Part | Content | Vault notes |
|---|---|---|
| Growth | Data volume growth over the decade | [[Data Repository]] |
| Cloud | SRA data replicated on Google Cloud Platform and Amazon Web Services; metadata queryable with BigQuery and Athena; normalized "SRA original" files with free access through the AWS Registry of Open Data; supported by the NIH STRIDES Initiative | [[Cloud Computing]] |

## How to use it

- L2: read the cloud section before fetching public reads for a project; it explains why computing next to the data can avoid downloading them.

## Caveats

- Describes the situation in 2021; access paths and file formats evolve, so check the current SRA documentation.
- Only the first author is listed here; the url is the PMC record (the DOI was not checked in this pass). Verified in this pass: title, journal, volume, issue, pages, PMC record and the cloud statements.
