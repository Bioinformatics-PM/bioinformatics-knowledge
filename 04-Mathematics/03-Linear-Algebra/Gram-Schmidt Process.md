---
aliases:
  - Gram-Schmidt Orthogonalization
  - Gram-Schmidt Orthonormalization
  - Classical Gram-Schmidt
  - Modified Gram-Schmidt
  - Orthonormal Basis
  - Orthogonal Matrix
  - Procédé de Gram-Schmidt
  - Matrice orthogonale
tags:
  - type/algorithm
  - domain/mathematics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Dot Product]]"
  - "[[Vector Norm]]"
  - "[[Linear Independence]]"
  - "[[Basis and Dimension]]"
  - "[[Orthogonal Projection]]"
related:
  - "[[QR Decomposition]]"
  - "[[Least Squares]]"
  - "[[Matrix Rank]]"
  - "[[Linear Transformation]]"
  - "[[Design Matrix]]"
  - "[[Multiple Linear Regression]]"
  - "[[Floating-Point Arithmetic]]"
  - "[[Numerical Linear Algebra]]"
  - "[[Spectral Theorem]]"
projects: []
sources:
  - "[[Introduction to Linear Algebra (Strang)]]"
  - "[[MIT 18.06SC - Linear Algebra]]"
  - "[[Linear Algebra Done Right (Axler)]]"
  - "[[Numerical Linear Algebra (Trefethen)]]"
  - "[[LAPACK Users' Guide (Anderson)]]"
---

# Gram-Schmidt Process

> [!abstract]
> The Gram-Schmidt process turns independent vectors into an orthonormal basis of the same space, one vector at a time: subtract from each vector its components along the directions already built, then rescale to length 1. The coefficients it records are the factorization $A = QR$.

## Problem

- **Input**: linearly independent vectors $a_1, \dots, a_n \in \mathbb{R}^m$ ($n \le m$), the columns of a matrix $A$ ([[Linear Independence]]).
- **Output**: orthonormal vectors $q_1, \dots, q_n$ ($q_i \cdot q_j = 0$ for $i \ne j$, $\lVert q_i \rVert = 1$) such that $q_1, \dots, q_k$ span the same subspace as $a_1, \dots, a_k$ for every $k$, plus the upper triangular matrix $R$ of coefficients with $A = QR$.[^strang][^axler]
- **Biological use**: orthogonal polynomial regressors for time courses and dose-response curves (Worked example); seeing why adjusting for a covariate amounts to removing its direction from the data ([[Orthogonal Projection]]); and the idea behind the [[QR Decomposition]] that regression software uses to fit linear models.

## Intuition

With an orthonormal basis, everything is a dot product: the coordinate of $x$ along $q_i$ is $q_i \cdot x$, projections need no system to solve, and lengths and angles are those of ordinary coordinates. Gram-Schmidt manufactures such a basis. Keep the direction of $a_1$. From $a_2$, remove its shadow on $q_1$; what is left is orthogonal to $q_1$. From $a_3$, remove its shadows on $q_1$ and $q_2$, and so on. Each leftover is rescaled to length 1.

![[gram-schmidt-second-step.svg]]

## Mathematical formulation

For $k = 1, \dots, n$:

$$e_k = a_k - \sum_{i=1}^{k-1} r_{ik}\, q_i, \qquad r_{ik} = q_i^\top a_k \ (i < k), \qquad r_{kk} = \lVert e_k \rVert, \qquad q_k = \frac{e_k}{r_{kk}}.$$

> [!tip] In plain words
> Take the next arrow and remove its shadow on each direction already built. What is left stands at right angles to all of them. Measure its length, then divide by it to get an arrow of length 1.

- $e_k$ is $a_k$ minus its [[Orthogonal Projection|orthogonal projection]] onto $\operatorname{span}(q_1, \dots, q_{k-1})$, so it is orthogonal to every earlier $q_i$ (take the dot product with $q_j$: all terms cancel except $q_j^\top a_k - r_{jk} = 0$).
- $r_{kk} > 0$ exactly when $a_k$ is not a combination of $a_1, \dots, a_{k-1}$; a zero $e_k$ signals a dependent column ([[Matrix Rank]]).
- Rearranged, $a_k = r_{1k} q_1 + \dots + r_{kk} q_k$: column $k$ of $A$ uses only the first $k$ columns of $Q$, so $R = (r_{ik})$ is upper triangular and $A = QR$ ([[QR Decomposition]]).[^strang][^tb]

