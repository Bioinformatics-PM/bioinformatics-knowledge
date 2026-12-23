---
aliases:
  - Conjugate Family
  - Conjugacy
  - Natural Conjugate Prior
  - Loi a priori conjuguée
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Prior Distribution]]"
  - "[[Posterior Distribution]]"
  - "[[Beta Distribution]]"
  - "[[Gamma Distribution]]"
  - "[[Normal Distribution]]"
  - "[[Poisson Distribution]]"
  - "[[Binomial Distribution]]"
related:
  - "[[Beta-Binomial Model]]"
  - "[[Negative Binomial Distribution]]"
  - "[[Dirichlet Distribution]]"
  - "[[Posterior Predictive Distribution]]"
  - "[[Empirical Bayes]]"
  - "[[Gibbs Sampling]]"
  - "[[Overdispersion]]"
  - "[[Differential Expression Analysis]]"
  - "[[Mixture Model]]"
projects: []
sources:
  - "[[MIT 18.05 - Introduction to Probability and Statistics]]"
  - "[[Bayesian Data Analysis (Gelman)]]"
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[Modern Statistics for Modern Biology (Holmes)]]"
  - "[[Robinson 2010 - edgeR - A Bioconductor Package for Differential Expression Analysis of Digital Gene Expression Data]]"
  - "[[Anders 2010 - Differential Expression Analysis for Sequence Count Data]]"
  - "[[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]]"
---

# Conjugate Prior

> [!abstract]
> A conjugate prior is a family of priors that a given likelihood maps back into itself: the posterior has the same form as the prior, and Bayesian updating reduces to adding the data's counts to the prior's "pseudo-counts". Beta-binomial, gamma-Poisson and normal-normal are the three workhorses, and the gamma-Poisson pair is exactly where the negative binomial model of RNA-seq counts comes from.

## Definition

A family $\mathcal{F}$ of distributions is **conjugate** to a sampling model $f(x \mid \theta)$ if, for every prior $\pi \in \mathcal{F}$ and every data set $x$, the posterior $\pi(\theta \mid x)$ is also in $\mathcal{F}$. Updating then only changes the family's parameters (the hyperparameters), in closed form.[^gelman][^1805]

## Why it matters

- **Instant updates at genome scale.** Closed-form posteriors for millions of sites or genes need no grid and no sampling: an allele fraction from read counts is a Beta, a mutation rate from counts is a Gamma ([[Beta Distribution]], [[Gamma Distribution]]).
- **Interpretable priors.** Hyperparameters read as pseudo-observations, which makes the strength of a prior explicit and comparable to the data ([[Prior Distribution]]).
- **Closed-form marginal likelihoods.** Integrating the parameter out of a conjugate pair gives a named distribution: the beta-binomial for read counts with variable allele fractions ([[Beta-Binomial Model]]), the negative binomial for RNA-seq counts with variable expression ([[Negative Binomial Distribution]]). DESeq, DESeq2 and edgeR model gene counts with negative binomial distributions.[^anders][^love][^robinson]
- **Building blocks.** Shrinkage estimators ([[Empirical Bayes]]) and samplers that update one parameter at a time from its full conditional ([[Gibbs Sampling]]) rely on conjugate pieces.

## Core (L2)

### The three classic pairs

| Data model | Parameter | Conjugate prior | Posterior | Prior predictive of the data |
|---|---|---|---|---|
| $k$ successes in $n$ trials, $\mathrm{Bin}(n, p)$ | $p$ | $\mathrm{Beta}(a, b)$ | $\mathrm{Beta}(a + k,\; b + n - k)$ | beta-binomial |
| Counts $x_i \sim \mathrm{Poisson}(t_i\lambda)$, exposures $t_i$ | $\lambda$ | $\mathrm{Gamma}(\alpha, \beta)$, rate $\beta$ | $\mathrm{Gamma}(\alpha + \sum x_i,\; \beta + \sum t_i)$ | negative binomial |
| $x_i \sim \mathcal{N}(\mu, \sigma^2)$, $\sigma$ known | $\mu$ | $\mathcal{N}(m_0, \tau_0^2)$ | $\mathcal{N}(m_n, \tau_n^2)$, precisions add | $\mathcal{N}(m_0, \tau_0^2 + \sigma^2)$ |
| Category counts, multinomial | $(p_1, \dots, p_K)$ | Dirichlet$(\alpha_1, \dots, \alpha_K)$ | Dirichlet$(\alpha_j + n_j)$ | Dirichlet-multinomial |

