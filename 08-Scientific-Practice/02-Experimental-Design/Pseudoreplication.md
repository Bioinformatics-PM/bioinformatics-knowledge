---
aliases:
  - Pseudoreplicate
  - Pseudo-replication
  - Pseudoréplication
tags:
  - type/concept
  - domain/scientific-practice
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Experimental Unit]]"
  - "[[Biological Replicate]]"
  - "[[Technical Replicate]]"
  - "[[Hypothesis Testing]]"
  - "[[Student's t-Test]]"
  - "[[Variance]]"
related:
  - "[[Statistical Model]]"
  - "[[Linear Mixed Model]]"
  - "[[Analysis of Variance]]"
  - "[[Pseudobulk Differential Expression]]"
  - "[[Single-Cell RNA Sequencing]]"
  - "[[Paired Design]]"
  - "[[Randomization]]"
  - "[[Random Number Generation]]"
projects:
  - "[[07-evolution-simulator]]"
sources:
  - "[[Hurlbert 1984 - Pseudoreplication and the Design of Ecological Field Experiments]]"
  - "[[Experimental Design for Laboratory Biologists (Lazic)]]"
  - "[[Squair 2021 - Confronting False Discoveries in Single-Cell Differential Expression]]"
---

# Pseudoreplication

> [!abstract]
> Pseudoreplication is counting measurements as if they were independent replicates when they come from fewer independently treated units: the test believes it has 300 values when it really has 6 animals, so its p-values are far too small.

## Definition

**Pseudoreplication** is the use of inferential statistics to test for treatment effects with data from experiments where either the treatments are not replicated (although samples may be) or the replicates are not statistically independent. Hurlbert named it in 1984.[^hurlbert] In practice, the $n$ that enters the test is the number of measurements (cells, sections, wells, time points, reads) while the number of independent [[Experimental Unit|experimental units]] that received the treatment is smaller.[^lazic]

## Why it matters

- **Single-cell comparisons.** Cells from one donor share that donor's genotype, history and processing. Differential expression methods that treat each cell as a replicate can report hundreds of differentially expressed genes when there is no biological difference; pseudobulk methods, which account for variation between biological replicates, avoid these false discoveries.[^squair]
- **Everyday lab data.** Technical replicates of one culture, several images of one slide, several sections of one liver, repeated measurements of one mouse: all multiply the rows of a table without multiplying the independent units ([[Biological Replicate]], [[Technical Replicate]]).[^lazic]
- **It is common.** In Hurlbert's survey of 176 experimental studies, 27 % pseudoreplicated, and 48 % of those that applied inferential statistics.[^hurlbert]
- **Simulations too.** Ten runs of [[07-evolution-simulator]] that share one seed, or stream, are one run repeated, not ten replicates ([[Random Number Generation]]).

## Core (L2)

### Where the n comes from

Data are nested: the treatment is applied to some units, and each unit is then measured many times. Only the level at which the treatment was independently assigned counts as replication.[^lazic]

```mermaid
flowchart TD
    T["Treatment vs control<br/>(assigned at random)"] --> A["Animals = experimental units<br/>n = 3 per group: the true n"]
    A --> S["Tissue sections<br/>(subsamples of one animal)"]
    S --> C["Cells<br/>(hundreds per animal)"]
    C --> R["Reads or pixels<br/>(thousands per cell)"]
```

A t-test that uses the cells as observations asks "do these 300 cells differ from those 300?", a question about these six animals. The biological question, "does the treatment change animals?", can only be answered by comparing animals.

### Three classic forms

Hurlbert described three common forms: simple, temporal and sacrificial pseudoreplication.[^hurlbert]

| Form | What happens | Lab or omics example |
|---|---|---|
| Simple | one experimental unit per treatment, many samples from it | one incubator at 30 °C and one at 37 °C, 10 flasks in each: the incubator is the unit, $n = 1$ |
| Temporal | successive measurements of the same units treated as independent replicates | tumour volume of 6 mice on 10 days analysed as 60 independent values |
| Sacrificial | the treatment is replicated, but replicates are pooled or their subsamples are analysed as independent | 4 mice per diet, 5 liver sections each, compared as 20 versus 20 sections |

### Why the p-value collapses

