---
aliases:
  - P-hacking
  - Data Dredging
  - Researcher Degrees of Freedom
  - Significance Chasing
tags:
  - type/concept
  - domain/scientific-practice
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[P-Value]]"
  - "[[Hypothesis Testing]]"
  - "[[Multiple Testing Correction]]"
  - "[[Reproducibility Crisis]]"
related:
  - "[[Questionable Research Practice]]"
  - "[[Publication Bias]]"
  - "[[Analytical Flexibility]]"
  - "[[Preregistration]]"
  - "[[False Discovery Rate]]"
  - "[[Confirmation Bias]]"
  - "[[Open Science]]"
  - "[[Differential Expression Analysis]]"
  - "[[Batch Effect]]"
  - "[[Replicability]]"
projects: []
sources:
  - "[[Head 2015 - The Extent and Consequences of P-Hacking in Science]]"
  - "[[Simmons 2011 - False-Positive Psychology - Undisclosed Flexibility in Data Collection and Analysis Allows Presenting Anything as Significant]]"
  - "[[Gelman 2014 - The Statistical Crisis in Science]]"
  - "[[Wasserstein 2016 - The ASA Statement on p-Values]]"
  - "[[Ioannidis 2005 - Why Most Published Research Findings Are False]]"
---

# P-Hacking

> [!abstract]
> P-hacking is trying analysis choices (outcomes, samples, subgroups, exclusions, covariates, tools) until a p-value falls below 0.05 and reporting that one: each choice can look reasonable, but together they turn a 5 % false positive rate into 30 or 50 %, and the reported p-value no longer means what it says.

## Definition

**P-hacking** occurs when researchers collect or select data or statistical analyses until non-significant results become significant.[^head] The choices it exploits are **researcher degrees of freedom**: the many decisions in collecting, analysing and reporting data (which outcome, how many observations, which covariates, which conditions) that are made after seeing the data and not disclosed.[^simmons] A p-value is calibrated for one analysis fixed in advance; once the reported analysis is the best of several, its p-value understates the probability of a false positive, which is why proper inference requires full reporting of all the analyses done.[^asa]

## Why it matters

- **Bioinformatics pipelines are gardens of choices.** A differential expression analysis involves a normalization, a low-count filter, covariates (batch, sex), outlier samples, a tool, a threshold and, downstream, an enrichment method and a gene-set database ([[Differential Expression Analysis]]). Each fork is a degree of freedom.
- **Multiple testing correction does not see it.** Benjamini-Hochberg controls the [[False Discovery Rate]] across the genes of one analysis; it knows nothing of the twelve pipelines tried before that one was kept.
- **It is a main source of bias in the literature.** Flexibility in designs, definitions, outcomes and analyses is one of the conditions under which claimed findings are less likely to be true; in Ioannidis's model it raises the bias term $u$ ([[Reproducibility Crisis]]).[^ioannidis]
- **It is widespread.** Text mining of p-values reported across many disciplines found the signature of p-hacking throughout the literature, though its effect on meta-analytic conclusions appeared weak relative to the real effect sizes.[^head]

## Core (L2)

### Recognizing it

The same fork can be p-hacking or good practice: the difference is whether the choice depended on the p-value and whether the other branches are reported.

| Fork (degree of freedom) | P-hacked version | Honest version |
|---|---|---|
| outcome | measure several, report the one that "worked" | name the primary outcome in advance; report all |
| sample size | test, add samples, test again, stop when $p < 0.05$ | fix $n$ by a [[Statistical Power\|power analysis]], or use a planned sequential design |
| subgroups | "the effect is significant in females" after the overall test failed | pre-specify subgroups; test the interaction |
| exclusions | remove the "outlier" sample that kills the effect | write the exclusion rule before unblinding; report with and without |
| covariates, normalization, tool | switch until the gene of interest is significant | fix the pipeline in advance, or report all ([[Analytical Flexibility]]) |
| thresholds | move from FDR 0.05 to 0.1, or from fold change 2 to 1.5, to get a list | fix them in advance |

Warning signs when reading a paper: p-values clustered just under 0.05; many measured variables but few reported; sample sizes without justification; covariates or exclusions that differ between analyses; "a trend toward significance". None proves p-hacking; together they lower your trust. Selective reporting, optional stopping and outcome switching are treated as practices in [[Questionable Research Practice]], with the formula $1 - (1 - \alpha)^k$ for $k$ independent tests.

