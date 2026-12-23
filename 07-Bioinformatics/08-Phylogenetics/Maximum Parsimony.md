---
aliases:
  - MP
  - Parsimony
  - Phylogenetic Parsimony
  - Small Parsimony Problem
  - Large Parsimony Problem
  - Maximum de parcimonie
tags:
  - type/concept
  - domain/bioinformatics
  - domain/biology
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Phylogenetic Tree]]"
  - "[[Multiple Sequence Alignment]]"
  - "[[Tree (Graph Theory)]]"
  - "[[Convergent Evolution]]"
related:
  - "[[Fitch Algorithm]]"
  - "[[Sankoff Algorithm]]"
  - "[[Phylogenetic Tree Search]]"
  - "[[Long-Branch Attraction]]"
  - "[[NP-Completeness]]"
  - "[[Occam's Razor]]"
  - "[[Ancestral Sequence Reconstruction]]"
  - "[[Maximum Likelihood Phylogenetics]]"
  - "[[Neighbor Joining]]"
projects:
  - "[[08-phylogenetic-engine]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Inferring Phylogenies (Felsenstein)]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[Molecular Evolution (Yang)]]"
  - "[[Fitch 1971 - Toward Defining the Course of Evolution - Minimum Change for a Specific Tree Topology]]"
---

# Maximum Parsimony

> [!abstract]
> Maximum parsimony scores a tree by the smallest number of changes of state needed to explain the aligned sequences at its leaves, and prefers the tree with the smallest score; computing the score on one tree is easy (the small problem), finding the best tree is hard (the large problem).

## Definition

The **parsimony score** (or **length**) of a tree for an alignment is the minimum, over all assignments of states to its internal nodes, of the number of branches whose two ends carry different states, summed over the alignment columns. The **maximum parsimony** (MP) criterion chooses the tree, or trees, of minimum score.[^durbin][^felsenstein] The **small parsimony problem** computes the score and an optimal assignment for one given tree; the **large parsimony problem** searches all trees for the minimum.[^durbin]

## Why it matters

- **Character-based.** Parsimony works on alignment columns directly, not on one distance per pair as [[Neighbor Joining]] does, and it returns ancestral states along with the tree ([[Ancestral Sequence Reconstruction]]).
- **No substitution model needed.** It applies to any discrete character, including morphological characters and rare genomic changes for which no rate model is available.[^felsenstein]
- **The template of tree algorithms.** The small problem is a [[Dynamic Programming|dynamic program]] on the tree ([[Fitch Algorithm]], [[Sankoff Algorithm]]), solved in time linear in the number of nodes;[^fitch][^durbin] the large problem is NP-hard ([[NP-Completeness]]) and needs search heuristics ([[Phylogenetic Tree Search]]).[^felsenstein] Likelihood methods reuse both halves of this structure ([[Felsenstein Pruning Algorithm]]).
- **A lesson in failure.** When some branches are long, parsimony can converge on a wrong tree as data accumulate ([[Long-Branch Attraction]]), the classic argument for explicit models.[^felsenstein]

## Core (L2)

### Characters, states and changes

Each column of a [[Multiple Sequence Alignment]] is a **character**, and the bases A, C, G, T are its **states**. Place the sequences at the leaves of a tree and give every internal node a state for the column: each branch whose two ends differ costs one change. A change that makes two lineages look alike without common inheritance is **homoplasy** ([[Convergent Evolution]]): parsimony counts it as an extra change.

### One site, three trees

![[parsimony-informative-site-quartets.svg]]

Four taxa have three unrooted binary trees ([[Phylogenetic Tree]]). The site with $S_1 = S_2 = A$ and $S_3 = S_4 = G$ needs one change on the tree that groups $S_1$ with $S_2$, and two on each of the others: this site **supports** the split $S_1S_2 \mid S_3S_4$.

### The two problems

| | Given | Find | How |
|---|---|---|---|
| Small parsimony | one tree, the alignment | its score and an optimal assignment of internal states | dynamic programming: [[Fitch Algorithm]] (each change costs 1), [[Sankoff Algorithm]] (a cost per type of change)[^fitch][^durbin] |
| Large parsimony | the alignment | the tree or trees of minimum score | exhaustive search for a handful of taxa, branch and bound, heuristic rearrangements ([[Phylogenetic Tree Search]])[^felsenstein] |

