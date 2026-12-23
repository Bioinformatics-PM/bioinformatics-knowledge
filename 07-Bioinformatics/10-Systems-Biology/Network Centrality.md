---
aliases:
  - Centrality
  - Centrality Measure
  - Degree Centrality
  - Closeness Centrality
  - Betweenness Centrality
  - Eigenvector Centrality
  - Hub
  - Bottleneck
  - Centralité
tags:
  - type/concept
  - domain/bioinformatics
  - domain/mathematics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Biological Network]]"
  - "[[Degree Distribution]]"
  - "[[Graph Traversal]]"
  - "[[Shortest Path]]"
  - "[[Connected Component]]"
related:
  - "[[Protein-Protein Interaction Network]]"
  - "[[Gene Regulatory Network]]"
  - "[[Network Module]]"
  - "[[Scale-Free Network]]"
  - "[[Random Graph]]"
  - "[[Adjacency Matrix]]"
  - "[[Eigenvalues and Eigenvectors]]"
projects: []
sources:
  - "[[Networks (Newman)]]"
  - "[[Freeman 1977 - A Set of Measures of Centrality Based on Betweenness]]"
  - "[[Jeong 2001 - Lethality and Centrality in Protein Networks]]"
  - "[[Yu 2007 - The Importance of Bottlenecks in Protein Networks]]"
  - "[[Barabási 2004 - Network Biology]]"
---

# Network Centrality

> [!abstract]
> Centrality measures rank the nodes of a network by structural position: degree counts partners (hubs), closeness measures how near a node is to all others, and betweenness counts the shortest paths that pass through it (bottlenecks); in protein networks, both hubs and bottlenecks tend to be essential, but a rank is a hypothesis about biology, not a proof.

## Definition

A **centrality measure** assigns each node $v$ of a network a number $c(v)$ that ranks its structural importance. The three classical measures are:[^newman][^freeman]

- **degree centrality**: the number of edges of $v$;
- **closeness centrality**: the inverse of the mean shortest-path distance from $v$ to the other nodes;
- **betweenness centrality**: the number of shortest paths between other pairs of nodes that pass through $v$, each pair weighted by the fraction of its shortest paths that do.

High-degree nodes are called **hubs**;[^barabasi] high-betweenness nodes are called **bottlenecks**.[^yu]

## Why it matters

- **Candidate prioritization.** Ranking the proteins of an interaction network, or the genes of a co-expression network, by centrality is a common first filter for follow-up experiments ([[Protein-Protein Interaction Network]], [[Gene Co-Expression Network]]).
- **Essentiality.** In yeast, proteins with many interaction partners were found to be more often lethal when deleted,[^jeong] and high-betweenness proteins to be more often essential, especially in the regulatory network.[^yu]
- **Robustness.** Hub removal fragments a heavy-tailed network much faster than random removal,[^jeong] which links centrality to the [[Degree Distribution]] and to [[Scale-Free Network]] claims.
- **Tools.** Network libraries compute these measures in one call; their definitions and normalizations decide what the output means.

## Core (L2)

![[toy-network-hubs-bottlenecks.svg]]

*Invented toy network reused from [[Degree Distribution]]: two modules joined through E-F-G. Values computed in the Computational representation.*

### Degree: hubs

Degree centrality is $k_v$, often divided by $n - 1$ to lie in $[0, 1]$. It is local: it sees only the immediate neighbours. In the toy network A and G are the hubs ($k = 5$). Jeong and colleagues, on a yeast interaction network of 1,870 proteins and 2,240 interactions, reported that about 62 % of proteins with more than 15 links were lethal when deleted, against 7 % of those with 5 links or fewer.[^jeong]

### Closeness: being near everyone

With $d(v, u)$ the shortest-path distance ([[Shortest Path]], [[Graph Traversal]]),
$$C(v) = \frac{n - 1}{\sum_{u \ne v} d(v, u)}.$$

> [!tip] In plain words
> One divided by the average distance to all the other nodes. A node that is 2 steps away from the others on average has a closeness of 0.5. The closer it is to everybody, the higher the value.

A node at distance 1 from everybody has $C = 1$. Closeness is undefined (or zero) when some node is unreachable; the **harmonic** variant $H(v) = \frac{1}{n-1} \sum_{u \ne v} 1/d(v, u)$, with $1/\infty = 0$, works on disconnected graphs.[^newman] In the toy, E and F (0.478) are closer to everyone than the hub A (0.423): they sit between the modules.

