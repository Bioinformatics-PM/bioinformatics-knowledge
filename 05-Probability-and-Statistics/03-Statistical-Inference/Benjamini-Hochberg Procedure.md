---
aliases:
  - BH Procedure
  - Benjamini-Hochberg Correction
  - BH Adjustment
  - Step-Up Procedure
  - Procédure de Benjamini-Hochberg
tags:
  - type/algorithm
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[False Discovery Rate]]"
  - "[[Multiple Testing Correction]]"
  - "[[P-Value]]"
  - "[[Sorting]]"
related:
  - "[[Family-Wise Error Rate]]"
  - "[[Q-Value]]"
  - "[[Differential Expression Analysis]]"
  - "[[Statistical Power]]"
  - "[[Big O Notation]]"
projects: []
sources:
  - "[[Benjamini 1995 - Controlling the False Discovery Rate]]"
  - "[[Benjamini 2001 - The Control of the False Discovery Rate in Multiple Testing Under Dependency]]"
  - "[[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]]"
  - "[[Bioconductor]]"
  - "[[Storey 2003 - Statistical Significance for Genomewide Studies]]"
---

# Benjamini-Hochberg Procedure

> [!abstract]
> Given thousands of p-values, the Benjamini-Hochberg procedure sorts them, draws the line $i\,q/m$, and calls every hypothesis up to the last p-value that falls below that line: the result is a list whose expected share of false discoveries is at most $q$.

## Problem

- **Input**: p-values $p_1, \dots, p_m$ of $m$ hypotheses and a target false discovery rate $q$ (often 0.05 or 0.1).
- **Output**: the set of rejected hypotheses, or equivalently one **adjusted p-value** per hypothesis, to compare with $q$.
- **Guarantee**: $\mathrm{FDR} \le \frac{m_0}{m} q \le q$ for independent test statistics,[^bh] and under positive dependence of the kind found in many applications.[^by]
- **Biological use**: the "adjusted p-value" column of differential expression tables. DESeq2's `padj` is the BH adjustment of the Wald test p-values by default ([[Differential Expression Analysis]]).[^love][^bioc]

## Intuition

