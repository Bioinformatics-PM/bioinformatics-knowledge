---
aliases:
  - π
  - Nucleotide Diversity π
  - Average Pairwise Differences
  - Sequence Diversity
  - Diversité nucléotidique
tags:
  - type/concept
  - domain/bioinformatics
  - domain/biology
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Heterozygosity]]"
  - "[[Allele Frequency]]"
  - "[[Single Nucleotide Polymorphism]]"
  - "[[Multiple Sequence Alignment]]"
  - "[[Hamming Distance]]"
  - "[[Genetic Drift]]"
related:
  - "[[Watterson Estimator]]"
  - "[[Tajima's D]]"
  - "[[Site Frequency Spectrum]]"
  - "[[Coalescent Theory]]"
  - "[[Infinite Sites Model]]"
  - "[[Effective Population Size]]"
  - "[[Mutation Rate]]"
  - "[[Fixation Index]]"
  - "[[Linkage Disequilibrium]]"
  - "[[Selection Scan]]"
  - "[[VCF Format]]"
  - "[[Missing Data]]"
projects:
  - "[[07-evolution-simulator]]"
sources:
  - "[[Nei 1979 - Mathematical Model for Studying Genetic Variation in Terms of Restriction Endonucleases]]"
  - "[[Principles of Population Genetics (Hartl)]]"
  - "[[Nei 1978 - Estimation of Average Heterozygosity and Genetic Distance from a Small Number of Individuals]]"
  - "[[Watterson 1975 - On the Number of Segregating Sites in Genetical Models Without Recombination]]"
---

# Nucleotide Diversity

> [!abstract]
> Nucleotide diversity $\pi$ is the average number of differences per site between two sequences drawn at random from a population: heterozygosity carried to the level of DNA sequence, and usually the first number computed from a population sample of genomes.

## Definition

**Nucleotide diversity** ($\pi$) is the average number of nucleotide differences per site between two sequences chosen at random from a population. Nei and Li introduced it in 1979 as the measure of polymorphism within a population at the nucleotide level.[^neili] From $n$ aligned sequences of $L$ comparable sites, it is estimated by averaging the differences of all $\binom{n}{2}$ pairs and dividing by $L$. The same number is the sum over sites of the per-site expected [[Heterozygosity]], divided by $L$ (proof in the Mathematical representation).

## Why it matters

- **One diversity number per site.** $\pi$ summarizes the variation of a gene, a genomic window or a whole genome on a scale comparable between populations, genes and species, as long as the same kind of sites is compared. Under the neutral model at equilibrium its expectation is $\theta = 4N_e\mu$,[^hartl] which ties it to the [[Effective Population Size]] and the [[Mutation Rate]].
- **Neutrality tests.** Comparing $\pi$ with Watterson's $\theta_W$, built from the number of segregating sites, is the basis of tests that compare two estimators of $\theta$ ([[Tajima's D]]).[^watterson] Windowed $\pi$ along the genome is one of the statistics of a [[Selection Scan]].
- **A real computation on real files.** A [[VCF Format|VCF]] lists variant sites only. The denominator of $\pi$ needs the **callable** sites of the region, monomorphic ones included and filtered ones excluded, and missing genotypes change the number of copies at each site ([[Missing Data]]). Getting these right matters more than any formula.
- **The bridge to differentiation.** The same average taken between two populations gives $d_{XY}$; comparing diversity within and between populations gives $F_{ST}$ ([[Fixation Index]]).

## Core (L2)

### Counting differences between pairs

Five invented sequences of one 20 bp region; `*` marks the four segregating sites (positions 4, 10, 14, 16):

```text
s1  ATGCATTACGGATCCATGAA
s2  ATGCATTACGGATCCGTGAA
s3  ATGTATTACGGATCCGTGAA
s4  ATGCATTACCGATCCATGAA
s5  ATGTATTACGGATTCGTGAA
       *     *   * *
```

Pairwise differences (the [[Hamming Distance]] of each pair):

| | s2 | s3 | s4 | s5 |
|---|---:|---:|---:|---:|
| **s1** | 1 | 2 | 1 | 3 |
| **s2** | | 1 | 2 | 2 |
| **s3** | | | 3 | 1 |
| **s4** | | | | 4 |