The score is a sum over columns, and each column is solved on its own: the small problem is easy. The large problem is hard because the number of unrooted binary trees grows as $(2n - 5)!!$: 15 trees for 5 taxa, more than two million for 10 ([[Phylogenetic Tree]]).

### Informative sites

A column is **parsimony-informative** if at least two states each occur in at least two taxa. Every other column has the same cost on every tree, so it cannot choose between trees:[^felsenstein]

- a **constant** column costs 0;
- a column with one repeated state and singletons (for example `TATTC`) costs exactly its number of singletons, whatever the tree (Exercise 4).

Only informative columns decide the MP tree; the others add a constant to every score.

## Advanced (L3)

**The large problem is NP-hard.** No polynomial algorithm is known for finding an MP tree, and the problem is NP-hard, so exact answers are limited to small data sets (exhaustive enumeration or branch and bound) and real analyses rely on heuristic tree rearrangements such as NNI, SPR and TBR, with no guarantee of reaching the optimum.[^felsenstein] See [[Phylogenetic Tree Search]].

**Weighted parsimony.** Unit costs treat every change alike. With a cost matrix $C(x, y)$, for example transitions cheaper than transversions to reflect their higher rate ([[Kimura Two-Parameter Model]]), the small problem is still solved by dynamic programming, in $O(n k^2)$ per column for $k$ states ([[Sankoff Algorithm]]).[^durbin]

**Statistical inconsistency.** Parsimony ignores branch lengths. Suppose the true tree groups taxa 1 with 2 and 3 with 4, but the branches to 1 and 3 are long. Parallel changes on the two long branches produce columns $x\,y\,x\,y$ that support the wrong split $13 \mid 24$, and they can outnumber the columns supporting the true split; then more data make parsimony more confident in the wrong tree (Exercise 5). This is the "Felsenstein zone" of [[Long-Branch Attraction]]; model-based methods that account for multiple hits avoid it when their model is adequate.[^felsenstein][^yang]

**Parsimony and models.** The score is a lower bound on the number of changes, in the same way that the p-distance underestimates divergence ([[Evolutionary Distance]]). Parsimony behaves well when changes are rare on every branch, and badly when they are not: the trade-off between a simple criterion and an explicit model is the thread of the Stage 3 items of the [[Phylogenetics]] path.[^felsenstein][^yang]

## Mathematical representation

- A tree $T = (V, E)$ with leaf set $L$, $|L| = n$; an alignment of $m$ columns, column $s$ being a map $c_s : L \to \Sigma$ ($\Sigma = \{A, C, G, T\}$).
- An **assignment** for column $s$ is a map $a : V \to \Sigma$ that agrees with $c_s$ on the leaves.
- **Parsimony score**:
$$
\operatorname{PS}(T) = \sum_{s=1}^{m} \; \min_{a \text{ extends } c_s} \; \sum_{\{u, v\} \in E} \mathbf{1}[a(u) \ne a(v)],
$$
and with costs, $\mathbf{1}[a(u) \ne a(v)]$ becomes $C(a(u), a(v))$. Because the sum runs over unordered edges, the score does not depend on where (or whether) the tree is rooted.
  > [!tip] In plain words
  > For each column, choose the bases of the ancestors so that as few branches as possible show a change, and count these changes. Then add up over the columns. $\mathbf{1}$ counts 1 for a branch whose two ends differ, 0 otherwise.
- **MP trees**: $\arg\min_T \operatorname{PS}(T)$ over the $(2n - 5)!!$ unrooted binary trees.
- **Bounds per column**: with $k_s$ distinct states and $f_s$ the count of the most frequent state, $k_s - 1 \le \text{cost}_s(T) \le n - f_s$ on every tree. The lower bound holds because each state absent from the root's assignment must appear by at least one change; the upper bound comes from giving every internal node the majority state. The excess $\operatorname{PS}(T) - \sum_s (k_s - 1)$ counts homoplastic changes.

## Computational representation

The definition as code: try every assignment of states to internal nodes (exponential, $4^{n-2}$ per column, fine for 5 taxa), then enumerate every topology for the large problem. The [[Fitch Algorithm]] replaces the first step by a linear-time pass.

