---
aliases:
  - Evidence Hierarchy
  - Evidence Pyramid
  - Levels of Evidence
  - Hiérarchie des preuves
  - Niveaux de preuve
tags:
  - type/concept
  - domain/scientific-practice
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Empirical Evidence]]"
  - "[[Controlled Experiment]]"
  - "[[Causality]]"
  - "[[Measurement Error]]"
related:
  - "[[Observational Study]]"
  - "[[Randomized Controlled Trial]]"
  - "[[Confounding]]"
  - "[[Randomization]]"
  - "[[Systematic Review]]"
  - "[[Meta-Analysis]]"
  - "[[Critical Appraisal]]"
  - "[[Statistical Power]]"
  - "[[Publication Bias]]"
  - "[[In Silico Experiment]]"
projects: []
sources:
  - "[[Murad 2016 - New Evidence Pyramid]]"
  - "[[Guyatt 2008 - GRADE - An Emerging Consensus on Rating Quality of Evidence and Strength of Recommendations]]"
  - "[[Ioannidis 2005 - Why Most Published Research Findings Are False]]"
  - "[[Introductory Statistics (OpenStax)]]"
  - "[[Gusenbauer 2020 - Which Academic Search Systems Are Suitable for Systematic Reviews or Meta-Analyses]]"
  - "[[Hill 1965 - The Environment and Disease - Association or Causation]]"
  - "[[Nelson 2015 - The Support of Human Genetic Evidence for Approved Drug Indications]]"
  - "[[Weber 2019 - Essential Guidelines for Computational Method Benchmarking]]"
  - "[[Mann 2003 - Observational Research Methods - Cohort, Cross Sectional, and Case-Control Studies]]"
  - "[[Clarke 2011 - Basic Statistical Analysis in Genetic Case-Control Studies]]"
---

# Hierarchy of Evidence

> [!abstract]
> For a question of effect ("does X change Y?"), study designs differ in how much room they leave for bias and chance: anecdotes leave the most, observational studies less, randomized trials least, and syntheses pool many studies. The rank is where judgment starts, not where it ends.

## Definition

A **hierarchy of evidence** orders study designs by how well they protect a conclusion about an effect against systematic error (bias, [[Confounding|confounding]]) and random error (chance). In the traditional evidence pyramid, systematic reviews and meta-analyses sit at the apex, with randomized trials below them and observational designs lower still.[^murad] The GRADE approach rates the **certainty of a body of evidence** on four levels (high, moderate, low, very low): randomized trials start high, observational studies start low, and explicit factors move the rating down or up.[^grade]

## Why it matters

- **Omics studies are mostly observational.** GWAS hits, expression signatures and co-expression modules are associations, the lower rungs for a causal question; they call for replication and intervention before they are acted on ([[Causality]], [[Genome-Wide Association Study]]).
- **Design choices have consequences downstream.** Drug targets with human genetic support are more common at later stages of drug development, and selecting such targets could double clinical success.[^nelson]
- **Discovery at scale lowers the odds.** When thousands of relationships are tested, small studies, small effects and flexible analyses push the probability that a claimed finding is true down.[^ioannidis] See the PPV computation below.
- **Computational claims have rungs too.** "It worked on my sample" is an anecdote; a benchmark against a known truth is an experiment ([[In Silico Experiment]]); neutral benchmarks, run independently of the development of a new method, are especially valuable ([[Bioinformatics Tool Benchmarking]]).[^weber]

## Core (L2)

### The ladder for a question of effect

| Design (weakest first) | What the investigator does | Protection gained over the row above | Main remaining threat |
|---|---|---|---|
| Anecdote, expert opinion | reports an impression or a judgment, without systematic data | none | selective memory, [[Confirmation Bias]] |
| Case report, case series | describes one or a few patients or samples in detail | a documented observation | no comparison group: no effect can be estimated |
| Case-control study | starts from the outcome: compares past exposure in cases and in controls | a comparison group | choice of controls, measurement of past exposure, confounding |
| Cohort study | starts from the exposure and follows people forward | exposure recorded before the outcome (temporality) | confounding: exposed people differ from the others |
| Randomized controlled trial | assigns the treatment at random | balances known and unknown factors between groups | chance in small trials, flaws in conduct |
| Systematic review, meta-analysis | finds all studies by a reported search, then pools them | more data, less selective citation | biases shared by the pooled studies |

