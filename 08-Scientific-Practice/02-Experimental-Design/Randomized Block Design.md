---
aliases:
  - RCBD
  - Randomized Complete Block Design
  - Blocking
  - Block Design
  - Plan en blocs aléatoires complets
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
  - "[[Confounding]]"
  - "[[Analysis of Variance]]"
  - "[[Variance]]"
related:
  - "[[Paired Design]]"
  - "[[Pilot Study]]"
  - "[[Factorial Design]]"
  - "[[Batch Effect]]"
  - "[[Sequencing Experiment Design]]"
  - "[[Design Matrix]]"
  - "[[Linear Mixed Model]]"
  - "[[Statistical Power]]"
  - "[[Pseudoreplication]]"
  - "[[Bioinformatics Tool Benchmarking]]"
projects:
  - "[[05-sequence-search]]"
  - "[[07-evolution-simulator]]"
sources:
  - "[[Experimental Design for Laboratory Biologists (Lazic)]]"
  - "[[The Design of Experiments (Fisher)]]"
  - "[[Krzywinski 2014 - Analysis of Variance and Blocking]]"
  - "[[Krzywinski 2014 - Designing Comparative Experiments]]"
  - "[[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]]"
  - "[[Law 2020 - A Guide to Creating Design Matrices for Gene Expression Experiments]]"
---

# Randomized Block Design

> [!abstract]
> Group the experimental units by a known source of nuisance variation (day, operator, flow cell), give every treatment to each group, and randomize within groups: the nuisance variation then cancels out of every treatment comparison instead of drowning it.

## Definition

