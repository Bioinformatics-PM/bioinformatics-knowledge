---
aliases:
  - Shortest Path Problem
  - Single-Source Shortest Paths
  - All-Pairs Shortest Paths
  - Dijkstra's Algorithm
  - Bellman-Ford Algorithm
  - Floyd-Warshall Algorithm
  - Johnson's Algorithm
  - Plus court chemin
tags:
  - type/algorithm
  - domain/computer-science
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Graph Traversal]]"
  - "[[Directed Graph]]"
  - "[[Topological Sort]]"
  - "[[Heap]]"
  - "[[Graph Representation]]"
  - "[[Greedy Algorithm]]"
related:
  - "[[Directed Acyclic Graph]]"
  - "[[Dynamic Programming]]"
  - "[[Minimum Spanning Tree]]"
  - "[[Edit Distance]]"
  - "[[Viterbi Algorithm]]"
  - "[[Hidden Markov Model]]"
  - "[[Network Centrality]]"
  - "[[Biological Network]]"
  - "[[NP-Completeness]]"
projects:
  - "[[04-alignment-engine]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Introduction to Algorithms (Cormen)]]"
  - "[[MIT 6.006 - Introduction to Algorithms]]"
  - "[[Coursera Stanford - Algorithms Specialization]]"
  - "[[Dijkstra 1959 - A Note on Two Problems in Connexion with Graphs]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
---

# Shortest Path

> [!abstract]
> Shortest-path algorithms find the lightest path from a source to every vertex of a weighted graph by repeatedly relaxing edges; the order of relaxation is what differs: topological order for a DAG, increasing distance (Dijkstra) for non-negative weights, and $|V| - 1$ full rounds (Bellman-Ford) when weights can be negative.

## Problem

- **Input**: a directed graph $G = (V, E)$ with edge weights $w : E \to \mathbb{R}$, as weighted adjacency lists, and a source $s$.
- **Output**: the distance $\delta(s, v)$ for every $v$ and a **shortest-path tree** (one parent pointer per vertex); or the report that a negative cycle is reachable from $s$. The **all-pairs** version returns the $|V| \times |V|$ matrix of distances.
- **Biological use**: [[Edit Distance]] and alignment are shortest (or longest) paths in a grid DAG ([[04-alignment-engine]]); the most probable state path of a [[Hidden Markov Model]] is a shortest path after a $-\log$ transform ([[Viterbi Algorithm]]); distances and centralities in interaction networks are computed from shortest paths ([[Biological Network]], [[Network Centrality]]).

## Intuition

Keep a tentative distance $d[v]$ (initially $\infty$, and 0 for $s$) and repeat one operation, **relaxation**: if going through $u$ is better, $d[u] + w(u, v) < d[v]$, update $d[v]$ and set $\text{parent}[v] = u$. Every $d[v]$ is always the weight of some real path, so it can only overestimate. The algorithms differ only in the **order** in which they relax edges:[^clrs22][^6006]

| Graph | Order of relaxation | Algorithm |
|---|---|---|
| Unit weights | layer by layer | breadth-first search ([[Graph Traversal]]) |
| DAG, any weights | out-edges of each vertex in [[Topological Sort\|topological order]] | DAG relaxation |
| Non-negative weights | out-edges of the closest unfinished vertex (greedy) | Dijkstra |
| Any weights | all edges, $\lvert V \rvert - 1$ times | Bellman-Ford |

## Mathematical formulation

- **Distance**: $\delta(s, v) = \min \{ w(p) : p \text{ a path from } s \text{ to } v \}$ with $w(p) = \sum_{e \in p} w(e)$; $\delta(s, v) = +\infty$ if $v$ is unreachable and $-\infty$ if a path from $s$ to $v$ can go through a **negative cycle** (a cycle of negative total weight), since looping lowers the weight without bound.[^clrs22]
- **Optimal substructure**: every subpath of a shortest path is a shortest path (otherwise, cut and paste a lighter one). Hence the **Bellman equations** $\delta(s, s) = 0$ and
$$\delta(s, v) = \min_{(u, v) \in E} \big( \delta(s, u) + w(u, v) \big), \quad v \neq s,$$
and the **triangle inequality** $\delta(s, v) \le \delta(s, u) + w(u, v)$ for every edge.
  > [!tip] In plain words
  > The last step to $v$ comes from some vertex $u$ with an edge to it. For each one, add the best distance to $u$ and that edge, and keep the smallest total. With distances 5 and 7, then edges 4 and 1: 8.
