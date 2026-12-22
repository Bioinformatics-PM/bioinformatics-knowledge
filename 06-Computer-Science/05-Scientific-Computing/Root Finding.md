---
aliases:
  - Root-Finding Algorithm
  - Zero Finding
  - Nonlinear Equation Solving
  - Bisection Method
  - Secant Method
  - Brent's Method
  - Recherche de racines
tags:
  - type/concept
  - domain/computer-science
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Continuity]]"
  - "[[Derivative]]"
  - "[[Taylor Series]]"
  - "[[Floating-Point Arithmetic]]"
  - "[[Rounding Error]]"
related:
  - "[[Newton's Method]]"
  - "[[Jacobian Matrix]]"
  - "[[Condition Number]]"
  - "[[Finite Difference]]"
  - "[[Substitution Matrix]]"
  - "[[E-Value]]"
  - "[[Cumulative Distribution Function]]"
  - "[[Maximum Likelihood Estimation]]"
  - "[[Bistability]]"
  - "[[Fixed Point]]"
  - "[[Eigenvalues and Eigenvectors]]"
  - "[[Stiff Differential Equation]]"
projects: []
sources:
  - "[[Algorithms for Minimization without Derivatives (Brent)]]"
  - "[[Calculus (OpenStax)]]"
  - "[[Virtanen 2020 - SciPy 1.0 - Fundamental Algorithms for Scientific Computing in Python]]"
  - "[[Altschul 1991 - Amino Acid Substitution Matrices from an Information Theoretic Perspective]]"
---

# Root Finding

> [!abstract]
> Root finding solves $f(x) = 0$ by iteration: bracketing methods (bisection, Brent) are guaranteed to converge once the sign changes, open methods (Newton, secant) converge much faster near the root but can wander off, and the practical default combines both.

## Definition

A **root** (zero) of $f$ is a value $x^*$ with $f(x^*) = 0$. A **root-finding method** builds a sequence $x_0, x_1, \dots$ that converges to $x^*$ using only evaluations of $f$ (and sometimes $f'$). **Bracketing** methods keep an interval $[a, b]$ on which $f$ changes sign, which contains a root when $f$ is continuous ([[Continuity]]); **open** methods extrapolate from the latest points and need no bracket. Brent's method is a bracketing method with guaranteed convergence that uses interpolation to go fast.[^brent]

## Why it matters

- **Statistics of sequence search.** A substitution scoring scheme implies a unique scale $\lambda > 0$ solving $\sum_{a,b} p_a p_b e^{\lambda s(a,b)} = 1$; $\lambda$ converts raw scores into log-odds and enters the statistics of local alignment scores.[^altschul91] Except in toy cases it has no closed form: it is computed by root finding (Worked example; [[Substitution Matrix]], [[E-Value]]).
- **Quantiles and critical values.** A quantile is the root of $F(x) - p$ for a [[Cumulative Distribution Function]] $F$; for mixtures and non-standard null distributions there is no inverse formula (Exercise 3).
- **Likelihood equations and steady states.** A maximum-likelihood estimate solves the score equation $\ell'(\theta) = 0$ ([[Maximum Likelihood Estimation]], [[Newton's Method]]); a steady state of a gene-regulation model solves $\dot x = 0$, often with several solutions ([[Bistability]], Exercise 4).
- **Inside other solvers.** Every step of an implicit ODE method solves a nonlinear equation for the next state ([[Stiff Differential Equation]]).

## Core (L2)

![[root-finding-convergence-lambda.svg]]

### Two families

