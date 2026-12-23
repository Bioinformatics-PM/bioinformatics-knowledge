---
aliases:
  - Monte Carlo Simulation
  - Monte Carlo Integration
  - Monte Carlo Estimation
  - Simulation-Based Estimation
  - Méthode de Monte-Carlo
tags:
  - type/concept
  - domain/computer-science
  - domain/statistics
  - domain/bioinformatics
  - domain/physics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Expected Value]]"
  - "[[Variance]]"
  - "[[Law of Large Numbers]]"
  - "[[Central Limit Theorem]]"
  - "[[Integral]]"
  - "[[Random Number Generation]]"
  - "[[Random Variate Generation]]"
related:
  - "[[Permutation Test]]"
  - "[[Bootstrap]]"
  - "[[Markov Chain Monte Carlo]]"
  - "[[Metropolis-Hastings Algorithm]]"
  - "[[Randomized Algorithm]]"
  - "[[Numerical Integration]]"
  - "[[Gillespie Algorithm]]"
  - "[[Genetic Drift]]"
  - "[[P-Value]]"
  - "[[Confidence Interval]]"
  - "[[Sampling Distribution]]"
  - "[[Statistical Power]]"
  - "[[Multiple Testing Correction]]"
  - "[[Sequencing Coverage]]"
projects:
  - "[[07-evolution-simulator]]"
  - "[[bio-simulation]]"
sources:
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[All of Statistics (Wasserman)]]"
  - "[[Understanding Molecular Simulation (Frenkel)]]"
  - "[[Gillespie 1977 - Exact Stochastic Simulation of Coupled Chemical Reactions]]"
  - "[[Lander 1988 - Genomic Mapping by Fingerprinting Random Clones]]"
---

# Monte Carlo Method

> [!abstract]
> When a quantity is an expectation (an integral, a probability, a p-value) that is hard to compute exactly, simulate the random process many times and average: the average converges to the answer, and its error, which you can estimate from the same simulations, shrinks as $1/\sqrt{N}$ whatever the dimension of the problem.

## Definition

The **Monte Carlo method** estimates a quantity written as an expectation, $\theta = E[h(X)] = \int h(x)\, p(x)\, dx$, by the average of $h$ over independent draws $X_1, \dots, X_N$ from $p$:[^wass][^frenkel]

$$\hat\theta_N = \frac{1}{N}\sum_{i=1}^{N} h(X_i).$$

> [!tip] In plain words
> Draw a random value, compute $h$ on it, repeat $N$ times and take the average. To estimate the chance of a total of 7 with two dice, roll them many times and take the share of sevens. The hat marks an estimate.

A probability is the special case $h = \mathbf 1_A$ (the indicator of an event), and a p-value is the probability, under the null model, of a statistic at least as extreme as the one observed.

## Why it matters

- **Checking theory against simulation.** The variance of allele frequencies under drift, the fraction of a genome covered by random reads: Monte Carlo agreement with a formula validates both the formula and the simulator ([[Genetic Drift]], Worked example).
- **Answers with no formula.** The null distribution of a longest homopolymer, a maximum alignment score or a clustering statistic is rarely available in closed form; simulating the null gives a p-value anyway.
- **Resampling inference.** A [[Permutation Test]] and the [[Bootstrap]] are Monte Carlo approximations of exact but unaffordable enumerations.
- **Stochastic models.** Each run of the [[Gillespie Algorithm]] is one exact sample path of a reaction system; means and variances of molecule numbers are Monte Carlo averages over runs.[^gillespie]
- **Bayesian computation.** Posterior means in Bayesian phylogenetics are integrals over many parameters, computed by [[Markov Chain Monte Carlo]], Monte Carlo with dependent samples.
- **Not to be confused** with a Monte Carlo *algorithm*, a [[Randomized Algorithm]] that answers a definite question with a bounded error probability.

## Core (L2)

### The recipe

```mermaid
flowchart LR
    M["model p<br/>(null, population, reaction system)"] --> S["simulate X_1 ... X_N<br/>seeded, independent streams"]
    S --> H["compute h(X_i)<br/>statistic, indicator, coverage"]
    H --> A["average<br/>estimate of θ"]
    H --> SD["sample SD / √N<br/>standard error"]
    A --> R["report θ̂ ± 1.96 SE,<br/>N, seed"]
    SD --> R
```

Draws come from [[Random Variate Generation|samplers]] fed by a seeded generator ([[Random Number Generation]]), so the whole estimate is reproducible.

