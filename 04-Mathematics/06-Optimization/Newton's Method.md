---
aliases:
  - Newton-Raphson Method
  - Newton-Raphson
  - Newton Method
  - Damped Newton Method
  - Méthode de Newton
tags:
  - type/algorithm
  - domain/mathematics
  - domain/statistics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Gradient]]"
  - "[[Hessian Matrix]]"
  - "[[Taylor Series]]"
  - "[[Optimization Problem]]"
  - "[[Gradient Descent]]"
related:
  - "[[Root Finding]]"
  - "[[Jacobian Matrix]]"
  - "[[Convex Function]]"
  - "[[Maximum Likelihood Estimation]]"
  - "[[Generalized Linear Model]]"
  - "[[Logistic Regression]]"
  - "[[Maximum Likelihood Phylogenetics]]"
  - "[[Nonlinear Least Squares]]"
  - "[[Fisher Information]]"
projects:
  - "[[08-phylogenetic-engine]]"
sources:
  - "[[Convex Optimization (Boyd)]]"
  - "[[Calculus (OpenStax)]]"
  - "[[Nelder 1972 - Generalized Linear Models]]"
  - "[[MIT 18.650 - Statistics for Applications]]"
  - "[[Molecular Evolution (Yang)]]"
  - "[[Inferring Phylogenies (Felsenstein)]]"
---

# Newton's Method

> [!abstract]
> Newton's method finds where a derivative vanishes by repeatedly replacing the function with its second-order Taylor approximation and jumping to that approximation's optimum; near a well-behaved optimum the number of correct digits doubles at each step, which is why it fits generalized linear models (as iteratively reweighted least squares) and branch lengths in a handful of iterations.

## Problem

- **Input**: a twice-differentiable objective $f : \mathbb{R}^p \to \mathbb{R}$ with its gradient $\nabla f$ and [[Hessian Matrix]] $\nabla^2 f$ (or, for root finding, a function $g$ and its derivative or [[Jacobian Matrix]]); a starting point $\boldsymbol\theta_0$; a tolerance.
- **Output**: a stationary point $\hat{\boldsymbol\theta}$, $\nabla f(\hat{\boldsymbol\theta}) \approx \mathbf{0}$ (a root of $g$ for root finding).
- **Biological use**: maximum likelihood fits of generalized linear models (logistic regression of a phenotype, Poisson or negative binomial regression of read counts) by iteratively reweighted least squares; one-dimensional optimization of branch lengths in likelihood phylogenetics ([[08-phylogenetic-engine]]).[^nelder][^yang]

## Intuition

Gradient descent uses the slope only and must guess how far to go ([[Gradient Descent]]). Newton's method also uses the curvature: near $\theta_k$, $f$ looks like a parabola, and the minimum of that parabola is a natural next guess. Where the parabola is a good model (close to the optimum), the jump lands almost exactly on target, and each new guess is far better than the last. Where it is a bad model (far away, or where the curvature has the wrong sign), the jump can land anywhere.

![[newton-method-quadratic-model-steps.svg]]

The same construction solves equations. To find a root of $g$, follow the tangent line at $x_k$ down to zero: $x_{k+1} = x_k - g(x_k)/g'(x_k)$ (Newton-Raphson).[^os1] Minimizing $f$ is finding a root of $g = f'$, which gives the optimization update below. [[Root Finding]] develops the equation-solving side.

## Mathematical formulation

**One variable.** The second-order Taylor model at $\theta_k$ is $m(\theta) = f(\theta_k) + f'(\theta_k)(\theta - \theta_k) + \frac12 f''(\theta_k)(\theta - \theta_k)^2$ ([[Taylor Series]]). If $f''(\theta_k) > 0$, its minimum is at

