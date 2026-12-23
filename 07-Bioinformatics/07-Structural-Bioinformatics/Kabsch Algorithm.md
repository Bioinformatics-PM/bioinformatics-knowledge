---
aliases:
  - Kabsch Superposition
  - Optimal Superposition
  - Least-Squares Superposition
  - Rigid Superposition
  - Algorithme de Kabsch
tags:
  - type/algorithm
  - domain/bioinformatics
  - domain/mathematics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Root-Mean-Square Deviation]]"
  - "[[Matrix Multiplication]]"
  - "[[Linear Transformation]]"
  - "[[Gram-Schmidt Process]]"
  - "[[Determinant]]"
  - "[[Singular Value Decomposition]]"
related:
  - "[[Molecular Visualization]]"
  - "[[Structural Alignment]]"
  - "[[TM-Score]]"
  - "[[Least Squares]]"
  - "[[Covariance Matrix]]"
  - "[[Principal Component Analysis]]"
  - "[[PDB Format]]"
projects: []
sources:
  - "[[Kabsch 1976 - A Solution for the Best Rotation to Relate Two Sets of Vectors]]"
  - "[[Kabsch 1978 - A Discussion of the Solution for the Best Rotation to Relate Two Sets of Vectors]]"
  - "[[Introduction to Linear Algebra (Strang)]]"
  - "[[Numerical Linear Algebra (Trefethen)]]"
  - "[[PyMOL]]"
---

# Kabsch Algorithm

> [!abstract]
> Given two sets of matched 3D points, the Kabsch algorithm finds the rotation and translation that bring one onto the other with the smallest sum of squared deviations: subtract the centroids, form a 3 × 3 cross-covariance matrix, take its singular value decomposition, and correct the sign so that the result is a rotation, not a mirror.

## Problem

- **Input**: two lists of $n \ge 3$ points in $\mathbb{R}^3$, $P = (\mathbf{p}_1, \dots, \mathbf{p}_n)$ (mobile) and $Q = (\mathbf{q}_1, \dots, \mathbf{q}_n)$ (target), with $\mathbf{p}_i$ known to correspond to $\mathbf{q}_i$.
- **Output**: a rotation matrix $R$ ($R^\top R = I$, $\det R = +1$), a translation $\mathbf{t}$, and the minimal [[Root-Mean-Square Deviation]] $\sqrt{\frac{1}{n}\sum_i \lVert R\mathbf{p}_i + \mathbf{t} - \mathbf{q}_i \rVert^2}$.
- **Biological use**: superposing two structures of the same protein (model and experiment, two conformations, two chains), or two homologs after a sequence alignment, before computing their RMSD or showing them together in a viewer ([[Molecular Visualization]]).

Kabsch gave the closed-form solution of this least-squares rotation problem in 1976,[^kabsch76] and in 1978 discussed how to obtain the best **proper** rotation, correcting the earlier work.[^kabsch78] The form below, through the singular value decomposition, is the standard modern way to compute it; the derivation is given in full.

## Why it matters

- Every structure-to-structure RMSD in a paper, a viewer log or a prediction benchmark rests on this step ([[Root-Mean-Square Deviation]]).
- It is the inner loop of methods that must also find the correspondence, which alternate between choosing atom pairs and superposing them ([[Structural Alignment]]), and of iterative "core" fitting with outlier rejection, as PyMOL's `align` does.[^pymol]
- It is a compact case study of linear algebra at work: centroids, a cross-covariance matrix, an SVD and a determinant solve a 3D geometry problem exactly.

## Intuition

Two separate questions hide in the problem. **Where**: whatever the rotation, the best translation puts the two centroids on top of each other, so center both sets first. **Which way**: after centering, a good rotation makes each $R\mathbf{p}_i$ point in the same direction as $\mathbf{q}_i$, i.e. it maximizes the sum of dot products $\sum_i \mathbf{q}_i \cdot R\mathbf{p}_i$. In 2D there is a single angle and that sum is $A\cos\theta + B\sin\theta$, maximized at $\theta = \operatorname{atan2}(B, A)$. In 3D the sum collects into a $3 \times 3$ matrix, and its singular value decomposition reads off the best rotation directly.

![[kabsch-superposition-steps.svg]]

## Mathematical formulation

Minimize over $R \in SO(3)$ and $\mathbf{t} \in \mathbb{R}^3$:

$$E(R, \mathbf{t}) = \sum_{i=1}^{n} \lVert R\mathbf{p}_i + \mathbf{t} - \mathbf{q}_i \rVert^2 .$$

> [!tip] In plain words
> Turn the first structure with $R$, move it with $\mathbf{t}$, then measure how far each atom lands from its partner. Square these distances and add them up. The best superposition is the one that makes this total smallest.

**1. Translation.** Setting $\partial E / \partial \mathbf{t} = 2\sum_i (R\mathbf{p}_i + \mathbf{t} - \mathbf{q}_i) = 0$ gives $\mathbf{t}^* = \bar{\mathbf{q}} - R\bar{\mathbf{p}}$, with centroids $\bar{\mathbf{p}} = \frac{1}{n}\sum_i \mathbf{p}_i$ and $\bar{\mathbf{q}} = \frac{1}{n}\sum_i \mathbf{q}_i$ (Exercise 1).

**2. Reduction to a trace.** With centered points $\tilde{\mathbf{p}}_i = \mathbf{p}_i - \bar{\mathbf{p}}$, $\tilde{\mathbf{q}}_i = \mathbf{q}_i - \bar{\mathbf{q}}$, and since $\lVert R\tilde{\mathbf{p}}_i \rVert = \lVert \tilde{\mathbf{p}}_i \rVert$ for an [[Gram-Schmidt Process|orthogonal matrix]],

$$E(R) = \sum_i \lVert \tilde{\mathbf{p}}_i \rVert^2 + \sum_i \lVert \tilde{\mathbf{q}}_i \rVert^2 - 2\sum_i \tilde{\mathbf{q}}_i^\top R\,\tilde{\mathbf{p}}_i, \qquad \sum_i \tilde{\mathbf{q}}_i^\top R\,\tilde{\mathbf{p}}_i = \operatorname{tr}(RH),$$

where $H = \sum_i \tilde{\mathbf{p}}_i \tilde{\mathbf{q}}_i^\top = \tilde{P}^\top \tilde{Q}$ is the $3 \times 3$ **cross-covariance matrix** ($\tilde{P}, \tilde{Q}$ the centered $n \times 3$ coordinate matrices). Minimizing $E$ means maximizing $\operatorname{tr}(RH)$.

> [!tip] In plain words
> Once both structures are centered, the first two sums no longer depend on the rotation. Only the last one does, so the smallest error comes with the largest $\operatorname{tr}(RH)$: partner atoms then point as much as possible in the same directions from the center.

**3. SVD.** Write $H = U \Sigma V^\top$ with $U, V$ orthogonal and $\Sigma = \operatorname{diag}(\sigma_1, \sigma_2, \sigma_3)$, $\sigma_1 \ge \sigma_2 \ge \sigma_3 \ge 0$ ([[Singular Value Decomposition]]).[^strang] Then $\operatorname{tr}(RH) = \operatorname{tr}(V^\top R U\, \Sigma) = \sum_k M_{kk}\,\sigma_k$ with $M = V^\top R U$ orthogonal, so $\lvert M_{kk} \rvert \le 1$ and $\operatorname{tr}(RH) \le \sigma_1 + \sigma_2 + \sigma_3$, reached at $M = I$, i.e. $R = VU^\top$.

**4. Sign correction.** $VU^\top$ is orthogonal but can have determinant $-1$: a reflection, which no physical motion of a molecule produces. With $d = \operatorname{sign}\det(VU^\top)$, the best proper rotation is

$$R^* = V \operatorname{diag}(1, 1, d)\, U^\top, \qquad \operatorname{tr}(R^*H) = \sigma_1 + \sigma_2 + d\,\sigma_3,$$

sacrificing the smallest singular value when $d = -1$.[^kabsch78] The minimum is then

$$E^* = \sum_i \lVert \tilde{\mathbf{p}}_i \rVert^2 + \sum_i \lVert \tilde{\mathbf{q}}_i \rVert^2 - 2(\sigma_1 + \sigma_2 + d\,\sigma_3), \qquad \mathrm{RMSD}^* = \sqrt{E^*/n}.$$

> [!tip] In plain words
> If the best fit is a mirror image, $d = -1$ flips one axis back, the one where it costs the least. Turning a left hand never makes it a right hand. If no mirror is involved, $d = 1$ and nothing changes.
>
> The error left after the best rotation: the spread of both structures, minus what the rotation manages to line up. Divide by the number of atoms and take the square root to get a typical distance between partner atoms.

