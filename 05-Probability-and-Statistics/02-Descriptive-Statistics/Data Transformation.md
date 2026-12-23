---
aliases:
  - Log Transformation
  - Log Transform
  - log1p
  - Pseudocount
  - Variance Stabilization
  - Transformation des données
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Logarithm]]"
  - "[[Measure of Dispersion]]"
  - "[[Histogram]]"
  - "[[Poisson Distribution]]"
  - "[[Negative Binomial Distribution]]"
related:
  - "[[Variance-Stabilizing Transformation]]"
  - "[[Count Normalization]]"
  - "[[Log Fold Change]]"
  - "[[Standard Score]]"
  - "[[Principal Component Analysis]]"
  - "[[Clustering]]"
  - "[[Heatmap]]"
  - "[[Transformation of Random Variables]]"
  - "[[Taylor Series]]"
  - "[[Single-Cell Normalization]]"
  - "[[Rank Correlation]]"
projects: []
sources:
  - "[[Anscombe 1948 - The Transformation of Poisson, Binomial and Negative-Binomial Data]]"
  - "[[Ahlmann-Eltze 2023 - Comparison of Transformations for Single-Cell RNA-Seq Data]]"
  - "[[Modern Statistics for Modern Biology (Holmes)]]"
  - "[[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]]"
  - "[[Irizarry 2003 - Exploration, Normalization, and Summaries of High Density Oligonucleotide Array Probe Level Data]]"
---

# Data Transformation

> [!abstract]
> Transforming data means replacing every value $x$ by $g(x)$, most often a logarithm, so that ratios become differences, skewed distributions become symmetric and the spread no longer depends on the level: the step that decides which genes and samples dominate a PCA, a clustering or a heatmap of counts.

## Definition

A **data transformation** applies one fixed function $g$ to every value of a variable. The common ones in biology are monotone: the logarithm $\log x$, the **shifted logarithm** $\log(x + y_0)$ with a pseudo-count $y_0$ (with $y_0 = 1$, often written $\log(x + 1)$ or `log1p`), the square root, and **variance-stabilizing transformations** (VST), chosen so that the variance of $g(X)$ is roughly the same whatever the mean of $X$.[^anscombe] Linear rescalings such as z-scores ([[Standard Score]]) change units but not shape; nonlinear transformations change the shape of the distribution and the relative weight of large and small values.

## Why it matters

- **Counts before PCA and clustering.** On raw sequencing counts, distances between samples are dominated by the most highly expressed genes, whose variance is largest. Counts are therefore log-transformed or variance-stabilized before [[Principal Component Analysis]], [[Clustering]] or a [[Heatmap]] of samples.[^msmb] See the Worked example.
- **Ratios become differences.** Biology is often multiplicative (fold changes, growth, dilutions). On a log2 scale, a 2-fold increase is +1 and a 2-fold decrease is −1, symmetric, which is why expression changes are reported as [[Log Fold Change|log fold changes]].
- **Models assume additivity and constant variance.** Linear models and $t$-tests behave as advertised when effects add and noise has the same size everywhere. Microarray probe intensities, for example, are summarized on the log scale.[^irizarry]
- **The choice is part of the analysis.** For single-cell data, the pseudo-count and the scaling of counts before the log change the result; a benchmark found the simple shifted logarithm followed by PCA as good as or better than more sophisticated transformations.[^ahlmann]

## Core (L2)

**The logarithm.** Since $\log(ab) = \log a + \log b$ ([[Logarithm]]), the log turns multiplicative effects (a treatment doubling expression, a sample sequenced twice as deep) into additive shifts, and right-skewed data spanning orders of magnitude into roughly symmetric data ([[Histogram]], [[Q-Q Plot]]). It also fixes a common pattern of spread: when the standard deviation is proportional to the mean (constant coefficient of variation), $\log X$ has constant standard deviation (derived in Advanced). Base 2 is conventional for expression (one unit = 2-fold), base $e$ in formulas, base 10 for p-values; they differ only by a constant factor.

**Zeros and the pseudo-count.** $\log 0$ is undefined and counts contain zeros, hence $\log(x + y_0)$. The pseudo-count is a choice with visible effects:

- It compresses low values: $\log_2(x + 1)$ maps 0, 1, 3 to 0, 1, 2.
- It exaggerates noise at low counts: going from 0 to 3 reads is a difference of 2.0 on the $\log_2(x+1)$ scale, larger than going from 1,000 to 3,000 reads (1.58), although 3 reads may be pure sampling noise.
- Its effect depends on the scale of $x$. Counts are usually divided by a size factor and multiplied by a constant $L$ (counts per million, $L = 10^6$) before the log, and $\log(yL/s + 1) = \log(L/s) + \log(y + s/L)$: on the original counts the pseudo-count is $s/L$. For a cell with about 5,000 UMIs, $L = 10^6$ amounts to a pseudo-count of about 0.005, which inflates differences between zero and small counts.[^ahlmann]

