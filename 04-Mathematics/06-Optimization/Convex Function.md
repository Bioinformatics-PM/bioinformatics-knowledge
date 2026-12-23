---
aliases:
  - Convexity
  - Convex
  - Concave Function
  - Strictly Convex Function
  - Fonction convexe
tags:
  - type/concept
  - domain/mathematics
  - domain/statistics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Optimization Problem]]"
  - "[[Extremum]]"
  - "[[Gradient]]"
  - "[[Hessian Matrix]]"
related:
  - "[[Convex Optimization]]"
  - "[[Gradient Descent]]"
  - "[[Newton's Method]]"
  - "[[Positive Definite Matrix]]"
  - "[[Logistic Regression]]"
  - "[[Generalized Linear Model]]"
  - "[[Least Squares]]"
  - "[[Maximum Likelihood Estimation]]"
  - "[[Lasso]]"
projects: []
sources:
  - "[[Convex Optimization (Boyd)]]"
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[MIT 18.650 - Statistics for Applications]]"
  - "[[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]]"
---

# Convex Function

> [!abstract]
> A function is convex when the straight segment between any two points of its graph never passes below the graph; for such a bowl-shaped function every local minimum is a global minimum, which is why fitting least squares, logistic regression and most generalized linear models is reliable.

## Definition

A function $f : C \to \mathbb{R}$ on a convex set $C \subseteq \mathbb{R}^n$ (one that contains the segment between any two of its points) is **convex** if[^boyd-theory]

$$f(\theta\mathbf{x} + (1 - \theta)\mathbf{y}) \le \theta f(\mathbf{x}) + (1 - \theta) f(\mathbf{y}) \qquad \text{for all } \mathbf{x}, \mathbf{y} \in C,\ \theta \in [0, 1].$$

> [!tip] In plain words
> Pick two points on the curve and join them with a tight string: the curve never passes above it, like a bowl. The number $\theta$ slides along the string: at $\theta = 0.5$, the height at the midpoint is at most the average of the two heights.

It is **strictly convex** if the inequality is strict whenever $\mathbf{x} \ne \mathbf{y}$ and $0 < \theta < 1$, and **concave** if $-f$ is convex. A log-likelihood that is concave has a negative log-likelihood that is convex: the two statements are the same.

## Why it matters

