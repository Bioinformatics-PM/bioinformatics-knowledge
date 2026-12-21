---
aliases:
  - Nonparametric Methods
  - Non-Parametric Statistics
  - Distribution-Free Methods
  - Rank-Based Methods
  - Rank Tests
  - Sign Test
  - Statistique non paramétrique
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Statistical Model]]"
  - "[[Hypothesis Testing]]"
  - "[[P-Value]]"
  - "[[Measure of Central Tendency]]"
  - "[[Outlier]]"
  - "[[Student's t-Test]]"
  - "[[Binomial Distribution]]"
related:
  - "[[Wilcoxon Rank-Sum Test]]"
  - "[[Rank Correlation]]"
  - "[[Permutation Test]]"
  - "[[Bootstrap]]"
  - "[[Kolmogorov-Smirnov Test]]"
  - "[[Empirical Cumulative Distribution Function]]"
  - "[[Quantile]]"
  - "[[Data Transformation]]"
  - "[[Pseudobulk Differential Expression]]"
  - "[[Pseudoreplication]]"
projects: []
sources:
  - "[[HarvardX PH525x - Data Analysis for the Life Sciences]]"
  - "[[Wilcoxon 1945 - Individual Comparisons by Ranking Methods]]"
  - "[[Mann 1947 - On a Test of Whether One of Two Random Variables Is Stochastically Larger than the Other]]"
  - "[[Squair 2021 - Confronting False Discoveries in Single-Cell Differential Expression]]"
  - "[[Bolstad 2003 - A Comparison of Normalization Methods for High Density Oligonucleotide Array Data]]"
  - "[[Irizarry 2003 - Exploration, Normalization, and Summaries of High Density Oligonucleotide Array Probe Level Data]]"
---

# Nonparametric Statistics

> [!abstract]
> Nonparametric methods draw conclusions without assuming that the data follow a particular distribution, mostly by working with ranks, signs or reshuffled labels instead of the raw values. They resist outliers and skewed expression data, at the price of a little power when a parametric model would have been right.

## Definition

