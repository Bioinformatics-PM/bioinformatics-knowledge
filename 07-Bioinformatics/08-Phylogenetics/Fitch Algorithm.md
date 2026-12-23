---
aliases:
  - Fitch Parsimony
  - Fitch's Algorithm
  - Small Parsimony Algorithm
  - Algorithme de Fitch
tags:
  - type/algorithm
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Maximum Parsimony]]"
  - "[[Phylogenetic Tree]]"
  - "[[Tree (Data Structure)]]"
  - "[[Dynamic Programming]]"
related:
  - "[[Sankoff Algorithm]]"
  - "[[Felsenstein Pruning Algorithm]]"
  - "[[Ancestral Sequence Reconstruction]]"
  - "[[Phylogenetic Tree Search]]"
  - "[[Tree Rooting]]"
  - "[[Recursion]]"
projects:
  - "[[08-phylogenetic-engine]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Fitch 1971 - Toward Defining the Course of Evolution - Minimum Change for a Specific Tree Topology]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[Inferring Phylogenies (Felsenstein)]]"
---

# Fitch Algorithm

> [!abstract]
> The Fitch algorithm solves the small parsimony problem on a binary tree: one pass from the leaves to the root computes, at each node, a set of candidate states and counts the minimum number of changes; a second pass from the root down picks one most parsimonious state for every ancestor.

## Problem

