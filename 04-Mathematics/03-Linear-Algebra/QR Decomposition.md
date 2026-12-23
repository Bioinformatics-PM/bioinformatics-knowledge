---
aliases:
  - QR Factorization
  - QR Factorisation
  - Householder QR
  - Thin QR
  - Reduced QR
  - Pivoted QR
  - Décomposition QR
  - Factorisation QR
tags:
  - type/concept
  - domain/mathematics
  - domain/computer-science
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Gram-Schmidt Process]]"
  - "[[Orthogonal Projection]]"
  - "[[Least Squares]]"
  - "[[LU Decomposition]]"
  - "[[Matrix Rank]]"
related:
  - "[[Linear Regression]]"
  - "[[Multiple Linear Regression]]"
  - "[[Design Matrix]]"
  - "[[Regression Diagnostics]]"
  - "[[Inverse Matrix]]"
  - "[[Linear Independence]]"
  - "[[Condition Number]]"
  - "[[Positive Definite Matrix]]"
  - "[[Eigenvalues and Eigenvectors]]"
  - "[[Singular Value Decomposition]]"
  - "[[Numerical Linear Algebra]]"
  - "[[Floating-Point Arithmetic]]"
projects: []
sources:
  - "[[Introduction to Linear Algebra (Strang)]]"
  - "[[MIT 18.06SC - Linear Algebra]]"
  - "[[Numerical Linear Algebra (Trefethen)]]"
  - "[[LAPACK Users' Guide (Anderson)]]"
  - "[[HarvardX PH525x - Data Analysis for the Life Sciences]]"
---

# QR Decomposition

> [!abstract]
> QR decomposition writes a matrix as an orthonormal part times a triangular part, $A = QR$. Least squares then reduces to one triangular solve, $R\hat x = Q^\top b$, without ever forming $A^\top A$: this is how regression software fits linear models accurately.

## Definition

Let $A \in \mathbb{R}^{m \times n}$ with $m \ge n$. A **(reduced, or thin) QR decomposition** is $A = QR$ with $Q \in \mathbb{R}^{m \times n}$ having orthonormal columns ($Q^\top Q = I_n$) and $R \in \mathbb{R}^{n \times n}$ upper triangular. The **full** QR decomposition completes $Q$ to an $m \times m$ orthogonal matrix and pads $R$ with $m - n$ zero rows. Every matrix has a QR decomposition; when the columns of $A$ are independent, $R$ is invertible and the reduced factorization with $r_{ii} > 0$ is unique.[^strang][^tb] The [[Gram-Schmidt Process]] computes it column by column; libraries compute it with Householder reflections.[^tb][^lapack]

## Why it matters

