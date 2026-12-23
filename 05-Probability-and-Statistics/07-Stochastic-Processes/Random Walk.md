---
aliases:
  - Simple Random Walk
  - Gambler's Ruin
  - Marche aléatoire
tags:
  - type/concept
  - domain/statistics
  - domain/mathematics
  - domain/bioinformatics
  - domain/physics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Stochastic Process]]"
  - "[[Bernoulli Process]]"
  - "[[Expected Value]]"
  - "[[Variance]]"
  - "[[Central Limit Theorem]]"
related:
  - "[[Diffusion]]"
  - "[[Brownian Motion]]"
  - "[[Markov Chain]]"
  - "[[Absorbing Markov Chain]]"
  - "[[BLAST]]"
  - "[[E-Value]]"
  - "[[Smith-Waterman Algorithm]]"
  - "[[Seed and Extend]]"
  - "[[Gene Set Enrichment Analysis]]"
  - "[[Extreme Value Distribution]]"
  - "[[Diffusion Approximation]]"
projects:
  - "[[04-alignment-engine]]"
  - "[[05-sequence-search]]"
  - "[[bio-simulation]]"
sources:
  - "[[Physical Biology of the Cell (Phillips)]]"
  - "[[Karlin 1990 - Methods for Assessing the Statistical Significance of Molecular Sequence Features]]"
  - "[[Altschul 1990 - Basic Local Alignment Search Tool]]"
  - "[[Subramanian 2005 - Gene Set Enrichment Analysis]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
---

# Random Walk

> [!abstract]
> A random walk is a running total of independent random steps: its drift decides where it heads, its $\sqrt{n}$ fluctuations decide how far it strays, and its hitting probabilities say how likely it is to reach one level before another. It describes a diffusing molecule, the score of an alignment extension and the running sum of an enrichment test.

## Definition

A **random walk** is the sequence of partial sums
$$S_n = S_0 + \xi_1 + \xi_2 + \dots + \xi_n, \qquad n = 0, 1, 2, \dots$$
of independent, identically distributed **steps** $\xi_i$, started at $S_0$. In the **simple** random walk each step is $+1$ with probability $p$ and $-1$ with probability $q = 1 - p$; it is symmetric when $p = 1/2$. A molecule kicked left or right by solvent collisions performs such a walk in space.[^pboc] The simple walk is a re-encoding of a [[Bernoulli Process]] ($\xi_i = 2X_i - 1$), and every random walk is a [[Markov Chain]] on its possible positions: the next position depends only on the current one.

> [!tip] In plain words
> The position is the starting point plus all the steps made so far. Picture a walker who tosses a coin, one step forward for heads, one step back for tails: from 0, the steps +1, +1, −1 lead to 1.

## Why it matters

- **Molecular motion.** Diffusion of proteins, metabolites and labelled molecules is a random walk; its mean squared displacement grows linearly in time ([[Diffusion]], [[Brownian Motion]]).[^pboc]
- **Alignment scores.** Read along one diagonal of two sequences, the cumulative alignment score is a random walk: drifting down between unrelated sequences, up through a similar region. Karlin and Altschul derived from this random model the significance of high-scoring segments, the basis of [[BLAST]] [[E-Value|E-values]].[^karlin][^altschul]
- **Enrichment statistics.** Gene set enrichment analysis walks down a ranked gene list, stepping up at genes of the set and down otherwise; the enrichment score is the walk's maximum deviation from zero ([[Gene Set Enrichment Analysis]]).[^gsea]
- **Hitting problems everywhere.** "Reach level $b$ before level 0" is the question behind fixation versus loss of an allele ([[Absorbing Markov Chain]]) and the stopping rule of an alignment extension ([[Seed and Extend]]).

## Core (L2)

### Drift and spread

With step mean $\mu = E[\xi]$ (the **drift**) and step variance $\sigma^2$:
$$E[S_n] = S_0 + n\mu, \qquad \operatorname{Var}(S_n) = n\sigma^2,$$
since variances of independent steps add ([[Variance]]). The drift grows like $n$ and the typical fluctuation like $\sigma\sqrt n$: they are equal when $n = \sigma^2/\mu^2$. Before that, a walk can wander against its drift; long after, the drift dominates. By the [[Central Limit Theorem]], $S_n$ is approximately normal with mean $n\mu$ and variance $n\sigma^2$. With $\mu = 0$, the mean square $E[(S_n - S_0)^2] = n\sigma^2$ grows linearly: the origin of $\langle x^2\rangle = 2Dt$ in [[Diffusion]].

