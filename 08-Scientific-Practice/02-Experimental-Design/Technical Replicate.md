---
aliases:
  - Technical Replication
  - Technical Repeat
  - Assay Replicate
  - Réplicat technique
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
  - "[[Biological Replicate]]"
  - "[[Measurement Error]]"
  - "[[Sampling Distribution]]"
related:
  - "[[Pseudoreplication]]"
  - "[[Quantitative Polymerase Chain Reaction]]"
  - "[[Poisson Distribution]]"
  - "[[Experimental Control]]"
  - "[[Sequencing Library Preparation]]"
  - "[[Correlation]]"
projects: []
sources:
  - "[[Experimental Design for Laboratory Biologists (Lazic)]]"
  - "[[Blainey 2014 - Points of Significance - Replication]]"
  - "[[Vaux 2012 - Replicates and Repeats - What Is the Difference and Is It Significant]]"
  - "[[Marioni 2008 - RNA-Seq - An Assessment of Technical Reproducibility and Comparison with Gene Expression Arrays]]"
  - "[[Jiang 2011 - Synthetic Spike-In Standards for RNA-Seq Experiments]]"
  - "[[Bland 1986 - Statistical Methods for Assessing Agreement Between Two Methods of Clinical Measurement]]"
---

# Technical Replicate

> [!abstract]
> A technical replicate measures the same biological sample again (the same RNA in three qPCR wells, the same library on two lanes): it tells you how noisy the assay is, but adds no new biological sample, so it does not increase $n$.

## Definition

A **technical replicate** is a repeated measurement of one biological sample, obtained by splitting the sample at some step of the protocol and processing the parts separately from that step on. Technical replicates measure the variability of the measurement process downstream of the split, not biological variability, and they are not independent experimental units: averaging them makes one sample's value more precise, while the sample size of a comparison remains the number of biological replicates.[^lazic][^blainey][^vaux]

## Why it matters

- **They are everywhere in the lab.** qPCR wells in triplicate, duplicate ELISA wells, a library sequenced on several lanes or flow cells ([[Quantitative Polymerase Chain Reaction]]).
- **Sequencing noise is close to Poisson.** The same RNA sequenced in seven lanes varied as a Poisson model predicts, with only about 0.5 % of genes deviating clearly; the authors concluded that for many purposes one lane per sample may suffice.[^marioni] Lanes of one library can be summed into one deeper library (Mathematical representation).
- **Counting them as $n$ is the classic error.** Statistics computed from replicates of one sample test how well the assay was performed, not the hypothesis ([[Pseudoreplication]]).[^vaux] Simulated below: with one library per condition, using its lanes as replicates declares most null genes significant.
- **They measure method agreement.** Comparing two measurements of the same samples, by two runs, two instruments or two pipelines, uses the mean and standard deviation of the paired differences, not their correlation.[^bland]

## Core (L2)

### Where the sample is split decides what is measured

```mermaid
flowchart LR
    S["One biological sample<br/>(one mouse liver)"] --> X["RNA extraction"]
    X --> L1["Library prep 1"]
    X --> L2["Library prep 2"]
    L1 --> R1["Lane 1"]
    L1 --> R2["Lane 2"]
    L2 --> R3["Lane 3"]
    L2 --> R4["Lane 4"]
```

| Split after | Technical replicates | Noise they capture |
|---|---|---|
| sequencing library | lanes or flow cells | sequencing and read sampling |
| RNA extraction | separate library preparations | library preparation + sequencing |
| tissue homogenate | separate extractions | extraction + everything after |
| nothing (new animal) | (a biological replicate) | biology + all technical steps |

A technical replicate is blind to every step **before** the split. Lane replicates said nothing about library preparation in the Poisson result above;[^marioni] spike-ins processed through library preparation showed more than Poisson noise.[^jiang]

### What they are good for

