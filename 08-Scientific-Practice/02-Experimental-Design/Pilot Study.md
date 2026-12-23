---
aliases:
  - Feasibility Study
  - Pilot Experiment
  - Preliminary Study
  - Étude pilote
tags:
  - type/concept
  - domain/scientific-practice
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Statistical Power]]"
  - "[[Variance]]"
  - "[[Confidence Interval]]"
  - "[[Chi-Square Distribution]]"
  - "[[Experimental Unit]]"
related:
  - "[[Effect Size]]"
  - "[[Sequencing Experiment Design]]"
  - "[[Randomized Block Design]]"
  - "[[Paired Design]]"
  - "[[Randomization]]"
  - "[[Blinding]]"
  - "[[Biological Replicate]]"
  - "[[Read Quality Control]]"
  - "[[Monte Carlo Method]]"
  - "[[Preregistration]]"
projects: []
sources:
  - "[[Leon 2011 - The Role and Interpretation of Pilot Studies in Clinical Research]]"
  - "[[Browne 1995 - On the Use of a Pilot Sample for Sample Size Determination]]"
  - "[[Introduction to Probability (Blitzstein)]]"
---

# Pilot Study

> [!abstract]
> A small run of the whole protocol before the real experiment: it shows whether the procedure works and how variable the measurements are, so that the main study can be planned, but it is too small to say whether the treatment works.

## Definition

A **pilot study** is a small preliminary study that runs the procedures of a planned larger study to check that they are feasible (recruitment or sample collection, randomization, retention, measurement procedures) and to inform the design of the main study. It is not designed to test the main hypothesis, and its sample size is set by what feasibility requires, not by a power calculation. "Pilot", "feasibility" and "proof-of-concept" study are used almost interchangeably.[^leon] One quantity it can usefully estimate is the variance of the outcome, the ingredient of the main study's sample size, provided its uncertainty is taken into account.[^browne]

## Why it matters

- **Sequencing is expensive to get wrong.** A pilot run on a few samples checks RNA quality, library yield, demultiplexing, mapping rate and duplication before dozens of libraries are committed ([[Read Quality Control]], [[Sequencing Experiment Design]]).
- **The pipeline is part of the protocol.** Running the pilot data end to end through the analysis code finds the format problems, missing metadata and wrong sample sheets while they are still cheap to fix.
- **Replicate numbers need a variance.** The number of [[Biological Replicate|biological replicates]] comes from a power calculation that needs $\sigma$ ([[Statistical Power]]); a pilot is often the only source of a value measured with the lab's own protocol.
- **Design choices need data.** Whether to block on day or operator ([[Randomized Block Design]]), or whether pairing is worth it ([[Paired Design]]), depends on how large those sources of variance are: a pilot can measure them.

## Core (L2)

### Two jobs, and one it cannot do

| Job | Questions | Output |
|---|---|---|
| Feasibility | Does the protocol run? How many samples fail QC? How long per sample? Do [[Randomization]] and [[Blinding]] work in practice? Does the pipeline run? | go, modify or stop; a failure rate to plan overage |
| Estimation | How variable is the outcome? How large are day or operator effects? | a planning value of $\sigma$, with its uncertainty |
| ~~Efficacy~~ | Does the treatment work? | nothing reliable: too few units |

```mermaid
flowchart LR
    P["Pilot: run the full protocol<br/>on a few units"] --> F{"Feasibility<br/>criteria met?"}
    F -->|no| M["Modify protocol"] --> P
    F -->|"no, unfixable"| X["Stop"]
    F -->|yes| E["Estimate sigma<br/>and failure rate"]
    E --> D["Plan main study:<br/>smallest effect of interest,<br/>upper limit of sigma,<br/>overage for failures"]
    D --> R["Main study,<br/>analysed without pilot data<br/>if the protocol changed"]
```

### Why not the pilot's effect size

A pilot cannot give a meaningful effect size to plan the main study: with so few units, the estimate is far too imprecise.[^leon] There is also a selection effect: pilots that look promising are the ones that proceed, and they look promising partly by chance, so their effect estimates are biased upward and the main study they plan is underpowered (Exercise 5). Plan the main study on the smallest effect that would matter biologically ([[Effect Size]]), not on the effect the pilot happened to show.

### The pilot's variance is uncertain too

