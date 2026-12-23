---
aliases:
  - FST
  - F_ST
  - Wright's FST
  - Hudson's FST
  - GST
  - Indice de fixation
tags:
  - type/concept
  - domain/bioinformatics
  - domain/biology
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Allele Frequency]]"
  - "[[Heterozygosity]]"
  - "[[Genetic Drift]]"
  - "[[Hardy-Weinberg Equilibrium]]"
  - "[[Variance]]"
  - "[[Nucleotide Diversity]]"
related:
  - "[[Inbreeding]]"
  - "[[Gene Flow]]"
  - "[[Population Structure]]"
  - "[[Linkage Disequilibrium]]"
  - "[[Selection Scan]]"
  - "[[Coalescent Theory]]"
  - "[[Effective Population Size]]"
  - "[[Estimator]]"
  - "[[Ancestry Inference]]"
projects:
  - "[[07-evolution-simulator]]"
sources:
  - "[[Principles of Population Genetics (Hartl)]]"
  - "[[Bhatia 2013 - Estimating and Interpreting FST - The Impact of Rare Variants]]"
---

# Fixation Index

> [!abstract]
> The fixation index $F_{ST}$ measures how different the allele frequencies of populations are, as the share of genetic diversity that lies between them: 0 when they share the same frequencies, 1 when they are fixed for different alleles.

## Definition

For subpopulations with allele frequencies $p_k$ at a biallelic locus, **Wright's fixation index** is the variance of allele frequency among subpopulations relative to its maximum, $F_{ST} = \sigma_p^2/(\bar p\bar q)$, equivalently the proportional deficit of mean within-subpopulation heterozygosity $H_S$ relative to the heterozygosity $H_T$ of the pooled population: $F_{ST} = (H_T - H_S)/H_T$.[^hartl] It is 0 when all subpopulations have the same frequencies and 1 when each is fixed for one allele, hence the name. A related definition due to Hudson and colleagues (1992) compares pairs of copies within and between populations, $F_{ST} = 1 - H_w/H_b$; the definitions and their estimators give different numbers for the same data.[^bhatia]

## Why it matters

- **A standard summary of differentiation.** Population genomic studies report $F_{ST}$ between every pair of sampled populations. After harmonizing estimators, human genome data give about 0.106 between Europeans and East Asians and 0.139 between Europeans and West Africans.[^bhatia]
- **A record of drift and gene flow.** Drift raises $F_{ST}$ in isolated populations, gene flow holds it down: one migrant per generation keeps $F_{ST}$ near 0.2 in the island model ([[Gene Flow]]).[^hartl] It is the first number to compute when asking how isolated two populations are.
- **Selection scans.** A locus whose allele frequencies differ much more between populations than the genome-wide average is a candidate for local adaptation ([[Selection Scan]]). Single-SNP estimates are noisy and estimator-dependent: with very different sample sizes, some estimators inflate them and create false signals of selection.[^bhatia]
- **Structure and ancestry.** Differentiated SNPs are the ones that separate populations in a genotype PCA and in ancestry models ([[Population Structure]], [[Ancestry Inference]]).

## Core (L2)

### Three readings of one number

