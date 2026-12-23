---
aliases:
  - Beta-Binomial Distribution
  - Beta-Binomial
  - Overdispersed Binomial
  - Modèle bêta-binomial
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Binomial Distribution]]"
  - "[[Beta Distribution]]"
  - "[[Bayesian Inference]]"
  - "[[Conjugate Prior]]"
  - "[[Likelihood Function]]"
related:
  - "[[Posterior Distribution]]"
  - "[[Credible Interval]]"
  - "[[Maximum Likelihood Estimation]]"
  - "[[Method of Moments]]"
  - "[[Overdispersion]]"
  - "[[Negative Binomial Distribution]]"
  - "[[Posterior Predictive Distribution]]"
  - "[[Bayesian Hierarchical Model]]"
  - "[[Empirical Bayes]]"
  - "[[DNA Methylation]]"
  - "[[Bisulfite Sequencing]]"
  - "[[Allele Frequency]]"
  - "[[Somatic Mutation]]"
  - "[[Variant Calling]]"
projects: []
sources:
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[MIT 18.05 - Introduction to Probability and Statistics]]"
  - "[[Bayesian Data Analysis (Gelman)]]"
  - "[[Feng 2014 - A Bayesian Hierarchical Model to Detect Differentially Methylated Loci]]"
  - "[[Gerstung 2012 - Reliable Detection of Subclonal Single-Nucleotide Variants in Tumour Cell Populations]]"
---

# Beta-Binomial Model

> [!abstract]
> The beta-binomial model counts successes among $n$ trials when the success probability is itself uncertain or varies from unit to unit: a beta distribution for the proportion, then a binomial for the reads drawn from it. It is the standard model for methylated reads or variant-supporting reads when replicates differ more than read sampling alone explains.

## Definition

The **beta-binomial model** has two levels: a proportion $p \sim \mathrm{Beta}(a, b)$ ([[Beta Distribution]]), then a count $K \mid p \sim \mathrm{Bin}(n, p)$ ([[Binomial Distribution]]). Averaging over $p$ gives the **beta-binomial distribution** of $K$:[^blitz8][^gelman]

$$P(K = k) = \binom{n}{k}\,\frac{B(k + a,\; n - k + b)}{B(a, b)}, \qquad k = 0, 1, \dots, n,$$

where $B$ is the beta function. With $m = a/(a+b)$ and $\rho = 1/(a+b+1)$, its mean is $nm$ and its variance $n\,m(1-m)\,[1 + (n-1)\rho]$ (derived in Mathematical representation).

> [!tip] In plain words
> This is the chance of $k$ successes when the success rate varies from unit to unit. The first factor counts the orders in which the successes can come. The fraction is the chance of one such order, averaged over all possible rates.

## Why it matters

- **Methylation levels from bisulfite reads.** At each CpG, each replicate gives $k$ methylated reads out of $n$. The DSS method models these counts with a binomial layer for the random sampling of DNA fragments and a beta layer for the biological variation between replicates, and shares information across CpG sites because replicates are few ([[Bisulfite Sequencing]], [[DNA Methylation]]).[^feng]
- **Allele fractions near the error rate.** A subclonal tumour variant can be carried by fewer reads than sequencing errors produce. deepSNV compares a sample with a control at the same loci and uses a beta-binomial model to tell errors from subclonal variants, detecting frequencies down to about 1 in 10,000 alleles in the authors' experiments ([[Somatic Mutation]], [[Variant Calling]]).[^gerstung]
- **Low-depth estimation and prediction.** With a beta prior, the posterior of one site's level stays a beta ([[Conjugate Prior]]), and the number of supporting reads expected in new data is beta-binomial.[^1805][^blitz8]
- **A warning about pooled counts.** A binomial with one shared $p$ assumes every read is independent of every other. When units differ, it underestimates the scatter and overstates significance: the bounded-count version of the [[Overdispersion]] that the [[Negative Binomial Distribution]] handles for RNA-seq.

## Core (L2)

### Two layers of variation

```mermaid
flowchart LR
    A["Population of levels<br/>p ~ Beta(a, b)"] --> B1["Replicate 1: level p1"]
    A --> B2["Replicate 2: level p2"]
    A --> B3["Replicate j: level pj"]
    B1 --> C1["k1 of n1 reads<br/>Bin(n1, p1)"]
    B2 --> C2["k2 of n2 reads<br/>Bin(n2, p2)"]
    B3 --> C3["kj of nj reads<br/>Bin(nj, pj)"]
```

