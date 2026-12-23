---
aliases:
  - Variance-Covariance Matrix
  - Sample Covariance Matrix
  - Correlation Matrix
  - Dispersion Matrix
  - Matrice de covariance
tags:
  - type/concept
  - domain/statistics
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Covariance]]"
  - "[[Correlation]]"
  - "[[Variance]]"
  - "[[Matrix]]"
  - "[[Matrix Multiplication]]"
  - "[[Symmetric Matrix]]"
  - "[[Standard Score]]"
related:
  - "[[Positive Definite Matrix]]"
  - "[[Principal Component Analysis]]"
  - "[[Multivariate Normal Distribution]]"
  - "[[Mahalanobis Distance]]"
  - "[[Linkage Disequilibrium]]"
  - "[[Gene Co-Expression Network]]"
  - "[[Rank Correlation]]"
  - "[[Distance Matrix]]"
projects: []
sources:
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[Introductory Statistics (OpenStax)]]"
  - "[[Introduction to Linear Algebra (Strang)]]"
  - "[[Modern Statistics for Modern Biology (Holmes)]]"
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[HarvardX PH525x - Data Analysis for the Life Sciences]]"
  - "[[Principles of Population Genetics (Hartl)]]"
  - "[[Stuart 2003 - A Gene-Coexpression Network]]"
---

# Covariance Matrix

> [!abstract]
> The covariance matrix collects the variance of every variable and the covariance of every pair of variables in one symmetric table; dividing by the standard deviations turns it into the correlation matrix, the object behind gene co-expression, linkage disequilibrium between SNPs and principal component analysis.

## Definition

For a random vector $\mathbf{X} = (X_1, \dots, X_p)^\top$ with mean $\boldsymbol\mu$, the **covariance matrix** is $\Sigma = E\!\left[(\mathbf{X} - \boldsymbol\mu)(\mathbf{X} - \boldsymbol\mu)^\top\right]$, whose entry $(j, k)$ is $\operatorname{Cov}(X_j, X_k)$ and whose diagonal holds the variances $\operatorname{Var}(X_j)$ ([[Covariance]]).[^blitz] From data, the **sample covariance matrix** of an $n \times p$ data matrix (rows = samples, columns = variables) is $S = \frac{1}{n-1} X_c^\top X_c$, where $X_c$ is the data with each column centered on its mean; the divisor $n - 1$ is the one of the sample variance.[^os2] The **correlation matrix** $R$ rescales $S$ so that its diagonal is 1: $r_{jk} = s_{jk} / \sqrt{s_{jj} s_{kk}}$, the Pearson [[Correlation]] of columns $j$ and $k$.[^blitz][^holmes]

## Why it matters

- **Co-expression.** The correlation matrix of genes across samples is the starting point of co-expression analysis: Stuart and colleagues linked genes whose profiles were correlated across 3,182 microarrays from humans, flies, worms and yeast, and kept 22,163 relationships conserved across species ([[Gene Co-Expression Network]]).[^stuart]
- **Linkage disequilibrium.** With haplotypes coded 0/1 at each SNP, the covariance of two SNP columns is the disequilibrium coefficient $D$ and their squared correlation is $r^2$, so the "LD matrix" of a region is the squared correlation matrix of a haplotype matrix ([[Linkage Disequilibrium]], Worked example).[^hartl]
- **PCA and friends.** Principal components are the eigenvectors of the covariance (or correlation) matrix ([[Principal Component Analysis]], [[Eigenvalues and Eigenvectors]]),[^holmes] and $\Sigma$ parametrizes the [[Multivariate Normal Distribution]] and the [[Mahalanobis Distance]].
- **An orientation bug.** Expression tables are stored genes × samples, statistical formulas assume samples × variables. Transposing the wrong way silently returns a samples × samples matrix (Common misconceptions).

## Core (L2)

### From a data matrix to $S$ and $R$

1. **Center** each column (variable) on its mean.
2. **Cross-multiply** the centered columns: entry $(j, k)$ is the sum over samples of the products of centered values, which is the [[Dot Product]] of the two centered columns.
3. **Divide** by $n - 1$. The diagonal holds variances (units squared); off-diagonal entries are covariances (unit of $j$ times unit of $k$).
4. **Standardize** to get $R$: divide row $j$ and column $k$ by the standard deviations $\sqrt{s_{jj}}$ and $\sqrt{s_{kk}}$. Equivalently, $R$ is the covariance matrix of the z-scored columns ([[Standard Score]]).

