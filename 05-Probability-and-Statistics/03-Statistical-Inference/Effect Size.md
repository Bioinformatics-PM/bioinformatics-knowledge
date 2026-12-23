---
aliases:
  - Effect Magnitude
  - Standardized Mean Difference
  - Cohen's d
  - Taille d'effet
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - domain/scientific-practice
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Hypothesis Testing]]"
  - "[[P-Value]]"
  - "[[Confidence Interval]]"
  - "[[Student's t-Test]]"
  - "[[Contingency Table]]"
related:
  - "[[Statistical Power]]"
  - "[[Log Fold Change]]"
  - "[[Coefficient of Determination]]"
  - "[[Correlation]]"
  - "[[Wilcoxon Rank-Sum Test]]"
  - "[[Differential Expression Analysis]]"
  - "[[Genome-Wide Association Study]]"
  - "[[Empirical Bayes]]"
  - "[[Meta-Analysis]]"
projects: []
sources:
  - "[[Cohen 1992 - A Power Primer]]"
  - "[[Wasserstein 2016 - The ASA Statement on p-Values]]"
  - "[[Clarke 2011 - Basic Statistical Analysis in Genetic Case-Control Studies]]"
  - "[[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]]"
---

# Effect Size

> [!abstract]
> An effect size says how big an effect is (a difference of means, a fold change, an odds ratio), where a p-value only says how surprising the data would be without it. Every result is reported with both: the two axes of a volcano plot.

## Definition

An **effect size** is a number that measures the magnitude and direction of a phenomenon in the population, such as the difference between two means, the ratio of two expression levels or the odds ratio of a risk allele. Unlike a test statistic or a p-value, its target does not change with the sample size: more data make its estimate more precise, not larger.[^cohen] A **standardized** effect size divides the difference by a standard deviation so that it has no unit, like Cohen's $d$ for two means.[^cohen] A p-value is not a measure of the size or importance of an effect.[^asa]

## Why it matters

- **Differential expression tables** report, for each gene, an estimated log2 fold change next to its adjusted p-value; DESeq2 also shrinks the fold changes of noisy genes toward zero so that they can be ranked by size ([[Differential Expression Analysis]]).[^love]
- **Association studies** report an odds ratio per allele, the standard measure of association in genetic case-control studies ([[Genome-Wide Association Study]], [[Contingency Table]]).[^clarke] The odds ratio, not the p-value, says how much a variant changes risk.
- **Planning** an experiment needs the smallest effect worth detecting before the data exist ([[Statistical Power]]).[^cohen]

## Core (L2)

### Two questions, two numbers

A test answers "is there evidence of an effect?"; an effect size answers "how large is it?". Neither number replaces the other (code below):

| Invented gene | Design | log2 FC (fold) | 95 % CI of the log2 FC | $d$ | p |
|---|---|---|---|---|---|
| A | 3 vs 3 replicates | 2.93 (7.6-fold) | [0.36, 5.50] | 2.59 | 0.034 |
| B | 10,000 vs 10,000 people | 0.10 (1.07-fold) | [0.072, 0.128] | 0.10 | $1.6 \times 10^{-12}$ |

Gene B has by far the stronger evidence and the smaller effect: a 7 % change, known precisely. Gene A probably changes a lot, but the data are compatible with anything from 1.3-fold to 45-fold. The interval carries both messages at once, which is why it is the recommended way to report an effect.[^asa]

### The common effect sizes

| Data | Raw effect size | Relative or standardized version |
|---|---|---|
| Two means | difference $\bar y - \bar x$, in the unit of measurement | $d = (\bar y - \bar x)/s_p$, in SD units[^cohen] |
| Positive quantities (expression, concentration) | ratio $\mu_B/\mu_A$, the fold change | $\log_2$ fold change ([[Log Fold Change]]) |
| Two proportions (risks) | risk difference $r_1 - r_0$ | relative risk $r_1/r_0$, odds ratio |
| Two quantitative variables | slope | correlation $r$, $R^2$ ([[Correlation]], [[Coefficient of Determination]]) |
| Ranks | $P(Y > X)$, the probability of superiority | the AUC of the [[Wilcoxon Rank-Sum Test]] |

