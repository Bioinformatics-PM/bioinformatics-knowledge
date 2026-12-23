---
aliases:
  - Randomization Test
  - Label Permutation Test
  - Re-randomization Test
  - Test de permutation
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Hypothesis Testing]]"
  - "[[P-Value]]"
  - "[[Sampling Distribution]]"
  - "[[Combinatorics]]"
  - "[[Student's t-Test]]"
related:
  - "[[Controlled Experiment]]"
  - "[[Bootstrap]]"
  - "[[Nonparametric Statistics]]"
  - "[[Wilcoxon Rank-Sum Test]]"
  - "[[Fisher's Exact Test]]"
  - "[[Monte Carlo Method]]"
  - "[[Random Number Generation]]"
  - "[[Gene Set Enrichment Analysis]]"
  - "[[Multiple Testing Correction]]"
  - "[[Family-Wise Error Rate]]"
projects: []
sources:
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Subramanian 2005 - Gene Set Enrichment Analysis]]"
---

# Permutation Test

> [!abstract]
> If the labels "treated" and "control" make no difference, shuffling them should not change the data's story: a permutation test recomputes the test statistic under every shuffle (or many random ones) and asks how unusual the real labeling is among them.

## Definition

A **permutation test** obtains the null distribution of a test statistic by recomputing it on rearrangements of the data that are equally likely when the null hypothesis holds, typically permutations of the group labels. The p-value is the fraction of rearrangements whose statistic is at least as extreme as the observed one.[^isl13] No reference distribution (normal, $t$, chi-square) is assumed: the data generate their own.

## Why it matters

