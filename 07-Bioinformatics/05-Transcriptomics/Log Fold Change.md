---
aliases:
  - LFC
  - log2 Fold Change
  - log2FC
  - logFC
  - MA Plot
  - Logarithme du rapport d'expression
tags:
  - type/concept
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Logarithm]]"
  - "[[Count Normalization]]"
  - "[[Count Matrix]]"
  - "[[Scatter Plot]]"
related:
  - "[[Effect Size]]"
  - "[[P-Value]]"
  - "[[Multiple Testing Correction]]"
  - "[[Differential Expression Analysis]]"
  - "[[Size Factor Estimation]]"
  - "[[Data Transformation]]"
  - "[[Negative Binomial Distribution]]"
  - "[[Empirical Bayes]]"
  - "[[Quantitative Polymerase Chain Reaction]]"
  - "[[Heatmap]]"
projects: []
sources:
  - "[[Modern Statistics for Modern Biology (Holmes)]]"
  - "[[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]]"
  - "[[Livak 2001 - Analysis of Relative Gene Expression Data Using Real-Time Quantitative PCR]]"
  - "[[Anders 2010 - Differential Expression Analysis for Sequence Count Data]]"
---

# Log Fold Change

> [!abstract]
> A log fold change expresses how much a gene's expression changed between two conditions on a base-2 logarithmic scale: +1 is a doubling, −1 a halving, 0 no change. It is the effect size of expression studies, the x-axis of volcano plots and the y-axis of MA plots.

## Definition

The **fold change** of gene $g$ from condition $A$ to condition $B$ is the ratio $\mathrm{FC}_g = \mu_{gB} / \mu_{gA}$ of its normalized expression levels; the **log fold change** is
$$\mathrm{LFC}_g = \log_2 \frac{\mu_{gB}}{\mu_{gA}} = \log_2 \mu_{gB} - \log_2 \mu_{gA}.$$

> [!tip] In plain words
> How many doublings from $A$ to $B$. From 10 to 40 there are two doublings, so 2; from 40 to 10, $-2$; no change gives 0. A rise and a fall by the same factor get the same number with opposite signs.