Cohen proposed $d = 0.2$, $0.5$ and $0.8$ as conventional small, medium and large effects.[^cohen] These were benchmarks for behavioural science; in biology, the meaningful size depends on the system (a 20 % change in a dosage-sensitive gene may matter more than a 4-fold change in a stress gene).

### Fold changes are read on the log scale

A fold change is a ratio, and ratios are asymmetric: doubling is 2, halving is 0.5. On the $\log_2$ scale they become $+1$ and $-1$, so equal up and down changes are equally far from 0, and the log fold change is the difference of mean log expressions, a "difference of means" again. How log fold changes are estimated from counts and normalized is the subject of [[Log Fold Change]].

### Odds ratios of risk alleles

In a case-control study at one SNP, the allelic odds ratio compares the odds of carrying the risk allele in cases and in controls ([[Contingency Table]]).[^clarke] In an invented study of 2,000 cases and 2,000 controls (4,000 alleles each), 1,320 case alleles and 1,160 control alleles are risk alleles: OR $= 1.206$, 95 % CI [1.097, 1.326], $p = 1.1 \times 10^{-4}$ (code below). The interval is computed on the log scale, where the estimate is approximately normal (Mathematical representation).

A **relative** effect is not an **absolute** one. The same odds ratio means very different things for a rare and a common disease (code below):

| Risk without the allele | Risk with OR = 2 | Relative risk | Risk difference |
|---|---|---|---|
| 0.01 | 0.0198 | 1.98 | +1.0 point |
| 0.10 | 0.1818 | 1.82 | +8.2 points |
| 0.30 | 0.4615 | 1.54 | +16.2 points |

