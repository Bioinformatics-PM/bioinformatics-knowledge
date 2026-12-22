---
aliases:
  - Finite Differences
  - Finite-Difference Approximation
  - Numerical Differentiation
  - Difference Quotient
  - Différences finies
tags:
  - type/concept
  - domain/computer-science
  - domain/mathematics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Derivative]]"
  - "[[Taylor Series]]"
  - "[[Floating-Point Arithmetic]]"
  - "[[Rounding Error]]"
related:
  - "[[Gradient]]"
  - "[[Hessian Matrix]]"
  - "[[Jacobian Matrix]]"
  - "[[Automatic Differentiation]]"
  - "[[Maximum Likelihood Estimation]]"
  - "[[Fisher Information]]"
  - "[[Newton's Method]]"
  - "[[Euler Method]]"
  - "[[Partial Differential Equation]]"
  - "[[Stiff Differential Equation]]"
  - "[[Numerical Integration]]"
  - "[[Hill Function]]"
projects: []
sources:
  - "[[Calculus (OpenStax)]]"
  - "[[Goldberg 1991 - What Every Computer Scientist Should Know About Floating-Point Arithmetic]]"
  - "[[All of Statistics (Wasserman)]]"
  - "[[Molecular Evolution (Yang)]]"
---

# Finite Difference

> [!abstract]
> A finite difference approximates a derivative by combining function values at nearby points; the step $h$ must be small enough to make the Taylor truncation error small and large enough to keep the rounding error of subtracting nearly equal numbers from swamping the result.

## Definition

A **finite-difference approximation** of the $m$-th derivative of $f$ at $x$ is a weighted sum $\frac{1}{h^m}\sum_j w_j f(x + s_j h)$ over a small set of offsets $s_j$ (the **stencil**), with weights chosen so that the sum tends to $f^{(m)}(x)$ as $h \to 0$. The simplest is the difference quotient $\frac{f(x + h) - f(x)}{h}$, whose limit defines the [[Derivative]].[^os1] Its **truncation error** comes from the neglected Taylor terms; its **rounding error** from computing $f$ in floating point and subtracting close values.[^goldberg]

## Why it matters

