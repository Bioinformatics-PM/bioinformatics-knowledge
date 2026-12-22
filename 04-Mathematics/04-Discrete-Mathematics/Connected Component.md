---
aliases:
  - Connected Components
  - Component (Graph Theory)
  - Connectivity
  - Weakly Connected Component
  - Composante connexe
tags:
  - type/concept
  - domain/mathematics
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Graph]]"
  - "[[Binary Relation]]"
  - "[[Graph Traversal]]"
related:
  - "[[Directed Graph]]"
  - "[[Disjoint-Set Data Structure]]"
  - "[[Graph Laplacian]]"
  - "[[Hierarchical Clustering]]"
  - "[[Minimum Spanning Tree]]"
  - "[[Graph-Based Clustering]]"
  - "[[Protein Family]]"
  - "[[Sequence Homology]]"
  - "[[Tree (Graph Theory)]]"
projects: []
sources:
  - "[[Mathematics for Computer Science (Lehman)]]"
  - "[[Introduction to Algorithms (Cormen)]]"
  - "[[Coursera Stanford - Algorithms Specialization]]"
  - "[[Pearson 2013 - An Introduction to Sequence Similarity Searching]]"
  - "[[Enright 2002 - An Efficient Algorithm for Large-Scale Detection of Protein Families]]"
---

# Connected Component

> [!abstract]
> A connected component is a maximal piece of a graph in which every vertex can reach every other; finding the components of an all-against-all similarity graph is the simplest way to group sequences into families, and its failure modes (chaining through multi-domain proteins, sensitivity to the threshold) are as instructive as its successes.

## Definition

In an undirected graph $G = (V, E)$, write $u \sim v$ if some path joins $u$ and $v$. This relation is an equivalence relation, and its classes are the **connected components** of $G$: maximal sets of vertices that are pairwise joined by paths, together with the edges between them.[^lehman] $G$ is **connected** if it has exactly one component. A vertex of degree 0 is a component by itself. For directed graphs, the analogous notions are strongly and weakly connected components ([[Directed Graph]]).

## Why it matters

- **Protein families.** Compare every protein with every other (BLAST, all against all), link two proteins when their similarity is significant, and take the components: each is a candidate family. Homology is inferred from statistically significant similarity judged by expectation values,[^pearson] and components extend it through intermediates: two distant members with no direct hit can still be linked by a chain of significant hits ([[Sequence Homology]], [[Protein Family]]).
- **Grouping by chains of small differences.** Barcodes or reads that differ by sequencing errors, or k-mers joined by overlaps, form components of a similarity graph ([[Graph Traversal]]).
- **Data checks.** The number and sizes of components of an interaction network or an assembly graph are among the first statistics to report: an isolated vertex or a tiny component may be a separate replicon, an unconnected protein, or missing data.
- **Divide and conquer.** Many computations decompose over components: transcripts that share no read can be quantified separately ([[Bipartite Graph]]).

## Core (L2)

### Properties

- The components **partition** $V$: every vertex lies in exactly one.
- **Edges and components.** If $G$ has $n$ vertices and $c$ components, then $|E| \ge n - c$, with equality exactly when $G$ has no cycle (a forest). Each component with $n_i$ vertices is connected, hence needs at least $n_i - 1$ edges (a [[Tree (Graph Theory)|spanning tree]]), and summing gives $\sum_i (n_i - 1) = n - c$.
- **Adding an edge** $\{u, v\}$ merges the components of $u$ and $v$ if they differ, and changes nothing otherwise, so $c$ drops by at most 1. Hence connecting $c$ components needs at least $c - 1$ new edges.

### Finding the components

Run a breadth-first or depth-first search from any unlabelled vertex, label everything it reaches, and repeat until all vertices are labelled. Each vertex and edge is processed once: $\Theta(|V| + |E|)$ in total ([[Graph Traversal]]).[^clrs20][^stanford] When edges arrive one at a time, as when hits are streamed from an all-against-all comparison, a [[Disjoint-Set Data Structure]] maintains the components with nearly constant work per edge, without storing the graph.[^clrs-ds]

### Bio: protein families from a similarity graph

The figure shows a toy similarity graph (invented E-values) at the threshold $E \le 10^{-10}$. Proteins X1 to X4 carry domain X, Y1 to Y3 domain Y, and XY carries both domains; Z1 and Z2 have no significant hit.

```mermaid
flowchart LR
    subgraph FX["domain X family"]
        X1 --- X2
        X1 --- X3
        X2 --- X3
        X3 ---|"1e-12"| X4
    end
    subgraph FY["domain Y family"]
        Y1 --- Y2
        Y2 --- Y3
    end
    X2 ---|"1e-30"| XY
    XY ---|"1e-25"| Y1
    Z1
    Z2
```

