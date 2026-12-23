---
aliases:
  - Bayesian Credible Interval
  - Credibility Interval
  - Posterior Interval
  - Probability Interval
  - Highest Posterior Density Interval
  - HPD Interval
  - Highest Density Interval
  - HDI
  - Equal-Tailed Interval
  - Intervalle de crédibilité
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Posterior Distribution]]"
  - "[[Bayesian Inference]]"
  - "[[Quantile]]"
  - "[[Probability Density Function]]"
  - "[[Confidence Interval]]"
  - "[[Beta Distribution]]"
related:
  - "[[Prior Distribution]]"
  - "[[Conjugate Prior]]"
  - "[[Beta-Binomial Model]]"
  - "[[Maximum A Posteriori Estimation]]"
  - "[[Noninformative Prior]]"
  - "[[Markov Chain Monte Carlo]]"
  - "[[Posterior Predictive Distribution]]"
  - "[[Gamma Distribution]]"
  - "[[Molecular Clock]]"
  - "[[Bayesian Phylogenetics]]"
projects: []
sources:
  - "[[Bayesian Data Analysis (Gelman)]]"
  - "[[MIT 18.05 - Introduction to Probability and Statistics]]"
  - "[[dos Reis 2013 - The Unbearable Uncertainty of Bayesian Divergence Time Estimation]]"
  - "[[Molecular Evolution (Yang)]]"
---

# Credible Interval

> [!abstract]
> A credible interval is a range that contains an unknown parameter with a stated probability **given the data, the model and the prior**: exactly the statement people often wrongly read into a confidence interval.

## Definition

Let $\pi(\theta \mid x)$ be the [[Posterior Distribution]] of a parameter $\theta$ after observing data $x$. A **$100(1-\alpha)\,\%$ credible set** is any set $C$ with

$$P(\theta \in C \mid x) = \int_C \pi(\theta \mid x)\,d\theta = 1 - \alpha.$$

> [!tip] In plain words
> Add up the posterior probability over all the values in the set $C$ (∫). If the total is 0.95, $C$ is a 95 % credible set: given the data, the model and the prior, $\theta$ is in it with probability 0.95.

Two choices are standard:[^gelman][^1805]

- the **equal-tailed** (central) interval $[q_{\alpha/2},\, q_{1-\alpha/2}]$, between two posterior [[Quantile|quantiles]], leaving probability $\alpha/2$ in each tail;
- the **highest posterior density (HPD)** region $\{\theta : \pi(\theta \mid x) \ge c_\alpha\}$, with the threshold $c_\alpha$ set so that its probability is $1 - \alpha$: every value inside is more probable than every value outside.

MIT 18.05 calls them **probability intervals**, and builds them for priors as well as posteriors.[^1805]

## Why it matters

- **Divergence times.** Bayesian molecular dating summarizes each node age by its posterior mean and a 95 % credible interval. The width of that interval has two sources, fossil calibrations and the finite sequence sample, and it stops shrinking at a non-zero limit as more sites are added ([[Molecular Clock]]).[^dosreis]
- **Intervals from MCMC output.** Bayesian phylogenetics and dating fit their models by [[Markov Chain Monte Carlo]] ([[Bayesian Phylogenetics]]);[^yang] every interval reported is computed from the sampled values, with the sample quantiles or the shortest window that holds 95 % of the draws (Computational representation).
- **Proportions at low depth.** The allele fraction or methylation level of one site has a beta posterior ([[Conjugate Prior]], [[Beta-Binomial Model]]); near 0 or 1, the two interval types differ, and the choice changes what is reported for a rare variant.
- **Reading results correctly.** A credible interval and a [[Confidence Interval]] can have the same endpoints and still answer different questions; confusing them is a classic error in papers and reviews.

## Core (L2)

### Equal-tailed or highest density

![[credible-interval-equal-tailed-vs-hpd.svg]]

For a symmetric unimodal posterior the two intervals coincide. For a skewed one they differ:

- The **equal-tailed** interval is read off the quantile function, is easy to compute and to communicate, and can leave out values near the mode while including values of lower density in the long tail.
- The **HPD** interval is the **shortest** interval of probability $1-\alpha$ when the posterior is unimodal, and its two ends have the same density (the dashed line in the figure). In the illustrative divergence-time posterior above, it is 72.4 My wide against 76.8 My.

### Computing them for a beta posterior

