---
aliases:
  - Round-off Error
  - Roundoff Error
  - Catastrophic Cancellation
  - Cancellation
  - Relative Error
  - Error Propagation
  - Erreur d'arrondi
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
  - "[[Taylor Series]]"
  - "[[Derivative]]"
  - "[[Logarithm]]"
related:
  - "[[Numerical Stability]]"
  - "[[Condition Number]]"
  - "[[Log-Space Arithmetic]]"
  - "[[Finite Difference]]"
  - "[[Numerical Testing]]"
  - "[[P-Value]]"
  - "[[Phred Quality Score]]"
  - "[[Variance]]"
projects:
  - "[[08-phylogenetic-engine]]"
sources:
  - "[[Goldberg 1991 - What Every Computer Scientist Should Know About Floating-Point Arithmetic]]"
  - "[[Accuracy and Stability of Numerical Algorithms (Higham)]]"
  - "[[Python Documentation]]"
---

# Rounding Error

> [!abstract]
> Every floating-point operation rounds its result, with a relative error of at most $u \approx 1.1 \times 10^{-16}$; those errors are harmless until a subtraction of nearly equal numbers (cancellation) turns them into a large relative error, which is avoided by rewriting the formula (`log1p`, `expm1`, `erfc`, the stable quadratic formula).

## Definition

The **rounding error** of a computed value $\hat x$ is its difference from the exact value $x$ of the same expression in real arithmetic. It is measured as an **absolute error** $|\hat x - x|$ or a **relative error** $|\hat x - x| / |x|$; the relative error is the one that floating-point arithmetic controls, and its size gives the number of correct significant digits (a relative error near $10^{-d}$ means about $d$ correct digits).[^goldberg][^higham] **Cancellation** occurs when two nearly equal numbers are subtracted: it is **benign** when the operands are exact, and **catastrophic** when they already carry rounding errors, which the subtraction then exposes as a large relative error.[^goldberg]

## Why it matters

- **Tiny p-values become 0.** `1 - cdf(z)` cancels: for a z-score of 9 it returns exactly 0, while the true upper tail is $1.1 \times 10^{-19}$ (Core). Ranking strongly associated variants or differentially expressed genes by such values is meaningless.
- **Probabilities near 1.** The probability that a read has at least one error, or that a gene acquires at least one mutation, is $1 - \prod_i (1 - p_i)$: a difference of numbers close to 1 (Worked example).
- **Differences of large log-likelihoods.** A likelihood-ratio statistic $2(\ell_1 - \ell_0)$ subtracts two log-likelihoods of, say, $-10^6$; their absolute errors, not their relative ones, decide whether the difference is trustworthy ([[Likelihood Function]], [[08-phylogenetic-engine]]).
- **Statistics on data with a large mean.** The one-pass variance formula subtracts two huge nearly equal sums ([[Numerical Stability]]); a numerical derivative subtracts two nearly equal function values ([[Finite Difference]]).

## Core (L2)

### How errors propagate

The rounding model of [[Floating-Point Arithmetic]] says each basic operation returns $(a \circ b)(1 + \delta)$ with $|\delta| \le u = 2^{-53}$. What matters is what happens to errors *already present* in the operands. Write $\hat a = a(1 + \varepsilon_a)$, $\hat b = b(1 + \varepsilon_b)$ and keep first-order terms ([[Taylor Series]]):

