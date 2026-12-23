---
aliases:
  - Agglomerative Clustering
  - Agglomerative Hierarchical Clustering
  - Dendrogram
  - Single Linkage
  - Complete Linkage
  - Average Linkage
  - Classification ascendante hiérarchique
  - CAH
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
  - "[[Distance Matrix]]"
  - "[[Tree (Graph Theory)]]"
  - "[[Big O Notation]]"
related:
  - "[[K-Means Clustering]]"
  - "[[Heatmap]]"
  - "[[UPGMA]]"
  - "[[Neighbor Joining]]"
  - "[[Phylogenetic Tree]]"
  - "[[Cluster Validation]]"
  - "[[Minimum Spanning Tree]]"
  - "[[Greedy Algorithm]]"
  - "[[Correlation]]"
  - "[[Graph-Based Clustering]]"
projects:
  - "[[08-phylogenetic-engine]]"
  - "[[bio-algorithms]]"
sources:
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Modern Statistics for Modern Biology (Holmes)]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[Eisen 1998 - Cluster Analysis and Display of Genome-Wide Expression Patterns]]"
---

# Hierarchical Clustering

> [!abstract]
> Agglomerative hierarchical clustering starts with every object in its own cluster and repeatedly merges the two closest clusters, recording the height of each merge; the result is a tree (dendrogram) that contains a clustering for every number of groups. The linkage rule, which defines the distance between two clusters, decides the shape of the tree.

## Problem

- **Input**: $n$ objects and their pairwise distances, as an $n \times n$ [[Distance Matrix]] $D$ (or data plus a [[Distance Metric]] to compute it), and a **linkage** rule that turns distances between objects into distances between clusters.
- **Output**: a **dendrogram**: a rooted binary tree with the $n$ objects as leaves and $n - 1$ internal nodes, each placed at the height of the merge it records. Cutting the tree at a height, or so that $k$ branches remain, gives a partition into clusters.[^isl]
- **Biological use**: ordering the genes and samples of a clustered [[Heatmap]], as Eisen and colleagues did with average linkage and a correlation-based similarity between expression profiles;[^eisen] checking that samples group by condition rather than by batch; and, in phylogenetics, average linkage on a distance matrix between sequences is the [[UPGMA]] tree-building method ([[08-phylogenetic-engine]]).[^durbin]

## Intuition

Close objects should end up in the same small subtree, far objects should meet only near the root. The algorithm builds the tree from the leaves up: find the closest pair, fuse it, treat the fused pair as a single object, repeat. The only design decision is what "distance between two groups" means once groups contain several objects:

- **single linkage**: the two closest members (nearest neighbors);
- **complete linkage**: the two farthest members;
- **average linkage**: the mean over all pairs of members, one from each group.[^isl]

A merge is never undone: the algorithm is [[Greedy Algorithm|greedy]].

## Mathematical formulation

Let $d(x, y)$ be the distance between objects $x$ and $y$, and $A$, $B$ two disjoint clusters with $|A|$ and $|B|$ members. The linkages are[^isl]

$$
d_{\text{single}}(A, B) = \min_{a \in A,\, b \in B} d(a, b), \qquad
d_{\text{complete}}(A, B) = \max_{a \in A,\, b \in B} d(a, b), \qquad
d_{\text{average}}(A, B) = \frac{1}{|A|\,|B|} \sum_{a \in A} \sum_{b \in B} d(a, b).
$$

> [!tip] In plain words
> Measure every distance between a member of $A$ and a member of $B$. Single linkage keeps the smallest, complete linkage the largest, average linkage the mean of them all. With distances 1, 2, 4 and 5, the three answers are 1, 5 and 3.

**Update rules.** After merging $A$ and $B$, the distance from $A \cup B$ to any other cluster $C$ follows from the old distances alone, so the data are never revisited:

$$
d(A \cup B, C) =
\begin{cases}
\min\big(d(A, C),\, d(B, C)\big) & \text{single} \\
\max\big(d(A, C),\, d(B, C)\big) & \text{complete} \\
\dfrac{|A|\, d(A, C) + |B|\, d(B, C)}{|A| + |B|} & \text{average.}
\end{cases}
$$

> [!tip] In plain words
> Take the two old distances to $C$ and keep the smaller, the larger, or their average weighted by cluster size. With $A$ (3 members) at distance 4 and $B$ (1 member) at distance 8, the three answers are 4, 8 and 5.

For average linkage, split the double sum over $A \cup B$ into the part over $A$ and the part over $B$: $\sum_{A \cup B} \sum_C = |A||C|\, d(A, C) + |B||C|\, d(B, C)$, then divide by $(|A| + |B|)|C|$. The weights $|A|$, $|B|$ make every original pair count equally, hence "unweighted" in UPGMA (unweighted pair group method with arithmetic mean).[^durbin]

**Monotone heights.** If $A, B$ is the closest pair at some step, then $d(A, C) \ge d(A, B)$ and $d(B, C) \ge d(A, B)$ for every other $C$. The minimum, maximum and weighted mean of two numbers that are both $\ge d(A, B)$ are $\ge d(A, B)$, so no later merge can be lower: the three linkages give dendrograms whose heights never decrease from leaves to root.

## Algorithm

```text
AGGLOMERATE(D, linkage):
    clusters <- { {1}, {2}, ..., {n} }
    repeat n - 1 times:
        (A, B) <- the pair of clusters with the smallest d(A, B)
        record merge (A, B, height = d(A, B))
        for every other cluster C:
            d(A u B, C) <- update rule of the linkage
        replace A and B by A u B
    return the n - 1 recorded merges (the dendrogram)
```

```mermaid
flowchart LR
  A["n singleton clusters<br/>distance matrix D"] --> B["find the closest pair<br/>of clusters"]
  B --> C["merge them, record<br/>the merge height"]
  C --> D["update distances to the<br/>new cluster (linkage rule)"]
  D -->|"more than one cluster"| B
  D -->|"one cluster left"| E["dendrogram:<br/>cut at height h or into k groups"]
```

## Complexity

The naive version scans all remaining pairs at each of the $n - 1$ merges: $\sum_{m=2}^{n} \binom{m}{2} = O(n^3)$ comparisons. Storing $D$ needs $\binom{n}{2}$ numbers, $O(n^2)$ memory, and computing it from an $n \times p$ data matrix costs $O(n^2 p)$.

| | Time | Space |
|---|---|---|
| Naive agglomeration (this note) | $O(n^3)$ | $O(n^2)$ |
| Single linkage through a minimum spanning tree (Advanced) | $O(n^2)$ | $O(n^2)$ |
| [[K-Means Clustering]] (flat alternative, $t$ iterations) | $O(nkpt)$ | $O(np + kp)$ |

Memory is the practical limit: 20,000 genes give 199,990,000 distances, 1.6 GB in 64-bit floats (computed below). Hierarchical clustering suits hundreds to tens of thousands of objects; millions of single cells need other methods ([[Graph-Based Clustering]]).

## Implementation

A standard-library version that works on any distance matrix, with merges reported in the format SciPy uses (`a`, `b`, height, size; merge $t$ creates cluster $n + t$), then the same computation with `scipy.cluster.hierarchy`.

