---
aliases:
  - HGSVC 2019
  - Human Genome Structural Variation Consortium 2019
tags:
  - type/source
  - domain/bioinformatics
  - domain/biology
  - level/L3
  - level/M1
kind: paper
tier: S
authors:
  - Mark J. P. Chaisson
  - et al. (Human Genome Structural Variation Consortium)
journal: Nature Communications
year: 2019
url: "https://doi.org/10.1038/s41467-018-08148-z"
access: free
---

# Chaisson 2019 - Multi-Platform Discovery of Haplotype-Resolved Structural Variation in Human Genomes

> [!abstract]
> Three parent-child trios sequenced with many technologies show that a human genome carries about 27,600 structural variants, roughly seven times more than standard short-read studies reported.

## Why this source

The study that quantified what short-read pipelines miss. Combining several sequencing platforms on the same individuals, with haplotypes resolved through the trios, it reports per genome 818,054 indel variants (< 50 bp) and 27,622 structural variants (≥ 50 bp), a sevenfold increase in SV detection over most standard high-throughput sequencing studies, including the 1000 Genomes Project. It also finds 156 inversions per genome, most of which had previously escaped detection.

## Coverage

Citation: Chaisson MJP, et al. "Multi-platform discovery of haplotype-resolved structural variation in human genomes". *Nature Communications* 10 (2019). doi:10.1038/s41467-018-08148-z. Free at PMC6467913. Preprint: bioRxiv doi:10.1101/193144.

| Part | Content | Vault notes |
|---|---|---|
| Design | Three trios (CHS, PUR, YRI) sequenced on multiple platforms; haplotype-resolved calls | [[Structural Variant Calling]], [[Haplotype]] |
| Counts | 818,054 indels and 27,622 SVs per genome; 156 inversions | [[Structural Variant]], [[Indel]] |
| Comparison | About sevenfold more SVs than standard short-read studies | [[Structural Variant]], [[Long-Read Sequencing]] |

Cited in [[Structural Variant]].

## How to use it

- L3: read the abstract and introduction after [[Structural Variant]], as evidence for the short-read blind spots.
- M1: read the methods comparison before choosing an SV strategy for a project ([[Structural Variant Calling]]).

## Caveats

- Nine individuals from three trios; counts per genome depend on the technologies and filters of the time.
- The full author list is long; cite as Chaisson et al.
- Verified in this pass: title, first author, journal, volume, year, DOI, PMC record, preprint DOI, and the abstract figures (818,054 indels, 27,622 SVs, 156 inversions, sevenfold increase). The article number and the list of platforms were not checked.
