---
aliases:
  - Lagrange Multipliers
  - Method of Lagrange Multipliers
  - Lagrangian
  - Constrained Optimization with Equality Constraints
  - Multiplicateur de Lagrange
tags:
  - type/concept
  - domain/mathematics
  - domain/statistics
  - domain/physics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Gradient]]"
  - "[[Partial Derivative]]"
  - "[[Optimization Problem]]"
  - "[[Extremum]]"
related:
  - "[[Karush-Kuhn-Tucker Conditions]]"
  - "[[Maximum Likelihood Estimation]]"
  - "[[Shannon Entropy]]"
  - "[[Boltzmann Distribution]]"
  - "[[Position Weight Matrix]]"
  - "[[Convex Function]]"
  - "[[Linear Programming]]"
  - "[[Flux Balance Analysis]]"
projects: []
sources:
  - "[[Calculus (OpenStax)]]"
  - "[[MIT 18.02SC - Multivariable Calculus]]"
  - "[[Convex Optimization (Boyd)]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[Jaynes 1957 - Information Theory and Statistical Mechanics]]"
  - "[[Yeo 2004 - Maximum Entropy Modeling of Short Sequence Motifs with Applications to RNA Splicing Signals]]"
  - "[[Information Theory, Inference, and Learning Algorithms (MacKay)]]"
  - "[[Morcos 2011 - Direct-Coupling Analysis of Residue Coevolution Captures Native Contacts Across Many Protein Families]]"
---

# Lagrange Multiplier

> [!abstract]
> A Lagrange multiplier turns "optimize $f$ while staying on the constraint $g = c$" into an unconstrained condition, $\nabla f = \lambda\nabla g$: at the optimum the objective can only improve by leaving the constraint, and $\lambda$ says by how much per unit of constraint. It proves that maximum likelihood frequencies are observed proportions and builds maximum entropy models.

## Definition

To find the extrema of a differentiable $f(\mathbf{x})$, $\mathbf{x} \in \mathbb{R}^n$, subject to $g(\mathbf{x}) = c$, solve[^os3][^1802]

$$\nabla f(\mathbf{x}) = \lambda\,\nabla g(\mathbf{x}), \qquad g(\mathbf{x}) = c,$$

> [!tip] In plain words
> Picture a path (the constraint) drawn on a hill ($f$). At its highest point the path is level, so the steepest slope of the hill points straight across it, along the same line as $\nabla g$. The number $\lambda$ is the ratio between the two arrows.

$n + 1$ equations in the $n + 1$ unknowns $\mathbf{x}, \lambda$. The number $\lambda$ is the **Lagrange multiplier**. Equivalently, look for stationary points of the **Lagrangian** $\mathcal{L}(\mathbf{x}, \lambda) = f(\mathbf{x}) - \lambda\,(g(\mathbf{x}) - c)$: $\partial\mathcal{L}/\partial\mathbf{x} = \mathbf{0}$ is the first condition, $\partial\mathcal{L}/\partial\lambda = 0$ the constraint. The method applies at points where $\nabla g \ne \mathbf{0}$, and it yields candidates, which must still be compared or classified.

## Why it matters

