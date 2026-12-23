---
aliases:
  - Rank
  - Rank of a Matrix
  - Column Rank
  - Row Rank
  - Full Rank
  - Rank Deficiency
  - Rank-Deficient Matrix
  - Effective Rank
  - Numerical Rank
  - Rang d'une matrice
tags:
  - type/concept
  - domain/mathematics
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Matrix]]"
  - "[[System of Linear Equations]]"
  - "[[Gaussian Elimination]]"
  - "[[Linear Independence]]"
  - "[[Basis and Dimension]]"
related:
  - "[[Fundamental Theorem of Linear Algebra]]"
  - "[[Inverse Matrix]]"
  - "[[Determinant]]"
  - "[[Least Squares]]"
  - "[[Design Matrix]]"
  - "[[Singular Value Decomposition]]"
  - "[[Low-Rank Approximation]]"
  - "[[Principal Component Analysis]]"
  - "[[Cell-Type Deconvolution]]"
  - "[[Stoichiometric Matrix]]"
  - "[[Multicollinearity]]"
projects: []
sources:
  - "[[Introduction to Linear Algebra (Strang)]]"
  - "[[MIT 18.06SC - Linear Algebra]]"
  - "[[Linear Algebra Done Right (Axler)]]"
  - "[[Numerical Linear Algebra (Trefethen)]]"
  - "[[Alter 2000 - Singular Value Decomposition for Genome-Wide Expression Data Processing and Modeling]]"
  - "[[Orth 2010 - What Is Flux Balance Analysis]]"
  - "[[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]]"
---

# Matrix Rank

> [!abstract]
> The rank of a matrix is the number of truly independent directions in it: independent columns, equally independent rows, pivots after elimination. It decides whether $Ax = b$ has no, one or infinitely many solutions, and its numerical cousin, the effective rank, measures how few patterns an expression matrix really contains.

## Definition

The **rank** $r$ of a matrix $A \in \mathbb{R}^{m \times n}$ is the number of pivots that elimination finds. Equivalently, it is the dimension of the column space $C(A)$ (the number of independent columns) and also the dimension of the row space $C(A^\top)$ (the number of independent rows).[^strang][^1806] That the column rank equals the row rank is a theorem, not a definition: it holds for every matrix, square or not.[^axler] Consequently $r \le \min(m, n)$. $A$ has **full column rank** when $r = n$, **full row rank** when $r = m$, and is **rank-deficient** when $r < \min(m, n)$.

## Why it matters

- **Can the data tell the effects apart?** A design matrix with $p$ columns and rank $r < p$ leaves $p - r$ independent combinations of coefficients that no amount of data can estimate. A batch fully confounded with the condition is the classic case, and no correction rescues it after the fact.[^leek] The construction and the fixes belong to [[Design Matrix]] and [[Linear Independence]]; the rank is the one number to check first.
- **Low effective rank of expression data.** A genes × samples matrix measured with noise has full rank in the strict sense, yet the SVD of genome-wide expression data shows that a few "eigengenes" capture most of the expression information.[^alter] This is why two principal components can summarize thousands of genes ([[Principal Component Analysis]]) and why low-rank denoising works ([[Low-Rank Approximation]]).
- **Deconvolution.** Estimating cell-type proportions $w$ from a bulk profile $b \approx Sw$ requires the signature matrix $S$ (genes × cell types) to have full column rank; two cell types with proportional signatures cannot be separated (Worked example, [[Cell-Type Deconvolution]]).
- **Metabolic networks.** For a stoichiometric matrix $S$ (metabolites × reactions), the steady-state fluxes form $N(S)$[^orth] and their number of degrees of freedom is $n - r$; the rank also fixes the number of conserved pools, $m - r$ ([[Fundamental Theorem of Linear Algebra]], [[Stoichiometric Matrix]]).

## Core (L2)

### Computing the rank

Reduce $A$ to echelon form ([[Gaussian Elimination]]) and count the pivots. Row operations change the rows but not the number of independent rows, so the count is the rank of $A$.[^strang]