```python
from itertools import product

ALIGNMENT = {           # invented alignment: 5 taxa, 10 sites
    "S1": "ACGTAACGTA",
    "S2": "ACGTGACGAG",
    "S3": "ATGCGACTTA",
    "S4": "GTACGTCTTG",
    "S5": "GTACGTATCA",
}
TAXA = list(ALIGNMENT)


def site_cost(edges, states):
    """Number of edges whose two ends carry different states."""
    return sum(states[u] != states[v] for u, v in edges)


def small_parsimony_brute_force(edges, leaf_states, alphabet="ACGT"):
    """Minimum number of changes for one site: try every assignment of states to internal nodes."""
    internal = sorted({x for e in edges for x in e} - set(leaf_states))
    best = None
    for combo in product(alphabet, repeat=len(internal)):
        states = {**leaf_states, **dict(zip(internal, combo))}
        cost = site_cost(edges, states)
        best = cost if best is None else min(best, cost)
    return best


def parsimony_score(edges, alignment):
    length = len(next(iter(alignment.values())))
    return [small_parsimony_brute_force(edges, {t: s[i] for t, s in alignment.items()})
            for i in range(length)]


def informative(column):
    """Parsimony-informative: at least two states that each occur at least twice."""
    return sum(column.count(x) >= 2 for x in set(column)) >= 2


TREE_1 = [("S1", "x"), ("S2", "x"), ("x", "y"), ("S3", "y"), ("y", "z"), ("S4", "z"), ("S5", "z")]
TREE_2 = [("S1", "x"), ("S4", "x"), ("x", "y"), ("S3", "y"), ("y", "z"), ("S2", "z"), ("S5", "z")]
columns = ["".join(ALIGNMENT[t][i] for t in TAXA) for i in range(10)]
print([c for c in columns], [int(informative(c)) for c in columns])
for name, tree in (("((S1,S2),S3,(S4,S5))", TREE_1), ("((S1,S4),S3,(S2,S5))", TREE_2)):
    costs = parsimony_score(tree, ALIGNMENT)
    print(name, costs, sum(costs))
```

```text
['AAAGG', 'CCTTT', 'GGGAA', 'TTCCC', 'AGGGG', 'AAATT', 'CCCCA', 'GGTTT', 'TATTC', 'AGAGA'] [1, 1, 1, 1, 0, 1, 0, 1, 0, 1]
((S1,S2),S3,(S4,S5)) [1, 1, 1, 1, 1, 1, 1, 1, 2, 2] 12
((S1,S4),S3,(S2,S5)) [2, 2, 2, 2, 1, 2, 1, 2, 2, 2] 18
```

The large problem by exhaustive search: build all unrooted topologies by inserting taxa one at a time on every branch, score each, and name each tree by its non-trivial splits (`123|45` means $\{S_1, S_2, S_3\}$ against $\{S_4, S_5\}$).

```python
def all_unrooted_trees(taxa):
    """Every unrooted binary topology, as edge lists, by inserting taxa one at a time on each edge."""
    trees = [[(taxa[0], "n0"), (taxa[1], "n0"), (taxa[2], "n0")]]
    for k, taxon in enumerate(taxa[3:], start=1):
        new = f"n{k}"
        trees = [tree[:i] + tree[i + 1:] + [(u, new), (new, v), (taxon, new)]
                 for tree in trees for i, (u, v) in enumerate(tree)]
    return trees


def bipartitions(edges, taxa):
    adj = {}
    for u, v in edges:
        adj.setdefault(u, set()).add(v)
        adj.setdefault(v, set()).add(u)
    result = []
    for u, v in edges:
        side, stack = {v}, [v]
        while stack:
            x = stack.pop()
            for y in adj[x] - {u} - side:
                side.add(y)
                stack.append(y)
        side = set(taxa) & side
        if taxa[0] in side:
            side = set(taxa) - side
        if 1 < len(side) < len(taxa) - 1:                      # skip the n trivial splits
            rest = set(taxa) - side
            result.append("".join(sorted(t[1:] for t in rest)) + "|" + "".join(sorted(t[1:] for t in side)))
    return sorted(result)


trees = all_unrooted_trees(TAXA)
scored = sorted((sum(parsimony_score(t, ALIGNMENT)), bipartitions(t, TAXA)) for t in trees)
print(len(trees), "topologies; best:", scored[:3])
print("score range", scored[0][0], "to", scored[-1][0])
```

```text
15 topologies; best: [(12, ['123|45', '12|345']), (15, ['123|45', '13|245']), (15, ['123|45', '145|23'])]
score range 12 to 18
```

## Worked example

