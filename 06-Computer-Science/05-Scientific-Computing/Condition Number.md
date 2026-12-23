---
aliases:
  - Conditioning
  - Ill-Conditioning
  - Ill-Conditioned Matrix
  - Matrix Condition Number
  - kappa
  - Conditionnement
tags:
  - type/concept
  - domain/computer-science
  - domain/mathematics
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Rounding Error]]"
  - "[[Numerical Stability]]"
  - "[[Vector Norm]]"
  - "[[Inverse Matrix]]"
  - "[[Derivative]]"
related:
  - "[[LU Decomposition]]"
  - "[[QR Decomposition]]"
  - "[[Least Squares]]"
  - "[[Singular Value Decomposition]]"
  - "[[Multicollinearity]]"
  - "[[Design Matrix]]"
  - "[[Linear Regression]]"
  - "[[Ridge Regression]]"
  - "[[Numerical Linear Algebra]]"
  - "[[Root Finding]]"
projects: []
sources:
  - "[[Numerical Linear Algebra (Trefethen)]]"
  - "[[Accuracy and Stability of Numerical Algorithms (Higham)]]"
  - "[[LAPACK Users' Guide (Anderson)]]"
---

# Condition Number

> [!abstract]
> The condition number $\kappa$ of a problem measures how much it amplifies relative changes in its data; for a linear system it is $\kappa(A) = \lVert A \rVert\,\lVert A^{-1} \rVert = \sigma_{\max}/\sigma_{\min}$, and a result computed by the best possible algorithm can still lose about $\log_{10}\kappa$ significant digits, because the sensitivity belongs to the question, not to the code.

## Definition

The **relative condition number** of a problem $f$ at data $x$ is the worst-case ratio of the relative change in the result to the relative change in the data, for infinitesimal changes:[^tb12]

$$\kappa(x) = \lim_{\delta \to 0}\ \sup_{\lVert \delta x \rVert \le \delta} \frac{\lVert f(x + \delta x) - f(x) \rVert / \lVert f(x) \rVert}{\lVert \delta x \rVert / \lVert x \rVert} = \frac{\lVert J(x) \rVert}{\lVert f(x) \rVert / \lVert x \rVert},$$