Base 2 makes the unit a doubling ([[Logarithm]]).[^holmes] In count models of RNA-seq, the LFC is a model coefficient: with $\log_2 q_{gj} = x_j \cdot \beta_g$ and a design with an intercept and an indicator of condition $B$, the coefficient of the indicator is the LFC of gene $g$.[^love] Its two standard displays are the **MA plot** (LFC against mean log expression) and the **volcano plot** (evidence against LFC; [[Effect Size#Bio: the volcano plot]]).

## Why it matters

- **Every differential expression table has an LFC column**, next to a p-value and an adjusted p-value; filtering, ranking and gene set analyses start from it ([[Differential Expression Analysis]]).
- **It is the effect size**: a tiny p-value with an LFC of 0.1 is a 7 % change, often biologically irrelevant ([[Effect Size]]).
- **It connects assays.** RT-qPCR reports $2^{-\Delta\Delta C_T}$, a fold change whose $\log_2$ is $-\Delta\Delta C_T$; RNA-seq LFCs are validated against it ([[Quantitative Polymerase Chain Reaction]]).[^livak]
- **Its noise depends on the count.** The same LFC means much less for a gene with 5 reads than for one with 5,000, which shapes MA and volcano plots and motivates shrinkage (Advanced).[^love]

## Core (L2)

### Why a log scale

| Fold change | 1/8 | 1/4 | 1/2 | 1 | 2 | 4 | 8 |
|---|---|---|---|---|---|---|---|
| LFC | −3 | −2 | −1 | 0 | +1 | +2 | +3 |

- **Symmetry.** A doubling and a halving are $+1$ and $-1$, at the same distance from 0; on the ratio scale they are 2 and 0.5, and all decreases are squeezed into $(0, 1)$.
- **Additivity.** Successive changes add: a 2-fold then 4-fold increase is $1 + 2 = 3$, an 8-fold change.
- **Averages.** The mean of LFCs is the log of the geometric mean of fold changes ([[Logarithm#Deeper (L2)]]).
- **Non-integer values**: LFC 0.58 is $2^{0.58} = 1.5$-fold; LFC $-0.32$ is 0.8-fold, a 20 % decrease.

### From counts to an LFC

1. **Normalize** the counts so that samples are comparable: size factors, not raw counts or totals ([[Count Normalization]], [[Size Factor Estimation]]).[^anders2010]
2. **Summarize each condition**, usually by the mean of the normalized counts of its replicates.
3. **Take the log ratio**, adding a small **pseudocount** $c$ when a mean can be 0: $\log_2\frac{\bar y_B + c}{\bar y_A + c}$. The pseudocount avoids $\log 0$ but pulls the LFC of weakly expressed genes toward 0, more for larger $c$ (Exercise 5).

The log of the ratio of means and the mean of the log ratios are not the same number; they differ most when replicates vary a lot (Jensen's inequality). Model-based LFCs from a negative binomial GLM are a third, better-behaved estimate.[^love]

### Reading an MA plot

An MA plot puts each gene at $A$ = mean of the two $\log_2$ levels (overall expression) and $M$ = LFC (change).[^holmes] Read it in three steps:

1. **The center line.** Most genes do not change, so the cloud should be centered on $M = 0$. A cloud centered elsewhere, or bending with $A$, points to a normalization problem.
2. **The funnel.** At low $A$, $M$ spreads widely: counting noise is large when counts are small. The same vertical distance means less at the left than at the right.
3. **The flagged genes.** Genes called significant usually lie far from 0 at high $A$; at low $A$, even large $|M|$ often fails to be significant.

![[replicate-scatter-ma-plot.svg]]

The figure, from [[Scatter Plot#The MA plot]], compares two technical replicates: no gene truly changes, yet low-count genes reach $|M| = 2$. In a comparison of conditions, the same funnel is the background against which real changes must stand out.

### Reading a volcano plot

A volcano plot puts each gene at $x$ = LFC and $y = -\log_{10} p$ (often the adjusted p-value; [[P-Value]], [[Multiple Testing Correction]]). Thresholds on both axes delimit four zones: large and well supported (the upper wings), small but precise (top center: often very highly expressed genes), large but uncertain (bottom wings: often low counts), and noise (bottom center). The simulation and figure are in [[Effect Size#Bio: the volcano plot]]:

![[volcano-plot-effect-versus-evidence.svg]]

## Advanced (L3)

### How noisy is an LFC?

For a count $X$ with mean $\mu$ and variance $\mathrm{Var}(X)$, the delta method gives $\mathrm{Var}(\log_2 X) \approx \mathrm{Var}(X) / (\mu \ln 2)^2$. With the negative binomial variance $\mu + \alpha\mu^2$ used for RNA-seq counts,[^love]
$$\mathrm{SD}(\log_2 X) \approx \frac{1}{\ln 2}\sqrt{\frac{1}{\mu} + \alpha}.$$

> [!tip] In plain words
> Two sources of noise under the root: counting, which fades as the average count $\mu$ grows, and $\alpha$, which stays. With $\alpha = 0.04$, the noise does not go below about 0.29, however deep the sequencing.

Two regimes follow: at low counts the Poisson term $1/\mu$ dominates and the noise falls with depth; at high counts it levels off at $\sqrt{\alpha}/\ln 2$, set by biological variation between replicates, which more sequencing cannot reduce. The simulation in the Computational representation checks this, and the funnel of the MA plot is its picture.

### Shrinkage

Because low-count LFCs are so noisy, ranking genes by raw LFC puts weakly expressed genes with a few reads at the top. DESeq2 computes moderated (shrunken) LFCs, which share information across genes and pull noisy estimates toward 0 while leaving well-measured ones almost unchanged ([[Empirical Bayes]]).[^love] Shrunken LFCs are the ones to rank, plot and pass to gene set analyses; tests are done on the model, not on the shrunken values ([[Differential Expression Analysis]]).

### Thresholds

Filtering genes by $p$ and then by $|\mathrm{LFC}| \ge 1$ selects genes whose **estimated** change exceeds two-fold, but the test was of "no change at all": the true change of such a gene can still be below two-fold. Testing whether $|\beta|$ exceeds a threshold is a different null hypothesis, $H_0: |\beta| \le \tau$ ([[Hypothesis Testing]]), and gives fewer, more defensible calls.

## Mathematical representation

- **LFC and FC.** $\mathrm{LFC} = \log_2 \mathrm{FC}$, $\mathrm{FC} = 2^{\mathrm{LFC}}$; $\mathrm{LFC}(B/A) = -\mathrm{LFC}(A/B)$.
- **MA coordinates.** For levels $a$ and $b$: $M = \log_2 b - \log_2 a$, $A = \tfrac{1}{2}(\log_2 a + \log_2 b) = \log_2 \sqrt{ab}$, the $\log_2$ of the geometric mean. The map $(\log_2 a, \log_2 b) \mapsto (A, M)$ is a 45° rotation of the scatter plot, up to scaling.
- **Pseudocount.** $\mathrm{LFC}_c = \log_2 \frac{b + c}{a + c}$; for $a, b \gg c$, $\mathrm{LFC}_c \approx \mathrm{LFC}$; for $a = 0$, $\mathrm{LFC}_c = \log_2(1 + b/c)$, finite and dependent on $c$.
- **Model.** $K_{gj} \sim \mathrm{NB}(\mu_{gj}, \alpha_g)$, $\mu_{gj} = s_j q_{gj}$, $\log_2 q_{gj} = \beta_{g0} + \beta_{g1} x_j$ with $x_j = 1$ in condition $B$: $\beta_{g1} = \log_2(q_{gB}/q_{gA})$ is the LFC.[^love]
- **Noise of a two-group LFC.** With $n$ replicates per group and means $\mu_A$, $\mu_B$ (after normalization), the LFC of group means has, to first order,
$$\mathrm{SD}(\widehat{\mathrm{LFC}}) \approx \frac{1}{\ln 2}\sqrt{\frac{1}{n}\left(\frac{1}{\mu_A} + \frac{1}{\mu_B} + 2\alpha\right)}.$$
  > [!tip] In plain words
  > Each group adds its own noise: a counting part, large when the average count is low, and a replicate part, $\alpha$. The number of replicates $n$ divides the whole: 4 times more replicates halve the uncertainty.
- **qPCR.** $\mathrm{FC} = 2^{-\Delta\Delta C_T}$, hence $\mathrm{LFC} = -\Delta\Delta C_T$.[^livak]

## Computational representation

From an invented count table to M and A values, with median-of-ratios size factors and a pseudocount of 0.5, in standard-library Python:

```python
import math
from statistics import geometric_mean, median, mean

# Invented counts: gene -> (ctrl1, ctrl2, trt1, trt2)
COUNTS = {
    "g1": (1500, 1800, 3100, 3300),
    "g2": (400, 380, 410, 395),
    "g3": (90, 110, 20, 26),
    "g4": (12, 9, 30, 38),
    "g5": (0, 1, 3, 2),
    "g6": (5, 0, 0, 0),
    "g7": (2500, 2300, 2450, 2600),
    "g8": (700, 650, 720, 690),
}
CTRL, TRT = (0, 1), (2, 3)

# median-of-ratios size factors, on genes without zeros (see Count Normalization)
full = {g: c for g, c in COUNTS.items() if min(c) > 0}
ref = {g: geometric_mean(c) for g, c in full.items()}
size = [median(c[j] / ref[g] for g, c in full.items()) for j in range(4)]
norm = {g: [x / s for x, s in zip(c, size)] for g, c in COUNTS.items()}


def lfc(g: str, pseudo: float = 0.5) -> float:
    """log2 of the ratio of group means of normalized counts, with a pseudocount."""
    a = mean(norm[g][j] for j in CTRL)
    b = mean(norm[g][j] for j in TRT)
    return math.log2((b + pseudo) / (a + pseudo))


def average_log(g: str, pseudo: float = 0.5) -> float:
    """A of the MA plot: mean of log2 group means."""
    a = mean(norm[g][j] for j in CTRL)
    b = mean(norm[g][j] for j in TRT)
    return (math.log2(a + pseudo) + math.log2(b + pseudo)) / 2


print("size factors", [round(s, 3) for s in size])
for g in COUNTS:
    print(g, "M =", f"{lfc(g):+.2f}", " A =", f"{average_log(g):5.2f}", " fold =", round(2 ** lfc(g), 2))
```

```text
size factors [1.013, 0.939, 1.04, 1.029]
g1 M = +0.86  A = 11.16  fold = 1.82
g2 M = -0.04  A =  8.63  fold = 0.97
g3 M = -2.19  A =  5.60  fold = 0.22
g4 M = +1.57  A =  4.27  fold = 2.98
g5 M = +1.50  A =  0.79  fold = 2.82
g6 M = -2.57  A =  0.29  fold = 0.17
g7 M = -0.01  A = 11.26  fold = 0.99
g8 M = -0.02  A =  9.42  fold = 0.99
```

g5 and g6 have fold changes as large as g3 and g4, built on a handful of reads (g6: one sample with 5 reads, all others 0): they sit at the far left of an MA plot, where such values are expected by chance.

How noisy is one LFC? Simulated negative binomial counts (invented dispersion $\alpha = 0.04$), one sample per condition and no true change, compared with the delta method:

```python
import numpy as np

rng = np.random.default_rng(6)
alpha = 0.04                                     # invented dispersion, NB variance mu + alpha mu^2


def nb(mu: float, size: int) -> np.ndarray:
    """Negative binomial counts drawn as a gamma-Poisson mixture."""
    return rng.poisson(rng.gamma(shape=1 / alpha, scale=alpha * mu, size=size))


print(" mean | SD of log2(B/A), 1 vs 1 sample | delta method")
for mu in (5, 20, 100, 1000, 10000):
    a, b = nb(mu, 200_000), nb(mu, 200_000)
    keep = (a > 0) & (b > 0)
    sim = np.std(np.log2(b[keep] / a[keep]))
    delta = math.sqrt(2 * (1 / mu + alpha)) / math.log(2)
    print(f"{mu:>5} | {sim:.3f} | {delta:.3f}")
print("floor sqrt(2 alpha)/ln 2 =", round(math.sqrt(2 * alpha) / math.log(2), 3))
```

```text
 mean | SD of log2(B/A), 1 vs 1 sample | delta method
    5 | 1.114 | 1.000
   20 | 0.646 | 0.612
  100 | 0.464 | 0.456
 1000 | 0.418 | 0.413
10000 | 0.412 | 0.409
floor sqrt(2 alpha)/ln 2 = 0.408
```

The approximation is good from about 20 reads up (at 5 reads, zeros had to be dropped and the first-order formula underestimates). Between 1,000 and 10,000 reads the noise barely moves: past a few hundred reads, depth stops helping and only replicates reduce it.

## Worked example

> [!example] Gene g3, from counts to plots
> Counts: ctrl 90, 110; trt 20, 26. Size factors 1.013, 0.939, 1.040, 1.029.
> 1. **Normalize:** $90/1.013 = 88.8$, $110/0.939 = 117.1$, $20/1.040 = 19.2$, $26/1.029 = 25.3$.
> 2. **Group means:** ctrl $(88.8 + 117.1)/2 = 103.0$; trt $(19.2 + 25.3)/2 = 22.2$.
> 3. **LFC** $= \log_2 (22.7 / 103.5) = -2.19$ with pseudocount 0.5: a 4.6-fold decrease ($2^{2.19}$).
> 4. **A** $= \frac{1}{2}(\log_2 103.5 + \log_2 22.7) = \frac{1}{2}(6.69 + 4.50) = 5.60$.
> 5. **Noise.** With $n = 2$, $\alpha = 0.04$: $\mathrm{SD} \approx \frac{1}{0.693}\sqrt{\frac{1}{2}(\frac{1}{103} + \frac{1}{22.2} + 0.08)} = 0.37$. An LFC of $-2.19$ is about 6 standard errors from 0, a credible decrease; g5's $+1.50$, with group means of 0.5 and 2.4 reads, gets $\mathrm{SD} \approx 1.6$ from the same formula (itself unreliable at such counts) and is not.
> 6. **Plots.** On the MA plot, g3 sits at $(5.60, -2.19)$, well below the cloud of g2, g7 and g8 near $M = 0$; on a volcano plot it would be in the left wing if its test is significant.

## Common misconceptions

> [!warning] "A fold change of 0.5 and of 2 are changes of different size"
> They are the same size in opposite directions: $-1$ and $+1$ on the log scale. Averaging or plotting fold changes on the ratio scale exaggerates increases and squeezes decreases.

> [!warning] "The genes with the largest LFC are the most changed"
> The largest raw LFCs usually belong to genes with a few reads (g5, g6 above), whose LFC is mostly noise. Rank by shrunken LFC, or by LFC among significant genes.[^love]

> [!warning] "|LFC| > 1 after a significant test means the true change is at least two-fold"
> The test rejected "no change", not "less than two-fold": the estimate exceeds the threshold, the truth may not. Test against the threshold when the threshold matters (Advanced).

> [!warning] "LFCs from RNA-seq and from qPCR should be identical"
> They estimate the same quantity with different biases (normalization reference, primer efficiency, isoforms covered by the primers versus all reads of the gene). Agreement in sign and approximate size is the realistic expectation.[^livak]

## Exercises

> [!question] Exercise 1 (L2)
> Convert fold changes 8, 0.125, 1.5 and 0.8 to LFC, and LFC $-1.5$ to a fold change. Which of 1.5 and 0.8 is the bigger change?

> [!success]- Solution
> $\log_2 8 = 3$, $\log_2 0.125 = -3$, $\log_2 1.5 = 0.58$, $\log_2 0.8 = -0.32$; $2^{-1.5} = 0.354$, a 2.83-fold decrease. 1.5 (0.58) is a bigger change than 0.8 (0.32 in absolute value): a 20 % decrease corresponds to a 1.25-fold change, not 1.2.

> [!question] Exercise 2 (L2)
> A gene has normalized means 50 in condition A and 200 in condition B. Compute M and A without a pseudocount, and give A as a level on the count scale.

> [!success]- Solution
> $M = \log_2(200/50) = 2$. $A = \frac{1}{2}(\log_2 50 + \log_2 200) = \frac{1}{2}(5.644 + 7.644) = 6.644 = \log_2 100$: the geometric mean of 50 and 200 is 100.

> [!question] Exercise 3 (L2)
> Four genes from a volcano plot, (LFC, adjusted p): W (3.2, 0.40), X (0.15, $10^{-30}$), Y ($-2.1$, $10^{-8}$), Z (0.05, 0.9). Place each in a zone and say which you would follow up.

> [!success]- Solution
> W: large but uncertain (bottom wing), typically few reads; not established. X: tiny but very precise change (top center), typically a highly expressed gene; real but a 1.1-fold change, probably unimportant. Y: large and well supported (upper left wing): follow up. Z: noise. Report effect and evidence together ([[Effect Size]]).

> [!question] Exercise 4 (L3)
> With $\alpha = 0.04$ and three replicates per group, compute the approximate SD of an LFC for a gene with mean 10 in both groups and for one with mean 1,000. How many SDs from 0 is a two-fold change in each case?

> [!success]- Solution
> $\mathrm{SD} \approx \frac{1}{\ln 2}\sqrt{\frac{1}{3}(\frac{2}{\mu} + 0.08)}$. For $\mu = 10$: $\sqrt{0.09333} / 0.693 = 0.44$; for $\mu = 1000$: $\sqrt{0.02733} / 0.693 = 0.24$. A two-fold change (LFC 1) is 2.3 SDs from 0 at 10 reads and 4.2 at 1,000 reads: the same biological effect is far easier to detect in a well-expressed gene, and reducing $\alpha$'s contribution needs more replicates, not more reads.

> [!question] Exercise 5 (L3, Python)
> Compute the LFC with pseudocounts 0.5, 1 and 5 for normalized means (0, 3), (1, 4) and (100, 400). What does the pseudocount do?

> [!success]- Solution
> ```python
> for a, b in ((0, 3), (1, 4), (100, 400)):
>     print(a, b, {c: round(math.log2((b + c) / (a + c)), 2) for c in (0.5, 1, 5)})
> ```
> ```text
> 0 3 {0.5: 2.81, 1: 2.0, 5: 0.68}
> 1 4 {0.5: 1.58, 1: 1.32, 5: 0.58}
> 100 400 {0.5: 1.99, 1: 1.99, 5: 1.95}
> ```
> For well-expressed genes the pseudocount is irrelevant (all close to 2). For weakly expressed ones it decides the answer: from 0 to 3 reads, the LFC is 2.81, 2.0 or 0.68 depending on an arbitrary constant. A pseudocount is a crude shrinkage toward 0; model-based shrinkage does the same job with a justified amount for each gene.[^love]

> [!question] Exercise 6 (L2)
> An RT-qPCR experiment gives $\Delta\Delta C_T = -2.5$ for a gene in treated versus control cells. Give the fold change and the LFC, and compare with an RNA-seq LFC of 2.2 for the same gene.

> [!success]- Solution
> $\mathrm{FC} = 2^{-\Delta\Delta C_T} = 2^{2.5} = 5.66$, so LFC $= 2.5$.[^livak] RNA-seq says $2^{2.2} = 4.6$-fold. Same direction, similar size: a typical agreement given the different normalizations and biases of the two assays.

## Mastery checklist

- [ ] 1 Recognized: I can define the LFC and convert between fold change and LFC.
- [ ] 2 Understood: I can explain why log2, how pseudocounts and normalization enter, and read MA and volcano plots zone by zone.
- [ ] 3 Practiced: I can compute LFC and A from a count table and derive the noise of an LFC with the delta method.
- [ ] 4 Applied: on a real differential expression result, I drew MA and volcano plots, compared raw and shrunken LFCs, and checked a few genes against RT-qPCR or the literature.
- [ ] 5 Explained: I can explain why low-count LFCs mislead, what shrinkage does, and the difference between filtering on |LFC| and testing against a threshold.

## References

[^holmes]: [[Modern Statistics for Modern Biology (Holmes)]], high-throughput count data (log2 fold changes, MA plots).
[^love]: [[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]], *Genome Biology* 15:550 (log2-scale coefficients $\log_2 q_{ij} = x_j \cdot \beta_i$, variance $\mu + \alpha\mu^2$, moderated estimation of fold changes).
[^livak]: [[Livak 2001 - Analysis of Relative Gene Expression Data Using Real-Time Quantitative PCR]], *Methods* 25:402-408 (the $2^{-\Delta\Delta C_T}$ method).
[^anders2010]: [[Anders 2010 - Differential Expression Analysis for Sequence Count Data]], *Genome Biology* 11:R106 (size factors).
