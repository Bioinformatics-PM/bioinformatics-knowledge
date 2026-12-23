---
aliases:
  - E value
  - Expect Value
  - Expectation Value
  - Bit Score
  - Karlin-Altschul Statistics
  - Valeur E
tags:
  - type/concept
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Smith-Waterman Algorithm]]"
  - "[[Substitution Matrix]]"
  - "[[Random Walk]]"
  - "[[Poisson Distribution]]"
  - "[[P-Value]]"
related:
  - "[[BLAST]]"
  - "[[Seed and Extend]]"
  - "[[Sequence Homology]]"
  - "[[Extreme Value Distribution]]"
  - "[[Multiple Testing Correction]]"
  - "[[False Discovery Rate]]"
  - "[[Low-Complexity Region]]"
  - "[[PSI-BLAST]]"
projects:
  - "[[05-sequence-search]]"
sources:
  - "[[Karlin 1990 - Methods for Assessing the Statistical Significance of Molecular Sequence Features]]"
  - "[[NCBI BLAST]]"
  - "[[Pearson 2013 - An Introduction to Sequence Similarity Searching]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
---

# E-Value

> [!abstract]
> The E-value of a hit is the number of alignments at least as good that you would expect by chance in a search of that size; Karlin-Altschul statistics give it as $E = Kmn\,e^{-\lambda S}$, and the bit score rewrites it as $E = mn\,2^{-S'}$, so every extra bit halves it and every doubling of the database doubles it.

## Definition

For a local alignment score $S$ found in a search of a query of length $m$ against a database of total length $n$, the **E-value** is the expected number of distinct local alignments scoring at least $S$ between *unrelated random* sequences of the same lengths and composition. Under the random model of Karlin and Altschul it is $E = Kmn\,e^{-\lambda S}$, where $\lambda$ and $K$ depend only on the scoring system and the letter frequencies.[^karlin] The **bit score** $S'$ is the score converted to a scale on which $E$ depends only on the search space. [[BLAST]] reports raw score, bit score and E-value for every hit.[^ncbi]

## Why it matters

- **It is the first number people read in a BLAST report**, and it decides which hits enter annotation, orthology calls and phylogenies ([[Sequence Homology]]). Homology is inferred from statistically significant, excess similarity.[^pearson]
- **It is not comparable across searches without care**: the same alignment has a different E-value in a different database ([[#Core (L2)]]). Results must record the database and its date.[^ncbi]
- **Thresholds differ by molecule**: protein:protein E-values below 0.001 can reliably be used to infer homology, while DNA:DNA E-values below $10^{-6}$ often occur by chance and $10^{-10}$ is a more widely accepted threshold.[^pearson]
- **Lab.** [[05-sequence-search]] computes E-values for its own engine, with $\lambda$ and $K$ for its scoring system, and compares them with BLAST+.

## Core (L2)

### Score, bit score, E-value

![[e-value-vs-bit-score.svg]]

A raw score $S$ means nothing alone: +100 under BLOSUM62 and +100 under a DNA +1/−2 scheme are not the same evidence. The bit score normalizes it:
$$S' = \frac{\lambda S - \ln K}{\ln 2}, \qquad E = mn\,2^{-S'}.$$

> [!tip] In plain words
> The bit score puts all scoring systems on one scale. Each extra bit then halves the number of hits expected by chance, and twice as much sequence to search doubles it. With $mn = 2^{30}$ and 40 bits, $E = 2^{-10}$, about 0.001.

The second formula follows from the first and $E = Kmn\,e^{-\lambda S}$ (substitute and simplify). Read it as: a hit with $S'$ bits is as surprising as $S'$ consecutive heads, scaled by the number of places it could have occurred.

- **Each extra bit halves $E$**; 10 extra bits divide it by about 1,000.
- **$E$ is proportional to the search space $mn$.** Doubling the database doubles every E-value; a 100-fold larger database needs $\log_2 100 \approx 6.6$ more bits for the same E-value. The figure shows the three lines for $mn = 10^7$, $10^9$, $10^{11}$: the bit score needed for $E = 10^{-3}$ moves from 33.2 to 39.9 to 46.5 bits.

Real BLAST+ output on invented sequences makes the proportionality visible. The same query and database, with only the declared database size changed:[^ncbi]

```bash
for N in 1000000 10000000 100000000; do
  blastp -query query.faa -db toyprot -dbsize $N -outfmt "6 sseqid bitscore evalue" -max_target_seqs 5 | head -2
done
```

```text
homolog1	242	8.88e-82
remote2	42.7	4.09e-06
homolog1	242	8.88e-81
remote2	42.7	4.09e-05
homolog1	242	8.88e-80
remote2	42.7	4.09e-04
```

Bit scores do not move; E-values grow exactly tenfold with each tenfold database. `remote2`, the planted homolog at 34 % identity, passes $E < 10^{-3}$ in the first two searches and only just in the third: in a database 10 times larger again it would fail.

### E-value and P-value

The number of chance alignments scoring at least $S$ is approximately [[Poisson Distribution|Poisson]] with mean $E$, so the probability of at least one is[^durbin]
$$P = 1 - e^{-E}.$$

> [!tip] In plain words
> $e^{-E}$ is the chance of no accidental hit at all, so the rest, up to 1, is the chance of at least one. With $E = 1$, that is about 63 %, not 100 %: some searches give several accidental hits, others none.

For $E \le 0.01$, $P \approx E$; for large $E$, $P \to 1$ while $E$ keeps growing. E-values are reported because they stay informative in both regimes: $E = 5$ says "expect five such hits by chance", where $P = 0.993$ says little more than "likely".

### Reading a report

| E-value | Reading for a protein search (blastp) |
|---|---|
| $< 10^{-50}$ | near-identical or clearly the same family |
| $10^{-50}$ to $10^{-3}$ | homology reliably inferred[^pearson]; look at coverage and identity |
| $10^{-3}$ to 1 | twilight: corroborate (domain databases, reciprocal search, [[PSI-BLAST]]) |
| $> 1$ | expected by chance; the default report threshold of BLAST+ is 10[^ncbi] |

The bands other than the $10^{-3}$ threshold are reading conventions, not statistical facts. For DNA:DNA searches, shift the thresholds down (see Why it matters).

## Advanced (L3)

- **Where $\lambda$ comes from.** Under the random model, letters are independent with background frequencies $p_i$, the expected score $\sum_{i,j} p_ip_js_{ij}$ is negative and some score is positive; $\lambda$ is the unique positive solution of $\sum_{i,j} p_ip_j e^{\lambda s_{ij}} = 1$.[^karlin] The cumulative score of a random alignment is then a [[Random Walk]] with negative drift, and $e^{-\lambda S}$ is the probability scale on which it climbs $S$ above its previous minimum.
- **Maximum scores follow an extreme value distribution.** The best local score of two random sequences satisfies $P(S_{\max} \ge x) \approx 1 - \exp(-Kmn\,e^{-\lambda x})$, a Gumbel tail ([[Extreme Value Distribution]]).[^durbin] Exercise 4 checks it by simulation.
- **Gapped alignments.** The theory is for ungapped segments; for gapped scores $\lambda$ and $K$ were estimated later, largely by simulation.[^karlin] BLAST+ prints both sets: for BLOSUM62 with gap costs 11/1 in the invented blastp run, ungapped $\lambda = 0.321$, $K = 0.134$, gapped $\lambda = 0.267$, $K = 0.041$.[^ncbi]
- **Effective search space.** BLAST+ uses a search space smaller than $m \times n$: "Effective search space used: 10154784" for a 200-residue query against 91,478 residues, against a raw product of 18,295,600.[^ncbi]
- **Composition-based statistics.** By default (`-comp_based_stats 2`), blastp adjusts the statistics to the composition of each query-subject pair; the same run reports $E = 3.74 \times 10^{-7}$ for `remote2` by default and $9.51 \times 10^{-9}$ with the adjustment off.[^ncbi] This is one reason why a default gapped E-value is not exactly $mn\,2^{-S'}$ computed from the printed bit score.

## Frontier (M1)

- **Many queries.** An E-value is corrected for the size of one search, not for the number of searches. 10,000 queries each filtered at $E < 10^{-3}$ still let through about 10 chance hits in total; genome-scale annotation is a [[Multiple Testing Correction]] problem, often handled with the [[False Discovery Rate]] (Exercise 5).
- **Sums of segments.** A companion theory by the same authors scores several high-scoring segments of one subject jointly,[^karlin] which matters when indels split a homology into separate ungapped pieces ([[Seed and Extend#Advanced (L3)]]).
- **Compositional bias.** The random model assumes typical composition; [[Low-Complexity Region|low-complexity regions]] violate it and produce small E-values for meaningless alignments, which is why masking and composition adjustment exist.

## Mathematical representation

- $m$, $n$: query and database lengths (in residues); $mn$, or its effective version, is the **search space**.
- $s_{ij}$: score of aligning letters $i$ and $j$; $p_i$: background frequency of letter $i$.
- $\lambda > 0$: root of $\sum_{i,j} p_ip_j e^{\lambda s_{ij}} = 1$; $K > 0$: a second constant of the scoring system.[^karlin]
- $E(S) = Kmn\,e^{-\lambda S}$: expected number of chance local alignments with score $\ge S$.[^karlin]
- $S' = (\lambda S - \ln K)/\ln 2$ and $E = mn\,2^{-S'}$ (derived above).
- $P(S) = 1 - e^{-E(S)}$, from the Poisson approximation.[^durbin]
- Required bits for a target $E^*$: $S' = \log_2(mn/E^*)$.

For DNA with uniform bases and +1/−2 scores, the equation for $\lambda$ is $\tfrac14 e^{\lambda} + \tfrac34 e^{-2\lambda} = 1$; with $x = e^\lambda$ it becomes $x^3 - 4x^2 + 3 = 0$, that is $(x - 1)(x^2 - 3x - 3) = 0$, so $\lambda = \ln\frac{3 + \sqrt{21}}{2} \approx 1.3327$.

## Computational representation

The formulas, $\lambda$ by bisection, and a check against real BLAST+ output (ungapped, without composition adjustment, so the plain formulas apply):

```python
import math
import random


def solve_lambda(pairs, hi=1.0):
    """Positive root of sum(p * exp(lam * s)) = 1 over (probability, score) pairs, by bisection."""
    assert sum(p * s for p, s in pairs) < 0 and any(s > 0 for _, s in pairs)
    f = lambda lam: sum(p * math.exp(lam * s) for p, s in pairs) - 1
    lo = 1e-9                                   # f < 0 just above 0 because the mean score is negative
    while f(hi) < 0:
        hi *= 2
    for _ in range(100):
        mid = (lo + hi) / 2
        lo, hi = (mid, hi) if f(mid) < 0 else (lo, mid)
    return (lo + hi) / 2


def bit_score(raw: float, lam: float, K: float) -> float:
    """S' = (lambda S - ln K) / ln 2."""
    return (lam * raw - math.log(K)) / math.log(2)


def e_value(bits: float, search_space: float) -> float:
    """E = m n 2^(-S')."""
    return search_space * 2 ** -bits


def p_value(E: float) -> float:
    """P(at least one chance segment scoring this high) = 1 - exp(-E)."""
    return -math.expm1(-E)


# DNA, uniform bases: a column matches with probability 1/4
for match, mismatch in ((1, -2), (2, -3), (1, -3)):
    lam = solve_lambda([(0.25, match), (0.75, mismatch)])
    print(f"match {match:+d} / mismatch {mismatch:+d}: lambda = {lam:.4f}")
print("closed form for +1/-2: ln((3 + sqrt 21) / 2) =", round(math.log((3 + math.sqrt(21)) / 2), 4))

# Check against BLAST+ 2.12.0 (blastp -ungapped -comp_based_stats 0) on invented data:
# reported Lambda 0.321, K 0.134, effective search space 13,744,752
lam, K, space = 0.321, 0.134, 13_744_752
for name, raw, rep_bits, rep_e in (("homolog1", 390, 183, 7.18e-49), ("remote2", 82, 40.9, 6.69e-06),
                                   ("rand023", 61, 31.2, 0.006), ("rand085", 45, 23.8, 0.97)):
    b = bit_score(raw, lam, K)
    E = e_value(b, space)
    print(f"{name:8} S={raw:>3}  bits {b:6.1f} (BLAST {rep_bits:<5})  E {E:9.3g} (BLAST {rep_e:<8})  P {p_value(E):.3g}")
```

```text
match +1 / mismatch -2: lambda = 1.3327
match +2 / mismatch -3: lambda = 0.6337
match +1 / mismatch -3: lambda = 1.3741
closed form for +1/-2: ln((3 + sqrt 21) / 2) = 1.3327
homolog1 S=390  bits  183.5 (BLAST 183  )  E  7.87e-49 (BLAST 7.18e-49)  P 7.87e-49
remote2  S= 82  bits   40.9 (BLAST 40.9 )  E  6.82e-06 (BLAST 6.69e-06)  P 6.82e-06
rand023  S= 61  bits   31.1 (BLAST 31.2 )  E   0.00577 (BLAST 0.006   )  P 0.00576
rand085  S= 45  bits   23.7 (BLAST 23.8 )  E     0.981 (BLAST 0.97    )  P 0.625
```

The bit scores agree to rounding; the E-values agree within the precision of the printed $\lambda$ and $K$ (three digits: an error of 0.0005 in $\lambda$ shifts $\lambda S$ by 0.2 for $S = 390$, about 20 % in $E$). `rand085` shows $E$ and $P$ parting ways: $E = 0.98$, $P = 0.63$.

## Worked example

> [!example] By hand: `remote2` in the ungapped BLAST+ run (invented data)
> Raw score $S = 82$, $\lambda = 0.321$, $K = 0.134$, search space $mn = 13{,}744{,}752$.[^ncbi]
> 1. $\lambda S = 26.32$; $\ln K = -2.010$; $S' = (26.32 + 2.010)/0.6931 = 40.9$ bits.
> 2. $E = 13{,}744{,}752 \times 2^{-40.9} = 1.37 \times 10^{7} / 2.0 \times 10^{12} \approx 6.8 \times 10^{-6}$ (BLAST: $6.69 \times 10^{-6}$).
> 3. $P = 1 - e^{-E} \approx 6.8 \times 10^{-6}$: identical to $E$ at this size.
> 4. **Same alignment, bigger database.** Against $10^{10}$ residues instead of about $9 \times 10^4$, the search space grows about $10^5$-fold: $E \approx 0.7$, no longer significant. Against the same small database, a query twice as long doubles $E$.
> 5. **Verdict.** In the small search, $E < 10^{-3}$: homology is reliably inferred for a protein search;[^pearson] the alignment covers 116 of 200 query residues at 34 % identity in the gapped run, so the homology may cover only part of the protein.

## Common misconceptions

> [!warning] "The E-value is the probability that the hit is random"
> It is an expected count, and it can exceed 1 (`rand085`: 4.8 in the default gapped run). The probability of at least one chance hit is $1 - e^{-E}$, which is close to $E$ only when $E$ is small. Neither is the probability that the hit is a homolog: that would need a prior ([[P-Value]]).

> [!warning] "A smaller E-value means a more similar sequence"
> E-values grow with chance, not with dissimilarity. `rand085` has 39 % identity over 28 residues and E = 4.8; `remote2` has 34 % over 116 residues and E = $3.7 \times 10^{-7}$. Short alignments cannot reach high scores, and long ones of modest identity can.

> [!warning] "The E-value belongs to the alignment"
> It belongs to the alignment *and the search*: the `-dbsize` runs above give the same alignment E-values from $4.09 \times 10^{-6}$ to $4.09 \times 10^{-4}$. Compare bit scores across databases, E-values only within one search setup.

> [!warning] "No significant hit means no homolog"
> A large E-value only says the alignment is not better than chance. Remote homologs can score below any threshold, especially in DNA:DNA searches, which have a 5 to 10-fold shorter evolutionary look-back time than protein searches;[^pearson] profile methods ([[PSI-BLAST]]) find more.

## Exercises

> [!question] Exercise 1 (L2)
> A blastp hit has 50 bits against a database whose search space is $5 \times 10^{9}$. Compute $E$ and $P$. What becomes of $E$ when the database grows 8-fold, and how many extra bits would keep $E$ unchanged?

> [!success]- Solution
> $E = 5 \times 10^9 \times 2^{-50} = 5 \times 10^9 / 1.13 \times 10^{15} = 4.4 \times 10^{-6}$, and $P \approx E$. An 8-fold larger database multiplies $E$ by 8: $3.6 \times 10^{-5}$. Keeping $E$ requires $\log_2 8 = 3$ more bits.

> [!question] Exercise 2 (L2, Python)
> How many bits does a hit need to reach $E = 10^{-3}$ for a 300-residue query against databases of $10^6$, $10^8$, $10^{10}$ and $10^{12}$ residues? Tabulate $P$ for $E = 10, 1, 0.1, 0.01, 0.001$.

> [!success]- Solution
> ```python
> for N in (1e6, 1e8, 1e10, 1e12):
>     print(f"database of {N:.0e} residues, 300-residue query: {math.log2(300 * N / 1e-3):.1f} bits for E = 1e-3")
> print("E -> P:", [(E, round(p_value(E), 4)) for E in (10, 1, 0.1, 0.01, 0.001)])
> ```
> ```text
> database of 1e+06 residues, 300-residue query: 38.1 bits for E = 1e-3
> database of 1e+08 residues, 300-residue query: 44.8 bits for E = 1e-3
> database of 1e+10 residues, 300-residue query: 51.4 bits for E = 1e-3
> database of 1e+12 residues, 300-residue query: 58.1 bits for E = 1e-3
> E -> P: [(10, 1.0), (1, 0.6321), (0.1, 0.0952), (0.01, 0.01), (0.001, 0.001)]
> ```
> Each 100-fold growth costs 6.6 bits. Databases grow every year, so the same alignment slowly loses significance: record E-values with the database version.

> [!question] Exercise 3 (L3)
> Derive $\lambda$ for uniform DNA with +1/−2 scores, and explain why no $\lambda$ exists for match +1, mismatch −1/3.

> [!success]- Solution
> See Mathematical representation: $\lambda = \ln\frac{3+\sqrt{21}}{2} \approx 1.333$, which the bisection reproduces. With mismatch −1/3 the expected score is $\tfrac14 - \tfrac34 \cdot \tfrac13 = 0$: the condition of a negative expected score fails.[^karlin] Indeed $f(\lambda) = \tfrac14 e^{\lambda} + \tfrac34 e^{-\lambda/3} - 1$ has $f(0) = 0$ and $f'(0) = 0$ and is convex, so it has no positive root: the random walk has no downward drift and the theory does not apply.

> [!question] Exercise 4 (L3, Python)
> Simulate 3,000 pairs of random 100-nt sequences, compute their best ungapped local score with +1/−2, and check that the tail $P(S_{\max} \ge S)$ decays by a factor $e^{-\lambda}$ per score unit. Estimate $K$.

> [!success]- Solution
> ```python
> def max_segment_score(a: str, b: str, match: int = 1, mismatch: int = -2) -> int:
>     """Best ungapped local alignment score of a and b: Kadane's scan along every diagonal."""
>     best = 0
>     for d in range(-(len(a) - 1), len(b)):
>         run, i = 0, max(0, -d)
>         while i < len(a) and i + d < len(b):
>             run = max(0, run + (match if a[i] == b[i + d] else mismatch))
>             best = max(best, run)
>             i += 1
>     return best
>
>
> sim = random.Random(90)
> m = n = 100
> trials = 3000
> lam_dna = solve_lambda([(0.25, 1), (0.75, -2)])
> scores = [max_segment_score("".join(sim.choices("ACGT", k=m)), "".join(sim.choices("ACGT", k=n)))
>           for _ in range(trials)]
> print(" S  P(max >= S)  ratio to S-1   K estimate")
> prev = None
> for S in range(6, 12):
>     p = sum(x >= S for x in scores) / trials
>     k_est = -math.log(1 - p) / (m * n * math.exp(-lam_dna * S)) if 0 < p < 1 else float("nan")
>     ratio = f"{p / prev:.2f}" if prev else "  - "
>     print(f"{S:>2}  {p:10.3f}  {ratio:>12}   {k_est:9.3f}")
>     prev = p
> print(f"theory: ratio exp(-lambda) = {math.exp(-lam_dna):.2f}")
> ```
> ```text
>  S  P(max >= S)  ratio to S-1   K estimate
>  6       0.846            -        0.556
>  7       0.392          0.46       0.560
>  8       0.113          0.29       0.513
>  9       0.029          0.26       0.482
> 10       0.008          0.27       0.493
> 11       0.001          0.17       0.310
> theory: ratio exp(-lambda) = 0.26
> ```
> In the tail ($S \ge 8$) the ratio settles near $e^{-\lambda} = 0.26$, and $K$ is stable around 0.5; at $S = 11$ only 3 of 3,000 pairs remain, so that row is noise. The estimate inverts $P = 1 - \exp(-Kmn\,e^{-\lambda S})$, the Gumbel form.[^durbin] Short sequences bias $K$ (edge effects), which is what the effective search space corrects in BLAST.

> [!question] Exercise 5 (M1)
> A pipeline BLASTs 20,000 predicted proteins against a reference proteome and keeps every hit with $E < 10^{-3}$. About how many kept hits are chance? Propose a better rule for a genome-wide annotation.

> [!success]- Solution
> Each search contributes about $10^{-3}$ chance hits at that threshold, so about $20{,}000 \times 10^{-3} = 20$ chance hits in total, scattered over queries. The per-search E-value already accounts for database size, not for the number of queries ([[Multiple Testing Correction]]). Options: a stricter E-value for the whole run (dividing the threshold by the number of queries, Bonferroni style), or converting E-values to P-values and controlling the [[False Discovery Rate]]; in practice combine it with coverage filters and reciprocal best hits, because statistics do not detect low-complexity or domain-only matches.

## Mastery checklist

- [ ] 1 Recognized: I can say what $E$, bit score and raw score mean in a BLAST report, and which thresholds apply to protein and DNA searches.
- [ ] 2 Understood: I can derive $E = mn\,2^{-S'}$ from $Kmn\,e^{-\lambda S}$, relate $E$ to $P$, and explain why $E$ depends on the database.
- [ ] 3 Practiced: I computed $\lambda$ for a DNA scoring system, reproduced BLAST E-values from $\lambda$, $K$ and the search space, and checked the Gumbel tail by simulation.
- [ ] 4 Applied: in [[05-sequence-search]], my engine reports bit scores and E-values that match BLAST+ for the same scoring system.
- [ ] 5 Explained: I can explain when E-values mislead (gaps, composition, many queries, database growth) and what BLAST does about each.

## References

[^karlin]: [[Karlin 1990 - Methods for Assessing the Statistical Significance of Molecular Sequence Features]], *PNAS* 87(6):2264-2268: random model (independent letters, negative expected score, a positive score possible), equation for $\lambda$, $E \approx Kmn\,e^{-\lambda S}$; ungapped segments only, gapped statistics studied later largely by simulation; a 1993 companion paper on sums of segments.
[^ncbi]: [[NCBI BLAST]], BLAST+ 2.12.0 command-line programs run locally on invented sequences: bit scores and E-values in reports, `-dbsize`, `-evalue` (default 10) and `-comp_based_stats` (default 2) from `-help`, and the report footers quoted here (ungapped and gapped $\lambda$, $K$, effective search space).
[^pearson]: [[Pearson 2013 - An Introduction to Sequence Similarity Searching]], *Current Protocols in Bioinformatics* 42:3.1.1-3.1.8: homology inferred from significant similarity; protein E-value below 0.001 reliable, DNA:DNA below $10^{-6}$ often by chance and $10^{-10}$ more widely accepted; 5 to 10-fold shorter look-back time of DNA:DNA comparisons.
[^durbin]: [[Biological Sequence Analysis (Durbin)]], Durbin, Eddy, Krogh and Mitchison (1998): significance of alignment scores, extreme value distribution of maximal local scores and the Poisson approximation (cited at book level).
