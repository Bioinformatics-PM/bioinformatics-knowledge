---
aliases:
  - Missing Values
  - Missingness
  - MCAR
  - MAR
  - MNAR
  - Données manquantes
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Exploratory Data Analysis]]"
  - "[[Sampling]]"
  - "[[Measure of Central Tendency]]"
  - "[[Measure of Dispersion]]"
  - "[[Conditional Probability]]"
  - "[[Tidy Data]]"
related:
  - "[[Floating-Point Arithmetic]]"
  - "[[Data Frame]]"
  - "[[Outlier]]"
  - "[[Selection Bias]]"
  - "[[Maximum Likelihood Estimation]]"
  - "[[Survival Analysis]]"
  - "[[Expectation-Maximization Algorithm]]"
  - "[[Label-Free Quantification]]"
  - "[[Differential Abundance Analysis]]"
  - "[[Genotype Likelihood]]"
  - "[[Genotype Imputation]]"
  - "[[VCF Format]]"
projects: []
sources:
  - "[[Rubin 1976 - Inference and Missing Data]]"
  - "[[Lazar 2016 - Accounting for the Multiple Natures of Missing Values in Label-Free Quantitative Proteomics Data Sets to Compare Imputation Strategies]]"
  - "[[Nielsen 2011 - Genotype and SNP Calling from Next-Generation Sequencing Data]]"
  - "[[GA4GH hts-specs]]"
  - "[[Python for Data Analysis (McKinney)]]"
  - "[[Bayesian Data Analysis (Gelman)]]"
---

# Missing Data

> [!abstract]
> A missing value is information too: what an analysis may do with it depends on why it is missing, by accident (completely at random), because of something recorded (at random), or because of the value itself (not at random), and every imputation is an assumption about which.

## Definition

**Missing data** are values that were intended to be measured but are not available. The **missingness mechanism** is the process that decides which values are missing; Rubin treated it as a random process and asked when it can be ignored.[^rubin] Three mechanisms are distinguished:

- **missing completely at random (MCAR)**: missingness does not depend on any data, observed or missing;
- **missing at random (MAR)**: missingness depends only on observed data;[^rubin]
- **missing not at random (MNAR)**: missingness depends on the missing values themselves, for example intensities too low to be detected.[^lazar]

## Why it matters

- **Proteomics.** Label-free mass spectrometry tables have many missing intensities, a mixture of values missing at random and values missing because the peptide was below the detection limit. Which imputation is appropriate depends on that mixture.[^lazar] See [[Label-Free Quantification]], [[Differential Abundance Analysis]].
- **Genotypes.** A VCF file writes a genotype that could not be called as `./.`;[^vcf] at low sequencing depth, genotype calls are uncertain, and whether a call is made depends on the depth and on the genotype itself.[^nielsen] See [[VCF Format]], [[Genotype Likelihood]].
- **Sample sheets.** A missing RNA integrity number or age is common; dropping those samples, or filling the gap, changes the analysis ([[Tidy Data]]).
- **Software defaults decide for you.** pandas marks missing numbers with `NaN`,[^mck7] summaries skip them, joins create them, and some tools silently drop incomplete rows ([[Data Frame]], [[Floating-Point Arithmetic]]).

## Core (L2)

### Missing is not zero

A missing value is unknown; zero is a measurement. A read count of 0 is an observation (the gene was sampled and no read was seen); a missing intensity means no value was obtained. Replacing `NaN` by 0 on a log2 scale claims an intensity of 1, far below anything measured.

### Three mechanisms, with examples

| Mechanism | Missingness depends on | Bio example |
|---|---|---|
| MCAR | nothing in the data | a tube dropped; a failed injection unrelated to the sample |
| MAR | observed variables only | RIN missing more often at one recorded sequencing site; genotype calls missing more often at low depth, when depth is recorded and the call does not depend on the genotype |
| MNAR | the missing value itself | protein intensity below the detection limit (left-censored); heterozygous calls lost more often than homozygous ones at low depth |

