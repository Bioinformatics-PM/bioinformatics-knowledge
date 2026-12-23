---
aliases:
  - Levenshtein Distance
  - Unit-Cost Edit Distance
  - Wagner-Fischer Algorithm
  - String-to-String Correction Problem
  - Distance d'édition
tags:
  - type/algorithm
  - domain/computer-science
  - domain/bioinformatics
  - domain/mathematics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Hamming Distance]]"
  - "[[Dynamic Programming]]"
  - "[[String]]"
  - "[[Big O Notation]]"
related:
  - "[[Longest Common Subsequence]]"
  - "[[Approximate Pattern Matching]]"
  - "[[Needleman-Wunsch Algorithm]]"
  - "[[Sequence Alignment]]"
  - "[[Hirschberg Algorithm]]"
  - "[[Gap Penalty]]"
  - "[[Smith-Waterman Algorithm]]"
  - "[[Semi-Global Alignment]]"
  - "[[Bit-Parallel String Matching]]"
  - "[[Divide and Conquer]]"
projects:
  - "[[03-genome-diff]]"
  - "[[04-alignment-engine]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Levenshtein 1966 - Binary Codes Capable of Correcting Deletions, Insertions, and Reversals]]"
  - "[[Wagner 1974 - The String-to-String Correction Problem]]"
  - "[[Hirschberg 1975 - A Linear Space Algorithm for Computing Maximal Common Subsequences]]"
  - "[[Algorithms on Strings, Trees, and Sequences (Gusfield)]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[An Introduction to Bioinformatics Algorithms (Jones)]]"
---

# Edit Distance

> [!abstract]
> The edit distance (Levenshtein distance) between two strings is the smallest number of single-letter substitutions, insertions and deletions that turn one into the other; a dynamic programming table of all prefix pairs computes it in $O(nm)$ time, a traceback through the table recovers an optimal alignment, and two rows (for the distance) or divide and conquer (for the alignment) bring the memory down to linear.

## Problem

- **Input**: strings $s = s_1 \dots s_n$ and $t = t_1 \dots t_m$ over an alphabet $\Sigma$.
- **Output**: $d(s, t)$, the minimum number of edit operations (substitute one letter, delete one letter, insert one letter) that transform $s$ into $t$,[^levenshtein][^wagner] and one optimal **edit transcript** or alignment that achieves it.[^gusfield]
- **Biological use**: comparing a read with the reference segment it came from when the sequencing technology makes insertion and deletion errors (homopolymer-length errors, long reads), matching barcodes or UMIs that may have lost or gained a base ([[Demultiplexing]]), describing the difference between two versions of a sequence as a short list of edits ([[03-genome-diff]]), and serving as the unit-cost special case of scored alignment ([[Needleman-Wunsch Algorithm]], [[04-alignment-engine]]).

## Intuition