- **Any statistic becomes a test.** A difference of medians, a correlation, a cluster separation score or a gene set enrichment score has no textbook null distribution; shuffling labels gives one ([[Hypothesis Testing]]).
- **Gene set enrichment depends on it.** GSEA builds the null distribution of its enrichment score by permuting the phenotype labels of the samples, which keeps the correlation between genes ([[Gene Set Enrichment Analysis]]).[^gsea]
- **It checks parametric tests.** When a [[Student's t-Test]] and a permutation test disagree on the same data, the $t$ test's assumptions deserve a look.
- **Its cost and granularity are design constraints.** With 3 samples per group there are only 20 relabelings; with 20,000 genes and a Monte Carlo test, the number of permutations limits the smallest p-value and therefore what survives [[Multiple Testing Correction]].

## Core (L2)

### Exchangeability: why shuffling is allowed

The [[Controlled Experiment]] note derives the exact randomization test from the design: under the sharp null "the treatment changes no unit", the outcomes are fixed and only the random assignment varied. A second justification comes from sampling. If the two groups are random samples from the **same** distribution ($H_0: F_A = F_B$), the pooled observations are **exchangeable**: their joint distribution does not change when they are reordered, so the observed labeling is just one of $\binom{n}{n_A}$ equally likely labelings. Either way, the null distribution is the set of statistics over all relabelings, computed from the data at hand.

Two consequences:

- The null is "the labels carry no information", i.e. **the whole distribution** is the same in both groups. The statistic decides which departures the test is sensitive to: a difference of means detects shifts in location.
- Exchangeability is an assumption. Samples processed in different batches, paired measurements or time series are not exchangeable as a whole; shuffle only what is exchangeable (below, and Advanced).

### The recipe

1. Choose a statistic $T$ (difference of means, $t$ statistic, median difference) and compute $t_{\text{obs}}$.
2. **Exact**: enumerate every relabeling (the $\binom{n}{n_A}$ ways of choosing group A), compute $T$ each time; $p$ is the fraction with $|T| \ge |t_{\text{obs}}|$ (two-sided).
3. **Monte Carlo**: when enumeration is too large ($\binom{20}{10} = 184{,}756$; $\binom{40}{20} \approx 1.4 \times 10^{11}$), draw $B$ random permutations and report $p = (b + 1)/(B + 1)$, where $b$ permutations are at least as extreme ([[Monte Carlo Method]]). Counting the observed labeling as one of the permutations keeps the p-value valid and never 0 ([[P-Value#Advanced (L3)]]).
4. Seed the generator and report $B$, so the p-value can be reproduced ([[Random Number Generation]]).

![[permutation-test-null-distribution.svg]]

The figure is the exact null distribution of the worked example (5 versus 5 samples): 252 relabelings, of which 4 are at least as extreme as the observed difference of 0.78.

### Other designs

| Design | What is exchangeable under $H_0$ | Rearrangements |
|---|---|---|
| Two independent groups | All $n$ observations | $\binom{n}{n_A}$ label splits |
| Paired (tumor and matched normal) | The two values within a pair | $2^n$ sign flips of the differences |
| Correlation between $x$ and $y$ | The pairing of $x$ with $y$ | $n!$ permutations of $y$ against $x$ |
| Two groups in several batches | Labels within each batch | Permute inside batches only |

Rank-based tests are permutation tests on ranks: the null distribution of the [[Wilcoxon Rank-Sum Test]] statistic is the permutation distribution of a rank sum, and [[Fisher's Exact Test]] is the permutation distribution of one cell of a 2x2 table given its margins ([[Nonparametric Statistics]]).

### Bio: sample-label permutation in gene set enrichment

A gene set score summarizes many genes, and genes of one pathway are often co-expressed. Two ways of building a null distribution exist:

```mermaid
flowchart LR
    X["expression matrix<br/>genes x samples"] --> S["permute SAMPLE labels<br/>(columns move whole)"]
    X --> G["permute GENE labels<br/>(random gene sets)"]
    S --> S1["gene-gene correlation kept<br/>null matches the real set"]
    G --> G1["set genes treated as independent<br/>null too narrow for co-expressed sets"]
    S1 --> OK["calibrated p-values"]
    G1 --> BAD["excess false positives"]
```

GSEA permutes the phenotype labels and recomputes the enrichment score of each set, so every permuted dataset keeps the correlation structure among genes.[^gsea] The simulation in the Computational representation makes the difference concrete: for a co-expressed set of 40 genes with **no** real change, random gene sets called it significant at 0.05 in 65 % of datasets, sample-label permutation in 5 %. The mean of 40 correlated $t$ statistics varies far more than the mean of 40 independent ones, and only the sample permutation reproduces that.

## Advanced (L3)

- **Exchangeability can fail under $H_0: \mu_A = \mu_B$.** If the variances differ and the group sizes are unequal, equal means do not make the observations exchangeable. With 5 samples of SD 3 against 25 of SD 1, a permutation test on the difference of means rejected 30 % of the time at nominal 5 % (Exercise 5). Permuting a **studentized** statistic (Welch's $t$) brings it close to 5 % (7.9 % here), which is why the $t$ statistic is a better default than the raw difference.
- **Restricted permutations encode the design.** Permuting within batches, within families or within strata keeps the structure that is not under test; sign-flipping encodes pairing. Freely permuting time points or adjacent genomic windows destroys autocorrelation that is part of the null, and the test becomes anti-conservative.
- **Permutations handle multiplicity jointly.** Permuting sample labels once and recomputing all 20,000 gene statistics keeps their correlation. Recording the **maximum** statistic over genes in each permutation gives a threshold $c$ with $P(\max_j |T_j| \ge c) \le \alpha$ when no gene is changed, so rejecting $|T_j| \ge c$ protects against any false positive under the complete null ([[Family-Wise Error Rate]]). Such thresholds adapt automatically to correlation between tests, unlike Bonferroni.
- **Granularity limits small p-values.** An exact test cannot go below $1/\binom{n}{n_A}$ (one-sided), and a Monte Carlo test cannot go below $1/(B + 1)$. In a screen, the smallest attainable p-value must be far below the corrected threshold, so permutation-based genome-wide analyses need many permutations or small sample-label spaces become useless (Exercises 1 and 3).
- **Conditioning.** A permutation test conditions on the observed values: it asks about this set of numbers, relabeled. This removes nuisance parameters such as the common distribution $F$ ([[Hypothesis Testing#Advanced (L3)]]), but the conclusion is about the labels, not about a population, unless the samples were drawn at random from one.

## Mathematical representation

- **Data**: $x = (x_1, \dots, x_n)$ with labels $\ell = (\ell_1, \dots, \ell_n) \in \{A, B\}^n$, $n_A$ of them equal to $A$. **Statistic**: $T(x, \ell)$, e.g. $\bar x_A - \bar x_B$.
- **Permutation set**: $\mathcal G$, the $\binom{n}{n_A}$ relabelings $\ell^g$ with $n_A$ labels $A$ (or a group of sign flips, or within-block permutations).
- **Exact p-value** (two-sided):
$$p = \frac{1}{|\mathcal G|} \sum_{g \in \mathcal G} \mathbf 1\big\{|T(x, \ell^g)| \ge |T(x, \ell)|\big\}.$$
  > [!tip] In plain words
  > Relabel the data in every possible way, recompute the statistic each time, and take the share of relabelings at least as extreme as the real one. With 20 possible relabelings, if 2 are that extreme, the real one included, $p = 0.1$.
- **Monte Carlo p-value** with $g_1, \dots, g_B$ drawn uniformly from $\mathcal G$: $\hat p = \dfrac{1 + \sum_{b=1}^B \mathbf 1\{|T(x, \ell^{g_b})| \ge |T(x, \ell)|\}}{B + 1}$.
- **Validity**: under $H_0$ the observed labeling is a uniform draw from $\mathcal G$ (exchangeability), so the rank of $T(x, \ell)$ among the $|\mathcal G|$ values is uniform (ties count against the observed value). Hence $P_{H_0}(p \le \alpha) \le \alpha$ for every $\alpha$. The same argument, applied to the $B + 1$ statistics $\{T(x, \ell), T(x, \ell^{g_1}), \dots\}$, which are exchangeable under $H_0$, makes $\hat p$ valid for any $B$.
- **Monte Carlo error**: $b \sim \mathrm{Binomial}(B, p)$, so $\mathrm{SE}(\hat p) \approx \sqrt{p(1 - p)/B}$ ([[Binomial Distribution]]).
- **Paired design**: differences $d_i$, statistic $\sum_i d_i$, $\mathcal G = \{\pm 1\}^n$ acting by $d_i \mapsto \varepsilon_i d_i$: $2^n$ equally likely sign patterns under $H_0$ (symmetric differences).

## Computational representation

Exact enumeration and the Monte Carlo version in the standard library, compared with Welch's test (SciPy) on the invented data of the worked example:

```python
import math
import random
import statistics
from itertools import combinations

from scipy import stats


def diff_means(a, b):
    return statistics.mean(a) - statistics.mean(b)


def exact_permutation_test(x, y, stat=diff_means):
    """Two-sided exact p-value: share of all C(n, len(x)) relabelings at least as extreme."""
    pooled, k = x + y, len(x)
    t_obs = stat(x, y)
    null = []
    for idx in combinations(range(len(pooled)), k):
        chosen = set(idx)
        null.append(stat([pooled[i] for i in idx],
                         [pooled[i] for i in range(len(pooled)) if i not in chosen]))
    extreme = sum(abs(t) >= abs(t_obs) - 1e-12 for t in null)
    return t_obs, extreme, len(null)


def mc_permutation_test(x, y, B, rng, stat=diff_means):
    """Monte Carlo p-value (b + 1) / (B + 1) from B random relabelings."""
    pooled, k = x + y, len(x)
    t_obs = stat(x, y)
    b = 0
    for _ in range(B):
        rng.shuffle(pooled)
        b += abs(stat(pooled[:k], pooled[k:])) >= abs(t_obs) - 1e-12
    return (b + 1) / (B + 1)


# Invented log2 expression of one gene in 5 control and 5 treated samples
control = [7.1, 6.8, 7.4, 6.9, 7.2]
treated = [7.9, 7.3, 8.4, 7.6, 8.1]
d, extreme, total = exact_permutation_test(treated, control)
print(f"difference {d:.2f}: {extreme} of {total} relabelings as extreme, exact p = {extreme / total:.4f}")
rng = random.Random(42)
for B in (999, 9999):
    print(f"Monte Carlo p, B = {B}: {mc_permutation_test(treated, control, B, rng):.4f}")
print(f"Welch t-test p = {stats.ttest_ind(treated, control, equal_var=False).pvalue:.4f}")
for p, B in ((0.05, 999), (0.01, 999), (0.001, 9999)):
    print(f"true p = {p}, B = {B}: Monte Carlo SE {math.sqrt(p * (1 - p) / B):.4f}")
```

```text
difference 0.78: 4 of 252 relabelings as extreme, exact p = 0.0159
Monte Carlo p, B = 999: 0.0210
Monte Carlo p, B = 9999: 0.0161
Welch t-test p = 0.0111
true p = 0.05, B = 999: Monte Carlo SE 0.0069
true p = 0.01, B = 999: Monte Carlo SE 0.0031
true p = 0.001, B = 9999: Monte Carlo SE 0.0003
```

The gene-set simulation of the Bio section, vectorized with NumPy: 300 datasets with no true change, a set of 40 co-expressed genes (correlation 0.5 through a shared sample factor) and 960 independent background genes; the set statistic is the mean $t$ of its genes.

```python
import numpy as np

rng = np.random.default_rng(2026)
n_per, set_size, n_background, rho = 8, 40, 960, 0.5   # all simulated: no gene is truly changed
labels = np.array([1] * n_per + [0] * n_per)
B, R = 999, 300


def gene_t(X, lab):
    """Pooled-variance t statistic of every gene (rows of X) for every labeling (columns of lab)."""
    n1 = lab.sum(axis=0)
    n0 = lab.shape[0] - n1
    m1, m0 = X @ lab / n1, X @ (1 - lab) / n0
    ss = (X ** 2) @ lab - n1 * m1 ** 2 + (X ** 2) @ (1 - lab) - n0 * m0 ** 2
    return (m1 - m0) / np.sqrt(ss / (n1 + n0 - 2) * (1 / n1 + 1 / n0))


perm_labels = np.stack([rng.permutation(labels) for _ in range(B)], axis=1)
false_pos = {"gene permutation": 0, "sample-label permutation": 0}
for _ in range(R):
    factor = rng.normal(size=2 * n_per)                       # one value per sample, shared by the set
    gene_set = np.sqrt(rho) * factor + np.sqrt(1 - rho) * rng.normal(size=(set_size, 2 * n_per))
    background = rng.normal(size=(n_background, 2 * n_per))
    s_obs = gene_t(gene_set, labels[:, None]).mean()          # set statistic: mean t of its genes
    t_bg = gene_t(background, labels[:, None])[:, 0]
    s_gene = np.array([rng.choice(t_bg, set_size, replace=False).mean() for _ in range(B)])
    s_sample = gene_t(gene_set, perm_labels).mean(axis=0)     # whole samples move together
    for name, null in (("gene permutation", s_gene), ("sample-label permutation", s_sample)):
        false_pos[name] += (1 + np.sum(np.abs(null) >= abs(s_obs))) / (B + 1) <= 0.05
for name, v in false_pos.items():
    print(f"{name:25s}: p <= 0.05 in {v} of {R} null datasets ({v / R:.2f})")
```

```text
gene permutation         : p <= 0.05 in 194 of 300 null datasets (0.65)
sample-label permutation : p <= 0.05 in 14 of 300 null datasets (0.05)
```

SciPy offers `scipy.stats.permutation_test` for the general case; writing the loop once shows what it does.

## Worked example

> [!example] One gene, 5 control versus 5 treated samples (invented data above)
> 1. **Statistic**: means 7.86 (treated) and 7.08 (control), difference $t_{\text{obs}} = 0.78$ log2 units.
> 2. **Relabelings**: choosing which 5 of the 10 values are "treated" gives $\binom{10}{5} = 252$ labelings, each equally likely under $H_0$.
> 3. **Null distribution**: the figure. Two labelings reach $|T| = 0.82$ (swap 7.3 and 7.4 between groups, and its mirror) and two reach 0.78 (the observed one and its mirror).
> 4. **p-value**: $4/252 = 0.0159$. Monte Carlo with $B = 9{,}999$ gives 0.0161; with $B = 999$, 0.0210, within about one Monte Carlo SE.
> 5. **Comparison**: Welch's test gives 0.011. The two agree on the conclusion; the permutation p-value needs no normality assumption but is limited to multiples of $1/252$.

## Common misconceptions

> [!warning] "Permutation tests make no assumptions"
> They drop the distributional assumption, not exchangeability. Batches, pairing, unequal variances with unequal sizes, or correlated observations all break it, and the test can then reject far too often (30 % instead of 5 % in the Advanced example).

> [!warning] "With B permutations, p = b / B"
> That estimator can return 0, which is not a valid p-value and wrecks any later correction. Use $(b + 1)/(B + 1)$, which is valid for any $B$.

> [!warning] "In enrichment analysis, shuffling genes is as good as shuffling samples"
> Random gene sets treat genes as independent. Co-expressed sets then look enriched by chance: 65 % false positives at 0.05 in the simulation, against 5 % with sample-label permutation.[^gsea]

> [!warning] "A permutation test of means tests equality of means"
> Its null is that the labels do not matter, i.e. identical distributions. The difference of means makes it sensitive to location shifts, but a significant result can also come from a difference in spread when group sizes differ.

## Exercises

> [!question] Exercise 1 (L2)
> How many relabelings exist for 3 versus 3 samples, and for 4 versus 4? What is the smallest two-sided exact p-value in each case (difference of means, no ties)? What does this imply for an RNA-seq experiment with 3 replicates per condition?

> [!success]- Solution
> $\binom{6}{3} = 20$ and $\binom{8}{4} = 70$. The observed labeling and its mirror image (groups swapped) are always equally extreme, so the smallest two-sided p-value is $2/20 = 0.1$ and $2/70 = 0.029$. With 3 versus 3, a permutation test of a single gene can never reach 0.05, and after a multiple-testing correction nothing can be significant: sample-label permutation needs enough samples.

> [!question] Exercise 2 (L2)
> Four tumor/normal pairs give expression differences $1.2, 0.8, 1.5, -0.3$. Run the exact sign-flip test with the statistic $\sum d_i$, two-sided.

> [!success]- Solution
> $\sum d_i = 3.2$. The 16 sign patterns give sums $\pm 1.2 \pm 0.8 \pm 1.5 \pm 0.3$. At least as extreme in absolute value: $+3.8$ (all positive), $+3.2$ (observed), and their mirrors $-3.8$, $-3.2$. Any other flip lowers the absolute sum below 3.2 (flipping 0.8 gives at most 2.2). So $p = 4/16 = 0.25$: four pairs cannot give strong evidence, whatever the data.

> [!question] Exercise 3 (L2)
> A Monte Carlo permutation p-value near 0.001 should have a standard error of at most 10 % of its value. How many permutations are needed? In a screen of $m = 20{,}000$ genes where the Benjamini-Hochberg cutoff for the 100th gene is $100 \times 0.05 / 20{,}000$, what is the minimum $B$ for that cutoff to be reachable at all?

> [!success]- Solution
> $\sqrt{p(1-p)/B} \le 10^{-4}$ gives $B \ge 0.001 \times 0.999 / 10^{-8} \approx 99{,}900$, about $10^5$. The cutoff is $2.5 \times 10^{-4}$; the smallest Monte Carlo p-value is $1/(B + 1)$, so $B \ge 3{,}999$ just to reach it, and many more to rank genes reliably near it ([[Benjamini-Hochberg Procedure]]).

> [!question] Exercise 4 (L3)
> In the Bio simulation, the set statistic is the mean of $k = 40$ gene $t$ statistics with pairwise correlation about $\rho = 0.5$. Using $\mathrm{Var}(\bar T) = \frac{\sigma^2}{k}[1 + (k - 1)\rho]$ ([[Sampling Distribution]]), by what factor is the null variance underestimated by random gene sets? Why does sample-label permutation get it right?

> [!success]- Solution
> Random independent genes give $\sigma^2/k$; the real set has $\frac{\sigma^2}{k}(1 + 39 \times 0.5) = 20.5\,\sigma^2/k$. The gene-permutation null is about 20 times too narrow in variance (4.5 times in SD), so ordinary fluctuations of the set look extreme. Permuting sample labels moves whole columns, so each permuted dataset contains the same shared factor and the same correlation, and the permutation distribution of the mean has the right spread.

> [!question] Exercise 5 (L3, Python)
> Simulate 2,000 datasets with equal means, 5 observations of SD 3 and 25 of SD 1. For each, run a 499-permutation test with the raw difference of means and with Welch's $t$ as statistic. Report the type I error of each at 0.05 and explain the difference.

> [!success]- Solution
> ```python
> import numpy as np
>
> rng = np.random.default_rng(3)
> nA, nB, R, B = 5, 25, 2000, 499          # equal means, SD 3 in the small group, SD 1 in the large one
>
>
> def diff(a, b):
>     return a.mean(axis=0) - b.mean(axis=0)
>
>
> def welch(a, b):
>     return diff(a, b) / np.sqrt(a.var(axis=0, ddof=1) / len(a) + b.var(axis=0, ddof=1) / len(b))
>
>
> rejections = {"difference of means": 0, "Welch t statistic": 0}
> for _ in range(R):
>     pooled = np.concatenate([rng.normal(0, 3, nA), rng.normal(0, 1, nB)])
>     P = pooled[np.argsort(rng.random((B, nA + nB)), axis=1)].T   # columns = random relabelings
>     for name, f in (("difference of means", diff), ("Welch t statistic", welch)):
>         t_obs = f(pooled[:nA, None], pooled[nA:, None])[0]
>         p = (1 + np.sum(np.abs(f(P[:nA], P[nA:])) >= abs(t_obs))) / (B + 1)
>         rejections[name] += p <= 0.05
> for name, v in rejections.items():
>     print(f"{name:20s}: type I error {v / R:.3f} at nominal 0.05")
> ```
> Output: `difference of means : type I error 0.302` and `Welch t statistic   : type I error 0.079`. Shuffling mixes the noisy small group into the large one, so the permutation distribution of the raw difference is much narrower than its real sampling distribution under equal means. Studentizing divides by an estimate of the real spread, which makes the statistic nearly pivotal and the test nearly valid.

## Mastery checklist

- [ ] 1 Recognized: I can say what a permutation test shuffles and how its p-value is computed.
- [ ] 2 Understood: I can explain exchangeability, why $(b + 1)/(B + 1)$ is used, and why GSEA permutes samples rather than genes.
- [ ] 3 Practiced: I can implement exact, Monte Carlo, sign-flip and within-batch permutation tests and give their smallest attainable p-values.
- [ ] 4 Applied: I tested a statistic without a known null distribution on real data (a gene set score, a correlation) with a seeded, reported permutation scheme.
- [ ] 5 Explained: I can explain when exchangeability fails (unequal variances, batches, autocorrelation), why studentized statistics help, and how max-statistic permutations control multiplicity.

## References

[^isl13]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 13 "Multiple Testing" (re-sampling approach to p-values: permuting the labels to build the null distribution of a statistic).
[^gsea]: [[Subramanian 2005 - Gene Set Enrichment Analysis]], *PNAS* 102(43):15545-15550 (phenotype-label permutation preserving gene-gene correlation).
