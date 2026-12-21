---
aliases:
  - ATAC-seq paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/biology
  - level/L3
kind: paper
tier: A
authors:
  - Jason D. Buenrostro
  - Paul G. Giresi
  - Lisa C. Zaba
  - Howard Y. Chang
  - William J. Greenleaf
journal: Nature Methods
year: 2013
url: "https://doi.org/10.1038/nmeth.2688"
access: free
---

# Buenrostro 2013 - Transposition of Native Chromatin for Fast and Sensitive Epigenomic Profiling

> [!abstract]
> The paper that introduced ATAC-seq: the Tn5 transposase inserts sequencing adaptors into accessible chromatin, so a two-step protocol on 500 to 50,000 cells maps open chromatin, factor footprints and nucleosome positions.

## Why this source

ATAC-seq became the default assay of chromatin accessibility because it needs few cells and little time. The paper explains why it works (Tn5 reaches accessible DNA, steric hindrance blocks it elsewhere) and what the fragments reveal, which is the biological basis of [[ATAC-Seq]] analysis.

## Coverage

Citation: Buenrostro JD, Giresi PG, Zaba LC, Chang HY, Greenleaf WJ. "Transposition of native chromatin for fast and sensitive epigenomic profiling of open chromatin, DNA-binding proteins and nucleosome position". *Nature Methods* 10(12):1213-1218 (December 2013). doi:10.1038/nmeth.2688. PMID 24097267. Free author manuscript at PMC3959825.

| Part | Content | Vault notes |
|---|---|---|
| Method | In vitro transposition of sequencing adaptors into native chromatin; two-step protocol with 500 to 50,000 cells | [[ATAC-Seq]] |
| Principle | Tn5 integrates adaptors into accessible chromatin; steric hindrance in less accessible chromatin makes insertion less likely | [[Chromatin]] |
| Readouts | Open chromatin, DNA-binding proteins, individual nucleosomes and chromatin compaction at nucleotide resolution | [[Chromatin]], [[Transcription Factor]] |

Cited in [[Chromatin]] and [[Enhancer]].

## How to use it

- L3: read the abstract and the first figure after [[Chromatin]], before [[ATAC-Seq]].

## Caveats

- Protocol details (Tn5 batch, cell lysis, mitochondrial reads) were improved in later versions; check current protocols.
- Verified in this pass: authors, title, journal, volume, issue, pages, date, DOI, PMID and the abstract findings listed above. The PMC identifier is as shown in search results; an earlier preprint version carries a different title.
