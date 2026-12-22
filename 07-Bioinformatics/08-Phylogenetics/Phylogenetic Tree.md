---
aliases:
  - Phylogeny
  - Evolutionary Tree
  - Phylogram
  - Cladogram
  - Arbre phylogénétique
tags:
  - type/concept
  - domain/bioinformatics
  - domain/biology
  - domain/mathematics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Evolution]]"
  - "[[Common Descent]]"
  - "[[Tree of Life]]"
  - "[[Tree (Graph Theory)]]"
  - "[[Tree (Data Structure)]]"
related:
  - "[[Tree Rooting]]"
  - "[[Newick Format]]"
  - "[[Evolutionary Distance]]"
  - "[[Sequence Homology]]"
  - "[[Ortholog]]"
  - "[[Paralog]]"
  - "[[UPGMA]]"
  - "[[Neighbor Joining]]"
  - "[[Maximum Parsimony]]"
  - "[[Phylogenetic Tree Search]]"
  - "[[Robinson-Foulds Distance]]"
  - "[[Phylogenetic Network]]"
projects:
  - "[[08-phylogenetic-engine]]"
  - "[[bio-algorithms]]"
  - "[[bio-visualization]]"
sources:
  - "[[Inferring Phylogenies (Felsenstein)]]"
  - "[[Molecular Evolution (Yang)]]"
  - "[[Biology 2e (OpenStax)]]"
  - "[[Evolution (Futuyma)]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[MIT 6.047 - Computational Biology]]"
  - "[[Felsenstein 1985 - Confidence Limits on Phylogenies - An Approach Using the Bootstrap]]"
---

# Phylogenetic Tree

> [!abstract]
> A phylogenetic tree is a hypothesis about who shares a more recent common ancestor with whom: leaves are sampled sequences or taxa, internal nodes are inferred ancestors, and branch lengths measure how much evolution happened along each lineage.

## Definition

A **phylogenetic tree** is a tree ([[Tree (Graph Theory)]]) whose **leaves** (tips) are observed taxa or sequences, whose **internal nodes** are their inferred common ancestors, and whose **branches** (edges) are lineages; in a **rooted** tree one node, the **root**, is the common ancestor of all the leaves and gives every branch a direction in time.[^compeau][^os20][^fels] The branching pattern alone is the **topology**; a tree may also carry **branch lengths**, usually expected substitutions per site.[^fels][^yang]

## Why it matters

- **Output of every phylogeny program.** Distance, parsimony, likelihood and Bayesian methods all return a tree, written as [[Newick Format]]; reading it correctly is the first step of any comparative analysis ([[08-phylogenetic-engine]], [[bio-visualization]]).[^durbin][^fels]
- **Frame for comparison.** Orthology inference ([[Ortholog]], [[Paralog]]), ancestral reconstruction, rate estimates and dating all condition on a tree.[^yang]
- **Search problem.** The number of topologies explodes with the number of taxa, which is why programs search tree space heuristically ([[Phylogenetic Tree Search]]).[^fels]

## Core (L2)

### Reading a tree

![[phylogenetic-tree-anatomy.svg]]

*Invented tree, the same as in the code below. Only horizontal distances carry information.*

- **Relatedness is read from common ancestors.** Two leaves are more closely related to each other than to a third if they share a more recent common ancestor (MRCA). C is closer to E than to B because the MRCA of C and E (n2) is more recent than the MRCA of C and B (the root).[^os20]
- **Rotation changes nothing.** Swapping the two descendants of any node gives the same tree: the vertical order of the tips is arbitrary, so tips drawn side by side are not necessarily close relatives (here B and C).[^os20]
- **Nodes are inferred.** Internal nodes are hypothetical ancestors reconstructed from the leaves, not sampled organisms; living taxa are all at the tips, and none is "more evolved" than another.[^os20][^compeau]

### Clades

A **clade** is an ancestor together with all of its descendants: in a rooted tree, the set of leaves below one node. A group of taxa that forms a clade is **monophyletic**.[^os20][^futuyma] A group containing an ancestor and only some of its descendants is **paraphyletic** (reptiles without birds is the textbook case); a group whose members do not include their most recent common ancestor, gathered on a shared trait that evolved separately, is **polyphyletic**.[^futuyma] In the figure the clades are {A, B}, {D, E}, {C, D, E} and the whole set; {B, C} and {A, B, C} are not clades.

Clades are nested or disjoint, never partially overlapping: the set of clades is a **hierarchy**, and it determines the rooted topology.

### Branch lengths: three kinds of drawing

