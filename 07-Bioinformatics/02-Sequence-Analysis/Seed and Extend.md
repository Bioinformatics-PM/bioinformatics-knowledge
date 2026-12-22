---
aliases:
  - Seed-and-Extend
  - Seed-Extend Heuristic
  - Seeding
  - X-Drop Extension
  - Graine et extension
tags:
  - type/concept
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[K-mer]]"
  - "[[Inverted Index]]"
  - "[[Smith-Waterman Algorithm]]"
  - "[[Semi-Global Alignment]]"
  - "[[Hash Table]]"
related:
  - "[[BLAST]]"
  - "[[E-Value]]"
  - "[[Low-Complexity Region]]"
  - "[[Spaced Seed]]"
  - "[[Minimizer]]"
  - "[[Approximate Pattern Matching]]"
  - "[[Pigeonhole Principle]]"
  - "[[Random Walk]]"
  - "[[Read Mapping]]"
  - "[[Sensitivity and Specificity]]"
projects:
  - "[[05-sequence-search]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Altschul 1990 - Basic Local Alignment Search Tool]]"
  - "[[Altschul 1997 - Gapped BLAST and PSI-BLAST - A New Generation of Protein Database Search Programs]]"
  - "[[NCBI BLAST]]"
  - "[[Ning 2001 - SSAHA - A Fast Search Method for Large DNA Databases]]"
  - "[[Xin 2016 - Optimal Seed Solver]]"
  - "[[Roberts 2004 - Reducing Storage Requirements for Biological Sequence Comparison]]"
---

# Seed and Extend

> [!abstract]
> Seed and extend replaces exhaustive alignment by two cheap steps: find short exact word matches (seeds) with an index, then grow an alignment only around them; it is fast because random seeds are rare, and it misses a homolog exactly when that homolog contains no seed.

## Definition

**Seed and extend** is the heuristic family behind fast similarity search. A **seed** is a short match between query and database, usually an exact match of length $k$ (a shared [[K-mer]]), found by looking query words up in an index of the database. Each seed is **extended** in both directions by an alignment restricted to its neighbourhood, and only the extensions that score well are kept, scored and reported. BLAST introduced the scheme for database search: it seeds on short word matches scoring above a threshold, then extends them into high-scoring segment pairs (HSPs).[^blast90]

## Why it matters

- **Speed.** Exact local alignment of a query of length $m$ against a database of $N$ residues fills $mN$ cells ([[Smith-Waterman Algorithm]]). In the toy search below, seed and extend examines 321 alignment columns where full dynamic programming would fill 200 million cells.
- **It is how real tools work.** [[BLAST]] seeds with words and extends them;[^blast90] gapped BLAST added a cheaper trigger for extensions and gapped extension, and ran about three times faster than the original.[^blast97] SSAHA stored the positions of all k-tuples of a DNA database in a hash table and answered queries by lookup, reported three to four orders of magnitude faster than BLAST-like tools.[^ning] Read mappers follow the same plan with other indexes ([[Read Mapping]]).
- **Its failure mode is predictable.** A homolog without a seed is never seen, whatever its alignment score. The probability of that event is computable (Mathematical representation), which turns parameter choice into a trade-off you can quantify.
- **Lab.** [[05-sequence-search]] builds exactly this progression: naive scan, then a k-mer [[Inverted Index]], then seeds with extension, benchmarked against BLAST.

## Core (L2)

```mermaid
flowchart LR
    Q["Query"] --> M["Mask low-complexity<br/>regions"]
    M --> W["Query words<br/>(k-mers)"]
    W --> L["Index lookup:<br/>seed hits"]
    L --> T["Trigger: one hit,<br/>or two on a diagonal"]
    T --> U["Ungapped extension<br/>with X-drop"]
    U --> G["Gapped extension<br/>for high scorers"]
    G --> E["Score, E-value,<br/>report"]
```

