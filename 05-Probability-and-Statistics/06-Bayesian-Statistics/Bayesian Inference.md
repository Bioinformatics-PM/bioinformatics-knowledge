---
aliases:
  - Bayesian Updating
  - Bayesian Analysis
  - Bayesian Reasoning
  - Inférence bayésienne
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Bayes' Theorem]]"
  - "[[Statistical Model]]"
  - "[[Likelihood Function]]"
  - "[[Maximum Likelihood Estimation]]"
related:
  - "[[Prior Distribution]]"
  - "[[Posterior Distribution]]"
  - "[[Conjugate Prior]]"
  - "[[Credible Interval]]"
  - "[[Maximum A Posteriori Estimation]]"
  - "[[Confidence Interval]]"
  - "[[Genotype Likelihood]]"
  - "[[Variant Calling]]"
  - "[[Heterozygosity]]"
  - "[[Inductive Reasoning]]"
  - "[[Occam's Razor]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[MIT 18.05 - Introduction to Probability and Statistics]]"
  - "[[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]]"
  - "[[Bayesian Data Analysis (Gelman)]]"
  - "[[Information Theory, Inference, and Learning Algorithms (MacKay)]]"
  - "[[Nielsen 2011 - Genotype and SNP Calling from Next-Generation Sequencing Data]]"
  - "[[Huelsenbeck 2001 - Bayesian Inference of Phylogeny and Its Impact on Evolutionary Biology]]"
  - "[[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]]"
  - "[[Auton 2015 - A Global Reference for Human Genetic Variation]]"
  - "[[Nurk 2022 - The Complete Sequence of a Human Genome]]"
  - "[[Principles of Population Genetics (Hartl)]]"
---

# Bayesian Inference