- **Estimating frequencies.** Nucleotide, codon, amino acid, allele frequencies and the emission and transition probabilities of a [[Hidden Markov Model]] are probabilities that must sum to 1; the maximum likelihood estimates are the observed proportions, a result proved with one multiplier per sum constraint.[^durbin1][^durbin3]
- **Maximum entropy models.** "The least committal distribution consistent with what we know" is a maximization of entropy under constraints on averages.[^jaynes] Its solutions are exponential families: the [[Boltzmann Distribution]] in physics, independent-site motif models ([[Position Weight Matrix]]), and splice-site models with pairwise constraints such as MaxEntScan.[^yeo]
- **Prices of constraints.** The multiplier measures how much the optimum would gain if the constraint were relaxed by one unit. In [[Flux Balance Analysis]] the multipliers of the mass-balance constraints are the shadow prices of metabolites ([[Linear Programming#Advanced (L3)]], [[Karush-Kuhn-Tucker Conditions]]).[^boyd]

## Core (L2)

### The picture: tangency

![[lagrange-multiplier-tangency-contours.svg]]

Walk along the constraint curve $g = c$ while watching $f$. Where the curve crosses a level set of $f$, moving along it changes $f$, so that point is not optimal. At the optimum the curve only *touches* a level set: the two are tangent. Gradients are perpendicular to level sets ([[Gradient]]), so tangency means $\nabla f$ and $\nabla g$ point along the same line: $\nabla f = \lambda\nabla g$.[^os3] Note that $\nabla f \ne \mathbf{0}$ there: unlike an unconstrained optimum ([[Extremum]]), $f$ could still increase, but only by leaving the constraint.

### The recipe

1. Write the objective $f$ and the constraint as $g(\mathbf{x}) = c$.
2. Write $\nabla f = \lambda\nabla g$ component by component.
3. Solve these equations together with $g = c$; it often helps to express every $x_i$ in terms of $\lambda$ first, then substitute into the constraint.
4. Evaluate $f$ at every candidate (and check points where $\nabla g = \mathbf{0}$, and the boundary if the domain has one), then keep the best. For a concave $f$ maximized on an affine constraint, the stationary point is the global maximum ([[Convex Function]]).

### Bio: maximum likelihood nucleotide frequencies

A sequence of $N$ bases contains $n_A, n_C, n_G, n_T$ of each. Under an independent-site model with frequencies $\mathbf{p} = (p_A, p_C, p_G, p_T)$, the log-likelihood is $\ell(\mathbf{p}) = \sum_b n_b\ln p_b$, to be maximized subject to $\sum_b p_b = 1$.

- Lagrange condition, component $b$: $\dfrac{n_b}{p_b} = \lambda$, so $p_b = n_b/\lambda$.
- Constraint: $\sum_b n_b/\lambda = 1$, so $\lambda = N$.
- Solution: $\hat p_b = n_b/N$, the observed proportions.[^durbin1]

$\ell$ is a sum of concave functions $n_b\ln p_b$, so this stationary point is the global maximum. The three-allele version is Exercise 6 of [[Gradient]]; the same derivation, with one constraint per row, gives the transition probabilities of a [[Markov Chain]] estimated from counted dinucleotides.

**What $\lambda = N$ means.** Relax the constraint to $\sum_b p_b = c$. The optimum becomes $p_b = c\,n_b/N$ and $\ell^*(c) = \sum_b n_b\ln(c\,n_b/N)$, whose derivative at $c = 1$ is $\sum_b n_b = N = \lambda$. In general:

$$\frac{d f^*}{dc} = \lambda,$$

because along the family of optima $\frac{df^*}{dc} = \nabla f\cdot\frac{d\mathbf{x}^*}{dc} = \lambda\nabla g\cdot\frac{d\mathbf{x}^*}{dc} = \lambda\frac{d}{dc}g(\mathbf{x}^*(c)) = \lambda$. The multiplier is the marginal value of the constrained resource, its **shadow price**.[^boyd]

> [!tip] In plain words
> $\lambda$ is a price: how fast the best value rises when the limit $c$ rises. With $\lambda = 50$, moving $c$ from 1 to 1.01 raises the best value by about 0.5.

### Several constraints

With constraints $g_1 = c_1, \dots, g_m = c_m$ ($m < n$, gradients linearly independent), the condition becomes $\nabla f = \sum_j \lambda_j\nabla g_j$: at the optimum, $\nabla f$ lies in the span of the constraint gradients, one multiplier per constraint.[^os3]

### Bio: maximum entropy distributions

The [[Shannon Entropy]] $H(\mathbf{p}) = -\sum_i p_i\ln p_i$ measures how spread out a distribution is.[^mackay] The **maximum entropy principle** chooses, among all distributions satisfying the known constraints, the one with the largest entropy: it encodes the constraints and nothing else.[^jaynes]

- **Only normalization**: $-\ln p_i - 1 = \lambda$ for every $i$, so all $p_i$ are equal: the uniform distribution, 2 bits for DNA, $\log_2 20 = 4.32$ bits for amino acids.
- **A fixed average** $\sum_i p_i s_i = \bar s$ of some score $s_i$: with multipliers $\lambda_0$ (normalization) and $\lambda_1$ (average), $-\ln p_i - 1 = \lambda_0 + \lambda_1 s_i$, so
$$p_i = \frac{e^{-\lambda_1 s_i}}{Z}, \qquad Z = \sum_j e^{-\lambda_1 s_j}.$$
With $s_i$ an energy, this is the Boltzmann distribution, with $\lambda_1 = 1/k_BT$ ([[Boltzmann Distribution]]).[^jaynes] With $s_b = 1$ for G and C and 0 for A and T, it is the maximum entropy genome of a given GC content (worked example).
  > [!tip] In plain words
  > Give each option a weight, multiplied by the same factor each time its score goes up by 1, then divide by the total $Z$ so that the probabilities add up to 1. A positive $\lambda_1$ favors low scores; at zero, all options are equal.

## Advanced (L3)

### Inequality constraints and zero counts

Probabilities must also satisfy $p_b \ge 0$. The Lagrange method ignored this because the solution $n_b/N$ was positive. If base $b$ was never observed, the condition $n_b/p_b = \lambda$ cannot hold and the optimum sits on the boundary, $\hat p_b = 0$, with a nonzero gradient component: the inequality constraint is **active**. The general tool is the [[Karush-Kuhn-Tucker Conditions]], which add a non-negative multiplier for each inequality and the rule that it vanishes when the inequality is slack. In practice, zero estimates are avoided by adding pseudocounts, the posterior mean under a Dirichlet prior (Exercise 2).[^durbin3]

### Checking the nature of a candidate

$\nabla f = \lambda\nabla g$ is necessary, not sufficient: it also holds at constrained minima and saddles. Second-order checks look at the curvature of the Lagrangian restricted to directions tangent to the constraint (the bordered Hessian in two variables). In statistics the shortcut is concavity: a concave objective on an affine constraint set has only maxima among its stationary points ([[Convex Function]]).

### Duality

Fixing $\lambda$ and maximizing $\mathcal{L}(\mathbf{x}, \lambda)$ over $\mathbf{x}$ without constraint gives the **dual function**; optimizing it over $\lambda$ gives bounds on the original problem, and for convex problems the bounds are tight.[^boyd] Two biological uses: maximum entropy models are fitted by optimizing over the multipliers (one per constraint) instead of over the exponentially many probabilities, and the dual of a flux balance linear program assigns a shadow price to each metabolite ([[Linear Programming#Advanced (L3)]]).

### Maximum entropy motif models

Constrain only the single-position frequencies of a motif and maximum entropy returns independent positions, a [[Position Weight Matrix]] (Exercise 5). Constrain also pairwise frequencies and the model captures dependencies between positions with far fewer parameters than the full joint distribution. Yeo and Burge used this to model human 5' splice sites (9 bases) and 3' splice sites (23 bases) from low-order marginal constraints ([[RNA Processing]]).[^yeo] Direct coupling analysis likewise starts from the single-site and pair frequencies of the columns of a protein alignment and fits a global model that separates direct residue couplings from indirect correlations, to predict contacts ([[Direct Coupling Analysis]]).[^morcos]

## Mathematical representation

- Problem: maximize $f(\mathbf{x})$ subject to $g_j(\mathbf{x}) = c_j$, $j = 1, \dots, m$.
- Lagrangian: $\mathcal{L}(\mathbf{x}, \boldsymbol\lambda) = f(\mathbf{x}) - \sum_j\lambda_j(g_j(\mathbf{x}) - c_j)$.
- First-order conditions (if the $\nabla g_j(\mathbf{x}^*)$ are linearly independent): $\nabla f(\mathbf{x}^*) = \sum_j\lambda_j\nabla g_j(\mathbf{x}^*)$, $g_j(\mathbf{x}^*) = c_j$.
- Sensitivity: $\partial f^*/\partial c_j = \lambda_j$.
- Multinomial maximum likelihood: $\max\sum_b n_b\ln p_b$ s.t. $\sum_b p_b = 1$ $\Rightarrow$ $\hat p_b = n_b/N$, $\lambda = N$.
- Maximum entropy with constraints $\sum_i p_i s_{ki} = \bar s_k$: $p_i \propto \exp(-\sum_k\lambda_k s_{ki})$, the multipliers chosen so that the constraints hold.

## Computational representation

The closed forms checked against a general constrained optimizer (`scipy.optimize.minimize` with method SLSQP, which handles equality constraints), and the multiplier checked as a sensitivity:

```python
import math

import numpy as np
from scipy.optimize import minimize

# 1. Maximum likelihood nucleotide frequencies under sum(p) = 1 (invented counts)
n = np.array([31, 19, 22, 28], dtype=float)            # A, C, G, T
N = n.sum()
p_hat = n / N                                           # Lagrange solution: p_b = n_b / N
print("Lagrange:", p_hat, " n_b / p_b =", n / p_hat)

cons = [{"type": "eq", "fun": lambda p: p.sum() - 1}]
fit = minimize(lambda p: -n @ np.log(p), x0=np.full(4, 0.25), method="SLSQP",
               bounds=[(1e-9, 1)] * 4, constraints=cons, options={"ftol": 1e-12})
print("SLSQP:   ", np.round(fit.x, 6))

# The multiplier is the sensitivity of the optimum to the constraint level c in sum(p) = c
def best_loglik(c: float) -> float:
    return float(n @ np.log(n * c / N))                 # optimum is p_b = c n_b / N
h = 1e-6
print("d l*/dc at c = 1:", round((best_loglik(1 + h) - best_loglik(1 - h)) / (2 * h), 4), " N =", N)

# 2. Maximum entropy nucleotide distribution with a fixed GC content
def entropy_bits(p) -> float:
    return -sum(x * math.log2(x) for x in p if x > 0)

g = 0.6
closed = np.array([(1 - g) / 2, g / 2, g / 2, (1 - g) / 2])            # A, C, G, T
cons_gc = cons + [{"type": "eq", "fun": lambda p: p[1] + p[2] - g}]
fit = minimize(lambda p: float(np.sum(p * np.log(p))), x0=np.array([0.1, 0.2, 0.3, 0.4]),
               method="SLSQP", bounds=[(1e-9, 1)] * 4, constraints=cons_gc, options={"ftol": 1e-12})
print("closed form:", closed, " SLSQP:", np.round(fit.x, 5))
print(f"entropy {entropy_bits(closed):.4f} bits (uniform: {entropy_bits([0.25] * 4):.1f}),"
      f" -lambda_1 = ln(p_GC / p_AT) = {math.log(closed[1] / closed[0]):.4f}")
```

```text
Lagrange: [0.31 0.19 0.22 0.28]  n_b / p_b = [100. 100. 100. 100.]
SLSQP:    [0.31 0.19 0.22 0.28]
d l*/dc at c = 1: 100.0  N = 100.0
closed form: [0.2 0.3 0.3 0.2]  SLSQP: [0.2 0.3 0.3 0.2]
entropy 1.9710 bits (uniform: 2.0), -lambda_1 = ln(p_GC / p_AT) = 0.4055
```

The ratio $n_b/p_b$ is the same for all four bases (the Lagrange condition), and equals the numerical derivative of the optimal log-likelihood with respect to the constraint level. The `bounds` keep the optimizer away from $\ln 0$: the inequality constraints the analytic solution did not need.

## Worked example

> [!example] The most random genome with 60 % GC
> Find the nucleotide distribution of maximum entropy with GC content $g = 0.6$.
>
> 1. **Problem**: maximize $H = -\sum_b p_b\ln p_b$ subject to $p_A + p_C + p_G + p_T = 1$ and $p_C + p_G = 0.6$.
> 2. **Lagrangian**: $\mathcal{L} = H - \lambda_0(\sum_b p_b - 1) - \lambda_1(p_C + p_G - 0.6)$.
> 3. **Conditions**: $-\ln p_b - 1 - \lambda_0 - \lambda_1 s_b = 0$, with $s_b = 1$ for C, G and 0 for A, T. So $p_A = p_T = e^{-1-\lambda_0}$ and $p_C = p_G = e^{-1-\lambda_0-\lambda_1}$: bases with the same score get the same probability.
> 4. **Constraints**: $2p_C = 0.6$ gives $p_C = p_G = 0.3$; then $2p_A = 0.4$ gives $p_A = p_T = 0.2$. The multiplier: $e^{-\lambda_1} = 0.3/0.2$, $\lambda_1 = -\ln 1.5 = -0.405$ (negative: the constraint pushes probability toward GC).
> 5. **Entropy**: $H = -2(0.3\log_2 0.3) - 2(0.2\log_2 0.2) = 1.971$ bits, slightly below the 2 bits of the uniform distribution: a GC constraint costs only 0.03 bits per base. This distribution is the natural null model for scanning a GC-rich genome for motifs: it reproduces the composition and assumes nothing else.

## Common misconceptions

> [!warning] "At a constrained optimum the gradient is zero"
> At the optimum $\nabla f = \lambda\nabla g$, generally nonzero: in the figure $\nabla\ell = (10, 10)$. Setting $\nabla\ell = \mathbf{0}$ for $\sum_b n_b\ln p_b$ has no solution at all, since the log-likelihood grows without bound if the frequencies are not forced to sum to 1.

> [!warning] "The multiplier is an auxiliary variable to throw away"
> $\lambda$ is the derivative of the optimal value with respect to the constraint level. In economics and in flux balance analysis it is the shadow price of a resource; in maximum entropy models the multipliers are the parameters of the fitted distribution.

> [!warning] "Solving the Lagrange equations gives the maximum"
> The equations give candidates: maxima, minima and saddles of $f$ along the constraint. Compare values, use concavity, or check second-order conditions.

> [!warning] "Lagrange multipliers handle positivity constraints"
> Equalities only. Inequalities such as $p_b \ge 0$ or flux bounds need the [[Karush-Kuhn-Tucker Conditions]]; the Lagrange solution is valid only if it happens to satisfy them, as with nonzero counts.

## Exercises

> [!question] Exercise 1 (L2)
> Maximize $f(x, y) = xy$ subject to $x + y = 10$. Find $\lambda$ and check that it equals $df^*/dc$ for the constraint $x + y = c$.

> [!success]- Solution
> $\nabla f = (y, x) = \lambda(1, 1)$: $x = y = \lambda$; the constraint gives $x = y = 5$, $\lambda = 5$, $f^* = 25$. For general $c$, $x = y = c/2$ and $f^*(c) = c^2/4$, so $df^*/dc = c/2 = 5$ at $c = 10$: one more unit of budget raises the optimum by about 5 ($f^*(11) = 30.25$).

> [!question] Exercise 2 (L2)
> With pseudocounts $a_b > 0$ (a Dirichlet prior), the frequencies maximize $\sum_b(n_b + a_b)\ln p_b$ subject to $\sum_b p_b = 1$. Derive the estimate. Compute it for counts $(n_A, n_C, n_G, n_T) = (5, 0, 3, 2)$ with $a_b = 1$.

> [!success]- Solution
> The same derivation with $n_b + a_b$ in place of $n_b$: $\hat p_b = \frac{n_b + a_b}{N + A}$, $A = \sum_b a_b$, $\lambda = N + A$. Here $N = 10$, $A = 4$: $\hat{\mathbf{p}} = (6, 1, 4, 3)/14 = (0.429, 0.071, 0.286, 0.214)$. The unseen C gets a small positive probability instead of the boundary value 0, which would make any future sequence containing C impossible.[^durbin3]

> [!question] Exercise 3 (L2)
> Show that with only the normalization constraint the maximum entropy distribution over $K$ states is uniform, and give its entropy for DNA and for amino acids. Why is it a maximum and not a minimum?

> [!success]- Solution
> $\partial\mathcal{L}/\partial p_i = -\ln p_i - 1 - \lambda = 0$ gives the same $p_i = e^{-1-\lambda}$ for all $i$, so $p_i = 1/K$ and $H = \ln K$, i.e. $\log_2 4 = 2$ bits for DNA and $\log_2 20 = 4.32$ bits for amino acids. $H$ is a sum of the strictly concave functions $-p\ln p$, so the stationary point on the affine constraint set is the unique maximum; the minimum entropy, 0, is at the vertices of the simplex (one state with probability 1), where no Lagrange condition holds.

> [!question] Exercise 4 (L3)
> Derive the form $p_i \propto e^{-\lambda_1 s_i}$ of the maximum entropy distribution with a fixed mean $\sum_i p_i s_i = \bar s$, and show that $\bar s$ is a decreasing function of $\lambda_1$, so that each attainable mean corresponds to exactly one multiplier.

> [!success]- Solution
> Stationarity of $\mathcal{L} = -\sum p_i\ln p_i - \lambda_0(\sum p_i - 1) - \lambda_1(\sum p_i s_i - \bar s)$ gives $\ln p_i = -1 - \lambda_0 - \lambda_1 s_i$, so $p_i = e^{-\lambda_1 s_i}/Z(\lambda_1)$ after normalization. Then $\bar s(\lambda_1) = \sum_i s_ie^{-\lambda_1 s_i}/Z$ and $\frac{d\bar s}{d\lambda_1} = -\left(\sum_i p_is_i^2 - \bar s^2\right) = -\operatorname{Var}_p(s) < 0$ unless all $s_i$ are equal. The mean decreases strictly from $\max_i s_i$ ($\lambda_1 \to -\infty$) to $\min_i s_i$ ($\lambda_1 \to +\infty$): one multiplier per mean, findable by bisection (Exercise 6).[^jaynes]

> [!question] Exercise 5 (L3)
> A motif has $L$ positions. Show that the maximum entropy distribution $p(\mathbf{x})$ over sequences $\mathbf{x} = (x_1, \dots, x_L)$, subject to fixed single-position frequencies $\sum_{\mathbf{x}: x_i = b} p(\mathbf{x}) = f_i(b)$ for all $i, b$, is the independent-site model $p(\mathbf{x}) = \prod_i f_i(x_i)$, a [[Position Weight Matrix]].

> [!success]- Solution
> One multiplier $\lambda_{ib}$ per constraint (normalization is implied by the marginals). Stationarity: $-\ln p(\mathbf{x}) - 1 - \sum_i\lambda_{i,x_i} = 0$, so $p(\mathbf{x}) = e^{-1}\prod_i e^{-\lambda_{i,x_i}}$: a product of one factor per position. A product distribution has marginals proportional to its factors, so matching the constraints gives $p(\mathbf{x}) = \prod_i f_i(x_i)$. Maximum entropy adds no dependence that the constraints do not require; to model dependencies between positions, pairwise constraints must be added, as in MaxEntScan.[^yeo]

> [!question] Exercise 6 (L3, Python)
> Four states have invented energies $E = (0, 1, 2, 3)$ in units of $k_BT$. Find by bisection the multiplier $\lambda$ such that the maximum entropy distribution $p_i \propto e^{-\lambda E_i}$ has mean energy 0.8, and give the probabilities. Compare with the uniform mean.

> [!success]- Solution
> ```python
> import math
> E = [0.0, 1.0, 2.0, 3.0]          # invented energies of four states, in units of k_B T
> target = 0.8
>
> def mean_energy(lam: float) -> float:
>     w = [math.exp(-lam * e) for e in E]
>     return sum(e * wi for e, wi in zip(E, w)) / sum(w)
>
> lo, hi = -20.0, 20.0               # mean_energy decreases with lam
> for _ in range(100):
>     mid = (lo + hi) / 2
>     lo, hi = (mid, hi) if mean_energy(mid) > target else (lo, mid)
> lam = (lo + hi) / 2
> w = [math.exp(-lam * e) for e in E]
> p = [wi / sum(w) for wi in w]
> print(f"lambda = {lam:.4f}", [round(x, 4) for x in p], round(mean_energy(lam), 6), "uniform mean:", sum(E) / 4)
> # lambda = 0.6185 [0.5037, 0.2714, 0.1462, 0.0788] 0.8 uniform mean: 1.5
> ```
> The uniform distribution has mean 1.5; asking for 0.8 requires a positive multiplier, $\lambda = 0.6185$, which tilts probability geometrically toward low energies (each step up in energy multiplies the probability by $e^{-0.6185} = 0.539$). Fitting a maximum entropy model always has this shape: solve for the multipliers that reproduce the constraints.

## Mastery checklist

- [ ] 1 Recognized: I can state the condition $\nabla f = \lambda\nabla g$ with the constraint, and write a Lagrangian.
- [ ] 2 Understood: I can explain the tangency picture, why the gradient is not zero at a constrained optimum, and what the multiplier measures.
- [ ] 3 Practiced: I derive maximum likelihood frequencies (with and without pseudocounts) and maximum entropy distributions by hand, and check them with a constrained optimizer.
- [ ] 4 Applied: I can recognize the multinomial estimate inside HMM training and motif models, and use maximum entropy reasoning to build a composition-matched null model for a real genome.
- [ ] 5 Explained: I can teach the sensitivity interpretation, the limits of the method (inequalities, zero counts, second-order checks) and how maximum entropy connects PWMs, MaxEntScan and the Boltzmann distribution.

## References

[^os3]: [[Calculus (OpenStax)]], Volume 3, ch. 4 "Differentiation of Functions of Several Variables" (Lagrange multipliers: the method for one and for two constraints, with its geometric justification).
[^1802]: [[MIT 18.02SC - Multivariable Calculus]], differential calculus part (constrained optimization with Lagrange multipliers).
[^boyd]: [[Convex Optimization (Boyd)]], theory part (duality: the Lagrangian, the dual function, strong duality for convex problems, and the sensitivity interpretation of optimal multipliers).
[^durbin1]: [[Biological Sequence Analysis (Durbin)]], ch. 1 "Introduction" (maximum likelihood estimates of probabilities are the observed frequencies).
[^durbin3]: [[Biological Sequence Analysis (Durbin)]], ch. 3 "Markov chains and hidden Markov models" (parameter estimation from counts, with pseudocounts to avoid zero probabilities).
[^jaynes]: [[Jaynes 1957 - Information Theory and Statistical Mechanics]], *Physical Review* 106(4):620-630: the maximum entropy estimate from partial knowledge, and statistical mechanics derived from it.
[^yeo]: [[Yeo 2004 - Maximum Entropy Modeling of Short Sequence Motifs with Applications to RNA Splicing Signals]], *J Comput Biol* 11(2-3):377-394: maximum entropy distributions consistent with low-order marginal constraints, applied to human 5' (9-base) and 3' (23-base) splice sites.
[^mackay]: [[Information Theory, Inference, and Learning Algorithms (MacKay)]], probability and entropy part (Shannon entropy of a distribution).
[^morcos]: [[Morcos 2011 - Direct-Coupling Analysis of Residue Coevolution Captures Native Contacts Across Many Protein Families]], *PNAS* 108(49):E1293-E1301: direct-coupling analysis of single-site and pair frequencies of a multiple sequence alignment.
