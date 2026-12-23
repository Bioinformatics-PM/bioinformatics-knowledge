---
aliases:
  - Testing Numerical Code
  - Floating-Point Testing
  - Testing Stochastic Code
  - Test numérique
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Unit Testing]]"
  - "[[Floating-Point Arithmetic]]"
  - "[[Random Number Generation]]"
  - "[[Hypothesis Testing]]"
  - "[[Binomial Distribution]]"
related:
  - "[[Property-Based Testing]]"
  - "[[Benchmarking]]"
  - "[[Continuous Integration]]"
  - "[[Rounding Error]]"
  - "[[Numerical Stability]]"
  - "[[Statistical Power]]"
  - "[[Multiple Testing Correction]]"
  - "[[Pipeline Testing]]"
projects:
  - "[[04-alignment-engine]]"
  - "[[07-evolution-simulator]]"
  - "[[Bioinformatics Lab]]"
sources:
  - "[[Goldberg 1991 - What Every Computer Scientist Should Know About Floating-Point Arithmetic]]"
  - "[[Accuracy and Stability of Numerical Algorithms (Higham)]]"
  - "[[Python Documentation]]"
  - "[[pytest]]"
  - "[[NumPy Documentation]]"
  - "[[Virtanen 2020 - SciPy 1.0 - Fundamental Algorithms for Scientific Computing in Python]]"
  - "[[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]]"
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
---

# Numerical Testing

> [!abstract]
> A test of numerical code compares floats within a tolerance chosen from the expected rounding error, takes its expected values from analytical cases, reference implementations and invariants, and checks stochastic code twice: exactly against itself under a fixed seed, and statistically against the distribution it is supposed to sample.

## Definition

**Numerical testing** is [[Unit Testing]] applied to code whose results are floating-point numbers or random draws. Three things change compared with testing string or integer code:

1. **Equality becomes closeness.** Every floating-point operation rounds, with a relative error bounded by the unit roundoff $u = 2^{-53}$ for doubles,[^goldberg] so two correct implementations of the same formula can differ in the last digits. A test checks $|\hat y - y| \le \text{atol} + \text{rtol}\,|y|$, not $\hat y = y$ ([[Floating-Point Arithmetic]]).
2. **Expected values need an oracle**: an analytical case with a closed-form answer, an independent reference implementation, or an identity the result must satisfy.
3. **Random outputs have no single right answer.** A stochastic function is tested for *reproducibility* (same seed, same output) and for *correct distribution* (a statistical test with a known false-failure rate).

## Why it matters

- Log-likelihoods of [[Hidden Markov Model|HMMs]], phylogenetic trees and read mappers are sums of thousands of logs; HMM algorithms are run on log probabilities precisely because products of probabilities underflow.[^durbin] Exact comparisons on such sums break when the summation order changes, and tolerances that are too loose hide real errors.
- Normalizations such as TPM must sum to $10^6$, posterior probabilities to 1: identities that are cheap to test and catch indexing bugs.
- Simulators ([[07-evolution-simulator]]) and resampling methods are random by design. Without a fixed seed their tests are flaky; with only a fixed seed they test nothing about the distribution.

## Core (L2)

### Choosing the comparison

| Tool | Criterion | Defaults | Use |
|---|---|---|---|
| `math.isclose(a, b)` | $\lvert a-b\rvert \le \max(r \max(\lvert a\rvert,\lvert b\rvert), t)$, symmetric | `rel_tol=1e-09`, `abs_tol=0.0`[^math] | scalars, outside tests |
| `x == pytest.approx(y)` | relative or absolute | `rel=1e-6`, `abs=1e-12`[^approx] | scalars, lists, dicts in pytest |
| `np.testing.assert_allclose(actual, desired)` | $\lvert a-d\rvert \le \text{atol} + \text{rtol}\,\lvert d\rvert$, elementwise | `rtol=1e-07`, `atol=0`, `equal_nan=True`[^nptest] | arrays; shapes must match |

The relative part handles magnitude, the absolute part handles results near 0, where no relative tolerance can work. Defaults are not a decision: pick `rtol` from the computation (Advanced), and add `atol` whenever the expected value can be 0.

### Three kinds of oracle

