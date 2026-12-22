---
aliases:
  - Unweighted Pair Group Method with Arithmetic Mean
  - UPGMA Tree
  - Méthode UPGMA
tags:
  - type/algorithm
  - domain/bioinformatics
  - domain/computer-science
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Phylogenetic Tree]]"
  - "[[Evolutionary Distance]]"
  - "[[Distance Matrix]]"
  - "[[Hierarchical Clustering]]"
  - "[[Tree (Data Structure)]]"
related:
  - "[[Neighbor Joining]]"
  - "[[Molecular Clock]]"
  - "[[Tree Rooting]]"
  - "[[Jukes-Cantor Model]]"
  - "[[Kimura Two-Parameter Model]]"
  - "[[Additive Phylogeny]]"
  - "[[Newick Format]]"
  - "[[Greedy Algorithm]]"
projects:
  - "[[08-phylogenetic-engine]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Inferring Phylogenies (Felsenstein)]]"
---

# UPGMA

> [!abstract]
> UPGMA builds a rooted tree from a distance matrix by repeatedly merging the two closest clusters and placing their ancestor at half their distance; the tree is correct when sequences evolve at a constant rate (a molecular clock) and can be badly wrong when they do not.

## Problem

- **Input**: an $n \times n$ [[Distance Matrix]] $D$ between aligned sequences, usually corrected distances ([[Jukes-Cantor Model|JC69]], [[Kimura Two-Parameter Model|K80]]).
- **Output**: a **rooted** binary tree with branch lengths that is **ultrametric**: every leaf lies at the same distance from the root, so internal nodes can be read as times.[^durbin][^compeau]
- **Biological use**: a fast tree for closely related sequences that evolve at similar rates, a baseline before [[Neighbor Joining]] in [[08-phylogenetic-engine]], and the standard example of what the clock assumption buys and costs.

## Intuition

UPGMA is [[Hierarchical Clustering|average-linkage clustering]] read as a phylogeny. Suppose every lineage accumulates substitutions at the same rate. Two sequences that split $\tau$ time units ago have each evolved for $\tau$, so their distance is $2\tau$ (in substitution units): the ancestor of a pair at distance $d$ sits at **height** $d/2$ above the leaves. Merge the closest pair, place its ancestor at half their distance, treat the pair as one cluster whose distance to any other cluster is the average over all pairs of members, and repeat.[^durbin]

The weakness is in the first sentence. If one lineage evolves faster, its sequences look far from everyone, including their true sister, and the closest pair need not be a pair of sister taxa (worked example).

## Mathematical formulation

Clusters $A$, $B$ with $|A|$, $|B|$ leaves; $h(\cdot)$ is the height of a node above the leaves (leaves at 0).

