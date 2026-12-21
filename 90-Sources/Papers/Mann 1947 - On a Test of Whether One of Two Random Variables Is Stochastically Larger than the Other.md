---
aliases:
  - Mann and Whitney 1947
  - Mann-Whitney U test paper
tags:
  - type/source
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Henry B. Mann
  - Donald R. Whitney
journal: The Annals of Mathematical Statistics
year: 1947
url: "https://doi.org/10.1214/aoms/1177730491"
access: free
---

# Mann 1947 - On a Test of Whether One of Two Random Variables Is Stochastically Larger than the Other

> [!abstract]
> The paper that introduced the U statistic, built from the relative ranks of two samples, to test whether two continuous distributions are identical against the alternative that one variable is stochastically larger.

## Why this source

It defines the Mann-Whitney U, the form of the two-sample rank test that software reports, and frames the test's alternative as one variable tending to be larger than the other, which is still the right way to interpret it.

## Coverage

Citation: Mann HB, Whitney DR. "On a test of whether one of two random variables is stochastically larger than the other". *The Annals of Mathematical Statistics* 18(1):50-60 (1947). doi:10.1214/aoms/1177730491.

| Part | Content | Vault notes |
|---|---|---|
| Setting | Two random variables with continuous distribution functions $f$ and $g$ | [[Nonparametric Statistics]] |
| Statistic | A statistic $U$ depending on the relative ranks of the two samples, to test $f = g$ | [[Wilcoxon Rank-Sum Test]] |
| Alternative | One variable stochastically larger than the other | [[Wilcoxon Rank-Sum Test]], [[Hypothesis Testing]] |

## How to use it

- L3: read the abstract and the definition of $U$ with [[Wilcoxon Rank-Sum Test]]; the rest is mathematical.

## Caveats

- Mathematical paper; tables and recursions are superseded by software.
- Verified in this pass (web search): authors, title, journal, volume, issue, pages, year, DOI and the abstract's setting and statistic.
