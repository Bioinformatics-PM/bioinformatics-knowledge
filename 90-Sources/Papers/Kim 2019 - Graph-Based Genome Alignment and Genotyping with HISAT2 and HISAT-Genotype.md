---
aliases:
  - HISAT2 paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L3
  - level/M1
kind: paper
tier: A
authors:
  - D. Kim
  - J. M. Paggi
  - C. Park
  - C. Bennett
  - S. L. Salzberg
journal: Nature Biotechnology
year: 2019
url: "https://doi.org/10.1038/s41587-019-0201-4"
access: free
---

# Kim 2019 - Graph-Based Genome Alignment and Genotyping with HISAT2 and HISAT-Genotype

> [!abstract]
> "Graph-based genome alignment and genotyping with HISAT2 and HISAT-genotype": the paper of HISAT2's hierarchical graph FM index, which searches a reference genome together with millions of known variants, and of its genotyping extension.

## Why this source

HISAT2 is the second splice-aware aligner of the [[Transcriptomics]] learning path. The paper describes its index, which combines a global index of the whole genome with tens of thousands of small overlapping local indexes, all of them graph FM indexes that include known variants. It connects spliced alignment to the [[Burrows-Wheeler Transform]] and to graph references ([[Pangenome]]).

## Coverage

Citation: Kim D, Paggi JM, Park C, Bennett C, Salzberg SL. "Graph-based genome alignment and genotyping with HISAT2 and HISAT-genotype". *Nature Biotechnology* 37(8):907-915 (2019). doi:10.1038/s41587-019-0201-4. PMID 31375807, free at PMC7605509.

| Part | Content | Vault notes |
|---|---|---|
| Index | Hierarchical graph FM index (HGFM): a global index of the entire human genome plus 55,172 overlapping local indexes that together cover the genome and its variants | [[Spliced Read Alignment]], [[Burrows-Wheeler Transform]] |
| Reference model | Human reference expanded with more than 14.5 million variants and their haplotypes, searched with the reference at once | [[Genetic Variant]], [[Pangenome]] |
| HISAT-genotype | HLA typing and DNA fingerprinting built on HISAT2 | [[Variant Calling]] |
| Software | Open source, github.com/DaehwanKimLab/hisat2 | [[Spliced Read Alignment]] |

Cited in [[Spliced Read Alignment]].

## How to use it

- L3: read the description of hierarchical indexing with [[Spliced Read Alignment]]; compute the size of a local window from the number of local indexes.
- M1: read the graph index part with [[Burrows-Wheeler Transform]] and [[Pangenome]].

## Caveats

- The paper focuses on graph indexing and genotyping; the spliced alignment of RNA-seq reads goes back to its predecessor HISAT, whose paper was not checked in this pass.
- Verified in this pass (web search): authors, title, journal, volume, issue, pages, year, DOI, PMID, PMC record, and the abstract and figure-legend statements in the Coverage table. The methods were not read in full.
