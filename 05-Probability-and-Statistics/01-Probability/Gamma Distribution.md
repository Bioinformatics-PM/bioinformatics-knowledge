---
aliases:
  - Gamma(a, λ)
  - Erlang Distribution
  - Gamma Law
  - Loi gamma
tags:
  - type/concept
  - domain/statistics
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Exponential Distribution]]"
  - "[[Poisson Distribution]]"
  - "[[Probability Density Function]]"
  - "[[Expected Value]]"
  - "[[Variance]]"
  - "[[Improper Integral]]"
related:
  - "[[Negative Binomial Distribution]]"
  - "[[Beta Distribution]]"
  - "[[Poisson Process]]"
  - "[[Among-Site Rate Variation]]"
  - "[[Nucleotide Substitution Model]]"
  - "[[Jukes-Cantor Model]]"
  - "[[Maximum Likelihood Phylogenetics]]"
  - "[[Chi-Square Distribution]]"
  - "[[Conjugate Prior]]"
  - "[[Central Limit Theorem]]"
projects: []
sources:
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]]"
  - "[[Yang 1994 - Maximum Likelihood Phylogenetic Estimation with Variable Rates over Sites]]"
  - "[[Molecular Evolution (Yang)]]"
---

# Gamma Distribution

> [!abstract]
> The gamma distribution is the waiting time for several successive random events, and more generally a flexible model for positive, right-skewed quantities: in phylogenetics it describes how substitution rates vary from site to site, the "+G" of models such as GTR+G.

## Definition

A random variable $X > 0$ has the **gamma distribution** with shape $a > 0$ and rate $\lambda > 0$, $X \sim \mathrm{Gamma}(a, \lambda)$, if its density is

$$f(x) = \frac{\lambda^a}{\Gamma(a)}\,x^{a-1}e^{-\lambda x}, \quad x > 0, \qquad \Gamma(a) = \int_0^\infty u^{a-1}e^{-u}\,du.$$

> [!tip] In plain words
> Two forces shape the curve: when $a$ is above 1, the power of $x$ makes it rise at first, then $e^{-\lambda x}$ wins and pulls it down. The result is a hump with a long right tail. The fraction in front makes the total area 1.

Then $E[X] = a/\lambda$ and $\operatorname{Var}(X) = a/\lambda^2$. With $a = 1$ it is the [[Exponential Distribution]] $\mathrm{Exp}(\lambda)$; for an integer $a = k$ it is the distribution of a sum of $k$ independent $\mathrm{Exp}(\lambda)$ waiting times (also called the Erlang distribution).[^blitz8] The **gamma function** $\Gamma$ extends the factorial: $\Gamma(k) = (k-1)!$ for integers.[^blitz8]

## Why it matters

- **Rate variation among sites.** Some positions of a gene (third codon positions, loops) change much faster than others (active sites). Substitution models multiply the rate of each site by a random factor $r$ drawn from a gamma distribution with mean 1, and Yang's discrete approximation by a few rate categories made this practical in maximum likelihood phylogenetics: the "+G" of model names ([[Among-Site Rate Variation]], [[Nucleotide Substitution Model]]).[^yang94][^yang]
- **Waiting for several events.** In a [[Poisson Process]] of rate $\lambda$, the time of the $k$-th event is $\mathrm{Gamma}(k, \lambda)$: the $k$-th substitution along a lineage, the $k$-th read start along a chromosome.[^6041][^blitz8] A process that needs $k$ successive exponential steps (several steps of degradation or of activation) also has a gamma duration, which is less variable than a single step of the same mean (Exercise 2).
- **Overdispersed counts.** A Poisson count whose rate is gamma-distributed across replicates is negative binomial: the model of RNA-seq counts ([[Negative Binomial Distribution]]).[^blitz8]
- **Priors and test statistics.** The gamma is the conjugate prior of a Poisson rate ([[Conjugate Prior]]), and the chi-square distribution with $\nu$ degrees of freedom is $\mathrm{Gamma}(\nu/2, 1/2)$ ([[Chi-Square Distribution]]).[^blitz8][^blitz10]

