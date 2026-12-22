---
aliases:
  - Replication
  - Replicable Research
  - Robustness and Generalizability
  - Réplicabilité
tags:
  - type/concept
  - domain/scientific-practice
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Scientific Method]]"
  - "[[Hypothesis]]"
  - "[[Experimental Design]]"
  - "[[P-Value]]"
  - "[[Confidence Interval]]"
  - "[[Statistical Power]]"
related:
  - "[[Reproducibility]]"
  - "[[Computational Reproducibility]]"
  - "[[Reproducibility Crisis]]"
  - "[[Publication Bias]]"
  - "[[Biological Replicate]]"
  - "[[Technical Replicate]]"
  - "[[Batch Effect]]"
  - "[[Effect Size]]"
  - "[[Meta-Analysis]]"
  - "[[Analytical Flexibility]]"
  - "[[Genome-Wide Association Study]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Reproducibility and Replicability in Science (National Academies)]]"
  - "[[The Turing Way]]"
  - "[[Open Science Collaboration 2015 - Estimating the Reproducibility of Psychological Science]]"
  - "[[Vaux 2012 - Replicates and Repeats - What Is the Difference and Is It Significant]]"
  - "[[Clarke 2011 - Basic Statistical Analysis in Genetic Case-Control Studies]]"
---

# Replicability

> [!abstract]
> A result is replicable when a new study, with its own data, answers the same question and finds a consistent result; it is one of four different checks (reproducible, replicable, robust, generalizable), and a claim of "replication" is only meaningful once you know which one was done and how "consistent" was judged.

## Definition

**Replicability** is obtaining consistent results across studies aimed at answering the same scientific question, each of which has obtained its own data. It is distinct from **reproducibility**, obtaining consistent results with the same input data, computational steps, methods, code and conditions of analysis, and from **generalizability**, the extent to which results apply in other contexts or populations than the original one.[^nasem] The Turing Way adds **robustness**: the same data analysed in a different way give a qualitatively similar answer.[^turing]

## Why it matters

- **Validation cohorts.** A genetic association found in one case-control sample is accepted only once it is confirmed in independent samples ([[Genome-Wide Association Study]]).[^clarke] The same logic applies to an expression signature validated on a second cohort: that is a replication, not a rerun.
- **Pipelines.** Rerunning [[10-genomic-pipeline]] from a clean clone on the same FASTQ files tests reproducibility; rerunning it with a second aligner or variant caller tests robustness. Neither says anything about whether a new set of patients would show the same variants.
- **Reading papers.** "We reproduced the result" can mean any of the four checks, depending on the field and the author. Knowing which one was done tells you which errors it could have caught.

## Core (L2)

### Four checks, one grid

Cross two questions: is the data the same, and is the analysis the same?[^turing]

| | Same data | Different data |
|---|---|---|
| **Same analysis** | reproducible | replicable |
| **Different analysis** | robust | generalizable |

Each cell rules out a different kind of error:

| Check | What a success rules out | What it cannot rule out |
|---|---|---|
| Reproducible | coding errors, undocumented steps, lost files | a flawed design, chance, bias in the data |
| Robust | dependence on one arbitrary analysis choice | chance in this one sample |
| Replicable | a fluke of the original sample | a bias shared by both studies (same protocol, same confounder) |
| Generalizable | dependence on one population, assay or method | nothing is final: each extension is a new claim |

The vocabulary is not stable. The National Academies report documents contradictory uses of "reproducibility" and "replicability" across fields,[^nasem] and the Association for Computing Machinery adopted in 2013 definitions that swap the two words relative to the older usage of computational science.[^turing] This vault follows the National Academies; when reading a paper, check its definitions before trusting its title. NASEM's generalizability (other contexts or populations) and the Turing Way's generalizable cell (different data and analysis) overlap but are not identical: a mouse result tested in human tissue with a different assay fits both.

### Which one did a study test?

```mermaid
flowchart TD
    A{"New data collected?"} -- no --> B{"Same code, parameters, versions?"}
    B -- yes --> R1["reproducibility"]
    B -- no --> R2["robustness"]
    A -- yes --> C{"Same population, protocol and analysis?"}
    C -- yes --> R3["replicability (close replication)"]
    C -- "no: new population, assay or method" --> R4["generalizability"]
```

In bioinformatics terms (invented examples):

| Claim in a paper | Check actually done |
|---|---|
| "We reran the authors' workflow on their deposited reads and obtained identical counts" | reproducibility |
| "Re-analysing their count matrix with a different differential expression tool gave the same top genes" | robustness |
| "The SNP was associated with the disease in an independent cohort genotyped and analysed the same way" | replicability |
| "The mouse expression signature also separates human tumour samples measured by proteomics" | generalizability |

### Replicates inside a study are not a replication

