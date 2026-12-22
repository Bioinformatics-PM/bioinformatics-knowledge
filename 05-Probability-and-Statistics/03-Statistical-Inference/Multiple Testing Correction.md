---
aliases:
  - Multiple Testing
  - Multiple Comparisons
  - Multiplicity Correction
  - Multiple Hypothesis Testing
  - Adjusted P-Value
  - Correction pour tests multiples
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Hypothesis Testing]]"
  - "[[P-Value]]"
  - "[[Independence (Probability)]]"
  - "[[Expected Value]]"
related:
  - "[[Family-Wise Error Rate]]"
  - "[[False Discovery Rate]]"
  - "[[Benjamini-Hochberg Procedure]]"
  - "[[Q-Value]]"
  - "[[Statistical Power]]"
  - "[[Permutation Test]]"
  - "[[E-Value]]"
  - "[[P-Hacking]]"
  - "[[Genome-Wide Association Study]]"
  - "[[Differential Expression Analysis]]"
projects:
  - "[[05-sequence-search]]"
sources:
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Modern Statistics for Modern Biology (Holmes)]]"
  - "[[HarvardX PH525x - Data Analysis for the Life Sciences]]"
  - "[[Benjamini 1995 - Controlling the False Discovery Rate]]"
  - "[[Risch 1996 - The Future of Genetic Studies of Complex Human Diseases]]"
  - "[[Ioannidis 2005 - Why Most Published Research Findings Are False]]"
---

# Multiple Testing Correction

> [!abstract]
> Test 20,000 unchanged genes at the 5 % level and about 1,000 will look "significant" by chance: multiple testing correction changes the question from "is this test below 0.05?" to "how many errors can the whole list contain?", and adjusts the thresholds to answer it.

## Definition

**Multiple testing correction** is any procedure that adjusts significance thresholds, or the p-values themselves, when many hypotheses are tested at once, so that an error rate defined over the **whole family** of tests is controlled, rather than the type I error of each test separately.[^isl13][^holmes] The two error rates used in practice are the [[Family-Wise Error Rate]], the probability of at least one false positive, and the [[False Discovery Rate]], the expected proportion of false positives among the rejected hypotheses.[^bh]

## Why it matters

- **Genomics is testing at scale.** A differential expression analysis tests every gene, a [[Genome-Wide Association Study]] every common variant, a peak caller every window, an enrichment analysis every Gene Ontology term. Each result table carries an adjusted p-value column next to the raw one ([[Differential Expression Analysis]]).[^ph525]
- **The genome-wide significance threshold is a correction.** The $5 \times 10^{-8}$ used for association studies came from a Bonferroni-type correction for the number of tests in a genome-wide screen.[^risch]
- **Uncorrected screens are mostly noise.** When few of the tested effects are real and power is modest, most "significant" results are false, the central argument of Ioannidis's essay.[^ioannidis]
- **Sequence search faces the same problem.** Searching a database compares a query with millions of sequences; an [[E-Value]] reports the expected number of chance hits over the whole search, a multiplicity-aware quantity ([[05-sequence-search]]).

## Core (L2)

### Why thousands of tests produce false positives

If $m_0$ of the $m$ hypotheses are true nulls, each tested at level $\alpha$, the expected number of false positives is $m_0\alpha$, whatever the dependence between tests (linearity of [[Expected Value]]). For independent tests, the probability of at least one is $1 - (1 - \alpha)^{m_0}$ ([[Independence (Probability)]]):

| Null tests $m_0$ | Expected false positives at 0.05 | $P(\text{at least one})$ |
|---|---|---|
| 1 | 0.05 | 0.050 |
| 14 | 0.70 | 0.512 |
| 100 | 5 | 0.994 |
| 20,000 | 1,000 | 1.000 |

![[family-wise-error-vs-number-of-tests.svg]]

Fourteen tests already give even odds of a false positive. Each p-value is still valid on its own ([[P-Value]]); what breaks is the reading of the **list** of significant results.

### The outcome table

