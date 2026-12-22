---
aliases:
  - Balding and Nichols 1995
  - Balding-Nichols model paper
tags:
  - type/source
  - domain/biology
  - domain/statistics
  - level/L3
  - level/M1
kind: paper
tier: A
authors:
  - David J. Balding
  - Richard A. Nichols
journal: Genetica
year: 1995
url: "https://doi.org/10.1007/BF01441146"
access: paid
---

# Balding 1995 - A Method for Quantifying Differentiation Between Populations at Multi-Allelic Loci

> [!abstract]
> "A method for quantifying differentiation between populations at multi-allelic loci and its implications for investigating identity and paternity": the origin of the Balding-Nichols model of allele frequencies in subpopulations.

## Why this source

Forensic DNA-profile probabilities depend on allele frequencies in the suspect's own subpopulation, which differ from the frequencies of the wider population. Balding and Nichols expressed these probabilities in terms of a single differentiation parameter, Wright's $F_{ST}$, which can be chosen to reflect the circumstances of a case. Their model of subpopulation allele frequencies scattered around the population frequency, with a spread set by $F_{ST}$, is now used well beyond forensics, for example to simulate structured populations.

## Coverage

Citation: Balding DJ, Nichols RA. "A method for quantifying differentiation between populations at multi-allelic loci and its implications for investigating identity and paternity". *Genetica* 96(1-2):3-12 (1995). doi:10.1007/BF01441146. Reprinted in *Genetica* 133:107 (2008).

| Part | Content | Vault notes |
|---|---|---|
| Model | Allowing for population differentiation in forensic inference with a single parameter | [[Fixation Index]], [[Population Structure]], [[Beta Distribution]] |
| Forensic use | Match and paternity probabilities; comparison with the "Ceiling Principle" | [[Allele Frequency]] |

Cited in [[Beta Distribution]].

## How to use it

- L3: after [[Beta Distribution]] and [[Fixation Index]], as the origin of the beta (two alleles) or Dirichlet (several alleles) model of subpopulation allele frequencies.
- M1: for forensic statistics and for simulating structured populations.

## Caveats

- Paid (Springer).
- Verified in this pass (web search): authors, title, journal, volume, issues, pages, year, DOI, the 2008 reprint, the abstract (a single parameter for population differentiation; advantages over the Ceiling Principle) and that later work names the model after this paper. The full text and its equations were not read: the beta or Dirichlet form with mean equal to the population frequency and variance $F_{ST}\,p(1-p)$ is the standard description in later literature, not checked against the paper.
