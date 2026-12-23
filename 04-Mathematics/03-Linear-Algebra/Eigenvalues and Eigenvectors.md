---
aliases:
  - Eigenvalue
  - Eigenvector
  - Eigenpair
  - Characteristic Polynomial
  - Characteristic Equation
  - Spectrum
  - Eigenspace
  - Power Iteration
  - Valeurs propres et vecteurs propres
tags:
  - type/concept
  - domain/mathematics
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Matrix Multiplication]]"
  - "[[Linear Transformation]]"
  - "[[Determinant]]"
  - "[[Basis and Dimension]]"
  - "[[Complex Number]]"
related:
  - "[[Diagonalization]]"
  - "[[Symmetric Matrix]]"
  - "[[Spectral Theorem]]"
  - "[[Singular Value Decomposition]]"
  - "[[Principal Component Analysis]]"
  - "[[Covariance Matrix]]"
  - "[[Markov Chain]]"
  - "[[Transition Matrix]]"
  - "[[Stationary Distribution]]"
  - "[[Fixed Point]]"
  - "[[Jacobian Matrix]]"
  - "[[Linear Stability Analysis]]"
  - "[[System of Differential Equations]]"
  - "[[Matrix Exponential]]"
  - "[[Perron-Frobenius Theorem]]"
  - "[[QR Decomposition]]"
  - "[[Population Stratification]]"
projects:
  - "[[07-evolution-simulator]]"
  - "[[08-phylogenetic-engine]]"
sources:
  - "[[Introduction to Linear Algebra (Strang)]]"
  - "[[MIT 18.06SC - Linear Algebra]]"
  - "[[Linear Algebra Done Right (Axler)]]"
  - "[[MIT 18.03SC - Differential Equations]]"
  - "[[Nonlinear Dynamics and Chaos (Strogatz)]]"
  - "[[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]]"
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Modern Statistics for Modern Biology (Holmes)]]"
  - "[[Price 2006 - Principal Components Analysis Corrects for Stratification in Genome-Wide Association Studies]]"
  - "[[Numerical Linear Algebra (Trefethen)]]"
---

# Eigenvalues and Eigenvectors

> [!abstract]
> An eigenvector of a square matrix is a direction that the matrix does not turn: it only stretches it, by a factor called the eigenvalue. These directions are the principal components of expression data, the long-run state of a Markov chain, and the directions along which a perturbed steady state recovers or runs away.

## Definition

Let $A$ be an $n \times n$ matrix. A nonzero vector $v$ is an **eigenvector** of $A$ with **eigenvalue** $\lambda$ (a real or complex number) if

$$Av = \lambda v .$$

> [!tip] In plain words
> Applying $A$ usually turns an arrow. An eigenvector is an arrow that $A$ only multiplies by a number: with $\lambda = 3$ it becomes three times longer, with $\lambda = -1$ it flips to the opposite side.

Equivalently, $(A - \lambda I)v = 0$ has a nonzero solution, which happens exactly when $A - \lambda I$ is singular, that is when $\det(A - \lambda I) = 0$. This **characteristic equation** is a polynomial equation of degree $n$ in $\lambda$, so $A$ has $n$ eigenvalues counted with multiplicity, possibly complex. The eigenvectors for one $\lambda$, together with 0, form the **eigenspace** $N(A - \lambda I)$.[^strang][^1806][^axler]

## Why it matters

- **PCA.** The principal components of a dataset are the eigenvectors of its covariance matrix, and the eigenvalues are the variances along them ([[Principal Component Analysis]], [[Covariance Matrix]]).[^isl][^holmes] Ranking eigenvalues tells how many axes summarize a genes × samples matrix; in genome-wide association studies, the top eigenvectors of the genotype data serve as continuous axes of ancestry that correct for [[Population Stratification]] (the EIGENSTRAT method).[^price]
- **Long-run behavior of Markov chains.** A [[Stationary Distribution]] $\pi$ satisfies $\pi P = \pi$: it is an eigenvector of $P^\top$ with eigenvalue 1, and the other eigenvalues set how fast the chain forgets its start ([[Markov Chain]], [[Transition Matrix]], [[Diagonalization]]).[^6041][^strang]
- **Stability of steady states.** Near a steady state of a gene circuit, a metabolic network or a population model, small perturbations evolve according to the eigenvalues of the [[Jacobian Matrix]]: all real parts negative means the state is stable ([[Fixed Point]], [[Linear Stability Analysis]]).[^strogatz][^1803]
- **Phylogenetics.** Substitution probabilities $P(t) = e^{Qt}$ of a rate matrix $Q$ are computed from its eigenvalues and eigenvectors ([[Matrix Exponential]], [[Nucleotide Substitution Model]], [[08-phylogenetic-engine]]).
- **Tools.** A PCA plot of RNA-seq or single-cell data, a stationary distribution or a stability check is one call to an eigenvalue (or singular value) routine; NumPy's `eig` and `eigh` call LAPACK (docstrings printed below).

