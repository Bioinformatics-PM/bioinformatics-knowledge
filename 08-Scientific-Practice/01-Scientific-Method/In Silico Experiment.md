---
aliases:
  - Computational Experiment
  - Simulation Study
  - In Silico Benchmark
  - Expérience in silico
tags:
  - type/concept
  - domain/scientific-practice
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Hypothesis]]"
  - "[[Controlled Experiment]]"
  - "[[Scientific Model]]"
  - "[[Random Number Generation]]"
  - "[[Monte Carlo Method]]"
related:
  - "[[Benchmarking]]"
  - "[[Numerical Testing]]"
  - "[[Bioinformatics Tool Benchmarking]]"
  - "[[Benchmark Dataset]]"
  - "[[Experimental Control]]"
  - "[[False Discovery Rate]]"
  - "[[Confirmation Bias]]"
  - "[[Hierarchy of Evidence]]"
projects:
  - "[[07-evolution-simulator]]"
  - "[[05-sequence-search]]"
sources:
  - "[[Morris 2019 - Using Simulation Studies to Evaluate Statistical Methods]]"
  - "[[Weber 2019 - Essential Guidelines for Computational Method Benchmarking]]"
  - "[[Benjamini 1995 - Controlling the False Discovery Rate]]"
  - "[[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]]"
  - "[[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]]"
---

# In Silico Experiment

> [!abstract]
> An in silico experiment tests a hypothesis about a method or a model by computation: data are generated with a truth you know, the methods are run on them, and their output is scored against that truth, with negative and positive controls and enough repetitions to measure the uncertainty.

## Definition

An **in silico experiment** (computational experiment, simulation study) is an experiment whose material is data produced or chosen so that the underlying truth is known, and whose treatments are methods, parameters or models. Because the data come from a known **data-generating mechanism**, the truth (a parameter, a set of differentially expressed genes, the true variants) is available, so properties such as bias, error rates and power can be measured directly.[^morris] Like a [[Controlled Experiment]], it needs a hypothesis stated before the run, controls, replication and a fixed measurement.

## Why it matters

- **Real data rarely come with answers.** Experimental datasets often lack a ground truth, which makes performance metrics hard to compute; simulated data can carry a planted signal, such as which genes are truly differentially expressed.[^weber]
- **Methods are chosen on benchmarks.** Aligners, variant callers and differential expression tools are compared on data with known truth; neutral comparisons are especially valuable ([[Bioinformatics Tool Benchmarking]]).[^weber]
- **Pipelines need a check that can fail.** Running an analysis on simulated data with a known answer detects bugs that favour the hypothesis as well as those that oppose it ([[Confirmation Bias]], [[Numerical Testing]]).
- **Lab projects are in silico experiments.** [[07-evolution-simulator]] varies one parameter at a time with fixed seeds; [[05-sequence-search]] states a hypothesis about speed and accuracy before benchmarking.

## Core (L2)

### The controlled experiment, translated

| Element | Wet lab | In silico |
|---|---|---|
| Hypothesis | written before the experiment | written before the run, with the metric and threshold that decide it |
| Experimental unit | an animal, a culture | one simulated dataset (not one gene of it) |
| Treatment | a drug, a knockout | a method, a parameter value, a model |
| Truth | unknown, inferred | known by construction |
| Negative control | vehicle, no treatment | data with no signal: every call is false |
| Positive control | a treatment known to work | data with a strong signal: a working method must find it |
| Assay control | calibration standard | an "oracle" that returns the truth: checks the scoring code |
| Replication | biological replicates | independent datasets from different seeds, with a Monte Carlo standard error |
| Bias protection | randomization, blinding | metrics and conditions fixed before seeing results; seeds recorded[^sandve] |

The experimental unit decides the sample size: 20 simulated datasets of 2,000 genes are 20 replicates, not 40,000, exactly as in [[Pseudoreplication]].

### Planning with ADEMP

Morris, White and Crowther structure a simulation study in five parts:[^morris]

1. **Aims**: the question, phrased as a testable [[Hypothesis]].
2. **Data-generating mechanisms**: how data are simulated, and in which conditions (sample size, effect size, proportion of signal).
3. **Estimands**: the true quantities the methods target; here, which genes are differentially expressed.
4. **Methods**: the procedures compared, including a baseline.
5. **Performance measures**: how output is scored against the truth (bias, coverage, false discovery proportion, true positive rate), each reported with its Monte Carlo standard error.