```mermaid
flowchart TD
    Q["What is the right answer?"] --> A["Analytical case:<br/>closed form on special inputs"]
    Q --> R["Reference implementation:<br/>SciPy, Biopython, naive slow version"]
    Q --> I["Identity or invariant:<br/>sums to 1, round trip, symmetry"]
    A --> T["Compare within a tolerance"]
    R --> T
    I --> T
```

The function under test is the **log-sum-exp**, $\operatorname{lse}(x) = \log \sum_i e^{x_i}$, which adds probabilities stored as logs. Computed naively, $e^{-1000}$ underflows to 0 and $e^{1000}$ overflows; factoring out the maximum $m$ gives the exact identity $\operatorname{lse}(x) = m + \log \sum_i e^{x_i - m}$, in which every exponent is $\le 0$.

```python
import math


def log_sum_exp(xs) -> float:
    """log(sum(exp(x))), computed stably by factoring out the maximum."""
    xs = [float(x) for x in xs]
    if not xs:
        raise ValueError("log_sum_exp of an empty sequence is undefined")
    m = max(xs)
    if m == -math.inf:
        return -math.inf
    return m + math.log(sum(math.exp(x - m) for x in xs))
```

On `[-1000.0, -1000.0]` the naive `math.log(sum(math.exp(x) for x in xs))` raises `ValueError: math domain error` (log of 0), on `[1000.0, 1000.0]` `OverflowError: math range error`; the stable version returns `-999.3068528194401` and `1000.6931471805599`. The tests use the three oracles (`tests/test_lse.py`):

```python
import math

import numpy as np
import pytest
from scipy.special import logsumexp


@pytest.mark.parametrize("a", [0.0, -1000.0, 700.0])
@pytest.mark.parametrize("k", [1, 2, 10])
def test_equal_terms_analytical(a: float, k: int) -> None:
    # log(k e^a) = a + log k: valid even where exp(a) under- or overflows
    assert log_sum_exp([a] * k) == pytest.approx(a + math.log(k), rel=1e-15, abs=1e-15)


def test_zero_result_needs_absolute_tolerance() -> None:
    half = math.log(0.5)
    assert log_sum_exp([half, half]) == pytest.approx(0.0, abs=1e-15)


def test_against_scipy_reference() -> None:
    rng = np.random.default_rng(20261221)
    for _ in range(200):
        x = rng.normal(-500.0, 200.0, size=rng.integers(1, 1000))
        np.testing.assert_allclose(log_sum_exp(x), logsumexp(x), rtol=1e-13)
```

SciPy's `logsumexp` is an independent, widely used implementation,[^scipy] so agreement with it is evidence; agreement with your own earlier output is not. Over the 200 random arrays the worst relative difference was $2.1 \times 10^{-16}$, about two unit roundoffs, so `rtol=1e-13` leaves a margin of about 500 without being loose.

### Testing stochastic code

The function below adds sequencing-like substitution errors: each base is replaced with probability `rate` by one of the 3 other bases, chosen uniformly. It takes the generator as an argument, as [[Random Number Generation]] recommends.

```python
import numpy as np

ALT = {"A": "CGT", "C": "AGT", "G": "ACT", "T": "ACG"}


def add_substitutions(seq: str, rate: float, rng: np.random.Generator) -> str:
    """Replace each base, with probability `rate`, by one of the 3 other bases (uniform)."""
    hit = rng.random(len(seq)) < rate
    pick = rng.integers(0, 3, size=len(seq))
    return "".join(ALT[b][p] if h else b for b, h, p in zip(seq, hit, pick))
```

**Reproducibility test.** Two generators with the same seed must give the same output: here exact equality is right, because it tests determinism, not arithmetic. Noting seeds is a rule of reproducible research,[^sandve] but a seeded output is not a *correct* output, and `Generator` streams may change between NumPy versions,[^nprandom] so never hard-code drawn values as truth.

**Distribution tests.** On $N = 200{,}000$ bases the number of substitutions is $X \sim \mathrm{Binomial}(N, p)$ with mean $Np = 2000$ and standard deviation $\sqrt{Np(1-p)} = 44.5$.[^blitz] Accept when $X$ lies between the $\alpha/2$ and $1 - \alpha/2$ quantiles, with $\alpha = 10^{-6}$; a second test checks that the replacement bases are uniform with a chi-squared goodness-of-fit test ([[Hypothesis Testing]]).

