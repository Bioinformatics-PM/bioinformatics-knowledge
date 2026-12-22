---
aliases:
  - Schneider 1990
  - Sequence logos paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Thomas D. Schneider
  - R. Michael Stephens
journal: Nucleic Acids Research
year: 1990
url: "https://doi.org/10.1093/nar/18.20.6097"
access: free
---

# Schneider 1990 - Sequence Logos - A New Way to Display Consensus Sequences

> [!abstract]
> The paper that introduced the sequence logo: a stack of letters at each position of an aligned set of sites, whose total height is the information content of the position in bits and whose letter heights show the relative frequency of each base.

## Why this source

It is the primary reference for the information content of a motif position, $R = \log_2 4 - H$, and for the graphical convention that every logo tool still follows. It is short and free.

## Coverage

Citation: Schneider TD, Stephens RM. "Sequence logos: a new way to display consensus sequences". *Nucleic Acids Research* 18(20):6097-6100 (1990). doi:10.1093/nar/18.20.6097. Free at PMC332411.

| Part | Content | Vault notes |
|---|---|---|
| Purpose | One graphic shows the consensus sequence, the relative frequency of bases and the information content (in bits) at every position | [[Sequence Logo]], [[Sequence Motif]] |
| Construction | Stack height = information content of the position; each letter scaled by its frequency | [[Shannon Entropy]], [[Position Weight Matrix]] |
| Small samples | A sampling correction is subtracted; with very few sequences it can make a logo flat | [[Shannon Entropy]] |

Cited in [[Shannon Entropy]].

## How to use it

- L2: read it with [[Shannon Entropy]] and [[Sequence Logo]], then draw a logo by hand for a few aligned sites.
- L3: compare its uniform-background information with the relative entropy against a biased genome ([[Kullback-Leibler Divergence]]).

## Caveats

- The small-sample correction is attributed by later tools to an earlier paper by Schneider and colleagues (1986); its formula was not checked in this pass.
- Verified in this pass (web search): authors, title, journal, volume, issue, pages, year, PMC record, the stated purpose of logos (consensus, base frequencies, information content per position) and the remark that the sampling correction can flatten a logo built from a single sequence. The DOI link was not opened.
