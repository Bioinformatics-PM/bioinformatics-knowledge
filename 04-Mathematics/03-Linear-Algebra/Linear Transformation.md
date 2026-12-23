---
aliases:
  - Linear Map
  - Linear Mapping
  - Linear Operator
  - Matrix of a Linear Map
  - Similar Matrices
  - Application linéaire
tags:
  - type/concept
  - domain/mathematics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Matrix]]"
  - "[[Matrix Multiplication]]"
  - "[[Vector Space]]"
  - "[[Basis and Dimension]]"
related:
  - "[[Fundamental Theorem of Linear Algebra]]"
  - "[[Matrix Rank]]"
  - "[[Inverse Matrix]]"
  - "[[Determinant]]"
  - "[[Orthogonal Projection]]"
  - "[[Gram-Schmidt Process]]"
  - "[[Eigenvalues and Eigenvectors]]"
  - "[[Diagonalization]]"
  - "[[Singular Value Decomposition]]"
  - "[[Principal Component Analysis]]"
  - "[[Kabsch Algorithm]]"
  - "[[Markov Chain]]"
projects: []
sources:
  - "[[Linear Algebra Done Right (Axler)]]"
  - "[[Introduction to Linear Algebra (Strang)]]"
  - "[[MIT 18.06SC - Linear Algebra]]"
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Alter 2000 - Singular Value Decomposition for Genome-Wide Expression Data Processing and Modeling]]"
---

# Linear Transformation

> [!abstract]
> A linear transformation is a map that respects sums and scalings. Once a basis is chosen it is a matrix, whose columns are the images of the basis vectors; composing maps multiplies their matrices, and changing the basis changes the matrix but not the map. Principal component scores are the same data written in a rotated basis.

## Definition

Let $V$ and $W$ be vector spaces. A map $T : V \to W$ is **linear** if for all $u, v \in V$ and scalars $c$:[^axler]

$$T(u + v) = T(u) + T(v), \qquad T(cv) = c\,T(v).$$

> [!tip] In plain words
> Adding and then transforming gives the same result as transforming and then adding. Doubling is linear. Squaring is not: the square of 1 + 1 is 4, but adding the two squares gives 2.

Every linear map $\mathbb{R}^n \to \mathbb{R}^m$ is $x \mapsto Ax$ for exactly one $m \times n$ matrix $A$, whose $j$-th column is $T(e_j)$.[^strang] More generally, given a basis $b_1, \dots, b_n$ of $V$ and a basis $c_1, \dots, c_m$ of $W$, the **matrix of $T$** in these bases has as $j$-th column the coordinates of $T(b_j)$ in the basis $c$.[^axler] Linear transformations, their matrices and change of basis are part of Unit III of MIT 18.06SC.[^1806]

## Why it matters

- **Principal components are a change of coordinates.** PCA expresses each sample in an orthonormal basis of loading vectors; the scores are its coordinates in that basis.[^isl] Alter and colleagues describe the SVD of an expression matrix as a linear transformation from the genes × arrays space to a reduced eigengenes × eigenarrays space.[^alter] Rotating is lossless; keeping only the first components is a projection, which is not ([[Principal Component Analysis]], [[Orthogonal Projection]]).
- **Which preprocessing steps are linear.** Centering a gene across samples, scaling each sample by a size factor, and averaging replicates are linear maps; $\log(x + 1)$, conversion to proportions and adding a pseudocount are not (Computational representation). Linear steps compose into one matrix and commute with averaging; nonlinear ones do not.
- **Dynamics.** One step of a Markov chain, $p \mapsto pP$, is linear; so is one generation of a linear population model. Long-run behavior is then a question about powers of one matrix ([[Markov Chain]], [[Diagonalization]]).
- **Structures.** Rotating a molecule about the origin is linear; translating it is not. A rigid motion is linear in homogeneous coordinates (Exercise 6), the form used when superposing structures ([[Kabsch Algorithm]]).

## Core (L2)

### Testing linearity

- A linear map sends $0$ to $0$ (take $c = 0$). So $x \mapsto x + 1$ is **not** linear, although its graph is a straight line: it is affine.
- Linear: rotations, reflections, scalings, projections, shears, differentiation of polynomials, $x \mapsto x - \bar x \mathbf{1}$ (centering).
- Not linear: $\log$, squaring, $x \mapsto x / \sum_i x_i$ (proportions: doubling $x$ leaves the output unchanged instead of doubling it).

