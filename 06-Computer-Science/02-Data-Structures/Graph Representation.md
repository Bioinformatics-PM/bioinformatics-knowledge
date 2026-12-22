---
aliases:
  - Graph Data Structure
  - Adjacency List
  - Compressed Sparse Row
  - CSR
  - Edge List
  - Représentation des graphes
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Graph]]"
  - "[[Directed Graph]]"
  - "[[Adjacency Matrix]]"
  - "[[Array]]"
  - "[[Hash Table]]"
  - "[[Big O Notation]]"
related:
  - "[[Graph Traversal]]"
  - "[[Sparse Matrix]]"
  - "[[De Bruijn Graph]]"
  - "[[Eulerian Path]]"
  - "[[Genome Assembly]]"
  - "[[Connected Component]]"
  - "[[Disjoint-Set Data Structure]]"
  - "[[Biological Network]]"
  - "[[Single-Cell Clustering]]"
  - "[[Sorting]]"
projects: []
sources:
  - "[[Introduction to Algorithms (Cormen)]]"
  - "[[Iterative Methods for Sparse Linear Systems (Saad)]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Pevzner 2001 - An Eulerian Path Approach to DNA Fragment Assembly]]"
  - "[[Harris 2020 - Array Programming with NumPy]]"
---

# Graph Representation

> [!abstract]
> A graph representation is the data structure that holds a graph's vertices and edges in memory: an edge list, adjacency lists, an adjacency matrix or compressed sparse rows (CSR) each make different operations fast, and for sparse biological graphs with millions of vertices, the two integer arrays of CSR are often the only layout that fits.

## Definition

A **graph representation** stores a graph $G = (V, E)$, with $n = |V|$ vertices and $m = |E|$ edges, so that the operations an algorithm needs are fast: list the neighbours of a vertex, test whether an edge exists, read its weight, add or remove edges. Four layouts cover almost every use:

- **edge list**: the $m$ pairs $(u, v)$ in an array or a file, usually the input format;
- **adjacency lists**: for each vertex, the sequence of its (out-)neighbours, in $\Theta(n + m)$ memory, preferred for sparse graphs;[^clrs20]
- **adjacency matrix**: an $n \times n$ array with $a_{uv} = 1$, or the weight, when $(u, v) \in E$, in $\Theta(n^2)$ memory, preferred for dense graphs or when an edge must be tested in constant time;[^clrs20]
- **compressed sparse row (CSR)**: the adjacency lists concatenated in vertex order into one array `indices` of length $m$, plus an array `indptr` of length $n + 1$ such that the neighbours of $u$ are `indices[indptr[u]:indptr[u + 1]]`. It is the CSR storage of a sparse matrix applied to the adjacency matrix, with an optional third array for the weights.[^saad]

The mathematical objects are in [[Graph]], [[Directed Graph]] and [[Adjacency Matrix]]; this note is about choosing, building and measuring the layout.

## Why it matters

- **Assembly graphs are huge and sparse.** A de Bruijn graph has one vertex per distinct $(k-1)$-mer and one edge per $k$-mer occurrence, and assembly searches it for an Eulerian path ([[De Bruijn Graph]], [[Genome Assembly]]).[^compeau-asm][^pevzner] A genome of $10^8$ bases gives up to about $10^8$ vertices, each with at most 4 successors (one per next base): a matrix is out of the question, and Python lists of lists already cost several GB (measured below).
- **Networks and neighbour graphs.** Interaction, co-expression and $k$-nearest-neighbour graphs of single cells ([[Biological Network]], [[Single-Cell Clustering]]) have $m$ proportional to $n$: a $k$-NN graph has exactly $kn$ directed edges.
- **Complexity depends on the layout.** BFS and DFS cost $\Theta(n + m)$ on adjacency lists but $\Theta(n^2)$ on a matrix ([[Graph Traversal]]).[^clrs20] A sparse matrix-vector product, the step behind diffusion scores and spectral methods ([[Graph Laplacian]], [[Network Centrality]]), costs $O(n + m)$ on CSR.
- **Memory decides feasibility.** On the same random graph, a dict of sets costs about 144 bytes per edge, a list of lists 52, CSR with 32-bit integers under 5 (Computational representation).

