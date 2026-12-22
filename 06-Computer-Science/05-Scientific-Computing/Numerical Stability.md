---
aliases:
  - Stable Algorithm
  - Backward Stability
  - Forward Error
  - Backward Error
  - Compensated Summation
  - Kahan Summation
  - Welford's Algorithm
  - Stabilité numérique
tags:
  - type/concept
  - domain/computer-science
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Floating-Point Arithmetic]]"
  - "[[Rounding Error]]"
  - "[[Variance]]"
related:
  - "[[Condition Number]]"
  - "[[Log-Space Arithmetic]]"
  - "[[LU Decomposition]]"
  - "[[QR Decomposition]]"
  - "[[Numerical Linear Algebra]]"
  - "[[Numerical Testing]]"
  - "[[Descriptive Statistics]]"
  - "[[Forward-Backward Algorithm]]"
projects:
  - "[[07-evolution-simulator]]"
  - "[[08-phylogenetic-engine]]"
sources:
  - "[[Numerical Linear Algebra (Trefethen)]]"
  - "[[Accuracy and Stability of Numerical Algorithms (Higham)]]"
  - "[[Goldberg 1991 - What Every Computer Scientist Should Know About Floating-Point Arithmetic]]"
  - "[[Python Documentation]]"
---

# Numerical Stability

> [!abstract]
> An algorithm is numerically stable when its rounding errors do no more harm than a tiny perturbation of its input would: judge it by its backward error, not only by how far its answer is from the truth, and prefer the stable variants of everyday computations (two-pass or updating variance, compensated or pairwise summation, backward recurrences).

## Definition

Let $f$ be a problem (a map from data $x$ to a result $y = f(x)$) and $\tilde f$ an algorithm for it in floating point. The **forward error** is the distance between the computed and the exact result, $\lVert \tilde f(x) - f(x) \rVert / \lVert f(x) \rVert$. The **backward error** is the size of the smallest input perturbation that explains the computed result exactly: the smallest $\lVert \Delta x \rVert / \lVert x \rVert$ with $\tilde f(x) = f(x + \Delta x)$.[^tb14][^higham] An algorithm is **stable** if it gives nearly the right answer to nearly the right question, and **backward stable** if it gives exactly the right answer to nearly the right question: $\tilde f(x) = f(\tilde x)$ for some $\tilde x$ with $\lVert \tilde x - x \rVert / \lVert x \rVert = O(u)$, $u$ the unit roundoff.[^tb14] Stability is a property of the **algorithm**; sensitivity to the data is a property of the **problem**, its [[Condition Number]].

## Why it matters

- **Variance of large-valued data.** The textbook one-pass formula $\big(\sum x^2 - (\sum x)^2/n\big)/(n - 1)$ returns 4.0 instead of 2.5 for five genomic coordinates near $1.5 \times 10^8$ (Worked example), and garbage for any measurement with a large mean relative to its spread (retention times, masses, coordinates) ([[Variance]], [[Descriptive Statistics]]).
- **Streaming statistics.** Summaries of billions of reads or of a running simulation ([[07-evolution-simulator]]) must be computed in one pass, which requires a stable updating formula rather than the unstable one-pass one.
- **Long sums in low precision.** Summing a million per-site log-likelihoods in `float32` loses four digits with a naive loop and none with compensated or pairwise summation (Core); GPU and memory-bound code often uses `float32` ([[08-phylogenetic-engine]]).
- **Choosing library routines.** Solving with pivoted LU or QR instead of explicit inverses or normal equations is a stability decision ([[LU Decomposition]], [[QR Decomposition]]).

## Core (L2)

### Problem versus algorithm

![[forward-backward-error-diagram.svg]]

The computed result $\hat y$ is compared with $y = f(x)$ in the output space (forward error) and traced back to an input $x + \Delta x$ that $f$ maps exactly to $\hat y$ (backward error). For a backward stable algorithm, the forward error is at most about the condition number $\kappa$ times the backward error, so the relative forward error is $O(\kappa u)$.[^tb15] Large forward error therefore has two possible causes, and the backward error tells them apart. Summing three numbers (Python 3.13, NumPy 2.5; exact references with `fractions`):