**The mean-variance relationship of counts.** For [[Poisson Distribution|Poisson]] counts the variance equals the mean; for biological replicates, counts are modelled as [[Negative Binomial Distribution|negative binomial]] with variance $\mu + \alpha\mu^2$, $\alpha$ the dispersion.[^love] Panel A shows the consequence: the standard deviation of raw counts grows from about 1 at $\mu = 1$ to about 3,000 at $\mu = 10{,}000$ (with $\alpha = 0.1$). Any method based on squared differences is then a vote weighted by expression level.

![[count-transformations-mean-sd.svg]]

**Variance stabilization.** A VST chooses $g$ so that the spread of $g(X)$ no longer depends on $\mu$ (panel B):

- **Poisson**: $2\sqrt{x}$, or Anscombe's $2\sqrt{x + 3/8}$, has variance close to 1 once the mean is not too small.[^anscombe] For overdispersed counts its SD grows again ($\approx \sqrt{1 + \alpha\mu}$).
- **Constant CV** ($\mathrm{SD} \propto \mu$): the logarithm. Negative binomial counts behave like this at high $\mu$, where $\log(x + 1)$ has SD close to $\sqrt\alpha$ (0.33 for $\alpha = 0.1$).
- **Negative binomial**: an inverse hyperbolic sine, $g(x) = \frac{2}{\sqrt\alpha}\operatorname{arsinh}\sqrt{\alpha x}$, which behaves like $2\sqrt x$ for small counts and like a log for large ones.[^anscombe] Its SD stays near 1 from $\mu \approx 10$ upward.

$\log(x + 1)$ stabilizes only the high end: at low means its SD falls toward 0, so weakly expressed genes look artificially stable and their few counts still get large weight in differences between samples (Worked example). Transformations designed for RNA-seq counts are developed in [[Variance-Stabilizing Transformation]].

**Bio: log-transforming counts before PCA or clustering.** Normalize for depth first ([[Count Normalization]]), then transform, then compute distances or principal components. Before trusting a PCA plot, look at which genes drive the first components: on raw counts, a handful of very abundant transcripts; on $\log(x + 1)$, possibly noisy low-count genes; after a VST or after filtering out genes with very low counts, a more balanced set.[^msmb]

## Advanced (L3)

**The delta method.** A first-order [[Taylor Series]] around the mean gives $g(X) \approx g(\mu) + g'(\mu)(X - \mu)$, so

$$\operatorname{Var}[g(X)] \approx g'(\mu)^2 \operatorname{Var}(X).$$

> [!tip] In plain words
> Near the mean, the curve $g$ is almost a straight line of slope $g'(\mu)$, so a small gap in $X$ is multiplied by that slope. Variances work with squared gaps: a slope of 3 multiplies the variance by 9.

Setting $\operatorname{Var}(X) = v(\mu)$, the variance of $g(X)$ is constant (say 1) when $g'(\mu) = 1/\sqrt{v(\mu)}$, that is $g(\mu) = \int^{\mu} \frac{dt}{\sqrt{v(t)}}$. Poisson, $v = \mu$: $g = 2\sqrt\mu$. Constant CV, $v = c^2\mu^2$: $g = \log(\mu)/c$. Negative binomial, $v = \mu + \alpha\mu^2$: $g = \frac{2}{\sqrt\alpha}\operatorname{arsinh}\sqrt{\alpha\mu}$ (Exercise 4). The approximation needs $g$ nearly linear over the spread of $X$, which fails for small counts: discreteness and the pile of zeros cannot be transformed away, as the rising curves of panel B below $\mu \approx 5$ show. For the exact distribution of $g(X)$, see [[Transformation of Random Variables]].

**Transforming changes the summary.** The mean of logs is the log of the **geometric** mean, not of the arithmetic mean: for replicates of 100 and 400, the mean of $\log_2$ is 7.64, i.e. $2^{7.64} = 200$, while the arithmetic mean is 250 ([[Measure of Central Tendency]]). By Jensen's inequality, $E[\log X] \le \log E[X]$ for any positive $X$; for log-normal data, $E[X] = e^{\mu + \sigma^2/2}$ where $\mu$ and $\sigma^2$ are the mean and variance of $\log X$ (from the normal moment generating function). Back-transforming an average of logs therefore underestimates the mean, and a log fold change compares geometric means.

