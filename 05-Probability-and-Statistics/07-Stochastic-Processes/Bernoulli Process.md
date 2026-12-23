---
aliases:
  - Bernoulli Trials Process
  - Bernoulli Sequence
  - Processus de Bernoulli
tags:
  - type/concept
  - domain/statistics
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Stochastic Process]]"
  - "[[Bernoulli Distribution]]"
  - "[[Binomial Distribution]]"
  - "[[Geometric Distribution]]"
  - "[[Independence (Probability)]]"
related:
  - "[[Negative Binomial Distribution]]"
  - "[[Poisson Process]]"
  - "[[Random Walk]]"
  - "[[Markov Chain]]"
  - "[[Sequence Alignment]]"
  - "[[Jukes-Cantor Model]]"
  - "[[Among-Site Rate Variation]]"
projects:
  - "[[03-genome-diff]]"
sources:
  - "[[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]]"
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[Molecular Evolution (Yang)]]"
  - "[[Yang 1994 - Maximum Likelihood Phylogenetic Estimation with Variable Rates over Sites]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
---

# Bernoulli Process

> [!abstract]
> A Bernoulli process is an endless row of independent yes/no trials with the same success probability, such as "does this alignment site differ?" asked site after site: counts in a window are binomial and the gaps between successes are geometric.

## Definition

A **Bernoulli process** with parameter $p \in (0, 1)$ is a sequence $X_1, X_2, X_3, \dots$ of independent random variables, each equal to 1 ("success", "arrival") with probability $p$ and to 0 otherwise ([[Bernoulli Distribution]]).[^6041] It is the simplest discrete-index [[Stochastic Process]]: every coordinate has the same distribution and no coordinate influences another.

## Why it matters

- **The null model of scattered events along a sequence.** Mark each column of a pairwise alignment 1 if the two bases differ: if every site changed independently with the same probability, the marks would form a Bernoulli process. The number of differences, the position of the first one and the spacing between them all follow from $p$ ([[Sequence Alignment]], [[03-genome-diff]]).
- **Distances start from it.** The proportion of differing sites $\hat p = S_n/n$ (the p-distance) is the estimate of $p$; models such as [[Jukes-Cantor Model|Jukes-Cantor]] then correct it for multiple substitutions at the same site.[^yang]
- **Departures are the signal.** Real mutations cluster (CpG sites, hotspots) and rates differ between sites; testing the Bernoulli model against data is how rate variation is detected and quantified ([[Among-Site Rate Variation]]).[^yang94][^durbin3]
- **Building block.** Its partial sums give the simple [[Random Walk]]; its continuous-position limit is the [[Poisson Process]]; allowing each trial to depend on the previous one gives a two-state [[Markov Chain]].

## Core (L2)

### Three random variables from one process

From a single Bernoulli($p$) process, MIT 6.041 derives three families of distributions:[^6041][^blitz4]

| Question | Random variable | Distribution | Mean |
|---|---|---|---|
| How many successes in the first $n$ trials? | $S_n = X_1 + \dots + X_n$ | [[Binomial Distribution\|Binomial]]$(n, p)$ | $np$ |
| When is the first success? | $T_1$ | [[Geometric Distribution\|Geometric]]$(p)$ on $\{1, 2, \dots\}$ | $1/p$ |
| When is the $k$-th success? | $Y_k = T_1 + \dots + T_k$ | Pascal: $k$ plus a [[Negative Binomial Distribution\|negative binomial]] number of failures | $k/p$ |

The **interarrival times** $T_1, T_2, \dots$ (the first arrival, then each gap between successive arrivals) are independent and all geometric with parameter $p$.[^6041]

### Fresh start and memorylessness

Because trials are independent, the process "restarts" at any time: for a fixed $n$, the future $(X_{n+1}, X_{n+2}, \dots)$ is again a Bernoulli($p$) process, independent of the past. The same holds after the random time of a success.[^6041] Consequence: having seen 30 identical sites does not make a difference "due" soon; the wait from now is still geometric ([[Geometric Distribution]]).

### Splitting and merging

- **Splitting.** Keep each success independently with probability $r$: the kept successes form a Bernoulli($pr$) process, and the discarded ones a Bernoulli($p(1-r)$) process.[^6041] Example: if each difference is a transition with probability $r$, the transitions alone form a Bernoulli process.
- **Merging.** Two independent Bernoulli processes with parameters $p$ and $q$ give a merged process (success when either one has a success) that is Bernoulli with parameter $p + q - pq$.[^6041] Example: true differences and sequencing errors, as long as both act independently on each site.

### Mutated sites along an alignment