```python
import math
from fractions import Fraction
from decimal import Decimal, getcontext
import numpy as np

xs = [1e16, 1.0, -1e16]
s_hat = (xs[0] + xs[1]) + xs[2]
s_exact = sum(Fraction(v) for v in xs)
print("computed", s_hat, "exact", s_exact)
x_tilde = [Fraction(xs[0]) - 1, Fraction(xs[1]), Fraction(xs[2])]   # move x1 by 1, a relative 1e-16
print("exact sum of perturbed data:", sum(x_tilde), "| relative perturbation:", float(1 / Fraction(xs[0])))
kappa = sum(abs(v) for v in xs) / abs(float(s_exact))
print(f"condition number of this sum: {kappa:.1e}")
```

```text
computed 0.0 exact 1
exact sum of perturbed data: 0 | relative perturbation: 1e-16
condition number of this sum: 2.0e+16
```

The forward error is 100 %. The backward error is tiny: the computed 0 is the *exact* sum of data in which the first term moved by $10^{-16}$ relative, less than $u$. Recursive summation is backward stable; this particular sum is ill-conditioned, with $\kappa = \sum|x_i| / |\sum x_i| = 2 \times 10^{16}$. No summation order rescues data like this, while an unstable algorithm can ruin a well-conditioned problem, as the next two examples show.

### Variance: one pass versus two passes

```python
def var_naive(xs):
    n = len(xs)
    s, sq = 0.0, 0.0
    for x in xs:
        s += x
        sq += x * x
    return (sq - s * s / n) / (n - 1)

def var_two_pass(xs):
    n = len(xs)
    mean = sum(xs) / n
    return sum((x - mean) ** 2 for x in xs) / (n - 1)

def var_welford(xs):
    n, mean, m2 = 0, 0.0, 0.0
    for x in xs:
        n += 1
        delta = x - mean
        mean += delta / n
        m2 += delta * (x - mean)
    return m2 / (n - 1)

def var_exact(xs):
    fx = [Fraction(x) for x in xs]
    m = sum(fx) / len(fx)
    return sum((x - m) ** 2 for x in fx) / (len(fx) - 1)

pos = [150_000_001.0, 150_000_002.0, 150_000_003.0, 150_000_004.0, 150_000_005.0]  # invented coordinates
print("coordinates:", var_naive(pos), var_two_pass(pos), var_welford(pos), float(var_exact(pos)), np.var(pos, ddof=1))

rng = np.random.default_rng(42)
noise = rng.normal(0.0, 1.0, 10_000)
print(f"{'mean/sd':>8} {'naive':>10} {'two-pass':>10} {'Welford':>10}")
for shift in (0.0, 1e3, 1e5, 1e7, 1e9):
    data = list(noise + shift)
    ex = var_exact(data)
    errs = [abs(Fraction(f(data)) - ex) / ex for f in (var_naive, var_two_pass, var_welford)]
    print(f"{shift:>8.0e} " + " ".join(f"{float(e):>10.1e}" for e in errs))
```

```text
coordinates: 4.0 2.5 2.5 2.5 2.5
 mean/sd      naive   two-pass    Welford
   0e+00    2.9e-15    3.7e-15    4.6e-16
   1e+03    9.1e-09    2.6e-15    2.4e-14
   1e+05    2.9e-05    1.8e-15    2.5e-12
   1e+07    7.0e-01    5.3e-15    1.6e-11
   1e+09    7.7e+03    7.6e-12    5.8e-08
```

All three compute the same mathematical quantity, which is well conditioned with respect to the data. The naive formula subtracts two sums of squares that agree in their leading digits, so its error grows like $(\bar x / s)^2$ times the error of those sums ([[Rounding Error]]): at a mean-to-spread ratio of $10^7$ it is 70 % wrong, at $10^9$ it is off by a factor 7,700. The two-pass algorithm first centers the data, then sums squares of small numbers: it stays at full precision until $10^9$. **Welford's updating recurrence** keeps a running mean and a running sum of squared deviations $M_2$, so it needs one pass, like the naive formula, while remaining accurate.[^higham] Use two passes when the data are in memory and the updating form when they stream.

### Summation: compensated and pairwise

Summing a million invented per-site log-likelihoods stored in `float32` (unit roundoff $2^{-24} \approx 6 \times 10^{-8}$):

```python
def naive_sum(xs):
    s = xs.dtype.type(0)
    for x in xs:
        s += x
    return s

def kahan_sum(xs):
    s = xs.dtype.type(0)
    c = xs.dtype.type(0)
    for x in xs:
        y = x - c
        t = s + y
        c = (t - s) - y
        s = t
    return s

ll = rng.uniform(-3.0, -0.1, 1_000_000).astype(np.float32)   # invented per-site log-likelihoods
ref = math.fsum(ll.astype(np.float64))
for name, val in [("naive float32", naive_sum(ll)), ("Kahan float32", kahan_sum(ll)),
                  ("np.sum float32", ll.sum()), ("naive float64", naive_sum(ll.astype(np.float64)))]:
    print(f"{name:15s} {float(val):16.4f}  rel.err {abs(float(val) - ref) / abs(ref):.1e}")
print(f"{'exact':15s} {ref:16.4f}")
```

