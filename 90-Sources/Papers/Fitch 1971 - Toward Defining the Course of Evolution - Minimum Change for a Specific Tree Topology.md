---
aliases:
  - Fitch 1971
  - Fitch parsimony paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/biology
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Walter M. Fitch
journal: Systematic Zoology
year: 1971
url: "https://doi.org/10.2307/2412116"
access: paid
---

# Fitch 1971 - Toward Defining the Course of Evolution - Minimum Change for a Specific Tree Topology

> [!abstract]
> "Toward defining the course of evolution: minimum change for a specific tree topology": the paper that gave the fast, exact procedure counting the minimum number of state changes of a character on a given tree, now called the Fitch algorithm.

## Why this source

It is the original source of the [[Fitch Algorithm]], the textbook solution of the small parsimony problem of [[Maximum Parsimony]] and the first tree dynamic program most students implement, before [[Sankoff Algorithm|Sankoff's weighted version]] and [[Felsenstein Pruning Algorithm|Felsenstein's likelihood pruning]].

## Coverage

Citation: Fitch WM. *Systematic Zoology* 20(4):406-416 (1971). doi:10.2307/2412116 (JSTOR); the journal, now *Systematic Biology*, also lists it as doi:10.1093/sysbio/20.4.406.

| Part | Content | Vault notes |
|---|---|---|
| Problem | Minimum number of changes of state of a character on a fixed tree topology | [[Maximum Parsimony]] |
| Method | Exact and fast evaluation of that minimum, with reconstruction of ancestral states | [[Fitch Algorithm]], [[Ancestral Sequence Reconstruction]] |

## How to use it

- L2: implement the algorithm from [[Fitch Algorithm]] first, then read the paper for the original argument.
- L3: compare with the weighted generalization in [[Sankoff Algorithm]].

## Caveats

- Paid (JSTOR, Oxford Academic). Metadata checked against bibliographic records in this pass; the full text was not read here.
- Records differ slightly on the subtitle ("specific", "specified", "minimal"); the vault follows the most frequent form.
