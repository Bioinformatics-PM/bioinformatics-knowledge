---
aliases:
  - QRP
  - Questionable Research Practices
  - Pratique de recherche douteuse
tags:
  - type/concept
  - domain/scientific-practice
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Hypothesis]]"
  - "[[Hypothesis Testing]]"
  - "[[P-Value]]"
  - "[[Publication Bias]]"
  - "[[P-Hacking]]"
related:
  - "[[Research Misconduct]]"
  - "[[Research Integrity]]"
  - "[[Reproducibility Crisis]]"
  - "[[Analytical Flexibility]]"
  - "[[Preregistration]]"
  - "[[Reporting Guideline]]"
  - "[[Open Science]]"
  - "[[Multiple Testing Correction]]"
  - "[[Confirmation Bias]]"
projects: []
sources:
  - "[[Kerr 1998 - HARKing - Hypothesizing After the Results Are Known]]"
  - "[[John 2012 - Measuring the Prevalence of Questionable Research Practices With Incentives for Truth Telling]]"
  - "[[Goldacre 2019 - COMPare - A Prospective Cohort Study Correcting and Monitoring 58 Misreported Trials in Real Time]]"
  - "[[On Being a Scientist (National Academies)]]"
  - "[[Reproducibility and Replicability in Science (National Academies)]]"
  - "[[Ioannidis 2005 - Why Most Published Research Findings Are False]]"
  - "[[Gelman 2014 - The Statistical Crisis in Science]]"
---

# Questionable Research Practice

> [!abstract]
> A questionable research practice uses the freedom a researcher has in collecting, analysing and reporting data to make a result look stronger than the evidence allows: nothing is faked, so it is not misconduct, but the reported p-values and effect sizes lose their meaning.

## Definition

**Questionable research practices (QRPs)** are choices in data collection, analysis and reporting that bias what is reported toward positive, clean, confirmatory results, without being fabrication, falsification or plagiarism, the three acts that define research misconduct.[^obas] John and colleagues describe them as less flagrant than misconduct but possibly more prevalent and, in the end, more damaging.[^john] This note covers four of them: **HARKing**, **selective reporting**, **optional stopping** and **outcome switching**. Trying analyses until p < 0.05 has its own note, [[P-Hacking]]; leaving whole studies unpublished is [[Publication Bias]].

## Why it matters

- An omics analysis has many outcomes (thousands of genes, pathways, phenotypes) and many analysis choices (filters, normalization, tool, threshold). Both multiply the room for QRPs ([[Analytical Flexibility]]).
- Public datasets are explored before they are "tested": a hypothesis suggested by a GEO dataset and then tested on the same dataset is HARKing by construction.
- Registered trials, including biomarker and pharmacogenomic trials, can be compared with their protocol, so outcome switching is measurable there.[^goldacre]
- QRPs are invisible in the paper itself. You detect them by comparing it with protocols, registries, data and code ([[Open Science]], [[Critical Appraisal]]).
- Biased analysis and reporting choices lower the probability that a claimed finding is true, one of the mechanisms behind the [[Reproducibility Crisis]].[^ioannidis][^nasem]

## Core (L2)

### Four practices

| Practice | What is done | Why the reported evidence is wrong | Honest alternative |
|---|---|---|---|
| **HARKing** (Hypothesizing After the Results are Known) | A hypothesis formed after seeing the results is presented as if it had been stated before the study[^kerr] | The data that suggested the hypothesis cannot also test it; readers believe a prediction succeeded | Report it as exploratory; test it on new data |
| **Selective reporting** | Only the measures, conditions, analyses or studies that "worked" are reported[^john] | Each test has false positive rate $\alpha$, but the one shown is the best of $k$ | Report every measured outcome, or at least how many were tested |
| **Optional stopping** | Deciding to collect more data, or to stop, after looking at whether the result is significant[^john] | Every look is one more chance of a false positive | Fix the sample size in advance, or plan the looks with a stricter threshold |
| **Outcome switching** | A trial reports outcomes other than those pre-specified in its protocol or registry entry, without saying so[^goldacre] | The "primary" outcome is chosen from the results | Report the pre-specified outcomes; declare and justify any change |