```mermaid
flowchart LR
    H["Hypothesis<br/>(metric + threshold)"] --> D["Data-generating mechanism<br/>truth known"]
    D --> N["Negative control:<br/>no signal"]
    D --> S["Main conditions"]
    D --> P["Positive control:<br/>strong signal"]
    N --> M["Methods + oracle"]
    S --> M
    P --> M
    M --> R["Score against truth<br/>× n datasets"]
    R --> V{"Hypothesis<br/>supported?"}
```

### Where the truth comes from

| Source of data | Truth | Realism | Main risk |
|---|---|---|---|
| Simulated | planted, exact | only what the simulator models | results that hold for the simulator only |
| Experimental with designed truth (spike-ins, mixtures) | known by design | real noise, but spike-ins may not vary like biology | truth narrower than real signals |
| Semi-simulated: real data plus an in silico signal | planted in real background | realistic variability and correlation | the planted signal itself is simulated |

All three are described by Weber and colleagues, who require simulations to be checked against real data by comparing empirical summaries of both ([[Benchmark Dataset]]).[^weber]

## Advanced (L3)

### The simulator is a model

A simulation answers questions about its [[Scientific Model|model]]. A method that assumes the same distribution as the simulator enjoys a home advantage: a tool built on a negative binomial model, tested on negative binomial counts, is tested where its assumptions hold exactly. Remedies follow the table above: vary the data-generating mechanism (other distributions, outliers, correlated genes), add semi-simulated data, and compare summaries of simulated and real data, such as the mean-variance relation or the fraction of zeros.[^weber]

### Monte Carlo error and the number of repetitions

Every performance number from $n_{\text{sim}}$ datasets is an estimate, and its Monte Carlo standard error should be reported.[^morris] For an error rate near $p$, $\mathrm{MCSE} = \sqrt{p(1 - p)/n_{\text{sim}}}$, so checking a 5 % rate to $\pm 0.01$ takes about 475 datasets (Exercise 3); 20 datasets cannot distinguish 0 % from 5 %. Plan $n_{\text{sim}}$ from the precision the hypothesis needs, as [[Statistical Power]] plans a sample size ([[Monte Carlo Method]]).

### Hypothesis first, all conditions reported