Each unit (replicate, sample, biopsy, CpG) has its own level $p_j$, drawn from a common beta; its reads are then a binomial sample at that level. Two parameterizations are convenient:

- **Mean and concentration**: $m = a/(a+b)$, $\kappa = a + b$. Large $\kappa$ means units are close to $m$.
- **Mean and intra-unit correlation**: $\rho = 1/(\kappa + 1)$, the correlation between two reads from the **same** unit (they share $p_j$). $\rho \to 0$ gives back the binomial; $\rho \to 1$ makes each unit all-or-none ($K = 0$ or $K = n$).

### Variance inflation, and why depth is not replication

The variance $n\,m(1-m)\,[1 + (n-1)\rho]$ is the binomial variance times $1 + (n-1)\rho$, a factor that **grows with depth**. For the observed fraction $K/n$:

$$\operatorname{Var}\!\left(\frac{K}{n}\right) = \underbrace{\frac{m(1-m)(1-\rho)}{n}}_{\text{read sampling}} + \underbrace{m(1-m)\,\rho}_{\text{between units}} \;\xrightarrow[n \to \infty]{}\; m(1-m)\,\rho.$$

> [!tip] In plain words
> The spread of the fraction has two parts. More reads shrink the first toward zero. The second stays, because the units themselves differ: past some depth, reading the same unit again tells almost nothing more about the average $m$.

![[beta-binomial-spread-vs-depth.svg]]

With $m = 0.7$ and $\rho = 0.05$ (illustrative), the formula gives an SD of the fraction of 0.131 at 30 reads (binomial: 0.084) and still 0.103 at 1,000 reads (binomial: 0.015), close to the limit $\sqrt{0.7 \times 0.3 \times 0.05} = 0.102$. Sequencing deeper removes the read-sampling term only; the biological term shrinks only with more units, which is why differential methylation and variant studies need replicates (Exercise 5).

### The same distribution as a Bayesian prediction

For a single unit with prior $p \sim \mathrm{Beta}(a, b)$, the beta-binomial is the distribution of the count **before** the data are seen. After $k$ successes in $n$ trials, the posterior is $\mathrm{Beta}(a + k, b + n - k)$, and the number of successes among $n'$ new trials is $\mathrm{BetaBin}(n', a + k, b + n - k)$.[^1805][^blitz8] This predictive distribution is wider than a binomial at a plug-in estimate of $p$, because it carries the remaining uncertainty on $p$ (Exercise 3; [[Posterior Predictive Distribution]]). The posterior of $p$ is a beta; the beta-binomial describes counts.

## Advanced (L3)

### Fitting many units and shrinking each one

With many units (replicates of one CpG, or many CpGs assumed to share a distribution), $a$ and $b$ can be estimated from the data: by moments (Exercise 4) or by maximizing the beta-binomial likelihood (Worked example; [[Maximum Likelihood Estimation]]). Each unit's level is then estimated by its posterior mean

$$\hat p_j = \frac{a + k_j}{a + b + n_j} = \frac{\kappa}{\kappa + n_j}\, m + \frac{n_j}{\kappa + n_j}\,\frac{k_j}{n_j},$$

a weighted average of the global mean and the unit's own fraction: units with few reads are pulled more toward $m$. Estimating the prior from the data themselves is [[Empirical Bayes]]; putting a further distribution on $(a, b)$ gives a [[Bayesian Hierarchical Model]], the route Gelman and colleagues take for their binomial-beta model of tumour rates across many laboratory experiments.[^gelman] DSS shares information across CpGs in this hierarchical spirit, with a lognormal-beta-binomial model and a Wald test per site.[^feng]

> [!tip] In plain words
> The prior acts like $\kappa$ imaginary reads with average $m$, added to the real ones. With $m = 0.5$, $\kappa = 10$ and 2 successes in 2 reads, the estimate is (5 + 2) / (10 + 2), about 0.58, and not 1.

### The bounded cousin of the negative binomial

Unbounded counts (reads per gene) use the gamma-Poisson mixture, the [[Negative Binomial Distribution]]; counts out of a known total (methylated out of covering reads, variant out of total reads) use the beta-binomial. Both add a mixing distribution to a one-parameter count model, so both have more variance than their base model with the same mean.

