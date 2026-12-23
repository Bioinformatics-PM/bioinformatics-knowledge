---
aliases:
  - Cluster Analysis
  - Unsupervised Clustering
  - Data Clustering
  - Partitionnement de données
  - Classification non supervisée
tags:
  - type/concept
  - domain/statistics
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Distance Metric]]"
  - "[[Distance Matrix]]"
  - "[[Standard Score]]"
  - "[[Set]]"
related:
  - "[[Hierarchical Clustering]]"
  - "[[K-Means Clustering]]"
  - "[[Mixture Model]]"
  - "[[Graph-Based Clustering]]"
  - "[[Cluster Validation]]"
  - "[[Dimensionality Reduction]]"
  - "[[Principal Component Analysis]]"
  - "[[Supervised Learning]]"
  - "[[Classification]]"
  - "[[Single-Cell Clustering]]"
  - "[[Heatmap]]"
  - "[[Gene Co-Expression Network]]"
projects:
  - "[[08-phylogenetic-engine]]"
sources:
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Stanford - Statistical Learning with Python]]"
  - "[[Modern Statistics for Modern Biology (Holmes)]]"
  - "[[MIT 6.047 - Computational Biology]]"
  - "[[Eisen 1998 - Cluster Analysis and Display of Genome-Wide Expression Patterns]]"
  - "[[Luecken 2019 - Current Best Practices in Single-Cell RNA-Seq Analysis - A Tutorial]]"
  - "[[Kleinberg 2002 - An Impossibility Theorem for Clustering]]"
---

# Clustering

> [!abstract]
> Clustering groups objects without labels so that members of a group resemble each other more than they resemble members of other groups; hierarchical, partitioning, model-based, density-based and graph-based methods formalize "resemble" differently, and every result is a hypothesis to validate, not a discovery by itself.

## Definition

**Clustering** is the set of techniques for finding subgroups, or clusters, in a data set, such that observations within each group are quite similar to each other while observations in different groups are quite different.[^isl] It is **unsupervised**: there is no response variable or known label to predict, only the features of each observation, which is what separates it from classification ([[Supervised Learning]], [[Classification]]).[^isl] The output is a **partition** (each object in exactly one cluster), a **hierarchy** of nested partitions (a dendrogram), or **soft memberships** (a probability for each cluster).[^holmes]

## Why it matters

- **Genes by expression pattern.** Eisen and colleagues clustered yeast genes across expression experiments with average-linkage hierarchical clustering on a correlation-based similarity; genes of similar function grouped together, and the ordered display of the clustered matrix became the standard clustered heatmap ([[Hierarchical Clustering]], [[Heatmap]]).[^eisen] Clustering expression profiles is a core topic of computational biology courses.[^6047]
- **Cells by type.** Single-cell RNA-seq analysis clusters cells by community detection on a nearest-neighbour graph and then annotates clusters with marker genes, so most "cell types" in a single-cell paper are clusters given a biological name ([[Graph-Based Clustering]], [[Single-Cell Clustering]]).[^luecken]
- **Samples, sequences, species.** Grouping samples reveals subtypes, batches or swaps ([[Distance Matrix]]); [[UPGMA]] is average-linkage hierarchical clustering of a distance matrix between sequences, the tree builder of [[08-phylogenetic-engine]].
- **Always an answer.** Every algorithm returns clusters, even on data without structure (Advanced). The scientific work is deciding whether they are real ([[Cluster Validation]]).

## Core (L2)

### The ingredients

```mermaid
flowchart LR
    X["Data matrix<br/>(genes x samples)"] --> F["Select and transform features<br/>(log, filter, scale)"]
    F --> R["Optional: reduce dimension<br/>(PCA)"]
    R --> D["Choose a dissimilarity<br/>(Euclidean, 1 - r, Jaccard)"]
    D --> A["Choose an algorithm<br/>and its parameters (k, linkage, resolution)"]
    A --> C["Clusters"]
    C --> V["Validate and interpret<br/>(stability, markers, known labels)"]
```

Each box is a decision that changes the result: which objects (genes or samples) are clustered, how features are scaled ([[Standard Score]]), which distance is used ([[Distance Metric]]), which method and how many clusters.[^isl]

### Families of methods

K-means and hierarchical clustering are the two classic families taught first;[^slp] the table places them among the others.

