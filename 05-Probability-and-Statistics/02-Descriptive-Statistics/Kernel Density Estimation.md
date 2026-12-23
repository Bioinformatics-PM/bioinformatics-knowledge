---
aliases:
  - KDE
  - Kernel Density Estimate
  - Parzen Window
  - Density Plot
  - Violin Plot
  - Estimation par noyau
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Histogram]]"
  - "[[Probability Density Function]]"
  - "[[Normal Distribution]]"
  - "[[Measure of Dispersion]]"
related:
  - "[[Empirical Cumulative Distribution Function]]"
  - "[[Box Plot]]"
  - "[[Bias-Variance Tradeoff]]"
  - "[[Cross-Validation]]"
  - "[[Mixture Model]]"
  - "[[Data Transformation]]"
  - "[[Single-Cell RNA Sequencing]]"
  - "[[Kernel Method]]"
projects: []
sources:
  - "[[Density Estimation for Statistics and Data Analysis (Silverman)]]"
  - "[[Hintze 1998 - Violin Plots - A Box Plot-Density Trace Synergism]]"
---

# Kernel Density Estimation

> [!abstract]
> Kernel density estimation turns a sample into a smooth curve by placing a small bump (the kernel) on every observation and adding them up; the width of the bumps, the bandwidth, decides whether the curve shows noise, real modes, or a featureless blur.

## Definition

Given observations $x_1, \dots, x_n$, a **kernel density estimate** with kernel $K$ and bandwidth $h > 0$ is[^silverman]

$$\hat f_h(x) = \frac{1}{n h} \sum_{i=1}^{n} K\!\left(\frac{x - x_i}{h}\right),$$

where $K$ is a symmetric probability density, most often the standard normal density. $\hat f_h$ is itself a probability density: an average of $n$ bumps of area $1/n$, each centred on an observation and of width proportional to $h$.

> [!tip] In plain words
> To get the height at $x$, each observation adds a little, depending on how close it is: the most when it sits at $x$, almost nothing when it is many bandwidths away. The curve is therefore high where observations crowd together.

## Why it matters

- **Violin plots.** A violin plot draws a density estimate mirrored on both sides of an axis, with box-plot summaries inside, to compare the shape of distributions across groups.[^hintze] In [[Single-Cell RNA Sequencing]] analyses, violins of a marker gene across cell clusters show where the gene is expressed, and every one of them is a KDE with a bandwidth someone chose.
- **Density plots** of GC content, read length, insert size or log expression overlay several samples more readably than histograms, with no bin edges to choose ([[Histogram]]).
- **Modes as hypotheses.** Two bumps in a smoothed expression distribution suggest two cell states, two fragment populations or contamination; a [[Mixture Model]] then estimates them. The bandwidth can create or erase such bumps, so it must be chosen consciously.[^silverman]

## Core (L2)

![[kde-bandwidth-and-violin.svg]]

**From bins to bumps.** A histogram counts points in fixed bins, so its picture depends on the bin width and on where the edges fall. A KDE removes the edges: each point contributes a smooth bump centred on itself, and the estimate at $x$ is large where many points lie within a few bandwidths of $x$. The result integrates to 1 and can be overlaid on a density-scale histogram.

**The bandwidth is the decision.** Panel A shows one invented sample of 300 cells (200 with low, 100 with high expression of a marker) smoothed three ways:

- $h = 0.1$, **undersmoothed**: a wiggle for every cluster of points; with $h = 0.03$ the code below finds 31 "modes".
- $h = 0.45$ (Silverman's rule), two modes: the two populations.
- $h = 1.5$, **oversmoothed**: one broad hump; the high-expression population has disappeared.

The kernel shape matters much less than $h$.[^silverman]

**Rules of thumb.** If the data were normal with standard deviation $\sigma$, the best Gaussian-kernel bandwidth would be $h = 1.06\,\sigma\, n^{-1/5}$ (derived in Advanced). Silverman lowered the factor to 0.9 and replaced $\sigma$ by the smaller of the standard deviation and $\mathrm{IQR}/1.34$, so as not to oversmooth skewed or bimodal data:[^silverman]

$$h = 0.9\, \min\!\Big(s,\ \frac{\mathrm{IQR}}{1.34}\Big)\, n^{-1/5}.$$

> [!tip] In plain words
> Measure the spread of the data in two ways, keep the smaller, and shrink it slowly as $n$ grows. With a spread of 10 and 100 observations, $h$ is about 3.6; halving it takes 32 times more data.

The 1.34 converts an interquartile range into a standard deviation for normal data ($\mathrm{IQR} = 1.349\,\sigma$, [[Normal Distribution]]). Both rules assume roughly unimodal data: with strongly multimodal data they oversmooth, so always look at a smaller $h$ too.

**Bio: violins of single-cell expression (panel B).** In an invented cluster where 40 % of cells have zero counts, the values after $\log(1 + x)$ ([[Data Transformation]]) are a spike at 0 plus a bump near 2. The Gaussian KDE has no idea that expression cannot be negative: it spreads each exact zero into a bump that extends below 0, so about 20 % of the estimated density lies on impossible values (code below). It also turns "40 % exact zeros" into a fat foot that is easy to misread as low expression. Read violins of sparse data with the fraction of zero cells next to them, or show the points themselves.

## Advanced (L3)

**Bias and variance.** At a point $x$, for small $h$ and large $n h$,[^silverman]

$$\mathbb E[\hat f_h(x)] - f(x) \approx \frac{h^2}{2}\, \mu_2(K)\, f''(x), \qquad \operatorname{Var}[\hat f_h(x)] \approx \frac{f(x)\, R(K)}{n h},$$

with $\mu_2(K) = \int u^2 K(u)\, du$ and $R(K) = \int K(u)^2\, du$. Smoothing flattens peaks and fills valleys (bias where $f''$ is large), while a narrow kernel averages few points (variance). Integrating squared bias plus variance gives the asymptotic mean integrated squared error

$$\mathrm{AMISE}(h) = \frac{h^4}{4}\, \mu_2(K)^2\, R(f'') + \frac{R(K)}{n h},$$

minimized at $h^* = \big[R(K) / (\mu_2(K)^2 R(f'')\, n)\big]^{1/5} \propto n^{-1/5}$, where the error decreases as $n^{-4/5}$. The same trade-off for a histogram ([[Histogram#A histogram is a density estimator]]) has bias proportional to $h$ and gives only $n^{-2/3}$: smooth kernels use the data more efficiently. This is the [[Bias-Variance Tradeoff]] in its simplest form.

> [!tip] In plain words
> The first expression is the error that remains on average, the second the wobble from one sample to the next. $f''$ measures how sharply the density bends at $x$. Doubling $h$ multiplies the first by 4 and halves the second.
>
> The total error is the sum of two costs. The first grows quickly with the bandwidth $h$ (too much smoothing), the second falls with it (too much noise). Drawn against $h$, the sum makes a valley, and the best bandwidth is at the bottom.

**Where 1.06 comes from.** For a normal $f$ with standard deviation $\sigma$, $R(f'') = 3/(8\sqrt\pi\,\sigma^5)$; for the Gaussian kernel, $\mu_2 = 1$ and $R(K) = 1/(2\sqrt\pi)$. Then $h^* = (4/3)^{1/5}\sigma n^{-1/5} = 1.059\,\sigma n^{-1/5}$. The rule is optimal only when the data are normal, which is exactly when a density estimate is least needed.

**Choosing $h$ from the data.** Cross-validation picks the $h$ that best predicts left-out points, by least squares or by likelihood ([[Cross-Validation]]).[^silverman] It adapts to multimodal data but can be unstable with ties or rounded values, which are common in counts.

**Boundaries.** For data bounded below (counts, lengths, concentrations), a fixed kernel puts mass outside the support and underestimates the density at the boundary. Two remedies: estimate on a transformed scale (log of positive values) and transform back, or **reflect**: $\hat f^{\text{refl}}(x) = \hat f_h(x) + \hat f_h(-x)$ for $x \ge 0$, which keeps the area at 1 and doubles the estimate at the boundary (Exercise 4). Neither fixes a point mass: exact zeros are a separate population to report as a fraction, not a density.

**A KDE is a smoothed resampling.** $\hat f_h$ is the density of $X^* + hZ$ where $X^*$ is drawn from the [[Empirical Cumulative Distribution Function|ECDF]] and $Z$ from $K$, independently: a KDE is the ECDF convolved with the scaled kernel. On a grid of $g$ points, this convolution is computed with the [[Fast Fourier Transform]] in $O(g \log g)$ after binning, instead of $O(n g)$ by direct sums.

**More dimensions.** Product kernels extend the estimator to $d$ dimensions, for example the density of cells in a two-dimensional embedding, but the data needed for a given accuracy grow very fast with $d$ ([[Curse of Dimensionality]]): KDE is a tool for one or two dimensions.[^silverman]

## Mathematical representation

- Estimator: $\hat f_h(x) = \frac{1}{n} \sum_{i=1}^n K_h(x - x_i)$, $K_h(u) = \frac{1}{h} K(u/h)$; conditions $K \ge 0$, $\int K = 1$, $\int u K(u)\, du = 0$.
- Gaussian kernel: $K(u) = \frac{1}{\sqrt{2\pi}} e^{-u^2/2}$, $\mu_2(K) = 1$, $R(K) = \frac{1}{2\sqrt\pi}$.
- Moments: $\int \hat f_h = 1$; mean of $\hat f_h$ = $\bar x$; variance of $\hat f_h$ = $\frac{1}{n}\sum_i (x_i - \bar x)^2 + h^2 \mu_2(K)$.
- AMISE and $h^* \propto n^{-1/5}$ as above; normal reference $h = 1.06\,\sigma n^{-1/5}$; Silverman's rule $h = 0.9 \min(s, \mathrm{IQR}/1.34)\, n^{-1/5}$.[^silverman]
- Reflection at 0: $\hat f^{\text{refl}}(x) = \big(\hat f_h(x) + \hat f_h(-x)\big)\,\mathbf 1[x \ge 0]$.

## Computational representation

By hand with the standard library, then with SciPy:

```python
import math
import random
import statistics


def gaussian(u):
    return math.exp(-0.5 * u * u) / math.sqrt(2 * math.pi)


def kde(data, h):
    """Return the Gaussian kernel density estimate x -> f_hat_h(x)."""
    n = len(data)
    return lambda x: sum(gaussian((x - xi) / h) for xi in data) / (n * h)


def silverman_bandwidth(data):
    """Silverman's rule of thumb: 0.9 * min(sd, IQR / 1.34) * n^(-1/5)."""
    q1, _, q3 = statistics.quantiles(data, n=4)
    a = min(statistics.stdev(data), (q3 - q1) / 1.34)
    return 0.9 * a * len(data) ** (-1 / 5)


def count_modes(f, lo, hi, steps=600):
    ys = [f(lo + (hi - lo) * k / steps) for k in range(steps + 1)]
    return sum(ys[k - 1] < ys[k] > ys[k + 1] for k in range(1, steps))


# Invented log2 expression of a marker in 300 cells: 200 low (~1.0), 100 high (~4.0).
random.seed(3)
cells = [random.gauss(1.0, 0.5) for _ in range(200)] + [random.gauss(4.0, 0.7) for _ in range(100)]
h_silv = silverman_bandwidth(cells)
h_norm = 1.06 * statistics.stdev(cells) * len(cells) ** (-1 / 5)
print(f"sd = {statistics.stdev(cells):.3f}, Silverman h = {h_silv:.3f}, normal-reference h = {h_norm:.3f}")
for h in (0.03, h_silv, h_norm, 1.5):
    f = kde(cells, h)
    area = sum(f(-6 + 0.01 * k) for k in range(1700)) * 0.01   # Riemann sum on [-6, 11]
    print(f"h = {h:.3f}: modes = {count_modes(f, -2, 7):2d}, area = {area:.4f}")
```

```text
sd = 1.555, Silverman h = 0.447, normal-reference h = 0.527
h = 0.030: modes = 31, area = 1.0000
h = 0.447: modes =  2, area = 1.0000
h = 0.527: modes =  2, area = 1.0000
h = 1.500: modes =  1, area = 1.0000
```

Each evaluation costs $O(n)$, so a curve on $g$ points costs $O(n g)$. Library defaults deserve a check, because names differ from the literature:

```python
import random
import statistics
import numpy as np
from scipy.stats import gaussian_kde

random.seed(3)
cells = [random.gauss(1.0, 0.5) for _ in range(200)] + [random.gauss(4.0, 0.7) for _ in range(100)]
sd = statistics.stdev(cells)
for method in ("scott", "silverman"):
    k = gaussian_kde(cells, bw_method=method)
    print(f"scipy {method:9s}: h = {k.factor * sd:.3f}  (factor {k.factor:.4f})")
print("n^(-1/5) =", round(300 ** (-1 / 5), 4), " (3n/4)^(-1/5) =", round((3 * 300 / 4) ** (-1 / 5), 4))
```

```text
scipy scott    : h = 0.497  (factor 0.3196)
scipy silverman: h = 0.527  (factor 0.3385)
n^(-1/5) = 0.3196  (3n/4)^(-1/5) = 0.3385
```

In one dimension SciPy's bandwidth is a factor times the standard deviation. Its `"silverman"` option reproduces the normal-reference value $1.06\,s\,n^{-1/5}$ (0.527), not the 0.9 rule with the IQR (0.447): report the bandwidth value, not only the method name.

## Worked example

> [!example] A KDE value by hand, then the boundary problem
> 1. **By hand.** Data 1, 2, 4, Gaussian kernel, $h = 1$, at $x = 2$: the scaled distances are $1, 0, -2$, with $\varphi(1) = 0.2420$, $\varphi(0) = 0.3989$, $\varphi(2) = 0.0540$. So $\hat f(2) = (0.2420 + 0.3989 + 0.0540)/3 = 0.2316$. The point at 4, two bandwidths away, contributes little.
> 2. **Boundary (panel B, cluster 1).** 250 invented cells: 100 with zero counts, 150 with $\log(1 + x)$ expression around 2.0.
> ```python
> import math
> import random
> import statistics
>
>
> def gaussian(u):
>     return math.exp(-0.5 * u * u) / math.sqrt(2 * math.pi)
>
>
> def kde(data, h):
>     n = len(data)
>     return lambda x: sum(gaussian((x - xi) / h) for xi in data) / (n * h)
>
>
> def kde_reflected(data, h):
>     """Reflection at 0 for data that cannot be negative: f(x) + f(-x) for x >= 0."""
>     f = kde(data, h)
>     return lambda x: f(x) + f(-x) if x >= 0 else 0.0
>
>
> def silverman_bandwidth(data):
>     q1, _, q3 = statistics.quantiles(data, n=4)
>     a = min(statistics.stdev(data), (q3 - q1) / 1.34)
>     return 0.9 * a * len(data) ** (-1 / 5)
>
>
> # Invented cluster of 250 cells: 100 with zero counts, 150 with log1p expression ~ N(2.0, 0.6).
> random.seed(4)
> expr = [0.0] * 100 + [max(0.05, random.gauss(2.0, 0.6)) for _ in range(150)]
> h = silverman_bandwidth(expr)
> f, g = kde(expr, h), kde_reflected(expr, h)
> dx = 0.005
> below_f = sum(f(-5 + dx * k) for k in range(1000)) * dx         # mass on [-5, 0)
> below_g = sum(g(-5 + dx * k) for k in range(1000)) * dx
> print(f"h = {h:.3f}; mass below 0: plain KDE = {below_f:.3f}, reflected = {below_g:.3f}")
> print(f"density at 0: plain = {f(0):.3f}, reflected = {g(0):.3f}")
> print(f"area of reflected estimate on [0, 6]: {sum(g(dx * k) for k in range(1200)) * dx:.3f}")
> ```
> ```text
> h = 0.332; mass below 0: plain KDE = 0.199, reflected = 0.000
> density at 0: plain = 0.483, reflected = 0.966
> area of reflected estimate on [0, 6]: 1.002
> ```
> 3. **Reading.** Nearly half of the zeros' mass (0.199 of the 0.4 they carry) lands on negative values. Reflection folds it back, keeping the area at 1, but the result is still a tall smooth peak at 0 standing for an exact point mass: the honest summary is "40 % zeros, and among the expressing cells a distribution centred near 2".

## Common misconceptions

> [!warning] "A smooth curve is more faithful than a histogram"
> A KDE is a histogram with soft bins: it has the same bandwidth decision, hidden behind a default. A smaller $h$ can show modes a default hides, and a larger one can erase a real population (panel A). Try several bandwidths before interpreting a bump.

> [!warning] "The violin's width shows how many cells there are"
> The width is a density, usually rescaled per violin by plotting software. A cluster of 20 cells and one of 20,000 can have violins of the same size, and the tails of a small group are extrapolated by the kernel. Show the group size, or the points, next to the violin.

> [!warning] "Silverman's rule is what the software calls 'silverman'"
> SciPy's `"silverman"` option gives $1.06\,s\,n^{-1/5}$, not $0.9 \min(s, \mathrm{IQR}/1.34)\, n^{-1/5}$ (Computational representation). Names of bandwidth rules vary between packages; the number is what matters.

> [!warning] "Density below zero means the gene can be negative"
> Negative values in a violin of counts are an artifact of a kernel that ignores the support. They come from exact zeros and from the bandwidth, not from the data (Worked example).

## Exercises

> [!question] Exercise 1 (L2)
> With a Gaussian kernel and $h = 1$, compute $\hat f(2)$ for the data 1, 2, 4. Then explain what happens to $\hat f(2)$ when $h \to 0$ and when $h \to \infty$.

> [!success]- Solution
> $\hat f(2) = 0.2316$ (Worked example). As $h \to 0$, $\hat f(2)$ grows without bound because a data point sits exactly at 2 (the estimate becomes a set of spikes); at an $x$ with no data point it tends to 0. As $h \to \infty$, every bump flattens and $\hat f(x) \to 0$ everywhere: the estimate tends to a uniform blur.

> [!question] Exercise 2 (L2)
> A sample of $n = 100$ log expression values has standard deviation 1.2 and interquartile range 1.0. Compute Silverman's bandwidth. Why does the rule use the minimum of the two scales?

> [!success]- Solution
> $\mathrm{IQR}/1.34 = 0.746 < 1.2$, so $A = 0.746$ and $h = 0.9 \times 0.746 \times 100^{-1/5} = 0.267$. A standard deviation inflated by a second mode or by outliers would give too large a bandwidth and blur the structure; the IQR is robust ([[Measure of Dispersion]]). Taking the smaller scale protects against oversmoothing.

> [!question] Exercise 3 (L3)
> Show that a Gaussian KDE has mean $\bar x$ and variance $\frac{1}{n}\sum_i (x_i - \bar x)^2 + h^2$. What does this say about the spread of a violin compared with the spread of the data?

> [!success]- Solution
> $\hat f_h$ is the density of $Y = X^* + hZ$ with $X^*$ uniform on the observations and $Z \sim N(0, 1)$ independent. Then $E[Y] = E[X^*] = \bar x$ and $\operatorname{Var}(Y) = \operatorname{Var}(X^*) + h^2 \operatorname{Var}(Z) = \frac{1}{n} \sum_i (x_i - \bar x)^2 + h^2$. A KDE is always wider than the data, by $h^2$ in variance: violins extend beyond the minimum and maximum, by about $2h$ to $3h$ at the visible tips.

> [!question] Exercise 4 (L3, Python)
> Prove that the reflected estimate $\big(\hat f_h(x) + \hat f_h(-x)\big)\mathbf 1[x \ge 0]$ integrates to 1, and check it numerically with `kde_reflected` from the Worked example.

> [!success]- Solution
> $\int_0^\infty \hat f_h(x)\, dx + \int_0^\infty \hat f_h(-x)\, dx = \int_0^\infty \hat f_h + \int_{-\infty}^0 \hat f_h = \int_{\mathbb R} \hat f_h = 1$ (substitute $u = -x$ in the second integral). Numerically, the Riemann sum on $[0, 6]$ printed `1.002`, equal to 1 up to the discretization of the sum, while the plain KDE had 0.199 of its mass below 0.

> [!question] Exercise 5 (L3)
> Starting from $\mathrm{AMISE}(h) = \frac{h^4}{4}\mu_2^2 R(f'') + \frac{R(K)}{nh}$, derive $h^*$ and the normal-reference constant 1.06. By what factor must $n$ grow to halve the optimal bandwidth?

> [!success]- Solution
> Setting the derivative to zero: $h^3 \mu_2^2 R(f'') = R(K)/(n h^2)$, so $h^{*5} = R(K)/(\mu_2^2 R(f'') n)$. With the Gaussian kernel and normal $f$: $h^{*5} = \frac{1/(2\sqrt\pi)}{3n/(8\sqrt\pi\sigma^5)} = \frac{4\sigma^5}{3n}$, so $h^* = (4/3)^{1/5}\sigma n^{-1/5} = 1.0592\,\sigma n^{-1/5}$. Halving $h^*$ requires $n$ multiplied by $2^5 = 32$: bandwidths shrink slowly, and fine structure needs much more data.

## Mastery checklist

- [ ] 1 Recognized: I can describe a KDE as a sum of bumps, one per observation, and name the bandwidth as its key parameter.
- [ ] 2 Understood: I can explain under- and oversmoothing, the rules of thumb and their assumptions, and what a violin plot shows and hides.
- [ ] 3 Practiced: I can implement a Gaussian KDE, Silverman's rule and reflection, and check a library's bandwidth.
- [ ] 4 Applied: I made violin or density plots of real expression data, reported the bandwidth and the fraction of zeros, and checked that the modes survive a change of $h$.
- [ ] 5 Explained: I can derive the bias, variance and $n^{-1/5}$ bandwidth, compare KDE with histograms, and explain boundary effects and the curse of dimensionality.

## References

[^silverman]: [[Density Estimation for Statistics and Data Analysis (Silverman)]], ch. 3 "The Kernel Method for Univariate Data" (definition, bias and variance, bandwidth choice and the rule of thumb, kernel choice); ch. 4 for multivariate data.
[^hintze]: [[Hintze 1998 - Violin Plots - A Box Plot-Density Trace Synergism]], *The American Statistician* 52(2):181-184.
