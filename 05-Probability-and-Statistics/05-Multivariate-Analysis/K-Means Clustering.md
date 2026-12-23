---
aliases:
  - K-Means
  - k-means
  - Lloyd's Algorithm
  - Within-Cluster Sum of Squares
  - WCSS
  - Méthode des k-moyennes
tags:
  - type/algorithm
  - domain/statistics
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Clustering]]"
  - "[[Distance Metric]]"
  - "[[Vector Norm]]"
  - "[[Measure of Central Tendency]]"
  - "[[Variance]]"
related:
  - "[[Hierarchical Clustering]]"
  - "[[Cluster Validation]]"
  - "[[Mixture Model]]"
  - "[[Expectation-Maximization Algorithm]]"
  - "[[Principal Component Analysis]]"
  - "[[Standard Score]]"
  - "[[Graph-Based Clustering]]"
  - "[[Single-Cell Clustering]]"
  - "[[K-Nearest Neighbors Algorithm]]"
projects: []
sources:
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Modern Statistics for Modern Biology (Holmes)]]"
  - "[[Lloyd 1982 - Least Squares Quantization in PCM]]"
---

# K-Means Clustering

> [!abstract]
> K-means splits $n$ points into $k$ groups so that each point is as close as possible to the mean of its group, by alternating two easy steps until nothing changes: assign every point to its nearest center, then move every center to the mean of its points.

## Problem

- **Input**: $n$ points $x_1, \dots, x_n \in \mathbb{R}^p$ (rows of a data matrix: samples, cells or genes) and the number of clusters $k$, chosen in advance.
- **Output**: a partition into $k$ non-overlapping clusters $C_1, \dots, C_k$ and their centers $\mu_1, \dots, \mu_k$, with a small **within-cluster sum of squares** (Mathematical formulation).[^isl]
- **Biological use**: partitioning genes into groups with similar expression profiles across conditions, or cells into putative types and states, usually after [[Principal Component Analysis]] has reduced thousands of genes to a few dozen components. K-means stores no distance matrix, so it scales to datasets where [[Hierarchical Clustering]] cannot.

## Intuition

The problem looks circular. If the centers were known, each point would simply join the nearest one. If the clusters were known, the best center of each would be its mean. Lloyd's algorithm breaks the circle by guessing one side and alternating: assign, update, assign, update. Each step can only lower the objective, so the process settles.[^isl] The iteration carries the name of Stuart Lloyd, who studied the same alternation to design optimal least-squares quantizers for pulse-code modulation.[^lloyd]

![[k-means-lloyd-iterations.svg]]

## Mathematical formulation

With $\mu_j = \frac{1}{|C_j|}\sum_{i \in C_j} x_i$ the mean of cluster $j$, k-means seeks the partition minimizing

$$
W(C_1, \dots, C_k) = \sum_{j=1}^{k} \sum_{i \in C_j} \lVert x_i - \mu_j \rVert^2,
$$