After testing $m$ hypotheses and rejecting $R$ of them, the outcomes are:[^bh]

| | Not rejected | Rejected | Total |
|---|---|---|---|
| True null | $U$ | $V$ (false positives) | $m_0$ |
| False null (real effect) | $T$ (false negatives) | $S$ (true positives) | $m_1$ |
| Total | $m - R$ | $R$ | $m$ |

Only $m$ and $R$ are observed. The error rates are functions of the unobserved $V$:

| Error rate | Definition | Controlled by | Typical use |
|---|---|---|---|
| Per-comparison (no correction) | $E[V]/m \le \alpha$ | testing each at $\alpha$ | a single pre-specified test |
| [[Family-Wise Error Rate]] | $P(V \ge 1)$ | Bonferroni, Holm | confirmatory tests, genome-wide association thresholds, clinical claims |
| [[False Discovery Rate]] | $E[V/\max(R, 1)]$ | [[Benjamini-Hochberg Procedure]] | screens: expression, peaks, enrichment |

```mermaid
flowchart TD
    Q["How many tests,<br/>and what will the list be used for?"] --> A{"Is any single false positive costly?<br/>(clinical claim, confirmatory test)"}
    A -- yes --> F["control the FWER<br/>Bonferroni or Holm"]
    A -- no --> B{"Is the list a set of candidates<br/>for follow-up?"}
    B -- yes --> D["control the FDR<br/>Benjamini-Hochberg, q-values"]
    B -- no --> E["one pre-specified test:<br/>no correction needed"]
```

### Adjusted p-values

Instead of changing the threshold, a procedure can report for each hypothesis an **adjusted p-value**: the smallest family-level error rate at which that hypothesis would be rejected. Comparing it with the chosen level (0.05 for FWER, often 0.05 or 0.1 for FDR) reproduces the procedure's decisions.[^isl13] For Bonferroni it is $\min(1, m p)$; for Holm and Benjamini-Hochberg it is computed from the ordered p-values ([[Family-Wise Error Rate]], [[Benjamini-Hochberg Procedure]]). An adjusted p-value refers to the family: it changes if genes are added or removed.

### Bio: 20,000 genes and the genome-wide threshold