## Mathematical representation

**Marginal PMF.** Integrating the binomial against the beta density:

$$P(K = k) = \int_0^1 \binom{n}{k} p^k (1-p)^{n-k}\, \frac{p^{a-1}(1-p)^{b-1}}{B(a,b)}\,dp = \binom{n}{k}\frac{B(a + k,\, b + n - k)}{B(a, b)}.$$

> [!tip] In plain words
> For each rate $p$ between 0 and 1, take the chance of $k$ successes at that rate, weight it by how common that rate is, and add up over all rates (∫). The powers of $p$ and $1 - p$ merge, which gives a beta function again.

**Moments.** Write $K = \sum_{i=1}^n X_i$, with $X_i$ the indicator that read $i$ is a success. Given $p$, the $X_i$ are independent Bernoulli($p$). Unconditionally, $E[X_i] = E[p] = m$, $\operatorname{Var}(X_i) = m(1-m)$, and for $i \neq j$

$$\operatorname{Cov}(X_i, X_j) = E[p^2] - m^2 = \operatorname{Var}(p) = \frac{m(1-m)}{\kappa + 1}, \qquad \operatorname{Corr}(X_i, X_j) = \frac{1}{\kappa+1} = \rho,$$

using the beta variance $m(1-m)/(\kappa+1)$. Summing the $n$ variances and $n(n-1)$ covariances:

$$E[K] = nm, \qquad \operatorname{Var}(K) = n\,m(1-m) + n(n-1)\,m(1-m)\,\rho = n\,m(1-m)\,[1 + (n-1)\rho].$$

> [!tip] In plain words
> Two reads of the same unit share the same hidden rate $p$: if it is high, both tend to be successes. $\rho$ measures how alike this makes them. It is close to 0 when all units have nearly the same rate.
>
> The average count is the number of reads times the average rate. For the variance, add the variance of each read, then the link between every pair of reads. With $n = 100$ and $\rho = 0.1$, the variance is 10.9 times what it would be without the links.

**Limits.** $\kappa \to \infty$ ($\rho \to 0$): $\mathrm{Bin}(n, m)$. $a = b = 1$: $P(K = k) = \binom{n}{k}\frac{k!\,(n-k)!}{(n+1)!} = \frac{1}{n+1}$, uniform on $\{0, \dots, n\}$.

**Likelihood for many units.** For data $(k_j, n_j)$, $j = 1, \dots, J$:

$$\ell(a, b) = \sum_{j=1}^{J} \big[\log B(a + k_j,\, b + n_j - k_j) - \log B(a, b)\big] + \text{const},$$

maximized numerically, usually on unconstrained scales such as $\operatorname{logit} m$ and $\operatorname{logit} \rho$.

> [!tip] In plain words
> This scores how well $a$ and $b$ explain all the units together: take the log of the probability of each count and add up (Σ). Logs turn a product of many small numbers into a sum. The best $a$ and $b$ give the highest total.

## Computational representation

The PMF is computed in log space with `math.lgamma`, which avoids overflow at high depth; SciPy provides `stats.betabinom`. A two-level simulation checks the moments.

