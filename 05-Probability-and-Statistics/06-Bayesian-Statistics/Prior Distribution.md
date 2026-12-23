---
aliases:
  - Prior
  - Prior Probability
  - A Priori Distribution
  - Loi a priori
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Bayes' Theorem]]"
  - "[[Bayesian Inference]]"
  - "[[Beta Distribution]]"
  - "[[Exponential Distribution]]"
related:
  - "[[Posterior Distribution]]"
  - "[[Conjugate Prior]]"
  - "[[Noninformative Prior]]"
  - "[[Gamma Distribution]]"
  - "[[Allele Frequency]]"
  - "[[Hardy-Weinberg Equilibrium]]"
  - "[[Heterozygosity]]"
  - "[[Bayesian Phylogenetics]]"
  - "[[Phylogenetic Tree]]"
  - "[[Empirical Bayes]]"
  - "[[Bayesian Hierarchical Model]]"
  - "[[Maximum A Posteriori Estimation]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Bayesian Data Analysis (Gelman)]]"
  - "[[MIT 18.05 - Introduction to Probability and Statistics]]"
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[Molecular Evolution (Yang)]]"
  - "[[Inferring Phylogenies (Felsenstein)]]"
  - "[[Nielsen 2011 - Genotype and SNP Calling from Next-Generation Sequencing Data]]"
  - "[[Auton 2015 - A Global Reference for Human Genetic Variation]]"
  - "[[Principles of Population Genetics (Hartl)]]"
---

# Prior Distribution

> [!abstract]
> The prior distribution is what a Bayesian analysis believes about an unknown before seeing the data, written as a probability distribution: a population allele frequency, a genome-wide heterozygosity, a plausible range of branch lengths. Choosing it is modelling, and a prior that looks vague in one coordinate can be sharply informative in another.

## Definition

