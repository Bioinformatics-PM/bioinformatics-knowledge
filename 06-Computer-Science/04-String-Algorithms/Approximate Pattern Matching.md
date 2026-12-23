---
aliases:
  - Approximate String Matching
  - k-Differences Problem
  - String Matching with Errors
  - Fuzzy String Search
  - Recherche approchée de motif
tags:
  - type/algorithm
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Edit Distance]]"
  - "[[Hamming Distance]]"
  - "[[Exact Pattern Matching]]"
  - "[[Pigeonhole Principle]]"
  - "[[Dynamic Programming]]"
related:
  - "[[Semi-Global Alignment]]"
  - "[[Seed and Extend]]"
  - "[[Read Mapping]]"
  - "[[BLAST]]"
  - "[[Inverted Index]]"
  - "[[Aho-Corasick Algorithm]]"
  - "[[Bit-Parallel String Matching]]"
  - "[[Spaced Seed]]"
  - "[[K-mer]]"
projects:
  - "[[04-alignment-engine]]"
  - "[[05-sequence-search]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Navarro 2001 - A Guided Tour to Approximate String Matching]]"
  - "[[Algorithms on Strings, Trees, and Sequences (Gusfield)]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Xin 2016 - Optimal Seed Solver]]"
  - "[[Nurk 2022 - The Complete Sequence of a Human Genome]]"
---

# Approximate Pattern Matching

> [!abstract]
> Approximate pattern matching finds every place where a pattern occurs in a text with at most $k$ edits; the edit-distance table with a zero first row (the occurrence may start anywhere) solves it in $O(mn)$ time and $O(m)$ memory in one pass over the text, and the pigeonhole principle makes it fast in practice: cut the pattern into $k + 1$ pieces, find the pieces exactly, and run the table only around those seeds.

## Problem

- **Input**: a text $T$ of length $n$, a pattern $P$ of length $m$, and a maximum number of errors $k < m$.
- **Output**: every end position $j$ such that some substring $T[i..j)$ satisfies $d(P, T[i..j)) \le k$, where $d$ is the [[Edit Distance]], with the smallest such distance; a start $i$ can be recovered for each end. This is string matching allowing errors, studied mostly under the edit distance.[^navarro][^gusfield] With substitutions only, occurrences are windows of length $m$ within [[Hamming Distance]] $k$: the version Compeau and Pevzner use to find approximate occurrences of DnaA boxes.[^compeau]
- **Biological use**: finding primers, adapters, barcodes or motifs that carry sequencing errors or mutations; locating a read in a reference when it contains insertions and deletions ([[Read Mapping]]); verifying the candidates proposed by seeds ([[Seed and Extend]], [[05-sequence-search]]).

## Intuition

The edit-distance table compares all of $P$ with all of $T$. Here $P$ must be used entirely but may sit anywhere in $T$. Two changes do it. **Free start**: the first row, "empty prefix of $P$ against $T[\,..j)$", is 0 everywhere instead of $j$, because skipping the text before the occurrence costs nothing. **Free end**: instead of reading one corner, read the whole last row; each entry $\le k$ marks an occurrence ending there. Columns depend only on the previous column, so the text is scanned once, left to right, keeping one column of $m + 1$ numbers.

Filling every cell is still $mn$ work. The **filter** idea: if $P$ is cut into $k + 1$ pieces and an occurrence has at most $k$ edits, at least one piece appears **exactly** in it ([[Pigeonhole Principle]]). Exact search is cheap ([[Exact Pattern Matching]], [[Aho-Corasick Algorithm]], [[Inverted Index]]), so find the pieces first and run the table only in short windows around them.

```mermaid
flowchart LR
    P["Pattern P, k errors"] --> C["Cut into k+1 pieces"]
    C --> E["Exact search of the pieces<br/>(scan or index)"]
    T["Text T"] --> E
    E --> W["Candidate windows<br/>around each hit, merged"]
    W --> V["Free-start DP<br/>in each window"]
    V --> O["Occurrences with ≤ k edits"]
```

## Mathematical formulation

**Table.** $C(i, j) = \min_{0 \le s \le j} d\big(P[0..i),\ T[s..j)\big)$, the fewest edits to match the first $i$ letters of $P$ with some substring of $T$ ending at $j$. Then

$$C(0, j) = 0, \qquad C(i, 0) = i,$$

