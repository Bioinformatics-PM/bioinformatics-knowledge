---
aliases:
  - Cov(X, Y)
  - Covariance of Random Variables
  - Correlation of Random Variables
  - Correlation Coefficient (Population)
  - Covariance (probabilités)
tags:
  - type/concept
  - domain/statistics
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Joint Distribution]]"
  - "[[Expected Value]]"
  - "[[Variance]]"
  - "[[Independence (Probability)]]"
  - "[[Correlation]]"
related:
  - "[[Covariance Matrix]]"
  - "[[Multinomial Distribution]]"
  - "[[Linkage Disequilibrium]]"
  - "[[Gene Co-Expression Network]]"
  - "[[Principal Component Analysis]]"
  - "[[Multivariate Normal Distribution]]"
  - "[[Conditional Expectation]]"
  - "[[Mutual Information]]"
  - "[[Rank Correlation]]"
  - "[[Batch Effect]]"
  - "[[Confounding]]"
  - "[[Law of Large Numbers]]"
projects: []
sources:
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[MIT 18.05 - Introduction to Probability and Statistics]]"
  - "[[Stuart 2003 - A Gene-Coexpression Network]]"
  - "[[Principles of Population Genetics (Hartl)]]"
---

# Covariance

> [!abstract]
> Covariance measures whether two random quantities tend to be above their means at the same time (positive), in opposition (negative), or neither; scaled to lie between −1 and 1 it becomes the correlation, the basis of gene co-expression, linkage disequilibrium and the variance of any sum.

## Definition

For random variables $X$ and $Y$ with means $\mu_X$ and $\mu_Y$,

$$\operatorname{Cov}(X, Y) = E\big[(X - \mu_X)(Y - \mu_Y)\big] = E[XY] - E[X]\,E[Y],$$

and the **correlation** is $\operatorname{Corr}(X, Y) = \rho = \dfrac{\operatorname{Cov}(X, Y)}{\sigma_X\,\sigma_Y}$, which always lies in $[-1, 1]$. $\operatorname{Cov}(X, X) = \operatorname{Var}(X)$. Independent variables have covariance 0, but zero covariance does not imply independence.[^blitz7][^1805-7] For the descriptive version computed from paired data, $r$, see [[Correlation]].

> [!tip] In plain words
> Multiply how far $X$ is from its mean by how far $Y$ is from its own: positive when both are on the same side, negative otherwise. Then average. The shortcut gives the same number: the average product minus the product of the averages.

## Why it matters

- **Co-expression.** Genes whose expression levels rise and fall together across samples have a positive correlation; Stuart and colleagues linked gene pairs co-expressed across 3,182 microarrays from humans, flies, worms and yeast and found 22,163 such relationships conserved across evolution, which they used as evidence of shared function ([[Gene Co-Expression Network]]).[^stuart]
- **Variance of sums and differences.** A pathway score summing several genes, a difference between tumour and matched normal, a count over overlapping windows: their variance needs every pairwise covariance ([[Variance]]).[^blitz7]
- **Linkage disequilibrium.** For the allele indicators carried by a random haplotype at two loci, the covariance is exactly the disequilibrium coefficient $D$, and the squared correlation $r^2$ is a standard measure of disequilibrium ([[Linkage Disequilibrium]]).[^hartl]
- **Many variables.** The covariances of all pairs of genes form the [[Covariance Matrix]], the object that [[Principal Component Analysis]] and the [[Multivariate Normal Distribution]] work with.

## Core (L2)

### A covariance from a joint distribution

Take the invented haplotype table of [[Joint Distribution]] and let $X = 1$ if a random haplotype carries `A`, $Y = 1$ if it carries `B`. Then $E[X] = 0.5$, $E[Y] = 0.6$ and $E[XY] = P(AB) = 0.40$, so

$$\operatorname{Cov}(X, Y) = 0.40 - 0.5 \times 0.6 = 0.10 = D, \qquad \rho = \frac{0.10}{\sqrt{0.5 \times 0.5 \times 0.6 \times 0.4}} = 0.408,$$

