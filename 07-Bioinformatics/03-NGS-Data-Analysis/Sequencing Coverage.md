---
aliases:
  - Coverage
  - Sequencing Depth
  - Read Depth
  - Depth of Coverage
  - Breadth of Coverage
  - Couverture de séquençage
tags:
  - type/concept
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Read Mapping]]"
  - "[[SAM Format]]"
  - "[[Poisson Distribution]]"
  - "[[Next-Generation Sequencing]]"
related:
  - "[[Lander-Waterman Model]]"
  - "[[Duplicate Read]]"
  - "[[Mapping Quality]]"
  - "[[Read Trimming]]"
  - "[[Library Complexity]]"
  - "[[Negative Binomial Distribution]]"
  - "[[Sequencing Experiment Design]]"
  - "[[Copy Number Variation]]"
  - "[[Variant Calling]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Sims 2014 - Sequencing Depth and Coverage - Key Considerations in Genomic Analyses]]"
  - "[[Lander 1988 - Genomic Mapping by Fingerprinting Random Clones]]"
  - "[[Bentley 2008 - Accurate Whole Human Genome Sequencing Using Reversible Terminator Chemistry]]"
  - "[[Aird 2011 - Analyzing and Minimizing PCR Amplification Bias in Illumina Sequencing Libraries]]"
  - "[[GA4GH hts-specs]]"
---

# Sequencing Coverage

> [!abstract]
> Coverage says how well a genome was sampled by reads: **depth** is how many reads cover a base (on average, $c = LN/G$), **breadth** is the fraction of bases covered at least $t$ times; under random sampling depth is Poisson with mean $c$, which predicts breadth, and real data are always more uneven than that.

## Definition

The **depth** (or redundancy) of coverage at a base is the number of reads that cover it; the mean depth is the average number of times a nucleotide is represented in the reads, written "30x".[^sims] Its theoretical value is

$$c = \frac{LN}{G},$$

with $L$ the read length, $N$ the number of reads and $G$ the haploid genome length.[^sims][^lander] "Coverage" is also used for **breadth**: the percentage of target bases sequenced at least a given number of times.[^sims]

> [!tip] In plain words
> All the bases sequenced, divided by the size of the genome. With 10 million reads of 150 bases and a genome of 50 million bases, $c = 30$: each base is covered 30 times on average, some more, some less.

## Why it matters

- **Power to call variants.** A heterozygous site seen by 4 reads can show no alternative allele at all; depth sets what [[Variant Calling]] can detect, and breadth at a minimum depth says over how much of the genome. The Illumina chemistry paper resequenced a human genome at more than 30-fold average depth of paired 35-base reads.[^bentley]
- **Planning.** How many reads to buy follows from $c = LN/G$ and from the breadth required ([[Sequencing Experiment Design]]).
- **Depth is a signal.** Copy-number changes and missing reference copies show up as depth changes ([[Copy Number Variation]], [[Mapping Quality]]).
- **QC of the pipeline.** [[10-genomic-pipeline]] reports mean depth, breadth at $\ge 10$ and $\ge 20$, and the depth distribution, computed after duplicate and MAPQ filtering.

## Core (L2)

### Depth and breadth

Mean depth alone hides gaps: a genome at 30x mean can still have regions at depth 0. The review that fixed the vocabulary gives the example of a genome sequenced at 30x average depth with 95 % of its bases covered by at least ten reads.[^sims] Report both, always with the threshold: "30x mean, 95 % of bases $\ge 10$".

### The Poisson model

If reads start at independent, uniformly random positions, the number covering a given base is binomial and, for large $N$, approximately Poisson with mean $c$ ([[Poisson Distribution]], derived there):[^lander]

$$P(D = k) = e^{-c} \frac{c^k}{k!}, \qquad P(D = 0) = e^{-c}, \qquad E[B_t] = P(D \ge t) = 1 - \sum_{k=0}^{t-1} e^{-c} \frac{c^k}{k!}.$$

> [!tip] In plain words
> Knowing the average depth $c$, the first expression gives the chance that a base is covered exactly $k$ times. With $c = 5$, about 0.7 % of the bases are missed entirely. The last one is what remains after removing all the cases below $t$.

The table (computed below) gives the expected fraction of bases **below** each threshold:

| mean depth $c$ | depth 0 | depth $< 10$ | depth $< 20$ |
|---:|---:|---:|---:|
| 5 | $6.7 \times 10^{-3}$ | 0.97 | 1.0 |
| 10 | $4.5 \times 10^{-5}$ | 0.46 | 1.0 |
| 20 | $2.1 \times 10^{-9}$ | $5.0 \times 10^{-3}$ | 0.47 |
| 30 | $9.4 \times 10^{-14}$ | $7.1 \times 10^{-6}$ | 0.022 |
| 50 | $1.9 \times 10^{-22}$ | $1.3 \times 10^{-12}$ | $4.8 \times 10^{-7}$ |

Under the model, 30x leaves essentially no base uncovered and only $7 \times 10^{-6}$ below 10. Real 30x genomes do much worse (95 % at $\ge 10$ in the example above), which measures how far real sampling is from Poisson. Gaps between covered regions and the number of contigs follow from the same model ([[Lander-Waterman Model]]).

### Why real depth is uneven

- **Library PCR bias**: GC-rich and very AT-rich fragments are under-amplified.[^aird]
- **Mappability**: reads in repeats cannot be placed uniquely, which lowers usable depth there.[^sims] Filtering on [[Mapping Quality]] turns that into zero depth.
- **Duplicates and filters**: depth after removing [[Duplicate Read|duplicates]], low-MAPQ reads and trimmed bases ([[Read Trimming]]) is lower than raw depth; report which one you give.
- **Design**: targeted and exome libraries cover their targets unevenly and spill reads off target.

![[coverage-depth-track-and-histogram.svg]]

The figure shows two simulations with the same mean (code below): uniform sampling follows Poisson(30) closely (panel B, bars against dots); an invented GC bias spreads the distribution and creates windows near depth 10 (panel A).

### Computing depth from alignments

