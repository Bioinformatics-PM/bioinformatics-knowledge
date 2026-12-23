---
aliases:
  - Steady State
  - Equilibrium Point
  - Equilibrium (dynamics)
  - Point fixe
  - État stationnaire
tags:
  - type/concept
  - domain/mathematics
  - domain/biology
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Ordinary Differential Equation]]"
  - "[[Dynamical System]]"
  - "[[Derivative]]"
  - "[[Function]]"
related:
  - "[[Phase Line]]"
  - "[[Linear Stability Analysis]]"
  - "[[Nullcline]]"
  - "[[Root Finding]]"
  - "[[Homeostasis]]"
  - "[[Bistability]]"
  - "[[SIR Model]]"
  - "[[Basic Reproduction Number]]"
  - "[[Flux Balance Analysis]]"
  - "[[Quasi-Steady-State Approximation]]"
  - "[[Bifurcation]]"
projects: []
sources:
  - "[[Nonlinear Dynamics and Chaos (Strogatz)]]"
  - "[[Mathematical Biology (Murray)]]"
  - "[[MIT 8.591J - Systems Biology]]"
  - "[[Anatomy and Physiology 2e (OpenStax)]]"
  - "[[Orth 2010 - What Is Flux Balance Analysis]]"
---

# Fixed Point

> [!abstract]
> A fixed point is a state where every rate of change is zero, so a system placed there stays there forever; finding the steady states of a model means solving $f(x^*) = 0$, by algebra, by drawing, or numerically.

## Definition

For a dynamical system $\dot{\mathbf x} = \mathbf f(\mathbf x)$, a **fixed point** (equilibrium, steady state) is a state $\mathbf x^*$ with $\mathbf f(\mathbf x^*) = \mathbf 0$; the constant function $\mathbf x(t) = \mathbf x^*$ is then a solution.[^strogatz] For a map $\mathbf x_{n+1} = \mathbf g(\mathbf x_n)$ the condition is different: $\mathbf g(\mathbf x^*) = \mathbf x^*$.[^strogatz] Whether nearby states approach a fixed point (stable) or leave it (unstable) is a separate question ([[Phase Line]], [[Linear Stability Analysis]]).

## Why it matters

- **Reading steady-state data.** If expression levels of unperturbed cells are treated as steady states of production and first-order decay, then $m^* = k/\gamma$: a level is a ratio of synthesis to degradation, and one measurement cannot tell a strongly transcribed unstable mRNA from a weakly transcribed stable one (Exercise 1).
- **Homeostasis.** A regulated variable fluctuates around a set point that negative feedback restores;[^ap] in a model, the set point is a stable fixed point of the control loop ([[Homeostasis]]).
- **Epidemics.** The disease-free equilibrium, the state with no infected individuals, is a fixed point of every epidemic model; an outbreak is possible when it is unstable, which is what $R_0 > 1$ expresses ([[SIR Model]], [[Basic Reproduction Number]]).[^murray]
- **Metabolic networks.** [[Flux Balance Analysis]] imposes $S\mathbf v = \mathbf 0$, each internal metabolite produced as fast as it is consumed: a fixed-point condition on fluxes (Frontier).[^orth]
- **Computation.** Finding the steady states of a model is [[Root Finding]]; `scipy.optimize.brentq` and `fsolve` are the usual tools, and their failure modes (missed roots, dependence on the initial guess) matter in practice.

## Core (L2)

### A balance of rates

Setting $\dot x = 0$ says that production equals removal, not that nothing happens: at the mRNA steady state, molecules are still made at rate $k$ and degraded at rate $\gamma m^*$. Simple models are solved by algebra:

| Model | Equation | Fixed points |
|---|---|---|
| production-degradation | $\dot m = k - \gamma m$ | $m^* = k/\gamma$ |
| logistic growth[^strogatz] | $\dot N = rN(1 - N/K)$ | $N^* = 0$ and $N^* = K$ |
| mRNA-protein ([[Dynamical System]]) | $\dot m = k_m - \gamma_m m$, $\dot p = k_p m - \gamma_p p$ | $\big(k_m/\gamma_m,\ k_p k_m/(\gamma_m \gamma_p)\big)$ |
| autoactivating gene[^gore] | $\dot x = \dfrac{\alpha x^2}{K^2 + x^2} - \gamma x$ | $0$, and the roots of $\gamma x^2 - \alpha x + \gamma K^2 = 0$ |

In the last model, a protein at level $x$ activates its own gene cooperatively (a [[Hill Function]] with coefficient 2, maximal rate $\alpha$, half-activation level $K$) and is removed at rate $\gamma$ ([[Feedback Loop]]). Factoring out $x$ gives $x^* = 0$ or $\alpha x = \gamma(K^2 + x^2)$.

### Graphically: where two curves cross

Plot production and removal against $x$: fixed points are their intersections.

![[fixed-point-rate-balance.svg]]

With $\alpha = K = 1$ and $\gamma = 0.4$ (invented), the line meets the sigmoid at $0$, $0.5$ and $2$. Between $0.5$ and $2$ production wins and $x$ rises; above $2$ removal wins. With faster removal ($\gamma = 0.6$, dashed) the only crossing left is $x^* = 0$ (Worked example).

### Numerically: root finding

