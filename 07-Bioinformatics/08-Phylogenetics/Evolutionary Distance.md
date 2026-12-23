---
aliases:
  - Genetic Distance
  - p-distance
  - Proportion of Differing Sites
  - Distance évolutive
tags:
  - type/concept
  - domain/bioinformatics
  - domain/biology
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Phylogenetic Tree]]"
  - "[[Multiple Sequence Alignment]]"
  - "[[Hamming Distance]]"
  - "[[Molecular Evolution]]"
  - "[[Point Mutation]]"
  - "[[Poisson Distribution]]"
related:
  - "[[Distance Matrix]]"
  - "[[Jukes-Cantor Model]]"
  - "[[Kimura Two-Parameter Model]]"
  - "[[Nucleotide Substitution Model]]"
  - "[[UPGMA]]"
  - "[[Neighbor Joining]]"
  - "[[Additive Phylogeny]]"
  - "[[Among-Site Rate Variation]]"
projects:
  - "[[08-phylogenetic-engine]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Molecular Evolution (Yang)]]"
  - "[[Inferring Phylogenies (Felsenstein)]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
---

# Evolutionary Distance

> [!abstract]
> The evolutionary distance between two sequences is the number of substitutions per site that separate them; the fraction of sites where they differ (the p-distance) is easy to count but systematically too small, because a site hit twice is counted once or not at all.

## Definition

The **evolutionary distance** $d$ between two aligned sequences is the expected number of substitutions per site that occurred along the path joining them on the tree, that is, along both lineages since their common ancestor.[^yang][^fels] The simplest observed measure is the **p-distance**, the proportion of compared sites at which the two sequences differ, $p = n_d / n$.[^yang] Because several substitutions can occur at one site (**multiple hits**), $p$ underestimates $d$, increasingly so as divergence grows; model-based distances such as the [[Jukes-Cantor Model|Jukes-Cantor]] distance correct for this.[^yang][^fels]

## Why it matters

- **Input of distance methods.** [[UPGMA]] and [[Neighbor Joining]] take a matrix of pairwise distances ([[Distance Matrix]]) and return a tree; the tree can only be as good as the distances.[^compeau][^durbin]
- **Additivity.** Distance methods assume that the distance between two leaves is the sum of the branch lengths on the path between them. Expected substitution counts add up along a tree; p-distances do not, which compresses long paths and distorts trees.[^compeau]
- **Everyday numbers.** Percent identity reported by alignment tools is $1 - p$; rate estimates, dating and $d_N/d_S$ all need corrected distances ([[Molecular Evolution]], [[Molecular Clock]]).
- **Lab use.** [[08-phylogenetic-engine]] starts by turning an alignment into p-distances and corrected distances, then builds trees from them.

## Core (L2)

### Computing a p-distance

From an alignment ([[Multiple Sequence Alignment]]), keep the columns where both sequences have an unambiguous base, count those that differ, divide: this is the [[Hamming Distance]] normalized by the number of compared sites. Gaps and unknown bases (`N`) need a convention:

- **Pairwise deletion**: drop a column only for the pairs where it is a gap or ambiguous; each pair uses as many sites as possible, but different pairs are measured on different sites.
- **Complete deletion**: drop every column that has a gap or ambiguity in any sequence; all pairs use the same sites, at the cost of discarding data.

Either way, $p$ is a proportion estimated from $n$ sites, with sampling variance $p(1-p)/n$ if sites evolve independently ([[Binomial Distribution]]).

### Multiple hits

The two sequences descend from one ancestor; what we see is only the end of each site's history. Invented histories for six sites:

```text
site  ancestor  substitutions on the path               seq1 seq2  substitutions  counted
1     A         none                                     A    A     0              0
2     C         lineage 2: C>T                           C    T     1              1
3     G         lineage 2: G>A>C        (multiple)       G    C     2              1
4     T         lineage 1: T>C, lineage 2: T>C (parallel) C   C     2              0
5     A         lineage 1: A>G>A        (back)           A    A     2              0
6     G         lineage 1: G>A, lineage 2: G>T           A    T     2              1
total                                                               9              3
```

Nine substitutions occurred, three differences are visible. Only a single substitution at a site is always counted; every additional hit can hide earlier ones.[^yang]

### How much is hidden: counting hits

Suppose each hit replaces the base by one of the three others at random. Let $s_k$ be the probability that a site shows the same base at both ends after $k$ hits on the path. A site that looks identical always becomes different at the next hit; a differing site returns to identity with probability $1/3$. So

