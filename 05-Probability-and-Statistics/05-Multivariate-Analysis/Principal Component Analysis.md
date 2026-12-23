---
aliases:
  - PCA
  - Principal Components
  - Principal Component
  - Loadings
  - Scree Plot
  - Biplot
  - Analyse en composantes principales
  - ACP
tags:
  - type/concept
  - domain/statistics
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Covariance Matrix]]"
  - "[[Eigenvalues and Eigenvectors]]"
  - "[[Symmetric Matrix]]"
  - "[[Orthogonal Projection]]"
  - "[[Dimensionality Reduction]]"
  - "[[Standard Score]]"
related:
  - "[[Singular Value Decomposition]]"
  - "[[Spectral Theorem]]"
  - "[[Lagrange Multiplier]]"
  - "[[Low-Rank Approximation]]"
  - "[[Data Transformation]]"
  - "[[Batch Effect]]"
  - "[[Batch Effect Correction]]"
  - "[[Population Structure]]"
  - "[[Population Stratification]]"
  - "[[Genome-Wide Association Study]]"
  - "[[Multidimensional Scaling]]"
  - "[[Correspondence Analysis]]"
  - "[[K-Means Clustering]]"
projects: []
sources:
  - "[[Jolliffe 2016 - Principal Component Analysis - A Review and Recent Developments]]"
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Modern Statistics for Modern Biology (Holmes)]]"
  - "[[MIT 18.065 - Matrix Methods in Data Analysis, Signal Processing, and Machine Learning]]"
  - "[[Introduction to Linear Algebra (Strang)]]"
  - "[[Alter 2000 - Singular Value Decomposition for Genome-Wide Expression Data Processing and Modeling]]"
  - "[[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]]"
  - "[[Price 2006 - Principal Components Analysis Corrects for Stratification in Genome-Wide Association Studies]]"
  - "[[Novembre 2008 - Genes Mirror Geography Within Europe]]"
---

# Principal Component Analysis

> [!abstract]
> PCA rotates a cloud of samples so that the first axis follows the direction of largest variance, the second the largest remaining variance at right angles, and so on; keeping the first few axes summarizes thousands of genes or SNPs in a handful of coordinates. The axes are the eigenvectors of the covariance matrix, computed in practice from the SVD of the centered data.

## Definition

**Principal component analysis** replaces $p$ correlated variables by new variables, the **principal components** (PCs), that are linear combinations of the centered originals, uncorrelated with each other, and that successively maximize variance: the first has the largest possible variance, the second the largest among those uncorrelated with the first, and so on. Finding them reduces to an eigenvalue/eigenvector problem for the covariance matrix.[^jolliffe][^isl] The weights defining a component form its **loading vector** (a unit vector), and the values of the component for each sample are its **scores**.[^isl] The same components come out of the [[Singular Value Decomposition]] of the centered data matrix.[^alter][^18065]

## Why it matters

- **First look at RNA-seq data.** A plot of samples on PC1 and PC2, colored by condition, batch and other covariates, shows whether replicates agree, whether a sample is an outlier, and whether processing batches dominate; batch effects are often the main structure revealed by such exploratory analyses ([[Batch Effect]]).[^leek]
- **Population structure.** The leading PCs of genome-wide genotypes are axes of ancestry: for about 3,000 Europeans genotyped at more than half a million sites, a two-dimensional PCA summary resembles a map of Europe.[^novembre] Including such PCs as covariates corrects association tests for population stratification ([[Population Structure]], [[Population Stratification]], [[Genome-Wide Association Study]]).[^price]
- **Expression programs and artifacts.** Applied to expression matrices, the SVD yields "eigengenes" and "eigenarrays"; a few of them capture most of the information, and filtering out those that represent noise or artifacts normalizes the data.[^alter]
- **Preprocessing.** Clustering, neighbor graphs and 2D embeddings of single cells are computed on the top PCs, not on all genes ([[Dimensionality Reduction]]).

## Core (L2)

### Setup

