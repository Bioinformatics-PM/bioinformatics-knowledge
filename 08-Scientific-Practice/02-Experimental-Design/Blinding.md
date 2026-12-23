---
aliases:
  - Masking
  - Blind Experiment
  - Double-Blind
  - Single-Blind
  - Blind Analysis
  - Insu
  - En aveugle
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
  - "[[Confirmation Bias]]"
  - "[[Randomization]]"
  - "[[Hypothesis Testing]]"
related:
  - "[[Randomized Controlled Trial]]"
  - "[[Preregistration]]"
  - "[[P-Hacking]]"
  - "[[Measurement Error]]"
  - "[[Selection Bias]]"
  - "[[Confounding]]"
  - "[[Permutation Test]]"
  - "[[Data Leakage]]"
projects:
  - "[[05-sequence-search]]"
sources:
  - "[[Introductory Statistics (OpenStax)]]"
  - "[[Holman 2015 - Evidence of Experimental Bias in the Life Sciences - Why We Need Blind Data Recording]]"
  - "[[MacCoun 2015 - Blind Analysis - Hide Results to Seek the Truth]]"
  - "[[Nickerson 1998 - Confirmation Bias - A Ubiquitous Phenomenon in Many Guises]]"
  - "[[Experimental Design for Laboratory Biologists (Lazic)]]"
---

# Blinding

> [!abstract]
> Blinding hides which unit received which treatment from the people who handle, measure and analyse the units, so that what they expect cannot leak into what they record: it removes a bias that no sample size and no statistical test can remove.

## Definition

**Blinding** (masking) keeps the people involved in a study unaware of the treatment each unit received until measurements and analysis decisions are fixed. In a **single-blind** study the subjects do not know their group; in a **double-blind** study neither the subjects nor the researchers who interact with them know; in human studies a **placebo** makes the control treatment indistinguishable from the real one.[^stat1] In laboratory biology, where animals and cells have no expectations, the people to blind are those who handle units, record data and analyse them.[^lazic] The bias being prevented is mostly unwitting: people seek and interpret evidence in ways partial to what they expect ([[Confirmation Bias]]).[^nickerson]

## Why it matters

- **Measured effect of not blinding.** Text mining of life-science papers in PubMed, and a comparison of paired studies on similar questions, found that blind data recording is uncommon and that non-blind studies report larger effect sizes and more significant p-values.[^holman]
- **Biology is full of judgment calls**: histology and behaviour scores, colony counts, gel band calls, choosing a region of interest in an image, flagging outliers, annotating single-cell clusters. Each is a place where an expected answer can tip ambiguous cases.
- **Analysts are observers too.** Quality filters, normalization, outlier removal and model choices made while watching the group difference drift toward the hoped-for result ([[P-Hacking]]). Blind analysis, used in particle physics and cosmology, finishes and debugs every analytical decision before the result is revealed.[^maccoun]
- **Benchmarks.** In [[05-sequence-search]], judging whether a hit is a true homolog without seeing which method reported it keeps the benchmark from favouring the author's own method.

## Core (L2)

### Who can be blinded

| Role | What they could bias if they knew | How to blind |
|---|---|---|
| Participants (humans) | reported symptoms, behaviour | placebo, identical-looking treatments[^stat1] |
| Experimenters, caregivers | handling, dosing care, housing, timing | coded cages and tubes prepared by a third person |
| Outcome assessors | scores, measurements, which cells or fields to image | coded samples, randomized scoring order, renamed image files |
| Data analysts | QC thresholds, outlier calls, normalization, model choice | recoded or scrambled group labels until the pipeline is frozen ([[Confirmation Bias]]) |

Blinding protects what happens **after** allocation; [[Randomization]] protects the allocation itself. They work together: the randomization list is also the unblinding key, kept by someone who does not handle or score units. Hiding upcoming allocations from whoever enrols units is a related safeguard in clinical trials ([[Randomized Controlled Trial]]).

### The workflow

```mermaid
flowchart LR
    K["Key holder<br/>randomizes, assigns codes"] --> H["Handler<br/>treats coded units"]
    H --> A["Assessor<br/>scores codes S01 to S24<br/>in random order"]
    A --> L["Scores locked<br/>(dated file)"]
    L --> P["Analyst<br/>runs the pre-specified pipeline"]
    P --> U["Unblind:<br/>join codes to groups"]
    K -.->|"key released only now"| U
```

### When full blinding is impossible