| | Bracketing: bisection, Brent | Open: Newton, secant |
|---|---|---|
| Needs | $f(a)$ and $f(b)$ of opposite signs | a starting point (Newton also $f'$) |
| Guarantee | converges to a root (or to a sign change) | none: can converge to another root, cycle or diverge |
| Speed | bisection: one binary digit per evaluation | Newton: digits double per step; secant: order 1.618 |

**Bisection** halves the bracket at each step; reaching a width $\tau$ from $b - a$ needs $\lceil \log_2((b - a)/\tau) \rceil$ evaluations, whatever $f$ looks like ([[Continuity]] derives it). **Newton-Raphson** follows the tangent, $x_{k+1} = x_k - f(x_k)/f'(x_k)$; near a simple root the error is squared at each step ([[Newton's Method]] proves it).[^os1] The **secant method** replaces $f'(x_k)$ by the slope through the last two points, $x_{k+1} = x_k - f(x_k)\frac{x_k - x_{k-1}}{f(x_k) - f(x_{k-1})}$: no derivative, one new evaluation per step, order $\varphi = (1 + \sqrt5)/2 \approx 1.618$ (derived below).

**Brent's method** keeps a bracket, proposes the faster interpolation step (secant or inverse quadratic interpolation through the last three points), and falls back on bisection whenever the proposal leaves the bracket or shrinks it too slowly. It converges whenever bisection would, and usually as fast as the secant method.[^brent] SciPy's `brentq` implements it (its docstring is printed below) and is the default choice whenever a bracket is known.

On the figure's problem (accuracy $10^{-12}$), bisection needs 42 evaluations, the secant method 11, Newton 12 (6 steps of $f$ and $f'$) and Brent 10, with a guarantee the open methods lack.

### Convergence order

Let $e_k = x_k - x^*$. A method has **order** $p$ when $|e_{k+1}| \approx C|e_k|^p$ for large $k$: $p = 1$ (linear, with $C < 1$) adds a fixed number of digits per step, $p = 2$ doubles them. Fair comparisons count function evaluations, not steps: Newton gains a factor of 2 in digits per two evaluations, $\sqrt2 \approx 1.41$ per evaluation, while the secant method gains $1.618$, so the secant method is often faster in time despite its lower order.

### Stopping and attainable accuracy

Stop on a small bracket or step (`xtol`, `rtol`), and cap the iterations (`maxiter`). A small $|f(x)|$ alone is not enough: it depends on the scale of $f$. Accuracy is limited by the evaluation of $f$ itself: if $f$ is computed with absolute error $\delta$ (rounding, simulation noise), the root is only determined within about $\delta / |f'(x^*)|$, and at a root of multiplicity $m$ within about $\delta^{1/m}$ (derived below). A triple root of a polynomial in double precision is thus known to about $\varepsilon^{1/3} \approx 6 \times 10^{-6}$, not $10^{-16}$ (output below).

### Failure modes