### Why it works, and how wrong it is

The [[Law of Large Numbers]] guarantees $\hat\theta_N \to \theta$ when $E|h(X)| < \infty$.[^blitz10] If $\sigma^2 = \mathrm{Var}(h(X))$ is finite, independence gives

$$\mathrm{Var}(\hat\theta_N) = \frac{\sigma^2}{N}, \qquad \mathrm{SE} = \frac{\sigma}{\sqrt N} \approx \frac{s}{\sqrt N},$$

with $s$ the sample standard deviation of the $h(X_i)$, computed from the same run. The [[Central Limit Theorem]] makes $\hat\theta_N$ approximately normal, so $\hat\theta_N \pm 1.96\,\mathrm{SE}$ is an approximate 95 % [[Confidence Interval]].[^blitz10] The rate is slow but universal: each extra correct digit costs 100 times more samples.

> [!tip] In plain words
> The typical error of the average shrinks like the square root of the number of draws. Four times more draws halve it; one more correct decimal takes about 100 times more draws.

![[monte-carlo-error-convergence.svg]]

*Six independent runs estimating $\pi/4$, the probability that a uniform point of the unit square falls in the quarter disc. The errors wander, but stay mostly under $2\sigma/\sqrt N$ and follow its slope $-1/2$ on log-log axes.*

### Estimating a probability

For $h = \mathbf 1_A$ with $p = P(A)$, $\sigma^2 = p(1 - p)$, so $\mathrm{SE}(\hat p) = \sqrt{p(1 - p)/N}$ ([[Binomial Distribution]]). The **relative** error is

$$\frac{\mathrm{SE}(\hat p)}{p} = \sqrt{\frac{1 - p}{pN}} \approx \frac{1}{\sqrt{Np}} \quad \text{for small } p,$$

that is one over the square root of the expected number of hits. Ten hits give about 30 % relative error, a hundred hits 10 %. Rare events need $N \gg 1/p$.

> [!tip] In plain words
> The typical error compared with the value being estimated. With $p = 0.001$ and 100,000 draws, about 100 hits are expected and the relative error is about 10 %. The number of hits counts, not the number of draws.

### Monte Carlo p-values

To test whether an observed statistic $t$ is surprising, simulate $B$ datasets under the null model, count the $b$ simulated statistics at least as extreme as $t$, and report $\hat p = (b + 1)/(B + 1)$; the $+1$ counts the observed data as one draw from the null, so $\hat p$ is never 0 and the test keeps its level ([[Permutation Test]] details the argument). Example (code below): is a homopolymer of 9 bases surprising in a 1,000-bp contig with uniform, independent bases (invented)? There is no simple formula for the null distribution of the longest run; with $B = 9{,}999$ simulated contigs, the median longest run is 6 and $\hat p = 0.0101 \pm 0.0010$.

### Why not a grid?

A quadrature rule on a regular grid ([[Numerical Integration]]) with $N$ points in $d$ dimensions has spacing $h = N^{-1/d}$; the trapezoidal rule's error $O(h^2)$ becomes $O(N^{-2/d})$. Monte Carlo's $O(N^{-1/2})$ does not depend on $d$, so it wins beyond $d = 4$ against the trapezoidal rule (Exercise 5). In one or two dimensions, use quadrature; for integrals over many parameters or over whole simulated datasets, Monte Carlo is the only option.

## Advanced (L3)

### Importance sampling

To estimate $E_p[h(X)]$, sample instead from a proposal $q$ that puts more mass where $h\,p$ is large, and reweight:[^wass]

$$\theta = E_q\!\left[h(X)\,w(X)\right], \qquad w(x) = \frac{p(x)}{q(x)}, \qquad \hat\theta^{\mathrm{IS}}_N = \frac{1}{N}\sum_{i=1}^{N} h(Y_i)\, w(Y_i), \quad Y_i \sim q.$$

> [!tip] In plain words
> Draw from a more convenient distribution $q$, then correct with a weight: values that $q$ gives too often count less, those it gives too rarely count more. If $q$ makes a value 5 times more likely than $p$ does, each one counts for one fifth.

It requires $q > 0$ wherever $h\,p \ne 0$. For tail probabilities the gain is enormous: $P(Z > 5) = 2.87 \times 10^{-7}$ for $Z \sim \mathcal N(0, 1)$; $10^6$ plain normals give no hit at all, while $10^4$ draws from $\mathcal N(5, 1)$ give $2.86 \times 10^{-7}$ with 2.4 % relative error (Exercise 4). The danger is the reverse case: a proposal with lighter tails than $p$ gives weights with huge or infinite variance, and an estimate that looks stable until a rare enormous weight appears. Check the spread of the weights.