```python
import math
import random


def log_beta_fn(a: float, b: float) -> float:
    """log B(a, b) = log Gamma(a) + log Gamma(b) - log Gamma(a + b)."""
    return math.lgamma(a) + math.lgamma(b) - math.lgamma(a + b)


def betabinom_logpmf(k: int, n: int, a: float, b: float) -> float:
    """log P(K = k) when p ~ Beta(a, b) and K | p ~ Bin(n, p)."""
    log_choose = math.lgamma(n + 1) - math.lgamma(k + 1) - math.lgamma(n - k + 1)
    return log_choose + log_beta_fn(k + a, n - k + b) - log_beta_fn(a, b)


def betabinom_moments(n: int, a: float, b: float) -> tuple[float, float]:
    """Mean n m and variance n m (1 - m) (1 + (n - 1) rho), with m = a/(a+b), rho = 1/(a+b+1)."""
    m, rho = a / (a + b), 1 / (a + b + 1)
    return n * m, n * m * (1 - m) * (1 + (n - 1) * rho)


n, a, b = 30, 7.0, 3.0                       # mean level 0.7, rho = 1/11 (illustrative)
pmf = [math.exp(betabinom_logpmf(k, n, a, b)) for k in range(n + 1)]
mean = sum(k * p for k, p in enumerate(pmf))
var = sum((k - mean) ** 2 * p for k, p in enumerate(pmf))
print(f"sum of pmf {sum(pmf):.6f} | mean {mean:.3f}, variance {var:.3f} | formulas {betabinom_moments(n, a, b)[0]:.3f}, {betabinom_moments(n, a, b)[1]:.3f}")
print(f"binomial Bin(30, 0.7): variance {n * 0.7 * 0.3:.3f}")

rng = random.Random(1)                       # two levels: a level per replicate, then 30 reads
sims = []
for _ in range(100_000):
    p = rng.betavariate(a, b)
    sims.append(sum(rng.random() < p for _ in range(n)))
ms = sum(sims) / len(sims)
vs = sum((x - ms) ** 2 for x in sims) / (len(sims) - 1)
print(f"simulated: mean {ms:.3f}, variance {vs:.3f}, P(K <= 15) = {sum(x <= 15 for x in sims) / len(sims):.4f} (exact {sum(pmf[:16]):.4f})")

from scipy import stats
bb = stats.betabinom(n, a, b)
print(f"SciPy betabinom: mean {bb.mean():.3f}, variance {bb.var():.3f}, P(K <= 15) = {bb.cdf(15):.4f}")
```

```text
sum of pmf 1.000000 | mean 21.000, variance 22.909 | formulas 21.000, 22.909
binomial Bin(30, 0.7): variance 6.300
simulated: mean 21.026, variance 22.974, P(K <= 15) = 0.1366 (exact 0.1374)
SciPy betabinom: mean 21.000, variance 22.909, P(K <= 15) = 0.1374
```

The exact PMF, the formulas, the simulation and SciPy agree; with $\rho = 1/11$ the variance at 30 reads is 3.6 times the binomial one.

## Worked example

