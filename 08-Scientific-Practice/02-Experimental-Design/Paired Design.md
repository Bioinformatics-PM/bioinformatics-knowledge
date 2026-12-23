---
aliases:
  - Paired Comparison
  - Matched-Pairs Design
  - Within-Subject Design
  - Plan apparié
tags:
  - type/concept
  - domain/scientific-practice
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Experimental Unit]]"
  - "[[Randomization]]"
  - "[[Randomized Block Design]]"
  - "[[Student's t-Test]]"
  - "[[Variance]]"
related:
  - "[[Confounding]]"
  - "[[Biological Replicate]]"
  - "[[Technical Replicate]]"
  - "[[Pilot Study]]"
  - "[[Statistical Power]]"
  - "[[Correlation]]"
  - "[[Wilcoxon Rank-Sum Test]]"
  - "[[Linear Mixed Model]]"
  - "[[Observational Study]]"
  - "[[Differential Expression Analysis]]"
  - "[[Somatic Variant Calling]]"
  - "[[Paired-End Read]]"
projects: []
sources:
  - "[[Experimental Design for Laboratory Biologists (Lazic)]]"
  - "[[Krzywinski 2014 - Designing Comparative Experiments]]"
  - "[[Krzywinski 2014 - Analysis of Variance and Blocking]]"
  - "[[Wilcoxon 1945 - Individual Comparisons by Ranking Methods]]"
  - "[[Law 2020 - A Guide to Creating Design Matrices for Gene Expression Experiments]]"
---

# Paired Design

> [!abstract]
> Measure both conditions on the same unit (or on two closely matched units) and compare within each pair: everything that makes one patient, animal or cell line different from another cancels out of the comparison.

## Definition

In a **paired design**, each [[Experimental Unit]], or each pair of closely matched units, provides one observation under each of two conditions, and the analysis compares the conditions within pairs. The difference between the two measurements of a pair is free of the between-unit variation, which is why a paired design can need far fewer units than an unpaired one; how much it gains depends on the correlation $\rho$ between the two measurements of a unit.[^lazic][^krzd] A paired design is a [[Randomized Block Design]] with two treatments and blocks of size two: the paired t-test is the everyday example of blocking.[^krzb][^krzd]

Three ways to obtain pairs:

| Kind | Example | Randomize what? |
|---|---|---|
| Self-pairing, split unit | one cell line split into a vehicle well and a drug well; one RNA sample split into two library kits | which aliquot or well gets which condition |
| Self-pairing, two sites or two times | left and right eye; before and after treatment | side: yes; time: impossible (see Core) |
| Natural pairs | tumor and matched normal tissue of one patient; twins; littermates | nothing for tumor/normal (an observational comparison) |

## Why it matters