### Effect on the false positive rate

**Correlated choices inflate less, but still inflate.** Real analysis variants are correlated: two outcomes of the same subjects, two normalizations of the same counts. Simulated best-of-$k$ outcomes, no true effect (code below):

| Correlation between outcomes | Best of 2 | Best of 5 |
|---:|---:|---:|
| 0 (independent) | 0.091 | 0.223 |
| 0.5 | 0.078 | 0.185 |
| 0.8 | 0.074 | 0.127 |

**Forks combine.** Simmons, Nelson and Simonsohn showed by simulation that a few common choices, harmless-looking one at a time, combine into a false positive rate far above 5 %.[^simmons] A re-implementation with their four kinds of choice (two correlated outcomes and their mean; 20 samples per group, plus 10 if needed; whole sample or one of two subgroups; with or without excluding values beyond 2 SD):

| Analyst may choose... | Paths | False positive rate |
|---|---:|---:|
| nothing (pre-specified) | 1 | 0.051 |
| A: outcome (3 options) | 3 | 0.099 |
| B: add 10 per group if not significant | 2 | 0.079 |
| C: whole sample or a subgroup | 3 | 0.119 |
| D: with or without the outlier rule | 2 | 0.115 |
| A + B | 6 | 0.148 |
| A + B + C | 18 | 0.318 |
| A + B + C + D | 36 | 0.507 |

With 36 paths, a coin toss decides whether noise becomes a "finding". Note the row "outlier rule always applied" in the output below (0.107): deleting extreme values and then running a test that assumes nothing was deleted is miscalibrated by itself, even when the rule is fixed in advance.

## Advanced (L3)

### The garden of forking paths

P-hacking suggests deliberate fishing. Gelman and Loken pointed out that the problem remains with a single analysis and an honest hypothesis: if the analysis that was run (which subgroup, which comparison, which transformation) would have been different had the data been different, the p-value is computed against the wrong reference distribution, because its null distribution should include the analyses that would have been chosen for other datasets.[^gelman] A bioinformatician who looks at a PCA plot, sees that one sample "clusters with the other group", drops it and then tests, has walked one path of the garden without ever running a second test. The remedy is the same as for deliberate p-hacking: fix the choices before seeing the outcome ([[Preregistration]]), or treat the analysis as exploratory and confirm on new data ([[Replicability]]).

### Detecting p-hacking: the p-curve

Look only at significant p-values. If an effect is real, small p-values are more likely than p-values near 0.05: the distribution is right-skewed. If there is no effect and studies are simply filtered by the file drawer, significant p-values are uniform on $(0, 0.05)$ ([[Publication Bias]]). If studies are p-hacked, the analyst stops as soon as $p$ crosses 0.05, so values pile up just below the threshold.[^head]

![[p-hacking-p-curve.svg]]

Two cautions. A p-curve diagnoses a set of studies, never one study. And it detects hacking, not falsehood: a real effect studied with peeking produces a p-curve as left-skewed as noise (Exercise 4).

### Remedies

- **Prevent**: pre-specify outcome, sample size, exclusions and pipeline ([[Preregistration]]); a pipeline committed to version control before the data arrive is a cheap version of it.
- **Expose**: report every analysis, or run them all and show how the conclusion varies across the set (multiverse analysis, [[Analytical Flexibility]]).
- **Separate**: explore on one part of the data, confirm on a held-out part or a new cohort.
- **Do not rely on a stricter threshold alone**: in Exercise 3, lowering $\alpha$ to 0.005 cuts the 36-path false positive rate to 0.12, which is 25 times the nominal level.

## Mathematical representation

Let $\Pi$ be the set of analyses an analyst may run on the data $X$ (the garden), each producing a p-value $p_\pi(X)$. Under $H_0$, each $p_\pi$ is uniform, so $P(p_\pi \le \alpha) = \alpha$ for a single, pre-specified $\pi$ ([[P-Value]]). Reporting the best path gives the statistic $p^\ast = \min_{\pi \in \Pi} p_\pi$, with false positive rate

$$\mathrm{FPR}(\Pi) = P_{H_0}\!\left(\min_{\pi \in \Pi} p_\pi \le \alpha\right) = P_{H_0}\!\left(\bigcup_{\pi \in \Pi} \{p_\pi \le \alpha\}\right),$$