```python
from itertools import combinations

def agglomerate(D, linkage="average"):
    """Agglomerative clustering of a symmetric distance matrix D (list of lists).
    Returns merges (a, b, height, size): leaves are 0..n-1, merge t creates cluster n + t."""
    n = len(D)
    size = {i: 1 for i in range(n)}                                   # active clusters
    dist = {(i, j): D[i][j] for i, j in combinations(range(n), 2)}   # keys (i, j), i < j
    merges = []
    for new in range(n, 2 * n - 1):
        (a, b), h = min(dist.items(), key=lambda kv: kv[1])          # closest pair
        merges.append((a, b, h, size[a] + size[b]))
        for c in size:
            if c in (a, b):
                continue
            dac = dist.pop((min(a, c), max(a, c)))
            dbc = dist.pop((min(b, c), max(b, c)))
            if linkage == "single":
                d = min(dac, dbc)
            elif linkage == "complete":
                d = max(dac, dbc)
            else:                                                     # average = UPGMA
                d = (size[a] * dac + size[b] * dbc) / (size[a] + size[b])
            dist[(c, new)] = d                                        # c < new always
        del dist[(a, b)]
        size[new] = size.pop(a) + size.pop(b)
    return merges

def cut(merges, n, k):
    """Cluster labels after undoing the last k - 1 merges."""
    parent = {}
    for t, (a, b, h, s) in enumerate(merges[: n - k]):
        parent[a] = parent[b] = n + t
    def root(i):
        while i in parent:
            i = parent[i]
        return i
    roots = [root(i) for i in range(n)]
    ids = {r: c for c, r in enumerate(dict.fromkeys(roots))}
    return [ids[r] for r in roots]

names = "ABCDE"
x = [0, 1, 3, 7, 12]                         # invented 1D positions
D = [[abs(a - b) for b in x] for a in x]
for method in ("single", "complete", "average"):
    members = dict(enumerate(names))
    steps = []
    for t, (a, b, h, s) in enumerate(agglomerate(D, method)):
        p, q = sorted([members[a], members[b]])
        members[len(names) + t] = p + q
        steps.append(f"{p}+{q} at {h:.3f}")
    print(f"{method:8s}", ", ".join(steps), "| k=2:", cut(agglomerate(D, method), 5, 2))

import numpy as np
from scipy.cluster.hierarchy import linkage, fcluster
from scipy.spatial.distance import squareform

condensed = squareform(np.array(D, dtype=float))   # the n(n-1)/2 upper-triangle distances
for method in ("single", "complete", "average"):
    Z = linkage(condensed, method=method)
    ours = [m[2] for m in agglomerate(D, method)]
    print(method, np.allclose(Z[:, 2], ours), fcluster(Z, t=2, criterion="maxclust"))
print(linkage(condensed, method="average").round(3))
n = 20_000
print(n * (n - 1) // 2, round(n * (n - 1) / 2 * 8 / 1e9, 2), "GB")
```

```text
single   A+B at 1.000, AB+C at 2.000, ABC+D at 4.000, ABCD+E at 5.000 | k=2: [0, 0, 0, 0, 1]
complete A+B at 1.000, AB+C at 3.000, D+E at 5.000, ABC+DE at 12.000 | k=2: [0, 0, 0, 1, 1]
average  A+B at 1.000, AB+C at 2.500, D+E at 5.000, ABC+DE at 8.167 | k=2: [0, 0, 0, 1, 1]
single True [1 1 1 1 2]
complete True [1 1 1 2 2]
average True [1 1 1 2 2]
[[0.    1.    1.    2.   ]
 [2.    5.    2.5   3.   ]
 [3.    4.    5.    2.   ]
 [6.    7.    8.167 5.   ]]
199990000 1.6 GB
```

SciPy takes the **condensed** form (the upper triangle as a vector) or raw data plus a metric; passing a square matrix where it expects condensed distances is a classic bug. Each row of its output is one merge: the two cluster indices, the height and the new cluster size.

## Worked example

