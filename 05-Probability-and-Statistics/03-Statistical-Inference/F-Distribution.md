---
aliases:
  - F Distribution
  - Fisher-Snedecor Distribution
  - Variance Ratio Distribution
  - F-Test
  - Loi de Fisher
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Chi-Square Distribution]]"
  - "[[Student's t-Distribution]]"
  - "[[Variance]]"
  - "[[Sampling Distribution]]"
  - "[[Hypothesis Testing]]"
related:
  - "[[Analysis of Variance]]"
  - "[[Multiple Linear Regression]]"
  - "[[Coefficient of Determination]]"
  - "[[Linear Models]]"
  - "[[Likelihood Ratio Test]]"
  - "[[Statistical Power]]"
  - "[[Student's t-Test]]"
  - "[[Nonparametric Statistics]]"
projects: []
sources:
  - "[[Introductory Statistics (OpenStax)]]"
---

# F-Distribution

> [!abstract]
> The F distribution describes the ratio of two independent variance estimates when the true variances are equal. It is the reference distribution of the ANOVA F-test, which asks whether several group means differ by comparing the spread between groups with the spread within them.

## Definition

If $U_1 \sim \chi^2_{d_1}$ and $U_2 \sim \chi^2_{d_2}$ are independent ([[Chi-Square Distribution]]), the ratio

$$F = \frac{U_1/d_1}{U_2/d_2}$$

follows the **F distribution** with $d_1$ numerator and $d_2$ denominator degrees of freedom, $F(d_1, d_2)$. It takes only non-negative values, is skewed to the right, and has a different shape for each pair of degrees of freedom.[^os] Its main use is the ratio of two variance estimates: in the test of two variances and in the one-way analysis of variance.[^os]

> [!tip] In plain words
> Take two independent measures of spread, each averaged over its degrees of freedom, and divide one by the other. When both describe the same spread, the ratio stays around 1; the fewer the degrees of freedom, the more it jumps.

## Why it matters

- **ANOVA.** Comparing the expression of a gene across three tissues, five time points or four genotypes is a one-way ANOVA; its F statistic is referred to an F distribution ([[Analysis of Variance]]).[^os]
- **Regression and linear models.** The overall test of a regression, and the test that a group of coefficients (ancestry components, batch indicators) is zero, are F-tests ([[Multiple Linear Regression]], [[Coefficient of Determination]], [[Linear Models]]).
- **Comparing precisions.** Is a new instrument, kit or pipeline more reproducible than the old one? The ratio of the two variances of technical replicates answers it, under normality (Core).
- **Variance estimates from few replicates are wild.** Two variances estimated from 3 samples each can differ 39-fold by chance alone (Core): the F distribution quantifies why variances need many more replicates than means.

## Core (L2)

### A ratio of two variance estimates

For a normal sample of size $n$, $(n - 1)S^2/\sigma^2 \sim \chi^2_{n-1}$ ([[Chi-Square Distribution]]). For two independent normal samples with the same variance, $\sigma$ cancels in the ratio:

$$\frac{S_1^2}{S_2^2} = \frac{\chi^2_{n_1-1}/(n_1 - 1)}{\chi^2_{n_2-1}/(n_2 - 1)} \sim F(n_1 - 1,\ n_2 - 1).$$

> [!tip] In plain words
> Divide one sample variance by the other. If the true variances are equal, the unknown $\sigma$ disappears, and the ratio varies in a known way around 1. A ratio far outside that range then suggests that the true variances differ.

Both numerator and denominator have mean 1, so the ratio fluctuates around 1, but how much depends on the degrees of freedom (code below):

| Each variance from | 95 % of ratios between |
|---|---|
| 3 samples ($F(2, 2)$) | 0.026 and 39.00 |
| 6 samples ($F(5, 5)$) | 0.140 and 7.15 |
| 11 samples ($F(10, 10)$) | 0.269 and 3.72 |
| 31 samples ($F(30, 30)$) | 0.482 and 2.07 |
| 101 samples ($F(100, 100)$) | 0.674 and 1.48 |