| Symptom | Cause | Remedy |
|---|---|---|
| `f(a) and f(b) must have different signs` | no sign change: even multiplicity, or an even number of roots in $[a, b]$ | scan a grid for sign changes ([[Continuity]]), plot $f$ |
| converges to the "wrong" root | open method started in another root's basin, e.g. the trivial root $\lambda = 0$ | bracket the wanted root and use `brentq` |
| iterates cycle or explode | Newton step through a flat region ($f' \approx 0$) or a cycle | damp the step, or switch to a bracket |
| bracketed "root" with huge $|f|$ | a pole: $f$ changes sign without crossing zero | check $|f(x^*)|$ and the plot |
| erratic last digits | $f$ noisy (Monte Carlo, ODE solver tolerance) | loosen `xtol` to the noise level |

In SciPy: `brentq(f, a, b)` with a bracket; `newton(f, x0, fprime=df)` for Newton (secant if `fprime` is omitted); `root_scalar` to choose by name; `root` for systems, whose default method comes from MINPACK (Exercise 4), a library SciPy has wrapped since its predecessor Multipack.[^scipy]

## Advanced (L3)

- **Systems of equations.** For $\mathbf{f}: \mathbb{R}^n \to \mathbb{R}^n$ there is no bracket. Newton's method uses the [[Jacobian Matrix]], $J(\mathbf{x}_k)\,\Delta = -\mathbf{f}(\mathbf{x}_k)$, solved by LU at each step ([[Numerical Linear Algebra]]); SciPy's `root` defaults to a MINPACK method (Exercise 4). Different starting points can reach different solutions: to find all steady states of a regulatory model, start from many points or follow solutions as a parameter changes, reusing each solution as the start of the next solve.
- **Polynomials.** All roots of a polynomial, real and complex, are the eigenvalues of its companion matrix; `np.roots` computes them this way (docstring printed in the Worked example; [[Eigenvalues and Eigenvectors]]). This is the robust route for low degrees, but the roots of a polynomial can be very sensitive to its coefficients, as the triple root above shows ([[Condition Number]]).
- **Root finding versus minimization.** A minimum of a smooth $\ell$ is a root of $\ell'$, but a root of $\ell'$ can also be a maximum or a saddle; minimizers add the information that the objective must decrease ([[Optimization Problem]]).[^brent]
- **Fixed points.** $x = h(x)$ can be solved by iterating $x_{k+1} = h(x_k)$, which converges linearly when $|h'(x^*)| < 1$ ([[Fixed Point]]); rewriting the same equation as $f(x) = x - h(x) = 0$ and using Brent is usually faster and needs no contraction.

## Mathematical representation

- $f: [a, b] \to \mathbb{R}$ continuous with $f(a)f(b) < 0$; root $x^*$; error $e_k = x_k - x^*$; order $p$ and constant $C$: $\lim_k |e_{k+1}|/|e_k|^p = C$.
- **Secant order.** With $f(x^*) = 0$, $f'(x^*) \ne 0$, Taylor expansion ([[Taylor Series]]) gives $e_{k+1} \approx \frac{f''(x^*)}{2f'(x^*)}\,e_k e_{k-1}$. Trying $|e_{k+1}| \approx C|e_k|^p$, hence $|e_{k-1}| \approx (|e_k|/C)^{1/p}$, and matching exponents of $|e_k|$ gives $p = 1 + 1/p$, that is $p^2 = p + 1$, $p = \varphi = \frac{1 + \sqrt5}{2}$.
- **Efficiency index.** A method of order $p$ costing $w$ evaluations per step multiplies the number of correct digits by $p^{1/w}$ per evaluation: Newton $2^{1/2} \approx 1.41$, secant $\varphi \approx 1.62$.
- **Conditioning of a root.** Near a root of multiplicity $m$, $f(x) \approx \frac{f^{(m)}(x^*)}{m!}(x - x^*)^m$. If $f$ is evaluated with error up to $\delta$, every $x$ with $|f(x)| \le \delta$ is indistinguishable from a root: $|x - x^*| \lesssim \left(\frac{m!\,\delta}{|f^{(m)}(x^*)|}\right)^{1/m}$. For $m = 1$ this is $\delta/|f'(x^*)|$; for $m = 3$ and $\delta \approx \varepsilon$, of order $\varepsilon^{1/3}$.

## Computational representation

The three classical methods written out, then SciPy's `brentq`, on $g(\lambda) = \frac14 e^{\lambda} + \frac34 e^{-3\lambda} - 1$, whose positive root is the scale of a +1/−3 DNA scoring scheme with uniform bases (Worked example).