### The matrix is fixed by the images of the basis vectors

Write $x = x_1 e_1 + \dots + x_n e_n$. Linearity gives $T(x) = x_1 T(e_1) + \dots + x_n T(e_n)$: a combination of the columns $T(e_j)$, which is exactly the product $Ax$ read column by column ([[Matrix Multiplication]]).[^strang]

![[linear-map-unit-square.svg]]

For $A = \begin{pmatrix} 2 & 1 \\ 0 & 1 \end{pmatrix}$, $e_1 \mapsto (2, 0)$, $e_2 \mapsto (1, 1)$, and $x = (1, 2) \mapsto 1 \cdot (2, 0) + 2 \cdot (1, 1) = (4, 2)$. Grid lines stay straight, parallel and evenly spaced; the unit square becomes the parallelogram spanned by the columns, whose area is $\lvert \det A \rvert = 2$ ([[Determinant]]).

### Composition is multiplication

If $T(x) = Ax$ and $S(y) = By$, then $(S \circ T)(x) = B(Ax) = (BA)x$: the matrix of "first $T$, then $S$" is $BA$, written in the reverse order of application.[^strang][^axler] Since matrix multiplication is not commutative, the order of geometric operations matters: with $R$ the rotation by $+90°$ and $F$ the reflection across the line $y = x$,

$$FR = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}, \qquad RF = \begin{pmatrix} -1 & 0 \\ 0 & 1 \end{pmatrix},$$

two different reflections (across the $x$-axis and across the $y$-axis).

> [!tip] In plain words
> The matrix on the right acts first. Take the point (1, 0). Turned, it becomes (0, 1), and flipping brings it back to (1, 0). Flipped first, it becomes (0, 1), and the turn then sends it to (−1, 0).

### Kernel, image, invertibility

The **kernel** of $T$ is the null space $N(A)$ and the **image** is the column space $C(A)$; their dimensions add up to $n$ ([[Fundamental Theorem of Linear Algebra]]). $T$ is one-to-one exactly when $N(A) = \{0\}$, onto exactly when $\operatorname{rank} A = m$, and invertible exactly when both hold, which forces $m = n$; the inverse map has matrix $A^{-1}$ ([[Inverse Matrix]]).[^axler]

### The same map in another basis

