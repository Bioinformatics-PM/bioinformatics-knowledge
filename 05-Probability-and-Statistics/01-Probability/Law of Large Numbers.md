---
aliases:
  - LLN
  - Weak Law of Large Numbers
  - WLLN
  - Strong Law of Large Numbers
  - Loi des grands nombres
tags:
  - type/concept
  - domain/statistics
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Expected Value]]"
  - "[[Variance]]"
  - "[[Covariance]]"
  - "[[Binomial Distribution]]"
  - "[[Independence (Probability)]]"
  - "[[Poisson Distribution]]"
related:
  - "[[Central Limit Theorem]]"
  - "[[Monte Carlo Method]]"
  - "[[Sampling Distribution]]"
  - "[[Estimator]]"
  - "[[Sequencing Coverage]]"
  - "[[Variant Calling]]"
  - "[[Duplicate Read]]"
  - "[[Permutation Test]]"
  - "[[Markov Chain Monte Carlo]]"
  - "[[Standard Score]]"
projects:
  - "[[07-evolution-simulator]]"
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[MIT 18.05 - Introduction to Probability and Statistics]]"
  - "[[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]]"
  - "[[Harvard Stat 110 - Probability]]"
---

# Law of Large Numbers

> [!abstract]
> The law of large numbers says that the average of many independent draws settles near the expected value: with deep enough coverage the fraction of reads carrying an allele approaches its true fraction, and with enough simulations a Monte Carlo estimate approaches the probability it estimates.

## Definition

Let $X_1, X_2, \dots$ be independent and identically distributed with mean $\mu$ and finite variance $\sigma^2$, and let $\bar X_n = \frac1n\sum_{i=1}^n X_i$ be the sample mean. The **weak law of large numbers** states that for every tolerance $\varepsilon > 0$,

$$P\big(\lvert \bar X_n - \mu \rvert \ge \varepsilon\big) \longrightarrow 0 \quad \text{as } n \to \infty,$$

that is, $\bar X_n$ converges to $\mu$ in probability. It follows from two inequalities valid for any distribution: **Markov's**, $P(Y \ge a) \le E[Y]/a$ for $Y \ge 0$ and $a > 0$, and **Chebyshev's**, $P(\lvert X - \mu \rvert \ge c) \le \sigma^2/c^2$.[^blitz10][^1805-6b][^6041][^stat110]

> [!tip] In plain words
> Choose any margin $\varepsilon$, however small. The chance that the average of $n$ draws misses the true mean by that margin or more shrinks toward 0 as $n$ grows. One die roll is often far from 3.5; the average of a million almost never is.

## Why it matters

- **Allele fractions from deep coverage.** Each read at a heterozygous site carries the alternative allele with probability close to 1/2; the observed fraction is a sample mean of these 0/1 indicators, so it concentrates around the true fraction as depth grows, with standard deviation $\sqrt{f(1-f)/n}$ ([[Binomial Distribution]], [[Sequencing Coverage]], [[Variant Calling]]).
- **Simulation estimates converge.** The proportion of simulated data sets in which an event happens is a sample mean of indicators, so Monte Carlo and permutation estimates of probabilities and p-values approach the true values as the number of simulations grows ([[Monte Carlo Method]], [[Permutation Test]]).[^1805-6b]
- **Probability as long-run frequency.** The law connects the expected value of a model with what is observed when an experiment is repeated ([[Expected Value]]), and it makes estimators such as the sample mean consistent ([[Estimator]]).[^blitz10]
- **Knowing when it fails.** Reads that are copies of the same fragment, distributions without a mean, and systematic biases break the assumptions; recognizing them is part of reading any depth-based estimate ([[Duplicate Read]]).

## Core (L2)

### Markov's inequality: a bound from the mean alone