## Core (L2)

![[graph-representation-de-bruijn-csr.svg]]

### Operations and their cost

| Operation | Edge list | List of lists | Dict of sets | Adjacency matrix | CSR, sorted rows |
|---|---|---|---|---|---|
| memory | $\Theta(m)$ | $\Theta(n + m)$ | $\Theta(n + m)$, large constant | $\Theta(n^2)$ | $\Theta(n + m)$, smallest constant |
| neighbours of $u$ | $O(m)$ | $O(\deg u)$ | $O(\deg u)$ | $O(n)$ | $O(\deg u)$, contiguous |
| is $(u, v)$ an edge? | $O(m)$ | $O(\deg u)$ | $O(1)$ expected | $O(1)$ | $O(\log \deg u)$ |
| out-degree | $O(m)$ | $O(1)$ | $O(1)$ | $O(n)$ | $O(1)$: `indptr[u+1] - indptr[u]` |
| insert / delete an edge | $O(1)$ / $O(m)$ | $O(1)$ / $O(\deg u)$ | $O(1)$ expected | $O(1)$ | $O(n + m)$: rebuild |
| parallel edges | kept | kept | merged | as counts | kept, or as weights |

The list and matrix columns are the classic analysis;[^clrs20] the others follow from the layouts, with the set operations of a [[Hash Table]]. The rule that falls out: **mutable** graphs want hash-based adjacency, **static** graphs want CSR, **dense or small** graphs and linear algebra want the matrix.

### Undirected, directed, weighted, multigraphs

- **Undirected**: each edge is stored in the rows of both endpoints, so the lists hold $2m$ entries (the handshake lemma, [[Graph]]).
- **Directed**: rows hold out-neighbours. Code that walks edges backwards (in-degrees, reverse reachability, [[Directed Graph|strongly connected components]]) also needs the **transpose**, the CSR of the reversed edges (Exercise 3); on the matrix side it is the column-wise layout, compressed sparse column (CSC).[^saad]
- **Weighted**: a `weights` array aligned with `indices`: slot $i$ is the edge to `indices[i]` with weight `weights[i]`.[^saad]
- **Multigraphs**: a de Bruijn graph keeps one edge per $k$-mer occurrence,[^compeau-asm] so `GA → AT` appears twice in the figure. Lists and CSR keep both copies; a dict of sets silently merges them and loses the multiplicity that tells an assembler how many times to traverse the edge.

### Vertex identifiers

Arrays need vertices numbered $0, \dots, n - 1$, but real vertices are names: protein accessions, $k$-mer strings, cell barcodes. Map each name to an integer once with a dict, keep the reverse table for output, and use integers everywhere else. The ids then index every per-vertex array (degrees, distances, component labels), which NumPy stores as fixed-size elements in one buffer.[^harris]

### Building CSR from an edge list

A counting sort by source vertex ([[Sorting]]): count out-degrees into `indptr[u + 1]`, take prefix sums so that `indptr[u]` is where row $u$ starts, then drop each edge into the next free slot of its row. Two passes over the edges and one over the vertices: $O(n + m)$, no comparisons. Sorting each row afterwards, $O(m \log d_{\max})$, enables an edge test by [[Binary Search]].

### Choosing by density

For a directed graph without self-loops, the **density** is $d = m / (n(n-1))$. A bit matrix takes $n^2 / 8$ bytes; CSR with 4-byte integers takes $4(n + 1) + 4m$ bytes. They break even at $m^* \approx n^2 / 32$, a density of about $1/32 \approx 3\%$ whatever $n$ (Mathematical representation). Biological graphs are far below it: a 15-NN graph on $10^6$ cells has $d \approx 1.5 \times 10^{-5}$ (Exercise 1).

