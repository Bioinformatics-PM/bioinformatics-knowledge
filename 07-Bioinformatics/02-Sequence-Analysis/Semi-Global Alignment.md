---
aliases:
  - Semiglobal Alignment
  - End-Gap-Free Alignment
  - Glocal Alignment
  - Fitting Alignment
  - Overlap Alignment
  - Alignement semi-global
tags:
  - type/algorithm
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Needleman-Wunsch Algorithm]]"
  - "[[Smith-Waterman Algorithm]]"
  - "[[Gap Penalty]]"
  - "[[Sequence Alignment]]"
  - "[[Dynamic Programming]]"
related:
  - "[[Gotoh Algorithm]]"
  - "[[Read Mapping]]"
  - "[[Seed and Extend]]"
  - "[[Approximate Pattern Matching]]"
  - "[[Edit Distance]]"
  - "[[Genome Assembly]]"
  - "[[Overlap-Layout-Consensus]]"
  - "[[Reverse Complement]]"
projects:
  - "[[04-alignment-engine]]"
  - "[[05-sequence-search]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Algorithms on Strings, Trees, and Sequences (Gusfield)]]"
  - "[[Myers 2005 - The Fragment Assembly String Graph]]"
---

# Semi-Global Alignment

> [!abstract]
> Semi-global alignment is global alignment that does not charge for gaps at chosen ends: a read is aligned in full against only part of a genome (fitting), or the end of one read against the start of another (overlap), with the same $O(nm)$ table and two small changes, the borders and where the answer is read.

## Problem

- **Input**: sequences $s = s_1 \dots s_n$ and $t = t_1 \dots t_m$, a substitution score $\sigma(a, b)$ ([[Substitution Matrix]]), a linear gap penalty $d > 0$ ([[Gap Penalty]]), and the list of ends whose overhang is free.
- **Output**: the best score of a global alignment of the allowed pieces of $s$ and $t$, with one optimal alignment and its coordinates. The two standard cases:
  - **fitting**: all of $s$ against a substring of $t$ (free prefix and suffix of $t$);
  - **overlap**: a suffix of $s$ against a prefix of $t$ (free prefix of $s$, free suffix of $t$).
- **Biological use**: a sequencing read is a full copy of a piece of the genome, so it must be aligned end to end, but the rest of the genome is not evidence of anything ([[Read Mapping]]). Two reads from overlapping positions share a suffix-prefix overlap, the basic relation of overlap-based assembly ([[Overlap-Layout-Consensus]]).[^myers] Durbin and colleagues treat the all-free case as "overlap matches"; Compeau and Pevzner pose fitting and overlap alignment as separate problems.[^durbin][^compeau] [[04-alignment-engine]] adds the modes next to global and local alignment; [[05-sequence-search]] uses fitting to verify candidates found by seeds.

![[alignment-modes-global-local-fitting-overlap.svg]]

## Intuition

[[Needleman-Wunsch Algorithm|Global alignment]] charges every gap, including the gaps that only say "this sequence is longer". Aligning a 10-nt read to an 18-nt reference globally forces 8 gap columns: the aligner either pays for them as one block or scatters them to collect chance matches (worked example). [[Smith-Waterman Algorithm|Local alignment]] removes the problem but goes too far: it may also drop the ends of the read when they contain errors. Semi-global alignment sits between them: it frees exactly the overhangs that carry no information, and nothing else.

Two facts make the change cheap. A free *start* in a sequence means the path may enter the table anywhere along the corresponding border, so that border is set to 0 instead of $-kd$. A free *end* means the path may leave anywhere along the opposite border, so the answer is the maximum of the last row or last column instead of the corner.

## Mathematical formulation

Let $F(i, j)$ be the best score of an alignment of $s_1 \dots s_i$ and $t_1 \dots t_j$ in which the allowed leading overhang is free. The recurrence is the global one:[^durbin]
$$F(i, j) = \max\begin{cases} F(i-1, j-1) + \sigma(s_i, t_j)\\ F(i-1, j) - d\\ F(i, j-1) - d\end{cases} \qquad 1 \le i \le n,\ 1 \le j \le m.$$

> [!tip] In plain words
> Inside the table, nothing changes: pair the two letters, or put one of them opposite a gap, and keep the best total. The freedom at the ends comes from elsewhere: the values on the borders and the cell where the final score is read.