The 10 pairs total 20 differences, 2 per pair on average, so $\pi = 2/20 = 0.1$ per site.

### The same number, site by site

At a site where one allele is carried by $k$ of the $n$ sequences, $k(n-k)$ of the $\binom{n}{2}$ pairs differ. For the alignment above:

| Site | Minor allele copies $k$ | Differing pairs $k(5-k)$ | Fraction of pairs |
|---|---:|---:|---:|
| 4 | 2 (T) | 6 | 0.6 |
| 10 | 1 (C) | 4 | 0.4 |
| 14 | 1 (T) | 4 | 0.4 |
| 16 | 2 (A) | 6 | 0.6 |
| sum | | | 2.0 |

$2.0/20 = 0.1$ again. This form needs only the allele counts at each site, not which copies sit together on a chromosome: unphased genotypes are enough, so $\pi$ is computed directly from a VCF without [[Haplotype Phasing]].

### Units and denominators

- **Per site** (this note) or **per sequence**: the mean number of differences between two copies of the whole region is $\pi L$. Always state which.
- **The denominator is the callable length**: the sites where a difference could have been seen. Dividing by the window length when part of it failed coverage filters underestimates $\pi$; dividing by the number of variant sites gives a meaningless number, about $L/S$ times too large (Computational representation).
- **Comparable sites**: coding and noncoding sites, or SNP-array and sequencing data, are not interchangeable. An array assays preselected polymorphic sites, so it cannot give a per-site $\pi$ at all.

### What sets the value

