---
aliases:
  - det
  - Determinant of a Matrix
  - Log-Determinant
  - Volume Scale Factor
  - Déterminant
tags:
  - type/concept
  - domain/mathematics
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Matrix]]"
  - "[[Matrix Multiplication]]"
  - "[[Gaussian Elimination]]"
  - "[[Inverse Matrix]]"
  - "[[LU Decomposition]]"
  - "[[Linear Independence]]"
related:
  - "[[Eigenvalues and Eigenvectors]]"
  - "[[Linear Transformation]]"
  - "[[Matrix Rank]]"
  - "[[QR Decomposition]]"
  - "[[Jacobian Matrix]]"
  - "[[Transformation of Random Variables]]"
  - "[[Multivariate Normal Distribution]]"
  - "[[Multiple Integral]]"
  - "[[Covariance Matrix]]"
  - "[[Permutation]]"
  - "[[Condition Number]]"
  - "[[Positive Definite Matrix]]"
projects: []
sources:
  - "[[Introduction to Linear Algebra (Strang)]]"
  - "[[MIT 18.06SC - Linear Algebra]]"
  - "[[Linear Algebra Done Right (Axler)]]"
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[LAPACK Users' Guide (Anderson)]]"
---

# Determinant

> [!abstract]
> The determinant of a square matrix is one number that says how the matrix scales volumes: $|\det A|$ is the factor, the sign says whether orientation is flipped, and $\det A = 0$ means space is flattened, so $A$ has no inverse. In statistics it is the $|\det J|$ that corrects a density when variables are transformed.

## Definition

The **determinant** is the unique function $\det: \mathbb{R}^{n \times n} \to \mathbb{R}$ such that (1) $\det I = 1$, (2) exchanging two rows changes its sign, and (3) it is linear in each row separately when the other rows are fixed.[^strang][^1806] For $2 \times 2$ matrices this gives $\det\begin{pmatrix} a & b \\ c & d \end{pmatrix} = ad - bc$. Geometrically, $|\det A|$ is the area ($n = 2$) or volume ($n \ge 3$) of the parallelepiped spanned by the columns of $A$, the image of the unit cube.[^strang][^axler]

## Why it matters

- **Invertibility test.** $\det A \ne 0$ exactly when $A$ is invertible, its columns are independent and $Ax = b$ has one solution for every $b$ ([[Inverse Matrix]], [[Linear Independence]]).[^strang]
- **Transforming densities.** When continuous variables are transformed, probabilities are preserved but densities are rescaled by $|\det|$ of the [[Jacobian Matrix]] of the inverse map: log-transforming intensities, moving to MA coordinates ([[Microarray]]), standardizing or rotating multivariate data ([[Transformation of Random Variables]]).[^blitz]
- **Gaussian likelihoods.** The density of a [[Multivariate Normal Distribution]] contains $\det(\Sigma)^{-1/2}$, so fitting a covariance matrix of traits, genes or spatial measurements means computing $\log\det\Sigma$, accurately and without overflow (Advanced).[^blitz]
- **Eigenvalues.** They are the roots of $\det(A - \lambda I) = 0$, and $\det A$ is their product ([[Eigenvalues and Eigenvectors]]).[^strang]

## Core (L2)

### Area, orientation, collapse

![[determinant-area-scaling.svg]]

The matrix $A = \begin{pmatrix} 2 & 1 \\ 1 & 3 \end{pmatrix}$ maps the unit square onto the parallelogram spanned by its columns $(2, 1)$ and $(1, 3)$, of area $2 \cdot 3 - 1 \cdot 1 = 5$; every region's area is multiplied by 5. If the columns are dependent, as in $B = \begin{pmatrix} 2 & 4 \\ 1 & 2 \end{pmatrix}$, the square is flattened onto a line: area 0, and no inverse can recover the lost dimension. A negative determinant means the map also flips orientation (a reflection; $e_1$ and $e_2$ swap their clockwise order).[^strang]

### Properties

From the three defining properties follow all the rules used in practice:[^strang][^1806]

| Rule | Consequence |
|---|---|
| Two equal rows give $\det = 0$ | exchanging them changes the sign and leaves the matrix unchanged |
| Subtracting a multiple of one row from another leaves $\det$ unchanged | elimination steps cost nothing |
| A zero row gives $\det = 0$ | singular |
| Triangular $A$: $\det A = a_{11}a_{22}\cdots a_{nn}$ | read off the diagonal |
| $\det(AB) = \det A \det B$ | volume factors multiply when maps are composed |
| $\det A^\top = \det A$ | every row rule is also a column rule |
| $\det A^{-1} = 1/\det A$ | from $\det A \det A^{-1} = \det I = 1$ |
| $\det(cA) = c^n \det A$ | each of the $n$ rows is scaled by $c$ |

$\det(A + B) \ne \det A + \det B$ in general: the determinant is linear in each row, not in the whole matrix.

### Computing it: pivots, not cofactors

Elimination reaches an upper triangular $U$ using row subtractions (no change) and row exchanges (a sign change each), so

$$\det A = (-1)^s\, u_{11}u_{22}\cdots u_{nn},$$

with $s$ the number of exchanges and $u_{ii}$ the pivots ([[LU Decomposition#Mathematical representation]]). This costs about $n^3/3$ operations. The **cofactor expansion** along the first row, $\det A = \sum_j (-1)^{1+j} a_{1j} \det A_{1j}$ ($A_{1j}$: $A$ without row 1 and column $j$), is fine by hand for $n \le 3$ but unfolds into $n!$ products: 3,628,800 for $n = 10$, $2.4 \times 10^{18}$ for $n = 20$. NumPy's `det` uses the LU factorization from LAPACK `getrf` (docstring printed below).[^lapack]

> [!tip] In plain words
> Once the matrix is reduced to a triangle, multiply the numbers on its diagonal. Then change the sign once for each time two rows were swapped. With 2, 3 and 4 on the diagonal and one swap, the determinant is −24.

### Determinants and transformed densities

Let $X$ have density $f_X$ on $\mathbb{R}^n$ and $Y = g(X)$ with $g$ invertible and differentiable. Probabilities of corresponding regions are equal, and small regions near $x$ have their volume multiplied by $|\det J_g(x)|$, so[^blitz]

$$f_Y(y) = f_X\big(g^{-1}(y)\big)\, \big|\det J_{g^{-1}}(y)\big| = \frac{f_X(x)}{|\det J_g(x)|}, \qquad x = g^{-1}(y).$$

> [!tip] In plain words
> To get the density at $y$, find the point $x$ it comes from, read the density there, and divide by how much the map stretches volumes around that point. Where space is squeezed to half its volume, the density doubles.

For a linear map $Y = AX + b$, $J_g = A$ everywhere: $f_Y(y) = f_X\big(A^{-1}(y - b)\big)/|\det A|$. Stretching space by a factor 5 spreads the same probability over 5 times the volume, so the density is divided by 5. In one dimension this is the factor $|dg^{-1}/dy|$ of [[Probability Density Function#Mathematical representation]].

## Advanced (L3)

### Log-determinants

Determinants of large matrices overflow or underflow: 400 independent traits of variance 0.1 have a covariance matrix with $\det = 10^{-400}$, below the smallest double ([[Floating-Point Arithmetic]]). Libraries therefore return $\log|\det A|$ and its sign (`slogdet`, summing $\log|u_{ii}|$), and for a covariance matrix, which is positive definite, $\log\det\Sigma = 2\sum_i \log \ell_{ii}$ from the Cholesky factor $\Sigma = LL^\top$ ([[Positive Definite Matrix]]). The Gaussian log-likelihood of an observation $y \in \mathbb{R}^k$,

$$\log f(y) = -\tfrac{k}{2}\log(2\pi) - \tfrac12 \log\det\Sigma - \tfrac12 (y - \mu)^\top \Sigma^{-1}(y - \mu),$$

is always evaluated in this form (Exercise 4 derives it from the change of variables).[^blitz]

> [!tip] In plain words
> Three terms to add: a constant that depends only on how many values there are, a term that goes down as the bell gets wider, and a term that goes down as $y$ moves away from the center $\mu$, measured against the spread.

### What the determinant does not measure

$\det A$ measures volume, not closeness to singularity: $\det(0.1\,I_{10}) = 10^{-10}$ although $0.1\,I$ is perfectly conditioned, and a matrix with $\det = 1$ can be nearly singular. Use the [[Condition Number]] to judge numerical trouble ([[Inverse Matrix#Common misconceptions]]).

### Permutation formula and eigenvalues

Expanding all cofactors gives the Leibniz formula $\det A = \sum_{\sigma \in S_n} \operatorname{sgn}(\sigma)\, a_{1\sigma(1)} a_{2\sigma(2)} \cdots a_{n\sigma(n)}$, a sum over the $n!$ [[Permutation|permutations]] of the columns, each with the sign of the permutation.[^strang][^axler] It shows that $\det(A - \lambda I)$ is a polynomial of degree $n$ in $\lambda$, whose roots are the eigenvalues; comparing coefficients gives $\det A = \lambda_1 \cdots \lambda_n$ and $\operatorname{tr} A = \lambda_1 + \dots + \lambda_n$ ([[Eigenvalues and Eigenvectors]]). Cramer's rule, $x_i = \det A_i / \det A$ ($A_i$: $A$ with column $i$ replaced by $b$), is the same formula applied to $Ax = b$: a useful theorem about how solutions depend on the data, never an algorithm.

## Mathematical representation

- $\det: \mathbb{R}^{n \times n} \to \mathbb{R}$, defined by $\det I = 1$, sign change under a row exchange, linearity in each row.
- $\det A = \sum_{\sigma \in S_n} \operatorname{sgn}(\sigma) \prod_{i=1}^n a_{i\sigma(i)}$; for $n = 2$, $ad - bc$; for $n = 3$, six terms.
- $\det A \ne 0 \iff A$ invertible $\iff \operatorname{rank} A = n$ ([[Matrix Rank]]).
- $\det(AB) = \det A \det B$; $\det A^\top = \det A$; $PA = LU \Rightarrow \det A = \det P \prod u_{ii}$, $\det P = \pm 1$; $A = QR \Rightarrow |\det A| = \prod |r_{ii}|$ ([[QR Decomposition]]).
- **Volume**: for a region $S$ of finite volume, $\operatorname{vol}(A(S)) = |\det A|\operatorname{vol}(S)$; for a nonlinear map, locally $\operatorname{vol}(g(S)) \approx |\det J_g(x)|\operatorname{vol}(S)$, the factor in the change of variables of a [[Multiple Integral]].
- **Densities**: $f_Y(y) = f_X(g^{-1}(y))\,|\det J_{g^{-1}}(y)|$.[^blitz]

## Computational representation

Exact arithmetic for the hand methods, then the library.

```python
from fractions import Fraction
import math

def det_cofactor(A):
    """Laplace expansion along the first row: n! products, exact."""
    if len(A) == 1:
        return A[0][0]
    return sum((-1) ** j * A[0][j] * det_cofactor([row[:j] + row[j + 1:] for row in A[1:]])
               for j in range(len(A)) if A[0][j] != 0)

def det_elimination(A):
    """Product of the pivots, times -1 per row exchange: about n^3/3 operations."""
    U = [[Fraction(x) for x in row] for row in A]
    n, sign, det = len(U), 1, Fraction(1)
    for k in range(n):
        p = next((i for i in range(k, n) if U[i][k] != 0), None)
        if p is None:
            return Fraction(0)                         # no pivot: singular
        if p != k:
            U[k], U[p] = U[p], U[k]
            sign = -sign
        det *= U[k][k]
        for i in range(k + 1, n):
            f = U[i][k] / U[k][k]
            U[i] = [a - f * b for a, b in zip(U[i], U[k])]
    return sign * det

A = [[4, 1, 1], [8, 6, 3], [4, 5, 7]]                  # signature matrix of the LU note
print(det_cofactor(A), det_elimination(A))
B = [[0, 2, 1], [1, 1, 0], [3, 0, 1]]                  # needs a row exchange
print(det_cofactor(B), det_elimination(B))
print("cofactor terms for n = 10, 20:", math.factorial(10), f"{math.factorial(20):.1e}")

import numpy as np
print(round(np.linalg.det(np.array(A, dtype=float)), 10), np.linalg.det(np.array([[1, 2], [2, 4.0]])))
print([s.strip() for s in np.linalg.det.__doc__.splitlines() if "LAPACK" in s][:1])

n = 400
S = 0.1 * np.eye(n)                                    # 400 independent traits, variance 0.1
print(np.linalg.det(S), np.linalg.slogdet(S))
L = np.linalg.cholesky(S)
print(2 * np.log(np.diag(L)).sum(), n * np.log(0.1))
```

```text
80 80
-5 -5
cofactor terms for n = 10, 20: 3628800 2.4e+18
80.0 0.0
['The determinant is computed via LU factorization using the LAPACK']
0.0 SlogdetResult(sign=np.float64(1.0), logabsdet=np.float64(-921.0340371976151))
-921.0340371976183 -921.0340371976182
```

`det` underflows to exactly 0.0 for the $400 \times 400$ covariance matrix, which is nevertheless perfectly invertible; `slogdet` and the Cholesky route return $\log\det = 400 \ln 0.1 = -921.03$.

## Worked example

> [!example] The density of MA coordinates (invented parameters)
> Two-color arrays are often displayed in the coordinates $M = x - y$ and $A = \tfrac12(x + y)$, where $x = \log_2 R$ and $y = \log_2 G$ are the log intensities of the two channels ([[Microarray]]). Suppose $(x, y)$ is bivariate normal with means $(8, 7.5)$, variances 1 and covariance 0.8. What is the density of $(M, A)$ at $(0.7, 7.9)$?
> 1. **The map is linear**: $(M, A)^\top = J(x, y)^\top$ with $J = \begin{pmatrix} 1 & -1 \\ \tfrac12 & \tfrac12 \end{pmatrix}$, $\det J = \tfrac12 + \tfrac12 = 1$. The MA transformation preserves area: it shears and rotates the scatter plot without compressing it.
> 2. **Inverse point**: $x = A + M/2 = 8.25$, $y = A - M/2 = 7.55$.
> 3. **Density**: $f_{MA}(0.7, 7.9) = f_{XY}(8.25, 7.55)/|\det J| = f_{XY}(8.25, 7.55)$.
> 4. **Check** against the exact law of $(M, A)$, normal with mean $J\mu$ and covariance $J\Sigma J^\top$:
>
> ```python
> from scipy.stats import multivariate_normal
> mu = np.array([8.0, 7.5])                              # invented means of log2 R and log2 G
> Sigma = np.array([[1.0, 0.8], [0.8, 1.0]])             # the two channels are correlated
> J = np.array([[1.0, -1.0], [0.5, 0.5]])                # (M, A) = J (x, y)
> f_xy = multivariate_normal(mu, Sigma)
> f_ma = multivariate_normal(J @ mu, J @ Sigma @ J.T)    # exact law of (M, A)
> m, a = 0.7, 7.9
> x, y = np.linalg.solve(J, [m, a])                      # inverse map
> print(round(np.linalg.det(J), 12), (x, y))
> print(f_ma.pdf([m, a]), f_xy.pdf([x, y]) / abs(np.linalg.det(J)))
> ```
> ```text
> 1.0 (np.float64(8.25), np.float64(7.550000000000001))
> 0.2491870542531031 0.24918705425310317
> ```
>
> Had we used $A' = x + y$ (a sum instead of a mean), $\det = 2$ and every density value would be halved: the scaling of the axes is part of the density.

## Common misconceptions

> [!warning] "A small determinant means the matrix is nearly singular"
> $\det(0.1\,I_{400})$ underflows to 0 although the matrix is as well conditioned as a matrix can be. The determinant scales with the units of every row; the condition number does not.

> [!warning] "$\det(A + B) = \det A + \det B$"
> False already for $A = B = I_2$: $\det(2I) = 4 \ne 2$. The determinant is multiplicative, $\det(AB) = \det A\det B$, and linear only in one row at a time.

> [!warning] "When transforming a variable, transform the density's argument and stop"
> $f_Y(y) = f_X(g^{-1}(y))$ is wrong unless $|\det J| = 1$: without the Jacobian factor the result does not even integrate to 1. Probabilities transform by substitution; densities also need the volume factor.

## Exercises

> [!question] Exercise 1 (L2)
> Compute $\det\begin{pmatrix} 4 & 1 & 1 \\ 8 & 6 & 3 \\ 4 & 5 & 7 \end{pmatrix}$ by cofactor expansion along the first row and by the pivots of elimination.

> [!success]- Solution
> Cofactors: $4(6 \cdot 7 - 3 \cdot 5) - 1(8 \cdot 7 - 3 \cdot 4) + 1(8 \cdot 5 - 6 \cdot 4) = 4 \cdot 27 - 44 + 16 = 80$. Elimination without exchanges gives the pivots $4, 4, 5$ ([[LU Decomposition#Worked example]]): $4 \cdot 4 \cdot 5 = 80$. The code above prints `80 80`.

> [!question] Exercise 2 (L2)
> For which $k$ is $\begin{pmatrix} 1 & k \\ k & 4 \end{pmatrix}$ singular? Describe its columns in that case.

> [!success]- Solution
> $\det = 4 - k^2 = 0$ for $k = \pm 2$. For $k = 2$ the columns are $(1, 2)$ and $(2, 4) = 2(1, 2)$; for $k = -2$, $(1, -2)$ and $(-2, 4) = -2(1, -2)$. In both cases the columns are dependent and the unit square is flattened onto a line.

> [!question] Exercise 3 (L2)
> $X$ is uniform on the unit square and $Y = AX$ with $A = \begin{pmatrix} 2 & 1 \\ 1 & 3 \end{pmatrix}$. What is the density of $Y$, and on which region? Check that it integrates to 1.

> [!success]- Solution
> $f_X = 1$ on the square, so $f_Y(y) = 1/|\det A| = 1/5$ on the image of the square, the parallelogram with vertices $(0, 0)$, $(2, 1)$, $(3, 4)$, $(1, 3)$, and 0 elsewhere. Its area is 5 (the shoelace formula on these vertices also gives 5.0), so $\int f_Y = \tfrac15 \times 5 = 1$.

> [!question] Exercise 4 (L3)
> Let $Z$ be a vector of $k$ independent standard normal variables, $A$ an invertible $k \times k$ matrix and $Y = AZ + \mu$. Using $f_Z(z) = (2\pi)^{-k/2}e^{-\lVert z \rVert^2/2}$, derive the density of $Y$ and show that it depends on $A$ only through $\Sigma = AA^\top$.

> [!success]- Solution
> $z = A^{-1}(y - \mu)$ and $|\det J_{g^{-1}}| = 1/|\det A|$. Then $\lVert z \rVert^2 = (y - \mu)^\top A^{-\top}A^{-1}(y - \mu) = (y - \mu)^\top \Sigma^{-1}(y - \mu)$, and $\det\Sigma = \det A \det A^\top = (\det A)^2$, so $|\det A| = \sqrt{\det\Sigma}$. Hence
> $$f_Y(y) = (2\pi)^{-k/2}\det(\Sigma)^{-1/2}\exp\!\big(-\tfrac12 (y - \mu)^\top\Sigma^{-1}(y - \mu)\big),$$
> the multivariate normal density: two matrices $A$ with the same $AA^\top$ (for example $A$ and $AQ$ with $Q$ orthogonal) give the same distribution.

> [!question] Exercise 5 (L3, Python)
> Raw intensities are $R = 2^X$ and $G = 2^Y$ with $X \sim N(8, 1)$ and $Y \sim N(7.5, 1)$ independent (invented parameters). Derive the joint density of $(R, G)$, then check it by computing $P(200 \le R \le 400,\ 100 \le G \le 300)$ in two ways.

> [!success]- Solution
> The inverse map is $(r, g) \mapsto (\log_2 r, \log_2 g)$, with Jacobian $\operatorname{diag}\big(\tfrac{1}{r\ln 2}, \tfrac{1}{g\ln 2}\big)$ and determinant $\tfrac{1}{rg(\ln 2)^2}$. So $f_{RG}(r, g) = \varphi_8(\log_2 r)\,\varphi_{7.5}(\log_2 g)/\big(rg(\ln 2)^2\big)$, with $\varphi_\mu$ the $N(\mu, 1)$ density.
> ```python
> from scipy.integrate import dblquad
> from scipy.stats import norm
> mu_x, mu_y, sd = 8.0, 7.5, 1.0                         # independent channels for this exercise
> def f_rg(g, r):                                        # density of raw intensities (R, G) = (2^X, 2^Y)
>     x, y = math.log2(r), math.log2(g)
>     jac = 1 / (r * g * math.log(2) ** 2)               # |det| of the Jacobian of (r, g) -> (log2 r, log2 g)
>     return norm.pdf(x, mu_x, sd) * norm.pdf(y, mu_y, sd) * jac
> p_raw, _ = dblquad(f_rg, 200, 400, 100, 300)           # R in [200, 400], G in [100, 300]
> p_log = ((norm.cdf(math.log2(400), mu_x, sd) - norm.cdf(math.log2(200), mu_x, sd))
>          * (norm.cdf(math.log2(300), mu_y, sd) - norm.cdf(math.log2(100), mu_y, sd)))
> print(round(p_raw, 6), round(p_log, 6))
> # 0.216574 0.216574
> ```
> Integrating the transformed density over the raw-scale rectangle gives the probability computed on the log scale: the Jacobian factor is exactly what makes the two agree.

## Mastery checklist

- [ ] 1 Recognized: I can compute a $2 \times 2$ determinant and say what $\det A = 0$ means.
- [ ] 2 Understood: I can explain the determinant as a signed volume factor, list its main rules, and explain why elimination computes it from the pivots.
- [ ] 3 Practiced: I implemented cofactor and pivot methods, matched `np.linalg.det`, and used `slogdet` or Cholesky for a large covariance matrix.
- [ ] 4 Applied: I transformed a real two-dimensional measurement (log intensities, MA coordinates, standardized traits) and computed the transformed density with the correct $|\det J|$ factor, checking it against probabilities.
- [ ] 5 Explained: I can teach why the determinant is a poor singularity test, why libraries never expand cofactors, and how $\det\Sigma$ enters Gaussian likelihoods.

## References

[^strang]: [[Introduction to Linear Algebra (Strang)]], 6th ed. (2023), treatment of determinants (defining properties, pivot formula, cofactors, volume, Cramer's rule) and of eigenvalues.
[^1806]: [[MIT 18.06SC - Linear Algebra]], Unit II "Least Squares, Determinants and Eigenvalues".
[^axler]: [[Linear Algebra Done Right (Axler)]], 4th ed., ch. 9 "Multilinear Algebra and Determinants".
[^blitz]: [[Introduction to Probability (Blitzstein)]], 2nd ed., change of variables for continuous random vectors (Jacobian) and the multivariate normal distribution.
[^lapack]: [[LAPACK Users' Guide (Anderson)]], 3rd ed. (1999), LU factorization `getrf`.