$$A = \begin{pmatrix} 1 & 1 & 1 \\ 1 & 2 & 3 \\ 1 & 3 & t \end{pmatrix} \to \begin{pmatrix} 1 & 1 & 1 \\ 0 & 1 & 2 \\ 0 & 2 & t - 1 \end{pmatrix} \to \begin{pmatrix} 1 & 1 & 1 \\ 0 & 1 & 2 \\ 0 & 0 & t - 5 \end{pmatrix}$$

> [!tip] In plain words
> Subtract row 1 from rows 2 and 3, which leaves zeros under the first 1. Then subtract twice row 2 from row 3, which leaves a zero in the second column. If the corner $t - 5$ is not zero, it is the third pivot.

Three pivots unless $t = 5$, where the rank drops to 2: the third row is then $2 \times$ row 2 $-$ row 1.

**Rank 1 means one pattern.** A nonzero matrix has rank 1 exactly when it is an outer product $uv^\top$: every column is a multiple of $u$, every row a multiple of $v^\top$. An expression matrix in which samples differ only by sequencing depth, $Y_{ij} = g_i s_j$ (gene level $g_i$ times depth $s_j$), is $gs^\top$, of rank 1. More generally, a rank-$r$ matrix is a sum of $r$ rank-1 matrices: each column of $A$ is a combination of its $r$ pivot columns, so $A = CR$ with $C$ the pivot columns ($m \times r$) and $R$ the nonzero rows of the reduced echelon form ($r \times n$).

### Rank and solvability

Compare the rank of $A$ with the rank of the augmented matrix $[A \; b]$ and with the number of unknowns $n$:

- $Ax = b$ has a solution if and only if $\operatorname{rank}[A \; b] = \operatorname{rank} A$, that is, $b \in C(A)$.
- A solution is unique if and only if $r = n$; otherwise there are $n - r$ free variables, and the solutions form $x_p + N(A)$ ([[Vector Space#Subspace or shifted subspace]]).[^strang]

| Shape and rank | Name | Solutions of $Ax = b$ |
|---|---|---|
| $r = m = n$ | square, invertible | exactly 1, for every $b$ ([[Inverse Matrix]]) |
| $r = n < m$ | tall, full column rank | 0 or 1: the typical overdetermined fit ([[Least Squares]]) |
| $r = m < n$ | wide, full row rank | infinitely many, for every $b$ |
| $r < m$, $r < n$ | rank-deficient | 0 or infinitely many |

[^strang]

```mermaid
flowchart TD
    A["Ax = b, A is m × n, rank r"] --> B{"rank [A b] = r ?"}
    B -- no --> C["No exact solution:<br/>b is outside C(A)<br/>→ least squares"]
    B -- yes --> D{"r = n ?"}
    D -- yes --> E["Exactly one solution"]
    D -- no --> F["Infinitely many:<br/>x_p + N(A), n − r free directions"]
```

### Rules of thumb

- $\operatorname{rank}(A^\top) = \operatorname{rank}(A)$ (row rank = column rank).
- $\operatorname{rank}(AB) \le \min(\operatorname{rank} A, \operatorname{rank} B)$: the columns of $AB$ are combinations of the columns of $A$, and its rows combinations of the rows of $B$.
- $\operatorname{rank}(A^\top A) = \operatorname{rank}(A)$ (Exercise 5): the normal equations of [[Least Squares]] have a unique solution exactly when $A$ has full column rank.
- Multiplying by an invertible matrix does not change the rank. Square $A$: full rank $\iff$ invertible $\iff \det A \ne 0$ ([[Determinant]]).

## Advanced (L3)

### Numerical rank and effective rank

In floating point, and with measured data, exact pivots are meaningless: rounding or noise makes almost every matrix full rank. The robust tool is the singular value decomposition: the rank equals the number of nonzero singular values $\sigma_1 \ge \sigma_2 \ge \dots \ge 0$, and the **numerical rank** counts those above a tolerance relative to $\sigma_1$ ([[Singular Value Decomposition]]).[^trefethen][^strang] For data the question changes again: not "how many are nonzero" but "how many stand above the noise". An invented matrix of 2000 genes × 12 samples, built from two gene programs plus noise:

```python
import numpy as np

rng = np.random.default_rng(1)
G, n = 2000, 12
programs = rng.normal(size=(G, 2))                      # invented: 2 gene programs
activity = rng.normal(size=(2, n)) * np.array([[3.0], [1.5]])
signal = programs @ activity                            # exact rank 2
Ynoisy = signal + rng.normal(0, 0.5, size=(G, n))       # plus measurement noise
sv = np.linalg.svd(Ynoisy, compute_uv=False)
energy = np.cumsum(sv ** 2) / np.sum(sv ** 2)
print(np.linalg.matrix_rank(signal), np.linalg.matrix_rank(Ynoisy))
print(sv.round(1))
print(energy[:4].round(3))
```

```text
2 12
[558.4 155.8  23.4  22.9  22.7  22.5  22.2  21.9  21.9  21.4  20.8  20.5]
[0.915 0.986 0.987 0.989]
```

The noisy matrix has rank 12, the maximum, yet two singular values stand far above a flat floor near 22, and the first two directions carry 98.6 % of the sum of squares. Its **effective rank** is 2: this is the situation Alter and colleagues described for real expression data.[^alter] Read the gap, not a fixed threshold: the floor rises with the noise (Exercise 4), and a weak program sinks into it.

### Rank is fragile; singular values are not

The rank is not a continuous function of the entries: adding $10^{-10}$ to one entry of a singular matrix can make it invertible, and a rank-deficient design becomes "full rank" after rounding. Singular values move continuously with the data, which is why both the near-collinear design ([[Multicollinearity]]) and the low-rank expression matrix are diagnosed from them, never from the exact rank.[^trefethen]

### What rank deficiency costs in a fit

If $X$ ($n \times p$) has rank $r < p$, least squares still has solutions, but they form a family $\hat\beta + N(X)$ of dimension $p - r$; the fitted values are unique, the coefficients are not. Software then returns one member of the family (often the minimum-norm one), and only combinations in the row space are meaningful ([[Least Squares#Advanced (L3)]], [[Fundamental Theorem of Linear Algebra]]).

## Mathematical representation

For $A \in \mathbb{R}^{m \times n}$:

$$\operatorname{rank} A = \#\text{pivots} = \dim C(A) = \dim C(A^\top) = \#\{i : \sigma_i > 0\} \le \min(m, n),$$

$$\operatorname{rank} A + \dim N(A) = n \quad \text{(rank-nullity)},$$

$$Ax = b \text{ solvable} \iff \operatorname{rank}[A \; b] = \operatorname{rank} A; \quad \text{unique} \iff \operatorname{rank} A = n.$$

> [!tip] In plain words
> Several counts that always agree: the pivots after elimination, the independent columns, the independent rows, and the stretching factors $\sigma_i$ that are not zero. None can exceed the number of rows or of columns: a 3 × 5 matrix has rank 3 at most.
>
> Each column either brings a new direction, which counts in the rank, or is a mix of the columns before it, which adds one independent way to reach zero. The two counts add up to $n$: 5 columns with rank 3 lose two dimensions.
>
> Glue $b$ to the matrix as one more column. If the rank does not grow, $b$ is already a mix of the columns, so a solution exists. When it exists, it is the only one if no column is a mix of the others.

Products: $\operatorname{rank}(AB) \le \min(\operatorname{rank} A, \operatorname{rank} B)$; $\operatorname{rank}(A^\top A) = \operatorname{rank}(A)$; $\operatorname{rank}(uv^\top) = 1$ for nonzero $u, v$; $\operatorname{rank}(A + B) \le \operatorname{rank} A + \operatorname{rank} B$. A rank-$r$ matrix factors as $A = CR$ with $C \in \mathbb{R}^{m \times r}$, $R \in \mathbb{R}^{r \times n}$.[^strang]

## Computational representation

Exact elimination for small integer or fractional matrices, then the SVD for floating-point data.

```python
from fractions import Fraction

def rank_exact(M):
    """Number of pivots that elimination finds, in exact arithmetic."""
    R = [[Fraction(a) for a in row] for row in M]
    m, n = len(R), len(R[0])
    r = 0
    for c in range(n):
        p = next((i for i in range(r, m) if R[i][c] != 0), None)
        if p is None:
            continue                                  # no pivot in this column
        R[r], R[p] = R[p], R[r]
        for i in range(r + 1, m):
            f = R[i][c] / R[r][c]
            R[i] = [a - f * b for a, b in zip(R[i], R[r])]
        r += 1
        if r == m:
            break
    return r

def classify(A, b):
    """Compare rank A with rank [A b] and with the number of unknowns."""
    r = rank_exact(A)
    rb = rank_exact([list(row) + [bi] for row, bi in zip(A, b)])
    n = len(A[0])
    if rb > r:
        return f"rank A = {r}, rank [A b] = {rb}: no solution"
    return f"rank A = {r}: " + ("one solution" if r == n else f"infinitely many ({n - r} free)")

# Marker genes x cell types (invented). Type C was profiled on an impure
# population, exactly half A and half B.
S = [[10, 0, 5],
     [2, 6, 4],
     [0, 8, 4],
     [4, 2, 3]]
b = [6, Fraction(18, 5), Fraction(16, 5), Fraction(16, 5)]   # bulk = 0.6 A + 0.4 B
noisy = [Fraction(61, 10), Fraction(7, 2), Fraction(33, 10), Fraction(16, 5)]
S_fixed = [row[:2] + [c] for row, c in zip(S, [1, 1, 0, 9])]  # a distinct profile for C
print(classify(S, b))
print(classify(S, noisy))
print(classify(S_fixed, b), "|", classify(S_fixed, noisy))

import numpy as np

g = np.array([50.0, 10.0, 200.0, 5.0])          # invented gene levels
s = np.array([1.0, 2.0, 0.5])                    # invented sequencing depths
Y = np.outer(g, s)                               # samples differ only by depth
print(np.linalg.matrix_rank(Y), np.linalg.matrix_rank(np.log(Y)))
print(np.linalg.svd(Y, compute_uv=False).round(3))
```

```text
rank A = 2: infinitely many (1 free)
rank A = 2, rank [A b] = 3: no solution
rank A = 3: one solution | rank A = 3, rank [A b] = 4: no solution
1 2
[473.055   0.      0.   ]
```

The depth-only matrix has rank 1 (one nonzero singular value); its logarithm has rank 2, because $\log Y_{ij} = \log g_i + \log s_j$ is a sum of two rank-1 matrices (Exercise 2).

## Worked example

> [!example] Can a bulk sample be deconvolved? (invented signatures)
> Four marker genes, three reference cell types $A$, $B$, $C$; the columns of $S$ are their signatures. By accident, the reference for $C$ was profiled on a population that was half $A$ and half $B$: column 3 $= \frac12$ column 1 $+ \frac12$ column 2.
> 1. **Rank.** Elimination finds 2 pivots for 3 columns: $\operatorname{rank} S = 2$, $\dim N(S) = 1$, spanned by $(1, 1, -2)$.
> 2. **Exact bulk profile** $b = 0.6\,s_A + 0.4\,s_B = (6, 3.6, 3.2, 3.2)$. $\operatorname{rank}[S \; b] = 2$: consistent, with infinitely many solutions $w = (0.6, 0.4, 0) + t\,(1, 1, -2)$. The proportions $(0.6, 0.4, 0)$, $(0.5, 0.3, 0.2)$ and $(0.4, 0.2, 0.4)$ all reproduce $b$ exactly.
> 3. **Measured bulk profile** $(6.1, 3.5, 3.3, 3.2)$: $\operatorname{rank}[S \; b] = 3 > 2$, no exact solution. A least-squares fit exists but is still not unique: the defect is in $S$, not in the noise.
> 4. **Fix the reference.** With a genuinely distinct profile for $C$, $\operatorname{rank} S = 3 = n$: the exact profile has one solution, and the noisy one has no exact solution but a unique least-squares estimate ([[Least Squares]]).
> 5. **Lesson.** Before fitting proportions, check that the signature matrix has full column rank, and look at its smallest singular value: two cell types with nearly proportional signatures give an unstable, not just a non-unique, answer.

## Common misconceptions

> [!warning] "A matrix with no zero row or column has full rank"
> Rank counts independent rows, not nonzero ones. $\begin{pmatrix} 1 & 2 \\ 2 & 4 \end{pmatrix}$ has no zero entry and rank 1; the depth-only expression matrix above has thousands of nonzero entries and rank 1.

> [!warning] "The rank of measured data tells how many patterns it contains"
> Noise makes measured matrices full rank. The number of patterns is read from the gap in the singular values (the effective rank), and depends on the noise level.

> [!warning] "Row rank and column rank can differ for non-square matrices"
> They are always equal. A $20000 \times 6$ expression matrix has rank at most 6, so its 20,000 gene rows span at most a 6-dimensional space.

> [!warning] "Rank deficiency only matters if the software complains"
> Many routines return coefficients for a rank-deficient design without an error. The fitted values are then fine and individual coefficients are arbitrary ([[Design Matrix]]).

## Exercises

> [!question] Exercise 1 (L2)
> For which $t$ does $\begin{pmatrix} 1 & 1 & 1 \\ 1 & 2 & 3 \\ 1 & 3 & t \end{pmatrix}$ have rank 2? Check with `rank_exact` for $t = 5$ and $t = 6$.

> [!success]- Solution
> Elimination (Core) leaves the last pivot $t - 5$: rank 2 exactly when $t = 5$, rank 3 otherwise. `rank_exact([[1, 1, 1], [1, 2, 3], [1, 3, 5]])` returns `2` and the same matrix with 6 returns `3`. For $t = 5$ the columns are $1$, $x$ and a function of $x$ sampled at $x = 1, 2, 3$, and the third column is $2 \times$ column 2 $-$ column 1: $2x - 1$ at those points.

> [!question] Exercise 2 (L2, Python)
> Samples that differ only by depth give $Y = gs^\top$, of rank 1. What is the rank of $\log_2 Y$? Of $\log_2 Y$ after centering each gene (row) across samples? After also centering each sample (column)?

> [!success]- Solution
> ```python
> L = np.log2(Y)
> Lc = L - L.mean(axis=1, keepdims=True)                  # center each gene
> print(np.linalg.matrix_rank(L), np.linalg.matrix_rank(Lc), np.allclose(Lc - Lc.mean(axis=0), 0))
> # 2 1 True
> ```
> $\log_2 Y_{ij} = a_i + c_j$ with $a_i = \log_2 g_i$, $c_j = \log_2 s_j$: the sum of $a\mathbf{1}^\top$ and $\mathbf{1}c^\top$, rank 2. Centering rows removes $a_i$ and leaves $c_j - \bar c$ in every row: rank 1. Centering columns too leaves zero. On the log scale, depth is an additive sample effect that centering (or normalization) removes completely.

> [!question] Exercise 3 (L2)
> A design matrix has 6 rows (samples), 4 columns and rank 3. How many independent relations link its columns? How many solutions can $X\beta = y$ have? How many least-squares solutions?

> [!success]- Solution
> $4 - 3 = 1$ relation: $N(X)$ is a line. $X\beta = y$ has no solution if $y \notin C(X)$ and infinitely many (a line of them) if $y \in C(X)$, never exactly one. The least-squares problem always has solutions, and they form a line $\hat\beta + N(X)$: one fitted vector, infinitely many coefficient vectors.

> [!question] Exercise 4 (L3, Python)
> Rebuild `signal` from the Advanced section and add noise of standard deviation 0.5, 2 and 5. Print the four largest singular values each time. When does the second program stop standing out?

> [!success]- Solution
> ```python
> for sigma in (0.5, 2.0, 5.0):
>     Ys = signal + np.random.default_rng(2).normal(0, sigma, size=(G, n))
>     print(sigma, np.linalg.svd(Ys, compute_uv=False)[:4].round(0))
> # 0.5 [558. 157.  24.  23.]
> # 2.0 [563. 179.  95.  93.]
> # 5.0 [597. 273. 236. 233.]
> ```
> The noise floor scales with $\sigma$ (about 23, 94, 235). At $\sigma = 2$ the gap after two values is still clear; at $\sigma = 5$ the second value, 273, barely exceeds the floor, and it is inflated by noise (156 without it). The effective rank is a property of signal and noise together: a weak biological program becomes invisible in noisier data.

> [!question] Exercise 5 (L3)
> Prove $\operatorname{rank}(A^\top A) = \operatorname{rank}(A)$ and deduce when the normal equations $A^\top A x = A^\top b$ have exactly one solution.

> [!success]- Solution
> If $Ax = 0$ then $A^\top Ax = 0$. Conversely, $A^\top Ax = 0$ gives $x^\top A^\top A x = \lVert Ax \rVert^2 = 0$, so $Ax = 0$. Hence $N(A^\top A) = N(A)$, and both matrices have $n$ columns, so rank-nullity gives equal ranks. $A^\top A$ is $n \times n$, invertible exactly when its rank is $n$, that is, when $A$ has full column rank: then the normal equations have one solution ([[Least Squares]]).

> [!question] Exercise 6 (L3, Python)
> A latent-factor model writes an expression matrix as $WH$, with $W$ genes × $k$ and $H$ $k$ × samples. Why is its rank at most $k$? Check with random nonnegative $W$ (2000 × 3) and $H$ (3 × 40).

> [!success]- Solution
> $\operatorname{rank}(WH) \le \min(\operatorname{rank} W, \operatorname{rank} H) \le k$. With `W = rng.random((2000, 3))`, `H = rng.random((3, 40))`, `np.linalg.matrix_rank(W @ H)` returns `3`. Fitting such a model is fitting a rank-$k$ matrix to data: choosing $k$ is choosing the effective rank ([[Low-Rank Approximation]]).

## Mastery checklist

- [ ] 1 Recognized: I can define the rank as the number of pivots, independent columns or independent rows, and name full column rank, full row rank and rank deficiency.
- [ ] 2 Understood: I can explain why row rank equals column rank, and use $\operatorname{rank} A$, $\operatorname{rank}[A \; b]$ and $n$ to classify the solutions of $Ax = b$.
- [ ] 3 Practiced: I can compute ranks by exact elimination and by singular values, and prove $\operatorname{rank}(A^\top A) = \operatorname{rank} A$.
- [ ] 4 Applied: I checked the rank of a real design matrix or signature matrix before fitting, and read the effective rank of a real expression matrix from its singular values.
- [ ] 5 Explained: I can explain why measured data are always full rank, what the effective rank measures, and what a rank-deficient fit can and cannot estimate.

## References

[^strang]: [[Introduction to Linear Algebra (Strang)]], 6th ed. (2023).
[^1806]: [[MIT 18.06SC - Linear Algebra]], Unit I "Ax = b and the Four Subspaces".
[^axler]: [[Linear Algebra Done Right (Axler)]], 4th ed. (2024), treatment of linear maps and their matrices (column rank equals row rank).
[^trefethen]: [[Numerical Linear Algebra (Trefethen)]], 1997, lectures on the singular value decomposition and on conditioning (lecture numbers not verified).
[^alter]: [[Alter 2000 - Singular Value Decomposition for Genome-Wide Expression Data Processing and Modeling]], *PNAS* 97(18):10101-10106.
[^orth]: [[Orth 2010 - What Is Flux Balance Analysis]], *Nature Biotechnology*, steady-state mass balance $Sv = 0$.
[^leek]: [[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]], *Nature Reviews Genetics* 11:733-739.
