---
aliases:
  - Dimension Reduction
  - Feature Extraction
  - Low-Dimensional Representation
  - Réduction de dimension
tags:
  - type/concept
  - domain/statistics
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Matrix]]"
  - "[[Matrix Rank]]"
  - "[[Orthogonal Projection]]"
  - "[[Covariance Matrix]]"
  - "[[Variance]]"
related:
  - "[[Principal Component Analysis]]"
  - "[[Feature Selection]]"
  - "[[Highly Variable Gene]]"
  - "[[Curse of Dimensionality]]"
  - "[[Low-Rank Approximation]]"
  - "[[Singular Value Decomposition]]"
  - "[[Multidimensional Scaling]]"
  - "[[Non-Negative Matrix Factorization]]"
  - "[[t-Distributed Stochastic Neighbor Embedding]]"
  - "[[Uniform Manifold Approximation and Projection]]"
  - "[[K-Means Clustering]]"
projects: []
sources:
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Modern Statistics for Modern Biology (Holmes)]]"
  - "[[HarvardX PH525x - Data Analysis for the Life Sciences]]"
  - "[[Luecken 2019 - Current Best Practices in Single-Cell RNA-Seq Analysis - A Tutorial]]"
  - "[[IHGSC 2004 - Finishing the Euchromatic Sequence of the Human Genome]]"
  - "[[Alter 2000 - Singular Value Decomposition for Genome-Wide Expression Data Processing and Modeling]]"
  - "[[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]]"
---

# Dimensionality Reduction

> [!abstract]
> Dimensionality reduction describes each sample, measured on thousands of variables, by a handful of new coordinates that keep the structure you care about (variance, distances, neighborhoods), so that the data can be seen, denoised and clustered.

## Definition

**Dimensionality reduction** replaces the $p$ variables measured on each of $n$ observations by $k \ll p$ new coordinates chosen to preserve as much of the relevant structure of the data as possible. Unsupervised methods such as [[Principal Component Analysis]] look for a low-dimensional representation that captures as much of the variation as possible, without using any outcome or label.[^isl][^msmb] It comes in two forms: **feature selection** keeps a subset of the original variables ([[Feature Selection]]), **feature extraction** builds new variables from all of them.

## Why it matters