## Core (L2)

### Sums of exponential waits

If $T_1, \dots, T_k$ are independent $\mathrm{Exp}(\lambda)$, then $S_k = T_1 + \dots + T_k \sim \mathrm{Gamma}(k, \lambda)$, with mean $k/\lambda$ and variance $k/\lambda^2$ by adding means and variances of independent terms ([[Variance]]).[^blitz8] In a Poisson process, $S_k$ is the time of the $k$-th event, and "the $k$-th event comes after $t$" is the same as "fewer than $k$ events by time $t$":

$$P(S_k > t) = P(N_t < k) = \sum_{j=0}^{k-1} e^{-\lambda t}\frac{(\lambda t)^j}{j!}, \qquad N_t \sim \mathrm{Pois}(\lambda t).$$

> [!tip] In plain words
> Add the Poisson chances of seeing 0, 1, 2 and so on, up to $k - 1$ events by time $t$; $\lambda t$ is the number expected by then. If 2 are expected, the second one is still to come with chance $0.135 + 0.271 = 0.406$.

This duality turns gamma tail probabilities with integer shape into Poisson sums ([[Poisson Distribution]]). Example: with substitutions at rate 2 per unit time along a lineage, the third substitution comes after time 2 with probability $P(\mathrm{Pois}(4) < 3) = 13e^{-4} = 0.238$.

### Shape and rate

![[gamma-rate-heterogeneity-shapes.svg]]

- **The shape $a$ sets the form.** The coefficient of variation is $\mathrm{CV} = 1/\sqrt{a}$ and the skewness $2/\sqrt{a}$, whatever the rate.[^blitz8] For $a < 1$ the density is infinite at 0 and decreasing (many values near 0, a long tail); $a = 1$ is the exponential; for $a > 1$ the density rises from 0 to a mode at $(a-1)/\lambda$; for large $a$ it approaches a normal shape ([[Central Limit Theorem]]).
- **The rate $\lambda$ sets the scale.** If $X \sim \mathrm{Gamma}(a, \lambda)$ then $cX \sim \mathrm{Gamma}(a, \lambda/c)$: changing units changes only the rate. The **scale** $\theta = 1/\lambda$ is the other common parameterization.
- **Fitting by moments.** From a mean $m$ and a variance $v$: $a = m^2/v$, $\lambda = m/v$ (Mathematical representation).

| Parameterization | Density | Mean | Used by |
|---|---|---|---|
| shape $a$, rate $\lambda$ | $\frac{\lambda^a}{\Gamma(a)}x^{a-1}e^{-\lambda x}$ | $a/\lambda$ | Blitzstein, most phylogenetics texts |
| shape $a$, scale $\theta = 1/\lambda$ | $\frac{1}{\Gamma(a)\theta^a}x^{a-1}e^{-x/\theta}$ | $a\theta$ | `random.gammavariate`, NumPy, SciPy |

### Adding gammas

Independent gammas with the **same rate** add their shapes: $\mathrm{Gamma}(a_1, \lambda) + \mathrm{Gamma}(a_2, \lambda) \sim \mathrm{Gamma}(a_1 + a_2, \lambda)$.[^blitz8] Waiting for 3 events and then for 2 more is waiting for 5. With different rates the sum is not gamma.

## Advanced (L3)

### The "+G" of substitution models

Each site $s$ of an alignment gets a relative rate $r_s \sim \mathrm{Gamma}(\alpha, \alpha)$: mean 1 (so branch lengths keep their meaning, expected substitutions per site) and variance $1/\alpha$. The shape $\alpha$ is estimated from the data; small values mean strong heterogeneity.[^yang94][^yang] Because the rate of a site is unknown, its likelihood averages over rates, $L_s = \int_0^\infty P(\text{column } s \mid r)\,g(r)\,dr$, an integral to compute for every site and every tree. Yang's discrete gamma replaces it by an average over $K$ equal-probability categories, each represented by one rate:[^yang94]