The **prior distribution** $\pi(\theta)$ is a probability distribution on the parameter space $\Theta$ of a model, chosen before the data $x$ are seen. With the sampling model $f(x \mid \theta)$ it defines the joint distribution $p(x, \theta) = f(x \mid \theta)\,\pi(\theta)$, from which [[Bayes' Theorem]] gives the [[Posterior Distribution]]. Its parameters are called **hyperparameters**.[^gelman][^1805]

## Why it matters

- **Genotype calling.** Callers combine read likelihoods with a genotype prior; at low depth the prior decides the call ([[Bayesian Inference#Core (L2)]]).[^nielsen] Allele frequencies from reference panels such as the 1000 Genomes Project, which catalogued over 88 million variants in 2,504 people, can supply that prior site by site ([[Allele Frequency]]).[^auton]
- **Bayesian phylogenetics.** Every tree, branch length and substitution parameter needs a prior; default branch-length priors can strongly influence the estimated tree length ([[Bayesian Phylogenetics]]).[^yang]
- **Regularization.** A prior pulls poorly determined estimates toward plausible values: pseudocounts in position weight matrices, shrunken dispersions and fold changes in RNA-seq ([[Maximum A Posteriori Estimation]], [[Empirical Bayes]]).
- **Transparency.** Assumptions that frequentist procedures leave implicit (all genotypes equally likely, all branch lengths possible) become explicit, checkable objects.

## Core (L2)

### What a prior encodes

- **Support.** Values with zero prior probability keep zero posterior probability, whatever the data: $\pi(\theta) = 0 \Rightarrow \pi(\theta \mid x) = 0$. Never put zero mass on a value that is merely unlikely.
- **Location and spread.** Where the plausible values are, and how sure we are. For conjugate priors, spread converts into an **effective prior sample size**: $\mathrm{Beta}(a, b)$ weighs like $a + b$ observations ([[Beta Distribution#Core (L2)]], [[Conjugate Prior]]).
- **Coordinates.** A prior on $\theta$ implies a prior on every function of $\theta$: on $\mathrm{logit}\,p$, on a sum of branch lengths, on a genotype probability. Checking the implied priors on quantities that matter is part of choosing a prior.

| Kind | Idea | Example |
|---|---|---|
| Informative | Summarizes earlier data or knowledge | Allele frequency from a reference panel; human heterozygosity $\theta \approx 0.001$ |
| Weakly informative | Rules out absurd values, lets data decide within the plausible range | Branch lengths mostly below 1 substitution per site |
| "Noninformative" (flat, reference) | Tries to let the data speak | Uniform on $[0, 1]$ for a proportion |
| Conjugate | Chosen so the posterior has the same form | Beta for a binomial proportion |
| Hierarchical | Hyperparameters get their own prior or are estimated from many units | A genome-wide distribution of gene dispersions |

Informative, weakly informative and noninformative priors and the role of hierarchical models are standard categories of applied Bayesian analysis.[^gelman] What "noninformative" can and cannot achieve is the subject of [[Noninformative Prior]] (L3).

### The prior predictive distribution

A prior on $\theta$ and a model for $x$ together predict data before any are collected:

$$m(x) = \int f(x \mid \theta)\,\pi(\theta)\,d\theta.$$

> [!tip] In plain words
> Take the chance of the data $x$ under each value of $\theta$, weight it by the plausibility of that value, and add up (∫). It is an average prediction. If two values are equally plausible and give 0.2 and 0.6, the answer is 0.4.

Simulating from it (draw $\theta$ from the prior, then $x$ from the model) is the simplest check that a prior makes sense.[^gelman] Example: a flat prior on the allele fraction $p$ of a site read $n$ times predicts that every alternative read count $k = 0, \dots, n$ is equally likely, $m(k) = 1/(n+1)$ (Exercise 3). For a site known to be heterozygous this is absurd, since counts near $n/2$ are expected; for a tumour sample of unknown purity it may be reasonable.

### Bio: population allele frequencies as priors

At a site where $k$ of the $N$ chromosomes of a reference panel carry the alternative allele, the obvious prior is Hardy-Weinberg with $\hat q = k/N$: $(1 - \hat q)^2$, $2\hat q(1 - \hat q)$, $\hat q^2$ ([[Hardy-Weinberg Equilibrium]]).[^hartl] Two problems: $\hat q$ is itself uncertain, and $k = 0$ gives zero prior mass to RA and AA, so no number of reads could ever call a variant. The Bayesian fix treats $q$ as unknown: give it a [[Beta Distribution]] prior $\mathrm{Beta}(a_0, b_0)$, update it with the panel to $\mathrm{Beta}(a, b) = \mathrm{Beta}(a_0 + k, b_0 + N - k)$, and average the Hardy-Weinberg probabilities over it:

$$P(RA) = \mathbb{E}[2q(1-q)] = \frac{2ab}{(a+b)(a+b+1)}, \qquad P(AA) = \mathbb{E}[q^2] = \frac{a(a+1)}{(a+b)(a+b+1)}.$$

> [!tip] In plain words
> Instead of trusting one guess for $q$, average the Hardy-Weinberg chances over all its plausible values. As $a$ is never zero, no genotype is ruled out in advance. With $a = 1$ and $b = 9$, RA gets about 0.16 and AA about 0.02.

The choice of $(a_0, b_0)$ is itself a prior, and it matters exactly where the panel is uninformative. A flat $\mathrm{Beta}(1, 1)$ implies $\mathbb{E}[2q(1-q)] = 1/3$: a random site would be heterozygous with probability one third, 300 times the human genome-wide value. $\mathrm{Beta}(0.001, 1)$ puts almost all its mass near $q = 0$ and implies $\mathbb{E}[2q(1-q)] = 0.001$, matching $\theta$ ([[Bayesian Inference#Core (L2)]]). With the panel's $N = 5{,}008$ chromosomes (code below):

| Panel count $k$ | Plug-in $2\hat q(1-\hat q)$ | Flat $\mathrm{Beta}(1, 1)$ | $\mathrm{Beta}(0.001, 1)$ |
|---|---|---|---|
| 0 | 0 | $4.0 \times 10^{-4}$ | $4.0 \times 10^{-7}$ |
| 3 | $1.20 \times 10^{-3}$ | $1.60 \times 10^{-3}$ | $1.20 \times 10^{-3}$ |
| 500 | 0.180 | 0.180 | 0.180 |

For a common variant the panel overwhelms any reasonable base prior. For a variant absent from 5,008 chromosomes the two base priors differ by a factor of 1,000: the data cannot tell $q = 0$ from $q = 10^{-5}$, so the prior decides. Panel frequencies also describe a particular population; a prior taken from a population with a different frequency mis-calibrates every call at that site (Exercise 5).

### Bio: priors on branch lengths

A Bayesian tree analysis must put a prior on every branch length (expected substitutions per site). A natural-looking choice gives each branch an independent [[Exponential Distribution]] with a small mean $\mu$, such as 0.1:[^yang] each branch then has 95 % of its prior mass between 0.0025 and 0.37, which looks vague. But an unrooted binary tree with $s$ taxa has $2s - 3$ branches,[^felsenstein] and a sum of $m$ independent exponentials with mean $\mu$ is a [[Gamma Distribution]] with shape $m$ and scale $\mu$.[^blitz] The implied prior on the **tree length** $T$ has mean $(2s-3)\mu$ and coefficient of variation $1/\sqrt{2s-3}$:

![[branch-length-prior-tree-length.svg]]

With 50 taxa the prior says, before seeing a single site, that $T$ lies between 7.9 and 11.7 with 95 % probability. If the true tree length is 1, the data must fight a prior worth many observations. Bayesian analyses of real data have produced implausibly long trees under such default branch priors, one motivation for priors placed on the tree length itself and then divided among branches.[^yang] The general lesson: a prior that is vague coordinate by coordinate can be informative about a function of all coordinates ([[Noninformative Prior]]).

## Advanced (L3)

- **Improper priors.** A flat "density" on an unbounded parameter, such as $\pi(\mu) \propto 1$ on $\mathbb{R}$, integrates to infinity and is not a distribution. It can still be used when the posterior it produces is proper, which must be checked case by case.[^gelman]
- **Invariance.** Flatness depends on the parameterization: uniform on $p$ is not uniform on $\mathrm{logit}\,p$ ([[Beta Distribution#Common misconceptions]]). Jeffreys priors are built to be invariant under reparameterization ([[Noninformative Prior]]).
- **Sensitivity analysis.** Refit with several reasonable priors and report whether the conclusions change.[^gelman] In the tables above, sites with $k = 500$ would pass such a check and sites with $k = 0$ would not.
- **Priors as penalties.** $\ln \pi(\theta \mid x) = \ell(\theta) + \ln \pi(\theta) + \text{const}$, so the log-prior acts as a penalty on the log-likelihood: a normal prior centred at 0 gives a quadratic (ridge) penalty, a Laplace prior an absolute-value (lasso) penalty ([[Maximum A Posteriori Estimation]], [[Regularization]]).
- **Priors from data.** Yesterday's posterior is today's prior, provided the same data are not counted twice: a reference panel that contains the sample being genotyped would use its reads both in the prior and in the likelihood. When the prior is estimated from the many genes or sites of the same experiment, the method is [[Empirical Bayes]]; when its hyperparameters get their own prior, a [[Bayesian Hierarchical Model]].

## Mathematical representation

- **Prior.** $\pi : \Theta \to [0, \infty)$ with $\int_\Theta \pi(\theta)\,d\theta = 1$ (a mass function for discrete $\Theta$); hyperparameters $\eta$ when written $\pi(\theta \mid \eta)$.
- **Implied prior of a function.** For $\psi = h(\theta)$ with $h$ monotone and differentiable, $\pi_\psi(\psi) = \pi\big(h^{-1}(\psi)\big)\,\big|\tfrac{d}{d\psi}h^{-1}(\psi)\big|$: flat on $\theta$ is not flat on $\psi$.
- **Beta-averaged genotype prior.** For $q \sim \mathrm{Beta}(a, b)$, $\mathbb{E}[q] = \frac{a}{a+b}$ and $\mathbb{E}[q^2] = \frac{a(a+1)}{(a+b)(a+b+1)}$, hence $\mathbb{E}[(1-q)^2] = \frac{b(b+1)}{(a+b)(a+b+1)}$ and $\mathbb{E}[2q(1-q)] = \frac{2ab}{(a+b)(a+b+1)}$. For $\mathrm{Beta}(a_0, 1)$: $\mathbb{E}[2q(1-q)] = \frac{2a_0}{(a_0+1)(a_0+2)} \approx a_0$ for small $a_0$.
- **Tree-length prior.** Branch lengths $b_1, \dots, b_{2s-3}$ i.i.d. exponential with mean $\mu$; $T = \sum_j b_j \sim \mathrm{Gamma}(2s-3, \text{scale } \mu)$, $\mathbb{E}[T] = (2s-3)\mu$, $\mathrm{SD}(T) = \sqrt{2s-3}\,\mu$.
- **Prior predictive of a flat proportion.** $m(k) = \binom{n}{k}\int_0^1 p^k(1-p)^{n-k}\,dp = \binom{n}{k}\frac{k!\,(n-k)!}{(n+1)!} = \frac{1}{n+1}$.

## Computational representation

```python
import random
from scipy import stats


def genotype_prior_from_panel(k: int, n_chrom: int, a0: float = 1.0, b0: float = 1.0) -> dict:
    """Genotype prior at a site where k of n_chrom panel chromosomes carry the alternative allele.
    Beta(a0, b0) prior on the frequency q, updated by the panel, then Hardy-Weinberg averaged over q."""
    a, b = a0 + k, b0 + n_chrom - k
    s = (a + b) * (a + b + 1)
    return {"RR": b * (b + 1) / s, "RA": 2 * a * b / s, "AA": a * (a + 1) / s}


def plug_in_prior(k: int, n_chrom: int) -> dict:
    q = k / n_chrom
    return {"RR": (1 - q) ** 2, "RA": 2 * q * (1 - q), "AA": q ** 2}


N = 2 * 2504                                       # chromosomes in a 2,504-person panel
print("P(RA) from panel count k | plug-in | flat Beta(1, 1) | Beta(0.001, 1)")
for k in (0, 3, 500):
    plug = plug_in_prior(k, N)["RA"]
    flat = genotype_prior_from_panel(k, N)["RA"]
    sparse = genotype_prior_from_panel(k, N, a0=0.001)["RA"]
    print(f"k = {k:3d}: {plug:.2e} | {flat:.2e} | {sparse:.2e}")

# Priors on branch lengths: 2s - 3 branches, each Exponential(mean 0.1), imply a gamma prior on tree length
mu = 0.1
print("one branch: 95 % prior interval", [round(float(x), 4) for x in stats.expon(scale=mu).ppf([0.025, 0.975])])
for s in (4, 10, 50, 100):
    nb = 2 * s - 3
    T = stats.gamma(a=nb, scale=mu)
    lo, hi = T.ppf([0.025, 0.975])
    print(f"s = {s:3d} taxa, {nb:3d} branches: tree length mean {T.mean():5.1f}, 95 % prior interval {lo:5.2f} to {hi:5.2f}")

rng = random.Random(1)
sims = [sum(rng.expovariate(1 / mu) for _ in range(97)) for _ in range(20_000)]
print("simulated mean for s = 50:", round(sum(sims) / len(sims), 2))

# Prior predictive: a flat prior on an allele fraction predicts a uniform alt-read count
n_reads, draws = 30, 60_000
counts = [0] * (n_reads + 1)
for _ in range(draws):
    p = rng.random()
    counts[sum(rng.random() < p for _ in range(n_reads))] += 1
print("prior predictive P(k) for k = 0, 15, 30:", [round(counts[k] / draws, 4) for k in (0, 15, 30)], "vs", round(1 / 31, 4))
```

```text
P(RA) from panel count k | plug-in | flat Beta(1, 1) | Beta(0.001, 1)
k =   0: 0.00e+00 | 3.99e-04 | 3.99e-07
k =   3: 1.20e-03 | 1.60e-03 | 1.20e-03
k = 500: 1.80e-01 | 1.80e-01 | 1.80e-01
one branch: 95 % prior interval [0.0025, 0.3689]
s =   4 taxa,   5 branches: tree length mean   0.5, 95 % prior interval  0.16 to  1.02
s =  10 taxa,  17 branches: tree length mean   1.7, 95 % prior interval  0.99 to  2.60
s =  50 taxa,  97 branches: tree length mean   9.7, 95 % prior interval  7.87 to 11.72
s = 100 taxa, 197 branches: tree length mean  19.7, 95 % prior interval 17.04 to 22.54
simulated mean for s = 50: 9.7
prior predictive P(k) for k = 0, 15, 30: [0.0327, 0.0335, 0.0326] vs 0.0323
```

`scipy.stats.gamma` takes a shape `a` and a `scale` (the inverse of the rate): mixing the two conventions is a classic bug. The simulations check the closed forms by sampling from the prior, which is also how a prior predictive check is done when no closed form exists.

## Worked example

> [!example] A genotype prior at a rare catalogued variant
> A site where the panel ($N = 5{,}008$ chromosomes) shows $k = 3$ alternative alleles; base prior $\mathrm{Beta}(1, 1)$.
> 1. **Plug-in.** $\hat q = 3/5{,}008 = 5.99 \times 10^{-4}$; $2\hat q(1 - \hat q) = 1.198 \times 10^{-3}$; $\hat q^2 = 3.6 \times 10^{-7}$.
> 2. **Update the frequency.** $q \sim \mathrm{Beta}(1 + 3, 1 + 5{,}005) = \mathrm{Beta}(4, 5{,}006)$, mean $4/5{,}010 = 7.98 \times 10^{-4}$, pulled up from $\hat q$ by the flat prior's pseudo-observation of the alternative allele.
> 3. **Average Hardy-Weinberg.** $(a+b)(a+b+1) = 5{,}010 \times 5{,}011 = 2.5105 \times 10^7$. $P(RA) = 2 \times 4 \times 5{,}006 / 2.5105 \times 10^7 = 1.595 \times 10^{-3}$; $P(AA) = 4 \times 5 / 2.5105 \times 10^7 = 7.97 \times 10^{-7}$; $P(RR) = 1 - P(RA) - P(AA) = 0.99840$.
> 4. **Compare.** The Bayesian prior on RA is 1.33 times the plug-in, and on AA 2.2 times: uncertainty about $q$ always raises $\mathbb{E}[q^2]$ above $\mathbb{E}[q]^2$ (by the variance of $q$). With the sparse base prior $\mathrm{Beta}(0.001, 1)$ the pseudo-observation disappears and $P(RA) = 1.20 \times 10^{-3}$, the plug-in value.
> 5. **Use.** Either prior, about 1.2 to 1.6 times the genome-wide $\theta = 0.001$, then enters the genotype posterior exactly as in [[Bayesian Inference#Worked example]].

## Common misconceptions

> [!warning] "A flat prior is objective and adds no information"
> Flat on $q$ says that a random site is heterozygous with probability 1/3. Flat-looking exponential priors on 97 branches say the tree length is about 10. A prior is uninformative only about some quantities, never about all of them.

> [!warning] "A zero prior is just a very strong prior"
> It is a certainty: no data can move it. A plug-in prior from a panel count of 0 forbids calling a novel variant however many reads support it (Exercise 2). Unlikely is not impossible.

> [!warning] "The prior should be tuned until the posterior looks right"
> Choosing the prior after looking at the result uses the data twice and makes the posterior overconfident. Priors come from knowledge external to the data (other samples, earlier studies, physical limits), are checked with the prior predictive distribution, and are varied in a sensitivity analysis.

> [!warning] "The prior is the distribution of the data before the experiment"
> The prior is a distribution of the parameter. The distribution of the data it implies is the prior predictive $m(x)$, which mixes the prior with the model.

## Exercises

> [!question] Exercise 1 (L2)
> For $q \sim \mathrm{Beta}(1, 1)$ and for $q \sim \mathrm{Beta}(0.001, 1)$, compute $\mathbb{E}[2q(1-q)]$. Interpret both as statements about a random site of a human genome.

> [!success]- Solution
> $\mathbb{E}[2q(1-q)] = \frac{2ab}{(a+b)(a+b+1)}$. Flat: $\frac{2}{2 \times 3} = 1/3$. Sparse: $\frac{2 \times 0.001}{1.001 \times 2.001} = 9.985 \times 10^{-4}$. The flat prior claims one site in three is heterozygous in a random person; the sparse one claims one in a thousand, consistent with the 4.1 to 5.0 million differences per genome reported by the 1000 Genomes Project ([[Bayesian Inference#Core (L2)]]).[^auton]

> [!question] Exercise 2 (L2)
> A caller uses the plug-in Hardy-Weinberg prior from a panel in which the site was never seen ($k = 0$). A sample shows 30 alternative reads out of 30 at Q30. What is the posterior? What does the sparse Beta prior give instead (qualitatively)?

> [!success]- Solution
> Plug-in: $P(RA) = P(AA) = 0$, so $P(RR \mid \text{reads}) = 1$ whatever the reads, an absurd call. Sparse Beta prior: $P(AA) = \frac{0.001 \times 1.001}{5{,}009.001 \times 5{,}010.001} \approx 4 \times 10^{-11}$ and $P(RA) \approx 4 \times 10^{-7}$; the likelihood of 30 alternative reads is about $(3 \times 10^{-4})^{30}$ under RR, $0.5^{30}$ under RA and almost 1 under AA, so AA wins by hundreds of orders of magnitude. A tiny prior is overcome by strong data; a zero prior is not.

> [!question] Exercise 3 (L2)
> Prove that a flat prior on an allele fraction $p$ and $n$ independent reads give a uniform prior predictive on $k = 0, \dots, n$. Propose a prior on $p$ for a germline heterozygous site.

> [!success]- Solution
> $m(k) = \binom{n}{k} B(k+1, n-k+1) = \frac{n!}{k!(n-k)!}\cdot\frac{k!(n-k)!}{(n+1)!} = \frac{1}{n+1}$. For a germline heterozygote, $p$ should be near 1/2 with some spread for reference bias and capture: for example $\mathrm{Beta}(20, 20)$ (mean 0.5, SD 0.078), whose prior predictive concentrates counts near $n/2$ ([[Beta-Binomial Model]]).

> [!question] Exercise 4 (L3, Python)
> For $s = 10, 50, 200$ taxa, find the per-branch exponential mean $\mu$ that makes the prior median of the tree length equal to 1. What does this imply about the prior on each branch, and what alternative avoids the problem?

> [!success]- Solution
> ```python
> from scipy import stats
>
> for s in (10, 50, 200):
>     nb = 2 * s - 3
>     mu_s = 1 / stats.gamma(a=nb).median()
>     print(f"s = {s}: mean branch length {mu_s:.4f} gives a prior median tree length of 1")
> ```
> ```text
> s = 10: mean branch length 0.0600 gives a prior median tree length of 1
> s = 50: mean branch length 0.0103 gives a prior median tree length of 1
> s = 200: mean branch length 0.0025 gives a prior median tree length of 1
> ```
> Fixing the tree length forces the per-branch prior to shrink as taxa are added, and the tree-length prior stays sharp (coefficient of variation $1/\sqrt{2s-3}$). The alternative is to put a diffuse prior on $T$ itself and a separate prior on how $T$ is divided among branches (a Dirichlet on the proportions), so that adding taxa does not change the prior on $T$.[^yang]

> [!question] Exercise 5 (L3)
> A site has alternative allele frequency 0.2 in the panel population and 0.01 in the population of the sample. Compare the Hardy-Weinberg priors on RA, and describe the effect on calls at depth 4 and at depth 40.

> [!success]- Solution
> $2 \times 0.2 \times 0.8 = 0.32$ against $2 \times 0.01 \times 0.99 = 0.0198$: prior odds RA:RR of $0.32/0.64 = 0.5$ instead of $0.0198/0.9801 = 0.020$, 25 times too favourable to heterozygotes. At depth 4, a single alternative read (likelihood ratio about 188 at Q30, times the reference reads' factors) gives $P(RA)$ near 0.99 with the wrong prior instead of about 0.8 with the right one, and uncertain sites are overcalled. At depth 40 the likelihood ratios are astronomically large in either direction and the prior no longer matters. Mismatched priors bias low-coverage studies most.

## Mastery checklist

- [ ] 1 Recognized: I can define a prior, hyperparameters and the prior predictive distribution.
- [ ] 2 Understood: I can explain why zero prior mass is irreversible, why flat is not uninformative, and what an effective prior sample size is.
- [ ] 3 Practiced: I can derive genotype priors from panel counts with a Beta prior on the frequency, and the tree-length prior implied by branch priors, and check both by simulation.
- [ ] 4 Applied: In [[10-genomic-pipeline]], I used population allele frequencies as genotype priors and measured how calls at low-coverage sites changed.
- [ ] 5 Explained: I can teach how to choose, check (prior predictive) and stress-test (sensitivity analysis) a prior, with the branch-length example as a cautionary tale.

## References

[^gelman]: [[Bayesian Data Analysis (Gelman)]], 3rd ed. (2013), fundamentals part (prior and prior predictive distributions; informative, weakly informative and noninformative priors; improper priors with proper posteriors; sensitivity analysis) and hierarchical models.
[^1805]: [[MIT 18.05 - Introduction to Probability and Statistics]], Spring 2022, Bayesian statistics part (prior, likelihood and posterior; Bayesian updating).
[^blitz]: [[Introduction to Probability (Blitzstein)]], 2nd ed., the gamma distribution as a sum of independent exponentials.
[^yang]: [[Molecular Evolution (Yang)]], 2014, Bayesian phylogenetics chapters (priors on branch lengths, their influence on the tree length, and priors placed on the tree length).
[^felsenstein]: [[Inferring Phylogenies (Felsenstein)]], counting trees and branches (an unrooted binary tree with $s$ tips has $2s - 3$ branches).
[^nielsen]: [[Nielsen 2011 - Genotype and SNP Calling from Next-Generation Sequencing Data]], *Nature Reviews Genetics* 12(6):443-451: genotype priors in probabilistic calling.
[^auton]: [[Auton 2015 - A Global Reference for Human Genetic Variation]], *Nature* 526:68-74: 2,504 individuals, over 88 million variants, 4.1 to 5.0 million differences from the reference per genome.
[^hartl]: [[Principles of Population Genetics (Hartl)]], 4th ed. (2006), Hardy-Weinberg genotype frequencies.