```mermaid
flowchart TD
    A[Graph to store] --> B{Edges inserted or deleted<br/>while the algorithm runs?}
    B -- yes --> C[dict of sets or list of lists<br/>convert to CSR once frozen]
    B -- no --> D{Density above about 3 percent<br/>or only a few thousand vertices?}
    D -- yes --> E[adjacency matrix<br/>bits, bytes or floats]
    D -- no --> F{Neighbours computable<br/>from the vertex itself?}
    F -- yes --> G[implicit graph<br/>store only the vertex or k-mer set]
    F -- no --> H[CSR arrays<br/>plus the transpose if needed]
```

## Advanced (L3)

- **Locality.** A CSR row is a contiguous slice, and a BFS streams through `indices`; a list of Python lists follows one pointer per row and one per integer object (8-byte pointer plus 28-byte `int`, output below). Fewer bytes per edge means fewer bytes moved through the [[Memory Hierarchy]] per traversal.
- **Implicit graphs.** The successors of a $(k-1)$-mer $x$ in a de Bruijn graph are the strings $x_2 \dots x_{k-1} b$, $b \in \{A, C, G, T\}$, whose $k$-mer $xb$ was observed: storing the $k$-mer set is enough, and each neighbour query costs at most 4 lookups (Exercise 4).[^compeau-asm] Stage 3 structures shrink that set further ([[Bloom Filter]], [[Succinct Data Structure]]).
- **Both strands.** A read and its [[Reverse Complement]] describe the same DNA. An assembly graph either stores both orientations, doubling $n$ and $m$, or stores one canonical vertex per pair and derives the other strand's edges on the fly, trading memory for code complexity.
- **Static versus dynamic.** CSR cannot insert in place. Buffer insertions in an edge list or a dict and rebuild in batches, $O(n + m)$ each, or keep the frozen bulk in CSR and a small hash-based delta consulted at query time.
- **One structure, two uses.** With weights, CSR *is* the sparse matrix: the same arrays feed graph algorithms and sparse linear algebra, $y = Ax$ in one pass ([[Sparse Matrix]]).[^saad] SciPy's `csgraph` runs components and traversals directly on a `csr_matrix` (below).
- **Integer width.** Signed 32-bit integers stop at $2^{31} - 1 \approx 2.1 \times 10^9$. A graph with more edges needs a 64-bit `indptr` (positions in `indices`), while `indices` (vertex ids) can stay 32-bit as long as $n < 2^{31}$.

## Mathematical representation

- $V = \{0, \dots, n - 1\}$; $E$ a multiset of pairs for multigraphs; $N^+(u)$ the multiset of out-neighbours of $u$, $\deg^+(u) = |N^+(u)|$, $\deg^-(v)$ the in-degree.
- **CSR**: arrays $P \in \mathbb{N}^{n+1}$ and $J \in V^m$ with $P_0 = 0$, $P_{u+1} = P_u + \deg^+(u)$, hence $P_n = m$, and $\{J_i : P_u \le i < P_{u+1}\} = N^+(u)$ as multisets. Weights: $W \in \mathbb{R}^m$, $W_i$ the weight of edge $(u, J_i)$.
- **Product**: $(Ax)_u = \sum_{i = P_u}^{P_{u+1} - 1} W_i \, x_{J_i}$, $O(n + m)$ operations in total.
- **Memory** in bits: matrix $b_c n^2$ ($b_c$ bits per cell); CSR $b_p (n + 1) + b_j m$, plus $b_w m$ for weights. Break-even: $m^* = (b_c n^2 - b_p (n + 1)) / b_j$; with $b_c = 1$ and $b_p = b_j = 32$, $m^* \approx n^2 / 32$.
- **Transpose**: $J^\top$ lists, for each $v$, the sources $u$ with $v \in N^+(u)$; $\sum_v \deg^-(v) = \sum_u \deg^+(u) = m$.

