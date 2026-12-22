---
aliases:
  - MST
  - Minimum Spanning Forest
  - Kruskal's Algorithm
  - Prim's Algorithm
  - Cut Property
  - Arbre couvrant de poids minimal
tags:
  - type/algorithm
  - domain/computer-science
  - domain/mathematics
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Tree (Graph Theory)]]"
  - "[[Connected Component]]"
  - "[[Graph Representation]]"
  - "[[Disjoint-Set Data Structure]]"
  - "[[Heap]]"
  - "[[Greedy Algorithm]]"
related:
  - "[[Shortest Path]]"
  - "[[Hierarchical Clustering]]"
  - "[[Clustering]]"
  - "[[Distance Matrix]]"
  - "[[Graph-Based Clustering]]"
  - "[[K-Nearest Neighbors Algorithm]]"
  - "[[UPGMA]]"
  - "[[Amortized Analysis]]"
  - "[[Randomized Algorithm]]"
projects:
  - "[[08-phylogenetic-engine]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Introduction to Algorithms (Cormen)]]"
  - "[[MIT 6.046J - Design and Analysis of Algorithms]]"
  - "[[Coursera Stanford - Algorithms Specialization]]"
  - "[[Dijkstra 1959 - A Note on Two Problems in Connexion with Graphs]]"
---

# Minimum Spanning Tree

> [!abstract]
> A minimum spanning tree connects all vertices of a weighted graph with the lightest possible set of edges; Kruskal's and Prim's greedy algorithms find it because the lightest edge crossing any cut is always safe, and deleting its heaviest edges yields single-linkage clusters.

## Problem

- **Input**: a connected undirected graph $G = (V, E)$ with edge weights $w : E \to \mathbb{R}$; often the complete graph of a [[Distance Matrix]] between $n$ objects.
- **Output**: a spanning tree $T \subseteq E$ (connected, acyclic, $|V| - 1$ edges: [[Tree (Graph Theory)]]) of minimum total weight $w(T) = \sum_{e \in T} w(e)$. On a disconnected graph, a minimum spanning **forest**, one tree per [[Connected Component]].
- **Biological use**: single-linkage [[Hierarchical Clustering]] of genes, cells or sequences is exactly Kruskal's algorithm on their distance matrix; cutting the tree's heaviest edges gives clusters with maximal separation; MST distances define the minimax ("chaining") distance between objects.

## Intuition

Look at any split of the vertices into two sides (a **cut**). Some edge must cross it, since the tree connects everything, and replacing whichever crossing edge a tree uses by the **lightest** crossing edge never makes the tree heavier. So the lightest crossing edge is always a safe greedy choice.[^clrs21][^6046-l12] The two classical algorithms only differ in which cut they look at:

- **Kruskal**: scan all edges from lightest to heaviest and keep an edge unless it closes a cycle. The cut is "the component of one endpoint versus the rest". Cycle checks use a [[Disjoint-Set Data Structure]].
- **Prim**: grow one tree from a root, always adding the lightest edge leaving it. The cut is "current tree versus the rest". A [[Heap]] holds the candidate edges, as in Dijkstra's [[Shortest Path]] algorithm (Prim keys a vertex by one edge weight, Dijkstra by a whole path weight).

![[mst-cut-property.svg]]

*Invented weights. The MST (blue, total 22) contains D-E, the lightest of the four edges crossing the cut $\{A, B, C, E\}$ versus $\{D, F\}$.*

## Mathematical formulation

A **cut** $(S, V \setminus S)$ is crossed by edge $(u, v)$ if exactly one endpoint lies in $S$; a crossing edge of minimum weight is **light**. A cut **respects** an edge set $A$ if no edge of $A$ crosses it.

**Cut property.** Let $A$ be contained in some MST, and let a cut respect $A$. Then any light edge $e$ crossing the cut is **safe**: $A \cup \{e\}$ is contained in some MST.[^clrs21]