```text
naive float32      -1549838.5000  rel.err 3.8e-05
Kahan float32      -1549779.6250  rel.err 2.2e-08
np.sum float32     -1549779.6250  rel.err 2.2e-08
naive float64      -1549779.5912  rel.err 0.0e+00
exact              -1549779.5912
```

In **compensated (Kahan) summation**, `c` captures the low-order part lost when `y` was added to the large `s` (`(t - s) - y` is exactly that loss, up to rounding) and subtracts it from the next term; the error bound becomes about $2u\sum|x_i|$, independent of $n$, instead of growing with $n$.[^goldberg] **Pairwise summation** adds in a balanced tree, so each value passes through about $\log_2 n$ additions and the error bound grows like $u \log_2 n$.[^higham] NumPy's `sum` matched the compensated result here; Python's `math.fsum` goes further and returns the correctly rounded sum.[^math] Accumulating in a wider type also works: the `float64` loop is exact here because every partial sum is a multiple of $2^{-27}$ below $2^{21}$, which fits in 53 bits.

## Advanced (L3)

**Unstable recurrences.** The integrals $E_n = \int_0^1 x^n e^{x-1}\,dx$ satisfy $E_0 = 1 - 1/e$ and, by parts, $E_n = 1 - nE_{n-1}$. Each step multiplies the error already present by $n$, so the initial rounding error of $E_0$ is multiplied by $n!$. Run backward, $E_{n-1} = (1 - E_n)/n$ divides the error by $n$ at each step, so even a crude start ($E_{30} = 0$) converges:

```python
getcontext().prec = 60
E_exact = [Decimal(1) - Decimal(1) / Decimal(1).exp()]
for n in range(1, 31):
    E_exact.append(1 - n * E_exact[-1])
forward = [1 - 1 / math.e]
for n in range(1, 31):
    forward.append(1 - n * forward[-1])
backward = [0.0] * 31                     # start from the crude guess E_30 = 0
for n in range(30, 0, -1):
    backward[n - 1] = (1 - backward[n]) / n
print(f"{'n':>3} {'forward':>14} {'backward':>12} {'exact':>12}")
for n in (0, 5, 10, 15, 18, 20):
    print(f"{n:>3} {forward[n]:>14.6g} {backward[n]:>12.8f} {float(E_exact[n]):>12.8f}")
```

```text
  n        forward     backward        exact
  0       0.632121   0.63212056   0.63212056
  5       0.145533   0.14553294   0.14553294
 10      0.0838771   0.08387707   0.08387707
 15      0.0590338   0.05901754   0.05901754
 18     -0.0294537   0.05011985   0.05011985
 20       -30.1924   0.04554488   0.04554488
```

The forward recurrence produces a negative "integral" of a positive function at $n = 18$. Length is not the danger: dynamic-programming recurrences over thousands of steps (the forward algorithm of a [[Hidden Markov Model]], the pruning algorithm on a tree) add and multiply **positive** numbers, which never amplifies relative errors; their failure mode is underflow, cured by [[Log-Space Arithmetic]] or scaling, not by reordering.

**Stability in linear algebra.** Gaussian elimination with partial pivoting is backward stable in practice despite a worst-case growth factor of $2^{m-1}$ ([[LU Decomposition]]);[^tb20] Householder QR is backward stable, whereas solving least squares through the normal equations is not, because forming $X^\top X$ squares the condition number ([[QR Decomposition]]).[^higham] Library routines ([[Numerical Linear Algebra]]) are chosen for these properties.

**Optimizers can remove stability.** In exact algebra, `c = ((s + y) - s) - y` is 0; a compiler that treats floating-point addition as associative may simplify it away and silently turn Kahan summation into naive summation.[^goldberg] Flags that permit such rewrites (often grouped as "fast math") trade stability for speed; numerical C, C++ and Numba kernels should not use them blindly ([[Just-In-Time Compilation]]).

**Testing for stability.** Run the computation in `float32` and in `float64`, or on inputs perturbed by a few units in the last place, and compare: an unstable step shows errors far larger than $\kappa u$. Compare against exact or high-precision references on small cases, as above ([[Numerical Testing]]).

