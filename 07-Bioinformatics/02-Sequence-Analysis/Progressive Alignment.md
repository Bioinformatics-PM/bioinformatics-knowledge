---
aliases:
  - Progressive Multiple Alignment
  - Feng-Doolittle Algorithm
  - Guide Tree Alignment
  - Alignement progressif
tags:
  - type/algorithm
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Multiple Sequence Alignment]]"
  - "[[Needleman-Wunsch Algorithm]]"
  - "[[Gap Penalty]]"
  - "[[Substitution Matrix]]"
  - "[[Hierarchical Clustering]]"
  - "[[Greedy Algorithm]]"
related:
  - "[[UPGMA]]"
  - "[[Neighbor Joining]]"
  - "[[Distance Matrix]]"
  - "[[Phylogenetic Tree]]"
  - "[[K-mer]]"
  - "[[Profile Hidden Markov Model]]"
  - "[[Position Weight Matrix]]"
projects:
  - "[[04-alignment-engine]]"
sources:
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[Feng 1987 - Progressive Sequence Alignment as a Prerequisite to Correct Phylogenetic Trees]]"
  - "[[Thompson 1994 - CLUSTAL W - Improving the Sensitivity of Progressive Multiple Sequence Alignment]]"
  - "[[Edgar 2004 - MUSCLE - Multiple Sequence Alignment with High Accuracy and High Throughput]]"
  - "[[Katoh 2002 - MAFFT - A Novel Method for Rapid Multiple Sequence Alignment Based on Fast Fourier Transform]]"
  - "[[Wang 1994 - On the Complexity of Multiple Sequence Alignment]]"
---

# Progressive Alignment

> [!abstract]
> Progressive alignment builds a multiple alignment greedily: estimate distances between all pairs, cluster them into a guide tree, then align sequences and groups two at a time from the leaves to the root, never revisiting an earlier decision.

## Problem

- **Input**: $N$ sequences $s_1, \dots, s_N$, a pair score (substitution matrix and [[Gap Penalty|gap costs]]).
- **Output**: a [[Multiple Sequence Alignment]] with a high, but not guaranteed optimal, sum-of-pairs score.
- **Biological use**: aligning protein or gene families of tens to many thousands of sequences, for which exact alignment is intractable;[^wang] the ClustalW, MUSCLE and MAFFT families of programs are built on it.[^thompson][^edgar][^katoh]

## Intuition

The most similar sequences are the easiest to align correctly, so align them first and let their alignment guide the harder ones. Feng and Doolittle turned this into a procedure: compute pairwise distances, build a tree from them, and merge sequences and groups along the tree, starting with the closest pair.[^feng][^durbin] Each merge is an ordinary pairwise [[Needleman-Wunsch Algorithm|global alignment]] in which one or both "sequences" are already alignments (profiles). The price of this greed: a gap placed in an early merge is kept forever, "once a gap, always a gap".[^durbin]

```mermaid
flowchart LR
    A["N sequences"] --> B["pairwise distances<br/>(alignment or k-mer based)"]
    B --> C["guide tree<br/>(UPGMA or neighbor joining)"]
    C --> D["merge along the tree:<br/>sequence-sequence,<br/>sequence-profile,<br/>profile-profile"]
    D --> E["multiple alignment"]
    E -.->|"optional"| F["iterative refinement"]
    F -.-> E
```

## Mathematical formulation

**Distances.** For each pair, align $s_i$ and $s_j$ and take, for example, the p-distance $d_{ij} = 1 - (\text{identical columns}) / (\text{gap-free columns})$.

**Guide tree.** Cluster $D = (d_{ij})$ hierarchically. With average linkage ([[UPGMA]]), when clusters $A$ and $B$ merge, the distance to any other cluster $C$ becomes $d(A \cup B, C) = \frac{|A|\, d(A, C) + |B|\, d(B, C)}{|A| + |B|}$ ([[Hierarchical Clustering]]). ClustalW uses [[Neighbor Joining]] instead.[^durbin]

