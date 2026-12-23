---
aliases:
  - RMSD
  - Root Mean Square Deviation
  - RMS Deviation
  - Écart quadratique moyen
tags:
  - type/concept
  - domain/bioinformatics
  - domain/mathematics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Protein Structure]]"
  - "[[PDB Format]]"
  - "[[Vector Norm]]"
  - "[[Protein Tertiary Structure]]"
related:
  - "[[Kabsch Algorithm]]"
  - "[[Molecular Visualization]]"
  - "[[TM-Score]]"
  - "[[Structural Alignment]]"
  - "[[Structure Model Quality Assessment]]"
  - "[[Protein Structure Prediction]]"
  - "[[Distance Matrix]]"
  - "[[Variance]]"
projects: []
sources:
  - "[[Kabsch 1976 - A Solution for the Best Rotation to Relate Two Sets of Vectors]]"
  - "[[Reva 1998 - What Is the Probability of a Chance Prediction of a Protein Structure with an RMSD of 6 Å]]"
  - "[[Zhang 2004 - Scoring Function for Automated Assessment of Protein Structure Template Quality]]"
  - "[[PyMOL]]"
  - "[[Worldwide Protein Data Bank]]"
---

# Root-Mean-Square Deviation

> [!abstract]
> The RMSD is the typical distance, in ångströms, between matched atoms of two structures after the best rigid superposition: 0 for identical shapes, small for close conformations, and growing with chain length for unrelated structures, so it is read together with the number of atoms compared.

## Definition

For two lists of $n$ matched atoms with positions $\mathbf{x}_i$ and $\mathbf{y}_i$, the root-mean-square deviation is the square root of the mean squared distance between partners, $\sqrt{\frac{1}{n}\sum_i \lVert \mathbf{x}_i - \mathbf{y}_i \rVert^2}$. Between two structures it is computed after moving one onto the other by the rotation and translation that minimize the sum of squared deviations, the problem Kabsch solved in closed form ([[Kabsch Algorithm]]).[^kabsch76] Coordinates in structure files are in Å, so the RMSD is in Å.[^wwpdb]

## Why it matters

- **The default distance between structures.** Model against experimental structure, apo against ligand-bound form, two chains of one entry, frames of a [[Molecular Dynamics Simulation]]: each comparison is summarized by an RMSD over a stated atom set.
- **Viewers print it.** Superposition commands report an RMSD, sometimes after silently discarding outlier atoms ([[Molecular Visualization]]); reading that number correctly requires knowing what was averaged.[^pymol]
- **Its main weakness shaped the field.** RMSD values between unrelated structures grow with length,[^reva] which is why length-normalized scores such as the TM-score were designed ([[TM-Score]]).[^zhang]

## Core (L2)

### Three ingredients

1. **A correspondence.** Atom $i$ of one structure must be paired with atom $i$ of the other. For two models of the same protein, pair by residue number (with the label versus author numbering trap of [[PDB Format]]); for homologs, through a sequence alignment; without any, the pairing itself must be searched for ([[Structural Alignment]]).
2. **An atom set.** Cα atoms only, backbone atoms (N, Cα, C, O) or all heavy atoms. Values over different sets are not comparable: side chains move more than the backbone.
3. **A superposition.** Two files are written in independent frames. Without superposition the RMSD measures where the molecules sit, not their shape: the worked example below gives 0.54 Å for two copies, and 10.19 Å after merely translating one by 10 Å. After optimal superposition both give 0.46 Å.

### A quadratic mean is dominated by its largest terms

RMSD squares the deviations before averaging, like a standard deviation ([[Variance]]). If 95 of 100 Cα atoms coincide and 5 sit 10 Å away (a flexible terminus), RMSD $= \sqrt{5 \times 10^2 / 100} = 2.24$ Å, exactly the value obtained if all 100 atoms were off by 2.24 Å. One number cannot tell a uniform small shift from a large local change: look at the per-residue deviations $d_i$ as well.

### Length dependence

