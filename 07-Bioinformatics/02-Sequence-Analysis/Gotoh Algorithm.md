---
aliases:
  - Gotoh
  - Affine Gap Alignment
  - Three-Matrix Alignment
  - Smith-Waterman-Gotoh
  - Algorithme de Gotoh
tags:
  - type/algorithm
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Gap Penalty]]"
  - "[[Needleman-Wunsch Algorithm]]"
  - "[[Smith-Waterman Algorithm]]"
  - "[[Dynamic Programming]]"
related:
  - "[[Semi-Global Alignment]]"
  - "[[Pair Hidden Markov Model]]"
  - "[[Hirschberg Algorithm]]"
  - "[[BLAST]]"
  - "[[Indel]]"
  - "[[Hidden Markov Model]]"
projects:
  - "[[04-alignment-engine]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Gotoh 1982 - An Improved Algorithm for Matching Biological Sequences]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[Marco-Sola 2021 - Fast Gap-Affine Pairwise Alignment Using the Wavefront Algorithm]]"
  - "[[NCBI BLAST]]"
---

# Gotoh Algorithm

> [!abstract]
> The Gotoh algorithm aligns two sequences with affine gap costs (a large price to open a gap, a small one to extend it) in $O(nm)$ time, by keeping three scores per cell: the best alignment ending in a matched pair, and the best ending inside a gap in each sequence.

## Problem

