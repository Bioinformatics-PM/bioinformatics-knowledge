---
aliases:
  - Power-Law Relationship
  - Power-Law Distribution
  - Scaling Law
  - Allometric Scaling
  - Allometry
  - Loi de puissance
tags:
  - type/concept
  - domain/mathematics
  - domain/biology
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Mathematical Model]]"
  - "[[Exponential Growth]]"
  - "[[Logarithm]]"
  - "[[Linear Regression]]"
related:
  - "[[Degree Distribution]]"
  - "[[Scale-Free Network]]"
  - "[[Graph]]"
  - "[[Biological Network]]"
  - "[[Protein-Protein Interaction Network]]"
  - "[[Random Graph]]"
  - "[[Order-of-Magnitude Estimation]]"
  - "[[Dimensional Analysis]]"
  - "[[Probability Distribution]]"
  - "[[Maximum Likelihood Estimation]]"
  - "[[Least Squares]]"
  - "[[Model Selection]]"
  - "[[Hill Function]]"
projects: []
sources:
  - "[[West 1997 - A General Model for the Origin of Allometric Scaling Laws in Biology]]"
  - "[[Clauset 2009 - Power-Law Distributions in Empirical Data]]"
  - "[[Barabási 2004 - Network Biology]]"
---

# Power Law

> [!abstract]
> A power law $y = a x^b$ multiplies $y$ by the same factor $2^b$ every time $x$ doubles, whatever $x$: it is a straight line of slope $b$ on log-log axes, it describes how metabolic rate scales with body mass, and, as a probability distribution, it gives the heavy tails of network degree distributions, whose exponent must be estimated by maximum likelihood rather than read off a log-log plot.

## Definition

A **power law** (or scaling law) is a relation $y = a\,x^{b}$ between two positive quantities, with **prefactor** $a > 0$ and **exponent** $b$ (any real number). In biology, an **allometric** relation writes a trait $Y$ as $Y = Y_0 M^{b}$ of body mass $M$; metabolic rate scales with $b \approx 3/4$, and many biological exponents are multiples of $1/4$ (quarter-power scaling).[^west] A **power-law distribution** is a probability density $p(x) = C\,x^{-\alpha}$ for $x \ge x_{\min}$, with exponent $\alpha > 1$ and a lower bound $x_{\min} > 0$ below which the law does not hold.[^clauset]

## Why it matters