## Mathematical representation

- **Forward error**: $E_f = \lVert \tilde f(x) - f(x) \rVert / \lVert f(x) \rVert$. **Backward error**: $E_b = \min\{\lVert \Delta x \rVert / \lVert x \rVert : \tilde f(x) = f(x + \Delta x)\}$.
- **Stability**: for all $x$, $\lVert \tilde f(x) - f(\tilde x) \rVert / \lVert f(\tilde x) \rVert = O(u)$ for some $\tilde x$ with $\lVert \tilde x - x \rVert / \lVert x \rVert = O(u)$; **backward stability**: $\tilde f(x) = f(\tilde x)$ with $\lVert \tilde x - x \rVert / \lVert x \rVert = O(u)$.[^tb14]
- **Accuracy of a backward stable algorithm**: $E_f = O(\kappa(x)\,u)$, with $\kappa$ the relative condition number.[^tb15]
- **Recursive summation**: $\hat s = \sum_i x_i (1 + \eta_i)$ with $|\eta_i| \le (n - 1)u + O(u^2)$: backward error at most $(n-1)u$; forward error $\le (n - 1)u \sum|x_i| / |\sum x_i|$.
- **Compensated summation**: $\hat s = \sum_i x_i(1 + \delta_i) + O(nu^2)\sum|x_i|$ with $|\delta_i| \le 2u$.[^goldberg]
- **Variance**: naive $s^2 = \frac{1}{n-1}\left(\sum x_i^2 - \frac{1}{n}\left(\sum x_i\right)^2\right)$; two-pass $s^2 = \frac{1}{n-1}\sum (x_i - \bar x)^2$; Welford, for $k = 1, \dots, n$: $\delta = x_k - m_{k-1}$, $m_k = m_{k-1} + \delta/k$, $M_k = M_{k-1} + \delta (x_k - m_k)$, $s^2 = M_n/(n-1)$. The naive formula's error is amplified by $\sum x_i^2 / \sum (x_i - \bar x)^2 \approx 1 + (\bar x / s)^2$.

## Computational representation

| Task | Unstable | Stable |
|---|---|---|
| Sum of many terms | left-to-right loop in low precision | `math.fsum` (correctly rounded), Kahan, pairwise, or a wider accumulator |
| Variance in memory | $\sum x^2 - n\bar x^2$ | two-pass, `np.var`, `statistics.variance` |
| Variance in a stream | running $\sum x$ and $\sum x^2$ | Welford update of $(n, m, M_2)$ |
| $\sqrt{x + 1} - \sqrt{x}$, $1 - \cos x$ | direct formula | algebraic rewrite ([[Rounding Error]]) |
| Linear system | explicit inverse, no pivoting | `np.linalg.solve` (pivoted LU), QR for least squares |
| Products of probabilities | direct product | sum of logarithms ([[Log-Space Arithmetic]]) |

## Worked example

> [!example] Why the naive variance of five coordinates is 4.0
> Data (invented): 150,000,001 to 150,000,005, exact sample variance 2.5.
> 1. **Squares**: $150{,}000{,}001^2 = 22{,}500{,}000{,}300{,}000{,}001 \approx 2.25 \times 10^{16}$ lies between $2^{54}$ and $2^{55}$, where doubles are spaced by 4: each square is rounded.
> 2. **Sum of squares**: exact value $112{,}500{,}004{,}500{,}000{,}055 \approx 1.125 \times 10^{17}$, between $2^{56}$ and $2^{57}$, spacing 16. The trailing 55 cannot be stored.
> 3. **Correction term**: $(\sum x)^2/n = 112{,}500{,}004{,}500{,}000{,}045$ exactly, also stored to the nearest multiple of 16.
> 4. **Subtraction**: the exact difference is 10, but both operands carry errors of several units; the subtraction (exact, as nearby doubles always subtract exactly) returns 16, a multiple of the spacing. $16/4 = 4.0$.
> 5. **Two passes**: the mean $150{,}000{,}003$ is exact, the deviations $-2, \dots, 2$ are exact, their squares sum to 10: $10/4 = 2.5$.
>
> The problem was harmless; the algorithm squared large numbers before cancelling them.

## Common misconceptions

> [!warning] "A large error means the algorithm is unstable"
> Not necessarily: the sum `1e16 + 1 - 1e16` has 100 % error with a backward stable algorithm, because the problem's condition number is $2 \times 10^{16}$. Check the backward error, or the conditioning, before blaming the code ([[Condition Number]]).