For $Y \ge 0$, $a\,\mathbf 1\{Y \ge a\} \le Y$; taking expectations gives $P(Y \ge a) \le E[Y]/a$.[^blitz10] With mean coverage 30, at most a third of positions can reach depth 90, whatever the coverage distribution. The bound is often very loose: under a Poisson model of coverage the probability is about $10^{-18}$ (code below). Its value is that it needs nothing but non-negativity and the mean.

### Chebyshev's inequality: adding the variance

Applying Markov to $(X - \mu)^2$ with $a = c^2$:

$$P(\lvert X - \mu \rvert \ge c) = P\big((X - \mu)^2 \ge c^2\big) \le \frac{E[(X-\mu)^2]}{c^2} = \frac{\sigma^2}{c^2}.$$

> [!tip] In plain words
> Large gaps cannot be frequent, because their squares would push the average square above $\sigma^2$. With $\sigma = 10$, a gap of 50 or more has a chance of at most $100/2500$, or 4 %, whatever the shape of the distribution.

A variable is rarely far from its mean in units of its standard deviation: at most 1/4 of the probability lies beyond 2 SD, at most 1/9 beyond 3 SD.[^blitz10] Its use for z-scores of k-mer counts is shown in [[Variance]].

### The weak law in three lines

1. $E[\bar X_n] = \mu$ by linearity ([[Expected Value]]).
2. $\operatorname{Var}(\bar X_n) = \sigma^2/n$, since the variances of independent terms add and the factor $1/n$ comes out squared ([[Variance]]).
3. Chebyshev: $P(\lvert \bar X_n - \mu \rvert \ge \varepsilon) \le \dfrac{\sigma^2}{n\varepsilon^2} \to 0$.

The proof only used uncorrelated terms with a common mean and bounded variance, which matters when independence is doubtful (Advanced). It also gives a sample size: to be within $\varepsilon$ with probability at least $1 - \delta$, $n \ge \sigma^2/(\delta\varepsilon^2)$ suffices.

### Allele fractions: guaranteed, then actual precision

![[law-of-large-numbers-allele-fraction.svg]]

At a heterozygous site the alternative-allele fraction $\hat f = K/n$ with $K \sim \mathrm{Bin}(n, 1/2)$ has variance $1/(4n)$. Chebyshev guarantees $P(\lvert \hat f - 0.5 \rvert \ge 0.1) \le 25/n$: useless below 25 reads, 0.25 at 100 reads, 0.025 at 1,000. The exact binomial probability is far smaller (0.057 at 100 reads, $3 \times 10^{-10}$ at 1,000; code below): Chebyshev is always valid and usually pessimistic. The [[Central Limit Theorem]] gives the accurate shape, a normal with SD $\sqrt{f(1-f)/n}$; both bands shrink like $1/\sqrt n$, so halving the error costs four times the depth.

### What the law does not say

- **The sum does not settle.** $\bar X_n - \mu \to 0$, but $S_n - n\mu = n(\bar X_n - \mu)$ typically grows like $\sqrt n$: after 10,000 reads at a heterozygous site, an excess of about 50 alternative reads over 5,000 is ordinary (SD 50).
- **No compensation.** A run of reference reads early on is not "corrected" by later alternative reads; it is diluted by them. Independent reads have no memory.
- **No rate without more assumptions.** The weak law says nothing about how fast; Chebyshev gives a crude rate, the central limit theorem a sharp one.

## Advanced (L3)

### The strong law

The **strong law** says more: with probability 1, the sequence $\bar X_1, \bar X_2, \dots$ converges to $\mu$ (almost sure convergence), for i.i.d. variables with a finite mean.[^blitz10] The weak law concerns each large $n$ separately; the strong law concerns the whole path of running averages, the curves of the figure. For applications both say the same thing: a long simulation or a deep sequencing run gives an average close to the expected value.

### Dependence: what is really needed