**What a transformation cannot do.** It does not remove differences in sequencing depth (normalize first), batch effects or composition effects; it does not create information at low counts; and a monotone transformation leaves ranks, and hence [[Rank Correlation|rank correlations]] and rank tests, unchanged. When distributions must be made identical across samples, the tool is a rank-based method such as quantile normalization ([[Quantile#Quantile normalization]]), not a transformation applied value by value.

**Order of operations for a heatmap.** Normalize, transform (log or VST), then standardize each gene (z-scores, [[Standard Score]]) so that colors show relative changes rather than expression level ([[Heatmap]]). Standardizing raw counts instead would give one outlier sample per gene the whole color range.

## Frontier (M1)

**Single-cell transformations.** Ahlmann-Eltze and Huber compared families of preprocessing for single-cell counts: delta-method transformations (the shifted logarithm, the arsinh/acosh VST), residuals of a gamma-Poisson model, latent-expression inference and count-based factor analysis. On simulated and real data, the shifted logarithm followed by PCA performed as well as or better than the more sophisticated alternatives.[^ahlmann] They recommend choosing the pseudo-count from the overdispersion, $y_0 = 1/(4\alpha)$, rather than a fixed 1, and making the scaling constant explicit, since it silently changes the effective pseudo-count.[^ahlmann] The practical lesson generalizes: report $g$, $y_0$ and the scaling, and check that conclusions survive a reasonable alternative ([[Single-Cell Normalization]]).

## Mathematical representation

- Shifted log: $g(x) = \log(x + y_0)$; scaling identity $\log(c\,y + 1) = \log c + \log(y + 1/c)$.
- Delta method: $\operatorname{Var}[g(X)] \approx g'(\mu)^2\, v(\mu)$; VST $g(\mu) = \int^{\mu} v(t)^{-1/2}\, dt$.
- Poisson ($v = \mu$): $g(x) = 2\sqrt x$, Anscombe $2\sqrt{x + 3/8}$.[^anscombe]
- Negative binomial ($v = \mu + \alpha\mu^2$): $g(x) = \frac{2}{\sqrt\alpha}\operatorname{arsinh}\sqrt{\alpha x} = \frac{1}{\sqrt\alpha}\operatorname{arcosh}(2\alpha x + 1)$; for large $x$, $g(x) \approx \frac{1}{\sqrt\alpha}\log(4\alpha x)$.
- Jensen: $E[\log X] \le \log E[X]$; log-normal, $\log X \sim N(\mu, \sigma^2)$: $E[X] = e^{\mu + \sigma^2/2}$, geometric mean $e^\mu$.

## Computational representation

NumPy provides `np.log1p` (accurate for small $x$), `np.log2`, `np.sqrt` and `np.arcsinh`. The SD of each transformation across means, on simulated negative binomial counts (gamma-Poisson mixture, $\alpha = 0.1$):

```python
import math
import numpy as np

rng = np.random.default_rng(12)
alpha = 0.1                                   # negative binomial dispersion: Var = mu + alpha mu^2
transforms = {
    "raw": lambda x: x,
    "log(x+1)": np.log1p,
    "2sqrt(x+3/8)": lambda x: 2 * np.sqrt(x + 3 / 8),
    "NB VST": lambda x: 2 / math.sqrt(alpha) * np.arcsinh(np.sqrt(alpha * x)),
}
print("mean   " + "".join(f"{name:>14s}" for name in transforms))
for mu in (0.5, 2, 10, 100, 1000, 10000):
    r = 1 / alpha                             # NB as gamma-Poisson mixture
    x = rng.poisson(rng.gamma(shape=r, scale=mu / r, size=200_000))
    print(f"{mu:<7g}" + "".join(f"{np.std(f(x)):14.3f}" for f in transforms.values()))
```

```text
mean              raw      log(x+1)  2sqrt(x+3/8)        NB VST
0.5             0.726         0.414         0.693         1.094
2               1.551         0.548         1.035         1.260
10              4.475         0.442         1.406         1.046
100            33.123         0.339         3.294         1.026
1000          317.423         0.326         9.976         1.025
10000        3166.828         0.325        31.450         1.026
```

Raw SD grows 4,000-fold over the range; $\log(x + 1)$ settles at $\sqrt{0.1} = 0.32$ but is lower and uneven below $\mu \approx 10$; Anscombe's root is flat only while Poisson noise dominates; the negative binomial VST stays within 5 % of 1 from $\mu = 10$ on. A VST is tied to a model: with the wrong $\alpha$ it is only approximately stabilizing.

## Worked example

> [!example] Which genes drive the distance between two samples?
> Invented normalized counts, 4 samples × 5 genes (gene 1 is a very abundant transcript):
> ```python
> import math
>
> # Invented normalized counts: 4 samples x 5 genes (gene 1 very highly expressed).
> counts = {
>     "s1": [52000, 830, 95, 12, 0],
>     "s2": [61000, 790, 60, 30, 2],
>     "s3": [43000, 1600, 210, 4, 9],
>     "s4": [58000, 1550, 180, 9, 14],
> }
>
>
> def contributions(a, b):
>     """Share of the squared Euclidean distance between two samples contributed by each gene."""
>     sq = [(x - y) ** 2 for x, y in zip(a, b)]
>     return [round(s / sum(sq), 3) for s in sq]
>
>
> log = {k: [math.log2(x + 1) for x in v] for k, v in counts.items()}
> print("raw  s1 vs s3:", contributions(counts["s1"], counts["s3"]))
> print("log2 s1 vs s3:", contributions(log["s1"], log["s3"]))
> print("raw  s1 vs s2:", contributions(counts["s1"], counts["s2"]))
> print("log2 s1 vs s2:", contributions(log["s1"], log["s2"]))
> ```
> ```text
> raw  s1 vs s3: [0.993, 0.007, 0.0, 0.0, 0.0]
> log2 s1 vs s3: [0.005, 0.059, 0.085, 0.125, 0.726]
> raw  s1 vs s2: [1.0, 0.0, 0.0, 0.0, 0.0]
> log2 s1 vs s2: [0.012, 0.001, 0.094, 0.344, 0.55]
> ```
> 1. **Raw scale.** Gene 1 contributes 99 to 100 % of every distance: its 9,000-read differences dwarf the 2-fold changes of genes 2 and 3 (830 vs 1,600, 95 vs 210), which are the consistent biological signal separating s1, s2 from s3, s4. A PCA on these counts would be a PCA of gene 1.
> 2. **$\log_2(x + 1)$.** Gene 1 drops to about 1 %, but gene 5, with 0 to 14 reads, now carries 55 to 73 % of the distances: a difference of 0 versus 9 reads is 3.3 log units, more than any real 2-fold change.
> 3. **Lesson.** The log fixed the domination by abundant genes and created domination by noisy rare ones. The remedies are a VST whose variance is controlled at low counts, a larger pseudo-count, or removing genes with very low counts before computing distances.[^msmb]

## Common misconceptions

> [!warning] "$\log(x + 1)$ is a neutral default"
> The pseudo-count and the scaling before it decide how much weight low counts get (Core). Changing counts-per-million to counts-per-ten-thousand changes the effective pseudo-count a hundredfold.[^ahlmann]

> [!warning] "After a log transform the data are normal"
> The log makes log-normal data normal; it does not make discrete counts with many zeros continuous, nor bimodal data unimodal. Check with a [[Q-Q Plot]] or a histogram after transforming.

> [!warning] "The back-transformed mean of logs is the mean"
> It is the geometric mean, smaller than the arithmetic mean for any spread data (Jensen). A log fold change of group means on the log scale is a ratio of geometric means.

> [!warning] "Transformation replaces normalization"
> A log turns a depth difference into a constant shift; it does not remove it. Divide by size factors first ([[Count Normalization]]), then transform.

## Exercises

> [!question] Exercise 1 (L2)
> A gene goes from 2 to 8 reads per million in condition B, another from 8 to 2. Give both ratios and both $\log_2$ fold changes, and say why the log scale is preferred.

> [!success]- Solution
> Ratios 4 and 0.25: on the ratio scale, an increase lives in $(1, \infty)$ and a decrease in $(0, 1)$, so equal-size changes look unequal. $\log_2$ fold changes: +2 and −2, symmetric around 0, and averages of log ratios across genes are meaningful.

> [!question] Exercise 2 (L2)
> Compute the $\log_2(x + 1)$ difference for 0 versus 3 reads and for 1,000 versus 3,000 reads. Which difference is biologically more credible, and what does this imply for distances between samples?

> [!success]- Solution
> $\log_2 4 - \log_2 1 = 2.0$ and $\log_2 3001 - \log_2 1001 = 1.584$. The 3-fold change at 1,000 reads is well measured; 0 versus 3 reads is compatible with Poisson noise around a mean of about 1.5. Yet the noisy difference is larger, so low-count genes inflate log-scale distances (Worked example): filter them or use a variance-stabilizing transformation.

> [!question] Exercise 3 (L3)
> With the delta method, show that $2\sqrt X$ has variance about 1 for Poisson $X$ with large mean, and that $\log X$ has variance about $c^2$ when $\mathrm{SD}(X) = c\mu$. Check the first by simulation for $\mu = 20$.

> [!success]- Solution
> $g = 2\sqrt x$, $g'(\mu) = 1/\sqrt\mu$, so $\operatorname{Var} \approx \mu/\mu = 1$. $g = \log x$, $g' = 1/\mu$, so $\operatorname{Var} \approx c^2\mu^2/\mu^2 = c^2$. Simulation (`np.random.default_rng(13).poisson(20, size=200_000)`): the variance of $2\sqrt X$ is 1.021 and that of $2\sqrt{X + 3/8}$ is 1.001, closer to 1, the improvement Anscombe's constant was designed for.[^anscombe]

> [!question] Exercise 4 (L3)
> Derive the variance-stabilizing transformation for $v(\mu) = \mu + \alpha\mu^2$ and show that it behaves like $2\sqrt\mu$ for small $\mu$ and like a logarithm for large $\mu$.

> [!success]- Solution
> $g(\mu) = \int_0^\mu \frac{dt}{\sqrt{t(1 + \alpha t)}}$. Substituting $t = u^2/\alpha$ ($dt = 2u\, du/\alpha$): $\int \frac{2u\, du/\alpha}{(u/\sqrt\alpha)\sqrt{1 + u^2}} = \frac{2}{\sqrt\alpha}\operatorname{arsinh} u$, with $u = \sqrt{\alpha\mu}$. For small $u$, $\operatorname{arsinh} u \approx u$, so $g \approx 2\sqrt\mu$ (Poisson regime). For large $u$, $\operatorname{arsinh} u \approx \log(2u)$, so $g \approx \frac{1}{\sqrt\alpha}\log(4\alpha\mu)$, a scaled logarithm (constant-CV regime).

> [!question] Exercise 5 (L3)
> Two replicates measure 100 and 400. Compute the mean of their $\log_2$ values, back-transform it, and compare with the arithmetic mean. Which mean does a log fold change between two groups compare?

> [!success]- Solution
> $(\log_2 100 + \log_2 400)/2 = 7.644$, and $2^{7.644} = 200 = \sqrt{100 \times 400}$, the geometric mean, against an arithmetic mean of 250. A difference of mean log values is the log of a ratio of geometric means.

> [!question] Exercise 6 (M1)
> A cell has $s = 5{,}000$ UMIs. Show that $\log(y L / s + 1)$ with $L = 10^6$ equals a constant plus $\log(y + y_0)$ and find $y_0$. If the typical overdispersion is $\alpha = 0.05$, what pseudo-count do Ahlmann-Eltze and Huber recommend, and what $L$ would give it?

> [!success]- Solution
> $\log(yL/s + 1) = \log(L/s) + \log(y + s/L)$, so $y_0 = s/L = 5{,}000/10^6 = 0.005$, matching the paper's example.[^ahlmann] The recommendation $y_0 = 1/(4\alpha) = 5$ corresponds to $L = s/y_0 = 1{,}000$: scaling counts to 1,000 per cell before $\log(x + 1)$, a far gentler transformation at low counts than counts per million.

## Mastery checklist

- [ ] 1 Recognized: I can name the log, shifted log, square-root and variance-stabilizing transformations and say what each is for.
- [ ] 2 Understood: I can explain why counts are transformed before PCA or clustering, what the pseudo-count does, and why log fold changes are symmetric.
- [ ] 3 Practiced: I can derive a VST with the delta method and measure the mean-SD relationship of transformed counts in Python.
- [ ] 4 Applied: I compared PCA or clustering of a real count matrix on raw, $\log(x+1)$ and VST scales and identified which genes drive each.
- [ ] 5 Explained: I can explain the limits of transformations at low counts, the geometric-mean meaning of log averages, the order normalize-transform-standardize, and the single-cell pseudo-count debate.

## References

[^anscombe]: [[Anscombe 1948 - The Transformation of Poisson, Binomial and Negative-Binomial Data]], *Biometrika* 35(3-4):246-254.
[^ahlmann]: [[Ahlmann-Eltze 2023 - Comparison of Transformations for Single-Cell RNA-Seq Data]], *Nature Methods* 20(5):665-672.
[^msmb]: [[Modern Statistics for Modern Biology (Holmes)]], high-throughput count data (transformations and sample-level quality assessment).
[^love]: [[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]], *Genome Biology* 15(12):550 (negative binomial model, variance $\mu + \alpha\mu^2$).
[^irizarry]: [[Irizarry 2003 - Exploration, Normalization, and Summaries of High Density Oligonucleotide Array Probe Level Data]], *Biostatistics* 4(2):249-264 (RMA on log-transformed intensities).