| Family | Idea | Output | Examples | Bio example |
|---|---|---|---|---|
| Hierarchical | merge the closest groups step by step (agglomerative) or split (divisive) | dendrogram, cut to get a partition | single, complete, average linkage | clustered heatmaps; UPGMA[^isl][^eisen] |
| Partitioning | choose $k$ centers, assign each object to the nearest, update | $k$ groups | k-means, k-medoids (PAM) | expression profiles ([[K-Means Clustering]])[^isl][^holmes] |
| Model-based | data drawn from a mixture of $k$ distributions | membership probabilities | Gaussian mixtures fitted by EM | populations in cytometry data ([[Mixture Model]])[^holmes] |
| Density-based | clusters are dense regions separated by sparse ones | clusters plus unassigned noise points | DBSCAN | irregular cell populations[^holmes] |
| Graph-based | build a neighbour graph, find densely connected communities | partition of the nodes | Louvain, Leiden | single-cell clusters[^luecken] |

- **Hard or soft.** Partitioning and graph methods give each object one label; mixture models give probabilities, which keeps the uncertainty of objects between clusters.[^holmes]
- **The number of clusters.** It is an input (k-means, mixtures), a cut height (hierarchical), a density or resolution parameter (DBSCAN, Leiden), never a fact read off the data without a criterion ([[Cluster Validation]]).[^isl]
- **Genes or samples?** The same matrix can be clustered by rows and by columns; a clustered heatmap does both and orders each axis by its dendrogram ([[Heatmap]]).[^eisen]

## Advanced (L3)

**Clustering as optimization.** K-means looks for the partition $C_1, \dots, C_K$ minimizing the total within-cluster variation $W$ (Mathematical representation).[^isl] There are almost $K^n$ ways to partition $n$ observations into $K$ clusters, so the optimum cannot be found by enumeration: algorithms are heuristics that reach local optima, and different starts can give different results.[^isl] The exact count is the Stirling number $S(n, K)$, for example $S(100, 3) \approx 3^{100}/3! \approx 8.6 \times 10^{46}$ (code below).

**Clusters from noise.** Splitting uniform random values at their median removes 75% of their within-group variation (derivation and code below), and k-means would happily report the two halves. A large drop in $W$ is not evidence of structure; it must be compared with what structureless data of the same shape give, which is the logic of validation by resampling and null reference data ([[Cluster Validation]]).

**Fragility.** Results depend on choices that look technical (standardizing or not, the dissimilarity, the linkage, $K$), and clusters can change when a few observations are removed; good practice is to try several choices and keep the patterns that persist.[^isl] Flat, low-variance genes have noise-level correlations and can join any pattern under correlation distance (Worked example): filter them first.

**In high dimension.** Distances computed on 20,000 genes are dominated by noise in genes that carry no signal, so pipelines cluster on the leading principal components or on selected variable genes ([[Dimensionality Reduction]], [[Principal Component Analysis]]).[^luecken]

## Frontier (M1)

**No method satisfies everything.** Kleinberg proposed three natural properties for a clustering function that takes a distance function on $n \ge 2$ points: **scale-invariance** (multiplying all distances by a constant does not change the partition), **richness** (every partition is the output for some distance function) and **consistency** (shrinking distances within clusters and stretching distances between clusters does not change the partition). He proved that no clustering function satisfies all three, while single linkage with suitable stopping rules satisfies any two.[^kleinberg] Every algorithm is therefore a trade-off, and its choice is part of the scientific hypothesis.

**Clusters and cell types.** In single-cell atlases, the resolution parameter of graph-based clustering sets how finely cells are split, and annotation turns clusters into named cell types or states with marker genes.[^luecken] Whether two clusters are two types, two states of one type, or a technical artifact (doublets, stress, batch) is decided by biology and validation, not by the algorithm ([[Single-Cell Clustering]]).

## Mathematical representation