### What each strategy assumes

| Strategy | What it does | Unbiased when | Price |
|---|---|---|---|
| Complete-case analysis | drop units with a missing value | MCAR | fewer units, less power; biased under MAR or MNAR |
| Mean imputation | fill with the observed mean | (mean only) MCAR | variance and correlations shrink: tests become overconfident |
| Low-value imputation (minimum, low quantile) | fill with a value near the detection limit | MNAR by censoring | an artificial spike of identical values; variance distorted |
| Model-based imputation (neighbors, regression, maximum likelihood) | predict from observed variables | MAR, given the right variables | imputed values treated as measured unless uncertainty is propagated |
| Modelling the mechanism (censored likelihood) | use "below $L$" as information | MNAR with a known form | needs a model of the censoring |

```mermaid
flowchart TD
  Q["Why is this value missing?"] --> A["Unrelated to any data<br/>(MCAR)"]
  Q --> B["Explained by recorded variables<br/>(MAR)"]
  Q --> C["Depends on the value itself<br/>(MNAR)"]
  A --> A1["complete cases are unbiased;<br/>imputation only recovers power"]
  B --> B1["condition on or impute from<br/>those variables"]
  C --> C1["model the mechanism (censoring),<br/>or run a sensitivity analysis"]
```

### Look before you fill

Exploratory analysis of missingness is cheap: count missing values per sample and per feature, compare rates across batches and conditions, and plot the missing fraction of each protein against its mean observed intensity. Under censoring, low-abundance proteins are missing more often (Exercise 5); under MCAR, the two are unrelated.

## Advanced (L3)

### Ignorability

Rubin showed that ignoring the missingness process is justified for likelihood and Bayesian inference when the data are missing at random and the parameters of the missingness process are distinct from the parameters of interest; for inference based on sampling distributions, the observed data must also be "observed at random".[^rubin] The case of data both missing at random and observed at random is what is now called MCAR. The derivation is in Mathematical representation.

**MAR cannot be checked from the data alone.** Whether a value is missing because of its own size can only be judged from the values that are missing. Any observed dataset is compatible with an MNAR mechanism that produced it; MAR is an assumption justified by knowledge of the measurement (a detection limit is known to exist), not by a test.

### Censoring is MNAR with a known form

A detection limit $L$ turns a value below $L$ into "missing", but "below $L$" is itself information. A censored likelihood uses it: observed values contribute their density, censored ones the probability of falling below $L$ (Mathematical representation). This is the same idea as right censoring in [[Survival Analysis]] and fits by [[Maximum Likelihood Estimation]]; when the censored values must be reconstructed, the [[Expectation-Maximization Algorithm]] alternates between filling them in expectation and refitting.

### Imputation and inference

A single imputed dataset treats invented values as measured: standard errors are too small and degrees of freedom too large. Multiple imputation draws several plausible completions from a model and combines the analyses, so that the disagreement between completions enters the uncertainty.[^bda]

### Two omics cases

- **Proteomics.** Lazar and colleagues compared imputation methods designed for MCAR values (k-nearest neighbors, SVD-based, maximum likelihood) with methods designed for left-censored MNAR values (deterministic or probabilistic minimum), on simulated data with varying MNAR proportions and on real data: performance falls as missingness grows, and the appropriate method depends on the dataset.[^lazar] Missingness can also carry the signal: a peptide present in all treated samples and absent from all controls is evidence of low abundance in controls, which complete-case analysis discards.
- **Genotypes.** At low depth a caller must choose between a hard call, possibly wrong, and a missing value; genotype likelihoods instead carry the uncertainty forward into the analysis.[^nielsen] Missing calls that depend on depth become a problem when depth differs between groups (Exercise 6). Inferring genotypes that were never measured is a separate task, [[Genotype Imputation]].

## Mathematical representation