- **Seeing the data.** A screen shows two axes; an expression profile of a human sample has a coordinate for each of the roughly 20,000 to 25,000 protein-coding genes, before counting non-coding RNAs.[^ihgsc] Every "PCA plot" of samples is a dimensionality reduction.
- **Separating signal from noise.** In genome-wide expression data, a few components capture most of the information, and removing the components that represent noise or experimental artifacts normalizes the data.[^alter]
- **Making downstream steps work.** Single-cell pipelines include feature selection and dimensionality reduction in preprocessing, before cells are clustered and visualized;[^luecken] distances, neighbor graphs and [[K-Means Clustering]] are computed in the reduced space.
- **Quality control.** Plotting samples on the first components is the usual first look at an omics dataset, and it is where batch effects often show up ([[Batch Effect]]).[^leek][^ph525]
- **Fewer samples than variables.** With 12 samples and 20,000 genes, the covariance matrix is singular and most estimates are unstable ([[Covariance Matrix#Advanced (L3)]]); working in a few dimensions is not optional.

## Core (L2)

### Why it is possible

Variables are redundant. Co-regulated genes rise and fall together, so a sample's 20,000 values are far from 20,000 independent pieces of information, and the cloud of samples lies close to a low-dimensional subspace. There is also a hard bound: after centering, $n$ samples span at most $n - 1$ dimensions whatever $p$ is ([[Matrix Rank]]). Twelve RNA-seq samples live exactly in an 11-dimensional space; describing them with 11 coordinates loses nothing, and with 2 or 3 coordinates loses whatever variation lies in the other directions.

### Selection or extraction

| | Feature selection | Feature extraction |
|---|---|---|
| Output | a subset of the original variables | new variables, each a function of all the variables |
| Typical example | the 2,000 most variable genes ([[Highly Variable Gene]]) | principal components; a pathway score averaging its genes |
| Interpretation | direct: gene names | through the weights (loadings) of each new variable |
| What is lost | the discarded variables, entirely | the directions of small variation, spread over all genes |

Pipelines often do both: select informative genes, then extract components from them.

### Linear projection

The simplest extraction projects each centered sample onto $k$ orthonormal directions $w_1, \dots, w_k$ ([[Orthogonal Projection]]). Sample $x$ gets the scores $z_j = w_j^\top (x - \bar x)$, and its reconstruction $\hat x = \bar x + \sum_j z_j w_j$ keeps only the part of $x$ that lies in the chosen subspace. Everything depends on the choice of directions:

- [[Principal Component Analysis]] picks the directions of largest variance, which are also those with the smallest reconstruction error (Mathematical representation).
- Other linear methods optimize other criteria: [[Multidimensional Scaling]] preserves a given distance matrix, [[Non-Negative Matrix Factorization]] builds nonnegative parts (L3).
- Nonlinear embeddings used to display single-cell data ([[t-Distributed Stochastic Neighbor Embedding]], [[Uniform Manifold Approximation and Projection]]) are not projections at all and are studied at M1.

```mermaid
flowchart LR
  A["counts<br/>genes x cells"] --> B["normalize and<br/>log-transform"]
  B --> C["feature selection<br/>informative genes"]
  C --> D["feature extraction<br/>PCA: top components"]
  D --> E["neighbors, clustering<br/>in the reduced space"]
  D --> F["2D embedding<br/>for display only"]
```

The order matters: transform first ([[Data Transformation]], [[Count Normalization]]), or the components describe sequencing depth and a few very highly expressed genes.

### How many dimensions?

There is no universal number. For a figure, two or three. For clustering or neighbor graphs, enough components to hold the structure and few enough to leave the noise out, usually judged from the variance explained by each component (the scree plot of [[Principal Component Analysis]]). For denoising, the components that stand above the noise floor.[^alter]

## Advanced (L3)

**The curse of dimensionality.** In high dimension, distances lose contrast: for 200 random points in the unit cube, the relative gap between the nearest and the farthest neighbor of a point shrinks from 13 in 2D to 0.035 in 10,000D (code below). When most genes carry only noise, their contributions swamp the few informative ones, nearest neighbors become arbitrary and clustering fails (Exercise 4). Methods based on neighborhoods degrade as dimension grows ([[Curse of Dimensionality]]).[^isl] Selecting informative genes and keeping the top components restores the contrast.

**What is preserved.** An orthogonal projection never lengthens a distance, so samples close in the PCA plot may be far apart in the full space, separated along a discarded direction; far apart in the plot implies far apart in reality. Classical [[Multidimensional Scaling]] of Euclidean distances returns the same coordinates as PCA (both diagonalize the centered Gram matrix $X_c X_c^\top$); with other distances, or with nonlinear embeddings, the relation between plot distance and data distance changes, which is why each method must be read on its own terms.

**Unsupervised, so unbiased?** Only if the selection step is unsupervised too. Choosing genes because they differ between two groups and then showing that the groups separate in a PCA plot proves nothing: the separation was built in ([[Heatmap]] makes the same point for clustered heatmaps).

## Mathematical representation

- Data $X \in \mathbb{R}^{n \times p}$ (rows = samples), centered $X_c = X - \mathbf{1}\bar x^\top$, $\operatorname{rank}(X_c) \le \min(n - 1, p)$.
- A $k$-dimensional linear reduction is a matrix $W \in \mathbb{R}^{p \times k}$ with orthonormal columns, $W^\top W = I_k$. Scores $Z = X_c W \in \mathbb{R}^{n \times k}$; reconstruction $\hat X_c = Z W^\top = X_c P$ with $P = W W^\top$, the orthogonal projector onto the span of $W$.
- **Pythagoras.** Each row splits into $x P$ and $x(I - P)$, orthogonal to each other, so with the Frobenius norm $\lVert A \rVert_F^2 = \sum_{ij} a_{ij}^2$:
$$\underbrace{\lVert X_c \rVert_F^2}_{\text{total}} = \underbrace{\lVert X_c W \rVert_F^2}_{\text{retained}} + \underbrace{\lVert X_c - X_c W W^\top \rVert_F^2}_{\text{reconstruction error}}.$$
Divided by $n - 1$, the three terms are the total variance (sum of the variable variances, the trace of the [[Covariance Matrix]]), the variance of the scores and the variance lost. Since the total is fixed, **minimizing reconstruction error and maximizing retained variance are the same problem**; its solution is PCA.
  > [!tip] In plain words
  > Each data point is cut into a part that is kept and a part that is lost. The two are at right angles, so their squared sizes add up, as in Pythagoras. With a total of 100 and 80 retained, the error is 20.
- **Contraction.** For samples $x$, $y$: $\lVert P(x - y) \rVert \le \lVert x - y \rVert$, with equality iff $x - y$ lies in the subspace.

## Computational representation

The projection by hand on the invented data of the Worked example, then the contraction property with NumPy, then distance concentration:

```python
import math

X = [[2, 3, 3], [3, 5, 1], [4, 4, 2], [6, 8, 2], [7, 7, 1], [8, 9, 3]]  # invented: 6 samples x genes A, B, C
n, p = len(X), len(X[0])
means = [sum(col) / n for col in zip(*X)]
Xc = [[v - m for v, m in zip(row, means)] for row in X]
w = [1 / math.sqrt(2), 1 / math.sqrt(2), 0]                  # unit direction "A and B together"
z = [sum(a * b for a, b in zip(row, w)) for row in Xc]         # 1 score per sample
total = sum(v * v for row in Xc for v in row) / (n - 1)        # total variance = sum of gene variances
kept = sum(s * s for s in z) / (n - 1)
resid = sum((v - s * wj) ** 2 for row, s in zip(Xc, z) for v, wj in zip(row, w)) / (n - 1)
print(means, [round(s, 3) for s in z])
print(round(total, 3), round(kept, 3), round(resid, 3), round(kept / total, 3))

import numpy as np
A = np.array(X, dtype=float); Ac = A - A.mean(axis=0)
W = np.array([w]).T                                            # p x k with k = 1
Z = Ac @ W
D_full = np.linalg.norm(Ac[:, None] - Ac[None, :], axis=2)
D_proj = np.abs(Z - Z.T)
print(np.all(D_proj <= D_full + 1e-12), round(D_full[0, 1], 3), round(D_proj[0, 1], 3))

rng = np.random.default_rng(0)
for dim in (2, 10, 100, 1000, 10000):
    P = rng.uniform(size=(200, dim))                           # 200 random points
    d = np.linalg.norm(P[1:] - P[0], axis=1)                   # distances from point 0
    print(dim, round((d.max() - d.min()) / d.min(), 3))
```

```text
[5.0, 6.0, 2.0] [-4.243, -2.121, -2.121, 2.121, 2.121, 4.243]
12.0 10.8 1.2 0.9
True 3.0 2.121
2 13.182
10 2.358
100 0.38
1000 0.111
10000 0.035
```

Real data are stored genes × samples in most files and samples × variables in most formulas: transpose deliberately. Libraries return scores and directions as arrays; record which genes and which transformation produced them, since the components are meaningless without that context.

## Worked example

> [!example] Three genes summarized by one axis (invented data)
> Six samples measure genes A, B and C: $(2,3,3)$, $(3,5,1)$, $(4,4,2)$, $(6,8,2)$, $(7,7,1)$, $(8,9,3)$.
> 1. **Center.** Means $(5, 6, 2)$; centered rows $(-3,-3,1)$, $(-2,-1,-1)$, $(-1,-2,0)$, $(1,2,0)$, $(2,1,-1)$, $(3,3,1)$.
> 2. **Variances** (divisor 5): A $28/5 = 5.6$, B $5.6$, C $4/5 = 0.8$; total 12. Covariances: A-B $26/5 = 5.2$, A-C and B-C exactly 0. A and B are strongly co-expressed ($r = 5.2/5.6 = 0.93$), C varies independently and little.
> 3. **Project** on $w = (1, 1, 0)/\sqrt{2}$, "A and B together": scores $(-6, -3, -3, 3, 3, 6)/\sqrt2$, variance $(36 + 9 + 9 + 9 + 9 + 36)/(2 \times 5) = 10.8$, or $w^\top S w = (5.6 + 5.6 + 2 \times 5.2)/2 = 10.8$.
> 4. **Account.** Retained $10.8/12 = 90\%$; lost $1.2$, made of C ($0.8$) and the contrast A minus B ($0.4$). One coordinate replaces three with 10 % of the variance lost.
> 5. **Distances.** Samples 1 and 2 are $\sqrt{1 + 4 + 4} = 3$ apart in 3D but $|{-4.243} + 2.121| = 2.121$ apart on the axis: the projection shrinks them, as it shrinks every pair.
>
> Because C is uncorrelated with A and B, this direction is the first principal component ([[Principal Component Analysis]] finds it without guessing). Biologically, the axis is a "module score" for the A-B program; whether the discarded C matters is a scientific question, not a numerical one.

## Common misconceptions

> [!warning] "Dimensionality reduction throws genes away"
> Only feature selection does. A principal component is a weighted sum of all genes; every gene still contributes through its weight, and the weights can be inspected.

> [!warning] "Distances in the 2D plot are the distances between samples"
> A projection only shrinks distances (Mathematical representation), so two samples that overlap in the plot may differ strongly along a discarded axis. Nonlinear embeddings distort distances in less predictable ways. Check how much variance the plotted axes hold before reading closeness as similarity.

> [!warning] "The first axes show the biology"
> They show the largest variation, which may be technical: sequencing depth, RNA quality, processing date. Batch effects are often the dominant structure revealed by exploratory analysis of high-throughput data.[^leek] Color the plot by every technical variable before interpreting it.

> [!warning] "Keeping more dimensions is always safer"
> Extra dimensions are mostly noise once the structure is captured, and noise dimensions dilute distances (Advanced, Exercise 4). Reduction is a bias-variance choice, not a loss to be minimized at all costs.

## Exercises

> [!question] Exercise 1 (L2)
> An RNA-seq experiment has 12 samples and 20,000 genes. What is the largest dimension of the subspace spanned by the centered samples? How many coordinates describe them without any loss?

> [!success]- Solution
> $\operatorname{rank}(X_c) \le \min(n - 1, p) = 11$: centering makes the 12 centered rows sum to zero, so they are linearly dependent and span at most 11 dimensions. Eleven coordinates (for example, the 11 principal components with nonzero variance) describe the samples exactly; all sample-to-sample distances are preserved.

> [!question] Exercise 2 (L2)
> Classify each step as feature selection or feature extraction, linear or not: (a) keep the 2,000 most variable genes; (b) PCA; (c) replace 30 interferon-response genes by the mean of their z-scores; (d) drop genes with fewer than 10 reads in every sample; (e) a t-SNE embedding.

> [!success]- Solution
> (a) Selection (unsupervised, by variance). (b) Linear extraction, weights learned from the data. (c) Linear extraction with fixed, equal weights chosen from prior knowledge: a one-dimensional score. (d) Selection (filtering). (e) Nonlinear extraction: no weight vector maps a gene profile to its coordinates.

> [!question] Exercise 3 (L2)
> Prove that projecting onto a subspace never increases the distance between two samples, and say when the distance is unchanged.

> [!success]- Solution
> Let $P$ be the orthogonal projector and $v = x - y$. Then $v = Pv + (I - P)v$ with the two parts orthogonal, so $\lVert v \rVert^2 = \lVert Pv \rVert^2 + \lVert (I - P)v \rVert^2 \ge \lVert Pv \rVert^2$, and $Pv = Px - Py$ by linearity. Equality holds iff $(I - P)v = 0$, i.e. the difference between the two samples lies entirely in the retained subspace.

> [!question] Exercise 4 (L3, Python)
> Forty invented samples in two states differ by $\pm 1.5$ in 10 informative genes (SD 1). Add 0, 100, 1,000 and 10,000 pure-noise genes (SD 1). Cluster with $k = 2$ on (i) all genes, (ii) the 10 most variable genes, (iii) the first two principal components, and report the agreement with the true states.

> [!success]- Solution
> ```python
> import numpy as np
>
> def kmeans_np(X, k, rng, max_iter=100):   # as in K-Means Clustering, Implementation
>     C = X[rng.choice(len(X), size=k, replace=False)]
>     for _ in range(max_iter):
>         d2 = ((X[:, None, :] - C[None, :, :]) ** 2).sum(axis=2)
>         labels = d2.argmin(axis=1)
>         newC = np.array([X[labels == j].mean(axis=0) if np.any(labels == j) else C[j]
>                          for j in range(k)])
>         if np.allclose(newC, C):
>             break
>         C = newC
>     return labels, C, float(((X - C[labels]) ** 2).sum())
>
>
> rng = np.random.default_rng(2)
> group = np.repeat([0, 1], 20)                                   # 40 invented samples, 2 states
> signal = np.where(group[:, None] == 1, 1.5, -1.5) + rng.normal(size=(40, 10))   # 10 informative genes
>
> def agreement(data):
>     best = min((kmeans_np(data, 2, rng) for _ in range(10)), key=lambda r: r[2])
>     a = (best[0] == group).mean()
>     return round(max(a, 1 - a), 2)
>
> for n_noise in (0, 100, 1000, 10000):
>     X = np.hstack([signal, rng.normal(size=(40, n_noise))])     # pure-noise genes, same sd
>     Xc = X - X.mean(axis=0)
>     top = np.argsort(X.var(axis=0))[::-1][:10]                  # 10 most variable genes
>     U, d, Vt = np.linalg.svd(Xc, full_matrices=False)
>     pcs = U[:, :2] * d[:2]                                      # first 2 principal components
>     print(n_noise, agreement(X), agreement(X[:, top]), agreement(pcs))
> ```
> ```text
> 0 1.0 1.0 1.0
> 100 1.0 1.0 1.0
> 1000 0.88 1.0 1.0
> 10000 0.52 1.0 0.88
> ```
> With 10,000 noise genes, clustering on all genes is at chance: each squared distance gains about $2 \times 10{,}000$ from noise, whose random fluctuations exceed the separation of 90 contributed by the 10 informative genes. Selecting the most variable genes recovers the states perfectly here, because informative genes have variance $1 + 1.5^2 = 3.25$ against about 1. PCA helps but degrades when noise dimensions vastly outnumber samples: the leading direction itself becomes noisy.

> [!question] Exercise 5 (L3)
> Using the Pythagoras identity, show that among unit vectors $w$, maximizing the variance of the scores $X_c w$ is equivalent to minimizing the reconstruction error. For the Worked example, compare the retained fraction for $w = (1, 0, 0)$ and $w = (1, 1, 0)/\sqrt{2}$.

> [!success]- Solution
> With $k = 1$, $\lVert X_c \rVert_F^2 = \lVert X_c w \rVert^2 + \lVert X_c - X_c w w^\top \rVert_F^2$ and the left side does not depend on $w$, so the largest first term on the right gives the smallest second term. Retained fractions: $w = (1, 0, 0)$ keeps gene A only, $5.6/12 = 46.7\%$; $w = (1, 1, 0)/\sqrt2$ keeps $10.8/12 = 90\%$. Combining co-expressed genes beats keeping any single one, which is the case for extraction over selection when variables are redundant.

## Mastery checklist

- [ ] 1 Recognized: I can say what dimensionality reduction is and give an example of selection and of extraction.
- [ ] 2 Understood: I can explain why omics data can be reduced (redundancy, rank at most $n - 1$), what a projection keeps and loses, and why noise dimensions hurt distances.
- [ ] 3 Practiced: I can project data onto given directions, compute the retained variance and verify the Pythagoras identity in Python.
- [ ] 4 Applied: I reduced a real expression dataset (selected genes, then components), colored the plot by biological and technical variables, and justified the number of dimensions kept.
- [ ] 5 Explained: I can teach the equivalence between variance retained and reconstruction error, the curse of dimensionality, and what each family of methods preserves or distorts.

## References

[^isl]: [[An Introduction to Statistical Learning (James)]], ch. 12 "Unsupervised Learning" (principal components as a low-dimensional representation); the curse of dimensionality is discussed with nearest-neighbor methods in the regression chapter.
[^msmb]: [[Modern Statistics for Modern Biology (Holmes)]], exploration and structure part (multivariate analysis).
[^ph525]: [[HarvardX PH525x - Data Analysis for the Life Sciences]], PH525.2x to 4x (high-dimensional data analysis, dimension reduction).
[^luecken]: [[Luecken 2019 - Current Best Practices in Single-Cell RNA-Seq Analysis - A Tutorial]], pre-processing steps (feature selection, dimensionality reduction) before downstream analysis.
[^ihgsc]: [[IHGSC 2004 - Finishing the Euchromatic Sequence of the Human Genome]], International Human Genome Sequencing Consortium, *Nature* 431:931-945 (20,000 to 25,000 protein-coding genes).
[^alter]: [[Alter 2000 - Singular Value Decomposition for Genome-Wide Expression Data Processing and Modeling]], *PNAS* 97(18):10101-10106.
[^leek]: [[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]], *Nature Reviews Genetics* 11(10):733-739.