Only the borders and the end cell change:

| Free part | Effect on the table |
|---|---|
| prefix of $s$ | $F(i, 0) = 0$ instead of $-id$ |
| prefix of $t$ | $F(0, j) = 0$ instead of $-jd$ |
| suffix of $s$ | answer $\max_i F(i, m)$, the best cell of the **last column** |
| suffix of $t$ | answer $\max_j F(n, j)$, the best cell of the **last row** |

- **Fitting** $s$ into $t$: $F(0, j) = 0$, $F(i, 0) = -id$, answer $\max_j F(n, j)$.
- **Overlap**, suffix of $s$ with prefix of $t$: $F(i, 0) = 0$, $F(0, j) = -jd$, answer $\max_j F(n, j)$.
- **All ends free**: both borders 0, answer the best cell of the last row or column. The alignment must still reach the first row or column and the last row or column, so one sequence is consumed at each end: this covers both overlap orientations and both containments (Exercise 3).[^durbin]

**Correctness.** A path that starts on a zero border has skipped a prefix at no cost, and every allowed prefix corresponds to one border cell; the rest is the [[Needleman-Wunsch Algorithm|global]] argument by induction on $i + j$. Taking the maximum over the last row (or column) ranges over every allowed suffix. So the DP score equals the best global score over the pieces the mode allows, which is exactly the definition the tests below check.

**Difference with local alignment.** Smith-Waterman also floors every inner cell at 0, which lets an alignment start in the middle of *both* sequences. Semi-global alignment never does: whatever is not free is aligned and scored, errors at the ends included.

## Algorithm

```text
SEMI-GLOBAL(s, t, σ, d, free_s = (prefix, suffix), free_t = (prefix, suffix))
  F[0][0] ← 0
  F[i][0] ← 0 if free_s.prefix else -i·d        for i in 1..n
  F[0][j] ← 0 if free_t.prefix else -j·d        for j in 1..m
  fill F[i][j] with the global recurrence
  ends ← {(n, m)} ∪ {(i, m) : free_s.suffix} ∪ {(n, j) : free_t.suffix}
  (i, j) ← argmax over ends of F
  trace back as in Needleman-Wunsch, but stop on a free border
    (j = 0 with free_s.prefix, or i = 0 with free_t.prefix)
  return F[i*][j*], the alignment, and the coordinates of both pieces
```

## Complexity

| | Time | Space |
|---|---|---|
| Any semi-global mode, score and alignment | $O(nm)$ | $O(nm)$ |
| Score only | $O(nm)$ | $O(\min(n, m))$ |
| Fitting a read of length $n$ into a whole genome of length $G$ | $O(nG)$ | $O(n)$ for the score |
| Fitting into a candidate window of length $n + 2k$ found by a seed ([[Seed and Extend]]) | $O(n(n + 2k))$ | $O(n^2)$ |

The modes cost the same as global alignment. What makes read mapping fast is not the alignment but restricting it to a few candidate windows.

## Implementation

Standard library only. One function with four flags covers global, fitting, overlap and all-free alignment; the oracle is the definition: the best global score over every pair of pieces the mode allows.

