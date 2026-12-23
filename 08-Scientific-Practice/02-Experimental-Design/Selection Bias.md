---
aliases:
  - Sampling Bias
  - Ascertainment Bias
  - Berkson's Bias
  - Collider Bias
  - Biais de sélection
tags:
  - type/concept
  - domain/scientific-practice
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Sampling]]"
  - "[[Causality]]"
  - "[[Conditional Probability]]"
  - "[[Observational Study]]"
related:
  - "[[Confounding]]"
  - "[[Randomization]]"
  - "[[Blinding]]"
  - "[[Cross-Validation]]"
  - "[[Data Leakage]]"
  - "[[Genome-Wide Association Study]]"
  - "[[Multiple Testing Correction]]"
  - "[[Randomized Controlled Trial]]"
projects: []
sources:
  - "[[Introductory Statistics (OpenStax)]]"
  - "[[Hernán 2004 - A Structural Approach to Selection Bias]]"
  - "[[Popejoy 2016 - Genomics Is Failing on Diversity]]"
  - "[[Young 2010 - Gene Ontology Analysis for RNA-Seq - Accounting for Selection Bias]]"
  - "[[Ambroise 2002 - Selection Bias in Gene Extraction on the Basis of Microarray Gene-Expression Data]]"
---

# Selection Bias

> [!abstract]
> Selection bias is the distortion that appears when the samples that reach the analysis were chosen, recruited or filtered by a mechanism related to what is being studied: the data then describe the selected group, not the population, and can even show associations that do not exist.

## Definition

**Selection bias** is a systematic error caused by the way units enter (or stay in) the analysed data: recruitment, participation, survival, follow-up, quality filtering. When some members of the population are less likely to be chosen than others, the sample statistics are biased, and the bias does not shrink with sample size.[^stat1] In the structural classification of Hernán, Hernández-Díaz and Robins, selection bias is the bias that results from **conditioning on a common effect** of exposure and outcome (or of their causes), whereas confounding results from their **common causes**.[^hernan]

> [!info] Two uses of the term
> In the potential-outcomes decomposition of [[Causality]], "selection bias" names the initial difference between treated and untreated groups, that is, selection **into treatment**. In the structural vocabulary used here, that is [[Confounding]]; selection bias is selection **into the data**. Check which meaning a text uses.

## Why it matters

- **Who is in the cohort.** In 2016 about 81 % of participants in genome-wide association studies were of European descent; because allele frequencies, effect sizes and linkage patterns differ between populations, findings and risk scores built on one ancestry transfer poorly to others ([[Genome-Wide Association Study]], [[Sampling]]).[^popejoy]
- **Filters are selections.** Every exclusion rule (RNA integrity threshold, minimum reads per cell, maximum mitochondrial fraction, removal of failed arrays) decides which population the result describes. If passing the filter depends on both the condition and the outcome, associations are distorted.
- **Gene lists are selections.** Differential expression is detected more easily in long and highly expressed transcripts, so standard Gene Ontology tests on RNA-seq results are biased toward categories of long genes; GOseq corrects by weighting each gene by its probability of selection.[^young]
- **Models evaluated on selected features.** Selecting genes on all samples before cross-validating a classifier gives optimistically biased error rates; selection must happen inside each fold ([[Cross-Validation]], [[Data Leakage]]).[^ambroise]

## Core (L2)

### Every step is a filter

```mermaid
flowchart LR
    P["Source population"] -->|"recruited<br/>(where, how)"| R["Recruited"]
    R -->|"consented,<br/>participated"| C["Participants"]
    C -->|"sample passed QC"| Q["Usable samples"]
    Q -->|"followed up,<br/>not lost"| A["Rows in the<br/>analysis table"]
```

The analysis sees only the last box. Whether the result generalizes depends on what each arrow selected on.

### What selection biases

| Target | Biased when selection depends on… | Example |
|---|---|---|
| A frequency or mean (prevalence, allele frequency, mean expression) | the variable itself, or anything correlated with it | a biobank of volunteers over-represents healthy, educated people |
| An association (odds ratio, correlation, difference) | the exposure **and** the outcome jointly (non-multiplicatively), or their causes | hospital patients: admitted for condition A or for condition B |
| Nothing | neither variable | a truly random subsample |

The middle row is the surprising one: an odds ratio survives selection on the exposure alone, and selection on the outcome alone, which is why **case-control studies** (all cases, a fraction of non-cases from the same population) estimate odds ratios correctly (Mathematical representation). It breaks when the selection mechanism involves both.

### The structure

```mermaid
flowchart LR
    X["Exposure X<br/>(carrier of a variant)"] --> S["Selected S<br/>(admitted to hospital,<br/>passed QC)"]
    D["Outcome D<br/>(disease)"] --> S
    X -.->|"no effect"| D
```