1. **Variance of allele frequency.** Populations that drifted apart scatter around the mean frequency $\bar p$; $\sigma_p^2$ cannot exceed $\bar p\bar q$, reached when every population is fixed. $F_{ST}$ is the fraction of that maximum.[^hartl]
2. **Heterozygosity deficit.** Pooling populations with different frequencies creates a deficit of heterozygotes relative to Hardy-Weinberg, the Wahlund effect ([[Hardy-Weinberg Equilibrium#Advanced (L3)]]): $H_S < H_T$, and $(H_T - H_S)/H_T$ is the same number as the variance ratio (proof in the Mathematical representation). With inbreeding within populations, it is one level of the hierarchy $1 - F_{IT} = (1 - F_{IS})(1 - F_{ST})$ ([[Inbreeding#Advanced (L3)]]).[^hartl]
3. **Pairs of copies.** $H_w$ is the probability that two copies from the same population differ, $H_b$ that one copy from each population differ: per site, these are the [[Nucleotide Diversity]] $\pi$ within and $d_{XY}$ between. Hudson's $F_{ST} = 1 - H_w/H_b$ measures how much more alike copies are within than between populations.[^bhatia]

For $p_1 = 0.2$ and $p_2 = 0.8$: $\sigma_p^2 = 0.09$ and $\bar p\bar q = 0.25$, so Wright's $F_{ST} = 0.36$; $H_S = 0.32$ and $H_T = 0.50$ give $0.18/0.50 = 0.36$ again. But $H_w = 0.32$ and $H_b = 0.2 \times 0.2 + 0.8 \times 0.8 = 0.68$ give Hudson's $F_{ST} = 0.529$. The pooled $H_T$ mixes within and between pairs, $H_T = (H_w + H_b)/2$ for two equal populations, so the two definitions are related by $F_{\text{Wright}} = F_H/(2 - F_H)$. Neither is wrong; a value means nothing until the definition and estimator are stated.[^bhatia]

### What sets the value

| Situation | $F_{ST}$ | Where it is derived |
|---|---|---|
| Two isolated populations of $N$ diploids, $t$ generations after a split | $1 - (1 - 1/2N)^t \approx t/2N$ (Hudson definition) | Mathematical representation, [[Genetic Drift]] |
| Island model at equilibrium, $Nm$ migrants per generation | $\approx 1/(1 + 4Nm)$: 0.2 for $Nm = 1$ | [[Gene Flow]][^hartl] |
| Human continental groups (genome-wide) | 0.106 to 0.139 | [[Population Structure]][^bhatia] |

![[fst-drift-two-populations.svg]]

The figure comes from the simulation below: two populations of 250 diploids split from one ancestor. $F_{ST}$ grows by about $1/2N$ per generation at first and saturates toward 1. The same value can come from recent isolation or from old separation with gene flow; $F_{ST}$ alone does not tell them apart ([[Gene Flow#Advanced (L3)]]).

### A relative measure, bounded by diversity

Because $H_T \le 1$, Wright's $F_{ST} = 1 - H_S/H_T \le 1 - H_S$. Markers with many alleles and high within-population diversity therefore cannot reach high values: two populations with $H_S = 0.8$ that share no allele at all have $F_{ST} = 0.11$ (Exercise 2). $F_{ST}$ measures the share of diversity that lies between populations, not how many alleles differ, so values are comparable only on the same kind of markers.

## Advanced (L3)

### Estimating from samples

Sample frequencies $\hat p_k$ scatter around the true $p_k$ with variance $p_kq_k/n_k$ for $n_k$ sampled copies, and this noise looks like differentiation: plug-in estimates are biased upward, most for small samples (in the simulation, 0.026 at the moment of the split, when the true value is 0). Unbiased estimators subtract the expected sampling variance; for Hudson's definition, $\hat p_kq_k/(n_k - 1)$ from the numerator (Mathematical representation). The correction can make a single-locus estimate negative, which only means "no detectable differentiation". Estimators also differ in how they handle unequal sample sizes: Hudson's does not depend on them, while the Weir-Cockerham estimator can inflate single-SNP values when sample sizes are very unequal.[^bhatia]

### Combining SNPs: ratio of averages

A genome-wide $F_{ST}$ is a ratio of expectations, $E[\text{numerator}]/E[\text{denominator}]$, so it is estimated by summing numerators and denominators over SNPs before dividing. Averaging per-SNP ratios instead gives equal weight to SNPs with tiny denominators (low diversity), whose ratios are unstable, and estimates a different, smaller quantity: 0.24 instead of 0.33 after 200 generations in the simulation. The SNP set matters for the same reason: a variant private to one population at frequency $f$ has Hudson $F_{ST} = f$ at most (Exercise 4), so a dataset rich in rare variants differs from an array of common SNPs. Studies are comparable only with the same estimator and comparable SNP sets.[^bhatia]

### The per-locus distribution

Drift acts independently at each unlinked locus, so per-SNP $F_{ST}$ values spread widely around the genome-wide value: in the simulation, a genome-wide 0.33 comes with a median SNP at 0.18 and 1 % of SNPs above 0.92, all under pure drift (Exercise 5). An outlier is defined relative to this genome-wide distribution, and demography (bottlenecks, unequal population sizes) widens it, which is the main difficulty of [[Selection Scan|selection scans]] based on differentiation.

### Coalescent reading

Under the infinite-sites model, the expected number of differences between two copies is $2\mu$ times the time back to their common ancestor ([[Nucleotide Diversity#Advanced (L3)]]). Hudson's definition is then $F_{ST} = 1 - \bar T_w/\bar T_b$: the relative excess of the coalescence time of copies from different populations over that of copies from the same one ([[Coalescent Theory]]).

## Mathematical representation

- **Setup.** $K$ equal-sized subpopulations with frequencies $p_k$ of an allele, $\bar p = \frac{1}{K}\sum_k p_k$, $\sigma_p^2 = \frac{1}{K}\sum_k (p_k - \bar p)^2$ ([[Variance]]).
- **Heterozygosities.** $H_S = \frac{1}{K}\sum_k 2p_kq_k$ and $H_T = 2\bar p\bar q$, so
$$H_T - H_S = 2\left[\bar p - \bar p^2 - \tfrac{1}{K}\textstyle\sum_k p_k + \tfrac{1}{K}\sum_k p_k^2\right] = 2\sigma_p^2, \qquad F_{ST} = \frac{H_T - H_S}{H_T} = \frac{\sigma_p^2}{\bar p\bar q}.$$
  > [!tip] In plain words
  > The diversity of the whole, minus the average diversity inside the groups, is twice the variance of the frequencies between groups. With equal frequencies everywhere, it is 0. With two groups at 0.2 and 0.8, $F_{ST} = 0.09/0.25 = 0.36$.
- **Hudson (two populations).** $H_w = p_1q_1 + p_2q_2$ (the mean of $2p_kq_k$), $H_b = p_1q_2 + p_2q_1$, and $H_b - H_w = (p_1 - p_2)^2$, so
$$F_H = 1 - \frac{H_w}{H_b} = \frac{(p_1 - p_2)^2}{p_1q_2 + p_2q_1}.$$
With $H_T = (H_w + H_b)/2$: $F_{ST} = (H_b - H_w)/(H_b + H_w) = F_H/(2 - F_H)$.
  > [!tip] In plain words
  > Compare how often two copies differ within a population ($H_w$) and between populations ($H_b$). With frequencies 0.2 and 0.8, the result is $0.36/0.68$, about 0.53. It is 0 when the frequencies are equal, and 1 when each population has only its own allele.
- **Bound.** $F_{ST} = 1 - H_S/H_T \le 1 - H_S$ since $H_T \le 1$.
- **Drift.** Two populations of $N$ diploids drift independently from $p_0$. Each has $E[p_t] = p_0$ and $\operatorname{Var}(p_t) = p_0q_0F_t$ with $F_t = 1 - (1 - 1/2N)^t$ ([[Genetic Drift#Mathematical representation]]). Hence $E[(p_1 - p_2)^2] = 2p_0q_0F_t$ and, by independence, $E[H_b] = 2p_0 - 2p_0^2 = 2p_0q_0$: the ratio of expectations is exactly $F_t$.
- **Unbiased estimator.** From $\hat p_k$ based on $n_k$ copies, $E[(\hat p_1 - \hat p_2)^2] = (p_1 - p_2)^2 + p_1q_1/n_1 + p_2q_2/n_2$ and $E[\hat p_k\hat q_k] = \frac{n_k - 1}{n_k}p_kq_k$, so
$$\hat N = (\hat p_1 - \hat p_2)^2 - \frac{\hat p_1\hat q_1}{n_1 - 1} - \frac{\hat p_2\hat q_2}{n_2 - 1}, \qquad \hat D = \hat p_1\hat q_2 + \hat p_2\hat q_1$$
are unbiased for the numerator and denominator, and over loci $l$, $\hat F_H = \sum_l \hat N_l/\sum_l \hat D_l$.
  > [!tip] In plain words
  > Even in two identical populations, two samples rarely give exactly the same frequencies, so the raw squared difference is too large on average. The two subtracted terms remove this sampling noise, which shrinks as the samples grow.

## Computational representation

The definitions at one locus, and the effect of sampling, standard library only:

```python
def fst_variance(freqs: list[float]) -> float:
    """Wright's F_ST at one biallelic locus, equal-sized subpopulations: (H_T - H_S) / H_T."""
    k = len(freqs)
    p_bar = sum(freqs) / k
    h_s = sum(2 * p * (1 - p) for p in freqs) / k          # mean diversity within subpopulations
    h_t = 2 * p_bar * (1 - p_bar)                           # diversity of the pooled population
    return (h_t - h_s) / h_t


def hudson_components(k1, n1, k2, n2):
    """Unbiased numerator and denominator of Hudson's F_ST from k alternative copies among n sampled copies."""
    p1, p2 = k1 / n1, k2 / n2
    numerator = (p1 - p2) ** 2 - p1 * (1 - p1) / (n1 - 1) - p2 * (1 - p2) / (n2 - 1)
    denominator = p1 * (1 - p2) + p2 * (1 - p1)              # H_between, unbiased as it stands
    return numerator, denominator


p1, p2 = 0.2, 0.8
h_b = p1 * (1 - p2) + p2 * (1 - p1)
print("variance form:", round(fst_variance([p1, p2]), 4), "| Hudson:", round((p1 - p2) ** 2 / h_b, 4))
for k1, k2 in ((4, 16), (10, 10)):                             # counts among 20 sampled copies each
    num, den = hudson_components(k1, 20, k2, 20)
    naive = (k1 / 20 - k2 / 20) ** 2 / den
    print(f"k1={k1}, k2={k2}: plug-in {naive:.4f}, unbiased {num / den:.4f}")
```

```text
variance form: 0.36 | Hudson: 0.5294
k1=4, k2=16: plug-in 0.5294, unbiased 0.5046
k1=10, k2=10: plug-in 0.0000, unbiased -0.0526
```

Two invented populations drifting apart, sampled (20 diploids each) at several times; the functions work unchanged on NumPy arrays of counts:

```python
import numpy as np

rng = np.random.default_rng(13)
m, N, n = 5_000, 250, 20                  # SNPs, diploids per population, sampled diploids per population
p0 = rng.uniform(0.05, 0.95, size=m)      # invented ancestral allele frequencies
p = np.vstack([p0, p0])                   # two populations split at generation 0
t = 0
print("   t  expected  plug-in  unbiased  mean-of-ratios")
for T in (0, 10, 25, 50, 100, 200):
    while t < T:
        p = rng.binomial(2 * N, p) / (2 * N)                  # independent drift in each population
        t += 1
    k = rng.binomial(2 * n, p)                                # alternative copies among 2n sampled copies
    num, den = hudson_components(k[0], 2 * n, k[1], 2 * n)
    plug_in = ((k[0] - k[1]) / (2 * n)) ** 2
    seg = den > 0                                             # drop SNPs fixed for one allele in both samples
    print(f"{T:4d}  {1 - (1 - 1 / (2 * N)) ** T:.4f}    {plug_in.sum() / den.sum():.4f}   "
          f"{num.sum() / den.sum():.4f}    {(num[seg] / den[seg]).mean():.4f}")
per_snp = num[seg] / den[seg]
```

```text
   t  expected  plug-in  unbiased  mean-of-ratios
   0  0.0000    0.0256   0.0006    0.0001
  10  0.0198    0.0444   0.0199    0.0175
  25  0.0488    0.0743   0.0506    0.0434
  50  0.0953    0.1188   0.0962    0.0799
 100  0.1814    0.2006   0.1801    0.1406
 200  0.3299    0.3430   0.3262    0.2411
```

The unbiased ratio of averages follows $1 - (1 - 1/2N)^t$; plug-in frequencies add about $1/2n$ of spurious differentiation; the mean of per-SNP ratios falls further behind as drift pushes more SNPs toward low diversity.

## Worked example

> [!example] Pairwise $F_{ST}$ among three populations
> Invented frequencies of one allele: $p_A = 0.1$, $p_B = 0.4$, $p_C = 0.7$.
> 1. **All three together (Wright).** $\bar p = 0.4$, $\sigma_p^2 = (0.09 + 0 + 0.09)/3 = 0.06$, $\bar p\bar q = 0.24$: $F_{ST} = 0.25$. Check: $H_S = (0.18 + 0.48 + 0.42)/3 = 0.36$, $H_T = 0.48$, $(0.48 - 0.36)/0.48 = 0.25$.
> 2. **Pairwise (Hudson).** A-B: $0.09/(0.1 \times 0.6 + 0.4 \times 0.9) = 0.09/0.42 = 0.214$; A-C: $0.36/0.66 = 0.545$; B-C: $0.09/0.54 = 0.167$.
> 3. **Read the matrix.** A and C are the most differentiated. A-B and B-C have the same frequency difference (0.3), yet A-B is more differentiated: near the edge of the frequency range, the same difference is a larger share of the available diversity.
> 4. **Report** the matrix with the estimator, sample sizes and number of SNPs; in practice each entry averages thousands of SNPs as a ratio of averages.

## Common misconceptions

> [!warning] "An $F_{ST}$ of 0.12 means the populations are 12 % different"
> It means that about 12 % of the genetic diversity (in the heterozygosity sense) lies between the populations and the rest within them. Most variable sites are shared, at somewhat different frequencies.

> [!warning] "Low $F_{ST}$ means the populations cannot be told apart"
> A small difference at each SNP adds up over thousands of SNPs: a genotype PCA separates populations whose ancestry component explains a few percent of the variance ([[Population Structure]], [[Principal Component Analysis#Advanced (L3)]]).

> [!warning] "$F_{ST}$ values from different studies can be compared directly"
> Definitions (Wright, Nei, Hudson), estimators, sample sizes, the SNP set and the diversity of the markers all change the number.[^bhatia] The microsatellite of Exercise 2 cannot exceed 0.2 whatever its history.

> [!warning] "A SNP with high $F_{ST}$ is under selection"
> Under drift alone, 1 % of SNPs exceed 0.9 in the simulation of Exercise 5. Selection is inferred from outliers relative to the genome-wide distribution, under an explicit demographic model ([[Selection Scan]]).

## Exercises

> [!question] Exercise 1 (L2)
> Two equal-sized populations have $p_1 = 0.3$ and $p_2 = 0.5$. Compute $F_{ST}$ from the variance form, from $H_S$ and $H_T$, and Hudson's version. Check the relation between the two definitions.

> [!success]- Solution
> $\bar p = 0.4$, $\sigma_p^2 = 0.01$, $\bar p\bar q = 0.24$: $F_{ST} = 0.0417$. $H_S = (0.42 + 0.50)/2 = 0.46$, $H_T = 0.48$: $0.02/0.48 = 0.0417$. Hudson: $(0.2)^2/(0.3 \times 0.5 + 0.5 \times 0.7) = 0.04/0.50 = 0.08$, and $0.08/(2 - 0.08) = 0.0417$.

> [!question] Exercise 2 (L2)
> Two populations each have 5 equally frequent microsatellite alleles, and they share none. Compute $H_S$, $H_T$, Wright's $F_{ST}$ and Hudson's $F_{ST}$. What does this say about comparing $F_{ST}$ between SNPs and microsatellites?

> [!success]- Solution
> $H_S = 1 - 5 \times 0.2^2 = 0.8$. Pooled: 10 alleles at 0.1, $H_T = 1 - 10 \times 0.01 = 0.9$. Wright: $(0.9 - 0.8)/0.9 = 0.111$. Hudson: $H_w = 0.8$, $H_b = 1$ (no shared allele), $F_H = 0.2$. Completely differentiated populations score low because most diversity is within populations; the bound $F_{ST} \le 1 - H_S$ caps highly polymorphic markers, so their values are not comparable with SNP values.

> [!question] Exercise 3 (L2)
> Two populations of 1,000 diploids separated 200 generations ago, with no migration since. What Hudson $F_{ST}$ do you expect? What would a single $F_{ST}$ of this size suggest if read with the island model?

> [!success]- Solution
> $1 - (1 - 1/2000)^{200} = 0.095$, close to $t/2N = 0.1$. Read as an island-model equilibrium, $1/(1 + 4Nm) = 0.095$ gives $Nm \approx 2.4$ migrants per generation ([[Gene Flow]]): the same number fits recent isolation without migration and an old equilibrium with gene flow.

> [!question] Exercise 4 (L3)
> A variant is absent from population 2 and has frequency $f$ in population 1. Show that its Hudson $F_{ST}$ equals $f$. What does this imply for rare variants?

> [!success]- Solution
> With $p_2 = 0$: $F_H = f^2/(f \times 1 + 0) = f$. A private variant at 2 % has $F_H = 0.02$ although it is completely population-specific. Rare variants carry little diversity, so their $F_{ST}$ is small by construction: rare and common variants answer different questions, and mixing them changes genome-wide values.[^bhatia]

> [!question] Exercise 5 (L3, Python)
> Using the simulated populations at $t = 200$, describe the distribution of per-SNP $F_{ST}$: median, 95th and 99th percentiles, maximum, and number of SNPs above 0.8.

> [!success]- Solution
> ```python
> q = np.quantile(per_snp, [0.5, 0.95, 0.99])
> print(f"{seg.sum()} SNPs at t = 200; genome-wide F_ST {num.sum() / den.sum():.3f}")
> print("median, 95th, 99th percentile:", q.round(3), "| max:", per_snp.max().round(3))
> print("SNPs with per-SNP F_ST > 0.8:", int((per_snp > 0.8).sum()))
> ```
> ```text
> 4322 SNPs at t = 200; genome-wide F_ST 0.326
> median, 95th, 99th percentile: [0.175 0.744 0.923] | max: 1.0
> SNPs with per-SNP F_ST > 0.8: 137
> ```
> No SNP is under selection here, yet 137 exceed 0.8 and some are fixed for different alleles in the two samples. A selection scan must compare each locus with this drift distribution, not with the genome-wide mean.

> [!question] Exercise 6 (L3)
> Derive the unbiased numerator of Hudson's estimator, and explain why a single-SNP estimate can be negative while the genome-wide estimate should not be reported as negative.

> [!success]- Solution
> $E[(\hat p_1 - \hat p_2)^2] = (p_1 - p_2)^2 + \operatorname{Var}(\hat p_1) + \operatorname{Var}(\hat p_2)$ for independent samples, with $\operatorname{Var}(\hat p_k) = p_kq_k/n_k$. Since $E[\hat p_k\hat q_k] = p_kq_k(n_k - 1)/n_k$, the quantity $\hat p_k\hat q_k/(n_k - 1)$ is unbiased for $p_kq_k/n_k$; subtracting both gives an unbiased numerator (Mathematical representation). At one SNP with identical sample frequencies, the numerator is $-\sum_k \hat p_k\hat q_k/(n_k - 1) < 0$ (−0.053 in the code above). Over thousands of SNPs the negative and positive errors average out; a genome-wide value near zero or slightly negative means no detectable differentiation.

## Mastery checklist

- [ ] 1 Recognized: I can define $F_{ST}$ as the share of diversity between populations, from 0 to 1.
- [ ] 2 Understood: I can explain the variance, heterozygosity and pairwise (Hudson) readings, why they give different numbers, and how drift and gene flow set the value.
- [ ] 3 Practiced: I can compute Wright's and Hudson's $F_{ST}$ by hand, prove their relations and the diversity bound, and implement the unbiased ratio-of-averages estimator.
- [ ] 4 Applied: I computed a pairwise $F_{ST}$ matrix on real populations (for example 1000 Genomes) or on [[07-evolution-simulator]] runs, and stated the estimator and SNP set.
- [ ] 5 Explained: I can explain why $F_{ST}$ values from different markers, estimators or SNP sets are not comparable, and why a high-$F_{ST}$ locus is not by itself evidence of selection.

## References

[^hartl]: [[Principles of Population Genetics (Hartl)]], 4th ed. (2006), population structure: F-statistics, the Wahlund effect, the island model and the balance of drift and migration.
[^bhatia]: [[Bhatia 2013 - Estimating and Interpreting FST - The Impact of Rare Variants]], *Genome Research* 23(9):1514-1521.