bounded by $\alpha \le \mathrm{FPR}(\Pi) \le \min(1, |\Pi|\,\alpha)$. The lower bound is reached when all paths give the same p-value (perfect correlation); the value $1 - (1 - \alpha)^{|\Pi|}$ when they are independent. Real gardens lie in between: 36 correlated paths give 0.507, far from the bound $36 \times 0.05 = 1.8$. Sequential choices (stop or continue) make $\Pi$ data-dependent, which is the forking-paths case: what matters is not how many tests were run but how many would have been run across possible datasets.[^gelman]

> [!tip] In plain words
> Try every analysis and keep the smallest p-value. When there is no real effect, a false alarm occurs as soon as any one of the p-values falls to $\alpha$ or below, so adding analyses can raise the risk but never lower it.

**p-curve.** For a one-sided test with noncentrality $\delta$ (a z-test), the density of $p$ given $p < \alpha$ is $f(p) \propto \exp\!\left(\delta z_p - \delta^2/2\right)$, where $z_p = \Phi^{-1}(1 - p)$: constant when $\delta = 0$ (uniform), decreasing in $p$ when $\delta > 0$ (right skew). A density increasing toward $\alpha$ is incompatible with any $\delta \ge 0$ in a single pre-specified test, hence the signature of selection within studies.

## Computational representation

**Correlated outcomes** (standard library): the best of $k$ outcomes, each with SD 1, sharing a common factor.

```python
import random
from statistics import NormalDist, fmean

Z = NormalDist()

def z_test(x, y):
    """Two-sample z-test with known SD 1; returns the two-sided p-value."""
    z = (fmean(x) - fmean(y)) / (1 / len(x) + 1 / len(y)) ** 0.5
    return 2 * (1 - Z.cdf(abs(z)))

def subject(rng, k, rho):
    """k outcomes of one subject, each N(0, 1), pairwise correlation rho (shared factor)."""
    f = rng.gauss(0, 1)
    return [rho ** 0.5 * f + (1 - rho) ** 0.5 * rng.gauss(0, 1) for _ in range(k)]

def best_of_k(rng, k, rho, n=20):
    """No true effect: measure k outcomes in two groups and report the smallest p-value."""
    a = [subject(rng, k, rho) for _ in range(n)]
    b = [subject(rng, k, rho) for _ in range(n)]
    return min(z_test([s[j] for s in a], [s[j] for s in b]) for j in range(k))

rng = random.Random(2)
for rho in (0.0, 0.5, 0.8):
    rates = [fmean(best_of_k(rng, k, rho) < 0.05 for _ in range(4_000)) for k in (2, 5)]
    print(f"rho {rho}: best of 2 -> {rates[0]:.3f}   best of 5 -> {rates[1]:.3f}")
```

```text
rho 0.0: best of 2 -> 0.091   best of 5 -> 0.223
rho 0.5: best of 2 -> 0.078   best of 5 -> 0.185
rho 0.8: best of 2 -> 0.074   best of 5 -> 0.127
```

**The garden** (NumPy and SciPy, vectorized over 20,000 null experiments): every path is computed on the same data, and a rule says which paths the analyst may pick from.

