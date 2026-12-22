---
aliases:
  - SPDI
  - Sequence Position Deletion Insertion
tags:
  - type/source
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - J. Bradley Holmes
journal: Bioinformatics
year: 2020
url: "https://doi.org/10.1093/bioinformatics/btz856"
access: free
---

# Holmes 2020 - SPDI - Data Model for Variants and Applications at NCBI

> [!abstract]
> The paper that defines SPDI, NCBI's four-attribute data model of a sequence variant (sequence, position, deletion, insertion) in interbase coordinates, and the services that convert it to and from HGVS and VCF.

## Why this source

VCF and HGVS were designed for files and for people; SPDI was designed as a minimal data model, with positions between bases so that an insertion is simply a deletion of length zero. It also separates a variant's contextual representation from a canonical one used as an identifier, which is the normalization problem seen from a database.

## Coverage

Citation: Holmes JB, Moyer E, Phan L, Maglott D, Kattman B. "SPDI: data model for variants and applications at NCBI". *Bioinformatics* 36(6):1902-1907 (2020). doi:10.1093/bioinformatics/btz856. PMID 31738401. Preprint: bioRxiv doi:10.1101/537449.

| Part | Content | Vault notes |
|---|---|---|
| Data model | Four attributes: sequence, position, deletion, insertion; applies to nucleotide and protein variants | [[Genetic Variant]] |
| Coordinates | Positions are boundaries between residues; insertions are variants with a zero-length deletion | [[Genetic Variant]], [[Genomic Coordinate System]] |
| Normalization | Contextual Allele from the Variant Overprecision Correction Algorithm (VOCA); one contextual representation chosen deterministically as the Canonical Allele representative | [[Variant Normalization]] |
| Services | NCBI web services that convert among HGVS, VCF and SPDI | [[Variant Nomenclature]] |

## How to use it

- L2: read the data model and the boundary coordinates with [[Genetic Variant]].
- L3: read the normalization section with [[Variant Normalization]], to compare a database's canonical form with VCF left alignment.

## Caveats

- Verified in this pass (web search): title, journal, volume, issue, pages, year, DOI, PMID, preprint, the four attributes, boundary coordinates and zero-length deletions, the names of the contextual and canonical alleles and VOCA, and the conversion services. Author list from the bibliographic record; the exact string syntax of SPDI and the details of VOCA were not read in the paper.