Put the new basis vectors in the columns of $B$, so that $x = Bc$ ([[Basis and Dimension#Coordinates and change of basis]]). If $y = Ax$ and $y = Bd$, then $Bd = ABc$, so

$$d = B^{-1}AB\,c.$$

> [!tip] In plain words
> Read it from right to left: $B$ translates the new coordinates $c$ into the usual ones, $A$ applies the map, and $B^{-1}$ translates the answer back. It is the same movement, described with other axes.

In the basis $B$, the map has the matrix $B^{-1}AB$. For an orthonormal basis $Q$ ($Q^\top Q = I$), this is $Q^\top A Q$ and the coordinates are $c = Q^\top x$. Example: the projection onto the line $y = x$ has the full matrix $\frac12 \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$ in the standard basis, but in the basis $(1, 1), (-1, 1)$ it is $\begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$: keep the first coordinate, drop the second (Exercise 5). A well-chosen basis makes the map transparent.

### Bio: rotating samples into principal-component coordinates

Rows of a centered data matrix $X$ (samples × genes) are samples. With $V$ the orthonormal matrix of loading vectors (eigenvectors of the covariance matrix, [[Eigenvalues and Eigenvectors]]), the scores are $Z = XV$: each sample's coordinates in the loading basis.[^isl] Because $V$ is orthogonal, the map $x \mapsto V^\top x$ preserves lengths and angles, hence all distances between samples (Worked example): a PCA plot of all components is the same cloud, seen along new axes. The covariance of the scores, $V^\top C V$, is diagonal: in the new coordinates the components are uncorrelated.

## Advanced (L3)

### Similar matrices describe the same map

$A$ and $B^{-1}AB$ are called **similar**. Anything that belongs to the map rather than to the coordinates is the same for both: rank, determinant, trace, eigenvalues ([[Diagonalization]]).[^1806] Choosing a basis of eigenvectors makes the matrix diagonal, and choosing the singular vectors of $A$ as bases of input and output spaces (two different bases) makes any matrix diagonal: this is the SVD read as a statement about linear maps ([[Singular Value Decomposition]]).

### Linear maps between spaces of functions

Differentiation is linear on polynomials of degree $\le 2$. In the basis $1, x, x^2$ the images are $0$, $1$, $2x$, so its matrix is $D = \begin{pmatrix} 0 & 1 & 0 \\ 0 & 0 & 2 \\ 0 & 0 & 0 \end{pmatrix}$, of rank 2, with the constants as kernel (Exercise 3). The same idea, a map known through its action on a basis, underlies the matrix exponential that solves linear differential equations ([[Matrix Exponential]]).

### Affine maps and homogeneous coordinates

An affine map $x \mapsto Ax + t$ is not linear when $t \ne 0$, but it becomes linear one dimension up:

$$\begin{pmatrix} x' \\ 1 \end{pmatrix} = \begin{pmatrix} A & t \\ 0^\top & 1 \end{pmatrix} \begin{pmatrix} x \\ 1 \end{pmatrix}.$$

> [!tip] In plain words
> Add a 1 at the bottom of the list. The top line of the product then reads $Ax$ plus one times $t$, so a single matrix does the shift too. The last row keeps the 1 in place, ready for the next move.

Composing rigid motions (rotation $R$, then translation $t$) is then a product of $(n+1) \times (n+1)$ matrices (Exercise 6).

## Mathematical representation

- **Linearity**: $T(au + cv) = aT(u) + cT(v)$ for all $u, v$ and scalars $a, c$.
- **Matrix**: $A = [\,T(e_1) \cdots T(e_n)\,]$; in bases $b$ of $V$ and $c$ of $W$, $\mathcal{M}(T)_{ij}$ is the $i$-th coordinate of $T(b_j)$.[^axler]
- **Composition**: $\mathcal{M}(S \circ T) = \mathcal{M}(S)\,\mathcal{M}(T)$.
- **Kernel and image**: $\ker T = N(A)$, $\operatorname{im} T = C(A)$, $\dim \ker T + \dim \operatorname{im} T = \dim V$.
- **Change of basis**: $[T]_B = B^{-1}AB$; for orthonormal $Q$, $[T]_Q = Q^\top A Q$.
- **Orthogonal maps**: $Q^\top Q = I \Rightarrow \lVert Qx \rVert = \lVert x \rVert$ and $(Qx) \cdot (Qy) = x \cdot y$.

## Computational representation

Build a matrix from a map by applying it to the basis vectors; test linearity on random vectors (one failure disproves it, passing is only evidence).

```python
import math, random

def matrix_of(T, n):
    """Matrix of a linear map on R^n: column j is T(e_j)."""
    cols = [T([1.0 if i == j else 0.0 for i in range(n)]) for j in range(n)]
    return [list(row) for row in zip(*cols)]

def matvec(A, x):
    return [sum(a * xi for a, xi in zip(row, x)) for row in A]

def matmul(A, B):
    return [[sum(A[i][k] * B[k][j] for k in range(len(B))) for j in range(len(B[0]))]
            for i in range(len(A))]

def looks_linear(T, n, trials=200, seed=0):
    """Random test of T(a u + c v) = a T(u) + c T(v); one failure disproves linearity."""
    rnd = random.Random(seed)
    for _ in range(trials):
        u = [rnd.uniform(0, 10) for _ in range(n)]
        v = [rnd.uniform(0, 10) for _ in range(n)]
        a, c = rnd.uniform(-3, 3), rnd.uniform(-3, 3)
        lhs = T([a * ui + c * vi for ui, vi in zip(u, v)])
        rhs = [a * p + c * q for p, q in zip(T(u), T(v))]
        if any(abs(p - q) > 1e-9 * (1 + abs(q)) for p, q in zip(lhs, rhs)):
            return False
    return True

rot90 = lambda x: [0.0 - x[1], x[0]]                  # rotation by +90 degrees
swap = lambda x: [x[1], x[0]]                         # reflection across y = x
center = lambda x: [xi - sum(x) / len(x) for xi in x]
log1p2 = lambda x: [math.log2(xi + 1) for xi in x]
prop = lambda x: [xi / sum(x) for xi in x]
shift = lambda x: [xi + 1 for xi in x]
for name, T, n in [("rot90", rot90, 2), ("swap", swap, 2), ("center", center, 4),
                   ("log2(x+1)", log1p2, 4), ("proportions", prop, 4), ("x + 1", shift, 4)]:
    print(name, looks_linear(T, n))

R, F = matrix_of(rot90, 2), matrix_of(swap, 2)
print(R, F, matrix_of(center, 3)[0])
print(matmul(F, R), matmul(R, F))                     # F after R, R after F
```

```text
rot90 True
swap True
center True
log2(x+1) False
proportions False
x + 1 False
[[0.0, -1.0], [1.0, 0.0]] [[0.0, 1.0], [1.0, 0.0]] [0.6666666666666667, -0.3333333333333333, -0.3333333333333333]
[[1.0, 0.0], [0.0, -1.0]] [[-1.0, 0.0], [0.0, 1.0]]
```

The first row of the centering matrix is $(\frac23, -\frac13, -\frac13)$: centering three values is the matrix $I - \frac13 \mathbf{1}\mathbf{1}^\top$.

## Worked example

> [!example] Rotating two genes into principal-component coordinates (invented data)
> Five samples, two genes, already centered: $(2, 1)$, $(1, 2)$, $(-2, -1)$, $(-1, -2)$, $(0, 0)$.
> 1. **Covariance.** $C = X^\top X/4 = \begin{pmatrix} 2.5 & 2 \\ 2 & 2.5 \end{pmatrix}$: the genes covary strongly.
> 2. **New basis.** The eigenvectors of $C$ are $q_1 = (1, 1)/\sqrt2$ (eigenvalue 4.5) and $q_2 = (1, -1)/\sqrt2$ (eigenvalue 0.5): the 45° directions ([[Eigenvalues and Eigenvectors]]).
> 3. **Coordinates.** Scores $z_1 = (x_1 + x_2)/\sqrt2$, $z_2 = (x_1 - x_2)/\sqrt2$: sample $(2, 1)$ becomes $(2.1213, 0.7071)$.
> 4. **What changed.** The variances along the new axes are 4.5 and 0.5, and the new coordinates are uncorrelated: the covariance matrix in the basis $Q$, $Q^\top C Q$, is diagonal.
> 5. **What did not.** All pairwise distances between samples are unchanged: $V$ is orthogonal. Here $\det V = -1$, a reflection; flipping the sign of one component, which PCA allows, turns it into a rotation. Dropping $z_2$ would be a projection that keeps 90 % of the variance, $4.5 / 5$.
>
> ```python
> import numpy as np
>
> X = np.array([[2.0, 1.0], [1.0, 2.0], [-2.0, -1.0], [-1.0, -2.0], [0.0, 0.0]])   # invented, centered
> C = X.T @ X / (len(X) - 1)                             # covariance of gene 1 and gene 2
> evals, V = np.linalg.eigh(C)
> V = V[:, ::-1] * np.sign(V[0, ::-1])                   # largest variance first, fixed signs
> Z = X @ V                                              # scores: coordinates in the new basis
> print(C, evals[::-1], V.round(4), sep="\n")
> print(Z.round(4).tolist())
> print((Z.T @ Z / (len(Z) - 1)).round(10))
> D = lambda M: np.linalg.norm(M[:, None, :] - M[None, :, :], axis=2)
> print(np.allclose(D(X), D(Z)), np.allclose(V.T @ V, np.eye(2)))
> ```
>
> ```text
> [[2.5 2. ]
>  [2.  2.5]]
> [4.5 0.5]
> [[ 0.7071  0.7071]
>  [ 0.7071 -0.7071]]
> [[2.1213, 0.7071], [2.1213, -0.7071], [-2.1213, -0.7071], [-2.1213, 0.7071], [0.0, 0.0]]
> [[4.5 0. ]
>  [0.  0.5]]
> True True
> ```

## Common misconceptions

> [!warning] "A function whose graph is a straight line is linear"
> $f(x) = 3x + 2$ is affine, not linear: $f(0) = 2 \ne 0$ and $f(2x) \ne 2f(x)$. In linear algebra, linear means through the origin; the shift is handled by centering or by homogeneous coordinates.

> [!warning] "The matrix of $S \circ T$ is $AB$ when $T$ has matrix $A$ and $S$ has matrix $B$"
> It is $BA$: the matrix of the map applied first stands on the right, next to $x$.

> [!warning] "PCA changes the data"
> Rotating into principal-component coordinates only changes the basis; distances and the total variance are preserved. Information is lost only when components are dropped, a separate step.

> [!warning] "Normalization to proportions or counts per million is a linear operation"
> Dividing by the sample total depends on the sample itself, so it is not linear in the count vector (scaling all counts by 2 leaves the proportions unchanged). Dividing by a fixed, precomputed size factor is linear (Exercise 4).

## Exercises

> [!question] Exercise 1 (L2)
> Which maps are linear? (a) $T(x) = 3x$ on $\mathbb{R}$; (b) $T(x) = x + 1$; (c) $T(x_1, x_2) = (x_1 x_2, x_2)$; (d) centering a vector of $n$ values; (e) $\log_2(x + 1)$ componentwise; (f) $x \mapsto x / \sum_i x_i$.

> [!success]- Solution
> (a) Yes, matrix $(3)$. (b) No, $T(0) = 1$. (c) No: $T(2x) = (4x_1x_2, 2x_2) \ne 2T(x)$. (d) Yes, matrix $I - \frac1n \mathbf{1}\mathbf{1}^\top$. (e) No, $\log_2(0 + 1) = 0$ but $\log_2(2 + 1) \ne 2\log_2(1 + 1)$. (f) No, $T(2x) = T(x)$. The `looks_linear` output above agrees on (b), (d), (e), (f).

> [!question] Exercise 2 (L2)
> Write the matrix $R_\theta$ of the rotation by angle $\theta$ in the plane. Show that $R_\alpha R_\beta = R_{\alpha + \beta}$ and that $R_\theta^\top = R_{-\theta} = R_\theta^{-1}$.

> [!success]- Solution
> $e_1 \mapsto (\cos\theta, \sin\theta)$ and $e_2 \mapsto (-\sin\theta, \cos\theta)$, so $R_\theta = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}$. Multiplying and using the addition formulas for cosine and sine gives $R_{\alpha+\beta}$: rotating by $\beta$ then by $\alpha$ is rotating by $\alpha + \beta$, and rotations of the plane commute. Transposing changes the sign of the $\sin$ entries, which gives $R_{-\theta}$, and $R_\theta R_{-\theta} = R_0 = I$.

> [!question] Exercise 3 (L2, Python)
> With $D$, the matrix of differentiation on polynomials of degree $\le 2$ in the basis $1, x, x^2$ (Advanced), differentiate $p = 5 - 3x + 4x^2$ once and twice. What are the rank and the kernel of $D$?

> [!success]- Solution
> ```python
> Dmat = np.array([[0, 1, 0], [0, 0, 2], [0, 0, 0]])     # d/dx in the basis 1, x, x^2
> p = np.array([5, -3, 4])                               # 5 - 3x + 4x^2
> print(Dmat @ p, Dmat @ Dmat @ p, np.linalg.matrix_rank(Dmat))
> # [-3  8  0] [8 0 0] 2
> ```
> $p' = -3 + 8x$ and $p'' = 8$. Rank 2, kernel of dimension $3 - 2 = 1$: the constant polynomials, whose derivative is 0.

> [!question] Exercise 4 (L3, Python)
> For $n = 5$, check that the centering matrix $C_n = I - \frac1n \mathbf{1}\mathbf{1}^\top$ is idempotent ($C_n^2 = C_n$), has rank $n - 1$ and kernel spanned by $\mathbf{1}$. Then scale one gene measured in three samples, $y = (10, 20, 5)$, by fixed size factors $s = (1, 2, 0.5)$. Why is this step linear while counts per million are not?

> [!success]- Solution
> ```python
> n = 5
> Cn = np.eye(n) - np.ones((n, n)) / n
> print(np.allclose(Cn @ Cn, Cn), np.linalg.matrix_rank(Cn), np.allclose(Cn @ np.ones(n), 0))
> s = np.array([1.0, 2.0, 0.5])
> y = np.array([[10.0, 20.0, 5.0]])                      # one gene in 3 samples, depth-driven
> print(y @ np.diag(1 / s))
> # True 4 True
> # [[10. 10. 10.]]
> ```
> Centering twice changes nothing; it kills the constant direction, so it loses one dimension ([[Basis and Dimension#Advanced (L3)]]). Division by fixed size factors is the diagonal matrix $\operatorname{diag}(1/s)$, linear and invertible. Counts per million divide each sample by its own total, which changes with the data being transformed, so the map is not linear.

> [!question] Exercise 5 (L3, Python)
> Compute the matrix of the projection $P = \frac12\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$ in the basis $(1, 1), (-1, 1)$, with a solve rather than an inverse.

> [!success]- Solution
> ```python
> P = np.array([[0.5, 0.5], [0.5, 0.5]])                 # projection onto the line y = x
> B = np.array([[1.0, -1.0], [1.0, 1.0]])
> print(np.linalg.solve(B, P @ B))
> # [[1. 0.]
> #  [0. 0.]]
> ```
> $B^{-1}PB = \operatorname{diag}(1, 0)$: the first basis vector lies on the line (kept), the second is perpendicular to it (sent to 0). Trace 1 and determinant 0 are the same in both bases, as for any similar matrices.

> [!question] Exercise 6 (L3, Python)
> In homogeneous coordinates, let $M_1$ rotate the plane by $+90°$ and then translate by $(1, 0)$, and $M_2$ rotate by $-90°$ and then translate by $(0, 2)$. Apply $M_1$ then $M_2$ to the point $(1, 1)$, and describe the composite motion.

> [!success]- Solution
> ```python
> def rigid(theta, t):
>     c, s_ = math.cos(theta), math.sin(theta)
>     return np.array([[c, -s_, t[0]], [s_, c, t[1]], [0, 0, 1]])
> M1, M2 = rigid(math.pi / 2, (1, 0)), rigid(-math.pi / 2, (0, 2))
> pt = np.array([1.0, 1.0, 1.0])                         # the point (1, 1) in homogeneous coordinates
> print((M2 @ (M1 @ pt)).round(10), (M2 @ M1).round(10).tolist())
> # [1. 2. 1.] [[1.0, 0.0, 0.0], [0.0, 1.0, 1.0], [0.0, 0.0, 1.0]]
> ```
> $(1, 1) \mapsto (0, 1) \mapsto (1, 2)$. The rotations cancel, and $M_2M_1$ is the pure translation by $R_{-90°}(1, 0) + (0, 2) = (0, 1)$. Rigid motions compose like matrices once the translation is absorbed into one extra coordinate.

## Mastery checklist

- [ ] 1 Recognized: I can state the two linearity conditions and give examples and non-examples (affine maps, log, proportions).
- [ ] 2 Understood: I can explain why the columns of $A$ are the images of the basis vectors, why composition is multiplication in reverse order of application, and what $B^{-1}AB$ represents.
- [ ] 3 Practiced: I can build the matrix of a map given geometrically or on a function space, compose maps and change bases, by hand and in code.
- [ ] 4 Applied: I classified the steps of a real preprocessing pipeline as linear or not, and computed principal-component scores of a real expression matrix as coordinates in the loading basis.
- [ ] 5 Explained: I can explain which properties (rank, determinant, eigenvalues) belong to the map and which to the basis, and why rotating data loses nothing while truncating components does.

## References

[^axler]: [[Linear Algebra Done Right (Axler)]], 4th ed. (2024), treatment of linear maps, their matrices, products of matrices as compositions, null space and range, invertibility.
[^strang]: [[Introduction to Linear Algebra (Strang)]], 6th ed. (2023).
[^1806]: [[MIT 18.06SC - Linear Algebra]], Unit III "Positive Definite Matrices and Applications" (similar matrices, linear transformations).
[^isl]: [[An Introduction to Statistical Learning (James)]], Python edition (2023), principal components analysis (loading vectors and scores).
[^alter]: [[Alter 2000 - Singular Value Decomposition for Genome-Wide Expression Data Processing and Modeling]], *PNAS* 97(18):10101-10106.