```python
import numpy as np
from scipy import stats

def t_p(x, y, mx, my):
    """Student two-sample t-test on the masked entries of each row; two-sided p-values."""
    nx, ny = mx.sum(1), my.sum(1)
    sx, sy = (x * mx).sum(1), (y * my).sum(1)
    ssx = ((x - (sx / nx)[:, None]) ** 2 * mx).sum(1)
    ssy = ((y - (sy / ny)[:, None]) ** 2 * my).sum(1)
    df = nx + ny - 2
    t = (sx / nx - sy / ny) / np.sqrt((ssx + ssy) / df * (1 / nx + 1 / ny))
    return 2 * stats.t.sf(np.abs(t), df)

def garden(m=20_000, n0=20, n1=30, rho=0.5, seed=3):
    """Null experiments analysed along Simmons-style forks; returns p-values per path."""
    rng = np.random.default_rng(seed)
    cov = [[1, rho], [rho, 1]]
    xa, xb = rng.multivariate_normal([0, 0], cov, (2, m, n1)).transpose(0, 3, 1, 2)  # group, outcome, m, n
    sex = rng.integers(0, 2, (2, m, n1))
    paths = {}
    for n in (n0, n1):                                       # B: stop at 20, or add 10 per group
        for dv, (x, y) in {"dv1": (xa[0], xb[0]), "dv2": (xa[1], xb[1]),
                           "mean": ((xa[0] + xa[1]) / 2, (xb[0] + xb[1]) / 2)}.items():   # A: outcome
            x, y = x[:, :n], y[:, :n]
            for sub in ("all", "sex0", "sex1"):              # C: whole sample or one subgroup
                mx = np.ones_like(x, bool) if sub == "all" else sex[0, :, :n] == int(sub[-1])
                my = np.ones_like(y, bool) if sub == "all" else sex[1, :, :n] == int(sub[-1])
                for out in ("keep", "trim"):                 # D: exclude values beyond 2 SD
                    if out == "trim":
                        mx = mx & (np.abs(x - x.mean(1, keepdims=True)) <= 2 * x.std(1, keepdims=True))
                        my = my & (np.abs(y - y.mean(1, keepdims=True)) <= 2 * y.std(1, keepdims=True))
                    paths[(n, dv, sub, out)] = t_p(x, y, mx, my)
    return paths

paths = garden()
def fpr(allowed):
    """False positive rate when any path allowed by the predicate may be reported."""
    ps = np.min([p for key, p in paths.items() if allowed(*key)], axis=0)
    return (ps < 0.05).mean()

rules = {
    "pre-specified (n 20, dv1, all, keep)": lambda n, dv, sub, out: (n, dv, sub, out) == (20, "dv1", "all", "keep"),
    "A: choose among 3 outcomes": lambda n, dv, sub, out: (n, sub, out) == (20, "all", "keep"),
    "B: add 10 per group if needed": lambda n, dv, sub, out: (dv, sub, out) == ("dv1", "all", "keep"),
    "C: whole sample or a subgroup": lambda n, dv, sub, out: (n, dv, out) == (20, "dv1", "keep"),
    "outlier rule always applied": lambda n, dv, sub, out: (n, dv, sub, out) == (20, "dv1", "all", "trim"),
    "D: with or without outlier rule": lambda n, dv, sub, out: (n, dv, sub) == (20, "dv1", "all"),
    "A + B": lambda n, dv, sub, out: (sub, out) == ("all", "keep"),
    "A + B + C": lambda n, dv, sub, out: out == "keep",
    "A + B + C + D (36 paths)": lambda n, dv, sub, out: True,
}
for name, rule in rules.items():
    print(f"{name:38} {fpr(rule):.3f}")
```

```text
pre-specified (n 20, dv1, all, keep)   0.051
A: choose among 3 outcomes             0.099
B: add 10 per group if needed          0.079
C: whole sample or a subgroup          0.119
outlier rule always applied            0.107
D: with or without outlier rule        0.115
A + B                                  0.148
A + B + C                              0.318
A + B + C + D (36 paths)               0.507
```

**p-curves**: significant p-values under a true effect, under the file drawer alone, and under peeking (test after every 2 added samples per group, from 10 to 50, stop at the first $p < 0.05$).

```python
def p_curve(d, hack, m=40_000, start=10, step=2, n_max=50, seed=4):
    """Significant p-values of two-group z-tests (SD 1). hack=True: test after every
    `step` added samples per group and stop at the first p < 0.05; else one test at n_max."""
    rng = np.random.default_rng(seed)
    x = rng.normal(d, 1, (m, n_max))
    y = rng.normal(0, 1, (m, n_max))
    looks = np.arange(start, n_max + 1, step) if hack else np.array([n_max])
    diff = (np.cumsum(x, 1) - np.cumsum(y, 1))[:, looks - 1] / looks
    p = 2 * stats.norm.sf(np.abs(diff / np.sqrt(2 / looks)))
    first = np.argmax(p < 0.05, axis=1)                       # first significant look
    p_rep = np.where((p < 0.05).any(1), p[np.arange(m), first], p[:, -1])
    sig = p_rep[p_rep < 0.05]
    return np.histogram(sig, bins=[0, .01, .02, .03, .04, .05])[0] / len(sig)

for label, d, hack in (("true effect d = 0.5, one test", 0.5, False),
                       ("no effect, one test (file drawer)", 0.0, False),
                       ("no effect, p-hacked by peeking", 0.0, True)):
    print(f"{label:34}", np.round(p_curve(d, hack), 2))
```