```python
import math
import numpy as np
from scipy.optimize import brentq

# Karlin-Altschul lambda for DNA scores +1 (match) / -3 (mismatch), uniform bases:
# g(lam) = sum_ab p_a p_b exp(lam * s_ab) - 1 = (1/4) e^lam + (3/4) e^(-3 lam) - 1
g = lambda lam: 0.25 * math.exp(lam) + 0.75 * math.exp(-3 * lam) - 1
dg = lambda lam: 0.25 * math.exp(lam) - 2.25 * math.exp(-3 * lam)

def bisection(f, a, b, tol=1e-12):
    fa, xs = f(a), []
    while b - a > tol:
        m = a + (b - a) / 2                       # midpoint without overflow
        fm = f(m); xs.append(m)
        if (fm > 0) == (fa > 0):
            a, fa = m, fm                         # root in [m, b]
        else:
            b = m                                 # root in [a, m]
    return xs

def newton(f, df, x, tol=1e-12, maxit=50):
    xs = []
    for _ in range(maxit):
        step = f(x) / df(x)
        x -= step; xs.append(x)
        if abs(step) < tol:
            break
    return xs

def secant(f, x0, x1, tol=1e-12, maxit=50):
    f0, f1, xs = f(x0), f(x1), []
    for _ in range(maxit):
        x0, x1 = x1, x1 - f1 * (x1 - x0) / (f1 - f0)   # line through the last two points
        f0, f1 = f1, f(x1); xs.append(x1)
        if abs(x1 - x0) < tol:
            break
    return xs

calls = []
def g_logged(lam):
    calls.append(lam)
    return g(lam)
root, info = brentq(g_logged, 0.5, 2.0, xtol=1e-12, full_output=True)

runs = {"bisection": (bisection(g, 0.5, 2.0), 1, 1),    # (iterates, evaluations per iterate, start-up evaluations)
        "secant": (secant(g, 0.5, 2.0), 1, 2),
        "newton": (newton(g, dg, 2.0), 2, 0),
        "brent": (calls, 1, 0)}
for name, (xs, cost, start) in runs.items():
    x = root if name == "brent" else xs[-1]
    print(f"{name:9s} {start + len(xs) * cost:3d} evaluations  root {x:.15f}  |g| {abs(g(x)):.1e}")
print("brentq:", info.converged, info.iterations, "iterations,", info.function_calls, "calls")
print([s.strip() for s in brentq.__doc__.splitlines() if "combines" in s or "inverse quadratic" in s][:2])

# errors per iterate against the exact root: e^lam solves t^3 - 3t^2 - 3t - 3 = 0 (see Worked example)
exact = math.log(max(np.roots([1, -3, -3, -3]).real))
print(f"exact {exact:.15f}, brentq returned {root:.15f}")
for name in ("newton", "secant"):
    e = [abs(x - exact) for x in runs[name][0]][:6]
    print(name, " ".join(f"{v:.1e}" for v in e))
```

```text
bisection  42 evaluations  root 1.374063122459347  |g| 6.0e-13
secant     11 evaluations  root 1.374063122459975  |g| 0.0e+00
newton     12 evaluations  root 1.374063122459975  |g| 0.0e+00
brent      10 evaluations  root 1.374063122459964  |g| 1.1e-14
brentq: True 9 iterations, 10 calls
["uses inverse quadratic extrapolation. Brent's method combines root", 'bracketing, interval bisection, and inverse quadratic interpolation. It is']
exact 1.374063122459974, brentq returned 1.374063122459964
newton 1.6e-01 1.4e-02 1.1e-04 7.4e-09 8.9e-16 8.9e-16
secant 3.8e-01 1.3e-01 3.5e-02 2.6e-03 5.2e-05 7.9e-08
```

Newton's exponents double (−2, −4, −8, −16); the secant's grow by about 1.6. The failure modes of the table, reproduced:

```python
import math
import numpy as np
from scipy.optimize import brentq, newton

g = lambda lam: 0.25 * math.exp(lam) + 0.75 * math.exp(-3 * lam) - 1
dg = lambda lam: 0.25 * math.exp(lam) - 2.25 * math.exp(-3 * lam)

# 1. Newton converges to the wrong root (lambda = 0 always solves g = 0)
print("Newton from 0.2 :", newton(g, 0.2, fprime=dg))
# 2. Newton cycles: f(x) = x^3 - 2x + 2 from x0 = 0
x, seq = 0.0, []
for _ in range(6):
    x = x - (x**3 - 2 * x + 2) / (3 * x**2 - 2); seq.append(x)
print("Newton cycle    :", seq)
# 3. A sign change without a root: tan has a pole at pi/2
r = brentq(math.tan, 1.0, 2.0)
print(f"brentq on tan   : x = {r:.12f}, pi/2 = {math.pi / 2:.12f}, tan(x) = {math.tan(r):.1e}")
# 4. No sign change at a double root
try:
    brentq(lambda x: (x - 1) ** 2, 0.0, 2.0)
except ValueError as e:
    print("double root     :", e)
# 5. Triple root in expanded form: rounding noise hides the root over a whole band
p = lambda x: ((x - 3) * x + 3) * x - 1                  # (x - 1)^3 expanded
r = brentq(p, 0.0, 2.5, xtol=1e-15)
xs = np.linspace(1 - 2e-5, 1 + 2e-5, 4001)
zeros = xs[np.array([p(v) for v in xs]) == 0.0]
print(f"triple root     : brentq error {abs(r - 1):.1e}; p(x) == 0 exactly on [{zeros.min() - 1:.1e}, {zeros.max() - 1:.1e}] around 1")
```

```text
Newton from 0.2 : 4.760722190366228e-17
Newton cycle    : [1.0, 0.0, 1.0, 0.0, 1.0, 0.0]
brentq on tan   : x = 1.570796326794, pi/2 = 1.570796326795, tan(x) = 7.6e+11
double root     : f(a) and f(b) must have different signs
triple root     : brentq error 5.5e-06; p(x) == 0 exactly on [-7.2e-06, 6.8e-06] around 1
```

## Worked example

> [!example] The scale λ of a +1/−3 DNA scoring scheme
> Uniform bases ($p_a = \frac14$), match score $+1$, mismatch $-3$. Of the 16 ordered pairs, 4 are matches and 12 mismatches, so $\lambda$ solves
> $$g(\lambda) = \tfrac{4}{16}e^{\lambda} + \tfrac{12}{16}e^{-3\lambda} - 1 = 0, \qquad \lambda > 0.$$
>
> 1. **Existence and the trap.** $g(0) = 0$ always: $\lambda = 0$ is a trivial root. $g'(0) = \frac14 - \frac94 < 0$ (the expected score $\frac14 \cdot 1 + \frac34 \cdot (-3) = -2$ is negative) and $g \to \infty$, so a unique positive root exists.[^altschul91] Newton started at 0.2 slides to the trivial root (output above): bracket the positive one, $g(0.5) = -0.42 < 0 < g(2) = 0.85$.
> 2. **Solve.** `brentq(g, 0.5, 2.0)` returns $\lambda^* = 1.374063122460$ in 10 evaluations.
> 3. **Check with algebra.** With $t = e^{\lambda}$, $t/4 + 3/(4t^3) = 1$ becomes $t^4 - 4t^3 + 3 = 0 = (t - 1)(t^3 - 3t^2 - 3t - 3)$; $t = 1$ is the trivial root and the cubic gives the other:
>
> ```python
> import math
> import numpy as np
>
> t = np.roots([1, -3, -3, -3])                      # t = e^lambda solves t^3 - 3t^2 - 3t - 3 = 0
> t_star = max(t[np.isreal(t)].real)
> lam = math.log(t_star)
> print(f"roots {np.round(t, 4)} -> lambda = {lam:.12f} nats = {lam / math.log(2):.4f} bits per score unit")
> print("implied target frequencies: matches", round(4 / 16 * math.exp(lam), 4),
>       "mismatches", round(12 / 16 * math.exp(-3 * lam), 4))
> doc = " ".join(np.roots.__doc__.split())
> print(doc[doc.find("The algorithm"):doc.find("[1]_") + 4])
> ```
>
> ```text
> roots [ 3.9514+0.j   -0.4757+0.73j -0.4757-0.73j] -> lambda = 1.374063122460 nats = 1.9824 bits per score unit
> implied target frequencies: matches 0.9878 mismatches 0.0122
> The algorithm relies on computing the eigenvalues of the companion matrix [1]_
> ```
>
> 4. **Interpretation.** The target frequencies $q_{ab} = p_a p_b e^{\lambda s(a,b)}$ ([[Substitution Matrix]]) put 98.8 % of aligned pairs on matches: this scoring scheme is tuned to find near-identical DNA, and each score unit is worth about 2 bits of evidence. For a 20-letter matrix with integer scores from $-4$ to $11$, the same substitution gives a polynomial in $t$ of degree 15, with no formula for its roots: software solves for $\lambda$ by iteration.