> [!example] Methylation at one CpG across six replicates (invented counts)
> Continuing the code above:
>
> ```python
> from scipy.optimize import minimize
> k_obs = [15, 26, 9, 32, 19, 11]             # methylated reads at one CpG, 6 replicates (invented)
> n_obs = [22, 30, 20, 36, 25, 24]             # total reads covering the CpG
> K, N = sum(k_obs), sum(n_obs)
> m_pool = K / N
> ll_bin = sum(math.log(math.comb(nj, kj)) + kj * math.log(m_pool) + (nj - kj) * math.log(1 - m_pool)
>              for kj, nj in zip(k_obs, n_obs))
> print("fractions", [round(kj / nj, 3) for kj, nj in zip(k_obs, n_obs)], f"pooled {K}/{N} = {m_pool:.4f}")
>
>
> def neg_loglik(theta):
>     m_, rho_ = 1 / (1 + math.exp(-theta[0])), 1 / (1 + math.exp(-theta[1]))   # logit scale, unconstrained
>     kappa = 1 / rho_ - 1
>     return -sum(betabinom_logpmf(kj, nj, m_ * kappa, (1 - m_) * kappa) for kj, nj in zip(k_obs, n_obs))
>
>
> fit = minimize(neg_loglik, x0=[0.0, -2.0], method="Nelder-Mead", options={"xatol": 1e-8, "fatol": 1e-10})
> m_hat, rho_hat = 1 / (1 + math.exp(-fit.x[0])), 1 / (1 + math.exp(-fit.x[1]))
> print(f"beta-binomial MLE: m = {m_hat:.4f}, rho = {rho_hat:.4f}, kappa = a + b = {1 / rho_hat - 1:.2f}")
> print(f"log-likelihood: binomial {ll_bin:.3f}, beta-binomial {-fit.fun:.3f}, 2*diff = {2 * (-fit.fun - ll_bin):.3f}")
> pearson = sum((kj - nj * m_pool) ** 2 / (nj * m_pool * (1 - m_pool)) for kj, nj in zip(k_obs, n_obs))
> print(f"Pearson chi-square {pearson:.2f} on {len(k_obs) - 1} df, p = {stats.chi2.sf(pearson, len(k_obs) - 1):.4f}")
> se_bin = math.sqrt(m_pool * (1 - m_pool) / N)
> se_bb = math.sqrt(m_pool * (1 - m_pool) * sum(nj * (1 + (nj - 1) * rho_hat) for nj in n_obs)) / N
> print(f"SE of pooled level: binomial {se_bin:.4f} -> 95% {m_pool - 1.96 * se_bin:.3f} to {m_pool + 1.96 * se_bin:.3f}")
> print(f"SE with rho_hat: {se_bb:.4f} -> 95% {m_pool - 1.96 * se_bb:.3f} to {m_pool + 1.96 * se_bb:.3f}; inflation {se_bb / se_bin:.2f}")
> kap = 1 / rho_hat - 1
> for kj, nj in zip(k_obs, n_obs):
>     print(f"  {kj}/{nj}: raw {kj / nj:.3f}, shrunk (a+k)/(a+b+n) = {(m_hat * kap + kj) / (kap + nj):.3f}")
> new = stats.betabinom(30, m_hat * kap, (1 - m_hat) * kap)
> newb = stats.binom(30, m_pool)
> print(f"new replicate at depth 30: beta-binomial 95% range {new.ppf(0.025):.0f} to {new.ppf(0.975):.0f}; binomial {newb.ppf(0.025):.0f} to {newb.ppf(0.975):.0f}")
> ```
>
> ```text
> fractions [0.682, 0.867, 0.45, 0.889, 0.76, 0.458] pooled 112/157 = 0.7134
> beta-binomial MLE: m = 0.6911, rho = 0.1036, kappa = a + b = 8.66
> log-likelihood: binomial -21.964, beta-binomial -17.115, 2*diff = 9.697
> Pearson chi-square 23.66 on 5 df, p = 0.0003
> SE of pooled level: binomial 0.0361 -> 95% 0.643 to 0.784
> SE with rho_hat: 0.0696 -> 95% 0.577 to 0.850; inflation 1.93
>   15/22: raw 0.682, shrunk (a+k)/(a+b+n) = 0.684
>   26/30: raw 0.867, shrunk (a+k)/(a+b+n) = 0.827
>   9/20: raw 0.450, shrunk (a+k)/(a+b+n) = 0.523
>   32/36: raw 0.889, shrunk (a+k)/(a+b+n) = 0.851
>   19/25: raw 0.760, shrunk (a+k)/(a+b+n) = 0.742
>   11/24: raw 0.458, shrunk (a+k)/(a+b+n) = 0.520
> new replicate at depth 30: beta-binomial 95% range 10 to 29; binomial 16 to 26
> ```
>
> 1. **Is one shared level plausible?** The fractions range from 0.45 to 0.89. Under a binomial with $p = 0.713$, the Pearson statistic $\sum_j (k_j - n_j\hat p)^2 / [n_j \hat p(1-\hat p)]$ is 23.7 on 5 degrees of freedom ($p = 0.0003$): the replicates differ more than read sampling allows.
> 2. **Fit.** The beta-binomial MLE is $m = 0.69$, $\rho = 0.10$ ($\kappa = 8.7$), and it raises the log-likelihood by 4.85 for one extra parameter. Since $\rho = 0$ lies on the boundary of the parameter space, the usual chi-square reference for $2\Delta\ell = 9.7$ is only approximate.
> 3. **Uncertainty on the mean level.** Treating the 157 reads as independent gives a 95 % interval of 0.643 to 0.784; allowing for $\rho$ almost doubles the standard error (0.577 to 0.850). A test between two groups built on pooled reads would be overconfident by the same factor.
> 4. **Shrinkage.** The replicate at 9/20 moves from 0.45 to 0.52, the one at 32/36 from 0.89 to 0.85: each is pulled toward $m$ with weight $\kappa/(\kappa + n_j)$ (Advanced).
> 5. **Prediction.** A new replicate sequenced at 30 reads should show 10 to 29 methylated reads (95 %), not the 16 to 26 a binomial predicts.

## Common misconceptions

> [!warning] "Sequencing deeper will fix noisy methylation or allele-fraction estimates"
> Depth only shrinks the read-sampling term. Once $n$ is well above $1/\rho$, the spread between units is dominated by $m(1-m)\rho$, which only more units (replicates, biopsies, individuals) can average out.

