---
aliases:
  - Confounder
  - Confounding Variable
  - Confounding Factor
  - Lurking Variable
  - Facteur de confusion
tags:
  - type/concept
  - domain/scientific-practice
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Causality]]"
  - "[[Controlled Experiment]]"
  - "[[Correlation]]"
  - "[[Observational Study]]"
  - "[[Hypothesis Testing]]"
related:
  - "[[Simpson's Paradox]]"
  - "[[Randomization]]"
  - "[[Randomized Block Design]]"
  - "[[Paired Design]]"
  - "[[Selection Bias]]"
  - "[[Batch Effect]]"
  - "[[Batch Effect Correction]]"
  - "[[Population Stratification]]"
  - "[[Linear Regression]]"
  - "[[Principal Component Analysis]]"
projects:
  - "[[05-sequence-search]]"
sources:
  - "[[Introductory Statistics (OpenStax)]]"
  - "[[Hernán 2004 - A Structural Approach to Selection Bias]]"
  - "[[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]]"
  - "[[Akey 2007 - On the Design and Analysis of Gene Expression Studies in Human Populations]]"
  - "[[Price 2006 - Principal Components Analysis Corrects for Stratification in Genome-Wide Association Studies]]"
  - "[[Experimental Design for Laboratory Biologists (Lazic)]]"
---

# Confounding

> [!abstract]
> A confounder is a third variable that travels with the treatment and also moves the outcome, so that its effect is mistaken for the treatment's: the cure is to break that link when the study is designed, because afterwards it can only be patched, and sometimes not at all.

## Definition

**Confounding** is the mixing of the effect of a treatment (or exposure) with the effect of another variable, the **confounder**, that is associated with the treatment and also affects the outcome. In structural terms, confounding is the bias that arises from a **common cause** of treatment and outcome; it is distinct from selection bias, which arises from conditioning on a common effect.[^hernan] Introductory texts call such variables, when nobody measured them, **lurking variables**: they cloud the comparison unless the treatment is isolated, which random assignment does.[^stat1]

In experimental design the word has a second, related meaning: two effects are **confounded** (aliased) when the design makes them impossible to estimate separately, such as treatment and processing batch when every treated sample was processed in batch 2.

## Why it matters

- **Batch confounded with biology.** Laboratory conditions, reagent lots, personnel and processing dates change measurements; when these batches line up with the biological groups, technical variation masquerades as biology.[^leek]
- **A real case.** A comparison of gene expression between HapMap cell lines of European and Asian ancestry reported widespread differences; Akey and colleagues pointed out that the arrays' processing dates were highly correlated with population, so the differences could reflect batch, and recommended balancing or randomizing the design with respect to processing.[^akey]
- **Ancestry in genetics.** When cases and controls differ in ancestry, every variant whose frequency differs between ancestral populations looks associated with the disease; adjusting for principal components of the genotypes limits these spurious associations ([[Population Stratification]], [[Genome-Wide Association Study]]).[^price]
- **Benchmarks.** In [[05-sequence-search]], timing method A on one machine and method B on another, or A always before B as caches warm up, confounds method with machine or order.

## Core (L2)

### The structure

```mermaid
flowchart LR
    subgraph C1["Causal confounding"]
        Z["Disease stage Z"] --> X["Treatment X"]
        Z --> Y["Outcome Y"]
        X -.->|"effect of interest"| Y
    end
    subgraph C2["Design confounding"]
        G["Group: tumour or normal"] -->|"experimenter's schedule"| B["Processing batch"]
        B --> E["Measured expression"]
        G -.->|"effect of interest"| E
    end
```