- **Upper-bound property**: relaxation never makes $d[v] < \delta(s, v)$. **Path-relaxation property**: if the edges of a shortest path $s = v_0, v_1, \dots, v_k = v$ are relaxed in this order (other relaxations interleaved or not), then $d[v] = \delta(s, v)$ afterwards.[^clrs22]

**Why each algorithm is correct.**

- *DAG relaxation*: in topological order, the edges of any path are relaxed in path order (path-relaxation).
- *Bellman-Ford*: one round relaxes every edge, so after round $k$, $d[v]$ is at most the weight of the best path with at most $k$ edges. Without a negative cycle, some shortest path is simple, with at most $|V| - 1$ edges, so $|V| - 1$ rounds suffice. If an edge can still be relaxed afterwards, the triangle inequality fails, so a negative cycle is reachable.
- *Dijkstra* (weights $\ge 0$): **when $u$ is extracted, $d[u] = \delta(s, u)$.** Suppose $u$ is the first vertex extracted with $d[u] > \delta(s, u)$. On a shortest path from $s$ to $u$, let $y$ be the first vertex not yet extracted and $x$ its predecessor; $x$ was extracted correctly and $(x, y)$ relaxed, so $d[y] = \delta(s, y)$. Non-negative weights give $\delta(s, y) \le \delta(s, u)$. Since $u$ was extracted before $y$, $d[u] \le d[y]$. Chaining: $d[u] \le \delta(s, y) \le \delta(s, u) < d[u]$, a contradiction. This is the greedy-choice property of a [[Greedy Algorithm]] (greedy stays ahead).
- *Floyd-Warshall* (all pairs): number the vertices $1..n$ and let $D^{(k)}_{ij}$ be the lightest path from $i$ to $j$ whose intermediate vertices are all in $\{1, \dots, k\}$. Either vertex $k$ is not used, or it is used once (no negative cycle):
$$D^{(k)}_{ij} = \min\big(D^{(k-1)}_{ij},\ D^{(k-1)}_{ik} + D^{(k-1)}_{kj}\big), \qquad D^{(0)}_{ij} = w(i, j),\ 0 \text{ on the diagonal},$$
a [[Dynamic Programming|dynamic program]] over $k$.[^clrs23] A negative diagonal entry $D^{(n)}_{ii} < 0$ reveals a negative cycle through $i$.
  > [!tip] In plain words
  > Allow one more stopover, vertex $k$. For each pair, either the best route so far stays the best, or going from $i$ to $k$ and then from $k$ to $j$ is shorter. Once every vertex has had its turn, the table holds the shortest distances.

## Algorithm

```text
INIT(s):           d[v] ← ∞, parent[v] ← NIL for all v;  d[s] ← 0
RELAX(u, v):       if d[u] + w(u,v) < d[v]: d[v] ← d[u] + w(u,v); parent[v] ← u

DAG(G, s):         INIT(s); for u in topological order: for (u,v) in E: RELAX(u, v)

DIJKSTRA(G, s):    INIT(s); Q ← min-priority queue of V keyed by d
                   while Q not empty:
                       u ← EXTRACT-MIN(Q)              # d[u] is now final
                       for (u,v) in E: RELAX(u, v)      # DECREASE-KEY on v

BELLMAN-FORD(G,s): INIT(s); repeat |V|-1 times: for (u,v) in E: RELAX(u, v)
                   for (u,v) in E: if d[u] + w(u,v) < d[v]: return "negative cycle"

FLOYD-WARSHALL(W): D ← W
                   for k, then i, then j: D[i][j] ← min(D[i][j], D[i][k] + D[k][j])
```

## Complexity