**Profile-profile alignment.** Let $P$ ($p$ rows) and $Q$ ($q$ rows) be alignments with columns $P_1 \dots P_n$ and $Q_1 \dots Q_m$, and $g_P$, $g_Q$ all-gap columns of heights $p$ and $q$. The score of placing column $x$ of $P$ against column $y$ of $Q$ is the sum of the cross pairs,

$$\sigma(x, y) = \sum_{u \in x} \sum_{v \in y} s(u, v), \qquad s(-, -) = 0,$$

and the Needleman-Wunsch recurrence runs on columns:

$$F(i, j) = \max \begin{cases} F(i-1, j-1) + \sigma(P_i, Q_j) \\ F(i-1, j) + \sigma(P_i, g_Q) \\ F(i, j-1) + \sigma(g_P, Q_j) \end{cases}$$

> [!tip] In plain words
> Every letter of column $x$ meets every letter of column $y$, and all their scores are added up. With 2 rows on one side and 3 on the other, that makes 6 scores. A gap facing a gap counts 0.
>
> The same three choices as for two sequences, but the units are whole columns: put two columns face to face, or put a column of one alignment opposite a column made only of gaps. Keep the best total.

Because inserting all-gap columns into $P$ or $Q$ leaves their internal pairs unchanged (gap against gap scores 0), $\mathrm{SP}(P \oplus Q) = \mathrm{SP}(P) + \mathrm{SP}(Q) + F(n, m)$: each merge is optimal **given** $P$ and $Q$ frozen, which is exactly the greedy step.

## Algorithm

```text
PROGRESSIVE-ALIGN(s_1..s_N):
  for each pair (i, j): d[i][j] <- distance(s_i, s_j)          # pairwise alignments
  T <- GUIDE-TREE(d)                                            # UPGMA or neighbor joining
  return MERGE(root(T))

MERGE(node):
  if node is a leaf i: return [s_i]                             # a one-row profile
  P <- MERGE(left(node)); Q <- MERGE(right(node))
  align P and Q by column-wise Needleman-Wunsch with score sigma
  insert gap columns into all rows of P (or Q) where the path moves up (or left)
  return the merged rows                                        # earlier gaps are never removed
```

## Complexity

For $N$ sequences of length about $L$ and alphabet $\Sigma$:

| | Time | Space |
|---|---|---|
| Pairwise distances by alignment | $O(N^2 L^2)$ | $O(L^2)$ per pair, $O(N^2)$ for $D$ |
| Guide tree (naive UPGMA, as below) | $O(N^3)$ | $O(N^2)$ |
| Merges with explicit cross pairs | $O(N^2 L^2)$ in total (Exercise 5) | $O(L^2 + NL)$ |
| Merges with column counts (profiles) | $O(N L^2 \lvert\Sigma\rvert^2)$ | $O(L^2 + NL)$ |
| Exact sum-of-pairs alignment, for comparison | $O(2^N L^N)$ | $O(L^N)$ |

The quadratic number of pairwise alignments dominates for large $N$, which is why MUSCLE replaces them in its first stage by distances estimated from $k$-mer counts.[^edgar]

## Implementation

