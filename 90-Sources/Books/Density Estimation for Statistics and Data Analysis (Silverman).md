---
aliases:
  - Silverman 1986
  - Density Estimation (Silverman)
tags:
  - type/source
  - domain/statistics
  - level/L3
  - level/M1
kind: book
tier: S
authors:
  - Bernard W. Silverman
institution: Chapman and Hall (Monographs on Statistics and Applied Probability 26)
year: 1986
edition: "1st"
url: "https://www.routledge.com/Density-Estimation-for-Statistics-and-Data-Analysis/Silverman/p/book/9780412246203"
access: paid
---

# Density Estimation for Statistics and Data Analysis (Silverman)

> [!abstract]
> The classic short monograph on estimating a probability density from data, centred on the kernel method and on the practical choice of its smoothing parameter.

## Why this source

It is the reference written for users rather than theorists: it explains what density estimates are for (exploration, presentation, input to other methods), how the kernel estimator behaves, and how to choose the bandwidth. The bandwidth rule of thumb it proposed, $h = 0.9\,A\,n^{-1/5}$ with $A = \min(\text{standard deviation}, \text{interquartile range}/1.34)$, is still the default of common software and is usually called Silverman's rule of thumb.

## Coverage

Citation: Silverman BW. *Density Estimation for Statistics and Data Analysis*. Monographs on Statistics and Applied Probability 26. Chapman and Hall, London (1986). ISBN 978-0-412-24620-3. Reissued by Routledge as an e-book (2018).

| Part | Content | Vault notes |
|---|---|---|
| Ch. 1 Introduction; ch. 2 Survey of existing methods | What density estimates are for; histograms and other estimators | [[Histogram]], [[Kernel Density Estimation]] |
| Ch. 3 The kernel method for univariate data | Definition, bias and variance, optimal bandwidth, choice of kernel, rules of thumb (the 0.9 rule, eq. 3.31), data-driven bandwidth choice | [[Kernel Density Estimation]], [[Bias-Variance Tradeoff]], [[Cross-Validation]] |
| Ch. 4 The kernel method for multivariate data | Multivariate kernels and their difficulties | [[Kernel Density Estimation]], [[Curse of Dimensionality]] |
| Ch. 5 Three important methods; ch. 6 Density estimation in action | Nearest-neighbour, adaptive and penalized likelihood estimators; applications (discriminant analysis, cluster analysis, bump hunting) | [[Kernel Density Estimation]], [[Clustering]] |

## How to use it

- L3: chapter 3 after [[Histogram]] and [[Probability Density Function]]; it is short and readable.
- M1: chapters 4 to 6 for multivariate and adaptive estimators.

## Caveats

- Pre-dates modern bandwidth selectors (plug-in methods) and software; read a recent review for current practice.
- Verified in this pass (web search): title, author, publisher, series number, year, ISBN, chapter titles (from a library record), and the rule of thumb $0.9\,A\,n^{-1/5}$ attributed to page 48, eq. (3.31), with the factor reduced from 1.06 to 0.9 so as not to miss bimodality (through R documentation and a published review, not the book itself).