The Chebyshev proof works whenever $\operatorname{Var}(\bar X_n) = \frac{1}{n^2}\sum_i\sum_j \operatorname{Cov}(X_i, X_j) \to 0$ ([[Covariance]]). If the covariances fade with distance, for example $\sum_j \lvert\operatorname{Cov}(X_i, X_{i+j})\rvert \le C$ for all $i$, then $\operatorname{Var}(\bar X_n) \le (\sigma^2 + 2C)/n \to 0$ and the law still holds, with a smaller effective sample size; averages along a well-mixing Markov chain are of this kind ([[Markov Chain Monte Carlo]]). If instead all terms share a common component (pairwise correlation $\rho > 0$), the variance tends to $\rho\sigma^2$ and the average does not converge to $\mu$. Reads that are copies of the same DNA fragment carry the same allele: with $c$ copies per fragment the variance of the fraction is $c\,f(1-f)/n$, and the effective depth is the number of fragments, not of reads (Exercise 4).

### Heavy tails and missing means

The law needs a finite mean. For the standard Cauchy distribution, $\int \lvert x\rvert/(\pi(1+x^2))\,dx$ diverges: there is no mean, and running averages keep jumping, however long the simulation (Exercise 5). Finite-mean but heavy-tailed quantities satisfy the law but converge slowly, because rare huge values dominate the sum.

### Converging to the wrong value

The law guarantees convergence to the expected value of what is **sampled**. If reads carrying the alternative allele are lost with probability 0.1 (for instance because they align less well), the alternative fraction at a heterozygous site converges to $0.45/0.95 = 0.474$, not 0.5. More depth makes the estimate more precise around the biased value; beyond about 1,400 reads the bias exceeds two standard deviations and becomes the dominant error (Exercise 6). Depth cures noise, not bias.

## Mathematical representation

- **Convergence in probability.** $Z_n \xrightarrow{P} c$ if $P(\lvert Z_n - c\rvert \ge \varepsilon) \to 0$ for every $\varepsilon > 0$; almost sure convergence, $P(Z_n \to c) = 1$, is stronger.[^blitz10]
- **Markov.** For $Y \ge 0$: $E[Y] \ge E[Y\,\mathbf 1\{Y \ge a\}] \ge a\,P(Y \ge a)$.
- **Chebyshev.** Markov applied to $(X-\mu)^2$; in standardized form $P(\lvert Z\rvert \ge k) \le 1/k^2$ with $Z = (X - \mu)/\sigma$ ([[Standard Score]]).
- **Weak law.** $P(\lvert \bar X_n - \mu\rvert \ge \varepsilon) \le \dfrac{\operatorname{Var}(\bar X_n)}{\varepsilon^2} = \dfrac{\sigma^2}{n\varepsilon^2}$.
- **Bernoulli case.** For indicators with $P(X_i = 1) = p$, $\sigma^2 = p(1-p) \le 1/4$, so $P(\lvert \hat p - p\rvert \ge \varepsilon) \le \dfrac{1}{4n\varepsilon^2}$ whatever $p$.
- **Monte Carlo error.** A probability $p$ estimated from $N$ independent simulations has SD $\sqrt{p(1-p)/N}$ and relative SD $\sqrt{(1-p)/(Np)}$: small probabilities need many simulations ($N \approx 100/p$ for a 10 % relative SD).

## Computational representation

