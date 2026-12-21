---
aliases:
  - Johnson et al. 2019
  - Full-length 16S evaluation
tags:
  - type/source
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Jethro S. Johnson
  - George M. Weinstock
journal: Nature Communications
year: 2019
url: "https://doi.org/10.1038/s41467-019-13036-1"
access: free
---

# Johnson 2019 - Evaluation of 16S rRNA Gene Sequencing for Species and Strain-Level Microbiome Analysis

> [!abstract]
> Compares short sub-regions of the 16S rRNA gene with the full-length gene for classifying bacteria, in silico and with long-read sequencing of mock and real communities.

## Why this source

An open-access, quantitative answer to the practical question behind every amplicon survey: how much taxonomic resolution is lost by sequencing one variable region instead of the whole gene, and what the several copies of the gene in one genome add.

## Coverage

Citation: Johnson JS, et al., Weinstock GM. "Evaluation of 16S rRNA gene sequencing for species and strain-level microbiome analysis". *Nature Communications* 10:5029 (2019). doi:10.1038/s41467-019-13036-1. Free at PMC6834636.

| Part | Content | Vault notes |
|---|---|---|
| Gene structure | The gene is about 1,500 bp; its hypervariable regions, nine by the conventional V1 to V9 numbering, alternate with highly conserved stretches that serve as universal primer sites | [[16S Ribosomal RNA]], [[Polymerase Chain Reaction]] |
| Sub-regions | Short-read sequencing of variable sub-regions cannot reach the resolution of the full (about 1,500 bp) gene; in silico, V4 performed worst, with 56% of amplicons failing to match their sequence of origin confidently at species level | [[16S Ribosomal RNA]], [[Amplicon Sequencing]] |
| Copy variants | Intragenomic 16S copy variants are highly prevalent in taxa isolated from the human gut; full-length platforms resolve substitutions (not indels) between copies | [[16S Ribosomal RNA]], [[Amplicon Sequence Variant]] |
| Claim | Treating full-length intragenomic copy variants appropriately can give species- and strain-level resolution | [[Taxonomic Classification]], [[Long-Read Sequencing]] |

Cited in [[16S Ribosomal RNA]].

## How to use it

- L2: read the abstract and the first results figure after [[16S Ribosomal RNA]].
- L3: read the copy-variant analysis before building an [[Amplicon Sequence Variant]] pipeline.

## Caveats

- The resolution figures depend on the reference database and the classifier used in 2019.
- The gene-structure row (nine hypervariable regions, conserved primer sites, the V1-V2, V3-V4 and V4 sub-regions used by short-read platforms) was verified by a separate search of the amplicon literature (PMC reviews), not read inside this paper; the paper itself was checked for the full-length comparison and the copy variants.
- Verified in this pass (web search of the PMC and publisher records): journal, volume, article number, year, DOI, PMC record, and the results above (abstract and results snippets). Author list abbreviated: the first author's surname was checked; his given names and the senior author are recalled, consistent with the institutional records (The Jackson Laboratory, Oxford) returned by the search.