- **Reliable fitting.** The negative log-likelihoods of least squares, logistic regression and Poisson regression are convex in the coefficients, so any local method ([[Gradient Descent]], [[Newton's Method]]) that converges reaches the global optimum, from any start ([[Logistic Regression]], [[Generalized Linear Model]]).[^boyd-theory][^18650]
- **RNA-seq models.** DESeq2 fits a negative binomial GLM with a log link for every gene.[^love] For a fixed dispersion, that log-likelihood is concave in the coefficients (Exercise 5), so each per-gene fit has a single optimum.
- **Knowing when to worry.** Neural networks, mixture models and likelihoods over tree topologies are not convex: results depend on the start, and restarts or ensembles are part of the method ([[Optimization Problem#Advanced (L3)]]).
- **Regularization.** Adding a ridge penalty to a convex loss makes it strictly convex, which restores a unique solution when there are more genes than samples (Exercise 6); the lasso keeps convexity while selecting genes ([[Lasso]]).[^isl]

## Core (L2)

### Three equivalent tests

![[convex-function-chord-tangent.svg]]

1. **Chord test (definition).** Every chord lies on or above the graph. To disprove convexity, one violating chord suffices: in the figure, the chord between the two local minima of $x^4 - 4x^2 + x$ passes below the bump.
2. **Tangent test (first order).** For differentiable $f$ on a convex domain, $f$ is convex iff the graph lies above all its tangents:[^boyd-theory]
$$f(\mathbf{y}) \ge f(\mathbf{x}) + \nabla f(\mathbf{x})^\top(\mathbf{y} - \mathbf{x}) \quad \text{for all } \mathbf{x}, \mathbf{y}.$$
Read at a point where $\nabla f(\mathbf{x}^*) = \mathbf{0}$: $f(\mathbf{y}) \ge f(\mathbf{x}^*)$ for every $\mathbf{y}$. A critical point of a convex function is a global minimum.
   > [!tip] In plain words
   > Lay a ruler along the curve so that it touches at one point $\mathbf{x}$ with the same slope. A bowl never dips below that ruler. So the height and slope measured at a single place give a floor for the whole function.
3. **Curvature test (second order).** For twice-differentiable $f$ on an open convex domain, $f$ is convex iff its [[Hessian Matrix]] is positive semidefinite everywhere; in one variable, $f''(x) \ge 0$.[^boyd-theory] A Hessian that is positive definite everywhere ($f'' > 0$) gives strict convexity (the converse fails: $x^4$ is strictly convex with $f''(0) = 0$).

### A catalogue to recognize

| Function | Domain | Convex? | Why |
|---|---|---|---|
| $ax + b$ | $\mathbb{R}$ | convex and concave | $f'' = 0$ |
| $x^2$, $\lVert\mathbf{x}\rVert^2$ | $\mathbb{R}^n$ | strictly convex | $f'' = 2$, Hessian $2I$ |
| $\lvert x\rvert$, any norm | $\mathbb{R}^n$ | convex, not differentiable at 0 | triangle inequality |
| $e^{x}$ | $\mathbb{R}$ | strictly convex | $f'' = e^x > 0$ |
| $-\ln x$, $x\ln x$ | $x > 0$ | strictly convex | $f'' = 1/x^2$, $1/x$ |
| $\ln(1 + e^{z})$ | $\mathbb{R}$ | strictly convex | $f'' = \sigma(z)(1 - \sigma(z)) > 0$ |
| $x^3$ | $\mathbb{R}$ | no | $f'' = 6x < 0$ for $x < 0$ |
| $\sqrt{\lvert x\rvert}$ | $\mathbb{R}$ | no, despite a unique minimum | the chord from 1 to 2 lies below the graph |

All of these are standard examples.[^boyd-theory] Here $\sigma(z) = 1/(1 + e^{-z})$ is the logistic function.

### Building convex functions

Convexity is preserved by **non-negative sums** ($\sum_i w_i f_i$ with $w_i \ge 0$), by **composition with an affine map** ($\mathbf{x} \mapsto f(A\mathbf{x} + \mathbf{b})$), and by **pointwise maximum**.[^boyd-theory] This is how one proves convexity in practice, without computing a Hessian:

- squared error: $(y_i - \mathbf{x}_i^\top\boldsymbol\beta)^2$ is the convex $u^2$ composed with an affine function of $\boldsymbol\beta$; the sum over samples is convex ([[Least Squares]]);
- logistic regression: with $\eta_i = \mathbf{x}_i^\top\boldsymbol\beta$ and $y_i \in \{0, 1\}$, the negative log-likelihood of one sample is $\ln(1 + e^{\eta_i}) - y_i\eta_i$, a convex function of $\eta_i$ (catalogue) plus a linear one; composed with the affine $\boldsymbol\beta \mapsto \eta_i$ and summed, the total is convex.

### Why local means global

Let $\mathbf{x}$ be a local minimum of a convex $f$ on a convex set $C$, and suppose some $\mathbf{y} \in C$ had $f(\mathbf{y}) < f(\mathbf{x})$. For small $\theta > 0$, the point $\mathbf{z} = (1 - \theta)\mathbf{x} + \theta\mathbf{y}$ is in $C$ and as close to $\mathbf{x}$ as we like, and $f(\mathbf{z}) \le (1 - \theta)f(\mathbf{x}) + \theta f(\mathbf{y}) < f(\mathbf{x})$, contradicting local minimality.[^boyd-theory] Two more consequences of the same inequality: the set of minimizers is convex (an interval, a plane, a single point), and a strictly convex function has at most one minimizer.

## Advanced (L3)

### Generalized linear models

A GLM with a **canonical link** has a log-likelihood of the form $\ell(\boldsymbol\beta) = \sum_i [y_i\eta_i - b(\eta_i)]/\phi + \text{const}$, with $\eta_i = \mathbf{x}_i^\top\boldsymbol\beta$ and $b''(\eta) = \operatorname{Var}(Y)/\phi > 0$.[^18650] The negative log-likelihood is a sum of convex functions of affine maps, hence convex, with Hessian $X^\top WX/\phi$, $W = \operatorname{diag}(b''(\eta_i))$: positive semidefinite, independent of $\mathbf{y}$. Logistic ($b = \ln(1 + e^\eta)$) and Poisson ($b = e^\eta$) regression are the two cases met daily. Non-canonical links are not covered by this argument, but some, like the negative binomial with log link at fixed dispersion, are still concave (Exercise 5). Jointly in the coefficients and the dispersion, this argument gives no guarantee; DESeq2 estimates the dispersions with their own shrinkage procedure and fits the coefficients given them.[^love]

### Convex but not uniquely solved

Convexity gives "every local minimum is global", not "there is exactly one minimum", nor "a minimum exists".

- **Flat directions.** With more genes than samples ($p > n$), $X$ has a null space: moving $\boldsymbol\beta$ along it does not change any $\eta_i$, so the loss is constant along a whole affine subspace of minimizers (Exercise 6). The ridge penalty $\frac\lambda2\lVert\boldsymbol\beta\rVert^2$ adds $\lambda I$ to the Hessian and makes the problem strictly (in fact strongly) convex.[^isl]
- **No minimizer.** If the classes are perfectly separated, the logistic loss is convex but decreases forever along the separating direction ([[Gradient Descent#Limitations]]).

### Strong convexity and speed

$f$ is **$m$-strongly convex** if $\nabla^2 f \succeq mI$ with $m > 0$. Together with an upper bound $\nabla^2 f \preceq MI$, the ratio $M/m$ (the [[Condition Number]] of the problem) controls how fast gradient descent converges ([[Gradient Descent#Mathematical formulation]]).[^boyd-alg] Convexity thus decides *whether* a local method finds the optimum; conditioning decides *how fast*.

### Jensen's inequality

For convex $f$ and a random vector $X$, $f(\mathbb{E}[X]) \le \mathbb{E}[f(X)]$: the chord inequality extended from two points to any distribution.[^boyd-theory] With $f = -\ln$ it yields the non-negativity of the [[Kullback-Leibler Divergence]] and the lower bound that drives the [[Expectation-Maximization Algorithm]].

## Mathematical representation

- Definition: $f(\theta\mathbf{x} + (1 - \theta)\mathbf{y}) \le \theta f(\mathbf{x}) + (1 - \theta)f(\mathbf{y})$, $\theta \in [0, 1]$; equivalently the **epigraph** $\{(\mathbf{x}, t) : f(\mathbf{x}) \le t\}$ is a convex set.[^boyd-theory]
- First order: $f(\mathbf{y}) \ge f(\mathbf{x}) + \nabla f(\mathbf{x})^\top(\mathbf{y} - \mathbf{x})$. Second order: $\nabla^2 f(\mathbf{x}) \succeq 0$ for all $\mathbf{x}$.
- Strong convexity: $\nabla^2 f \succeq mI$, $m > 0$, equivalently $f(\mathbf{y}) \ge f(\mathbf{x}) + \nabla f(\mathbf{x})^\top(\mathbf{y} - \mathbf{x}) + \frac m2\lVert\mathbf{y} - \mathbf{x}\rVert^2$.
- Convex **problem**: minimize a convex $f_0$ subject to convex $f_i \le 0$ and affine $h_j = 0$; its feasible set is convex and its local optima are global ([[Optimization Problem]], [[Convex Optimization]]).
- Logistic regression: $\nabla^2(-\ell) = X^\top WX$ with $W = \operatorname{diag}(p_i(1 - p_i))$, and $\mathbf{v}^\top X^\top WX\mathbf{v} = \sum_i p_i(1 - p_i)(\mathbf{x}_i^\top\mathbf{v})^2 \ge 0$.

## Computational representation

A random search for a violating chord can disprove convexity (a positive gap) but never prove it; analytic arguments prove it. The logistic fit then reaches the same optimum from every start, and its Hessian has non-negative eigenvalues everywhere:

```python
import math
import random

import numpy as np
from scipy.optimize import minimize

def chord_gap(f, lo, hi, trials=20000, seed=1):
    """Largest f(t x + (1 - t) y) - [t f(x) + (1 - t) f(y)] over random x, y, t; > 0 disproves convexity."""
    rng = random.Random(seed)
    worst = -math.inf
    for _ in range(trials):
        x, y, t = rng.uniform(lo, hi), rng.uniform(lo, hi), rng.random()
        worst = max(worst, f(t * x + (1 - t) * y) - (t * f(x) + (1 - t) * f(y)))
    return worst

def softplus(z: float) -> float:
    """ln(1 + e^z) without overflow: the logistic loss of a sample with y = 0 and score z."""
    return max(z, 0.0) + math.log1p(math.exp(-abs(z)))

tests = {
    "x^2": (lambda x: x * x, -3, 3),
    "x^4 - 4x^2 + x": (lambda x: x**4 - 4 * x**2 + x, -2.2, 2.2),
    "ln(1 + e^z)": (softplus, -10, 10),
    "x ln x": (lambda x: x * math.log(x), 0.01, 5),
    "sqrt(|x|)": (lambda x: math.sqrt(abs(x)), -3, 3),
}
for name, (f, lo, hi) in tests.items():
    print(f"{name:16s} largest chord gap = {chord_gap(f, lo, hi):+.3g}")

# Logistic regression on invented data: one standardized gene, tumor (1) versus normal (0)
x = np.array([-1.5, -1.0, -0.5, 0.0, 0.3, 0.8, 1.2, 2.0])
y = np.array([0, 0, 1, 0, 1, 0, 1, 1])
X = np.column_stack([np.ones_like(x), x])

def nll(beta):
    eta = X @ beta
    return np.sum(np.logaddexp(0.0, eta) - y * eta)       # sum of ln(1 + e^eta) - y * eta

rng = np.random.default_rng(0)
for start in rng.normal(0.0, 5.0, size=(4, 2)):
    fit = minimize(nll, start, method="BFGS", options={"gtol": 1e-8})
    print(np.round(start, 2), "->", np.round(fit.x, 4), round(fit.fun, 4))

# The Hessian X^T W X is positive semidefinite at every beta
for beta in rng.normal(0.0, 3.0, size=(3, 2)):
    p = 1 / (1 + np.exp(-X @ beta))
    H = X.T @ (X * (p * (1 - p))[:, None])
    print(np.round(beta, 2), "Hessian eigenvalues", np.round(np.linalg.eigvalsh(H), 4))
```

```text
x^2              largest chord gap = -2.51e-12
x^4 - 4x^2 + x   largest chord gap = +3.98
ln(1 + e^z)      largest chord gap = -1.78e-15
x ln x           largest chord gap = -1.82e-13
sqrt(|x|)        largest chord gap = +0.384
[ 0.63 -0.66] -> [-0.1932  1.2783] 4.2322
[3.2  0.52] -> [-0.1932  1.2783] 4.2322
[-2.68  1.81] -> [-0.1932  1.2783] 4.2322
[6.52 4.74] -> [-0.1932  1.2783] 4.2322
[-2.11 -3.8 ] Hessian eigenvalues [0.0915 0.7153]
[-1.87  0.12] Hessian eigenvalues [0.7828 1.3453]
[-6.98 -0.66] Hessian eigenvalues [0.0046 0.0137]
```

The convex functions never show a positive gap (the tiny negative values are rounding); $x^4 - 4x^2 + x$ and $\sqrt{\lvert x\rvert}$ do. Four very different starts give the same coefficients, as the theory promises. The last Hessian is nearly singular: far from the optimum, where $p_i(1 - p_i) \approx 0$, the loss is almost flat, which slows gradient methods without breaking convexity.

## Worked example

> [!example] Poisson regression of read counts is convex
> Read counts $y_i$ of a gene in samples $i = 1, \dots, n$ are modeled as Poisson with mean $\mu_i = s_i e^{\mathbf{x}_i^\top\boldsymbol\beta}$, where $s_i$ is the sample's size factor and $\mathbf{x}_i$ its design row ([[Generalized Linear Model]]).
>
> 1. **Negative log-likelihood**: $-\ell(\boldsymbol\beta) = \sum_i [\mu_i - y_i\ln\mu_i + \ln y_i!]$. With $\eta_i = \ln s_i + \mathbf{x}_i^\top\boldsymbol\beta$, one term is $e^{\eta_i} - y_i\eta_i + \text{const}$.
> 2. **One variable**: $g(\eta) = e^\eta - y\eta$ has $g''(\eta) = e^\eta > 0$: strictly convex.
> 3. **Affine composition**: $\boldsymbol\beta \mapsto \eta_i$ is affine (the offset $\ln s_i$ is a constant), so each term is convex in $\boldsymbol\beta$; the sum is convex.
> 4. **Hessian**: $\nabla^2(-\ell) = X^\top\operatorname{diag}(\mu_i)X \succeq 0$, positive definite when $X$ has full column rank (all $\mu_i > 0$).
> 5. **Consequence**: any critical point is the global maximum likelihood estimate, unique when $X$ has full rank. A caveat remains: if a group has only zero counts, the estimate of its log fold change runs to $-\infty$ (no minimizer), a real case for a gene silent in one condition.

## Common misconceptions

> [!warning] "A function with a single minimum is convex"
> $\sqrt{\lvert x\rvert}$ has a unique minimum at 0 and is not convex: the chord from $x = 1$ to $x = 2$ passes below the graph (the code finds a gap of $+0.38$). Such functions are unimodal (quasiconvex), and descent methods on them have weaker guarantees.

> [!warning] "Convex in each parameter separately means convex"
> $f(x, y) = xy$ is linear, hence convex, in $x$ for fixed $y$ and in $y$ for fixed $x$, but its Hessian $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ has eigenvalues $\pm 1$: a saddle, not a bowl. Matrix factorizations (NMF, low-rank models of expression matrices) have exactly this structure, and their fits depend on the start.

> [!warning] "A positive definite Hessian at the optimum proves convexity"
> It proves a strict local minimum only ([[Hessian Matrix]]). The toy objective $x^4 - 4x^2 + x$ has $f'' > 0$ at both of its local minima and is not convex. Convexity is a property of the whole domain.

> [!warning] "A concave log-likelihood means a concave likelihood"
> A concave $\ell = \ln L$ makes $L$ log-concave, which is weaker. The binomial likelihood $p^k(1 - p)^{n - k}$ is log-concave but not concave in general. What optimizers need is the log version, which is the one they use.

## Exercises

> [!question] Exercise 1 (L2)
> Which of these are convex on the given domain? $e^{2x}$ on $\mathbb{R}$; $x^3$ on $\mathbb{R}$; $x^3$ on $[0, \infty)$; $\ln x$ on $x > 0$; $\lvert x - 3\rvert$ on $\mathbb{R}$; $\max(x, x^2)$ on $\mathbb{R}$.

> [!success]- Solution
> $e^{2x}$: $f'' = 4e^{2x} > 0$, strictly convex. $x^3$ on $\mathbb{R}$: $f'' = 6x$ changes sign, not convex; on $[0, \infty)$, $f'' \ge 0$, convex. $\ln x$: $f'' = -1/x^2 < 0$, concave (so $-\ln x$ is convex). $\lvert x - 3\rvert$: a norm composed with an affine map, convex. $\max(x, x^2)$: pointwise maximum of two convex functions, convex.

> [!question] Exercise 2 (L2)
> Prove from the definition that $f(x) = x^2$ is convex, by showing that $\theta x^2 + (1 - \theta)y^2 - (\theta x + (1 - \theta)y)^2 = \theta(1 - \theta)(x - y)^2$.

> [!success]- Solution
> Expand: $(\theta x + (1 - \theta)y)^2 = \theta^2x^2 + 2\theta(1 - \theta)xy + (1 - \theta)^2y^2$. Subtract from $\theta x^2 + (1 - \theta)y^2$: $\theta(1 - \theta)x^2 - 2\theta(1 - \theta)xy + (1 - \theta)\theta y^2 = \theta(1 - \theta)(x - y)^2 \ge 0$ for $\theta \in [0, 1]$. The gap is zero only if $x = y$ or $\theta \in \{0, 1\}$: $x^2$ is strictly convex.

> [!question] Exercise 3 (L2)
> Show that $f(x, y) = x^2 + xy + y^2$ is convex and $g(x, y) = x^2 + 3xy + y^2$ is not. What does $g$ look like near the origin?

> [!success]- Solution
> Hessians: $H_f = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$, eigenvalues 3 and 1, positive definite: $f$ is strictly convex, with its unique minimum at the origin. $H_g = \begin{pmatrix} 2 & 3 \\ 3 & 2 \end{pmatrix}$, eigenvalues 5 and $-1$: indefinite. Along $(1, -1)$, $g(t, -t) = -t^2$ decreases; along $(1, 1)$, $g(t, t) = 5t^2$ increases: a saddle. A small cross term can be absorbed by the squares, a large one cannot.

> [!question] Exercise 4 (L3)
> Show that the set of minimizers of a convex function is convex, and that a strictly convex function has at most one minimizer.

> [!success]- Solution
> Let $\mathbf{x}, \mathbf{y}$ be minimizers, $f(\mathbf{x}) = f(\mathbf{y}) = p^*$. For $\theta \in [0, 1]$, $f(\theta\mathbf{x} + (1 - \theta)\mathbf{y}) \le \theta p^* + (1 - \theta)p^* = p^*$, and nothing is below $p^*$, so the segment consists of minimizers. If $f$ is strictly convex and $\mathbf{x} \ne \mathbf{y}$, the midpoint has $f < p^*$, a contradiction: there is at most one minimizer.

> [!question] Exercise 5 (L3)
> In DESeq2's model a count has a negative binomial distribution with mean $\mu$ and dispersion $\alpha$, with log-likelihood $y\ln\mu - (y + 1/\alpha)\ln(1 + \alpha\mu) + c(y, \alpha)$, and $\ln\mu = \eta = \mathbf{x}^\top\boldsymbol\beta$ (plus an offset).[^love] Show that for fixed $\alpha > 0$ the log-likelihood is concave in $\boldsymbol\beta$.

> [!success]- Solution
> As a function of $\eta$: $h(\eta) = y\eta - (y + 1/\alpha)\ln(1 + \alpha e^\eta)$. Then $h'(\eta) = y - (y + 1/\alpha)\frac{\alpha e^\eta}{1 + \alpha e^\eta} = y - (\alpha y + 1)\frac{\mu}{1 + \alpha\mu}$, and differentiating $\frac{\mu}{1 + \alpha\mu}$ with respect to $\eta$ (using $d\mu/d\eta = \mu$) gives $\frac{\mu}{(1 + \alpha\mu)^2}$, so $h''(\eta) = -\frac{(\alpha y + 1)\mu}{(1 + \alpha\mu)^2} < 0$. $h$ is concave in $\eta$; composed with the affine map $\boldsymbol\beta \mapsto \eta$ and summed over samples, the log-likelihood is concave in $\boldsymbol\beta$. The log link is not canonical for the negative binomial, so this did not follow from the GLM argument; it had to be checked.

> [!question] Exercise 6 (L3, Python)
> With 4 samples and 6 genes (invented, `np.random.default_rng(1).normal(size=(4, 6))`, labels `[1, 0, 1, 0]`), compute the eigenvalues of the logistic Hessian at $\boldsymbol\beta = \mathbf{0}$, evaluate the loss along a direction $\mathbf{v}$ with $X\mathbf{v} = \mathbf{0}$, then add a ridge term $\lambda = 0.1$. Interpret.

> [!success]- Solution
> ```python
> rng = np.random.default_rng(1)
> Xw = rng.normal(size=(4, 6))
> yw = np.array([1, 0, 1, 0])
> beta = np.zeros(6)
> p = 1 / (1 + np.exp(-Xw @ beta))
> H = Xw.T @ (Xw * (p * (1 - p))[:, None])
> print("eigenvalues:", np.round(np.linalg.eigvalsh(H), 4) + 0.0)
> v = np.linalg.svd(Xw)[2][-1]                       # a direction with Xw @ v = 0
> loss = lambda b: np.sum(np.logaddexp(0.0, Xw @ b) - yw * (Xw @ b))
> print("loss along a null direction:", [round(float(loss(beta + s * v)), 6) for s in (0, 1, 10)])
> print("ridge eigenvalues:", np.round(np.linalg.eigvalsh(H + 0.1 * np.eye(6)), 4))
> ```
> ```text
> eigenvalues: [0.     0.     0.0821 0.2239 0.7168 1.3408]
> loss along a null direction: [2.772589, 2.772589, 2.772589]
> ridge eigenvalues: [0.1    0.1    0.1821 0.3239 0.8168 1.4408]
> ```
> $X$ has rank 4, so the 6 by 6 Hessian has two zero eigenvalues: the loss is convex but flat along a two-dimensional null space ($\ln 2 \times 4 = 2.7726$ whatever $s$). Any minimizer can be shifted along it, so the coefficients are not identifiable. The ridge term lifts every eigenvalue by $\lambda$: the penalized loss is strongly convex and has exactly one minimizer, the usual situation in expression studies with more genes than samples.[^isl]

## Mastery checklist

- [ ] 1 Recognized: I can state the chord definition and name convex and non-convex functions met in model fitting.
- [ ] 2 Understood: I can explain why a local minimum of a convex function is global, and the first- and second-order tests.
- [ ] 3 Practiced: I prove convexity with the composition rules and Hessians (squared error, logistic, Poisson), and test it numerically in Python.
- [ ] 4 Applied: I can say, for a real analysis (logistic regression on a phenotype, a negative binomial GLM per gene, a neural network), whether the fit is guaranteed to be global and what to do if not.
- [ ] 5 Explained: I can teach the difference between convex, strictly convex and strongly convex, the role of canonical links, flat directions when $p > n$, and why ridge restores uniqueness.

## References

[^boyd-theory]: [[Convex Optimization (Boyd)]], theory part (convex sets; convex functions: definition, first- and second-order conditions, examples, operations that preserve convexity, Jensen's inequality; convex optimization problems, whose local optima are global).
[^boyd-alg]: [[Convex Optimization (Boyd)]], algorithms part (unconstrained minimization: strong convexity and its consequences for descent methods).
[^18650]: [[MIT 18.650 - Statistics for Applications]], regression part (generalized linear models: exponential families, canonical link, maximum likelihood).
[^isl]: [[An Introduction to Statistical Learning (James)]], Python edition: classification chapter (logistic regression) and regularization chapter (ridge regression and the lasso, high-dimensional settings with more predictors than observations).
[^love]: [[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]], *Genome Biology* 15:550: per-gene negative binomial GLM with log link; shrinkage estimation of dispersions and fold changes.
