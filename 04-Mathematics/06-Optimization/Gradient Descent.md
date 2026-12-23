---
aliases:
  - Steepest Descent
  - Gradient Method
  - Batch Gradient Descent
  - Learning Rate
  - Descente de gradient
tags:
  - type/algorithm
  - domain/mathematics
  - domain/computer-science
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Gradient]]"
  - "[[Optimization Problem]]"
  - "[[Convex Function]]"
  - "[[Partial Derivative]]"
related:
  - "[[Stochastic Gradient Descent]]"
  - "[[Newton's Method]]"
  - "[[Hessian Matrix]]"
  - "[[Logistic Regression]]"
  - "[[Neural Network]]"
  - "[[Maximum Likelihood Estimation]]"
  - "[[Least Squares]]"
  - "[[Condition Number]]"
projects: []
sources:
  - "[[Convex Optimization (Boyd)]]"
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[MIT 6.036 - Introduction to Machine Learning]]"
  - "[[MIT 18.065 - Matrix Methods in Data Analysis, Signal Processing, and Machine Learning]]"
  - "[[Introduction to Linear Algebra (Strang)]]"
---

# Gradient Descent

> [!abstract]
> Gradient descent minimizes a differentiable loss by repeatedly taking a small step against its gradient; with a well-chosen step size (learning rate) it fits logistic regressions and trains the neural networks used on omics data, and its loss curve tells you when the step is wrong.

## Problem

- **Input**: a differentiable objective $f : \mathbb{R}^p \to \mathbb{R}$ (a loss or a negative log-likelihood) and a way to compute its gradient $\nabla f$; a starting point $\boldsymbol\beta_0$; a step-size rule; a tolerance.
- **Output**: a point $\hat{\boldsymbol\beta}$ with $\lVert\nabla f(\hat{\boldsymbol\beta})\rVert$ below the tolerance: an approximate stationary point, which is the global minimum when $f$ is convex ([[Convex Function]]).
- **Biological use**: fitting [[Logistic Regression]] to classify samples (tumor versus normal) from gene expression; training [[Neural Network|neural networks]] on sequences, expression matrices or images, where the loss has millions of parameters and only gradients are affordable.[^isl][^6036]

## Intuition