> [!abstract]
> Bayesian inference treats an unknown quantity (a genotype, an allele frequency, a tree) as uncertain, describes that uncertainty with a prior distribution, and uses [[Bayes' Theorem]] to turn prior plus data into a posterior distribution: a direct answer to "how probable is each value, given what I observed?".

## Definition

In **Bayesian inference** the parameter $\theta$ of a [[Statistical Model]] is a random variable. Its **prior distribution** $\pi(\theta)$ expresses what is known before the data; the model gives the probability of the data $x$ for each value, $f(x \mid \theta)$, which read as a function of $\theta$ is the [[Likelihood Function]]. Conditioning on the observed $x$ gives the **posterior distribution**

$$\pi(\theta \mid x) = \frac{f(x \mid \theta)\,\pi(\theta)}{m(x)}, \qquad m(x) = \int f(x \mid t)\,\pi(t)\,dt \quad (\text{a sum for discrete } \theta),$$

and every conclusion (estimates, intervals, probabilities of hypotheses, decisions, predictions) is drawn from it. Probability here measures uncertainty about $\theta$, not only long-run frequencies of data.[^1805][^gelman][^6041]

> [!tip] In plain words
> For each possible value of $\theta$, multiply how well it predicts the data by how plausible it was before. Then divide by $m(x)$, the total of these products over all values (∫ adds them up), so that the whole posterior sums to 1.

## Why it matters

- **Genotype calling.** Callers combine genotype likelihoods computed from reads and base qualities with a genotype prior, and report the most probable genotype with a measure of confidence; fixed read-count thresholds fail at low depth.[^nielsen] This is the core of [[Variant Calling]] in [[10-genomic-pipeline]], and the running example below.
- **Bayesian phylogenetics.** Tree inference programs report the posterior probability of trees and of clades, read as the probability that a tree is correct under the model and the prior ([[Posterior Distribution]], [[Markov Chain Monte Carlo]]).[^huelsenbeck]
- **Few replicates, many genes.** Differential expression tools stabilize gene-wise dispersions and fold changes by sharing information across genes, a Bayesian idea estimated from the data ([[Empirical Bayes]]).[^love]
- **Answers in the form people ask.** "What is the probability that this variant is real?" is a posterior probability; a [[P-Value]] or a [[Confidence Interval]] answers a different question.

## Core (L2)

### Prior, likelihood, posterior

```mermaid
flowchart LR
    P["Prior π(θ)<br/>knowledge before the data"] --> B["Bayes' theorem<br/>π(θ | x) ∝ f(x | θ) π(θ)"]
    M["Model f(x | θ)<br/>and observed data x"] --> B
    B --> Q["Posterior π(θ | x)"]
    Q --> S["Summaries<br/>mean, mode, interval"]
    Q --> D["Decisions<br/>call a genotype"]
    Q --> R["Predictions<br/>new data"]
    Q -.->|prior for the next data| P
```

1. **Write the model** $f(x \mid \theta)$: how the data would be generated if $\theta$ were known.
2. **Choose a prior** $\pi(\theta)$ ([[Prior Distribution]]).
3. **Multiply** prior by likelihood for every value of $\theta$; **normalize** by $m(x)$. Factors of $f$ that do not depend on $\theta$ cancel, so the posterior is usually computed up to a constant: $\pi(\theta \mid x) \propto f(x \mid \theta)\,\pi(\theta)$.[^1805]
4. **Use the posterior**: summarize it ([[Posterior Distribution]], [[Credible Interval]], [[Maximum A Posteriori Estimation]]), act on it, or predict with it.

The posterior after one batch of data is the prior for the next; with data conditionally independent given $\theta$, updating in steps or all at once gives the same posterior ([[Bayes' Theorem#Deeper (L2)]]). This is induction made quantitative ([[Inductive Reasoning]]).

### Bio: a genotype prior from heterozygosity

[[Bayes' Theorem#Core (L1)]] computes genotype posteriors with a Hardy-Weinberg prior built from a known allele frequency $q$. At a site with no catalogued variant there is no $q$, only a genome-wide expectation: the per-site **heterozygosity** $\theta$, the probability that two chromosomes drawn from the population differ at a given site ([[Heterozygosity]]). With alleles R (reference) and A (alternative), a simple neutral argument ([[#Mathematical representation]]) gives

$$P(RR) = 1 - \tfrac{3}{2}\theta, \qquad P(RA) = \theta, \qquad P(AA) = \tfrac{\theta}{2}.$$

> [!tip] In plain words
> Three chances that add up to 1. Most sites match the reference on both chromosomes, and one different copy is twice as likely as two. With a made-up $\theta$ of 0.01, they are 98.5 %, 1 % and 0.5 %.

**Sanity check against real genomes.** The prior predicts that a genome differs from the reference at a fraction $\tfrac32\theta$ of sites. A typical human genome differs from the reference at 4.1 to 5.0 million sites,[^auton] out of about $3.055 \times 10^9$ bp,[^nurk] which gives $\theta \approx 0.0009$ to $0.0011$ (code below): $\theta = 0.001$ is a sensible genome-wide prior for humans. Under it, a site is heterozygous a priori with odds of about 1 to 1,000.

**The reads.** Each read samples one of the two chromosome copies at random and is misread with probability $e$ (Phred $Q = -10\log_{10} e$), a wrong base being any of the other three with equal probability; reads are independent given the genotype ([[Genotype Likelihood]]).[^nielsen] One alternative read multiplies the odds RA:RR by $\frac{1/2 - e/3}{e/3} \approx 1{,}499$ at Q30; one reference read multiplies them by $\frac{1/2 - e/3}{1 - e} \approx 0.5$.

### Bayesian and frequentist answers side by side

| | Frequentist | Bayesian |
|---|---|---|
| The parameter $\theta$ | fixed, unknown constant | random variable with a distribution |
| Probability describes | long-run frequencies of data under repeated sampling | uncertainty about anything unknown, data or parameter |
| Uses a prior | no | yes, explicitly |
| Typical output | estimator and its sampling distribution, [[Confidence Interval]], [[P-Value]] | posterior distribution, [[Credible Interval]], posterior probability of a hypothesis |
| Conditions on | the hypothesis, averaging over data that could have been seen | the data actually observed |
| Main computation | optimization (maximize the likelihood) | integration (normalize, average over $\theta$) |

The table follows the side-by-side presentation of MIT 18.05.[^1805][^6041] At a site read at Q30 with $\theta = 0.001$, the two schools give these answers (code below):

| Reads (alt / depth) | MLE genotype | p-value of "RR" | $P(RA \mid \text{reads})$ | Bayesian call |
|---|---|---|---|---|
| 1 / 1 | AA | $3.3 \times 10^{-4}$ | 0.375 (and $P(AA) = 0.375$) | RA, very uncertain |
| 1 / 4 | RA | $1.3 \times 10^{-3}$ | 0.158 | RR |
| 2 / 6 | RA | $1.7 \times 10^{-6}$ | 0.993 | RA |
| 1 / 20 | RR | $6.6 \times 10^{-3}$ | $< 10^{-5}$ | RR |

Three lessons. The [[Maximum Likelihood Estimation|maximum likelihood]] genotype ignores the 1:1,000 base rate and calls a heterozygote from a single alternative read. The p-value of the reference genotype is "significant" in every row, even in the last one where RR is also the maximum likelihood genotype: it measures how surprising the reads are under RR, not whether another genotype explains them better. The posterior weighs all genotypes and the base rate at once; it demands a second independent alternative read before calling a heterozygote at low depth.

## Advanced (L3)

- **The prior washes out.** As data accumulate, the posterior concentrates around the maximum likelihood estimate and becomes approximately normal with variance close to the inverse Fisher information; credible and confidence intervals then nearly coincide.[^gelman] The schools disagree where information is thin: low depth, rare events, many parameters per observation. How fast the prior fades depends on its strength (Exercise 4).
- **The marginal likelihood.** $m(x)$ is irrelevant for the posterior of $\theta$ but central for comparing models: it is the probability of the data averaged over the prior, which automatically penalizes models that spread their predictions over many possible data sets ([[Bayes Factor]], [[Occam's Razor]]).[^mackay] Unlike the posterior, it stays sensitive to the prior however much data there is.
- **Decisions.** Calling a genotype is an action. Choosing the action that minimizes the posterior expected loss gives the posterior mode under 0-1 loss, the mean under squared loss, the median under absolute loss ([[Posterior Distribution]]). A caller that must avoid false variants can use an asymmetric loss, which raises the posterior needed to call RA.
- **The model is part of the prior.** The posterior is exact only within the model. In the table above, 3 alternative reads out of 20 give $P(RA) = 0.963$ even though a heterozygote would show about 10: the model knows only RR, RA and AA, so a mapping artifact or a subclonal variant is forced into one of them. Duplicated reads that share one error break the independence assumption and manufacture confidence ([[Bayes' Theorem#Common misconceptions]]).
- **Computation.** Closed forms exist only for [[Conjugate Prior|conjugate]] pairs; one or two parameters can be handled on a grid; anything larger, such as a tree with branch lengths and substitution parameters, needs sampling ([[Markov Chain Monte Carlo]], [[Metropolis-Hastings Algorithm]]) or approximation ([[Variational Inference]]).

## Frontier (M1)

- **Bayesian workflow.** Applied Bayesian analysis is iterative: build a model, fit it, check it against the data, improve it.[^gelman-wf] The checking step uses the [[Posterior Predictive Distribution]]; the models are increasingly written in a [[Probabilistic Programming]] language.
- **Priors learned from the population.** With many samples, a caller can estimate the allele frequency at each site from all individuals and use it as the prior for each one, so that samples borrow strength from each other.[^nielsen] Estimating the prior from the data in this way is [[Empirical Bayes]]; giving it its own distribution makes a [[Bayesian Hierarchical Model]].

## Mathematical representation

- **Ingredients.** Parameter space $\Theta$; prior density $\pi(\theta)$ on $\Theta$; sampling model $f(x \mid \theta)$, the same function as $f(x; \theta)$ of the [[Likelihood Function]], now read as a conditional density.
- **Joint model.** $p(x, \theta) = f(x \mid \theta)\,\pi(\theta)$. The posterior is its conditional $\pi(\theta \mid x) = p(x, \theta)/m(x)$ and the marginal likelihood is its other marginal, $m(x) = \int_\Theta p(x, \theta)\,d\theta$.
- **Log form.** $\ln \pi(\theta \mid x) = \ell(\theta) + \ln \pi(\theta) - \ln m(x)$: log-likelihood plus log-prior, up to a constant. With a flat prior the posterior mode is the maximum likelihood estimate ([[Maximum A Posteriori Estimation]]).
- **Genotype posterior.** Genotypes $g \in \{RR, RA, AA\}$ with prior $\pi_g$; $k$ alternative and $n - k$ reference reads with error $e$; $a_g = P(A \mid g)$ equal to $e/3$, $\tfrac12 - \tfrac{e}{3}$, $1 - e$, and $r_g = P(R \mid g)$ equal to $1 - e$, $\tfrac12 - \tfrac{e}{3}$, $e/3$. Then
$$P(g \mid k, n) = \frac{a_g^{\,k}\, r_g^{\,n-k}\,\pi_g}{\sum_h a_h^{\,k}\, r_h^{\,n-k}\,\pi_h},$$
the binomial coefficient having cancelled.
  > [!tip] In plain words
  > For each genotype, multiply the chance of every read seen, alternative or reference, then multiply by the prior chance of that genotype. Divide by the total over the three genotypes, so that the chances add up to 1. The largest one is the best supported.
- **Deriving the heterozygosity prior.** Take the individual's two chromosomes and the reference as three sequences from the same population, and assume at most one mutation per site in their history (infinite sites). Their unrooted genealogy is a star with three branches, and a mutation on branch $i$ makes sequence $i$ differ from the other two. The three sequences are exchangeable, so each branch carries a mutation at a given site with the same probability $u$. Two sequences differ when the mutation is on one of their two branches: $2u = \theta$, so $u = \theta/2$. The individual is RA when the mutation is on either of its own branches (probability $\theta$), AA when it is on the reference branch ($\theta/2$), and RR otherwise ($1 - \tfrac32\theta$). Under mutation-drift equilibrium the expected heterozygosity is $\theta_{\text{pop}}/(1 + \theta_{\text{pop}}) \approx \theta_{\text{pop}}$ for small $\theta_{\text{pop}} = 4N_e\mu$, so the prior's $\theta$ is approximately the population-scaled mutation rate per site ([[Heterozygosity#Advanced (L3)]]).[^hartl]

## Computational representation

The genotype posterior in log space, the frequentist quantities next to it, and the check of $\theta$ against real genomes:

```python
import math


def genotype_prior(theta: float) -> dict:
    """Genotype prior from the per-site heterozygosity theta (R = reference, A = alternative)."""
    return {"RR": 1 - 1.5 * theta, "RA": theta, "AA": theta / 2}


def read_prob(base: str, genotype: str, e: float) -> float:
    """P(read shows base | genotype): one chromosome copy at random, misread with prob. e."""
    return sum((1 - e) if allele == base else e / 3 for allele in genotype) / 2


def log_likelihood(n: int, k: int, genotype: str, e: float) -> float:
    """k alternative and n - k reference reads, independent given the genotype."""
    return k * math.log(read_prob("A", genotype, e)) + (n - k) * math.log(read_prob("R", genotype, e))


def posterior(log_prior: dict, log_lik: dict) -> dict:
    """Bayes on a finite set, in log space: normalize prior x likelihood."""
    log_joint = {h: log_prior[h] + log_lik[h] for h in log_prior}
    top = max(log_joint.values())
    z = sum(math.exp(v - top) for v in log_joint.values())
    return {h: math.exp(v - top) / z for h, v in log_joint.items()}


theta, e = 0.001, 0.001                       # heterozygosity prior; Q30 reads
prior = genotype_prior(theta)
print(" n  k | MLE  p-value(RR) | P(RR)   P(RA)   P(AA)  | call  Phred")
for n, k in [(1, 1), (4, 1), (6, 2), (10, 5), (20, 1), (20, 3)]:
    ll = {g: log_likelihood(n, k, g, e) for g in prior}
    mle = max(ll, key=ll.get)
    p_value = sum(math.comb(n, j) * (e / 3) ** j * (1 - e / 3) ** (n - j) for j in range(k, n + 1))
    post = posterior({g: math.log(p) for g, p in prior.items()}, ll)
    call = max(post, key=post.get)
    phred = -10 * math.log10(max(1 - post[call], 1e-300))
    print(f"{n:2d} {k:2d} | {mle}   {p_value:9.2e}  | {post['RR']:.4f}  {post['RA']:.4f}  {post['AA']:.4f} | {call}  {phred:5.1f}")

# Consistency check with a real genome: differences from the reference at 3*theta/2 of sites
genome = 3.055e9
for t in (0.0009, 0.001, 0.0011):
    print(f"theta = {t}: expected differing sites {1.5 * t * genome / 1e6:.2f} million")
print("theta implied by 4.1 and 5.0 million:", [round(m / (1.5 * genome), 5) for m in (4.1e6, 5.0e6)])
```

```text
 n  k | MLE  p-value(RR) | P(RR)   P(RA)   P(AA)  | call  Phred
 1  1 | AA    3.33e-04  | 0.2499  0.3751  0.3750 | RA    2.0
 4  1 | RA    1.33e-03  | 0.8419  0.1581  0.0000 | RR    8.0
 6  2 | RA    1.67e-06  | 0.0071  0.9929  0.0000 | RA   21.5
10  5 | RA    1.04e-15  | 0.0000  1.0000  0.0000 | RA  113.8
20  1 | RR    6.65e-03  | 1.0000  0.0000  0.0000 | RR   55.4
20  3 | RA    4.20e-08  | 0.0372  0.9628  0.0000 | RA   14.3
theta = 0.0009: expected differing sites 4.12 million
theta = 0.001: expected differing sites 4.58 million
theta = 0.0011: expected differing sites 5.04 million
theta implied by 4.1 and 5.0 million: [0.00089, 0.00109]
```

The last column expresses the posterior probability that the call is wrong on the Phred scale used for base qualities: 8.0 means a 16 % chance of error. Products of many small probabilities underflow, hence the logs and the subtraction of the maximum before exponentiating.

## Worked example

> [!example] One alternative read among four, then a second one
> Q30 reads ($e = 0.001$), prior $\theta = 0.001$, pileup `A R R R` (one alternative read).
>
> | $g$ | Prior | Likelihood | Prior × likelihood | Posterior |
> |---|---|---|---|---|
> | RR | 0.9985 | $\frac{e}{3}(1 - e)^3 = 3.323 \times 10^{-4}$ | $3.318 \times 10^{-4}$ | 0.842 |
> | RA | 0.0010 | $(\frac12 - \frac{e}{3})^4 = 6.233 \times 10^{-2}$ | $6.233 \times 10^{-5}$ | 0.158 |
> | AA | 0.0005 | $(1 - e)(\frac{e}{3})^3 = 3.70 \times 10^{-11}$ | $1.9 \times 10^{-14}$ | $\approx 0$ |
> | sum | 1 | | $3.942 \times 10^{-4}$ | 1 |
>
> 1. **Frequentist reading.** The likelihood is largest for RA (MLE = RA), and under RR at least one alternative read among four has probability $1 - (1 - e/3)^4 = 1.3 \times 10^{-3}$: RR is rejected at the 5 % level.
> 2. **Bayesian reading.** Likelihood ratio RA:RR $= 6.233 \times 10^{-2} / 3.323 \times 10^{-4} = 187.6$; prior odds $0.001/0.9985 = 1.0 \times 10^{-3}$; posterior odds $0.188$, so $P(RA \mid \text{reads}) = 0.188/1.188 = 0.158$. Call RR, with a 16 % chance of being wrong.
> 3. **Why they differ.** Heterozygous sites are about 1,000 times rarer than homozygous reference sites. A single sequencing error at Q30 is rare too, but not 1,000 times rarer than a heterozygote producing the observed pattern; the base rate decides.
> 4. **A fifth read, alternative.** It multiplies the odds by $1{,}499$: $0.188 \times 1{,}499 = 282$, so $P(RA) \approx 282/283 = 0.996$. Two independent alternative reads are very unlikely to be two errors; the prior is overcome.
> 5. **Report the posterior.** Writing out the three posterior probabilities, not just the call, lets a downstream analysis treat the 0.158 site and the 0.996 site differently.

## Common misconceptions

> [!warning] "Bayesian results are arbitrary because the prior is subjective"
> The prior is written down, so it can be criticized, checked against data (here, against the number of variants in real genomes) and varied to test sensitivity. With informative data the posterior forgets the prior; with weak data a frequentist answer is not neutral either: the MLE above calls a heterozygote from one read, implicitly treating all genotypes as equally likely.

> [!warning] "A small p-value for the reference genotype means the variant is probably real"
> The p-value is computed under RR alone. At 1 alternative read in 20, it is 0.0066, yet RR has both the highest likelihood and a posterior above 0.99999. Deciding needs the probability of the data under the alternatives and their prior probabilities ([[Bayes' Theorem#Deeper (L2)]]).

> [!warning] "A posterior probability of 0.996 means the call is right 99.6 % of the time"
> Only if the model is right: independent reads, a correct error rate, three genotypes, a well-calibrated $\theta$. PCR duplicates, mismapped reads or a wrong prior (another species, a tumour) make posteriors overconfident. Calibration must be checked against truth sets.

> [!warning] "Bayesian and frequentist methods disagree, so one of them is wrong"
> They answer different questions: the probability of the data under a hypothesis, and the probability of the hypothesis given the data. They agree closely when data are abundant and diverge, informatively, when data are scarce.

## Exercises

> [!question] Exercise 1 (L2)
> For a species with per-site heterozygosity $\theta = 0.008$ and a 500 Mb genome, give the genotype prior and the expected numbers of heterozygous and homozygous-alternative sites in one individual.

> [!success]- Solution
> $P(RA) = 0.008$, $P(AA) = 0.004$, $P(RR) = 1 - 0.012 = 0.988$. Expected sites: $0.008 \times 5 \times 10^8 = 4 \times 10^6$ heterozygous and $2 \times 10^6$ homozygous alternative. A prior set for humans ($\theta = 0.001$) would be 8 times too sceptical here and would miss heterozygotes at low depth.

> [!question] Exercise 2 (L2)
> A single Q30 read shows the alternative base. Explain why the MLE is AA while the posterior (code above) puts 0.375 on RA and 0.375 on AA. What does the Phred value 2.0 tell you?

> [!success]- Solution
> One alternative read has likelihood $1 - e = 0.999$ under AA and $0.4997$ under RA: AA explains it twice as well. The prior favours RA over AA by $\theta : \theta/2 = 2 : 1$, which exactly cancels, so RA and AA tie (RA wins by a hair). RR keeps 0.25 because its prior odds, about 1,000 times higher, compensate a likelihood about 1,500 times lower. Phred 2.0 means a 62.5 % chance that the call RA is wrong: no call should be made from one read.

> [!question] Exercise 3 (L3, Python)
> With $\theta = 0.001$, find for depth 10 and depth 20, at Q20 and at Q30, the range of alternative read counts $k$ for which $P(RA \mid \text{reads}) > 0.99$. Explain both ends of the range.

> [!success]- Solution
> Reuse `genotype_prior`, `log_likelihood` and `posterior` from the code above:
> ```python
> for q_phred in (20, 30):
>     err = 10 ** (-q_phred / 10)
>     for n in (10, 20):
>         ok = [k for k in range(n + 1)
>               if posterior({g: math.log(p) for g, p in prior.items()},
>                            {g: log_likelihood(n, k, g, err) for g in prior})["RA"] > 0.99]
>         print(f"Q{q_phred}, depth {n}: P(RA) > 0.99 for k in {ok[0]}..{ok[-1]}")
> ```
> ```text
> Q20, depth 10: P(RA) > 0.99 for k in 4..8
> Q20, depth 20: P(RA) > 0.99 for k in 5..16
> Q30, depth 10: P(RA) > 0.99 for k in 3..8
> Q30, depth 20: P(RA) > 0.99 for k in 4..17
> ```
> The lower end is set by RR: enough alternative reads are needed to beat the 1:1,000 prior odds, and more of them when errors are more frequent (Q20) or when more reference reads dilute the evidence (depth 20). The upper end is set by AA: with almost all reads alternative, the few reference reads look like errors on a homozygote. Both ends are asymmetric because the prior and the error model are.

> [!question] Exercise 4 (L3, Python)
> An allele frequency $p$ is estimated from $k$ alternative alleles among $n$ sampled chromosomes, with a flat prior or with a prior proportional to $p^{19}(1-p)^{179}$ (mean 0.1). On a grid of 1,000 values, compute both posterior means for $(n, k) = (10, 3), (100, 30), (1000, 300)$. How fast does the second prior wash out, and why?

> [!success]- Solution
> ```python
> grid = [(i + 0.5) / 1000 for i in range(1000)]
>
>
> def grid_posterior_mean(prior_pdf, n, k):
>     w = [prior_pdf(p) * p ** k * (1 - p) ** (n - k) for p in grid]
>     return sum(p * wi for p, wi in zip(grid, w)) / sum(w)
>
>
> flat = lambda p: 1.0
> skeptic = lambda p: p ** 19 * (1 - p) ** 179          # Beta(20, 180) kernel, prior mean 0.1
> for n, k in [(10, 3), (100, 30), (1000, 300)]:
>     print(f"n = {n:4d}, k = {k:3d}: flat {grid_posterior_mean(flat, n, k):.3f}  "
>           f"Beta(20,180) {grid_posterior_mean(skeptic, n, k):.3f}  MLE {k / n:.3f}")
> ```
> ```text
> n =   10, k =   3: flat 0.333  Beta(20,180) 0.110  MLE 0.300
> n =  100, k =  30: flat 0.304  Beta(20,180) 0.167  MLE 0.300
> n = 1000, k = 300: flat 0.300  Beta(20,180) 0.267  MLE 0.300
> ```
> The second prior carries the weight of 200 observations (a [[Beta Distribution]] with $a + b = 200$), so the data dominate only once $n \gg 200$: its share of the posterior mean is $200/(200 + n)$, still 1/6 at $n = 1000$. The flat prior is worth 2 observations and has almost vanished at $n = 100$. A prior's influence is measured in equivalent data, which [[Conjugate Prior|conjugate priors]] make explicit.

> [!question] Exercise 5 (M1)
> The derivation of the heterozygosity prior assumes that the reference genome is one more random chromosome from the individual's population. Give two situations where this fails and say how the prior should change.

> [!success]- Solution
> (1) The individual comes from a population more distant from the reference than the reference is from itself, for example another subspecies: the reference branch is longer, so $P(AA)$ should exceed $\theta/2$, possibly far exceeding $P(RA)$. (2) The reference carries rare or private alleles at some sites, or is a mosaic of a few individuals: at those sites most samples are AA, and a population allele-frequency prior is better than the genome-wide $\theta$ ([[Prior Distribution]]). In both cases the remedy is a prior estimated for the population studied, ideally from many samples at once ([[Empirical Bayes]]).

## Mastery checklist

- [ ] 1 Recognized: I can name the prior, the likelihood and the posterior, and write $\pi(\theta \mid x) \propto f(x \mid \theta)\,\pi(\theta)$.
- [ ] 2 Understood: I can explain why one alternative read calls a heterozygote by maximum likelihood but not under a heterozygosity prior, and what a p-value does not say.
- [ ] 3 Practiced: I can compute genotype posteriors in log space for any pileup and prior, and a grid posterior for one continuous parameter.
- [ ] 4 Applied: In [[10-genomic-pipeline]], I compared my own genotype posteriors with the calls and qualities of a standard caller on real reads, and checked their calibration on a truth set.
- [ ] 5 Explained: I can teach the differences between Bayesian and frequentist inference, when they agree, how fast a prior washes out, and how model violations make posteriors overconfident.

## References

[^1805]: [[MIT 18.05 - Introduction to Probability and Statistics]], Spring 2022, Bayesian statistics part (Bayesian updating with discrete and continuous priors; Bayesian and frequentist inference compared).
[^6041]: [[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]], inference part (Bayesian inference with the unknown as a random variable, classical inference with the unknown as a constant).
[^gelman]: [[Bayesian Data Analysis (Gelman)]], 3rd ed. (2013), fundamentals part (prior, likelihood and posterior; large-sample behaviour of the posterior and its relation to non-Bayesian methods).
[^gelman-wf]: [[Bayesian Data Analysis (Gelman)]], 3rd ed. (2013): Bayesian data analysis as building, fitting, checking and improving models.
[^mackay]: [[Information Theory, Inference, and Learning Algorithms (MacKay)]], inference part (Bayesian model comparison and the Occam factor).
[^nielsen]: [[Nielsen 2011 - Genotype and SNP Calling from Next-Generation Sequencing Data]], *Nature Reviews Genetics* 12(6):443-451: genotype likelihoods from base qualities, priors and probabilistic calling, the unreliability of thresholds at low depth, and the use of information from multiple individuals.
[^huelsenbeck]: [[Huelsenbeck 2001 - Bayesian Inference of Phylogeny and Its Impact on Evolutionary Biology]], *Science* 294:2310-2314.
[^love]: [[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]], *Genome Biology* 15(12):550: shrinkage of dispersions and fold changes by sharing information across genes.
[^auton]: [[Auton 2015 - A Global Reference for Human Genetic Variation]], *Nature* 526:68-74: a typical genome differs from the reference at 4.1 to 5.0 million sites.
[^nurk]: [[Nurk 2022 - The Complete Sequence of a Human Genome]], *Science*: T2T-CHM13, about $3.055 \times 10^9$ bp.
[^hartl]: [[Principles of Population Genetics (Hartl)]], 4th ed. (2006), heterozygosity under mutation-drift equilibrium (infinite-alleles model).