using the Bernoulli variances $p(1-p)$ ([[Bernoulli Distribution]]). In general $\operatorname{Cov}(I_A, I_B) = P(A \cap B) - P(A)P(B)$ for indicators: covariance is the departure of a joint probability from the product of the marginals.

> [!tip] In plain words
> If the two alleles were unrelated, they would be found together with chance $0.5 \times 0.6 = 0.30$. They are together 0.40 of the time, so the excess is 0.10. Dividing by the two standard deviations puts it on a scale from $-1$ to 1.

### Rules

| Rule | Formula |
|---|---|
| Symmetry | $\operatorname{Cov}(X, Y) = \operatorname{Cov}(Y, X)$ |
| Constants do not covary | $\operatorname{Cov}(X, c) = 0$ |
| Scaling and shifting | $\operatorname{Cov}(aX + b,\ cY + d) = ac\,\operatorname{Cov}(X, Y)$ |
| Additivity in each argument | $\operatorname{Cov}(X + Y, Z) = \operatorname{Cov}(X, Z) + \operatorname{Cov}(Y, Z)$ |
| Independence | $X, Y$ independent $\Rightarrow \operatorname{Cov}(X, Y) = 0$ |

All follow from the definition and linearity of expectation ([[Expected Value]]); covariance is bilinear, like a dot product.[^blitz7] Correlation is unchanged by shifting either variable and by multiplying it by a positive constant: it does not depend on units, and changing log base or library-size scaling factor leaves it intact.

### Variance of a sum

Expanding $(X + Y - \mu_X - \mu_Y)^2$:

$$\operatorname{Var}(X \pm Y) = \operatorname{Var}(X) + \operatorname{Var}(Y) \pm 2\operatorname{Cov}(X, Y), \qquad \operatorname{Var}\Big(\sum_i X_i\Big) = \sum_i \operatorname{Var}(X_i) + 2\sum_{i<j}\operatorname{Cov}(X_i, X_j).$$

> [!tip] In plain words
> With variances 4 and 9 and a covariance of 2, the sum has variance $4 + 9 + 4 = 17$ and the difference $4 + 9 - 4 = 9$. For many variables, add all the variances, then twice the covariance of each pair.

Positive covariance inflates the variance of a sum and deflates that of a difference.[^blitz7][^1805-7] This is why paired designs work: a tumour and its matched normal tissue share the patient's background, so their measurements covary, and the difference between them is much less variable than the difference between unrelated samples (Exercise 4). The same formula gave the exact variance of overlapping k-mer counts in [[Variance]].

### Correlation: covariance without units

![[covariance-correlation-scatter.svg]]

- $\rho = \pm 1$ exactly when $Y = aX + b$ with $a \ne 0$ (sign of $a$); $\rho = 0$ means no **linear** trend.[^blitz7]
- The size of a covariance depends on units (a covariance of 0.62 between two log-expression profiles means nothing by itself); the correlation does not.
- The fourth panel is dependent but uncorrelated: $Y$ is a function of $X$, yet the linear trend is zero (Advanced).

