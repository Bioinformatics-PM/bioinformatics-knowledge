---
aliases:
  - QQ Plot
  - Quantile-Quantile Plot
  - Normal Probability Plot
  - GWAS Q-Q Plot
  - Diagramme quantile-quantile
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Quantile]]"
  - "[[Empirical Cumulative Distribution Function]]"
  - "[[Normal Distribution]]"
  - "[[Uniform Distribution]]"
  - "[[P-Value]]"
related:
  - "[[Cumulative Distribution Function]]"
  - "[[Genome-Wide Association Study]]"
  - "[[Population Stratification]]"
  - "[[Multiple Testing Correction]]"
  - "[[Regression Diagnostics]]"
  - "[[Chi-Square Distribution]]"
  - "[[Data Transformation]]"
  - "[[Kolmogorov-Smirnov Test]]"
projects: []
sources:
  - "[[Wilk 1968 - Probability Plotting Methods for the Analysis of Data]]"
  - "[[Devlin 1999 - Genomic Control for Association Studies]]"
  - "[[Bulik-Sullivan 2015 - LD Score Regression Distinguishes Confounding from Polygenicity in Genome-Wide Association Studies]]"
  - "[[Price 2006 - Principal Components Analysis Corrects for Stratification in Genome-Wide Association Studies]]"
  - "[[Visscher 2017 - 10 Years of GWAS Discovery]]"
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[Python Documentation]]"
---

# Q-Q Plot

> [!abstract]
> A Q-Q plot puts the sorted data against the values they would have if they followed a reference distribution (or another sample): points on a straight line mean "same shape", and the way they leave the line says how the distributions differ, which is why a GWAS Q-Q plot of p-values exposes inflated statistics at a glance.

## Definition

A **quantile-quantile (Q-Q) plot** plots the quantiles of one distribution against the corresponding quantiles of another.[^wilk] Against a theoretical distribution with quantile function $Q$, the $i$-th smallest of $n$ observations, $x_{(i)}$, is plotted against $Q(p_i)$, where $p_i$ is a **plotting position** such as $(i - 0.5)/n$. If the data come from the reference distribution the points follow the line $y = x$; if they come from it up to location and scale, they follow a straight line.[^wilk] A two-sample Q-Q plot pairs the quantiles of two samples at the same probabilities.

## Why it matters

