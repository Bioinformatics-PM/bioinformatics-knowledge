---
aliases:
  - Biological Replication
  - Independent Replicate
  - Biological Repeat
  - Réplicat biologique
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
  - "[[Sampling Distribution]]"
  - "[[Variance]]"
  - "[[Measurement Error]]"
related:
  - "[[Technical Replicate]]"
  - "[[Pseudoreplication]]"
  - "[[Statistical Power]]"
  - "[[Negative Binomial Distribution]]"
  - "[[Overdispersion]]"
  - "[[Dispersion Estimation]]"
  - "[[Sequencing Experiment Design]]"
  - "[[Analysis of Variance]]"
projects:
  - "[[07-evolution-simulator]]"
sources:
  - "[[Experimental Design for Laboratory Biologists (Lazic)]]"
  - "[[Lazic 2018 - What Exactly Is N in Cell Culture and Animal Experiments]]"
  - "[[Blainey 2014 - Points of Significance - Replication]]"
  - "[[Vaux 2012 - Replicates and Repeats - What Is the Difference and Is It Significant]]"
  - "[[Schurch 2016 - How Many Biological Replicates Are Needed in an RNA-Seq Experiment]]"
  - "[[Robinson 2010 - edgeR - A Bioconductor Package for Differential Expression Analysis of Digital Gene Expression Data]]"
  - "[[Marioni 2008 - RNA-Seq - An Assessment of Technical Reproducibility and Comparison with Gene Expression Arrays]]"
---

# Biological Replicate

> [!abstract]
> Biological replicates are independent biological samples (different animals, patients, independently grown cultures) given the same condition: their spread measures the natural variability that a conclusion has to hold across, and their number is the $n$ of the experiment.

## Definition

A **biological replicate** is an independent biological unit (an organism, a patient, an independently grown culture) that receives the same condition as the others and is measured in the same way. Biological replicates capture biological variability, the variation the conclusion should generalize over, whereas repeated measurements of one sample ([[Technical Replicate|technical replicates]]) capture only measurement noise.[^lazic][^blainey] For a treatment comparison, the number of independent biological replicates per group, each an [[Experimental Unit]], is the sample size $n$.[^vaux][^lazic2018]

## Why it matters

- **Power comes from biological replicates.** In an RNA-seq experiment with 48 biological replicates per condition, subsets of three replicates recovered only 20 to 40 % of the differentially expressed genes with most tools; the authors recommend at least six replicates, and at least twelve to find genes at all fold changes ([[Statistical Power]]).[^schurch]
- **Count models need them.** edgeR models replicated counts as overdispersed Poisson, the overdispersion accounting for biological variability, and needs at least one condition to be replicated to estimate it.[^robinson] Without biological replicates there is no estimate of the variance against which differences are judged ([[Dispersion Estimation]]).
- **They define the scope.** Cells from one donor, wells from one culture or reads from one library say something about that donor, culture or library. Only replicates that differ the way the population differs support a claim about the population.[^lazic2018]
- **Simulations replicate too.** In [[07-evolution-simulator]], independent runs with different random seeds are the biological replicates of an in silico experiment.

## Core (L2)

### What makes replicates biological

The question is: **in what are they independent?** A replicate reaches as far as its independence.

| Replicates (invented study) | Independent in | Conclusion reaches |
|---|---|---|
| Patients recruited from a clinic population | genotype, environment, history | patients like those recruited |
| Mice of one inbred strain, one facility | development, microenvironment (not genotype) | that strain in that facility |
| Cultures of a cell line started on different days from different passages | culture history, reagents, day | that cell line in that lab |
| Wells of one culture, treated on one day | almost nothing | that culture: these are technical replicates |
| Single cells of one donor | cell state | that donor |

For cell lines, independent replication means repeating the whole experiment (fresh culture, another day); wells of one run are not independent replicates of the cell line.[^lazic2018][^vaux]

### Biological variance is the signal's yardstick