Measurements from one unit share that unit's deviation from the population. If animal 2 happens to have long neurites, all its 100 neurons do. Averaging more cells removes measurement noise, but never removes the animal's own deviation, so the uncertainty of a group mean is dominated by the number of animals. A test that counts cells uses a standard error that is too small, and the error grows with the number of cells per unit (Mathematical representation).

![[pseudoreplication-false-positive-rate.svg]]

With an intraclass correlation of only 0.2 and 50 cells per animal, a cell-level test of a treatment that does nothing is "significant" in more than half of the experiments.

### Fixes

1. **Summarize, then test.** Average (or, for counts, sum) the measurements of each unit and test the unit values: here 3 versus 3 animal means. For balanced designs this is exact, not an approximation (Mathematical representation).
2. **Model the hierarchy.** A [[Linear Mixed Model]] gives each unit a random effect; it uses all measurements while estimating the treatment effect against the between-unit variance, and copes with unequal numbers of measurements per unit.
3. **Replicate the right thing.** If the treatment is applied to a cage, an incubator, a culture or a sequencing run, those are the units to replicate ([[Experimental Unit]]).
4. **Admit $n = 1$.** With one incubator per temperature, the temperature effect cannot be separated from the incubator effect; the honest report describes the difference without a test of the treatment.[^hurlbert]

## Advanced (L3)

**Single-cell differential expression.** Squair and colleagues benchmarked fourteen methods on eighteen ground-truth datasets: pseudobulk methods outperformed methods that treat cells as replicates, which were also biased toward highly expressed genes.[^squair] The pseudobulk recipe sums the counts of each gene over the cells of one cell type in one donor, then runs a bulk count model on donors ([[Pseudobulk Differential Expression]], [[Differential Expression Analysis]]). Comparing clusters within one dataset to find marker genes is a different task, where cells are the objects being described.

**Budget: animals or cells?** The variance of one animal's mean is $\sigma_b^2 + \sigma_w^2 / m$: more cells shrink only the second term. Past a few tens of cells, extra cells buy almost nothing, and extra animals buy a lot (Exercise 3). Technical replication is worth it only when within-unit noise $\sigma_w^2$ dominates.

**A different test does not help.** Rank tests, permutation tests and count models all assume independent observations under the null; applied to cells of a few donors they are as anti-conservative as the t-test ([[Statistical Model]], [[Permutation Test]]). A permutation test is valid only if it permutes the labels of the units that were randomized, here animals.

**Repeated measures done right.** Measuring the same unit several times is a good design when the analysis knows it: a [[Paired Design]] for before and after, a mixed model with a random effect per animal for longitudinal data.

## Mathematical representation

Two groups $i \in \{1, 2\}$, $n$ units per group indexed by $j$, $m$ measurements per unit indexed by $k$:

$$y_{ijk} = \mu + \tau_i + b_{ij} + \varepsilon_{ijk}, \qquad b_{ij} \sim \mathcal{N}(0, \sigma_b^2), \quad \varepsilon_{ijk} \sim \mathcal{N}(0, \sigma_w^2),$$

all independent; $\tau_i$ is the treatment effect, $b_{ij}$ the deviation of unit $j$, $\varepsilon_{ijk}$ the measurement-level noise. Let $\sigma^2 = \sigma_b^2 + \sigma_w^2$ and the **intraclass correlation** $\rho = \sigma_b^2 / \sigma^2$, the correlation between two measurements of the same unit.

> [!tip] In plain words
> Read the small letters as an address: group $i$, unit $j$, measurement $k$. The shift $b_{ij}$ has no $k$, so it is the same for every measurement of that unit; only the last error is new each time.

- **Variance of a group mean** over all $nm$ measurements:
$$\operatorname{Var}(\bar y_{i\cdot\cdot}) = \frac{\sigma_b^2}{n} + \frac{\sigma_w^2}{nm} = \frac{\sigma^2}{nm}\,\big[1 + (m - 1)\rho\big].$$
  > [!tip] In plain words
  > Measurements from the same unit partly repeat each other. With 10 measurements per unit and $\rho = 0.5$, the bracket is 5.5: the variance is 5.5 times what independent measurements would give.