[[Hamming Distance]] compares position $i$ with position $i$; one insertion shifts everything after it and the count explodes ($d_H = 10$ but $d = 2$ for `ACGTACGTAC` and `CGTACGTACG`, see Implementation). Edit distance lets the two strings slide against each other. Write the two strings one above the other with gaps (an alignment): every column is a match, a substitution, a deletion (letter of $s$ over a gap) or an insertion (gap over a letter of $t$), and the edit distance is the smallest number of non-match columns. As in [[Needleman-Wunsch Algorithm#Intuition|Needleman-Wunsch]], the last column of an optimal alignment has only three possible types, and removing it leaves an optimal alignment of shorter prefixes: so solve all prefix pairs, shortest first ([[Dynamic Programming]]). Wagner and Fischer solved the string-to-string correction problem exactly this way, in time proportional to the product of the lengths.[^wagner]

## Mathematical formulation

**Distance.** $d(s, t) = \min \{\, |e| : e \text{ a sequence of edit operations with } e(s) = t \,\}$, each substitution, insertion or deletion costing 1.[^levenshtein][^wagner]

**Table.** $D(i, j) = d(s_1 \dots s_i,\ t_1 \dots t_j)$ for $0 \le i \le n$, $0 \le j \le m$.

$$D(i, 0) = i, \qquad D(0, j) = j,$$

$$D(i, j) = \min\begin{cases} D(i-1, j) + 1 & \text{delete } s_i\\ D(i, j-1) + 1 & \text{insert } t_j\\ D(i-1, j-1) + [s_i \neq t_j] & \text{match or substitute}\end{cases}$$

and $d(s, t) = D(n, m)$, with $[\cdot]$ equal to 1 if the condition holds and 0 otherwise. The correctness proof is the induction on $i + j$ given for [[Needleman-Wunsch Algorithm#Mathematical formulation|Needleman-Wunsch]], with min instead of max; indeed $d(s, t) = -F(n, m)$ for the Needleman-Wunsch score with $\sigma(a, a) = 0$, $\sigma(a, b) = -1$ for $a \neq b$ and gap penalty 1.

> [!tip] In plain words
> Turning $i$ letters into nothing takes $i$ deletions, and building $j$ letters from nothing takes $j$ insertions. These two borders of the table are the starting point for all the other cells.
>
> The best edit ends in one of three ways: delete a letter, insert a letter, or pair the two last letters, free when they are equal. Add that cost to a smaller problem already solved, and keep the cheapest. CAT to CUT costs 1.

**Traceback.** From $(n, m)$, step to a predecessor that achieves the minimum: diagonal (M if $s_i = t_j$, R otherwise), up (D, deletion of $s_i$), left (I, insertion of $t_j$). The string of operations read from $(0, 0)$ to $(n, m)$ is the edit transcript.[^gusfield] Ties give co-optimal transcripts.

**Properties** (each proved in Exercise 2).

- $|n - m| \le d(s, t) \le \max(n, m)$.
- If $n = m$, $d(s, t) \le d_H(s, t)$: the all-substitution alignment is one candidate.
- $d$ is a **metric**: $d(s, t) = 0 \iff s = t$, $d(s, t) = d(t, s)$ (reverse every operation), and $d(s, u) \le d(s, t) + d(t, u)$ (concatenate the two edit sequences).
- **Indel distance.** If substitutions are forbidden (or cost 2), the distance is $n + m - 2\,\mathrm{LCS}(s, t)$ ([[Longest Common Subsequence]]).

**Linear space for the alignment.** Split $s$ at $h = \lfloor n/2 \rfloor$. Any path from $(0, 0)$ to $(n, m)$ leaves row $h$ at some column $j$, so

$$d(s, t) = \min_{0 \le j \le m} \Big[ d(s_{1..h},\ t_{1..j}) + d(s_{h+1..n},\ t_{j+1..m}) \Big].$$

> [!tip] In plain words
> Cut $s$ in the middle. Its first half must be aligned with some beginning of $t$, and its second half with the rest. Try every cutting point $j$ of $t$, add the two distances, and keep the smallest total.

The first terms for all $j$ form the last row of a forward table; the second terms form the last row of the table of the two reversed suffixes. Both need only $O(m)$ memory. Fix the minimizing $j^*$, recurse on $(s_{1..h}, t_{1..j^*})$ and $(s_{h+1..n}, t_{j^*+1..m})$, and concatenate the two alignments: Hirschberg's divide-and-conquer method, introduced for the longest common subsequence and used for alignment in linear space ([[Hirschberg Algorithm]]).[^hirschberg][^jones]

## Algorithm

```text
EDIT-DISTANCE(s, t)                         // n = |s|, m = |t|
  for i in 0..n: D[i][0] ← i
  for j in 0..m: D[0][j] ← j
  for i in 1..n:
    for j in 1..m:
      D[i][j] ← min(D[i-1][j] + 1, D[i][j-1] + 1, D[i-1][j-1] + [s[i] ≠ t[j]])
  return D[n][m]                            // traceback from (n, m) for the transcript

DISTANCE-ONLY: keep rows i-1 and i                          O(min(n, m)) memory
HIRSCHBERG(s, t): forward row to the middle of s, backward row from the end,
                  j* = argmin(fwd[j] + bwd[j]), recurse on both halves     O(n + m) memory
```

![[edit-distance-dp-table.svg]]

The figure shows the table of the worked example, $s = $ `ACGTCA`, $t = $ `AGTCCA`: borders count pure deletions or insertions, every inner cell is the minimum over its three predecessors, and the highlighted path (M D M M I M M) is one optimal transcript.

## Complexity

| | Time | Space |
|---|---|---|
| Full table with traceback[^wagner] | $\Theta(nm)$ | $\Theta(nm)$ |
| Distance only, two rows | $\Theta(nm)$ | $O(\min(n, m))$ |
| Hirschberg, distance and alignment[^hirschberg] | $O(nm)$, at most about $2nm$ cells | $O(n + m)$ |
| Band $\lvert i - j \rvert \le k$, distance known to be $\le k$ | $O(k \min(n, m))$ | $O(k)$ per row |
| Band doubling $k = 1, 2, 4, \dots$ (Advanced) | $O(d \min(n, m))$ | $O(d)$ per row |
| Bit-parallel columns ([[Bit-Parallel String Matching]]) | $O(n \lceil m/w \rceil)$ for word size $w$ | $O(\lceil m/w \rceil)$ |

For two 100 kb sequences, the full table has $10^{10}$ cells (10 GB at one byte per cell); two rows hold $2 \times 10^5$ integers ([[Space Complexity]]).

## Implementation

```python
import random
from collections import deque

def edit_table(s, t):
    """D[i][j] = edit distance between s[:i] and t[:j] (unit costs)."""
    n, m = len(s), len(t)
    D = [[0] * (m + 1) for _ in range(n + 1)]
    for i in range(n + 1):
        D[i][0] = i                                  # delete the i letters of s[:i]
    for j in range(m + 1):
        D[0][j] = j                                  # insert the j letters of t[:j]
    for i in range(1, n + 1):
        for j in range(1, m + 1):
            D[i][j] = min(D[i - 1][j] + 1,           # delete s[i-1]
                          D[i][j - 1] + 1,           # insert t[j-1]
                          D[i - 1][j - 1] + (s[i - 1] != t[j - 1]))   # match or substitute
    return D

def traceback(s, t, D):
    """One optimal alignment and its edit transcript (M match, R replace, D delete, I insert)."""
    i, j, top, bottom, ops = len(s), len(t), [], [], []
    while i > 0 or j > 0:
        if i > 0 and j > 0 and D[i][j] == D[i - 1][j - 1] + (s[i - 1] != t[j - 1]):
            top.append(s[i - 1]); bottom.append(t[j - 1]); ops.append("M" if s[i - 1] == t[j - 1] else "R")
            i, j = i - 1, j - 1
        elif i > 0 and D[i][j] == D[i - 1][j] + 1:
            top.append(s[i - 1]); bottom.append("-"); ops.append("D"); i -= 1
        else:
            top.append("-"); bottom.append(t[j - 1]); ops.append("I"); j -= 1
    return "".join(reversed(top)), "".join(reversed(bottom)), "".join(reversed(ops))

def last_row(s, t):
    """Edit distances between all of s and every prefix t[:j], in O(len(t)) memory."""
    prev = list(range(len(t) + 1))
    for i in range(1, len(s) + 1):
        cur = [i] + [0] * len(t)
        for j in range(1, len(t) + 1):
            cur[j] = min(prev[j] + 1, cur[j - 1] + 1, prev[j - 1] + (s[i - 1] != t[j - 1]))
        prev = cur
    return prev

def edit_distance(s, t):
    """Distance only, two rows: O(nm) time, O(min(n, m)) memory."""
    if len(t) > len(s):
        s, t = t, s
    return last_row(s, t)[-1]

def hirschberg(s, t):
    """Optimal alignment in linear space: split s in the middle, find where an optimal path
    crosses that row from forward and backward distance rows, recurse on both halves."""
    if len(s) == 0:
        return "-" * len(t), t
    if len(t) == 0:
        return s, "-" * len(s)
    if len(s) == 1 or len(t) == 1:                    # small base case: full table is O(n + m)
        a, b, _ = traceback(s, t, edit_table(s, t))
        return a, b
    mid = len(s) // 2
    fwd = last_row(s[:mid], t)                        # d(s[:mid], t[:j]) for all j
    bwd = last_row(s[mid:][::-1], t[::-1])[::-1]      # d(s[mid:], t[j:]) for all j
    split = min(range(len(t) + 1), key=lambda j: fwd[j] + bwd[j])
    a1, b1 = hirschberg(s[:mid], t[:split])
    a2, b2 = hirschberg(s[mid:], t[split:])
    return a1 + a2, b1 + b2

def cost(a, b):
    """Number of non-match columns of an alignment."""
    return sum(x != y for x, y in zip(a, b))

def bfs_distance(s, t, alphabet="AC"):
    """Independent oracle: fewest single edits from s to t, breadth-first over strings."""
    limit, seen, queue = max(len(s), len(t)), {s}, deque([(s, 0)])
    while queue:
        u, d = queue.popleft()
        if u == t:
            return d
        nbrs = {u[:i] + u[i + 1:] for i in range(len(u))}
        nbrs |= {u[:i] + c + u[i + 1:] for i in range(len(u)) for c in alphabet}
        if len(u) < limit:
            nbrs |= {u[:i] + c + u[i:] for i in range(len(u) + 1) for c in alphabet}
        for v in nbrs - seen:
            seen.add(v); queue.append((v, d + 1))

s, t = "ACGTCA", "AGTCCA"                             # invented pair
D = edit_table(s, t)
for row in D:
    print(" ".join(f"{x}" for x in row))
print(traceback(s, t, D))
print(hirschberg(s, t), edit_distance(s, t))

rng = random.Random(1)
for _ in range(300):
    a = "".join(rng.choices("AC", k=rng.randint(0, 6)))
    b = "".join(rng.choices("AC", k=rng.randint(0, 6)))
    d = edit_table(a, b)[-1][-1]
    x, y, ops = traceback(a, b, edit_table(a, b))
    h1, h2 = hirschberg(a, b)
    assert d == bfs_distance(a, b) == edit_distance(a, b) == cost(x, y) == cost(h1, h2) == edit_distance(b, a)
    assert x.replace("-", "") == a == h1.replace("-", "") and y.replace("-", "") == b == h2.replace("-", "")
print("300 random pairs agree with the BFS oracle")

print(edit_distance("ACGTACGTAC", "CGTACGTACG"),
      sum(p != q for p, q in zip("ACGTACGTAC", "CGTACGTACG")))
n = 1000
for _ in range(3):                                    # simulated unrelated uniform DNA
    a = "".join(rng.choices("ACGT", k=n)); b = "".join(rng.choices("ACGT", k=n))
    print(round(edit_distance(a, b) / n, 3), round(sum(p != q for p, q in zip(a, b)) / n, 3))
```

```text
0 1 2 3 4 5 6
1 0 1 2 3 4 5
2 1 1 2 2 3 4
3 2 1 2 3 3 4
4 3 2 1 2 3 4
5 4 3 2 1 2 3
6 5 4 3 2 2 2
('ACGT-CA', 'A-GTCCA', 'MDMMIMM')
('ACGTC-A', 'A-GTCCA') 2
300 random pairs agree with the BFS oracle
2 10
0.53 0.747
0.522 0.744
0.541 0.754
```

What the output shows:

- **Co-optimal alignments.** The full traceback and Hirschberg return two different alignments of cost 2 (`ACGT-CA` and `ACGTC-A` over `A-GTCCA`): the inserted C can sit on either side of the existing C. Any tool reports one of several optima, chosen by its tie-breaking rule.
- **An independent oracle.** Breadth-first search over all strings reachable by single edits knows nothing about tables; it agrees with the table, the two-row version, the alignment costs of both tracebacks and the symmetric call on 300 random pairs, including empty strings.
- **Unrelated sequences.** For pairs of simulated random 1,000-base sequences, $d/n$ is 0.52 to 0.54 while the Hamming proportion is 0.74 to 0.75 (its expectation is $3/4$, [[Hamming Distance#Mathematical representation]]). Because gaps let letters re-pair, two unrelated DNA sequences are only about half an edit per base apart: a normalized edit distance of 0.4 is not evidence of homology.

## Worked example

> [!example] Edit distance of `ACGTCA` and `AGTCCA` (invented)
> 1. **Borders.** Row 0 is $0, 1, \dots, 6$ (insert the letters of $t$), column 0 is $0, 1, \dots, 6$ (delete the letters of $s$).
> 2. **One cell.** $D(2, 2)$ compares `AC` with `AG`: $\min(D(1, 2) + 1, D(2, 1) + 1, D(1, 1) + [C \neq G]) = \min(2, 2, 1) = 1$ (substitute C by G).
> 3. **Another.** $D(4, 3)$ compares `ACGT` with `AGT`: the diagonal gives $D(3, 2) + [T \neq T] = 1 + 0 = 1$, the best: `ACGT` becomes `AGT` by deleting C.
> 4. **Result.** $D(6, 6) = 2$.
> 5. **Traceback** (diagonal first, then up, then left): $(6,6) \to (5,5) \to (4,4)$ by two matches (A, C); at $(4, 4)$ the diagonal would give $D(3,3) + 1 = 3$ and up $D(3, 4) + 1 = 4$, but left gives $D(4, 3) + 1 = 2$: insertion of $t_4 = $ C; then matches T and G down to $(2, 1)$, where only "up" works ($D(1, 1) + 1 = 1$): deletion of $s_2 = $ C; finally match A.
>
> ```text
> s  A C G T - C A
>    |   | |   | |
> t  A - G T C C A
>    M D M M I M M     d = 2: delete C, insert C
> ```
> The two edits do not cancel: the C removed after A and the C added after T change the order of the letters, which no single operation does.

## Limitations

> [!warning] Unit costs ignore biology
> Every substitution costs 1, every indel costs 1 per base. Transitions and transversions, chemically similar amino acids and long single indels (one event, many bases) all deserve different costs: use scores ([[Substitution Matrix]]) and affine gaps ([[Gap Penalty]]) in [[Needleman-Wunsch Algorithm]].

> [!warning] Global by definition
> $d(s, t)$ forces both strings to be used entirely. A read against a whole genome, or a gene against a chromosome, needs a free start and end in the long string ([[Approximate Pattern Matching]], [[Semi-Global Alignment]]); two sequences sharing one domain need local alignment ([[Smith-Waterman Algorithm]]).

- **Quadratic time.** Even in linear space, two bacterial genomes ($5 \times 10^6$ bases each) need $2.5 \times 10^{13}$ cell updates; genome comparison starts from exact anchors instead ([[Seed and Extend]]).
- **Distance, not significance.** About $0.53n$ between unrelated random DNA (Implementation): interpret a distance only against that baseline.

## Variants and successors

- **Weighted edit distance**: arbitrary costs per operation and letter pair; with scores instead of costs it is [[Needleman-Wunsch Algorithm]].[^wagner]
- **Indel distance and [[Longest Common Subsequence]]**: substitutions forbidden; the basis of line-based diff tools.
- **Free start and end in the text**: [[Approximate Pattern Matching]] (occurrences within $k$ edits), [[Semi-Global Alignment]].
- **Linear space**: [[Hirschberg Algorithm]].[^hirschberg]
- **Speed-ups**: bands when the distance is small (Advanced), bit-parallel columns ([[Bit-Parallel String Matching]]).
- **Learning it in context**: Compeau and Pevzner introduce edit distance within their chapter on comparing biological sequences, as a cousin of alignment scoring.[^compeau]

## Advanced (L3)

- **Bands.** A path through cell $(i, j)$ makes at least $|i - j|$ horizontal or vertical moves before reaching it, so a transcript of cost $\le k$ never leaves the band $|i - j| \le k$. Computing only those $O(k \min(n, m))$ cells and treating the others as "more than $k$" gives the exact distance when it is $\le k$, and a certificate that it exceeds $k$ otherwise. Doubling $k$ until the certificate succeeds costs $O(d \min(n, m))$ in total, $d$ the distance, since the bands form a geometric series (Exercise 4). On a 2,000-base sequence with 20 random edits, this computes 6 % of the full table.
- **Why Hirschberg costs at most about $2nm$.** The top call computes $hm + (n - h)m = nm$ cells; its two children split $t$ at $j^*$ and compute $\frac{n}{2} j^* + \frac{n}{2}(m - j^*) = nm/2$; each level halves the work, so the total is below $nm(1 + 1/2 + 1/4 + \dots) = 2nm$ (Exercise 5). Space stays $O(n + m)$: the rows of one call are freed before the recursion.[^hirschberg][^jones]
- **Scores are not costs.** A Needleman-Wunsch score with match $+1$, mismatch $-1$ and gap $-1$ does not rank alignments by edit cost: it weighs substitutions and gaps as $2 : 1.5$ instead of $1 : 1$ (Exercise 6). Only the $0, -1, -1$ scheme is the edit distance.

## Exercises

> [!question] Exercise 1 (L2)
> Fill the table $D$ for $s = $ `GAT` and $t = $ `GTA` by hand, give $d(s, t)$, and write two different optimal edit transcripts.

> [!success]- Solution
> ```text
>       ε  G  T  A
>   ε   0  1  2  3
>   G   1  0  1  2
>   A   2  1  1  1
>   T   3  2  1  2
> ```
> $d = 2$. Transcript 1: `MRR` (G = G, A → T, T → A), two substitutions. Transcript 2: `MDMI` (`GAT-` over `G-TA`): delete A, keep T, insert A. Both cost 2; the table cannot prefer one, only a tie-breaking rule or a scoring scheme with different costs can.

> [!question] Exercise 2 (L2)
> Prove that $|n - m| \le d(s, t) \le \max(n, m)$, that $d(s, t) \le d_H(s, t)$ when $n = m$, and that $d$ satisfies the triangle inequality.

> [!success]- Solution
> **Lower bound**: substitutions keep the length, each insertion or deletion changes it by 1, so at least $|n - m|$ indels are needed. **Upper bound**: with $n \ge m$, substitute the first $m$ letters where needed and delete the remaining $n - m$: at most $m + (n - m) = n$ operations. **Hamming**: the alignment without gaps is one candidate and costs exactly $d_H$. **Triangle inequality**: an optimal sequence from $s$ to $t$ followed by an optimal sequence from $t$ to $u$ transforms $s$ into $u$ in $d(s, t) + d(t, u)$ operations, so the minimum $d(s, u)$ is at most that. Symmetry holds because each operation has an inverse of the same cost (insertion and deletion, substitution and its reverse).

> [!question] Exercise 3 (L2, Python)
> Convert an alignment into a list of edits `(position in s, ref, alt)`, apply the list to $s$, and check on 500 random DNA pairs that you recover $t$ with exactly $d(s, t)$ edits. Use the code of the Implementation.

> [!success]- Solution
> ```python
> def edits(top, bottom):
>     """Edits of an alignment in 0-based coordinates of s, as (position, ref, alt)."""
>     out, pos = [], 0
>     for a, b in zip(top, bottom):
>         if a == b:
>             pos += 1
>         elif b == "-":
>             out.append((pos, a, "")); pos += 1       # deletion of s[pos]
>         elif a == "-":
>             out.append((pos, "", b))                 # insertion before s[pos]
>         else:
>             out.append((pos, a, b)); pos += 1        # substitution
>     return out
>
> def apply_edits(s, ed):
>     parts, last = [], 0
>     for pos, ref, alt in ed:
>         parts += [s[last:pos], alt]
>         last = pos + len(ref)
>     return "".join(parts) + s[last:]
>
> a, b, _ = traceback(s, t, edit_table(s, t))
> print(edits(a, b), apply_edits(s, edits(a, b)))
> rng = random.Random(4)
> for _ in range(500):
>     x = "".join(rng.choices("ACGT", k=rng.randint(0, 12))); y = "".join(rng.choices("ACGT", k=rng.randint(0, 12)))
>     p, q, _ = traceback(x, y, edit_table(x, y))
>     assert apply_edits(x, edits(p, q)) == y and len(edits(p, q)) == edit_distance(x, y)
> print("500 pairs: applying the edits to s gives t")
> ```
> ```text
> [(1, 'C', ''), (4, '', 'C')] AGTCCA
> 500 pairs: applying the edits to s gives t
> ```
> This is the shape of a variant list against a reference: positions in reference coordinates, a reference allele and an alternative allele ([[03-genome-diff]]). Different co-optimal alignments give different but equally short lists, so two programs can describe the same difference differently; comparing their outputs needs a convention for where an indel is placed ([[Variant Calling]]).

> [!question] Exercise 4 (L3, Python)
> Implement the banded computation for a threshold $k$ and the doubling strategy, then compare it with the full distance on a simulated 2,000-base sequence and copies carrying 5, 20 and 80 random edits. Count the cells computed.

> [!success]- Solution
> ```python
> def banded_distance(s, t, k):
>     """(distance, cells) if the distance is <= k, else (None, cells); only cells with |i - j| <= k."""
>     n, m = len(s), len(t)
>     if abs(n - m) > k:
>         return None, 0
>     INF = k + 1                                       # any value > k means "too far"
>     prev = {j: j for j in range(min(m, k) + 1)}
>     cells = len(prev)
>     for i in range(1, n + 1):
>         cur = {}
>         for j in range(max(0, i - k), min(m, i + k) + 1):
>             if j == 0:
>                 v = i
>             else:
>                 v = min(prev.get(j - 1, INF) + (s[i - 1] != t[j - 1]), cur.get(j - 1, INF) + 1)
>             cur[j] = min(v, prev.get(j, INF) + 1, INF)
>         prev, cells = cur, cells + len(cur)
>     return (prev[m] if prev[m] <= k else None), cells
>
> def doubling_distance(s, t):
>     """Try k = 1, 2, 4, ... until the banded computation certifies the distance."""
>     k, total = 1, 0
>     while True:
>         d, cells = banded_distance(s, t, k)
>         total += cells
>         if d is not None:
>             return d, total, k
>         k *= 2
>
> def mutate(seq, n_edits, rng):
>     seq = list(seq)
>     for _ in range(n_edits):
>         i, op = rng.randrange(len(seq)), rng.choice("SID")
>         if op == "S": seq[i] = rng.choice("ACGT".replace(seq[i], ""))
>         elif op == "I": seq.insert(i, rng.choice("ACGT"))
>         else: del seq[i]
>     return "".join(seq)
>
> rng = random.Random(5)
> ref = "".join(rng.choices("ACGT", k=2000))
> for e in (5, 20, 80):
>     read = mutate(ref, e, rng)
>     d, cells, k = doubling_distance(ref, read)
>     print(e, d, edit_distance(ref, read), k, cells, (len(ref) + 1) * (len(read) + 1))
> ```
> ```text
> 5 5 5 8 67949 4006002
> 20 20 20 32 246424 3995997
> 80 79 79 128 999390 4012005
> ```
> The banded result always equals the full distance (80 random edits gave $d = 79$: one edit was undone or absorbed by another). The cells computed grow with $d$, from 1.7 % of the table for $d = 5$ to 25 % for $d = 79$: banding pays when sequences are similar, which is the usual case for a read and its true location.

> [!question] Exercise 5 (L3)
> Show that Hirschberg's method computes at most $2nm$ table cells in total and uses $O(n + m)$ memory, while returning an optimal alignment.

> [!success]- Solution
> **Work.** A call on $(s', t')$ with $|s'| = a$, $|t'| = b$ computes $ab$ cells for its two half-rows. Its children receive $a/2$ rows each and split the $b$ columns as $j^*$ and $b - j^*$: together $\frac{a}{2} j^* + \frac{a}{2}(b - j^*) = ab/2$. By induction, the calls at depth $\ell$ compute $nm/2^\ell$ cells in total, and $\sum_{\ell \ge 0} nm/2^\ell = 2nm$. **Memory.** Each call keeps two rows of $b + 1$ integers, freed before recursing; the recursion depth is $\lceil \log_2 n \rceil$. **Optimality.** The split formula of the Mathematical formulation picks a column $j^*$ where an optimal path crosses the middle row; optimal alignments of the two halves, concatenated, cost $\mathrm{fwd}[j^*] + \mathrm{bwd}[j^*] = d(s, t)$.

> [!question] Exercise 6 (L3)
> Two strings of lengths $n$ and $m$ are aligned with $M$ match columns, $R$ substitution columns and $G$ gap columns. Show that the Needleman-Wunsch score with match $+1$, mismatch $-1$, gap $-1$ equals $\frac{n + m}{2} - 2R - \frac{3}{2} G$, and conclude what it optimizes compared with the edit distance.

> [!success]- Solution
> Each match or substitution column uses one letter of each string and each gap column uses one letter of one string: $2M + 2R + G = n + m$, so $M = \frac{n + m - 2R - G}{2}$. The score is $M - R - G = \frac{n + m}{2} - 2R - \frac{3}{2}G$. For fixed $n, m$, maximizing the score minimizes $2R + 1.5\,G$, whereas the edit distance minimizes $R + G$. The two objectives weigh a gap column against a substitution as $0.75$ versus $1$, so they can rank alignments differently; only mismatch and gap costs that are equal (match $0$, mismatch $-1$, gap $-1$) make the optimal score equal to $-d(s, t)$.

## Mastery checklist

- [ ] 1 Recognized: I can define the edit distance with its three operations and compute it for two short strings.
- [ ] 2 Understood: I can derive the recurrence, prove it is a metric with $|n - m| \le d \le \max(n, m)$, and explain the traceback and why ties give several transcripts.
- [ ] 3 Practiced: I can implement the full table with traceback, the two-row distance and Hirschberg's linear-space alignment, tested against a brute-force oracle.
- [ ] 4 Applied: in [[03-genome-diff]] and [[04-alignment-engine]], I describe the differences between real sequence versions as a list of edits and compare reads with their reference segment, using a band when they are similar.
- [ ] 5 Explained: I can teach why edit distance replaces Hamming distance when indels occur, what $0.53n$ between random sequences implies, and when to move to scores, local or semi-global modes.

## References

[^levenshtein]: [[Levenshtein 1966 - Binary Codes Capable of Correcting Deletions, Insertions, and Reversals]], *Soviet Physics Doklady* 10(8):707-710: the coding-theory origin of the distance that bears the author's name.
[^wagner]: [[Wagner 1974 - The String-to-String Correction Problem]], *Journal of the ACM* 21(1):168-173: distance as the minimum cost of substitutions, deletions and insertions, computed by dynamic programming in time proportional to the product of the lengths.
[^hirschberg]: [[Hirschberg 1975 - A Linear Space Algorithm for Computing Maximal Common Subsequences]], *Communications of the ACM* 18(6):341-343: quadratic time and linear space by divide and conquer.
[^gusfield]: [[Algorithms on Strings, Trees, and Sequences (Gusfield)]], part on inexact matching and dynamic programming (edit distance, edit transcripts with the operations I, D, R, M, and ch. 12 "Refining Core String Edits and Alignments").
[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "How Do We Compare Biological Sequences?" (edit distance alongside pairwise alignment).
[^jones]: [[An Introduction to Bioinformatics Algorithms (Jones)]], divide-and-conquer part: space-efficient sequence alignment.
