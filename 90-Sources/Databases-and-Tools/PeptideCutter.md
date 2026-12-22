---
aliases:
  - Expasy PeptideCutter
tags:
  - type/source
  - domain/bioinformatics
  - domain/chemistry
  - level/L2
kind: tool
tier: B
authors: []
institution: SIB Swiss Institute of Bioinformatics (Expasy)
year:
edition:
url: "https://web.expasy.org/peptide_cutter/peptidecutter_special_enzymes.html"
access: free
---

# PeptideCutter

> [!abstract]
> An Expasy tool that predicts where proteases and chemicals cut a protein sequence, with documentation pages summarizing the cleavage rules of each enzyme.

## Why this source

Its trypsin documentation condenses the experimental cleavage statistics of Keil (1992) into readable context rules, which is exactly what an in silico digestion has to decide ([[Bottom-Up Proteomics]]).

## Coverage

Positions follow the Schechter-Berger convention: the bond cut lies between residue P1 (N-terminal side) and P1' (C-terminal side).

| Part | Content | Vault notes |
|---|---|---|
| Trypsin (special rules, after Keil 1992) | Cleavage after R or K in P1; Pro in P1' normally exerts a strong negative influence; R or K in P1', and negatively charged residues in P2 and P1', inhibit cleavage | [[Bottom-Up Proteomics]] |
| Chymotrypsin | Pro in P1' blocks almost all cleavage | [[Bottom-Up Proteomics]] |
| Enzyme list | Cleavage specificities of selected enzymes and chemicals | [[Bottom-Up Proteomics]] |

## How to use it

- L2: digest a protein in the web tool and compare with your own in silico digestion.

## Caveats

- Rules verified through search-engine extracts of the two documentation pages (special rules; enzyme list), not by reading them in full. They summarize statistics from Keil's 1992 compilation, not a mechanism; the exact rules a search engine uses are its own parameters.