```text
true effect d = 0.5, one test      [0.67 0.14 0.08 0.06 0.05]
no effect, one test (file drawer)  [0.18 0.21 0.21 0.2  0.2 ]
no effect, p-hacked by peeking     [0.06 0.11 0.19 0.27 0.38]
```

## Worked example

> [!example] One gene, eight pipelines (invented scenario)
> An RNA-seq experiment compares 3 treated and 3 control cultures. The gene the grant is about has $p = 0.09$ in the planned analysis.
>
> 1. **The garden.** The analyst considers dropping control 3, which "looks odd" on the PCA (2 options); adding the sequencing lane as a covariate (2 options); and switching normalization method (2 options): $2^3 = 8$ paths.
> 2. **The walk.** Dropping control 3 gives $p = 0.06$; adding the lane covariate as well gives $p = 0.04$. That version is reported, with the sentence "one outlier sample was excluded".
> 3. **What the reported p-value hides.** The false positive rate of "best of 8 correlated paths" is somewhere between 0.05 and $1 - 0.95^8 = 0.34$; from the simulations above, plausibly 0.15 to 0.25. The reported 0.04 means "about 1 in 5 chance under the null", not "1 in 25".
> 4. **The honest alternatives.** Report all eight p-values (here 0.04 to 0.12, say) and state that the result is fragile; or fix the pipeline before unblinding the next experiment and test the gene there. With 3 replicates per group, the real problem was power from the start ([[Statistical Power]]).

## Common misconceptions

> [!warning] "P-hacking requires bad intentions"
> Each step can be sincerely justified after the fact. The garden of forking paths needs no fishing at all, only choices that depend on the data.[^gelman] Intent is irrelevant to the arithmetic.

> [!warning] "FDR correction already accounts for multiple testing"
> It accounts for the genes tested within one analysis. Choosing, among several pipelines, the one with the most significant genes is selection across analyses that no correction in the final step can see.

> [!warning] "My analysis variants are highly correlated, so trying them is harmless"
> Correlation reduces the inflation, it does not remove it: five outcomes correlated at 0.5 still give 0.185 instead of 0.05.

> [!warning] "Exploring the data is p-hacking"
> Exploration is how hypotheses are found. It becomes p-hacking when an explored result is reported with a p-value as if it had been the planned test. Label it exploratory, and confirm it on new data.

## Exercises

> [!question] Exercise 1 (L2)
> Which of these are p-hacking? (a) A team fixes in its protocol that samples with RIN < 7 are excluded, and excludes two. (b) After a non-significant result, a student re-runs the test with only male mice and reports that. (c) A paper reports the primary outcome (not significant) and, labelled as exploratory, a significant secondary one. (d) An analyst switches from DESeq2 to edgeR because the gene of interest becomes significant, and reports only the edgeR result.

> [!success]- Solution
> (a) No: the rule was fixed before seeing outcomes and is applied mechanically. (b) Yes: a subgroup chosen after a failed overall test, reported alone. (c) No, provided the exploratory status is clear and all outcomes are reported; the secondary result is a hypothesis, not a confirmation. (d) Yes: the tool was chosen by its p-value and the other result was hidden. The criterion is always the same: did the p-value drive the choice, and are the alternatives disclosed?

> [!question] Exercise 2 (L2)
> The garden of the simulation has 36 paths. Compute the union bound and the value for 36 independent paths at $\alpha = 0.05$, and explain why the simulated rate (0.507) lies between $\alpha$ and both of them.

> [!success]- Solution
> Union bound: $36 \times 0.05 = 1.8$, i.e. useless (capped at 1). Independent paths: $1 - 0.95^{36} = 0.84$. The paths share data: the three outcomes are correlated, the 20 first samples are reused at 30, a subgroup is part of the whole sample, the trimmed analysis keeps most points. Correlated tests tend to be significant together, so the union of their rejection events is smaller than for independent tests, but larger than for a single test. The effective number of independent paths here is about $\ln(1 - 0.507)/\ln(0.95) \approx 14$.

> [!question] Exercise 3 (L3, Python)
> Using `paths` and `rules` from the code above, compute the false positive rate of the pre-specified analysis and of the full 36-path garden at $\alpha = 0.05$ and at $\alpha = 0.005$. Does a stricter threshold solve p-hacking?