If every p-value below a cutoff $t$ is called, about $m t$ of the calls are expected to be false when all hypotheses are null (uniform p-values), and $R(t)$ calls are made. Keeping the estimated false share $m t / R(t)$ at most $q$, and taking the cutoff as large as possible, gives the procedure ([[False Discovery Rate#Estimating the FDP at a threshold]]). Only the observed p-values matter as cutoffs: at $t = p_{(i)}$, exactly $i$ calls are made, so the condition becomes $m\,p_{(i)}/i \le q$, i.e. $p_{(i)} \le i\,q/m$.

The threshold grows with the rank: the first p-value faces Bonferroni's $q/m$, the $i$-th faces $i$ times more. Many small p-values together make each of them more credible, which is where the power of FDR control comes from.

## Mathematical formulation

Sort the p-values $p_{(1)} \le \dots \le p_{(m)}$, with $H_{(i)}$ the matching hypotheses. Let

$$k = \max\left\{ i \in \{1, \dots, m\} : p_{(i)} \le \frac{i}{m}\,q \right\}$$

and reject $H_{(1)}, \dots, H_{(k)}$ (nothing if no $i$ qualifies).[^bh] The rule is **step-up**: it looks for the **largest** qualifying rank, so a p-value above its own line is still rejected if a later one falls below its line. The **adjusted p-values** are

$$\tilde p_{(i)} = \min_{j \ge i} \min\left(1, \frac{m\, p_{(j)}}{j}\right),$$

and $H_{(i)}$ is rejected at level $q$ exactly when $\tilde p_{(i)} \le q$. The minimum over $j \ge i$ makes them monotone in the p-values.

> [!tip] In plain words
> Each rank has its own threshold: $q/m$ for the smallest p-value, twice that for the second, and so on. $k$ is the last rank that passes. With 5 tests and $q = 0.05$, the thresholds are 0.01, 0.02, 0.03, 0.04 and 0.05.
>
> Multiply each p-value by the number of tests, divide by its rank, and cap at 1. Then each rank takes the smallest result found there or further down. For 0.01, 0.04 and 0.045, this gives 0.03, 0.06 and 0.045, then 0.03, 0.045 and 0.045.

## Algorithm

```text
BH(p[1..m], q):
    order <- indices sorting p increasingly            # O(m log m)
    k <- 0
    for i from m down to 1:                            # step-up: scan from the largest
        if p[order[i]] <= i * q / m:
            k <- i; break
    return {order[1], ..., order[k]}

BH_ADJUST(p[1..m]):
    order <- indices sorting p increasingly
    running <- 1
    for i from m down to 1:                            # cumulative minimum from the top
        running <- min(running, m * p[order[i]] / i)
        adj[order[i]] <- running
    return adj
```

![[benjamini-hochberg-step-up-plot.svg]]

The figure is the worked example: sorted p-values against their rank, the line $i\,q/m$, and the rejected ranks 1 to 5 (rank 3 lies above its line, but rank 5 lies below its own).

## Complexity

| | Time | Space |
|---|---|---|
| Benjamini-Hochberg (sort, then one pass) | $O(m \log m)$ | $O(m)$ |
| Bonferroni (no sort) | $O(m)$ | $O(1)$ beyond the input |
| BH on p-values already sorted | $O(m)$ | $O(m)$ |

Sorting dominates ([[Sorting]], [[Big O Notation]]); for $m = 20{,}000$ genes or $10^7$ variants this is negligible next to computing the p-values.

## Implementation

Standard library, checked against SciPy's `false_discovery_control`, on the invented p-values of the worked example:

```python
def bh_adjust(p):
    """Benjamini-Hochberg adjusted p-values, in the original order. O(m log m)."""
    m = len(p)
    order = sorted(range(m), key=p.__getitem__, reverse=True)   # largest p first
    adj, running = [0.0] * m, 1.0
    for idx, i in enumerate(order):
        rank = m - idx                                            # rank of p[i] in increasing order
        running = min(running, m * p[i] / rank)                   # step-up: cumulative minimum
        adj[i] = running
    return adj


def bh_reject(p, q):
    """Indices rejected at FDR level q: the k smallest, k = max{i : p_(i) <= i q / m}."""
    m = len(p)
    order = sorted(range(m), key=p.__getitem__)
    k = max((i for i in range(1, m + 1) if p[order[i - 1]] <= i * q / m), default=0)
    return sorted(order[:k])


p = [0.0002, 0.0009, 0.0160, 0.0175, 0.0230, 0.0390, 0.0710, 0.2100, 0.5300, 0.8800]  # invented
q, m = 0.05, len(p)
adj = bh_adjust(p)
print(" i   p_(i)   i*q/m   below  adjusted")
for i, (x, a) in enumerate(zip(sorted(p), [adj[j] for j in sorted(range(m), key=p.__getitem__)]), 1):
    print(f"{i:2d}  {x:.4f}  {i * q / m:.4f}  {'yes' if x <= i * q / m else 'no ':3s}   {a:.4f}")
print("rejected (0-based):", bh_reject(p, q), "| adjusted <= q:", [i for i in range(m) if adj[i] <= q])

from scipy.stats import false_discovery_control
print("matches SciPy:", all(abs(a - b) < 1e-12 for a, b in zip(adj, false_discovery_control(p))))
harmonic = sum(1 / i for i in range(1, 20_001))
print(f"BY factor for m = 20,000: {harmonic:.2f}, so BY runs BH at q = {0.05 / harmonic:.4f}")
```

```text
 i   p_(i)   i*q/m   below  adjusted
 1  0.0002  0.0050  yes   0.0020
 2  0.0009  0.0100  yes   0.0045
 3  0.0160  0.0150  no    0.0438
 4  0.0175  0.0200  yes   0.0438
 5  0.0230  0.0250  yes   0.0460
 6  0.0390  0.0300  no    0.0650
 7  0.0710  0.0350  no    0.1014
 8  0.2100  0.0400  no    0.2625
 9  0.5300  0.0450  no    0.5889
10  0.8800  0.0500  no    0.8800
rejected (0-based): [0, 1, 2, 3, 4] | adjusted <= q: [0, 1, 2, 3, 4]
matches SciPy: True
BY factor for m = 20,000: 10.48, so BY runs BH at q = 0.0048
```

## Worked example

> [!example] Ten p-values at $q = 0.05$ (table above)
> 1. **Sort** and compute the line $i \times 0.05/10$: $0.005, 0.010, \dots, 0.050$.
> 2. **Find the largest rank below the line**, scanning from the top: ranks 10 to 6 are above ($0.039 > 0.030$ at rank 6); rank 5: $0.023 \le 0.025$. So $k = 5$.
> 3. **Reject ranks 1 to 5**, including rank 3 although $0.016 > 0.015$: step-up rewards the cluster of small p-values that follows it.
> 4. **Adjusted p-values**: from the top, $\tilde p_{(10)} = 0.88$, $\tilde p_{(9)} = \min(0.88, 10 \times 0.53/9) = 0.5889$, ..., $\tilde p_{(5)} = 10 \times 0.023/5 = 0.046$, $\tilde p_{(4)} = \min(0.046, 10 \times 0.0175/4) = 0.04375$, $\tilde p_{(3)} = \min(0.04375, 10 \times 0.016/3 = 0.0533) = 0.04375$. Five values are $\le 0.05$, the same five calls.
> 5. **Compare**: Bonferroni ($0.005$) and Holm both reject only 2 ([[Family-Wise Error Rate]]).

## Limitations

> [!warning] Dependence between tests
> The 1995 proof assumes independent test statistics.[^bh] Control extends to positive regression dependency on the true nulls (PRDS), which covers, for example, comparisons of many treatments with one control and positively correlated normal statistics.[^by] In simulation (Exercise 5), equicorrelated tests ($\rho = 0.5$) gave a realized FDR of 0.027 for a target of 0.045, conservative on average, but correlation makes the FDP of single experiments much more variable. For arbitrary dependence, the Benjamini-Yekutieli version runs BH at $q/\sum_{i=1}^m 1/i$, about $q/10.5$ for 20,000 tests, at a large cost in power.[^by]

> [!warning] The family must be fixed without looking
> BH thresholds depend on $m$. Adding hypotheses that cannot be significant (genes with no reads) lowers every threshold and costs discoveries (Exercise 3); removing hypotheses after seeing their p-values, or re-running on the "promising" subset, breaks the guarantee. Filters must ignore the test results ([[Multiple Testing Correction#Advanced (L3)]]).

> [!warning] Valid, continuous p-values
> BH assumes null p-values are uniform or conservative. Miscalibrated tests (a missing covariate, an underestimated variance) pass their bias to the adjusted values; discrete p-values from low counts make BH conservative ([[P-Value#Reading the four shapes]]).

> [!warning] An adjusted p-value is not a per-gene probability
> $\tilde p_i$ is the smallest FDR level at which the list would include gene $i$. The list's FDR is an average; genes near the cutoff are more often null than the list as a whole ([[False Discovery Rate#Advanced (L3)]]).

## Variants and successors

- **Benjamini-Yekutieli (2001)**: BH at $q/\sum 1/i$, valid under any dependence.[^by]
- **Adaptive BH and q-values**: estimate the null fraction $\pi_0$ and run BH at $q/\hat\pi_0$; Storey and Tibshirani's q-values report per feature the FDR at which it would be called ([[Q-Value]]).[^storey]
- **Holm and Bonferroni**: control the [[Family-Wise Error Rate]] instead; Holm is step-down, BH is step-up.
- **Empirical FDR**: decoys or sample swaps replace the p-value model when it is doubtful ([[False Discovery Rate#Bio: two ways to get an FDR]]).

## Advanced (L3)

**Why BH gives exactly $\pi_0 q$ under independence.** Assume continuous, uniform null p-values independent of all other p-values. For a null $H_i$, let $R^{(i)}$ be the number of rejections BH makes when $p_i$ is replaced by 0. If $H_i$ is rejected with $R = k$ rejections in total, then $p_i \le kq/m$ and setting $p_i$ to 0 changes nothing, so $R^{(i)} = k$. Hence

$$E\left[\frac{\mathbf 1\{H_i \text{ rejected}\}}{\max(R, 1)}\right] = \sum_{k=1}^m \frac1k P\Big(p_i \le \frac{kq}{m},\ R^{(i)} = k\Big) = \sum_{k=1}^m \frac1k \cdot \frac{kq}{m} P(R^{(i)} = k) = \frac qm,$$

using that $R^{(i)}$ depends only on the other p-values, independent of $p_i$, and $\sum_k P(R^{(i)} = k) = 1$. Summing over the $m_0$ true nulls gives $\mathrm{FDR} = \frac{m_0}{m}\,q = \pi_0 q$. The simulations reproduce it: mean FDP 0.0457 for $\pi_0 q = 0.045$ in the [[False Discovery Rate]] note, 0.0445 in Exercise 5. The gap $q - \pi_0 q$ is unused error budget, which the adaptive variants recover by estimating $\pi_0$.

> [!tip] In plain words
> A rejected null counts for $1/k$ when the list holds $k$ rejections. A longer list is easier to enter, in proportion to $k$, but each entry weighs less, also in proportion to $k$. The two effects cancel, so each true null contributes $q/m$ on average.

## Exercises

> [!question] Exercise 1 (L2)
> Apply BH to $0.001, 0.008, 0.039, 0.041, 0.042, 0.60$ at $q = 0.05$ and at $q = 0.10$, and compute the adjusted p-values.

> [!success]- Solution
> $m = 6$. At $q = 0.05$ the line is $0.0083, 0.0167, 0.025, 0.0333, 0.0417, 0.05$: from the top, $0.60 > 0.05$, $0.042 > 0.0417$, $0.041 > 0.0333$, $0.039 > 0.025$, $0.008 \le 0.0167$: $k = 2$. At $q = 0.10$ the line doubles: $0.042 \le 0.0833$, so $k = 5$. Adjusted (from the top): $0.60$; $\min(0.60, 6 \times 0.042/5) = 0.0504$; $\min(0.0504, 0.0615) = 0.0504$; $\min(0.0504, 0.078) = 0.0504$; $\min(0.0504, 0.024) = 0.024$; $\min(0.024, 0.006) = 0.006$. Two values $\le 0.05$, five $\le 0.10$: a cluster of p-values just above a line moves in or out together.

> [!question] Exercise 2 (L2)
> Prove that $\tilde p_{(i)} \le q$ if and only if $H_{(i)}$ is rejected by BH at level $q$.

> [!success]- Solution
> If $H_{(i)}$ is rejected, then $i \le k$ with $p_{(k)} \le kq/m$, so $\tilde p_{(i)} \le m p_{(k)}/k \le q$. Conversely, if $\tilde p_{(i)} \le q$, some $j \ge i$ has $m p_{(j)}/j \le q$, i.e. $p_{(j)} \le jq/m$, so $k \ge j \ge i$ and $H_{(i)}$ is rejected.

> [!question] Exercise 3 (L2)
> Add ten p-values equal to 1 (genes with zero reads, tested anyway) to the ten p-values of the worked example. How many hypotheses does BH reject at $q = 0.05$ now?

> [!success]- Solution
> $m = 20$, line $i \times 0.0025$. Rank 1: $0.0002 \le 0.0025$; rank 2: $0.0009 \le 0.005$; rank 3: $0.016 > 0.0075$, rank 4: $0.0175 > 0.010$, rank 5: $0.023 > 0.0125$, and no later rank falls below its line. Only 2 rejections instead of 5: untestable hypotheses dilute the procedure, which is why they are filtered before testing.

> [!question] Exercise 4 (L3)
> For $m = 20{,}000$, compare the threshold for the 100th smallest p-value under BH and under Benjamini-Yekutieli at $q = 0.05$, and the Bonferroni threshold.

> [!success]- Solution
> BH: $100 \times 0.05/20{,}000 = 2.5 \times 10^{-4}$. BY: divide by $\sum_{i \le 20{,}000} 1/i = 10.48$, giving $2.39 \times 10^{-5}$. Bonferroni: $2.5 \times 10^{-6}$. BY sits between BH and Bonferroni, about ten times stricter than BH.

> [!question] Exercise 5 (L3, Python)
> Simulate 1,000 screens of 1,000 two-sided z tests (100 with mean shift 3) with independent statistics and with equicorrelation $\rho = 0.5$. Report the realized FDR and the mean number of discoveries of BH and BY at $q = 0.05$.

> [!success]- Solution
> ```python
> import numpy as np
> from scipy.stats import false_discovery_control, norm
>
> rng = np.random.default_rng(2001)
> reps, m, m1, q = 1000, 1000, 100, 0.05         # simulated screens, last 100 tests truly non-null
> is_null = np.arange(m) < m - m1
> for rho in (0.0, 0.5):                          # equicorrelated z statistics
>     z = np.sqrt(rho) * rng.normal(size=(reps, 1)) + np.sqrt(1 - rho) * rng.normal(size=(reps, m))
>     z[:, ~is_null] += 3.0
>     p = 2 * norm.sf(np.abs(z))
>     for method in ("bh", "by"):
>         rej = false_discovery_control(p, axis=1, method=method) <= q
>         R, V = rej.sum(axis=1), (rej & is_null).sum(axis=1)
>         print(f"rho = {rho}: {method.upper()} FDR {np.mean(V / np.maximum(R, 1)):.4f}"
>               f" (pi0 q = {0.9 * q:.3f}), mean discoveries {R.mean():.1f}")
> ```
> Output: independent, BH 0.0445 with 51.9 discoveries, BY 0.0062 with 21.1; $\rho = 0.5$, BH 0.0268 with 50.5, BY 0.0047 with 23.3. BH hits $\pi_0 q$ under independence and stays below it here under positive correlation; BY is valid in general but finds less than half as many effects.

## Mastery checklist

- [ ] 1 Recognized: I can state the input, output and guarantee of the BH procedure.
- [ ] 2 Understood: I can explain the line $iq/m$, the step-up rule and why adjusted p-values reproduce the decisions.
- [ ] 3 Practiced: I can run BH by hand and implement it in $O(m \log m)$ with adjusted p-values, checked against a library.
- [ ] 4 Applied: I read and recomputed the `padj` column of a real differential expression table and chose the FDR level.
- [ ] 5 Explained: I can prove FDR $= \pi_0 q$ under independence and explain dependence, BY, adaptive variants and the effect of the family size.

## References

[^bh]: [[Benjamini 1995 - Controlling the False Discovery Rate]], *J R Stat Soc B* 57(1):289-300 (the step-up procedure, proved to control the FDR for independent test statistics).
[^by]: [[Benjamini 2001 - The Control of the False Discovery Rate in Multiple Testing Under Dependency]], *The Annals of Statistics* 29(4):1165-1188 (PRDS; the $q/\sum 1/i$ version).
[^love]: [[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]], *Genome Biology* 15:550 (Wald tests per gene; multiple-test adjustment of the gene list).
[^bioc]: [[Bioconductor]], DESeq2 reference manual, `results()` (default `pAdjustMethod = "BH"`, output column `padj`); tool documentation, cited with the paper above.
[^storey]: [[Storey 2003 - Statistical Significance for Genomewide Studies]], *PNAS* 100(16):9440-9445 (q-values).
