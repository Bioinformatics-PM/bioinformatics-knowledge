---
aliases:
  - Posterior
  - Posterior Probability
  - A Posteriori Distribution
  - Loi a posteriori
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Bayesian Inference]]"
  - "[[Prior Distribution]]"
  - "[[Likelihood Function]]"
  - "[[Expected Value]]"
  - "[[Variance]]"
related:
  - "[[Conjugate Prior]]"
  - "[[Credible Interval]]"
  - "[[Maximum A Posteriori Estimation]]"
  - "[[Posterior Predictive Distribution]]"
  - "[[Markov Chain Monte Carlo]]"
  - "[[Bayesian Phylogenetics]]"
  - "[[Phylogenetic Tree]]"
  - "[[Phylogenetic Bootstrap]]"
  - "[[Genotype Likelihood]]"
  - "[[Variant Calling]]"
  - "[[Beta Distribution]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Bayesian Data Analysis (Gelman)]]"
  - "[[MIT 18.05 - Introduction to Probability and Statistics]]"
  - "[[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]]"
  - "[[Huelsenbeck 2001 - Bayesian Inference of Phylogeny and Its Impact on Evolutionary Biology]]"
  - "[[Inferring Phylogenies (Felsenstein)]]"
  - "[[Molecular Evolution (Yang)]]"
  - "[[Nielsen 2011 - Genotype and SNP Calling from Next-Generation Sequencing Data]]"
---

# Posterior Distribution

> [!abstract]
> The posterior distribution is everything a Bayesian analysis knows about an unknown after seeing the data. It is reported through summaries (a mean, a median, a mode, the probability of a statement such as "A and B form a clade"), and which summary to report depends on what a wrong answer would cost.

## Definition

Given a prior $\pi(\theta)$ and a sampling model $f(x \mid \theta)$, the **posterior distribution** is the conditional distribution of $\theta$ given the observed data,

$$\pi(\theta \mid x) = \frac{f(x \mid \theta)\,\pi(\theta)}{\int f(x \mid t)\,\pi(t)\,dt} \;\propto\; \text{likelihood} \times \text{prior}.$$

> [!tip] In plain words
> Each candidate value gets a score, likelihood times prior. Dividing by the total of all scores (∫) makes them sum to 1. The sign ∝ means "proportional to". If there are two candidates with scores 0.06 and 0.02, they end at 0.75 and 0.25.

For a discrete parameter (a genotype, a tree topology) the integral is a sum and $\pi(\theta \mid x)$ is a **posterior probability**.[^gelman][^1805] Its common point summaries are the posterior mean, median and mode; the posterior probability of any statement about $\theta$ is the posterior mass of the set where it holds.[^6041][^gelman]

## Why it matters

- **Genotype posteriors.** A probabilistic caller computes the posterior of each genotype at each site and reports the most probable one with a measure of confidence ([[Variant Calling]]).[^nielsen]
- **Posterior probability of a clade.** Bayesian phylogenetics summarizes its posterior over trees by clade probabilities and credible sets of trees; the posterior probability of a tree can be read as the probability that it is correct, under the model and the prior.[^huelsenbeck] These are the numbers printed on the nodes of Bayesian trees ([[Bayesian Phylogenetics]]).
- **Estimates with uncertainty.** An allele fraction, a mutation rate or a divergence time is reported as a posterior summary with an interval ([[Credible Interval]]).
- **Derived quantities for free.** With posterior samples, any function of the parameters (a ratio of rates, the probability that one gene is more variable than another) gets its own posterior by computing the function on each sample.

## Core (L2)

### Three ways to get a posterior

| Method | When | Example |
|---|---|---|
| Closed form | [[Conjugate Prior|Conjugate]] prior and likelihood | Beta prior and binomial reads give a Beta posterior |
| Grid | One or two continuous parameters, or a short list of discrete values | Genotypes RR, RA, AA; an allele fraction on 2,000 grid points |
| Sampling | Many parameters, or a huge discrete space such as trees | [[Markov Chain Monte Carlo]] over topologies and branch lengths |

