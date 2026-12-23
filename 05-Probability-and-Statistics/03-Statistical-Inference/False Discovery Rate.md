---
aliases:
  - FDR
  - False Discovery Proportion
  - FDP
  - Taux de fausses découvertes
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Multiple Testing Correction]]"
  - "[[P-Value]]"
  - "[[Expected Value]]"
  - "[[Uniform Distribution]]"
related:
  - "[[Benjamini-Hochberg Procedure]]"
  - "[[Family-Wise Error Rate]]"
  - "[[Q-Value]]"
  - "[[Mixture Model]]"
  - "[[Bayes' Theorem]]"
  - "[[Differential Expression Analysis]]"
  - "[[Peak Calling]]"
  - "[[Target-Decoy Approach]]"
  - "[[Statistical Power]]"
projects: []
sources:
  - "[[Benjamini 1995 - Controlling the False Discovery Rate]]"
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Modern Statistics for Modern Biology (Holmes)]]"
  - "[[Storey 2003 - Statistical Significance for Genomewide Studies]]"
  - "[[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]]"
  - "[[Bioconductor]]"
  - "[[Schurch 2016 - How Many Biological Replicates Are Needed in an RNA-Seq Experiment]]"
  - "[[Zhang 2008 - Model-Based Analysis of ChIP-Seq (MACS)]]"
---

# False Discovery Rate

> [!abstract]
> Instead of forbidding every false positive, the false discovery rate accepts a few and controls their share: "of the genes I call, on average no more than 5 % are false leads". That trade gives screens their power, and is the standard criterion of genomics.

## Definition

Among $R$ rejected hypotheses, let $V$ be the number of true nulls (false discoveries). The **false discovery proportion** is $Q = V/R$, set to 0 when $R = 0$, and the **false discovery rate** is its expectation, $\mathrm{FDR} = E[Q]$: the expected proportion of false discoveries among the discoveries. Benjamini and Hochberg defined it in 1995; it equals the [[Family-Wise Error Rate]] when all null hypotheses are true and is smaller otherwise.[^bh][^isl13]

## Why it matters

