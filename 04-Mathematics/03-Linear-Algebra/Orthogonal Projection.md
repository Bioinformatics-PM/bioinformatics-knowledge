---
aliases:
  - Projection Matrix
  - Projector
  - Orthogonal Projector
  - Projection onto a Subspace
  - Hat Matrix
  - Oblique Projection
  - Projection orthogonale
tags:
  - type/concept
  - domain/mathematics
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Dot Product]]"
  - "[[Vector Norm]]"
  - "[[Inverse Matrix]]"
  - "[[Symmetric Matrix]]"
  - "[[Basis and Dimension]]"
  - "[[Fundamental Theorem of Linear Algebra]]"
related:
  - "[[Least Squares]]"
  - "[[Linear Regression]]"
  - "[[Multiple Linear Regression]]"
  - "[[Design Matrix]]"
  - "[[Regression Diagnostics]]"
  - "[[Gram-Schmidt Process]]"
  - "[[QR Decomposition]]"
  - "[[Linear Transformation]]"
  - "[[Principal Component Analysis]]"
  - "[[Batch Effect]]"
  - "[[Batch Effect Correction]]"
projects: []
sources:
  - "[[Introduction to Linear Algebra (Strang)]]"
  - "[[MIT 18.06SC - Linear Algebra]]"
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Alter 2000 - Singular Value Decomposition for Genome-Wide Expression Data Processing and Modeling]]"
  - "[[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]]"
---

# Orthogonal Projection

> [!abstract]
> The orthogonal projection of a vector $b$ onto a subspace is the point $p$ of the subspace closest to $b$, characterized by an error $b - p$ perpendicular to the subspace. Onto the column space of $A$ it is $p = Pb$ with $P = A(A^\top A)^{-1}A^\top$: the fitted values of every regression, and the tool that removes a known unwanted signal from data.

## Definition

Let $V$ be a subspace of $\mathbb{R}^m$. The **orthogonal projection** of $b \in \mathbb{R}^m$ onto $V$ is the unique $p \in V$ such that $b - p$ is orthogonal to every vector of $V$.[^strang][^1806]

- **Onto a line** through $a \ne 0$: $p = \dfrac{a^\top b}{a^\top a}\,a$, with projection matrix $P = \dfrac{aa^\top}{a^\top a}$.
- **Onto the column space** of $A \in \mathbb{R}^{m \times n}$ with independent columns: $p = A\hat x$ with $\hat x = (A^\top A)^{-1}A^\top b$, and
$$P = A(A^\top A)^{-1}A^\top.$$
  > [!tip] In plain words
  > $P$ is a machine that drops any point straight down onto the surface built from the columns of $A$. Read from right to left: compare the point with each column, correct for the lengths and overlaps of the columns, then rebuild a point from them.

A projection matrix satisfies $P^2 = P$ (projecting twice changes nothing) and, for an orthogonal projection, $P^\top = P$.[^strang] Projections and least squares belong to Unit II of MIT 18.06SC.[^1806]

## Why it matters