> [!example] Average linkage step by step (invented points)
> Five objects at positions 0, 1, 3, 7 and 12 on a line (think of one log-expression value per sample), so $d$ is the absolute difference.
>
> | | A | B | C | D | E |
> |---|---|---|---|---|---|
> | A | 0 | 1 | 3 | 7 | 12 |
> | B | | 0 | 2 | 6 | 11 |
> | C | | | 0 | 4 | 9 |
> | D | | | | 0 | 5 |
>
> 1. **Smallest entry** $d(A, B) = 1$: merge $\{A, B\}$ at height 1. Update: $d(AB, C) = (3 + 2)/2 = 2.5$, $d(AB, D) = (7 + 6)/2 = 6.5$, $d(AB, E) = (12 + 11)/2 = 11.5$.
> 2. **Remaining distances** $\{2.5, 6.5, 11.5, d(C,D) = 4, d(C,E) = 9, d(D,E) = 5\}$: merge $\{A, B, C\}$ at 2.5. Update with weights 2 and 1: $d(ABC, D) = (2 \times 6.5 + 4)/3 = 5.667$, $d(ABC, E) = (2 \times 11.5 + 9)/3 = 10.667$.
> 3. **Remaining** $\{5.667, 10.667, 5\}$: merge $\{D, E\}$ at 5.
> 4. **Root**: $d(ABC, DE) = (5.667 + 10.667)/2 = 8.167$, the mean of the six original distances $(7 + 12 + 6 + 11 + 4 + 9)/6$.
>
> Complete linkage gives the same topology with heights 1, 3, 5, 12. Single linkage gives a different tree: $C$, then $D$, then $E$ join one at a time (heights 1, 2, 4, 5), because each newcomer is close to the **nearest** member of the growing group. Cut into two clusters, single linkage isolates $E$; the other two find $\{A, B, C\}$ and $\{D, E\}$.

![[hierarchical-clustering-linkage-dendrograms.svg]]

Read a dendrogram by its heights: two leaves are similar if they are joined low. Their left-right neighborhood means little, since every internal node can swap its two branches without changing the tree.[^isl] How the leaf order is chosen for a heatmap is covered in [[Heatmap]].

## Limitations

> [!warning] It always returns a tree
> Uniform noise also produces a dendrogram with apparent groups. Whether the branches are real is a question for [[Cluster Validation]] (stability under resampling, silhouette widths, independent data).

> [!warning] Choices decide the result
> The distance (Euclidean on levels or correlation on shapes), the scaling of variables and the linkage all change the tree, and there is no single right answer; try several and keep what is robust.[^isl] Single linkage tends to produce long, trailing clusters to which objects are added one at a time (chaining); average and complete linkage give more balanced trees and are generally preferred.[^isl]

> [!warning] Nested structure is an assumption
> Every cut of the same tree is nested in the cuts below it. When the true groups at two scales cut across each other (for example, cell type and donor), no single tree represents both, and a flat method with a chosen $k$ can do better.[^isl]

> [!warning] Greedy and quadratic
> Merges are never revisited, so one early merge decided by a near-tie or a noisy distance shapes the whole tree above it. The $O(n^2)$ distance matrix rules out very large $n$ (Complexity).

## Variants and successors

- **Centroid linkage** uses the distance between cluster means. It is not monotone: a merge can occur below the previous one, creating **inversions** that make the dendrogram hard to read.[^isl] Exercise 4 builds one.
- **Ward's method** merges the pair whose fusion least increases the within-cluster sum of squares, the objective of [[K-Means Clustering]].[^msmb] For clusters with means $c_A$, $c_B$, the increase is $\frac{|A||B|}{|A| + |B|}\lVert c_A - c_B \rVert^2$ (expand the sums of squares around the merged mean).
- **[[UPGMA]]** is average linkage read as a phylogeny: each internal node is placed at half the merge distance, so that both subtrees hang from it with equal root-to-leaf lengths. The tree is right only if sequences evolve at a constant rate (a [[Molecular Clock]]).[^durbin] [[Neighbor Joining]] removes that assumption.
- **Flat and graph methods**: [[K-Means Clustering]] for a fixed $k$ at lower cost; [[Graph-Based Clustering]] for single-cell scale.

## Advanced (L3)

