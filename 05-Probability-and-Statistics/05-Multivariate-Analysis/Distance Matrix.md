---
aliases:
  - Dissimilarity Matrix
  - Pairwise Distance Matrix
  - Condensed Distance Matrix
  - Matrice de distances
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Distance Metric]]"
  - "[[Symmetric Matrix]]"
  - "[[Matrix]]"
  - "[[Broadcasting]]"
  - "[[Big O Notation]]"
related:
  - "[[Covariance Matrix]]"
  - "[[Jaccard Index]]"
  - "[[Hierarchical Clustering]]"
  - "[[UPGMA]]"
  - "[[Neighbor Joining]]"
  - "[[Multidimensional Scaling]]"
  - "[[Heatmap]]"
  - "[[Batch Effect]]"
  - "[[Graph-Based Clustering]]"
  - "[[Evolutionary Distance]]"
projects:
  - "[[08-phylogenetic-engine]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Saitou 1987 - The Neighbor-Joining Method]]"
  - "[[Inferring Phylogenies (Felsenstein)]]"
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Modern Statistics for Modern Biology (Holmes)]]"
  - "[[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]]"
  - "[[Luecken 2019 - Current Best Practices in Single-Cell RNA-Seq Analysis - A Tutorial]]"
---

# Distance Matrix

> [!abstract]
> A distance matrix stores the distance between every pair of $n$ objects (samples, sequences, genomes): $n(n-1)/2$ numbers that are the whole input of tree building by UPGMA and neighbor joining, of hierarchical clustering and of the sample-to-sample checks that catch failed or mislabeled samples.

## Definition

For objects $x_1, \dots, x_n$ and a dissimilarity $d$ ([[Distance Metric]]), the **distance matrix** is the $n \times n$ matrix $D$ with $D_{ij} = d(x_i, x_j)$. It has a zero diagonal and, for a symmetric $d$, is a [[Symmetric Matrix]], so the $n(n-1)/2$ entries above the diagonal determine it. Distance-based tree methods take such a matrix as their only input: neighbor joining starts from a matrix of evolutionary distances between sequences, and UPGMA from any distance matrix.[^saitou][^compeau]

## Why it matters

- **Trees.** [[UPGMA]] and [[Neighbor Joining]] turn a distance matrix between sequences or genomes into a tree; the matrix, not the sequences, is what they read ([[Evolutionary Distance]]).[^compeau][^felsenstein] Building it correctly (symmetric, zero diagonal, labels in the right order) is the first module of [[08-phylogenetic-engine]], and [[bio-algorithms]] provides it as a reusable component.
- **Clustering and ordination.** Hierarchical clustering only needs the dissimilarity between each pair of observations, and so does ordination of a distance matrix ([[Hierarchical Clustering]], [[Multidimensional Scaling]]).[^isl]
- **Quality control.** A heatmap of sample-to-sample distances, ordered by clustering, shows at a glance whether replicates resemble each other, whether one sample is an outlier and whether samples group by processing batch rather than by biology ([[Heatmap]], [[Batch Effect]]).[^holmes][^leek]
- **Scale.** The matrix grows as $n^2$: fine for 100 genomes, impossible for a million cells, which is why single-cell pipelines work with a nearest-neighbour graph instead (Advanced).[^luecken]

```mermaid
flowchart LR
    A["Expression profiles"] -->|"Euclidean, 1 - r"| D["Distance matrix<br/>n(n-1)/2 values"]
    S["Aligned sequences"] -->|"p-distance, model distance"| D
    K["Genomes as k-mer sets"] -->|"Jaccard, Mash"| D
    D --> U["UPGMA, neighbor joining<br/>(trees)"]
    D --> H["Hierarchical clustering<br/>(dendrogram, heatmap)"]
    D --> M["Multidimensional scaling<br/>(ordination)"]
    D --> Q["Sample QC<br/>(nearest replicate, outliers)"]
```

## Core (L2)

### Computing it

