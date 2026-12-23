---
aliases:
  - Least-Squares Method
  - Method of Least Squares
  - Linear Least Squares
  - Normal Equations
  - Overdetermined System
  - Weighted Least Squares
  - Moindres carrés
tags:
  - type/concept
  - domain/mathematics
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[System of Linear Equations]]"
  - "[[Vector Norm]]"
  - "[[Inverse Matrix]]"
  - "[[Matrix Rank]]"
  - "[[Orthogonal Projection]]"
related:
  - "[[Linear Regression]]"
  - "[[Multiple Linear Regression]]"
  - "[[Design Matrix]]"
  - "[[Fundamental Theorem of Linear Algebra]]"
  - "[[QR Decomposition]]"
  - "[[Singular Value Decomposition]]"
  - "[[Condition Number]]"
  - "[[Ridge Regression]]"
  - "[[Regularization]]"
  - "[[Quantitative Polymerase Chain Reaction]]"
  - "[[Exponential Growth]]"
  - "[[Cell-Type Deconvolution]]"
  - "[[Gradient Descent]]"
projects: []
sources:
  - "[[Introduction to Linear Algebra (Strang)]]"
  - "[[MIT 18.06SC - Linear Algebra]]"
  - "[[Numerical Linear Algebra (Trefethen)]]"
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Bustin 2009 - The MIQE Guidelines]]"
---

# Least Squares

> [!abstract]
> When $Ax = b$ has more equations than unknowns and no exact solution, least squares chooses the $\hat x$ that makes $\lVert Ax - b \rVert^2$ as small as possible. It solves the normal equations $A^\top A\hat x = A^\top b$, and geometrically $A\hat x$ is the orthogonal projection of $b$ onto the column space of $A$: every calibration curve and every linear model is fitted this way.

## Definition

Let $A \in \mathbb{R}^{m \times n}$ and $b \in \mathbb{R}^m$, typically with $m > n$ (an **overdetermined** system). A **least-squares solution** $\hat x$ minimizes the squared length of the residual:[^strang][^1806]

$$\hat x = \arg\min_{x \in \mathbb{R}^n} \lVert Ax - b \rVert^2 = \arg\min_x \sum_{i=1}^m \big(b_i - (Ax)_i\big)^2.$$

> [!tip] In plain words
> For each candidate $x$, compare the prediction $Ax$ with the measured $b$, square each gap and add up. The words "arg min" mean "the $x$ that makes this total smallest". Squaring makes big gaps weigh more: a gap of 3 counts 9.

It satisfies the **normal equations** $A^\top A\,\hat x = A^\top b$. They have a unique solution, $\hat x = (A^\top A)^{-1}A^\top b$, exactly when the columns of $A$ are independent; then $p = A\hat x$ is the projection of $b$ onto $C(A)$ and the residual $e = b - A\hat x$ lies in $N(A^\top)$.[^strang] Least squares is the linear-algebra half of [[Linear Regression]]; this note covers the solution and its geometry, the regression notes cover the noise model, tests and intervals.

## Why it matters

