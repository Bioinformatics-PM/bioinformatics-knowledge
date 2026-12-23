---
aliases:
  - LCS
  - LCS Problem
  - Plus longue sous-séquence commune
tags:
  - type/algorithm
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Dynamic Programming]]"
  - "[[String]]"
  - "[[Edit Distance]]"
related:
  - "[[Needleman-Wunsch Algorithm]]"
  - "[[Sequence Alignment]]"
  - "[[Hirschberg Algorithm]]"
  - "[[Version Control]]"
  - "[[Directed Acyclic Graph]]"
  - "[[Suffix Tree]]"
  - "[[Approximate Pattern Matching]]"
projects:
  - "[[03-genome-diff]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Introduction to Algorithms (Cormen)]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Hirschberg 1975 - A Linear Space Algorithm for Computing Maximal Common Subsequences]]"
  - "[[Myers 1986 - An O(ND) Difference Algorithm and Its Variations]]"
---

# Longest Common Subsequence

> [!abstract]
> A longest common subsequence (LCS) of two strings is a longest string whose letters appear, in order but not necessarily side by side, in both; dynamic programming over prefix pairs finds it in $O(nm)$ time, its length gives the insertion-deletion distance $n + m - 2\,\mathrm{LCS}$, and computing it over lines instead of letters is exactly what `diff` does.

## Problem

- **Input**: strings $s = s_1 \dots s_n$ and $t = t_1 \dots t_m$ (letters, or whole lines of two files).
- **Output**: the length $\mathrm{LCS}(s, t)$ and one longest common subsequence. A **subsequence** of $s$ is obtained by deleting any letters, keeping the order: `GTA` is a subsequence of `GATTACA`, not a substring.[^clrs14]
- **Biological use**: the simplest model of alignment, where matched letters score 1 and nothing else counts; Compeau and Pevzner use it to introduce alignment as a longest path in a grid.[^compeau] In practice, the LCS of lines is the core of comparing two versions of an annotation file, a gene list or a FASTA file ([[03-genome-diff]], [[Version Control]]).

## Intuition

Look at the last letters. If $s_n = t_m$, some LCS ends with that common letter: keep it and solve the two shorter prefixes. If they differ, at least one of them is not the last letter of the LCS: drop $s_n$ or drop $t_m$, solve both subproblems and keep the better. All subproblems are prefix pairs, $(n + 1)(m + 1)$ of them: a table ([[Dynamic Programming]]). It is the [[Edit Distance]] table with a different objective: maximize the matched letters instead of minimizing the edits.

## Mathematical formulation

**Table.** $L(i, j) = \mathrm{LCS}(s_1 \dots s_i,\ t_1 \dots t_j)$, with $L(i, 0) = L(0, j) = 0$ and[^clrs14]

$$L(i, j) = \begin{cases} L(i-1, j-1) + 1 & \text{if } s_i = t_j,\\ \max\big(L(i-1, j),\ L(i, j-1)\big) & \text{otherwise.}\end{cases}$$

> [!tip] In plain words
> If the two last letters are equal, pair them and add 1 to the best of what comes before. If not, they cannot be paired together, so drop one or the other and keep the better result. For AGC and AC, the length is 2.

**Why taking a common last letter is safe** (exchange argument). Let $s_i = t_j = c$ and let $U$ be an LCS of the two prefixes. If $U$ does not use both $s_i$ and $t_j$ as its last letter, then either $U$ ends before one of them, and appending $c$ makes it longer (impossible), or its last letter $c$ is matched to an earlier copy of $c$ in $s$ or $t$, and re-matching it to $s_i$ and $t_j$ gives another LCS that does. So some LCS ends with the pair $(s_i, t_j)$, and $L(i, j) = L(i-1, j-1) + 1$.

**As a path.** In the grid of [[Sequence Alignment]], horizontal and vertical edges weigh 0 and a diagonal edge into $(i, j)$ exists only when $s_i = t_j$ and weighs 1: $\mathrm{LCS}(s, t)$ is the heaviest path from $(0, 0)$ to $(n, m)$ in this [[Directed Acyclic Graph]].[^compeau] Equivalently, it is the [[Needleman-Wunsch Algorithm]] score with match 1, mismatch $-\infty$ (forbidden) and gap 0.