- **Fitting linear models.** In [[Multiple Linear Regression]], $\hat\beta$ minimizes $\lVert y - X\beta \rVert^2$ for a [[Design Matrix]] $X$. The textbook formula $(X^\top X)^{-1}X^\top y$ is not how it is computed: the Irizarry-Love course material on the mathematics behind R's `lm()` computes the coefficients from a QR decomposition of $X$, because solving the normal equations directly is not numerically stable, and obtains results identical to `lm`.[^ph525] LAPACK's least-squares driver `xGELS` likewise solves full-rank problems through a QR factorization of $A$.[^lapack]
- **Accuracy.** Forming $X^\top X$ squares the condition number ([[Inverse Matrix#Advanced (L3)]], [[Condition Number]]); QR works on $X$ itself and loses about half as many digits (Core).
- **Everything a fit reports.** Fitted values $QQ^\top y$, residuals, the leverages $h_{ii}$ of [[Regression Diagnostics]] (squared row norms of $Q$), and standard errors through $(X^\top X)^{-1} = R^{-1}R^{-\top}$ all come from the same two factors.
- **Genome-wide fits.** A differential expression analysis fits the same design to every gene: factor $X$ once, then all genes cost one matrix product and one triangular solve (Advanced).
- **Rank problems.** A design whose batch is confounded with the condition produces a zero (or tiny) diagonal entry of $R$; pivoted QR detects it ([[Linear Independence]]).
- **Eigenvalues.** The QR algorithm, the core of library eigensolvers, is a repeated QR decomposition ([[Eigenvalues and Eigenvectors]]).[^tb]

## Core (L2)

### From Gram-Schmidt to $A = QR$

Gram-Schmidt writes each column as $a_k = r_{1k}q_1 + \dots + r_{kk}q_k$ with $r_{ik} = q_i^\top a_k$ ([[Gram-Schmidt Process#Mathematical formulation]]). Collecting the columns: $A = QR$, with $R$ upper triangular because column $k$ only needs $q_1, \dots, q_k$. Since $Q^\top Q = I$, the coefficients are recovered as $R = Q^\top A$.

| | $Q$ | $R$ | $QQ^\top$ |
|---|---|---|---|
| Reduced (thin) | $m \times n$, orthonormal columns | $n \times n$, triangular | projection onto $C(A)$ |
| Full | $m \times m$, orthogonal | $m \times n$, zeros below row $n$ | $I_m$ |

### Least squares in one triangular solve

The least-squares solution satisfies the normal equations $A^\top A\hat x = A^\top b$ ([[Least Squares]]). Substitute $A = QR$: $R^\top Q^\top Q R \hat x = R^\top Q^\top b$, that is $R^\top R\hat x = R^\top Q^\top b$, and since $R^\top$ is invertible,

$$R\hat x = Q^\top b .$$

> [!tip] In plain words
> Take the dot product of $b$ with each column of $Q$, then solve from the bottom up. $R$ is a triangle, so the last line holds one unknown, the line above it two, and each answer feeds the next.

Compute $c = Q^\top b$ (the coordinates of the projection of $b$ in the orthonormal basis), then solve the triangular system by back substitution ([[LU Decomposition#Solving with the factors]]). The fitted vector is $A\hat x = QQ^\top b$, the [[Orthogonal Projection]] of $b$ onto the column space, and the residual sum of squares is $\lVert b \rVert^2 - \lVert c \rVert^2$ (Pythagoras).[^strang][^1806]

```mermaid
flowchart LR
    D["samples × variables<br/>(table)"] --> X["design matrix X<br/>(n × p)"]
    X --> F["X = QR<br/>Householder, once"]
    Y["response y"] --> C["c = Qᵀy"]
    F --> C
    C --> B["solve Rβ̂ = c<br/>(back substitution)"]
    F --> H["leverages h_ii = ‖row i of Q‖²"]
    B --> O["coefficients, fitted values Qc,<br/>residuals, SE from R⁻¹"]
    H --> O
```

### Why QR is more accurate than the normal equations

Orthogonal matrices preserve lengths, so $\lVert Ax \rVert = \lVert Rx \rVert$ for every $x$: $R$ stretches vectors exactly as $A$ does and $\kappa(R) = \kappa(A)$, whereas $\kappa(A^\top A) = \kappa(A)^2$. Two quality-control covariates that are almost equal (invented example: an RNA integrity score and a second score that differs from it by tiny noise) make $X$ ill conditioned. With exact data $y = X\beta$, any error in $\hat\beta$ is purely numerical:

```python
import numpy as np
from scipy.linalg import solve_triangular

for d in (1e-3, 1e-5, 1e-7):
    rng = np.random.default_rng(1)
    n = 40
    rin = rng.uniform(6, 10, n)                       # RNA integrity number (invented)
    qc = rin + d * rng.standard_normal(n)             # a second QC score almost equal to it
    X = np.column_stack([np.ones(n), rin, qc])
    beta = np.array([1.0, 0.5, -0.3])
    y = X @ beta
    Q, R = np.linalg.qr(X)
    ne = np.linalg.solve(X.T @ X, X.T @ y)
    qr = solve_triangular(R, Q.T @ y)
    err = lambda b: np.linalg.norm(b - beta) / np.linalg.norm(beta)
    print(f"{d:.0e} cond {np.linalg.cond(X):.1e} NE {err(ne):.1e} QR {err(qr):.1e} lstsq {err(np.linalg.lstsq(X, y, rcond=None)[0]):.1e}")
```

```text
1e-03 cond 2.3e+04 NE 1.0e-08 QR 2.9e-13 lstsq 1.5e-14
1e-05 cond 2.3e+06 NE 2.2e-04 QR 1.1e-11 lstsq 7.4e-12
1e-07 cond 2.3e+08 NE 5.5e-01 QR 5.3e-10 lstsq 1.3e-09
```

The normal-equation error tracks $\kappa^2\varepsilon_{\text{machine}}$ (at $\kappa \approx 2 \times 10^8$ the coefficients are wrong by 55 %), the QR error tracks $\kappa\,\varepsilon_{\text{machine}}$. `np.linalg.lstsq` uses yet another orthogonal method, based on the [[Singular Value Decomposition]] (its docstring decides the rank from the singular values of $X$; SciPy's `lstsq` defaults to the LAPACK driver `gelsd`, printed below), and is as accurate as QR. The statistical lesson is separate: with such collinear covariates the individual coefficients are not well determined by the data anyway ([[Linear Independence#Near-dependence: multicollinearity]]).

### Householder reflections: how libraries compute $Q$ and $R$

A **Householder reflection** $H = I - 2vv^\top$ ($\lVert v \rVert = 1$) is orthogonal and symmetric ([[Gram-Schmidt Process#Orthogonal matrices]]). Choosing $v$ along $x + \operatorname{sign}(x_1)\lVert x \rVert e_1$ maps a vector $x$ onto $-\operatorname{sign}(x_1)\lVert x \rVert e_1$, zeroing all its entries but the first. Applying $n$ reflections, each to the trailing part of the matrix, triangularizes $A$: $H_n \cdots H_1 A = R$, so $A = QR$ with $Q = H_1 \cdots H_n$.[^tb] LAPACK's `geqrf` stores $R$ in the upper triangle and the reflector vectors below it, and $Q$ is never formed unless asked for; $Q^\top b$ is applied reflector by reflector.[^lapack] Because each step multiplies by an exactly orthogonal matrix, Householder QR keeps $Q$ orthogonal to machine precision where Gram-Schmidt does not ([[Gram-Schmidt Process#Advanced (L3)]]). Cost: about $2mn^2 - \tfrac23 n^3$ flops, against about $mn^2 + \tfrac13 n^3$ for forming and solving the normal equations: for $m \gg n$, QR costs about twice as much, the price of accuracy.[^tb]

## Advanced (L3)

### Pivoting and rank deficiency

With **column pivoting**, the algorithm picks at each step the remaining column of largest norm: $AP = QR$ with $|r_{11}| \ge |r_{22}| \ge \dots$, and a dependent column shows up as a (numerically) zero trailing $r_{kk}$. This rank-revealing variant tells which coefficients a design cannot estimate. In the example below (continuing the code of Computational representation), the confounded design (batch identical to treatment) ends with $r_{33} = 0$; balancing batch across groups restores three nonzero pivots.

```python
import scipy.linalg

X_conf = np.array([[1, 0, 0], [1, 0, 0], [1, 1, 1], [1, 1, 1]], dtype=float)  # batch = treatment
Qp, Rp, perm = scipy.linalg.qr(X_conf, pivoting=True, mode="economic")
print(np.abs(np.diag(Rp)).round(12), perm)
X_bal = np.array([[1, 0, 0], [1, 0, 1], [1, 1, 0], [1, 1, 1]], dtype=float)   # balanced
print(np.abs(np.diag(scipy.linalg.qr(X_bal, pivoting=True, mode="economic")[1])).round(4))
```

```text
[2. 1. 0.] [0 1 2]
[2. 1. 1.]
```

### One factorization for 20,000 genes

Gene-wise models share the design matrix, so $Q$ and $R$ are computed once and the responses of all genes are processed as the columns of one matrix (simulated data):

```python
rng = np.random.default_rng(42)
n_genes = 20000
group = np.array([0, 0, 0, 1, 1, 1])
batch = np.array([0, 1, 0, 1, 0, 1])
X = np.column_stack([np.ones(6), group, batch])        # one design for every gene
B_true = rng.normal([8, 0, 0.3], [2, 1, 0.2], size=(n_genes, 3))
Y = B_true @ X.T + rng.normal(0, 0.25, size=(n_genes, 6))   # simulated log2 expression
Q, R = np.linalg.qr(X)
B_hat = solve_triangular(R, Q.T @ Y.T).T               # all genes in one triangular solve
resid = Y - B_hat @ X.T
s = np.sqrt((resid ** 2).sum(axis=1) / (6 - 3))
Rinv = solve_triangular(R, np.eye(3))
se_group = s * np.sqrt((Rinv @ Rinv.T)[1, 1])
print(B_hat.shape, np.allclose(B_hat[:3], [np.linalg.lstsq(X, Y[g], rcond=None)[0] for g in range(3)]))
print("leverages:", (Q ** 2).sum(axis=1).round(4), " SE factor:", round(np.sqrt((Rinv @ Rinv.T)[1, 1]), 4))
```

```text
(20000, 3) True
leverages: [0.4167 0.6667 0.4167 0.4167 0.6667 0.4167]  SE factor: 0.866
```

The leverages and the factor $\sqrt{[(X^\top X)^{-1}]_{22}}$ depend on the design only, so they are shared by every gene; only the residual standard deviation $s$ is gene-specific. Samples 2 and 5, the only ones whose batch differs from the majority of their group, carry the highest leverage.

### The QR algorithm for eigenvalues

Factor $A_k = Q_kR_k$, then multiply in the other order: $A_{k+1} = R_kQ_k = Q_k^\top A_k Q_k$. Each $A_{k+1}$ is similar to $A$ (same eigenvalues), and under suitable conditions the iterates approach an upper triangular matrix with the eigenvalues on its diagonal.[^tb] Production versions first reduce $A$ to Hessenberg (or, for symmetric $A$, tridiagonal) form and use shifts to accelerate convergence.[^tb]

```python
A = np.array([[2.0, 1.0, 0.0], [1.0, 3.0, 1.0], [0.0, 1.0, 4.0]])
Ak = A.copy()
for k in range(30):
    Qk, Rk = np.linalg.qr(Ak)
    Ak = Rk @ Qk                                   # similar to A: Rk Qk = Qk^T Ak Qk
print(np.diag(Ak).round(6), np.abs(np.tril(Ak, -1)).max().round(8))
print(np.linalg.eigvalsh(A)[::-1].round(6))
```

```text
[4.732051 3.       1.267949] 5.46e-06
[4.732051 3.       1.267949]
```

## Mathematical representation

- $A = QR$, $Q^\top Q = I_n$, $r_{ij} = 0$ for $i > j$. Then $A^\top A = R^\top R$: $R$ is the Cholesky factor of $A^\top A$, which is positive definite when the columns of $A$ are independent ([[Positive Definite Matrix]]). Uniqueness of that factor with a positive diagonal gives uniqueness of $R$, hence of $Q = AR^{-1}$.
- **Least squares**: $\hat x = R^{-1}Q^\top b$; residual $r = b - QQ^\top b$ with $Q^\top r = 0$; $\lVert r \rVert^2 = \lVert b \rVert^2 - \lVert Q^\top b \rVert^2$.
- **Regression quantities** for $y = X\beta + \varepsilon$, $\operatorname{Var}(\varepsilon) = \sigma^2 I$: hat matrix $H = QQ^\top$, leverage $h_{ii} = \sum_j q_{ij}^2$, $\operatorname{Var}(\hat\beta) = \sigma^2 (X^\top X)^{-1} = \sigma^2 R^{-1}R^{-\top}$.
- **Determinant**: for square $A$, $|\det A| = |\det Q|\,|\det R| = \prod_i |r_{ii}|$ ([[Determinant]]).
- **Conditioning**: $\lVert Ax \rVert_2 = \lVert Rx \rVert_2$, hence $\kappa_2(R) = \kappa_2(A)$ and $\kappa_2(A^\top A) = \kappa_2(A)^2$.

## Computational representation

A compact Householder QR, then the library calls. NumPy's `qr` names LAPACK `dgeqrf` in its docstring; SciPy's `lstsq` lists its LAPACK drivers (printed below).

```python
import numpy as np

def householder_qr(A):
    """Householder triangularization. Returns the reflector vectors and R (A = Q R, Q = H_1 ... H_n)."""
    R = np.array(A, dtype=float)
    m, n = R.shape
    vs = []
    for k in range(n):
        x = R[k:, k]
        v = x.copy()
        v[0] += np.copysign(np.linalg.norm(x), x[0])  # reflect x onto -sign(x_1) ||x|| e_1
        v /= np.linalg.norm(v)
        R[k:, k:] -= 2 * np.outer(v, v @ R[k:, k:])   # apply H_k = I - 2 v v^T to the trailing block
        vs.append(v)
    return vs, np.triu(R[:n])

def apply_qt(vs, b):
    """Compute Q^T b from the stored reflectors, without forming Q."""
    b = np.array(b, dtype=float)
    for k, v in enumerate(vs):
        b[k:] -= 2 * v * (v @ b[k:])
    return b

def back_substitution(R, c):
    x = np.zeros(len(c))
    for i in reversed(range(len(c))):
        x[i] = (c[i] - R[i, i + 1:] @ x[i + 1:]) / R[i, i]
    return x

def qr_lstsq(X, y):
    vs, R = householder_qr(X)
    return back_substitution(R, apply_qt(vs, y)[:X.shape[1]])

X = np.array([[1, 0], [1, 0], [1, 1], [1, 1]], dtype=float)   # intercept, treated
y = np.array([5.1, 4.9, 7.0, 7.4])                             # invented log2 expression
vs, R = householder_qr(X)
print(R.round(4))
print(qr_lstsq(X, y).round(4), np.linalg.lstsq(X, y, rcond=None)[0].round(4))
Q, R_np = np.linalg.qr(X)                                      # reduced QR from LAPACK
print(R_np.round(4))
print("leverages:", (Q ** 2).sum(axis=1).round(4))
print([s.strip() for s in np.linalg.qr.__doc__.splitlines() if "LAPACK" in s][:1])
import scipy.linalg
print([s.strip() for s in scipy.linalg.lstsq.__doc__.splitlines() if "gels" in s][:1])
```

```text
[[-2. -1.]
 [ 0.  1.]]
[5.  2.2] [5.  2.2]
[[-2. -1.]
 [ 0.  1.]]
leverages: [0.5 0.5 0.5 0.5]
['This is an interface to the LAPACK routines ``dgeqrf``, ``zgeqrf``,']
["Options are ``'gelsd'``, ``'gelsy'``, ``'gelss'``. Default"]
```

Householder chooses the sign that avoids cancellation, so $r_{11} = -2$ here; flipping the signs of a row of $R$ and of the matching column of $Q$ gives the factorization with a positive diagonal. Keep the factored form (`scipy.linalg.qr(..., mode="raw")` returns LAPACK's reflectors) when many right-hand sides will follow.

## Worked example

> [!example] A two-group comparison, as `lm` computes it (invented data)
> Two control samples (log2 expression 5.1, 4.9) and two treated samples (7.0, 7.4). Design: intercept and treatment indicator, $X = \begin{pmatrix} 1 & 1 & 1 & 1 \\ 0 & 0 & 1 & 1 \end{pmatrix}^{\!\top}$.
> 1. **Gram-Schmidt.** $r_{11} = \lVert \mathbf{1} \rVert = 2$, $q_1 = \tfrac12(1, 1, 1, 1)$. $r_{12} = q_1 \cdot (0, 0, 1, 1) = 1$, $e_2 = (0, 0, 1, 1) - q_1 = \tfrac12(-1, -1, 1, 1)$, $r_{22} = 1$, $q_2 = e_2$. So $R = \begin{pmatrix} 2 & 1 \\ 0 & 1 \end{pmatrix}$.
> 2. **Project.** $c = Q^\top y = \big(\tfrac{24.4}{2},\ \tfrac{-5.1 - 4.9 + 7.0 + 7.4}{2}\big) = (12.2, 2.2)$.
> 3. **Back-substitute** $R\hat\beta = c$: $\hat\beta_1 = 2.2$, $\hat\beta_0 = (12.2 - 2.2)/2 = 5.0$: the control mean and the treated-minus-control difference, as expected.
> 4. **Residuals** $y - Qc = (0.1, -0.1, -0.2, 0.2)$, $\mathrm{RSS} = 0.1$; check: $\lVert y \rVert^2 - \lVert c \rVert^2 = 153.78 - 153.68 = 0.1$.
> 5. **Standard errors.** $s^2 = 0.1/(4 - 2) = 0.05$, $R^{-1} = \begin{pmatrix} \tfrac12 & -\tfrac12 \\ 0 & 1 \end{pmatrix}$, $R^{-1}R^{-\top} = \begin{pmatrix} \tfrac12 & -\tfrac12 \\ -\tfrac12 & 1 \end{pmatrix}$, so $\mathrm{SE}(\hat\beta_1) = \sqrt{0.05 \times 1} = 0.2236$ and $t = 2.2/0.2236 = 9.84$ with 2 degrees of freedom ([[Multiple Linear Regression]]).
> 6. **Leverages** $h_{ii} = q_{1i}^2 + q_{2i}^2 = 0.5$ for every sample: a balanced design gives every sample equal influence.
>
> ```python
> Q, R = np.linalg.qr(np.array([[1, 0], [1, 0], [1, 1], [1, 1]], dtype=float))
> y = np.array([5.1, 4.9, 7.0, 7.4])
> c = Q.T @ y
> b = solve_triangular(R, c)
> res = y - Q @ c
> s2 = res @ res / (4 - 2)
> Rinv = solve_triangular(R, np.eye(2))
> se = np.sqrt(s2 * np.diag(Rinv @ Rinv.T))
> print(b.round(4), res.round(4), round(res @ res, 4), se.round(4), (b / se).round(2))
> # [5.  2.2] [ 0.1 -0.1 -0.2  0.2] 0.1 [0.1581 0.2236] [31.62  9.84]
> ```

## Common misconceptions

> [!warning] "QR and the normal equations give the same answer, so the choice does not matter"
> In exact arithmetic, yes. In floating point, the normal equations lose about twice as many digits as QR (Core); with nearly collinear covariates the difference is between a correct and a meaningless coefficient.

> [!warning] "QR fixes collinearity"
> QR computes accurately what the data determine. If two columns are exactly or nearly dependent, the individual coefficients are not (or barely) determined by the data, whatever the algorithm: a tiny $r_{kk}$ is a diagnosis, not a cure ([[Linear Independence]]).

> [!warning] "The $Q$ from my code and from NumPy should match"
> They agree up to the sign of each column (and the matching row of $R$). Compare $|Q|$, or normalize the signs so that $r_{ii} > 0$, before declaring a bug.

## Exercises

> [!question] Exercise 1 (L2)
> Compute by Gram-Schmidt the QR decomposition of $A = \begin{pmatrix} 3 & 0 \\ 4 & 5 \end{pmatrix}$ and check that $|\det A| = r_{11}r_{22}$.

> [!success]- Solution
> $r_{11} = 5$, $q_1 = (0.6, 0.8)$. $r_{12} = q_1 \cdot (0, 5) = 4$, $e_2 = (0, 5) - 4(0.6, 0.8) = (-2.4, 1.8)$, $r_{22} = 3$, $q_2 = (-0.8, 0.6)$. $R = \begin{pmatrix} 5 & 4 \\ 0 & 3 \end{pmatrix}$, and $\det A = 15 = 5 \times 3$. `np.linalg.qr` returns $Q = \begin{pmatrix} -0.6 & -0.8 \\ -0.8 & 0.6 \end{pmatrix}$, $R = \begin{pmatrix} -5 & -4 \\ 0 & 3 \end{pmatrix}$: the same factorization with the first column and row negated.

> [!question] Exercise 2 (L2)
> Fit $y = \beta_0 + \beta_1 t$ to the points $(0, 1)$, $(1, 2)$, $(2, 4)$ by QR, and check against the formulas of [[Linear Regression]].

> [!success]- Solution
> $X$ has columns $\mathbf{1}$ and $t = (0, 1, 2)$. $r_{11} = \sqrt3$, $q_1 = \mathbf{1}/\sqrt3$; $r_{12} = 3/\sqrt3 = \sqrt3$; $e_2 = t - \mathbf{1} = (-1, 0, 1)$, $r_{22} = \sqrt2$. $c = Q^\top y = (7/\sqrt3,\ 3/\sqrt2)$. Back substitution: $\hat\beta_1 = (3/\sqrt2)/\sqrt2 = 1.5$, $\hat\beta_0 = (7/\sqrt3 - \sqrt3 \times 1.5)/\sqrt3 = 7/3 - 1.5 = 0.833$. Check: $\bar t = 1$, $\bar y = 7/3$, slope $= \sum (t_i - \bar t)y_i / \sum (t_i - \bar t)^2 = 3/2$, intercept $\bar y - 1.5\,\bar t = 0.833$.

> [!question] Exercise 3 (L2)
> Show that the least-squares residual $r = b - QQ^\top b$ is orthogonal to every column of $A$, and derive $\lVert r \rVert^2 = \lVert b \rVert^2 - \lVert Q^\top b \rVert^2$.

> [!success]- Solution
> $Q^\top r = Q^\top b - Q^\top Q Q^\top b = 0$, and $A^\top r = R^\top Q^\top r = 0$. The vectors $QQ^\top b$ and $r$ are orthogonal and sum to $b$, so $\lVert b \rVert^2 = \lVert QQ^\top b \rVert^2 + \lVert r \rVert^2$, and $\lVert QQ^\top b \rVert = \lVert Q^\top b \rVert$ because $Q$ preserves lengths.

> [!question] Exercise 4 (L3)
> Prove that $\kappa_2(R) = \kappa_2(A)$ when $A = QR$ with $Q^\top Q = I$, and that $\kappa_2(A^\top A) = \kappa_2(A)^2$. Use the fact that $\kappa_2(M) = \max_{\lVert x \rVert = 1}\lVert Mx \rVert / \min_{\lVert x \rVert = 1}\lVert Mx \rVert$ for a matrix with independent columns.

> [!success]- Solution
> $\lVert Ax \rVert = \lVert QRx \rVert = \lVert Rx \rVert$ for every $x$, so the maximum and minimum stretches of $A$ and $R$ coincide, and so does their ratio. For $A^\top A = R^\top R$, symmetric positive definite, the stretch factors are its eigenvalues, and $x^\top A^\top A x = \lVert Ax \rVert^2$: the largest eigenvalue is $\max \lVert Ax \rVert^2$ and the smallest $\min \lVert Ax \rVert^2$, so the ratio is squared ([[Eigenvalues and Eigenvectors]]).

> [!question] Exercise 5 (L3, Python)
> In the 20,000-gene example, add a fourth column equal to `group + batch` to the design. Predict what the pivoted QR of the new design shows, then check it and explain which coefficients remain estimable.

> [!success]- Solution
> The new column is a combination of two existing ones, so the rank stays 3 and one pivot must vanish.
> ```python
> X4 = np.column_stack([np.ones(6), group, batch, group + batch])   # the 20,000-gene design plus one column
> print(np.abs(np.diag(scipy.linalg.qr(X4, pivoting=True, mode="economic")[1])).round(10))
> # [3.16227766 1.54919334 0.70710678 0.        ]
> ```
> Pivoting took the column of largest norm first (the new one, norm $\sqrt{10}$) and left a zero last pivot: the four coefficients cannot all be determined, because adding $\delta$ to the group and batch coefficients and subtracting $\delta$ from the new one leaves every fitted value unchanged. The fitted values, residuals and any contrast orthogonal to that null direction are still estimable ([[Linear Independence#What can still be estimated]]).

## Mastery checklist

- [ ] 1 Recognized: I can state $A = QR$, the shapes of the reduced and full factors, and why $R$ is triangular.
- [ ] 2 Understood: I can derive $R\hat x = Q^\top b$ from the normal equations and explain why QR is more accurate than forming $X^\top X$.
- [ ] 3 Practiced: I implemented Householder QR and least squares by back substitution, matched NumPy up to signs, and computed residuals, leverages and standard errors from $Q$ and $R$.
- [ ] 4 Applied: I fitted one design matrix to every gene of a real expression matrix with a single factorization, and used pivoted QR to check the design for confounding before fitting.
- [ ] 5 Explained: I can explain conditioning ($\kappa(A^\top A) = \kappa(A)^2$), why libraries use Householder reflections and pivoting, and how the QR algorithm computes eigenvalues.

## References

[^strang]: [[Introduction to Linear Algebra (Strang)]], 6th ed. (2023), treatment of orthogonal matrices, $A = QR$ and least squares.
[^1806]: [[MIT 18.06SC - Linear Algebra]], Unit II "Least Squares, Determinants and Eigenvalues" (projections, least squares, Gram-Schmidt and $A = QR$).
[^tb]: [[Numerical Linear Algebra (Trefethen)]], lectures 7 and 11 (QR factorization; least squares problems) and the related lectures on Householder triangularization, conditioning and stability, and the QR algorithm for eigenvalues.
[^lapack]: [[LAPACK Users' Guide (Anderson)]], 3rd ed. (1999), orthogonal factorizations (`geqrf`) and the least-squares driver `xGELS`, which, per the LAPACK reference documentation, solves full-rank overdetermined systems using a QR factorization of $A$.
[^ph525]: [[HarvardX PH525x - Data Analysis for the Life Sciences]], companion book *Data Analysis for the Life Sciences* (Irizarry, Love), section "The QR Factorization (Advanced)" in the part on the mathematics behind `lm()`.