## Computational representation

By hand first: names to ids, CSR by counting sort, edge test by binary search, BFS on the arrays; then the same graph in SciPy.

```python
from bisect import bisect_left
from collections import deque

def de_bruijn_edges(seq, k):
    """One edge prefix -> suffix per k-mer occurrence: a multigraph."""
    return [(seq[i:i + k - 1], seq[i + 1:i + k]) for i in range(len(seq) - k + 1)]

def to_ids(edges):
    """Map vertex names to dense integers 0..n-1, in order of first appearance."""
    ids = {}
    for u, v in edges:
        for x in (u, v):
            ids.setdefault(x, len(ids))
    return ids, [(ids[u], ids[v]) for u, v in edges]

def csr_from_edges(n, edges):
    """Counting sort by source, O(n + m): row u is indices[indptr[u]:indptr[u + 1]]."""
    indptr = [0] * (n + 1)
    for u, _ in edges:
        indptr[u + 1] += 1                      # out-degree of u, shifted by one
    for u in range(n):
        indptr[u + 1] += indptr[u]              # prefix sums: start of each row
    fill, indices = indptr[:-1], [0] * len(edges)   # fill[u]: next free slot of row u (a copy)
    for u, v in edges:
        indices[fill[u]] = v
        fill[u] += 1
    for u in range(n):                          # sorted rows allow a binary-search edge test
        indices[indptr[u]:indptr[u + 1]] = sorted(indices[indptr[u]:indptr[u + 1]])
    return indptr, indices

def has_edge(indptr, indices, u, v):
    i = bisect_left(indices, v, indptr[u], indptr[u + 1])   # O(log deg u)
    return i < indptr[u + 1] and indices[i] == v

def bfs(indptr, indices, s):
    dist, queue = {s: 0}, deque([s])
    while queue:
        u = queue.popleft()
        for v in indices[indptr[u]:indptr[u + 1]]:
            if v not in dist:
                dist[v] = dist[u] + 1
                queue.append(v)
    return dist

seq = "GATTACAGATTC"                            # toy sequence (invented)
ids, edges = to_ids(de_bruijn_edges(seq, 3))
name = {i: x for x, i in ids.items()}
indptr, indices = csr_from_edges(len(ids), edges)
print(ids)
print("indptr ", indptr)
print("indices", indices)
print([name[v] for v in indices[indptr[2]:indptr[3]]], has_edge(indptr, indices, 2, 7), has_edge(indptr, indices, 7, 2))
print({name[v]: d for v, d in bfs(indptr, indices, ids["GA"]).items()})

import numpy as np
from scipy import sparse
from scipy.sparse.csgraph import connected_components
src, dst = np.array(edges).T
S = sparse.csr_matrix((np.ones(len(edges), dtype=np.int32), (src, dst)), shape=(len(ids), len(ids)))
print(S.indptr.tolist(), S.indices.tolist(), S.data.tolist())
print(connected_components(S, directed=True, connection="weak")[0],
      connected_components(S, directed=True, connection="strong")[0])
```

```text
{'GA': 0, 'AT': 1, 'TT': 2, 'TA': 3, 'AC': 4, 'CA': 5, 'AG': 6, 'TC': 7}
indptr  [0, 2, 4, 6, 7, 8, 9, 10, 10]
indices [1, 1, 2, 2, 3, 7, 4, 5, 6, 0]
['TA', 'TC'] True False
{'GA': 0, 'AT': 1, 'TT': 2, 'TA': 3, 'TC': 3, 'AC': 4, 'CA': 5, 'AG': 6}
[0, 1, 2, 4, 5, 6, 7, 8, 8] [1, 2, 3, 7, 4, 5, 6, 0] [2, 2, 1, 1, 1, 1, 1, 1]
1 2
```