- **Design effect** $D = 1 + (m - 1)\rho$: the factor by which treating measurements as independent understates the variance. The **effective sample size** per group is $nm / D$, which tends to $n / \rho$ as $m \to \infty$.
- **Naive test.** A test that assumes variance $\sigma^2 / (nm)$ computes a statistic $\sqrt{D}$ times too large. Under the null hypothesis, with many measurements, its type I error at level $\alpha$ is
$$\alpha_{\text{naive}} \approx 2\left[1 - \Phi\!\left(\frac{z_{1 - \alpha/2}}{\sqrt{D}}\right)\right],$$
with $\Phi$ the standard normal CDF ([[Normal Distribution]]); it equals $\alpha$ only if $m = 1$ or $\rho = 0$.
  > [!tip] In plain words
  > Ignoring the units makes the standard error too small, so differences due to chance look significant too often. With $D = 4$ and a threshold of 5 %, the test gives a false alarm about 33 % of the time.
- **Degrees of freedom.** The naive test claims $2nm - 2$; the information about $\sigma_b^2$ comes from the $2n$ units, so the correct test has $2n - 2$.
- **Balanced equivalence.** With equal $m$, the unit means $\bar y_{ij\cdot}$ are independent with variance $\sigma_b^2 + \sigma_w^2/m$, so a t-test on them is exact; its $t^2$ equals the F statistic of the nested [[Analysis of Variance]] (treatment tested against the between-unit mean square).

## Computational representation

The formula first, with the standard library:

```python
from statistics import NormalDist

def icc(var_between: float, var_within: float) -> float:
    """Intraclass correlation: share of the total variance that lies between units."""
    return var_between / (var_between + var_within)

def design_effect(m: int, rho: float) -> float:
    """Variance inflation of a mean of m measurements per unit with intraclass correlation rho."""
    return 1 + (m - 1) * rho

def naive_false_positive_rate(m: int, rho: float, alpha: float = 0.05) -> float:
    """Large-sample type I error of a test that counts every measurement as independent."""
    z = NormalDist().inv_cdf(1 - alpha / 2)
    return 2 * (1 - NormalDist().cdf(z / design_effect(m, rho) ** 0.5))

rho = icc(0.25, 1.0)     # between-animal SD 0.5, within-animal SD 1: rho = 0.2
for m in (1, 5, 20, 50, 200):
    d = design_effect(m, rho)
    print(f"m = {m:3d}  design effect {d:5.1f}  "
          f"worth {m / d:4.2f} independent values per animal  "
          f"naive false-positive rate {naive_false_positive_rate(m, rho):.3f}")
```

```text
m =   1  design effect   1.0  worth 1.00 independent values per animal  naive false-positive rate 0.050
m =   5  design effect   1.8  worth 2.78 independent values per animal  naive false-positive rate 0.144
m =  20  design effect   4.8  worth 4.17 independent values per animal  naive false-positive rate 0.371
m =  50  design effect  10.8  worth 4.63 independent values per animal  naive false-positive rate 0.551
m = 200  design effect  40.8  worth 4.90 independent values per animal  naive false-positive rate 0.759
```

Then a simulation of 10,000 null experiments per setting (3 animals per group, no treatment effect), each analysed with a cell-level and an animal-level t-test:

```python
import numpy as np
from scipy import stats

def simulate(n_animals: int, m: int, sd_between: float, sd_within: float, n_experiments: int,
             rng: np.random.Generator, effect: float = 0.0) -> tuple[float, float]:
    """Rejection rates at 0.05 of a cell-level and an animal-level t-test (2 groups, n_animals each)."""
    shape = (n_experiments, 2, n_animals)                       # experiments x groups x animals
    animal = rng.normal(0.0, sd_between, shape)
    animal[:, 1] += effect                                      # the treatment shifts group 1
    cells = animal[..., None] + rng.normal(0.0, sd_within, shape + (m,))
    p_cells = stats.ttest_ind(cells[:, 0].reshape(n_experiments, -1),
                              cells[:, 1].reshape(n_experiments, -1), axis=1).pvalue
    means = cells.mean(axis=3)                                  # one value per animal
    p_animals = stats.ttest_ind(means[:, 0], means[:, 1], axis=1).pvalue
    return float((p_cells < 0.05).mean()), float((p_animals < 0.05).mean())

rng = np.random.default_rng(1984)
for m in (5, 20, 50, 200):
    cell_level, animal_level = simulate(3, m, 0.5, 1.0, 10_000, rng)
    print(f"3 animals per group, {m:3d} cells each: "
          f"cell-level test {cell_level:.3f}, animal-level test {animal_level:.3f}")
```