```mermaid
flowchart LR
    P["Plan: hypothesis,<br/>outcomes, sample size"] --> C["Collect"] --> A["Analyse"] --> R["Report"]
    C -. "peek, then add or stop" .-> OS["optional stopping"]
    A -. "keep what worked" .-> SR["selective reporting"]
    R -. "new primary outcome" .-> SW["outcome switching"]
    R -. "post hoc idea told as a prediction" .-> H["HARKing"]
```

### Why they are not misconduct

Misconduct means fabricating data, falsifying them, or plagiarizing.[^obas] In a QRP every number shown is real: the distortion lies in **which** numbers are shown, **when** data collection stopped and **how** the story is framed. Each step has an innocent-sounding reason ("the other measures were noisy", "we needed a bit more power"), it is often taken without intent to deceive, and it has long been common. In a survey of US academic psychologists (5,964 contacted, 2,155 respondents), self-admission rates were high, and the estimated prevalence of some practices approached 100%, suggesting a de facto norm; the same survey listed falsifying data, which is misconduct, as the extreme item.[^john]

### Why they are still harmful

- **False positives.** A p-value is calibrated for one test chosen in advance. Reporting the best of $k$ outcomes, or testing after every batch, makes the real false positive rate far exceed $\alpha$ (figure; derivation below).
- **Inflated effects.** A result kept *because* it crossed a threshold is one whose noise pushed it up, so its [[Effect Size]] is overestimated and replications find less.
- **Theory built on noise.** Kerr lists a dozen costs of HARKing, among them turning a chance finding (a Type I error) into theory that later work struggles to remove.[^kerr]
- **Invisible to readers.** What was not reported cannot be seen. COMPare checked every trial published over six weeks in five leading medical journals against its protocol or registry: 58 trials misreported their outcomes, with on average 5.4 new outcomes added per trial without declaration.[^goldacre]

![[questionable-research-practice-false-positive-rate.svg]]

### Remedies, in one line each

- [[Preregistration]] (L3) and trial registries freeze hypotheses, outcomes and sample size before the data exist, which makes HARKing and outcome switching detectable.
- [[Reporting Guideline|Reporting guidelines]] ask that every pre-specified outcome be reported and changes declared; COMPare used CONSORT as its standard.[^goldacre]
- [[Open Science]]: shared data and code let anyone run the analyses that were not reported.
- Label each analysis as confirmatory or exploratory, and correct for the number of tests ([[Multiple Testing Correction]]).

## Advanced (L3)

- **Forking paths without fishing.** Gelman and Loken argue that analysis choices that depend on the data act as multiple comparisons even when the researcher runs a single analysis and never feels they are fishing.[^gelman] What matters is the set of analyses that *would* have been run had the data been different. This turns QRPs from a question of behaviour into a property of flexible pipelines, the subject of [[Analytical Flexibility]].
- **Looking at data is not the fault; ignoring the looks is.** With $k$ planned looks each tested at $\alpha / k$, the overall false positive rate stays at most $\alpha$ (union bound below; Exercise 4). The price is lower power at each look ([[Statistical Power]]).
- **Reanalysis of public data.** A hypothesis found while exploring a dataset needs independent confirmation: another cohort, or a held-out part set aside **before** any exploration. Splitting a dataset after exploring all of it does not create independence.
- **Genome-wide selection.** Publishing the top genes of 20,000 tests is selective reporting unless the selection rule and the number of tests are stated. Controlling the [[False Discovery Rate]] makes the selection part of the declared method.

## Mathematical representation

Let $H_1, \dots, H_k$ be true null hypotheses, each tested at level $\alpha$, and $E_j = \{p_j \le \alpha\}$ the event "test $j$ is significant", so $P(E_j) = \alpha$.

