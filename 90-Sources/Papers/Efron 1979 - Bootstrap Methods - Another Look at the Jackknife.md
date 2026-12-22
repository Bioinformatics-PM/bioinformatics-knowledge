---
aliases:
  - Efron 1979
  - Bootstrap paper
tags:
  - type/source
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Bradley Efron
journal: The Annals of Statistics
year: 1979
url: "https://doi.org/10.1214/aos/1176344552"
access: free
---

# Efron 1979 - Bootstrap Methods - Another Look at the Jackknife

> [!abstract]
> The paper that introduced the bootstrap: a general method that estimates the sampling distribution of a statistic by recomputing it on samples drawn from the data themselves, with the jackknife shown to be a linear approximation to it.

## Why this source

It is the origin of the bootstrap, now the default way to attach a standard error or an interval to a statistic without a formula (a median, a correlation, a tree). Its abstract states the two results a learner needs: the bootstrap works satisfactorily on a variety of estimation problems, and the older jackknife is a linear approximation to it.

## Coverage

Citation: Efron B. "Bootstrap methods: another look at the jackknife". *The Annals of Statistics* 7(1):1-26 (January 1979). doi:10.1214/aos/1176344552. JSTOR 2958830. Written up from the 1977 Rietz Lecture.

| Part | Content | Vault notes |
|---|---|---|
| Method | The bootstrap: resampling from the observed data to estimate the sampling distribution of a statistic | [[Bootstrap]], [[Sampling Distribution]] |
| Jackknife | The jackknife as a linear approximation to the bootstrap | [[Bootstrap]], [[Estimator]] |
| Examples | Performance on a variety of estimation problems | [[Bootstrap]] |

## How to use it

- L2: read the abstract and the first section with [[Bootstrap]]; the idea is simple, the examples are the point.
- L3: the jackknife comparison, after [[Estimator]] (bias and variance).

## Caveats

- Theory of when the bootstrap works or fails came later; this paper is the starting point, not the final word.
- Verified in this pass: author, title, journal, volume, issue, pages, date, DOI, JSTOR identifier, Rietz Lecture origin and the abstract's two claims; the body was not read in full.
