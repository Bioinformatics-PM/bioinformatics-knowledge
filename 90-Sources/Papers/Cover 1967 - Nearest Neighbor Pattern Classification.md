---
aliases:
  - Cover and Hart 1967
  - Nearest neighbor rule paper
tags:
  - type/source
  - domain/statistics
  - domain/computer-science
  - level/L3
kind: paper
tier: S
authors:
  - Thomas M. Cover
  - Peter E. Hart
journal: IEEE Transactions on Information Theory
year: 1967
url: "https://doi.org/10.1109/TIT.1967.1053964"
access: paid
---

# Cover 1967 - Nearest Neighbor Pattern Classification

> [!abstract]
> The classic analysis of the nearest-neighbour rule: with an infinite sample, its error rate is at most twice the Bayes error rate, for any number of classes.

## Why this source

The landmark theoretical result on nearest-neighbour classification. It explains why a method with no fitted model can still be close to optimal, and it is the standard citation for the nearest-neighbour rule.

## Coverage

Citation: Cover TM, Hart PE. *IEEE Transactions on Information Theory* 13(1):21-27 (1967). doi:10.1109/TIT.1967.1053964.

| Part | Content | Vault notes |
|---|---|---|
| Rule | Assign an unclassified point to the class of its nearest previously classified point | [[K-Nearest Neighbors Algorithm]] |
| Bound | Large-sample error $R$ of the 1-NN rule satisfies $R^* \le R \le 2R^*$ for any number of classes ($R^*$ the Bayes error); for two classes $R \le 2R^*(1 - R^*)$ | [[K-Nearest Neighbors Algorithm]], [[Bias-Variance Tradeoff]] |
| Interpretation | Half of the classification information of an infinite sample is contained in the nearest neighbour | [[Classification]] |

## How to use it

- L3: read the statement of the bound after [[K-Nearest Neighbors Algorithm]]; the proofs need measure-theoretic probability.

## Caveats

- Verified in this pass (web search): authors, journal, volume, issue, pages, DOI and the statement of the bound in its general and two-class forms. The full text was not read.
- The bound is asymptotic (infinite sample); it says nothing about the error with a finite reference set.
