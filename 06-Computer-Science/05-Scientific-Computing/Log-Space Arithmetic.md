---
aliases:
  - Log-Sum-Exp
  - LogSumExp
  - Log-Sum-Exp Trick
  - Log Domain
  - Log Probabilities
  - logaddexp
  - Arithmétique en espace logarithmique
tags:
  - type/concept
  - domain/computer-science
  - domain/mathematics
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Logarithm]]"
  - "[[Floating-Point Arithmetic]]"
  - "[[Rounding Error]]"
  - "[[Likelihood Function]]"
related:
  - "[[Numerical Stability]]"
  - "[[Hidden Markov Model]]"
  - "[[Forward-Backward Algorithm]]"
  - "[[Viterbi Algorithm]]"
  - "[[Felsenstein Pruning Algorithm]]"
  - "[[Mixture Model]]"
  - "[[Expectation-Maximization Algorithm]]"
  - "[[Markov Chain Monte Carlo]]"
  - "[[Bayes' Theorem]]"
  - "[[Phred Quality Score]]"
projects:
  - "[[08-phylogenetic-engine]]"
sources:
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[Felsenstein 1981 - Evolutionary Trees from DNA Sequences]]"
  - "[[Python Documentation]]"
---

# Log-Space Arithmetic

> [!abstract]
> Store each probability $p$ as $\ell = \log p$: products become sums and never underflow, and sums of probabilities are computed with the log-sum-exp trick $\log\sum_i e^{\ell_i} = m + \log\sum_i e^{\ell_i - m}$ with $m = \max_i \ell_i$, which is how HMM, phylogenetic and mixture likelihoods are computed in practice.

## Definition

**Log-space arithmetic** represents a non-negative quantity $p$ by its logarithm $\ell = \log p$ (with $\log 0 = -\infty$) and performs every operation on the logarithms: multiplication becomes addition, division subtraction, a power a multiplication ([[Logarithm]]), and addition is computed by the **log-sum-exp** function

$$\operatorname{LSE}(\ell_1, \dots, \ell_n) = \log \sum_{i=1}^{n} e^{\ell_i} = m + \log \sum_{i=1}^{n} e^{\ell_i - m}, \qquad m = \max_i \ell_i,$$

an identity that holds for any $m$; choosing the maximum makes the largest exponential exactly 1, so the sum can neither overflow nor underflow to 0. Probabilistic sequence analysis uses it because the probabilities of long sequences are far too small for floating point: HMM algorithms are run either on logarithms or with rescaled variables.[^durbin]

> [!tip] In plain words
> To add numbers known only by their logarithms, set the largest aside, add them all up relative to it, then put it back. With two logs of $-1000$, the result is about $-999.3$, although $e^{-1000}$ itself is too small for the computer and becomes 0.

## Why it matters

- **Hidden Markov models.** The forward algorithm for a sequence of a few thousand bases multiplies thousands of transition and emission probabilities; computed directly, its variables underflow to 0 after a few hundred positions (532 in the Advanced example). Gene finders, profile HMM searches ([[Profile Hidden Markov Model]]) and CpG-island detectors work in log space or with scaling ([[Hidden Markov Model]], [[Forward-Backward Algorithm]]).[^durbin]
- **Phylogenetic likelihoods.** The pruning algorithm multiplies, at each internal node, sums over ancestral states of transition probabilities times the children's partial likelihoods;[^felsenstein] the tree likelihood is a product over thousands of sites, so programs add site log-likelihoods ([[Felsenstein Pruning Algorithm]], [[08-phylogenetic-engine]]).
- **Posteriors and mixtures.** Bayes' rule normalizes $P(D \mid k)\,P(k)$ by $\sum_j P(D \mid j)\,P(j)$: with deep sequencing data every term underflows, and the normalization is a log-sum-exp ([[Bayes' Theorem]], [[Mixture Model]], [[Expectation-Maximization Algorithm]]).
- **Tiny p-values and acceptance ratios.** $\log p$ survives where $p$ underflows (a z-score of 40 gives $\log_{10} p \approx -349$, [[Rounding Error]]); Metropolis acceptance tests compare log-ratios ([[Markov Chain Monte Carlo]]).