With a flat prior and 7 alternative reads out of 20, the posterior allele fraction is $\mathrm{Beta}(8, 14)$ ([[Beta Distribution]]). Its 95 % intervals nearly agree: equal-tailed 0.181 to 0.570, HPD 0.173 to 0.561 (code below).

Now a candidate rare variant with **0** alternative reads out of 29, flat prior: the posterior is $\mathrm{Beta}(1, 30)$, whose density is highest at 0 and decreases.

| 95 % interval | Lower | Upper | Width |
|---|---:|---:|---:|
| Equal-tailed | 0.0008 | 0.1157 | 0.1149 |
| HPD | 0 | 0.0950 | 0.0950 |

The equal-tailed interval excludes the values near 0, which are the most probable ones, to keep 2.5 % in the left tail; the HPD interval starts at 0 and is 17 % shorter. For posteriors piled against a boundary, the HPD (here a one-sided interval) is the natural summary.

### Credible versus confidence

| | Credible interval | [[Confidence Interval]] |
|---|---|---|
| What is random | the parameter $\theta$ (given $x$) | the interval $C(X)$ (over repeated samples) |
| The 95 % means | $P(\theta \in C \mid x) = 0.95$ for **this** data set | the procedure covers the fixed $\theta$ in 95 % of repetitions |
| Requires | a prior and a likelihood | the sampling distribution of an estimator |

MIT 18.05 teaches the two side by side: probability intervals in its Bayesian part, confidence intervals and their frequentist reading in its frequentist part.[^1805][^1805ci] The two often agree numerically: with many data and a prior that is flat over the region the likelihood supports, the posterior is close to a normal centred on the MLE with SD equal to its standard error, so the 95 % credible interval is close to the 95 % Wald interval.[^gelman] They part ways with few data, informative priors, or parameters near a boundary (the rare variant above).

A credible interval also has a frequentist property, but only **on average over the prior**: if $\theta$ is drawn from the prior and data from the model, the interval covers $\theta$ with probability exactly $1 - \alpha$ (Mathematical representation). For a particular $\theta$ the coverage can be much lower: 0.67 at $\theta = 0.02$ in Exercise 5.

## Advanced (L3)

### Intervals from samples

MCMC returns draws $\theta^{(1)}, \dots, \theta^{(S)}$ from the posterior. The equal-tailed interval uses their empirical quantiles; the HPD interval of a unimodal posterior is the shortest window that contains $\lceil (1-\alpha)S \rceil$ sorted draws. Both depend on how well the chain explored the tails: tail quantiles need many effectively independent draws, which is why dating and phylogenetics programs report effective sample sizes ([[Markov Chain Monte Carlo]]). A multimodal posterior has an HPD **region** made of several intervals; the shortest-window shortcut, and any single equal-tailed interval, can then cover a low-density valley between modes.

### Reparameterization

If $g$ is increasing, $P(g(\theta) \le g(q) \mid x) = P(\theta \le q \mid x)$: quantiles map to quantiles, so the equal-tailed interval of $g(\theta)$ is $g$ applied to that of $\theta$. The HPD interval does not transform this way, because the density of $\eta = g(\theta)$ is $\pi(g^{-1}(\eta) \mid x)\,\big|\tfrac{d g^{-1}}{d\eta}\big|$ and the Jacobian moves the high-density region. A divergence time and its logarithm (or a rate and its inverse) give different HPD intervals from the same posterior (Exercise 4): say which scale an HPD was computed on.

### Divergence times: an interval with a floor

Under a clock, sequences inform genetic distances, the product of rate and time; the absolute time scale comes only from fossil calibrations, encoded as priors on some node ages ([[Prior Distribution]]). dos Reis and Yang, extending the infinite-sites theory of Yang and Rannala, show that the posterior interval of divergence times generally shrinks as sequence data increase but levels off at a non-zero limit, and they split its width into a calibration part and a sequence-sampling part.[^dosreis] Two consequences for reading dating results:

1. Beyond a certain amount of data, adding loci barely narrows the intervals; better calibrations do.
2. A narrow interval is not automatically trustworthy: conflicting or erroneous calibrations can produce narrow intervals and overly precise estimates.[^dosreis]

The worked example reproduces the floor in a toy model.

## Mathematical representation