- **Input**: sequences $s = s_1 \dots s_n$ and $t = t_1 \dots t_m$, a substitution score $\sigma(a, b)$ ([[Substitution Matrix]]), and an affine gap penalty $\gamma(g) = -d - (g - 1)e$ with $0 < e \le d$: opening $d$ includes the first gap column, each further column costs $e$ ([[Gap Penalty]]).
- **Output**: an optimal global (or local) alignment under this score, and its score.
- **Biological use**: one [[Indel]] event can remove or insert several residues at once, so a gap of 3 should cost much less than three separate gaps. Affine costs express that, but the general recurrence for arbitrary gap functions needs $O(n^2m + nm^2)$ time ([[Gap Penalty#Advanced (L3)]]). Gotoh (1982) showed that for gap weights linear in the length, two passes of $MN$ steps suffice, against $M^2N$ for the earlier general method.[^gotoh] [[BLAST]] scores its gapped alignments with affine costs.[^ncbi] [[04-alignment-engine]] implements it after [[Needleman-Wunsch Algorithm]] and [[Smith-Waterman Algorithm]].

## Intuition

With linear gaps, one number per cell is enough: the cost of the next gap column does not depend on the past. With affine gaps it does: extending an open gap costs $e$, opening a new one costs $d$. So the table must remember **how the alignment ends**. Three cases are enough, because the cost of the next column depends only on the type of the last one:

- $M(i, j)$: best score of an alignment of $s_1 \dots s_i$ and $t_1 \dots t_j$ ending with $s_i$ paired with $t_j$;
- $X(i, j)$: best score ending with $s_i$ against a gap (a gap in $t$);
- $Y(i, j)$: best score ending with $t_j$ against a gap (a gap in $s$).

Keeping only the best of the three, as one matrix does, loses information: a slightly worse alignment that ends inside a gap can become the better one once the gap is extended cheaply (Exercise 3).

```mermaid
flowchart LR
    V(("V = max(M, X, Y)")) -->|"pair s_i, t_j: + σ"| M["M(i, j)"]
    V -->|"open: − d"| X["X(i, j): s_i over a gap"]
    X -->|"extend: − e"| X
    V -->|"open: − d"| Y["Y(i, j): t_j over a gap"]
    Y -->|"extend: − e"| Y
    M --> V
    X --> V
    Y --> V
```

## Mathematical formulation

With $V(i, j) = \max\{M(i, j), X(i, j), Y(i, j)\}$, the best alignment of the two prefixes whatever its last column, the recurrences are, for $1 \le i \le n$, $1 \le j \le m$:[^gotoh][^durbin]
$$\begin{aligned}
M(i, j) &= V(i-1, j-1) + \sigma(s_i, t_j)\\
X(i, j) &= \max\{V(i-1, j) - d,\ X(i-1, j) - e\}\\
Y(i, j) &= \max\{V(i, j-1) - d,\ Y(i, j-1) - e\}
\end{aligned}$$

> [!tip] In plain words
> Three tables, one per way of ending: with a pair ($M$), or with a gap in one sequence or the other ($X$, $Y$). A gap table keeps the better of two choices: open a gap for $d$, or make the current one longer for $e$.

**Borders** (global): $V(0, 0) = 0$; $X(i, 0) = V(i, 0) = -d - (i-1)e$; $Y(0, j) = V(0, j) = -d - (j-1)e$; every other border entry is $-\infty$ (impossible state). The answer is $V(n, m)$.

**Correctness.** Take an optimal alignment ending in a gap column $(s_i, -)$. Either the previous column is also $(s_{i-1}, -)$, and this column extends the same gap at cost $e$, or it is anything else, and this column opens a new gap at cost $d$. In the first case the prefix is an alignment ending in $X(i-1, j)$, in the second any alignment counted by $V(i-1, j)$: the recurrence for $X$ takes the better of the two. Because the affine cost of the new column depends only on the type of the previous column, an optimal alignment of the prefix of each type is enough (the principle of optimality of [[Dynamic Programming]]); induction on $i + j$ completes the proof. $X(i-1, j) - e \ge X(i-1, j) - d$, so taking $V(i-1, j) - d$ in $X$ does not wrongly reopen a gap that should be extended.

**Local version.** Floor $V$ at 0 and take the best cell, exactly as in [[Smith-Waterman Algorithm]]; the borders of $V$ become 0.

**The three-state reading.** Durbin and colleagues write the same idea with three states $M$, $I_x$, $I_y$ and no direct transition between the two gap states, a form that maps onto a pair hidden Markov model ([[Pair Hidden Markov Model]]).[^durbin] The version above allows a gap in one sequence right after a gap in the other; Exercise 5 shows when forbidding it loses nothing.

## Algorithm

```text
GOTOH(s, t, σ, d, e)
  M, X, Y, V ← (n+1) × (m+1) tables filled with -∞;  V[0][0] ← 0
  X[i][0] ← V[i][0] ← -d - (i-1)·e      for i in 1..n
  Y[0][j] ← V[0][j] ← -d - (j-1)·e      for j in 1..m
  for i in 1..n, for j in 1..m:
    M[i][j] ← V[i-1][j-1] + σ(s[i], t[j])
    X[i][j] ← max(V[i-1][j] - d, X[i-1][j] - e)
    Y[i][j] ← max(V[i][j-1] - d, Y[i][j-1] - e)
    V[i][j] ← max(M[i][j], X[i][j], Y[i][j])
  traceback from (n, m): V → the table that equals it; M → emit a pair, back to V at (i-1, j-1);
    X → emit (s[i], -), stay in X if X[i][j] = X[i-1][j] - e, else back to V; Y symmetric
```

## Complexity

| | Time | Space |
|---|---|---|
| General gap function $\gamma(g)$ | $O(n^2m + nm^2)$ | $O(nm)$ |
| Gotoh, affine gaps, score and alignment | $O(nm)$, about 3 times the work of linear gaps | $O(nm)$, four tables |
| Score only | $O(nm)$ | $O(m)$: two rows of each table |
| Linear-space alignment, affine gaps | $O(nm)$ | $O(n + m)$ ([[Hirschberg Algorithm]]) |
| Wavefront algorithm (WFA), affine gaps[^wfa] | $O(ns)$, $s$ the alignment penalty | $O(s^2)$ |

## Implementation

Standard library only. The global version is tested against brute force over every alignment of small random pairs; the local version against the best global score over all pairs of substrings.

```python
import random
from itertools import groupby

GAP, NEG = "-", float("-inf")


def gotoh(s: str, t: str, sub, d: int, e: int, local: bool = False):
    """Affine-gap alignment, a gap of length g scoring -d - (g - 1) e (0 < e <= d).

    M: s_i paired with t_j; X: s_i against a gap; Y: t_j against a gap; V = max(M, X, Y).
    Returns (score, row_s, row_t, (M, X, Y, V)). local=True floors V at 0 (Smith-Waterman-Gotoh).
    """
    n, m = len(s), len(t)
    M, X, Y, V = ([[NEG] * (m + 1) for _ in range(n + 1)] for _ in range(4))
    V[0][0] = 0
    for i in range(1, n + 1):
        X[i][0] = -d - (i - 1) * e
        V[i][0] = 0 if local else X[i][0]
    for j in range(1, m + 1):
        Y[0][j] = -d - (j - 1) * e
        V[0][j] = 0 if local else Y[0][j]
    best, bi, bj = 0, 0, 0
    for i in range(1, n + 1):
        for j in range(1, m + 1):
            M[i][j] = V[i - 1][j - 1] + sub(s[i - 1], t[j - 1])
            X[i][j] = max(V[i - 1][j] - d, X[i - 1][j] - e)    # open a gap, or extend one
            Y[i][j] = max(V[i][j - 1] - d, Y[i][j - 1] - e)
            V[i][j] = max(M[i][j], X[i][j], Y[i][j], 0 if local else NEG)
            if local and V[i][j] > best:
                best, bi, bj = V[i][j], i, j
    if not local:
        best, bi, bj = V[n][m], n, m
    a, b, i, j, state = [], [], bi, bj, "V"
    while i > 0 or j > 0:
        if state == "V":
            if local and V[i][j] == 0:
                break
            state = "M" if V[i][j] == M[i][j] else "X" if V[i][j] == X[i][j] else "Y"
        elif state == "M":
            a.append(s[i - 1]); b.append(t[j - 1]); i, j, state = i - 1, j - 1, "V"
        elif state == "X":
            a.append(s[i - 1]); b.append(GAP)
            state = "X" if i > 1 and X[i][j] == X[i - 1][j] - e else "V"; i -= 1
        else:
            a.append(GAP); b.append(t[j - 1])
            state = "Y" if j > 1 and Y[i][j] == Y[i][j - 1] - e else "V"; j -= 1
    return best, "".join(reversed(a)), "".join(reversed(b)), (M, X, Y, V)


def simple(match: int = 2, mismatch: int = -1):
    return lambda x, y: match if x == y else mismatch


def affine_score(a: str, b: str, sub, d: int, e: int) -> int:
    pairs = sum(sub(x, y) for x, y in zip(a, b) if GAP not in (x, y))
    runs = [len(list(r)) for row in (a, b) for sym, r in groupby(row) if sym == GAP]
    return pairs - sum(d + (g - 1) * e for g in runs)


def all_alignments(s: str, t: str):
    """Every alignment of s and t (exponential: tiny inputs only)."""
    if not s and not t:
        yield "", ""
        return
    if s and t:
        for a, b in all_alignments(s[1:], t[1:]):
            yield s[0] + a, t[0] + b
    if s:
        for a, b in all_alignments(s[1:], t):
            yield s[0] + a, GAP + b
    if t:
        for a, b in all_alignments(s, t[1:]):
            yield GAP + a, t[0] + b


def show(tables, s, t):
    """The four tables side by side, one row of each per line ('.' is minus infinity)."""
    cell = lambda v: "   ." if v == NEG else f"{v:>4}"
    print("   " + " | ".join(name + " " + "".join(f"{c:>4}" for c in GAP + t) for name in "MXYV"))
    for i in range(len(s) + 1):
        print(f"{(GAP + s)[i]:>2} " + " | ".join("  " + "".join(cell(v) for v in T[i]) for T in tables))


# Worked example (invented): match +2, mismatch -1, d = 5, e = 1
s, t, sub = "ACTTTG", "ACG", simple(2, -1)
score, a, b, (M, X, Y, V) = gotoh(s, t, sub, 5, 1)
show((M, X, Y, V), s, t)
print(score, a, b)

# Tests: global against brute force over all alignments, local against global on all substring pairs
rng = random.Random(16)
for _ in range(300):
    s = "".join(rng.choices("ACG", k=rng.randint(0, 5)))
    t = "".join(rng.choices("ACG", k=rng.randint(0, 5)))
    sub = simple(rng.randint(1, 3), -rng.randint(1, 3))
    e = rng.randint(1, 3); d = e + rng.randint(0, 4)
    score, a, b, _ = gotoh(s, t, sub, d, e)
    assert score == max(affine_score(x, y, sub, d, e) for x, y in all_alignments(s, t))
    assert affine_score(a, b, sub, d, e) == score
    best_local = max([0] + [gotoh(s[i0:i1], t[j0:j1], sub, d, e)[0]
                            for i0 in range(len(s)) for i1 in range(i0 + 1, len(s) + 1)
                            for j0 in range(len(t)) for j1 in range(j0 + 1, len(t) + 1)])
    lscore, la, lb, _ = gotoh(s, t, sub, d, e, local=True)
    assert lscore == best_local and affine_score(la, lb, sub, d, e) == lscore
print("300 random pairs: global = brute force over all alignments, local = best substring pair")
```

```text
   M    -   A   C   G | X    -   A   C   G | Y    -   A   C   G | V    -   A   C   G
 -      .   .   .   . |      .   .   .   . |      .  -5  -6  -7 |      0  -5  -6  -7
 A      .   2  -6  -7 |     -5 -10 -11 -12 |      . -10  -3  -4 |     -5   2  -3  -4
 C      .  -6   4  -4 |     -6  -3  -8  -9 |      . -11  -8  -1 |     -6  -3   4  -1
 T      .  -7  -4   3 |     -7  -4  -1  -6 |      . -12  -9  -6 |     -7  -4  -1   3
 T      .  -8  -5  -2 |     -8  -5  -2  -2 |      . -13 -10  -7 |     -8  -5  -2  -2
 T      .  -9  -6  -3 |     -9  -6  -3  -3 |      . -14 -11  -8 |     -9  -6  -3  -3
 G      . -10  -7  -1 |    -10  -7  -4  -4 |      . -15 -12  -9 |    -10  -7  -4  -1
-1 ACTTTG AC---G
300 random pairs: global = brute force over all alignments, local = best substring pair
```

A dot is $-\infty$: no alignment of that type exists (for instance, no alignment of an empty prefix ends in a matched pair).

## Worked example

> [!example] `ACTTTG` against `ACG` (invented), match +2, mismatch −1, $d = 5$, $e = 1$
> 1. **The pairs.** $M(1, 1) = 2$ (A/A) and $M(2, 2) = V(1, 1) + 2 = 4$ (C/C): the prefixes `AC` align perfectly, $V(2, 2) = 4$.
> 2. **Opening.** $X(3, 2) = \max\{V(2, 2) - 5,\ X(2, 2) - 1\} = \max\{-1, -9\} = -1$: the first T against a gap opens a gap after `AC`.
> 3. **Extending.** $X(4, 2) = \max\{V(3, 2) - 5,\ X(3, 2) - 1\} = \max\{-6, -2\} = -2$ and $X(5, 2) = \max\{-7, -3\} = -3$: each further T costs only 1. A linear penalty of 5 per column would have made this gap cost 15.
> 4. **Closing.** $M(6, 3) = V(5, 2) + \sigma(G, G) = -3 + 2 = -1$, and $V(6, 3) = -1$.
> 5. **Traceback** from $V(6, 3)$: $M$ (G/G) → $V(5, 2) = X(5, 2)$ → stay in $X$ twice (each step was an extension) → $X(3, 2)$ came from $V(2, 2) - d$ → $M$ (C/C) → $M$ (A/A). Alignment `ACTTTG` over `AC---G`: $3 \times 2 - (5 + 2 \times 1) = -1$, one gap of three columns.
> 6. **Competitors.** `ACTTTG` over `ACG---` keeps the gap in one block but pays a mismatch T/G: $4 - 1 - 7 = -4$. The table finds the alignment where the three T are the inserted block, which is the biological reading of a 3-nt insertion.

## Limitations

> [!warning] Affine is a model, not the truth
> An affine penalty amounts to geometrically distributed gap lengths ([[Gap Penalty#Advanced (L3)]]). If real gap lengths have a heavier tail, two affine pieces (more states) or concave gap functions (a slower recurrence) fit them better.

> [!warning] Parameters come in pairs with the matrix
> $d$ and $e$ are in the units of the substitution scores; BLAST+ blastp's default gap costs (existence 11, extension 1, with BLOSUM62) mean $d = 12$, $e = 1$ in the convention used here ([[Gap Penalty]]).[^ncbi] Changing the matrix without the gap costs breaks the balance.

## Variants and successors

- **Local and semi-global**: floor $V$ at 0 ([[Smith-Waterman Algorithm]]), or change the borders and end cells as in [[Semi-Global Alignment]].
- **Linear space**: the divide-and-conquer of [[Hirschberg Algorithm]] needs only forward and backward score rows, which the three tables provide as well as one.
- **Gapped BLAST**: gapped extensions around seeds use affine scores inside a narrow region of the table ([[BLAST]], [[Seed and Extend]]).
- **Pair HMM**: the same three-state structure with probabilities instead of scores ([[Pair Hidden Markov Model]]).

## Advanced (L3)

- **A finite-state view.** The three tables are the states of a small automaton reading alignment columns: $M$, "inside a gap in $t$", "inside a gap in $s$"; the affine score is a sum of transition weights, as in the state graph of a [[Hidden Markov Model]]. Any gap cost that a finite automaton can track (for instance two affine pieces, with two gap states per sequence) keeps the $O(nm)$ time with more tables.
- **From scores to probabilities.** Give the transitions probabilities $\delta$ (open) and $\varepsilon$ (extend): a gap of length $g$ has probability $\delta\varepsilon^{g-1}$, whose log is an affine penalty ([[Gap Penalty#Mathematical representation]]). Durbin and colleagues use this to turn the three-state recurrence into a pair HMM and to compute posterior probabilities of aligned pairs.[^durbin4]

## Frontier (M1)

- **Exact affine alignment below $O(nm)$ for similar sequences.** WFA processes only the diagonals reachable with a given penalty, so for long, highly similar sequences such as reads against a reference its cost grows with the number of differences rather than with $nm$.[^wfa] The three-state structure of Gotoh is kept; what changes is the order in which cells are visited.

## Exercises

> [!question] Exercise 1 (L2)
> From the worked example's $V$ table, recompute by hand $X(3, 2)$, $X(4, 2)$, $X(5, 2)$ and $V(6, 3)$.

> [!success]- Solution
> $X(3, 2) = \max\{V(2, 2) - 5, X(2, 2) - 1\} = \max\{-1, -9\} = -1$; $X(4, 2) = \max\{V(3, 2) - 5, X(3, 2) - 1\} = \max\{-6, -2\} = -2$; $X(5, 2) = \max\{V(4, 2) - 5, -3\} = \max\{-7, -3\} = -3$. $M(6, 3) = V(5, 2) + 2 = -1$, $X(6, 3) = -4$, $Y(6, 3) = -9$, so $V(6, 3) = -1$. All match the printed tables.

> [!question] Exercise 2 (L2)
> Two proteins of 10,000 residues each. How much memory do four full tables need at 4 bytes per cell? How much does the score alone need?

> [!success]- Solution
> $4 \times 10{,}001^2 \times 4$ bytes $\approx 1.6$ GB. For the score, row $i$ of each table depends only on row $i - 1$ and on the current row, so two rows of four tables suffice: $8 \times 10{,}001 \times 4 \approx 320$ kB. The alignment itself then needs either compact traceback pointers (a few bits per cell) or the linear-space method of [[Hirschberg Algorithm]].

> [!question] Exercise 3 (L3, Python)
> A tempting shortcut keeps one table plus a flag "the best path here ends in a gap", charging $e$ instead of $d$ when the flag is set. Find a random counterexample and count how often the shortcut is wrong.

> [!success]- Solution
> ```python
> def one_matrix(s, t, sub, d, e):
>     """WRONG shortcut: one score per cell, plus a flag 'the best path here ends in a gap'."""
>     n, m = len(s), len(t)
>     F = [[0] * (m + 1) for _ in range(n + 1)]
>     gx = [[False] * (m + 1) for _ in range(n + 1)]; gy = [[False] * (m + 1) for _ in range(n + 1)]
>     for i in range(1, n + 1): F[i][0], gx[i][0] = -d - (i - 1) * e, True
>     for j in range(1, m + 1): F[0][j], gy[0][j] = -d - (j - 1) * e, True
>     for i in range(1, n + 1):
>         for j in range(1, m + 1):
>             up = F[i - 1][j] - (e if gx[i - 1][j] else d)
>             left = F[i][j - 1] - (e if gy[i][j - 1] else d)
>             diag = F[i - 1][j - 1] + sub(s[i - 1], t[j - 1])
>             F[i][j] = max(diag, up, left)
>             gx[i][j] = F[i][j] == up and up > diag
>             gy[i][j] = F[i][j] == left and left > max(diag, up)
>     return F[n][m]
>
> rng = random.Random(5)
> sub = simple(2, -1)
> for trial in range(10000):
>     s = "".join(rng.choices("ACGT", k=rng.randint(2, 7)))
>     t = "".join(rng.choices("ACGT", k=rng.randint(2, 7)))
>     good, a, b, _ = gotoh(s, t, sub, 5, 1)
>     bad = one_matrix(s, t, sub, 5, 1)
>     if bad != good:
>         print(trial, s, t, "one matrix:", bad, "Gotoh:", good, a, b)
>         break
> fails = 0
> for _ in range(2000):
>     s = "".join(rng.choices("ACGT", k=8)); t = "".join(rng.choices("ACGT", k=6))
>     fails += one_matrix(s, t, sub, 5, 1) != gotoh(s, t, sub, 5, 1)[0]
> print("wrong on", fails, "of 2000 random 8 x 6 pairs")
> ```
> ```text
> 8 TCCCTAG TCTG one matrix: -3 Gotoh: -2 TCCCTAG TC---TG
> wrong on 438 of 2000 random 8 x 6 pairs
> ```
> The shortcut keeps, in each cell, only the best alignment overall. When that one ends in a pair, the alignment ending in a gap is forgotten, although extending it would have cost only $e$: here the 3-column gap of `TC---TG` is never built. Wrong in about one case in five: a single example would rarely reveal it, random tests do.

> [!question] Exercise 4 (L3)
> Show that with $d = e$ the Gotoh tables give the linear-gap score of [[Needleman-Wunsch Algorithm]].

> [!success]- Solution
> With $d = e$, $X(i-1, j) - e \le V(i-1, j) - d$ because $X(i-1, j) \le V(i-1, j)$, so $X(i, j) = V(i-1, j) - d$, and likewise $Y(i, j) = V(i, j-1) - d$. Then $V(i, j) = \max\{V(i-1, j-1) + \sigma,\ V(i-1, j) - d,\ V(i, j-1) - d\}$ with borders $-d \cdot i$ and $-d \cdot j$: exactly the Needleman-Wunsch recurrence with gap $-d$. Opening and extending cost the same, so the extra tables carry no information. Checking `gotoh(s, t, sub, 2, 2)` against a linear-gap implementation on random pairs confirms it.

> [!question] Exercise 5 (M1)
> Prove that if every substitution score satisfies $\sigma(a, b) \ge -2e$, some optimal alignment never puts a gap column $(s_i, -)$ directly next to a column $(-, t_j)$. What does this say about the three-state recurrence without transitions between $X$ and $Y$?

> [!success]- Solution
> Take adjacent columns $(s_i, -)(-, t_j)$, the last column of a gap $G_1$ in one row and the first of a gap $G_2$ in the other. Replace them by the single column $(s_i, t_j)$. Each gap loses one column: a gap longer than 1 saves $e$, a gap of length 1 disappears and saves $d \ge e$. So the gap penalty falls by at least $2e$, and the new column adds $\sigma(s_i, t_j) \ge -2e$: the score does not decrease. Repeating the operation removes every such adjacency. Hence, under this condition, forbidding direct $X \leftrightarrow Y$ transitions, as in the three-state form of Durbin and colleagues,[^durbin] loses no optimal score; with harsher mismatches it can.

## Mastery checklist

- [ ] 1 Recognized: I can state what the three tables mean and why affine gaps need more than one score per cell.
- [ ] 2 Understood: I can derive the recurrences and borders from the affine cost and fill the four tables of a small example by hand.
- [ ] 3 Practiced: I implemented global and local Gotoh with a state-aware traceback and tested them against brute force.
- [ ] 4 Applied: in [[04-alignment-engine]], I aligned real protein pairs with BLOSUM62 and BLAST-like gap costs and compared the gaps with those of a linear penalty.
- [ ] 5 Explained: I can explain the finite-state view, the link with pair HMMs, the cost of the general gap function, and what WFA changes.

## References

[^gotoh]: [[Gotoh 1982 - An Improved Algorithm for Matching Biological Sequences]], *Journal of Molecular Biology* 162(3):705-708: affine gap weights, two passes of $MN$ steps against $M^2N$ for the general method.
[^durbin]: [[Biological Sequence Analysis (Durbin)]], ch. 2 "Pairwise alignment" (dynamic programming with affine gap scores in three matrices $M$, $I_x$, $I_y$).
[^durbin4]: [[Biological Sequence Analysis (Durbin)]], ch. 4 "Pairwise alignment using HMMs".
[^ncbi]: [[NCBI BLAST]], BLAST+ command-line programs: blastp reports "Matrix: BLOSUM62, Gap Penalties: Existence: 11, Extension: 1" in its output (version 2.12.0, run locally).
[^wfa]: [[Marco-Sola 2021 - Fast Gap-Affine Pairwise Alignment Using the Wavefront Algorithm]], *Bioinformatics* 37(4):456-463.
