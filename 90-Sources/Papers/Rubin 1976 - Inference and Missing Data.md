---
aliases:
  - Rubin 1976
  - Missing at random paper
tags:
  - type/source
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Donald B. Rubin
journal: Biometrika
year: 1976
url: "https://dash.harvard.edu/entities/publication/73120378-8764-6bd4-e053-0100007fdf3b"
access: paid
---

# Rubin 1976 - Inference and Missing Data

> [!abstract]
> The paper that defined "missing at random": it states the conditions under which the process that caused data to be missing can be ignored when making inferences from the observed data.

## Why this source

Every discussion of missing values (MCAR, MAR, MNAR, ignorable missingness) goes back to this paper. Rubin treats missingness as a random process with its own distribution and asks when an analysis that ignores it is still correct. The answer, missing at random (plus "observed at random" for sampling-distribution inference, plus distinct parameters for likelihood and Bayesian inference), is the frame in which imputation methods are judged today.

## Coverage

Citation: Rubin DB. "Inference and missing data". *Biometrika* 63(3):581-592 (1976). Published with a comment by R.J.A. Little and a reply by the author.

| Part | Content | Vault notes |
|---|---|---|
| Missingness as a process | The pattern of missing values is a random variable whose distribution may depend on the data | [[Missing Data]] |
| Missing at random, observed at random | Ignoring the missingness process is justified for sampling-distribution inference when the missing data are missing at random and the observed data are observed at random; these are the weakest general conditions under which ignoring it always gives correct inferences | [[Missing Data]] |
| Likelihood and Bayesian inference | Ignoring the process is appropriate when the data are missing at random and the parameters of the missingness process are distinct from the parameters of interest | [[Missing Data]], [[Maximum Likelihood Estimation]], [[Bayesian Inference]] |

Cited in [[Missing Data]].

## How to use it

- L2: learn the three mechanisms with [[Missing Data#Core (L2)]]; the paper itself is not needed at this level.
- L3: read the definitions and the main results after [[Maximum Likelihood Estimation]], and compare with the factorization in [[Missing Data#Mathematical representation]].

## Caveats

- Technical and short on examples; a textbook treatment is easier to start with.
- The labels MCAR ("missing completely at random", the case where data are both missing at random and observed at random) and MNAR came into common use after this paper; later commentary also notes that "missing at random" is easily misread, since it is conditional on the observed data.
- Access: the Biometrika version is behind a paywall; the Harvard DASH record above was not checked for an open copy.
- Verified in this pass (web search): author, title, journal, volume, issue, pages, year, the comment and reply, and the main results summarized in the table, from the abstract as reproduced in bibliographic records. The full text was not read.
