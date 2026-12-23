---
aliases:
  - Random Variate
  - Inverse Transform Sampling
  - Rejection Sampling
  - Acceptance-Rejection Method
  - Sampling from a Distribution
  - Génération de variables aléatoires
tags:
  - type/concept
  - domain/computer-science
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Random Number Generation]]"
  - "[[Cumulative Distribution Function]]"
  - "[[Probability Density Function]]"
  - "[[Binomial Distribution]]"
  - "[[Multinomial Distribution]]"
related:
  - "[[Monte Carlo Method]]"
  - "[[Uniform Distribution]]"
  - "[[Exponential Distribution]]"
  - "[[Geometric Distribution]]"
  - "[[Beta Distribution]]"
  - "[[Normal Distribution]]"
  - "[[Genetic Drift]]"
  - "[[Wright-Fisher Model]]"
  - "[[Gillespie Algorithm]]"
  - "[[Markov Chain Monte Carlo]]"
  - "[[Log-Space Arithmetic]]"
projects:
  - "[[07-evolution-simulator]]"
  - "[[bio-simulation]]"
sources:
  - "[[Non-Uniform Random Variate Generation (Devroye)]]"
  - "[[NumPy Documentation]]"
  - "[[Principles of Population Genetics (Hartl)]]"
  - "[[Introduction to Probability (Blitzstein)]]"
---

# Random Variate Generation

> [!abstract]
> A generator gives uniform numbers in $[0, 1)$; a simulation needs exponential waiting times, binomial allele counts or Beta-distributed frequencies. Two general recipes bridge the gap, inverting the CDF and rejecting proposals that fall above the target density, and dedicated samplers (binomial, multinomial) make a Wright-Fisher generation one fast library call.

## Definition

A **random variate** is a single draw from a given probability distribution. **Random variate generation** is the computation of variates of a target distribution $F$ from i.i.d. uniform numbers on $[0, 1)$, which a [[Random Number Generation|pseudo-random generator]] supplies; a method is exact when its output has distribution exactly $F$ (assuming perfect uniforms).[^devroye] The two general principles are **inversion**, $X = F^{-1}(U)$, and **rejection**, which keeps a proposal from an easier distribution with a probability proportional to how likely the target makes it.[^devroye]

## Why it matters

- **Population simulation.** One Wright-Fisher generation draws the next allele counts from a binomial (two alleles) or a multinomial (several alleles) law ([[Genetic Drift]], [[Wright-Fisher Model]], [[07-evolution-simulator]]).[^hartl]
- **Waiting times and events.** The [[Gillespie Algorithm]] draws exponential waiting times; mutations along a genome and errors along a read are geometric gaps between events (Exercise 3).
- **Null datasets.** A [[Monte Carlo Method|Monte Carlo]] p-value needs data simulated under the null model, a [[Bootstrap]] resample is a draw from the empirical distribution, and a power analysis simulates data from the alternative.
- **Cost.** A genome-scale simulation makes billions of draws: an $O(n)$ binomial sampler instead of an $O(1)$ one can turn seconds into hours (timing table below).

## Core (L2)

![[inverse-transform-and-rejection-sampling.svg]]

*Left: inversion maps a uniform $u$ to $x = F^{-1}(u)$. Right: rejection keeps the proposals that fall under the density (82 of 220 here, against $220/M \approx 90$ expected).*

### Inversion