| | Time | Space | Weights |
|---|---|---|---|
| Breadth-first search | $\Theta(V + E)$ | $\Theta(V)$ | unit |
| DAG relaxation | $\Theta(V + E)$ | $\Theta(V)$ | any, DAG only |
| Dijkstra, binary heap | $O((V + E) \log V)$ | $\Theta(V)$ (lazy heap: $O(E)$) | $\ge 0$ |
| Dijkstra, Fibonacci heap | $O(E + V \log V)$ | $\Theta(V)$ | $\ge 0$ |
| Bellman-Ford | $O(VE)$ | $\Theta(V)$ | any |
| Floyd-Warshall (all pairs) | $\Theta(V^3)$ | $\Theta(V^2)$ | any, no negative cycle |
| Johnson (all pairs) | $O(VE \log V)$ with a binary heap | $\Theta(V^2)$ output | any, no negative cycle |

The single-source bounds are those of the standard analyses;[^clrs22][^6006] the all-pairs ones combine them.[^clrs23][^stanford4] Johnson runs Bellman-Ford once to reweight, then Dijkstra from every vertex (Exercise 5). For sparse graphs ($E = O(V)$), Johnson beats Floyd-Warshall; for dense ones, Floyd-Warshall's three tight loops win. The matrix itself limits all-pairs methods: a network with 20,000 vertices has $4 \times 10^8$ entries, 3.2 GB as 8-byte floats.

## Implementation

Standard library only; `heapq` has no decrease-key, so Dijkstra pushes a new entry and skips stale ones when popped (lazy deletion). All four algorithms are checked against each other and against brute force over simple paths on random graphs.

```python
import heapq
import itertools
import math
import random

INF = math.inf


def dag_shortest(graph, s, order):
    """Relax the out-edges of each vertex in topological order. Any weights."""
    dist = {v: INF for v in graph}
    dist[s], parent = 0, {s: None}
    for u in order:
        if dist[u] < INF:
            for v, w in graph[u]:
                if dist[u] + w < dist[v]:
                    dist[v], parent[v] = dist[u] + w, u
    return dist, parent


def dijkstra(graph, s):
    """Non-negative weights. Binary heap with lazy deletion of stale entries."""
    dist = {v: INF for v in graph}
    dist[s], parent = 0, {s: None}
    heap, done = [(0, s)], set()
    while heap:
        d, u = heapq.heappop(heap)
        if u in done:
            continue                      # stale entry: u already final
        done.add(u)
        for v, w in graph[u]:
            if d + w < dist[v]:
                dist[v], parent[v] = d + w, u
                heapq.heappush(heap, (dist[v], v))
    return dist, parent


def bellman_ford(graph, s):
    """Any weights; raises if a negative cycle is reachable from s."""
    dist = {v: INF for v in graph}
    dist[s], parent = 0, {s: None}
    for _ in range(len(graph) - 1):
        changed = False
        for u in graph:
            for v, w in graph[u]:
                if dist[u] + w < dist[v]:
                    dist[v], parent[v], changed = dist[u] + w, u, True
        if not changed:
            break                          # early exit: nothing can change any more
    if any(dist[u] + w < dist[v] for u in graph for v, w in graph[u]):
        raise ValueError("negative cycle reachable from the source")
    return dist, parent


def floyd_warshall(graph):
    """All pairs. D[i][j] after step k: best path using intermediates among the first k."""
    D = {u: {v: 0 if u == v else INF for v in graph} for u in graph}
    for u in graph:
        for v, w in graph[u]:
            D[u][v] = min(D[u][v], w)
    for k in graph:
        for i in graph:
            for j in graph:
                if D[i][k] + D[k][j] < D[i][j]:
                    D[i][j] = D[i][k] + D[k][j]
    return D


def path(parent, t):
    out = []
    while t is not None:
        out.append(t)
        t = parent[t]
    return out[::-1]


G = {"s": [("a", 4), ("b", 1)], "a": [("c", 1), ("t", 7)],      # invented weights
     "b": [("a", 2), ("c", 6)], "c": [("t", 2)], "t": []}
dist, parent = dijkstra(G, "s")
print(dist, path(parent, "t"))

NEG = {"s": [("a", 2), ("b", 3)], "a": [("t", 1)], "b": [("a", -2)], "t": []}
print(dijkstra(NEG, "s")[0]["t"], bellman_ford(NEG, "s")[0]["t"])


def brute(graph, s, t):
    """Lightest simple path, by trying every sequence of distinct vertices."""
    w = {(u, v): x for u in graph for v, x in graph[u]}
    best = 0 if s == t else INF
    inner = [v for v in graph if v not in (s, t)]
    for k in range(len(inner) + 1):
        for mid in itertools.permutations(inner, k):
            p = (s, *mid, t)
            if s != t and all(e in w for e in zip(p, p[1:])):
                best = min(best, sum(w[e] for e in zip(p, p[1:])))
    return best


random.seed(2)
for trial in range(400):
    n = random.randint(2, 6)
    lo = 0 if trial % 2 else -3            # half the graphs have negative edges ...
    g = {u: [(v, random.randint(lo, 9)) for v in range(n) if v != u and random.random() < 0.4]
         for u in range(n)}
    if trial % 2 == 0:                     # ... and are made acyclic (edges u -> v, u < v)
        g = {u: [(v, w) for v, w in g[u] if u < v] for u in g}
    bf = bellman_ford(g, 0)[0]
    fw = floyd_warshall(g)[0]
    assert all(bf[t] == fw[t] == brute(g, 0, t) for t in g)
    if trial % 2:
        assert dijkstra(g, 0)[0] == bf
    else:
        assert dag_shortest(g, 0, range(n))[0] == bf

CYC = {"x": [("y", 1)], "y": [("z", -3)], "z": [("x", 1)]}
D = floyd_warshall(CYC)
print({v: D[v][v] for v in CYC})          # negative diagonal: negative cycle
try:
    bellman_ford(CYC, "x")
except ValueError as e:
    print(e)
```