## Core (L2)

### Invariant directions

![[eigenvector-invariant-directions.svg]]

Most vectors change direction when multiplied by $A$. For $A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$, $e_1 = (1, 0)$ becomes $(2, 1)$, turned toward the diagonal. Two directions are special: $(1, 1)$ is sent to $(3, 3)$, the same direction stretched 3 times, and $(1, -1)$ is sent to itself. They are the eigenvectors, with eigenvalues 3 and 1.[^strang] Any vector is a combination of the two, $x = c_1 v_1 + c_2 v_2$, so $A$ acts very simply in these coordinates: $Ax = 3c_1 v_1 + c_2 v_2$, and $A^k x = 3^k c_1 v_1 + c_2 v_2$. Repeated application pulls every vector toward $v_1$, the direction with the largest $|\lambda|$; this is the idea behind power iteration (Advanced) and the convergence of Markov chains.

An eigenvalue can be 0 ($v$ is squashed: $A$ is singular), negative ($v$ is flipped), or complex: a rotation turns *every* real direction, so its eigenvalues are complex ($\pm i$ for a quarter turn).

### Finding them: the characteristic polynomial

1. Solve $\det(A - \lambda I) = 0$ for $\lambda$.
2. For each $\lambda$, find the null space of $A - \lambda I$ by elimination ([[Gaussian Elimination]]).

For a $2 \times 2$ matrix $\begin{pmatrix} a & b \\ c & d \end{pmatrix}$, $\det(A - \lambda I) = (a - \lambda)(d - \lambda) - bc = \lambda^2 - (a + d)\lambda + (ad - bc)$: the coefficients are the **trace** $a + d$ and the **determinant**. For the matrix above: $\lambda^2 - 4\lambda + 3 = (\lambda - 3)(\lambda - 1)$. For $\lambda = 3$, $A - 3I = \begin{pmatrix} -1 & 1 \\ 1 & -1 \end{pmatrix}$, whose null space is spanned by $(1, 1)$; for $\lambda = 1$, $A - I = \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$ gives $(1, -1)$. Eigenvectors are defined up to a nonzero factor; software returns them with length 1.

### Facts that check any answer