The simulation in the Computational representation is a screen of 20,000 genes of which 1,000 truly change. Testing each at 0.05 calls 1,934 genes, of which 997 are false: about half of the list. Bonferroni at FWER 0.05 calls 117 genes with no false positive, but misses 883 real effects. Benjamini-Hochberg at FDR 0.05 calls 686 genes, of which 33 (4.8 %) are false. This is why expression studies control the FDR, while association studies, which test very many variants and expect few real signals, use a family-wise threshold: the conventional $5 \times 10^{-8}$ came from a Bonferroni-type correction for a genome-wide screen,[^risch] and equals $0.05 / 10^6$, a two-sided $|z| > 5.45$. The power cost of such thresholds is quantified in [[Statistical Power#Multiple testing raises the bar]].

## Advanced (L3)

- **Dependence changes the effective number of tests.** Neighbouring variants in linkage disequilibrium and co-expressed genes give correlated statistics. Bonferroni stays valid, but becomes conservative: with 1,000 tests in blocks of 10, its real FWER falls from 0.050 to 0.024 when the within-block correlation is 0.9, and to 0.008 at 0.99 (Exercise 5). The 1,000 tests then behave like fewer independent ones. Max-statistic [[Permutation Test|permutation]] thresholds measure that effective number directly from the data ([[Linkage Disequilibrium]]).
- **Defining the family is a choice.** Five contrasts on 20,000 genes can be corrected per contrast (20,000 tests each) or jointly (100,000). Neither is wrong, but the choice must be made before looking, and reported. Unreported analysis variants are hidden members of the family ([[P-Hacking]], [[Analytical Flexibility]]).
- **Filtering before testing.** Removing hypotheses that cannot be significant, such as genes with very low counts whose discrete p-values cannot be small ([[P-Value#Reading the four shapes]]), reduces $m$ and increases power, provided the filter does not use the group labels or the test results. Filtering on p-values, then correcting, double-dips and breaks the guarantee.
- **Correction cannot fix a broken null.** If the p-values are miscalibrated (a missing batch effect, an underestimated variance), every procedure inherits the error: the p-value histogram must be checked first ([[P-Value#Reading the four shapes]], [[Batch Effect]]).
- **Selection biases estimates too.** Effects of the genes that pass a stringent threshold are overestimated, because selection keeps the tests where noise pushed in the right direction ([[Statistical Power#Low power exaggerates what is found]], [[Effect Size]]). Independent replication, not a smaller p-value, removes this bias.

## Mathematical representation

- **Family**: hypotheses $H_1, \dots, H_m$ with p-values $p_1, \dots, p_m$; $I_0 \subseteq \{1, \dots, m\}$ the unknown set of true nulls, $m_0 = |I_0|$.
- **A procedure** is a rule $\mathcal R(p_1, \dots, p_m) \subseteq \{1, \dots, m\}$ of rejected indices; $R = |\mathcal R|$, $V = |\mathcal R \cap I_0|$, $S = R - V$.
- **Expected false positives without correction**: $E[V] = \sum_{i \in I_0} P(p_i \le \alpha) \le m_0\alpha$, with no assumption on dependence.
- **Union bound**: $P(V \ge 1) = P\big(\bigcup_{i \in I_0} \{p_i \le \alpha/m\}\big) \le m_0 \alpha/m \le \alpha$: Bonferroni controls the FWER under any dependence ([[Family-Wise Error Rate]]).
- **Independence**: $P(V \ge 1) = 1 - (1 - \alpha)^{m_0}$ when each test is at level $\alpha$.
- **FDR**: $E[Q]$ with $Q = V/\max(R, 1)$, the false discovery proportion ([[False Discovery Rate]]).
- **Adjusted p-value** of $H_i$ for a procedure indexed by its level $\gamma$: $\tilde p_i = \inf\{\gamma : H_i \in \mathcal R_\gamma\}$.

## Computational representation

The table above, the genome-wide threshold, and a simulated screen (invented: 20,000 genes, the last 1,000 changed with mean $z = 3.5$) under three rules:

```python
import random
from statistics import NormalDist

PHI = NormalDist()
alpha = 0.05
for m in (1, 14, 100, 20_000):
    print(f"m = {m:6d}: expected false positives {m * alpha:7.2f}, P(at least one) = {1 - (1 - alpha) ** m:.3f}")
print(f"genome-wide: 0.05 / 1e6 = {0.05 / 1e6:.0e}, two-sided |z| > {PHI.inv_cdf(1 - 0.05 / 1e6 / 2):.2f}")


def p_two_sided(z):
    return 2 * (1 - PHI.cdf(abs(z)))


def bh_reject(p, q):
    """Benjamini-Hochberg: indices of rejected hypotheses at FDR level q."""
    m = len(p)
    order = sorted(range(m), key=p.__getitem__)
    k = max((i + 1 for i, j in enumerate(order) if p[j] <= (i + 1) * q / m), default=0)
    return set(order[:k])


# Simulated screen (invented): 20,000 genes, the last 1,000 truly changed (mean z = 3.5)
rng = random.Random(23)
m, m1 = 20_000, 1_000
p = [p_two_sided(rng.gauss(0, 1)) for _ in range(m - m1)] + [p_two_sided(rng.gauss(3.5, 1)) for _ in range(m1)]
null = set(range(m - m1))
rules = {"none (p <= 0.05)": {i for i in range(m) if p[i] <= 0.05},
         "Bonferroni (FWER 0.05)": {i for i in range(m) if p[i] <= 0.05 / m},
         "Benjamini-Hochberg (FDR 0.05)": bh_reject(p, 0.05)}
for name, rejected in rules.items():
    V = len(rejected & null)
    R = len(rejected)
    print(f"{name:30s} R = {R:5d}  V = {V:4d}  S = {R - V:4d}  V/R = {V / max(R, 1):.3f}")
```

```text
m =      1: expected false positives    0.05, P(at least one) = 0.050
m =     14: expected false positives    0.70, P(at least one) = 0.512
m =    100: expected false positives    5.00, P(at least one) = 0.994
m =  20000: expected false positives 1000.00, P(at least one) = 1.000
genome-wide: 0.05 / 1e6 = 5e-08, two-sided |z| > 5.45
none (p <= 0.05)               R =  1934  V =  997  S =  937  V/R = 0.516
Bonferroni (FWER 0.05)         R =   117  V =    0  S =  117  V/R = 0.000
Benjamini-Hochberg (FDR 0.05)  R =   686  V =   33  S =  653  V/R = 0.048
```

In real data $V$ is unknown; only the simulation can count it. SciPy's `scipy.stats.false_discovery_control` returns Benjamini-Hochberg adjusted p-values.

## Worked example

> [!example] Reporting the simulated screen
> 1. **Raw p-values**: 1,934 genes below 0.05. Expected false positives among the 19,000 null genes: $19{,}000 \times 0.05 = 950$ (997 observed). The list is about half noise.
> 2. **Choose the error rate first**: the list will be followed up by pathway analysis and a few validation experiments, so a small proportion of false leads is acceptable: control the FDR at 5 %.
> 3. **Apply Benjamini-Hochberg**: 686 genes. On average no more than about 5 % of such a list is false (here 33 of 686).
> 4. **For a confirmatory claim** about one gene in a diagnostic panel, Bonferroni's 117 genes carry a stronger guarantee: the probability that even one of them is false is at most 5 %.
> 5. **Report** the number of tests, the error rate, the procedure and the adjusted p-values, so that a reader can re-apply another threshold.

## Common misconceptions

> [!warning] "Correction is only for borderline p-values"
> With 20,000 tests, chance alone produces p-values near $1/20{,}000 = 5 \times 10^{-5}$ for the smallest null gene. A raw $p = 10^{-4}$ that looks convincing is unremarkable in a genome-wide screen.

> [!warning] "An adjusted p-value of 0.03 means a 3 % chance that this gene is a false positive"
> A Bonferroni or Holm adjusted p-value refers to the probability of any false positive in the family; a Benjamini-Hochberg adjusted value refers to the expected proportion of false discoveries in a list cut at that value. Neither is the probability that this gene is null ([[False Discovery Rate#Advanced (L3)]]).

> [!warning] "Always use Bonferroni to be safe"
> Safety against any false positive is paid with power: in the simulation, 883 of 1,000 real effects were missed. For screening, controlling the FDR is the appropriate and standard choice.[^bh]

> [!warning] "Correcting makes a result trustworthy"
> Corrections assume valid p-values. A batch effect or a wrong variance model produces inflated p-values that survive any correction, and a correct but underpowered study still exaggerates the effects it finds.

## Exercises

> [!question] Exercise 1 (L2)
> A lab tests 14 candidate genes at $\alpha = 0.05$ each, none of which truly changes. Compute the expected number of false positives and the probability of at least one (independent tests). Which per-test level gives a probability of at most 0.05?

> [!success]- Solution
> $E[V] = 14 \times 0.05 = 0.7$; $P(V \ge 1) = 1 - 0.95^{14} = 0.512$. Bonferroni uses $0.05/14 = 0.0036$; under independence the exact level is $1 - 0.95^{1/14} = 0.0037$ (Šidák, [[Family-Wise Error Rate]]).

> [!question] Exercise 2 (L2)
> Derive the genome-wide threshold from one million tests and a family-wise level of 0.05. What would Bonferroni give for ten million imputed variants, and why is that stricter than needed?

> [!success]- Solution
> $0.05/10^6 = 5 \times 10^{-8}$. For $10^7$ variants, $5 \times 10^{-9}$. Imputed variants are strongly correlated with their neighbours (linkage disequilibrium), so ten million tests carry far fewer independent tests; Bonferroni then overcorrects (Advanced).[^risch]

> [!question] Exercise 3 (L2)
> In the Benjamini-Hochberg row of the simulation, compute the false discovery proportion, the power (fraction of real effects found) and the number of false negatives.

> [!success]- Solution
> $V/R = 33/686 = 0.048$. Power $= S/m_1 = 653/1{,}000 = 0.653$. False negatives $T = m_1 - S = 347$. Bonferroni has power $117/1{,}000 = 0.117$.

> [!question] Exercise 4 (L3)
> A study compares 3 treatments to a control on 20,000 genes and corrects each contrast separately at FDR 5 %. A reviewer asks for a single correction over all 60,000 tests. Discuss both choices.

> [!success]- Solution
> Per contrast, each gene list has its own FDR guarantee, which matches how each list is used. Jointly, the guarantee covers the union of all lists, and thresholds become stricter. Both are defensible if decided in advance; the error is to choose after seeing which one gives more hits. A FWER correction across contrasts would also count the 3 contrasts as members of the family.

> [!question] Exercise 5 (L3, Python)
> Simulate 1,000 two-sided z tests in 100 blocks of 10, with correlation $\rho$ inside blocks and no real effect. Estimate the FWER of Bonferroni at 0.05 for $\rho = 0, 0.5, 0.9, 0.99$ over 4,000 replications.

> [!success]- Solution
> ```python
> import numpy as np
> from statistics import NormalDist
>
> rng = np.random.default_rng(8)
> m, block, reps, alpha = 1000, 10, 4000, 0.05
> z_crit = NormalDist().inv_cdf(1 - alpha / m / 2)            # two-sided Bonferroni threshold
> for rho in (0.0, 0.5, 0.9, 0.99):
>     shared = rng.normal(size=(reps, m // block, 1))          # one factor per block of 10 tests
>     z = np.sqrt(rho) * shared + np.sqrt(1 - rho) * rng.normal(size=(reps, m // block, block))
>     fwer = np.mean(np.abs(z).max(axis=(1, 2)) > z_crit)
>     print(f"within-block correlation {rho:4.2f}: Bonferroni FWER {fwer:.4f} (target {alpha})")
> ```
> Output: `0.0500`, `0.0475`, `0.0243`, `0.0077` for $\rho = 0, 0.5, 0.9, 0.99$. Bonferroni never exceeds the target, but with strong correlation it behaves as if there were far fewer tests (near 100 blocks at $\rho = 0.99$), and wastes power.

## Mastery checklist

- [ ] 1 Recognized: I can explain why testing 20,000 genes at 0.05 gives about 1,000 false positives.
- [ ] 2 Understood: I can fill in the outcome table and define per-comparison, family-wise and false discovery error rates, and adjusted p-values.
- [ ] 3 Practiced: I can apply Bonferroni, Holm and Benjamini-Hochberg to a vector of p-values and derive the $5 \times 10^{-8}$ threshold.
- [ ] 4 Applied: I chose and justified an error rate for a real screen (expression, variants, search hits in [[05-sequence-search]]) and reported the adjusted p-values.
- [ ] 5 Explained: I can explain the effects of dependence, the choice of the family, filtering and selection bias on multiple-testing guarantees.

## References

[^isl13]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 13 "Multiple Testing" (family-wise error rate, false discovery rate, adjusted p-values).
[^holmes]: [[Modern Statistics for Modern Biology (Holmes)]], treatment of multiple testing.
[^ph525]: [[HarvardX PH525x - Data Analysis for the Life Sciences]], PH525.2x to 4x (inference for high-throughput experiments, multiple testing).
[^bh]: [[Benjamini 1995 - Controlling the False Discovery Rate]], *J R Stat Soc B* 57(1):289-300 (the outcome table, the FDR, the faults of FWER control in large problems).
[^risch]: [[Risch 1996 - The Future of Genetic Studies of Complex Human Diseases]], *Science* 273:1516-1517 (the $5 \times 10^{-8}$ genome-wide threshold from a Bonferroni-type correction).
[^ioannidis]: [[Ioannidis 2005 - Why Most Published Research Findings Are False]], *PLoS Medicine* 2(8):e124.