The graph has three components: one with 8 proteins, and Z1 and Z2 alone. X4 is a remote member of family X, linked only through X3, which is the strength of components. But XY, a two-domain protein, joins the X and Y families into one component although no X protein resembles any Y protein, which is the weakness. Multi-domain proteins, promiscuous domains and fragments are exactly the problems that motivated graph clustering methods such as TRIBE-MCL, which replace components by clusters of a similarity graph.[^tribe] No threshold rescues components here (code below): cutting the bridge requires $E < 10^{-30}$, which also separates X4 and Y3 from their families.

## Advanced (L3)

### Components are single-linkage clusters

Sort the pairs by distance (here, E-value). Two proteins are in the same **single-linkage** cluster at level $t$ when a chain of pairs, each at distance $\le t$, joins them ([[Hierarchical Clustering]]). That is precisely a path in the threshold graph $G_t$ whose edges are the pairs at distance $\le t$. So the single-linkage clusters at level $t$ are the components of $G_t$, and lowering the stringency can only merge them (the component count is non-increasing in $t$). The whole hierarchy is encoded in a [[Minimum Spanning Tree]] of the complete distance graph: deleting its edges longer than $t$ leaves the clusters at level $t$.[^stanford] This is why components inherit the known chaining weakness of single linkage.

### Counting components with linear algebra

For the Laplacian $L = D - A$ of an undirected graph ([[Graph Laplacian]]), the number of zero eigenvalues equals the number of components. Proof: $\mathbf{x}^{\mathsf T} L \mathbf{x} = \sum_{\{u, v\} \in E} (x_u - x_v)^2$, so $L\mathbf{x} = 0$ implies (multiplying by $\mathbf{x}^{\mathsf T}$) that $x_u = x_v$ along every edge, hence $\mathbf{x}$ is constant on each component; conversely the indicator vector of each component lies in the null space. These $c$ indicators are independent, so the null space has dimension $c$. Small eigenvalues that are not exactly zero signal **nearly** disconnected pieces, joined by few edges: the idea behind spectral clustering. In the toy graph the smallest non-zero eigenvalue is 0.189, reflecting the XY bridge (code below).

### Components in directed and growing graphs

In a directed graph, a traversal from $v$ finds the vertices downstream of $v$, not a component; the weakly connected components are the components of the graph with directions ignored, and the strongly connected components need the two-pass algorithm of [[Directed Graph]]. Whether a real network has more, or larger, components than expected is judged against random graphs with the same number of vertices and edges ([[Random Graph]]).

## Mathematical representation

