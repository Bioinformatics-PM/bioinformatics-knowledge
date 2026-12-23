---
aliases:
  - Quadrature
  - Numerical Quadrature
  - Trapezoidal Rule
  - Simpson's Rule
  - Gaussian Quadrature
  - Adaptive Quadrature
  - Intégration numérique
tags:
  - type/concept
  - domain/computer-science
  - domain/mathematics
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Integral]]"
  - "[[Taylor Series]]"
  - "[[Floating-Point Arithmetic]]"
  - "[[Finite Difference]]"
related:
  - "[[Improper Integral]]"
  - "[[Multiple Integral]]"
  - "[[Monte Carlo Method]]"
  - "[[Probability Density Function]]"
  - "[[Expected Value]]"
  - "[[Posterior Distribution]]"
  - "[[Bayes' Theorem]]"
  - "[[Beta Distribution]]"
  - "[[Allele Frequency]]"
  - "[[Eigenvalues and Eigenvectors]]"
  - "[[Ordinary Differential Equation]]"
projects: []
sources:
  - "[[Calculus (OpenStax)]]"
  - "[[QUADPACK - A Subroutine Package for Automatic Integration (Piessens)]]"
  - "[[Virtanen 2020 - SciPy 1.0 - Fundamental Algorithms for Scientific Computing in Python]]"
  - "[[Bayesian Data Analysis (Gelman)]]"
---

# Numerical Integration

> [!abstract]
> Numerical integration (quadrature) replaces $\int_a^b f(x)\,dx$ by a weighted sum of values $f(x_i)$: fixed rules (trapezoid, Simpson) converge as a power of the spacing, Gaussian rules place the points to converge much faster, and adaptive routines such as SciPy's `quad` refine where an error estimate says it is needed.

## Definition

A **quadrature rule** approximates $\int_a^b f(x)\,dx \approx \sum_{i=1}^{n} w_i f(x_i)$ with **nodes** $x_i$ and **weights** $w_i$. **Newton-Cotes** rules use equally spaced nodes and integrate a piecewise polynomial through them: straight lines for the **trapezoidal rule**, parabolas for **Simpson's rule**; their errors are bounded by derivatives of $f$ and powers of the spacing.[^os2] **Gaussian quadrature** also chooses the nodes, and **adaptive** routines subdivide the interval where an estimated error is largest.[^quadpack]

## Why it matters