**HPD ends.** For a unimodal density with CDF $F$, minimize the width $u - l$ subject to $F(u) - F(l) = 1 - \alpha$. With a Lagrange multiplier $\lambda$, the conditions $1 = \lambda f(u)$ and $1 = \lambda f(l)$ give $f(l) = f(u) = c_\alpha$: the shortest interval has equal density at both ends.

**Coverage on average over the prior.** Let $C(x)$ satisfy $P(\theta \in C(x) \mid x) = 1-\alpha$ for every $x$. If $\theta \sim \pi$ and $X \mid \theta \sim p(x \mid \theta)$, then

$$P\big(\theta \in C(X)\big) = E_X\big[P(\theta \in C(X) \mid X)\big] = E_X[1 - \alpha] = 1 - \alpha.$$

> [!tip] In plain words
> Imagine drawing a true value from the prior, then data from it, then building the set, again and again. Whatever the data, the set holds the true value with probability $1 - \alpha$, so the average over all data is $1 - \alpha$ too.

The frequentist coverage at a fixed $\theta$, $P(\theta \in C(X) \mid \theta) = \sum_x p(x \mid \theta)\,\mathbf{1}[\theta \in C(x)]$, is not constrained and varies with $\theta$.

**Large samples.** If the posterior is approximately $\mathcal N(\hat\theta, \widehat{\mathrm{se}}^2)$, the 95 % credible interval is approximately $\hat\theta \pm 1.96\,\widehat{\mathrm{se}}$, the Wald confidence interval.[^gelman]

## Computational representation

