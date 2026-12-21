---
aliases:
  - Huelsenbeck et al. 2001
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - domain/biology
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - John P. Huelsenbeck
  - Fredrik Ronquist
  - Rasmus Nielsen
  - Jonathan P. Bollback
journal: Science
year: 2001
url: "https://doi.org/10.1126/science.1065889"
access: paid
---

# Huelsenbeck 2001 - Bayesian Inference of Phylogeny and Its Impact on Evolutionary Biology

> [!abstract]
> The review that introduced Bayesian phylogenetic inference to a broad audience: trees are judged by their posterior probabilities, approximated by Markov chain Monte Carlo, and uncertainty is summarized by clade probabilities and credible sets of trees.

## Why this source

It is the standard short citation for what a posterior probability of a tree or a clade means and why Bayesian methods spread quickly in evolutionary biology: the posterior of a tree can be read as the probability that the tree is correct (given the model, the prior and the data), and inferences about the history of a group are based on these probabilities.

## Coverage

Citation: Huelsenbeck JP, Ronquist F, Nielsen R, Bollback JP. "Bayesian inference of phylogeny and its impact on evolutionary biology". *Science* 294:2310-2314 (2001). doi:10.1126/science.1065889.

| Part | Content | Vault notes |
|---|---|---|
| Posterior of trees | Posterior probability of a tree, interpreted as the probability that the tree is correct | [[Posterior Distribution]], [[Bayesian Inference]], [[Bayesian Phylogenetics]] |
| Computation | Markov chain Monte Carlo sampling of trees | [[Markov Chain Monte Carlo]] |
| Summaries | Clade probabilities; a credible set of trees | [[Posterior Distribution]], [[Credible Interval]], [[Phylogenetic Tree]] |

## How to use it

- L2: read the explanation of tree posteriors with [[Posterior Distribution]].
- L3: before [[Markov Chain Monte Carlo]] and [[Bayesian Phylogenetics]]; then read the textbook treatments in [[Inferring Phylogenies (Felsenstein)]] and [[Molecular Evolution (Yang)]].

## Caveats

- 2001: later work debated the calibration of clade posteriors (often higher than bootstrap support) and the influence of default priors; read it with [[Molecular Evolution (Yang)]].
- Verified in this pass (web search): authors, title, journal, volume, pages, year, DOI, the interpretation of tree posteriors and the summaries by clade probabilities and credible sets (from an excerpt of the article). The issue number was not checked.
