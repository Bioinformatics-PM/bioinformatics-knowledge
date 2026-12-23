---
aliases:
  - Critical Appraisal of a Paper
  - Appraisal Checklist
  - Lecture critique d'article
  - Analyse critique
tags:
  - type/technique
  - domain/scientific-practice
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Reading a Scientific Paper]]"
  - "[[Scientific Paper]]"
  - "[[Hierarchy of Evidence]]"
  - "[[P-Value]]"
  - "[[Confidence Interval]]"
  - "[[Causality]]"
related:
  - "[[Confounding]]"
  - "[[P-Hacking]]"
  - "[[Effect Size]]"
  - "[[Statistical Power]]"
  - "[[Pseudoreplication]]"
  - "[[Data Leakage]]"
  - "[[Batch Effect]]"
  - "[[Peer Review]]"
  - "[[Systematic Review]]"
  - "[[Publication Bias]]"
projects: []
sources:
  - "[[CASP Checklists]]"
  - "[[Ioannidis 2005 - Why Most Published Research Findings Are False]]"
  - "[[Wasserstein 2016 - The ASA Statement on p-Values]]"
  - "[[Gelman 2014 - The Statistical Crisis in Science]]"
  - "[[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]]"
  - "[[Ambroise 2002 - Selection Bias in Gene Extraction on the Basis of Microarray Gene-Expression Data]]"
  - "[[Squair 2021 - Confronting False Discoveries in Single-Cell Differential Expression]]"
  - "[[Keshav 2007 - How to Read a Paper]]"
---

# Critical Appraisal

> [!abstract]
> Critical appraisal is the systematic check of whether a paper's design, statistics and data actually support its conclusion, ending with a calibrated verdict: how far to trust the claim, and for what use.

## Purpose

[[Reading a Scientific Paper|Reading]] tells you what a paper claims; appraisal decides whether the claim is earned. It answers four questions in order: is the design able to answer the question, was the study conducted without bias, what are the results and how precise are they, and do they apply to your setting.[^casp]

## Why it matters

- **Choosing a method.** Tool papers are benchmarks: appraisal asks on which data, against which baselines and with which metric the new tool wins.
- **Reusing a result.** A gene list, a signature or a variant-disease association copied into an analysis inherits every flaw of the study that produced it.
- **Omics-specific traps.** Batch effects confounded with the outcome can drive false conclusions in high-throughput data;[^leek] selecting genes on all samples before cross-validation gives optimistically biased error rates;[^ambroise] and single-cell methods that treat cells as independent replicates can report hundreds of false differentially expressed genes.[^squair] None of these is visible in the abstract.

## Principle

A conclusion is supported when three links hold: the **design** can in principle answer the question (a causal claim needs a design that rules out alternative explanations, [[Causality]], [[Hierarchy of Evidence]]); the **conduct** did not introduce systematic error ([[Confounding]], [[Selection Bias]], [[Randomization]], [[Blinding]]); and the **analysis** measures the effect with its uncertainty without inflating it ([[Effect Size]], [[Confidence Interval]], [[Statistical Power]], [[P-Hacking]]). A fourth question, applicability, is about you, not the paper.

The CASP checklists turn this into fixed questions answered "yes", "no" or "can't tell", screening questions first; they are teaching tools with no score, and many "can't tell" answers mean the findings should be interpreted with caution.[^casp]

## Protocol overview

```mermaid
flowchart LR
    C["State the claim<br/>in one sentence"] --> D{"Design able<br/>to answer it?"}
    D -- no --> V["Verdict"]
    D -- yes --> I["Internal validity<br/>bias, confounding,<br/>replicates"]
    I --> S["Results<br/>effect size, CI,<br/>power, multiplicity"]
    S --> A["Applicability<br/>population, conditions,<br/>your use"]
    A --> V
```

## Core (L2)

The questions below adapt the CASP structure (design, conduct, results, applicability)[^casp] to laboratory and omics papers. Answer each with the figure, table or methods line that justifies it.