```python
import random

GAP = "-"


def semi_global(s: str, t: str, sub, gap: int, free_s=(False, False), free_t=(False, False)):
    """Align s (rows) with t (columns), linear gap score `gap` (< 0).

    free_s = (skip a prefix of s for free, skip a suffix of s for free); free_t the same for t.
    Returns (score, row_s, row_t, (start_s, end_s, start_t, end_t)), 0-based half-open.
    """
    n, m = len(s), len(t)
    F = [[0] * (m + 1) for _ in range(n + 1)]
    for i in range(1, n + 1):
        F[i][0] = 0 if free_s[0] else i * gap          # free leading part of s
    for j in range(1, m + 1):
        F[0][j] = 0 if free_t[0] else j * gap          # free leading part of t
    for i in range(1, n + 1):
        for j in range(1, m + 1):
            F[i][j] = max(F[i - 1][j - 1] + sub(s[i - 1], t[j - 1]),
                          F[i - 1][j] + gap, F[i][j - 1] + gap)
    ends = [(n, m)]
    if free_s[1]:
        ends += [(i, m) for i in range(n)]             # stop early in s: best of last column
    if free_t[1]:
        ends += [(n, j) for j in range(m)]             # stop early in t: best of last row
    bi, bj = max(ends, key=lambda c: F[c[0]][c[1]])
    a, b, i, j = [], [], bi, bj
    while i > 0 or j > 0:
        if (j == 0 and free_s[0]) or (i == 0 and free_t[0]):
            break                                       # the rest of the prefix is free
        if i > 0 and j > 0 and F[i][j] == F[i - 1][j - 1] + sub(s[i - 1], t[j - 1]):
            a.append(s[i - 1]); b.append(t[j - 1]); i, j = i - 1, j - 1
        elif i > 0 and F[i][j] == F[i - 1][j] + gap:
            a.append(s[i - 1]); b.append(GAP); i -= 1
        else:
            a.append(GAP); b.append(t[j - 1]); j -= 1
    return F[bi][bj], "".join(reversed(a)), "".join(reversed(b)), (i, bi, j, bj)


MODES = {"global": ((False, False), (False, False)),
         "fitting": ((False, False), (True, True)),      # all of s inside t
         "overlap": ((True, False), (False, True)),      # suffix of s, prefix of t
         "end-free": ((True, True), (True, True))}       # all four ends free


def simple(match: int = 2, mismatch: int = -1):
    return lambda x, y: match if x == y else mismatch


def global_score(s, t, sub, gap):
    return semi_global(s, t, sub, gap)[0]


def by_definition(mode, s, t, sub, gap):
    """Best global score over the pieces of s and t that the mode allows."""
    n, m = len(s), len(t)
    pieces = [(i0, i1, j0, j1) for i0 in range(n + 1) for i1 in range(i0, n + 1)
              for j0 in range(m + 1) for j1 in range(j0, m + 1)]
    allowed = {"global": lambda i0, i1, j0, j1: (i0, i1, j0, j1) == (0, n, 0, m),
               "fitting": lambda i0, i1, j0, j1: (i0, i1) == (0, n),
               "overlap": lambda i0, i1, j0, j1: i1 == n and j0 == 0,
               "end-free": lambda i0, i1, j0, j1: (i0 == 0 or j0 == 0) and (i1 == n or j1 == m)}[mode]
    return max(global_score(s[i0:i1], t[j0:j1], sub, gap) for p in pieces if allowed(*p)
               for i0, i1, j0, j1 in [p])


def rescore(a, b, sub, gap):
    return sum(gap if GAP in (x, y) else sub(x, y) for x, y in zip(a, b))


# Worked example 1 (invented): a 10-nt read with a mismatch at its last base, in an 18-nt reference
read, ref, sub = "TTACGTAGCG", "GGCATTACGTAGCCTTGA", simple(2, -1)
for mode in ("global", "fitting"):
    score, a, b, (i0, i1, j0, j1) = semi_global(read, ref, sub, -2, *MODES[mode])
    print(f"{mode:8} {score:>3}  {a}  {b}  read[{i0}:{i1}] ref[{j0}:{j1}]")

def smith_waterman_score(s, t, sub, gap):
    H = [[0] * (len(t) + 1) for _ in range(len(s) + 1)]
    best = (0, 0, 0)
    for i in range(1, len(s) + 1):
        for j in range(1, len(t) + 1):
            H[i][j] = max(0, H[i-1][j-1] + sub(s[i-1], t[j-1]), H[i-1][j] + gap, H[i][j-1] + gap)
            best = max(best, (H[i][j], i, j))
    return best
print("local   ", smith_waterman_score(read, ref, sub, -2))

# Worked example 2 (invented): two reads whose ends overlap, one sequencing error in the overlap
r1, r2 = "CTGAGCATTGCA", "ATTCCAGGTCA"
for mode in ("global", "overlap"):
    score, a, b, (i0, i1, j0, j1) = semi_global(r1, r2, sub, -2, *MODES[mode])
    print(f"{mode:8} {score:>3}  {a}  {b}  r1[{i0}:{i1}] r2[{j0}:{j1}]")

# Tests against the definitions, on random pairs and scoring schemes
rng = random.Random(15)
for _ in range(300):
    s = "".join(rng.choices("ACGT", k=rng.randint(0, 6)))
    t = "".join(rng.choices("ACGT", k=rng.randint(0, 7)))
    sub, gap = simple(rng.randint(1, 3), -rng.randint(1, 3)), -rng.randint(1, 3)
    for mode, flags in MODES.items():
        score, a, b, (i0, i1, j0, j1) = semi_global(s, t, sub, gap, *flags)
        assert score == by_definition(mode, s, t, sub, gap), (mode, s, t)
        assert rescore(a, b, sub, gap) == score
        assert a.replace(GAP, "") == s[i0:i1] and b.replace(GAP, "") == t[j0:j1]
print("300 random pairs x 4 modes: DP score = best global score over the allowed pieces")
```