```python
from scipy import stats

N, RATE, ALPHA = 200_000, 0.01, 1e-6


def test_substitution_count_is_binomial() -> None:
    rng = np.random.default_rng(20261221)
    ref = "A" * N
    x = sum(a != b for a, b in zip(ref, add_substitutions(ref, RATE, rng)))
    lo, hi = stats.binom.ppf(ALPHA / 2, N, RATE), stats.binom.isf(ALPHA / 2, N, RATE)
    assert lo <= x <= hi                       # [1786, 2221]; observed 1943


def test_new_bases_are_uniform() -> None:
    out = add_substitutions("A" * N, RATE, np.random.default_rng(20261222))
    observed = [out.count(b) for b in "CGT"]   # [676, 664, 713]
    assert stats.chisquare(observed).pvalue > ALPHA   # p = 0.385
```

The seed makes each statistical test deterministic (it always passes or always fails), and $\alpha$ says how often a *correct* implementation would fail for an arbitrary seed: one in a million. All 14 tests of this section pass (pytest 9.1.1, NumPy 2.5.3, SciPy 1.18.1, Python 3.13).

## Advanced (L3)

### Tolerances from error analysis

For recursive summation of $n$ terms, the computed sum satisfies $|\hat s - s| \le (n-1)\,u \sum_i |x_i| + O(u^2)$.[^higham] The relative error is therefore bounded by $(n-1)\,u\,\kappa$ with the **condition number** $\kappa = \sum_i |x_i| / |\sum_i x_i|$: 1 for terms of one sign (log-likelihoods), unbounded under cancellation. This gives a defensible tolerance: the bound times a small safety factor, never a value tuned until the test passes. The bound is a worst case; rounding errors of random sign usually grow much more slowly (Worked example). NumPy's `sum` often uses partial pairwise summation, which is more accurate than adding terms one by one;[^npsum] two correct sums of the same data can thus differ, which is why exact tests of reductions break across libraries, thread counts or versions.

### Statistical tests at the scale of a suite

- **False failures add up.** With $m$ independent statistical tests at level $\alpha$, a correct implementation fails somewhere with probability $1 - (1-\alpha)^m$: 0.039 for 40 tests at $10^{-3}$. Choose $\alpha$ per test from the suite-level budget, as in [[Multiple Testing Correction]].
- **Power decides the sample size.** A test with tiny $\alpha$ on a small sample passes buggy code too. The buggy variant that draws the new base among all four (so that a quarter of the "substitutions" restore the old base) has true rate 0.0075; it gives 1471 substitutions on the 200,000 bases, far outside $[1786, 2221]$, but at $N = 2000$ the same test detects it with probability $4 \times 10^{-5}$ (Exercise 4). Compute the [[Statistical Power]] against the bugs you fear before trusting a statistical test.
- **Never rerun until green.** A failing statistical test with a fixed seed is either a real bug or an $\alpha$-event; rerunning with new seeds until it passes turns the test into a coin flip.

## Mathematical representation

For a computed value $\hat y$ and a reference $y$: absolute error $|\hat y - y|$, relative error $|\hat y - y| / |y|$ for $y \ne 0$. A combined test accepts when

$$|\hat y - y| \le \text{atol} + \text{rtol}\cdot|y|,$$

with $\text{rtol} \approx c\, n\, u\, \kappa$ for a computation of about $n$ rounding steps, condition number $\kappa$ and safety factor $c$ of 10 to 100, and $\text{atol} > 0$ whenever $y$ can be 0.

> [!tip] In plain words
> The gap between the two values must fit in a tolerance made of two parts: a fixed one, and one proportional to the size of the reference. With atol 0.001, rtol 0.01 and a reference of 200, a gap of up to 2.001 is accepted.

A statistical test of a stochastic function $f$ uses a statistic $T(f(\omega))$ with known null distribution under a correct $f$, and an acceptance region $A$ with $P(T \in A \mid f \text{ correct}) = 1 - \alpha$. For a binomial count, $A = [F^{-1}(\alpha/2), F^{-1}(1-\alpha/2)]$ with $F$ the Binomial$(N, p)$ CDF, approximately $Np \pm z_{1-\alpha/2}\sqrt{Np(1-p)}$ ($z_{1 - 5 \times 10^{-7}} = 4.89$). The power against a bug giving rate $p'$ is $1 - P(X' \in A)$ with $X' \sim \mathrm{Binomial}(N, p')$.

## Computational representation