Two groups of 3 replicates with identical biology can show a 39-fold difference in variance. Per-gene variances in a 3-versus-3 RNA-seq experiment are therefore unreliable, which is why differential expression methods share variance information across genes ([[Empirical Bayes]]).

![[f-distribution-densities.svg]]

### The F-test of two variances

$H_0: \sigma_1^2 = \sigma_2^2$. Statistic $F = s_1^2/s_2^2$, compared with $F(n_1 - 1, n_2 - 1)$; the two-sided p-value doubles the smaller tail. The test assumes normal populations and independent samples.[^os] Invented example: six technical replicate Ct values on two qPCR instruments have SDs 0.105 and 0.348, $F = 10.96$ on (5, 5) df, two-sided $p = 0.020$ (code below).

The normality assumption is not a formality. With 10 samples per group and **equal** variances, the F-test rejects at the 5 % level in 5.1 % of normal experiments but in 40.8 % of lognormal (right-skewed) ones (code below): skewness and heavy tails make sample variances far more variable than the chi-square predicts. A Levene-type test, which runs an ANOVA on the absolute deviations from each group's median (`scipy.stats.levene` with `center="median"`), keeps its level in both cases (3.7 % and 4.0 %). Expression on the raw scale is skewed, so compare variances on the log scale or with the robust test ([[Data Transformation]], [[Nonparametric Statistics]]).

### Bio: the reference distribution of the ANOVA F-test

One-way ANOVA compares $k$ group means with the ratio of two variance estimates:[^os]

$$F = \frac{\text{MS}_{\text{between}}}{\text{MS}_{\text{within}}} = \frac{\sum_i n_i(\bar y_i - \bar y)^2/(k - 1)}{\sum_i \sum_j (y_{ij} - \bar y_i)^2/(N - k)}.$$

> [!tip] In plain words
> On top, how far the group means are from the overall mean. At the bottom, how scattered the values are inside the groups. Each sum is divided by its degrees of freedom. $F$ is large when the inside scatter cannot explain gaps that wide.

The denominator estimates $\sigma^2$ from the spread inside groups, whatever the means. The numerator estimates $\sigma^2$ too, **if** all means are equal; otherwise it is inflated by the differences between means. Under $H_0$ (normal, independent groups with equal variances), $F \sim F(k - 1, N - k)$, and large values reject.[^os]

Invented example: log2 expression of one gene in liver (8.2, 8.9, 7.6, 8.5), brain (6.1, 6.8, 7.0, 6.3) and muscle (7.4, 7.9, 6.9, 7.2). By hand, $F = 14.10$ on (2, 9) df, $p = 1.7 \times 10^{-3}$, identical to `scipy.stats.f_oneway`. A simulation of 200,000 null experiments with this design gives a mean F of 1.282 (theory $9/7 = 1.286$) and exceeds the 5 % critical value 4.256 in 4.95 % of them (code below): the F distribution is the right reference. The design, assumptions, follow-up comparisons and multi-factor versions belong to [[Analysis of Variance]].

## Advanced (L3)

### One family of distributions