```python
import math
import random


def binom_dev_prob(n: int, f: float, eps: float) -> float:
    """Exact P(|K/n - f| >= eps) for K ~ Bin(n, f)."""
    return sum(math.comb(n, k) * f**k * (1 - f) ** (n - k) for k in range(n + 1) if abs(k / n - f) >= eps - 1e-12)


f, eps = 0.5, 0.1                                  # heterozygous site; tolerance 0.1 on the allele fraction
print(" depth | Chebyshev bound | exact binomial")
for n in (10, 30, 100, 300, 1000):
    cheb = min(1.0, f * (1 - f) / (n * eps**2))
    print(f"{n:6d} | {cheb:15.4f} | {binom_dev_prob(n, f, eps):.2e}")

mean_depth = 30                                    # Markov's inequality for a depth with mean 30 (Poisson coverage)
tail = sum(math.exp(-mean_depth + k * math.log(mean_depth) - math.lgamma(k + 1)) for k in range(90, 400))
print(f"P(depth >= 90): Markov bound {mean_depth / 90:.3f} | Poisson exact {tail:.1e}")

rng = random.Random(4)                             # running allele fraction at one simulated heterozygous site
alt = 0
for n in range(1, 10_001):
    alt += rng.random() < f
    if n in (10, 100, 1000, 10_000):
        print(f"depth {n:6d}: fraction {alt / n:.4f}, error {abs(alt / n - f):.4f}, SD of the fraction {math.sqrt(f * (1 - f) / n):.4f}")
```

```text
 depth | Chebyshev bound | exact binomial
    10 |          1.0000 | 7.54e-01
    30 |          0.8333 | 3.62e-01
   100 |          0.2500 | 5.69e-02
   300 |          0.0833 | 6.34e-04
  1000 |          0.0250 | 2.73e-10
P(depth >= 90): Markov bound 0.333 | Poisson exact 8.2e-19
depth     10: fraction 0.7000, error 0.2000, SD of the fraction 0.1581
depth    100: fraction 0.5400, error 0.0400, SD of the fraction 0.0500
depth   1000: fraction 0.4920, error 0.0080, SD of the fraction 0.0158
depth  10000: fraction 0.5051, error 0.0051, SD of the fraction 0.0050
```

The bounds hold everywhere and are loose everywhere. The simulated fraction wanders (0.70 after 10 reads) and then settles, its error staying of the order of the SD $\sqrt{f(1-f)/n}$.

## Worked example

> [!example] How many simulations does a Monte Carlo estimate need?
> Estimate by simulation the probability that a random 20-mer with independent uniform bases (an invented null model for primers) has at least 15 G or C, and compare with the exact binomial value. Continuing the code above:
>
> ```python
> p_exact = sum(math.comb(20, k) for k in range(15, 21)) / 2**20     # P(GC count >= 15 in a random 20-mer)
> rng = random.Random(20)
> hits = done = 0
> for N in (100, 1_000, 10_000, 100_000):
>     while done < N:
>         hits += sum(rng.random() < 0.5 for _ in range(20)) >= 15
>         done += 1
>     est = hits / N
>     print(f"N = {N:6d}: estimate {est:.5f}, error {est - p_exact:+.5f}, predicted SD {math.sqrt(p_exact * (1 - p_exact) / N):.5f}")
> print(f"exact {p_exact:.5f}")
> rel = 0.1                                          # target: within 10 % of p with probability 0.95
> print("N needed: Chebyshev", math.ceil(p_exact * (1 - p_exact) / (0.05 * (rel * p_exact) ** 2)),
>       "| normal approximation", math.ceil(1.96**2 * (1 - p_exact) / (rel**2 * p_exact)))
> ```
>
> ```text
> N =    100: estimate 0.02000, error -0.00069, predicted SD 0.01424
> N =   1000: estimate 0.01400, error -0.00669, predicted SD 0.00450
> N =  10000: estimate 0.01890, error -0.00179, predicted SD 0.00142
> N = 100000: estimate 0.02071, error +0.00002, predicted SD 0.00045
> exact 0.02069
> N needed: Chebyshev 94643 | normal approximation 18180
> ```
>
> 1. **Exact value.** $P(\mathrm{Bin}(20, 1/2) \ge 15) = 21{,}700/2^{20} = 0.0207$.
> 2. **Convergence.** The estimate is a sample mean of indicators; its errors shrink like the predicted SD $\sqrt{p(1-p)/N}$. The good value at $N = 100$ is luck: its SD (0.014) is 70 % of $p$.
> 3. **Planning.** To be within 10 % of $p$ with probability 0.95, Chebyshev guarantees success with $N = 94{,}643$ simulations; the normal approximation says about 18,180 suffice. Either way, the cost scales like $1/p$: a probability of $10^{-6}$ would need about $10^8$ simulations for the same relative precision, which is why tiny permutation p-values are reported as bounds ("$p < 1/N$").