1. **Measuring assay precision.** The spread of replicates estimates the technical standard deviation $\sigma_T$, the repeatability of the assay ([[Measurement Error]]).
2. **Catching failures.** A well that disagrees with its duplicates flags a pipetting or loading error; with two replicates you see the disagreement, with three you can tell which one is off.
3. **Reducing technical noise** when it is large compared with biological variation, and measurements are cheap compared with biological units (Advanced).
4. **Checking agreement** between instruments, runs or pipelines on the same samples.[^bland]

### Why they do not increase $n$

The variance of a group mean from $b$ biological replicates measured $t$ times each is $\sigma_B^2/b + \sigma_T^2/(bt)$ ([[Sampling Distribution#Which replicates count: variance components]]). Technical replicates shrink only the second term. However many there are, the standard error never falls below $\sigma_B/\sqrt b$, and six animals measured once reach the floor that three animals never reach:

![[technical-replicate-se-floor.svg]]

Technical replication reveals technical variation; biological inference requires biological replication.[^blainey] Analyze technical replicates by **averaging** (or, for counts, summing) them within each sample, then compare samples.

## Advanced (L3)

**How many technical replicates?** Suppose a biological unit costs $c_B$ and each measurement $c_T$, so a group costs $C = b(c_B + t\,c_T)$. Minimizing $\mathrm{Var}(\bar y) = (\sigma_B^2 + \sigma_T^2/t)/b$ at fixed $C$ gives (Mathematical representation)

$$t^* = \sqrt{\frac{c_B\,\sigma_T^2}{c_T\,\sigma_B^2}}.$$

> [!tip] In plain words
> The best number of repeats grows with the price of a unit and with the noise of the assay. The square root slows it down: a unit four times more expensive justifies only twice as many measurements.

Technical replicates pay off when the assay is noisy ($\sigma_T \gg \sigma_B$) and units are expensive ($c_B \gg c_T$): an animal at 100 times the cost of a qPCR well, with $\sigma_T = \sigma_B$, gives $t^* = 10$. When biology dominates, $t^* \approx 1$. Near $t^*$ the variance is flat, so rounding $t$ matters little; adding units matters a lot (Worked example).

**Counts: collapse, do not replicate.** The sum of independent Poisson counts is Poisson with the summed mean, so the lanes of one library summed are statistically one library sequenced deeper. Count-based tools expect one column per biological sample; lane columns would enter the model as if they were samples, with a variance (Poisson) much smaller than the biological one ([[Overdispersion]]).

**Agreement is not correlation.** Two technical runs of the same samples can be highly correlated yet disagree systematically, because correlation ignores a constant bias and grows with the range of true values.[^bland] The mean of the paired differences estimates the bias between runs; their standard deviation, divided by $\sqrt 2$, estimates $\sigma_T$ (code below).

## Mathematical representation

Let $y_{ij} = \mu_i + \varepsilon_{ij}$ be measurement $j = 1, \dots, t$ of biological sample $i$, with true value $\mu_i$ and independent technical errors $\varepsilon_{ij}$ of variance $\sigma_T^2$.

- **Duplicates.** $d_i = y_{i1} - y_{i2} = \varepsilon_{i1} - \varepsilon_{i2}$ has mean 0 and variance $2\sigma_T^2$; $\mu_i$ cancels. Hence $\hat\sigma_T = s_d / \sqrt 2$, where $s_d$ is the standard deviation of the $d_i$. A nonzero mean of $d$ signals a systematic difference between runs.
- **Sample mean.** $\bar y_{i\cdot}$ has variance $\sigma_T^2 / t$ around $\mu_i$: technical replicates estimate one sample's $\mu_i$ more precisely, and nothing else.
- **Group mean** of $b$ samples whose $\mu_i$ vary with variance $\sigma_B^2$: $V(t) = \frac{1}{b}\left(\sigma_B^2 + \frac{\sigma_T^2}{t}\right) \ge \frac{\sigma_B^2}{b}$.
- **Optimal $t$.** With $b = C / (c_B + t c_T)$, $\;V \cdot C = \left(\sigma_B^2 + \frac{\sigma_T^2}{t}\right)(c_B + t c_T) = \sigma_B^2 c_B + \sigma_T^2 c_T + \sigma_B^2 c_T\, t + \frac{\sigma_T^2 c_B}{t}$. Setting the derivative in $t$ to zero, $\sigma_B^2 c_T - \sigma_T^2 c_B / t^2 = 0$, gives $t^* = \sqrt{c_B \sigma_T^2 / (c_T \sigma_B^2)}$.
- **Lanes.** If $K_{ij} \sim \mathrm{Poisson}(\lambda_i)$ independently for lanes $j = 1, \dots, t$, then $\sum_j K_{ij} \sim \mathrm{Poisson}(t\lambda_i)$ ([[Poisson Distribution]]): summing lanes is exactly deeper sequencing of sample $i$.

## Computational representation

Technical SD from duplicates, and the cost-optimal number of technical replicates, by hand (invented data and costs):

```python
import math
import statistics

# Invented duplicate qPCR measurements (Cq) of 6 cDNA samples
dup = [(24.1, 24.3), (22.8, 22.7), (25.5, 25.2), (23.9, 24.0), (26.2, 26.4), (24.7, 24.6)]
d = [a - b for a, b in dup]
sd_tech = statistics.stdev(d) / math.sqrt(2)
print(f"mean difference {statistics.mean(d):+.3f} (bias between runs), technical SD {sd_tech:.3f} cycles")


def optimal_technical_replicates(sd_bio, sd_tech, cost_unit, cost_measurement):
    """t minimizing Var(mean) at fixed budget: sqrt(c_B sigma_T^2 / (c_T sigma_B^2))."""
    return math.sqrt(cost_unit * sd_tech**2 / (cost_measurement * sd_bio**2))


sd_b, sd_t, c_b, c_t, budget = 0.5, 0.2, 200, 2, 2_000   # invented costs per group
print("t* =", round(optimal_technical_replicates(sd_b, sd_t, c_b, c_t), 2))
for t in (1, 2, 4, 8, 16):
    b = budget / (c_b + t * c_t)                          # affordable biological units
    print(f"t = {t:2d}: b = {b:5.2f}, SE = {math.sqrt(sd_b**2 / b + sd_t**2 / (b * t)):.4f}")
```

```text
mean difference +0.000 (bias between runs), technical SD 0.141 cycles
t* = 4.0
t =  1: b =  9.90, SE = 0.1711
t =  2: b =  9.80, SE = 0.1660
t =  4: b =  9.62, SE = 0.1644
t =  8: b =  9.26, SE = 0.1660
t = 16: b =  8.62, SE = 0.1711
```

Lane replicates versus biological replicates for invented counts (NumPy), on genes with a mean count near 100:

```python
import numpy as np

rng = np.random.default_rng(11)
true_means = rng.lognormal(4, 1.5, size=5_000)            # invented expression of 5,000 genes
band = (true_means > 50) & (true_means < 150)             # genes with a mean count near 100
lanes = rng.poisson(true_means, size=(4, 5_000))          # one library sequenced on 4 lanes
print("lane replicates, mean variance/mean:",
      round(float(np.mean(lanes.var(axis=0, ddof=1)[band] / lanes.mean(axis=0)[band])), 2))

phi = 0.1                                                 # biological replicates: NB, dispersion 0.1
bio = rng.poisson(rng.gamma(1 / phi, true_means * phi, size=(4, 5_000)))
print("biological replicates, mean variance/mean:",
      round(float(np.mean(bio.var(axis=0, ddof=1)[band] / bio.mean(axis=0)[band])), 1))
```

```text
lane replicates, mean variance/mean: 1.03
biological replicates, mean variance/mean: 9.3
```

Lanes vary like Poisson sampling (variance ≈ mean); biological replicates with a modest dispersion of 0.1 vary about nine times more at this expression level ($1 + \phi\mu$). A test that uses lane variance as its yardstick judges differences between samples against the wrong, much smaller, variance.

## Worked example

> [!example] Planning a qPCR study (invented numbers)
> Biological SD between mice $\sigma_B = 0.5$ cycles, technical SD between wells $\sigma_T = 0.2$ cycles (estimated from duplicates as above). A mouse costs 200 units, a well 2 units; the budget is 2,000 units per group.
> 1. **Optimum.** $t^* = \sqrt{200 \times 0.04 / (2 \times 0.25)} = \sqrt{16} = 4$ wells per mouse.
> 2. **Affordable mice.** $b = 2{,}000 / (200 + 4 \times 2) = 9.6$, so 9 or 10 mice.
> 3. **Gain.** SE 0.1644 at $t = 4$ against 0.1711 at $t = 1$: 4 % better. The curve is flat near the optimum.
> 4. **What matters.** Going from 3 to 9 mice at $t = 4$ divides the SE by about $\sqrt 3$. The choice of $b$ dominates the choice of $t$.
> 5. **Analysis.** Average the 4 wells per mouse, then compare mouse means: $n$ = number of mice.

## Common misconceptions

> [!warning] "Triplicate wells give n = 3"
> Three wells of one cDNA are one sample measured three times. Error bars and p-values computed from them describe pipetting precision, not the biological effect.[^vaux]

> [!warning] "Technical replicates are a waste"
> They estimate assay precision, catch failed measurements, and lower the technical term when the assay is noisy and units are expensive ($t^* > 1$). What they cannot do is replace biological replicates.

> [!warning] "Lane replicates capture all technical noise"
> They capture only what happens after the library is made. Extraction and library preparation contribute noise that lanes never see; spike-ins carried through library preparation varied more than Poisson.[^jiang][^marioni]

> [!warning] "High correlation between two runs means they agree"
> Correlation measures a linear relationship, not agreement: it ignores a constant shift and rises with the range of the samples. Look at the mean and SD of the differences.[^bland]

## Exercises

> [!question] Exercise 1 (L2)
> Which noise do these replicates measure? (a) One cDNA in three qPCR wells. (b) One tissue homogenate split into two RNA extractions, each made into a library. (c) One library split across two lanes. (d) Two mice.

> [!success]- Solution
> (a) Pipetting and amplification noise of the qPCR step only. (b) Extraction, library preparation and sequencing noise. (c) Sequencing and read sampling, close to Poisson.[^marioni] (d) Biological variation plus all technical steps: these are biological replicates.

> [!question] Exercise 2 (L2)
> Duplicate measurements of five samples differ by 0.2, −0.1, 0.3, 0.0 and −0.2. Estimate the technical SD and say whether the runs disagree systematically.

> [!success]- Solution
> The differences have mean 0.04 and SD $s_d = 0.207$, so $\hat\sigma_T = 0.207/\sqrt 2 = 0.147$. A mean difference of 0.04, much smaller than $s_d/\sqrt 5 = 0.093$, gives no sign of a systematic shift between runs.

> [!question] Exercise 3 (L2)
> $\sigma_B = 0.8$, $\sigma_T = 0.4$, $b = 3$. Compute the SE of the group mean for $t = 1$, the floor as $t \to \infty$, the $t$ needed to reach SE 0.47, and the SE with $b = 4$, $t = 1$.

> [!success]- Solution
> $t = 1$: $\sqrt{0.64/3 + 0.16/3} = 0.516$. Floor: $0.8/\sqrt 3 = 0.462$. SE 0.47 needs $0.16/(3t) \le 0.47^2 - 0.64/3 = 0.0076$, so $t \ge 7.05$: 8 wells per sample (SE 0.469). One more animal measured once gives $\sqrt{0.8/4} = 0.447$, better than 24 wells on 3 animals.

> [!question] Exercise 4 (L3)
> Derive $t^*$ by minimizing $V \cdot C$, then compute it for an animal costing 100 times a measurement with (a) $\sigma_T = \sigma_B$, (b) $\sigma_T = \sigma_B / 5$.

> [!success]- Solution
> See the Mathematical representation: $V \cdot C$ is a constant plus $\sigma_B^2 c_T t + \sigma_T^2 c_B / t$, minimized at $t^* = \sqrt{c_B \sigma_T^2 / (c_T \sigma_B^2)}$. (a) $\sqrt{100} = 10$. (b) $\sqrt{100/25} = 2$. Precise assays need few technical replicates even when animals are expensive.

> [!question] Exercise 5 (L3, Python)
> Two samples, one per condition, with no true difference between conditions but biological variation between the samples (dispersion 0.1). Each library is sequenced on 4 lanes. Test every gene with a t-test on the lanes, as if they were replicates. What fraction of genes is called at $p < 0.05$, and why?

> [!success]- Solution
> ```python
> from scipy import stats
>
> # One library per condition, 4 lanes each; the two samples differ only biologically (no true effect)
> sample_a = rng.gamma(1 / phi, true_means * phi)           # true level in sample A
> sample_b = rng.gamma(1 / phi, true_means * phi)           # true level in sample B
> lanes_a = rng.poisson(sample_a, size=(4, 5_000))[:, band]
> lanes_b = rng.poisson(sample_b, size=(4, 5_000))[:, band]
> p = stats.ttest_ind(np.log2(lanes_a + 1), np.log2(lanes_b + 1), axis=0).pvalue
> print(f"{band.sum()} null genes, called at p < 0.05 with lanes as n: {np.mean(p < 0.05):.2f}")
> ```
> Output: `1399 null genes, called at p < 0.05 with lanes as n: 0.71`. The lanes measure each sample's true level very precisely, so the test detects that sample A differs from sample B, which is true, and attributes it to the condition, which is not. With $n = 1$ per condition, biological and condition differences cannot be separated: no test is possible ([[Pseudoreplication]]).

## Mastery checklist

- [ ] 1 Recognized: I can identify technical replicates in a protocol and say where the sample was split.
- [ ] 2 Understood: I can explain what noise they capture and why they do not increase $n$.
- [ ] 3 Practiced: I can estimate $\sigma_T$ from duplicates, compute the SE floor and the cost-optimal $t^*$.
- [ ] 4 Applied: I collapsed technical replicates (averaged wells, summed lanes) in a real dataset before a sample-level analysis, and reported assay precision separately.
- [ ] 5 Explained: I can explain why lane replicates look Poisson, what they miss, and why agreement between runs is not measured by correlation.

## References

[^lazic]: [[Experimental Design for Laboratory Biologists (Lazic)]], material on experimental units, replication and pseudoreplication.
[^blainey]: [[Blainey 2014 - Points of Significance - Replication]], Blainey P, Krzywinski M, Altman N, *Nature Methods* 11(9):879-880.
[^vaux]: [[Vaux 2012 - Replicates and Repeats - What Is the Difference and Is It Significant]], Vaux DL, Fidler F, Cumming G, *EMBO Reports* 13(4):291-296.
[^marioni]: [[Marioni 2008 - RNA-Seq - An Assessment of Technical Reproducibility and Comparison with Gene Expression Arrays]], Marioni JC et al., *Genome Research* 18(9):1509-1517.
[^jiang]: [[Jiang 2011 - Synthetic Spike-In Standards for RNA-Seq Experiments]], Jiang L et al., *Genome Research* 21(9):1543-1551.
[^bland]: [[Bland 1986 - Statistical Methods for Assessing Agreement Between Two Methods of Clinical Measurement]], Bland JM, Altman DG, *The Lancet* 1(8476):307-310.
