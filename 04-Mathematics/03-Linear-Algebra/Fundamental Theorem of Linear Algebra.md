---
aliases:
  - Four Fundamental Subspaces
  - Four Subspaces
  - Rank-Nullity Theorem
  - Column Space
  - Null Space
  - Row Space
  - Left Null Space
  - Kernel and Image
  - Théorème fondamental de l'algèbre linéaire
  - Théorème du rang
tags:
  - type/concept
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Vector Space]]"
  - "[[Basis and Dimension]]"
  - "[[Matrix Rank]]"
  - "[[Dot Product]]"
  - "[[Gaussian Elimination]]"
related:
  - "[[Linear Independence]]"
  - "[[Linear Transformation]]"
  - "[[Orthogonal Projection]]"
  - "[[Least Squares]]"
  - "[[Singular Value Decomposition]]"
  - "[[Stoichiometric Matrix]]"
  - "[[Flux Balance Analysis]]"
  - "[[Metabolic Network]]"
  - "[[Metabolism]]"
  - "[[Cofactor]]"
  - "[[Design Matrix]]"
projects: []
sources:
  - "[[Introduction to Linear Algebra (Strang)]]"
  - "[[MIT 18.06SC - Linear Algebra]]"
  - "[[Linear Algebra Done Right (Axler)]]"
  - "[[Orth 2010 - What Is Flux Balance Analysis]]"
  - "[[Famili 2003 - The Convex Basis of the Left Null Space of the Stoichiometric Matrix Leads to the Definition of Metabolically Meaningful Pools]]"
---

# Fundamental Theorem of Linear Algebra

> [!abstract]
> Every $m \times n$ matrix of rank $r$ comes with four subspaces: the column space and the left null space split the output space $\mathbb{R}^m$ into perpendicular pieces of dimensions $r$ and $m - r$; the row space and the null space split the input space $\mathbb{R}^n$ into pieces of dimensions $r$ and $n - r$. For a metabolic network, the null space holds the steady-state fluxes and the left null space the conserved pools.

## Definition

For $A \in \mathbb{R}^{m \times n}$ of rank $r$, the **four fundamental subspaces** are:[^strang][^1806]

| Subspace | Definition | Lives in | Dimension |
|---|---|---|---|
| column space $C(A)$ (range, image) | all $Ax$ | $\mathbb{R}^m$ | $r$ |
| null space $N(A)$ (kernel) | all $x$ with $Ax = 0$ | $\mathbb{R}^n$ | $n - r$ |
| row space $C(A^\top)$ | all combinations of the rows | $\mathbb{R}^n$ | $r$ |
| left null space $N(A^\top)$ | all $y$ with $A^\top y = 0$, i.e. $y^\top A = 0$ | $\mathbb{R}^m$ | $m - r$ |

The **Fundamental Theorem of Linear Algebra**, in the form taught in Strang's course and textbook, has two parts.[^strang] **Part 1 (dimensions):** the dimensions are as in the table; in particular $\dim C(A) + \dim N(A) = n$ (the rank-nullity theorem, true for any linear map on a finite-dimensional space[^axler]). **Part 2 (orthogonality):** in $\mathbb{R}^n$ the null space is the orthogonal complement of the row space, and in $\mathbb{R}^m$ the left null space is the orthogonal complement of the column space.

## Why it matters