## Common misconceptions

> [!warning] "Newton's method is always the best choice"
> It is fast only near a simple root and costs a derivative per step. Without a good start it can land on another root (here the trivial $\lambda = 0$), cycle or diverge. With a bracket, Brent's method gives similar speed with a guarantee.

> [!warning] "A sign change means a root"
> Only for a continuous function. `brentq` on $\tan$ over $[1, 2]$ happily returns the pole $\pi/2$, where $|f| \approx 10^{12}$. Always check $|f(x^*)|$ against the scale of $f$.

> [!warning] "The solver's tolerance is the accuracy of the root"
> The tolerance stops the iteration; the accuracy is limited by how precisely $f$ can be evaluated, divided by its slope. At a triple root every value within $7 \times 10^{-6}$ of 1 evaluates to exactly zero, whatever `xtol` says.

## Exercises

> [!question] Exercise 1 (L2)
> How many bisection steps reduce a bracket $[0, 4]$ to width $10^{-10}$? From the Newton errors printed above ($1.6 \times 10^{-1}$, $1.4 \times 10^{-2}$, $1.1 \times 10^{-4}$, $7.4 \times 10^{-9}$), estimate the order $p$.

> [!success]- Solution
> $\lceil \log_2(4/10^{-10}) \rceil = \lceil 35.2 \rceil = 36$ steps. Order: $p \approx \frac{\ln(e_{k+1}/e_k)}{\ln(e_k/e_{k-1})}$: $\frac{\ln(1.1 \times 10^{-4}/1.4 \times 10^{-2})}{\ln(1.4 \times 10^{-2}/0.16)} = \frac{-4.85}{-2.44} = 1.99$, then $\frac{\ln(7.4 \times 10^{-9}/1.1 \times 10^{-4})}{-4.85} = 1.98$: quadratic. The same estimate on the secant errors gives 1.22, 1.98, 1.50, 1.66: noisy early on, then approaching 1.618.

> [!question] Exercise 2 (L2)
> Show by hand that Newton's method on $f(x) = x^3 - 2x + 2$ from $x_0 = 0$ cycles, and give a bracket that lets a safe method find the real root.

> [!success]- Solution
> $f(0) = 2$, $f'(0) = -2$, so $x_1 = 0 - 2/(-2) = 1$; $f(1) = 1$, $f'(1) = 1$, so $x_2 = 1 - 1 = 0$: the iterates alternate 0, 1, 0, 1 forever (output above). $f(-2) = -2 < 0 < f(-1) = 3$, so $[-2, -1]$ brackets the real root and `brentq(f, -2, -1)` converges.

> [!question] Exercise 3 (L2, Python)
> A null distribution is the mixture $F(x) = 0.7\,\Phi(x) + 0.3\,\Phi\big((x - 3)/0.5\big)$ (invented weights). Find its 97.5 % quantile.

> [!success]- Solution
> $F$ is continuous and increasing, $F(-10) - 0.975 < 0 < F(10) - 0.975$, so the quantile is the unique root in $[-10, 10]$:
>
> ```python
> from scipy.optimize import brentq
> from scipy.stats import norm
>
> F = lambda x: 0.7 * norm.cdf(x, 0, 1) + 0.3 * norm.cdf(x, 3, 0.5)
> q = brentq(lambda x: F(x) - 0.975, -10, 10)
> print(f"q = {q:.6f}, F(q) = {F(q):.12f}")
> ```
>
> ```text
> q = 3.692343, F(q) = 0.975000000000
> ```
>
> No inverse formula exists for a mixture; this is how a `ppf` is computed when none is coded.

