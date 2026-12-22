---
aliases:
  - Lawrence 1993
  - Gibbs motif sampler paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Charles E. Lawrence
  - Stephen F. Altschul
  - Mark S. Boguski
  - Jun S. Liu
  - Andrew F. Neuwald
  - John C. Wootton
journal: Science
year: 1993
url: "https://doi.org/10.1126/science.8211139"
access: paid
---

# Lawrence 1993 - Detecting Subtle Sequence Signals - A Gibbs Sampling Strategy for Multiple Alignment

> [!abstract]
> The paper that introduced the Gibbs sampling strategy for local multiple alignment, the basis of Gibbs motif samplers.

## Why this source

It defines the local multiple alignment (motif) problem in a form suited to full automation and solves it by iterative sampling: build a profile from the current sites of all but one sequence, then sample a new site in the left-out sequence.

## Coverage

Citation: Lawrence CE, Altschul SF, Boguski MS, Liu JS, Neuwald AF, Wootton JC. "Detecting subtle sequence signals: a Gibbs sampling strategy for multiple alignment". *Science* 262(5131):208-214 (1993). doi:10.1126/science.8211139.

| Part | Content | Vault notes |
|---|---|---|
| Problem | Mathematical definition of local multiple alignment, suitable for automation | [[Motif Finding]] |
| Algorithm | Iterative sampling alternating profile building and site sampling | [[Motif Finding]], [[Gibbs Sampling]] |

## How to use it

- L2: implement the sampler from [[Bioinformatics Algorithms (Compeau)]] first, then read the paper's description.
- L3: relate it to [[Markov Chain Monte Carlo]].

## Caveats

- Verified in this pass (web search): authors, title, journal, volume, issue, pages, date, DOI and the abstract's description. Full text not read; algorithm details in the vault follow textbook presentations.