Mutation creates differences; [[Genetic Drift]] removes them, so in a population of $N$ diploids without new mutations, expected per-site heterozygosity, and hence $\pi$, decays by the factor $1 - 1/2N$ per generation ([[Heterozygosity#Advanced (L3)]]). The balance between the two sets the neutral expectation $\theta = 4N_e\mu$.[^hartl] A $\pi$ value therefore measures the product of effective size and mutation rate, not either one alone.

## Advanced (L3)

- **Why $E[\pi] = 4N_e\mu$.** Under the neutral [[Infinite Sites Model]], two sequences differ at the mutations that occurred on either of their two lineages since their most recent common ancestor ([[Coalescent Theory]]). The expected time back to that ancestor is $2N_e$ generations for two copies in a diploid population, so the two lineages total $4N_e$ generations, each accumulating $\mu$ mutations per site per generation.[^hartl]
- **Frequency weighting.** A site with $k$ copies among $n$ contributes $k(n-k)/\binom{n}{2}$: a singleton gives $2/n$, a variant at half frequency $n/(2(n-1))$, about $1/2$. Watterson's estimator $\theta_W = S/a_n$, with $S$ the number of segregating sites and $a_n = \sum_{i=1}^{n-1} 1/i$, counts every segregating site equally.[^watterson] Both estimate $\theta$ under the neutral model; an excess of rare variants (after population growth, for instance) pulls $\pi$ below $\theta_W$, an excess of intermediate ones pushes it above, which is what [[Tajima's D]] measures from the [[Site Frequency Spectrum]] (Exercise 5).
- **Precision comes from independent regions.** All sites of a non-recombining region share one genealogy, so their differences are not independent: a lineage pair that happens to coalesce recently has few differences at every site. Adding sites of the same region refines the estimate of that one genealogy; averaging over many regions separated by recombination averages over genealogies ([[Linkage Disequilibrium]]).
- **Between populations.** For one sequence from $X$ and one from $Y$, the mean number of differences per site is $d_{XY}$. Independent drift in each population leaves its expectation unchanged while it erodes diversity within each (the simulation below gives $\pi = 0.00126$ and $0.00351$ within, $d_{XY} = 0.00366$ between, against $0.00368$ in the ancestor). The deficit of within- relative to between-population diversity is the sequence form of $F_{ST} = 1 - \pi_{\text{within}}/d_{XY}$ ([[Fixation Index]]).
- **One genome is a sample of two copies.** The proportion of callable sites at which a diploid individual is heterozygous estimates $\pi$ from its two copies alone ([[Heterozygosity#Core (L2)]]), provided its callable sites are counted.

## Mathematical representation

- **Data.** Sequences $x_1, \dots, x_n$ aligned over $L$ comparable sites; $d_{ij} = \#\{s : x_{is} \ne x_{js}\}$ the number of differences of pair $(i, j)$.
- **Pairwise estimator.**[^neili]
$$\hat\pi = \frac{1}{L}\binom{n}{2}^{-1}\sum_{i<j} d_{ij}.$$
  > [!tip] In plain words
  > Compare every pair of sequences, count the differences, take the average over the pairs, then divide by the length. With 3 sequences whose pairs differ by 2, 3 and 4 sites out of 1,000, $\hat\pi = 3/1000 = 0.003$.
- **Site form.** Writing $c_{sa}$ for the number of sequences carrying allele $a$ at site $s$, exchanging the two sums $\sum_{i<j}\sum_s = \sum_s\sum_{i<j}$ gives
$$\hat\pi = \frac{1}{L}\sum_{s=1}^{L}\left[1 - \binom{n}{2}^{-1}\sum_a \binom{c_{sa}}{2}\right] = \frac{1}{L}\sum_{s=1}^{L}\frac{n}{n-1}\left(1 - \sum_a \hat p_{sa}^2\right),$$
with $\hat p_{sa} = c_{sa}/n$. For a biallelic site with $k_s$ copies of one allele, the bracket is $k_s(n - k_s)/\binom{n}{2} = 2k_s(n-k_s)/(n(n-1))$.
  > [!tip] In plain words
  > The same average, computed site by site: at each site, 1 minus the chance that two different sequences of the sample carry the same allele. With 2 A and 2 G among 4 sequences, 4 pairs out of 6 differ.
- **Population quantity.** $\pi = \frac{1}{L}\sum_s H_s$ with $H_s = 1 - \sum_a p_{sa}^2$, the expected heterozygosity of site $s$. The factor $n/(n-1)$ is Nei's small-sample correction, which makes each site term unbiased ([[Heterozygosity#Mathematical representation]];[^nei78] Exercise 4).
- **Neutral expectation.** $E[\hat\pi] = \theta = 4N_e\mu$, $\mu$ per site per generation.[^hartl]
- **Between populations.** For biallelic sites with frequencies $p_s^X$ and $p_s^Y$: $d_{XY} = \frac{1}{L}\sum_s \left[p_s^X(1 - p_s^Y) + p_s^Y(1 - p_s^X)\right]$.
- **Drift.** Without mutation, $E[\pi_t] = \pi_0(1 - 1/2N)^t$.

## Computational representation

The two forms on the toy alignment, standard library only:

```python
from itertools import combinations
from math import comb

# Invented alignment: 5 sequences of the same 20-bp region, no gaps.
ALIGNMENT = [
    "ATGCATTACGGATCCATGAA",
    "ATGCATTACGGATCCGTGAA",
    "ATGTATTACGGATCCGTGAA",
    "ATGCATTACCGATCCATGAA",
    "ATGTATTACGGATTCGTGAA",
]


def pairwise_pi(seqs: list[str]) -> float:
    """Mean number of differences per site over all pairs of sequences."""
    length = len(seqs[0])
    diffs = [sum(a != b for a, b in zip(s, t)) for s, t in combinations(seqs, 2)]
    return sum(diffs) / len(diffs) / length


def site_pi(seqs: list[str]) -> float:
    """Same quantity column by column: the fraction of pairs that differ, summed over sites."""
    n, length = len(seqs), len(seqs[0])
    total = 0.0
    for column in zip(*seqs):
        same_pairs = sum(comb(column.count(b), 2) for b in set(column))
        total += 1 - same_pairs / comb(n, 2)
    return total / length


segregating = [i + 1 for i, col in enumerate(zip(*ALIGNMENT)) if len(set(col)) > 1]
print("segregating sites:", segregating)
print([sum(a != b for a, b in zip(s, t)) for s, t in combinations(ALIGNMENT, 2)])
print(round(pairwise_pi(ALIGNMENT), 4), round(site_pi(ALIGNMENT), 4))
```

```text
segregating sites: [4, 10, 14, 16]
[1, 2, 1, 3, 1, 2, 2, 3, 1, 4]
0.1 0.1
```

Pairwise comparison costs $O(n^2L)$; the site form costs $O(nL)$ and is the one used on genome data. A genotype pipeline looks like this:

```mermaid
flowchart LR
    V["VCF: genotypes<br/>at variant sites"] --> K["per site: alternative copies k,<br/>called copies c"]
    B["callable-sites mask<br/>(coverage, quality filters)"] --> D["denominator: callable<br/>sites in the window"]
    K --> P["per-site term<br/>2k(c-k) / c(c-1)"]
    P --> W["sum over the window"]
    W --> R["π = sum / callable sites"]
    D --> R
```

With NumPy on invented genotypes: two populations of 50 and 1,000 diploids drift for 100 generations from the same ancestor, then 20 individuals of each are sampled with 2 % missing calls.

```python
import numpy as np


def allele_counts(G: np.ndarray) -> tuple[np.ndarray, np.ndarray]:
    """Alternative-allele copies k and called copies c per site; G is 0/1/2, -1 = missing."""
    called = G >= 0
    return np.where(called, G, 0).sum(axis=0), 2 * called.sum(axis=0)


def pi_from_genotypes(G: np.ndarray, n_callable: int) -> float:
    """Nucleotide diversity of a region from unphased diploid genotypes at its variant sites.

    n_callable: sites of the region that passed filters, monomorphic ones included.
    """
    k, c = allele_counts(G)
    ok = c >= 2
    per_site = 2 * k[ok] * (c[ok] - k[ok]) / (c[ok] * (c[ok] - 1))
    return per_site.sum() / n_callable


rng = np.random.default_rng(95)
L, m, t, n = 100_000, 1_000, 100, 20      # callable sites, ancestral SNPs, generations, sampled diploids
p0 = rng.uniform(0.05, 0.95, size=m)      # invented ancestral allele frequencies
pi0 = (2 * p0 * (1 - p0)).sum() / L
print("ancestral pi:", round(pi0, 6))

samples = {}
for N in (50, 1000):                      # two populations of N diploids split from the same ancestor
    p = p0.copy()
    for _ in range(t):
        p = rng.binomial(2 * N, p) / (2 * N)          # Wright-Fisher drift, no new mutation
    G = rng.binomial(2, p, size=(n, m))               # n individuals at Hardy-Weinberg proportions
    G[rng.random(G.shape) < 0.02] = -1                # 2 % missing calls
    samples[N] = G
    k, c = allele_counts(G)
    print(f"N={N}: pi={pi_from_genotypes(G, L):.6f} expected {pi0 * (1 - 1 / (2 * N)) ** t:.6f}",
          f"segregating in sample: {((k > 0) & (k < c)).sum()}")

(k1, c1), (k2, c2) = allele_counts(samples[50]), allele_counts(samples[1000])
f1, f2 = k1 / c1, k2 / c2
print(f"d_xy = {(f1 * (1 - f2) + f2 * (1 - f1)).sum() / L:.6f}")
print(f"wrong denominator (variant sites only): {pi_from_genotypes(samples[1000], m):.3f}")
```

```text
ancestral pi: 0.003682
N=50: pi=0.001261 expected 0.001348 segregating in sample: 371
N=1000: pi=0.003510 expected 0.003503 segregating in sample: 968
d_xy = 0.003660
wrong denominator (variant sites only): 0.351
```

The small population lost about two thirds of its diversity and most of its segregating sites, close to $(1 - 1/100)^{100} = 0.37$; the large one kept 95 %. One replicate of drift scatters around the expectation, here by 6 % for $N = 50$. Dividing by the 1,000 variant sites instead of the 100,000 callable ones inflates $\pi$ a hundredfold.

## Worked example

> [!example] From a VCF window to $\pi$
> Invented data: 10 diploids (20 copies), a 5,000 bp window of which 400 bp fail the coverage filter, so 4,600 callable sites. The VCF holds 6 SNPs; at one of them 2 individuals are missing.
> 1. **Counts per site** $(k, c)$: (1, 20), (2, 20), (10, 20), (5, 20), (19, 20), (4, 16).
> 2. **Per-site terms** $2k(c - k)/(c(c-1))$: 0.1000, 0.1895, 0.5263, 0.3947, 0.1000, 0.4000. The site with $k = 19$ is a singleton for the other allele and counts like the first one: $\pi$ does not need to know which allele is ancestral.
> 3. **Sum**: 1.7105 expected differences between two random copies of the window.
> 4. **Divide by callable sites**: $\pi = 1.7105/4{,}600 = 3.72 \times 10^{-4}$ per site. Dividing by the window length gives $3.42 \times 10^{-4}$ (8 % too low); dividing by the 6 SNPs gives 0.285, a number with no meaning.
> 5. **Compare with $\theta_W$**: $S = 6$, $a_{20} = 3.548$, so $\theta_W = 6/3.548/4{,}600 = 3.68 \times 10^{-4}$, close to $\pi$ here.

## Common misconceptions

> [!warning] "$\pi$ is the proportion of polymorphic sites"
> The density of segregating sites $S/L$ counts a site once whether its minor allele is in one copy or in half of them, and it grows with sample size because a larger sample finds more rare variants ($E[S] = a_n\theta$).[^watterson] $\pi$ averages over pairs, so its expectation does not depend on $n$; more samples make it more precise, not larger.

> [!warning] "Divide by the window length, or by the number of SNPs"
> Divide by the sites where a difference could have been observed: callable, monomorphic included. A VCF without invariant sites and without a callable mask does not contain the denominator.

> [!warning] "High $\pi$ means a high mutation rate"
> At neutral equilibrium $\pi$ estimates $4N_e\mu$:[^hartl] a large population with a low mutation rate can have the same $\pi$ as a small one with a high rate. History matters too: a population that recently shrank keeps diversity from its larger past for a while (decay by $1 - 1/2N$ per generation).

> [!warning] "Diversity needs phased haplotypes"
> The site form uses only allele counts per site, so unphased genotypes suffice. Phase matters for haplotype statistics and [[Linkage Disequilibrium]], not for $\pi$.

## Exercises

> [!question] Exercise 1 (L2)
> Compute $\pi$ for four invented sequences, first from pairwise differences, then site by site:
> ```text
> s1  ACGTACGTAC
> s2  ACGTTCGTAC
> s3  ACCTTCGTAC
> s4  ACGTTCGTAA
> ```

> [!success]- Solution
> Pairs: s1-s2 1 (site 5), s1-s3 2 (sites 3, 5), s1-s4 2 (sites 5, 10), s2-s3 1, s2-s4 1, s3-s4 2. Total 9 over 6 pairs: 1.5 differences per pair, $\pi = 0.15$. Site by site: sites 3, 5 and 10 each carry a singleton, $k(n-k)/\binom{4}{2} = 3/6 = 0.5$; sum 1.5, divided by 10: 0.15.

> [!question] Exercise 2 (L2)
> In a sample of $n = 10$ sequences, compare the contribution to $\pi$ of a site with $k = 1$ and of a site with $k = 5$. Two regions each have 10 segregating sites, all singletons in the first and all at $k = 5$ in the second: compare their $S$ and their $\pi$.

> [!success]- Solution
> $k = 1$: $1 \times 9/45 = 0.2$; $k = 5$: $25/45 = 0.556$. Both regions have $S = 10$, but the sums are 2.0 and 5.56 expected differences: $\pi$ is 2.8 times larger in the second region. $S$ ignores frequencies, $\pi$ weights intermediate variants most; the contrast is what neutrality tests exploit ([[Tajima's D]]).

> [!question] Exercise 3 (L2)
> Two populations of one species have $\pi = 0.0012$ and $\pi = 0.0004$. (a) If both were at neutral equilibrium with the same mutation rate, what ratio of effective sizes would this imply? (b) Starting from the larger value, how many generations of drift alone in a population of 1,000 diploids would divide $\pi$ by 3?

> [!success]- Solution
> (a) $\pi = 4N_e\mu$ with equal $\mu$, so $N_e$ differs by a factor 3. (b) $(1 - 1/2000)^t = 1/3$ gives $t = \ln 3/(-\ln(1 - 1/2000)) \approx 2{,}197$ generations. Both readings fit the data: a long-term smaller population, or a recent decline. $\pi$ alone cannot tell them apart; the [[Site Frequency Spectrum]] and [[Demographic Inference]] can.

> [!question] Exercise 4 (L3)
> With $n$ sampled copies and $k \sim \mathrm{Binomial}(n, p)$ copies of an allele at a biallelic site ([[Binomial Distribution]]), show that the per-site term $k(n - k)/\binom{n}{2}$ is an unbiased estimator of $2p(1-p)$, and that the plug-in $2\hat p(1 - \hat p)$ is not.

> [!success]- Solution
> $E[k] = np$ and $E[k^2] = np(1-p) + n^2p^2$, so $E[k(n-k)] = n^2p - np(1-p) - n^2p^2 = n^2p(1-p) - np(1-p) = n(n-1)p(1-p)$. Dividing by $n(n-1)/2$ gives $2p(1-p)$. The plug-in is $2k(n-k)/n^2$, whose expectation is $\frac{n-1}{n}\,2p(1-p)$: biased downward by the factor $1 - 1/n$, which is Nei's correction.[^nei78]

> [!question] Exercise 5 (L3, Python)
> Implement Watterson's $\theta_W = S/a_n$ per site and compare it with $\pi$ on `ALIGNMENT` and on an invented alignment of 5 sequences whose 4 polymorphisms are all singletons. Which one has an excess of rare variants?

> [!success]- Solution
> ```python
> def watterson_per_site(seqs: list[str]) -> float:
>     """theta_W = S / a_n, per site."""
>     n, length = len(seqs), len(seqs[0])
>     S = sum(len(set(col)) > 1 for col in zip(*seqs))
>     return S / sum(1 / i for i in range(1, n)) / length
>
>
> # Invented: 5 sequences whose 4 polymorphisms are all singletons.
> SINGLETONS = [
>     "ATGCATTACGGATCCATGAA",
>     "ATGTATTACGGATCCATGAA",
>     "ATGCATTACCGATCCATGAA",
>     "ATGCATTACGGATTCATGAA",
>     "ATGCATTACGGATCCGTGAA",
> ]
> for name, aln in (("ALIGNMENT", ALIGNMENT), ("SINGLETONS", SINGLETONS)):
>     print(name, round(pairwise_pi(aln), 4), round(watterson_per_site(aln), 4))
> ```
> ```text
> ALIGNMENT 0.1 0.096
> SINGLETONS 0.08 0.096
> ```
> Both have $S = 4$ and $a_5 = 2.083$, so the same $\theta_W$. With two variants at $k = 2$, `ALIGNMENT` has $\pi > \theta_W$; with only singletons ($4 \times 0.4 = 1.6$ differences), `SINGLETONS` has $\pi < \theta_W$: the excess of rare variants is the pattern that gives a negative [[Tajima's D]].[^watterson]

## Mastery checklist

- [ ] 1 Recognized: I can define $\pi$ as the mean number of pairwise differences per site.
- [ ] 2 Understood: I can explain why the pairwise and site forms are equal, why the denominator is the callable length, and why $E[\pi] = 4N_e\mu$ under neutrality.
- [ ] 3 Practiced: I can compute $\pi$, $d_{XY}$ and $\theta_W$ by hand and from 0/1/2 genotypes with missing calls, and prove the unbiasedness of the site term.
- [ ] 4 Applied: I computed windowed $\pi$ from a real VCF with a callable-sites mask, or from the populations of [[07-evolution-simulator]], and compared it between populations.
- [ ] 5 Explained: I can explain what $\pi$ does and does not reveal about population size, mutation rate, history and selection, and how it differs from $\theta_W$.

## References

[^neili]: [[Nei 1979 - Mathematical Model for Studying Genetic Variation in Terms of Restriction Endonucleases]], *PNAS* 76(10):5269-5273.
[^hartl]: [[Principles of Population Genetics (Hartl)]], 4th ed. (2006), molecular population genetics and coalescent material: nucleotide diversity, the neutral expectation $\theta = 4N_e\mu$ and coalescence times.
[^nei78]: [[Nei 1978 - Estimation of Average Heterozygosity and Genetic Distance from a Small Number of Individuals]], *Genetics* 89(3):583-590.
[^watterson]: [[Watterson 1975 - On the Number of Segregating Sites in Genetical Models Without Recombination]], *Theoretical Population Biology* 7(2):256-276.