A benchmark designed by the authors of one method can choose the conditions where it shines; neutral benchmarks, run independently of method development, guard against that.[^weber] Writing the hypothesis, metrics and conditions before the runs, and reporting every condition, is the in silico form of [[Preregistration]]. The same reasoning applies to counterfactuals: a simulation can run one population with and without an intervention, which no laboratory can ([[Causality#Advanced (L3)]]).

## Mathematical representation

- **Truth.** A data-generating mechanism with parameters $\theta$ produces a dataset $D \sim P_\theta$ and a known set $T$ of truly differentially expressed genes among $m$ genes.
- **Method.** A method returns the set $S$ of genes it calls.
- **Scores.** False discovery proportion and true positive rate:
$$\mathrm{FDP} = \frac{|S \setminus T|}{\max(|S|, 1)}, \qquad \mathrm{TPR} = \frac{|S \cap T|}{\max(|T|, 1)}.$$
The **false discovery rate** is $\mathrm{FDR} = E[\mathrm{FDP}]$, the expected proportion of false rejections among rejections ([[False Discovery Rate]]).[^bh]
  > [!tip] In plain words
  > FDP is the share of the called genes that are wrong; TPR is the share of the truly changed genes that are found. With 50 genes called, 40 rightly, and 80 true ones in all, FDP is 20 % and TPR 50 %.
- **Estimate and its error.** Over $n_{\text{sim}}$ independent datasets with scores $x_1, \dots, x_{n_{\text{sim}}}$: $\bar x$ and $\mathrm{MCSE} = s / \sqrt{n_{\text{sim}}}$, with $s$ the sample standard deviation.[^morris]
- **Negative control.** If $T = \emptyset$, any call is false: $\mathrm{FDP} = 1$ when $S \neq \emptyset$, so $\mathrm{FDR} = P(S \neq \emptyset)$, the family-wise error rate. FDR equals FWER when all null hypotheses are true.[^bh]
- **Expected FDP of unadjusted tests.** With $m_0$ null genes tested at level $\alpha$ and $m_1$ true ones found with power $1 - \beta$, $\mathrm{FDP} \approx \frac{m_0 \alpha}{m_0 \alpha + m_1 (1 - \beta)}$.

## Computational representation

A benchmark of three ways to call differentially expressed genes on invented RNA-seq counts: negative binomial counts with variance $\mu + \alpha \mu^2$, the form used by DESeq2,[^love] 2,000 genes, 6 replicates per group, 10 % of genes changed two-fold. The Benjamini-Hochberg procedure controls the FDR for independent test statistics ([[Benjamini-Hochberg Procedure]]).[^bh]

**Hypotheses, written before the run.** H1: a Welch t-test on $\log_2(\text{count} + 1)$ with BH at $q = 0.05$ keeps the mean FDP at or below 0.05 in every condition. H2: a cutoff $|\log_2 \text{fold change}| \ge 1$ does not (mean FDP above 0.05 in at least one condition).

```python
import numpy as np
from scipy import stats

G, N_REP, DISPERSION = 2000, 6, 0.1     # genes, replicates per group, NB dispersion


def simulate(rng: np.random.Generator, p_de: float = 0.1, lfc: float = 1.0, n_rep: int = N_REP):
    """Invented RNA-seq counts for groups A and B, and the true DE mask (the ground truth)."""
    mu = np.exp(rng.normal(np.log(100), 1.5, size=G))             # baseline mean of each gene
    de = rng.random(G) < p_de                                     # which genes truly change
    fold = np.where(de, 2.0 ** (lfc * rng.choice([-1, 1], size=G)), 1.0)
    r = 1 / DISPERSION                                            # NB: variance = m + DISPERSION m^2
    def counts(m):
        return rng.negative_binomial(r, r / (r + m[:, None]), size=(G, n_rep))
    return counts(mu), counts(mu * fold), de


def welch_p(a: np.ndarray, b: np.ndarray) -> np.ndarray:
    """Two-sided Welch t-test per gene on log2(count + 1); untestable genes get p = 1."""
    x, y, n = np.log2(a + 1), np.log2(b + 1), a.shape[1]
    va, vb = x.var(1, ddof=1) / n, y.var(1, ddof=1) / n
    with np.errstate(divide="ignore", invalid="ignore"):
        t = (y.mean(1) - x.mean(1)) / np.sqrt(va + vb)
        df = (va + vb) ** 2 / ((va ** 2 + vb ** 2) / (n - 1))
        return np.nan_to_num(2 * stats.t.sf(np.abs(t), df), nan=1.0)


def bh(p: np.ndarray, q: float = 0.05) -> np.ndarray:
    """Benjamini-Hochberg step-up procedure: mask of rejected hypotheses at FDR level q."""
    order = np.argsort(p)
    below = p[order] <= q * np.arange(1, p.size + 1) / p.size
    k = below.nonzero()[0].max() + 1 if below.any() else 0
    mask = np.zeros(p.size, dtype=bool)
    mask[order[:k]] = True
    return mask


METHODS = {   # each maps (counts A, counts B) to a boolean mask of genes called DE
    "fold change": lambda a, b: np.abs(np.log2((b.mean(1) + 1) / (a.mean(1) + 1))) >= 1,
    "t, raw p":    lambda a, b: welch_p(a, b) < 0.05,
    "t + BH":      lambda a, b: bh(welch_p(a, b)),
}


def score(called: np.ndarray, de: np.ndarray) -> tuple[float, float, bool]:
    """False discovery proportion, true positive rate, and whether anything was called."""
    fdp = (called & ~de).sum() / max(called.sum(), 1)
    tpr = (called & de).sum() / max(de.sum(), 1)
    return fdp, tpr, bool(called.any())


def benchmark(n_sim: int = 20, seed: int = 2019, **dgm) -> None:
    """Run every method on n_sim simulated datasets; print mean ± Monte Carlo SE."""
    rng = np.random.default_rng(seed)
    rows = {name: [] for name in ["oracle", *METHODS]}
    for _ in range(n_sim):
        a, b, de = simulate(rng, **dgm)
        rows["oracle"].append(score(de, de))                      # control of the scoring code
        for name, method in METHODS.items():
            rows[name].append(score(method(a, b), de))
    for name, r in rows.items():
        r = np.array(r, dtype=float)
        m, se = r.mean(0), r.std(0, ddof=1) / np.sqrt(n_sim)
        print(f"{name:11s} FDP {m[0]:.3f} ± {se[0]:.3f}   TPR {m[1]:.3f} ± {se[1]:.3f}   any call {m[2]:.2f}")


benchmark()                       # main condition: 10% DE genes, fold change 2
```

```text
oracle      FDP 0.000 ± 0.000   TPR 1.000 ± 0.000   any call 1.00
fold change FDP 0.026 ± 0.004   TPR 0.476 ± 0.007   any call 1.00
t, raw p    FDP 0.336 ± 0.008   TPR 0.833 ± 0.004   any call 1.00
t + BH      FDP 0.030 ± 0.007   TPR 0.167 ± 0.011   any call 1.00
```

The two controls reuse the same code with another data-generating mechanism:

```python
print("-- negative control: no DE gene")
benchmark(p_de=0.0)
print("-- positive control: fold change 8")
benchmark(lfc=3.0)
```

```text
-- negative control: no DE gene
oracle      FDP 0.000 ± 0.000   TPR 0.000 ± 0.000   any call 0.00
fold change FDP 0.950 ± 0.050   TPR 0.000 ± 0.000   any call 0.95
t, raw p    FDP 1.000 ± 0.000   TPR 0.000 ± 0.000   any call 1.00
t + BH      FDP 0.000 ± 0.000   TPR 0.000 ± 0.000   any call 0.00
-- positive control: fold change 8
oracle      FDP 0.000 ± 0.000   TPR 1.000 ± 0.000   any call 1.00
fold change FDP 0.009 ± 0.001   TPR 0.998 ± 0.001   any call 1.00
t, raw p    FDP 0.295 ± 0.006   TPR 0.997 ± 0.001   any call 1.00
t + BH      FDP 0.036 ± 0.003   TPR 0.991 ± 0.002   any call 1.00
```

## Worked example

> [!example] Reading the benchmark above
> 1. **Controls first.** The oracle scores FDP 0 and TPR 1, so the scoring code is right. In the positive control every method finds over 99 % of the changed genes, so none is broken. In the negative control every call is false by construction.
> 2. **H1 (t + BH).** Mean FDP 0.030 ± 0.007 (main), 0.000 (no signal, no call in any of the 20 datasets), 0.036 ± 0.003 (strong signal): at or below 0.05 everywhere. **Supported**, in these conditions.
> 3. **H2 (fold-change cutoff).** In the main condition its FDP is 0.026 ± 0.004: alone, this would refute H2. The negative control shows the cutoff calls genes in 19 of 20 datasets without any signal, mean FDP 0.95. **Supported**, and only because the negative control was run. The cutoff has no error control: its FDP depends on how much true signal the data contain.
> 4. **Unadjusted tests.** With $m_0 \approx 1800$ null genes, $\alpha = 0.05$ and $m_1 \approx 200$ true ones found with power 0.833, the formula predicts $\frac{90}{90 + 167} \approx 0.35$; observed 0.336. Multiple testing, quantified ([[Multiple Testing Correction]]).
> 5. **The price.** Error control costs power: t + BH finds 17 % of the changed genes against 83 % for raw p-values. A better test (shrinkage of variances, a count model) would be the next experiment, not a change of threshold after seeing the results.

## Common misconceptions

> [!warning] "The method passed on simulated data, so it works on real data"
> It works on the simulator's model. Simulations must be checked against real data, and semi-simulated or experimental benchmarks complement them.[^weber]

> [!warning] "One run with one seed is the result"
> A run is one experimental unit. Without repetitions there is no Monte Carlo standard error, and with 20 datasets an error rate of 0 cannot be told apart from 0.05.[^morris]

> [!warning] "Controls are for the wet lab"
> Here the negative control was the only condition that revealed the fold-change cutoff's lack of error control, and the oracle is the only check of the scoring code. A benchmark without controls can pass a broken method.

> [!warning] "A fixed seed makes the result correct"
> A seed makes the run reproducible, which is a requirement;[^sandve] it says nothing about whether another seed gives the same conclusion. Repetitions do.

## Exercises

> [!question] Exercise 1 (L2)
> A team compares two variant callers. They simulate a genome by inserting 10,000 known SNVs into a reference, simulate reads at 10×, 30× and 60× coverage, call variants, and report precision and recall. Map the study onto ADEMP and name a negative and a positive control.

> [!success]- Solution
> Aims: which caller has higher precision and recall, and how this depends on coverage. Data-generating mechanisms: the reference with planted SNVs, reads simulated at three coverages. Estimands: the set of planted SNVs. Methods: the two callers (plus an oracle that outputs the planted set). Performance: precision and recall against the planted set, over several simulated read sets, with Monte Carlo standard errors.[^morris] Negative control: reads simulated from the unmodified reference, where every call is false. Positive control: very high coverage with error-free reads, where both callers should recover nearly all SNVs ([[Precision and Recall]], [[Variant Calling]]).

> [!question] Exercise 2 (L2)
> Truth $T = \{g_1, g_2, g_3, g_4\}$ among 10 genes. A method calls $S = \{g_1, g_2, g_7\}$. Compute the FDP and the TPR. What are they if the method calls nothing?

> [!success]- Solution
> $|S \setminus T| = 1$ ($g_7$), $|S| = 3$: FDP $= 1/3$. $|S \cap T| = 2$: TPR $= 2/4 = 0.5$. Calling nothing gives FDP $= 0$ (by the convention $\max(|S|, 1)$) and TPR $= 0$: an empty answer is never wrong and never useful, which is why both measures are reported.

> [!question] Exercise 3 (L2)
> How many simulated datasets are needed to estimate a family-wise error rate near 0.05 with a Monte Carlo standard error of 0.01?

> [!success]- Solution
> $n_{\text{sim}} = p(1 - p)/\mathrm{MCSE}^2 = 0.05 \times 0.95 / 0.01^2 = 475$.
> ```python
> print(round(0.05 * 0.95 / 0.01 ** 2))
> ```
> Output: `475`. The 20 datasets of the negative control above can show a gross failure (the fold-change cutoff), not a rate of 0.06 instead of 0.05.

> [!question] Exercise 4 (L3, Python)
> Rerun the main condition with 3 replicates per group (`benchmark(n_rep=3)`). Do H1 and H2 still hold? What would you change in the design?

> [!success]- Solution
> ```python
> benchmark(n_rep=3)
> ```
> ```text
> oracle      FDP 0.000 ± 0.000   TPR 1.000 ± 0.000   any call 1.00
> fold change FDP 0.252 ± 0.007   TPR 0.483 ± 0.006   any call 1.00
> t, raw p    FDP 0.463 ± 0.010   TPR 0.354 ± 0.007   any call 1.00
> t + BH      FDP 0.050 ± 0.050   TPR 0.000 ± 0.000   any call 0.05
> ```
> H2 now holds even in the main condition: with noisier means the fold-change cutoff makes a quarter of its calls wrongly. H1 cannot be decided: t + BH called a gene in a single dataset, and that call was false, so the mean FDP is $1/20$ with an MCSE as large as the estimate. With 3 replicates the test has almost no power at fold change 2; to test H1 here, increase $n_{\text{sim}}$ (Exercise 3) and report the loss of power as a result in its own right.

> [!question] Exercise 5 (L3)
> Authors of a new differential expression tool simulate counts from exactly the negative binomial model their tool assumes, in one condition, and report that it beats three competitors. List the weaknesses of this in silico experiment and a design that fixes them.

> [!success]- Solution
> Home advantage: the data satisfy the new tool's assumptions exactly (The simulator is a model). One condition: no evidence of robustness. Non-neutral authors may have tuned their own tool more carefully. Fixes: several data-generating mechanisms (other count distributions, outliers, low depth), semi-simulated data with a signal planted in real counts and simulated data checked against empirical summaries of real data,[^weber] the same tuning effort for every tool, hypotheses and metrics fixed in advance, Monte Carlo standard errors, and ideally a neutral group running the comparison ([[Bioinformatics Tool Benchmarking]]).

## Mastery checklist

- [ ] 1 Recognized: I can say what makes a computation an experiment: a hypothesis, a known truth, controls and replication.
- [ ] 2 Understood: I can map a simulation study onto ADEMP and onto the vocabulary of a controlled experiment, including the experimental unit.
- [ ] 3 Practiced: I can write a benchmark with a known truth, an oracle, negative and positive controls, and Monte Carlo standard errors.
- [ ] 4 Applied: I tested a hypothesis about my own Lab code ([[07-evolution-simulator]], [[05-sequence-search]]) with a design written before the runs.
- [ ] 5 Explained: I can explain why a simulator favours methods that share its model, how many repetitions a claim needs, and when semi-simulated or experimental truth is required.

## References

[^morris]: [[Morris 2019 - Using Simulation Studies to Evaluate Statistical Methods]], *Statistics in Medicine*.
[^weber]: [[Weber 2019 - Essential Guidelines for Computational Method Benchmarking]], *Genome Biology*.
[^bh]: [[Benjamini 1995 - Controlling the False Discovery Rate]], *Journal of the Royal Statistical Society, Series B*.
[^love]: [[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]], *Genome Biology*.
[^sandve]: [[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]], *PLoS Computational Biology*, rule 6.