> [!warning] "Pooling the reads of all replicates gives the right uncertainty"
> Pooling assumes $\rho = 0$. With overdispersion, the pooled binomial interval is too narrow by roughly $\sqrt{1 + (\bar n - 1)\rho}$ for depth around $\bar n$ (a factor 1.93 in the worked example), and tests on pooled counts give too many false positives.

> [!warning] "A beta-binomial is a binomial with a different p"
> It has the same mean $nm$ as $\mathrm{Bin}(n, m)$ but a larger variance and heavier tails; no choice of $p$ turns a beta-binomial with $\rho > 0$ into a binomial. And in a Bayesian update the posterior of $p$ is a beta, not a beta-binomial: the beta-binomial describes counts.

## Exercises

> [!question] Exercise 1 (L2)
> Give the mean and variance of $\mathrm{BetaBin}(10, 2, 3)$ and compare with $\mathrm{Bin}(10, 0.4)$. What are $\rho$ and the inflation factor?

> [!success]- Solution
> $m = 2/5 = 0.4$, so the mean is 4, as for the binomial. $\rho = 1/(2 + 3 + 1) = 1/6$, inflation $1 + 9/6 = 2.5$: variance $10 \times 0.4 \times 0.6 \times 2.5 = 6$ against 2.4 for the binomial (SD 2.45 against 1.55).

> [!question] Exercise 2 (L2)
> Show that $\mathrm{BetaBin}(n, 1, 1)$ is uniform on $\{0, \dots, n\}$. Interpret it for the number of alternative reads at a site with a flat prior on the allele fraction.

> [!success]- Solution
> $B(1, 1) = 1$ and $B(k + 1, n - k + 1) = k!\,(n-k)!/(n+1)!$, so $P(K = k) = \binom{n}{k}\frac{k!(n-k)!}{(n+1)!} = \frac{1}{n+1}$. Before seeing the data, a flat prior on the fraction makes every count from 0 to $n$ equally likely: the prior favours no allele balance, which is rarely what we believe about a germline site (a reason to choose a more informative [[Prior Distribution]]).

> [!question] Exercise 3 (L2, Python)
> With a flat prior and 7 alternative reads out of 20, the posterior is $\mathrm{Beta}(8, 14)$. What is the probability that the next 10 reads contain at least 5 alternative reads? Compare with a binomial at the posterior mean $8/22$.

> [!success]- Solution
> The prediction is $\mathrm{BetaBin}(10, 8, 14)$. Continuing the code above:
>
> ```python
> post_pred = stats.betabinom(10, 8, 14)        # posterior Beta(8, 14), 10 new reads
> plug_in = stats.binom(10, 8 / 22)
> print(f"P(K >= 5): {post_pred.sf(4):.4f} vs {plug_in.sf(4):.4f}; variance {post_pred.var():.3f} vs {plug_in.var():.3f}")
> # P(K >= 5): 0.3077 vs 0.2792; variance 3.220 vs 2.314
> ```
>
> Same mean, but the beta-binomial puts more mass in the tails (variance 3.22 against 2.31) because 20 reads leave $p$ uncertain. Plugging in a point estimate understates how surprising future data can be.

> [!question] Exercise 4 (L3, Python)
> A somatic variant is covered by 25 reads in each of 8 biopsies of one tumour, with variant read counts 9, 4, 12, 3, 7, 14, 6, 10 (invented). Estimate $m$ and $\rho$ by the method of moments ([[Method of Moments]]) and interpret.

> [!success]- Solution
> With equal depth, $\operatorname{Var}(K) = n\,m(1-m)[1 + (n-1)\rho]$, so $\hat\rho = (s^2 / [n\hat m(1-\hat m)] - 1)/(n - 1)$.
>
> ```python
> k_eq = [9, 4, 12, 3, 7, 14, 6, 10]           # variant reads out of 25 at one somatic site, 8 biopsies (invented)
> n_eq = 25
> mbar = sum(k_eq) / (len(k_eq) * n_eq)
> s2 = sum((x - n_eq * mbar) ** 2 for x in k_eq) / (len(k_eq) - 1)
> infl = s2 / (n_eq * mbar * (1 - mbar))
> rho_mom = (infl - 1) / (n_eq - 1)
> print(f"mean fraction {mbar:.4f}, sample variance {s2:.3f}, binomial variance {n_eq * mbar * (1 - mbar):.3f}, inflation {infl:.3f}, rho {rho_mom:.4f}")
> # mean fraction 0.3250, sample variance 14.696, binomial variance 5.484, inflation 2.680, rho 0.0700
> ```
>
> The counts vary 2.7 times more than one shared fraction allows: the variant fraction differs between biopsies, as expected if the variant is subclonal and the subclone is unevenly spread in the tumour. With 8 units the estimate of $\rho$ is itself very uncertain, which is why methods share it across sites.[^feng]