$$s_0 = 1, \qquad s_{k+1} = \tfrac{1}{3}(1 - s_k), \qquad s_k = \tfrac14 + \tfrac34\left(-\tfrac13\right)^k.$$

> [!tip] In plain words
> $s_k$ swings around one quarter, less and less widely: 1, then 0, then 1/3, then 2/9. After many hits the starting base is forgotten, and two random bases are the same one time in four.

The probability that a site hit $k$ times shows a difference is $1 - s_k$: 1, 2/3, 7/9, 20/27, ... for $k = 1, 2, 3, 4$, which approaches $3/4$. If the number of hits per site is [[Poisson Distribution|Poisson]] with mean $d$ (substitutions occurring at a constant rate along the path), averaging over $k$ gives

$$E[p] = \sum_{k \ge 0} e^{-d}\frac{d^k}{k!}\,(1 - s_k) = \tfrac34\left(1 - e^{-4d/3}\right),$$

because $\sum_k e^{-d} d^k (-1/3)^k / k! = e^{-d}e^{-d/3}$. This is the Jukes-Cantor relation; inverting it gives the corrected distance ([[Jukes-Cantor Model]], where it is derived from a rate matrix).

> [!tip] In plain words
> Average over all the possible numbers of hits, each weighted by its probability. The result first follows $d$, then flattens below 75 %, because hits on the same site hide one another. With $d = 1$, about 55 % of the sites are expected to differ.

### Saturation

![[jukes-cantor-saturation.svg]]

*From [[Molecular Evolution]]: expected p against the true distance d under equal rates.*

For small $d$, $E[p] \approx d$: hits rarely fall twice on one site. As $d$ grows, $p$ bends toward $3/4$, the proportion of differences between two unrelated random sequences with equal base frequencies. Beyond about $d \approx 1$, large changes in $d$ produce small changes in $p$: the sequences are **saturated**, and the corrected distance becomes very noisy, then undefined at $p \ge 3/4$.[^yang]

### Why trees need corrected distances

Expected substitution counts add along a path: if the path A → B has length 0.3 and B → C has length 0.4, the expected number of substitutions from A to C is 0.7. The p-distances do not add: $E[p]$ is 0.247 and 0.310 for the two segments but only 0.455 for the whole path, not 0.557 (computed below). A tree built from p-distances therefore shortens long paths relative to short ones, which can change its topology ([[Additive Phylogeny]]).[^compeau][^fels]

## Advanced (L3)

