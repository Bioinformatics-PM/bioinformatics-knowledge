---
aliases:
  - Observational Design
  - Cohort Study
  - Case-Control Study
  - Cross-Sectional Study
  - Étude observationnelle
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
  - "[[Causality]]"
  - "[[Sampling]]"
  - "[[Contingency Table]]"
related:
  - "[[Experimental Unit]]"
  - "[[Confounding]]"
  - "[[Selection Bias]]"
  - "[[Randomization]]"
  - "[[Effect Size]]"
  - "[[Genome-Wide Association Study]]"
  - "[[Randomized Controlled Trial]]"
  - "[[Hierarchy of Evidence]]"
projects: []
sources:
  - "[[Introductory Statistics (OpenStax)]]"
  - "[[Mann 2003 - Observational Research Methods - Cohort, Cross Sectional, and Case-Control Studies]]"
  - "[[Holland 1986 - Statistics and Causal Inference]]"
  - "[[Hill 1965 - The Environment and Disease - Association or Causation]]"
  - "[[Clarke 2011 - Basic Statistical Analysis in Genetic Case-Control Studies]]"
  - "[[Price 2006 - Principal Components Analysis Corrects for Stratification in Genome-Wide Association Studies]]"
  - "[[GTEx Portal]]"
---

# Observational Study

> [!abstract]
> In an observational study the investigator records who was exposed and what happened, without deciding who gets exposed: it can measure associations, frequencies and risks, but unlike an experiment it cannot guarantee that the groups differed only in the exposure.

## Definition

An **observational study** measures exposures (explanatory variables) and outcomes on units as they occur, without the investigator assigning the exposure. In an **experiment** the investigator assigns the treatments to the units, ideally at random, so that lurking variables are balanced between groups.[^stat1] Cohort, cross-sectional and case-control studies are the three classic observational designs.[^mann]

## Why it matters

- **Most human omics data are observational.** A genome-wide association study compares genotypes of people who have a disease with those who do not: a case-control design, analyzed with odds ratios per allele ([[Genome-Wide Association Study]]).[^clarke] Tumor versus normal comparisons, biobank cohorts and expression atlases are observational too.
- **Atlases are snapshots.** GTEx measures expression in many tissues of post-mortem donors (15,201 RNA-seq samples from 838 donors in the 2020 analysis), once per tissue and donor:[^gtex] a cross-sectional design, which says how expression varies across people, not what happens when a variable is changed.
- **Ancestry is the textbook confounder.** When cases and controls differ in ancestry, any variant whose frequency differs between populations looks associated with the disease; adjusting for principal components of the genotypes corrects for it.[^price] The simulation below builds exactly this trap.
- **Design sets the ceiling.** No analysis turns an association from observational data into a randomization-based causal estimate ([[Causality]]); knowing the design tells a bioinformatician which sentence of the abstract the data can support.

## Core (L2)

### Assigned or observed

The question that classifies a study is: **who decided the exposure?** If the investigator did, by a rule independent of the units' characteristics (random assignment), the comparison is an experiment ([[Controlled Experiment]], [[Randomization]]). If nature, the patient, the clinician or history did, it is observational, however sophisticated the measurements. Random assignment makes treated and control groups comparable on average, so the average causal effect is estimable ([[Causality]]);[^holland] without it, any factor that influenced exposure and also affects the outcome is a rival explanation ([[Confounding]]).

### Three designs

```mermaid
flowchart LR
    subgraph Cohort["Cohort: start from exposure, follow forward"]
        C1["Disease-free people,<br/>exposed and unexposed"] --> C2["Follow up<br/>over time"] --> C3["Count new cases<br/>in each group"]
    end
    subgraph CaseControl["Case-control: start from outcome, look back"]
        K1["Cases (have the disease)<br/>+ controls (do not)"] --> K2["Measure past or<br/>inherited exposure"] --> K3["Compare exposure<br/>odds"]
    end
    subgraph Cross["Cross-sectional: one time point"]
        X1["Sample of a population"] --> X2["Measure exposure and<br/>outcome together"] --> X3["Prevalence and<br/>association"]
    end
```

