---
aliases:
  - MSA
  - Multiple Alignment
  - Alignement multiple
tags:
  - type/concept
  - domain/bioinformatics
  - domain/computer-science
  - domain/biology
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Sequence Alignment]]"
  - "[[Sequence Homology]]"
  - "[[Needleman-Wunsch Algorithm]]"
  - "[[Substitution Matrix]]"
  - "[[Gap Penalty]]"
  - "[[Dynamic Programming]]"
  - "[[Big O Notation]]"
related:
  - "[[Progressive Alignment]]"
  - "[[Position Weight Matrix]]"
  - "[[Sequence Logo]]"
  - "[[Shannon Entropy]]"
  - "[[Profile Hidden Markov Model]]"
  - "[[Protein Family]]"
  - "[[Phylogenetic Tree]]"
  - "[[NP-Completeness]]"
  - "[[Motif Finding]]"
projects:
  - "[[04-alignment-engine]]"
  - "[[08-phylogenetic-engine]]"
sources:
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[Algorithms on Strings, Trees, and Sequences (Gusfield)]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Wang 1994 - On the Complexity of Multiple Sequence Alignment]]"
  - "[[Henikoff 1992 - Amino Acid Substitution Matrices from Protein Blocks]]"
  - "[[Feng 1987 - Progressive Sequence Alignment as a Prerequisite to Correct Phylogenetic Trees]]"
  - "[[Jumper 2021 - Highly Accurate Protein Structure Prediction with AlphaFold]]"
---

# Multiple Sequence Alignment

> [!abstract]
> A multiple sequence alignment stacks three or more homologous sequences so that each column gathers residues descended from one ancestral position; its conserved columns point to what evolution could not change, but finding the best alignment exactly is intractable, so every practical aligner is a heuristic.

## Definition

A **multiple sequence alignment (MSA)** of $N \ge 3$ sequences is a matrix of $N$ rows in which gap symbols are inserted so that all rows have the same length; in a biologically correct MSA, the residues in one column are homologous, descended from the same residue of a common ancestor, or play equivalent structural roles.[^durbin6] It generalizes pairwise [[Sequence Alignment]] and is scored, in the most common formulation, by summing pairwise scores over all pairs of rows (the **sum-of-pairs** score).[^durbin6][^gusfield]

## Why it matters

- **Function from conservation.** Residues kept identical across a diverse family are those under constraint; an MSA makes them visible column by column ([[Sequence Logo]], [[Shannon Entropy]]).[^durbin6]
- **Family models.** Profiles, [[Position Weight Matrix|position-specific matrices]] and [[Profile Hidden Markov Model|profile HMMs]] are estimated from the columns of an MSA, and they detect remote members of a [[Protein Family]] that pairwise search misses.[^durbin5]
- **Phylogeny.** Tree building compares sequences site by site, so the MSA is its input; Feng and Doolittle's progressive method was proposed as a prerequisite to correct trees ([[Phylogenetic Tree]], [[08-phylogenetic-engine]]).[^feng]
- **Scoring matrices.** BLOSUM matrices were counted in about 2,000 ungapped blocks of aligned segments, that is, in multiple alignments ([[Substitution Matrix]]).[^henikoff]
- **Structure prediction.** AlphaFold 2 takes multiple sequence alignments of the query's homologs as input ([[Protein Structure Prediction]]).[^jumper]

## Core (L2)

### Reading an MSA

```text
seq1  MKV-CGHLAE
seq2  MRVQCGHLSE
seq3  MKI-CGHMAD
seq4  LKVKCGHLAE
seq5  MKV-CAHLTE
seq6  MRL-CGHIAE
      :   *:*  :
```

(Invented protein family; `*` marks an invariant column, `:` a column at least 80 % identical, our own convention.) Each **column** is a hypothesis of homology; each **gap** is a hypothesis of an insertion or deletion ([[Indel]]). Columns 5 and 7 are invariant, column 4 is mostly gaps (an insertion in two sequences), column 3 mixes V, I and L. Reading conservation needs **diversity**: six nearly identical sequences would make every column look invariant.

### Measuring conservation

For column $c$, let $p_{c,x}$ be the frequency of residue $x$ among its non-gap entries.