Sample estimates of $\rho$, their pitfalls (outliers, Anscombe's quartet) and rank-based alternatives belong to [[Correlation]] and [[Rank Correlation]].

## Advanced (L3)

### Uncorrelated does not mean independent

If $X$ is symmetric about 0 and $Y = X^2$, then $\operatorname{Cov}(X, Y) = E[X^3] - E[X]E[X^2] = 0$, although $Y$ is completely determined by $X$.[^blitz7] A gene that responds to both low and high levels of a regulator, but not to intermediate ones, can have zero correlation with it. Co-expression screens based on correlation miss such pairs; [[Mutual Information]] or rank and nonlinear measures detect them. The converse direction does hold for one family: jointly normal variables are independent when uncorrelated ([[Multivariate Normal Distribution]]).

### Confounders create covariance

Conditioning on a third variable $Z$ splits a covariance into a within-group and a between-group part, the **law of total covariance**:

$$\operatorname{Cov}(X, Y) = E\big[\operatorname{Cov}(X, Y \mid Z)\big] + \operatorname{Cov}\big(E[X \mid Z],\ E[Y \mid Z]\big).$$

> [!tip] In plain words
> First part: inside each group, how $X$ and $Y$ move together, averaged over the groups. Second part: whether the groups with a high average of $X$ also have a high average of $Y$. The two parts can have opposite signs, and the total mixes them.

Two genes that are independent within each tissue, but both higher in one tissue, are strongly correlated in a data set that mixes tissues (Worked example). The same happens with batches, sex, or cell-type composition: a co-expression network built without accounting for them partly shows these groupings rather than regulation ([[Confounding]], [[Batch Effect]], [[Conditional Expectation]]).

### Closed data: proportions covary negatively

If $P_1, \dots, P_k$ are proportions summing to 1 (relative abundances of taxa, fractions of reads per transcript), then for each $i$, $\sum_j \operatorname{Cov}(P_i, P_j) = \operatorname{Cov}(P_i, 1) = 0$, so $\operatorname{Var}(P_i) = -\sum_{j \ne i}\operatorname{Cov}(P_i, P_j)$: the covariances are negative on average, whatever the biology. Multinomial counts show the same constraint, $\operatorname{Cov}(N_i, N_j) = -np_ip_j$ ([[Multinomial Distribution]]). Correlations between relative abundances can therefore appear between quantities whose absolute amounts are independent (Exercise 6).

## Mathematical representation

- **Shortcut.** $E[(X - \mu_X)(Y - \mu_Y)] = E[XY] - \mu_X E[Y] - \mu_Y E[X] + \mu_X\mu_Y = E[XY] - \mu_X\mu_Y$.
- **Independence.** If $X, Y$ are independent, $E[XY] = E[X]E[Y]$ ([[Joint Distribution]]), hence $\operatorname{Cov} = 0$.
- **Bounds.** With standardized $\tilde X = (X - \mu_X)/\sigma_X$ and $\tilde Y$, $0 \le \operatorname{Var}(\tilde X \pm \tilde Y) = 2 \pm 2\rho$, so $-1 \le \rho \le 1$; equality means $\tilde X \pm \tilde Y$ is constant, a linear relation.[^blitz7]
- **Bilinearity.** $\operatorname{Cov}\big(\sum_i a_iX_i, \sum_j b_jY_j\big) = \sum_i\sum_j a_ib_j\operatorname{Cov}(X_i, Y_j)$. In matrix form, $\operatorname{Var}(a^\top X) = a^\top\Sigma a$ with $\Sigma_{ij} = \operatorname{Cov}(X_i, X_j)$ ([[Covariance Matrix]]).
- **Equicorrelated mean.** If $X_1, \dots, X_n$ have variance $\sigma^2$ and pairwise correlation $\rho$, then $\operatorname{Var}(\bar X) = \frac{\sigma^2}{n}\big[1 + (n-1)\rho\big] \to \rho\sigma^2$ as $n \to \infty$ (Exercise 5, [[Law of Large Numbers]]).
- **Law of total covariance.** Write $X - \mu_X = (X - E[X\mid Z]) + (E[X\mid Z] - \mu_X)$ and the same for $Y$, multiply and take expectations; the cross terms vanish because $E\big[X - E[X \mid Z] \mid Z\big] = 0$.
- **Sample covariance.** $s_{XY} = \frac{1}{n-1}\sum_i (x_i - \bar x)(y_i - \bar y)$ is unbiased for $\operatorname{Cov}(X, Y)$ ([[Estimator]]).

## Computational representation

```python
import math
import statistics

# 1. From a joint PMF: allele indicators on a random haplotype (invented frequencies, as in Joint Distribution)
hap = {(1, 1): 0.40, (1, 0): 0.10, (0, 1): 0.20, (0, 0): 0.30}   # (carries A, carries B)
EX = sum(x * p for (x, y), p in hap.items())
EY = sum(y * p for (x, y), p in hap.items())
EXY = sum(x * y * p for (x, y), p in hap.items())
cov = EXY - EX * EY
corr = cov / math.sqrt(EX * (1 - EX) * EY * (1 - EY))     # Bernoulli variances p(1 - p)
print(f"E[X] {EX:.2f}, E[Y] {EY:.2f}, E[XY] {EXY:.2f} -> Cov = {cov:.2f} (= D), Corr = {corr:.4f}, r^2 = {corr**2:.4f}")

# 2. From data: invented log-expression of two genes in 8 samples
g1 = [5.1, 6.3, 4.8, 7.2, 6.0, 5.5, 6.8, 4.9]
g2 = [3.0, 3.9, 2.7, 4.6, 3.5, 3.4, 4.1, 2.6]
n = len(g1)
m1, m2 = sum(g1) / n, sum(g2) / n
s12 = sum((a - m1) * (b - m2) for a, b in zip(g1, g2)) / (n - 1)
print(f"by hand: cov {s12:.4f} | statistics.covariance {statistics.covariance(g1, g2):.4f} | correlation {statistics.correlation(g1, g2):.4f}")
import numpy as np
print("numpy.cov:", np.cov(g1, g2).round(4).tolist(), "| corrcoef:", round(float(np.corrcoef(g1, g2)[0, 1]), 4))
```

```text
E[X] 0.50, E[Y] 0.60, E[XY] 0.40 -> Cov = 0.10 (= D), Corr = 0.4082, r^2 = 0.1667
by hand: cov 0.6193 | statistics.covariance 0.6193 | correlation 0.9853
numpy.cov: [[0.805, 0.6193], [0.6193, 0.4907]] | corrcoef: 0.9853
```

`statistics.covariance` and `numpy.cov` divide by $n - 1$; `numpy.cov` returns the $2 \times 2$ covariance matrix, with the variances on the diagonal.

## Worked example

> [!example] Two genes correlated only through tissue
> A data set mixes two tissues, 30 % of samples from tissue 1 (invented). Genes X and Y are independent within each tissue (SD 1), with mean log-expression (8, 10) in tissue 1 and (4, 4) in tissue 0. Continuing the code above:
>
> ```python
> import random
>
> rng = random.Random(12)
> pi = 0.3                                           # fraction of samples from tissue 1 (invented)
> means = {1: (8.0, 10.0), 0: (4.0, 4.0)}            # mean log-expression of genes X and Y in each tissue
> data = []
> for _ in range(20_000):
>     z = 1 if rng.random() < pi else 0
>     data.append((z, rng.gauss(means[z][0], 1.0), rng.gauss(means[z][1], 1.0)))   # independent given the tissue
> xs, ys = [d[1] for d in data], [d[2] for d in data]
> print(f"all samples: cov {statistics.covariance(xs, ys):.3f}, corr {statistics.correlation(xs, ys):.3f}")
> for z in (0, 1):
>     sx, sy = [d[1] for d in data if d[0] == z], [d[2] for d in data if d[0] == z]
>     print(f"tissue {z} only ({len(sx)} samples): corr {statistics.correlation(sx, sy):.3f}")
> between = pi * (1 - pi) * (8 - 4) * (10 - 4)       # Cov(E[X|Z], E[Y|Z]); E[Cov(X, Y | Z)] = 0
> vx, vy = 1 + pi * (1 - pi) * 16, 1 + pi * (1 - pi) * 36
> print(f"law of total covariance: cov {between:.3f}, corr {between / math.sqrt(vx * vy):.3f}")
> ```
>
> ```text
> all samples: cov 5.065, corr 0.826
> tissue 0 only (13963 samples): corr -0.016
> tissue 1 only (6037 samples): corr -0.008
> law of total covariance: cov 5.040, corr 0.825
> ```
>
> 1. **Within tissues.** The correlations are zero up to sampling noise: no co-regulation.
> 2. **Pooled.** The correlation is 0.83, as strong as a genuine co-expression signal.
> 3. **Explanation.** The within-tissue covariance is 0; the between-tissue term is $\pi(1-\pi)\,\Delta_X\Delta_Y = 0.21 \times 4 \times 6 = 5.04$, and the variances $1 + 0.21 \times 16 = 4.36$ and $1 + 0.21 \times 36 = 8.56$ give $\rho = 5.04/\sqrt{4.36 \times 8.56} = 0.825$.
> 4. **Lesson.** Compute co-expression within groups, or after regressing out known groupings, before reading it as regulation.

## Common misconceptions

> [!warning] "Zero correlation means no relationship"
> It means no linear trend. $Y = X^2$ with symmetric $X$ is uncorrelated and fully dependent (the fourth panel of the figure). Only for jointly normal variables does zero correlation imply independence.

> [!warning] "A big covariance means a strong relationship"
> Covariance carries the units of both variables: rescaling counts per million to counts per billion multiplies it by 1,000. Compare correlations, or covariances of standardized variables.

> [!warning] "Variances always add"
> $\operatorname{Var}(X + Y) = \operatorname{Var}(X) + \operatorname{Var}(Y)$ only when the covariance is zero. Summing correlated genes into a score, or averaging replicates that share a batch, gives more variance than the independent formula predicts (Exercises 2 and 5).

## Exercises

> [!question] Exercise 1 (L2)
> Invented haplotype frequencies are `AB` 0.45, `Ab` 0.05, `aB` 0.15, `ab` 0.35. With $X$ and $Y$ the indicators of `A` and `B` on a random haplotype, compute $\operatorname{Cov}(X, Y)$, $\rho$ and $r^2$.

> [!success]- Solution
> $E[X] = 0.5$, $E[Y] = 0.6$, $E[XY] = 0.45$, so $\operatorname{Cov} = 0.45 - 0.30 = 0.15 = D$. $\rho = 0.15/\sqrt{0.25 \times 0.24} = 0.612$, $r^2 = 0.375$: the allele at one locus predicts 37.5 % of the variance of the indicator at the other.

> [!question] Exercise 2 (L2)
> Two genes have log-expression SDs 2 and 3 and correlation 0.5. Give the SD of their sum (a two-gene pathway score) and of their difference. What would they be if the genes were uncorrelated?

> [!success]- Solution
> $\operatorname{Cov} = 0.5 \times 2 \times 3 = 3$. $\operatorname{Var}(X + Y) = 4 + 9 + 6 = 19$, SD 4.36; $\operatorname{Var}(X - Y) = 13 - 6 = 7$, SD 2.65. Uncorrelated: both variances 13, SD 3.61. Positive correlation widens sums and narrows differences.

> [!question] Exercise 3 (L2)
> Let $X$ be uniform on $\{-1, 0, 1\}$ and $Y = X^2$. Show that $\operatorname{Cov}(X, Y) = 0$ and that $X$ and $Y$ are dependent.

> [!success]- Solution
> $E[X] = 0$ and $E[XY] = E[X^3] = (-1 + 0 + 1)/3 = 0$, so $\operatorname{Cov} = 0$. But $P(Y = 0) = 1/3$ while $P(Y = 0 \mid X = 0) = 1$: the joint does not factorize.

> [!question] Exercise 4 (L3)
> A marker is measured in tumour and matched normal tissue from the same patients; each measurement has SD 1.2 and the two are correlated with $\rho = 0.6$ within a patient (invented). Compare the SD of the tumour-normal difference with that of a difference between unrelated samples, and say what it implies for sample size.

> [!success]- Solution
> Paired: $\operatorname{Var}(T - N) = 2\sigma^2(1 - \rho) = 2 \times 1.44 \times 0.4 = 1.152$, SD 1.07. Unpaired: $2\sigma^2 = 2.88$, SD 1.70. The variance ratio is 2.5: to reach the same precision, an unpaired design needs about 2.5 times as many patients. This is the gain that a [[Paired Design]] and the paired [[Student's t-Test]] exploit.

> [!question] Exercise 5 (L3)
> Technical replicates share a batch effect, so any two of them have correlation $\rho = 0.3$. With variance $\sigma^2$ per replicate, compute $\operatorname{Var}(\bar X)/\sigma^2$ for $n = 1, 3, 10, 100$ and its limit. What does this say about adding replicates?

> [!success]- Solution
> $\operatorname{Var}(\bar X)/\sigma^2 = [1 + (n-1)\rho]/n$: 1, 0.533, 0.370, 0.307, tending to $\rho = 0.3$. Beyond a few replicates the variance stops falling: the shared batch effect is averaged only once, however many replicates share it. Independent replicates (new batches, new biological samples) would give $1/n$ ([[Law of Large Numbers]], [[Experimental Design]]).

> [!question] Exercise 6 (L3, Python)
> Continuing the code above, simulate independent absolute abundances of three taxa ($\mathrm{Gamma}(4, 1)$ each, invented), convert them to relative abundances, and compare correlations before and after. Check that $\operatorname{Var}(P_1) + \operatorname{Cov}(P_1, P_2) + \operatorname{Cov}(P_1, P_3) = 0$.

> [!success]- Solution
> ```python
> rng = random.Random(61)
> rows = []
> for _ in range(50_000):
>     a = [rng.gammavariate(4.0, 1.0) for _ in range(3)]   # independent absolute abundances of 3 taxa
>     t = sum(a)
>     rows.append((a, [x / t for x in a]))
> ab = list(zip(*[r[0] for r in rows]))
> pr = list(zip(*[r[1] for r in rows]))
> print(f"absolute abundances: corr(1, 2) {statistics.correlation(ab[0], ab[1]):+.3f} | proportions: corr(1, 2) {statistics.correlation(pr[0], pr[1]):+.3f}, corr(1, 3) {statistics.correlation(pr[0], pr[2]):+.3f}")
> c = [statistics.covariance(pr[0], pr[j]) for j in range(3)]
> print(f"Var(P1) + Cov(P1, P2) + Cov(P1, P3) = {sum(c):.2e}")
> ```
>
> ```text
> absolute abundances: corr(1, 2) -0.001 | proportions: corr(1, 2) -0.501, corr(1, 3) -0.502
> Var(P1) + Cov(P1, P2) + Cov(P1, P3) = 1.73e-18
> ```
>
> Independent absolute amounts become correlated at $-0.5$ once divided by their total: with three equal parts, $\operatorname{Var}(P_1) = -2\operatorname{Cov}(P_1, P_2)$ forces $\rho = -1/2$. The identity holds to rounding error. Correlations computed on relative abundances need methods designed for compositional data.

## Mastery checklist

- [ ] 1 Recognized: I can write $\operatorname{Cov}(X, Y) = E[XY] - E[X]E[Y]$, the correlation, and the variance of a sum.
- [ ] 2 Understood: I can explain the sign of a covariance, why independence implies zero covariance but not the converse, and why $D$ is a covariance.
- [ ] 3 Practiced: I can compute covariances from joint tables and from data by hand, with `statistics` and with NumPy, and derive variances of sums, differences and correlated means.
- [ ] 4 Applied: on a real expression matrix, I computed gene-gene correlations within and across groups and checked whether a known covariate explained them.
- [ ] 5 Explained: I can teach how confounders, compositional closure and nonlinearity distort correlation, and how covariances assemble into the covariance matrix.

## References

[^blitz7]: [[Introduction to Probability (Blitzstein)]], 2nd ed., ch. 7 "Joint Distributions" (covariance and correlation: definition, properties, variance of a sum, correlation bounds; independence implies zero covariance but not conversely).
[^1805-7]: [[MIT 18.05 - Introduction to Probability and Statistics]], Spring 2022, class 7 "Joint Distributions, Independence, Covariance and Correlation".
[^stuart]: [[Stuart 2003 - A Gene-Coexpression Network]], *Science* 302(5643):249: coexpressed gene pairs across 3,182 DNA microarrays from humans, flies, worms and yeast; 22,163 coexpression relationships conserved across evolution.
[^hartl]: [[Principles of Population Genetics (Hartl)]], 4th ed., material on linkage disequilibrium ($D$ and its standardized measures).