| Design | Units selected on | Time | Estimates | Main weakness |
|---|---|---|---|---|
| **Cohort** (prospective or historical) | exposure, or nothing | follows events forward | incidence, risks, relative risk; time order of exposure and outcome | needs many people and long follow-up for rare outcomes |
| **Case-control** | outcome | looks back | exposure odds ratio | cannot estimate risk or prevalence; choice of controls ([[Selection Bias]]) |
| **Cross-sectional** | nothing (a sample at one time) | one time point | prevalence, associations | cannot tell which factor came first |

Cohort studies suit questions of incidence, causes and prognosis and, because they follow events in time order, help separate cause from effect; cross-sectional studies measure prevalence and are quick and cheap but cannot establish which came first; case-control studies compare groups retrospectively.[^mann] A case-control study is efficient for **rare** outcomes: with an incidence of 1 in 2,000, a cohort must follow 100,000 people to observe about 50 cases, whereas a case-control study starts from 50 cases (Exercise 3).

### What each can conclude

| Design | Can say | Cannot say without further assumptions |
|---|---|---|
| Randomized experiment | the treatment causes this average change | (mainly limited by its sample and setting) |
| Cohort | exposure precedes outcome and is associated with a higher risk | that exposure, rather than a confounder, causes the risk |
| Case-control | cases had a higher exposure odds than controls | the risk of disease; causation |
| Cross-sectional | exposure and outcome co-occur in this population | direction (the outcome may cause the exposure) |