> [!tip] In plain words
> Each step moves the walk by $\mu$ on average, so the average position follows a straight line. Around it, the spread grows more slowly, because steps partly cancel: after 100 steps, it is 10 times that of one step, not 100 times.

### Hitting probabilities: the gambler's ruin

A simple walk starts at $a$, between absorbing barriers $0$ and $b$ ($0 < a < b$). Let $h_a$ be the probability of reaching $b$ before $0$. Conditioning on the first step (**first-step analysis**):
$$h_a = p\,h_{a+1} + q\,h_{a-1}, \qquad h_0 = 0, \quad h_b = 1.$$

> [!tip] In plain words
> Picture a gambler with $a$ coins who stops at $b$ coins or at zero. The next bet leads to one coin more with chance $p$, or one less with chance $q$. The chance of success now is the average of the two, with these weights.

The solution, with $\rho = q/p$, is
$$h_a = \frac{1 - \rho^a}{1 - \rho^b} \quad (p \ne q), \qquad h_a = \frac{a}{b} \quad (p = q = 1/2).$$

> [!tip] In plain words
> With a fair coin, the chance of reaching the top is the share of the way already done: from 3 with a top at 10, it is 0.3. A slight bias changes a lot: with $p = 0.45$, the same start gives about 0.13.

For the symmetric walk the expected time to hit either barrier is $a(b - a)$, also by first-step analysis. A small bias matters a lot: from $a = 5$ with $b = 10$, $h_5 = 0.5$ for $p = 0.5$ but $0.268$ for $p = 0.45$ and $0.004$ for $p = 0.25$ (Exercise 2).

### Negative drift: how high does the walk ever go?

Take $p < q$ (drift $p - q < 0$), start at 0, and ask for the probability of ever reaching $h > 0$. Put the lower barrier at $-L$ and let $L \to \infty$: shifting by $L$, this is $h_L$ with $b = L + h$, and $\frac{1-\rho^L}{1-\rho^{L+h}} \to \rho^{-h}$ because $\rho > 1$. The maximum $M = \max_n S_n$ is therefore geometric:
$$P(M \ge h) = \left(\frac{p}{q}\right)^h = e^{-\lambda h}, \qquad \lambda = \ln\frac{q}{p} > 0.$$

> [!tip] In plain words
> To reach level $h$, the walk must gain one level, $h$ times in a row, each time with the same chance $p/q$. So these chances multiply. With $p/q = 1/2$, reaching 3 has a chance of 1/8, and reaching 10 about 1/1000.

The same $\lambda$ is the positive root of $E[e^{\lambda \xi}] = p\,e^{\lambda} + q\,e^{-\lambda} = 1$. A walk with negative drift climbs a little often, and a lot exponentially rarely.

### The score of an ungapped alignment

Score two aligned sequences site by site with $s(a_i, b_i)$: the cumulative score $S_n$ is a random walk whose steps depend on whether the sites are related.

![[random-walk-local-score.svg]]

*Simulated toy data (code below): +1 per match, −1 per mismatch. Between unrelated sites a match has probability 1/4, so the drift is $\frac14 - \frac34 = -\frac12$ per site; inside the similar block the drift is positive. Top: $S(n)$ and its running minimum. Bottom: the local score $R(n)$, the rise of $S$ above its running minimum, peaks at the end of the similar block.*