- **Fitted values of a regression.** In $y = X\beta + \varepsilon$, the least-squares fitted values are $\hat y = Hy$ with $H = X(X^\top X)^{-1}X^\top$, the "hat matrix"; the residuals are $(I - H)y$ ([[Least Squares]], [[Linear Regression]]). The diagonal of $H$ gives the leverage of each observation ([[Regression Diagnostics]]), and adjusting a coefficient for covariates is a projection that removes them ([[Multiple Linear Regression#Advanced (L3)]]).
- **Removing an unwanted signal.** Subtracting the projection onto known nuisance directions (batch indicators, a technical covariate) removes their contribution from each gene. Alter and colleagues filtered out SVD components judged to represent noise or experimental artifacts in this way, to make arrays comparable.[^alter] Projection cannot separate a batch from a condition that it is fully confounded with, which only design prevents.[^leek] ([[Batch Effect Correction]], Worked example)
- **Centering is a projection.** Projecting a vector onto the constant direction $\mathbf{1}$ gives its mean in every entry; the error is the centered vector (Core). Every "subtract the mean" in a pipeline is $I - \frac1n\mathbf{1}\mathbf{1}^\top$.
- **Dimensionality reduction.** Keeping the first $k$ principal components projects each sample onto the span of $k$ orthonormal loading vectors, $QQ^\top x$; the discarded part is the error ([[Principal Component Analysis]]).[^isl]

## Core (L2)

### Onto a line

Look for $p = \hat x a$. The error must be perpendicular to $a$:

$$a^\top(b - \hat x a) = 0 \implies \hat x = \frac{a^\top b}{a^\top a}.$$

> [!tip] In plain words
> The gap between $b$ and its shadow is at right angles to $a$, so their dot product is zero. Solving gives $\hat x$, the number of copies of $a$ in the shadow. For $a = (1, 0)$ and $b = (3, 4)$, that number is 3.

Example: $a = \mathbf{1} = (1, 1, 1)$, $b = (3, 5, 10)$. Then $\hat x = 18/3 = 6$, the mean; $p = (6, 6, 6)$ and $e = (-3, -1, 4)$, which sums to 0. The vector of means is the projection onto $\mathbf{1}$, the centered data are the error.

![[orthogonal-projection-line-plane.svg]]

### Onto a subspace

Let the columns $a_1, \dots, a_n$ of $A$ be a basis of $V$, and look for $p = A\hat x$. The error must be perpendicular to every column, $a_j^\top(b - A\hat x) = 0$, all at once:

$$A^\top(b - A\hat x) = 0 \iff A^\top A\,\hat x = A^\top b.$$

> [!tip] In plain words
> One condition per column, written on a single line: the gap between $b$ and its shadow has a zero dot product with each column of $A$. Rearranged, this gives as many equations as unknowns, so it can be solved like an ordinary system.

These are the **normal equations**. When the columns are independent, $A^\top A$ is invertible ([[Matrix Rank]]), so $\hat x = (A^\top A)^{-1}A^\top b$ and $p = A(A^\top A)^{-1}A^\top b$.[^strang] Do not cancel $A$ against $A^{-1}$: $A$ is rectangular and has no inverse; only when $A$ is square and invertible does $P$ reduce to $I$ (the subspace is everything).

### Properties

- **Idempotent and symmetric**: $P^2 = A(A^\top A)^{-1}(A^\top A)(A^\top A)^{-1}A^\top = P$, and $P^\top = P$ ([[Symmetric Matrix]]).
- **Complement**: $I - P$ is the orthogonal projection onto $V^\perp$. With $V = C(A)$, that is the left null space $N(A^\top)$ ([[Fundamental Theorem of Linear Algebra]]): $b = Pb + (I - P)b$ splits $b$ into perpendicular pieces.
- **Pythagoras**: $\lVert b \rVert^2 = \lVert p \rVert^2 + \lVert e \rVert^2$. For the example above, $134 = 108 + 26$: the sum of squares splits into $n\bar y^2$ and the sum of squared deviations, the identity behind the analysis of variance.
- **Rank and trace**: $\operatorname{rank} P = \operatorname{trace} P = \dim V$; the eigenvalues of $P$ are 1 (on $V$) and 0 (on $V^\perp$).
- **Orthonormal basis**: if $Q$ has orthonormal columns spanning $V$, $Q^\top Q = I$ and $P = QQ^\top$: no system to solve. This is why orthonormal bases are built first ([[Gram-Schmidt Process]], [[QR Decomposition]]).

### The closest point

For any $v \in V$, $b - v = (b - p) + (p - v)$ with $b - p \perp V$ and $p - v \in V$, so

$$\lVert b - v \rVert^2 = \lVert b - p \rVert^2 + \lVert p - v \rVert^2 \ge \lVert b - p \rVert^2,$$

with equality only for $v = p$. The projection solves the problem "closest point of $V$ to $b$", which is [[Least Squares]] seen from the data side.

> [!tip] In plain words
> This is Pythagoras, with the right angle at $p$. The path from $b$ to any other point $v$ of the surface is the long side. If the straight drop is 3 and $v$ lies 4 away from $p$, that path is 5.

## Advanced (L3)

### The hat matrix in regression

With a design $X$ of full column rank $p$, $H = X(X^\top X)^{-1}X^\top$ has trace $p$: the leverages $h_{ii}$ sum to the number of coefficients, their average is $p/n$, and each lies between 0 and 1 (Exercise 4). The residuals $e = (I - H)y$ live in a space of dimension $n - p$, which is why the residual variance divides by $n - p$ degrees of freedom ([[Multiple Linear Regression]]). Removing $k$ nuisance directions from data by projection likewise leaves $n - k$ dimensions: downstream tests on projected data must count those lost degrees of freedom.

### Oblique projections and batch removal that keeps the condition

A matrix with $P^2 = P$ but $P^\top \ne P$ is an **oblique** projection: it maps onto a subspace along a direction that is not perpendicular to it. Removing a batch effect while keeping the condition effect is one. Fit $y \approx \beta_0 + \beta_T\,\text{treated} + \beta_B\,\text{batch}$, then subtract only $\hat\beta_B\,\text{batch}$. The map $y \mapsto y - \hat\beta_B(y)\,\text{batch}$ is linear and idempotent (applying it again finds no batch effect left), but not symmetric (Exercise 5). It projects onto the space orthogonal to the batch direction **after** adjusting for the condition, not onto the orthogonal complement of the batch column itself. The naive version, $(I - P_B)y$, is orthogonal and removes the batch means, condition included (Worked example).

### Projections in numerical code

Forming $(A^\top A)^{-1}$ is never necessary: compute $\hat x$ by a solve or, better, from $A = QR$, so that $p = QQ^\top b$ ([[QR Decomposition]]). For a large $m$, $P$ itself ($m \times m$) is rarely formed: $p = Q(Q^\top b)$ costs $O(mn)$ per vector.

## Mathematical representation

For $V = C(A)$, $A \in \mathbb{R}^{m \times n}$ of rank $n$:

$$P = A(A^\top A)^{-1}A^\top, \quad P^2 = P, \quad P^\top = P, \quad PA = A, \quad P\,y = 0 \text{ for } y \in N(A^\top),$$

$$b = \underbrace{Pb}_{\in C(A)} + \underbrace{(I - P)b}_{\in N(A^\top)}, \qquad \lVert b \rVert^2 = \lVert Pb \rVert^2 + \lVert (I - P)b \rVert^2,$$

$$Pb = \arg\min_{v \in C(A)} \lVert b - v \rVert, \qquad \operatorname{trace} P = \operatorname{rank} P = n.$$

> [!tip] In plain words
> The facts that make a projection, one by one. Projecting twice is the same as once. The table is symmetric. The columns of $A$ already lie on the surface, so they do not move. A point at right angles to the surface drops to zero.
>
> Any $b$ splits into two pieces: its shadow on the surface, and the gap between the two. These pieces meet at right angles, so their squared lengths add up. If they measure 3 and 4, then $b$ measures 5.
>
> The words "arg min" mean "the point that makes this smallest": the shadow is the point of the surface closest to $b$. The trace, the sum of the diagonal of $P$, gives the dimension of that surface: 1 for a line, 2 for a plane.

With orthonormal $Q$ spanning $V$: $P = QQ^\top$. Onto a line: $P = aa^\top / a^\top a$, rank 1. $P$ depends only on the subspace, not on the basis: replacing $A$ by $AT$ with $T$ invertible gives the same $P$ (Exercise 6).

## Computational representation

Exact projection onto a line with fractions; projection matrices with NumPy, computed with a solve.

```python
from fractions import Fraction as Fr

def dot(u, v):
    return sum(a * b for a, b in zip(u, v))

def project_onto_line(a, b):
    """p = (a.b / a.a) a, exact when the inputs are integers or fractions."""
    xhat = Fr(dot(a, b)) / dot(a, a)
    p = [xhat * ai for ai in a]
    return xhat, p, [bi - pi for bi, pi in zip(b, p)]

xhat, p, e = project_onto_line([1, 1, 1], [3, 5, 10])
print(xhat, [str(v) for v in p], [str(v) for v in e], dot(e, [1, 1, 1]))
b = [3, 5, 10]
print(dot(b, b), dot(p, p), dot(e, e))                    # Pythagoras

import numpy as np

def projector(A):
    """P = A (A^T A)^{-1} A^T, computed with a solve instead of an inverse."""
    return A @ np.linalg.solve(A.T @ A, A.T)

A = np.array([[1.0, 0.0], [0.0, 1.0], [1.0, 1.0]])
P = projector(A)
print(P.round(4))
print(np.allclose(P @ P, P), np.allclose(P, P.T), round(np.trace(P), 10),
      np.linalg.eigvalsh(P).round(10) + 0.0)
bb = np.array([1.0, 2.0, 4.0])
pp, ee = P @ bb, bb - P @ bb
print(pp.round(4), ee.round(4), np.allclose(A.T @ ee, 0))
Q, _ = np.linalg.qr(A)
print(np.allclose(Q @ Q.T, P))
```

```text
6 ['6', '6', '6'] ['-3', '-1', '4'] 0
134 108 26
[[ 0.6667 -0.3333  0.3333]
 [-0.3333  0.6667  0.3333]
 [ 0.3333  0.3333  0.6667]]
True True 2.0 [0. 1. 1.]
[1.3333 2.3333 3.6667] [-0.3333 -0.3333  0.3333] True
True
```

For the plane spanned by $(1, 0, 1)$ and $(0, 1, 1)$: $P$ is symmetric and idempotent, has trace 2 and eigenvalues $0, 1, 1$; the error $(-\frac13, -\frac13, \frac13)$ is perpendicular to both columns, and the orthonormal basis from QR gives the same $P = QQ^\top$.

## Worked example

> [!example] Removing a known batch effect (invented data)
> One gene in six samples, two processing batches, unbalanced: batch 1 holds two controls and one treated sample, batch 2 one control and two treated. The invented truth is $y = 5 + 2\,\text{treated} + 3\,\text{batch2} + \text{small noise}$.
> 1. **Naive removal**: project out the batch indicators, $y - P_B y$, which subtracts each batch's mean. The treated-minus-control difference falls to 1.711.
> 2. **Why.** Batch 2 contains more treated samples, so its mean is raised by the treatment as well as by the batch: subtracting batch means removes part of the condition effect. With a balanced design the batch means would carry the same share of treatment and nothing would be lost.
> 3. **Fit both, remove one.** Regress $y$ on intercept, treated and batch2: $\hat\beta = (5.025, 1.925, 3.025)$. Subtract only $\hat\beta_B\,\text{batch2}$: the corrected values keep a treatment difference of 1.925, the fitted effect.
> 4. **Limits.** Had every treated sample been in batch 2, the treated and batch columns would coincide: rank 2 for 3 columns, no unique $\hat\beta_B$, and no projection could split the two effects.[^leek] For testing, keep batch in the model rather than testing corrected data, which hides the lost degree of freedom (Advanced).
>
> ```python
> treated = np.array([0, 0, 1, 0, 1, 1.0])                  # invented, unbalanced
> batch2 = np.array([0, 0, 0, 1, 1, 1.0])
> noise = np.array([0.1, -0.1, 0.0, 0.1, 0.0, -0.1])
> y = 5 + 2 * treated + 3 * batch2 + noise                  # true treatment effect 2
> XB = np.column_stack([1 - batch2, batch2])                # batch indicators
> naive = y - projector(XB) @ y                              # project out batch
> X = np.column_stack([np.ones(6), treated, batch2])
> beta = np.linalg.lstsq(X, y, rcond=None)[0]
> kept = y - batch2 * beta[2]                                # remove only the fitted batch part
> effect = lambda v: v[treated == 1].mean() - v[treated == 0].mean()
> print(naive.round(3), round(effect(naive), 3))
> print(beta.round(3), kept.round(3), round(effect(kept), 3))
> ```
>
> ```text
> [-0.567 -0.767  1.333 -1.233  0.667  0.567] 1.711
> [5.025 1.925 3.025] [5.1   4.9   7.    5.075 6.975 6.875] 1.925
> ```

## Common misconceptions

> [!warning] "$A(A^\top A)^{-1}A^\top = AA^{-1}(A^\top)^{-1}A^\top = I$"
> $A$ is rectangular and has no inverse, so the product cannot be split. $P = I$ only when $C(A)$ is the whole space.

> [!warning] "Every matrix with $P^2 = P$ is an orthogonal projection"
> Idempotence makes it a projection; symmetry makes it orthogonal. $\begin{pmatrix} 1 & 1 \\ 0 & 0 \end{pmatrix}$ is idempotent but projects along $(1, -1)$, not perpendicularly; the batch removal that keeps the condition is also oblique.

> [!warning] "Regressing out batch removes only the batch"
> Projecting onto the complement of the batch columns removes everything in their span, including any part of the biology that is correlated with batch (Worked example). Fit the nuisance and the biology together, and remove only the nuisance part.

> [!warning] "Projected data have as many degrees of freedom as raw data"
> Projecting out $k$ directions confines the data to $n - k$ dimensions. Tests that treat the corrected values as $n$ independent observations overstate the evidence.

## Exercises

> [!question] Exercise 1 (L2)
> Project $b = (1, 2, 2)$ onto the line through $a = (1, 1, 0)$. Check that the error is perpendicular to $a$.

> [!success]- Solution
> $\hat x = a^\top b / a^\top a = 3/2$, $p = (\frac32, \frac32, 0)$, $e = b - p = (-\frac12, \frac12, 2)$, and $a^\top e = -\frac12 + \frac12 + 0 = 0$. With the code above, `project_onto_line([1, 1, 0], [1, 2, 2])` returns `3/2`, `['3/2', '3/2', '0']`, `['-1/2', '1/2', '2']`.

> [!question] Exercise 2 (L2)
> Show that projecting $y \in \mathbb{R}^n$ onto $\mathbf{1}$ gives $\bar y\mathbf{1}$, and deduce from Pythagoras that $\sum_i y_i^2 = n\bar y^2 + \sum_i (y_i - \bar y)^2$.

> [!success]- Solution
> $\hat x = \mathbf{1}^\top y / \mathbf{1}^\top\mathbf{1} = \sum_i y_i / n = \bar y$, so $p = \bar y\mathbf{1}$ and $e = y - \bar y\mathbf{1}$, the centered vector. $\lVert p \rVert^2 = n\bar y^2$, $\lVert e \rVert^2 = \sum_i (y_i - \bar y)^2$, and $p \perp e$ gives the identity. For $(3, 5, 10)$: $134 = 108 + 26$.

> [!question] Exercise 3 (L2, Python)
> Compute the projection onto the plane $x_1 + x_2 + x_3 = 0$ in two ways: from the basis $(-1, 1, 0)$, $(-1, 0, 1)$, and as $I$ minus the projection onto $\mathbf{1}$.

> [!success]- Solution
> ```python
> A3 = np.array([[-1.0, -1.0], [1.0, 0.0], [0.0, 1.0]])   # basis of x1 + x2 + x3 = 0
> one = np.ones((3, 1))
> print((3 * projector(A3)).round(10), np.allclose(projector(A3), np.eye(3) - projector(one)))
> # [[ 2. -1. -1.]
> #  [-1.  2. -1.]
> #  [-1. -1.  2.]] True
> ```
> The plane is the orthogonal complement of $\mathbf{1}$, so its projector is $I - \frac13\mathbf{1}\mathbf{1}^\top$: the centering matrix ([[Linear Transformation]]).

> [!question] Exercise 4 (L3)
> Show that the eigenvalues of an orthogonal projection $P$ are 0 or 1, that $\operatorname{trace} P = \operatorname{rank} P$, and that the leverages $h_{ii}$ of a full-rank design with $p$ columns lie in $[0, 1]$ and sum to $p$.

> [!success]- Solution
> If $Pv = \lambda v$ with $v \ne 0$, then $\lambda v = Pv = P^2 v = \lambda^2 v$, so $\lambda \in \{0, 1\}$. $P$ is symmetric, hence diagonalizable with an orthonormal eigenbasis; the trace is the sum of the eigenvalues, the number of 1s, which is the rank. For $H$: $\operatorname{trace} H = \operatorname{rank} X = p$, so $\sum_i h_{ii} = p$. And $h_{ii} = e_i^\top H e_i = e_i^\top H^\top H e_i = \lVert He_i \rVert^2 \ge 0$, while $\lVert He_i \rVert^2 \le \lVert e_i \rVert^2 = 1$ by Pythagoras.

> [!question] Exercise 5 (L3, Python)
> Using `X`, `batch2`, `y` and `kept` from the worked example, build the matrix $T$ of the map $y \mapsto y - \hat\beta_B(y)\,\text{batch2}$. Check that $T^2 = T$, that $T$ is not symmetric, and that $Ty$ equals `kept`.

> [!success]- Solution
> $\hat\beta = X^+ y$, so $\hat\beta_B(y)$ is the third row of the pseudoinverse $X^+$ applied to $y$, and $T = I - \text{batch2}\,(X^+)_{3,\cdot}$.
> ```python
> T = np.eye(6) - np.outer(batch2, np.linalg.pinv(X)[2])    # y -> y - batch2 * beta_batch(y)
> print(np.allclose(T @ T, T), np.allclose(T, T.T), np.allclose(T @ y, kept))
> # True False True
> ```
> Idempotent but not symmetric: an oblique projection. It removes the batch direction along the part of it not explained by the condition.

> [!question] Exercise 6 (L3, Python)
> Prove that $P = A(A^\top A)^{-1}A^\top$ does not change when $A$ is replaced by $AT$ with $T$ invertible, and check it numerically.

> [!success]- Solution
> $(AT)\big((AT)^\top AT\big)^{-1}(AT)^\top = AT\,T^{-1}(A^\top A)^{-1}(T^\top)^{-1}\,T^\top A^\top = A(A^\top A)^{-1}A^\top$, using the inverse of a product of square invertible matrices.
> ```python
> Tm = np.array([[2.0, 1.0], [0.0, -1.0]])
> print(np.allclose(projector(A @ Tm), projector(A)))
> # True
> ```
> The projection depends only on the subspace: reparameterizing a design (another reference level, rescaled covariates) leaves the fitted values unchanged ([[Design Matrix]]).

## Mastery checklist

- [ ] 1 Recognized: I can define the orthogonal projection onto a line and onto a subspace, and write $P = A(A^\top A)^{-1}A^\top$.
- [ ] 2 Understood: I can derive the normal equations from "the error is perpendicular to the subspace", and explain $P^2 = P$, $P^\top = P$ and Pythagoras.
- [ ] 3 Practiced: I can compute projections exactly and with NumPy (solve or QR, never an explicit inverse), and verify their properties.
- [ ] 4 Applied: I computed fitted values and leverages of a real regression, or removed a known technical covariate from a real expression matrix while keeping the condition effect.
- [ ] 5 Explained: I can explain why regressing out a confounded nuisance removes biology, what an oblique projection is, and why projected data lose degrees of freedom.

## References

[^strang]: [[Introduction to Linear Algebra (Strang)]], 6th ed. (2023), projections onto lines and subspaces, projection matrices.
[^1806]: [[MIT 18.06SC - Linear Algebra]], Unit II "Least Squares, Determinants and Eigenvalues" (projections and least squares).
[^isl]: [[An Introduction to Statistical Learning (James)]], Python edition (2023), principal components analysis.
[^alter]: [[Alter 2000 - Singular Value Decomposition for Genome-Wide Expression Data Processing and Modeling]], *PNAS* 97(18):10101-10106, filtering of eigengenes representing noise or artifacts.
[^leek]: [[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]], *Nature Reviews Genetics* 11:733-739.
