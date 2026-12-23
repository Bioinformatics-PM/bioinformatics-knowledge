---
aliases:
  - DP
  - Memoization
  - Tabulation
  - Traceback
  - Principle of Optimality
  - SRTBOT
  - Programmation dynamique
tags:
  - type/concept
  - domain/computer-science
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Recursion]]"
  - "[[Recurrence Relation]]"
  - "[[Mathematical Induction]]"
  - "[[Directed Acyclic Graph]]"
  - "[[Topological Sort]]"
  - "[[Big O Notation]]"
related:
  - "[[Greedy Algorithm]]"
  - "[[Divide and Conquer]]"
  - "[[Shortest Path]]"
  - "[[Sequence Alignment]]"
  - "[[Needleman-Wunsch Algorithm]]"
  - "[[Smith-Waterman Algorithm]]"
  - "[[Edit Distance]]"
  - "[[Longest Common Subsequence]]"
  - "[[Hirschberg Algorithm]]"
  - "[[Gotoh Algorithm]]"
  - "[[Viterbi Algorithm]]"
  - "[[Forward-Backward Algorithm]]"
  - "[[Hidden Markov Model]]"
  - "[[RNA Secondary Structure]]"
  - "[[Nussinov Algorithm]]"
  - "[[Felsenstein Pruning Algorithm]]"
  - "[[Sankoff Algorithm]]"
projects:
  - "[[04-alignment-engine]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Introduction to Algorithms (Cormen)]]"
  - "[[MIT 6.006 - Introduction to Algorithms]]"
  - "[[Coursera Stanford - Algorithms Specialization]]"
  - "[[Dynamic Programming (Bellman)]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[An Introduction to Bioinformatics Algorithms (Jones)]]"
  - "[[Zuker 1981 - Optimal Computer Folding of Large RNA Sequences]]"
  - "[[Farrar 2007 - Striped Smith-Waterman Speeds Database Searches Six Times over Other SIMD Implementations]]"
  - "[[Marco-Sola 2021 - Fast Gap-Affine Pairwise Alignment Using the Wavefront Algorithm]]"
---

# Dynamic Programming

> [!abstract]
> Dynamic programming solves a problem by writing its answer as a recurrence over smaller subproblems that overlap, computing each subproblem once in an order where its inputs are already known, then tracing back the choices; sequence alignment, RNA folding and HMM decoding are all instances of it.

## Definition

**Dynamic programming** (DP) solves a problem by combining the solutions of subproblems, when those subproblems **overlap** (the same subproblem is needed many times), by solving each subproblem once and storing its value. For optimization it requires **optimal substructure**: an optimal solution contains optimal solutions of its subproblems.[^clrs14] Bellman, who coined the term, stated this as the **principle of optimality**: whatever the first decision, the remaining decisions of an optimal policy are optimal for the state that decision leads to.[^bellman]

## Why it matters

- **Sequence comparison.** Global, local and semi-global alignment, affine gaps and edit distance are dynamic programs on a grid ([[Needleman-Wunsch Algorithm]], [[Smith-Waterman Algorithm]], [[Gotoh Algorithm]], [[Edit Distance]]); implementing them with traceback and in linear space is the core of [[04-alignment-engine]].[^durbin2][^compeau]
- **RNA structure.** Secondary-structure prediction folds an RNA by a DP over intervals, from base-pair maximization to free-energy minimization.[^durbin10][^zuker]
- **Probabilistic models.** The Viterbi and forward algorithms of a [[Hidden Markov Model]] are DPs over (position, state); profile HMMs and pair HMMs reuse them.[^durbin3][^durbin4]
- **Phylogenetics.** Likelihood ([[Felsenstein Pruning Algorithm]]) and weighted parsimony ([[Sankoff Algorithm]]) are DPs over the subtrees of a tree.
- **Predicting cost.** The time of a DP is (number of subproblems) × (work per subproblem). That product tells you, before running anything, why aligning two bacterial genomes cell by cell is out of reach, and what the accelerations of the last decades attack (Frontier).

## Core (L2)

### From exponential recursion to a DAG of subproblems

