---
aliases:
  - MAFFT paper
  - Katoh 2002
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Kazutaka Katoh
  - Kazuharu Misawa
  - Kei-ichi Kuma
  - Takashi Miyata
journal: Nucleic Acids Research
year: 2002
url: "https://doi.org/10.1093/nar/gkf436"
access: free
---

# Katoh 2002 - MAFFT - A Novel Method for Rapid Multiple Sequence Alignment Based on Fast Fourier Transform

> [!abstract]
> The MAFFT paper: homologous segments located with the fast Fourier transform on residue volume and polarity, inside a progressive (FFT-NS-2) or iteratively refined (FFT-NS-i) multiple aligner.

## Why this source

It shows a different way to speed up progressive alignment: a signal-processing trick finds candidate homologous regions quickly, so dynamic programming is spent where it matters.

## Coverage

Citation: Katoh K, Misawa K, Kuma K, Miyata T. "MAFFT: a novel method for rapid multiple sequence alignment based on fast Fourier transform". *Nucleic Acids Research* 30(14):3059-3066 (2002). doi:10.1093/nar/gkf436. Free at PMC135756.

| Part | Content | Vault notes |
|---|---|---|
| Method | Amino acids converted to volume and polarity values; FFT identifies homologous regions | [[Progressive Alignment]], [[Fast Fourier Transform]] |
| Strategies | FFT-NS-2 (progressive) and FFT-NS-i (iterative refinement) | [[Progressive Alignment]] |
| Result | CPU time drastically reduced compared with existing methods | [[Multiple Sequence Alignment]] |

## How to use it

- L2: read the abstract with [[Progressive Alignment]].
- L3: read the FFT section after [[Fast Fourier Transform]].

## Caveats

- MAFFT has evolved a lot since 2002 (many later strategies); this paper describes the original version.
- Verified in this pass (web search): citation, the FFT on volume and polarity, the two strategies and the speed claim of the abstract. Full text not read.