- **t is a special case.** $T^2 = Z^2/(V/\nu)$ with $Z^2 \sim \chi^2_1$, so $T^2 \sim F(1, \nu)$ ([[Student's t-Distribution]]). The ANOVA of two groups is exactly the pooled two-sample t-test: on liver against brain, $t^2 = F = 25.699$ (code below).
- **Large denominators give chi-square.** As $d_2 \to \infty$, $U_2/d_2 \to 1$ ([[Law of Large Numbers]]), so $d_1 F \to \chi^2_{d_1}$: the 95th percentile of $3\,F(3, d_2)$ is 11.125, 8.087 and 7.841 for $d_2 = 10$, 100 and 1,000, against 7.815 for $\chi^2_3$ (code below). This is why F-tests (variance estimated) and chi-square or likelihood ratio tests (variance known or large sample) agree in big samples and why F-tests are preferred in small ones ([[Likelihood Ratio Test]]).
- **Swapping roles.** $1/F \sim F(d_2, d_1)$, so lower quantiles follow from upper ones (Exercise 2).

### Power of an ANOVA: the noncentral F

When the means differ, the F statistic follows a **noncentral** F distribution with noncentrality $\lambda = \sum_i n_i(\mu_i - \bar\mu)^2/\sigma^2$, the between-group spread measured in units of the noise. For three groups with true means 0, 0.5 and 1 SD, the power at $\alpha = 0.05$ is 0.173 with 4 samples per group, 0.366 with 8 and 0.686 with 16 (code below), the ANOVA counterpart of [[Statistical Power]].

### What the F-test does not say

A significant ANOVA says that the means are not all equal, not which ones differ; follow-up contrasts and their multiple-testing control are part of [[Analysis of Variance]]. And because the F statistic is built from squared deviations, it inherits the sensitivity of variances to outliers; rank-based alternatives exist ([[Nonparametric Statistics]]).

## Mathematical representation

For $x > 0$, the density of $F(d_1, d_2)$ is

$$f(x) = \frac{1}{B\!\left(\frac{d_1}{2}, \frac{d_2}{2}\right)} \left(\frac{d_1}{d_2}\right)^{d_1/2} x^{d_1/2 - 1} \left(1 + \frac{d_1}{d_2}x\right)^{-(d_1 + d_2)/2},$$

where $B(a, b) = \Gamma(a)\Gamma(b)/\Gamma(a + b)$ is the Beta function; the code checks it against SciPy. **Mean.** By independence, $E[F] = E[U_1/d_1]\,E[d_2/U_2] = 1 \times d_2\,E[1/U_2]$, and $E[1/\chi^2_{d}] = 1/(d - 2)$ for $d > 2$, so $E[F] = d_2/(d_2 - 2)$: slightly above 1, and infinite for $d_2 \le 2$. **ANOVA decomposition.** $\sum_{ij}(y_{ij} - \bar y)^2 = \sum_i n_i(\bar y_i - \bar y)^2 + \sum_{ij}(y_{ij} - \bar y_i)^2$; under $H_0$ the two parts divided by $\sigma^2$ are independent $\chi^2_{k-1}$ and $\chi^2_{N-k}$, and their ratio, each divided by its degrees of freedom, is $F(k - 1, N - k)$.

> [!tip] In plain words
> The height of the curve at each possible ratio $x$. The power of $x$ shapes the start near 0, and the last factor brings the curve down slowly for large ratios, hence the long right tail. The factor in front makes the total area 1.

## Computational representation

```python
import math

import numpy as np
from scipy import stats


def f_pdf(x, d1, d2):
    """Density of F(d1, d2), written with log-gamma functions."""
    log_b = math.lgamma(d1 / 2) + math.lgamma(d2 / 2) - math.lgamma((d1 + d2) / 2)
    return math.exp((d1 / 2) * math.log(d1 / d2) + (d1 / 2 - 1) * math.log(x)
                    - ((d1 + d2) / 2) * math.log(1 + d1 * x / d2) - log_b)


def one_way_anova(*groups):
    """F statistic, degrees of freedom and p-value of a one-way ANOVA, computed by hand."""
    k, N = len(groups), sum(len(g) for g in groups)
    grand = sum(sum(g) for g in groups) / N
    ss_between = sum(len(g) * (np.mean(g) - grand) ** 2 for g in groups)
    ss_within = sum(((np.asarray(g) - np.mean(g)) ** 2).sum() for g in groups)
    F = (ss_between / (k - 1)) / (ss_within / (N - k))
    return F, k - 1, N - k, stats.f.sf(F, k - 1, N - k)


print(f"density check: {f_pdf(1.3, 4, 9):.6f} vs scipy {stats.f.pdf(1.3, 4, 9):.6f}; mean of F(5, 10) {stats.f.mean(5, 10)}")

# 1. Two variance estimates from the same population: how far from 1 can their ratio be?
for df in (2, 5, 10, 30, 100):
    lo, hi = stats.f.ppf([0.025, 0.975], df, df)
    print(f"F({df}, {df}): 95 % of ratios between {lo:.3f} and {hi:.2f}")

# 2. Variance test: technical replicates (Ct values, invented) on two qPCR instruments
a = [24.11, 24.30, 24.05, 24.21, 24.18, 24.02]
b = [24.40, 23.85, 24.62, 24.10, 23.71, 24.35]
F = np.var(b, ddof=1) / np.var(a, ddof=1)
d1, d2 = len(b) - 1, len(a) - 1
p = 2 * min(stats.f.sf(F, d1, d2), stats.f.cdf(F, d1, d2))
print(f"SD a {np.std(a, ddof=1):.3f}, SD b {np.std(b, ddof=1):.3f}, F = {F:.2f} on ({d1}, {d2}) df, two-sided p = {p:.4f}; "
      f"median-centred Levene p = {stats.levene(a, b, center='median').pvalue:.4f}")

# 3. One-way ANOVA: log2 expression of one gene in three tissues, 4 samples each (invented)
liver, brain, muscle = [8.2, 8.9, 7.6, 8.5], [6.1, 6.8, 7.0, 6.3], [7.4, 7.9, 6.9, 7.2]
F, d1, d2, p = one_way_anova(liver, brain, muscle)
print(f"by hand: F = {F:.2f} on ({d1}, {d2}) df, p = {p:.2e}; scipy: {stats.f_oneway(liver, brain, muscle)}")

# 4. Under H0 the ANOVA F follows F(2, 9): simulate 200,000 null experiments
rng = np.random.default_rng(17)
y = rng.normal(0, 1, size=(200_000, 3, 4))                      # experiments x groups x replicates
ms_between = 4 * ((y.mean(axis=2) - y.mean(axis=(1, 2))[:, None]) ** 2).sum(axis=1) / 2
ms_within = ((y - y.mean(axis=2, keepdims=True)) ** 2).sum(axis=(1, 2)) / 9
F_null = ms_between / ms_within
print(f"null F: mean {F_null.mean():.3f} (theory {9 / 7:.3f}), P(F > {stats.f.ppf(0.95, 2, 9):.3f}) = {np.mean(F_null > stats.f.ppf(0.95, 2, 9)):.4f}")

# 5. The variance F-test needs normal data: type I error with 10 vs 10 samples, equal variances
for name, draw in (("normal", lambda s: rng.normal(0, 1, s)), ("lognormal", lambda s: rng.lognormal(0, 1, s))):
    x, z = draw((20_000, 10)), draw((20_000, 10))
    Fs = x.var(axis=1, ddof=1) / z.var(axis=1, ddof=1)
    p_f = 2 * np.minimum(stats.f.sf(Fs, 9, 9), stats.f.cdf(Fs, 9, 9))
    p_bf = stats.levene(x, z, center="median", axis=1).pvalue
    print(f"{name:9s}: rejection rate at 0.05, F-test {np.mean(p_f < 0.05):.3f}, median-centred Levene {np.mean(p_bf < 0.05):.3f}")

# 6. t^2 = F for two groups
t = stats.ttest_ind(liver, brain).statistic
print(f"t^2 = {t ** 2:.3f}, ANOVA F = {stats.f_oneway(liver, brain).statistic:.3f}")
# 7. d1 * F(d1, d2) tends to chi-square(d1)
for d2 in (10, 100, 1000):
    print(f"95th percentile of 3*F(3, {d2}): {3 * stats.f.ppf(0.95, 3, d2):.3f} (chi-square(3): {stats.chi2.ppf(0.95, 3):.3f})")
# 8. ANOVA power with the noncentral F: true means 0, 0.5, 1 (in SD units)
mu = np.array([0.0, 0.5, 1.0])
for n in (4, 8, 16):
    lam = n * ((mu - mu.mean()) ** 2).sum()
    d2 = 3 * n - 3
    print(f"n = {n:2d} per group: power {stats.ncf.sf(stats.f.ppf(0.95, 2, d2), 2, d2, lam):.3f}")
```

```text
density check: 0.327986 vs scipy 0.327986; mean of F(5, 10) 1.25
F(2, 2): 95 % of ratios between 0.026 and 39.00
F(5, 5): 95 % of ratios between 0.140 and 7.15
F(10, 10): 95 % of ratios between 0.269 and 3.72
F(30, 30): 95 % of ratios between 0.482 and 2.07
F(100, 100): 95 % of ratios between 0.674 and 1.48
SD a 0.105, SD b 0.348, F = 10.96 on (5, 5) df, two-sided p = 0.0200; median-centred Levene p = 0.0174
by hand: F = 14.10 on (2, 9) df, p = 1.69e-03; scipy: F_onewayResult(statistic=np.float64(14.096938775510177), pvalue=np.float64(0.0016864355018853278))
null F: mean 1.282 (theory 1.286), P(F > 4.256) = 0.0495
normal   : rejection rate at 0.05, F-test 0.051, median-centred Levene 0.037
lognormal: rejection rate at 0.05, F-test 0.408, median-centred Levene 0.040
t^2 = 25.699, ANOVA F = 25.699
95th percentile of 3*F(3, 10): 11.125 (chi-square(3): 7.815)
95th percentile of 3*F(3, 100): 8.087 (chi-square(3): 7.815)
95th percentile of 3*F(3, 1000): 7.841 (chi-square(3): 7.815)
n =  4 per group: power 0.173
n =  8 per group: power 0.366
n = 16 per group: power 0.686
```

## Worked example

> [!example] Does a gene vary across three tissues?
> Data as above (invented): liver mean 8.30, brain 6.55, muscle 7.35; grand mean 7.40.
> 1. **Between groups.** $\text{SS}_B = 4[(8.30 - 7.40)^2 + (6.55 - 7.40)^2 + (7.35 - 7.40)^2] = 4(0.81 + 0.7225 + 0.0025) = 6.14$, on $k - 1 = 2$ df: $\text{MS}_B = 3.07$.
> 2. **Within groups.** Squared deviations from each tissue mean: liver 0.90, brain 0.53, muscle 0.53; $\text{SS}_W = 1.96$ on $N - k = 9$ df: $\text{MS}_W = 0.218$.
> 3. **Ratio.** $F = 3.07/0.218 = 14.1$. If the tissues did not differ, $F$ would follow $F(2, 9)$, whose 95th percentile is 4.26: reject. $p = 0.0017$.
> 4. **Interpretation.** At least one tissue mean differs; the largest gap is liver against brain (1.75 log2 units, a 3.4-fold difference). Which pairs differ, with what confidence, is a follow-up question ([[Analysis of Variance]]).

## Common misconceptions

> [!warning] "F close to 1 proves the groups are equal"
> An F near 1 is what equal groups produce, but also what small differences measured with few replicates produce: with 4 samples per group, a spread of means of 1 SD is detected only 17 % of the time.

> [!warning] "The variance F-test is a safe check before a t-test"
> It is very sensitive to non-normality: on skewed data with equal variances it rejected 41 % of the time instead of 5 %. Use Welch's t-test by default instead of testing variances first ([[Student's t-Test]]).