### Betweenness: bottlenecks

Freeman defined the centrality of a point by how often it lies on the shortest paths (geodesics) between other points, as a measure of its potential control over communication.[^freeman] With $\sigma_{st}$ the number of shortest paths from $s$ to $t$ and $\sigma_{st}(v)$ those passing through $v$,
$$B(v) = \sum_{\{s, t\},\ s \ne v \ne t} \frac{\sigma_{st}(v)}{\sigma_{st}}.$$

> [!tip] In plain words
> For each pair of other nodes, take the share of their shortest paths that go through $v$, and add up. A pair with 4 shortest paths, one of them through $v$, adds $1/4$. The only bridge between two large groups scores very high.

Yu and colleagues called high-betweenness proteins **bottlenecks** and found them more likely to be essential; betweenness is correlated with degree, so they tested the two separately.[^yu]

### Hubs and bottlenecks are different

In the toy, G and A are hubs and bottlenecks, E and F are bottlenecks without being hubs, and B, C, D, H, I, J, K and L are neither (full table in the Computational representation). B and F have the same degree, but removing B changes nothing while removing F splits the network in two (Exercise 2). Degree alone would miss F.

## Advanced (L3)

### Computing betweenness at scale

Enumerating all shortest paths is hopeless on large graphs. The standard algorithm runs one breadth-first search per source, counting the shortest paths $\sigma$ to each node, then accumulates each node's share of the paths backwards from the farthest nodes; for an unweighted graph the total cost is $O(nm)$.[^newman] For weighted networks the breadth-first search is replaced by Dijkstra's algorithm on edge costs ([[Shortest Path]]), so weights must be costs, not strengths ([[Biological Network]]).

### Eigenvector centrality

A node is central if its neighbours are central: $x_v = \lambda^{-1} \sum_{u \in N(v)} x_u$, i.e. $A x = \lambda x$. For a connected undirected graph, the leading eigenvector of the [[Adjacency Matrix]] has positive entries and gives the ranking.[^newman] It counts walks of all lengths, so it rewards being embedded in a well-connected region rather than having many partners ([[Eigenvalues and Eigenvectors]]). On the toy network (Computational representation), it ranks A (1.0) above G (0.868), then E (0.776): A and G both have degree 5 and G has the higher betweenness, but A's neighbour E is itself well connected.

### From centrality to biology

