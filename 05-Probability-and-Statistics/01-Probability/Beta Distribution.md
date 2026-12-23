---
aliases:
  - Beta(a, b)
  - Beta Law
  - Loi bêta
tags:
  - type/concept
  - domain/statistics
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Probability Density Function]]"
  - "[[Uniform Distribution]]"
  - "[[Binomial Distribution]]"
  - "[[Bayes' Theorem]]"
  - "[[Expected Value]]"
  - "[[Variance]]"
  - "[[Gamma Distribution]]"
related:
  - "[[Conjugate Prior]]"
  - "[[Beta-Binomial Model]]"
  - "[[Prior Distribution]]"
  - "[[Dirichlet Distribution]]"
  - "[[Allele Frequency]]"
  - "[[Fixation Index]]"
  - "[[DNA Methylation]]"
  - "[[Multiple Testing Correction]]"
  - "[[Q-Q Plot]]"
projects: []
sources:
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[MIT 18.05 - Introduction to Probability and Statistics]]"
  - "[[Bayesian Data Analysis (Gelman)]]"
  - "[[Du 2010 - Comparison of Beta-Value and M-Value Methods for Quantifying Methylation Levels]]"
  - "[[Balding 1995 - A Method for Quantifying Differentiation Between Populations at Multi-Allelic Loci]]"
  - "[[Principles of Population Genetics (Hartl)]]"
---

# Beta Distribution

> [!abstract]
> The beta distribution describes a quantity that is itself a proportion, between 0 and 1: the frequency of an allele in a subpopulation, the methylation level of a CpG, or what we believe about an unknown success probability before and after seeing data.

## Definition

A random variable $X \in (0, 1)$ has the **beta distribution** with shape parameters $a > 0$ and $b > 0$, $X \sim \mathrm{Beta}(a, b)$, if its density is

$$f(x) = \frac{x^{a-1}(1-x)^{b-1}}{B(a, b)}, \quad 0 < x < 1, \qquad B(a, b) = \int_0^1 u^{a-1}(1-u)^{b-1}\,du = \frac{\Gamma(a)\,\Gamma(b)}{\Gamma(a+b)}.$$

> [!tip] In plain words
> A flexible curve for an unknown proportion. Raising $a$ pushes the weight toward 1, raising $b$ toward 0; when both are large the curve is a narrow peak. $B(a, b)$ is the area under the top part (∫): dividing by it makes the total 1.

Its mean is $a/(a+b)$ and its variance $\dfrac{ab}{(a+b)^2(a+b+1)}$. $\mathrm{Beta}(1, 1)$ is the [[Uniform Distribution]] on $(0, 1)$.[^blitz8]

## Why it matters

- **Prior of a binomial proportion.** A beta prior on a success probability, combined with binomial data, gives a beta posterior: the textbook model for an allele fraction, a mutation frequency or an error rate estimated from counts ([[Conjugate Prior]], [[Beta-Binomial Model]]).[^blitz8][^1805][^gelman]
- **Methylation levels.** The Beta-value of a methylation array is the methylated intensity divided by the total intensity (plus an offset), a proportion between 0 and 1. If both intensities are gamma-distributed, it follows a beta distribution, hence its name ([[DNA Methylation]]).[^du]
- **Allele frequencies across subpopulations.** The Balding-Nichols model scatters subpopulation allele frequencies around the population frequency, with a spread set by Wright's $F_{ST}$; for a biallelic locus the scatter is a beta distribution ([[Fixation Index]], [[Allele Frequency]]).[^balding][^hartl]
- **Sorted p-values.** The $k$-th smallest of $n$ independent uniform p-values follows $\mathrm{Beta}(k, n - k + 1)$: the reference behind p-value Q-Q plots and the behaviour of the minimum p-value in genome-wide scans ([[Q-Q Plot]], [[Multiple Testing Correction]]).[^blitz8]

## Core (L2)

### Shapes and parameters

![[beta-distribution-shapes.svg]]