The parallel edges `GA → AT` and `AT → TT` occupy two slots each in our `indices`. SciPy, built from (row, column) pairs, **sums duplicates**: 8 stored entries, the first two of value 2, a correct weighted view but not one entry per edge. The graph is weakly connected (1 component) with 2 strongly connected components: the 7-vertex cycle and TC.

Memory at scale, on a random graph with fresh integers, as when parsing an edge file (CPython 3.13, NumPy 2.5):

```python
import random, sys, tracemalloc
import numpy as np

N, M = 200_000, 1_000_000                       # random sparse toy graph (invented)
def edge_stream(seed=1):
    """Fresh (u, v) integers, as when parsing an edge file."""
    rng = random.Random(seed)
    for _ in range(M):
        yield rng.randrange(N), rng.randrange(N)

def list_of_lists():
    adj = [[] for _ in range(N)]
    for u, v in edge_stream():
        adj[u].append(v)
    return adj

def dict_of_sets():
    adj = {}
    for u, v in edge_stream():
        adj.setdefault(u, set()).add(v)
    return adj

def csr_int32():
    a = np.fromiter((x for e in edge_stream() for x in e), dtype=np.int32, count=2 * M).reshape(M, 2)
    ptr = np.zeros(N + 1, dtype=np.int32)
    np.cumsum(np.bincount(a[:, 0], minlength=N), out=ptr[1:])
    ind = a[np.argsort(a[:, 0], kind="stable"), 1]
    return ptr, ind

for label, build in [("list of lists", list_of_lists), ("dict of sets", dict_of_sets), ("CSR int32", csr_int32)]:
    tracemalloc.start()
    g = build()
    size = tracemalloc.get_traced_memory()[0]
    tracemalloc.stop()
    if label == "CSR int32":
        size = g[0].nbytes + g[1].nbytes      # the two arrays that are kept
    print(f"{label:13} {size / 1e6:6.1f} MB {size / M:6.1f} bytes/edge  -> {size / M * 5e7 / 1e9:5.1f} GB for 5e7 edges")
adj, (ptr, ind) = list_of_lists(), csr_int32()
print(all(sorted(adj[u]) == sorted(ind[ptr[u]:ptr[u + 1]].tolist()) for u in range(N)))
print(sys.getsizeof(123_456), sys.getsizeof([]))
```

```text
list of lists   51.6 MB   51.6 bytes/edge  ->   2.6 GB for 5e7 edges
dict of sets   144.2 MB  144.2 bytes/edge  ->   7.2 GB for 5e7 edges
CSR int32        4.8 MB    4.8 bytes/edge  ->   0.2 GB for 5e7 edges
True
28 56
```

CSR's 4.8 bytes per edge are 4 for `indices` and 0.8 for `indptr` at this average degree of 5. A list of lists pays an 8-byte slot plus a 28-byte `int` per entry and a 56-byte header per vertex; a dict of sets adds hash-table slack. Scaled to $10^7$ vertices and $5 \times 10^7$ edges (the same average degree), the three layouts need about 7.2 GB, 2.6 GB and 0.24 GB.

## Worked example

> [!example] Building and querying the CSR of the figure by hand
> Toy sequence `GATTACAGATTC`, $k = 3$: the ten 3-mers GAT, ATT, TTA, TAC, ACA, CAG, AGA, GAT, ATT, TTC give ten edges prefix → suffix.
> 1. **Ids**, in order of first appearance: GA 0, AT 1, TT 2, TA 3, AC 4, CA 5, AG 6, TC 7.
> 2. **Out-degrees**: 2, 2, 2, 1, 1, 1, 1, 0. **Prefix sums** after a leading 0: `indptr = [0, 2, 4, 6, 7, 8, 9, 10, 10]`; the last entry is $m = 10$.
> 3. **Fill**: the two GA → AT edges take slots 0 and 1, TT → TA slot 4, TT → TC slot 5, and so on: `indices = [1, 1, 2, 2, 3, 7, 4, 5, 6, 0]`.
> 4. **Query** "successors of TT": `indices[4:6] = [3, 7]`, that is TA and TC. "Is TC → TT an edge?": row 7 is `indices[10:10]`, empty: no.
> 5. **Read the biology**: out-degree minus in-degree is $+1$ at GA, $-1$ at TC and 0 elsewhere (Exercise 3), so an Eulerian path runs from GA to TC; it must take TT → TA before TT → TC and spells `GATTACAGATTC` back ([[Eulerian Path]]).[^compeau-asm] The cycle through GA exists because GA, AT and TT occur twice, in the repeat GATT.

