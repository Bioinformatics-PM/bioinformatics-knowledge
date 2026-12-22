---
aliases:
  - HTSeq paper
  - htseq-count
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - S. Anders
  - P. T. Pyl
  - W. Huber
journal: Bioinformatics
year: 2015
url: "https://pmc.ncbi.nlm.nih.gov/articles/PMC4287950"
access: free
---

# Anders 2015 - HTSeq - A Python Framework to Work with High-Throughput Sequencing Data

> [!abstract]
> "HTSeq: a Python framework to work with high-throughput sequencing data": a Python library for reading alignments and annotations and working with genomic arrays, and the paper of its read counter `htseq-count`.

## Why this source

`htseq-count` popularized explicit rules for assigning a read to a gene when the read touches several genes or partly falls outside exons (its three overlap modes). The library is also a readable example of how to handle [[SAM Format]] and [[GFF Format]] data in Python.

## Coverage

Citation: Anders S, Pyl PT, Huber W. "HTSeq: a Python framework to work with high-throughput sequencing data". *Bioinformatics* 31(2):166-169 (2015; online September 2014). Free at PMC4287950. Open source under the GNU GPL.

| Part | Content | Vault notes |
|---|---|---|
| Framework | Python classes for sequencing reads, alignments, genomic intervals and genomic arrays | [[SAM Format]], [[Genomic Interval Arithmetic]] |
| htseq-count | Counting aligned RNA-seq reads per gene | [[Count Matrix]] |
| Overlap modes | With $S(i)$ the set of features overlapping aligned position $i$: `union` (default) takes the union of the $S(i)$, `intersection-strict` their intersection, `intersection-nonempty` the intersection of the non-empty $S(i)$ | [[Count Matrix]] |

Cited in [[Count Matrix]].

## How to use it

- L2: read the overlap modes with [[Count Matrix]] and work out by hand which gene each of a few reads goes to.
- L3: use the library to write a custom counter, then compare it with `htseq-count` on the same files.

## Caveats

- The paper's description of `htseq-count` is short; the definitions of the overlap modes were checked in the tool's documentation (Debian and Ubuntu manual pages), which accompanies the software the paper describes.
- Verified in this pass (web search): authors, title, journal, volume, issue, pages, year, online date, PMC record, licence, and the overlap-mode definitions. The DOI was not checked.