**Relation to edit distances.** In an alignment without substitution columns, each of the $L$ matched pairs uses one letter of each string and every other letter is an insertion or a deletion. So the **indel distance** (insertions and deletions only) is

$$d_{ID}(s, t) = n + m - 2\,\mathrm{LCS}(s, t).$$

> [!tip] In plain words
> Every letter outside the common subsequence is deleted or inserted. The 2 is there because each shared letter is counted once in each string. With lengths 5 and 6 and 4 shared letters: $5 + 6 - 8 = 3$ operations.

A substitution can be replaced by one deletion and one insertion, and an indel-only script is a valid edit script, so the edit distance satisfies $d_{ID}/2 \le d \le d_{ID}$ (Exercise 2).

**Diff duality.** A shortest script of line insertions and deletions and a longest common subsequence of lines are the same object seen from two sides: the kept lines are the LCS, the others are the script. Myers formulated both as paths in an edit graph and solved them in $O(ND)$ time, where $N = n + m$ and $D$ is the length of the shortest script; the algorithm became the basis of a UNIX `diff`.[^myers]

## Algorithm

```text
LCS-LENGTH(s, t)
  L[i][0] ← 0, L[0][j] ← 0
  for i in 1..n:
    for j in 1..m:
      if s[i] = t[j]: L[i][j] ← L[i-1][j-1] + 1
      else:           L[i][j] ← max(L[i-1][j], L[i][j-1])
  return L[n][m]

TRACEBACK from (n, m):
  equal letters → output s[i], go diagonal;  else go to the larger of up and left
  (reverse the output at the end)

DIFF(old_lines, new_lines): same table over lines; kept lines "  ", lines of old only "- ", lines of new only "+ "
```

## Complexity

| | Time | Space |
|---|---|---|
| Table with traceback[^clrs14] | $\Theta(nm)$ | $\Theta(nm)$ |
| Length only, two rows | $\Theta(nm)$ | $O(\min(n, m))$ |
| Hirschberg, LCS itself in linear space[^hirschberg] | $O(nm)$ | $O(n + m)$ |
| Myers greedy, $D$ = indel distance[^myers] | $O(ND)$, expected $O(N + D^2)$ | $O(ND)$, or $O(N)$ refined |

For two versions of a 2,000-line file that differ by 10 lines, the table has 4 million cells while Myers' algorithm does about 2,000 steps (Exercise 4): the reason `diff` is instantaneous on large similar files.

## Implementation