```text
global     4  ----TTACGTAG-C--G-  GGCATTACGTAGCCTTGA  read[0:10] ref[0:18]
fitting   17  TTACGTAGCG  TTACGTAGCC  read[0:10] ref[4:14]
local    (18, 9, 13)
global     2  CTGAGCATTGCA  AT-TCCAGGTCA  r1[0:12] r2[0:11]
overlap    9  ATTGCA  ATTCCA  r1[6:12] r2[0:6]
300 random pairs x 4 modes: DP score = best global score over the allowed pieces
```

The `smith_waterman_score` helper is the zero-floored recurrence of [[Smith-Waterman Algorithm]], kept to its score and end cell.

## Worked example

> [!example] A read, three alignment modes (invented data; match +2, mismatch −1, gap −2)
> Read `TTACGTAGCG` (10 nt), reference `GGCATTACGTAGCCTTGA` (18 nt). The read occurs at `ref[4:14]` = `TTACGTAGCC`, with a mismatch at its last base.
> 1. **Global** must place 8 gap columns. Rather than one block of 8 ($-16$), it scatters gaps to pick up chance matches: `----TTACGTAG-C--G-` against the reference, score 4. The alignment is a mess that no variant caller should read.
> 2. **Fitting** sets row 0 to 0, so the read may start under any reference position, and takes the best cell of the last row, so it may end anywhere. Result: `TTACGTAGCG` over `TTACGTAGCC`, score $9 \times 2 - 1 = 17$, at `ref[4:14]`, the whole read with its mismatch.
> 3. **Local** returns 18 at cell (9, 13): it drops the last base of the read, because stopping before a mismatch is always better than paying for it. A mapper using local alignment reports such dropped ends as clipped; fitting keeps the read whole and reports the mismatch, which may be a real variant.
>
> Overlap mode on two invented reads, `CTGAGCATTGCA` and `ATTCCAGGTCA`: the suffix `ATTGCA` of the first aligns with the prefix `ATTCCA` of the second, score $5 \times 2 - 1 = 9$, one mismatch (a sequencing error) in a 6-nt overlap. Global alignment of the two reads scores 2 and is meaningless.

## Limitations

> [!warning] Free ends are a modelling choice
> Fitting assumes the read is complete and correct to its ends. Adapter remnants or low-quality tails then cost mismatches; local alignment, or trimming before alignment ([[FASTQ Format]]), handles them better. Choose the mode from what the sequences are, not from which score is higher.

> [!warning] Every pair of sequences overlaps a little
> A suffix and a prefix of random reads always share a few matching bases, so overlap scores need a minimum overlap length and identity before they count as evidence (Exercise 4).

> [!warning] Orientation and strand
> Overlap alignment is directional: suffix of $s$ with prefix of $t$. Reads come from both strands, so an assembler must try both orders and the [[Reverse Complement]] of one read (Exercise 4).

## Variants and successors

- **Global and local** are the two extremes of the same family: no free ends ([[Needleman-Wunsch Algorithm]]), or free ends everywhere plus a zero floor ([[Smith-Waterman Algorithm]]).
- **Approximate matching**: fitting with unit costs (match 0, mismatch and gap −1) gives the smallest [[Edit Distance]] between a pattern and any substring of a text, the dynamic programming solution of [[Approximate Pattern Matching]] (Exercise 5).[^gusfield]
- **Affine semi-global**: the modes above use a linear gap penalty; the same border and end-cell changes apply to the three tables of the [[Gotoh Algorithm]].
- **Banded fitting**: once a seed fixes the diagonal, only cells near it are computed ([[Seed and Extend]]).