the total squared Euclidean distance of points to their cluster mean. ISL writes the same objective as $\sum_j \frac{1}{|C_j|} \sum_{i, i' \in C_j} \lVert x_i - x_{i'} \rVert^2$, which equals $2W$ ([[Clustering#Mathematical representation]]).[^isl]

> [!tip] In plain words
> In each cluster, take the straight-line distance from every point to the center, square it and add up; then add the clusters. Tight groups give a small total. If 1 and 3 form a group, and 10 and 12 another, the total is 4.

**Why the two steps work.**

1. **Assignment.** For fixed centers, each term $\lVert x_i - \mu_{j} \rVert^2$ is smallest when $x_i$ goes to its nearest center, so reassigning cannot increase $W$.
2. **Update.** For a fixed cluster $C$ with mean $\bar x$ and any point $m$, expanding around $\bar x$ gives $\sum_{i \in C} \lVert x_i - m \rVert^2 = \sum_{i \in C} \lVert x_i - \bar x \rVert^2 + |C|\,\lVert \bar x - m \rVert^2$, because the cross term $2(\bar x - m)^\top \sum_{i}(x_i - \bar x)$ vanishes. The mean is therefore the best center, and moving to it cannot increase $W$.

$W$ never increases and there are finitely many partitions, so the algorithm stops after finitely many iterations at a partition that neither step can improve: a **local** minimum, not necessarily the global one.[^isl]

**Geometry of the assignment.** A point is equidistant from centers $\mu_a$ and $\mu_b$ when $\lVert x - \mu_a \rVert^2 = \lVert x - \mu_b \rVert^2$, i.e. $2x^\top(\mu_b - \mu_a) = \lVert \mu_b \rVert^2 - \lVert \mu_a \rVert^2$: a hyperplane, the perpendicular bisector of the two centers (dashed lines in the figure). Clusters are therefore convex polyhedral regions (Voronoi cells), which is the root of the shape assumptions below.

**Within plus between.** With $\bar x$ the overall mean, the total sum of squares splits as $T = \sum_i \lVert x_i - \bar x \rVert^2 = W + B$, where $B = \sum_j |C_j|\,\lVert \mu_j - \bar x \rVert^2$ (apply the update identity to each cluster with $m = \bar x$). $T$ is fixed by the data, so minimizing the spread inside clusters is the same as maximizing the separation of their means.

## Algorithm

```text
K-MEANS(x_1..x_n, k):
    choose k initial centers (e.g. k distinct data points at random)
    repeat:
        assignment: label(i) <- argmin_j ||x_i - mu_j||^2     for every point i
        if no label changed: stop
        update: mu_j <- mean of the points labelled j          for every cluster j
    return labels, centers
run the whole procedure from several random starts; keep the run with the smallest W
```

ISL's version starts instead from a random assignment of points to clusters, then alternates update and assignment;[^isl] both are Lloyd iterations. An empty cluster needs a rule (keep the old center, or restart it at a far point).

## Complexity

One assignment step computes $nk$ squared distances in $p$ dimensions, $O(nkp)$; the update is $O(np)$. With $t$ iterations and $r$ random starts the total is $O(rtnkp)$, and memory is the data itself, $O(np + kp)$.

| | Time | Space |
|---|---|---|
| Lloyd's algorithm ($t$ iterations, $r$ starts) | $O(rtnkp)$ | $O(np + kp)$ |
| [[Hierarchical Clustering]] (naive) | $O(n^3)$, plus $O(n^2 p)$ for distances | $O(n^2)$ |
| Exact minimization of $W$ | the number of partitions into $k$ groups grows almost like $k^n$; no practical exact method for large $n$[^isl] | |

## Implementation

Standard library first, on the six invented cells of the Worked example:

```python
import random

def sq_dist(u, v):
    return sum((a - b) ** 2 for a, b in zip(u, v))

def mean(points):
    return [sum(coords) / len(points) for coords in zip(*points)]

def kmeans(points, k, centers=None, seed=0, max_iter=100):
    """Lloyd's algorithm. Returns labels, centers and the objective W after each update."""
    rng = random.Random(seed)
    centers = [list(c) for c in (centers or rng.sample(points, k))]
    labels, history = None, []
    for _ in range(max_iter):
        new = [min(range(k), key=lambda j: sq_dist(x, centers[j])) for x in points]  # assign
        if new == labels:                     # no point changed cluster: converged
            break
        labels = new
        for j in range(k):                    # update
            members = [x for x, lab in zip(points, labels) if lab == j]
            if members:                       # an empty cluster keeps its center
                centers[j] = mean(members)
        history.append(sum(sq_dist(x, centers[lab]) for x, lab in zip(points, labels)))
    return labels, centers, history

cells = [[1], [2], [4], [7], [9], [10]]       # invented log-expression of one gene in 6 cells
labels, centers, history = kmeans(cells, 2, centers=[[1], [2]])
print(labels, [round(c[0], 3) for c in centers], [round(w, 3) for w in history])
```

```text
[0, 0, 0, 1, 1, 1] [2.333, 8.667] [45.2, 21.5, 9.333]
```

### Restarts and the choice of $k$

A vectorized version, run from 20 random starts on 100 invented cells drawn around four centers, then the best $W$ (over 10 starts) for $k = 1, \dots, 8$:

```python
import numpy as np

def kmeans_np(X, k, rng, max_iter=100):
    C = X[rng.choice(len(X), size=k, replace=False)]           # k distinct data points
    for _ in range(max_iter):
        d2 = ((X[:, None, :] - C[None, :, :]) ** 2).sum(axis=2)  # n x k squared distances
        labels = d2.argmin(axis=1)
        newC = np.array([X[labels == j].mean(axis=0) if np.any(labels == j) else C[j]
                         for j in range(k)])
        if np.allclose(newC, C):
            break
        C = newC
    return labels, C, float(((X - C[labels]) ** 2).sum())

rng = np.random.default_rng(7)
means = np.array([[0, 0], [4, 0], [0, 4], [4, 4]])            # invented: 4 groups of 25 cells
X = np.vstack([rng.normal(m, 0.7, size=(25, 2)) for m in means])
runs = [kmeans_np(X, 4, rng)[2] for _ in range(20)]
vals, counts = np.unique(np.round(runs, 1), return_counts=True)
print(dict(zip(vals.tolist(), counts.tolist())))
W = [min(kmeans_np(X, k, rng)[2] for _ in range(10)) for k in range(1, 9)]
print([round(w, 1) for w in W])
```

```text
{73.0: 18, 265.3: 1, 294.6: 1}
[907.7, 475.9, 271.4, 73.0, 65.0, 57.1, 49.7, 45.4]
```

- **Restarts.** Two of the 20 runs stopped in poor local minima, with $W$ three to four times higher than the best; keeping the smallest $W$ over many starts is the standard remedy.[^isl]
- **Choosing $k$.** The best $W$ always decreases with $k$ (with $k = n$ it is 0), so $W$ cannot be minimized over $k$. Look instead for the **elbow** where adding a cluster stops paying: here $W$ drops 3.7-fold from $k = 3$ to $k = 4$, then by only 8 to 13 % per extra cluster. The **gap statistic** formalizes the elbow by comparing $\log W(k)$ with its value on reference data without clusters.[^msmb] Silhouette widths and stability under resampling are treated in [[Cluster Validation]]. On real data the elbow is often vague, and biological knowledge (expected cell types, known markers) weighs as much as any criterion.

## Worked example

> [!example] Lloyd's algorithm by hand (the six invented cells above)
> Values $1, 2, 4, 7, 9, 10$, $k = 2$, deliberately poor starting centers $\mu_1 = 1$, $\mu_2 = 2$.
>
> | Iteration | Boundary (midpoint) | Cluster 1 | Cluster 2 | New centers | $W$ |
> |---|---|---|---|---|---|
> | 1 | 1.5 | {1} | {2, 4, 7, 9, 10} | 1, 6.4 | 45.2 |
> | 2 | 3.7 | {1, 2} | {4, 7, 9, 10} | 1.5, 7.5 | 21.5 |
> | 3 | 4.5 | {1, 2, 4} | {7, 9, 10} | 2.333, 8.667 | 9.333 |
> | 4 | 5.5 | {1, 2, 4} | {7, 9, 10} | unchanged: stop | 9.333 |
>
> In one dimension the boundary between two centers is their midpoint. Iteration 1: $W = 0 + 4.4^2 + 2.4^2 + 0.6^2 + 2.6^2 + 3.6^2 = 45.2$. Iteration 3: $W = 1.333^2 + 0.333^2 + 1.667^2 + 1.667^2 + 0.333^2 + 1.333^2 = 9.333$. Each step lowers $W$, and the run ends at the natural split between low and high expressers even from a bad start. Between groups, $B = 3 \times 3.167^2 + 3 \times 3.167^2 = 60.17$ with the overall mean 5.5, and $T = W + B = 69.5$.

## Limitations

> [!warning] The objective assumes round, comparable clusters
> Squared Euclidean distance to a mean favors compact, roughly spherical clusters of similar spread, separated by flat boundaries. On two long parallel bands (figure, panel 3) k-means cuts across them, and the truth is not a local minimum it missed: its own split has $W = 388$ against $977$ for the true bands (Exercise 5). A better optimizer cannot fix a wrong objective; change the method ([[Hierarchical Clustering]] with single linkage, [[Graph-Based Clustering]]) or the representation.

> [!warning] Scale decides the clusters
> A gene measured in raw counts (values in the hundreds) dominates one on a log scale (values near 1), whatever their biology. Transform and, when variables are not comparable, standardize before clustering ([[Standard Score]], Exercise 3).[^isl]

> [!warning] Means are pulled by outliers, and every point is assigned
> One extreme cell moves its cluster center and can even capture a center for itself. K-means has no "noise" category: doublets and damaged cells are forced into some cluster. K-medoids methods (centers restricted to data points, such as partitioning around medoids) are more robust.[^msmb]

> [!warning] Local minima and a fixed $k$
> Results depend on the starting centers (Restarts above) and on a $k$ chosen in advance. A $k$-cluster answer is not evidence that $k$ groups exist: k-means will cut a structureless cloud into $k$ pieces just as readily ([[Cluster Validation]]).

## Variants and successors

- **K-medoids** (PAM): centers are actual data points and any dissimilarity can be used, including correlation distances.[^msmb]
- **Gaussian [[Mixture Model]]s** fitted by the [[Expectation-Maximization Algorithm]]: soft assignments and one covariance per cluster, so clusters may be elliptical and of different sizes (Advanced).
- **Ward's [[Hierarchical Clustering]]**: the same objective optimized greedily by merging; a tree cut at $k$ can seed k-means.
- **[[Graph-Based Clustering]]** on a nearest-neighbor graph: no spherical assumption and no $k$ fixed in advance, studied with [[Single-Cell Clustering]] at M1.
- Not to be confused with the [[K-Nearest Neighbors Algorithm]], a supervised classifier: its $k$ counts neighbors, not clusters.

## Advanced (L3)

**K-means is hard-assignment EM.** Model the data as a mixture of $k$ Gaussians with equal weights and the same spherical covariance $\sigma^2 I$. The E-step of EM gives point $i$ the responsibility $r_{ij} = \exp(-\lVert x_i - \mu_j \rVert^2 / 2\sigma^2) / \sum_l \exp(-\lVert x_i - \mu_l \rVert^2 / 2\sigma^2)$ for cluster $j$, and the M-step sets $\mu_j$ to the $r$-weighted mean. As $\sigma^2 \to 0$, the term of the nearest center dominates both sums, $r_{ij}$ tends to 1 for the nearest center and 0 for the others, and the two EM steps become exactly the assignment and update steps. K-means is therefore a mixture model with its assumptions frozen (equal, spherical, vanishing spread); relaxing them gives back elliptical clusters, unequal sizes and uncertainty of membership ([[Mixture Model]]).

**Where to run it.** Distances in thousands of noisy dimensions are dominated by noise ([[Dimensionality Reduction]]), so k-means on cells or samples is usually run on the first principal components rather than on all genes. Clustering genes is the transposed problem: points are genes, coordinates are samples, and centering and scaling each gene (row z-scores) makes the clustering follow the shape of the profile rather than its level ([[Standard Score]]).

## Exercises

> [!question] Exercise 1 (L2)
> Run Lloyd's algorithm by hand on $1, 3, 4, 10, 12$ with $k = 2$ and starting centers $1$ and $3$. Give the clusters, centers and $W$ at each iteration.

> [!success]- Solution
> Iteration 1: boundary 2, clusters $\{1\}$, $\{3, 4, 10, 12\}$, centers $1$ and $7.25$, $W = 4.25^2 + 3.25^2 + 2.75^2 + 4.75^2 = 58.75$. Iteration 2: boundary 4.125, clusters $\{1, 3, 4\}$, $\{10, 12\}$, centers $2.667$ and $11$, $W = 1.667^2 + 0.333^2 + 1.333^2 + 1 + 1 = 6.667$. Iteration 3: boundary 6.83, no change, stop. `kmeans([[1],[3],[4],[10],[12]], 2, centers=[[1],[3]])` returns these labels, centers and history `[58.75, 6.667]`.

> [!question] Exercise 2 (L2)
> A colleague picks $k$ as the value with the smallest within-cluster sum of squares. What $k$ will this always give? Using the $W(k)$ list printed above, which $k$ would you choose and why?

> [!success]- Solution
> The largest $k$ tried: with more clusters the best $W$ can only decrease (split any cluster in two and $W$ does not increase), and $k = n$ gives $W = 0$. From $907.7, 475.9, 271.4, 73.0, 65.0, \dots$ the drop from $k = 3$ to $k = 4$ is large (271.4 to 73.0) and later drops are small (8 to 13 % each): the elbow is at $k = 4$, which matches the four simulated groups. On real data, back the choice with a criterion such as the gap statistic or silhouette widths, and with biology.

> [!question] Exercise 3 (L2, Python)
> Forty invented cells in two states: gene 1 is in raw counts (mean 500, SD 150) with no relation to state; gene 2 is on a log scale (0.5 or 2.0 depending on state, SD 0.2). Cluster with $k = 2$ on the raw values and on z-scores, and report the agreement with the true states.

> [!success]- Solution
> ```python
> import numpy as np   # uses kmeans_np from the Implementation
>
> rng = np.random.default_rng(1)
> group = np.repeat([0, 1], 20)                                  # 2 invented cell states
> gene1 = rng.normal(500, 150, size=40)                          # counts scale, no structure
> gene2 = np.where(group == 1, 2.0, 0.5) + rng.normal(0, 0.2, 40)  # log scale, two states
> X = np.column_stack([gene1, gene2])
> Z = (X - X.mean(axis=0)) / X.std(axis=0, ddof=1)               # z-score each gene
> for name, data in (("raw", X), ("z-scored", Z)):
>     best = min((kmeans_np(data, 2, rng) for _ in range(10)), key=lambda r: r[2])
>     agree = (best[0] == group).mean()
>     print(name, round(max(agree, 1 - agree), 2))
> ```
> ```text
> raw 0.52
> z-scored 1.0
> ```
> On raw values the split follows gene 1, whose variance is tens of thousands of times larger, and agreement is at chance level (cluster labels are arbitrary, hence the `max`). After standardization gene 2 carries most of the structure and the states are recovered exactly. Note that standardization also inflates pure-noise variables; select or transform variables with the biology in mind.

> [!question] Exercise 4 (L3)
> (a) Prove $T = W + B$. (b) Prove that the best achievable $W$ never increases when $k$ grows, and deduce why the minimum of $W$ over $k$ is useless for choosing $k$.

> [!success]- Solution
> (a) Apply the update identity to each cluster with $m = \bar x$: $\sum_{i \in C_j} \lVert x_i - \bar x \rVert^2 = \sum_{i \in C_j} \lVert x_i - \mu_j \rVert^2 + |C_j|\,\lVert \mu_j - \bar x \rVert^2$, and sum over $j$. (b) Take the best partition into $k$ clusters and split any cluster with at least two distinct points into two parts, keeping the old mean as the center of both: $W$ is unchanged; recomputing each part's own mean can only lower it (update identity). So $W^*_{k+1} \le W^*_k$, down to $W^*_n = 0$ with one point per cluster. Minimizing $W$ over $k$ always returns the largest $k$ tried; only the shape of the decrease (elbow, gap statistic) carries information.

> [!question] Exercise 5 (L3, Python)
> Simulate two horizontal bands of 60 points each ($x$ uniform on $[0, 10]$, $y \sim N(2, 0.2^2)$ and $N(0, 0.2^2)$). Compare the best k-means solution (20 starts) with the true bands, in agreement and in $W$, then cut a single-linkage tree into two clusters.

> [!success]- Solution
> ```python
> import numpy as np   # uses kmeans_np from the Implementation
> from scipy.cluster.hierarchy import linkage, fcluster
>
> rng = np.random.default_rng(5)
> top = np.column_stack([rng.uniform(0, 10, 60), rng.normal(2.0, 0.2, 60)])   # invented band 1
> bottom = np.column_stack([rng.uniform(0, 10, 60), rng.normal(0, 0.2, 60)])  # invented band 2
> X = np.vstack([top, bottom]); truth = np.repeat([0, 1], 60)
> best = min((kmeans_np(X, 2, rng) for _ in range(20)), key=lambda r: r[2])
> agree = (best[0] == truth).mean()
> W_true = sum(((X[truth == j] - X[truth == j].mean(axis=0)) ** 2).sum() for j in (0, 1))
> print("k-means agreement", round(max(agree, 1 - agree), 2), "W k-means", round(best[2], 1), "W true", round(W_true, 1))
> lab = fcluster(linkage(X, method="single"), t=2, criterion="maxclust") - 1
> agree = (lab == truth).mean()
> print("single linkage agreement", round(max(agree, 1 - agree), 2))
> ```
> ```text
> k-means agreement 0.53 W k-means 388.2 W true 977.2
> single linkage agreement 1.0
> ```
> K-means splits left from right: each band is 10 units long but only about 0.2 thick, so cutting the bands in half lowers $W$ far more than separating them. The true partition has $W$ 2.5 times higher, so it is not a minimum of the k-means objective at all. Single linkage follows the gap between the bands and recovers them exactly, because within-band neighbors are close.

## Mastery checklist

- [ ] 1 Recognized: I can state the k-means objective and the two steps of Lloyd's algorithm.
- [ ] 2 Understood: I can prove that each step lowers $W$, explain why the result is a local minimum, and describe the shape, scale and outlier assumptions.
- [ ] 3 Practiced: I can run the algorithm by hand, implement it with restarts in NumPy, and draw a $W(k)$ elbow plot.
- [ ] 4 Applied: I clustered the cells or samples of a real dataset on its principal components, compared several $k$ and seeds, and checked the clusters against known markers or the design.
- [ ] 5 Explained: I can teach the link with Gaussian mixtures and EM, the $T = W + B$ decomposition, and when to switch to medoids, hierarchical or graph-based clustering.

## References

[^isl]: [[An Introduction to Statistical Learning (James)]], ch. 12 "Unsupervised Learning" (k-means clustering: objective, algorithm, local optima and multiple starts; practical issues such as standardizing variables).
[^msmb]: [[Modern Statistics for Modern Biology (Holmes)]], exploration and structure part (clustering: k-methods, partitioning around medoids, choosing the number of clusters with the within-group sum of squares and the gap statistic).
[^lloyd]: [[Lloyd 1982 - Least Squares Quantization in PCM]], *IEEE Transactions on Information Theory* 28(2):129-137.