The grid recipe is the computational form of [[Bayes' Theorem]]: evaluate prior × likelihood at each grid value, divide by the sum.[^1805] Sampling methods produce draws $\theta^{(1)}, \dots, \theta^{(S)}$ from the posterior without ever computing its normalizing constant; summaries are then averages over draws.

### Point summaries and what they optimize

![[posterior-mean-median-mode.svg]]

| Summary | Definition | Best under the loss |
|---|---|---|
| Posterior mean | $\mathbb{E}[\theta \mid x]$ | squared error $(\theta - a)^2$ |
| Posterior median | value with half the mass on each side | absolute error $\lvert\theta - a\rvert$ |
| Posterior mode (MAP) | $\arg\max_\theta \pi(\theta \mid x)$ | 0-1 loss (for a discrete parameter) |

A **Bayes estimator** is the action $a$ that minimizes the posterior expected loss; the mean, the median and the mode are the Bayes estimators for these three losses.[^6041][^gelman] The spread is summarized by the posterior standard deviation and by intervals ([[Credible Interval]]); the mode alone is the subject of [[Maximum A Posteriori Estimation]].

For a symmetric, single-peaked posterior the three coincide. They separate when the posterior is skewed, which is the rule near the boundaries of a parameter space: an allele fraction close to 0, a rate close to 0, a short branch. In the figure (toy data: 2 alternative reads out of 19, flat prior, posterior $\mathrm{Beta}(3, 18)$), the mode is 0.105 (the observed fraction 2/19), the median 0.131 and the mean 0.143 ([[Beta Distribution#Core (L2)]] gives the formulas).

### The posterior is a compromise

The posterior combines prior and data in proportion to their information. For conjugate models the posterior mean is literally a weighted average of the prior mean and the data estimate, with weights equal to the prior's effective sample size and the number of observations ([[Conjugate Prior]]). More data means more weight on the data and a narrower posterior.

### Bio: the posterior probability of a genotype

At a site with 2 alternative reads out of 6 (Q30, heterozygosity prior $\theta = 0.001$), the posterior is $P(RR) = 0.0071$, $P(RA) = 0.9929$, $P(AA) < 10^{-6}$ ([[Bayesian Inference#Computational representation]]). Its summaries:

- **Call (mode):** RA, the Bayes action under 0-1 loss.
- **Probability of error:** $1 - 0.9929 = 0.0071$, or $-10\log_{10} 0.0071 = 21.5$ on the Phred scale.
- **Posterior mean of the number of alternative alleles:** $0 \times 0.0071 + 1 \times 0.9929 + 2 \times 0 = 0.993$, a summary that keeps the uncertainty instead of rounding it away.

### Bio: the posterior probability of a clade

With tree topologies $\tau$ as the parameter, the posterior probability of a clade $C$ is the total posterior mass of the trees that contain it:

$$P(C \mid \text{data}) = \sum_{\tau \ni C} P(\tau \mid \text{data}).$$

> [!tip] In plain words
> Go through all the trees, keep those in which the group $C$ appears, and add up their probabilities (Σ). If the trees that contain it have probabilities 0.5, 0.2 and 0.1, the clade gets 0.8.

The number of topologies explodes with the number of taxa, so the sum cannot be enumerated; MCMC samples trees in proportion to their posterior, and the posterior probability of a clade is estimated by the fraction of sampled trees that contain it.[^huelsenbeck][^felsenstein] Two consequences: a clade can have a high posterior even when no single tree does, because it collects mass from many trees; and the estimate carries Monte Carlo error, larger than the binomial formula suggests because successive MCMC samples are correlated (see the [[#Worked example]]).

## Advanced (L3)

- **Marginal posteriors.** With several parameters, the posterior of one of them integrates out the others (the **nuisance parameters**): $\pi(\theta_1 \mid x) = \int \pi(\theta_1, \theta_2 \mid x)\,d\theta_2$.[^gelman] A clade probability marginalizes over branch lengths and substitution parameters; with samples, marginalizing means simply ignoring the other coordinates.
- **Normal approximation.** Around its mode $\hat\theta$, a posterior is approximately normal with variance $[-\tfrac{d^2}{d\theta^2}\ln \pi(\theta \mid x)]^{-1}$ evaluated at $\hat\theta$, and the approximation improves with data.[^gelman] It fails for skewed posteriors near a boundary: for $\mathrm{Beta}(3, 18)$ it gives $P(p > 0.25) = 0.020$ instead of 0.091 and puts 7 % of its mass below 0 (Exercise 6).
- **What the posterior does not know.** Posterior probabilities are conditional on the model and the prior. Under a misspecified substitution model or a wrong genotype error model, a posterior can be confidently wrong. Clade posteriors and bootstrap proportions are different quantities computed under different logics and need not agree ([[Phylogenetic Bootstrap]]).[^felsenstein]
- **Summaries of trees.** The single most probable topology (the MAP tree) can carry little posterior mass when the posterior is spread over many trees. A majority-rule consensus of the sampled trees, annotated with clade probabilities, and a credible set of trees (the smallest set of topologies whose total posterior reaches, say, 95 %) describe the uncertainty better.[^huelsenbeck][^yang]

## Mathematical representation

- **Posterior.** $\pi(\theta \mid x) = f(x \mid \theta)\,\pi(\theta)/m(x)$, with $m(x) = \int f(x \mid t)\,\pi(t)\,dt$.
- **Posterior expectation of a function.** $\mathbb{E}[g(\theta) \mid x] = \int g(\theta)\,\pi(\theta \mid x)\,d\theta \approx \frac{1}{S}\sum_{s=1}^S g(\theta^{(s)})$ for posterior draws $\theta^{(s)}$. The probability of a set $A$ is the case $g = \mathbf{1}_A$: $P(\theta \in A \mid x) \approx \frac{1}{S}\#\{s : \theta^{(s)} \in A\}$.
- **Bayes estimator.** $\delta(x) = \arg\min_a \mathbb{E}[L(\theta, a) \mid x]$.
  - Squared loss: $\frac{d}{da}\mathbb{E}[(\theta - a)^2 \mid x] = -2(\mathbb{E}[\theta \mid x] - a) = 0$ gives $a = \mathbb{E}[\theta \mid x]$.
  - Absolute loss: $\frac{d}{da}\mathbb{E}[\lvert\theta - a\rvert \mid x] = P(\theta < a \mid x) - P(\theta > a \mid x) = 0$ gives the median.
  - 0-1 loss on a discrete space: expected loss $1 - \pi(a \mid x)$, minimized by the mode.
- **Clade posterior.** $P(C \mid x) = \sum_\tau \mathbf{1}[C \in \tau]\,P(\tau \mid x) \approx \frac{1}{S}\sum_s \mathbf{1}[C \in \tau^{(s)}]$.
- **Monte Carlo error.** For $S$ independent draws, the standard error of an estimated probability $\hat P$ is $\sqrt{\hat P(1-\hat P)/S}$; correlated MCMC draws behave like fewer, the effective sample size.

## Computational representation

The allele-fraction posterior by grid, in closed form and by sampling, then clade probabilities from a sample of trees (all data invented):

```python
import math
import random
from collections import Counter
from scipy import stats

# 1. Posterior of an allele fraction p: flat prior, 2 alternative reads out of 19 (invented)
n, k = 19, 2
grid = [(i + 0.5) / 2000 for i in range(2000)]
w = [p ** k * (1 - p) ** (n - k) for p in grid]                 # flat prior x likelihood
z = sum(w)
post = [wi / z for wi in w]                                      # normalized grid posterior
mean = sum(p * q for p, q in zip(grid, post))
sd = math.sqrt(sum((p - mean) ** 2 * q for p, q in zip(grid, post)))
cum, median = 0.0, None
for p, q in zip(grid, post):
    cum += q
    if median is None and cum >= 0.5:
        median = p
mode = grid[max(range(len(grid)), key=post.__getitem__)]
tail = sum(q for p, q in zip(grid, post) if p > 0.25)
print(f"grid : mean {mean:.4f} median {median:.4f} mode {mode:.4f} sd {sd:.4f} P(p > 0.25) {tail:.4f}")
B = stats.beta(k + 1, n - k + 1)                                 # closed form: Beta(3, 18)
print(f"exact: mean {B.mean():.4f} median {B.median():.4f} mode {k / n:.4f} sd {B.std():.4f} P(p > 0.25) {B.sf(0.25):.4f}")

rng = random.Random(7)
draws = sorted(rng.betavariate(k + 1, n - k + 1) for _ in range(20_000))
print(f"draws: mean {sum(draws) / len(draws):.4f} median {draws[len(draws) // 2]:.4f} "
      f"P(p > 0.25) {sum(d > 0.25 for d in draws) / len(draws):.4f}")

# 2. Clade posteriors from an invented sample of 1,000 rooted trees (outgroup O; ingroup A, B, C, D)
topology_counts = {
    "((A,B),(C,D))": (620, [{"A", "B"}, {"C", "D"}]),
    "(((A,B),C),D)": (210, [{"A", "B"}, {"A", "B", "C"}]),
    "((A,C),(B,D))": (120, [{"A", "C"}, {"B", "D"}]),
    "(((A,B),D),C)": (50, [{"A", "B"}, {"A", "B", "D"}]),
}
sample = []
for newick, (count, clades) in topology_counts.items():
    sample += [frozenset(frozenset(c) for c in clades)] * count
rng.shuffle(sample)
clade_freq = Counter(c for tree in sample for c in tree)
for clade, c in clade_freq.most_common():
    f = c / len(sample)
    print(f"clade {''.join(sorted(clade)):4s} posterior {f:.3f}  (MC s.e. if draws independent {math.sqrt(f * (1 - f) / len(sample)):.3f})")
print("sampled topologies containing clade AB:", sorted(nw for nw, (c, cl) in topology_counts.items() if {"A", "B"} in cl))
```

```text
grid : mean 0.1429 median 0.1313 mode 0.1052 sd 0.0746 P(p > 0.25) 0.0913
exact: mean 0.1429 median 0.1315 mode 0.1053 sd 0.0746 P(p > 0.25) 0.0913
draws: mean 0.1427 median 0.1310 P(p > 0.25) 0.0921
clade AB   posterior 0.880  (MC s.e. if draws independent 0.010)
clade CD   posterior 0.620  (MC s.e. if draws independent 0.015)
clade ABC  posterior 0.210  (MC s.e. if draws independent 0.013)
clade AC   posterior 0.120  (MC s.e. if draws independent 0.010)
clade BD   posterior 0.120  (MC s.e. if draws independent 0.010)
clade ABD  posterior 0.050  (MC s.e. if draws independent 0.007)
sampled topologies containing clade AB: ['(((A,B),C),D)', '(((A,B),D),C)', '((A,B),(C,D))']
```

The grid and the exact Beta agree to the grid resolution; the 20,000 draws agree within Monte Carlo error. Each tree is stored as its set of clades, so counting clades is counting set members; real programs parse the sampled trees from Newick files and do the same.

## Worked example

> [!example] Clade probabilities from 1,000 sampled trees
> An MCMC run over the rooted trees of four ingroup taxa (A, B, C, D, outgroup O) returned 1,000 trees after burn-in (invented counts): `((A,B),(C,D))` 620 times, `(((A,B),C),D)` 210, `((A,C),(B,D))` 120, `(((A,B),D),C)` 50.
> 1. **Tree posteriors.** Estimated by frequencies: 0.62, 0.21, 0.12, 0.05. The MAP tree is `((A,B),(C,D))`.
> 2. **Clade AB.** Present in the first, second and fourth trees: $0.62 + 0.21 + 0.05 = 0.88$. Higher than the posterior of any single tree: the clade is supported even where the rest of the tree is uncertain.
> 3. **Clade CD.** Only in the first tree: 0.62. On a consensus tree, the AB node would be labelled 0.88 and the CD node 0.62.
> 4. **95 % credible set of trees.** Sort by posterior and accumulate: $0.62 + 0.21 = 0.83$, $+ 0.12 = 0.95$. Three topologies are needed, one of which does not contain AB.
> 5. **Monte Carlo error.** For independent draws, $\mathrm{SE}(0.88) = \sqrt{0.88 \times 0.12/1000} = 0.010$. If the chain's 1,000 trees were worth only 100 independent draws, the standard error would be 0.032: a second run that gives 0.82 would not contradict this one. Compare independent runs before trusting the second decimal ([[Markov Chain Monte Carlo]]).

## Common misconceptions

> [!warning] "The posterior mode is the answer"
> It is the best guess under 0-1 loss only. For a skewed posterior the mode can sit far from where most of the mass is; in high dimensions (a tree with hundreds of branch lengths) the region around the mode can hold a negligible share of the posterior. Report the summary that matches the question, with its uncertainty.

> [!warning] "A clade posterior of 0.95 is the same as 95 % bootstrap support"
> The posterior is the probability that the clade is true given the model, the prior and the data; the bootstrap proportion measures how often the clade is recovered when the alignment columns are resampled. They are computed under different logics and are not on the same scale ([[Phylogenetic Bootstrap]]).[^felsenstein]

> [!warning] "The posterior is the normalized likelihood"
> Only under a flat prior, and then only in the parameterization where the prior is flat: normalizing the likelihood of $p$ and of $\mathrm{logit}\,p$ gives two different "posteriors" ([[Likelihood Function#Advanced (L3)]]).

> [!warning] "A posterior probability is the probability of being right, full stop"
> It is conditional on the model. Under an inadequate substitution model or with correlated read errors, posteriors can be high for wrong answers. Their calibration is an empirical question.

## Exercises

> [!question] Exercise 1 (L2)
> A mutation rate (mutations per Mb) has posterior $\mathrm{Gamma}(13, \text{rate } 4)$. Give its mean, mode and standard deviation, and order mean, median and mode without computing the median.

> [!success]- Solution
> For $\mathrm{Gamma}(\alpha, \beta)$ with rate $\beta$: mean $\alpha/\beta = 3.25$, mode $(\alpha - 1)/\beta = 3.0$, SD $\sqrt{\alpha}/\beta = 0.901$ ([[Gamma Distribution]]). The posterior is right-skewed, so mode < median < mean; numerically the median is 3.167.

> [!question] Exercise 2 (L2)
> A caller reports $P(RR) = 0.0071$, $P(RA) = 0.9929$, $P(AA) \approx 0$. Give the call, its probability of error on the Phred scale, and the posterior mean number of alternative alleles. Which summary would you pass to an association test, and why?

> [!success]- Solution
> Call RA; error $0.0071$, Phred $-10\log_{10} 0.0071 = 21.5$; posterior mean $0.993$ alternative alleles. The posterior mean keeps the uncertainty: a site with $P(RA) = 0.6$ contributes 0.6 instead of a full heterozygote, so uncertain calls do not count as certain ones.

> [!question] Exercise 3 (L2)
> From the sample of the [[#Worked example]], give the posterior probabilities of clade ABC, of "AB and CD both present", and of "AB present given that CD is absent".

> [!success]- Solution
> ABC: only in `(((A,B),C),D)`, 0.21. AB and CD: only the first tree, 0.62. CD absent: trees 2, 3, 4, mass $0.21 + 0.12 + 0.05 = 0.38$; among them AB is present in trees 2 and 4, mass 0.26; conditional probability $0.26/0.38 = 0.68$. With samples, any such question is answered by counting.

> [!question] Exercise 4 (L3, Python)
> Using the 20,000 draws of the allele-fraction posterior from the code above, find numerically the value of $a$ on a grid of step 0.001 that minimizes the average squared loss and the one that minimizes the average absolute loss. Compare with the mean and the median, then prove the squared-loss result.

> [!success]- Solution
> ```python
> grid_a = [i / 1000 for i in range(301)]
> sq = min(grid_a, key=lambda a: sum((d - a) ** 2 for d in draws[::10]))
> ab = min(grid_a, key=lambda a: sum(abs(d - a) for d in draws[::10]))
> print(f"argmin squared loss {sq:.3f}  argmin absolute loss {ab:.3f}")
> ```
> Output: `argmin squared loss 0.143  argmin absolute loss 0.131` (every 10th draw keeps the run short), the posterior mean and median. Proof: $\mathbb{E}[(\theta - a)^2 \mid x] = \mathrm{Var}(\theta \mid x) + (\mathbb{E}[\theta \mid x] - a)^2$, minimal when the second term vanishes.

> [!question] Exercise 5 (L3, Python)
> Two tumours (invented data) show 12 and 25 mutations in the same 3 Mb target. With a $\mathrm{Gamma}(1, \text{rate } 1)$ prior on each rate per Mb, the posteriors are $\mathrm{Gamma}(13, 4)$ and $\mathrm{Gamma}(26, 4)$ ([[Conjugate Prior]]). By sampling, compute $P(\lambda_B > \lambda_A \mid \text{data})$ and a 95 % interval for $\lambda_B / \lambda_A$.

> [!success]- Solution
> ```python
> ra = [rng.gammavariate(1 + 12, 1 / (1 + 3)) for _ in range(50_000)]   # shape, scale = 1 / rate
> rb = [rng.gammavariate(1 + 25, 1 / (1 + 3)) for _ in range(50_000)]
> ratio = sorted(b / a for a, b in zip(ra, rb))
> print(f"P(rate_B > rate_A) = {sum(r > 1 for r in ratio) / len(ratio):.4f}; "
>       f"ratio median {ratio[len(ratio) // 2]:.2f}, 95 % interval {ratio[int(0.025 * len(ratio))]:.2f} to {ratio[int(0.975 * len(ratio))]:.2f}")
> ```
> Output (continuing the seeded generator of the main code): `P(rate_B > rate_A) = 0.9826; ratio median 2.01, 95 % interval 1.04 to 4.10`. The ratio has no simple closed-form posterior, but its samples are just the ratios of the samples. The interval is wide: 37 mutations in total pin the ratio down only to within a factor of 4.

> [!question] Exercise 6 (L3)
> Approximate the $\mathrm{Beta}(3, 18)$ posterior by a normal centred at its mode with variance from the curvature of the log-density. Compute $P(p > 0.25)$ and $P(p < 0)$ under the approximation, and explain the failure.

> [!success]- Solution
> $\ln \pi = 2\ln p + 17\ln(1-p) + c$; mode $2/19 = 0.1053$; $-\frac{d^2}{dp^2}\ln\pi = \frac{2}{p^2} + \frac{17}{(1-p)^2} = 201.7$ at the mode, so SD $= 0.0704$ (exact 0.0746). $P(p > 0.25) = P(Z > 2.06) = 0.020$ against the exact 0.091, and $P(p < 0) = 0.067$ for an impossible region. The posterior is skewed and bounded at 0; the normal is symmetric and unbounded. The approximation becomes good only when the posterior is narrow relative to its distance from the boundary, that is with much more data.

## Mastery checklist

- [ ] 1 Recognized: I can define the posterior and name its usual summaries.
- [ ] 2 Understood: I can explain which loss each summary minimizes, why they differ for skewed posteriors, and what a clade posterior is.
- [ ] 3 Practiced: I can compute a posterior on a grid, in closed form and from samples, and estimate probabilities of statements and of derived quantities by counting draws.
- [ ] 4 Applied: In [[10-genomic-pipeline]], I summarized genotype posteriors as calls, error probabilities and expected allele counts; on a published Bayesian tree, I recomputed clade posteriors from the sampled trees.
- [ ] 5 Explained: I can teach the decision-theoretic view of posterior summaries, marginalization, the limits of normal approximations and of model-conditional probabilities, and the difference between clade posteriors and bootstrap support.

## References

[^gelman]: [[Bayesian Data Analysis (Gelman)]], 3rd ed. (2013), fundamentals part (posterior distributions and their summaries, marginal posteriors in multiparameter models, normal approximation to the posterior).
[^1805]: [[MIT 18.05 - Introduction to Probability and Statistics]], Spring 2022, Bayesian statistics part (Bayesian updating with discrete and continuous priors; updating tables).
[^6041]: [[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]], inference part (Bayesian estimation: the MAP rule and the conditional expectation estimator).
[^huelsenbeck]: [[Huelsenbeck 2001 - Bayesian Inference of Phylogeny and Its Impact on Evolutionary Biology]], *Science* 294:2310-2314: posterior probabilities of trees, MCMC, clade probabilities and credible sets of trees.
[^felsenstein]: [[Inferring Phylogenies (Felsenstein)]], part on Bayesian inference of trees and on the bootstrap.
[^yang]: [[Molecular Evolution (Yang)]], 2014, Bayesian phylogenetics chapters (summarizing the posterior of trees).
[^nielsen]: [[Nielsen 2011 - Genotype and SNP Calling from Next-Generation Sequencing Data]], *Nature Reviews Genetics* 12(6):443-451: genotype posteriors and the confidence of calls.