For normal data, $(n - 1)S^2/\sigma^2$ follows a chi-square distribution with $n - 1$ degrees of freedom ([[Chi-Square Distribution]]).[^blitz] With a pilot of 10, the relative SD of $S^2$ is $\sqrt{2/9} = 47\,\%$ ([[Variance#Estimating a variance from a few replicates]]), and the distribution is skewed: the pilot SD falls below the true $\sigma$ in 56 % of pilots (simulation below). Planning with the pilot SD as if it were exact therefore often gives less power than intended; Browne recommended planning with an upper one-sided confidence limit of the SD, at the 80 % level.[^browne]

## Advanced (L3)

### How big should the pilot be?

Since the planned $n$ is proportional to $\sigma^2$, replacing $s$ by its upper limit multiplies the main study's size by $(n_p - 1)/\chi^2_{1-\gamma;\,n_p-1}$, a factor that depends only on the pilot size $n_p$ and the confidence level $\gamma$. It is 1.67 for a pilot of 10 and 1.39 for a pilot of 20 at the 80 % level (Exercise 4). A larger pilot costs units now and saves units later: the best pilot size is a trade-off between the two, which can be computed for a given cost per unit and expected $\sigma$.

### Pilots in omics

An RNA-seq pilot estimates one variance per gene, thousands of them, each from few replicates. The planning quantity is then a distribution of variances (or of negative binomial dispersions) across genes, estimated by sharing information between genes ([[Variance#Estimating a variance from a few replicates]], [[Sequencing Experiment Design]]). The same pilot also gives the library failure rate and the depth actually achieved per sample, which together decide how many libraries to prepare and how many to multiplex per lane.

### Pilot data and the main analysis

A pilot that changed the protocol produced data under a different protocol: pooling it with the main study mixes two experiments. Even with an unchanged protocol, data that were inspected to make design decisions should not be reused silently in the confirmatory analysis; whether they will be included is a decision to fix in advance ([[Preregistration]]).

## Mathematical representation

Let $x_1, \dots, x_{n_p}$ be the pilot measurements, assumed i.i.d. $\mathcal N(\mu, \sigma^2)$, with sample variance $s^2$. Then

$$\frac{(n_p - 1)s^2}{\sigma^2} \sim \chi^2_{n_p - 1}.$$

> [!tip] In plain words
> By chance, the pilot's variance $s^2$ falls above or below the true one. Rescaled this way, it follows a known curve, the chi-square, whose shape depends only on the number of measurements. That tells how far off $s^2$ may be.

Writing $\chi^2_{q;\,\nu}$ for the $q$ quantile of $\chi^2_\nu$, a two-sided $1 - \alpha$ confidence interval for $\sigma$ is

$$\left[\, s\sqrt{\frac{n_p - 1}{\chi^2_{1-\alpha/2;\,n_p-1}}},\ \ s\sqrt{\frac{n_p - 1}{\chi^2_{\alpha/2;\,n_p-1}}} \,\right],$$

and the upper one-sided limit at level $\gamma$ is $s_\gamma = s\sqrt{(n_p - 1)/\chi^2_{1-\gamma;\,n_p-1}}$. The main study, comparing two groups for a difference $\delta$ at level $\alpha$ with power $1 - \beta$, is planned with ([[Statistical Power]])

$$n = \left\lceil \frac{2(z_{1-\alpha/2} + z_{1-\beta})^2\, \hat\sigma^2}{\delta^2} \right\rceil, \qquad n_\text{collect} = \left\lceil \frac{n}{1 - f} \right\rceil,$$

with $\hat\sigma$ the planning SD ($s$ or $s_\gamma$) and $f$ the failure rate observed in the pilot. The actual power of the plan is computed with the true $\sigma$, which the simulation knows and the lab does not.

> [!tip] In plain words
> The interval stretches farther above $s$ than below it. With 5 pilot measurements and $s = 10$, the 95 % interval runs from about 6.0 to 28.7: a small pilot pins down the spread poorly.
>
> Compute the number of units per group from the noise and the difference to detect, and round up (the half brackets). Then add a reserve for failures: if 18 are needed and 10 % fail, collect 20.

## Computational representation

The pilot summary and a first plan, with the standard library:

```python
import math
import statistics as st

# Pilot: 12 control samples collected, 2 failed RNA quality control; log2 expression of the target gene (invented)
collected = 12
values = [7.9, 8.6, 7.2, 8.1, 8.9, 7.6, 8.3, 7.4, 8.8, 7.7]
n_pilot = len(values)
s = st.stdev(values)
failure_rate = 1 - n_pilot / collected
print(f"pilot n = {n_pilot}, mean = {st.mean(values):.3f}, SD = {s:.3f}, QC failure rate = {failure_rate:.3f}")

def n_per_group(sd, delta, alpha=0.05, power=0.80):
    """Normal-approximation sample size per group for a two-group comparison."""
    z = st.NormalDist().inv_cdf
    return math.ceil(2 * (z(1 - alpha / 2) + z(power)) ** 2 * sd ** 2 / delta ** 2)

n_naive = n_per_group(s, delta=1.0)
print(f"planned with the pilot SD: {n_naive} per group; to collect with {failure_rate:.0%} failures: "
      f"{math.ceil(n_naive / (1 - failure_rate))}")
```

```text
pilot n = 10, mean = 8.050, SD = 0.591, QC failure rate = 0.167
planned with the pilot SD: 6 per group; to collect with 17% failures: 8
```

The uncertainty of $\sigma$ (chi-square quantiles from SciPy):

```python
from scipy import stats

df = n_pilot - 1
lo, hi = (math.sqrt(df * s**2 / stats.chi2.ppf(q, df)) for q in (0.975, 0.025))
print(f"95% CI for sigma: [{lo:.3f}, {hi:.3f}]")
for level in (0.80, 0.95):
    ucl = s * math.sqrt(df / stats.chi2.ppf(1 - level, df))     # upper one-sided confidence limit
    n_ucl = n_per_group(ucl, delta=1.0)
    print(f"{level:.0%} upper limit of sigma = {ucl:.3f} -> {n_ucl} per group, collect {math.ceil(n_ucl / (1 - failure_rate))}")
```

```text
95% CI for sigma: [0.407, 1.079]
80% upper limit of sigma = 0.765 -> 10 per group, collect 12
95% upper limit of sigma = 0.973 -> 15 per group, collect 18
```

What happens over many labs: true $\sigma = 0.8$, target $\delta = 1$ (a doubling on the log2 scale, as in [[Statistical Power]]), 20,000 pilots of 10. Each lab plans with the normal formula and runs a t-test; the actual power uses the true $\sigma$.

```python
import numpy as np

def actual_power(n, sigma, delta, alpha=0.05):
    """Power of the two-sided pooled t-test with n per group (noncentral t; the lower
    rejection tail, below 1e-5 for these positive effects, is ignored)."""
    n = np.asarray(n)
    df_t = 2 * n - 2
    ncp = delta / (sigma * np.sqrt(2 / n))
    t_crit = stats.t.ppf(1 - alpha / 2, df_t)
    return stats.nct.sf(t_crit, df_t, ncp)

SIGMA, DELTA, N_PILOT, N_SIM = 0.8, 1.0, 10, 20_000
z_sum = stats.norm.ppf(0.975) + stats.norm.ppf(0.80)
rng = np.random.default_rng(3)
s_pilot = SIGMA * np.sqrt(rng.chisquare(N_PILOT - 1, size=N_SIM) / (N_PILOT - 1))   # SD of each simulated pilot
print(f"true sigma needs {int(np.ceil(2 * z_sum**2 * SIGMA**2 / DELTA**2))} per group (normal approximation); "
      f"P(pilot SD < sigma) = {(s_pilot < SIGMA).mean():.3f}")
print("planning SD        median n   median power   P(power < 0.8)   P(power < 0.5)")
for label, factor in (("pilot SD", 1.0),
                      ("80% upper limit", math.sqrt((N_PILOT - 1) / stats.chi2.ppf(0.20, N_PILOT - 1))),
                      ("95% upper limit", math.sqrt((N_PILOT - 1) / stats.chi2.ppf(0.05, N_PILOT - 1)))):
    n_plan = np.maximum(2, np.ceil(2 * z_sum**2 * (factor * s_pilot)**2 / DELTA**2)).astype(int)
    pw = actual_power(n_plan, SIGMA, DELTA)
    print(f"{label:17s}  {np.median(n_plan):8.0f}   {np.median(pw):12.3f}   {(pw < 0.8).mean():14.3f}   {(pw < 0.5).mean():14.3f}")
```

```text
true sigma needs 11 per group (normal approximation); P(pilot SD < sigma) = 0.562
planning SD        median n   median power   P(power < 0.8)   P(power < 0.5)
pilot SD                 10          0.753            0.636            0.198
80% upper limit          16          0.928            0.248            0.042
95% upper limit          26          0.993            0.065            0.007
```

Planning with the raw pilot SD misses the 80 % target in 64 % of labs and gives a coin flip or worse in one lab out of five. The 80 % upper limit reaches the target in about three labs out of four, close to Browne's aim of 80 % (the gap comes from planning with the normal formula and testing with a t-test), at the price of larger studies: a median of 16 per group instead of the 11 to 12 that the true $\sigma$ requires. The 95 % limit almost guarantees power, and overshoots more.

## Worked example

> [!example] Planning an expression study from a pilot (invented data)
> A lab wants to detect a doubling of a target gene's expression ($\delta = 1$ log2 unit) between two genotypes with 80 % power at $\alpha = 0.05$.
>
> 1. **Feasibility.** 12 control samples were collected; 2 failed RNA quality control: failure rate $2/12 = 17\,\%$. The protocol works, with losses to plan for.
> 2. **Variance.** The 10 usable values have $s = 0.591$ on 9 df. The 95 % confidence interval for $\sigma$ is $[0.41, 1.08]$: the true SD could be almost twice the pilot value.
> 3. **Naive plan.** With $s = 0.591$: 6 per group, 8 to collect.
> 4. **Robust plan.** With the 80 % upper limit $s_{0.8} = 0.591\sqrt{9/5.38} = 0.765$: 10 per group, 12 to collect per genotype.
> 5. **What not to use.** The pilot contains no mutant samples, and even if it did, the observed difference would not be a usable planning value: the target $\delta = 1$ is the smallest change the lab cares about.

## Common misconceptions

> [!warning] "The pilot was significant, so the effect is real" (or "not significant, so drop the idea")
> A pilot is not designed to test the hypothesis, and its sample size is not chosen for power.[^leon] Its p-value says little either way.

> [!warning] "Power the main study with the effect size seen in the pilot"
> Pilot effect sizes are too imprecise to plan with,[^leon] and pilots that proceed tend to be those that overestimated the effect: in Exercise 5 the selected pilots overestimate a true $d = 0.3$ by a factor of almost 3, and the studies they plan have a median power of 0.20.

> [!warning] "The pilot SD is the SD"
> It is an estimate on few degrees of freedom, below the truth more often than not. Planning with it as if exact underpowers most studies; plan with an upper confidence limit.[^browne]

## Exercises

> [!question] Exercise 1 (L2)
> Before a 48-sample RNA-seq study of liver tissue, a lab runs a pilot on 6 samples. List five feasibility criteria it should check, each with a go or no-go threshold it could set in advance.

> [!success]- Solution
> For example: RNA integrity above the kit's threshold in at least 5 of 6 samples (failure rate); library yield sufficient for the planned pooling; demultiplexing assigns nearly all reads to the expected barcodes; mapping rate and duplication within the range expected for the species and protocol ([[Read Quality Control]]); the analysis pipeline runs from FASTQ to count matrix with the real sample sheet; the time per sample allows a full block of samples per day ([[Randomized Block Design]]). Thresholds are set before the pilot, otherwise any result can be declared acceptable.

> [!question] Exercise 2 (L2)
> A pilot of 10 gives $s = 0.9$. With $\chi^2_{0.025;9} = 2.700$, $\chi^2_{0.975;9} = 19.023$ and $\chi^2_{0.20;9} = 5.380$, compute the 95 % confidence interval for $\sigma$ and the 80 % upper limit. By what factor does the planned sample size grow if the upper limit is used?

> [!success]- Solution
> CI: $0.9\sqrt{9/19.023} = 0.62$ to $0.9\sqrt{9/2.700} = 1.64$. Upper limit: $0.9\sqrt{9/5.380} = 1.16$. Since $n \propto \sigma^2$, the factor is $9/5.380 = 1.67$.

> [!question] Exercise 3 (L2)
> The power calculation asks for 15 animals per group. In the pilot, 3 of 20 animals were lost (death, failed sample). How many should be planned per group, and why is the answer not $15 + 3$?

> [!success]- Solution
> $15/(1 - 0.15) = 17.6$, so 18 per group. The loss is a rate, applied to the number started: starting with 18, an expected 15 % (2.7) is lost, leaving about 15. Adding the pilot's absolute count of 3 ignores that the main study has a different size; the rate itself is uncertain with 20 animals, so a margin above 18 is prudent.

> [!question] Exercise 4 (L3, Python)
> Tabulate the sample size inflation factor $(n_p - 1)/\chi^2_{1-\gamma;\,n_p-1}$ for pilots of 5, 10, 20, 30 and 50 at $\gamma = 0.80$ and $0.95$. What does it suggest about very small pilots?

> [!success]- Solution
> ```python
> print("pilot n   factor 80%   factor 95%")
> for m in (5, 10, 20, 30, 50):
>     f80, f95 = ((m - 1) / stats.chi2.ppf(q, m - 1) for q in (0.20, 0.05))
>     print(f"{m:7d}   {f80:10.2f}   {f95:10.2f}")
> # pilot n   factor 80%   factor 95%
> #       5         2.43         5.63
> #      10         1.67         2.71
> #      20         1.39         1.88
> #      30         1.29         1.64
> #      50         1.21         1.44
> ```
>
> A pilot of 5 forces the main study to be 2.4 times larger than the point estimate suggests (5.6 times at 95 %) to protect against having underestimated $\sigma$. Going from 5 to 10 or 20 pilot units shrinks the factor quickly; beyond about 30 the gain is small. Tiny pilots are cheap only in appearance.

> [!question] Exercise 5 (L3, Python)
> The true standardized effect is $d = 0.3$. Simulate 20,000 pilots with 10 units per arm (seed 11); a pilot "looks promising" if its estimated $\hat d > 0.5$, and the main study is then planned with $\hat d$. Report the fraction of promising pilots, their mean $\hat d$, the median planned size, the size actually needed, and the median actual power.

> [!success]- Solution
> ```python
> rng5 = np.random.default_rng(11)
> d_true, n_arm, n_pilots = 0.3, 10, 20_000
> a = rng5.normal(0, 1, size=(n_pilots, n_arm))
> b = rng5.normal(d_true, 1, size=(n_pilots, n_arm))
> sp = np.sqrt((a.var(axis=1, ddof=1) + b.var(axis=1, ddof=1)) / 2)
> d_hat = (b.mean(axis=1) - a.mean(axis=1)) / sp
> go = d_hat > 0.5
> n_needed = math.ceil(2 * z_sum**2 / d_true**2)
> n_planned = np.ceil(2 * z_sum**2 / d_hat[go]**2)
> print(f"pilots that 'look promising': {go.mean():.3f}; their mean d_hat = {d_hat[go].mean():.2f} (true {d_true})")
> print(f"needed per group: {n_needed}; median planned from those pilots: {np.median(n_planned):.0f}; "
>       f"median actual power: {np.median(actual_power(n_planned, 1.0, d_true)):.2f}")
> # pilots that 'look promising': 0.339; their mean d_hat = 0.83 (true 0.3)
> # needed per group: 175; median planned from those pilots: 28; median actual power: 0.20
> ```
>
> A third of the pilots pass the filter, and they overestimate the effect almost threefold. The main studies they launch have a median of 28 per group where 175 are needed, and a median power of 0.20: most will "fail to replicate" an effect that is real but smaller. Planning on the smallest effect of interest avoids the trap ([[Effect Size]]).

## Mastery checklist

- [ ] 1 Recognized: I can say what a pilot study is for and what it is not for.
- [ ] 2 Understood: I can explain why a pilot cannot test efficacy or supply an effect size, and why its variance estimate is uncertain.
- [ ] 3 Practiced: I can compute a confidence interval and an upper limit for $\sigma$ from pilot data, plan a sample size with overage, and simulate the actual power of such plans.
- [ ] 4 Applied: I run a pilot of a real protocol and pipeline with feasibility criteria fixed in advance, and use it to plan replicates for a sequencing study.
- [ ] 5 Explained: I can teach the selection bias of promising pilots, the choice of pilot size, and how omics pilots differ (one variance per gene).

## References

[^leon]: [[Leon 2011 - The Role and Interpretation of Pilot Studies in Clinical Research]], *Journal of Psychiatric Research* 45(5):626-629: purpose of pilot, feasibility and proof-of-concept studies; why pilot effect sizes should not be used for planning; pilot size set by feasibility.
[^browne]: [[Browne 1995 - On the Use of a Pilot Sample for Sample Size Determination]], *Statistics in Medicine* 14(17):1933-1940: planning with the pilot SD loses power; use an upper one-sided confidence limit (80 % recommended).
[^blitz]: [[Introduction to Probability (Blitzstein)]], 2nd ed., the chi-square distribution of the sample variance of normal data.