## Algorithm

```text
KABSCH(P, Q)                       P, Q: n x 3, row i of P matches row i of Q
1  p_bar <- mean of the rows of P;  q_bar <- mean of the rows of Q
2  P~ <- P - p_bar;  Q~ <- Q - q_bar
3  H <- P~^T Q~                    3 x 3 cross-covariance
4  U, (s1, s2, s3), V^T <- SVD(H)
5  d <- sign(det(V U^T))           +1 rotation, -1 reflection
6  R <- V diag(1, 1, d) U^T
7  t <- q_bar - R p_bar
8  rmsd <- sqrt((|P~|^2 + |Q~|^2 - 2 (s1 + s2 + d s3)) / n)
9  return R, t, rmsd
```

## Complexity

| | Time | Space |
|---|---|---|
| This algorithm | $O(n)$: centroids and $H$ in one pass; the SVD of a $3 \times 3$ matrix costs a constant | $O(1)$ beyond the input |
| Best known alternative | $\Omega(n)$ for any exact method, which must read all $2n$ points: Kabsch is optimal | |
| Naive search over $g$ trial rotations | $O(ng)$, and only approximate | $O(1)$ |

## Implementation

**By hand in 2D**, standard library only: after centering, $E(\theta)$ depends on $A = \sum_i \tilde{\mathbf{p}}_i \cdot \tilde{\mathbf{q}}_i$ and $B = \sum_i (\tilde p_{ix} \tilde q_{iy} - \tilde p_{iy} \tilde q_{ix})$, and the best angle is $\operatorname{atan2}(B, A)$. The points are invented.

```python
import math


def kabsch_2d(P, Q):
    """Optimal rotation angle, translation and RMSD mapping 2D points P onto Q (stdlib)."""
    n = len(P)
    pc = (sum(p[0] for p in P) / n, sum(p[1] for p in P) / n)
    qc = (sum(q[0] for q in Q) / n, sum(q[1] for q in Q) / n)
    A = B = 0.0
    for (px, py), (qx, qy) in zip(P, Q):
        px, py, qx, qy = px - pc[0], py - pc[1], qx - qc[0], qy - qc[1]
        A += px * qx + py * qy          # sum of dot products
        B += px * qy - py * qx          # sum of 2D cross products
    theta = math.atan2(B, A)
    c, s = math.cos(theta), math.sin(theta)
    t = (qc[0] - (c * pc[0] - s * pc[1]), qc[1] - (s * pc[0] + c * pc[1]))
    sq = sum((c * px - s * py + t[0] - qx) ** 2 + (s * px + c * py + t[1] - qy) ** 2
             for (px, py), (qx, qy) in zip(P, Q))
    return theta, t, math.sqrt(sq / n)


# Invented 2D example: Q is P turned by 90 degrees and moved.
P = [(1.0, 0.0), (3.0, 0.0), (3.0, 2.0)]
Q = [(5.0, 6.0), (5.0, 8.0), (3.0, 8.0)]
theta, t, err = kabsch_2d(P, Q)
print(round(math.degrees(theta), 6), tuple(round(v, 6) for v in t), round(err, 6))
```

```text
90.0 (5.0, 5.0) 0.0
```

**In 3D with NumPy**: `np.linalg.svd` returns $U$, the singular values and $V^\top$. The test rotates 30 invented points by a known rotation, translates them and adds noise, then recovers the motion.

```python
import numpy as np


def kabsch(P, Q):
    """Rotation R, translation t and RMSD minimizing sum ||R p_i + t - q_i||^2 (n x 3 arrays)."""
    P, Q = np.asarray(P, float), np.asarray(Q, float)
    p_bar, q_bar = P.mean(axis=0), Q.mean(axis=0)
    H = (P - p_bar).T @ (Q - q_bar)                    # 3 x 3 cross-covariance
    U, S, Vt = np.linalg.svd(H)
    d = np.sign(np.linalg.det(Vt.T @ U.T))           # -1 would be a reflection
    D = np.diag([1.0, 1.0, d])
    R = Vt.T @ D @ U.T
    t = q_bar - R @ p_bar
    rmsd = np.sqrt(((P @ R.T + t - Q) ** 2).sum(axis=1).mean())
    return R, t, float(rmsd)


def rotation(axis, degrees):
    """Rotation matrix about a unit axis k: I + sin(a) K + (1 - cos(a)) K^2."""
    k = np.asarray(axis, float) / np.linalg.norm(axis)
    K = np.array([[0, -k[2], k[1]], [k[2], 0, -k[0]], [-k[1], k[0], 0]])
    a = np.radians(degrees)
    return np.eye(3) + np.sin(a) * K + (1 - np.cos(a)) * K @ K


# Invented test: Q is P rotated 40 degrees about (1, 2, 2), shifted, plus noise.
rng = np.random.default_rng(1)
P3 = rng.uniform(-8, 8, size=(30, 3))
R_true = rotation([1, 2, 2], 40)
Q3 = P3 @ R_true.T + np.array([5.0, -3.0, 12.0]) + rng.normal(scale=0.3, size=P3.shape)
R, t, err = kabsch(P3, Q3)
print(round(float(np.abs(R - R_true).max()), 3), np.round(t, 2), round(err, 3), round(np.linalg.det(R), 6))
```