### Orthogonal matrices

A matrix $Q \in \mathbb{R}^{m \times n}$ with orthonormal columns satisfies $Q^\top Q = I_n$. When it is square it is called an **orthogonal matrix**: then $Q^{-1} = Q^\top$, and $QQ^\top = I$ as well.[^strang][^1806] Rotations, reflections and permutation matrices are examples. Consequences, each a one-line computation:

| Property | Why | Use |
|---|---|---|
| $\lVert Qx \rVert = \lVert x \rVert$ | $\lVert Qx \rVert^2 = x^\top Q^\top Q x = x^\top x$ | rotating data changes no distance |
| $(Qx) \cdot (Qy) = x \cdot y$ | same computation | angles and correlations preserved |
| coordinates $c = Q^\top x$ | $x = Qc \Rightarrow Q^\top x = c$ | no system to solve ([[Basis and Dimension]]) |
| projection $P = QQ^\top$ | $A(A^\top A)^{-1}A^\top$ with $A = Q$ | fitted values of a regression |
| $\det Q = \pm 1$ | $\det(Q^\top)\det Q = \det I = 1$ | volume preserved ([[Determinant]]) |
| products of orthogonal matrices are orthogonal | $(Q_1Q_2)^\top Q_1Q_2 = I$ | chains of reflections build $Q$ |

The second property is why [[Principal Component Analysis]] can rotate a centered expression matrix into principal-component coordinates without distorting distances between samples: the rotation is an orthogonal matrix of eigenvectors ([[Spectral Theorem]]).

## Algorithm

Two orders of the same arithmetic. **Classical** Gram-Schmidt (CGS) computes all the $r_{ik}$ of column $k$ from the original $a_k$; **modified** Gram-Schmidt (MGS) subtracts each projection as soon as it is known and projects the updated vector. They agree in exact arithmetic and differ in floating point (Advanced).[^tb]

```text
GRAM-SCHMIDT(a_1..a_n), modified version
for k = 1..n:
    v = a_k
    for i = 1..k-1:
        r_ik = q_i · v          # classical: r_ik = q_i · a_k
        v = v - r_ik q_i
    r_kk = ||v||
    if r_kk = 0: stop, a_k depends on a_1..a_{k-1}
    q_k = v / r_kk
return Q = [q_1..q_n], R = (r_ik)
```

## Complexity

Step $k$ makes $k - 1$ dot products and $k - 1$ vector updates of length $m$, about $4m(k-1)$ floating-point operations; summing over $k$ gives $\approx 2mn^2$ flops.

| | Time (flops) | Space |
|---|---|---|
| Gram-Schmidt (CGS or MGS) | $\approx 2mn^2$ | $mn$ for $Q$, $n^2/2$ for $R$ |
| Householder QR (what LAPACK does) | $\approx 2mn^2 - \tfrac23 n^3$[^tb] | $A$ overwritten by $R$ and the reflectors |

## Implementation

```python
import math

def dot(u, v):
    return sum(a * b for a, b in zip(u, v))

def gram_schmidt(columns, modified=True, tol=1e-12):
    """Orthonormalize vectors a_1..a_n. Returns (Q, R) with a_k = sum_i R[i][k] q_i.

    modified=False is classical Gram-Schmidt (project the original a_k);
    modified=True projects the partially orthogonalized vector (same result in exact arithmetic).
    """
    n = len(columns)
    Q, R = [], [[0.0] * n for _ in range(n)]
    for k, a in enumerate(columns):
        v = [float(x) for x in a]
        for i, q in enumerate(Q):
            R[i][k] = dot(q, v if modified else a)
            v = [vj - R[i][k] * qj for vj, qj in zip(v, q)]
        norm = math.sqrt(dot(v, v))
        if norm <= tol * math.sqrt(dot(a, a)):
            raise ValueError(f"vector {k + 1} is (numerically) a combination of the previous ones")
        R[k][k] = norm
        Q.append([vj / norm for vj in v])
    return Q, R

t = [0, 1, 2, 3, 4]                                   # 5 equally spaced time points
cols = [[1] * 5, t, [ti ** 2 for ti in t]]            # intercept, linear, quadratic
Q, R = gram_schmidt(cols)
for k, q in enumerate(Q):                             # unnormalized e_k = r_kk q_k
    print(f"e{k + 1} =", [round(R[k][k] * x, 6) + 0.0 for x in q], " r_kk =", round(R[k][k], 4))
print("R =", [[round(x, 4) for x in row] for row in R])
print("Q^T Q =", [[round(dot(qi, qj), 12) + 0.0 for qj in Q] for qi in Q])

import numpy as np
A = np.array(cols, dtype=float).T                     # 5 x 3, columns 1, t, t^2
Qn, Rn = np.linalg.qr(A)                              # LAPACK geqrf (Householder)
print(np.allclose(np.abs(Qn), np.abs(np.array(Q).T)), np.allclose(np.abs(Rn), np.abs(np.array(R))))
print(np.sign(np.diag(Rn)))                           # LAPACK does not force r_kk > 0
```

