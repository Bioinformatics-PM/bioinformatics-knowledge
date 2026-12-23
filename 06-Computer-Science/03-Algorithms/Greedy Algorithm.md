---
aliases:
  - Greedy Method
  - Greedy Strategy
  - Exchange Argument
  - Interval Scheduling
  - Activity Selection
  - Huffman Coding
  - Huffman Code
  - Algorithme glouton
tags:
  - type/concept
  - domain/computer-science
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Proof Techniques]]"
  - "[[Mathematical Induction]]"
  - "[[Sorting]]"
  - "[[Big O Notation]]"
  - "[[Heap]]"
related:
  - "[[Dynamic Programming]]"
  - "[[Minimum Spanning Tree]]"
  - "[[Shortest Path]]"
  - "[[Approximation Algorithm]]"
  - "[[Heuristic Algorithm]]"
  - "[[Shannon Entropy]]"
  - "[[Data Compression]]"
  - "[[Neighbor Joining]]"
  - "[[Genome Assembly]]"
  - "[[Motif Finding]]"
projects:
  - "[[08-phylogenetic-engine]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Introduction to Algorithms (Cormen)]]"
  - "[[MIT 6.046J - Design and Analysis of Algorithms]]"
  - "[[Coursera Stanford - Algorithms Specialization]]"
  - "[[Huffman 1952 - A Method for the Construction of Minimum-Redundancy Codes]]"
  - "[[Information Theory, Inference, and Learning Algorithms (MacKay)]]"
  - "[[An Introduction to Bioinformatics Algorithms (Jones)]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
---

# Greedy Algorithm

> [!abstract]
> A greedy algorithm builds a solution one irrevocable, locally best choice at a time; it is optimal only when an exchange argument proves that some optimal solution agrees with each choice, and otherwise it is a heuristic.

## Definition

A **greedy algorithm** makes, at each step, the choice that looks best at that moment, never reconsiders it, and solves the single subproblem that remains. It returns an optimal solution when the problem has two properties:[^clrs15][^6046-l12]

- **greedy-choice property**: some optimal solution contains the greedy first choice;
- **optimal substructure**: an optimal solution consists of that choice plus an optimal solution of the remaining subproblem.

## Why it matters

- **Fast and simple when it is correct.** Sorting plus one scan: interval scheduling and Huffman coding run in $O(n \log n)$. [[Minimum Spanning Tree]] algorithms and Dijkstra's [[Shortest Path]] algorithm are greedy algorithms whose greedy choice is proved by the same kind of argument.[^6046-l12]
- **Compression.** A Huffman code is the optimal per-symbol prefix code for given symbol frequencies;[^huffman] it is the textbook entry point to [[Data Compression]] and to the entropy bound of [[Shannon Entropy]].
- **Heuristics in bioinformatics.** Many tools make greedy choices without an optimality proof: greedy motif search,[^compeau] greedy sorting of genome rearrangements,[^jones] the agglomeration steps of [[Neighbor Joining]] ([[08-phylogenetic-engine]]), and assemblers that merge the reads with the longest overlap ([[Genome Assembly]]). Knowing when greedy is provably right tells you when such a result is only one plausible answer.

## Core (L2)

### The pattern

```text
GREEDY(candidates):
    S ← ∅
    for c in candidates, in the order of a greedy rule:
        if S ∪ {c} is feasible:
            S ← S ∪ {c}          # irrevocable
    return S
```

The whole difficulty is the rule. Plausible rules are often wrong, so a greedy algorithm without a proof is a guess.

### Interval scheduling and the exchange argument