with $J$ the Jacobian when $f$ is differentiable (for a scalar function, $\kappa(x) = |x f'(x)/f(x)|$). For a nonsingular square matrix $A$, the **condition number of $A$** is $\kappa(A) = \lVert A \rVert\,\lVert A^{-1} \rVert$, which bounds the conditioning of solving $Ax = b$ and of multiplying by $A$; in the 2-norm it equals $\sigma_1/\sigma_m$, the ratio of the largest to the smallest singular value ($\kappa = \infty$ for a singular matrix).[^tb12] A problem is **well conditioned** if $\kappa$ is small (1, 10, 100) and **ill conditioned** if it is large; conditioning is a property of the problem, not of any algorithm or floating-point implementation.[^tb12]

> [!tip] In plain words
> Nudge the data by a tiny percentage and see by what percentage the result moves, in the worst direction. With a condition number of 100, an error of 0.01 % in the data can become about 1 % in the result.

## Why it matters

- **Collinear covariates.** A [[Design Matrix]] with two nearly identical quality-control covariates, or a batch almost confounded with the condition, is ill conditioned: its coefficients jump when one sample changes ([[Multicollinearity]], [[QR Decomposition]]).
- **Polynomial and spline bases.** Fitting a time course with raw powers $t, t^2, \dots, t^6$ of hours gives $\kappa \approx 4 \times 10^8$; the same curve in a centered or orthogonal basis has $\kappa$ between 1 and 100 (Core).
- **More genes than samples.** A $1000 \times 1000$ gene covariance estimated from 50 samples has rank 49: $\kappa = \infty$ in exact arithmetic, $3 \times 10^{19}$ in floating point (Advanced). Inverting it (Mahalanobis distances, linear discriminants, Gaussian graphical models) requires shrinkage ([[Ridge Regression]]).
- **Reading library output.** Forward error $\approx \kappa \times$ backward error ([[Numerical Stability]]): $\kappa$ tells you how many digits of a solver's answer to believe, and why a warning such as "ill-conditioned matrix" deserves attention.

## Core (L2)

### Scalar problems

| Problem $f(x)$ | $\kappa(x) = \lvert x f'(x)/f(x) \rvert$ | Ill conditioned when |
|---|---|---|
| $x - a$ (subtraction) | $\lvert x \rvert / \lvert x - a \rvert$ | $x \approx a$: cancellation ([[Rounding Error]]) |
| $\sqrt{x}$ | $1/2$ | never |
| $e^x$ | $\lvert x \rvert$ | $\lvert x \rvert$ large |
| $\ln x$ | $1/\lvert \ln x \rvert$ | $x \approx 1$ |
| $cx$, $x^k$ | $1$, $\lvert k \rvert$ | rarely |

Multiplication and square roots are harmless, subtraction of close numbers and logarithms near 1 are not. These are derivatives, so the table follows from [[Derivative]] rules.

### Matrices: nearly parallel lines

![[condition-number-nearly-parallel-lines.svg]]

Solving a $2 \times 2$ system is intersecting two lines. When the lines cross at a wide angle, an uncertainty of $\pm 0.1$ in the right-hand side moves the intersection by about 0.1; when they are nearly parallel, the same uncertainty lets it slide along the whole diagonal. Two covariates that are almost copies of each other give exactly this geometry (NumPy 2.5, SciPy 1.18):

```python
import warnings
from fractions import Fraction
import numpy as np
import scipy.linalg

np.set_printoptions(precision=4)
A = np.array([[1.0, 1.0],
              [1.0, 1.0001]])
x_true = np.array([1.0, 1.0])
b = A @ x_true
kappa = np.linalg.cond(A)
print(f"kappa(A) = {kappa:.4e}, sigma = {np.linalg.svd(A, compute_uv=False)}")
db = np.array([1e-6, -1e-6])                       # a tiny change in the data
x_pert = np.linalg.solve(A, b + db)
rel_in = np.linalg.norm(db) / np.linalg.norm(b)
rel_out = np.linalg.norm(x_pert - x_true) / np.linalg.norm(x_true)
print(f"input change {rel_in:.1e}, output change {rel_out:.1e}, amplification {rel_out / rel_in:.0f}, bound kappa = {kappa:.0f}")
print("perturbed solution:", x_pert)
```

```text
kappa(A) = 4.0002e+04, sigma = [2.0001e+00 4.9999e-05]
input change 5.0e-07, output change 2.0e-02, amplification 40002, bound kappa = 40002
perturbed solution: [1.02 0.98]
```

The bound $\lVert \delta x \rVert / \lVert x \rVert \le \kappa(A)\,\lVert \delta b \rVert / \lVert b \rVert$ is attained here because $\delta b$ points along the singular direction of $\sigma_2$. A change in the sixth decimal of the data changes the second decimal of the answer.

**Digits.** A backward stable solver has a relative backward error of order $u \approx 10^{-16}$, so its relative forward error is of order $\kappa u$:[^tb15] with $\kappa = 10^k$, expect to lose about $k$ of the 16 significant digits. With measured data, replace $u$ by the relative measurement error: a $\kappa$ of $4 \times 10^4$ turns 4-digit measurements into no reliable digits at all.

### No algorithm can rescue an ill-conditioned problem

Solve the perturbed system exactly, in rational arithmetic, with no rounding at all:

```python
def solve2_exact(A, b):
    (a, c), (d, e) = [[Fraction(v) for v in row] for row in A]
    f, g = (Fraction(v) for v in b)
    det = a * e - c * d
    return [(f * e - c * g) / det, (a * g - f * d) / det]
print("exact solution of perturbed data:", [float(v) for v in solve2_exact(A, b + db)])
```

```text
exact solution of perturbed data: [1.0200010000050184, 0.9799999999949818]
```

The exact answer to the perturbed question is just as far from $(1, 1)$ as the floating-point one: the 2 % change is the *problem's* response to its data. If $b$ comes from measurements, the data cannot distinguish $(1, 1)$ from $(1.02, 0.98)$, and no solver, precision or pivoting strategy changes that. What can help is a different question: better data, a reparameterization that asks only for well-determined quantities, or prior information (regularization).

### Reparameterize: the same curve in better coordinates

A sampling design every hour from 0 to 24 h (invented) and a degree-6 polynomial in four bases:

```python
t = np.arange(0.0, 25.0)                           # sampling times in hours (invented design)
deg = 6
X_raw = np.vander(t, deg + 1, increasing=True)
s = (t - 12.0) / 12.0
X_scaled = np.vander(s, deg + 1, increasing=True)
X_leg = np.polynomial.legendre.legvander(s, deg)
Q, _ = np.linalg.qr(X_raw)
for name, X in [("raw t^k", X_raw), ("scaled ((t-12)/12)^k", X_scaled), ("Legendre", X_leg), ("orthonormal Q", Q)]:
    print(f"{name:22s} cond(X) = {np.linalg.cond(X):9.2e}   cond(X^T X) = {np.linalg.cond(X.T @ X):9.2e}")
```

```text
raw t^k                cond(X) =  4.36e+08   cond(X^T X) =  1.90e+17
scaled ((t-12)/12)^k   cond(X) =  9.22e+01   cond(X^T X) =  8.50e+03
Legendre               cond(X) =  3.39e+00   cond(X^T X) =  1.15e+01
orthonormal Q          cond(X) =  1.00e+00   cond(X^T X) =  1.00e+00
```

All four span the same space of curves, so the fitted curve is the same problem in each; only the coefficients differ. Raw powers of hours range from 1 to $24^6 \approx 1.9 \times 10^8$ and look alike on $[0, 24]$; rescaling to $[-1, 1]$ fixes the units, and an orthogonal basis (Legendre polynomials, or $Q$ from [[QR Decomposition]]) removes the near-collinearity. Forming $X^\top X$ squares $\kappa$: $1.9 \times 10^{17}$ is beyond what double precision can resolve, which is why least squares is solved by QR, not by the normal equations ([[Inverse Matrix]], [[Least Squares]]). Coefficients versus fitted values, after a $10^{-6}$ change in the invented expression data:

```python
rng = np.random.default_rng(5)
y = np.sin(t / 24 * 2 * np.pi) + rng.normal(0, 0.05, t.size)       # invented expression values
y2 = y + rng.normal(0, 1e-6, t.size)                                # tiny change in the data
for name, X in [("raw", X_raw), ("Legendre", X_leg)]:
    c1, *_ = np.linalg.lstsq(X, y, rcond=None)
    c2, *_ = np.linalg.lstsq(X, y2, rcond=None)
    dc = np.linalg.norm(c2 - c1) / np.linalg.norm(c1)
    dfit = np.linalg.norm(X @ c2 - X @ c1) / np.linalg.norm(X @ c1)
    print(f"{name:9s} rel. change: coefficients {dc:.1e}, fitted curve {dfit:.1e}")
```

```text
raw       rel. change: coefficients 6.2e-06, fitted curve 8.1e-07
Legendre  rel. change: coefficients 6.5e-07, fitted curve 8.1e-07
```

The fitted curve responds identically; the raw coefficients are ten times more sensitive here, and up to $\kappa$ times in the worst direction. Conditioning depends on **what you ask for**: the curve is well determined, the individual raw coefficients are not.

## Advanced (L3)

**Estimating $\kappa$ in practice.** `np.linalg.cond` computes singular values, which costs as much as solving the problem several times. LAPACK instead estimates the reciprocal condition number cheaply from an existing factorization and uses it for error bounds;[^lapack] SciPy reports it when it is dangerously small:

```python
H = 1.0 / (np.arange(1, 13)[:, None] + np.arange(1, 13)[None, :] - 1)     # 12 x 12 Hilbert matrix
with warnings.catch_warnings(record=True) as w:
    warnings.simplefilter("always")
    scipy.linalg.solve(H, np.ones(12))
    print(type(w[0].message).__name__, ":", str(w[0].message)[:90])
```

```text
LinAlgWarning : An ill-conditioned matrix detected: slice 0 has rcond = 2.5608932612789403e-17.
```

$\text{rcond} \approx 1/\kappa$ below $u$ means the solution may have no correct digit. Treat this warning as an error in pipelines, not as noise.

**Least squares.** The sensitivity of least-squares coefficients involves $\kappa(A)$ when the fit is good and grows toward $\kappa(A)^2$ when the residual is large;[^tb18] the normal equations square $\kappa$ even when the residual is small, QR does not ([[QR Decomposition]]).

**Determinant is not conditioning.** $\det(0.1\,I_{50}) = 10^{-50}$, yet the matrix is a scaled identity with $\kappa = 1$; scaling the matrix changes the determinant and leaves $\kappa$ unchanged ($\kappa(cA) = \kappa(A)$).

```python
I50 = 0.1 * np.eye(50)
print("det(0.1 I_50) =", np.linalg.det(I50), " cond =", np.linalg.cond(I50))
expr = rng.normal(size=(50, 1000))                 # 50 samples x 1000 genes, invented
C = np.cov(expr, rowvar=False)
print("covariance", C.shape, "rank", np.linalg.matrix_rank(C), f"cond {np.linalg.cond(C):.1e}")
for lam in (1e-3, 1e-1, 1.0):                       # ridge / shrinkage: C + lambda I
    print(f"lambda={lam:g}: cond(C + lambda I) = {np.linalg.cond(C + lam * np.eye(1000)):.1f}")
print(f"largest eigenvalue of C: {np.linalg.eigvalsh(C)[-1]:.2f}")
```

```text
det(0.1 I_50) = 9.999999999999234e-51  cond = 1.0
covariance (1000, 1000) rank 49 cond 3.4e+19
lambda=0.001: cond(C + lambda I) = 29889.2
lambda=0.1: cond(C + lambda I) = 299.9
lambda=1: cond(C + lambda I) = 30.9
largest eigenvalue of C: 29.89
```

**Shrinkage makes a singular problem well posed.** A covariance matrix is symmetric positive semidefinite with eigenvalues $\lambda_1 \ge \dots \ge \lambda_p \ge 0$, and adding $\lambda I$ shifts them all: $\kappa_2(C + \lambda I) = (\lambda_1 + \lambda)/(\lambda_p + \lambda)$, here $(29.89 + \lambda)/\lambda$. Ridge regression does the same to $X^\top X$. It changes the question (it trades bias for stability), which is precisely what the previous section said is required ([[Ridge Regression]]).

**The statistical twin.** For $y = X\beta + \varepsilon$ with $\operatorname{Var}(\varepsilon) = \sigma^2 I$, $\hat\beta = (X^\top X)^{-1}X^\top y$ has covariance $(X^\top X)^{-1}X^\top(\sigma^2 I)X(X^\top X)^{-1} = \sigma^2 (X^\top X)^{-1}$. Small singular values of $X$ are large eigenvalues of $(X^\top X)^{-1}$: the directions in which rounding errors are amplified are the directions in which noise inflates standard errors ([[Linear Regression]], [[Multicollinearity]]). Ill-conditioning is not a numerical accident; it means the data carry little information about those combinations of parameters.

**Other problems.** The same reasoning applies beyond linear systems: a root of multiplicity two moves by about $\sqrt{\delta}$ under a perturbation $\delta$ of the coefficients ([[Root Finding]], and the quadratic of [[Rounding Error]]), and eigenvectors of matrices with nearly equal eigenvalues are sensitive in the same way ([[Eigenvalues and Eigenvectors]]); perturbation theory for these problems is developed in the references.[^higham]

## Mathematical representation

- **Relative condition number**: $\kappa(x) = \lVert J(x) \rVert\,\lVert x \rVert / \lVert f(x) \rVert$; scalar: $\kappa(x) = |x f'(x)/f(x)|$.[^tb12]
- **Matrix**: $\kappa(A) = \lVert A \rVert\,\lVert A^{-1} \rVert \ge 1$, with the operator norm of [[Vector Norm]]; $\kappa_2(A) = \sigma_1/\sigma_m$; $\kappa(cA) = \kappa(A)$; $\kappa_2(Q) = 1$ for orthogonal $Q$; $\kappa_2(A^\top A) = \kappa_2(A)^2$; $\kappa = \infty$ for singular $A$.[^tb12]
- **Perturbation of $Ax = b$**: if $A(x + \delta x) = b + \delta b$, then $\dfrac{\lVert \delta x \rVert}{\lVert x \rVert} \le \kappa(A)\dfrac{\lVert \delta b \rVert}{\lVert b \rVert}$ (from $\delta x = A^{-1}\delta b$ and $\lVert b \rVert \le \lVert A \rVert\,\lVert x \rVert$); for perturbations $\delta A$ of the matrix, to first order $\lVert \delta x \rVert / \lVert x \rVert \lesssim \kappa(A)\,\lVert \delta A \rVert / \lVert A \rVert$.[^higham]
- **Accuracy of a backward stable algorithm**: relative forward error $O(\kappa u)$, hence about $\log_{10}\kappa$ digits lost.[^tb15]
- **Shifted symmetric matrix**: for $C = C^\top \succeq 0$ with eigenvalues $\lambda_1 \ge \dots \ge \lambda_p$, $\kappa_2(C + \lambda I) = (\lambda_1 + \lambda)/(\lambda_p + \lambda)$.

## Computational representation

| Need | Function | Note |
|---|---|---|
| exact 2-norm $\kappa$ | `np.linalg.cond(A)` | SVD, $O(n^3)$; `np.linalg.cond(A, 1)` and other norms available |
| reciprocal estimate | `scipy.linalg.solve` warning, LAPACK `gecon` | cheap, from the LU factors[^lapack] |
| rank and near-dependence | `np.linalg.matrix_rank`, singular values from `np.linalg.svd` | look at the gap in the singular values |
| better coordinates | center and scale columns, `np.polynomial.legendre.legvander`, QR | for designs and polynomial fits |
| regularize | $C + \lambda I$, ridge, shrinkage estimators | changes the question deliberately |

## Worked example

> [!example] The $2 \times 2$ system by hand
> $A = \begin{pmatrix} 1 & 1 \\ 1 & 1.0001 \end{pmatrix}$, $b = (2, 2.0001)$, solution $x = (1, 1)$.
> 1. **Inverse**: $\det A = 1.0001 - 1 = 10^{-4}$, so $A^{-1} = 10^{4}\begin{pmatrix} 1.0001 & -1 \\ -1 & 1 \end{pmatrix}$.
> 2. **Condition number** (1-norm, maximum column sum): $\lVert A \rVert_1 = 2.0001$, $\lVert A^{-1} \rVert_1 = 10^4 \times 2.0001$, $\kappa_1 = 2.0001^2 \times 10^4 \approx 4.0 \times 10^4$, the same order as $\kappa_2 = 4.0002 \times 10^4$ computed above.
> 3. **Perturb the data**: $\delta b = (10^{-6}, -10^{-6})$; $\delta x = A^{-1}\delta b = 10^4 (1.0001 \times 10^{-6} + 10^{-6},\ -10^{-6} - 10^{-6}) = (0.020001, -0.02)$.
> 4. **Result**: $x + \delta x = (1.020001, 0.98)$, matching the exact rational computation. Relative input change $5 \times 10^{-7}$, relative output change $2 \times 10^{-2}$: amplification $4 \times 10^4 = \kappa$.
> 5. **Reading**: the sum $x_1 + x_2$ barely moved ($2.000001$); the difference $x_1 - x_2$ moved by 0.04. The data determine the sum of the two effects and almost nothing about their difference: exactly the situation of two collinear covariates.

## Common misconceptions

> [!warning] "A small determinant means an ill-conditioned matrix"
> $\det(0.1\,I_{50}) = 10^{-50}$ with $\kappa = 1$, and a matrix with determinant 1 can have $\kappa = 10^{12}$. The determinant scales with units; $\kappa$ does not.

> [!warning] "A better solver will fix it"
> The exact rational solution moved as much as the floating-point one. Stable algorithms guarantee an error of order $\kappa u$, not small errors; only changing the problem (data, parameterization, regularization) lowers $\kappa$ ([[Numerical Stability]]).

> [!warning] "Standardizing the columns removes ill-conditioning"
> It removes the part due to units and scales (raw hours to $[-1, 1]$ took $\kappa$ from $4 \times 10^8$ to 92), not genuine near-collinearity: two covariates that are almost copies stay almost copies after standardization (Exercise 3).

> [!warning] "$\kappa$ is a property of the matrix alone"
> It is a property of the question. With the same ill-conditioned design, fitted values were well determined and individual coefficients were not; for $Ax = b$, the bound $\kappa(A)$ is a worst case over right-hand sides.

## Exercises

> [!question] Exercise 1 (L2)
> Compute the condition number of $f(x) = \ln x$ at $x = 1.001$ and at $x = 1000$. How many digits can you expect in $\ln x$ if $x$ is known to 8 significant digits? If $x = 1 + d$ with $d = 0.001$ known exactly, what should you compute instead?

> [!success]- Solution
> $\kappa = 1/|\ln x|$: at $1.001$, $1/0.0009995 \approx 1000$; at $1000$, $1/6.91 \approx 0.14$. With 8 digits in $x$, $\ln 1.001$ has about $8 - 3 = 5$ reliable digits, $\ln 1000$ about 8 or more. If the data is really $d$, the problem $d \mapsto \ln(1 + d)$ has $\kappa = |d/((1 + d)\ln(1 + d))| \approx 1$: compute `math.log1p(d)`. Choosing the right data representation changes the conditioning ([[Rounding Error]]).

> [!question] Exercise 2 (L2)
> Give $\kappa_2$ of $D = \operatorname{diag}(1, 10^{-8})$ and of $10^{-8} I_2$. Which systems $Dx = b$ and $10^{-8}x = b$ are sensitive to relative errors in $b$?

> [!success]- Solution
> $\kappa_2(D) = 1/10^{-8} = 10^8$; $\kappa_2(10^{-8} I) = 1$. Solving with $10^{-8} I$ divides every component by the same number: relative errors are preserved. With $D$, a relative error of $\varepsilon$ in $\lVert b \rVert$ concentrated in $b_2$ is multiplied by $10^8$ relative to $\lVert x \rVert$ when $x$ is dominated by its first component. Note that $D$ is diagonal and trivially solved: per-component relative errors stay small; the norm-wise bound is a worst case. Rescaling the second unknown (column scaling) would make it well conditioned.

> [!question] Exercise 3 (L2, Python)
> Build a design with an intercept, an RNA integrity score and a second QC score that is almost a copy of it (invented, 40 samples). Compare $\kappa$ raw, after standardizing the covariates, and after reparameterizing them as (mean, difference). What does the last parameterization tell you about what the data can estimate?

> [!success]- Solution
> ```python
> rng = np.random.default_rng(8)
> n = 40
> rin = rng.uniform(6.0, 9.5, n)                       # invented RNA integrity scores
> qc2 = rin + rng.normal(0.0, 0.01, n)                 # a second score, almost a copy
> X = np.column_stack([np.ones(n), rin, qc2])
> Z = np.column_stack([np.ones(n), (rin - rin.mean()) / rin.std(), (qc2 - qc2.mean()) / qc2.std()])
> print(f"raw cond {np.linalg.cond(X):.2e}, standardized cond {np.linalg.cond(Z):.2e}")
> D = np.column_stack([np.ones(n), (rin + qc2) / 2, rin - qc2])   # reparameterize: mean and difference
> print(f"columns (mean, difference) cond {np.linalg.cond(D):.2e}, after scaling the difference {np.linalg.cond(D / np.abs(D).max(axis=0)):.2e}")
> ```
>
> ```text
> raw cond 1.47e+03, standardized cond 1.72e+02
> columns (mean, difference) cond 7.40e+02, after scaling the difference 1.78e+01
> ```
>
> Standardizing helps but leaves $\kappa = 172$ from the near-copy. Rewriting the two covariates as their mean and their difference, then scaling, gives $\kappa = 18$: numerically fine. But the difference column has a spread of about 0.01, so its coefficient has a huge standard error: the data say much about the common effect and almost nothing about the separate effects. Reparameterization exposes that; it cannot create information.

> [!question] Exercise 4 (L3)
> Using the SVD $X = U\Sigma V^\top$ of a full-rank $n \times p$ matrix, show that $\kappa_2(X^\top X) = \kappa_2(X)^2$, and explain the consequence for the raw polynomial design ($\kappa_2(X) = 4.4 \times 10^8$).

> [!success]- Solution
> $X^\top X = V\Sigma^\top U^\top U\Sigma V^\top = V\Sigma^2V^\top$, an eigendecomposition with eigenvalues $\sigma_i^2$, which are also its singular values. Hence $\kappa_2(X^\top X) = \sigma_1^2/\sigma_p^2 = \kappa_2(X)^2$. For the raw design, $(4.4 \times 10^8)^2 \approx 1.9 \times 10^{17}$, matching the printed value: above $1/u \approx 9 \times 10^{15}$, so solving the normal equations may return no correct digit, while QR on $X$ itself loses about 9 of 16 ([[QR Decomposition]]).

> [!question] Exercise 5 (L3, Python)
> For the rank-49 gene covariance $C$ above, find the smallest shrinkage $\lambda$ such that $\kappa_2(C + \lambda I) \le 100$, first from the formula, then numerically. What is the price of this choice?

> [!success]- Solution
> $\lambda_p = 0$ (rank deficiency), so $\kappa = (\lambda_1 + \lambda)/\lambda \le 100 \iff \lambda \ge \lambda_1/99$.
>
> ```python
> lam = np.linalg.eigvalsh(C)[-1] / 99
> print(f"lambda = {lam:.4f}, cond = {np.linalg.cond(C + lam * np.eye(1000)):.2f}")
> ```
>
> ```text
> lambda = 0.3019, cond = 100.00
> ```
>
> The price is bias: every variance is inflated by 0.30 (on a scale where the true gene variances of this invented data are 1), and correlations are shrunk toward 0. In practice the shrinkage intensity is chosen from the data (cross-validation or analytical shrinkage estimators) rather than from a target $\kappa$ ([[Ridge Regression]]).

## Mastery checklist

- [ ] 1 Recognized: I can define the condition number of a problem and of a matrix, and say what "ill conditioned" means.
- [ ] 2 Understood: I can explain why conditioning belongs to the problem, why forward error $\approx \kappa \times$ backward error, and why the determinant does not measure it.
- [ ] 3 Practiced: I can compute $\kappa$ of scalar functions and matrices, read LAPACK/SciPy rcond warnings, and lower $\kappa$ by rescaling or an orthogonal basis.
- [ ] 4 Applied: I check $\kappa$ of real design matrices (covariates, batches, polynomial or spline terms) before trusting fitted coefficients, and regularize covariance matrices from more genes than samples.
- [ ] 5 Explained: I can teach the link between numerical and statistical ill-conditioning ($\sigma^2(X^\top X)^{-1}$), why the normal equations square $\kappa$, and which reformulations help and which cannot.

## References

[^tb12]: [[Numerical Linear Algebra (Trefethen)]], lecture 12 "Conditioning and Condition Numbers": absolute and relative condition numbers, the condition number of a matrix $\kappa(A) = \lVert A \rVert\,\lVert A^{-1} \rVert$ and $\sigma_1/\sigma_m$ in the 2-norm, conditioning as a property of the problem.
[^tb15]: [[Numerical Linear Algebra (Trefethen)]], lecture 15 "More on Stability": the accuracy of a backward stable algorithm, relative error $O(\kappa(x)\,\varepsilon_{\text{machine}})$.
[^tb18]: [[Numerical Linear Algebra (Trefethen)]], lecture 18 "Conditioning of Least Squares Problems".
[^lapack]: [[LAPACK Users' Guide (Anderson)]], 3rd ed. (1999): condition estimation, error bounds and iterative refinement for computed solutions.
[^higham]: [[Accuracy and Stability of Numerical Algorithms (Higham)]], 2nd ed. (2002): perturbation theory for linear systems and other problems.