- **Model choice.** The equal-rates correction is the simplest; real data show transition bias ([[Kimura Two-Parameter Model]]), unequal base composition and rate variation among sites, each of which changes the relation between $p$ and $d$ ([[Nucleotide Substitution Model]]).[^yang]
- **Rate variation hides even more.** Fast sites saturate first while slow sites barely change, so a single-rate correction still underestimates $d$; gamma-distributed rates give larger corrections ([[Among-Site Rate Variation]]).[^yang]
- **Variance grows with distance.** The correction amplifies the sampling error of $p$, as the delta-method variance in [[Molecular Evolution#Mathematical representation]] shows; this is why weighted least-squares methods fit trees to distances with weights that decrease as distances grow.[^fels]
- **Distance from alignment.** All of this assumes a correct alignment; misaligned regions add spurious differences and inflate $p$.

## Mathematical representation

- **Data**: aligned sequences $x, y$ of length $L$; compared sites $S = \{i : x_i, y_i \in \{A, C, G, T\}\}$, $n = |S|$; differences $n_d = |\{i \in S : x_i \neq y_i\}|$.
- **p-distance**: $\hat p = n_d/n$, with $\operatorname{Var}(\hat p) = p(1 - p)/n$ for independent sites.
- **Evolutionary distance**: $d = $ expected substitutions per site along the path; with rate $r$ per lineage and divergence time $t$, $d = 2rt$.
- **Hits**: $K \sim \text{Poisson}(d)$ per site; $P(\text{differ} \mid K = k) = 1 - s_k = \tfrac34\left(1 - (-\tfrac13)^k\right)$; $E[p] = \tfrac34(1 - e^{-4d/3}) < d$ for $d > 0$.
- **Additivity**: a distance $D$ is **additive** for a tree $T$ with lengths $\ell$ if $D(i, j) = \sum_{e \in \text{path}(i,j)} \ell(e)$ for all leaves; $d$ is additive by construction, $E[p]$ is not, since $p(d)$ is strictly concave.

## Computational representation

p-distances on an invented alignment, with both gap conventions:

```python
ALN = {  # invented alignment, 30 columns; '-' gap, 'N' unknown base
    "s1": "ATGGCTAAGCTTGCAGGATCCGTTAGCAAT",
    "s2": "ATGGCCAAGCTAGCAGGTTCCGTTAGCGAT",
    "s3": "ATGACCAAACTAGC--GTTCAGTAAGCGAT",
    "s4": "ATAACGAAACTGGCTGGTTCAGTCAACGNT",
}
BASES = set("ACGT")

def p_distance(x: str, y: str, columns=None) -> tuple:
    """(differences, compared sites, p) over columns where both sequences have a base."""
    cols = range(len(x)) if columns is None else columns
    pairs = [(x[i], y[i]) for i in cols if x[i] in BASES and y[i] in BASES]
    diffs = sum(a != b for a, b in pairs)
    return diffs, len(pairs), round(diffs / len(pairs), 4)

names = list(ALN)
complete = [i for i in range(30) if all(s[i] in BASES for s in ALN.values())]
print("complete deletion keeps", len(complete), "columns")
for a in range(4):
    for b in range(a + 1, 4):
        x, y = ALN[names[a]], ALN[names[b]]
        print(names[a], names[b], "pairwise:", p_distance(x, y), "complete:", p_distance(x, y, complete))
```

Output:

```text
complete deletion keeps 27 columns
s1 s2 pairwise: (4, 30, 0.1333) complete: (4, 27, 0.1481)
s1 s3 pairwise: (8, 28, 0.2857) complete: (8, 27, 0.2963)
s1 s4 pairwise: (11, 29, 0.3793) complete: (10, 27, 0.3704)
s2 s3 pairwise: (4, 28, 0.1429) complete: (4, 27, 0.1481)
s2 s4 pairwise: (9, 29, 0.3103) complete: (8, 27, 0.2963)
s3 s4 pairwise: (5, 27, 0.1852) complete: (5, 27, 0.1852)
```

The hit recurrence in exact fractions, and the Poisson average against the closed form:

```python
from fractions import Fraction
from math import exp, factorial, log

def p_differ_after(k: int) -> Fraction:
    """P(site differs after k hits), each hit replacing the base by one of the 3 others at random."""
    same = Fraction(1)
    for _ in range(k):
        same = (1 - same) / 3      # only a differing site can return, with probability 1/3
    return 1 - same

print([str(p_differ_after(k)) for k in range(6)])

def expected_p(d: float, kmax: int = 80) -> float:
    """E[p] when the number of hits per site is Poisson with mean d."""
    return sum(exp(-d) * d ** k / factorial(k) * float(p_differ_after(k)) for k in range(kmax))

for d in (0.1, 0.5, 1.0, 2.0, 5.0):
    print(d, round(expected_p(d), 4), round(0.75 * (1 - exp(-4 * d / 3)), 4))
```

Output:

```text
['0', '1', '2/3', '7/9', '20/27', '61/81']
0.1 0.0936 0.0936
0.5 0.3649 0.3649
1.0 0.5523 0.5523
2.0 0.6979 0.6979
5.0 0.749 0.749
```

A simulation of $10^5$ site histories at $d = 0.75$, tallied by number of hits:

```python
import random
random.seed(7)

def poisson(lam: float) -> int:
    """Poisson draw by multiplying uniforms (Knuth), fine for small lam."""
    limit, k, prod_u = exp(-lam), 0, random.random()
    while prod_u > limit:
        k += 1
        prod_u *= random.random()
    return k

def follow_path(base: str, hits: int) -> str:
    for _ in range(hits):
        base = random.choice([b for b in "ACGT" if b != base])
    return base

d, n_sites = 0.75, 100_000
tally, total_hits = {}, 0                     # hits -> [sites, sites that differ]
for _ in range(n_sites):
    start = random.choice("ACGT")
    k = poisson(d)
    total_hits += k
    row = tally.setdefault(min(k, 4), [0, 0])
    row[0] += 1
    row[1] += follow_path(start, k) != start
observed = sum(row[1] for row in tally.values())
for k in sorted(tally):
    sites, differ = tally[k]
    label = f"{k}+" if k == 4 else str(k)
    print(label, sites, round(differ / sites, 3), round(float(p_differ_after(k)), 3) if k < 4 else "")
print("substitutions:", total_hits, " observed differences:", observed)
print("p =", observed / n_sites, " theory", round(expected_p(d), 4), " d =", total_hits / n_sites)
```

Output:

```text
0 47435 0.0 0.0
1 35286 1.0 1.0
2 13265 0.667 0.667
3 3279 0.773 0.778
4+ 735 0.765 
substitutions: 74711  observed differences: 47227
p = 0.47227  theory 0.4741  d = 0.74711
```

About 74,700 substitutions left 47,200 visible differences: $p = 0.47$ for $d = 0.75$. Non-additivity of $E[p]$ along a path of lengths 0.3 and 0.4:

```python
def jc_p(d: float) -> float:
    """Expected p-distance at distance d (the closed form checked above)."""
    return 0.75 * (1 - exp(-4 * d / 3))

a, b = 0.3, 0.4
print(round(jc_p(a), 4), round(jc_p(b), 4), round(jc_p(a) + jc_p(b), 4), round(jc_p(a + b), 4))
```

Output:

```text
0.2473 0.31 0.5573 0.4551
```

## Worked example

> [!example] s1 against s3 in the invented alignment
> 1. **Columns.** s3 has gaps at columns 15-16 (1-based), so pairwise deletion compares 28 sites.
> 2. **Differences.** 8 of them differ: $p = 8/28 = 0.286$. With complete deletion (27 columns, also dropping the `N` of s4) $p = 8/27 = 0.296$.
> 3. **Sampling error.** $\sqrt{0.286 \times 0.714/28} = 0.085$: with 28 sites, $p$ is known only to about $\pm 0.17$ (two standard errors).
> 4. **Correction.** Under equal rates, $\hat d = -\tfrac34 \ln(1 - \tfrac43 \times 0.286) = 0.36$ substitutions per site: about 25 % more than $p$ ([[Jukes-Cantor Model]]).
> 5. **Interpretation.** The sequences differ at 29 % of sites, but about 0.36 substitutions per site occurred on the path, 0.18 per lineage if both evolved at the same rate.

## Common misconceptions

> [!warning] "The p-distance is the amount of evolution"
> It is a lower bound. Every multiple, parallel or back substitution at one site is undercounted ([[#Multiple hits]]).[^yang]

> [!warning] "Twice the p-distance means twice the divergence"
> $p$ is a concave function of $d$: going from $p = 0.25$ to $p = 0.5$ corresponds to $d = 0.30$ to $d = 0.82$ under equal rates, almost three times more evolution.

> [!warning] "Sequences 75 % different are very divergent, so their distance is large and informative"
> Under equal rates, 75 % is what unrelated random sequences show: the corrected distance is infinite and the data say nothing about $d$. Near saturation, distances are unreliable.

> [!warning] "90 % identity means 10 % substitutions on each lineage"
> The distance is measured along the whole path: substitutions on both lineages add up. With equal rates, each lineage carries half of $d$, and $d$ itself exceeds $p$.

## Exercises

> [!question] Exercise 1 (L2)
> Compute by hand the p-distance between `ACGT-AGGTC` and `ACCTAAGNTA` with pairwise deletion. How many sites are compared?

> [!success]- Solution
> Column 5 has a gap and column 8 an `N`: 8 sites compared. They differ at columns 3 (G/C) and 10 (C/A): $p = 2/8 = 0.25$.

> [!question] Exercise 2 (L2)
> With each hit choosing one of the three other bases at random, list all equally likely two-hit histories starting from A and check that 2/3 of them end on a base other than A.

> [!success]- Solution
> The first hit gives C, G or T (3 cases); the second gives one of the three bases different from the current one (3 cases): 9 histories. From C, the second hit returns to A in 1 case out of 3; the same holds from G and T. So 3 of 9 histories end on A and $6/9 = 2/3$ end elsewhere, as $1 - s_2 = 2/3$.

> [!question] Exercise 3 (L2, Python)
> Using `p_distance`, `ALN` and `complete`, build the full 4 × 4 p-distance matrix with complete deletion and identify the closest and the most distant pair.

> [!success]- Solution
> ```python
> matrix = [[p_distance(ALN[a], ALN[b], complete)[2] for b in names] for a in names]
> for name, row in zip(names, matrix):
>     print(name, row)
> # s1 [0.0, 0.1481, 0.2963, 0.3704]
> # s2 [0.1481, 0.0, 0.1481, 0.2963]
> # s3 [0.2963, 0.1481, 0.0, 0.1852]
> # s4 [0.3704, 0.2963, 0.1852, 0.0]
> ```
>
> s1-s2 and s2-s3 tie as the closest pairs (4 differences in 27 sites), s1-s4 is the most distant. With so few sites, ties and sampling error make the resulting tree fragile.

> [!question] Exercise 4 (L3)
> A tree has a path of three branches of lengths 0.2, 0.2 and 0.2. Compare the p-distance between the end leaves with the sum of the p-distances of the three branches. What happens to a long path relative to a short one when a tree is built from p-distances?

> [!success]- Solution
> $E[p](0.2) = 0.75(1 - e^{-0.2667}) = 0.176$, so the three branches sum to 0.528, but $E[p](0.6) = 0.75(1 - e^{-0.8}) = 0.413$. The long path looks 22 % shorter than the sum of its parts. Distance methods fit branch lengths to these values, so long branches are shortened relative to short ones, which can alter the topology; corrected distances restore additivity (when the model is right).

> [!question] Exercise 5 (L3, Python)
> With infinitely many possible states, a site that has been hit never returns to its original state. Show that this gives the **Poisson correction** $d = -\ln(1 - p)$, and compare it with the four-state correction $-\tfrac34\ln(1 - \tfrac43p)$ for $p = 0.1, 0.3, 0.5, 0.7$.

> [!success]- Solution
> With Poisson hits of mean $d$, a site differs iff it was hit at least once: $p = 1 - e^{-d}$, so $d = -\ln(1 - p)$.
>
> ```python
> for p in (0.1, 0.3, 0.5, 0.7):
>     print(p, round(-log(1 - p), 4), round(-0.75 * log(1 - 4 * p / 3), 4))
> # 0.1 0.1054 0.1073
> # 0.3 0.3567 0.3831
> # 0.5 0.6931 0.824
> # 0.7 1.204 2.031
> ```
>
> With four states, back and convergent substitutions are frequent, so the correction is larger, and much larger near saturation. With 20 amino acids, returns are rarer and the Poisson correction is closer to the truth ([[Protein Substitution Model]]).

> [!question] Exercise 6 (L3)
> Two unrelated sequences are drawn independently with base frequencies $\pi = (\pi_A, \pi_C, \pi_G, \pi_T)$. Show that the expected p-distance is $1 - \sum_i \pi_i^2$ and compute it for $\pi = (0.1, 0.4, 0.4, 0.1)$. What does this mean for the equal-rates correction applied to GC-rich genomes?

> [!success]- Solution
> Two independent sites agree with probability $\sum_i \pi_i^2$, so $E[p] = 1 - \sum_i \pi_i^2 = 1 - (0.01 + 0.16 + 0.16 + 0.01) = 0.66$. Saturation is reached at 0.66, not 0.75: a GC-rich pair at $p = 0.6$ is almost saturated, while the equal-rates formula still treats it as moderately divergent and underestimates $d$. Models with unequal base frequencies (F81 and beyond, [[Nucleotide Substitution Model]]) take this into account.

## Mastery checklist

- [ ] 1 Recognized: I can define the p-distance and the evolutionary distance $d$ and say which one is larger.
- [ ] 2 Understood: I can explain multiple, parallel and back substitutions, saturation at 3/4, and why additivity requires corrected distances.
- [ ] 3 Practiced: I can compute p-distance matrices with both gap conventions and derive $E[p] = \tfrac34(1 - e^{-4d/3})$ from the hit recurrence.
- [ ] 4 Applied: in [[08-phylogenetic-engine]], I compute distance matrices from a real alignment and compare trees built from p and from corrected distances.
- [ ] 5 Explained: I can teach why distances near saturation are unreliable and how composition, transition bias and rate variation change the correction.

## References

[^yang]: [[Molecular Evolution (Yang)]], distance between two sequences: proportion of differences, multiple hits and model-based corrections, rate variation among sites.
[^fels]: [[Inferring Phylogenies (Felsenstein)]], distance matrix methods and the correction of distances for multiple substitutions; chapter numbers not verified.
[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "Which Animal Gave Us SARS?" (distance matrices, additive matrices and distance-based phylogeny).
[^durbin]: [[Biological Sequence Analysis (Durbin)]], ch. 7 "Building phylogenetic trees" (distance methods).
