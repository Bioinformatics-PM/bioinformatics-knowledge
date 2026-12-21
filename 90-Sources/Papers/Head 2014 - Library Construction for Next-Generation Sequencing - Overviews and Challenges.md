---
aliases:
  - Head et al. 2014
  - NGS library construction review
tags:
  - type/source
  - domain/bioinformatics
  - domain/biology
  - level/L2
kind: paper
tier: A
authors:
  - Steven R. Head
  - et al.
journal: BioTechniques
year: 2014
url: "https://doi.org/10.2144/000114133"
access: free
---

# Head 2014 - Library Construction for Next-Generation Sequencing - Overviews and Challenges

> [!abstract]
> A review of how sequencing libraries are built, mainly for Illumina-compatible workflows: fragmentation methods, end repair, A-tailing and adapter ligation, size selection, amplification, and the artifacts and challenges of each.

## Why this source

It walks through the whole construction of a library in one place, comparing the options at each step, which makes it the reference overview for [[Sequencing Library Preparation]] before reading protocol-specific papers.

## Coverage

Citation: Head SR, et al. "Library construction for next-generation sequencing: overviews and challenges". *BioTechniques* 56(2):61-77 (February 2014). doi:10.2144/000114133. PubMed 24502796. Free at PMC4351865.

| Part | Content | Vault notes |
|---|---|---|
| Fragmentation | Physical (acoustic shearing, sonication), enzymatic (non-specific endonuclease cocktails, transposase tagmentation) and chemical methods; more artifactual indels with an enzymatic fragmentation reagent than with physical methods | [[Sequencing Library Preparation]] |
| Library conversion | Ligation of adapters containing platform-specific sequences; an Illumina example workflow with end repair and phosphorylation, A-tailing and adapter ligation | [[Sequencing Library Preparation]] |
| Size | Library size set by the desired insert size (the part between the adapters), since adapter length is constant; a second sizing step to refine size and remove adapter dimers | [[Paired-End Read]], [[Sequencing Library Preparation]] |

## How to use it

- L2: read the overview sections with [[Sequencing Library Preparation]]; skip the platform-specific kit comparisons, which are dated.

## Caveats

- Verified in this pass (web search): title, journal, volume, issue, pages (PubMed lists them as 61-4, 66, 68, passim), date, DOI, PubMed and PMC identifiers, and the content in the table from the abstract and search snippets. The Illumina example workflow was seen in a snippet, not read in full. The full author list was not checked.
- 2014 kits and instruments; the principles apply across platforms, as the authors note.