```text
e1 = [1.0, 1.0, 1.0, 1.0, 1.0]  r_kk = 2.2361
e2 = [-2.0, -1.0, 0.0, 1.0, 2.0]  r_kk = 3.1623
e3 = [2.0, -1.0, -2.0, -1.0, 2.0]  r_kk = 3.7417
R = [[2.2361, 4.4721, 13.4164], [0.0, 3.1623, 12.6491], [0.0, 0.0, 3.7417]]
Q^T Q = [[1.0, 0.0, 0.0], [0.0, 1.0, 0.0], [0.0, 0.0, 1.0]]
True True
[-1.  1.  1.]
```

NumPy's `qr` calls LAPACK (its docstring names `dgeqrf`), which uses Householder reflections rather than Gram-Schmidt ([[QR Decomposition]]).[^lapack] The factors agree up to the sign of each column of $Q$ and row of $R$: the factorization is unique only once the signs of the $r_{kk}$ are fixed.

## Worked example

> [!example] Orthogonal polynomial trends for a time course (invented data)
> A gene is measured at 5 equally spaced times $t = 0, 1, 2, 3, 4$; we want its constant, linear and quadratic trends. The raw design columns $\mathbf{1}$, $t$, $t^2$ are far from orthogonal ($\mathbf{1} \cdot t^2 = 30$).
> 1. $e_1 = \mathbf{1} = (1, 1, 1, 1, 1)$, $r_{11} = \sqrt5$.
> 2. $r_{12} = q_1 \cdot t = 10/\sqrt5$, so $e_2 = t - 2\cdot\mathbf{1} = (-2, -1, 0, 1, 2)$: centering *is* the first Gram-Schmidt step. $r_{22} = \sqrt{10}$.
> 3. $t^2 = (0, 1, 4, 9, 16)$: its component along $\mathbf{1}$ is its mean 6, its component along $e_2$ is $(e_2 \cdot t^2)/(e_2 \cdot e_2) = 40/10 = 4$. So $e_3 = t^2 - 6 - 4(t - 2) = (2, -1, -2, -1, 2)$, $r_{33} = \sqrt{14}$.
> 4. **Fit** $y = (2.0, 3.1, 4.4, 4.9, 5.1)$. In the orthonormal basis the least-squares coefficients are simply $c_k = q_k \cdot y$ ([[Least Squares]]): $c = (8.7207, 2.5298, -0.6949)$. Adding the quadratic column leaves $c_1$ and $c_2$ unchanged, whereas with the raw columns the slope moves from 0.8 (linear model) to 1.5429 (quadratic model), because $t$ and $t^2$ are correlated.
> 5. **Back to slopes.** $c_2 / r_{22} = 2.5298/3.1623 = 0.8$ is the slope of the linear fit, and $c_3/r_{33} = -0.6949/3.7417 = -0.1857$ is the $t^2$ coefficient of the quadratic fit: the last coefficient is the same in both bases.
>
> ```python
> y = [2.0, 3.1, 4.4, 4.9, 5.1]                         # invented log2 expression of one gene
> c = [dot(q, y) for q in Q]                            # coordinates of y in the orthonormal basis
> print("c =", [round(ci, 4) for ci in c])
> lin = np.linalg.lstsq(A[:, :2], y, rcond=None)[0]
> quad = np.linalg.lstsq(A, y, rcond=None)[0]
> print("raw basis, linear model:", lin.round(4), " quadratic model:", quad.round(4))
> print("orthogonal basis, linear model:", np.round(c[:2], 4), " quadratic model:", np.round(c, 4))
> ```
> ```text
> c = [8.7207, 2.5298, -0.6949]
> raw basis, linear model: [2.3 0.8]  quadratic model: [ 1.9286  1.5429 -0.1857]
> orthogonal basis, linear model: [8.7207 2.5298]  quadratic model: [ 8.7207  2.5298 -0.6949]
> ```
>
> The vectors $(-2, -1, 0, 1, 2)$ and $(2, -1, -2, -1, 2)$ are the orthogonal polynomial contrasts for 5 equally spaced points: each trend is tested on its own, whatever other trends are in the model.

