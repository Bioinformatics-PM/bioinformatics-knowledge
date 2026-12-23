---
aliases:
  - ECDF
  - Empirical CDF
  - Empirical Distribution Function
  - EDF
  - Fonction de répartition empirique
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Cumulative Distribution Function]]"
  - "[[Quantile]]"
  - "[[Frequency Distribution]]"
  - "[[Histogram]]"
related:
  - "[[Kolmogorov-Smirnov Test]]"
  - "[[Q-Q Plot]]"
  - "[[Kernel Density Estimation]]"
  - "[[P-Value]]"
  - "[[Uniform Distribution]]"
  - "[[False Discovery Rate]]"
  - "[[Bootstrap]]"
  - "[[Box Plot]]"
  - "[[Sequencing Coverage]]"
projects: []
sources:
  - "[[All of Statistics (Wasserman)]]"
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[Modern Statistics for Modern Biology (Holmes)]]"
  - "[[Python Documentation]]"
---

# Empirical Cumulative Distribution Function

> [!abstract]
> The empirical cumulative distribution function (ECDF) of a sample gives, for every value $x$, the fraction of observations at or below $x$: a staircase from 0 to 1 that shows the whole distribution without bins and lets several samples, of any sizes, be compared on one plot.

## Definition

For observations $x_1, \dots, x_n$, the **empirical cumulative distribution function** is

$$\hat F_n(x) = \frac{1}{n} \sum_{i=1}^{n} \mathbf 1[x_i \le x],$$

the [[Cumulative Distribution Function]] of the distribution that puts mass $1/n$ on each observation.[^wass7] It is a right-continuous step function, 0 below the smallest observation and 1 from the largest on, with a jump of $1/n$ at each observation ($k/n$ at a value observed $k$ times).

> [!tip] In plain words
> Count the observations at or below $x$, and divide by $n$. The symbol $\mathbf 1$ is worth 1 when its condition holds and 0 otherwise. With the values 2, 5, 5 and 9, the function equals 3/4 at $x = 6$.

## Why it matters

- **Comparing distributions between conditions.** Overlaid ECDFs compare expression distributions of a gene across conditions, or of all genes across libraries before and after [[Count Normalization]], with no bin to choose and samples of different sizes on the same 0-1 scale.
- **Diagnosing p-values.** A p-value from a continuous test statistic is uniform under the null hypothesis,[^blitz5] so the ECDF of p-values from a genome-wide screen follows the diagonal $\hat F(t) = t$ where nulls dominate and rises above it near 0 where real effects exist. The p-value histogram is the binned view of the same information.[^msmb]
- **Coverage curves.** For integer depths, the fraction of target bases with depth at least $d$ is $1 - \hat F(d - 1)$: the cumulative coverage curve of a sequencing run is a flipped ECDF ([[Sequencing Coverage]]).
- **Foundation of other tools.** [[Q-Q Plot|Q-Q plots]] compare the quantiles it defines, the [[Kolmogorov-Smirnov Test]] measures the largest gap between two of them, and the [[Bootstrap]] resamples from it: drawing with replacement from the data is drawing from $\hat F_n$.

## Core (L2)

![[ecdf-two-samples-and-p-values.svg]]

**Building one.** Sort the data, $x_{(1)} \le \dots \le x_{(n)}$. Without ties, $\hat F_n(x_{(i)}) = i/n$: the $i$-th smallest value sits at height $i/n$, and the curve stays flat until the next observation. Tied values make one taller step. Nothing is grouped or smoothed, so the ECDF keeps every observation, unlike a [[Histogram]], whose picture depends on the bins.

**Reading it in two directions.**

- *Vertically*: at a value $x$, the height is the proportion of observations $\le x$. In panel A, half of the control measurements are at or below 3.4.
- *Horizontally*: at a level $p$, the curve gives the $p$-quantile, the smallest observation with $\hat F_n(x) \ge p$ ([[Quantile]], whose conventions interpolate between steps). The median is where the curve crosses 0.5.