- $u \sim v \iff$ some walk joins $u$ and $v$ (equivalently a path, since every walk contains a path, see [[Graph#Mathematical representation]]). $\sim$ is reflexive, symmetric and transitive; the components are the classes $V = C_1 \sqcup \dots \sqcup C_c$.
- $|E| \ge n - c(G)$, with equality iff $G$ is a forest.
- $c(G + e) \in \{c(G), c(G) - 1\}$.
- Threshold graphs: $G_t = (V, \{\{u, v\} : d(u, v) \le t\})$; $t \le t' \Rightarrow c(G_t) \ge c(G_{t'})$.
- $c(G) = \dim \ker L$, with $L = D - A$ and $\mathbf{x}^{\mathsf T} L \mathbf{x} = \sum_{\{u,v\} \in E}(x_u - x_v)^2$.

## Computational representation

The pipeline: hits table → threshold graph (adjacency lists) → components by breadth-first search → a sweep over thresholds.

```python
from collections import deque
import numpy as np

# invented all-against-all E-values (pairs not listed: no hit)
HITS = {("X1", "X2"): 1e-80, ("X1", "X3"): 1e-40, ("X2", "X3"): 1e-45, ("X3", "X4"): 1e-12,
        ("X1", "X4"): 1e-3, ("Y1", "Y2"): 1e-60, ("Y2", "Y3"): 1e-20, ("Y1", "Y3"): 1e-8,
        ("XY", "X2"): 1e-30, ("XY", "Y1"): 1e-25, ("Z1", "Y3"): 0.8}
PROTEINS = ["X1", "X2", "X3", "X4", "XY", "Y1", "Y2", "Y3", "Z1", "Z2"]

def similarity_graph(proteins, hits, max_evalue):
    """Undirected graph: an edge for every pair with E-value <= max_evalue."""
    adj = {p: set() for p in proteins}
    for (a, b), e in hits.items():
        if e <= max_evalue:
            adj[a].add(b)
            adj[b].add(a)
    return adj

def components(adj):
    """Connected components by repeated breadth-first search, O(V + E)."""
    label, comps = {}, []
    for s in adj:
        if s in label:
            continue
        label[s] = len(comps)
        comp, queue = [s], deque([s])
        while queue:
            u = queue.popleft()
            for w in adj[u]:
                if w not in label:
                    label[w] = len(comps)
                    comp.append(w)
                    queue.append(w)
        comps.append(sorted(comp))
    return comps

adj = similarity_graph(PROTEINS, HITS, 1e-10)
comps = components(adj)
print(comps)
n_edges = sum(len(s) for s in adj.values()) // 2
print("n =", len(adj), "edges =", n_edges, "c =", len(comps), "check |E| >= n - c:", n_edges >= len(adj) - len(comps))

for t in (1e-50, 1e-20, 1e-10, 1e-5, 1.0):
    cs = components(similarity_graph(PROTEINS, HITS, t))
    print(f"E <= {t:g}: {len(cs)} components, sizes {sorted(map(len, cs), reverse=True)}")
```

```text
[['X1', 'X2', 'X3', 'X4', 'XY', 'Y1', 'Y2', 'Y3'], ['Z1'], ['Z2']]
n = 10 edges = 8 c = 3 check |E| >= n - c: True
E <= 1e-50: 8 components, sizes [2, 2, 1, 1, 1, 1, 1, 1]
E <= 1e-20: 4 components, sizes [7, 1, 1, 1]
E <= 1e-10: 3 components, sizes [8, 1, 1]
E <= 1e-05: 3 components, sizes [8, 1, 1]
E <= 1: 2 components, sizes [9, 1]
```

The sweep shows both failure modes. Too strict ($10^{-50}$), families shatter into pairs and singletons. From $10^{-20}$ on, XY has already fused the X and Y families. Too permissive ($E \le 1$), a meaningless hit (Z1-Y3, $E = 0.8$) pulls Z1 in. With 8 edges, 10 vertices and 3 components, $|E| = 8 > n - c = 7$: the graph has one cycle (the triangle X1, X2, X3). On real data the same code runs on a hits table of millions of rows; only the graph construction changes (stream the file, or use a disjoint-set structure).

## Worked example

> [!example] Components by hand, at $E \le 10^{-10}$
> 1. **Edges kept**: X1-X2, X1-X3, X2-X3, X3-X4, Y1-Y2, Y2-Y3, XY-X2, XY-Y1 (8 edges). Dropped: X1-X4 ($10^{-3}$), Y1-Y3 ($10^{-8}$), Z1-Y3 (0.8).
> 2. **Search from X1**: reach X2 and X3, then X4 (from X3) and XY (from X2), then Y1 (from XY), then Y2 and Y3. Component 1 has 8 proteins.
> 3. **Restart** from the first unlabelled vertex, Z1: no neighbour. Then Z2: no neighbour. Three components.
> 4. **Check** $|E| \ge n - c$: $8 \ge 10 - 3 = 7$. One edge more than a forest would need, closing the triangle X1, X2, X3.
> 5. **Interpretation**: removing XY splits component 1 into the X family (4 proteins) and the Y family (3 proteins). XY is a **cut vertex**: in sequence terms, a protein whose two domains belong to different families. A family assignment should be made per domain, not per protein.

## Common misconceptions

> [!warning] "A component is a family (or a cluster, or a complex)"
> A component only guarantees chains of links. A single bridging vertex (a multi-domain protein, a chimeric read, a false-positive interaction) merges unrelated groups. Inspect large components, look for cut vertices, or use a clustering method designed for this ([[Graph-Based Clustering]]).[^tribe]

> [!warning] "A stricter threshold gives cleaner components"
> Stringency trades one error for another: strict thresholds split true families and lose remote homologs; permissive ones merge through noise. Report results over a range of thresholds, as in the sweep above.

> [!warning] "Every protein in a component resembles every other"
> Components are typically far from cliques: X4 and Y3 are in the same component with no hit between them, six edges apart in the graph. Similarity is not transitive; connectivity is.

> [!warning] "One traversal from a vertex of a directed graph gives its component"
> It gives its downstream set. Mutual reachability needs the strongly connected components ([[Directed Graph]]).

## Exercises

> [!question] Exercise 1 (L2)
> A graph has 12 vertices and 7 edges. At least how many components does it have? If it has exactly that many, what can you say about its cycles?

> [!success]- Solution
> $|E| \ge n - c$ gives $c \ge 12 - 7 = 5$. If $c = 5$, then $|E| = n - c$ exactly, so the graph is a forest: no cycle at all, each component a tree.

> [!question] Exercise 2 (L2)
> An assembly graph has 40 components. What is the minimum number of new links (for example from long reads or scaffolding) needed to connect it into one piece? Why can a single new link not merge three components?

> [!success]- Solution
> Each new edge lowers the number of components by at most 1, so at least $40 - 1 = 39$ links are needed. An edge has two endpoints, which lie in at most two components; the other components are untouched.

> [!question] Exercise 3 (L3, Python)
> Remove the two-domain protein XY from the toy data and recompute the components at $E \le 10^{-10}$. Then explain why no single E-value threshold gives the two families with XY present.

> [!success]- Solution
> ```python
> no_xy = similarity_graph([p for p in PROTEINS if p != "XY"],
>                          {k: v for k, v in HITS.items() if "XY" not in k}, 1e-10)
> print(components(no_xy))
> ```
> Output: `[['X1', 'X2', 'X3', 'X4'], ['Y1', 'Y2', 'Y3'], ['Z1'], ['Z2']]`. With XY present, its two hits ($10^{-30}$ and $10^{-25}$) are stronger than the links of X4 ($10^{-12}$) and Y3 ($10^{-20}$) to their families. Any threshold that keeps X4 and Y3 keeps both bridges; any threshold that drops a bridge drops X4 and Y3. The fix is not a threshold but a better model: split XY into its domains, or cluster with a method that penalizes weak bridges.

> [!question] Exercise 4 (L3, Python)
> Build the Laplacian $L = D - A$ of the toy graph at $E \le 10^{-10}$ and count its zero eigenvalues. Prove that this count equals the number of components.

> [!success]- Solution
> ```python
> idx = {p: i for i, p in enumerate(PROTEINS)}
> A = np.zeros((len(PROTEINS), len(PROTEINS)))
> for u in adj:
>     for w in adj[u]:
>         A[idx[u], idx[w]] = 1
> L = np.diag(A.sum(axis=1)) - A
> ev = np.linalg.eigvalsh(L)
> print(np.round(ev, 3).tolist(), "zero eigenvalues:", int(np.sum(np.abs(ev) < 1e-9)))
> ```
> Output: `[-0.0, 0.0, 0.0, 0.189, 0.821, 1.256, 2.222, 3.335, 3.758, 4.42] zero eigenvalues: 3`, matching the 3 components (the `-0.0` is rounding noise). Proof: see Advanced; the quadratic form $\sum_{\{u,v\} \in E}(x_u - x_v)^2$ vanishes exactly for vectors constant on each component, a space of dimension $c$. The next eigenvalue, 0.189, is small because the 8-protein component nearly splits at XY.

> [!question] Exercise 5 (L3)
> Prove that for $t \le t'$, every component of $G_t$ is contained in a component of $G_{t'}$, and deduce that single-linkage clusters form a hierarchy.

