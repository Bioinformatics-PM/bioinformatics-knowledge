---
aliases:
  - Adjacency Matrices
  - Connection Matrix
  - Walk Counting
  - Weighted Adjacency Matrix
  - Matrice d'adjacence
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
  - "[[Directed Graph]]"
  - "[[Matrix]]"
  - "[[Matrix Multiplication]]"
related:
  - "[[Graph Representation]]"
  - "[[Sparse Matrix]]"
  - "[[Symmetric Matrix]]"
  - "[[Eigenvalues and Eigenvectors]]"
  - "[[Graph Laplacian]]"
  - "[[Bipartite Graph]]"
  - "[[Markov Chain]]"
  - "[[Hi-C]]"
  - "[[Contact Map]]"
  - "[[Gene Co-Expression Network]]"
projects: []
sources:
  - "[[Mathematics for Computer Science (Lehman)]]"
  - "[[Introduction to Algorithms (Cormen)]]"
  - "[[Introduction to Linear Algebra (Strang)]]"
  - "[[Lieberman-Aiden 2009 - Comprehensive Mapping of Long-Range Interactions Reveals Folding Principles of the Human Genome]]"
  - "[[Stuart 2003 - A Gene-Coexpression Network]]"
---

# Adjacency Matrix

> [!abstract]
> The adjacency matrix writes a graph as a square table with a 1 (or a weight) where two vertices are linked; its row sums are degrees, its powers count walks, and its eigenvalues summarize the network, which is why network data, Hi-C contact maps and thresholded correlation matrices are all handled as matrices.

## Definition

Number the vertices $v_1, \dots, v_n$ of a graph $G$. Its **adjacency matrix** is the $n \times n$ matrix $A$ with $A_{ij} = 1$ if there is an edge from $v_i$ to $v_j$ and $A_{ij} = 0$ otherwise.[^lehman][^clrs20] For an undirected graph the edge $\{v_i, v_j\}$ sets both $A_{ij}$ and $A_{ji}$, so $A$ is symmetric; for a [[Directed Graph]], row $i$ lists the heads of the edges leaving $v_i$ and $A$ is generally not symmetric. A **weighted adjacency matrix** stores the weight $w(v_i, v_j)$ instead of 1, and 0 (or "missing") for absent edges.[^clrs20]

## Why it matters

- **Network data often arrive as matrices.** A Hi-C experiment counts contacts between pairs of genomic bins; the first genome-wide maps used 1 Mb bins.[^hic] The resulting contact matrix is a weighted adjacency matrix whose vertices are bins and whose weights are contact counts ([[Hi-C]], [[Contact Map]]). A co-expression network starts from a gene-by-gene correlation matrix and keeps the pairs that pass a criterion[^stuart] ([[Gene Co-Expression Network]]).
- **Linear algebra applies.** Walk counts, reachability, random walks ([[Markov Chain]]), spectral clustering and the [[Graph Laplacian]] are matrix computations on $A$, run with optimized numerical libraries.
- **Storage is a design decision.** A matrix answers "is $u$ linked to $v$?" in constant time but uses $n^2$ cells; biological networks are sparse, so they are stored as adjacency lists or in sparse matrix formats ([[Graph Representation]], [[Sparse Matrix]]).

## Core (L2)

### Reading the matrix

For the toy interaction network of [[Graph]] (8 invented proteins, 8 interactions), $A$ is symmetric with a zero diagonal and its row sums are the degrees 4, 2, 2, 2, 2, 3, 1, 0 (code below). For a directed graph, **row sums are out-degrees and column sums are in-degrees**: in the toy regulatory network of [[Directed Graph]], row S sums to 1 and column S to 0, because S is a source.

In vector form, with $\mathbf{1}$ the all-ones vector, the degree vector is $A\mathbf{1}$ and $\mathbf{1}^{\mathsf T} A \mathbf{1} = 2|E|$ for an undirected graph.

### Powers count walks

**Theorem.** $(A^k)_{ij}$ is the number of walks of length $k$ from $v_i$ to $v_j$.[^lehman]