If $U$ is uniform on $(0, 1)$, then $F^{-1}(U)$ has CDF $F$, with $F^{-1}$ the generalized inverse for discrete laws; the proof is in [[Cumulative Distribution Function#Inverse transform sampling]].[^blitz] Inversion works whenever $F^{-1}$ is cheap:

| Target | $F^{-1}(u)$ or rule | Use |
|---|---|---|
| $\mathrm{Exp}(\lambda)$ | $-\ln(1 - u)/\lambda$ | waiting times ([[Exponential Distribution]]) |
| $\mathrm{Geom}(p)$ on $\{1, 2, \dots\}$ | $\lfloor \ln(1 - u)/\ln(1 - p) \rfloor + 1$ | gaps between rare events ([[Geometric Distribution]]) |
| categorical $(p_1, \dots, p_k)$ | smallest $i$ with $u < p_1 + \dots + p_i$ (binary search) | bases, alleles, reads |

For a discrete law, precompute the cumulative sums once; each draw is then a binary search, $O(\log k)$. Use `1 - u` rather than `u` inside a logarithm: $u$ can be exactly 0, while $1 - u \ge 2^{-53}$ ([[Random Number Generation#What a PRNG is not]]).

### Rejection

When $F^{-1}$ has no closed form but the density $f$ is easy to evaluate, find a proposal density $g$ that is easy to sample and a constant $M$ with $f(x) \le M g(x)$ for all $x$. Then repeat:[^devroye]

1. draw $Y \sim g$ and $U \sim \mathrm{Uniform}(0, 1)$, independent;
2. if $U \le f(Y) / (M g(Y))$, return $Y$; otherwise start again.

The returned $Y$ has density $f$ exactly, each proposal is accepted with probability $1/M$, and the number of proposals per draw is geometric with mean $M$ (Mathematical representation). For the $\mathrm{Beta}(2, 5)$ density $f(x) = 30x(1 - x)^4$ with a uniform proposal, $M = \max f = f(1/5) = 2.4576$: about 2.46 proposals per draw (code below: 2.454). Two consequences: a tight envelope is everything ($M$ close to 1), and $f$ needs to be known only up to a constant, since a constant factor can be absorbed into $M$.

### Binomial and multinomial: the Wright-Fisher draws

In the Wright-Fisher model, the $2N$ gene copies of the next generation are drawn with replacement from the current pool, so the count of allele A is $\mathrm{Bin}(2N, p)$ and, with $K$ alleles, the count vector is $\mathrm{Mult}(2N; p_1, \dots, p_K)$.[^hartl] Three ways to draw $\mathrm{Bin}(n, p)$:

| Method | Cost per draw | Measured ($p = 0.3$), $n = 100$ / $1{,}000$ / $100{,}000$ |
|---|---|---|
| sum of $n$ Bernoulli draws | $O(n)$ | 4.6 / 47 / 4,823 µs |
| inversion, walking up the PMF from $k = 0$ | $O(np)$ on average | 2.7 / 27 µs / **wrong** (returns 100,000) |
| `Generator.binomial` (NumPy) | does not grow with $n$ | 0.58 / 0.45 / 0.45 µs |

Inversion fails silently at large $n$ because it starts from $P(X = 0) = (1 - p)^n$, which underflows to 0 for $0.7^{100\,000}$: the cumulative sum never reaches $u$ ([[Log-Space Arithmetic]]). Dedicated binomial algorithms avoid both problems with rejection from a well-fitting envelope.[^devroye] A **multinomial** draw is a chain of binomials: draw $X_1 \sim \mathrm{Bin}(n, p_1)$, then $X_2 \sim \mathrm{Bin}(n - X_1, p_2/(1 - p_1))$, and so on, $K - 1$ binomials in all (proof below).[^devroye] NumPy's `binomial` and `multinomial` accept arrays of parameters, so one call advances every locus or every replicate by one generation.[^npdist]

## Advanced (L3)

### Normal variates

The normal CDF has no closed-form inverse, but a pair of normals does: if $Z_1, Z_2$ are i.i.d. $\mathcal N(0, 1)$, their polar coordinates $(R, \Theta)$ are independent, with $\Theta$ uniform on $[0, 2\pi)$ and $R^2 \sim \mathrm{Exp}(1/2)$, because the joint density $\frac{1}{2\pi}e^{-r^2/2}\, r\, dr\, d\theta$ factorizes. Inverting both gives the **Box-Muller** method:[^devroye]

$$Z_1 = \sqrt{-2\ln(1 - U_1)}\,\cos(2\pi U_2), \qquad Z_2 = \sqrt{-2\ln(1 - U_1)}\,\sin(2\pi U_2).$$

> [!tip] In plain words
> Pick a random direction with $U_2$ and a random distance from the center with $U_1$, then read off the horizontal and vertical positions of that point. The distance is drawn so that both positions follow the bell curve, independently of each other.

Faster normal generators exist (the polar method avoids the trigonometric functions);[^devroye] the principle, a transformation of uniforms with the right law, is the same.

### Composition, tables and subsampling

- **Mixtures by composition.** To sample $f = \sum_j w_j f_j$, draw the component $j$ with probabilities $w_j$, then $X \sim f_j$.[^devroye] Rate heterogeneity across sites, or a read-error model mixing good and bad cycles, is sampled this way.
- **Large categorical laws in $O(1)$.** The binary search costs $O(\log k)$; the **alias method** spends $O(k)$ once to build a table, after which each draw costs one uniform index and one comparison.[^devroye] Worth it when drawing millions of k-mers or reads from a fixed abundance profile.
- **Without replacement.** Downsampling a cell's $n$ counts to a fixed depth $d$ without replacement is a multivariate hypergeometric draw, not a multinomial one: the variance is smaller by the factor $(n - d)/(n - 1)$. NumPy provides `hypergeometric` and `multivariate_hypergeometric`.[^npdist]

### Exact in theory, approximate in floating point

The methods are exact for exact uniforms and exact arithmetic. Real uniforms are multiples of $2^{-53}$, so extreme tails are truncated (no $\mathrm{Exp}(1)$ draw by inversion exceeds 36.74), and inverting a tail computes $1 - F$ by cancellation. Below about $10^{-10}$, sample the tail directly (Exercise 4: rejection with a rejection rate near 0.09) or use importance sampling ([[Monte Carlo Method#Importance sampling]]).

## Mathematical representation

**Rejection is exact.** With $Y \sim g$, $U \sim \mathrm{Uniform}(0, 1)$ independent and $A = \{U \le f(Y)/(M g(Y))\}$,

$$P(Y \le x,\ A) = \int_{-\infty}^{x} g(y)\,\frac{f(y)}{M g(y)}\,dy = \frac{F(x)}{M}, \qquad P(A) = \frac{1}{M},$$

so $P(Y \le x \mid A) = F(x)$. Trials are independent with success probability $1/M$, so the number of proposals is geometric with mean $M$. If only $\tilde f = c f$ is known, use $\tilde M \ge \sup \tilde f / g$: the acceptance test is unchanged and $P(A) = c/\tilde M$.

> [!tip] In plain words
> Add up ($\int$), over all values $y$ up to $x$, the chance of proposing a value near $y$ times the chance of keeping it. The $g$ cancels, so the values kept follow $f$, scaled down by $M$. On average, one proposal in $M$ is kept.

**Geometric by inversion.** With $q = 1 - p$ and $V = 1 - U$ uniform on $(0, 1]$, $G = \lfloor \ln V / \ln q \rfloor + 1$ satisfies $G > k \iff \ln V / \ln q \ge k \iff V \le q^k$, so $P(G > k) = q^k$, the geometric survival function.

**Multinomial by conditional binomials.** If $X \sim \mathrm{Mult}(n; p_1, \dots, p_K)$, then $X_1 \sim \mathrm{Bin}(n, p_1)$ ([[Multinomial Distribution#Marginals and lumping]]), and given $X_1 = x_1$,

$$P(X_2 = x_2, \dots, X_K = x_K \mid X_1 = x_1) = \frac{(n - x_1)!}{x_2! \cdots x_K!} \prod_{j=2}^{K} \left(\frac{p_j}{1 - p_1}\right)^{x_j},$$

a multinomial on the remaining $n - x_1$ trials with renormalized probabilities. Recursing gives $K - 1$ binomial draws.

> [!tip] In plain words
> Once the first count is known, the remaining $n - x_1$ trials fall among the other categories, whose chances are rescaled to add up to 1. With chances 0.5, 0.3 and 0.2, the last two become 0.6 and 0.4.

**Wright-Fisher with $K$ alleles.** With counts $X^{(t)}$ and frequencies $p^{(t)} = X^{(t)}/2N$, $X^{(t+1)} \mid X^{(t)} \sim \mathrm{Mult}(2N; p^{(t)})$. The expected heterozygosity $H = 1 - \sum_i p_i^2$ obeys $E[H_{t+1} \mid p^{(t)}] = (1 - \frac{1}{2N}) H_t$, hence $E[H_t] = H_0 (1 - \frac{1}{2N})^t$, as for two alleles ([[Genetic Drift]]).[^hartl]

## Computational representation

Inversion, rejection and conditional binomials in the standard library, checked against theory and against NumPy:

```python
import bisect
import itertools
import math
import random

import numpy as np

rng = random.Random(11)

def exponential(rate: float, rng: random.Random) -> float:
    """Inverse transform: F^-1(u) = -ln(1 - u) / rate."""
    return -math.log(1.0 - rng.random()) / rate

def geometric(p: float, rng: random.Random) -> int:
    """Number of trials up to and including the first success (1, 2, ...)."""
    return math.floor(math.log(1.0 - rng.random()) / math.log(1.0 - p)) + 1

def categorical_sampler(probs: list[float]):
    """Discrete inverse transform: cumulative table and binary search, O(log k) per draw."""
    cum = list(itertools.accumulate(probs))
    cum[-1] = 1.0                                     # guard against rounding
    return lambda rng: bisect.bisect_right(cum, rng.random())

def beta25_pdf(x: float) -> float:
    return 30.0 * x * (1.0 - x) ** 4                  # Beta(2, 5) density on [0, 1]

M = beta25_pdf(0.2)                                   # maximum of the density: envelope M * Uniform(0, 1)

def beta25(rng: random.Random) -> tuple[float, int]:
    """Rejection sampling; returns the draw and the number of proposals it took."""
    trials = 0
    while True:
        trials += 1
        y, u = rng.random(), rng.random()
        if u * M <= beta25_pdf(y):
            return y, trials

n = 100_000
e = [exponential(2.0, rng) for _ in range(n)]
g = [geometric(0.1, rng) for _ in range(n)]
base = categorical_sampler([0.3, 0.2, 0.2, 0.3])      # A, C, G, T of an AT-rich genome
c = [base(rng) for _ in range(n)]
draws, trials = zip(*(beta25(rng) for _ in range(n)))
print(f"Exp(2):      mean {sum(e) / n:.4f} (theory 0.5)")
print(f"Geom(0.1):   mean {sum(g) / n:.3f} (theory 10)")
print("categorical:", [round(c.count(k) / n, 3) for k in range(4)])
print(f"Beta(2, 5):  mean {sum(draws) / n:.4f} (theory {2 / 7:.4f}), "
      f"proposals per draw {sum(trials) / n:.3f} (M = {M:.4f})")

def multinomial(n: int, probs: list[float], gen: np.random.Generator) -> list[int]:
    """Multinomial as a chain of conditional binomials."""
    counts, left, mass = [], n, 1.0
    for p in probs[:-1]:
        x = int(gen.binomial(left, min(1.0, p / mass))) if left else 0
        counts.append(x)
        left, mass = left - x, mass - p
    return counts + [left]

gen = np.random.default_rng(11)
probs = [0.5, 0.3, 0.2]
mine = np.array([multinomial(20, probs, gen) for _ in range(50_000)])
lib = gen.multinomial(20, probs, size=50_000)
for name, x in (("conditional", mine), ("numpy", lib)):
    print(f"{name:11s}  means {x.mean(axis=0).round(3)}  cov(1, 2) {np.cov(x[:, 0], x[:, 1])[0, 1]:.3f}")
print(f"theory       means {[20 * p for p in probs]}  cov(1, 2) {-20 * 0.5 * 0.3:.3f}")
```

```text
Exp(2):      mean 0.4985 (theory 0.5)
Geom(0.1):   mean 10.011 (theory 10)
categorical: [0.302, 0.198, 0.2, 0.3]
Beta(2, 5):  mean 0.2853 (theory 0.2857), proposals per draw 2.454 (M = 2.4576)
conditional  means [10.018  6.002  3.98 ]  cov(1, 2) -2.990
numpy        means [10.015  5.987  3.999]  cov(1, 2) -2.996
theory       means [10.0, 6.0, 4.0]  cov(1, 2) -3.000
```

A vectorized Wright-Fisher simulator: 20,000 replicate populations with three alleles advance together, one multinomial call per generation.

```python
import numpy as np

def wright_fisher(counts: np.ndarray, generations: int, rng: np.random.Generator) -> np.ndarray:
    """counts: (replicates, alleles) gene-copy counts; each generation redraws 2N copies."""
    two_n = counts.sum(axis=1)
    for _ in range(generations):
        counts = rng.multinomial(two_n, counts / two_n[:, None])
    return counts

rng = np.random.default_rng(3)
start = np.tile([25, 15, 10], (20_000, 1))           # 2N = 50 copies, frequencies 0.5, 0.3, 0.2
p = wright_fisher(start, 20, rng) / 50
H = 1 - (p ** 2).sum(axis=1)                          # expected heterozygosity per replicate
print("mean frequencies", p.mean(axis=0).round(3))
print(f"mean H {H.mean():.4f}, theory {0.62 * (1 - 1 / 50) ** 20:.4f}")
```

```text
mean frequencies [0.499 0.299 0.201]
mean H 0.4135, theory 0.4139
```

Frequencies keep their expectation while heterozygosity decays as predicted, within Monte Carlo error.

## Worked example

> [!example] One Wright-Fisher generation by hand, three alleles
> A population has $2N = 10$ gene copies with alleles A, B, C at frequencies 0.5, 0.3, 0.2. Cumulative thresholds: A if $u < 0.5$, B if $0.5 \le u < 0.8$, C if $u \ge 0.8$ (categorical inversion).
>
> 1. Ten uniforms (from `random.Random(5)`, rounded to two decimals): 0.62, 0.74, 0.80, 0.94, 0.74, 0.92, 0.03, 0.47, 0.94, 0.65.
> 2. Classify each copy: B, B, C, C, B, C, A, A, C, B.
> 3. New counts: A = 2, B = 4, C = 4, new frequencies 0.2, 0.4, 0.4. Expected counts were 5, 3, 2.
> 4. Interpretation: one generation of sampling moved A from 0.5 to 0.2 by chance alone. The standard deviation of the A count is $\sqrt{10 \times 0.5 \times 0.5} \approx 1.6$, so 2 is about 1.9 standard deviations low: unusual but not rare in a population this small. This one-copy-at-a-time inversion is $O(2N \log K)$; the conditional binomial chain gives the same law in $K - 1$ library calls.

## Common misconceptions

> [!warning] "A multinomial is a set of independent binomials"
> Each count is marginally binomial, but drawing them independently breaks the constraint $\sum_i X_i = 2N$: the population size would fluctuate and the negative covariance $-n p_i p_j$ would vanish. Draw them jointly, or with conditional binomials.

> [!warning] "Rejection sampling needs a normalized density"
> Only the ratio $f/(Mg)$ enters the test, so $f$ is needed up to a constant. This is why rejection, and later [[Markov Chain Monte Carlo]], can sample a posterior whose normalizing constant is unknown.

> [!warning] "Inversion is always the method of choice"
> It needs a computable $F^{-1}$ (the normal has none in closed form), it can underflow (the binomial PMF walk above) and it loses accuracy in the far tail. Libraries pick per-distribution algorithms; inversion is the reference for understanding, not always for speed.

## Exercises

> [!question] Exercise 1 (L2)
> The Weibull distribution, used for survival times, has CDF $F(x) = 1 - \exp(-(x/\lambda)^k)$ for $x \ge 0$. Give an inversion sampler, and the draw for $u = 0.5$, $\lambda = 10$, $k = 2$.

> [!success]- Solution
> Solve $u = 1 - \exp(-(x/\lambda)^k)$: $(x/\lambda)^k = -\ln(1 - u)$, so $x = \lambda\,(-\ln(1 - u))^{1/k}$. For $u = 0.5$: $x = 10\sqrt{\ln 2} \approx 8.33$, which is the median. With $k = 1$ this reduces to the exponential sampler with rate $1/\lambda$.

> [!question] Exercise 2 (L2)
> You sample $\mathrm{Beta}(2, 5)$ by rejection from a uniform proposal, but only know $\tilde f(x) = x(1 - x)^4$, without the constant 30. Which $\tilde M$ do you use, what is the acceptance probability, and why do the accepted draws not change?

> [!success]- Solution
> $\tilde M = \max \tilde f = \tilde f(1/5) = 0.2 \times 0.8^4 = 0.08192$. The acceptance test $U \le \tilde f(Y)/\tilde M$ equals $U \le f(Y)/M$ because $\tilde f/\tilde M = (f/30)/(M/30)$: same accepted points, same distribution, acceptance probability still $1/2.4576 \approx 0.41$ (and $c/\tilde M = (1/30)/0.08192$ gives the same number).

> [!question] Exercise 3 (L2, Python)
> Simulate substitution errors in $10^5$ reads of 150 bases with per-base error rate $\varepsilon = 0.001$, once with one Bernoulli draw per base, once by jumping between errors with geometric gaps. Compare errors per read and the fraction of reads with at least one error with theory, and count the uniforms each method consumes.

> [!success]- Solution
> ```python
> import math
> import random
>
> L, eps, reads = 150, 0.001, 100_000
> rng = random.Random(21)
>
> def errors_bernoulli(rng: random.Random) -> list[int]:
>     return [i for i in range(L) if rng.random() < eps]          # L uniforms per read
>
> def errors_skip(rng: random.Random) -> list[int]:
>     """Jump from error to error with geometric gaps: about eps * L + 1 uniforms per read."""
>     pos, out, log_q = -1, [], math.log(1.0 - eps)
>     while True:
>         pos += math.floor(math.log(1.0 - rng.random()) / log_q) + 1
>         if pos >= L:
>             return out
>         out.append(pos)
>
> for f in (errors_bernoulli, errors_skip):
>     hits = [f(rng) for _ in range(reads)]
>     print(f"{f.__name__:16s} errors/read {sum(map(len, hits)) / reads:.4f}  "
>           f"reads with an error {sum(map(bool, hits)) / reads:.4f}")
> print(f"theory           errors/read {L * eps:.4f}  reads with an error {1 - (1 - eps) ** L:.4f}")
> ```
>
> ```text
> errors_bernoulli errors/read 0.1493  reads with an error 0.1381
> errors_skip      errors/read 0.1503  reads with an error 0.1398
> theory           errors/read 0.1500  reads with an error 0.1394
> ```
>
> Both agree with $L\varepsilon = 0.15$ and $1 - 0.999^{150} = 0.1394$. The Bernoulli version uses 150 uniforms per read; the skipping version uses one per error plus one to overshoot the read end, about 1.15: a 130-fold saving that grows as $\varepsilon$ falls (mutations along a genome have $\varepsilon \sim 10^{-8}$).

> [!question] Exercise 4 (L3, Python)
> Sample $Z \mid Z > 3$ for $Z \sim \mathcal N(0, 1)$, first by drawing normals until one exceeds 3, then by rejection from the proposal $3 + \mathrm{Exp}(\lambda = 3)$ with acceptance probability $\exp(-(y - \lambda)^2/2)$. Justify the acceptance rule, and compare mean draws and proposals per draw with theory.

> [!success]- Solution
> Target $f(y) \propto e^{-y^2/2}$ on $y > a$, proposal $g(y) = \lambda e^{-\lambda(y - a)}$. Then $f/g \propto e^{-y^2/2 + \lambda y} = e^{\lambda^2/2} e^{-(y - \lambda)^2/2}$, maximal at $y = \lambda$ when $\lambda \ge a$, so $f/(Mg) = e^{-(y - \lambda)^2/2}$.
>
> ```python
> import math
> import random
>
> a = 3.0
> rng = random.Random(8)
>
> def naive(rng: random.Random) -> tuple[float, int]:
>     t = 0
>     while True:
>         t += 1
>         z = rng.gauss(0.0, 1.0)
>         if z > a:
>             return z, t
>
> def shifted_exponential(rng: random.Random, lam: float = a) -> tuple[float, int]:
>     t = 0
>     while True:
>         t += 1
>         y = a - math.log(1.0 - rng.random()) / lam              # proposal a + Exp(lam)
>         if rng.random() <= math.exp(-(y - lam) ** 2 / 2):       # f / (M g), valid for lam >= a
>             return y, t
>
> tail = 0.5 * math.erfc(a / math.sqrt(2))
> for f in (naive, shifted_exponential):
>     out = [f(rng) for _ in range(5_000)]
>     print(f"{f.__name__:19s} mean {sum(x for x, _ in out) / 5000:.3f}  "
>           f"proposals per draw {sum(t for _, t in out) / 5000:.2f}")
> phi = math.exp(-a * a / 2) / math.sqrt(2 * math.pi)
> print(f"theory: mean {phi / tail:.3f}, naive {1 / tail:.1f}, "
>       f"shifted exponential {1 / (a * math.exp(a * a / 2) * math.sqrt(2 * math.pi) * tail):.3f}")
> ```
>
> ```text
> naive               mean 3.293  proposals per draw 756.10
> shifted_exponential mean 3.284  proposals per draw 1.09
> theory: mean 3.283, naive 740.8, shifted exponential 1.094
> ```
>
> Both give the truncated-normal mean $\varphi(3)/(1 - \Phi(3)) = 3.283$; the naive method needs $1/P(Z > 3) \approx 741$ normals per draw, the tailored envelope about 1.09. (The expected count is $M = 1/P(A)$, with $P(A) = \lambda e^{\lambda^2/2}\sqrt{2\pi}\,P(Z > 3)$ for $\lambda = a$.)

## Mastery checklist

- [ ] 1 Recognized: I can name inversion and rejection and say which library call draws a binomial or multinomial.
- [ ] 2 Understood: I can explain why $F^{-1}(U) \sim F$, why rejection is exact with acceptance $1/M$, and why a multinomial is a chain of binomials.
- [ ] 3 Practiced: I can write exponential, geometric, categorical and rejection samplers and check them against theory.
- [ ] 4 Applied: in [[07-evolution-simulator]], I advance all loci and replicates with vectorized binomial and multinomial draws, and verify heterozygosity decay against $(1 - 1/2N)^t$.
- [ ] 5 Explained: I can teach how to choose an envelope, why naive inversion underflows, when composition, alias tables or hypergeometric draws are the right tool, and how floating point truncates tails.

## References

[^devroye]: [[Non-Uniform Random Variate Generation (Devroye)]] (1986): general principles (inversion, rejection, composition), discrete methods (sequential search, alias method), and algorithms for the normal (polar and Box-Muller methods), binomial and multinomial laws.
[^blitz]: [[Introduction to Probability (Blitzstein)]], 2nd ed., ch. 5 "Continuous Random Variables" (universality of the uniform: $F^{-1}(U)$ has CDF $F$).
[^hartl]: [[Principles of Population Genetics (Hartl)]], 4th ed. (2006), treatment of random genetic drift (Wright-Fisher sampling with replacement, decay of heterozygosity by $1 - 1/(2N)$ per generation).
[^npdist]: [[NumPy Documentation]], 2.5, `Generator` distribution methods: `binomial` and `multinomial` with array-valued parameters, `hypergeometric` and `multivariate_hypergeometric`.
