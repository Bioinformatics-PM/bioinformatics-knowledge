---
aliases:
  - Hessian
  - Second Derivative Test
  - Second-Derivative Matrix
  - Observed Information Matrix
  - Matrice hessienne
tags:
  - type/concept
  - domain/mathematics
  - domain/statistics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Partial Derivative]]"
  - "[[Gradient]]"
  - "[[Taylor Series]]"
  - "[[Extremum]]"
  - "[[Symmetric Matrix]]"
  - "[[Eigenvalues and Eigenvectors]]"
related:
  - "[[Jacobian Matrix]]"
  - "[[Positive Definite Matrix]]"
  - "[[Maximum Likelihood Estimation]]"
  - "[[Likelihood Function]]"
  - "[[Fisher Information]]"
  - "[[Newton's Method]]"
  - "[[Gradient Descent]]"
  - "[[Logistic Regression]]"
  - "[[Convex Function]]"
  - "[[Covariance Matrix]]"
  - "[[LU Decomposition]]"
  - "[[Multiple Integral]]"
projects:
  - "[[08-phylogenetic-engine]]"
sources:
  - "[[Calculus (OpenStax)]]"
  - "[[MIT 18.02SC - Multivariable Calculus]]"
  - "[[Introduction to Linear Algebra (Strang)]]"
  - "[[Convex Optimization (Boyd)]]"
  - "[[MIT 18.650 - Statistics for Applications]]"
  - "[[Molecular Evolution (Yang)]]"
---

# Hessian Matrix

> [!abstract]
> The Hessian is the symmetric matrix of second partial derivatives of a function of several variables: it measures curvature in every direction, decides whether a critical point is a minimum, a maximum or a saddle, turns the curvature of a log-likelihood into standard errors (the observed Fisher information), and supplies the step of Newton's method.

## Definition

For $f(x_1, \dots, x_n)$ with continuous second partial derivatives, the **Hessian** at $\mathbf{x}$ is the $n \times n$ matrix

$$H_f(\mathbf{x}) = \begin{pmatrix} \dfrac{\partial^2 f}{\partial x_1^2} & \cdots & \dfrac{\partial^2 f}{\partial x_1\,\partial x_n} \\ \vdots & & \vdots \\ \dfrac{\partial^2 f}{\partial x_n\,\partial x_1} & \cdots & \dfrac{\partial^2 f}{\partial x_n^2} \end{pmatrix}, \qquad H_{ij} = \frac{\partial^2 f}{\partial x_i\,\partial x_j}.$$

> [!tip] In plain words
> A table of slopes of slopes. On the diagonal: how the slope along one input changes as that same input moves, which is the bend in that direction. Elsewhere: how the slope along one input changes when another input moves.

Because the mixed partial derivatives are equal, $H$ is a [[Symmetric Matrix]].[^os4] It is the [[Jacobian Matrix]] of the [[Gradient]]: row $i$ says how $\partial f/\partial x_i$ changes with each variable. At a critical point ($\nabla f = \mathbf{0}$), the **second derivative test** reads the type of the point from $H$: in two variables, with $D = f_{xx}f_{yy} - f_{xy}^2 = \det H$, the point is a local minimum if $D > 0$ and $f_{xx} > 0$, a local maximum if $D > 0$ and $f_{xx} < 0$, a saddle if $D < 0$, and the test is inconclusive if $D = 0$.[^os4][^1802]

## Why it matters

