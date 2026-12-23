---
aliases:
  - Mathematical Program
  - Mathematical Optimization Problem
  - Objective Function
  - Feasible Set
  - Global Optimum
  - Local Optimum
  - Problème d'optimisation
tags:
  - type/concept
  - domain/mathematics
  - domain/computer-science
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Extremum]]"
  - "[[Multivariable Function]]"
  - "[[Gradient]]"
related:
  - "[[Convex Function]]"
  - "[[Gradient Descent]]"
  - "[[Newton's Method]]"
  - "[[Lagrange Multiplier]]"
  - "[[Linear Programming]]"
  - "[[Maximum Likelihood Estimation]]"
  - "[[Least Squares]]"
  - "[[Sequence Alignment]]"
  - "[[Combinatorial Optimization]]"
  - "[[Local Search]]"
projects:
  - "[[04-alignment-engine]]"
  - "[[08-phylogenetic-engine]]"
sources:
  - "[[Convex Optimization (Boyd)]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[Inferring Phylogenies (Felsenstein)]]"
  - "[[Felsenstein 1981 - Evolutionary Trees from DNA Sequences]]"
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Orth 2010 - What Is Flux Balance Analysis]]"
---

# Optimization Problem

> [!abstract]
> An optimization problem asks for the values of some decision variables that make an objective as small (or as large) as possible while respecting constraints; writing the problem down precisely tells you whether the answer a program returns is the best possible one or only the best nearby.

## Definition

An **optimization problem** in standard form is[^boyd-theory]

$$\begin{aligned} \text{minimize}\quad & f_0(\mathbf{x}) \\ \text{subject to}\quad & f_i(\mathbf{x}) \le 0, \quad i = 1, \dots, m, \\ & h_j(\mathbf{x}) = 0, \quad j = 1, \dots, p. \end{aligned}$$

> [!tip] In plain words
> Among all the choices $\mathbf{x}$ that respect every rule, find the one that makes $f_0$ smallest. A rule says that some quantity is at most zero, or exactly zero. A limit such as "at most 10" fits this mold by subtracting 10.

- $\mathbf{x} \in \mathbb{R}^n$ are the **decision variables** (the unknowns we choose).
- $f_0$ is the **objective** (cost, loss); maximizing $g$ is minimizing $f_0 = -g$.
- $f_i \le 0$ and $h_j = 0$ are the inequality and equality **constraints**.
- The **feasible set** is the set of $\mathbf{x}$ that satisfy every constraint. The **optimal value** $p^*$ is the infimum of $f_0$ over it; a feasible $\mathbf{x}^*$ with $f_0(\mathbf{x}^*) = p^*$ is a (global) **optimum**. A feasible point is a **local optimum** if it is optimal among the feasible points within some distance $R > 0$ of it.[^boyd-theory]

## Why it matters

Fitting, aligning and inferring are all optimizations, with different variables and very different guarantees:

| Bio problem | Decision variables | Objective | Constraints | Feasible set |
|---|---|---|---|---|
| Global alignment ([[Needleman-Wunsch Algorithm]]) | the alignment (a path in the DP grid) | maximize the score | valid alignment of both sequences | finite but huge |
| Straight-line fit ([[Linear Regression]]) | intercept and slope | minimize the squared error | none | $\mathbb{R}^2$ |
| Nucleotide frequencies ([[Maximum Likelihood Estimation]]) | $p_A, p_C, p_G, p_T$ | maximize the log-likelihood | $p_b \ge 0$, $\sum_b p_b = 1$ | a simplex |
| Branch lengths of a fixed tree | one length per branch | maximize the tree likelihood | lengths $\ge 0$ | an orthant |
| Tree topology ([[Maximum Likelihood Phylogenetics]]) | the tree | maximize the likelihood | binary tree on the $n$ taxa | finite, $(2n - 5)!!$ trees |
| [[Flux Balance Analysis]] | reaction fluxes | maximize growth | steady state, flux bounds | a polytope |