## Limitations

> [!warning] Independence is required, and near-dependence is dangerous
> If $a_k$ lies in the span of earlier columns, $e_k = 0$ and the division fails (Exercise 4). If it lies *almost* in that span, $e_k$ is the small difference of large, nearly equal vectors, and rounding errors in it are rescaled by $1/r_{kk}$: the computed $q_k$ is no longer orthogonal to the others.

> [!warning] Classical Gram-Schmidt loses orthogonality
> In floating point, the computed $Q$ of CGS can be far from orthogonal when $A$ is ill conditioned; MGS is better but still degrades, and Householder triangularization keeps $Q$ orthogonal to machine precision.[^tb] Use Gram-Schmidt to understand and for small, well-conditioned problems; use a library QR otherwise (Advanced (L3)).

## Advanced (L3)

### Measuring the loss of orthogonality

Build $80 \times 20$ matrices with prescribed singular values from 1 down to $10^{-e}$ (so the condition number is $10^e$, [[Condition Number]]) and measure $\lVert Q^\top Q - I \rVert_F$ for each method. Continuing the code above:

```python
def cgs(A):
    m, n = A.shape
    Q, R = np.zeros((m, n)), np.zeros((n, n))
    for k in range(n):
        R[:k, k] = Q[:, :k].T @ A[:, k]               # all projections use the original column
        v = A[:, k] - Q[:, :k] @ R[:k, k]
        R[k, k] = np.linalg.norm(v)
        Q[:, k] = v / R[k, k]
    return Q, R

def mgs(A):
    Q = A.astype(float).copy()
    n = A.shape[1]
    R = np.zeros((n, n))
    for k in range(n):
        R[k, k] = np.linalg.norm(Q[:, k])
        Q[:, k] /= R[k, k]
        R[k, k + 1:] = Q[:, k] @ Q[:, k + 1:]         # remove q_k from all later columns now
        Q[:, k + 1:] -= np.outer(Q[:, k], R[k, k + 1:])
    return Q, R

rng = np.random.default_rng(0)
m, n = 80, 20
U, _ = np.linalg.qr(rng.standard_normal((m, n)))
V, _ = np.linalg.qr(rng.standard_normal((n, n)))
loss = lambda Q: np.linalg.norm(Q.T @ Q - np.eye(n))
print("cond(A)   CGS      MGS      CGS twice  Householder")
for e in (2, 5, 8, 11):
    A_ill = U @ np.diag(np.logspace(0, -e, n)) @ V.T  # singular values from 1 to 10^-e
    Qc = cgs(A_ill)[0]
    print(f"1e{e:<5d} {loss(Qc):.1e}  {loss(mgs(A_ill)[0]):.1e}  {loss(cgs(Qc)[0]):.1e}    "
          f"{loss(np.linalg.qr(A_ill)[0]):.1e}")
```

```text
cond(A)   CGS      MGS      CGS twice  Householder
1e2     1.1e-13  8.2e-15  1.2e-15    1.9e-15
1e5     3.5e-08  4.7e-12  1.3e-15    1.6e-15
1e8     2.2e-01  5.5e-09  1.2e-15    1.4e-15
1e11    5.3e+00  3.7e-06  9.1e-10    1.5e-15
```

In this experiment the CGS error grows roughly like $\kappa^2 \varepsilon_{\text{machine}}$ (at $\kappa = 10^8$ its "orthonormal" columns have dot products of order 0.1), the MGS error roughly like $\kappa\,\varepsilon_{\text{machine}}$, and Householder stays at rounding level whatever $\kappa$. Running CGS a second time on its own output (**reorthogonalization**) repairs the damage until the first pass has lost orthogonality completely, as at $\kappa = 10^{11}$.

### Why it still matters

- **Krylov methods.** Iterative solvers and eigensolvers for large sparse matrices (Arnoldi, Lanczos) build an orthonormal basis one vector at a time with Gram-Schmidt steps, so the loss of orthogonality measured above is a practical concern there ([[Numerical Linear Algebra]]).[^tb]
- **Functions.** With the inner product $\langle f, g \rangle = \int_{-1}^{1} f g$, Gram-Schmidt applied to $1, x, x^2, \dots$ gives orthogonal polynomials (the Legendre polynomials, up to scaling), the continuous version of the Worked example.[^strang][^axler]