Data $X$ with $n$ rows (samples) and $p$ columns (genes or SNPs), each column **centered** on its mean to give $X_c$; the sample [[Covariance Matrix]] is $S = \frac{1}{n-1} X_c^\top X_c$. Expression files are usually genes × samples: transpose first.

### The first component maximizes variance

The scores of the samples along a unit direction $w$ are $X_c w$, with variance $\frac{1}{n-1}\lVert X_c w \rVert^2 = w^\top S w$. PC1 solves

$$\max_{w} \; w^\top S w \quad \text{subject to} \quad w^\top w = 1.$$

> [!tip] In plain words
> Picture an oval cloud of points and an arrow of length 1 that can point anywhere. For each direction, measure how spread out the points are along it. PC1 is the direction with the largest spread: the long axis of the oval.

Without the constraint the variance grows with $\lVert w \rVert$ forever. With a [[Lagrange Multiplier]] $\lambda$, set the gradient of $w^\top S w - \lambda (w^\top w - 1)$ to zero: $2Sw - 2\lambda w = 0$, i.e.

$$S w = \lambda w,$$

so a candidate must be an eigenvector of $S$ ([[Eigenvalues and Eigenvectors]]), and then $w^\top S w = \lambda w^\top w = \lambda$: the variance along an eigenvector is its eigenvalue. The maximum is reached at the eigenvector of the **largest** eigenvalue $\lambda_1$.

> [!tip] In plain words
> Multiplying by $S$ usually turns an arrow. The main axes of the cloud are the exceptions: $S$ only stretches them, by a factor $\lambda$. So the search for the best direction comes down to a short list of candidates, one per axis.

### The next components

PC2 maximizes $w^\top S w$ over unit vectors orthogonal to $v_1$. Orthogonal and uncorrelated are the same thing here: $\operatorname{Cov}(X_c v_1, X_c w) = v_1^\top S w = \lambda_1 v_1^\top w$, zero exactly when $w \perp v_1$. The solution is the eigenvector of the second largest eigenvalue, and so on. Because $S$ is symmetric and positive semidefinite, its eigenvalues are real and nonnegative and its eigenvectors can be chosen orthonormal ([[Symmetric Matrix]], [[Spectral Theorem]]), so the procedure always delivers $p$ orthogonal directions.

### What you get