- **Identity**: $\max_x p_{c,x}$, the share of the commonest residue.
- **Entropy**: $H_c = -\sum_x p_{c,x} \log_2 p_{c,x}$ bits, 0 for an invariant column ([[Shannon Entropy]]); a logo draws $\log_2 K - H_c$ ([[Sequence Logo]]).
- **Gap fraction**: share of rows with a gap; gap-rich columns are often excluded from conservation statistics.

### Scoring an alignment: sum of pairs

With a pair score $s$ (a [[Substitution Matrix]] entry for two residues, a [[Gap Penalty|gap cost]] for a residue against a gap, and $s(-,-) = 0$), the sum-of-pairs score adds $s$ over every column and every pair of rows.[^durbin6][^gusfield] An optimal MSA maximizes it.

### Why exact MSA is intractable

Pairwise alignment fills a 2D table with 3 moves per cell ([[Needleman-Wunsch Algorithm]]). For $N$ sequences, the same dynamic programming fills an $N$-dimensional table: one cell per tuple of prefix lengths, and from each cell $2^N - 1$ possible last columns (every non-empty subset of sequences contributes a residue, the others a gap). For $N$ sequences of length $L$ this is $O(2^N L^N)$ time and $O(L^N)$ memory, exponential in $N$.[^durbin6][^compeau]

| $N$ | cells ($L = 100$) | moves per cell |
|---:|---:|---:|
| 2 | $1.0 \times 10^4$ | 3 |
| 3 | $1.0 \times 10^6$ | 7 |
| 5 | $1.1 \times 10^{10}$ | 31 |
| 10 | $1.1 \times 10^{20}$ | 1,023 |

This is not only a weakness of dynamic programming: multiple alignment under the sum-of-pairs score is **NP-complete** ([[NP-Completeness]]), so no polynomial algorithm is expected.[^wang] Practical aligners therefore build an MSA from pairwise steps along a guide tree ([[Progressive Alignment]]) and may refine it.[^feng][^durbin6]

```mermaid
flowchart LR
    S["homologous sequences"] --> MSA["multiple sequence<br/>alignment"]
    MSA --> CONS["conserved columns<br/>(logo, entropy)"]
    MSA --> PROF["profiles: PWM,<br/>profile HMM"]
    MSA --> TREE["phylogenetic tree"]
    PROF --> SEARCH["remote homolog search"]
```

## Advanced (L3)