> [!example] Scoring an invented alignment on two trees
> Columns of the alignment above, read down the taxa $S_1 \dots S_5$:
> ```text
> site      1     2     3     4     5     6     7     8     9     10
> column  AAAGG CCTTT GGGAA TTCCC AGGGG AAATT CCCCA GGTTT TATTC AGAGA
> inform.   yes   yes   yes   yes   no    yes   no    yes   no    yes
> ```
> 1. **Uninformative columns.** Site 5 (one singleton) costs 1 and site 9 (two singletons, A and C) costs 2 on every tree; site 7 costs 1.
> 2. **Tree $((S_1, S_2), S_3, (S_4, S_5))$.** Sites 2, 4 and 8 group $S_1 S_2$, sites 1, 3 and 6 group $S_4 S_5$: one change each. Site 10 (`AGAGA`) groups $S_2$ with $S_4$, which this tree separates: two changes. Total $6 + 1 + 1 + 2 + 2 = 12$.
> 3. **Tree $((S_1, S_4), S_3, (S_2, S_5))$** breaks both groupings: 2 changes on each of the six strongly supported sites, total 18.
> 4. **Lower bound.** Nine columns have 2 states and one (site 9) has 3: $\sum_s (k_s - 1) = 11$. The best tree reaches 12, so it has exactly one homoplastic change, at site 10.
> 5. **Exhaustive search** over the 15 topologies confirms that the first tree is the unique MP tree; the next best trees score 15.

## Common misconceptions