| Operation | Error of the result | Consequence |
|---|---|---|
| $a \times b$, $a / b$ | relative errors add: $\varepsilon \approx \varepsilon_a \pm \varepsilon_b$ | products of thousands of factors stay accurate (relative error $\lesssim n u$) |
| $a + b$, same signs | relative error $\le \max(\lvert\varepsilon_a\rvert, \lvert\varepsilon_b\rvert)$ | sums of positive terms are safe |
| $a - b$, same signs | absolute errors add: relative error $\le \max\lvert\varepsilon\rvert \cdot \dfrac{\lvert a \rvert + \lvert b \rvert}{\lvert a - b \rvert}$ | the factor explodes when $a \approx b$ |
| $f(a)$ | relative error $\approx \left\lvert \dfrac{a f'(a)}{f(a)} \right\rvert \lvert\varepsilon_a\rvert$ | the factor is the condition number of $f$ ([[Condition Number]]) |

### Catastrophic cancellation

Subtracting $1$ from $1.000001$ (Python 3.13; exact references with `fractions` and `decimal`):

```python
import math
from decimal import Decimal, getcontext
from fractions import Fraction

u = 2.0**-53
x, y = 1.000001, 1.0
d = x - y
exact = Fraction(1000001, 1000000) - 1          # the difference of the decimal inputs
rel = abs(Fraction(d) - exact) / exact
print(d, float(rel), float(rel) / u)
print("subtraction itself exact:", Fraction(x) - Fraction(y) == Fraction(d))
print((0.1 + 0.2) - 0.3, Fraction(0.1 + 0.2) - Fraction(0.3) == Fraction((0.1 + 0.2) - 0.3))
```

```text
9.999999999177334e-07 8.22666379463044e-11 740992.0
subtraction itself exact: True
5.551115123125783e-17 True
```

The result has 10 correct digits instead of 16: the relative error is 740,992 times $u$, within the amplification factor $|x|/|x - y| \approx 10^6$. Yet the subtraction itself was **exact**: when $y/2 \le x \le 2y$, $x - y$ is a representable number and IEEE arithmetic returns it exactly.[^goldberg] The whole error is the rounding of `1.000001` on input, harmless at relative size $8 \times 10^{-17}$, made visible because the leading digits cancelled. Likewise `(0.1 + 0.2) - 0.3` is computed exactly; it shows the earlier rounding error of `0.1 + 0.2`. Cancellation does not create error, it **reveals** it.

![[cancellation-one-minus-cosine-error.svg]]

The figure shows the classic case $f(x) = (1 - \cos x)/x^2$, which tends to $1/2$. For small $x$, $\cos x$ is close to 1 and carries an absolute rounding error of order $u$, while $1 - \cos x \approx x^2/2$: the relative error grows like $u/x^2$, and below $x \approx 10^{-8}$ the computed $\cos x$ is exactly 1 and every digit is lost. The identity $1 - \cos x = 2\sin^2(x/2)$ removes the subtraction:

```python
getcontext().prec = 60
def exact_f(x: float) -> Decimal:
    """(1 - cos x)/x^2 for the double x, by its Taylor series in 60-digit decimal."""
    X2 = Decimal(x) ** 2
    term, total, k = Decimal(1) / 2, Decimal(0), 1
    while abs(term) > Decimal(10) ** -55:
        total += term
        term = -term * X2 / ((2 * k + 1) * (2 * k + 2))
        k += 1
    return total
def naive(x): return (1 - math.cos(x)) / x**2
def stable(x): return 2 * math.sin(x / 2) ** 2 / x**2
print(f"{'x':>6} {'naive':>22} {'stable':>20} {'rel err naive':>14} {'rel err stable':>14}")
for e in (1, 3, 5, 7, 8, 9):
    x = 10.0**-e
    ex = exact_f(x)
    rn = abs(Decimal(naive(x)) - ex) / ex
    rs = abs(Decimal(stable(x)) - ex) / ex
    print(f"{x:>6.0e} {naive(x):>22.17g} {stable(x):>20.17g} {float(rn):>14.1e} {float(rs):>14.1e}")
```

```text
     x                  naive               stable  rel err naive rel err stable
 1e-01    0.49958347219741783  0.49958347219742333        1.1e-14        1.2e-16
 1e-03    0.49999995832550326  0.49999995833333472        1.6e-11        1.4e-17
 1e-05    0.50000004137018539  0.49999999999583328        8.3e-08        1.1e-16
 1e-07     0.4996003610813205  0.49999999999999961        8.0e-04        5.6e-17
 1e-08                      0                  0.5        1.0e+00        8.3e-18
 1e-09                      0                  0.5        1.0e+00        8.3e-20
```

### Rewrite, do not add precision

The cure is algebra that removes the subtraction of rounded quantities, or a library function that does it for you.

**The quadratic formula.** For $x^2 - 10^8 x + 1 = 0$ the roots are about $10^8$ and $10^{-8}$. In $(-b - \sqrt{b^2 - 4ac})/2a$ the two terms nearly cancel; computing the large root first and the small one from the product of the roots, $x_1 x_2 = c/a$, avoids it.[^goldberg]

```python
a, b, c = 1.0, -1e8, 1.0
disc = math.sqrt(b * b - 4 * a * c)
x_big = (-b + disc) / (2 * a)
x_small_naive = (-b - disc) / (2 * a)
x_small_stable = c / (a * x_big)
print(x_big, x_small_naive, x_small_stable)
for r in (x_small_naive, x_small_stable):
    print("residual", a * r * r + b * r + c)
```

```text
100000000.0 7.450580596923828e-09 1e-08
residual 0.2549419403076172
residual 1.1102230246251565e-16
```

The naive small root is 25 % wrong.

**Functions built for the job.** `math.log1p(x)` computes $\ln(1 + x)$ accurately for $x$ near zero, `math.expm1(x)` computes $e^x - 1$ to full precision where `exp(x) - 1` would cancel, and `math.erfc(x)` computes $1 - \operatorname{erf}(x)$ for large $x$ where the subtraction from one would lose significance.[^math] NumPy has `np.log1p` and `np.expm1`, and SciPy distributions have `sf` (survival function) and `logsf` beside `cdf`. The normal upper tail $P(Z > z) = \tfrac12 \operatorname{erfc}(z/\sqrt2)$:

```python
from statistics import NormalDist
Z = NormalDist()
for z in (3.0, 6.0, 9.0, 20.0, 38.0, 40.0):
    print(f"z={z:4.0f}  1-cdf={1 - Z.cdf(z):.6e}  erfc={0.5 * math.erfc(z / math.sqrt(2)):.6e}")
from scipy.stats import norm
print(norm.sf(40.0), norm.logsf(40.0), norm.logsf(40.0) / math.log(10))
```

```text
z=   3  1-cdf=1.349898e-03  erfc=1.349898e-03
z=   6  1-cdf=9.865877e-10  erfc=9.865876e-10
z=   9  1-cdf=0.000000e+00  erfc=1.128588e-19
z=  20  1-cdf=0.000000e+00  erfc=2.753624e-89
z=  38  1-cdf=0.000000e+00  erfc=2.885428e-316
z=  40  1-cdf=0.000000e+00  erfc=0.000000e+00
0.0 -804.6084420137539 -349.43700645934587
```

At $z = 6$ the naive value already has a wrong seventh digit; at $z = 9$ nothing is left. Beyond $z \approx 38$ even the exact tail underflows ([[Floating-Point Arithmetic]]), and only its logarithm survives: $p \approx 10^{-349.4}$ ([[Log-Space Arithmetic]]).

## Advanced (L3)

**Accumulation is usually far below the worst case.** In recursive summation $s_k = s_{k-1} + x_k$, each addition contributes at most $u|s_k|$; the first-order bound on the relative error of a sum of positive terms is $(n - 1)u$.[^higham] Measured against `math.fsum` (correctly rounded) on invented uniform values:

```python
import random
rng = random.Random(7)
for n in (10**3, 10**4, 10**5, 10**6):
    xs = [rng.random() for _ in range(n)]
    s = 0.0
    for v in xs:
        s += v
    ref = math.fsum(xs)
    print(f"n={n:>8} rel.err={abs(s - ref) / ref:.1e}  (n-1)u={(n - 1) * u:.1e}  sqrt(n)u={math.sqrt(n) * u:.1e}")
```

```text
n=    1000 rel.err=7.1e-16  (n-1)u=1.1e-13  sqrt(n)u=3.5e-15
n=   10000 rel.err=3.1e-15  (n-1)u=1.1e-12  sqrt(n)u=1.1e-14
n=  100000 rel.err=1.8e-15  (n-1)u=1.1e-11  sqrt(n)u=3.5e-14
n= 1000000 rel.err=3.0e-15  (n-1)u=1.1e-10  sqrt(n)u=1.1e-13
```

Individual errors have both signs and partly cancel, so typical errors grow much more slowly than the bound; but rounding errors are not random, and a systematic drift (the `float32` running total in [[Floating-Point Arithmetic]]) does reach the linear growth.[^higham] Algorithms that keep the error bounded whatever $n$ (compensated and pairwise summation) are the subject of [[Numerical Stability]].

**Error propagation is conditioning.** The last row of the propagation table defines the relative condition number $\kappa_f(a) = |a f'(a)/f(a)|$. Subtraction $f(a) = a - b$ has $\kappa = |a|/|a - b|$: cancellation is an ill-conditioned operation, and no rewriting can rescue an answer whose *inputs* are already uncertain at that level. The rewrites above work because the cancelling inputs (`cos x`, $\sqrt{b^2 - 4ac}$) were intermediate results, not data. The distinction between a sensitive problem and a bad algorithm is formalized in [[Condition Number]] and [[Numerical Stability]].

**Measuring the error of your own code.** Three practical references: exact rational arithmetic (`fractions.Fraction`) for small inputs; high-precision decimal (`decimal` with 50+ digits) for elementary functions, as above; and running the same pipeline in `float32` and `float64`, whose difference estimates the error of the `float32` run. Tests then compare results with tolerances derived from these estimates ([[Numerical Testing]]).

**Rounding versus truncation.** Numerical methods also make *truncation* (discretization) errors: a finite difference with step $h$ has a truncation error that shrinks with $h$ and a cancellation error that grows like $u/h$; the best $h$ balances them ([[Finite Difference]]).

## Mathematical representation

- **Errors**: absolute $E_{\text{abs}} = |\hat x - x|$, relative $E_{\text{rel}} = |\hat x - x|/|x|$ for $x \neq 0$; about $-\log_{10} E_{\text{rel}}$ correct significant digits.
- **Rounding model**: $\mathrm{fl}(a \circ b) = (a \circ b)(1 + \delta)$, $|\delta| \le u = 2^{-53}$, for $\circ \in \{+, -, \times, /\}$ ([[Floating-Point Arithmetic]]).
- **First-order propagation**: for $\hat a = a(1 + \varepsilon_a)$, $\hat b = b(1 + \varepsilon_b)$,
  $$\frac{(\hat a - \hat b) - (a - b)}{a - b} = \frac{a\varepsilon_a - b\varepsilon_b}{a - b}, \qquad \left|\frac{a\varepsilon_a - b\varepsilon_b}{a - b}\right| \le \frac{|a| + |b|}{|a - b|}\max(|\varepsilon_a|, |\varepsilon_b|).$$
  For products, $\hat a \hat b = ab(1 + \varepsilon_a + \varepsilon_b + \varepsilon_a\varepsilon_b)$.
- **Functions**: $f(\hat a) = f(a) + f'(a)\,a\,\varepsilon_a + O(\varepsilon_a^2)$, hence $E_{\text{rel}}(f) \approx |a f'(a)/f(a)|\,|\varepsilon_a|$.
- **Exact subtraction**: for doubles with $y/2 \le x \le 2y$, $\mathrm{fl}(x - y) = x - y$.[^goldberg]
- **Stable identities used above**: $1 - \cos x = 2\sin^2(x/2)$; $x_{\text{small}} = c/(a\,x_{\text{big}})$ with $x_{\text{big}} = \big(-b - \operatorname{sign}(b)\sqrt{b^2 - 4ac}\big)/2a$; $1 - (1 - p)^n = -\operatorname{expm1}\big(n \operatorname{log1p}(-p)\big)$; $P(Z > z) = \tfrac12\operatorname{erfc}(z/\sqrt 2)$.

## Computational representation

| Expression that cancels | Safe replacement (Python, NumPy, SciPy) |
|---|---|
| `log(1 + x)`, small `x` | `math.log1p(x)`, `np.log1p` |
| `exp(x) - 1`, small `x` | `math.expm1(x)`, `np.expm1` |
| `1 - (1 - p)**n` | `-math.expm1(n * math.log1p(-p))` |
| `1 - erf(x)`, `1 - cdf(z)` | `math.erfc`, `dist.sf(z)`, `dist.logsf(z)` |
| `sqrt(x**2 + y**2)` (overflow, not cancellation) | `math.hypot(x, y)` |
| `sum(xs)` of many terms | `math.fsum(xs)`[^math] |
| one-pass variance | two-pass or updating formulas ([[Numerical Stability]]) |

## Worked example

> [!example] Probability of at least one event in $n = 1000$ independent trials
> Per-trial probability $p$: a per-base sequencing error rate, or a per-site mutation rate over a 1 kb gene (values illustrative). The exact answer is $1 - (1 - p)^{1000}$, computed here exactly with fractions as a reference.
>
> ```python
> n = 1000
> for p in (1e-4, 1e-8, 1e-12, 1e-17):
>     naive_p = 1 - (1 - p) ** n
>     good_p = -math.expm1(n * math.log1p(-p))
>     exact_p = 1 - (1 - Fraction(p)) ** n
>     print(f"p={p:.0e} naive={naive_p:.15e} expm1/log1p={good_p:.15e} "
>           f"rel.err naive={float(abs(Fraction(naive_p) - exact_p) / exact_p):.1e} "
>           f"stable={float(abs(Fraction(good_p) - exact_p) / exact_p):.1e}")
> ```
>
> ```text
> p=1e-04 naive=9.516710644144377e-02 expm1/log1p=9.516710644145375e-02 rel.err naive=1.0e-13 stable=6.0e-18
> p=1e-08 naive=9.999950100425536e-06 expm1/log1p=9.999950050166167e-06 rel.err naive=5.0e-09 stable=5.7e-17
> p=1e-12 naive=9.999778782798785e-10 expm1/log1p=9.999999995005000e-10 rel.err naive=2.2e-05 stable=3.8e-17
> p=1e-17 naive=0.000000000000000e+00 expm1/log1p=9.999999999999950e-15 rel.err naive=1.0e+00 stable=1.3e-16
> ```
>
> 1. **Where the error enters**: `1 - p` is rounded to a double near 1, with absolute error up to $u$; for $p = 10^{-12}$ that is a relative error of about $10^{-4}$ *in the information about $p$*.
> 2. **Propagation**: raising to the power 1000 keeps the relative error of $(1 - p)^n$ tiny, but the final `1 - ...` cancels: the result, about $10^{-9}$, inherits an absolute error near $10^{-14}$, hence 5 correct digits.
> 3. **At $p = 10^{-17}$**, `1 - p == 1.0` and the answer is 0: every digit is gone.
> 4. **The rewrite** keeps $p$ itself: $\ln(1 - p) = \operatorname{log1p}(-p)$ is accurate, multiplication by $n$ is accurate, and $1 - e^{y} = -\operatorname{expm1}(y)$ is accurate. Errors stay near $u$ for every $p$.

## Common misconceptions

> [!warning] "Cancellation creates the error"
> The subtraction of nearby doubles is exact. It reveals errors made earlier (on input, in `cos`, in `1 - p`), which were negligible relative to the large operands and are not negligible relative to the small difference.[^goldberg]

> [!warning] "Double precision gives 16 correct digits"
> It gives 16 digits per operation. After cancellation by a factor $10^k$ about $16 - k$ remain: the naive small root of the quadratic had none, and `1 - cdf(9)` had none.

> [!warning] "More precision is the fix"
> Moving to quadruple precision only shifts where the cliff is ($x \approx 10^{-17}$ instead of $10^{-8}$ for the cosine example) and costs speed. Rewriting removes the cliff. Exceptions exist (accumulating sums in higher precision helps), but rewrite first.

> [!warning] "Errors grow like $n u$, so long computations are hopeless"
> That is a worst-case bound. Products of thousands of probabilities and sums of millions of positive terms are accurate to about $10^{-13}$ or better; danger comes from specific operations (cancellation, underflow), not from length alone.

## Exercises

> [!question] Exercise 1 (L2)
> A fluorescence reading is $2.50 \pm 0.01$ and the blank is $2.45 \pm 0.01$ (invented values, absolute uncertainties). Give the blank-corrected signal with its absolute and relative uncertainty (worst case). What does this have to do with rounding error?

> [!success]- Solution
> $2.50 - 2.45 = 0.05$, absolute uncertainty $0.01 + 0.01 = 0.02$, relative uncertainty $0.02/0.05 = 40\,\%$, from inputs known to 0.4 %. The amplification factor is $(|a| + |b|)/|a - b| = 4.95/0.05 = 99$. It is the same arithmetic: whether the input errors come from an instrument or from rounding, subtracting nearly equal values multiplies their relative error by this factor.

> [!question] Exercise 2 (L2, Python)
> Compare `math.log(1 + x)`, `math.log1p(x)` and `(1 + x) - 1` for `x = 1e-10`. Explain each value and estimate the relative error of the first.

> [!success]- Solution
> ```python
> x = 1e-10
> print(math.log(1 + x), math.log1p(x), (1 + x) - 1)
> ```
>
> ```text
> 1.000000082690371e-10 9.999999999500001e-11 1.000000082740371e-10
> ```
>
> `1 + x` is rounded to a double near 1, losing $x$'s digits beyond the spacing $2.2 \times 10^{-16}$: `(1 + x) - 1` shows what survived, $x$ with a relative error of $8 \times 10^{-8}$ (about $u/x$). `log(1 + x)` correctly takes the logarithm of that wrong number, so it carries the same relative error. `log1p` never forms $1 + x$ and returns $x - x^2/2$ to full precision.

> [!question] Exercise 3 (L2)
> Show that $x_1 = \big(-b - \operatorname{sign}(b)\sqrt{b^2 - 4ac}\big)/2a$ never cancels, and that $x_2 = c/(a x_1)$ is the other root. When does $b^2 - 4ac$ itself cancel, and can a rewrite fix that?

> [!success]- Solution
> $-b$ and $-\operatorname{sign}(b)\sqrt{\cdot}$ have the same sign, so their sum adds magnitudes: no cancellation. Vieta: $x_1 x_2 = c/a$, so $x_2 = c/(a x_1)$ involves only a division. The discriminant $b^2 - 4ac$ cancels when $b^2 \approx 4ac$, i.e. near a double root. That cancellation is intrinsic: a double root is ill-conditioned (a perturbation $\delta$ of the coefficients moves the roots by about $\sqrt\delta$), so no algebraic rewrite of the same data helps; only computing $b^2 - 4ac$ in higher precision does.[^goldberg]

> [!question] Exercise 4 (L3)
> Derive the relative condition number of $f(x) = x - 1$ and evaluate it at $x = 1.000001$. Compare with the observed error $7.4 \times 10^5\,u$ of the first code block.

> [!success]- Solution
> $f'(x) = 1$, so $\kappa(x) = |x \cdot 1/(x - 1)| = |x|/|x - 1|$. At $x = 1.000001$, $\kappa \approx 1.000001 \times 10^6$. The stored input has relative error at most $u$, so the bound is about $10^6 u$; the observed $7.4 \times 10^5 u$ is within it (the input's actual rounding error was $0.74u$). About $\log_{10}\kappa = 6$ digits are lost, leaving 10.