- **Checking a model's assumptions.** Normal-theory tests and linear models assume roughly normal errors; a normal Q-Q plot of log expression values or of residuals is the standard check ([[Normal Distribution]], [[Regression Diagnostics]]).
- **The GWAS Q-Q plot.** A [[Genome-Wide Association Study]] tests hundreds of thousands of markers or more;[^price] plotting $-\log_{10}$ of the sorted p-values against their expected values under the null shows at once whether the tests are well calibrated, inflated, or carrying real signal. Population stratification inflates statistics genome-wide and creates spurious associations,[^price] and the inflation factor $\lambda$ read from the same statistics is reported with every study.[^devlin]
- **Comparing two samples.** A two-sample Q-Q plot of the expression distributions of two libraries shows whether they differ by a shift, a scale or a shape, which is what [[Quantile#Quantile normalization|quantile normalization]] forces to be identical.

## Core (L2)

![[qq-plot-shapes-and-gwas.svg]]

**Construction.** Sort the data, give the $i$-th value the probability $p_i = (i - 0.5)/n$, compute the reference quantiles $q_i = Q(p_i)$, and plot $(q_i, x_{(i)})$ with a reference line. For a normal reference, $Q = \Phi^{-1}$, the standard normal quantile function ([[Cumulative Distribution Function#The quantile function]]).

**Why a straight line, whatever the mean and SD.** If $X = \mu + \sigma Z$ with $Z$ standard normal, every quantile transforms the same way: $Q_X(p) = \mu + \sigma\,\Phi^{-1}(p)$. Normal data therefore fall on a line with intercept $\mu$ and slope $\sigma$; there is no need to know or estimate them first. Only **curvature** is evidence against the shape.

**Reading departures (panel A).**

| Pattern | Meaning | Typical biological case |
|---|---|---|
| Straight line | Same shape as the reference | Log expression of a gene across replicate samples |
| S shape: low end below, high end above the line | Heavier tails than normal | Log fold changes across genes (most near 0, a few large) |
| Convex curve: both ends above the line | Right skew | Raw counts or intensities before a log ([[Data Transformation]]) |
| Isolated end points | Outliers | One failed sample ([[Outlier]]) |
| Horizontal steps | Discrete or rounded values, ties | Small counts, Phred scores |

**Two samples.** Plot the $p$-quantile of sample 1 against the $p$-quantile of sample 2 for a grid of $p$ (interpolating when sizes differ). The line $y = x$ means equal distributions; $y = a + x$, a shift; on log expression, a slope of 1 with intercept $c$ means every quantile is $2^c$ times higher in sample 2, a global scaling such as a library-size difference ([[Count Normalization]]).

**Bio: the GWAS Q-Q plot (panel B).** With $m$ tests and null p-values uniform ([[Uniform Distribution]]), the $i$-th smallest p-value is expected near $(i - 0.5)/m$. The plot shows $-\log_{10} p_{(i)}$ (observed) against $-\log_{10}\big((i - 0.5)/m\big)$ (expected), so that the interesting small p-values are stretched out on the right. Three patterns:

- **Calibrated null**: the points follow the diagonal and stay inside the null band.
- **True associations**: the diagonal is followed for most of the range, then a few points rise sharply at the right end, the variants near real loci.
- **Inflation**: the points leave the diagonal early and stay above it over the whole range. Confounding by ancestry or cryptic relatedness inflates all statistics roughly by a common factor,[^devlin][^price] but so can a highly polygenic trait (see Advanced).

**The inflation factor $\lambda$.** Convert each p-value of a 1-df test into its chi-square statistic, take the median, and divide by the median of the $\chi^2_1$ distribution, 0.4549:[^devlin]

$$\lambda = \frac{\operatorname{median}(\chi^2_{\text{obs}})}{0.4549}.$$

> [!tip] In plain words
> Compare the middle test statistic with the middle value expected when no test has a real signal. An observed median of 0.50 gives $\lambda = 1.10$: the middle statistic is 10 % larger than it should be.

The median is used because it is barely moved by the few true signals. $\lambda \approx 1$ for calibrated tests; genomic control divides every statistic by $\lambda$ to remove a uniform inflation.[^devlin] $\lambda$ is sensitive: a median p-value of 0.45 instead of 0.50 already gives $\lambda = 1.25$ (Exercise 2).

## Advanced (L3)

**Plotting positions and the tail.** If $U_1, \dots, U_m$ are independent uniforms, the $i$-th smallest has a Beta$(i, m - i + 1)$ distribution, with mean $i/(m + 1)$.[^blitz] Both $(i - 0.5)/m$ and $i/(m + 1)$ are reasonable positions; they differ only at the extremes, but the extremes are exactly what a GWAS plot reads: for the smallest of $10^6$ p-values the expected $-\log_{10} p$ is 6.30 with one convention and 6.00 with the other. The Beta distribution also gives a **pointwise null band**: the 2.5 % and 97.5 % quantiles of Beta$(i, m - i + 1)$ for each $i$ (grey in panel B). The band widens sharply at the top: for $m = 10^6$, the smallest null p-value has a 95 % range from $-\log_{10} p = 5.43$ to $7.60$ (Exercise 4), so a single point slightly off the line at the extreme right means little.

**Neighbouring points are not independent.** Order statistics are correlated, and in a GWAS nearby variants are correlated through linkage disequilibrium ([[Linkage Disequilibrium]]). One true locus lifts a whole column of correlated variants, and a smooth, well-behaved-looking curve contains far fewer independent pieces of evidence than points.

**Inflation is not always confounding.** Complex traits are highly polygenic, with many loci contributing to the variation.[^visscher] In a large study, many variants in linkage disequilibrium with small true effects get modestly elevated statistics, which raises $\lambda$ with no confounding at all; Bulik-Sullivan and colleagues showed that polygenicity accounts for most of the inflation in many large GWAS.[^bulik] Dividing by $\lambda$ then removes real signal: genomic control is conservative for polygenic traits.

**Deflation.** Points below the diagonal ($\lambda < 1$) indicate conservative tests: discrete statistics on rare variants or low counts ([[Cumulative Distribution Function#Discrete p-values are conservative]]), or filtering that removed small p-values. A deflated plot is a calibration problem too, not reassurance.

**Q-Q versus P-P.** A P-P plot puts $\hat F_n(x_{(i)})$ against $F(x_{(i)})$, probabilities against probabilities;[^wilk] its points crowd together in the tails, where both CDFs are near 0 or 1. The Q-Q plot stretches the tails instead, which is why it is the tool of choice when extremes matter, as for p-values.

## Frontier (M1)

**LD score regression.** The LD score $\ell_j$ of variant $j$ sums its squared correlations with nearby variants. Under a polygenic model, a variant that tags more of the genome is expected to have a larger statistic, while confounding adds roughly the same amount to every variant. Regressing the chi-square statistics on $\ell_j$ separates the two: the slope reflects polygenic signal (and gives a heritability estimate), and the **intercept minus one** estimates the mean contribution of confounding.[^bulik] The authors propose the intercept as a more powerful and accurate correction factor than genomic control.[^bulik] An intercept near 1 with $\lambda = 1.2$ reads "polygenic, not confounded". For corrections that model ancestry and relatedness directly (principal components, mixed models), see [[Population Stratification]].

## Mathematical representation

- Sample against reference: points $\big(Q(p_i), x_{(i)}\big)$, $i = 1, \dots, n$, with $p_i = (i - 0.5)/n$ (or $i/(n + 1)$).
- Location-scale invariance: if $X = a + bY$ with $b > 0$, then $Q_X(p) = a + b\,Q_Y(p)$; points lie on $y = a + b x$.
- Two samples: $\big(\hat Q_1(p), \hat Q_2(p)\big)$ for $p$ on a grid, $\hat Q$ the empirical quantile functions ([[Quantile]]).
- Null p-values: $U_{(i)} \sim \mathrm{Beta}(i, m - i + 1)$, $E[U_{(i)}] = i/(m+1)$; for $i = 1$, $P(U_{(1)} \le u) = 1 - (1 - u)^m$.
- Inflation: with $T_j = \big(\Phi^{-1}(p_j/2)\big)^2$ the 1-df chi-square statistic of a two-sided z-test, $\hat\lambda = \operatorname{median}_j T_j / \big(\Phi^{-1}(0.75)\big)^2$, and $\big(\Phi^{-1}(0.75)\big)^2 = 0.4549$. A z-statistic with variance $\lambda$ instead of 1 gives $T_j/\lambda \sim \chi^2_1$.

## Computational representation

A normal Q-Q plot needs only sorting and $\Phi^{-1}$ (`statistics.NormalDist().inv_cdf`).[^pydoc] The fitted line's slope and intercept estimate $\sigma$ and $\mu$, and the correlation of the points measures straightness:

```python
import math
import random
from statistics import NormalDist, correlation, linear_regression

Z = NormalDist()


def normal_qq(data):
    """Pairs (theoretical normal quantile, sorted value), plotting positions (i - 0.5) / n."""
    xs = sorted(data)
    n = len(xs)
    return [(Z.inv_cdf((i - 0.5) / n), x) for i, x in enumerate(xs, start=1)]


# Invented expression of one gene in 200 samples: log-normal on the raw scale.
random.seed(6)
raw = [math.exp(random.gauss(5.0, 0.8)) for _ in range(200)]
for name, data in (("raw", raw), ("log", [math.log(x) for x in raw])):
    q, x = zip(*normal_qq(data))
    fit = linear_regression(q, x)
    print(f"{name}: r = {correlation(q, x):.3f}, intercept = {fit.intercept:.2f}, slope = {fit.slope:.2f}, "
          f"top 3 points {[(round(a, 2), round(b, 1)) for a, b in zip(q[-3:], x[-3:])]}")
```

```text
raw: r = 0.836, intercept = 221.96, slope = 182.02, top 3 points [(2.24, 913.0), (2.43, 1594.5), (2.81, 1685.3)]
log: r = 0.998, intercept = 5.06, slope = 0.83, top 3 points [(2.24, 6.8), (2.43, 7.4), (2.81, 7.4)]
```

On the raw scale the top points shoot up (right skew); after the log the line is straight, with intercept and slope close to the simulated 5.0 and 0.8. GWAS diagnostics with the inflation factor:

```python
import math
import random
from statistics import NormalDist, median

Z = NormalDist()
CHI2_1_MEDIAN = Z.inv_cdf(0.75) ** 2          # median of a chi-square with 1 df


def p_to_chi2(p):
    """1-df chi-square statistic of a two-sided z-test with p-value p (lower tail: no 1 - p)."""
    return Z.inv_cdf(p / 2) ** 2


def lambda_gc(pvals):
    return median(p_to_chi2(p) for p in pvals) / CHI2_1_MEDIAN


def two_sided_p(z):
    """2 * P(Z > |z|), computed with erfc so that tiny p-values do not round to 0."""
    return math.erfc(abs(z) / math.sqrt(2))


# Simulated association z-scores for 100,000 variants (invented).
random.seed(7)
m = 100_000
null = [two_sided_p(random.gauss(0, 1)) for _ in range(m)]
inflated = [two_sided_p(random.gauss(0, math.sqrt(1.10))) for _ in range(m)]   # variance x 1.10
hits = null[:-30] + [two_sided_p(random.gauss(7, 1)) for _ in range(30)]       # 30 true signals
print(f"median of chi2(1) = {CHI2_1_MEDIAN:.4f}")
for name, p in (("null", null), ("inflated", inflated), ("null + 30 hits", hits)):
    obs = sorted(p)[:3]
    exp = [(i - 0.5) / m for i in (1, 2, 3)]
    print(f"{name:15s} lambda = {lambda_gc(p):.3f}  "
          f"top -log10 p obs {[round(-math.log10(v), 1) for v in obs]} vs exp {[round(-math.log10(v), 1) for v in exp]}")
```

```text
median of chi2(1) = 0.4549
null            lambda = 0.998  top -log10 p obs [5.0, 4.5, 4.5] vs exp [5.3, 4.8, 4.6]
inflated        lambda = 1.097  top -log10 p obs [5.2, 5.0, 4.7] vs exp [5.3, 4.8, 4.6]
null + 30 hits  lambda = 0.999  top -log10 p obs [16.1, 14.2, 13.9] vs exp [5.3, 4.8, 4.6]
```

The two diagnostics are complementary: 30 strong hits leave $\lambda$ at 1.0 but dominate the top of the plot, while a 10 % inflation barely changes the top three points but moves $\lambda$ to 1.10. Two numerical details matter at GWAS scale: compute p-values with `erfc` (or a survival function), and convert them back with the lower tail $\Phi^{-1}(p/2)$; `1 - cdf` rounds p-values below about $10^{-16}$ to 0 ([[Cumulative Distribution Function#Computing tails without losing them]]).

## Worked example

> [!example] A normal Q-Q plot by hand, then $\lambda$
> Invented log2 expression of a gene in 5 samples: 4.1, 5.0, 5.3, 5.9, 7.8.
> 1. **Positions.** $p_i = (i - 0.5)/5$ = 0.1, 0.3, 0.5, 0.7, 0.9.
> 2. **Normal quantiles.** $\Phi^{-1}(p_i)$ = −1.2816, −0.5244, 0, 0.5244, 1.2816.
> 3. **Plot** (quantile, value): (−1.28, 4.1), (−0.52, 5.0), (0, 5.3), (0.52, 5.9), (1.28, 7.8).
> 4. **Read.** A line through the first four points has intercept 5.39 and slope 0.97 (least squares); at $q = 1.28$ it predicts 6.62, but the observed value is 7.8: the top sample sits well above the line. With 5 points this is a flag to check that sample ([[Outlier]]), not proof of a skewed distribution.
> 5. **$\lambda$ from a median.** A GWAS reports a median p-value of 0.45. Its chi-square value is $\big(\Phi^{-1}(0.225)\big)^2 = 0.5707$, so $\lambda = 0.5707/0.4549 = 1.25$, a strong inflation for a quantity that "only" moved from 0.50 to 0.45.

## Common misconceptions

> [!warning] "The points must lie on $y = x$"
> Against a standard normal, normal data lie on $y = \mu + \sigma x$, not $y = x$. Judge straightness, not the position of the line, unless the data were standardized first (as in panel A).

> [!warning] "An inflated GWAS Q-Q plot means population stratification"
> Stratification inflates statistics,[^price] but so do polygenic effects in a large study, and polygenicity accounts for most of the inflation in many large GWAS.[^bulik] Check the LD score intercept or the ancestry correction before calling it confounding.

> [!warning] "The last few points off the line prove an association"
> At the extreme right, the null band is wide and correlated variants move together. One lifted point within the band, or a column of variants from one locus, is weaker evidence than it looks; significance comes from the genome-wide threshold ([[Multiple Testing Correction]]), not from the eye.

> [!warning] "A Q-Q plot is a normality test"
> It is a picture. With thousands of points, tiny irrelevant departures are visible; with five points, large ones are invisible. Use it to see *how* data depart, and decide whether that departure matters for the analysis at hand.

## Exercises

> [!question] Exercise 1 (L2)
> Match each normal Q-Q pattern to a dataset: (a) a straight line; (b) an S shape with the low end below and the high end above the line; (c) a convex curve that turns upward on the right; (d) flat horizontal steps. Datasets: log fold changes of 20,000 genes; raw read counts of a gene across samples; base-quality scores; log expression of a gene in replicate samples.

> [!success]- Solution
> (a) log expression in replicates (approximately normal); (b) log fold changes (most genes near 0, a few large changes: heavy tails); (c) raw counts (right skew, straightened by a log); (d) base-quality scores (integers: ties produce steps).

> [!question] Exercise 2 (L2)
> Compute $\lambda$ when the median GWAS p-value is 0.50, 0.45 and 0.40.

> [!success]- Solution
> $\lambda = \big(\Phi^{-1}(p/2)\big)^2 / 0.4549$. For 0.50: $(\Phi^{-1}(0.25))^2 = 0.4549$, $\lambda = 1$. For 0.45: $0.5707/0.4549 = 1.254$. For 0.40: $(\Phi^{-1}(0.2))^2 = 0.7083$, $\lambda = 1.557$. A small shift of the median p-value is a large inflation of the statistics.

> [!question] Exercise 3 (L3)
> Prove that if $X = a + bY$ with $b > 0$, the Q-Q plot of $X$ against $Y$ is the line $y = a + bx$. On a two-sample Q-Q plot of $\log_2$ expression, the points follow $y = 1 + x$. What does this mean on the raw scale?

> [!success]- Solution
> $P(X \le a + b\,Q_Y(p)) = P(Y \le Q_Y(p)) = p$, so $Q_X(p) = a + b\,Q_Y(p)$ for every $p$. On the log2 scale every quantile of sample 2 is 1 unit higher, so on the raw scale every quantile is multiplied by $2^1 = 2$: a global factor such as twice the sequencing depth, which normalization removes, not a biological change of each gene.

> [!question] Exercise 4 (L3, Python)
> For $m = 10^6$ null tests, the smallest p-value $U_{(1)}$ satisfies $P(U_{(1)} \le u) = 1 - (1 - u)^m$. Compute its 2.5 %, 50 % and 97.5 % quantiles on the $-\log_{10}$ scale and compare with the plotting positions $(1 - 0.5)/m$ and $1/(m + 1)$.

> [!success]- Solution
> ```python
> import math
> m = 10**6
> for q in (0.025, 0.5, 0.975):
>     u = 1 - (1 - q) ** (1 / m)          # quantile of Beta(1, m), the smallest of m uniforms
>     print(f"q = {q}: smallest p = {u:.3g}, -log10 = {-math.log10(u):.2f}")
> print("expected position -log10((1-0.5)/m) =", round(-math.log10(0.5 / m), 2), "; -log10(1/(m+1)) =", round(-math.log10(1 / (m + 1)), 2))
> ```
> Output: `2.53e-08` (7.60), `6.93e-07` (6.16), `3.69e-06` (5.43), then `6.3` and `6.0`. Under the null alone the top point ranges over more than two units of $-\log_{10} p$, which is why the band widens at the right of the plot, and the choice of plotting position shifts the top point by 0.3.

> [!question] Exercise 5 (L3)
> A GWAS of 400,000 individuals reports $\lambda = 1.18$ and an LD score regression intercept of 1.02. A smaller study of 5,000 individuals of the same trait reports $\lambda = 1.01$. Interpret both, and say what dividing the large study's statistics by 1.18 would do.

> [!success]- Solution
> In the large study the inflation is mostly polygenic signal: the intercept near 1 says confounding adds only about 2 % to the statistics, while the slope (variants tagging more of the genome have larger statistics) carries the rest.[^bulik] The small study has too little power for small effects to lift the bulk of the distribution, so $\lambda \approx 1$, as expected for a polygenic trait.[^visscher] Dividing by 1.18 would treat true polygenic signal as bias and remove power; correcting by the intercept (1.02) removes only the confounding part.

## Mastery checklist

- [ ] 1 Recognized: I can say what is plotted on each axis of a normal Q-Q plot and of a GWAS Q-Q plot.
- [ ] 2 Understood: I can read straight lines, S shapes, curves, steps and outliers, and distinguish inflation from true signal on a GWAS plot.
- [ ] 3 Practiced: I can build normal, two-sample and p-value Q-Q plots in Python with a null band, and compute $\lambda$ without losing tiny p-values.
- [ ] 4 Applied: I checked the residuals or log expression of a real dataset, or the p-values of a real association study, and reported $\lambda$.
- [ ] 5 Explained: I can explain plotting positions, why the tail is noisy, why polygenicity inflates $\lambda$, and how LD score regression separates it from confounding.

## References

[^wilk]: [[Wilk 1968 - Probability Plotting Methods for the Analysis of Data]], *Biometrika* 55(1):1-17.
[^devlin]: [[Devlin 1999 - Genomic Control for Association Studies]], *Biometrics* 55(4):997-1004 (genomic control; the median-based $\lambda$ as used in later literature).
[^price]: [[Price 2006 - Principal Components Analysis Corrects for Stratification in Genome-Wide Association Studies]], *Nature Genetics* 38(8):904-909.
[^bulik]: [[Bulik-Sullivan 2015 - LD Score Regression Distinguishes Confounding from Polygenicity in Genome-Wide Association Studies]], *Nature Genetics* 47(3):291-295.
[^visscher]: [[Visscher 2017 - 10 Years of GWAS Discovery]], *American Journal of Human Genetics* 101(1):5-22 (genetic architecture: polygenicity of complex traits).
[^blitz]: [[Introduction to Probability (Blitzstein)]], 2nd ed., treatment of order statistics of uniforms (Beta distributions).
[^pydoc]: [[Python Documentation]], Library Reference, `statistics` module (`NormalDist`, `correlation`, `linear_regression`).
