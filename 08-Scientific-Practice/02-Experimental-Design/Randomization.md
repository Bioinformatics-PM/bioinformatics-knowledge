---
aliases:
  - Random Assignment
  - Random Allocation
  - Randomisation
  - Randomization List
  - Tirage au sort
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
  - "[[Confounding]]"
  - "[[Experimental Unit]]"
  - "[[Random Number Generation]]"
  - "[[Hypergeometric Distribution]]"
related:
  - "[[Randomized Block Design]]"
  - "[[Blinding]]"
  - "[[Causality]]"
  - "[[Permutation Test]]"
  - "[[Fisher's Exact Test]]"
  - "[[Randomized Controlled Trial]]"
  - "[[Selection Bias]]"
  - "[[Pseudoreplication]]"
  - "[[Paired Design]]"
  - "[[Batch Effect]]"
projects:
  - "[[07-evolution-simulator]]"
  - "[[05-sequence-search]]"
sources:
  - "[[Introductory Statistics (OpenStax)]]"
  - "[[The Design of Experiments (Fisher)]]"
  - "[[Holland 1986 - Statistics and Causal Inference]]"
  - "[[Experimental Design for Laboratory Biologists (Lazic)]]"
  - "[[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]]"
  - "[[Hurlbert 1984 - Pseudoreplication and the Design of Ecological Field Experiments]]"
---

# Randomization

> [!abstract]
> Randomization lets a chance mechanism, not the experimenter, decide which unit gets which treatment and in which order units are processed: every hidden factor then has no systematic link with the treatment, so whatever imbalance remains is chance, the kind of error a p-value accounts for.

## Definition

**Randomization** is the use of a chance mechanism with known probabilities to assign treatments to experimental units, and by extension to fix the order and position in which units are processed and measured. Random assignment is a defining feature of a well-designed experiment: it makes the groups comparable in everything but the treatment, including factors nobody measured.[^stat1] Fisher made it the foundation of experimental inference: the randomization actually performed is what justifies the test of significance.[^fisher]

## Why it matters

- **Unknown confounders.** Blocking and adjustment handle factors you know about; only randomization protects against the ones you did not think of ([[Confounding]]).[^stat1][^lazic]
- **Processing order is a treatment-sized effect.** Extraction day, library preparation order, injection order on a mass spectrometer and position on a plate all change measurements; randomizing and balancing processing is how design prevents batch effects from lining up with the groups.[^leek] Hurlbert stressed the same for field plots: treatments must be interspersed, and randomization protects against hidden gradients.[^hurlbert]
- **Causal claims.** Under random assignment, the difference in mean outcome between groups estimates the average causal effect ([[Causality]]).[^holland]
- **It is code.** A randomization list is produced by a [[Random Number Generation|pseudo-random number generator]] with a recorded seed; in [[05-sequence-search]] the same applies to the order in which methods and queries are timed, and in [[07-evolution-simulator]] to the seeds of replicate runs.

## Core (L2)

### What to randomize

| What | Protects against | Example |
|---|---|---|
| Allocation: which unit receives which treatment | pre-existing differences between units (health, litter, age, cell passage) | which 6 of 12 mice receive the drug |
| Processing order | drift and day effects in extraction, library preparation, instruments | the order of 24 injections on an LC-MS run |
| Position | spatial gradients: plate edges, incubator shelves, cage racks, flow cell lanes | which wells of a 96-well plate hold which samples |
| Measurement order | observer fatigue and learning, time-of-day effects | the order in which slides are scored |

When the groups themselves cannot be assigned (tumour versus normal, patients versus healthy donors), allocation is not randomizable, but processing order, position and measurement order still are, and they must be.

### How to do it

