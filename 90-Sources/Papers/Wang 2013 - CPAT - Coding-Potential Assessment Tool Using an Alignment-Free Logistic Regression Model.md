---
aliases:
  - CPAT
  - Coding-Potential Assessment Tool
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Liguo Wang
journal: Nucleic Acids Research
year: 2013
url: "https://doi.org/10.1093/nar/gkt006"
access: free
---

# Wang 2013 - CPAT - Coding-Potential Assessment Tool Using an Alignment-Free Logistic Regression Model

> [!abstract]
> The paper of CPAT, a tool that classifies transcripts as protein-coding or non-coding with a logistic regression model on four sequence features, without alignment.

## Why this source

Deciding whether a newly assembled transcript is coding or non-coding is a routine step of transcriptome annotation and of long non-coding RNA discovery. CPAT is a compact, readable example of a binary classifier built from a few interpretable features, with its training and evaluation described in full.

## Coverage

Citation: Wang L, et al. "CPAT: Coding-Potential Assessment Tool using an alignment-free logistic regression model". *Nucleic Acids Research* 41(6):e74 (2013). doi:10.1093/nar/gkt006. Free full text at PMC3616698.

| Part | Content | Vault notes |
|---|---|---|
| Model | Logistic regression on four features: ORF size, ORF coverage, the Fickett TESTCODE statistic and hexamer usage bias | [[Classification]], [[Logistic Regression]], [[Open Reading Frame]] |
| Evaluation | Reported sensitivity 0.96 and specificity 0.97 on the authors' test data, compared with alignment-based tools; much faster than them | [[Sensitivity and Specificity]] |
| Motivation | Earlier coding-potential predictors relied on alignments | [[Non-Coding RNA]] |

## How to use it

- L2: read the abstract and the feature definitions as a worked example of [[Classification]].
- L3: re-implement the four-feature model on a small set of annotated transcripts, with a held-out test set ([[Train-Test Split]]).

## Caveats

- Verified in this pass (web search): the first author, title, journal, volume, DOI, PMC number, the four features and the reported performance. The performance figures are the authors' own evaluation.
- The tool has later versions and prebuilt models for several species; this note covers the 2013 paper only.