> [!warning] "float64 makes the textbook variance formula safe"
> The loss is $(\bar x / s)^2$, whatever the precision: with a mean-to-spread ratio of $10^7$ the double-precision result was 70 % wrong. Center first.

> [!warning] "Long computations are unstable"
> Error growth depends on the amplification per step, not on the number of steps. A sum of a million terms in double precision had a relative error of $10^{-15}$ ([[Rounding Error]]); the recurrence $E_n = 1 - nE_{n-1}$ was ruined in 18 steps.

> [!warning] "Kahan summation always works"
> Only if the compiler keeps the operations as written and the arithmetic rounds as IEEE specifies; algebraic "optimizations" turn it back into naive summation.[^goldberg] It also does not help when the sum itself is ill-conditioned (large terms of both signs cancelling).

## Exercises

> [!question] Exercise 1 (L2)
> The computed sum of $x = (2.0, 10^{-16}, 10^{-16})$, added left to right in double precision, is $2.0$. Give the forward error and a backward error, and say whether this computation is stable.

> [!success]- Solution
> Exact sum $2 + 2 \times 10^{-16}$; forward error $\approx 10^{-16}$ relative, below $u$: the result is the correctly rounded answer. Backward error: setting both small terms to 0 (a relative perturbation of 100 % on them) explains the result, but a smaller one exists: perturbing $x_1 = 2$ by $-2 \times 10^{-16}$ (relative $10^{-16} < u$) also gives exactly $2.0$. The backward error is $O(u)$ and the forward error is $O(u)$: stable, and here also accurate because the sum of positive terms has $\kappa = 1$.

> [!question] Exercise 2 (L2, Python)
> Compare $\sqrt{x + 1} - \sqrt{x}$ with $1/(\sqrt{x+1} + \sqrt{x})$ for $x = 10^4, 10^8, 10^{12}, 10^{16}$ against a 50-digit `Decimal` reference. Compute the condition number of $f(x) = \sqrt{x+1} - \sqrt{x}$ and conclude: unstable algorithm or ill-conditioned problem?

> [!success]- Solution
> ```python
> getcontext().prec = 50
> for x in (1e4, 1e8, 1e12, 1e16):
>     naive = math.sqrt(x + 1) - math.sqrt(x)
>     rewritten = 1 / (math.sqrt(x + 1) + math.sqrt(x))
>     exact = (Decimal(x) + 1).sqrt() - Decimal(x).sqrt()
>     rel = lambda v: float(abs(Decimal(v) - exact) / exact)
>     print(f"x={x:.0e}  naive={naive:.6e} (rel.err {rel(naive):.1e})  rewritten={rewritten:.6e} (rel.err {rel(rewritten):.1e})")
> ```
>
> ```text
> x=1e+04  naive=4.999875e-03 (rel.err 2.1e-13)  rewritten=4.999875e-03 (rel.err 1.7e-17)
> x=1e+08  naive=5.000000e-05 (rel.err 1.4e-08)  rewritten=5.000000e-05 (rel.err 9.0e-17)
> x=1e+12  naive=5.000038e-07 (rel.err 7.6e-06)  rewritten=5.000000e-07 (rel.err 1.3e-16)
> x=1e+16  naive=0.000000e+00 (rel.err 1.0e+00)  rewritten=5.000000e-09 (rel.err 4.6e-17)
> ```
>
> $f'(x) = \frac{1}{2\sqrt{x+1}} - \frac{1}{2\sqrt{x}} = -\frac{f(x)}{2\sqrt{x}\sqrt{x+1}}$, so $\kappa(x) = |x f'(x)/f(x)| = \frac{x}{2\sqrt{x(x+1)}} \approx \tfrac12$. The problem is perfectly conditioned; the naive formula is an unstable algorithm (it subtracts two rounded square roots), and the rewrite is stable.

> [!question] Exercise 3 (L2)
> Using the table of the variance code (10,000 values, standard deviation 1), check the rule "naive error $\approx (\bar x / s)^2 \times$ error of a long sum", taking the typical error of a sum of $n$ terms as $\sqrt n\,u$. Predict the error at $\bar x / s = 10^5$.

> [!success]- Solution
> $(\bar x/s)^2 = 10^{10}$, $\sqrt{n}\,u = 100 \times 1.1 \times 10^{-16} = 1.1 \times 10^{-14}$, product $1.1 \times 10^{-4}$. Observed: $2.9 \times 10^{-5}$, the same order of magnitude. At $10^3$ the rule gives $1.1 \times 10^{-8}$ (observed $9.1 \times 10^{-9}$), at $10^7$ about 1 (observed 0.7). The rule explains why every factor 10 in the mean-to-spread ratio costs two digits.