```text
3 animals per group,   5 cells each: cell-level test 0.146, animal-level test 0.052
3 animals per group,  20 cells each: cell-level test 0.385, animal-level test 0.050
3 animals per group,  50 cells each: cell-level test 0.567, animal-level test 0.050
3 animals per group, 200 cells each: cell-level test 0.768, animal-level test 0.053
```

The simulated cell-level rates match the formula (0.144, 0.371, 0.551, 0.759) within two percentage points, and the animal-level test holds its nominal 5 % at every $m$, although it uses only 3 values per group.

## Worked example

> [!example] Does drug D shorten neurites? (invented study)
> A student plates 4 dishes of neurons, treats 2 with drug D and 2 with vehicle, and traces 150 neurons per dish. A t-test on the 300 versus 300 neurons gives $p < 10^{-8}$.
> 1. **Experimental unit.** The drug was added to dishes, so the dish is the unit: $n = 2$ per group. Neurons are subsamples (sacrificial pseudoreplication).
> 2. **Correct analysis.** Mean neurite length per dish: vehicle 101 and 109 µm, drug 92 and 99 µm. Difference 9.5 µm; Student's t-test on the 4 dish means gives $t = 1.79$ with 2 degrees of freedom, $p = 0.22$.
> 3. **Reading.** The neurons show that the dishes differ; with two dishes per group, the data cannot say whether the drug or the dish caused it (one vehicle dish differs from the other by 8 µm, almost the size of the "effect").
> 4. **Next experiment.** Plate and treat at least 6 dishes per group on different days, keep tracing about 30 neurons per dish (more adds little once dish-to-dish variation dominates), and analyse dish means or a mixed model with a random effect per dish.

## Common misconceptions

> [!warning] "More cells, reads or images give more power"
> They shrink only the within-unit noise. The effective sample size per group can never exceed $n / \rho$: with $\rho = 0.2$ and 3 animals, a million cells are worth at most 15 independent values per group, and the correct test still has $2n - 2$ degrees of freedom.

> [!warning] "A non-parametric test fixes the problem"
> Pseudoreplication violates independence, not normality. A Wilcoxon or permutation test on cells is as anti-conservative as the t-test, unless the permutation moves whole units.

> [!warning] "Technical replicates are useless"
> They measure and reduce assay noise, which helps when that noise is large; they just do not increase $n$ ([[Technical Replicate]]).[^lazic]

> [!warning] "Averaging per unit throws away data"
> The measurements are used: they make each unit's mean more precise. For balanced designs, the test on unit means is exactly the mixed-model test.

## Exercises

> [!question] Exercise 1 (L2)
> For each study, give the experimental unit, the true $n$ per group, and say whether the analysis pseudoreplicates (and how): (a) one incubator at 30 °C and one at 37 °C, 10 flasks in each, t-test on 10 versus 10 flasks; (b) 4 mice per diet, one liver weight per mouse, t-test on 4 versus 4; (c) 4 mice per diet, 5 liver sections per mouse, t-test on 20 versus 20 sections; (d) 6 treated and 6 control mice, tumour volume on 10 days, all 60 versus 60 values in one t-test.

> [!success]- Solution
> (a) The incubator ($n = 1$ per temperature): simple pseudoreplication; temperature is inseparable from incubator. (b) The mouse, $n = 4$: correct. (c) The mouse, $n = 4$: sacrificial pseudoreplication; average the sections per mouse first. (d) The mouse, $n = 6$: temporal pseudoreplication; use a per-mouse summary (growth rate, area under the curve) or a mixed model with a random effect per mouse.

> [!question] Exercise 2 (L2)
> In a single-cell study, the between-donor variance of a gene's normalized expression is 0.1 and the within-donor variance 0.9. Each of 4 donors per group contributes 100 cells. Compute $\rho$, the design effect, the effective number of independent cells per group, and the large-sample false-positive rate of a cell-level test.

> [!success]- Solution
> $\rho = 0.1 / 1.0 = 0.1$; $D = 1 + 99 \times 0.1 = 10.9$; effective $n = 400 / 10.9 = 36.7$ per group (the ceiling is $n / \rho = 40$).
>
> ```python
> rho2 = icc(0.1, 0.9)
> d2 = design_effect(100, rho2)
> print(round(rho2, 2), round(d2, 1), round(400 / d2, 1), round(naive_false_positive_rate(100, rho2), 3))
> # 0.1 10.9 36.7 0.553
> ```
>
> A null gene is called significant 55 % of the time; over 10,000 null genes that is thousands of false discoveries.