## Core (L2)

### Why logarithms

Doubles cover about $10^{-308}$ to $10^{308}$ (down to $5 \times 10^{-324}$ with subnormals): a product of likelihoods of $10^{-3}$ per site reaches exactly 0 at 108 sites ([[Floating-Point Arithmetic]]). Its logarithm, $-3n\ln 10$, is an ordinary number for any realistic $n$. The rule: **convert to logs on input, never form the product, and exponentiate only at the end, if ever.** Taking the log of a product that has already underflowed returns $-\infty$ ([[Likelihood Function]]).

### The operations

```mermaid
flowchart LR
    P["probabilities p, q"] -->|"log on input"| L["log-values a = log p, b = log q"]
    L --> M["p · q  →  a + b"]
    L --> D["p / q  →  a − b"]
    L --> W["p^k  →  k · a"]
    L --> S["p + q  →  logaddexp(a, b)"]
    L --> C["1 − p  →  log(−expm1(a))"]
    M & D & W & S & C --> R["log-result"]
    R -->|"exp only if needed and representable"| O["probability"]
```

Multiplications are exact translations. Sums and complements need care: they are where cancellation, overflow and underflow would otherwise enter.

### Log-sum-exp

Shifting by the maximum, then adding back (Python 3.13; standard library):

```python
import math
import numpy as np
from scipy.special import logsumexp as sp_logsumexp

NEG_INF = -math.inf

def logsumexp(logs):
    """log(sum(exp(l) for l in logs)), without overflow or underflow."""
    m = max(logs)
    if m == NEG_INF:                      # all terms are log(0)
        return NEG_INF
    return m + math.log(sum(math.exp(l - m) for l in logs))

def logaddexp(a, b):
    """log(exp(a) + exp(b)) for two log-values."""
    if a < b:
        a, b = b, a
    if b == NEG_INF:
        return a
    return a + math.log1p(math.exp(b - a))

logs = [-1000.0, -1001.0, -1002.0]
print("naive sum of probabilities:", sum(math.exp(l) for l in logs))
print("logsumexp:", logsumexp(logs), "| pairwise logaddexp:", logaddexp(logaddexp(logs[0], logs[1]), logs[2]))
try:
    math.exp(1000.0)
except OverflowError as err:
    print("OverflowError:", err, "| logsumexp([1000, 999]) =", logsumexp([1000.0, 999.0]))
post = [math.exp(l - logsumexp(logs)) for l in logs]          # normalized posterior (softmax)
print("posterior:", [round(p, 4) for p in post], "sum =", sum(post))
```

```text
naive sum of probabilities: 0.0
logsumexp: -999.5923940355556 | pairwise logaddexp: -999.5923940355557
OverflowError: math range error | logsumexp([1000, 999]) = 1000.3132616875182
posterior: [0.6652, 0.2447, 0.09] sum = 0.9999999999999518
```

After the shift, every exponent $\ell_i - m$ is $\le 0$, so no term overflows, and the largest term is exactly $e^0 = 1$, so the sum is at least 1 and its logarithm is safe; terms more than about 745 below the maximum underflow to 0, harmlessly, because they could not change the sum anyway. The two-term version uses `log1p` for accuracy when $e^{b-a}$ is small ([[Rounding Error]]).

### Normalizing in log space

A posterior distribution over $K$ hypotheses is computed from log-scores $s_k = \log P(D \mid k) + \log P(k)$:

$$P(k \mid D) = \exp\big(s_k - \operatorname{LSE}(s_1, \dots, s_K)\big).$$

> [!tip] In plain words
> Subtracting the log of the total amounts to dividing by the total: each hypothesis gets its share, and the shares add up to 1. Only differences between scores matter: two hypotheses 2 apart get about 88 % and 12 %.

This is the **softmax** function. The posteriors above sum to $1 - 5 \times 10^{-14}$, not $1 - 10^{-16}$: the log-values near $-1000$ carry absolute rounding errors of order $10^{-13}$, which become relative errors of that size in the probabilities (Advanced).

## Advanced (L3)

### The forward algorithm in log space

