---
aliases:
  - Unit of Replication
  - Unit of Randomization
  - Observational Unit
  - Biological Unit
  - True Sample Size
  - Unité expérimentale
tags:
  - type/concept
  - domain/scientific-practice
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Controlled Experiment]]"
  - "[[Sampling Distribution]]"
  - "[[Student's t-Test]]"
  - "[[Observational Study]]"
related:
  - "[[Biological Replicate]]"
  - "[[Technical Replicate]]"
  - "[[Pseudoreplication]]"
  - "[[Randomization]]"
  - "[[Statistical Power]]"
  - "[[Pseudobulk Differential Expression]]"
  - "[[Linear Mixed Model]]"
  - "[[Factorial Design]]"
projects:
  - "[[07-evolution-simulator]]"
sources:
  - "[[Experimental Design for Laboratory Biologists (Lazic)]]"
  - "[[Lazic 2018 - What Exactly Is N in Cell Culture and Animal Experiments]]"
  - "[[Hurlbert 1984 - Pseudoreplication and the Design of Ecological Field Experiments]]"
  - "[[Vaux 2012 - Replicates and Repeats - What Is the Difference and Is It Significant]]"
  - "[[Blainey 2014 - Points of Significance - Replication]]"
---

# Experimental Unit

> [!abstract]
> The experimental unit is the thing that received its treatment independently of the others (a mouse, a cage, a litter, a culture flask), and the number of such units, not the number of measurements, is the sample size of the comparison.

## Definition

The **experimental unit** is the smallest entity that is randomly and independently assigned to a treatment condition. It is distinct from the **biological unit**, the entity about which conclusions are drawn, and from the **observational unit**, the entity on which measurements are taken; the three often coincide (one mouse, treated and measured), but not always. The sample size $n$ of a treatment comparison is the number of independent experimental units, not the number of measurements.[^lazic2018][^lazic]

## Why it matters

- **$n$ sets every p-value.** Standard errors, degrees of freedom and tests assume $n$ independent observations. Counting cells, sections, wells or reads as $n$ when the treatment was applied to animals or flasks makes the analysis report far more evidence than exists ([[Pseudoreplication]]).[^hurlbert][^vaux]
- **The error is common.** Hurlbert found pseudoreplication in 27 % of 176 experimental ecology studies, 48 % of those that applied inferential statistics.[^hurlbert] In published animal studies where parents were treated and offspring measured, only about 22 % replicated the correct entity, and 46 % pseudoreplicated.[^lazic2018]
- **Single-cell data hide the unit.** A comparison of 3 patients with 3 controls profiled at 5,000 cells each has $n = 3$ per group: cells are observational units nested in donors, which is why condition effects are tested on donor-level aggregates ([[Pseudobulk Differential Expression]]).
- **Simulations have units too.** In [[07-evolution-simulator]], the independent unit is a run with its own random seed, not an individual inside a run.

## Core (L2)

### Three units, one question

| Unit | Definition | Mouse cage example |
|---|---|---|
| Biological unit | what the conclusion is about | a mouse (we want to know about mice) |
| Experimental unit | what was independently assigned to a treatment | a **cage**, if the drug is in the cage's drinking water |
| Observational unit | what was measured | a mouse, or one of its tissue sections |

```mermaid
flowchart TD
    D["Dam (pregnant mouse)<br/><b>experimental unit</b>:<br/>receives drug or vehicle"] --> P1["Pup 1"]
    D --> P2["Pup 2"]
    D --> P3["Pup ..."]
    P1 --> S1["Section 1<br/>(observational unit)"]
    P1 --> S2["Section 2"]
    P2 --> S3["Section 1"]
    P2 --> S4["Section 2"]
```

Pups of one dam share her treatment, her uterus and her genes: they are not independent tests of the drug. Whatever is measured on them, the comparison has as many units as treated dams.[^lazic2018]

### How to find the unit

Ask, in order:

1. **What was randomized or applied?** The entity the experimenter allocated: the animal injected, the cage given water, the flask given drug.
2. **Could two entities at this level have received different treatments?** If not (two pups of the same dam), they belong to one unit.
3. **Was the treatment applied separately to each?** Adding drug to one flask and splitting it into six wells is one application, hence one unit.
4. **Can units influence each other?** Mice in a shared cage, cells in a shared medium or plants in one pot interact, so the group becomes the unit.[^lazic]

| Design (invented) | Experimental unit | $n$ per group |
|---|---|---|
| Drug in the drinking water of 4 cages per group, 5 mice per cage | cage | 4 |
| Each mouse injected, mice randomized individually within cages | mouse | number of mice |
| Pregnant dams treated, 3 pups per dam measured | dam | number of dams |
| Drug added to one flask, then split into 6 wells | the flask | 1: no replication at all |
| Each well treated separately, all wells from one culture on one day | well, for "this culture on this day" | wells; for the cell line in general, the number of independent runs |
| One RNA library sequenced on 4 lanes | library | 1 ([[Technical Replicate]]) |
| 3 patients versus 3 controls, 5,000 cells each | donor (nothing assigned: the entity that independently carries the condition) | 3 |

The fifth row is the subtle one. Wells treated separately are experimental units, but they share one culture, one passage, one day and one batch of medium, so they support conclusions only about that culture. Conclusions about the cell line need the whole experiment repeated independently, which is what [[Biological Replicate|biological replicates]] of cell lines are.[^lazic2018][^vaux]

### What the unit changes

