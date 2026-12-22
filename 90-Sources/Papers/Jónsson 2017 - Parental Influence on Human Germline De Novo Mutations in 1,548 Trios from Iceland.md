---
aliases: []
tags:
  - type/source
  - domain/biology
  - domain/bioinformatics
  - level/L3
  - level/M1
kind: paper
tier: S
authors:
  - Hákon Jónsson
  - et al.
journal: Nature
year: 2017
url: "https://doi.org/10.1038/nature24018"
access: paid
---

# Jónsson 2017 - Parental Influence on Human Germline De Novo Mutations in 1,548 Trios from Iceland

> [!abstract]
> Whole-genome sequencing of 1,548 Icelandic parent-offspring trios, separating the effects of the father's and the mother's age on the number and type of new mutations in their children.

## Why this source

It extends [[Kong 2012 - Rate of De Novo Mutations and the Importance of Father's Age to Disease Risk]] from 78 to 1,548 trios and, by phasing de novo mutations to a parent, measures the maternal age effect that the earlier study could not separate. It is a model of what trio sequencing at scale can measure.

## Coverage

Citation: Jónsson H, et al. "Parental influence on human germline de novo mutations in 1,548 trios from Iceland". *Nature* 549(7673):519-522 (2017; online 20 September 2017). doi:10.1038/nature24018. PMID 28959963.

| Part | Content | Vault notes |
|---|---|---|
| Data | 108,778 de novo mutations in 1,548 trios | [[Mutation Rate]], [[Trio Analysis]] |
| Parental age | De novo mutations from mothers increase by 0.37 per year of age (95 % CI 0.32-0.43), a quarter of the 1.51 per year from fathers (95 % CI 1.45-1.57) | [[Mutation Rate]] |
| Parent of origin | 42,961 de novo mutations phased to a parent by at least one method, including read-pair tracing to nearby phased variants | [[Haplotype]], [[Haplotype Phasing]] |
| Spectrum | With maternal age, CpG>TpG de novo mutations decrease (0.26 % per year) and C>G increase (0.33 % per year); clustered mutations rise faster with the mother's age | [[Mutation]], [[Mutation Rate]] |
| Regional variation | A 20 Mb region of chromosome 8p with a maternal C>G rate up to 50-fold greater than the rest of the genome | [[Mutation Rate]] |

Cited in [[Mutation Rate]] and [[Haplotype]].

## How to use it

- L3: read the main figure on parental age after [[Mutation Rate]].
- M1: read the methods on parent-of-origin assignment and on clustered mutations.

## Caveats

- One population; rates and age slopes are estimates with confidence intervals, and depend on how callable regions and false positives are handled.
- Verified in this pass (web search): first author, title, journal, volume, issue, pages, dates, DOI, PMID, and the figures in the table (from the article text as quoted by the search results). The rest of the author list was not checked.