- **$a$ and $b$ pull toward 1 and 0.** The density behaves like $x^{a-1}$ near 0 and $(1-x)^{b-1}$ near 1. With $a, b < 1$ it piles up at both ends (U shape); $a = b = 1$ is flat; $a, b > 1$ give a single mode at $(a-1)/(a+b-2)$; $a = b$ is symmetric about 1/2.
- **Mean and concentration.** Writing $m = a/(a+b)$ and $\kappa = a + b$, the variance is $\dfrac{m(1-m)}{\kappa + 1}$: $m$ places the distribution, $\kappa$ sets how tightly it concentrates around $m$. $\mathrm{Beta}(2, 5)$ and $\mathrm{Beta}(20, 50)$ have the same mean 0.286, with standard deviations 0.160 and 0.054.
- **Pseudo-counts.** In Bayesian use, $\mathrm{Beta}(a, b)$ behaves like the information of $a$ successes and $b$ failures already seen (exactly so for integer $a, b$ after starting from a $\mathrm{Beta}(0,0)$ limit), which is why $\kappa$ is called the prior sample size.
- **Symmetry.** If $X \sim \mathrm{Beta}(a, b)$ then $1 - X \sim \mathrm{Beta}(b, a)$: the frequency of one allele and of the other.

### The prior of a binomial proportion