| Step | Question | Typical failure | Vault note |
|---|---|---|---|
| Claim | What exactly is claimed, about which population? | "eukaryotes" from one strain | [[Reading a Scientific Paper]] |
| Design | Can this design answer it? Causal claim from an [[Observational Study]]? | "X causes Y" from a correlation | [[Causality]], [[Hierarchy of Evidence]] |
| Comparison | Is there an appropriate control, processed the same way? | cases and controls sequenced in different batches | [[Batch Effect]], [[Confounding]] |
| Allocation | Were groups formed at random, or blinded? | treated samples processed first | [[Randomization]], [[Blinding]] |
| Replication | What is the unit of replication, and how many units? | 5,000 cells from 2 mice called $n = 5{,}000$ | [[Pseudoreplication]], [[Biological Replicate]] |
| Analysis | Was the analysis fixed in advance, or chosen after seeing the data? | many unreported subgroups, outcomes or filters | [[P-Hacking]], [[Multiple Testing Correction]] |
| Validation | Was prediction tested on data untouched by model building? | feature selection before cross-validation | [[Data Leakage]], [[Cross-Validation]] |
| Results | How big is the effect, with which interval? | only "p < 0.05" reported | [[Effect Size]], [[Confidence Interval]] |
| Data | Are raw data and code available to check? | "available on request" | [[Reproducibility]] |
| Conclusion | Does the discussion stay within the evidence? | causal verbs, extrapolation to humans | [[Science Communication]] |

**Statistics without the traps.** A p-value does not measure the probability that the hypothesis is true, nor the size or importance of an effect, and a conclusion should not rest on whether it crosses a threshold.[^asa] Read the effect size and its interval first, then ask whether the study had the power to detect a plausible effect.

**Flexibility counts even without fishing.** When analysis choices depend on the data, the effective number of comparisons is larger than the one reported, even if the authors tried only one analysis (the "garden of forking paths").[^gelman] A preregistered or replicated analysis is stronger evidence than the same p-value from an exploratory one.

## Data produced

An **appraisal record**: the claim in one sentence, one line per question with "yes / no / can't tell" and the evidence location, the main threat to validity, and a verdict stating the use for which the claim is trusted ("enough to motivate an experiment", "not enough to annotate a variant"). It extends the claim-evidence summary of [[Reading a Scientific Paper]] and is stored with the reference ([[Reference Management]]).

## Analysis

One appraisal judges one paper. Several appraisals of studies on the same question are compared on their weakest links: if all share the same flaw (same cohort, same batch design), agreement among them is not independent support. Formal versions of this step, with risk-of-bias assessment for every included study, are part of a [[Systematic Review]].

## Mathematical representation

**How often is a "significant" finding true?** Ioannidis modeled a field testing many relationships, a fraction of which are true.[^ioannidis] Let $R$ be the pre-study odds that a tested relationship is true, $\alpha$ the significance level and $1 - \beta$ the power. Among $c$ tested relationships, $cR/(R+1)$ are true and $c/(R+1)$ false; the claimed findings are $(1-\beta)\,cR/(R+1)$ true positives and $\alpha\,c/(R+1)$ false positives. The **positive predictive value** is

$$\mathrm{PPV} = \frac{(1-\beta)R}{(1-\beta)R + \alpha} = \frac{(1-\beta)R}{R - \beta R + \alpha}.$$

> [!tip] In plain words
> Both forms say the same thing: true findings divided by all findings. When true ideas are rare, false alarms take over: with one true idea for 100 false ones, 80 % power and a 5 % threshold, only 14 % of the findings are true.

**Bias.** If a proportion $u$ of analyses that would not have been findings are reported as findings anyway (flexible analysis, selective reporting), true findings become $(1-\beta)R + u\beta R$ and false ones $\alpha + u(1-\alpha)$ (per $c/(R+1)$), so

$$\mathrm{PPV} = \frac{(1-\beta)R + u\beta R}{R + \alpha - \beta R + u - u\alpha + u\beta R}.$$

> [!tip] In plain words
> Bias turns negative results into findings, for true and false ideas alike. When most ideas are false, it adds mostly false findings: with $R = 0.1$, 80 % power and a 5 % threshold, $u = 0.2$ takes PPV from 62 % to 26 %.

Low power, low prior odds and bias each push PPV down: the formal version of the corollaries that smaller studies, smaller effects and greater flexibility make findings less likely to be true.[^ioannidis]