An alignment program maximizes a score over all alignments, and dynamic programming returns the global optimum ([[04-alignment-engine]]).[^durbin2] Least squares minimizes the sum of squared residuals and has a closed-form optimum ([[Least Squares]]).[^isl] A likelihood tree program maximizes the likelihood over trees and branch lengths ([[08-phylogenetic-engine]]): the branch lengths are optimized numerically, the topology by searching among trees, and no program can promise the global optimum on large data.[^felsenstein81][^felsenstein] [[Flux Balance Analysis]] maximizes an objective such as growth subject to the steady-state mass balance, a [[Linear Programming|linear program]].[^orth] Knowing which kind of problem a tool solves tells you how much to trust its output.

## Core (L2)

### Four ingredients

1. **Variables**: what the algorithm is allowed to change. In model fitting they are the parameters, not the data.
2. **Objective**: one number per candidate. A likelihood is maximized; a loss, a cost or a negative log-likelihood is minimized. Since $\ln$ is increasing, maximizing $L(\theta)$ and minimizing $-\ln L(\theta)$ have the same solutions ([[Extremum]], [[Likelihood Function]]).
3. **Constraints**: what the variables must satisfy: probabilities are non-negative and sum to 1, branch lengths and concentrations are non-negative, fluxes respect enzyme capacities.
4. **Feasible set**: the candidates left after the constraints. It may be empty (**infeasible** problem, $p^* = +\infty$), unbounded in the direction of improvement ($p^* = -\infty$), or such that $p^*$ is approached but never reached.[^boyd-theory]

### Local versus global

![[objective-local-global-constrained-minima.svg]]

The invented objective $f(x) = x^4 - 4x^2 + x$ has three critical points, where $f'(x) = 4x^3 - 8x + 1 = 0$: local minima at $x = -1.473$ ($f = -5.444$) and $x = 1.347$ ($f = -2.619$), and a local maximum at $x = 0.126$. On $\mathbb{R}$ the global minimum is $-1.473$. Restrict the variable to the feasible set $[-1, 2]$ and the picture changes:

- $-1.473$ is no longer feasible;
- the candidates are the interior critical points ($0.126$, $1.347$) and the two **boundary points** ($-1$, $2$);
- the smallest value is $f(-1) = -4$, at the boundary, where $f'(-1) = 5 \ne 0$.