- `tests/` holds the numerical tests next to the others; heavy statistical tests can carry a marker (`@pytest.mark.slow`) and run in a nightly job of [[Continuous Integration]].
- Reference values computed once by an external tool are stored with their provenance (tool, version, command) in `tests/data/`, never regenerated by the code under test.
- `math.fsum` gives an accurately rounded sum and is a convenient reference for summation tests.[^math]

## Worked example

> [!example] A tolerance for one million log-likelihoods
> A read mapper sums per-read log-likelihoods. Invented data: $10^6$ values drawn from a normal distribution with mean $-50$ and standard deviation 5 (seed 1).
>
> 1. Reference: `math.fsum` gives $s = -50{,}001{,}044.990856$.
> 2. Worst-case bound: all terms are negative, so $\kappa = 1$ and $(n-1)u\sum|x_i| = 5.55 \times 10^{-3}$ absolute, $1.11 \times 10^{-10}$ relative.
> 3. Observed: a plain Python loop is off by $-1.2 \times 10^{-6}$ (relative $2.4 \times 10^{-14}$), NumPy's `sum` by $7.5 \times 10^{-9}$.
> 4. Decision: `rtol=1e-9` is safe for any summation order (10 times the bound) and still catches a single dropped or doubled read, whose effect is about $50 / 5 \times 10^{7} = 10^{-6}$ relative. `rtol=1e-15` would fail on correct code; `rtol=1e-4` would hide a lost read.

## Common misconceptions

> [!warning] "A tolerance of 1e-6 is a safe default"
> It is too strict for an ill-conditioned computation and far too loose for a sum of positive terms in double precision. Derive it from the size and conditioning of the computation, and from the smallest error that would matter scientifically.

> [!warning] "Seeding the generator makes a stochastic test correct"
> A seed makes the test reproducible. Whether the distribution is right is a separate question, answered only by a statistical check (or an analytical one) with a stated false-failure rate.

> [!warning] "The reference implementation is my own previous output"
> A snapshot of earlier output detects *changes*, which is useful as a regression test, but it reproduces any bug present when it was taken. Truth comes from analytical cases, independent implementations or identities.

## Exercises

> [!question] Exercise 1 (L2)
> Choose a comparison and tolerance for: (a) a GC fraction expected to be 0.5; (b) a centered expression vector whose mean should be 0; (c) a log-likelihood of about $-1.2 \times 10^{5}$ summed over 2,000 terms of one sign.

> [!success]- Solution
> (a) `pytest.approx(0.5)`, or `rel=1e-12`: a ratio of two counts has one rounding. (b) The expected value is 0, so a relative tolerance is useless: `abs` scaled by the data, e.g. $n u \max|x_i|$ times a safety factor. (c) $\kappa = 1$, bound $(n-1)u \approx 2.2 \times 10^{-13}$ relative: `rtol=1e-11` is safe.

> [!question] Exercise 2 (L2, Python)
> $\mathrm{TPM}_i = 10^6 \cdot (c_i/l_i) / \sum_j (c_j/l_j)$ for counts $c$ and lengths $l$. Write three tests for a `tpm(counts, lengths)` function: an identity, an analytical case and a metamorphic relation.

> [!success]- Solution
> Identity: `math.isclose(sum(tpm(c, l)), 1e6, rel_tol=1e-12)`. Analytical: equal counts and equal lengths give $10^6/n$ each (`tpm([5]*4, [800]*4)` returns four 250000.0). Metamorphic: multiplying every count by 3 leaves TPM unchanged, compared with `isclose` element by element. On counts `[10, 20, 30]` and lengths `[1000, 2000, 1500]` the result is `[250000.0, 250000.0, 500000.0]` and all three tests pass; use tolerances even when the floats happen to be exact here.

> [!question] Exercise 3 (L2)
> A colleague tests a simulator with `assert simulate(seed=1)[:3] == [0.625..., 0.897..., 0.775...]`, values pasted from a run. What does this test check, and what is missing?

> [!success]- Solution
> It checks that the output did not change, under the same code and library versions: a regression snapshot. It breaks when NumPy changes a `Generator` algorithm[^nprandom] although nothing is wrong, and it passes if the simulator was already wrong when the values were pasted. Missing: a statistical test of the distribution, and analytical cases (rate 0 gives the input back, rate 1 changes every base).