```text
0.007 [ 4.9  -2.98 12.03] 0.463 1.0
```

The rotation is recovered to within 0.007 in every entry and the translation to within 0.1 Å; the residual RMSD (0.46 Å) is the noise, which no rigid motion can remove. With rows as points, applying $R$ is `P @ R.T`.

## Worked example

> [!example] The 2D example of the figure, by hand
> $P = (1,0), (3,0), (3,2)$ and $Q = (5,6), (5,8), (3,8)$.
> 1. **Centroids**: $\bar{\mathbf{p}} = (7/3, 2/3)$, $\bar{\mathbf{q}} = (13/3, 22/3)$.
> 2. **Centered points**: $\tilde{P} = (-4/3, -2/3), (2/3, -2/3), (2/3, 4/3)$; $\tilde{Q} = (2/3, -4/3), (2/3, 2/3), (-4/3, 2/3)$.
> 3. **Sums**: $A = \sum \tilde{\mathbf{p}}_i \cdot \tilde{\mathbf{q}}_i = 0 + 0 + 0 = 0$; $B = \sum (\tilde p_x \tilde q_y - \tilde p_y \tilde q_x) = 20/9 + 8/9 + 20/9 = 16/3$.
> 4. **Angle**: $\theta = \operatorname{atan2}(16/3, 0) = 90°$, so $R(x, y) = (-y, x)$.
> 5. **Translation**: $\mathbf{t} = \bar{\mathbf{q}} - R\bar{\mathbf{p}} = (13/3 + 2/3,\ 22/3 - 7/3) = (5, 5)$.
> 6. **Same thing through the SVD**: embedded in 3D ($z = 0$), $H = \tilde{P}^\top\tilde{Q}$ has upper-left block $\begin{pmatrix} -4/3 & 8/3 \\ -8/3 & 4/3 \end{pmatrix}$ and zeros elsewhere. $H^\top H$ has eigenvalues $16$ and $16/9$ (and 0), so $\sigma = (4, 4/3, 0)$ and $\max \operatorname{tr}(RH) = 16/3 = B$.
> 7. **Residual**: $\sum \lVert \tilde{\mathbf{p}}_i \rVert^2 = \sum \lVert \tilde{\mathbf{q}}_i \rVert^2 = 16/3$, so $E^* = 16/3 + 16/3 - 2 \cdot 16/3 = 0$: a perfect fit, RMSD 0, as printed by `kabsch_2d`.

## Limitations

> [!warning] It needs the correspondence
> Kabsch superposes **given** pairs. Two different proteins first need an alignment that says which residue matches which; finding it is the harder problem of [[Structural Alignment]].

> [!warning] Least squares follows the outliers
> All pairs count equally, squared: a flexible loop or a moved domain drags the superposition and inflates the RMSD of the well-matching core. Fit on a chosen core, iterate with outlier rejection (Exercise 4), or fit each rigid domain separately.

> [!warning] Degenerate inputs
> With all points on one line, any rotation about that line fits equally well ($\sigma_2 = \sigma_3 = 0$): the rotation is not unique. With planar points ($\sigma_3 = 0$) the sign correction costs nothing. The answer is unique when $\operatorname{rank} H \ge 2$ and, if $d = -1$, $\sigma_2 > \sigma_3$.

## Common misconceptions

> [!warning] "The rotation is always $VU^\top$"
> Only when $\det(VU^\top) = +1$. Otherwise $VU^\top$ is a reflection that can fit a mirror image perfectly (Exercise 3); the sign correction is required.[^kabsch78]