```text
{'s': 0, 'a': 3, 'b': 1, 'c': 4, 't': 6} ['s', 'b', 'a', 'c', 't']
3 2
{'x': -1, 'y': -1, 'z': -2}
negative cycle reachable from the source
```

The second line is Dijkstra's failure with a negative edge (it answers 3, the truth is 2: see Limitations). On the cyclic graph the diagonal correctly turns negative, but the values ($-1$, $-2$) are meaningless, because "shortest" is undefined once a negative cycle is reachable.

## Worked example

> [!example] Dijkstra on the invented graph `G`
> ```mermaid
> flowchart LR
>   s((s)) -- 4 --> a((a))
>   s -- 1 --> b((b))
>   b -- 2 --> a
>   b -- 6 --> c((c))
>   a -- 1 --> c
>   a -- 7 --> t((t))
>   c -- 2 --> t
> ```
>
> | Step | Extracted (final) | $d[a]$ | $d[b]$ | $d[c]$ | $d[t]$ |
> |---|---|---|---|---|---|
> | 0 | | ∞ | ∞ | ∞ | ∞ |
> | 1 | s (0) | 4 | 1 | ∞ | ∞ |
> | 2 | b (1) | **3** (via b) | 1 | 7 | ∞ |
> | 3 | a (3) | 3 | | **4** (via a) | 10 |
> | 4 | c (4) | | | 4 | **6** (via c) |
> | 5 | t (6) | | | | 6 |
>
> Following parents from `t`: t ← c ← a ← b ← s, the path s → b → a → c → t of weight 1 + 2 + 1 + 2 = 6. The direct-looking route s → a costs 4 but is beaten by the detour through b: relaxation corrected $d[a]$ from 4 to 3 before `a` was extracted, which is why a vertex is final only when extracted.

## Limitations

> [!warning] Negative weights break Dijkstra
> In `NEG`, Dijkstra extracts `a` at distance 2 and finalizes `t` at 3 before discovering the edge b → a of weight −2, which lowers `a` to 1 and `t` to 2. The proof's step $\delta(s, y) \le \delta(s, u)$ needed non-negative weights. Adding a constant to every edge does not fix it: it penalizes paths with more edges (Exercise 2). Use Bellman-Ford, or Johnson's reweighting.