Two lessons follow. An interior optimum of a differentiable objective has a zero gradient ([[Gradient]]), but an optimum on the boundary of the feasible set need not: there a constraint is **active**, and the tool is a [[Lagrange Multiplier]] (equalities) or the [[Karush-Kuhn-Tucker Conditions]] (inequalities). And a local method, which only looks downhill from where it stands ([[Gradient Descent]], [[Newton's Method]]), returns the minimum of the basin it starts in: started left of $0.126$ it ends at $-1.473$, right of it at $1.347$ (code below).

### Does an optimum exist?

A continuous objective on a closed and bounded feasible set attains its minimum and its maximum (the extreme value theorem in several variables; [[Extremum]]). Without these conditions an optimum can fail to exist even when the problem looks harmless: $e^{-x}$ on $\mathbb{R}$ has infimum 0 and no minimizer. The worked example below shows the same failure in a real estimation problem.

### Continuous versus discrete

When the variables are real numbers, calculus gives local information (gradients, curvature). When they are discrete structures (alignments, trees, subsets of genes), there is no gradient, and the feasible set is finite but astronomically large. Two sequences of length $n$ have about $\binom{2n}{n} \approx 2^{2n}/\sqrt{\pi n}$ global alignments,[^durbin2] and there are $(2n - 5)!! = 3 \times 5 \times \cdots \times (2n - 5)$ unrooted binary trees on $n$ taxa, since the $k$-th taxon can be attached to any of the $2k - 5$ branches of a tree on $k - 1$ taxa.[^felsenstein] Enumeration is hopeless beyond a few dozen taxa ($2.8 \times 10^{74}$ trees for 50). Alignment escapes this because the score decomposes over prefixes, which [[Dynamic Programming]] exploits to find the global optimum exactly; tree search has no such decomposition and relies on heuristic moves ([[Local Search]], [[Phylogenetic Tree Search]]).

## Advanced (L3)

### Problem class decides the guarantee

```mermaid
flowchart TD
    A["Formulate: variables,<br/>objective, constraints"] --> B{"Variables discrete?"}
    B -->|yes| C{"Objective decomposes<br/>into subproblems?"}
    C -->|yes| D["Dynamic programming<br/>(alignment): global optimum"]
    C -->|no| E["Integer programming or heuristic search<br/>(tree topology): often only local"]
    B -->|no| F{"Convex objective and<br/>convex feasible set?"}
    F -->|yes| G["Any local method:<br/>local = global"]
    F -->|no| H["Local method from several starts:<br/>no certificate"]
```

The decisive property for continuous problems is convexity: for a convex objective on a convex feasible set, every local minimum is global ([[Convex Function]], [[Convex Optimization]]).[^boyd-theory] Least squares, logistic regression and linear programs are convex; mixture models, neural networks and tree likelihoods over topologies are not.

### Reformulation is part of the work

The same question can be posed in forms that are easier or harder to solve.

- **Removing constraints by reparameterization**: optimize $\ln t$ instead of a positive branch length $t$, or logits instead of probabilities; the optimum is unchanged ([[Maximum Likelihood Estimation#Advanced (L3)]]).
- **Penalties as soft constraints**: ridge regression and the lasso minimize the squared error plus a penalty on the coefficients, which is equivalent to minimizing the squared error under a bound on the size of the coefficients ([[Lasso]]).[^isl]
- **Ties and ridges**: the optimum need not be unique. Co-optimal alignments, alternative optimal flux distributions in [[Flux Balance Analysis]] and non-identifiable parameters (a likelihood ridge) all mean that "the" solution is a set, and that the value returned depends on the algorithm.

### What a numerical answer certifies

A solver stops when local conditions hold (small gradient, feasible point, no improving move). That certifies a local optimum at best. Global claims need an argument: convexity, an exact algorithm, or at least agreement between many independent starts. Exercise 4 measures how often random starts find the global minimum of the toy objective.

## Mathematical representation

- Problem: $p^* = \inf\{f_0(\mathbf{x}) : \mathbf{x} \in \mathcal{F}\}$, with $\mathcal{F} = \{\mathbf{x} : f_i(\mathbf{x}) \le 0,\ h_j(\mathbf{x}) = 0\}$; conventions $p^* = +\infty$ if $\mathcal{F} = \emptyset$, $p^* = -\infty$ if $f_0$ is unbounded below on $\mathcal{F}$.[^boyd-theory]
- Solution set: $\operatorname{argmin}_{\mathbf{x} \in \mathcal{F}} f_0(\mathbf{x}) = \{\mathbf{x}^* \in \mathcal{F} : f_0(\mathbf{x}^*) = p^*\}$, possibly empty or with several elements.
- Local optimum: $\mathbf{x} \in \mathcal{F}$ and $\exists R > 0$: $f_0(\mathbf{x}) \le f_0(\mathbf{z})$ for all $\mathbf{z} \in \mathcal{F}$ with $\lVert\mathbf{z} - \mathbf{x}\rVert \le R$.
- Equivalences: $\operatorname{argmax} g = \operatorname{argmin}(-g)$; $\operatorname{argmin} f_0 = \operatorname{argmin} \phi \circ f_0$ for any strictly increasing $\phi$.
- Interior necessary condition: if $\mathbf{x}^*$ is a local optimum in the interior of $\mathcal{F}$ and $f_0$ is differentiable, $\nabla f_0(\mathbf{x}^*) = \mathbf{0}$.

## Computational representation

Critical points of the toy objective, the constrained optimum on $[-1, 2]$, the basins of a local method, and the size of two discrete feasible sets:

```python
import math

def f(x: float) -> float:
    """Invented one-parameter objective with two local minima."""
    return x**4 - 4 * x**2 + x

def df(x: float) -> float:
    return 4 * x**3 - 8 * x + 1

# 1. Critical points: sign changes of f' on a grid, refined by bisection
grid = [-3 + i / 1000 for i in range(6001)]
roots = []
for a, b in zip(grid, grid[1:]):
    if df(a) * df(b) < 0:
        lo, hi = a, b
        for _ in range(60):
            mid = (lo + hi) / 2
            lo, hi = (mid, hi) if df(lo) * df(mid) > 0 else (lo, mid)
        roots.append((lo + hi) / 2)
for r in roots:
    kind = "minimum" if 12 * r**2 - 8 > 0 else "maximum"
    print(f"x = {r:+.4f}   f(x) = {f(r):+.4f}   local {kind}")

# 2. The same objective on the feasible set [-1, 2]: interior critical points and both ends
lo, hi = -1.0, 2.0
candidates = [lo, hi] + [r for r in roots if lo <= r <= hi]
best = min(candidates, key=f)
print("candidates:", [(round(c, 4), round(f(c), 4)) for c in candidates])
print(f"constrained optimum: x = {best}, f = {f(best)}, f'(x) = {df(best)}")

# 3. A local method returns the minimum of the basin where it starts
def descend(x: float, eta: float = 0.01, steps: int = 2000) -> float:
    for _ in range(steps):
        x -= eta * df(x)
    return x

print({x0: round(descend(x0), 4) for x0 in (-2.0, -0.5, 0.0, 0.5, 2.0)})

# 4. Discrete feasible sets grow explosively
def unrooted_binary_trees(n: int) -> int:
    """(2n - 5)!! = 3 * 5 * ... * (2n - 5) labelled unrooted binary trees on n >= 3 leaves."""
    return math.prod(range(3, 2 * n - 4, 2))

for n in (4, 10, 20, 50):
    print(f"{n} taxa: {unrooted_binary_trees(n):.3e} trees")
for n in (10, 100, 300):
    print(f"two sequences of length {n}: C(2n, n) = {math.comb(2 * n, n):.3e}")
```

```text
x = -1.4730   f(x) = -5.4442   local minimum
x = +0.1260   f(x) = +0.0627   local maximum
x = +1.3470   f(x) = -2.6186   local minimum
candidates: [(-1.0, -4.0), (2.0, 2.0), (0.126, 0.0627), (1.347, -2.6186)]
constrained optimum: x = -1.0, f = -4.0, f'(x) = 5.0
{-2.0: -1.473, -0.5: -1.473, 0.0: -1.473, 0.5: 1.347, 2.0: 1.347}
4 taxa: 3.000e+00 trees
10 taxa: 2.027e+06 trees
20 taxa: 2.216e+20 trees
50 taxa: 2.838e+74 trees
two sequences of length 10: C(2n, n) = 1.848e+05
two sequences of length 100: C(2n, n) = 9.055e+58
two sequences of length 300: C(2n, n) = 1.351e+179
```

Solvers take the same ingredients as arguments: in `scipy.optimize.minimize`, the objective is a Python function, the variables a starting vector, and the constraints `bounds` and `constraints` objects; `scipy.optimize.linprog` takes the vectors and matrices of a linear program.

## Worked example

> [!example] Formulating the Jukes-Cantor distance, and a problem without a solution
> Two aligned sequences of $n = 1{,}000$ sites differ at $k$ sites (invented counts). Under the JC69 model, a site differs with probability $q(d) = \frac34(1 - e^{-4d/3})$, where $d \ge 0$ is the expected number of substitutions per site ([[Maximum Likelihood Estimation#Bio: the Jukes-Cantor distance]]).
>
> 1. **Variable**: $d$. **Objective**: maximize $\ell(d) = k\ln q(d) + (n - k)\ln(1 - q(d))$. **Constraint**: $d \ge 0$. **Feasible set**: $[0, \infty)$, not bounded, so existence is not automatic.
> 2. **$k = 180$**: $\ell(0.1) = -506.94$, $\ell(0.2058) = -471.39$, $\ell(0.5) = -553.75$. The maximum is interior, where $q(d) = k/n$: $\hat d = -\frac34\ln(1 - \frac43 \times 0.18) = 0.2058$.
> 3. **$k = 780$**: $q(d) < 3/4$ for every finite $d$, but $k/n = 0.78$. Now $\ell$ increases forever: $\ell(1) = -639.85$, $\ell(3) = -532.03$, $\ell(10) = -529.38$, approaching the supremum $k\ln\frac34 + (n - k)\ln\frac14 = -529.38$ as $d \to \infty$. The problem is feasible and bounded, yet has **no optimum**.
> 4. **Interpretation**: the sequences are saturated (more different than random sequences are expected to be). An optimizer would return a huge, meaningless $d$ or stop at its upper bound; the correct output is "distance not estimable".

## Common misconceptions

> [!warning] "The program found the optimum"
> Most numerical optimizers certify only a local optimum. Unless the problem is convex or the algorithm is exact (dynamic programming for alignment, a linear program solver), the returned value is the best point in one basin. Phylogenetic programs return the best tree they visited.

> [!warning] "At the optimum, the derivative is zero"
> Only at an interior optimum of a differentiable objective. With constraints the optimum often sits on the boundary (non-negative frequencies, flux bounds), where the gradient is not zero; in the figure $f'(-1) = 5$.

> [!warning] "Every well-posed problem has a solution"
> A feasible, bounded problem can still have no minimizer when the feasible set is not closed and bounded: the saturated JC69 distance, logistic regression on perfectly separated classes ([[Gradient Descent]]), or a variance parameter that tends to 0.

> [!warning] "Constraints are details to add after the fit"
> The constraints define what a valid answer is. Fitting frequencies without $\sum_b p_b = 1$, or concentrations without positivity, solves a different problem whose optimum may be biologically impossible.

## Exercises

> [!question] Exercise 1 (L2)
> Name the decision variables, objective, constraints and feasible set, and say whether the problem is continuous or discrete: (a) estimating $V_{max}$ and $K_M$ from measured enzyme velocities by least squares ([[Michaelis-Menten Kinetics]]); (b) choosing the best global alignment of two proteins under BLOSUM62 with linear gap penalties; (c) estimating the 20 amino acid frequencies of a proteome by maximum likelihood.

> [!success]- Solution
> (a) Variables $V_{max}, K_M$; objective: minimize $\sum_i (v_i - \frac{V_{max}s_i}{K_M + s_i})^2$; constraints $V_{max} > 0$, $K_M > 0$; feasible set an open quadrant of $\mathbb{R}^2$; continuous, and not convex in general ([[Nonlinear Least Squares]]). (b) Variable: the alignment; objective: maximize the sum of substitution scores minus gap penalties; constraint: each residue of each sequence appears exactly once, in order; feasible set finite; discrete, solved exactly by dynamic programming. (c) Variables $p_1, \dots, p_{20}$; objective: maximize $\sum_a n_a\ln p_a$; constraints $p_a \ge 0$, $\sum_a p_a = 1$; feasible set the 19-dimensional simplex; continuous, solved by a [[Lagrange Multiplier]].

> [!question] Exercise 2 (L2)
> Find the global minimum and maximum of $f(x) = x^3 - 3x$ on $[-2, 3]$. What happens on $\mathbb{R}$?

> [!success]- Solution
> $f'(x) = 3x^2 - 3 = 0$ at $x = \pm 1$: $f(-1) = 2$ (local maximum), $f(1) = -2$ (local minimum). Boundaries: $f(-2) = -8 + 6 = -2$, $f(3) = 27 - 9 = 18$. Global minimum $-2$, attained at **two** points, $x = 1$ (interior) and $x = -2$ (boundary); global maximum $18$ at $x = 3$, a boundary point where $f'(3) = 24 \ne 0$. On $\mathbb{R}$ the function is unbounded in both directions: $p^* = -\infty$ for minimization, and the local extrema are not global.

> [!question] Exercise 3 (L2, Python)
> A likelihood is a product of per-site probabilities. Compute $0.25^{1000}$ in Python, and $\ln(0.25^{1000})$ without forming the product. Why do programs minimize the negative log-likelihood rather than maximize the likelihood itself?

> [!success]- Solution
> ```python
> import math
> print(0.25 ** 1000, 1000 * math.log(0.25), 1000 * math.log10(0.25))
> # 0.0 -1386.2943611198905 -602.0599913279624
> ```
> The product is $10^{-602}$, far below the smallest positive double (about $10^{-308}$): it underflows to 0, and every candidate would have the same "likelihood". The logarithm turns the product into a sum of moderate numbers, and since $\ln$ is increasing the optimum is unchanged. Minimizing $-\ell$ instead of maximizing $\ell$ is the convention of minimization software.

> [!question] Exercise 4 (L3, Python)
> Run the local method `descend` from 50 starting points drawn uniformly in $[-2.2, 2.2]$ (seed 42). How often is the global minimum found? Predict the answer from the figure, and relate it to restarting a phylogenetic tree search.

> [!success]- Solution
> ```python
> import random
> rng = random.Random(42)
> ends = [round(descend(rng.uniform(-2.2, 2.2)), 3) for _ in range(50)]
> print({e: ends.count(e) for e in sorted(set(ends))})   # {-1.473: 26, 1.347: 24}
> ```
> The basin of the global minimum is the interval left of the local maximum $0.126$, a fraction $(0.126 + 2.2)/4.4 = 0.53$ of the starting range: 26 of 50 starts. With one start, the chance of missing the global minimum is 47 %; with $r$ independent starts it is $0.47^r$. Tree searches face the same arithmetic with unknown, usually much smaller basins, which is why programs offer several independent searches and why agreement between them is evidence, not proof.

> [!question] Exercise 5 (L3)
> Classify each problem as infeasible, unbounded, solvable, or feasible and bounded without an optimum: (a) minimize $x$ subject to $x \ge 1$ and $x \le 0$; (b) minimize $-\ln x$ subject to $x > 0$; (c) minimize $(x - 2)^2$ subject to $0 \le x \le 1$; (d) minimize the logistic regression loss when one gene's expression perfectly separates tumors from normal samples.

> [!success]- Solution
> (a) Infeasible: no $x$ satisfies both constraints, $p^* = +\infty$. (b) Unbounded: $-\ln x \to -\infty$ as $x \to \infty$, $p^* = -\infty$. (c) Solvable: the unconstrained minimizer 2 is infeasible, the constrained optimum is the boundary point $x = 1$, $p^* = 1$. (d) Feasible and bounded below by 0, but the loss tends to 0 only as the coefficient tends to infinity, so no finite minimizer exists; the remedy is to change the problem, for instance with a penalty ([[Gradient Descent]], [[Convex Function]]).

## Mastery checklist

- [ ] 1 Recognized: I can name the decision variables, objective, constraints and feasible set of a fitting or alignment problem.
- [ ] 2 Understood: I can explain the difference between a local and a global optimum, and why a boundary optimum need not have a zero gradient.
- [ ] 3 Practiced: I can find and compare all candidates (critical points and boundary points) of a one- or two-variable problem, by hand and in Python.
- [ ] 4 Applied: in [[04-alignment-engine]] and [[08-phylogenetic-engine]], I can state which problem each component solves and whether its result is a global or a local optimum.
- [ ] 5 Explained: I can teach how the problem class (convex, linear, discrete with decomposition, nonconvex) determines the guarantee, and recognize problems that have no solution.

## References

[^boyd-theory]: [[Convex Optimization (Boyd)]], theory part (optimization problems: standard form, feasibility, optimal value, global and local optimality; convex problems, whose local optima are global).
[^durbin2]: [[Biological Sequence Analysis (Durbin)]], ch. 2 "Pairwise alignment" (alignment as maximization of a score, dynamic programming, number of possible alignments).
[^isl]: [[An Introduction to Statistical Learning (James)]], Python edition: linear regression (least-squares fitting) and the regularization chapter (ridge and lasso as penalized and as constrained problems).
[^felsenstein81]: [[Felsenstein 1981 - Evolutionary Trees from DNA Sequences]], *J Mol Evol* 17(6):368-376: maximum likelihood trees from DNA sequences.
[^felsenstein]: [[Inferring Phylogenies (Felsenstein)]], counting trees and searching tree space (heuristic search, local optima).
[^orth]: [[Orth 2010 - What Is Flux Balance Analysis]], *Nature Biotechnology*: steady-state mass balance $S\mathbf{v} = \mathbf{0}$ and the optimization of an objective under flux bounds.