Take the invented counts of the [[Matrix]] note, transposed to samples × genes: rows $(10, 3, 0)$, $(0, 8, 2)$, $(5, 1, 4)$, $(7, 0, 6)$ for genes A, B, C. The covariance matrix $S$ is computed by hand in [[Symmetric Matrix#Worked example]]; dividing by the standard deviations $\sqrt{17.667} = 4.203$, $\sqrt{12.667} = 3.559$, $\sqrt{6.667} = 2.582$ gives

$$S = \begin{pmatrix} 17.667 & -10.333 & -1.333 \\ -10.333 & 12.667 & -5.333 \\ -1.333 & -5.333 & 6.667 \end{pmatrix}, \qquad R = \begin{pmatrix} 1 & -0.691 & -0.123 \\ -0.691 & 1 & -0.580 \\ -0.123 & -0.580 & 1 \end{pmatrix}.$$

> [!tip] In plain words
> The diagonal of $S$ holds the variance of each gene, the other cells how two genes vary together. All of these are negative here: when one gene is high, the others tend to be low. $R$ rescales them between −1 and 1, for comparison.

### What every covariance matrix satisfies

- **Symmetric**: $s_{jk} = s_{kj}$, because covariance is symmetric ([[Symmetric Matrix]]).[^blitz]
- **Positive semidefinite**: $\mathbf{v}^\top S \mathbf{v} \ge 0$ for every vector $\mathbf{v}$, so all its eigenvalues are real and nonnegative (proof below; [[Positive Definite Matrix]]).[^strang]
- **Rank at most $\min(p, n - 1)$**: centering costs one dimension, so 12 samples can never give a full-rank covariance matrix of 20,000 genes (Advanced).
- **Correlation entries** lie in $[-1, 1]$, with ones on the diagonal.

![[covariance-matrix-scatter-ellipses.svg]]

The sign of the off-diagonal entry gives the tilt of the cloud, the diagonal gives its spread along each axis, and the eigenvectors of $S$ give the axes of the ellipse that summarizes it: the geometry that PCA exploits.

### Covariance or correlation?

A covariance depends on units: multiply gene A by 10 (counts per 10 reads instead of per read) and $s_{AA}$ grows 100-fold, $s_{AB}$ 10-fold, while $r_{AB}$ does not move (Exercise 2). For co-expression, use $R$ (pattern, not level). For PCA, the choice decides whether high-variance genes dominate: analyzing $R$ amounts to scaling every variable to unit variance first, which is recommended when variables are measured on different scales.[^isl][^holmes] Expression values are usually log-transformed before either matrix is computed.[^holmes]

### The LD matrix is a correlation matrix

Code each phased haplotype as a row of 0/1 values (1 = derived allele) at $m$ SNPs. For two SNPs with allele frequencies $p_A$, $p_B$ and haplotype frequency $p_{AB}$, linkage disequilibrium is measured by $D = p_{AB} - p_A p_B$ and $r^2 = D^2 / \left(p_A (1 - p_A)\, p_B (1 - p_B)\right)$.[^hartl] For 0/1 columns the mean is $p_A$, the variance (divisor $n$) is $p_A(1 - p_A)$ and the covariance is $E[AB] - p_A p_B = D$: the covariance matrix of a haplotype matrix holds the $D$ values, and its correlation matrix holds the signed $r$, whose square is the LD $r^2$ (the divisor cancels in a correlation).

## Advanced (L3)

**More genes than samples.** Every centered column is orthogonal to the all-ones vector, so the columns of $X_c$ live in an $(n - 1)$-dimensional space and $\operatorname{rank}(S) \le n - 1$. With $p \gg n$, $S$ has at least $p - n + 1$ zero eigenvalues and no inverse: formulas that need $S^{-1}$ (the multivariate normal density, Mahalanobis distance) require a regularized estimate first ([[Regularization]]). This is the normal situation of high-throughput data, where features far outnumber samples.[^ph525] PCA still works, because its informative components are the eigenvectors of the nonzero eigenvalues ([[Principal Component Analysis]]).

**Spurious correlations.** For independent genes, the centered profile of each gene points in a uniformly random direction of that $(n-1)$-dimensional space, so $E[r^2] = 1/(n - 1)$ (derivation below). With 10 samples, $|r|$ is typically about 0.33, and among the 1,999,000 pairs of 2,000 independent genes, more than ten thousand exceed $|r| = 0.8$ (code below). Co-expression claims therefore need many samples and a correction for the number of pairs tested ([[Multiple Testing Correction]]).

```python
import numpy as np, math

rng = np.random.default_rng(1)
n, p = 10, 2000                     # 10 samples, 2,000 independent invented genes
G = rng.normal(size=(n, p))
S = np.cov(G, rowvar=False)
R = np.corrcoef(G, rowvar=False)
off = R[np.triu_indices(p, k=1)]    # the p(p-1)/2 gene pairs
print(S.shape, np.linalg.matrix_rank(S), int((np.linalg.eigvalsh(S) > 1e-10).sum()))
print(off.size, round(off.std(), 3), round(1 / math.sqrt(n - 1), 3))
print(round(np.abs(off).max(), 3), int((np.abs(off) > 0.8).sum()))
bad = np.array([[1, 0.9, 0.9], [0.9, 1, -0.9], [0.9, -0.9, 1]])
print(np.linalg.eigvalsh(bad).round(3))
```

```text
(2000, 2000) 9 9
1999000 0.333 0.333
0.991 10888
[-0.8  1.9  1.9]
```

**Not every table of correlations is a correlation matrix.** The last matrix says A is strongly correlated with B and with C, while B and C are strongly anti-correlated: impossible, and its negative eigenvalue proves it. Matrices assembled pair by pair (from different subsets of samples when values are missing, or edited by hand) must be checked for positive semidefiniteness before simulation by Cholesky factorization ([[Positive Definite Matrix]]) or use in a model. Rank-based versions ([[Rank Correlation]]) are a robust alternative for co-expression.

## Mathematical representation

- Data $X \in \mathbb{R}^{n \times p}$, mean vector $\bar{\mathbf{x}} = \frac1n X^\top \mathbf{1}$, centering matrix $H = I_n - \frac1n \mathbf{1}\mathbf{1}^\top$, centered data $X_c = HX$.
- $S = \dfrac{1}{n-1} X_c^\top X_c = \dfrac{1}{n-1} X^\top H X$, entrywise $s_{jk} = \dfrac{1}{n-1}\sum_{i=1}^{n} (x_{ij} - \bar x_j)(x_{ik} - \bar x_k)$.
- $R = D^{-1/2} S D^{-1/2}$ with $D = \operatorname{diag}(s_{11}, \dots, s_{pp})$.
- **Positive semidefinite.** For any $\mathbf{v} \in \mathbb{R}^p$, $\mathbf{v}^\top S \mathbf{v} = \frac{1}{n-1} \lVert X_c \mathbf{v} \rVert^2 \ge 0$: it is the sample variance of the combined variable $X\mathbf{v}$. In the same way $\operatorname{Var}(\mathbf{a}^\top \mathbf{X}) = \mathbf{a}^\top \Sigma \mathbf{a}$ for a fixed weight vector $\mathbf{a}$.
- **Rank.** $\mathbf{1}^\top X_c = \mathbf{0}^\top$, so the column space of $X_c$ lies in the $(n-1)$-dimensional subspace $\mathbf{1}^\perp$ and $\operatorname{rank}(S) = \operatorname{rank}(X_c) \le \min(p, n - 1)$ ([[Matrix Rank]]).
- **Bounds.** $|s_{jk}| \le \sqrt{s_{jj} s_{kk}}$ by the Cauchy-Schwarz inequality on centered columns ([[Dot Product]]), hence $|r_{jk}| \le 1$.
- **Change of units.** If $Y = XA$ with $A = \operatorname{diag}(a_1, \dots, a_p)$, $a_j > 0$, then $S_Y = A S_X A$ and $R_Y = R_X$.
- **LD.** For 0/1 columns $u, w$ with frequencies $p_A, p_B$: $\frac1n \sum_i u_i w_i - p_A p_B = p_{AB} - p_A p_B = D$, so $r_{uw} = D / \sqrt{p_A(1 - p_A)\, p_B(1 - p_B)}$.
- **Spurious $r$.** If the centered profile $\mathbf{u}/\lVert\mathbf{u}\rVert$ of one gene is uniform on the unit sphere of an $(n-1)$-dimensional space, independent of another gene's unit profile $\mathbf{w}$, then $r = \mathbf{u}^\top\mathbf{w}/(\lVert\mathbf{u}\rVert\lVert\mathbf{w}\rVert)$ is one coordinate of a random unit vector in a rotated basis; the $n - 1$ squared coordinates are exchangeable and sum to 1, so $E[r^2] = 1/(n-1)$. Independent normal genes satisfy this assumption.

## Computational representation

First by hand with lists (samples × genes), then with NumPy, then the LD case. `np.cov` and `np.corrcoef` treat **rows as variables** unless `rowvar=False`.

```python
import math

def covariance_matrix(X):
    """Sample covariance of the columns of X (rows = samples, columns = variables)."""
    n, p = len(X), len(X[0])
    means = [sum(row[j] for row in X) / n for j in range(p)]
    C = [[row[j] - means[j] for j in range(p)] for row in X]          # centered data
    return [[sum(C[i][a] * C[i][b] for i in range(n)) / (n - 1) for b in range(p)]
            for a in range(p)]

def correlation_matrix(S):
    sd = [math.sqrt(S[j][j]) for j in range(len(S))]
    return [[S[a][b] / (sd[a] * sd[b]) for b in range(len(S))] for a in range(len(S))]

X = [[10, 3, 0],     # invented counts: 4 samples (rows) x 3 genes A, B, C
     [0, 8, 2],
     [5, 1, 4],
     [7, 0, 6]]
S = covariance_matrix(X)
R = correlation_matrix(S)
print([[round(v, 3) for v in row] for row in S])
print([[round(v, 3) for v in row] for row in R])

import numpy as np
Xn = np.array(X, dtype=float)
print(np.allclose(S, np.cov(Xn, rowvar=False)), np.allclose(R, np.corrcoef(Xn, rowvar=False)))
print(np.cov(Xn).shape, np.cov(Xn, rowvar=False).shape)   # default: rows are variables
Xc = Xn - Xn.mean(axis=0)
S2 = Xc.T @ Xc / (len(Xn) - 1)
d = 1 / np.sqrt(np.diag(S2))
print(np.allclose(S2, S), np.allclose(d[:, None] * S2 * d[None, :], R))
print(np.linalg.eigvalsh(S2).round(3), np.linalg.matrix_rank(S2))

# LD: invented phased haplotypes, 1 = derived allele, 3 SNPs
H = np.array([[1, 1, 0], [1, 1, 0], [1, 1, 1], [1, 0, 1],
              [0, 0, 1], [0, 0, 0], [0, 0, 1], [0, 1, 0]])
p = H.mean(axis=0)
pAB = (H[:, 0] * H[:, 1]).mean()
D = pAB - p[0] * p[1]
r = D / math.sqrt(p[0] * (1 - p[0]) * p[1] * (1 - p[1]))
print(p, pAB, D, round(r, 3), round(r**2, 3))
print((np.corrcoef(H, rowvar=False) ** 2).round(3))
```

```text
[[17.667, -10.333, -1.333], [-10.333, 12.667, -5.333], [-1.333, -5.333, 6.667]]
[[1.0, -0.691, -0.123], [-0.691, 1.0, -0.58], [-0.123, -0.58, 1.0]]
True True
(4, 4) (3, 3)
True True
[ 0.393 10.531 26.076] 3
[0.5 0.5 0.5] 0.375 0.125 0.5 0.25
[[1.   0.25 0.  ]
 [0.25 1.   0.25]
 [0.   0.25 1.  ]]
```

The hand version is $O(np^2)$ arithmetic, like the matrix product $X_c^\top X_c$ that NumPy hands to optimized BLAS. For 20,000 genes, $S$ has $4 \times 10^8$ entries (3.2 GB in float64): compute only the gene subsets you need, or work with $X_c$ directly (PCA via the SVD of $X_c$ never forms $S$).

## Worked example

> [!example] An LD matrix by hand (invented haplotypes)
> Eight phased haplotypes at three SNPs in genome order (rows of `H` above): `110`, `110`, `111`, `101`, `001`, `000`, `001`, `010`.
> 1. **Allele frequencies.** Each column has four 1s: $p_1 = p_2 = p_3 = 0.5$, so every variance is $0.5 \times 0.5 = 0.25$.
> 2. **SNPs 1 and 2.** Haplotypes with 1 at both: `110`, `110`, `111`, so $p_{12} = 3/8 = 0.375$ and $D_{12} = 0.375 - 0.25 = 0.125$; $r_{12} = 0.125/0.25 = 0.5$, $r^2_{12} = 0.25$.
> 3. **SNPs 2 and 3.** Only `111` carries both: $p_{23} = 0.125$, $D_{23} = -0.125$, $r_{23} = -0.5$, $r^2_{23} = 0.25$. The sign says the derived alleles tend to sit on different haplotypes; $r^2$ discards it.
> 4. **SNPs 1 and 3.** `111` and `101`: $p_{13} = 0.25 = p_1 p_3$, so $D_{13} = 0$ and $r^2_{13} = 0$.
> 5. **Read the matrix.** $r^2 = \begin{pmatrix} 1 & 0.25 & 0 \\ 0.25 & 1 & 0.25 \\ 0 & 0.25 & 1 \end{pmatrix}$, exactly the squared `np.corrcoef` output. Association between neighbours and none between the two ends is the pattern expected when recombination erodes LD with distance,[^hartl] though eight toy haplotypes prove nothing.

## Common misconceptions

> [!warning] "`np.cov(X)` gives the gene-gene covariances of my samples × genes table"
> NumPy treats rows as variables: on a samples × genes array, `np.cov(X)` returns the $n \times n$ covariance between **samples** (shape `(4, 4)` above). Pass `rowvar=False`, or transpose, and check the shape against the number of genes.

> [!warning] "A large covariance means a strong association"
> Covariance carries units and scales with them (Exercise 2). Only the correlation matrix compares the strength of association across pairs of genes measured at different levels.

> [!warning] "With thousands of genes, high correlations reveal co-expression"
> With $n$ samples, independent genes already show $|r| \approx 1/\sqrt{n - 1}$, and the most extreme of millions of pairs approach 1 (Advanced). A large correlation is evidence only with enough samples and a correction for the number of pairs.

> [!warning] "Any symmetric table with ones on the diagonal and entries in $[-1, 1]$ is a correlation matrix"
> It must also be positive semidefinite. Pairwise correlations constrain each other: A close to B and to C forces B and C to be positively correlated (Advanced, Exercise 5).

## Exercises

> [!question] Exercise 1 (L2)
> Two genes measured in four samples (invented): A = (2, 4, 6, 8), B = (1, 3, 2, 4). Compute $S$ and $R$ by hand.

> [!success]- Solution
> Means 5 and 2.5. Centered: A = (−3, −1, 1, 3), B = (−1.5, 0.5, −0.5, 1.5). Sums of products: AA = 20, BB = 5, AB = 4.5 − 0.5 − 0.5 + 4.5 = 8. Dividing by $n - 1 = 3$: $S = \begin{pmatrix} 6.667 & 2.667 \\ 2.667 & 1.667 \end{pmatrix}$, and $r = 8/\sqrt{20 \cdot 5} = 0.8$. `np.cov(X, rowvar=False)` and `np.corrcoef(X, rowvar=False)` on the 4 × 2 array return the same numbers.

> [!question] Exercise 2 (L2)
> Multiply gene A of Exercise 1 by 10. Predict the new $S$ and $R$ from the change-of-units rule, then check.

> [!success]- Solution
> With $A = \operatorname{diag}(10, 1)$, $S_Y = A S A$: $s_{AA} \times 100 = 666.667$, $s_{AB} \times 10 = 26.667$, $s_{BB}$ unchanged at 1.667. $R$ is unchanged, $r = 0.8$. NumPy prints exactly these values. A gene's scale decides its weight in $S$, not in $R$.

> [!question] Exercise 3 (L2, Python)
> Ten invented phased haplotypes at four SNPs: `1110`, `1110`, `1100`, `1111`, `0001`, `0001`, `0010`, `1001`, `0000`, `0101`. Compute the allele frequencies, the matrix of $D$ values and the $r^2$ matrix. Which pair is in strongest LD?

> [!success]- Solution
> ```python
> import numpy as np
>
> H = np.array([[1, 1, 1, 0], [1, 1, 1, 0], [1, 1, 0, 0], [1, 1, 1, 1], [0, 0, 0, 1],
>               [0, 0, 0, 1], [0, 0, 1, 0], [1, 0, 0, 1], [0, 0, 0, 0], [0, 1, 0, 1]])
> freq = H.mean(axis=0)
> C = np.cov(H, rowvar=False, bias=True)   # divisor n: population frequencies
> r2 = np.corrcoef(H, rowvar=False) ** 2
> print(freq, C.round(3), r2.round(3), sep="\n")
> i, j = np.unravel_index(np.argmax(np.triu(r2, k=1)), r2.shape)
> print(i, j, round(r2[i, j], 3), round(C[i, j], 3))
> ```
> ```text
> [0.5 0.5 0.4 0.5]
> [[ 0.25  0.15  0.1  -0.05]
>  [ 0.15  0.25  0.1  -0.05]
>  [ 0.1   0.1   0.24 -0.1 ]
>  [-0.05 -0.05 -0.1   0.25]]
> [[1.    0.36  0.167 0.04 ]
>  [0.36  1.    0.167 0.04 ]
>  [0.167 0.167 1.    0.167]
>  [0.04  0.04  0.167 1.   ]]
> 0 1 0.36 0.15
> ```
> With `bias=True` the off-diagonal entries are the $D$ values. SNPs 1 and 2 are in strongest LD: $p_{12} = 0.4$, $D = 0.4 - 0.25 = 0.15$, $r = 0.6$, $r^2 = 0.36$. SNP 4 is negatively associated with all others ($D < 0$), which $r^2$ hides.

> [!question] Exercise 4 (L3)
> An RNA-seq study has 12 samples and 20,000 genes. What is the largest possible rank of the gene-gene covariance matrix, and how many of its eigenvalues are zero? Can you compute the Mahalanobis distance between samples with it?

> [!success]- Solution
> $\operatorname{rank}(S) \le \min(p, n-1) = 11$, so at least $20{,}000 - 11 = 19{,}989$ eigenvalues are zero. $S$ is singular, so $S^{-1}$ does not exist and the Mahalanobis distance is undefined without a regularized estimate. PCA still works: at most 11 components carry variance.

> [!question] Exercise 5 (L3, Python)
> For which values of $a$ is $R_a = \begin{pmatrix} 1 & a & a \\ a & 1 & a \\ a & a & 1 \end{pmatrix}$ a valid correlation matrix? Prove it with the eigenvalues, then check $a \in \{-0.6, -0.5, 0.3, 1\}$ numerically.

> [!success]- Solution
> $R_a = (1 - a) I + a \mathbf{1}\mathbf{1}^\top$. The vector $\mathbf{1}$ is an eigenvector with eigenvalue $1 - a + 3a = 1 + 2a$; any vector orthogonal to $\mathbf{1}$ has eigenvalue $1 - a$ (twice). Positive semidefinite iff $1 + 2a \ge 0$ and $1 - a \ge 0$, i.e. $-\tfrac12 \le a \le 1$.
> ```python
> import numpy as np
> for a in (-0.6, -0.5, 0.3, 1.0):
>     Ra = np.full((3, 3), a); np.fill_diagonal(Ra, 1)
>     print(a, np.linalg.eigvalsh(Ra).round(3))
> ```
> Output: `-0.6 [-0.2 1.6 1.6]`, `-0.5 [-0. 1.5 1.5]`, `0.3 [0.7 0.7 1.6]`, `1.0 [-0. -0. 3.]`. Three genes cannot all be pairwise anti-correlated beyond $-0.5$: if A opposes B and C, then B and C move together.

## Mastery checklist

- [ ] 1 Recognized: I can say what the diagonal and the off-diagonal entries of a covariance matrix and of a correlation matrix contain.
- [ ] 2 Understood: I can explain why $S$ is symmetric, positive semidefinite and of rank at most $n - 1$, and when to prefer $R$ over $S$.
- [ ] 3 Practiced: I can compute $S$ and $R$ by hand and in NumPy with the right orientation, and build an LD $r^2$ matrix from haplotypes.
- [ ] 4 Applied: I computed the gene correlation matrix of a real expression dataset, checked its eigenvalues, and compared its strongest pairs with the spurious-correlation level expected for my sample size.
- [ ] 5 Explained: I can teach the link between covariance, LD and PCA, and why high-dimensional covariance estimates are singular and noisy.

## References

[^blitz]: [[Introduction to Probability (Blitzstein)]], joint distributions: covariance, correlation and covariance matrices.
[^os2]: [[Introductory Statistics (OpenStax)]], ch. 2 "Descriptive Statistics" (sample variance and standard deviation).
[^strang]: [[Introduction to Linear Algebra (Strang)]], 6th ed. (2023), positive definite and semidefinite matrices.
[^holmes]: [[Modern Statistics for Modern Biology (Holmes)]], exploration and structure part (multivariate analysis).
[^isl]: [[An Introduction to Statistical Learning (James)]], unsupervised learning chapter (principal components, scaling the variables).
[^ph525]: [[HarvardX PH525x - Data Analysis for the Life Sciences]], PH525.2x to 4x (high-dimensional data analysis).
[^hartl]: [[Principles of Population Genetics (Hartl)]], linkage disequilibrium.
[^stuart]: [[Stuart 2003 - A Gene-Coexpression Network]], *Science*.
