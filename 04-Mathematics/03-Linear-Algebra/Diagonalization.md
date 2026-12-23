---
aliases:
  - Eigendecomposition
  - Eigenvalue Decomposition
  - Diagonalizable Matrix
  - Similar Matrices
  - Matrix Powers
  - Diagonalisation
  - Diagonalisation d'une matrice
tags:
  - type/concept
  - domain/mathematics
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Eigenvalues and Eigenvectors]]"
  - "[[Inverse Matrix]]"
  - "[[Basis and Dimension]]"
  - "[[Linear Independence]]"
  - "[[Matrix Multiplication]]"
related:
  - "[[Spectral Theorem]]"
  - "[[Symmetric Matrix]]"
  - "[[Matrix Exponential]]"
  - "[[Markov Chain]]"
  - "[[Transition Matrix]]"
  - "[[Stationary Distribution]]"
  - "[[Substitution Matrix]]"
  - "[[Nucleotide Substitution Model]]"
  - "[[Jukes-Cantor Model]]"
  - "[[Recurrence Relation]]"
  - "[[Perron-Frobenius Theorem]]"
  - "[[Linear Transformation]]"
  - "[[Singular Value Decomposition]]"
projects:
  - "[[07-evolution-simulator]]"
  - "[[08-phylogenetic-engine]]"
sources:
  - "[[Introduction to Linear Algebra (Strang)]]"
  - "[[MIT 18.06SC - Linear Algebra]]"
  - "[[Linear Algebra Done Right (Axler)]]"
  - "[[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]]"
  - "[[Dayhoff 1978 - A Model of Evolutionary Change in Proteins]]"
  - "[[Molecular Evolution (Yang)]]"
  - "[[Inferring Phylogenies (Felsenstein)]]"
  - "[[Numerical Linear Algebra (Trefethen)]]"
---

# Diagonalization

> [!abstract]
> A matrix with a full set of eigenvectors can be written $A = V\Lambda V^{-1}$: change to eigenvector coordinates, scale each coordinate by its eigenvalue, change back. Powers then cost nothing, $A^k = V\Lambda^kV^{-1}$, which tells where a Markov chain or a substitution process ends up and how fast it gets there.

## Definition

An $n \times n$ matrix $A$ is **diagonalizable** if there is an invertible matrix $V$ and a diagonal matrix $\Lambda$ with

$$A = V\Lambda V^{-1}, \qquad \text{equivalently} \qquad AV = V\Lambda .$$

> [!tip] In plain words
> The matrix $A$ does its work in three simpler steps: switch to better axes with $V^{-1}$, stretch along each axis by the matching number of $\Lambda$, and switch back with $V$. Since $\Lambda$ is zero outside its diagonal, the axes never mix.

Reading $AV = V\Lambda$ column by column gives $Av_i = \lambda_iv_i$: the columns of $V$ are eigenvectors and the diagonal of $\Lambda$ holds the eigenvalues ([[Eigenvalues and Eigenvectors]]). $A$ is diagonalizable exactly when it has $n$ linearly independent eigenvectors, a basis of eigenvectors. This holds whenever the $n$ eigenvalues are distinct, and fails for **defective** matrices such as $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$.[^strang][^1806][^axler] Two matrices $A$ and $B = M^{-1}AM$ are **similar**: they represent the same [[Linear Transformation]] in two bases and share their eigenvalues; diagonalizing means finding the basis in which the map is a pure scaling.

## Why it matters

- **Powers of a transition matrix.** The state distribution of a [[Markov Chain]] after $k$ steps is $p_0P^k$. Diagonalization gives $P^k$ for every $k$ at once, its limit (the [[Stationary Distribution]]) and the rate of convergence, set by the second largest $|\lambda|$.[^6041][^strang]
- **Repeated substitution.** Dayhoff's PAM$n$ matrices are the $n$-th powers of PAM1, obtained by successive multiplication under a Markov model of amino acid replacement ([[Substitution Matrix]]).[^dayhoff] For nucleotides, powering the one-step matrix of the [[Jukes-Cantor Model]] by diagonalization gives the saturation curve in closed form (Core).
- **Functions of matrices.** $f(A) = Vf(\Lambda)V^{-1}$ defines $e^{Qt}$, the substitution probabilities of a [[Nucleotide Substitution Model]] over a branch of length $t$ ([[Matrix Exponential]], [[08-phylogenetic-engine]]).[^yang]
- **Linear recurrences and population models.** $x_{k+1} = Ax_k$ (a [[Recurrence Relation]] in matrix form: age-structured populations, compartment models, the Wright-Fisher chain of [[07-evolution-simulator]]) is solved as $x_k = \sum_i c_i\lambda_i^kv_i$: the dominant eigenvalue is the long-run growth factor and its eigenvector the long-run composition.