**Winner's curse (derivation).** In a two-group study with $n$ per group and SD $\sigma$, the estimate $\hat\delta$ has standard error $\sigma\sqrt{2/n}$, and it is declared significant only if $\hat\delta > z_{0.975}\,\sigma\sqrt{2/n}$. When power is low, only the estimates that overshoot the true $\delta$ pass, so the published estimate is biased upward.

## Computational representation

```python
import random
from statistics import NormalDist, fmean

def ppv(power: float, alpha: float, R: float, u: float = 0.0) -> float:
    """Ioannidis' positive predictive value of a claimed finding.

    power = 1 - beta, alpha = significance level, R = pre-study odds that a tested
    relationship is true, u = proportion of analyses turned into findings by bias.
    """
    beta = 1 - power
    true_findings = (1 - beta) * R + u * beta * R
    false_findings = alpha + u * (1 - alpha)
    return true_findings / (true_findings + false_findings)

print("power  R     u     PPV")
for power, R, u in [(0.8, 1.0, 0), (0.8, 0.1, 0), (0.2, 0.1, 0), (0.8, 0.1, 0.2), (0.2, 0.1, 0.2)]:
    print(f"{power:<6} {R:<5} {u:<5} {ppv(power, 0.05, R, u):.3f}")

def simulate_studies(d: float, n: int, n_studies: int = 20_000, seed: int = 1):
    """Simulate two-group studies (SD 1, n per group) of a true effect d; z-test at alpha = 0.05.

    Returns the empirical power and the mean estimated effect among significant positive studies.
    """
    rng = random.Random(seed)
    z_crit = NormalDist().inv_cdf(0.975)
    se = (2 / n) ** 0.5
    significant = []
    for _ in range(n_studies):
        a = fmean(rng.gauss(0, 1) for _ in range(n))
        b = fmean(rng.gauss(d, 1) for _ in range(n))
        if (b - a) / se > z_crit:
            significant.append(b - a)
    return len(significant) / n_studies, fmean(significant)

for n in (10, 100):
    power, mean_sig = simulate_studies(d=0.3, n=n)
    print(f"n={n:<4} power={power:.2f}  mean estimate if significant={mean_sig:.2f}  (true 0.30)")
```

Output:

```text
power  R     u     PPV
0.8    1.0   0     0.941
0.8    0.1   0     0.615
0.2    0.1   0     0.286
0.8    0.1   0.2   0.259
0.2    0.1   0.2   0.130
n=10   power=0.10  mean estimate if significant=1.09  (true 0.30)
n=100  power=0.56  mean estimate if significant=0.40  (true 0.30)
```

With 10 samples per group, a study of a true effect of 0.3 SD succeeds one time in ten, and when it does, it reports an effect more than three times too large. Effect sizes from small significant studies are upper estimates.

## Worked example

> [!example] Appraising a transcriptomic signature (invented abstract)
> "We identify a 50-gene blood signature that predicts 28-day sepsis mortality with 95 % accuracy. RNA-seq of 40 patients (20 survivors, 20 non-survivors); genes selected by t-test on all samples; accuracy by leave-one-out cross-validation. The signature reveals the pathways that drive sepsis mortality."
>
> | Question | Answer | Why |
> |---|---|---|
> | Claim | prediction, plus a causal claim ("drive") | two different claims |
> | Design | can't tell | how were patients recruited? same hospital, same time? |
> | Comparison | can't tell | were survivors and non-survivors sequenced in mixed batches? If not, batch and outcome are confounded[^leek] |
> | Validation | no | genes chosen on all 40 samples before cross-validation: the 95 % is optimistically biased[^ambroise] |
> | Results | weak | 40 patients for thousands of candidate genes; no interval on accuracy |
> | Conclusion | no | a predictive signature says nothing about which pathways *drive* mortality ([[Causality]]) |
>
> **Verdict.** The prediction claim is unproven until gene selection is repeated inside each cross-validation fold and the signature is tested on an independent cohort; the causal claim is unsupported by this design. Useful as a hypothesis, not as a biomarker.

## Limitations and biases