The recursion $F(n) = F(n-1) + F(n-2)$ called naively recomputes the same values: computing $F(25)$ makes 242,785 calls for only 26 distinct subproblems (code below). Drawing each subproblem once, with an arrow to each subproblem that uses it, gives a [[Directed Acyclic Graph]]:

```mermaid
flowchart LR
  F0 --> F2
  F1 --> F2
  F1 --> F3
  F2 --> F3
  F2 --> F4
  F3 --> F4
  F3 --> F5
  F4 --> F5
```

*Each value is computed once if the vertices are evaluated in a [[Topological Sort|topological order]] (here left to right).*

This is the whole idea: **subproblems are vertices, dependencies are edges, and evaluation follows a topological order**. Acyclicity is what guarantees that the recursion terminates.[^clrs14][^6006-l15]

### The SRTBOT recipe

MIT 6.006 organizes every dynamic program into six steps.[^6006-l15]

| Step | Question | Alignment of $x_{1..n}$ with $y_{1..m}$ (linear gap $g$) |
|---|---|---|
| **S**ubproblems | What is the state? | $F(i, j)$: best score of $x_{1..i}$ against $y_{1..j}$ |
| **R**elate | Recurrence from smaller states | $\max\{F(i{-}1, j{-}1) + s(x_i, y_j),\ F(i{-}1, j) - g,\ F(i, j{-}1) - g\}$ |
| **T**opological order | In which order are inputs ready? | row by row (or column, or anti-diagonal) |
| **B**ase cases | Sources of the DAG | $F(0, 0) = 0$, $F(i, 0) = -ig$, $F(0, j) = -jg$ |
| **O**riginal problem | Which state answers it? | $F(n, m)$ |
| **T**ime | subproblems × work each | $(n+1)(m+1) \times O(1) = O(nm)$ |

Then **traceback**: store, or recompute, which option achieved each maximum, and walk back from the original state to a base case to recover the solution itself, not only its value. Ties mean several optimal solutions; a traceback returns one of them unless asked to enumerate.

### Memoization or tabulation

- **Top-down (memoization)**: keep the natural recursion and cache results (`functools.lru_cache`). Only the subproblems actually needed are computed, and no order has to be chosen, but deep recursions hit Python's recursion limit ([[Recursion]]).
- **Bottom-up (tabulation)**: loop over subproblems in an explicit topological order. No recursion, and the order makes **space savings** visible: if row $i$ needs only row $i - 1$, keep two rows.

Both compute the same values; choose by convenience, depth and memory.

### Alignment is a longest path in a grid DAG

![[alignment-grid-dag.svg]]

*The alignment grid of GAT and GT (match +1, mismatch −1, gap −2), from [[Directed Acyclic Graph]].*

Vertex $(i, j)$ is the subproblem $F(i, j)$; its three in-edges are the three cases of the recurrence, weighted by the score of the corresponding column. The recurrence "maximum over in-edges of (value of the predecessor + edge weight)" is exactly the longest-path recurrence in a DAG, so **the alignment table is DAG relaxation with the graph left implicit**.[^compeau] With costs instead of scores it becomes a shortest path ([[Shortest Path]], Exercise 4 there computes [[Edit Distance]] that way). Variants are edits of the graph:

- **Local alignment**: add a free (weight 0) edge from the source to every vertex and from every vertex to the sink. The 0 in the Smith-Waterman recurrence and the maximum over all cells are those edges ([[Smith-Waterman Algorithm]]).
- **Affine gaps**: three vertices per cell, one per "last column type", turn gap opening and extension into different edge weights ([[Gotoh Algorithm]]).