| Fact | Reason |
|---|---|
| $\lambda_1 + \dots + \lambda_n = \operatorname{tr} A$, $\lambda_1 \cdots \lambda_n = \det A$ | coefficients of the characteristic polynomial ([[Determinant#Permutation formula and eigenvalues]]) |
| triangular $A$: eigenvalues = diagonal entries | $\det(A - \lambda I) = \prod (a_{ii} - \lambda)$ |
| $A^k v = \lambda^k v$; $A^{-1}v = \lambda^{-1}v$; $(A + cI)v = (\lambda + c)v$ | apply the definition repeatedly |
| $A$ singular $\iff$ 0 is an eigenvalue | $Av = 0v$ has $v \ne 0$ |
| $A^\top$ has the same eigenvalues, not the same eigenvectors | $\det(A^\top - \lambda I) = \det(A - \lambda I)$ |
| real $A$: complex eigenvalues come in conjugate pairs | the polynomial has real coefficients |
| symmetric $A$: real eigenvalues, orthogonal eigenvectors | [[Symmetric Matrix]], [[Spectral Theorem]] |
| a projection has eigenvalues 0 and 1 only | $P^2 = P$ gives $\lambda^2 = \lambda$ |

Rows of the table come from Strang's treatment;[^strang] $\det$ and $\operatorname{tr}$ are the fastest sanity check on a hand computation: $3 + 1 = 4 = 2 + 2$ and $3 \times 1 = 3 = 4 - 1$.

### Three biological readings of $Av = \lambda v$

**1. Principal components.** For a centered data matrix $X_c$ (genes × samples), the sample covariance $S = X_cX_c^\top/(n - 1)$ is symmetric, so it has real eigenvalues $\lambda_1 \ge \lambda_2 \ge \dots \ge 0$ and orthonormal eigenvectors. The first principal component is the unit vector $w$ maximizing the variance $w^\top S w$ of the projected data; the maximum is $\lambda_1$, reached at $w = v_1$ (proof in Mathematical representation). The fraction $\lambda_k / \sum_j \lambda_j$ is the share of variance explained by component $k$.[^isl][^holmes] Two invented genes measured in 8 samples (code below) are strongly correlated: their covariance matrix has eigenvalues 2.978 and 0.058, so the first component, along $(0.68, 0.74)$, explains 98 % of the variance: the samples lie almost on a line, and one coordinate per sample describes them.

**2. The stationary distribution.** For a Markov chain with row-stochastic [[Transition Matrix]] $P$ (rows sum to 1), the distribution evolves as $p_{t+1} = p_tP$, and a stationary distribution solves $\pi P = \pi$, $\sum_i \pi_i = 1$.[^6041] Transposing, $P^\top\pi^\top = \pi^\top$: $\pi$ is an eigenvector of $P^\top$ for the eigenvalue 1, which always exists because $P\mathbf{1} = \mathbf{1}$ (rows sum to 1) and $P^\top$ has the same eigenvalues as $P$.[^strang] For an invented three-state model of a locus switching between repressed, poised and active chromatin once per cell cycle (code below), the eigenvalues are $1, 0.845, 0.655$, and the stationary distribution is $(0.421, 0.262, 0.318)$: the long-run fraction of cells in each state, the same as any row of $P^{60}$.

**3. Stability of a steady state.** Linearizing $\dot x = f(x)$ around a steady state $x^*$ gives $\dot u = Ju$ for the deviation $u = x - x^*$, where $J$ is the [[Jacobian Matrix]] of $f$ at $x^*$. A deviation along an eigenvector $v$ evolves as $u(t) = e^{\lambda t}v$: it decays if $\lambda < 0$ and grows if $\lambda > 0$; complex eigenvalues add oscillation, and the real part decides. The steady state is stable when every eigenvalue has a negative real part.[^strogatz][^1803] For a discrete-time model $x_{t+1} = g(x_t)$, the condition is $|\lambda| < 1$ for every eigenvalue of the Jacobian of $g$.[^strogatz] In a toy linearization of a two-gene mutual repression circuit (a toggle switch) at its symmetric steady state, $J = \begin{pmatrix} -1 & -2 \\ -2 & -1 \end{pmatrix}$: eigenvalue $-3$ along $(1, 1)$ (both genes up or both down: the deviation decays) and $+1$ along $(1, -1)$ (one gene up, the other down: the deviation grows). The symmetric state is a saddle: any asymmetric fluctuation is amplified, and the cell commits to one gene or the other (Exercise 6).

## Advanced (L3)

### How eigenvalues are really computed

Libraries never solve the characteristic polynomial: for $n \ge 5$ there is no formula in radicals for its roots, and polynomial roots are extremely sensitive to rounding in the coefficients. Every eigenvalue algorithm is therefore iterative.[^tb]

- **Power iteration.** Repeat $x \leftarrow Ax/\lVert Ax \rVert$. If $|\lambda_1| > |\lambda_2|$, the component along $v_1$ wins, and the error shrinks by a factor $|\lambda_2/\lambda_1|$ per step; the Rayleigh quotient $x^\top Ax$ estimates $\lambda_1$ (code below, Exercise 5).[^tb] This is enough for a dominant eigenvector of a huge sparse matrix (a network's adjacency matrix, a large transition matrix), and it is the mechanism of convergence of a Markov chain to its stationary distribution ([[Perron-Frobenius Theorem]]).
- **The QR algorithm.** Repeated QR factorizations $A_k = Q_kR_k$, $A_{k+1} = R_kQ_k$, after reduction to Hessenberg form and with shifts, find all eigenvalues in $O(n^3)$ operations ([[QR Decomposition#The QR algorithm for eigenvalues]]).[^tb] NumPy's `eig` calls LAPACK `geev` (general matrices) and `eigh` calls `syevd` (symmetric), as their docstrings state.
- **Use the symmetric solver for symmetric matrices.** `eigh` returns real eigenvalues in ascending order and orthonormal eigenvectors; `eig` returns complex arrays (here with zero imaginary parts) and eigenvectors that are not orthogonalized when eigenvalues repeat. Covariance, correlation, distance-derived and Laplacian matrices are symmetric ([[Symmetric Matrix#Eigenvalues: use the symmetric solver]]).
- **PCA in practice** goes through the [[Singular Value Decomposition]] of the centered data matrix rather than through the covariance matrix, which avoids forming $X_cX_c^\top$ (with the same squared-condition-number issue as the normal equations, [[QR Decomposition]]).[^strang]

### Sensitivity

Eigenvalues of symmetric matrices are well conditioned: a perturbation of size $\varepsilon$ moves them by at most $\varepsilon$. Those of nonsymmetric matrices can be very sensitive.[^tb] Perturbing one entry of $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ by $10^{-10}$ moves its double eigenvalue 1 to $1 \pm 10^{-5}$, a change $10^5$ times larger than the perturbation (code below). Rate matrices estimated from data and non-reversible transition matrices are nonsymmetric: report their eigenvalues with the precision the data support.

### Multiplicity and missing eigenvectors

The **algebraic multiplicity** of $\lambda$ is its multiplicity as a root of the characteristic polynomial; the **geometric multiplicity** is the dimension of its eigenspace. The second never exceeds the first, and can be smaller: $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ has $\lambda = 1$ twice but only the eigenvector direction $(1, 0)$. Such a **defective** matrix has no basis of eigenvectors and cannot be diagonalized ([[Diagonalization]]).[^strang][^axler] Eigenvectors of distinct eigenvalues are always independent, so an $n \times n$ matrix with $n$ distinct eigenvalues is never defective.

### Eigenvectors of genotype data

In a genome-wide association study, the genotype matrix (individuals × markers, normalized) is summarized by the top eigenvectors of the individuals' covariance: each eigenvector assigns every individual a coordinate along an axis of ancestry variation. Price and colleagues used these axes to adjust genotypes and phenotypes before testing each marker, which limits spurious associations caused by ancestry differences between cases and controls while keeping power; the method, EIGENSTRAT, was designed for hundreds of thousands of markers.[^price] The eigenvectors are computed for thousands of individuals, so the matrix is large but symmetric: exactly the setting of `eigh` and of truncated SVD algorithms.

## Mathematical representation

- $A \in \mathbb{R}^{n \times n}$ (or $\mathbb{C}^{n \times n}$); $(\lambda, v)$ is an eigenpair if $v \ne 0$ and $Av = \lambda v$; the **spectrum** is the set of eigenvalues.
- **Characteristic polynomial** $p_A(\lambda) = \det(A - \lambda I) = (-1)^n\big(\lambda^n - (\operatorname{tr} A)\lambda^{n-1} + \dots + (-1)^n\det A\big)$, hence $\sum\lambda_i = \operatorname{tr} A$, $\prod\lambda_i = \det A$.
- **Left eigenvectors**: $u^\top A = \lambda u^\top \iff A^\top u = \lambda u$. A stationary distribution is a left eigenvector of $P$ for $\lambda = 1$ with $u_i \ge 0$, $\sum u_i = 1$.
- **Variational characterization** (symmetric $S$): for $\lVert w \rVert = 1$, write $w = \sum c_i v_i$ in the orthonormal eigenbasis; then $w^\top S w = \sum \lambda_i c_i^2 \le \lambda_1 \sum c_i^2 = \lambda_1$, with equality at $w = v_1$. The first principal component maximizes the projected variance, and the maximum is $\lambda_1$.
- **Linear dynamics**: $\dot u = Ju$ with $Jv_i = \lambda_i v_i$ has solutions $u(t) = \sum_i c_i e^{\lambda_i t}v_i$ (when the $v_i$ form a basis); $u_{t+1} = Ju_t$ has $u_t = \sum_i c_i \lambda_i^t v_i$. Stability: $\operatorname{Re}\lambda_i < 0$ for all $i$ (continuous time), $|\lambda_i| < 1$ (discrete time).[^strogatz][^1803]

## Computational representation

By hand from the characteristic polynomial, then with NumPy.

```python
import math

def eig2x2(a, b, c, d):
    """Eigenvalues and eigenvectors of [[a, b], [c, d]] from the characteristic polynomial."""
    tr, det = a + d, a * d - b * c
    disc = tr * tr - 4 * det                          # lambda^2 - tr lambda + det = 0
    if disc < 0:
        raise ValueError("complex eigenvalues")
    pairs = []
    for lam in ((tr + math.sqrt(disc)) / 2, (tr - math.sqrt(disc)) / 2):
        # (A - lam I) v = 0: use the first row (a - lam) v1 + b v2 = 0, or the second if it is zero
        v = (b, lam - a) if (b, lam - a) != (0, 0) else (lam - d, c)
        n = math.hypot(*v) or 1.0
        pairs.append((lam, (v[0] / n, v[1] / n)))
    return pairs

for lam, v in eig2x2(2, 1, 1, 2):
    Av = (2 * v[0] + 1 * v[1], 1 * v[0] + 2 * v[1])
    print(f"lambda = {lam:g}  v = ({v[0]:.4f}, {v[1]:.4f})  Av = ({Av[0]:.4f}, {Av[1]:.4f})")

import numpy as np
A = np.array([[2.0, 1.0], [1.0, 2.0]])
w, V = np.linalg.eigh(A)                              # symmetric solver: ascending, orthonormal
print(w, V.round(4), round(w.sum(), 10), round(w.prod(), 10), np.trace(A), round(np.linalg.det(A), 10))
print(np.linalg.eigvals(np.array([[0.0, -1.0], [1.0, 0.0]])))   # rotation by 90 degrees
for f in (np.linalg.eig, np.linalg.eigh):
    print([s.strip() for s in f.__doc__.splitlines() if "LAPACK" in s][:1])
```

```text
lambda = 3  v = (0.7071, 0.7071)  Av = (2.1213, 2.1213)
lambda = 1  v = (0.7071, -0.7071)  Av = (0.7071, -0.7071)
[1. 3.] [[-0.7071  0.7071]
 [ 0.7071  0.7071]] 4.0 3.0 4.0 3.0
[0.+1.j 0.-1.j]
['This is implemented using the ``_geev`` LAPACK routines which compute']
['The eigenvalues/eigenvectors are computed using LAPACK routines ``_syevd``,']
```

The three biological readings of the Core, continuing:

```python
expr = np.array([                                     # invented log2 expression, 2 genes x 8 samples
    [5.1, 6.0, 6.8, 7.9, 4.2, 5.5, 7.1, 6.4],         # gene A
    [4.8, 6.2, 6.5, 8.3, 4.6, 5.2, 7.4, 6.0],         # gene B
])
Xc = expr - expr.mean(axis=1, keepdims=True)          # center each gene
S = Xc @ Xc.T / (Xc.shape[1] - 1)                     # 2 x 2 covariance matrix
w, V = np.linalg.eigh(S)
w, V = w[::-1], V[:, ::-1]                            # largest first
print(S.round(4))
print("variances along PCs:", w.round(4), " explained:", (w / w.sum()).round(4))
print("PC1 direction:", V[:, 0].round(4))
scores = V.T @ Xc                                     # coordinates of the samples on PC1, PC2
print("PC1 scores:", scores[0].round(2))
print("variance of scores:", scores.var(axis=1, ddof=1).round(4))

P = np.array([                                        # invented chromatin-state transitions per cell cycle
    [0.90, 0.08, 0.02],                               # repressed -> repressed, poised, active
    [0.10, 0.75, 0.15],                               # poised
    [0.05, 0.10, 0.85],                               # active
])
w, V = np.linalg.eig(P.T)                             # left eigenvectors of P = eigenvectors of P^T
k = np.argmin(abs(w - 1))
pi = np.real(V[:, k] / V[:, k].sum())                 # normalize to a probability vector
print("eigenvalues:", np.sort(np.real(w))[::-1].round(4))
print("stationary:", pi.round(4), " pi P == pi:", np.allclose(pi @ P, pi))
print("row of P^60:", np.linalg.matrix_power(P, 60)[0].round(4))

J = np.array([[-1.0, -2.0], [-2.0, -1.0]])            # toggle switch, linearized at the symmetric state (toy)
w, V = np.linalg.eigh(J)                              # J is symmetric: real eigenvalues
print(w, V.round(4))
from scipy.linalg import expm
for lam, v in zip(w, V.T):                            # a perturbation along v evolves as e^(lam t) v
    print(f"lambda {lam:+.0f}: e^(Jt) v / v at t = 2 ->", (expm(2 * J) @ v / v).round(3), round(math.exp(2 * lam), 3))
```

```text
[[1.3993 1.455 ]
 [1.455  1.6364]]
variances along PCs: [2.9777 0.058 ]  explained: [0.9809 0.0191]
PC1 direction: [0.6778 0.7353]
PC1 scores: [-1.67 -0.03  0.73  2.8  -2.43 -1.1   1.6   0.09]
variance of scores: [2.9777 0.058 ]
eigenvalues: [1.     0.8449 0.6551]
stationary: [0.4206 0.2617 0.3178]  pi P == pi: True
row of P^60: [0.4206 0.2617 0.3177]
[-3.  1.] [[ 0.7071 -0.7071]
 [ 0.7071  0.7071]]
lambda -3: e^(Jt) v / v at t = 2 -> [0.002 0.002] 0.002
lambda +1: e^(Jt) v / v at t = 2 -> [7.389 7.389] 7.389
```

The variances of the PC scores are the eigenvalues; $\pi P = \pi$ holds and $P^{60}$ has nearly forgotten its starting row (the slowest mode decays like $0.845^{60} \approx 4 \times 10^{-5}$); after 2 time units, a perturbation along the stable eigenvector has shrunk by $e^{-6} \approx 0.002$ and one along the unstable eigenvector has grown by $e^{2} \approx 7.4$. Power iteration and eigenvalue sensitivity, continuing:

```python
def power_iteration(A, steps):
    x = [1.0] + [0.0] * (len(A) - 1)
    for _ in range(steps):
        y = [sum(a * xj for a, xj in zip(row, x)) for row in A]
        norm = math.sqrt(sum(v * v for v in y))
        x = [v / norm for v in y]
    lam = sum(xi * sum(a * xj for a, xj in zip(row, x)) for xi, row in zip(x, A))  # Rayleigh quotient
    return lam, x

for steps in (1, 5, 20):
    lam, x = power_iteration([[2, 1], [1, 2]], steps)
    print(steps, round(lam, 10), [round(v, 6) for v in x])

for eps in (0.0, 1e-10):
    N = np.array([[1.0, 1.0], [eps, 1.0]])            # nonsymmetric, nearly defective
    Sy = np.array([[1.0, eps], [eps, 1.0]])           # symmetric, same size of perturbation
    print(eps, np.linalg.eigvals(N), np.linalg.eigvalsh(Sy))
```

```text
1 2.8 [0.894427, 0.447214]
5 2.9999661304 [0.710011, 0.704191]
20 3.0 [0.707107, 0.707107]
0.0 [1.+0.j 1.+0.j] [1. 1.]
1e-10 [1.00001+0.j 0.99999+0.j] [1. 1.]
```

## Worked example

> [!example] Two-state chain: long-run fraction and speed (invented rates)
> A gene switches between an "on" and an "off" transcriptional state, observed once per hour: $P = \begin{pmatrix} 0.9 & 0.1 \\ 0.2 & 0.8 \end{pmatrix}$ (row 1: from on; row 2: from off).
> 1. **Characteristic polynomial**: $\operatorname{tr} P = 1.7$, $\det P = 0.72 - 0.02 = 0.70$, so $\lambda^2 - 1.7\lambda + 0.7 = (\lambda - 1)(\lambda - 0.7)$. Eigenvalue 1 is guaranteed (rows sum to 1); $\lambda_2 = 0.7$.
> 2. **Stationary distribution**: $\pi P = \pi$ gives $0.9\pi_1 + 0.2\pi_2 = \pi_1$, so $0.1\pi_1 = 0.2\pi_2$, $\pi_1 = 2\pi_2$; with $\pi_1 + \pi_2 = 1$: $\pi = (2/3, 1/3)$. In the long run the gene is on two thirds of the time.
> 3. **Right eigenvectors**: $P\mathbf{1} = \mathbf{1}$ for $\lambda = 1$; for $\lambda = 0.7$, $(P - 0.7I)v = 0$ reads $0.2v_1 + 0.1v_2 = 0$, so $v = (1, -2)$.
> 4. **Speed**: any starting distribution differs from $\pi$ by a multiple of the left eigenvector for 0.7, which is multiplied by 0.7 each hour. After 10 hours, $0.7^{10} = 0.028$: a cell that started "off" is on with probability $\tfrac23(1 - 0.7^{10}) = 0.648$. The **relaxation time** $-1/\ln 0.7 \approx 2.8$ hours is the time scale on which the chain forgets its state ([[Diagonalization]] computes $P^k$ in closed form).
> 5. **Check**: $\lambda_1 + \lambda_2 = 1.7 = \operatorname{tr} P$ and $\lambda_1\lambda_2 = 0.7 = \det P$; `np.linalg.eigvals(P)` returns `[1. +0.j 0.7+0.j]`.

## Common misconceptions

> [!warning] "An eigenvector is a specific vector"
> It is a direction: any nonzero multiple of an eigenvector is an eigenvector. Software normalizes to length 1 but the sign is arbitrary, which is why PC1 of the same data can point "up" in one tool and "down" in another. Compare loadings up to sign.

> [!warning] "The stationary distribution is an eigenvector of $P$"
> With rows summing to 1, the right eigenvector of $P$ for $\lambda = 1$ is the constant vector $\mathbf{1}$, which carries no information. The stationary distribution is a **left** eigenvector: compute `eig(P.T)`, then normalize the entries to sum to 1.

> [!warning] "Real matrices have real eigenvalues"
> Only symmetric ones are guaranteed to. Rotations, and the linearized dynamics of oscillating systems (negative feedback loops, predator-prey models), have complex eigenvalues, whose imaginary part sets the oscillation frequency and whose real part decides stability.

> [!warning] "The characteristic polynomial is how eigenvalues are computed"
> It is how they are *defined* and computed by hand for $n \le 3$. Numerically, the roots of a polynomial are hopelessly sensitive to its coefficients; libraries use the QR algorithm on the matrix itself.

## Exercises

> [!question] Exercise 1 (L2)
> Find the eigenvalues and eigenvectors of $A = \begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix}$ and check them with the trace and the determinant.

> [!success]- Solution
> $\lambda^2 - 7\lambda + 10 = (\lambda - 5)(\lambda - 2)$. For 5: $A - 5I = \begin{pmatrix} -1 & 1 \\ 2 & -2 \end{pmatrix}$, eigenvector $(1, 1)$. For 2: $A - 2I = \begin{pmatrix} 2 & 1 \\ 2 & 1 \end{pmatrix}$, eigenvector $(1, -2)$. Check: $5 + 2 = 7 = \operatorname{tr} A$, $5 \times 2 = 10 = \det A$. NumPy returns the eigenvalues 5 and 2 with unit eigenvectors $(0.7071, 0.7071)$ and $(-0.4472, 0.8944)$, the second being $-(1, -2)/\sqrt5$.

> [!question] Exercise 2 (L2)
> Without computing a polynomial, give the eigenvalues of (a) $P = \tfrac12\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$, (b) $\begin{pmatrix} 3 & 7 & 1 \\ 0 & -1 & 4 \\ 0 & 0 & 2 \end{pmatrix}$, (c) $A^5$ and $A^{-1}$ for the matrix of Exercise 1.

> [!success]- Solution
> (a) $P$ projects onto the line of $(1, 1)$ ($P^2 = P$): eigenvalue 1 along $(1, 1)$, 0 along $(1, -1)$. (b) Triangular: $3, -1, 2$. (c) Same eigenvectors, eigenvalues $5^5 = 3125$ and $2^5 = 32$ for $A^5$, $\tfrac15$ and $\tfrac12$ for $A^{-1}$.

> [!question] Exercise 3 (L2)
> Two genes have covariance matrix $S = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$. Give the principal components, the variance explained by each, and interpret them.

> [!success]- Solution
> Eigenvalues 3 and 1 with eigenvectors $(1, 1)/\sqrt2$ and $(1, -1)/\sqrt2$ (Core). PC1 is the average expression direction (both genes up or both down) and carries $3/4$ of the total variance $\operatorname{tr} S = 4$; PC2 is the contrast between the genes and carries $1/4$. Positively correlated genes make the "move together" direction dominant.

> [!question] Exercise 4 (L3)
> Prove that eigenvectors of a symmetric matrix for distinct eigenvalues are orthogonal, and that its eigenvalues are real.

> [!success]- Solution
> If $Ax = \lambda x$ and $Ay = \mu y$ with $\lambda \ne \mu$: $\lambda\, x^\top y = (Ax)^\top y = x^\top A^\top y = x^\top Ay = \mu\, x^\top y$, so $(\lambda - \mu)x^\top y = 0$ and $x^\top y = 0$. For reality, let $Av = \lambda v$ with possibly complex $v$ and take $\bar v^\top Av$: it equals $\lambda\,\bar v^\top v$, and also, conjugating and using $A$ real symmetric, $\overline{\bar v^\top A v} = v^\top A\bar v = \bar v^\top A v$, so the number is real. Since $\bar v^\top v = \sum |v_i|^2 > 0$ is real, $\lambda$ is real ([[Spectral Theorem]]).

> [!question] Exercise 5 (L3, Python)
> Predict the rate at which power iteration converges for the transition matrix $B = \begin{pmatrix} 0.5 & 0.3 & 0.2 \\ 0.2 & 0.6 & 0.2 \\ 0.1 & 0.2 & 0.7 \end{pmatrix}$ (right multiplication, starting from $e_1$), then measure it.

> [!success]- Solution
> The error along the non-dominant eigenvectors is multiplied by $\lambda_i/\lambda_1$ at each step, so asymptotically by $|\lambda_2/\lambda_1|$.
> ```python
> B = np.array([[0.5, 0.3, 0.2], [0.2, 0.6, 0.2], [0.1, 0.2, 0.7]])
> ev = np.sort(np.abs(np.linalg.eigvals(B)))[::-1]
> x = np.array([1.0, 0.0, 0.0])
> errs = []
> v1 = np.real(np.linalg.eig(B)[1][:, np.argmax(np.abs(np.linalg.eigvals(B)))])
> v1 /= np.linalg.norm(v1) * np.sign(v1[0])
> for k in range(25):
>     x = B @ x
>     x /= np.linalg.norm(x)
>     errs.append(np.linalg.norm(x - v1))
> print("|lambda2/lambda1| =", round(ev[1] / ev[0], 4), " observed error ratios:", [round(float(errs[k + 1] / errs[k]), 4) for k in (5, 10, 20)])
> # |lambda2/lambda1| = 0.5  observed error ratios: [0.4996, 0.5, 0.5]
> ```
> The dominant eigenvalue is 1 (rows sum to 1, eigenvector $\mathbf{1}$) and $|\lambda_2| = 0.5$: each step halves the error, as observed. A chain whose second eigenvalue is close to 1 mixes slowly, and power iteration on it converges slowly for the same reason.

> [!question] Exercise 6 (L3)
> In the toggle-switch linearization, let the mutual repression strength be $a > 0$: $J = \begin{pmatrix} -1 & -a \\ -a & -1 \end{pmatrix}$. For which $a$ is the symmetric steady state stable? Interpret the eigenvectors, and check with $a = 0.5, 1, 2$.

> [!success]- Solution
> $J = -I - aK$ with $K = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$, whose eigenvalues are $+1$ along $(1, 1)$ and $-1$ along $(1, -1)$. So $J$ has $-1 - a$ along $(1, 1)$ (always stable) and $-1 + a$ along $(1, -1)$, negative only for $a < 1$. `np.linalg.eigvalsh` gives $(-1.5, -0.5)$, $(-2, 0)$, $(-3, 1)$ for $a = 0.5, 1, 2$. Weak repression: both genes settle at the symmetric state. Strong repression ($a > 1$): the antisymmetric mode, one gene up and the other down, grows, and the circuit becomes a switch with two asymmetric stable states. The crossing of an eigenvalue through 0 at $a = 1$ is where the qualitative behavior changes ([[Linear Stability Analysis]]).[^strogatz]

## Mastery checklist

- [ ] 1 Recognized: I can state $Av = \lambda v$, say what an eigenvector looks like geometrically, and name the three biological uses (PCA, stationary distributions, stability).
- [ ] 2 Understood: I can compute eigenvalues and eigenvectors of a $2 \times 2$ matrix by hand, check them with trace and determinant, and explain why the stationary distribution is a left eigenvector for eigenvalue 1.
- [ ] 3 Practiced: I computed PCA from a covariance matrix with `eigh`, a stationary distribution with `eig(P.T)`, the stability of a linearized system, and implemented power iteration.
- [ ] 4 Applied: on real data I ran PCA on an expression or genotype matrix and interpreted the explained variances and loadings, or computed the stationary distribution and relaxation time of a chain from [[07-evolution-simulator]] or a substitution model in [[08-phylogenetic-engine]].
- [ ] 5 Explained: I can teach why libraries never use the characteristic polynomial, when eigenvalues are sensitive, why symmetric matrices are special, and how the second eigenvalue sets the speed of convergence.

## References

[^strang]: [[Introduction to Linear Algebra (Strang)]], 6th ed. (2023), treatment of eigenvalues and eigenvectors (characteristic polynomial, trace and determinant, Markov matrices, symmetric matrices, multiplicities).
[^1806]: [[MIT 18.06SC - Linear Algebra]], Unit II "Least Squares, Determinants and Eigenvalues".
[^axler]: [[Linear Algebra Done Right (Axler)]], 4th ed., eigenvalues and eigenvectors (independence of eigenvectors for distinct eigenvalues, eigenspaces).
[^1803]: [[MIT 18.03SC - Differential Equations]], Unit IV "First Order Systems" (eigenvalues of autonomous $2 \times 2$ linear systems and phase portraits).
[^strogatz]: [[Nonlinear Dynamics and Chaos (Strogatz)]], linearization about fixed points and classification by the eigenvalues of the Jacobian (flows and maps).
[^6041]: [[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]], Markov chains (steady-state probabilities as the solution of the balance equations).
[^isl]: [[An Introduction to Statistical Learning (James)]], unsupervised learning (principal components analysis, proportion of variance explained).
[^holmes]: [[Modern Statistics for Modern Biology (Holmes)]], multivariate analysis (PCA of biological data).
[^price]: [[Price 2006 - Principal Components Analysis Corrects for Stratification in Genome-Wide Association Studies]], *Nature Genetics* 38(8):904-909.
[^tb]: [[Numerical Linear Algebra (Trefethen)]], lectures on eigenvalue problems and algorithms (why algorithms must be iterative, power iteration and Rayleigh quotient, the QR algorithm, conditioning of eigenvalues).