## Core (L2)

### Three steps instead of one

To apply $A$ to $x$, write $x$ in the eigenvector basis, $c = V^{-1}x$; scale each coordinate, $\Lambda c$; return to standard coordinates, $V\Lambda c$. Repeating $A$ $k$ times repeats only the middle step:

$$A^k = (V\Lambda V^{-1})(V\Lambda V^{-1})\cdots(V\Lambda V^{-1}) = V\Lambda^kV^{-1}, \qquad \Lambda^k = \operatorname{diag}(\lambda_1^k, \dots, \lambda_n^k).$$

> [!tip] In plain words
> Each $V^{-1}$ meets the $V$ of the next copy and the two cancel, so one change of axes remains at each end. In the middle, raise each stretching factor to the power $k$: a factor 2 applied 10 times is 1024.

```mermaid
flowchart LR
    X["x<br/>(standard coordinates)"] -->|"V⁻¹"| C["c<br/>(eigen-coordinates)"]
    C -->|"Λᵏ: multiply cᵢ by λᵢᵏ"| CK["Λᵏc"]
    CK -->|"V"| AX["Aᵏx = Σ cᵢ λᵢᵏ vᵢ"]
```

The long-run behavior follows from the sizes of the $|\lambda_i|$: components with $|\lambda_i| < 1$ die out, $|\lambda_i| = 1$ persist, $|\lambda_i| > 1$ grow, and the largest $|\lambda_i|$ eventually dominates.[^strang]

### When is a matrix diagonalizable?

| Situation | Diagonalizable? |
|---|---|
| $n$ distinct eigenvalues | always: eigenvectors of distinct eigenvalues are independent[^axler] |
| real symmetric | always, with an orthogonal $V$: $A = Q\Lambda Q^\top$ ([[Spectral Theorem]]) |
| repeated eigenvalue | only if its eigenspace has full dimension (geometric = algebraic multiplicity) |
| $\begin{pmatrix} \lambda & 1 \\ 0 & \lambda \end{pmatrix}$ | never: one eigenvector direction for a double eigenvalue |

Diagonalizability is about eigenvectors, invertibility about eigenvalues: $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ is invertible but not diagonalizable, and $\begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$ is diagonal (so diagonalizable) but singular.[^strang]

### A two-state chain in closed form

For $P = \begin{pmatrix} 1 - a & a \\ b & 1 - b \end{pmatrix}$ ($0 < a + b < 2$), the eigenvalues are 1 and $\lambda_2 = 1 - a - b$ (trace minus 1), with right eigenvectors $(1, 1)$ and $(a, -b)$. Diagonalizing and multiplying out:

$$P^k = \frac{1}{a + b}\begin{pmatrix} b & a \\ b & a \end{pmatrix} + \frac{(1 - a - b)^k}{a + b}\begin{pmatrix} a & -a \\ -b & b \end{pmatrix}.$$

> [!tip] In plain words
> The chances after $k$ steps are a fixed part, the same whatever the starting state, plus a part that fades. With $a = 0.1$ and $b = 0.3$, the fading part is multiplied by 0.6 at each step: after 5 steps, about 8 % of it is left.