The full tables and tracebacks are worked out in the [[Needleman-Wunsch Algorithm]] and [[Smith-Waterman Algorithm]] notes. The point here is the count: the grid has $(n+1)(m+1)$ vertices, while the number of alignments (paths) grows exponentially (8,989 for two sequences of length 6, [[Directed Acyclic Graph#Advanced (L3)]]). DP finds the best path without enumerating them.

## Advanced (L3)

### Subproblem families and their cost

| Subproblems | Example | Count | Work each | Time |
|---|---|---|---|---|
| Prefixes (after sorting) | exon chaining (worked example), best segment | $n$ | $O(\log n)$ | $O(n \log n)$ |
| Pairs of prefixes | alignment, [[Edit Distance]], [[Longest Common Subsequence]] | $(n+1)(m+1)$ | $O(1)$ | $O(nm)$ |
| Intervals $x_{i..j}$ | RNA folding ([[Nussinov Algorithm]]) | $O(n^2)$ | $O(n)$ splits | $O(n^3)$ |
| Prefix × hidden state | [[Viterbi Algorithm]], forward | $LK$ | $K$ | $O(LK^2)$ |
| Subtree × character state | [[Felsenstein Pruning Algorithm]], [[Sankoff Algorithm]] | $(2n-1)k$ | $O(k)$ per child | $O(nk^2)$ per site |
| Subsets | counting topological orders ([[Topological Sort]] Exercise 4) | $2^n$ | $O(n)$ | $O(2^n n)$ |
| Amounts | coin change, knapsack | $W$ or $nW$ | $O(\#\text{items})$ | $O(nW)$ |

The last two rows are the warning signs. Subset states are exponential, and **amount** states are **pseudo-polynomial**: $O(nW)$ is polynomial in the value $W$ but exponential in its number of bits, $\log_2 W$ (Exercise 5). The 0/1 knapsack is NP-hard ([[NP-Completeness]]), and this DP does not contradict it. Knapsack and sequence alignment are the classic pair of dynamic programs taught right after greedy algorithms.[^stanford3]

### When the recipe fails

- **No optimal substructure.** The longest **simple** path between two vertices of a general graph cannot be assembled from longest simple paths of subproblems: the two halves may share vertices, and forbidding that makes the state the whole set of visited vertices.[^clrs14] On a DAG the problem disappears, because no path can revisit a vertex.
- **Cyclic dependencies.** If a state depends on itself through a cycle (shortest paths in a graph with cycles), there is no topological order; memoized recursion loops forever. Iterate to a fixed point instead (Bellman-Ford in [[Shortest Path]]).
- **No overlap.** Merge sort's subproblems are disjoint, so caching saves nothing: that is [[Divide and Conquer]], not DP.

### Space: value in linear memory, traceback too

The alignment score needs only two rows: $O(m)$ memory. The traceback needs the choices of every cell, $\Theta(nm)$ memory, which for two 100 kb sequences means $10^{10}$ cells. Hirschberg's divide and conquer recovers the alignment in linear space for about twice the time ([[Divide and Conquer#Advanced (L3)]], [[Hirschberg Algorithm]]).[^jones]

### Intervals: RNA secondary structure

For base-pair maximization on an RNA $x_{1..n}$, let $N(i, j)$ be the maximum number of nested pairs in $x_{i..j}$. Either $i$ is unpaired, $j$ is unpaired, $i$ pairs with $j$, or the interval splits into two independent parts:
$$N(i, j) = \max\Big\{ N(i{+}1, j),\ N(i, j{-}1),\ N(i{+}1, j{-}1) + \delta(x_i, x_j),\ \max_{i < k < j} \big(N(i, k) + N(k{+}1, j)\big) \Big\},$$
with $\delta = 1$ for a permitted pair, and evaluation by increasing interval length.[^durbin10] Real predictors replace pair counts by free energies of loops and stacks, with the same interval structure;[^zuker] structures that are not nested (pseudoknots) fall outside the recurrence ([[RNA Secondary Structure]], Exercise 4).

> [!tip] In plain words
> Try every way to handle the two ends of the stretch and keep the best count. Each option leaves shorter stretches, already solved, so looking up their values is enough. $\delta$ adds 1 when the two end letters can pair, 0 otherwise.

### Same DAG, different operations

Replace $(\max, +)$ in the recurrence by other pairs of operations and the same table computes something else:

| $(\oplus, \otimes)$ | On the alignment grid or HMM trellis | Algorithm |
|---|---|---|
| $(\max, +)$ | best score | alignment, Viterbi in log space |
| $(\min, +)$ | least cost | edit distance, shortest path |
| $(\max, \times)$ | most probable path | Viterbi |
| $(+, \times)$ | total probability, or number of paths | forward algorithm, counting alignments |

The forward and Viterbi algorithms differ only in replacing a sum by a maximum.[^durbin3] Pairing $(\max, +)$ with a count gives the number of optimal alignments (Exercise 6). Recognizing the algebra lets one implementation serve several algorithms ([[Shortest Path#Advanced (L3)]]).

## Frontier (M1)

- **The quadratic wall.** Exact alignment fills $nm$ cells. Striped SIMD layouts of Smith-Waterman ran 2 to 8 times faster than earlier SIMD implementations, at over 3 billion cell updates per second.[^farrar] The wavefront algorithm computes exact gap-affine alignments in $O(ns)$ time and $O(s^2)$ memory, where $s$ is the alignment score, so similar sequences cost almost linear time.[^wfa] Both keep the recurrence and change which cells are computed, and in which order.
- **Banded DP.** If an optimal alignment uses at most $k$ insertions and deletions, its path stays within $|i - j| \le k$ of the diagonal, so restricting the table to that band costs $O(kn)$ and is exact; with too narrow a band the result is only a lower bound on the score.
- **Chaining.** Seed-based comparison of long sequences ([[Seed and Extend]]) can select, among exact seed matches, a colinear chain of maximal weight: a DP over anchors sorted by position, the two-dimensional cousin of the worked example below.
- **Posteriors instead of a single path.** Running the $(+, \times)$ version forward and backward on a pair HMM gives the posterior probability that $x_i$ is aligned to $y_j$, a measure of confidence in each column that a single traceback cannot provide ([[Pair Hidden Markov Model]], [[Forward-Backward Algorithm]]).[^durbin4]

## Mathematical representation

- **Subproblem DAG**: a finite set of states $\mathcal{S}$ and arcs $A \subseteq \mathcal{S} \times \mathcal{S}$, with $(s', s) \in A$ when the value of $s$ uses the value of $s'$; $A$ must be acyclic. Base states $B$ (sources) have given values $V(b)$.
- **Recurrence** (Bellman equation): for $s \notin B$,
$$V(s) = \bigoplus_{(s', s) \in A} \big( V(s') \otimes c(s', s) \big),$$
with $c(s', s)$ the contribution of the choice and $(\oplus, \otimes) = (\max, +)$ for scores, $(\min, +)$ for costs, $(+, \times)$ for counts and probabilities.
  > [!tip] In plain words
  > For each state $s'$ that $s$ depends on, combine its value with the contribution of the step ($\otimes$), then merge the candidates ($\oplus$). For the cheapest route to a town: add the last stretch to each known cost, and keep the smallest total.
- **Correctness**: strong induction along a topological order $s_1, s_2, \dots$: when $s_k$ is evaluated, every predecessor has a correct value, and optimal substructure makes the recurrence correct.
- **Cost**: time $\sum_{s} \mathrm{indeg}(s) \cdot t_{\text{op}} = O(|A|)$ when each term costs $O(1)$, plus $O(|\mathcal{S}|)$; memory $O(|\mathcal{S}|)$ for full traceback, or the largest set of values still needed by future states (two rows for alignment).
- **Naive recursion** costs the number of root-to-leaf paths instead of the number of arcs. For Fibonacci, $C(n) = C(n-1) + C(n-2) + 1$ with $C(0) = C(1) = 1$; $D(n) = C(n) + 1$ satisfies the Fibonacci recurrence with $D(0) = D(1) = 2$, so $C(n) = 2F(n+1) - 1$, which grows like $\varphi^n$ with $\varphi = (1 + \sqrt 5)/2$. For $n = 25$: $2 \times 121{,}393 - 1 = 242{,}785$.

## Computational representation

Fibonacci three ways, then the dynamic program of the worked example (choose non-overlapping candidate exons of maximal total score), with traceback and a brute-force test:

```python
from bisect import bisect_right
from functools import lru_cache
import itertools
import random

calls = 0


def fib_naive(n):
    global calls
    calls += 1
    return n if n < 2 else fib_naive(n - 1) + fib_naive(n - 2)


@lru_cache(maxsize=None)
def fib_memo(n):                      # top-down: recursion + cache
    return n if n < 2 else fib_memo(n - 1) + fib_memo(n - 2)


def fib_table(n):                     # bottom-up, keeping only the last two values
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a


print(fib_naive(25), calls, fib_memo(25), fib_memo.cache_info().currsize, fib_table(25))


def chain(exons):
    """Max-score set of pairwise disjoint intervals. exons: (start, end, score, name)."""
    ex = sorted(exons, key=lambda e: e[1])                      # by end coordinate
    ends = [e[1] for e in ex]
    # p[j] = number of exons (among the first j-1) ending at or before exon j starts
    p = [bisect_right(ends, ex[j][0], 0, j) for j in range(len(ex))]
    opt = [0] * (len(ex) + 1)                                   # opt[j]: best of first j
    for j in range(1, len(ex) + 1):
        opt[j] = max(opt[j - 1], ex[j - 1][2] + opt[p[j - 1]])  # skip or take exon j
    chosen, j = [], len(ex)                                     # traceback
    while j > 0:
        if ex[j - 1][2] + opt[p[j - 1]] >= opt[j - 1]:           # exon j was taken
            chosen.append(ex[j - 1][3])
            j = p[j - 1]
        else:
            j -= 1
    return opt[-1], chosen[::-1], opt, p


EXONS = [(0, 4, 3, "e1"), (2, 7, 5, "e2"), (5, 9, 4, "e3"),
         (6, 12, 7, "e4"), (10, 14, 2, "e5"), (11, 16, 4, "e6")]   # invented
best, chosen, opt, p = chain(EXONS)
print(best, chosen, opt, p)


def brute(exons):
    return max(sum(e[2] for e in sub)
               for k in range(len(exons) + 1)
               for sub in itertools.combinations(sorted(exons), k)
               if all(a[1] <= b[0] for a, b in zip(sub, sub[1:])))


random.seed(4)
for _ in range(500):
    ex = []
    for i in range(random.randint(0, 8)):
        s = random.randint(0, 30)
        ex.append((s, s + random.randint(1, 10), random.randint(1, 9), f"x{i}"))
    assert chain(ex)[0] == brute(ex)
```

```text
75025 242785 75025 26 75025
11 ['e1', 'e3', 'e6'] [0, 3, 5, 7, 10, 10, 11] [0, 0, 1, 1, 3, 3]
```

`p` is found by binary search on the sorted end coordinates ([[Binary Search]]), because exon $j$ is compatible exactly with the exons ending at or before its start. Python lists are 0-based: `p[j-1]` is $p(j)$ in the table below.

## Worked example

> [!example] Choosing candidate exons: weighted interval scheduling
> Six candidate exons (invented coordinates and scores) on one strand; choose non-overlapping ones with maximal total score, a toy version of gene-structure prediction (real gene finders use [[Hidden Markov Model|HMMs]]).
>
> **SRTBOT.** Sort by end. **S**: $\mathrm{OPT}(j)$ = best total using exons $1..j$. **R**: exon $j$ is either skipped or taken, and if taken, only exons ending by its start remain: $\mathrm{OPT}(j) = \max(\mathrm{OPT}(j-1),\ w_j + \mathrm{OPT}(p(j)))$, with $p(j)$ the number of exons among $1..j-1$ that end at or before exon $j$ starts. **T**: $j = 1, 2, \dots$ **B**: $\mathrm{OPT}(0) = 0$. **O**: $\mathrm{OPT}(6)$. **T**: $O(n \log n)$ with sorting and binary search.
>
> | $j$ | exon | interval | $w_j$ | $p(j)$ | skip: $\mathrm{OPT}(j-1)$ | take: $w_j + \mathrm{OPT}(p(j))$ | $\mathrm{OPT}(j)$ |
> |---|---|---|---|---|---|---|---|
> | 1 | e1 | [0, 4) | 3 | 0 | 0 | 3 + 0 = 3 | **3** |
> | 2 | e2 | [2, 7) | 5 | 0 | 3 | 5 + 0 = 5 | **5** |
> | 3 | e3 | [5, 9) | 4 | 1 | 5 | 4 + 3 = 7 | **7** |
> | 4 | e4 | [6, 12) | 7 | 1 | 7 | 7 + 3 = 10 | **10** |
> | 5 | e5 | [10, 14) | 2 | 3 | 10 | 2 + 7 = 9 | **10** |
> | 6 | e6 | [11, 16) | 4 | 3 | 10 | 4 + 7 = 11 | **11** |
>
> **Traceback.** $j = 6$: take wins (11 > 10), keep e6, jump to $p(6) = 3$. $j = 3$: take wins (7 > 5), keep e3, jump to 1. $j = 1$: keep e1, jump to 0. Optimum {e1, e3, e6}, score 11.
>
> Greedy rules fail here: taking the highest score first grabs e4 (7), after which only e1 fits (total 10); earliest finish, optimal when all weights are equal ([[Greedy Algorithm]]), picks e1, e3, e5 (total 9). Comparing "skip" and "take" for every exon is exactly what greedy does not do.

## Common misconceptions

> [!warning] "Dynamic programming means filling a table"
> The table is one way to store values. The method is the choice of subproblems, the recurrence and an order in which inputs are ready; memoized recursion is dynamic programming with no table in sight. Starting from the table, and not from the state, is the usual cause of wrong recurrences.

> [!warning] "Every optimization problem has optimal substructure"
> The longest simple path in a general graph does not: halves of an optimal path are not optimal for their own subproblems, because they must avoid each other's vertices. When substructure fails, the state must grow (here, to the set of visited vertices) and the DP becomes exponential.

> [!warning] "A dynamic programming algorithm is polynomial"
> Its time is the number of states times the work per state. Subset states give $2^n$; amount states give pseudo-polynomial $O(nW)$, exponential in the number of bits of $W$. Count the states before calling an algorithm efficient.

> [!warning] "Memoization speeds up any recursion"
> Only when subproblems repeat. Merge sort's do not, so a cache only costs memory. And if a state can depend on itself, memoized recursion never terminates: the dependencies must form a DAG.

## Exercises

> [!question] Exercise 1 (L2)
> Coins have values 1, 3 and 4 (greedy fails on 6, see [[Greedy Algorithm]]). Write the SRTBOT of "fewest coins for amount $a$", fill the table up to 6, and trace back the solution.

> [!success]- Solution
> **S**: $C(a)$ = fewest coins summing to $a$. **R**: $C(a) = 1 + \min_{c \in \{1,3,4\},\, c \le a} C(a - c)$. **T**: increasing $a$. **B**: $C(0) = 0$. **O**: $C(6)$. **T**: $O(3A)$.
> $C(0..6) = 0, 1, 2, 1, 1, 2, 2$. For $a = 6$: options $1 + C(5) = 3$, $1 + C(3) = 2$, $1 + C(2) = 3$; the best is coin 3, then $C(3) = 1$ via coin 3: $6 = 3 + 3$.

> [!question] Exercise 2 (L2)
> Recompute the worked example with the score of e4 raised from 7 to 9. Which exons are chosen?

> [!success]- Solution
> Rows 1 to 3 are unchanged: 3, 5, 7. Row 4: $\max(7,\ 9 + \mathrm{OPT}(1) = 12) = 12$. Row 5: $\max(12,\ 2 + 7) = 12$. Row 6: $\max(12,\ 4 + 7 = 11) = 12$. Traceback: skip e6, skip e5, take e4, jump to $p(4) = 1$, take e1. Optimum {e1, e4}, score 12: a local change in one score changed the whole solution, which only a method comparing all options detects.

> [!question] Exercise 3 (L2)
> Given per-residue scores $a_1, \dots, a_n$ (invented: 2, −3, 4, −1, 2, −5, 3), find the contiguous segment with maximal total, in $O(n)$. How does this relate to local alignment?

> [!success]- Solution
> **S**: $B(i)$ = best total of a segment **ending at** $i$. **R**: $B(i) = \max(B(i-1), 0) + a_i$: extend the best segment ending at $i - 1$, or start afresh if it is negative. **O**: $\max_i B(i)$. Values: 2, −1, 4, 3, 5, 0, 3; the maximum 5 is the segment of positions 3 to 5 (4, −1, 2). The "or start afresh at 0" is the same move as the 0 in the Smith-Waterman recurrence: local alignment is this idea on a two-dimensional grid.

> [!question] Exercise 4 (L3, Python)
> Implement the interval recurrence for base-pair maximization (pairs A-U, G-C, G-U; at least 3 unpaired bases in a hairpin loop) with a traceback in dot-bracket notation, and fold the invented RNA `GGGAAAUCC`.

> [!success]- Solution
> ```python
> PAIRS = {("A", "U"), ("U", "A"), ("G", "C"), ("C", "G"), ("G", "U"), ("U", "G")}
>
> def nussinov(rna, min_loop=3):
>     n = len(rna)
>     N = [[0] * n for _ in range(n)]
>     for span in range(min_loop + 1, n):              # interval length - 1, increasing
>         for i in range(n - span):
>             j = i + span
>             best = max(N[i + 1][j], N[i][j - 1])     # i or j unpaired
>             if (rna[i], rna[j]) in PAIRS:
>                 best = max(best, N[i + 1][j - 1] + 1)  # i pairs with j
>             for k in range(i + 1, j):                # split into two independent parts
>                 best = max(best, N[i][k] + N[k + 1][j])
>             N[i][j] = best
>     return N
>
> def traceback(rna, N, i, j, s, min_loop=3):
>     if j - i <= min_loop:
>         return
>     if N[i][j] == N[i + 1][j]:
>         traceback(rna, N, i + 1, j, s)
>     elif N[i][j] == N[i][j - 1]:
>         traceback(rna, N, i, j - 1, s)
>     elif (rna[i], rna[j]) in PAIRS and N[i][j] == N[i + 1][j - 1] + 1:
>         s[i], s[j] = "(", ")"
>         traceback(rna, N, i + 1, j - 1, s)
>     else:
>         for k in range(i + 1, j):
>             if N[i][j] == N[i][k] + N[k + 1][j]:
>                 traceback(rna, N, i, k, s)
>                 traceback(rna, N, k + 1, j, s)
>                 return
>
> rna = "GGGAAAUCC"
> N = nussinov(rna)
> s = ["."] * len(rna)
> traceback(rna, N, 0, len(rna) - 1, s)
> print(N[0][-1], rna, "".join(s))   # 3 GGGAAAUCC (((...)))
> ```
>
> A hairpin of three pairs (G-C, G-C, G-U) closing the AAA loop. $O(n^2)$ states, $O(n)$ splits each: $O(n^3)$ time. Maximizing pairs ignores stacking energies, which is why energy-based models replaced it.

> [!question] Exercise 5 (L3)
> The 0/1 knapsack (capacity $W$, $n$ items with integer weights) has the DP $K(i, c) = \max(K(i-1, c),\ v_i + K(i-1, c - w_i))$ in $O(nW)$. Why is this not a polynomial-time algorithm for an NP-hard problem, and what happens with real-valued weights?

> [!success]- Solution
> The input encodes $W$ in about $\log_2 W$ bits, so $O(nW) = O(n \cdot 2^{\log_2 W})$ is exponential in the input size: adding 30 bits to $W$ multiplies the table by about $10^9$. The algorithm is polynomial only when $W$ is bounded by a polynomial in $n$ (pseudo-polynomial). With real weights the state "remaining capacity" takes up to $2^n$ distinct values (one per subset), and the table is no longer bounded by $W$.

> [!question] Exercise 6 (M1, Python)
> Extend global alignment (match +1, mismatch −1, gap −2) so that each cell stores the pair (best score, number of optimal alignments reaching it). Count the optimal alignments of `AAA` with `AA`, and of the invented pair `GATTACA`, `GCATGCA`.

> [!success]- Solution
> ```python
> def count_optimal(x, y, match=1, mismatch=-1, gap=-2):
>     n, m = len(x), len(y)
>     F = [[None] * (m + 1) for _ in range(n + 1)]
>     F[0][0] = (0, 1)
>     for i in range(n + 1):
>         for j in range(m + 1):
>             if i == j == 0:
>                 continue
>             cands = []
>             if i and j:
>                 s = match if x[i - 1] == y[j - 1] else mismatch
>                 cands.append((F[i - 1][j - 1][0] + s, F[i - 1][j - 1][1]))
>             if i:
>                 cands.append((F[i - 1][j][0] + gap, F[i - 1][j][1]))
>             if j:
>                 cands.append((F[i][j - 1][0] + gap, F[i][j - 1][1]))
>             best = max(c[0] for c in cands)
>             F[i][j] = (best, sum(c[1] for c in cands if c[0] == best))   # (max, +) and (+, x)
>     return F[n][m]
>
> print(count_optimal("AAA", "AA"), count_optimal("GATTACA", "GCATGCA"))   # (0, 3) (1, 1)
> ```
>
> The count of a cell is the sum of the counts of the predecessors that achieve the maximum: $(\max, +)$ on scores combined with $(+, \times)$ on counts. `AAA`/`AA` has 3 co-optimal alignments (the gap can face any of the three A's), a reminder that "the" optimal alignment is often one of several, and that a traceback's tie-breaking rule decides which one you see.

## Mastery checklist

- [ ] 1 Recognized: I can state optimal substructure and overlapping subproblems, and name four bioinformatics algorithms that are dynamic programs.
- [ ] 2 Understood: I can write the SRTBOT of alignment and of weighted interval scheduling, and explain why a DP is a longest or shortest path in a DAG of subproblems.
- [ ] 3 Practiced: I can implement memoized and tabulated versions with traceback, test them against brute force, and estimate time and memory from the number of states.
- [ ] 4 Applied: in [[04-alignment-engine]], I implement global and local alignment with traceback, a linear-space score, and measure runtime against the $nm$ prediction on real sequences.
- [ ] 5 Explained: I can teach when DP fails (no substructure, cyclic dependencies, exponential or pseudo-polynomial states), the semiring view linking alignment, Viterbi and forward, and how banding, SIMD and wavefronts beat the quadratic wall.

## References

[^clrs14]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), ch. 14 "Dynamic Programming": optimal substructure and overlapping subproblems, top-down memoization and bottom-up order, subproblem graphs, reconstructing a solution, and the longest simple path as a problem without optimal substructure.
[^6006-l15]: [[MIT 6.006 - Introduction to Algorithms]], Spring 2020, lecture 15 "Dynamic Programming, Part 1" (the SRTBOT framework, Fibonacci, DAGs).
[^bellman]: [[Dynamic Programming (Bellman)]], Princeton University Press (1957): the book that named the method and stated the principle of optimality.
[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "How Do We Compare Biological Sequences?" (alignment graph, longest paths in a DAG, topological ordering of a dynamic program).
[^durbin2]: [[Biological Sequence Analysis (Durbin)]], ch. 2 "Pairwise alignment" (alignment by dynamic programming, traceback).
[^durbin3]: [[Biological Sequence Analysis (Durbin)]], ch. 3 "Markov chains and hidden Markov models" (Viterbi and forward algorithms).
[^durbin4]: [[Biological Sequence Analysis (Durbin)]], ch. 4 "Pairwise alignment using HMMs" (pair HMMs, probabilistic alignment).
[^durbin10]: [[Biological Sequence Analysis (Durbin)]], ch. 10 "RNA structure analysis" (secondary structure prediction by dynamic programming).
[^stanford3]: [[Coursera Stanford - Algorithms Specialization]], course 3 "Greedy Algorithms, Minimum Spanning Trees, and Dynamic Programming": knapsack, sequence alignment, optimal search trees.
[^jones]: [[An Introduction to Bioinformatics Algorithms (Jones)]], space-efficient sequence alignment by divide and conquer.
[^zuker]: [[Zuker 1981 - Optimal Computer Folding of Large RNA Sequences]], *Nucleic Acids Research* 9(1):133-148.
[^farrar]: [[Farrar 2007 - Striped Smith-Waterman Speeds Database Searches Six Times over Other SIMD Implementations]], *Bioinformatics* 23(2):156-161 (abstract: 2 to 8 times faster than other SIMD implementations, over 3 billion cell updates per second).
[^wfa]: [[Marco-Sola 2021 - Fast Gap-Affine Pairwise Alignment Using the Wavefront Algorithm]], *Bioinformatics* 37(4):456-463.