Measuring the same sample several times ([[Technical Replicate]]) checks how well the experiment was performed; only independent repeats, on independent biological material, test the hypothesis and count as the sample size.[^vaux] Even many [[Biological Replicate|biological replicates]] processed in one lab, one week and one batch share whatever that context added ([[Batch Effect]]). A replication is a new study, by design exposed to new samples and new conditions.

### What counts as "consistent"

A replication never gives the same number: both estimates carry sampling error. The National Academies point out that requiring both studies to be statistically significant has many limitations, and recommend judging how close the two results are given their uncertainty; a successful replication does not guarantee that the original result was correct, and a single failed replication does not conclusively refute it.[^nasem-assess]

The criteria disagree in practice. In the replication of 100 psychology studies, 97 % of the originals but 36 % of the replications were significant; 47 % of the original effect sizes fell inside the replication's 95 % confidence interval; 39 % of the effects were rated as replicated by the teams.[^osc] Four criteria, four answers: a "replication rate" is meaningless without its criterion (formalized below).

## Advanced (L3)

### A true effect often "fails" to replicate

Suppose the original study was just significant ($z_1 = 1.96$) and the true effect equals its estimate. A replication of the same size then has $z_2 \sim \mathcal N(1.96, 1)$ and is significant with probability $\Phi(0) = 0.5$: a coin toss, with nothing wrong anywhere (Exercise 3). It gets worse, because published originals are selected on significance and so overestimate the effect ([[Publication Bias]], [[Statistical Power#Low power exaggerates what is found]]). In the simulation below, every study measures the same real effect of 0.5 SD with 20 samples per group (power 0.35): only 35 % of the replications are significant, yet 94 % fall inside the prediction interval of their original. With four times more samples in the replication, 89 % are significant. Low replication rates under the significance criterion are partly a statement about the power of replications.

### Heterogeneity between studies

Two labs never measure exactly the same quantity: populations, protocols and batches differ. If each study's true effect deviates from a common mean with variance $\tau^2$, the difference of two estimates has variance $s_1^2 + s_2^2 + 2\tau^2$, and a fair prediction interval widens accordingly. A large $\tau$ is itself informative: the effect depends on context, which is a question of generalizability, and random-effects [[Meta-Analysis]] estimates it from many studies.

## Mathematical representation

Let $\theta$ be the true effect (a difference of means, a log fold change, a log odds ratio), $\hat\theta_1$ and $\hat\theta_2$ the original and replication estimates with standard errors $s_1, s_2$, and $z = z_{1-\alpha/2}$ (1.96 for $\alpha = 0.05$). Common criteria for "replicated":

| Criterion | Rule |
|---|---|
| significance | $\lvert\hat\theta_2 / s_2\rvert > z$ and $\operatorname{sign}\hat\theta_2 = \operatorname{sign}\hat\theta_1$ |
| original in replication CI | $\lvert\hat\theta_1 - \hat\theta_2\rvert \le z\, s_2$ |
| prediction interval | $\lvert\hat\theta_2 - \hat\theta_1\rvert \le z \sqrt{s_1^2 + s_2^2}$ |
| difference test | $p = 2\left(1 - \Phi\!\left(\lvert\hat\theta_1 - \hat\theta_2\rvert / \sqrt{s_1^2 + s_2^2}\right)\right) > \alpha$ |

If both studies estimate the same $\theta$ without selection, $\hat\theta_2 - \hat\theta_1 \sim \mathcal N(0, s_1^2 + s_2^2)$, so the prediction interval holds with probability exactly $1 - \alpha$; the CI criterion ignores $s_1$ and fails more often. If $\theta = \hat\theta_1$ (the optimistic assumption), the significance criterion succeeds with probability about $\Phi\!\left(z_1\sqrt{n_2/n_1} - z\right)$, where $z_1 = \hat\theta_1/s_1$ and $n_1, n_2$ are the sample sizes.

## Computational representation

The grid is a lookup table; the criteria are a few lines each. Standard library only.

```python
from statistics import NormalDist

Z = NormalDist()

def which_test(same_data: bool, same_analysis: bool) -> str:
    """Turing Way grid: what a new result that agrees with the original shows."""
    return {(True, True): "reproducible", (False, True): "replicable",
            (True, False): "robust", (False, False): "generalisable"}[(same_data, same_analysis)]

def replication_checks(est1, se1, est2, se2, alpha=0.05):
    """Compare an original estimate (est1, se1) with a replication estimate (est2, se2)."""
    z_crit = Z.inv_cdf(1 - alpha / 2)
    p2 = 2 * (1 - Z.cdf(abs(est2 / se2)))
    se_diff = (se1 ** 2 + se2 ** 2) ** 0.5
    return {
        "significant, same sign": p2 < alpha and est1 * est2 > 0,
        "original in replication CI": abs(est1 - est2) <= z_crit * se2,
        "in prediction interval": abs(est2 - est1) <= z_crit * se_diff,
        "difference p": round(2 * (1 - Z.cdf(abs(est1 - est2) / se_diff)), 3),
    }

for same_data in (True, False):
    for same_analysis in (True, False):
        print(f"same data {same_data!s:5}  same analysis {same_analysis!s:5} -> {which_test(same_data, same_analysis)}")

# Invented example: original log2 fold change 1.2 (SE 0.5), replication 0.5 (SE 0.3)
print(replication_checks(1.2, 0.5, 0.5, 0.3))
```

```text
same data True   same analysis True  -> reproducible
same data True   same analysis False -> robust
same data False  same analysis True  -> replicable
same data False  same analysis False -> generalisable
{'significant, same sign': False, 'original in replication CI': False, 'in prediction interval': True, 'difference p': 0.23}
```

The simulation behind the Advanced section: originals and replications of one real effect, with or without publishing only the significant originals.

```python
import random

def simulate(theta=0.5, n1=20, n2=20, select=True, studies=20_000, seed=1):
    """Originals and replications of the same true effect theta (SD units, n per group)."""
    rng = random.Random(seed)
    se1, se2 = (2 / n1) ** 0.5, (2 / n2) ** 0.5
    z = Z.inv_cdf(0.975)
    kept = sig = inside = 0
    for _ in range(studies):
        est1 = rng.gauss(theta, se1)
        if select and est1 / se1 < z:          # only significant positive originals published
            continue
        est2 = rng.gauss(theta, se2)
        checks = replication_checks(est1, se1, est2, se2)
        kept += 1
        sig += checks["significant, same sign"]
        inside += checks["in prediction interval"]
    return round(sig / kept, 3), round(inside / kept, 3)

print("power of one study, n = 20:", round(1 - Z.cdf(Z.inv_cdf(0.975) - 0.5 / 0.1 ** 0.5), 3))
print("all originals, n2 = 20     :", simulate(select=False))
print("significant only, n2 = 20  :", simulate())
print("significant only, n2 = 80  :", simulate(n2=80))
```

```text
power of one study, n = 20: 0.352
all originals, n2 = 20     : (0.33, 0.948)
significant only, n2 = 20  : (0.348, 0.938)
significant only, n2 = 80  : (0.891, 0.933)
```

Each pair is (fraction significant, fraction inside the prediction interval). The effect is real in every simulated study: a 35 % "replication rate" here measures power, not truth. Selecting the originals lowers the prediction-interval coverage below 95 % because the selected originals overestimate $\theta$.

## Worked example

> [!example] One gene, two studies (invented numbers)
> An original study reports a log2 fold change of 1.2 (SE 0.5, $z = 2.4$, $p = 0.016$). An independent cohort, same protocol and pipeline (a replication), finds 0.5 (SE 0.3, $z = 1.67$, $p = 0.096$).
>
> 1. **Significance**: the replication is not significant. "Failed".
> 2. **Original in replication CI**: $\lvert 1.2 - 0.5\rvert = 0.7 > 1.96 \times 0.3 = 0.59$. "Failed".
> 3. **Prediction interval**: $1.96\sqrt{0.5^2 + 0.3^2} = 1.96 \times 0.583 = 1.14 \ge 0.7$. "Consistent"; the difference test gives $p = 0.23$.
> 4. **Pooling** (inverse-variance weights $1/0.25 = 4$ and $1/0.09 = 11.1$): $\hat\theta = (4 \times 1.2 + 11.1 \times 0.5)/15.1 = 0.69$, SE $1/\sqrt{15.1} = 0.26$.
> 5. **Honest summary**: the two studies are compatible; together they support an up-regulation, probably smaller than first reported. Neither "replicated" nor "failed" describes this well ([[Meta-Analysis]]).

## Common misconceptions

> [!warning] "Reproducible means correct"
> Rerunning the same code on the same data only checks the computation. A confounded design ([[Confounding]]) reproduces perfectly, every time.

> [!warning] "A non-significant replication proves the original was a false positive"
> A replication has its own power. With a real effect and the original's sample size it can fail half the time or more; judge the two estimates together, with their uncertainty.[^nasem-assess]

> [!warning] "Our triplicates show the result replicates"
> Technical replicates measure assay noise within one experiment.[^vaux] Replication needs new biological material, and ideally a new lab, batch and time.

> [!warning] "Everyone means the same thing by reproducible"
> Fields use the words in opposite senses.[^nasem][^turing] Look for what was actually reused: data, code, protocol or population.

## Exercises

> [!question] Exercise 1 (L2)
> Classify each check as reproducibility, robustness, replicability or generalizability: (a) a reviewer runs the authors' container on their deposited BAM files; (b) the same reads are aligned with another aligner and the same variants are called; (c) a second hospital sequences new patients with the same panel and pipeline; (d) a drug-response marker found in cell lines is tested in patient-derived xenografts.

> [!success]- Solution
> (a) reproducibility: same data, same analysis. (b) robustness: same data, different analysis. (c) replicability: new data, same protocol and analysis. (d) generalizability: new biological system and context. Only (c) and (d) can reveal that the original sample was a fluke; only (d) tests whether the result extends beyond its model system.

> [!question] Exercise 2 (L2)
> An original study reports an effect of 0.8 (SE 0.25); the replication finds 0.6 (SE 0.25). Apply the four criteria by hand.

> [!success]- Solution
> Replication $z = 2.4$, significant with the same sign: success. $\lvert 0.8 - 0.6\rvert = 0.2 \le 1.96 \times 0.25 = 0.49$: original inside the replication CI. Prediction interval half-width $1.96\sqrt{0.125} = 0.69 \ge 0.2$: consistent; difference $z = 0.2/0.354 = 0.57$, $p = 0.57$. All criteria agree here; they disagree mostly when the replication is small or the original was barely significant.

> [!question] Exercise 3 (L3, Python)
> Assume the true effect equals the original estimate. Using `Z` from the code above, compute the probability that a replication is significant at 0.05 when the original had $p = 0.05$, $0.01$ or $0.001$, with the same sample size and with 4 times more samples. What does this say about interpreting a replication rate?

> [!success]- Solution
> ```python
> def p_replication_significant(p_original, ratio_n=1.0, alpha=0.05):
>     """P(replication significant) if the true effect equals the original estimate."""
>     z1 = Z.inv_cdf(1 - p_original / 2)
>     return Z.cdf(z1 * ratio_n ** 0.5 - Z.inv_cdf(1 - alpha / 2))
>
> for p in (0.05, 0.01, 0.001):
>     print(p, round(p_replication_significant(p), 3), round(p_replication_significant(p, 4), 3))
> ```
>
> ```text
> 0.05 0.5 0.975
> 0.01 0.731 0.999
> 0.001 0.908 1.0
> ```
>
> Even in the best case (no inflation, no heterogeneity), a just-significant result replicates half the time at the same size. Since published effects are usually inflated, these are upper bounds. A replication rate depends on the originals' p-values and on replication size, so it must be interpreted with both.

> [!question] Exercise 4 (L3, Python)
> An original study found $d = 0.8$ with 20 samples per group. You suspect the true effect is half as large. How many samples per group does a replication need for 90 % power at $\alpha = 0.05$ (normal approximation, $n = 2(z_{1-\alpha/2} + z_{1-\beta})^2/d^2$)? What was the original's $z$?

> [!success]- Solution
> ```python
> import math
> z_a, z_b = Z.inv_cdf(0.975), Z.inv_cdf(0.90)
> print(math.ceil(2 * (z_a + z_b) ** 2 / 0.4 ** 2), round(0.8 / (2 / 20) ** 0.5, 2))
> ```
>
> ```text
> 132 2.53
> ```
>
> 132 per group, more than six times the original 20: planning a replication on the original estimate (which would ask for about 33 per group) would leave it underpowered if the effect was inflated ([[Statistical Power]]). The original was significant ($z = 2.53$) but not by much, a hint that its estimate is noisy.

## Mastery checklist

- [ ] 1 Recognized: I can define replicability and say how it differs from reproducibility.
- [ ] 2 Understood: I can place reproducible, replicable, robust and generalizable in the grid, and say which errors each check can and cannot catch.
- [ ] 3 Practiced: I can apply the significance, confidence-interval and prediction-interval criteria to a pair of estimates, by hand and in Python.
- [ ] 4 Applied: for a published validation claim in genomics, I identify which check was done and whether the conclusion matches it.
- [ ] 5 Explained: I can explain why a real effect often fails to replicate under the significance criterion, and how selection and heterogeneity change the picture.

## References

[^nasem]: [[Reproducibility and Replicability in Science (National Academies)]], definitions of reproducibility, replicability and generalizability, and the inconsistent use of the terms across fields.
[^nasem-assess]: [[Reproducibility and Replicability in Science (National Academies)]], discussion of how to assess replicability (proximity and uncertainty of results, limits of repeated statistical significance).
[^turing]: [[The Turing Way]], Guide for reproducible research, "Definitions" page (reproducible, replicable, robust, generalisable; the ACM 2013 terminology).
[^osc]: [[Open Science Collaboration 2015 - Estimating the Reproducibility of Psychological Science]], *Science* 349(6251):aac4716.
[^vaux]: [[Vaux 2012 - Replicates and Repeats - What Is the Difference and Is It Significant]], *EMBO Reports* 13(4):291-296.
[^clarke]: [[Clarke 2011 - Basic Statistical Analysis in Genetic Case-Control Studies]], *Nature Protocols*, section on replication.
