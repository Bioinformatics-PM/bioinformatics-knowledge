---
aliases:
  - Nei 1986
  - Nei-Gojobori method
  - Nei and Gojobori 1986
tags:
  - type/source
  - domain/bioinformatics
  - domain/biology
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Masatoshi Nei
  - Takashi Gojobori
journal: Molecular Biology and Evolution
year: 1986
url: "https://pubmed.ncbi.nlm.nih.gov/3444411/"
access: free
---

# Nei 1986 - Simple Methods for Estimating the Numbers of Synonymous and Nonsynonymous Nucleotide Substitutions

> [!abstract]
> Introduces simple counting methods to estimate the numbers of synonymous and nonsynonymous substitutions between two coding sequences, giving the same kind of results as the earlier weighted methods without weighting the pathways between codons.

## Why this source

The Nei-Gojobori method is the standard by-hand estimator of $d_S$ and $d_N$: count synonymous and nonsynonymous sites, count differences (averaging over the pathways between codons that differ at several positions), then correct each proportion for multiple hits with the Jukes-Cantor formula. It is short, easy to implement, and the baseline that likelihood codon models improve on ([[Codon Substitution Model]]).

## Coverage

Citation: Nei M, Gojobori T. "Simple methods for estimating the numbers of synonymous and nonsynonymous nucleotide substitutions". *Molecular Biology and Evolution* 3(5):418-426 (1986). PMID 3444411.

| Part | Content | Vault notes |
|---|---|---|
| Methods | Two simple counting methods that give no weights to the different pathways of codon substitution | [[Molecular Evolution]], [[Silent Mutation]] |
| Comparison | Essentially the same results as the weighted methods of Miyata and Yasunaga and of Li et al. | [[Molecular Evolution]] |
| Simulation | Synonymous estimates are accurate unless the number of substitutions per site is very large; all methods tend to underestimate nonsynonymous substitutions when it is large | [[Molecular Evolution]] |

## How to use it

- L2: implement the counting method in [[Molecular Evolution#Computational representation]] and check it by hand on a few codons.
- L3: compare with codon-model estimates in [[Molecular Evolution (Yang)]].

## Caveats

- Verified in this pass (web search): authors, title, journal, volume, issue, pages, year, PMID, and the claims of the abstract summarized above; that the method corrects with the Jukes-Cantor model is stated in later methodological papers. The full text was not opened; the DOI was not checked, so the URL is the PubMed record.
- Later methodological papers report that counting methods, this one included, tend to overestimate synonymous and underestimate nonsynonymous substitutions under realistic substitution patterns (see the transition-bias caveat in [[Silent Mutation#Deeper (L2)]]); likelihood codon models address this ([[Molecular Evolution (Yang)]]).
