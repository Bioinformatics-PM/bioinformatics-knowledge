---
aliases:
  - Jaccard Similarity
  - Jaccard Coefficient
  - Jaccard Distance
  - Intersection over Union
  - Indice de Jaccard
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - domain/mathematics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Set]]"
  - "[[K-mer]]"
  - "[[Distance Metric]]"
related:
  - "[[MinHash]]"
  - "[[Minimizer]]"
  - "[[Randomized Algorithm]]"
  - "[[Hash Function]]"
  - "[[Distance Matrix]]"
  - "[[Evolutionary Distance]]"
  - "[[Microbial Taxonomy]]"
  - "[[Metagenomics]]"
  - "[[Hamming Distance]]"
projects: []
sources:
  - "[[Modern Statistics for Modern Biology (Holmes)]]"
  - "[[Broder 1997 - On the Resemblance and Containment of Documents]]"
  - "[[Ondov 2016 - Mash - Fast Genome and Metagenome Distance Estimation Using MinHash]]"
  - "[[Kim 2014 - Towards a Taxonomic Coherence Between Average Nucleotide Identity and 16S rRNA Gene Sequence Similarity]]"
---

# Jaccard Index

> [!abstract]
> The Jaccard index of two sets is the size of their intersection divided by the size of their union: 1 for identical sets, 0 for disjoint ones; applied to the k-mer sets of two genomes and estimated from small MinHash sketches, it measures genome similarity at database scale.

## Definition

For finite sets $A$ and $B$, not both empty, the **Jaccard index** is
$$J(A, B) = \frac{\lvert A \cap B \rvert}{\lvert A \cup B \rvert} \in [0, 1],$$
and the **Jaccard distance** is $d_J = 1 - J$.[^holmes] For presence/absence vectors, with $a$ = features present in both, $b$ and $c$ = features present in only one, $J = a / (a + b + c)$: features absent from both are ignored, because co-occurrence is informative while co-absence usually is not.[^holmes] Broder called the same quantity the **resemblance** of two documents, each represented by its set of overlapping word sequences.[^broder]

> [!tip] In plain words
> Count what the two sets share (∩), and divide by the number of different elements found in at least one of them (∪). Two sets of 4 elements with 2 in common have 6 different elements: $J$ is 2/6, about 0.33.

## Why it matters

- **Genomes without alignment.** Represent each genome by its set of [[K-mer|k-mers]]; the Jaccard index of two sets measures how much sequence they share, with no alignment ([[Set]]).
- **At database scale.** Mash estimates $J$ from MinHash sketches of $s$ hashes per genome (default $s = 1000$, $k = 21$) and converts it into a Mash distance that tracks $1 - \text{ANI}$ (average nucleotide identity), with a root-mean-square error of 0.00274 on RefSeq genomes at default settings. Clustering RefSeq at Mash distance $\le 0.05$, about $\text{ANI} \ge 95\%$, approximates species.[^ondov] An ANI near 95-96% separates prokaryotic species in genome-wide surveys ([[Microbial Taxonomy]]).[^kim]
- **Presence/absence data.** Species lists of microbial communities, gene content of bacterial strains and sets of genes called in two analyses are compared by Jaccard rather than by a distance that rewards shared absences.[^holmes]
- **Sketches.** The whole MinHash family ([[MinHash]], [[Randomized Algorithm]]) exists because $J$ can be estimated from a fixed-size random sample of each set.[^broder]

## Core (L2)

### Computing it