A two-state HMM in the style of the CpG-island model of Durbin's chapter 3 (parameters invented: island state `+` emits C and G more often, background `-` emits A and T more often, switching probability 0.01).[^durbin] The forward variable $f_l(i) = P(x_1 \dots x_i, \pi_i = l)$ obeys $f_l(i) = e_l(x_i) \sum_k f_k(i-1)\, a_{kl}$; in log space, with $F_l(i) = \log f_l(i)$,

$$F_l(i) = \log e_l(x_i) + \operatorname{LSE}_k\big(F_k(i-1) + \log a_{kl}\big), \qquad \log P(x) = \operatorname{LSE}_k F_k(L).$$

> [!tip] In plain words
> To be in state $l$ at position $i$, add up all the ways to arrive there, then multiply by the chance that $l$ emits the letter seen. In logs, multiplying becomes adding, and adding becomes LSE. At the end, add up over the last states.

The alternative is **scaling**: divide the forward variables by their sum $c_i$ at each position and accumulate $\sum_i \log c_i = \log P(x)$.[^durbin] Viterbi needs only products and maxima, so it runs on plain sums of logs, with no LSE at all.[^durbin]

```python
states = "+-"
log_start = [math.log(0.5), math.log(0.5)]
log_trans = [[math.log(0.99), math.log(0.01)],
             [math.log(0.01), math.log(0.99)]]
emit = [{"A": 0.15, "C": 0.35, "G": 0.35, "T": 0.15},
        {"A": 0.30, "C": 0.20, "G": 0.20, "T": 0.30}]
log_emit = [{b: math.log(p) for b, p in e.items()} for e in emit]

rng = np.random.default_rng(3)
seq = "".join(rng.choice(list("ACGT"), size=5000, p=[0.25, 0.25, 0.25, 0.25]))   # invented sequence

def forward_naive(seq):
    f = [0.5 * emit[k][seq[0]] for k in range(2)]
    first_zero = None
    for i, b in enumerate(seq[1:], start=1):
        f = [emit[l][b] * sum(f[k] * math.exp(log_trans[k][l]) for k in range(2)) for l in range(2)]
        if first_zero is None and f == [0.0, 0.0]:
            first_zero = i
    return sum(f), first_zero

def forward_log(seq):
    lf = [log_start[k] + log_emit[k][seq[0]] for k in range(2)]
    for b in seq[1:]:
        lf = [log_emit[l][b] + logsumexp([lf[k] + log_trans[k][l] for k in range(2)]) for l in range(2)]
    return logsumexp(lf)

def forward_scaled(seq):
    f = [0.5 * emit[k][seq[0]] for k in range(2)]
    log_scale = 0.0
    for i, b in enumerate(seq):
        if i > 0:
            f = [emit[l][b] * sum(f[k] * math.exp(log_trans[k][l]) for k in range(2)) for l in range(2)]
        c = sum(f)
        f = [v / c for v in f]
        log_scale += math.log(c)
    return log_scale

def viterbi_log(seq):
    v = [log_start[k] + log_emit[k][seq[0]] for k in range(2)]
    for b in seq[1:]:
        v = [log_emit[l][b] + max(v[k] + log_trans[k][l] for k in range(2)) for l in range(2)]
    return max(v)

p, first_zero = forward_naive(seq)
print("naive P(x):", p, "| all forward variables are 0 from position", first_zero)
print("log P(x), log space:", forward_log(seq))
print("log P(x), scaling:  ", forward_scaled(seq))
print("log P(x, best path), Viterbi:", viterbi_log(seq))
```

```text
naive P(x): 0.0 | all forward variables are 0 from position 532
log P(x), log space: -7000.343581640361
log P(x), scaling:   -7000.343581640364
log P(x, best path), Viterbi: -7055.414407019076
```

Both remedies agree to 13 digits. Scaling uses one division per state and position and a single logarithm per position, while log space calls `exp` and `log` inside every sum: implementations choose by measuring ([[Performance Profiling]]). The Viterbi score is the probability of the single best path; the forward value sums over all $2^{5000}$ paths and is $e^{55}$ times larger, which is why $\max$ is not a substitute for LSE.

**Vectorized.** With the log-emissions in a $2 \times L$ array, each step is one call to `scipy.special.logsumexp` along an axis (`np.logaddexp` and `np.logaddexp.reduce` are the NumPy equivalents):

