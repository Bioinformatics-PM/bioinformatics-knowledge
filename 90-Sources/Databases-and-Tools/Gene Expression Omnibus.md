---
aliases:
  - GEO
  - NCBI GEO
tags:
  - type/source
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: database
tier: A
authors:
  - Emily Clough
  - et al.
institution: NCBI
year: 2024
edition:
url: "https://www.ncbi.nlm.nih.gov/geo/info/overview.html"
access: free
---

# Gene Expression Omnibus

> [!abstract]
> NCBI's public archive for functional genomics data (gene expression and epigenomics, from arrays and sequencing), organized as Platform, Sample and Series records with stable GPL, GSM and GSE accessions.

## Why this source

GEO is where most published expression studies deposit their processed data, and the GSE accession in a paper's data availability statement is the usual entry point for a reanalysis. Its record model (platform, sample, series) is also a clear example of structural metadata.

## Coverage

Key publication: Clough E, et al. "NCBI GEO: archive for gene expression and epigenomics data sets: 23-year update". *Nucleic Acids Research* 52(D1):D138-D144 (2024; online 2 November 2023). doi:10.1093/nar/gkad965. PubMed 37933855. Its abstract presents the current status of GEO and recent developments, including consistently computed gene expression count matrices for thousands of RNA-seq studies and new interactive plots in GEO2R.

| Part | Content | Vault notes |
|---|---|---|
| GEO overview page, record types | Platform (GPL): essentially a list of probes defining what can be detected; Sample (GSM): the biological material and the protocols applied to it, referencing exactly one Platform and possibly included in several Series; Series (GSE): related Samples grouped into one experiment; each record gets a unique, stable accession | [[Data Repository]], [[Metadata]] |
| NCBI Handbook, GEO chapter | Some components of GEO submissions are brokered to other NCBI databases: original next-generation sequence reads to SRA, study descriptions to BioProject | [[Data Repository]], [[Data Submission]] |
| 2024 update | Count matrices computed by GEO for RNA-seq studies; GEO2R plots | [[Data Repository]], [[Count Matrix]] |

Cited in [[Data Repository]].

## How to use it

- L2: open the GSE record cited by an RNA-seq paper, list its GSM samples and their platform, and find the linked SRA runs.
- L3: compare the authors' processed data with GEO's own count matrix for the same study before reanalysis.

## Caveats

- Record types and submission rules evolve; check the current submission guidelines before depositing.
- Verified in this pass (web search): the 2024 update (title, journal, volume, issue, pages, DOI, PubMed record, abstract statements), the Platform, Sample and Series definitions on the overview page, and the brokering of reads to SRA and of study descriptions to BioProject in the NCBI Handbook. The first author is from the citation used in the search; the full author list was not displayed and is not given here.