> [!warning] Other assumptions
> - With a reachable negative cycle there is no shortest path, only a certificate (the cycle).
> - **Longest** paths are easy only in DAGs (negate the weights and relax in topological order, as in alignment). In a general graph, a simple path with $|V| - 1$ edges of weight 1 is a [[Hamiltonian Path]], a problem for which no efficient algorithm is known ([[NP-Completeness]]).[^compeau-asm]
> - A shortest path is only as meaningful as its weights: in an interaction network with unit weights, a few highly connected vertices make almost all distances short, so a "shortest path between two genes" says little by itself.

## Variants and successors

- **Bidirectional and goal-directed search** (A* with an admissible lower bound on the remaining distance) explore fewer vertices for one source-target pair.
- **All pairs**: Floyd-Warshall, Johnson, or repeated min-plus matrix products (Advanced).
- **Most probable paths**: with probabilities $p_e \in (0, 1]$, maximizing $\prod p_e$ is minimizing $\sum -\log p_e$, non-negative weights: Dijkstra applies, and in a trellis DAG it becomes the [[Viterbi Algorithm]].
- **Alignment and edit distance**: shortest or longest paths in the grid DAG, computed as a table by [[Dynamic Programming]] ([[Needleman-Wunsch Algorithm]]).
- **Minimum spanning trees** answer a different question with the same greedy flavor; Dijkstra's 1959 note solved both problems.[^dijkstra] Compare [[Minimum Spanning Tree]] (Prim keys vertices by one edge weight, Dijkstra by a path weight).

## Advanced (L3)

### Shortest paths as linear algebra over $(\min, +)$

Define the product $(A \otimes B)_{ij} = \min_k (A_{ik} + B_{kj})$: ordinary matrix multiplication with $+$ replaced by $\min$ and $\times$ by $+$. If $W$ is the weight matrix (0 on the diagonal, $\infty$ for missing edges), then $W^{\otimes m}$ holds the lightest paths with at most $m$ edges, and without negative cycles $W^{\otimes (n-1)}$ is the distance matrix. Repeated squaring computes it in $O(n^3 \log n)$.[^clrs23] The same dynamic program over other operations gives other algorithms: $(\max, +)$ for best alignment scores, $(\max, \times)$ for Viterbi probabilities, $(+, \times)$ for the forward algorithm and for counting paths.[^durbin3] Recognizing the **semiring** is often the fastest way to reuse an algorithm.

### Reweighting with potentials

Any function $h : V \to \mathbb{R}$ defines new weights $w_h(u, v) = w(u, v) + h(u) - h(v)$. Along a path $v_0, \dots, v_k$ the sum telescopes: $w_h(p) = w(p) + h(v_0) - h(v_k)$. All paths between the same endpoints shift by the same amount, so shortest paths are unchanged, and cycles keep their weight. Taking $h(v) = \delta(q, v)$ from a new vertex $q$ joined to all vertices with weight 0, the triangle inequality gives $w_h \ge 0$: Dijkstra now applies from every source. That is Johnson's algorithm.[^clrs23][^stanford4]

### In bioinformatics

- **Sequence graphs.** Edit distance is the shortest path in the grid DAG with costs 0 (match) and 1 (edit) (Exercise 4); alignment with a score is the longest path ([[Directed Acyclic Graph]]).
- **Decoding.** Viterbi decoding of an HMM is a shortest path in the trellis DAG after the $-\log$ transform; working with log probabilities also avoids the underflow of long products (Exercise 6).[^durbin3]
- **Networks.** Closeness and betweenness centralities aggregate all-pairs shortest paths ([[Network Centrality]]); on unweighted networks, one breadth-first search per source replaces Dijkstra.

## Exercises

> [!question] Exercise 1 (L2)
> Run Dijkstra from $s$ on $s \to a$ (7), $s \to b$ (2), $b \to a$ (3), $b \to c$ (8), $a \to c$ (1), $a \to d$ (5), $c \to d$ (2). Give the extraction order, the distances and the path to $d$.

> [!success]- Solution
> Extract $s$ (0): $a = 7$, $b = 2$. Extract $b$ (2): $a = 5$, $c = 10$. Extract $a$ (5): $c = 6$, $d = 10$. Extract $c$ (6): $d = 8$. Extract $d$ (8). Distances $s{:}0, b{:}2, a{:}5, c{:}6, d{:}8$; path $s \to b \to a \to c \to d$.