For a rare outcome the odds ratio is close to the relative risk; for a common one it overstates it. A case-control study fixes the numbers of cases and controls, so it cannot estimate risks directly, but its odds ratio is unaffected by that choice ([[Contingency Table#Mathematical representation]]).

### Bio: the volcano plot

A volcano plot draws every gene of a differential expression analysis at $x$ = estimated log2 fold change (the effect size) and $y = -\log_{10} p$ (the evidence; [[P-Value]]). In a simulation of 10,000 genes where 10 % have a true effect and weakly expressed genes are noisier (code below), 373 genes reach $p < 0.001$, but 10 of them change by less than $\sqrt 2$-fold ($|\log_2 \mathrm{FC}| < 0.5$); and 674 genes show an estimated change above 2-fold without reaching $p < 0.001$, 534 of them truly unchanged. The two corners away from the "large and well supported" wings are exactly what a single number would hide.

![[volcano-plot-effect-versus-evidence.svg]]

## Advanced (L3)

### Noisy genes have exaggerated fold changes

The raw log fold change of a weakly expressed gene is mostly noise. For null genes (no change) with negative binomial counts, dispersion 0.1 and 3 replicates per group, the standard deviation of the raw log2 fold change is 0.78 at 2 reads per sample and 0.38 at 2,000 reads (code below): among genes ranked by raw fold change, the top is crowded with low counts. DESeq2 therefore **moderates** fold changes, shrinking each estimate toward zero by an amount that grows with its uncertainty, using the distribution of fold changes across all genes ([[Empirical Bayes]]).[^love] Shrunken fold changes are for ranking and visualizing genes by size; the test itself is a separate question.

### A standardized effect depends on the design

$d$ divides by a standard deviation, and which SD depends on the experiment. Suppose a treatment raises log2 expression by 0.5 in every patient, patients differ with SD 1.0, and the within-patient difference between two biopsies has SD 0.3. Comparing two independent groups gives $d = 0.5/1.0 = 0.5$; comparing the paired differences gives $0.5/0.3 = 1.67$ ([[Paired Design]]). The biology is identical; only the noise in the denominator changed. Raw effect sizes in meaningful units (fold changes, risk differences) travel between studies better than standardized ones.

### Significance filters inflate effect sizes

Effects estimated in the experiments, genes or variants that passed a significance threshold are biased upward, the more so the lower the power ([[Statistical Power#Low power exaggerates what is found]]). The first report of an odds ratio or a fold change is therefore an optimistic estimate; independent replication, or shrinkage, gives a more realistic one.

## Mathematical representation

Two samples $x_1, \dots, x_{n_1}$ and $y_1, \dots, y_{n_2}$ with means $\bar x, \bar y$ and variances $s_x^2, s_y^2$:

$$d = \frac{\bar y - \bar x}{s_p}, \qquad s_p^2 = \frac{(n_1 - 1)s_x^2 + (n_2 - 1)s_y^2}{n_1 + n_2 - 2}.$$

> [!tip] In plain words
> Divide the gap between the two means by the typical spread inside the groups. $s_p^2$ averages the two variances, the larger group counting more. With means of 10 and 14 and a spread of 8, $d$ is 0.5: half a standard deviation apart.

The pooled t statistic is $t = (\bar y - \bar x)/(s_p\sqrt{1/n_1 + 1/n_2})$, so with $n$ per group

$$t = d\,\sqrt{n/2}:$$

at fixed $d$, $t$ grows like $\sqrt n$ and the p-value goes to 0. This is the algebra behind "significant is not important" ([[Hypothesis Testing#Significant is not important]]).

> [!tip] In plain words
> The test statistic mixes the size of the effect, $d$, with the amount of data, $n$. For the same small effect $d = 0.2$, 50 per group give $t = 1$ and 5,000 per group give $t = 10$.

**Odds ratio.** For the table $\begin{pmatrix} a & b \\ c & d \end{pmatrix}$, $\widehat{\mathrm{OR}} = ad/(bc)$. Each count is approximately Poisson, and by the delta method $\mathrm{Var}(\ln a) \approx 1/a$ ([[Variance#Advanced (L3)]]); the four counts being approximately independent,

$$\mathrm{SE}(\ln \widehat{\mathrm{OR}}) \approx \sqrt{\tfrac1a + \tfrac1b + \tfrac1c + \tfrac1d}, \qquad \text{CI} = \exp\!\left(\ln \widehat{\mathrm{OR}} \pm z_{1-\alpha/2}\,\mathrm{SE}\right),$$

> [!tip] In plain words
> The smallest count dominates the error: with cells of 100, 100, 100 and 4, the standard error is 0.53, mostly due to the 4. The interval is built on the log scale, where the error is roughly symmetric, then converted back with the exponential.

Woolf's interval. **Odds and risk.** If the unexposed risk is $r_0$, multiplying the odds by OR gives $r_1 = \mathrm{OR}\,r_0/(1 - r_0 + \mathrm{OR}\,r_0)$; as $r_0 \to 0$, $r_1/r_0 \to \mathrm{OR}$.

**Probability of superiority.** If $X \sim \mathcal N(\mu_1, \sigma^2)$ and $Y \sim \mathcal N(\mu_2, \sigma^2)$ independently, $Y - X \sim \mathcal N(\mu_2 - \mu_1, 2\sigma^2)$, so $P(Y > X) = \Phi(\delta/\sqrt 2)$ with $\delta = (\mu_2 - \mu_1)/\sigma$ (Exercise 4).

## Computational representation

```python
import math
from statistics import NormalDist

import numpy as np
from scipy import stats

Z = NormalDist()


def cohen_d(x, y):
    """Standardized mean difference: (mean(y) - mean(x)) / pooled SD."""
    x, y = np.asarray(x, float), np.asarray(y, float)
    nx, ny = len(x), len(y)
    pooled_var = ((nx - 1) * x.var(ddof=1) + (ny - 1) * y.var(ddof=1)) / (nx + ny - 2)
    return (y.mean() - x.mean()) / math.sqrt(pooled_var)


def odds_ratio_ci(a, b, c, d, level=0.95):
    """Odds ratio of the table [[a, b], [c, d]] with Woolf's interval (computed on the log scale)."""
    log_or = math.log(a * d / (b * c))
    se = math.sqrt(1 / a + 1 / b + 1 / c + 1 / d)
    z = Z.inv_cdf(0.5 + level / 2)
    return math.exp(log_or), math.exp(log_or - z * se), math.exp(log_or + z * se)


def risk_with_odds_ratio(r0, odds_ratio):
    """Risk in the exposed group when the unexposed risk is r0 and the odds are multiplied by odds_ratio."""
    odds = odds_ratio * r0 / (1 - r0)
    return odds / (1 + odds)


# 1. How big versus how sure: two invented genes (log2 expression)
ctrl, trt = [6.1, 7.4, 5.2], [9.0, 8.1, 10.4]                     # gene A: 3 vs 3 replicates
res = stats.ttest_ind(trt, ctrl, equal_var=False)
ci = res.confidence_interval()
lfc = np.mean(trt) - np.mean(ctrl)
print(f"gene A: log2FC {lfc:.2f} ({2 ** lfc:.1f}-fold), 95 % CI [{ci.low:.2f}, {ci.high:.2f}], "
      f"d {cohen_d(ctrl, trt):.2f}, p {res.pvalue:.3f}")
n = 10_000                                                          # gene B: 10,000 people per group, SD 1
res_b = stats.ttest_ind_from_stats(8.10, 1.0, n, 8.00, 1.0, n)
se_b = math.sqrt(2 / n)
print(f"gene B: log2FC 0.10 ({2 ** 0.1:.2f}-fold), 95 % CI [{0.1 - 1.96 * se_b:.3f}, {0.1 + 1.96 * se_b:.3f}], "
      f"d 0.10, p {res_b.pvalue:.1e}")

# 2. A risk allele: allele counts (invented) in 2,000 cases and 2,000 controls
a, b = 1_320, 2_680          # cases: risk allele, other allele
c, d = 1_160, 2_840          # controls
or_, lo, hi = odds_ratio_ci(a, b, c, d)
p = stats.chi2_contingency([[a, b], [c, d]], correction=False).pvalue
print(f"allelic OR {or_:.3f}, 95 % CI [{lo:.3f}, {hi:.3f}], chi-square p {p:.1e}")

# 3. A biobank: expected allele counts for OR 1.05, allele frequency 0.30, 50,000 cases, 450,000 controls
p0 = 0.30
p1 = 1.05 * p0 / (1 - p0 + 1.05 * p0)
table = [[round(100_000 * p1), round(100_000 * (1 - p1))], [round(900_000 * p0), round(900_000 * (1 - p0))]]
or_, lo, hi = odds_ratio_ci(*table[0], *table[1])
p = stats.chi2_contingency(table, correction=False).pvalue
print(f"biobank OR {or_:.3f}, 95 % CI [{lo:.3f}, {hi:.3f}], p {p:.1e}")

# 4. Relative versus absolute: what an odds ratio of 2 does to risk
for r0 in (0.01, 0.10, 0.30):
    r1 = risk_with_odds_ratio(r0, 2.0)
    print(f"baseline risk {r0:.2f}: risk {r1:.4f}, relative risk {r1 / r0:.2f}, risk difference {r1 - r0:+.4f}")

# 5. Volcano data (simulated, invented): 10,000 genes, 10 % with a true effect, noisier when weakly expressed
rng = np.random.default_rng(15)
m = 10_000
true = np.where(rng.random(m) < 0.1, rng.normal(0, 1.2, m), 0.0)
se = np.exp(rng.normal(np.log(0.35), 0.6, m))
est = true + rng.normal(0, se)
pval = 2 * stats.norm.sf(np.abs(est / se))
sig = pval < 0.001
big = np.abs(est) > 1
print(f"p < 0.001: {sig.sum()} genes; of these |log2FC| < 0.5: {(sig & (np.abs(est) < 0.5)).sum()}; "
      f"|log2FC| > 1 but p >= 0.001: {(~sig & big).sum()}, truly null among them: {(~sig & big & (true == 0)).sum()}")

# 6. Noise of raw log fold changes for null genes: negative binomial counts (dispersion 0.1), 3 vs 3
def null_lfc_sd(mu, phi=0.1, n=3, reps=20_000):
    r = 1 / phi
    x = rng.negative_binomial(r, r / (r + mu), size=(reps, n)).mean(axis=1)
    y = rng.negative_binomial(r, r / (r + mu), size=(reps, n)).mean(axis=1)
    return np.std(np.log2((y + 0.5) / (x + 0.5)))      # +0.5: a pseudocount to avoid log(0)


for mu in (2, 20, 200, 2000):
    print(f"mean {mu:4d} reads: SD of the null log2FC {null_lfc_sd(mu):.2f}")
```

```text
gene A: log2FC 2.93 (7.6-fold), 95 % CI [0.36, 5.50], d 2.59, p 0.034
gene B: log2FC 0.10 (1.07-fold), 95 % CI [0.072, 0.128], d 0.10, p 1.6e-12
allelic OR 1.206, 95 % CI [1.097, 1.326], chi-square p 1.1e-04
biobank OR 1.050, 95 % CI [1.035, 1.065], p 1.4e-11
baseline risk 0.01: risk 0.0198, relative risk 1.98, risk difference +0.0098
baseline risk 0.10: risk 0.1818, relative risk 1.82, risk difference +0.0818
baseline risk 0.30: risk 0.4615, relative risk 1.54, risk difference +0.1615
p < 0.001: 373 genes; of these |log2FC| < 0.5: 10; |log2FC| > 1 but p >= 0.001: 674, truly null among them: 534
mean    2 reads: SD of the null log2FC 0.78
mean   20 reads: SD of the null log2FC 0.45
mean  200 reads: SD of the null log2FC 0.38
mean 2000 reads: SD of the null log2FC 0.38
```

The null SD levels off at about 0.38 because, above a few hundred reads, biological dispersion rather than counting noise dominates ([[Statistical Power#Bio: how many RNA-seq replicates?]]).

## Worked example

> [!example] A tiny odds ratio with overwhelming evidence
> A biobank compares 50,000 cases with 450,000 controls at a SNP whose allele frequency is 0.30 in controls; the allele multiplies the odds of disease by 1.05 per copy (invented, expected counts; code above).
> 1. **Evidence.** $p = 1.4 \times 10^{-11}$, far below the genome-wide threshold $5 \times 10^{-8}$ ([[Genome-Wide Association Study]]).
> 2. **Size.** OR $= 1.050$, 95 % CI [1.035, 1.065]: the effect is real and small, and the interval excludes anything above a 7 % increase in odds.
> 3. **Absolute terms.** If the disease affects 10 % of non-carriers, one copy raises the risk to $\frac{1.05 \times 0.1/0.9}{1 + 1.05 \times 0.1/0.9} = 0.1045$: half a percentage point.
> 4. **Report** "OR 1.05 (1.035-1.065), $p = 1.4 \times 10^{-11}$": the reader sees at once that the variant is well established and that it does not, alone, predict disease. Such small effects are why risk is summed over many variants ([[Polygenic Risk Score]]).

## Common misconceptions

> [!warning] "A smaller p-value means a bigger effect"
> The p-value mixes effect size and sample size. Gene B above has the smaller effect and the far smaller p-value. A p-value is not a measure of the size or importance of an effect.[^asa]

> [!warning] "Rank genes by fold change alone"
> A 10-fold change between 1 and 10 reads is mostly counting noise (the null SD of the raw log2 fold change is twice as large at 2 reads as at 2,000). Read both axes, or rank by shrunken fold changes.[^love]

> [!warning] "An odds ratio of 2 means twice the risk"
> Only when the outcome is rare. With a baseline risk of 30 %, OR = 2 corresponds to a relative risk of 1.54.

> [!warning] "Cohen's 'small' means biologically unimportant"
> The labels are conventions from behavioural science.[^cohen] Whether an effect matters is a biological or clinical judgement made in the unit of the measurement.

## Exercises

> [!question] Exercise 1 (L2)
> In a cohort, 30 of 100 carriers and 15 of 100 non-carriers develop a disease. Compute the risk difference, the relative risk and the odds ratio. Why do RR and OR differ here?

> [!success]- Solution
> Risk difference $0.30 - 0.15 = 0.15$; RR $= 2$; OR $= (30/70)/(15/85) = 2.43$. The outcome is common (15 to 30 %), so the odds ratio exaggerates the relative risk; they agree only for rare outcomes.

> [!question] Exercise 2 (L2, Python)
> The invented table of [[Contingency Table]] has 4 carriers and 2 non-carriers among cases, 1 and 5 among controls (OR = 10). Using `odds_ratio_ci`, compute Woolf's 95 % interval and interpret it.

> [!success]- Solution
> `odds_ratio_ci(4, 2, 1, 5)` gives `(10.0, 0.65, 154.4)`. The point estimate is large, but with 12 people the data are compatible with no association at all (OR < 1 lies in the interval) and with an enormous one. (With cells this small the Woolf interval is itself approximate; an exact interval comes from [[Fisher's Exact Test]].)

> [!question] Exercise 3 (L3)
> Two groups differ by $d = 0.2$. Using $t = d\sqrt{n/2}$ and the $t$ distribution with $2n - 2$ degrees of freedom, compute the two-sided p-value for $n = 20$, 200 and 2,000 per group. What does this say about reading p-values from large omics cohorts?

> [!success]- Solution
> ```python
> for n in (20, 200, 2000):
>     t = 0.2 * math.sqrt(n / 2)
>     print(n, round(t, 2), f"{2 * stats.t.sf(t, 2 * n - 2):.1e}")
> # 20 0.63 5.3e-01
> # 200 2.0 4.6e-02
> # 2000 6.32 2.8e-10
> ```
> The same small effect goes from invisible to "highly significant" as the sample grows. In large cohorts a p-value says almost nothing about importance; the effect size and its interval do.

> [!question] Exercise 4 (L3, Python)
> Show by simulation that for two normal groups with equal SD, $P(Y > X) = \Phi(d/\sqrt 2)$, for $d = 0.2$, 0.5 and 1. Why is this quantity a useful effect size for single-cell markers?

> [!success]- Solution
> ```python
> rng = np.random.default_rng(5)
> for dd in (0.2, 0.5, 1.0):
>     x, y = rng.normal(0, 1, 200_000), rng.normal(dd, 1, 200_000)
>     print(dd, round(np.mean(y > x), 3), round(Z.cdf(dd / math.sqrt(2)), 3))
> # 0.2 0.555 0.556
> # 0.5 0.638 0.638
> # 1.0 0.758 0.76
> ```
> Even a "large" $d = 1$ means that a random treated value beats a random control only 76 % of the time. $P(Y > X)$ needs no normality: it is estimated by the Mann-Whitney $U/(n_1 n_2)$, the AUC of using the gene to separate two clusters, which makes it a natural size for marker genes ([[Wilcoxon Rank-Sum Test]]).

## Mastery checklist

- [ ] 1 Recognized: I can define an effect size and name the ones used for means, expression ratios, risks and associations.
- [ ] 2 Understood: I can explain why a p-value is not an effect size, why fold changes are read on the log scale and why OR differs from RR for common outcomes.
- [ ] 3 Practiced: I can compute $d$, log fold changes, odds ratios with Woolf intervals and risks from odds ratios in Python.
- [ ] 4 Applied: on a real differential expression or association result, I read both axes of the volcano plot and report effect sizes with intervals.
- [ ] 5 Explained: I can teach why noisy genes have exaggerated fold changes, why standardized effects depend on the design and why significance filters inflate reported effects.

## References

[^cohen]: [[Cohen 1992 - A Power Primer]], *Psychological Bulletin* 112(1):155-159: effect-size indexes, $d$ for two means, conventions 0.2, 0.5 and 0.8, effect sizes in power analysis.
[^asa]: [[Wasserstein 2016 - The ASA Statement on p-Values]], *The American Statistician* 70(2):129-133: principle 5 (a p-value does not measure the size of an effect or its importance) and confidence intervals as a complement.
[^clarke]: [[Clarke 2011 - Basic Statistical Analysis in Genetic Case-Control Studies]], *Nature Protocols* 6(2):121-133: odds ratios as measures of association in case-control studies.
[^love]: [[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]], *Genome Biology* 15:550: shrinkage (moderated) estimation of fold changes across genes.