If $p \sim \mathrm{Beta}(a, b)$ and, given $p$, $K \sim \mathrm{Bin}(n, p)$ ([[Binomial Distribution]]), then by [[Bayes' Theorem]] the posterior is again a beta:[^blitz8][^1805][^gelman]

$$p \mid K = k \;\sim\; \mathrm{Beta}(a + k,\; b + n - k).$$

> [!tip] In plain words
> The two numbers of a beta act like successes and failures already seen before the experiment; the new ones are added to them. Starting from 2 and 2, then seeing 3 successes in 10 trials, gives 5 and 9.

The successes add to $a$, the failures to $b$. With a flat prior $\mathrm{Beta}(1, 1)$ and 7 reads carrying the alternative allele out of 20, the posterior is $\mathrm{Beta}(8, 14)$, with mean $8/22 = 0.364$ and 95 % of its mass between 0.181 and 0.570 (code below): 20 reads cannot distinguish a heterozygote at 0.5 from a subclonal variant at 0.25. The general theory of such updates, and the distribution of $K$ once $p$ is averaged out, are in [[Conjugate Prior]] and [[Beta-Binomial Model]].

### Proportions of gamma amounts

If $X \sim \mathrm{Gamma}(a, \lambda)$ and $Y \sim \mathrm{Gamma}(b, \lambda)$ are independent with the **same rate**, then

$$\frac{X}{X + Y} \sim \mathrm{Beta}(a, b),$$

independently of the total $X + Y$ ([[Gamma Distribution]]).[^blitz8] A proportion of two positive amounts is therefore beta when the amounts are gamma. This is the argument behind the name of the methylation Beta-value: if the methylated and unmethylated intensities are gamma-distributed, their proportion is beta.[^du] It is also the simplest way to simulate a beta (Computational representation).

> [!tip] In plain words
> The fraction is the share of the total that comes from $X$, always between 0 and 1. The larger $a$ is compared with $b$, the larger this share tends to be: on average, $a$ parts out of $a + b$.

## Advanced (L3)

### Allele frequencies across subpopulations

Let $\bar p$ be the frequency of an allele in a whole population, and $p$ its frequency in one randomly chosen subpopulation. Wright's fixation index measures the variance of $p$ among subpopulations relative to its maximum: $\operatorname{Var}(p) = F_{ST}\,\bar p(1 - \bar p)$ ([[Fixation Index]]).[^hartl] The Balding-Nichols model takes $p$ beta-distributed around $\bar p$, with $F_{ST}$ as its single differentiation parameter.[^balding] Matching the mean $\bar p$ and the variance $F\bar p(1-\bar p)$ with $m(1-m)/(\kappa + 1)$ gives $\kappa = (1 - F)/F$:

$$p \sim \mathrm{Beta}\Big(\bar p\,\frac{1 - F}{F},\; (1 - \bar p)\,\frac{1 - F}{F}\Big).$$

> [!tip] In plain words
> The allele frequency differs from one subpopulation to another, around the average $\bar p$. The factor $(1 - F)/F$ sets how tightly: at $F = 0.01$ it is 99 and the curve is a narrow peak, at $F = 0.5$ it is 1 and the curve piles up at both ends.

Small $F$ gives a large $\kappa$ and subpopulations close to $\bar p$; $F$ near 1 gives a U-shaped beta, with the allele nearly fixed or lost in most subpopulations (Worked example). An allele count in a sample from one subpopulation then mixes binomial sampling with this beta scatter ([[Beta-Binomial Model]]).

### Sorted p-values

If $U_1, \dots, U_n$ are independent uniform on $(0, 1)$, the $k$-th smallest satisfies $U_{(k)} \sim \mathrm{Beta}(k, n - k + 1)$, with mean $k/(n+1)$.[^blitz8] Under the null hypothesis p-values are uniform ([[Uniform Distribution]]), so a p-value Q-Q plot compares the sorted observed p-values with these expected positions, and the beta quantiles give its confidence band ([[Q-Q Plot]]). The smallest of $n$ null p-values is $\mathrm{Beta}(1, n)$, with mean $1/(n+1)$: in a scan of a million tests, a p-value of $10^{-6}$ is what chance alone delivers (Exercise 5).

### Beta-values and M-values

The array Beta-value is $\beta = \max(M, 0)/(\max(M, 0) + \max(U, 0) + 100)$, where $M$ and $U$ are the methylated and unmethylated intensities and 100 is Illumina's default offset; the M-value is $\log_2$ of the ratio of methylated to unmethylated intensity.[^du] Ignoring offsets, $\text{M-value} = \log_2\big(\beta/(1-\beta)\big)$, a base-2 logit. Beta-values are compressed near 0 and 1 (between 0 and 0.2, and 0.8 and 1), where a small change of $\beta$ is a large change of M (Exercise 6). Du and colleagues recommend M-values for differential methylation analysis and Beta-values for reporting.[^du]

## Mathematical representation

- **Beta function.** $B(a, b) = \Gamma(a)\Gamma(b)/\Gamma(a+b)$; for integers, $B(a, b) = \dfrac{(a-1)!\,(b-1)!}{(a+b-1)!}$.[^blitz8]
- **Moments.** $E[X] = \dfrac{B(a+1, b)}{B(a, b)} = \dfrac{\Gamma(a+1)\Gamma(a+b)}{\Gamma(a)\Gamma(a+b+1)} = \dfrac{a}{a+b}$ and, the same way, $E[X^2] = \dfrac{a(a+1)}{(a+b)(a+b+1)}$, so $\operatorname{Var}(X) = \dfrac{ab}{(a+b)^2(a+b+1)} = \dfrac{m(1-m)}{\kappa+1}$.
- **Posterior.** $f(p \mid k) \propto \underbrace{p^{a-1}(1-p)^{b-1}}_{\text{prior}}\;\underbrace{p^k(1-p)^{n-k}}_{\text{likelihood}} = p^{a+k-1}(1-p)^{b+n-k-1}$, the kernel of $\mathrm{Beta}(a+k, b+n-k)$; the normalizing constant follows from $B$.
- **Posterior mean as a weighted average.** $\dfrac{a + k}{a + b + n} = \dfrac{\kappa}{\kappa + n}\,m + \dfrac{n}{\kappa + n}\,\dfrac{k}{n}$: the prior mean and the observed fraction, weighted by prior sample size and data size.
- **Moment fit.** From a mean $m$ and variance $v$ (with $v < m(1-m)$): $\kappa = m(1-m)/v - 1$, $a = m\kappa$, $b = (1-m)\kappa$.
- **Order statistics.** $P(U_{(k)} \le x)$ is the probability that at least $k$ of $n$ uniforms fall below $x$, $\sum_{j \ge k}\binom{n}{j}x^j(1-x)^{n-j}$; differentiating gives the $\mathrm{Beta}(k, n-k+1)$ density.

## Computational representation

The density is computed in log space; a beta draw is a ratio of gamma draws (`random.betavariate(a, b)` does the same job), and `scipy.stats.beta` gives quantiles for intervals.

```python
import math
import random


def beta_pdf(x: float, a: float, b: float) -> float:
    """Density of Beta(a, b) on (0, 1), computed in log space."""
    if not 0 < x < 1:
        return 0.0
    log_beta_fn = math.lgamma(a) + math.lgamma(b) - math.lgamma(a + b)      # log B(a, b)
    return math.exp((a - 1) * math.log(x) + (b - 1) * math.log(1 - x) - log_beta_fn)


def beta_from_gammas(a: float, b: float, rng: random.Random) -> float:
    """X / (X + Y) with independent X ~ Gamma(a, 1) and Y ~ Gamma(b, 1) is Beta(a, b)."""
    x, y = rng.gammavariate(a, 1.0), rng.gammavariate(b, 1.0)
    return x / (x + y)


a, b = 2.0, 5.0
rng = random.Random(23)
xs = [beta_from_gammas(a, b, rng) for _ in range(200_000)]
m = sum(xs) / len(xs)
v = sum((x - m) ** 2 for x in xs) / (len(xs) - 1)
print(f"Beta(2, 5) from gammas: mean {m:.4f} (a/(a+b) = {a / (a + b):.4f}), variance {v:.5f} (formula {a * b / ((a + b) ** 2 * (a + b + 1)):.5f})")
h = 1e-4
print(f"P(X < 0.2): midpoint rule {sum(beta_pdf((i + 0.5) * h, a, b) for i in range(2000)) * h:.4f}, simulation {sum(x < 0.2 for x in xs) / len(xs):.4f}")

from scipy import stats
post = stats.beta(1 + 7, 1 + 13)                   # flat prior, 7 alternative reads out of 20
print(f"posterior Beta(8, 14): mean {post.mean():.4f}, 95 % central interval {post.ppf(0.025):.3f} to {post.ppf(0.975):.3f}")
print(f"SciPy Beta(2, 5): cdf(0.2) = {stats.beta(a, b).cdf(0.2):.4f}, mean {stats.beta(a, b).mean():.4f}")
```

```text
Beta(2, 5) from gammas: mean 0.2856 (a/(a+b) = 0.2857), variance 0.02554 (formula 0.02551)
P(X < 0.2): midpoint rule 0.3446, simulation 0.3454
posterior Beta(8, 14): mean 0.3636, 95 % central interval 0.181 to 0.570
SciPy Beta(2, 5): cdf(0.2) = 0.3446, mean 0.2857
```

Ratios of gammas reproduce the beta mean and variance, and the integrated density matches SciPy's CDF.

## Worked example

> [!example] How far can a subpopulation drift from the population frequency?
> An allele has frequency $\bar p = 0.3$ in a whole population (illustrative). Compare weak ($F = 0.01$) and strong ($F = 0.1$) differentiation. Continuing the code above:
>
> ```python
> p_bar = 0.3                                        # frequency in the whole population (illustrative)
> for F in (0.01, 0.1):
>     a_s, b_s = p_bar * (1 - F) / F, (1 - p_bar) * (1 - F) / F
>     sub = stats.beta(a_s, b_s)
>     print(f"F = {F}: Beta({a_s:.1f}, {b_s:.1f}) | SD {sub.std():.4f} | P(p > 0.5) = {sub.sf(0.5):.3g} | P(p < 0.1) = {sub.cdf(0.1):.3g}")
> rng = random.Random(95)
> F = 0.1
> draws = [beta_from_gammas(p_bar * (1 - F) / F, (1 - p_bar) * (1 - F) / F, rng) for _ in range(100_000)]
> md = sum(draws) / len(draws)
> vd = sum((x - md) ** 2 for x in draws) / (len(draws) - 1)
> print(f"simulated subpopulations: mean {md:.4f}, variance {vd:.5f} (F p(1 - p) = {F * p_bar * (1 - p_bar):.5f})")
> ```
>
> ```text
> F = 0.01: Beta(29.7, 69.3) | SD 0.0458 | P(p > 0.5) = 2.51e-05 | P(p < 0.1) = 2.22e-08
> F = 0.1: Beta(2.7, 6.3) | SD 0.1449 | P(p > 0.5) = 0.1 | P(p < 0.1) = 0.0643
> simulated subpopulations: mean 0.2992, variance 0.02094 (F p(1 - p) = 0.02100)
> ```
>
> 1. **Parameters.** $\kappa = (1-F)/F$ is 99 for $F = 0.01$ and 9 for $F = 0.1$; the shapes are $\kappa\bar p$ and $\kappa(1 - \bar p)$.
> 2. **Weak differentiation.** Subpopulations stay within about $\pm 0.09$ (two SDs) of 0.3; a subpopulation where the allele is in the majority is essentially impossible.
> 3. **Strong differentiation.** One subpopulation in ten has the allele above 0.5, and 6 % have it below 0.1: a reference panel built from the whole population would misjudge how rare a genotype is in such a subpopulation, the problem the model was built for in forensic matching.[^balding]
> 4. **Check.** The simulated frequencies have mean 0.3 and variance $F\bar p(1-\bar p) = 0.021$, the definition of $F_{ST}$ used to set the parameters.

## Common misconceptions

> [!warning] "A flat prior adds no information"
> $\mathrm{Beta}(1, 1)$ is flat on $p$, yet it acts like one success and one failure already observed: with 3 alternative reads out of 30, the posterior mean is $4/32 = 0.125$, not the observed 0.1 (Exercise 2). The effect fades as $n$ grows. Flat on $p$ is also not flat on $\log p$ or on the logit scale.

> [!warning] "A beta-distributed quantity is a count proportion"
> A beta describes a proportion that is itself random (a subpopulation frequency, a true methylation level). An observed fraction of reads $k/n$ is discrete and adds binomial sampling noise on top; modelling read fractions directly as beta ignores the depth $n$. The two layers together form the [[Beta-Binomial Model]].

> [!warning] "Beta-values can be analysed like any measurement"
> Their variance depends on their mean, $m(1-m)/(\kappa+1)$, and they are compressed near 0 and 1. Tests that assume constant variance behave better on M-values, the logit-type transform recommended for differential methylation.[^du]

## Exercises

> [!question] Exercise 1 (L2)
> For $\mathrm{Beta}(2, 8)$, give the mean, the variance and the mode. Read it as a prior on a mutation frequency: how many pseudo-observations does it carry?

> [!success]- Solution
> Mean $2/10 = 0.2$; variance $\frac{2 \times 8}{10^2 \times 11} = 0.0145$ (SD 0.121); mode $\frac{2-1}{10-2} = 0.125$. It weighs like 10 observations, 2 successes and 8 failures: data from 10 new trials would count as much as the prior, from 100 trials ten times more.

> [!question] Exercise 2 (L2)
> With a flat prior, 3 of 30 reads carry the alternative allele. Give the posterior, its mean, and compare with the observed fraction.

> [!success]- Solution
> $\mathrm{Beta}(1 + 3, 1 + 27) = \mathrm{Beta}(4, 28)$, mean $4/32 = 0.125$ against $3/30 = 0.1$. By the weighted-average formula, $\frac{2}{32}\times\frac12 + \frac{30}{32}\times 0.1 = 0.125$: the prior pulls toward 1/2 with weight $2/32$. `stats.beta(4, 28).ppf([0.025, 0.975])` gives 0.036 to 0.258.

> [!question] Exercise 3 (L2)
> Show that $\mathrm{Beta}(1, n)$ is the distribution of the minimum of $n$ independent uniforms, by computing $P(\min > x)$.

> [!success]- Solution
> $P(\min > x) = P(\text{all } U_i > x) = (1-x)^n$, so the density of the minimum is $n(1-x)^{n-1}$. The $\mathrm{Beta}(1, n)$ density is $(1-x)^{n-1}/B(1, n)$ with $B(1, n) = \Gamma(1)\Gamma(n)/\Gamma(n+1) = 1/n$: the same. Its mean is $1/(n+1)$.

> [!question] Exercise 4 (L3, Python)
> Continuing the code above, simulate array intensities for a mostly methylated CpG: $M \sim \mathrm{Gamma}(8)$ and $U \sim \mathrm{Gamma}(1.5)$, both with scale 500 (invented values). Compute Beta-values with and without the offset 100 and compare with $\mathrm{Beta}(8, 1.5)$.

> [!success]- Solution
> ```python
> rng = random.Random(7)
> vals, vals0 = [], []
> for _ in range(100_000):
>     M, U = rng.gammavariate(8, 500), rng.gammavariate(1.5, 500)   # invented intensities, common scale 500
>     vals.append(M / (M + U + 100))                 # Beta-value with Illumina's default offset 100
>     vals0.append(M / (M + U))                      # without the offset
> ref = stats.beta(8, 1.5)
> for name, vs in (("offset 100", vals), ("no offset", vals0)):
>     print(f"{name}: mean {sum(vs) / len(vs):.4f}, P(value < 0.6) = {sum(x < 0.6 for x in vs) / len(vs):.4f}")
> print(f"Beta(8, 1.5): mean {ref.mean():.4f}, P(X < 0.6) = {ref.cdf(0.6):.4f}")
> ```
>
> ```text
> offset 100: mean 0.8228, P(value < 0.6) = 0.0457
> no offset: mean 0.8421, P(value < 0.6) = 0.0384
> Beta(8, 1.5): mean 0.8421, P(X < 0.6) = 0.0382
> ```
>
> Without the offset the ratio is exactly $\mathrm{Beta}(8, 1.5)$. The offset pulls values down a little (mean 0.823 instead of 0.842), more when total intensity is low; with real intensities in the thousands the effect is small, which is why it is tolerated.

> [!question] Exercise 5 (L3)
> A genome-wide scan performs $n = 10^6$ independent tests, all null. What is the expected smallest p-value? What is the probability that it falls below $5 \times 10^{-8}$, and how does this threshold relate to a Bonferroni correction?

> [!success]- Solution
> The minimum is $\mathrm{Beta}(1, n)$, with mean $1/(n+1) \approx 10^{-6}$. $P(\min < t) = 1 - (1 - t)^n = 1 - (1 - 5\times10^{-8})^{10^6} = 0.0488 \approx 1 - e^{-0.05}$. The threshold is $0.05/10^6$, the Bonferroni level for a family-wise error of 5 % over $10^6$ independent tests: the chance that any null test passes it is just under 5 % ([[Multiple Testing Correction]]).

> [!question] Exercise 6 (L3)
> Convert Beta-values to M-values with $\log_2(\beta/(1-\beta))$. Compare the M-value change for $\beta$: 0.50 → 0.55 and 0.90 → 0.95. What does it say about the compression of Beta-values?

> [!success]- Solution
> $\log_2(0.55/0.45) - \log_2(1) = 0.290$, while $\log_2(19) - \log_2(9) = 4.248 - 3.170 = 1.078$. The same 0.05 step of $\beta$ is almost four times larger on the M scale near the edge: Beta-values squeeze the high and low range, where the variance is also smaller ($m(1-m)$), so differences near 0 or 1 are under-weighted by tests applied to $\beta$ directly.

## Mastery checklist

- [ ] 1 Recognized: I can write the beta density, its mean and variance, and recognize $\mathrm{Beta}(1,1)$ as the uniform.
- [ ] 2 Understood: I can explain $a$, $b$ as pseudo-counts, the mean-concentration form, the beta-binomial update and why a ratio of gammas is beta.
- [ ] 3 Practiced: I can compute posteriors and intervals for a proportion, fit a beta by moments and simulate it from gammas in Python.
- [ ] 4 Applied: on real data, I fitted a beta to methylation Beta-values or to allele frequencies across populations, or built a p-value Q-Q plot with beta bands.
- [ ] 5 Explained: I can teach how the beta links Bayesian estimation, population differentiation and order statistics, and why Beta-values are transformed before testing.

## References

[^blitz8]: [[Introduction to Probability (Blitzstein)]], 2nd ed., ch. 8 "Transformations" (the beta distribution and the beta function, beta-binomial conjugacy, the beta-gamma connection, order statistics of uniforms).
[^1805]: [[MIT 18.05 - Introduction to Probability and Statistics]], Spring 2022, class 15 "Beta Distributions, Conjugate Priors; Choosing Priors" and Reading 15 "Conjugate Priors: Beta and Normal".
[^gelman]: [[Bayesian Data Analysis (Gelman)]], 3rd ed., single-parameter models (binomial data with a beta prior).
[^du]: [[Du 2010 - Comparison of Beta-Value and M-Value Methods for Quantifying Methylation Levels]], *BMC Bioinformatics* 11:587: definitions of the Beta-value (offset 100) and the M-value, beta distribution of Beta-values under gamma-distributed intensities, compression of Beta-values near 0 and 1, M-values recommended for differential analysis.
[^balding]: [[Balding 1995 - A Method for Quantifying Differentiation Between Populations at Multi-Allelic Loci]], *Genetica* 96:3-12: subpopulation allele frequencies with a single differentiation parameter, for forensic identity and paternity inference.
[^hartl]: [[Principles of Population Genetics (Hartl)]], 4th ed., material on population subdivision and F-statistics.