- **Data and indicators.** The complete data $Y = (Y_{\text{obs}}, Y_{\text{mis}})$ and an indicator matrix $R$, with $R_{ij} = 1$ if $y_{ij}$ is observed. The mechanism is the conditional distribution $f(R \mid Y, \phi)$, with parameter $\phi$; the data model is $f(Y \mid \theta)$.[^rubin]
- **Mechanisms.** MCAR: $f(R \mid Y, \phi) = f(R \mid \phi)$. MAR: $f(R \mid Y, \phi) = f(R \mid Y_{\text{obs}}, \phi)$. MNAR: $f(R \mid Y, \phi)$ depends on $Y_{\text{mis}}$.
- **Ignorability.** The distribution of what is seen is
$$f(Y_{\text{obs}}, R \mid \theta, \phi) = \int f(Y_{\text{obs}}, Y_{\text{mis}} \mid \theta)\, f(R \mid Y_{\text{obs}}, Y_{\text{mis}}, \phi)\, dY_{\text{mis}}.$$
Under MAR the second factor does not involve $Y_{\text{mis}}$ and leaves the integral: $f(Y_{\text{obs}}, R \mid \theta, \phi) = f(R \mid Y_{\text{obs}}, \phi)\, f(Y_{\text{obs}} \mid \theta)$. If $\theta$ and $\phi$ are distinct, the likelihood of $\theta$ is proportional to $f(Y_{\text{obs}} \mid \theta)$: the mechanism can be ignored. Under MNAR it cannot leave the integral.
  > [!tip] In plain words
  > The missing values are unknown, so every value they could have is considered, and the results are added up (∫). Each is weighted twice: by how plausible it is with the data, and by how likely the observed pattern of gaps would then be.
- **Mean imputation.** With $n_o$ observed values of sample variance $s^2$ and $n - n_o$ values filled with their mean, the filled values add no squared deviation, so the variance of the filled vector is $s^2 (n_o - 1)/(n - 1) < s^2$.
- **Left-censoring of a normal variable.** If $Y \sim \mathcal{N}(\mu, \sigma^2)$ and values below $L$ are missing, with $\alpha = (L - \mu)/\sigma$, $\varphi$ and $\Phi$ the standard normal density and CDF: a fraction $\Phi(\alpha)$ is missing, and the observed values have mean $\mu + \sigma\, \varphi(\alpha)/(1 - \Phi(\alpha)) > \mu$. The censored log-likelihood of $n_o$ observed values $y_i$ and $n_c$ censored ones is
$$\ell(\mu, \sigma) = \sum_{i=1}^{n_o} \log\!\Big(\tfrac{1}{\sigma}\varphi\big(\tfrac{y_i - \mu}{\sigma}\big)\Big) + n_c \log \Phi\big(\tfrac{L - \mu}{\sigma}\big).$$
  > [!tip] In plain words
  > An observed value counts through the height of the bell curve at its position. For a missing one, only one thing is known: it lies below $L$. So it counts through the whole area to the left of $L$. The logarithms are then added.
- **Heterozygotes at low depth.** Ignoring sequencing errors, each of $d$ reads of a heterozygote shows either allele with probability 1/2, so it shows only one allele with probability $2 \times 0.5^d$.

## Computational representation

Missing values are `NaN` in NumPy and pandas, `None` or `null` elsewhere, `NA` in R, `./.` for a VCF genotype; see [[Floating-Point Arithmetic]] and [[Data Frame]] for their behavior in code. The simulation compares four ways to estimate the mean of invented log2 intensities ($\mu = 20$, $\sigma = 2$) when every value below a detection limit $L = 19$ is missing.

