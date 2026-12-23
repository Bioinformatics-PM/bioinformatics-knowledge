---
aliases:
  - NJ
  - Neighbor-Joining Algorithm
  - Neighbour Joining
  - Saitou-Nei Method
  - Méthode du neighbor-joining
tags:
  - type/algorithm
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Phylogenetic Tree]]"
  - "[[Evolutionary Distance]]"
  - "[[Distance Matrix]]"
  - "[[UPGMA]]"
  - "[[Tree (Graph Theory)]]"
related:
  - "[[Additive Phylogeny]]"
  - "[[Tree Rooting]]"
  - "[[Jukes-Cantor Model]]"
  - "[[Kimura Two-Parameter Model]]"
  - "[[Maximum Likelihood Phylogenetics]]"
  - "[[Phylogenetic Bootstrap]]"
  - "[[Newick Format]]"
  - "[[Greedy Algorithm]]"
projects:
  - "[[08-phylogenetic-engine]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Saitou 1987 - The Neighbor-Joining Method]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[Inferring Phylogenies (Felsenstein)]]"
---

# Neighbor Joining

> [!abstract]
> Neighbor joining builds an unrooted tree from a distance matrix without assuming a molecular clock: at each step it joins the pair of taxa that minimizes a corrected distance, which discounts taxa that are far from everyone, and it reconstructs the true tree exactly when the distances are additive.

## Problem

- **Input**: an $n \times n$ [[Distance Matrix]] $D$, usually corrected distances between aligned sequences ([[Jukes-Cantor Model|JC69]], [[Kimura Two-Parameter Model|K80]]).
- **Output**: an **unrooted** binary tree with $n$ leaves, $n - 2$ internal nodes and a length on each of its $2n - 3$ branches.[^saitou][^compeau][^durbin]
- **Biological use**: the standard fast distance tree, used when lineages evolve at different rates, where [[UPGMA]] fails; a first tree to inspect before likelihood methods ([[Maximum Likelihood Phylogenetics]]); the second tree builder of [[08-phylogenetic-engine]].

## Intuition

In a tree without a clock, the closest pair need not be neighbors (sisters): a taxon on a long branch is far from its own sister. In the toy matrix below, $A$ is closer to $C$ (4) than to its sister $B$ (7), because $B$ evolved fast. NJ compensates by comparing each distance $D_{ij}$ with how far $i$ and $j$ are from **all** taxa, their **net divergence** $R_i$: a taxon far from everyone is probably on a long branch, so its distances are discounted.[^compeau]

Saitou and Nei start from a star tree, with every taxon attached to one central node, and at each step pull out the pair whose separation from the star gives the **smallest total branch length**; that pair is joined into a new node, which then replaces it in the matrix.[^saitou] The criterion they derived is equivalent to minimizing the $Q$ value below (Advanced).

## Mathematical formulation

At a step with $r$ active nodes (leaves or nodes already created), for active $i, j$:[^saitou][^compeau]

$$
R_i = \sum_{k} D_{ik}, \qquad
Q_{ij} = (r - 2)\,D_{ij} - R_i - R_j .
$$

> [!tip] In plain words
> A short distance alone is not enough. $R_i$ adds up the distances from $i$ to all the others, and subtracting it favors pairs that are far from the rest. This way, a long branch does not hide who the true neighbors are.

1. **Choose** the pair $(i, j)$ with the smallest $Q_{ij}$ and create a node $u$ joined to $i$ and $j$.
2. **Branch lengths** from $u$:
$$
\delta_i = \frac{D_{ij}}{2} + \frac{R_i - R_j}{2(r - 2)}, \qquad \delta_j = D_{ij} - \delta_i .
$$
   > [!tip] In plain words
   > Share the distance between $i$ and $j$ between two branches: start from half each, then give more to the one that is farther from all the others. With $D_{ij} = 10$, $R_i - R_j = 8$ and $r = 4$: $5 + 2 = 7$, and 3.
3. **Update**: for every other active $k$, $D_{uk} = \tfrac12 \left(D_{ik} + D_{jk} - D_{ij}\right)$; remove $i$ and $j$, add $u$.
4. **Stop** at $r = 3$: the last three nodes $a, b, c$ meet at one node with lengths $\tfrac12(D_{ab} + D_{ac} - D_{bc})$ and the two symmetric expressions.

The update is the distance from $k$ to the new node if $D$ is additive: the path from $k$ to $i$ plus the path from $k$ to $j$ covers the path $k \to u$ twice, plus $\delta_i + \delta_j = D_{ij}$. The branch length $\delta_i$ is half of $D_{ij}$, shifted toward the taxon with the larger net divergence.

