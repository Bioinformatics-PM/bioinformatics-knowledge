---
aliases:
  - Bootstrapping
  - Nonparametric Bootstrap
  - Bootstrap Resampling
  - Bootstrap Confidence Interval
  - Rééchantillonnage bootstrap
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Sampling Distribution]]"
  - "[[Confidence Interval]]"
  - "[[Estimator]]"
  - "[[Empirical Cumulative Distribution Function]]"
  - "[[Quantile]]"
related:
  - "[[Permutation Test]]"
  - "[[Monte Carlo Method]]"
  - "[[Phylogenetic Bootstrap]]"
  - "[[Phylogenetic Tree]]"
  - "[[Consensus Tree]]"
  - "[[Cross-Validation]]"
  - "[[Statistical Model]]"
  - "[[Pseudoreplication]]"
projects:
  - "[[08-phylogenetic-engine]]"
sources:
  - "[[Efron 1979 - Bootstrap Methods - Another Look at the Jackknife]]"
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[MIT 18.05 - Introduction to Probability and Statistics]]"
  - "[[All of Statistics (Wasserman)]]"
  - "[[Felsenstein 1985 - Confidence Limits on Phylogenies - An Approach Using the Bootstrap]]"
  - "[[Inferring Phylogenies (Felsenstein)]]"
---

# Bootstrap

> [!abstract]
> We cannot repeat the experiment a thousand times, so the bootstrap repeats it inside the computer: draw new samples of the same size from the data themselves, with replacement, recompute the statistic each time, and read its standard error and confidence interval off that spread.

## Definition

The **bootstrap** estimates the sampling distribution of a statistic $\hat\theta$ by recomputing it on many **bootstrap samples**, each made of $n$ observations drawn **with replacement** from the observed $n$. The standard deviation of the recomputed values estimates the standard error of $\hat\theta$, and their quantiles give confidence intervals.[^isl5][^1805] Efron introduced it in 1979 as a general method that works on a variety of estimation problems, and showed the older jackknife to be a linear approximation to it.[^efron]

## Why it matters

- **Most statistics of real analyses have no standard-error formula**: a median, a correlation between two genes, a ratio of means, a clustering stability score, an estimated branch length. The bootstrap gives all of them an SE and an interval with the same few lines of code ([[Sampling Distribution]], [[Confidence Interval]]).
- **Phylogenetic trees carry bootstrap support values.** Resampling alignment columns and rebuilding the tree shows how often each group reappears; that frequency is printed on the branches of most published trees ([[Phylogenetic Bootstrap]]).[^fels85]
- **It is a design tool.** Bootstrapping a pilot dataset shows how precise an estimate would be, and where the data are too few to trust it.
- **Its failures are instructive.** Resampling the wrong unit (reads instead of samples, cells instead of donors) gives intervals that are far too narrow, the resampling form of [[Pseudoreplication]].

## Core (L2)

### The plug-in idea

The sampling distribution of $\hat\theta$ depends on the unknown population distribution $F$. The **empirical distribution** $\hat F_n$, which puts mass $1/n$ on each observation, estimates $F$ ([[Empirical Cumulative Distribution Function]]); plugging $\hat F_n$ in place of $F$ is the general plug-in principle of estimation.[^wasserman] The bootstrap applies it to the whole experiment: "draw $n$ observations from $F$" becomes "draw $n$ observations from $\hat F_n$", which is sampling the data with replacement. The spread of $\hat\theta^*$ around $\hat\theta$ then imitates the spread of $\hat\theta$ around $\theta$.

```mermaid
flowchart LR
    P["population F<br/>(unknown)"] -. "real experiment<br/>(done once)" .-> D["data x1..xn<br/>estimate θ̂"]
    D -- "resample n values<br/>with replacement" --> B1["x*(1) → θ̂*1"]
    D --> B2["x*(2) → θ̂*2"]
    D --> B3["... x*(B) → θ̂*B"]
    B1 & B2 & B3 --> S["spread of θ̂*:<br/>SE, bias, intervals"]
```

### The algorithm