The gradient points in the direction of steepest increase, so $-\nabla f$ is the direction of steepest local decrease ([[Gradient#Steepest ascent and contours]]). Gradient descent walks downhill by small steps, recomputing the slope after each one. The step size $\eta$, called the **learning rate** in machine learning, decides everything: too small and the walk takes forever; too large and each step overshoots the valley floor and lands higher on the opposite wall. On elongated valleys the steepest direction points across the valley rather than along it, producing the zigzag of the contour figure in [[Gradient#Bio: the step of gradient descent]]:

![[gradient-descent-elliptical-contours.svg]]

## Mathematical formulation

**Update.** For $k = 0, 1, 2, \dots$

$$\boldsymbol\beta_{k+1} = \boldsymbol\beta_k - \eta_k\,\nabla f(\boldsymbol\beta_k), \qquad \eta_k > 0.$$

> [!tip] In plain words
> From the current point, move against the direction in which $f$ rises fastest, and start again. For the square of a number, starting at 10 with $\eta = 0.1$, the slope is 20, so the step is 2: the next points are 8, then 6.4.

**Why a small step decreases $f$.** Suppose the curvature of $f$ is bounded, $\nabla^2 f \preceq MI$ ([[Hessian Matrix]]). Taylor's theorem then gives the quadratic upper bound $f(\mathbf{z}) \le f(\boldsymbol\beta) + \nabla f(\boldsymbol\beta)^\top(\mathbf{z} - \boldsymbol\beta) + \frac M2\lVert\mathbf{z} - \boldsymbol\beta\rVert^2$. With $\mathbf{z} = \boldsymbol\beta - \eta\mathbf{g}$ and $\mathbf{g} = \nabla f(\boldsymbol\beta)$:

$$f(\boldsymbol\beta - \eta\mathbf{g}) \le f(\boldsymbol\beta) - \eta\left(1 - \frac{M\eta}{2}\right)\lVert\mathbf{g}\rVert^2.$$

> [!tip] In plain words
> This guarantees a minimum descent. A longer step gains more at first, but the bend of the ground, at most $M$, eats part of the gain. With $M = 2$, $\eta = 0.5$ and a gradient of size 4, $f$ drops by at least 4.

Any $0 < \eta < 2/M$ guarantees a decrease; $\eta = 1/M$ guarantees the largest one in this bound, $\lVert\mathbf{g}\rVert^2/(2M)$.

**Speed.** If in addition $f$ is $m$-strongly convex ($\nabla^2 f \succeq mI$, $m > 0$), then $\lVert\nabla f(\boldsymbol\beta)\rVert^2 \ge 2m\,(f(\boldsymbol\beta) - f^*)$.[^boyd] Combined with the decrease above at $\eta = 1/M$:

$$f(\boldsymbol\beta_{k+1}) - f^* \le \left(1 - \frac mM\right)\bigl(f(\boldsymbol\beta_k) - f^*\bigr), \qquad \text{so} \qquad f(\boldsymbol\beta_k) - f^* \le \left(1 - \frac1\kappa\right)^k\bigl(f(\boldsymbol\beta_0) - f^*\bigr),$$

with $\kappa = M/m$ the [[Condition Number]] of the problem. The error falls geometrically (**linear convergence**: a straight line on a log scale), and about $\kappa\ln(1/\varepsilon)$ iterations reduce it by a factor $\varepsilon$.[^boyd]

> [!tip] In plain words
> At each step, the gap to the best value $f^*$ shrinks by at least a fixed fraction. With $\kappa = 10$, at least 10 % of the remaining gap disappears each time, so after 22 steps less than 10 % of the first gap is left.

**Logistic regression.** For the mean negative log-likelihood $f(\boldsymbol\beta) = \frac1n\sum_i[\ln(1 + e^{\eta_i}) - y_i\eta_i]$, $\eta_i = \mathbf{x}_i^\top\boldsymbol\beta$:

$$\nabla f = \frac1n X^\top(\mathbf{p} - \mathbf{y}), \qquad \nabla^2 f = \frac1n X^\top WX, \quad W = \operatorname{diag}(p_i(1 - p_i)),$$

with $p_i = \sigma(\eta_i)$ ([[Gradient#Advanced (L3)]]). Since $p(1 - p) \le 1/4$, $M = \lambda_{max}(X^\top X)/(4n)$ bounds the curvature everywhere, which gives a safe step $\eta = 1/M$ computed from the design matrix alone.

> [!tip] In plain words
> For each case, $\mathbf{p} - \mathbf{y}$ is the predicted probability minus what happened (0 or 1). The gradient averages these gaps, each weighted by the value of the variable. The weights in $W$ are largest for undecided cases, where $p_i$ is near one half.

## Algorithm

```text
GRADIENT-DESCENT(f, grad, beta, tol, max_iter)
  for k = 0 .. max_iter - 1:
      g <- grad(beta)
      if |g| < tol: return beta                      # stopping rule
      t <- t0                                         # backtracking (Armijo) line search
      while f(beta - t g) > f(beta) - alpha t |g|^2:  # 0 < alpha < 0.5
          t <- t / 2
      beta <- beta - t g
  return beta                                         # not converged: inspect the loss curve
```

Three rules for the step size:[^boyd]

1. **Fixed** $\eta$: safe below $2/M$ when $M$ is known (as for logistic regression), otherwise tuned by trial.
2. **Backtracking line search** (Armijo rule): start from a generous $t_0$ and halve until the actual decrease is at least a fraction $\alpha$ of the decrease predicted by the gradient. It adapts to the local curvature and needs no $M$.
3. **Schedules and adaptive rules**: a decreasing $\eta_k$, momentum or per-parameter steps, used when gradients are noisy ([[Stochastic Gradient Descent]]).[^18065]

## Complexity

| | Time | Space |
|---|---|---|
| One iteration, logistic regression ($n$ samples, $p$ features) | $O(np)$: one pass over the data | $O(p)$ beyond the data |
| Iterations to accuracy $\varepsilon$, strongly convex | $O(\kappa\log(1/\varepsilon))$ | |
| [[Newton's Method]], one iteration | $O(np^2 + p^3)$: form and solve with the Hessian | $O(p^2)$ |
| Newton, iterations near the optimum | $O(\log\log(1/\varepsilon))$ (quadratic convergence) | |

Gradient descent wins when $p$ is large (a neural network with millions of weights cannot store a Hessian) or the problem is well conditioned; Newton wins for a few dozen well-scaled parameters.

## Implementation

Logistic regression of an invented tumor/normal label on the standardized log-expression of two genes (60 samples), fitted from $\boldsymbol\beta = \mathbf{0}$ with several fixed steps and with backtracking:

```python
import math
import random

def make_data(n: int = 60, seed: int = 7):
    """Invented: standardized log-expression of two genes per sample; label 1 = tumor, drawn from a logistic model."""
    rng = random.Random(seed)
    X, y = [], []
    for _ in range(n):
        a, b = rng.gauss(0, 1), rng.gauss(0, 1)
        p = 1 / (1 + math.exp(-(-0.5 + 2.0 * a - 1.0 * b)))
        X.append((1.0, a, b))                   # intercept, gene A, gene B
        y.append(1 if rng.random() < p else 0)
    return X, y

def sigmoid(z: float) -> float:
    return 1 / (1 + math.exp(-z)) if z >= 0 else math.exp(z) / (1 + math.exp(z))

def loss(beta, X, y):
    """Mean negative log-likelihood: ln(1 + e^eta) - y * eta, computed without overflow."""
    total = 0.0
    for xi, yi in zip(X, y):
        eta = sum(b * x for b, x in zip(beta, xi))
        total += max(eta, 0.0) + math.log1p(math.exp(-abs(eta))) - yi * eta
    return total / len(y)

def grad(beta, X, y):
    g = [0.0] * len(beta)
    for xi, yi in zip(X, y):
        r = sigmoid(sum(b * x for b, x in zip(beta, xi))) - yi       # residual p_i - y_i
        for j, x in enumerate(xi):
            g[j] += r * x
    return [gj / len(y) for gj in g]

def smoothness(X):
    """M = lambda_max(X^T X) / (4n) bounds the Hessian of the mean loss (power iteration)."""
    p, n = len(X[0]), len(X)
    A = [[sum(x[i] * x[j] for x in X) / (4 * n) for j in range(p)] for i in range(p)]
    v = [1.0] * p
    for _ in range(200):
        w = [sum(A[i][j] * v[j] for j in range(p)) for i in range(p)]
        norm = math.sqrt(sum(c * c for c in w))
        v = [c / norm for c in w]
    return norm

def descend(X, y, rule, tol=1e-6, max_iter=3000):
    """Gradient descent from beta = 0. rule: a fixed step size, or "armijo" for backtracking
    from t = 16 (halve t until loss(beta - t g) <= loss(beta) - 0.3 t |g|^2). Stops when |g| < tol."""
    beta, trace, evals = [0.0] * len(X[0]), [], 0
    for k in range(max_iter):
        g = grad(beta, X, y)
        gg = sum(c * c for c in g)
        if math.sqrt(gg) < tol:
            return beta, k, evals, trace
        if rule == "armijo":
            f0, t = loss(beta, X, y), 16.0
            while True:
                evals += 1
                if loss([b - t * gj for b, gj in zip(beta, g)], X, y) <= f0 - 0.3 * t * gg:
                    break
                t /= 2
        else:
            t = rule
        beta = [b - t * gj for b, gj in zip(beta, g)]
        trace.append(loss(beta, X, y))
    return beta, max_iter, evals, trace

X, y = make_data()
M = smoothness(X)
print(f"n = {len(y)}, tumors = {sum(y)}, M = {M:.4f}, safe step 1/M = {1 / M:.3f}")
for label, rule in (("0.1/M", 0.1 / M), ("1/M", 1 / M), ("2/M", 2 / M), ("4/M", 4 / M), ("40/M", 40 / M), ("armijo", "armijo")):
    beta, k, evals, trace = descend(X, y, rule)
    status = f"converged in {k} iterations" if k < 3000 else "no convergence in 3000"
    print(f"{label:6s} {status:26s} loss {trace[-1]:.6f}  beta {[round(b, 3) for b in beta]}"
          + (f"  ({evals} trial steps)" if rule == "armijo" else ""))
print("40/M, first losses:", [round(v, 3) for v in descend(X, y, 40 / M, max_iter=8)[3]])
```

```text
n = 60, tumors = 30, M = 0.2588, safe step 1/M = 3.864
0.1/M  converged in 838 iterations loss 0.433732  beta [-0.206, 2.525, -0.92]
1/M    converged in 78 iterations loss 0.433732  beta [-0.206, 2.525, -0.92]
2/M    converged in 35 iterations loss 0.433732  beta [-0.206, 2.525, -0.92]
4/M    no convergence in 3000     loss 0.483601  beta [-1.084, 2.777, -1.069]
40/M   no convergence in 3000     loss 2.686153  beta [-0.561, 36.831, -15.553]
armijo converged in 20 iterations loss 0.433732  beta [-0.206, 2.525, -0.92]  (29 trial steps)
40/M, first losses: [3.019, 2.116, 1.508, 1.345, 6.615, 17.807, 5.336, 4.097]
```

The fitted coefficients $(-0.206, 2.525, -0.920)$ recover the signs and rough sizes of the invented generating model $(-0.5, 2, -1)$. In practice the same fit is one call to a library (scikit-learn's `LogisticRegression`, or `scipy.optimize.minimize` with the loss and gradient above); writing it once by hand is how you learn to read its warnings.

### Reading the loss curve

![[gradient-descent-learning-rate-loss-curves.svg]]

| Symptom on the loss curve | Diagnosis | Remedy |
|---|---|---|
| Straight descending line on a log scale | linear convergence, as theory predicts | none; stop at the tolerance |
| Decreasing but very slowly | $\eta$ too small, or ill-conditioned problem | larger $\eta$ or line search; standardize the features (Exercise 6) |
| Flat plateau above the optimum, loss alternating between two values | $\eta$ too large for the curvature near the optimum: the iterates bounce across the valley | smaller $\eta$, line search |
| Jagged, increasing, `inf` or `nan` | $\eta$ far too large; overflow in $e^{\eta}$ or $\ln 0$ | much smaller $\eta$; compute $\ln(1 + e^z)$ stably (as above) |
| Loss tends to 0 while coefficients keep growing | no finite minimizer: perfectly separated classes | add a penalty (Exercise 5) |

## Worked example

> [!example] Two steps by hand: one gene, four samples (invented)
> Expression $x = (-2, -1, 1, 2)$, labels $y = (0, 1, 0, 1)$, model $p_i = \sigma(\beta x_i)$ without intercept, loss $f(\beta) = \frac14\sum_i[\ln(1 + e^{\beta x_i}) - y_i\beta x_i]$.
>
> 1. **Safe step**: $M = \sum_i x_i^2/(4n) = 10/16 = 0.625$, so $\eta = 1/M = 1.6$.
> 2. **At $\beta_0 = 0$**: all $p_i = 0.5$, $f = \ln 2 = 0.6931$, and $f'(0) = \frac14\sum_i(p_i - y_i)x_i = \frac14[0.5(-2) - 0.5(-1) + 0.5(1) - 0.5(2)] = -0.25$. Step: $\beta_1 = 0 - 1.6 \times (-0.25) = 0.4$.
> 3. **At $\beta_1 = 0.4$**: $p = (0.310, 0.401, 0.599, 0.690)$, $f = 0.6421$, $f'(0.4) = \frac14[0.310(-2) - 0.599(-1) + 0.599(1) - 0.310(2)] = -0.0107$. Step: $\beta_2 = 0.4 + 1.6 \times 0.0107 = 0.4171$, $f = 0.6420$.
> 4. **Convergence**: the derivative shrinks about tenfold per step here, and `descend` reaches $|f'| < 10^{-6}$ after 6 iterations at $\hat\beta = 0.4196$. The gene is weakly associated with the label: two of four samples contradict the trend.

## Limitations

> [!warning] Local minima and saddle points
> On a nonconvex loss (neural networks, mixture models) gradient descent stops at whatever stationary point it reaches; results depend on the initialization and on randomness ([[Optimization Problem#Local versus global]]).

> [!warning] Ill-conditioning and scale
> The number of iterations grows with $\kappa$. A gene measured in raw counts next to one in standardized units can make $\kappa$ millions and the fit useless after thousands of steps (Exercise 6). Gradient descent is not invariant to rescaling the parameters, unlike [[Newton's Method]] ([[Hessian Matrix#Advanced (L3)]]).

> [!warning] No minimizer
> When the classes are perfectly separable, which is the rule rather than the exception with more genes than samples, the logistic loss has no finite minimizer: the coefficients grow without bound and the fit is unstable.[^isl] Gradient descent does not fail loudly; it just keeps going (Exercise 5).

> [!warning] Non-differentiable or constrained problems
> The lasso penalty $\lvert\beta_j\rvert$ has no gradient at 0, and constraints (probabilities, non-negative rates) are ignored by the plain update. Use reparameterization, projected or proximal variants, or coordinate descent ([[Lasso]]).

## Variants and successors

- [[Stochastic Gradient Descent]]: the gradient of a random mini-batch replaces the full gradient; the standard way to train deep models on millions of reads or cells.[^18065]
- **Momentum and adaptive steps** (heavy ball, Nesterov, Adam): reuse past gradients to damp the zigzag and adapt the step per parameter ([[Stochastic Gradient Descent]]).
- **Projected and proximal gradient**: take the step, then project back onto the feasible set or apply the penalty's proximal map ([[Convex Optimization]]).
- [[Newton's Method]] and quasi-Newton methods (BFGS, L-BFGS): rescale the gradient by (an approximation of) the inverse Hessian, removing the dependence on $\kappa$ near the optimum.
- **Backpropagation**: not an optimizer but the way to compute $\nabla f$ for a neural network efficiently, which gradient descent then uses ([[Neural Network]]).[^isl]

## Advanced (L3)

**Global bound versus local curvature.** The step $1/M$ is safe everywhere because $M$ bounds the curvature everywhere. Near the optimum, the Hessian of the example has largest eigenvalue $0.142 < M = 0.259$ (the fitted $p_i(1 - p_i)$ are below $1/4$), so steps up to $2/0.142 = 14.05$ still converge locally: $2/M = 7.73$ converged in 35 iterations, while $4/M = 15.46$ exceeds the local threshold and the iterates settle into a two-point cycle, the orange plateau of the figure. Line search finds such large steps automatically, which is why it beat every fixed step.

**Preconditioning.** Gradient descent in new coordinates $\boldsymbol\beta = D\boldsymbol\phi$ is gradient descent with the matrix $D^2$ applied to the gradient. Standardizing features is the cheapest preconditioner; Newton's method is the ideal one ($D^2 = H^{-1}$); quasi-Newton and adaptive methods sit in between.[^boyd]

**Deep learning.** Neural network losses are nonconvex, yet gradient methods with random initialization train them well in practice; this is the setting of modern models of sequences, expression and structure.[^isl][^6036][^strang] Theory explaining why is an active research area; the practical tools remain this note's: learning-rate choice, loss-curve diagnosis, feature scaling and regularization.

## Exercises

> [!question] Exercise 1 (L2)
> For $f(x, y) = 2x^2 + 8y^2$, give $m$, $M$ and the safe step $1/M$. Take one step from $(1, 1)$ with $\eta = 1/M$. By what factor does the error in $x$ shrink per step, and how many steps reduce it below $10^{-6}$?

> [!success]- Solution
> $\nabla f = (4x, 16y)$, Hessian $\operatorname{diag}(4, 16)$: $m = 4$, $M = 16$, $\eta = 1/16$. From $(1, 1)$: $\nabla f = (4, 16)$, new point $(1 - 0.25, 1 - 1) = (0.75, 0)$. The $y$ error vanishes in one step (the step is exactly $1/\text{curvature}$ in $y$), but $x$ is multiplied by $1 - 4/16 = 0.75$ per step: $0.75^k < 10^{-6}$ needs $k > \ln(10^{-6})/\ln(0.75) = 48.02$, so 49 steps. The slow direction, with curvature $m$, sets the pace: $\kappa = 4$.

> [!question] Exercise 2 (L2)
> Four runs from this note printed these losses. Diagnose each: (a) 0.6658, 0.6422, 0.6218, 0.6042, ..., still 0.4337 + $10^{-4}$ after 200 iterations; (b) after 3,000 iterations: 0.48562, 0.48360, 0.48562, 0.48360; (c) 3.019, 2.116, 1.508, 1.345, 6.615, 17.807, ...; (d) 0.0421, 0.0058, 0.00062, 0.000062 after 10, 100, 1,000, 10,000 iterations, while the slope grows by about 2.2 per tenfold more iterations.

> [!success]- Solution
> (a) Steady but slow decrease: step too small or ill-conditioned features; increase $\eta$, use a line search, standardize. (b) Two-point cycle on a plateau: $\eta$ too large for the curvature near the optimum; decrease it. (c) Erratic and increasing: $\eta$ far too large. (d) The loss goes to 0 while the coefficients diverge: the classes are separated and there is no finite maximum likelihood estimate; add a penalty or report the separation (Exercise 5).

> [!question] Exercise 3 (L2)
> Derive $\nabla f = \frac1n X^\top(\mathbf{p} - \mathbf{y})$ for the mean logistic loss, then show that $\nabla^2 f \preceq \frac{\lambda_{max}(X^\top X)}{4n}I$.

> [!success]- Solution
> For one sample, $\frac{d}{d\eta}[\ln(1 + e^\eta) - y\eta] = \sigma(\eta) - y = p - y$, and $\partial\eta_i/\partial\beta_j = x_{ij}$, so $\partial f/\partial\beta_j = \frac1n\sum_i(p_i - y_i)x_{ij}$: the vector $\frac1n X^\top(\mathbf{p} - \mathbf{y})$. Differentiating again, $\sigma' = \sigma(1 - \sigma)$ gives $\nabla^2 f = \frac1n X^\top WX$. For any $\mathbf{v}$, $\mathbf{v}^\top X^\top WX\mathbf{v} = \sum_i p_i(1 - p_i)(\mathbf{x}_i^\top\mathbf{v})^2 \le \frac14\lVert X\mathbf{v}\rVert^2 \le \frac14\lambda_{max}(X^\top X)\lVert\mathbf{v}\rVert^2$, since $p(1 - p) \le 1/4$.

> [!question] Exercise 4 (L3)
> Prove the linear rate $f(\boldsymbol\beta_{k+1}) - f^* \le (1 - m/M)(f(\boldsymbol\beta_k) - f^*)$ for $\eta = 1/M$, using the decrease bound and $\lVert\nabla f\rVert^2 \ge 2m(f - f^*)$. How many iterations reduce the error by $10^{-6}$ when $\kappa = 1.5$, and when $\kappa = 9 \times 10^6$?

> [!success]- Solution
> The decrease bound at $\eta = 1/M$ gives $f(\boldsymbol\beta_{k+1}) \le f(\boldsymbol\beta_k) - \frac{1}{2M}\lVert\nabla f(\boldsymbol\beta_k)\rVert^2 \le f(\boldsymbol\beta_k) - \frac mM(f(\boldsymbol\beta_k) - f^*)$; subtract $f^*$ from both sides. Iterations: $k \ge \ln(10^{-6})/\ln(1 - 1/\kappa)$, about 13 for $\kappa = 1.5$ and about $\kappa\ln(10^6) = 1.2 \times 10^8$ for $\kappa = 9 \times 10^6$. Both are upper bounds, but they explain Exercise 6.

> [!question] Exercise 5 (L3, Python)
> Run `descend` with $\eta = 1/M$ on the separable data $x = (-2, -1, 1, 2)$, $y = (0, 0, 1, 1)$ with an intercept, for 10, 100, 1,000 and 10,000 iterations (`tol=0.0`). Then add a ridge penalty $\frac{0.1}{2}\lVert\boldsymbol\beta\rVert^2$ to the loss and repeat.

> [!success]- Solution
> ```python
> Xs, ys = [(1.0, -2.0), (1.0, -1.0), (1.0, 1.0), (1.0, 2.0)], [0, 0, 1, 1]
> Ms = smoothness(Xs)
> for steps in (10, 100, 1000, 10000):
>     beta, k, _, tr = descend(Xs, ys, 1 / Ms, tol=0.0, max_iter=steps)
>     print(steps, [round(v, 3) for v in beta], f"{tr[-1]:.2e}")
>
> def ridge_descend(X, y, lam, eta, steps):
>     beta = [0.0] * len(X[0])
>     for _ in range(steps):
>         g = [gj + lam * bj for gj, bj in zip(grad(beta, X, y), beta)]
>         beta = [bj - eta * gj for bj, gj in zip(beta, g)]
>     return beta
>
> for steps in (1000, 10000):
>     print("ridge", steps, [round(v, 4) for v in ridge_descend(Xs, ys, 0.1, 1 / (Ms + 0.1), steps)])
> ```
> ```text
> 10 [0.0, 2.516] 4.21e-02
> 100 [0.0, 4.468] 5.77e-03
> 1000 [0.0, 6.697] 6.17e-04
> 10000 [0.0, 8.989] 6.24e-05
> ridge 1000 [0.0, 1.4578]
> ridge 10000 [0.0, 1.4578]
> ```
> Without a penalty the slope grows by about 2.2 per tenfold more iterations and the loss falls toward 0: the infimum is not attained, and the "estimate" depends on when you stop. The ridge term makes the loss strongly convex ([[Convex Function#Advanced (L3)]]); the fit converges to a finite slope 1.4578 and stays there.

> [!question] Exercise 6 (L3, Python)
> Replace gene A by a raw-scale version $500 + 100a$ (a count-like scale, invented) and fit with $\eta = 1/M$ for at most 5,000 iterations. Compare the condition number of $X^\top X/n$ and the final loss with the standardized design.

> [!success]- Solution
> ```python
> import numpy as np
> X, y = make_data()
> Xraw = [(1.0, 500 + 100 * a, b) for _, a, b in X]
> for name, D in (("standardized", X), ("raw", Xraw)):
>     A = np.array(D)
>     ev = np.linalg.eigvalsh(A.T @ A / len(A))
>     beta, k, _, tr = descend(D, y, 1 / smoothness(D), max_iter=5000)
>     print(name, "kappa(X^T X / n) =", f"{ev[-1] / ev[0]:.3g}", "iterations:", k, "loss:", round(tr[-1], 6))
> ```
> ```text
> standardized kappa(X^T X / n) = 1.52 iterations: 78 loss: 0.433732
> raw kappa(X^T X / n) = 9.05e+06 iterations: 5000 loss: 0.687408
> ```
> The model and its optimum are the same (a linear change of coordinates), but the raw design has $\kappa \approx 9 \times 10^6$: the safe step is tiny for the intercept-gene A direction, and after 5,000 iterations the loss has barely moved from $\ln 2 = 0.693$. Centering and scaling the features first is part of the algorithm.

## Mastery checklist

- [ ] 1 Recognized: I can write the update $\boldsymbol\beta \leftarrow \boldsymbol\beta - \eta\nabla f$ and say what the learning rate controls.
- [ ] 2 Understood: I can explain why steps below $2/M$ decrease the loss, and why convergence speed depends on the condition number.
- [ ] 3 Practiced: I implement gradient descent with a fixed step, a backtracking line search and a stopping rule, and fit a logistic regression with it.
- [ ] 4 Applied: on real expression data, I standardize features, choose or tune the learning rate from loss curves, and recognize separation and non-convergence.
- [ ] 5 Explained: I can teach the diagnosis table, the trade-off with Newton's method, and why stochastic and adaptive variants are used for neural networks.

## References

[^boyd]: [[Convex Optimization (Boyd)]], algorithms part (unconstrained minimization: descent methods, the gradient method, exact and backtracking line search, convergence analysis under strong convexity and the role of the condition number; Newton's method).
[^isl]: [[An Introduction to Statistical Learning (James)]], Python edition: classification chapter (logistic regression; instability of its estimates when the classes are well separated) and deep learning chapter (fitting a neural network by gradient descent and backpropagation).
[^6036]: [[MIT 6.036 - Introduction to Machine Learning]]: learning formulated as optimization; gradient-based training of classifiers and neural networks.
[^18065]: [[MIT 18.065 - Matrix Methods in Data Analysis, Signal Processing, and Machine Learning]], optimization part; lecture 25 "Stochastic Gradient Descent" (verified by title).
[^strang]: [[Introduction to Linear Algebra (Strang)]], 6th ed., final chapters on optimization and learning from data.
