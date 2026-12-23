---
aliases:
  - CLT
  - Normal Approximation of Sums
  - Théorème central limite
  - Théorème de la limite centrale
tags:
  - type/concept
  - domain/statistics
  - domain/mathematics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Random Variable]]"
  - "[[Expected Value]]"
  - "[[Variance]]"
  - "[[Independence (Probability)]]"
  - "[[Normal Distribution]]"
  - "[[Cumulative Distribution Function]]"
  - "[[Law of Large Numbers]]"
related:
  - "[[Sampling Distribution]]"
  - "[[Binomial Distribution]]"
  - "[[Poisson Distribution]]"
  - "[[Exponential Distribution]]"
  - "[[Gamma Distribution]]"
  - "[[Covariance]]"
  - "[[Student's t-Test]]"
  - "[[Hypothesis Testing]]"
  - "[[Confidence Interval]]"
  - "[[Monte Carlo Method]]"
  - "[[Extreme Value Distribution]]"
  - "[[Log Fold Change]]"
projects: []
sources:
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[Harvard Stat 110 - Probability]]"
  - "[[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]]"
  - "[[MIT 18.05 - Introduction to Probability and Statistics]]"
  - "[[Introductory Statistics (OpenStax)]]"
---

# Central Limit Theorem

> [!abstract]
> Add up many independent random quantities, none of which dominates, and the total is approximately normal whatever the shape of each piece: this is why counts, averages and test statistics can be read with a normal table, and the conditions tell you exactly when that shortcut breaks.

## Definition

Let $X_1, X_2, \dots$ be independent and identically distributed (i.i.d.) random variables with mean $\mu$ and finite variance $\sigma^2 > 0$, and let $S_n = X_1 + \dots + X_n$. The **central limit theorem** (CLT) states that the standardized sum converges in distribution to the standard normal:[^blitz][^stat110][^6041]

$$Z_n = \frac{S_n - n\mu}{\sigma\sqrt{n}} = \frac{\sqrt{n}\,(\bar X_n - \mu)}{\sigma} \xrightarrow{\ d\ } \mathcal{N}(0, 1), \qquad \text{i.e. } P(Z_n \le z) \to \Phi(z) \text{ for every } z.$$

> [!tip] In plain words
> Take a sum of many independent draws, subtract the expected total, divide by its typical spread. Whatever the shape of the original values (with finite variance), the result gets closer to the standard bell curve as $n$ grows. $\Phi(z)$ is the area left of $z$.

In practice: for large $n$, $S_n \approx \mathcal{N}(n\mu,\, n\sigma^2)$ and $\bar X_n \approx \mathcal{N}(\mu,\, \sigma^2/n)$.[^os7]

## Why it matters