```python
import numpy as np
from scipy import stats, optimize

rng = np.random.default_rng(0)
mu, sigma, L = 20.0, 2.0, 19.0             # invented log2 intensities; detection limit L
y = rng.normal(mu, sigma, 100_000)
obs = y[y >= L]                             # MNAR: every value below L is missing
n_cens = y.size - obs.size
mcar = y[rng.random(y.size) >= n_cens / y.size]   # MCAR: same fraction, removed at random

def censored_mle(obs, n_cens, L):
    """Normal fit using the observed values and the number of values known to lie below L."""
    def nll(p):
        m, s = p[0], np.exp(p[1])
        return -(stats.norm.logpdf(obs, m, s).sum() + n_cens * stats.norm.logcdf(L, m, s))
    m, log_s = optimize.minimize(nll, [obs.mean(), np.log(obs.std())]).x
    return m, np.exp(log_s)

min_imp = np.concatenate([obs, np.full(n_cens, obs.min())])     # MinDet-style imputation
a = (L - mu) / sigma
print(f"missing fraction {n_cens / y.size:.3f}; theory: censored {stats.norm.cdf(a):.3f}, "
      f"mean of observed {mu + sigma * stats.norm.pdf(a) / stats.norm.sf(a):.3f}")
for name, (m, s) in {"complete cases, MCAR": (mcar.mean(), mcar.std(ddof=1)),
                     "complete cases, censored": (obs.mean(), obs.std(ddof=1)),
                     "minimum imputation": (min_imp.mean(), min_imp.std(ddof=1)),
                     "censored MLE": censored_mle(obs, n_cens, L)}.items():
    print(f"{name:25s} mean {m:6.3f}  sd {s:5.3f}")

x = np.array([5.1, 4.8, np.nan, 5.6, 4.9, np.nan, 5.3, 5.0, np.nan, 5.4])   # invented, 3 missing
filled = np.where(np.isnan(x), np.nanmean(x), x)                          # mean imputation
print(round(np.nanvar(x, ddof=1), 4), round(filled.var(ddof=1), 4), round(6 / 9, 4))
```

Output:

```text
missing fraction 0.308; theory: censored 0.309, mean of observed 21.018
complete cases, MCAR      mean 19.999  sd 1.994
complete cases, censored  mean 21.015  sd 1.394
minimum imputation        mean 20.394  sd 1.487
censored MLE              mean 20.000  sd 1.997
0.0829 0.0552 0.6667
```

With the same 31 % of values missing, dropping them is harmless under MCAR and biased by a full log2 unit (twofold) under censoring; minimum imputation cuts the bias by more than half but still shrinks the spread; the censored likelihood recovers both parameters. Mean imputation of 3 values out of 10 multiplies the variance by exactly $6/9$.

## Worked example

> [!example] One peptide, two conditions (invented log2 intensities)
> Control: 19.4, missing, 19.1, missing. Heat shock: 22.3, 21.9, 22.4, 22.0. The lowest intensity observed anywhere in the dataset is 18.8, close to the detection limit.
>
> 1. **Mechanism.** Both missing values are in the condition with low intensities, and the observed control values sit near the detection limit: censoring (MNAR) is the likely cause, not random loss.
> 2. **Complete cases.** Control mean $(19.4 + 19.1)/2 = 19.25$, heat mean $22.15$: log2 fold change $2.90$. The two unseen control values are probably below 19, so the true control mean is lower and the fold change is underestimated.
> 3. **Minimum imputation.** Fill with 18.8: control mean $(19.4 + 19.1 + 18.8 + 18.8)/4 = 19.025$, fold change $3.125$. The direction of the correction is right, but a test now counts four control measurements, two of them invented and identical.
> 4. **Better.** Treat "below the limit" as censored information in the model, or report the presence/absence pattern itself; in any case, state what was done to the missing values.

## Common misconceptions

> [!warning] "Missing values can be set to zero"
> Zero is a measurement. On a log scale it is an intensity of 1; in a count table it is an observed absence of reads. A missing value is unknown, and filling it is a modelling decision.

> [!warning] "Dropping incomplete rows is the neutral choice"
> It is unbiased only under MCAR. When low values are the missing ones, complete cases overestimate means and shrink fold changes toward zero.

> [!warning] "Imputation recovers the lost data"
> Imputation adds no information: it turns an assumption about the mechanism into numbers. Analyses that then treat imputed values as measured report too much confidence.