> [!question] Exercise 3 (L3, Python)
> A fixed budget allows 600 cells per group. Using `simulate`, compare the power of the animal-level test (effect 0.6, SDs 0.5 between and 1 within) for 3 animals × 200 cells, 6 × 100, 12 × 50 and 24 × 25.

> [!success]- Solution
> ```python
> rng3 = np.random.default_rng(2016)
> for n_animals, m in ((3, 200), (6, 100), (12, 50), (24, 25)):
>     _, power = simulate(n_animals, m, 0.5, 1.0, 5_000, rng3, effect=0.6)
>     print(f"{n_animals:2d} animals x {m:3d} cells per group: animal-level power {power:.2f}")
> ```
>
> ```text
>  3 animals x 200 cells per group: animal-level power 0.21
>  6 animals x 100 cells per group: animal-level power 0.45
> 12 animals x  50 cells per group: animal-level power 0.77
> 24 animals x  25 cells per group: animal-level power 0.97
> ```
>
> Same number of cells, power from 0.21 to 0.97. The variance of an animal mean, $0.25 + 1/m$, is 0.255 with 200 cells and 0.29 with 25: cells barely matter, animals do ([[Statistical Power]]).

> [!question] Exercise 4 (L3)
> A reviewer objects that your pseudobulk analysis "throws away 10,000 cells" and asks for a cell-level Wilcoxon test. Answer in three sentences.

> [!success]- Solution
> The question is whether the condition changes donors, so the replicates are donors; cells of one donor share its deviation and are not independent, and a cell-level test, rank-based or not, has a false-positive rate far above its nominal level (Exercise 2).[^squair] The cells are not discarded: they determine each donor's expression profile, and more cells make it more precise. For balanced data the donor-level test equals the mixed-model test that uses every cell with a random donor effect.

> [!question] Exercise 5 (M1, Python)
> Build a pseudobulk matrix (donors × genes) from a cell × gene count matrix and a donor label per cell. Why sum counts rather than average normalized values before a negative binomial model?

> [!success]- Solution
> ```python
> counts = np.array([[3, 0, 5], [4, 1, 2], [0, 0, 7], [6, 2, 1], [5, 1, 0]])   # cells x genes (invented)
> donor = np.array(["d1", "d1", "d2", "d2", "d2"])
> donors = sorted(set(donor.tolist()))
> pseudobulk = np.vstack([counts[donor == d].sum(axis=0) for d in donors])
> print(donors)
> print(pseudobulk)
> ```
>
> ```text
> ['d1', 'd2']
> [[ 7  1  7]
>  [11  3  8]]
> ```
>
> Sums are counts again, so a bulk count model ([[Differential Expression Analysis]]) applies, with library-size normalization done by the model; the number of cells per donor enters through the library size. Averages of normalized values lose the count scale that the mean-variance model needs. In a real analysis, aggregate per donor **and** cell type.

## Mastery checklist

- [ ] 1 Recognized: I can define pseudoreplication and name the experimental unit in a simple design.
- [ ] 2 Understood: I can explain why measurements of one unit are correlated, and name Hurlbert's three classic forms with lab examples.
- [ ] 3 Practiced: I can compute the design effect and simulate the false-positive rate of a cell-level test against an animal-level test.
- [ ] 4 Applied: I checked a real dataset (single-cell, imaging or a Lab simulation in [[07-evolution-simulator]]) for its true $n$ and analysed it at the right level.
- [ ] 5 Explained: I can teach when summarizing per unit is exact, when a mixed model is needed, and how to spend a budget between units and measurements.

## References

[^hurlbert]: [[Hurlbert 1984 - Pseudoreplication and the Design of Ecological Field Experiments]], Hurlbert SH, *Ecological Monographs* 54(2):187-211: definition, survey of 176 studies, simple, temporal and sacrificial pseudoreplication.
[^lazic]: [[Experimental Design for Laboratory Biologists (Lazic)]], material on experimental units, replication and pseudoreplication.
[^squair]: [[Squair 2021 - Confronting False Discoveries in Single-Cell Differential Expression]], Squair JW et al., *Nature Communications* 12 (2021).