- **Bayesian computation in one or two dimensions.** The posterior of an allele frequency, a mutation rate or a dispersion parameter is likelihood times prior divided by the **evidence** $Z = \int L(\theta)\,\pi(\theta)\,d\theta$, and posterior means and probabilities are further integrals ([[Bayes' Theorem]], [[Posterior Distribution]]).[^gelman] With a non-conjugate prior there is no formula, and quadrature gives them to 10 digits (Worked example).
- **Probabilities from densities.** Tail probabilities, p-values and CDFs of densities without closed forms are integrals over infinite or semi-infinite ranges ([[Probability Density Function]], [[Improper Integral]]).
- **Areas from samples.** Drug exposure (AUC) and ROC areas are integrals of sampled curves, computed by the trapezoidal rule ([[Integral]] treats them and the curvature bias).
- **Knowing when not to.** Grids cost $m^d$ evaluations in $d$ dimensions: past three or four dimensions, posterior integrals go to [[Monte Carlo Method|Monte Carlo]] and MCMC.

## Core (L2)

![[trapezoid-versus-simpson-panels.svg]]

### Composite Newton-Cotes rules

Split $[a, b]$ into $n$ panels of width $h = (b - a)/n$, nodes $x_i = a + ih$.

- **Trapezoid**: $T_n = h\left[\frac{f(x_0)}{2} + f(x_1) + \dots + f(x_{n-1}) + \frac{f(x_n)}{2}\right]$, error at most $\frac{M_2(b - a)}{12}h^2$.[^os2]
- **Simpson** ($n$ even): $S_n = \frac{h}{3}\left[f(x_0) + 4f(x_1) + 2f(x_2) + 4f(x_3) + \dots + 4f(x_{n-1}) + f(x_n)\right]$, error at most $\frac{M_4(b - a)}{180}h^4$,[^os2]

with $M_k = \max|f^{(k)}|$ on $[a, b]$. Halving $h$ divides the error by about 4 (trapezoid, order 2) or 16 (Simpson, order 4), as the table below shows. Simpson integrates cubics exactly, because its error term involves $f^{(4)}$.

### Estimating the error without the answer

If $T_n \approx I + ch^2$, then $T_{2n} - T_n \approx -\frac34 ch^2 = -3(T_{2n} - I)$, so

$$I - T_{2n} \approx \frac{T_{2n} - T_n}{3}.$$

> [!tip] In plain words
> Doubling the number of slices divides the error by 4, so going from $T_n$ to $T_{2n}$ covers three quarters of the way. What is left is one third of that move. With $T_n = 10$ and $T_{2n} = 10.3$, the integral is about 10.4.

Computing a rule twice gives an error estimate for free (Richardson), and adding the estimate to $T_{2n}$ gives $\frac{4T_{2n} - T_n}{3}$, which is exactly Simpson's rule $S_{2n}$ (the code checks it). Every serious integrator reports an estimate built this way: two approximations of different accuracy, compared.

### Gaussian quadrature

With $n$ nodes free as well as $n$ weights, there are $2n$ parameters: they can be chosen to integrate every polynomial of degree up to $2n - 1$ exactly. On $[-1, 1]$ these are the **Gauss-Legendre** rules, whose nodes are the roots of the Legendre polynomial of degree $n$; other intervals follow by the change of variable $x = \frac{b - a}{2}t + \frac{a + b}{2}$.[^quadpack] For smooth integrands the error falls faster than any power of $1/n$: the 20th-degree polynomial below is integrated to machine precision by 16 nodes, where Simpson with 64 panels still errs by $4 \times 10^{-8}$. NumPy gives the nodes and weights (`np.polynomial.legendre.leggauss`).

### Adaptive quadrature: what `quad` does

```mermaid
flowchart TD
    A["interval [a, b], tolerances epsabs, epsrel"] --> B["on each subinterval: 21-point Gauss-Kronrod estimate<br/>and an error estimate from the embedded Gauss rule"]
    B --> C{"sum of error estimates <= max(epsabs, epsrel x abs(I))?"}
    C -- yes --> D["return I and the error estimate"]
    C -- no --> E["bisect the subinterval with the largest error<br/>(extrapolation accelerates convergence near singularities)"]
    E --> F{"subdivision limit reached?"}
    F -- no --> B
    F -- yes --> G["IntegrationWarning: result may be inaccurate"]
```

SciPy's `quad` calls QUADPACK, the Fortran library SciPy has wrapped since its predecessor Multipack.[^scipy] Its default routine for finite intervals (QAGS) combines globally adaptive subdivision with extrapolation and a 21-point Gauss-Kronrod rule on each subinterval (docstring printed below); a Kronrod rule extends a Gauss rule with extra nodes so that the pair yields both an estimate and an error estimate from shared evaluations.[^quadpack] Infinite ranges are mapped to finite ones first. `quad` returns the value **and** an error estimate; read both.

Its blind spot is the sampling itself: a feature narrower than the spacing of the first nodes is invisible. On $[0, 100]$, a peak of width 0.01 gives exactly 0 with a zero error estimate; splitting at the peak's centre still misses half of it, with an error estimate of $6 \times 10^{-14}$ (output below). Tell `quad` where the difficulty is (`points`, or split the interval so the peak sits inside a short subinterval), and integrate densities over their effective support.

## Advanced (L3)

- **When the trapezoid beats its bound.** The trapezoidal error expands in even powers of $h$ with coefficients proportional to differences of odd derivatives of $f$ at the two ends ($f'(b) - f'(a)$, $f'''(b) - f'''(a)$, ...: the Euler-Maclaurin formula). If those vanish, the error falls much faster than $h^2$: for a smooth periodic function over a full period, convergence is geometric (Exercise 4). This is why the trapezoidal rule is the method of choice for periodic integrands (circadian rhythms, angles) and why it does well on densities that are flat at the ends of their support.
- **Nodes as eigenvalues.** The Gauss-Legendre nodes are the eigenvalues of a symmetric tridiagonal matrix built from the three-term recurrence of Legendre polynomials, and the weights come from the first components of its eigenvectors (Exercise 5): computing a quadrature rule is a symmetric eigenvalue problem ([[Eigenvalues and Eigenvectors]], [[Numerical Linear Algebra]]).
- **Singularities.** An integrable singularity such as $1/\sqrt{x}$ at 0 slows every polynomial-based rule. The substitution $x = t^2$, $dx = 2t\,dt$ turns $\int_0^1 x^{-1/2}g(x)\,dx$ into $\int_0^1 2g(t^2)\,dt$, smooth; QAGS reaches the same accuracy by subdivision and extrapolation, at the price of more evaluations (231 below).
- **Several dimensions.** `dblquad`, `tplquad` and `nquad` nest one-dimensional adaptive rules ([[Multiple Integral]]); the cost multiplies per dimension. Beyond three or four dimensions, [[Monte Carlo Method|Monte Carlo]] error $\propto 1/\sqrt{N}$, independent of $d$, wins.
- **Integrals defined by dynamics.** When the integrand is the solution of an ODE, integrate the ODE system with the quantity as an extra state, $\dot Q = f(t, y)$, so the step control of the ODE solver covers it ([[Ordinary Differential Equation]]).

## Mathematical representation

- Rule: $Q_n[f] = \sum_{i=1}^n w_i f(x_i) \approx I[f] = \int_a^b f(x)\,dx$; error $E_n[f] = I[f] - Q_n[f]$.
- **Degree of exactness**: the largest $d$ with $E_n[p] = 0$ for every polynomial $p$ of degree $\le d$: 1 for the trapezoid, 3 for Simpson, $2n - 1$ for $n$-point Gauss.
- Composite bounds with $h = (b - a)/n$:[^os2]
$$|E^{T}_n| \le \frac{(b - a)M_2}{12}h^2, \qquad |E^{S}_n| \le \frac{(b - a)M_4}{180}h^4.$$
  > [!tip] In plain words
  > These are ceilings, not the errors themselves. Halving the slice width $h$ divides the trapezoid ceiling by 4 and the Simpson ceiling by 16. $M_2$ and $M_4$ bound the second and fourth derivatives: the more the curve bends and wiggles, the higher the ceiling.
- **Richardson**: if $Q(h) = I + ch^p + O(h^{p+2})$, then $\frac{2^p Q(h/2) - Q(h)}{2^p - 1} = I + O(h^{p+2})$ and $I - Q(h/2) \approx \frac{Q(h/2) - Q(h)}{2^p - 1}$; $p = 2$ applied to $T$ gives Simpson.
- **Bayes**: $Z = \int_0^1 L(p)\,\pi(p)\,dp$, $\ E[p \mid \text{data}] = \frac{1}{Z}\int_0^1 p\,L(p)\,\pi(p)\,dp$.[^gelman]

## Computational representation

The three rules by hand on $\int_0^{0.5} p^7(1 - p)^{13}\,dp$ (an unnormalized binomial posterior mass, 7 alternative reads of 20, flat prior), whose exact value is an incomplete Beta function:

```python
import math
import numpy as np
from scipy.special import beta, betainc          # reference value only

f = lambda p: p**7 * (1 - p)**13                  # binomial likelihood, 7 of 20 reads, flat prior
a, b = 0.0, 0.5                                   # unnormalized posterior mass of p < 0.5
exact = betainc(8, 14, b) * beta(8, 14)           # regularized incomplete beta times B(8, 14)

def trapezoid(f, a, b, n):
    h = (b - a) / n
    return h * (f(a) / 2 + sum(f(a + i * h) for i in range(1, n)) + f(b) / 2)

def simpson(f, a, b, n):                          # n even: parabolas through pairs of panels
    h = (b - a) / n
    odd = sum(f(a + i * h) for i in range(1, n, 2))
    even = sum(f(a + i * h) for i in range(2, n, 2))
    return h / 3 * (f(a) + 4 * odd + 2 * even + f(b))

def gauss_legendre(f, a, b, n):
    x, w = np.polynomial.legendre.leggauss(n)     # nodes and weights on [-1, 1]
    return (b - a) / 2 * sum(wi * f((b - a) / 2 * xi + (a + b) / 2) for xi, wi in zip(x, w))

print(f"exact {exact:.10e}")
print(" n   trapezoid   Simpson     Gauss-Legendre   (relative errors)")
for n in (4, 8, 16, 32, 64):
    errs = [abs(rule(f, a, b, n) - exact) / exact for rule in (trapezoid, simpson, gauss_legendre)]
    print(f"{n:3d}  " + "  ".join(f"{e:9.1e}" for e in errs))

T8, T16 = trapezoid(f, a, b, 8), trapezoid(f, a, b, 16)
print(f"Richardson estimate of I - T16: {(T16 - T8) / 3:.4e}, true I - T16: {exact - T16:.4e}")
print(f"(4 T16 - T8) / 3 = {(4 * T16 - T8) / 3:.12e}, Simpson n=16 = {simpson(f, a, b, 16):.12e}")
```

```text
exact 5.5615536041e-07
 n   trapezoid   Simpson     Gauss-Legendre   (relative errors)
  4    2.8e-02    7.8e-03    3.3e-04
  8    6.7e-03    2.2e-04    3.7e-07
 16    1.7e-03    9.3e-06    0.0e+00
 32    4.2e-04    6.0e-07    1.9e-16
 64    1.0e-04    3.7e-08    1.1e-15
Richardson estimate of I - T16: 9.3781e-10, true I - T16: 9.3265e-10
(4 T16 - T8) / 3 = 5.561605140470e-07, Simpson n=16 = 5.561605140470e-07
```

Trapezoid errors fall 4-fold per doubling, Simpson's about 16-fold once $h$ resolves the curve; Gauss-Legendre is exact from 11 nodes on (degree $20 \le 2 \times 11 - 1$). The Richardson estimate predicts the trapezoid's error within 1 %. `quad` on three classic cases, and its blind spot:

```python
import math
import numpy as np
from scipy.integrate import quad

doc = " ".join(quad.__doc__.split())
i = doc.find("qagse is"); print(doc[i:doc.find("subinterval.", i) + 12])

# 1. A density on an infinite range: upper tail of the standard normal
tail, err = quad(lambda x: math.exp(-x * x / 2) / math.sqrt(2 * math.pi), 3, np.inf)
print(f"P(Z > 3) = {tail:.12f} (error estimate {err:.1e}), erfc formula {0.5 * math.erfc(3 / math.sqrt(2)):.12f}")
# 2. An integrable singularity at 0: exact value 2
val, err, info = quad(lambda x: 1 / math.sqrt(x), 0, 1, full_output=True)
print(f"int 1/sqrt(x) = {val:.12f} (error estimate {err:.1e}, {info['neval']} evaluations)")
# 3. A narrow peak on a wide interval is missed, unless its location is given
peak = lambda x: math.exp(-((x - 7.3) / 0.01) ** 2)            # exact integral 0.01 sqrt(pi)
print(f"exact          {0.01 * math.sqrt(math.pi):.6e}")
for pts in (None, [7.3], [7.25, 7.35]):
    val, err = quad(peak, 0, 100, points=pts)
    print(f"points={str(pts):12s} {val:.6e} (error estimate {err:.1e})")
```

```text
qagse is an integrator based on globally adaptive interval subdivision in connection with extrapolation, which will eliminate the effects of integrand singularities of several types. The integration is performed using a 21-point Gauss-Kronrod quadrature within each subinterval.
P(Z > 3) = 0.001349898032 (error estimate 3.8e-11), erfc formula 0.001349898032
int 1/sqrt(x) = 2.000000000000 (error estimate 5.8e-15, 231 evaluations)
exact          1.772454e-02
points=None         0.000000e+00 (error estimate 0.0e+00)
points=[7.3]        8.862269e-03 (error estimate 5.8e-14)
points=[7.25, 7.35] 1.772454e-02 (error estimate 9.0e-09)
```

## Worked example

> [!example] Evidence and posterior mean of an allele frequency with a non-conjugate prior (invented data)
> 7 alternative reads out of 20 at a site; prior: $\operatorname{logit}(p) \sim \mathcal N(-2, 1.5^2)$, favouring low frequencies. The posterior is $L(p)\pi(p)/Z$; no Beta formula applies, so $Z$ and $E[p \mid \text{data}]$ are computed by quadrature and cross-checked.
>
> ```python
> import math
> import numpy as np
> from scipy.integrate import quad, simpson
>
> k, n = 7, 20                                        # invented: 7 alternative reads out of 20
> def prior(p):                                       # logit-normal prior, logit(p) ~ N(-2, 1.5^2)
>     z = math.log(p / (1 - p))
>     return math.exp(-0.5 * ((z + 2) / 1.5) ** 2) / (1.5 * math.sqrt(2 * math.pi) * p * (1 - p))
> lik = lambda p: math.comb(n, k) * p**k * (1 - p) ** (n - k)
> post = lambda p: lik(p) * prior(p)
>
> Z, errZ, info = quad(post, 0, 1, full_output=True)
> m, errm = quad(lambda p: p * post(p), 0, 1)
> print(f"evidence Z = {Z:.10e} (error estimate {errZ:.1e}, {info['neval']} evaluations)")
> print(f"posterior mean = {m / Z:.6f}, maximum-likelihood estimate = {k / n}")
>
> grid = np.linspace(1e-9, 1 - 1e-9, 201)
> print(f"Simpson on 201 points: Z = {simpson([post(p) for p in grid], x=grid):.10e}")
> for npts in (5, 10, 20):
>     x, w = np.polynomial.legendre.leggauss(npts)
>     G = 0.5 * sum(wi * post(0.5 * xi + 0.5) for xi, wi in zip(x, w))
>     print(f"Gauss-Legendre {npts:2d} nodes: Z = {G:.10e}, relative difference {abs(G - Z) / Z:.1e}")
> ```
>
> ```text
> evidence Z = 3.8560694586e-02 (error estimate 5.4e-10, 63 evaluations)
> posterior mean = 0.322853, maximum-likelihood estimate = 0.35
> Simpson on 201 points: Z = 3.8560694586e-02
> Gauss-Legendre  5 nodes: Z = 3.6994171743e-02, relative difference 4.1e-02
> Gauss-Legendre 10 nodes: Z = 3.8560356612e-02, relative difference 8.8e-06
> Gauss-Legendre 20 nodes: Z = 3.8560694591e-02, relative difference 1.4e-10
> ```
>
> 1. **`quad`** needs 63 evaluations for an error estimate of $5 \times 10^{-10}$ ($10^{-8}$ relative).
> 2. **Two independent checks agree**: Simpson on 201 points (the prior's $\log$ is undefined at 0 and 1, so the grid stops $10^{-9}$ short; the integrand vanishes there) and Gauss-Legendre, whose agreement improves from 4 % to $10^{-10}$ between 5 and 20 nodes.
> 3. **Interpretation**: the prior pulls the estimate from $7/20 = 0.35$ to a posterior mean of $0.323$; $Z$ is the marginal likelihood a Bayesian model comparison would use.[^gelman]
> 4. **Lesson**: never trust one quadrature result; a second method or a refined grid that agrees is the cheapest validation.

## Common misconceptions

> [!warning] "Simpson is always more accurate than the trapezoid"
> Only once the step resolves the integrand, and not for periodic functions over a period or integrands flat at both ends, where the trapezoid converges geometrically (Exercise 4). Orders describe the limit $h \to 0$, not every finite grid.

> [!warning] "`quad`'s error estimate is a guarantee"
> It is an estimate from the points the routine looked at. A narrow peak between them gives a confident wrong answer: 0, or half the value with an estimated error of $10^{-13}$, in the output above. Look at the integrand, give `points`, and cross-check.

> [!warning] "More points always help"
> In floating point, summing millions of terms accumulates rounding, and for oscillating or cancelling integrands the result can get worse. An adaptive routine with a sensible tolerance beats brute force ([[Rounding Error]]).

## Exercises

> [!question] Exercise 1 (L2)
> Using the error bounds, how many panels do the trapezoidal and Simpson rules need to integrate $e^{-x^2}$ over $[0, 1]$ with error below $10^{-8}$? ($M_2 = 2$, $M_4 = 12$, both at $x = 0$.)

> [!success]- Solution
> Trapezoid: $\frac{2}{12n^2} \le 10^{-8}$ gives $n \ge \sqrt{2/(1.2 \times 10^{-7})} = 4082.5$, so 4083 panels. Simpson: $\frac{12}{180n^4} \le 10^{-8}$ gives $n \ge 50.8$, so 52 (even). The bounds are worst cases; a Gauss rule with about ten nodes does as well for so smooth an integrand.

> [!question] Exercise 2 (L2)
> Show that $\frac{4T_{2n} - T_n}{3} = S_{2n}$ on a single pair of panels ($n = 1$), and explain why Simpson's rule is exact for cubics.

> [!success]- Solution
> With $h = (b - a)/2$ and values $f_0, f_1, f_2$: $T_1 = h(f_0 + f_2)$ (one panel of width $2h$) and $T_2 = \frac{h}{2}(f_0 + 2f_1 + f_2)$. Then $\frac{4T_2 - T_1}{3} = \frac{h}{3}(2f_0 + 4f_1 + 2f_2 - f_0 - f_2) = \frac{h}{3}(f_0 + 4f_1 + f_2) = S_2$. Exactness: the rule integrates the parabola through the three points exactly; the cubic $(x - m)^3$ centred at the midpoint $m$ is odd about $m$, so both its integral and its Simpson sum are 0; every cubic is a parabola plus a multiple of it.

> [!question] Exercise 3 (L2, Python)
> Continuing the Worked example, compute the posterior probability that the allele frequency exceeds 0.5.

> [!success]- Solution
> ```python
> upper, err_u = quad(post, 0.5, 1)
> print(f"P(p > 0.5 | data) = {upper / Z:.6f} (error estimate {err_u / Z:.1e})")
> ```
>
> ```text
> P(p > 0.5 | data) = 0.043221 (error estimate 1.1e-15)
> ```
>
> 4.3 %: the data alone (MLE 0.35) and the low-frequency prior make a frequency above one half unlikely but not negligible, a statement a point estimate cannot make.

> [!question] Exercise 4 (L3, Python)
> Apply the trapezoidal rule with $n = 4, 8, 16$ to $\int_0^{2\pi} e^{\cos t}\,dt = 2\pi I_0(1)$ and to $\int_0^1 p^7(1 - p)^{13}\,dp = B(8, 14)$. Compare with the $h^2$ rate and explain.

> [!success]- Solution
> ```python
> import math
> from scipy.special import i0
>
> def trapezoid(f, a, b, n):
>     h = (b - a) / n
>     return h * (f(a) / 2 + sum(f(a + i * h) for i in range(1, n)) + f(b) / 2)
> periodic = lambda t: math.exp(math.cos(t))                    # smooth and 2 pi-periodic
> flat_ends = lambda p: p**7 * (1 - p)**13                      # derivatives up to order 6 vanish at 0 and 1
> ref = {"periodic": 2 * math.pi * i0(1.0), "flat_ends": math.factorial(7) * math.factorial(13) / math.factorial(21)}
> for n in (4, 8, 16):
>     e1 = abs(trapezoid(periodic, 0, 2 * math.pi, n) - ref["periodic"]) / ref["periodic"]
>     e2 = abs(trapezoid(flat_ends, 0, 1, n) - ref["flat_ends"]) / ref["flat_ends"]
>     print(f"n = {n:2d}: periodic {e1:.1e}   flat ends {e2:.1e}")
> ```
>
> ```text
> n =  4: periodic 4.3e-03   flat ends 2.1e-02
> n =  8: periodic 1.6e-07   flat ends 1.8e-04
> n = 16: periodic 2.2e-16   flat ends 7.9e-07
> ```
>
> An $h^2$ rule should gain a factor 4 per doubling; here the periodic case gains $10^4$ then reaches machine precision, the flat-ended one gains about 100 then 230. In the Euler-Maclaurin expansion every term involves $f^{(2j-1)}(b) - f^{(2j-1)}(a)$: all vanish for a periodic function over a period, and the first three vanish for $p^7(1-p)^{13}$ on $[0, 1]$. On $[0, 0.5]$ (Computational representation) the right end is not flat and the ordinary $h^2$ rate returns.

> [!question] Exercise 5 (L3, Python)
> Build the $5 \times 5$ symmetric tridiagonal matrix with zero diagonal and off-diagonal entries $\beta_j = j/\sqrt{4j^2 - 1}$, and compare its eigenvalues, and twice the squared first components of its eigenvectors, with `leggauss(5)`.

> [!success]- Solution
> ```python
> import math
> import numpy as np
>
> m = 5
> beta = [j / math.sqrt(4 * j * j - 1) for j in range(1, m)]   # from the Legendre three-term recurrence
> J = np.diag(beta, 1) + np.diag(beta, -1)
> nodes, vecs = np.linalg.eigh(J)
> weights = 2 * vecs[0, :] ** 2
> x, w = np.polynomial.legendre.leggauss(m)
> print(np.round(nodes, 12), np.allclose(nodes, x), np.allclose(weights, w))
> ```
>
> ```text
> [-0.90617985 -0.53846931  0.          0.53846931  0.90617985] True True
> ```
>
> The eigenvalues are the 5 Gauss-Legendre nodes and the weights match: the recurrence $(j + 1)P_{j+1} = (2j + 1)xP_j - jP_{j-1}$, written for normalized polynomials, says that $x$ times the vector of polynomial values is this tridiagonal matrix times the same vector, up to a term that vanishes exactly at the roots of $P_m$. Gauss rules of any order are therefore one call to a symmetric eigensolver away.

## Mastery checklist

- [ ] 1 Recognized: I can write the trapezoidal and Simpson rules and state their orders and degrees of exactness.
- [ ] 2 Understood: I can explain Richardson error estimation, why Gaussian rules reach degree $2n - 1$, and what `quad`'s error estimate can and cannot see.
- [ ] 3 Practiced: I implemented the three rules, measured their convergence, and choose `quad` options (`points`, infinite limits) deliberately.
- [ ] 4 Applied: I computed a posterior normalizing constant, mean or tail probability for a real one-parameter model and validated it with a second method.
- [ ] 5 Explained: I can teach why the trapezoid wins on periodic integrands, how singularities and narrow peaks defeat quadrature, and when to switch to Monte Carlo.

## References

[^os2]: [[Calculus (OpenStax)]], Volume 2, techniques of integration (numerical integration: midpoint, trapezoidal and Simpson's rules and their error bounds).
[^quadpack]: [[QUADPACK - A Subroutine Package for Automatic Integration (Piessens)]], Springer (1983): Gauss and Gauss-Kronrod quadrature rules and the globally adaptive integrators (QAG with 6 Gauss-Kronrod pairs, variants for singularities and infinite intervals).
[^scipy]: [[Virtanen 2020 - SciPy 1.0 - Fundamental Algorithms for Scientific Computing in Python]], *Nature Methods* 17:261-272: SciPy's integration module and the Multipack history wrapping QUADPACK.
[^gelman]: [[Bayesian Data Analysis (Gelman)]]: the posterior as likelihood times prior over the marginal likelihood, and posterior summaries as integrals.
