---
aliases:
  - Causation
  - Cause and Effect
  - Correlation vs Causation
  - Potential Outcomes
  - Causalité
tags:
  - type/concept
  - domain/scientific-practice
  - domain/statistics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Controlled Experiment]]"
  - "[[Correlation]]"
  - "[[Hypothesis]]"
  - "[[Inductive Reasoning]]"
related:
  - "[[Confounding]]"
  - "[[Observational Study]]"
  - "[[Randomized Controlled Trial]]"
  - "[[Simpson's Paradox]]"
  - "[[Hierarchy of Evidence]]"
  - "[[Genome-Wide Association Study]]"
projects:
  - "[[07-evolution-simulator]]"
sources:
  - "[[Holland 1986 - Statistics and Causal Inference]]"
  - "[[Hill 1965 - The Environment and Disease - Association or Causation]]"
  - "[[Introductory Statistics (OpenStax)]]"
  - "[[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]]"
  - "[[Barrangou 2007 - CRISPR Provides Acquired Resistance Against Viruses in Prokaryotes]]"
  - "[[Nelson 2015 - The Support of Human Genetic Evidence for Approved Drug Indications]]"
  - "[[Price 2006 - Principal Components Analysis Corrects for Stratification in Genome-Wide Association Studies]]"
---

# Causality

> [!abstract]
> X causes Y when changing X, and nothing else, would change Y: a correlation is one clue to that counterfactual, an intervention is the direct test, and the Bradford Hill viewpoints organize the judgment when no intervention is possible.

## Definition

A factor $X$ is a **cause** of an outcome $Y$ when intervening on $X$, all else held fixed, would change $Y$. In the **potential-outcomes** (counterfactual) model of Rubin, each unit has one outcome under treatment and one under control, and the causal effect of the treatment on that unit is their difference. Only one of the two is ever observed for a given unit: Holland called this the **fundamental problem of causal inference**.[^holland] A **correlation** between $X$ and $Y$ is a statistical association; it can arise from causation in either direction, from a third variable, or by chance.[^os12]

## Why it matters

- **Most omics results are associations.** Co-expression, GWAS hits and survival signatures say what varies together, not what to perturb ([[Correlation]], [[Genome-Wide Association Study]]).
- **Design decides.** When processing batch coincides with the biological groups, batch and biology cannot be separated afterwards.[^leek]
- **Causal evidence pays.** Drug targets with human genetic support are more common at later stages of development, and selecting such targets could double clinical success.[^nelson]
- **Interventions are the gold test.** Adding or removing CRISPR spacers changed phage resistance, which turned a correlation into a causal result ([[Hypothetico-Deductive Method]]).[^barrangou]

## Core (L2)

### Five sources of a correlation

| Source | Structure | Biological example |
|---|---|---|
| Causation | $X \to Y$ | a deleted enzyme gene lowers the level of its product |
| Reverse causation | $Y \to X$ | a disease changes the expression of a gene that looks like its cause |
| Confounding | $Z \to X$ and $Z \to Y$ | two genes correlate because both vary with the proportion of one cell type ([[Confounding]]) |
| Selection | $X \to S \leftarrow Y$, data kept only if $S$ | only samples passing a quality filter that depends on both variables are analysed |
| Chance | none | one of thousands of gene pairs correlates in eight samples |

The first four structures are the ones a causal diagram makes explicit ([[Directed Acyclic Graph]]):

```mermaid
flowchart LR
    Z["Stage Z<br/>(confounder)"] --> X["Drug X"]
    Z --> Y["Growth Y"]
    X --> Y
    A["Trait A"] --> K["Kept in the data if A + B is high<br/>(common effect, Exercise 3)"]
    B["Trait B"] --> K
```

### Counterfactual reasoning

"Did the drug slow this tumour?" compares the tumour as it is with the same tumour untreated, and one of the two never exists. What can be estimated is an **average** effect over units. Random assignment makes the treated and control groups comparable in everything but treatment, including unknown factors, so their difference in mean outcome estimates the average effect ([[Controlled Experiment]], [[Randomized Controlled Trial]]).[^stat1] Without randomization, the groups may differ from the start, and the difference mixes the effect with that initial difference ([[Observational Study]]).