## Variants and successors

- **Modified Gram-Schmidt**: same cost, much better orthogonality (above).
- **Householder QR**: reflections $H = I - 2vv^\top/(v^\top v)$ zero a whole column below the diagonal at once; the standard dense method, used by LAPACK ([[QR Decomposition]]).[^tb][^lapack]
- **Givens rotations**: zero one entry at a time; suited to sparse or structured matrices and to updating a factorization when a row is added.
- **Orthonormal bases from other factorizations**: the eigenvectors of a symmetric matrix ([[Spectral Theorem]]) and the singular vectors of any matrix ([[Singular Value Decomposition]]) are orthonormal bases chosen for their meaning, not just for orthogonality.

## Exercises

> [!question] Exercise 1 (L2)
> Apply Gram-Schmidt to $a_1 = (1, 1, 0)$ and $a_2 = (1, 0, 1)$. Give $Q$ and $R$ and check $a_2 = r_{12}q_1 + r_{22}q_2$.

> [!success]- Solution
> $r_{11} = \sqrt2$, $q_1 = (1, 1, 0)/\sqrt2$. $r_{12} = q_1 \cdot a_2 = 1/\sqrt2$, $e_2 = (1, 0, 1) - \tfrac12(1, 1, 0) = (\tfrac12, -\tfrac12, 1)$, $r_{22} = \sqrt{3/2} \approx 1.2247$, $q_2 = (1, -1, 2)/\sqrt6$. Check: $\tfrac{1}{\sqrt2}\cdot\tfrac{1}{\sqrt2}(1, 1, 0) + \sqrt{\tfrac32}\cdot\tfrac{1}{\sqrt6}(1, -1, 2) = (\tfrac12, \tfrac12, 0) + (\tfrac12, -\tfrac12, 1) = (1, 0, 1)$. The code agrees: `gram_schmidt([[1, 1, 0], [1, 0, 1]])` returns $q_1 = (0.7071, 0.7071, 0)$, $q_2 = (0.4082, -0.4082, 0.8165)$ and $R = \begin{pmatrix} 1.4142 & 0.7071 \\ 0 & 1.2247 \end{pmatrix}$.

> [!question] Exercise 2 (L2)
> Show that the rotation $\begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}$ and the reflection $H = I - 2uu^\top/(u^\top u)$ are orthogonal, and find their determinants. Check with $\theta = 30°$, $u = (1, 2)$, $x = (3, 4)$.

> [!success]- Solution
> Rotation: the columns $(\cos\theta, \sin\theta)$ and $(-\sin\theta, \cos\theta)$ have length 1 and dot product 0; $\det = \cos^2\theta + \sin^2\theta = 1$. Reflection: $H^\top = H$ and $H^2 = I - 4\frac{uu^\top}{u^\top u} + 4\frac{u(u^\top u)u^\top}{(u^\top u)^2} = I$, so $H^\top H = I$; $H$ fixes the line orthogonal to $u$ (eigenvalue 1) and sends $u$ to $-u$ (eigenvalue $-1$), so $\det H = -1$. Numerically:
> ```python
> theta = math.radians(30)
> rot = [[math.cos(theta), -math.sin(theta)], [math.sin(theta), math.cos(theta)]]
> u = [1.0, 2.0]                                        # reflect across the line orthogonal to u
> refl = [[(i == j) - 2 * u[i] * u[j] / dot(u, u) for j in range(2)] for i in range(2)]
> x = [3.0, 4.0]
> for name, M in (("rotation", rot), ("reflection", refl)):
>     cols_M = list(zip(*M))
>     Mx = [dot(row, x) for row in M]
>     det = M[0][0] * M[1][1] - M[0][1] * M[1][0]
>     print(name, "Q^T Q =", [[round(dot(a, b), 12) + 0.0 for b in cols_M] for a in cols_M],
>           "|Qx| =", round(math.sqrt(dot(Mx, Mx)), 12), "det =", round(det, 12))
> # rotation Q^T Q = [[1.0, 0.0], [0.0, 1.0]] |Qx| = 5.0 det = 1.0
> # reflection Q^T Q = [[1.0, 0.0], [0.0, 1.0]] |Qx| = 5.0 det = -1.0
> ```

> [!question] Exercise 3 (L2)
> Prove that if $Q$ has orthonormal columns, the projection onto its column space is $P = QQ^\top$, and that $P^2 = P$. Why can $QQ^\top \ne I$ when $Q$ is not square?

