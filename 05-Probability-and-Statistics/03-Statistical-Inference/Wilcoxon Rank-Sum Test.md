---
aliases:
  - Mann-Whitney U Test
  - Mann-Whitney Test
  - Wilcoxon-Mann-Whitney Test
  - Rank-Sum Test
  - U Test
  - Wilcoxon Signed-Rank Test
  - Test de Wilcoxon-Mann-Whitney
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Nonparametric Statistics]]"
  - "[[Hypothesis Testing]]"
  - "[[P-Value]]"
  - "[[Student's t-Test]]"
  - "[[Normal Distribution]]"
related:
  - "[[Permutation Test]]"
  - "[[Effect Size]]"
  - "[[Receiver Operating Characteristic Curve]]"
  - "[[Single-Cell Clustering]]"
  - "[[Cell Type Annotation]]"
  - "[[Differential Expression Analysis]]"
  - "[[Pseudobulk Differential Expression]]"
  - "[[Kolmogorov-Smirnov Test]]"
  - "[[Rank Correlation]]"
  - "[[Paired Design]]"
projects: []
sources:
  - "[[Wilcoxon 1945 - Individual Comparisons by Ranking Methods]]"
  - "[[Mann 1947 - On a Test of Whether One of Two Random Variables Is Stochastically Larger than the Other]]"
  - "[[HarvardX PH525x - Data Analysis for the Life Sciences]]"
  - "[[Pullin 2024 - A Comparison of Marker Gene Selection Methods for Single-Cell RNA Sequencing Data]]"
  - "[[Squair 2021 - Confronting False Discoveries in Single-Cell Differential Expression]]"
---

# Wilcoxon Rank-Sum Test

> [!abstract]
> The Wilcoxon rank-sum test (Mann-Whitney U test) compares two independent groups using only the order of their pooled values: if one group's values tend to rank higher than the other's more than chance allows, the groups differ. It is the default way to find marker genes of single-cell clusters, and its signed-rank variant compares paired measurements.

## Definition

Given two independent samples $x_1, \dots, x_{n_1}$ and $y_1, \dots, y_{n_2}$, rank all $n = n_1 + n_2$ values together. The **rank-sum statistic** $W$ is the sum of the ranks of the $x$'s; equivalently, the **Mann-Whitney statistic** $U = W - n_1(n_1 + 1)/2$ counts the pairs $(x_i, y_j)$ with $x_i > y_j$. The null hypothesis is that both samples come from the same continuous distribution; the test has power against the alternative that one variable is stochastically larger than the other.[^wilcoxon][^mann] Wilcoxon introduced the rank-sum test for unpaired samples together with the **signed-rank test** for paired ones;[^wilcoxon] Mann and Whitney defined the $U$ statistic.[^mann]

## Why it matters

- **Marker genes.** After clustering single cells, each gene is tested in each cluster against the other cells; Seurat and Scanpy use this one-vs-rest comparison. A benchmark of 59 marker selection methods found that simple methods, especially the Wilcoxon rank-sum test, Student's t-test and logistic regression, perform well ([[Single-Cell Clustering]], [[Cell Type Annotation]]).[^pullin]
- **Robust two-group comparisons.** Skewed expression, outliers and unknown distributions do not invalidate it ([[Nonparametric Statistics]]).[^ph525]
- **A built-in effect size.** $U/(n_1 n_2)$ is the probability that a random cell of the cluster expresses the gene more than a random other cell: the area under the ROC curve of the gene as a classifier ([[Effect Size]], [[Receiver Operating Characteristic Curve]]).
- **A trap at scale.** Thousands of cells give tiny p-values for tiny differences, and cells are not independent replicates of a condition ([[Pseudobulk Differential Expression]]).[^squair]

## Core (L2)

### Rank, sum, compare

A marker gene measured in 5 cells of cluster A and 6 other cells (invented, log-normalized expression):

![[wilcoxon-rank-sum-pooled-ranks.svg]]

A's cells occupy ranks 6, 8, 9, 10 and 11: $W = 44$. The smallest possible rank sum for 5 values is $1 + \dots + 5 = 15$, so $U = 44 - 15 = 29$: of the $5 \times 6 = 30$ (A, other) pairs, 29 have the A cell higher. The AUC is $29/30 = 0.967$ (code below).

### The exact null distribution