From a BAM file, depth at a base counts the aligned bases over it, read from POS and CIGAR: `M`, `=` and `X` consume reference and read, deletions consume reference only, skipped regions (`N`) are not covered ([[SAM Format#CIGAR]]).[^samcigar] Tools differ in whether deletions count and in default filters (duplicates, secondary alignments, MAPQ, base quality), so two "depth" numbers from the same BAM can disagree. For whole genomes, a difference array (one $+1$ at each read start and one $-1$ after each end, then a running sum) computes all depths in $O(N + G)$.

## Advanced (L3)

- **Overdispersion.** When regions differ in how easily they are sequenced, depth is a Poisson mixture with variance larger than its mean; a [[Negative Binomial Distribution]] with mean $m$ and variance $m + m^2/r$ is a common model ([[Poisson Distribution#Advanced (L3)]]). Its low-depth tail is orders of magnitude heavier (Exercise 4), so breadth targets need more depth than Poisson predicts. The variance-to-mean ratio of a depth distribution is a one-number summary of unevenness.
- **Depth as a measurement.** Normalized depth in windows estimates copy number ([[Copy Number Variation]], [[Structural Variant Calling]]); a depth excess with apparent heterozygous sites flags a collapsed duplication ([[Mapping Quality]]).
- **Molecules, not reads.** The information at a base is the number of distinct molecules covering it; a library of limited complexity caps it whatever $N$ ([[Library Complexity]], [[Duplicate Read]]).

## Mathematical representation

For reads $j = 1, \dots, N$ covering half-open reference intervals $[s_j, e_j)$ and a target set $T$ of positions:

- **Depth**: $D(x) = \sum_{j} \mathbf{1}[s_j \le x < e_j]$.
- **Mean depth**: $\bar D = \frac{1}{|T|} \sum_{x \in T} D(x)$, which equals $\frac{\sum_j (e_j - s_j)}{|T|} = \frac{NL}{G}$ for reads of length $L$ on a whole genome of size $G$ (each read adds $L$ units of depth).
- **Breadth at threshold $t$**: $B_t = \frac{1}{|T|} \left|\{x \in T : D(x) \ge t\}\right|$.
- **Poisson prediction**: $D(x) \sim \mathrm{Pois}(c)$, so $E[B_t] = P(\mathrm{Pois}(c) \ge t)$; the mean depth needed for a breadth target $\beta$ is the smallest $c$ with $P(\mathrm{Pois}(c) \ge t) \ge \beta$.
- **Unevenness**: index of dispersion $\operatorname{Var}(D) / \bar D$, equal to 1 under Poisson.

## Computational representation

Depth with a difference array, mean, variance and breadth, on 40 000 reads of 150 bp (30x) dropped on an invented 200 kb genome whose GC content varies by 1 kb blocks between 30 % and 70 %: once uniformly, once with an invented GC bias (reads kept with probability $e^{-((\text{GC} - 0.45)/0.2)^2}$). Then the Poisson table and the depth needed for breadth targets.

```python
import math
import random

def depth_profile(intervals: list[tuple[int, int]], genome_len: int) -> list[int]:
    """Depth at every base from half-open read intervals, with a difference array: O(N + G)."""
    diff = [0] * (genome_len + 1)
    for start, end in intervals:
        diff[start] += 1
        diff[end] -= 1
    depth, running = [], 0
    for d in diff[:-1]:
        running += d
        depth.append(running)
    return depth

def breadth(depth: list[int], t: int) -> float:
    return sum(d >= t for d in depth) / len(depth)

def poisson_below(t: int, c: float) -> float:
    """P(D < t) for D ~ Poisson(c): expected fraction of bases below depth t."""
    return sum(math.exp(-c) * c ** k / math.factorial(k) for k in range(t))

def poisson_sf(t: int, c: float) -> float:
    return 1 - poisson_below(t, c)

rng = random.Random(8)
G, L, C = 200_000, 150, 30
N = round(C * G / L)                                   # 40 000 reads
# invented genome: GC fraction drawn per 1 kb block between 0.30 and 0.70
genome = "".join("".join(rng.choice("GC") if rng.random() < gc else rng.choice("AT") for _ in range(1000))
                 for gc in (rng.uniform(0.3, 0.7) for _ in range(G // 1000)))
gc_prefix = [0]
for b in genome:
    gc_prefix.append(gc_prefix[-1] + (b in "GC"))

def sample_reads(biased: bool) -> list[tuple[int, int]]:
    reads = []
    while len(reads) < N:
        s = rng.randrange(G - L + 1)
        gc = (gc_prefix[s + L] - gc_prefix[s]) / L
        keep = math.exp(-((gc - 0.45) / 0.2) ** 2) if biased else 1.0    # invented GC bias curve
        if rng.random() < keep:
            reads.append((s, s + L))
    return reads

for name, biased in (("uniform", False), ("GC-biased", True)):
    depth = depth_profile(sample_reads(biased), G)
    inner = depth[L:G - L]                             # drop the genome ends, where fewer read starts are possible
    mean = sum(inner) / len(inner)
    var = sum((d - mean) ** 2 for d in inner) / len(inner)
    print(f"{name:<9} mean {mean:5.2f}  variance {var:6.2f}  "
          + "  ".join(f">={t}: {breadth(inner, t):.4f}" for t in (1, 10, 20)))
print("Poisson   mean 30.00  variance  30.00  "
      + "  ".join(f">={t}: {poisson_sf(t, C):.4f}" for t in (1, 10, 20)))

# breadth table and the depth needed for a breadth target
for c in (5, 10, 20, 30, 50):          # fraction of bases BELOW each threshold
    print(c, "  ".join(f"<{t}: {poisson_below(t, c):.1e}" for t in (1, 10, 20)))
def min_depth(t: int, target: float) -> float:
    c = 0.0
    while poisson_sf(t, c) < target:
        c += 0.1
    return round(c, 1)
print("c for 99 % at >=10:", min_depth(10, 0.99), " 99.9 %:", min_depth(10, 0.999), " 95 % at >=10:", min_depth(10, 0.95))
```

Output:

```text
uniform   mean 30.02  variance  31.05  >=1: 1.0000  >=10: 1.0000  >=20: 0.9772
GC-biased mean 30.02  variance 121.13  >=1: 0.9998  >=10: 0.9531  >=20: 0.8110
Poisson   mean 30.00  variance  30.00  >=1: 1.0000  >=10: 1.0000  >=20: 0.9781
5 <1: 6.7e-03  <10: 9.7e-01  <20: 1.0e+00
10 <1: 4.5e-05  <10: 4.6e-01  <20: 1.0e+00
20 <1: 2.1e-09  <10: 5.0e-03  <20: 4.7e-01
30 <1: 9.4e-14  <10: 7.1e-06  <20: 2.2e-02
50 <1: 1.9e-22  <10: 1.3e-12  <20: 4.8e-07
c for 99 % at >=10: 18.8  99.9 %: 22.7  95 % at >=10: 15.8
```

Same reads, same mean: uniform sampling matches Poisson (variance 31 against 30, breadth at $\ge 20$ 0.977 against 0.978). The GC-biased run has four times the variance, 0.02 % of bases uncovered and only 95.3 % at $\ge 10$, a figure close to the real 30x example above;[^sims] the toy's bias is invented, so the closeness is illustrative, not a validation. Depth was counted from intervals; on real data it is counted from CIGAR operations.

## Worked example

> [!example] How much to sequence a 5 Mb bacterial genome
> Goal: 99 % of bases at depth $\ge 10$ with 2 × 150 bp reads.
>
> 1. **Poisson target.** The output gives $c = 18.8$ for $P(\mathrm{Pois}(c) \ge 10) \ge 0.99$ (15.8 for 95 %, 22.7 for 99.9 %).
> 2. **Reads.** $N = cG/L = 18.8 \times 5 \times 10^6 / 150 = 626\,667$ reads, i.e. 313 333 pairs.
> 3. **Losses.** If 20 % of reads are duplicates and 5 % do not map uniquely, usable depth is $0.80 \times 0.95 = 0.76$ of raw depth: raw $c = 18.8 / 0.76 = 24.7$, about 412 000 pairs.
> 4. **Unevenness.** Poisson is the best case. With the variance of the GC-biased toy, even 30x gave only 95 % at $\ge 10$: plan a margin (for instance 50x), and check breadth on the real data, not mean depth.
> 5. **Reporting.** "Mean 52x after duplicate removal and MAPQ $\ge 20$; 99.2 % of bases $\ge 10$; 0.3 % at 0, in rRNA operons." Each number says what was filtered and where the gaps are.

## Common misconceptions

> [!warning] "30x means every base is read 30 times"
> It is a mean. Under the ideal model, depth at a base is Poisson(30): about 2 % of bases fall below 20, and real libraries are more uneven still. Always give breadth at a threshold.

> [!warning] "Coverage and depth are the same thing"
> Usage mixes them: "coverage" can mean mean depth or breadth.[^sims] Say which, with its threshold: "30x mean depth" or "95 % of bases at $\ge 10$".

> [!warning] "More reads always fill the gaps"
> Gaps from repeats (unmappable) and from extreme GC (unamplified) persist at any depth, and a low-complexity library only adds duplicates. They need longer or paired reads, other library protocols or long reads.

> [!warning] "Raw depth is the evidence"
> Duplicates, multi-mapping and low-quality bases do not add independent evidence. Use depth after filtering, and know which filters a tool applies by default.

## Exercises

> [!question] Exercise 1 (L2)
> Bentley et al. resequenced a human genome with paired 35-base reads at more than 30-fold average depth.[^bentley] With $G = 3.1 \times 10^9$, how many reads and pairs does 30x require at 35 bases? And at 2 × 150?

> [!success]- Solution
> $N = cG/L = 30 \times 3.1 \times 10^9 / 35 = 2.66 \times 10^9$ reads, i.e. $1.33 \times 10^9$ pairs. At 150 bases: $6.2 \times 10^8$ reads, $3.1 \times 10^8$ pairs, more than four times fewer for the same depth. Depth depends on bases sequenced, $NL$, not on the number of reads.

> [!question] Exercise 2 (L2)
> Under the Poisson model, how many bases of a 3.1 Gb genome are expected at depth 0 for $c = 8$ and for $c = 30$? Why do real 30x genomes still have uncovered regions?

> [!success]- Solution
> $e^{-8} = 3.4 \times 10^{-4}$, about 1.0 Mb; $e^{-30} = 9.4 \times 10^{-14}$, about $3 \times 10^{-4}$ bases, i.e. none. Real gaps come from what the model excludes: unmappable repeats (zero usable depth after MAPQ filtering), extreme-GC regions lost in library PCR,[^aird] and sequence absent from the reference or the library.

> [!question] Exercise 3 (L2, Python)
> Five invented reads cover $[0, 6)$, $[2, 8)$, $[3, 9)$, $[10, 16)$ and $[11, 17)$ on a 20 bp sequence. Compute the depth profile by hand, then with `depth_profile`, and give the mean depth and breadth at $\ge 1$ and $\ge 2$.

> [!success]- Solution
> ```python
> reads = [(0, 6), (2, 8), (3, 9), (10, 16), (11, 17)]
> d = depth_profile(reads, 20)
> print(d, sum(d) / 20, breadth(d, 1), breadth(d, 2))
> # [1, 1, 2, 3, 3, 3, 2, 2, 1, 0, 1, 2, 2, 2, 2, 2, 1, 0, 0, 0] 1.5 0.8 0.55
> ```
>
> Mean $= 30/20 = 1.5$ ($NL/G$ with $N = 5$, $L = 6$). 16 of 20 positions are covered (breadth 0.8), 11 at least twice (0.55). Position 9 is a gap between two "contigs" although the mean depth is 1.5.

> [!question] Exercise 4 (L3, Python)
> Observed depths have mean 30 and variance 90. Fit a negative binomial (mean $m$, variance $m + m^2/r$) and compare its $P(D \ge 10)$ and $P(D = 0)$ with Poisson(30).

> [!success]- Solution
> $90 = 30 + 900/r$ gives $r = 15$, and in the $(r, p)$ parametrization $p = m/\text{variance} = 1/3$.
>
> ```python
> m, v = 30, 90
> p = m / v; r = m * p / (1 - p)
> def nb_pmf(k): return math.exp(math.lgamma(k + r) - math.lgamma(r) - math.lgamma(k + 1) + r * math.log(p) + k * math.log(1 - p))
> print(f"r={r:.1f} p={p:.3f}", f"NB P(D>=10)={1 - sum(nb_pmf(k) for k in range(10)):.4f}",
>       f"Poisson P(D>=10)={poisson_sf(10, 30):.6f}", f"NB P(D=0)={nb_pmf(0):.2e}")
> # r=15.0 p=0.333 NB P(D>=10)=0.9968 Poisson P(D>=10)=0.999993 NB P(D=0)=6.97e-08
> ```
>
> The fraction below 10 grows from $7 \times 10^{-6}$ to $3.2 \times 10^{-3}$ (450 times more), and depth 0 from $9 \times 10^{-14}$ to $7 \times 10^{-8}$ (about 200 bases of a human genome instead of none). Overdispersion, not the mean, decides the breadth.

> [!question] Exercise 5 (L3)
> A run gives 40x raw. 15 % of reads are duplicates, 3 % of the remaining reads have MAPQ below 20, and trimming removed 5 % of bases. What is the usable mean depth? Which of these losses also make depth more uneven, and why does that matter more than the mean?

> [!success]- Solution
> $40 \times 0.85 \times 0.97 \times 0.95 = 31.3$x. Duplicates are spread over the genome and lower depth roughly evenly; MAPQ filtering removes reads exactly in repeats, creating zero-depth holes; trimming is roughly even. The MAPQ loss is small in the mean but concentrated, so breadth at a threshold drops locally where variants in segmental duplications would be called: report breadth after filtering, by region.

## Mastery checklist

- [ ] 1 Recognized: I can define depth, mean depth ($LN/G$) and breadth at a threshold, and read "30x, 95 % $\ge 10$".
- [ ] 2 Understood: I can explain the Poisson model, what it predicts for uncovered bases and breadth, and the causes of unevenness (GC bias, mappability, duplicates, design).
- [ ] 3 Practiced: I can compute depth with a difference array, breadth and the Poisson table in Python, and the depth needed for a breadth target.
- [ ] 4 Applied: in [[10-genomic-pipeline]], I compute filtered depth and breadth on a real BAM, compare its depth distribution with Poisson, and locate the gaps.
- [ ] 5 Explained: I can teach why mean depth is not enough, how overdispersion changes planning, and which filters change the evidence.

## References

[^sims]: [[Sims 2014 - Sequencing Depth and Coverage - Key Considerations in Genomic Analyses]], *Nature Reviews Genetics* 15(2):121-132 (depth or redundancy; breadth; $LN/G$; example of 30x with 95 % of bases at $\ge 10$; mappability affects depth).
[^lander]: [[Lander 1988 - Genomic Mapping by Fingerprinting Random Clones]], *Genomics* 2(3):231-239 (random placement; redundancy as clone length times number over genome length; Poisson coverage).
[^bentley]: [[Bentley 2008 - Accurate Whole Human Genome Sequencing Using Reversible Terminator Chemistry]], *Nature* 456(7218):53-59 (more than 30-fold average depth of paired 35-base reads).
[^aird]: [[Aird 2011 - Analyzing and Minimizing PCR Amplification Bias in Illumina Sequencing Libraries]], *Genome Biology* 12(2):R18 (library PCR depletes GC-rich and very AT-rich loci).
[^samcigar]: [[GA4GH hts-specs]], `SAMv1`, §1.4 "The alignment section: mandatory fields" (CIGAR operations and which consume reference or query).
