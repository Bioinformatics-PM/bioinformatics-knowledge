---
aliases:
  - Kimura 1980
  - K80 paper
  - Kimura two-parameter paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/biology
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Motoo Kimura
journal: Journal of Molecular Evolution
year: 1980
url: "https://doi.org/10.1007/BF01731581"
access: paid
---

# Kimura 1980 - A Simple Method for Estimating Evolutionary Rates of Base Substitutions

> [!abstract]
> "A simple method for estimating evolutionary rates of base substitutions through comparative studies of nucleotide sequences": the paper that introduced the two-parameter (K80) distance, which counts transitions and transversions separately.

## Why this source

It is the original description of the [[Kimura Two-Parameter Model]], still one of the most used corrected distances between two DNA sequences and the first standard model to give transitions and transversions different rates. Its distance formula is short enough to compute by hand, which makes it the natural second step after [[Jukes-Cantor Model|Jukes-Cantor]].

## Coverage

Citation: Kimura M. *J Mol Evol* 16(2):111-120 (1980). doi:10.1007/BF01731581

| Part | Content | Vault notes |
|---|---|---|
| Model | Substitution rates differing between transitions and transversions | [[Kimura Two-Parameter Model]], [[Point Mutation]] |
| Distance | Formula for the number of substitutions per site from the observed proportions of transition and transversion differences, offered as a simpler alternative to an earlier method | [[Evolutionary Distance]], [[Kimura Two-Parameter Model]] |

## How to use it

- L2: read the model and distance sections after [[Jukes-Cantor Model]]; reproduce the distance formula from the transition probabilities.
- L3: compare with the likelihood treatment of the same model in [[Molecular Evolution (Yang)]].

## Caveats

- Paid (Springer). Metadata checked against bibliographic records (journal, volume 16, issue 2, pages 111-120, DOI) in this pass; the full text was not read here, so section names are not cited.
- The model assumes equal base frequencies; later models (HKY, GTR) relax this.