> [!question] Exercise 4 (L3, Python)
> Two genes repress each other (invented model): $\dot u = \frac{4}{1 + v^3} - u$, $\dot v = \frac{4}{1 + u^3} - v$. Find the steady states with `scipy.optimize.root` from three starting points, and decide which one is unstable.

> [!success]- Solution
> ```python
> import numpy as np
> from scipy.optimize import root
>
> a, n = 4.0, 3.0
> def rhs(z):
>     u, v = z
>     return [a / (1 + v**n) - u, a / (1 + u**n) - v]
> for start in ([4.0, 0.1], [1.0, 1.0], [0.1, 4.0]):
>     sol = root(rhs, start)
>     print(start, "->", np.round(sol.x, 6), sol.success, sol.nfev)
> print([s.strip() for s in root.__doc__.splitlines() if "MINPACK" in s][:1])
> ```
>
> ```text
> [4.0, 0.1] -> [3.999066 0.061581] True 9
> [1.0, 1.0] -> [1.283782 1.283782] True 11
> [0.1, 4.0] -> [0.061581 3.999066] True 9
> ['implemented in MINPACK [1]_.']
> ```
>
> Three steady states: $u$ high and $v$ low, the reverse, and a symmetric one. Each start finds the solution of its own basin; a single call would have missed two. Stability: the Jacobian at $(u^*, u^*)$ is $\begin{pmatrix} -1 & -c \\ -c & -1 \end{pmatrix}$ with $c = \frac{a n u^{*2}}{(1 + u^{*3})^2} = \frac{12 \times 1.648}{3.116^2} \approx 2.04$, eigenvalues $-1 \pm c$, one of them $+1.04 > 0$: the symmetric state is unstable, and the system is a bistable switch ([[Bistability]], [[Jacobian Matrix]]).

## Mastery checklist

- [ ] 1 Recognized: I can name bisection, Newton, secant and Brent and say which need a bracket or a derivative.
- [ ] 2 Understood: I can explain convergence order, why Brent keeps bisection's guarantee, and why the attainable accuracy depends on the slope and multiplicity of the root.
- [ ] 3 Practiced: I implemented the three classical methods, measured their orders, and solve scalar problems with `brentq` after bracketing.
- [ ] 4 Applied: I computed a quantity defined implicitly in real work (a quantile, a scoring scale $\lambda$, a likelihood equation or the steady states of a model) and checked $|f|$ and the plot.
- [ ] 5 Explained: I can teach the failure modes (wrong basin, cycles, poles, multiple roots, noisy $f$) and the right remedy for each.

## References

[^brent]: [[Algorithms for Minimization without Derivatives (Brent)]], Prentice-Hall (1973): the zero-finding algorithm with guaranteed convergence, built on the theory of successive interpolation; the companion minimization algorithms.
[^os1]: [[Calculus (OpenStax)]], Volume 1 (applications of derivatives: Newton's method for approximating roots).
[^scipy]: [[Virtanen 2020 - SciPy 1.0 - Fundamental Algorithms for Scientific Computing in Python]], *Nature Methods* 17:261-272: SciPy's scope (optimization, algebraic equations) and its predecessor Multipack wrapping MINPACK.
[^altschul91]: [[Altschul 1991 - Amino Acid Substitution Matrices from an Information Theoretic Perspective]], *Journal of Molecular Biology* 219(3):555-565: every scoring matrix with negative expected score implies a unique $\lambda > 0$ and target frequencies $q_{ab} = p_a p_b e^{\lambda s(a,b)}$.
