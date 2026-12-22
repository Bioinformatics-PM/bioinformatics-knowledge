---
aliases:
  - BUSCO
  - Benchmarking Universal Single-Copy Orthologs
tags:
  - type/source
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Felipe A. Simão
  - Robert M. Waterhouse
  - Panagiotis Ioannidis
  - Evgenia V. Kriventseva
  - Evgeny M. Zdobnov
journal: Bioinformatics
year: 2015
url: "https://doi.org/10.1093/bioinformatics/btv351"
access: free
---

# Simão 2015 - BUSCO - Assessing Genome Assembly and Annotation Completeness with Single-Copy Orthologs

> [!abstract]
> The applications note that introduced BUSCO, which measures the completeness of a genome assembly or annotation by searching it for genes expected in single copy in its lineage.

## Why this source

Contiguity statistics such as N50 say nothing about gene content. BUSCO turned "how much of the expected gene set is there?" into a standard, comparable summary, now reported for most new genomes and annotations.

## Coverage

Citation: Simão FA, Waterhouse RM, Ioannidis P, Kriventseva EV, Zdobnov EM. "BUSCO: assessing genome assembly and annotation completeness with single-copy orthologs". *Bioinformatics* 31(19):3210-3212 (2015). doi:10.1093/bioinformatics/btv351. PMID 26059717. Software and datasets: busco.ezlab.org.

| Part | Content | Vault notes |
|---|---|---|
| Motivation | N50-like contiguity measures do not capture gene-content completeness | [[Assembly Quality Assessment]] |
| Gene sets | Lineage sets from OrthoDB: orthologous groups with single-copy orthologs in at least 90 % of species | [[Ortholog]], [[Assembly Quality Assessment]] |
| Notation | C (complete, with D for duplicated), F (fragmented), M (missing), n (number of genes searched) | [[Assembly Quality Assessment]], [[Gene Annotation]] |

## How to use it

- L2: read the notation and the definition of the gene sets with [[Assembly Quality Assessment]].
- L3: use BUSCO on a predicted proteome after [[Gene Annotation]], keeping one isoform per gene.

## Caveats

- The tool and its lineage datasets have been re-released many times (the Galaxy tutorials use versions 4.1.4 and 5.3.2, with summaries split into single-copy and duplicated complete genes); report the version and lineage dataset used.
- Verified in this pass (web search): authors, title, journal, volume, issue, pages, DOI, PMID, the OrthoDB origin, the 90 % single-copy criterion, the C, D, F, M, n notation and the stated motivation. The full text was not read.