- **All pairs**: $n(n-1)/2$ evaluations of $d$, each costing $O(p)$ for $p$ features, so $O(n^2 p)$ time ([[Big O Notation]]). The diagonal is free and symmetry halves the work.
- **Vectorized**: one broadcast expression computes all Euclidean, Hamming or p-distances at once ([[Broadcasting]]); SciPy's `pdist` returns the condensed vector and `squareform` the square matrix; `cdist` computes the rectangular $n \times m$ matrix between two different sets (queries against references).
- **Choose the distance first**: transformation and distance decide everything downstream ([[Distance Metric]]).

### Storing it

![[symmetric-matrix-condensed-storage.svg]]

The **condensed** form keeps the upper triangle row by row in a vector of length $n(n-1)/2$ (figure from [[Symmetric Matrix]]). Pair $(i, j)$ with $i < j$ (0-based) sits at position $k = ni - \frac{i(i+1)}{2} + (j - i - 1)$ (derivation below). In float64:

| $n$ | Pairs $n(n-1)/2$ | Memory |
|---:|---:|---:|
| 96 samples | 4,560 | 36 KB |
| 10,000 genomes or cells | 49,995,000 | 400 MB |
| 1,000,000 cells | ≈ $5 \times 10^{11}$ | 4 TB |

### Reading it for quality control

Two questions catch most problems: **is each sample's nearest neighbour a replicate of the same condition?** and **is any sample far from all others?** A mislabeled sample sits next to the other condition's replicates; a failed library is far from everyone; a batch effect makes samples processed together closer than samples of the same condition.[^leek] The Worked example applies the first test.

## Advanced (L3)

**Is the matrix tree-like?** Tree methods assume more than a metric.
- **Additive** matrices are exactly those produced by path lengths in a weighted tree. A matrix is additive if and only if, for every quartet of leaves $i, j, k, l$, the two largest of the three sums $D_{ij} + D_{kl}$, $D_{ik} + D_{jl}$, $D_{il} + D_{jk}$ are equal (the **four-point condition**).[^compeau] On an additive matrix, neighbor joining reconstructs the tree exactly.[^compeau]
- **Ultrametric** matrices come from rooted trees with all leaves equidistant from the root (a molecular clock): in every triple, the two largest distances are equal. UPGMA produces ultrametric trees, so it can misplace lineages when rates vary.[^compeau]
- Real distance matrices are neither, exactly: the size of the violations measures how much the data disagree with any tree.[^felsenstein] Testing all quartets costs $O(n^4)$; code below.

**When $n$ is large.** For $10^5$ to $10^6$ cells the full matrix cannot be stored (table above). Single-cell pipelines compute distances in a reduced PCA space and keep only each cell's $k$ nearest neighbours, a sparse graph with $nk$ edges that feeds graph-based clustering and embeddings ([[Graph-Based Clustering]]).[^luecken] Genome collections are compared through small sketches rather than full k-mer sets ([[Jaccard Index]]).

## Mathematical representation