**1. Seeds.** For DNA, a seed is usually an exact match of length $k$; an inverted index of the database answers "where does this k-mer occur?" in one lookup ([[Inverted Index]]). For proteins, exact words are too rare between distant homologs, so BLAST also accepts query words that score at least a threshold $T$ against a database word under the [[Substitution Matrix]] (the word's neighbourhood, see [[BLAST]]).[^blast90]

**2. Trigger.** Most seed hits are chance. Gapped BLAST introduced a new criterion for triggering an extension,[^blast97] the **two-hit** rule: extend only when two non-overlapping hits lie on the same diagonal within a window; BLAST+ exposes it as `-window_size` ("multiple hits window size, use 0 to specify 1-hit algorithm"), and blastp reports "Window for multiple hits: 40".[^ncbi] A real similar region contains many hits on one diagonal; chance hits rarely pair up (Exercise 3).

**3. Ungapped extension with X-drop.** Walk away from the seed, adding the score of each new column, and remember the best running total. Stop as soon as the running score falls more than $X$ below that best, and keep the extension up to the best point. BLAST+ sets this drop-off in bits (`-xdrop_ungap`, and `-xdrop_gap`, `-xdrop_gap_final` for the gapped stages).[^ncbi] The rule works because, past the end of a similar region, the cumulative score is a random walk with negative drift, which almost never climbs back after a large drop ([[Random Walk]]).

**4. Gapped extension.** Ungapped segments stop at the first indel. Gapped BLAST extends promising segments with a gapped alignment heuristic,[^blast97] a dynamic programming that only explores cells near the seed and stops by the same drop-off principle ([[Gotoh Algorithm]] scores).

**5. Statistics.** The surviving alignments are ranked by bit score and [[E-Value]].

### The trade-off, in numbers

A region of $L$ alignment columns in which each column matches with probability $p$ contains a seed of length $k$ if it has a run of at least $k$ consecutive matches. Short seeds are found in almost every homolog but also occur by chance everywhere; long seeds are specific but missed in divergent homologs:

| $k$ | P(seed), 600 columns, 75 % identity | 85 % | 95 % | chance seeds, 600-nt query vs $10^9$ nt (both strands) |
|---|---|---|---|---|
| 11 | 0.999 | 1.000 | 1.000 | 286,000 |
| 16 | 0.785 | 1.000 | 1.000 | 279 |
| 20 | 0.375 | 0.980 | 1.000 | 1.1 |
| 28 | 0.045 | 0.617 | 1.000 | 0.000017 |

(Computed by the first code block below.) Real BLAST behaves as the table predicts. On an invented 600-nt query 75 % identical to part of an invented subject, BLAST+ 2.12.0 found the homolog with `-word_size` 16, 11 or 7 (E = $2.55 \times 10^{-117}$, 597 columns) and missed it entirely with `-word_size` 28 or 20; the default `megablast` task missed it, `dc-megablast` and `blastn` found it.[^ncbi]

```bash
for W in 28 20 16 11 7; do
  blastn -task blastn -word_size $W -query diverged_query.fna -subject subject_nt.fna -outfmt "6 length evalue bitscore"
done
```

```text
597	2.55e-117	407      <- printed for W = 16, 11 and 7; nothing for W = 28 and 20
```

The table assumes independent columns and no indels; real alignments have gaps and correlated errors, so treat it as a guide, not a guarantee.

## Advanced (L3)

- **Guarantees from the pigeonhole principle.** If a read of length $n$ matches the reference with at most $e$ errors, cut it into $e + 1$ non-overlapping pieces: at least one piece is error-free, so exact seeds of length $\lfloor n/(e+1) \rfloor$ cannot miss the match ([[Pigeonhole Principle]], [[Approximate Pattern Matching]]). The number of seeds sets the sensitivity, their total frequency in the reference sets the speed.[^xin] This is a guarantee for a bounded number of errors, unlike the probabilistic table above.
- **Ungapped segments break at indels.** In an ungapped BLAST+ run on invented proteins (`blastp -ungapped -comp_based_stats 0`), a homolog with one 3-residue deletion came back as two HSPs (raw scores 390 and 267) instead of one gapped alignment.[^ncbi] Gapped extension, or chaining of collinear segments, joins them.
- **Better seeds.** Non-contiguous seeds that require matches only at some positions of a longer window hit homologous regions more often at the same chance-hit rate ([[Spaced Seed]]). Protein neighbourhood words play the same role for amino acids ([[BLAST]]).
- **Fewer seeds stored.** Minimizers keep only the smallest k-mer of each window of consecutive k-mers, which shrinks the seed catalogue a great deal while losing few matches: two sequences sharing an exact match that spans a whole window share that window's minimizer.[^roberts] See [[Minimizer]].
- **Masking first.** Low-complexity k-mers have huge posting lists and produce floods of chance seeds ([[Low-Complexity Region]]).

## Frontier (M1)

- **Long, noisy reads.** A 1,000-nt read at 85 to 90 % identity almost surely contains exact 15- to 19-mers, but against a 3-Gb genome short seeds also occur by chance millions of times (Exercise 4). A design that follows from these numbers: medium seeds, subsampled with minimizers,[^roberts] and several collinear seeds required before any alignment is attempted ([[Read Mapping]]).
- **Seed choice as optimization.** For a given read, which $e + 1$ non-overlapping seeds minimize the total number of reference hits is itself an algorithmic problem, solvable exactly by dynamic programming over seed boundaries.[^xin]

## Mathematical representation

- **Columns as coin flips.** Model an alignment of $L$ columns as independent Bernoulli($p$) matches. Let $q_r$ be the probability that no run of $k$ matches has occurred and the current run has length $r < k$. Then $q'_0 = (1 - p)\sum_r q_r$ and $q'_{r+1} = p\,q_r$, starting from $q_0 = 1$; after $L$ columns, $P(\text{seed}) = 1 - \sum_{r<k} q_r$.
- **Chance seeds.** For a query of length $m$ and a database of $N$ letters with uniform independent bases, the expected number of exact $k$-mer matches is about $(m - k + 1)(N - k + 1)\,4^{-k}$ per strand. Each extra base divides it by 4.
- **X-drop rule.** With $S_t$ the cumulative score after $t$ columns and $S^*_t = \max_{u \le t} S_u$, stop at the first $t$ with $S^*_t - S_t > X$; report the extension up to the arg max of $S$.
- **Two hits.** If chance hits fall independently with probability $\pi$ per diagonal position, a second hit within $A$ positions of a first has probability about $A\pi$, so pairs are rarer than single hits by that factor.

## Computational representation

First, the sensitivity table and the chance-seed counts:

```python
def p_seed(L: int, p: float, k: int) -> float:
    """P(at least one run of >= k consecutive matches in L independent columns, match prob p)."""
    q = [1.0] + [0.0] * (k - 1)          # q[r]: no run >= k yet, current run of length r
    for _ in range(L):
        new = [0.0] * k
        new[0] = (1 - p) * sum(q)        # a mismatch resets the run
        for r in range(k - 1):
            new[r + 1] = p * q[r]        # a match lengthens it (reaching k leaves the table)
        q = new
    return 1 - sum(q)


print("P(a 600-column region contains an exact seed of length k)")
print("  k   " + "".join(f"p={p:<7}" for p in (0.75, 0.85, 0.95)))
for k in (7, 11, 16, 20, 28):
    print(f"{k:>3}   " + "".join(f"{p_seed(600, p, k):<9.3f}" for p in (0.75, 0.85, 0.95)))
print("Expected chance seeds, 600-nt query x 1e9-nt database, both strands")
for k in (11, 16, 20, 28):
    print(f"{k:>3}  {2 * 600 * 1e9 / 4 ** k:.3g}")
```

```text
P(a 600-column region contains an exact seed of length k)
  k   p=0.75   p=0.85   p=0.95   
  7   1.000    1.000    1.000    
 11   0.999    1.000    1.000    
 16   0.785    1.000    1.000    
 20   0.375    0.980    1.000    
 28   0.045    0.617    1.000    
Expected chance seeds, 600-nt query x 1e9-nt database, both strands
 11  2.86e+05
 16  279
 20  1.09
 28  1.67e-05
```

Then a complete seed-and-extend search, standard library only: an inverted index, exact seeds, ungapped X-drop extension, and a filter that skips seeds already covered by an extension on the same diagonal.

```python
import random
from collections import defaultdict


def build_index(db: dict, k: int):
    """Inverted index: k-mer -> list of (sequence name, position)."""
    index = defaultdict(list)
    for name, seq in db.items():
        for i in range(len(seq) - k + 1):
            index[seq[i:i + k]].append((name, i))
    return index


def xdrop_extend(q, s, qi, si, k, score, X):
    """Ungapped extension of the seed q[qi:qi+k] = s[si:si+k] in both directions, X-drop rule.

    Returns (score, query start, query end, subject start, number of columns examined)."""
    cells, total = k, k * score(q[qi], q[qi])
    best_right, run, r, step = 0, 0, 0, 0
    while qi + k + step < len(q) and si + k + step < len(s):
        run += score(q[qi + k + step], s[si + k + step]); step += 1; cells += 1
        if run > best_right:
            best_right, r = run, step
        if best_right - run > X:                       # fell more than X below the best: stop
            break
    best_left, run, l, step = 0, 0, 0, 0
    while qi - step - 1 >= 0 and si - step - 1 >= 0:
        run += score(q[qi - step - 1], s[si - step - 1]); step += 1; cells += 1
        if run > best_left:
            best_left, l = run, step
        if best_left - run > X:
            break
    return total + best_left + best_right, qi - l, qi + k + r, si - l, cells


def seed_and_extend(query, db, index, k, score, X, min_score):
    """Look up every query k-mer, extend each new seed, keep segment pairs scoring >= min_score."""
    hsps, covered, cells = set(), defaultdict(list), 0
    for qi in range(len(query) - k + 1):
        for name, si in index.get(query[qi:qi + k], []):
            diag = (name, si - qi)
            if any(lo <= qi < hi for lo, hi in covered[diag]):
                continue                               # seed inside a segment already extended
            sc, q0, q1, s0, c = xdrop_extend(query, db[name], qi, si, k, score, X)
            cells += c
            covered[diag].append((q0, q1))
            if sc >= min_score:
                hsps.add((sc, name, q0, q1, s0, s0 + q1 - q0))
    return sorted(hsps, reverse=True), cells


# Worked example (invented)
score = lambda a, b: 1 if a == b else -2
print(xdrop_extend("GATCCATTGCAGTACGT", "TTGACCATTGCAGAACGTTA", 4, 5, 6, score, X=3))

# Invented database: 200 random 2-kb contigs; contig007 holds a 300-nt region 85 % identical to the query
rng = random.Random(18)
rand = lambda n: "".join(rng.choices("ACGT", k=n))
db = {f"contig{i:03d}": rand(2000) for i in range(200)}
region = rand(300)
mutated = "".join(rng.choice([b for b in "ACGT" if b != x]) if rng.random() < 0.15 else x for x in region)
db["contig007"] = db["contig007"][:1000] + mutated + db["contig007"][1300:]
query = rand(100) + region + rand(100)
for k in (11, 16, 20):
    hsps, cells = seed_and_extend(query, db, build_index(db, k), k, score, X=10, min_score=30)
    print(f"k={k}: {len(hsps)} HSP(s) >= 30, best {hsps[0] if hsps else None}, "
          f"{cells} columns extended vs {len(query) * sum(map(len, db.values())):,} cells for full DP")
print("P(seed) for 300 columns at 85 % identity:", {k: round(p_seed(300, 0.85, k), 3) for k in (11, 16, 20)})
```

```text
(11, 3, 17, 4, 16)
k=11: 1 HSP(s) >= 30, best (149, 'contig007', 100, 393, 1000, 1293), 1633 columns extended vs 200,000,000 cells for full DP
k=16: 1 HSP(s) >= 30, best (149, 'contig007', 100, 393, 1000, 1293), 321 columns extended vs 200,000,000 cells for full DP
k=20: 0 HSP(s) >= 30, best None, 0 columns extended vs 200,000,000 cells for full DP
P(seed) for 300 columns at 85 % identity: {11: 1.0, 16: 0.983, 20: 0.851}
```

With $k = 11$ and $k = 16$ the planted region is found (score 149 over 293 columns, +1 per match and −2 per mismatch). With $k = 20$ it is missed: this region had no run of 20 identical bases, an event of probability $1 - 0.851 \approx 0.15$. Shorter seeds cost more chance extensions (1,633 columns against 321).

## Worked example

> [!example] One seed, one X-drop extension (invented sequences; match +1, mismatch −2, $k = 6$, $X = 3$)
> ```text
> query    GATCCATTGCAGTACGT
> subject TTGACCATTGCAGAACGTTA
> ```
> 1. **Seeds.** The 6-mers `CCATTG`, `CATTGC`, `ATTGCA` and `TTGCAG` occur in both, at query positions 3 to 6 and subject positions 4 to 7: four seeds, all on the same diagonal (subject position − query position = 1). Extend the one at query 4, subject 5 (`CATTGC`, score 6); the others will fall inside its extension and be skipped.
> 2. **Right.** Columns A/A (+1, best 1), G/G (2), T/A (0: drop 2, below $X$), A/A (1), C/C (2), G/G (3), T/T (4): the query ends, best right gain 4.
> 3. **Left.** C/C (+1, best 1), then T/A (−1: drop 2) and A/G (−3: drop 4 > 3): stop, keep the left gain 1.
> 4. **Result.** $6 + 1 + 4 = 11$, query `[3, 17)` against subject `[4, 18)`: `CCATTGCAGTACGT` over `CCATTGCAGAACGT`, 13 matches and 1 mismatch. The code returns `(11, 3, 17, 4, 16)`: 16 columns examined in all.
> 5. **Why X matters.** The right extension crossed the T/A mismatch because the drop (2) stayed within $X = 3$; with $X = 1$ it would have stopped there and missed the last 5 matches.

## Common misconceptions

> [!warning] "A seed hit means homology"
> Most seed hits are chance: about 286,000 exact 11-mer matches are expected between a 600-nt query and $10^9$ random bases. Homology is judged after extension, from the score and its [[E-Value]].

> [!warning] "Seed and extend finds the best alignment"
> It finds the best alignment *around its seeds*. A homolog with no seed is invisible, and an extension stopped by the X-drop rule can miss a distant part of the true alignment. Only [[Smith-Waterman Algorithm|exact dynamic programming]] guarantees the optimum.

> [!warning] "Longer seeds are always better because they are faster"
> They are faster and more specific, but the probability of seeding a divergent homolog collapses: at 75 % identity over 600 columns it falls from 0.785 at $k = 16$ to 0.045 at $k = 28$. The BLAST run above missed such a homolog with words of 20 and 28.

> [!warning] "Seeds must be exact matches"
> Protein BLAST seeds on words that merely *score* above a threshold against the query word,[^blast90] and spaced seeds ignore some positions ([[Spaced Seed]]). Exactness is a choice made for the index, not a property of the method.

## Exercises

> [!question] Exercise 1 (L2)
> How many exact 16-mer chance matches do you expect between a 1,000-nt query and a 3-Gb database (one strand)? By how much does it change for $k = 17$?

> [!success]- Solution
> $\approx 1000 \times 3 \times 10^9 / 4^{16} = 3 \times 10^{12} / 4.29 \times 10^9 \approx 698$. Each extra base divides by 4: about 175 for $k = 17$. Every chance seed costs an index lookup and possibly an extension.

> [!question] Exercise 2 (L2)
> A 100-nt read matches its source with at most 4 mismatches. Which seed design guarantees that at least one exact seed exists? Does it still hold with 5 mismatches?

> [!success]- Solution
> Cut the read into 5 non-overlapping 20-mers: 4 errors can spoil at most 4 of them, so one is exact ([[Pigeonhole Principle]]).[^xin] With 5 errors, one per piece can destroy all five seeds: the guarantee is lost (a seed might still exist by luck). Six pieces of 16 nt restore it at the cost of more chance hits.

> [!question] Exercise 3 (L3, Python)
> With exact 8-mers on the toy database, count all seed hits, those on the true diagonal, and those kept by a two-hit rule (another non-overlapping hit on the same diagonal within 40 positions).

> [!success]- Solution
> ```python
> k, A = 8, 40
> index8 = build_index(db, k)
> hits = defaultdict(list)
> for qi in range(len(query) - k + 1):
>     for name, si in index8.get(query[qi:qi + k], []):
>         hits[(name, si - qi)].append(qi)
> single = sum(len(v) for v in hits.values())
> kept = sum(any(k <= abs(b - a) <= A for b in qs) for qs in hits.values() for a in qs)
> true = len(hits[("contig007", 1000 - 100)])
> print(f"k={k}: {single} seed hits, {true} on the true diagonal; the two-hit rule keeps {kept}")
> ```
> Output: `k=8: 3190 seed hits, 56 on the true diagonal; the two-hit rule keeps 56`. The two-hit rule removes all 3,134 chance hits here and keeps every hit of the homologous region: short words become affordable once isolated hits no longer trigger extensions, which is the idea of gapped BLAST's trigger.[^blast97]

> [!question] Exercise 4 (M1, Python)
> Long reads of 1,000 nt with 85 to 90 % identity are mapped to a 3-Gb genome. Compare $k = 11, 15, 19, 28$ for sensitivity and chance seeds, and propose a design.

> [!success]- Solution
> ```python
> for k in (11, 15, 19, 28):
>     print(f"k={k}: P(seed in 1,000 columns at 85 %) = {p_seed(1000, 0.85, k):.3f}, "
>           f"at 90 % = {p_seed(1000, 0.90, k):.3f}; chance seeds per kb of query vs 3e9 nt: "
>           f"{2 * 1000 * 3e9 / 4 ** k:.3g}")
> ```
> ```text
> k=11: P(seed in 1,000 columns at 85 %) = 1.000, at 90 % = 1.000; chance seeds per kb of query vs 3e9 nt: 1.43e+06
> k=15: P(seed in 1,000 columns at 85 %) = 1.000, at 90 % = 1.000; chance seeds per kb of query vs 3e9 nt: 5.59e+03
> k=19: P(seed in 1,000 columns at 85 %) = 1.000, at 90 % = 1.000; chance seeds per kb of query vs 3e9 nt: 21.8
> k=28: P(seed in 1,000 columns at 85 %) = 0.803, at 90 % = 0.998; chance seeds per kb of query vs 3e9 nt: 8.33e-05
> ```
> A long read almost surely contains several 15- to 19-mer seeds, so sensitivity is not the problem; chance seeds are (millions at $k = 11$). A sound design: $k$ around 15 to 19 (real genomes are not uniform, so masking still matters), keep only minimizers to shrink the index,[^roberts] and align only where several seeds are collinear on nearby diagonals, which the uniform model above makes overwhelmingly unlikely by chance.

## Mastery checklist

- [ ] 1 Recognized: I can name the steps of seed and extend (seed, trigger, extend, score) and say what each costs.
- [ ] 2 Understood: I can explain the X-drop rule, the two-hit trigger, and why longer seeds trade sensitivity for speed, with numbers.
- [ ] 3 Practiced: I implemented an index-based seed-and-extend search and the seed-probability recursion, and checked the recursion by simulating random alignment columns.
- [ ] 4 Applied: in [[05-sequence-search]], I benchmarked my engine for several $k$ against BLAST+ on the same queries, measuring hits found, time and memory.
- [ ] 5 Explained: I can explain pigeonhole guarantees, spaced seeds and minimizers, and design seeding for a new data type (short reads, long reads, proteins).

## References

[^blast90]: [[Altschul 1990 - Basic Local Alignment Search Tool]], *Journal of Molecular Biology* 215(3):403-410: seeds on short word matches scoring above a threshold, extended into high-scoring segment pairs.
[^blast97]: [[Altschul 1997 - Gapped BLAST and PSI-BLAST - A New Generation of Protein Database Search Programs]], *Nucleic Acids Research* 25(17):3389-3402: new criterion for triggering word-hit extensions, gapped-alignment heuristic, about three times the speed of the original BLAST.
[^ncbi]: [[NCBI BLAST]], BLAST+ 2.12.0 command-line programs run locally on invented sequences: `-help` (options `-word_size`, `-window_size`, `-xdrop_ungap`, `-xdrop_gap`, `-xdrop_gap_final`, tasks of blastn), blastp report footer ("Window for multiple hits: 40"), and the word-size and ungapped runs quoted in this note.
[^ning]: [[Ning 2001 - SSAHA - A Fast Search Method for Large DNA Databases]], *Genome Research* 11(10):1725-1729: hash table of k-tuple positions, reported speed-up of three to four orders of magnitude over BLAST-like tools.
[^xin]: [[Xin 2016 - Optimal Seed Solver]], *Bioinformatics* 32(11):1632-1642: $e + 1$ non-overlapping seeds and the pigeonhole guarantee; seed count sets sensitivity, seed frequency sets speed; optimal seed selection.
[^roberts]: [[Roberts 2004 - Reducing Storage Requirements for Biological Sequence Comparison]], *Bioinformatics* 20(18):3363-3369: minimizers, the minimal k-mer of each window, stored instead of all seeds.