In both cases a path other than the effect of interest connects treatment and outcome, so their association is the effect plus a bias. [[Causality]] shows the decomposition of a naive difference into effect and bias; [[Simpson's Paradox]] shows that the bias can even reverse the sign.

### A confounder must do two things

1. **Be associated with the treatment** in the data at hand (more advanced tumours among treated patients; more treated samples in batch 2).
2. **Affect the outcome** through another route than the treatment (stage changes survival; batch shifts measured expression).

If either link is missing, the variable does not confound: a batch with no effect on expression is harmless, and a strong batch effect spread equally over both groups adds noise but no bias. This is what design exploits.

### Removing it by design

| Strategy | What it does | Handles | Cost |
|---|---|---|---|
| [[Randomization]] | chance decides who gets the treatment and in which order units are processed | known and **unknown** confounders, balanced on average[^stat1] | a given small experiment can still be unbalanced |
| Blocking, balancing ([[Randomized Block Design]]) | equal numbers of each group within each batch, day, lane or operator, then randomize within blocks | known nuisance factors[^lazic] | needs planning and a model with a block term |
| Restriction | hold the factor constant: one sex, one ancestry, one extraction kit | the restricted factor, completely | results apply only to that stratum |
| Matching ([[Paired Design]]) | compare each treated unit with a control equal on the factor (tumour and matched normal from one patient) | the matched factors | finding matches; a paired analysis |

**By analysis instead of design.** Stratifying or adding a measured confounder to a regression model ([[Linear Regression]]) removes its bias only if it was measured, measured well, and is a confounder rather than a mediator or a common effect ([[Causality]]). And when a nuisance factor is completely confounded with the treatment, no correction can recover the effect from those data.[^leek] Hence the learning-path rule: remove confounding by design, not by hope.

### Detecting it

- **Before** the experiment: list every factor that varies (day, kit, lot, operator, lane, cage, hospital) and write the processing plan as a table of group × factor counts. Any column with all samples of one group is a design error.
- **After**: cross-tabulate known covariates against groups, and colour a [[Principal Component Analysis|PCA]] plot by processing date as well as by condition, the exploratory check that reveals batch structure.[^leek]

## Advanced (L3)

**Partial confounding costs precision, not validity.** With batch in the model, an unbalanced design (5 treated and 1 control in batch 1) still gives an unbiased test, but the variance of the treatment estimate grows by $1 / (1 - r^2)$, where $r$ is the correlation between the group and batch columns (Exercise 3). Complete confounding is the limit $r = 1$: infinite variance, no estimate.

**Residual confounding.** Adjusting for a noisy proxy of a confounder removes only part of its bias (Exercise 5). Self-reported ancestry is a proxy for genetic ancestry; principal components of genome-wide genotypes describe it along continuous axes, which is why they became the standard covariates in association studies.[^price] Cell-type proportions estimated by deconvolution are another proxy, for bulk expression data.

**Which variables to adjust for** is a causal question. Adjusting for a variable that the treatment changes (a mediator) removes part of the real effect; adjusting for a common effect creates a spurious association ([[Selection Bias]], [[Causality]]). A causal diagram, drawn before the analysis, decides ([[Directed Acyclic Graph]]).

## Mathematical representation

Sample $i$ has a group indicator $g_i \in \{0, 1\}$ and a batch indicator $b_i \in \{0, 1\}$, and

$$y_i = \mu + \tau g_i + \beta b_i + \varepsilon_i, \qquad E[\varepsilon_i] = 0,$$

where $\tau$ is the treatment effect and $\beta$ the batch effect. Let $p_T$ and $p_C$ be the fractions of treated and control samples processed in batch 1. The naive difference in means has expectation

$$E[\bar y_T - \bar y_C] = \tau + \beta\,(p_T - p_C).$$

> [!tip] In plain words
> Each result is a base level, plus $\tau$ if the sample is treated, plus $\beta$ if it was processed in batch 1, plus noise. The indicators $g_i$ and $b_i$ work as switches: 1 turns the effect on, 0 turns it off.
>
> The comparison shows the treatment effect plus a share of the batch effect. If batch 1 holds 80 % of the treated samples and 30 % of the controls, half of the batch effect leaks into the result.

- **Bias** $= \beta \times$ **imbalance**: zero if $\beta = 0$ (the batch does nothing) or $p_T = p_C$ (the design is balanced), equal to $\beta$ under complete confounding ($p_T = 1$, $p_C = 0$).
- **Aliasing.** Under complete confounding the batch column of the design matrix $\mathbf{X} = [\mathbf{1}, \mathbf{g}, \mathbf{b}]$ equals the group column, so $\mathbf{X}$ has rank 2, $\mathbf{X}^\top \mathbf{X}$ is singular, and only $\tau + \beta$ is estimable.
- **Partial confounding.** With equal group sizes and equal batch sizes, $\operatorname{Var}(\hat\tau)$ with batch in the model equals the balanced variance times $1/(1 - r^2)$, with $r = \operatorname{cor}(\mathbf{g}, \mathbf{b})$.
- **Randomization.** If allocation is random, $p_T - p_C$ is a random variable with mean 0 for every potential confounder, measured or not: the bias averages out ([[Randomization]]).

## Computational representation

The bias formula by hand, for three ways of splitting 6 treated and 6 control samples over two batches, with a batch effect $\beta = 0.8$:

```python
def batch_bias(beta: float, treated_batches: list[int], control_batches: list[int]) -> float:
    """Expected bias of a difference in means when batch 1 adds beta to every sample it processes."""
    share = lambda batches: sum(b == 1 for b in batches) / len(batches)
    return beta * (share(treated_batches) - share(control_batches))

designs = {
    "confounded (all treated in batch 1)": ([1] * 6, [0] * 6),
    "partly confounded (4 versus 2)":       ([1, 1, 1, 1, 0, 0], [1, 1, 0, 0, 0, 0]),
    "balanced (3 and 3 in each batch)":     ([1, 1, 1, 0, 0, 0], [1, 1, 1, 0, 0, 0]),
}
for name, (treated, control) in designs.items():
    print(f"{name:37s} bias = {batch_bias(0.8, treated, control):+.3f}")
```

```text
confounded (all treated in batch 1)   bias = +0.800
partly confounded (4 versus 2)        bias = +0.267
balanced (3 and 3 in each batch)      bias = +0.000
```

The design matrices show why the confounded design cannot be repaired:

```python
import numpy as np
from scipy import stats

group = np.array([0] * 6 + [1] * 6)                        # 6 controls, then 6 treated
batch_confounded = group.copy()                            # batch 1 = the treated samples
batch_balanced = np.array([0, 0, 0, 1, 1, 1] * 2)          # 3 of each group per batch

def design_matrix(batch: np.ndarray) -> np.ndarray:
    """Columns: intercept, treatment, batch."""
    return np.column_stack([np.ones(12), group, batch])

for name, batch in (("confounded", batch_confounded), ("balanced", batch_balanced)):
    print(name, "rank", np.linalg.matrix_rank(design_matrix(batch)), "of 3 columns")
```

```text
confounded rank 2 of 3 columns
balanced rank 3 of 3 columns
```

Finally, 2,000 genes with **no** treatment effect, each with its own batch shift (standard deviation 1, the same as the noise), analysed by ordinary least squares:

```python
def ols_pvalues(X: np.ndarray, Y: np.ndarray, col: int) -> np.ndarray:
    """Two-sided p-values of coefficient `col` in an OLS fit of every column of Y on X."""
    n, k = X.shape
    xtx_inv = np.linalg.inv(X.T @ X)
    coef = xtx_inv @ X.T @ Y
    s2 = ((Y - X @ coef) ** 2).sum(axis=0) / (n - k)
    t = coef[col] / np.sqrt(s2 * xtx_inv[col, col])
    return 2 * stats.t.sf(np.abs(t), n - k)

def null_genes(batch: np.ndarray, n_genes: int, rng: np.random.Generator) -> np.ndarray:
    """Expression of genes with no treatment effect: a gene-specific batch shift plus noise."""
    shift = rng.normal(0.0, 1.0, n_genes)                  # batch effect of each gene
    return batch[:, None] * shift + rng.normal(0.0, 1.0, (12, n_genes))

rng = np.random.default_rng(2010)
Y = null_genes(batch_confounded, 2_000, rng)
p = ols_pvalues(design_matrix(batch_confounded)[:, :2], Y, 1)     # batch cannot be added
print(f"confounded, treatment only       : {np.mean(p < 0.05):.3f} of null genes at p < 0.05")
Y = null_genes(batch_balanced, 2_000, rng)
p = ols_pvalues(design_matrix(batch_balanced)[:, :2], Y, 1)
print(f"balanced, batch ignored          : {np.mean(p < 0.05):.3f}")
p = ols_pvalues(design_matrix(batch_balanced), Y, 1)
print(f"balanced, batch in the model     : {np.mean(p < 0.05):.3f}")
```

```text
confounded, treatment only       : 0.278 of null genes at p < 0.05
balanced, batch ignored          : 0.041
balanced, batch in the model     : 0.055
```

In the confounded design, more than a quarter of genes that the treatment does not touch come out "differentially expressed", and nothing in the data flags them. The balanced design is valid either way; modelling the batch removes its variance from the residuals and restores the nominal 5 % (ignoring it is conservative, and so loses power). [[Randomization]] simulates the third option, a random processing order.

## Worked example

> [!example] Planning extraction for a tumour versus normal RNA-seq study (invented)
> 12 tumours and 12 matched normal tissues; RNA extraction takes 4 days (6 samples a day); two technicians; two sequencing lanes.
> 1. **List the nuisance factors**: day (4 levels), technician (2), lane (2), and the patient (12, since tumour and normal come in pairs).
> 2. **Use the pairing.** Process each patient's tumour and normal together, same day, same technician, same lane: patient-level factors then cancel in the paired comparison ([[Paired Design]]).
> 3. **Balance the rest.** Put 3 patients (6 samples) on each day, and give each technician 2 days; each lane gets 6 complete pairs.
> 4. **Randomize what is left**: which patients go on which day, and the tube order within a day, using a recorded seed ([[Randomization]]).
> 5. **Check the plan table.** Every day, technician and lane holds equal numbers of tumour and normal samples: group is not aliased with any factor, and the model can include day and lane terms.
>
> The rejected alternative, "tumours on days 1 and 2, normals on days 3 and 4 because the tumour bank delivers first", would make day and condition inseparable.

## Common misconceptions

> [!warning] "We can correct for the batch afterwards"
> Only if each batch contains both groups: [[Batch Effect Correction]] estimates batch effects from samples of the same group processed in different batches. When batch and condition coincide there are none, and the data contain no information to separate them, whatever the software.[^leek]

> [!warning] "Adjusting for every available covariate is the safe choice"
> Adjusting for a mediator or a common effect introduces bias; adjusting for a noisy proxy leaves residual confounding. Choose adjustment variables from a causal diagram ([[Causality]]).

> [!warning] "No significant difference in age between groups, so age is not a confounder"
> Confounding is about the size of the imbalance and of the confounder's effect, not about the p-value of a baseline test. A non-significant imbalance in a strong prognostic factor can still bias the comparison; balancing or adjusting by design is the remedy.

> [!warning] "Randomization guarantees balanced groups"
> It guarantees balance on average and makes the remaining imbalance a chance quantity that the test accounts for; in one small experiment, groups can still differ. Block on factors that are known to matter.

## Exercises

> [!question] Exercise 1 (L2)
> For each study, name the confounder and a design that removes it: (a) all tumour RNA extracted with kit A, all normal RNA with kit B; (b) all drug-treated mice in one cage, all controls in another; (c) GWAS cases recruited in one country, controls in another; (d) treated libraries sequenced at 40 million reads, controls at 15 million.

> [!success]- Solution
> (a) Extraction kit: use one kit for all samples (restriction), or balance kits across groups. (b) Cage (shared microbiota, temperature, fighting): several cages per group, and the cage becomes the experimental unit ([[Experimental Unit]]). (c) Ancestry and recruitment site: recruit cases and controls from the same population, and adjust for genetic principal components.[^price] (d) Sequencing depth: pool all libraries and sequence them together, so depth is independent of group; normalization helps but does not remove depth-dependent detection.

> [!question] Exercise 2 (L2)
> 4 of 6 treated samples and 2 of 6 controls are processed in batch 1, which adds 0.8 units to every sample. With no treatment effect, what is the expected naive difference in means?

> [!success]- Solution
> $\beta (p_T - p_C) = 0.8 \times (4/6 - 2/6) = 0.267$, the value printed by `batch_bias` for the partly confounded design. The naive difference estimates a "treatment effect" of 0.27 that is entirely batch.

> [!question] Exercise 3 (L3, Python)
> With batch in the model, compute the variance inflation of the treatment estimate and the false-positive rate on null genes when $k = 3, 4, 5$ of the 6 treated samples are in batch 1 (and $6 - k$ controls, so batches keep 6 samples). Compare with $1/(1 - r^2)$.

> [!success]- Solution
> ```python
> for k in (3, 4, 5):
>     treated_batch = np.array([1] * k + [0] * (6 - k))
>     control_batch = np.array([1] * (6 - k) + [0] * k)
>     X = design_matrix(np.concatenate([control_batch, treated_batch]))
>     inflation = np.linalg.inv(X.T @ X)[1, 1] / (1 / 6 + 1 / 6)
>     p = ols_pvalues(X, null_genes(X[:, 2], 2_000, rng), 1)
>     print(f"{k} of 6 treated in batch 1: variance x {inflation:.2f}, false-positive rate {np.mean(p < 0.05):.3f}")
> ```
>
> ```text
> 3 of 6 treated in batch 1: variance x 1.00, false-positive rate 0.053
> 4 of 6 treated in batch 1: variance x 1.12, false-positive rate 0.058
> 5 of 6 treated in batch 1: variance x 1.80, false-positive rate 0.052
> ```
>
> Here $r = (2k - 6)/6$: $r = 1/3$ gives $1/(1 - 1/9) = 1.125$ and $r = 2/3$ gives $1/(1 - 4/9) = 1.8$. The adjusted test stays valid (about 5 %), but a 5-versus-1 split costs as much precision as losing 44 % of the samples. At $k = 6$ the matrix is singular.

> [!question] Exercise 4 (L3)
> A drug kills a fraction of one cell type in a tissue; bulk RNA-seq of treated and control tissues shows hundreds of genes down. A colleague proposes to adjust for estimated cell-type proportions "to remove confounding". Is composition a confounder here? What does adjustment estimate?

> [!success]- Solution
> Composition is changed **by** the drug: it is a mediator (drug → composition → bulk expression), not a common cause. Adjusting for it removes the part of the effect that acts through cell loss and estimates the effect on expression within cells, at fixed composition. Both questions are legitimate, but they are different; neither is "the unconfounded effect". If instead composition differed between groups before treatment (for example, by biopsy site), it would be a confounder ([[Causality]]).

> [!question] Exercise 5 (L3, Python)
> A confounder $Z$ drives both exposure $X = Z + U$ and outcome $Y = Z + E$ ($U$, $E$, $Z$ independent standard normal; $X$ has no effect). Regress $Y$ on $X$ and on a noisy proxy $Z^* = Z + V$, $V \sim \mathcal{N}(0, s^2)$, for $s = 0, 0.5, 1, 2$.

> [!success]- Solution
> ```python
> rng5 = np.random.default_rng(5)
> n = 100_000
> z = rng5.normal(size=n)                                    # true confounder (e.g. ancestry)
> x = z + rng5.normal(size=n)                                # exposure driven by z
> y = z + rng5.normal(size=n)                                # outcome driven by z only: no effect of x
> for noise_sd in (0.0, 0.5, 1.0, 2.0):
>     z_measured = z + rng5.normal(0.0, noise_sd, n)         # a noisy proxy of the confounder
>     X5 = np.column_stack([np.ones(n), x, z_measured])
>     coef = np.linalg.lstsq(X5, y, rcond=None)[0]
>     print(f"proxy noise SD {noise_sd:.1f}: estimated effect of x = {coef[1]:+.3f}")
> ```
>
> ```text
> proxy noise SD 0.0: estimated effect of x = +0.001
> proxy noise SD 0.5: estimated effect of x = +0.166
> proxy noise SD 1.0: estimated effect of x = +0.333
> proxy noise SD 2.0: estimated effect of x = +0.440
> ```
>
> Solving the normal equations gives a coefficient $s^2 / (1 + 2s^2)$ for $X$: 0.167, 0.333, 0.444, as simulated. Without adjustment it would be 0.5. A poorly measured confounder leaves most of its bias behind, which is why design beats adjustment.

## Mastery checklist

- [ ] 1 Recognized: I can define a confounder by its two links (to treatment and to outcome) and give a batch and an ancestry example.
- [ ] 2 Understood: I can explain why randomization, blocking, restriction and matching remove confounding, and why complete confounding cannot be corrected.
- [ ] 3 Practiced: I can compute the bias of an unbalanced design, show the rank deficiency of a confounded design matrix and simulate its false positives.
- [ ] 4 Applied: I wrote the group × factor table of a real or Lab study (or a benchmark in [[05-sequence-search]]) and checked a dataset with PCA coloured by batch.
- [ ] 5 Explained: I can teach the difference between confounders, mediators and colliders, residual confounding, and the cost of partial confounding.

## References

[^stat1]: [[Introductory Statistics (OpenStax)]], 2nd ed., ch. 1 "Sampling and Data", experimental design (random assignment, lurking variables).
[^hernan]: [[Hernán 2004 - A Structural Approach to Selection Bias]], Hernán MA, Hernández-Díaz S, Robins JM, *Epidemiology* 15(5):615-625: confounding as bias from common causes, selection bias as bias from conditioning on common effects.
[^leek]: [[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]], Leek JT et al., *Nature Reviews Genetics* 11(10):733-739.
[^akey]: [[Akey 2007 - On the Design and Analysis of Gene Expression Studies in Human Populations]], Akey JM, Biswas S, Leek JT, Storey JD, *Nature Genetics* 39(7):807-808.
[^price]: [[Price 2006 - Principal Components Analysis Corrects for Stratification in Genome-Wide Association Studies]], Price AL et al., *Nature Genetics* 38(8):904-909.
[^lazic]: [[Experimental Design for Laboratory Biologists (Lazic)]], material on controlling biological and technical sources of bias, and on common designs.