- **Exact alignment of a few sequences.** Bounds on how far an optimal path can stray from the pairwise optima (the Carrillo-Lipman bound, used by the MSA program) prune most of the $N$-dimensional table, which makes exact sum-of-pairs alignment feasible for a handful of short sequences.[^durbin6]
- **Approximation.** When the pair costs form a metric, the **center star** method (align every sequence to the one that minimizes the summed distance to the others, then merge with "once a gap, always a gap") gives an alignment whose sum-of-pairs cost is less than twice the optimum.[^gusfield]
- **The sum of pairs is not an evolutionary model.** In a column of $N - 1$ identical residues and one different one, a single substitution on the tree is charged $N - 1$ times, and closely related sequences that are over-represented dominate the score; weighting schemes and probabilistic scores (profile HMMs) address this.[^durbin6] Exercise 5 quantifies the over-counting.
- **Tree alignment.** Scoring an alignment along a phylogeny (minimizing the substitutions on the tree's edges) is closer to evolution, but it is MAX SNP-hard: no polynomial-time approximation scheme exists unless P = NP.[^wang]
- **Alignment uncertainty.** Different scoring schemes and heuristics give different MSAs of the same sequences, so downstream results (trees, conservation, selection tests) inherit alignment error; probabilistic alignment, starting with profile HMM training, gives a model in which alternative alignments have probabilities.[^durbin6]

## Frontier (M1)

MSAs became inputs of learned models: AlphaFold 2 builds multiple sequence alignments of a query's homologs and processes them, together with templates, in its Evoformer blocks to predict structure.[^jumper] The MSA is then part of a model's input, not only a tool for comparative analysis ([[AlphaFold]]).

## Mathematical representation

Let $\Sigma$ be the alphabet, $-$ the gap symbol and $s_1, \dots, s_N$ the sequences, of lengths $L_1, \dots, L_N$. An MSA is a matrix $A \in (\Sigma \cup \{-\})^{N \times \ell}$ such that deleting the gaps of row $i$ gives $s_i$ and no column is all gaps; $\max_i L_i \le \ell \le \sum_i L_i$.

**Sum of pairs.** With $s(-, -) = 0$,

$$\mathrm{SP}(A) = \sum_{c=1}^{\ell} \sum_{1 \le i < j \le N} s(A_{i,c}, A_{j,c}).$$

> [!tip] In plain words
> In each column, score every pair of rows; then add up over all the pairs and all the columns. With 3 sequences there are 3 pairs per column, with 10 there are 45. A gap facing a gap counts 0.

**Exact recurrence.** For a vector of prefix lengths $\mathbf{i} = (i_1, \dots, i_N)$ and a non-zero $\mathbf{b} \in \{0,1\}^N$, let $\mathrm{col}(\mathbf{i}, \mathbf{b})$ be the column whose row $k$ is $s_k[i_k]$ if $b_k = 1$ and $-$ otherwise. Then

$$F(\mathbf{i}) = \max_{\mathbf{b} \ne \mathbf{0},\ \mathbf{b} \le \mathbf{i}} \Big[ F(\mathbf{i} - \mathbf{b}) + \sum_{k < l} s\big(\mathrm{col}(\mathbf{i}, \mathbf{b})_k, \mathrm{col}(\mathbf{i}, \mathbf{b})_l\big) \Big], \qquad F(\mathbf{0}) = 0,$$

and $\mathrm{SP}^* = F(L_1, \dots, L_N)$. There are $\prod_k (L_k + 1)$ cells, $2^N - 1$ moves per cell and $\binom{N}{2}$ pair scores per move.

> [!tip] In plain words
> $\mathbf{b}$ says, for each sequence, whether the last column takes a letter (1) or a gap (0). Try every such column except the one with gaps only, add its score to the best alignment of what comes before, and keep the best total.

**Column entropy.** $H_c = -\sum_{x \in \Sigma} p_{c,x} \log_2 p_{c,x}$, with $p_{c,x}$ the frequency of $x$ among the non-gap entries of column $c$.

## Computational representation

An MSA is stored as rows of equal length with `-` for gaps (aligned FASTA). The code computes column conservation and the sum-of-pairs score of the invented protein MSA (identity scoring for simplicity; a real analysis uses BLOSUM62), then the exact SP-optimal alignment of three short DNA sequences by 3D dynamic programming.

```python
import itertools
import math
from collections import Counter

MSA = {                      # invented protein alignment, '-' = gap
    "seq1": "MKV-CGHLAE",
    "seq2": "MRVQCGHLSE",
    "seq3": "MKI-CGHMAD",
    "seq4": "LKVKCGHLAE",
    "seq5": "MKV-CAHLTE",
    "seq6": "MRL-CGHIAE",
}

def column_profile(column: str) -> dict:
    """Identity (share of the commonest residue among non-gaps), entropy in bits, gap share."""
    residues = [c for c in column if c != "-"]
    counts = Counter(residues)
    n = len(residues)
    entropy = -sum(c / n * math.log2(c / n) for c in counts.values())
    return {"top": counts.most_common(1)[0][0], "identity": counts.most_common(1)[0][1] / n,
            "entropy": entropy + 0.0, "gaps": column.count("-") / len(column)}

def conservation_line(msa: dict) -> str:
    """'*' invariant column, ':' >= 80 % identity without gaps, ' ' otherwise (our own convention)."""
    marks = []
    for column in zip(*msa.values()):
        p = column_profile("".join(column))
        marks.append("*" if p["identity"] == 1 and p["gaps"] == 0 else
                     ":" if p["identity"] >= 0.8 and p["gaps"] == 0 else " ")
    return "".join(marks)

def sp_score(rows, match=1, mismatch=-1, gap=-2) -> int:
    """Sum-of-pairs score: every pair of rows, every column; gap against gap scores 0."""
    def s(a, b):
        if a == b == "-":
            return 0
        if "-" in (a, b):
            return gap
        return match if a == b else mismatch
    return sum(s(col[i], col[j]) for col in zip(*rows)
               for i, j in itertools.combinations(range(len(rows)), 2))

for name, row in MSA.items():
    print(f"{name}  {row}")
print(f"      {conservation_line(MSA)}")
for i, column in enumerate(zip(*MSA.values()), start=1):
    p = column_profile("".join(column))
    print(i, p["top"], f"identity={p['identity']:.2f}", f"H={p['entropy']:.2f}", f"gaps={p['gaps']:.2f}")
print("SP score (identity scoring):", sp_score(list(MSA.values())))

def align3(a: str, b: str, c: str, score=sp_score):
    """Exact SP-optimal alignment of three sequences: 3D dynamic programming, 7 moves per cell."""
    seqs = (a, b, c)
    moves = [m for m in itertools.product((0, 1), repeat=3) if any(m)]
    F, back = {(0, 0, 0): 0}, {}
    for cell in itertools.product(range(len(a) + 1), range(len(b) + 1), range(len(c) + 1)):
        if cell == (0, 0, 0):
            continue
        best = None
        for m in moves:
            prev = tuple(x - dx for x, dx in zip(cell, m))
            if min(prev) < 0:
                continue
            column = [seqs[s][prev[s]] if m[s] else "-" for s in range(3)]
            value = F[prev] + score(column)
            if best is None or value > best[0]:
                best = (value, m)
        F[cell], back[cell] = best
    cell, columns = (len(a), len(b), len(c)), []
    while cell != (0, 0, 0):
        m = back[cell]
        cell = tuple(x - dx for x, dx in zip(cell, m))
        columns.append([seqs[s][cell[s]] if m[s] else "-" for s in range(3)])
    rows = ["".join(col[s] for col in reversed(columns)) for s in range(3)]
    return F[(len(a), len(b), len(c))], rows

best, rows = align3("GGCCATTT", "GCCAGATT", "TGTCAATT")     # invented DNA sequences
print("exact SP score:", best)
print("\n".join(rows))

print("N  cells (L=100)   moves/cell  pair scores per cell")
for n in (2, 3, 4, 5, 10, 20):
    print(n, f"{101 ** n:.2e}", 2 ** n - 1, n * (n - 1) // 2)
```

Output:

```text
seq1  MKV-CGHLAE
seq2  MRVQCGHLSE
seq3  MKI-CGHMAD
seq4  LKVKCGHLAE
seq5  MKV-CAHLTE
seq6  MRL-CGHIAE
      :   *:*  :
1 M identity=0.83 H=0.65 gaps=0.00
2 K identity=0.67 H=0.92 gaps=0.00
3 V identity=0.67 H=1.25 gaps=0.00
4 Q identity=0.50 H=1.00 gaps=0.67
5 C identity=1.00 H=0.00 gaps=0.00
6 G identity=0.83 H=0.65 gaps=0.00
7 H identity=1.00 H=0.00 gaps=0.00
8 L identity=0.67 H=1.25 gaps=0.00
9 A identity=0.67 H=1.25 gaps=0.00
10 E identity=0.83 H=0.65 gaps=0.00
SP score (identity scoring): 18
exact SP score: 4
GGCCA-TTT
-GCCAGATT
TGTCA-ATT
N  cells (L=100)   moves/cell  pair scores per cell
2 1.02e+04 3 1
3 1.03e+06 7 3
4 1.04e+08 15 6
5 1.05e+10 31 10
10 1.10e+20 1023 45
20 1.22e+40 1048575 190
```

The `align3` cost is already $7 \times 3$ pair scores per cell for $N = 3$; the same code for 10 sequences of length 100 would need $10^{20}$ cells.

## Worked example

> [!example] Reading the invented family
> 1. **Invariant columns.** Columns 5 (C) and 7 (H) have identity 1 and entropy 0: across six diverged sequences no substitution was kept there. In a real family such positions are the first candidates for catalytic or structural residues, to be tested experimentally.
> 2. **Conservative columns.** Column 3 (V, I, L) has entropy 1.25 bits but only hydrophobic residues: entropy over 20 letters ignores chemistry, which is why conservation scores often group similar amino acids or use a [[Substitution Matrix]].
> 3. **Indel column.** Column 4 is two-thirds gaps: two sequences carry an insertion. Its "identity" of 0.50 is computed on two residues only and should not be read as conservation.
> 4. **Score.** With match $+1$, mismatch $-1$, gap $-2$ the sum of pairs is 18. Column 4 contributes $-17$ (one Q-K mismatch and eight residue-gap pairs); putting Q and K in two separate columns would cost $-10 - 10 = -20$ and lower the total to 15. Where gaps go is decided by the scoring scheme.
> 5. **Exactness.** For three short DNA sequences, `align3` finds the optimum (SP = 4) by visiting $9 \times 9 \times 9 = 729$ cells. The same guarantee for a real family of 50 proteins is out of reach, so aligners trade it for speed ([[Progressive Alignment]]).

## Common misconceptions

> [!warning] "An MSA is several pairwise alignments put together"
> Pairwise optimal alignments need not be consistent with each other: the three pairwise optima of three sequences can place gaps in incompatible ways, and the optimal MSA may induce a suboptimal alignment for some pairs (Exercise 4). Combining them is the problem itself.

> [!warning] "The optimal MSA is the true alignment"
> Optimal means optimal for a scoring scheme. The sum of pairs is not an evolutionary model, and a different matrix or gap cost moves gaps and columns. Treat an MSA as an estimate with uncertainty, especially in gap-rich regions.

> [!warning] "A conserved column is functionally important"
> Only if the sequences are diverse enough for substitutions to have had a chance. Ten near-identical sequences make every column invariant; conservation is informative when measured over long evolutionary distances.

> [!warning] "Gaps are alignment noise"
> Gaps encode hypotheses about insertions and deletions. Their placement is the least reliable part of an MSA, but removing gap-rich columns also removes information; decide explicitly what to do with them.

## Exercises

> [!question] Exercise 1 (L2)
> Exact dynamic programming is used for $N = 4$ sequences of length 50. How many cells and how many candidate moves per cell are there? At $10^9$ cell-moves per second, how long does it take? And for $N = 8$?

> [!success]- Solution
> $N = 4$: $51^4 = 6.8 \times 10^6$ cells, $2^4 - 1 = 15$ moves: about $10^8$ cell-moves, 0.1 s. $N = 8$: $51^8 = 4.6 \times 10^{13}$ cells, 255 moves: $1.2 \times 10^{16}$ cell-moves, about 135 days. Doubling $N$ squares the number of cells: the exponent, not the constant, is the obstacle.

> [!question] Exercise 2 (L2)
> Score by hand, with match $+1$, mismatch $-1$, gap $-2$ and gap-gap 0, the alignment
> ```text
> AC-G
> ACTG
> A--G
> ```

> [!success]- Solution
> Column 1 (A, A, A): 3 pairs $\times (+1) = 3$. Column 2 (C, C, −): $+1 - 2 - 2 = -3$. Column 3 (−, T, −): $-2 + 0 - 2 = -4$ (the two gaps score 0 together). Column 4 (G, G, G): $+3$. Total $3 - 3 - 4 + 3 = -1$.

> [!question] Exercise 3 (L2)
> A DNA column has counts A 6, C 0, G 2, T 2 (no gaps). Compute its identity, entropy and information content $2 - H$. Compare with a column A 5, G 5.

> [!success]- Solution
> First column: identity 0.6; $H = -(0.6 \log_2 0.6 + 2 \times 0.2 \log_2 0.2) = 0.442 + 0.929 = 1.371$ bits; information 0.63 bits. Second: identity 0.5, $H = 1$ bit, information 1 bit. The second column is less "identical" but more informative: it restricts the position to two bases ([[Shannon Entropy]]).

> [!question] Exercise 4 (L3, Python)
> With `align3` and `sp_score` from the code above, align `CACACGTA`, `CTTACGT`, `ACTACGTA` exactly. For each pair of sequences, compare the score of the pairwise alignment induced by the MSA (drop gap-gap columns) with the optimal pairwise score.

> [!success]- Solution
> ```python
> def nw_score(a, b, match=1, mismatch=-1, gap=-2):
>     prev = [j * gap for j in range(len(b) + 1)]
>     for i in range(1, len(a) + 1):
>         cur = [i * gap]
>         for j in range(1, len(b) + 1):
>             cur.append(max(prev[j - 1] + (match if a[i - 1] == b[j - 1] else mismatch),
>                            prev[j] + gap, cur[j - 1] + gap))
>         prev = cur
>     return prev[-1]
>
> seqs = ["CACACGTA", "CTTACGT", "ACTACGTA"]
> best, rows = align3(*seqs)
> print(best, rows)
> for i, j in itertools.combinations(range(3), 2):
>     pair = [rows[i], rows[j]]
>     keep = [k for k in range(len(pair[0])) if pair[0][k] != "-" or pair[1][k] != "-"]
>     induced = ["".join(r[k] for k in keep) for r in pair]
>     print((i, j), "induced", sp_score(induced), "optimal", nw_score(seqs[i], seqs[j]))
> # 4 ['CACACGTA', 'CTTACGT-', 'ACTACGTA']
> # (0, 1) induced 1 optimal 1
> # (0, 2) induced 2 optimal 3
> # (1, 2) induced 1 optimal 1
> ```
> The optimal MSA is ungapped, but the optimal pairwise alignment of sequences 0 and 2 (score 3) uses two gaps. The best MSA sacrifices one pair to fit the third sequence. A method that first fixes the best pairwise alignment of 0 and 2 can no longer reach the optimum: this is the failure mode of [[Progressive Alignment]].

> [!question] Exercise 5 (L3)
> A column holds $N - 1$ copies of L and one I. With match $+1$ and mismatch $-1$, give its sum-of-pairs score and the score of an invariant column, as functions of $N$. What fraction of the invariant score does the single substitution remove for $N = 4$ and $N = 100$? On a star tree, how many substitutions explain the column?

> [!success]- Solution
> Invariant: $\binom{N}{2}$. With one I: $\binom{N-1}{2} - (N - 1)$. The loss is $\binom{N}{2} - \binom{N-1}{2} + (N - 1) = 2(N - 1)$, a fraction $2(N-1)/\binom{N}{2} = 4/N$: 100 % for $N = 4$ (the column scores 0), 4 % for $N = 100$. One substitution explains the column on any tree, yet the sum of pairs charges it $N - 1$ mismatches, and its relative weight shrinks as $N$ grows: the score does not count evolutionary events.[^durbin6]

> [!question] Exercise 6 (M1)
> Show that the decision version of SP alignment ("is there an MSA with $\mathrm{SP} \ge k$?") is in NP, and explain what the NP-completeness result of Wang and Jiang implies for an aligner that must handle thousands of sequences.

> [!success]- Solution
> A certificate is an MSA: its size is at most $N \sum_i L_i$ symbols, and checking that deleting gaps gives each $s_i$ and computing SP takes $O(N^2 \ell)$ time, polynomial in the input. NP-hardness (by reduction from shortest common supersequence)[^wang] means that, unless P = NP, no algorithm finds the optimum in time polynomial in both $N$ and $L$. A large-scale aligner must accept non-optimal answers: polynomial heuristics (guide trees, progressive merging, refinement) evaluated on benchmarks rather than by optimality proofs.

## Mastery checklist

- [ ] 1 Recognized: I can define an MSA, its columns and gaps, and the sum-of-pairs score.
- [ ] 2 Understood: I can explain why the $N$-dimensional dynamic programming costs $O(2^N L^N)$ and what NP-completeness adds to that argument.
- [ ] 3 Practiced: I can compute column entropies and SP scores, and run exact 3-sequence alignment in Python.
- [ ] 4 Applied: I aligned a real protein family with a standard aligner and identified its invariant and conservative columns, checking diversity first.
- [ ] 5 Explained: I can teach the limits of the sum of pairs (over-counting, weighting), tree alignment, and why alignments carry uncertainty into trees and profiles.

## References

[^durbin6]: [[Biological Sequence Analysis (Durbin)]], ch. 6 "Multiple sequence alignment methods" (meaning of an MSA, sum-of-pairs scoring and its problems, multidimensional dynamic programming and the MSA program, progressive methods, alignment by profile HMM training).
[^durbin5]: [[Biological Sequence Analysis (Durbin)]], ch. 5 "Profile HMMs for sequence families".
[^gusfield]: [[Algorithms on Strings, Trees, and Sequences (Gusfield)]], part on multiple string comparison (sum-of-pairs objective, center star approximation).
[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "How Do We Compare Biological Sequences?" (multiple alignment as a path in a multidimensional alignment graph).
[^wang]: [[Wang 1994 - On the Complexity of Multiple Sequence Alignment]], *Journal of Computational Biology* 1(4):337-348.
[^henikoff]: [[Henikoff 1992 - Amino Acid Substitution Matrices from Protein Blocks]], *PNAS* 89(22):10915-10919.
[^feng]: [[Feng 1987 - Progressive Sequence Alignment as a Prerequisite to Correct Phylogenetic Trees]], *Journal of Molecular Evolution* 25(4):351-360.
[^jumper]: [[Jumper 2021 - Highly Accurate Protein Structure Prediction with AlphaFold]], *Nature* 596:583-589.