```python
import random
from difflib import SequenceMatcher
from itertools import combinations

def lcs_table(s, t):
    """L[i][j] = length of a longest common subsequence of s[:i] and t[:j]."""
    n, m = len(s), len(t)
    L = [[0] * (m + 1) for _ in range(n + 1)]
    for i in range(1, n + 1):
        for j in range(1, m + 1):
            if s[i - 1] == t[j - 1]:
                L[i][j] = L[i - 1][j - 1] + 1           # use the common last letter
            else:
                L[i][j] = max(L[i - 1][j], L[i][j - 1])  # drop the last letter of s or of t
    return L

def lcs(s, t):
    """One longest common subsequence, by traceback."""
    L, i, j, out = lcs_table(s, t), len(s), len(t), []
    while i > 0 and j > 0:
        if s[i - 1] == t[j - 1]:
            out.append(s[i - 1]); i, j = i - 1, j - 1
        elif L[i - 1][j] >= L[i][j - 1]:
            i -= 1
        else:
            j -= 1
    return "".join(reversed(out))

def lcs_length(s, t):
    """Length only, two rows of len(t) + 1 integers."""
    prev = [0] * (len(t) + 1)
    for a in s:
        cur = [0]
        for j, b in enumerate(t, 1):
            cur.append(prev[j - 1] + 1 if a == b else max(prev[j], cur[j - 1]))
        prev = cur
    return prev[-1]

def is_subsequence(u, s):
    it = iter(s)
    return all(c in it for c in u)               # consumes s left to right

def brute_lcs_length(s, t):
    """Oracle: longest subsequence of s (all 2^n of them) that is also a subsequence of t."""
    for r in range(len(s), -1, -1):
        if any(is_subsequence("".join(c), t) for c in combinations(s, r)):
            return r

def indel_distance(s, t):
    """Edit distance without substitutions (insertions and deletions only), its own table."""
    prev = list(range(len(t) + 1))
    for i in range(1, len(s) + 1):
        cur = [i] + [0] * len(t)
        for j in range(1, len(t) + 1):
            cur[j] = min(prev[j] + 1, cur[j - 1] + 1, prev[j - 1] if s[i - 1] == t[j - 1] else 10**9)
        prev = cur
    return prev[-1]

def edit_distance(s, t):
    prev = list(range(len(t) + 1))
    for i in range(1, len(s) + 1):
        cur = [i] + [0] * len(t)
        for j in range(1, len(t) + 1):
            cur[j] = min(prev[j] + 1, cur[j - 1] + 1, prev[j - 1] + (s[i - 1] != t[j - 1]))
        prev = cur
    return prev[-1]

s, t = "GATTACA", "TACGATA"                         # invented
L = lcs_table(s, t)
for row in L:
    print(" ".join(map(str, row)))
print(lcs(s, t), lcs_length(s, t), indel_distance(s, t), edit_distance(s, t))

rng = random.Random(0)
for _ in range(300):
    a = "".join(rng.choices("ACG", k=rng.randint(0, 8)))
    b = "".join(rng.choices("ACG", k=rng.randint(0, 8)))
    l = lcs_length(a, b)
    assert l == brute_lcs_length(a, b) == len(lcs(a, b)) == lcs_length(b, a)
    assert is_subsequence(lcs(a, b), a) and is_subsequence(lcs(a, b), b)
    dID, d = indel_distance(a, b), edit_distance(a, b)
    assert dID == len(a) + len(b) - 2 * l and dID / 2 <= d <= dID
print("300 random pairs: LCS = brute force, indel distance = n + m - 2 LCS, d_ID/2 <= d <= d_ID")

n = 1000
for _ in range(3):                                   # simulated unrelated uniform DNA
    a = "".join(rng.choices("ACGT", k=n)); b = "".join(rng.choices("ACGT", k=n))
    print(round(lcs_length(a, b) / n, 3), round(edit_distance(a, b) / n, 3))

def diff(old, new):
    """Line diff from an LCS of the two lists of lines: ' ' kept, '-' removed, '+' added."""
    L, i, j, out = lcs_table(old, new), len(old), len(new), []
    while i > 0 or j > 0:
        if i > 0 and j > 0 and old[i - 1] == new[j - 1]:
            out.append("  " + old[i - 1]); i, j = i - 1, j - 1
        elif j > 0 and (i == 0 or L[i][j - 1] >= L[i - 1][j]):
            out.append("+ " + new[j - 1]); j -= 1
        else:
            out.append("- " + old[i - 1]); i -= 1
    return out[::-1]

old = ["geneA\t+\t120", "geneB\t-\t860", "geneC\t+\t1410", "geneD\t+\t2300", "geneE\t-\t3050"]   # invented
new = ["geneA\t+\t120", "geneC\t+\t1410", "geneD\t+\t2312", "geneE\t-\t3050", "geneF\t+\t3900"]
print("\n".join(diff(old, new)))
```

```text
0 0 0 0 0 0 0 0
0 0 0 0 1 1 1 1
0 0 1 1 1 2 2 2
0 1 1 1 1 2 3 3
0 1 1 1 1 2 3 3
0 1 2 2 2 2 3 4
0 1 2 3 3 3 3 4
0 1 2 3 3 4 4 4
GATA 4 6 4
300 random pairs: LCS = brute force, indel distance = n + m - 2 LCS, d_ID/2 <= d <= d_ID
0.639 0.536
0.642 0.521
0.65 0.526
  geneA	+	120
- geneB	-	860
  geneC	+	1410
- geneD	+	2300
+ geneD	+	2312
  geneE	-	3050
+ geneF	+	3900
```