> [!question] Exercise 5 (L3, Python)
> A Manhattan plot shows $-\log_{10} p$ for one-sided normal tests. Compute it for $z \in \{5, 9, 20, 40\}$ with `1 - NormalDist().cdf(z)`, with `erfc`, and with `scipy.stats.norm.logsf`, and explain each failure.

> [!success]- Solution
> ```python
> from scipy.stats import norm
> for z in (5.0, 9.0, 20.0, 40.0):
>     naive = 1 - NormalDist().cdf(z)
>     via_erfc = 0.5 * math.erfc(z / math.sqrt(2))
>     print(f"z={z:4.0f}  naive -log10 p = {(-math.log10(naive) if naive > 0 else math.inf):8.3f}  "
>           f"erfc: {(-math.log10(via_erfc) if via_erfc > 0 else math.inf):8.3f}  logsf: {-norm.logsf(z) / math.log(10):8.3f}")
> ```
>
> ```text
> z=   5  naive -log10 p =    6.543  erfc:    6.543  logsf:    6.543
> z=   9  naive -log10 p =      inf  erfc:   18.947  logsf:   18.947
> z=  20  naive -log10 p =      inf  erfc:   88.560  logsf:   88.560
> z=  40  naive -log10 p =      inf  erfc:      inf  logsf:  349.437
> ```
>
> The naive version fails by **cancellation** from $z \approx 9$ ($p$ below $u$ relative to 1); `erfc` fails by **underflow** at $z = 40$ ($p \approx 10^{-349}$ is below the smallest double). `logsf` computes the logarithm directly and never forms $p$. Store and plot such results as $\log p$ ([[Log-Space Arithmetic]], [[P-Value]]).