To argue for causation from observational evidence, epidemiology weighs strength, consistency, temporality, dose-response and the other viewpoints of Hill, which he presented as aids to judgment, neither necessary nor sufficient ([[Causality#The Bradford Hill viewpoints]]).[^hill]

## Advanced (L3)

**The odds ratio survives outcome sampling.** A case-control study keeps a fraction $f_1$ of cases and $f_0$ of non-cases. Both cells of the case row are multiplied by $f_1$ and both of the control row by $f_0$, so the odds ratio is unchanged while risks and the relative risk are not (Mathematical representation). This is why GWAS report odds ratios.[^clarke] The same argument applies to [[Logistic Regression]]: by Bayes' rule, outcome sampling adds $\log(f_1/f_0)$ to the log odds of every covariate pattern, so it shifts the intercept and leaves the slopes (log odds ratios) intact (Exercise 5).

**Adjustment has limits.** Stratifying on or regressing out a measured confounder removes its bias, as in the ancestry simulation below;[^price] an unmeasured confounder stays, and adjusting for the wrong variable (a mediator or a common effect) creates bias ([[Causality#Advanced (L3)]]). Observational designs therefore rank below randomized trials in a [[Hierarchy of Evidence]], and many questions are first raised by them and then tested by experiment ([[Randomized Controlled Trial]]).

**Reverse causation in snapshots.** In a cross-sectional comparison of diseased and healthy tissue, a gene expressed differently may be a cause of the disease, a consequence of it, or a consequence of its treatment. Measuring the exposure before the outcome, as cohorts do, rules out the reverse directions, not confounding.[^mann]

## Mathematical representation

For a binary exposure $E$ and outcome $Y$, write the population counts

| | $Y = 1$ (case) | $Y = 0$ (non-case) |
|---|---|---|
| $E = 1$ | $a$ | $b$ |
| $E = 0$ | $c$ | $d$ |

- Risks (cohort): $r_1 = \frac{a}{a + b}$, $r_0 = \frac{c}{c + d}$; **relative risk** $\mathrm{RR} = r_1 / r_0$.
- **Odds ratio** $\mathrm{OR} = \frac{a/b}{c/d} = \frac{ad}{bc} = \frac{a/c}{b/d}$: the odds ratio of disease given exposure equals the odds ratio of exposure given disease ([[Effect Size]], [[Contingency Table]]).
- **Prevalence** (cross-sectional): $\frac{a + c}{a + b + c + d}$, the proportion with the outcome at the time of sampling.
- **Outcome sampling.** Keeping fractions $f_1$ of cases and $f_0$ of non-cases gives the table $(f_1 a, f_0 b, f_1 c, f_0 d)$, whose odds ratio is $\frac{f_1 a \cdot f_0 d}{f_0 b \cdot f_1 c} = \mathrm{OR}$, but whose "risks" $\frac{f_1 a}{f_1 a + f_0 b}$ depend on the arbitrary ratio $f_1 / f_0$.
- **Confounding.** With a confounder $A$, $P(Y = 1 \mid E = e) = \sum_k P(Y = 1 \mid E = e, A = k)\,P(A = k \mid E = e)$. If $E$ has no effect within strata but $P(A \mid E)$ depends on $e$, the crude risks differ.

## Computational representation

An invented population in which ancestry raises both the frequency of a SNP's carriers and the disease risk, while the SNP itself does nothing. The same population is analyzed as a cohort and as a case-control study:

```python
import random


def risk_ratio(a, b, c, d):
    """Cohort table: exposed (a cases, b non-cases), unexposed (c cases, d non-cases)."""
    return (a / (a + b)) / (c / (c + d))


def odds_ratio(a, b, c, d):
    """Exposure odds in cases (a/c) over exposure odds in non-cases (b/d)."""
    return (a * d) / (b * c)


def table(people):
    """2x2 counts (a, b, c, d) from (exposed, case) pairs."""
    a = sum(1 for e, y in people if e and y)
    b = sum(1 for e, y in people if e and not y)
    c = sum(1 for e, y in people if not e and y)
    d = sum(1 for e, y in people if not e and not y)
    return a, b, c, d


# Invented population: ancestry changes both carrier frequency and disease risk;
# the SNP itself has NO effect on the disease.
rng = random.Random(42)
population = []
for _ in range(500_000):
    ancestry = rng.random() < 0.5
    carrier = rng.random() < (0.6 if ancestry else 0.2)
    case = rng.random() < (0.03 if ancestry else 0.01)
    population.append((ancestry, carrier, case))

# Cohort view: the whole population followed up, risks are estimable.
crude = table([(e, y) for _, e, y in population])
print("cohort  crude RR  =", round(risk_ratio(*crude), 2))
for k in (False, True):
    t = table([(e, y) for anc, e, y in population if anc == k])
    print(f"cohort  RR within ancestry {int(k)} =", round(risk_ratio(*t), 2))

# Case-control view: all cases plus as many random non-cases.
cases = [p for p in population if p[2]]
controls = rng.sample([p for p in population if not p[2]], len(cases))
sample = cases + controls
print("cases in population:", f"{len(cases) / len(population):.3f}",
      "| cases in sample:", f"{len(cases) / len(sample):.3f}")
cc = table([(e, y) for _, e, y in sample])
print("case-control crude OR =", round(odds_ratio(*cc), 2),
      "| population crude OR =", round(odds_ratio(*crude), 2))
for k in (False, True):
    t = table([(e, y) for anc, e, y in sample if anc == k])
    print(f"case-control OR within ancestry {int(k)} =", round(odds_ratio(*t), 2))
```

```text
cohort  crude RR  = 1.5
cohort  RR within ancestry 0 = 0.92
cohort  RR within ancestry 1 = 1.0
cases in population: 0.020 | cases in sample: 0.500
case-control crude OR = 1.53 | population crude OR = 1.51
case-control OR within ancestry 0 = 0.93
case-control OR within ancestry 1 = 1.0
```

The crude association (RR 1.5, OR about 1.5) is entirely ancestry; within each ancestry the ratios are close to 1 (the 0.92 reflects the sampling noise of about 500 exposed cases). The case-control sample recovers the population odds ratio, but its 50 % of cases says nothing about the 2 % disease frequency: that number was fixed by the design.

## Worked example

> [!example] Where does the crude relative risk of 1.5 come from?
> Parameters of the simulation (invented): ancestry 1 in half the population; carriers 60 % in ancestry 1, 20 % in ancestry 0; disease risk 3 % in ancestry 1, 1 % in ancestry 0, whatever the genotype.
> 1. **Who are the carriers?** $P(\text{carrier}) = 0.5 \times 0.6 + 0.5 \times 0.2 = 0.4$, and $P(A = 1 \mid \text{carrier}) = 0.30 / 0.40 = 0.75$. Among non-carriers, $P(A = 1) = 0.20 / 0.60 = 1/3$.
> 2. **Crude risks.** Carriers: $0.75 \times 0.03 + 0.25 \times 0.01 = 0.025$. Non-carriers: $\frac13 \times 0.03 + \frac23 \times 0.01 = 0.0167$.
> 3. **Crude measures.** $\mathrm{RR} = 0.025 / 0.0167 = 1.50$; $\mathrm{OR} = \frac{0.025/0.975}{0.0167/0.9833} = 1.51$: the simulated 1.5 and 1.51.
> 4. **Within strata.** In each ancestry the risk is the same for carriers and non-carriers, so RR = OR = 1.
> 5. **Conclusion.** A genotype cannot be assigned at random, so a GWAS must make cases and controls comparable in ancestry, by design (matching) or by adjustment (principal components).[^price]

## Common misconceptions

> [!warning] "With enough samples, an observational study becomes as good as an experiment"
> Sample size shrinks random error, not bias: a sampling scheme that favors some members of the population gives a biased estimate however large $n$ is,[^stat1] and so does a confounder. A million-person cohort estimates a confounded association very precisely ([[Selection Bias]], [[Confounding]]).

> [!warning] "A case-control study gives the risk of disease in exposed people"
> The investigator chose how many cases and controls to include, so the proportion of cases in the sample (50 % above) reflects that choice, not the population. Only the odds ratio is free of it (Mathematical representation).

> [!warning] "Adjusting for covariates turns an association into a causal effect"
> Adjustment removes the bias of the confounders that were measured and correctly chosen. Unmeasured confounders remain, and adjusting for a mediator or a common effect introduces bias ([[Causality#Advanced (L3)]]).

> [!warning] "A cross-sectional association shows which variable drives the other"
> Exposure and outcome are measured at the same time, so the design cannot establish which came first.[^mann] Inflammation genes up in diseased tissue may follow the disease rather than cause it.

## Exercises

> [!question] Exercise 1 (L2)
> Classify each study and name the measure it can estimate. (a) 2,000 patients with type 2 diabetes and 2,000 people without are genotyped. (b) 5,000 healthy volunteers give a blood sample; their incident cancers are recorded over ten years. (c) A hospital sequences the gut microbiome of 800 inpatients on one day and records their current antibiotic use. (d) Mice are randomly assigned to a high-fat or a normal diet and weighed after eight weeks.

> [!success]- Solution
> (a) Case-control: odds ratios of genotypes. (b) Cohort: incidence and relative risks by baseline blood measures. (c) Cross-sectional: prevalence and association of taxa with antibiotic use, without time order. (d) Not observational: the diet was assigned at random, a randomized experiment, so the diet effect is causal for these mice.

> [!question] Exercise 2 (L2)
> A case-control study of a rare disease includes 500 cases and 1,000 controls. A reader computes the "prevalence" of the disease as $500/1{,}500 = 33\,\%$. What is wrong, and what would the number be with 2,000 controls?

> [!success]- Solution
> The proportion of cases is set by the design: $500/2{,}500 = 20\,\%$ with 2,000 controls, for the same disease. A case-control sample is selected on the outcome, so it estimates neither prevalence nor risk; only the exposure odds ratio is meaningful.

> [!question] Exercise 3 (L2)
> A disease has an incidence of 1 in 2,000 over five years. How many disease-free people must a cohort follow for five years to observe about 50 cases? What does a case-control design need instead, and what does it give up?

> [!success]- Solution
> Expected cases $= n / 2{,}000 = 50$ gives $n = 100{,}000$ people followed for five years. A case-control study needs about 50 cases (from a registry or clinics) and a comparable number of controls, a few hundred people in total. It gives up the estimation of incidence and the time order of a prospective follow-up, and it must choose controls from the same population as the cases.

> [!question] Exercise 4 (L3)
> A population has 10,000 exposed people (300 cases) and 10,000 unexposed (100 cases). Compute RR and OR. A case-control study keeps every case and 4 % of non-cases: compute the odds ratio and the naive "relative risk" from the sample.

> [!success]- Solution
> Population: $\mathrm{RR} = 0.03/0.01 = 3$; $\mathrm{OR} = \frac{300 \times 9{,}900}{9{,}700 \times 100} = 3.06$. Sample: non-cases $9{,}700 \times 0.04 = 388$ exposed and $9{,}900 \times 0.04 = 396$ unexposed. $\mathrm{OR} = \frac{300 \times 396}{388 \times 100} = 3.06$, unchanged. Naive RR $= \frac{300/688}{100/496} = 2.16$, a meaningless number that depends on the 4 %. For this fairly rare outcome OR ≈ RR, so the case-control OR also approximates the population RR.

> [!question] Exercise 5 (L3, Python)
> Using the simulated `population` and case-control `sample` above, show that outcome sampling shifts the log odds of disease in a covariate group (ancestry 0, non-carriers) by $\log(f_1/f_0)$, where $f_1$ and $f_0$ are the sampling fractions of cases and non-cases. Why does this leave logistic regression slopes intact?

> [!success]- Solution
> ```python
> import math
>
> f1 = 1.0                                   # every case was kept
> f0 = len(controls) / sum(1 for p in population if not p[2])
> group = [p for p in sample if not p[0] and not p[1]]      # ancestry 0, non-carriers
> obs_odds = sum(p[2] for p in group) / sum(not p[2] for p in group)
> pop_group = [p for p in population if not p[0] and not p[1]]
> pop_odds = sum(p[2] for p in pop_group) / sum(not p[2] for p in pop_group)
> print(f"f1/f0 = {f1 / f0:.1f}")
> print(f"log odds: population {math.log(pop_odds):.2f}, sample {math.log(obs_odds):.2f}, "
>       f"difference {math.log(obs_odds) - math.log(pop_odds):.2f} vs log(f1/f0) = {math.log(f1 / f0):.2f}")
> ```
> Output: `f1/f0 = 49.1`, then `log odds: population -4.60, sample -0.72, difference 3.88 vs log(f1/f0) = 3.89`. By Bayes' rule, $P(Y = 1 \mid x, \text{sampled}) = \frac{f_1 p(x)}{f_1 p(x) + f_0 (1 - p(x))}$, so the sample log odds is $\operatorname{logit} p(x) + \log(f_1/f_0)$ for **every** $x$. A constant added to all log odds moves the intercept only; differences between covariate patterns, the slopes and their odds ratios, are unchanged.

## Mastery checklist

- [ ] 1 Recognized: I can say whether a study is observational or experimental by asking who assigned the exposure.
- [ ] 2 Understood: I can describe cohort, case-control and cross-sectional designs and what each can and cannot conclude.
- [ ] 3 Practiced: I can compute RR, OR and prevalence from the right design, and show why outcome sampling preserves only the odds ratio.
- [ ] 4 Applied: I classified the design of a public omics dataset (a GWAS, an atlas, a tumor-normal cohort) and listed its plausible confounders before analyzing it.
- [ ] 5 Explained: I can explain confounding by ancestry, reverse causation in snapshots, and why adjustment cannot replace randomization.

## References

[^stat1]: [[Introductory Statistics (OpenStax)]], 2nd ed., ch. 1 "Sampling and Data" (experiments: explanatory and response variables, treatments, random assignment, lurking variables; sampling bias).
[^mann]: [[Mann 2003 - Observational Research Methods - Cohort, Cross Sectional, and Case-Control Studies]], Mann CJ, *Emergency Medicine Journal* 20(1):54-60.
[^holland]: [[Holland 1986 - Statistics and Causal Inference]], Holland PW, *Journal of the American Statistical Association* 81(396):945-960.
[^hill]: [[Hill 1965 - The Environment and Disease - Association or Causation]], Hill AB, *Proceedings of the Royal Society of Medicine* 58(5):295-300.
[^clarke]: [[Clarke 2011 - Basic Statistical Analysis in Genetic Case-Control Studies]], Clarke GM et al., *Nature Protocols* 6(2):121-133 (case-control design, odds ratios).
[^price]: [[Price 2006 - Principal Components Analysis Corrects for Stratification in Genome-Wide Association Studies]], Price AL et al., *Nature Genetics* 38(8):904-909.
[^gtex]: [[GTEx Portal]], GTEx Consortium, *Science* 369(6509) (2020): 15,201 RNA-seq samples, 49 tissues, 838 post-mortem donors.