## Advanced (L3)

- **Read mapping in two steps.** A mapper first finds candidate positions with an index ([[Inverted Index]], [[Burrows-Wheeler Transform]]), then aligns the read semi-globally to a window around each candidate. With at most $k$ edits, the read's copy in the genome lies within $k$ positions of the diagonal, so a window of length $n + 2k$ suffices ([[Read Mapping]]).
- **Overlap graphs.** Overlap alignment of every pair of reads, filtered by length and identity, gives the edges of the overlap graph; removing transitively implied overlaps gives the string graph used by overlap-based assemblers.[^myers] All-pairs alignment is quadratic in the number of reads, which is why assemblers first find candidate pairs with shared k-mers ([[Genome Assembly]]).
- **Free ends and statistics.** A fitting score is not a local score: its distribution under a random model differs, so the [[E-Value]] machinery of BLAST does not apply directly to semi-global scores.

## Frontier (M1)

- **Containment and dovetail overlaps.** With all four ends free, the optimum is the best of four relations: $s$ overlaps $t$, $t$ overlaps $s$, $s$ inside $t$, $t$ inside $s$ (Exercise 3). Assembly graphs treat contained reads differently from dovetail overlaps, so separating the four cases matters more than the single best score.

## Exercises

> [!question] Exercise 1 (L2)
> Fill the fitting table of `TAGC` (rows) into `CTACGA` (columns), match +2, mismatch −1, gap −2. Read the answer from the last row and trace back.

> [!success]- Solution
> Row 0 is 0 (free start in $t$), column 0 is $-2i$:
> ```text
>        -  C  T  A  C  G  A
>    -   0  0  0  0  0  0  0
>    T  -2 -1  2  0 -1 -1 -1
>    A  -4 -3  0  4  2  0  1
>    G  -6 -5 -2  2  3  4  2
>    C  -8 -4 -4  0  4  2  3
> ```
> The best cell of the last row is $F(4, 4) = 4$. Traceback: C/C from $F(3, 3) = 2$, then G against a gap from $F(2, 3) = 4$, then A/A and T/T, reaching row 0 at column 1. Alignment `TAGC` over `TA-C`, read entirely aligned to `t[1:4]` = `TAC`. The alternative `TAGC` over `TACG` scores $4 - 2 = 2$: two mismatches cost more than one gap.

> [!question] Exercise 2 (L2)
> Which mode for each task? (a) Align a 150-nt Illumina read to a 5-kb amplicon. (b) Decide whether two long reads overlap. (c) Find a shared domain in two multidomain proteins. (d) Compare two full-length orthologous proteins of similar length.

> [!success]- Solution
> (a) Fitting: the whole read, part of the amplicon. (b) Overlap, in both orders and on both strands, or all ends free. (c) Local ([[Smith-Waterman Algorithm]]): the shared part is inside both sequences. (d) Global ([[Needleman-Wunsch Algorithm]]): both sequences are expected to match end to end ([[Ortholog]]).

> [!question] Exercise 3 (L3, Python)
> Check on random pairs that the all-free score equals the best of the two overlaps and the two containments.

> [!success]- Solution
> ```python
> rng = random.Random(3)
> sub = simple(2, -1)
> for _ in range(300):
>     s = "".join(rng.choices("ACGT", k=rng.randint(0, 8))); t = "".join(rng.choices("ACGT", k=rng.randint(0, 8)))
>     ef = semi_global(s, t, sub, -2, *MODES["end-free"])[0]
>     four = max(semi_global(s, t, sub, -2, *MODES["overlap"])[0],   # suffix of s, prefix of t
>                semi_global(t, s, sub, -2, *MODES["overlap"])[0],   # suffix of t, prefix of s
>                semi_global(s, t, sub, -2, *MODES["fitting"])[0],   # s inside t
>                semi_global(t, s, sub, -2, *MODES["fitting"])[0])   # t inside s
>     assert ef == four
> print("end-free == max(two overlaps, two containments) on 300 random pairs")
> ```
> Output: `end-free == max(two overlaps, two containments) on 300 random pairs`. A path from a zero border to the last row or column starts with $i_0 = 0$ or $j_0 = 0$ and ends with $i_1 = n$ or $j_1 = m$: the four combinations are exactly the four relations.

