---
aliases:
  - In situ Hi-C loop map
tags:
  - type/source
  - domain/biology
  - domain/bioinformatics
  - level/L3
  - level/M1
kind: paper
tier: A
authors:
  - Suhas S. P. Rao
  - Miriam H. Huntley
  - Neva C. Durand
  - Elena K. Stamenova
  - et al.
  - Erez Lieberman Aiden
journal: Cell
year: 2014
url: "https://pubmed.ncbi.nlm.nih.gov/25497547/"
access: paid
---

# Rao 2014 - A 3D Map of the Human Genome at Kilobase Resolution Reveals Principles of Chromatin Looping

> [!abstract]
> In situ Hi-C maps of nine cell types, down to 1 kb resolution, that identify about 10,000 chromatin loops, often linking promoters and enhancers, with CTCF sites at their anchors mostly in convergent orientation.

## Why this source

It turned enhancer-promoter looping from a locus-by-locus observation into a genome-wide catalogue, and gave the "convergent CTCF" rule that loop-extrusion models later explained. It is the reference for loop calls in [[Hi-C]] data.

## Coverage

Citation: Rao SSP, Huntley MH, Durand NC, Stamenova EK, et al., Lieberman Aiden E. "A 3D map of the human genome at kilobase resolution reveals principles of chromatin looping". *Cell* 159(7):1665-1680 (2014). PMID 25497547.

| Part | Content | Vault notes |
|---|---|---|
| Data | In situ Hi-C in nine cell types; the densest map, in human lymphoblastoid cells, reaches 1 kb resolution | [[Hi-C]] |
| Loops | About 10,000 loops; they frequently link promoters and enhancers, correlate with gene activation, and are conserved across cell types and species | [[Enhancer]], [[Chromatin]] |
| CTCF | CTCF sites at loop anchors occur predominantly (more than 90 %) in convergent orientation, motifs facing each other | [[Transcription Factor]], [[Sequence Motif]] |
| Inactive X | The inactive X chromosome splits into two large domains | [[Chromatin]] |

Cited in [[Enhancer]] and [[Chromatin]].

## How to use it

- L3: read the abstract after [[Enhancer]] and [[Chromatin]].
- M1: read the loop-calling and compartment sections before working with [[Hi-C]] data.

## Caveats

- Loop calls depend on resolution and on the caller; most enhancer-promoter contacts are weaker than the strongest CTCF loops.
- Verified in this pass: first authors, title, journal, volume, issue, pages, year, PMID and the abstract findings listed above; the full author list and the open-access status were not checked.