**A dendrogram is an ultrametric.** Define the **cophenetic distance** $c(i, j)$ as the height of the merge that first puts $i$ and $j$ together. With monotone heights, for any three leaves the two lowest-joined share a subtree that the third joins at least as high, so $c(i, k) \le \max\big(c(i, j), c(j, k)\big)$: the **ultrametric inequality**, stronger than the triangle inequality. Conversely, any ultrametric defines a tree with monotone heights. Hierarchical clustering therefore replaces the input distances by the "closest" ultrametric under its linkage rule; the correlation between $D$ and $c$ (the cophenetic correlation) measures how much was distorted. In phylogenetics, an ultrametric tree means every leaf is equally far from the root, which is exactly the clock assumption of UPGMA.[^durbin]

**Single linkage is a minimum spanning tree.** Kruskal's algorithm adds edges in increasing length, skipping those inside a component; single linkage merges the two clusters joined by the shortest edge between them. Both process the same edges in the same order, so the single-linkage heights are the edge lengths of a [[Minimum Spanning Tree]] (Exercise 5). Consequences: single linkage runs in $O(n^2)$ with Prim's algorithm on a dense distance matrix, and a chain of close points bridges two groups whatever their sizes, which is the chaining effect.

## Exercises

> [!question] Exercise 1 (L2)
> Distances between four sequences (invented): $d(S_1, S_2) = 2$, $d(S_1, S_3) = d(S_2, S_3) = 6$, $d(S_1, S_4) = d(S_2, S_4) = 10$, $d(S_3, S_4) = 8$. Build the average-linkage (UPGMA) tree by hand: merges, merge heights, and the UPGMA node heights.

> [!success]- Solution
> Merge $S_1, S_2$ at 2. Update: $d(S_{12}, S_3) = (6 + 6)/2 = 6$, $d(S_{12}, S_4) = 10$, and $d(S_3, S_4) = 8$ is unchanged. Merge $S_{12}$ with $S_3$ at 6. Update with weights 2 and 1: $d(S_{123}, S_4) = (2 \times 10 + 8)/3 = 9.333$. Tree $(((S_1, S_2), S_3), S_4)$ with merge heights 2, 6, 9.333; `agglomerate(D, "average")` returns `[(0, 1, 2, 2), (2, 4, 6.0, 3), (3, 5, 9.333, 4)]`. As a UPGMA phylogeny, nodes sit at half these values, 1, 3 and 4.667, so for instance the branch from the $S_1 S_2$ node to $S_1$ has length 1.

> [!question] Exercise 2 (L2)
> Four objects on a line at 0, 2, 4.5 and 7.5. Build the single- and the complete-linkage trees and cut each into two clusters.

> [!success]- Solution
> Single: $\{0, 2\}$ at 2, then 4.5 joins at 2.5 (its nearest member is 2), then 7.5 joins at 3 (nearest member 4.5): clusters $\{0, 2, 4.5\}$ and $\{7.5\}$. Complete: $\{0, 2\}$ at 2; then $d(\{0, 2\}, 4.5) = 4.5$ but $d(4.5, 7.5) = 3$, so $\{4.5, 7.5\}$ at 3; root at 7.5: clusters $\{0, 2\}$ and $\{4.5, 7.5\}$. Evenly spaced gaps (2, 2.5, 3) are enough for single linkage to chain.

> [!question] Exercise 3 (L2, Python)
> Simulate two blobs of 15 points around $(0, 0)$ and $(6, 0)$ (standard deviation 0.5) plus a bridge of 9 evenly spaced points from $(1, 0)$ to $(5, 0)$. Cut single-, complete- and average-linkage trees into two clusters. Which linkages separate the blobs?

