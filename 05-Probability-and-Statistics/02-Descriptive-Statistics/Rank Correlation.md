---
aliases:
  - Spearman Correlation
  - Spearman's rho
  - Kendall's tau
  - Kendall Correlation
  - Corrélation de rang
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Correlation]]"
  - "[[Scatter Plot]]"
  - "[[Outlier]]"
  - "[[Quantile]]"
related:
  - "[[Nonparametric Statistics]]"
  - "[[Permutation Test]]"
  - "[[Gene Co-Expression Network]]"
  - "[[Data Transformation]]"
  - "[[Wilcoxon Rank-Sum Test]]"
  - "[[Multivariate Normal Distribution]]"
  - "[[Single-Cell RNA Sequencing]]"
projects: []
sources:
  - "[[Spearman 1904 - The Proof and Measurement of Association Between Two Things]]"
  - "[[Kendall 1938 - A New Measure of Rank Correlation]]"
  - "[[HarvardX PH525x - Data Analysis for the Life Sciences]]"
  - "[[Modern Statistics for Modern Biology (Holmes)]]"
---

# Rank Correlation

> [!abstract]
> Rank correlations measure how consistently two variables move in the same direction, using only the order of the values: Spearman's $\rho$ is Pearson's correlation of the ranks, Kendall's $\tau$ compares every pair of observations, and both shrug off outliers and curved but monotone relations that mislead Pearson's $r$.

## Definition