> [!question] Exercise 4 (L3)
> In the backward recurrence for $E_n$, started at $E_{30} = 0$ (true value about 0.03), bound the error of the computed $E_{20}$. How many extra steps above the target $n$ do you need for 8 correct digits?

> [!success]- Solution
> Each step $E_{n-1} = (1 - E_n)/n$ divides the error by $n$. From 30 down to 20 the initial error $\le 0.03$ is divided by $30 \times 29 \times \cdots \times 21 = 30!/20! \approx 1.1 \times 10^{14}$, giving about $3 \times 10^{-16}$, at the level of rounding. For 8 digits at $n = 20$, the product $21 \times 22 \times \cdots$ must exceed about $0.03/10^{-8} = 3 \times 10^6$: $21 \times 22 \times 23 \times 24 \times 25 \approx 6.4 \times 10^6$, so starting at $E_{25} = 0$ already suffices.

> [!question] Exercise 5 (L3, Python)
> Implement recursive pairwise summation (left-to-right loop below 8 elements) and apply it to the same `float32` array `ll`. Compare its error with the naive and Kahan results, and explain the difference in their bounds.

> [!success]- Solution
> ```python
> def pairwise_sum(xs):
>     if len(xs) <= 8:
>         s = xs.dtype.type(0)
>         for x in xs:
>             s += x
>         return s
>     mid = len(xs) // 2
>     return pairwise_sum(xs[:mid]) + pairwise_sum(xs[mid:])
>
> p = pairwise_sum(ll)
> print(type(p).__name__, f"{float(p):.4f}", f"rel.err {abs(float(p) - ref) / abs(ref):.1e}")
> ```
>
> ```text
> float32 -1549779.6250 rel.err 2.2e-08
> ```
>
> The result equals the Kahan sum, which is the `float32` value nearest the exact sum (its error, $2.2 \times 10^{-8}$, is below $u_{32} \approx 6 \times 10^{-8}$). Pairwise summation's bound grows like $u\log_2 n \approx 20u$, Kahan's is about $2u$, naive summation's $(n - 1)u$; the naive loop's actual error, $3.8 \times 10^{-5}$, shows that its bound is not just theoretical when all terms have the same sign.[^higham]

## Mastery checklist

- [ ] 1 Recognized: I can define forward error, backward error and a backward stable algorithm.
- [ ] 2 Understood: I can explain why forward error $\lesssim \kappa \times$ backward error, and separate an ill-conditioned problem from an unstable algorithm.
- [ ] 3 Practiced: I can implement two-pass and Welford variance, Kahan and pairwise summation, and measure their errors against exact references.
- [ ] 4 Applied: the statistics and likelihood sums of [[07-evolution-simulator]] and [[08-phylogenetic-engine]] use stable formulas, with tests on shifted data and `float32` runs.
- [ ] 5 Explained: I can teach why recurrences can amplify errors, why positive DP recurrences do not, how optimizers can break compensated summation, and which linear-algebra routines are backward stable.

## References

[^tb14]: [[Numerical Linear Algebra (Trefethen)]], lecture 14 "Stability": stable and backward stable algorithms ("nearly the right answer to nearly the right question").
[^tb15]: [[Numerical Linear Algebra (Trefethen)]], lecture 15 "More on Stability": the accuracy of a backward stable algorithm, relative error $O(\kappa(x)\,\varepsilon_{\text{machine}})$.
[^tb20]: [[Numerical Linear Algebra (Trefethen)]], lectures 20-22 ("Gaussian Elimination", "Pivoting", "Stability of Gaussian Elimination"): growth factor up to $2^{m-1}$ with partial pivoting, stable in practice.
[^higham]: [[Accuracy and Stability of Numerical Algorithms (Higham)]], 2nd ed. (2002): forward and backward error, the one-pass and two-pass sample variance and updating formulas, error bounds for recursive, pairwise and compensated summation, stability of QR and of the normal equations.
[^goldberg]: [[Goldberg 1991 - What Every Computer Scientist Should Know About Floating-Point Arithmetic]], *ACM Computing Surveys* 23(1):5-48: the Kahan summation formula and its error bound, and how an optimizer assuming algebraic identities would reduce it to naive summation.
[^math]: [[Python Documentation]], 3.13, Library Reference, `math`: `fsum` (accurate floating-point sum tracking partial sums).