- **Selective reporting.** If the $k$ tests are independent, the probability that at least one is significant, and therefore reportable, is
$$P\Big(\bigcup_{j=1}^{k} E_j\Big) = 1 - (1 - \alpha)^k .$$
With $\alpha = 0.05$: $0.226$ for $k = 5$, $0.401$ for $k = 10$. Correlated outcomes inflate less, but the rate still exceeds $\alpha$ unless the outcomes always agree.
  > [!tip] In plain words
  > When there is no real effect, one test avoids a false alarm with probability $1 - \alpha$, and all $k$ avoid it with this number multiplied by itself $k$ times. The rest is the chance of at least one: 64 % for 20 tests at 5 %.
- **HARKing** is the same calculation with $k$ = the number of candidate hypotheses the data could have suggested: the reported "test" is the best fit among them.
- **Optional stopping.** Looks at sample sizes $n_1 < n_2 < \dots < n_k$ give events $E_1, \dots, E_k$ on overlapping data. The error rate $P(\bigcup E_j)$ is above $\alpha$ for $k \ge 2$, and below $1 - (1 - \alpha)^k$ because successive tests share data and are positively correlated.
- **Union bound.** For any events, $P(\bigcup E_j) \le \sum_j P(E_j)$. Testing each look or outcome at $\alpha / k$ therefore guarantees an overall rate of at most $\alpha$ (the Bonferroni argument of [[Multiple Testing Correction]]).

## Computational representation

A simulation with no true effect: two groups drawn from the same normal distribution, compared by a z-test with known variance. Standard library only, seeded.

```python
import math
import random
from statistics import NormalDist, fmean

Z = NormalDist()


def z_test_p(x: list[float], y: list[float]) -> float:
    """Two-sided p-value of a two-sample z-test, unit variance known."""
    z = (fmean(x) - fmean(y)) / math.sqrt(1 / len(x) + 1 / len(y))
    return 2 * (1 - Z.cdf(abs(z)))


def null_sample(rng: random.Random, n: int) -> list[float]:
    return [rng.gauss(0, 1) for _ in range(n)]


def selective_reporting(rng, k=5, n=20, alpha=0.05) -> bool:
    """k null outcomes; the study 'works' if any one of them is significant."""
    return any(z_test_p(null_sample(rng, n), null_sample(rng, n)) < alpha
               for _ in range(k))


def optional_stopping(rng, looks=5, batch=10, alpha=0.05) -> bool:
    """Add a batch per group, test, stop as soon as p < alpha (no true effect)."""
    x, y = [], []
    for _ in range(looks):
        x += null_sample(rng, batch)
        y += null_sample(rng, batch)
        if z_test_p(x, y) < alpha:
            return True
    return False


rng = random.Random(1998)
reps = 20_000
print("one pre-specified outcome:", sum(selective_reporting(rng, k=1) for _ in range(reps)) / reps)
print("any of 5 outcomes        :", sum(selective_reporting(rng, k=5) for _ in range(reps)) / reps)
print("analytic 1 - 0.95**5     :", round(1 - 0.95 ** 5, 4))
print("test after each of 5 batches:", sum(optional_stopping(rng) for _ in range(reps)) / reps)
```

```text
one pre-specified outcome: 0.05005
any of 5 outcomes        : 0.22285
analytic 1 - 0.95**5     : 0.2262
test after each of 5 batches: 0.1428
```

One honest test keeps its 5%. Reporting the best of five outcomes gives 22%, matching the formula; peeking after each of five batches gives 14%, between $\alpha$ and the independent case, as predicted. The figure above repeats this for $k = 1$ to $10$.

## Worked example