**Exactness.** If $D$ is additive (it equals the path lengths of a tree with positive branch lengths), NJ returns that tree and its branch lengths exactly.[^compeau] For four taxa this is the [[Distance Matrix#Mathematical representation|four-point condition]] (Exercise 1); the code below checks it on 300 random trees.

## Algorithm

```text
NEIGHBOR-JOINING(D, names):
    active <- names
    while |active| > 3:
        r <- |active|
        R_i <- sum of D_ik over active k            for every active i
        (i, j) <- argmin over pairs of (r - 2) D_ij - R_i - R_j
        new node u; branches u-i of length delta_i, u-j of length D_ij - delta_i
        D_uk <- (D_ik + D_jk - D_ij) / 2            for every other active k
        active <- active - {i, j} + {u}
    join the last three nodes to one central node
    return the edges (unrooted tree)
```

## Complexity

The loop runs $n - 3$ times; at step $r$, the $Q$ values of $\binom{r}{2}$ pairs are computed from the $R_i$ (each $O(r)$), so a step costs $O(r^2)$ and the total is $\sum_r O(r^2) = O(n^3)$.

| | Time | Space |
|---|---|---|
| Neighbor joining (this note) | $O(n^3)$ | $O(n^2)$ |
| [[UPGMA]] (clock assumed) | $O(n^3)$ naive | $O(n^2)$ |
| Exhaustive search over unrooted topologies | grows like $(2n - 5)!!$ trees ([[Phylogenetic Tree]]) | |

## Implementation

Standard library. The tree is an edge list `(node, child, length)`; `path_lengths` recomputes leaf-to-leaf distances from the tree, and `splits` lists its bipartitions, which identify an unrooted topology.

```python
from itertools import combinations


def neighbor_joining(D, names):
    """Neighbor joining on a symmetric distance matrix D (list of lists).
    Returns the unrooted tree as edges (internal node, child, branch length) and the joins made."""
    d = {a: {b: D[i][j] for j, b in enumerate(names)} for i, a in enumerate(names)}
    active, edges, joins = list(names), [], []
    while len(active) > 3:
        n = len(active)
        R = {i: sum(d[i][k] for k in active) for i in active}           # net divergence
        q, i, j = min(((n - 2) * d[i][j] - R[i] - R[j], i, j) for i, j in combinations(active, 2))
        u = f"N{len(joins) + 1}"
        li = d[i][j] / 2 + (R[i] - R[j]) / (2 * (n - 2))
        edges += [(u, i, li), (u, j, d[i][j] - li)]
        joins.append((i, j, q))
        d[u] = {u: 0.0}
        for k in active:
            if k not in (i, j):
                d[u][k] = d[k][u] = (d[i][k] + d[j][k] - d[i][j]) / 2
        active = [k for k in active if k not in (i, j)] + [u]
    a, b, c = active                                                     # last three: a star
    u = f"N{len(joins) + 1}"
    edges += [(u, a, (d[a][b] + d[a][c] - d[b][c]) / 2),
              (u, b, (d[a][b] + d[b][c] - d[a][c]) / 2),
              (u, c, (d[a][c] + d[b][c] - d[a][b]) / 2)]
    return edges, joins


def path_lengths(edges, leaves):
    """Leaf-to-leaf path lengths of a tree given as an edge list (the tree's own distances)."""
    adj = {}
    for u, v, w in edges:
        adj.setdefault(u, []).append((v, w))
        adj.setdefault(v, []).append((u, w))
    out = {}
    for s in leaves:
        seen, stack = {s: 0.0}, [s]
        while stack:
            x = stack.pop()
            for y, w in adj[x]:
                if y not in seen:
                    seen[y] = seen[x] + w
                    stack.append(y)
        out[s] = seen
    return [[out[a][b] for b in leaves] for a in leaves]


def splits(edges, leaves):
    """Non-trivial bipartitions, each written as the side without the first leaf."""
    adj = {}
    for u, v, _ in edges:
        adj.setdefault(u, set()).add(v)
        adj.setdefault(v, set()).add(u)
    result = set()
    for u, v, _ in edges:
        side, stack = {v}, [v]                                           # leaves reached from v without u
        while stack:
            x = stack.pop()
            for y in adj[x] - {u} - side:
                side.add(y)
                stack.append(y)
        side = frozenset(side & set(leaves))
        if leaves[0] in side:
            side = frozenset(leaves) - side
        if 1 < len(side) < len(leaves) - 1:
            result.add(side)
    return result


NAMES = "ABCDE"
D_TOY = [[0, 7, 4, 5, 7],       # invented additive distances, from a tree without a clock
         [7, 0, 9, 10, 12],
         [4, 9, 0, 5, 7],
         [5, 10, 5, 0, 6],
         [7, 12, 7, 6, 0]]
edges, joins = neighbor_joining(D_TOY, NAMES)
print(joins)
for u, v, w in edges:
    print(u, v, round(w, 3))
print(path_lengths(edges, NAMES) == D_TOY,
      sorted("".join(sorted(set(NAMES) - s)) + "|" + "".join(sorted(s)) for s in splits(edges, NAMES)))
```

```text
[('A', 'B', -40), ('C', 'N1', -22.0)]
N1 A 1.0
N1 B 6.0
N2 C 2.0
N2 N1 1.0
N3 D 2.0
N3 E 4.0
N3 N2 1.0
True ['ABC|DE', 'AB|CDE']
```

**NJ recovers additive trees.** Random unrooted trees (random insertion of each new leaf on a random branch, random branch lengths), their path-length matrices, and a comparison of the NJ tree with the truth, both topology (splits) and distances:

```python
import random


def random_additive_tree(n, rng):
    """Random unrooted binary tree with n leaves (random insertion), branch lengths in [0.05, 1]."""
    leaves = [f"t{i}" for i in range(n)]
    edges = [("x0", leaf, rng.uniform(0.05, 1)) for leaf in leaves[:3]]
    for k, leaf in enumerate(leaves[3:], start=1):
        u, v, w = edges.pop(rng.randrange(len(edges)))                   # split a random edge
        x, f = f"x{k}", rng.uniform(0.2, 0.8)
        edges += [(u, x, w * f), (x, v, w * (1 - f)), (x, leaf, rng.uniform(0.05, 1))]
    return edges, leaves


rng = random.Random(42)
ok = 0
for trial in range(300):
    true_edges, leaves = random_additive_tree(rng.randint(4, 15), rng)
    D = path_lengths(true_edges, leaves)
    nj_edges, _ = neighbor_joining(D, leaves)
    same_topology = splits(nj_edges, leaves) == splits(true_edges, leaves)
    same_lengths = max(abs(x - y) for r1, r2 in zip(D, path_lengths(nj_edges, leaves))
                       for x, y in zip(r1, r2)) < 1e-9
    ok += same_topology and same_lengths
print(ok, "of 300 random additive trees recovered exactly")
```

```text
300 of 300 random additive trees recovered exactly
```

## Worked example

> [!example] NJ on the matrix where UPGMA fails (invented)
> Same `D_TOY` as in [[UPGMA#Worked example]]: path lengths of a tree with cherries $\{A, B\}$ and $\{D, E\}$ and a long branch to $B$.
>
> 1. **Net divergences** ($r = 5$): $R_A = 7 + 4 + 5 + 7 = 23$, $R_B = 38$, $R_C = 25$, $R_D = 26$, $R_E = 32$.
> 2. **$Q_{ij} = 3D_{ij} - R_i - R_j$**:
>
> | | B | C | D | E |
> |---|---|---|---|---|
> | A | **−40** | −36 | −34 | −34 |
> | B | | −36 | −34 | −34 |
> | C | | | −36 | −36 |
> | D | | | | **−40** |
>
> The closest pair $A, C$ ($D = 4$) has $Q = -36$; the true cherries $\{A, B\}$ and $\{D, E\}$ tie at −40. Joining either leads to the same tree; the code breaks ties by name and joins $A, B$ into $N_1$.
> 3. **Branch lengths**: $\delta_A = 7/2 + (23 - 38)/6 = 1$, $\delta_B = 7 - 1 = 6$. **Update**: $D_{N_1 C} = (4 + 9 - 7)/2 = 3$, $D_{N_1 D} = (5 + 10 - 7)/2 = 4$, $D_{N_1 E} = (7 + 12 - 7)/2 = 6$.
> 4. **$r = 4$** on $\{C, D, E, N_1\}$: $R_C = 15$, $R_D = 15$, $R_E = 19$, $R_{N_1} = 13$; $Q_{C N_1} = Q_{DE} = -22$, all other pairs −20. Join $C, N_1$ into $N_2$: $\delta_C = 3/2 + (15 - 13)/4 = 2$, $\delta_{N_1} = 1$; $D_{N_2 D} = (5 + 4 - 3)/2 = 3$, $D_{N_2 E} = (7 + 6 - 3)/2 = 5$.
> 5. **Last three** $D, E, N_2$: $\delta_D = (6 + 3 - 5)/2 = 2$, $\delta_E = (6 + 5 - 3)/2 = 4$, $\delta_{N_2} = (3 + 5 - 6)/2 = 1$.
>
> Every branch length of the generating tree is recovered (left panel of the figure), while UPGMA, on the same numbers, joined $A$ with $C$ (right panel).

![[upgma-vs-nj-non-clock-tree.svg]]

## Limitations

> [!warning] The tree is unrooted
> NJ makes no clock assumption, so it gives no root. The internal node drawn at the top of a plotted NJ tree is an artefact of the drawing program. Root it with an outgroup or at the midpoint ([[Tree Rooting]]) before reading ancestry.

> [!warning] Only as good as the distances
> NJ sees one number per pair. Saturated or uncorrected distances, or a model that ignores the transition bias ([[Kimura Two-Parameter Model]]), give a wrong tree from a correct algorithm.[^saitou] Exactness holds only for additive matrices; real distances are additive plus noise.

> [!warning] Negative branch lengths
> On non-additive data, $\delta_i$ can be negative (Exercise 3). A negative length is not a biological quantity: it says that the distances do not fit any tree well there. Report it, or set it to 0 with a note, but do not interpret it.

> [!warning] One tree, no support
> NJ is greedy ([[Greedy Algorithm]]): a join is never revisited, ties are broken arbitrarily, and the output carries no measure of confidence. Support comes from resampling alignment columns and rebuilding the tree ([[Phylogenetic Bootstrap]]).[^felsenstein]

## Variants and successors

- **[[UPGMA]]**: the clock-assuming ancestor; gives a rooted ultrametric tree.
- **[[Additive Phylogeny]]**: reconstructs an additive matrix exactly by a different, recursive route (limb lengths) and tests additivity with the four-point condition.[^compeau]
- **Likelihood and Bayesian methods** ([[Maximum Likelihood Phylogenetics]]) model each alignment column instead of one distance per pair;[^felsenstein] an NJ tree is a cheap candidate to start their tree search from.

## Advanced (L3)

**Why $Q$: Saitou and Nei's total length.** Saitou and Nei choose the pair $(i, j)$ minimizing $S_{ij}$, the total branch length of the tree in which $i$ and $j$ hang from one node and all other taxa form a star:[^saitou]

$$
S_{ij} = \frac{1}{2(r - 2)} \sum_{k \ne i, j} (D_{ik} + D_{jk}) + \frac{D_{ij}}{2} + \frac{1}{r - 2} \sum_{\substack{k < l \\ k, l \ne i, j}} D_{kl}.
$$

> [!tip] In plain words
> Attach $i$ and $j$ to one node, leave the others as a star, and compute the total length of that tree from the distances alone, without knowing any branch. The best pair is the one that gives the shortest tree.

With $T = \sum_{k < l} D_{kl}$ (all pairs), $\sum_{k \ne i,j}(D_{ik} + D_{jk}) = R_i + R_j - 2D_{ij}$ and $\sum_{k<l;\,k,l \ne i,j} D_{kl} = T - R_i - R_j + D_{ij}$. Substituting and collecting terms:

$$
S_{ij} = \frac{(r - 2) D_{ij} - R_i - R_j}{2(r - 2)} + \frac{T}{r - 2} = \frac{Q_{ij}}{2(r - 2)} + \frac{T}{r - 2},
$$

and the last term does not depend on $(i, j)$: minimizing $S$ and minimizing $Q$ choose the same pair. For `D_TOY`, computing $S$ from its definition gives 17.33 for both cherries and 18 for the closest pair $A, C$, matching $Q$. NJ is therefore a greedy approximation of the **minimum-evolution** principle (shortest total tree), applied one join at a time.

> [!tip] In plain words
> Rearranged, the total length is $Q_{ij}$ on another scale, plus a constant. Adding the same number of seconds to every runner's time does not change the winner: in the same way, the constant does not change the best pair.

**Exactness in practice.** On an additive matrix the pair minimizing $Q$ is always a true cherry, and joining it keeps the reduced matrix additive (the update gives exact distances to the new node), so induction recovers the tree;[^compeau] the 300 random trees above are a check, not a proof. With noise the question becomes how much error NJ tolerates before a split changes, which is why short internal branches, the ones whose length is comparable to the noise, are the unstable ones in practice.

## Exercises

> [!question] Exercise 1 (L2)
> For four taxa, show that $Q_{AB} = Q_{CD} = -(D_{AC} + D_{BD}) - (D_{AD} + D_{BC})$, and deduce that NJ joins $A$ and $B$ exactly when $D_{AB} + D_{CD}$ is the smallest of the three pair sums.

> [!success]- Solution
> With $r = 4$, $Q_{AB} = 2D_{AB} - R_A - R_B$ and $R_A + R_B = 2D_{AB} + (D_{AC} + D_{BD}) + (D_{AD} + D_{BC})$, which gives the formula; $Q_{CD}$ expands to the same two sums. Likewise $Q_{AC} = -(D_{AB} + D_{CD}) - (D_{AD} + D_{BC})$ and $Q_{AD} = -(D_{AB} + D_{CD}) - (D_{AC} + D_{BD})$. Each $Q$ is minus the total of the two sums that do **not** pair the joined taxa, so the smallest $Q$ goes with the split whose own pair sum is smallest. On an additive quartet with split $AB|CD$, $D_{AB} + D_{CD}$ is smaller than the other two sums (which are equal: the four-point condition), so NJ picks the true split.

> [!question] Exercise 2 (L2)
> Root the NJ tree of `D_TOY` at its midpoint: find the longest leaf-to-leaf path, its midpoint, and the resulting rooted tree. Is it the UPGMA tree?

> [!success]- Solution
> The longest path is $B$–$E$, length 12 ($6 + 1 + 1 + 4$). Its midpoint is 6 from $B$: exactly at node $N_1$, the ancestor of $A$ and $B$. The rooted tree has a root with three children, $A$, $B$ and the clade $(C, (D, E))$: a multifurcation, because the midpoint falls on a node. It shares nothing with UPGMA's $((((A, C), D), E), B)$; midpoint rooting itself assumes that rates average out between the two ends of the longest path ([[Tree Rooting]]).

> [!question] Exercise 3 (L3, Python)
> Run NJ on the invented, non-additive matrix below and explain the result.
> $D_{AB} = 1.0$, $D_{AC} = 1.4$, $D_{AD} = 1.5$, $D_{BC} = 2.6$, $D_{BD} = 2.5$, $D_{CD} = 2.0$.

> [!success]- Solution
> ```python
> NOISY = [[0, 1.0, 1.4, 1.5],    # invented, not additive
>          [1.0, 0, 2.6, 2.5],
>          [1.4, 2.6, 0, 2.0],
>          [1.5, 2.5, 2.0, 0]]
> for u, v, w in neighbor_joining(NOISY, "ABCD")[0]:
>     print(u, v, round(w, 3))
> ```
> ```text
> N1 A -0.05
> N1 B 1.05
> N2 C 1.0
> N2 D 1.0
> N2 N1 0.5
> ```
> $\delta_A = 0.5 + (R_A - R_B)/4 = 0.5 + (3.9 - 6.1)/4 = -0.05$. $A$ is very close to everyone while $B$ is far from $C$ and $D$, more than a tree with a short branch to $A$ allows: no additive tree with non-negative lengths fits these numbers. The topology $AB|CD$ is still the one the pair sums support (Exercise 1).

## Mastery checklist

- [ ] 1 Recognized: I can state what NJ takes and returns, and why it does not need a clock.
- [ ] 2 Understood: I can explain the net divergence, the $Q$ criterion, the branch-length and update formulas, and why the closest pair is not always a cherry.
- [ ] 3 Practiced: I can run NJ by hand on a 5 × 5 matrix, implement it, and verify on random additive trees that it recovers topology and lengths.
- [ ] 4 Applied: in [[08-phylogenetic-engine]], I built NJ trees from JC69 and K80 distances of a real alignment, rooted them with an outgroup and compared them with UPGMA.
- [ ] 5 Explained: I can derive $Q$ from Saitou and Nei's total length, prove exactness on additive data, and explain negative branches, ties and the need for bootstrap support.

## References

[^saitou]: [[Saitou 1987 - The Neighbor-Joining Method]], *Molecular Biology and Evolution* 4:406-425.
[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "Which Animal Gave Us SARS?" (distance-based phylogeny, additive matrices, neighbor joining and its correctness on additive matrices).
[^durbin]: [[Biological Sequence Analysis (Durbin)]], ch. 7 "Building phylogenetic trees" (distance methods, neighbour-joining).
[^felsenstein]: [[Inferring Phylogenies (Felsenstein)]], distance matrix methods and the bootstrap.
