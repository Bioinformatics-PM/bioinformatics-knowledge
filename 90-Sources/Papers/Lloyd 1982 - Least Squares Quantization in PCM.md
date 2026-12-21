---
aliases:
  - Lloyd 1982
  - Lloyd's algorithm paper
tags:
  - type/source
  - domain/statistics
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Stuart P. Lloyd
journal: IEEE Transactions on Information Theory
year: 1982
url: "https://doi.org/10.1109/TIT.1982.1056489"
access: paid
---

# Lloyd 1982 - Least Squares Quantization in PCM

> [!abstract]
> The signal-processing paper behind "Lloyd's algorithm": the necessary conditions for an optimal least-squares quantizer and an iteration that alternates them, the procedure now run as k-means clustering.

## Why this source

K-means clustering is usually taught from textbooks, but its standard iteration carries Lloyd's name. This paper is the primary reference for it: it treats the problem of choosing a finite set of quantization levels (quanta) and the intervals mapped to them so that the mean squared quantization noise is minimal, which is the one-dimensional version of minimizing the within-cluster sum of squares.

## Coverage

Citation: Lloyd SP. "Least squares quantization in PCM". *IEEE Transactions on Information Theory* 28(2):129-137 (March 1982). doi:10.1109/TIT.1982.1056489.

| Part | Content | Vault notes |
|---|---|---|
| Problem | Optimal finite quantization of a signal for pulse-code modulation (PCM): quanta and quantization intervals that minimize the noise (mean squared error) | [[K-Means Clustering]] |
| Method | Necessary conditions for an optimal quantization scheme, and an iterative method that satisfies them in turn (the origin of Lloyd's algorithm) | [[K-Means Clustering]], [[Optimization Problem]] |
| Results | Optimal schemes for $2^b$ quanta, $b = 1, \dots, 7$, computed numerically for Gaussian and Laplacian signal amplitudes | [[Normal Distribution]] |

## How to use it

- L2: read the problem statement and compare it with the k-means objective in [[K-Means Clustering]]: a quantum is a cluster center, an interval is a cluster.
- L3: follow the argument that each condition, applied alone, cannot increase the error; it is the convergence argument of Lloyd's algorithm.

## Caveats

- Verified in this pass (web search): author, title, journal, volume, issue, pages, date, DOI and the abstract content summarized above. The full text was not read.
- Secondary sources say the method was written up at Bell Laboratories in 1957 and circulated long before this publication; that history was not checked against a tier S-B source.
- Access marked paid: IEEE Xplore is subscription-based.