> [!example] Comparing a trial report with its registry entry (invented trial)
> **Registry, before enrolment.** Primary: change in HbA1c at 26 weeks. Secondary: weight change at 26 weeks; number of hypoglycaemic events; quality-of-life score.
> **Publication.** Primary: change in HbA1c at 12 weeks (p = 0.03). Secondary: weight change at 26 weeks; proportion of patients with HbA1c < 7%; blood pressure.
> 1. **Primary outcome.** The time point moved from 26 to 12 weeks with no explanation: outcome switching.
> 2. **Pre-specified secondary outcomes.** Weight is reported as planned; hypoglycaemia and quality of life are missing: selective reporting.
> 3. **New outcomes.** HbA1c < 7% and blood pressure were never pre-specified and are not flagged as post hoc: 2 undeclared additions.
> 4. **Tally.** 1 of 4 pre-specified outcomes correctly reported, 1 switched, 2 missing, 2 added. A correct report presents the 26-week HbA1c as primary whatever its p-value, reports all secondaries, and labels the additions as exploratory.
> 5. **Discussion.** "As hypothesized, the drug acts early" would add HARKing if the early time point was chosen after the results were seen.

## Common misconceptions

> [!warning] "No data were invented, so the result is sound"
> Misconduct and soundness are different questions. Every number can be real while the selection of numbers makes the conclusion unreliable: a 22% false positive rate behind a reported p < 0.05 is not sound evidence.

> [!warning] "Exploratory analysis is a questionable practice"
> Exploration is how new hypotheses are found. The QRP is presenting an exploratory finding as a confirmed prediction (HARKing). Label it, and confirm it on new data.

> [!warning] "More data can only make a result more reliable"
> A larger sample planned in advance is better. A sample size chosen by watching the p-value is the problem: five looks raised the false positive rate from 5% to 14% in the simulation, whatever the final $n$.

> [!warning] "A trial may never change its outcomes"
> Changes can be justified, for example when an outcome becomes impossible to measure. What reporting standards require is that the change be declared and explained; COMPare counted undeclared changes.[^goldacre]

## Exercises

> [!question] Exercise 1 (L2)
> Classify each case as HARKing, selective reporting, optional stopping, outcome switching, misconduct, or acceptable practice.
> a. Six phenotypes are measured in knockout mice; the paper reports the one with p = 0.01 and does not mention the other five.
> b. With 10 samples per group, p = 0.08; four more samples per group are sequenced, giving p = 0.04, and sequencing stops.
> c. The introduction predicts a sex-specific effect that the authors discovered while exploring the data.
> d. A trial registered overall survival as primary and reports progression-free survival as primary, without comment.
> e. A student replaces outlying measurements with values that fit the trend.
> f. A preregistered study adds a sensitivity analysis and labels it as post hoc.

> [!success]- Solution
> a. Selective reporting (best of $k = 6$; false positive rate up to $1 - 0.95^6 = 0.26$ if independent). b. Optional stopping: the decision to add data depended on the p-value. c. HARKing. d. Outcome switching. e. Falsification: research misconduct, not a QRP, because recorded data were changed.[^obas] f. Acceptable: the analysis is disclosed and labelled, so readers can weigh it.

> [!question] Exercise 2 (L2)
> A study tests 10, then 20, independent outcomes with no true effect at $\alpha = 0.05$ and reports any significant one. Compute the probability of at least one false positive. Which per-outcome threshold keeps it at most 0.05 by the union bound?

> [!success]- Solution
> $1 - 0.95^{10} = 0.401$ and $1 - 0.95^{20} = 0.642$. The union bound gives thresholds $0.05/10 = 0.005$ and $0.05/20 = 0.0025$. For independent tests, the exact thresholds $1 - 0.95^{1/k}$ are $0.00512$ and $0.00256$, barely larger: the union bound loses little when $\alpha$ is small.

> [!question] Exercise 3 (L2)
> Rewrite honestly: "We hypothesized that gene *X* would be upregulated only in female patients, and the data confirmed it (p = 0.02)", knowing the sex split was tried after an overall comparison was not significant.

