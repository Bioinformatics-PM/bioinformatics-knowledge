---
aliases:
  - Tree
  - Free Tree
  - Forest
  - Rooted Tree
  - Unrooted Tree
  - Binary Tree
  - Leaf
  - Spanning Tree
  - Arbre (théorie des graphes)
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
  - "[[Connected Component]]"
  - "[[Mathematical Induction]]"
  - "[[Combinatorics]]"
related:
  - "[[Phylogenetic Tree]]"
  - "[[Newick Format]]"
  - "[[Tree (Data Structure)]]"
  - "[[Directed Acyclic Graph]]"
  - "[[Tree Rooting]]"
  - "[[Phylogenetic Tree Search]]"
  - "[[Neighbor Joining]]"
  - "[[Minimum Spanning Tree]]"
  - "[[Graph Traversal]]"
  - "[[Catalan Number]]"
projects:
  - "[[08-phylogenetic-engine]]"
sources:
  - "[[Mathematics for Computer Science (Lehman)]]"
  - "[[Introduction to Algorithms (Cormen)]]"
  - "[[Inferring Phylogenies (Felsenstein)]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Saitou 1987 - The Neighbor-Joining Method]]"
---

# Tree (Graph Theory)

> [!abstract]
> A tree is a connected graph without cycles: between any two of its vertices there is exactly one path. Phylogenies are trees, and the number of possible trees on $n$ species, $(2n-5)!!$ unrooted binary topologies, grows so fast that no program can try them all.

## Definition

A **tree** is a connected [[Graph]] with no cycle. A graph with no cycle is a **forest**: each of its [[Connected Component|connected components]] is a tree. In a tree, a vertex of degree 1 is a **leaf**; the other vertices are **internal**.[^lehman][^clrs]

## Why it matters

- **Phylogenies are trees.** Present-day species or sequences sit at the leaves, internal vertices stand for their ancestors, and branch lengths measure divergence ([[Phylogenetic Tree]]).[^compeau-phylo] Reconstruction methods, file formats ([[Newick Format]]) and the projects that draw trees ([[08-phylogenetic-engine]]) all assume the properties proved here.
- **Root or no root.** Most reconstruction methods return an **unrooted** tree; putting the root on one of its edges is a separate inference ([[Tree Rooting]]).[^fels]
- **Counting explains the algorithms.** The number of unrooted binary trees on $n$ labelled leaves is $(2n-5)!!$, already about $2 \times 10^{20}$ for 20 taxa, so maximum-parsimony and maximum-likelihood programs search tree space heuristically instead of exhaustively ([[Phylogenetic Tree Search]]).[^fels]
- **Trees inside algorithms.** Rooted trees are the shape of suffix trees, search trees and guide trees ([[Tree (Data Structure)]]); every traversal of a connected graph leaves a **spanning tree** behind ([[Graph Traversal]]), and the cheapest one is the [[Minimum Spanning Tree]].

## Core (L2)

### Six equivalent definitions

For a graph $T$ with $n$ vertices, the following statements are equivalent:[^lehman][^clrs]

1. $T$ is connected and has no cycle (the definition);
2. $T$ is connected and has $n - 1$ edges;
3. $T$ has no cycle and has $n - 1$ edges;
4. any two vertices are joined by **exactly one** path;
5. $T$ is connected, and removing any edge disconnects it (every edge is a **bridge**);
6. $T$ has no cycle, and adding any edge creates one.

Two proofs carry the whole theorem:

- **Leaf lemma.** A tree with $n \ge 2$ vertices has at least two leaves. Take a longest path $v_0, \dots, v_k$. A neighbour of $v_0$ other than $v_1$ would either lie on the path (closing a cycle) or extend it (contradicting maximality), so $\deg(v_0) = 1$; the same holds for $v_k$. (A degree-sum proof is [[Graph#Exercises|Exercise 2 of Graph]].)
- **$n - 1$ edges, by induction.** Removing a leaf and its edge leaves a tree on $n - 1$ vertices (still connected, still acyclic); by induction it has $n - 2$ edges, so $T$ has $n - 1$ ([[Mathematical Induction]]).
- **Unique paths.** If two different paths joined $u$ and $v$, follow them from $u$ to the first vertex where they split and to the next vertex where they meet again: the two pieces between those vertices form a cycle.

Consequence for a forest with $n$ vertices and $c$ components: it has $n - c$ edges (apply statement 2 to each component and add).

### Rooted trees

Choosing a vertex $r$ as **root** orients every edge away from $r$. Each vertex $v \ne r$ then has a unique **parent** (its neighbour on the path to $r$); the **children** of $v$ are the vertices whose parent is $v$; **ancestors** and **descendants** follow by repetition; the **depth** of $v$ is the length of its path to $r$; the **subtree** of $v$ is $v$ with all its descendants.[^clrs] A rooted tree is therefore a [[Directed Acyclic Graph]] in which every vertex except the root has exactly one incoming edge.

In a phylogeny the root is the common ancestor, which gives the tree a direction of time; descendants of an internal vertex form a **clade**.[^compeau-phylo]

### Binary trees: two conventions

- In computer science, a **binary tree** is a rooted tree in which each vertex has **at most** two children, distinguished as left and right.[^clrs] This is the shape of [[Binary Search Tree|binary search trees]].
- In phylogenetics, a **rooted binary** (bifurcating) tree has internal vertices with **exactly** two children; an **unrooted binary** tree has every internal vertex of degree **exactly 3**.[^fels] Polytomies (more children) express unresolved relationships.

The handshake lemma ([[Graph#The handshake lemma]]) fixes their sizes. In an unrooted binary tree with $n \ge 3$ leaves and $m$ internal vertices, the degrees sum to $n + 3m$ and the edges number $n + m - 1$, so $n + 3m = 2(n + m - 1)$, which gives

$$m = n - 2, \qquad |E| = 2n - 3.$$

> [!tip] In plain words
> The number of leaves fixes everything else: two fewer internal vertices than leaves, and twice the leaves minus three edges. With 5 leaves, there are 3 internal vertices and 7 edges, whatever the shape of the binary tree.

A rooted binary tree has $n - 1$ internal vertices and $2n - 2$ edges (Exercise 3). Rooting an unrooted binary tree on one of its $2n - 3$ edges, by inserting a root vertex in the middle of that edge, gives a rooted binary tree, and each edge gives a different one.

### Counting binary trees: why tree search is heuristic

![[unrooted-tree-leaf-insertion.svg]]

*Every unrooted binary tree on leaves $1, \dots, n+1$ comes from exactly one tree on leaves $1, \dots, n$ by inserting leaf $n+1$ on one of its edges.*

Let $U(n)$ be the number of unrooted binary trees with $n$ labelled leaves. There is one tree on 3 leaves (a star). Inserting leaf $n+1$ in the middle of any of the $2n - 3$ edges of a tree on $n$ leaves gives a tree on $n + 1$ leaves, and every tree on $n + 1$ leaves arises exactly once: remove leaf $n+1$, then erase its neighbour, now of degree 2, by merging its two remaining edges; this recovers both the smaller tree and the edge used. Hence

$$U(n+1) = (2n-3)\,U(n), \qquad U(n) = 1 \cdot 3 \cdot 5 \cdots (2n-5) = (2n-5)!!,$$

the result Felsenstein's book uses to show why exhaustive search fails.[^fels] Rooted trees follow from the rooting argument: $R(n) = (2n-3)\,U(n) = (2n-3)!!$.

> [!tip] In plain words
> A new leaf can go on any existing edge, so each tree gives as many new trees as it has edges, and the counts multiply. From 3 to 6 leaves, the number of trees goes 1, 3, 15, 105.

| Leaves $n$ | Unrooted $U(n) = (2n-5)!!$ | Rooted $R(n) = (2n-3)!!$ |
|---:|---:|---:|
| 4 | 3 | 15 |
| 5 | 15 | 105 |
| 7 | 945 | 10,395 |
| 10 | 2,027,025 | 34,459,425 |
| 20 | $2.2 \times 10^{20}$ | $8.2 \times 10^{21}$ |
| 50 | $2.8 \times 10^{74}$ | $2.8 \times 10^{76}$ |

Each additional species multiplies the count by $2n - 3$, a factor that itself grows: the growth is faster than any exponential $c^n$. Programs therefore either build one tree directly, as [[Neighbor Joining|neighbor joining]] does by successively joining pairs of neighbours from a star-like tree,[^saitou] or start from a tree and improve it by local rearrangements, accepting that the optimum may be missed.[^fels]

## Advanced (L3)

### Tree space and local search

Heuristic searches move between trees by **rearrangements** such as nearest-neighbour interchange (NNI), subtree pruning and regrafting (SPR) and tree bisection and reconnection (TBR).[^fels] For NNI the neighbourhood is easy to count. An internal edge $\{u, v\}$ of an unrooted binary tree separates four subtrees, $A, B$ hanging from $u$ and $C, D$ from $v$; the tree is $AB \mid CD$ around that edge, and swapping $B$ with $C$ or with $D$ gives $AC \mid BD$ and $AD \mid BC$. With $n - 3$ internal edges ($|E| = 2n - 3$ minus $n$ pendant edges), each tree has $2(n - 3)$ NNI neighbours: 94 for 50 taxa, against $2.8 \times 10^{74}$ trees in total (Exercise 5). Local search explores this graph of trees, whose vertices are trees and whose edges are rearrangements, and can stop on a local optimum: hence multiple random starting trees in practice.

### Splits

Removing an edge of an unrooted tree splits its leaves into two sets, a **bipartition** or **split**. The internal edges give the non-trivial splits, and a tree is determined by its set of splits; comparing and summarizing trees uses them ([[Newick Format]], [[Consensus Tree]]). The code below uses splits to prove that the trees produced by insertion are all different.

### Related counts

- Rooted binary trees on $n$ leaves equal unrooted ones on $n + 1$ leaves, since $R(n) = (2n-3)!! = U(n+1)$: a root behaves like one extra leaf. This is the logic of rooting with an outgroup ([[Tree Rooting]]).
- Ignoring labels, the **shapes** of rooted binary trees with ordered children are counted by [[Catalan Number|Catalan numbers]], the same numbers that count non-crossing RNA structures.

## Mathematical representation

- A **tree** $T = (V, E)$: connected, acyclic, $|E| = |V| - 1$; $L \subseteq V$ is the set of leaves, $\deg(v) = 1$ for $v \in L$.
- A **rooted tree** $(T, r)$: a function $\mathrm{parent} : V \setminus \{r\} \to V$ such that iterating it from any vertex reaches $r$. Depth: $d(r) = 0$, $d(v) = d(\mathrm{parent}(v)) + 1$.
- **Unique path**: $P(u, v)$ is $u$ up to the lowest common ancestor $w$, then down to $v$; its length is $d(u) + d(v) - 2\,d(w)$.
- **Unrooted binary tree** on $n \ge 3$ leaves: $\deg(v) \in \{1, 3\}$, $n - 2$ internal vertices, $2n - 3$ edges, $n - 3$ internal edges.
- **Counts**: $U(n) = (2n-5)!! = \prod_{k=1}^{n-2}(2k-1) = \dfrac{(2n-4)!}{2^{n-2}\,(n-2)!}$ for $n \ge 3$, and $R(n) = (2n-3)!! = U(n+1)$.
- **Split** of an internal edge $e$: $\{X, L \setminus X\}$ where $X$ is the set of leaves on one side of $e$; $\Sigma(T)$ is the set of non-trivial splits.

## Computational representation

An unrooted tree is stored like any graph, as adjacency lists; rooting it produces a parent map, from which depths and unique paths follow.

```python
from collections import deque

def adjacency(vertices, edges):
    adj = {v: set() for v in vertices}
    for u, v in edges:
        adj[u].add(v)
        adj[v].add(u)
    return adj

def is_tree(vertices, edges):
    """Connected with |E| = |V| - 1, one of the equivalent definitions of a tree."""
    if len(edges) != len(vertices) - 1:
        return False
    adj = adjacency(vertices, edges)
    start = next(iter(vertices))
    seen, queue = {start}, deque([start])
    while queue:
        for w in adj[queue.popleft()] - seen:
            seen.add(w)
            queue.append(w)
    return len(seen) == len(vertices)

def root_at(adj, root):
    """Orient the tree away from root: parent and depth of every vertex (BFS)."""
    parent, depth, queue = {root: None}, {root: 0}, deque([root])
    while queue:
        u = queue.popleft()
        for w in sorted(adj[u]):
            if w not in parent:
                parent[w], depth[w] = u, depth[u] + 1
                queue.append(w)
    return parent, depth

def tree_path(parent, depth, u, v):
    """The unique u-v path: climb from the deeper end until both meet."""
    left, right = [u], [v]
    while u != v:
        if depth[u] >= depth[v]:
            u = parent[u]
            left.append(u)
        else:
            v = parent[v]
            right.append(v)
    return left + right[-2::-1]

# Invented unrooted binary tree ((A,B),C,(D,E)) with internal vertices x, y, z.
V = ["A", "B", "C", "D", "E", "x", "y", "z"]
E = [("A", "x"), ("B", "x"), ("x", "y"), ("C", "y"), ("y", "z"), ("D", "z"), ("E", "z")]
adj = adjacency(V, E)
print(is_tree(V, E), is_tree(V, E + [("A", "B")]), is_tree(V, E[:-1]))
print({v: len(adj[v]) for v in V})
parent, depth = root_at(adj, "y")
print(parent)
print(tree_path(parent, depth, "A", "E"), tree_path(parent, depth, "B", "A"))
```

```text
True False False
{'A': 1, 'B': 1, 'C': 1, 'D': 1, 'E': 1, 'x': 3, 'y': 3, 'z': 3}
{'y': None, 'C': 'y', 'x': 'y', 'z': 'y', 'A': 'x', 'B': 'x', 'D': 'z', 'E': 'z'}
['A', 'x', 'y', 'z', 'E'] ['B', 'x', 'A']
```

Adding an edge creates a cycle and removing one disconnects the graph: both fail the test. The leaves have degree 1 and the internal vertices degree 3, as in any unrooted binary tree. The second block (continuing the first) enumerates all unrooted binary trees by leaf insertion and uses splits to check that they are all different:

```python
def insert_leaf(edges, edge, leaf, node):
    """Subdivide `edge` with a new internal `node` and hang `leaf` from it."""
    u, v = edge
    return [e for e in edges if e != edge] + [(u, node), (node, v), (node, leaf)]

def unrooted_binary_trees(leaves):
    """All unrooted binary trees on >= 3 labelled leaves, by successive insertion."""
    a, b, c = leaves[:3]
    trees = [[(a, "i3"), (b, "i3"), (c, "i3")]]
    for k, leaf in enumerate(leaves[3:], start=4):
        trees = [insert_leaf(t, e, leaf, f"i{k}") for t in trees for e in t]
    return trees

def splits(edges, leaves):
    """Leaf bipartitions of the internal edges; each stored as the side without leaves[0]."""
    out = set()
    for cut in edges:
        rest = [e for e in edges if e != cut]
        nodes = {x for e in edges for x in e}
        side, stack = {cut[0]}, [cut[0]]
        adj = adjacency(nodes, rest)
        while stack:
            for w in adj[stack.pop()] - side:
                side.add(w)
                stack.append(w)
        side_leaves = frozenset(side & set(leaves))
        if leaves[0] in side_leaves:
            side_leaves = frozenset(leaves) - side_leaves
        if 2 <= len(side_leaves) <= len(leaves) - 2:
            out.add(side_leaves)
    return frozenset(out)

def double_factorial(k):
    return 1 if k <= 1 else k * double_factorial(k - 2)

for n in range(3, 8):
    leaves = "ABCDEFG"[:n]
    trees = unrooted_binary_trees(leaves)
    distinct = {splits(t, leaves) for t in trees}
    print(n, len(trees), len(distinct), double_factorial(2 * n - 5), len(trees[0]))
for n in (10, 15, 20, 50):
    print(n, f"{double_factorial(2 * n - 5):.3e}", f"{double_factorial(2 * n - 3):.3e}")
```

```text
3 1 1 1 3
4 3 3 3 5
5 15 15 15 7
6 105 105 105 9
7 945 945 945 11
10 2.027e+06 3.446e+07
15 7.906e+12 2.135e+14
20 2.216e+20 8.201e+21
50 2.838e+74 2.753e+76
```

The columns are: leaves, trees generated, distinct split sets, $(2n-5)!!$, edges per tree ($2n - 3$). Phylogenetics libraries store rooted trees as linked node objects ([[Tree (Data Structure)]]) and read them from [[Newick Format]].

## Worked example

> [!example] The toy tree ((A,B),C,(D,E)) (invented)
> 1. **Size**: 5 leaves, internal vertices $x, y, z$ of degree 3: $m = n - 2 = 3$, edges $2n - 3 = 7$, and $7 = 8 - 1$ as for any tree on 8 vertices.
> 2. **Unique path**: A to E goes A, $x$, $y$, $z$, E (length 4). No other path exists: removing the edge $\{x, y\}$ separates $\{A, B\}$ from $\{C, D, E\}$.
> 3. **Splits**: the two internal edges give $AB \mid CDE$ and $ABC \mid DE$; the five pendant edges give the trivial splits. These two splits identify this tree among the 15 on five leaves.
> 4. **Rootings**: placing the root on any of the 7 edges gives 7 different rooted trees, e.g. on the edge to C: `(C,((A,B),(D,E)));`, on the edge to A: `(A,(B,(C,(D,E))));`. The unrooted tree does not say which is the history.
> 5. **NNI neighbours**: around $\{x, y\}$, swapping B with C or with $\{D, E\}$ gives $AC \mid BDE$ and $A(DE) \mid BC$; around $\{y, z\}$ two more: $2(n - 3) = 4$ neighbours out of 14 other trees.

## Common misconceptions

> [!warning] "An unrooted tree is a rooted tree drawn without a root"
> An unrooted binary tree on $n$ leaves corresponds to $2n - 3$ different rooted trees, one per edge, with different ancestral relationships. Reading a root into an unrooted output (often the first taxon a program happened to put at the base of the drawing) is a frequent error; rooting needs extra information ([[Tree Rooting]]).

> [!warning] "A binary tree has nodes with at most two children"
> That is the computer-science convention.[^clrs] A phylogenetic binary tree is fully resolved: exactly two children per internal vertex when rooted, degree exactly 3 when unrooted.[^fels] The counting formulas of this note hold only for the second meaning.

> [!warning] "The number of trees grows exponentially"
> It grows faster: $U(n+1)/U(n) = 2n - 3$ is unbounded, whereas for $c^n$ the ratio stays $c$. Doubling the computer's speed adds less than one taxon to what exhaustive search can handle (Exercise 4).

> [!warning] "Two drawings that look different are different trees"
> Rotating the children of any vertex, or drawing the tree radially, changes the picture, not the tree. Two trees on the same leaves are equal when their split sets are equal ([[Newick Format]]).

## Exercises

> [!question] Exercise 1 (L2)
> (a) A tree has 12 vertices: how many edges? (b) A graph on 12 vertices with 11 edges contains a cycle. What can you conclude? (c) A forest on 30 vertices has 26 edges: how many trees does it contain?

> [!success]- Solution
> (a) $12 - 1 = 11$. (b) It is not a tree, since it has a cycle. It is also **disconnected**: if it were connected, statement 2 would make it a tree (connected with $n - 1$ edges), hence acyclic, a contradiction. (c) $n - c = 26$ gives $c = 4$ trees.

> [!question] Exercise 2 (L2)
> Prove that adding an edge $\{u, v\}$ to a tree creates exactly one cycle.

> [!success]- Solution
> The tree contains exactly one $u$-$v$ path $P$. The new edge plus $P$ is a cycle. Any cycle in the new graph must use the new edge (the tree had none), and removing that edge from the cycle leaves a $u$-$v$ path in the tree, which can only be $P$. So the cycle is unique. Spanning-tree algorithms use this: adding a non-tree edge closes exactly one cycle ([[Minimum Spanning Tree]]).

> [!question] Exercise 3 (L2)
> (a) Show that a rooted binary tree with $n$ leaves has $n - 1$ internal vertices and $2n - 2$ edges. (b) For 8 taxa, give the numbers of internal vertices and edges of an unrooted binary tree, its number of rootings, and the numbers of unrooted and rooted binary trees.

> [!success]- Solution
> (a) Each internal vertex has 2 children, so counting edges from the parent side gives $|E| = 2m$; a tree has $|E| = n + m - 1$; hence $2m = n + m - 1$, $m = n - 1$ and $|E| = 2n - 2$. (b) Internal vertices $8 - 2 = 6$, edges $2 \cdot 8 - 3 = 13$, so 13 rootings. $U(8) = 11!! = 1 \cdot 3 \cdot 5 \cdot 7 \cdot 9 \cdot 11 = 10{,}395$ and $R(8) = 13!! = 135{,}135 = 13 \times 10{,}395$.

> [!question] Exercise 4 (L3, Python)
> A program scores $10^9$ trees per second. What is the largest number of taxa for which it can score every unrooted binary tree within one year? How much does a 10 times faster computer gain?

> [!success]- Solution
> ```python
> def double_factorial(k):
>     return 1 if k <= 1 else k * double_factorial(k - 2)
>
> year = 1e9 * 365.25 * 24 * 3600            # trees scored in one year
> n = 3
> while double_factorial(2 * n - 5) <= year:
>     n += 1
> print(f"{year:.3e}", n - 1, f"{double_factorial(2 * n - 7):.3e}", n, f"{double_factorial(2 * n - 5):.3e}")
> ```
> Output: `3.156e+16 17 6.190e+15 18 1.919e+17`. Seventeen taxa ($6.2 \times 10^{15}$ trees) fit; 18 taxa need $1.9 \times 10^{17}$, six years. A 10 times faster machine handles $3.2 \times 10^{17}$ trees per year, which reaches 18 taxa but not 19 ($U(19) = 33 \times U(18) \approx 6.3 \times 10^{18}$). Hardware buys about one taxon; real data sets have hundreds.

> [!question] Exercise 5 (L3)
> Prove that an unrooted binary tree with $n \ge 4$ leaves has exactly $2(n - 3)$ NNI neighbours, all distinct. Why does this make local search possible but not reliable?

> [!success]- Solution
> There are $n - 3$ internal edges. Around an internal edge, the four subtrees $A, B \mid C, D$ can be reconnected as $AC \mid BD$ or $AD \mid BC$: two new trees. Each changes only the split of that edge (the other splits are unchanged) and creates a split absent from the original tree, so the two are different from the original and from each other; trees obtained from different edges differ in which split was replaced. Total $2(n - 3)$, distinct. Local search evaluates a few dozen neighbours per step instead of $(2n-5)!!$ trees, but it stops when no neighbour is better, which may be a local optimum: the reason searches restart from several trees ([[Phylogenetic Tree Search]]).

## Mastery checklist

- [ ] 1 Recognized: I can define tree, forest, leaf, rooted tree and the two meanings of binary tree.
- [ ] 2 Understood: I can prove the leaf lemma, the $n - 1$ edges property and the uniqueness of paths, and explain rooted versus unrooted trees.
- [ ] 3 Practiced: I can derive $2n - 3$ edges and $(2n-5)!!$ topologies, and implement tree checks, rooting, unique paths and splits in Python.
- [ ] 4 Applied: I used these structures in [[08-phylogenetic-engine]] on a real alignment and reported whether the output tree is rooted and how.
- [ ] 5 Explained: I can explain why tree search is heuristic, how rearrangement neighbourhoods are built, and how splits compare trees.

## References

[^lehman]: [[Mathematics for Computer Science (Lehman)]], 2017 revision, graphs part: trees (connected acyclic graphs, leaves, $n - 1$ edges, unique paths, spanning trees).
[^clrs]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), mathematical background on trees (free trees and their equivalent characterizations, rooted and ordered trees, binary trees); appendix numbering not verified.
[^fels]: [[Inferring Phylogenies (Felsenstein)]], treatment of rooted and unrooted bifurcating trees, of the number of possible trees and of heuristic rearrangements of tree space (NNI, SPR, TBR); chapter numbers not verified.
[^compeau-phylo]: [[Bioinformatics Algorithms (Compeau)]], chapter "Which Animal Gave Us SARS?" (evolutionary trees, leaves as present-day species, internal nodes as ancestors, rooted and unrooted trees).
[^saitou]: [[Saitou 1987 - The Neighbor-Joining Method]], *Molecular Biology and Evolution*.