## Common misconceptions

> [!warning] "After many reference reads, alternative reads are due"
> Reads are independent given the genotype: the next read carries the alternative allele with probability 1/2 whatever came before. The fraction converges because early fluctuations are diluted by many later reads, not compensated (the gambler's fallacy).

> [!warning] "More data always gives the right answer"
> The average converges to the expected value of the sampling process. Mapping bias, PCR or capture preferences, or contamination shift that expected value; depth then makes the wrong answer more precise (Exercise 6).

> [!warning] "Chebyshev's bound is the probability"
> It is an upper bound valid for every distribution with that variance. For binomial counts at 1,000 reads it says 2.5 % where the truth is $3 \times 10^{-10}$. Use it for guarantees and sample-size bounds, and the exact distribution or the normal approximation for actual probabilities.

## Exercises

> [!question] Exercise 1 (L2)
> Mean coverage is 30. What does Markov's inequality say about $P(\text{depth} \ge 60)$? Assuming in addition a Poisson model (variance 30), what does Chebyshev say about $P(\lvert \text{depth} - 30 \rvert \ge 30)$?

> [!success]- Solution
> Markov: $P(\text{depth} \ge 60) \le 30/60 = 0.5$. Chebyshev: $P(\lvert X - 30\rvert \ge 30) \le 30/30^2 = 0.033$, which also bounds $P(X \ge 60)$. Knowing the variance improves the bound fifteenfold; the exact Poisson tail is far smaller still ([[Poisson Distribution]]).

> [!question] Exercise 2 (L2)
> How many reads does Chebyshev require to guarantee that the allele fraction at a heterozygous site is within 0.05 of 0.5 with probability at least 0.95? Compare with the normal approximation $n \ge 1.96^2 f(1-f)/\varepsilon^2$.

> [!success]- Solution
> $\frac{1/4}{n \times 0.05^2} \le 0.05$ gives $n \ge 0.25/(0.05 \times 0.0025) = 2{,}000$. Normal approximation: $3.84 \times 0.25/0.0025 = 384.2$, so 385 reads. Chebyshev pays a factor of 5 for making no assumption about the shape.

> [!question] Exercise 3 (L2)
> Prove the weak law for i.i.d. variables with finite variance, and explain where independence was used.

> [!success]- Solution
> $E[\bar X_n] = \mu$ by linearity; $\operatorname{Var}(\bar X_n) = \frac{1}{n^2}\sum_i \operatorname{Var}(X_i) = \sigma^2/n$; Chebyshev gives $P(\lvert\bar X_n - \mu\rvert \ge \varepsilon) \le \sigma^2/(n\varepsilon^2) \to 0$. Independence was used only in step 2, to drop the covariance terms of $\operatorname{Var}(\sum X_i)$; uncorrelated terms would do.

> [!question] Exercise 4 (L3, Python)
> Continuing the code above, simulate 100 reads at a heterozygous site in two ways: 100 independent fragments, or 25 fragments each read 4 times (copies carry the same allele). Compare the SD of the allele fraction with $\sqrt{c\,f(1-f)/n}$.

> [!success]- Solution
> ```python
> rng = random.Random(44)
> n, f2 = 100, 0.5
> for c in (1, 4):
>     fr = []
>     for _ in range(20_000):
>         k = sum(c for _ in range(n // c) if rng.random() < f2)    # n // c fragments, each read c times
>         fr.append(k / n)
>     m = sum(fr) / len(fr)
>     sd = math.sqrt(sum((x - m) ** 2 for x in fr) / (len(fr) - 1))
>     print(f"{c} read(s) per fragment: SD of the fraction {sd:.4f} (theory {math.sqrt(c * f2 * (1 - f2) / n):.4f})")
> ```
>
> ```text
> 1 read(s) per fragment: SD of the fraction 0.0499 (theory 0.0500)
> 4 read(s) per fragment: SD of the fraction 0.1008 (theory 0.1000)
> ```
>
> With 4 copies per fragment, 100 reads are worth 25 independent observations: the SD doubles. The law of large numbers runs on the number of independent fragments, one reason to identify duplicate reads before computing allele fractions ([[Duplicate Read]]).

> [!question] Exercise 5 (L3, Python)
> Continuing the code above, compare running means of standard normal and standard Cauchy draws (Cauchy by inversion, $\tan(\pi(U - 1/2))$) up to $n = 10^6$. Explain the difference.

> [!success]- Solution
> ```python
> rng = random.Random(5)
> for name, draw in (("normal", lambda: rng.gauss(0, 1)), ("Cauchy", lambda: math.tan(math.pi * (rng.random() - 0.5)))):
>     s, out = 0.0, []
>     for i in range(1, 1_000_001):
>         s += draw()
>         if i in (100, 10_000, 1_000_000):
>             out.append(f"{s / i:+.4f}")
>     print(f"{name:6s} running mean at n = 1e2, 1e4, 1e6:", " ".join(out))
> ```
>
> ```text
> normal running mean at n = 1e2, 1e4, 1e6: +0.0618 -0.0110 +0.0014
> Cauchy running mean at n = 1e2, 1e4, 1e6: +1.4577 +1.1049 +6.2373
> ```
>
> The normal mean shrinks toward 0 like $1/\sqrt n$. The Cauchy has no mean ($\int\lvert x\rvert f(x)\,dx = \infty$), so the law does not apply: single huge draws keep dragging the average, which is no closer to 0 after a million draws than after a hundred.

> [!question] Exercise 6 (L3)
> At a heterozygous site, reads carrying the alternative allele are lost with probability 0.1 (illustrative). To what value does the alternative fraction converge? From what depth does the bias exceed twice the standard deviation of the fraction?

> [!success]- Solution
> Surviving reads are alternative with probability $\frac{0.5 \times 0.9}{0.5 \times 0.9 + 0.5} = 0.4737$: the fraction converges to 0.474, a bias of 0.026. The SD is $\sqrt{0.474 \times 0.526/n}$; the bias exceeds 2 SD when $n > 4 \times 0.249/0.026^2 = 1{,}440$. Below that depth noise dominates; above it the bias does, and more depth no longer improves accuracy.

## Mastery checklist

- [ ] 1 Recognized: I can state Markov's and Chebyshev's inequalities and the weak law of large numbers.
- [ ] 2 Understood: I can prove the weak law from Chebyshev, say what it does not claim (sums, compensation, rate) and how the strong law differs.
- [ ] 3 Practiced: I can compute Chebyshev sample sizes, compare bounds with exact binomial tails, and plan the number of Monte Carlo simulations in Python.
- [ ] 4 Applied: on real data, I checked how allele-fraction estimates tighten with depth, or how a permutation p-value stabilizes with the number of permutations.
- [ ] 5 Explained: I can teach when the law fails (duplicates and other correlation, missing means, bias) and why depth cures noise but not bias.

## References

[^blitz10]: [[Introduction to Probability (Blitzstein)]], 2nd ed., ch. 10 "Inequalities and Limit Theorems" (Markov and Chebyshev inequalities; strong and weak laws of large numbers; convergence in probability and almost surely).
[^1805-6b]: [[MIT 18.05 - Introduction to Probability and Statistics]], Spring 2022, Reading 6b "Central Limit Theorem and the Law of Large Numbers".
[^6041]: [[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]], probability bounds and limit theorems (the weak law of large numbers).
[^stat110]: [[Harvard Stat 110 - Probability]], limit theorems.