- **Steady states of a metabolic network.** With $S$ the stoichiometric matrix (metabolites × reactions) and $v$ the flux vector, a steady state satisfies $Sv = 0$:[^orth] the steady-state fluxes are exactly $N(S)$, a space of dimension $n - r$. [[Flux Balance Analysis]] then picks one point of this space, under flux bounds, by optimizing an objective.[^orth] ([[Stoichiometric Matrix]])
- **Conserved pools.** Concentrations change as $\dot x = Sv$. For $\ell$ in the left null space, $\frac{d}{dt}(\ell^\top x) = \ell^\top S v = 0$ for every flux $v$: the combination $\ell^\top x$ is constant in time. Famili and Palsson read the left null space of $S$ this way, as the metabolite pools that stay constant, and used a nonnegative basis of it to define biochemically meaningful pools such as cofactor pools.[^famili] $\mathrm{NAD^+} + \mathrm{NADH}$ is the textbook example ([[Cofactor]], [[Metabolism]]).
- **Regression.** Fitted values lie in $C(X)$ and residuals in $N(X^\top)$, the orthogonal complement: that is the content of the normal equations $X^\top(y - X\hat\beta) = 0$ ([[Least Squares]], [[Orthogonal Projection]]). The combinations of coefficients that data can estimate are those in the row space of the design ([[Design Matrix]], [[Linear Independence#What can still be estimated]]).
- **Consistency checks.** $Ax = b$ is solvable exactly when $b$ is orthogonal to the left null space (Core). A measured rate vector that violates a conservation relation cannot come from any flux distribution: it signals a measurement or model error.

## Core (L2)

### Bases by elimination

Reduce $A$ to its reduced row echelon form $R$ ([[Gaussian Elimination]], [[Basis and Dimension]]).

- $C(A)$: the pivot columns **of $A$** ($r$ of them).
- $N(A)$: one special solution per free column ($n - r$ of them).
- $C(A^\top)$: the $r$ nonzero rows of $R$. Row operations combine rows, so they do not change the row space.[^strang]
- $N(A^\top)$: the special solutions of $A^\top y = 0$ ($m - r$ of them); each one is a combination of rows of $A$ that gives the zero row.

### The big picture

![[four-fundamental-subspaces.svg]]

Every $x \in \mathbb{R}^n$ splits uniquely as $x = x_r + x_n$ with $x_r$ in the row space and $x_n$ in the null space. Since $Ax_n = 0$, $Ax = Ax_r$: only the row-space part matters to $A$. Restricted to the row space, $A$ is one-to-one onto the column space (Exercise 5).[^strang]

### Part 2: why the pairs are perpendicular

If $Ax = 0$, each row $a_i^\top$ of $A$ satisfies $a_i^\top x = 0$: $x$ is orthogonal to every row, hence to every combination of rows. So $N(A) \perp C(A^\top)$, and since the dimensions add up to $n$, each is the whole orthogonal complement of the other. Applying the same argument to $A^\top$ gives $N(A^\top) \perp C(A)$ in $\mathbb{R}^m$.[^strang]

### Solvability (Fredholm alternative)

$$Ax = b \text{ has a solution} \iff b \in C(A) \iff y^\top b = 0 \text{ for every } y \in N(A^\top).$$

> [!tip] In plain words
> Three ways to say the same thing: the system can be solved, $b$ is a mix of the columns of $A$, and $b$ passes every test $y$. If the second row is twice the first, the second number of $b$ must be twice the first.

One direction is one line: if $b = Ax$ and $A^\top y = 0$, then $y^\top b = y^\top Ax = (A^\top y)^\top x = 0$. The other follows from Part 2. So the left null space lists the **conditions** that a right-hand side must meet: $m - r$ independent checks.

### A toy network with a cofactor

Four metabolites ($A$, $B$, $\mathrm{NAD^+}$, $\mathrm{NADH}$) and four reactions (invented network): $v_1$ uptake of $A$; $v_2$: $A + \mathrm{NAD^+} \to B + \mathrm{NADH}$; $v_3$: $\mathrm{NADH} \to \mathrm{NAD^+}$ (reoxidation); $v_4$ secretion of $B$.

$$S = \begin{pmatrix} 1 & -1 & 0 & 0 \\ 0 & 1 & 0 & -1 \\ 0 & -1 & 1 & 0 \\ 0 & 1 & -1 & 0 \end{pmatrix} \begin{matrix} A \\ B \\ \mathrm{NAD^+} \\ \mathrm{NADH} \end{matrix}$$

> [!tip] In plain words
> Read each column as one reaction: −1 for what it uses up, +1 for what it makes. Read each row as the account of one molecule: the last row says that reaction 2 makes NADH and reaction 3 uses it up.

The $\mathrm{NADH}$ row is minus the $\mathrm{NAD^+}$ row, so $r = 3$ for $m = n = 4$.

| Subspace | Dimension | Basis | Meaning |
|---|---|---|---|
| $N(S)$ | $4 - 3 = 1$ | $(1, 1, 1, 1)$ | the only steady state: every reaction at the same rate |
| $N(S^\top)$ | $4 - 3 = 1$ | $(0, 0, 1, 1)$ | $[\mathrm{NAD^+}] + [\mathrm{NADH}]$ is conserved |
| $C(S)$ | 3 | pivot columns 1-3 | reachable rates $\dot x$: all with $\dot x_{\mathrm{NAD^+}} + \dot x_{\mathrm{NADH}} = 0$ |
| $C(S^\top)$ | 3 | nonzero rows of $R$ | flux combinations that change some concentration |

The rate vector $\dot x = (0, 0, 1, 0)$ ("NAD⁺ accumulates, nothing else changes") fails the check $y = (0, 0, 1, 1)$: $y^\top \dot x = 1 \ne 0$, so no flux vector produces it.

## Advanced (L3)

### Orthonormal bases from the SVD

Elimination gives bases, but not orthonormal ones. The singular value decomposition $A = U\Sigma V^\top$ gives all four at once: the first $r$ columns of $V$ span the row space and the last $n - r$ the null space; the first $r$ columns of $U$ span the column space and the last $m - r$ the left null space ([[Singular Value Decomposition]]).[^strang] Orthonormal bases make projections simple, $P = QQ^\top$ ([[Orthogonal Projection]]), and they are what numerical code returns (Computational representation).

### Minimum-norm solutions

When $Ax = b$ has infinitely many solutions $x_p + N(A)$, exactly one of them lies in the row space: it is the solution of smallest norm, since any null-space component only adds length (Pythagoras). The same holds for least squares with a rank-deficient matrix: the pseudoinverse returns the minimum-norm least-squares solution, which lies in $C(A^\top)$ ([[Least Squares#Advanced (L3)]]).

### From subspaces to cones

Real networks have irreversible reactions, $v_j \ge 0$, and capacity bounds. The feasible steady states are then the part of $N(S)$ inside these bounds, a convex set rather than a subspace, and FBA optimizes a linear objective over it ([[Linear Programming]]).[^orth] The left null space has the same twist: a linear basis can mix signs, while Famili and Palsson used a **convex** (nonnegative) basis so that each pool is a positive sum of metabolites, and classified pools into elements and moieties, moieties carried by internal cofactors, and cofactors alone.[^famili] Exercise 4 shows a null-space basis vector that runs an irreversible reaction backwards.

## Mathematical representation

For $A \in \mathbb{R}^{m \times n}$ with $\operatorname{rank} A = r$:

$$C(A) = \{Ax : x \in \mathbb{R}^n\}, \quad N(A) = \{x : Ax = 0\}, \quad C(A^\top) = \{A^\top y : y \in \mathbb{R}^m\}, \quad N(A^\top) = \{y : A^\top y = 0\}.$$

> [!tip] In plain words
> $C(A)$ gathers everything the matrix can output, and $N(A)$ every input that it turns into zero. The other two are the same ideas for the flipped matrix $A^\top$, whose columns are the rows of $A$.

- **Part 1.** $\dim C(A) = \dim C(A^\top) = r$, $\dim N(A) = n - r$, $\dim N(A^\top) = m - r$.
- **Part 2.** $N(A) = C(A^\top)^\perp$ and $N(A^\top) = C(A)^\perp$, so $\mathbb{R}^n = C(A^\top) \oplus N(A)$ and $\mathbb{R}^m = C(A) \oplus N(A^\top)$, orthogonal direct sums ([[Vector Space#Advanced (L3)]]).
- **Fredholm.** $b \in C(A) \iff b \perp N(A^\top)$.
- **Metabolic reading.** $\dot x = Sv$; steady states $N(S)$; conserved pools $\ell \in N(S^\top)$ with $\ell^\top x(t) = \ell^\top x(0)$.[^orth][^famili]

## Computational representation

Exact bases by elimination, then orthonormal bases by the SVD.

```python
from fractions import Fraction

def rref(M):
    """Reduced row echelon form in exact arithmetic; returns (R, pivot columns)."""
    R = [[Fraction(a) for a in row] for row in M]
    m, n = len(R), len(R[0])
    pivots, r = [], 0
    for c in range(n):
        p = next((i for i in range(r, m) if R[i][c] != 0), None)
        if p is None:
            continue
        R[r], R[p] = R[p], R[r]
        R[r] = [a / R[r][c] for a in R[r]]
        for i in range(m):
            if i != r and R[i][c] != 0:
                f = R[i][c]
                R[i] = [a - f * b for a, b in zip(R[i], R[r])]
        pivots.append(c)
        r += 1
        if r == m:
            break
    return R, pivots

def null_space(A):
    """One special solution per free column."""
    R, pivots = rref(A)
    n = len(A[0])
    basis = []
    for f in (j for j in range(n) if j not in pivots):
        x = [Fraction(0)] * n
        x[f] = Fraction(1)
        for i, p in enumerate(pivots):
            x[p] = -R[i][f]
        basis.append(x)
    return basis

def four_subspaces(A):
    """Bases of C(A), N(A), C(A^T) and N(A^T), from elimination."""
    R, pivots = rref(A)
    At = [list(col) for col in zip(*A)]
    return {"C(A)": [[row[j] for row in A] for j in pivots],
            "N(A)": null_space(A),
            "C(A^T)": [R[i] for i in range(len(pivots))],
            "N(A^T)": null_space(At)}

fmt = lambda vs: [[str(v) for v in vec] for vec in vs]

# Toy network (invented). Rows: A, B, NAD+, NADH. Columns: v1 uptake of A,
# v2 A + NAD+ -> B + NADH, v3 NADH -> NAD+ (reoxidation), v4 secretion of B.
S = [[1, -1, 0, 0],
     [0, 1, 0, -1],
     [0, -1, 1, 0],
     [0, 1, -1, 0]]
for name, basis in four_subspaces(S).items():
    print(name, len(basis), fmt(basis))

import numpy as np

A = np.array(S, dtype=float)
U, s, Vt = np.linalg.svd(A)
r = int(np.sum(s > 1e-10 * s[0]))
row, null = Vt[:r], Vt[r:]                     # orthonormal bases of C(A^T) and N(A)
col, left = U[:, :r], U[:, r:]                 # orthonormal bases of C(A) and N(A^T)
print(r, np.allclose(A @ null.T, 0), np.allclose(left.T @ A, 0))
print(np.allclose(row @ null.T, 0), np.allclose(col.T @ left, 0))
print((null[0] / null[0][0]).round(6), (left[:, 0] / left[2, 0]).round(6) + 0.0)

x = np.array([3.0, 1.0, 2.0, 0.0])             # an arbitrary flux vector
x_n = null.T @ (null @ x)                       # component in N(A)
x_r = x - x_n                                   # component in the row space
print(x_n.round(3), x_r.round(3), np.allclose(A @ x, A @ x_r), round(x_r @ x_n, 12))
```

```text
C(A) 3 [['1', '0', '0', '0'], ['-1', '1', '-1', '1'], ['0', '0', '1', '-1']]
N(A) 1 [['1', '1', '1', '1']]
C(A^T) 3 [['1', '0', '0', '-1'], ['0', '1', '0', '-1'], ['0', '0', '1', '-1']]
N(A^T) 1 [['0', '0', '1', '1']]
3 True True
True True
[1. 1. 1. 1.] [0. 0. 1. 1.]
[1.5 1.5 1.5 1.5] [ 1.5 -0.5  0.5 -1.5] True 0.0
```

The SVD bases, rescaled, are the same lines as the exact ones. The flux vector $(3, 1, 2, 0)$ splits into a steady-state part $(1.5, 1.5, 1.5, 1.5)$, invisible to $S$, and a row-space part that alone determines the concentration changes; the two parts are orthogonal.

## Worked example

> [!example] Four subspaces of a small matrix, by hand
> $A = \begin{pmatrix} 1 & 2 \\ 2 & 4 \\ 3 & 6 \end{pmatrix}$, $m = 3$, $n = 2$.
> 1. **Rank.** Column 2 is twice column 1: one pivot, $r = 1$.
> 2. **Column space** (in $\mathbb{R}^3$, dimension 1): the line through $(1, 2, 3)$.
> 3. **Null space** (in $\mathbb{R}^2$, dimension $2 - 1 = 1$): $x_1 + 2x_2 = 0$, the line through $(-2, 1)$.
> 4. **Row space** (in $\mathbb{R}^2$, dimension 1): the line through $(1, 2)$. Check Part 2: $(1, 2) \cdot (-2, 1) = 0$.
> 5. **Left null space** (in $\mathbb{R}^3$, dimension $3 - 1 = 2$): $y_1 + 2y_2 + 3y_3 = 0$, the plane spanned by $(-2, 1, 0)$ and $(-3, 0, 1)$, perpendicular to $(1, 2, 3)$.
> 6. **Count.** $1 + 1 = 2 = n$ and $1 + 2 = 3 = m$.
> 7. **Solvability.** $Ax = b$ is solvable exactly when $b \perp (-2, 1, 0)$ and $b \perp (-3, 0, 1)$: $b_2 = 2b_1$ and $b_3 = 3b_1$, two conditions for $m - r = 2$.

## Common misconceptions

> [!warning] "The null space and the column space are complements of each other"
> They do not even live in the same space when $m \ne n$: $N(A) \subset \mathbb{R}^n$, $C(A) \subset \mathbb{R}^m$. The complementary pairs are (row space, null space) in the input space and (column space, left null space) in the output space.

> [!warning] "Row operations preserve the column space"
> They preserve the row space and the null space, not the column space. Read the basis of $C(A)$ from the pivot columns of $A$ itself.

> [!warning] "Any vector of $N(S)$ is a possible flux distribution"
> $N(S)$ is the set of balanced fluxes. Irreversibility and capacity bounds cut it down to a convex set; a null-space basis vector may run an irreversible reaction backwards (Exercise 4).[^orth]

> [!warning] "A conserved pool must be a sum of 1s over metabolites"
> A left null vector can carry any weights, including stoichiometric ones (one $\mathrm{ATP}$ plus one $\mathrm{ADP}$ conserves the adenosine moiety; an element balance weights each metabolite by its number of atoms of that element). Its entries can also have mixed signs; nonnegative bases are a choice made for interpretability.[^famili]

## Exercises

> [!question] Exercise 1 (L2)
> A $3 \times 5$ matrix has rank 2. Give the dimension of each fundamental subspace and the space it lives in.

> [!success]- Solution
> $C(A) \subset \mathbb{R}^3$: 2. $N(A^\top) \subset \mathbb{R}^3$: $3 - 2 = 1$. $C(A^\top) \subset \mathbb{R}^5$: 2. $N(A) \subset \mathbb{R}^5$: $5 - 2 = 3$. Checks: $2 + 1 = 3 = m$, $2 + 3 = 5 = n$.

> [!question] Exercise 2 (L2, Python)
> Check the worked example with `four_subspaces`.

> [!success]- Solution
> ```python
> print({k: fmt(v) for k, v in four_subspaces([[1, 2], [2, 4], [3, 6]]).items()})
> # {'C(A)': [['1', '2', '3']], 'N(A)': [['-2', '1']], 'C(A^T)': [['1', '2']], 'N(A^T)': [['-2', '1', '0'], ['-3', '0', '1']]}
> ```
> Same bases as by hand. Each left null vector is a recipe that combines rows of $A$ into zero: $-2\,\text{row}_1 + \text{row}_2 = 0$ and $-3\,\text{row}_1 + \text{row}_3 = 0$.

> [!question] Exercise 3 (L2)
> In the toy cofactor network, a measurement suggests $\dot x = (0.5, -0.2, -0.3, 0.3)$ (rates for $A$, $B$, $\mathrm{NAD^+}$, $\mathrm{NADH}$). Is it compatible with the network? And $(0.5, -0.2, -0.3, 0.1)$?

> [!success]- Solution
> The only check is $y = (0, 0, 1, 1)$. First vector: $-0.3 + 0.3 = 0$, compatible: it lies in $C(S)$ (indeed $v = (0.8, 0.3, 0, 0.5)$ gives it). Second: $-0.3 + 0.1 = -0.2 \ne 0$, impossible: the network cannot create or destroy the nicotinamide pool, so either a measurement is wrong or the model misses a reaction (synthesis or degradation of the cofactor).

> [!question] Exercise 4 (L3, Python)
> Extend a network with ATP. Rows: glucose ($\mathrm{Glc}$), $\mathrm{G6P}$, $\mathrm{ATP}$, $\mathrm{ADP}$, product $X$. Columns (invented, lumped): $v_1$ uptake of $\mathrm{Glc}$; $v_2$: $\mathrm{Glc} + \mathrm{ATP} \to \mathrm{G6P} + \mathrm{ADP}$; $v_3$: $\mathrm{G6P} + 2\,\mathrm{ADP} \to X + 2\,\mathrm{ATP}$; $v_4$: $\mathrm{ATP} \to \mathrm{ADP}$ (maintenance); $v_5$ secretion of $X$; $v_6$: $\mathrm{G6P} \to$ biomass. Find the dimensions and bases of $N(S)$ and $N(S^\top)$, and interpret them. Which basis vector is not feasible if $v_4 \ge 0$?

> [!success]- Solution
> ```python
> S2 = [[1, -1, 0, 0, 0, 0],
>       [0, 1, -1, 0, 0, -1],
>       [0, -1, 2, -1, 0, 0],
>       [0, 1, -2, 1, 0, 0],
>       [0, 0, 1, 0, -1, 0]]
> sub = four_subspaces(S2)
> print({k: len(v) for k, v in sub.items()})
> print(fmt(sub["N(A)"]), fmt(sub["N(A^T)"]))
> # {'C(A)': 4, 'N(A)': 2, 'C(A^T)': 4, 'N(A^T)': 1}
> # [['1', '1', '1', '1', '1', '0'], ['1', '1', '0', '-1', '0', '1']] [['0', '0', '1', '1', '0']]
> ```
> $r = 4$: two independent steady states ($6 - 4$) and one conserved pool ($5 - 4$), $\mathrm{ATP} + \mathrm{ADP}$. Route 1 makes $X$ and burns its net ATP gain in maintenance. Route 2 sends glucose to biomass, but needs $v_4 = -1$: maintenance running backwards, regenerating ATP from ADP, impossible for an irreversible reaction. Feasible steady states are $a\,r_1 + b\,r_2$ with $a, b \ge 0$ and $v_4 = a - b \ge 0$: biomass flux $b$ is limited by the ATP that route 1 provides. The constraints, not the null space alone, carry the biology ([[Flux Balance Analysis]]).

> [!question] Exercise 5 (L3)
> Prove that $N(A) \cap C(A^\top) = \{0\}$, and deduce that $A$ maps the row space one-to-one onto the column space.

> [!success]- Solution
> If $x$ is in both, $x \perp x$ by Part 2, so $\lVert x \rVert^2 = 0$ and $x = 0$. One-to-one: if $x, x'$ in the row space have $Ax = Ax'$, then $x - x'$ is in the row space and in $N(A)$, so $x = x'$. Onto: any $b = Ax$ in $C(A)$ equals $Ax_r$ with $x_r$ the row-space part of $x$. Both spaces have dimension $r$, consistent with a bijection.

> [!question] Exercise 6 (L3)
> For a least-squares fit $\hat y = X\hat\beta$ with an intercept column, show that the residuals $e = y - \hat y$ lie in $N(X^\top)$ and deduce $\sum_i e_i = 0$.

> [!success]- Solution
> The normal equations read $X^\top(y - X\hat\beta) = 0$, i.e. $X^\top e = 0$: $e \in N(X^\top) = C(X)^\perp$. The intercept column is $\mathbf{1}$, so its row of $X^\top e = 0$ reads $\mathbf{1}^\top e = \sum_i e_i = 0$. Every other column gives one more orthogonality condition, such as $\sum_i x_i e_i = 0$ for a slope ([[Least Squares]]).

## Mastery checklist

- [ ] 1 Recognized: I can name the four subspaces of a matrix, the space each lives in and its dimension in terms of $m$, $n$ and $r$.
- [ ] 2 Understood: I can explain why the null space is perpendicular to the row space and the left null space to the column space, and state the solvability condition $b \perp N(A^\top)$.
- [ ] 3 Practiced: I can compute bases of the four subspaces by elimination and orthonormal bases by the SVD, by hand and in code.
- [ ] 4 Applied: I computed the steady-state space and the conserved pools of a real metabolic model, and checked measured rates against its conservation relations.
- [ ] 5 Explained: I can explain why only the row-space part of $x$ matters to $A$, why minimum-norm solutions lie in the row space, and why bounds turn the null space of $S$ into a cone of feasible fluxes.

## References

[^strang]: [[Introduction to Linear Algebra (Strang)]], 6th ed. (2023), the four fundamental subspaces and the Fundamental Theorem of Linear Algebra (parts 1 and 2), orthogonal complements, bases from the SVD.
[^1806]: [[MIT 18.06SC - Linear Algebra]], Unit I "Ax = b and the Four Subspaces".
[^axler]: [[Linear Algebra Done Right (Axler)]], 4th ed. (2024), treatment of null spaces and ranges of linear maps (fundamental theorem of linear maps).
[^orth]: [[Orth 2010 - What Is Flux Balance Analysis]], *Nature Biotechnology*, stoichiometric matrix, steady-state mass balance $Sv = 0$ and optimization under bounds.
[^famili]: [[Famili 2003 - The Convex Basis of the Left Null Space of the Stoichiometric Matrix Leads to the Definition of Metabolically Meaningful Pools]], *Biophysical Journal* 85(1):16-26.