- **Choice**: merge the pair $(A, B)$ that minimizes $d(A, B)$.
- **Height and branch lengths**: the new node $u$ gets $h(u) = d(A, B)/2$; its branches to $A$ and $B$ have lengths $h(u) - h(A)$ and $h(u) - h(B)$.
- **Update** (average linkage, derived in [[Hierarchical Clustering#Mathematical formulation]]): $d(A \cup B, C) = \dfrac{|A|\,d(A, C) + |B|\,d(B, C)}{|A| + |B|}$, so every original pair of leaves weighs the same ("unweighted").[^durbin]

**Output distances.** Two leaves $i$, $j$ are separated by $t_{ij} = 2\,h(\operatorname{lca}(i, j))$, where lca is their lowest common ancestor. Heights never decrease toward the root, so $t$ satisfies the **three-point (ultrametric) condition**: for every triple, the two largest of $t_{ij}, t_{ik}, t_{jk}$ are equal.[^compeau]

**Exactness.** If the input $D$ is itself ultrametric (a perfect clock), UPGMA returns exactly the tree that produced it. Proof sketch: (1) a closest pair $i, j$ is a pair of sister leaves (or tied with one), since any leaf $k$ inside their clade would be closer to one of them; (2) for any $C$ outside the clade of $A \cup B$, $d(A, C) = d(B, C)$ (both equal twice the height of the same ancestor), so the weighted average returns that common value and the reduced matrix is still ultrametric; induction on $n$ finishes.

## Algorithm

```text
UPGMA(D, names):
    clusters <- n leaves, each with size 1 and height 0
    repeat n - 1 times:
        (A, B) <- pair of clusters with the smallest d(A, B)
        create node u with children A, B and height h(u) = d(A, B) / 2
        branch lengths: h(u) - h(A) and h(u) - h(B)
        for each other cluster C:
            d(u, C) <- (|A| d(A, C) + |B| d(B, C)) / (|A| + |B|)
        replace A and B by u (size |A| + |B|)
    return the last node: the root
```

## Complexity

Each of the $n - 1$ merges scans the remaining pairs for the minimum and updates one row, as in [[Hierarchical Clustering#Complexity]].

| | Time | Space |
|---|---|---|
| UPGMA, naive minimum search | $O(n^3)$ | $O(n^2)$ |
| [[Neighbor Joining]] (no clock), naive | $O(n^3)$ | $O(n^2)$ |
| Computing $D$ from an alignment of length $L$ | $O(n^2 L)$ | $O(n^2)$ |

## Implementation

Standard library; the tree is built as a Newick string ([[Newick Format]]) with branch lengths, and a merge log records each pair, its distance and the node height. `three_point_violations` tests the clock on the input.

```python
def upgma(D, names):
    """UPGMA on a symmetric distance matrix D (list of lists).
    Returns the rooted tree in Newick (branch lengths = height differences) and the merge log."""
    n = len(names)
    clusters = {i: (names[i], 1, 0.0, names[i]) for i in range(n)}  # id -> (newick, size, height, leaves)
    dist = {(i, j): D[i][j] for i in range(n) for j in range(i + 1, n)}   # keys (i, j), i < j
    log = []
    for new in range(n, 2 * n - 1):
        (a, b), dab = min(dist.items(), key=lambda kv: (kv[1], kv[0]))     # closest pair, ties by index
        (na, sa, ha, la), (nb, sb, hb, lb) = clusters.pop(a), clusters.pop(b)
        h = dab / 2                                                     # node height: half the distance
        log.append((la, lb, round(dab, 3), round(h, 3)))
        for c in clusters:                                              # average-linkage update
            dac, dbc = dist.pop((min(a, c), max(a, c))), dist.pop((min(b, c), max(b, c)))
            dist[(c, new)] = (sa * dac + sb * dbc) / (sa + sb)
        del dist[(a, b)]
        clusters[new] = (f"({na}:{h - ha:.4g},{nb}:{h - hb:.4g})", sa + sb, h, la + lb)
    return clusters[2 * n - 2][0] + ";", log


def three_point_violations(D, names, tol=1e-9):
    """Triples whose two largest distances differ: the matrix is not ultrametric there."""
    n, bad = len(names), []
    for i in range(n):
        for j in range(i + 1, n):
            for k in range(j + 1, n):
                s = sorted([D[i][j], D[i][k], D[j][k]])
                if s[2] - s[1] > tol:
                    bad.append(names[i] + names[j] + names[k])
    return bad


NAMES = "ABCDE"
D_TOY = [[0, 7, 4, 5, 7],       # invented additive distances, from a tree without a clock
         [7, 0, 9, 10, 12],
         [4, 9, 0, 5, 7],
         [5, 10, 5, 0, 6],
         [7, 12, 7, 6, 0]]
newick, log = upgma(D_TOY, NAMES)
for step in log:
    print(step)
print(newick)
print(len(three_point_violations(D_TOY, NAMES)), "of 10 triples violate the clock")
```

```text
('A', 'C', 4, 2.0)
('D', 'AC', 5.0, 2.5)
('E', 'DAC', 6.667, 3.333)
('B', 'EDAC', 9.5, 4.75)
(B:4.75,(E:3.333,(D:2.5,(A:2,C:2):0.5):0.8333):1.417);
8 of 10 triples violate the clock
```

## Worked example

> [!example] UPGMA on distances from a tree without a clock (invented)
> The matrix `D_TOY` is the set of path lengths of the unrooted tree on the left of the figure: cherries $\{A, B\}$ and $\{D, E\}$, with $B$ on a long branch (length 6). It is **additive** but far from ultrametric.
>
> | | A | B | C | D | E |
> |---|---|---|---|---|---|
> | A | 0 | 7 | 4 | 5 | 7 |
> | B | | 0 | 9 | 10 | 12 |
> | C | | | 0 | 5 | 7 |
> | D | | | | 0 | 6 |
>
> 1. **Smallest entry** $d(A, C) = 4$: node $AC$ at height 2. Updates: $d(AC, B) = (7 + 9)/2 = 8$, $d(AC, D) = (5 + 5)/2 = 5$, $d(AC, E) = (7 + 7)/2 = 7$.
> 2. **Remaining** $\{8, 5, 7, d(B,D) = 10, d(B,E) = 12, d(D,E) = 6\}$: merge $AC$ with $D$ at height 2.5. Updates with weights 2 and 1: $d(ACD, B) = (2 \times 8 + 10)/3 = 8.667$, $d(ACD, E) = (2 \times 7 + 6)/3 = 6.667$.
> 3. **Remaining** $\{8.667, 6.667, 12\}$: merge $ACD$ with $E$ at height 3.333; $d(ACDE, B) = (3 \times 8.667 + 12)/4 = 9.5$.
> 4. **Root** at height 4.75, joining $B$ last.
>
> Branch lengths are height differences, for example $2.5 - 2 = 0.5$ from node $ACD$ to node $AC$. UPGMA returns $((((A, C), D), E), B)$: neither true cherry is found, and the fast lineage $B$ is pushed to the root, as if it were an outgroup. [[Neighbor Joining]] recovers the true tree from the same matrix.

![[upgma-vs-nj-non-clock-tree.svg]]

## Limitations

> [!warning] The clock is an assumption, not an output
> UPGMA always returns an ultrametric tree, so it always looks like a clock tree. When rates differ between lineages, the closest pair may not be sisters, and fast lineages are drawn toward the root.[^durbin][^compeau] Test the clock first (Advanced) or use [[Neighbor Joining]].

> [!warning] The root is assumed, not inferred
> The root comes from the clock: it is where equal heights put it. With rate variation that position is meaningless; root a non-clock tree with an outgroup or the midpoint instead ([[Tree Rooting]]).

> [!warning] Garbage distances, garbage tree
> Uncorrected p-distances saturate ([[Evolutionary Distance]]) and compress long distances, which distorts the heights and can change the merge order. Use a corrected distance and check that no pair is saturated (an infinite JC69 or K80 distance).

> [!warning] Ties and greed
> A merge is never undone ([[Greedy Algorithm]]). With tied distances, the tie-breaking rule (here, the smallest indices) decides the topology, so a tree built from integer-valued toy matrices can change with the input order.

## Variants and successors

- **Other linkages** (single, complete, Ward) give other dendrograms, but only average linkage has the "average over original pairs" meaning used for phylogenies ([[Hierarchical Clustering#Variants and successors]]).
- **[[Neighbor Joining]]** drops the clock: it corrects each distance by the net divergence of the two taxa and returns an unrooted additive tree.[^compeau]
- **[[Additive Phylogeny]]** reconstructs any additive matrix exactly, and likelihood methods can impose a clock as an explicit, testable constraint ([[Molecular Clock]]).[^felsenstein]

## Advanced (L3)

**Testing the clock before trusting UPGMA.** Two checks need only the distance matrix:

- **Three-point condition.** An ultrametric matrix has, in every triple, its two largest distances equal; `three_point_violations` lists the triples that fail (8 of 10 for `D_TOY`). With real, noisy distances the condition never holds exactly, so the question becomes whether the deviations are larger than sampling error ([[Molecular Clock]]).
- **Relative rates.** With an outgroup $O$ outside the clade of $X$ and $Y$, and additive distances, $d(X, O) - d(Y, O)$ is the difference between the paths from the common ancestor of $X$ and $Y$ to the two leaves. Under a clock it is 0.

```python
D_CLOCK = [[0, 2, 6, 10],       # invented ultrametric distances (a clock holds)
           [2, 0, 6, 10],
           [6, 6, 0, 10],
           [10, 10, 10, 0]]
print(upgma(D_CLOCK, "WXYZ")[0], three_point_violations(D_CLOCK, "WXYZ"))
print("B - A relative to outgroup C:", D_TOY[1][2] - D_TOY[0][2])
```

```text
(Z:5,(Y:3,(W:1,X:1):2):2); []
B - A relative to outgroup C: 5
```

On the clock matrix the tree is exact and every root-to-leaf path has length 5. In `D_TOY`, $B$ has 5 more units of change than its sister $A$ since they split: exactly the difference of their branch lengths, $6 - 1$.

**UPGMA as a projection.** Since UPGMA's output distances $t_{ij}$ are ultrametric, the method replaces $D$ by an ultrametric that is close to it in an average-linkage sense; the [[Hierarchical Clustering#Advanced (L3)|cophenetic correlation]] between $D$ and $t$ measures the distortion. A low value on sequence distances is a sign that the clock fails.

## Exercises

> [!question] Exercise 1 (L2)
> Run UPGMA by hand on `D_CLOCK` (taxa W, X, Y, Z above). Give each merge height, the branch lengths and the Newick tree, and check that the matrix is ultrametric.

> [!success]- Solution
> Merge $W, X$ at height $2/2 = 1$; $d(WX, Y) = 6$, $d(WX, Z) = 10$. Merge $WX$ with $Y$ at 3; $d(WXY, Z) = (2 \times 10 + 10)/3 = 10$. Root at 5. Branches: $W$ and $X$ 1, $WX$ to its parent $3 - 1 = 2$, $Y$ 3, $WXY$ to the root $5 - 3 = 2$, $Z$ 5: `(Z:5,(Y:3,(W:1,X:1):2):2);`. Every triple has its two largest distances equal (for example $W, X, Y$: 2, 6, 6), so the matrix is ultrametric and the tree is exact.

> [!question] Exercise 2 (L2)
> A clock tree $((A{:}1, B{:}1){:}1, C{:}2)$ is perturbed by lengthening the terminal branch of $A$ to $a > 1$. For which values of $a$ does UPGMA still join $A$ and $B$ first?

> [!success]- Solution
> Distances: $d(A, B) = a + 1$, $d(A, C) = a + 3$, $d(B, C) = 1 + 1 + 2 = 4$. UPGMA joins the minimum. $d(A, B) < d(A, C)$ always; $d(A, B) < d(B, C)$ iff $a < 3$. For $a > 3$ it joins $B$ with $C$, a wrong cherry. Here $A$ must evolve more than 3 times faster than $B$ before the topology breaks, but in larger trees, where sister taxa are often much closer than the other taxa, a small rate difference can be enough (Exercise 3).

> [!question] Exercise 3 (L3, Python)
> Generate 200 random 8-taxon clock trees (ultrametric matrices). Check that UPGMA recovers their clades, then add $x$ to every distance involving leaf `a` (a longer terminal branch) and count how often the clades change, for $x = 0, 0.5, 1, 2, 4$.

> [!success]- Solution
> ```python
> import random
>
>
> def random_clock_tree(n, rng):
>     """Random ultrametric matrix: merge random clusters at increasing heights (a strict clock)."""
>     clusters, height = [[i] for i in range(n)], 0.0
>     D = [[0.0] * n for _ in range(n)]
>     while len(clusters) > 1:
>         a, b = rng.sample(range(len(clusters)), 2)
>         height += rng.uniform(0.1, 1.0)
>         for i in clusters[a]:
>             for j in clusters[b]:
>                 D[i][j] = D[j][i] = 2 * height          # leaf-to-leaf distance = twice the merge height
>         clusters[a] += clusters[b]
>         del clusters[b]
>     return D
>
>
> def clades(D, names):
>     """Leaf sets of the UPGMA clusters (the rooted topology)."""
>     return {"".join(sorted(x + y)) for x, y, _, _ in upgma(D, names)[1]}
>
>
> rng = random.Random(7)
> names = "abcdefgh"
> for extra in (0.0, 0.5, 1.0, 2.0, 4.0):
>     changed = 0
>     for _ in range(200):
>         D = random_clock_tree(8, rng)
>         truth = clades(D, names)
>         fast = [[D[i][j] + extra * ((i == 0) + (j == 0)) * (i != j) for j in range(8)] for i in range(8)]
>         changed += clades(fast, names) != truth
>     print(f"leaf a sped up by {extra}: topology changed in {changed}/200")
> ```
> ```text
> leaf a sped up by 0.0: topology changed in 0/200
> leaf a sped up by 0.5: topology changed in 24/200
> leaf a sped up by 1.0: topology changed in 49/200
> leaf a sped up by 2.0: topology changed in 123/200
> leaf a sped up by 4.0: topology changed in 185/200
> ```
> With a perfect clock UPGMA is always right (the exactness argument). Successive merge heights differ by 0.55 on average, so distances step up by about 1.1 between merges; lengthening one terminal branch by 0.5, half of that step, already changes 12 % of the trees, and the damage grows with the rate difference.

> [!question] Exercise 4 (L3)
> Prove the first step of the exactness argument: in an ultrametric matrix, if $d(i, j)$ is minimal, then no leaf $k$ separates $i$ from $j$ (that is, $i$ and $j$ are sisters, or $k$ is tied with them).

> [!success]- Solution
> Suppose $k$ lies inside the smallest clade containing $i$ and $j$ but is not their sister group, so that $k$ is closer to one of them, say $\operatorname{lca}(i, k)$ is below $\operatorname{lca}(i, j)$. Then $d(i, k) = 2h(\operatorname{lca}(i, k)) < 2h(\operatorname{lca}(i, j)) = d(i, j)$, contradicting minimality. Hence the minimal pair is a cherry, or the heights are tied and the tie gives an equally valid resolution of a multifurcation. With additive but non-ultrametric distances the step fails: in `D_TOY`, $d(A, C) = 4 < d(A, B) = 7$ although $A$ and $B$ are sisters, because $d$ is no longer twice a height.

## Mastery checklist

- [ ] 1 Recognized: I can say what UPGMA outputs (a rooted ultrametric tree) and what it assumes (a molecular clock).
- [ ] 2 Understood: I can explain heights as half distances, the average-linkage update, and why the closest pair need not be sisters without a clock.
- [ ] 3 Practiced: I can run UPGMA by hand on a 5 × 5 matrix, implement it with Newick output, and test the three-point condition.
- [ ] 4 Applied: in [[08-phylogenetic-engine]], I built UPGMA and NJ trees from K80 distances of a real alignment and explained where they differ.
- [ ] 5 Explained: I can prove UPGMA exact on ultrametric data, show how it fails on additive data, and say when a clock-constrained method is still the right choice.

## References

[^durbin]: [[Biological Sequence Analysis (Durbin)]], ch. 7 "Building phylogenetic trees" (UPGMA and the molecular clock).
[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "Which Animal Gave Us SARS?" (distance matrices, additive and ultrametric trees, UPGMA, neighbor joining).
[^felsenstein]: [[Inferring Phylogenies (Felsenstein)]], distance matrix methods and the molecular clock.
