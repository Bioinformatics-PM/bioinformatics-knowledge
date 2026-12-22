---
aliases:
  - Wenger et al. 2019
  - PacBio HiFi paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/biology
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Aaron M. Wenger
journal: Nature Biotechnology
year: 2019
url: "https://doi.org/10.1038/s41587-019-0217-9"
access: free
---

# Wenger 2019 - Accurate Circular Consensus Long-Read Sequencing Improves Variant Detection and Assembly of a Human Genome

> [!abstract]
> Reading the same circular molecule many times and taking the consensus (circular consensus sequencing) turned error-prone single-molecule passes into long "HiFi" reads of 13.5 kb on average at 99.8 % accuracy, good enough to call small variants and assemble a human genome.

## Why this source

It shows, on real data, the central idea of [[Base Calling]] for single-molecule platforms: independent errors of repeated passes cancel in a consensus. It also reports predicted qualities next to measured accuracy, a calibration check for [[Phred Quality Score]], and places long accurate reads next to short reads ([[Sequencing Read]], [[Long-Read Sequencing]]).

## Coverage

Citation: Wenger AM, et al. "Accurate circular consensus long-read sequencing improves variant detection and assembly of a human genome". *Nature Biotechnology* 37(10):1155-1162 (2019). doi:10.1038/s41587-019-0217-9. Free at PMC6776680. Preprint title: "Highly-accurate long-read sequencing improves variant detection and assembly of a human genome" (bioRxiv 2019).

| Part | Content | Vault notes |
|---|---|---|
| Method | Circular consensus sequencing (CCS) on PacBio single-molecule real-time sequencing, optimized to give high-fidelity (HiFi) reads | [[Base Calling]], [[Long-Read Sequencing]] |
| Reads | 99.8 % accuracy, average length 13.5 kb | [[Sequencing Read]] |
| Qualities | Predicted accuracy: median Q30, mean Q27 (99.8 %), against a measured read concordance of 99.8 %; comparable to Illumina NovaSeq 2 × 151 (99.9 %) and HiSeq 2500 2 × 250 (99.5 %) reads | [[Phred Quality Score]] |
| Variants (HG002) | Precision and recall of at least 99.91 % for SNVs and about 96 % for indels under 50 bp | [[Variant Calling]] |
| Assembly | Contig N50 above 15 Mb, concordance 99.997 % | [[Genome Assembly]] |

## How to use it

- L2: read the abstract and the description of CCS with [[Base Calling]].
- L3: compare the predicted and measured accuracies, and the variant results by type, with [[Variant Calling]].

## Caveats

- 2019 chemistry and software; HiFi yield, length and accuracy have changed since: use the numbers as an example of the principle.
- Verified in this pass (web search): title, journal, volume, issue, pages, year, DOI, PMC record, the abstract's numbers, and the predicted-quality and concordance figures from search excerpts of the full text. Only the first author was checked: cite as "Wenger et al.".