### Other variance reduction

- **Control variates.** If $c(X)$ has known mean $\mu_c$ and correlation $\rho$ with $h(X)$, then $\frac1N\sum_i [h(X_i) - \beta(c(X_i) - \mu_c)]$ with the optimal $\beta = \mathrm{Cov}(h, c)/\mathrm{Var}(c)$ has variance $(1 - \rho^2)\sigma^2/N$: a theoretical approximation that tracks the simulation removes most of the noise.
- **Common random numbers.** To compare two methods or two parameter values by simulation, run both on the same simulated datasets (the same seeds): the noise common to both cancels in the difference, a standard trick in simulation studies of [[Statistical Power]].

### Dependent samples

When independent draws from $p$ are impossible, as for most posterior distributions, a Markov chain with stationary distribution $p$ provides dependent draws ([[Markov Chain Monte Carlo]]). The average still converges, but for a stationary sequence with lag-$k$ autocorrelation $\rho_k$,

$$\mathrm{Var}(\hat\theta_N) \approx \frac{\sigma^2}{N}\Big(1 + 2\sum_{k \ge 1}\rho_k\Big) = \frac{\sigma^2}{N_{\mathrm{eff}}},$$

so $10^6$ strongly autocorrelated iterations can carry the information of a few hundred independent ones (the effective sample size $N_{\mathrm{eff}}$). Molecular simulation computes ensemble averages the same way, sampling configurations with Boltzmann weights by the Metropolis method rather than uniformly.[^frenkel]

> [!tip] In plain words
> A draw that resembles the previous ones brings little new information. The bracket says how many such draws are worth one independent draw: if it is 50, then 10,000 draws are worth 200. Without correlation it is 1, and nothing is lost.

### Monte Carlo error is not model error

$\hat\theta_N$ converges to the expectation **under the simulated model**. More simulations shrink the Monte Carlo error but never the gap between model and reality (uniform independent bases versus a real genome, Wright-Fisher versus a real population). A careful simulation study reports both: the Monte Carlo SE of each number, and how conclusions change under alternative models.

## Mathematical representation

Let $X_1, \dots, X_N$ be i.i.d. with density $p$, $h$ with $\theta = E[h(X)]$ and $\sigma^2 = \mathrm{Var}(h(X)) < \infty$.

- **Unbiased**: $E[\hat\theta_N] = \theta$. **Variance**: $\mathrm{Var}(\hat\theta_N) = \sigma^2/N$.
- **Variance estimate**: $s^2 = \frac{1}{N - 1}\sum_i (h(X_i) - \hat\theta_N)^2$, $\widehat{\mathrm{SE}} = s/\sqrt N$.
- **Interval** (CLT): $P\big(|\hat\theta_N - \theta| \le z_{1-\alpha/2}\,\sigma/\sqrt N\big) \to 1 - \alpha$.
- **Non-asymptotic bound** (Chebyshev): $P(|\hat\theta_N - \theta| \ge \varepsilon) \le \sigma^2/(N\varepsilon^2)$.[^blitz10]
- **Sample size** for a target standard error $\varepsilon$: $N = \sigma^2/\varepsilon^2$; for a probability, $N = p(1 - p)/\varepsilon^2$.
- **Importance sampling**: $E_q[h w] = \int h \frac{p}{q} q = \theta$, with variance $\frac1N\big(E_q[h^2 w^2] - \theta^2\big)$; it is zero for $q \propto |h|\,p$ when $h \ge 0$, the ideal that a good proposal approximates.
- **Monte Carlo p-value**: with $T_1, \dots, T_B$ simulated under $H_0$, $\hat p = \big(1 + \sum_b \mathbf 1\{T_b \ge t\}\big)/(B + 1)$, never below $1/(B + 1)$.

## Computational representation

A generic estimator returning the estimate with its standard error, applied to $\pi$ and to the homopolymer p-value:

```python
import math

import numpy as np

def mc_estimate(values: np.ndarray, z: float = 1.96) -> tuple[float, float, tuple[float, float]]:
    """Monte Carlo estimate of E[h(X)] from the values h(X_1), ..., h(X_N): mean, SE, ~95 % CI."""
    mean = values.mean()
    se = values.std(ddof=1) / math.sqrt(values.size)
    return mean, se, (mean - z * se, mean + z * se)

rng = np.random.default_rng(1)
for n in (10**2, 10**4, 10**6):
    xy = rng.random((n, 2))
    inside = (xy ** 2).sum(axis=1) <= 1.0                # h = indicator of the quarter disc
    m, se, (lo, hi) = mc_estimate(4.0 * inside)
    print(f"N = {n:>7}: pi ~ {m:.5f} +/- {se:.5f}   error {abs(m - math.pi):.5f}   "
          f"CI covers pi: {lo <= math.pi <= hi}")

def longest_run(seq: np.ndarray) -> int:
    """Length of the longest run of identical symbols (homopolymer)."""
    starts = np.flatnonzero(np.diff(seq)) + 1
    bounds = np.concatenate(([0], starts, [seq.size]))
    return int(np.diff(bounds).max())

observed, B = 9, 9_999                                   # invented: a 9-bp homopolymer in a 1,000-bp contig
null = np.array([longest_run(rng.integers(0, 4, 1_000)) for _ in range(B)])
b = int((null >= observed).sum())
p = (b + 1) / (B + 1)
print(f"null longest run: median {np.median(null):.0f}, 99th percentile {np.percentile(null, 99):.0f}; "
      f"b = {b}, p = {p:.4f} (MC SE {math.sqrt(p * (1 - p) / B):.4f})")
```

```text
N =     100: pi ~ 3.04000 +/- 0.17169   error 0.10159   CI covers pi: True
N =   10000: pi ~ 3.15800 +/- 0.01631   error 0.01641   CI covers pi: True
N = 1000000: pi ~ 3.14319 +/- 0.00164   error 0.00160   CI covers pi: True
null longest run: median 6, 99th percentile 8; b = 100, p = 0.0101 (MC SE 0.0010)
```

Each factor 100 in $N$ divides the standard error by 10, and the estimated SE matches the actual error. The null model here (independent uniform bases) is a choice: a real genome with biased composition and its own repeat structure would give longer runs, so $p = 0.01$ answers the question "surprising for random sequence", not "surprising for this genome".

## Worked example

> [!example] Fraction of a genome covered by random reads
> Lander and Waterman modelled clones (here, reads) placed at random along a genome, with coverage $c = nL/G$ for $n$ reads of length $L$ on a genome of length $G$.[^lander] A base is missed when no read starts in the $L$ positions before it; the number of such starts is approximately Poisson with mean $c$, so the covered fraction is about $1 - e^{-c}$ ([[Poisson Distribution]], [[Sequencing Coverage]]). Check it by simulation (invented genome: $G = 10^6$, $L = 100$).
>
> 1. **Model**: read starts uniform on $\{0, \dots, G - L\}$, independent.
> 2. **Quantity**: $h$ = fraction of bases with depth $\ge 1$, computed with a difference array and a cumulative sum ([[Vectorization]]).
> 3. **Replicates**: 20 simulated genomes per coverage; estimate = mean, SE = SD$/\sqrt{20}$.
>
> ```python
> import math
>
> import numpy as np
>
> G, L = 1_000_000, 100                                    # invented genome and read lengths
> rng = np.random.default_rng(5)
>
> def covered_fraction(c: float, rng: np.random.Generator) -> float:
>     """Place reads uniformly at random to mean coverage c; return the fraction of bases covered."""
>     n = round(c * G / L)
>     starts = rng.integers(0, G - L + 1, n)
>     depth = np.zeros(G + 1, dtype=np.int64)
>     np.add.at(depth, starts, 1)
>     np.add.at(depth, starts + L, -1)
>     return float((np.cumsum(depth[:-1]) > 0).mean())
>
> for c in (1, 2, 4):
>     f = np.array([covered_fraction(c, rng) for _ in range(20)])
>     se = f.std(ddof=1) / math.sqrt(f.size)
>     print(f"c = {c}: covered {f.mean():.4f} +/- {se:.4f}   Lander-Waterman 1 - exp(-c) = {1 - math.exp(-c):.4f}")
> ```
>
> ```text
> c = 1: covered 0.6319 +/- 0.0005   Lander-Waterman 1 - exp(-c) = 0.6321
> c = 2: covered 0.8646 +/- 0.0005   Lander-Waterman 1 - exp(-c) = 0.8647
> c = 4: covered 0.9817 +/- 0.0002   Lander-Waterman 1 - exp(-c) = 0.9817
> ```
>
> 4. **Interpretation**: every estimate is within one SE of the formula, so simulator and theory agree at this precision. A discrepancy of many SEs would have pointed to a bug, or to a model assumption that fails (with $c = 1$ a third of the genome is missed, which is why sequencing projects aim for far higher coverage).