Replace each variable's values by their **ranks** (1 for the smallest; tied values share the mean of their positions). **Spearman's rank correlation** $\rho_s$ is [[Correlation|Pearson's correlation]] of the two rank vectors.[^spearman][^ph525] **Kendall's tau** compares all $\binom{n}{2}$ pairs of observations: a pair is **concordant** if both variables order it the same way and **discordant** if they order it oppositely, and

$$\tau_a = \frac{C - D}{n(n-1)/2},$$

with $C$ and $D$ the numbers of concordant and discordant pairs.[^kendall] Both lie between −1 and +1 and reach ±1 exactly when one variable is a strictly monotone function of the other.

> [!tip] In plain words
> Score every pair of observations: $+1$ if both variables agree on which one is larger, $-1$ if they disagree. The average score is $\tau_a$. With 4 observations there are 6 pairs; 5 agreements and 1 disagreement give $4/6$, about 0.67.

## Why it matters

- **Robust co-expression.** Gene pairs in a [[Gene Co-Expression Network]] are often related nonlinearly (a target saturates as its regulator rises) and expression data carry outlier samples. Rank correlations measure monotone association and resist outliers, which can create a high Pearson correlation from unrelated data.[^ph525]
- **No scale decision.** Ranks do not change under any increasing transformation, so $\rho_s$ and $\tau$ are the same on raw counts, $\log(x + 1)$ or a variance-stabilized scale ([[Data Transformation]]): one fewer analysis choice.[^ph525]
- **Rankings as data.** Gene lists ordered by fold change or p-value in two studies, or the ranking of variants by two scoring tools, are compared by rank correlation.
- **The family of rank methods.** The same idea, ranks instead of values, gives the [[Wilcoxon Rank-Sum Test]] and the rest of [[Nonparametric Statistics]].

## Core (L2)

![[rank-correlation-values-vs-ranks.svg]]

**From values to ranks.** In panel A, 30 invented cells show a target gene that saturates as its regulator rises, plus one outlier cell. Pearson's $r$ drops from 0.94 to 0.49 because of that single point; Spearman's $\rho_s$ goes from 0.96 to 0.78 and Kendall's $\tau$ from 0.85 to 0.73 (code below). On ranks (panel B), the saturating curve becomes a straight band, since only the order matters, and the outlier is just one more cell at rank 31: however extreme its value, it cannot pull harder than an extreme rank.

**Spearman by formula.** Without ties, with $d_i$ the difference between the two ranks of observation $i$,

$$\rho_s = 1 - \frac{6 \sum_i d_i^2}{n(n^2 - 1)},$$

a shortcut that gives the same value as Pearson's $r$ on the ranks (derived in Mathematical representation). With ties, compute Pearson's $r$ on the midranks instead.

> [!tip] In plain words
> Identical rankings have only zero differences, so the result is 1. The larger the differences, the lower it goes, down to $-1$ when one ranking is the exact reverse of the other. Ranks 1, 2, 3 against 1, 3, 2 give 0.5.

**Kendall's meaning.** For a random pair of observations, $\tau_a = P(\text{concordant}) - P(\text{discordant})$. With no ties, $\tau = 0.6$ means that a random pair of samples is ordered the same way by both genes 80 % of the time and oppositely 20 % of the time: a probability statement that Pearson's $r$ cannot offer.

**Ties.** With ties, $\tau_a$ cannot reach ±1. The tie-corrected $\tau_b$ divides by $\sqrt{(n_0 - T_x)(n_0 - T_y)}$, where $n_0 = n(n-1)/2$ and $T_x$, $T_y$ count the pairs tied in $x$ or in $y$; it equals $\tau_a$ without ties and is SciPy's default (Computational representation).

**Spearman and Kendall are not interchangeable.** For the same data $|\tau|$ is usually smaller than $|\rho_s|$: in panel A, 0.73 against 0.78; for jointly normal variables with $\rho = 0.5$, about 0.33 against 0.48 (Advanced). Compare a $\tau$ only with another $\tau$.

**Bio: what ranks cannot rescue.** Ranks fix outliers and monotone curves, not everything:

- A non-monotone relation (expression peaking at intermediate levels of a regulator) gives $\rho_s \approx 0$ just as it gives $r \approx 0$. Plot first ([[Scatter Plot]]).
- **Massive ties.** In sparse single-cell data, many cells record 0 for both genes. Those cells share the lowest rank in both variables and push $\rho_s$ up even when the genes are unrelated: in the invented example below, two independent genes get $\rho_s = 0.47$ over all cells and $-0.06$ among the cells expressing both. The correlation then measures **co-detection** (often driven by sequencing depth), not co-expression.
- Confounding: a batch or cell-type mixture shifts both genes together and creates rank correlation just as it creates Pearson correlation ([[Correlation#Advanced (L3)]]).

## Advanced (L3)

**Testing $H_0$: no association.** Under independence, every assignment of the $y$-ranks to the $x$-ranks is equally likely, so the exact null distribution is obtained by enumerating, or sampling, permutations ([[Permutation Test]]). Without ties the null distributions have mean 0 and variances

$$\operatorname{Var}(\rho_s) = \frac{1}{n - 1}, \qquad \operatorname{Var}(\tau) = \frac{2(2n + 5)}{9n(n - 1)},$$

both checked exactly for $n = 5$ in Exercise 4. For large $n$, $\rho_s\sqrt{n-1}$ and $\tau / \sqrt{\operatorname{Var}(\tau)}$ are approximately standard normal. With $n = 5$ the smallest attainable one-sided p-value for $\rho_s = 1$ is $1/120$, and $\rho_s = 0.9$ gives $5/120 = 0.042$: rank tests on very few samples have coarse p-values.

> [!tip] In plain words
> Even with no association, a small sample rarely gives exactly 0. These variances say how far from 0 chance alone usually takes the result. With 26 observations, the standard deviation of $\rho_s$ is 0.2, so a value of 0.3 would not be surprising.

**Relation to Pearson under normality.** Take two independent draws $(X_1, Y_1)$, $(X_2, Y_2)$ from a bivariate normal with correlation $\rho$ ([[Multivariate Normal Distribution]]). The differences $(U, V) = (X_1 - X_2, Y_1 - Y_2)$ are bivariate normal with the same correlation, and the pair is concordant when $U$ and $V$ have the same sign. Writing $V = \rho U' + \sqrt{1 - \rho^2}\, W$ with $U'$, $W$ independent standard normal (after scaling), the direction of $(U', W)$ is uniform on the circle, and the two half-planes $\{U > 0\}$ and $\{V > 0\}$ meet at an angle whose measure gives $P(UV > 0) = \frac12 + \frac{1}{\pi}\arcsin\rho$. Hence

$$\tau = 2P(UV > 0) - 1 = \frac{2}{\pi}\arcsin\rho,$$

> [!tip] In plain words
> For bell-shaped data in two dimensions, $\tau$ and $\rho$ are tied by this curve; the arcsine is the angle whose sine is $\rho$. They agree at $-1$, 0 and 1. In between, $\tau$ stays closer to 0: for $\rho = 0.8$ it is 0.59.

0.333 for $\rho = 0.5$, matched by simulation (0.333 on 200,000 draws, Computational representation). Under normality, $\tau$ is thus a fixed function of $\rho$: the rank coefficient adds robustness, not new information.

**Computation at genome scale.** Spearman needs one sort per variable, $O(n \log n)$. For a co-expression matrix of $G$ genes, rank each gene once and compute Pearson's correlation matrix of the ranks: the $G \times G$ Spearman matrix costs the same as the Pearson one. Kendall's naive count is $O(n^2)$ per pair of genes; after sorting by $x$, the discordant pairs are the inversions of the $y$ sequence, which a merge sort counts in $O(n \log n)$.

**Choosing.** Kendall's $\tau$ has the clearer probabilistic meaning; Spearman's $\rho_s$ is cheaper for large matrices and closer in value to Pearson's $r$. For bulk co-expression, Pearson's $r$ is computed on log or variance-stabilized expression;[^msmb] computing a rank correlation alongside it is a cheap check, since disagreements point to outliers or curvature worth a plot.

## Mathematical representation

- Ranks $R_i$ of $x_i$ and $S_i$ of $y_i$ in $\{1, \dots, n\}$ (midranks for ties). $\rho_s = \operatorname{corr}(R, S)$.
- Without ties, $\bar R = \bar S = \frac{n+1}{2}$ and $\sum_i (R_i - \bar R)^2 = \frac{n(n^2 - 1)}{12}$. With $d_i = R_i - S_i$, $\sum_i d_i^2 = \sum (R_i - \bar R)^2 + \sum (S_i - \bar S)^2 - 2\sum (R_i - \bar R)(S_i - \bar S)$, so
$$\rho_s = \frac{\sum (R_i - \bar R)(S_i - \bar S)}{n(n^2-1)/12} = 1 - \frac{6\sum_i d_i^2}{n(n^2 - 1)}.$$
  > [!tip] In plain words
  > The first form is Pearson's correlation computed on ranks. Without ties, the ranks are always the numbers from 1 to $n$, so their spread is known in advance. All that remains to measure is how much the two rankings differ, which the $d_i$ do.
- Pairs $(i, j)$, $i < j$: $s_{ij} = \operatorname{sign}(x_i - x_j)\operatorname{sign}(y_i - y_j)$; $C = \#\{s_{ij} = 1\}$, $D = \#\{s_{ij} = -1\}$; $\tau_a = \frac{C - D}{n_0}$, $\tau_b = \frac{C - D}{\sqrt{(n_0 - T_x)(n_0 - T_y)}}$, $n_0 = \binom n2$.
- Invariance: for strictly increasing $g$, $h$, the ranks of $g(x_i)$ and $h(y_i)$ equal those of $x_i$ and $y_i$, so $\rho_s$ and $\tau$ are unchanged.
- Bivariate normal: $\tau = \frac{2}{\pi}\arcsin \rho$.

## Computational representation

By hand, then checked against SciPy (`scipy.stats.spearmanr`, `kendalltau`):

```python
import math
import random
from itertools import combinations
from statistics import correlation


def ranks(v):
    """1-based ranks; tied values share the mean of their positions (midranks)."""
    order = sorted(range(len(v)), key=v.__getitem__)
    r = [0.0] * len(v)
    i = 0
    while i < len(v):
        j = i
        while j + 1 < len(v) and v[order[j + 1]] == v[order[i]]:
            j += 1
        for k in range(i, j + 1):
            r[order[k]] = (i + j) / 2 + 1
        i = j + 1
    return r


def spearman(x, y):
    return correlation(ranks(x), ranks(y))


def kendall_tau_b(x, y):
    """(C - D) / sqrt((n0 - ties_x)(n0 - ties_y)); equals tau-a when there are no ties."""
    c = d = tx = ty = 0
    for i, j in combinations(range(len(x)), 2):
        s = (x[i] - x[j]) * (y[i] - y[j])
        c += s > 0
        d += s < 0
        tx += x[i] == x[j]
        ty += y[i] == y[j]
    n0 = len(x) * (len(x) - 1) / 2
    return (c - d) / math.sqrt((n0 - tx) * (n0 - ty))


# Invented co-expression: a target gene saturates as its regulator rises (log-scale values).
random.seed(9)
reg = [random.uniform(0.5, 8) for _ in range(30)]
tgt = [6 * r / (r + 1.5) + random.gauss(0, 0.25) for r in reg]
for label, x, y in (("30 cells", reg, tgt), ("+ 1 outlier", reg + [0.6], tgt + [9.0])):
    print(f"{label:12s} pearson {correlation(x, y):.3f}  spearman {spearman(x, y):.3f}  "
          f"kendall {kendall_tau_b(x, y):.3f}")
```

```text
30 cells     pearson 0.935  spearman 0.956  kendall 0.848
+ 1 outlier  pearson 0.493  spearman 0.784  kendall 0.733
```

`scipy.stats.spearmanr(reg, tgt)` and `kendalltau(reg, tgt)` return the same 0.956 and 0.848; `kendalltau` computes $\tau_b$ by default (on `x = [1, 2, 2, 3, 4]`, `y = [1, 3, 2, 2, 5]` it gives 0.667, and `variant="c"` gives 0.64). The bivariate normal relation and the zero-inflation trap, with NumPy and SciPy:

```python
import math
import random
import numpy as np
from scipy.stats import spearmanr, kendalltau

rng = np.random.default_rng(10)
z = rng.multivariate_normal([0, 0], [[1, 0.5], [0.5, 1]], size=200_000)
print(f"pearson {np.corrcoef(z.T)[0, 1]:.3f}  spearman {spearmanr(z[:, 0], z[:, 1]).statistic:.3f}  "
      f"kendall {kendalltau(z[:, 0], z[:, 1]).statistic:.3f}  (2/pi) arcsin(0.5) = {2 / math.pi * math.asin(0.5):.3f}")

# Invented single-cell data: two genes with independent expression, but 40 % of cells
# have such low depth that neither gene is detected (both 0).
random.seed(11)
a, b = [], []
for _ in range(500):
    if random.random() < 0.4:
        a.append(0); b.append(0)
    else:
        a.append(random.choice([0, 0, 1, 2, 3, 5, 8])); b.append(random.choice([0, 0, 1, 2, 3, 5, 8]))
nz = [(u, v) for u, v in zip(a, b) if u > 0 and v > 0]
print(f"all cells: spearman {spearmanr(a, b).statistic:.3f}; "
      f"cells expressing both ({len(nz)}): spearman {spearmanr(*zip(*nz)).statistic:.3f}")
```

```text
pearson 0.499  spearman 0.482  kendall 0.333  (2/pi) arcsin(0.5) = 0.333
all cells: spearman 0.470; cells expressing both (149): spearman -0.056
```

## Worked example

> [!example] Two genes in five samples (invented)
> Gene A: 2.0, 3.5, 1.2, 8.0, 4.1. Gene B: 10, 14, 9, 12, 30.
> 1. **Pearson on values**: $r = 0.185$, dragged down by sample 4 (A highest, B only third) and sample 5 (B far above the rest).
> 2. **Ranks.** A: 2, 3, 1, 5, 4. B: 2, 4, 1, 3, 5. Differences $d$: 0, −1, 0, 2, −1, so $\sum d^2 = 6$.
> 3. **Spearman.** $\rho_s = 1 - \dfrac{6 \times 6}{5 \times 24} = 1 - 0.3 = 0.7$.
> 4. **Kendall.** Of the 10 pairs, the discordant ones are (2, 4) and (4, 5), where A and B disagree on the order; $C = 8$, $D = 2$, $\tau = (8 - 2)/10 = 0.6$: a random pair of samples is ordered the same way by both genes 80 % of the time.
> 5. **Significance.** With $n = 5$, an exact permutation test of $\rho_s = 0.7$ is far from significant (Exercise 4 gives $P(\rho_s \ge 0.9) = 0.042$ already): five samples can suggest an association, rarely establish one.

## Common misconceptions

> [!warning] "Spearman's correlation is for non-normal data, Pearson's for normal data"
> They answer different questions. Pearson measures linear association of values; Spearman and Kendall measure monotone association of orders. A perfect but curved monotone relation has $\rho_s = 1$ and $r < 1$, whatever the distributions.

> [!warning] "A rank correlation detects any relationship"
> Only monotone ones. A relation that rises then falls can give $\rho_s = 0$ (Exercise 3). Look at the scatter plot.

> [!warning] "$\tau = 0.5$ and $\rho_s = 0.5$ mean the same strength"
> Kendall's $\tau$ runs on a different scale, usually smaller in magnitude than $\rho_s$; for normal data $\rho = 0.5$ gives $\tau = 0.33$ and $\rho_s = 0.48$. Do not mix them in one table or threshold.

> [!warning] "Ranks make zeros harmless"
> Ties at zero are many identical lowest ranks shared by both genes, which manufactures correlation from co-detection (Computational representation). Handle zeros explicitly: restrict to co-expressing cells, model the counts, or aggregate cells first.

## Exercises

> [!question] Exercise 1 (L2)
> Rank with midranks the values 3.1, 0, 0, 5.2, 0, 2.4, and explain why three cells share rank 2.

> [!success]- Solution
> Sorted: 0, 0, 0, 2.4, 3.1, 5.2. The three zeros occupy positions 1, 2, 3 and share their mean, 2. Ranks in the original order: 5, 2, 2, 6, 2, 4. `ranks([3.1, 0, 0, 5.2, 0, 2.4])` returns `[5.0, 2.0, 2.0, 6.0, 2.0, 4.0]`.

> [!question] Exercise 2 (L2)
> Two methods rank the same 6 genes: method 1 gives the order A, B, C, D, E, F; method 2 gives B, A, C, D, F, E. Compute $\rho_s$ and $\tau$.

> [!success]- Solution
> Ranks under method 2: A 2, B 1, C 3, D 4, E 6, F 5; $d$ = −1, 1, 0, 0, −1, 1, $\sum d^2 = 4$, so $\rho_s = 1 - 24/(6 \times 35) = 0.886$. Exactly two pairs are discordant (A-B and E-F) out of 15: $\tau = (13 - 2)/15 = 0.733$.

> [!question] Exercise 3 (L3)
> Let $x = -3, -2, \dots, 3$ and $y = x^2$. Compute $\rho_s$ and $\tau_b$ and explain the result.

> [!success]- Solution
> The $y$ values 9, 4, 1, 0, 1, 4, 9 have midranks 6.5, 4.5, 2.5, 1, 2.5, 4.5, 6.5, symmetric around $x = 0$ while the $x$ ranks are antisymmetric, so $\sum (R_i - \bar R)(S_i - \bar S) = 0$ and $\rho_s = 0$. For $\tau$, each pair on the left branch is discordant and its mirror on the right is concordant: $C = D$, $\tau_b = 0$. A perfect deterministic relation, invisible because it is not monotone.

> [!question] Exercise 4 (L3, Python)
> For $n = 5$, enumerate the 120 permutations of the ranks, compute $\rho_s$ and $\tau$ for each, and check the null variances $1/(n-1)$ and $2(2n+5)/(9n(n-1))$. What is $P(\rho_s \ge 0.9)$ under the null?

> [!success]- Solution
> ```python
> from itertools import combinations, permutations
> from statistics import correlation, pvariance
>
> n = 5
> x = list(range(1, n + 1))
> rho, tau = [], []
> for y in permutations(x):                       # every equally likely ranking under H0
>     rho.append(correlation(x, list(y)))
>     c = sum((x[i] - x[j]) * (y[i] - y[j]) > 0 for i, j in combinations(range(n), 2))
>     tau.append((2 * c - n * (n - 1) / 2) / (n * (n - 1) / 2))
> print(len(rho), "permutations")
> print(f"Var(rho_s) = {pvariance(rho):.4f}   1/(n-1) = {1 / (n - 1):.4f}")
> print(f"Var(tau)   = {pvariance(tau):.4f}   2(2n+5)/(9n(n-1)) = {2 * (2 * n + 5) / (9 * n * (n - 1)):.4f}")
> print(f"P(rho_s >= 0.9) = {sum(r >= 0.9 - 1e-9 for r in rho)}/120 = {sum(r >= 0.9 - 1e-9 for r in rho) / 120:.4f}")
> ```
> Output: `120 permutations`, `Var(rho_s) = 0.2500   1/(n-1) = 0.2500`, `Var(tau)   = 0.1667   2(2n+5)/(9n(n-1)) = 0.1667`, `P(rho_s >= 0.9) = 5/120 = 0.0417`. With no ties and no distributional assumption, the null distribution is exact; the $10^{-9}$ guards against floating-point values just below 0.9.

> [!question] Exercise 5 (L3)
> In a co-expression analysis of 15,000 genes over 40 bulk samples, a pair of genes has Pearson $r = 0.92$ and Spearman $\rho_s = 0.18$. Give two explanations and the plot that decides between them.

> [!success]- Solution
> (1) One or two extreme samples (an outlier library, a contaminated sample) dominate the sums of squares and create $r$, while the ranks of the other 38 samples are unrelated ([[Outlier]]). (2) Ties: if both genes are near zero in most samples, ranks among them are noisy while a few high samples give a high $r$. The scatter plot of the two genes on a log scale decides, and a leave-one-sample-out recomputation of $r$ quantifies case (1). With $\binom{15000}{2} \approx 1.1 \times 10^8$ pairs, such discordant pairs will be found by chance alone ([[Multiple Testing Correction]]).

## Mastery checklist

- [ ] 1 Recognized: I can define Spearman's $\rho_s$ as Pearson on ranks and Kendall's $\tau$ from concordant and discordant pairs.
- [ ] 2 Understood: I can explain invariance to monotone transformations, robustness to outliers, the probabilistic meaning of $\tau$, and why $\tau$ and $\rho_s$ differ in size.
- [ ] 3 Practiced: I can rank with ties, compute $\rho_s$, $\tau_a$ and $\tau_b$ by hand and in Python, and run an exact permutation test.
- [ ] 4 Applied: I compared Pearson and rank correlations on a real expression matrix and investigated the gene pairs where they disagree, including zero-inflated genes.
- [ ] 5 Explained: I can derive the $d_i^2$ formula and $\tau = \frac{2}{\pi}\arcsin\rho$, and explain what ranks discard (magnitudes) and the co-detection trap of sparse data.

## References

[^spearman]: [[Spearman 1904 - The Proof and Measurement of Association Between Two Things]], *The American Journal of Psychology* 15(1):72-101 (origin of Spearman's coefficient).
[^kendall]: [[Kendall 1938 - A New Measure of Rank Correlation]], *Biometrika* 30(1-2):81-93.
[^ph525]: [[HarvardX PH525x - Data Analysis for the Life Sciences]], PH525.1x, exploratory data analysis and robust statistics.
[^msmb]: [[Modern Statistics for Modern Biology (Holmes)]], high-throughput count data (transformations and sample-level quality assessment).