```python
LE = np.array([[log_emit[k][b] for b in seq] for k in range(2)])       # 2 x L log-emissions
LT = np.array(log_trans)
lf = np.log([0.5, 0.5]) + LE[:, 0]
for i in range(1, len(seq)):
    lf = LE[:, i] + sp_logsumexp(lf[:, None] + LT, axis=0)
print("NumPy/SciPy:", sp_logsumexp(lf))
```

```text
NumPy/SciPy: -7000.343581640361
```

The recursion over positions stays a Python loop (each step depends on the previous); the vectorization is over states, which pays off for profile HMMs with hundreds of states.

### What log space costs in precision

A log-value $\ell$ is stored with absolute error up to half its ulp, and $d(e^\ell)/e^\ell = d\ell$: an absolute error in $\ell$ is a relative error in $p$. Near $\ell = -6907.76$ (a product of 1000 per-site likelihoods of $10^{-3}$):

```python
l = -6907.755278982137
print("ulp of l:", math.ulp(l), "-> relative precision of p = exp(l):", math.ulp(l) / 2)
```

```text
ulp of l: 9.094947017729282e-13 -> relative precision of p = exp(l): 4.547473508864641e-13
```

About 12 significant digits instead of 16: entirely adequate for comparing likelihoods, but log-likelihoods of $-10^{6}$ and beyond carry absolute errors near $10^{-10}$, to keep in mind when differences of log-likelihoods are small ([[Rounding Error]]).

### Complements, differences and edge cases

- **Complement** $\log(1 - p)$ from $\ell = \log p$: `log(-expm1(l))` is accurate when $p$ is close to 1 ($\ell$ near 0), `log1p(-exp(l))` when $p$ is small; each fails in the other regime ([[Rounding Error]], Exercise 5).
- **Difference** $\log(p - q)$ for $p > q$: $a + \log(-\operatorname{expm1}(b - a))$, which cancels when $p \approx q$ like any subtraction.
- **Signs**: log space represents only non-negative numbers. Sums with mixed signs need a separate sign (`scipy.special.logsumexp(..., return_sign=True)`).
- **All terms impossible**: if every $\ell_i = -\infty$, the shift computes $-\infty - (-\infty) = \text{NaN}$; handle it explicitly, as the functions above and the libraries do:

```python
for l in (-1e-20, -0.5, -50.0):
    print(f"l={l:g}  log1p(-exp(l))={math.log1p(-math.exp(l)) if math.exp(l) < 1 else -math.inf:.6g}  "
          f"log(-expm1(l))={math.log(-math.expm1(l)) if math.expm1(l) > -1 else 0.0:.6g}")
a = np.array([-np.inf, -np.inf])
with np.errstate(invalid="ignore"):
    print("naive shift:", a.max() + np.log(np.exp(a - a.max()).sum()), "| scipy:", sp_logsumexp(a), "| numpy:", np.logaddexp.reduce(a))
```

```text
l=-1e-20  log1p(-exp(l))=-inf  log(-expm1(l))=-46.0517
l=-0.5  log1p(-exp(l))=-0.932752  log(-expm1(l))=-0.932752
l=-50  log1p(-exp(l))=-1.92875e-22  log(-expm1(l))=0
naive shift: nan | scipy: -inf | numpy: -inf
```

### One recursion, two semirings

Forward and Viterbi are the same dynamic program with different "addition": $(\operatorname{LSE}, +)$ for the total probability, $(\max, +)$ for the best path. Both pairs satisfy the distributive law $c + \operatorname{LSE}(a, b) = \operatorname{LSE}(c + a, c + b)$ and $c + \max(a, b) = \max(c + a, c + b)$, which is what lets dynamic programming factor the sum over exponentially many paths into a recursion over positions. Writing the recursion once, parameterized by the "sum" operation, gives both algorithms from one code path ([[Viterbi Algorithm]], [[Dynamic Programming]]).

## Mathematical representation

For $p, q \ge 0$ with $a = \log p$, $b = \log q$ (natural logarithms unless stated):