A measurement on biological replicate $i$ deviates from the group mean by a biological part (how this animal differs) and a technical part (how this measurement of it differs). Technical replication reveals technical variation; biological inference requires biological replication.[^blainey] The variance of a group mean computed from $b$ biological replicates measured $t$ times each is $\sigma_B^2/b + \sigma_T^2/(bt)$ ([[Sampling Distribution#Which replicates count: variance components]]): the first term, usually the larger, falls only with $b$.

### Estimating the two components

In a balanced nested design ($b$ replicates, $t$ measurements each), a one-way [[Analysis of Variance]] separates the components: the mean square within replicates estimates $\sigma_T^2$, and the mean square between replicates estimates $\sigma_T^2 + t\,\sigma_B^2$ (Mathematical representation). Their ratio gives the **intraclass correlation** $\rho = \sigma_B^2 / (\sigma_B^2 + \sigma_T^2)$, the share of variance that is biological. When $\rho$ is high, the $bt$ measurements are worth little more than $b$ (code below).

### Counts: a biological floor under Poisson noise

For RNA-seq, lane replicates of one library follow a Poisson distribution closely, with only about 0.5 % of genes deviating clearly:[^marioni] variance equals the mean. Biological replicates vary more, which count models express as a negative binomial with variance $\mu + \phi\mu^2$ ([[Negative Binomial Distribution]], [[Overdispersion]]).[^robinson] Dividing by $\mu^2$,

$$\mathrm{CV}^2 = \frac{1}{\mu} + \phi :$$

the Poisson term shrinks as sequencing depth raises $\mu$, the biological term $\phi$ does not. Beyond moderate depth, only more biological replicates improve precision ([[Sequencing Experiment Design]]).

> [!tip] In plain words
> Relative variation has two parts. The counting part shrinks with depth: 0.01 at 100 reads, 0.001 at 1,000. The biological part stays: with $\phi = 0.04$, the CV never falls below 20 %, however deep the sequencing.

## Advanced (L3)

**A fixed budget belongs to biological replicates.** With $N = bt$ measurements, $\mathrm{Var}(\bar y) = \sigma_B^2/b + \sigma_T^2/N$: the technical term depends only on the total, the biological term only on $b$. Spending the budget on new biological units always lowers the standard error, unless a new unit costs much more than a new measurement ([[Technical Replicate#Advanced (L3)]] works out the optimum).

![[replicate-budget-allocation.svg]]

**Several levels.** Real designs nest more than two levels: animals, cells within animals, repeated measurements of a cell. Blainey and colleagues simulate exactly this design for single-cell expression in mouse liver.[^blainey] The variance of the grand mean is $\sigma_A^2/n_A + \sigma_C^2/(n_A n_C) + \sigma_M^2/(n_A n_C n_M)$, so the top level dominates (Exercise 5).

**Few replicates, many genes.** With three replicates per group, a per-gene variance rests on four degrees of freedom and is very noisy. edgeR moderates the overdispersion of each transcript toward a common value by empirical Bayes, which makes it estimable with minimal replication;[^robinson] the borrowing of information across genes is the subject of [[Dispersion Estimation]].

**Precision versus scope.** Homogeneous replicates (one inbred strain, one passage, one diet) lower $\sigma_B$ and raise power, but restrict the population the result applies to. Heterogeneous replicates (several strains, both sexes, several labs) cost power but test whether the effect survives the variation it will meet. Which to choose is part of the question, not of the statistics.

## Mathematical representation

Measurement $j$ of biological replicate $i$ ($i = 1, \dots, b$; $j = 1, \dots, t$):

$$y_{ij} = \mu + B_i + \varepsilon_{ij}, \qquad B_i \sim \mathcal N(0, \sigma_B^2), \quad \varepsilon_{ij} \sim \mathcal N(0, \sigma_T^2),$$

all independent, with $\bar y_{i\cdot}$ the mean of replicate $i$ and $\bar y_{\cdot\cdot}$ the grand mean.

> [!tip] In plain words
> Each measurement is the overall mean, plus a shift shared by all the measurements of the same biological replicate, plus a technical error of its own. $\mathcal N$ means "drawn from a bell curve", here centered on zero.

- Mean squares: $\mathrm{MS_B} = \frac{t}{b - 1}\sum_i (\bar y_{i\cdot} - \bar y_{\cdot\cdot})^2$ and $\mathrm{MS_W} = \frac{1}{b(t - 1)}\sum_{i,j} (y_{ij} - \bar y_{i\cdot})^2$, with $E[\mathrm{MS_W}] = \sigma_T^2$ and $E[\mathrm{MS_B}] = \sigma_T^2 + t\sigma_B^2$.
- Method-of-moments estimates: $\hat\sigma_T^2 = \mathrm{MS_W}$, $\hat\sigma_B^2 = \max\!\left(\frac{\mathrm{MS_B} - \mathrm{MS_W}}{t}, 0\right)$.
- Intraclass correlation: $\rho = \frac{\sigma_B^2}{\sigma_B^2 + \sigma_T^2}$, the correlation of two measurements of the same replicate.
- **Effective sample size.** With $\sigma^2 = \sigma_B^2 + \sigma_T^2$,
$$\mathrm{Var}(\bar y_{\cdot\cdot}) = \frac{\sigma_B^2}{b} + \frac{\sigma_T^2}{bt} = \frac{\sigma^2}{bt}\,[1 + (t - 1)\rho],$$
so $bt$ correlated measurements are worth $n_{\text{eff}} = \frac{bt}{1 + (t - 1)\rho}$ independent ones, which tends to $b/\rho$ as $t \to \infty$ and to $b$ when $\rho \to 1$.
  > [!tip] In plain words
  > More measurements per replicate ($t$) shrink only the technical part; more biological replicates ($b$) shrink both. With 3 replicates, even endless measuring leaves a third of the biological variance.

## Computational representation

Variance components of invented qPCR data, by hand with the standard library:

```python
import statistics

# Invented data: log2 expression of one gene, 4 mice (biological replicates) x 3 qPCR wells each
data = {"mouse1": [5.1, 5.3, 5.2], "mouse2": [6.0, 5.8, 6.1],
        "mouse3": [5.5, 5.6, 5.4], "mouse4": [6.4, 6.6, 6.3]}


def variance_components(groups):
    """One-way ANOVA (method of moments) estimates for a balanced nested design."""
    b, t = len(groups), len(next(iter(groups.values())))
    means = [statistics.mean(v) for v in groups.values()]
    grand = statistics.mean(means)
    ms_between = t * sum((m - grand) ** 2 for m in means) / (b - 1)
    ms_within = sum((x - m) ** 2 for v, m in zip(groups.values(), means) for x in v) / (b * (t - 1))
    var_tech = ms_within
    var_bio = max((ms_between - ms_within) / t, 0.0)
    return var_bio, var_tech


vb, vt = variance_components(data)
icc = vb / (vb + vt)
b, t = 4, 3
print(f"biological variance {vb:.4f}, technical variance {vt:.4f}, ICC {icc:.3f}")
print(f"12 measurements are worth n_eff = {b * t / (1 + (t - 1) * icc):.2f} independent ones")
```

```text
biological variance 0.2866, technical variance 0.0167, ICC 0.945
12 measurements are worth n_eff = 4.15 independent ones
```

A NumPy simulation then checks the standard error of a group mean for every split of 24 measurements ($\sigma_B = \sigma_T = 1$), and the count-level decomposition with a gamma-Poisson (negative binomial) model of dispersion $\phi = 0.1$:

```python
import numpy as np

rng = np.random.default_rng(3)
sd_bio, sd_tech, budget, R = 1.0, 1.0, 24, 50_000
print(" b   t   simulated SE   theory SE   n_eff")
for b in (2, 3, 4, 6, 8, 12, 24):
    t = budget // b
    y = rng.normal(0, sd_bio, (R, b, 1)) + rng.normal(0, sd_tech, (R, b, t))
    grand_means = y.mean(axis=(1, 2))
    theory = np.sqrt(sd_bio**2 / b + sd_tech**2 / (b * t))
    icc = sd_bio**2 / (sd_bio**2 + sd_tech**2)
    print(f"{b:2d}  {t:2d}   {grand_means.std():.3f}          {theory:.3f}       {b * t / (1 + (t - 1) * icc):.1f}")

# Counts: negative binomial with biological dispersion phi = 0.1 (Poisson technical part on top)
phi = 0.1
for mu in (5, 50, 500, 5000):
    lam = rng.gamma(shape=1 / phi, scale=mu * phi, size=200_000)   # biological variation of the true level
    k = rng.poisson(lam)                                            # Poisson sampling of reads
    print(f"mean {mu:5d}: CV^2 simulated {k.var() / k.mean()**2:.3f}, theory 1/mu + phi = {1 / mu + phi:.3f}")
```

```text
 b   t   simulated SE   theory SE   n_eff
 2  12   0.734          0.736       3.7
 3   8   0.611          0.612       5.3
 4   6   0.540          0.540       6.9
 6   4   0.456          0.456       9.6
 8   3   0.407          0.408       12.0
12   2   0.353          0.354       16.0
24   1   0.288          0.289       24.0
mean     5: CV^2 simulated 0.299, theory 1/mu + phi = 0.300
mean    50: CV^2 simulated 0.120, theory 1/mu + phi = 0.120
mean   500: CV^2 simulated 0.102, theory 1/mu + phi = 0.102
mean  5000: CV^2 simulated 0.100, theory 1/mu + phi = 0.100
```

The same 24 measurements give an SE of 0.736 as 2 animals and 0.289 as 24. In counts, a hundredfold more depth (50 to 5,000 reads) moves $\mathrm{CV}^2$ only from 0.120 to 0.100: the biological floor.

## Worked example

> [!example] How much do the triplicate wells add?
> The invented data above: 4 mice, 3 qPCR wells each.
> 1. **Means.** Mice: 5.200, 5.967, 5.500, 6.433; grand mean 5.775.
> 2. **Between.** $\sum_i (\bar y_{i\cdot} - \bar y_{\cdot\cdot})^2 = 0.3306 + 0.0367 + 0.0756 + 0.4334 = 0.8764$, so $\mathrm{MS_B} = 3 \times 0.8764 / 3 = 0.8764$.
> 3. **Within.** Squared deviations sum to $0.0200 + 0.0467 + 0.0200 + 0.0467 = 0.1333$ over $4 \times 2 = 8$ degrees of freedom: $\mathrm{MS_W} = 0.0167$.
> 4. **Components.** $\hat\sigma_T^2 = 0.0167$; $\hat\sigma_B^2 = (0.8764 - 0.0167)/3 = 0.2866$; $\rho = 0.945$.
> 5. **Reading.** 94.5 % of the variance is between mice. The twelve wells are worth $n_{\text{eff}} = 12/(1 + 2 \times 0.945) = 4.15$ measurements: barely more than the 4 mice. The wells check pipetting; they do not add mice. The test of any treatment uses $n = 4$ mouse means per group.

## Common misconceptions

> [!warning] "Replicate wells of my culture are biological replicates because they contain living cells"
> Biological refers to independence, not to being alive. Wells of one culture share its history, passage and day; they replicate the measurement of one culture. Independent replicates of a cell line come from independently repeated experiments.[^lazic2018][^vaux]

> [!warning] "Low variance between replicates means a good experiment"
> Replicates that vary little may be too similar to represent the population (one inbred strain, one day), or may not be independent at all. Precision without scope makes a strong claim about a narrow population.

> [!warning] "Deeper sequencing can replace biological replicates"
> Depth shrinks only the Poisson part $1/\mu$ of $\mathrm{CV}^2$; the biological dispersion $\phi$ remains whatever the depth, and only more replicates average it down.[^marioni][^robinson][^schurch]

> [!warning] "Three replicates is the standard, so it is enough"
> Three replicates per group leaves most differentially expressed genes undetected in a typical RNA-seq experiment; recommendations based on measured power are at least six.[^schurch]

## Exercises

> [!question] Exercise 1 (L2)
> Biological or technical replicate, and of what? (a) Three mice of the same litter. (b) One RNA extract split into three libraries. (c) Three cultures of a cell line thawed from different vials and grown in different weeks. (d) 500 cells of one tumor in a single-cell experiment. (e) The same library sequenced on two flow cells.

> [!success]- Solution
> (a) Biological replicates, but correlated through the litter: they reach "this litter" better than "the strain"; use several litters. (b) Technical (library preparation). (c) Biological replicates of the cell line in this lab. (d) Biological variation among cells, but a single replicate of the tumor or patient. (e) Technical (sequencing run).

> [!question] Exercise 2 (L2)
> A nested design with $b = 5$ replicates and $t = 2$ measurements each gives $\mathrm{MS_B} = 2.6$ and $\mathrm{MS_W} = 0.2$. Estimate both variance components and the intraclass correlation.

> [!success]- Solution
> $\hat\sigma_T^2 = 0.2$; $\hat\sigma_B^2 = (2.6 - 0.2)/2 = 1.2$; $\rho = 1.2/1.4 = 0.857$. Biological variation dominates: more measurements per replicate would hardly help.

> [!question] Exercise 3 (L2)
> Four mice, three measurements each. What is the effective sample size if $\rho = 0.5$? If $\rho = 0.9$? What is the largest value it can reach with $t \to \infty$ for each?

> [!success]- Solution
> $12/(1 + 2 \times 0.5) = 6.0$; $12/(1 + 2 \times 0.9) = 4.29$. As $t \to \infty$, $n_{\text{eff}} \to b/\rho$: 8 and 4.44. The ceiling is set by the number of mice.

> [!question] Exercise 4 (L3)
> A gene has mean count $\mu = 10$ and dispersion $\phi = 0.1$, with $b = 3$ replicates per group. Compare $\mathrm{CV}^2/b$ of the group mean (a) as is, (b) with twice the depth, (c) with twice the replicates.

> [!success]- Solution
> $\mathrm{CV}^2 = 1/\mu + \phi$. (a) $(0.1 + 0.1)/3 = 0.0667$. (b) $(0.05 + 0.1)/3 = 0.0500$. (c) $(0.1 + 0.1)/6 = 0.0333$. Doubling replicates halves the variance; doubling depth removes only part of the Poisson half. For a highly expressed gene ($\mu = 1{,}000$) depth would change almost nothing.

> [!question] Exercise 5 (L3, Python)
> Simulate Blainey's three-level design (animals, cells, measurements) with $\sigma_A = \sigma_C = 1$, $\sigma_M = 0.5$ and 48 measurements per group, for several allocations. Which allocation is best, and when would you not choose it?

> [!success]- Solution
> ```python
> # Three levels: animals (sd 1), cells within animals (sd 1), measurements within cells (sd 0.5)
> sd_a, sd_c, sd_m = 1.0, 1.0, 0.5
> print("animals cells meas  simulated SE  theory SE")
> for n_a, n_c, n_m in [(2, 24, 1), (4, 4, 3), (4, 12, 1), (8, 6, 1), (16, 3, 1), (48, 1, 1)]:
>     y = (rng.normal(0, sd_a, (20_000, n_a, 1, 1)) + rng.normal(0, sd_c, (20_000, n_a, n_c, 1))
>          + rng.normal(0, sd_m, (20_000, n_a, n_c, n_m)))
>     theory = np.sqrt(sd_a**2 / n_a + sd_c**2 / (n_a * n_c) + sd_m**2 / (n_a * n_c * n_m))
>     print(f"{n_a:6d} {n_c:5d} {n_m:4d}   {y.mean(axis=(1, 2, 3)).std():.3f}         {theory:.3f}")
> ```
> Output:
> ```text
> animals cells meas  simulated SE  theory SE
>      2    24    1   0.730         0.725
>      4     4    3   0.560         0.564
>      4    12    1   0.528         0.525
>      8     6    1   0.389         0.389
>     16     3    1   0.299         0.298
>     48     1    1   0.217         0.217
> ```
> 48 animals with one cell each is best, because every level's variance is divided by the number of units at that level and above. It is not chosen when animals are much more expensive than cells (then balance cost and variance, as in [[Technical Replicate#Advanced (L3)]]), or when the question is about variation among cells within an animal, which needs several cells per animal.

## Mastery checklist

- [ ] 1 Recognized: I can tell a biological replicate from a technical one in a methods section.
- [ ] 2 Understood: I can say what each kind of replicate is independent in and how far a conclusion reaches.
- [ ] 3 Practiced: I can estimate variance components and the effective sample size from a nested design, and decompose $\mathrm{CV}^2$ of counts.
- [ ] 4 Applied: I chose the number of biological replicates of a real or simulated study ([[07-evolution-simulator]] seeds) from a variance estimate, not from habit.
- [ ] 5 Explained: I can explain why depth cannot replace replicates, how count models estimate dispersion from few replicates, and the trade-off between precision and scope.

## References

[^lazic]: [[Experimental Design for Laboratory Biologists (Lazic)]], material on experimental units, replication and pseudoreplication.
[^lazic2018]: [[Lazic 2018 - What Exactly Is N in Cell Culture and Animal Experiments]], Lazic SE et al., *PLoS Biology* 16(4):e2005282 (replication in vitro, ex vivo and in vivo).
[^blainey]: [[Blainey 2014 - Points of Significance - Replication]], Blainey P, Krzywinski M, Altman N, *Nature Methods* 11(9):879-880.
[^vaux]: [[Vaux 2012 - Replicates and Repeats - What Is the Difference and Is It Significant]], Vaux DL, Fidler F, Cumming G, *EMBO Reports* 13(4):291-296.
[^schurch]: [[Schurch 2016 - How Many Biological Replicates Are Needed in an RNA-Seq Experiment]], Schurch NJ et al., *RNA* 22(6):839-851.
[^robinson]: [[Robinson 2010 - edgeR - A Bioconductor Package for Differential Expression Analysis of Digital Gene Expression Data]], Robinson MD, McCarthy DJ, Smyth GK, *Bioinformatics* 26(1):139-140.
[^marioni]: [[Marioni 2008 - RNA-Seq - An Assessment of Technical Reproducibility and Comparison with Gene Expression Arrays]], Marioni JC et al., *Genome Research* 18(9):1509-1517.