> [!warning] "A test can show that the data are missing at random"
> Observed data can show that missingness depends on observed variables (so not MCAR), but never that it does not depend on the unseen values: MAR versus MNAR is decided from knowledge of the measurement.

## Exercises

> [!question] Exercise 1 (L2)
> Classify each mechanism: (a) two sequencing libraries lost when a freezer failed; (b) body mass index missing more often in one hospital, recorded in the table; (c) metabolite concentrations below the instrument's quantification limit; (d) patients who feel worse skip a follow-up measurement of the very symptom score being studied.

> [!success]- Solution
> (a) MCAR, provided the lost samples were not chosen by any property of the samples. (b) MAR given the hospital, which is observed: analyses that condition on hospital are fine. (c) MNAR by left-censoring: the value decides its own missingness. (d) MNAR: the missing scores are the bad ones, so complete cases make the patients look better than they are.

> [!question] Exercise 2 (L2)
> A gene has 12 samples, 4 missing at random; the 8 observed values have variance 0.9. What is the variance after mean imputation, and what happens to a t-test that uses the 12 filled values?

> [!success]- Solution
> $0.9 \times (8 - 1)/(12 - 1) = 0.9 \times 7/11 = 0.573$. The test sees 12 values with a smaller variance: its standard error is too small and its degrees of freedom too large, so its p-values are too small. The honest analysis uses the 8 observed values, or an imputation that propagates its own uncertainty.

> [!question] Exercise 3 (L2)
> A protein's true mean log2 intensity is 18 in controls and 21 in treated samples, with a detection limit of 19. Without computing, predict the direction of the bias of the complete-case log2 fold change, and say which condition loses more values.

> [!success]- Solution
> Controls lose most of their values (the mean is below the limit), treated samples few. The surviving control values are the high ones, so the control mean is overestimated much more than the treated mean, and the fold change is biased toward zero, below the true 3. Left-censoring hurts most exactly where the biological difference is largest.

> [!question] Exercise 4 (L3)
> Starting from $f(Y_{\text{obs}}, R \mid \theta, \phi) = \int f(Y \mid \theta) f(R \mid Y, \phi)\, dY_{\text{mis}}$, show that under MAR with distinct parameters the maximum likelihood estimate of $\theta$ can be computed from $f(Y_{\text{obs}} \mid \theta)$ alone. Where does the argument fail for censoring at a detection limit?

> [!success]- Solution
> Under MAR, $f(R \mid Y, \phi) = f(R \mid Y_{\text{obs}}, \phi)$ is constant in $Y_{\text{mis}}$ and leaves the integral, which becomes $\int f(Y_{\text{obs}}, Y_{\text{mis}} \mid \theta)\, dY_{\text{mis}} = f(Y_{\text{obs}} \mid \theta)$. The likelihood factorizes into a function of $\phi$ times a function of $\theta$; with distinct parameters, maximizing over $\theta$ ignores the first factor.[^rubin] Under censoring, $f(R_{ij} = 0 \mid Y) = 1$ if $y_{ij} < L$ and 0 otherwise: it depends on $Y_{\text{mis}}$, stays inside the integral, and produces the $\Phi\big((L - \mu)/\sigma\big)$ terms of the censored likelihood.

> [!question] Exercise 5 (L3, Python)
> Simulate 500 proteins (true log2 abundance $\mathcal{N}(22, 2^2)$, 6 replicates with SD 0.5). Make values missing (a) below 20, plus 5 % at random; (b) completely at random at the same overall rate. For each, compute the overall missing fraction and the correlation, across proteins with some missing values, between the fraction missing and the mean observed intensity.