Reva, Finkelstein and Skolnick superposed native structures of 142 proteins with compact structures obtained by threading them onto 364 unrelated folds: the RMSD values followed a Gaussian distribution whose mean was roughly proportional to the radius of gyration.[^reva] The radius of gyration of a compact globule grows like $N^{1/3}$ ([[Protein Tertiary Structure#Mathematical representation]]), so the RMSD expected **by chance** grows with length. They estimated that reaching 6 Å by chance needs about $10^4$ to $10^5$ random protein-like structures for chains of 60 to 80 residues, but $10^{11}$ to $10^{12}$ for 160 to 200 residues, so a 6 Å prediction should be considered quite successful.[^reva] A toy simulation shows the same scaling:

![[rmsd-length-dependence-toy.svg]]

The TM-score was designed against this: it weights each residue's deviation on a scale $d_0(L) = 1.24\sqrt[3]{L - 15} - 1.8$ Å (the orange curve), chosen so that the average score of random structure pairs does not depend on size.[^zhang]

## Advanced (L3)

- **What fitting can gain.** After centering, the minimal RMSD of two structures with radii of gyration $R_X, R_Y$ satisfies $\mathrm{RMSD}^{*2} = R_X^2 + R_Y^2 - \frac{2}{n}(\sigma_1 + \sigma_2 + d\,\sigma_3) \le R_X^2 + R_Y^2$, with $\sigma_k$ the singular values of the cross-covariance matrix ([[Kabsch Algorithm#Mathematical formulation]], Exercise 4). For unrelated structures the gain term is small and $\mathrm{RMSD}^* \approx \sqrt{R_X^2 + R_Y^2}$: a derivation of Reva's proportionality to the radius of gyration.
- **Pruned or core RMSD.** Iterative rejection of outlier pairs (PyMOL's `align` by default) reports a low RMSD on fewer atoms;[^pymol] coverage and RMSD must be quoted together, which is what scores such as GDT and the TM-score combine into one number.[^zhang]
- **Superposition-free variants.** The distance-matrix RMSD compares the internal distances $\lVert \mathbf{x}_i - \mathbf{x}_j \rVert$ of both structures ([[Distance Matrix]], [[Contact Map]]). It needs no fitting, but a mirror image has the same internal distances, so it cannot see chirality (Exercise 5).
- **Model quality.** Judging a predicted model needs more than one global number: local scores and the model's own confidence estimates are the subject of [[Structure Model Quality Assessment]].

## Mathematical representation

- Two structures of $n$ matched atoms: $X = (\mathbf{x}_1, \dots, \mathbf{x}_n)$ and $Y = (\mathbf{y}_1, \dots, \mathbf{y}_n)$, $\mathbf{x}_i, \mathbf{y}_i \in \mathbb{R}^3$ in Å. As $n \times 3$ matrices, $\mathrm{RMSD}(X, Y) = \lVert X - Y \rVert_F / \sqrt{n}$, with $\lVert \cdot \rVert_F$ the Frobenius norm (square root of the sum of squared entries).
- **Superposed RMSD**: with $SO(3)$ the rotations of space ($R^\top R = I$, $\det R = +1$) and $\mathbf{t} \in \mathbb{R}^3$,
$$\mathrm{RMSD}^*(X, Y) = \min_{R \in SO(3),\ \mathbf{t}} \sqrt{\frac{1}{n}\sum_{i=1}^{n} \lVert R\mathbf{x}_i + \mathbf{t} - \mathbf{y}_i \rVert^2}.$$
  It is symmetric, unchanged when either structure is rotated or translated, and zero exactly when the two shapes coincide after a proper rigid motion.
  > [!tip] In plain words
  > Try every way of turning and moving one structure, and keep the one that brings it closest to the other. The value is a typical distance between partner atoms. Because of the squares, a few atoms far from their partners weigh heavily.
- **Per-atom deviations** $d_i = \lVert R\mathbf{x}_i + \mathbf{t} - \mathbf{y}_i \rVert$ at the optimum: $\mathrm{RMSD}^{*2} = \frac{1}{n}\sum_i d_i^2$, the mean squared deviation.
- **Radius of gyration** $R_X = \sqrt{\frac{1}{n}\sum_i \lVert \mathbf{x}_i - \bar{\mathbf{x}} \rVert^2}$ with centroid $\bar{\mathbf{x}}$.
- **Length scale of the TM-score**: $d_0(L) = 1.24\sqrt[3]{L - 15} - 1.8$ Å for a protein of $L$ residues.[^zhang]

## Computational representation

By hand first: RMSD of matched points as given, standard library only. The two lists are invented.

```python
import math


def rmsd(X, Y):
    """RMSD of two equal-length lists of matched 3D points, as given (no fitting)."""
    if len(X) != len(Y) or not X:
        raise ValueError("need two non-empty lists of matched points")
    return math.sqrt(sum(math.dist(x, y) ** 2 for x, y in zip(X, Y)) / len(X))


# Invented 5-atom trace and a second copy with small deviations (Å).
X = [(0.0, 0.0, 0.0), (3.8, 0.0, 0.0), (5.0, 3.6, 0.0), (8.6, 4.4, 1.0), (9.9, 8.0, 1.5)]
Y = [(0.2, 0.1, 0.0), (3.7, -0.2, 0.3), (5.3, 3.5, -0.2), (8.4, 4.9, 1.1), (10.6, 7.6, 1.9)]
print(round(rmsd(X, Y), 3))

shifted = [(x + 10.0, y, z) for x, y, z in Y]          # same shape, moved 10 Å along x
print(round(rmsd(X, shifted), 3))
```

```text
0.537
10.193
```

Then with NumPy: the superposed RMSD, using the singular value decomposition derived in [[Kabsch Algorithm]], and the toy length experiment of the figure (points uniform in a ball whose volume grows linearly with $N$; not protein structures).

```python
import numpy as np


def superposed_rmsd(P, Q):
    """Minimum RMSD over rotations and translations (SVD fit, see Kabsch Algorithm)."""
    P, Q = np.asarray(P, float), np.asarray(Q, float)
    P0, Q0 = P - P.mean(axis=0), Q - Q.mean(axis=0)
    U, S, Vt = np.linalg.svd(P0.T @ Q0)
    d = np.sign(np.linalg.det(Vt.T @ U.T))           # forbid reflections
    e = (P0 ** 2).sum() + (Q0 ** 2).sum() - 2 * (S[0] + S[1] + d * S[2])
    return float(np.sqrt(max(e, 0.0) / len(P)))


print(round(superposed_rmsd(X, Y), 3), round(superposed_rmsd(X, shifted), 3))

# Toy length dependence: pairs of unrelated compact "structures", N points
# uniform in a ball of radius a * N**(1/3) (a = 2.2 Å, invented).
rng = np.random.default_rng(0)


def random_compact(n, a=2.2):
    v = rng.normal(size=(n, 3))
    v /= np.linalg.norm(v, axis=1, keepdims=True)
    return v * (a * n ** (1 / 3)) * rng.random((n, 1)) ** (1 / 3)


for n in (50, 100, 200, 400, 800):
    vals = [superposed_rmsd(random_compact(n), random_compact(n)) for _ in range(200)]
    print(n, round(np.mean(vals), 2), round(np.mean(vals) / n ** (1 / 3), 2))
```

```text
0.456 0.456
50 7.97 2.16
100 10.4 2.24
200 13.41 2.29
400 17.17 2.33
800 21.84 2.35
```

The ratio to $N^{1/3}$ settles near a constant: the chance RMSD of compact objects grows like their size.

## Worked example

> [!example] RMSD of the invented 5-atom trace, by hand
> Squared deviation of each pair, $\lVert \mathbf{x}_i - \mathbf{y}_i \rVert^2 = \Delta x^2 + \Delta y^2 + \Delta z^2$ (Å²):
>
> | $i$ | $\Delta x$ | $\Delta y$ | $\Delta z$ | squared deviation |
> |---:|---:|---:|---:|---:|
> | 1 | 0.2 | 0.1 | 0.0 | 0.05 |
> | 2 | −0.1 | −0.2 | 0.3 | 0.14 |
> | 3 | 0.3 | −0.1 | −0.2 | 0.14 |
> | 4 | −0.2 | 0.5 | 0.1 | 0.30 |
> | 5 | 0.7 | −0.4 | 0.4 | 0.81 |
>
> 1. **Sum** 1.44 Å², **mean** $1.44 / 5 = 0.288$ Å², **RMSD** $\sqrt{0.288} = 0.537$ Å, as computed above.
> 2. **One atom dominates**: atom 5 contributes $0.81 / 1.44 = 56\%$ of the sum.
> 3. **Frame matters without fitting**: translating $Y$ by 10 Å along $x$ adds 10 to every $\Delta x$, and the RMSD jumps to 10.19 Å.
> 4. **Superposition removes the frame**: the best rigid motion brings both versions to 0.456 Å, smaller than 0.537 Å because the fit also absorbs the part of the deviations that was a small overall shift and rotation.

## Common misconceptions

> [!warning] "An RMSD value means the same thing for any protein"
> Chance RMSD grows with size: reaching 6 Å by chance is far less likely for 180 residues than for 70.[^reva] Compare RMSDs only at similar lengths, or use a length-normalized score ([[TM-Score]]).[^zhang]

> [!warning] "The RMSD printed by the viewer covers the whole structure"
> After outlier rejection, the RMSD is computed on the atoms that survived; PyMOL's `align` does this by default.[^pymol] Quote the number of atoms, and the all-atom value when it differs.

> [!warning] "RMSD can compare any two structures"
> It needs the same number of atoms and a known correspondence. Two different proteins first need an alignment, which RMSD itself does not provide ([[Structural Alignment]]).

> [!warning] "RMSD 0 means the two files are identical"
> It means identical **shapes** up to a rotation and translation: the coordinates in the files can differ entirely.

## Exercises

> [!question] Exercise 1 (L2)
> Structure A has atoms at $(0,0,0)$, $(1,0,0)$, $(0,1,0)$; structure B is A translated by $(0, 0, 2)$, except that its third atom is at $(0, 1, 3)$. Compute the RMSD without fitting, then explain why the superposed RMSD is smaller.

> [!success]- Solution
> Deviations: 2, 2 and 3 Å. RMSD $= \sqrt{(4 + 4 + 9)/3} = \sqrt{17/3} = 2.38$ Å. Most of it is the common translation, which superposition removes; what remains is the 1 Å extra displacement of atom 3, shared out by the fit (the superposed RMSD is below 1 Å).

> [!question] Exercise 2 (L2)
> 100 Cα atoms: 95 coincide after superposition, 5 deviate by 10 Å. Compute the RMSD, and the uniform deviation that gives the same value. What should accompany the number in a report?

> [!success]- Solution
> $\sqrt{(5 \times 100)/100} = \sqrt{5} = 2.24$ Å; a uniform deviation of 2.24 Å on every atom gives the same RMSD. Report the per-residue deviations (or a plot of $d_i$ along the sequence) and the RMSD of the core without the outliers, with its atom count.

> [!question] Exercise 3 (L2)
> Two predicted models each sit 6 Å from their experimental structure: one of a 70-residue protein, one of a 180-residue protein. Which is the more impressive prediction, and why?

> [!success]- Solution
> The 180-residue model. By Reva et al.'s estimate, about $10^4$ to $10^5$ random compact structures would be needed to reach 6 Å by chance for 60 to 80 residues, but $10^{11}$ to $10^{12}$ for 160 to 200 residues.[^reva] The same RMSD is much less likely by chance for the longer chain.

> [!question] Exercise 4 (L3, Python)
> Show that $\mathrm{RMSD}^{*2} \le R_X^2 + R_Y^2$ for centered structures, check it on toy pairs of 50, 200 and 800 points, and print $d_0(L)$ for the same lengths.

> [!success]- Solution
> With both centered and $R$ a rotation, $\frac{1}{n}\sum \lVert R\mathbf{x}_i - \mathbf{y}_i \rVert^2 = R_X^2 + R_Y^2 - \frac{2}{n}\sum_i \mathbf{y}_i \cdot R\mathbf{x}_i$. Averaged over all rotations, $R\mathbf{x}$ points in every direction equally, so the cross term averages to 0 and the mean over rotations is $R_X^2 + R_Y^2$; the minimum is at most the mean.
> ```python
> def radius_of_gyration(P):
>     P = np.asarray(P, float)
>     return float(np.sqrt(((P - P.mean(axis=0)) ** 2).sum(axis=1).mean()))
>
>
> for n in (50, 200, 800):
>     A, B = random_compact(n), random_compact(n)
>     bound = np.hypot(radius_of_gyration(A), radius_of_gyration(B))
>     d0 = 1.24 * (n - 15) ** (1 / 3) - 1.8
>     print(n, round(superposed_rmsd(A, B), 2), "<=", round(bound, 2), "d0 =", round(d0, 2))
> ```
> ```text
> 50 7.82 <= 8.66 d0 = 2.26
> 200 13.33 <= 14.02 d0 = 5.27
> 800 22.13 <= 22.66 d0 = 9.64
> ```
> Unrelated objects sit just under the bound: fitting gains little, and the chance RMSD tracks the size. $d_0$ grows with $L$ for the same reason.[^zhang]

> [!question] Exercise 5 (L3, Python)
> Implement the distance-matrix RMSD and compute it for $(X, \text{shifted})$, $(X, Y)$ and $(X, \text{mirror image of } Y)$. Compare with the superposed RMSD of the mirror image. What can the superposition-free measure not detect?

> [!success]- Solution
> ```python
> def drmsd(P, Q):
>     P, Q = np.asarray(P, float), np.asarray(Q, float)
>     DP = np.linalg.norm(P[:, None] - P[None], axis=-1)
>     DQ = np.linalg.norm(Q[:, None] - Q[None], axis=-1)
>     i, j = np.triu_indices(len(P), k=1)
>     return float(np.sqrt(((DP[i, j] - DQ[i, j]) ** 2).mean()))
>
>
> print(round(drmsd(X, shifted), 3), round(drmsd(X, Y), 3))
> mirror = [(-x, y, z) for x, y, z in Y]                 # mirror image of Y
> print(round(drmsd(X, mirror), 3), round(superposed_rmsd(X, mirror), 3))
> ```
> ```text
> 0.258 0.258
> 0.258 0.789
> ```
> Translation changes nothing, as expected without fitting. A reflection preserves all internal distances, so the distance-matrix RMSD of the mirror image equals that of $Y$, while the superposed RMSD, restricted to proper rotations, rises from 0.456 to 0.789 Å. Internal distances cannot tell a structure from its mirror image (wrong chirality).

## Mastery checklist

- [ ] 1 Recognized: I can define RMSD and give its unit.
- [ ] 2 Understood: I can explain why correspondence, atom set and superposition must be stated, and why outliers and length inflate RMSD.
- [ ] 3 Practiced: I can compute raw and superposed RMSD in Python and reproduce the length experiment.
- [ ] 4 Applied: I compared a predicted model with an experimental structure, reporting RMSD with atom count, per-residue deviations and a length-normalized score.
- [ ] 5 Explained: I can teach the length dependence (Reva, TM-score), pruned versus all-atom RMSD, and what superposition-free measures miss.

## References

[^kabsch76]: [[Kabsch 1976 - A Solution for the Best Rotation to Relate Two Sets of Vectors]], *Acta Crystallographica* A32.
[^wwpdb]: [[Worldwide Protein Data Bank]], PDBx/mmCIF dictionary, `Cartn_x/y/z` in Å.
[^pymol]: [[PyMOL]], wiki page for `align` (refinement cycles that reject outliers; RMSD after rejection; `cycles=0`).
[^reva]: [[Reva 1998 - What Is the Probability of a Chance Prediction of a Protein Structure with an RMSD of 6 Å]], *Folding & Design*, abstract.
[^zhang]: [[Zhang 2004 - Scoring Function for Automated Assessment of Protein Structure Template Quality]], *Proteins*.
