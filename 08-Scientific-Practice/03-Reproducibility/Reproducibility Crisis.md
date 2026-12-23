---
aliases:
  - Replication Crisis
  - Replicability Crisis
  - Crise de la reproductibilité
tags:
  - type/concept
  - domain/scientific-practice
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Replicability]]"
  - "[[Hypothesis Testing]]"
  - "[[P-Value]]"
  - "[[Statistical Power]]"
  - "[[Bayes' Theorem]]"
related:
  - "[[Publication Bias]]"
  - "[[P-Hacking]]"
  - "[[Questionable Research Practice]]"
  - "[[Open Science]]"
  - "[[Preregistration]]"
  - "[[Analytical Flexibility]]"
  - "[[Effect Size]]"
  - "[[False Discovery Rate]]"
  - "[[Multiple Testing Correction]]"
  - "[[Genome-Wide Association Study]]"
  - "[[Research Misconduct]]"
  - "[[Hierarchy of Evidence]]"
projects: []
sources:
  - "[[Ioannidis 2005 - Why Most Published Research Findings Are False]]"
  - "[[Open Science Collaboration 2015 - Estimating the Reproducibility of Psychological Science]]"
  - "[[Begley 2012 - Raise Standards for Preclinical Cancer Research]]"
  - "[[Button 2013 - Power Failure - Why Small Sample Size Undermines the Reliability of Neuroscience]]"
  - "[[Reproducibility and Replicability in Science (National Academies)]]"
  - "[[Wasserstein 2016 - The ASA Statement on p-Values]]"
---

# Reproducibility Crisis

> [!abstract]
> The reproducibility (or replication) crisis is the realization that many published findings do not hold up when other teams repeat them; the main explanation is arithmetic, not fraud: low statistical power, a low prior probability that tested hypotheses are true, and bias in what gets analysed and reported together make a "significant" result much less reliable than $p < 0.05$ suggests.

## Definition

The **reproducibility crisis** names a body of evidence, accumulated mostly in the 2000s and 2010s, that a substantial fraction of published research findings fail to replicate ([[Replicability]]), together with the explanation of why this was to be expected. Its two pillars are large replication efforts, which measured low replication rates,[^osc][^begley] and Ioannidis's 2005 model, which showed that the probability that a claimed finding is true depends on power, pre-study odds and bias, and is below one half under conditions common in many fields.[^ioannidis] Despite its name, the crisis is mostly about replicability: reruns of the same data and code ([[Computational Reproducibility]]) are a separate problem.[^nasem]

## Why it matters

- **Biomedicine.** Drug programmes start from published targets. When a company's scientists could confirm the findings of only 6 of 53 landmark preclinical cancer papers, the cost of non-replication became concrete.[^begley]
- **Genomics is the extreme case of the model.** A genome-wide screen tests thousands to millions of hypotheses of which few are true: tiny pre-study odds. Without a much stricter threshold, almost every hit would be false ([[Multiple Testing Correction]], [[False Discovery Rate]]).
- **Statistics changed its message.** In 2016 the American Statistical Association issued its first formal statement on what p-values do and do not mean, in the context of these concerns about their use in published research ([[P-Value]]).[^asa]
- **Your own work.** Every reanalysis of public data, every candidate gene chosen from a paper, inherits the reliability of the findings it builds on.

## Core (L2)

### The evidence

| Study | Field | What was measured | Result |
|---|---|---|---|
| Open Science Collaboration 2015 | psychology | 100 published studies repeated by independent teams | 97 % of originals significant, 36 % of replications; replication effects about half the original size[^osc] |
| Begley and Ellis 2012 | preclinical cancer biology | attempts by one company to confirm 53 "landmark" papers | findings confirmed for 6 of 53; the papers and data were not disclosed[^begley] |
| Button et al. 2013 | neuroscience | power of the studies in the 49 meta-analyses published in 2011 | median power about 21 % (between about 8 % and 31 % by subfield)[^button] |
| Ioannidis 2005 | biomedicine (model) | probability that a claimed finding is true | below one half under common conditions[^ioannidis] |