$$\theta_{k+1} = \theta_k - \frac{f'(\theta_k)}{f''(\theta_k)}.$$

> [!tip] In plain words
> Around the current point, the function looks like a bowl; jump to the bottom of that bowl. The length of the jump is the slope divided by the bend: with a slope of 6 and a bend of 2, move 3 downhill.

**Several variables.** The model $f(\boldsymbol\theta_k) + \nabla f^\top\mathbf{h} + \frac12\mathbf{h}^\top H\mathbf{h}$, with $H = \nabla^2 f(\boldsymbol\theta_k)$ positive definite, is minimized by the **Newton step** $\mathbf{h}$ solving $H\mathbf{h} = -\nabla f(\boldsymbol\theta_k)$ ([[Hessian Matrix#Bio: Newton's method]]):[^boyd]

$$\boldsymbol\theta_{k+1} = \boldsymbol\theta_k - \left[\nabla^2 f(\boldsymbol\theta_k)\right]^{-1}\nabla f(\boldsymbol\theta_k).$$

> [!tip] In plain words
> The same jump to the bottom of a bowl, with several unknowns. The gradient gives the slope in each direction, and the inverse Hessian corrects it for the bend: long steps along directions where the ground is nearly flat, short ones where it curves sharply.

For a log-likelihood $\ell$ to be maximized, apply it to $f = -\ell$; the formula is the same with $\ell$ in place of $f$ ($\ell''$ is then negative near the maximum).

**Quadratic convergence.** Apply Newton-Raphson to $g = f'$ with root $\theta^*$, $g'(\theta^*) \ne 0$, and write $e_k = \theta_k - \theta^*$. Expanding $0 = g(\theta^*) = g(\theta_k) - g'(\theta_k)e_k + \frac12 g''(\xi)e_k^2$ for some $\xi$ between $\theta^*$ and $\theta_k$, and dividing by $g'(\theta_k)$:

$$e_{k+1} = e_k - \frac{g(\theta_k)}{g'(\theta_k)} = \frac{g''(\xi)}{2g'(\theta_k)}\,e_k^2.$$

> [!tip] In plain words
> The new error is the square of the old one, times a number that depends on the curve. If that number is 1, an error of 0.1 becomes 0.01, but an error of 3 becomes 9: fast near the solution, unsafe far from it.

Once $\lvert e_k\rvert$ is small, the error is squared at each step: $10^{-2}, 10^{-4}, 10^{-8}, 10^{-16}$. This is quadratic convergence, against the linear convergence of gradient descent.[^boyd]

**Stopping rule.** The **Newton decrement** $\lambda^2 = \nabla f^\top H^{-1}\nabla f$ estimates $2(f(\boldsymbol\theta) - f^*)$ from the quadratic model; stop when $\lambda^2/2$ is below the tolerance.[^boyd] Unlike $\lVert\nabla f\rVert$, it does not depend on the units of the parameters.

**IRLS for generalized linear models.** For a GLM with canonical link, $\ell(\boldsymbol\beta) = \sum_i[y_i\eta_i - b(\eta_i)]$ with $\eta_i = \mathbf{x}_i^\top\boldsymbol\beta$ (dispersion 1, offsets omitted), the gradient is $X^\top(\mathbf{y} - \boldsymbol\mu)$ and the Hessian $-X^\top WX$ with $W = \operatorname{diag}(b''(\eta_i))$.[^18650] The Newton step rearranges into a weighted least-squares problem:

$$\boldsymbol\beta_{k+1} = (X^\top WX)^{-1}X^\top W\mathbf{z}, \qquad \mathbf{z} = X\boldsymbol\beta_k + W^{-1}(\mathbf{y} - \boldsymbol\mu),$$

a regression of the **working response** $\mathbf{z}$ on $X$ with weights $W$, recomputed at every iteration: iteratively reweighted least squares (IRLS).[^nelder] Because this Hessian does not involve $\mathbf{y}$, it equals its expectation, so Newton's method and Fisher scoring (which uses the expected [[Fisher Information]]) coincide for canonical links. Poisson regression has $W = \operatorname{diag}(\mu_i)$, logistic regression $W = \operatorname{diag}(p_i(1 - p_i))$.

> [!tip] In plain words
> Each round is a weighted line fit. Build a corrected target $\mathbf{z}$: the current prediction, plus the gap to the data put on the same scale. Fit it, giving more weight to the cases with a large $W$, then rebuild the target and fit again.

## Algorithm

```text
DAMPED-NEWTON(f, grad, hess, theta, tol)
  loop:
      g <- grad(theta);  H <- hess(theta)
      if H is not positive definite:            # wrong curvature: model has no minimum
          H <- H + c I  (c large enough), or take a gradient step
      solve H h = -g                            # Cholesky factorization, never invert H
      if g . (-h) / 2 < tol: return theta       # Newton decrement lambda^2 / 2
      t <- 1
      while f(theta + t h) > f(theta) + alpha t g . h:   # backtracking, 0 < alpha < 0.5
          t <- t / 2
      theta <- theta + t h
```

Far from the optimum the line search shortens the steps (the **damped phase**); close to it, the full step $t = 1$ is always accepted and convergence becomes quadratic (the **pure Newton phase**).[^boyd] For a single parameter, a cheaper safeguard is to keep the iterate inside a bracket where $f'$ changes sign and fall back to bisection when the Newton step leaves it.

## Complexity

| | Time | Space |
|---|---|---|
| One Newton step, GLM ($n$ samples, $p$ coefficients) | $O(np^2)$ to form $X^\top WX$, $O(p^3)$ to solve | $O(p^2)$ |
| Iterations near the optimum | $O(\log\log(1/\varepsilon))$: a handful | |
| [[Gradient Descent]], one step | $O(np)$ | $O(p)$ |
| Gradient descent, iterations | $O(\kappa\log(1/\varepsilon))$ | |
| Quasi-Newton (BFGS) | $O(np + p^2)$ per step, superlinear convergence | $O(p^2)$ (L-BFGS: $O(mp)$) |

With $p = 3$ coefficients the Hessian is free; with $p = 10^6$ network weights it cannot even be stored, and first-order methods take over.

## Implementation

Two biological uses. First, the JC69 distance between two sequences, a one-branch tree whose closed form lets us watch the errors ([[Maximum Likelihood Estimation#Bio: the Jukes-Cantor distance]]); second, IRLS for one gene's read counts in a two-group experiment with size factors ([[Generalized Linear Model]]).

```python
import math

import numpy as np

# 1. Branch length between two sequences under JC69 (invented: 180 differences over 1,000 sites)
k, n = 180, 1000

def derivatives(t: float):
    """l'(t) and l''(t) of l(t) = k ln q(t) + (n - k) ln(1 - q(t)), q(t) = 3/4 (1 - e^(-4t/3))."""
    u = math.exp(-4 * t / 3)
    q, dq, d2q = 0.75 * (1 - u), u, -4 / 3 * u
    s = k / q - (n - k) / (1 - q)
    return dq * s, d2q * s - dq**2 * (k / q**2 + (n - k) / (1 - q) ** 2)

t_hat = -0.75 * math.log(1 - 4 / 3 * k / n)          # closed form, for checking
for t in (0.1, 1.0):
    path = [t]
    for _ in range(6):
        d1, d2 = derivatives(t)
        t = t - d1 / d2                                # Newton-Raphson on l'(t) = 0
        path.append(t)
    print(f"start {path[0]}: errors", " ".join(f"{abs(p - t_hat):.1e}" for p in path))
d1, d2 = derivatives(2.0)
print(f"start 2.0: l' = {d1:.2f}, l'' = {d2:.2f}, Newton step to t = {2.0 - d1 / d2:.3f}")

def safeguarded_newton(t: float, tol: float = 1e-10, max_iter: int = 50):
    """Newton on l'(t) = 0 that only accepts steps where l'' < 0, else moves uphill with a bounded step."""
    for i in range(max_iter):
        d1, d2 = derivatives(t)
        step = -d1 / d2 if d2 < 0 else math.copysign(0.5 * t, d1)
        while t + step <= 0:                           # stay inside the feasible set t > 0
            step /= 2
        t += step
        if abs(step) < tol:
            return t, i + 1
    return t, max_iter

print("safeguarded from 2.0:", [round(v, 6) for v in safeguarded_newton(2.0)], "closed form:", round(t_hat, 6))

# 2. Iteratively reweighted least squares: Poisson regression of one gene's read counts (invented)
y = np.array([52, 61, 75, 130, 170, 148])               # 3 control then 3 treated samples
s = np.array([0.8, 1.0, 1.2, 0.9, 1.1, 1.0])            # size factors (library-depth offsets)
X = np.column_stack([np.ones(6), [0, 0, 0, 1, 1, 1]])   # intercept, treatment indicator

def irls_step(mu, eta):
    """One Newton step = weighted least squares of the working response z with weights mu."""
    z = eta + (y - mu) / mu                             # working response (offset excluded)
    return np.linalg.solve(X.T @ (mu[:, None] * X), X.T @ (mu * z))

beta = irls_step(s * 1.0, np.zeros(6))                  # plain Newton from beta = 0
print("from beta = 0, first step:", np.round(beta, 2))

mu = y + 0.5                                            # usual start: fitted means = data
beta = irls_step(mu, np.log(mu / s))
for it in range(1, 6):
    mu = s * np.exp(X @ beta)
    score = X.T @ (y - mu)                              # gradient of the log-likelihood
    print(it, np.round(beta, 8), f"|score| = {np.linalg.norm(score):.1e}")
    beta = irls_step(mu, X @ beta)
ctrl, trt = y[:3].sum() / s[:3].sum(), y[3:].sum() / s[3:].sum()
print("closed form:", round(math.log(ctrl), 8), round(math.log(trt / ctrl), 8), "log2 fold change:", round(math.log2(trt / ctrl), 4))
```

```text
start 0.1: errors 1.1e-01 5.5e-02 1.6e-02 1.3e-03 8.6e-06 3.9e-10 2.8e-17
start 1.0: errors 7.9e-01 2.7e+00 3.5e+00 4.3e+00 5.1e+00 5.8e+00 6.6e+00
start 2.0: l' = -170.67, l'' = 182.40, Newton step to t = 2.936
safeguarded from 2.0: [0.205828, 7] closed form: 0.205828
from beta = 0, first step: [61.67 86.67]
1 [4.13818075 0.86839234] |score| = 3.0e-01
2 [4.13782974 0.86835128] |score| = 5.7e-05
3 [4.13782967 0.86835127] |score| = 2.5e-12
4 [4.13782967 0.86835127] |score| = 8.0e-13
5 [4.13782967 0.86835127] |score| = 2.1e-13
closed form: 4.13782967 0.86835127 log2 fold change: 1.2528
```

What the output shows:

- **From $t_0 = 0.1$**, errors $1.3 \times 10^{-3} \to 8.6 \times 10^{-6} \to 3.9 \times 10^{-10}$: each roughly the square of the previous one (up to a constant), the quadratic phase.
- **From $t_0 = 1.0$** the iterates run away to large $t$. The JC69 log-likelihood is concave only for $t < 0.682$ (its inflection point for these data); beyond it $\ell'' > 0$, the local parabola opens upward, and the Newton step goes to the parabola's *minimum*, downhill. At $t = 2$ it would move to $2.936$, away from the maximum.
- **The safeguard** (take a bounded uphill step when $\ell'' \ge 0$, never leave $t > 0$) recovers the answer from $t = 2$ in 7 iterations.
- **IRLS from $\boldsymbol\beta = \mathbf{0}$** jumps to $(61.7, 86.7)$, a mean count of $e^{61.7}$: the quadratic model at a point where every fitted mean is about 1 is useless for counts near 100. Starting instead from fitted means equal to the data (plus 0.5, to avoid $\ln 0$), as GLM software does, the score falls to $10^{-12}$ in three steps, and the estimates match the closed form of this two-group design: $\hat\beta_1 = \ln(\text{treated rate}/\text{control rate}) = 0.868$, a log2 fold change of $1.25$.

## Worked example

> [!example] Newton on $f(x) = x - \ln x$, by hand
> $f'(x) = 1 - 1/x$, $f''(x) = 1/x^2$, minimum at $x^* = 1$ (the figure).
>
> 1. **Update**: $x_{k+1} = x_k - \frac{1 - 1/x_k}{1/x_k^2} = x_k - x_k^2 + x_k = 2x_k - x_k^2$.
> 2. **Error**: with $e_k = x_k - 1$, $x_{k+1} - 1 = -(x_k - 1)^2$, so $e_{k+1} = -e_k^2$ exactly: quadratic convergence with constant 1, as the general formula predicts ($g = f'$, $g''(1)/(2g'(1)) = -2/2 = -1$).
> 3. **From $x_0 = 0.4$** (the figure): $0.64,\ 0.8704,\ 0.98320,\ 0.99972$; errors $0.6, 0.36, 0.1296, 0.0168, 0.00028$.
> 4. **From $x_0 = 2$**: $x_1 = 4 - 4 = 0$, outside the domain $x > 0$; from $x_0 = 3$, $x_1 = -3$. Newton converges here exactly for $0 < x_0 < 2$, although $f$ is convex on its whole domain: convexity guarantees a positive $f''$, not that the full step stays in the domain or decreases $f$. A line search would have shortened these steps.

## Limitations

> [!warning] It finds stationary points, not minima
> The update solves $\nabla f = \mathbf{0}$, so it is attracted to maxima and saddles as readily as to minima when $H$ is not positive definite. Check the curvature, or modify $H$, before trusting a step (the JC69 run from $t_0 = 1$).

> [!warning] Local convergence only
> Quadratic convergence holds near the solution. From a poor start the pure method can diverge or leave the parameter space (negative branch lengths, $\ln 0$); practical codes add a line search, a trust region, or a bracket with bisection, and start from a sensible guess (data-based means for GLMs, a distance estimate for a branch length).

> [!warning] Cost and memory in high dimension
> Forming and factorizing the Hessian costs $O(p^3)$ and storing it $O(p^2)$: fine for a GLM with a few coefficients per gene, impossible for a neural network. Quasi-Newton and first-order methods take over.

> [!warning] Singular Hessian
> With perfectly separated classes, collinear predictors or a group with all-zero counts, $X^\top WX$ becomes (nearly) singular and the steps explode. The problem, not the algorithm, is at fault: there is no finite or unique optimum ([[Convex Function#Advanced (L3)]]).

## Variants and successors

- **Damped Newton** (line search) and **trust-region** methods: the global safeguards above.[^boyd]
- **Fisher scoring**: replace $-\nabla^2\ell$ by its expectation, the [[Fisher Information]]; identical to Newton for canonical-link GLMs, often more stable otherwise.[^nelder]
- **Gauss-Newton and Levenberg-Marquardt**: for sums of squares, approximate the Hessian by $J^\top J$ from the [[Jacobian Matrix]] of the residuals ([[Nonlinear Least Squares]]).
- **Quasi-Newton (BFGS, L-BFGS)**: build an approximation of the Hessian from successive gradients; the default of `scipy.optimize.minimize` for smooth problems.
- **Newton-Raphson for systems**: $\mathbf{x}_{k+1} = \mathbf{x}_k - J(\mathbf{x}_k)^{-1}\mathbf{g}(\mathbf{x}_k)$ for steady states of biochemical networks ([[Root Finding]]).

## Advanced (L3)

**Branch lengths in likelihood phylogenetics.** For a fixed topology, the likelihood is maximized over all branch lengths, and there is no closed form: programs optimize them numerically, typically one branch at a time while the others are held fixed, cycling until no branch changes.[^yang][^felsenstein] One-dimensional Newton steps suit this inner loop: the first and second derivatives with respect to one branch length come cheaply from the same partial likelihoods as the likelihood itself ([[Felsenstein Pruning Algorithm]]), and convergence near the optimum takes a few steps. The JC69 run above shows why a safeguard is mandatory: log-likelihoods in branch lengths are not concave for long branches, and a branch length can sit at its boundary $t = 0$.

**Affine invariance.** The Newton step does not change under a linear change of coordinates, so feature scaling, which matters so much for gradient descent, does not matter here ([[Hessian Matrix#Advanced (L3)]]).[^boyd] The price is solving a linear system per step.

**Why GLM fitting rarely fails.** For a canonical link, $-\ell$ is convex ([[Convex Function#Advanced (L3)]]), IRLS starts from the data and the problem has few parameters: the three conditions under which Newton shines. Failures signal problems in the data (separation, zero groups, collinearity).[^nelder]

## Exercises

> [!question] Exercise 1 (L2)
> Run three Newton iterations on $f(x) = x - \ln x$ from $x_0 = 0.5$, and check $e_{k+1} = -e_k^2$. What happens from $x_0 = 2.5$?

> [!success]- Solution
> $x_{k+1} = 2x_k - x_k^2$: $0.75$, $0.9375$, $0.996094$. Errors $-0.5, -0.25, -0.0625, -0.0039$: each is minus the square of the previous one. From $x_0 = 2.5$: $x_1 = 5 - 6.25 = -1.25$, outside the domain; $\ln x_1$ is undefined and the method fails. A step-halving line search would have kept $x > 0$ and decreased $f$.

> [!question] Exercise 2 (L2)
> Use Newton-Raphson on $g(x) = x^2 - 2$ from $x_0 = 1$ to approximate $\sqrt2$. Then explain in one sentence the link between this update and the optimization update.

> [!success]- Solution
> $x_{k+1} = x_k - \frac{x_k^2 - 2}{2x_k}$: $1.5$, $1.41666667$, $1.41421569$ ($\sqrt2 = 1.41421356$): 1, 3, then 6 correct digits. Minimizing $f$ with Newton's method is exactly Newton-Raphson applied to $g = f'$ (here, minimizing $f(x) = x^3/3 - 2x$ for $x > 0$).

> [!question] Exercise 3 (L2)
> For Poisson regression with log link and offset, $\ln\mu_i = \ln s_i + \mathbf{x}_i^\top\boldsymbol\beta$, derive the gradient and Hessian of $\ell(\boldsymbol\beta) = \sum_i[y_i\ln\mu_i - \mu_i]$ and show that the Newton step is the weighted least-squares fit with weights $\mu_i$ and working response $z_i = \mathbf{x}_i^\top\boldsymbol\beta + (y_i - \mu_i)/\mu_i$.

> [!success]- Solution
> $\partial\mu_i/\partial\boldsymbol\beta = \mu_i\mathbf{x}_i$, so $\nabla\ell = \sum_i(y_i/\mu_i - 1)\mu_i\mathbf{x}_i = X^\top(\mathbf{y} - \boldsymbol\mu)$ and $\nabla^2\ell = -\sum_i\mu_i\mathbf{x}_i\mathbf{x}_i^\top = -X^\top WX$, $W = \operatorname{diag}(\mu_i)$. Newton: $\boldsymbol\beta_{k+1} = \boldsymbol\beta_k + (X^\top WX)^{-1}X^\top(\mathbf{y} - \boldsymbol\mu) = (X^\top WX)^{-1}X^\top W[X\boldsymbol\beta_k + W^{-1}(\mathbf{y} - \boldsymbol\mu)]$, the weighted least-squares solution for $\mathbf{z}$. The offset enters only through $\boldsymbol\mu$.

> [!question] Exercise 4 (L3)
> Using the error recursion $e_{k+1} = \frac{g''(\xi)}{2g'(\theta_k)}e_k^2$, explain why Newton-Raphson converges only linearly at a **double** root, such as $g(x) = (x - 1)^2$, and compute the iterates from $x_0 = 2$. What does a double root of $\ell'$ mean for a likelihood?

> [!success]- Solution
> At a double root $g'(\theta^*) = 0$, so the constant $g''/(2g')$ blows up and the derivation fails. Directly: $x_{k+1} = x_k - \frac{(x_k - 1)^2}{2(x_k - 1)} = \frac{x_k + 1}{2}$, so $e_{k+1} = e_k/2$: $2, 1.5, 1.25, 1.125, \dots$, linear convergence with rate $1/2$. For a likelihood, $\ell'$ having a double root means $\ell''(\hat\theta) = 0$: a flat maximum, zero Fisher information, a parameter the data barely determine. Slow Newton convergence is then a diagnostic, not a bug.

> [!question] Exercise 5 (L3, Python)
> Fit the logistic regression of [[Gradient Descent#Implementation]] (`make_data()`, 60 invented samples) with Newton's method from $\boldsymbol\beta = \mathbf{0}$ until $\lVert\nabla f\rVert < 10^{-6}$. Compare the number of iterations with gradient descent (78 with $\eta = 1/M$, 20 with backtracking).

> [!success]- Solution
> ```python
> import math, random
> import numpy as np
>
> def make_data(n: int = 60, seed: int = 7):
>     """Same invented data as in the Gradient Descent note."""
>     rng = random.Random(seed)
>     X, y = [], []
>     for _ in range(n):
>         a, b = rng.gauss(0, 1), rng.gauss(0, 1)
>         p = 1 / (1 + math.exp(-(-0.5 + 2.0 * a - 1.0 * b)))
>         X.append((1.0, a, b))
>         y.append(1 if rng.random() < p else 0)
>     return X, y
>
> X, y = make_data()
> A, yv = np.array(X), np.array(y)
> beta = np.zeros(3)
> for it in range(1, 20):
>     p = 1 / (1 + np.exp(-A @ beta))
>     g = A.T @ (p - yv) / len(yv)                       # gradient of the mean loss
>     if np.linalg.norm(g) < 1e-6:
>         break
>     H = A.T @ (A * (p * (1 - p))[:, None]) / len(yv)   # Hessian of the mean loss
>     beta = beta - np.linalg.solve(H, g)
>     print(it, np.round(beta, 6), f"|grad| = {np.linalg.norm(g):.1e}")
> print("converged after", it - 1, "Newton steps")
> ```
> ```text
> 1 [-0.125906  1.39694  -0.460659] |grad| = 2.7e-01
> 2 [-0.183897  2.131399 -0.751307] |grad| = 6.5e-02
> 3 [-0.203823  2.470442 -0.895503] |grad| = 1.6e-02
> 4 [-0.206044  2.523764 -0.919329] |grad| = 2.0e-03
> 5 [-0.206076  2.524865 -0.919842] |grad| = 4.0e-05
> converged after 5 Newton steps
> ```
> (The printed norm is the gradient before each step.) Five Newton steps against 78 or 20 gradient steps, to the same $(-0.206, 2.525, -0.920)$. The first steps reduce the gradient about fourfold each (damped-like phase from a far start), then the decrease accelerates ($2 \times 10^{-3} \to 4 \times 10^{-5} \to$ below $10^{-6}$), the quadratic phase. Each Newton step costs a 3 by 3 solve here, negligible.

> [!question] Exercise 6 (L3)
> For the JC69 example, find numerically the point where $\ell''(t)$ changes sign (use `derivatives` and bisection on $[0.21, 1]$). Explain why pure Newton converges from $t_0 = 0.1$ but not from $t_0 = 1$, and propose two safeguards.

> [!success]- Solution
> ```python
> lo, hi = 0.21, 1.0
> for _ in range(60):
>     mid = (lo + hi) / 2
>     lo, hi = (mid, hi) if derivatives(mid)[1] < 0 else (lo, mid)
> print(lo)   # 0.6821653781353134
> ```
> $\ell$ is concave on $(0, 0.682)$ and convex beyond. From $t_0 = 0.1$, all iterates stay in the concave region, where the parabola opens downward and its maximum lies toward $\hat t = 0.2058$. At $t_0 = 1$, $\ell''(1) = 203.9 > 0$: the parabola opens upward, and Newton jumps to its minimum at $t = 2.946$, further away, and keeps going. Safeguards: (1) accept a Newton step only when $\ell'' < 0$, otherwise move uphill by a bounded step (the code's `safeguarded_newton`); (2) keep a bracket $[a, b]$ with $\ell'(a) > 0 > \ell'(b)$ and fall back to bisection when the Newton step leaves it; and start from a good guess, here the closed-form distance itself.

## Mastery checklist

- [ ] 1 Recognized: I can write the Newton update in one and several variables and say what it needs (gradient and Hessian).
- [ ] 2 Understood: I can derive the step from the quadratic Taylor model and explain quadratic convergence and its failure modes (wrong curvature, poor start, singular Hessian).
- [ ] 3 Practiced: I implement Newton-Raphson with a safeguard for a one-parameter likelihood and IRLS for a GLM, and check them against closed forms.
- [ ] 4 Applied: I can explain how GLM software (logistic regression, count models for RNA-seq) and branch-length optimization in [[08-phylogenetic-engine]] use Newton steps, and diagnose their convergence warnings.
- [ ] 5 Explained: I can teach when to prefer Newton, quasi-Newton or gradient methods, and why Fisher scoring equals Newton for canonical links.

## References

[^boyd]: [[Convex Optimization (Boyd)]], algorithms part (Newton's method: the Newton step and decrement, damped and pure Newton phases with backtracking line search, quadratic convergence, affine invariance).
[^os1]: [[Calculus (OpenStax)]], Volume 1 (applications of derivatives: Newton's method for approximating roots).
[^nelder]: [[Nelder 1972 - Generalized Linear Models]], *J R Stat Soc A* 135(3):370-384: maximum likelihood estimates for exponential-family models computed by iterative weighted linear regression.
[^18650]: [[MIT 18.650 - Statistics for Applications]], regression part (generalized linear models: canonical link, log-likelihood and its derivatives).
[^yang]: [[Molecular Evolution (Yang)]], treatment of maximum likelihood estimation on trees (numerical optimization of branch lengths, which have no closed-form estimates).
[^felsenstein]: [[Inferring Phylogenies (Felsenstein)]], likelihood methods (optimizing branch lengths on a fixed tree, one branch at a time).
