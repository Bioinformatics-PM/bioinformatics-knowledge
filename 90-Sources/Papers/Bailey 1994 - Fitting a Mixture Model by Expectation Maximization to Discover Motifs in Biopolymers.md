---
aliases:
  - Bailey and Elkan 1994
  - MEME paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
  - level/M1
kind: paper
tier: S
authors:
  - Timothy L. Bailey
  - Charles Elkan
journal: Proceedings of the International Conference on Intelligent Systems for Molecular Biology
year: 1994
url: "https://pubmed.ncbi.nlm.nih.gov/7584402/"
access: partial
---

# Bailey 1994 - Fitting a Mixture Model by Expectation Maximization to Discover Motifs in Biopolymers

> [!abstract]
> The paper behind MEME: motifs found by fitting a two-component mixture model (motif and background) with expectation maximization, then probabilistically erasing the occurrences found and repeating to find further motifs.

## Why this source

It is the origin of the EM approach of the MEME software, still a standard motif discovery tool, and the clearest example of EM on sequence data.

## Coverage

Citation: Bailey TL, Elkan C. "Fitting a mixture model by expectation maximization to discover motifs in biopolymers". *Proc Int Conf Intell Syst Mol Biol* 2:28-36 (1994). PMID 7584402.

| Part | Content | Vault notes |
|---|---|---|
| Model | Two-component mixture: one component for fixed-width motif occurrences, one for background positions | [[Motif Finding]], [[Expectation-Maximization Algorithm]] |
| Multiple motifs | Fit, probabilistically erase the occurrences found, repeat | [[Motif Finding]] |
| Software | Implemented as an option of MEME | [[Motif Finding]] |

## How to use it

- L2: read the abstract with [[Motif Finding]].
- M1: derive the E and M steps after [[Expectation-Maximization Algorithm]].

## Caveats

- A fuller journal description appeared in *Machine Learning* 21:51-80 (1995); it is not this note.
- Free availability of the proceedings PDF was not checked; access set to partial.
- Verified in this pass (web search): citation, PMID, the mixture model, the probabilistic erasing and the MEME implementation. Full text not read.