> [!warning] "Parsimony assumes that evolution is parsimonious"
> It is a criterion for choosing trees, not a claim that evolution minimizes change. It works well when changes are rare on every branch; when they are not, the minimum count can point to the wrong tree ([[Long-Branch Attraction]]).[^felsenstein] The analogy with [[Occam's Razor]] is a motivation, not a justification.

> [!warning] "The parsimony score is the number of changes that happened"
> It is the **minimum** number compatible with the tree: hidden multiple changes at a site are invisible, as in the p-distance. On long branches the true count can be much larger.

> [!warning] "There is one MP tree and one history"
> Ties are common: several trees can share the minimum score, and on one tree several assignments of internal states can be optimal (the [[Fitch Algorithm]] returns one of them). Report all equally parsimonious trees, or a [[Consensus Tree]] of them.

> [!warning] "Uninformative sites are useless data"
> They do not change which tree is MP, but they count in the score, and likelihood and distance methods use them: constant sites tell how slowly a gene evolves. Removing them before a model-based analysis changes its result.

## Exercises

> [!question] Exercise 1 (L2)
> For four taxa with states $S_1 = A$, $S_2 = A$, $S_3 = G$, $S_4 = T$ at one site, compute the cost on each of the three unrooted trees. Is the site informative?

> [!success]- Solution
> On $S_1 S_2 | S_3 S_4$: internal nodes A and A (or A and G), changes $A \to G$ and $A \to T$: 2. On $S_1 S_3 | S_2 S_4$ and $S_1 S_4 | S_2 S_3$: give both internal nodes A, then $S_3$ and $S_4$ each cost 1: 2. Same cost on all trees, as expected: only A occurs twice, so the site is uninformative ($k - 1 = 2$ singletons).

> [!question] Exercise 2 (L2)
> Show that for four taxa, a site is informative only if it has exactly two states, each in two taxa, and that it then supports exactly one of the three trees.

> [!success]- Solution
> Informative needs two states each occurring at least twice; with four taxa that uses all four leaves, so the pattern is $xxyy$ up to the order of taxa. The tree whose split separates the two $x$ taxa from the two $y$ taxa needs one change (on the internal branch); each other tree separates at least one pair, which needs two changes (figure). So the site favours exactly one split.

> [!question] Exercise 3 (L2)
> Count the unrooted binary trees for 5, 6 and 10 taxa, and estimate how long scoring all trees for 20 taxa would take at $10^9$ trees per second.

> [!success]- Solution
> $(2n - 5)!!$: $5!! = 15$ for $n = 5$, $7!! = 105$ for $n = 6$, $15!! = 2{,}027{,}025$ for $n = 10$. For $n = 20$, $35!! \approx 2.2 \times 10^{20}$ trees, about $2.2 \times 10^{11}$ s, roughly 7,000 years. Exhaustive search stops being an option around a dozen taxa; beyond that, branch and bound or heuristics ([[Phylogenetic Tree Search]]).

> [!question] Exercise 4 (L3)
> Prove that a non-informative column costs the same on every tree: exactly its number of singleton taxa.

> [!success]- Solution
> If no state occurs twice except possibly one state $x$, then every other state is carried by a single taxon, and these singletons all have different states. Upper bound: give every internal node $x$; only the branches to the singleton leaves change, cost = number of singletons. Lower bound: the column has $k$ distinct states, so at least $k - 1$ changes are needed (Mathematical representation), and $k - 1$ equals the number of singletons (all states except $x$; if no state repeats, $k = n$ and any one state plays the role of $x$). Both bounds match on every tree.

> [!question] Exercise 5 (L3, Python)
> On the quartet $((1, 2), (3, 4))$ evolving under JC69, compute the expected frequency of informative patterns supporting each of the three splits, first with all branches 0.1, then with long branches (1.0) to taxa 1 and 3 and short ones (0.05) elsewhere. What does parsimony converge to with infinitely many sites?

> [!success]- Solution
> ```python
> import math
>
>
> def jc_prob(x, y, d):
>     """JC69 probability that state x becomes y along a branch of d substitutions per site."""
>     e = math.exp(-4 * d / 3)
>     return 0.25 + 0.75 * e if x == y else 0.25 - 0.25 * e
>
>
> def pattern_probability(pattern, lengths):
>     """P(leaf states) on the quartet ((1,2),(3,4)) with internal nodes u (1, 2) and v (3, 4)."""
>     b1, b2, b3, b4, b_int = lengths
>     total = 0.0
>     for u, v in product("ACGT", repeat=2):
>         total += (0.25 * jc_prob(u, v, b_int) * jc_prob(u, pattern[0], b1) * jc_prob(u, pattern[1], b2)
>                   * jc_prob(v, pattern[2], b3) * jc_prob(v, pattern[3], b4))
>     return total
>
>
> def split_support(lengths):
>     """Expected frequency of the informative patterns favouring each quartet split."""
>     out = {}
>     for name, (i, j, k, l) in {"12|34": (0, 0, 1, 1), "13|24": (0, 1, 0, 1), "14|23": (0, 1, 1, 0)}.items():
>         out[name] = sum(pattern_probability("".join((x, y)[t] for t in (i, j, k, l)), lengths)
>                         for x, y in product("ACGT", repeat=2) if x != y)
>     return {k: round(v, 4) for k, v in out.items()}
>
>
> print(split_support((0.1, 0.1, 0.1, 0.1, 0.1)))     # true tree 12|34, short branches
> print(split_support((1.0, 0.05, 1.0, 0.05, 0.05)))  # long branches on 1 and 3 (non-sisters)
> ```
> ```text
> {'12|34': 0.0678, '13|24': 0.0045, '14|23': 0.0045}
> {'12|34': 0.0163, '13|24': 0.0881, '14|23': 0.0089}
> ```
> With four taxa the MP tree is the split with the most supporting sites (Exercise 2). With short branches the true split dominates. With two long non-sister branches, parallel changes make $xyxy$ patterns more than five times as frequent as $xxyy$: by the law of large numbers the wrong tree $13|24$ wins with probability tending to 1 as sites accumulate. This is the inconsistency of parsimony in the Felsenstein zone ([[Long-Branch Attraction]]).

## Mastery checklist

- [ ] 1 Recognized: I can define the parsimony score and state the small and large parsimony problems.
- [ ] 2 Understood: I can explain informative sites, why the score is a lower bound, and why the large problem is hard.
- [ ] 3 Practiced: I can score a tree by hand, enumerate all trees for 5 taxa in code, and find the MP tree.
- [ ] 4 Applied: in [[08-phylogenetic-engine]], I compared the MP tree of a real alignment with its NJ tree and inspected the sites that disagree.
- [ ] 5 Explained: I can explain when parsimony is statistically inconsistent, how weighting and search heuristics change it, and when a model-based method is preferable.

## References

[^felsenstein]: [[Inferring Phylogenies (Felsenstein)]], parsimony methods (counting changes, informative characters, search of tree space and its computational difficulty, and statistical inconsistency).
[^durbin]: [[Biological Sequence Analysis (Durbin)]], ch. 7 "Building phylogenetic trees" (traditional and weighted parsimony, tree search).
[^yang]: [[Molecular Evolution (Yang)]], phylogeny reconstruction methods (parsimony compared with distance and likelihood methods).
[^fitch]: [[Fitch 1971 - Toward Defining the Course of Evolution - Minimum Change for a Specific Tree Topology]], *Systematic Zoology* 20(4):406-416.