- **Differential expression tables are FDR tables.** The `padj` column of DESeq2 results is a Benjamini-Hochberg adjusted p-value by default, and genes are called at a chosen FDR such as 5 % or 10 % ([[Differential Expression Analysis]]).[^love][^bioc] In a benchmark of eleven tools, most controlled the FDR.[^schurch]
- **Peak calling reports an FDR per peak.** MACS estimates it empirically: peaks are called for ChIP over control, then for control over ChIP, and since the control should show no real enrichment, the ratio of control peaks to ChIP peaks estimates the FDR at each p-value threshold ([[Peak Calling]]).[^macs]
- **It makes screens possible.** Controlling the FWER over 20,000 genes finds few effects; controlling the FDR finds several times more while keeping the list mostly true ([[Multiple Testing Correction#Bio: 20,000 genes and the genome-wide threshold]]).[^bh]
- **It answers the question biologists ask of a list**: how much of it is wrong? That is the quantity that $P(\text{real} \mid \text{significant})$ describes in [[Hypothesis Testing#Advanced (L3)]].

## Core (L2)

### From "no error" to "a proportion of errors"

| Criterion | Guarantee about the list of $R$ calls | Natural use |
|---|---|---|
| FWER $\le 0.05$ | probability $\le 0.05$ that it contains **any** false call | confirmatory claims |
| FDR $\le 0.05$ | on average, false calls are $\le 5\%$ of it | candidate lists for follow-up |

A list of 400 genes at FDR 5 % is expected to contain about 20 false discoveries; which ones is unknown. The guarantee scales with the list: larger lists contain more false calls in absolute number, but not a larger share. This fits how screens are used: the list goes to pathway analysis or validation, where a few false leads are tolerable and missing most real effects is not.

### The FDP is random; the FDR is its average

In 200 simulated screens (10,000 genes, 1,000 truly changed), the [[Benjamini-Hochberg Procedure]] at $q = 0.05$ called 521 genes on average, with a mean FDP of 0.0457, close to its theoretical value $\pi_0 q = 0.045$ where $\pi_0$ is the fraction of true nulls. The FDP of individual screens varied (SD 0.010, maximum 0.072), and **every** list contained at least one false positive. Bonferroni at FWER 0.05 called 59 genes, with a false positive in 6 % of screens (Computational representation). The FDR is a long-run average over repeated screens, not a ceiling on each list.

### Estimating the FDP at a threshold

Under the null, p-values are uniform ([[Uniform Distribution#p-values are uniform under the null hypothesis]]), so calling every p-value $\le t$ produces about $m_0 t = m \pi_0 t$ false positives. Dividing by the observed number of calls $R(t)$ estimates the FDP of that list:

$$\widehat{\mathrm{FDP}}(t) = \frac{m\,\hat\pi_0\,t}{R(t)}.$$

> [!tip] In plain words
> False alarms expected on top, calls made at the bottom. With 10,000 tests, all counted as null to be safe, a threshold of 0.001 gives about 10 false alarms. If 100 tests pass it, about 10 % of that list is estimated to be false.

$\hat\pi_0$ comes from the flat floor of the p-value histogram ([[P-Value#Reading the four shapes]]); taking $\pi_0 = 1$ is the conservative choice. Choosing the largest $t$ with $\widehat{\mathrm{FDP}}(t) \le q$ and $\pi_0 = 1$ is exactly the Benjamini-Hochberg procedure (see its note for the step-up formulation).

### Bio: two ways to get an FDR

```mermaid
flowchart TD
    A["many tests"] --> B{"valid p-values<br/>available?"}
    B -- "yes: expression,<br/>association, enrichment" --> C["Benjamini-Hochberg<br/>or q-values from the p-values"]
    B -- "null model doubtful" --> D["empirical FDR from a<br/>null-only comparison"]
    D --> E["ChIP-seq: control over ChIP<br/>(MACS sample swap)"]
    C --> F["adjusted p-value column,<br/>call at q = 0.05 or 0.1"]
```

- **From p-values**: DESeq2 tests each gene with a Wald test and adjusts with Benjamini-Hochberg; calling genes with `padj` $\le 0.05$ controls the FDR at 5 %.[^love][^bioc]
- **Empirically**: when the p-value model is doubtful, run the same calling on data where nothing should be found and count. MACS swaps ChIP and control: if 12,000 peaks pass a threshold in ChIP over control and 240 pass it in control over ChIP, the empirical FDR is $240/12{,}000 = 2\%$. The swap fails for differential binding between two conditions, where neither sample is a pure null.[^macs]

## Advanced (L3)

- **q-values.** Storey and Tibshirani attach to each feature a **q-value**, a measure of significance in terms of the FDR as the p-value is in terms of the false positive rate: calling all features with $q \le 0.05$ gives an FDR of 5 % among them.[^storey] Estimating $\pi_0$ instead of setting it to 1 gains power when many hypotheses are false ([[Q-Value]]).
- **The FDR is a property of the list, not of a gene.** Genes near the cutoff are much more likely to be null than the list average: in the screen of [[P-Value#Advanced (L3)]], 20 % of genes with $p \le 0.05$ were null but 68 % of those with $0.04 < p \le 0.05$. The fraction of nulls among features with a given p-value is the **local** false discovery rate of the two-group [[Mixture Model]].
- **A Bayesian reading.** In the two-group model, a null gene has a uniform p-value and a real one has CDF $F_1$; then $E[V(t)]/E[R(t)] = \pi_0 t / [\pi_0 t + (1 - \pi_0) F_1(t)]$, which is $P(\text{null} \mid p \le t)$ by [[Bayes' Theorem]]. FDR control is thus close to controlling a posterior error probability of the list, with $\pi_0$ playing the prior.
- **Complete null.** If no gene changes, $Q = 1$ whenever anything is called, so FDR = FWER: in 2,000 null screens of 10,000 tests, BH at 0.05 called something in 4.4 % of them.[^bh]
- **Validity conditions.** The FDR guarantee of BH is proved for independent statistics and extends to positive dependence; correlated tests mainly increase the variability of the FDP ([[Benjamini-Hochberg Procedure#Limitations]]). Every FDR method also needs calibrated p-values or a true null comparison: a miscalibrated null shifts all of them ([[P-Value#Reading the four shapes]]).

## Mathematical representation

- **Counts**: $m$ tests, $m_0$ true nulls, $R$ rejections, $V$ false ones ([[Multiple Testing Correction#The outcome table]]); $\pi_0 = m_0/m$.
- **FDP**: $Q = \dfrac{V}{\max(R, 1)}$; **FDR** $= E[Q] = E\left[\dfrac{V}{R} \,\middle|\, R > 0\right] P(R > 0)$.[^bh]
- **FDR $\le$ FWER**: $0 \le Q \le \mathbf 1\{V \ge 1\}$, so $E[Q] \le P(V \ge 1)$, with equality when $m_0 = m$ (then $Q = \mathbf 1\{V \ge 1\}$).
- **Threshold rules**: reject $\{i : p_i \le t\}$, $R(t) = \#\{i : p_i \le t\}$, $E[V(t)] = m_0 t$ for uniform null p-values; plug-in estimate $\widehat{\mathrm{FDP}}(t) = m\hat\pi_0 t / R(t)$.
- **Null fraction** from the histogram floor: $\hat\pi_0(\lambda) = \dfrac{\#\{p_i > \lambda\}}{m(1 - \lambda)}$, e.g. $\lambda = 0.5$.
- **Empirical (swap) FDR** at threshold $t$: $\widehat{\mathrm{FDR}}(t) = N_{\text{control}}(t) / N_{\text{ChIP}}(t)$, with $N$ the number of peaks called at $t$ in each direction.[^macs]

## Computational representation

200 simulated screens (all invented), BH against Bonferroni, then the complete null and a plug-in FDP estimate on one screen, vectorized with NumPy:

```python
import numpy as np
from scipy.stats import norm

rng = np.random.default_rng(1995)


def bh_mask(p, q):
    """Benjamini-Hochberg rejections (boolean), one row per simulated screen."""
    m = p.shape[-1]
    order = np.argsort(p, axis=-1)
    ps = np.take_along_axis(p, order, axis=-1)
    below = ps <= q * np.arange(1, m + 1) / m
    k = np.where(below.any(axis=-1), m - np.argmax(below[..., ::-1], axis=-1), 0)  # largest i below
    rej = np.zeros_like(below)
    np.put_along_axis(rej, order, np.arange(m) < k[..., None], axis=-1)
    return rej


# 200 simulated screens (invented): 10,000 genes, 1,000 truly changed with mean z = 3
reps, m, m1, q = 200, 10_000, 1_000, 0.05
z = rng.normal(size=(reps, m))
z[:, m - m1:] += 3.0
p = 2 * norm.sf(np.abs(z))
is_null = np.arange(m) < m - m1
for name, rej in (("BH, FDR 0.05", bh_mask(p, q)), ("Bonferroni, FWER 0.05", p <= 0.05 / m)):
    R = rej.sum(axis=1)
    V = (rej & is_null).sum(axis=1)
    fdp = V / np.maximum(R, 1)
    print(f"{name:22s} mean R {R.mean():6.1f} | mean V {V.mean():5.1f} | FDP mean {fdp.mean():.4f},"
          f" sd {fdp.std():.4f}, max {fdp.max():.3f} | P(V >= 1) {np.mean(V >= 1):.2f}")
print(f"target for BH: pi0 * q = {(m - m1) / m * q:.4f}")

# Complete null: every gene unchanged. FDR then equals P(any rejection), the FWER
p0 = rng.uniform(size=(2000, 10_000))
print(f"complete null: share of screens with any BH rejection {bh_mask(p0, q).any(axis=1).mean():.3f}")

# Estimating the false discovery proportion at a fixed cutoff t in one screen
one, t = p[0], 0.01
R_t = np.sum(one <= t)
pi0_hat = np.mean(one > 0.5) / 0.5
print(f"cutoff {t}: R = {R_t}, pi0 estimate {pi0_hat:.3f}, estimated FDP {m * t * pi0_hat / R_t:.3f},"
      f" true FDP {np.sum((one <= t) & is_null) / R_t:.3f}")
```

```text
BH, FDR 0.05           mean R  520.9 | mean V  23.9 | FDP mean 0.0457, sd 0.0102, max 0.072 | P(V >= 1) 1.00
Bonferroni, FWER 0.05  mean R   58.7 | mean V   0.1 | FDP mean 0.0010, sd 0.0040, max 0.019 | P(V >= 1) 0.06
target for BH: pi0 * q = 0.0450
complete null: share of screens with any BH rejection 0.044
cutoff 0.01: R = 759, pi0 estimate 0.904, estimated FDP 0.119, true FDP 0.124
```

## Worked example

> [!example] Is a raw cutoff of 0.01 good enough? (screen 1 above)
> 1. **Calls**: 759 of 10,000 genes have $p \le 0.01$.
> 2. **Null fraction**: the share of p-values above 0.5, divided by 0.5, gives $\hat\pi_0 = 0.904$.
> 3. **Expected false calls**: $10{,}000 \times 0.904 \times 0.01 = 90.4$.
> 4. **Estimated FDP**: $90.4/759 = 0.119$. About 12 % of this list is expected to be false (the simulation knows the truth: 12.4 %). A cutoff of 0.01 does not deliver an FDR of 5 % here.
> 5. **Decision**: to reach 5 %, lower the cutoff until $m \hat\pi_0 t / R(t) \le 0.05$, which is what Benjamini-Hochberg does with $\pi_0 = 1$; the q-value approach does it with $\hat\pi_0$.

## Common misconceptions

> [!warning] "FDR 5 % means each called gene has a 5 % chance of being false"
> It is an average over the list. Genes near the cutoff are far more likely to be null than the strongest hits (68 % versus 20 % in the P-Value example).

> [!warning] "FDR 5 % guarantees that at most 5 % of my list is false"
> The guarantee is on the expectation over repeated experiments. One list can exceed it: up to 7.2 % in the simulation, more under strong correlation.

> [!warning] "The FDR is the false positive rate"
> The false positive rate is $V/m_0$, a fraction of the true nulls; the FDR is $V/R$, a fraction of the calls. With 9,000 nulls, 24 false calls are a false positive rate of 0.27 % but an FDP of 4.6 % of a 521-gene list.

> [!warning] "An FDR of 10 % is sloppy"
> The level is a choice about the cost of false leads versus misses. For an exploratory list sent to validation, 10 % can be reasonable; what matters is that it was chosen before looking and is reported.

## Exercises

> [!question] Exercise 1 (L2)
> A study reports 1,200 differentially expressed genes at FDR 10 %. How many false discoveries does the list contain on average? Can you name them?

> [!success]- Solution
> About $0.10 \times 1{,}200 = 120$ (at most, since BH controls the FDR at $\pi_0 q \le q$). No: the FDR describes the list, not individual genes. Genes with the smallest adjusted p-values are the safest candidates for validation.

> [!question] Exercise 2 (L2)
> A screen of 5,000 tests has 4,500 true nulls. A procedure calls 300 features, 15 of them null. Compute the FDP, the false positive rate among nulls, and the power.

> [!success]- Solution
> FDP $= 15/300 = 0.05$. False positive rate $= 15/4{,}500 = 0.0033$. Power $= (300 - 15)/500 = 0.57$.

> [!question] Exercise 3 (L2)
> MACS-style swap: at threshold $t_1$, ChIP over control gives 20,000 peaks and control over ChIP 1,600; at a stricter $t_2$, 12,000 and 240. Compute both empirical FDRs and choose a threshold for a 5 % FDR.

> [!success]- Solution
> $1{,}600/20{,}000 = 8\%$ at $t_1$, $240/12{,}000 = 2\%$ at $t_2$. Only $t_2$ meets 5 %; a threshold in between could keep more peaks if its swap ratio is at most 5 %.[^macs]

> [!question] Exercise 4 (L3)
> In the two-group model with a fraction $\pi_0$ of nulls (uniform p-values) and real effects whose p-values have CDF $F_1$, show that the expected false calls divided by the expected calls at threshold $t$ equals $P(\text{null} \mid p \le t)$. Why does using $\pi_0 = 1$ make the estimate conservative?

> [!success]- Solution
> $E[V(t)] = m\pi_0 t$ and $E[R(t)] = m[\pi_0 t + (1 - \pi_0)F_1(t)]$. Their ratio is $\dfrac{\pi_0 t}{\pi_0 t + (1-\pi_0)F_1(t)} = \dfrac{P(p \le t \mid \text{null}) P(\text{null})}{P(p \le t)} = P(\text{null} \mid p \le t)$ by [[Bayes' Theorem]]. Replacing $\pi_0$ by $1 \ge \pi_0$ in the numerator $m\pi_0 t$ can only increase the estimate, so the true FDP is overestimated, never underestimated (in expectation).

> [!question] Exercise 5 (L3, Python)
> Simulate 10,000 tests (8,000 null, 2,000 with mean $z = 3$, seed 2003). Estimate $\pi_0$ from the p-values above 0.5 and compare the estimated and true FDP at cutoffs 0.001, 0.01 and 0.05, with $\hat\pi_0$ and with $\pi_0 = 1$.

> [!success]- Solution
> ```python
> import random
> from statistics import NormalDist
>
> PHI = NormalDist()
> rng = random.Random(2003)
> m, m1 = 10_000, 2_000                                   # simulated: 8,000 null, 2,000 real (mean z = 3)
> p = [2 * (1 - PHI.cdf(abs(rng.gauss(0, 1)))) for _ in range(m - m1)]
> p += [2 * (1 - PHI.cdf(abs(rng.gauss(3, 1)))) for _ in range(m1)]
> pi0 = sum(x > 0.5 for x in p) / (0.5 * m)               # flat floor of the histogram above 0.5
> print(f"pi0 estimate {pi0:.3f}")
> for t in (0.001, 0.01, 0.05):
>     R = sum(x <= t for x in p)
>     V = sum(x <= t for x in p[:m - m1])
>     print(f"t = {t}: R = {R}, estimated FDP {m * pi0 * t / R:.3f} (with pi0 = 1: {m * t / R:.3f}), true {V / R:.3f}")
> ```
> Output: $\hat\pi_0 = 0.827$; at $t = 0.001$, 744 calls, estimate 0.011 (0.013 with $\pi_0 = 1$), true 0.007; at $t = 0.01$, 1,374 calls, 0.060 (0.073), true 0.056; at $t = 0.05$, 2,079 calls, 0.199 (0.241), true 0.180. The estimates track the truth and err on the safe side, more so with $\pi_0 = 1$; note that a raw cutoff of 0.05 gives a list that is 18 % false.

## Mastery checklist

- [ ] 1 Recognized: I can define the FDR as the expected proportion of false discoveries among the discoveries.
- [ ] 2 Understood: I can contrast FDR with FWER and with the false positive rate, and explain why the FDP of one list varies.
- [ ] 3 Practiced: I can estimate $\pi_0$ and the FDP at a threshold, and compute an empirical FDR from a null comparison.
- [ ] 4 Applied: I called genes or peaks from real results at a stated FDR (the `padj` column, a MACS output) and justified the level.
- [ ] 5 Explained: I can explain q-values, the local false discovery rate and the two-group Bayesian reading, and what dependence and miscalibrated p-values do to FDR control.

## References

[^bh]: [[Benjamini 1995 - Controlling the False Discovery Rate]], *J R Stat Soc B* 57(1):289-300 (definition; equals the FWER when all nulls are true, smaller otherwise; gain in power).
[^isl13]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 13 "Multiple Testing" (the false discovery rate).
[^storey]: [[Storey 2003 - Statistical Significance for Genomewide Studies]], *PNAS* 100(16):9440-9445 (the q-value).
[^love]: [[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]], *Genome Biology* 15:550 (Wald tests per gene; lists of genes passing multiple-test adjustment).
[^bioc]: [[Bioconductor]], DESeq2 reference manual, `results()` (default `pAdjustMethod = "BH"`, adjusted p-values in `padj`); tool documentation, cited with the paper above.
[^schurch]: [[Schurch 2016 - How Many Biological Replicates Are Needed in an RNA-Seq Experiment]], *RNA* 22(6):839-851 (most of eleven tools control the FDR).
[^macs]: [[Zhang 2008 - Model-Based Analysis of ChIP-Seq (MACS)]], *Genome Biology* 9(9):R137 (empirical FDR by sample swap; not usable for differential binding).