> [!question] Exercise 4 (L3, Python)
> Read `r2` was sequenced from the opposite strand of `r1` (invented): `r1 = GATTCAGGCTTACGGA`, `r2` = reverse complement of `TTACGGATCCAAGTG`. Compute the overlap score in the four orientations and decide which overlap is real.

> [!success]- Solution
> ```python
> COMP = str.maketrans("ACGT", "TGCA")
> rc = lambda x: x.translate(COMP)[::-1]
> r1 = "GATTCAGGCTTACGGA"
> r2 = rc("TTACGGATCCAAGTG")   # r2 was read from the other strand
> for name, (x, y) in {"r1 -> r2": (r1, r2), "r2 -> r1": (r2, r1),
>                      "r1 -> rc(r2)": (r1, rc(r2)), "rc(r2) -> r1": (rc(r2), r1)}.items():
>     score, a, b, coords = semi_global(x, y, sub, -2, *MODES["overlap"])
>     print(f"{name:13} {score:>3} {a} {b} {coords}")
> ```
> ```text
> r1 -> r2        8 CAGGCTTACGGA CA--CTT--GGA (4, 16, 0, 8)
> r2 -> r1        6 GA-TC-CG-TAA GATTCAGGCTTA (6, 15, 0, 12)
> r1 -> rc(r2)   14 TTACGGA TTACGGA (9, 16, 0, 7)
> rc(r2) -> r1    9 GATCCAAGTG GATTC-AG-G (5, 15, 0, 8)
> ```
> The real overlap is `r1 -> rc(r2)`: 7 identical bases, no gap. The three others still score 6 to 9 by chance, with gaps and mismatches: an assembler needs both orientation checks and thresholds on overlap length and identity.

> [!question] Exercise 5 (M1)
> With match 0, mismatch −1 and gap −1, show that $-\max_j F(n, j)$ of the fitting table is the smallest edit distance between the pattern $s$ and any substring of $t$. Find it for `GATTACA` in `CCGATTTACATTGACAGG` (invented).

> [!success]- Solution
> With these scores, a global alignment scores minus the number of edits, so its best score is $-\mathrm{ED}$ ([[Edit Distance]]). Fitting maximizes over all substrings of $t$, hence returns $-\min_{u \sqsubseteq t} \mathrm{ED}(s, u)$. `semi_global("GATTACA", "CCGATTTACATTGACAGG", lambda x, y: 0 if x == y else -1, -1, *MODES["fitting"])` returns score −1 with `GA-TTACA` over `GATTTACA` at `t[2:10]`: one insertion. Every end cell $(n, j)$ with $-F(n, j) \le k$ marks an approximate occurrence ending at $j$, which is how [[Approximate Pattern Matching]] lists all matches with at most $k$ errors in $O(nm)$.

## Mastery checklist

- [ ] 1 Recognized: I can say which ends are free in fitting and overlap alignment, and how they differ from global and local alignment.
- [ ] 2 Understood: I can derive the border and end-cell changes from the meaning of a free prefix and a free suffix, and fill a small fitting table by hand.
- [ ] 3 Practiced: I implemented the four modes with one function and tested them against the piece-by-piece definition.
- [ ] 4 Applied: in [[05-sequence-search]], I verified seed candidates by fitting reads into reference windows, and in [[04-alignment-engine]] I compared fitting with local alignment on reads with errors at their ends.
- [ ] 5 Explained: I can explain why mappers align reads semi-globally, how overlap alignment feeds assembly graphs, and why semi-global scores need their own thresholds.

## References

[^durbin]: [[Biological Sequence Analysis (Durbin)]], ch. 2 "Pairwise alignment" (global and local alignment, overlap matches with zero borders and the maximum over the last row and column).
[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "How Do We Compare Biological Sequences?" (fitting alignment and overlap alignment as variants of the alignment graph).
[^gusfield]: [[Algorithms on Strings, Trees, and Sequences (Gusfield)]], part on inexact matching, alignment and dynamic programming (alignment variants with free end spaces, approximate occurrences of a pattern in a text).
[^myers]: [[Myers 2005 - The Fragment Assembly String Graph]], *Bioinformatics* 21(Suppl 2):ii79-ii85: overlaps between reads as the input of the string graph.