> [!success]- Solution
> ```python
> def fpr_at(allowed, alpha):
>     ps = np.min([p for key, p in paths.items() if allowed(*key)], axis=0)
>     return (ps < alpha).mean()
>
> everything_allowed = rules["A + B + C + D (36 paths)"]
> pre = rules["pre-specified (n 20, dv1, all, keep)"]
> for alpha in (0.05, 0.005):
>     print(alpha, round(fpr_at(pre, alpha), 4), round(fpr_at(everything_allowed, alpha), 4))
> ```
>
> ```text
> 0.05 0.051 0.5068
> 0.005 0.0048 0.1225
> ```
>
> The stricter threshold lowers the absolute rate (0.51 to 0.12), but the inflation factor grows from about 10 to about 25: the garden exploits the tail of the minimum, which is relatively heavier at small $\alpha$. A lower threshold raises the cost of p-hacking; it does not restore the meaning of the p-value. Fixing the path does.

> [!question] Exercise 4 (L3, Python)
> With `p_curve`, compare the p-curve of a real effect $d = 0.3$ (50 per group, one test) with that of the same effect studied with peeking. What does this say about what a p-curve can and cannot detect?

> [!success]- Solution
> ```python
> for label, d, hack in (("d = 0.3, one test", 0.3, False), ("d = 0.3, p-hacked", 0.3, True)):
>     print(f"{label:18}", np.round(p_curve(d, hack), 2))
> ```
>
> ```text
> d = 0.3, one test  [0.43 0.2  0.15 0.12 0.1 ]
> d = 0.3, p-hacked  [0.07 0.11 0.2  0.28 0.34]
> ```
>
> Honestly tested, the real effect gives a right-skewed curve. Studied with peeking, it gives a curve that rises toward 0.05, like pure noise that was p-hacked. The p-curve detects the stopping rule, not the truth of the effect: a left-skewed curve says "these p-values carry little evidence as reported", not "there is no effect".

> [!question] Exercise 5 (L3)
> A researcher runs a single, pre-planned test of whether a drug changes the expression of gene X. After seeing the data she notices the effect is stronger in late-passage cells and reports "the drug up-regulates X in late-passage cells ($p = 0.03$)", the only test she ran in that subgroup. Is this p-hacking? What would have happened with different data?

> [!success]- Solution
> She ran one test, but the choice of subgroup depended on the data: with different data she might have reported early-passage cells, or the whole sample, or a dose subgroup. The p-value should be referred to the distribution of the best of those potential analyses, not of one: this is the garden of forking paths.[^gelman] The honest report is: the pre-planned overall test, plus the subgroup result flagged as exploratory, to be confirmed in a new experiment designed for late-passage cells (with the interaction tested, not only the subgroup).

## Mastery checklist

- [ ] 1 Recognized: I can define p-hacking and researcher degrees of freedom, and name the common forks (outcome, sample size, subgroup, exclusions, covariates, tool, threshold).
- [ ] 2 Understood: I can explain why the best of several analyses has a false positive rate above $\alpha$, why correlation reduces but does not remove the inflation, and what the garden of forking paths adds.
- [ ] 3 Practiced: I can simulate a garden of analyses and p-curves, and compute the false positive rate of a reporting rule.
- [ ] 4 Applied: before analysing a real dataset in a Lab project, I commit the analysis plan (pipeline, filters, covariates, thresholds), and I report the deviations.
- [ ] 5 Explained: I can teach the bounds on the false positive rate, what p-curves can and cannot reveal, and why stricter thresholds or FDR control do not fix p-hacking.

## References

[^head]: [[Head 2015 - The Extent and Consequences of P-Hacking in Science]], *PLoS Biology* 13(3):e1002106: definition, p-curve logic and text-mining results.
[^simmons]: [[Simmons 2011 - False-Positive Psychology - Undisclosed Flexibility in Data Collection and Analysis Allows Presenting Anything as Significant]], *Psychological Science* 22(11):1359-1366.
[^gelman]: [[Gelman 2014 - The Statistical Crisis in Science]], *American Scientist* 102:460-465.
[^asa]: [[Wasserstein 2016 - The ASA Statement on p-Values]], principle 4 (proper inference requires full reporting and transparency).
[^ioannidis]: [[Ioannidis 2005 - Why Most Published Research Findings Are False]], *PLoS Medicine* 2(8):e124, corollary on flexibility in designs, definitions, outcomes and analyses.