A knockout with an obvious phenotype, surgery versus sham, a drug with visible side effects: the handler will know. Blind whoever can still be blinded (the assessor of a separate endpoint, the analyst), prefer objective and automated outcomes, and report who was and was not blinded. Partial blinding removes the biases of the blinded roles.

## Advanced (L3)

**Bias does not shrink with $n$.** Noise averages out as samples accumulate; a systematic tilt in how one group is measured does not. With enough samples, any assessment bias becomes "significant": a bias of 0.2 standard deviations gives a false-positive rate of 7 % with 10 units per group and above 50 % with 200 (Exercise 2). Large omics and imaging studies need blinding more, not less.

**Blind analysis.** MacCoun and Perlmutter describe procedures in which the computer or a colleague hides the identity of the data or shifts values by a hidden amount until every analytical decision is made and every program debugged; only then is the result revealed, and the analysis is not changed afterwards. They distinguish it from double-blinding of subjects and experimenters.[^maccoun] For a bioinformatics pipeline, the equivalent is to tune QC and normalization on recoded or permuted labels, freeze the code under version control, then unblind once ([[Confirmation Bias]] gives a full RNA-seq plan; [[Permutation Test]], [[Preregistration]]).

**Checking the blind.** Ask assessors, after scoring, to guess each unit's group. Guesses no better than chance support the blinding; guesses far better than chance reveal that the phenotype or the handling unblinded them (Exercise 3).

## Mathematical representation

Let $g_i \in \{0, 1\}$ be the treatment of unit $i$, $y_i$ its true outcome and $m_i$ the recorded value. An unblinded assessor records

$$m_i = y_i + b\, g_i + e_i, \qquad E[e_i] = 0,$$

where $b$ is the assessment bias toward the expected direction. Then $E[\bar m_T - \bar m_C] = \tau + b$: the bias adds to the true effect $\tau$. With $n$ units per group and outcome SD $\sigma$, the test statistic has standard error $\mathrm{SE} = \sigma \sqrt{2/n}$, and when $\tau = 0$ the probability of rejecting at level $\alpha$ is

$$P(\text{reject}) = \Phi\!\left(-z_{1 - \alpha/2} + \frac{b}{\mathrm{SE}}\right) + \Phi\!\left(-z_{1 - \alpha/2} - \frac{b}{\mathrm{SE}}\right) \xrightarrow[n \to \infty]{} 1,$$

with $\Phi$ the standard normal CDF. A blinded assessor cannot condition errors on $g_i$: whatever their individual biases $b_i$, these are independent of $g_i$ under randomization, so $E[\bar b_T - \bar b_C] = 0$ and they only add noise.

> [!tip] In plain words
> The recorded value is the true one, plus a push $b$ given only to the treated units ($g_i = 1$), plus a random error. Over many units the random errors average out; the push does not.
>
> The two terms are the chances of crossing the upper and lower limits of the test. Without bias, they add up to $\alpha$. With a bias of twice the standard error, a 5 % test gives false alarms about 52 % of the time.

## Computational representation

A blinding key with the standard library: the scorer receives neutral codes in random order, and the code-to-group table stays with someone else.

```python
import random

def blind_codes(samples: list[str], rng: random.Random, prefix: str = "S") -> dict[str, str]:
    """Key held by a third person: sample -> neutral code, codes given in a random order."""
    order = rng.sample(samples, k=len(samples))
    return {s: f"{prefix}{i:02d}" for i, s in enumerate(order, start=1)}

group_of = {f"ctrl_{i}": "control" for i in range(1, 5)} | {f"ko_{i}": "knockout" for i in range(1, 5)}
key = blind_codes(list(group_of), random.Random(2015))
print("scorer's sheet:", sorted(key.values()))          # codes only, no group, no sample name
unblind = {code: group_of[s] for s, code in key.items()}   # used once, after scores are locked
print("key (kept apart):", dict(sorted(unblind.items())))
```

```text
scorer's sheet: ['S01', 'S02', 'S03', 'S04', 'S05', 'S06', 'S07', 'S08']
key (kept apart): {'S01': 'control', 'S02': 'knockout', 'S03': 'knockout', 'S04': 'control', 'S05': 'knockout', 'S06': 'control', 'S07': 'knockout', 'S08': 'control'}
```

Then a simulation of what an unblinded scorer does to a null study. Lesion severity is scored 0 to 4 in 15 control and 15 treated animals; the treatment does nothing. The blinded scorer rounds the true severity; the unblinded scorer resolves only the ambiguous cases (true value near the middle between two grades) toward the expected result, "worse" for controls and "better" for treated animals. 20,000 experiments, Mann-Whitney test ([[Wilcoxon Rank-Sum Test]]):