The first term has identical rows, the stationary distribution $\pi = \big(\tfrac{b}{a + b}, \tfrac{a}{a + b}\big)$; the second decays like $\lambda_2^k$.[^6041][^strang] For the gene switching on and off of [[Eigenvalues and Eigenvectors#Worked example]] ($a = 0.1$, $b = 0.2$): $\pi = (2/3, 1/3)$ and the deviation shrinks by 0.7 per hour. If $a + b > 1$, $\lambda_2 < 0$ and the chain overshoots, alternating around $\pi$.

### Repeated substitution: Jukes-Cantor in discrete steps

In the Jukes-Cantor model every base is replaced by each of the three others at the same rate.[^yang][^felsenstein] In discrete time, with probability $\alpha$ of changing to each other base per step, the one-step matrix is $M = \alpha J + (1 - 4\alpha)I$, where $J$ is the all-ones $4 \times 4$ matrix. $J$ has eigenvalue 4 along $\mathbf{1}$ and 0 on the 3-dimensional space of vectors summing to 0, so $M$ has eigenvalue 1 (once) and $1 - 4\alpha$ (three times). With the projection $\tfrac14 J$ onto $\mathbf{1}$:

$$M = \tfrac14 J + (1 - 4\alpha)\big(I - \tfrac14 J\big) \quad\Longrightarrow\quad M^k = \tfrac14 J + (1 - 4\alpha)^k\big(I - \tfrac14 J\big),$$

because the two projections are idempotent and multiply to zero. The probability that a site shows the same base after $k$ steps is

$$P_{\text{same}}(k) = \tfrac14 + \tfrac34(1 - 4\alpha)^k,$$

which decays from 1 to the saturation value $\tfrac14$: beyond a certain divergence, two sequences are no more similar than random ones, which is why observed differences must be corrected into distances ([[Jukes-Cantor Model]]). The continuous-time version replaces $(1 - 4\alpha)^k$ by $e^{-4\mu t/3}$, the eigenvalue $-\tfrac43\mu$ of the rate matrix entering through $e^{\lambda t}$ ([[Matrix Exponential]]).[^yang]

> [!tip] In plain words
> Split the table into an even mix, where each base has one chance in four, and what remains. A step leaves the even mix unchanged and multiplies the rest by $1 - 4\alpha$. After many steps only the even mix is left.
>
> With no step, the base is certainly the same: one quarter plus three quarters makes 1. The three quarters fade step after step, while the quarter stays: the chance of a match by luck among four bases. With $\alpha = 0.01$, 10 steps give about 0.75.

## Advanced (L3)

### Defective matrices and Jordan blocks

A defective matrix cannot be diagonalized, but it can be brought to **Jordan form**, block diagonal with blocks $\begin{pmatrix} \lambda & 1 \\ 0 & \lambda \end{pmatrix}$ (and larger analogues).[^strang][^axler] Powers of a block are $\begin{pmatrix} \lambda^k & k\lambda^{k-1} \\ 0 & \lambda^k \end{pmatrix}$: a polynomial factor $k$ appears next to $\lambda^k$. With $\lambda = 1$, $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}^{10} = \begin{pmatrix} 1 & 10 \\ 0 & 1 \end{pmatrix}$ grows linearly although every eigenvalue has modulus 1: eigenvalues alone do not decide growth when eigenvectors are missing.

### Numerical caution

In floating point, `eig` returns a $V$ for any matrix, even a defective one: for $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ its two columns are parallel to working precision and $\kappa(V) \approx 9 \times 10^{15}$ (code below), so $V^{-1}$ is meaningless. More generally, the error of $V\Lambda^kV^{-1}$ grows with the [[Condition Number]] of $V$.[^tb] Practical rules:

- **Symmetric matrices** (and reversible rate matrices after symmetrization, [[Symmetric Matrix#Reversible substitution models]]): use `eigh`; $V$ is orthogonal, $\kappa(V) = 1$, and $V^{-1} = V^\top$.
- **Integer powers**: `np.linalg.matrix_power` uses repeated squarings and multiplications (its docstring says so), about $2\log_2 k$ products at most, with no eigenvectors involved.
- **Matrix exponentials**: `scipy.linalg.expm` uses a Padé approximation with scaling and squaring (per its docstring), which does not require diagonalizability; diagonalization is the method of choice when the same $Q$ is evaluated for many branch lengths $t$, since $V$ is computed once ([[Matrix Exponential]]).

### Functions of a diagonalizable matrix

If $A = V\Lambda V^{-1}$ and $f$ is defined on the eigenvalues, $f(A) = V\operatorname{diag}(f(\lambda_1), \dots, f(\lambda_n))V^{-1}$. Polynomials give back ordinary matrix arithmetic; $f(\lambda) = e^{\lambda t}$ gives $e^{At}$, the solution operator of $\dot x = Ax$; $f(\lambda) = \lambda^{1/2}$ gives a matrix square root, for example a transition matrix for half a step (meaningful only if the result has nonnegative entries). The [[Singular Value Decomposition]] plays the same role for rectangular or non-diagonalizable matrices, with two orthogonal bases instead of one.

## Mathematical representation

- $A = V\Lambda V^{-1}$, $V = [v_1 \cdots v_n]$ invertible, $\Lambda = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$, $Av_i = \lambda_iv_i$.
- **Spectral sum**: with $u_i^\top$ the rows of $V^{-1}$ (left eigenvectors, $u_i^\top v_j = \delta_{ij}$), $A = \sum_i \lambda_i v_iu_i^\top$ and $A^k = \sum_i \lambda_i^k v_iu_i^\top$. For an irreducible, aperiodic stochastic $P$, $\lambda_1 = 1$, $v_1 = \mathbf{1}$, $u_1 = \pi$, $|\lambda_i| < 1$ for $i \ge 2$, so $P^k \to \mathbf{1}\pi$ with error $O(|\lambda_2|^k)$ ([[Perron-Frobenius Theorem]]).[^6041][^strang]
- **Linear recurrence**: $x_{k+1} = Ax_k \Rightarrow x_k = \sum_i c_i\lambda_i^kv_i$ with $c = V^{-1}x_0$; if $|\lambda_1| > |\lambda_i|$ for $i \ge 2$, $x_k/\lambda_1^k \to c_1v_1$.
- **Similarity invariants**: $B = M^{-1}AM$ has the same characteristic polynomial, hence the same eigenvalues, trace and determinant.
- **Functions**: $f(A) = Vf(\Lambda)V^{-1}$; in particular $e^{At} = Ve^{\Lambda t}V^{-1}$.

## Computational representation

```python
import numpy as np
P = np.array([[0.9, 0.1], [0.2, 0.8]])                # gene on/off per hour (invented)
lam, V = np.linalg.eig(P)
lam, V = np.real(lam), np.real(V)
Vinv = np.linalg.inv(V)
print(lam, np.allclose(V @ np.diag(lam) @ Vinv, P))
for k in (1, 5, 20):
    Pk = V @ np.diag(lam ** k) @ Vinv                 # A^k = V Lambda^k V^-1
    print(k, Pk.round(4).tolist(), np.allclose(Pk, np.linalg.matrix_power(P, k)))

def jc_step(alpha):
    """One step of a discrete Jukes-Cantor chain: each other base with probability alpha."""
    return np.full((4, 4), alpha) + np.eye(4) * (1 - 4 * alpha)

M = jc_step(0.01)
w, Q = np.linalg.eigh(M)                              # symmetric: orthonormal eigenvectors
print(w.round(6))
for k in (10, 100, 1000):
    Mk = Q @ np.diag(w ** k) @ Q.T                    # V^-1 = V^T for an orthogonal V
    same = 0.25 + 0.75 * (1 - 4 * 0.01) ** k          # closed form (Core)
    print(k, round(Mk[0, 0], 6), round(same, 6), np.allclose(Mk, np.linalg.matrix_power(M, k)))

D = np.array([[1.0, 1.0], [0.0, 1.0]])
w, V = np.linalg.eig(D)
print(np.real(w), np.real(V), f"cond(V) = {np.linalg.cond(np.real(V)):.1e}")
print(np.linalg.matrix_power(D, 10))

from scipy.linalg import expm
mu = 1.0                                              # JC69 rate matrix: off-diagonal mu/3 (time in expected substitutions)
Qrate = np.full((4, 4), mu / 3) - np.eye(4) * (4 * mu / 3)
w, U = np.linalg.eigh(Qrate)
t = 0.3
Pt = U @ np.diag(np.exp(w * t)) @ U.T                 # f(A) = V f(Lambda) V^-1 with f = exp(t .)
print(w.round(6), Pt[0].round(6), np.allclose(Pt, expm(Qrate * t)))
```

```text
[1.  0.7] True
1 [[0.9, 0.1], [0.2, 0.8]] True
5 [[0.7227, 0.2773], [0.5546, 0.4454]] True
20 [[0.6669, 0.3331], [0.6661, 0.3339]] True
[0.96 0.96 0.96 1.  ]
10 0.748624 0.748624 True
100 0.262653 0.262653 True
1000 0.25 0.25 True
[1. 1.] [[ 1.00000000e+00 -1.00000000e+00]
 [ 0.00000000e+00  2.22044605e-16]] cond(V) = 9.0e+15
[[ 1. 10.]
 [ 0.  1.]]
[-1.333333 -1.333333 -1.333333  0.      ] [0.75274 0.08242 0.08242 0.08242] True
```

After 20 hours both rows of $P^{20}$ are within $10^{-3}$ of $\pi = (2/3, 1/3)$, as $0.7^{20} \approx 8 \times 10^{-4}$ predicts. The Jukes-Cantor powers match the closed form and saturate at $\tfrac14$. For the defective matrix, `eig` returns two eigenvectors that differ only by $2 \times 10^{-16}$ in one entry. The last line is $P(0.3) = e^{0.3Q}$ for JC69: $P_{\text{same}} = \tfrac14 + \tfrac34e^{-0.4} = 0.75274$.

## Worked example

> [!example] Diagonalize a chain and read its future (invented rates)
> Take the gene switching model $P = \begin{pmatrix} 0.9 & 0.1 \\ 0.2 & 0.8 \end{pmatrix}$ (rows: from on, from off), observed hourly.
> 1. **Eigenpairs**: $\lambda_1 = 1$ with $v_1 = (1, 1)$; $\lambda_2 = 0.7$ with $v_2 = (1, -2)$ ([[Eigenvalues and Eigenvectors#Worked example]]).
> 2. **Factor**: $V = \begin{pmatrix} 1 & 1 \\ 1 & -2 \end{pmatrix}$, $\det V = -3$, $V^{-1} = \tfrac13\begin{pmatrix} 2 & 1 \\ 1 & -1 \end{pmatrix}$. The first row of $V^{-1}$, $(2/3, 1/3)$, is the stationary distribution: the left eigenvector paired with $v_1 = \mathbf{1}$.
> 3. **Powers**: $P^k = V\begin{pmatrix} 1 & 0 \\ 0 & 0.7^k \end{pmatrix}V^{-1} = \begin{pmatrix} \tfrac23 + \tfrac13 0.7^k & \tfrac13 - \tfrac13 0.7^k \\ \tfrac23 - \tfrac23 0.7^k & \tfrac13 + \tfrac23 0.7^k \end{pmatrix}$, the closed form of the Core with $a = 0.1$, $b = 0.2$.
> 4. **Read the future**: after 5 hours, a cell that started on is still on with probability $\tfrac23 + \tfrac13(0.168) = 0.7227$, and one that started off is on with probability $\tfrac23(1 - 0.168) = 0.5546$ (the code prints these values). To be within 1 % of $\pi$, we need $\tfrac23 \cdot 0.7^k < 0.01$, i.e. $k > \ln(0.015)/\ln(0.7) = 11.8$: 12 hours.
> 5. **Interpretation**: the time scale of memory is set by $\lambda_2$ alone; doubling both switching rates ($a = 0.2$, $b = 0.4$) keeps $\pi$ but makes $\lambda_2 = 0.4$, and the chain forgets in about 5 hours instead of 12.

## Common misconceptions

> [!warning] "Every square matrix can be diagonalized"
> Defective matrices cannot (Advanced), and software will still return an eigenvector matrix, nearly singular. Check $\kappa(V)$, or use `eigh` when the matrix is symmetric.

> [!warning] "Diagonalizable means invertible" (or the reverse)
> Independent eigenvectors and nonzero eigenvalues are unrelated conditions: $\operatorname{diag}(1, 0)$ is diagonalizable and singular, $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ invertible and not diagonalizable.

> [!warning] "Eigenvalues inside the unit circle mean $A^k x$ shrinks at every step"
> They guarantee $A^k x \to 0$ eventually. With nearly parallel eigenvectors (large $\kappa(V)$), or a Jordan block, $\lVert A^kx \rVert$ can first grow by a large factor before decaying: transient amplification that the eigenvalues alone do not show.

## Exercises

> [!question] Exercise 1 (L2)
> Diagonalize $A = \begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix}$ (eigenvalues 5 and 2, eigenvectors $(1, 1)$ and $(1, -2)$) and compute $A^3$ from the factorization.

> [!success]- Solution
> $V = \begin{pmatrix} 1 & 1 \\ 1 & -2 \end{pmatrix}$, $V^{-1} = \tfrac13\begin{pmatrix} 2 & 1 \\ 1 & -1 \end{pmatrix}$. $V\Lambda^3 = \begin{pmatrix} 125 & 8 \\ 125 & -16 \end{pmatrix}$, and multiplying by $V^{-1}$: $A^3 = \begin{pmatrix} (250 + 8)/3 & (125 - 8)/3 \\ (250 - 16)/3 & (125 + 16)/3 \end{pmatrix} = \begin{pmatrix} 86 & 39 \\ 78 & 47 \end{pmatrix}$. Check: `V @ np.diag([125.0, 8.0]) @ np.linalg.inv(V)` and `np.linalg.matrix_power(A, 3)` both give `[[86, 39], [78, 47]]`; also $\operatorname{tr} A^3 = 133 = 125 + 8$.

> [!question] Exercise 2 (L2)
> Which of these are diagonalizable: $\begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$, $\begin{pmatrix} 2 & 0 \\ 0 & 2 \end{pmatrix}$, $\begin{pmatrix} 1 & 2 \\ 0 & 3 \end{pmatrix}$, $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$?

> [!success]- Solution
> (1) No: double eigenvalue 2, and $A - 2I = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ has a one-dimensional null space. (2) Yes: already diagonal, every vector is an eigenvector. (3) Yes: distinct eigenvalues 1 and 3. (4) Yes: symmetric, eigenvalues $\pm 1$ with orthogonal eigenvectors $(1, 1)$ and $(1, -1)$.

> [!question] Exercise 3 (L2)
> For the two-state chain $P = \begin{pmatrix} 1 - a & a \\ b & 1 - b \end{pmatrix}$, verify the closed form of $P^k$ at $k = 0$ and $k = 1$, and give $\lim_{k\to\infty}P^k$. What happens when $a = b = 1$?

> [!success]- Solution
> At $k = 0$: $\frac{1}{a + b}\begin{pmatrix} b + a & a - a \\ b - b & a + b \end{pmatrix} = I$. At $k = 1$: the $(1, 1)$ entry is $\frac{b + a(1 - a - b)}{a + b} = \frac{(a + b)(1 - a)}{a + b} = 1 - a$, and similarly for the others. If $|1 - a - b| < 1$ the second term vanishes and $P^k \to \frac{1}{a + b}\begin{pmatrix} b & a \\ b & a \end{pmatrix}$. With $a = b = 1$, $\lambda_2 = -1$: the chain alternates deterministically between the two states, $P^k$ oscillates between $P$ and $I$, and there is no limit, although $\pi = (\tfrac12, \tfrac12)$ is still stationary (a periodic chain, [[Markov Chain]]).

> [!question] Exercise 4 (L3)
> Using the discrete Jukes-Cantor result $P_{\text{same}}(k) = \tfrac14 + \tfrac34(1 - 4\alpha)^k$, express the expected number of substitutions per site in terms of the observed proportion $p$ of differing sites when $\alpha$ is small, and explain why the correction is needed.

> [!success]- Solution
> $p = 1 - P_{\text{same}} = \tfrac34\big(1 - (1 - 4\alpha)^k\big)$, so $(1 - 4\alpha)^k = 1 - \tfrac43p$ and $k\ln(1 - 4\alpha) = \ln(1 - \tfrac43p)$. The expected number of substitutions per site is $d = 3\alpha k$; for small $\alpha$, $\ln(1 - 4\alpha) \approx -4\alpha$, so $d \approx -\tfrac34\ln\big(1 - \tfrac43p\big)$, the Jukes-Cantor distance ([[Jukes-Cantor Model]]). Because the eigenvalue $1 - 4\alpha$ is raised to the power $k$, $p$ saturates at $\tfrac34$ while $d$ keeps growing: multiple substitutions at one site hide each other, and $p$ underestimates divergence more and more.[^yang][^felsenstein]

> [!question] Exercise 5 (L3, Python)
> A toy two-stage population (juveniles, adults; invented rates): each adult produces 2 juveniles per year, half of the juveniles survive to adulthood, half of the adults survive. Find the long-run growth factor and stage distribution, and check them by iterating from 100 juveniles.

> [!success]- Solution
> $x_{k+1} = Lx_k$ with $L = \begin{pmatrix} 0 & 2 \\ 0.5 & 0.5 \end{pmatrix}$; $\lambda^2 - 0.5\lambda - 1 = 0$ gives $\lambda = 1.2808$ and $-0.7808$.
> ```python
> L = np.array([[0.0, 2.0], [0.5, 0.5]])                # juveniles, adults (invented rates)
> w, V = np.linalg.eig(L)
> w, V = np.real(w), np.real(V)
> i = np.argmax(w)
> stage = V[:, i] / V[:, i].sum()
> print(w.round(4), stage.round(4))
> x = np.array([100.0, 0.0])                             # start with 100 juveniles
> for k in (5, 20):
>     xk = np.linalg.matrix_power(L, k) @ x
>     print(k, xk.round(1), (xk / xk.sum()).round(4), round(xk.sum() / (np.linalg.matrix_power(L, k - 1) @ x).sum(), 4))
> # [-0.7808  1.2808] [0.6096 0.3904]
> # 5 [112.5  90.6] [0.5538 0.4462] 1.1207
> # 20 [5343.6 3421.5] [0.6096 0.3904] 1.2809
> ```
> The population grows by 28 % per year in the long run, with 61 % juveniles. After 5 years the negative eigenvalue still makes the composition oscillate ($|{-0.7808}/1.2808|^5 \approx 0.08$); after 20 years ($\approx 5 \times 10^{-5}$) only the dominant mode is visible.

> [!question] Exercise 6 (L3)
> Prove by induction that $\begin{pmatrix} \lambda & 1 \\ 0 & \lambda \end{pmatrix}^k = \begin{pmatrix} \lambda^k & k\lambda^{k-1} \\ 0 & \lambda^k \end{pmatrix}$, and deduce that with $|\lambda| < 1$ the powers still tend to 0, but can first grow.

> [!success]- Solution
> True for $k = 1$. If true for $k$, multiplying by the block gives $\begin{pmatrix} \lambda^{k+1} & \lambda^k + k\lambda^k \\ 0 & \lambda^{k+1} \end{pmatrix}$, the formula for $k + 1$. For $|\lambda| < 1$, $k|\lambda|^{k-1} \to 0$ (the exponential beats the linear factor), so the powers vanish. But for $\lambda = 0.95$ the corner entry $k \cdot 0.95^{k-1}$ rises to about 7.5 at $k = 19$ and $20$ before decaying: a transient that no eigenvalue reveals.

## Mastery checklist

- [ ] 1 Recognized: I can state $A = V\Lambda V^{-1}$, say what $V$ and $\Lambda$ contain, and why it makes $A^k$ easy.
- [ ] 2 Understood: I can diagonalize a $2 \times 2$ matrix by hand, decide whether a matrix is diagonalizable, and derive the closed form of $P^k$ for a two-state chain.
- [ ] 3 Practiced: I computed matrix powers and $e^{Qt}$ through `eigh`/`eig`, matched `matrix_power` and `expm`, and derived the Jukes-Cantor saturation curve.
- [ ] 4 Applied: I used diagonalization on a real transition or rate matrix (the Wright-Fisher chain of [[07-evolution-simulator]], a substitution model in [[08-phylogenetic-engine]]) to obtain long-run probabilities and relaxation times.
- [ ] 5 Explained: I can teach defective matrices and Jordan blocks, why $\kappa(V)$ matters numerically, transient growth, and when to prefer repeated squaring, `expm` or the symmetric eigensolver.

## References

[^strang]: [[Introduction to Linear Algebra (Strang)]], 6th ed. (2023), treatment of diagonalization, powers $A^k$, Markov matrices, similar matrices and the Jordan form.
[^1806]: [[MIT 18.06SC - Linear Algebra]], Unit II "Least Squares, Determinants and Eigenvalues" (diagonalization and powers of $A$).
[^axler]: [[Linear Algebra Done Right (Axler)]], 4th ed., eigenvalues and eigenvectors (conditions for diagonalizability, independence of eigenvectors, generalized eigenvectors).
[^6041]: [[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]], Markov chains (n-step transition probabilities, steady-state behavior, periodicity).
[^dayhoff]: [[Dayhoff 1978 - A Model of Evolutionary Change in Proteins]], *Atlas of Protein Sequence and Structure* 5(3):345-352.
[^yang]: [[Molecular Evolution (Yang)]], models of nucleotide substitution (Jukes-Cantor model, transition probabilities from the rate matrix, correction for multiple hits).
[^felsenstein]: [[Inferring Phylogenies (Felsenstein)]], models of DNA evolution (Jukes-Cantor model and distance).
[^tb]: [[Numerical Linear Algebra (Trefethen)]], lectures on eigenvalue problems (conditioning of eigenvalue computations and of the eigenvector basis).