> [!success]- Solution
> ```python
> import numpy as np
> from scipy.cluster.hierarchy import linkage, fcluster
>
> rng = np.random.default_rng(3)
> left = rng.normal([0, 0], 0.5, size=(15, 2))       # invented blob 1
> right = rng.normal([6, 0], 0.5, size=(15, 2))      # invented blob 2
> bridge = np.column_stack([np.linspace(1, 5, 9), np.zeros(9)])   # a chain of 9 points between them
> X = np.vstack([left, right, bridge])
> for method in ("single", "complete", "average"):
>     lab = fcluster(linkage(X, method=method), t=2, criterion="maxclust")
>     print(method, np.bincount(lab)[1:], len(set(lab[:15])) == len(set(lab[15:30])) == 1 and lab[0] != lab[15])
> ```
> ```text
> single [38  1] False
> complete [19 20] True
> average [18 21] True
> ```
> The printed sizes are the two cluster sizes; the boolean says whether each blob sits whole in its own cluster. The bridge points are 0.5 apart, closer than many within-blob pairs, so single linkage fuses everything into one chain and its last merge only detaches one stray point. Complete and average linkage put each blob in its own cluster and share the bridge between them.

> [!question] Exercise 4 (L3)
> (a) Prove that complete linkage never produces an inversion. (b) Three points form an equilateral triangle of side 1. Run centroid linkage and show that it produces an inversion.

> [!success]- Solution
> (a) If $A, B$ is the closest pair, every other $d(A, C)$ and $d(B, C)$ is $\ge d(A, B)$, so $\max(d(A, C), d(B, C)) \ge d(A, B)$: every distance after the merge is at least the current height, and the next merge cannot be lower. (b) All pairs are at distance 1; merge two of them, $P$ and $Q$, at height 1. Their centroid is the midpoint of $PQ$, at distance $\sqrt{1 - 1/4} = \sqrt{3}/2 \approx 0.866$ from the third point. The second merge happens at 0.866, below the first: an inversion. Average linkage would give height 1.

> [!question] Exercise 5 (L3, Python)
> Show numerically that the single-linkage merge heights of 30 random points are the edge lengths of their minimum spanning tree.

> [!success]- Solution
> ```python
> import numpy as np
> from scipy.cluster.hierarchy import linkage
> from scipy.sparse.csgraph import minimum_spanning_tree
> from scipy.spatial.distance import pdist, squareform
>
> P = np.random.default_rng(0).normal(size=(30, 2))      # 30 random points
> mst = minimum_spanning_tree(squareform(pdist(P)))      # sparse matrix of the 29 tree edges
> print(mst.nnz, np.allclose(np.sort(mst.data), linkage(pdist(P), method="single")[:, 2]))
> ```
> Output: `29 True`. A spanning tree of 30 points has 29 edges, one per merge, and sorted they are exactly the single-linkage heights: Kruskal's order of edge insertion is the order of single-linkage merges (Advanced). With distinct distances the minimum spanning tree is unique, so any MST algorithm gives the same edges; implementing Prim's $O(n^2)$ version yourself is a good extension.

## Mastery checklist

- [ ] 1 Recognized: I can say what a dendrogram shows and name single, complete and average linkage.
- [ ] 2 Understood: I can explain the update rules, why heights are monotone for these linkages, why single linkage chains, and why average linkage on sequence distances is UPGMA.
- [ ] 3 Practiced: I can run the algorithm by hand on a 5 × 5 distance matrix, implement it from scratch, and reproduce SciPy's `linkage` output.
- [ ] 4 Applied: I clustered the samples and the top variable genes of a real expression dataset with two linkages and two distances, compared the cuts, and checked them against the experimental design.
- [ ] 5 Explained: I can teach the ultrametric view, the link with minimum spanning trees and Ward's criterion, and when to prefer a flat or graph-based method.

## References

[^isl]: [[An Introduction to Statistical Learning (James)]], ch. 12 "Unsupervised Learning" (hierarchical clustering: dendrograms, cutting, linkage types, choice of dissimilarity, practical issues).
[^msmb]: [[Modern Statistics for Modern Biology (Holmes)]], exploration and structure part (clustering, hierarchical clustering and its linkage methods).
[^durbin]: [[Biological Sequence Analysis (Durbin)]], ch. 7 "Building phylogenetic trees" (UPGMA and the molecular clock).
[^eisen]: [[Eisen 1998 - Cluster Analysis and Display of Genome-Wide Expression Patterns]], *PNAS* 95(25):14863-14868.