1. Compute $\hat\theta$ on the data.
2. For $b = 1, \dots, B$: draw $n$ indices uniformly with replacement, compute $\hat\theta^*_b$ on that bootstrap sample.
3. **Standard error**: $\widehat{\mathrm{SE}}_{\text{boot}} = \mathrm{sd}(\hat\theta^*_1, \dots, \hat\theta^*_B)$.[^isl5]
4. **Intervals** at level $1 - \alpha$, with $q^*_{a}$ the $a$-quantile of the $\hat\theta^*_b$ ([[Quantile]]):
   - **percentile**: $[q^*_{\alpha/2},\ q^*_{1-\alpha/2}]$;
   - **basic** (also called empirical bootstrap): $[2\hat\theta - q^*_{1-\alpha/2},\ 2\hat\theta - q^*_{\alpha/2}]$, which uses the bootstrap distribution of the error $\delta^* = \hat\theta^* - \hat\theta$ as a stand-in for that of $\hat\theta - \theta$.[^1805]

A resample leaves out some observations and repeats others: each observation is absent with probability $(1 - 1/n)^n$, which tends to $e^{-1} \approx 0.368$ (Exercise 1).

![[bootstrap-median-distribution.svg]]

The figure shows 10,000 bootstrap medians of 12 skewed expression values (worked example). The distribution is lumpy, because a median of 12 values can only be the average of two of them, and right-skewed, so the percentile interval $[3.20, 5.65]$ is not symmetric around 4.20.

### How many resamples, and of what?