| Probability space | Log space |
|---|---|
| $pq$, $p/q$, $p^k$ | $a + b$, $a - b$, $ka$ |
| $p + q$ | $\max(a, b) + \operatorname{log1p}\big(e^{-\lvert a - b\rvert}\big)$ |
| $\sum_i p_i$ | $\operatorname{LSE}(a_1, \dots, a_n) = m + \log\sum_i e^{a_i - m}$, $m = \max_i a_i$ |
| $p_k / \sum_i p_i$ | $\exp\big(a_k - \operatorname{LSE}(a)\big)$ (softmax) |
| $1 - p$ | $\log(-\operatorname{expm1}(a))$ if $a > -\ln 2$, else $\operatorname{log1p}(-e^{a})$ |
| $0$ | $-\infty$ |

Properties of LSE: $\max_i a_i \le \operatorname{LSE}(a) \le \max_i a_i + \log n$; $\partial \operatorname{LSE}/\partial a_i = \operatorname{softmax}(a)_i$; LSE is convex, commutative and associative ($\operatorname{LSE}(a, b, c) = \operatorname{LSE}(\operatorname{LSE}(a, b), c)$). **Change of base**: $\log_{10} p = \ln p / \ln 10$; Phred scores are $-10\log_{10}$ of an error probability, bits use $\log_2$ ([[Phred Quality Score]]).

## Computational representation

| Need | Standard library | NumPy | SciPy |
|---|---|---|---|
| sum of two log-values | write `logaddexp` as above | `np.logaddexp(a, b)`, `np.logaddexp2` (base 2) | |
| sum of many | shift by `max`, `math.fsum` of exps | `np.logaddexp.reduce(a, axis=...)` | `scipy.special.logsumexp(a, axis=..., b=weights, return_sign=...)` |
| normalize | `exp(l - lse)` | | `scipy.special.softmax`, `log_softmax` |
| $\log(1 + x)$, $e^x - 1$ | `math.log1p`, `math.expm1`[^math] | `np.log1p`, `np.expm1` | |
| log of a tail probability | | | `dist.logsf`, `dist.logcdf`, `dist.logpdf` |

Store log-likelihoods, log-priors and log-posteriors in files and data frames as such (columns named `log_lik`, with the base stated); converting to probabilities for display is the last step.

## Worked example

> [!example] Log-sum-exp by hand
> Three hypotheses have log-scores $s = (-1000, -1001, -1002)$ (natural logs, invented).
> 1. **Shift**: $m = -1000$; $s - m = (0, -1, -2)$.
> 2. **Exponentiate the shifted values**: $(1, 0.367879, 0.135335)$; sum $1.503215$.
> 3. **Logarithm**: $\ln 1.503215 = 0.407606$; $\operatorname{LSE}(s) = -1000 + 0.407606 = -999.592394$, as computed above.
> 4. **Posteriors**: $1/1.503215 = 0.6652$, $0.367879/1.503215 = 0.2447$, $0.135335/1.503215 = 0.0900$.
> 5. **Check the bounds**: $-1000 \le -999.59 \le -1000 + \ln 3 = -998.90$.
>
> The naive route computes $e^{-1000} = 0$ three times and returns $\ln 0 = -\infty$: the shift changed nothing mathematically and everything numerically.

## Common misconceptions

> [!warning] "Take the log at the end"
> By the end, the product is 0 and its logarithm is $-\infty$. Logs are taken on the inputs, before any product is formed ([[Likelihood Function]]).

> [!warning] "LSE is basically the max, so use the max"
> Only when one term dominates. For the 5000-base sequence, the best path (Viterbi) has log-probability $-7055.4$ and the sum over paths $-7000.3$: the max underestimates the likelihood by a factor $e^{55}$. Posterior probabilities, EM updates and likelihood comparisons need the sum.

> [!warning] "Shift by the mean, or by any constant"
> The identity holds for any shift, but only $m = \max$ guarantees that no term overflows and that the sum is at least 1. Shifting $(-100, -2000)$ by their mean $-1050$ produces $e^{950}$, which overflows (doubles stop near $e^{709.8}$); shifting by the maximum produces $e^{0}$ and $e^{-1900}$, a harmless 1 and 0.