The three middle rows are **observational**: the investigator records exposures without assigning them. A case-control study compares groups defined by the outcome, looking back; a cohort study establishes the time order of exposure and outcome.[^mann] In an **experiment** the investigator assigns the treatment, and random assignment balances lurking variables between the groups ([[Observational Study]], [[Controlled Experiment]]).[^os1] Randomization is the decisive step for causal claims, because it removes confounding by factors nobody measured ([[Randomization]], [[Causality#Counterfactual reasoning]]). A **systematic review** fixes its question, search and inclusion criteria in advance and reports them,[^gusenbauer] so its conclusions can be checked and updated; a **meta-analysis** pools the estimates statistically ([[Systematic Review]], [[Meta-Analysis]]).

![[hierarchy-of-evidence-pyramids.svg]]

*Left: the traditional pyramid. Right: the revision proposed by Murad et al. (2016), drawn schematically.*[^murad]

### What the ranking is for

- **One kind of question.** The pyramid ranks designs for questions of effect. "How common is disease D?" is answered by a well-sampled survey, where randomization has no role; "what predicts relapse?" is answered by a cohort. Cross-sectional studies measure prevalence, cohorts prognosis.[^mann]
- **Design is not execution.** An unblinded trial with many dropouts can be weaker than a careful cohort: GRADE rates trials down for study limitations.[^grade] Judging execution is [[Critical Appraisal]].
- **Indirect evidence is weaker.** A cell-line or mouse experiment can be perfectly controlled and still answer a different question than the human one: GRADE calls this indirectness.[^grade]
- **Observational does not mean useless.** When an experiment is impossible, Hill's viewpoints organize the judgment of an association, and none of them is necessary or sufficient on its own.[^hill]

## Advanced (L3)

### From rank to certainty: GRADE

GRADE rates the certainty of all the evidence on one question and one outcome, not of a design in general.[^grade]

| Step | Rule |
|---|---|
| Start | randomized trials: high; observational studies: low |
| Rate down | study limitations (risk of bias), inconsistency between studies, indirectness, imprecision, publication bias |
| Rate up | for example a large magnitude of effect |
| Result | high, moderate, low or very low certainty |

GRADE also separates the certainty of evidence from the strength of a recommendation: high-quality evidence does not necessarily imply a strong recommendation, and a strong recommendation can rest on low-quality evidence.[^grade]

### The new pyramid

Murad and colleagues redraw the pyramid in two steps. The boundaries between designs become **wavy**, because certainty can be rated up or down; then systematic reviews and meta-analyses leave the apex and become a **lens** through which the other designs are appraised and applied.[^murad] A synthesis inherits the certainty of what it pools.

### Pooling does not remove shared bias

Pooling shrinks random error as $1/\sqrt{\text{total information}}$ but leaves a bias common to all studies untouched (Mathematical representation). In the simulation below, eight invented cohort studies of a useless drug, all confounded the same way, pool to an estimate of $+0.41$ with a narrow interval excluding 0; three small randomized trials pool to $-0.01$ with an interval including 0. The meta-analysis of the cohorts is precise and wrong.

### Prior odds and discovery science

The probability that a claimed finding is true (its positive predictive value, PPV) depends on power, the significance threshold and the pre-study odds that the tested relationship is real.[^ioannidis] A candidate-gene study with low power and low prior odds produces mostly false claims; a genome-wide study with a stringent threshold can produce mostly true ones, even with tiny prior odds per variant ([[Multiple Testing Correction]], [[Statistical Power]]). The hierarchy of designs and the prior odds act together.

### Transfer to molecular and computational biology

The same logic ranks laboratory evidence: a co-expression pattern or an eQTL is an association; a knockout or a CRISPR edit is an intervention ([[Causality]]). For software, one impressive run is a case report, a comparison on data with known truth is an experiment, and a neutral comparison across many datasets is the closest analogue of a synthesis.[^weber]

## Mathematical representation

- **Study estimate.** Study $k$ reports $\hat\theta_k = \theta + b_k + \varepsilon_k$, where $\theta$ is the true effect, $b_k$ its bias and $\varepsilon_k$ its random error, with variance $s_k^2$. Randomization makes $E[b_k] = 0$; a larger sample makes $s_k$ smaller.
- **Fixed-effect pooling.** With weights $w_k = 1/s_k^2$, the inverse-variance estimate and its standard error are
$$\hat\theta = \frac{\sum_k w_k \hat\theta_k}{\sum_k w_k}, \qquad \mathrm{SE}(\hat\theta) = \Big(\sum_k w_k\Big)^{-1/2}.$$
If every $b_k = b$, then $E[\hat\theta] = \theta + b$ while $\mathrm{SE} \to 0$ as studies accumulate: the 95 % interval $\hat\theta \pm 1.96\,\mathrm{SE}$ eventually excludes $\theta$ almost surely.
  > [!tip] In plain words
  > Average the results of the studies, letting the precise ones count more: a study with half the standard error weighs four times as much. The more total weight there is, the smaller the standard error of the pooled result.
- **Confounding bias of the simulation.** A confounder $Z \in \{0, 1\}$ with $P(Z{=}1) = 1/2$ raises the outcome by $\gamma = 1$; treatment $T$ is taken with probability $0.7$ if $Z = 1$ and $0.3$ otherwise. By [[Bayes' Theorem]], $P(Z{=}1 \mid T{=}1) = 0.35/0.5 = 0.7$ and $P(Z{=}1 \mid T{=}0) = 0.15/0.5 = 0.3$, so the naive difference has bias $b = \gamma\,(0.7 - 0.3) = 0.4$.
- **Positive predictive value.** With pre-study odds $R$, power $1 - \beta$ and significance level $\alpha$, and no bias,[^ioannidis]
$$\mathrm{PPV} = \frac{(1 - \beta) R}{(1 - \beta) R + \alpha}.$$
  > [!tip] In plain words
  > Of the significant results, what share is real? With one true idea for ten false ones, 80 % power and a 5 % threshold, there are 0.08 true findings for 0.05 false ones: about 62 % are true.

## Computational representation

PPV for a few illustrative settings (the parameter values are invented):

```python
def ppv(power: float, alpha: float, prior_odds: float) -> float:
    """Probability that a claimed (significant) relationship is true, without bias."""
    return power * prior_odds / (power * prior_odds + alpha)


scenarios = {                                  # (power, alpha, prior odds R): illustrative values
    "large trial, plausible drug":   (0.80, 0.05, 1.0),
    "small trial, plausible drug":   (0.20, 0.05, 1.0),
    "candidate gene, small sample":  (0.20, 0.05, 0.01),
    "GWAS, 5e-8 threshold":          (0.80, 5e-8, 1e-4),
}
for name, (power, alpha, R) in scenarios.items():
    print(f"{name:30s} PPV = {ppv(power, alpha, R):.3f}")
```

```text
large trial, plausible drug    PPV = 0.941
small trial, plausible drug    PPV = 0.800
candidate gene, small sample   PPV = 0.038
GWAS, 5e-8 threshold           PPV = 0.999
```

Invented studies of a drug that does nothing. In the cohorts, healthier patients choose the drug more often; in the trials, a coin decides:

```python
import math
import random

rng = random.Random(2016)


def two_arm_study(n: int, randomized: bool, effect: float = 0.0) -> tuple[float, float]:
    """One invented study of n patients: (difference in mean outcome, its standard error)."""
    arms: dict[bool, list[float]] = {False: [], True: []}
    for _ in range(n):
        healthy = rng.random() < 0.5                          # confounder Z, never recorded
        if randomized:
            treated = rng.random() < 0.5                      # coin flip
        else:
            treated = rng.random() < (0.7 if healthy else 0.3)  # healthier patients choose the drug
        y = 1.0 * healthy + effect * treated + rng.gauss(0, 1)  # the drug itself does nothing
        arms[treated].append(y)
    means = {k: sum(v) / len(v) for k, v in arms.items()}
    var = {k: sum((x - means[k]) ** 2 for x in v) / (len(v) - 1) for k, v in arms.items()}
    se = math.sqrt(var[True] / len(arms[True]) + var[False] / len(arms[False]))
    return means[True] - means[False], se


def pool(studies: list[tuple[float, float]]) -> tuple[float, float, float]:
    """Fixed-effect (inverse-variance) pooled estimate with a 95% interval."""
    w = [1 / se ** 2 for _, se in studies]
    est = sum(wi * e for wi, (e, _) in zip(w, studies)) / sum(w)
    se = 1 / math.sqrt(sum(w))
    return est, est - 1.96 * se, est + 1.96 * se


cohorts = [two_arm_study(2000, randomized=False) for _ in range(8)]
trials = [two_arm_study(200, randomized=True) for _ in range(3)]
for label, group in (("8 cohort studies", cohorts), ("3 randomized trials", trials)):
    est, lo, hi = pool(group)
    print(f"{label:20s} pooled effect {est:+.3f}  95% CI [{lo:+.3f}, {hi:+.3f}]")
```

```text
8 cohort studies     pooled effect +0.407  95% CI [+0.373, +0.441]
3 randomized trials  pooled effect -0.013  95% CI [-0.197, +0.172]
```

The cohorts recover the bias $b = 0.4$ derived above, with 16,000 patients behind a narrow interval; 600 randomized patients give a wide interval that contains the truth.

## Worked example

> [!example] Weighing four pieces of evidence (all invented)
> Claim: "compound K lowers the risk of disease D". Evidence: (a) a physician reports three patients on K who never developed D; (b) K inhibits, in a cell line, a pathway implicated in D; (c) a retrospective cohort of 20,000 health records finds 30 % fewer diagnoses of D among K users, risk ratio (RR) 0.70, 95 % CI 0.62 to 0.79; (d) a randomized trial of 1,200 participants finds RR 0.96, 95 % CI 0.78 to 1.18.
> 1. **Classify.** (a) case series without comparison; (b) laboratory experiment, indirect for a human outcome; (c) observational cohort; (d) randomized controlled trial.
> 2. **Starting certainty (GRADE).** (d) starts high, (c) starts low; (b) would be rated down for indirectness; (a) estimates no effect at all.
> 3. **Do (c) and (d) agree?** No: the trial's interval excludes RR 0.70, since its lower bound is 0.78. A 30 % reduction is incompatible with the trial.
> 4. **Explain the conflict.** People who choose a preventive compound often differ from those who do not (diet, access to care): the structure of the simulation above, where the cohort estimate measures the confounder.
> 5. **Conclude.** If the trial has no serious limitation, the best supported statement is "no large effect of K on D"; the cohort result becomes a lesson in [[Confounding]], and the cell-line result a mechanism that did not translate.

## Common misconceptions

> [!warning] "A meta-analysis is always the strongest evidence"
> Pooling removes chance, not shared bias: eight confounded cohorts pool to a precise wrong answer (Computational representation). This is why Murad and colleagues turn systematic reviews into a lens on the evidence rather than its apex.[^murad]

> [!warning] "Observational studies are worthless"
> They start lower, not at zero, and GRADE can rate them up, for example for a large effect.[^grade] Many questions (harm from an exposure, effects of a germline variant) cannot be randomized, and Hill's viewpoints structure their judgment.[^hill]

> [!warning] "Any randomized trial beats any observational study"
> A trial can be rated down for study limitations, inconsistency, indirectness, imprecision or publication bias.[^grade] A small, unblinded trial in a different population can carry less certainty than several consistent cohorts.

> [!warning] "The hierarchy tells me whether a result is true"
> It ranks protection against error for questions of effect. Whether a claimed finding is true also depends on the prior odds and power behind it.[^ioannidis]

## Exercises

> [!question] Exercise 1 (L2)
> Order from weakest to strongest for a question of effect: cohort study, case report, randomized controlled trial, case-control study, systematic review of randomized trials, expert opinion. For each step up, name the threat that is reduced.

> [!success]- Solution
> Expert opinion, case report, case-control, cohort, randomized trial, systematic review of trials. Case report: a documented observation instead of an impression. Case-control: a comparison group. Cohort: exposure measured before the outcome. Trial: random assignment removes confounding, including by unmeasured factors. Systematic review: less chance (more data) and less selective citation, but not less shared bias.

> [!question] Exercise 2 (L2)
> Name the design: (a) genotype 3,000 patients with type 2 diabetes and 3,000 people without, and compare allele frequencies at 500,000 SNPs; (b) collect blood transcriptomes from 5,000 healthy volunteers and record who develops a disease over 10 years; (c) allocate 40 mice by random numbers to a drug or its vehicle and measure tumour volume; (d) publish the genome of one patient's tumour that responded to a drug; (e) pool 12 studies of the same variant found by a documented database search.

> [!success]- Solution
> (a) Case-control study (a GWAS is case-control in design);[^clarke] (b) prospective cohort study; (c) randomized controlled experiment, indirect evidence for a human question; (d) case report; (e) systematic review with meta-analysis. Only (c) assigns the exposure; (a), (b) and (d) are observational.

> [!question] Exercise 3 (L2)
> A field tests hypotheses with pre-study odds 1:20, power 0.5 and $\alpha = 0.05$. What fraction of its significant findings is true? What if it adopts $\alpha = 0.005$?

> [!success]- Solution
> $\mathrm{PPV} = \frac{0.5 \times 0.05}{0.5 \times 0.05 + 0.05} = \frac{0.025}{0.075} = 0.333$: two claims in three are false. With $\alpha = 0.005$: $\frac{0.025}{0.030} = 0.833$, provided power stays at 0.5 (which needs a larger sample). Check: `print(round(ppv(0.5, 0.05, 1 / 20), 3), round(ppv(0.5, 0.005, 1 / 20), 3))` prints `0.333 0.833`.

> [!question] Exercise 4 (L3, Python)
> With `two_arm_study` and `pool`, pool 2, 8 and 32 confounded cohorts of 2,000 patients each. How do the estimate and the width of the interval change? Compare with the bias derived in the Mathematical representation.

> [!success]- Solution
> ```python
> for k in (2, 8, 32):
>     est, lo, hi = pool([two_arm_study(2000, randomized=False) for _ in range(k)])
>     print(f"{k:2d} cohorts: pooled {est:+.3f}, CI width {hi - lo:.3f}")
> print("analytic bias:", round(0.7 - 0.3, 3))
> ```
> Output: `2 cohorts: pooled +0.471, CI width 0.138`, `8 cohorts: pooled +0.407, CI width 0.068`, `32 cohorts: pooled +0.404, CI width 0.034`, `analytic bias: 0.4`. Quadrupling the number of studies halves the width, as $\mathrm{SE} \propto (\sum w_k)^{-1/2}$ predicts, while the estimate converges to $0 + 0.4$, not to the true 0. More of the same design cannot fix a design flaw; recording $Z$ and adjusting for it could ([[Causality#Mathematical representation]]).

> [!question] Exercise 5 (L3)
> Rate with GRADE. (a) Five randomized trials of a drug, all unblinded with outcomes judged by unblinded investigators, whose results point in opposite directions. (b) Four cohort studies, consistent, each finding a very large reduction in risk (RR about 0.2) with narrow intervals.

> [!success]- Solution
> (a) Start high; rate down for study limitations (risk of bias from unblinded assessment) and for inconsistency: two levels, giving **low** certainty. (b) Start low; no reason to rate down is given, and a large magnitude of effect is a reason to rate up: **moderate** certainty is defensible.[^grade] Design rank alone would have put (a) above (b); the rating reverses it.

## Mastery checklist

- [ ] 1 Recognized: I can name the rungs from anecdote to meta-analysis and say which are observational.
- [ ] 2 Understood: I can say which threat each rung removes, why randomization is the decisive step, and why the ranking is for questions of effect only.
- [ ] 3 Practiced: I can compute the PPV of a claimed finding and show by simulation that pooling biased studies gives a precise wrong answer.
- [ ] 4 Applied: I rated the evidence behind a real claim (a variant's effect, a drug target, a tool comparison) with GRADE's starting points and rating factors.
- [ ] 5 Explained: I can explain Murad's revised pyramid, why certainty belongs to a body of evidence, and how prior odds and design combine.

## References

[^murad]: [[Murad 2016 - New Evidence Pyramid]], *Evidence-Based Medicine*.
[^grade]: [[Guyatt 2008 - GRADE - An Emerging Consensus on Rating Quality of Evidence and Strength of Recommendations]], *BMJ*, with the companion article of the same series (*BMJ* 336:995-998, 2008) for the rating factors.
[^ioannidis]: [[Ioannidis 2005 - Why Most Published Research Findings Are False]], *PLoS Medicine*.
[^os1]: [[Introductory Statistics (OpenStax)]], 2nd ed., ch. 1 "Sampling and Data", experimental design.
[^gusenbauer]: [[Gusenbauer 2020 - Which Academic Search Systems Are Suitable for Systematic Reviews or Meta-Analyses]], *Research Synthesis Methods*.
[^hill]: [[Hill 1965 - The Environment and Disease - Association or Causation]], *Proceedings of the Royal Society of Medicine*.
[^nelson]: [[Nelson 2015 - The Support of Human Genetic Evidence for Approved Drug Indications]], *Nature Genetics*.
[^weber]: [[Weber 2019 - Essential Guidelines for Computational Method Benchmarking]], *Genome Biology*.
[^mann]: [[Mann 2003 - Observational Research Methods - Cohort, Cross Sectional, and Case-Control Studies]], *Emergency Medicine Journal*.
[^clarke]: [[Clarke 2011 - Basic Statistical Analysis in Genetic Case-Control Studies]], *Nature Protocols*.