What the output shows:

- **Three computations, one quantity.** The table, an exhaustive search over all subsequences and an independent indel-only table agree on 300 random pairs; the indel distance is always $n + m - 2\,\mathrm{LCS}$, and the edit distance always lies between half of it and all of it.
- **Random sequences share a lot.** Two unrelated simulated 1,000-base DNA sequences have an LCS of 0.64 to 0.65 of their length: two thirds of the letters of one can be found, in order, in the other. A long common subsequence alone is no evidence of homology.
- **A diff is an LCS of lines.** `geneB` was removed, `geneF` added, and the coordinate change of `geneD` (2300 to 2312) appears as one line removed and one added, because lines are compared as whole symbols.

## Worked example

> [!example] LCS of `GATTACA` and `TACGATA` (invented)
> 1. **Table** (rows $s$ = `GATTACA`, columns $t$ = `TACGATA`): printed above; $L(7, 7) = 4$.
> 2. **One cell.** $L(2, 2)$ compares `GA` with `TA`: last letters A = A, so $L(1, 1) + 1 = 0 + 1 = 1$.
> 3. **Another.** $L(3, 4)$ compares `GAT` with `TACG`: T ≠ G, so $\max(L(2, 4), L(3, 3)) = \max(1, 1) = 1$.
> 4. **Traceback** from $(7, 7)$, with the convention of `lcs` (diagonal on equal letters, otherwise up when up is at least as large): A = A, keep, to $(6, 6)$; C ≠ T and $L(5, 6) = L(6, 5) = 3$, a tie, up to $(5, 6)$; A ≠ T and $L(4, 6) = 3 > L(5, 5) = 2$, up to $(4, 6)$; T = T, keep, to $(3, 5)$; T ≠ A and $L(2, 5) = 2 > L(3, 4) = 1$, up to $(2, 5)$; A = A, keep; G = G, keep; row 0 reached.
> 5. **Result** `GATA`, from the matched pairs $(s_1, t_4)$, $(s_2, t_5)$, $(s_4, t_6)$, $(s_7, t_7)$. As an alignment without substitutions:
>
> ```text
> s  - - - G A T T A C A
> t  T A C G A - T - - A
>          | |   |     |      4 matches, 3 insertions, 3 deletions
> ```
> 6. **Distances.** $d_{ID} = 7 + 7 - 2 \cdot 4 = 6$ and $d = 4$, inside $[3, 6]$.

## Limitations

> [!warning] "LCS and longest common substring are the same problem"
> A subsequence may skip letters; a substring may not. The longest common substrings of `GATTACA` and `TACGATA` are `GAT` and `TAC` (length 3), while the LCS `GATA` has length 4. Substrings are a [[Suffix Tree]] problem.

> [!warning] "A diff shows what changed"
> It shows **one** shortest script, chosen by tie-breaking. A line changed by one character appears as a full deletion and insertion, a moved block as a deletion here and an insertion there, and different tools pick different but equally short scripts.

- **No substitutions, no costs.** LCS counts matches only; for scored comparisons of biological sequences use [[Needleman-Wunsch Algorithm]].
- **Quadratic in the worst case.** Very different large inputs make both the table and Myers' $O(ND)$ algorithm quadratic.

## Variants and successors

- **[[Edit Distance]]**: add substitutions; **[[Needleman-Wunsch Algorithm]]**: add scores.
- **Linear space**: Hirschberg introduced his divide-and-conquer method for exactly this problem ([[Hirschberg Algorithm]]).[^hirschberg]
- **Output-sensitive**: Myers' $O(ND)$ algorithm and its linear-space refinement.[^myers]
- **Similarity heuristics**: Python's `difflib` matches longest common blocks recursively instead of computing an LCS, and can return fewer matches (Exercise 3).

## Advanced (L3)