## Common misconceptions

> [!warning] "Adjacency lists are linked lists"
> Textbooks draw them as linked lists,[^clrs20] but any per-vertex sequence works, and fast code uses contiguous arrays: Python lists or CSR rows ([[Linked List]], [[Array]]).

> [!warning] "A dict of sets is the sparse representation"
> It is $\Theta(n + m)$, but at about 144 bytes per edge it is 30 times larger than CSR, and it drops parallel edges.

> [!warning] "An undirected graph with $m$ edges stores $m$ neighbours"
> It stores $2m$, one per endpoint. Inserting only $(u, v)$ makes reachability depend on the order of the columns in the input file.

> [!warning] "A SciPy sparse matrix keeps every edge"
> Built from (row, column) pairs, it sums duplicates: two parallel edges become one entry of value 2 (output above). Count `nnz` after construction, not before.

## Exercises

> [!question] Exercise 1 (L2)
> A $k$-NN graph links each of $n = 10^6$ cells to its $k = 15$ nearest neighbours, with a float32 distance per edge. Give its density, its CSR memory (int32 `indptr` and `indices`, float32 weights), the memory of a bit matrix, and of a list of lists at the measured 52 bytes per edge (no weights).

> [!success]- Solution
> $m = kn = 1.5 \times 10^7$, $d = m / (n(n-1)) \approx 1.5 \times 10^{-5}$. CSR: `indptr` $4 \times (10^6 + 1) \approx 4$ MB, `indices` 60 MB, weights 60 MB: about 124 MB. Bit matrix: $10^{12} / 8$ bytes $= 125$ GB, without even holding the distances. List of lists: $1.5 \times 10^7 \times 52 \approx 780$ MB. The density is more than three orders of magnitude below the 3 % break-even.

> [!question] Exercise 2 (L2)
> Write the CSR of the undirected graph with edges $\{0,1\}, \{0,2\}, \{1,2\}, \{2,3\}$. How many entries does `indices` hold? Read the degree of vertex 2 and test the edge $(3, 1)$ from the arrays.

> [!success]- Solution
> Rows: 0: [1, 2]; 1: [0, 2]; 2: [0, 1, 3]; 3: [2]. `indptr = [0, 2, 4, 7, 8]`, `indices = [1, 2, 0, 2, 0, 1, 3, 2]`: $8 = 2m$ entries. $\deg 2 = 7 - 4 = 3$. Row 3 is `indices[7:8] = [2]`, which does not contain 1: no edge.

> [!question] Exercise 3 (L3, Python)
> Reusing `csr_from_edges`, `seq`, `ids`, `name`, `indptr` and `indices` from the first snippet of the Computational representation, write `transpose(n, indptr, indices)` in $O(n + m)$. List the in-neighbours of GA and the vertices whose out-degree and in-degree differ.