> [!question] Exercise 2 (L2)
> A graph has two paths from $s$ to $t$: the edge $s \to t$ of weight 2, and $s \to a \to b \to t$ with weights 1, −1, 1. Someone adds 2 to every edge to make all weights non-negative and runs Dijkstra. What goes wrong?

> [!success]- Solution
> Originally the three-edge path weighs 1 and is shortest. After adding 2: direct edge 4, three-edge path $3 + 1 + 3 = 7$. The answer changed, because a path with $k$ edges gains $2k$: the shift is not uniform over paths. Potentials (Johnson) shift every path between the same endpoints by the same amount, which is what makes them correct.

> [!question] Exercise 3 (L2)
> Show that Bellman-Ford can really need $|V| - 1$ rounds: give a graph and an edge order for which each round fixes only one more vertex.

> [!success]- Solution
> A path $s = v_0 \to v_1 \to \dots \to v_{n-1}$, with the edges listed in reverse order $(v_{n-2}, v_{n-1}), \dots, (v_0, v_1)$. In round 1 only $(v_0, v_1)$ finds a finite $d$, so only $v_1$ becomes correct; in round $k$, only $v_k$. Vertex $v_{n-1}$ is correct after round $n - 1$. Listing edges in topological order would fix everything in one round: that is DAG relaxation.

> [!question] Exercise 4 (L3, Python)
> Build the grid DAG of two sequences with cost 1 per insertion, deletion or substitution and 0 per match, and compute their edit distance with `dag_shortest`. Check against the two-row table for `GATTACA` and `GCATGCA` (invented).

> [!success]- Solution
> ```python
> def edit_graph(x, y):
>     g = {(i, j): [] for i in range(len(x) + 1) for j in range(len(y) + 1)}
>     for i, j in g:
>         if i < len(x):
>             g[(i, j)].append(((i + 1, j), 1))                        # delete x[i]
>         if j < len(y):
>             g[(i, j)].append(((i, j + 1), 1))                        # insert y[j]
>         if i < len(x) and j < len(y):
>             g[(i, j)].append(((i + 1, j + 1), int(x[i] != y[j])))    # match / substitute
>     return g
>
> def edit_distance(x, y):
>     prev = list(range(len(y) + 1))
>     for i in range(1, len(x) + 1):
>         cur = [i]
>         for j in range(1, len(y) + 1):
>             cur.append(min(prev[j] + 1, cur[j - 1] + 1, prev[j - 1] + (x[i - 1] != y[j - 1])))
>         prev = cur
>     return prev[-1]
>
> x, y = "GATTACA", "GCATGCA"
> g = edit_graph(x, y)
> dist, parent = dag_shortest(g, (0, 0), sorted(g))   # row-major order is topological
> print(dist[(len(x), len(y))], edit_distance(x, y))   # 3 3
> ```
>
> The table is DAG relaxation with the graph left implicit: cell $(i, j)$ takes the minimum over its three in-edges.

> [!question] Exercise 5 (L3, Python)
> On the invented graph `{"a": [("b", -2), ("c", 4)], "b": [("c", 1), ("d", 5)], "c": [("d", -3)], "d": [("a", 5)]}`, compute Johnson's potentials, the reweighted graph, and recover the distances from `a` with Dijkstra.

> [!success]- Solution
> ```python
> G = {"a": [("b", -2), ("c", 4)], "b": [("c", 1), ("d", 5)], "c": [("d", -3)], "d": [("a", 5)]}
> H = {**G, "q": [(v, 0) for v in G]}            # new vertex q -> every vertex, weight 0
> h = bellman_ford(H, "q")[0]
> G2 = {u: [(v, w + h[u] - h[v]) for v, w in G[u]] for u in G}
> print(h)    # {'a': 0, 'b': -2, 'c': -1, 'd': -4, 'q': 0}
> print(G2)   # {'a': [('b', 0), ('c', 5)], 'b': [('c', 0), ('d', 7)], 'c': [('d', 0)], 'd': [('a', 1)]}
> d2 = dijkstra(G2, "a")[0]
> print({v: d2[v] - h["a"] + h[v] for v in G})   # {'a': 0, 'b': -2, 'c': -1, 'd': -4}
> ```
>
> All reweighted edges are $\ge 0$, and undoing the shift, $\delta(a, v) = \delta_h(a, v) - h(a) + h(v)$, gives the Bellman-Ford distances. The cycle a → b → c → d → a weighs 1 in both weightings. With $d \to a$ of weight 3 instead, the cycle weighs −1 and Bellman-Ford from $q$ refuses: no potentials exist.