> [!success]- Solution
> "The overall comparison was not significant (p = …). In an exploratory analysis not planned before data collection, upregulation of *X* was observed in female patients (p = 0.02, uncorrected, one of several subgroups examined). This hypothesis requires confirmation in an independent cohort." The rewrite reports the planned result, says the subgroup was chosen after seeing data, and gives the number of subgroups so readers can judge the multiplicity.[^kerr]

> [!question] Exercise 4 (L3, Python)
> With `optional_stopping` from the code above, estimate the false positive rate for 1, 2, 5 and 10 looks, testing each look at $\alpha = 0.05$ and at $0.05/\text{looks}$. Explain both trends.

> [!success]- Solution
> ```python
> rng = random.Random(2012)
> reps = 10_000
> for looks in (1, 2, 5, 10):
>     naive = sum(optional_stopping(rng, looks=looks) for _ in range(reps)) / reps
>     strict = sum(optional_stopping(rng, looks=looks, alpha=0.05 / looks) for _ in range(reps)) / reps
>     print(f"{looks:>2} looks  alpha per look 0.05: {naive:.3f}   0.05/looks: {strict:.3f}")
> ```
> ```text
>  1 looks  alpha per look 0.05: 0.050   0.05/looks: 0.050
>  2 looks  alpha per look 0.05: 0.081   0.05/looks: 0.041
>  5 looks  alpha per look 0.05: 0.139   0.05/looks: 0.033
> 10 looks  alpha per look 0.05: 0.192   0.05/looks: 0.025
> ```
> Unadjusted looks keep adding chances, so the rate grows with $k$. With $\alpha / k$ the union bound guarantees at most 0.05, and the rate falls further below it as $k$ grows, because looks on overlapping data are correlated and the bound counts their overlap twice: the correction is valid but conservative.

> [!question] Exercise 5 (L3)
> You plan to test a hypothesis on a public RNA-seq dataset of 200 tumours that you have not opened yet, and you will certainly want to explore it too. Design a procedure that keeps one honest confirmatory test.

> [!success]- Solution
> Before opening the data: write the hypothesis, the outcome, the test and the filtering rules, and timestamp them ([[Preregistration]]); randomly split the samples, e.g. 100 for exploration and 100 for confirmation, with a recorded seed, and do not open the confirmation half. Explore freely on the first half. Run the pre-specified test once on the second half and report both phases, labelled. If the whole dataset has already been examined, a split is no longer blind: confirmation then needs an independent cohort.

## Mastery checklist

- [ ] 1 Recognized: I can name HARKing, selective reporting, optional stopping and outcome switching.
- [ ] 2 Understood: I can explain why each inflates false positives, and why they are not fabrication, falsification or plagiarism.
- [ ] 3 Practiced: I can derive $1 - (1 - \alpha)^k$ and the union bound, and simulate optional stopping with a seeded generator.
- [ ] 4 Applied: I compared a real trial report or reanalysis paper with its registry or protocol and listed every discrepancy.
- [ ] 5 Explained: I can teach the forking-paths argument, when looking at data is legitimate, and how preregistration and open data make QRPs visible.

## References

[^kerr]: [[Kerr 1998 - HARKing - Hypothesizing After the Results Are Known]], *Personality and Social Psychology Review*.
[^john]: [[John 2012 - Measuring the Prevalence of Questionable Research Practices With Incentives for Truth Telling]], *Psychological Science*.
[^goldacre]: [[Goldacre 2019 - COMPare - A Prospective Cohort Study Correcting and Monitoring 58 Misreported Trials in Real Time]], *Trials*.
[^obas]: [[On Being a Scientist (National Academies)]], 3rd ed. (2009), treatment of research misconduct.
[^nasem]: [[Reproducibility and Replicability in Science (National Academies)]], treatment of the sources of non-replicability.
[^ioannidis]: [[Ioannidis 2005 - Why Most Published Research Findings Are False]], *PLOS Medicine*.
[^gelman]: [[Gelman 2014 - The Statistical Crisis in Science]], *American Scientist*.