> [!warning] "Log space is always more accurate"
> It removes underflow, not rounding. Probabilities recovered from log-values near $-7000$ have 12 significant digits, complements need `expm1`/`log1p`, and log space cannot hold negative numbers without a separate sign.

## Exercises

> [!question] Exercise 1 (L2)
> Compute $\log(e^{-2} + e^{-5})$ to four decimals with the two-term formula, and $\log_{10}$ of the probability that three bases with Phred qualities 20, 30 and 40 are *all* wrong (independent errors).

> [!success]- Solution
> $\max = -2$, $\log(e^{-2} + e^{-5}) = -2 + \ln(1 + e^{-3}) = -2 + \ln 1.049787 = -2 + 0.048587 = -1.9514$. Error probabilities $10^{-2}, 10^{-3}, 10^{-4}$: the product is a sum of $\log_{10}$: $-2 - 3 - 4 = -9$, i.e. $p = 10^{-9}$ (Phred 90). In Phred units, independent joint events simply add their qualities.

> [!question] Exercise 2 (L2)
> A variant caller computes natural log-likelihoods $(-1500, -1490, -1520)$ for genotypes 0/0, 0/1 and 1/1 (invented), with a uniform prior. Give the posterior probabilities, and say which one cannot be represented if computed naively.

> [!success]- Solution
> Shift by $m = -1490$: $(-10, 0, -30)$, exponentials $(4.54 \times 10^{-5}, 1, 9.36 \times 10^{-14})$, sum $1.0000454$. Posteriors: 0/0 $4.54 \times 10^{-5}$, 0/1 $0.99995$, 1/1 $9.36 \times 10^{-14}$. The prior cancels because it is uniform. Naively, every $e^{-1500}$-sized likelihood is 0 and the posterior is $0/0$, NaN for all three.

> [!question] Exercise 3 (L2, Python)
> A 10,000-base read (invented) could come from a GC-rich or an AT-rich organism, with prior 1/2 each and i.i.d. base models (GC-rich: A, C, G, T = 0.2, 0.3, 0.3, 0.2; AT-rich: 0.3, 0.2, 0.2, 0.3). Compute both log-likelihoods, the log-likelihood of the 50/50 mixture and the posterior of each origin.

> [!success]- Solution
> ```python
> rng = np.random.default_rng(11)
> read = "".join(rng.choice(list("ACGT"), size=10_000, p=[0.2, 0.3, 0.3, 0.2]))   # invented read
> models = {"GC-rich": {"A": 0.2, "C": 0.3, "G": 0.3, "T": 0.2},
>           "AT-rich": {"A": 0.3, "C": 0.2, "G": 0.2, "T": 0.3}}
> weights = {"GC-rich": 0.5, "AT-rich": 0.5}
> counts = {b: read.count(b) for b in "ACGT"}
> log_lik = {m: sum(n * math.log(p[b]) for b, n in counts.items()) for m, p in models.items()}
> print({m: round(v, 2) for m, v in log_lik.items()})
> print("naive mixture:", sum(weights[m] * math.exp(log_lik[m]) for m in models))
> log_mix = logsumexp([math.log(weights[m]) + log_lik[m] for m in models])
> print("log mixture likelihood:", round(log_mix, 4))
> print("posterior:", {m: math.exp(math.log(weights[m]) + log_lik[m] - log_mix) for m in models})
> ```
>
> ```text
> {'GC-rich': -13659.16, 'AT-rich': -14474.95}
> naive mixture: 0.0
> log mixture likelihood: -13659.8488
> posterior: {'GC-rich': 1.0, 'AT-rich': 0.0}
> ```
>
> Counting bases first turns 10,000 log-terms into 4 (`n * log p`). The mixture log-likelihood is the GC-rich one plus $\log 0.5$, since the AT-rich term is negligible. The AT-rich posterior underflows to 0 when exponentiated; kept as a log-posterior it is $-14474.95 + \ln 0.5 + 13659.85 \approx -815.8$, a number that can still be reported and compared.

> [!question] Exercise 4 (L3)
> Prove $\max_i a_i \le \operatorname{LSE}(a) \le \max_i a_i + \log n$ and $\partial\operatorname{LSE}/\partial a_i = \operatorname{softmax}(a)_i$. Deduce that $|\operatorname{LSE}(a + \Delta) - \operatorname{LSE}(a)| \le \max_i |\Delta_i|$, and say what this means for rounding errors in the inputs.