- **Partition** of $\{1, \dots, n\}$ into $K$ clusters: nonempty sets $C_1, \dots, C_K$, pairwise disjoint, whose union is everything ([[Set]]).
- **Within-cluster variation** (squared Euclidean, $p$ features):[^isl]
$$W(C_k) = \frac{1}{\lvert C_k \rvert} \sum_{i, i' \in C_k} \sum_{j=1}^{p} (x_{ij} - x_{i'j})^2 = 2 \sum_{i \in C_k} \lVert x_i - \bar x_k \rVert^2,$$
where $\bar x_k$ is the mean of cluster $k$; k-means minimizes $\sum_k W(C_k)$. (The identity follows from expanding $\lVert (x_i - \bar x_k) - (x_{i'} - \bar x_k) \rVert^2$ and using $\sum_{i \in C_k} (x_i - \bar x_k) = 0$; the code drops the common factor 2.)
  > [!tip] In plain words
  > Two ways to measure how spread out a cluster is: compare its members with each other and divide by their number, or compare each with the center and double. They always agree. For a cluster of two values, 1 and 3, both give 4.
- **Number of partitions**: $S(n, K) = K\,S(n-1, K) + S(n-1, K-1)$, with $S(n, n) = 1$ and $S(n, 0) = 0$ for $n > 0$ (the last object either joins one of $K$ existing clusters or forms its own). The total over all $K$ is the Bell number $B_n$. For fixed $K$, $S(n, K) \sim K^n / K!$.
- **Clusters from uniform noise.** For $X \sim U(0, 1)$, $\operatorname{Var}(X) = 1/12$; each half $U(0, \tfrac12)$, $U(\tfrac12, 1)$ has variance $1/48$. Splitting at the median divides the within-group variation by 4: a 75% reduction with no clusters. In the unit square, splitting along one axis reduces $1/12 + 1/12$ to $1/48 + 1/12$, a 37.5% reduction.
- **Kleinberg's setting**: a clustering function maps each distance function $d$ on a set $S$ of $n$ points to a partition $f(d)$ of $S$; the theorem states that no $f$ is simultaneously scale-invariant, rich and consistent.[^kleinberg]

## Computational representation

Counting partitions, the within-cluster variation in both forms, clusters from noise, and a minimal clustering of genes: link every pair at correlation distance $\le t$ and take the connected components (single linkage cut at height $t$, see [[Hierarchical Clustering]]).

```python
import random
from functools import lru_cache
from statistics import correlation, fmean

@lru_cache(maxsize=None)
def stirling2(n: int, k: int) -> int:
    """Number of partitions of n objects into k nonempty groups."""
    if n == k:
        return 1
    if k == 0 or k > n:
        return 0
    return k * stirling2(n - 1, k) + stirling2(n - 1, k - 1)

print([stirling2(4, k) for k in range(1, 5)], sum(stirling2(4, k) for k in range(1, 5)))
print(stirling2(20, 3), f"{stirling2(100, 3):.3e}", f"{3**100 / 6:.3e}")

def within(points, labels):
    """W(C): sum over clusters of squared distances to the cluster mean."""
    total = 0.0
    for c in set(labels):
        members = [p for p, l in zip(points, labels) if l == c]
        mu = [fmean(col) for col in zip(*members)]
        total += sum(sum((a - m) ** 2 for a, m in zip(p, mu)) for p in members)
    return total

def within_pairwise(points, labels):
    total = 0.0
    for c in set(labels):
        members = [p for p, l in zip(points, labels) if l == c]
        total += sum(sum((a - b) ** 2 for a, b in zip(p, q))
                     for p in members for q in members) / (2 * len(members))
    return total

pts = [(1, 1), (1.5, 2), (2, 1.2), (6, 5), (6.5, 6), (7, 5.5)]   # invented
good, bad = [0, 0, 0, 1, 1, 1], [0, 1, 0, 1, 0, 1]
print(round(within(pts, good), 3), round(within_pairwise(pts, good), 3), round(within(pts, bad), 3))

rng = random.Random(3)
u = [(rng.random(),) for _ in range(10_000)]          # no structure at all
one = within(u, [0] * len(u))
med = sorted(x for (x,) in u)[len(u) // 2]
two = within(u, [int(x >= med) for (x,) in u])
print(round(1 - two / one, 3))

genes = {                                   # invented log expression, 5 samples
    "g1": [1.0, 2.0, 3.0, 4.0, 5.0],
    "g2": [2.1, 2.9, 4.2, 5.1, 5.8],
    "g3": [7.0, 7.4, 8.1, 8.8, 9.5],
    "g4": [5.0, 4.1, 3.2, 2.0, 1.1],
    "g5": [9.0, 8.2, 7.1, 6.3, 5.0],
    "g6": [3.0, 3.1, 2.9, 3.2, 3.0],
}
names = list(genes)

def threshold_clusters(names, d, t):
    """Connected components of the graph linking pairs at distance <= t."""
    parent = {x: x for x in names}
    def find(x):
        while parent[x] != x:
            x = parent[x]
        return x
    for i, a in enumerate(names):
        for b in names[i + 1:]:
            if d(a, b) <= t:
                parent[find(a)] = find(b)
    groups = {}
    for x in names:
        groups.setdefault(find(x), []).append(x)
    return sorted(groups.values())

d = lambda a, b: 1 - correlation(genes[a], genes[b])
print({f"{a}-{b}": round(d(a, b), 2) for i, a in enumerate(names) for b in names[i + 1:]
       if d(a, b) <= 0.5})
print({b: round(d("g6", b), 2) for b in names if b != "g6"})
for t in (0.5, 0.9, 1.5):
    print(t, threshold_clusters(names, d, t))
```

```text
[1, 7, 6, 1] 15
580606446 8.590e+46 8.590e+46
2.06 2.06 57.527
0.749
{'g1-g2': 0.0, 'g1-g3': 0.0, 'g2-g3': 0.01, 'g4-g5': 0.01}
{'g1': 0.86, 'g2': 0.88, 'g3': 0.87, 'g4': 1.18, 'g5': 1.08}
0.5 [['g1', 'g2', 'g3'], ['g4', 'g5'], ['g6']]
0.9 [['g1', 'g2', 'g3', 'g6'], ['g4', 'g5']]
1.5 [['g1', 'g2', 'g3', 'g4', 'g5', 'g6']]
```

The union-find structure merges components in near-linear time once the $n(n-1)/2$ distances are computed. Libraries implement each family: `scipy.cluster.hierarchy` (linkage, dendrograms), `sklearn.cluster` (k-means, DBSCAN), `sklearn.mixture` (Gaussian mixtures); community detection on neighbour graphs comes with single-cell toolkits ([[Graph-Based Clustering]]).

## Worked example

> [!example] Grouping six genes by pattern (invented data, code above)
> 1. **Question and distance.** We want genes that rise and fall together, whatever their level, so we use $1 - r$ ([[Distance Metric]]).
> 2. **Pairwise distances.** g1, g2, g3 all increase across the five samples: distances 0.00 to 0.01, although g3 is expressed about 6 units higher. g4 and g5 both decrease: 0.01. The increasing and decreasing genes are at distance near 2 ($r \approx -1$).
> 3. **Threshold $t = 0.5$.** Linking pairs closer than 0.5 gives three clusters: {g1, g2, g3} (up), {g4, g5} (down), {g6}.
> 4. **The flat gene.** g6 barely varies (2.9 to 3.2): its correlations are driven by noise. At $t = 0.9$ it joins the "up" cluster because of a correlation of 0.14 with g1. A flat gene has no pattern to share; filtering low-variance genes before correlation clustering avoids such spurious members.
> 5. **No natural $t$.** At $t = 1.5$ everything merges. The number of clusters (3, 2 or 1) is a choice, which a dendrogram displays at all heights at once ([[Hierarchical Clustering]]).

## Common misconceptions

> [!warning] "The algorithm found clusters, so the data have groups"
> Every method returns the number of clusters it is asked for, or splits noise at some resolution. A 75% drop in within-cluster variation comes from splitting uniform noise in two. Cluster existence needs validation against structureless data, stability under resampling, or independent biological evidence.[^isl]

> [!warning] "Clustering and classification are the same thing"
> Classification learns from labeled examples and predicts labels for new objects; clustering has no labels and proposes groups ([[Supervised Learning]]).[^isl] Using clusters as if they were known labels, and then "validating" a classifier on them, is circular.

> [!warning] "There is a best clustering method"
> Methods encode different ideas of a cluster (compact, connected, dense, generated by a distribution), and no clustering function satisfies a small set of natural axioms at once.[^kleinberg] The right method depends on the question and the shape of the groups expected.

> [!warning] "A cluster is a cell type"
> A cluster is a set of cells close in a chosen space at a chosen resolution; calling it a type is an interpretation that needs marker genes and biological checks.[^luecken]

## Exercises

> [!question] Exercise 1 (L2)
> Supervised or unsupervised? (a) Predicting the known subtype of new tumors from 300 labeled ones. (b) Looking for unknown subgroups among 200 tumors. (c) Grouping 10,000 unannotated cells by expression. (d) Deciding whether each read comes from human or mouse, given both reference genomes.

> [!success]- Solution
> (a) Supervised (classification). (b) Unsupervised: clustering. (c) Unsupervised: clustering, followed by annotation. (d) Supervised in spirit: labels are defined by the references and each read is assigned to one; no groups are discovered.

> [!question] Exercise 2 (L2)
> List the partitions of four genes {a, b, c, d} into two clusters, and check that there are $S(4, 2) = 7$. How many partitions into any number of clusters are there?

> [!success]- Solution
> One gene alone: {a}{bcd}, {b}{acd}, {c}{abd}, {d}{abc} (4); two pairs: {ab}{cd}, {ac}{bd}, {ad}{bc} (3). Total 7. With $S(4, 1) = 1$, $S(4, 3) = 6$, $S(4, 4) = 1$, the Bell number is $B_4 = 15$ (first line of the code output).

> [!question] Exercise 3 (L2)
> Which family would you try first? (a) A heatmap of 500 genes × 24 samples, ordered to show groups on both axes. (b) Flow cytometry populations of irregular shape, with debris that belongs to no population. (c) 80,000 single cells. (d) Assigning each sample a probability of belonging to each of three subtypes.

> [!success]- Solution
> (a) Hierarchical: the dendrograms order both axes.[^eisen] (b) Density-based: arbitrary shapes and unassigned noise points. (c) Graph-based on a nearest-neighbour graph in PCA space: no full distance matrix needed.[^luecken] (d) Model-based (mixture model): soft memberships.

> [!question] Exercise 4 (L3)
> For the invented 1-D values {1, 2, 4, 7, 8}, compare the within-cluster variations $\sum_k \sum_{i \in C_k} (x_i - \bar x_k)^2$ of the partitions {1, 2, 4}{7, 8} and {1, 2}{4, 7, 8}. Which would k-means prefer?

> [!success]- Solution
> {1, 2, 4}: mean 7/3, squared deviations $(16 + 1 + 25)/9 = 4.667$; {7, 8}: 0.5. Total 5.167. {1, 2}: 0.5; {4, 7, 8}: mean 19/3, deviations $(49 + 4 + 25)/9 = 8.667$. Total 9.167. K-means prefers the first; `within([(1,), (2,), (4,), (7,), (8,)], [0, 0, 0, 1, 1])` returns 5.167.

> [!question] Exercise 5 (L3, Python)
> Generate 10,000 points uniform in the unit square (no clusters). Split them at the median of the first coordinate and compute the relative reduction of within-cluster variation with `within`. Compare with the theoretical value.

> [!success]- Solution
> ```python
> rng = random.Random(5)
> sq = [(rng.random(), rng.random()) for _ in range(10_000)]   # uniform square, no clusters
> one = within(sq, [0] * len(sq))
> med = sorted(x for x, _ in sq)[len(sq) // 2]
> print(round(1 - within(sq, [int(x >= med) for x, _ in sq]) / one, 3))
> ```
> Output: `0.373`, close to the theoretical $1 - (1/48 + 1/12)/(1/12 + 1/12) = 3/8 = 0.375$. A sizeable reduction in $W$ appears without any group structure, so a "percentage of variation explained" by clusters means nothing without a null comparison.

> [!question] Exercise 6 (M1)
> Consider single linkage stopped at a fixed distance threshold $r$ (link points at distance $\le r$, clusters = connected components) and single linkage stopped when $k$ clusters remain. Show that the first violates scale-invariance and the second violates richness.

> [!success]- Solution
> Threshold $r$: take a distance function whose output has two points in one cluster ($d \le r$ between them). Multiplying all distances by $\alpha > \max d / r$ puts every pair above $r$, so the output becomes all singletons: the partition changed, so scale-invariance fails. Stop at $k$: every output has exactly $k$ clusters, so a partition into any other number of clusters is never produced, and richness fails. Kleinberg's theorem says some property must always give way.[^kleinberg]

## Mastery checklist

- [ ] 1 Recognized: I can define clustering, say how it differs from classification, and name five families of methods.
- [ ] 2 Understood: I can explain each decision of the pipeline (features, scaling, distance, algorithm, number of clusters) and how it changes the result.
- [ ] 3 Practiced: I can count partitions, compute within-cluster variation, and cluster a small expression matrix by thresholding a correlation distance.
- [ ] 4 Applied: I clustered genes or cells of a real dataset with two methods, compared the results, and checked them against known markers or labels.
- [ ] 5 Explained: I can teach why clusters always appear, why no method is best (Kleinberg), and what it takes to call a cluster a cell type.

## References

[^isl]: [[An Introduction to Statistical Learning (James)]], unsupervised learning chapter (clustering methods, practical issues in clustering).
[^slp]: [[Stanford - Statistical Learning with Python]], unsupervised part (k-means and hierarchical clustering).
[^holmes]: [[Modern Statistics for Modern Biology (Holmes)]], exploration and structure part (mixture models, clustering).
[^6047]: [[MIT 6.047 - Computational Biology]], networks part (gene expression clustering).
[^eisen]: [[Eisen 1998 - Cluster Analysis and Display of Genome-Wide Expression Patterns]], *PNAS* 95(25):14863-14868.
[^luecken]: [[Luecken 2019 - Current Best Practices in Single-Cell RNA-Seq Analysis - A Tutorial]], *Molecular Systems Biology*.
[^kleinberg]: [[Kleinberg 2002 - An Impossibility Theorem for Clustering]], *NIPS 2002*.
