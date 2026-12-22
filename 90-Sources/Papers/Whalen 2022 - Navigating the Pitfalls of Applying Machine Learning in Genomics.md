---
aliases:
  - Whalen et al. 2022
  - Pitfalls of machine learning in genomics
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - domain/computer-science
  - level/L3
  - level/M1
kind: paper
tier: A
authors:
  - Sean Whalen
  - Jacob Schreiber
  - William S. Noble
  - Katherine S. Pollard
journal: Nature Reviews Genetics
year: 2022
url: "https://doi.org/10.1038/s41576-021-00434-9"
access: partial
---

# Whalen 2022 - Navigating the Pitfalls of Applying Machine Learning in Genomics

> [!abstract]
> A review of five pitfalls that arise when supervised machine learning is applied to genetics and genomics, showing how the structure of genomic data can bias performance estimates, with proposed solutions.

## Why this source

Most failures of biological machine learning are evaluation failures, not model failures. Written by computational genomics groups, this review is the standard reference for how genomic data (related samples, correlated regions, confounders, imbalanced classes) break the assumptions behind a naive evaluation.

## Coverage

Citation: Whalen S, Schreiber J, Noble WS, Pollard KS. "Navigating the pitfalls of applying machine learning in genomics". *Nature Reviews Genetics* 23(3) (March 2022); published online 26 November 2021. doi:10.1038/s41576-021-00434-9. An open-access copy is on eScholarship (University of California).

| Part | Content | Vault notes |
|---|---|---|
| Framing | Five pitfalls of supervised machine learning in genetics and genomics; how the structure of genomics data biases performance evaluations and predictions | [[Train-Test Split]], [[Data Leakage]] |
| Confounding | Confounders that inflate apparent performance, addressed with careful cross-validation and independent test sets | [[Confounding]], [[Cross-Validation]] |
| Class imbalance | Performance metrics are affected differently by imbalance; the area under the precision-recall curve is generally preferred when the rare positive class is of primary interest | [[Classification]], [[Precision and Recall]] |

## How to use it

- L3: read it before item 30 ([[Data Leakage]]) of [[Statistical Learning]], and before building any predictor on genomic data.
- M1: use it as a review checklist for published genomic predictors.

## Caveats

- Verified in this pass (web search): the citation, issue, online date and DOI, the five-pitfall organization, the focus on the structure of genomic data, confounding and the imbalance recommendation. Page numbers and the section titles of the five pitfalls were not verified and are not cited.
