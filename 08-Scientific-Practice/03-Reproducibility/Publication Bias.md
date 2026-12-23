---
aliases:
  - File-Drawer Effect
  - File Drawer Problem
  - Biais de publication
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
  - "[[Statistical Power]]"
  - "[[Effect Size]]"
  - "[[Sampling Distribution]]"
  - "[[Reproducibility Crisis]]"
related:
  - "[[P-Hacking]]"
  - "[[Questionable Research Practice]]"
  - "[[Meta-Analysis]]"
  - "[[Systematic Review]]"
  - "[[Open Science]]"
  - "[[Preregistration]]"
  - "[[Replicability]]"
  - "[[Selection Bias]]"
  - "[[Genome-Wide Association Study]]"
  - "[[Scientific Literature]]"
projects: []
sources:
  - "[[Rosenthal 1979 - The File Drawer Problem and Tolerance for Null Results]]"
  - "[[Egger 1997 - Bias in Meta-Analysis Detected by a Simple, Graphical Test]]"
  - "[[Button 2013 - Power Failure - Why Small Sample Size Undermines the Reliability of Neuroscience]]"
  - "[[Open Science Collaboration 2015 - Estimating the Reproducibility of Psychological Science]]"
  - "[[Ioannidis 2005 - Why Most Published Research Findings Are False]]"
  - "[[Reproducibility and Replicability in Science (National Academies)]]"
---

# Publication Bias

> [!abstract]
> When significant results are published and non-significant ones stay in the file drawer, the literature becomes a filtered sample of the studies actually done: it contains too many false positives, its effect sizes are too large, and even a careful meta-analysis of it inherits the distortion.

## Definition

**Publication bias** is the distortion of the published literature that arises when whether, where or how fast a study is published depends on its results, typically on their statistical significance and direction. Rosenthal named its classic form the **file drawer problem**: studies that were conducted but never reported, so that no one can tell how many there were; in the extreme view, the journals hold the false positives while the file drawers hold the non-significant results.[^rosenthal] It is one of the sources of non-replicability reviewed by the National Academies.[^nasem]

## Why it matters