```python
import numpy as np
from scipy import stats

def score_experiments(n: int, n_experiments: int, blinded: bool, rng: np.random.Generator) -> tuple[float, float]:
    """Null study scored on a 0-4 scale; an unblinded scorer resolves ambiguous cases toward the expected result."""
    latent = rng.normal(2.0, 1.0, (n_experiments, 2, n))      # true severity, identical in both groups
    score = np.round(latent)
    if not blinded:
        frac = latent - np.floor(latent)
        ambiguous = (frac > 0.35) & (frac < 0.65)
        score[:, 0] = np.where(ambiguous[:, 0], np.ceil(latent[:, 0]), score[:, 0])    # controls: "worse"
        score[:, 1] = np.where(ambiguous[:, 1], np.floor(latent[:, 1]), score[:, 1])   # treated: "better"
    score = np.clip(score, 0, 4)
    p = stats.mannwhitneyu(score[:, 0], score[:, 1], axis=1).pvalue
    return float(np.mean(p < 0.05)), float(np.mean(score[:, 0] - score[:, 1]))

rng = np.random.default_rng(1998)
for blinded in (True, False):
    fpr, diff = score_experiments(15, 20_000, blinded, rng)
    print(f"{'blinded' if blinded else 'unblinded':9s} scorer: false-positive rate {fpr:.3f}, "
          f"mean score difference control - treated {diff:+.2f}")
```

```text
blinded   scorer: false-positive rate 0.047, mean score difference control - treated +0.00
unblinded scorer: false-positive rate 0.113, mean score difference control - treated +0.29
```

The unblinded scorer is honest on 70 % of the animals and only breaks ties the "expected" way; that alone more than doubles the false-positive rate and manufactures a treatment effect of 0.29 grade. This is the pattern Holman and colleagues found in the literature: larger effects and smaller p-values without blinding.[^holman]

## Worked example

> [!example] Blinding a histology study of a knockout mouse (invented)
> 10 knockout and 10 wild-type mice; liver fibrosis is scored 0 to 4 on stained sections. The knockout has no visible phenotype.
> 1. **Key holder.** A colleague not involved in scoring randomizes cage positions and euthanasia order, labels animals M01 to M20, and keeps the genotype table.
> 2. **Coding images.** Slide scans are renamed with new random codes (S01 to S20) by a script; file metadata that contain the genotype (folder names, original file names) are removed.
> 3. **Scoring.** Two scorers score the codes in a random order, independently, using written criteria for each grade; scores are saved to a dated, read-only file.
> 4. **Blind check.** Each scorer guesses the genotype of each slide; the proportion of correct guesses is compared with 1/2.
> 5. **Unblind.** The analyst runs the pre-specified test on the locked scores, then joins the key. Disagreements between scorers are resolved before unblinding, never after.

## Common misconceptions

> [!warning] "I know my own biases, so I do not need to be blinded"
> The bias is mostly unwitting: people do not notice that they are weighing evidence in favour of what they expect.[^nickerson] Its effect is visible across the literature, not within one person's experience.[^holman]

> [!warning] "Automated measurement is already blind"
> Software executes human choices: the region of interest, the threshold, the segmentation parameters, which images to discard. Make those choices on coded data.

> [!warning] "Blinding is for clinical trials"
> Holman and colleagues' evidence comes from the life-science literature at large, not from clinical trials alone;[^holman] any step where a person records or judges data can be blinded, usually at little cost.

> [!warning] "If the handler cannot be blinded, blinding is pointless"
> Blinding each role removes that role's bias. An unblinded handler with a blinded assessor and analyst is far better than no blinding.

## Exercises

> [!question] Exercise 1 (L2)
> Who should be blinded, and how? (a) Counting colonies on plates from a mutant and a wild-type strain. (b) An open-field behaviour test after a drug injection in mice. (c) Annotating clusters of single-cell data from patients and controls. (d) A knockout mouse that is visibly hairless, with tumour weight as the outcome.

> [!success]- Solution
> (a) The counter: a colleague relabels plates with codes; counting order randomized, or automated counting with parameters fixed on coded plates. (b) The person injecting (syringes prepared and coded by a third person) and the scorer of the videos (coded files); the tracking software's settings fixed before unblinding. (c) The annotator: annotate clusters with condition labels hidden, then reveal which samples contribute to each cluster. (d) The handler cannot be blinded; blind the person who dissects and weighs tumours if tumours are removed and coded by someone else, and the analyst; report the handler as unblinded.