**Nonparametric statistics** is the family of methods whose validity does not depend on the data following a specific parametric family such as the normal distribution ([[Statistical Model#Parametric and nonparametric]]). A test is **distribution-free** when the null distribution of its statistic is the same for every continuous distribution of the data. Rank-based tests are the main example: they replace each value by its rank, introduced for two-sample and paired comparisons by Wilcoxon and for the two-sample $U$ statistic by Mann and Whitney.[^wilcoxon][^mann] Resampling methods (permutation tests, the bootstrap) and methods based on the empirical distribution function belong to the same family.[^ph525]

## Why it matters

- **Expression data are rarely normal.** Counts and intensities are skewed, heavy-tailed and contaminated by the occasional failed sample; one extreme value can dominate a mean, a standard deviation or a t statistic, while ranks and medians barely move ([[Outlier]]).[^ph525]
- **Rank methods are everywhere in genomics.** Marker genes of single-cell clusters are often found with the Wilcoxon rank-sum test ([[Wilcoxon Rank-Sum Test]]); co-expression is measured with Spearman correlation ([[Rank Correlation]]); quantile normalization forces arrays to share one distribution by working on ranks;[^bolstad] RMA summarizes probe intensities robustly.[^irizarry]
- **Resampling is nonparametric too.** Permutation tests and the bootstrap build null distributions and confidence intervals from the data themselves ([[Permutation Test]], [[Bootstrap]]); gene set enrichment uses a running-sum statistic of the Kolmogorov-Smirnov type ([[Kolmogorov-Smirnov Test]]).
- **"No distribution" does not mean "no assumptions".** Independence is still required: a rank test on thousands of cells from three donors is as overconfident as a t-test on them (Advanced).[^squair]

## Core (L2)

### Ranks

Sort the pooled values and number them from 1 to $n$; tied values share the average of the ranks they occupy (**midranks**). For the invented normalized counts 120, 95, 3400, 150, 95, 110, the ranks are 4, 1.5, 6, 5, 1.5, 3 (code below). Two properties make ranks useful:

1. **Bounded influence.** The extreme value 3,400 gets rank 6, exactly as 151 would. The mean of the counts is 661.7, the median 115.
2. **Invariance to monotone transformations.** The ranks of $\log_2$ counts are the same as the ranks of counts, so a rank test gives the same answer on any monotone scale (raw, log, square root): no need to choose the "right" transformation first ([[Data Transformation]]).

The robust summaries that go with ranks, the median and the median absolute deviation, and the breakdown of the mean under a single outlier, are in [[Outlier]] and [[Measure of Central Tendency]].

### The toolbox

Each common parametric procedure has a rank or resampling counterpart:[^ph525]

| Question | Parametric | Nonparametric |
|---|---|---|
| Paired differences centred on 0? | paired t-test | sign test, Wilcoxon signed-rank test[^wilcoxon] |
| Two independent groups differ? | Welch t-test | Wilcoxon rank-sum (Mann-Whitney U) test[^wilcoxon][^mann] |
| Several groups differ? | one-way ANOVA ([[F-Distribution]]) | Kruskal-Wallis test (an ANOVA on ranks, `scipy.stats.kruskal`) |
| Two variables associated? | Pearson correlation | Spearman or Kendall correlation ([[Rank Correlation]]) |
| Two whole distributions differ? | (none) | Kolmogorov-Smirnov test ([[Kolmogorov-Smirnov Test]]) |
| Any statistic, null by reshuffling | (none) | permutation test ([[Permutation Test]]) |
| Standard error, interval | formula under a model | bootstrap ([[Bootstrap]]) |

```mermaid
flowchart TD
    Q["Compare groups or test an association"] --> I{"Independent units?<br/>(donors, animals, cultures)"}
    I -- "no: cells or technical repeats" --> AGG["Aggregate to the unit first<br/>(pseudobulk), then choose"]
    I -- yes --> M{"Is a parametric model credible?<br/>(scale, symmetry, outliers, n)"}
    M -- yes --> PAR["t-test, ANOVA, Pearson,<br/>regression: more power, effect in units"]
    M -- "no or unsure" --> R{"Is a rank summary of<br/>the effect acceptable?"}
    R -- yes --> RANK["Rank tests: sign, signed-rank,<br/>rank-sum, Kruskal-Wallis, Spearman"]
    R -- "no: need a mean, a ratio, any statistic" --> RES["Permutation test,<br/>bootstrap interval"]
```

### The sign test: the simplest distribution-free test

For paired data (tumor and matched normal tissue), keep only the sign of each difference. If the median difference is 0, each nonzero difference is positive with probability 1/2 whatever its distribution, so the number of positives is $\mathrm{Bin}(n, 1/2)$ ([[Binomial Distribution]]). In 10 invented patients, 9 differences are positive: $p = 2 \times (\binom{10}{9} + \binom{10}{10})/2^{10} = 22/1024 = 0.0215$ (code below). The sign test uses the least information; the signed-rank test also uses the ranks of the magnitudes and is usually more powerful ([[Wilcoxon Rank-Sum Test#The signed-rank variant for pairs]]).[^wilcoxon]

### Why rank tests are distribution-free

If the $n$ values are independent draws from one continuous distribution, every ordering of them is equally likely, so the vector of ranks is uniform over the $n!$ permutations of $1, \dots, n$, **whatever the distribution**. Any statistic computed from ranks therefore has a null distribution that can be tabulated once. Simulated rank sums of 5 values among 10 have the same mean (27.5) and the same 2.5 % and 97.5 % quantiles (18 and 37) for normal and for lognormal data (code below).

### Bio: one contaminated sample

Two invented groups of 6 log2 expression values, B clearly above A. The Welch t-test gives $p = 1.6 \times 10^{-5}$, the rank-sum test $p = 0.0022$ (the smallest possible two-sided value with 6 against 6, since B occupies the top 6 ranks). Replace one B value by 15.0, a contaminated sample: the t-test p-value rises to 0.16, because the outlier inflates B's standard deviation more than its mean; the rank-sum p-value does not change (code below).

### The price: power and discreteness

When the data are normal, little is lost: with 10 samples per group and a shift of 1 SD, the power is 0.556 for the Welch t-test and 0.510 for the rank-sum test. With heavy tails ($t$ with 3 df) the rank-sum test wins (0.349 against 0.307), and with lognormal data tested on the raw scale it wins clearly (0.511 against 0.327; code below). With very small samples, however, rank tests have few attainable p-values: 3 against 3 can never reach $p < 0.05$ ([[Student's t-Test#Assumptions and how to check them]], [[Wilcoxon Rank-Sum Test]]).

## Advanced (L3)

### What the null hypothesis really says

A rank test's null hypothesis is that the observations are **exchangeable**: all orderings equally likely, which holds when the groups share one distribution. Rejection says the distributions differ in some way that moves the ranks; it is not automatically a statement about means or medians. Two groups with equal medians but different spreads or shapes can make the rank-sum test reject ([[Wilcoxon Rank-Sum Test#What it tests]]).

### Independence is still assumed

Nothing in a rank test protects against dependent observations. Cells from the same donor share the donor's genetics and handling, so testing thousands of cells as if each were an independent replicate of a condition treats donor variation as signal. In a benchmark on ground-truth datasets, methods that treat cells as independent found hundreds of differentially expressed genes where there was no biological difference, while pseudobulk methods, which aggregate cells per replicate, avoided these false discoveries.[^squair] The remedy is in the design and the unit of analysis, not in the choice between a parametric and a rank test ([[Pseudoreplication]], [[Pseudobulk Differential Expression]]).

### Ranks in preprocessing

Quantile normalization makes the distributions of all arrays identical: each value is replaced by the mean, across arrays, of the values with the same rank.[^bolstad] It is a rank-based method with a strong assumption made explicit: the samples are supposed to share one distribution, so a real global shift between them is erased. Robust summaries such as RMA's robust multi-array average combine many probes per gene without letting a few aberrant probes dominate.[^irizarry]

### Nonparametric estimation

Beyond tests, the empirical distribution function estimates a whole distribution without a model ([[Empirical Cumulative Distribution Function]]), the bootstrap estimates standard errors and intervals ([[Bootstrap]]), and kernel density estimates smooth histograms ([[Kernel Density Estimation]]). "Nonparametric" models usually have more, not fewer, parameters: the whole distribution is the parameter.

## Mathematical representation

**Ranks.** For values $x_1, \dots, x_n$ without ties, $R_i = \sum_{j=1}^n \mathbf 1\{x_j \le x_i\}$. If $X_1, \dots, X_n$ are i.i.d. continuous, $P(R = \pi) = 1/n!$ for every permutation $\pi$, so a single rank has $E[R_i] = (n+1)/2$ and $\mathrm{Var}(R_i) = (n^2 - 1)/12$ (the moments of the discrete uniform distribution on $1, \dots, n$).

**Sign test.** For paired differences $D_i$ with $P(D_i > 0) = 1/2$ under $H_0$ (median 0), $S = \sum_i \mathbf 1\{D_i > 0\} \sim \mathrm{Bin}(n, 1/2)$; two-sided $p = \min\!\left(1,\ 2 \sum_{j \ge \max(s, n-s)} \binom{n}{j} 2^{-n}\right)$.

**Breakdown point.** The smallest fraction of the data that, replaced by arbitrary values, can send an estimator to infinity: $1/n$ for the mean (one value suffices), about $1/2$ for the median, $\lfloor \gamma n \rfloor/n + 1/n$ for the mean trimmed by a fraction $\gamma$ at each end (Exercise 3).

## Computational representation

```python
import math

import numpy as np
from scipy import stats


def midranks(values):
    """Ranks 1..n; tied values share the average of the ranks they occupy."""
    order = sorted(range(len(values)), key=lambda i: values[i])
    ranks = [0.0] * len(values)
    i = 0
    while i < len(order):
        j = i
        while j + 1 < len(order) and values[order[j + 1]] == values[order[i]]:
            j += 1
        for k in range(i, j + 1):
            ranks[order[k]] = (i + j) / 2 + 1
        i = j + 1
    return ranks


def sign_test(diffs):
    """Two-sided sign test: under H0 the number of positive differences is Binomial(n, 1/2); zeros dropped."""
    d = [x for x in diffs if x != 0]
    n, k = len(d), sum(x > 0 for x in d)
    tail = sum(math.comb(n, j) for j in range(max(k, n - k), n + 1)) / 2 ** n
    return k, n, min(1.0, 2 * tail)


# 1. Ranks ignore the scale and tame the outlier (invented normalized counts)
counts = [120, 95, 3400, 150, 95, 110]
print("ranks of counts:     ", midranks(counts))
print("ranks of log2 counts:", midranks([math.log2(x) for x in counts]))
print("scipy rankdata:      ", stats.rankdata(counts).tolist())
print(f"mean {np.mean(counts):.1f}, median {np.median(counts):.1f}")

# 2. Sign test: tumor minus matched normal log2 expression in 10 patients (invented)
diffs = [0.8, 1.2, 0.3, 0.9, -0.4, 0.6, 1.5, 0.2, 0.7, 1.1]
k, n, p = sign_test(diffs)
print(f"sign test: {k} of {n} positive, p = {p:.4f}; scipy binomtest p = {stats.binomtest(k, n).pvalue:.4f}")

# 3. One outlier: log2 expression, 6 vs 6 (invented); then one sample of B replaced by a contaminated value
a = [5.0, 5.3, 4.8, 5.1, 5.2, 4.9]
b = [5.9, 6.1, 5.8, 6.3, 6.0, 5.7]
for label, bb in (("clean", b), ("one outlier", b[:-1] + [15.0])):
    t = stats.ttest_ind(bb, a, equal_var=False).pvalue
    w = stats.mannwhitneyu(bb, a, method="exact").pvalue
    print(f"{label:12s}: Welch t-test p = {t:.2e}, rank-sum p = {w:.5f}")

# 4. Distribution-free: the null distribution of a rank statistic is the same whatever the data
rng = np.random.default_rng(19)
for name, draw in (("normal", rng.normal), ("lognormal", rng.lognormal)):
    x = draw(size=(50_000, 10))
    w = stats.rankdata(x, axis=1)[:, :5].sum(axis=1)      # rank sum of the first 5 of 10 values
    print(f"{name:9s}: rank sum of 5 of 10, mean {w.mean():.2f}, quantiles 2.5/50/97.5 % {np.percentile(w, [2.5, 50, 97.5])}")

# 5. Power, 10 vs 10, alpha 0.05: normal, heavy-tailed (t, 3 df) and lognormal data, same shift on the latent scale
shift, R = 1.0, 20_000
for name, gen in (("normal", lambda s: rng.normal(0, 1, s)),
                  ("t, 3 df", lambda s: rng.standard_t(3, s)),
                  ("lognormal", None)):
    if gen is None:
        x, y = rng.lognormal(0, 1, (R, 10)), rng.lognormal(shift, 1, (R, 10))
    else:
        x, y = gen((R, 10)), gen((R, 10)) + shift
    pt = stats.ttest_ind(y, x, axis=1, equal_var=False).pvalue
    pw = stats.mannwhitneyu(y, x, axis=1).pvalue
    print(f"{name:9s}: power Welch t {np.mean(pt < 0.05):.3f}, rank-sum {np.mean(pw < 0.05):.3f}")
```

```text
ranks of counts:      [4.0, 1.5, 6.0, 5.0, 1.5, 3.0]
ranks of log2 counts: [4.0, 1.5, 6.0, 5.0, 1.5, 3.0]
scipy rankdata:       [4.0, 1.5, 6.0, 5.0, 1.5, 3.0]
mean 661.7, median 115.0
sign test: 9 of 10 positive, p = 0.0215; scipy binomtest p = 0.0215
clean       : Welch t-test p = 1.55e-05, rank-sum p = 0.00216
one outlier : Welch t-test p = 1.61e-01, rank-sum p = 0.00216
normal   : rank sum of 5 of 10, mean 27.51, quantiles 2.5/50/97.5 % [18. 28. 37.]
lognormal: rank sum of 5 of 10, mean 27.49, quantiles 2.5/50/97.5 % [18. 27. 37.]
normal   : power Welch t 0.556, rank-sum 0.510
t, 3 df  : power Welch t 0.307, rank-sum 0.349
lognormal: power Welch t 0.327, rank-sum 0.511
```

## Worked example

> [!example] Tumor against matched normal tissue, three ways (invented data)
> Log2 differences (tumor minus normal) in 10 patients: 0.8, 1.2, 0.3, 0.9, −0.4, 0.6, 1.5, 0.2, 0.7, 1.1.
> 1. **Sign test**: 9 positive of 10, $p = 0.0215$. Assumes only independent patients and a symmetric chance of each sign under $H_0$.
> 2. **Signed-rank test**: the single negative difference (−0.4) has the 3rd smallest magnitude, so $W^- = 3$ and $W^+ = 52$; the exact two-sided p-value is $2 \times 5/1024 = 0.0098$, smaller than the sign test's because it also uses magnitudes ([[Wilcoxon Rank-Sum Test#The signed-rank variant for pairs]]).
> 3. **Paired t-test**: mean difference 0.69, SD 0.55, $t = 3.96$ on 9 df, $p = 0.0033$ (`stats.ttest_1samp`; `stats.wilcoxon` returns the signed-rank result above) ([[Student's t-Test]]). It uses the most information and has the smallest p-value, but relies on approximately normal differences.
> 4. **Reading**: the three agree on the direction and the evidence; with no outlier and roughly symmetric differences, the t-test is reasonable and also gives an interval in log2 units. Had one patient shown a difference of +9 (a sample swap), the t-test would have been distorted and the rank tests would not.

## Common misconceptions

> [!warning] "Nonparametric methods make no assumptions"
> They drop the assumption on the shape of the distribution, not independence or identical distribution under the null. Cells from the same donor are not independent replicates for any test.[^squair]

> [!warning] "Rank tests are much weaker than t-tests"
> On normal data the loss is small (power 0.510 against 0.556 in the simulation); on heavy-tailed or skewed data rank tests are often more powerful. The real weakness is at very small $n$, where too few rank arrangements exist.

> [!warning] "Log-transform the data before a rank test"
> Ranks are unchanged by any increasing transformation, so the test gives exactly the same p-value. Transformations matter for t-tests and for effect sizes, not for rank tests (Exercise 5).

> [!warning] "A rank-sum test compares medians"
> It tests whether the two distributions are the same, with power against one group tending to give larger values. Medians can be equal while the test rejects ([[Wilcoxon Rank-Sum Test#What it tests]]).

## Exercises

> [!question] Exercise 1 (L2)
> Give the midranks of 3, 7, 7, 2, 9, 7.

> [!success]- Solution
> Sorted: 2 (rank 1), 3 (rank 2), 7, 7, 7 (ranks 3, 4, 5, average 4), 9 (rank 6). In the original order: 2, 4, 4, 1, 6, 4. `midranks([3, 7, 7, 2, 9, 7])` returns `[2.0, 4.0, 4.0, 1.0, 6.0, 4.0]`.

> [!question] Exercise 2 (L2)
> In 12 paired samples, 10 differences are positive and 2 negative. Compute the two-sided sign-test p-value by hand.

> [!success]- Solution
> $P(S \ge 10) = (\binom{12}{10} + \binom{12}{11} + \binom{12}{12})/2^{12} = (66 + 12 + 1)/4096 = 79/4096$; two-sided $p = 158/4096 = 0.0386$, as `sign_test` returns.

> [!question] Exercise 3 (L2, Python)
> Take 10 log2 expression values around 5 and replace $k = 0, 1, 2, 4, 5$ of them by $10^6$. Compare the mean, the median and the 10 % trimmed mean (`stats.trim_mean(z, 0.1)`). What is the breakdown point of each?

> [!success]- Solution
> ```python
> x = np.array([5.0, 5.3, 4.8, 5.1, 5.2, 4.9, 5.0, 5.2, 4.9, 5.1])
> for k in (0, 1, 2, 4, 5):
>     z = x.copy()
>     z[:k] = 1e6
>     print(k, round(np.mean(z), 2), round(np.median(z), 2), round(stats.trim_mean(z, 0.1), 2))
> # 0 5.05 5.05 5.05
> # 1 100004.55 5.1 5.09
> # 2 200004.02 5.1 125004.42
> # 4 400003.03 5.2 375003.18
> # 5 500002.51 500002.6 500002.52
> ```
> One bad value breaks the mean (breakdown $1/10$). The 10 % trimmed mean drops one value at each end, so it survives one outlier and breaks at two ($2/10$). The median survives four of ten and breaks at five (about $1/2$).

> [!question] Exercise 4 (L3)
> Explain why the rank vector of $n$ i.i.d. continuous observations is uniform over the $n!$ permutations, and why this fails if (a) the observations have ties, (b) they come from two different distributions, (c) they come from 3 donors with 100 cells each.

> [!success]- Solution
> i.i.d. observations are exchangeable: any permutation of $(X_1, \dots, X_n)$ has the same joint distribution, and continuity makes ties impossible, so each of the $n!$ orderings has probability $1/n!$. (a) With ties (zeros in single-cell data), midranks are needed and the null distribution must be adjusted for the tie pattern. (b) Under the alternative, values from one distribution tend to take higher ranks: this is what the test detects. (c) Cells of one donor share a donor effect, so they are not exchangeable with cells of another donor; the null distribution assumes 300 independent units when there are 3, and p-values are far too small.

> [!question] Exercise 5 (L3, Python)
> For invented raw counts A = 30, 45, 38, 52, 41 and B = 60, 410, 75, 88, 66, compare the Welch t-test and the exact rank-sum test on the raw and on the log2 scale. Explain the four p-values.

> [!success]- Solution
> ```python
> raw_a, raw_b = [30, 45, 38, 52, 41], [60, 410, 75, 88, 66]
> for lab, f in (("raw", lambda v: v), ("log2", np.log2)):
>     print(lab, round(stats.ttest_ind(f(raw_b), f(raw_a), equal_var=False).pvalue, 4),
>           round(stats.mannwhitneyu(f(raw_b), f(raw_a), method="exact").pvalue, 4))
> # raw 0.2192 0.0079
> # log2 0.0595 0.0079
> ```
> All B values exceed all A values, the most extreme rank arrangement: the rank-sum p-value is $2/\binom{10}{5} = 0.0079$ on both scales. The t-test depends on the scale: on raw counts the value 410 inflates B's variance and $p = 0.22$; on the log scale the outlier shrinks and $p = 0.06$. The rank test is indifferent to the choice; the t-test is not.

## Mastery checklist

- [ ] 1 Recognized: I can define nonparametric and distribution-free methods and name the rank counterpart of the t-test, ANOVA and Pearson correlation.
- [ ] 2 Understood: I can explain why ranks give distribution-free tests, why they resist outliers and what they still assume.
- [ ] 3 Practiced: I can compute midranks, a sign test and rank tests in Python and compare their power with parametric tests by simulation.
- [ ] 4 Applied: I chose between a parametric and a rank-based analysis on real expression data after looking at scale, outliers and the unit of replication.
- [ ] 5 Explained: I can teach exchangeability, breakdown points, the power trade-off and why pseudoreplication defeats rank tests as much as t-tests.

## References

[^ph525]: [[HarvardX PH525x - Data Analysis for the Life Sciences]], PH525.1x (robust summaries and non-parametric statistics for life-science data).
[^wilcoxon]: [[Wilcoxon 1945 - Individual Comparisons by Ranking Methods]], *Biometrics Bulletin* 1(6):80-83: rank-sum test for unpaired and signed-rank test for paired comparisons.
[^mann]: [[Mann 1947 - On a Test of Whether One of Two Random Variables Is Stochastically Larger than the Other]], *The Annals of Mathematical Statistics* 18(1):50-60: the $U$ statistic from the relative ranks of two samples.
[^squair]: [[Squair 2021 - Confronting False Discoveries in Single-Cell Differential Expression]], *Nature Communications* 12 (2021): false discoveries of methods that treat cells as independent; pseudobulk methods accounting for between-replicate variation.
[^bolstad]: [[Bolstad 2003 - A Comparison of Normalization Methods for High Density Oligonucleotide Array Data]]: quantile normalization among complete-data normalization methods.
[^irizarry]: [[Irizarry 2003 - Exploration, Normalization, and Summaries of High Density Oligonucleotide Array Probe Level Data]]: RMA, a robust multi-array average of probe-level data.