- $D \in \mathbb{R}_{\ge 0}^{n \times n}$, $D_{ii} = 0$, $D = D^\top$ for symmetric $d$; number of free entries $\binom{n}{2} = n(n-1)/2$.
- **Condensed index.** Rows $0, \dots, i-1$ contribute $(n-1) + (n-2) + \dots + (n-i) = ni - \frac{i(i+1)}{2}$ entries; in row $i$, pair $(i, j)$ is the $(j - i - 1)$-th entry after the diagonal. Hence $k(i, j) = ni - \frac{i(i+1)}{2} + j - i - 1$ for $0 \le i < j < n$, ranging over $0, \dots, \binom n2 - 1$.
- **Euclidean distances from a Gram matrix**: $D^{(2)} = \mathbf{g}\mathbf{1}^\top + \mathbf{1}\mathbf{g}^\top - 2G$ with $G = XX^\top$ ([[Symmetric Matrix#Mathematical representation]]).
- **Four-point condition**: for all distinct $i, j, k, l$, with $\{s_1 \le s_2 \le s_3\}$ the sorted values of $D_{ij} + D_{kl}$, $D_{ik} + D_{jl}$, $D_{il} + D_{jk}$: $s_2 = s_3$.[^compeau]
- **Ultrametric condition**: for all $i, j, k$, $D_{ik} \le \max(D_{ij}, D_{jk})$, equivalently the two largest of the three distances are equal.
- **Cost**: time $O(n^2 p)$, memory $n(n-1)/2$ values; four-point test $\binom n4 = O(n^4)$ quartets, ultrametric test $\binom n3$ triples.

## Computational representation

A condensed matrix by hand, its index function, a nearest-neighbour QC table, a check against SciPy, memory sizes, and tests for additive and ultrametric matrices.

```python
import math
from itertools import combinations

samples = {                     # invented log2 expression, 5 genes
    "c1": [5.0, 8.1, 3.2, 6.0, 7.5],
    "c2": [5.2, 7.9, 3.0, 6.2, 7.4],
    "c3": [4.9, 8.3, 3.1, 5.8, 7.7],
    "t1": [7.1, 6.0, 5.2, 6.1, 7.6],
    "t2": [7.3, 5.8, 5.0, 5.9, 7.3],
    "t3": [5.1, 8.0, 3.3, 6.1, 7.6],
}
names = list(samples)
n = len(names)

# Condensed storage: the n(n-1)/2 distances above the diagonal, row by row
condensed = [math.dist(samples[a], samples[b]) for a, b in combinations(names, 2)]

def index(i, j, n):
    """Position of pair (i, j), i != j, in the condensed vector (0-based)."""
    if i > j:
        i, j = j, i
    return n * i - i * (i + 1) // 2 + (j - i - 1)

def dist(i, j):
    return 0.0 if i == j else condensed[index(i, j, n)]

print(len(condensed), n * (n - 1) // 2)
for i, a in enumerate(names):
    print(a, [round(dist(i, j), 2) for j in range(n)])
for i, a in enumerate(names):
    j = min((j for j in range(n) if j != i), key=lambda j: dist(i, j))
    print(a, "->", names[j], round(dist(i, j), 2))

import numpy as np
from scipy.spatial.distance import pdist, squareform
X = np.array(list(samples.values()))
print(np.allclose(pdist(X), condensed), squareform(pdist(X)).shape)
for m in (96, 10_000, 1_000_000):
    pairs = m * (m - 1) // 2
    print(m, pairs, pairs * 8, "bytes")

def four_point_ok(D, tol=1e-9):
    """True if every quartet satisfies the four-point condition (additive matrix)."""
    for i, j, k, l in combinations(range(len(D)), 4):
        s = sorted([D[i][j] + D[k][l], D[i][k] + D[j][l], D[i][l] + D[j][k]])
        if s[2] - s[1] > tol:
            return False
    return True

def ultrametric_ok(D, tol=1e-9):
    """True if in every triple the two largest distances are equal."""
    for i, j, k in combinations(range(len(D)), 3):
        s = sorted([D[i][j], D[i][k], D[j][k]])
        if s[2] - s[1] > tol:
            return False
    return True

# Leaves A, B, C, D of the invented tree ((A:2,B:3):1,(C:4,D:1))
T = [[0, 5, 7, 4], [5, 0, 8, 5], [7, 8, 0, 5], [4, 5, 5, 0]]
P = [row[:] for row in T]; P[0][3] = P[3][0] = 5          # one perturbed entry
print(four_point_ok(T), four_point_ok(P), ultrametric_ok(T))
U = [[0, 2, 6], [2, 0, 6], [6, 6, 0]]                      # ((A:1,B:1):2,C:3)
print(ultrametric_ok(U), four_point_ok(U))
```

```text
15 15
c1 [0.0, 0.41, 0.37, 3.58, 3.72, 0.22]
c2 [0.41, 0.0, 0.71, 3.48, 3.59, 0.4]
c3 [0.37, 0.71, 0.0, 3.83, 3.97, 0.52]
t1 [3.58, 3.48, 3.83, 0.0, 0.5, 3.41]
t2 [3.72, 3.59, 3.97, 0.5, 0.0, 3.56]
t3 [0.22, 0.4, 0.52, 3.41, 3.56, 0.0]
c1 -> t3 0.22
c2 -> t3 0.4
c3 -> c1 0.37
t1 -> t2 0.5
t2 -> t1 0.5
t3 -> c1 0.22
True (6, 6)
96 4560 36480 bytes
10000 49995000 399960000 bytes
1000000 499999500000 3999996000000 bytes
True False False
True True
```

`combinations(names, 2)` enumerates pairs in exactly the condensed order, which is why the hand-built vector equals `pdist`. A three-leaf matrix has no quartet, so `four_point_ok(U)` is vacuously true; every ultrametric matrix is also additive.

## Worked example

> [!example] Finding a mislabeled sample (invented data, code above)
> Six RNA-seq samples, three controls (`c`) and three treated (`t`), five genes on the log scale.
> 1. **Compute** the 15 Euclidean distances (condensed vector) and expand to the $6 \times 6$ matrix printed above.
> 2. **Block structure.** Distances within `c1`, `c2`, `c3` are 0.37 to 0.71; between controls and `t1`, `t2` they are 3.5 to 4. The matrix shows two groups.
> 3. **Nearest neighbours.** `t1` and `t2` are each other's nearest neighbour (0.5). But `t3`'s nearest neighbour is `c1` (0.22), and it sits at 0.22 to 0.52 from all three controls and at 3.4 to 3.6 from the other treated samples.
> 4. **Diagnosis.** `t3` has a control profile: a sample swap or labeling error is the first hypothesis, checked against the lab records (or against sex-chromosome genes or genotypes) before any differential expression test. Excluding or relabeling it changes the design from 3 + 3 to 4 + 2 or 3 + 2.
> 5. **What the matrix cannot say.** Distances show that `t3` resembles the controls, not why: a failed treatment would look the same.

## Common misconceptions

> [!warning] "Any table of pairwise numbers can go into a tree method"
> UPGMA and neighbor joining expect dissimilarities (zero diagonal, larger = more different) that are close to ultrametric or additive. Similarities (shared k-mers, correlations, alignment scores) must be converted first, and a matrix far from additive gives a tree whose shape is not supported by the data.[^compeau]

> [!warning] "The full square matrix is the natural storage"
> It stores every value twice plus a zero diagonal. The condensed vector halves memory, and above about $10^5$ objects neither fits: use a sparse nearest-neighbour graph.[^luecken]

> [!warning] "Rows and labels stay aligned by themselves"
> Reordering samples (sorting, filtering, merging metadata) without reordering both rows and columns of $D$ silently pairs distances with the wrong names. Keep labels with the matrix (a labeled data frame or the condensed order of a fixed name list) and assert symmetry and a zero diagonal after every operation.

## Exercises

> [!question] Exercise 1 (L2)
> How many distances, and how many bytes in float64, does a condensed matrix need for 384 samples? By what factor does memory grow when the number of samples doubles?

> [!success]- Solution
> $384 \times 383 / 2 = 73{,}536$ distances, $588{,}288$ bytes (about 0.6 MB). Doubling $n$ multiplies $n(n-1)/2$ by about 4: memory and time are quadratic.

> [!question] Exercise 2 (L2)
> With $n = 6$ objects (0-based), at which condensed position is the pair $(2, 5)$? Which pair is at position 9?

> [!success]- Solution
> $k = 6 \cdot 2 - \frac{2 \cdot 3}{2} + (5 - 2 - 1) = 12 - 3 + 2 = 11$. Rows 0 and 1 hold positions 0-4 and 5-8; row 2 starts at $6 \cdot 2 - 3 = 9$ with the pair $(2, 3)$. So position 9 is $(2, 3)$ and position 11 is $(2, 5)$, as the formula says.

> [!question] Exercise 3 (L3)
> Is the matrix below (invented, leaves A, B, C, D) additive? If so, draw a tree that realizes it.
> $$D = \begin{pmatrix} 0 & 3 & 8 & 9 \\ 3 & 0 & 9 & 10 \\ 8 & 9 & 0 & 5 \\ 9 & 10 & 5 & 0 \end{pmatrix}$$

> [!success]- Solution
> Sums: $D_{AB} + D_{CD} = 3 + 5 = 8$, $D_{AC} + D_{BD} = 8 + 10 = 18$, $D_{AD} + D_{BC} = 9 + 9 = 18$. The two largest are equal: additive. The smallest sum pairs A with B and C with D; the internal edge has length $(18 - 8)/2 = 5$. Limbs: $a + b = 3$, $c + d = 5$, $a + 5 + c = 8$, $a + 5 + d = 9$, $b + 5 + c = 9$, giving $a = 1$, $b = 2$, $c = 2$, $d = 3$: the tree ((A:1, B:2):5, (C:2, D:3)). Check: $D_{BD} = 2 + 5 + 3 = 10$.

> [!question] Exercise 4 (L3, Python)
> Using `four_point_ok` and `ultrametric_ok`, test the matrix of Exercise 3. Then add 1 to $D_{AB}$ (both entries) and test again. Explain each result.

> [!success]- Solution
> ```python
> D = [[0, 3, 8, 9], [3, 0, 9, 10], [8, 9, 0, 5], [9, 10, 5, 0]]
> print(four_point_ok(D), ultrametric_ok(D))
> D2 = [row[:] for row in D]; D2[0][1] = D2[1][0] = 4
> print(four_point_ok(D2), ultrametric_ok(D2))
> ```
> Output: `True False`, then `True False`. $D$ is additive but not ultrametric: in the triple A, B, C the distances 3, 8, 9 have unequal largest values, because the leaves are not equidistant from any root (no clock). Changing $D_{AB}$ only changes the smallest sum (now 9 against 18 and 18): the condition still holds, and the new tree has longer A and B limbs and a shorter internal edge, $(18 - 9)/2 = 4.5$.

## Mastery checklist

- [ ] 1 Recognized: I can say what a distance matrix contains and name three methods that take one as input.
- [ ] 2 Understood: I can explain condensed storage, the $O(n^2)$ cost, and what additive and ultrametric matrices mean for tree building.
- [ ] 3 Practiced: I can build a distance matrix by hand and with `pdist`/`squareform`/`cdist`, index the condensed form, and test the four-point condition.
- [ ] 4 Applied: [[08-phylogenetic-engine]] builds a validated distance matrix (symmetry, zero diagonal, labels) from an alignment, and I used a sample distance matrix to check the replicates of a real dataset.
- [ ] 5 Explained: I can teach when a distance matrix is the right representation, when it does not fit in memory and what replaces it, and how tree methods depend on its structure.

## References

[^saitou]: [[Saitou 1987 - The Neighbor-Joining Method]], *Molecular Biology and Evolution*.
[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "Which Animal Gave Us SARS?" (distance matrices, additive and ultrametric trees, UPGMA, neighbor joining).
[^felsenstein]: [[Inferring Phylogenies (Felsenstein)]], distance matrix methods.
[^isl]: [[An Introduction to Statistical Learning (James)]], unsupervised learning chapter (hierarchical clustering from dissimilarities).
[^holmes]: [[Modern Statistics for Modern Biology (Holmes)]], exploration and structure part (distances, clustering and heatmaps).
[^leek]: [[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]], *Nature Reviews Genetics*.
[^luecken]: [[Luecken 2019 - Current Best Practices in Single-Cell RNA-Seq Analysis - A Tutorial]], *Molecular Systems Biology*.