> [!success]- Solution
> ```python
> import numpy as np
> rng = np.random.default_rng(5)
> n_prot, n_rep = 500, 6
> true = rng.normal(22, 2, n_prot)                          # invented protein log2 abundances
> Y = true[:, None] + rng.normal(0, 0.5, (n_prot, n_rep))
>
> def summary(miss):
>     frac = miss.mean(axis=1)
>     mean_obs = np.array([row[~m].mean() if (~m).any() else np.nan for row, m in zip(Y, miss)])
>     ok = ~np.isnan(mean_obs) & (frac > 0)
>     return round(float(miss.mean()), 3), round(float(np.corrcoef(mean_obs[ok], frac[ok])[0, 1]), 2)
>
> censor = (Y < 20) | (rng.random(Y.shape) < 0.05)       # detection limit plus 5 % random loss
> random_only = rng.random(Y.shape) < censor.mean()       # same overall rate, completely at random
> print("censoring:", summary(censor), "| MCAR:", summary(random_only))
> # censoring: (0.204, -0.57) | MCAR: (0.199, 0.06)
> ```
>
> About 20 % of values are missing in both, but only censoring links missingness to intensity: proteins with low observed means are missing more often (r = −0.57), while under MCAR the correlation is near 0. This plot of missing fraction against mean intensity is the standard first diagnostic before choosing an imputation, and real data usually show a mixture of both natures.[^lazar]

> [!question] Exercise 6 (L3)
> Cases are sequenced at 30× and controls at 6×. Ignoring sequencing errors, what is the probability that a heterozygote shows reads of only one allele at each depth? If the caller then reports a homozygous call or a missing genotype, what happens to a case-control comparison of heterozygote frequencies?

> [!success]- Solution
> $2 \times 0.5^6 = 0.031$ at 6× and $2 \times 0.5^{30} \approx 1.9 \times 10^{-9}$ at 30×. About 3 % of heterozygous controls look homozygous (or go missing, if the caller refuses low-confidence calls), almost no cases do. Heterozygotes are depleted among controls only, which creates a case-control difference for every variant, with no biology behind it: missingness depends on the genotype and on depth, and depth on group. Remedies: sequence groups at comparable depth, compare missingness rates by group before testing, or work with genotype likelihoods rather than hard calls.[^nielsen]

## Mastery checklist

- [ ] 1 Recognized: I can define MCAR, MAR and MNAR and give one omics example of each.
- [ ] 2 Understood: I can say which strategies are unbiased under which mechanism, why mean imputation shrinks variance, and why MAR cannot be tested.
- [ ] 3 Practiced: I can simulate censoring, compare complete-case, imputed and censored-likelihood estimates, and plot missing fraction against intensity.
- [ ] 4 Applied: on a real proteomics or genotype dataset, I describe the missingness by sample, feature and group, choose a strategy, and report it.
- [ ] 5 Explained: I can teach Rubin's ignorability factorization, censoring as a known MNAR mechanism, and the dangers of imputing before testing.

## References

[^rubin]: [[Rubin 1976 - Inference and Missing Data]], Rubin DB, *Biometrika* 63(3):581-592 (missingness as a random process; missing at random and observed at random; conditions for ignoring the process).
[^lazar]: [[Lazar 2016 - Accounting for the Multiple Natures of Missing Values in Label-Free Quantitative Proteomics Data Sets to Compare Imputation Strategies]], Lazar C et al., *Journal of Proteome Research* 15(4):1116-1125 (MCAR and MNAR values in label-free proteomics; MCAR- and MNAR-oriented imputation methods compared).
[^nielsen]: [[Nielsen 2011 - Genotype and SNP Calling from Next-Generation Sequencing Data]], Nielsen R et al., *Nature Reviews Genetics* 12(6):443-451 (genotype likelihoods; calling with uncertainty from low-coverage data).
[^vcf]: [[GA4GH hts-specs]], VCF specification (`VCFv4.5.tex`), genotype field.
[^mck7]: [[Python for Data Analysis (McKinney)]], 3rd ed. (2022), ch. 7 "Data Cleaning and Preparation" (`NaN` as the missing-value sentinel of floating-point data in pandas).
[^bda]: [[Bayesian Data Analysis (Gelman)]], 3rd ed., treatment of missing data and multiple imputation.
