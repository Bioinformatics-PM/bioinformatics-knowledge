---
aliases:
  - Picard Tools
  - Picard MarkDuplicates
  - MarkDuplicates
tags:
  - type/source
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: tool
tier: B
authors:
  - Broad Institute
institution: Broad Institute
year: 2019
edition: "MarkDuplicates tool documentation, as distributed with GATK 4.1.0.0"
url: "https://broadinstitute.github.io/picard/"
access: free
---

# Picard

> [!abstract]
> The Broad Institute's Java toolkit for manipulating high-throughput sequencing data in SAM, BAM and CRAM; its MarkDuplicates tool is the reference implementation of duplicate marking in variant-calling pipelines.

## Why this source

Duplicate marking is defined in practice by what MarkDuplicates does: which coordinates it compares, how it separates optical from PCR duplicates and which settings it recommends per instrument type. Its documentation states these rules explicitly, and it is distributed with GATK.

## Coverage

| Part | Content | Vault notes |
|---|---|---|
| MarkDuplicates | Duplicates found by comparing the 5' positions of reads and read pairs in a SAM or BAM file | [[Duplicate Read]] |
| Optical duplicates | `OPTICAL_DUPLICATE_PIXEL_DISTANCE`: maximum offset between two duplicate clusters for them to count as optical duplicates; default 100, appropriate for unpatterned Illumina flow cells, 2500 more appropriate for patterned flow cells; cluster coordinates parsed from read names (split on `:` by default) | [[Duplicate Read]], [[Next-Generation Sequencing]] |
| Read names | Setting `READ_NAME_REGEX` to null skips optical duplicate detection (suggested for RNA-seq), at the cost of less accurate library-size estimates | [[Duplicate Read]], [[Library Complexity]] |

## How to use it

- L2: read the MarkDuplicates description with [[Duplicate Read]].
- L3: read its metrics output (duplication rate, estimated library size) with [[Library Complexity]].

## Caveats

- Tool documentation: tier B here only as the de facto reference implementation of duplicate marking, maintained by a major genome center. It supports statements about what the tool does, not general biology; there is no peer-reviewed paper for Picard itself.
- Verified in this pass (web search): the statements in the table, from the MarkDuplicates documentation of the GATK 4.1.0.0 distribution (2019). The rule for choosing the representative of a duplicate set was not checked. Options and defaults change between releases: cite the version read.
