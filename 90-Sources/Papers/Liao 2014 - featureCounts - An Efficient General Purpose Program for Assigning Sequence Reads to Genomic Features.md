---
aliases:
  - featureCounts paper
tags:
  - type/source
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Y. Liao
  - G. K. Smyth
  - W. Shi
journal: Bioinformatics
year: 2014
url: "https://pubmed.ncbi.nlm.nih.gov/24227677/"
access: free
---

# Liao 2014 - featureCounts - An Efficient General Purpose Program for Assigning Sequence Reads to Genomic Features

> [!abstract]
> "featureCounts: an efficient general purpose program for assigning sequence reads to genomic features": the paper of the read counter of the Subread package, which summarizes aligned reads per feature (exon) or meta-feature (gene).

## Why this source

It states precisely the rules that turn alignments into a gene count table, in particular what happens to a read that overlaps several features, and argues for one default in RNA-seq. Those rules decide which reads a [[Count Matrix]] silently discards.

## Coverage

Citation: Liao Y, Smyth GK, Shi W. "featureCounts: an efficient general purpose program for assigning sequence reads to genomic features". *Bioinformatics* 30(7):923-930 (1 April 2014; online 13 November 2013). PMID 24227677. Preprint arXiv:1305.3347.

| Part | Content | Vault notes |
|---|---|---|
| Features and meta-features | Counting at the feature (exon) or meta-feature (gene) level | [[Count Matrix]], [[GFF Format]] |
| Multi-overlap reads | A read or fragment overlapping more than one feature, or more than one meta-feature at meta-feature level; not counted by default, counted for every overlapped feature with option `-O` | [[Count Matrix]] |
| Same meta-feature | A read overlapping several features of one meta-feature is counted once for it, if it overlaps no other meta-feature | [[Count Matrix]] |
| Recommendation | Do not count multi-overlap reads in RNA-seq (a fragment comes from one gene, which cannot be determined); count them in most ChIP-seq analyses | [[Count Matrix]], [[ChIP-Seq]] |

Cited in [[Count Matrix]].

## How to use it

- L2: read the description of the counting rules with [[Count Matrix]], then compare with the summary file of a real run.
- L3: read the multi-overlap and multi-mapping discussion before deciding how to count reads in overlapping genes or paralogs.

## Caveats

- Options and output categories evolve with Subread versions; check the user's guide of the version in use.
- Verified in this pass (web search): authors, title, journal, volume, issue, pages, dates, PMID, the arXiv preprint, and the statements in the Coverage table (from the paper's text as quoted in search results and from the package documentation). The benchmarks were not read.