- **$B$ controls Monte Carlo noise only.** It does not add information about $F$. With $B = 200$ the SE of the median above varied between 0.57 and 1.04 over five seeds; with $B = 10{,}000$, between 0.73 and 0.77 (Computational representation). Tail quantiles for intervals need more resamples than an SD does.
- **Resample the independent unit.** If 12 mice each give 3 technical measurements, resample mice (with their 3 values), not the 36 values. Resampling correlated values as if independent makes the bootstrap world less variable than the real one ([[Sampling Distribution#Deeper (L2)]]).

### Bio: bootstrap support on phylogenetic trees

Felsenstein's procedure keeps every taxon and resamples **characters**, i.e. alignment columns, with replacement; a tree is rebuilt from each bootstrap alignment, and the fraction of trees containing a given group is that group's **bootstrap support**, summarized on a majority-rule [[Consensus Tree]]. He proposed reading a group found in at least 95 % of the bootstrap samples as statistically significant.[^fels85] Columns are the resampling unit because they play the role of independent observations of the evolutionary process; taxa are the objects being related, not a sample.

A four-taxon toy (invented alignment of 30 columns): five columns group A with B, four group A with D. Each bootstrap alignment is scored with the four-point criterion, which picks the split whose within-pair distances sum to the minimum (a stand-in for a real tree builder, [[Phylogenetic Tree]]):

```python
import random

# Invented alignment of four taxa, 30 columns
aln = {"A": "ACGTTGCAAGTCCGATGACTTGCAGGTACC",
       "B": "ACGTTGCTAGTCCGATGGCTAGCAGCTACC",
       "C": "ACGATGCTAGTACGTTGGCTAGCTGCTCCC",
       "D": "ACGATGCAAGTACGTTGACTTGCTGGTCCA"}
cols = list(zip(*(aln[t] for t in "ABCD")))
SPLITS = {"AB|CD": ((0, 1), (2, 3)), "AC|BD": ((0, 2), (1, 3)), "AD|BC": ((0, 3), (1, 2))}


def best_split(cols):
    """Four-point criterion on p-distances: the split with the smallest within-pair sum."""
    d = lambda i, j: sum(c[i] != c[j] for c in cols) / len(cols)
    sums = {s: d(*p) + d(*q) for s, (p, q) in SPLITS.items()}
    best = min(sums.values())
    winners = [s for s, v in sums.items() if abs(v - best) < 1e-12]
    return (winners[0] if len(winners) == 1 else "tie"), sums


def supports(col, split):
    (i, j), (k, l) = SPLITS[split]
    return col[i] == col[j] != col[k] == col[l]


print("sites supporting each split:", {s: sum(supports(c, s) for c in cols) for s in SPLITS})
split, sums = best_split(cols)
print("within-pair sums:", {s: round(v, 3) for s, v in sums.items()}, "->", split)
rng = random.Random(1985)
counts = dict.fromkeys([*SPLITS, "tie"], 0)
for _ in range(1000):
    counts[best_split(rng.choices(cols, k=len(cols)))[0]] += 1   # resample columns, rebuild
print("best split over 1000 bootstrap alignments:", counts)
```

```text
sites supporting each split: {'AB|CD': 5, 'AC|BD': 0, 'AD|BC': 4}
within-pair sums: {'AB|CD': 0.3, 'AC|BD': 0.633, 'AD|BC': 0.367} -> AB|CD
best split over 1000 bootstrap alignments: {'AB|CD': 571, 'AC|BD': 0, 'AD|BC': 301, 'tie': 128}
```

The data prefer AB|CD, but the support is 57 %: a 5 to 4 majority of informative columns is easily reversed by resampling. Support measures how stable the estimated group is under resampling of the data; how to read it as evidence is the subject of [[Phylogenetic Bootstrap]].[^felsbook]

## Advanced (L3)

- **When the bootstrap fails.** It needs $\hat\theta$ to depend smoothly on $\hat F_n$. For the sample maximum, a resample reproduces the observed maximum with probability $1 - (1 - 1/n)^n \to 0.632$ ($0.636$ for $n = 50$, simulated 0.644), so the bootstrap distribution has a huge atom at $\hat\theta$ while the true sampling distribution of the maximum is continuous (Exercise 4). Extremes, boundaries and very small $n$ (where $\hat F_n$ is a poor stand-in for $F$) are the classic failures.
- **Dependent data need block resampling.** Values along a chromosome (coverage in windows, variants in linkage disequilibrium) or a time course are correlated. For an autocorrelated series (AR(1), $\phi = 0.8$, $n = 200$), the true SE of the mean is 0.346, the naive bootstrap gives 0.123, and resampling blocks of 20 consecutive values gives 0.356 (Exercise 4). Blocks keep the short-range dependence inside each resampled unit ([[Linkage Disequilibrium]]).
- **Parametric bootstrap.** When a [[Statistical Model]] is trusted, simulate new datasets from the fitted model instead of resampling the data, then refit. This is how one checks the variability of maximum likelihood estimates such as branch lengths or dispersions ([[Maximum Likelihood Estimation]]).
- **Bias and better intervals.** $\overline{\hat\theta^*} - \hat\theta$ estimates the bias of $\hat\theta$ ([[Estimator]]); the jackknife, which recomputes $\hat\theta$ leaving out one observation at a time, approximates the bootstrap linearly.[^efron] Percentile and basic intervals can undercover for skewed statistics and small $n$; studentized and bias-corrected intervals improve coverage at more computational cost.
- **Bootstrap versus permutation.** Both recompute a statistic on rearranged data, but answer different questions. The bootstrap resamples **around the estimate** to measure its uncertainty (no null hypothesis); a [[Permutation Test]] shuffles labels **under the null** to measure how surprising the observed statistic is. Testing with a bootstrap requires recentering the data to satisfy $H_0$ first.

## Mathematical representation

- **Data** $x_1, \dots, x_n$ i.i.d. from $F$; **statistic** $\hat\theta = t(x_1, \dots, x_n)$; **empirical distribution** $\hat F_n = \frac1n \sum_{i=1}^n \delta_{x_i}$, where $\delta_{x_i}$ is a point mass at $x_i$.
- **Bootstrap sample**: $x^*_1, \dots, x^*_n$ i.i.d. from $\hat F_n$, i.e. drawn with replacement; **replicate** $\hat\theta^* = t(x^*_1, \dots, x^*_n)$. Bootstrap probabilities and moments are taken over this resampling, with the data fixed.
- **Ideal bootstrap SE**: $\mathrm{SE}_{\hat F_n}(\hat\theta^*)$, approximated with $B$ replicates by $\widehat{\mathrm{SE}}_B = \sqrt{\frac{1}{B - 1} \sum_{b=1}^B (\hat\theta^*_b - \bar\theta^*)^2}$, $\bar\theta^* = \frac1B \sum_b \hat\theta^*_b$.
- **Bias estimate**: $\widehat{\mathrm{bias}} = \bar\theta^* - \hat\theta$.
- **Intervals**: percentile $[q^*_{\alpha/2}, q^*_{1-\alpha/2}]$; basic $[2\hat\theta - q^*_{1-\alpha/2},\ 2\hat\theta - q^*_{\alpha/2}]$, from $P(q^*_{\alpha/2} - \hat\theta \le \hat\theta - \theta \le q^*_{1-\alpha/2} - \hat\theta) \approx 1 - \alpha$.
- **The mean as a check**: for $\hat\theta = \bar x$, $\mathrm{Var}_{\hat F_n}(\bar x^*) = \hat\sigma^2/n$ with $\hat\sigma^2 = \frac1n \sum (x_i - \bar x)^2$, so the ideal bootstrap SE is $\sqrt{\frac{n-1}{n}}\,\frac{s}{\sqrt n}$, slightly below the usual $s/\sqrt n$ (Exercise 2).
- **Combinatorics**: $P(x_i \notin x^*) = (1 - 1/n)^n \to e^{-1}$; the number of distinct bootstrap samples (multisets of size $n$) is $\binom{2n - 1}{n}$ ([[Combinatorics]]).

## Computational representation

Standard-library implementation on the invented data of the worked example, with the Monte Carlo noise of the SE for two values of $B$:

```python
import math
import random
import statistics


def bootstrap(data, stat, B, rng):
    """B bootstrap replicates of stat: each recomputes it on n values drawn with replacement."""
    n = len(data)
    return [stat(rng.choices(data, k=n)) for _ in range(B)]


def quantile(sorted_vals, q):
    """Linear-interpolation quantile of a sorted list."""
    h = (len(sorted_vals) - 1) * q
    lo = math.floor(h)
    hi = min(lo + 1, len(sorted_vals) - 1)
    return sorted_vals[lo] + (h - lo) * (sorted_vals[hi] - sorted_vals[lo])


# Invented expression values (TPM) of one gene in 12 tumour samples: skewed, two high values
tpm = [3.1, 4.0, 2.7, 5.2, 3.8, 12.5, 4.4, 3.3, 6.1, 2.9, 4.8, 21.0]
rng = random.Random(1979)
B = 10_000
med = statistics.median(tpm)
reps = sorted(bootstrap(tpm, statistics.median, B, rng))
lo, hi = quantile(reps, 0.025), quantile(reps, 0.975)
print(f"median {med:.2f}, bootstrap SE {statistics.stdev(reps):.2f}, bias {statistics.mean(reps) - med:+.3f}")
print(f"percentile 95% CI [{lo:.2f}, {hi:.2f}], basic 95% CI [{2 * med - hi:.2f}, {2 * med - lo:.2f}]")
mean_reps = bootstrap(tpm, statistics.mean, B, rng)
print(f"mean {statistics.mean(tpm):.2f}: formula SE {statistics.stdev(tpm) / math.sqrt(len(tpm)):.2f},"
      f" bootstrap SE {statistics.stdev(mean_reps):.2f}")
print(f"distinct bootstrap medians {len(set(reps))}; distinct resamples {math.comb(2 * 12 - 1, 12):,}")
for n in (12, 100, 10_000):
    print(f"n = {n}: P(an observation is absent from a resample) = {(1 - 1 / n) ** n:.4f}")
for b in (200, 10_000):
    ses = [statistics.stdev(bootstrap(tpm, statistics.median, b, random.Random(s))) for s in range(5)]
    print(f"B = {b:5d}: SE of the median over 5 seeds:", " ".join(f"{x:.2f}" for x in ses))
```

```text
median 4.20, bootstrap SE 0.73, bias +0.095
percentile 95% CI [3.20, 5.65], basic 95% CI [2.75, 5.20]
mean 6.15: formula SE 1.55, bootstrap SE 1.47
distinct bootstrap medians 47; distinct resamples 1,352,078
n = 12: P(an observation is absent from a resample) = 0.3520
n = 100: P(an observation is absent from a resample) = 0.3660
n = 10000: P(an observation is absent from a resample) = 0.3679
B =   200: SE of the median over 5 seeds: 0.85 0.63 0.57 1.04 0.62
B = 10000: SE of the median over 5 seeds: 0.73 0.75 0.75 0.77 0.75
```

`rng.choices(data, k=n)` is sampling with replacement. For the mean, the bootstrap SE (1.47) is close to $\sqrt{11/12} \times 1.55 = 1.48$, as the Mathematical representation predicts. SciPy's `scipy.stats.bootstrap` implements the same idea, including bias-corrected intervals.

## Worked example

> [!example] An interval for the median expression of a gene (invented data above)
> 1. **Estimate**: the 12 TPM values have median 4.20 and mean 6.15; two high values (12.5, 21.0) pull the mean, so the median is the better summary, but it has no simple SE formula.
> 2. **Resample**: draw 12 values with replacement, take the median, repeat 10,000 times. Only 47 distinct medians appear, because a median of 12 values is the average of two of them.
> 3. **Standard error**: the SD of the 10,000 medians, 0.73.
> 4. **Percentile 95 % interval**: the 2.5 % and 97.5 % quantiles, $[3.20, 5.65]$, asymmetric (1.00 below, 1.45 above), following the right skew of the data.
> 5. **Basic 95 % interval**: $[2 \times 4.20 - 5.65,\ 2 \times 4.20 - 3.20] = [2.75, 5.20]$, skewed the other way. With 12 skewed values the two recipes disagree by about half a TPM: the interval is approximate, and $n = 12$ is the real limit.

## Common misconceptions

> [!warning] "The bootstrap creates new data"
> It reuses the same $n$ values. It cannot reveal values never observed (the maximum example) and cannot compensate for a small or biased sample; more resamples only reduce Monte Carlo noise.

> [!warning] "Any resampling unit will do"
> The unit must be what is independent in the design: samples, animals, donors, alignment columns. Resampling reads, cells or technical replicates as independent shrinks the SE, as the naive bootstrap of correlated values did (0.123 instead of 0.346).

> [!warning] "A 70 % bootstrap support means a 70 % chance that the clade is true"
> Support is the frequency of the group among trees built from resampled alignments: a measure of the stability of the estimate under resampling. Its relation to the probability that the group is correct is not direct, and the original proposal itself treated only very high values (95 %) as significant.[^fels85]

> [!warning] "The bootstrap and the permutation test are interchangeable"
> The bootstrap measures uncertainty of an estimate without assuming a null; the [[Permutation Test]] builds a null distribution. Using bootstrap replicates as a null distribution, without recentering, tests nothing.

## Exercises

> [!question] Exercise 1 (L2)
> Show that a given observation is absent from a bootstrap sample of size $n$ with probability $(1 - 1/n)^n$, compute it for $n = 3$ and $n = 12$, and give its limit. How many distinct observations does a resample contain on average?

> [!success]- Solution
> Each of the $n$ independent draws misses observation $i$ with probability $1 - 1/n$, so all miss it with probability $(1 - 1/n)^n$: $(2/3)^3 = 0.296$ and $0.352$; the limit is $e^{-1} = 0.368$. By linearity of expectation, the mean number of distinct observations is $n[1 - (1 - 1/n)^n]$, about $0.632\,n$ for large $n$.

> [!question] Exercise 2 (L2)
> For the invented data $2, 5, 11$, list how many ordered bootstrap samples exist, compute the exact bootstrap SE of the mean over all of them, and compare with $\sqrt{(n-1)/n}\; s/\sqrt n$.

> [!success]- Solution
> There are $3^3 = 27$ equally likely ordered resamples. Their means have population SD $\hat\sigma/\sqrt 3$, with $\hat\sigma^2 = \frac13[(2-6)^2 + (5-6)^2 + (11-6)^2] = 14$, so $\sqrt{14/3} = 2.1602$. With $s^2 = 21$: $\sqrt{2/3} \times \sqrt{21}/\sqrt 3 = 2.1602$. Check:
> ```python
> import math
> import statistics
> from itertools import product
>
> data = [2.0, 5.0, 11.0]                      # invented
> means = [statistics.mean(r) for r in product(data, repeat=3)]   # all 27 ordered resamples
> print(len(means), round(statistics.pstdev(means), 4),
>       round(math.sqrt(2 / 3) * statistics.stdev(data) / math.sqrt(3), 4))
> ```
> Output: `27 2.1602 2.1602`. The bootstrap uses the plug-in variance (divisor $n$), hence the factor $\sqrt{(n-1)/n}$.

> [!question] Exercise 3 (L2)
> In the four-taxon example, five columns support AB|CD and four support AD|BC, and the bootstrap support of AB|CD is 57 %. Without simulating, explain why the support is far from 100 % and how it would change if the alignment were ten times longer with the same proportions.

> [!success]- Solution
> The winning split is decided by which of the two informative counts is larger in the resample. Each count is roughly Poisson around 5 and 4, with SD above 2, so their order flips often. With ten times more columns, the counts center on 50 and 40 with SD near 7: the difference of 10 is about 1.1 SD of the difference ($\sqrt{50 + 40} \approx 9.5$), and support rises to roughly 85 %. Support grows with the amount of consistent evidence, not with the size of the margin in percent.

> [!question] Exercise 4 (L3, Python)
> (a) For a sample of 50 values from $\mathrm{Uniform}(0, 1)$, estimate by simulation how often a bootstrap resample has the same maximum as the sample, and compare with $1 - (1 - 1/n)^n$. (b) For an AR(1) series with $\phi = 0.8$ and $n = 200$, compare the true SE of the mean, the naive bootstrap SE and a moving-block bootstrap SE with blocks of 20.

> [!success]- Solution
> ```python
> import random
> import statistics
>
> # 1. The maximum: a resample reproduces the sample maximum with probability 1 - (1 - 1/n)^n
> n = 50
> rng = random.Random(7)
> x = [rng.uniform(0, 1) for _ in range(n)]
> hits = sum(max(rng.choices(x, k=n)) == max(x) for _ in range(10_000))
> print(f"P(bootstrap max = sample max): theory {1 - (1 - 1 / n) ** n:.3f}, simulated {hits / 10_000:.3f}")
>
>
> # 2. Correlated values along a sequence: naive versus moving-block bootstrap SE of the mean
> def ar1(n, phi, rng):
>     x, out = 0.0, []
>     for _ in range(n):
>         x = phi * x + rng.gauss(0, 1)
>         out.append(x)
>     return out
>
>
> rng = random.Random(11)
> n, phi, L = 200, 0.8, 20
> true_se = statistics.stdev(statistics.mean(ar1(n, phi, rng)) for _ in range(5_000))
> s = ar1(n, phi, rng)
> naive = statistics.stdev(statistics.mean(rng.choices(s, k=n)) for _ in range(2_000))
> starts = range(n - L + 1)
> block = statistics.stdev(statistics.mean([v for b in rng.choices(starts, k=n // L) for v in s[b:b + L]])
>                          for _ in range(2_000))
> print(f"SE of the mean: true {true_se:.3f}, naive bootstrap {naive:.3f}, block bootstrap {block:.3f}")
> ```
> Output: `P(bootstrap max = sample max): theory 0.636, simulated 0.644` and `SE of the mean: true 0.346, naive bootstrap 0.123, block bootstrap 0.356`. (a) Almost two thirds of the bootstrap maxima equal the observed one, whereas the real sampling distribution of the maximum is continuous: the bootstrap cannot see beyond the largest value. (b) Positive autocorrelation makes the mean much more variable than independent values would; resampling single values destroys that dependence, blocks keep it.

## Mastery checklist

- [ ] 1 Recognized: I can describe the bootstrap as resampling the data with replacement to approximate a sampling distribution.
- [ ] 2 Understood: I can explain the plug-in principle, the difference between percentile and basic intervals, and why columns are resampled in phylogenetics.
- [ ] 3 Practiced: I can implement bootstrap SEs and intervals for any statistic and quantify their Monte Carlo noise.
- [ ] 4 Applied: I computed bootstrap support on real trees in [[08-phylogenetic-engine]], or bootstrap intervals on real expression data, resampling the correct unit.
- [ ] 5 Explained: I can explain when the bootstrap fails (extremes, small $n$, dependence), how block and parametric bootstraps help, and how it differs from a permutation test.

## References

[^efron]: [[Efron 1979 - Bootstrap Methods - Another Look at the Jackknife]], *The Annals of Statistics* 7(1):1-26 (abstract: the bootstrap as a general method; the jackknife as a linear approximation to it).
[^isl5]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 5 "Resampling Methods" (the bootstrap).
[^1805]: [[MIT 18.05 - Introduction to Probability and Statistics]], Spring 2022, Reading 24 "Bootstrap Confidence Intervals" (empirical bootstrap from the distribution of $\delta^* = \hat\theta^* - \hat\theta$).
[^wasserman]: [[All of Statistics (Wasserman)]], ch. 7 "Estimating the CDF and Statistical Functionals" (empirical distribution function, plug-in estimators).
[^fels85]: [[Felsenstein 1985 - Confidence Limits on Phylogenies - An Approach Using the Bootstrap]], *Evolution* 39(4):783-791 (resampling characters, majority-rule consensus, the 95 % reading).
[^felsbook]: [[Inferring Phylogenies (Felsenstein)]], part on the bootstrap and statistical tests of trees.