- **Input**: a rooted binary tree whose leaves carry the states of one character (one alignment column), over an alphabet such as $\{A, C, G, T\}$; an unrooted tree is rooted on any branch first.
- **Output**: the minimum number of changes needed on the tree (the column's parsimony score) and one assignment of states to the internal nodes that achieves it.[^fitch][^durbin]
- **Biological use**: the inner loop of [[Maximum Parsimony]]: tree search scores every candidate tree with it, column by column ([[Phylogenetic Tree Search]]); the top-down pass gives a parsimony reconstruction of ancestral sequences ([[Ancestral Sequence Reconstruction]]).

## Intuition

Work from the leaves up. For a node whose two children are already summarized by sets of "best" states:

- if the two sets **overlap**, the node can take any shared state and neither branch below needs a change: keep the **intersection**;
- if they are **disjoint**, one of the two branches must change whatever the node does: keep the **union** and count **one** change.[^fitch][^durbin]

At the root, any state of its set gives an optimal history. Going back down, a child keeps its parent's state when that state is in its set (no change), otherwise it takes a state from its own set (one change, already counted).

![[fitch-algorithm-bottom-up-sets.svg]]

## Mathematical formulation

Each change costs 1. For a node $v$ and a state $x$, let $c_v(x)$ be the minimum number of changes in the subtree of $v$ given that $v$ has state $x$, and $m_v = \min_x c_v(x)$. A leaf has $c_v(x) = 0$ for its observed state (or states, for an ambiguity code) and $+\infty$ otherwise. For an internal node with children $l$ and $r$, the [[Dynamic Programming|recurrence]] is

$$
c_v(x) = g_l(x) + g_r(x), \qquad g_w(x) = \min_{y} \big( c_w(y) + \mathbf{1}[x \ne y] \big).
$$

> [!tip] In plain words
> For each child, pick the cheapest state $y$, paying 1 more if it differs from the state $x$ of the parent. The cost of the node is the sum for its two children, so the table fills from the leaves up to the root.

**Fitch's sets are the argmins.** Define $S_v = \arg\min_x c_v(x)$. Taking $y = x$ costs $c_w(x)$, equal to $m_w$ if and only if $x \in S_w$; taking $y \in S_w$, $y \neq x$, costs $m_w + 1$. Hence

$$
g_w(x) = m_w + \mathbf{1}[x \notin S_w], \qquad
c_v(x) = m_l + m_r + \mathbf{1}[x \notin S_l] + \mathbf{1}[x \notin S_r].
$$

> [!tip] In plain words
> If $x$ is one of the best states of a child, that child costs its minimum; if not, exactly 1 more. So the node pays 0, 1 or 2 extra changes, depending on how many of its two children disagree with $x$.

The minimum over $x$ is $m_l + m_r$, reached exactly on $S_l \cap S_r$, if that intersection is non-empty; otherwise it is $m_l + m_r + 1$, reached on $S_l \cup S_r$. These are Fitch's rules, and the root's $m$ is the minimum number of changes for the column. The whole $c_v$ table never needs to be stored: the set $S_v$ and the counter carry all the information.

**Top-down pass.** Given the parent's state $x$, choosing the child's state as $x$ if $x \in S_w$, otherwise any $y \in S_w$, realizes exactly $g_w(x)$; by induction from the root, the assignment costs $m_{\text{root}}$.

**Root independence.** The score counts edges, which do not depend on the root, so every rooting of the same unrooted tree gives the same score (checked below); only the internal sets change.

## Algorithm

```text
FITCH-UP(v):                                   # post-order traversal
    if v is a leaf: S[v] <- {observed state(s)}; return 0
    cost <- FITCH-UP(left) + FITCH-UP(right)
    if S[left] ∩ S[right] is not empty: S[v] <- S[left] ∩ S[right]
    else:                               S[v] <- S[left] ∪ S[right]; cost <- cost + 1
    return cost

FITCH-DOWN(v, parent_state):                   # pre-order traversal
    state[v] <- parent_state if parent_state in S[v] else any element of S[v]
    for each child w of v: FITCH-DOWN(w, state[v])

score <- FITCH-UP(root); FITCH-DOWN(root, none)
```

The two passes are the post-order and pre-order traversals of a [[Tree (Data Structure)]], the evaluation order of a dynamic program on a tree.

## Complexity

A binary tree with $n$ leaves has $n - 1$ internal nodes; each pass does one set operation per node. With sets stored as bitmasks (one bit per state, so A = 1, C = 2, G = 4, T = 8), intersection and union are single machine instructions.

| | Time | Space |
|---|---|---|
| Fitch, one column, $k$ states as bitmasks ($k \le$ word size) | $O(n)$ | $O(n)$ |
| Fitch, alignment of $m$ columns | $O(nm)$ | $O(n)$ per column |
| [[Sankoff Algorithm]] (any cost matrix), one column | $O(nk^2)$ | $O(nk)$ |
| Brute force over internal assignments | $O(n\,k^{\,n-1})$ | $O(n)$ |

## Implementation

Standard library. The tree is nested 2-tuples of leaf names; sets are 4-bit masks, and the IUPAC ambiguity codes R (A or G), Y (C or T) and N map to sets of states, which the recurrence handles unchanged (a leaf costs 0 for any of its states).

```python
BIT = {"A": 1, "C": 2, "G": 4, "T": 8}
IUPAC = {**BIT, "R": 5, "Y": 10, "N": 15, "-": 15}       # ambiguity codes are sets of states


def letters(mask):
    return "".join(b for b, v in BIT.items() if mask & v)


def fitch_up(tree, states):
    """Bottom-up pass on a rooted binary tree given as nested 2-tuples of leaf names.
    Returns the number of changes and a dict node -> set of states (bitmask)."""
    sets = {}

    def visit(node):
        if isinstance(node, str):
            sets[node] = IUPAC[states[node]]
            return sets[node], 0
        (left, cl), (right, cr) = visit(node[0]), visit(node[1])
        inter = left & right
        sets[node] = inter if inter else left | right
        return sets[node], cl + cr + (inter == 0)            # a union costs one change

    root_set, score = visit(tree)
    return score, sets


def fitch_down(tree, sets):
    """Top-down pass: one most parsimonious assignment of states to every node."""
    chosen = {}

    def visit(node, parent_state):
        s = sets[node]
        state = parent_state if parent_state & s else s & -s   # keep the parent's state, else lowest bit
        chosen[node] = letters(state)
        if not isinstance(node, str):
            visit(node[0], state)
            visit(node[1], state)

    visit(tree, 0)
    return chosen


TREE = ((("S1", "S2"), "S3"), ("S4", ("S5", "S6")))
SITE = {"S1": "C", "S2": "T", "S3": "T", "S4": "A", "S5": "C", "S6": "A"}   # invented site
LABELS = {("S1", "S2"): "n12", (("S1", "S2"), "S3"): "n123", ("S5", "S6"): "n56",
          ("S4", ("S5", "S6")): "n456", TREE: "root"}
score, sets = fitch_up(TREE, SITE)
chosen = fitch_down(TREE, sets)
print("score", score)
for node, label in LABELS.items():
    print(label, "set", letters(sets[node]), "state", chosen[node])
```

```text
score 3
n12 set CT state T
n123 set T state T
n56 set AC state A
n456 set A state A
root set AT state A
```

**Checking against the definition.** Brute force over all $4^5$ internal assignments gives the same minimum, shows that this column has two optimal histories, and shows what Fitch's sets do and do not mean:

```python
from itertools import product


def internal_nodes(tree):
    return [] if isinstance(tree, str) else internal_nodes(tree[0]) + internal_nodes(tree[1]) + [tree]


def brute_force(tree, states):
    """Every optimal assignment, by trying all 4^(internal nodes) combinations."""
    nodes = internal_nodes(tree)
    edges = [(v, c) for v in nodes for c in v]
    results = []
    for combo in product("ACGT", repeat=len(nodes)):
        s = {**states, **dict(zip(nodes, combo))}
        results.append((sum(s[u] != s[c] for u, c in edges), s))
    best = min(c for c, _ in results)
    return best, [s for c, s in results if c == best]


best, optima = brute_force(TREE, SITE)
print(best == score, len(optima), "optimal assignments")
n12 = ("S1", "S2")
print("Fitch set at (S1,S2):", letters(sets[n12]), "| states it takes in optima:",
      sorted({s[n12] for s in optima}))
print("root states in optima:", sorted({s[TREE] for s in optima}), "| Fitch root set:", letters(sets[TREE]))
REROOTED = (("S1", "S2"), ("S3", ("S4", ("S5", "S6"))))       # same unrooted tree, other root
print("score after rerooting:", fitch_up(REROOTED, SITE)[0])
```

```text
True 2 optimal assignments
Fitch set at (S1,S2): CT | states it takes in optima: ['T']
root states in optima: ['A', 'T'] | Fitch root set: AT
score after rerooting: 3
```

## Worked example

> [!example] One site on six leaves (invented), as in the figure
> Leaves: $S_1 = C$, $S_2 = T$, $S_3 = T$, $S_4 = A$, $S_5 = C$, $S_6 = A$; tree $(((S_1, S_2), S_3), (S_4, (S_5, S_6)))$.
>
> **Bottom-up.**
> 1. $n_{12}$: $\{C\} \cap \{T\} = \varnothing$, so $\{C, T\}$, changes = 1.
> 2. $n_{123}$: $\{C, T\} \cap \{T\} = \{T\}$, no change.
> 3. $n_{56}$: $\{C\} \cap \{A\} = \varnothing$, so $\{A, C\}$, changes = 2.
> 4. $n_{456}$: $\{A\} \cap \{A, C\} = \{A\}$, no change.
> 5. Root: $\{T\} \cap \{A\} = \varnothing$, so $\{A, T\}$, changes = **3**.
>
> **Top-down** (root takes A, the first state of its set):
> 6. $n_{123}$: A $\notin \{T\}$, take T (change on the root branch); $n_{12}$: T $\in \{C, T\}$, keep T; leaf $S_1 = C$ differs (change).
> 7. $n_{456}$: A $\in \{A\}$, keep A; $n_{56}$: keep A; leaf $S_5 = C$ differs (change).
>
> Three changes, as counted. Choosing T at the root gives the other optimal history: the change moves from the branch above $n_{123}$ to the branch above $n_{456}$.

## Limitations

> [!warning] Binary trees and unit costs
> Each union counts exactly one change because a node has two children. Multifurcating nodes need a generalized rule, and unequal costs (transitions cheaper than transversions, gaps) need the [[Sankoff Algorithm]], which stores a cost per state instead of a set.[^durbin][^felsenstein]

> [!warning] Internal sets are not the optimal ancestral states
> Only the root's set is the set of states that node takes across optimal histories. Below the root, $S_v$ is optimal for the subtree of $v$ alone: in the example, $n_{12}$ has set $\{C, T\}$, yet in both optimal histories it is T (code above). Listing all optimal ancestral states needs a second pass or rerooting at each node.

> [!warning] One history among several
> The top-down pass returns one optimal assignment; ties are broken arbitrarily (here, the lowest bit). Ancestral states inferred this way should be reported with their alternatives, or estimated with a model ([[Ancestral Sequence Reconstruction]]).

> [!warning] It scores a tree, it does not find one
> The algorithm is exact for a **given** tree. Finding the best tree is the large parsimony problem, which is NP-hard ([[Maximum Parsimony]]).[^felsenstein]

## Variants and successors

- **[[Sankoff Algorithm]]**: the same post-order recurrence with a cost matrix, $c_v(x) = \sum_{w} \min_y \big(c_w(y) + C(x, y)\big)$; Fitch is the special case of unit costs, computed with sets.[^durbin]
- **[[Felsenstein Pruning Algorithm]]**: the same traversal with sums of probabilities instead of minima of costs, giving the likelihood of a column on a tree.
- **Bit-parallel scoring**: because a column is four bits per node, many columns can be packed in one machine word and processed with the same `&` and `|` instructions, which makes scoring the inner loop of tree search cheap.

## Exercises

> [!question] Exercise 1 (L2)
> Run Fitch by hand on the tree $((S_1, S_2), (S_3, S_4))$ with $S_1 = A$, $S_2 = C$, $S_3 = C$, $S_4 = G$: sets, score and one optimal assignment.

> [!success]- Solution
> $\{A\} \cap \{C\} = \varnothing$: set $\{A, C\}$, 1 change. $\{C\} \cap \{G\} = \varnothing$: set $\{C, G\}$, 2 changes. Root: $\{A, C\} \cap \{C, G\} = \{C\}$, no change: score **2**. Top-down: root C; left node keeps C, so $S_1 = A$ is one change; right node keeps C, so $S_4 = G$ is the other. The intersection at the root resolves both earlier unions.

> [!question] Exercise 2 (L2, Python)
> Score the invented alignment of [[Maximum Parsimony#Computational representation]] with Fitch on two rootings of its MP tree, $((S_1, S_2), (S_3, (S_4, S_5)))$ and $(((S_1, S_2), S_3), (S_4, S_5))$, and compare with the brute-force score of 12.

> [!success]- Solution
> ```python
> ALIGNMENT = {           # the invented alignment of the Maximum Parsimony note
>     "S1": "ACGTAACGTA",
>     "S2": "ACGTGACGAG",
>     "S3": "ATGCGACTTA",
>     "S4": "GTACGTCTTG",
>     "S5": "GTACGTATCA",
> }
>
>
> def fitch_score(tree, alignment):
>     """Per-column Fitch scores of an alignment (dict name -> sequence) on a rooted binary tree."""
>     length = len(next(iter(alignment.values())))
>     return [fitch_up(tree, {t: s[i] for t, s in alignment.items()})[0] for i in range(length)]
>
>
> for tree in [(("S1", "S2"), ("S3", ("S4", "S5"))), ((("S1", "S2"), "S3"), ("S4", "S5"))]:
>     costs = fitch_score(tree, ALIGNMENT)
>     print(costs, sum(costs))
> ```
> ```text
> [1, 1, 1, 1, 1, 1, 1, 1, 2, 2] 12
> [1, 1, 1, 1, 1, 1, 1, 1, 2, 2] 12
> ```
> Same per-column costs as the brute force, for both roots: the score belongs to the unrooted tree. Fitch does it with $n - 1 = 4$ set operations per column instead of $4^3 = 64$ assignments.

> [!question] Exercise 3 (L3, Python)
> Replace $S_3 = T$ in the worked example by the ambiguity code R (A or G). Predict the sets of $n_{123}$ and of the root and the score, then check with the code. Which base does the top-down pass give $S_3$?

> [!success]- Solution
> $n_{123}$: $\{C, T\} \cap \{A, G\} = \varnothing$, union $\{A, C, G, T\}$, one change; root: $\{A, C, G, T\} \cap \{A\} = \{A\}$. Changes: $n_{12}$, $n_{123}$, $n_{56}$: score 3.
> ```python
> AMBIGUOUS = {"S1": "C", "S2": "T", "S3": "R", "S4": "A", "S5": "C", "S6": "A"}   # S3 is A or G
> score_r, sets_r = fitch_up(TREE, AMBIGUOUS)
> print(score_r, letters(sets_r[(("S1", "S2"), "S3")]), letters(sets_r[TREE]))
> print(fitch_down(TREE, sets_r)["S3"])
> ```
> ```text
> 3 ACGT A
> A
> ```
> The leaf is resolved to A, the state of its parent, at no cost: an ambiguous base is treated as "whichever fits best", which is the standard parsimony treatment of ambiguity (and also of gaps when they are coded as missing data, as `-` is here).

> [!question] Exercise 4 (L3)
> Using $g_w(x) = m_w + \mathbf{1}[x \notin S_w]$, explain why a non-root Fitch set can contain a state that no optimal history uses at that node, as $C$ at $n_{12}$ in the worked example.

> [!success]- Solution
> $S_{n_{12}} = \{C, T\}$ says only that the two-leaf subtree costs 1 with either state. Above it, $n_{123}$ has set $\{T\}$ because its other child $S_3$ is T: with $n_{12} = C$, the path to $S_3$ needs an extra change ($c_{n_{123}}(C) = 1 + 1 = 2$, against $c_{n_{123}}(T) = 1 + 0 = 1$). The bottom-up set ignores everything outside its subtree; the root is the only node whose subtree is the whole tree, hence the only node whose set is exactly its set of optimal states.

> [!question] Exercise 5 (L3)
> With transitions costing 1 and transversions 2 (a weighted parsimony scheme), give a column on the tree of Exercise 1 where unit-cost Fitch and the weighted scheme prefer different root states.

> [!success]- Solution
> Take $S_1 = A$, $S_2 = A$, $S_3 = G$, $S_4 = C$. Fitch: left $\{A\}$, right $\{C, G\}$ with 1 change, root $\{A\} \cap \{C, G\} = \varnothing$, union $\{A, C, G\}$ with 2 changes; the root can be A, C or G. Weighted, with the best internal states for each root: root A (left A, right A): $A \to G$ (1) + $A \to C$ (2) = 3; root G (left A, right G): $G \to A$ (1) + $G \to C$ (2) = 3; root C (left A, right C): $C \to A$ (2) + $C \to G$ (2) = 4; root T: 5. Under the weights C is no longer an optimal root state, while Fitch treated A, C and G as equally good. Weights change ancestral states, and can change trees: that is what the [[Sankoff Algorithm]] computes.

## Mastery checklist

- [ ] 1 Recognized: I can state the small parsimony problem and Fitch's intersection and union rules.
- [ ] 2 Understood: I can derive the rules from the dynamic-programming recurrence and explain why the score does not depend on the root.
- [ ] 3 Practiced: I can run both passes by hand and implement them with bitmasks, including ambiguity codes, and check against brute force.
- [ ] 4 Applied: in [[bio-algorithms]], I scored a real alignment on candidate trees with Fitch and used it inside a small tree search.
- [ ] 5 Explained: I can explain what internal Fitch sets mean and do not mean, and when Sankoff or likelihood should replace Fitch.

## References

[^fitch]: [[Fitch 1971 - Toward Defining the Course of Evolution - Minimum Change for a Specific Tree Topology]], *Systematic Zoology* 20(4):406-416.
[^durbin]: [[Biological Sequence Analysis (Durbin)]], ch. 7 "Building phylogenetic trees" (traditional parsimony and weighted parsimony).
[^felsenstein]: [[Inferring Phylogenies (Felsenstein)]], parsimony methods (counting changes on a tree, generalizations to other costs, and the difficulty of the tree search).