```python
import itertools

MATCH, MISMATCH, GAP = 1, -1, -2        # toy DNA scores, linear gaps; gap against gap = 0


def s(a: str, b: str) -> int:
    if a == b == "-":
        return 0
    if "-" in (a, b):
        return GAP
    return MATCH if a == b else MISMATCH


def sp_score(rows: list[str]) -> int:
    return sum(s(col[i], col[j]) for col in zip(*rows)
               for i, j in itertools.combinations(range(len(rows)), 2))


def align_profiles(P: list[str], Q: list[str]) -> list[str]:
    """Needleman-Wunsch on columns: a column pair scores the sum of its cross pairs."""
    Pc, Qc = list(zip(*P)), list(zip(*Q))
    gp, gq = ("-",) * len(P), ("-",) * len(Q)
    cross = lambda x, y: sum(s(u, v) for u in x for v in y)
    n, m = len(Pc), len(Qc)
    F = [[0] * (m + 1) for _ in range(n + 1)]
    T = [[""] * (m + 1) for _ in range(n + 1)]
    for i in range(1, n + 1):
        F[i][0], T[i][0] = F[i - 1][0] + cross(Pc[i - 1], gq), "U"
    for j in range(1, m + 1):
        F[0][j], T[0][j] = F[0][j - 1] + cross(gp, Qc[j - 1]), "L"
    for i in range(1, n + 1):
        for j in range(1, m + 1):
            options = [(F[i - 1][j - 1] + cross(Pc[i - 1], Qc[j - 1]), "D"),
                       (F[i - 1][j] + cross(Pc[i - 1], gq), "U"),
                       (F[i][j - 1] + cross(gp, Qc[j - 1]), "L")]
            F[i][j], T[i][j] = max(options, key=lambda o: o[0])   # first best wins: D, then U, then L
    i, j, cols = n, m, []
    while i or j:                                  # traceback
        move = T[i][j]
        if move == "D":
            cols.append(Pc[i - 1] + Qc[j - 1]); i, j = i - 1, j - 1
        elif move == "U":
            cols.append(Pc[i - 1] + gq); i -= 1
        else:
            cols.append(gp + Qc[j - 1]); j -= 1
    return ["".join(c[r] for c in reversed(cols)) for r in range(len(P) + len(Q))]


def p_distance(a: str, b: str) -> float:
    """1 - identity over the gap-free columns of an optimal pairwise alignment."""
    x, y = align_profiles([a], [b])
    pairs = [(u, v) for u, v in zip(x, y) if "-" not in (u, v)]
    return 1 - sum(u == v for u, v in pairs) / len(pairs)


def upgma_guide_tree(seqs: list[str]):
    """Average-linkage tree as nested tuples of sequence indices, plus the merge order."""
    size = {i: 1 for i in range(len(seqs))}
    tree = {i: i for i in range(len(seqs))}
    D = {frozenset((i, j)): p_distance(seqs[i], seqs[j])
         for i, j in itertools.combinations(range(len(seqs)), 2)}
    merges, new = [], len(seqs)
    while len(tree) > 1:
        p, q = min(itertools.combinations(sorted(tree), 2), key=lambda pq: D[frozenset(pq)])
        for r in tree:
            if r not in (p, q):
                D[frozenset((r, new))] = (size[p] * D[frozenset((p, r))] +
                                          size[q] * D[frozenset((q, r))]) / (size[p] + size[q])
        merges.append((tree[p], tree[q], round(D[frozenset((p, q))], 3)))
        tree[new], size[new] = (tree.pop(p), tree.pop(q)), size.pop(p) + size.pop(q)
        new += 1
    return tree[new - 1], merges


def progressive_alignment(seqs: list[str]) -> list[str]:
    root, _ = upgma_guide_tree(seqs)

    def build(node):
        if isinstance(node, int):
            return [node], [seqs[node]]
        left_ids, left = build(node[0])
        right_ids, right = build(node[1])
        return left_ids + right_ids, align_profiles(left, right)

    ids, rows = build(root)
    return [row for _, row in sorted(zip(ids, rows))]   # back to input order


seqs = ["CACACGTA", "CTTACGT", "ACTACGTA"]                # invented sequences
root, merges = upgma_guide_tree(seqs)
print("guide tree:", root, "merges:", merges)
msa = progressive_alignment(seqs)
print("\n".join(msa), "\nSP score:", sp_score(msa))
first = align_profiles([seqs[0]], [seqs[2]])
print("first pair:", first, "pair score:", sp_score(first))
alt = ["CACACGTA", "ACTACGTA"]
print("alternative pair:", alt, "pair score:", sp_score(alt))
```

Output:

```text
guide tree: (1, (0, 2)) merges: [(0, 2, 0.0), (1, (0, 2), 0.286)]
CAC-ACGTA
-CTTACGT-
-ACTACGTA
SP score: 0
first pair: ['CAC-ACGTA', '-ACTACGTA'] pair score: 3
alternative pair: ['CACACGTA', 'ACTACGTA'] pair score: 2
```

## Worked example