- **Scaling across organisms and cells.** Allometric relations predict how metabolic rate and other traits change with body size,[^west] the habit of thought behind [[Order-of-Magnitude Estimation]] and [[Dimensional Analysis]].
- **Network hubs.** Many cellular networks (metabolic, protein-protein interaction, regulatory) have been reported with heavy-tailed, approximately power-law [[Degree Distribution|degree distributions]]: most nodes have few links, a few hubs have very many ([[Scale-Free Network]], [[Protein-Protein Interaction Network]]).[^barabasi]
- **Estimating an exponent is a statistics problem.** Least squares on a log-log plot is fine for a functional relation with multiplicative noise (allometry), but badly biased for a power-law *distribution*, and a straight-looking plot does not show that a power law fits at all.[^clauset] Distinguishing these two uses is the core skill of this note.
- **Log-log thinking.** Power laws are to log-log axes what [[Exponential Growth]] is to semi-log axes ([[Logarithm#Linearizing exponentials]]): the choice of axes that straightens a curve tells you which model to consider.

## Core (L2)

![[power-law-linear-vs-log-log.svg]]

### Recognizing a power law

Taking logarithms of $y = a x^b$ gives

$$\log y = \log a + b \log x,$$

a straight line on **log-log** axes with slope $b$ and intercept $\log a$ (figure, right). On linear axes the same curve is concave for $0 < b < 1$, straight for $b = 1$ and convex for $b > 1$ (figure, left).

> [!tip] In plain words
> Each time $x$ is multiplied by 10, its log (in base 10) climbs by 1, and the log of $y$ climbs by $b$. With $b = 2$, an $x$ 10 times larger always gives a $y$ 100 times larger, wherever the starting point.

| Plot that gives a straight line | Model | Slope |
|---|---|---|
| $y$ against $x$ | $y = a + bx$ | $b$ |
| $\ln y$ against $x$ (semi-log) | $y = a e^{bx}$ ([[Exponential Growth]]) | rate $b$ |
| $\log y$ against $\log x$ (log-log) | $y = a x^{b}$ | exponent $b$ |

**Scale invariance.** $y(cx) / y(x) = c^{b}$ for every $x$: doubling $x$ always multiplies $y$ by $2^{b}$. An exponential instead multiplies $y$ by a constant factor for each constant *increment* of $x$. This gives a quick test on a table: constant ratios per doubling of $x$ point to a power law, constant ratios per step of $x$ to an exponential (Exercise 3).

**The exponent from two points.** $b = \dfrac{\log(y_2 / y_1)}{\log(x_2 / x_1)}$: the number of decades of $y$ per decade of $x$, independent of the base of the logarithm.

### Fitting a functional power law

When $y$ is a measured function of $x$ with **multiplicative** noise (a similar percentage error at every size), fit the straight line $\log y_i = \log a + b \log x_i + \varepsilon_i$ by [[Linear Regression]]: the same log transform that turns exponential fits into lines ([[Exponential Growth#Fitting on a log scale]]), now applied to both axes. On the invented data of the Computational representation, 40 points spanning five decades of mass recover $b = 0.752$ for a true 0.75.

### Bio: allometric scaling of metabolic rate

Across organisms, whole-body metabolic rate $B$ scales with body mass as $B = B_0 M^{3/4}$ (Kleiber's law).[^west] Two consequences follow from the exponent alone:

- **Per-mass rate falls with size.** $B / M \propto M^{-1/4}$: an animal $10^4$ times heavier uses $10^{3}$ times more energy in total, but each gram of its tissue uses 10 times less (Exercise 2).
- **Sublinear means economies of scale.** $b < 1$ (sublinear) makes the trait grow more slowly than mass; $b = 1$ is **isometric**; $b > 1$ (superlinear) faster than mass.

West, Brown and Enquist proposed that quarter powers arise from resource transport through space-filling, fractal-like branching networks (vascular, respiratory, plant vascular, insect tracheal systems);[^west] see [[Mathematical Model]] for what it means for a model to predict an exponent.

### Bio: heavy-tailed degree distributions

In a network, the **degree** $k$ of a node is its number of links, and $P(k)$ the fraction of nodes with degree $k$ ([[Graph]], [[Degree Distribution]]). In a [[Random Graph]] with independent links, $P(k)$ is concentrated around the mean (Poisson); in many cellular networks it has instead been reported to follow $P(k) \propto k^{-\gamma}$, with degree exponents mostly between 2 and 3, which makes hubs common enough to dominate the network's structure.[^barabasi] Such networks are called **scale-free**, because a power law has no characteristic degree ([[Scale-Free Network]]).

## Advanced (L3)

### Estimating the exponent of a distribution

The tempting method, a histogram of degrees plotted on log-log axes and fitted by least squares, can give substantially inaccurate exponents and no indication of whether a power law fits.[^clauset] Sparse tail bins (counts of 0 or 1) distort the right of the plot, and the regression's error model is wrong for counts. On 5,000 samples with true $\alpha = 2.5$, a linear-bin histogram regression returns 1.88; the maximum-likelihood estimate returns $2.49 \pm 0.02$ (Computational representation).

Clauset, Shalizi and Newman's procedure:[^clauset]

1. **Maximum likelihood** for a given $x_{\min}$: $\hat\alpha = 1 + n \big/ \sum_{i} \ln(x_i / x_{\min})$ over the $n$ values $x_i \ge x_{\min}$, with standard error about $(\hat\alpha - 1)/\sqrt n$ (derivation below).
2. **Choose $x_{\min}$** by minimizing the Kolmogorov-Smirnov distance between the data above $x_{\min}$ and the fitted law. Most empirical data follow a power law only in their tail; including the body biases $\hat\alpha$ downward (Exercise 5).
3. **Test the fit** and **compare** with alternatives (for example a log-normal or a power law with an exponential cutoff), because a heavy tail is not automatically a power law. Applied to 24 data sets previously conjectured to be power laws, this procedure supported some and ruled out others.[^clauset]

To *display* a distribution, plot the complementary cumulative distribution $P(X \ge x) = (x / x_{\min})^{-(\alpha - 1)}$ on log-log axes: no binning, and slope $-(\alpha - 1)$, not $-\alpha$.

### Infinite moments and unstable averages

For $\alpha \le 2$ the mean of a power-law distribution is infinite, and for $\alpha \le 3$ the variance is (Mathematical representation). With degree exponents between 2 and 3,[^barabasi] the mean degree exists but the sample variance keeps growing with network size, because each larger sample contains a bigger hub. Report the median and the exponent, not the mean and standard deviation, for such data. On 5,000 samples with $\alpha = 2.5$ and $x_{\min} = 1$, the median is 1.59 and the largest value 123.

## Mathematical representation

- **Function**: $y = a x^{b}$, $a > 0$; $\log y = \log a + b \log x$; $y(cx) = c^{b} y(x)$; elasticity $\dfrac{d \ln y}{d \ln x} = b$ (a 1 % change in $x$ gives a $b$ % change in $y$).
- **Distribution** (continuous): $p(x) = \dfrac{\alpha - 1}{x_{\min}} \left( \dfrac{x}{x_{\min}} \right)^{-\alpha}$ for $x \ge x_{\min}$, normalized because $\int_{x_{\min}}^{\infty} x^{-\alpha} dx = x_{\min}^{1-\alpha}/(\alpha - 1)$ for $\alpha > 1$. Complementary CDF: $P(X \ge x) = (x/x_{\min})^{1 - \alpha}$. Median: $x_{\min}\, 2^{1/(\alpha - 1)}$.
- **Moments**: $E[X^{m}] = \dfrac{\alpha - 1}{\alpha - 1 - m}\, x_{\min}^{m}$ for $m < \alpha - 1$, infinite otherwise. Mean finite iff $\alpha > 2$; variance finite iff $\alpha > 3$.
- **Maximum likelihood**: $\ell(\alpha) = n \ln(\alpha - 1) - n \ln x_{\min} - \alpha \sum_i \ln(x_i / x_{\min})$; $\ell'(\alpha) = \dfrac{n}{\alpha - 1} - \sum_i \ln\dfrac{x_i}{x_{\min}} = 0$ gives $\hat\alpha$; $\ell''(\alpha) = -n/(\alpha - 1)^2$ gives the asymptotic standard error $(\hat\alpha - 1)/\sqrt{n}$.
- **Sampling** by inverse transform: if $U \sim \mathrm{Uniform}(0, 1)$, then $x_{\min}(1 - U)^{-1/(\alpha - 1)}$ follows the law, since $P(X \ge x) = (x / x_{\min})^{1-\alpha}$.

## Computational representation

```python
import math
import random
from statistics import linear_regression


def fit_power_law(x, y):
    """Least-squares line through (log10 x, log10 y). Returns prefactor a and exponent b."""
    b, log_a = linear_regression([math.log10(v) for v in x], [math.log10(v) for v in y])
    return 10 ** log_a, b


# 1. Allometry: invented masses (kg) and rates (W), multiplicative noise of about 15 %
rng = random.Random(1)
mass = [10 ** rng.uniform(-2, 3) for _ in range(40)]
rate = [3.4 * m ** 0.75 * math.exp(rng.gauss(0, 0.15)) for m in mass]
a, b = fit_power_law(mass, rate)
print(f"allometry fit: a = {a:.2f} W, b = {b:.3f}")


# 2. A power-law distribution: sample it, then estimate alpha two ways
def sample_power_law(alpha, x_min, n, rng):
    """Inverse-transform sampling of p(x) = (alpha - 1) / x_min * (x / x_min)^(-alpha), x >= x_min."""
    return [x_min * (1 - rng.random()) ** (-1 / (alpha - 1)) for _ in range(n)]


def alpha_mle(xs, x_min):
    tail = [x for x in xs if x >= x_min]
    alpha = 1 + len(tail) / sum(math.log(x / x_min) for x in tail)
    return alpha, (alpha - 1) / math.sqrt(len(tail))          # estimate and standard error


def alpha_from_histogram(xs, x_min, width=1.0):
    """The common shortcut: regress log counts of a linear-bin histogram on log bin centres."""
    counts = {}
    for x in xs:
        if x >= x_min:
            k = int((x - x_min) // width)
            counts[k] = counts.get(k, 0) + 1
    centres = [x_min + (k + 0.5) * width for k in counts]
    slope, _ = linear_regression([math.log10(c) for c in centres], [math.log10(v) for v in counts.values()])
    return -slope


xs = sample_power_law(2.5, 1.0, 5000, rng)
alpha, se = alpha_mle(xs, 1.0)
print(f"true alpha 2.5: MLE {alpha:.3f} +/- {se:.3f}, histogram regression {alpha_from_histogram(xs, 1.0):.3f}")
print(f"largest of 5000 values: {max(xs):.0f}, median: {sorted(xs)[2500]:.2f}")
```

```text
allometry fit: a = 3.37 W, b = 0.752
true alpha 2.5: MLE 2.490 +/- 0.021, histogram regression 1.878
largest of 5000 values: 123, median: 1.59
```

The log-log regression is right for the allometric *relation* and wrong for the *distribution*: the difference is the noise model, multiplicative scatter around a curve in the first case, counts of rare events in the second. Degree sequences come from network files (edge lists) by counting each node's neighbours ([[Graph Representation]]).

## Worked example

> [!example] What a 3/4 exponent predicts (illustrative prefactor, invented)
> Take $B = 3.4\ \text{W} \times (M / 1\ \text{kg})^{3/4}$ and compare a 20 g mouse-sized animal with a 70 kg human-sized one.
> 1. **Total rates**: $3.4 \times 0.02^{0.75} = 0.181$ W and $3.4 \times 70^{0.75} = 82.3$ W.
> 2. **Per kilogram**: $0.181 / 0.02 = 9.04$ W/kg and $82.3 / 70 = 1.18$ W/kg.
> 3. **Check with the exponent alone**: the mass ratio is $3500$, so the per-mass ratio is $3500^{1/4} = 7.69 = 9.04 / 1.18$. The prefactor cancels: ratios depend only on $b$, which is why exponents, not prefactors, carry the biology of scaling.
> 4. **Reading it back**: on log-log axes the two points are $\log_{10} 3500 = 3.54$ decades apart in mass and $0.75 \times 3.54 = 2.66$ decades apart in rate, a slope of 0.75.

## Common misconceptions

> [!warning] "A straight line on a log-log plot proves a power law"
> Log-log axes compress everything; a log-normal or a truncated distribution can look straight over two decades. Least squares on such a plot gives no test of fit, and careful tests rejected the power law for several data sets in which it had been claimed.[^clauset] A power law is a hypothesis to test against alternatives ([[Model Selection]]).

> [!warning] "Regress the log histogram to get the exponent"
> This is biased and its standard errors are meaningless.[^clauset] On simulated data with $\alpha = 2.5$ it returned 1.88; maximum likelihood returned 2.49. Use the MLE with a justified $x_{\min}$.

> [!warning] "Power law and exponential are the same kind of curve"
> $x^{b}$ has a fixed exponent and a varying base; $b^{x}$ the reverse. An exponential is straight on semi-log axes, a power law on log-log axes. As tails, power laws decay far more slowly than exponentials, which is what makes hubs and extreme values common.

## Exercises

> [!question] Exercise 1 (L2)
> Two invented measurements of a trait: $y = 5$ at $x = 2$ and $y = 158$ at $x = 200$. Assuming a power law, find $b$ and $a$, and predict $y$ at $x = 20$.

> [!success]- Solution
> $b = \log_{10}(158/5) / \log_{10}(200/2) = 1.50 / 2 = 0.75$. $a = 5 / 2^{0.75} = 2.97$. At $x = 20$: $2.97 \times 20^{0.75} = 28.1$; equivalently $5 \times 10^{0.75} = 28.1$, one decade of $x$ after the first point.

> [!question] Exercise 2 (L2)
> With $B \propto M^{3/4}$, how do total and per-gram metabolic rates compare between two species whose masses differ by a factor $10^4$? What exponent would make the per-gram rate size-independent?

> [!success]- Solution
> Total: $(10^4)^{3/4} = 10^3$. Per gram: $(10^4)^{-1/4} = 10^{-1}$, ten times lower in the larger species. A size-independent per-gram rate needs $B \propto M^{1}$, isometric scaling.

> [!question] Exercise 3 (L2)
> Invented data: $x$ = 1, 2, 4, 8, 16 and $y$ = 3.0, 4.2, 6.0, 8.5, 12.0. Is this better described by an exponential or by a power law? Estimate the parameter.

> [!success]- Solution
> The ratios between consecutive values are 1.40, 1.43, 1.42, 1.41: constant per **doubling** of $x$, although the increments of $x$ grow (1, 2, 4, 8). An exponential would need constant ratios per constant increment; here the ratio per unit of $x$ falls from 1.40 to $1.41^{1/8} \approx 1.04$. Power law with $2^{b} \approx 1.414$, $b \approx 0.5$; `fit_power_law` gives $b = 0.502$.

> [!question] Exercise 4 (L3)
> Derive the maximum-likelihood estimator of $\alpha$ for a continuous power law with known $x_{\min}$, and show that the complementary CDF has slope $-(\alpha - 1)$ on log-log axes.

> [!success]- Solution
> $\ln p(x_i) = \ln(\alpha - 1) - \ln x_{\min} - \alpha \ln(x_i / x_{\min})$. Summing over the $n$ values, $\ell(\alpha) = n\ln(\alpha - 1) - n \ln x_{\min} - \alpha S$ with $S = \sum_i \ln(x_i / x_{\min})$. Setting $\ell'(\alpha) = n/(\alpha - 1) - S = 0$ gives $\hat\alpha = 1 + n/S$; $\ell'' < 0$, so it is a maximum. CCDF: $\int_x^\infty p(u)\,du = (x/x_{\min})^{1-\alpha}$, so $\log P(X \ge x) = (1 - \alpha)\log x + \text{const}$.

> [!question] Exercise 5 (L3, Python)
> Invented data: 1,000 values from a power law with $\alpha = 2.5$ above $x_{\min} = 10$, mixed with 3,000 values uniform on $[1, 10]$ (a non-power-law body). Estimate $\alpha$ with $x_{\min} = 1$, then choose $x_{\min}$ by minimizing the Kolmogorov-Smirnov distance, using the functions of the Computational representation.

> [!success]- Solution
> ```python
> rng = random.Random(3)
> data = sample_power_law(2.5, 10.0, 1000, rng) + [rng.uniform(1, 10) for _ in range(3000)]
>
> def ks_distance(xs, x_min, alpha):
>     """Largest gap between the empirical CDF of the tail and the fitted power-law CDF."""
>     tail = sorted(x for x in xs if x >= x_min)
>     n = len(tail)
>     return max(abs((i + 1) / n - (1 - (x / x_min) ** (1 - alpha))) for i, x in enumerate(tail))
>
> def choose_x_min(xs, candidates):
>     best = None
>     for x_min in candidates:
>         alpha, _ = alpha_mle(xs, x_min)
>         d = ks_distance(xs, x_min, alpha)
>         if best is None or d < best[0]:
>             best = (d, x_min, alpha)
>     return best
>
> print("x_min = 1:", round(alpha_mle(data, 1.0)[0], 3), " x_min = 10:", round(alpha_mle(data, 10.0)[0], 3))
> d, x_min, alpha = choose_x_min(data, [1, 2, 4, 6, 8, 10, 12, 15, 20, 30])
> print(f"KS choice: x_min = {x_min}, alpha = {alpha:.3f}, D = {d:.3f}")
> # x_min = 1: 1.523  x_min = 10: 2.52
> # KS choice: x_min = 10, alpha = 2.520, D = 0.012
> ```
> Including the body makes the data look far heavier-tailed ($\hat\alpha = 1.52$). The KS criterion finds the cutoff where the tail starts and recovers $\alpha \approx 2.5$. With real data the candidates are the observed values, and a goodness-of-fit test must follow.[^clauset]

> [!question] Exercise 6 (L3)
> A protein interaction network has a degree distribution with $\gamma = 2.5$ above $k_{\min} = 1$ (treat it as continuous). Compute the mean degree. Is the variance finite? What happens to the sample variance of degrees as more proteins are added to the map, and what summary would you report?

> [!success]- Solution
> Mean $= k_{\min}(\gamma - 1)/(\gamma - 2) = 1.5/0.5 = 3$. The second moment needs $2 < \gamma - 1$, i.e. $\gamma > 3$: here it is infinite. Larger maps include larger hubs, so the sample variance keeps growing instead of converging. Report the exponent with its uncertainty, the median and the largest degrees, not mean ± SD.

## Mastery checklist

- [ ] 1 Recognized: I can write $y = a x^b$ and $p(x) \propto x^{-\alpha}$, and say which axes make each model straight.
- [ ] 2 Understood: I can explain scale invariance, read an exponent from a log-log plot, and state what a 3/4 allometric exponent implies per unit mass.
- [ ] 3 Practiced: I can fit allometric relations by log-log regression and estimate a distribution exponent by maximum likelihood in Python.
- [ ] 4 Applied: I estimated a degree exponent of a real biological network with a justified $x_{\min}$ and compared it with an alternative distribution.
- [ ] 5 Explained: I can teach why log-log regression is right for allometry and wrong for distributions, and why infinite moments make averages of heavy-tailed data unstable.

## References

[^west]: [[West 1997 - A General Model for the Origin of Allometric Scaling Laws in Biology]], *Science* 276:122-126 (quarter-power allometric scaling, the 3/4 power law for metabolic rate, and the branching-network model).
[^clauset]: [[Clauset 2009 - Power-Law Distributions in Empirical Data]], *SIAM Review* 51(4):661-703 (definition with $x_{\min}$, maximum-likelihood estimation, Kolmogorov-Smirnov choice of $x_{\min}$, failure of least-squares fitting, mixed results on 24 data sets).
[^barabasi]: [[Barabási 2004 - Network Biology]], *Nature Reviews Genetics* 5:101-113 (degree distributions of cellular networks, Poisson versus scale-free networks, hubs).
