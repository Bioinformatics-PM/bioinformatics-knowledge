---
aliases:
  - MAP
  - MAP Estimate
  - MAP Estimation
  - Posterior Mode
  - Penalized Maximum Likelihood
  - Estimation du maximum a posteriori
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Posterior Distribution]]"
  - "[[Prior Distribution]]"
  - "[[Maximum Likelihood Estimation]]"
  - "[[Likelihood Function]]"
  - "[[Conjugate Prior]]"
  - "[[Beta Distribution]]"
related:
  - "[[Estimator]]"
  - "[[Credible Interval]]"
  - "[[Beta-Binomial Model]]"
  - "[[Multinomial Distribution]]"
  - "[[Dirichlet Distribution]]"
  - "[[Position Weight Matrix]]"
  - "[[Sequence Logo]]"
  - "[[Profile Hidden Markov Model]]"
  - "[[Viterbi Algorithm]]"
  - "[[Regularization]]"
  - "[[Ridge Regression]]"
  - "[[Lasso]]"
  - "[[Empirical Bayes]]"
  - "[[Genotype Likelihood]]"
  - "[[Kullback-Leibler Divergence]]"
  - "[[Optimization]]"
projects: []
sources:
  - "[[Bayesian Data Analysis (Gelman)]]"
  - "[[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]]"
  - "[[MIT 18.05 - Introduction to Probability and Statistics]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]]"
---

# Maximum A Posteriori Estimation

> [!abstract]
> The maximum a posteriori (MAP) estimate is the most probable parameter value after seeing the data: the peak of the posterior, found by maximizing the log-likelihood plus the log-prior. The prior acts as a penalty that keeps estimates sensible when data are scarce, which is exactly what pseudocounts do in a position weight matrix.

## Definition

Given data $x$, a likelihood $p(x \mid \theta)$ and a prior $\pi(\theta)$, the **MAP estimate** is the mode of the [[Posterior Distribution]]:[^gelman][^6041]

$$\hat\theta_{\text{MAP}} = \arg\max_\theta \pi(\theta \mid x) = \arg\max_\theta \big[\log p(x \mid \theta) + \log \pi(\theta)\big].$$

> [!tip] In plain words
> Draw the posterior curve and take the value under its highest point: "arg max" means "the value that gives the largest result". Taking logs does not move the peak, and it turns the product likelihood × prior into a sum.