- **Myers' greedy algorithm.** Number the diagonals of the edit graph by $k = x - y$. For $d = 0, 1, 2, \dots$, keep for each diagonal the furthest point reachable with exactly $d$ insertions and deletions; from it, follow free diagonal matches (a "snake") as far as possible. The first $d$ that reaches $(n, m)$ is the indel distance, and only diagonals $-d \le k \le d$ are ever touched: $O((n + m) D)$ time.[^myers] Implemented in Exercise 4 in 20 lines.
- **Random strings.** The measured ratio $\mathrm{LCS}/n \approx 0.64$ for uniform DNA lies far above the trivial $1/4$ (keep only the most frequent letter) and below 1; the indel distance of unrelated sequences is therefore about $0.72n$, and their edit distance about $0.53n$ ([[Edit Distance#Implementation]]).
- **Genomes as gene orders.** Comparing two genomes as sequences of gene names (synteny) is a line diff at another scale; rearrangements such as inversions and transpositions are where the insertion-deletion model breaks (Exercise 5) and [[Genome Rearrangement|genome rearrangement]] models take over.

## Exercises

> [!question] Exercise 1 (L2)
> Fill the LCS table of `ACGA` and `AGCA` by hand. Show that there are two different LCSs and give the line diff (treating letters as lines) that each one produces.

> [!success]- Solution
> ```text
>       ε  A  G  C  A
>   ε   0  0  0  0  0
>   A   0  1  1  1  1
>   C   0  1  1  2  2
>   G   0  1  2  2  2
>   A   0  1  2  2  3
> ```
> $\mathrm{LCS} = 3$: `ACA` (keep A, C, A: delete G from the first string, insert G before C) and `AGA` (keep A, G, A: delete C, insert C after G). Both give $d_{ID} = 4 + 4 - 6 = 2$; the diff shows either "−G ... +G" around the C or "−C ... +C" around the G, depending on the tie-breaking of the traceback.

> [!question] Exercise 2 (L2)
> Prove $d_{ID}(s, t) = n + m - 2\,\mathrm{LCS}(s, t)$ and $d_{ID}/2 \le d \le d_{ID}$.

> [!success]- Solution
> **Identity.** An indel-only script keeps a common subsequence $U$ (the untouched letters, in order) and deletes the $n - |U|$ others of $s$ and inserts the $m - |U|$ others of $t$: cost $n + m - 2|U|$, minimized by the longest $U$. **Upper bound** $d \le d_{ID}$: an indel-only script is an edit script. **Lower bound**: take an optimal edit script with $R$ substitutions and $G$ indels, $d = R + G$; replacing each substitution by a deletion and an insertion gives an indel-only script of cost $2R + G \le 2d$, so $d_{ID} \le 2d$.

> [!question] Exercise 3 (L2, Python)
> Compare the matching blocks returned by `difflib.SequenceMatcher` for `AAB` and `ABAB` with an LCS. Which is longer, and why?

> [!success]- Solution
> ```python
> sm = SequenceMatcher(None, "AAB", "ABAB", autojunk=False)
> print(sm.get_matching_blocks(), lcs("AAB", "ABAB"))
> # [Match(a=1, b=0, size=2), Match(a=3, b=4, size=0)] AAB
> ```
> `difflib` first takes the longest common **contiguous** block, `AB` (positions 1-2 of `AAB`, 0-1 of `ABAB`), then recurses on the pieces left and right of it; nothing remains to the left in `ABAB`, so the first A of `AAB` is lost: 2 matched letters. The LCS `AAB` matches 3 (A, A, B at positions 0, 2, 3 of `ABAB`). The block heuristic gives readable matches but not a minimal edit script; use it for human-facing comparisons, not to compute a distance.

> [!question] Exercise 4 (L3, Python)
> Implement Myers' greedy algorithm for the indel distance, run it on an invented 2,000-line file and a copy with 10 random line insertions or deletions, and compare its work with the $nm$ cells of the table.

> [!success]- Solution
> ```python
> def myers_distance(a, b):
>     """Shortest edit script length (insertions + deletions) by Myers' greedy O(ND) algorithm.
>     V[k] = furthest x reached on diagonal k = x - y with d non-match moves; also counts the work."""
>     n, m = len(a), len(b)
>     V, work = {1: 0}, 0
>     for d in range(n + m + 1):
>         for k in range(-d, d + 1, 2):
>             if k == -d or (k != d and V[k - 1] < V[k + 1]):
>                 x = V[k + 1]                          # step down: insert b[y]
>             else:
>                 x = V[k - 1] + 1                      # step right: delete a[x]
>             y = x - k
>             while x < n and y < m and a[x] == b[y]:   # follow the diagonal of matches (a "snake")
>                 x, y = x + 1, y + 1
>                 work += 1
>             V[k], work = x, work + 1
>             if x >= n and y >= m:
>                 return d, work
>
> rng = random.Random(3)
> old = [f"line {i}: " + "".join(rng.choices("ACGT", k=8)) for i in range(2000)]   # invented file
> new = old[:]
> for _ in range(10):                                   # 10 random line deletions or insertions
>     i = rng.randrange(len(new))
>     if rng.random() < 0.5:
>         del new[i]
>     else:
>         new.insert(i, "inserted " + "".join(rng.choices("ACGT", k=8)))
> D, work = myers_distance(old, new)
> print(D, len(old) + len(new) - 2 * lcs_length(old, new), work, len(old) * len(new))
> # 10 10 2056 3992000
> ```
> $D = 10$, equal to $n + m - 2\,\mathrm{LCS}$ from the table; the greedy algorithm did 2,056 steps (mostly following snakes of identical lines) instead of 3,992,000 cells, a factor of about 2,000. The work grows with $D$, so the same code would be slow on two unrelated files.

> [!question] Exercise 5 (L3)
> A file consists of two blocks $X$ and $Y$ of $p$ and $q$ lines ($p \le q$, all lines distinct); a new version swaps them into $YX$. What is the LCS, the indel distance, and what does a diff show? What does this say about diffs of rearranged genomes?

> [!success]- Solution
> If a common subsequence kept a line $x$ of $X$ and a line $y$ of $Y$, $x$ would precede $y$ in the old file and follow it in the new one, but a common subsequence keeps the same order in both. So it lies entirely in $X$ or entirely in $Y$, and the best is to keep $Y$: $\mathrm{LCS} = q$, $d_{ID} = 2(p + q) - 2q = 2p$. The diff deletes the $p$ lines of $X$ at the top and re-inserts them at the bottom: a move appears as $2p$ unrelated edits. Two genomes that differ by a transposition of a block of genes look, to an LCS, as different as if the block had been lost and a new one gained: rearrangements need their own models.

## Mastery checklist

- [ ] 1 Recognized: I can distinguish a subsequence from a substring and state the LCS problem.
- [ ] 2 Understood: I can derive the recurrence with its exchange argument and prove $d_{ID} = n + m - 2\,\mathrm{LCS}$ and $d_{ID}/2 \le d \le d_{ID}$.
- [ ] 3 Practiced: I can implement the table, the traceback, a line diff and Myers' greedy algorithm, tested against brute force.
- [ ] 4 Applied: in [[03-genome-diff]], I diff two real versions of an annotation or sequence file and explain every block of the output.
- [ ] 5 Explained: I can teach why a diff is one of several shortest scripts, why `difflib` is not minimal, and why moves and rearrangements escape the LCS model.

## References

[^clrs14]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), ch. 14 "Dynamic Programming" (the longest-common-subsequence problem: subsequences, optimal substructure, the table and the reconstruction of an LCS).
[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "How Do We Compare Biological Sequences?" (alignment introduced through the longest common subsequence and longest paths in a grid).
[^hirschberg]: [[Hirschberg 1975 - A Linear Space Algorithm for Computing Maximal Common Subsequences]], *Communications of the ACM* 18(6):341-343: the longest common subsequence in quadratic time and linear space.
[^myers]: [[Myers 1986 - An O(ND) Difference Algorithm and Its Variations]], *Algorithmica* 1(2):251-266: duality of LCS and shortest edit script, edit graph, $O(ND)$ time, expected $O(N + D^2)$, linear-space refinement, basis of a UNIX `diff`.