> [!example] A gap frozen too early (invented sequences)
> Sequences: $s_0$ = `CACACGTA`, $s_1$ = `CTTACGT`, $s_2$ = `ACTACGTA`; match $+1$, mismatch $-1$, gap $-2$.
>
> 1. **Distances.** The optimal alignment of $s_0$ and $s_2$ is `CAC-ACGTA` / `-ACTACGTA` (score 3): two gaps, and all 7 gap-free columns identical, so $d_{02} = 0$. The two other pairs have $d = 2/7 = 0.286$.
> 2. **Guide tree.** UPGMA merges $s_0$ and $s_2$ first (distance 0), then adds $s_1$ at $(0.286 + 0.286)/2 = 0.286$: tree $(s_1, (s_0, s_2))$.
> 3. **First merge.** The pair alignment with two gaps is frozen.
> 4. **Second merge.** $s_1$ is aligned to the two-row profile; it must fit around the existing gap columns. Result: `CAC-ACGTA` / `-CTTACGT-` / `-ACTACGTA`, sum of pairs **0**.
> 5. **What was lost.** The exact alignment ([[Multiple Sequence Alignment#Computational representation|align3]]) is ungapped, `CACACGTA` / `CTTACGT-` / `ACTACGTA`, with sum of pairs **4**. It uses the pairwise alignment of $s_0$ and $s_2$ without gaps, which scores only 2 < 3 on its own. The greedy first step chose the locally best pair alignment, and "once a gap, always a gap" prevented any correction.
> 6. **The distance was also misleading.** The p-distance ignores gaps, so the gapped pair looked identical ($d = 0$). Exercise 4 shows that a $k$-mer distance gives another guide tree, and then progressive alignment finds the optimum.

```mermaid
flowchart TB
    R(("root<br/>0.286")) --> S1["s1 CTTACGT"]
    R --> N(("0.0"))
    N --> S0["s0 CACACGTA"]
    N --> S2["s2 ACTACGTA"]
```

## Limitations

> [!warning] Greedy and irreversible
> Each merge is optimal only for the frozen alignments below it. Errors made early, typically gap placements among the first, closest sequences, propagate to the root ("once a gap, always a gap").[^durbin] Iterative refinement is the standard remedy.

> [!warning] The guide tree matters
> A wrong merge order, from a poor distance (the gap-blind p-distance above) or from unequal evolutionary rates that UPGMA cannot handle, forces bad early merges. The guide tree is a computational device, not a phylogeny to publish.

> [!warning] No optimality guarantee
> The result is a heuristic answer to an NP-complete problem;[^wang] two programs, or two runs with different tie-breaking, can return different MSAs of the same sequences.

> [!warning] Redundant sequences dominate
> With an unweighted sum of pairs, ten near-identical sequences outvote one divergent sequence in every column. ClustalW weights sequences using the branch lengths of the guide tree to correct this.[^thompson]

## Variants and successors

- **ClustalW** (1994): guide tree by neighbor joining, sequence weights from the tree's branch lengths, position-specific gap penalties (lowered where gaps were already opened, so new gaps go there), and a substitution matrix chosen according to the divergence of the sequences at each stage.[^thompson][^durbin]
- **MUSCLE** (2004): fast distances from $k$-mer counting, progressive alignment with a log-expectation profile score, then refinement by tree-dependent restricted partitioning (cut the tree at an edge, realign the two resulting profiles, keep the result if the score improves).[^edgar]
- **MAFFT** (2002): homologous segments located quickly with the fast Fourier transform applied to residue volume and polarity, inside a progressive strategy (FFT-NS-2) or a progressive strategy followed by iterative refinement (FFT-NS-i).[^katoh]
- **Probabilistic alternatives**: aligning sequences to a [[Profile Hidden Markov Model]] trained on the family replaces the sum of pairs by a likelihood.[^durbin]

## Advanced (L3)

- **Iterative refinement.** Remove one sequence (or cut the tree into two groups), realign it to the profile of the others, and accept the new MSA if its score improves; repeat until no move helps.[^durbin][^edgar] This is a local search: it can fix early gap errors but stops at a local optimum (Exercise 6).
- **Distances.** Alignment-based distances cost $O(N^2 L^2)$ and ignore gaps; $k$-mer distances cost $O(N^2 L)$ and need no alignment, which is what makes a first guide tree cheap for thousands of sequences.[^edgar] Once a first MSA exists, distances can be recomputed from it (gaps now placed consistently) and a second tree built, at the cost of another progressive pass.
- **Profile scores.** Summing cross pairs costs $|P||Q|$ per cell; with count profiles it costs $|\Sigma|^2$ whatever the group sizes. Better profile functions (MUSCLE's log-expectation score) change which columns are matched.[^edgar]

## Exercises

> [!question] Exercise 1 (L2)
> Four sequences have distances $d(A,B) = 0.1$, $d(A,C) = d(B,C) = 0.4$, $d(A,D) = d(B,D) = 0.6$, $d(C,D) = 0.5$. Build the UPGMA guide tree and list the merges a progressive aligner performs.

> [!success]- Solution
> Merge $A, B$ at 0.1. New distances: $d(AB, C) = 0.4$, $d(AB, D) = 0.6$, $d(C, D) = 0.5$. Merge $AB$ with $C$ at 0.4. Then $d(ABC, D) = (2 \times 0.6 + 0.5)/3 = 0.567$. Merges: (1) pairwise alignment of $A$ and $B$; (2) sequence $C$ against the profile $AB$; (3) sequence $D$ against the profile $ABC$.

> [!question] Exercise 2 (L2)
> With match $+1$, mismatch $-1$, gap $-2$, compute $\sigma(x, y)$ for the profile column $x = (A, A, G)$ against $y = (A, C)$, and against an all-gap column of height 2. Why do gaps become expensive when profiles grow?

> [!success]- Solution
> Cross pairs of $x$ and $y$: A-A $+1$, A-C $-1$, A-A $+1$, A-C $-1$, G-A $-1$, G-C $-1$: total $-2$. Against two gaps: 6 residue-gap pairs, $6 \times (-2) = -12$. A gap column inserted into a profile of $q$ rows is paid against each of the $p$ residues of the other side, so its cost grows like $p\,q$; large profiles resist new gaps, which is one reason early gaps persist.

> [!question] Exercise 3 (L2)
> In the worked example, explain in two sentences why progressive alignment returns sum of pairs 0 while the optimum is 4, and name the rule responsible.

> [!success]- Solution
> The first merge fixed the best pairwise alignment of $s_0$ and $s_2$, which uses two gaps (score 3), whereas the best three-way alignment uses their ungapped alignment (score 2) because it fits $s_1$ much better. Gaps placed in an earlier merge are never removed or moved, "once a gap, always a gap".[^durbin]

> [!question] Exercise 4 (L2, Python)
> Replace `p_distance` by a $k$-mer distance, $d(a, b) = 1 - |K_2(a) \cap K_2(b)| / \min(|K_2(a)|, |K_2(b)|)$ where $K_2$ is the set of 2-mers, and rerun the example. What changes?

> [!success]- Solution
> ```python
> def kmer_distance(a: str, b: str, k: int = 2) -> float:
>     ka = {a[i:i + k] for i in range(len(a) - k + 1)}
>     kb = {b[i:i + k] for i in range(len(b) - k + 1)}
>     return 1 - len(ka & kb) / min(len(ka), len(kb))
>
> alignment_distance = p_distance
> p_distance = kmer_distance           # the tree builder looks the name up at call time
> root, merges = upgma_guide_tree(seqs)
> msa = progressive_alignment(seqs)
> print(root, merges)
> print("\n".join(msa), sp_score(msa))
> p_distance = alignment_distance      # restore the alignment-based distance
> # (0, (1, 2)) [(1, 2, 0.0), (0, (1, 2), 0.2)]
> # CACACGTA
> # CTTACGT-
> # ACTACGTA 4
> ```
> Every 2-mer of `CTTACGT` occurs in `ACTACGTA`, so $s_1$ and $s_2$ merge first; their optimal pair alignment is ungapped, and $s_0$ then aligns without gaps: sum of pairs 4, the optimum. Same algorithm, different guide tree, different answer. The $k$-mer distance is also cheaper ($O(L)$ per pair after counting).

> [!question] Exercise 5 (L3)
> Show that, with explicit cross pairs, the total number of residue-pair evaluations over all merges of a progressive alignment is $\binom{N}{2} \times O(L^2)$, whatever the shape of the guide tree.

> [!success]- Solution
> A merge of groups $P$ and $Q$ fills an $O(L^2)$ table (alignment lengths stay $O(L)$ when gaps are bounded), each cell costing $O(|P||Q|)$ cross pairs. Every pair of leaves $\{i, j\}$ is on opposite sides of exactly one merge, the one at their lowest common ancestor, so $\sum_{\text{merges}} |P||Q| = \binom{N}{2}$. Total: $O(N^2 L^2)$, the same order as the pairwise distance stage. With count profiles each cell costs $O(|\Sigma|^2)$ instead, for $O(N L^2 |\Sigma|^2)$ over the $N - 1$ merges.

> [!question] Exercise 6 (L3, Python)
> Implement leave-one-out refinement: remove each sequence in turn, delete the columns that become all-gap, realign the ungapped sequence to the profile of the others with `align_profiles`, and keep the result if the sum of pairs increases. Apply it to the progressive MSA of the worked example (with `p_distance`).

> [!success]- Solution
> ```python
> def drop_gap_columns(rows):
>     keep = [k for k in range(len(rows[0])) if any(r[k] != "-" for r in rows)]
>     return ["".join(r[k] for k in keep) for r in rows]
>
> def refine(msa: list[str], rounds: int = 3) -> list[str]:
>     """Leave-one-out refinement: realign each sequence to the profile of the others; keep improvements."""
>     best = msa
>     for _ in range(rounds):
>         improved = False
>         for k in range(len(best)):
>             others = drop_gap_columns([r for i, r in enumerate(best) if i != k])
>             merged = align_profiles(others, [best[k].replace("-", "")])
>             candidate = merged[:k] + [merged[-1]] + merged[k:-1]
>             if sp_score(candidate) > sp_score(best):
>                 best, improved = candidate, True
>         if not improved:
>             break
>     return best
>
> r = refine(progressive_alignment(seqs))
> print("\n".join(r), "\nSP score:", sp_score(r))
> # CACACGTA
> # CTTACGT-
> # ACTACGTA
> # SP score: 4
> ```
> Realigning one sequence against the others removes the frozen gaps and reaches the optimum here. In general refinement only guarantees a local optimum: no single-sequence move may improve an alignment that needs several sequences to move at once, which is why MUSCLE realigns whole subtrees.[^edgar]

## Mastery checklist

- [ ] 1 Recognized: I can state the three stages (distances, guide tree, merges) and name ClustalW, MUSCLE and MAFFT.
- [ ] 2 Understood: I can explain profile-profile scoring, why each merge is optimal only given the frozen groups, and "once a gap, always a gap".
- [ ] 3 Practiced: I implemented progressive alignment with a UPGMA guide tree and leave-one-out refinement, with tests on small examples.
- [ ] 4 Applied: I aligned a real protein family with two programs and compared the alignments column by column.
- [ ] 5 Explained: I can teach the failure modes (early gaps, guide tree errors, redundancy) and the fixes of ClustalW, MUSCLE and MAFFT.

## References

[^durbin]: [[Biological Sequence Analysis (Durbin)]], ch. 6 "Multiple sequence alignment methods" (progressive alignment: the Feng-Doolittle procedure and "once a gap, always a gap", profile alignment, ClustalW, iterative refinement).
[^feng]: [[Feng 1987 - Progressive Sequence Alignment as a Prerequisite to Correct Phylogenetic Trees]], *Journal of Molecular Evolution* 25(4):351-360.
[^thompson]: [[Thompson 1994 - CLUSTAL W - Improving the Sensitivity of Progressive Multiple Sequence Alignment]], *Nucleic Acids Research* 22(22):4673-4680.
[^edgar]: [[Edgar 2004 - MUSCLE - Multiple Sequence Alignment with High Accuracy and High Throughput]], *Nucleic Acids Research* 32(5):1792-1797.
[^katoh]: [[Katoh 2002 - MAFFT - A Novel Method for Rapid Multiple Sequence Alignment Based on Fast Fourier Transform]], *Nucleic Acids Research* 30(14):3059-3066.
[^wang]: [[Wang 1994 - On the Complexity of Multiple Sequence Alignment]], *Journal of Computational Biology* 1(4):337-348.