- **Error bars on fitted parameters.** At a maximum likelihood estimate, the negative Hessian of the log-likelihood is the observed information matrix; its inverse approximates the covariance matrix of the estimates. Standard errors of allele frequencies, substitution rates, branch lengths or regression coefficients come from it ([[Maximum Likelihood Estimation]], [[Fisher Information]]).[^18650][^yang]
- **Is it really a maximum?** A zero gradient only finds critical points. The Hessian tells a peak of the likelihood from a saddle, and a flat direction (a zero eigenvalue) signals parameters that the data cannot separate.
- **Fast fitting.** Newton's method uses the Hessian to jump to the optimum of the local quadratic approximation. It fits logistic regressions and generalized linear models in a handful of iterations, and optimizes branch lengths in phylogenetic likelihood ([[Newton's Method]], [[08-phylogenetic-engine]]).[^boyd]
- **Speed of gradient descent.** The eigenvalues of the Hessian set the largest safe step and the zigzag of [[Gradient Descent]] (see [[Gradient#Advanced (L3)]]).

## Core (L2)

### Curvature in every direction

The second-order [[Taylor Series|Taylor expansion]] in several variables is

$$f(\mathbf{x} + \mathbf{h}) \approx f(\mathbf{x}) + \nabla f(\mathbf{x})\cdot\mathbf{h} + \tfrac12\,\mathbf{h}^\top H_f(\mathbf{x})\,\mathbf{h}.$$

> [!tip] In plain words
> Three layers: the height at the starting point, plus the tilt of the ground times the step $\mathbf{h}$, plus a correction for how the ground bends. Close to the starting point, the estimate is very good; far away, it can be badly off.

Along a unit direction $\mathbf{u}$, the slice $g(t) = f(\mathbf{x} + t\mathbf{u})$ has $g''(0) = \mathbf{u}^\top H\mathbf{u}$ (apply the [[Multivariable Chain Rule]] twice): the quadratic form gives the curvature in that direction. Because $H$ is symmetric, it has real [[Eigenvalues and Eigenvectors|eigenvalues]] and perpendicular eigenvectors; the largest and smallest eigenvalues are the largest and smallest directional curvatures, reached along their eigenvectors, the **principal axes** of the contours.[^strang]

### Classifying critical points

At a critical point the linear term vanishes, so near $\mathbf{x}^*$, $f(\mathbf{x}^* + \mathbf{h}) - f(\mathbf{x}^*) \approx \frac12\mathbf{h}^\top H\mathbf{h}$, and the sign of this quadratic form decides:

| Eigenvalues of $H(\mathbf{x}^*)$ | $H$ is | $\mathbf{x}^*$ is | Two variables |
|---|---|---|---|
| all $> 0$ | positive definite | strict local minimum | $D > 0$, $f_{xx} > 0$ |
| all $< 0$ | negative definite | strict local maximum | $D > 0$, $f_{xx} < 0$ |
| both signs | indefinite | saddle point | $D < 0$ |
| some $= 0$, others one sign | semidefinite | undecided by $H$ | $D = 0$ |

The two-variable rule is the same statement: $D = \lambda_1\lambda_2$ is positive when the eigenvalues share a sign, and $f_{xx}$ then gives that sign.[^os4][^strang] For $f(x, y) = x^3 - 3x + y^2$, $\nabla f = (3x^2 - 3, 2y)$ vanishes at $(\pm1, 0)$, and $H = \operatorname{diag}(6x, 2)$: $(1, 0)$ is a minimum ($D = 12$), $(-1, 0)$ a saddle ($D = -12$).

![[hessian-critical-point-types.svg]]

A function whose Hessian is positive semidefinite everywhere is convex, so any critical point is a global minimum; this is why least squares and the negative log-likelihood of logistic regression have a single optimum ([[Convex Function]]).[^boyd]

### Bio: curvature of the log-likelihood gives standard errors

With one parameter, the standard error of a maximum likelihood estimate is $1/\sqrt{-\ell''(\hat\theta)}$ ([[Maximum Likelihood Estimation]]). With a parameter vector, the **observed information** is the matrix $J(\hat{\boldsymbol\theta}) = -H_\ell(\hat{\boldsymbol\theta})$, and for large samples

$$\widehat{\operatorname{Cov}}(\hat{\boldsymbol\theta}) \approx J(\hat{\boldsymbol\theta})^{-1}, \qquad \operatorname{SE}(\hat\theta_j) \approx \sqrt{\left[J(\hat{\boldsymbol\theta})^{-1}\right]_{jj}}.$$

> [!tip] In plain words
> The more sharply the log-likelihood bends at its peak, the smaller the uncertainty. With one parameter, a bend of 25 gives a variance of 1/25 = 0.04 and a standard error of 0.2. With several, inverting the whole table does the same job.

Its expectation, $I(\boldsymbol\theta) = -E[H_\ell(\boldsymbol\theta)]$, is the Fisher information matrix ([[Fisher Information]]).[^18650][^yang] A sharply curved log-likelihood means a well-determined parameter; a flat one, a poorly determined parameter. Off-diagonal entries of $J^{-1}$ are covariances: correlated estimates (the worked example and Exercise 4).

### Bio: Newton's method

Maximizing the quadratic approximation instead of the function gives the **Newton step**: setting the gradient of $\ell(\boldsymbol\theta) + \nabla\ell\cdot\mathbf{h} + \frac12\mathbf{h}^\top H\mathbf{h}$ to zero gives $H\mathbf{h} = -\nabla\ell$, so

$$\boldsymbol\theta_{k+1} = \boldsymbol\theta_k - H_\ell(\boldsymbol\theta_k)^{-1}\,\nabla\ell(\boldsymbol\theta_k).$$

> [!tip] In plain words
> Around the current point, replace the log-likelihood by a dome with the same slope and the same bend, then jump to the top of that dome. A steep slope makes the jump long, a strong bend makes it short. Repeat from there.

Near the optimum, the number of correct digits roughly doubles at each step (quadratic convergence).[^boyd] In practice the linear system $H\mathbf{h} = -\nabla\ell$ is solved by a factorization ([[LU Decomposition]], or Cholesky for a definite $H$) rather than by inverting $H$. In the code below, a logistic dose-response curve (invented counts of responding cells at five doses) is fitted in 5 Newton iterations, against 49 for gradient ascent with a fixed step, and the Hessian at the end gives the standard errors for free ([[Logistic Regression]], [[Newton's Method]]).

## Advanced (L3)

- **Flat directions and identifiability.** A zero eigenvalue of $H$ at the maximum means the log-likelihood is flat along its eigenvector: the data do not distinguish parameter values along that direction, and $J^{-1}$ does not exist. In molecular dating, sequence data inform the branch length $d = \mu t$, not the rate $\mu$ and the time $t$ separately: rate and time are confounded unless fossils or sampling dates calibrate the clock.[^yang] Exercise 3 computes the zero eigenvalue of such a likelihood.
- **Newton's invariance and its failures.** The Newton step does not change when parameters are rescaled or linearly recombined, unlike the gradient step ([[Gradient]], Exercise 6).[^boyd] Far from the optimum, $H$ may not be negative definite (the step can go downhill or toward a saddle); practical codes add a line search, damp the step, or replace $H$ by an approximation built from successive gradients (quasi-Newton methods).
- **Fisher scoring and IRLS.** Replacing $-H$ by its expectation $I(\boldsymbol\theta)$ gives Fisher scoring. For logistic regression, $H = -X^\top WX$ with $W = \operatorname{diag}(m_i p_i(1 - p_i))$ does not depend on the responses, so the two coincide, and each Newton step is the weighted least-squares solve $X^\top WX\,\boldsymbol\beta_{k+1} = X^\top W\mathbf{z}$ with working response $\mathbf{z} = X\boldsymbol\beta_k + W^{-1}(\mathbf{y} - \mathbf{m}\odot\mathbf{p})$: iteratively reweighted least squares.
- **Laplace approximation.** Expanding $\ell$ to second order at $\hat{\boldsymbol\theta}$ and integrating the resulting Gaussian ([[Multiple Integral]]) gives $\int e^{\ell(\boldsymbol\theta)}\,d\boldsymbol\theta \approx e^{\ell(\hat{\boldsymbol\theta})}(2\pi)^{p/2}\det(-H)^{-1/2}$, a fast approximation of the normalizing integrals of [[Bayesian Inference]].

## Mathematical representation

- $H_f(\mathbf{x}) = \left[\partial^2 f/\partial x_i\partial x_j\right]_{i,j} = J_{\nabla f}(\mathbf{x})$, symmetric when the second partials are continuous.[^os4]
- Second-order Taylor: $f(\mathbf{x} + \mathbf{h}) = f(\mathbf{x}) + \nabla f\cdot\mathbf{h} + \frac12\mathbf{h}^\top H\mathbf{h} + o(\lVert\mathbf{h}\rVert^2)$.
- Directional curvature: $\frac{d^2}{dt^2}f(\mathbf{x} + t\mathbf{u})\big|_{t=0} = \mathbf{u}^\top H\mathbf{u}$, and $\lambda_{min} \le \mathbf{u}^\top H\mathbf{u} \le \lambda_{max}$ for $\lVert\mathbf{u}\rVert = 1$.[^strang]
- Second-order conditions at $\nabla f(\mathbf{x}^*) = \mathbf{0}$: $H \succ 0$ (positive definite) gives a strict local minimum, $H \prec 0$ a strict local maximum, indefinite $H$ a saddle ([[Positive Definite Matrix]]).
- Likelihood: score $U(\boldsymbol\theta) = \nabla\ell$; observed information $J(\boldsymbol\theta) = -H_\ell(\boldsymbol\theta)$; Fisher information $I(\boldsymbol\theta) = E_{\boldsymbol\theta}[J(\boldsymbol\theta)]$; $\hat{\boldsymbol\theta} \approx \mathcal N(\boldsymbol\theta, I(\boldsymbol\theta)^{-1})$ for large samples.[^18650]
- Newton: $\boldsymbol\theta_{k+1} = \boldsymbol\theta_k - H(\boldsymbol\theta_k)^{-1}\nabla f(\boldsymbol\theta_k)$.[^boyd]
- Normal sample, $\ell(\mu, \sigma) = -n\ln\sigma - \frac n2\ln 2\pi - \frac{1}{2\sigma^2}\sum_i(x_i - \mu)^2$: $\ell_{\mu\mu} = -\frac{n}{\sigma^2}$, $\ell_{\mu\sigma} = -\frac{2\sum_i(x_i - \mu)}{\sigma^3}$, $\ell_{\sigma\sigma} = \frac{n}{\sigma^2} - \frac{3\sum_i(x_i - \mu)^2}{\sigma^4}$.

## Computational representation

The Hessian of the normal log-likelihood of [[Gradient]] (analytic and by finite differences) and the standard errors it implies; the second derivative test; Newton's method on an invented dose-response experiment, compared with gradient ascent; a NumPy check:

```python
import math

data = [7.9, 8.4, 8.1, 7.6, 8.5]          # invented log2 expression (as in Gradient)
n = len(data)


def loglik(mu, sigma):
    return (-n * math.log(sigma) - n / 2 * math.log(2 * math.pi)
            - sum((x - mu) ** 2 for x in data) / (2 * sigma ** 2))


def hessian_loglik(mu, sigma):
    """Analytic second derivatives of the normal log-likelihood."""
    s1 = sum(x - mu for x in data)
    s2 = sum((x - mu) ** 2 for x in data)
    h_mm = -n / sigma ** 2
    h_ms = -2 * s1 / sigma ** 3
    h_ss = n / sigma ** 2 - 3 * s2 / sigma ** 4
    return [[h_mm, h_ms], [h_ms, h_ss]]


def hessian_numeric(f, p, h=1e-4):
    """Central second differences, one pair of coordinates at a time."""
    k = len(p)
    H = [[0.0] * k for _ in range(k)]
    for i in range(k):
        for j in range(k):
            def f_shift(si, sj):
                q = list(p)
                q[i] += si * h
                q[j] += sj * h
                return f(*q)
            H[i][j] = (f_shift(1, 1) - f_shift(1, -1) - f_shift(-1, 1) + f_shift(-1, -1)) / (4 * h * h)
    return H


def inv2(A):
    """Inverse of a 2x2 matrix."""
    det = A[0][0] * A[1][1] - A[0][1] * A[1][0]
    return [[A[1][1] / det, -A[0][1] / det], [-A[1][0] / det, A[0][0] / det]]


def classify(H):
    """Second-derivative test in two variables."""
    D = H[0][0] * H[1][1] - H[0][1] * H[1][0]
    if D > 0:
        return "maximum" if H[0][0] < 0 else "minimum"
    return "saddle" if D < 0 else "inconclusive"


mu_hat = sum(data) / n
s_hat = math.sqrt(sum((x - mu_hat) ** 2 for x in data) / n)
H = hessian_loglik(mu_hat, s_hat)
print("MLE", round(mu_hat, 4), round(s_hat, 4), classify(H))
print("H analytic", [[round(a, 2) + 0.0 for a in row] for row in H],
      "numeric", [[round(a, 2) + 0.0 for a in row] for row in hessian_numeric(loglik, (mu_hat, s_hat))])
cov = inv2([[-a for a in row] for row in H])            # inverse of the observed information
print("SE(mu), SE(sigma):", round(math.sqrt(cov[0][0]), 4), round(math.sqrt(cov[1][1]), 4),
      "formulas:", round(s_hat / math.sqrt(n), 4), round(s_hat / math.sqrt(2 * n), 4))

for p in ((1, 0), (-1, 0)):                              # f(x, y) = x^3 - 3x + y^2
    x, y = p
    print(p, classify([[6 * x, 0], [0, 2]]))

# Newton's method: logistic dose-response, invented counts
doses = [-2, -1, 0, 1, 2]                 # log10 dose, centered
cells = [20, 20, 20, 20, 20]              # cells scored per dose
resp = [2, 5, 9, 15, 18]                  # cells responding


def logistic_parts(b0, b1):
    """Log-likelihood, gradient and Hessian of the binomial logistic model."""
    ll, g0, g1, h00, h01, h11 = 0.0, 0.0, 0.0, 0.0, 0.0, 0.0
    for x, m, y in zip(doses, cells, resp):
        p = 1 / (1 + math.exp(-(b0 + b1 * x)))
        ll += y * math.log(p) + (m - y) * math.log(1 - p)
        g0 += y - m * p
        g1 += (y - m * p) * x
        w = m * p * (1 - p)
        h00, h01, h11 = h00 - w, h01 - w * x, h11 - w * x * x
    return ll, (g0, g1), [[h00, h01], [h01, h11]]


b = (0.0, 0.0)
for k in range(6):
    ll, g, Hl = logistic_parts(*b)
    print(k, [round(v, 6) for v in b], round(ll, 6), f"{math.hypot(*g):.1e}")
    Hi = inv2(Hl)
    step = (Hi[0][0] * g[0] + Hi[0][1] * g[1], Hi[1][0] * g[0] + Hi[1][1] * g[1])
    b = (b[0] - step[0], b[1] - step[1])                 # Newton: b - H^{-1} grad
ll, g, Hl = logistic_parts(*b)
cov = inv2([[-a for a in row] for row in Hl])
print("SE:", [round(math.sqrt(cov[i][i]), 4) for i in range(2)], "corr:", round(cov[0][1] / math.sqrt(cov[0][0] * cov[1][1]), 4),
      "EC50 (log10 dose):", round(-b[0] / b[1], 4))

bg, it = (0.0, 0.0), 0                    # gradient ascent with a fixed step, for comparison
while True:
    _, g, _ = logistic_parts(*bg)
    if math.hypot(*g) < 1e-8:
        break
    bg, it = (bg[0] + 0.02 * g[0], bg[1] + 0.02 * g[1]), it + 1
print("gradient ascent:", it, "iterations to", [round(v, 6) for v in bg])

import numpy as np

H_np = np.array(Hl)
print(np.linalg.eigvalsh(H_np).round(3), np.sqrt(np.diag(np.linalg.inv(-H_np))).round(4))
```

```text
MLE 8.1 0.3286 maximum
H analytic [[-46.3, 0.0], [0.0, -92.59]] numeric [[-46.3, 0.0], [0.0, -92.59]]
SE(mu), SE(sigma): 0.147 0.1039 formulas: 0.147 0.1039
(1, 0) minimum
(-1, 0) saddle
0 [0.0, 0.0] -69.314718 4.2e+01
1 [-0.04, 0.84] -50.148779 6.6e+00
2 [-0.058506, 1.064409] -49.342269 7.8e-01
3 [-0.062059, 1.098712] -49.32861 1.6e-02
4 [-0.062147, 1.09945] -49.328604 7.3e-06
5 [-0.062147, 1.099451] -49.328604 1.5e-12
SE: [0.2494, 0.2138] corr: -0.0315 EC50 (log10 dose): 0.0565
gradient ascent: 49 iterations to [-0.062147, 1.099451]
[-21.948 -16.029] [0.2494 0.2138]
```

The gradient norm falls from $7.8 \times 10^{-1}$ to $1.6 \times 10^{-2}$, $7.3 \times 10^{-6}$ and $1.5 \times 10^{-12}$: the exponent roughly doubles at each step, the signature of quadratic convergence. Both eigenvalues of the final Hessian are negative, so the fit is a maximum. The slope 1.10 per log10 unit of dose has a standard error of 0.21; the dose giving 50 % response sits at $10^{0.057}$ times the central dose.

## Worked example

> [!example] Standard errors of a mean and a standard deviation from the Hessian
> Five invented replicate log2 expression values (7.9, 8.4, 8.1, 7.6, 8.5), normal model, maximum at $(\hat\mu, \hat\sigma) = (8.1, 0.3286)$ with $\hat\sigma^2 = 0.108$ ([[Gradient]]).
> 1. **Second derivatives at the maximum.** $\ell_{\mu\mu} = -n/\hat\sigma^2 = -5/0.108 = -46.30$. $\ell_{\mu\sigma} = -2\sum_i(x_i - \hat\mu)/\hat\sigma^3 = 0$, since the deviations from the mean sum to zero. $\ell_{\sigma\sigma} = n/\hat\sigma^2 - 3n\hat\sigma^2/\hat\sigma^4 = -2n/\hat\sigma^2 = -92.59$.
> 2. **Type of point.** $H = \operatorname{diag}(-46.30, -92.59)$: both eigenvalues negative, a maximum ($D = 4287 > 0$, $\ell_{\mu\mu} < 0$).
> 3. **Observed information and its inverse.** $J = -H = \operatorname{diag}(46.30, 92.59)$, so $J^{-1} = \operatorname{diag}(0.0216, 0.0108)$.
> 4. **Standard errors.** $\operatorname{SE}(\hat\mu) = \sqrt{0.0216} = 0.147 = \hat\sigma/\sqrt n$, the familiar standard error of a mean; $\operatorname{SE}(\hat\sigma) = \sqrt{0.0108} = 0.104 = \hat\sigma/\sqrt{2n}$.
> 5. **Reading.** The zero off-diagonal entry says the two estimates are uncorrelated (to this order). The curvature in $\sigma$ is twice that in $\mu$ in these units, yet $\hat\sigma$ is the less reliable estimate relative to its size: $0.104/0.329 = 32\,\%$ against $0.147/8.1 = 1.8\,\%$. With 5 replicates, a variance is poorly known; and with $n = 5$ the large-sample approximation itself is rough.

## Common misconceptions

> [!warning] "The standard error of $\hat\theta_j$ is $1/\sqrt{-H_{jj}}$"
> Only when the off-diagonal entries are zero. The correct value is the square root of the diagonal entry of the **inverse**, $\sqrt{[(-H)^{-1}]_{jj}}$. $1/\sqrt{-H_{jj}}$ is the uncertainty with every other parameter held at its estimate, which is too optimistic when estimates are correlated: in Exercise 4 (uncentered doses, correlation $-0.87$) it gives 0.249 for the intercept instead of 0.502.

> [!warning] "$\nabla f = \mathbf{0}$ and $f_{xx} < 0$, $f_{yy} < 0$: a maximum"
> The diagonal entries are curvatures along the axes only. $f = -x^2 - y^2 + 4xy$ has $f_{xx} = f_{yy} = -2$ but $D = 4 - 16 < 0$: along the diagonal $x = y$ it rises ($f = 2x^2$). A saddle can hide between the axes; use $D$ or the eigenvalues.

> [!warning] "$D = 0$ means a saddle"
> It means the test is silent. $x^4 + y^4$ (a minimum), $-x^4 - y^4$ (a maximum) and $x^3 + y^2$ (neither) all have $D = 0$ at the origin. In a likelihood, $D = 0$ at the peak usually means non-identifiable parameters (Exercise 3).

> [!warning] "Newton's method always converges fast"
> Only near the optimum and where $H$ has the right sign. From a poor start, the full step can overshoot or head for a saddle; line searches and step damping exist for that reason.

## Exercises

> [!question] Exercise 1 (L2)
> Find and classify the critical points of $f(x, y) = x^3 - 3x + y^2$ and of $g(x, y) = x^2 + xy + y^2 - 3y$.

> [!success]- Solution
> $f$: $\nabla f = (3x^2 - 3, 2y) = \mathbf{0}$ at $(1, 0)$ and $(-1, 0)$; $H = \begin{pmatrix} 6x & 0 \\ 0 & 2 \end{pmatrix}$. At $(1, 0)$, $D = 12 > 0$ and $f_{xx} = 6 > 0$: local minimum, $f = -2$. At $(-1, 0)$, $D = -12$: saddle. $g$: $\nabla g = (2x + y,\ x + 2y - 3) = \mathbf{0}$ gives $(x, y) = (-1, 2)$; $H = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$, $D = 3 > 0$, $g_{xx} = 2 > 0$, eigenvalues 3 and 1: a minimum, global because $H$ is constant and positive definite ($g$ is convex), with $g(-1, 2) = 1 - 2 + 4 - 6 = -3$.

> [!question] Exercise 2 (L2)
> In two populations, 30 of 100 and 45 of 120 sampled alleles carry a variant (invented; the joint likelihood of [[Gradient]], Exercise 3). Compute the Hessian of $\ell(p_1, p_2) = 30\ln p_1 + 70\ln(1 - p_1) + 45\ln p_2 + 75\ln(1 - p_2)$ at the maximum $(0.30, 0.375)$, the standard errors, and the standard error of the difference $\hat p_2 - \hat p_1$.

> [!success]- Solution
> $\ell_{p_1p_1} = -\frac{30}{p_1^2} - \frac{70}{(1 - p_1)^2}$, which at $\hat p_1 = 0.3$ equals $-\frac{n_1}{\hat p_1(1 - \hat p_1)} = -\frac{100}{0.21} = -476.19$; likewise $\ell_{p_2p_2} = -\frac{120}{0.375 \times 0.625} = -512$; $\ell_{p_1p_2} = 0$. The Hessian is diagonal, so $\operatorname{SE}(\hat p_1) = \sqrt{0.21/100} = 0.0458$ and $\operatorname{SE}(\hat p_2) = \sqrt{0.234375/120} = 0.0442$, the usual binomial formula. Independent samples give uncorrelated estimates, so $\operatorname{SE}(\hat p_2 - \hat p_1) = \sqrt{0.0458^2 + 0.0442^2} = 0.0637$: the difference 0.075 is only 1.2 standard errors.

> [!question] Exercise 3 (L3)
> A likelihood depends on a substitution rate $a$ and a time $b$ only through their product, approximately as $\ell(a, b) = -50\,(ab - 0.2)^2$. Compute the Hessian at the maximum point $(a, b) = (0.1, 2)$, its determinant and eigenvalues, and the eigenvector of the zero eigenvalue. Interpret.

> [!success]- Solution
> $\ell_a = -100(ab - 0.2)\,b$, $\ell_b = -100(ab - 0.2)\,a$; $\ell_{aa} = -100b^2$, $\ell_{bb} = -100a^2$, $\ell_{ab} = -100(2ab - 0.2)$. At $(0.1, 2)$, where $ab = 0.2$: $H = \begin{pmatrix} -400 & -20 \\ -20 & -1 \end{pmatrix}$, $\det H = 400 - 400 = 0$, eigenvalues $-401$ and $0$. $H(0.1, -2)^\top = (-40 + 40,\ -2 + 2) = \mathbf{0}$: the flat direction $(a, -b)$ is tangent to the curve $ab = 0.2$. Every point of that curve is an equally good maximum; only the product (the branch length) is estimated, and $J^{-1}$ does not exist. A calibration that fixes $b$ restores a definite Hessian.[^yang]

> [!question] Exercise 4 (L2, Python)
> Refit the dose-response data of the code with uncentered doses `doses = [0, 1, 2, 3, 4]` (the same experiment with dose measured from the lowest one). Use Newton's method from $(0, 0)$, then gradient ascent with $\eta = 0.01$ and $\eta = 0.02$. Compare iterations, the correlation between the two estimates, and the eigenvalues of the Hessian.

> [!success]- Solution
> ```python
> doses = [0, 1, 2, 3, 4]
>
> def newton_fit(b, tol=1e-8):
>     for k in range(50):
>         ll, g, Hl = logistic_parts(*b)
>         if math.hypot(*g) < tol:
>             return b, k, Hl
>         Hi = inv2(Hl)
>         b = (b[0] - (Hi[0][0] * g[0] + Hi[0][1] * g[1]), b[1] - (Hi[1][0] * g[0] + Hi[1][1] * g[1]))
>
> b, k, Hl = newton_fit((0.0, 0.0))
> cov = inv2([[-a for a in row] for row in Hl])
> print("Newton:", k, "iterations", [round(v, 4) for v in b], "corr", round(cov[0][1] / math.sqrt(cov[0][0] * cov[1][1]), 4))
> print("Hessian eigenvalues", np.linalg.eigvalsh(np.array(Hl)).round(2))
> print("SE of intercept: diagonal of inverse", round(math.sqrt(cov[0][0]), 4), "vs 1/sqrt(-H_00)", round(1 / math.sqrt(-Hl[0][0]), 4))
> for eta in (0.01, 0.02):
>     bg, it = (0.0, 0.0), 0
>     while it < 100_000:
>         _, g, _ = logistic_parts(*bg)
>         if math.hypot(*g) < 1e-8 or math.hypot(*g) > 1e6:
>             break
>         bg, it = (bg[0] + eta * g[0], bg[1] + eta * g[1]), it + 1
>     print("gradient ascent eta", eta, ":", it, "iterations, |grad| =", f"{math.hypot(*g):.1e}", [round(v, 4) for v in bg])
> ```
> Output:
> ```text
> Newton: 5 iterations [-2.261, 1.0995] corr -0.8679
> Hessian eigenvalues [-101.22   -3.48]
> SE of intercept: diagonal of inverse 0.5019 vs 1/sqrt(-H_00) 0.2493
> gradient ascent eta 0.01 : 568 iterations, |grad| = 9.7e-09 [-2.261, 1.0995]
> gradient ascent eta 0.02 : 100000 iterations, |grad| = 9.3e+00 [-2.3122, 1.0265]
> ```
> Newton needs 5 iterations, as before, and finds the same slope; the intercept is $-0.0621 - 2 \times 1.0995$, the same curve in shifted coordinates. Gradient ascent needs 568 steps with $\eta = 0.01$ and never converges with $\eta = 0.02$, which exceeds $2/101.2 = 0.0198$. Uncentered doses make the estimates strongly correlated ($-0.87$) and the contours elongated (eigenvalue ratio 29 against 1.4 when centered). Newton does not care; gradient methods do.

> [!question] Exercise 5 (L3)
> For a straight-line fit $y_i = \beta_0 + \beta_1x_i + \varepsilon_i$ with independent $\mathcal N(0, \sigma^2)$ errors and $\sigma$ known, show that $-H_\ell = X^\top X/\sigma^2$, so $\widehat{\operatorname{Cov}}(\hat{\boldsymbol\beta}) = \sigma^2(X^\top X)^{-1}$. For $x = 1, 2, 3, 4, 5$, compute the correlation of $\hat\beta_0$ and $\hat\beta_1$, then for the centered $x = -2, \dots, 2$.

> [!success]- Solution
> $\ell(\boldsymbol\beta) = \text{const} - \frac{1}{2\sigma^2}\lVert\mathbf{y} - X\boldsymbol\beta\rVert^2$, whose gradient is $\frac{1}{\sigma^2}X^\top(\mathbf{y} - X\boldsymbol\beta)$ ([[Gradient#Advanced (L3)]]) and Hessian $-\frac{1}{\sigma^2}X^\top X$, constant in $\boldsymbol\beta$: the log-likelihood is exactly quadratic and the covariance formula is exact. For $x = 1, \dots, 5$: $X^\top X = \begin{pmatrix} 5 & 15 \\ 15 & 55 \end{pmatrix}$, $(X^\top X)^{-1} = \frac{1}{50}\begin{pmatrix} 55 & -15 \\ -15 & 5 \end{pmatrix} = \begin{pmatrix} 1.1 & -0.3 \\ -0.3 & 0.1 \end{pmatrix}$, correlation $-0.3/\sqrt{1.1 \times 0.1} = -0.90$. Centered, $X^\top X = \operatorname{diag}(5, 10)$: correlation 0. An intercept far from the data is extrapolated through the slope, so its error is tied to the slope's.

> [!question] Exercise 6 (L3)
> (a) Show that Newton's method reaches the optimum of a quadratic $f(\boldsymbol\theta) = c + \mathbf{g}^\top(\boldsymbol\theta - \boldsymbol\theta_0) + \frac12(\boldsymbol\theta - \boldsymbol\theta_0)^\top H(\boldsymbol\theta - \boldsymbol\theta_0)$, $H$ invertible, in one step from $\boldsymbol\theta_0$. (b) Rescale the parameters, $\boldsymbol\theta = D\boldsymbol\phi$ with $D$ diagonal and invertible, and show that the Newton step expressed back in $\boldsymbol\theta$ is unchanged, whereas the gradient step changes.

> [!success]- Solution
> (a) $\nabla f(\boldsymbol\theta) = \mathbf{g} + H(\boldsymbol\theta - \boldsymbol\theta_0)$ vanishes at $\boldsymbol\theta^* = \boldsymbol\theta_0 - H^{-1}\mathbf{g}$, which is exactly the Newton step from $\boldsymbol\theta_0$ (gradient $\mathbf{g}$, Hessian $H$). (b) With $\tilde f(\boldsymbol\phi) = f(D\boldsymbol\phi)$, the chain rule gives $\nabla\tilde f = D\nabla f$ and $\tilde H = DHD$. The Newton step in $\boldsymbol\phi$ is $-(DHD)^{-1}D\nabla f = -D^{-1}H^{-1}\nabla f$; mapped back, $D$ times it is $-H^{-1}\nabla f$: the same move. The gradient step in $\boldsymbol\phi$, $-\eta D\nabla f$, maps back to $-\eta D^2\nabla f$, a different direction unless $D \propto I$. This is why centering and scaling matter for gradient descent and not for Newton.[^boyd]

## Mastery checklist

- [ ] 1 Recognized: I can write the Hessian of a function of two or three variables and state the second derivative test.
- [ ] 2 Understood: I can explain the test through the eigenvalues of $H$, read curvature along a direction as $\mathbf{u}^\top H\mathbf{u}$, and explain why the inverse of the negative Hessian of a log-likelihood approximates the covariance of the estimates.
- [ ] 3 Practiced: I classify critical points, compute standard errors from analytic or finite-difference Hessians, and implement Newton's method for a small likelihood.
- [ ] 4 Applied: I fitted a real model (a logistic regression, branch lengths in [[08-phylogenetic-engine]]) and reported standard errors and correlations from the Hessian, checking that it was negative definite.
- [ ] 5 Explained: I can teach identifiability as a flat direction of the Hessian, the invariance of Newton's method, Fisher scoring and IRLS, and the Laplace approximation.

## References

[^os4]: [[Calculus (OpenStax)]], Volume 3, ch. 4 "Differentiation of Functions of Several Variables": higher-order partial derivatives and the equality of mixed partials, and section "Maxima/Minima Problems" (critical points, saddle points, the second derivative test with $D = f_{xx}f_{yy} - f_{xy}^2$).
[^1802]: [[MIT 18.02SC - Multivariable Calculus]], differential calculus part (critical points and the second derivative test).
[^strang]: [[Introduction to Linear Algebra (Strang)]], eigenvalues and eigenvectors of symmetric matrices, positive definite matrices and the energy test $\mathbf{x}^\top A\mathbf{x} > 0$.
[^boyd]: [[Convex Optimization (Boyd)]], theory part (second-order conditions for convexity) and algorithms part (Newton's method: the Newton step as minimizer of the second-order approximation, quadratic convergence near the optimum, invariance under linear changes of coordinates).
[^18650]: [[MIT 18.650 - Statistics for Applications]], estimation part (maximum likelihood, Fisher information as the expected negative Hessian of the log-likelihood, asymptotic normality of the MLE).
[^yang]: [[Molecular Evolution (Yang)]], treatment of maximum likelihood estimation (variance-covariance matrix of the estimates from the curvature of the log-likelihood) and of molecular clock dating (rates and times confounded without calibration).