> [!warning] What appraisal cannot do
> - You appraise what is **reported**: undisclosed analyses and selective reporting are invisible, which is why reporting standards matter ([[Reporting Guideline]], [[Publication Bias]]).
> - It cannot detect well-made fabrication ([[Research Misconduct]]).
> - The appraiser is biased too: claims that fit your expectations get gentler questions ([[Confirmation Bias]]). Appraise papers you like with the same checklist.
> - Checklists are not scores: CASP explicitly avoids scoring.[^casp] Ten minor "no" answers can matter less than one fatal flaw.

## Common misconceptions

> [!warning] "Peer reviewed, so valid"
> Review is a filter with known limits ([[Peer Review]]); appraisal is your own check, and it is needed for every paper you rely on.

> [!warning] "p < 0.05, so the finding is true"
> A p-value is not the probability that the hypothesis is true.[^asa] The probability that a significant finding is true depends on power, prior odds and bias, and can be well below one half (PPV table above).[^ioannidis]

> [!warning] "A large sample fixes everything"
> More samples shrink random error, not bias: a million cells from two mice, or thousands of cases processed in another batch than the controls, are still confounded or pseudoreplicated.[^leek][^squair]

> [!warning] "Appraisal means finding flaws"
> Every study has limits. The question is whether a limit could produce the result in the absence of the claimed effect; if it could not, the claim survives.

## History and variants

- **CASP checklists** (UK): one checklist per study design for health research; the randomized controlled trial checklist went from three sections to four in its revisions.[^casp]
- **Paper-reading methods** from computer science, such as Keshav's third pass, which asks the reader to challenge every assumption.[^keshav]
- **Risk-of-bias tools** used in systematic reviews apply the same logic to every included study ([[Systematic Review]], Stage 3).
- **Reporting guidelines** are the mirror image: what authors must report so that readers can appraise ([[Reporting Guideline]]).

## Advanced (L3)

**Appraising a benchmark.** For a method paper, the questions become: were the benchmark datasets chosen before the method was tuned, are the baselines run with sensible parameters, is the metric the one users care about, and does the conclusion hold on data with real biological replicates? Squair and colleagues compared fourteen differential expression methods on eighteen ground-truth datasets: pseudobulk methods, which respect the replicate structure, outperformed methods that treat cells as replicates.[^squair] See [[Benchmarking]] and [[Benchmark Dataset]].

**Appraising a literature.** The PPV model extends to fields: many teams testing the same question, small effects and hot topics lower the chance that a published finding is true.[^ioannidis] Across studies, [[Publication Bias]] and [[Meta-Analysis]] take over from single-paper appraisal.

## Exercises

> [!question] Exercise 1 (L2)
> Match each flaw to a row of the Core table: (a) "knockout mice were weighed by the student who created them"; (b) "we tested 12 outcomes and report the significant one"; (c) "tumor and normal samples were sequenced in different months"; (d) "risk was 2× higher" without baseline risk.

> [!success]- Solution
> (a) Allocation and blinding ([[Blinding]]). (b) Analysis: selective reporting, the effective number of tests is 12 ([[P-Hacking]], [[Multiple Testing Correction]]). (c) Comparison: batch confounded with the condition ([[Batch Effect]]).[^leek] (d) Results: a ratio without absolute risks cannot be judged ([[Effect Size]]).

> [!question] Exercise 2 (L2)
> Using the PPV formula without bias, compute the PPV of a significant result ($\alpha = 0.05$) for power 0.8 and pre-study odds $R = 1/4$, then for power 0.3 and the same $R$.

> [!success]- Solution
> Power 0.8: $0.8 \times 0.25 / (0.8 \times 0.25 + 0.05) = 0.2 / 0.25 = 0.80$. Power 0.3: $0.075 / 0.125 = 0.60$. The same "p < 0.05" is much weaker evidence in an underpowered study.

> [!question] Exercise 3 (L2)
> An observational study (invented) finds that people with high blood levels of a metabolite have fewer heart attacks, and concludes "the metabolite protects the heart; supplements may help". Appraise the design and the conclusion.