> [!warning] "The lowest RMSD superposition is the most meaningful one"
> It is optimal for the squared-error criterion, not for biology. When part of the structure moved, superposing on the rigid core shows the motion; superposing on everything blurs it.

## Advanced (L3)

- **Why the sign correction is optimal.** When $\det(VU^\top) = -1$, every proper rotation $R$ gives an $M = V^\top R U$ with $\det M = -1$, so $M = I$ is out of reach. Among such $M$, $\operatorname{diag}(1, 1, -1)$ loses only the smallest singular value; proving that no other choice does better uses a result on the diagonals of orthogonal matrices and is not reproduced here. Kabsch's 1978 discussion is the reference for the best proper rotation.[^kabsch78] A numerical check: no random rotation scores above $\sigma_1 + \sigma_2 - \sigma_3$.
- **Weighted fitting.** With weights $w_i > 0$, use weighted centroids $\bar{\mathbf{p}}_w = \sum w_i \mathbf{p}_i / \sum w_i$ and $H = \sum_i w_i \tilde{\mathbf{p}}_i \tilde{\mathbf{q}}_i^\top$; the rest is unchanged. Weights let a fit trust well-determined atoms more, or switch atoms off ($w_i = 0$).
- **Numerics.** SVD algorithms are backward stable,[^trefethen] and here the matrix is $3 \times 3$, so the cost is dominated by the $O(n)$ sums. Computing $\mathrm{RMSD}^*$ from the singular values can give a tiny negative $E^*$ by rounding for near-identical structures: clip at 0 before the square root, as `superposed_rmsd` in [[Root-Mean-Square Deviation]] does.
- **Link with PCA.** $H$ generalizes the covariance matrix of one point cloud ($\tilde{P}^\top\tilde{P}$, whose eigenvectors are the principal axes, [[Principal Component Analysis]], [[Covariance Matrix]]) to two clouds; the SVD plays for $H$ the role the eigendecomposition plays for a symmetric matrix.

## Variants and successors

- **Iterative outlier rejection**: fit, drop pairs deviating more than a cutoff, refit. PyMOL's `align` does this after a sequence alignment (by default 5 cycles, 2.0 Å cutoff), and reports the RMSD of the retained atoms.[^pymol]
- **Low sequence similarity**: when the sequence alignment behind the pairs is unreliable, PyMOL's documentation recommends `super` over `align`;[^pymol] in general, [[Structural Alignment]] searches the pairs in 3D, alternating pair assignment and superposition.
- **Other objectives**: the TM-score superposition maximizes a sum that saturates for large deviations instead of minimizing squared errors, so the core dominates the fit ([[TM-Score]]).

## Exercises

> [!question] Exercise 1 (L2)
> Show that for any fixed rotation $R$, the best translation is $\mathbf{t} = \bar{\mathbf{q}} - R\bar{\mathbf{p}}$, and that at this translation the centroids coincide.

> [!success]- Solution
> $E$ is a convex quadratic in $\mathbf{t}$. $\nabla_{\mathbf{t}} E = 2\sum_i (R\mathbf{p}_i + \mathbf{t} - \mathbf{q}_i) = 2(nR\bar{\mathbf{p}} + n\mathbf{t} - n\bar{\mathbf{q}})$, zero at $\mathbf{t} = \bar{\mathbf{q}} - R\bar{\mathbf{p}}$. The moved centroid is $R\bar{\mathbf{p}} + \mathbf{t} = \bar{\mathbf{q}}$. This is why the algorithm centers both sets first.

> [!question] Exercise 2 (L2)
> In the worked example, compute the RMSD after matching centroids but **without** rotating ($\theta = 0$). How much does the rotation gain?

> [!success]- Solution
> $E(0) = \sum \lVert \tilde{\mathbf{p}}_i \rVert^2 + \sum \lVert \tilde{\mathbf{q}}_i \rVert^2 - 2A = 16/3 + 16/3 - 0 = 32/3$, so RMSD $= \sqrt{32/9} = 1.89$ Å. The 90° rotation brings it to 0: the shapes are identical, only oriented differently.

> [!question] Exercise 3 (L3, Python)
> Take the mirror image of `P3` ($x \to -x$). Superpose `P3` on it with and without the sign correction. Interpret the determinants and the RMSD values.