> [!warning] "Which variance goes on top does not matter"
> For a one-sided test it does: the alternative fixes the numerator. For a two-sided test, either order works if both tails are used ($1/F \sim F(d_2, d_1)$).

## Exercises

> [!question] Exercise 1 (L2)
> A new library protocol gives a variance of 0.09 over 8 replicates; the old one 0.025 over 10. Compute $F$ and its degrees of freedom. Given $F_{0.975}(7, 9) = 4.20$ and $F_{0.95}(7, 9) = 3.29$, is the new protocol more variable (one-sided, $\alpha = 0.05$)? Are the variances different (two-sided)?

> [!success]- Solution
> $F = 0.09/0.025 = 3.6$ on (7, 9) df. One-sided: $3.6 > 3.29$, reject; $P(F > 3.6) = 0.039$ (`stats.f.sf(3.6, 7, 9)`). Two-sided: $3.6 < 4.20$, do not reject at 5 % ($p = 0.078$). The conclusion depends on whether "more variable" was the question before seeing the data, and on the normality of the replicates.

> [!question] Exercise 2 (L2)
> Old tables give only upper quantiles. Find $F_{0.025}(5, 10)$ from $F_{0.975}(10, 5)$ and check with SciPy.

> [!success]- Solution
> If $F \sim F(5, 10)$ then $1/F \sim F(10, 5)$, so $P(F < q) = P(1/F > 1/q)$ and $F_{0.025}(5, 10) = 1/F_{0.975}(10, 5)$. `stats.f.ppf(0.025, 5, 10)` and `1 / stats.f.ppf(0.975, 10, 5)` both give 0.1511.