> [!success]- Solution
> Design: observational, so confounding is the main threat: people with high levels may differ in diet, exercise or health ([[Confounding]], [[Observational Study]]). The data support an association, not protection, and not the effect of a supplement, which was never tested. A fair conclusion: "higher levels were associated with fewer heart attacks; whether raising them helps requires a randomized trial" ([[Hierarchy of Evidence]]).

> [!question] Exercise 4 (L3, Python)
> With `ppv` from the code above, take power 0.8, $\alpha = 0.05$ and $R = 0.25$. Tabulate the PPV for $u = 0, 0.1, 0.2, 0.3, 0.5$, and find analytically the bias $u$ at which PPV falls to 0.5.

> [!success]- Solution
> ```python
> for u in (0.0, 0.1, 0.2, 0.3, 0.5):
>     print(u, round(ppv(0.8, 0.05, 0.25, u), 3))
> # 0.0 0.8
> # 0.1 0.586
> # 0.2 0.467
> # 0.3 0.391
> # 0.5 0.3
> ```
>
> PPV $= 0.5$ when true findings equal false ones: $0.8R + 0.2uR = 0.05 + 0.95u$; with $R = 0.25$, $0.2 + 0.05u = 0.05 + 0.95u$, so $u = 0.15/0.9 \approx 0.17$. Turning one analysis in six into a "finding" halves the reliability of the field's claims.

> [!question] Exercise 5 (L3)
> A single-cell paper (invented) compares 2 treated and 2 control mice, 4,000 cells each, with a Wilcoxon test per gene on cells, and reports 1,200 differentially expressed genes. What is the unit of replication, and what analysis would you ask for?

> [!success]- Solution
> The unit is the mouse: 2 versus 2. Treating 8,000 cells as independent replicates ignores between-animal variation, which is how single-cell methods produce many false discoveries.[^squair] Ask for a pseudobulk analysis (sum counts per mouse and cell type, then test at the mouse level) and more animals ([[Pseudoreplication]], [[Pseudobulk Differential Expression]]).

> [!question] Exercise 6 (L3)
> Explain, with the simulation output, why a meta-analysis of small published studies tends to overestimate an effect, even if every study is honest.

> [!success]- Solution
> If only significant studies are published, small studies enter the literature only when their estimate overshoots: with $n = 10$ per group and a true effect of 0.30, published estimates average 1.09. Pooling them averages the overshoots ([[Publication Bias]], [[Meta-Analysis]]). Larger studies (here $n = 100$, mean 0.40) are less inflated.

## Mastery checklist

- [ ] 1 Recognized: I can name the four questions of appraisal (design, conduct, results, applicability) and the CASP answer format.
- [ ] 2 Understood: I can explain why significance, peer review or sample size alone do not make a claim reliable, using PPV and bias.
- [ ] 3 Practiced: I can write an appraisal record of a paper with evidence locations and a verdict tied to a use.
- [ ] 4 Applied: I appraise every paper whose result enters a Lab project (gene lists, benchmarks, parameters) and keep the records.
- [ ] 5 Explained: I can teach the omics-specific traps (batch confounding, leakage, pseudoreplication, winner's curse) with examples.

## References

[^casp]: [[CASP Checklists]], randomised controlled trial checklist (2024 version and its earlier three-section structure), answer format and absence of scoring.
[^ioannidis]: [[Ioannidis 2005 - Why Most Published Research Findings Are False]], *PLoS Medicine* 2(8):e124: PPV model with power, pre-study odds and bias; corollaries.
[^asa]: [[Wasserstein 2016 - The ASA Statement on p-Values]], *The American Statistician* 70(2):129-133: principles 2, 3 and 5.
[^gelman]: [[Gelman 2014 - The Statistical Crisis in Science]], *American Scientist* 102:460-465: the garden of forking paths.
[^leek]: [[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]], *Nature Reviews Genetics* 11(10):733-739.
[^ambroise]: [[Ambroise 2002 - Selection Bias in Gene Extraction on the Basis of Microarray Gene-Expression Data]], *PNAS* 99(10):6562-6566.
[^squair]: [[Squair 2021 - Confronting False Discoveries in Single-Cell Differential Expression]], *Nature Communications* 12.
[^keshav]: [[Keshav 2007 - How to Read a Paper]], the third pass.