> [!question] Exercise 4 (L3, Python)
> For the binomial test above ($p = 0.01$, $\alpha = 10^{-6}$), compute its power against the buggy rate $p' = 0.0075$ for $N$ = 2,000, 20,000 and 200,000, and the smallest $N$ (to the nearest thousand) giving power 0.99.

> [!success]- Solution
> ```python
> from scipy import stats
> ALPHA, P, P_BUG = 1e-6, 0.01, 0.0075
> def power(n):
>     lo, hi = stats.binom.ppf(ALPHA / 2, n, P), stats.binom.isf(ALPHA / 2, n, P)
>     return 1 - (stats.binom.cdf(hi, n, P_BUG) - stats.binom.cdf(lo - 1, n, P_BUG))
> for n in (2_000, 20_000, 200_000):
>     print(n, round(power(n), 6))
> # 2000 3.8e-05
> # 20000 0.100389
> # 200000 1.0
> ```
>
> Scanning $N$ by steps of 1,000 gives power $\ge 0.99$ first at $N = 74{,}000$. With a strict $\alpha$, a small sample cannot see a 25 % bias in the rate: size the test for the bug, not only for the false-failure rate.

> [!question] Exercise 5 (L3)
> A suite contains 40 independent statistical tests. What is the probability of at least one false failure at $\alpha = 10^{-3}$ per test? Which per-test $\alpha$ keeps it at $10^{-4}$?

> [!success]- Solution
> $1 - 0.999^{40} = 0.039$: about one run in 25 fails on correct code, and people learn to ignore red builds. Solving $1 - (1-\alpha)^{40} = 10^{-4}$ gives $\alpha = 2.50 \times 10^{-6}$, practically the Bonferroni value $10^{-4}/40$.

## Mastery checklist

- [ ] 1 Recognized: I can name the three kinds of oracle and say why floats are compared with a tolerance.
- [ ] 2 Understood: I can explain the difference between `math.isclose`, `pytest.approx` and `assert_allclose`, and why a zero result needs `atol`.
- [ ] 3 Practiced: I can write analytical, reference and identity tests for a numerical function, and seeded binomial and chi-squared tests for a stochastic one.
- [ ] 4 Applied: the scoring functions of [[04-alignment-engine]] and the simulators of [[07-evolution-simulator]] have tests with derived tolerances and statistical checks of known power.
- [ ] 5 Explained: I can teach how to derive a tolerance from an error bound and how to budget false failures and power across a test suite.

## References

[^goldberg]: [[Goldberg 1991 - What Every Computer Scientist Should Know About Floating-Point Arithmetic]], relative error and machine epsilon as the rounding bound ($2^{-53}$ for doubles).
[^math]: [[Python Documentation]], 3.13, Library Reference, `math`: `isclose` (formula, defaults `rel_tol=1e-09`, `abs_tol=0.0`) and `fsum` (accurate floating-point sum).
[^approx]: [[pytest]], API reference, `pytest.approx`: default relative tolerance `1e-6` and absolute tolerance `1e-12` (docstring of pytest 9.1.1).
[^nptest]: [[NumPy Documentation]], `numpy.testing.assert_allclose`: signature `(actual, desired, rtol=1e-07, atol=0, equal_nan=True, ...)`, compares the difference to `atol + rtol * abs(desired)`, does not broadcast (docstring of NumPy 2.5.3).
[^npsum]: [[NumPy Documentation]], `numpy.sum`, notes: adding each number individually limits precision; NumPy often uses partial pairwise summation instead (docstring of NumPy 2.5.3).
[^nprandom]: [[NumPy Documentation]], "Random sampling": the legacy `RandomState` stream is frozen, algorithmic improvements are reserved for `Generator`.
[^scipy]: [[Virtanen 2020 - SciPy 1.0 - Fundamental Algorithms for Scientific Computing in Python]]: SciPy's scope includes special functions and statistics, the modules providing `logsumexp`, the binomial distribution and `chisquare`.
[^sandve]: [[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]], rule 6: note the random seeds of analyses that include randomness.
[^blitz]: [[Introduction to Probability (Blitzstein)]], the binomial distribution, its mean $np$ and variance $np(1-p)$; chapter not verified.
[^higham]: [[Accuracy and Stability of Numerical Algorithms (Higham)]], treatment of summation: error bound for recursive summation and the condition of a sum; chapter not verified.
[^durbin]: [[Biological Sequence Analysis (Durbin)]], treatment of HMM algorithms: computing with logarithms of probabilities to avoid underflow; section not verified.