> [!success]- Solution
> With $m = \max_i a_i$: $\sum_i e^{a_i - m}$ contains the term $e^0 = 1$ and $n$ terms at most 1, so it lies in $[1, n]$; taking logs and adding $m$ gives the bounds. Differentiating $\log\sum_j e^{a_j}$ gives $e^{a_i}/\sum_j e^{a_j}$, the softmax, whose components are non-negative and sum to 1. By the mean value theorem, $\operatorname{LSE}(a + \Delta) - \operatorname{LSE}(a) = \sum_i w_i \Delta_i$ with weights $w$ from a softmax, a convex combination, hence bounded by $\max_i |\Delta_i|$. Absolute errors in the log-inputs are never amplified: LSE is perfectly conditioned in absolute terms ([[Condition Number]]), so a log-space DP accumulates at most the absolute rounding errors of its steps.

> [!question] Exercise 5 (L3, Python)
> Write `log1mexp(l)` computing $\log(1 - e^{\ell})$ for $\ell \le 0$ by choosing between `log(-expm1(l))` and `log1p(-exp(l))` at $\ell = -\ln 2$. Test it on $\ell \in \{-10^{-20}, -10^{-5}, -0.69, -0.70, -5, -50\}$ and explain the choice of threshold.

> [!success]- Solution
> ```python
> def log1mexp(l):
>     """log(1 - exp(l)) for l <= 0, accurate for l near 0 and for very negative l."""
>     if l > -math.log(2):
>         return math.log(-math.expm1(l))
>     return math.log1p(-math.exp(l))
>
> for l in (-1e-20, -1e-5, -0.69, -0.70, -5.0, -50.0):
>     print(f"{l:>8g} {log1mexp(l):.12g}")
> ```
>
> ```text
>   -1e-20 -46.0517018599
>   -1e-05 -11.512930465
>    -0.69 -0.696304297144
>     -0.7 -0.686341002808
>       -5 -0.00676074944949
>      -50 -1.92874984796e-22
> ```
>
> For $\ell$ near 0, $p = e^\ell$ is near 1 and `1 - exp(l)` cancels; `expm1` computes $e^\ell - 1$ directly. For very negative $\ell$, $1 - p$ is near 1 and its logarithm is a tiny number that `log1p` gets right where `log(-expm1(l))` returns `log(1.0) = 0`. At $\ell = -\ln 2$, $p = 1/2$ and both are accurate, so it is a safe switching point. The two values at $-0.69$ and $-0.70$ straddle it and vary smoothly.

## Mastery checklist

- [ ] 1 Recognized: I can say why products of probabilities underflow and that log space turns them into sums.
- [ ] 2 Understood: I can derive the log-sum-exp trick, explain the choice of the maximum as shift, and normalize posteriors with softmax.
- [ ] 3 Practiced: I can implement `logsumexp`, `logaddexp` and `log1mexp`, and a log-space or scaled forward algorithm that matches a reference.
- [ ] 4 Applied: [[08-phylogenetic-engine]] computes site and tree log-likelihoods without underflow, with tests on long alignments.
- [ ] 5 Explained: I can teach the precision cost of log space, scaling versus logs, the $(\max, +)$ and $(\operatorname{LSE}, +)$ semirings behind Viterbi and forward, and the edge cases ($-\infty$, signs, complements).

## References

[^durbin]: [[Biological Sequence Analysis (Durbin)]], ch. 3 "Markov chains and hidden Markov models": the CpG-island example, the Viterbi and forward algorithms, and their numerical stability (Viterbi in logarithms; forward with logarithms or scaled variables).
[^felsenstein]: [[Felsenstein 1981 - Evolutionary Trees from DNA Sequences]], *J Mol Evol* 17:368-376: the likelihood of a tree computed recursively from the tips to the root, site by site, with sums over the states of internal nodes.
[^math]: [[Python Documentation]], 3.13, Library Reference, `math`: `log1p` (accurate for x near zero) and `expm1` (full precision for small x).