> [!success]- Solution
> ```python
> def transpose(n, indptr, indices):
>     """CSR of the reversed graph (in-neighbours), by the same counting sort: O(n + m)."""
>     edges = [(indices[i], u) for u in range(n) for i in range(indptr[u], indptr[u + 1])]
>     return csr_from_edges(n, edges)
>
> n = len(ids)
> tptr, tind = transpose(n, indptr, indices)
> out_deg = [indptr[u + 1] - indptr[u] for u in range(n)]
> in_deg = [tptr[u + 1] - tptr[u] for u in range(n)]
> print("in-neighbours of GA:", [name[v] for v in tind[tptr[0]:tptr[1]]])
> print({name[u]: out_deg[u] - in_deg[u] for u in range(n) if out_deg[u] != in_deg[u]}, sum(in_deg) == len(indices))
> # in-neighbours of GA: ['AG']
> # {'GA': 1, 'TC': -1} True
> ```
> Every edge is visited once to reverse it and once to place it. The imbalance +1 at GA and −1 at TC, with every other vertex balanced, is the condition for an Eulerian path from GA to TC.[^compeau-asm]

> [!question] Exercise 4 (L3, Python)
> Store only the set of 3-mers of `GATTACAGATTC` and compute the successors of a 2-mer on demand. Check them against the explicit CSR. What does the implicit graph forget, and what does a neighbour query cost?

> [!success]- Solution
> ```python
> def implicit_successors(node, kmers):
>     """Out-neighbours of a (k-1)-mer, computed from the set of k-mers: nothing else is stored."""
>     return [node[1:] + b for b in "ACGT" if node + b in kmers]
>
> kmers = {seq[i:i + 3] for i in range(len(seq) - 2)}
> explicit = {name[u]: sorted({name[v] for v in indices[indptr[u]:indptr[u + 1]]}) for u in range(len(ids))}
> print(len(kmers), all(implicit_successors(x, kmers) == explicit[x] for x in explicit))
> print(implicit_successors("TT", kmers), implicit_successors("TC", kmers))
> # 8 True
> # ['TA', 'TC'] []
> ```
> The 8 distinct 3-mers give the same successor sets, but the multiplicities (GAT and ATT occur twice) are lost unless a count is stored with each $k$-mer. A query costs 4 hash lookups of a $k$-mer, $O(k)$ each, and no edge array exists at all: memory is the $k$-mer set alone.

## Mastery checklist

- [ ] 1 Recognized: I can name edge list, adjacency lists, adjacency matrix and CSR, and state the memory of each.
- [ ] 2 Understood: I can fill in the operation-cost table, derive the 3 % density break-even, and explain why undirected graphs store $2m$ entries and why multigraphs break sets.
- [ ] 3 Practiced: I can build CSR from an edge list by counting sort, build its transpose, run BFS on the arrays, and test them against a dict-based version.
- [ ] 4 Applied: I loaded a real network or $k$-mer graph with millions of edges into CSR, measured its memory, and computed its components with SciPy.
- [ ] 5 Explained: I can teach when to choose hash-based, matrix, CSR or implicit graphs, including the strand, multiplicity and integer-width pitfalls.

## References

[^clrs20]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), ch. 20 "Elementary Graph Algorithms": adjacency-list and adjacency-matrix representations, $\Theta(V + E)$ versus $\Theta(V^2)$ memory, lists for sparse graphs and matrices for dense graphs or fast edge tests, weighted graphs.
[^saad]: [[Iterative Methods for Sparse Linear Systems (Saad)]], 2nd ed. (2003), chapter on sparse matrices, section "Storage Schemes": compressed sparse row (values, column indices, row pointers) and its column-wise counterpart.
[^compeau-asm]: [[Bioinformatics Algorithms (Compeau)]], chapter "How Do We Assemble Genomes?": de Bruijn graphs built from $k$-mers with one edge per $k$-mer occurrence, Eulerian paths and the degree condition.
[^pevzner]: [[Pevzner 2001 - An Eulerian Path Approach to DNA Fragment Assembly]], *PNAS* 98(17):9748-9753.
[^harris]: [[Harris 2020 - Array Programming with NumPy]], *Nature* 585:357-362: the array as a data buffer described by its dtype, shape and strides.