```mermaid
flowchart LR
    G["Gamma(α, α)<br/>rates across sites"] --> C["cut into K = 4<br/>equal-probability categories"]
    C --> R["one rate per category<br/>(its mean): r₁ < r₂ < r₃ < r₄"]
    R --> L["site likelihood<br/>L_s ≈ ¼ Σ_k P(column s | r_k)"]
    L --> T["tree likelihood<br/>∏ over sites"]
```

For $\alpha = 0.5$ the four category means are 0.033, 0.252, 0.820 and 2.894 (Worked example): the fastest quarter of the sites carries 72 % of the substitutions. Every site is averaged over all categories, never assigned to one. Invariable sites and model choice are treated in [[Among-Site Rate Variation]].

### Why ignoring rate variation shortens branches

Under the [[Jukes-Cantor Model]], a site with rate $r$ on a branch of length $d$ differs between its two ends with probability $\frac34\big(1 - e^{-4rd/3}\big)$. Averaging over $r \sim \mathrm{Gamma}(\alpha, \alpha)$ with the Laplace transform $E[e^{-sr}] = (1 + s/\alpha)^{-\alpha}$ (Mathematical representation) gives

$$p = \frac34\Big[1 - \Big(1 + \frac{4d}{3\alpha}\Big)^{-\alpha}\Big] \quad\Longleftrightarrow\quad d = \frac{3\alpha}{4}\Big[\Big(1 - \frac{4p}{3}\Big)^{-1/\alpha} - 1\Big].$$

> [!tip] In plain words
> Same idea as the equal-rates curve, averaged over slow and fast sites; a small $\alpha$ means very unequal sites. The more unequal they are, the more hidden changes a given $p$ implies: for $p = 0.3$, equal rates give $d = 0.38$, but $\alpha = 0.5$ gives 0.67.

Slow sites rarely change and fast sites saturate, so fewer sites differ than under equal rates, and the plain Jukes-Cantor distance applied to such data underestimates the branch length (Worked example, Exercise 5). This is why "+G" usually lengthens the estimated branches, the deep ones most.

### Gamma as a mixing distribution

Letting a parameter vary according to a gamma is the general recipe behind several models: a gamma-distributed Poisson rate gives the negative binomial ([[Negative Binomial Distribution]]), a gamma-distributed site rate gives "+G", and a gamma prior on a Poisson rate gives a gamma posterior ([[Conjugate Prior]]).[^blitz8] The ratio $X/(X+Y)$ of two independent gammas with the same rate is beta-distributed ([[Beta Distribution]]).

## Mathematical representation