$S$ is a common effect (a **collider**) of $X$ and $D$. Analysing only units with $S = 1$ conditions on it: among admitted patients, those without condition A must have had condition B, so A and B become negatively associated although they are independent in the population (Berkson's bias). [[Causality]] (Exercise 3) shows the same mechanism with a filter on a combined score.[^hernan]

### Prevention

1. **Define the source population first**, and draw every group from it: controls from the population that produced the cases, not from another clinic.
2. **Record the flow**: how many units were approached, included, excluded at each QC step and lost, and why. Compare included and excluded units on what was measured.
3. **Fix filters before looking**, and apply them blind to group ([[Blinding]], [[Preregistration]]).
4. **Never exclude after randomization on a post-treatment criterion** (animals that died, samples that "failed" in one arm): it reintroduces bias that [[Randomization]] had removed. Analyse units as allocated ([[Randomized Controlled Trial]]).

## Advanced (L3)

**Correction needs the selection probabilities.** If the probability that each unit was selected can be estimated from measured variables, weighting each selected unit by its inverse restores the population (the weighting estimator of [[Sampling]]); GOseq applies the same idea to genes.[^young] If selection depends on unmeasured variables, the bias cannot be removed from the selected data alone.

**Selection of results.** Reporting only significant findings is selection on the estimate itself. Hits are enriched for estimates that noise pushed away from zero, so their effect sizes are inflated, the **winner's curse** (Exercise 3); replication cohorts give unbiased effect sizes. The same filter, applied by journals, produces [[Publication Bias]].

**Selection in benchmarks.** A benchmark built from cases that a reference tool already handles well selects in favour of that tool; the benchmark dataset is a sample from the space of real problems ([[Bioinformatics Tool Benchmarking]]).

## Mathematical representation

Let $X, D \in \{0, 1\}$ be exposure and outcome, $\pi_{xd} = P(X{=}x, D{=}d)$ in the population, and $s_{xd} = P(S{=}1 \mid X{=}x, D{=}d)$ the selection probability. In the selected data,

$$P(X{=}x, D{=}d \mid S{=}1) = \frac{\pi_{xd}\, s_{xd}}{\sum_{x', d'} \pi_{x'd'}\, s_{x'd'}},$$

so the odds ratio among the selected is

$$\mathrm{OR}_S = \frac{\pi_{11} s_{11}\, \pi_{00} s_{00}}{\pi_{10} s_{10}\, \pi_{01} s_{01}} = \mathrm{OR} \times \underbrace{\frac{s_{11}\, s_{00}}{s_{10}\, s_{01}}}_{\text{selection factor}}.$$

> [!tip] In plain words
> Some groups enter the data more easily than others. Multiply each group's real share by its chance of being selected, then divide by the total so that the shares add up to 1 again.
>
> The odds ratio in the data is the real one times a factor made only of selection chances. If exposed cases enter the data twice as easily as the three other groups, a real ratio of 1 shows up as 2.

- If $s_{xd} = a_x b_d$ (selection on $X$ only, on $D$ only, or on both independently and multiplicatively), the selection factor is 1 and the odds ratio is unbiased; prevalences are biased whenever $a_x$ or $b_d$ varies.
- A case-control design has $s_{x1} = 1$ and $s_{x0} = f$: factor 1, so the odds ratio is estimable, but the disease risk is not.
- Admission "for $X$ or for $D$", $s_{xd} = 1 - (1 - a_x)(1 - b_d)$, is not multiplicative, and gives a factor below 1: a spurious negative association (Berkson).

## Computational representation

An invented population of 400,000 people in which carrier status $X$ (30 %) and disease $D$ (5 %) are independent, then four recruitment schemes:

```python
import random

def odds_ratio(n: dict[tuple[int, int], float]) -> float:
    """Odds ratio n11 n00 / (n10 n01) of a 2 x 2 table keyed by (exposure x, outcome d)."""
    return n[1, 1] * n[0, 0] / (n[1, 0] * n[0, 1])

def table(rows: list[tuple[int, int]]) -> dict[tuple[int, int], int]:
    n = {(x, d): 0 for x in (0, 1) for d in (0, 1)}
    for x, d in rows:
        n[x, d] += 1
    return n

rng = random.Random(2004)
# invented population: carrier status X (30 %) and disease D (5 %), independent, so the true OR is 1
population = [(int(rng.random() < 0.30), int(rng.random() < 0.05)) for _ in range(400_000)]

schemes = {   # probability of entering the study, as a function of (x, d)
    "random 10 % sample":            lambda x, d: 0.10,
    "carriers recruited more (X)":   lambda x, d: 0.30 if x else 0.05,
    "case-control (D)":              lambda x, d: 1.00 if d else 0.02,
    "hospital (admitted for X or D)": lambda x, d: 1 - (1 - (0.20 if x else 0.02)) * (1 - (0.60 if d else 0.0)),
}
print(f"{'population':31s} n = {len(population):6d}  P(X) = 0.300 (true)  OR = {odds_ratio(table(population)):.2f}")
for name, s in schemes.items():
    sample = [(x, d) for x, d in population if rng.random() < s(x, d)]
    prevalence = sum(x for x, _ in sample) / len(sample)
    predicted = odds_ratio({(x, d): s(x, d) for x in (0, 1) for d in (0, 1)})
    print(f"{name:31s} n = {len(sample):6d}  P(X) = {prevalence:.3f}  OR = {odds_ratio(table(sample)):.2f}"
          f"  (selection factor {predicted:.2f})")
```

```text
population                      n = 400000  P(X) = 0.300 (true)  OR = 0.99
random 10 % sample              n =  40110  P(X) = 0.298  OR = 1.06  (selection factor 1.00)
carriers recruited more (X)     n =  49640  P(X) = 0.718  OR = 1.06  (selection factor 1.00)
case-control (D)                n =  27600  P(X) = 0.298  OR = 0.99  (selection factor 1.00)
hospital (admitted for X or D)  n =  40392  P(X) = 0.659  OR = 0.12  (selection factor 0.11)
```

Recruiting carriers preferentially makes carriers look common (72 % instead of 30 %) but leaves the odds ratio near 1; deviations such as 1.06 are sampling noise (about 2,000 cases per sample). The hospital sample reports a strong "protective" association, an odds ratio of 0.12, predicted by the selection factor, from two independent traits. A larger hospital would give the same wrong answer more precisely.

## Worked example

> [!example] A quality filter that erases a prognostic gene (invented numbers)
> In a tumour cohort, high expression of gene *G* doubles the odds of poor outcome ($\mathrm{OR} = 2$). Samples with low RNA integrity are excluded. Aggressive, necrotic tumours degrade RNA more often, and *G* is a hypoxia gene, higher in necrotic tumours. Suppose the probability of passing QC is:
>
> | | good outcome | poor outcome |
> |---|---:|---:|
> | *G* low | 0.90 | 0.60 |
> | *G* high | 0.85 | 0.30 |
>
> 1. **Selection factor**: $s_{11} s_{00} / (s_{10} s_{01}) = (0.30 \times 0.90) / (0.85 \times 0.60) = 0.27 / 0.51 = 0.53$.
> 2. **Observed odds ratio** among retained samples: $2 \times 0.53 = 1.06$. The real prognostic effect has almost vanished.
> 3. **Why**: passing QC depends on outcome (poor-outcome tumours fail more) **and** on *G* jointly, so the factor differs from 1.
> 4. **What to do**: report how many samples failed QC per outcome group and per *G* level; test whether the association holds with a more permissive threshold or with a degradation covariate; prefer protocols that keep degraded samples measurable rather than excluding them.

## Common misconceptions

> [!warning] "A larger sample will fix it"
> Selection bias does not shrink with $n$:[^stat1] a million hospital records give a precise estimate of the wrong quantity.

> [!warning] "Selecting on the outcome always biases the result"
> Case-control sampling selects on the outcome and still estimates the odds ratio, because selection depends on $D$ alone. What it cannot estimate is the disease risk.

> [!warning] "Randomization protects against selection bias"
> Randomization prevents confounding at allocation. Exclusions, dropouts or QC failures that occur **after** allocation and depend on the outcome bring selection bias back.[^hernan]

> [!warning] "Removing failed samples is neutral housekeeping"
> It is neutral only if failure is unrelated to the variables compared. Record and report exclusions by group.

## Exercises

> [!question] Exercise 1 (L2)
> For each set of selection probabilities $(s_{00}, s_{10}, s_{01}, s_{11})$, compute the selection factor of the odds ratio and say whether the prevalence of $X$ is biased: (a) (0.10, 0.10, 0.50, 0.50); (b) (0.05, 0.10, 0.25, 0.50); (c) (0.05, 0.10, 0.50, 0.50).

> [!success]- Solution
> ```python
> s1 = {(0, 0): 0.10, (1, 0): 0.10, (0, 1): 0.50, (1, 1): 0.50}
> s2 = {(0, 0): 0.05, (1, 0): 0.10, (0, 1): 0.25, (1, 1): 0.50}
> s3 = {(0, 0): 0.05, (1, 0): 0.10, (0, 1): 0.50, (1, 1): 0.50}
> print([round(odds_ratio(s), 2) for s in (s1, s2, s3)])   # [1.0, 1.0, 0.5]
> ```
>
> (a) Selection on $D$ only (case-control): factor 1; the prevalence of $X$ is unbiased only if $X$ and $D$ are independent, otherwise cases shift it. (b) $s_{xd} = a_x b_d$ with $a = (1, 2)$, $b = (0.05, 0.25)$: factor 1, but $X$ carriers are over-represented. (c) Carriers are favoured only among non-cases: factor 0.5, so the odds ratio is halved.

> [!question] Exercise 2 (L2)
> Confounding or selection bias? (a) Older patients receive the new drug more often, and age worsens the outcome. (b) Only patients who survived to surgery are analysed for the effect of a pre-operative drug on survival. (c) In single-cell data, cells with more than 20 % mitochondrial reads are removed, and the treatment induces stress that raises the mitochondrial fraction. (d) Controls are recruited from a clinic treating a disease caused by the exposure.

> [!success]- Solution
> (a) Confounding: age is a common cause of treatment and outcome. (b) Selection bias: surviving to surgery is affected by the drug and shares causes with survival, and only survivors are analysed. (c) Selection bias: the filter depends on the treatment and on cell state; the retained treated cells are the least stressed, which shrinks the apparent effect of the treatment (and changes the cell population compared). (d) Selection bias: the controls over-represent exposure, biasing the odds ratio toward the null or beyond.[^hernan]

> [!question] Exercise 3 (L3, Python)
> 20,000 invented genes have true effects drawn from $\mathcal{N}(0, 0.2^2)$, each estimated with standard error 0.5. Keep the "hits" with $|z| > 1.96$ and compare the mean absolute estimate and mean absolute true effect among hits.

> [!success]- Solution
> ```python
> rng3 = random.Random(7)
> true = [rng3.gauss(0.0, 0.2) for _ in range(20_000)]          # true effects of 20,000 genes (invented)
> estimate = [t + rng3.gauss(0.0, 0.5) for t in true]            # each estimated with standard error 0.5
> hits = [(t, e) for t, e in zip(true, estimate) if abs(e) / 0.5 > 1.96]
> mean_abs = lambda values: sum(abs(v) for v in values) / len(values)
> print(f"{len(hits)} hits; mean |estimate| {mean_abs([e for _, e in hits]):.2f}, "
>       f"mean |true effect| {mean_abs([t for t, _ in hits]):.2f}, "
>       f"same sign {sum(t * e > 0 for t, e in hits) / len(hits):.2f}")
> ```
>
> ```text
> 1317 hits; mean |estimate| 1.20, mean |true effect| 0.21, same sign 0.82
> ```
>
> Selected estimates are about six times larger than the effects they estimate, and 18 % have the wrong sign. Selecting on significance selects lucky noise; effect sizes must be re-estimated in independent data ([[Multiple Testing Correction]], [[Effect Size]]).

> [!question] Exercise 4 (L3)
> In a randomized mouse study, 4 of 12 treated mice die before the endpoint (none of the controls) and are excluded; the 8 surviving treated mice have smaller tumours than controls. Why is this comparison no longer protected by randomization, and what analysis is preferable?

> [!success]- Solution
> Death is a post-randomization event that depends on the treatment and probably on tumour burden, so "survived to the endpoint" is a common effect; comparing survivors to all controls conditions on it and can make a harmful drug look beneficial. Analyse all randomized animals as allocated, with death as an outcome (a composite endpoint or a survival analysis), and report the deaths ([[Randomized Controlled Trial]], [[Survival Analysis]]).

## Mastery checklist

- [ ] 1 Recognized: I can define selection bias and give a recruitment, a filtering and a follow-up example.
- [ ] 2 Understood: I can explain the collider structure, Berkson's bias, and why case-control sampling preserves the odds ratio.
- [ ] 3 Practiced: I can compute the selection factor of an odds ratio and simulate recruitment schemes and the winner's curse.
- [ ] 4 Applied: for a real dataset, I traced the flow from source population to analysis table and reported exclusions by group.
- [ ] 5 Explained: I can teach the difference between confounding and selection bias, and when weighting can or cannot correct selection.

## References

[^stat1]: [[Introductory Statistics (OpenStax)]], 2nd ed., ch. 1 "Sampling and Data", sampling methods and sampling bias.
[^hernan]: [[Hernán 2004 - A Structural Approach to Selection Bias]], Hernán MA, Hernández-Díaz S, Robins JM, *Epidemiology* 15(5):615-625.
[^popejoy]: [[Popejoy 2016 - Genomics Is Failing on Diversity]], Popejoy AB, Fullerton SM, *Nature* 538(7624):161-164.
[^young]: [[Young 2010 - Gene Ontology Analysis for RNA-Seq - Accounting for Selection Bias]], Young MD, Wakefield MJ, Smyth GK, Oshlack A, *Genome Biology* 11(2):R14.
[^ambroise]: [[Ambroise 2002 - Selection Bias in Gene Extraction on the Basis of Microarray Gene-Expression Data]], Ambroise C, McLachlan GJ, *PNAS* 99(10):6562-6566.