- **Every synthesis inherits it.** A [[Meta-Analysis]] or a [[Systematic Review]] combines what was published; if publication was selected on significance, the combined estimate is biased however carefully it is computed (simulation below: 0.35 instead of 0.20).
- **Effect sizes and sample-size planning.** Published effects, odds ratios and fold changes are, on average, too large ([[Effect Size#Significance filters inflate effect sizes]]). A replication or a follow-up powered on a published estimate is underpowered ([[Replicability#Advanced (L3)]]).
- **Model of the crisis.** Selective reporting is part of the bias term in Ioannidis's model ([[Reproducibility Crisis]]);[^ioannidis] large replications found effects about half the size of the originals.[^osc]
- **Bioinformatics.** Candidate genes, published signatures, and the variants and pathways you use as priors in an analysis all come from a filtered literature. Negative screens, failed validations and methods that did not beat the baseline are rarely published, so your prior knowledge is biased toward positive findings.

## Core (L2)

### The filter

Picture every study of a question as a point: its estimate and its precision. Publication applies a filter, mostly on $p < 0.05$ in the expected direction. Everything downstream (citations, reviews, textbooks, priors) sees only what passed.

```mermaid
flowchart LR
    S["studies done<br/>(estimates scatter around the truth)"] --> T{"p < 0.05,<br/>expected direction?"}
    T -- yes --> P["published"]
    T -- no --> D["file drawer<br/>(some published late or never)"]
    P --> M["reviews, meta-analyses,<br/>priors, power calculations"]
```

The filter has four consequences:

1. **False positives are over-represented**: a null effect tested many times produces significant results at rate $\alpha$, and those are the ones published ([[Reproducibility Crisis]]).
2. **True effects are exaggerated**: among studies of a real effect, those that reach significance are those where noise added to the effect. Low power makes this worse: this is the **winner's curse**.[^button]
3. **Small studies show the largest effects**: a small study can only be significant with a large estimate, so the filter creates a correlation between study size and effect size.
4. **The literature looks consistent**: dozens of significant studies of the same effect look like strong replication, although they are the visible tail of a larger set.

### How large is the inflation?

For a true standardized effect $d = 0.2$ and a two-group test at $\alpha = 0.05$, the mean published estimate (significant positive results only) divided by the truth is (computed below):

| Samples per group | Power | Mean published estimate / true effect |
|---:|---:|---:|
| 20 | 0.09 | 3.84 |
| 50 | 0.17 | 2.49 |
| 100 | 0.29 | 1.83 |
| 200 | 0.52 | 1.39 |
| 400 | 0.81 | 1.12 |

The exaggeration is a function of power alone: at power 0.2, roughly the median of a neuroscience survey,[^button] the published effect is more than twice the true one. Well-powered studies are almost immune; that is why a large replication gives a smaller, more realistic estimate ([[Statistical Power#Low power exaggerates what is found]]).

### Seeing it: the funnel plot

Plot each study's estimate against its standard error. Without bias, the points form a symmetric funnel around the true effect: wide at the bottom (small studies), narrow at the top. With a significance filter, the bottom-left of the funnel is missing, because small studies with small or negative estimates stayed in the drawer.

![[publication-bias-funnel-plot.svg]]

In this simulated literature (2,000 studies of a true $d = 0.2$, every significant result published, others with probability 0.1), the published studies pile up to the right of the $p = 0.05$ boundary, and the pooled published estimate is 0.35. Egger's test turns the asymmetry into a number: regress each study's $z = \hat d / s$ on its precision $1/s$; without bias the line passes through the origin, and a positive intercept signals that small studies report larger effects.[^egger] Applied to published meta-analyses, it suggested bias in 38 % of the journal meta-analyses examined and 13 % of Cochrane reviews.[^egger]

> [!warning] Asymmetry is not proof
> Small studies can differ for real reasons (other populations, less careful designs, higher doses), and Egger's test has little power with few studies.[^egger] A funnel plot raises the question; it does not settle it.

## Advanced (L3)

### Fail-safe N, and why it reassures too easily

Rosenthal proposed to ask how many unpublished studies averaging a null result would be needed to bring the combined result back above $p = 0.05$: the **fail-safe number**.[^rosenthal] With $k$ published studies and standard normal deviates $Z_i$, the combined (Stouffer) statistic $\sum Z_i/\sqrt{k + N}$ falls to $z_{0.95} = 1.645$ when

$$N_{fs} = \frac{\left(\sum_{i=1}^{k} Z_i\right)^2}{1.645^2} - k.$$

> [!tip] In plain words
> Add up the published $Z$ values, square the sum, divide by $1.645^2$, and take away the studies already counted. With 10 studies at $Z = 2$ each, about 138 hidden null studies would bring the result back to the threshold.

A large $N_{fs}$ is read as "the result is robust". But the filter itself generates large drawers. In Exercise 4, 1,000 studies of a null effect leave 22 significant ones; their fail-safe N is 945, which sounds implausibly large, yet the drawer holds 978 studies. The assumption that filed studies average $Z = 0$ is also wrong: a filter that keeps the high $Z$ leaves a drawer with a mean below zero ($-0.105$ here), so fewer filed studies suffice to cancel the published ones. This is why modern meta-analysis relies on funnel-plot methods and, better, on finding the unpublished studies (registries, [[Preregistration]]).

### File drawer versus p-hacking

Publication bias selects among whole studies; [[P-Hacking]] selects among analyses within a study. Both push the literature toward $p < 0.05$, but they leave different traces. Under a null effect, a published, honestly analysed study has a p-value uniform on $(0, 0.05)$; a p-hacked one tends to land just below 0.05, because the analyst stops as soon as the threshold is crossed. The distribution of published significant p-values (the p-curve) is therefore a diagnostic of p-hacking more than of the file drawer.

### Corrections

- **Selection models** write the published density as the study density times a publication probability that depends on $p$, and estimate both; they need many studies and a guess at the form of the selection.
- **The regression slope** in Egger's model estimates the effect of an infinitely precise study ($s \to 0$): 0.224 in the simulation, close to the true 0.2, against 0.354 for the naive pooled estimate.
- **Prevention beats correction**: registered reports and trial registries make the denominator visible ([[Open Science]], [[Preregistration]]).

## Mathematical representation

Let study $i$ estimate the true effect $\theta$ with $\hat\theta_i \sim \mathcal N(\theta, s_i^2)$, and let $w(z)$ be the probability of publishing a study with $z_i = \hat\theta_i / s_i$. With a strict filter, $w(z) = 1$ if $z > c_\alpha$ ($c_{0.05} = 1.96$) and $0$ otherwise. The published estimate then follows a normal distribution truncated below at $c_\alpha s_i$, with mean

$$E[\hat\theta_i \mid \text{published}] = \theta + s_i\,\frac{\phi(c)}{1 - \Phi(c)}, \qquad c = c_\alpha - \frac{\theta}{s_i},$$

where $\phi$ and $\Phi$ are the standard normal density and distribution function, and $1 - \Phi(c)$ is the power. The bias term grows with $s_i$: small studies are the most inflated. The fixed-effect pooled estimate $\hat\theta = \sum w_i \hat\theta_i / \sum w_i$ with $w_i = 1/s_i^2$ averages these inflated values.

> [!tip] In plain words
> If only significant results are published, the visible ones are the lucky high draws, so their average is above the truth. When there is no effect at all ($\theta = 0$), the published average is still about 2.3 standard errors.

**Egger's regression**:[^egger] $z_i = \beta_0 + \beta_1 (1/s_i) + \varepsilon_i$. Without selection $E[z_i] = \theta/s_i$, so $\beta_0 = 0$ and $\beta_1 = \theta$; $\beta_0 > 0$ means that $z$ is too large for imprecise studies.

## Computational representation

A simulated literature: 2,000 two-group studies of a true effect $d = 0.2$, with 10 to 100 samples per group (invented design), published if significant and positive, otherwise with probability 0.1. Standard library only.

```python
import random
from statistics import NormalDist, fmean, linear_regression

Z = NormalDist()

def run_studies(d=0.2, k=2000, seed=11):
    """k two-group studies of a true standardized effect d, 10 to 100 samples per group (invented)."""
    rng = random.Random(seed)
    studies = []
    for _ in range(k):
        se = (2 / rng.randint(10, 100)) ** 0.5
        studies.append((rng.gauss(d, se), se))
    return studies

def publish(studies, q=0.1, seed=12):
    """Keep every significant positive result and a fraction q of the others."""
    rng = random.Random(seed)
    return [(e, s) for e, s in studies if e / s > Z.inv_cdf(0.975) or rng.random() < q]

def pooled(studies):
    """Fixed-effect (inverse-variance) meta-analytic estimate and its standard error."""
    w = [1 / s ** 2 for _, s in studies]
    return sum(wi * e for wi, (e, _) in zip(w, studies)) / sum(w), sum(w) ** -0.5

def egger(studies):
    """Egger: regress z = est/se on precision 1/se; an intercept far from 0 means asymmetry."""
    slope, intercept = linear_regression([1 / s for _, s in studies], [e / s for e, s in studies])
    return round(intercept, 2), round(slope, 3)

everything = run_studies()
literature = publish(everything)
print("studies run:", len(everything), " published:", len(literature))
for name, group in (("all", everything), ("published", literature)):
    est, se = pooled(group)
    small = fmean(e for e, s in group if s > (2 / 30) ** 0.5)     # fewer than 30 per group
    large = fmean(e for e, s in group if s <= (2 / 70) ** 0.5)    # 70 or more per group
    print(f"{name:9} pooled {est:.3f} (SE {se:.3f})  mean small {small:.3f}  mean large {large:.3f}  Egger {egger(group)}")
```

```text
studies run: 2000  published: 501
all       pooled 0.201 (SE 0.004)  mean small 0.208  mean large 0.204  Egger (0.01, 0.2)
published pooled 0.354 (SE 0.008)  mean small 0.474  mean large 0.342  Egger (0.74, 0.224)
```

Three quarters of the studies vanish. The published small studies report 0.47, more than twice the truth; the pooled estimate is 0.35 with a tiny standard error, precise and wrong. Egger's intercept moves from 0.01 to 0.74.

The exaggeration table of the Core section comes from the truncated-normal mean:

```python
def exaggeration(d, n, alpha=0.05):
    """Power and E[estimate | significant positive] / d for a two-group z-test, n per group."""
    se = (2 / n) ** 0.5
    c = Z.inv_cdf(1 - alpha / 2) - d / se
    power = 1 - Z.cdf(c)
    mean_sig = d + se * Z.pdf(c) / power            # mean of a normal truncated below
    return round(power, 3), round(mean_sig / d, 2)

for n in (20, 50, 100, 200, 400):
    print(n, exaggeration(0.2, n))
```

```text
20 (0.092, 3.84)
50 (0.169, 2.49)
100 (0.293, 1.83)
200 (0.516, 1.39)
400 (0.807, 1.12)
```

## Worked example

> [!example] Five published studies of one gene (invented numbers)
> Five papers report that knocking down a gene reduces cell growth, with standardized effects 0.9, 0.8, 0.7, 0.5 and 0.35, and 10, 12, 16, 40 and 90 samples per group.
>
> 1. **Standard errors** $s = \sqrt{2/n}$: 0.45, 0.41, 0.35, 0.22, 0.15. The $z$ values are 2.0, 2.0, 2.0, 2.2 and 2.3: every study is close to the threshold, a first warning.
> 2. **Pattern**: the smaller the study, the larger the effect. Under no bias, effect and precision would be unrelated.
> 3. **Pooled (fixed effect)**: weights $1/s^2 = n/2$ are 5, 6, 8, 20 and 45; $\hat\theta = (4.5 + 4.8 + 5.6 + 10 + 15.75)/84 = 0.48$.
> 4. **Reading**: the largest study (0.35) is probably the least inflated, and even it was selected for significance. A reasonable prior for planning a new experiment is an effect at most around 0.35, and possibly much smaller; powering it on 0.48 or 0.9 would leave it underpowered.

## Common misconceptions

> [!warning] "Publication bias is fixed by combining studies in a meta-analysis"
> A meta-analysis of a filtered literature is a precise estimate of the wrong quantity. Its standard error shrinks with the number of studies; its bias does not.

> [!warning] "Many significant studies means the effect is well established"
> If only significant studies were published, their number tells you how many studies were run, not how many found the effect. The funnel plot and the size of the studies matter more than the count.

> [!warning] "Only fraud or bad intentions create publication bias"
> Authors who do not write up a null result, reviewers who find it uninteresting and journals that prefer novelty are enough. Each decision is reasonable on its own; the sum distorts the record.

> [!warning] "A large fail-safe N proves robustness"
> The filter itself can produce a drawer of the required size, and the drawer's studies do not average $Z = 0$ (Exercise 4).

## Exercises

> [!question] Exercise 1 (L2)
> Explain, without computation, how a meta-analysis of published studies can find a significant effect when the true effect is zero.

> [!success]- Solution
> With a null effect, about 2.5 % of studies are significant in the expected direction. If those are published and the others are not, every published estimate is positive and each is individually significant. Pooling them gives a positive estimate with a small standard error: the meta-analysis faithfully summarizes a selected sample. Nothing in the published studies reveals the hundreds of filed ones; only registries, funnel-plot asymmetry or a large unselected replication can.

> [!question] Exercise 2 (L2)
> Five published studies report $Z = 2.1, 2.5, 1.98, 3.0, 2.2$. Compute Rosenthal's fail-safe N for $\alpha = 0.05$ (one-sided, $z = 1.645$).

> [!success]- Solution
> $\sum Z = 11.78$; $(11.78)^2 = 138.8$; $138.8/2.706 = 51.3$; $N_{fs} = 51.3 - 5 = 46$. About 46 filed studies averaging $Z = 0$ would cancel the combined result. If each of 5 published studies came from a lab that ran 10 similar studies and filed the rest, the drawer would already hold 45.

> [!question] Exercise 3 (L3, Python)
> Using `exaggeration` from the code above, find the smallest number of samples per group (step 10) for which the mean published estimate of a true $d = 0.2$ is inflated by less than 10 %, and give its power.

> [!success]- Solution
> ```python
> n = 10
> while exaggeration(0.2, n)[1] >= 1.10:
>     n += 10
> print(n, exaggeration(0.2, n))
> ```
>
> ```text
> 450 (0.851, 1.09)
> ```
>
> About 450 per group, a power of 0.85. Inflation becomes small only once power is high: the winner's curse is a low-power phenomenon.[^button]

> [!question] Exercise 4 (L3, Python)
> Simulate 1,000 studies of a null effect with `run_studies(d=0.0, k=1000, seed=21)`, publish only the significant positive ones, and compare the fail-safe N with the true size of the drawer. Compute Stouffer's combined $z$ for the published studies and for all studies, and the mean $z$ in the drawer. What do you conclude about the fail-safe N?

> [!success]- Solution
> ```python
> null = run_studies(d=0.0, k=1000, seed=21)
> z_pub = [e / s for e, s in null if e / s > Z.inv_cdf(0.975)]
> z_drawer = [e / s for e, s in null if e / s <= Z.inv_cdf(0.975)]
> k = len(z_pub)
> fail_safe = sum(z_pub) ** 2 / Z.inv_cdf(0.95) ** 2 - k           # Rosenthal (1979)
> print("published", k, " in the drawer", len(z_drawer), " fail-safe N", round(fail_safe))
> print("Stouffer z, published only:", round(sum(z_pub) / k ** 0.5, 2))
> print("Stouffer z, all studies   :", round((sum(z_pub) + sum(z_drawer)) / len(null) ** 0.5, 2))
> print("mean z in the drawer      :", round(fmean(z_drawer), 3))
> ```
>
> ```text
> published 22  in the drawer 978  fail-safe N 945
> Stouffer z, published only: 10.91
> Stouffer z, all studies   : -1.61
> mean z in the drawer      : -0.105
> ```
>
> The published literature gives an overwhelming combined $z$ of 10.9 for an effect that does not exist. The fail-safe N (945) would be reported as "robust to 945 unpublished studies", yet the drawer holds 978, and because the filter removed the high values its mean $z$ is negative: the full set is not significant at all. The fail-safe N answers the wrong question; the right one is how many studies were run.

## Mastery checklist

- [ ] 1 Recognized: I can define publication bias and the file drawer problem.
- [ ] 2 Understood: I can explain the four consequences of a significance filter (false positives, inflated effects, small-study effects, false consistency) and read a funnel plot.
- [ ] 3 Practiced: I can simulate a filtered literature, compute the pooled estimate, Egger's intercept, the fail-safe N and the exaggeration ratio as a function of power.
- [ ] 4 Applied: before using a published effect size to plan an experiment or as a prior, I check study sizes, funnel asymmetry and whether larger studies report smaller effects.
- [ ] 5 Explained: I can explain why meta-analysis does not cure publication bias, the limits of funnel-plot tests and of the fail-safe N, and how it differs from p-hacking.

## References

[^rosenthal]: [[Rosenthal 1979 - The File Drawer Problem and Tolerance for Null Results]], *Psychological Bulletin* 86(3):638-641.
[^egger]: [[Egger 1997 - Bias in Meta-Analysis Detected by a Simple, Graphical Test]], *BMJ* 315(7109):629-634.
[^button]: [[Button 2013 - Power Failure - Why Small Sample Size Undermines the Reliability of Neuroscience]], *Nature Reviews Neuroscience* 14:365-376 (winner's curse; median power).
[^osc]: [[Open Science Collaboration 2015 - Estimating the Reproducibility of Psychological Science]], *Science* 349(6251):aac4716.
[^ioannidis]: [[Ioannidis 2005 - Why Most Published Research Findings Are False]], *PLoS Medicine* 2(8):e124.
[^nasem]: [[Reproducibility and Replicability in Science (National Academies)]], sources of non-replicability.