> [!question] Exercise 2 (L2, Python)
> Using the formula of the Mathematical representation, compute the false-positive rate of a two-group comparison with no true effect and an assessment bias of 0.2 SD, for 10, 50, 200 and 1,000 units per group.

> [!success]- Solution
> ```python
> from statistics import NormalDist
>
> def rejection_rate(bias_sd: float, n: int, alpha: float = 0.05) -> float:
>     """P(|z| > z_crit) for a two-group comparison with n per group, no true effect, measurement bias in SD units."""
>     z = NormalDist().inv_cdf(1 - alpha / 2)
>     shift = bias_sd / (2 / n) ** 0.5
>     return NormalDist().cdf(-z + shift) + NormalDist().cdf(-z - shift)
>
> for n in (10, 50, 200, 1000):
>     print(f"n = {n:4d} per group: false-positive rate {rejection_rate(0.2, n):.3f}")
> ```
>
> ```text
> n =   10 per group: false-positive rate 0.073
> n =   50 per group: false-positive rate 0.170
> n =  200 per group: false-positive rate 0.516
> n = 1000 per group: false-positive rate 0.994
> ```
>
> A bias invisible in a small study becomes a near-certain false discovery in a large one. More data makes an unblinded study more confidently wrong.

> [!question] Exercise 3 (L3, Python)
> After scoring 30 coded slides (15 per group), an assessor guesses the group of each and is right 22 times. Is the blind credible?

> [!success]- Solution
> Under a working blind, the number of correct guesses is $\mathrm{Binomial}(30, 1/2)$. The one-sided p-value is $P(K \ge 22)$:
>
> ```python
> from math import comb
> p_guess = sum(comb(30, k) for k in range(22, 31)) / 2 ** 30
> print(round(p_guess, 4))   # 0.0081
> ```
>
> Guessing this well by chance is unlikely (p = 0.008): something (phenotype, handling marks, file names) revealed the groups. Find the leak, and treat the scores as partially unblinded in the report.

> [!question] Exercise 4 (L3)
> Design a blind analysis for an RNA-seq differential expression study of 12 treated and 12 control samples: which decisions are made blind, how, and what happens if a bug is found after unblinding? How does this differ from preregistration?

> [!success]- Solution
> Blind decisions: sample QC and outlier removal, filtering thresholds, normalization, covariates (batch, RIN), the model and the significance threshold. How: a colleague replaces condition labels by codes, or the analyst works on label-permuted data, so diagnostics (PCA, dispersion plots) are inspected without knowing which samples are treated; the code is committed and tagged before the true labels are joined.[^maccoun] A bug found after unblinding is fixed and reported with both results, so readers can see that the fix was not chosen for its outcome. Preregistration fixes the plan in a public, dated document before data exist; blind analysis allows data-driven choices (outlier calls, QC) but makes them without access to the answer. They combine well ([[Preregistration]], [[Confirmation Bias]]).

## Mastery checklist

- [ ] 1 Recognized: I can define blinding, single-blind and double-blind, and name the roles that can be blinded in a lab study.
- [ ] 2 Understood: I can explain why unconscious bias enters judgments of ambiguous data, and why blinding complements randomization.
- [ ] 3 Practiced: I can produce a coding key, simulate an unblinded scorer, and compute how bias inflates false positives as $n$ grows.
- [ ] 4 Applied: I blinded a real scoring or analysis step (or the evaluation of a benchmark in [[05-sequence-search]]) and checked the blind.
- [ ] 5 Explained: I can teach blind analysis, partial blinding when full blinding is impossible, and the evidence that non-blind studies report larger effects.

## References

[^stat1]: [[Introductory Statistics (OpenStax)]], 2nd ed., ch. 1 "Sampling and Data", experimental design (placebo, blinding, double-blind experiments).
[^lazic]: [[Experimental Design for Laboratory Biologists (Lazic)]], material on controlling bias in laboratory experiments, including randomization and blinding.
[^nickerson]: [[Nickerson 1998 - Confirmation Bias - A Ubiquitous Phenomenon in Many Guises]], Nickerson RS, *Review of General Psychology* 2(2):175-220.
[^holman]: [[Holman 2015 - Evidence of Experimental Bias in the Life Sciences - Why We Need Blind Data Recording]], Holman L et al., *PLoS Biology* 13(7):e1002190.
[^maccoun]: [[MacCoun 2015 - Blind Analysis - Hide Results to Seek the Truth]], MacCoun R, Perlmutter S, *Nature* 526(7572):187-189.