- **Normal approximation of large counts.** An allele count, a read depth or the number of occurrences of a k-mer is a sum of many small indicator contributions. With a large expected count it is approximately normal, which gives z-scores and quick intervals ([[Binomial Distribution]], [[Poisson Distribution]], [[Sequencing Coverage]]).
- **Tests and intervals on means.** z-tests, t-tests and the usual 95 % interval $\bar x \pm 1.96\,\widehat{\mathrm{SE}}$ need the *mean* to be approximately normal, not the data ([[Student's t-Test]], [[Confidence Interval]], [[Sampling Distribution]]).
- **Error bars on simulations.** A [[Monte Carlo Method|Monte Carlo]] estimate is a mean of independent replicates, so its error is approximately normal with standard deviation $\sigma/\sqrt{R}$ for $R$ replicates.
- **Knowing when it fails.** Rare-variant counts, the tiny p-values of genome-wide scans, the best score of a database search and correlated replicates are exactly the cases where the normal approximation misleads.

## Core (L2)

### Two forms of one statement

The mean and variance of a sum come from linearity and independence alone: $E[S_n] = n\mu$ and $\mathrm{Var}(S_n) = n\sigma^2$ ([[Expected Value]], [[Variance]]). The [[Law of Large Numbers]] adds that $\bar X_n \to \mu$. The CLT adds the **shape** of the fluctuations around $\mu$: they are of order $\sigma/\sqrt{n}$ and normal.[^blitz] The sum form ($S_n$, spread growing like $\sqrt n$) and the mean form ($\bar X_n$, spread shrinking like $1/\sqrt n$) are the same statement rescaled.

```mermaid
flowchart LR
    X["X1, ..., Xn<br/>independent, same law<br/>mean μ, finite variance σ²"] --> S["sum S = X1 + ... + Xn<br/>mean nμ, variance nσ²"]
    S --> Z["standardize<br/>Z = (S − nμ) / (σ√n)"]
    Z --> N["approximately N(0, 1)<br/>for large n"]
    N --> U["z-scores, p-values,<br/>intervals for counts and means"]
```

The figure shows the theorem at work on a strongly skewed variable, the exponential waiting time ([[Exponential Distribution]]), whose sums are gamma distributed ([[Gamma Distribution]]). The density of $Z_n$ is computed exactly, not simulated:

![[clt-standardized-exponential-sums.svg]]

Two things to notice: the convergence is visible but slow (the skewness of the sum decays like $1/\sqrt{n}$, derived below), and the right tail converges last.

### Counts are sums

A $\mathrm{Bin}(n, p)$ count is a sum of $n$ Bernoulli indicators, and for integer $\lambda$ a $\mathrm{Pois}(\lambda)$ count is a sum of $\lambda$ independent $\mathrm{Pois}(1)$ counts, so both are approximately normal when their **expected count** is large ([[Binomial Distribution#Deeper (L2)]], [[Poisson Distribution]]).[^blitz] The condition is on the expected count, not on $n$: 2,000 sites with a mutation probability of 0.001 give an expected count of 2, and that count is Poisson-like and skewed however large $n$ is (Exercise 2).

### Why tests on means work

Under a null hypothesis $\mu = \mu_0$, the statistic $(\bar X_n - \mu_0)/(\sigma/\sqrt n)$ is approximately $\mathcal{N}(0, 1)$ for any data distribution with finite variance: the CLT turns a question about an unknown distribution into a question about $\Phi$ ([[Hypothesis Testing]], [[P-Value]]). Replacing $\sigma$ by the sample standard deviation $S$ changes little for large $n$, because $S \to \sigma$ by the law of large numbers. For small samples of normal data the exact answer is the t-distribution ([[Student's t-Test]]); for small samples of skewed data neither is exact, and the CLT is the reason the t-test still works reasonably once $n$ is large enough for the skewness of $\bar X_n$ to fade.

### When it fails

1. **Rare events.** A small expected count stays discrete and skewed: use the Poisson or the exact binomial.
2. **No finite variance.** The hypothesis $\sigma^2 < \infty$ is essential. For the Cauchy distribution (no mean, no variance), the mean of 1,000 draws is as spread out as a single draw (code below).
3. **Dependence.** Correlated observations (technical replicates of one library, linked sites, overlapping windows) add covariance terms to $\mathrm{Var}(S_n)$; using $n\sigma^2$ then underestimates the spread ([[Covariance]], [[Sampling Distribution]]).
4. **Far tails.** The CLT controls $P(Z_n \le z) - \Phi(z)$ in absolute terms. A tail probability of $10^{-6}$ can be wrong by a large *factor* even when the centre fits well (worked example).
5. **Maxima are not sums.** The best local alignment score among many candidates is a maximum, and maxima follow an [[Extreme Value Distribution]], which is why [[BLAST]] E-values do not use the normal.

## Advanced (L3)

### Why the normal: the MGF proof in four lines

Standardize $Y_i = (X_i - \mu)/\sigma$ (mean 0, variance 1) and assume its moment generating function $M(t) = E[e^{tY}]$ exists near 0. Its expansion is $M(t) = 1 + t^2/2 + o(t^2)$. Since $Z_n = \sum Y_i / \sqrt n$ and the $Y_i$ are independent,

$$M_{Z_n}(t) = M\!\left(\frac{t}{\sqrt n}\right)^{n} = \left(1 + \frac{t^2}{2n} + o\!\left(\frac1n\right)\right)^{n} \longrightarrow e^{t^2/2},$$

the MGF of $\mathcal{N}(0,1)$. Convergence of MGFs implies convergence in distribution, which ends the proof; this is the route taught in Stat 110.[^blitz][^stat110] The proof shows where the normal comes from: only the first two moments survive the $1/\sqrt n$ scaling, so every distribution with the same mean and variance gives the same limit.

> [!tip] In plain words
> The moment generating function $M$ works like a signature of a distribution, and adding independent variables multiplies their signatures. Here $n$ identical factors, each very close to 1, multiply to $e^{t^2/2}$ in the limit, which is the signature of the standard bell curve.

### How fast: skewness and tails

Cumulants of independent variables add. If $X$ has skewness $\gamma = E[(X-\mu)^3]/\sigma^3$, the third central moment of $S_n$ is $nE[(X-\mu)^3]$ and its variance $n\sigma^2$, so

$$\gamma(S_n) = \frac{n\,\gamma\sigma^3}{(n\sigma^2)^{3/2}} = \frac{\gamma}{\sqrt n}.$$

> [!tip] In plain words
> Skewness measures how lopsided a distribution is. The lopsidedness of the sum grows like $n$, but it is compared with the spread cubed, which grows faster, like $n^{3/2}$. So the sum gets more and more symmetric: with 100 terms, its skewness is 10 times smaller.

Quadrupling $n$ only halves the skewness. The exponential has $\gamma = 2$, so a sum of 32 waits still has skewness 0.35, the asymmetry visible in the figure. The practical consequence: the more skewed the data and the further into the tail you read, the larger $n$ must be. For tail probabilities far below the conventional 0.05, prefer exact distributions, permutation or simulation.

### The delta method: smooth functions of means

If $\bar X_n \approx \mathcal{N}(\mu, \sigma^2/n)$ and $g$ is differentiable with $g'(\mu) \neq 0$, a first-order Taylor expansion $g(\bar X_n) \approx g(\mu) + g'(\mu)(\bar X_n - \mu)$ gives

$$g(\bar X_n) \approx \mathcal{N}\!\left(g(\mu),\ g'(\mu)^2 \frac{\sigma^2}{n}\right).$$

> [!tip] In plain words
> Near $\mu$, the curve $g$ is almost a straight line with slope $g'(\mu)$. A straight line keeps the bell shape and multiplies the spread by the slope, so the variance by the slope squared. A steep $g$ amplifies the noise, a flat one dampens it.

Bio: for a Poisson count with mean $\mu$ (variance $\mu$) and $g(x) = \log_2 x$, $\mathrm{Var}(\log_2 X) \approx \frac{1}{\mu (\ln 2)^2}$. Low counts give noisy log ratios, which is why a [[Log Fold Change]] between two genes with 10 reads each is far less reliable than one between genes with 1,000 reads (Exercise 4).

## Mathematical representation

- **Setting**: $X_1, \dots, X_n$ i.i.d., $E[X_i] = \mu$, $0 < \mathrm{Var}(X_i) = \sigma^2 < \infty$; $S_n = \sum_{i=1}^n X_i$; $\bar X_n = S_n/n$.
- **Scaling**: $E[S_n] = n\mu$, $\mathrm{Var}(S_n) = n\sigma^2$, so $Z_n = (S_n - n\mu)/(\sigma\sqrt n)$ has mean 0 and variance 1 for every $n$. The CLT concerns its shape.
- **Convergence in distribution**: $Z_n \xrightarrow{d} Z$ means $F_{Z_n}(z) \to F_Z(z)$ at every continuity point $z$ of $F_Z$; here $F_Z = \Phi$, which is continuous everywhere.[^blitz]
- **Approximations used in practice** ($\approx$ means "for large $n$"):

$$P(S_n \le s) \approx \Phi\!\left(\frac{s - n\mu}{\sigma\sqrt n}\right), \qquad P\big(|\bar X_n - \mu| \le 1.96\,\sigma/\sqrt n\big) \approx 0.95.$$

> [!tip] In plain words
> On the left, count how many standard deviations separate $s$ from the expected total, then read the area under the bell curve up to there. On the right: about 95 times in 100, the sample average lands within 1.96 standard errors of the true mean.

- **Integer-valued sums**: when $S_n$ only takes integer values, $P(S_n \ge s) \approx 1 - \Phi\big((s - 0.5 - n\mu)/(\sigma\sqrt n)\big)$ (continuity correction).

## Computational representation

The CLT is checked, not trusted: compute the exact distribution when you can, and compare tails with $\Phi$. A sum of $n$ independent $\mathrm{Exp}(1)$ waits has an exact tail (an Erlang distribution, the integer case of the gamma):

```python
import math
from statistics import NormalDist

Z = NormalDist()          # standard normal: Z.cdf is Phi

def erlang_sf(x: float, n: int) -> float:
    """P(S > x) for S = sum of n independent Exp(1) waits (exact, integer n)."""
    if x <= 0:
        return 1.0
    term, total = 1.0, 1.0
    for k in range(1, n):
        term *= x / k
        total += term
    return math.exp(-x) * total

# S_n has mean n and sd sqrt(n): compare its standardized tails with the normal ones
print(" n   P(Z_n > 1.96)  P(Z_n < -1.96)   normal: 0.0250 each side")
for n in (1, 4, 16, 64, 256):
    up = erlang_sf(n + 1.96 * math.sqrt(n), n)
    low = 1 - erlang_sf(n - 1.96 * math.sqrt(n), n)
    print(f"{n:3d}   {up:.4f}         {low:.4f}")
```

Output:

```text
 n   P(Z_n > 1.96)  P(Z_n < -1.96)   normal: 0.0250 each side
  1   0.0518         0.0000
  4   0.0447         0.0000
 16   0.0368         0.0098
 64   0.0314         0.0176
256   0.0283         0.0214
```

Even at $n = 256$ a nominal two-sided 5 % test is lopsided (2.8 % and 2.1 %). When the variance is infinite, nothing converges at all:

```python
import random

def iqr(values):
    v = sorted(values)
    return v[3 * len(v) // 4] - v[len(v) // 4]

def cauchy() -> float:
    return math.tan(math.pi * (random.random() - 0.5))   # standard Cauchy: no mean, no variance

random.seed(7)
for n in (1, 10, 1000):
    exp_means = [sum(random.expovariate(1.0) for _ in range(n)) / n for _ in range(2000)]
    cau_means = [sum(cauchy() for _ in range(n)) / n for _ in range(2000)]
    print(f"n = {n:4d}  IQR of means: exponential {iqr(exp_means):.3f}   Cauchy {iqr(cau_means):.3f}")
```

Output:

```text
n =    1  IQR of means: exponential 1.144   Cauchy 1.991
n =   10  IQR of means: exponential 0.428   Cauchy 1.955
n = 1000  IQR of means: exponential 0.044   Cauchy 2.034
```

The interquartile range of exponential means shrinks like $1/\sqrt n$ (1.144 → 0.044 is a factor of about 26, close to $\sqrt{1000} \approx 32$); Cauchy means do not settle, because a single huge draw can dominate any sum.

## Worked example

> [!example] Score of an ungapped alignment of unrelated DNA (invented scoring scheme)
> Score each column of a 100-column ungapped alignment +2 for a match, −1 for a transition, −2 for a transversion. For two unrelated sequences with independent uniform bases, a column is a match with probability 1/4, a transition with probability 1/4 (one of the three other bases) and a transversion with probability 1/2.
>
> 1. **One column**: $\mu = 2 \cdot \tfrac14 - 1 \cdot \tfrac14 - 2 \cdot \tfrac12 = -0.75$; $E[X^2] = 4 \cdot \tfrac14 + 1 \cdot \tfrac14 + 4 \cdot \tfrac12 = 3.25$; $\sigma^2 = 3.25 - 0.5625 = 2.6875$.
> 2. **The sum**: $S$ has mean $-75$ and standard deviation $\sqrt{268.75} = 16.39$; by the CLT, $S \approx \mathcal{N}(-75, 16.39^2)$.
> 3. **Exact check**: convolve the column distribution 100 times and compare tails with the normal (continuity-corrected):
>
> ```python
> SCORE = {2: 0.25, -1: 0.25, -2: 0.5}     # match, transition, transversion (uniform random bases)
> mu = sum(s * p for s, p in SCORE.items())
> var = sum(s * s * p for s, p in SCORE.items()) - mu ** 2
>
> def sum_distribution(step: dict[int, float], n: int) -> dict[int, float]:
>     """Exact distribution of the sum of n i.i.d. column scores, by repeated convolution."""
>     dist = {0: 1.0}
>     for _ in range(n):
>         new: dict[int, float] = {}
>         for total, p in dist.items():
>             for s, q in step.items():
>                 new[total + s] = new.get(total + s, 0.0) + p * q
>         dist = new
>     return dist
>
> n = 100
> exact = sum_distribution(SCORE, n)
> m, sd = n * mu, math.sqrt(n * var)
> for s in (-60, -40, -20, 0):
>     p_exact = sum(p for t, p in exact.items() if t >= s)
>     p_norm = 1 - Z.cdf((s - 0.5 - m) / sd)      # continuity correction: integer scores
>     print(f"P(S >= {s:4d})  exact {p_exact:.3g}   normal {p_norm:.3g}   ratio {p_norm / p_exact:.2f}")
> ```
>
> ```text
> P(S >=  -60)  exact 0.188   normal 0.188   ratio 1.00
> P(S >=  -40)  exact 0.0199   normal 0.0177   ratio 0.89
> P(S >=  -20)  exact 0.000693   normal 0.000443   ratio 0.64
> P(S >=    0)  exact 7.82e-06   normal 2.75e-06   ratio 0.35
> ```
>
> 4. **Reading**: one standard deviation above the mean the approximation is perfect; about 4.5 standard deviations above it, the normal underestimates the probability by a factor of almost 3, because the column score is skewed toward its rare +2 values. The normal p-value of a random alignment scoring 0 is therefore about 3 times too small, and a cut-off chosen from the normal admits more false positives than intended (anti-conservative) in exactly the region that matters. This is a fixed-length sum; the *best* local score over all offsets is a maximum and needs the [[Extreme Value Distribution]].

## Common misconceptions

> [!warning] "n ≥ 30 makes the normal approximation safe"
> The $n$ needed depends on the skewness of the summands and on how far into the tail you look. A sum of 256 exponential waits still gives a lopsided 5 % test, a count with expected value 2 is not normal at any $n$, and the 100-column score above is off by a factor of 3 at $P \approx 10^{-5}$.

> [!warning] "The CLT applies to any average"
> It needs a finite variance and limited dependence. Means of Cauchy draws never concentrate, and averaging correlated technical replicates gives far less precision than $\sigma/\sqrt n$ suggests.

> [!warning] "If the centre fits, the tails fit"
> Convergence in distribution is a statement about absolute differences of probabilities. A tail probability of $10^{-6}$ that is off by $2 \times 10^{-6}$ is wrong by a factor of 3. Genome-scale testing lives in those tails.

> [!warning] "The CLT also makes the best score normal"
> The theorem is about sums. The maximum of many scores (best hit in a database, highest peak in a genome) has its own limit law, the [[Extreme Value Distribution]].

## Exercises

> [!question] Exercise 1 (L2)
> A sequencing run produces 10,000 reads whose lengths are independent with mean 140 bases and standard deviation 20 bases (invented values). Approximate the probability that the run yields fewer than 1,399,000 bases in total.

> [!success]- Solution
> The total $T$ has mean $10{,}000 \times 140 = 1{,}400{,}000$ and standard deviation $20\sqrt{10{,}000} = 2{,}000$. By the CLT, $P(T < 1{,}399{,}000) \approx \Phi\big((1{,}399{,}000 - 1{,}400{,}000)/2{,}000\big) = \Phi(-0.5) = 0.3085$. The individual read lengths need not be normal; only the total is.

> [!question] Exercise 2 (L2, Python)
> A rare-variant class appears at each of 2,000 independent sites with probability 0.001. Compute $P(X \ge 6)$ exactly (binomial), with the Poisson approximation, and with the continuity-corrected normal approximation. Which approximation should you use, and why?

> [!success]- Solution
> ```python
> from math import comb, exp, factorial
> nn, p = 2000, 0.001
> exact = 1 - sum(comb(nn, k) * p**k * (1 - p)**(nn - k) for k in range(6))
> pois = 1 - sum(exp(-nn * p) * (nn * p)**k / factorial(k) for k in range(6))
> normal = 1 - Z.cdf((5.5 - nn * p) / math.sqrt(nn * p * (1 - p)))
> print(round(exact, 4), round(pois, 4), round(normal, 4))   # 0.0165 0.0166 0.0066
> ```
>
> The Poisson matches the exact value; the normal underestimates it by a factor of 2.5. The expected count is $np = 2$: the CLT needs a large expected count, and here the binomial is in its Poisson regime ([[Poisson Distribution]]).

> [!question] Exercise 3 (L3)
> Prove that if $X$ has skewness $\gamma$, the sum of $n$ independent copies has skewness $\gamma/\sqrt n$. How many independent $\mathrm{Exp}(1)$ waits must be added before the skewness of the sum drops below 0.1?

> [!success]- Solution
> Let $D_i = X_i - \mu$. Then $E\big[(\sum D_i)^3\big] = \sum_{i,j,k} E[D_iD_jD_k]$. Any term with an index appearing exactly once vanishes, because that factor is independent of the others and has mean 0; with three factors, the only surviving terms are $i = j = k$, so $E[(S_n - n\mu)^3] = nE[D^3] = n\gamma\sigma^3$. Dividing by $\mathrm{sd}(S_n)^3 = (n\sigma^2)^{3/2}$ gives $\gamma/\sqrt n$. For the exponential, $\gamma = 2$: $2/\sqrt n < 0.1 \iff n > 400$.

> [!question] Exercise 4 (L3, Python)
> Use the delta method to approximate $\mathrm{Var}(\log_2 X)$ for $X \sim \mathrm{Pois}(\lambda)$, then check it by simulation for $\lambda = 10, 100, 1000$ (drop zeros). What does this say about log fold changes of lowly expressed genes?

> [!success]- Solution
> With $g(x) = \log_2 x$, $g'(\lambda) = 1/(\lambda \ln 2)$ and $\mathrm{Var}(X) = \lambda$, so $\mathrm{Var}(\log_2 X) \approx \lambda / (\lambda \ln 2)^2 = 1/(\lambda (\ln 2)^2)$.
>
> ```python
> import numpy as np
> rng = np.random.default_rng(3)
> for lam in (10, 100, 1000):
>     x = rng.poisson(lam, 200_000)
>     x = x[x > 0]
>     print(lam, round(float(np.var(np.log2(x))), 5), round(1 / (lam * math.log(2) ** 2), 5))
> # 10 0.25093 0.20814
> # 100 0.02116 0.02081
> # 1000 0.00208 0.00208
> ```
>
> The approximation is good from $\lambda = 100$ and too optimistic at $\lambda = 10$, where the count is too small for a linear Taylor expansion. The variance of a log ratio of two such counts is the sum of their variances: about 0.5 for counts near 10 (a standard deviation of 0.7 in log2 units, a factor of 1.6 by chance alone) against 0.004 near 1,000. Fold changes of lowly expressed genes are dominated by counting noise ([[Log Fold Change]]).

> [!question] Exercise 5 (L3)
> (a) Show that $(1 + a/n)^n \to e^{a}$ and use it to justify the limit in the MGF proof. (b) Show that the standard Cauchy density $f(x) = \frac{1}{\pi(1 + x^2)}$ has no mean, and say which hypothesis of the CLT fails.

> [!success]- Solution
> (a) $n \ln(1 + a/n) = n\,(a/n - a^2/(2n^2) + \dots) \to a$, so $(1 + a/n)^n \to e^a$. In the proof the base is $1 + t^2/(2n) + o(1/n)$; the $o(1/n)$ term multiplied by $n$ still vanishes, so the limit is $e^{t^2/2}$.
> (b) $E|X| = \int_{-\infty}^{\infty} \frac{|x|}{\pi(1+x^2)}\,dx = \frac{2}{\pi}\int_0^\infty \frac{x}{1+x^2}\,dx = \frac1\pi \big[\ln(1+x^2)\big]_0^\infty = \infty$. Without a mean there is no finite variance either, so the CLT's hypothesis $\sigma^2 < \infty$ fails, and the simulation shows means that never concentrate.

## Mastery checklist

- [ ] 1 Recognized: I can state the CLT for sums and for means and name its hypotheses (independence, same distribution, finite variance).
- [ ] 2 Understood: I can explain why counts and means are approximately normal, why the condition is on the expected count, and why the t-test works on non-normal data for large $n$.
- [ ] 3 Practiced: I can compute a normal approximation with continuity correction and compare it with an exact convolution or a simulation in Python.
- [ ] 4 Applied: I can judge, on a real dataset (read counts, coverage, alignment scores), whether a normal approximation is acceptable for the tail probabilities I need.
- [ ] 5 Explained: I can teach the MGF proof, the $\gamma/\sqrt n$ rate, the delta method, and the failure modes (rare events, infinite variance, dependence, far tails, maxima).

## References

[^blitz]: [[Introduction to Probability (Blitzstein)]], 2nd ed., treatment of the central limit theorem (statement for i.i.d. variables with finite variance, convergence in distribution, proof with moment generating functions, normal approximations to the binomial and Poisson).
[^stat110]: [[Harvard Stat 110 - Probability]], limit theorems (law of large numbers and central limit theorem). See also [[MIT 18.05 - Introduction to Probability and Statistics]], probability part (central limit theorem and law of large numbers).
[^6041]: [[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]], limit theorems unit (probability bounds, law of large numbers, central limit theorem).
[^os7]: [[Introductory Statistics (OpenStax)]], 2nd ed., ch. 7 "The Central Limit Theorem" (sums and means, sampling distribution of the mean).