| Drawing | Branch lengths mean | Typical source |
|---|---|---|
| Cladogram | nothing: topology only | parsimony consensus, taxonomy figures |
| Phylogram (additive tree) | expected substitutions per site along the branch | distance, likelihood and Bayesian methods |
| Chronogram (ultrametric tree) | time; all leaves equidistant from the root | clock models, dating ([[Molecular Clock]]) |

A branch length of 0.25 means that, along that lineage, a site underwent on average 0.25 substitutions; it is a product of rate and time, which the data alone cannot separate.[^yang][^fels] Under a strict clock every root-to-leaf path has the same length and the tree is **ultrametric**; distance methods such as [[UPGMA]] assume this and [[Neighbor Joining]] does not.[^yang]

### Rooted and unrooted trees

Most reconstruction methods return an **unrooted** tree: it shows which leaves are grouped by each branch, not the direction of time.[^fels] In an unrooted tree there are no clades, only **splits**: removing a branch cuts the leaves into two sets ([[Tree (Graph Theory)#Splits]]). Putting the root on one branch turns the splits on one side into clades; choosing that branch is a separate inference ([[Tree Rooting]]).

### How many topologies?

For $n$ labelled leaves, the number of unrooted binary topologies is $U(n) = (2n-5)!!$ and the number of rooted ones is $R(n) = (2n-3)!!$, where $k!! = k(k-2)(k-4)\cdots 1$ for odd $k$.[^fels] The proof by leaf insertion is in [[Tree (Graph Theory)#Counting binary trees: why tree search is heuristic]].

| Leaves $n$ | Unrooted $(2n-5)!!$ | Rooted $(2n-3)!!$ |
|---:|---:|---:|
| 4 | 3 | 15 |
| 5 | 15 | 105 |
| 10 | 2,027,025 | $3.45 \times 10^{7}$ |
| 20 | $2.22 \times 10^{20}$ | $8.20 \times 10^{21}$ |
| 50 | $2.84 \times 10^{74}$ | $2.75 \times 10^{76}$ |

Exhaustive evaluation is therefore possible only for about a dozen taxa; beyond that, programs search heuristically.[^fels]

### Gene trees and species trees

A tree built from one gene is a **gene tree**: it traces the history of those sequences. It can differ from the **species tree** because of gene duplication and loss, horizontal transfer, or incomplete lineage sorting of ancestral polymorphisms.[^mit6047][^yang] Mixing [[Paralog|paralogs]] into a data set meant to resolve species relationships is a classic way to get a well-supported wrong species tree ([[Gene Tree Reconciliation]], [[Incomplete Lineage Sorting]]).

## Advanced (L3)

- **A tree is an estimate.** Each branch or clade can carry a support value, written as an internal node label in Newick. Felsenstein's bootstrap resamples alignment columns with replacement, rebuilds the tree on each replicate, and reports how often each group recurs ([[Phylogenetic Bootstrap]]); Bayesian programs report posterior probabilities ([[Bayesian Phylogenetics]]).[^fels85][^fels] A support value is a property of the method and data, not the probability that the clade is true.
- **Tree space.** Topologies form a discrete space where neighbours differ by a rearrangement (NNI, SPR, TBR); distances between trees count differing splits ([[Robinson-Foulds Distance]]), and sets of trees are summarized by a [[Consensus Tree]].[^fels]
- **Order of events.** A rooted topology does not order its internal nodes in time. Adding that order gives a **labelled history**; processes that build trees split by split in time, such as the coalescent ([[Coalescent Theory]]), generate labelled histories, and balanced topologies have several of them (Exercise 6).[^yang]
- **When a tree is the wrong model.** Recombination and horizontal transfer give different parts of a genome different trees; a [[Phylogenetic Network]] represents such reticulate histories.[^os20]

## Mathematical representation

- **Rooted tree**: $T = (V, E, \rho)$ with leaf set $L \subset V$ labelled by the taxa $X$ (a bijection $L \to X$), root $\rho$, and every internal node with at least two children (exactly two if **binary**).
- **Branch lengths**: $\ell : E \to \mathbb{R}_{\ge 0}$. The **patristic distance** between leaves $i, j$ is $d_T(i, j) = \sum_{e \in \text{path}(i, j)} \ell(e)$; for depths $h(v)$ measured from the root, $d_T(i, j) = h(i) + h(j) - 2h(\operatorname{mrca}(i, j))$.
- **Clades**: $C(v) = \{\text{leaves descending from } v\}$; the hierarchy $\mathcal{H}(T) = \{C(v) : v \in V\}$ satisfies $A \cap B \in \{\emptyset, A, B\}$ for all $A, B \in \mathcal{H}(T)$ and determines the rooted topology. A set $S \subseteq X$ is monophyletic iff $S \in \mathcal{H}(T)$.
- **Ultrametric**: $h(i) = h(j)$ for all leaves $i, j$.
- **Counts**: $U(n) = (2n-5)!!$, $R(n) = (2n-3)!! = U(n+1)$.

## Computational representation

A tree is a recursive structure ([[Tree (Data Structure)]]): here each node is a tuple `(name, branch length, children)`. Clades, the MRCA and patristic distances follow from root-to-leaf paths.

```python
from math import prod

# Invented rooted tree on five taxa: (name, branch length, children)
TREE = ("root", 0.0, [
    ("n1", 0.10, [("A", 0.20, []), ("B", 0.25, [])]),
    ("n2", 0.05, [("C", 0.30, []),
                  ("n3", 0.15, [("D", 0.10, []), ("E", 0.12, [])])]),
])

def leaves(node) -> frozenset:
    name, _, children = node
    return frozenset({name}) if not children else frozenset().union(*(leaves(c) for c in children))

def clades(node) -> list:
    """Leaf set below every internal node: the clades of a rooted tree."""
    name, _, children = node
    if not children:
        return []
    return [leaves(node)] + [c for child in children for c in clades(child)]

def is_monophyletic(group, tree) -> bool:
    return frozenset(group) in clades(tree)

def lineages(node, path=(), depth=0.0) -> dict:
    """Map each leaf to its path from the root, as (node name, distance from root) pairs."""
    name, length, children = node
    depth += length
    path = path + ((name, round(depth, 6)),)
    if not children:
        return {name: path}
    out = {}
    for child in children:
        out.update(lineages(child, path, depth))
    return out

LIN = lineages(TREE)

def mrca(a: str, b: str) -> tuple:
    """Most recent common ancestor: last node shared by the two root-to-leaf paths."""
    return [x for x, y in zip(LIN[a], LIN[b]) if x == y][-1]

def patristic(a: str, b: str) -> float:
    """Path length between two leaves: the sum of the branch lengths joining them."""
    return round(LIN[a][-1][1] + LIN[b][-1][1] - 2 * mrca(a, b)[1], 6)

def to_newick(node) -> str:
    name, length, children = node
    label = "(" + ",".join(to_newick(c) for c in children) + ")" if children else name
    return label if name == "root" else f"{label}:{length:g}"

print(to_newick(TREE) + ";")
print(sorted("".join(sorted(c)) for c in clades(TREE)))
print(is_monophyletic({"C", "D", "E"}, TREE), is_monophyletic({"B", "C"}, TREE))
print(mrca("C", "E"), patristic("A", "B"), patristic("C", "D"))
print({leaf: path[-1][1] for leaf, path in LIN.items()})
```

Output:

```text
((A:0.2,B:0.25):0.1,(C:0.3,(D:0.1,E:0.12):0.15):0.05);
['AB', 'ABCDE', 'CDE', 'DE']
True False
('n2', 0.05) 0.45 0.55
{'A': 0.3, 'B': 0.35, 'C': 0.35, 'D': 0.3, 'E': 0.32}
```

Counting topologies, then checking the rooted count for four leaves by building every tree (attach each new leaf on every branch or above the root) and comparing canonical strings, in which children are sorted so that rotations compare equal:

```python
def double_factorial(k: int) -> int:
    return prod(range(k, 0, -2)) if k > 0 else 1

def n_unrooted(n: int) -> int:
    """Unrooted binary topologies on n >= 3 labelled leaves: (2n-5)!!."""
    return double_factorial(2 * n - 5)

def n_rooted(n: int) -> int:
    """Rooted binary topologies on n >= 2 labelled leaves: (2n-3)!!."""
    return double_factorial(2 * n - 3)

for n in (3, 4, 5, 6, 10, 20, 50):
    u, r = n_unrooted(n), n_rooted(n)
    print(n, u if u < 10**7 else f"{u:.2e}", r if r < 10**7 else f"{r:.2e}")

def add_leaf(t, leaf):
    """Attach leaf on every branch of rooted binary tree t, and above its root."""
    yield (t, leaf)
    if isinstance(t, tuple):
        left, right = t
        for new in add_leaf(left, leaf):
            yield (new, right)
        for new in add_leaf(right, leaf):
            yield (left, new)

def canonical(t) -> str:
    """Newick string with children sorted, so that rotated drawings compare equal."""
    if isinstance(t, str):
        return t
    a, b = sorted(canonical(x) for x in t)
    return f"({a},{b})"

trees = ["A"]
for leaf in "BCD":
    trees = [new for t in trees for new in add_leaf(t, leaf)]
names = sorted(canonical(t) for t in trees)
print(len(trees), len(set(names)), n_rooted(4))
print(names[:4])
```

Output:

```text
3 1 3
4 3 15
5 15 105
6 105 945
10 2027025 3.45e+07
20 2.22e+20 8.20e+21
50 2.84e+74 2.75e+76
15 15 15
['(((A,B),C),D)', '(((A,B),D),C)', '(((A,C),B),D)', '(((A,C),D),B)']
```

## Worked example

> [!example] Reading the invented tree of the figure
> 1. **Newick.** `((A:0.2,B:0.25):0.1,(C:0.3,(D:0.1,E:0.12):0.15):0.05);` Each pair of parentheses is an internal node; the number after a colon is the length of the branch above that node or leaf.
> 2. **Clades.** {A, B}, {D, E}, {C, D, E} and {A, B, C, D, E}. {C, D, E} is monophyletic; {B, C} is not, because their MRCA, the root, also has A, D and E as descendants.
> 3. **Who is closest to C?** The MRCA of C with D or E is n2; with A or B it is the root. C is equally related to D and E, and more closely to them than to A or B, although C is drawn next to B.
> 4. **Distances.** $d(C, D) = 0.30 + 0.15 + 0.10 = 0.55$ substitutions per site. The smallest distance is D-E (0.22), the largest B-C (0.70).
> 5. **Clock?** Root-to-tip lengths range from 0.30 (A, D) to 0.35 (B, C): the tree is not ultrametric, so lineages evolved at different rates or for different times.

## Common misconceptions

> [!warning] "Tips drawn next to each other are close relatives"
> The vertical order is arbitrary: rotating at any node redraws the tree without changing it. Relatedness is read from the most recent common ancestor only.[^os20]

> [!warning] "The lineage drawn at the top, or with fewest branchings, is primitive"
> All leaves are present-day taxa that have evolved for the same time since the root. A lineage with few branchings ("basal" in a drawing) only has fewer sampled relatives.[^os20]

> [!warning] "A long branch means an old lineage"
> In a phylogram a long branch means many substitutions per site, which can come from a high rate as much as from a long time. Only a chronogram has time on its axis.[^yang]

> [!warning] "Every tree printed by a program is rooted"
> Newick writes every tree with an outermost pair of parentheses, but most methods produce unrooted trees and that root is arbitrary ([[Newick Format]], [[Tree Rooting]]).[^fels]

## Exercises

> [!question] Exercise 1 (L2)
> On the tree of the figure, (a) is {A, B, C} monophyletic? (b) What is the MRCA of B and D? (c) Is C more closely related to D or to B?

> [!success]- Solution
> (a) No: the smallest clade containing A, B and C is the whole tree, which also contains D and E. (b) The root. (c) To D: C and D share n2, a more recent ancestor than the root that C shares with B.

> [!question] Exercise 2 (L2)
> Are `((A,B),(C,(D,E)));` and `((C,(E,D)),(B,A));` the same rooted tree? And `((A,C),(B,(D,E)));`?

> [!success]- Solution
> The first two have the same clades ({A, B}, {D, E}, {C, D, E}): they differ only by rotations, so they are the same tree (their `canonical` strings are equal). The third has clades {A, C} and {B, D, E}, absent from the first: a different topology.

> [!question] Exercise 3 (L2, Python)
> Using `LIN` and `patristic`, print the patristic distance matrix of the tree and test whether it is ultrametric.

> [!success]- Solution
> ```python
> taxa = sorted(LIN)
> for a in taxa:
>     print(a, [patristic(a, b) for b in taxa])
> depths = {leaf: path[-1][1] for leaf, path in LIN.items()}
> print("ultrametric:", max(depths.values()) - min(depths.values()) < 1e-9)
> # A [0.0, 0.45, 0.65, 0.6, 0.62]
> # B [0.45, 0.0, 0.7, 0.65, 0.67]
> # C [0.65, 0.7, 0.0, 0.55, 0.57]
> # D [0.6, 0.65, 0.55, 0.0, 0.22]
> # E [0.62, 0.67, 0.57, 0.22, 0.0]
> # ultrametric: False
> ```
>
> The matrix is additive (it comes from a tree) but not ultrametric: the root-to-tip lengths differ. [[Neighbor Joining]] can recover this tree from the matrix; [[UPGMA]], which assumes equal root-to-tip lengths, need not.

> [!question] Exercise 4 (L2)
> How many rooted and unrooted topologies exist for 6 taxa? A program scores $10^9$ trees per second: how long would it take to score every unrooted tree on 20 taxa?

> [!success]- Solution
> $R(6) = 9!! = 945$ and $U(6) = 7!! = 105$. For 20 taxa, $U(20) = 35!! \approx 2.22 \times 10^{20}$ trees take $2.22 \times 10^{11}$ s, about 7,000 years: exhaustive search is out of the question.

> [!question] Exercise 5 (L3)
> Prove that $R(n) = U(n+1)$ by a bijection, and interpret it in terms of an outgroup.

> [!success]- Solution
> Given an unrooted binary tree on leaves $1, \dots, n, o$, delete leaf $o$ and put the root where its branch was attached: the neighbour of $o$ becomes the root, and its two other branches lead to the rest of the tree, a rooted binary tree on $1, \dots, n$. Conversely, attach a new leaf $o$ by a branch to the root of a rooted tree: the root now has degree 3 and the tree is unrooted. The two maps are inverse, so $R(n) = U(n+1)$, and indeed $(2n-3)!! = (2(n+1)-5)!!$. This is exactly what outgroup rooting does: an unrooted tree containing an outgroup is a rooted tree of the ingroup ([[Tree Rooting]]).

> [!question] Exercise 6 (L3, Python)
> A **labelled history** is a rooted binary topology together with a time order of its internal nodes. Going back in time, the $k$ current lineages merge as one of $\binom{k}{2}$ pairs, until one remains. Count labelled histories for $n = 3, \dots, 7$, compare with $R(n)$, and explain the difference for $n = 4$.

> [!success]- Solution
> ```python
> from math import comb, factorial
>
> def labelled_histories(n: int) -> int:
>     """Rooted binary trees with time-ordered internal nodes: product of C(k, 2) for k = n..2."""
>     return prod(comb(k, 2) for k in range(2, n + 1))
>
> for n in range(3, 8):
>     print(n, labelled_histories(n), factorial(n) * factorial(n - 1) // 2 ** (n - 1), n_rooted(n))
> # 3 3 3 3
> # 4 18 18 15
> # 5 180 180 105
> # 6 2700 2700 945
> # 7 56700 56700 10395
> ```
>
> The product simplifies to $n!(n-1)!/2^{n-1}$. For $n = 4$, the 12 caterpillar topologies like `(((A,B),C),D)` have one order of their internal nodes each, but the 3 balanced ones like `((A,B),(C,D))` have two (either cherry can merge first): $12 + 3 \times 2 = 18$. Tree priors that build trees event by event therefore do not give all topologies the same probability.

## Mastery checklist

- [ ] 1 Recognized: I can name the parts of a tree (leaf, internal node, root, branch, clade) and say what a branch length measures.
- [ ] 2 Understood: I can read relatedness from MRCAs, tell monophyletic, paraphyletic and polyphyletic groups apart, and explain rooted versus unrooted trees and gene versus species trees.
- [ ] 3 Practiced: I can compute clades, MRCAs and patristic distances from a tree in Python and count topologies.
- [ ] 4 Applied: in [[08-phylogenetic-engine]], I read and interpret the trees my code produces, including support values and an arbitrary Newick root.
- [ ] 5 Explained: I can teach why exhaustive tree search fails, why a long branch is not an old lineage, and why a well-supported gene tree can still differ from the species tree.

## References

[^fels]: [[Inferring Phylogenies (Felsenstein)]], treatment of rooted and unrooted trees, branch lengths, the number of possible trees and tree search; chapter numbers not verified.
[^yang]: [[Molecular Evolution (Yang)]], trees and branch lengths in phylogenetic inference, the molecular clock and the coalescent.
[^os20]: [[Biology 2e (OpenStax)]], ch. 20 "Phylogenies and the History of Life" (reading phylogenetic trees, clades and monophyletic groups).
[^futuyma]: [[Evolution (Futuyma)]], 5th ed. (2023), phylogenetic trees and the classification of groups (monophyletic, paraphyletic, polyphyletic); chapter numbers not verified.
[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "Which Animal Gave Us SARS?" (evolutionary trees, leaves as present-day species, internal nodes as ancestors).
[^durbin]: [[Biological Sequence Analysis (Durbin)]], ch. 7 "Building phylogenetic trees".
[^mit6047]: [[MIT 6.047 - Computational Biology]], "Evolution" part: gene trees and species trees.
[^fels85]: [[Felsenstein 1985 - Confidence Limits on Phylogenies - An Approach Using the Bootstrap]], *Evolution* 39(4):783-791.