- **Negative drift is required.** For random, unrelated sequences, the expected score per aligned pair must be negative, while a positive score must be possible; otherwise long alignments score high simply by being long and "local" alignments would extend over whole sequences.[^karlin][^durbin2]
- **Local score = walk reflected at zero.** $R_n = \max(0, R_{n-1} + \xi_n)$ restarts whenever the running score turns negative: this is the [[Smith-Waterman Algorithm]] recursion restricted to one diagonal (no gaps), and the best ungapped local alignment score is $\max_n R_n$.[^durbin2]
- **Why an extension can stop early.** BLAST finds short seed matches and extends them into high-scoring segment pairs.[^altschul] Past the end of a similar region the walk drifts down again; once it has fallen $d$ below its best value, the chance of ever climbing back is about $e^{-\lambda d}$ ($3^{-d}$ in the figure's scoring). That is why a seed-and-extend search can abandon an extension after a modest drop with little loss ([[Seed and Extend]]).

### The running sum of gene set enrichment

GSEA orders all genes by how strongly they distinguish two phenotypes, then walks down the list: the running sum increases at each gene of the set $G$ and decreases at each other gene, and the enrichment score is its maximum deviation from zero.[^gsea] A set concentrated at the top of the list produces an early climb, like the similar block in the figure. Two differences from the walks above: the steps are not independent (the list contains exactly $|G|$ set members, so the walk is a **bridge** that can be tuned to end at zero), and the published method weights steps by each gene's correlation with the phenotype. Significance is therefore not read from a formula but from a null distribution built by permuting the phenotype labels ([[Permutation Test]]).[^gsea]

## Advanced (L3)

### Karlin-Altschul statistics

For two random sequences with letter frequencies $p_i$ and a scoring scheme $s_{ij}$ with negative expected score, Karlin and Altschul showed that high-scoring segment scores have an exponential tail governed by the positive solution $\lambda$ of
$$\sum_{i,j} p_ip_j\,e^{\lambda s_{ij}} = 1,$$
and that the expected number of segment pairs scoring at least $S$ between sequences of lengths $m$ and $n$ is approximately $E = K\,m\,n\,e^{-\lambda S}$, with $K$ a second computable constant.[^karlin] The equation for $\lambda$ is exactly $E[e^{\lambda\xi}] = 1$ for the step $\xi = s(a, b)$ with independent letters: the same $\lambda$ as the geometric law of the maximum above. Consequences, read straight off the formula ([[E-Value]]):

- Setting $E = 1$, the best score between random sequences is about $\ln(Kmn)/\lambda$: it grows only logarithmically with the search space (Exercise 5).
- Doubling the database doubles $E$ for a fixed score, and costs $\ln 2/\lambda$ extra score units to compensate (Exercise 4).
- Fluctuations of the maximum around $\ln(Kmn)/\lambda$ follow an [[Extreme Value Distribution]] (Gumbel type):[^durbin2] the maximum of many nearly independent excursions, each with an exponential tail.

> [!tip] In plain words
> Take every pair of letters, compute $e$ to the power $\lambda$ times its score, and average, each pair weighted by its chance $p_i p_j$. $\lambda$ is the positive number that makes this average exactly 1. The larger it is, the faster high scores become rare.

The theory covers ungapped segments; gapped alignments break the simple random-walk picture and need further work ([[E-Value]]).

### Recurrence and the continuum limit

- **The symmetric walk always comes back, slowly.** With $p = 1/2$, $h_a = a/b \to 0$ as $b \to \infty$: the walk from $a$ hits 0 with probability 1. Its expected hitting time $a(b - a)$ diverges with $b$, so the return is certain but its expected time is infinite.
- **Diffusive scaling.** Rescaling time by $n$ and space by $\sqrt n$ turns a walk with zero drift into [[Brownian Motion]], and a walk with drift $\mu/\sqrt n$ into Brownian motion with drift. This is how discrete models, from molecular steps to Wright-Fisher allele frequencies, are replaced by diffusions ([[Diffusion Approximation]]).

## Mathematical representation

- Steps $\xi_i$ i.i.d. with mean $\mu$ and variance $\sigma^2$; $S_n = S_0 + \sum_{i=1}^n \xi_i$, $E[S_n] = S_0 + n\mu$, $\operatorname{Var}(S_n) = n\sigma^2$. Simple walk: ruin probabilities, duration and the law of the maximum as derived above.
- **Local score.** $R_0 = 0$, $R_n = \max(0, R_{n-1} + \xi_n)$. Then $R_n = S_n - \min_{0 \le j \le n} S_j$ (Exercise 6), so $\max_n R_n = \max_{0 \le j \le k}(S_k - S_j)$: the largest rise of the walk, the score of the maximal-scoring segment.
- **Karlin-Altschul**: $\lambda > 0$ solves $\sum_{i,j} p_ip_je^{\lambda s_{ij}} = 1$, which requires $\sum_{i,j} p_ip_js_{ij} < 0$ and some $s_{ij} > 0$; $E \approx Kmn\,e^{-\lambda S}$.[^karlin]

## Computational representation

The toy data behind the figure: cumulative score, local score and maximal segment, with the standard library.

```python
import random


def toy_pair(n: int = 160, block: tuple[int, int] = (70, 110), identity: float = 0.85, seed: int = 15):
    """Two invented DNA sequences, unrelated except a similar block (0-based, half-open)."""
    rng = random.Random(seed)
    a = [rng.choice("ACGT") for _ in range(n)]
    b = [x if block[0] <= i < block[1] and rng.random() < identity else rng.choice("ACGT")
         for i, x in enumerate(a)]
    return "".join(a), "".join(b)


def running_scores(a: str, b: str, match: int = 1, mismatch: int = -1):
    """Cumulative score S(n) and local score R(n) = max(0, R(n-1) + step)."""
    s, r = [0], [0]
    for x, y in zip(a, b):
        step = match if x == y else mismatch
        s.append(s[-1] + step)
        r.append(max(0, r[-1] + step))
    return s, r


def best_segment(r: list[int]) -> tuple[int, int, int]:
    """(start, end, score): the maximal segment covers sites start+1..end (1-based)."""
    end = max(range(len(r)), key=r.__getitem__)
    start = end
    while r[start] > 0:
        start -= 1
    return start, end, r[end]


a, b = toy_pair()
s, r = running_scores(a, b)
start, end, score = best_segment(r)
print("S(160) =", s[-1], " lowest S =", min(s), " best segment: sites", start + 1, "to", end, "score", score)
print("matches outside the block:", sum(x == y for x, y in zip(a[:70] + a[110:], b[:70] + b[110:])), "of 120")
```

```text
S(160) = -34  lowest S = -43  best segment: sites 70 to 110 score 31
matches outside the block: 28 of 120
```

The segment starts one site before the block: site 70 matched by chance. Computing $\lambda$ for any step distribution by bisection, and checking the geometric law of the maximum by simulation:

```python
import math
import random


def karlin_lambda(steps: dict[float, float]) -> float:
    """Positive root of sum_s P(s) exp(lam * s) = 1 (needs E[s] < 0 and some s > 0)."""
    assert sum(s * pr for s, pr in steps.items()) < 0 and max(steps) > 0
    f = lambda lam: sum(pr * math.exp(lam * s) for s, pr in steps.items()) - 1
    lo, hi = 1e-6, 1.0
    while f(hi) < 0:
        hi *= 2
    for _ in range(100):                      # bisection: f(lo) < 0 < f(hi)
        mid = (lo + hi) / 2
        lo, hi = (mid, hi) if f(mid) < 0 else (lo, mid)
    return (lo + hi) / 2


lam = karlin_lambda({+1: 0.25, -1: 0.75})
print(round(lam, 4), round(math.log(3), 4))

rng = random.Random(4)
reps, horizon = 50_000, 60
maxima = []
for _ in range(reps):
    x = m = 0
    for _ in range(horizon):
        x += 1 if rng.random() < 0.25 else -1
        m = max(m, x)
    maxima.append(m)
for h in (1, 2, 3, 4):
    print(h, round(sum(m >= h for m in maxima) / reps, 4), round(math.exp(-lam * h), 4))
```

```text
1.0986 1.0986
1 0.3367 0.3333
2 0.1139 0.1111
3 0.0379 0.037
4 0.0126 0.0123
```

## Worked example

> [!example] Is the toy segment of the figure significant?
> 1. **Null drift.** Unrelated sites match with probability 1/4: $\mu = \frac14(+1) + \frac34(-1) = -\frac12$, $\sigma^2 = 1 - \mu^2 = \frac34$. Over the 120 sites outside the block, $E[S] = -60$ with standard deviation $\sqrt{90} \approx 9.5$ if they were contiguous; the observed sites matched 28 times of 120 ($\approx 0.23$), as expected.
> 2. **Signal drift.** Inside the block a site matches with probability $0.85 + 0.15 \times \frac14 = 0.8875$, so $\mu = 2(0.8875) - 1 = 0.775$ per site: about $+31$ over 40 sites, the observed rise.
> 3. **Tail of a random rise.** $\lambda = \ln 3$, so a random walk with this null drift climbs at least 31 above a given low point with probability $3^{-31} \approx 1.6 \times 10^{-15}$.
> 4. **Many starting points.** A climb could start anywhere among roughly 160 positions: about $160 \times 1.6 \times 10^{-15} \approx 3 \times 10^{-13}$ expected chance segments of that score. This is the logic of $Kmn\,e^{-\lambda S}$ with $K$ set to 1 for illustration; real E-values use the computed $K$ and the full search space ([[E-Value]]).
> 5. **Conclusion.** A rise of 31 cannot plausibly come from the null walk: the block is detected, and its boundaries are fuzzy by a site or two because unrelated sites still match a quarter of the time.

## Common misconceptions

> [!warning] "An unbiased walk stays near its starting point"
> Its mean stays put, but its spread grows like $\sqrt n$ and it eventually reaches every level. Zero drift does not mean zero displacement ([[Diffusion]]).

> [!warning] "Any positive-scoring scheme works for local alignment"
> If unrelated sequences have a positive expected score, the score of an alignment grows with its length and the best "local" alignment spans whole sequences.[^karlin][^durbin2] Local alignment statistics need negative drift under the null.

> [!warning] "The GSEA running sum is a random walk with independent steps"
> The number of set members is fixed and genes are drawn without replacement from the ranking, so steps are dependent, and the published statistic weights them; significance comes from permutations, not from random-walk formulas.[^gsea]

## Exercises

> [!question] Exercise 1 (L2)
> Scoring +1 per match and −1 per mismatch, two unrelated DNA sequences match at each site with probability 1/4. (a) Give the mean and standard deviation of the score after 100 sites. (b) After how many sites does the drift equal one standard deviation? (c) What is the drift per site inside a block where sequences are 85 % identical by descent (other sites matching by chance)?

> [!success]- Solution
> (a) $\mu = -1/2$, $\sigma^2 = E[\xi^2] - \mu^2 = 1 - 1/4 = 3/4$: mean $-50$, standard deviation $\sqrt{75} \approx 8.66$. (b) $n|\mu| = \sigma\sqrt n$ gives $n = \sigma^2/\mu^2 = 3$: after only three sites the downward trend is as large as the noise. (c) Match probability $0.85 + 0.15/4 = 0.8875$, drift $2 \times 0.8875 - 1 = 0.775$ per site.

> [!question] Exercise 2 (L2)
> A simple walk starts at 5 between absorbing barriers 0 and 10. Compute the probability of hitting 10 first for $p = 0.5$, $0.45$ and $0.25$, and the expected duration for $p = 0.5$.

> [!success]- Solution
> With $\rho = q/p$: $p = 0.5$ gives $5/10 = 0.5$; $p = 0.45$ gives $\rho = 11/9$ and $h_5 = \frac{1 - \rho^5}{1 - \rho^{10}} = \frac{1}{1 + \rho^5} \approx 0.268$; $p = 0.25$ gives $\rho = 3$ and $h_5 = 1/(1 + 3^5) = 1/244 \approx 0.0041$. (When $b = 2a$, $1 - \rho^{2a} = (1 - \rho^a)(1 + \rho^a)$ simplifies the formula.) A 5 % bias per step nearly halves the chance of reaching the top; simulating 100,000 walks with a seeded generator gives 0.499, 0.270 and 0.004. Expected duration for $p = 0.5$: $a(b - a) = 5 \times 5 = 25$ steps.

> [!question] Exercise 3 (L2)
> In the ±1 scoring of Exercise 1, an extension has reached its best score and then dropped 3 below it while crossing unrelated sequence. What is the probability that it ever gets back to its best score? And after a drop of 10?

> [!success]- Solution
> Regaining the best score means climbing $h = 3$ above the current position with drift $-1/2$: $P = (p/q)^3 = (1/3)^3 \approx 0.037$. After a drop of 10: $3^{-10} \approx 1.7 \times 10^{-5}$. In unrelated sequence the walk almost never recovers from a moderate drop, which is why stopping there loses little; inside a similar region the drift is positive and these numbers do not apply.

> [!question] Exercise 4 (L3)
> A DNA scoring scheme gives +2 per match and −1 per mismatch, with independent uniform bases. (a) Check that it is valid for local alignment statistics. (b) Find $\lambda$ in closed form. (c) By how much must a score increase to keep the same E-value when the database doubles?

> [!success]- Solution
> (a) $E[\xi] = 2 \cdot \frac14 - 1 \cdot \frac34 = -\frac14 < 0$, and a positive score is possible. (b) Solve $\frac14 e^{2\lambda} + \frac34 e^{-\lambda} = 1$. With $y = e^\lambda$: $y^3 - 4y + 3 = 0 = (y - 1)(y^2 + y - 3)$. The root $y = 1$ is $\lambda = 0$; the positive one is $y = \frac{-1 + \sqrt{13}}{2} \approx 1.3028$, so $\lambda = \ln 1.3028 \approx 0.2645$. (c) $E \propto mn\,e^{-\lambda S}$: doubling $mn$ is compensated by $\Delta S = \ln 2/\lambda \approx 2.62$ score units. `karlin_lambda({+2: 0.25, -1: 0.75})` gives the same $\lambda$.

> [!question] Exercise 5 (L3, Python)
> Simulate the maximal local score $\max_n R_n$ of a random ±1 walk with $P(+1) = 1/4$ for walks of length 1,000 and 10,000 (400 replicates each). Compare the difference of the mean maxima with $\ln(10)/\lambda$.

> [!success]- Solution
> ```python
> import math
> import random
>
>
> def max_local_score(n: int, rng: random.Random) -> int:
>     """Max of R(k) = max(0, R(k-1) + step) over a random +1/-1 walk with P(+1) = 1/4."""
>     r = best = 0
>     for _ in range(n):
>         r = max(0, r + (1 if rng.random() < 0.25 else -1))
>         best = max(best, r)
>     return best
>
>
> rng = random.Random(12)
> reps = 400
> means = {}
> for n in (1_000, 10_000):
>     means[n] = sum(max_local_score(n, rng) for _ in range(reps)) / reps
>     print(n, round(means[n], 2))
> print("difference:", round(means[10_000] - means[1_000], 2), " ln(10)/lambda:", round(math.log(10) / math.log(3), 2))
> ```
>
> ```text
> 1000 5.33
> 10000 7.42
> difference: 2.09  ln(10)/lambda: 2.1
> ```
>
> Ten times more sequence adds only about $\ln 10/\lambda \approx 2.1$ to the best chance score, as $\ln(Kn)/\lambda$ predicts whatever the constant $K$: chance scores grow logarithmically with the search space.

> [!question] Exercise 6 (L3)
> Prove that $R_n = S_n - \min_{0 \le j \le n} S_j$ for $S_0 = R_0 = 0$, and deduce that $\max_n R_n$ is the score of the maximal-scoring segment.

> [!success]- Solution
> Let $m_n = \min_{0 \le j \le n} S_j$ and $D_n = S_n - m_n \ge 0$, with $D_0 = 0 = R_0$. Since $m_n = \min(m_{n-1}, S_n)$, $D_n = \max(S_n - m_{n-1}, 0) = \max(D_{n-1} + \xi_n, 0)$, which is the recursion of $R_n$; by induction $D_n = R_n$. A segment from site $j+1$ to $k$ scores $S_k - S_j$; for fixed end $k$ the best start makes $S_j$ minimal, giving $R_k$, and maximizing over $k$ gives $\max_k R_k$. The local score is the largest rise of the walk above an earlier low point, which is exactly what the figure shows.

## Mastery checklist

- [ ] 1 Recognized: I can define a random walk, its drift and the simple walk as partial sums of a Bernoulli process.
- [ ] 2 Understood: I can explain $n\mu$ versus $\sigma\sqrt n$, derive the gambler's ruin by first-step analysis and the geometric law of the maximum under negative drift.
- [ ] 3 Practiced: I can compute $\lambda$ for a scoring scheme, the local score recursion and the maximal segment, and check them by simulation.
- [ ] 4 Applied: in [[04-alignment-engine]] or [[05-sequence-search]], I scored random and related sequence pairs, plotted their running scores and related their best chance scores to $\ln(mn)/\lambda$.
- [ ] 5 Explained: I can teach why local alignment needs negative drift, how Karlin-Altschul statistics yield E-values, and why the GSEA running sum needs permutations instead.

## References

[^pboc]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), treatment of diffusion: random walks of molecules kicked by solvent collisions, mean squared displacement.
[^karlin]: [[Karlin 1990 - Methods for Assessing the Statistical Significance of Molecular Sequence Features]], *PNAS* 87(6):2264-2268: random sequence model with general scoring schemes, negative expected score, $\lambda$ and the $Kmn\,e^{-\lambda S}$ formula.
[^altschul]: [[Altschul 1990 - Basic Local Alignment Search Tool]], *Journal of Molecular Biology* 215(3):403-410: word seeds extended into high-scoring segment pairs, with significance from the statistics of maximal segment pair scores.
[^gsea]: [[Subramanian 2005 - Gene Set Enrichment Analysis]], *PNAS* 102(43):15545-15550: running-sum enrichment score along the ranked gene list, weighted Kolmogorov-Smirnov-like statistic, phenotype-label permutations.
[^durbin2]: [[Biological Sequence Analysis (Durbin)]], ch. 2 "Pairwise alignment" (local alignment with the zero floor, the requirement of a negative expected score for random matches, significance of scores and the extreme value distribution of maximal local scores).