## Common misconceptions

> [!warning] "The error decreases like 1/N"
> It decreases like $1/\sqrt N$. Ten times more simulations buy only a factor 3.2 in precision; plan $N$ from the precision you need ($N = \sigma^2/\varepsilon^2$), not by habit.

> [!warning] "A Monte Carlo p-value of 0 means p = 0"
> With $B$ simulations nothing below $1/(B + 1)$ can be resolved. Report $(b + 1)/(B + 1)$, and choose $B$ so that the smallest attainable p-value is below the threshold you will apply after [[Multiple Testing Correction]] (Exercise 2).

> [!warning] "More simulations make the result true"
> They make it precise for the simulated model. Model error (wrong null, wrong population model) does not shrink with $N$, and a tiny Monte Carlo SE can hide a large modelling bias.

> [!warning] "One run is enough if N is large"
> One run gives one estimate; its uncertainty comes from the SE computed within the run, and that SE is only valid for independent samples. With correlated samples (MCMC, overlapping streams) the naive SE is too small: use the effective sample size, or independent replicate runs.

## Exercises

> [!question] Exercise 1 (L2)
> A simulation estimates a probability near 0.05. How many independent simulations give a standard error of 0.001? Of 0.0001?

> [!success]- Solution
> $N = p(1 - p)/\varepsilon^2 = 0.05 \times 0.95/10^{-6} = 47{,}500$. For $\varepsilon = 10^{-4}$: $N = 4{,}750{,}000$, 100 times more for one more digit.

> [!question] Exercise 2 (L2)
> You test 20,000 genes, each with a Monte Carlo test using $B = 999$ simulations, and apply a Bonferroni threshold at family-wise level 0.05. Can any gene be significant? What $B$ is the minimum?

> [!success]- Solution
> The Bonferroni threshold is $0.05/20{,}000 = 2.5 \times 10^{-6}$. The smallest possible p-value is $1/(B + 1) = 10^{-3}$: no gene can ever pass. One needs $1/(B + 1) \le 2.5 \times 10^{-6}$, i.e. $B \ge 399{,}999$ for every gene, and many more to estimate p-values near the threshold with useful relative precision ($\approx 1/\sqrt{Bp}$). At genome scale, the number of simulations must therefore be planned from the corrected threshold, or the smallest p-values obtained another way (importance sampling, Advanced).

> [!question] Exercise 3 (L2, Python)
> Estimate $I = \int_0^1 e^{-x^2}\,dx$ as $E[e^{-U^2}]$ with $U \sim \mathrm{Uniform}(0, 1)$, for $N = 25{,}000$, $100{,}000$ and $400{,}000$, with standard errors. Compare with $I = \frac{\sqrt\pi}{2}\operatorname{erf}(1)$ and check how the SE scales.

> [!success]- Solution
> ```python
> import math
> import numpy as np
>
> rng = np.random.default_rng(6)
> exact = math.sqrt(math.pi) / 2 * math.erf(1.0)
> for n in (25_000, 100_000, 400_000):
>     v = np.exp(-rng.random(n) ** 2)
>     print(f"N = {n:>6}: {v.mean():.5f} +/- {v.std(ddof=1) / math.sqrt(n):.5f}  (exact {exact:.5f})")
> ```
>
> ```text
> N =  25000: 0.74788 +/- 0.00127  (exact 0.74682)
> N = 100000: 0.74697 +/- 0.00064  (exact 0.74682)
> N = 400000: 0.74678 +/- 0.00032  (exact 0.74682)
> ```
>
> Each fourfold increase in $N$ halves the SE, and the errors (0.00106, 0.00015, 0.00004) are within one or two SEs. For a smooth one-dimensional integral, Simpson's rule with a few dozen points is far more accurate ([[Numerical Integration]]): Monte Carlo is the wrong tool in low dimension.

> [!question] Exercise 4 (L3, Python)
> Estimate $P(Z > 5)$ for $Z \sim \mathcal N(0, 1)$ with $10^6$ plain draws, then by importance sampling with $10^4$ draws from $q = \mathcal N(5, 1)$. Derive the weight, and compute the plain sample size that would give a 1 % relative error.