**Comparing samples.** A curve lying to the right means larger values. The **vertical** gap at a fixed $x$ is a difference of proportions (at 3.4, the proportions at or below are 0.5 for control and 0.17 for treated); the **horizontal** gap at a fixed $p$ is a difference of quantiles ("the treated median is 2.1 log2 units higher"). Curves that cross describe distributions differing in spread or shape, not by a simple shift. The largest vertical gap, $D$, is the statistic of the [[Kolmogorov-Smirnov Test]] (panel A: $D = 1/3$).

**Shape.** Steep segments are where data are dense (modes), flat ones are gaps, and the tails are the long flat approaches to 0 and 1. Steepness is the density, which the eye judges less well than heights: use the ECDF to compare samples and read proportions, and a [[Histogram]] or [[Kernel Density Estimation|density estimate]] to see modes.

**Bio: p-values (panel B).** Simulated screen of 10,000 genes, 9,000 without effect (uniform p-values) and 1,000 with effects (p-values piled up near 0). The null-only ECDF follows the diagonal; the full ECDF rises steeply to about 0.07 by $p = 0.01$, then climbs with slope about 0.9, the null fraction (see Advanced). An ECDF **below** the diagonal near 0 signals the opposite problem, a conservative test, typical of discrete tests on low counts ([[Cumulative Distribution Function#Discrete p-values are conservative]]).

## Advanced (L3)

**An estimator with exact properties.** At a fixed $x$, $n \hat F_n(x)$ counts successes among $n$ independent trials with probability $F(x)$, so it is binomial ([[Binomial Distribution]]):[^wass7]

$$\mathbb E[\hat F_n(x)] = F(x), \qquad \operatorname{Var}[\hat F_n(x)] = \frac{F(x)\,(1 - F(x))}{n}.$$

> [!tip] In plain words
> On average over many samples ($\mathbb E$), the observed share of values up to $x$ equals the true share. Its spread shrinks as $n$ grows: for a true share of 0.5 and 100 observations, the variance is 0.0025, a standard deviation of 0.05.

The estimate is unbiased, and its standard error is largest at the median, where it equals $1/(2\sqrt n)$.

**Uniform convergence and a band.** The Glivenko-Cantelli theorem states that $\sup_x |\hat F_n(x) - F(x)| \to 0$ almost surely: the whole curve converges, not only each point.[^wass7] The Dvoretzky-Kiefer-Wolfowitz (DKW) inequality makes this quantitative for every $n$ and every $F$:[^wass7]

$$P\Big(\sup_x |\hat F_n(x) - F(x)| > \varepsilon\Big) \le 2 e^{-2 n \varepsilon^2}.$$

> [!tip] In plain words
> $\sup_x$ picks the place where the two curves are furthest apart. The chance that even this worst gap exceeds $\varepsilon$ falls very fast with more data: for a gap of 0.1, at most 27 % with 100 observations, less than 1 in 10,000 with 500.

Setting the right side to $\alpha$ gives a band $\hat F_n(x) \pm \varepsilon_n$, $\varepsilon_n = \sqrt{\ln(2/\alpha) / (2n)}$, that contains the true $F$ **everywhere at once** with probability at least $1 - \alpha$.[^wass7] For 10,000 p-values, $\varepsilon_n = 0.0136$: a gap from the diagonal larger than that is unlikely to be sampling noise alone.

**The plug-in principle.** The mean, variance, median and quantiles of a sample are the same quantities computed on $\hat F_n$ instead of $F$: a sample statistic is a functional $T(\hat F_n)$ estimating $T(F)$.[^wass7] The bootstrap pushes the idea further, simulating new samples from $\hat F_n$ ([[Bootstrap]]).

**Estimating the null fraction.** If a proportion $\pi_0$ of tests are null and the others have p-value CDF $F_1$, the p-value CDF is $F(t) = \pi_0\, t + (1 - \pi_0)\, F_1(t)$. Above some $\lambda$ almost all true effects already have $p < \lambda$, so $F_1(\lambda) \approx 1$ and

$$\hat\pi_0 = \frac{1 - \hat F_n(\lambda)}{1 - \lambda}.$$

> [!tip] In plain words
> Beyond $\lambda$, nearly all p-values come from true nulls, which spread evenly, so a share $1 - \lambda$ of the nulls lands there. Dividing the observed share by it gives the proportion of nulls. If 45 % of p-values exceed 0.5, that is 0.45/0.5, or 90 %.

Because $F_1(\lambda) < 1$ in practice, $\hat\pi_0$ errs upward (conservatively): 0.911 for a true 0.9 in the simulation below. Estimates of $\pi_0$ sharpen [[False Discovery Rate]] procedures.

## Mathematical representation

- $\hat F_n(x) = \frac{1}{n} \sum_{i=1}^n \mathbf 1[x_i \le x]$. With distinct values $v_1 < \dots < v_m$ observed $c_1, \dots, c_m$ times, $\hat F_n(v_j) = \frac{1}{n} \sum_{l \le j} c_l$ ([[Frequency Distribution|cumulative relative frequency]]).
- Generalized inverse: $\hat Q_n(p) = \inf\{x : \hat F_n(x) \ge p\} = x_{(\lceil n p \rceil)}$ for $0 < p \le 1$.
- Sampling properties: $n \hat F_n(x) \sim \mathrm{Bin}(n, F(x))$; DKW band $\hat F_n \pm \sqrt{\ln(2/\alpha)/(2n)}$.
- Two-sample gap: $D_{n,m} = \sup_x |\hat F_n(x) - \hat G_m(x)|$. Both functions are constant between pooled data points and right-continuous, so the supremum is attained at a data point.
- Invariance: for strictly increasing $g$, the sample $g(x_1), \dots, g(x_n)$ has ECDF $\hat F^{g}_n(g(x)) = \hat F_n(x)$. Gaps between ECDFs, hence $D$, are unchanged by a log transformation ([[Data Transformation]]).

## Computational representation

Sort once ($O(n \log n)$), then each evaluation is a binary search: `bisect_right` returns the number of sorted values $\le x$.[^pydoc] NumPy's `np.searchsorted(xs, x, side="right") / n` does the same on arrays.

```python
from bisect import bisect_right
import math
import random


def ecdf(data):
    """Return F_hat, the function x -> fraction of observations <= x."""
    xs = sorted(data)
    n = len(xs)
    return lambda x: bisect_right(xs, x) / n


def ecdf_quantile(data, p):
    """Generalized inverse: the smallest observation x with F_hat(x) >= p."""
    xs = sorted(data)
    k = max(1, math.ceil(p * len(xs) - 1e-12))
    return xs[k - 1]


def ks_distance(a, b):
    """Largest vertical gap between two ECDFs (checked at the pooled data points)."""
    fa, fb = ecdf(a), ecdf(b)
    return max(abs(fa(x) - fb(x)) for x in set(a) | set(b))


# Invented p-values: 9,000 null genes (uniform) and 1,000 true effects (pile up near 0).
random.seed(1)
null = [random.random() for _ in range(9000)]
alt = [random.betavariate(0.1, 1) for _ in range(1000)]
pvals = null + alt
F = ecdf(pvals)
print("F_hat(0.05) all genes :", round(F(0.05), 4), " expected under the null: 0.05")
print("F_hat(0.05) null only :", round(ecdf(null)(0.05), 4))
print("pi0 estimate, lambda=0.5:", round((1 - F(0.5)) / (1 - 0.5), 3), " true: 0.9")
print("median p-value:", round(ecdf_quantile(pvals, 0.5), 4))
print("KS distance null vs all:", round(ks_distance(null, pvals), 4))
eps = math.sqrt(math.log(2 / 0.05) / (2 * len(pvals)))
print("DKW 95% band half-width, n = 10,000:", round(eps, 4))
```

```text
F_hat(0.05) all genes : 0.1202  expected under the null: 0.05
F_hat(0.05) null only : 0.0524
pi0 estimate, lambda=0.5: 0.911  true: 0.9
median p-value: 0.4485
KS distance null vs all: 0.0695
DKW 95% band half-width, n = 10,000: 0.0136
```

The $\varepsilon$ in `ecdf_quantile` guards against floating-point products such as $0.5 \times 6$ landing a hair above an integer.

## Worked example

> [!example] One gene, two conditions (invented log2 expression, panel A)
> Control: 2.1, 3.4, 3.4, 5.0, 6.2, 7.5. Treated: 3.0, 4.8, 5.5, 6.9, 7.1, 8.8.
> 1. **Steps.** Each sample has $n = 6$, so steps are $1/6$; the tied control value 3.4 gives a step of $2/6$.
> 2. **Table at the pooled values** ($\hat F_c$, $\hat F_t$, difference):
> ```text
> x     2.1   3.0   3.4   4.8   5.0   5.5   6.2   6.9   7.1   7.5   8.8
> Fc    .167  .167  .500  .500  .667  .667  .833  .833  .833  1     1
> Ft    0     .167  .167  .333  .333  .500  .500  .667  .833  .833  1
> Fc-Ft .167  0     .333  .167  .333  .167  .333  .167  0     .167  0
> ```
> 3. **Reading.** $\hat F_t \le \hat F_c$ everywhere: the treated curve lies to the right, every treated quantile is at least the control one. Medians: $x_{(3)} = 3.4$ (control) and $5.5$ (treated), a horizontal gap of 2.1.
> 4. **Largest gap.** $D = 1/3$, first reached at $x = 3.4$. With six values per group this is weak evidence: `scipy.stats.ks_2samp` returns $D = 0.333$ with p-value 0.931. A consistent shift seen in many genes, or in many cells, is what makes such curves convincing.

## Common misconceptions

> [!warning] "The steeper curve has more data"
> Every ECDF climbs from 0 to 1 whatever $n$. Steepness shows where values are dense, not how many there are. Sample size shows only in the size of the steps and in the width of the DKW band.

> [!warning] "Vertical and horizontal gaps say the same thing"
> A vertical gap compares proportions at a fixed value; a horizontal gap compares values at a fixed proportion. For expression, the horizontal gap at $p = 0.5$ is the difference of medians on the log scale, a fold change of medians; the vertical gap is not.

> [!warning] "$\le$ or $<$ does not matter"
> It matters for discrete data. $\hat F(x)$ includes the observations equal to $x$, so for integer depths the fraction of bases with depth $\ge 10$ is $1 - \hat F(9)$, not $1 - \hat F(10)$.

> [!warning] "A p-value ECDF above the diagonal proves many true effects"
> It proves only that the p-values are not uniform. Real effects produce excess near 0 with a straight segment of slope $\pi_0$ beyond it; a miscalibrated test (an ignored dependence, confounding, a wrong null model) lifts the whole curve. A [[Q-Q Plot]] of the p-values separates the two patterns more clearly.

## Exercises

> [!question] Exercise 1 (L2)
> Depths at 8 positions: 3, 5, 5, 5, 8, 10, 12, 12. Give $\hat F(4.9)$, $\hat F(5)$, $\hat F(7)$ and $\hat F(12)$, the median by the generalized inverse, and the fraction of positions with depth at least 8.

> [!success]- Solution
> $\hat F(4.9) = 1/8 = 0.125$; at 5 the curve jumps by $3/8$, so $\hat F(5) = 4/8 = 0.5$; $\hat F(7) = 0.5$ (no value between 5 and 8); $\hat F(12) = 1$. The median is the smallest $x$ with $\hat F(x) \ge 0.5$, i.e. 5. Depth $\ge 8$: $1 - \hat F(7) = 0.5$ (with the `ecdf` above: `0.125 0.5 0.5 1.0 0.5`).

> [!question] Exercise 2 (L2)
> In a screen of 20,000 genes, the ECDF of p-values gives $\hat F(0.01) = 0.06$. How many p-values below 0.01 would a global null produce? Show that at least about 1,010 genes must have true effects (assuming null p-values are uniform).

> [!success]- Solution
> A global null gives $0.01 \times 20{,}000 = 200$; the screen has 1,200. From $F(t) = \pi_0 t + (1 - \pi_0) F_1(t) \le \pi_0 t + (1 - \pi_0)$, we get $1 - \pi_0 \ge \dfrac{F(t) - t}{1 - t} = \dfrac{0.05}{0.99}$, so at least $0.0505 \times 20{,}000 \approx 1{,}010$ non-null genes (in expectation; the bound is reached only if all of them have $p < 0.01$).

> [!question] Exercise 3 (L3)
> Prove that $\hat F_n(x)$ is unbiased with variance $F(x)(1 - F(x))/n$. For $n = 100$ cells, what is the largest possible standard error of an ECDF value, and where does it occur?

> [!success]- Solution
> $\hat F_n(x)$ is the mean of the indicators $\mathbf 1[X_i \le x]$, independent Bernoulli variables with parameter $F(x)$, mean $F(x)$ and variance $F(x)(1 - F(x))$; the mean of $n$ of them has the same mean and variance divided by $n$. The function $u(1 - u)$ peaks at $u = 1/2$, so the largest standard error is $\sqrt{0.25/100} = 0.05$, at the median. The tails are estimated more precisely in absolute terms, less in relative terms.

> [!question] Exercise 4 (L3, Python)
> Check by simulation that the 95 % DKW band covers the true CDF of a Uniform(0, 1) sample at least 95 % of the time, for $n = 50$ and $n = 5{,}000$.

> [!success]- Solution
> For $F(x) = x$ the largest gap is reached next to an order statistic, so it is $\max_i \max\big(\tfrac{i}{n} - u_{(i)},\ u_{(i)} - \tfrac{i - 1}{n}\big)$.
> ```python
> import math
> import numpy as np
>
> rng = np.random.default_rng(5)
>
>
> def sup_gap_uniform(n):
>     """sup_x |F_hat(x) - x| for n Uniform(0, 1) draws (attained at the order statistics)."""
>     u = np.sort(rng.random(n))
>     i = np.arange(n)
>     return max(((i + 1) / n - u).max(), (u - i / n).max())
>
>
> for n in (50, 5000):
>     eps = math.sqrt(math.log(2 / 0.05) / (2 * n))
>     covered = np.mean([sup_gap_uniform(n) <= eps for _ in range(4000)])
>     print(f"n={n:5d}  half-width={eps:.4f}  coverage={covered:.3f}")
> ```
> Output: `n=   50  half-width=0.1921  coverage=0.957` and `n= 5000  half-width=0.0192  coverage=0.952`. The band holds for every $n$ and is nearly exact for large $n$; it narrows as $1/\sqrt n$ (100 times more data, 10 times narrower). With 4,000 replicates the coverage estimate itself has a standard error of about 0.003.

> [!question] Exercise 5 (L3)
> Show that the two-sample gap $D$ is unchanged when both samples are log-transformed, and check it on the invented raw counts control = 4, 10, 10, 31, 73, 180 and treated = 8, 27, 44, 119, 134, 446 with $\log_2(x + 1)$. Why is this a strength and a limit?

> [!success]- Solution
> For strictly increasing $g$, $g(x_i) \le g(x) \iff x_i \le x$, so both ECDFs are relabelled along the axis by the same $g$ and every vertical gap is preserved. With `ks_distance` from above, the raw and log counts both give `0.3333`. Strength: the comparison does not depend on the scale chosen, which is why ECDF-based tests need no transformation. Limit: the picture does change, since equal horizontal distances mean different things on raw and log axes; choose the axis for reading, not for the statistic ([[Data Transformation]]).

## Mastery checklist

- [ ] 1 Recognized: I can define the ECDF as the fraction of observations $\le x$ and sketch one.
- [ ] 2 Understood: I can read proportions and quantiles off an ECDF, explain vertical versus horizontal gaps, and what a p-value ECDF above or below the diagonal means.
- [ ] 3 Practiced: I can compute ECDFs with ties, the two-sample gap $D$, the DKW band and $\hat\pi_0$ in Python.
- [ ] 4 Applied: I compared expression or coverage distributions of real samples with overlaid ECDFs and checked a real p-value distribution.
- [ ] 5 Explained: I can explain why the ECDF is an unbiased, uniformly consistent estimator with a distribution-free band, and how the plug-in principle and the bootstrap rest on it.

## References

[^wass7]: [[All of Statistics (Wasserman)]], ch. 7 "Estimating the CDF and Statistical Functionals" (empirical distribution function, its mean and variance, Glivenko-Cantelli theorem, DKW inequality and confidence band, plug-in estimators).
[^blitz5]: [[Introduction to Probability (Blitzstein)]], 2nd ed., ch. 5 "Continuous Random Variables" (universality of the uniform: $F(X)$ is uniform for continuous $F$).
[^msmb]: [[Modern Statistics for Modern Biology (Holmes)]], treatment of multiple testing (the p-value histogram).
[^pydoc]: [[Python Documentation]], Library Reference, `bisect` module.