Most models have no algebraic solution. Scan for sign changes of $f$, then refine each bracket by bisection or [[Newton's Method]] ([[Root Finding]]). Two traps: a root where $f$ touches zero without crossing it (a double root) shows no sign change, and two roots closer than the scan spacing can cancel out.

### Several variables

All equations must vanish at once. In two dimensions, each equation $f_i = 0$ is a curve (a [[Nullcline]], Stage 3) and the fixed points are their intersections. Substitution often reduces the problem to one variable: for the switch written with mRNA and protein, $\dot m = p^2/(1+p^2) - m$ and $\dot p = m - 0.4p$, the second equation gives $m = 0.4p$, and the first then reduces to the one-variable condition above (code below).

### The disease-free equilibrium

In the SIR model with mass-action transmission, $\dot S = -\beta SI$, $\dot I = \beta SI - \gamma I$, $\dot R = \gamma I$, with transmission rate $\beta$ and recovery rate $\gamma$.[^murray][^strogatz] $\dot S = 0$ and $\dot R = 0$ both require $I = 0$, which also makes $\dot I = 0$: every state with $I^* = 0$ is a fixed point, a whole line of them. The **disease-free equilibrium** is $(N, 0, 0)$. Near it, $S \approx N$ and $\dot I \approx (\beta N - \gamma)\,I$, so a few infected individuals start an outbreak when $R_0 = \beta N/\gamma > 1$.[^murray] The fixed point exists for every parameter value; only its stability depends on $R_0$.

### Steady state is not chemical equilibrium

A fixed point of a kinetic model only says that production and removal balance; the flux through the variable can be large. At thermodynamic equilibrium, by contrast, each reaction is balanced by its own reverse ([[Detailed Balance]]). A constant mRNA level, made by transcription and removed by degradation, is a steady state of the model but an equilibrium of neither reaction.

## Advanced (L3)

### How fixed points move: sensitivity

Let $\theta$ be a parameter. Differentiating $f(x^*(\theta), \theta) = 0$ gives $f_x\, \dfrac{dx^*}{d\theta} + f_\theta = 0$, so

$$\frac{dx^*}{d\theta} = -\frac{f_\theta}{f_x}\bigg|_{x^*}.$$

> [!tip] In plain words
> To find how far the steady state moves, divide the push from the parameter, $f_\theta$, by the reaction of the system to a change in $x$, $f_x$, and flip the sign. A push of 1 against a reaction of −0.5 gives 2.

For basal expression $\alpha_0$ added to the autoactivating gene, $f_{\alpha_0} = 1$ and $dx^*/d\alpha_0 = -1/f'(x^*)$: $+2.5$, $-4.17$ and $+4.17$ at $0$, $0.5$ and $2$ (Exercise 4). A steady state where $f'(x^*)$ is close to zero is hypersensitive to parameters, and where $f'(x^*) = 0$ the formula fails: two fixed points collide there and vanish, a saddle-node [[Bifurcation]] (Stage 3). [[Sensitivity Analysis]] generalizes this to many parameters.

### Stability is a second question

The sign of $f'(x^*)$ decides stability in one dimension: here $-0.4$, $+0.24$, $-0.24$, so the "off" and "on" states are stable and $x^* = 0.5$ is an unstable threshold ([[Phase Line]]). In several dimensions the eigenvalues of the [[Jacobian Matrix]] play this role ([[Linear Stability Analysis]]). An unstable fixed point is never observed for long, but it is not irrelevant: it separates the basins of the stable ones.

### Fixed points of maps and of numerical schemes

The Euler scheme $x_{n+1} = x_n + h\,f(x_n)$ is a map whose fixed points satisfy $x^* + h f(x^*) = x^*$, that is $f(x^*) = 0$: Euler preserves the fixed points exactly, though not necessarily their stability ([[Euler Method]], [[Dynamical System]]). For a genuine discrete-time model the condition is $g(x^*) = x^*$ ([[Discrete-Time Model]]).

### Fixed points of fast subsystems

The [[Quasi-Steady-State Approximation]] sets the rate of a fast variable to zero while the slow variables are held fixed, as in the derivation of [[Michaelis-Menten Kinetics]] ([[Steady-State Approximation]]). This is a fixed point of a subsystem, which moves as the slow variables change, not a fixed point of the whole system.

## Frontier (M1)

**Whole spaces of fixed points: flux balance analysis.** Write the concentrations of internal metabolites as $\mathbf c$, the stoichiometric matrix (metabolites by reactions) as $S$ and the flux vector as $\mathbf v$; then $\dot{\mathbf c} = S\mathbf v$. Flux balance analysis assumes steady state, $S\mathbf v = \mathbf 0$, and picks one flux distribution by optimizing an objective under bounds on the fluxes.[^orth] Two differences with the fixed points above: the unknowns are fluxes, not concentrations, so no kinetic parameter is needed; and when a network has more reactions than metabolites, the solutions form a subspace of dimension at least (reactions − metabolites), not isolated points (Exercise 5, [[Stoichiometric Matrix]]).

## Mathematical representation

- **Flow**: fixed points $\{\mathbf x \in X : \mathbf f(\mathbf x) = \mathbf 0\}$; they can be isolated (logistic) or form curves (the disease-free line of SIR).
- **Map**: $\mathbf g(\mathbf x^*) = \mathbf x^*$.
- **Autoactivating gene with basal rate** $\alpha_0$: $f(x) = \alpha_0 + \dfrac{\alpha x^2}{K^2 + x^2} - \gamma x$. Multiplying $f(x) = 0$ by $K^2 + x^2 > 0$,

$$\gamma x^3 - (\alpha_0 + \alpha)\,x^2 + \gamma K^2 x - \alpha_0 K^2 = 0,$$

a cubic: at most three fixed points. For $\alpha_0 > 0$, $f(0) = \alpha_0 > 0$ and $f(x) \to -\infty$, so $f$ changes sign an odd number of times on $x > 0$: one or three steady states.

> [!tip] In plain words
> At a steady state, production equals removal. Multiplying to clear the fraction leaves an equation with powers of $x$ up to 3. The curve of its left side turns at most twice, so it crosses zero at most three times.

- **Sensitivity**: $dx^*/d\theta = -f_\theta / f_x$ at $x^*$, defined when $f_x(x^*) \neq 0$.

## Computational representation

A scan-and-bisect search by hand, then the library tools: `np.roots` for the polynomial form, `brentq` for one bracketed root, `fsolve` for several variables.

```python
ALPHA, K, GAMMA = 1.0, 1.0, 0.4          # invented, dimensionless

def f(x, alpha0=0.0):
    """Autoactivating gene: basal + cooperative self-activation - first-order removal."""
    return alpha0 + ALPHA * x**2 / (K**2 + x**2) - GAMMA * x

def bisect(g, a, b, tol=1e-12):
    """Root of g in [a, b], assuming g(a) and g(b) have opposite signs."""
    while b - a > tol:
        mid = (a + b) / 2
        if (g(mid) > 0) == (g(a) > 0):
            a = mid
        else:
            b = mid
    return (a + b) / 2

def fixed_points(g, lo, hi, n=3000):
    """Scan [lo, hi] for sign changes of g and refine each one by bisection."""
    xs = [lo + (hi - lo) * i / n for i in range(n + 1)]
    return [bisect(g, a, b) for a, b in zip(xs, xs[1:]) if g(a) * g(b) < 0]

print("no basal:  ", [round(x, 6) + 0.0 for x in fixed_points(f, -0.1, 4.0)])
print("basal 0.02:", [round(x, 4) for x in fixed_points(lambda x: f(x, 0.02), -0.1, 4.0)])

import numpy as np
from scipy.optimize import brentq, fsolve

a0 = 0.02     # the same fixed points as roots of gamma x^3 - (a0 + alpha) x^2 + gamma K^2 x - a0 K^2
print("np.roots:  ", np.sort(np.roots([GAMMA, -(a0 + ALPHA), GAMMA * K**2, -a0 * K**2]).real).round(4))
print("brentq:    ", round(brentq(lambda x: f(x, a0), 1.0, 3.0), 4))

def F(z):
    """Same switch with mRNA m and protein p: dm/dt = p^2/(1+p^2) - m, dp/dt = m - 0.4 p."""
    m, p = z
    return [p**2 / (1 + p**2) - m, m - 0.4 * p]

for guess in ([0.05, 0.1], [0.2, 0.6], [1.0, 3.0]):
    print("fsolve from", guess, "->", (fsolve(F, guess).round(4) + 0.0).tolist())
```

Output:

```text
no basal:   [0.0, 0.5, 2.0]
basal 0.02: [0.0585, 0.4105, 2.081]
np.roots:   [0.0585 0.4105 2.081 ]
brentq:     2.081
fsolve from [0.05, 0.1] -> [0.0, 0.0]
fsolve from [0.2, 0.6] -> [0.2, 0.5]
fsolve from [1.0, 3.0] -> [0.8, 2.0]
```

The scan starts slightly below zero so that the root at $x = 0$ is bracketed. `fsolve` returns one fixed point per call, the one its initial guess leads to: finding all of them needs several guesses or a scan, and nothing in the output says whether a root was missed.

## Worked example

> [!example] Steady states of the autoactivating gene by hand ($\alpha = K = 1$, $\gamma = 0.4$, invented)
> 1. **Factor.** $f(x) = x\left(\dfrac{x}{1 + x^2} - 0.4\right)$, so $x^* = 0$ or $x/(1 + x^2) = 0.4$.
> 2. **Quadratic.** $0.4x^2 - x + 0.4 = 0$; discriminant $1 - 0.64 = 0.36$; $x^* = (1 \pm 0.6)/0.8 = 0.5$ or $2$.
> 3. **Check.** $f(2) = 4/5 - 0.8 = 0$ and $f(0.5) = 0.25/1.25 - 0.2 = 0$.
> 4. **When do the nonzero states exist?** Real roots need $1 - 4\gamma^2 \ge 0$, so $\gamma \le 0.5$. With $\gamma = 0.6$ only $x^* = 0$ remains (dashed line in the figure): a protein removed too fast cannot sustain its own activation.
> 5. **Basal expression** $\alpha_0 = 0.02$ moves the three states to $0.0585$, $0.4105$ and $2.081$ (code): the "off" state is no longer exactly zero.

## Common misconceptions

> [!warning] "At a fixed point nothing happens"
> Nothing changes, but everything keeps happening: synthesis and degradation both run at full speed and cancel. Doubling both rates leaves the steady state unchanged and halves the time to reach it.

> [!warning] "The fixed point of a map solves g(x) = 0"
> For $x_{n+1} = g(x_n)$ the condition is $g(x^*) = x^*$. For the logistic map $g(x) = rx(1 - x)$, the fixed points are $0$ and $1 - 1/r$, not the zeros $0$ and $1$ of $g$.

> [!warning] "The end of a simulation is the steady state"
> A simulation stops where you stop it: slow modes may not have decayed (Dynamical System, after 12 h), and with several stable states it finds only the one whose basin contains the initial condition. Root finding lists all fixed points; simulation tells which one is reached.

> [!warning] "Unstable fixed points do not matter"
> They are not observed for long, but they are thresholds: the unstable state at $x^* = 0.5$ decides whether the autoactivating gene ends "off" or "on" ([[Phase Line]]).

## Exercises

> [!question] Exercise 1 (L2)
> Two genes are transcribed at the same rate, 20 mRNA per hour (invented); their mRNAs have half-lives of 0.5 h and 4 h. Give the steady-state levels, and explain what one RNA-seq measurement can and cannot tell.

> [!success]- Solution
> $\gamma = \ln 2 / t_{1/2}$: 1.386 h⁻¹ and 0.173 h⁻¹, so $m^* = 20/\gamma = 14.4$ and $115.4$ molecules. An eightfold difference in level comes entirely from decay. A single steady-state measurement gives only the ratio $k/\gamma$; separating synthesis from decay needs a time course or a labeling experiment.

> [!question] Exercise 2 (L2)
> In an SIS epidemic, recovered individuals become susceptible again: $\dot I = \beta I(N - I)/N - \gamma I$. Find the fixed points and the condition for an endemic state with $I^* > 0$. What fraction is infected at equilibrium when $\beta/\gamma = 2.5$?

> [!success]- Solution
> $I\,[\beta(N - I)/N - \gamma] = 0$ gives $I^* = 0$ (disease-free) or $I^* = N(1 - \gamma/\beta)$. With $R_0 = \beta/\gamma$ here, $I^* = N(1 - 1/R_0)$, positive only when $R_0 > 1$. For $R_0 = 2.5$, $I^* = 0.6N$: 60 % infected at the endemic equilibrium.

> [!question] Exercise 3 (L2)
> A fish population with logistic growth is harvested at a constant rate $h$: $\dot N = rN(1 - N/K) - h$. Find the fixed points and the largest sustainable harvest.

> [!success]- Solution
> $\dfrac{r}{K}N^2 - rN + h = 0$ gives $N^* = \dfrac{K}{2}\left(1 \pm \sqrt{1 - \dfrac{4h}{rK}}\right)$. They exist when $h \le rK/4$; at $h = rK/4$ they merge at $K/2$, and for larger $h$ no steady state remains and the population collapses. This merger is the saddle-node [[Bifurcation]] of Stage 3.

> [!question] Exercise 4 (L3, Python)
> Using `f` and `fixed_points` from the code, compare the linear prediction $x^*(\alpha_0) \approx x^*(0) - \alpha_0 / f'(x^*)$ with the exact fixed points for $\alpha_0 = 0.02$. Which prediction is worst, and why?

> [!success]- Solution
> ```python
> def slope(x, h=1e-6):
>     return (f(x + h) - f(x - h)) / (2 * h)
>
> exact = fixed_points(lambda x: f(x, 0.02), -0.1, 4.0)
> for x, xe in zip((0.0, 0.5, 2.0), exact):
>     print(f"x* = {x}: f' = {slope(x):+.2f}, dx*/da0 = {-1 / slope(x):+.3f}, "
>           f"predicted {x - 0.02 / slope(x):.4f}, exact {xe:.4f}")
> # x* = 0.0: f' = -0.40, dx*/da0 = +2.500, predicted 0.0500, exact 0.0585
> # x* = 0.5: f' = +0.24, dx*/da0 = -4.167, predicted 0.4167, exact 0.4105
> # x* = 2.0: f' = -0.24, dx*/da0 = +4.167, predicted 2.0833, exact 2.0810
> ```
>
> The "off" state has the largest relative error (15 %): near $x = 0$ the production term $x^2$ curves strongly, so the linear approximation of $f$ is poor over the shift. Note the signs: basal expression raises both stable states and lowers the threshold, making the switch easier to turn on.

> [!question] Exercise 5 (M1, Python)
> A toy network: uptake $v_1$ makes A; $v_2$ converts A to B, $v_3$ converts A to C; $v_4$ and $v_5$ export B and C. Write $S$ for the internal metabolites A, B, C, find the dimension of the steady-state flux space, and describe it.

> [!success]- Solution
> ```python
> import numpy as np
> from scipy.linalg import null_space
>
> S = np.array([[1, -1, -1,  0,  0],    # A: made by v1, used by v2 and v3
>               [0,  1,  0, -1,  0],    # B: made by v2, exported by v4
>               [0,  0,  1,  0, -1]])   # C: made by v3, exported by v5
> print("rank", np.linalg.matrix_rank(S), "null space dimension", null_space(S).shape[1])
> v = np.array([10, 7, 3, 7, 3])
> print("S v =", S @ v)
> # rank 3 null space dimension 2
> # S v = [0 0 0]
> ```
>
> Steady state requires $v_2 = v_4$, $v_3 = v_5$ and $v_1 = v_2 + v_3$: two free numbers (the flux into each branch), so a plane of steady-state flux vectors, such as $(10, 7, 3, 7, 3)$. Flux balance analysis chooses one point of this plane by optimization under bounds.[^orth]

## Mastery checklist

- [ ] 1 Recognized: I can state $f(x^*) = 0$ and $g(x^*) = x^*$ and give the steady states of production-degradation and logistic growth.
- [ ] 2 Understood: I can explain a steady state as a balance of rates, distinguish it from thermodynamic equilibrium, and find fixed points graphically.
- [ ] 3 Practiced: I can find all fixed points of a one- or two-variable model by algebra, by a sign-change scan and with `brentq` or `fsolve`.
- [ ] 4 Applied: on a published kinetic model or an epidemic model, I compute the steady states, including the disease-free equilibrium, and their dependence on a parameter.
- [ ] 5 Explained: I can teach the sensitivity formula and why it fails at a bifurcation, the role of unstable fixed points, and the steady-state assumption behind flux balance analysis.

## References

[^strogatz]: [[Nonlinear Dynamics and Chaos (Strogatz)]], 3rd ed. (2024): fixed points of one-dimensional flows (including the logistic equation) and of iterated maps; the SIR epidemic example; chapter numbers not verified.
[^murray]: [[Mathematical Biology (Murray)]], 3rd ed. (2002), Volume I, epidemic models: the SIR system and the threshold for an epidemic.
[^gore]: [[MIT 8.591J - Systems Biology]], lecture "Autoregulation, Feedback and Bistability".
[^ap]: [[Anatomy and Physiology 2e (OpenStax)]], treatment of homeostasis (set point, normal range, negative feedback); section number not verified.
[^orth]: [[Orth 2010 - What Is Flux Balance Analysis]], *Nature Biotechnology*: stoichiometric matrix, steady-state mass balance $S\mathbf v = 0$, choice of one flux distribution by optimization under bounds.