Under $H_0$ every set of 5 ranks among 11 is equally likely: $\binom{11}{5} = 462$ arrangements ([[Nonparametric Statistics#Why rank tests are distribution-free]]). Only one arrangement gives $U = 30$ and one gives $U = 29$; by symmetry, $U = 0$ and $U = 1$ are as extreme in the other direction. The exact two-sided p-value is $4/462 = 0.0087$, the value SciPy returns with `method="exact"`. Small samples are enumerated exactly; with 3 against 3 the smallest possible two-sided p-value is $2/20 = 0.1$ ([[Student's t-Test]]).

### The normal approximation and ties

For larger samples, $U$ is approximately normal with

$$E[U] = \frac{n_1 n_2}{2}, \qquad \mathrm{Var}(U) = \frac{n_1 n_2 (n + 1)}{12}$$

(derived in Mathematical representation). For the example, $E[U] = 15$, $\mathrm{Var}(U) = 30$, and with a continuity correction $z = (29 - 15 - 0.5)/\sqrt{30} = 2.46$, $p = 0.0137$: close to the exact 0.0087 even at this size.

> [!tip] In plain words
> $U$ counts, among all $n_1 n_2$ pairs, those where the value of the first group beats that of the second. If the groups do not differ, that is half of them on average. With 10 and 10 values, expect 50, give or take about 13.

Tied values receive midranks, and ties reduce the variance of $U$, which must be corrected. Ties are the rule in single-cell data, where many cells have zero reads for a gene.

### Bio: marker genes between single-cell clusters

A gene in 8 cells of a cluster and 12 other cells (invented): 2 of the cluster's cells and 8 of the others have zero expression, so 10 of 20 values are tied at 0. $U = 79$ of $96$ pairs (AUC 0.823); the variance of $U$ drops from 168.0 to 147.2 with the tie correction, and $p = 0.0119$ (code below). The gene is detected in 75 % of the cluster's cells against 33 % of the others: in sparse data much of the rank signal comes from **whether** a gene is detected, not how much.

In practice the test is run for every gene in every cluster against all other cells (one-vs-rest),[^pullin] and markers are reported with an effect size (AUC, log fold change, detection fractions) and adjusted p-values ([[Multiple Testing Correction]]). The Frontier section explains why these p-values cannot be read literally.

### The signed-rank variant for pairs

For paired data (tumor and matched normal tissue from the same patients), compute the differences $d_i$, drop zeros, rank $|d_i|$, and sum the ranks of the positive differences: $W^+$.[^wilcoxon] Under $H_0$ (differences symmetric around 0) each rank is equally likely to carry a + or a − sign, so all $2^m$ sign patterns are equally likely.

Invented log2 differences in 8 patients: 0.8, 1.3, −0.2, 0.6, 1.1, 0.4, −0.3, 0.9. The negative differences have the two smallest magnitudes (ranks 1 and 2), so $W^- = 3$ and $W^+ = 33$. Only 5 of the 256 sign patterns give $W^- \le 3$, so the two-sided p-value is $10/256 = 0.039$. The sign test, which ignores the magnitudes, sees only "6 of 8 positive", $p = 0.289$; the paired t-test gives $p = 0.026$ (code below). The signed-rank test sits between them: it uses the order of the magnitudes, not their values ([[Nonparametric Statistics#The sign test: the simplest distribution-free test]], [[Paired Design]]).

## Advanced (L3)

### What it tests

The rank-sum test detects departures from $P(X > Y) = 1/2$, not differences of means or medians.[^mann] Two consequences (simulations below, 20,000 experiments each):

- **Equal medians, different shapes: it rejects.** A standard normal and a right-skewed exponential shifted to median 0 have equal medians, but $P(Y > X) = 0.557$; with 200 values per group the test rejects in 51 % of experiments. Correctly so, as a test of identical distributions; wrongly so, if read as a test of medians.
- **Equal $P(X > Y)$, different spreads: the level is off.** With both groups centred at 0, $P(X > Y) = 1/2$ exactly, yet the variance formula assumes identical distributions. Group sizes 10 and 40 with SDs 1 and 3 give a rejection rate of 1.0 %; swap the SDs (the small group noisier) and it becomes 13.1 % instead of 5 %. Unequal variances combined with unequal group sizes distort the rank-sum test as they distort the pooled t-test.

### An effect size that needs no model

$\hat\theta = U/(n_1 n_2)$ estimates $\theta = P(X > Y) + \tfrac12 P(X = Y)$, which is also the area under the empirical ROC curve obtained by using the value to classify the two groups (Exercise 4). For normal groups with equal SD, $\theta = \Phi(d/\sqrt 2)$ ([[Effect Size#Mathematical representation]]). Reporting $\hat\theta$ with the p-value says how cleanly a marker separates a cluster, independently of the number of cells.

### Exact distributions by recursion

The number $N(u; n_1, n_2)$ of arrangements with $U = u$ satisfies a recursion on the largest value: it is either an $x$, which beats all $n_2$ $y$'s, or a $y$, which beats no $x$:

$$N(u; n_1, n_2) = N(u - n_2; n_1 - 1, n_2) + N(u; n_1, n_2 - 1),$$

with $N(0; n_1, 0) = N(0; 0, n_2) = 1$. Dynamic programming over this recursion gives exact p-values in $O(n_1^2 n_2^2)$ time instead of enumerating $\binom{n}{n_1}$ arrangements ([[Dynamic Programming]]); the code checks it against enumeration and SciPy (Exercise 3).

> [!tip] In plain words
> Take the largest value away, and a smaller version of the same problem is left, so a table can be filled from the smallest sizes up. With 2 and 2 values, each $u$ from 0 to 4 has 1 arrangement, except $u = 2$, which has 2.

## Frontier (M1)

### Marker gene selection in practice

Marker selection is a different task from differential expression between conditions, and benchmarks lead to different recommendations for the two;[^pullin] for markers, the rank-sum test is among the simple methods that perform well, and toolkits differ in strategy (one-vs-rest in Seurat and Scanpy, pairwise comparisons between clusters in scran).[^pullin] Two statistical problems remain whatever the method.

**Double dipping.** The clusters were defined from the same expression data that the test then compares. In a simulation of 300 cells and 50 genes of pure noise, splitting the cells into two "clusters" along the first principal component and testing every gene gives 24 genes with $p < 0.05$ (2.5 expected) and a smallest p-value of $8 \times 10^{-9}$ (code below). The p-values of marker genes rank genes; they do not certify that the clusters are real. Validating clusters needs independent evidence ([[Cluster Validation]]).

**Pseudoreplication.** Comparing **conditions** (treated against control donors) at the level of cells treats each cell as an independent replicate. With 3 donors per condition, 200 cells each, donor-to-donor variation and no condition effect at all, the cell-level rank-sum test calls 77 % of 1,000 genes significant at 5 %, while a t-test on donor means (pseudobulk) calls 5.0 % (code below). On ground-truth datasets, methods that ignore between-replicate variation report hundreds of false discoveries, and pseudobulk methods avoid them.[^squair] The rank test is not at fault: its assumption of independent units is ([[Pseudoreplication]], [[Pseudobulk Differential Expression]]).

## Mathematical representation

**Definitions.** $U = \sum_{i=1}^{n_1}\sum_{j=1}^{n_2} \left(\mathbf 1\{x_i > y_j\} + \tfrac12\mathbf 1\{x_i = y_j\}\right)$; with ranks $R_i$ of the $x$'s in the pooled sample, $W = \sum_i R_i$ and $U = W - n_1(n_1+1)/2$, because the $i$-th smallest $x$ has rank $i$ plus the number of $y$'s below it. The $U$ of the two samples satisfy $U_x + U_y = n_1 n_2$.

**Null moments.** $W$ is the sum of $n_1$ values drawn without replacement from $\{1, \dots, n\}$, whose variance is $(n^2 - 1)/12$. Hence $E[W] = n_1(n+1)/2$ and, with the finite-population correction $(n - n_1)/(n - 1)$,

$$\mathrm{Var}(W) = n_1 \frac{n^2 - 1}{12} \cdot \frac{n - n_1}{n - 1} = \frac{n_1 n_2 (n + 1)}{12} = \mathrm{Var}(U).$$

> [!tip] In plain words
> The number of draws, times the variance of one rank drawn at random, times a correction below 1 because a rank already drawn cannot come back. $U$ is $W$ minus a constant, so it has the same variance.

With tie groups of sizes $t_k$: $\mathrm{Var}(U) = \frac{n_1 n_2}{12}\left[(n + 1) - \frac{\sum_k (t_k^3 - t_k)}{n(n - 1)}\right]$.

**Signed-rank.** $W^+ = \sum_{i=1}^m i\,B_i$ with independent $B_i \sim \mathrm{Bernoulli}(1/2)$ under $H_0$, so $E[W^+] = m(m+1)/4$ and $\mathrm{Var}(W^+) = \sum_i i^2/4 = m(m+1)(2m+1)/24$.

## Computational representation

```python
import math
from functools import lru_cache

import numpy as np
from scipy import stats


def mann_whitney_u(x, y):
    """U for sample x: number of pairs (x_i, y_j) with x_i > y_j, ties counting 1/2."""
    return sum((xi > yj) + 0.5 * (xi == yj) for xi in x for yj in y)


@lru_cache(maxsize=None)
def count_u(u, n1, n2):
    """Number of orderings of n1 x's and n2 y's (no ties) in which exactly u (x, y) pairs have x > y."""
    if u < 0 or u > n1 * n2:
        return 0
    if n1 == 0 or n2 == 0:
        return 1 if u == 0 else 0
    # the largest value is either an x (it beats all n2 y's) or a y (it beats no x)
    return count_u(u - n2, n1 - 1, n2) + count_u(u, n1, n2 - 1)


def exact_p_two_sided(u, n1, n2):
    """Exact two-sided p-value of U (no ties): twice the smaller tail of its null distribution."""
    lower = min(u, n1 * n2 - u)
    tail = sum(count_u(k, n1, n2) for k in range(int(lower) + 1))
    return min(1.0, 2 * tail / math.comb(n1 + n2, n1))


def normal_p_two_sided(x, y):
    """Normal approximation with tie correction and continuity correction."""
    n1, n2 = len(x), len(y)
    n = n1 + n2
    u = mann_whitney_u(x, y)
    _, counts = np.unique(np.concatenate([x, y]), return_counts=True)
    var = n1 * n2 / 12 * ((n + 1) - (counts ** 3 - counts).sum() / (n * (n - 1)))
    z = (abs(u - n1 * n2 / 2) - 0.5) / math.sqrt(var)
    return u, var, 2 * stats.norm.sf(z)


# 1. A marker gene, cluster A (5 cells) against the other cells (6), log-normalized expression (invented)
a = [2.1, 3.4, 1.8, 2.9, 3.0]
rest = [0.4, 1.9, 0.0, 1.1, 0.7, 1.5]
ranks = stats.rankdata(a + rest)
w = ranks[:5].sum()
u = mann_whitney_u(a, rest)
print(f"rank sum W = {w:.0f}, U = W - n1(n1+1)/2 = {w - 15:.0f} = pair count {u:.0f}, AUC = U/(n1 n2) = {u / 30:.3f}")
print(f"exact p = {exact_p_two_sided(u, 5, 6):.5f} (scipy {stats.mannwhitneyu(a, rest, method='exact').pvalue:.5f}); "
      f"normal approximation p = {normal_p_two_sided(a, rest)[2]:.4f} (scipy {stats.mannwhitneyu(a, rest, method='asymptotic').pvalue:.4f})")

# 2. With zeros: a marker in 8 cluster cells against 12 other cells (invented, many cells with no detected reads)
a2 = [0, 1.2, 2.3, 0, 1.8, 2.6, 1.5, 2.0]
rest2 = [0, 0, 0, 0.9, 0, 0, 1.1, 0, 0, 0.6, 0, 1.4]
u2, var_ties, p2 = normal_p_two_sided(a2, rest2)
print(f"U = {u2}, AUC = {u2 / 96:.3f}, variance with tie correction {var_ties:.1f} (without {8 * 12 * 21 / 12:.1f}), "
      f"p = {p2:.4f} (scipy {stats.mannwhitneyu(a2, rest2).pvalue:.4f}); detected in {np.mean(np.array(a2) > 0):.0%} vs {np.mean(np.array(rest2) > 0):.0%}")

# 3. Signed-rank test for pairs: tumor minus matched normal (log2, 8 patients, invented)
d = np.array([0.8, 1.3, -0.2, 0.6, 1.1, 0.4, -0.3, 0.9])
r = stats.rankdata(np.abs(d))
w_plus, w_minus = r[d > 0].sum(), r[d < 0].sum()
print(f"W+ = {w_plus:.0f}, W- = {w_minus:.0f}; signed-rank p = {stats.wilcoxon(d).pvalue:.4f}, "
      f"sign test p = {stats.binomtest(int((d > 0).sum()), len(d)).pvalue:.4f}, paired t p = {stats.ttest_1samp(d, 0).pvalue:.4f}")
```

```text
rank sum W = 44, U = W - n1(n1+1)/2 = 29 = pair count 29, AUC = U/(n1 n2) = 0.967
exact p = 0.00866 (scipy 0.00866); normal approximation p = 0.0137 (scipy 0.0137)
U = 79.0, AUC = 0.823, variance with tie correction 147.2 (without 168.0), p = 0.0119 (scipy 0.0119); detected in 75% vs 33%
W+ = 33, W- = 3; signed-rank p = 0.0391, sign test p = 0.2891, paired t p = 0.0264
```

Simulations of the Advanced and Frontier sections, continuing the code above:

```python
rng = np.random.default_rng(20)
R = 20_000
# 4a. Equal centres, P(X > Y) = 1/2, but unequal spreads and group sizes
for (s1, n1), (s2, n2) in (((1, 10), (3, 40)), ((3, 10), (1, 40))):
    x, y = rng.normal(0, s1, (R, n1)), rng.normal(0, s2, (R, n2))
    print(f"N(0,{s1}) n={n1} vs N(0,{s2}) n={n2}: rejection rate {np.mean(stats.mannwhitneyu(x, y, axis=1).pvalue < 0.05):.3f}")
# 4b. Equal medians, different shapes: the test rejects (P(Y > X) is not 1/2)
x = rng.normal(0, 1, (R // 4, 200))
y = rng.exponential(1, (R // 4, 200)) - math.log(2)          # median 0, right-skewed
pyx = np.mean(rng.exponential(1, 10**6) - math.log(2) > rng.normal(0, 1, 10**6))
print(f"normal vs shifted exponential (both median 0), n=200: P(Y > X) = {pyx:.3f}, "
      f"rejection rate {np.mean(stats.mannwhitneyu(x, y, axis=1).pvalue < 0.05):.3f}")

# 5. Double dipping: cluster pure noise into 2 groups, then test genes between the clusters
cells, genes = 300, 50
X = rng.normal(0, 1, (cells, genes))                          # no structure at all
Xc = X - X.mean(axis=0)
pc1 = Xc @ np.linalg.svd(Xc, full_matrices=False)[2][0]
cluster = pc1 > np.median(pc1)                                 # "clusters" found in the data
p = stats.mannwhitneyu(X[cluster], X[~cluster], axis=0).pvalue
print(f"noise only: {np.sum(p < 0.05)} of {genes} genes with p < 0.05 (expected 2.5 if valid), smallest p {p.min():.1e}")

# 6. Pseudoreplication: 3 donors per condition, 200 cells each, donor effect SD 0.5, no condition effect
G, donors, per = 1_000, 3, 200
donor_effect = rng.normal(0, 0.5, (G, 2 * donors))
cells_expr = np.repeat(donor_effect, per, axis=1) + rng.normal(0, 1, (G, 2 * donors * per))
cond = np.repeat([0] * donors + [1] * donors, per).astype(bool)
p_cells = stats.mannwhitneyu(cells_expr[:, cond], cells_expr[:, ~cond], axis=1).pvalue
pseudo = cells_expr.reshape(G, 2 * donors, per).mean(axis=2)  # one mean per donor
p_pseudo = stats.ttest_ind(pseudo[:, donors:], pseudo[:, :donors], axis=1).pvalue
print(f"no true effect, {G} genes: cell-level rank-sum p < 0.05 for {np.mean(p_cells < 0.05):.1%} of genes; "
      f"pseudobulk t-test {np.mean(p_pseudo < 0.05):.1%}")
```

```text
N(0,1) n=10 vs N(0,3) n=40: rejection rate 0.010
N(0,3) n=10 vs N(0,1) n=40: rejection rate 0.131
normal vs shifted exponential (both median 0), n=200: P(Y > X) = 0.557, rejection rate 0.512
noise only: 24 of 50 genes with p < 0.05 (expected 2.5 if valid), smallest p 8.2e-09
no true effect, 1000 genes: cell-level rank-sum p < 0.05 for 77.1% of genes; pseudobulk t-test 5.0%
```

## Worked example

> [!example] A sparse marker gene (invented data)
> Cluster cells: 0, 1.2, 2.3, 0, 1.8, 2.6, 1.5, 2.0. Other cells: 0, 0, 0, 0.9, 0, 0, 1.1, 0, 0, 0.6, 0, 1.4.
> 1. **Ties.** Ten values are 0 (2 in the cluster, 8 outside): they share ranks 1 to 10, midrank 5.5.
> 2. **Pairs.** 1.2 beats the 8 zeros and 0.6, 0.9, 1.1 of the other cells: 11 pairs. 1.5, 1.8, 2.0, 2.3 and 2.6 beat all 12 other cells. Each cluster zero ties with 8 zeros ($8 \times \tfrac12 = 4$). $U = 11 + 5 \times 12 + 2 \times 4 = 79$ of 96 pairs.
> 3. **Effect size.** AUC $= 79/96 = 0.823$: a random cluster cell beats a random other cell 82 % of the time; detection 75 % against 33 %.
> 4. **Test.** $E[U] = 48$, tie-corrected $\mathrm{Var}(U) = 8 \times 12/12 \times [21 - (10^3 - 10)/380] = 147.2$, $z = (79 - 48 - 0.5)/\sqrt{147.2} = 2.51$, $p = 0.012$.
> 5. **Reading.** A plausible marker within this dataset. The p-value only ranks it among the genes tested on these clusters (Frontier); its value as a marker is the AUC and the detection contrast, to be confirmed in independent data.

## Common misconceptions

> [!warning] "The rank-sum test compares medians"
> It tests identical distributions, with power against $P(X > Y) \ne 1/2$. Two groups with equal medians but different shapes are rejected (51 % of the time in the simulation with 200 per group).[^mann]

> [!warning] "It needs no assumptions, so cells can be the replicates"
> It needs independent observations. With 3 donors per condition, a cell-level test called 77 % of null genes significant; aggregate to donors first.[^squair]

> [!warning] "A tiny p-value makes a good marker"
> With thousands of cells, an AUC of 0.55 can be "significant". Rank markers by an effect size (AUC, detection difference, fold change); p-values from clusters defined on the same data are not calibrated anyway.

> [!warning] "Use the rank-sum test for paired samples"
> Paired data need the signed-rank test (or the sign test): the rank-sum test ignores the pairing and loses the power that pairing provides ([[Paired Design]]).

## Exercises

> [!question] Exercise 1 (L2)
> $x$ = 1.2, 3.5, 2.8 and $y$ = 0.9, 2.1, 1.5, 0.4. Compute the pooled ranks, $W_x$, $U_x$, $U_y$ and the AUC. Check $U_x + U_y = n_1 n_2$.

> [!success]- Solution
> Sorted: 0.4 (1), 0.9 (2), 1.2 (3), 1.5 (4), 2.1 (5), 2.8 (6), 3.5 (7). $W_x = 3 + 6 + 7 = 16$, $U_x = 16 - 3 \times 4/2 = 10$; counting pairs directly, 1.2 beats 2, 2.8 beats 4, 3.5 beats 4: 10. $U_y = 2$ and $10 + 2 = 12 = 3 \times 4$. AUC $= 10/12 = 0.833$.

> [!question] Exercise 2 (L2)
> Paired differences: 1.5, −0.4, 0.9, 2.2, 0.7, 1.1. Compute $W^+$, $W^-$ and the exact two-sided signed-rank p-value.

> [!success]- Solution
> Ranks of $|d|$: 0.4 (1), 0.7 (2), 0.9 (3), 1.1 (4), 1.5 (5), 2.2 (6). $W^- = 1$, $W^+ = 20$. Sign patterns with $W^- \le 1$: none negative, or only rank 1 negative: 2 of $2^6 = 64$. Two-sided $p = 4/64 = 0.0625$ (`stats.wilcoxon` agrees). Even with 5 of 6 differences positive and the only negative one the smallest, 6 pairs cannot reach 0.05.

> [!question] Exercise 3 (L3, Python)
> Check the recursion `count_u` against a brute-force enumeration of all $\binom{9}{4}$ arrangements for $n_1 = 4$, $n_2 = 5$, then compute the exact p-value of $x$ = 1, 2, 3, 10 against $y$ = 4, 5, 6, 7, 8 and compare with SciPy.

> [!success]- Solution
> ```python
> from itertools import combinations
> n1, n2 = 4, 5
> vals = range(n1 + n2)
> dist = {}
> for xs in combinations(vals, n1):
>     uu = sum(xi > yj for xi in xs for yj in set(vals) - set(xs))
>     dist[uu] = dist.get(uu, 0) + 1
> print(all(dist.get(k, 0) == count_u(k, n1, n2) for k in range(n1 * n2 + 1)), [count_u(k, 4, 5) for k in range(6)])
> u4 = mann_whitney_u([1, 2, 3, 10], [4, 5, 6, 7, 8])
> print(u4, round(exact_p_two_sided(u4, 4, 5), 4), round(stats.mannwhitneyu([1, 2, 3, 10], [4, 5, 6, 7, 8], method="exact").pvalue, 4))
> # True [1, 1, 2, 3, 5, 6]
> # 5.0 0.2857 0.2857
> ```
> The recursion reproduces the enumeration. The value 10 beats all five $y$'s, so $U = 5$; there are $1 + 1 + 2 + 3 + 5 + 6 = 18$ arrangements with $U \le 5$, and $p = 2 \times 18/126 = 0.2857$. A single extreme value counts as one rank, not as a huge number: the test is robust to it.

> [!question] Exercise 4 (L3)
> Show that $U/(n_1 n_2)$ equals the area under the empirical ROC curve obtained by classifying observations as "x" when their value exceeds a threshold, and that $E[U] = n_1 n_2\,\theta$ with $\theta = P(X > Y) + \tfrac12 P(X = Y)$.

> [!success]- Solution
> Sweep the threshold from high to low: the empirical ROC curve rises by $1/n_1$ (vertically) at each $x$ value and moves right by $1/n_2$ at each $y$ value. The area under the curve accumulates, at each $x$ value, the fraction of $y$'s already passed below it, i.e. $\frac{1}{n_1}\cdot\frac{\#\{j : y_j < x_i\}}{n_2}$, plus half a step for ties (a diagonal segment). Summing over $i$ gives $\frac{1}{n_1 n_2}\sum_{i,j}(\mathbf 1\{x_i > y_j\} + \tfrac12\mathbf 1\{x_i = y_j\}) = U/(n_1 n_2)$. By linearity of expectation, each of the $n_1 n_2$ terms has expectation $\theta$, so $E[U] = n_1 n_2\theta$; under $H_0$ with continuous data $\theta = 1/2$, giving $E[U] = n_1 n_2/2$.

## Mastery checklist

- [ ] 1 Recognized: I can state the rank-sum and signed-rank tests, the statistics $W$, $U$ and $W^+$, and which design each serves.
- [ ] 2 Understood: I can explain the exact null distribution, the normal approximation, ties, and why $U/(n_1 n_2)$ is an AUC.
- [ ] 3 Practiced: I can compute both tests by hand for small samples and in Python, including the exact distribution by recursion.
- [ ] 4 Applied: I selected marker genes of single-cell clusters with effect sizes, and compared conditions at the donor level rather than the cell level.
- [ ] 5 Explained: I can teach what the test really tests, how unequal spreads distort it, and why double dipping and pseudoreplication invalidate single-cell p-values.

## References

[^wilcoxon]: [[Wilcoxon 1945 - Individual Comparisons by Ranking Methods]], *Biometrics Bulletin* 1(6):80-83: the rank-sum test for unpaired and the signed-rank test for paired comparisons.
[^mann]: [[Mann 1947 - On a Test of Whether One of Two Random Variables Is Stochastically Larger than the Other]], *The Annals of Mathematical Statistics* 18(1):50-60: the $U$ statistic from relative ranks, testing identical continuous distributions against one variable being stochastically larger.
[^ph525]: [[HarvardX PH525x - Data Analysis for the Life Sciences]], PH525.1x (non-parametric statistics).
[^pullin]: [[Pullin 2024 - A Comparison of Marker Gene Selection Methods for Single-Cell RNA Sequencing Data]], *Genome Biology* 25:56: 59 methods benchmarked; good performance of the Wilcoxon rank-sum test, t-test and logistic regression; one-vs-rest (Seurat, Scanpy) and pairwise (scran) strategies; marker selection distinct from differential expression.
[^squair]: [[Squair 2021 - Confronting False Discoveries in Single-Cell Differential Expression]], *Nature Communications* 12 (2021): false discoveries of methods that ignore between-replicate variation; pseudobulk methods.