- **Loadings** $V = [v_1 \cdots v_p]$, an orthogonal matrix; **scores** $Z = X_c V$, one row per sample.
- **Variances** $\operatorname{Var}(z_j) = \lambda_j$, and the components are uncorrelated: $\frac{1}{n-1} Z^\top Z = \operatorname{diag}(\lambda_1, \dots, \lambda_p)$.
- **Nothing is lost by rotating**: $\sum_j \lambda_j = \operatorname{tr}(S) = \sum_j s_{jj}$, the total variance.
- **Proportion of variance explained** $\mathrm{PVE}_j = \lambda_j / \sum_l \lambda_l$; plotted against $j$ it is the **scree plot**, and one keeps the components before the "elbow" where the curve flattens, or enough to reach a cumulative share. There is no single correct number.[^isl]
- At most $\min(n - 1, p)$ eigenvalues are nonzero ([[Covariance Matrix#Advanced (L3)]]).

### Two routes: eigen-decomposition or SVD

Write the thin SVD of the centered data, $X_c = U D V^\top$ ($U$: $n \times r$ with orthonormal columns, $D = \operatorname{diag}(d_1 \ge \dots \ge d_r > 0)$, $V$: $p \times r$, $r = \operatorname{rank}(X_c)$). Then

$$S = \frac{1}{n-1} V D U^\top U D V^\top = V \, \frac{D^2}{n-1} \, V^\top,$$

an eigen-decomposition of $S$: the right singular vectors are the loadings, $\lambda_j = d_j^2/(n-1)$, and the scores are $X_c V = U D$.[^18065][^strang][^alter] The SVD route is preferable because it never forms $S$ (for 20,000 genes, $4 \times 10^8$ entries, 3.2 GB in 64-bit floats) and because forming $X_c^\top X_c$ squares the singular values, which loses the precision of the small components. Both routes give the same answer up to the sign of each component (Computational representation).

> [!tip] In plain words
> The columns of $U$ have length 1 and are at right angles, so $U^\top U$ disappears. What is left shows the axes directly: $V$ holds the directions, and $D$ gives the variance along each. With $d_1 = 6$ and $n = 10$, that variance is 36/9 = 4.

### Scaling choices

1. **Center** every variable, always; otherwise PC1 mostly points toward the mean.
2. **Transform** skewed data first: on raw counts, a few highly expressed genes carry most of the variance; log or variance-stabilizing transformations are applied before PCA of sequencing data ([[Data Transformation]]).[^msmb]
3. **Scale or not.** PCA of the covariance matrix lets high-variance variables dominate; PCA of z-scores (the correlation matrix) gives each variable unit variance. When variables are in different units, scale, or the one with the largest numbers takes PC1 (Exercise 5).[^isl] When they share a unit, as log expression values do, not scaling keeps the weight of strongly varying genes, while scaling also promotes thousands of noise-level genes to the same weight.

### Reading the output

- **Scores plot** (samples on PC1 × PC2): look for groups, gradients and outliers, then color by every known covariate.
- **Loadings**: the genes with the largest $|v_{jk}|$ drive component $j$; genes with opposite signs move in opposite directions along it.
- **Biplot**: scores as points and loadings as arrows on the same axes, to see which variables separate which samples.[^isl]
- **Signs are arbitrary**: $(v_j, z_j)$ and $(-v_j, -z_j)$ are equally valid, so two programs may return mirrored plots.[^isl]

![[pca-2d-projection-scree.svg]]

## Advanced (L3)

**The closest subspace.** The first $k$ loading vectors span the $k$-dimensional affine subspace closest to the samples in total squared distance,[^isl] and $U_k D_k V_k^\top$ (the truncated SVD) is the best rank-$k$ approximation of $X_c$ in Frobenius norm, with error $\sum_{j > k} d_j^2$ (Eckart-Young theorem; [[Low-Rank Approximation]]).[^strang] Maximal retained variance and minimal reconstruction error are the same criterion ([[Dimensionality Reduction#Mathematical representation]]).

**Fewer samples than genes.** With $n \ll p$, eigen-decompose the $n \times n$ Gram matrix $X_c X_c^\top = U D^2 U^\top$ instead of the $p \times p$ covariance: it has the same nonzero eigenvalues (up to the factor $n - 1$), and the loadings follow as $V = X_c^\top U D^{-1}$ (Exercise 4; [[Symmetric Matrix#Common misconceptions]]).

**Genotypes.** Code individuals × SNPs as 0/1/2 copies of an allele, center each SNP (Exercise 6 also scales it to unit variance), and compute the leading PCs: they describe ancestry along continuous axes, and adjusting each SNP's association test for them limits spurious associations due to stratification while keeping power (the EIGENSTRAT method).[^price] Two pitfalls: the PVE of ancestry components is typically small even when they separate populations perfectly (2.5 % in Exercise 6), and the axes depend on who was sampled: components maximize variance over the individuals actually in the matrix, so a heavily sampled population weighs more in $S$ and pulls the axes toward its own internal variation.

**Batch and condition.** PCA detects structure; it does not say what caused it. When PC1 separates processing dates (Worked example), the remedy is in the design and in modeling the batch ([[Batch Effect Correction]]); if batch and condition are fully confounded, no method separates them.[^leek] Filtering out components that represent artifacts is a normalization strategy,[^alter] but removing a component removes everything along it, biology included when the biology is correlated with the artifact ([[Orthogonal Projection#Advanced (L3)]]).

**Limits and variants.** PCA is linear, ranks directions by variance rather than by relevance, and squares deviations, so a few outliers can capture a component. Variants have been developed for different data types and structures:[^jolliffe] [[Correspondence Analysis]] for contingency tables, [[Non-Negative Matrix Factorization]] for nonnegative parts, [[Multidimensional Scaling]] for arbitrary distances.

## Mathematical representation

- $S = V \Lambda V^\top$ with $V$ orthogonal and $\Lambda = \operatorname{diag}(\lambda_1 \ge \dots \ge \lambda_p \ge 0)$.
- $v_1 = \arg\max_{\lVert w \rVert = 1} w^\top S w$; $v_j = \arg\max \{ w^\top S w : \lVert w \rVert = 1,\ w \perp v_1, \dots, v_{j-1} \}$.
- **Proof without multipliers.** Write a unit vector as $w = \sum_j c_j v_j$ with $\sum_j c_j^2 = 1$. Then $w^\top S w = \sum_j \lambda_j c_j^2 \le \lambda_1 \sum_j c_j^2 = \lambda_1$, with equality at $w = v_1$; the same argument restricted to $c_1 = \dots = c_{j-1} = 0$ gives $v_j$.
- Scores $Z = X_c V$, $\frac{1}{n-1} Z^\top Z = \Lambda$; $\mathrm{PVE}_j = \lambda_j / \operatorname{tr}(S)$.
- SVD: $X_c = U D V^\top$, $\lambda_j = d_j^2/(n-1)$, $Z = U D$; rank-$k$ reconstruction $\hat X_c = Z_k V_k^\top$ with squared error $(n-1)\sum_{j > k} \lambda_j$.
- Correlation PCA: the same with $S$ replaced by $R = D_s^{-1/2} S D_s^{-1/2}$, i.e. PCA of the z-scored columns.
- Non-uniqueness: each $(v_j, z_j)$ is defined up to sign; when $\lambda_j = \lambda_{j+1}$, any orthonormal basis of their common eigenspace is valid.

## Computational representation

The 2 × 2 case by hand (the characteristic polynomial of a 2 × 2 matrix is $\lambda^2 - \operatorname{tr}(S)\lambda + \det S$), then both NumPy routes:

```python
import math

X = [[3, 3], [4, 2], [5, 4], [6, 6], [7, 5]]        # invented: 5 samples x genes A, B (log scale)
n = len(X)
ma, mb = (sum(r[j] for r in X) / n for j in (0, 1))
C = [[r[0] - ma, r[1] - mb] for r in X]
saa = sum(a * a for a, _ in C) / (n - 1)
sbb = sum(b * b for _, b in C) / (n - 1)
sab = sum(a * b for a, b in C) / (n - 1)
# eigenvalues of [[saa, sab], [sab, sbb]]: roots of l^2 - (trace) l + det = 0
tr, det = saa + sbb, saa * sbb - sab ** 2
l1 = tr / 2 + math.sqrt(tr ** 2 / 4 - det)
l2 = tr / 2 - math.sqrt(tr ** 2 / 4 - det)
v1 = [sab, l1 - saa]; norm = math.hypot(*v1); v1 = [v / norm for v in v1]   # (S - l1 I) v = 0
scores = [a * v1[0] + b * v1[1] for a, b in C]
print((ma, mb), (saa, sbb, sab), (l1, l2), [round(v, 4) for v in v1])
print([round(s, 3) for s in scores], round(l1 / tr, 2))

import numpy as np

def pca_eig(X):
    """PCA by eigen-decomposition of the sample covariance matrix."""
    Xc = X - X.mean(axis=0)
    S = Xc.T @ Xc / (len(X) - 1)
    lam, V = np.linalg.eigh(S)                  # symmetric solver, ascending eigenvalues
    order = np.argsort(lam)[::-1]
    lam, V = lam[order], V[:, order]
    return lam, V, Xc @ V                       # variances, loadings, scores

def pca_svd(X):
    """PCA by SVD of the centered data matrix (never forms S)."""
    Xc = X - X.mean(axis=0)
    U, d, Vt = np.linalg.svd(Xc, full_matrices=False)
    return d ** 2 / (len(X) - 1), Vt.T, U * d

A = np.array(X, dtype=float)
lam_e, V_e, Z_e = pca_eig(A)
lam_s, V_s, Z_s = pca_svd(A)
signs = np.sign((V_e * V_s).sum(axis=0))        # each PC is defined up to a sign
print(lam_e.round(3), lam_s.round(3), np.allclose(V_e, V_s * signs), np.allclose(Z_e, Z_s * signs))
print(V_s.round(4), (lam_s / lam_s.sum()).round(3))
```

```text
(5.0, 4.0) (2.5, 2.5, 2.0) (4.5, 0.5) [0.7071, 0.7071]
[-2.121, -2.121, 0.0, 2.121, 2.121] 0.9
[4.5 0.5] [4.5 0.5] True True
[[ 0.7071 -0.7071]
 [ 0.7071  0.7071]] [0.9 0.1]
```

The SVD returned PC2 as $(-0.7071, 0.7071)$, the eigen-solver its opposite: the sign flip is expected. Library functions such as `sklearn.decomposition.PCA` or R's `prcomp` differ in their defaults (centering, scaling, number of components): read them before comparing outputs.

## Worked example

> [!example] Part 1: two genes by hand (the data above, invented)
> Five samples measure genes A and B: $(3,3)$, $(4,2)$, $(5,4)$, $(6,6)$, $(7,5)$.
> 1. **Center.** Means $(5, 4)$; centered samples $(-2,-1)$, $(-1,-2)$, $(0,0)$, $(1,2)$, $(2,1)$.
> 2. **Covariance** (divisor 4): $s_{AA} = (4+1+0+1+4)/4 = 2.5$, $s_{BB} = 2.5$, $s_{AB} = (2+2+0+2+2)/4 = 2$, so $S = \begin{pmatrix} 2.5 & 2 \\ 2 & 2.5 \end{pmatrix}$.
> 3. **Eigenvalues.** $(2.5 - \lambda)^2 - 4 = 0$ gives $\lambda = 2.5 \pm 2$: $\lambda_1 = 4.5$, $\lambda_2 = 0.5$; their sum is the total variance $2.5 + 2.5 = 5$.
> 4. **Eigenvectors.** $(S - 4.5I)v = 0$ reads $-2v_A + 2v_B = 0$, so $v_1 = (1, 1)/\sqrt2$; then $v_2 = (1, -1)/\sqrt2$, orthogonal to it.
> 5. **Scores.** PC1 $= (a + b)/\sqrt2$: $(-3, -3, 0, 3, 3)/\sqrt2 = \pm 2.121$ or 0, variance $4 \times 4.5/4 = 4.5$. PC2 $= (a - b)/\sqrt2$: $(-1, 1, 0, -1, 1)/\sqrt2$, variance $0.5$. Their covariance is $(3 - 3 - 3 + 3)/8 = 0$.
> 6. **Explained variance.** 90 % and 10 %. Keeping PC1 replaces sample $(4, 2)$ by $(5,4) + (-3/\sqrt2)\,v_1 = (3.5, 2.5)$, at distance $|z_2| = 0.707$: the purple dots in the figure.
>
> PC1 is the joint level of two co-expressed genes, PC2 their contrast. With equal variances, the direction $(1,1)/\sqrt2$ follows from symmetry alone; with unequal variances it tilts toward the more variable gene.

> [!example] Part 2: batch versus condition in NumPy (invented data)
> Eight samples, two conditions × two processing days × two replicates, 500 genes in log2 units. Twenty genes respond to the treatment (+2), and 150 genes shift by +1 on the second day: a broad, moderate batch effect.
> ```python
> import numpy as np   # uses pca_svd from Computational representation
>
> rng = np.random.default_rng(42)
> condition = np.array([0, 0, 1, 1, 0, 0, 1, 1])      # 8 invented samples: ctrl / treated
> batch     = np.array([0, 0, 0, 0, 1, 1, 1, 1])      # processed on two days
> n_genes = 500
> X = rng.normal(8, 1.0, size=n_genes) + rng.normal(0, 0.3, size=(8, n_genes))  # log2 expression
> X[:, :20] += 2.0 * condition[:, None]                # 20 genes respond to the treatment
> X[:, 100:250] += 1.0 * batch[:, None]                # 150 genes shift with the batch
> lam, V, Z = pca_svd(X)
> pve = lam / lam.sum()
> print((100 * pve[:6]).round(1), (100 * pve.cumsum()[:3]).round(1))
> print("PC1", Z[:, 0].round(1))
> print("PC2", Z[:, 1].round(1))
> for j in (0, 1):
>     r_b = np.corrcoef(Z[:, j], batch)[0, 1]
>     r_c = np.corrcoef(Z[:, j], condition)[0, 1]
>     top = np.argsort(np.abs(V[:, j]))[::-1][:20]     # 20 genes with the largest |loading|
>     print(f"PC{j+1}", round(abs(r_b), 2), round(abs(r_c), 2),
>           int(np.sum(top < 20)), int(np.sum((top >= 100) & (top < 250))))
> ```
> ```text
> [46.1 26.1  6.3  6.1  5.5  5.3] [46.1 72.2 78.6]
> PC1 [-7.4 -7.4 -6.3 -6.   6.   6.2  7.1  7.7]
> PC2 [ 4.5  4.8 -5.3 -5.9  5.4  5.6 -4.3 -4.8]
> PC1 1.0 0.09 0 20
> PC2 0.09 0.99 20 0
> ```
> **Reading.** The scree (figure) drops after PC2; the remaining components, about 6 % each, are noise. PC1 (46 %) splits the first four samples from the last four: it is the **batch** ($|r| = 1.0$), and its 20 strongest loadings are all batch genes. PC2 (26 %) is the **condition**, and its 20 strongest loadings are exactly the 20 responsive genes. The treatment effect is twice as large per gene but touches 7.5 times fewer genes, so it explains less variance. Here batch and condition are balanced, so the condition remains visible and can be modeled with batch as a covariate; had all treated samples been processed on day 2, PC1 would have mixed both and nothing could separate them.

## Common misconceptions

> [!warning] "PC1 is the main biological signal"
> PC1 is the direction of largest variance, which is often technical: batch, sequencing depth, RNA quality.[^leek] In Part 2 the batch beats a twice-larger treatment effect by acting on more genes. Interpret components only after coloring them by every technical covariate.

> [!warning] "A sample with a positive score is up-regulated"
> The sign of a component is arbitrary and flips between programs and versions.[^isl] Only relative positions and the signs of loadings within one component carry meaning.

> [!warning] "A component that explains 2 % of the variance is noise"
> Variance explained is not relevance. With thousands of SNPs, an ancestry component can separate two populations perfectly while explaining 2.5 % of the variance (Exercise 6); conversely a 46 % component can be pure artifact (Part 2). Judge components by their structure and by what they correlate with.

> [!warning] "PCA can be run on raw counts as they are"
> Without transformation, PC1 reflects the expression level of a few very abundant genes and the sequencing depth of each sample, not coordinated programs. Normalize for depth, transform, and then run PCA ([[Data Transformation]]).[^msmb]

## Exercises

> [!question] Exercise 1 (L2)
> Find the principal components and the PVE for $S = \begin{pmatrix} 4 & 0 \\ 0 & 1 \end{pmatrix}$, then for $S = \begin{pmatrix} 3 & 1 \\ 1 & 3 \end{pmatrix}$.

> [!success]- Solution
> First matrix: already diagonal, so the PCs are the original axes, $v_1 = (1, 0)$ with $\lambda_1 = 4$ and $v_2 = (0, 1)$ with $\lambda_2 = 1$; PVE 80 % and 20 %. Uncorrelated variables are their own components. Second: $(3 - \lambda)^2 = 1$ gives $\lambda = 4, 2$, with $v_1 = (1, 1)/\sqrt2$ and $v_2 = (1, -1)/\sqrt2$; PVE 66.7 % and 33.3 %. The weaker correlation ($r = 1/3$) gives a less dominant PC1 than in the Worked example ($r = 0.8$).

> [!question] Exercise 2 (L2)
> A PCA returns the eigenvalues 6, 2, 1, 0.5, 0.5. Give the PVE and cumulative PVE, the number of components needed for 80 % of the variance, and where the elbow is.

> [!success]- Solution
> Total 10, so PVE 60, 20, 10, 5, 5 % and cumulative 60, 80, 90, 95, 100 %. Two components reach 80 %. The curve drops steeply to PC2 and then flattens (10, 5, 5): elbow after PC2 or PC3, depending on the reader, which is why the decision should also use what the components show.

> [!question] Exercise 3 (L2)
> In a PCA of tumor samples (invented), PC1 has loadings $0.6$ for gene g1, $0.55$ for g2, $0.5$ for g3, $-0.3$ for g4 and near 0 for all other genes. Sample T7 has the largest positive PC1 score. What can you say about T7? What changes if the software returns all signs flipped?

> [!success]- Solution
> A high PC1 score means T7 has above-average values of g1, g2 and g3 together and below-average g4: PC1 measures a program in which g1-g3 rise as g4 falls. If all signs flip, T7 has the most negative score and the loadings read $-0.6, -0.55, -0.5, +0.3$: the interpretation is identical, since score and loading signs flip together. Only the product of a score and a loading is sign-invariant.

> [!question] Exercise 4 (L3, Python)
> For 10 invented samples and 2,000 genes, compare the eigenvalues from the $2000 \times 2000$ covariance matrix, from the SVD of the data, and from the $10 \times 10$ Gram matrix $X_c X_c^\top/(n-1)$. How many are nonzero?

> [!success]- Solution
> ```python
> import numpy as np   # uses pca_eig and pca_svd from Computational representation
>
> rng = np.random.default_rng(0)
> X = rng.normal(size=(10, 2000))                      # 10 invented samples, 2000 genes
> lam_e, _, _ = pca_eig(X)                             # eigen-decomposes a 2000 x 2000 matrix
> lam_s, _, _ = pca_svd(X)                             # SVD of the 10 x 2000 data
> Xc = X - X.mean(axis=0)
> G = np.linalg.eigvalsh(Xc @ Xc.T / (len(X) - 1))[::-1]   # 10 x 10 Gram matrix
> print(int((lam_e > 1e-8).sum()), len(lam_s), np.allclose(lam_e[:9], lam_s[:9]), np.allclose(G[:9], lam_s[:9]), abs(G[9]) < 1e-8)
> ```
> Output: `9 10 True True True`. Only $n - 1 = 9$ eigenvalues are nonzero (centering costs one dimension); the thin SVD returns 10 singular values, the last one numerically zero. All three routes agree on the nine, and the Gram route works on a $10 \times 10$ matrix instead of a $2000 \times 2000$ one.

> [!question] Exercise 5 (L3, Python)
> Thirty invented samples: genes A and B (log2) share a regulator, and tissue mass in mg (mean 150, SD 20) is unrelated. Compare PC1 loadings of covariance PCA and correlation PCA.

> [!success]- Solution
> ```python
> import numpy as np   # uses pca_svd from Computational representation
>
> rng = np.random.default_rng(3)
> n = 30
> module = rng.normal(size=n)                          # shared regulator (invented)
> geneA = 6 + module + 0.3 * rng.normal(size=n)        # log2 expression
> geneB = 5 + module + 0.3 * rng.normal(size=n)
> mass = 150 + 20 * rng.normal(size=n)                 # tissue mass in mg, unrelated
> X = np.column_stack([geneA, geneB, mass])
> _, V, _ = pca_svd(X)
> Zs = (X - X.mean(axis=0)) / X.std(axis=0, ddof=1)    # correlation PCA = PCA of z-scores
> lam_z, V_z, _ = pca_svd(Zs)
> print(np.abs(V[:, 0]).round(3), np.abs(V_z[:, 0]).round(3), (lam_z / lam_z.sum()).round(3))
> ```
> ```text
> [0.009 0.005 1.   ] [0.698 0.692 0.185] [0.657 0.322 0.021]
> ```
> Covariance PCA: PC1 is tissue mass alone, because its variance (about 400 mg²) dwarfs that of the genes (about 1). Correlation PCA: PC1 is the A-B module (loadings 0.70 and 0.69, 66 % of the standardized variance), PC2 is mass, PC3 the small A-B contrast. The unit of a variable must not decide the components.

> [!question] Exercise 6 (L3, Python)
> Simulate two populations of 50 individuals at 2,000 SNPs: ancestral frequencies uniform on $[0.1, 0.9]$, each population's frequency shifted by $N(0, 0.05^2)$ noise, genotypes binomial with 2 trials. Standardize each SNP and run PCA. Report the PVE of the first PCs and the range of PC1 scores in each population.

> [!success]- Solution
> ```python
> import numpy as np   # uses pca_svd from Computational representation
>
> rng = np.random.default_rng(11)
> m = 2000                                             # SNPs
> p_anc = rng.uniform(0.1, 0.9, size=m)                # invented ancestral allele frequencies
> p_pop = np.clip(p_anc + rng.normal(0, 0.05, size=(2, m)), 0.01, 0.99)   # two diverged populations
> pop = np.repeat([0, 1], 50)
> G = rng.binomial(2, p_pop[pop])                      # 100 x m genotypes coded 0/1/2
> G = G[:, G.std(axis=0) > 0]                          # drop monomorphic SNPs
> Gs = (G - G.mean(axis=0)) / G.std(axis=0, ddof=1)
> lam, V, Z = pca_svd(Gs)
> print(G.shape, (100 * lam[:3] / lam.sum()).round(2))
> print([(round(float(Z[pop == k, 0].min()), 1), round(float(Z[pop == k, 0].max()), 1)) for k in (0, 1)])
> ```
> ```text
> (100, 2000) [2.51 1.46 1.44]
> [(-11.7, -3.9), (4.6, 10.0)]
> ```
> PC1 explains only 2.5 % of the variance, barely above PC2 and PC3 (noise, about 1.45 % each), yet its scores separate the populations without overlap (one below $-3.9$, the other above $4.6$). Each SNP differs only slightly between populations, but PCA adds up the small, consistent differences over 2,000 SNPs. This is the principle behind ancestry PCs in association studies.[^price][^novembre]

## Mastery checklist

- [ ] 1 Recognized: I can define principal components, loadings, scores and PVE, and read a scree plot.
- [ ] 2 Understood: I can derive PC1 as the variance-maximizing unit vector, explain why the PCs are eigenvectors of $S$, and relate them to the SVD of $X_c$.
- [ ] 3 Practiced: I can compute a 2D PCA by hand, implement PCA by eigen-decomposition and by SVD, and choose between covariance and correlation PCA.
- [ ] 4 Applied: I ran PCA on a real RNA-seq or genotype dataset after transformation, colored the scores by every covariate, and identified what PC1 and PC2 represent from their loadings.
- [ ] 5 Explained: I can teach the low-rank approximation view, the $n \ll p$ Gram trick, why variance is not relevance, and how ancestry PCs and batch effects should be handled.

## References

[^jolliffe]: [[Jolliffe 2016 - Principal Component Analysis - A Review and Recent Developments]], *Philosophical Transactions of the Royal Society A* 374:20150202 (definition and variants, as summarized in the abstract).
[^isl]: [[An Introduction to Statistical Learning (James)]], ch. 12 "Unsupervised Learning" (principal components: loadings and scores, variance explained and scree plot, scaling the variables, uniqueness up to sign, biplots, the closest low-dimensional surfaces).
[^msmb]: [[Modern Statistics for Modern Biology (Holmes)]], exploration and structure part (multivariate analysis and PCA) and high-throughput part (transformations of count data).
[^18065]: [[MIT 18.065 - Matrix Methods in Data Analysis, Signal Processing, and Machine Learning]], lecture 6 "Singular Value Decomposition".
[^strang]: [[Introduction to Linear Algebra (Strang)]], 6th ed. (2023), singular value decomposition and principal component analysis.
[^alter]: [[Alter 2000 - Singular Value Decomposition for Genome-Wide Expression Data Processing and Modeling]], *PNAS* 97(18):10101-10106.
[^leek]: [[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]], *Nature Reviews Genetics* 11(10):733-739.
[^price]: [[Price 2006 - Principal Components Analysis Corrects for Stratification in Genome-Wide Association Studies]], *Nature Genetics* 38(8):904-909.
[^novembre]: [[Novembre 2008 - Genes Mirror Geography Within Europe]], *Nature* 456:98-101.