- **Every linear model.** Simple and multiple regression, ANOVA-type designs and per-gene linear models of expression data are least-squares problems with a [[Design Matrix]] as $A$ ([[Multiple Linear Regression]]).
- **Calibration curves.** A qPCR standard curve fits the quantification cycle against $\log_{10}$ of known template amounts; the MIQE guidelines ask for its slope, intercept, efficiency computed from the slope and $r^2$, all outputs of a least-squares fit.[^miqe] ([[Quantitative Polymerase Chain Reaction]], Worked example)
- **Deconvolution and mixing problems.** A bulk expression profile measured on many genes, modeled as a combination of a few cell-type signatures, is an overdetermined system $Sw \approx b$; its simplest estimate is least squares, which needs a full-rank $S$ ([[Matrix Rank#Worked example]], [[Cell-Type Deconvolution]]).
- **How the computation is done matters.** Solving the normal equations squares the condition number of $A$, while orthogonal factorizations work on $A$ itself; on ill-conditioned designs the two answers can differ in their leading digits (Advanced).[^trefethen]

## Core (L2)

### No exact solution, a best one

With more equations than unknowns, $b$ is generally not in the column space $C(A)$, which has dimension at most $n < m$, so $Ax = b$ has no solution ([[Matrix Rank#Rank and solvability]]). The **residual** $e = b - Ax$ cannot be made zero; least squares makes its squared length minimal. Squaring makes the problem smooth and its solution linear in $b$.

### Two derivations of the normal equations

1. **Geometry.** $Ax$ ranges over $C(A)$. The closest point of $C(A)$ to $b$ is the orthogonal projection $p$, characterized by $e = b - p \perp C(A)$, that is, $A^\top e = 0$ ([[Orthogonal Projection]]):
$$A^\top(b - A\hat x) = 0 \iff A^\top A\,\hat x = A^\top b.$$
   > [!tip] In plain words
   > The shortest way from a point to a flat surface meets it at right angles. The first equation says exactly this: the gap $b - A\hat x$ has a zero dot product with each column of $A$. The second is the same condition, rearranged to be solved.
2. **Calculus.** $f(x) = \lVert Ax - b \rVert^2 = x^\top A^\top A x - 2b^\top A x + b^\top b$ has gradient $2A^\top A x - 2A^\top b$; setting it to zero gives the same equations. Since $A^\top A$ is positive semidefinite, $f$ is convex and every solution of the normal equations is a global minimum.

The normal equations are square ($n \times n$) and always solvable; $A^\top A$ is invertible exactly when $A$ has full column rank ([[Matrix Rank]], Exercise 5 there).

### Fitting a straight line

To fit $b \approx C + Dt$ to points $(t_i, b_i)$, $i = 1, \dots, m$, the unknowns are $x = (C, D)$ and $A$ has a column of ones and a column of $t_i$:

$$A = \begin{pmatrix} 1 & t_1 \\ \vdots & \vdots \\ 1 & t_m \end{pmatrix}, \qquad A^\top A = \begin{pmatrix} m & \sum t_i \\ \sum t_i & \sum t_i^2 \end{pmatrix}, \qquad A^\top b = \begin{pmatrix} \sum b_i \\ \sum t_i b_i \end{pmatrix}.$$

> [!tip] In plain words
> Each data point gives one row of $A$: a 1 for the height $C$ and its time for the slope $D$. Five totals are then enough to find the best line: the number of points and the sums of $t$, $t^2$, $b$ and $t \times b$.

For the points $(0, 6)$, $(1, 0)$, $(2, 0)$: $\begin{pmatrix} 3 & 3 \\ 3 & 5 \end{pmatrix}\begin{pmatrix} C \\ D \end{pmatrix} = \begin{pmatrix} 6 \\ 0 \end{pmatrix}$, so $C = 5$, $D = -3$.

![[least-squares-line-residuals.svg]]

The residual $e = (1, -2, 1)$ is orthogonal to both columns of $A$: it sums to zero (ones column) and $\sum t_i e_i = 0$ ($t$ column). Those two facts are the normal equations. The determinant of $A^\top A$, $m\sum t_i^2 - (\sum t_i)^2$, vanishes exactly when all $t_i$ are equal: a line cannot be fitted through points at a single $t$ (Exercise 3).

### What least squares minimizes, and what it does not

- It minimizes **vertical** distances, the errors in $b$, not perpendicular distances to the line: regressing $t$ on $b$ gives a different line ([[Linear Regression#Advanced (L3)]]).
- Squared errors weight large residuals heavily: one gross outlier can pull the fit ([[Regression Diagnostics]]).
- It gives a point estimate. Standard errors, tests and prediction intervals come from a model of the noise ([[Linear Regression]], [[Multiple Linear Regression]]).

## Advanced (L3)

### How software solves it

Three routes give the same $\hat x$ in exact arithmetic and different accuracies in floating point.[^trefethen]

| Route | Computation | Accuracy |
|---|---|---|
| Normal equations | form $A^\top A$, solve (Cholesky) | condition number squared: $\kappa(A^\top A) = \kappa(A)^2$ ([[Inverse Matrix#Advanced (L3)]]) |
| QR | $A = QR$, solve $R\hat x = Q^\top b$ | works with $\kappa(A)$; the standard choice ([[QR Decomposition]]) |
| SVD | $\hat x = V\Sigma^+U^\top b$ | also handles rank deficiency; most expensive ([[Singular Value Decomposition]]) |

A polynomial fit of degree 9 on 30 points of $[0, 1]$, with exact data whose true coefficients are all 1, shows the difference: $\kappa(A) \approx 3.5 \times 10^6$, $\kappa(A^\top A) \approx 1.2 \times 10^{13}$, and the normal equations lose about seven more digits than `np.linalg.lstsq`, which works on $A$ directly (Computational representation). [[Gradient Descent]] on $f(x)$ is a fourth route, used when $A$ is too large to factor.

### Rank-deficient problems

If $\operatorname{rank} A = r < n$, the normal equations have infinitely many solutions $\hat x + N(A)$, all with the same fitted values $A\hat x$ ([[Design Matrix]]). Exactly one of them lies in the row space $C(A^\top)$: the **minimum-norm** solution $x^+ = A^+ b$, given by the pseudoinverse ([[Fundamental Theorem of Linear Algebra#Minimum-norm solutions]]).[^strang] With a duplicated design column, the solution returned in the code below splits the effect equally between the two copies, $(1.05, 1.025, 1.025)$; adding any multiple of the null vector $(0, 1, -1)$ changes nothing in the fit and only lengthens $x$.

### Weighted least squares

When observations have different variances $\sigma_i^2$, weight each squared residual by $w_i = 1/\sigma_i^2$: minimize $(b - Ax)^\top W (b - Ax)$ with $W = \operatorname{diag}(w_i)$, which gives $A^\top W A\,\hat x = A^\top W b$. Under independent normal errors this is the maximum-likelihood estimate: the log-likelihood is $-\frac12\sum_i (b_i - (Ax)_i)^2/\sigma_i^2$ plus a constant. Computationally it is ordinary least squares on rows scaled by $\sqrt{w_i}$ (Exercise 4).

### Regularized least squares

Adding a penalty $\lambda\lVert x \rVert^2$ ($\lambda > 0$) gives **ridge** least squares, $(A^\top A + \lambda I)\hat x = A^\top b$. The matrix $A^\top A + \lambda I$ is always invertible, so the solution is unique even for rank-deficient or nearly collinear designs, at the price of shrinking the coefficients toward zero ([[Ridge Regression]], [[Regularization]]).[^isl] It is ordinary least squares on the augmented system $\begin{pmatrix} A \\ \sqrt\lambda\, I \end{pmatrix} x \approx \begin{pmatrix} b \\ 0 \end{pmatrix}$, and as $\lambda \to 0$ it tends to the minimum-norm solution (Exercise 5). In regression the intercept is not penalized and predictors are usually standardized first, since the penalty depends on their scale.[^isl]

### Linearized fits

Nonlinear models are often fitted after a transformation that makes them linear: $N = N_0(1 + E)^c$ becomes a line in $\log N$ ([[Exponential Growth]]). Least squares on the transformed scale minimizes errors on that scale: on a log scale, relative errors rather than absolute ones. That is a modeling choice, appropriate when the noise is multiplicative, not a neutral convenience.

## Mathematical representation

For $A \in \mathbb{R}^{m \times n}$, $b \in \mathbb{R}^m$:

- **Problem**: $\min_x \lVert Ax - b \rVert^2$. **Normal equations**: $A^\top A\hat x = A^\top b$.
- **Full column rank**: $\hat x = (A^\top A)^{-1}A^\top b$, $p = A\hat x = Pb$ with $P = A(A^\top A)^{-1}A^\top$, $e = (I - P)b \in N(A^\top)$.
- **Optimality**: for every $x$, $\lVert Ax - b \rVert^2 = \lVert A(x - \hat x) \rVert^2 + \lVert A\hat x - b \rVert^2$ (Exercise 6).
- **Line fit**: $\hat D = \dfrac{m\sum t_ib_i - \sum t_i\sum b_i}{m\sum t_i^2 - (\sum t_i)^2}$, $\hat C = \bar b - \hat D\,\bar t$.
- **General rank**: solutions $\hat x + N(A)$; minimum-norm solution $x^+ = A^+b \in C(A^\top)$.
- **Weighted**: $A^\top WA\hat x = A^\top Wb$. **Ridge**: $(A^\top A + \lambda I)\hat x = A^\top b$.

## Computational representation

An exact line fit from the $2 \times 2$ normal equations, then the qPCR curve with NumPy, a rank-deficient design and the conditioning comparison.

```python
from fractions import Fraction

def fit_line(t, b):
    """Exact least-squares line b ~ C + D t from the 2 x 2 normal equations."""
    m, St, Stt = len(t), sum(t), sum(ti * ti for ti in t)
    Sb, Stb = sum(b), sum(ti * bi for ti, bi in zip(t, b))
    det = m * Stt - St * St                    # zero iff all t are equal
    C = Fraction(Stt * Sb - St * Stb, det)
    D = Fraction(m * Stb - St * Sb, det)
    e = [bi - (C + D * ti) for ti, bi in zip(t, b)]
    return C, D, e

C, D, e = fit_line([0, 1, 2], [6, 0, 0])
print(C, D, [str(x) for x in e], sum(e), sum(ti * ei for ti, ei in zip([0, 1, 2], e)))

import numpy as np

x = np.array([6.0, 5, 4, 3, 2, 1])                       # log10 copies (invented dilution series)
ct = np.array([15.99, 19.30, 22.86, 26.25, 29.77, 33.12])
A = np.column_stack([np.ones_like(x), x])
AtA, Atb = A.T @ A, A.T @ ct
print(AtA, Atb.round(2))
coef = np.linalg.solve(AtA, Atb)                         # normal equations
coef2, rss, rank, sv = np.linalg.lstsq(A, ct, rcond=None)
res = ct - A @ coef
print(coef.round(3), np.allclose(coef, coef2), rank, rss.round(4))
print(res.round(3), (A.T @ res).round(10) + 0.0)
print(round(10 ** (-1 / coef[1]) - 1, 3))

Ad = np.column_stack([np.ones(4), [1.0, 1, 0, 0], [1.0, 1, 0, 0]])   # duplicated column
yd = np.array([3.0, 3.2, 1.0, 1.1])
xd = np.linalg.lstsq(Ad, yd, rcond=None)[0]
null = np.array([0.0, 1.0, -1.0])                        # Ad @ null = 0
x_other = xd + 2.5 * null
print(xd.round(4), round(xd @ null, 12) + 0.0, np.allclose(Ad @ xd, Ad @ x_other))
print(np.linalg.norm(xd).round(4), np.linalg.norm(x_other).round(4))

t = np.linspace(0, 1, 30)
V = np.vander(t, 10, increasing=True)                    # columns 1, t, ..., t^9
true = np.ones(10)
bt = V @ true                                            # exact data, known answer
x_ne = np.linalg.solve(V.T @ V, V.T @ bt)
x_qr = np.linalg.lstsq(V, bt, rcond=None)[0]
print(f"{np.linalg.cond(V):.1e} {np.linalg.cond(V.T @ V):.1e}")
print(f"{np.max(np.abs(x_ne - true)):.1e} {np.max(np.abs(x_qr - true)):.1e}")
```

```text
5 -3 ['1', '-2', '1'] 0 0
[[ 6. 21.]
 [21. 91.]] [147.29 455.29]
[36.593 -3.441] True 2 [0.0154]
[ 0.045 -0.086  0.032 -0.019  0.06  -0.032] [0. 0.]
0.952
[1.05  1.025 1.025] 0.0 True
1.7899 3.9628
3.5e+06 1.2e+13
9.3e-04 3.9e-11
```

`lstsq` returns the solution, the residual sum of squares, the rank and the singular values of $A$. On the polynomial fit the normal equations recover the coefficients to about $10^{-3}$, `lstsq` to about $10^{-11}$.

## Worked example

> [!example] A qPCR standard curve as a least-squares problem (invented data)
> The tenfold dilution series of [[Linear Regression#Worked example]]: $\log_{10}$ copies $x = 6, 5, 4, 3, 2, 1$ and $C_q$ values $b = 15.99, 19.30, 22.86, 26.25, 29.77, 33.12$. Model $b \approx C + Dx$.
> 1. **Normal equations.** $\sum x_i = 21$, $\sum x_i^2 = 91$, $\sum b_i = 147.29$, $\sum x_ib_i = 455.29$:
> $$\begin{pmatrix} 6 & 21 \\ 21 & 91 \end{pmatrix}\begin{pmatrix} C \\ D \end{pmatrix} = \begin{pmatrix} 147.29 \\ 455.29 \end{pmatrix}.$$
> 2. **Solve.** $\det = 6 \cdot 91 - 21^2 = 105$. $D = (6 \cdot 455.29 - 21 \cdot 147.29)/105 = -361.35/105 = -3.441$ cycles per tenfold dilution; $C = (91 \cdot 147.29 - 21 \cdot 455.29)/105 = 3842.30/105 = 36.593$.
> 3. **Check the geometry.** Residuals $0.045, -0.086, 0.032, -0.019, 0.060, -0.032$: they sum to 0 and $\sum x_ie_i = 0$, so $A^\top e = 0$. The residual sum of squares is $0.0154$.
> 4. **Use the slope.** Efficiency $E = 10^{-1/D} - 1 = 0.952$ ([[Exponential Growth#Deeper (L2)]]), one of the calibration outputs MIQE asks to report.[^miqe]
> 5. **Hand over to statistics.** Whether 0.952 differs from perfect doubling, and how precisely an unknown sample is quantified, needs the noise model: residual standard error with $6 - 2 = 4$ degrees of freedom, standard error of the slope ([[Linear Regression]]). Least squares gives the line, statistics gives its uncertainty.

## Common misconceptions

> [!warning] "Least squares solves $Ax = b$"
> It solves $A\hat x = p$, where $p$ is the projection of $b$ onto $C(A)$. The original system usually has no solution; $\lVert e \rVert > 0$ is the normal situation, not a failure.

> [!warning] "Compute `inv(A.T @ A) @ A.T @ b`"
> It is the formula, not the algorithm. Forming $A^\top A$ squares the condition number and the inverse adds work and error; use a QR- or SVD-based solver (`np.linalg.lstsq`), especially for polynomial or nearly collinear designs.

> [!warning] "Fitting on a log scale and fitting the curve are the same thing"
> Both give a curve, but they minimize different errors (relative versus absolute) and weight the points differently. Choose the scale on which the noise is roughly constant.

> [!warning] "If the fit runs, the coefficients are determined"
> With a rank-deficient $A$, solvers still return a vector (often the minimum-norm one). Fitted values are determined; individual coefficients are not ([[Matrix Rank]]).

## Exercises

> [!question] Exercise 1 (L2)
> Fit $b \approx C + Dt$ to $(-1, 1)$, $(1, 1)$, $(2, 3)$ by the normal equations. Give the residual vector and check $A^\top e = 0$.

> [!success]- Solution
> $A^\top A = \begin{pmatrix} 3 & 2 \\ 2 & 6 \end{pmatrix}$, $A^\top b = (5, 6)$, determinant 14: $C = (6 \cdot 5 - 2 \cdot 6)/14 = 9/7$, $D = (3 \cdot 6 - 2 \cdot 5)/14 = 4/7$. Fitted values $5/7, 13/7, 17/7$; $e = (2/7, -6/7, 4/7)$. Checks: $2 - 6 + 4 = 0$ and $-2 - 6 + 8 = 0$ (in sevenths). `fit_line([-1, 1, 2], [1, 1, 3])` returns `9/7 4/7 ['2/7', '-6/7', '4/7']`.

> [!question] Exercise 2 (L2)
> Fit a constant $b \approx C$ to measurements $b_1, \dots, b_m$. What is $\hat C$? What is it with weights $w_i$?

> [!success]- Solution
> $A = \mathbf{1}$, so $A^\top A = m$, $A^\top b = \sum b_i$ and $\hat C = \bar b$: the mean is the least-squares constant, the projection onto $\mathbf{1}$ ([[Orthogonal Projection]]). Weighted: $\hat C = \sum w_ib_i / \sum w_i$, the weighted mean, as used to combine replicate measurements of unequal precision.

> [!question] Exercise 3 (L2)
> A student runs a "standard curve" with nine replicate wells of one dilution. Explain with the normal equations why no slope can be estimated, and what the rank of $A$ is.

> [!success]- Solution
> All $t_i$ equal $t_0$: the $t$ column is $t_0$ times the ones column, so $\operatorname{rank} A = 1$ and $\det(A^\top A) = m\sum t_i^2 - (\sum t_i)^2 = 9 \cdot 9t_0^2 - (9t_0)^2 = 0$. Every line through $(t_0, \bar b)$ fits equally well. Replicates add rows, not distinct points: at least two distinct dilutions are needed for a line, and in practice a series spanning several orders of magnitude.

> [!question] Exercise 4 (L3, Python)
> Refit the qPCR curve giving the two lowest-copy points weight 4 (an invented choice), once with $A^\top WA\hat x = A^\top Wb$ and once by scaling rows by $\sqrt{w_i}$ and calling `lstsq`.

> [!success]- Solution
> ```python
> w = np.array([1.0, 1.0, 1.0, 1.0, 4.0, 4.0])             # invented: last two points 4x more precise
> W = np.diag(w)
> coef_w = np.linalg.solve(A.T @ W @ A, A.T @ W @ ct)
> sw = np.sqrt(w)
> coef_w2 = np.linalg.lstsq(A * sw[:, None], ct * sw, rcond=None)[0]
> print(coef_w.round(3), np.allclose(coef_w, coef_w2))
> # [36.596 -3.44 ] True
> ```
> Both routes agree, since $\lVert \sqrt W(Ax - b) \rVert^2 = (Ax - b)^\top W (Ax - b)$. The line barely moves because these points already lie close to it: weights matter when the residuals are large and their variances differ.

> [!question] Exercise 5 (L3, Python)
> Solve ridge least squares on the duplicated-column design `Ad`, `yd` for $\lambda = 1$, $10^{-2}$, $10^{-6}$ with the augmented system, and compare with $(A^\top A + \lambda I)^{-1}A^\top b$ and with the minimum-norm solution.

> [!success]- Solution
> ```python
> def ridge(A, b, lam):
>     """Ordinary least squares on the augmented system [A; sqrt(lam) I] x = [b; 0]."""
>     k = A.shape[1]
>     Aug = np.vstack([A, np.sqrt(lam) * np.eye(k)])
>     return np.linalg.lstsq(Aug, np.concatenate([b, np.zeros(k)]), rcond=None)[0]
> for lam in (1.0, 1e-2, 1e-6):
>     r = ridge(Ad, yd, lam)
>     direct = np.linalg.solve(Ad.T @ Ad + lam * np.eye(3), Ad.T @ yd)
>     print(lam, r.round(4), np.allclose(r, direct))
> # 1.0 [0.9824 0.8471 0.8471] True
> # 0.01 [1.0499 1.0225 1.0225] True
> # 1e-06 [1.05  1.025 1.025] True
> ```
> $A^\top A$ is singular here, yet $A^\top A + \lambda I$ is invertible for every $\lambda > 0$: ridge gives a unique answer, shrunk toward 0 for large $\lambda$, and tends to the minimum-norm solution $(1.05, 1.025, 1.025)$ as $\lambda \to 0$.

> [!question] Exercise 6 (L3)
> Let $\hat x$ satisfy the normal equations. Prove $\lVert Ax - b \rVert^2 = \lVert A(x - \hat x) \rVert^2 + \lVert A\hat x - b \rVert^2$ for every $x$, and deduce when the minimizer is unique.

> [!success]- Solution
> $Ax - b = A(x - \hat x) + (A\hat x - b)$. The cross term is $2(x - \hat x)^\top A^\top(A\hat x - b) = 0$ by the normal equations, which gives the identity. Hence $\lVert Ax - b \rVert^2 \ge \lVert A\hat x - b \rVert^2$, with equality iff $A(x - \hat x) = 0$, i.e. $x - \hat x \in N(A)$. The minimizer is unique iff $N(A) = \{0\}$, i.e. $A$ has full column rank.

## Mastery checklist

- [ ] 1 Recognized: I can state the least-squares problem and the normal equations, and recognize an overdetermined system.
- [ ] 2 Understood: I can derive the normal equations by geometry ($e \perp C(A)$) and by calculus, and explain when the solution is unique.
- [ ] 3 Practiced: I can fit lines and polynomials by hand and in code, verify $A^\top e = 0$, and handle weighted, ridge and rank-deficient problems.
- [ ] 4 Applied: I fitted a real calibration curve (qPCR, absorbance, protein standard) and reported slope, intercept and efficiency, or fitted a real design matrix with a QR- or SVD-based solver.
- [ ] 5 Explained: I can explain why solvers avoid the normal equations, what the minimum-norm solution is, how weighting and log transforms change what is minimized, and where least squares stops and statistics begins.

## References

[^strang]: [[Introduction to Linear Algebra (Strang)]], 6th ed. (2023), least-squares approximations, projections, pseudoinverse.
[^1806]: [[MIT 18.06SC - Linear Algebra]], Unit II "Least Squares, Determinants and Eigenvalues".
[^trefethen]: [[Numerical Linear Algebra (Trefethen)]], 1997, lectures on least-squares problems, their conditioning and the stability of least-squares algorithms (lecture numbers not verified).
[^isl]: [[An Introduction to Statistical Learning (James)]], Python edition (2023), shrinkage methods (ridge regression, scaling of predictors, unpenalized intercept); chapter not verified.
[^miqe]: [[Bustin 2009 - The MIQE Guidelines]], *Clinical Chemistry* 55(4):611-622, checklist items on calibration curves.