*Proof (exchange).* Let $T \supseteq A$ be an MST with $e = (u, v) \notin T$. The path from $u$ to $v$ in $T$ starts on one side of the cut and ends on the other, so it contains a crossing edge $e' \in T$, and $e' \notin A$ because the cut respects $A$. Then $T' = T \setminus \{e'\} \cup \{e\}$ is a spanning tree (removing $e'$ splits $T$ into two parts that $e$ reconnects), and $w(T') = w(T) - w(e') + w(e) \le w(T)$ because $e$ is light. So $T'$ is an MST containing $A \cup \{e\}$. $\square$

**Cycle property.** If $e$ is the unique heaviest edge of some cycle, no MST contains $e$: removing $e$ from a tree and adding a lighter edge of the cycle that reconnects the two parts would give a lighter tree (Exercise 4).

**Correctness of the algorithms.** Kruskal accepts $(u, v)$ when $u$ and $v$ are in different components of the current forest $A$: the cut (component of $u$, rest) respects $A$, and $(u, v)$ is light for it because every lighter crossing edge was examined earlier and would already have merged the two sides. Prim's cut (tree, rest) respects the tree, and it adds a light edge by construction. In both cases induction on the cut property gives an MST.

**Consequence: uniqueness.** If all weights are distinct, the MST is unique (Exercise 3). With ties, several MSTs can exist, but all have the same sorted list of edge weights.

## Algorithm

```text
KRUSKAL(V, E):                         PRIM(V, E, r):
    make each vertex its own set           tree ← {r};  Q ← edges leaving r (min-heap)
    T ← ∅                                  while Q not empty and |tree| < |V|:
    for (u,v) in E by increasing w:            (u,v) ← EXTRACT-MIN(Q)       # u in tree
        if FIND(u) ≠ FIND(v):                  if v in tree: continue
            T ← T ∪ {(u,v)}; UNION(u, v)        add v and (u,v) to the tree
    return T                                    push the edges leaving v
```

## Complexity

| | Time | Space |
|---|---|---|
| Kruskal (sort + union-find) | $O(E \log E) = O(E \log V)$ | $O(V + E)$ |
| Prim, binary heap | $O(E \log V)$ | $O(V + E)$ |
| Prim, Fibonacci heap | $O(E + V \log V)$ | $O(V + E)$ |
| Prim, array of keys (dense graph) | $O(V^2)$ | $O(V)$ |
| Randomized (Karger, Klein, Tarjan) | $O(V + E)$ expected | |

Sorting dominates Kruskal; the union-find operations cost almost linear total time with union by rank and path compression ([[Amortized Analysis]]).[^clrs21][^clrs19] The randomized expected linear-time algorithm is the fastest known.[^6046-l12] For $n$ objects with all pairwise distances, $E = n(n-1)/2$, and Prim with an array of keys runs in $O(n^2)$, which is optimal since every distance must be read; for $10^6$ single cells that is already $5 \times 10^{11}$ distances, so large analyses work on a sparse [[K-Nearest Neighbors Algorithm|k-nearest-neighbor]] graph, whose spanning tree only approximates the true MST (and is a forest if the k-NN graph is disconnected).

## Implementation

Kruskal with a union-find structure, Prim with `heapq`, and brute force over all $(|V| - 1)$-edge subsets on random graphs as the test oracle:

```python
import heapq
import itertools
import random


class DisjointSet:
    """Union by rank and path compression (path halving)."""
    def __init__(self, items):
        self.parent = {x: x for x in items}
        self.rank = {x: 0 for x in items}

    def find(self, x):
        while self.parent[x] != x:
            self.parent[x] = self.parent[self.parent[x]]
            x = self.parent[x]
        return x

    def union(self, x, y):
        rx, ry = self.find(x), self.find(y)
        if rx == ry:
            return False                     # same component: edge would close a cycle
        if self.rank[rx] < self.rank[ry]:
            rx, ry = ry, rx
        self.parent[ry] = rx
        self.rank[rx] += self.rank[rx] == self.rank[ry]
        return True


def kruskal(vertices, edges):
    """edges: (weight, u, v). Returns the minimum spanning forest as a list of edges."""
    ds = DisjointSet(vertices)
    return [(w, u, v) for w, u, v in sorted(edges) if ds.union(u, v)]


def prim(vertices, edges, root):
    adj = {v: [] for v in vertices}
    for w, u, v in edges:
        adj[u].append((w, u, v))
        adj[v].append((w, v, u))
    in_tree, tree = {root}, []
    heap = list(adj[root])
    heapq.heapify(heap)
    while heap and len(in_tree) < len(vertices):
        w, u, v = heapq.heappop(heap)
        if v in in_tree:
            continue                         # both ends already in the tree
        in_tree.add(v)
        tree.append((w, u, v))
        for e in adj[v]:
            if e[2] not in in_tree:
                heapq.heappush(heap, e)
    return tree


def brute_mst_weight(vertices, edges):
    """Lightest set of |V|-1 edges that connects all vertices."""
    best = None
    for sub in itertools.combinations(edges, len(vertices) - 1):
        ds = DisjointSet(vertices)
        if all(ds.union(u, v) for _, u, v in sub):     # no cycle, so a spanning tree
            total = sum(w for w, _, _ in sub)
            best = total if best is None else min(best, total)
    return best


E = [(4, "A", "B"), (2, "A", "C"), (5, "B", "C"), (10, "B", "D"), (8, "C", "D"),
     (3, "C", "E"), (7, "D", "E"), (6, "D", "F"), (9, "E", "F")]     # invented weights
V = "ABCDEF"
T = kruskal(V, E)
print(T, sum(w for w, _, _ in T))
P = prim(V, E, "A")
print(P, sum(w for w, _, _ in P))

random.seed(3)
for _ in range(300):
    n = random.randint(2, 7)
    vs = list(range(n))
    es = [(random.randint(1, 20), u, v) for u, v in itertools.combinations(vs, 2)
          if random.random() < 0.6]
    es += [(random.randint(1, 20), i, i + 1) for i in range(n - 1)]   # keep it connected
    k = sum(w for w, _, _ in kruskal(vs, es))
    assert k == sum(w for w, _, _ in prim(vs, es, 0)) == brute_mst_weight(vs, es)
print("ok")
```

```text
[(2, 'A', 'C'), (3, 'C', 'E'), (4, 'A', 'B'), (6, 'D', 'F'), (7, 'D', 'E')] 22
[(2, 'A', 'C'), (3, 'C', 'E'), (4, 'A', 'B'), (7, 'E', 'D'), (6, 'D', 'F')] 22
ok
```

Continuing the same session: single-linkage clustering of six genes (invented correlation distances) by naive agglomeration and from the MST, with SciPy's `linkage` as an independent check:

```python
genes = ["g1", "g2", "g3", "g4", "g5", "g6"]
pairs = {("g1", "g2"): .10, ("g1", "g3"): .40, ("g1", "g4"): .90, ("g1", "g5"): .85,
         ("g1", "g6"): .70, ("g2", "g3"): .35, ("g2", "g4"): .80, ("g2", "g5"): .95,
         ("g2", "g6"): .75, ("g3", "g4"): .60, ("g3", "g5"): .65, ("g3", "g6"): .50,
         ("g4", "g5"): .20, ("g4", "g6"): .55, ("g5", "g6"): .45}   # invented distances
D = {(a, b): d for (a, b), d in pairs.items()} | {(b, a): d for (a, b), d in pairs.items()}

mst = kruskal(genes, [(d, a, b) for (a, b), d in pairs.items()])
print([(a, b, d) for d, a, b in mst])


def single_linkage(genes, D):
    """Naive agglomeration: merge the two clusters with the closest pair of members."""
    clusters, heights = [frozenset([g]) for g in genes], []
    while len(clusters) > 1:
        h, A, B = min((min(D[x, y] for x in A for y in B), A, B)
                      for A, B in itertools.combinations(clusters, 2))
        clusters = [C for C in clusters if C not in (A, B)] + [A | B]
        heights.append(h)
    return heights


print(single_linkage(genes, D), [d for d, _, _ in mst])


def k_clusters(genes, mst, k):
    """Drop the k-1 heaviest MST edges; the components are the clusters."""
    keep = sorted(mst)[: len(genes) - k]
    comp = {g: {g} for g in genes}
    for _, a, b in keep:
        merged = comp[a] | comp[b]
        for g in merged:
            comp[g] = merged
    return sorted({frozenset(c) for c in comp.values()}, key=min)


parts = k_clusters(genes, mst, 2)
spacing = min(D[a, b] for a, b in itertools.product(*parts))
print([sorted(p) for p in parts], spacing)

import numpy as np
from scipy.cluster.hierarchy import linkage
from scipy.spatial.distance import squareform
M = np.array([[0 if a == b else D[a, b] for b in genes] for a in genes])
print(linkage(squareform(M), method="single")[:, 2])
```

```text
[('g1', 'g2', 0.1), ('g4', 'g5', 0.2), ('g2', 'g3', 0.35), ('g5', 'g6', 0.45), ('g3', 'g6', 0.5)]
[0.1, 0.2, 0.35, 0.45, 0.5] [0.1, 0.2, 0.35, 0.45, 0.5]
[['g1', 'g2', 'g3'], ['g4', 'g5', 'g6']] 0.5
[0.1  0.2  0.35 0.45 0.5 ]
```

The merge heights of single linkage, computed three ways, are the MST edge weights. The naive agglomeration costs $O(n^3)$ or worse; the MST route costs $O(n^2)$.

## Worked example

> [!example] Kruskal and Prim on the graph of the figure
> **Kruskal.** Sorted edges: AC 2, CE 3, AB 4, BC 5, DF 6, DE 7, CD 8, EF 9, BD 10.
>
> | Edge | Components before | Decision |
> |---|---|---|
> | AC 2 | all singletons | accept: {A, C} |
> | CE 3 | {A, C} | accept: {A, C, E} |
> | AB 4 | {A, C, E}, {B} | accept: {A, B, C, E} |
> | BC 5 | B and C in the same component | **reject** (cycle A-B-C) |
> | DF 6 | {D}, {F} | accept: {D, F} |
> | DE 7 | {A, B, C, E}, {D, F} | accept: one component, stop |
>
> Total $2 + 3 + 4 + 6 + 7 = 22$, after examining 6 of the 9 edges.
>
> **Prim from A.** Keys after each addition: add C (2), then E (3; D's best is now CD 8), then B (4), then D (7, via E, which beat CD 8 and BD 10), then F (6, via D, which beat EF 9). Same five edges, same total 22, added in a different order. With distinct weights, the MST is unique, so every correct algorithm returns this tree.

## Limitations

> [!warning] What an MST does and does not mean
> - **Single linkage chains.** Because cluster distance is the closest pair, a chain of intermediate points can merge two well-separated groups at a low height. This is the minimax property below; it makes single linkage sensitive to a few noisy points lying between groups ([[Hierarchical Clustering]], [[Clustering]]).
> - **Not a shortest-path tree.** The MST minimizes the **sum** of edge weights; the path between two vertices in it can be much longer than their shortest path ([[Shortest Path]]).
> - **Undirected only.** For directed graphs (a minimum spanning arborescence), choosing the lightest edge leaving a set is no longer safe, and a different algorithm is needed.
> - **Ties.** With equal weights, the tree, and hence the drawn hierarchy, may depend on input order, although the merge heights do not.

## Variants and successors

- **Reverse-delete**: scan edges from heaviest to lightest and delete each one whose removal keeps the graph connected (correct by the cycle property, Exercise 4).
- **Maximum spanning tree**: negate the weights, for example to keep the strongest similarities.
- **Minimum spanning forest** on a thresholded or k-NN graph: the starting point of [[Graph-Based Clustering]].
- **Average and complete linkage** ([[UPGMA]] is average linkage) have no MST shortcut: they need the full agglomeration.

## Advanced (L3)

### Single linkage is Kruskal

**Theorem.** On the complete graph with weights $d(i, j)$, the clusters of single-linkage agglomeration after $m$ merges are the components of Kruskal's forest after $m$ accepted edges, and the $m$-th merge height is the $m$-th MST edge weight (ties broken consistently).

*Proof by induction.* Suppose the clusters equal Kruskal's components. Single linkage merges the two clusters $A, B$ minimizing $\min_{a \in A, b \in B} d(a, b)$, the lightest edge between two different components. Kruskal's next accepted edge is the lightest edge it has not yet examined joining two different components; every lighter edge was already examined and lies inside a component. It is the same edge, with the same weight. $\square$

Consequences: single linkage runs in $O(n^2)$ by Prim on the distance matrix; **cutting the dendrogram at height $h$** keeps exactly the MST edges of weight $\le h$; and deleting the $k - 1$ heaviest MST edges gives the $k$-clustering that **maximizes the spacing**, the smallest distance between points of different clusters (Exercise 6).[^stanford3]

### Minimax distances and ultrametrics

For any $u, v$, the path between them in an MST minimizes, over all $u$-$v$ paths in $G$, the **largest** edge weight on the path (Exercise 5). This minimax distance $c(u, v)$ is the height at which single linkage first puts $u$ and $v$ in the same cluster (their **cophenetic** distance), and it satisfies the ultrametric inequality $c(u, x) \le \max(c(u, v), c(v, x))$: concatenate the two paths, whose largest edge is at most the larger of the two maxima. Single linkage therefore replaces the input distances by an ultrametric, as every dendrogram does, defined here by paths: two points are close as soon as a chain of short steps joins them. That is the mathematical content of "chaining".

### History

Dijkstra's 1959 note solved two problems on graphs with positive lengths: the tree of minimum total length connecting all vertices, and the shortest path between two vertices.[^dijkstra] Both answers grow a structure from the set of vertices already reached, which is the shared greedy idea of Prim's and Dijkstra's algorithms.

## Exercises

> [!question] Exercise 1 (L2)
> Run Kruskal on PQ 3, PR 1, QR 4, QS 2, RS 6, RT 5, ST 7.

> [!success]- Solution
> PR 1 accept; QS 2 accept; PQ 3 accept (joins {P, R} and {Q, S}); QR 4 reject (Q and R already connected); RT 5 accept: four edges, stop. MST {PR, QS, PQ, RT}, weight 11. RS 6 and ST 7 are never examined.

> [!question] Exercise 2 (L2)
> Run Prim on the same graph from S. In which order are vertices added, and is the tree the same?

> [!success]- Solution
> From S: keys Q 2, R 6, T 7. Add Q (2): P 3, R becomes 4. Add P (3): R becomes 1. Add R (1): T becomes 5. Add T (5). Order Q, P, R, T; edges SQ, QP, PR, RT, weight 11: the same tree, as it must be since the weights are distinct.

> [!question] Exercise 3 (L2)
> Prove that if all edge weights are distinct, the MST is unique.

> [!success]- Solution
> Let $T_1 \neq T_2$ be two MSTs and $e$ the lightest edge in exactly one of them, say $e \in T_1 \setminus T_2$. Adding $e$ to $T_2$ creates a cycle, which contains an edge $e' \notin T_1$ (otherwise $T_1$ would contain the whole cycle). $e' \in T_2 \setminus T_1$ and $e$ is the lightest edge of the symmetric difference, so $w(e) < w(e')$ (distinct weights). Then $T_2 \setminus \{e'\} \cup \{e\}$ is a spanning tree lighter than $T_2$: contradiction.

> [!question] Exercise 4 (L3)
> Prove the cycle property, and deduce that reverse-delete returns an MST.

> [!success]- Solution
> Let $e = (u, v)$ be the unique heaviest edge of a cycle $C$, and suppose an MST $T$ contains $e$. Removing $e$ splits $T$ into two parts, one containing $u$, the other $v$. The rest of $C$ is a path from $u$ to $v$, so it contains an edge $e'$ joining the two parts, with $w(e') < w(e)$. $T \setminus \{e\} \cup \{e'\}$ is a lighter spanning tree: contradiction. Reverse-delete deletes an edge only if the graph stays connected, that is, if the edge lies on a cycle of the current graph; scanning from the heaviest, it is the heaviest edge of that cycle, so (with distinct weights) it belongs to no MST, and deleting it keeps the MST inside the graph. The final graph is connected and acyclic: the MST.

> [!question] Exercise 5 (L3)
> Prove the minimax property: the MST path between $u$ and $v$ minimizes the maximum edge weight among all $u$-$v$ paths.

> [!success]- Solution
> Let $e$ be the heaviest edge on the MST path between $u$ and $v$. Removing $e$ from the tree defines a cut with $u$ and $v$ on opposite sides, and $e$ is a light edge of that cut: a lighter crossing edge could replace $e$ and lighten the tree. Every $u$-$v$ path in $G$ must cross this cut, hence uses an edge of weight $\ge w(e)$. So no path has a smaller maximum than the MST path, whose maximum is $w(e)$.

> [!question] Exercise 6 (L3, Python)
> Prove that deleting the $k - 1$ heaviest MST edges maximizes the spacing over all $k$-clusterings, and check it for $k = 2$ on the six invented genes by brute force over all bipartitions.

> [!success]- Solution
> Let the deleted edges have weights $\ge d^*$, where $d^*$ is the lightest deleted one; the MST clustering has spacing exactly $d^*$ (by the minimax property, any cross-cluster pair is joined only through a deleted edge, and $d^*$ is itself a cross-cluster distance). Any other $k$-clustering $\mathcal{C}$ splits some MST cluster: two points $p, q$ joined by MST edges of weight $\le d^*$ lie in different clusters of $\mathcal{C}$. Some edge on that path crosses between clusters of $\mathcal{C}$, so the spacing of $\mathcal{C}$ is $\le d^*$.
> ```python
> best = max(
>     (min(D[a, b] for a in A for b in genes if b not in A), sorted(A))
>     for r in range(1, len(genes))
>     for A in itertools.combinations(genes, r) if "g1" in A)
> print(best)   # (0.5, ['g1', 'g2', 'g3'])
> ```
> The best bipartition is the one obtained by deleting the heaviest MST edge g3-g6 (0.50).

## Mastery checklist

- [ ] 1 Recognized: I can define a spanning tree, a cut and a light edge, and state the MST problem.
- [ ] 2 Understood: I can prove the cut property by exchange and explain why Kruskal and Prim both satisfy it.
- [ ] 3 Practiced: I can implement Kruskal with union-find and Prim with a heap, and test them against brute force.
- [ ] 4 Applied: I can compute a single-linkage dendrogram of real expression profiles from the MST and check it against SciPy, in [[08-phylogenetic-engine]] or [[bio-algorithms]].
- [ ] 5 Explained: I can teach why single linkage is Kruskal, what the minimax distance and chaining mean, and when an MST is the wrong summary of a distance matrix.

## References

[^clrs21]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), ch. 21 "Minimum Spanning Trees": the generic method with safe edges, cuts that respect a set and light edges, Kruskal's algorithm with a disjoint-set forest, Prim's algorithm with a min-priority queue, and their running times.
[^clrs19]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), ch. 19 "Data Structures for Disjoint Sets" (union by rank and path compression).
[^6046-l12]: [[MIT 6.046J - Design and Analysis of Algorithms]], Spring 2015, lecture 12 "Greedy Algorithms: Minimum Spanning Tree": optimal substructure and the greedy-choice property, Prim's and Kruskal's algorithms, and the randomized algorithm of Karger, Klein and Tarjan (1993) with expected running time $O(V + E)$, the fastest known.
[^stanford3]: [[Coursera Stanford - Algorithms Specialization]], course 3 "Greedy Algorithms, Minimum Spanning Trees, and Dynamic Programming": minimum spanning trees and clustering.
[^dijkstra]: [[Dijkstra 1959 - A Note on Two Problems in Connexion with Graphs]], *Numerische Mathematik* 1:269-271.