For the treatment comparison, measurements on the same unit are averaged into one value per unit, and the [[Student's t-Test|t-test]] uses $n$ units: the standard error contains the between-unit variance divided by $n$, which more measurements per unit cannot shrink ([[Sampling Distribution#Which replicates count: variance components]]). Repeated measurements of a unit are [[Technical Replicate|technical replicates]]; extra units are [[Biological Replicate|biological replicates]]. Technical replication reveals technical variation; biological inference needs replication of the unit.[^blainey]

## Advanced (L3)

**The design, not the data, defines the unit.** The same 48 pups can be 8 units (whole litters treated) or 48 units (pups treated individually, half of each litter). The table alone cannot tell the difference: it can show that the treatment never varies within a dam, which rules out pup-level assignment, but only the protocol says how treatment was allocated (code below).

**Choosing the level is a design decision.** If pups can be treated individually, assigning half of each litter to each arm makes the litter a block: the litter effect cancels in within-litter contrasts, and the precision is much higher for the same number of animals (Mathematical representation, simulation). This is the logic of the [[Randomized Block Design]] and the [[Paired Design]].

**Several factors, several units.** In a split-plot design, one factor is applied to large units (drug in the water of each cage) and another to subunits (an injection to each mouse within the cage). Each factor has its own experimental unit and is tested against the variation of that unit: the water drug against between-cage variation with $n$ = cages, the injection against within-cage variation with $n$ = mice (Exercise 5). The matching analysis is a [[Linear Mixed Model]] with a random cage effect, or an [[Analysis of Variance]] with the right error strata ([[Factorial Design]]).

**Interference.** If treated units can affect untreated ones (contagion between cage mates, secreted factors in a shared medium), the outcome of one unit depends on another's treatment, and the group of interacting entities must become the unit.[^lazic]

## Mathematical representation

Let $i = 1, \dots, 2m$ index experimental units, $m$ per group, $x_i \in \{0, 1\}$ the treatment of unit $i$, and $j = 1, \dots, k$ the measurements on it:

$$y_{ij} = \mu + \tau x_i + u_i + \varepsilon_{ij}, \qquad u_i \sim \mathcal N(0, \sigma_u^2), \quad \varepsilon_{ij} \sim \mathcal N(0, \sigma_\varepsilon^2),$$

with $\tau$ the treatment effect, $u_i$ the deviation of unit $i$ (litter, cage, culture) and $\varepsilon_{ij}$ the variation within a unit, all independent. Since $x_i$ is constant within a unit, the estimate $\hat\tau = \bar y_{(1)} - \bar y_{(0)}$ has

$$\mathrm{Var}(\hat\tau) = \frac{2}{m}\left(\sigma_u^2 + \frac{\sigma_\varepsilon^2}{k}\right),$$

and the unit means give an exact $t$ test with $2(m - 1)$ degrees of freedom. Measurements within a unit have intraclass correlation $\rho = \sigma_u^2 / (\sigma_u^2 + \sigma_\varepsilon^2)$.

> [!tip] In plain words
> Each measurement stacks four things: a base level, the treatment effect if the unit received it, a shift shared by all the measurements of that unit, and an error of its own. Measurements from one unit therefore resemble each other.
>
> More measurements per unit ($k$) shrink only the error inside units; more units ($m$) shrink everything. If both variances are equal, going from 1 to 100 measurements per unit only about halves the variance of the estimate.

**Same animals, two designs.** With $L$ litters of $k$ pups ($N = Lk$):

- Whole litters assigned ($m = L/2$): $\mathrm{Var}(\hat\tau) = \dfrac{4\sigma_u^2}{L} + \dfrac{4\sigma_\varepsilon^2}{N}$.
- Half of each litter assigned: each litter gives a within-litter difference with variance $\sigma_\varepsilon^2 \left(\frac{2}{k} + \frac{2}{k}\right)$, in which $u_i$ cancels; averaging over $L$ litters gives $\mathrm{Var}(\hat\tau) = \dfrac{4\sigma_\varepsilon^2}{N}$.

The litter variance disappears from the second design: that is the gain from blocking.

## Computational representation

First, what a design table can and cannot reveal about the unit:

```python
from collections import defaultdict


def coarsest_constant_level(rows, levels, treatment):
    """Highest level (listed top-down) within whose entities the treatment never varies.

    rows: list of dicts; levels: ID columns from coarse to fine (each nested in the
    previous). The data cannot prove that treatment was *assigned* at this level,
    only that it was not assigned above it.
    """
    for i, level in enumerate(levels):
        key_cols = levels[: i + 1]          # an entity is identified by its full path
        seen = defaultdict(set)
        for r in rows:
            seen[tuple(r[c] for c in key_cols)].add(r[treatment])
        if all(len(t) == 1 for t in seen.values()):
            return level, len(seen)
    raise ValueError("treatment varies within the finest level")


# Invented design: 4 dams per group, 3 pups per dam, 2 brain sections per pup.
rows = [{"dam": d, "pup": p, "section": s, "drug": "yes" if d < 4 else "no"}
        for d in range(8) for p in range(3) for s in range(2)]
level, n_entities = coarsest_constant_level(rows, ["dam", "pup", "section"], "drug")
print(len(rows), "measurements; treatment constant within each", level,
      f"-> {n_entities} units, {n_entities // 2} per group")
```

```text
48 measurements; treatment constant within each dam -> 8 units, 4 per group
```

Then a simulation with NumPy and SciPy of 20,000 experiments on 8 litters of 6 pups, with no true effect, comparing the two designs and the two analyses of the litter-level design:

```python
import numpy as np
from scipy import stats

rng = np.random.default_rng(1)
R, L, k = 20_000, 8, 6            # 20,000 null experiments, 8 litters of 6 pups (invented)
sd_litter, sd_pup = 1.0, 1.0      # no true treatment effect anywhere
y = rng.normal(0, sd_litter, (R, L, 1)) + rng.normal(0, sd_pup, (R, L, k))

# Design A: whole litters treated (litters 0-3 vs 4-7). Design B: pups 0-2 of every litter treated.
est_a = y[:, :4].mean(axis=(1, 2)) - y[:, 4:].mean(axis=(1, 2))
est_b = y[:, :, :3].mean(axis=(1, 2)) - y[:, :, 3:].mean(axis=(1, 2))
print(f"SD of the estimated effect: dam-level {est_a.std():.3f}, pup-level {est_b.std():.3f}")
print(f"theory:                     dam-level {np.sqrt(4 * sd_litter**2 / L + 4 * sd_pup**2 / (L * k)):.3f}, "
      f"pup-level {np.sqrt(4 * sd_pup**2 / (L * k)):.3f}")

# Design A analysed two ways
p_pups = stats.ttest_ind(y[:, :4].reshape(R, -1), y[:, 4:].reshape(R, -1), axis=1).pvalue
p_litters = stats.ttest_ind(y[:, :4].mean(axis=2), y[:, 4:].mean(axis=2), axis=1).pvalue
print(f"false positive rate, 48 pups as n: {np.mean(p_pups < 0.05):.3f}; "
      f"8 litter means as n: {np.mean(p_litters < 0.05):.3f}")
```

```text
SD of the estimated effect: dam-level 0.755, pup-level 0.289
theory:                     dam-level 0.764, pup-level 0.289
false positive rate, 48 pups as n: 0.318; 8 litter means as n: 0.047
```

Treating whole litters costs a factor of about 2.6 in standard error for the same 48 animals. Analysing that design with pups as $n$ declares a non-existent effect in about a third of experiments; the litter-mean test holds its 5 % level. The types and remedies of this error are the subject of [[Pseudoreplication]].

## Worked example

> [!example] A prenatal exposure study (invented numbers)
> Ten pregnant dams are randomized, 5 to a drug and 5 to vehicle. From each litter 8 pups are measured, on 3 brain sections each.
> 1. **What was assigned?** The drug, to dams. Pups of one dam cannot receive different prenatal treatments: question 2 fails at the pup level.
> 2. **Count.** $n = 5$ dams per group. The 40 pups and 120 sections per group are observational units.
> 3. **Analysis.** Average sections within pups and pups within dams, then compare 5 against 5 dam means: $2(5 - 1) = 8$ degrees of freedom, critical $t_{0.975, 8} = 2.306$.
> 4. **The wrong count.** Pups as $n$ gives 78 degrees of freedom ($t_{0.975, 78} = 1.991$) and, worse, a standard error that omits the between-litter variance; sections as $n$ gives 238. Both overstate the evidence, as in the simulation.
> 5. **Doing better next time.** If the question allowed postnatal treatment of individual pups, randomizing pups within litters would make litters blocks and remove the litter variance from the comparison.

## Common misconceptions

> [!warning] "n is the number of data points"
> $n$ counts independent applications of the treatment. Three images of each of four mice per group is $n = 4$ per group, whatever the number of rows in the spreadsheet.[^vaux][^lazic2018]

> [!warning] "The experimental unit is always the animal"
> It is the entity that received the treatment independently: the cage when the drug is in the drinking water, the dam when exposure is prenatal, the flask when cells are split after treatment.[^lazic2018]

> [!warning] "Averaging measurements within a unit throws away information"
> For the treatment comparison, the within-unit measurements only make each unit's value more precise; the unit mean carries all the information about $\tau$ in a balanced design. A mixed model uses every measurement, but its test of $\tau$ still rests on the number of units.

> [!warning] "Wells treated separately are independent biological replicates of the cell line"
> They are experimental units of one run. Until the experiment is repeated on independent cultures (another day, another passage, fresh reagents), the conclusion is about one culture.[^lazic2018][^vaux]

## Exercises

> [!question] Exercise 1 (L2)
> Give the experimental unit and $n$ per group. (a) Twelve zebrafish tanks of 10 larvae, a compound dissolved in 6 tanks. (b) Twenty patients each receive a cream on the left arm and a placebo on the right arm, sides chosen at random. (c) One flask of HeLa cells transfected with siRNA, one with control siRNA, each split into 3 wells for qPCR. (d) Two conditions, 4 independent RNA extractions per condition, each library sequenced on 2 lanes.

> [!success]- Solution
> (a) Tank, $n = 6$. (b) Arm: each patient contributes a treated and a control arm, so there are 20 pairs, $n = 20$ patients in a [[Paired Design]]. (c) Flask, $n = 1$ per group: no replication; the 3 wells are technical replicates. (d) Extraction (library), $n = 4$; lanes are technical replicates.

> [!question] Exercise 2 (L2)
> In design (a) of Exercise 1, a student runs a t-test on all 120 larvae. How many degrees of freedom does the test use, and how many should it use?

> [!success]- Solution
> It uses $120 - 2 = 118$. The correct comparison of 6 against 6 tank means has $12 - 2 = 10$ degrees of freedom, and its standard error includes the between-tank variance that the larval test ignores.

> [!question] Exercise 3 (L3)
> With $L = 8$ litters of $k = 6$ pups, $\sigma_u = \sigma_\varepsilon = 1$, compute the standard error of $\hat\tau$ under whole-litter and within-litter assignment. How many litters would whole-litter assignment need to match the within-litter design with $k = 6$?

> [!success]- Solution
> Whole litters: $\sqrt{4/8 + 4/48} = \sqrt{0.583} = 0.764$. Within litters: $\sqrt{4/48} = 0.289$ (the simulation gives 0.755 and 0.289). To match, $4/L' + 4/(6L') = 0.0833$, so $L' \cdot 0.0833 = 4.667$ and $L' = 56$ litters, seven times as many animals.

> [!question] Exercise 4 (L3)
> A single-cell study compares 4 patients with 4 controls at 2,000 cells each. A Wilcoxon test on the 8,000 versus 8,000 cells gives $p < 10^{-50}$ for thousands of genes. What is $n$, why are the p-values not credible, and what analysis respects the unit?

> [!success]- Solution
> $n = 4$ donors per group. Cells of one donor share genotype, environment and sample processing, so they are correlated; the test treats them as 16,000 independent units and ignores between-donor variation, the variation the conclusion should generalize over. Aggregating counts per donor and cell type and comparing 4 against 4 donors respects the unit ([[Pseudobulk Differential Expression]]), at the price of honest, much larger p-values.

> [!question] Exercise 5 (L3, Python)
> A split-plot design: 6 cages of 4 mice, a drug in the drinking water of alternate cages, and an injection A or B given to alternate mice within each cage. Use `coarsest_constant_level` to find the coarsest level consistent with each factor, and say what each factor is tested against.

> [!success]- Solution
> ```python
> # Invented split-plot design: drug in the drinking water of whole cages,
> # and an injection (A or B) given to individual mice within each cage.
> mice = [{"cage": c, "mouse": m,
>          "water": "drug" if c % 2 == 0 else "plain",
>          "injection": "A" if m % 2 == 0 else "B"}
>         for c in range(6) for m in range(4)]
> for factor in ("water", "injection"):
>     print(factor, "->", coarsest_constant_level(mice, ["cage", "mouse"], factor))
> ```
> Output: `water -> ('cage', 6)` and `injection -> ('mouse', 24)`. The water drug has 3 cages per arm and is tested against between-cage variation; the injection has 12 mice per arm, balanced within every cage, so cage effects cancel and it is tested against within-cage variation. One dataset, two experimental units.

## Mastery checklist

- [ ] 1 Recognized: I can define the experimental unit and tell it from the observational unit.
- [ ] 2 Understood: I can find the unit of a design with the four questions and say why it sets $n$ and the degrees of freedom.
- [ ] 3 Practiced: I can derive the variance of a treatment effect under unit-level and within-unit assignment and reproduce the simulation.
- [ ] 4 Applied: I identified the unit of a real dataset (single-cell donors, litters, cultures, simulation seeds in [[07-evolution-simulator]]) before analyzing it.
- [ ] 5 Explained: I can explain split-plot units, interference between units and why the protocol, not the table, defines the unit.

## References

[^lazic2018]: [[Lazic 2018 - What Exactly Is N in Cell Culture and Animal Experiments]], Lazic SE, Clarke-Williams CJ, Munafò MR, *PLoS Biology* 16(4):e2005282 (biological, experimental and observational units; survey of parent-treated designs).
[^lazic]: [[Experimental Design for Laboratory Biologists (Lazic)]], material on experimental units, replication and pseudoreplication.
[^hurlbert]: [[Hurlbert 1984 - Pseudoreplication and the Design of Ecological Field Experiments]], Hurlbert SH, *Ecological Monographs* 54(2):187-211.
[^vaux]: [[Vaux 2012 - Replicates and Repeats - What Is the Difference and Is It Significant]], Vaux DL, Fidler F, Cumming G, *EMBO Reports* 13(4):291-296.
[^blainey]: [[Blainey 2014 - Points of Significance - Replication]], Blainey P, Krzywinski M, Altman N, *Nature Methods* 11(9):879-880.