Count the intersection and the union. For the invented 11-mers `ACGTTGCAAGT` and `ACGTTCCAAGT`, which differ by one substitution, the 3-mer sets have 9 elements each, share 6, and their union has 12: $J = 6/12 = 0.5$. One substitution destroys the up to $k$ k-mers that overlap it, so $J$ falls quickly as $k$ grows ([[Set#Core (L1)]]). Count **canonical** k-mers so that a genome and its reverse complement give the same set ([[K-mer]]).

### Properties

- $J(A, A) = 1$; $J(A, B) = 0$ exactly when $A \cap B = \emptyset$; $J$ is symmetric.
- $d_J = 1 - J$ is a metric (proof in Advanced), unlike many overlap scores ([[Distance Metric]]).
- **Size limits it.** Since $\lvert A \cap B \rvert \le \min(\lvert A \rvert, \lvert B \rvert)$ and $\lvert A \cup B \rvert \ge \max(\lvert A \rvert, \lvert B \rvert)$, $J \le \min/\max$ of the two sizes. A 50 kb phage found intact in a 5 Mb bacterial genome has $J \le 0.01$.
- **Containment** $C(A, B) = \lvert A \cap B \rvert / \lvert A \rvert$ asks instead how much of $A$ is inside $B$; it is asymmetric and suited to a small set inside a large one (a plasmid, a read set, a genome inside a metagenome).[^broder]
- **Fraction of the average set**: $\dfrac{2J}{1 + J} = \dfrac{2\lvert A \cap B \rvert}{\lvert A \rvert + \lvert B \rvert}$, the shared fraction relative to the mean size (derivation below), the quantity the Mash distance is built on.

### Jaccard or simple matching?

| Two sites (invented), 10 genera | Value |
|---|---|
| Present in both ($a$) | 2 |
| Present in one only ($b + c$) | 2 |
| Absent from both ($d$) | 6 |
| Jaccard $a/(a+b+c)$ | 0.5 |
| Simple matching $(a+d)/(a+b+c+d)$ | 0.8 |

The six shared absences make the sites look 80% similar under simple matching. Add 100 genera seen in neither site and simple matching rises to 0.98, while $J$ stays 0.5: Jaccard does not depend on how large the universe of possible features is.

## Advanced (L3)

```mermaid
flowchart LR
    G1["Genome A"] --> K1["canonical k-mers<br/>(k = 21)"] --> H1["hash each k-mer"] --> S1["keep the s smallest<br/>(sketch of A)"]
    G2["Genome B"] --> K2["canonical k-mers"] --> H2["hash each k-mer"] --> S2["keep the s smallest<br/>(sketch of B)"]
    S1 --> E["s smallest of the union:<br/>fraction in both = J estimate"]
    S2 --> E
    E --> M["Mash distance<br/>D = -ln(2J/(1+J)) / k"] --> A["≈ 1 - ANI"]
```

**Estimating $J$ from sketches.** With a random [[Hash Function]] $h$, the element of $A \cup B$ with the smallest hash is equally likely to be any element of the union, and it lies in both sets with probability $J$ ([[Set#Advanced (L3)]]). A **bottom-$s$ sketch** keeps the $s$ smallest hashes of each set; the $s$ smallest hashes of the union are a random sample of it, and the fraction of them present in both sketches estimates $J$ with a standard error of order $\sqrt{J(1 - J)/s}$, whatever the genome sizes.[^broder][^ondov] Comparing 1,000 numbers replaces comparing millions of k-mers ([[MinHash]]). Broder showed that resemblance needs only a fixed-size sketch, while containment needs one proportional to the set size.[^broder]

**From $J$ to a mutation distance.** Mash models two genomes as differing by random substitutions at a per-base rate $D$. A k-mer survives intact when none of its $k$ bases mutated, with probability $(1 - D)^k \approx e^{-kD}$. Setting that equal to the shared fraction $w = 2J/(1+J)$ gives the **Mash distance**[^ondov]
$$D = -\frac{1}{k} \ln \frac{2J}{1 + J}.$$

> [!tip] In plain words
> Turn $J$ into the share of k-mers that stayed intact, then ask which mutation rate per base leaves that share. The logarithm ln undoes the exponential, and dividing by $k$ goes back to one base. With $J = 0.5$ and $k = 21$, $D$ is about 0.019.

In the simulation below, both the exact and the sketched $J$ recover the observed substitution rate to within 0.0025. The approximation $D \approx 1 - \text{ANI}$ degrades for divergent genomes, where few k-mers survive and the variance of the estimate grows.[^ondov]

**Jaccard distance is a metric.** For one random hash, $1 - J(A, B) = P(\min h(A) \neq \min h(B))$. If $\min h(A) \neq \min h(C)$, then $\min h(B)$ differs from at least one of them, so by the union bound $1 - J(A, C) \le (1 - J(A, B)) + (1 - J(B, C))$: the triangle inequality. The other axioms are immediate.

## Mathematical representation

- $J(A, B) = \lvert A \cap B \rvert / \lvert A \cup B \rvert$, $\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert$ (inclusion-exclusion).
- **Binary vectors** $x, y \in \{0, 1\}^m$: $a = \sum_i x_i y_i$, $b + c = \sum_i [x_i \ne y_i]$, $J = a/(a + b + c)$, and $d_J = (b + c)/(a + b + c)$ is the [[Hamming Distance]] divided by the number of positions present in either vector.
- **Shared fraction of the mean.** If $\lvert A \rvert = \lvert B \rvert = N$ and $\lvert A \cap B \rvert = wN$, then $J = wN/(2N - wN) = w/(2 - w)$, so $w = 2J/(1 + J)$; in general $2J/(1+J) = 2\lvert A \cap B \rvert/(\lvert A \rvert + \lvert B \rvert)$.
- **Mash model**: $w = e^{-kD}$, hence $J = e^{-kD}/(2 - e^{-kD})$ and $D = -\frac1k \ln \frac{2J}{1+J}$.[^ondov]
- **Containment**: $C(A, B) = \lvert A \cap B \rvert / \lvert A \rvert$; $J = \dfrac{C(A,B)\lvert A \rvert}{\lvert A \rvert + \lvert B \rvert - C(A,B)\lvert A \rvert}$.
- **Bottom-$s$ estimator**: with $\mathrm{bot}_s$ the $s$ smallest hash values, $\hat J = \lvert \mathrm{bot}_s(h(A) \cup h(B)) \cap h(A) \cap h(B) \rvert / s$.

## Computational representation

Python sets do the exact computation; a seeded hash (here BLAKE2b with a fixed key, identical on every machine) builds reproducible sketches ([[Hash Function]]).

```python
import math, random, hashlib

def jaccard(a: set, b: set) -> float:
    if not a and not b:
        raise ValueError("J is undefined for two empty sets")
    return len(a & b) / len(a | b)

def containment(a: set, b: set) -> float:
    """Fraction of a found in b (asymmetric)."""
    return len(a & b) / len(a)

def kmer_set(seq: str, k: int) -> set:
    return {seq[i:i + k] for i in range(len(seq) - k + 1)}

s1, s2 = "ACGTTGCAAGT", "ACGTTCCAAGT"          # invented, one substitution
A, B = kmer_set(s1, 3), kmer_set(s2, 3)
print(len(A), len(B), len(A & B), len(A | B), round(jaccard(A, B), 3))
J = jaccard(A, B)
print(round(2 * J / (1 + J), 3), round(2 * len(A & B) / (len(A) + len(B)), 3))

small, big = kmer_set("ACGTTGCA", 3), kmer_set("ACGTTGCA" + "TTAGGCATCGATCCGA", 3)
print(round(jaccard(small, big), 3), containment(small, big), round(containment(big, small), 3))

x = [1, 1, 0, 1, 0, 0, 0, 0, 0, 0]    # invented presence/absence of 10 genera, 2 sites
y = [1, 0, 1, 1, 0, 0, 0, 0, 0, 0]
a = sum(u and v for u, v in zip(x, y)); bc = sum(u != v for u, v in zip(x, y))
d = sum((not u) and (not v) for u, v in zip(x, y))
print(a, bc, d, round(a / (a + bc), 3), (a + d) / len(x))

def h(kmer: str) -> int:
    """Seeded 64-bit hash, identical on every machine (unlike Python's hash)."""
    return int.from_bytes(hashlib.blake2b(kmer.encode(), digest_size=8, key=b"seed1").digest(), "big")

def bottom_sketch(kset: set, s: int) -> set:
    return set(sorted(h(km) for km in kset)[:s])

def sketch_jaccard(sa: set, sb: set, s: int) -> float:
    union_bottom = set(sorted(sa | sb)[:s])          # the s smallest hashes of the union
    return len(union_bottom & sa & sb) / len(union_bottom)

def mash_distance(j: float, k: int) -> float:
    return -math.log(2 * j / (1 + j)) / k if j > 0 else 1.0

rng = random.Random(42)
genome = "".join(rng.choice("ACGT") for _ in range(20_000))   # invented genome
k, s = 21, 1000
for rate in (0.01, 0.02, 0.05):
    mutant = "".join(rng.choice([b for b in "ACGT" if b != c]) if rng.random() < rate else c
                     for c in genome)
    true_d = sum(p != q for p, q in zip(genome, mutant)) / len(genome)
    KA, KB = kmer_set(genome, k), kmer_set(mutant, k)
    j = jaccard(KA, KB)
    js = sketch_jaccard(bottom_sketch(KA, s), bottom_sketch(KB, s), s)
    print(rate, round(true_d, 4), round(j, 3), round(js, 3),
          round(mash_distance(j, k), 4), round(mash_distance(js, k), 4))
```

```text
9 9 6 12 0.5
0.667 0.667
0.333 1.0 0.333
2 2 6 0.5 0.8
0.01 0.0109 0.66 0.655 0.0109 0.0111
0.02 0.0205 0.475 0.446 0.021 0.023
0.05 0.0489 0.214 0.217 0.0497 0.0491
```

Columns of the last three lines: target rate, observed substitution rate, exact $J$, sketched $J$ ($s = 1000$), Mash distance from each. Sorting all hashes is $O(N \log N)$ per genome; real tools keep a heap of the $s$ smallest while streaming k-mers, in $O(N \log s)$ time and $O(s)$ memory.

## Worked example

> [!example] What does $J = 0.2$ between two bacterial genomes mean? ($k = 21$)
> 1. **Shared fraction**: $w = 2J/(1 + J) = 0.4/1.2 = 0.333$ of the k-mers of an average-sized genome are shared.
> 2. **Per-base divergence**: $D = -\ln(0.333)/21 = 1.0986/21 = 0.0523$.
> 3. **Interpretation**: about 5.2% divergence, i.e. ANI near 94.8%, just below the 95% species-level cut-off used to cluster RefSeq with Mash.[^ondov][^kim] The two genomes probably belong to closely related but distinct species.
> 4. **Caveats**: the model assumes random substitutions in genomes of similar size. A large accessory genome lowers $J$ without any substitution (Exercise 3), and $J$ computed with another $k$ is not comparable: always report $k$ and the sketch size.

## Common misconceptions

> [!warning] "A low Jaccard index means the genomes are unrelated"
> $J$ is bounded by the size ratio and drops fast with $k$: a phage fully contained in a bacterial genome has $J \le 0.01$, and genomes at 5% divergence share only about a third of their 21-mers. Use containment for "is A inside B?" and convert $J$ with the Mash formula before reading it as divergence.

> [!warning] "Jaccard and simple matching are interchangeable"
> Simple matching counts shared absences and approaches 1 for any two sparse samples in a large universe of features. Jaccard ignores them, which is what presence/absence data of species, genes or k-mers usually call for.[^holmes]

> [!warning] "A sketch gives the exact value"
> A bottom-1000 sketch gives $J$ with a standard error of order $\sqrt{J(1-J)/1000}$, about 0.016 at $J = 0.5$ (0.475 exact vs 0.446 sketched above). The error is fixed by $s$, not by genome size, which is the point, but small differences between pairs are within noise.

## Exercises

> [!question] Exercise 1 (L2)
> Two strains carry the (invented) gene sets $A = \{\textit{dnaA}, \textit{gyrB}, \textit{rpoB}, \textit{blaTEM}, \textit{tetA}\}$ and $B = \{\textit{dnaA}, \textit{gyrB}, \textit{rpoB}, \textit{mecA}\}$. Compute $J$, $d_J$, $C(A, B)$ and $C(B, A)$.

> [!success]- Solution
> $A \cap B = \{\textit{dnaA}, \textit{gyrB}, \textit{rpoB}\}$ (3), $\lvert A \cup B \rvert = 5 + 4 - 3 = 6$. $J = 0.5$, $d_J = 0.5$, $C(A, B) = 3/5 = 0.6$, $C(B, A) = 3/4 = 0.75$. Containment is asymmetric; $J$ is not.

> [!question] Exercise 2 (L2)
> Two sites share 3 genera, 4 genera are present at only one site, and 93 of the 100 genera in the reference list are absent from both. Compute Jaccard and simple matching. Which reflects community similarity?

> [!success]- Solution
> $J = 3/(3 + 4) = 0.429$; simple matching $= (3 + 93)/100 = 0.96$. Simple matching is dominated by genera found nowhere, and would change if the reference list grew; $J$ depends only on what was observed.

> [!question] Exercise 3 (L2)
> Genome B contains all 21-mers of genome A (4.0 Mb, about $4.0 \times 10^6$ distinct 21-mers) plus 1.0 Mb of extra genes (about $10^6$ extra 21-mers). Compute $J$, the containment of A in B, and the Mash distance from $J$. What does the result say about the Mash distance?

> [!success]- Solution
> $J = 4/5 = 0.8$, $C(A, B) = 1$. $D = -\ln(1.6/1.8)/21 = -\ln(0.889)/21 = 0.0056$. Mash would report about 0.56% divergence although no base differs: gene content differences masquerade as substitutions, because the model assumes genomes of equal content. Containment shows that A is entirely inside B.

> [!question] Exercise 4 (L3)
> With $k = 21$, what Jaccard index corresponds to a Mash distance of 0.05 (about 95% ANI)? And what distance does $J = 0.5$ give?

> [!success]- Solution
> $w = e^{-21 \times 0.05} = e^{-1.05} = 0.350$, $J = w/(2 - w) = 0.212$. Conversely $J = 0.5$ gives $w = 1/1.5 = 0.667$ and $D = -\ln(0.667)/21 = 0.0193$ (98.1% ANI). Species-level relatives share only about a fifth of their 21-mer union.

> [!question] Exercise 5 (L3, Python)
> Using `kmer_set`, `jaccard`, `genome` and `rng` from the code above, mutate the invented genome at a 2% rate and compute the exact $J$ for $k = 11, 15, 21, 31$. Compare with the model prediction $e^{-kD}/(2 - e^{-kD})$ and explain the trend.

> [!success]- Solution
> ```python
> for kk in (11, 15, 21, 31):
>     m = "".join(rng.choice([b for b in "ACGT" if b != c]) if rng.random() < 0.02 else c for c in genome)
>     jj = jaccard(kmer_set(genome, kk), kmer_set(m, kk))
>     w = math.exp(-kk * 0.02)
>     print(kk, round(jj, 3), round(w / (2 - w), 3))
> ```
> Run after the main code (each $k$ gets a fresh mutant): `11 0.667 0.67`, `15 0.59 0.588`, `21 0.466 0.489`, `31 0.373 0.368`. $J$ falls as $k$ grows because a k-mer needs $k$ unmutated bases. The model fits within the randomness of each simulated mutant (the observed rate varies around 2%). Short k-mers would also match by chance in large genomes ($4^{11} \approx 4 \times 10^6$), one reason for Mash's default $k = 21$ on bacterial genomes.[^ondov]

## Mastery checklist

- [ ] 1 Recognized: I can define the Jaccard index and distance and give their range.
- [ ] 2 Understood: I can explain why Jaccard ignores shared absences, how set sizes bound it, and when containment is the better question.
- [ ] 3 Practiced: I can compute $J$ for k-mer sets and binary vectors, build a seeded bottom-$s$ sketch and convert $J$ into a Mash distance.
- [ ] 4 Applied: I compared real bacterial genomes with exact and sketched Jaccard indices and checked the Mash distances against published ANI values.
- [ ] 5 Explained: I can teach why MinHash estimates $J$, why $1 - J$ is a metric, and the assumptions behind reading $J$ as divergence.

## References

[^holmes]: [[Modern Statistics for Modern Biology (Holmes)]], exploration and structure part (clustering: Jaccard distance for binary data).
[^broder]: [[Broder 1997 - On the Resemblance and Containment of Documents]], *Compression and Complexity of Sequences 1997*, pp. 21-29.
[^ondov]: [[Ondov 2016 - Mash - Fast Genome and Metagenome Distance Estimation Using MinHash]], *Genome Biology* 17:132.
[^kim]: [[Kim 2014 - Towards a Taxonomic Coherence Between Average Nucleotide Identity and 16S rRNA Gene Sequence Similarity]], *IJSEM*.