> [!success]- Solution
> The projection formula $P = A(A^\top A)^{-1}A^\top$ ([[Orthogonal Projection]]) with $A = Q$ and $Q^\top Q = I$ gives $P = QQ^\top$. Then $P^2 = Q(Q^\top Q)Q^\top = QQ^\top = P$. For $m > n$, $QQ^\top$ is an $m \times m$ matrix of rank $n < m$: it sends every vector orthogonal to the columns of $Q$ to 0, so it cannot be the identity. Only a square $Q$ has $QQ^\top = I$.

> [!question] Exercise 4 (L3, Python)
> Four samples, design columns intercept $(1, 1, 1, 1)$, treatment $(0, 0, 1, 1)$, batch $(0, 0, 1, 1)$: every treated sample was processed in batch 2. Run `gram_schmidt` on these columns, explain the result, and say what it means for the experiment.

> [!success]- Solution
> ```python
> try:
>     gram_schmidt([[1, 1, 1, 1], [0, 0, 1, 1], [0, 0, 1, 1]])   # intercept, treatment, batch = treatment
> except ValueError as err:
>     print(err)
> # vector 3 is (numerically) a combination of the previous ones
> ```
> After removing the components along $q_1$ and $q_2$, nothing of the batch column is left: $e_3 = 0$. The batch column lies in the span of the first two, so the design has rank 2, not 3 ([[Matrix Rank]]), and the batch and treatment effects cannot be separated by any method ([[Linear Independence]]). Rank-revealing QR algorithms detect exactly this, with a pivoted QR that moves dependent columns to the end ([[QR Decomposition#Advanced (L3)]]); the cure is a balanced design, not a better algorithm.

> [!question] Exercise 5 (L3)
> Explain, from the Advanced table, why CGS can return columns with dot products of order 0.1 while MGS on the same matrix returns columns orthogonal to about $10^{-9}$, although both perform the same number of operations.

> [!success]- Solution
> CGS computes every $r_{ik}$ of column $k$ from the original $a_k$. If $q_1, \dots, q_{k-1}$ are already slightly non-orthogonal, subtracting the projections computed from $a_k$ leaves components along the earlier directions that are never removed, and the small $r_{kk}$ of a nearly dependent column amplifies them. MGS computes $r_{ik}$ from the vector already cleared of $q_1, \dots, q_{i-1}$, so each subtraction also removes the component reintroduced by earlier rounding errors: errors are corrected as the loop goes, instead of accumulating. The arithmetic is the same; the order of operations decides how rounding errors propagate ([[Floating-Point Arithmetic]]).

## Mastery checklist

- [ ] 1 Recognized: I can state what Gram-Schmidt takes and returns, and the defining property $Q^\top Q = I$ of an orthogonal matrix.
- [ ] 2 Understood: I can run Gram-Schmidt by hand on three vectors, explain why each $e_k$ is orthogonal to the earlier $q_i$, why $R$ is triangular, and why orthogonal matrices preserve lengths and angles.
- [ ] 3 Practiced: I implemented classical and modified Gram-Schmidt, matched `np.linalg.qr` up to signs, and built orthogonal polynomial contrasts for a time course.
- [ ] 4 Applied: on a real design matrix (a time course or a dose series from expression data), I orthogonalized the trend columns, fitted each gene, and checked that adding a higher-order trend leaves the lower coefficients unchanged.
- [ ] 5 Explained: I can explain the loss of orthogonality of CGS, why MGS and reorthogonalization help, and why libraries use Householder reflections instead.

## References

[^strang]: [[Introduction to Linear Algebra (Strang)]], 6th ed. (2023), treatment of orthonormal bases, orthogonal matrices and Gram-Schmidt (including orthogonal functions).
[^1806]: [[MIT 18.06SC - Linear Algebra]], Unit II "Least Squares, Determinants and Eigenvalues".
[^axler]: [[Linear Algebra Done Right (Axler)]], 4th ed., inner product spaces (orthonormal bases, Gram-Schmidt procedure).
[^tb]: [[Numerical Linear Algebra (Trefethen)]], lectures on QR factorization (from lecture 7), Gram-Schmidt orthogonalization (classical and modified), Householder triangularization and its operation count, and iterative methods.
[^lapack]: [[LAPACK Users' Guide (Anderson)]], 3rd ed. (1999), orthogonal factorizations (`geqrf`).