$$C(i, j) = \min\big(C(i-1, j) + 1,\ C(i, j-1) + 1,\ C(i-1, j-1) + [P_{i-1} \neq T_{j-1}]\big),$$

and $j$ is reported when $C(m, j) \le k$. The recurrence is that of the [[Edit Distance]]; only the first row changes. **Why it is correct**: by induction on $i + j$, as for the edit distance, with one extra case: for $i = 0$ the best start is $s = j$ (empty substring), cost 0. The first **column** keeps $C(i, 0) = i$: before any text letter, the $i$ first pattern letters can only be deleted; making it 0 would let the pattern lose its prefix for free.

> [!tip] In plain words
> Matching none of the pattern costs nothing, wherever it is placed in the text: this is what lets a match start anywhere. Matching $i$ letters of the pattern with an empty text costs $i$ edits, one per letter.
>
> Three ways to reach a cell: leave a pattern letter unmatched, leave a text letter unmatched (1 edit each), or put the two letters face to face. The square bracket is 1 when they differ and 0 when they are equal. Keep the cheapest.

**Clusters.** If $T[i..j)$ is an occurrence with $e < k$ edits, then $T[i..j+1)$ and $T[i..j-1)$ are within $e + 1 \le k$: occurrences come in runs of neighbouring ends. Tools report the local minima, or one end per run.