> [!question] Exercise 5 (L3)
> A methylation study can afford 300 reads per CpG per group. With $m = 0.7$ and $\rho = 0.05$, compare the standard error of the group's mean level for 3 replicates × 100 reads, 6 × 50 and 12 × 25.

> [!success]- Solution
> The mean of $r$ replicate fractions at depth $n$ has variance $m(1-m)[1 + (n-1)\rho]/(nr)$. With $nr = 300$: $0.21 \times 5.95/300$, $0.21 \times 3.45/300$ and $0.21 \times 2.2/300$, i.e. SE 0.0645, 0.0491 and 0.0392. For the same sequencing budget, 12 shallow replicates estimate the level 1.6 times more precisely than 3 deep ones (in practice, library costs per replicate limit how far this goes).

> [!question] Exercise 6 (L3)
> In the Balding-Nichols model ([[Beta Distribution]]), a subpopulation's allele frequency is $\mathrm{Beta}\big(\bar p\,\tfrac{1-F}{F}, (1-\bar p)\,\tfrac{1-F}{F}\big)$. Show that the count of the allele among $2N$ sampled chromosomes is beta-binomial with $\rho = F$, and compare its SD with the binomial for $2N = 100$, $\bar p = 0.3$, $F = 0.05$.

> [!success]- Solution
> $\kappa = a + b = (1-F)/F$, so $\rho = 1/(\kappa + 1) = 1/(1/F) = F$: the fixation index is the correlation between two chromosomes drawn from the same subpopulation ([[Allele Frequency]]). Variance $100 \times 0.21 \times (1 + 99 \times 0.05) = 124.95$ (SD 11.2) against 21 (SD 4.6): ignoring population structure makes allele counts look far more predictable than they are.

## Mastery checklist

- [ ] 1 Recognized: I can state the two levels of the model, write the beta-binomial PMF and say when it reduces to a binomial.
- [ ] 2 Understood: I can explain $\rho$ as the correlation of reads within a unit, derive the variance inflation $1 + (n-1)\rho$, and explain why depth does not replace replicates.
- [ ] 3 Practiced: I can compute the PMF in log space, fit $(m, \rho)$ by moments and by maximum likelihood, and compute posterior predictions in Python.
- [ ] 4 Applied: on real bisulfite or variant read counts, I tested for overdispersion across replicates and reported intervals that account for it.
- [ ] 5 Explained: I can teach how the same distribution serves as a Bayesian predictive and as a model of overdispersion, its link to the negative binomial and to empirical Bayes shrinkage, and how methylation and subclonal-variant callers use it.

## References

[^blitz8]: [[Introduction to Probability (Blitzstein)]], 2nd ed., ch. 8 "Transformations" (beta-binomial conjugacy, the beta function).
[^1805]: [[MIT 18.05 - Introduction to Probability and Statistics]], Spring 2022, class 15 "Beta Distributions, Conjugate Priors; Choosing Priors" and Reading 15 "Conjugate Priors: Beta and Normal".
[^gelman]: [[Bayesian Data Analysis (Gelman)]], 3rd ed., binomial data with a beta prior, and hierarchical models (the binomial-beta model of rat tumour rates across experiments).
[^feng]: [[Feng 2014 - A Bayesian Hierarchical Model to Detect Differentially Methylated Loci]], *Nucleic Acids Research* 42(8):e69: beta layer for biological variation between replicates, binomial layer for sequencing, information shared across CpG sites, Wald test, the DSS package.
[^gerstung]: [[Gerstung 2012 - Reliable Detection of Subclonal Single-Nucleotide Variants in Tumour Cell Populations]], *Nature Communications* 3:811: the deepSNV beta-binomial model separating sequencing errors from subclonal variants, detection down to about 1 in 10,000 alleles.