Read each line with its caveat: one field per study, a contested criterion of "replicated" ([[Replicability#What counts as "consistent"]]), an industrial report without data. Together they agree on two things: many claims fail, and published effects are too large.

### Ioannidis's argument in counts

The basic formula, the positive predictive value (PPV) of a significant result, is derived in [[Bayes' Theorem#Advanced (L3)]] and [[Hypothesis Testing#Advanced (L3)]]. Ioannidis's contribution was to write it with the quantities that describe a research field and to add bias.[^ioannidis] Take 1,000 hypotheses tested in a field where 1 in 5 is true (pre-study odds $R = 1:4$), with power 0.2 (close to the neuroscience median[^button]) and $\alpha = 0.05$:

| | True relationship (200) | No relationship (800) | Claims |
|---|---:|---:|---:|
| significant | $0.2 \times 200 = 40$ | $0.05 \times 800 = 40$ | 80 |
| PPV | | | $40/80 = 0.50$ |

Half of the claims are false, although every test was done "correctly" at 5 %. Now add **bias** $u$: the fraction of analyses that would not have produced a finding but are presented as one anyway, through flexible analysis, selective reporting or outright manipulation.[^ioannidis] With $u = 0.2$, 20 % of the 160 non-significant true relationships and of the 760 non-significant null ones become claims: $40 + 32 = 72$ true against $40 + 152 = 192$ false. PPV falls to $72/264 = 0.27$.

![[ppv-power-prior-bias.svg]]

The figure shows the three levers. Low power pulls every curve down; low pre-study odds (moving from blue to red) pull it down further; bias (dashed) flattens the curves, so that even perfect power cannot rescue a field with low odds and bias.

### The six corollaries

Ioannidis drew six corollaries from the model; each maps to one of its parameters.[^ioannidis]

| A research finding is less likely to be true when... | Parameter | Bioinformatics example (illustrative) |
|---|---|---|
| studies are smaller | power ↓ | three replicates per group in RNA-seq ([[Statistical Power]]) |
| effect sizes are smaller | power ↓ | common variants with odds ratios close to 1 ([[Effect Size]]) |
| more relationships are tested with less preselection | $R$ ↓ | 20,000 genes or a million SNPs screened at once |
| designs, definitions, outcomes and analyses are more flexible | $u$ ↑ | choice of normalization, filters, covariates, thresholds ([[P-Hacking]]) |
| financial and other interests and prejudices are greater | $u$ ↑ | benchmarking a method by its own authors |
| the field is hotter, with more teams on the same question | teams ↑ | many groups mining the same public cohort |

### Causes, mechanisms, symptoms

```mermaid
flowchart LR
    P["low power"] --> V["low PPV"]
    R["low pre-study odds"] --> V
    B["bias: flexible analysis, selective reporting"] --> V
    P --> I["inflated published effects"]
    S["publication bias"] --> I
    V --> F["failed replications"]
    I --> F
```

The remedies follow the arrows: larger samples and [[Statistical Power|power analysis]]; stricter thresholds when $R$ is small ([[Multiple Testing Correction]]); less room for bias through [[Preregistration]] and [[Open Science]]; and publishing all results, not only significant ones ([[Publication Bias]]). Misconduct exists ([[Research Misconduct]]) but is not needed to explain the numbers: the ordinary practices described in [[Questionable Research Practice]] suffice.

## Advanced (L3)

### Bias and competing teams

The bias term enters both columns: a true relationship becomes a claim with probability $(1-\beta) + u\beta$, a null one with $\alpha + u(1 - \alpha)$. When power tends to 1, PPV tends to $R/(R + \alpha + u(1 - \alpha))$: with $R = 1:10$ and $u = 0.1$ the ceiling is 0.41, whatever the sample size (Exercise 3).

Competition is the second extension: if $n$ independent teams test the same relationship and any significant result is claimed, the chance that a null relationship yields a claim is $1 - (1 - \alpha)^n$. In the code below, with $R = 1:4$ and power 0.2, PPV falls from 0.50 with one team to 0.36 with ten. Being first matters in a hot field, and the first report is the one most likely to be a false positive.

### What the model does not say

- It is an argument, not a measurement: the share of false findings in a field depends on $R$ and $u$, which are not observed, and its assumptions have been debated.[^ioannidis]
- It treats relationships as true or false. Real effects are continuous; a "true" effect reported at three times its size is also a failure, of a different kind ([[Publication Bias]], [[Effect Size]]).
- A failed replication is not proof that the original was false (power of the replication, differences of context).[^nasem]

### Genome-wide screens

High-throughput biology made the model's worst case routine and then fixed it by design. With an invented $R = 10^{-4}$ (about 100 causal variants among a million tested), $\alpha = 0.05$ and power 0.2 with some bias give a PPV of 0.0001. At the genome-wide threshold $5 \times 10^{-8}$ with power 0.8 and no bias, PPV is 0.9994 ([[Genome-Wide Association Study]], [[Statistical Power]]). Fields that test many hypotheses must pay for it in $\alpha$ and in sample size; fields that test one hypothesis at a time but publish selectively pay the same price without seeing the bill.

## Mathematical representation

Consider $c$ relationships probed in a field, with pre-study odds $R$ (true : false), so that a fraction $\pi = R/(1+R)$ is true. Each test has level $\alpha$ and power $1 - \beta$. Bias $u \in [0, 1]$ is the probability that an analysis that is not significant is nevertheless reported as a finding.[^ioannidis]

$$\mathrm{PPV} = \frac{(1-\beta)R + u\beta R}{R + \alpha - \beta R + u - u\alpha + u\beta R}, \qquad u = 0:\ \ \mathrm{PPV} = \frac{(1-\beta)R}{(1-\beta)R + \alpha}.$$

> [!tip] In plain words
> True findings divided by all findings. With one true idea for four false ones, 50 % power and a 5 % threshold, 71 % of the findings are true when there is no bias, but only 38 % with a bias of 0.2.

With $n$ independent teams and no bias, a relationship is claimed if at least one team finds it significant:

$$\mathrm{PPV}_n = \frac{R\,(1 - \beta^n)}{R + 1 - (1-\alpha)^n - R\,\beta^n}.$$

> [!tip] In plain words
> The more teams test the same idea, the likelier a false alarm. With one true idea for ten false ones, 80 % power and a 5 % threshold, the share of true claims falls from 62 % for one team to 20 % for ten.

The expected fraction of claims that a new, unbiased study of power $1 - \beta'$ confirms is $\mathrm{PPV}(1 - \beta') + (1 - \mathrm{PPV})\,\alpha$: the "replication rate" of a literature is a function of its PPV and of the replications' power.

## Computational representation

The model is a one-line function; a Monte Carlo literature checks it.

```python
def ppv(R, power, alpha=0.05, u=0.0, teams=1):
    """Ioannidis (2005): probability that a claimed finding is true.

    R: pre-study odds (true : false relationships); power = 1 - beta;
    u: bias; teams: independent teams testing the same question (model without bias)."""
    beta = 1 - power
    if teams > 1:
        return R * (1 - beta ** teams) / (R + 1 - (1 - alpha) ** teams - R * beta ** teams)
    return ((1 - beta) * R + u * beta * R) / (R + alpha - beta * R + u - u * alpha + u * beta * R)

scenarios = [                                   # invented, illustrative parameter sets
    ("confirmatory, well powered", 1.0, 0.80, 0.05, 0.10),
    ("small exploratory study", 0.25, 0.20, 0.05, 0.20),
    ("genome-wide screen, alpha 0.05", 1e-4, 0.20, 0.05, 0.20),
    ("genome-wide screen, alpha 5e-8", 1e-4, 0.80, 5e-8, 0.0),
]
for name, R, power, alpha, u in scenarios:
    print(f"{name:32} R={R:<6} power={power}  u={u}  PPV={ppv(R, power, alpha, u):.4f}")
for teams in (1, 5, 10):
    print("teams", teams, "PPV", round(ppv(0.25, 0.2, teams=teams), 3))
```

```text
confirmatory, well powered       R=1.0    power=0.8  u=0.1  PPV=0.8497
small exploratory study          R=0.25   power=0.2  u=0.2  PPV=0.2727
genome-wide screen, alpha 0.05   R=0.0001 power=0.2  u=0.2  PPV=0.0001
genome-wide screen, alpha 5e-8   R=0.0001 power=0.8  u=0.0  PPV=0.9994
teams 1 PPV 0.5
teams 5 PPV 0.426
teams 10 PPV 0.357
```

The simulation draws hypotheses, tests each once, and lets bias turn a fraction $u$ of the negative results into claims:

```python
import random

def simulate_literature(R, power, alpha=0.05, u=0.0, hypotheses=200_000, seed=7):
    """Draw hypotheses, test each once, let bias turn a fraction u of negatives into claims."""
    rng = random.Random(seed)
    pi_true = R / (1 + R)
    claims = true_claims = 0
    for _ in range(hypotheses):
        is_true = rng.random() < pi_true
        significant = rng.random() < (power if is_true else alpha)
        claimed = significant or rng.random() < u
        claims += claimed
        true_claims += claimed and is_true
    return true_claims / claims

for R, power, u in [(0.25, 0.2, 0.0), (0.25, 0.2, 0.2), (1.0, 0.8, 0.1)]:
    print(f"R={R} power={power} u={u}: simulated {simulate_literature(R, power, u=u):.3f}"
          f"  formula {ppv(R, power, u=u):.3f}")
```

```text
R=0.25 power=0.2 u=0.0: simulated 0.501  formula 0.500
R=0.25 power=0.2 u=0.2: simulated 0.274  formula 0.273
R=1.0 power=0.8 u=0.1: simulated 0.851  formula 0.850
```

The simulated fraction of true claims matches the formula to the third decimal: the formula is nothing more than this counting process.

## Worked example

> [!example] What replication rate should we expect? (model, invented parameters)
> Take the field of the count table: $R = 1:4$, power 0.2, $\alpha = 0.05$, bias $u = 0.2$, so PPV = 0.27 (264 claims, 72 of them true).
>
> 1. **Replication with the original design** (power 0.2, no bias): $72 \times 0.2 + 192 \times 0.05 = 14.4 + 9.6 = 24$ significant replications out of 264, a rate of 9 %.
> 2. **Well-powered replication** (power 0.9): $72 \times 0.9 + 192 \times 0.05 = 64.8 + 9.6 = 74.4$, a rate of 28 %.
> 3. **Reading**: a low replication rate mixes two causes, false claims (PPV) and weak replications (power). Only the second is fixed by repeating more carefully; the first is fixed upstream, by power and less bias in the original studies.
> 4. **Caution**: these numbers come from invented parameters. The model shows that observed rates such as 36 % in psychology[^osc] are plausible without fraud; it does not estimate that field's $R$ or $u$.

## Common misconceptions

> [!warning] "The crisis shows that most scientists cheat"
> The model reproduces low replication rates with honest $\alpha = 0.05$ tests, low power and mild bias. Misconduct is real but rare compared with the ordinary practices that create $u$ ([[Questionable Research Practice]]).

> [!warning] "p < 0.05 means a 95 % chance the finding is true"
> The p-value is computed assuming the null hypothesis; the probability that the finding is true also depends on $R$, power and bias. In the count table it is 50 %, then 27 %.[^asa]

> [!warning] "36 % replicated, so 64 % of findings are false"
> A replication rate depends on the replications' power and on the criterion used. With the parameters of the worked example, even a perfectly true literature replicated at power 0.2 would show a rate of 20 %.

> [!warning] "Bioinformatics is safe because it is computational"
> Rerunning code checks reproducibility, not replicability. Screens of thousands of features have the lowest pre-study odds of all; analysis pipelines have many free choices.

## Exercises

> [!question] Exercise 1 (L2)
> In a field where 1 tested hypothesis in 11 is true ($R = 1:10$), studies have power 0.8 and use $\alpha = 0.05$, without bias. Out of 1,100 hypotheses, how many true and false claims are expected, and what is the PPV?

> [!success]- Solution
> 100 true, 1,000 null. True claims $0.8 \times 100 = 80$; false claims $0.05 \times 1000 = 50$. PPV $= 80/130 = 0.62$. Even with good power, a 1:10 prior leaves almost 4 claims in 10 false.

> [!question] Exercise 2 (L2)
> For each situation, name the model parameter that changes and in which direction: (a) a lab moves from 3 to 12 biological replicates per group; (b) a team screens all 20,000 genes instead of 10 candidates chosen from prior work; (c) the analysis plan is registered before data collection; (d) five groups analyse the same public dataset for the same association.

> [!success]- Solution
> (a) power ↑, so PPV ↑. (b) $R$ ↓ (less preselection), so PPV ↓ unless $\alpha$ is lowered. (c) $u$ ↓ ([[Preregistration]]), so PPV ↑. (d) number of teams ↑, so the chance that some group reports a false association ↑ and PPV ↓.

> [!question] Exercise 3 (L3, Python)
> Using `ppv` from the code above, find for $R = 1, 1:4, 1:10, 1:20$ the smallest power that gives PPV ≥ 0.5, without bias and with $u = 0.1$. Print also the PPV with perfect power and $u = 0.1$. Explain the cases where no power suffices.

> [!success]- Solution
> ```python
> def power_needed(R, u=0.0, target=0.5, alpha=0.05):
>     """Smallest power (grid of 0.01) giving PPV >= target, or None if unreachable."""
>     for k in range(1, 101):
>         if ppv(R, k / 100, alpha, u) >= target:
>             return k / 100
>     return None
>
> for R in (1.0, 0.25, 0.1, 0.05):
>     print(R, power_needed(R), power_needed(R, u=0.1), round(ppv(R, 1.0, u=0.1), 3))
> ```
>
> ```text
> 1.0 0.05 0.05 0.873
> 0.25 0.2 0.54 0.633
> 0.1 0.51 None 0.408
> 0.05 1.0 None 0.256
> ```
>
> Without bias, a low prior can be compensated by power, barely: at $R = 1:20$ even power 1 only reaches 0.5. With $u = 0.1$, PPV is capped at $R/(R + \alpha + u(1-\alpha))$: 0.41 for $R = 1:10$, 0.26 for $R = 1:20$. Beyond some point, bias must be reduced at the source; more samples cannot fix it.

> [!question] Exercise 4 (L3)
> Derive the PPV formula with bias from the probabilities of a claim given a true and given a null relationship.

> [!success]- Solution
> $P(\text{claim} \mid \text{true}) = (1-\beta) + u\beta$ (significant, or not significant but reported anyway); $P(\text{claim} \mid \text{null}) = \alpha + u(1-\alpha)$. With prior odds $R$, Bayes' theorem in odds form gives
> $$\mathrm{PPV} = \frac{R[(1-\beta) + u\beta]}{R[(1-\beta) + u\beta] + \alpha + u(1-\alpha)}.$$
> Expanding the denominator, $R - \beta R + u\beta R + \alpha + u - u\alpha$, gives Ioannidis's expression ([[Bayes' Theorem]]).

> [!question] Exercise 5 (L3)
> Show that with $n$ teams and no bias, $\mathrm{PPV}_n$ decreases with $n$ when $\beta^n$ is negligible, and give its limit as $n \to \infty$. What does it mean for a "hot" topic?

> [!success]- Solution
> When $\beta^n \approx 0$, $\mathrm{PPV}_n \approx R/(R + 1 - (1-\alpha)^n)$, and $(1-\alpha)^n$ decreases with $n$, so the denominator grows. As $n \to \infty$, $(1-\alpha)^n \to 0$ and $\beta^n \to 0$, so $\mathrm{PPV}_n \to R/(R + 1) = \pi$: the claims are no more likely to be true than a hypothesis picked at random, because every relationship, true or not, ends up claimed by someone. The first published claim on a crowded question deserves the least trust; what deserves trust is the full set of results, including the negative ones.

## Mastery checklist

- [ ] 1 Recognized: I can say what the reproducibility crisis refers to and name the three kinds of evidence (replication projects, industrial reports, power surveys) and Ioannidis's model.
- [ ] 2 Understood: I can explain with a count table why low power, low pre-study odds and bias make most claimed findings false.
- [ ] 3 Practiced: I can compute PPV with bias and with several teams, and check it by simulation.
- [ ] 4 Applied: for a genomics paper, I can estimate roughly the pre-study odds, power and room for bias of its main claim, and say how much I trust it.
- [ ] 5 Explained: I can explain the limits of the model, why a replication rate depends on replication power, and which remedies act on which parameter.

## References

[^ioannidis]: [[Ioannidis 2005 - Why Most Published Research Findings Are False]], *PLoS Medicine* 2(8):e124: the model, the bias term, the multiple-teams extension and the six corollaries.
[^osc]: [[Open Science Collaboration 2015 - Estimating the Reproducibility of Psychological Science]], *Science* 349(6251):aac4716.
[^begley]: [[Begley 2012 - Raise Standards for Preclinical Cancer Research]], *Nature* 483:531-533.
[^button]: [[Button 2013 - Power Failure - Why Small Sample Size Undermines the Reliability of Neuroscience]], *Nature Reviews Neuroscience* 14:365-376.
[^nasem]: [[Reproducibility and Replicability in Science (National Academies)]], definitions and sources of non-replicability.
[^asa]: [[Wasserstein 2016 - The ASA Statement on p-Values]], *The American Statistician* 70(2):129-133.