- **Clinical omics is paired by construction.** Tumor and adjacent normal tissue, pre- and post-treatment biopsies, or stimulated and unstimulated cells from one donor: patients differ so much in baseline expression that the paired comparison is often the only one with power ([[Student's t-Test#Bio: tumor versus matched normal tissue]]).
- **The design matrix must carry the pairing.** In a [[Differential Expression Analysis]], pairs enter as a unit factor, `~ patient + condition`: the paired t-test generalized to a linear model with one intercept per patient ([[Design Matrix]]).[^law]
- **Somatic variant calling uses the matched normal.** The normal sample of the same patient carries the same germline genome, so a variant present in both is germline and a variant only in the tumor is a candidate somatic mutation ([[Somatic Variant Calling]], [[Somatic Mutation]]).
- **The sample sheet must record it.** A column with the patient or line identifier is what makes a paired analysis possible; once lost, the pairing cannot be reconstructed honestly (Exercise 4).

## Core (L2)

### What cancels and what remains

Model each measurement as unit effect + condition effect + noise. The unit effect (a patient's baseline, a cell line's growth rate) is shared by both measurements of the pair and disappears from their difference; only the within-unit noise is left ([[Student's t-Test#Why pairing works]] gives the variance formula). The figure shows invented data from the worked example: read as two groups, the drug effect is lost in the spread between organoid lines; read as pairs, seven of eight lines go down.

![[paired-versus-unpaired-reading.svg]]

### When pairing helps, and when it does not

The gain depends on $\rho$, the share of variance that comes from units.[^krzd] With the same number of measurements, a paired test on $n$ units has $n - 1$ degrees of freedom, against $2n - 2$ for the two-sample test on $2n$ units. If units barely differ ($\rho$ small), pairing removes little variance but halves the degrees of freedom, and the paired test can have less power than the two-sample test.[^krzd] The simulation below puts numbers on it: with 8 pairs and an effect of 0.8 SD, the paired test has power 0.28 at $\rho = 0$ (against 0.32 unpaired), 0.50 at $\rho = 0.5$ and 0.87 at $\rho = 0.8$.

### Randomize within pairs

Pairing controls the unit; it does not control the order or position of the two measurements. Which well of a split culture receives the drug, which eye is treated, which sample of the pair is processed first: these are allocated at random within each pair ([[Randomization]]). When the two conditions are two times (before and after), randomization is impossible: the difference contains the treatment and everything else that changed between the two measurements (time, handling, instrument drift). A before-after study needs a control group measured at the same two times, otherwise time is [[Confounding|confounded]] with treatment.

### Analysis follows the design

| Design | Analysis |
|---|---|
| Paired, roughly normal differences | paired t-test on the differences ([[Student's t-Test]]) |
| Paired, outliers or skewed differences | Wilcoxon signed-rank test on the signed ranks of the differences ([[Wilcoxon Rank-Sum Test]])[^wilcoxon] |
| Paired, more covariates or many genes | linear model with a unit term, `~ unit + condition` |
| Unpaired | two-sample (Welch) test |

## Advanced (L3)

### Missing partners and mixed models

If one member of a pair fails quality control, the paired t-test must drop the whole pair. A [[Linear Mixed Model]] with a random intercept per unit, $y_{ij} = \mu + \tau_j + u_i + \varepsilon_{ij}$, uses the complete pairs for the within-unit comparison and still includes the incomplete ones; the same model handles more than two conditions per unit (a block design) and repeated time points.[^law]

### Matched pairs in observational studies

Natural pairs (tumor and normal) and matched pairs (each case matched to a control of the same age and sex) are [[Observational Study|observational]] designs: no one assigned the condition. Pairing removes what the two members share, and nothing else; a variable that differs within pairs can still confound the comparison. Matching is also part of the design that the analysis must respect: analysing matched pairs as independent groups discards the matching and its benefit.

### Pairing and technical replication

A split-unit design with the same RNA in two protocols measures the protocol effect against technical noise only, which is the right comparison for a protocol question. For a biological question, the units must be independent [[Biological Replicate|biological replicates]]: measuring one sample twice under each condition creates [[Technical Replicate|technical replicates]], not pairs ([[Pseudoreplication]]).

## Mathematical representation

Unit $i = 1, \dots, n$ measured under conditions $j \in \{1, 2\}$:

$$y_{ij} = \mu + \tau_j + u_i + \varepsilon_{ij}, \qquad u_i \sim \mathcal N(0, \sigma_u^2), \quad \varepsilon_{ij} \sim \mathcal N(0, \sigma_\varepsilon^2),$$

all independent, with $\mu$ the overall mean, $\tau_j$ the condition effects, $u_i$ the unit effect and $\varepsilon_{ij}$ the within-unit noise. Each measurement has variance $\sigma^2 = \sigma_u^2 + \sigma_\varepsilon^2$, and the two measurements of a unit have covariance $\sigma_u^2$ and correlation

$$\rho = \frac{\sigma_u^2}{\sigma_u^2 + \sigma_\varepsilon^2}.$$

> [!tip] In plain words
> Each unit is measured under both conditions, and its own level $u_i$ is in both results. Subtracting one from the other removes $u_i$, and with it all the differences between units.
>
> Of all the variation, this is the share that comes from differences between units. With a variance of 9 between units and 1 within, $\rho$ is 0.9: a unit that is high in one condition tends to be high in the other.

The within-pair difference $d_i = y_{i2} - y_{i1} = (\tau_2 - \tau_1) + \varepsilon_{i2} - \varepsilon_{i1}$ has variance $2\sigma_\varepsilon^2 = 2\sigma^2(1 - \rho)$. Hence

$$\operatorname{Var}(\bar d) = \frac{2\sigma^2(1 - \rho)}{n} \quad\text{(paired, } n \text{ units)}, \qquad \operatorname{Var}(\bar y_2 - \bar y_1) = \frac{2\sigma^2}{m} \quad\text{(unpaired, } m \text{ units per group)}.$$

> [!tip] In plain words
> Pairing removes the differences between units, so it helps most when the two measurements of a unit resemble each other. With $\rho = 0.9$, 10 pairs are as precise as 100 units per group without pairing.

The two are equal when $m = n/(1 - \rho)$: one pair is worth $1/(1 - \rho)$ units per group. Plugging $\sigma_d^2 = 2\sigma^2(1-\rho)$ into the normal-approximation sample size of [[Statistical Power]] gives the number of pairs

$$n \approx \frac{(z_{1-\alpha/2} + z_{1-\beta})^2 \, 2\sigma^2(1 - \rho)}{\delta^2},$$

that is $(1 - \rho)$ times the size of each group of the unpaired design, with $\delta$ the true difference, $\alpha$ the significance level and $1 - \beta$ the power.

> [!tip] In plain words
> More noise calls for more pairs, and a strong resemblance within pairs calls for fewer. The $z$ terms set the price of certainty: lower risks of error cost more pairs. Looking for a difference half as large takes four times as many pairs.

## Computational representation

The worked example by hand, with the standard library (`statistics.correlation` and `covariance` need Python 3.10 or later):

```python
import math
import statistics as st

# Log2 viability of 8 patient-derived organoid lines, vehicle and drug wells (invented)
vehicle = [10.2, 11.5, 9.1, 12.0, 10.8, 9.7, 11.1, 10.4]
drug    = [ 9.5, 10.9, 8.7, 11.2, 10.4, 8.9, 10.6, 10.5]

d = [y - x for x, y in zip(vehicle, drug)]
n = len(d)
d_bar, s_d = st.mean(d), st.stdev(d)
t_paired = d_bar / (s_d / math.sqrt(n))
print(f"paired:   mean diff {d_bar:.3f}, SD of diffs {s_d:.3f}, SE {s_d / math.sqrt(n):.3f}, t = {t_paired:.2f}, df = {n - 1}")

# The same numbers treated as two independent groups (Welch)
v1, v2 = st.variance(vehicle), st.variance(drug)
se_unpaired = math.sqrt(v1 / n + v2 / n)
print(f"unpaired: SD vehicle {math.sqrt(v1):.3f}, SD drug {math.sqrt(v2):.3f}, SE {se_unpaired:.3f}, t = {d_bar / se_unpaired:.2f}")

# Variance components: within-line noise from the differences, between-line from the covariance
rho = st.correlation(vehicle, drug)
s2_within = s_d ** 2 / 2
s2_between = st.covariance(vehicle, drug)
print(f"rho = {rho:.3f}, within-line SD = {math.sqrt(s2_within):.3f}, between-line SD = {math.sqrt(s2_between):.3f}")
print(f"unpaired group size giving the same SE as {n} pairs: about {n / (1 - rho):.0f} per group")
```

```text
paired:   mean diff -0.512, SD of diffs 0.295, SE 0.104, t = -4.92, df = 7
unpaired: SD vehicle 0.950, SD drug 0.934, SE 0.471, t = -1.09
rho = 0.951, within-line SD = 0.209, between-line SD = 0.919
unpaired group size giving the same SE as 8 pairs: about 164 per group
```

The p-values, and the power of both designs by simulation with the same number of measurements: $n = 8$ units measured twice against 16 units measured once, effect 0.8 SD, 20,000 experiments per value of $\rho$.

```python
import numpy as np
from scipy import stats

print(f"paired p = {stats.ttest_rel(drug, vehicle).pvalue:.4f}, "
      f"Welch p = {stats.ttest_ind(drug, vehicle, equal_var=False).pvalue:.2f}")

def power_paired_vs_unpaired(n, delta, rho, total_sd=1.0, n_sim=20_000, alpha=0.05, seed=1):
    """Same number of measurements (2n): n units measured twice (paired t-test)
    against 2n units measured once, n per condition (pooled two-sample t-test)."""
    rng = np.random.default_rng(seed)
    sd_unit, sd_noise = total_sd * np.sqrt(rho), total_sd * np.sqrt(1 - rho)
    # paired: one unit effect shared by both measurements of a unit
    u = rng.normal(0, sd_unit, size=(n_sim, n))
    a = u + rng.normal(0, sd_noise, size=(n_sim, n))
    b = u + delta + rng.normal(0, sd_noise, size=(n_sim, n))
    diff = b - a
    t_pair = diff.mean(axis=1) / (diff.std(axis=1, ddof=1) / np.sqrt(n))
    p_pair = 2 * stats.t.sf(np.abs(t_pair), n - 1)
    # unpaired: different units in each condition
    x = rng.normal(0, total_sd, size=(n_sim, n))
    y = delta + rng.normal(0, total_sd, size=(n_sim, n))
    sp2 = (x.var(axis=1, ddof=1) + y.var(axis=1, ddof=1)) / 2
    t_unp = (y.mean(axis=1) - x.mean(axis=1)) / np.sqrt(2 * sp2 / n)
    p_unp = 2 * stats.t.sf(np.abs(t_unp), 2 * n - 2)
    return (p_pair < alpha).mean(), (p_unp < alpha).mean()

print(" rho  paired  unpaired")
for rho in (0.0, 0.2, 0.5, 0.8, 0.95):
    pw_pair, pw_unp = power_paired_vs_unpaired(n=8, delta=0.8, rho=rho)
    print(f"{rho:4.2f}  {pw_pair:6.3f}  {pw_unp:8.3f}")
```

```text
paired p = 0.0017, Welch p = 0.30
 rho  paired  unpaired
0.00   0.284     0.319
0.20   0.343     0.319
0.50   0.498     0.319
0.80   0.867     0.319
0.95   1.000     0.319
```

The unpaired column does not depend on $\rho$: its units are all different. The paired design wins from $\rho \approx 0.2$ upward, and at $\rho = 0.95$ it detects the effect in essentially every experiment.

## Worked example

> [!example] Drug response in organoid lines (invented data)
> Eight patient-derived organoid lines; each is split into two wells, and a coin decides which well receives the drug.
>
> 1. **Differences** (drug − vehicle): −0.7, −0.6, −0.4, −0.8, −0.4, −0.8, −0.5, +0.1. Mean $\bar d = -0.512$, SD $s_d = 0.295$, SE $0.295/\sqrt 8 = 0.104$.
> 2. **Paired test**: $t = -4.92$ on 7 df, $p = 0.0017$. The drug lowers viability by about 0.5 log2 units, a factor $2^{-0.51} \approx 0.70$.
> 3. **Ignoring the pairs**: each group has SD about 0.94, because lines differ by up to 2.9 log2 units. Welch $t = -1.09$, $p = 0.30$.
> 4. **Variance components**: $\hat\rho = 0.95$; between-line SD 0.92, within-line SD 0.21. Most of the variation is the identity of the line.
> 5. **Design value**: an unpaired experiment would need about $8/(1 - 0.95) \approx 164$ lines per group for the same standard error. Pairing is not a statistical trick here; it is what makes the experiment feasible.

## Common misconceptions

> [!warning] "Paired-end reads make a paired design"
> A [[Paired-End Read|paired-end read]] is two reads from the two ends of one DNA fragment, a sequencing format. A paired design is a way of allocating conditions to units. The two meanings are unrelated.

> [!warning] "Pairing always increases power"
> Only if units really differ. When $\rho$ is small, pairing removes little variance and halves the degrees of freedom: at $\rho = 0$ the simulation gives 0.28 paired against 0.32 unpaired.[^krzd]

> [!warning] "Two groups of equal size can be paired at analysis time"
> Pairing comes from the design. Sorting both groups and pairing them by rank manufactures a correlation that does not exist and produces false positives in about 43 % of null experiments (Exercise 4).

> [!warning] "Before and after on the same animals is a controlled experiment"
> Pairing controls the animal, not the time. Without a control group measured at the same times, any change between the two measurements (season, handling, instrument drift) is read as a treatment effect.

## Exercises

> [!question] Exercise 1 (L2)
> Which of these are paired designs, and what is the unit of pairing? (a) Tumor and adjacent normal tissue from 10 patients. (b) Six treated and six control mice from different litters. (c) PBMCs from 5 donors, each sample split into a stimulated and an unstimulated aliquot. (d) One library sequenced on two lanes. (e) One eye treated and the other untreated in 8 rabbits.

> [!success]- Solution
> (a) Paired, natural pairs: the patient (observational: no one assigned tumor status). (b) Not paired: two independent groups; pairing by litter would have required two mice per litter, one per condition. (c) Paired, split unit: the donor; randomize which aliquot is stimulated. (d) Not a comparison of conditions: the two lanes are [[Technical Replicate|technical replicates]] of one sample. (e) Paired, two sites: the rabbit; randomize which eye is treated.

> [!question] Exercise 2 (L2)
> Between-unit SD $\sigma_u = 0.9$ and within-unit SD $\sigma_\varepsilon = 0.3$. Compute $\rho$, the ratio of the variances of the paired and unpaired mean differences (same $n$), and the number of units per group an unpaired design needs to match 10 pairs.

> [!success]- Solution
> $\rho = 0.81/(0.81 + 0.09) = 0.9$. Ratio $1 - \rho = 0.1$: the paired mean difference has ten times less variance. Matching 10 pairs needs $10/(1 - 0.9) = 100$ units per group, 200 units against 10.

> [!question] Exercise 3 (L2)
> An unpaired design needs $n = 2(1.96 + 0.84)^2/0.5^2 \approx 63$ units per group to detect $\delta = 0.5\sigma$ with 80 % power at $\alpha = 0.05$ ([[Statistical Power]]). With a paired design and $\rho = 0.6$, how many pairs, units and measurements are needed? Compare.

> [!success]- Solution
> Pairs: $62.7 \times (1 - 0.6) = 25.1$, so 26 pairs (normal approximation; the t correction adds one or two). Units: 26 against 126. Measurements: 52 against 126. Pairing saves both animals or patients and assays, provided that measuring each unit twice is possible.

> [!question] Exercise 4 (L3, Python)
> Simulate 20,000 null experiments with two independent groups of 8 standard normal values (seed 5). Apply the paired t-test (a) pairing values in the order recorded, (b) after sorting both groups and pairing them by rank. Report the false-positive rate at $\alpha = 0.05$ and explain.

> [!success]- Solution
> ```python
> rng = np.random.default_rng(5)
> n_units, n_null = 8, 20_000
> g1 = rng.normal(0, 1, size=(n_null, n_units))      # no true difference
> g2 = rng.normal(0, 1, size=(n_null, n_units))
>
> def paired_p(a, b):
>     dd = b - a
>     t = dd.mean(axis=1) / (dd.std(axis=1, ddof=1) / np.sqrt(a.shape[1]))
>     return 2 * stats.t.sf(np.abs(t), a.shape[1] - 1)
>
> print("pair in recorded order:", (paired_p(g1, g2) < 0.05).mean())
> print("sort both, pair by rank:", (paired_p(np.sort(g1, axis=1), np.sort(g2, axis=1)) < 0.05).mean())
> # pair in recorded order: 0.0492
> # sort both, pair by rank: 0.4326
> ```
>
> (a) An arbitrary pairing of independent values keeps the 5 % rate: the differences are independent with the right variance (the test only wastes degrees of freedom). (b) Sorting matches the smallest with the smallest and so on: the "pairs" become strongly correlated, the SD of the differences shrinks, and the t statistic explodes. A pairing must exist before the data are seen.

> [!question] Exercise 5 (L3)
> In a paired RNA-seq study of 12 patients (tumor and normal), three normal samples fail quality control. Compare three analyses: paired test on the 9 complete pairs, unpaired test on all 21 samples, and a model with a patient term or a random patient intercept.

> [!success]- Solution
> The 9 complete pairs give a valid paired analysis but discard the 3 tumors without a partner. The unpaired test uses 21 samples but puts the large between-patient variance back into the noise, and ignores that 18 samples come in pairs. A model with a patient term (`~ patient + condition`) estimates the condition effect within patients; the three unpaired tumors contribute nothing to that contrast with a fixed patient term, but a [[Linear Mixed Model]] with a random patient intercept uses them too, through the between-patient information. With more than two conditions or time points per patient the same model applies, which is why mixed models are the general tool for paired and repeated designs.

## Mastery checklist

- [ ] 1 Recognized: I can say what a paired design is and give self-paired, split-unit and natural-pair examples.
- [ ] 2 Understood: I can explain what cancels in a within-pair difference, why the gain depends on $\rho$, and why before-after designs need a control group.
- [ ] 3 Practiced: I can estimate $\rho$ and the variance components from paired data and simulate the power of paired and unpaired designs.
- [ ] 4 Applied: I analyse a real paired dataset (tumor and normal, or stimulated and unstimulated cells) with a unit term in the model and record the pairing in the sample sheet.
- [ ] 5 Explained: I can teach when pairing hurts, why pairs cannot be created after the fact, and how mixed models handle incomplete pairs.

## References

[^lazic]: [[Experimental Design for Laboratory Biologists (Lazic)]], common designs and their analysis.
[^krzd]: [[Krzywinski 2014 - Designing Comparative Experiments]], *Nature Methods* 11:597-598: paired versus unpaired designs, the role of the correlation between paired measurements, and the loss of power when it is small.
[^krzb]: [[Krzywinski 2014 - Analysis of Variance and Blocking]], *Nature Methods* 11:699-700: the paired t-test as the everyday example of blocking.
[^wilcoxon]: [[Wilcoxon 1945 - Individual Comparisons by Ranking Methods]], *Biometrics Bulletin* 1(6):80-83: the signed-rank test for paired comparisons.
[^law]: [[Law 2020 - A Guide to Creating Design Matrices for Gene Expression Experiments]], design matrices with several explanatory variables and mixed effects.
