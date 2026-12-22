---
aliases:
  - STAR paper
  - Spliced Transcripts Alignment to a Reference
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - A. Dobin
  - C. A. Davis
  - F. Schlesinger
  - J. Drenkow
  - C. Zaleski
  - S. Jha
  - P. Batut
  - M. Chaisson
  - T. R. Gingeras
journal: Bioinformatics
year: 2013
url: "https://doi.org/10.1093/bioinformatics/bts635"
access: free
---

# Dobin 2013 - STAR - Ultrafast Universal RNA-Seq Aligner

> [!abstract]
> "STAR: ultrafast universal RNA-seq aligner": the paper of the STAR spliced aligner, which finds maximal mappable prefixes of each read in an uncompressed suffix array of the genome and stitches them across introns.

## Why this source

STAR is one of the two splice-aware aligners of the [[Transcriptomics]] learning path. The paper states its seed search in a few lines that a student can reimplement (sequential maximal mappable prefix search, then clustering and stitching of seeds), and explains why it is fast: the search is applied only to the parts of a read that are not yet mapped, unlike tools that look for all maximal exact matches.

## Coverage

Citation: Dobin A, Davis CA, Schlesinger F, Drenkow J, Zaleski C, Jha S, Batut P, Chaisson M, Gingeras TR. "STAR: ultrafast universal RNA-seq aligner". *Bioinformatics* 29(1):15-21 (January 2013; online October 2012). doi:10.1093/bioinformatics/bts635. Free at PMC3530905.

| Part | Content | Vault notes |
|---|---|---|
| Seed search | Sequential search for the maximal mappable prefix (MMP) of the unmapped part of the read, in uncompressed suffix arrays | [[Spliced Read Alignment]], [[Suffix Array]] |
| Clustering and stitching | Seeds clustered by genomic proximity and stitched into a spliced alignment | [[Spliced Read Alignment]], [[Seed and Extend]] |
| Performance | More than 50 times faster than other aligners of the time; 550 million 2 × 76 bp paired-end reads per hour to the human genome on a 12-core server | [[Spliced Read Alignment]] |
| Validation | 1,960 novel intergenic splice junctions tested by Roche 454 sequencing of RT-PCR amplicons, with an 80 to 90 % success rate | [[Alternative Splicing]], [[Gene Annotation]] |

Cited in [[Spliced Read Alignment]].

## How to use it

- L2: read the abstract and the description of the seed search with [[Spliced Read Alignment]] and [[Suffix Array]].
- L3: read the stitching and scoring section, then the STAR manual for the options of the version in use.

## Caveats

- 2012 benchmarks and hardware; speed comparisons with current tools need new benchmarks.
- Options and defaults are documented in the STAR manual and change between versions; the paper does not describe later features.
- Verified in this pass (web search): authors, title, journal, volume, issue, pages, dates, DOI, PMC record, and the abstract statements in the Coverage table. The methods section was not read in full.
