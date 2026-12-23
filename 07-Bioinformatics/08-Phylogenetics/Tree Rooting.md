---
aliases:
  - Rooting
  - Outgroup Rooting
  - Midpoint Rooting
  - Enracinement
tags:
  - type/concept
  - domain/bioinformatics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Phylogenetic Tree]]"
  - "[[Tree (Graph Theory)]]"
  - "[[Common Descent]]"
related:
  - "[[Newick Format]]"
  - "[[UPGMA]]"
  - "[[Neighbor Joining]]"
  - "[[Molecular Clock]]"
  - "[[Long-Branch Attraction]]"
  - "[[Nucleotide Substitution Model]]"
  - "[[Paralog]]"
  - "[[Tree of Life]]"
projects:
  - "[[08-phylogenetic-engine]]"
sources:
  - "[[Inferring Phylogenies (Felsenstein)]]"
  - "[[Molecular Evolution (Yang)]]"
  - "[[Felsenstein 1981 - Evolutionary Trees from DNA Sequences]]"
  - "[[PHYLIP]]"
  - "[[Evolution (Futuyma)]]"
---

# Tree Rooting

> [!abstract]
> Most tree-building methods say which taxa group together but not which way time flows; rooting adds that direction by placing the common ancestor of all taxa on one branch, using an outgroup, the midpoint of the tree or a molecular clock.

## Definition

**Rooting** an unrooted [[Phylogenetic Tree]] means choosing the point, on one of its branches, that represents the most recent common ancestor of all the taxa; every branch is then oriented from that root toward the leaves.[^fels][^yang] The three standard ways to choose it are an **outgroup** (taxa known from other evidence to lie outside the group of interest), the **midpoint** of the longest leaf-to-leaf path, and a **molecular clock** (equal root-to-leaf distances).[^fels][^yang]

## Why it matters

- **Programs return unrooted trees.** Distance methods such as [[Neighbor Joining]], parsimony and likelihood under the usual models give unrooted trees; the root printed in a [[Newick Format|Newick]] file is then an arbitrary place where the tree was cut open for writing.[^fels][^phylip]
- **Interpretation depends on the root.** Clades, sister groups, the order of divergences, ancestral states and the direction of character change ("A became G" or "G became A") exist only once a root is chosen.[^fels][^futuyma]
- **Lab use.** [[08-phylogenetic-engine]] outputs a rooted tree from [[UPGMA]] (rooted by its clock assumption) and an unrooted one from neighbor joining, which the user must root before reading clades.

## Core (L2)

### What a root adds, and what it does not