The evidence $p(x)$ in [[Bayes' Theorem]] does not depend on $\theta$, so it plays no role: no integral is needed, only an optimization.

## Why it matters

- **Pseudocounts.** A motif profile estimated from a handful of aligned sites gives probability 0 to every base never observed at a position, and a log-odds score of $-\infty$ to any new site containing it. Adding pseudocounts to the counts before normalizing, as profile and motif methods do, is a Dirichlet-prior estimate: a MAP estimate, or equivalently a posterior mean ([[Position Weight Matrix]], [[Profile Hidden Markov Model]]).[^durbin5][^durbin11]
- **Shrunken dispersions in RNA-seq.** DESeq2 fits a trend of dispersion against mean expression, uses it as the prior mean, and takes the MAP as each gene's final dispersion; shrinkage weakens as replicates increase.[^love]
- **Regularized regression.** Ridge regression and the lasso are MAP estimates under normal and Laplace priors on the coefficients, the basis of stable models with more genes or markers than samples ([[Ridge Regression]], [[Lasso]], [[Regularization]]).[^isl]
- **Discrete decisions.** Picking the genotype, or the hidden-state path of an HMM, with the highest posterior probability is a MAP decision; the [[Viterbi Algorithm]] computes the most probable path.[^durbin3]

## Core (L2)

### Likelihood plus prior

Compared with [[Maximum Likelihood Estimation]], MAP adds one term:

$$\underbrace{\log \pi(\theta \mid x)}_{\text{maximized by MAP}} = \underbrace{\log p(x \mid \theta)}_{\text{maximized by MLE}} + \underbrace{\log \pi(\theta)}_{\text{penalty}} + \text{const}.$$

> [!tip] In plain words
> Each value of $\theta$ gets a score in two parts: how well it explains the data, and how plausible it was beforehand. MLE looks at the first part only. The constant is the same for all values, so it does not change the winner.

- With a **flat prior**, the penalty is constant and MAP = MLE (on that parameterization).
- With an **informative prior**, values the prior finds implausible are penalized; the estimate moves from the MLE toward the prior mode, more so when the data are few. As data accumulate, the log-likelihood grows with $n$ while the log-prior stays fixed, and MAP approaches the MLE.

### A proportion with a beta prior

With $k$ successes in $n$ trials and a $\mathrm{Beta}(a, b)$ prior, the posterior is $\mathrm{Beta}(a + k, b + n - k)$ ([[Conjugate Prior]]),[^1805] and its mode gives (for $a + k > 1$ and $b + n - k > 1$):

$$\hat p_{\text{MLE}} = \frac{k}{n}, \qquad \hat p_{\text{MAP}} = \frac{k + a - 1}{n + a + b - 2}, \qquad E[p \mid k] = \frac{k + a}{n + a + b}.$$

> [!tip] In plain words
> The prior acts like imaginary trials added to the real ones. With 3 successes in 4 trials and $a = b = 2$, the MLE is 3/4 = 0.75, the MAP is 4/6, about 0.67, and the posterior mean is 5/8 = 0.625.

![[map-likelihood-prior-posterior.svg]]

With 2 alternative alleles among 10 chromosomes and a $\mathrm{Beta}(4, 4)$ prior (illustrative), the MLE is 0.20, the MAP 0.3125 and the posterior mean 0.333. MAP adds $a - 1$ pseudo-successes and $b - 1$ pseudo-failures; the posterior mean adds $a$ and $b$.

### Pseudocounts are a Dirichlet prior

For a position of a motif, let $c_x$ be the count of base $x \in \{A, C, G, T\}$ among $N$ aligned sites. With a [[Dirichlet Distribution]] prior of parameters $\alpha_x$ on the four probabilities $\theta_x$ (the multivariate beta), the posterior is Dirichlet($c_x + \alpha_x$) and[^durbin11]

$$\hat\theta_x^{\text{MAP}} = \frac{c_x + \alpha_x - 1}{N + \sum_y \alpha_y - 4}, \qquad E[\theta_x \mid c] = \frac{c_x + \alpha_x}{N + \sum_y \alpha_y}.$$

> [!tip] In plain words
> Add imaginary sightings of each base to the real counts, then divide by the new total: a base never seen can keep a small chance. With 8 sites, a count of 0 and every $\alpha_x = 2$, the MAP is 1/12 and the mean 2/16.

Adding a pseudocount $\beta_x$ to each count, $\hat\theta_x = (c_x + \beta_x)/(N + \sum_y \beta_y)$, is therefore the MAP under Dirichlet($\beta_x + 1$) and the posterior mean under Dirichlet($\beta_x$). Laplace's rule (add 1 to every count) is the MAP under Dirichlet(2, 2, 2, 2) and the posterior mean under the uniform Dirichlet(1, 1, 1, 1).[^durbin5] Pseudocounts can also be proportional to the background composition, $\beta_x = A\,q_x$, so that an unseen base defaults to its genomic frequency (Exercise 3). The total pseudocount weighs like that many extra sites: with $N = 8$ sites, 4 pseudocounts are half as much evidence as the data.

## Advanced (L3)

### Penalized likelihood and regularization

In linear regression $y_i = x_i^\top \beta + \varepsilon_i$ with $\varepsilon_i \sim \mathcal N(0, \sigma^2)$, independent priors $\beta_j \sim \mathcal N(0, \tau^2)$ give

$$-\log \pi(\beta \mid y) = \frac{1}{2\sigma^2}\Big[\sum_i (y_i - x_i^\top\beta)^2 + \lambda \sum_j \beta_j^2\Big] + \text{const}, \qquad \lambda = \frac{\sigma^2}{\tau^2},$$

so the MAP is the ridge estimate; a Laplace (double-exponential) prior gives the $L_1$ penalty of the lasso, whose mode sets some coefficients exactly to zero.[^isl] A tighter prior (small $\tau$) means a larger penalty (Exercise 5). DESeq2's dispersion step follows the same logic with a prior whose centre is estimated from all genes, an [[Empirical Bayes]] MAP.[^love]

> [!tip] In plain words
> Two things are kept small at once: the squared gaps between data and predictions, and the size of the coefficients. $\lambda$ sets the balance: near zero, only the data count; when it is large, the coefficients are pulled toward 0.

### What the mode does not do

- **It is not invariant to reparameterization.** If $\eta = g(\theta)$, the posterior density of $\eta$ is $\pi(g^{-1}(\eta) \mid x)\,\big|\tfrac{dg^{-1}}{d\eta}\big|$; the Jacobian moves the mode, so the MAP of $\log \theta$ is not $\log$ of the MAP of $\theta$ (Exercise 6). The MLE has no Jacobian and is invariant: MAP inherits a dependence on the scale on which the prior is written.
- **It carries no uncertainty.** A MAP estimate should come with a [[Credible Interval]]. A cheap one is the normal (Laplace) approximation centred at the mode, with variance the inverse of minus the second derivative of the log-posterior there;[^gelman] for $\mathrm{Beta}(8, 14)$ it gives an SD of 0.107 against the exact 0.100 (code below).
- **It can sit on a boundary.** A prior with $a \le 1$ (or data with $k = 0$ and $a = 1$) puts the mode at 0, however much mass lies above it (Exercise 1); the posterior mean or median is then more representative.

### Which point estimate?

Each summary of a posterior minimizes an expected loss. For a discrete parameter (a genotype, a state path), the probability of choosing wrong is $1 - \pi(\hat\theta \mid x)$, minimized by the MAP.[^6041] For a continuous parameter the posterior mean minimizes the expected squared error, $E[(\theta - a)^2 \mid x]$ being smallest at $a = E[\theta \mid x]$, and the posterior median minimizes the expected absolute error ([[Estimator]]). MAP is the convenient choice when the posterior is only known up to a constant and optimization is easier than integration, as in high-dimensional models.

## Mathematical representation

**Beta prior.** Setting the derivative of $(k + a - 1)\log p + (n - k + b - 1)\log(1-p)$ to zero gives $\frac{k + a - 1}{p} = \frac{n - k + b - 1}{1 - p}$, hence $\hat p_{\text{MAP}} = \frac{k + a - 1}{n + a + b - 2}$; the second derivative is negative when both exponents are positive.

**Dirichlet prior.** Maximize $\sum_x (c_x + \alpha_x - 1)\log\theta_x$ subject to $\sum_x \theta_x = 1$. With a Lagrange multiplier $\lambda$: $(c_x + \alpha_x - 1)/\theta_x = \lambda$, and summing over $x$ gives $\lambda = N + \sum_y \alpha_y - K$ for an alphabet of $K$ letters, hence $\hat\theta_x = (c_x + \alpha_x - 1)/(N + \sum_y \alpha_y - K)$ (all $c_x + \alpha_x > 1$).

**Laplace prior.** $\pi(\beta_j) \propto e^{-|\beta_j|/s}$ adds $\sum_j |\beta_j|/s$ to $-\log\pi(\beta \mid y)$; multiplying by $2\sigma^2$ gives the lasso objective with $\lambda = 2\sigma^2/s$.

**Normal approximation at the mode.** With $I(\hat\theta) = -\frac{d^2}{d\theta^2}\log\pi(\theta \mid x)\big|_{\hat\theta_{\text{MAP}}}$, $\pi(\theta \mid x) \approx \mathcal N\big(\hat\theta_{\text{MAP}}, I(\hat\theta)^{-1}\big)$. For the beta posterior $\mathrm{Beta}(a', b')$, $I = \frac{a'-1}{p^2} + \frac{b'-1}{(1-p)^2}$ at $p = \hat p_{\text{MAP}}$.

## Computational representation

Closed forms exist for conjugate models; in general the log-posterior is maximized numerically, here by golden-section search on an interval ([[Optimization]]).

```python
import math


def golden_max(f, lo: float, hi: float, tol: float = 1e-10) -> float:
    """Maximize a unimodal function on [lo, hi] by golden-section search."""
    r = (math.sqrt(5) - 1) / 2
    x1, x2 = hi - r * (hi - lo), lo + r * (hi - lo)
    f1, f2 = f(x1), f(x2)
    while hi - lo > tol:
        if f1 < f2:                                  # the maximum lies in [x1, hi]
            lo, x1, f1 = x1, x2, f2
            x2 = lo + r * (hi - lo)
            f2 = f(x2)
        else:                                        # the maximum lies in [lo, x2]
            hi, x2, f2 = x2, x1, f1
            x1 = hi - r * (hi - lo)
            f1 = f(x1)
    return (lo + hi) / 2


def log_posterior(p: float, k: int, n: int, a: float, b: float) -> float:
    """log-likelihood of k successes in n trials + log Beta(a, b) prior, up to a constant."""
    return (k + a - 1) * math.log(p) + (n - k + b - 1) * math.log(1 - p)


k, n, a, b = 2, 10, 4, 4          # 2 alternative alleles in 10 chromosomes, Beta(4, 4) prior (illustrative)
mle = k / n
map_closed = (k + a - 1) / (n + a + b - 2)
map_numeric = golden_max(lambda p: log_posterior(p, k, n, a, b), 1e-9, 1 - 1e-9)
post_mean = (k + a) / (n + a + b)
print(f"MLE {mle:.4f} | MAP closed form {map_closed:.4f}, numerical {map_numeric:.4f} | posterior mean {post_mean:.4f}")

# Laplace (normal) approximation at the mode, for the Beta(8, 14) posterior of 7/20 reads with a flat prior
a1, b1 = 1 + 7, 1 + 13
mode = (a1 - 1) / (a1 + b1 - 2)
curv = (a1 - 1) / mode**2 + (b1 - 1) / (1 - mode) ** 2            # minus the second derivative of the log-posterior
exact_sd = math.sqrt(a1 * b1 / ((a1 + b1) ** 2 * (a1 + b1 + 1)))
print(f"Beta(8, 14): mode {mode:.4f}, Laplace SD {1 / math.sqrt(curv):.4f}, exact SD {exact_sd:.4f}")
```

```text
MLE 0.2000 | MAP closed form 0.3125, numerical 0.3125 | posterior mean 0.3333
Beta(8, 14): mode 0.3500, Laplace SD 0.1067, exact SD 0.1003
```

The numerical optimum matches the closed form. The normal approximation at the mode overstates the SD by 6 % here; it improves as data accumulate.

## Worked example

> [!example] Pseudocounts in a motif profile (invented sites)
> Eight aligned sites of a binding motif (invented, -10-box-like): `TATAAT`, `TATAAT`, `TACAAT`, `TATACT`, `GATAAT`, `TATGAT`, `TATAAT`, `TAAAAT`. Counts per position:
>
> | Base | 1 | 2 | 3 | 4 | 5 | 6 |
> |---|---:|---:|---:|---:|---:|---:|
> | A | 0 | 8 | 1 | 7 | 7 | 0 |
> | C | 0 | 0 | 1 | 0 | 1 | 0 |
> | G | 1 | 0 | 0 | 1 | 0 | 0 |
> | T | 7 | 0 | 6 | 0 | 0 | 8 |
>
> Continuing the code above, build the profile with a pseudocount $\beta$ per base (MAP under Dirichlet($\beta + 1$)) and score sites by the log-odds against a uniform background:
>
> ```python
> BASES = "ACGT"
> sites = ["TATAAT", "TATAAT", "TACAAT", "TATACT", "GATAAT", "TATGAT", "TATAAT", "TAAAAT"]   # invented aligned sites
>
>
> def profile(sites: list[str], pseudocount: float) -> list[dict[str, float]]:
>     """Column probabilities (count + pseudocount) / (N + 4 pseudocount): the MAP under Dirichlet(pseudocount + 1)."""
>     N = len(sites)
>     cols = []
>     for j in range(len(sites[0])):
>         counts = {x: sum(s[j] == x for s in sites) for x in BASES}
>         cols.append({x: (counts[x] + pseudocount) / (N + 4 * pseudocount) for x in BASES})
>     return cols
>
>
> def log_odds_score(site: str, cols: list[dict[str, float]], background: float = 0.25) -> float:
>     """Sum over positions of log2(P(base | motif) / P(base | background))."""
>     return sum(math.log2(col[x] / background) if col[x] > 0 else -math.inf for x, col in zip(site, cols))
>
>
> for beta in (0, 0.25, 1):
>     cols = profile(sites, beta)
>     print(f"pseudocount {beta}: column 5 " + " ".join(f"{x}={cols[4][x]:.3f}" for x in BASES)
>           + f" | score TATAAT {log_odds_score('TATAAT', cols):.2f} | score TATATT {log_odds_score('TATATT', cols):.2f} | score GGCGCC {log_odds_score('GGCGCC', cols):.2f}")
> ```
>
> ```text
> pseudocount 0: column 5 A=0.875 C=0.125 G=0.000 T=0.000 | score TATAAT 11.01 | score TATATT -inf | score GGCGCC -inf
> pseudocount 0.25: column 5 A=0.806 C=0.139 G=0.028 T=0.028 | score TATAAT 10.29 | score TATATT 5.43 | score GGCGCC -9.73
> pseudocount 1: column 5 A=0.667 C=0.167 G=0.083 T=0.083 | score TATAAT 8.64 | score TATATT 5.64 | score GGCGCC -5.51
> ```
>
> 1. **MLE (pseudocount 0).** `TATATT` differs from the consensus at one position only, yet scores $-\infty$, exactly like the unrelated `GGCGCC`: a single base unseen in 8 sites vetoes the whole site.
> 2. **MAP.** With pseudocount 0.25 (Dirichlet(1.25) prior), `TATATT` scores 5.43 bits, close to the consensus and far above `GGCGCC` (-9.73): the ranking now reflects similarity.
> 3. **Prior strength.** With pseudocount 1 (Laplace, 4 pseudo-sites for 8 real ones) the consensus drops from 11.0 to 8.6 bits: the profile is flattened toward the background. The total pseudocount is a bias-variance choice, small enough to keep the motif's information and large enough to avoid zeros ([[Sequence Logo]], [[Kullback-Leibler Divergence]]).

## Common misconceptions

> [!warning] "MAP is Bayesian inference"
> MAP keeps one point of the posterior and discards its spread. Two posteriors with the same mode can have very different credible intervals; report one ([[Credible Interval]]).

> [!warning] "Pseudocounts are an arbitrary hack"
> They are the MAP (or posterior mean) under a Dirichlet prior, and their size is a statement about prior strength in units of sites. Which interpretation holds matters: adding 1 to each count is the posterior mean under a uniform prior, but the MAP under Dirichlet(2, 2, 2, 2).[^durbin5]

> [!warning] "MAP and MLE coincide whenever the prior is flat"
> Only on the scale where the prior is flat. A prior flat on $p$ is not flat on $\log p$ or $\operatorname{logit} p$, and the posterior mode moves with the scale (Exercise 6).

> [!warning] "The posterior mode is the most typical value"
> For skewed or boundary posteriors the mode can be unrepresentative: with $\mathrm{Beta}(1, 21)$ the mode is 0 while the posterior mean is 0.045 (Exercise 1).

## Exercises

> [!question] Exercise 1 (L2)
> A rare variant has 0 alternative reads out of 12. Give the MLE, the MAP and the posterior mean of its fraction under the priors $\mathrm{Beta}(1, 1)$, $\mathrm{Beta}(2, 2)$ and $\mathrm{Beta}(1, 9)$.

> [!success]- Solution
> MLE $0/12 = 0$ in all cases. $\mathrm{Beta}(1, 1)$: posterior $\mathrm{Beta}(1, 13)$, MAP 0 (= MLE, flat prior), mean $1/14 = 0.0714$. $\mathrm{Beta}(2, 2)$: posterior $\mathrm{Beta}(2, 14)$, MAP $1/14 = 0.0714$ (one pseudo-success, one pseudo-failure), mean $2/16 = 0.125$. $\mathrm{Beta}(1, 9)$: posterior $\mathrm{Beta}(1, 21)$, whose density decreases from 0, so the MAP is 0 even though the prior mean is 0.1; the posterior mean is $1/22 = 0.0455$. The mode ignores where the mass lies.

> [!question] Exercise 2 (L2)
> At position 5 of the worked example, the counts are A 7, C 1, G 0, T 0. Compute the probabilities with Laplace's rule and say which Dirichlet prior makes them a MAP estimate, and which makes them a posterior mean.

> [!success]- Solution
> $(c_x + 1)/(8 + 4)$: A $8/12 = 0.667$, C $2/12 = 0.167$, G and T $1/12 = 0.083$, as printed by the code. MAP under Dirichlet(2, 2, 2, 2) (since $\alpha_x - 1 = 1$), posterior mean under Dirichlet(1, 1, 1, 1).

> [!question] Exercise 3 (L2)
> The motif comes from an AT-rich genome with background $q = (0.3, 0.2, 0.2, 0.3)$ for A, C, G, T. Use background-proportional pseudocounts $\beta_x = A q_x$ with total $A = 2$ at position 5. Which Dirichlet prior is this a MAP under?

> [!success]- Solution
> $\hat\theta_x = (c_x + 2q_x)/(8 + 2)$: A $(7 + 0.6)/10 = 0.76$, C $(1 + 0.4)/10 = 0.14$, G $0.4/10 = 0.04$, T $0.6/10 = 0.06$. It is the MAP under Dirichlet($2q_x + 1$) = Dirichlet(1.6, 1.4, 1.4, 1.6), and the posterior mean under Dirichlet(0.6, 0.4, 0.4, 0.6). Unseen bases get probabilities in proportion to their genomic frequency.

> [!question] Exercise 4 (L3, Python)
> A site has 8 reads. Prior genotype probabilities (illustrative): RR 0.998, RA 0.0015, AA 0.0005; per-read error 0.01, so an alternative read has probability 0.01, 0.5 and 0.99 under RR, RA and AA. Compare the MLE and the MAP genotype for 3, 2 and 1 alternative reads ([[Genotype Likelihood]]).

> [!success]- Solution
> ```python
> prior = {"RR": 0.998, "RA": 0.0015, "AA": 0.0005}       # illustrative
> err, depth = 0.01, 8
> for alt in (3, 2, 1):
>     lik = {g: math.comb(depth, alt) * q**alt * (1 - q) ** (depth - alt) for g, q in (("RR", err), ("RA", 0.5), ("AA", 1 - err))}
>     ev = sum(prior[g] * lik[g] for g in prior)
>     print(f"alt={alt}", {g: round(prior[g] * lik[g] / ev, 4) for g in prior}, "MLE", max(lik, key=lik.get))
> # alt=3 {'RR': 0.1394, 'RA': 0.8606, 'AA': 0.0} MLE RA
> # alt=2 {'RR': 0.9413, 'RA': 0.0587, 'AA': 0.0} MLE RA
> # alt=1 {'RR': 0.9994, 'RA': 0.0006, 'AA': 0.0} MLE RR
> ```
>
> With 3 alternative reads, MLE and MAP agree on RA (posterior 0.86). With 2, the MLE is still RA but the MAP is RR (0.94): a likelihood ratio of about 42 for RA cannot overcome prior odds of 665 for RR. The MAP minimizes the probability of a wrong call under this prior, which is only as good as the prior itself.

> [!question] Exercise 5 (L3)
> One-predictor regression through the origin with invented data $x = (0.5, -1.2, 0.3, 1.8, -0.7)$, $y = (0.9, -1.0, 0.1, 2.6, -0.2)$, errors $\mathcal N(0, \sigma^2)$ and prior $\beta \sim \mathcal N(0, \tau^2)$. Derive the MAP and compute it for $\lambda = \sigma^2/\tau^2 = 0$, 1 and 5.

> [!success]- Solution
> Minimizing $\sum_i (y_i - \beta x_i)^2 + \lambda\beta^2$ gives $\hat\beta = \frac{\sum x_i y_i}{\sum x_i^2 + \lambda}$. Here $\sum x_i^2 = 5.51$ and $\sum x_i y_i = 6.5$: $\hat\beta = 1.180$ (MLE), 0.998 and 0.618. A tighter prior (smaller $\tau$, larger $\lambda$) shrinks the coefficient toward 0: ridge regression is a MAP estimate.[^isl]

> [!question] Exercise 6 (L3, Python)
> The posterior of an allele fraction is $\mathrm{Beta}(8, 14)$. Find the mode of the posterior density of $\eta = \operatorname{logit} p = \log\frac{p}{1-p}$ and compare, on the $p$ scale, with the mode of $p$. Which estimator would not move?

> [!success]- Solution
> $dp/d\eta = p(1-p)$, so the density of $\eta$ is proportional to $p^7(1-p)^{13} \cdot p(1-p) = p^8(1-p)^{14}$, maximized at $p = 8/22 = 0.364$, against $7/20 = 0.35$ for the mode of $p$. Continuing the code above:
>
> ```python
> eta_mode = golden_max(lambda e: a1 * math.log(1 / (1 + math.exp(-e))) + b1 * math.log(1 - 1 / (1 + math.exp(-e))), -10, 10)
> print(f"mode on the logit scale -> p = {1 / (1 + math.exp(-eta_mode)):.4f} (8/22 = {8 / 22:.4f}); mode on the p scale {mode:.4f}")
> # mode on the logit scale -> p = 0.3636 (8/22 = 0.3636); mode on the p scale 0.3500
> ```
>
> The MAP depends on the parameterization through the Jacobian. The MLE (and the posterior median, since quantiles transform) would not move.

## Mastery checklist

- [ ] 1 Recognized: I can define the MAP estimate as the posterior mode and write it as log-likelihood plus log-prior.
- [ ] 2 Understood: I can explain when MAP equals the MLE, why the prior acts as a penalty, and why pseudocounts are a Dirichlet-prior estimate.
- [ ] 3 Practiced: I can derive the MAP for beta and Dirichlet priors, compute it numerically, and build a pseudocount profile in Python.
- [ ] 4 Applied: I built a position weight matrix from real binding sites with chosen pseudocounts and checked how they change the scores of near-consensus sites.
- [ ] 5 Explained: I can teach the links between MAP, ridge, lasso and empirical Bayes shrinkage, and the limits of MAP: no uncertainty, boundary modes, dependence on parameterization.

## References

[^gelman]: [[Bayesian Data Analysis (Gelman)]], 3rd ed., posterior summaries (the posterior mode) and the normal approximation to the posterior distribution centred at the mode.
[^6041]: [[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]], inference part (Bayesian statistical inference: the MAP rule and its probability of error, point estimates from the posterior).
[^1805]: [[MIT 18.05 - Introduction to Probability and Statistics]], Spring 2022, class 15 "Beta Distributions, Conjugate Priors; Choosing Priors" and Reading 15 "Conjugate Priors: Beta and Normal".
[^durbin3]: [[Biological Sequence Analysis (Durbin)]], ch. 3 "Markov chains and hidden Markov models" (the Viterbi algorithm for the most probable state path).
[^durbin5]: [[Biological Sequence Analysis (Durbin)]], ch. 5 "Profile HMMs for sequence families" (estimating emission probabilities from counts with pseudocounts and Dirichlet priors).
[^durbin11]: [[Biological Sequence Analysis (Durbin)]], ch. 11 "Background on probability" (the Dirichlet distribution and the estimation of probabilities from counts).
[^isl]: [[An Introduction to Statistical Learning (James)]], shrinkage methods: ridge regression and the lasso, and their Bayesian interpretation as posterior modes under normal and Laplace priors.
[^love]: [[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]], *Genome Biology* 15:550: dispersion trend used as prior mean, maximum a posteriori dispersion estimates, shrinkage that weakens with more samples, shrunken fold changes.