1. **Use a generator, not a hand.** Alternating, "the first mice caught", or choosing "similar-looking" animals are haphazard, not random: the experimenter's choices and the order of events can track the outcome.[^lazic] Shuffle a list with a seeded pseudo-random generator.
2. **Fix the group sizes first**, then shuffle the labels (complete randomization with equal groups); coin flips per unit give unequal groups.
3. **Randomize order separately from allocation.** Processing samples in the order of the allocation list (all vehicle, then all drug) rebuilds the confound that allocation removed.
4. **Record seed, list and software version**, and keep the list as the key for [[Blinding]].

### What it guarantees, and what not

It guarantees that the treatment is independent of every pre-existing property of the units, so the bias from any unmeasured factor averages to zero over possible allocations. It does **not** guarantee balance in one small experiment (Mathematical representation): with 12 mice of which 6 are female, one group receives at least 5 of the 6 females 8 % of the time. It does not protect against differences introduced **after** allocation, such as unblinded handling ([[Blinding]]) or exclusions ([[Selection Bias]]). And randomizing cages while measuring mice still leaves the cage as the [[Experimental Unit]] ([[Pseudoreplication]]).

![[randomized-run-order-drift.svg]]

## Advanced (L3)

**Restricted randomization.** When a nuisance factor is known (day, plate, litter, run segment), randomizing within blocks guarantees balance on it and removes it from the error ([[Randomized Block Design]]). The analysis should then include the block: a test that ignores it is conservative (Exercise 3). Rejecting "bad-looking" allocations and drawing again is also a restriction, and the inference should be computed over the allocations that could actually have been used.

**Randomization-based inference.** Because the allocation was drawn at random, the null distribution of a statistic can be computed by redrawing allocations the way they were drawn: the exact randomization test of [[Controlled Experiment]], or [[Permutation Test|permutation tests]] in general.[^fisher] The rule follows: permute what was randomized. Blocks are permuted within blocks, clusters as clusters, pairs within pairs.

**In silico experiments.** Simulations randomize too: each replicate needs an independent random stream. Comparing two conditions with the same seed per replicate (common random numbers) pairs the replicates, which is legitimate and powerful only if the analysis is paired ([[Paired Design]], Exercise 4).

## Mathematical representation

**Complete randomization.** $n$ units, $n_T$ treated, $n_C = n - n_T$ controls. Each of the $\binom{n}{n_T}$ allocations has probability $1 / \binom{n}{n_T}$, and each unit is treated with probability $n_T / n$.

**Balance of any covariate.** Let $z_1, \dots, z_n$ be fixed values of any unit property, measured or not, with $S_z^2 = \frac{1}{n - 1} \sum_i (z_i - \bar z)^2$. Over allocations,

$$E[\bar z_T - \bar z_C] = 0, \qquad \operatorname{Var}(\bar z_T - \bar z_C) = S_z^2 \left( \frac{1}{n_T} + \frac{1}{n_C} \right).$$

> [!tip] In plain words
> Draw the groups at random again and again: on average, they have the same mean for any property, even one that nobody measured. A single draw can still be uneven, but the typical gap shrinks as the groups grow.

If $z$ shifts the outcome by $\beta z$, the bias of a given allocation is $\beta(\bar z_T - \bar z_C)$: zero on average, with a spread that shrinks like $1/\sqrt{n}$, and of the same form as the noise that the test's standard error already includes. In potential-outcome terms, the treatment indicator is independent of $(Y(0), Y(1))$ ([[Causality]]).[^holland]

**A binary covariate.** If $K$ of the $n$ units carry a feature (female, older passage), the number $J$ in the treated group is hypergeometric ([[Hypergeometric Distribution]]):

$$P(J = j) = \frac{\binom{K}{j}\binom{n - K}{n_T - j}}{\binom{n}{n_T}}.$$

> [!tip] In plain words
> Count the ways to place exactly $j$ of the marked units in the treated group, and divide by the number of possible groups. With 10 units, 4 of them marked and 5 treated, the even split (2 and 2) happens 48 % of the time.

## Computational representation

A randomization list and an independent processing order, with the standard library:

```python
import random

def randomize(units: list[str], treatments: list[str], rng: random.Random) -> dict[str, str]:
    """Complete randomization with equal group sizes: shuffle a balanced list of labels, deal it to the units."""
    labels = [treatments[i % len(treatments)] for i in range(len(units))]
    rng.shuffle(labels)
    return dict(zip(units, labels))

SEED = 20261222                                    # write it in the lab notebook with the list
rng = random.Random(SEED)
mice = [f"M{i:02d}" for i in range(1, 13)]
allocation = randomize(mice, ["vehicle", "drug"], rng)
run_order = rng.sample(mice, k=len(mice))          # processing order, drawn independently of allocation
print(allocation)
print("run order:", " ".join(f"{m}({allocation[m][0]})" for m in run_order))
```

```text
{'M01': 'vehicle', 'M02': 'vehicle', 'M03': 'vehicle', 'M04': 'drug', 'M05': 'drug', 'M06': 'vehicle', 'M07': 'drug', 'M08': 'vehicle', 'M09': 'vehicle', 'M10': 'drug', 'M11': 'drug', 'M12': 'drug'}
run order: M02(v) M11(d) M03(v) M06(v) M10(d) M09(v) M04(d) M12(d) M01(v) M07(d) M05(d) M08(v)
```

How unbalanced can chance be? The exact hypergeometric probability:

```python
from math import comb

def prob_at_least(k: int, n: int, n_feature: int, n_treated: int) -> float:
    """P(the treated group receives at least k of the n_feature units with a feature), complete randomization."""
    return sum(comb(n_feature, j) * comb(n - n_feature, n_treated - j)
               for j in range(k, min(n_feature, n_treated) + 1)) / comb(n, n_treated)

print(comb(12, 6), "possible allocations of 12 mice into 6 + 6")
p_one_side = prob_at_least(5, 12, 6, 6)            # 6 females among 12 mice: at least 5 in the drug group
print(f"P(at least 5 of 6 females in one given group) = {p_one_side:.3f}; in either group = {2 * p_one_side:.3f}")
```

```text
924 possible allocations of 12 mice into 6 + 6
P(at least 5 of 6 females in one given group) = 0.040; in either group = 0.080
```

Finally, the confounded versus randomized processing order. An invented LC-MS study measures 2,000 proteins in 12 control and 12 treated samples, none truly changed; the instrument signal of each protein drifts linearly over the run, by an amount drawn from $\mathcal{N}(0, 1.5^2)$ noise standard deviations between first and last injection:

```python
import numpy as np
from scipy import stats

N_SAMPLES, N_PROTEINS = 24, 2_000
group = np.array([0] * 12 + [1] * 12)                             # samples 0-11 controls, 12-23 treated

def run_experiment(order: np.ndarray, rng: np.random.Generator, drift_sd: float = 1.5) -> float:
    """Fraction of null proteins with p < 0.05 when sample order[i] is measured at run position i."""
    position = np.empty(N_SAMPLES)
    position[order] = np.arange(N_SAMPLES) / (N_SAMPLES - 1)      # 0 = first injection, 1 = last
    slope = rng.normal(0.0, drift_sd, N_PROTEINS)                  # drift of each protein over the run
    y = position[:, None] * slope + rng.normal(0.0, 1.0, (N_SAMPLES, N_PROTEINS))
    p = stats.ttest_ind(y[group == 0], y[group == 1], axis=0).pvalue
    return float(np.mean(p < 0.05))

nrng = np.random.default_rng(1935)
systematic = [run_experiment(np.arange(N_SAMPLES), nrng) for _ in range(200)]           # controls first
randomized = [run_experiment(nrng.permutation(N_SAMPLES), nrng) for _ in range(1_000)]  # new order each time
for name, rates in (("controls first, then treated", systematic), ("random run order", randomized)):
    lo, hi = np.percentile(rates, [5, 95])
    print(f"{name:29s} mean {np.mean(rates):.3f}  5-95 % of experiments {lo:.3f} to {hi:.3f}")
```