An unrooted binary tree on $n$ leaves has $2n - 3$ branches, so it can be rooted in $2n - 3$ ways, each giving a different rooted tree ([[Tree (Graph Theory)#Binary trees: two conventions]]).[^fels] Each internal branch defines a **split** of the leaves into two sets; rooting turns every split into a clade, the side that does not contain the root.

![[tree-rooting-outgroup-vs-midpoint.svg]]

*One invented unrooted tree (the one in the code below) rooted in two places. Both rooted trees contain the same splits AB | CDO and CD | ABO, but their clades differ.*

| Unchanged by rooting | Changed by rooting |
|---|---|
| Splits (bipartitions), unrooted topology | Clades and monophyly |
| Branch lengths and patristic distances | Sister groups, "which lineage diverged first" |
| Likelihood under reversible models, parsimony score | Ancestral nodes, direction of each character change |

### Why the data rarely locate the root

Under a time-reversible substitution model, moving the root along the tree does not change the likelihood: Felsenstein's **pulley principle** ([[Nucleotide Substitution Model]], derivation in Mathematical representation).[^f81][^yang] Parsimony scores do not depend on the root either, and distances define an unrooted tree.[^fels] The root is therefore extra information, brought in by one of three assumptions.

### Outgroup rooting

Add one or more **outgroup** taxa, known from independent evidence (fossils, morphology, earlier analyses) to have diverged before the **ingroup** radiated, and put the root on the branch joining outgroup and ingroup.[^fels][^futuyma] The ingroup is then monophyletic by construction: the method assumes it, it does not test it.

Choosing the outgroup is a trade-off.[^fels]

- **Too close**: it may actually belong inside the ingroup, and the root lands in the wrong place.
- **Too distant**: its long branch carries little signal about where it attaches and tends to join the longest ingroup branch ([[Long-Branch Attraction]]).
- **Several outgroups**, themselves forming a clade, make the attachment point better supported.

### Midpoint rooting

Place the root halfway along the longest path between two leaves.[^fels] This assumes that the two most distant leaves accumulated substitutions at the same rate since the root, a local clock. When one lineage evolves faster, the midpoint slides into that lineage: in the figure, lineage D (branch length 0.80) pulls the midpoint 0.525 below D, and the rooted tree puts the outgroup O inside the ingroup.

### Clock rooting

If all lineages evolve at the same rate, every leaf lies at the same distance from the root, and the tree's lengths fix the root. [[UPGMA]] builds such ultrametric trees directly; clock models in likelihood and Bayesian dating estimate the root together with the tree ([[Molecular Clock]]).[^yang] The price is the clock assumption itself, which real data often violate.

## Advanced (L3)

- **Rooting is an inference.** Different outgroups or models can move the root; checking the root with several outgroups, and reporting the support of the branch carrying it, is good practice.[^fels]
- **Non-reversible models.** The pulley principle relies on reversibility: under a non-reversible model the likelihood depends on the root position (Exercise 5), so the data carry some information about it in principle, at the cost of more parameters.[^yang]
- **Rooting with paralogs.** When a gene duplicated before the common ancestor of all the taxa studied, each copy is an outgroup for the tree of the other copy ([[Paralog]], [[Gene Duplication]]). There is no outgroup to the whole [[Tree of Life]], and the position of its root remains a research question.[^futuyma]

## Mathematical representation

- **Rooting**: let $T = (V, E, \ell)$ be an unrooted tree on leaf set $X$ with branch lengths $\ell$. Rooting at distance $a \in [0, \ell(e)]$ from $u$ on the edge $e = \{u, v\}$ inserts a vertex $\rho$ and replaces $e$ by $\{\rho, u\}$ of length $a$ and $\{\rho, v\}$ of length $\ell(e) - a$. The clades are $\mathcal{H}_\rho = \{X_f : f \in E\} \cup \{X\}$, where $X_f$ is the set of leaves on the side of edge $f$ away from $\rho$.
- **Midpoint**: with $(i^*, j^*) = \arg\max_{i, j} d_T(i, j)$ and $D = d_T(i^*, j^*)$, the root is the point of the path $i^* \to j^*$ at distance $D/2$ from $i^*$. It is the point that minimizes the largest root-to-leaf distance (the centre of the tree), and that maximum equals $D/2$.
- **Pulley principle**: for two leaves with states $x$ and $y$ and a root at distances $a$ and $b$ from them, with stationary frequencies $\pi$ and transition probabilities $P(t)$,
$$P(x, y) = \sum_z \pi_z P_{zx}(a) P_{zy}(b) = \pi_x \sum_z P_{xz}(a) P_{zy}(b) = \pi_x P_{xy}(a + b),$$
using reversibility $\pi_z P_{zx}(a) = \pi_x P_{xz}(a)$ and then Chapman-Kolmogorov. The probability depends on $a + b$ only: sliding the root along the path changes nothing. Applied branch by branch, the same argument shows that the likelihood of a whole tree is root-independent.[^f81]
  > [!tip] In plain words
  > The chance of seeing $x$ and $y$, added up over all the possible ancestors $z$. Because the model looks the same run backward, climbing from $x$ to the ancestor and going down to $y$ is one single walk of length $a + b$.

## Computational representation

The unrooted tree is an adjacency map; removing one edge splits the vertices into two components, which gives both the splits and, once a root edge is chosen, the clades.

```python
from itertools import combinations

# Invented unrooted tree: O is the outgroup, D a fast-evolving ingroup lineage
EDGES = {("O", "u"): 0.20, ("u", "v"): 0.05, ("u", "w"): 0.05, ("v", "A"): 0.10,
         ("v", "B"): 0.12, ("w", "C"): 0.10, ("w", "D"): 0.80}
TAXA = {"O", "A", "B", "C", "D"}
ADJ: dict[str, dict[str, float]] = {}
for (a, b), length in EDGES.items():
    ADJ.setdefault(a, {})[b] = length
    ADJ.setdefault(b, {})[a] = length

def component(x: str, y: str) -> set:
    """Vertices reached from y without crossing the edge x-y."""
    stack, seen = [y], {x, y}
    while stack:
        for nxt in ADJ[stack.pop()]:
            if nxt not in seen:
                seen.add(nxt)
                stack.append(nxt)
    return seen - {x}

def path(a: str, b: str) -> list:
    """The unique path between two vertices of a tree."""
    if a == b:
        return [a]
    nxt = next(n for n in ADJ[a] if b in component(a, n))
    return [a] + path(nxt, b)

def path_length(p: list) -> float:
    return round(sum(ADJ[x][y] for x, y in zip(p, p[1:])), 6)

def splits() -> set:
    """Root-independent content of the tree: the leaf bipartitions of its internal edges."""
    out = set()
    for x, y in EDGES:
        side = frozenset(component(x, y) & TAXA)
        if 1 < len(side) < len(TAXA) - 1:
            out.add(frozenset({side, frozenset(TAXA - side)}))
    return out

def clades_if_rooted_on(edge: tuple) -> list:
    """Root on edge (a, b): every other edge points away from the root, its far side is a clade."""
    a, b = edge
    out = [component(b, a) & TAXA, component(a, b) & TAXA]   # the two sides of the root
    for x, y in EDGES:
        if {x, y} == set(edge):
            continue
        far = component(x, y) if a not in component(x, y) else component(y, x)
        out.append(far & TAXA)
    return sorted(("".join(sorted(c)) for c in out if len(c) > 1), key=len)

def midpoint() -> tuple:
    """Root position halfway along the longest leaf-to-leaf path: (edge, distance from its first vertex)."""
    i, j = max(combinations(sorted(TAXA), 2), key=lambda pair: path_length(path(*pair)))
    p = path(i, j)
    half, walked = path_length(p) / 2, 0.0
    for x, y in zip(p, p[1:]):
        if walked + ADJ[x][y] >= half:
            return (i, j, path_length(p)), (x, y), round(half - walked, 6)
        walked += ADJ[x][y]

print(sorted(sorted("".join(sorted(s)) for s in split) for split in splits()))
print("outgroup root on O-u:", clades_if_rooted_on(("O", "u")))
longest, edge, offset = midpoint()
print("longest path:", longest, "midpoint on", edge, "at", offset, "from", edge[0])
print("midpoint root:", clades_if_rooted_on(edge))
```

Output:

```text
[['AB', 'CDO'], ['ABO', 'CD']]
outgroup root on O-u: ['AB', 'CD', 'ABCD']
longest path: ('D', 'O', 1.05) midpoint on ('D', 'w') at 0.525 from D
midpoint root: ['AB', 'ABO', 'ABCO']
```

## Worked example

> [!example] Outgroup against midpoint on the invented tree
> 1. **Splits.** The internal branches give AB | CDO and CD | ABO, whatever the root.
> 2. **Outgroup root.** With O as outgroup, the root goes on branch O-u. Clades: {A, B}, {C, D} and the ingroup {A, B, C, D}; C and D are sisters.
> 3. **Longest path.** D to O: $0.80 + 0.05 + 0.20 = 1.05$ substitutions per site; half is 0.525.
> 4. **Midpoint root.** Walking 0.525 from D stays inside D's own branch (length 0.80). Clades: {A, B}, {O, A, B}, {O, A, B, C}: {C, D} disappears and the outgroup becomes the sister of A and B.
> 5. **Diagnosis.** Root-to-tip lengths under the outgroup root are uneven (D is far from the others): the rate of lineage D violates the equal-rate assumption of midpoint rooting. With an outgroup trusted from independent evidence, the outgroup root is the one to report.

## Common misconceptions

> [!warning] "The root printed in the Newick file is the biological root"
> An unrooted tree is written by rooting it arbitrarily; the file does not say whether its root means anything.[^phylip] Check how the tree was built before reading clades from it ([[Newick Format]]).

> [!warning] "The outgroup is the ancestor of the ingroup"
> The outgroup is a present-day relative that diverged earlier: it shares an ancestor with the ingroup, it is not that ancestor. It can be as modified as any ingroup taxon.

> [!warning] "Midpoint rooting is assumption-free"
> It assumes equal rates along the two longest root-to-leaf paths. One fast-evolving lineage is enough to move the root into it (Worked example).

> [!warning] "Rerooting changes the tree that was inferred"
> Rerooting changes neither the unrooted topology nor the branch lengths, nor the likelihood under a reversible model. It changes the interpretation: clades, ancestors and the direction of change.[^f81][^fels]

## Exercises

> [!question] Exercise 1 (L2)
> An unrooted binary tree has 6 leaves. How many rooted trees can be obtained from it? Do they all have different sets of clades?

> [!success]- Solution
> It has $2 \times 6 - 3 = 9$ branches, hence 9 rootings. They all differ: the clade sets differ because each rooting turns a different side of some split into a clade (and the two root sides of the root branch become clades). Over all 105 unrooted trees on 6 leaves, this gives the $105 \times 9 = 945$ rooted trees.

> [!question] Exercise 2 (L2)
> The unrooted tree `((A,B),C,(D,E));` is rooted with E as outgroup. Write the rooted tree in Newick and list its clades.

> [!success]- Solution
> The root goes on the branch to E. Its other side contains D and the rest: `(E,(D,((A,B),C)));`. Clades (beyond single leaves): {A, B}, {A, B, C} and {A, B, C, D}. The split DE | ABC became the clade {A, B, C}: the side away from the root.

> [!question] Exercise 3 (L2, Python)
> Change the invented tree so that D's branch is 0.15 and O's branch 0.30 (lineage D no longer fast). Where does the midpoint root fall now, and does it agree with the outgroup root?

> [!success]- Solution
> ```python
> def set_length(a: str, b: str, value: float) -> None:
>     key = (a, b) if (a, b) in EDGES else (b, a)
>     EDGES[key] = ADJ[a][b] = ADJ[b][a] = value
>
> set_length("w", "D", 0.15)
> set_length("O", "u", 0.30)
> longest, edge, offset = midpoint()
> print("longest path:", longest, "midpoint on", edge, "at", offset, "from", edge[0])
> print("midpoint root:", clades_if_rooted_on(edge))
> # longest path: ('D', 'O', 0.5) midpoint on ('u', 'O') at 0.05 from u
> # midpoint root: ['AB', 'CD', 'ABCD']
> ```
>
> The midpoint now falls on the outgroup branch, 0.25 from O, and gives the same clades as outgroup rooting. Midpoint and outgroup roots agree when rates are similar; disagreement between them is a warning sign of rate variation.

> [!question] Exercise 4 (L3)
> Using the pulley identity in Mathematical representation, explain why a likelihood program working with a reversible model can return an unrooted tree without losing anything, and what extra assumption a rooted output requires.

> [!success]- Solution
> For any branch path, $\sum_z \pi_z P_{zx}(a)P_{zy}(b) = \pi_x P_{xy}(a + b)$: only the total length matters. Applied to the branch carrying the root in a full tree, the likelihood is the same for every root position, so the root is not estimable and the program reports the unrooted tree. A rooted output needs an assumption that breaks this symmetry: an outgroup, a clock (equal root-to-leaf lengths), or a non-reversible model.

> [!question] Exercise 5 (L3, Python)
> Check the pulley principle numerically for JC69 and show that it fails for an invented non-reversible model in which A→C→G→T→A substitutions (rate 0.9) are favoured over the reverse cycle (rate 0.1). Use `scipy.linalg.expm` for $P(t) = e^{Qt}$ ([[Matrix Exponential]]).

> [!success]- Solution
> ```python
> import numpy as np
> from scipy.linalg import expm
>
> PI = np.full(4, 0.25)
> Q_JC = (np.ones((4, 4)) - 4 * np.eye(4)) / 3        # JC69, 1 expected substitution per unit time
> Q_CYC = np.zeros((4, 4))                             # invented non-reversible model
> for i in range(4):
>     Q_CYC[i, (i + 1) % 4], Q_CYC[i, (i - 1) % 4] = 0.9, 0.1
> np.fill_diagonal(Q_CYC, -Q_CYC.sum(axis=1))
>
> def pair_probs(Q, a, b):
>     """Joint P(x, y) of two leaves whose root lies a above x and b above y."""
>     return expm(Q * a).T @ np.diag(PI) @ expm(Q * b)
>
> for name, Q in (("JC69", Q_JC), ("cyclic", Q_CYC)):
>     ref = pair_probs(Q, 0.3, 0.3)
>     print(name, [float(np.abs(pair_probs(Q, a, 0.6 - a) - ref).max().round(6)) for a in (0.0, 0.1, 0.5)])
> # JC69 [0.0, 0.0, 0.0]
> # cyclic [0.031679, 0.02158, 0.02158]
> ```
>
> Both models have uniform stationary frequencies (each column of `Q_CYC` sums to 0), but only JC69 satisfies $\pi_i q_{ij} = \pi_j q_{ji}$. For JC69 the joint probabilities are identical wherever the root sits on the path of length 0.6; for the cyclic model they change by up to 0.03, so the data contain information about the root.

## Mastery checklist

- [ ] 1 Recognized: I can say what rooting adds to an unrooted tree and name outgroup, midpoint and clock rooting.
- [ ] 2 Understood: I can list what rooting changes (clades, ancestors, direction) and what it does not (splits, lengths, likelihood), and explain why reversible models cannot find the root.
- [ ] 3 Practiced: I can root a tree on an outgroup or at its midpoint in code and list the resulting clades.
- [ ] 4 Applied: in [[08-phylogenetic-engine]], I root neighbor-joining trees with a justified outgroup and compare with the midpoint root.
- [ ] 5 Explained: I can teach how outgroup choice and rate variation move the root, prove the pulley principle and say when the root of a tree is itself uncertain.

## References

[^fels]: [[Inferring Phylogenies (Felsenstein)]], treatment of rooted and unrooted trees, outgroup and midpoint rooting, and the root-independence of parsimony and reversible likelihood; chapter numbers not verified.
[^yang]: [[Molecular Evolution (Yang)]], rooted and unrooted trees, rooting by outgroup and molecular clock, reversible substitution models and clock dating.
[^f81]: [[Felsenstein 1981 - Evolutionary Trees from DNA Sequences]], *J Mol Evol* 17(6):368-376 (the pulley principle for reversible models).
[^phylip]: [[PHYLIP]], "The Newick tree format" (arbitrary rooting of unrooted trees).
[^futuyma]: [[Evolution (Futuyma)]], 5th ed. (2023), phylogenetic inference with outgroups and the root of the tree of life; chapter numbers not verified.