> [!success]- Solution
> $w(x) = \varphi(x)/\varphi(x - 5) = \exp(-x^2/2 + (x - 5)^2/2) = \exp(-5x + 12.5)$.
>
> ```python
> import math
> import numpy as np
>
> rng = np.random.default_rng(4)
> exact = 0.5 * math.erfc(5 / math.sqrt(2))
> print("naive hits among 10^6 normals:", int((rng.standard_normal(10**6) > 5).sum()))
> x = rng.normal(5.0, 1.0, 10_000)                         # proposal q = N(5, 1)
> w = np.exp(-5.0 * x + 12.5)                              # weight phi(x) / phi(x - 5)
> v = (x > 5) * w
> est, se = v.mean(), v.std(ddof=1) / math.sqrt(v.size)
> print(f"importance sampling: {est:.4e} +/- {se:.1e}   exact {exact:.4e}   relative SE {se / est:.3f}")
> print("naive N for 1 % relative SE:", (1 - exact) / exact / 0.01**2)
> ```
>
> ```text
> naive hits among 10^6 normals: 0
> importance sampling: 2.8624e-07 +/- 6.9e-09   exact 2.8665e-07   relative SE 0.024
> naive N for 1 % relative SE: 34885547872.378815
> ```
>
> Plain sampling would need about $3.5 \times 10^{10}$ draws for 1 % relative error ($(1 - p)/(p\,\varepsilon^2)$); the shifted proposal reaches 2.4 % with $10^4$, because half its draws land in the tail and every weight there is at most $e^{-12.5} \approx 3.7 \times 10^{-6}$, so no single draw dominates the average.

> [!question] Exercise 5 (L3)
> Compare the error of the trapezoidal rule on a $d$-dimensional grid with that of Monte Carlo, for the same number $N$ of function evaluations. Beyond which dimension does Monte Carlo win asymptotically, and what about Simpson's rule (error $O(h^4)$)? Why does this matter for integrating a likelihood over the 20 parameters of a model?

> [!success]- Solution
> With $N$ grid points, $h = N^{-1/d}$; the trapezoidal error $O(h^2) = O(N^{-2/d})$ beats $O(N^{-1/2})$ only if $2/d > 1/2$, i.e. $d < 4$; Monte Carlo wins for $d > 4$ (tie at 4). For Simpson, $4/d > 1/2 \iff d < 8$. With 20 parameters, even 2 grid points per axis means $2^{20} \approx 10^6$ evaluations for a useless grid, and 10 points per axis $10^{20}$; Monte Carlo (in practice [[Markov Chain Monte Carlo]], which concentrates samples where the posterior mass is) keeps its $1/\sqrt{N}$ rate.

## Mastery checklist

- [ ] 1 Recognized: I can write a quantity as an expectation and say why the sample average estimates it.
- [ ] 2 Understood: I can derive $\mathrm{SE} = \sigma/\sqrt N$, the relative error of a probability estimate, and why $(b + 1)/(B + 1)$ is the Monte Carlo p-value.
- [ ] 3 Practiced: I can estimate integrals, probabilities and p-values with standard errors in Python, and choose $N$ for a target precision.
- [ ] 4 Applied: in [[07-evolution-simulator]], I compare drift simulations with theory, reporting each estimate with its Monte Carlo SE, $N$ and seed.
- [ ] 5 Explained: I can teach when Monte Carlo beats quadrature, how importance sampling handles rare events and when it fails, the effective sample size of correlated samples, and the difference between Monte Carlo error and model error.

## References

[^wass]: [[All of Statistics (Wasserman)]] (2004), simulation methods: Monte Carlo integration as the average of $h$ over draws from $p$, its standard error, and importance sampling (chapter number not verified).
[^frenkel]: [[Understanding Molecular Simulation (Frenkel)]], 2nd ed. (2002), Part I (Monte Carlo basics: ensemble averages estimated by sampling, importance sampling of configurations with the Metropolis method) and ch. 5 "Monte Carlo Simulations in Various Ensembles".
[^blitz10]: [[Introduction to Probability (Blitzstein)]], 2nd ed., ch. 10 "Inequalities and Limit Theorems" (Chebyshev's inequality, laws of large numbers, central limit theorem).
[^gillespie]: [[Gillespie 1977 - Exact Stochastic Simulation of Coupled Chemical Reactions]], *The Journal of Physical Chemistry* 81(25):2340-2361: exact sample trajectories of the stochastic reaction process.
[^lander]: [[Lander 1988 - Genomic Mapping by Fingerprinting Random Clones]], *Genomics* 2(3):231-239: clones placed at random along the genome, redundancy (coverage) as clone length times number of clones over genome length.