Closed-form posteriors use quantile functions (SciPy's `ppf`); the HPD interval of a unimodal density minimizes the width over the probability left in the lower tail. Samples use sorting.

```python
import math
import random

from scipy import stats
from scipy.optimize import minimize_scalar


def equal_tailed(dist, level: float = 0.95) -> tuple[float, float]:
    """Central interval: posterior quantiles at (1 - level)/2 and (1 + level)/2."""
    tail = (1 - level) / 2
    return dist.ppf(tail), dist.ppf(1 - tail)


def hpd_unimodal(dist, level: float = 0.95) -> tuple[float, float]:
    """Shortest interval of posterior mass `level` (the HPD interval of a unimodal density)."""
    width = lambda low_mass: dist.ppf(low_mass + level) - dist.ppf(low_mass)
    low = minimize_scalar(width, bounds=(0, 1 - level), method="bounded", options={"xatol": 1e-10}).x
    return dist.ppf(low), dist.ppf(low + level)


def intervals_from_samples(samples: list[float], level: float = 0.95):
    """Equal-tailed interval and shortest window containing `level` of the sorted draws."""
    xs = sorted(samples)
    n = len(xs)
    k = math.ceil(level * n)                         # draws inside the window
    tail = int(round((1 - level) / 2 * n))
    i = min(range(n - k + 1), key=lambda j: xs[j + k - 1] - xs[j])
    return (xs[tail], xs[n - 1 - tail]), (xs[i], xs[i + k - 1])


for name, post in (("Beta(8, 14)", stats.beta(8, 14)), ("Beta(1, 30)", stats.beta(1, 30))):
    et, hpd = equal_tailed(post), hpd_unimodal(post)
    print(f"{name}: mode {max(0, (post.args[0] - 1) / (sum(post.args) - 2)):.3f} | equal-tailed {et[0]:.4f} to {et[1]:.4f} (width {et[1] - et[0]:.4f})"
          f" | HPD {hpd[0]:.4f} to {hpd[1]:.4f} (width {hpd[1] - hpd[0]:.4f}) | density at HPD ends {post.pdf(hpd[0]):.3f}, {post.pdf(hpd[1]):.3f}")

rng = random.Random(4)
draws = [rng.betavariate(1, 30) for _ in range(50_000)]       # stand-in for MCMC output
(et_lo, et_hi), (h_lo, h_hi) = intervals_from_samples(draws)
print(f"from 50,000 draws of Beta(1, 30): equal-tailed {et_lo:.4f} to {et_hi:.4f}, HPD {h_lo:.4f} to {h_hi:.4f}")
```

```text
Beta(8, 14): mode 0.350 | equal-tailed 0.1811 to 0.5697 (width 0.3886) | HPD 0.1734 to 0.5606 (width 0.3872) | density at HPD ends 0.645, 0.645
Beta(1, 30): mode 0.000 | equal-tailed 0.0008 to 0.1157 (width 0.1149) | HPD 0.0000 to 0.0950 (width 0.0950) | density at HPD ends 30.000, 1.658
from 50,000 draws of Beta(1, 30): equal-tailed 0.0008 to 0.1156, HPD 0.0000 to 0.0954
```

For $\mathrm{Beta}(8, 14)$ the HPD ends have equal density (0.645). For $\mathrm{Beta}(1, 30)$ they do not: the interval is cut by the boundary at 0, where the density is highest. The sample-based intervals match the exact ones to the third decimal.

## Worked example

> [!example] Why more sequence data stop narrowing a divergence-time interval (toy model, invented numbers)
> A fossil-calibrated node has age $t_c$, known only to lie between 50 and 70 My: prior $t_c \sim \mathrm{Uniform}(50, 70)$. Under a clock, the sequences fix the **ratio** $R = t / t_c$ of a target node's age to the calibrated one, estimated as $\hat R = 0.4$ with standard error $2/\sqrt{L}$ for $L$ sites. In this toy model the posterior of $t$ is that of $R \times t_c$, with $R \sim \mathcal N(\hat R, 4/L)$ independent of $t_c$. Continuing the code above:
>
> ```python
> rng = random.Random(11)
> R_hat, s = 0.4, 2.0                          # estimated age ratio t / t_c and per-site spread (invented)
> for sites in (1_000, 10_000, 100_000, None):
>     se = 0.0 if sites is None else s / math.sqrt(sites)
>     t = [rng.gauss(R_hat, se) * rng.uniform(50, 70) for _ in range(100_000)]   # t = R * t_c
>     (e_lo, e_hi), (h_lo, h_hi) = intervals_from_samples(t)
>     label = "infinite" if sites is None else f"{sites:>8,}"
>     print(f"sites {label}: SE(R) {se:.4f} | mean {sum(t) / len(t):.2f} My | equal-tailed {e_lo:.2f} to {e_hi:.2f} (width {e_hi - e_lo:.2f}) | HPD {h_lo:.2f} to {h_hi:.2f} (width {h_hi - h_lo:.2f})")
> print(f"limit width 0.4 x 19 = {0.4 * 19:.2f}")
> ```
>
> ```text
> sites    1,000: SE(R) 0.0632 | mean 24.00 My | equal-tailed 15.75 to 33.10 (width 17.35) | HPD 15.62 to 32.93 (width 17.32)
> sites   10,000: SE(R) 0.0200 | mean 24.00 My | equal-tailed 19.46 to 28.92 (width 9.46) | HPD 19.40 to 28.85 (width 9.46)
> sites  100,000: SE(R) 0.0063 | mean 23.99 My | equal-tailed 20.13 to 27.94 (width 7.81) | HPD 20.09 to 27.90 (width 7.80)
> sites infinite: SE(R) 0.0000 | mean 24.00 My | equal-tailed 20.21 to 27.80 (width 7.59) | HPD 20.36 to 27.96 (width 7.59)
> limit width 0.4 x 19 = 7.60
> ```
>
> 1. **Ten times more sites** (1,000 to 10,000) almost halve the interval, from 17.4 to 9.5 My: sequence sampling still dominates.
> 2. **Another factor of ten** gains only 1.7 My, and infinitely many sites leave 7.6 My: $0.4$ times the 19 My spanned by the central 95 % of the calibration prior. The floor is set by the fossil, not by the sequences.[^dosreis]
> 3. **Interval type.** The two intervals agree here because the posterior is nearly symmetric. In the infinite-sites limit it is flat between 20 and 28 My, so any 8-My window of 95 % qualifies as HPD: the HPD is not unique for a flat posterior.
> 4. **Real analyses** sample rates, times and calibration densities jointly by MCMC, with soft bounds and many nodes; the toy keeps only the confounding of rate and time that creates the floor.

## Common misconceptions

> [!warning] "A 95 % credible interval contains the true value in 95 % of repeated experiments"
> That is the confidence property. A credible interval has it only on average over the prior; for a particular true value, such as a rare allele at 2 %, coverage can be far lower (Exercise 5).

> [!warning] "The credible interval is what the data say"
> It is what the data, the model **and the prior** say. With few reads, a boundary, or calibration-driven dating, the prior can dominate; report it, and check how the interval moves under a reasonable alternative prior ([[Prior Distribution]], [[Noninformative Prior]]).

> [!warning] "Equal-tailed and HPD are interchangeable"
> They differ for skewed posteriors (17 % in width for $\mathrm{Beta}(1, 30)$), the HPD changes with the parameterization, and an HPD region can be a union of intervals. State which one is reported, and on which scale.

> [!warning] "More sequence data will always narrow a dating interval"
> Once sequence sampling error is small, the interval is set by the calibrations; a strikingly narrow interval can also signal conflicting calibrations rather than precision.[^dosreis]

## Exercises

> [!question] Exercise 1 (L2)
> A posterior is uniform on $[0.2, 0.6]$. Give the 95 % equal-tailed interval. What is the 95 % HPD interval?

> [!success]- Solution
> The quantiles are $0.2 + 0.025 \times 0.4 = 0.21$ and $0.6 - 0.025 \times 0.4 = 0.59$: equal-tailed $[0.21, 0.59]$. All values have the same density, so every interval of length 0.38 inside $[0.2, 0.6]$ has probability 0.95 and the same minimal width: the HPD interval is not unique.

> [!question] Exercise 2 (L2)
> A paper reports "95 % interval 12 to 30 My" for a divergence time. Which statements are correct if it is a credible interval, and which if it is a confidence interval? (a) Given the data, model and priors, the divergence happened 12 to 30 My ago with probability 0.95. (b) Intervals computed this way would contain the true time in 95 % of repeated studies. (c) 95 % of the posterior draws of the time lie between 12 and 30 My. (d) For this confidence interval, the true time is in $[12, 30]$ with probability 0.95.

> [!success]- Solution
> (a) and (c) describe a credible interval. (b) is the defining property of a confidence interval. (d) is wrong: once computed, a confidence interval either contains the fixed true time or not; the 0.95 belongs to the procedure ([[Confidence Interval]]).

> [!question] Exercise 3 (L2, Python)
> Compute the 90 % equal-tailed and HPD intervals of $\mathrm{Beta}(8, 14)$ and check which is shorter.

> [!success]- Solution
> ```python
> p = stats.beta(8, 14)
> print([round(float(x), 4) for x in equal_tailed(p, 0.9)], [round(float(x), 4) for x in hpd_unimodal(p, 0.9)])
> # [0.2057, 0.5359] [0.1977, 0.5266]
> ```
>
> Widths 0.3302 and 0.3289: the HPD is slightly shorter and shifted toward the mode 0.35, because the posterior is mildly right-skewed.

> [!question] Exercise 4 (L3, Python)
> A divergence time has posterior $\mathrm{Gamma}(4, \text{scale } 10)$ My (illustrative). Compute 95 % equal-tailed and HPD intervals for $t$, then for $\log t$ from 200,000 draws, and transform the latter back. Which interval type is invariant?

> [!success]- Solution
> ```python
> g = stats.gamma(a=4, scale=10)
> et_t, hpd_t = equal_tailed(g), hpd_unimodal(g)
> rng = random.Random(8)
> logs = [math.log(rng.gammavariate(4, 10)) for _ in range(200_000)]
> (el_lo, el_hi), (hl_lo, hl_hi) = intervals_from_samples(logs)
> print(f"t: ET {et_t[0]:.2f} to {et_t[1]:.2f}, HPD {hpd_t[0]:.2f} to {hpd_t[1]:.2f}")
> print(f"log t back-transformed: ET {math.exp(el_lo):.2f} to {math.exp(el_hi):.2f}, HPD {math.exp(hl_lo):.2f} to {math.exp(hl_hi):.2f}")
> # t: ET 10.90 to 87.67, HPD 7.13 to 79.48
> # log t back-transformed: ET 10.87 to 87.63, HPD 12.20 to 95.19
> ```
>
> The equal-tailed interval is the same on both scales (up to Monte Carlo error): quantiles map through the increasing function $\exp$. The HPD interval moves from 7.1-79.5 to 12.2-95.2 My, because on the log scale the density is multiplied by the Jacobian $t$, which favours larger times.

> [!question] Exercise 5 (L3, Python)
> Prior $\theta \sim \mathrm{Beta}(2, 2)$, data $K \sim \mathrm{Bin}(20, \theta)$, 95 % equal-tailed credible interval from $\mathrm{Beta}(2 + K, 22 - K)$. Estimate its coverage when $\theta$ is drawn from the prior, then compute its exact coverage at $\theta = 0.02$, 0.1 and 0.5.

> [!success]- Solution
> ```python
> n, a0, b0 = 20, 2, 2
> cis = {k: equal_tailed(stats.beta(a0 + k, b0 + n - k)) for k in range(n + 1)}
> rng = random.Random(5)
> hits, reps = 0, 20_000
> for _ in range(reps):
>     th = rng.betavariate(a0, b0)
>     k = sum(rng.random() < th for _ in range(n))
>     hits += cis[k][0] <= th <= cis[k][1]
> print(f"coverage averaged over the prior: {hits / reps:.4f}")
> for th in (0.02, 0.1, 0.5):
>     cov = sum(stats.binom.pmf(k, n, th) for k in range(n + 1) if cis[k][0] <= th <= cis[k][1])
>     print(f"coverage at fixed theta = {th}: {cov:.4f}")
> # coverage averaged over the prior: 0.9507
> # coverage at fixed theta = 0.02: 0.6676
> # coverage at fixed theta = 0.1: 0.8670
> # coverage at fixed theta = 0.5: 0.9586
> ```
>
> Averaged over the prior, coverage is 0.95, as derived in Mathematical representation. At $\theta = 0.02$, $K = 0$ (probability 0.668) gives the interval 0.011 to 0.219 from $\mathrm{Beta}(2, 22)$, which covers 0.02; but $K = 1$ (probability 0.272) gives $\mathrm{Beta}(3, 21)$, whose interval starts at 0.028. The prior $\mathrm{Beta}(2, 2)$ puts little weight on such small values and pulls the interval above the truth, so coverage falls to 0.67.

> [!question] Exercise 6 (L3)
> In the toy model of the worked example, show that with infinitely many sites the width of the 95 % interval of $t$ is $R$ times the width of the 95 % interval of $t_c$, and explain what would reduce it.

> [!success]- Solution
> With $L \to \infty$, $R$ is known exactly, so $t = R\,t_c$ is a scaled copy of the calibration prior. Scaling by $R > 0$ maps quantiles to quantiles (Advanced: reparameterization), so the interval is $R$ times the calibration interval: $0.4 \times 19 = 7.6$ My. Only a narrower (well-justified) calibration on $t_c$, or additional independent calibrations on other nodes, can lower it; this is the infinite-sites floor described by dos Reis and Yang.[^dosreis]

## Mastery checklist

- [ ] 1 Recognized: I can define a credible interval and name the equal-tailed and HPD versions.
- [ ] 2 Understood: I can explain the difference from a confidence interval, when the two agree numerically, and why a credible interval covers on average over the prior only.
- [ ] 3 Practiced: I can compute both intervals from a closed-form posterior and from MCMC draws, and check the HPD equal-density condition.
- [ ] 4 Applied: I read the node-age intervals of a real dating analysis, identified the calibrations behind them, and checked how they change with the calibration priors.
- [ ] 5 Explained: I can teach the reparameterization behaviour of each interval type, the coverage of credible intervals at fixed parameter values, and the infinite-sites floor of divergence-time intervals.

## References

[^gelman]: [[Bayesian Data Analysis (Gelman)]], 3rd ed., single-parameter models (summarizing posterior inference: central posterior intervals and highest posterior density regions) and large-sample theory (normal approximation to the posterior, connections to non-Bayesian methods).
[^1805]: [[MIT 18.05 - Introduction to Probability and Statistics]], Spring 2022, Reading 16b "Probability Intervals" (probability intervals from a pmf or pdf, for priors and posteriors) and the Bayesian statistics part (comparison with frequentist inference).
[^1805ci]: [[MIT 18.05 - Introduction to Probability and Statistics]], Spring 2022, Reading 22 "Confidence Intervals Based on Normal Data" and Reading 23a "Confidence Intervals: Three Views".
[^dosreis]: [[dos Reis 2013 - The Unbearable Uncertainty of Bayesian Divergence Time Estimation]], dos Reis M, Yang Z, *Journal of Systematics and Evolution* 51(1):30-43: posterior intervals of divergence times level off at a non-zero limit as data grow (infinite-sites theory), partition into calibration and sequence-sampling uncertainty, overly narrow intervals from conflicting calibrations.
[^yang]: [[Molecular Evolution (Yang)]], Bayesian methods and Markov chain Monte Carlo in phylogenetics.
