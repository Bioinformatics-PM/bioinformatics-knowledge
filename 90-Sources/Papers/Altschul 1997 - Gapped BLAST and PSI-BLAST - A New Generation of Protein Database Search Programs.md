---
aliases:
  - Gapped BLAST paper
  - PSI-BLAST paper
  - Altschul 1997
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Stephen F. Altschul
  - Thomas L. Madden
  - Alejandro A. Schäffer
  - Jinghui Zhang
  - Zheng Zhang
  - Webb Miller
  - David J. Lipman
journal: Nucleic Acids Research
year: 1997
url: "https://doi.org/10.1093/nar/25.17.3389"
access: free
---

# Altschul 1997 - Gapped BLAST and PSI-BLAST - A New Generation of Protein Database Search Programs

> [!abstract]
> The second-generation BLAST paper: a new criterion for triggering the extension of word hits and a heuristic for gapped alignments make BLAST about three times faster while reporting gapped alignments, and PSI-BLAST iterates searches with a position-specific score matrix.

## Why this source

It describes the BLAST that is still in use: gapped alignments instead of the ungapped segment pairs of [[Altschul 1990 - Basic Local Alignment Search Tool]], a cheaper trigger for extensions, and the first widely used profile search, PSI-BLAST. It is the reference for the speed side of [[Seed and Extend]] and for [[PSI-BLAST]].

## Coverage

Citation: Altschul SF, Madden TL, Schäffer AA, Zhang J, Zhang Z, Miller W, Lipman DJ. "Gapped BLAST and PSI-BLAST: a new generation of protein database search programs". *Nucleic Acids Research* 25(17):3389-3402 (1997). doi:10.1093/nar/25.17.3389. PMID 9254694. Free at PMC146917.

| Part | Content | Vault notes |
|---|---|---|
| Speed | A new criterion for triggering the extension of word hits | [[Seed and Extend]], [[BLAST]] |
| Gapped alignment | A heuristic that produces gapped alignments; with the new trigger, the gapped program runs at about three times the speed of the original BLAST | [[BLAST]], [[Gotoh Algorithm]] |
| PSI-BLAST | Iterated searches with a position-specific score matrix built from the hits of the previous round | [[PSI-BLAST]], [[Position Weight Matrix]] |

## How to use it

- L2: read the abstract and the overview of the gapped algorithm with [[BLAST]] and [[Seed and Extend]].
- L3: read the PSI-BLAST part with [[PSI-BLAST]] and [[Profile Hidden Markov Model]].

## Caveats

- Verified in this pass: authors, title, journal, volume, issue, pages, year, DOI, PMID, PMC identifier, and the abstract-level content (new trigger criterion for word-hit extension, gapped-alignment heuristic, about three times faster than the original, PSI-BLAST). The details of the trigger (two non-overlapping word hits on the same diagonal within a window) come from secondary descriptions and from the `-window_size` option of the BLAST+ programs, not from a reading of the full text.
- Protein searches only; the nucleotide programs evolved separately.