- **What the yeast data showed.** Degree correlated with lethality, and the network was robust to random removal of proteins but fragile to removal of the most connected ones, whose loss rapidly increased its diameter.[^jeong] Betweenness was the stronger determinant of essentiality in the directed regulatory network, and bottleneck proteins were less co-expressed with their neighbours than non-bottlenecks.[^yu]
- **Correlation is not mechanism.** A protein can have many recorded partners because it is biologically central, or because it was tested more often; centrality inherits every bias of the network it is computed on ([[Biological Network#A static map of a dynamic system]]).
- **Compare with a null.** Report whether a node's centrality is high relative to degree-preserving random networks ([[Degree Distribution#Null models that keep the degrees]]), not only its raw rank.
- **Directed networks.** In-degree and out-degree measure regulation received and given; betweenness counts directed shortest paths, so a node with no outgoing arc has betweenness 0 whatever its in-degree ([[Gene Regulatory Network]]).

## Mathematical representation

- Graph $G = (V, E)$, $n = |V|$, $m = |E|$; $d(u, v)$ the hop distance; $\sigma_{st}$ the number of shortest $s$-$t$ paths, $\sigma_{st}(v)$ those with $v$ as an interior node.
- Degree $k_v$; normalized $k_v / (n - 1)$.
- Closeness $C(v) = (n - 1) / \sum_{u \ne v} d(v, u)$; harmonic $H(v) = \frac{1}{n-1}\sum_{u \ne v} d(v, u)^{-1}$.
- Betweenness (undirected, each unordered pair once) $B(v) = \sum_{\{s,t\} \subseteq V \setminus \{v\}} \sigma_{st}(v) / \sigma_{st}$; it is at most $\binom{n-1}{2}$, reached by the centre of a star (Exercise 1), so $B(v) / \binom{n-1}{2} \in [0, 1]$.
- **Leaves.** A shortest path through $v$ enters and leaves by two different neighbours, so a node of degree 1 has $B = 0$.
- **Cut vertices.** If removing $v$ leaves components of sizes $n_1, \dots, n_r$, every pair in different components needs $v$, so $B(v) \ge \sum_{i < j} n_i n_j$ (Exercise 3).
- **Eigenvector centrality.** $x$ with $A x = \lambda_1 x$, $\lambda_1$ the largest eigenvalue; power iteration $x^{(t+1)} = A x^{(t)} / \lVert A x^{(t)} \rVert$ converges to it for a connected non-bipartite graph.

## Computational representation

Breadth-first search gives distances (closeness) and shortest-path counts (betweenness); standard library only.

```python
from collections import deque

# Invented toy interaction network (not real data): two modules joined through E-F-G
TOY_EDGES = [("A", "B"), ("A", "C"), ("A", "D"), ("A", "E"), ("A", "L"), ("B", "C"),
             ("D", "E"), ("E", "F"), ("F", "G"), ("G", "H"), ("G", "I"), ("G", "J"),
             ("G", "K"), ("H", "I"), ("J", "K")]

def adjacency(edges):
    adj = {}
    for u, v in edges:
        adj.setdefault(u, set()).add(v)
        adj.setdefault(v, set()).add(u)
    return adj

def bfs_distances(adj, s):
    """Hop distances from s to every reachable node."""
    dist, queue = {s: 0}, deque([s])
    while queue:
        u = queue.popleft()
        for w in adj[u]:
            if w not in dist:
                dist[w] = dist[u] + 1
                queue.append(w)
    return dist

def closeness(adj):
    """(n - 1) / sum of distances; assumes a connected graph."""
    n = len(adj)
    return {v: (n - 1) / sum(bfs_distances(adj, v).values()) for v in adj}

def betweenness(adj):
    """Unnormalized betweenness of an unweighted undirected graph, each pair counted once:
    one BFS per source counts shortest paths (sigma), then dependencies are accumulated backwards."""
    bc = dict.fromkeys(adj, 0.0)
    for s in adj:
        sigma, dist, preds = dict.fromkeys(adj, 0), {s: 0}, {v: [] for v in adj}
        sigma[s], order, queue = 1, [], deque([s])
        while queue:
            v = queue.popleft()
            order.append(v)
            for w in adj[v]:
                if w not in dist:
                    dist[w] = dist[v] + 1
                    queue.append(w)
                if dist[w] == dist[v] + 1:
                    sigma[w] += sigma[v]
                    preds[w].append(v)
        delta = dict.fromkeys(adj, 0.0)
        for w in reversed(order):
            for v in preds[w]:
                delta[v] += sigma[v] / sigma[w] * (1 + delta[w])
            if w != s:
                bc[w] += delta[w]
    return {v: b / 2 for v, b in bc.items()}

adj = adjacency(TOY_EDGES)
deg = {v: len(adj[v]) for v in adj}
clo = closeness(adj)
btw = betweenness(adj)
print("node degree closeness betweenness")
for v in sorted(adj, key=lambda x: (-round(btw[x], 6), x)):
    print(v, deg[v], round(clo[v], 3), round(btw[v], 1))
```

```text
node degree closeness betweenness
G 5 0.44 32.0
E 3 0.478 30.0
F 2 0.478 30.0
A 5 0.423 26.0
B 2 0.314 0.0
C 2 0.314 0.0
D 2 0.379 0.0
H 2 0.324 0.0
I 2 0.324 0.0
J 2 0.324 0.0
K 2 0.324 0.0
L 1 0.306 0.0
```

`delta[v]` is the dependency of the source on $v$: the summed fraction of shortest paths from the source that pass through $v$; the final halving counts each unordered pair once. A check against NetworkX (version 3.7 here, `pip install networkx`), whose unnormalized undirected betweenness uses the same convention:

```python
import networkx as nx

G = nx.Graph(TOY_EDGES)
nx_btw = nx.betweenness_centrality(G, normalized=False)
nx_clo = nx.closeness_centrality(G)
print(nx.__version__, all(abs(nx_btw[v] - btw[v]) < 1e-9 and abs(nx_clo[v] - clo[v]) < 1e-9 for v in adj))
```

```text
3.7 True
```

Eigenvector centrality by power iteration (Advanced section), on the same network:

```python
def eigenvector_centrality(adj, iterations=200):
    """Power iteration x <- A x, rescaled so that max(x) = 1."""
    x = dict.fromkeys(adj, 1.0)
    for _ in range(iterations):
        y = {v: sum(x[u] for u in adj[v]) for v in adj}
        top = max(y.values())
        x = {v: y[v] / top for v in adj}
    return x

eig = eigenvector_centrality(adj)
print({v: round(eig[v], 3) for v in sorted(eig, key=lambda v: (-round(eig[v], 6), v))})
```

```text
{'A': 1.0, 'G': 0.868, 'E': 0.776, 'D': 0.625, 'F': 0.579, 'B': 0.543, 'C': 0.543, 'H': 0.472, 'I': 0.472, 'J': 0.472, 'K': 0.472, 'L': 0.352}
```

## Worked example

> [!example] Reading the ranks of the toy network
> 1. **Degree** says A and G (5 partners each) are the hubs.
> 2. **Betweenness** puts G first (32), then E and F (30), then A (26). Everything else is 0: B, C, D, H, I, J, K sit in triangles whose members are directly linked, and L is a leaf.
> 3. **Why F = 30.** Removing F leaves $\{A, B, C, D, E, L\}$ (6 nodes) and $\{G, H, I, J, K\}$ (5 nodes). Each of the $6 \times 5 = 30$ cross pairs has all its shortest paths through F, and no other pair uses F.
> 4. **Closeness** prefers E and F (0.478): from the middle of the chain, everything is at most 4 steps away.
> 5. **Interpretation.** If this were an interaction network, F would be a low-degree connector between two complexes, missed by a degree filter. Whether F matters biologically is a question for experiment: the rank only says where to look.

## Common misconceptions

> [!warning] "Central means biologically important"
> Centrality is a property of the graph, which is a measurement with gaps and biases. A rank suggests candidates; essentiality, function or drug-target value must be tested.

> [!warning] "High degree implies high betweenness"
> The two are correlated in real networks,[^yu] but not equivalent: B and F in the toy have the same degree and betweenness 0 and 30.

> [!warning] "Scores are comparable across networks"
> Raw betweenness grows roughly with the number of node pairs, and libraries differ in normalization and in whether pairs are counted once or twice. Compare ranks or normalized scores within one network, and state the convention.

## Exercises

> [!question] Exercise 1 (L2)
> In a star with one centre and $n - 1$ leaves, give the degree, closeness and betweenness of the centre and of a leaf. Explain why $\binom{n-1}{2}$ is the maximum possible betweenness.

> [!success]- Solution
> Centre: degree $n - 1$, all distances 1, closeness 1, betweenness $\binom{n-1}{2}$ (every pair of leaves has a single shortest path, through the centre). Leaf: degree 1, distances 1 (centre) and 2 (the $n - 2$ other leaves), closeness $(n-1)/(1 + 2(n-2)) = (n-1)/(2n-3)$, betweenness 0. A node $v$ can lie on paths only between the $\binom{n-1}{2}$ pairs not containing it, each contributing at most 1, so the star centre is the maximum: hence the normalization by $\binom{n-1}{2}$.

> [!question] Exercise 2 (L2, Python)
> Using `adj` and `bfs_distances`, remove B, then F, from the toy network and list the sizes of the connected components left.

> [!success]- Solution
> ```python
> def components(adj):
>     """Connected components as a list of sets (repeated BFS)."""
>     seen, comps = set(), []
>     for v in adj:
>         if v not in seen:
>             comp = set(bfs_distances(adj, v))
>             seen |= comp
>             comps.append(comp)
>     return comps
>
> def remove_node(adj, x):
>     return {v: nbrs - {x} for v, nbrs in adj.items() if v != x}
>
> for x in ("B", "F"):
>     comps = components(remove_node(adj, x))
>     print("without", x, "->", sorted(len(c) for c in comps))
> ```
> ```text
> without B -> [11]
> without F -> [5, 6]
> ```
> Same degree, opposite consequences: B is redundant (A and C stay linked), F is a cut vertex.

> [!question] Exercise 3 (L3)
> Prove that if removing $v$ leaves components of sizes $n_1, \dots, n_r$, then $B(v) \ge \sum_{i<j} n_i n_j$, and that equality holds when no shortest path between two nodes of the same component passes through $v$. Check the four non-zero betweenness values of the toy network this way.

> [!success]- Solution
> For $s$ and $t$ in different components of $G - v$, every $s$-$t$ path uses $v$, so $\sigma_{st}(v) / \sigma_{st} = 1$; there are $\sum_{i<j} n_i n_j$ such pairs, and all other terms are $\ge 0$. Equality when the other terms are 0. Toy: F → $\{6, 5\}$: 30. E → $\{A, B, C, D, L\} = 5$ and $\{F, \dots, K\} = 6$: 30. G → $\{A, \dots, F, L\} = 7$, $\{H, I\} = 2$, $\{J, K\} = 2$: $14 + 14 + 4 = 32$. A → $\{L\} = 1$, $\{B, C\} = 2$, $\{D, \dots, K\} = 8$: $2 + 8 + 16 = 26$. All four match the computed values, so no within-component shortest path uses these nodes.

> [!question] Exercise 4 (L3, Python)
> Generate a preferential-attachment network of 2,000 nodes in which each new node makes one link (a tree with hubs). Remove 1 % and then 5 % of the nodes, either the highest-degree ones or a random sample, and report the fraction of nodes left in the largest component. Relate the result to the robustness observation of Jeong and colleagues.

> [!success]- Solution
> ```python
> import random
>
> def preferential_attachment(n, m0, rng):
>     """Each new node links to m0 distinct nodes chosen in proportion to degree."""
>     edges = [(i, j) for i in range(m0 + 1) for j in range(i + 1, m0 + 1)]
>     endpoints = [v for e in edges for v in e]
>     for new in range(m0 + 1, n):
>         targets = set()
>         while len(targets) < m0:
>             targets.add(rng.choice(endpoints))
>         edges += [(new, t) for t in targets]
>         endpoints += [x for t in targets for x in (new, t)]
>     return edges
>
> def largest_component_after(adj, removed):
>     keep = {v: nbrs - removed for v, nbrs in adj.items() if v not in removed}
>     return max(len(c) for c in components(keep)) / len(adj)
>
> rng = random.Random(7)
> net = adjacency(preferential_attachment(2000, 1, rng))      # m0 = 1: a tree, hubs matter most
> by_degree = sorted(net, key=lambda v: -len(net[v]))
> for frac in (0.01, 0.05):
>     k = int(frac * len(net))
>     targeted = set(by_degree[:k])
>     randomly = set(rng.sample(sorted(net), k))
>     print(frac, "targeted:", round(largest_component_after(net, targeted), 3),
>           "random:", round(largest_component_after(net, randomly), 3))
> ```
> ```text
> 0.01 targeted: 0.035 random: 0.925
> 0.05 targeted: 0.015 random: 0.879
> ```
> Removing the top 1 % of hubs shatters this simulated network (largest piece 3.5 % of nodes), while removing 1 % at random leaves 92.5 % connected. This is the pattern reported for the yeast network: robust to random failure, fragile to hub removal.[^jeong] A tree is the extreme case; networks with more redundant paths degrade more slowly.

## Mastery checklist

- [ ] 1 Recognized: I can define degree, closeness and betweenness centrality, hub and bottleneck.
- [ ] 2 Understood: I can explain why the measures rank nodes differently and what each assumes about how information or influence flows.
- [ ] 3 Practiced: I can implement closeness and betweenness with breadth-first search and check them against a library.
- [ ] 4 Applied: I ranked the proteins of a real interaction network, compared the ranks with a degree-preserving null and with essentiality or other annotation data.
- [ ] 5 Explained: I can teach the centrality-lethality findings, their limits (data bias, correlation with degree) and the normalization conventions of common tools.

## References

[^newman]: [[Networks (Newman)]], 2nd ed. (2018): degree, closeness and harmonic closeness, betweenness and its computation by breadth-first search, eigenvector centrality.
[^freeman]: [[Freeman 1977 - A Set of Measures of Centrality Based on Betweenness]], *Sociometry* 40(1):35-41.
[^barabasi]: [[Barabási 2004 - Network Biology]], *Nature Reviews Genetics* 5:101-113 (hubs in cellular networks).
[^jeong]: [[Jeong 2001 - Lethality and Centrality in Protein Networks]], *Nature* 411:41-42 (yeast network of 1,870 proteins and 2,240 interactions; lethality versus number of links; robustness to random versus targeted removal).
[^yu]: [[Yu 2007 - The Importance of Bottlenecks in Protein Networks]], *PLoS Computational Biology* 3(4):e59 (bottlenecks defined by betweenness; essentiality; correlation with degree; regulatory network; co-expression with neighbours).