**Proof** by induction on $k$ ([[Mathematical Induction]]). For $k = 1$ it is the definition. A walk of length $k + 1$ from $v_i$ to $v_j$ is a walk of length $k$ from $v_i$ to some $v_t$ followed by an edge from $v_t$ to $v_j$, so the number of such walks is $\sum_t (A^k)_{it} A_{tj} = (A^{k+1})_{ij}$, the definition of the matrix product ([[Matrix Multiplication]]). $\square$

![[adjacency-matrix-walk-count.svg]]

*Entry $(1, 4)$ of $A^2$ is the dot product of row 1 with column 4: each term $A_{1t} A_{t4} = 1$ is one intermediate vertex $t$, so the sum counts the walks of length 2.*

Consequences used on biological networks:

| Quantity | Formula | Meaning in an interaction network |
|---|---|---|
| $(A^2)_{ij}$, $i \ne j$ | number of common neighbours | shared interaction partners of two proteins |
| $(A^2)_{ii}$ | $\deg(v_i)$ (undirected) | walks out and straight back |
| $\operatorname{tr}(A^2)$ | $2\lvert E \rvert$ | each edge walked in both directions |
| $\operatorname{tr}(A^3)$ | $6 \times$ number of triangles | each triangle walked from 3 starts in 2 directions |
| $(A^k)_{ij} > 0$ | a walk of length exactly $k$ exists | reachable in $k$ steps |

In the toy network, proteins P4 and P5 share 2 partners (P1 and P6), and $\operatorname{tr}(A^3) = 6$ reveals exactly one triangle, P1, P2, P3.