- **Checking gradients.** Every hand-coded gradient of a likelihood (for [[Gradient Descent]], [[Newton's Method]] or a GLM fit) should be compared with finite differences before it is trusted; a sign error is invisible otherwise (Exercise 4).
- **Standard errors from curvature.** The standard error of a maximum-likelihood estimate is approximately $1/\sqrt{-\ell''(\hat\theta)}$, the inverse square root of the observed information.[^wasserman] When $\ell''$ is tedious to derive, as for distances under substitution models, a second difference computes it (Worked example; [[Fisher Information]]).
- **Rates from sampled data.** Growth rates and reaction velocities are derivatives of measured time courses: finite differences on (often unevenly spaced) samples (Exercise 3; [[Derivative]] explains why noise makes this delicate).
- **Discretized models.** The [[Euler Method]] replaces $dy/dt$ by a forward difference; diffusion of a morphogen in a [[Partial Differential Equation]] model becomes a matrix of second differences on a grid.

## Core (L2)

![[finite-difference-error-versus-step.svg]]

### Stencils from Taylor series

Expanding each $f(x + s_j h)$ in a [[Taylor Series]] and asking the weighted sum to cancel every term but $f^{(m)}$ gives a small linear system for the weights (method of undetermined coefficients). Solving it exactly (code below):

| Stencil | Offsets | Weights | Approximates | Truncation error |
|---|---|---|---|---|
| forward | $0, 1$ | $-1, 1$ | $h f'$ | $O(h)$ |
| central | $-1, 0, 1$ | $-\frac12, 0, \frac12$ | $h f'$ | $O(h^2)$ |
| one-sided, 3 points | $0, 1, 2$ | $-\frac32, 2, -\frac12$ | $h f'$ | $O(h^2)$, for boundaries |
| central, 5 points | $-2, \dots, 2$ | $\frac{1}{12}, -\frac23, 0, \frac23, -\frac{1}{12}$ | $h f'$ | $O(h^4)$ |
| second difference | $-1, 0, 1$ | $1, -2, 1$ | $h^2 f''$ | $O(h^2)$ |

More points buy a higher order, at the cost of more evaluations and of larger weights that amplify rounding.

### Choosing the step

Let $\delta$ bound the absolute error of each computed value of $f$: at best $\delta \approx \varepsilon|f|$ with $\varepsilon = 2.2 \times 10^{-16}$, more if $f$ is itself the output of a solver or a simulation ([[Floating-Point Arithmetic]]). The total error is truncation plus rounding, and minimizing it over $h$ (derived below) gives:

| Scheme | Total error bound | Best $h$ | Best error |
|---|---|---|---|
| forward $f'$ | $\frac{M_2}{2}h + \frac{2\delta}{h}$ | $2\sqrt{\delta/M_2} \sim \sqrt\varepsilon \approx 10^{-8}$ | $\sim 10^{-8}$ |
| central $f'$ | $\frac{M_3}{6}h^2 + \frac{\delta}{h}$ | $(3\delta/M_3)^{1/3} \sim \varepsilon^{1/3} \approx 6 \times 10^{-6}$ | $\sim 10^{-11}$ |
| second difference $f''$ | $\frac{M_4}{12}h^2 + \frac{4\delta}{h^2}$ | $(48\delta/M_4)^{1/4} \sim \varepsilon^{1/4} \approx 10^{-4}$ | $\sim 10^{-8}$ |

with $M_k$ a bound on $|f^{(k)}|$ near $x$. The figure shows exactly these V shapes: slopes 1 and 2 on the right, rounding blowing up on the left, minima where the table predicts. Two practical rules follow:

1. **Scale the step with $x$.** These $h$ are relative: use $h = \sqrt\varepsilon\,\max(|x|, 1)$ for a forward difference. At $x = 3.1 \times 10^9$ (a genome length), $x + 10^{-8} = x$ exactly in double precision and the quotient is 0 (output below).
2. **Make the step representable.** Set `h = (x + h) - x`, so that the step used in the denominator is exactly the distance between the two arguments actually evaluated.

### Gradients, Jacobians and gradient checks

For $f: \mathbb{R}^n \to \mathbb{R}$, each partial derivative needs its own difference: $n + 1$ evaluations forward, $2n$ central. A finite-difference gradient is therefore affordable for checks and for a few parameters, too slow and too noisy as the engine of an optimizer with thousands ([[Automatic Differentiation]]). `scipy.optimize.approx_fprime` computes it, and `check_grad` returns the norm of the difference between it and your analytic gradient: a result many orders of magnitude below $\lVert\nabla f\rVert$ means agreement, one comparable to $\lVert\nabla f\rVert$ means a bug (Exercise 4).

## Advanced (L3)

- **Complex step.** For $f$ real-analytic and coded with operations that accept complex numbers, $f(x + ih) = f(x) + ih f'(x) - \frac{h^2}{2}f''(x) - i\frac{h^3}{6}f'''(x) + \dots$, so $\operatorname{Im} f(x + ih)/h = f'(x) - \frac{h^2}{6}f'''(x) + \dots$ involves no subtraction: with $h = 10^{-20}$ the error is at the level of $\varepsilon$ (the pink curve in the figure). It fails for code with `abs`, comparisons or branches on the value.
- **Richardson extrapolation.** If $D(h) = f' + ch^2 + O(h^4)$, then $\frac{4D(h/2) - D(h)}{3} = f' + O(h^4)$: two coarse, rounding-safe steps combine into a high-order estimate. The same idea turns the trapezoidal rule into Simpson's rule ([[Numerical Integration]]).
- **Grids and the method of lines.** On a grid of spacing $\Delta x$, the second difference $(u_{i-1} - 2u_i + u_{i+1})/\Delta x^2$ approximates $u''$, so the diffusion equation $\partial_t u = D\,\partial_x^2 u$ becomes the ODE system $\dot{\mathbf u} = \frac{D}{\Delta x^2}T\mathbf u$ with $T$ tridiagonal ($1, -2, 1$), stored as a [[Sparse Matrix]]. $T$'s eigenvalues lie in $(-4, 0)$, so the system's rates range from slow to about $4D/\Delta x^2$: refining the grid makes it stiff, and explicit time steps must satisfy $\Delta t \le \Delta x^2/(2D)$ (Exercise 5; [[Stiff Differential Equation]]).
- **Noisy functions.** If $f$ comes from a Monte Carlo simulation or an adaptive ODE solver, $\delta$ is the noise or the solver tolerance, not $\varepsilon|f|$: with $\delta = 10^{-6}$ the best central step is near $10^{-2}$, and fixing the random seed (common random numbers) between the two evaluations removes most of the noise from the difference.

## Mathematical representation

- Stencil: $D_h^{(m)}f(x) = h^{-m}\sum_{j=1}^{q} w_j f(x + s_j h)$. Taylor expansion $f(x + s h) = \sum_{k \ge 0} \frac{(sh)^k}{k!}f^{(k)}(x)$ gives the conditions $\sum_j w_j \frac{s_j^k}{k!} = [k = m]$ for $k = 0, \dots, q - 1$; with $q$ points the error is $O(h^{q-m})$ in general; symmetric stencils have even orders, one more than that when $q - m$ is odd (the second difference: $q = 3$, $m = 2$, order 2).
- Forward: $\frac{f(x + h) - f(x)}{h} = f'(x) + \frac{h}{2}f''(\xi)$. Central: $\frac{f(x + h) - f(x - h)}{2h} = f'(x) + \frac{h^2}{6}f'''(\eta)$. Second difference: $\frac{f(x + h) - 2f(x) + f(x - h)}{h^2} = f''(x) + \frac{h^2}{12}f^{(4)}(\zeta)$, for some $\xi, \eta, \zeta$ within $h$ of $x$.
- Rounding: if each $\tilde f = f + \eta$ with $|\eta| \le \delta$, the forward quotient errs by at most $2\delta/h$, the central by $\delta/h$, the second difference by $4\delta/h^2$.
- Optimal steps: minimizing $E(h) = \frac{M_2}{2}h + \frac{2\delta}{h}$ gives $h^* = 2\sqrt{\delta/M_2}$ and $E(h^*) = 2\sqrt{M_2\delta}$; $E(h) = \frac{M_3}{6}h^2 + \frac{\delta}{h}$ gives $h^{*3} = 3\delta/M_3$; $E(h) = \frac{M_4}{12}h^2 + \frac{4\delta}{h^2}$ gives $h^{*4} = 48\delta/M_4$.

## Computational representation

Exact stencil weights from the Taylor conditions, with fractions (standard library):

```python
from fractions import Fraction
from math import factorial

def fd_weights(offsets, order):
    """Exact weights w with sum_j w_j f(x + s_j h) = h^order f^(order)(x) + O(h^(len-order)).
    Taylor: sum_j w_j s_j^k / k! must be 1 for k = order and 0 for the other k < len(offsets)."""
    n = len(offsets)
    A = [[Fraction(s) ** k / factorial(k) for s in offsets] + [Fraction(int(k == order))] for k in range(n)]
    for c in range(n):                                   # Gauss-Jordan elimination on fractions
        p = next(r for r in range(c, n) if A[r][c] != 0)
        A[c], A[p] = A[p], A[c]
        A[c] = [v / A[c][c] for v in A[c]]
        for r in range(n):
            if r != c and A[r][c] != 0:
                A[r] = [a - A[r][c] * b for a, b in zip(A[r], A[c])]
    return [str(A[r][n]) for r in range(n)]

for name, offsets, order in (("forward f'", [0, 1], 1),
                             ("central f'", [-1, 0, 1], 1),
                             ("one-sided f' (3 points)", [0, 1, 2], 1),
                             ("central f' (5 points)", [-2, -1, 0, 1, 2], 1),
                             ("central f''", [-1, 0, 1], 2)):
    print(f"{name:24s} offsets {offsets}: weights {fd_weights(offsets, order)}")
```

```text
forward f'               offsets [0, 1]: weights ['-1', '1']
central f'               offsets [-1, 0, 1]: weights ['-1/2', '0', '1/2']
one-sided f' (3 points)  offsets [0, 1, 2]: weights ['-3/2', '2', '-1/2']
central f' (5 points)    offsets [-2, -1, 0, 1, 2]: weights ['1/12', '-2/3', '0', '2/3', '-1/12']
central f''              offsets [-1, 0, 1]: weights ['1', '-2', '1']
```

The errors of four schemes on a [[Hill Function]] (the data of the figure), then the step-scaling trap:

```python
import numpy as np

f = lambda x: x**2 / (1 + x**2)                 # Hill function, n = 2, K = 1
df = lambda x: 2 * x / (1 + x**2) ** 2
d2f = lambda x: (2 - 6 * x**2) / (1 + x**2) ** 3
x = 0.8
schemes = {
    "forward":  lambda h: (f(x + h) - f(x)) / h,
    "central":  lambda h: (f(x + h) - f(x - h)) / (2 * h),
    "second":   lambda h: (f(x + h) - 2 * f(x) + f(x - h)) / h**2,
    "complex":  lambda h: (f(x + 1j * h)).imag / h,       # complex step: no subtraction at all
}
exact = {"forward": df(x), "central": df(x), "second": d2f(x), "complex": df(x)}
hs = 10.0 ** -np.arange(1, 17)
err = {k: np.array([abs(s(h) - exact[k]) for h in hs]) for k, s in schemes.items()}
print("h      " + "  ".join(f"{k:>8s}" for k in schemes))
for i, h in enumerate(hs):
    if i % 2 == 0 or h == 1e-16:
        print(f"{h:.0e}  " + "  ".join(f"{err[k][i]:8.1e}" for k in schemes))
eps = np.finfo(float).eps
for k in schemes:
    i = int(np.argmin(err[k]))
    print(f"best h for {k:8s}: {hs[i]:.0e} (error {err[k][i]:.1e})")
print(f"sqrt(eps) {eps**0.5:.1e}  eps^(1/3) {eps**(1/3):.1e}  eps^(1/4) {eps**0.25:.1e}")
```

```text
h       forward   central    second   complex
1e-01   2.2e-02   1.6e-03   5.7e-03   1.6e-03
1e-03   2.1e-04   1.6e-07   5.7e-07   1.6e-07
1e-05   2.1e-06   1.9e-11   9.4e-07   1.6e-11
1e-07   2.2e-08   5.6e-10   4.7e-03   1.6e-15
1e-09   7.8e-08   5.0e-08   5.5e+01   1.1e-16
1e-11   4.3e-06   1.3e-06   1.1e+06   0.0e+00
1e-13   2.0e-04   4.7e-04   5.6e+09   0.0e+00
1e-15   4.0e-02   1.2e-02   5.6e+13   1.1e-16
1e-16   4.0e-02   2.4e-01   5.6e+15   0.0e+00
best h for forward : 1e-08 (error 2.7e-12)
best h for central : 1e-05 (error 1.9e-11)
best h for second  : 1e-04 (error 2.5e-09)
best h for complex : 1e-10 (error 0.0e+00)
sqrt(eps) 1.5e-08  eps^(1/3) 6.1e-06  eps^(1/4) 1.2e-04
```

The best steps match $\sqrt\varepsilon$, $\varepsilon^{1/3}$ and $\varepsilon^{1/4}$. The forward minimum (2.7e-12) is a lucky cancellation; its neighbours sit near the predicted $10^{-8}$. The second difference is useless below $h = 10^{-6}$.

```python
import math

x = 3.1e9                                    # a genome-sized argument
f, df = math.log, lambda x: 1 / x
h_abs = 1e-8
print(x + h_abs == x, (f(x + h_abs) - f(x)) / h_abs)          # the step vanishes
h_rel = math.sqrt(2.0**-52) * abs(x)                           # step relative to x
h_rel = (x + h_rel) - x                                        # make x + h exactly representable
print(f"h = {h_rel:.3e}, forward {(f(x + h_rel) - f(x)) / h_rel:.10e}, exact {df(x):.10e}")
```

```text
True 0.0
h = 4.619e+01, forward 3.2258064516e-10, exact 3.2258064516e-10
```

## Worked example

> [!example] Standard error of a Jukes-Cantor distance from a numerical second derivative (invented data)
> Two aligned sequences differ at $k = 30$ of $n = 200$ sites. Under the Jukes-Cantor model a site differs with probability $q(d) = \frac34(1 - e^{-4d/3})$ at distance $d$, the MLE is $\hat d = -\frac34\ln(1 - \frac43\hat p)$ with $\hat p = k/n$,[^yang] and the log-likelihood is $\ell(d) = k\ln q(d) + (n - k)\ln(1 - q(d))$ ([[Jukes-Cantor Model]]).
>
> ```python
> import math
>
> n, k = 200, 30                     # invented: 30 differences over 200 aligned sites
> p = k / n
>
> def loglik(d):
>     """Jukes-Cantor log-likelihood of distance d (substitutions per site)."""
>     q = 0.75 - 0.75 * math.exp(-4 * d / 3)           # P(a site differs)
>     return k * math.log(q) + (n - k) * math.log(1 - q)
>
> d_hat = -0.75 * math.log(1 - 4 * p / 3)              # closed-form MLE
> h = (2.0**-52) ** 0.25 * d_hat                    # step ~ eps^(1/4) relative to d
> second = (loglik(d_hat + h) - 2 * loglik(d_hat) + loglik(d_hat - h)) / h**2
> grad = (loglik(d_hat + h) - loglik(d_hat - h)) / (2 * h)
> se_numeric = 1 / math.sqrt(-second)                  # observed information -> standard error
> se_delta = math.sqrt(p * (1 - p) / n) / (1 - 4 * p / 3)
> print(f"d_hat = {d_hat:.5f}, gradient at d_hat = {grad:.1e}, h = {h:.1e}")
> print(f"SE from numerical curvature {se_numeric:.5f}, SE from delta method {se_delta:.5f}")
> ```
>
> ```text
> d_hat = 0.16736, gradient at d_hat = 8.9e-07, h = 2.0e-05
> SE from numerical curvature 0.03156, SE from delta method 0.03156
> ```
>
> 1. **Step**: a second difference wants $h \sim \varepsilon^{1/4}$ relative to the parameter, here $2 \times 10^{-5}$.
> 2. **Check the optimum**: the central first difference at $\hat d$ is $9 \times 10^{-7}$, negligible next to the change of slope over one step, $|\ell''|h \approx 1000 \times 2 \times 10^{-5} = 0.02$: $\hat d$ is the maximum.
> 3. **Curvature to standard error**: $\mathrm{SE} = 1/\sqrt{-\ell''(\hat d)} = 0.0316$.[^wasserman]
> 4. **Validation**: the delta method gives the same value analytically: $\mathrm{Var}(\hat p) = p(1-p)/n$ and $d\hat d/d\hat p = 1/(1 - \frac43\hat p)$, so $\mathrm{SE} = \sqrt{p(1-p)/n}/(1 - \frac43 p)$.[^wasserman] For models with no closed form (gamma rates, several parameters), the numerical Hessian is the practical route, with the same step rule per parameter.

## Common misconceptions

> [!warning] "A smaller step is always more accurate"
> Only until rounding takes over: below about $10^{-8}$ (forward) or $10^{-5}$ (central) the error grows again, and the second difference is worthless below $10^{-6}$. The best step balances two errors.

> [!warning] "h = 1e-8 is a safe default"
> It is a *relative* step. For a parameter of size $10^9$ it vanishes ($x + h = x$), for one of size $10^{-9}$ it is enormous. Scale $h$ with $|x|$, and with $\delta$ when $f$ is noisy.

> [!warning] "Finite differences are a fine way to get gradients for optimization"
> They cost $n + 1$ evaluations per gradient and carry errors near $\sqrt\varepsilon$ at best, worse for noisy objectives. Use them to *check* gradients; compute gradients analytically or by [[Automatic Differentiation]].

## Exercises

> [!question] Exercise 1 (L2)
> From the Taylor expansions of $f(x \pm h)$, derive the second difference $\frac{f(x + h) - 2f(x) + f(x - h)}{h^2}$ and its leading truncation error.

> [!success]- Solution
> $f(x \pm h) = f \pm hf' + \frac{h^2}{2}f'' \pm \frac{h^3}{6}f''' + \frac{h^4}{24}f^{(4)} + O(h^5)$. Adding the two expansions cancels the odd terms: $f(x + h) + f(x - h) = 2f + h^2 f'' + \frac{h^4}{12}f^{(4)} + O(h^6)$. Subtract $2f$ and divide by $h^2$: the quotient equals $f'' + \frac{h^2}{12}f^{(4)} + O(h^4)$, second order, matching weights $1, -2, 1$ from the code.

> [!question] Exercise 2 (L2)
> For $f = \exp$ at $x = 1$ with $\delta = \varepsilon e$, compute the optimal central step and the predicted best error. Compare with the table in [[Derivative#Advanced (L3)]].

> [!success]- Solution
> $M_3 = e$, so $h^* = (3\varepsilon e/e)^{1/3} = (6.7 \times 10^{-16})^{1/3} \approx 8.7 \times 10^{-6}$. Error: $\frac{e}{6}h^{*2} + \frac{\varepsilon e}{h^*} \approx 3.4 \times 10^{-11} + 6.9 \times 10^{-11} \approx 10^{-10}$. The Derivative table found its smallest central error at $h = 10^{-5}$ ($5.9 \times 10^{-11}$): the error model predicts both the location and the size of the optimum.

> [!question] Exercise 3 (L2, Python)
> An invented growth curve $y = e^{0.7t}$ is sampled at $t = 0, 0.5, 1, 2, 3, 5$ h. Estimate $dy/dt$ with `np.gradient` (first- and second-order edges) and compare with the exact $0.7y$.

> [!success]- Solution
> ```python
> import numpy as np
>
> t = np.array([0.0, 0.5, 1.0, 2.0, 3.0, 5.0])
> y = np.exp(0.7 * t)
> for order in (1, 2):
>     print(f"edge_order={order}:", np.round(np.gradient(y, t, edge_order=order), 3))
> print("exact       :", np.round(0.7 * y, 3))
> ```
>
> ```text
> edge_order=1: [ 0.838  1.014  1.473  3.076  6.899 12.475]
> edge_order=2: [ 0.663  1.014  1.473  3.076  6.899 18.05 ]
> exact       : [ 0.7    0.993  1.41   2.839  5.716 23.181]
> ```
>
> `np.gradient` accepts uneven spacing; interior values do not depend on `edge_order`, only the two ends do. The errors grow with the spacing and the curvature (21 % at $t = 3$ where the gap is 1 to 2 h; the last point is off by 22 % even with second-order edges). Sparse sampling of a fast-growing curve limits rate estimates more than the formula does: fit $\ln y$ instead, which is linear in $t$ ([[Derivative]]).

> [!question] Exercise 4 (L3, Python)
> Check an analytic gradient of a logistic-regression log-likelihood with `approx_fprime` and `check_grad` (invented data), then repeat with a gradient that has a sign error in the sigmoid.

> [!success]- Solution
> ```python
> import numpy as np
> from scipy.optimize import approx_fprime, check_grad
>
> rng = np.random.default_rng(0)
> X = np.column_stack([np.ones(50), rng.normal(size=50)])
> yb = (rng.random(50) < 1 / (1 + np.exp(-(0.5 + 1.5 * X[:, 1])))).astype(float)
> ll = lambda b: np.sum(yb * (X @ b) - np.log1p(np.exp(X @ b)))
> grad_ok = lambda b: X.T @ (yb - 1 / (1 + np.exp(-(X @ b))))
> grad_bug = lambda b: X.T @ (yb - 1 / (1 + np.exp(X @ b)))        # sign error in the sigmoid
> b0 = np.array([0.2, -0.3])
> print("finite-difference gradient:", approx_fprime(b0, ll, 1e-6).round(4))
> print("analytic gradient         :", grad_ok(b0).round(4))
> print(f"check_grad correct {check_grad(ll, grad_ok, b0):.1e}, buggy {check_grad(ll, grad_bug, b0):.1e}")
> ```
>
> ```text
> finite-difference gradient: [ 0.025  12.1191]
> analytic gradient         : [ 0.025  12.1191]
> check_grad correct 3.2e-07, buggy 6.8e+00
> ```
>
> The correct gradient agrees to $3 \times 10^{-7}$, within the truncation error of a forward step of $10^{-6}$ and 7 orders of magnitude below the gradient's norm of 12; the buggy one is off by 6.8, the size of the gradient itself. Check at a random point, not at a symmetric one such as $\beta = 0$, where some bugs vanish ([[Logistic Regression]]).

> [!question] Exercise 5 (L3)
> A morphogen diffuses with $D = 10\ \mu\text{m}^2/\text{s}$ on a grid with $\Delta x = 0.5\ \mu\text{m}$ (invented values). Using the eigenvalues of $T$, find the largest stable explicit Euler step, and what happens when the grid is refined to $\Delta x = 0.05\ \mu\text{m}$.

> [!success]- Solution
> Explicit Euler on $\dot{\mathbf u} = \frac{D}{\Delta x^2}T\mathbf u$ multiplies each eigencomponent by $1 + \Delta t\,\mu$ with $\mu = \frac{D}{\Delta x^2}\lambda_T$, $\lambda_T \in (-4, 0)$. Stability needs $|1 + \Delta t\,\mu| \le 1$ for all of them, i.e. $\Delta t \le \frac{2}{4D/\Delta x^2} = \frac{\Delta x^2}{2D} = \frac{0.25}{20} = 0.0125$ s. Refining $\Delta x$ tenfold divides the allowed step by 100 ($1.25 \times 10^{-4}$ s) while the slow dynamics do not change: the system became stiff, the case for implicit solvers ([[Stiff Differential Equation]]).

## Mastery checklist

- [ ] 1 Recognized: I can write the forward, central and second-difference formulas and state their orders.
- [ ] 2 Understood: I can explain the truncation-rounding trade-off and why the best step is near $\sqrt\varepsilon$, $\varepsilon^{1/3}$ or $\varepsilon^{1/4}$, relative to $|x|$.
- [ ] 3 Practiced: I can derive a stencil from Taylor series, compute optimal steps, and check an analytic gradient with `check_grad`.
- [ ] 4 Applied: I obtained standard errors of a real likelihood fit from a numerical Hessian and validated them on a case with a known answer.
- [ ] 5 Explained: I can teach complex steps, Richardson extrapolation, noisy objectives and the stability limit of explicit grid schemes.

## References

[^os1]: [[Calculus (OpenStax)]], Volume 1 (derivatives: secant slopes, the difference quotient and its limit).
[^goldberg]: [[Goldberg 1991 - What Every Computer Scientist Should Know About Floating-Point Arithmetic]], *ACM Computing Surveys* 23(1):5-48: rounding error, relative error and catastrophic cancellation when subtracting nearly equal quantities.
[^wasserman]: [[All of Statistics (Wasserman)]], treatment of parametric inference: asymptotic normality of the maximum-likelihood estimator, standard errors from the Fisher information, and the delta method.
[^yang]: [[Molecular Evolution (Yang)]], models of nucleotide substitution: the Jukes-Cantor model and its distance estimate.