> [!success]- Solution
> $G_t$ has a subset of the edges of $G_{t'}$ (a pair at distance $\le t$ is at distance $\le t'$). A path in $G_t$ is therefore a path in $G_{t'}$, so vertices joined in $G_t$ are joined in $G_{t'}$: each component of $G_t$ lies inside one component of $G_{t'}$. As $t$ grows, components only merge, never split, which is a nested hierarchy: the dendrogram of single-linkage clustering, cut at height $t$, gives the components of $G_t$.

## Mastery checklist

- [ ] 1 Recognized: I can define a connected component and connectedness, and tell components from strongly and weakly connected components.
- [ ] 2 Understood: I can prove that components partition the vertices, that $|E| \ge n - c$, and that one edge merges at most two components.
- [ ] 3 Practiced: I can find components by traversal in Python, sweep a similarity threshold and count components from the Laplacian.
- [ ] 4 Applied: I built an all-against-all similarity graph from real BLAST output, reported component sizes over several thresholds, and inspected the largest component for bridging proteins.
- [ ] 5 Explained: I can teach why components are single-linkage clusters, why multi-domain proteins break them, and what graph clustering methods change.

## References

[^lehman]: [[Mathematics for Computer Science (Lehman)]], 2017 revision, graphs part: connectivity, connected components, trees and forests.
[^clrs20]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), ch. 20 "Elementary Graph Algorithms" (breadth-first and depth-first search in $O(V + E)$; connected components).
[^clrs-ds]: [[Introduction to Algorithms (Cormen)]], 4th ed., treatment of disjoint-set data structures (connected components as an application; union by rank and path compression).
[^stanford]: [[Coursera Stanford - Algorithms Specialization]], course 2 (BFS and DFS applications, connectivity) and course 3 (minimum spanning trees and clustering).
[^pearson]: [[Pearson 2013 - An Introduction to Sequence Similarity Searching]], *Current Protocols in Bioinformatics* 42:3.1.1-3.1.8 (homology inferred from statistically significant similarity; expectation values).
[^tribe]: [[Enright 2002 - An Efficient Algorithm for Large-Scale Detection of Protein Families]], *Nucleic Acids Research* 30:1575-1584.