A **randomized complete block design** (RCBD) groups the [[Experimental Unit|experimental units]] into **blocks** of units that are alike with respect to a known nuisance factor, assigns every treatment once in each block, and allocates treatments to units at random within each block. The analysis includes the block as a term, so that block-to-block variation is removed from the error against which treatments are judged.[^lazic][^krzb] Blocking (Fisher's "local control") is, with [[Randomization]] and replication, one of the three principles of experimental design set out by Fisher.[^fisher]

## Why it matters

- **Lab reality has nuisance factors.** Samples are processed on different days, by different people, with different reagent lots, on different plates, lanes or flow cells. Each can shift measurements as much as the biology does.
- **Batch effects are the omics version.** Processing batches affect high-throughput measurements widely, and they become uninterpretable when they line up with the biological groups; balanced processing and randomization prevent this ([[Batch Effect]], [[Sequencing Experiment Design]]).[^leek]
- **The model follows the design.** A blocked experiment is analysed with a block term: `~ batch + condition` in a differential expression design matrix ([[Design Matrix]]).[^law] The design must make that matrix estimable (Exercise 4).
- **Benchmarks and simulations.** Running every tool on the same datasets, or every parameter setting with the same random seeds, makes dataset or seed a block: tools are compared within datasets ([[Bioinformatics Tool Benchmarking]], [[05-sequence-search]], [[07-evolution-simulator]]).

## Core (L2)

### Three ways to handle a nuisance factor

| Strategy | What you do | Price |
|---|---|---|
| Hold constant | everything on one day, by one person | conclusions limited to that day; often impossible |
| Randomize over it | allocate treatments ignoring the factor | its variation stays in the error; chance imbalance ([[Confounding]]) |
| **Block** on it | every treatment in every level of the factor, random order inside | a block term in the model, $b - 1$ degrees of freedom |

### Building one

Twelve cell cultures, three treatments (ctrl, drugA, drugB), four processing days of three cultures each. In a **completely randomized design** (CRD) the twelve units are shuffled over the twelve slots; in an RCBD each day is a block that receives one culture of each treatment, in random order.

![[randomized-block-vs-completely-randomized.svg]]

The completely randomized allocation above is not a mistake, it is chance: only $(3!)^4 = 1296$ of the $12!/(4!)^3 = 34{,}650$ equally likely CRD allocations put each treatment once on each day, so a CRD is balanced over days 3.7 % of the time (code below). Blocking makes balance certain, and randomization within days still protects against what blocking does not control (order of processing, position in the incubator).

### Why it works

The difference between two treatment means in an RCBD compares cultures processed on the same days, so every day effect enters both means once and cancels. Only the within-day noise remains. Krzywinski and Altman describe blocking as removing as much variability as possible so that treatment differences stand out.[^krzb] A [[Paired Design]] is the special case of two treatments and blocks of size two: the paired t-test is the everyday example of blocking.[^krzb][^krzd]

### Analyse as you designed

The analysis is a two-way [[Analysis of Variance]] without interaction: treatment and block. The block term moves day-to-day variation out of the residual mean square. Forgetting it puts that variation back into the residual, while the treatment means stay free of it: the test becomes conservative and loses most of its power (simulation below).

> [!tip] Mnemonic
> Block what you can name and control; randomize what you cannot.

## Advanced (L3)

### Fixed or random blocks

Days, donors or plates are usually a sample of possible blocks: their effects are random draws with variance $\sigma_b^2$, which is how a [[Linear Mixed Model]] treats them. In a complete, balanced RCBD every treatment contrast is computed within blocks, so the treatment $F$ test is the same whether blocks are called fixed or random. The distinction matters when units are missing or blocks are incomplete: a mixed model then also uses the information between blocks.

### Incomplete blocks

When a block holds $k < t$ units (a litter smaller than the number of doses, a run with fewer slots than conditions), each block receives only a subset of treatments. A natural requirement is that every pair of treatments meets in the same number $\lambda$ of blocks, so that every comparison has the same precision. Counting units gives $bk = tr$ (with $r$ the number of replicates per treatment); counting, for one treatment, its partners in the $r$ blocks that contain it gives $r(k - 1) = \lambda(t - 1)$. With $t = 3$ treatments in blocks of $k = 2$, the three possible pairs used once each give $b = 3$, $r = 2$, $\lambda = 1$.

### Lanes, flow cells and library batches

In sequencing, the library-preparation batch, the lane and the flow cell are natural blocks. Putting every condition in every batch and multiplexing every condition on every lane makes `condition` and `batch` separately estimable; putting each condition in its own batch makes them inseparable, and no correction method can recover the biology ([[Batch Effect]], [[Batch Effect Correction]]).[^leek] Exercise 4 shows the second case as a rank-deficient [[Design Matrix]].

## Mathematical representation

For treatment $i = 1, \dots, t$ in block $j = 1, \dots, b$, one unit each:

$$y_{ij} = \mu + \tau_i + \beta_j + \varepsilon_{ij}, \qquad \sum_i \tau_i = \sum_j \beta_j = 0, \qquad \varepsilon_{ij} \sim \mathcal N(0, \sigma^2) \text{ independent},$$

with $\mu$ the grand mean, $\tau_i$ the treatment effects, $\beta_j$ the block effects. Estimates are $\hat\tau_i = \bar y_{i\cdot} - \bar y_{\cdot\cdot}$ and $\hat\beta_j = \bar y_{\cdot j} - \bar y_{\cdot\cdot}$, and the total sum of squares splits into three parts:

$$\underbrace{\sum_{ij}(y_{ij} - \bar y_{\cdot\cdot})^2}_{\text{SST}} = \underbrace{b\sum_i(\bar y_{i\cdot} - \bar y_{\cdot\cdot})^2}_{\text{SS}_\text{treat},\ t-1} + \underbrace{t\sum_j(\bar y_{\cdot j} - \bar y_{\cdot\cdot})^2}_{\text{SS}_\text{block},\ b-1} + \underbrace{\sum_{ij}(y_{ij} - \bar y_{i\cdot} - \bar y_{\cdot j} + \bar y_{\cdot\cdot})^2}_{\text{SS}_\text{res},\ (t-1)(b-1)}$$

> [!tip] In plain words
> Each result is the overall mean, plus the effect of its treatment, plus the effect of its block, plus noise. The effects are counted above or below the mean, which is why each set adds up to zero.
>
> The total spread of the data splits exactly into three piles: differences between treatments, differences between blocks, and what is left. Setting the block pile aside keeps it from being counted as noise when the treatments are compared.

The treatment test is $F = \dfrac{\text{SS}_\text{treat}/(t-1)}{\text{SS}_\text{res}/[(t-1)(b-1)]}$ on $(t - 1, (t-1)(b-1))$ degrees of freedom ([[F-Distribution]]). Dropping the block term merges $\text{SS}_\text{block}$ into the residual, on $t(b-1)$ degrees of freedom.

**Precision.** $\bar y_{i\cdot} - \bar y_{k\cdot} = \tau_i - \tau_k + \bar\varepsilon_{i\cdot} - \bar\varepsilon_{k\cdot}$: the $\beta_j$ cancel and $\operatorname{Var} = 2\sigma^2/b$. If day effects are random with variance $\sigma_b^2$ and treatments ignore days (CRD), each unit carries noise of variance $\sigma^2 + \sigma_b^2$, and the variance of the same difference is about $2(\sigma^2 + \sigma_b^2)/b$. The ratio $1 + \sigma_b^2/\sigma^2 = 1/(1 - \rho)$, with $\rho = \sigma_b^2/(\sigma_b^2 + \sigma^2)$ the intraclass correlation, is the gain from blocking.

## Computational representation

Randomization lists use only the standard library:

```python
import math
import random

def rcbd_layout(treatments, blocks, seed):
    """Randomized complete blocks: every treatment once per block, order shuffled within each block."""
    rng = random.Random(seed)
    layout = {}
    for block in blocks:
        order = list(treatments)
        rng.shuffle(order)
        layout[block] = order
    return layout

def crd_layout(treatments, blocks, seed):
    """Completely randomized design: shuffle all units over all slots, ignoring blocks."""
    rng = random.Random(seed)
    units = [t for t in treatments for _ in blocks]
    rng.shuffle(units)
    k = len(treatments)
    return {b: units[i * k:(i + 1) * k] for i, b in enumerate(blocks)}

TREATMENTS = ["ctrl", "drugA", "drugB"]
DAYS = ["day1", "day2", "day3", "day4"]
for name, make in (("RCBD", rcbd_layout), ("CRD", crd_layout)):
    print(name)
    for day, order in make(TREATMENTS, DAYS, seed=2).items():
        print(" ", day, order)

# How often does a completely randomized design happen to be balanced over days?
t, b = len(TREATMENTS), len(DAYS)
balanced = math.factorial(t) ** b
total = math.factorial(t * b) // math.factorial(b) ** t
print(f"P(CRD balanced) = {balanced}/{total} = {balanced / total:.4f}")
```

```text
RCBD
  day1 ['drugA', 'drugB', 'ctrl']
  day2 ['drugB', 'drugA', 'ctrl']
  day3 ['drugB', 'drugA', 'ctrl']
  day4 ['drugB', 'ctrl', 'drugA']
CRD
  day1 ['drugB', 'drugB', 'ctrl']
  day2 ['drugA', 'drugA', 'drugA']
  day3 ['drugB', 'ctrl', 'drugA']
  day4 ['drugB', 'ctrl', 'ctrl']
P(CRD balanced) = 1296/34650 = 0.0374
```

The analysis, with and without the block term (NumPy and SciPy, since the sums of squares are array operations):

```python
import numpy as np
from scipy import stats

def rcbd_anova(y):
    """Two-way ANOVA without interaction for a t x b table (rows treatments, columns blocks)."""
    t, b = y.shape
    grand = y.mean()
    ss_treat = b * ((y.mean(axis=1) - grand) ** 2).sum()
    ss_block = t * ((y.mean(axis=0) - grand) ** 2).sum()
    ss_total = ((y - grand) ** 2).sum()
    ss_res = ss_total - ss_treat - ss_block
    df_treat, df_block, df_res = t - 1, b - 1, (t - 1) * (b - 1)
    f = (ss_treat / df_treat) / (ss_res / df_res)
    return {"SS_treat": ss_treat, "SS_block": ss_block, "SS_res": ss_res,
            "df_res": df_res, "F": f, "p": stats.f.sf(f, df_treat, df_res)}

def oneway_anova(y):
    """The same table analysed as if the blocks did not exist (block variation stays in the residual)."""
    t, b = y.shape
    grand = y.mean()
    ss_treat = b * ((y.mean(axis=1) - grand) ** 2).sum()
    ss_res = ((y - y.mean(axis=1, keepdims=True)) ** 2).sum()
    df_treat, df_res = t - 1, t * (b - 1)
    f = (ss_treat / df_treat) / (ss_res / df_res)
    return {"SS_treat": ss_treat, "SS_res": ss_res, "df_res": df_res,
            "F": f, "p": stats.f.sf(f, df_treat, df_res)}

# Log2 reporter expression, 3 treatments x 4 days (invented)
y = np.array([[6.0, 7.3, 5.3, 6.4],    # ctrl
              [6.6, 7.4, 5.5, 7.0],    # drugA
              [6.7, 8.3, 6.2, 7.0]])   # drugB
for name, res in (("blocked", rcbd_anova(y)), ("one-way", oneway_anova(y))):
    print(name, {k: round(float(v), 4) if k != "p" else f"{v:.2g}" for k, v in res.items()})
```

```text
blocked {'SS_treat': 1.2817, 'SS_block': 6.2092, 'SS_res': 0.2983, 'df_res': 6.0, 'F': 12.8883, 'p': '0.0067'}
one-way {'SS_treat': 1.2817, 'SS_res': 6.5075, 'df_res': 9.0, 'F': 0.8863, 'p': '0.45'}
```

Power by simulation: treatment effects 0, 0.4 and 0.8, residual SD 0.4, four days, 20,000 experiments per setting.

```python
def simulate_power(effects, n_blocks, sd_block, sd_res, n_sim=20_000, alpha=0.05, seed=1):
    """Power of the treatment F test: blocked design analysed with and without the block term,
    and a completely randomized design (same units, allocation ignoring days) analysed one-way."""
    rng = np.random.default_rng(seed)
    t, b = len(effects), n_blocks
    tau = np.asarray(effects)[None, :, None]
    beta = rng.normal(0, sd_block, size=(n_sim, 1, b))          # day effects
    eps = rng.normal(0, sd_res, size=(n_sim, t, b))
    y = tau + beta + eps                                        # RCBD: each day holds every treatment
    # CRD: the t*b units (t per day) are shuffled over treatments without regard to day
    day_of_slot = np.repeat(np.arange(b), t)
    perm = np.argsort(rng.random((n_sim, t * b)), axis=1)
    days = day_of_slot[perm]                                    # day of each unit, per experiment
    day_effect = np.take_along_axis(beta[:, 0, :], days, axis=1).reshape(n_sim, t, b)
    y_crd = tau + day_effect + eps

    def f_tests(y, blocked):
        grand = y.mean(axis=(1, 2), keepdims=True)
        ss_treat = b * ((y.mean(axis=2, keepdims=True) - grand) ** 2).sum(axis=(1, 2))
        ss_within = ((y - y.mean(axis=2, keepdims=True)) ** 2).sum(axis=(1, 2))
        if blocked:
            ss_block = t * ((y.mean(axis=1, keepdims=True) - grand) ** 2).sum(axis=(1, 2))
            ss_res, df_res = ss_within - ss_block, (t - 1) * (b - 1)
        else:
            ss_res, df_res = ss_within, t * (b - 1)
        f = (ss_treat / (t - 1)) / (ss_res / df_res)
        return (stats.f.sf(f, t - 1, df_res) < alpha).mean()

    return {"RCBD, block in model": f_tests(y, True),
            "RCBD, block ignored": f_tests(y, False),
            "CRD, one-way": f_tests(y_crd, False)}

for sd_block in (0.0, 0.5, 1.0):
    res = simulate_power(effects=(0.0, 0.4, 0.8), n_blocks=4, sd_block=sd_block, sd_res=0.4)
    print(f"sd_block={sd_block}:", {k: round(float(v), 3) for k, v in res.items()})
```

```text
sd_block=0.0: {'RCBD, block in model': 0.489, 'RCBD, block ignored': 0.56, 'CRD, one-way': 0.56}
sd_block=0.5: {'RCBD, block in model': 0.489, 'RCBD, block ignored': 0.191, 'CRD, one-way': 0.311}
sd_block=1.0: {'RCBD, block in model': 0.489, 'RCBD, block ignored': 0.047, 'CRD, one-way': 0.168}
```

Three lessons. The blocked analysis has the same power whatever the day effects (with a common seed they cancel exactly). Without day effects, blocking costs power (0.489 against 0.56): three degrees of freedom are spent on a block that explains nothing.[^krzb] With strong day effects, the completely randomized design falls to 0.168, and the blocked experiment analysed without its block term to 0.047, below $\alpha$ despite a true effect: its residual contains the day variance while its treatment means do not, so $F$ is too small.

## Worked example

> [!example] Reporter expression over four days (invented data)
> Log2 expression of a reporter in cultures treated with ctrl, drugA or drugB, one culture of each per day (table in the code above).
>
> 1. **Means.** Treatments: 6.25, 6.63, 7.05. Days: 6.43, 7.67, 5.67, 6.80. The days spread over 2 log2 units, the treatments over 0.8.
> 2. **Blocked ANOVA.** $\text{SS}_\text{treat} = 1.282$ on 2 df, $\text{SS}_\text{block} = 6.209$ on 3 df, $\text{SS}_\text{res} = 0.298$ on 6 df. $\text{MS}_\text{res} = 0.050$, $F = 0.641/0.050 = 12.9$, $p = 0.0067$.
> 3. **Same data, one-way.** The residual is $6.209 + 0.298 = 6.508$ on $3 + 6 = 9$ df: $\text{MS}_\text{res} = 0.723$, $F = 0.89$, $p = 0.45$.
> 4. **Standard error of a treatment difference**, $\sqrt{2\,\text{MS}_\text{res}/b}$: 0.16 with blocks, 0.60 without. The drugB versus ctrl difference (0.80) is 5 standard errors in one analysis and 1.3 in the other.
> 5. **Reading.** Same twelve numbers, opposite conclusions: the day effect is real and large, and only the analysis that matches the design removes it.

## Common misconceptions

> [!warning] "The blocks are my replicates"
> The block is a nuisance factor; the replicate is still the [[Experimental Unit]] that receives a treatment (one culture per treatment per day). Measuring the same culture three times inside a block adds [[Technical Replicate|technical replicates]], not units ([[Pseudoreplication]]).

> [!warning] "Blocking always increases power"
> A block term costs $b - 1$ degrees of freedom. If the factor barely affects the response, the blocked test is slightly less powerful (0.489 against 0.56 above).[^krzb] Block on factors that you expect to matter.

> [!warning] "Once the design is blocked, randomization is optional"
> Blocking controls the named factor only. The order of processing within a day, the well position or the operator's fatigue still need [[Randomization]] inside each block.

> [!warning] "I can add the batch to the model later, whatever the design"
> A block term can only remove variation if every treatment appears in every block. If each condition went through its own batch, batch and condition are [[Confounding|confounded]] and the model cannot be fitted (Exercise 4); if allocation was merely unbalanced, adjustment works but with less precision.

## Exercises

> [!question] Exercise 1 (L2)
> An RNA-seq study compares three genotypes (WT, KO1, KO2) with four biological replicates each. The lab can prepare three libraries per day. Propose a design, write its model, and say what goes wrong if all WT libraries are prepared on day 1, all KO1 on day 2, and so on.

> [!success]- Solution
> Four days, each a block holding one WT, one KO1 and one KO2 sample, with the order of preparation shuffled within each day (`rcbd_layout(["WT", "KO1", "KO2"], ["d1", "d2", "d3", "d4"], seed)`). Model: `~ day + genotype`, residual df $(3-1)(4-1) = 6$. In the one-genotype-per-day plan, the day and genotype columns are identical: any difference between genotypes could be a library-preparation day effect ([[Confounding]], [[Batch Effect]]).

> [!question] Exercise 2 (L2)
> An RCBD with $t = 4$ treatments and $b = 5$ blocks gives $\text{SS}_\text{treat} = 6$, $\text{SS}_\text{block} = 20$, $\text{SS}_\text{res} = 6$. Give the degrees of freedom and the $F$ statistic, then redo the analysis ignoring blocks. The 5 % critical values are $F_{3,12} = 3.49$ and $F_{3,16} = 3.24$.

> [!success]- Solution
> Blocked: df 3, 4 and 12. $F = (6/3)/(6/12) = 4.0 > 3.49$, significant ($p = 0.035$). One-way: residual $20 + 6 = 26$ on $4 + 12 = 16$ df, $F = 2/(26/16) = 1.23 < 3.24$ ($p = 0.33$). The block absorbed 20 of the 26 units of unexplained variation.

> [!question] Exercise 3 (L3, Python)
> Using `simulate_power` from the code above, find how many days are needed for 80 % power with day SD 1, residual SD 0.4 and effects (0, 0.4, 0.8). Compare with the completely randomized design.

> [!success]- Solution
> ```python
> for n_blocks in (6, 7, 8):
>     res = simulate_power(effects=(0.0, 0.4, 0.8), n_blocks=n_blocks, sd_block=1.0, sd_res=0.4)
>     print(n_blocks, {k: round(float(v), 3) for k, v in res.items()})
> # 6 {'RCBD, block in model': 0.759, 'RCBD, block ignored': 0.053, 'CRD, one-way': 0.213}
> # 7 {'RCBD, block in model': 0.85, 'RCBD, block ignored': 0.06, 'CRD, one-way': 0.244}
> # 8 {'RCBD, block in model': 0.903, 'RCBD, block ignored': 0.073, 'CRD, one-way': 0.27}
> ```
>
> Seven days (21 cultures) give 85 % power with blocking. The completely randomized design reaches only 24 % with the same cultures: its noise variance is $0.4^2 + 1^2 = 1.16$ against $0.16$, a factor 7.25, so it would need roughly seven times more cultures.

> [!question] Exercise 4 (L3, Python)
> Eight samples, four ctrl and four drug, are processed in two batches. Build the design matrix of `~ condition + batch` for (a) batch 1 = all ctrl, batch 2 = all drug, and (b) two ctrl and two drug in each batch. Compute its rank and interpret.

> [!success]- Solution
> ```python
> def design_matrix(conditions, batches):
>     """Intercept + dummy columns for condition and batch (first level of each = reference)."""
>     lc, lb = sorted(set(conditions)), sorted(set(batches))
>     return np.array([[1.0] + [float(c == l) for l in lc[1:]] + [float(b == l) for l in lb[1:]]
>                      for c, b in zip(conditions, batches)])
>
> cond = ["ctrl"] * 4 + ["drug"] * 4
> for name, batch in (("confounded", ["b1"] * 4 + ["b2"] * 4), ("blocked", ["b1", "b1", "b2", "b2"] * 2)):
>     X = design_matrix(cond, batch)
>     print(name, "columns", X.shape[1], "rank", np.linalg.matrix_rank(X))
> # confounded columns 3 rank 2
> # blocked columns 3 rank 3
> ```
>
> In (a) the drug and batch columns are identical: the matrix has 3 columns but rank 2, so the drug effect and the batch effect cannot be separated by any method ([[Design Matrix]]). In (b) each batch is a complete block and both effects are estimable.

## Mastery checklist

- [ ] 1 Recognized: I can say what a block, a nuisance factor and a randomized complete block design are.
- [ ] 2 Understood: I can explain why block effects cancel from treatment differences and why the analysis must include the block term.
- [ ] 3 Practiced: I can generate an RCBD randomization list, compute the blocked ANOVA by hand and in Python, and simulate its power.
- [ ] 4 Applied: I block the datasets or seeds of a benchmark in [[05-sequence-search]] or [[07-evolution-simulator]], or the library batches and lanes of a sequencing plan, and analyse within blocks.
- [ ] 5 Explained: I can teach when blocking costs power, how incomplete blocks and random blocks are handled, and why a confounded batch cannot be corrected.

## References

[^lazic]: [[Experimental Design for Laboratory Biologists (Lazic)]], common designs, including the randomized block design, and their analysis.
[^fisher]: [[The Design of Experiments (Fisher)]], randomization, replication and local control (blocking) as principles of design.
[^krzb]: [[Krzywinski 2014 - Analysis of Variance and Blocking]], *Nature Methods* 11:699-700: blocking in ANOVA, the paired t-test as blocking, and the degrees of freedom spent on blocks.
[^krzd]: [[Krzywinski 2014 - Designing Comparative Experiments]], *Nature Methods* 11:597-598: the paired t-test implements blocking.
[^leek]: [[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]], *Nature Reviews Genetics*: batch effects, their confounding with outcomes, and balanced processing and randomization as prevention.
[^law]: [[Law 2020 - A Guide to Creating Design Matrices for Gene Expression Experiments]], design matrices with several explanatory variables.