**Pigeonhole filter.** Cut $P$ into $k + 1$ pieces $P = p_0 p_1 \dots p_k$, piece $r$ starting at offset $o_r$. If $d(P, T[i..j)) \le k$, each edit of an optimal alignment touches at most one piece, so some piece $p_r$ occurs exactly in $T$ at a position $q$ with $|q - o_r - i| \le k$ (at most $k$ indels before it shift it) ([[Pigeonhole Principle#Deeper (L2)]]). Since $j - i \le m + k$, the occurrence lies in the window

$$\big[\, q - o_r - k,\ \ q - o_r + m + 2k \,\big).$$

> [!tip] In plain words
> If the exact piece sits at $q$, the whole match starts about $o_r$ letters before it, give or take $k$, and it is at most $k$ letters longer than the pattern. Hence the margins: $k$ on the left, $2k$ on the right.

Running the free-start table on the union of these windows reports exactly the same ends and distances as the full scan: every true occurrence is inside some window, and a window can only overestimate the distance, never invent an occurrence.

**When the filter pays.** In a uniform random text, a piece of length $\ell = \lfloor m/(k+1) \rfloor$ occurs by chance about $n/4^{\ell}$ times on one strand, so the expected number of random candidate windows is about $(k + 1)\, n / 4^{\ell}$. The filter is efficient while $\ell \gtrsim \log_4 n$, that is for an error rate $k/m$ up to about $1/\log_4 n$: about 6 % for a human-sized text ($\log_4 (3.055 \times 10^9) \approx 15.8$),[^nurk] Exercise 5. The number of pieces fixes the guarantee, their frequency in the reference fixes the speed.[^xin]

## Algorithm

```text
DP-SEARCH(T, P, k)                        // one column C[0..m], scanned left to right
  C[i] ← i for i = 0..m                   // column j = 0
  for j = 1 to n:
      diag ← C[0]; C[0] ← 0               // free start
      for i = 1 to m:
          new ← min(C[i] + 1, C[i-1] + 1, diag + [P[i-1] ≠ T[j-1]])
          diag ← C[i]; C[i] ← new
      if C[m] ≤ k: report (j, C[m])

PIGEONHOLE-SEARCH(T, P, k)
  cut P into k+1 pieces (offsets o_r)
  for each exact hit q of piece r:  window [q - o_r - k, q - o_r + m + 2k)
  merge overlapping windows; DP-SEARCH inside each; keep the minimum distance per end
```

## Complexity

| | Time | Space |
|---|---|---|
| Free-start DP over the whole text | $\Theta(mn)$ | $O(m)$ |
| DP with a cut-off at the last row $\le k$ (Exercise 4) | $O(mn)$ worst case, measured 6.6 rows per column for $m = 30$, $k = 3$ on random DNA | $O(m)$ |
| Bit-parallel columns ([[Bit-Parallel String Matching]]) | $O(n \lceil m/w \rceil)$ | $O(\lceil m/w \rceil)$ |
| Pigeonhole filter, then DP in windows | exact search of $k + 1$ pieces, plus $O(m(m + 3k))$ per candidate window | $O(m)$ plus the windows |
| Same, pieces looked up in a k-mer index of $T$ | $k + 1$ lookups plus the verifications | the index, $\Theta(n)$ ([[Inverted Index]]) |

The filter's cost depends on the data: few random hits when pieces are long (low error rate), a full scan when they are short. The survey by Navarro compares the families of algorithms and their complexities.[^navarro]

## Implementation

```python
import random

def dp_search(text, pattern, k):
    """Ends j (exclusive) of the substrings of text within k edits of pattern, with their distance.
    Column C[i] = min over starts of d(pattern[:i], text[start:j]); C[0] = 0: free start."""
    m = len(pattern)
    C = list(range(m + 1))                      # column j = 0: only the empty substring
    hits = []
    for j, c in enumerate(text, 1):
        prev_diag, C[0] = C[0], 0                # row 0 stays 0: an occurrence may start anywhere
        for i in range(1, m + 1):
            cur = min(C[i] + 1,                  # text letter c unmatched (insertion in the text)
                      C[i - 1] + 1,              # pattern letter deleted
                      prev_diag + (pattern[i - 1] != c))
            prev_diag, C[i] = C[i], cur
        if C[m] <= k:
            hits.append((j, C[m]))
    return hits

def full_table(text, pattern):
    """The whole (m+1) x (n+1) table, for display and traceback of start positions."""
    m, n = len(pattern), len(text)
    D = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(1, m + 1):
        D[i][0] = i
        for j in range(1, n + 1):
            D[i][j] = min(D[i - 1][j] + 1, D[i][j - 1] + 1,
                          D[i - 1][j - 1] + (pattern[i - 1] != text[j - 1]))
    return D

def start_of(D, text, pattern, j):
    """Trace back from (m, j) to row 0: the start of one optimal occurrence ending at j."""
    i = len(pattern)
    while i > 0:
        if j > 0 and D[i][j] == D[i - 1][j - 1] + (pattern[i - 1] != text[j - 1]):
            i, j = i - 1, j - 1
        elif D[i][j] == D[i - 1][j] + 1:
            i -= 1
        else:
            j -= 1
    return j

text, pattern, k = "TACGTTAGCTACCGTA", "ACGT", 1          # invented
D = full_table(text, pattern)
print("    " + " ".join(text))
for i, row in enumerate(D):
    print((" " + pattern)[i], " ".join(f"{x}" for x in row))
hits = dp_search(text, pattern, k)
print(hits, [(start_of(D, text, pattern, j), j, d, text[start_of(D, text, pattern, j):j]) for j, d in hits])

def pigeonhole_search(text, pattern, k):
    """Same output as dp_search: exact search of k+1 pieces, then dynamic programming
    on the merged candidate windows only. Returns (hits, cells computed)."""
    m = len(pattern)
    bounds = [round(r * m / (k + 1)) for r in range(k + 2)]          # k+1 pieces
    windows = []
    for o, e in zip(bounds, bounds[1:]):
        piece, p = pattern[o:e], text.find(pattern[o:e])
        while p != -1:                                                  # every exact occurrence
            windows.append((max(0, p - o - k), min(len(text), p - o + m + 2 * k)))
            p = text.find(piece, p + 1)
    windows.sort()
    merged = []
    for a, b in windows:                                                # union of overlapping windows
        if merged and a <= merged[-1][1]:
            merged[-1][1] = max(merged[-1][1], b)
        else:
            merged.append([a, b])
    best, cells = {}, 0
    for a, b in merged:
        cells += m * (b - a)
        for j, d in dp_search(text[a:b], pattern, k):
            best[a + j] = min(d, best.get(a + j, k + 1))
    return sorted(best.items()), cells

def mutate(seq, n_edits, rng):
    seq = list(seq)
    for _ in range(n_edits):
        i, op = rng.randrange(len(seq)), rng.choice("SID")
        if op == "S": seq[i] = rng.choice("ACGT".replace(seq[i], ""))
        elif op == "I": seq.insert(i, rng.choice("ACGT"))
        else: del seq[i]
    return "".join(seq)

rng = random.Random(0)
m, k, n = 30, 3, 200_000
P = "".join(rng.choices("ACGT", k=m))
genome = "".join(rng.choices("ACGT", k=n))                            # simulated
for pos in range(5_000, n, 10_000):                                    # plant 20 approximate copies
    copy = mutate(P, rng.randint(0, k), rng)
    genome = genome[:pos] + copy + genome[pos + len(copy):]
full = dp_search(genome, P, k)
filt, cells = pigeonhole_search(genome, P, k)
print(full == filt, len(full), len({j // 1000 for j, _ in full}), cells, m * n, round(cells / (m * n), 4))
```

```text
    T A C G T T A G C T A C C G T A
  0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
A 1 1 0 1 1 1 1 0 1 1 1 0 1 1 1 1 0
C 2 2 1 0 1 2 2 1 1 1 2 1 0 1 2 2 1
G 3 3 2 1 0 1 2 2 1 2 2 2 1 1 1 2 2
T 4 3 3 2 1 0 1 2 2 2 2 3 2 2 2 1 2
[(4, 1), (5, 0), (6, 1), (15, 1)] [(1, 4, 1, 'ACG'), (1, 5, 0, 'ACGT'), (1, 6, 1, 'ACGTT'), (11, 15, 1, 'CCGT')]
True 94 20 59850 6000000 0.01
```

What the output shows:

- **The filter loses nothing.** On a simulated 200-kb genome with 20 planted copies of a 30-base pattern carrying 0 to 3 random edits, the pigeonhole search returns exactly the 94 (end, distance) pairs of the full scan, grouped in the 20 planted regions, while computing 1 % of the cells (59,850 instead of 6,000,000).
- **Ends come in clusters.** 94 reported ends for 20 occurrences: each occurrence also yields its neighbours one edit away.

## Worked example

> [!example] `ACGT` with at most 1 edit in `TACGTTAGCTACCGTA` (invented)
> 1. **First row** is all 0 (free start), first column is 0, 1, 2, 3, 4 (table printed above, pattern down the rows, text across).
> 2. **One cell.** $C(2, 3)$: `AC` against substrings ending after `TAC`: the diagonal $C(1, 2) + [C \neq C] = 0 + 0 = 0$, the occurrence `AC` at $[1, 3)$.
> 3. **Last row** $\le 1$ at ends 4, 5, 6 and 15.
> 4. **Starts** by traceback: end 5 is `ACGT` at $[1, 5)$ with 0 edits; ends 4 (`ACG`, T deleted) and 6 (`ACGTT`, one extra T) belong to the same cluster; end 15 is `CCGT` at $[11, 15)$, one substitution.
> 5. **Report** one occurrence per cluster: $[1, 5)$ with 0 edits and $[11, 15)$ with 1 edit.
> 6. **With the filter.** $k + 1 = 2$ pieces, `AC` (offset 0) and `GT` (offset 2). `AC` occurs at 1 and 10, `GT` at 3 and 13. Windows $[q - o - 1, q - o + 4 + 2)$: $[0, 7)$, $[9, 16)$, $[0, 7)$, $[10, 16)$, merged into $[0, 7)$ and $[9, 16)$. The DP over these 14 columns finds the same four ends. The occurrence `CCGT` was found through its intact piece `GT`, its other piece `AC` being the one hit by the substitution.

## Limitations

> [!warning] "Allowing mismatches is enough"
> A Hamming search tests windows of length exactly $m$ and misses every occurrence with an insertion or a deletion. On the simulated genome above, a search within 3 mismatches finds only 9 of the 20 planted copies (Exercise 3). Use edits whenever the technology or the biology produces indels.

> [!warning] "The pigeonhole filter is always fast"
> Its guarantee holds at any error rate, its speed does not: with $m = 100$ in a human-sized genome, $k = 4$ gives pieces of 20 and about 0.01 random candidate windows per search, but $k = 9$ gives pieces of 10 and about 29,000 (Exercise 5). High error rates need other seeds ([[Spaced Seed]], [[Minimizer]]) or other strategies.

- **Both strands.** Search $P$ and its [[Reverse Complement]].
- **Unit costs.** Every edit costs 1; scored versions with free ends are [[Semi-Global Alignment]].

## Variants and successors

- **Mismatches only**: the $k$-mismatch problem with [[Hamming Distance]], the "approximate pattern matching" of the replication-origin chapter of Compeau and Pevzner.[^compeau]
- **Scores instead of edits**: [[Semi-Global Alignment]] (free text ends, scored with a [[Substitution Matrix]] and [[Gap Penalty|gap penalties]]).
- **Heuristic seeds without guarantee**: [[Seed and Extend]], [[BLAST]], which trade the exactness of the filter for sensitivity at high divergence.
- **Faster verification**: the cut-off (Exercise 4), bands around the seed's diagonal ([[Edit Distance#Advanced (L3)]]), bit-parallel columns ([[Bit-Parallel String Matching]]).
- **Indexed search**: pieces looked up in an [[Inverted Index]] or an [[FM-Index]], the strategy of seed-based read mappers ([[Read Mapping]]).[^xin]

## Advanced (L3)

- **The cut-off.** $C(i, j) \ge C(i - 1, j - 1)$ in this table, so if rows below $r$ are all $> k$ in column $j - 1$, rows below $r + 1$ are $> k$ in column $j$. Keeping only the rows down to one below the last row $\le k$, and treating the others as "$k + 1$", changes no reported value. On random text most columns stay active only for a few rows: 6.6 of 30 in the measurement of Exercise 4.
- **More pieces, several exact seeds.** Cutting $P$ into $k + s$ pieces guarantees $s$ exact pieces; requiring two seeds per window removes most random candidates, at the price of shorter pieces ([[Pigeonhole Principle#Deeper (L2)]]).
- **Choosing the cuts.** Pieces need not be equal: choosing them to minimize their total frequency in the reference keeps the guarantee and reduces the candidates, the optimization studied by Xin and colleagues for read mappers.[^xin]

## Exercises

> [!question] Exercise 1 (L2)
> Fill the free-start table for $P = $ `GAT` in $T = $ `AGTTCGAT` and list the ends with at most 1 edit, the start of each, and the clusters.

> [!success]- Solution
> ```text
>     A G T T C G A T
>   0 0 0 0 0 0 0 0 0
> G 1 1 0 1 1 1 0 1 1
> A 2 1 1 1 2 2 1 0 1
> T 3 2 2 1 1 2 2 1 0
> ```
> Ends with $C(3, j) \le 1$: $j = 3$ (`GT` at $[1, 3)$, A deleted), $j = 4$ (`GTT` at $[1, 4)$, A → T), $j = 7$ (`GA` at $[5, 7)$, T deleted), $j = 8$ (`GAT` at $[5, 8)$, exact). Two clusters: around $[1, 4)$ with best distance 1, and around $[5, 8)$ with distance 0.

> [!question] Exercise 2 (L2)
> Why is the first row of the table set to 0, but not the first column? What would a table with both set to 0 compute?

> [!success]- Solution
> Row 0 is "no pattern letter used yet, after reading $T[..j)$": the occurrence may begin at $j$, so skipping the text costs nothing. Column 0 is "the first $i$ pattern letters against an empty text": they can only be deleted, $i$ edits. With column 0 also free, the pattern could drop any prefix for free, and $C(m, j)$ would measure how well some **suffix** of $P$ ends at $j$: the pattern is no longer required to be present entirely.

> [!question] Exercise 3 (L2, Python)
> On the simulated genome of the Implementation, search the pattern with at most 3 **mismatches** (Hamming distance, windows of length 30). How many of the 20 planted copies are found? Explain.

> [!success]- Solution
> ```python
> def hamming_search(text, pattern, k):
>     m = len(pattern)
>     return [i for i in range(len(text) - m + 1)
>             if sum(a != b for a, b in zip(text[i:i + m], pattern)) <= k]
> ham = hamming_search(genome, P, k)
> print(len(ham), len({i // 1000 for i in ham}))   # 9 9
> ```
> Only 9 copies: those whose random edits were all substitutions (or that carry no edit). A single insertion or deletion shifts the rest of the copy, so the window of length 30 no longer lines up with the pattern. The edit-distance search finds all 20.

> [!question] Exercise 4 (L3, Python)
> Implement the cut-off: compute each column only down to one row below the last row $\le k$ of the previous column, with every other value treated as $k + 1$. Check that it reports the same hits as `dp_search` on the simulated genome and count the cells computed.

> [!success]- Solution
> ```python
> def cutoff_search(text, pattern, k):
>     """dp_search computing each column only down to one row below the last row <= k.
>     Values above k are capped at k + 1, which changes no decision."""
>     m, BIG = len(pattern), k + 1
>     C = [min(i, BIG) for i in range(m + 1)]
>     last = min(k, m)                                 # last active row of the current column
>     hits, cells = [], 0
>     for j, c in enumerate(text, 1):
>         top = min(m, last + 1)                       # rows below cannot drop to <= k
>         prev_diag, C[0] = 0, 0
>         for i in range(1, top + 1):
>             cur = min(C[i] + 1, C[i - 1] + 1, prev_diag + (pattern[i - 1] != c), BIG)
>             prev_diag, C[i] = C[i], cur
>         if top < m:
>             C[top + 1] = BIG                         # "more than k" for the next column
>         cells += top
>         last = top
>         while last > 0 and C[last] > k:
>             last -= 1
>         if last == m:
>             hits.append((j, C[m]))
>     return hits, cells
>
> hits_c, cells_c = cutoff_search(genome, P, k)
> print(hits_c == full, cells_c, round(cells_c / n, 2), m)   # True 1324033 6.62 30
> ```
> Same hits, 6.62 rows per column instead of 30, a 4.5-fold saving with no filter at all. It works because a random text letter quickly pushes every row beyond the first few above $k$; the saving shrinks when $k$ grows or the text resembles the pattern.

> [!question] Exercise 5 (L3, Python)
> For a read of length $m = 100$ or $150$ and the human genome ($3.055 \times 10^9$ bases, one strand), find the largest $k$ for which the expected number of random candidate windows $(k + 1)\, n / 4^{\lfloor m/(k+1) \rfloor}$ stays at most 1. Express it as an error rate.

> [!success]- Solution
> ```python
> G = 3.055e9
> for m in (100, 150):
>     best = max(k for k in range(m) if (k + 1) * G / 4 ** (m // (k + 1)) <= 1)
>     print(m, best, m // (best + 1), [(k, m // (k + 1), f"{(k + 1) * G / 4 ** (m // (k + 1)):.2g}")
>                                      for k in (best, best + 1, 9, 14)])
> ```
> ```text
> 100 4 20 [(4, 20, '0.014'), (5, 16, '4.3'), (9, 10, '2.9e+04'), (14, 6, '1.1e+07')]
> 150 7 18 [(7, 18, '0.36'), (8, 16, '6.4'), (9, 15, '28'), (14, 10, '4.4e+04')]
> ```
> $k = 4$ for 100 bases and $k = 7$ for 150, error rates of 4 % to 5 %, consistent with the $1/\log_4 n \approx 6$ % rule. Just beyond, the candidates grow by a factor of 4 for every base removed from the pieces: at 10 % errors, tens of thousands of random windows per read must be verified. The pigeonhole filter is the tool for accurate short reads; noisier data need different seeding.

## Mastery checklist

- [ ] 1 Recognized: I can state the problem (all ends within $k$ edits), distinguish it from the $k$-mismatch problem, and explain the clusters of ends.
- [ ] 2 Understood: I can derive the free-start table from the edit-distance table and prove the pigeonhole filter and its window bounds.
- [ ] 3 Practiced: I can implement the one-column search, the traceback of starts, the cut-off and the pigeonhole filter, and test the filter against the full scan.
- [ ] 4 Applied: in [[05-sequence-search]], I search real primers or reads with errors in a genome, on both strands, with seeds from an index and verification by dynamic programming.
- [ ] 5 Explained: I can teach why indels require edits, up to which error rate exact seeds work, and what read mappers and BLAST do beyond it.

## References

[^navarro]: [[Navarro 2001 - A Guided Tour to Approximate String Matching]], *ACM Computing Surveys* 33(1):31-88: survey of string matching allowing errors, online searching, mostly under the edit distance, with the algorithms and their complexities.
[^gusfield]: [[Algorithms on Strings, Trees, and Sequences (Gusfield)]], part on inexact matching, sequence alignment and dynamic programming.
[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "Where in the Genome Does DNA Replication Begin?" (approximate occurrences of a pattern with at most $d$ mismatches; DnaA boxes).
[^xin]: [[Xin 2016 - Optimal Seed Solver]], *Bioinformatics* 32(11):1632-1642: $e + 1$ non-overlapping seeds by the pigeonhole principle, sensitivity set by their number and speed by their frequency, and the optimal choice of seeds.
[^nurk]: [[Nurk 2022 - The Complete Sequence of a Human Genome]], *Science*: 3.055 Gbp T2T-CHM13 assembly.