```text
controls first, then treated  mean 0.336  5-95 % of experiments 0.318 to 0.355
random run order              mean 0.050  5-95 % of experiments 0.032 to 0.093
```

Running controls first makes a third of unchanged proteins "significant", in every experiment: the drift has become a treatment effect (top panel of the figure). A random order brings the false-positive rate back to 5 % **on average over experiments**; an unlucky order still gives up to 9 % in one experiment out of twenty, because the drift then correlates partly with group. Blocking the order narrows that spread (Exercise 3).

## Worked example

> [!example] Randomizing an observational proteomics study (invented)
> 20 plasma samples from patients and 20 from healthy donors arrive from the biobank sorted by group. Disease status cannot be randomized; everything after collection can.
> 1. **Seed.** Draw a seed, write it in the protocol with the date and software version.
> 2. **Extraction.** Two days, 20 samples per day: put 10 patients and 10 donors on each day (blocking), chosen at random, and shuffle the tube order within each day.
> 3. **Injection order.** Shuffle the 40 injections in blocks of 4 (2 patients and 2 donors per block), so that drift over the run cannot align with group.
> 4. **Plate layout.** Assign wells from the shuffled list, so patients do not occupy the plate edge.
> 5. **Key.** Relabel tubes S01 to S40 in run order; the code-to-group key stays with someone who does not process samples ([[Blinding]]).
> 6. **Check.** Before running, tabulate group by day, by block and by plate row; after running, test whether run position predicts the first principal components.

## Common misconceptions

> [!warning] "Haphazard is as good as random"
> Picking "any" mouse, alternating, or assigning in order of arrival lets the experimenter's habits and the order of events correlate with treatment. Only a chance mechanism with known probabilities supports the inference.[^lazic]

> [!warning] "Randomization makes the groups balanced"
> It makes them balanced on average. A given small experiment can be unbalanced on an important factor (8 % chance of a 5-to-1 split of sexes with 12 mice); block on factors known to matter.

> [!warning] "If the groups are fixed (disease versus healthy), randomization does not apply"
> Processing order, position and measurement order can and should still be randomized; they are where batch effects come from.[^leek]

> [!warning] "Randomize, then analyse as usual"
> The analysis must follow the randomization: blocks need a block term, randomized clusters are the units, and a permutation test must permute what was randomized.

## Exercises

> [!question] Exercise 1 (L2)
> Which methods give a random allocation of 12 mice to two groups of 6? (a) Alternate drug and vehicle as mice are taken out of the cage. (b) Write 6 "D" and 6 "V" on cards, shuffle, deal one per mouse in ear-tag order. (c) Give each mouse a random number in a spreadsheet, sort, treat the first 6. (d) The technician forms two groups of mice that "look similar". (e) Treat the first 6 mice caught.

> [!success]- Solution
> (b) and (c) are random with equal group sizes (for (c), record the random numbers or the seed). (a) is systematic: the order of capture (activity, health) decides. (d) is judgment: the technician's perception can correlate with the outcome. (e) is the classic bias: the easiest mice to catch are the slowest, perhaps the sickest.

> [!question] Exercise 2 (L2)
> 16 samples (8 cases, 8 controls) are extracted 8 on day 1 and 8 on day 2, assigned at random. What is the probability that one day receives at least 7 samples of the same group?

> [!success]- Solution
> ```python
> p7 = prob_at_least(7, 16, 8, 8)                    # at least 7 of the 8 cases on day 1
> print(round(p7, 4), round(2 * p7, 4))              # 0.0051 0.0101
> ```
>
> $(\binom{8}{7}\binom{8}{1} + 1)/\binom{16}{8} = 65 / 12{,}870 = 0.0051$ for cases on day 1; doubling for "cases on day 2" (equivalently controls on day 1) gives about 1 %. Rare, but blocking (4 cases and 4 controls per day) removes it entirely at no cost.