The first three are taught in MIT 18.05 and in BDA3; the Dirichlet-multinomial generalizes the first to more than two categories ([[Dirichlet Distribution]], L3).[^1805-15][^gelman][^blitz]

**Pseudo-observations.** In each pair the hyperparameters play the role of data already seen: $\mathrm{Beta}(a, b)$ is $a$ successes and $b$ failures; $\mathrm{Gamma}(\alpha, \beta)$ is $\alpha$ events in an exposure $\beta$; $\mathcal{N}(m_0, \tau_0^2)$ is worth $\sigma^2/\tau_0^2$ observations at value $m_0$. Each posterior mean is therefore a weighted average of the prior mean and the data estimate, weighted by prior and data "sample sizes".

**Order does not matter.** Updating with one batch of data, then another, adds the same totals as updating with both at once: the posterior depends on the data only through a few sums (the sufficient statistics).

### Beta-binomial, in one line

$\mathrm{Beta}(a, b)$ plus $k$ successes in $n$ trials gives $\mathrm{Beta}(a + k, b + n - k)$, with posterior mean $\frac{a + k}{a + b + n}$. Derivation, bio examples (allele fractions from reads) and pitfalls are in [[Beta Distribution#Core (L2)]]; the distribution of $k$ once $p$ is integrated out is the [[Beta-Binomial Model]].

### Gamma-Poisson

With $\lambda \sim \mathrm{Gamma}(\alpha, \beta)$ (shape $\alpha$, rate $\beta$) and counts $x_i \sim \mathrm{Poisson}(t_i\lambda)$ ([[Poisson Distribution]]),

$$\pi(\lambda \mid x) \propto \underbrace{\lambda^{\alpha - 1}e^{-\beta\lambda}}_{\text{prior}} \prod_i \underbrace{(t_i\lambda)^{x_i}e^{-t_i\lambda}}_{\text{likelihood}} \propto \lambda^{\alpha + \sum x_i - 1}\,e^{-(\beta + \sum t_i)\lambda},$$

the kernel of $\mathrm{Gamma}(\alpha + \sum x_i, \beta + \sum t_i)$.[^gelman][^blitz] Posterior mean: $\frac{\alpha + \sum x_i}{\beta + \sum t_i} = \frac{\beta}{\beta + T}\cdot\frac{\alpha}{\beta} + \frac{T}{\beta + T}\cdot\frac{\sum x_i}{T}$ with $T = \sum t_i$. Example: mutations counted in several sequencing batches of known sizes (in Mb) update a mutation rate per Mb.

> [!tip] In plain words
> When the prior curve is multiplied by the chance of each count, the powers of $\lambda$ add up, and so do the exponents of $e$. The shape is kept and only its two numbers change: the total count joins $\alpha$, the total exposure joins $\beta$.

### Normal-normal (known variance)

With $\mu \sim \mathcal{N}(m_0, \tau_0^2)$ and $n$ observations $x_i \sim \mathcal{N}(\mu, \sigma^2)$ of mean $\bar x$ ([[Normal Distribution]]):

$$\frac{1}{\tau_n^2} = \frac{1}{\tau_0^2} + \frac{n}{\sigma^2}, \qquad m_n = \tau_n^2\left(\frac{m_0}{\tau_0^2} + \frac{n\bar x}{\sigma^2}\right).$$

> [!tip] In plain words
> Precision is 1 divided by the variance: sharp information has a high precision. With a prior mean of 0 (precision 1) and data averaging 10 (precision 4), the new precision is 5 and the new mean is 40/5 = 8.

Precisions (inverse variances) add, and the posterior mean is the precision-weighted average of the prior mean and $\bar x$.[^1805-15][^gelman]

**Bio: shrinking fold changes.** Treat a gene's estimated log fold change $\hat\beta$ with standard error $s$ as one normal observation of its true value, and give true values a prior $\mathcal{N}(0, \tau_0^2)$: most genes change little. The posterior mean is $\hat\beta \cdot \frac{\tau_0^2}{\tau_0^2 + s^2}$. With $\tau_0 = 1$: a weakly expressed gene with $\hat\beta = 3.0$, $s = 1.5$ shrinks to $0.92$; a well-measured gene with $\hat\beta = 1.0$, $s = 0.1$ stays at $0.99$. The ranking flips: noisy large fold changes stop dominating the top of the list. This is the logic of fold-change moderation in DESeq2, which shrinks fold changes by sharing information across genes.[^love]

### Bio: the gamma-Poisson mixture behind negative binomial counts

For one gene in one condition, biological replicates differ in their true expression $\lambda_j$, and given $\lambda_j$ sequencing samples reads with Poisson noise; a gamma distribution of $\lambda_j$ makes the counts negative binomial ([[Negative Binomial Distribution#Core (L2)]]).[^holmes] The conjugate view adds two things.

1. **The marginal in closed form.** With $\lambda \sim \mathrm{Gamma}(r, \beta)$ and $X \mid \lambda \sim \mathrm{Poisson}(\lambda)$, the prior predictive is $m(x) = \frac{\Gamma(r + x)}{\Gamma(r)\,x!}\left(\frac{\beta}{1 + \beta}\right)^{r}\left(\frac{1}{1 + \beta}\right)^{x}$, a negative binomial. In the mean-dispersion form used for RNA-seq, $r = 1/\alpha$ and $\beta = 1/(\alpha\mu)$, giving mean $\mu$ and variance $\mu + \alpha\mu^2$.[^blitz][^holmes] Conjugacy is what makes this integral elementary (see [[#Mathematical representation]]).
2. **The posterior of each replicate's true expression.** After seeing count $x_j$, $\lambda_j \mid x_j \sim \mathrm{Gamma}(1/\alpha + x_j,\; 1/(\alpha\mu) + 1)$, with mean
$$\mathbb{E}[\lambda_j \mid x_j] = \frac{1}{1 + \alpha\mu}\,\mu + \frac{\alpha\mu}{1 + \alpha\mu}\,x_j.$$
The weight on the observed count is $\alpha\mu/(1 + \alpha\mu)$: when $\alpha\mu$ is large (highly expressed gene, biological variation dominates) the count is trusted; when $\alpha\mu$ is small (weakly expressed gene, Poisson noise dominates) it is shrunk toward the gene mean. With $\alpha = 0.2$: at $\mu = 20$ a count of 35 becomes 32.0; at $\mu = 2$ a count of 6 becomes 3.14 (code below).
   > [!tip] In plain words
   > The estimate lies between the expected level $\mu$ and the observed count, and the two weights add up to 1. With $\mu = 100$ and $\alpha = 0.04$, the count weighs 0.8: seeing 150 gives 0.2 × 100 + 0.8 × 150 = 140.

## Advanced (L3)

- **Exponential families.** If $f(x \mid \theta) = h(x)\exp\big(\eta(\theta)\,T(x) - A(\theta)\big)$, the family $\pi(\theta) \propto \exp\big(\eta(\theta)\,\tau - \nu A(\theta)\big)$ is conjugate: $n$ observations update $\tau \to \tau + \sum_i T(x_i)$ and $\nu \to \nu + n$.[^gelman] Binomial, Poisson, normal, exponential, multinomial all have this form, which is why each has a conjugate prior and a fixed-size sufficient statistic; models outside it (a mixture likelihood, a phylogenetic likelihood) do not.
- **Mixtures of conjugate priors are conjugate.** A prior $\sum_c w_c\,\pi_c(\theta)$ with conjugate components gives a posterior $\sum_c w_c'\,\pi_c(\theta \mid x)$ with $w_c' \propto w_c\,m_c(x)$, each component's marginal likelihood being closed form. This buys flexible priors (for example "typical" versus "hypermutated" mutation rates, Exercise 5) at no computational cost ([[Mixture Model]]).
- **Unknown variance.** For a normal with both mean and variance unknown, the conjugate prior is normal-inverse-gamma (normal-scaled-inverse-$\chi^2$) and the marginal posterior of the mean is a Student $t$.[^gelman] The same structure, with one prior shared by all genes' variances, underlies variance moderation in expression analysis ([[Empirical Bayes]]).
- **Empirical Bayes.** When thousands of genes share one prior, its hyperparameters can be estimated from all genes' marginal likelihoods, which conjugacy gives in closed form; each gene is then updated with the fitted prior. edgeR's moderation of overdispersion across transcripts and DESeq2's shrinkage are of this kind ([[Empirical Bayes]], [[Overdispersion]]).[^robinson][^love]
- **Convenience is not truth.** A conjugate prior restricts the prior's shape: a Beta cannot be bimodal with modes inside $(0, 1)$, a Gamma cannot put a point mass on "no change". When the shape matters, use a mixture of conjugates or sampling ([[Markov Chain Monte Carlo]]).

## Mathematical representation

- **Conjugacy.** $\mathcal{F} = \{\pi(\cdot \mid \eta)\}$ is conjugate to $f$ if $\pi(\theta \mid x, \eta) = \pi(\theta \mid \eta')$ for some $\eta' = u(\eta, x)$, the update map.
- **Gamma-Poisson marginal by the "candidate's formula".** Bayes' theorem rearranged gives, for any $\lambda > 0$, $m(x) = f(x \mid \lambda)\,\pi(\lambda)/\pi(\lambda \mid x)$. With the closed forms:
$$m(x) = \frac{\frac{\lambda^x e^{-\lambda}}{x!}\cdot\frac{\beta^r \lambda^{r-1}e^{-\beta\lambda}}{\Gamma(r)}}{\frac{(1+\beta)^{r+x}\lambda^{r+x-1}e^{-(1+\beta)\lambda}}{\Gamma(r+x)}} = \frac{\Gamma(r+x)}{\Gamma(r)\,x!}\cdot\frac{\beta^r}{(1+\beta)^{r+x}},$$
in which every $\lambda$ cancels: a negative binomial with size $r$ and success probability $p = \beta/(1+\beta)$, mean $r/\beta$ and variance $r/\beta + r/\beta^2$. Setting $r = 1/\alpha$, $\beta = 1/(\alpha\mu)$ gives mean $\mu$ and variance $\mu + \alpha\mu^2$.
  > [!tip] In plain words
  > Instead of adding up over all values of $\lambda$, divide: likelihood times prior, over posterior. The powers of $\lambda$ and the exponentials cancel, and the overall probability of the count $x$ is left. Γ extends the factorial to numbers that are not whole.
- **Normal-normal derivation.** $\ln\pi(\mu \mid x) = -\frac{(\mu - m_0)^2}{2\tau_0^2} - \sum_i\frac{(x_i - \mu)^2}{2\sigma^2} + c$ is a quadratic in $\mu$ with leading coefficient $-\frac12\big(\frac{1}{\tau_0^2} + \frac{n}{\sigma^2}\big)$, hence a normal with the precision and mean given above.
- **Mixture posterior weights.** $w_c' = \dfrac{w_c\,m_c(x)}{\sum_d w_d\,m_d(x)}$, $m_c(x) = \int f(x \mid \theta)\,\pi_c(\theta)\,d\theta$.

## Computational representation

Closed-form updates checked against grid posteriors, the negative binomial marginal checked by the candidate's formula, and shrinkage of single replicates:

```python
import math
from scipy import stats


def beta_binomial_update(a, b, k, n):
    return a + k, b + n - k


def gamma_poisson_update(alpha, beta, counts, exposures):
    """Gamma(shape alpha, rate beta) prior on a rate; counts x_i ~ Poisson(t_i * rate)."""
    return alpha + sum(counts), beta + sum(exposures)


def normal_normal_update(m0, tau0, xs, sigma):
    """N(m0, tau0^2) prior on a mean; observations N(mean, sigma^2) with sigma known."""
    precision = 1 / tau0 ** 2 + len(xs) / sigma ** 2
    m = (m0 / tau0 ** 2 + sum(xs) / sigma ** 2) / precision
    return m, math.sqrt(1 / precision)


def grid_mean(log_post, lo, hi, n=20_000):
    """Posterior mean on a grid, as a check of the closed forms."""
    pts = [lo + (hi - lo) * (i + 0.5) / n for i in range(n)]
    lp = [log_post(t) for t in pts]
    top = max(lp)
    w = [math.exp(v - top) for v in lp]
    return sum(t * wi for t, wi in zip(pts, w)) / sum(w)


# Beta-binomial: Beta(2, 2) prior, 7 successes in 20
a, b = beta_binomial_update(2, 2, 7, 20)
print(f"beta    : closed {a / (a + b):.4f}  grid {grid_mean(lambda p: (2 - 1 + 7) * math.log(p) + (2 - 1 + 13) * math.log(1 - p), 0, 1):.4f}")
# Gamma-Poisson: Gamma(2, rate 1) prior, counts 4, 7, 5 with exposures 1, 2, 1.5 (Mb)
al, be = gamma_poisson_update(2, 1, [4, 7, 5], [1, 2, 1.5])
lp = lambda r: (2 - 1) * math.log(r) - r + sum(x * math.log(t * r) - t * r for x, t in zip([4, 7, 5], [1, 2, 1.5]))
print(f"gamma   : closed {al / be:.4f}  grid {grid_mean(lp, 1e-6, 20):.4f}")
# Normal-normal: N(0, 1) prior, three observations with sigma = 2
m, s = normal_normal_update(0, 1, [2.5, 3.1, 1.9], 2)
print(f"normal  : closed {m:.4f} (sd {s:.4f})  grid {grid_mean(lambda t: -t ** 2 / 2 - sum((x - t) ** 2 for x in [2.5, 3.1, 1.9]) / 8, -10, 10):.4f}")

# The gamma-Poisson marginal is a negative binomial: mean mu, dispersion alpha
mu, alpha = 20, 0.2
shape, rate = 1 / alpha, 1 / (alpha * mu)                       # prior of a replicate's true rate
nb = stats.nbinom(n=shape, p=rate / (1 + rate))
for x in (0, 10, 35):
    lam = 17.0                                                   # any value works (candidate's formula)
    post = stats.gamma(shape + x, scale=1 / (rate + 1))
    m_x = stats.poisson(lam).pmf(x) * stats.gamma(shape, scale=1 / rate).pdf(lam) / post.pdf(lam)
    print(f"m({x:2d}) = {m_x:.6f}   nbinom pmf {nb.pmf(x):.6f}")
print(f"NB mean {nb.mean():.1f}, variance {nb.var():.1f} = mu + alpha mu^2 = {mu + alpha * mu ** 2:.1f}")

# Posterior of one replicate's true rate after observing its count: shrinkage toward mu
for mu_g, x in ((20, 35), (2, 6)):
    sh, rt = 1 / alpha, 1 / (alpha * mu_g)
    w_data = alpha * mu_g / (1 + alpha * mu_g)
    print(f"mu = {mu_g:2d}, count {x:2d}: posterior Gamma({sh + x:.0f}, rate {rt + 1:.2f}), "
          f"mean {(sh + x) / (rt + 1):.2f} = {1 - w_data:.3f} * mu + {w_data:.3f} * x")
```

```text
beta    : closed 0.3750  grid 0.3750
gamma   : closed 3.2727  grid 3.2727
normal  : closed 1.0714 (sd 0.7559)  grid 1.0714
m( 0) = 0.000320   nbinom pmf 0.000320
m(10) = 0.034394   nbinom pmf 0.034394
m(35) = 0.010677   nbinom pmf 0.010677
NB mean 20.0, variance 100.0 = mu + alpha mu^2 = 100.0
mu = 20, count 35: posterior Gamma(40, rate 1.25), mean 32.00 = 0.200 * mu + 0.800 * x
mu =  2, count  6: posterior Gamma(11, rate 3.50), mean 3.14 = 0.714 * mu + 0.286 * x
```

SciPy parameterizes the gamma by shape and **scale** (`scale = 1 / rate`) and the negative binomial by size `n` and success probability `p`; every conversion above is a place where a silent bug can hide, which is why each closed form is checked against an independent computation.

## Worked example

> [!example] One RNA-seq replicate, before and after its count
> A gene has mean $\mu = 20$ reads per replicate (after normalization) and dispersion $\alpha = 0.2$ (invented values).
> 1. **Prior for a replicate's true expression.** $\lambda \sim \mathrm{Gamma}(r = 1/\alpha = 5,\ \beta = 1/(\alpha\mu) = 0.25)$: mean $5/0.25 = 20$, SD $\sqrt5/0.25 = 8.9$, a coefficient of variation $\sqrt{\alpha} = 0.45$ between replicates.
> 2. **Prior predictive of its count.** Negative binomial with $r = 5$, $p = 0.25/1.25 = 0.2$: mean 20, variance $20 + 0.2 \times 20^2 = 100$, five times the Poisson variance.
> 3. **Observe 35 reads.** Posterior $\mathrm{Gamma}(5 + 35, 0.25 + 1) = \mathrm{Gamma}(40, 1.25)$: mean $40/1.25 = 32$, SD $\sqrt{40}/1.25 = 5.1$.
> 4. **Read it as a compromise.** Weight on the count $\alpha\mu/(1 + \alpha\mu) = 4/5$: $0.2 \times 20 + 0.8 \times 35 = 32$. The prior counts as $\beta = 0.25$ "replicates' worth" of exposure against 1 for the observation.
> 5. **Predict a re-sequencing of the same library** (same $\lambda$, new Poisson draw): negative binomial with $r = 40$, $p = 1.25/2.25$, mean 32, variance $32/p = 57.6$. A new **biological** replicate would instead have variance 100: technical replicates vary less than biological ones because they share $\lambda$ ([[Posterior Predictive Distribution]]).

## Common misconceptions

> [!warning] "A conjugate prior is the right prior"
> It is the convenient one. Conjugacy fixes the prior's shape; whether that shape describes what is known is a separate question. Check it with the prior predictive distribution ([[Prior Distribution#Core (L2)]]) and replace it, or mix several conjugate components, when it does not fit.

> [!warning] "Gamma(2, 0.5) means the same everywhere"
> Textbooks and BDA write $\mathrm{Gamma}(\alpha, \beta)$ with a rate $\beta$; SciPy's `stats.gamma(a, scale=...)` and NumPy's `gamma(shape, scale)` take a scale $= 1/\beta$. Mixing them inverts the prior mean (2/0.5 = 4 against 2 × 0.5 = 1) without any error message.

> [!warning] "Surprising data make the posterior more uncertain"
> Not in the normal-normal model with known $\sigma$: $\tau_n^2$ depends only on $n$, $\sigma$ and $\tau_0$, never on the data. An observation ten standard deviations from the prior mean yields the same posterior SD as one at the prior mean, and the conflict between prior and data goes unnoticed. Heavy-tailed priors or a check of the prior predictive probability of the data reveal it.

## Exercises

> [!question] Exercise 1 (L2)
> A prior $\mathrm{Beta}(1, 999)$ describes a per-base sequencing error rate. A run shows 3 errors in 10,000 bases. Give the posterior, its mean, the MLE, and the weights of prior and data in the posterior mean.

> [!success]- Solution
> $\mathrm{Beta}(1 + 3, 999 + 9{,}997) = \mathrm{Beta}(4, 10{,}996)$, mean $4/11{,}000 = 3.64 \times 10^{-4}$; MLE $3 \times 10^{-4}$. Prior weight $1{,}000/11{,}000 = 0.091$, data weight $0.909$: $0.091 \times 0.001 + 0.909 \times 0.0003 = 3.64 \times 10^{-4}$. The prior, worth 1,000 bases, still pulls the estimate up by 21 %.

> [!question] Exercise 2 (L2)
> A tumour sample is sequenced in three batches (invented): 4 mutations in 1 Mb, 7 in 2 Mb, 5 in 1.5 Mb. With a $\mathrm{Gamma}(2, \text{rate } 1)$ prior on the rate per Mb, update batch by batch, then all at once.

> [!success]- Solution
> $\mathrm{Gamma}(2, 1) \to \mathrm{Gamma}(6, 2) \to \mathrm{Gamma}(13, 4) \to \mathrm{Gamma}(18, 5.5)$. All at once: $\mathrm{Gamma}(2 + 16, 1 + 4.5) = \mathrm{Gamma}(18, 5.5)$, the same, with mean $18/5.5 = 3.27$ per Mb (the code's grid check gives 3.2727). Only the totals (16 mutations, 4.5 Mb) matter: they are sufficient statistics.

> [!question] Exercise 3 (L2)
> With the fold-change prior $\mathcal{N}(0, 1)$, compute the posterior mean and SD for gene 1 ($\hat\beta = 3.0$, $s = 1.5$) and gene 2 ($\hat\beta = 1.0$, $s = 0.1$). Which gene would you validate first, and why?

> [!success]- Solution
> Gene 1: precision $1 + 1/2.25 = 1.444$, SD $0.83$, mean $3.0 \times \frac{1}{1 + 2.25} = 0.92$. Gene 2: precision $1 + 100 = 101$, SD $0.10$, mean $1.0 \times \frac{1}{1.01} = 0.99$. Gene 2: its posterior mean is higher and its uncertainty eight times smaller. Gene 1's raw fold change of 3 was mostly noise from low counts.

> [!question] Exercise 4 (L3, Python)
> Check numerically that integrating $\mathrm{Poisson}(x \mid \lambda)$ against $\mathrm{Gamma}(1/\alpha, \text{rate } 1/(\alpha\mu))$ gives the negative binomial, for $(\mu, \alpha) = (5, 0.5)$ and $(100, 0.05)$, at $x = 0$ and $x = \mu$, and compare variances with the Poisson.

> [!success]- Solution
> ```python
> from scipy.integrate import quad
> for mu_g, a_g in ((5, 0.5), (100, 0.05)):
>     sh, rt = 1 / a_g, 1 / (a_g * mu_g)
>     prior_g = stats.gamma(sh, scale=1 / rt)
>     nbg = stats.nbinom(n=sh, p=rt / (1 + rt))
>     for x in (0, mu_g):
>         integral, _ = quad(lambda l: stats.poisson(l).pmf(x) * prior_g.pdf(l), 0, 50 * mu_g, points=[mu_g])
>         print(f"mu {mu_g:3d}, alpha {a_g}: P(X = {x:3d}) integral {integral:.3e}  NB {nbg.pmf(x):.3e}")
>     print(f"   NB variance {nbg.var():.1f}, Poisson variance {mu_g}")
> ```
> ```text
> mu   5, alpha 0.5: P(X =   0) integral 8.163e-02  NB 8.163e-02
> mu   5, alpha 0.5: P(X =   5) integral 9.107e-02  NB 9.107e-02
>    NB variance 17.5, Poisson variance 5
> mu 100, alpha 0.05: P(X =   0) integral 2.735e-16  NB 2.735e-16
> mu 100, alpha 0.05: P(X = 100) integral 1.622e-02  NB 1.622e-02
>    NB variance 600.0, Poisson variance 100
> ```
> The integral and the closed form agree. The variance $\mu + \alpha\mu^2$ exceeds the Poisson's $\mu$ by a factor $1 + \alpha\mu$: 3.5 for the weak gene, 6 for the strong one, even though its dispersion is ten times smaller.

> [!question] Exercise 5 (L3, Python)
> Prior on a tumour's mutation rate per Mb: with probability 0.9 $\mathrm{Gamma}(2, \text{rate } 1)$ (typical, mean 2), with probability 0.1 $\mathrm{Gamma}(2, \text{rate } 0.05)$ (hypermutated, mean 40). Compute the posterior component weights and the posterior mean after 30 mutations in 3 Mb, and after 6 mutations in 3 Mb.

> [!success]- Solution
> Each component's marginal is negative binomial with size $\alpha_c$ and $p = \beta_c/(\beta_c + t)$:
> ```python
> comps = [(0.9, 2, 1.0), (0.1, 2, 0.05)]                           # (weight, shape, rate)
> for x, t in ((30, 3.0), (6, 3.0)):
>     marg = [w * stats.nbinom(n=sh, p=rt / (rt + t)).pmf(x) for w, sh, rt in comps]
>     post_w = [v / sum(marg) for v in marg]
>     means = [(sh + x) / (rt + t) for _, sh, rt in comps]
>     print(f"x = {x}: posterior weights {[round(float(v), 4) for v in post_w]}, component means {[round(v, 2) for v in means]}, "
>           f"posterior mean {sum(pw * mn for pw, mn in zip(post_w, means)):.2f}")
> ```
> ```text
> x = 30: posterior weights [0.3803, 0.6197], component means [8.0, 10.49], posterior mean 9.54
> x = 6: posterior weights [0.9976, 0.0024], component means [2.0, 2.62], posterior mean 2.00
> ```
> At 10 mutations per Mb the data favour the hypermutated component (0.62) despite its 0.1 prior weight, yet 38 % remains on "typical", and the posterior mean 9.5 sits between the two components' answers. At 2 per Mb the typical component takes everything. A single Gamma prior could not express "most tumours near 2, a few near 40".

> [!question] Exercise 6 (L3)
> mRNA decay times in a toy experiment are modelled as exponential with rate $\lambda$: $f(x \mid \lambda) = \lambda e^{-\lambda x}$. Write the likelihood in exponential-family form, deduce the conjugate prior and the posterior after $n$ times summing to $S$.

> [!success]- Solution
> $\prod_i \lambda e^{-\lambda x_i} = \exp(n\ln\lambda - \lambda S)$: natural statistic $T(x) = x$ with $\eta(\lambda) = -\lambda$, and $A(\lambda) = -\ln\lambda$ per observation. The conjugate family $\exp(-\lambda\tau + \nu\ln\lambda) = \lambda^{\nu}e^{-\tau\lambda}$ is the Gamma, so with prior $\mathrm{Gamma}(\alpha, \beta)$ the posterior is $\mathrm{Gamma}(\alpha + n, \beta + S)$: $\alpha$ prior events observed over a prior total time $\beta$.

## Mastery checklist

- [ ] 1 Recognized: I can define conjugacy and name the conjugate priors of the binomial, Poisson, normal (known variance) and multinomial models.
- [ ] 2 Understood: I can read hyperparameters as pseudo-observations and explain each posterior mean as a weighted average.
- [ ] 3 Practiced: I can derive the beta, gamma and normal updates, check them on a grid, and derive the negative binomial as a gamma-Poisson marginal.
- [ ] 4 Applied: On a real RNA-seq count matrix, I compared raw counts or fold changes with their conjugate posterior means, and saw which genes the shrinkage moved most.
- [ ] 5 Explained: I can teach why conjugacy follows from exponential-family structure, how mixtures of conjugates extend it, and when convenience must give way to a better-shaped prior.

## References

[^1805]: [[MIT 18.05 - Introduction to Probability and Statistics]], Spring 2022, Bayesian statistics part.
[^1805-15]: [[MIT 18.05 - Introduction to Probability and Statistics]], Spring 2022, Reading 15 "Conjugate priors: Beta and normal" (beta-binomial and normal-normal conjugate priors).
[^gelman]: [[Bayesian Data Analysis (Gelman)]], 3rd ed. (2013), fundamentals part (conjugacy and exponential families; binomial, Poisson and normal models with conjugate priors; normal model with unknown mean and variance).
[^blitz]: [[Introduction to Probability (Blitzstein)]], 2nd ed., the beta and gamma distributions (beta-binomial and gamma-Poisson conjugacy; the negative binomial as a Poisson with gamma-distributed rate).
[^holmes]: [[Modern Statistics for Modern Biology (Holmes)]], mixture models (the gamma-Poisson mixture) and count data from high-throughput sequencing.
[^anders]: [[Anders 2010 - Differential Expression Analysis for Sequence Count Data]], *Genome Biology* 11(10):R106: negative binomial model of sequence counts.
[^love]: [[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]], *Genome Biology* 15(12):550: negative binomial GLM; shrinkage of dispersions and fold changes by sharing information across genes.
[^robinson]: [[Robinson 2010 - edgeR - A Bioconductor Package for Differential Expression Analysis of Digital Gene Expression Data]], *Bioinformatics* 26(1):139-140: overdispersed Poisson (negative binomial) model of counts, empirical Bayes moderation of overdispersion.