Under the Bernoulli model, the positions of the differences carry no information beyond their number: given $S_n = k$, every set of $k$ positions among $n$ is equally likely. Differences then look evenly "random", with short gaps more frequent than long ones (the geometric PMF decreases), and with occasional clumps that are expected, not suspicious.

## Advanced (L3)

- **Poisson limit.** With many sites and a small $p$, the count in a window of $L$ sites is close to Poisson($Lp$), and the process along a long sequence is approximated by a [[Poisson Process]] in continuous position, the natural model when positions are measured on a chromosome rather than in sites.[^blitz13]
- **Is the model right? Look at the gaps and the windows.** Two checks follow directly from the definition: interarrival times should be geometric (mean $1/p$, variance $(1-p)/p^2$), and counts in windows of $L$ sites should have variance $Lp(1-p)$. Variance larger than that (**overdispersion**) means $p$ changes along the sequence (Exercise 4).
- **Why real data are overdispersed.** Rates vary among sites, and phylogenetic models represent this with a gamma distribution of rates over sites ([[Gamma Distribution]], [[Among-Site Rate Variation]]).[^yang94] In the human genome, C in a CG dinucleotide is often methylated and mutates readily to T, so differences concentrate at CpG sites.[^durbin3] In coding sequences, third codon positions change more often because most third-position changes are silent ([[Genetic Code#Advanced (L3)]]).
- **Clustering beyond rate variation.** If a difference at one site makes a difference at the next more likely, the trials are no longer independent: a two-state [[Markov Chain]] (or a [[Hidden Markov Model]] with slow and fast regions) replaces the Bernoulli process.
- **The inspection paradox.** The gap that contains a given site is longer on average than a typical gap: about $2/p - 1$ instead of $1/p$, because long gaps cover more sites (Exercise 3). Measuring "the distance to the nearest mutation" around chosen positions therefore overestimates typical spacing.

## Mathematical representation

Let $X_i \overset{\text{iid}}{\sim} \mathrm{Bernoulli}(p)$, $q = 1 - p$.

- **Counts**: $S_n = \sum_{i=1}^n X_i \sim \mathrm{Bin}(n, p)$, $P(S_n = k) = \binom{n}{k}p^kq^{n-k}$.
- **First arrival**: $P(T_1 = t) = q^{t-1}p$ and $P(T_1 > t) = q^t$ (no success in the first $t$ trials), for $t = 1, 2, \dots$
- **$k$-th arrival** (Pascal distribution): the $k$-th success at trial $t$ means $k-1$ successes in the first $t-1$ trials and a success at trial $t$:
$$P(Y_k = t) = \binom{t-1}{k-1}p^k q^{t-k}, \quad t \ge k; \qquad E[Y_k] = \frac{k}{p}, \quad \operatorname{Var}(Y_k) = \frac{kq}{p^2}.$$
  > [!tip] In plain words
  > Trial $t$ must be a success, and the trials before it must hold the other $k - 1$, in any order. With $p = 0.5$, the second success comes on trial 3 with probability 2 × 0.125 = 0.25. On average, it takes 2 / 0.5 = 4 trials.
- **Duality**: $\{Y_k \le n\} = \{S_n \ge k\}$: the $k$-th success has happened by trial $n$ exactly when there are at least $k$ successes among the first $n$ trials.
- **Splitting** with retention probability $r$: $X_iB_i$ with $B_i \sim \mathrm{Bernoulli}(r)$ independent gives $\mathrm{Bernoulli}(pr)$. **Merging**: $\max(X_i, Z_i)$ with $Z_i \sim \mathrm{Bernoulli}(q')$ independent gives $\mathrm{Bernoulli}(1 - (1-p)(1-q')) = \mathrm{Bernoulli}(p + q' - pq')$.
- **Estimation**: the maximum likelihood estimate of $p$ from $n$ trials is $\hat p = S_n/n$ ([[Maximum Likelihood Estimation]]).

## Computational representation

A realization is a list of 0/1 values (or a boolean array); its arrival times are the indices of the 1s. Simulation and the checks on interarrival times, splitting and merging:

```python
import random


def bernoulli_process(n: int, p: float, rng: random.Random) -> list[int]:
    """X_1..X_n, independent, each 1 with probability p."""
    return [1 if rng.random() < p else 0 for _ in range(n)]


def arrival_times(x: list[int]) -> list[int]:
    """1-based indices of the successes."""
    return [i + 1 for i, xi in enumerate(x) if xi]


def interarrival_times(x: list[int]) -> list[int]:
    """T_1, T_2, ...: first arrival time, then gaps between successive arrivals."""
    t = arrival_times(x)
    return [b - a for a, b in zip([0] + t, t)]


rng = random.Random(2024)
p = 0.05
x = bernoulli_process(200_000, p, rng)
gaps = interarrival_times(x)
mean = sum(gaps) / len(gaps)
var = sum((g - mean) ** 2 for g in gaps) / (len(gaps) - 1)
print(len(gaps), round(mean, 2), round(1 / p, 2), round(var, 1), round((1 - p) / p**2, 1))

r = 0.6                                               # splitting: keep each success w.p. r
kept = [xi if rng.random() < r else 0 for xi in x]
y = bernoulli_process(len(x), 0.02, rng)              # merging with an independent process
merged = [a | b for a, b in zip(x, y)]
print(round(sum(kept) / len(x), 4), p * r)
print(round(sum(merged) / len(x), 4), round(p + 0.02 - p * 0.02, 4))
```

```text
9929 20.13 20.0 393.6 380.0
0.0297 0.03
0.0691 0.069
```

The sample variance of the gaps (393.6) is further from theory (380) than the mean is: geometric variables have a long right tail, so their variance is estimated less precisely.

## Worked example

> [!example] Differences along a toy alignment (invented sequences)
> Two aligned sequences of 40 sites; `*` marks a difference:
>
> ```text
> ACGTTGCAAGTCCGATAGCTTACGGATCCATGCAAGTTCA
> |||*||||||*|||||||*|||||||*||||||||*||||
> ACGCTGCAAGGCCGATAGTTTACGGAACCATGCAAATTCA
> ```
>
> 1. **Trials.** $X_i = 1$ at sites 4, 11, 19, 27 and 36, so $S_{40} = 5$ and $\hat p = 5/40 = 0.125$.
> 2. **Interarrival times.** $T_1 = 4$, then gaps $7, 8, 8, 9$. Their mean is $36/5 = 7.2$, below $1/\hat p = 8$: the last 4 sites (37 to 40) are an unfinished gap. Discarding it biases the mean gap downward; $\hat p = S_n/n$ uses every site, including the censored stretch.
> 3. **Splitting into transitions and transversions.** Sites 4 (T↔C), 19 (C↔T) and 36 (G↔A) are transitions; 11 (T↔G) and 27 (T↔A) are transversions. If each difference is a transition independently with probability $r$, transitions form a Bernoulli($pr$) process; here $\widehat{pr} = 3/40$, with gaps $4, 15, 17$.
> 4. **Is anything clustered?** Under the model, the chance that a given gap is 4 sites or fewer is $1 - 0.875^4 \approx 0.41$, so short gaps are common; nothing here contradicts independence. Forty sites are far too few to test it: real tests use thousands of sites (Exercise 4).

## Common misconceptions

> [!warning] "After a long run without a mutation, one is due"
> The process has no memory: after any number of identical sites, the wait to the next difference is still Geometric($p$).[^6041] Feeling that a difference is "overdue" is the gambler's fallacy.

> [!warning] "Evenly spaced differences are what randomness looks like"
> Geometric gaps are most often short (mode 1) with occasional long stretches, so independent differences look clumpy. Regular spacing would itself be evidence against the Bernoulli model.

> [!warning] "The average gap between observed differences estimates $1/p$"
> Only if the stretches at the ends are handled: the last stretch is censored (Worked example), and the gap around a chosen site is length-biased (Exercise 3). Estimate $p$ from $S_n/n$.

> [!warning] "A Bernoulli process is a good model of mutations along a genome"
> It is the null model. Rates vary among sites and regions,[^yang94] CpG sites mutate faster,[^durbin3] and constraint differs between codon positions; a good fit must be checked, not assumed.

## Exercises

> [!question] Exercise 1 (L2)
> Two sequences differ at each site independently with probability $p = 0.02$ (toy value). (a) What is the probability that the first 100 sites are identical? (b) What is the expected position of the first difference? (c) In a 50-site window, what is the probability of exactly two differences, and of at least one?

> [!success]- Solution
> (a) $P(T_1 > 100) = 0.98^{100} \approx 0.1326$. (b) $E[T_1] = 1/0.02 = 50$. (c) $P(S_{50} = 2) = \binom{50}{2}0.02^2\,0.98^{48} \approx 0.1858$; $P(S_{50} \ge 1) = 1 - 0.98^{50} \approx 0.6358$.

> [!question] Exercise 2 (L2)
> (a) With $p = 0.1$, the first 30 sites of an alignment are identical. What is the probability that the next 30 are identical too? (b) With $p = 0.02$, each difference is a transition with probability $2/3$. What is the expected gap between successive transitions?

> [!success]- Solution
> (a) Fresh start: the next 30 trials are a new Bernoulli(0.1) process, so the answer is $0.9^{30} \approx 0.0424$, exactly as at the start. The 30 observed sites change nothing. (b) Splitting: transitions form a Bernoulli$(0.02 \times 2/3)$ process, so gaps are Geometric($1/75$) with mean 75 sites.

> [!question] Exercise 3 (L3, Python)
> In a Bernoulli(0.1) process, pick site 1,000 and measure the length of the gap that contains it (from the last success before it to the first success at or after it). Simulate the mean length, then explain why it is not $1/p$.

> [!success]- Solution
> ```python
> import random
>
> rng = random.Random(3)
> p, n, site, reps = 0.1, 2_000, 1_000, 20_000
> lengths = []
> for _ in range(reps):
>     x = [rng.random() < p for _ in range(n)]
>     before = max((i for i in range(site) if x[i]), default=None)          # last success before the site
>     after = next((i for i in range(site, n) if x[i]), None)               # first success at or after it
>     if before is not None and after is not None:
>         lengths.append(after - before)
> print(round(sum(lengths) / len(lengths), 2), 1 / p, 2 / p - 1)
> ```
>
> ```text
> 19.01 10.0 19.0
> ```
>
> By the fresh-start property, the forward part (sites from 1,000 to the next success, inclusive) is Geometric($p$) with mean $1/p$, and the number of failures just before site 1,000 has mean $(1-p)/p$. Total: $1/p + (1-p)/p = 2/p - 1 = 19$. Long gaps cover more sites, so a site chosen in advance lands in a long gap more often than a typical gap is long.

> [!question] Exercise 4 (L3, Python)
> An invented genome is cut into 2,000 blocks of 100 sites; each block is "slow" ($p = 0.01$) or "fast" ($p = 0.09$) with probability 1/2, so the average rate is 0.05. Compute the exact variance of the number of differences per block, simulate it, and compare with the binomial variance for $p = 0.05$.

> [!success]- Solution
> Law of total variance: $\operatorname{Var}(S) = E[\operatorname{Var}(S \mid p)] + \operatorname{Var}(E[S \mid p]) = \frac12(0.99 + 8.19) + \operatorname{Var}(100p) = 4.59 + 16 = 20.59$, where $100p$ is 1 or 9 with probability 1/2 (variance 16).
>
> ```python
> import random
>
> rng = random.Random(5)
> blocks, size = 2_000, 100
> counts = []
> for _ in range(blocks):
>     p = rng.choice((0.01, 0.09))                      # each 100-site block is slow or fast
>     counts.append(sum(rng.random() < p for _ in range(size)))
> mean = sum(counts) / blocks
> var = sum((c - mean) ** 2 for c in counts) / (blocks - 1)
> print(round(mean, 2), round(var, 2), "binomial variance:", round(size * 0.05 * 0.95, 2))
> ```
>
> ```text
> 5.02 21.19 binomial variance: 4.75
> ```
>
> The mean matches a Bernoulli(0.05) process, but the variance is more than four times the binomial value. A dispersion index (variance/mean) well above $1 - p$ is the classic signature of rate heterogeneity; continuous versions of the mixture lead to the [[Negative Binomial Distribution]] and to gamma-distributed rates among sites.[^yang94]

## Mastery checklist

- [ ] 1 Recognized: I can define a Bernoulli process and name the distributions of counts, first arrival and $k$-th arrival.
- [ ] 2 Understood: I can explain the fresh-start property, splitting and merging, and why independent differences look clumpy.
- [ ] 3 Practiced: I can derive the Pascal distribution, simulate the process and check interarrival times, censoring and the inspection paradox.
- [ ] 4 Applied: in [[03-genome-diff]], I treated the differences between two real sequences as trials, estimated $p$ and tested gaps and window counts against the Bernoulli model.
- [ ] 5 Explained: I can explain when the model fails for mutations (rate variation, CpG hypermutability, codon position) and which process replaces it.

## References

[^6041]: [[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]], Fall 2013, lecture 13 "Bernoulli Process" (definition, basic properties, interarrival time distribution, time of the $k$-th success, merging and splitting).
[^blitz4]: [[Introduction to Probability (Blitzstein)]], 2nd ed., ch. 4 "Expectation" (Bernoulli trials and the geometric, first success and negative binomial distributions).
[^blitz13]: [[Introduction to Probability (Blitzstein)]], 2nd ed., ch. 13 "Poisson Processes".
[^yang]: [[Molecular Evolution (Yang)]], 2014: models of nucleotide substitution and the estimation of distances between sequences.
[^yang94]: [[Yang 1994 - Maximum Likelihood Phylogenetic Estimation with Variable Rates over Sites]], *J Mol Evol* 39(3):306-314: gamma-distributed rates over sites and their discrete approximation.
[^durbin3]: [[Biological Sequence Analysis (Durbin)]], ch. 3 "Markov chains and hidden Markov models" (CpG islands: methylated C in CG dinucleotides mutates readily to T).