> [!question] Exercise 3 (L3, Python)
> Write `block_order`, which arranges the 24 injections in consecutive blocks of 4, each with 2 controls and 2 treated in random order, and compare its false-positive distribution with complete randomization using `run_experiment`. Why is the mean below 0.05?

> [!success]- Solution
> ```python
> def block_order(rng: np.random.Generator, block: int = 4) -> np.ndarray:
>     """Run order in consecutive blocks of 4 injections, each with 2 controls and 2 treated in random order."""
>     controls, treated = rng.permutation(12), 12 + rng.permutation(12)
>     half = block // 2
>     blocks = [rng.permutation(np.concatenate([controls[b:b + half], treated[b:b + half]]))
>               for b in range(0, 12, half)]
>     return np.concatenate(blocks)
>
> blocked = [run_experiment(block_order(nrng), nrng) for _ in range(1_000)]
> lo, hi = np.percentile(blocked, [5, 95])
> print(f"{'blocked random run order':29s} mean {np.mean(blocked):.3f}  5-95 % of experiments {lo:.3f} to {hi:.3f}")
> ```
>
> ```text
> blocked random run order      mean 0.036  5-95 % of experiments 0.029 to 0.044
> ```
>
> No experiment is unlucky any more: each block of 4 has the same drift in both groups, so drift cannot align with group. The t-test ignores the blocks, so it counts the drift between blocks as noise that, by design, cannot affect the group difference: it is conservative (3.6 % instead of 5 %) and loses power. A model with a block term fixes both ([[Randomized Block Design]]).

> [!question] Exercise 4 (L3)
> In [[07-evolution-simulator]] you compare fixation times under two selection coefficients, running 50 replicates of each condition with seeds 1 to 50 for both conditions. Are the two samples independent? How should they be analysed, and what would make them independent?

> [!success]- Solution
> Replicate $i$ of both conditions starts from the same random stream, so the two runs with seed $i$ share much of their randomness: the samples are paired, not independent. Analyse the 50 within-seed differences (a paired test), which is often more powerful (common random numbers). For independent samples, give each run its own stream, for instance children spawned from one recorded root seed rather than reused or consecutive seeds ([[Random Number Generation]], [[Paired Design]]).

## Mastery checklist

- [ ] 1 Recognized: I can define randomization and list what can be randomized besides allocation.
- [ ] 2 Understood: I can explain why randomization handles unknown confounders, why it balances only on average, and why haphazard is not random.
- [ ] 3 Practiced: I can generate a seeded randomization list and run order, compute imbalance probabilities, and simulate drift under systematic, random and blocked orders.
- [ ] 4 Applied: I randomized the processing or timing order of a real study or of benchmarks in [[05-sequence-search]], and recorded seed and key.
- [ ] 5 Explained: I can teach restricted randomization, the rule "analyse as randomized", and randomization-based inference.

## References

[^stat1]: [[Introductory Statistics (OpenStax)]], 2nd ed., ch. 1 "Sampling and Data", experimental design (random assignment, lurking variables).
[^fisher]: [[The Design of Experiments (Fisher)]], Fisher RA, Oliver and Boyd (1935): randomization as the basis of a valid test.
[^holland]: [[Holland 1986 - Statistics and Causal Inference]], Holland PW, *Journal of the American Statistical Association* 81(396):945-960.
[^lazic]: [[Experimental Design for Laboratory Biologists (Lazic)]], material on randomization and on controlling biological and technical sources of bias.
[^leek]: [[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]], Leek JT et al., *Nature Reviews Genetics* 11(10):733-739: randomization and balanced processing in design.
[^hurlbert]: [[Hurlbert 1984 - Pseudoreplication and the Design of Ecological Field Experiments]], Hurlbert SH, *Ecological Monographs* 54(2):187-211: interspersion of treatments and randomization.