> [!success]- Solution
> ```python
> def kabsch_without_sign_fix(P, Q):
>     P, Q = np.asarray(P, float), np.asarray(Q, float)
>     U, S, Vt = np.linalg.svd((P - P.mean(axis=0)).T @ (Q - Q.mean(axis=0)))
>     M = Vt.T @ U.T
>     fit = (P - P.mean(axis=0)) @ M.T + Q.mean(axis=0)
>     return M, float(np.sqrt(((fit - Q) ** 2).sum(axis=1).mean()))
>
>
> Q_mirror = P3 * np.array([-1.0, 1.0, 1.0])            # x -> -x
> M, err_bad = kabsch_without_sign_fix(P3, Q_mirror)
> R_m, t_m, err_ok = kabsch(P3, Q_mirror)
> print(round(np.linalg.det(M), 6), round(err_bad, 6), "|", round(np.linalg.det(R_m), 6), round(err_ok, 3))
> ```
> ```text
> -1.0 0.0 | 1.0 6.225
> ```
> Without the correction the "best rotation" has determinant $-1$: it is the reflection itself, and it fits the mirror image perfectly. That would declare a molecule identical to its enantiomer. The corrected fit is a true rotation and leaves 6.2 Å of RMSD: a mirror image cannot be superposed on the original.[^kabsch78]

> [!question] Exercise 4 (L3, Python)
> Move 6 of the 30 points of a noisy rotated copy of `P3` by 6 Å (a "loop"). Compare the all-atom fit with a fit that iteratively drops pairs deviating by more than 2 Å (at most 5 cycles).

> [!success]- Solution
> ```python
> def fit_with_rejection(P, Q, cutoff=2.0, cycles=5):
>     keep = np.ones(len(P), dtype=bool)
>     for _ in range(cycles):
>         R, t, _ = kabsch(P[keep], Q[keep])
>         dev = np.linalg.norm(P @ R.T + t - Q, axis=1)
>         new_keep = dev <= cutoff
>         if new_keep.sum() < 3 or (new_keep == keep).all():
>             break
>         keep = new_keep
>     R, t, err = kabsch(P[keep], Q[keep])
>     return round(err, 2), int(keep.sum())
>
>
> Q_loop = P3 @ R_true.T + rng.normal(scale=0.3, size=P3.shape)
> Q_loop[:6] += np.array([0.0, 6.0, 0.0])               # 6 of 30 atoms moved 6 Å (a "loop")
> print("all atoms:", round(kabsch(P3, Q_loop)[2], 2), "| pruned:", fit_with_rejection(P3, Q_loop))
> ```
> ```text
> all atoms: 2.38 | pruned: (0.42, 24)
> ```
> The pruned fit keeps the 24 unmoved points and reports 0.42 Å, the noise level; the all-atom RMSD of 2.38 Å mixes the core and the loop. Both numbers are true; the report needs both, with atom counts ([[Root-Mean-Square Deviation]]).[^pymol]

## Mastery checklist

- [ ] 1 Recognized: I can state the superposition problem: matched points in, rotation, translation and minimal RMSD out.
- [ ] 2 Understood: I can derive the centroid step, the trace form $\operatorname{tr}(RH)$ and the SVD solution on paper, including the sign correction.
- [ ] 3 Practiced: I can implement it in NumPy, test it on known rotations, mirror images and outliers.
- [ ] 4 Applied: I superposed real structures (Cα atoms from two PDB files of one protein) and reported all-atom and core RMSD.
- [ ] 5 Explained: I can explain uniqueness, degenerate cases, weighting, and why structural alignment and TM-score superposition need more than Kabsch.

## References

[^kabsch76]: [[Kabsch 1976 - A Solution for the Best Rotation to Relate Two Sets of Vectors]], *Acta Crystallographica* A32:922-923.
[^kabsch78]: [[Kabsch 1978 - A Discussion of the Solution for the Best Rotation to Relate Two Sets of Vectors]], *Acta Crystallographica* A34:827-828.
[^strang]: [[Introduction to Linear Algebra (Strang)]], 6th ed. (2023), treatment of the singular value decomposition.
[^trefethen]: [[Numerical Linear Algebra (Trefethen)]], treatment of the SVD and of stability (by topic).
[^pymol]: [[PyMOL]], wiki pages for `align` (sequence alignment, superposition, refinement cycles with defaults 5 and 2.0 Å, RMSD after rejection) and `super`.