> [!question] Exercise 6 (L3)
> An HMM path $\pi = \pi_1 \dots \pi_L$ emitting $x_1 \dots x_L$ has probability $a_{0\pi_1} \prod_{i} e_{\pi_i}(x_i)\, a_{\pi_i \pi_{i+1}}$. Show that the most probable path is a shortest path in a DAG, say which weights are used, and why implementations work in log space.

> [!success]- Solution
> Build the trellis: one vertex per (position $i$, state $k$), plus a start; edge $(i, k) \to (i+1, l)$ with weight $-\log a_{kl} - \log e_l(x_{i+1})$, and start $\to (1, l)$ with weight $-\log a_{0l} - \log e_l(x_1)$. The weight of a path is $-\log$ of its probability, and $-\log$ is decreasing, so the most probable path is the lightest. Edges only go from position $i$ to $i + 1$: the trellis is a DAG, and relaxing it column by column is the Viterbi recurrence. Weights are $\ge 0$; a zero probability gives weight $+\infty$ (a missing edge). Log space also turns a product of $L$ numbers below 1, which underflows to 0 in floating point for long sequences, into a sum that does not.[^durbin3]

## Mastery checklist

- [ ] 1 Recognized: I can state the single-source and all-pairs problems and say which algorithm applies to DAGs, non-negative weights and negative weights.
- [ ] 2 Understood: I can explain relaxation, the path-relaxation property, Dijkstra's invariant and why it needs non-negative weights.
- [ ] 3 Practiced: I can implement DAG relaxation, Dijkstra with `heapq`, Bellman-Ford with cycle detection and Floyd-Warshall, and test them against brute force.
- [ ] 4 Applied: in [[04-alignment-engine]], I can compute edit distance as a shortest path and a Viterbi path in log space, and compute distances in a real interaction network.
- [ ] 5 Explained: I can teach the $(\min, +)$ view, Johnson's reweighting, and why longest paths are easy in DAGs and hard in general graphs.

## References

[^clrs22]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), ch. 22 "Single-Source Shortest Paths": negative weights and negative cycles, optimal substructure, relaxation and its properties (triangle inequality, upper bound, path relaxation), the Bellman-Ford algorithm, shortest paths in directed acyclic graphs, Dijkstra's algorithm and its running time with binary and Fibonacci heaps.
[^clrs23]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), ch. 23 "All-Pairs Shortest Paths": shortest paths and matrix multiplication, the Floyd-Warshall algorithm, Johnson's algorithm for sparse graphs.
[^6006]: [[MIT 6.006 - Introduction to Algorithms]], Spring 2020, lectures 11 "Weighted Shortest Paths", 12 "Bellman-Ford", 13 "Dijkstra's Algorithm" and 14 on all-pairs shortest paths and Johnson's algorithm.
[^stanford4]: [[Coursera Stanford - Algorithms Specialization]], course 4 "Shortest Paths Revisited, NP-Complete Problems and What To Do About Them": Bellman-Ford, Floyd-Warshall, Johnson (course 2 covers Dijkstra's algorithm).
[^dijkstra]: [[Dijkstra 1959 - A Note on Two Problems in Connexion with Graphs]], *Numerische Mathematik* 1:269-271.
[^compeau-asm]: [[Bioinformatics Algorithms (Compeau)]], chapter "How Do We Assemble Genomes?" (Eulerian versus Hamiltonian paths; no efficient algorithm is known for the Hamiltonian path problem).
[^durbin3]: [[Biological Sequence Analysis (Durbin)]], ch. 3 "Markov chains and hidden Markov models" (the Viterbi algorithm in log space, the forward algorithm).