### The Bradford Hill viewpoints

When experiments are impossible, Hill proposed nine viewpoints for judging whether an association is causal.[^hill]

| Viewpoint | Question | Reading in genomics |
|---|---|---|
| Strength | Is the association large? | effect size, not only a small p-value ([[Effect Size]]) |
| Consistency | Is it seen again elsewhere? | replication cohort, other platform, other lab |
| Specificity | Is it tied to one outcome? | often weak: pleiotropy is common in biology |
| Temporality | Does the cause come first? | a germline genotype precedes any disease |
| Biological gradient | Does more exposure give more effect? | 0, 1 or 2 risk alleles; graded knockdown |
| Plausibility | Is there a mechanism? | pathway knowledge, limited by what is known |
| Coherence | Does it conflict with known facts? | tissue of expression, model organism phenotypes |
| Experiment | Does intervening change the outcome? | knockout, CRISPR edit, drug perturbation |
| Analogy | Is a similar cause known? | a paralog with a known phenotype |

Hill stressed that none of the viewpoints is necessary or sufficient; they are aids to judgment, often wrongly called "criteria".[^hill] Only temporality must hold by logic: an effect cannot precede its cause.

## Advanced (L3)

**Adjustment has rules.** A naive difference is the effect on the treated plus a **selection bias** term, the initial difference between groups (Mathematical representation); in the simulation below it is $3 \times (0.8 - 0.2) = 1.8$, enough to flip the sign of a beneficial effect ([[Simpson's Paradox]]). Stratifying on a measured confounder removes its bias; stratifying on a mediator ($X \to M \to Y$) removes part of the effect, and on a common effect it creates a spurious association (Exercise 3). Which variables to adjust for is a causal question, answered by the diagram, not by the data alone. Ancestry in a GWAS is a confounder of exactly this kind: population stratification can produce spurious associations, and principal components of genotypes adjust for it.[^price]

**In silico counterfactuals.** A simulation can run the same population twice, with the same random numbers, with and without an intervention. Each unit then has both potential outcomes, which the fundamental problem forbids in the laboratory. The true effect becomes known, which is how [[07-evolution-simulator]] and any [[In Silico Experiment]] can check whether an estimation method recovers it.

## Mathematical representation

For unit $i$, let $Y_i(1)$ and $Y_i(0)$ be the potential outcomes under treatment and control, and $X_i \in \{0, 1\}$ the treatment received.

- **Unit effect** $\tau_i = Y_i(1) - Y_i(0)$; **observed outcome** $Y_i = X_i Y_i(1) + (1 - X_i) Y_i(0)$, so $\tau_i$ is never observed.[^holland]
- **Average causal effect** $\mathrm{ACE} = E[Y(1) - Y(0)]$.
- **Naive difference**:
$$E[Y \mid X{=}1] - E[Y \mid X{=}0] = \underbrace{E[Y(1) - Y(0) \mid X{=}1]}_{\text{effect on the treated}} + \underbrace{E[Y(0) \mid X{=}1] - E[Y(0) \mid X{=}0]}_{\text{selection bias}}.$$
  > [!tip] In plain words
  > A plain comparison of treated and untreated units mixes two things: what the treatment did, and how the two groups would have differed without it. If sicker patients get the drug, the second part can hide or even reverse the first.
- **Randomization**: if $X$ is independent of $(Y(0), Y(1))$, the bias term is 0 and the effect on the treated equals the ACE.
- **Adjustment**: if $X$ is independent of $(Y(0), Y(1))$ within each level $z$ of a measured $Z$ (no unmeasured confounding), then $\mathrm{ACE} = \sum_z \big(E[Y \mid X{=}1, Z{=}z] - E[Y \mid X{=}0, Z{=}z]\big)\, P(Z{=}z)$.

## Computational representation

Invented tumours; $Z = 1$ marks an advanced stage, the drug lowers a growth score by 1 in every tumour, and clinicians treat advanced tumours more often:

```python
import random
import statistics

rng = random.Random(1965)
units = []
for _ in range(100_000):
    z = int(rng.random() < 0.5)
    y0 = 5 + 3 * z + rng.gauss(0, 1)      # growth score without the drug
    y1 = y0 - 1                            # the drug lowers it by 1 in every tumour
    units.append((z, y0, y1))

true_ace = statistics.fmean(y1 - y0 for _, y0, y1 in units)


def observe(p_treat):
    """Observed (z, x, y) rows: a unit shows y1 if treated, y0 otherwise."""
    return [(z, x, y1 if x else y0) for z, y0, y1 in units for x in [int(rng.random() < p_treat[z])]]


def naive(rows):
    return statistics.fmean(y for _, x, y in rows if x) - statistics.fmean(y for _, x, y in rows if not x)


def stratified(rows):
    """Within-stage differences, weighted by stage frequency."""
    return sum(naive([r for r in rows if r[0] == z]) * sum(r[0] == z for r in rows) / len(rows) for z in (0, 1))


observational = observe({0: 0.2, 1: 0.8})     # clinicians treat advanced tumours more often
randomized = observe({0: 0.5, 1: 0.5})        # a coin decides
print(f"true average causal effect          {true_ace:+.3f}")
print(f"observational, naive difference     {naive(observational):+.3f}")
print(f"observational, stratified by stage  {stratified(observational):+.3f}")
print(f"randomized, naive difference        {naive(randomized):+.3f}")
```

```text
true average causal effect          -1.000
observational, naive difference     +0.812
observational, stratified by stage  -1.001
randomized, naive difference        -1.005
```

The observational comparison makes a beneficial drug look harmful. Stratification repairs it only because the stage was measured and is the only confounder; randomization repairs it without knowing that.

## Worked example

> [!example] A survival signature (invented study)
> In 300 tumours, high expression of gene *G* is associated with shorter survival (hazard ratio 2). Is *G* a cause of aggressiveness, and a drug target?
> 1. **Alternatives.** Reverse causation: aggressive, fast-dividing tumours may raise *G*. Confounding: stage and tumour purity may drive both *G* and survival.
> 2. **Strength, consistency, gradient.** A hazard ratio of 2 is moderate; check it in an independent cohort and on another platform, and ask whether survival worsens across tertiles of *G*. These support, but do not prove, a causal role.
> 3. **Temporality.** Expression is measured at diagnosis, before death, but not before the tumour became aggressive: reverse causation is not excluded.
> 4. **Adjustment.** Re-estimate with stage and purity in the model; a hazard ratio that collapses towards 1 points to confounding.
> 5. **Experiment.** Knock down *G* in cell lines and xenografts and measure growth. Until then, *G* is a **prognostic marker**: it predicts outcome without showing that changing *G* changes outcome.

## Common misconceptions

> [!warning] "Correlation says nothing about causation"
> An association is the usual starting point of a causal inquiry, and Hill's viewpoints are about weighing it.[^hill] What a correlation cannot do alone is rule out the other four sources.

> [!warning] "Adjusting for more variables is always safer"
> Adjusting for a mediator removes part of the effect, and adjusting for a common effect creates a spurious association. Choose adjustment variables from a causal diagram.

> [!warning] "The Bradford Hill criteria are a checklist: tick enough and the cause is proved"
> Hill presented viewpoints, none necessary or sufficient.[^hill] A causal judgment weighs them; it does not count them.

## Exercises

> [!question] Exercise 1 (L2)
> Name the most likely source of each correlation: (a) genes A and B correlate across 50 tissue samples, and both are expressed only by immune cells, whose proportion varies; (b) patients receiving drug D have more severe disease than others; (c) among genes reported as differentially expressed, effect size and mean expression are negatively correlated; (d) one of 1,000 random gene pairs shows $r = 0.9$ across 6 samples.

> [!success]- Solution
> (a) Confounding by cell-type composition. (b) Reverse causation, or confounding by indication: severity drives prescription. (c) Selection: a gene is reported only if it passes a significance threshold, easier for highly expressed genes with small effects or lowly expressed genes with large ones. (d) Chance: with 1,000 pairs and 6 samples, large $|r|$ values appear without any link ([[Multiple Testing Correction]]).

> [!question] Exercise 2 (L2)
> Four invented tumours have potential outcomes $(Y(0), Y(1))$ = (4, 3), (6, 5), (2, 2), (8, 6). Compute each unit effect and the ACE. If tumours 2 and 4 are treated and 1 and 3 are not, what does the naive comparison give, and why?

> [!success]- Solution
> Unit effects: −1, −1, 0, −2; ACE = −1. Observed: treated 5 and 6 (mean 5.5), controls 4 and 2 (mean 3); naive difference +2.5. Decomposition: effect on the treated $= (-1 - 2)/2 = -1.5$; selection bias $= (6 + 8)/2 - (4 + 2)/2 = 4$; total $-1.5 + 4 = 2.5$. The worst tumours were treated, so the drug looks harmful.

> [!question] Exercise 3 (L3, Python)
> Draw 50,000 pairs of independent standard normal traits, keep only pairs with $A + B > 1.5$ (for example, samples passing a filter on a combined score), and compare the correlation before and after selection.

> [!success]- Solution
> ```python
> import random
> import statistics
>
> rng2 = random.Random(7)
> pairs = [(rng2.gauss(0, 1), rng2.gauss(0, 1)) for _ in range(50_000)]
> selected = [(a, b) for a, b in pairs if a + b > 1.5]
> print("all:", round(statistics.correlation(*zip(*pairs)), 3),
>       "selected:", round(statistics.correlation(*zip(*selected)), 3), "n =", len(selected))
> ```
> Output: `all: -0.0 selected: -0.681 n = 7326`. Independent traits become strongly negatively correlated once the data are filtered on their sum: among kept samples, a low $A$ implies a high $B$. Filtering on a common effect manufactures an association.

> [!question] Exercise 4 (L3)
> A GWAS finds a germline variant associated with a disease. Which alternative explanations does the design exclude, which remain, and which experiment would supply Hill's "experiment" viewpoint?

> [!success]- Solution
> Excluded: reverse causation, because the germline genotype precedes the disease (temporality). Remaining: confounding by ancestry, handled by adjusting for principal components;[^price] chance across millions of tests ([[Multiple Testing Correction]]); and the possibility that the associated variant is only correlated with the causal one nearby ([[Linkage Disequilibrium]]). Experiment: edit the variant in a relevant cell type (CRISPR) and measure the expression of nearby genes and a disease-relevant phenotype, against an unedited control.

## Mastery checklist

- [ ] 1 Recognized: I can state the counterfactual definition of a cause and the fundamental problem of causal inference.
- [ ] 2 Understood: I can name the five sources of a correlation and explain why randomization supports a causal claim.
- [ ] 3 Practiced: I can decompose a naive difference into effect and selection bias, and simulate confounding and selection in Python.
- [ ] 4 Applied: for an association in Lab or published data, I list rival causal structures, apply the Hill viewpoints and propose the intervention that would decide.
- [ ] 5 Explained: I can teach when adjustment helps or hurts, and why in silico experiments can observe both potential outcomes.

## References

[^holland]: [[Holland 1986 - Statistics and Causal Inference]], Holland PW, *Journal of the American Statistical Association* 81(396):945-960 (Rubin's model, fundamental problem of causal inference).
[^os12]: [[Introductory Statistics (OpenStax)]], 2nd ed., chapter on linear regression and correlation.
[^stat1]: [[Introductory Statistics (OpenStax)]], 2nd ed., ch. 1 "Sampling and Data", experimental design (random assignment, lurking variables, control group).
[^hill]: [[Hill 1965 - The Environment and Disease - Association or Causation]], Hill AB, *Proceedings of the Royal Society of Medicine* 58(5):295-300.
[^leek]: [[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]], Leek JT et al., *Nature Reviews Genetics* 11(10):733-739.
[^nelson]: [[Nelson 2015 - The Support of Human Genetic Evidence for Approved Drug Indications]], Nelson MR et al., *Nature Genetics* 47(8):856-860.
[^barrangou]: [[Barrangou 2007 - CRISPR Provides Acquired Resistance Against Viruses in Prokaryotes]], Barrangou R et al., *Science* 315(5819):1709-1712.
[^price]: [[Price 2006 - Principal Components Analysis Corrects for Stratification in Genome-Wide Association Studies]], Price AL et al., *Nature Genetics* 38(8):904-909.