- **Gamma function.** Integration by parts gives $\Gamma(a + 1) = a\,\Gamma(a)$, so $\Gamma(k) = (k-1)!$; also $\Gamma(1/2) = \sqrt{\pi}$.[^blitz8]
- **Normalization.** Substituting $u = \lambda x$: $\int_0^\infty \frac{\lambda^a}{\Gamma(a)}x^{a-1}e^{-\lambda x}\,dx = \frac{1}{\Gamma(a)}\int_0^\infty u^{a-1}e^{-u}\,du = 1$ ([[Improper Integral]]).
- **Moments.** The same substitution gives $E[X^n] = \dfrac{\Gamma(a + n)}{\Gamma(a)\,\lambda^n}$, so $E[X] = a/\lambda$, $E[X^2] = a(a+1)/\lambda^2$ and $\operatorname{Var}(X) = a/\lambda^2$.
- **Size-biasing.** $x\,f(x; a, \lambda) = \frac{a}{\lambda}\,f(x; a + 1, \lambda)$. For rates with mean 1, the mean of $r$ over an interval $(c_0, c_1)$ equals $P(c_0 < R' < c_1)$ with $R' \sim \mathrm{Gamma}(\alpha + 1, \alpha)$: this computes the discrete-gamma category means.
- **Laplace transform.** $E[e^{-sX}] = \int_0^\infty \frac{\lambda^a}{\Gamma(a)}x^{a-1}e^{-(\lambda + s)x}\,dx = \Big(\frac{\lambda}{\lambda + s}\Big)^a$. For independent $X_1, X_2$ with the same rate the transforms multiply, $(\lambda/(\lambda+s))^{a_1 + a_2}$, which identifies $\mathrm{Gamma}(a_1 + a_2, \lambda)$; with $a = 1$ this proves that $k$ exponentials sum to $\mathrm{Gamma}(k, \lambda)$.
- **Method of moments.** Solving $m = a/\lambda$, $v = a/\lambda^2$ gives $a = m^2/v$ and $\lambda = m/v$; maximum likelihood for $a$ has no closed form and is solved numerically ([[Maximum Likelihood Estimation]]).

## Computational representation

The density is computed in log space with `math.lgamma`. Note the parameterization of each library: `random.gammavariate(alpha, beta)`, NumPy and SciPy take the **scale** $1/\lambda$.

```python
import math
import random


def gamma_pdf(x: float, shape: float, rate: float) -> float:
    """Density of Gamma(shape, rate), computed in log space to avoid overflow."""
    if x <= 0:
        return 0.0
    return math.exp(shape * math.log(rate) + (shape - 1) * math.log(x) - rate * x - math.lgamma(shape))


def erlang_sf(t: float, k: int, rate: float) -> float:
    """P(S_k > t) for the time S_k of the k-th event of a Poisson process: fewer than k events by time t."""
    m = rate * t
    return sum(math.exp(-m) * m**j / math.factorial(j) for j in range(k))


rng = random.Random(3)
k, rate = 3, 2.0                                   # 3 events, 2 per unit time (illustrative)
sums = [sum(rng.expovariate(rate) for _ in range(k)) for _ in range(200_000)]
mean = sum(sums) / len(sums)
var = sum((s - mean) ** 2 for s in sums) / (len(sums) - 1)
print(f"sum of 3 Exp(2): mean {mean:.4f} (3/2 = 1.5), variance {var:.4f} (3/4 = 0.75)")
print(f"P(S > 2): simulated {sum(s > 2 for s in sums) / len(sums):.4f}, Poisson sum {erlang_sf(2.0, k, rate):.4f}")
h = 1e-3                                           # midpoint rule on [0, 40] and [2, 40]
area = sum(gamma_pdf((i + 0.5) * h, k, rate) for i in range(40_000)) * h
tail = sum(gamma_pdf(2 + (i + 0.5) * h, k, rate) for i in range(38_000)) * h
print(f"integral of the density {area:.6f}, tail beyond 2 {tail:.4f}")
direct = [rng.gammavariate(k, 1 / rate) for _ in range(200_000)]   # second argument is the SCALE 1/rate
print(f"random.gammavariate(3, 0.5): mean {sum(direct) / len(direct):.4f}")

from scipy import stats
g = stats.gamma(a=k, scale=1 / rate)               # SciPy also takes the scale
print(f"SciPy: pdf(1) = {g.pdf(1):.4f} (by hand {gamma_pdf(1, k, rate):.4f}), sf(2) = {g.sf(2):.4f}, mean {g.mean()}, var {g.var()}")
```

```text
sum of 3 Exp(2): mean 1.5017 (3/2 = 1.5), variance 0.7478 (3/4 = 0.75)
P(S > 2): simulated 0.2384, Poisson sum 0.2381
integral of the density 1.000000, tail beyond 2 0.2381
random.gammavariate(3, 0.5): mean 1.5000
SciPy: pdf(1) = 0.5413 (by hand 0.5413), sf(2) = 0.2381, mean 1.5, var 0.75
```

Sums of three exponentials, the integrated density, the Poisson sum and SciPy agree on the tail probability 0.238.

## Worked example

> [!example] Four rate categories for a fast-evolving gene
> Take $\alpha = 0.5$, a strongly heterogeneous gene, and a branch of length $d = 0.5$ substitutions per site. Continuing the code above:
>
> ```python
> def discrete_gamma_means(alpha: float, K: int = 4) -> list[float]:
>     """Mean rate of each of K equal-probability categories of Gamma(alpha, rate alpha)."""
>     cuts = [stats.gamma.ppf(i / K, a=alpha, scale=1 / alpha) for i in range(K + 1)]   # 0, quantiles, inf
>     # r * density_alpha(r) = density_{alpha+1}(r) when the mean is 1, so the mean of category i
>     # is K * P(cut_i < R' < cut_{i+1}) with R' ~ Gamma(alpha + 1, rate alpha)
>     upper = [stats.gamma.cdf(c, a=alpha + 1, scale=1 / alpha) for c in cuts]
>     return [float(K * (upper[i + 1] - upper[i])) for i in range(K)]
>
>
> d = 0.5                                            # branch length, substitutions per site
> rates = discrete_gamma_means(0.5)
> print("category means (alpha = 0.5):", [round(r, 4) for r in rates], "| average", round(sum(rates) / 4, 4))
> p_equal = 0.75 * (1 - math.exp(-4 * d / 3))
> p_disc = sum(0.75 * (1 - math.exp(-4 * r * d / 3)) for r in rates) / 4
> p_cont = 0.75 * (1 - (1 + 4 * d / (3 * 0.5)) ** -0.5)
> print(f"p differing: equal rates {p_equal:.4f} | discrete gamma {p_disc:.4f} | continuous gamma {p_cont:.4f}")
> print(f"JC distance from the gamma p, ignoring rate variation: {-0.75 * math.log(1 - 4 * p_cont / 3):.4f} (true d = {d})")
> ```
>
> ```text
> category means (alpha = 0.5): [0.0334, 0.2519, 0.8203, 2.8944] | average 1.0
> p differing: equal rates 0.3649 | discrete gamma 0.2724 | continuous gamma 0.2590
> JC distance from the gamma p, ignoring rate variation: 0.3177 (true d = 0.5)
> ```
>
> 1. **Categories.** The quartiles of $\mathrm{Gamma}(0.5, 0.5)$ cut the sites into four equally likely classes; their mean rates span almost two orders of magnitude and average exactly 1.
> 2. **Differences.** Under equal rates 36.5 % of the sites would differ; with gamma rates only 25.9 % do, because the slow sites almost never change while the fast ones saturate near 3/4. Four categories give 27.2 %, already close (Exercise 6).
> 3. **Consequence.** Reading 25.9 % with the equal-rates Jukes-Cantor formula gives $d = 0.318$: the branch appears 36 % shorter than it is. The gamma formula with $\alpha = 0.5$ recovers 0.5.

## Common misconceptions

> [!warning] "The second parameter is the rate"
> In `random.gammavariate(alpha, beta)`, NumPy's `gamma(shape, scale)` and SciPy's `gamma(a, scale=...)`, the second parameter is the **scale** $1/\lambda$. Passing a rate of 2 where a scale is expected divides the mean by 4. Check every library against a known mean (Exercise 3).

> [!warning] "A larger α means more rate variation"
> It is the reverse: the coefficient of variation of the rates is $1/\sqrt{\alpha}$. An estimated $\alpha$ of 0.3 means extreme heterogeneity; $\alpha$ of 20 means nearly equal rates.

> [!warning] "The shape counts events"
> Only an integer shape is a number of exponential steps. The shape can be any positive real ($\alpha = 0.5$ for site rates, $r = 1/\alpha$ for RNA-seq dispersion): the gamma is then a flexible family for positive skewed quantities, not a waiting-time story.

> [!warning] "Each site belongs to one rate category"
> The discrete gamma approximates a continuous distribution; the likelihood of every site averages over all categories. Categories are not biological classes of sites (posterior rates per site are a separate computation).

## Exercises

> [!question] Exercise 1 (L2)
> Let $X \sim \mathrm{Gamma}(3, 2)$ (shape 3, rate 2). Give its mean, variance, standard deviation and coefficient of variation, and compute $P(X > 2)$ without integrating.

> [!success]- Solution
> Mean $3/2 = 1.5$, variance $3/4 = 0.75$, SD 0.866, CV $1/\sqrt3 = 0.577$. $X$ is the time of the third event of a Poisson process of rate 2, so $P(X > 2) = P(\mathrm{Pois}(4) \le 2) = e^{-4}(1 + 4 + 8) = 13e^{-4} = 0.238$.

> [!question] Exercise 2 (L2)
> Two illustrative models of mRNA degradation have the same mean lifetime of 1 h: one step at rate 1 per hour, or three successive steps at rate 3 per hour each. Compare their variances and the probability of being degraded within 12 minutes. What does this say about the hazard?

> [!success]- Solution
> One step: $\mathrm{Exp}(1)$, variance 1, $P(T < 0.2) = 1 - e^{-0.2} = 0.181$. Three steps: $\mathrm{Gamma}(3, 3)$, variance $3/9 = 0.333$, $P(S < 0.2) = 1 - e^{-0.6}(1 + 0.6 + 0.18) = 0.023$. Early degradation is eight times rarer with three steps, because all three must happen first: the hazard starts at 0 and rises toward 3 per hour, whereas the single step has a constant hazard ([[Exponential Distribution]]). A lifetime distribution with few very early events and a lower variance than its squared mean points to a multi-step process.

> [!question] Exercise 3 (L2, Python)
> Continuing the code above, model an invented cell-to-cell expression level with mean 50 transcripts and coefficient of variation 0.6 by a gamma. Find shape and scale, simulate, and show what happens if the rate is passed instead of the scale.

> [!success]- Solution
> $\mathrm{CV} = 1/\sqrt a$ gives $a = 1/0.36 = 2.78$; mean $a\theta = 50$ gives $\theta = 18$.
>
> ```python
> import statistics
> mu, cv = 50.0, 0.6
> shape = 1 / cv**2
> scale = mu / shape
> rng = random.Random(33)
> xs = [rng.gammavariate(shape, scale) for _ in range(100_000)]
> m = sum(xs) / len(xs)
> print(f"shape {shape:.3f}, scale {scale:.2f} | simulated mean {m:.2f}, CV {statistics.stdev(xs) / m:.3f}")
> wrong = [rng.gammavariate(shape, 1 / scale) for _ in range(100_000)]
> print(f"rate passed instead of scale: mean {sum(wrong) / len(wrong):.4f}")
> ```
>
> ```text
> shape 2.778, scale 18.00 | simulated mean 50.00, CV 0.599
> rate passed instead of scale: mean 0.1544
> ```
>
> The wrong call runs without error and returns a mean of $2.78/18 = 0.154$ instead of 50: only a check against the expected mean catches it.

> [!question] Exercise 4 (L3, Python)
> With $\alpha = 0.5$, what fraction of sites evolve at less than a tenth of the average rate, and what fraction at more than twice the average? What share of all substitutions falls in the fastest quarter of the sites?

> [!success]- Solution
> ```python
> g5 = stats.gamma(a=0.5, scale=2)                  # Gamma(0.5, rate 0.5): mean 1
> print(f"P(r < 0.1) = {g5.cdf(0.1):.3f}, P(r > 2) = {g5.sf(2):.3f}, share of substitutions in the fastest quarter {rates[3] / 4:.3f}")
> ```
>
> ```text
> P(r < 0.1) = 0.248, P(r > 2) = 0.157, share of substitutions in the fastest quarter 0.724
> ```
>
> A quarter of the sites are almost frozen and 16 % run more than twice as fast as average. Since substitutions accumulate in proportion to the rate, the fastest category (mean 2.894 out of a total of 4) carries 72 % of them: most of the signal on long branches comes from sites that may already be saturated.

> [!question] Exercise 5 (L3)
> Derive the gamma Jukes-Cantor formula from the Laplace transform of the gamma, then compute the distance for $p = 0.3$ differing sites with the plain Jukes-Cantor formula and with $\alpha = 0.5$.

> [!success]- Solution
> $p = E\big[\frac34(1 - e^{-4rd/3})\big] = \frac34\big(1 - E[e^{-sr}]\big)$ with $s = 4d/3$, and $E[e^{-sr}] = (\alpha/(\alpha + s))^{\alpha} = (1 + 4d/(3\alpha))^{-\alpha}$. Solving for $d$: $(1 + 4d/(3\alpha))^{-\alpha} = 1 - 4p/3$, so $d = \frac{3\alpha}{4}\big[(1 - 4p/3)^{-1/\alpha} - 1\big]$. With $p = 0.3$: Jukes-Cantor $-\frac34\ln 0.6 = 0.383$; gamma, $\alpha = 0.5$: $0.375\,(0.6^{-2} - 1) = 0.667$. Ignoring rate variation underestimates this distance by 43 %. As $\alpha \to \infty$ the gamma formula tends to the plain one.

> [!question] Exercise 6 (L3, Python)
> How many categories does the discrete gamma need? For $\alpha = 0.5$ and $d = 0.5$, compare the expected proportion of differing sites with $K = 1, 2, 4, 8, 16$ categories to the continuous value.

> [!success]- Solution
> ```python
> for K in (1, 2, 4, 8, 16):
>     rs = discrete_gamma_means(0.5, K)
>     print(f"K = {K:2d}: p = {sum(0.75 * (1 - math.exp(-4 * r * d / 3)) for r in rs) / K:.4f}")
> print(f"continuous: p = {p_cont:.4f}")
> ```
>
> ```text
> K =  1: p = 0.3649
> K =  2: p = 0.3003
> K =  4: p = 0.2724
> K =  8: p = 0.2630
> K = 16: p = 0.2601
> continuous: p = 0.2590
> ```
>
> One category is the equal-rates model. The error falls quickly: 0.013 with 4 categories, 0.004 with 8. Each category multiplies the cost of the likelihood by one full pass over the tree, so 4 is a common compromise between accuracy and speed.

## Mastery checklist

- [ ] 1 Recognized: I can write the gamma density, its mean $a/\lambda$ and variance $a/\lambda^2$, and recognize the exponential and Erlang special cases.
- [ ] 2 Understood: I can explain the gamma as a sum of exponential waits, the Poisson duality of its tail, the roles of shape and rate, and what "+G" assumes about sites.
- [ ] 3 Practiced: I can compute gamma probabilities by hand and with SciPy, convert between rate and scale, and compute discrete-gamma category rates in Python.
- [ ] 4 Applied: on a real alignment, I compared a model with and without "+G" and checked how the estimated $\alpha$ changed the branch lengths.
- [ ] 5 Explained: I can teach why ignoring rate heterogeneity shortens branches, how the gamma serves as a mixing distribution (negative binomial, "+G", conjugate prior) and why four categories are usually enough.

## References

[^blitz8]: [[Introduction to Probability (Blitzstein)]], 2nd ed., ch. 8 "Transformations" (the gamma function and the gamma distribution: density, moments, sums of independent exponentials, sums of gammas with the same rate, gamma-Poisson conjugacy, connections with the beta).
[^blitz10]: [[Introduction to Probability (Blitzstein)]], 2nd ed., ch. 10 "Inequalities and Limit Theorems" (the chi-square distribution as a gamma).
[^6041]: [[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]], the Poisson process (time of the $k$-th arrival).
[^yang94]: [[Yang 1994 - Maximum Likelihood Phylogenetic Estimation with Variable Rates over Sites]], *J Mol Evol* 39(3):306-314: gamma-distributed rates over sites and their approximation by several discrete categories.
[^yang]: [[Molecular Evolution (Yang)]], 2014, treatment of rate variation among sites in models of nucleotide substitution.