**Reachability.** $v_j$ is reachable from $v_i$ if and only if $\big((I + A)^{n-1}\big)_{ij} > 0$: the matrix $I + A$ adds a "stay" step to every vertex, so its $(n-1)$-th power counts walks of length **at most** $n - 1$, and a shortest walk never needs more ([[Directed Graph#Reachability in matrix form]]).

### Weighted matrices

With weights, $(W^2)_{ij} = \sum_t W_{it} W_{tj}$ sums, over intermediate vertices, the product of the two weights. Whether that means anything depends on the weights. If each row of $W$ holds transition probabilities (non-negative, summing to 1), $(W^k)_{ij}$ is the probability that a random walk started at $v_i$ is at $v_j$ after $k$ steps ([[Markov Chain]]). If the weights are correlations or contact counts, products of weights have no such reading: threshold, normalize or transform first.

### Matrix or lists?

The per-operation costs are tabulated in [[Graph#Deeper (L2)]]; the storage choices are the subject of [[Graph Representation]]. The rule of thumb: use a matrix when the graph is dense or small, or when the computation is linear algebra (walk counts, eigenvalues); use adjacency lists for traversals of sparse graphs, which cost $O(|V| + |E|)$ instead of $O(|V|^2)$.[^clrs20] A sparse matrix format such as **compressed sparse row** (CSR) stores only the non-zero entries: one array of column indices, row by row, and one array of row start positions. It is an adjacency list packed into two arrays, and it supports fast matrix-vector products.

For the hypothetical network of 20,000 proteins and 100,000 interactions of [[Graph]], a dense matrix needs 400 MB even with one byte per cell, and 3.2 GB in 64-bit floating point, while CSR needs under 1 MB (code below).

## Advanced (L3)

### Relabelling and the spectrum

Renumbering the vertices replaces $A$ by $PAP^{\mathsf T}$ for a permutation matrix $P$: the graph is the same, the matrix is not. Quantities that do not depend on the numbering (degrees as a multiset, triangle counts, eigenvalues) describe the graph; the visual pattern of a heatmap depends on the order chosen. For Hi-C, the genomic order of the bins is meaningful, which is why the contact matrix is displayed in that order.

A real symmetric matrix has real eigenvalues and an orthonormal basis of eigenvectors,[^strang] so an undirected graph has a real **spectrum** $\lambda_1 \ge \dots \ge \lambda_n$ ([[Eigenvalues and Eigenvectors]]). The largest one is squeezed between the mean and the maximum degree:

- $\lambda_1 = \max_{\mathbf{x} \ne 0} \frac{\mathbf{x}^{\mathsf T} A \mathbf{x}}{\mathbf{x}^{\mathsf T}\mathbf{x}}$ (Rayleigh quotient[^strang]); taking $\mathbf{x} = \mathbf{1}$ gives $\lambda_1 \ge \frac{2|E|}{n}$, the mean degree.
- If $A\mathbf{x} = \lambda \mathbf{x}$ and $|x_i|$ is the largest entry, then $|\lambda|\,|x_i| = \left|\sum_j A_{ij} x_j\right| \le \deg(v_i)\,|x_i|$, so every $|\lambda| \le \Delta$, the maximum degree.

For the toy network, $2 \le \lambda_1 = 2.541 \le 4$. Since $A^k = \sum_\ell \lambda_\ell^k \mathbf{u}_\ell \mathbf{u}_\ell^{\mathsf T}$, the number of long walks grows like $\lambda_1^k$, and the leading eigenvector measures how many walks pass through each vertex (eigenvector centrality, [[Network Centrality]]).

### What the spectrum does not tell

Isomorphic graphs have the same spectrum, but the converse fails: the star with 4 leaves and the 4-cycle plus an isolated vertex both have eigenvalues $-2, 0, 0, 0, 2$, although their degrees differ (Exercise 5). Spectra are graph summaries, not fingerprints. The spectrum of the Laplacian $L = D - A$ answers other questions, such as the number of [[Connected Component|connected components]] ([[Graph Laplacian]]).

## Mathematical representation

- $A \in \{0, 1\}^{n \times n}$, $A_{ij} = [(v_i, v_j) \in E]$. Undirected: $A = A^{\mathsf T}$; simple: $A_{ii} = 0$ ([[Symmetric Matrix]]).
- Degrees: $\deg^+(v_i) = \sum_j A_{ij}$, $\deg^-(v_j) = \sum_i A_{ij}$; undirected: $A\mathbf{1} = \mathbf{d}$.
- Walks: $(A^k)_{ij} = \sum_{t_1, \dots, t_{k-1}} A_{i t_1} A_{t_1 t_2} \cdots A_{t_{k-1} j}$, one term per sequence of intermediate vertices, equal to 1 exactly when that sequence is a walk.
- Closed walks: $\operatorname{tr}(A^k) = \sum_\ell \lambda_\ell^k$; $\operatorname{tr}(A^2) = 2|E|$ and $\operatorname{tr}(A^3) = 6t$ for a simple undirected graph with $t$ triangles.
- Reachability: $R = [(I + A)^{n-1} > 0]$, the reflexive transitive closure of the edge relation.
- Relabelling: $A' = PAP^{\mathsf T}$, with the same spectrum, since $P^{\mathsf T} = P^{-1}$.

## Computational representation

By hand with lists of lists first, then NumPy for matrix powers and eigenvalues and SciPy for a sparse format.

```python
import numpy as np
from scipy import sparse

EDGES = [("P1", "P2"), ("P1", "P3"), ("P1", "P4"), ("P1", "P5"),
         ("P2", "P3"), ("P4", "P6"), ("P5", "P6"), ("P6", "P7")]    # invented toy network (see Graph)
VERTICES = [f"P{i}" for i in range(1, 9)]
idx = {v: i for i, v in enumerate(VERTICES)}
n = len(VERTICES)

# by hand: list of lists
A = [[0] * n for _ in range(n)]
for u, v in EDGES:
    A[idx[u]][idx[v]] = A[idx[v]][idx[u]] = 1

def matmul(X, Y):
    """Product of two square matrices given as lists of lists (cubic time)."""
    m = len(X)
    return [[sum(X[i][t] * Y[t][j] for t in range(m)) for j in range(m)] for i in range(m)]

A2 = matmul(A, A)
A3 = matmul(A2, A)
print("diag A^2 = degrees:", [A2[i][i] for i in range(n)])
print("common partners P4,P5:", A2[idx["P4"]][idx["P5"]], " P2,P3:", A2[idx["P2"]][idx["P3"]])
print("walks of length 3 P2->P6:", A3[idx["P2"]][idx["P6"]], " closed walks at P1:", A3[0][0])
print("triangles:", sum(A3[i][i] for i in range(n)) // 6)

# the same with NumPy
M = np.array(A)
print((M == M.T).all(), M.sum(axis=1).tolist())
print(np.array_equal(np.linalg.matrix_power(M, 3), np.array(A3)))

# reachability in the directed toy network of Directed Graph
V = ["S", "A", "B", "C", "D", "E", "g1", "g2", "g3"]
REG = [("S", "A"), ("A", "B"), ("B", "C"), ("C", "A"), ("B", "D"), ("D", "E"), ("E", "D"),
       ("C", "g1"), ("C", "g2"), ("D", "g2"), ("E", "g3")]
D = np.zeros((len(V), len(V)), dtype=int)
for u, v in REG:
    D[V.index(u), V.index(v)] = 1
print("out-degrees", D.sum(axis=1).tolist(), "in-degrees", D.sum(axis=0).tolist())
reach = np.linalg.matrix_power(np.eye(len(V), dtype=int) + D, len(V) - 1) > 0
print("D reaches:", [V[j] for j in range(len(V)) if reach[V.index("D"), j]])
print("symmetric?", (D == D.T).all())

# compressed sparse row by hand: row pointers + column indices
indptr, indices = [0], []
for i in range(n):
    nbrs = [j for j in range(n) if A[i][j]]
    indices += nbrs
    indptr.append(len(indices))
print("indptr ", indptr)
print("indices", indices)
S = sparse.csr_matrix(M)
print(S.indptr.tolist() == indptr, S.indices.tolist() == indices, S.nnz)

# memory: 20,000 proteins, 100,000 interactions (hypothetical, as in Graph)
N, E = 20_000, 100_000
print("dense int8 MB:", N * N / 1e6, " dense float64 GB:", N * N * 8 / 1e9,
      " CSR (int32 indices, no values) MB:", (2 * E * 4 + (N + 1) * 4) / 1e6)

# spectrum
lam = np.linalg.eigvalsh(M.astype(float))
print("largest eigenvalue", round(lam[-1], 3), "mean degree", 2 * len(EDGES) / n, "max degree", M.sum(axis=1).max())
print("eigenvalues", np.round(lam, 3).tolist())
```

```text
diag A^2 = degrees: [4, 2, 2, 2, 2, 3, 1, 0]
common partners P4,P5: 2  P2,P3: 1
walks of length 3 P2->P6: 2  closed walks at P1: 2
triangles: 1
True [4, 2, 2, 2, 2, 3, 1, 0]
True
out-degrees [1, 1, 2, 3, 2, 2, 0, 0, 0] in-degrees [0, 2, 1, 1, 2, 1, 1, 2, 1]
D reaches: ['D', 'E', 'g2', 'g3']
symmetric? False
indptr  [0, 4, 6, 8, 10, 12, 15, 16, 16]
indices [1, 2, 3, 4, 0, 2, 0, 1, 0, 5, 0, 5, 3, 4, 6, 5]
True True 16
dense int8 MB: 400.0  dense float64 GB: 3.2  CSR (int32 indices, no values) MB: 0.880004
largest eigenvalue 2.541 mean degree 2.0 max degree 4
eigenvalues [-2.281, -1.0, -1.0, 0.0, 0.0, 0.228, 1.512, 2.541]
```

Reading the output: the two walks of length 3 from P2 to P6 go through P1 and then P4 or P5; the two closed walks of length 3 at P1 are the triangle in both directions. The matrix reachability of D agrees with the traversal in [[Directed Graph]]. In CSR, row $i$ of the matrix is `indices[indptr[i]:indptr[i+1]]`: row 0 (P1) holds columns 1 to 4, and the last row (P8) is empty because P8 has no partner.

## Worked example

> [!example] Shared partners in the toy interaction network
> 1. **Row of P4** in $A$: ones in the columns of P1 and P6. **Row of P5**: ones at P1 and P6.
> 2. $(A^2)_{P4,P5} = \sum_t A_{P4,t} A_{t,P5}$: the terms for $t = $ P1 and $t = $ P6 are $1 \times 1$, all others 0. Result 2: P4 and P5 share two partners, so they could be compared as functionally related proteins with the same neighbourhood.
> 3. $(A^2)_{P1,P1} = 4 = \deg(P1)$: walk to any of the four partners and back.
> 4. $(A^3)_{P1,P1} = 2$: the triangle P1, P2, P3 traversed in both directions. Summing the diagonal of $A^3$ gives 6, one triangle counted from each of its 3 vertices in 2 directions.
> 5. $(A^3)_{P2,P6} = 2$: the walks P2-P1-P4-P6 and P2-P1-P5-P6. The distance from P2 to P6 is 3, the first power with a non-zero entry.

## Common misconceptions

> [!warning] "A zero in $A^k$ means the two vertices are not connected"
> It means no walk of length **exactly** $k$. In the toy network $(A^2)_{P2,P6} = 0$ although $(A^3)_{P2,P6} = 2$; and in a bipartite graph, all odd powers have zeros on the diagonal although every vertex lies on even closed walks ([[Bipartite Graph]]). Reachability needs the sum of powers, or $(I + A)^{n-1}$.

> [!warning] "A correlation matrix is an adjacency matrix"
> A correlation matrix is dense, has ones on its diagonal and signed values: as a graph it is complete. It becomes a network only after a decision (a threshold, a significance test, a soft power), and the network's properties depend on that decision.

> [!warning] "The pattern in a network heatmap is a property of the network"
> Any relabelling $PAP^{\mathsf T}$ shuffles rows and columns: blocks appear or vanish with the ordering. Only order-invariant quantities, or an order that is itself data (genomic position in Hi-C), can be interpreted.

> [!warning] "The matrix is the natural format for every network"
> For a genome-scale sparse network, a dense matrix wastes memory (400 MB to 3.2 GB above) and makes neighbour scans cost $O(n)$. Use lists or sparse formats, and dense matrices for small graphs or dense data.

## Exercises

> [!question] Exercise 1 (L2)
> Write the adjacency matrix of the directed graph with edges 1→2, 2→3, 3→1, 3→4. Check row sums against out-degrees and column sums against in-degrees, and say why it is not symmetric.

> [!success]- Solution
> Rows: (0 1 0 0), (0 0 1 0), (1 0 0 1), (0 0 0 0). Row sums 1, 1, 2, 0 are the out-degrees (vertex 4 is a sink); column sums 1, 1, 1, 1 are the in-degrees. $A_{34} = 1$ but $A_{43} = 0$: the edge 3→4 has no reverse. Both sums total 4, the number of edges.

> [!question] Exercise 2 (L2)
> In an undirected interaction network, $(A^2)_{ij} = 0$ for two proteins $i \ne j$ that are adjacent. What does this say? What would $(A^2)_{ij} = 5$ say?

> [!success]- Solution
> $(A^2)_{ij}$ counts common neighbours, so 0 means the interaction $i$-$j$ is not part of any triangle: it is a "bridge" between the two neighbourhoods. A value of 5 means five shared partners, a strong signal that the two proteins sit in the same dense module, whether or not they interact directly. Compare it with the degrees: 5 shared partners mean more for two proteins of degree 6 than for two hubs of degree 200.

> [!question] Exercise 3 (L3)
> Prove that $\operatorname{tr}(A^3) = 6t$ for a simple undirected graph with $t$ triangles.

> [!success]- Solution
> $\operatorname{tr}(A^3) = \sum_i (A^3)_{ii}$ counts closed walks of length 3. Such a walk $v_i, v_a, v_b, v_i$ has $a \ne i$, $b \ne a$, $b \ne i$ (no loops in a simple graph), so its three vertices are distinct and pairwise adjacent: a triangle. Conversely, each triangle gives 6 closed walks: 3 choices of starting vertex times 2 directions. Hence $\operatorname{tr}(A^3) = 6t$.

> [!question] Exercise 4 (L3, Python)
> Count the triangles of the toy network by enumeration of vertex triples and compare with $\operatorname{tr}(A^3)/6$. Then compute $\operatorname{tr}(A^k)$ for $k = 1, \dots, 5$ and decide from these numbers whether the network is bipartite.

> [!success]- Solution
> ```python
> from itertools import combinations
> adj = {v: set() for v in VERTICES}
> for u, v in EDGES:
>     adj[u].add(v); adj[v].add(u)
> print("triangles by enumeration:", [t for t in combinations(VERTICES, 3)
>       if t[1] in adj[t[0]] and t[2] in adj[t[0]] and t[2] in adj[t[1]]])
> print("trace A^k, k=1..5:", [int(np.trace(np.linalg.matrix_power(M, k))) for k in range(1, 6)])
> ```
> Output: `triangles by enumeration: [('P1', 'P2', 'P3')]` and `trace A^k, k=1..5: [0, 16, 6, 76, 50]`. One triangle, and $6/6 = 1$. A graph is bipartite exactly when it has no closed walk of odd length, that is when $\operatorname{tr}(A^k) = 0$ for every odd $k$; here $\operatorname{tr}(A^3) = 6$ and $\operatorname{tr}(A^5) = 50$, so it is not. Enumeration costs $\binom{n}{3}$ triples; matrix multiplication costs $O(n^3)$ by the schoolbook method but runs in optimized libraries.

> [!question] Exercise 5 (L3, Python)
> Compute the spectra of the star $K_{1,4}$ and of the 4-cycle plus an isolated vertex. Then relabel the toy network with a random permutation matrix and compare spectra and matrices. Conclude.

> [!success]- Solution
> ```python
> star = np.zeros((5, 5)); star[0, 1:] = star[1:, 0] = 1                  # K_{1,4}
> c4k1 = np.zeros((5, 5))
> for i in range(4):
>     c4k1[i, (i + 1) % 4] = c4k1[(i + 1) % 4, i] = 1                     # C_4 plus isolated vertex
> print(np.round(np.linalg.eigvalsh(star), 6).tolist(), np.round(np.linalg.eigvalsh(c4k1), 6).tolist())
> print(sorted(star.sum(axis=1).tolist()), sorted(c4k1.sum(axis=1).tolist()))
> rng = np.random.default_rng(0)
> perm = rng.permutation(n)
> Pm = np.eye(n)[perm]
> B = Pm @ M @ Pm.T
> print(np.allclose(np.linalg.eigvalsh(B), lam), np.array_equal(B, M))
> ```
> Output: `[-2.0, 0.0, 0.0, 0.0, 2.0] [-2.0, -0.0, 0.0, 0.0, 2.0]`, then `[1.0, 1.0, 1.0, 1.0, 4.0] [0.0, 2.0, 2.0, 2.0, 2.0]`, then `True False`. The two graphs share a spectrum but not their degrees, so they are not isomorphic: equal spectra do not imply the same graph. The relabelled toy matrix differs entry by entry but has the same eigenvalues, as $PAP^{\mathsf T} = PAP^{-1}$ is a similar matrix.

## Mastery checklist

- [ ] 1 Recognized: I can build the adjacency matrix of a small undirected, directed or weighted graph and read degrees from it.
- [ ] 2 Understood: I can prove that $A^k$ counts walks and interpret $A^2$, $\operatorname{tr}(A^2)$ and $\operatorname{tr}(A^3)$ on a network.
- [ ] 3 Practiced: I can compute walk counts, triangles and reachability with matrix powers in Python, and convert between lists, dense matrices and CSR.
- [ ] 4 Applied: I loaded a real network or contact matrix, chose dense or sparse storage with a memory estimate, and computed common-neighbour or walk-based statistics.
- [ ] 5 Explained: I can teach the spectral bounds, why relabelling preserves the spectrum but cospectral graphs exist, and when weighted matrix products mean something.

## References

[^lehman]: [[Mathematics for Computer Science (Lehman)]], 2017 revision, graphs part: adjacency matrices and counting walks with matrix powers.
[^clrs20]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), ch. 20 "Elementary Graph Algorithms" (adjacency-matrix and adjacency-list representations of directed, undirected and weighted graphs, and their costs).
[^strang]: [[Introduction to Linear Algebra (Strang)]], eigenvalues of symmetric matrices (real eigenvalues, orthogonal eigenvectors, the Rayleigh quotient).
[^hic]: [[Lieberman-Aiden 2009 - Comprehensive Mapping of Long-Range Interactions Reveals Folding Principles of the Human Genome]], *Science* 326:289-293.
[^stuart]: [[Stuart 2003 - A Gene-Coexpression Network]], *Science* 302:249.