## Mastery checklist

- [ ] 1 Recognized: I can define absolute and relative error and say what catastrophic cancellation is.
- [ ] 2 Understood: I can propagate relative errors through products, sums, differences and functions, and explain why cancellation reveals rather than creates error.
- [ ] 3 Practiced: I can rewrite cancelling formulas (quadratic roots, $1 - \cos x$, $1 - (1-p)^n$, tail probabilities) and measure the improvement against an exact reference.
- [ ] 4 Applied: my code for tail p-values, error probabilities and likelihood ratios ([[08-phylogenetic-engine]]) uses `log1p`, `expm1`, `sf`/`logsf` where needed, with tests against exact references.
- [ ] 5 Explained: I can teach the link between error propagation and conditioning, why worst-case bounds are pessimistic, and when a rewrite cannot help.

## References

[^goldberg]: [[Goldberg 1991 - What Every Computer Scientist Should Know About Floating-Point Arithmetic]], *ACM Computing Surveys* 23(1):5-48: relative error and ulps, catastrophic and benign cancellation, the quadratic formula rewritten to avoid cancellation, exact subtraction of nearby floating-point numbers ($y/2 \le x \le 2y$).
[^higham]: [[Accuracy and Stability of Numerical Algorithms (Higham)]], 2nd ed. (2002): relative error and significant digits, cancellation, error bounds for summation, and why rounding errors are not random.
[^math]: [[Python Documentation]], 3.13, Library Reference, `math`: `log1p` (accurate for x near zero), `expm1` (full precision for small x where `exp(x) - 1` loses precision), `erfc` (for large x where `1 - erf(x)` loses significance), `fsum`, `hypot`.