> [!question] Exercise 3 (L3)
> Show that $d_1 F(d_1, d_2) \to \chi^2_{d_1}$ as $d_2 \to \infty$, and explain why a likelihood ratio test of 3 coefficients in a regression with 10 residual degrees of freedom would be anti-conservative compared with the F-test.

> [!success]- Solution
> $d_1F = U_1/(U_2/d_2)$ and $U_2/d_2$ is a mean of $d_2$ independent $\chi^2_1$ variables with mean 1, so it converges to 1 (law of large numbers) and $d_1F \to U_1 \sim \chi^2_{d_1}$. With $d_2 = 10$, the denominator is still noisy and the 95th percentile of $3F(3, 10)$ is 11.1, not 7.8: a chi-square reference (7.8) rejects too often, because it ignores the uncertainty in the estimated variance.

> [!question] Exercise 4 (L3, Python)
> Using the noncentral F, find the smallest number of samples per tissue that gives 80 % power to detect true means 0, 0.5 and 1 SD at $\alpha = 0.05$.

> [!success]- Solution
> ```python
> n = 2
> while stats.ncf.sf(stats.f.ppf(0.95, 2, 3 * n - 3), 2, 3 * n - 3, n * ((mu - mu.mean()) ** 2).sum()) < 0.8:
>     n += 1
> print(n)   # 21
> ```
> 21 samples per tissue (63 in total). The noncentrality grows linearly with $n$ ($\lambda = n \times 0.5$ here), the denominator degrees of freedom too, and power follows.

## Mastery checklist

- [ ] 1 Recognized: I can define the F distribution as a ratio of scaled chi-square variables and name its two degrees of freedom.
- [ ] 2 Understood: I can explain why the ANOVA F statistic follows an F distribution under the null hypothesis and why variances from few replicates vary wildly.
- [ ] 3 Practiced: I can compute an ANOVA by hand and in SciPy, quantiles, p-values and noncentral F power.
- [ ] 4 Applied: I tested a gene's expression across several conditions, or the precision of two protocols, and checked the normality assumption on the right scale.
- [ ] 5 Explained: I can teach the links between t, F and chi-square, and why the variance F-test fails on skewed data.

## References

[^os]: [[Introductory Statistics (OpenStax)]], 2nd ed., chapter on the F distribution and one-way ANOVA (the F ratio, properties of the F distribution, assumptions, test of two variances).