**Problem.** Given $n$ half-open intervals $[s_i, f_i)$ (talk slots, a machine's jobs, candidate hits on one strand of a sequence), choose a largest set of pairwise disjoint intervals.

![[interval-scheduling-greedy-rules.svg]]

*Two natural rules fail on small inputs; earliest finish is optimal (intervals invented).*

**Greedy rule: earliest finish time first.**[^clrs15][^6046-l1] Sort by $f_i$; take an interval whenever it starts at or after the finish of the last interval taken.

**Exchange argument.** Let $g$ be the interval with the earliest finish and $O$ any optimal solution, with $o$ its earliest-finishing interval. Then $f_g \le f_o$. Replace $o$ by $g$: every other interval of $O$ starts at or after $f_o \ge f_g$, so $O' = O \setminus \{o\} \cup \{g\}$ is still feasible and $|O'| = |O|$. Hence some optimal solution contains $g$ (greedy choice). What remains is the same problem on the intervals that start at or after $f_g$ (optimal substructure), and induction on $n$ finishes the proof.

The template is general: take an optimal solution, **exchange** one of its elements for the greedy choice, and show the solution does not get worse.

### Huffman coding

A **prefix code** gives each symbol a binary codeword such that no codeword is a prefix of another, so a bit string decodes left to right without separators. Prefix codes are the leaves of a binary tree (0 = left, 1 = right); with frequencies $f(c)$ and leaf depths $d_T(c)$, the expected length per symbol is

$$B(T) = \sum_{c \in C} f(c)\, d_T(c).$$

> [!tip] In plain words
> For each symbol, multiply its frequency by the length of its codeword, and add up: the average number of bits per symbol. With frequencies 0.5, 0.25, 0.25 and codewords of 1, 2 and 2 bits, it is 1.5 bits.

**Huffman's rule:** repeatedly merge the two least frequent trees into one whose frequency is their sum.[^huffman][^clrs15][^stanford] With a [[Heap]] of trees, $n - 1$ merges cost $O(n \log n)$.

**Why it is optimal (two exchange steps).**

1. *Greedy choice.* Let $x, y$ be the two least frequent symbols, and $T$ an optimal tree. In an optimal tree every internal node has two children (otherwise contracting a one-child node shortens codewords), so some deepest leaves $a, b$ are siblings. Swapping $x$ and $a$ changes the cost by $B(T) - B(T') = (f(a) - f(x))(d_T(a) - d_T(x)) \ge 0$, because $f(a) \ge f(x)$ and $d_T(a) \ge d_T(x)$. Do the same for $y$ and $b$: some optimal tree has $x, y$ as deepest siblings.
2. *Substructure.* Replace $x, y$ by a new symbol $z$ with $f(z) = f(x) + f(y)$. Every tree $T$ with $x, y$ as siblings corresponds to a tree $T_z$ with $B(T) = B(T_z) + f(x) + f(y)$. The added term is a constant, so an optimal $T_z$ gives an optimal $T$.

### When greedy fails

| Problem | Natural greedy rule | Counterexample | Correct method |
|---|---|---|---|
| Coin change with coins $\{1, 3, 4\}$ | largest coin first | 6 = 4+1+1 (3 coins) vs 3+3 (2) | [[Dynamic Programming]] |
| 0/1 knapsack | best value per weight first | Exercise 4 | dynamic programming (pseudo-polynomial) |
| Weighted interval scheduling | earliest finish | one heavy long interval beats two light short ones | dynamic programming ([[Dynamic Programming#Worked example]]) |
| Shortest common superstring | merge the longest overlap | Exercise 6 | NP-hard: [[Approximation Algorithm]], [[Heuristic Algorithm]] |

Greedy fails when an early choice destroys options that an optimal solution needs; dynamic programming then compares all choices instead of committing to one.

## Advanced (L3)

### Two proof styles

- **Exchange**: transform an optimal solution into the greedy one step by step without loss (interval scheduling, Huffman, the cut property of [[Minimum Spanning Tree]]).
- **Greedy stays ahead**: show by induction that after each step the greedy partial solution is at least as good as any other by some measure. For interval scheduling: the $k$-th greedy interval finishes no later than the $k$-th interval of any feasible solution. Dijkstra's invariant in [[Shortest Path]] has this shape.

### Interval partitioning: a lower bound met by greedy

To place all intervals in as few rows as possible with no overlap inside a row (stacking reads or features in a genome browser track is this problem), sort by start and reuse the row that became free earliest, else open a new row. Let the **depth** $D$ be the maximum number of intervals covering one point. Any solution needs $D$ rows, since those $D$ intervals pairwise overlap. Greedy opens row $k + 1$ only when the new interval overlaps $k$ intervals that all contain its start point, so it never exceeds $D$ (Exercise 5). This "matching a lower bound" argument is the third way to prove a greedy algorithm optimal.

### Greedy without a guarantee

For NP-hard problems ([[NP-Completeness]]), greedy rules are used as fast heuristics, and Stage 3 asks how far from optimal they can be. The longest-overlap merge for a shortest superstring can produce a superstring almost twice as long as the optimum on a three-read family (Exercise 6); bounding that loss in the worst case is the job of an [[Approximation Algorithm]] analysis. Greedy motif search keeps, at each step, the best k-mer given the motifs already chosen, and depends on the order of the sequences.[^compeau] Treat such outputs as candidates to refine ([[Heuristic Algorithm]], [[Local Search]]).

## Mathematical representation

- An instance: a finite ground set $E$, a family $\mathcal{F} \subseteq 2^E$ of feasible subsets, and an objective $w : \mathcal{F} \to \mathbb{R}$ to maximize (or minimize).
- Greedy choice: $\exists\, S^* \in \arg\max_{S \in \mathcal{F}} w(S)$ with $g \in S^*$, where $g$ is the element chosen by the rule.
- Optimal substructure: $S^* \setminus \{g\}$ is optimal for the residual instance $\mathcal{F}_g = \{S \setminus \{g\} : g \in S \in \mathcal{F}\}$ (for interval scheduling, the intervals compatible with $g$).
- Prefix codes: codeword lengths $\ell_1, \dots, \ell_n$ of a prefix code satisfy the **Kraft inequality** $\sum_i 2^{-\ell_i} \le 1$, because leaf $i$ "owns" a fraction $2^{-\ell_i}$ of the $2^{\ell_{\max}}$ strings of maximal length and leaves own disjoint sets. The expected length $L = \sum_i p_i \ell_i$ of an optimal prefix code satisfies $H \le L < H + 1$, with $H = -\sum_i p_i \log_2 p_i$ the entropy.[^mackay]
- Interval depth: $D = \max_t \left|\{i : s_i \le t < f_i\}\right|$.

## Computational representation

Earliest finish first, tested against brute force on random inputs (the habit recommended for the whole learning path), then Huffman coding with `heapq`, then a coin system on which greedy fails, compared with the dynamic program:

```python
import heapq
import itertools
import math
import random


def earliest_finish(intervals):
    """Maximum set of pairwise compatible half-open intervals [s, f)."""
    chosen, last_finish = [], float("-inf")
    for s, f in sorted(intervals, key=lambda iv: iv[1]):
        if s >= last_finish:            # compatible with everything chosen so far
            chosen.append((s, f))
            last_finish = f
    return chosen


def brute_force(intervals):
    """Size of the largest compatible subset, by trying every subset."""
    for k in range(len(intervals), 0, -1):
        for sub in itertools.combinations(sorted(intervals), k):
            if all(a[1] <= b[0] for a, b in zip(sub, sub[1:])):
                return k
    return 0


random.seed(1)
for _ in range(300):                    # random tests against brute force
    ivs = []
    for _ in range(random.randint(1, 8)):
        s = random.randint(0, 20)
        ivs.append((s, s + random.randint(1, 8)))
    assert len(earliest_finish(ivs)) == brute_force(ivs)

hits = [(1, 4), (3, 5), (0, 6), (5, 7), (3, 9), (5, 9), (6, 10), (8, 11)]  # invented
print(earliest_finish(hits))


def huffman(freq):
    """Optimal prefix code: repeatedly merge the two least frequent trees."""
    heap = [(f, i, {sym: ""}) for i, (sym, f) in enumerate(freq.items())]
    heapq.heapify(heap)
    tiebreak = len(heap)
    while len(heap) > 1:
        f1, _, code1 = heapq.heappop(heap)   # least frequent
        f2, _, code2 = heapq.heappop(heap)   # second least frequent
        merged = {s: "0" + c for s, c in code1.items()}
        merged.update({s: "1" + c for s, c in code2.items()})
        heapq.heappush(heap, (f1 + f2, tiebreak, merged))
        tiebreak += 1
    return heap[0][2]


freq = {"A": 0.40, "T": 0.30, "C": 0.20, "G": 0.10}   # invented composition
code = huffman(freq)
avg = sum(freq[s] * len(c) for s, c in code.items())
entropy = -sum(p * math.log2(p) for p in freq.values())
print(dict(sorted(code.items())), round(avg, 3), round(entropy, 3))


def greedy_coins(amount, coins):
    count = 0
    for c in sorted(coins, reverse=True):
        count += amount // c
        amount %= c
    return count


def optimal_coins(amount, coins):
    best = [0] + [math.inf] * amount
    for a in range(1, amount + 1):
        best[a] = 1 + min(best[a - c] for c in coins if c <= a)
    return best[amount]


for coins in ([1, 3, 4], [1, 5, 10, 25], [1, 5, 10, 20, 25]):
    bad = [a for a in range(1, 100) if greedy_coins(a, coins) > optimal_coins(a, coins)]
    print(coins, bad[:5], len(bad))
```

```text
[(1, 4), (5, 7), (8, 11)]
{'A': '0', 'C': '111', 'G': '110', 'T': '10'} 1.9 1.846
[1, 3, 4] [6, 10, 14, 18, 22] 24
[1, 5, 10, 25] [] 0
[1, 5, 10, 20, 25] [40, 41, 42, 43, 44] 15
```

The tuple `(f, i, tree)` breaks frequency ties with a counter so that `heapq` never compares two dictionaries. Adding a 20-unit coin to a system on which greedy is optimal breaks it from 40 on (25+10+5 versus 20+20): greedy correctness is a property of the instance family, not of the rule.

## Worked example

> [!example] Huffman code for a skewed base composition
> Invented composition: A 0.40, T 0.30, C 0.20, G 0.10. A fixed-length code needs $\log_2 4 = 2$ bits per base.
> 1. Merge the two smallest, G (0.10) and C (0.20), into a tree of weight 0.30.
> 2. The smallest are now T (0.30) and {G, C} (0.30): merge them into 0.60.
> 3. Merge A (0.40) with that tree: 1.00, the root.
>
> Reading the edges (0 left, 1 right): A = `0`, T = `10`, G = `110`, C = `111`. Expected length $0.4 \cdot 1 + 0.3 \cdot 2 + 0.2 \cdot 3 + 0.1 \cdot 3 = 1.9$ bits per base, 5 % less than 2 bits, and above the entropy $H = 1.846$ bits, as the bound $H \le L < H + 1$ requires. The string `AATAC` encodes as `0 0 10 0 111` = `00100111` (8 bits instead of 10) and decodes unambiguously from the left because no codeword is a prefix of another. With uniform base frequencies Huffman returns the 2-bit code: there is nothing to gain.

## Common misconceptions

> [!warning] "It works on my examples, so the greedy rule is correct"
> Earliest start and shortest interval first look reasonable and fail on three or four intervals (figure above). Correctness needs a proof (exchange, stays ahead, or a matching lower bound) or a brute-force test that hunts for counterexamples.

> [!warning] "Greedy and dynamic programming are alternatives for the same problems"
> When greedy is provably optimal, dynamic programming also works but explores choices greedy never needs. When greedy is not provably optimal, it is a heuristic, and dynamic programming (or an exact search) is required for the optimum. The choice is dictated by the greedy-choice property, not by taste.

> [!warning] "Huffman coding always compresses sequences"
> It only exploits unequal symbol frequencies, one symbol at a time. For nearly uniform A, C, G, T it gives 2 bits per base, and no symbol code uses less than 1 bit per symbol. Compressors that beat this model the context of each symbol ([[Data Compression]]).

> [!warning] "A greedy bioinformatics heuristic returns the best tree, assembly or motif"
> Neighbor joining, greedy assembly and greedy motif search commit to early choices that later evidence might reverse. Their output is a good candidate, and its quality is an empirical question.

## Exercises

> [!question] Exercise 1 (L2)
> Apply earliest finish first to A $[0,3)$, B $[2,5)$, C $[4,7)$, D $[1,8)$, E $[6,9)$, F $[8,10)$. Is the result optimal?

> [!success]- Solution
> Sorted by finish: A (3), B (5), C (7), D (8), E (9), F (10). Take A; B starts at 2 < 3, skip; take C (4 ≥ 3); D starts at 1, skip; E starts at 6 < 7, skip; take F (8 ≥ 7). Result {A, C, F}, size 3, optimal by the exchange argument. Check: all intervals lie in $[0, 10)$, and the four shortest already have total length $2 + 3 + 3 + 3 = 11 > 10$, so no four are disjoint.

> [!question] Exercise 2 (L2)
> Show that **latest start first** (scan by decreasing $s_i$, keep an interval if it finishes at or before the start of the last one kept) is also optimal.

> [!success]- Solution
> Reverse time: map $[s, f)$ to $(-f, -s]$. Disjointness is preserved, and latest start in the original is earliest finish in the reversed instance, which is optimal. Equivalently, redo the exchange argument with the interval whose start is largest.

> [!question] Exercise 3 (L2)
> Build a Huffman code for the invented counts A 30, C 20, G 20, T 25, N 5 (per 100 symbols). Compare its expected length with a fixed-length code and with the entropy (2.166 bits).

> [!success]- Solution
> Merge N (5) + C (20) = 25; then G (20) + T (25) = 45 (or G with {N, C}: a tie, same cost); then A (30) + {N, C} (25) = 55; then 45 + 55. Depths: A, G, T at 2; C, N at 3. Expected length $(2 \cdot 75 + 3 \cdot 25)/100 = 2.25$ bits, against 3 bits for a fixed-length code over 5 symbols, and $H = 2.166 \le 2.25 < 3.166$.

> [!question] Exercise 4 (L3)
> In the **fractional** knapsack you may take any fraction of each item; in the **0/1** knapsack, all or nothing. Prove that taking items by decreasing value per unit weight is optimal for the fractional version, and show it fails for the 0/1 version with capacity 50 and items (value, weight) = (60, 10), (100, 20), (120, 30).

> [!success]- Solution
> *Fractional, exchange:* let item 1 have the highest density $v_1/w_1$. If an optimal solution takes less than $\min(w_1, W)$ of item 1 ($W$ the capacity), it carries some weight $\varepsilon$ of another item $j$ with $v_j/w_j \le v_1/w_1$; replacing $\varepsilon$ of $j$ by $\varepsilon$ of item 1 changes the value by $\varepsilon (v_1/w_1 - v_j/w_j) \ge 0$. Repeat, then recurse on the remaining capacity.
> *0/1:* densities 6, 5, 4. Greedy takes items 1 and 2 (weight 30, value 160) and item 3 no longer fits. Items 2 and 3 weigh 50 and are worth 220. Dividing items is what made the exchange possible.

> [!question] Exercise 5 (L3, Python)
> Implement interval partitioning (sort by start, reuse the row that frees earliest with a heap) and check on the invented reads (0,5), (1,4), (2,9), (4,7), (5,8), (6,10), (8,12), (9,11) that it uses exactly $D$ rows. Prove $\text{rows} = D$ in general.

> [!success]- Solution
> ```python
> import heapq
>
> def interval_partition(intervals):
>     free, rows = [], {}            # heap of (end of last interval, row)
>     for s, f in sorted(intervals):
>         if free and free[0][0] <= s:
>             _, r = heapq.heappop(free)
>         else:
>             r = len(set(rows.values()))
>         rows[(s, f)] = r
>         heapq.heappush(free, (f, r))
>     return rows
>
> def depth(intervals):
>     events = sorted([(s, 1) for s, _ in intervals] + [(f, -1) for _, f in intervals])
>     d = best = 0
>     for _, e in events:            # at equal coordinates, ends sort before starts
>         d += e
>         best = max(best, d)
>     return best
>
> reads = [(0, 5), (1, 4), (2, 9), (4, 7), (5, 8), (6, 10), (8, 12), (9, 11)]
> print(len(set(interval_partition(reads).values())), depth(reads))   # 4 4
> ```
>
> *Proof.* Lower bound: $D$ intervals share a point, so they need $D$ distinct rows. Upper bound: when the algorithm opens a new row for $[s, f)$, every open row ends after $s$, so each holds an interval that started at or before $s$ (sorted order) and ends after $s$: with the new one, more than the current row count of intervals contain $s$. So the row count never exceeds $D$.

> [!question] Exercise 6 (L3, Python)
> Greedy assembly repeatedly merges the two reads with the longest suffix-prefix overlap. For the invented reads $c(ab)^k$, $(ba)^k$, $(ab)^k c$ with $k = 3$, compare the greedy superstring with the shortest superstring (brute force over orders). What happens as $k$ grows?

> [!success]- Solution
> ```python
> import itertools
>
> def overlap(a, b):
>     for k in range(min(len(a), len(b)) - 1, 0, -1):
>         if a.endswith(b[:k]):
>             return k
>     return 0
>
> def greedy_superstring(reads):
>     reads = list(reads)
>     while len(reads) > 1:
>         k, a, b = max((overlap(a, b), a, b) for a, b in itertools.permutations(reads, 2))
>         reads.remove(a); reads.remove(b); reads.append(a + b[k:])
>     return reads[0]
>
> def shortest_superstring(reads):
>     best = None
>     for order in itertools.permutations(reads):
>         s = order[0]
>         for r in order[1:]:
>             s += r[overlap(s, r):]
>         best = s if best is None or len(s) < len(best) else best
>     return best
>
> reads = ["c" + "ab" * 3, "ba" * 3, "ab" * 3 + "c"]
> print(greedy_superstring(reads), shortest_superstring(reads))
> # cabababcbababa cababababc   (lengths 14 and 10)
> ```
>
> Greedy first merges $c(ab)^k$ and $(ab)^k c$ (overlap $2k$), which leaves $(ba)^k$ with no overlap: length $4k + 2$. Chaining through $(ba)^k$ uses two overlaps of $2k - 1$: length $2k + 4$. The ratio $(4k+2)/(2k+4)$ tends to 2: the best single overlap destroyed two good ones.

## Mastery checklist

- [ ] 1 Recognized: I can state the greedy-choice property and optimal substructure, and name two problems where greedy is optimal and two where it fails.
- [ ] 2 Understood: I can reproduce the exchange argument for earliest finish first and the two lemmas behind Huffman's algorithm.
- [ ] 3 Practiced: I can implement interval scheduling, interval partitioning and Huffman coding, and test them against brute force.
- [ ] 4 Applied: in [[08-phylogenetic-engine]] or [[bio-algorithms]], I can say which steps of a pipeline are greedy heuristics and measure how far they are from an exact optimum on small inputs.
- [ ] 5 Explained: I can teach why greedy correctness depends on the instance family (coin systems), and how cut properties, exchange and lower-bound arguments connect greedy, spanning trees and shortest paths.

## References

[^clrs15]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), ch. 15 "Greedy Algorithms" (activity selection, the greedy-choice property and optimal substructure, Huffman codes).
[^6046-l1]: [[MIT 6.046J - Design and Analysis of Algorithms]], Spring 2015, lecture 1 "Overview, Interval Scheduling" (an optimal greedy algorithm for interval scheduling).
[^6046-l12]: [[MIT 6.046J - Design and Analysis of Algorithms]], Spring 2015, lecture 12 "Greedy Algorithms: Minimum Spanning Tree" (locally best choices, optimal substructure and the greedy-choice property, Prim's and Kruskal's algorithms).
[^stanford]: [[Coursera Stanford - Algorithms Specialization]], course 3 "Greedy Algorithms, Minimum Spanning Trees, and Dynamic Programming": scheduling, minimum spanning trees, clustering, Huffman codes.
[^huffman]: [[Huffman 1952 - A Method for the Construction of Minimum-Redundancy Codes]], *Proceedings of the IRE* 40(9):1098-1101.
[^mackay]: [[Information Theory, Inference, and Learning Algorithms (MacKay)]], data compression with symbol codes: entropy as the lower bound on expected code length.
[^jones]: [[An Introduction to Bioinformatics Algorithms (Jones)]], greedy algorithms as a design technique, with genome rearrangements and motif finding as examples.
[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "Which DNA Patterns Play the Role of Molecular Clocks?" (motif finding, greedy motif search).
