---
aliases:
  - State Space
  - Phase Space
  - Flow (dynamics)
  - Système dynamique
tags:
  - type/concept
  - domain/mathematics
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Ordinary Differential Equation]]"
  - "[[Vector]]"
  - "[[Function]]"
  - "[[Euler Method]]"
related:
  - "[[Fixed Point]]"
  - "[[Phase Line]]"
  - "[[Phase Portrait]]"
  - "[[System of Differential Equations]]"
  - "[[Discrete-Time Model]]"
  - "[[Mathematical Model]]"
  - "[[Gene Regulatory Network]]"
  - "[[Cell Differentiation]]"
  - "[[Limit Cycle]]"
  - "[[Trajectory Inference]]"
projects: []
sources:
  - "[[Nonlinear Dynamics and Chaos (Strogatz)]]"
  - "[[Mathematical Biology (Murray)]]"
  - "[[MIT 8.591J - Systems Biology]]"
  - "[[La Manno 2018 - RNA Velocity of Single Cells]]"
---

# Dynamical System

> [!abstract]
> A dynamical system is a rule that says, for every possible state of a system, where that state goes next; a gene circuit, a population or an epidemic then becomes one point moving through the space of all its states, and its history is the path that point traces.

## Definition

A **dynamical system** has two ingredients: a **state space** $X$, the set of all possible states, and a deterministic **evolution rule** that maps the present state to future states. Its two main kinds are differential equations, where time is continuous, $\dot{\mathbf x} = \mathbf f(\mathbf x)$, and iterated maps, where time moves in steps, $\mathbf x_{n+1} = \mathbf g(\mathbf x_n)$.[^strogatz] The solution from an initial state $\mathbf x_0$ traces a **trajectory** (orbit) in $X$; the picture of many trajectories is the **phase portrait**, and the rule that moves every state forward by a time $t$ is the **flow** $\varphi_t$.[^strogatz]

## Why it matters

- **Every kinetic model is one.** A pathway or gene-circuit model is a list of state variables (concentrations) and one rate expression per variable: the vector field $\mathbf f$.[^gore] Simulating it ([[Euler Method]], `scipy.integrate.solve_ivp`) computes a trajectory; asking for steady states, switches or oscillations asks about the geometry of the flow ([[Fixed Point]], [[Bistability]], [[Limit Cycle]]).
- **Cells as points.** A single-cell expression profile is a point in a space with one axis per gene ([[Single-Cell RNA Sequencing]]). Differentiation is then a trajectory, which [[Trajectory Inference]] tries to reconstruct from snapshots of many cells ([[Cell Differentiation]]).
- **Measuring the vector field.** RNA velocity uses unspliced and spliced mRNA reads to estimate the time derivative of each cell's expression, a high-dimensional arrow that predicts its state hours ahead (Frontier).[^lamanno]
- **Populations and epidemics.** Their state is a few counts ($N$; or $S$, $I$, $R$), and questions such as extinction, outbreak or coexistence are questions about trajectories ([[SIR Model]], [[Lotka-Volterra Model]]).[^murray]

## Core (L2)

### Choosing the state

The state is the smallest set of numbers that, with the rule, determines the future. One number suffices for a population growing at a constant per-capita rate ([[Exponential Growth]]). For a gene it does not: the protein level $p$ alone does not say whether $p$ will rise, because protein production depends on the current mRNA level $m$. The state is the pair $(m, p)$, a point in the positive quadrant, and the rule is

$$\dot m = k_m - \gamma_m m, \qquad \dot p = k_p m - \gamma_p p,$$

with synthesis rates $k_m$ (mRNA per hour) and $k_p$ (proteins per mRNA per hour) and first-order removal rates $\gamma_m$, $\gamma_p$ (h⁻¹).[^gore] The number of state variables is the **dimension**. For an epidemic counted as susceptible, infected and recovered, the state is $(S, I, R)$; because $S + I + R = N$ stays constant, trajectories stay on a plane and the system is effectively two-dimensional.[^murray]

> [!tip] In plain words
> The dot means "how fast it changes". Both lines read: what comes in minus what goes out. mRNA is made at a steady rate, protein in proportion to the mRNA present, and each is lost in proportion to its own amount.

### Vector field, trajectory, flow

At every state, $\mathbf f(\mathbf x)$ is a velocity: an arrow giving the direction and speed of motion. A trajectory is a curve tangent to these arrows everywhere. A time series and a trajectory are two views of one solution: the first plots each component against $t$, the second drops time and plots the components against each other.

![[dynamical-system-state-space.svg]]

With the invented rates of the figure ($k_m = 2$, $\gamma_m = 1$, $k_p = 1$, $\gamma_p = 0.5$, per hour), every trajectory ends at $(2, 4)$, where both rates vanish: a [[Fixed Point]]. The trajectory from $(0, 6)$ shows what the protein time series alone would hide: $p$ falls below its final value and comes back up, because at first there is too little mRNA to sustain it.

The **flow** $\varphi_t$ sends each initial state to the state reached after time $t$. For an autonomous system (no explicit $t$ in $\mathbf f$) it composes: running 1 hour then 2 hours equals running 3 hours, $\varphi_2 \circ \varphi_1 = \varphi_3$ (checked below).

### Uniqueness: trajectories never cross

If $\mathbf f$ is smooth (continuously differentiable), exactly one trajectory passes through each state.[^strogatz] Two trajectories therefore cannot cross or merge, since at the crossing the future would not be determined. What this allows depends on the dimension:[^strogatz]

| Dimension | Possible long-term behaviour | Example |
|---|---|---|
| 1 | monotone motion to a fixed point or to infinity; no oscillation | logistic growth ([[Phase Line]]) |
| 2 | also closed orbits (oscillations); no chaos (Poincaré-Bendixson theorem) | predator-prey cycles, toggle switch ([[Phase Portrait]]) |
| 3 or more | also chaos: bounded, aperiodic, sensitive to initial conditions | Lorenz equations |

Higher-order and time-dependent equations enter the same frame once velocities or a clock variable are added to the state ([[Ordinary Differential Equation#Advanced (L3)]]).

### Continuous and discrete time

Non-overlapping generations or PCR cycles are naturally modeled by maps, $x_{n+1} = g(x_n)$ ([[Discrete-Time Model]]). A map is not just a flow sampled at regular times: a one-dimensional map can oscillate and even be chaotic, which a one-dimensional flow cannot.[^strogatz] The [[Euler Method]] is itself a map, $\mathbf x_{n+1} = \mathbf x_n + h\,\mathbf f(\mathbf x_n)$, built to approximate the flow; with too large a step $h$ it shows behaviour the flow does not have (Common misconceptions).

### Long-term behaviour

Biological questions are mostly about where trajectories end up. A set that attracts nearby trajectories is an **attractor**; the initial states that end on it form its **basin of attraction**.

```mermaid
flowchart LR
    A["Biological system"] --> B["State variables<br/>N; (m, p); (S, I, R)"]
    B --> C["Vector field f<br/>one rate law per variable"]
    C --> D["Trajectories<br/>simulation from initial states"]
    C --> E["Geometry<br/>fixed points, cycles, basins"]
    D --> F["Comparison with time courses"]
    E --> F
```

| Attractor | Biological reading | Note |
|---|---|---|
| stable fixed point | steady state, homeostatic set point, a cell type | [[Fixed Point]], [[Homeostasis]] |
| several stable fixed points | switch, memory, cell-fate choice | [[Bistability]], [[Cell Differentiation]] |
| stable closed orbit | self-sustained oscillation | [[Limit Cycle]] |
| strange attractor | chaos | Strogatz, chaos part[^strogatz] |

## Advanced (L3)

**Reducing the dimension.** Conservation laws remove variables ($S + I + R = N$). Separated time scales remove more: if mRNA relaxes much faster than protein, $m$ follows its instantaneous steady state and the circuit becomes one-dimensional in $p$ ([[Quasi-Steady-State Approximation]]). Reductions make the one- and two-dimensional tools ([[Phase Line]], [[Phase Portrait]]) usable on realistic models.

**The local picture.** Near a fixed point $\mathbf x^*$, $\mathbf f(\mathbf x) \approx J\,(\mathbf x - \mathbf x^*)$ with $J$ the [[Jacobian Matrix]], so the flow looks like a linear system whose eigenvalues decide stability ([[Linear Stability Analysis]], [[System of Differential Equations]]). In the figure, $J = \begin{pmatrix} -1 & 0 \\ 1 & -0.5 \end{pmatrix}$ has eigenvalues $-1$ (eigenvector $(1, -2)$) and $-0.5$ (eigenvector $(0, 1)$): trajectories first move fast along $(1, -2)$, then creep in along the vertical line $m = 2$.

**Changing parameters.** Models come with parameters (rates, doses). As they vary, fixed points and cycles can appear, vanish or change stability; [[Bifurcation]] theory classifies these events.

**Deterministic versus stochastic.** An ODE describes average concentrations. With a few tens of molecules per cell, the state changes by single molecules at random times and genetically identical cells diverge ([[Stochastic Gene Expression]]): the deterministic flow describes the average, not each cell.

## Frontier (M1)

**RNA velocity: a vector field estimated from data.** For each gene, unspliced ($u$) and spliced ($s$) mRNA are modeled as a two-variable linear system,

$$\dot u = \alpha - \beta u, \qquad \dot s = \beta u - \gamma s,$$

with transcription rate $\alpha$, splicing rate $\beta$ and degradation rate $\gamma$; the RNA velocity is $\dot s$.[^lamanno] At steady state $\dot s = 0$, so $u = (\gamma/\beta)\,s$, a straight line in the $(s, u)$ plane. A cell above the line holds more unspliced mRNA than the steady state requires, so $\dot s > 0$ and the gene is being induced; below the line it is being repressed. Standard protocols already capture unspliced molecules: in the datasets the authors examined, 15 to 25 % of reads contained intronic sequence.[^lamanno] Stacking the gene-wise derivatives gives each cell an arrow in expression space predicting its state on a time scale of hours; on the differentiation of mouse chromaffin cells, these predictions recapitulated the known transcriptional dynamics.[^lamanno] Exercise 5 computes a toy version.

> [!tip] In plain words
> Picture two tanks in a row. The first fills at the rate $\alpha$ and empties into the second, which has its own drain. The term $\beta u$ appears twice because what leaves the first tank enters the second. The dot means "how fast it changes".

The dynamical-systems view gives two caveats. The arrows estimate $\mathbf f$ only at the observed states, under rates assumed constant per gene. And when they are drawn on a two-dimensional embedding, the picture is a projection, in which trajectories may appear to cross (Common misconceptions).

## Mathematical representation

- **Continuous time**: state $\mathbf x(t) \in X \subseteq \mathbb R^n$, vector field $\mathbf f : X \to \mathbb R^n$, initial value problem $\dot{\mathbf x} = \mathbf f(\mathbf x)$, $\mathbf x(0) = \mathbf x_0$.
- **Flow**: $\varphi_t(\mathbf x_0)$ is the solution at time $t$; for an autonomous system $\varphi_0 = \mathrm{id}$ and $\varphi_{t+s} = \varphi_t \circ \varphi_s$.
- **Trajectory** of $\mathbf x_0$: $\{\varphi_t(\mathbf x_0) : t \ge 0\}$. **Fixed point**: $\mathbf f(\mathbf x^*) = \mathbf 0$, hence $\varphi_t(\mathbf x^*) = \mathbf x^*$ for all $t$.
- **Basin** of an attractor $A$: $B(A) = \{\mathbf x_0 : \operatorname{dist}(\varphi_t(\mathbf x_0), A) \to 0 \text{ as } t \to \infty\}$.
- **Discrete time**: $\mathbf x_{n+1} = \mathbf g(\mathbf x_n)$, so $\mathbf x_n = \mathbf g^n(\mathbf x_0)$, the $n$-fold composition.

**The mRNA-protein system solved.** The $m$ equation is decoupled: $m(t) = m^* + (m_0 - m^*)e^{-\gamma_m t}$ with $m^* = k_m/\gamma_m$ ([[Linear Differential Equation]]). Substituting it into the $p$ equation and solving the same way (for $\gamma_m \neq \gamma_p$):

$$p(t) = p^* + \frac{k_p\,(m_0 - m^*)}{\gamma_p - \gamma_m}\,e^{-\gamma_m t} + C\,e^{-\gamma_p t}, \qquad p^* = \frac{k_p\, m^*}{\gamma_p},$$

with $C$ set by $p(0) = p_0$. For the figure's rates, $m^* = 2$, $p^* = 4$ and $p(t) = 4 - 2(m_0 - 2)e^{-t} + \big(p_0 - 4 + 2(m_0 - 2)\big)e^{-t/2}$.

> [!tip] In plain words
> The protein level is its final value $p^*$ plus two leftovers from the start that melt away, one at the pace of the mRNA, the other at the pace of the protein. The slower one to fade sets the end of the approach.

## Computational representation

In code, a continuous dynamical system is a function from state to velocity (SciPy's solvers expect `f(t, y)`); a flow map is whatever integrates it.

```python
import math
from scipy.integrate import solve_ivp

def f(state, km=2.0, gm=1.0, kp=1.0, gp=0.5):
    """mRNA-protein circuit: dm/dt = km - gm*m, dp/dt = kp*m - gp*p (invented rates, per hour)."""
    m, p = state
    return (km - gm * m, kp * m - gp * p)

def flow(state, t, dt=1e-4):
    """Approximate the flow map phi_t(state) with many small Euler steps."""
    m, p = state
    for _ in range(round(t / dt)):
        dm, dp = f((m, p))
        m, p = m + dm * dt, p + dp * dt
    return (m, p)

def exact(state, t):
    """Closed-form solution for these rates (Mathematical representation)."""
    m0, p0 = state
    m = 2 + (m0 - 2) * math.exp(-t)
    p = 4 - 2 * (m0 - 2) * math.exp(-t) + (p0 - 4 + 2 * (m0 - 2)) * math.exp(-t / 2)
    return (m, p)

x0 = (0.0, 0.0)
sol = solve_ivp(lambda t, y: f(y), (0.0, 3.0), x0, rtol=1e-9, atol=1e-12)
r = lambda v: [round(float(c), 4) for c in v]
print("phi_3(x0)        ", r(flow(x0, 3.0)))
print("phi_2(phi_1(x0)) ", r(flow(flow(x0, 1.0), 2.0)))
print("exact            ", r(exact(x0, 3.0)))
print("solve_ivp        ", r(sol.y[:, -1]), "in", sol.t.size - 1, "adaptive steps")
for start in [(0.0, 0.0), (4.0, 1.0), (0.0, 6.0), (4.0, 8.0)]:
    print(start, "-> after 12 h", [round(v, 3) for v in flow(start, 12.0)])
```

Output:

```text
phi_3(x0)         [1.9004, 2.4141]
phi_2(phi_1(x0))  [1.9004, 2.4141]
exact             [1.9004, 2.4141]
solve_ivp         [1.9004, 2.4141] in 61 adaptive steps
(0.0, 0.0) -> after 12 h [2.0, 3.98]
(4.0, 1.0) -> after 12 h [2.0, 4.002]
(0.0, 6.0) -> after 12 h [2.0, 3.995]
(4.0, 8.0) -> after 12 h [2.0, 4.02]
```

The three computations of $\varphi_3(0, 0)$ agree, the composition property holds, and the adaptive solver needed 61 steps where fixed-step Euler used 30 000. After 12 h every trajectory is close to $(2, 4)$ but not on it: the slow mode $e^{-t/2}$ is still at $e^{-6} \approx 0.25\,\%$ of its initial size.

## Worked example

> [!example] Why protein alone is not a state (rates of the figure, invented)
> Two cells both have $p = 1$ at $t = 0$. Cell A has no mRNA ($m_0 = 0$); cell B has $m_0 = 4$.
>
> 1. **Same protein, different velocity.** $\dot p = m - 0.5p$ gives $\dot p = -0.5$ for A and $+3.5$ for B.
> 2. **Futures**, from the closed form: A has $p(1) = 1.226$ and $p(2) = 1.966$ (its protein first dips, then rises as mRNA accumulates); B has $p(1) = 3.135$ and $p(2) = 3.827$.
> 3. **Diagnosis.** If $p$ alone were the state, equal $p(0)$ would give equal futures. The two cells sit at different points of the $(m, p)$ plane and follow different trajectories.
> 4. **For data.** A protein snapshot without the matching transcript levels samples one coordinate of the state; on its own it cannot say where a cell is heading.

## Common misconceptions

> [!warning] "A trajectory is a path in physical space"
> The axes are state variables (concentrations, counts), not positions. A trajectory in the $(m, p)$ plane describes the chemistry of one cell over time; nothing moves in space.

> [!warning] "Crossing curves in a plot contradict the model"
> Trajectories of a smooth autonomous system never cross. Crossing curves mean the plot is a projection of a higher-dimensional state (two genes out of thousands, a UMAP embedding), the system is driven by a time-dependent input, or the chosen variables are not a complete state.

> [!warning] "Deterministic means predictable"
> A deterministic rule fixes the future exactly, but in a chaotic system tiny differences in the initial state grow exponentially, so prediction fails in practice after a finite horizon.[^strogatz]

> [!warning] "A discrete-time version behaves like the continuous one"
> For $\dot x = -kx$ the flow decays monotonically. Its Euler map $x_{n+1} = (1 - kh)\,x_n$ alternates in sign when $kh > 1$ and explodes when $kh > 2$: same fixed point, different dynamics.

## Exercises

> [!question] Exercise 1 (L2)
> Give a state and its dimension for: (a) a bacterial culture in a closed flask, where cells consume a nutrient; (b) a drug distributed between blood and tissue; (c) an SIR epidemic in a closed population; (d) a damped spring.

> [!success]- Solution
> (a) $(N, c)$, cell density and nutrient concentration: 2. (b) $(A_\text{blood}, A_\text{tissue})$: 2, a two-compartment model ([[Compartmental Model]]). (c) $(S, I, R)$, 3 variables, but $S + I + R = N$ makes it effectively 2. (d) $(x, v)$: 2; position alone is not a state, because the same position with different velocities has different futures ([[Second-Order Linear Differential Equation]]).

> [!question] Exercise 2 (L2)
> (a) For $\dot x = -kx$, write $\varphi_t$ and check $\varphi_t \circ \varphi_s = \varphi_{t+s}$. (b) For $\dot x = -kx + \sin t$, explain why "the state 2 hours after $x_0$" is not well defined, and how to make the system autonomous.

> [!success]- Solution
> (a) $\varphi_t(x_0) = x_0 e^{-kt}$, and $\varphi_t(\varphi_s(x_0)) = x_0 e^{-ks}e^{-kt} = \varphi_{t+s}(x_0)$. (b) The input depends on the clock: 2 hours starting at $t = 0$ and 2 hours starting at $t = 1$ see different inputs, so the evolution depends on the start and end times, not only on the elapsed time. Adding the clock to the state, $\dot\theta = 1$ with $\dot x = -kx + \sin\theta$, gives an autonomous system for $(x, \theta)$, one dimension higher.

> [!question] Exercise 3 (L2)
> Two smoothed cell trajectories drawn on a 2D UMAP of 2,000 genes cross. Does this contradict uniqueness? What observation would?

> [!success]- Solution
> No. UMAP is a projection: two states that differ in other genes can land on the same 2D point. A real contradiction would be two cells with the same full state and different velocities; it would mean the measured variables are not a complete state (unmeasured proteins, chromatin, signals) or that the dynamics is not deterministic at this scale ([[Stochastic Gene Expression]]).

> [!question] Exercise 4 (L3, Python)
> Start the circuit at $(m, p) = (4, 1)$. When does the protein first reach $p^* = 4$, and how far does it overshoot? Answer by hand from the closed form, check with `exact`, and describe the trajectory in the phase plane.

> [!success]- Solution
> $p(t) - 4 = -4e^{-t} + e^{-t/2} = e^{-t/2}(1 - 4e^{-t/2})$, zero at $e^{-t/2} = 1/4$: $t = 2\ln 4 = 2.773$ h. With $z = e^{-t/2}$, $p - 4 = z - 4z^2$ is largest at $z = 1/8$: $p_{\max} = 4 + 1/16 = 4.0625$.
>
> ```python
> t_cross = next(i * 1e-3 for i in range(1, 20000) if exact((4.0, 1.0), i * 1e-3)[1] >= 4.0)
> p_max = max(exact((4.0, 1.0), i * 0.01)[1] for i in range(2000))
> print(round(t_cross, 3), round(2 * math.log(4), 3), round(p_max, 4))
> # 2.773 2.773 4.0625
> ```
>
> In the plane, the trajectory runs left and up along the fast direction, crosses the line $p = 4$, and creeps down to $(2, 4)$ along the slow vertical direction: the overshoot is protein made from the initial excess of mRNA.

> [!question] Exercise 5 (M1, Python)
> Invented counts of one gene in 10 cells: spliced $s$ = 0.2, 0.5, 1, 1.5, 2, 3, 4, 5, 6, 7 and unspliced $u$ = 0.5, 0.9, 1.2, 1.3, 0.7, 0.9, 1.1, 1.0, 1.9, 2.1. Estimate $\gamma/\beta$ as the least-squares slope through the origin, compute $u - (\gamma/\beta)s$ (proportional to $\dot s$) for each cell, and classify the cells. What biases the slope?

> [!success]- Solution
> ```python
> s = [0.2, 0.5, 1.0, 1.5, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0]   # invented spliced counts, one gene, 10 cells
> u = [0.5, 0.9, 1.2, 1.3, 0.7, 0.9, 1.1, 1.0, 1.9, 2.1]   # invented unspliced counts
> ratio = sum(a * b for a, b in zip(u, s)) / sum(b * b for b in s)   # slope through the origin
> print("gamma/beta =", round(ratio, 3))
> for si, ui in zip(s, u):
>     v = ui - ratio * si                                   # proportional to ds/dt
>     print(si, ui, f"{v:+.2f}", "induced" if v > 0.2 else "repressed" if v < -0.2 else "near steady state")
> ```
>
> ```text
> gamma/beta = 0.304
> 0.2 0.5 +0.44 induced
> 0.5 0.9 +0.75 induced
> 1.0 1.2 +0.90 induced
> 1.5 1.3 +0.84 induced
> 2.0 0.7 +0.09 near steady state
> 3.0 0.9 -0.01 near steady state
> 4.0 1.1 -0.12 near steady state
> 5.0 1.0 -0.52 repressed
> 6.0 1.9 +0.08 near steady state
> 7.0 2.1 -0.03 near steady state
> ```
>
> The four cells with little spliced but much unspliced mRNA are early in induction; the cell at $s = 5$ is being repressed. The slope is fitted on all cells, including those far from steady state, so it is biased by them: the estimate is only as good as the assumption about which cells are at steady state, and the threshold 0.2 is arbitrary.

## Mastery checklist

- [ ] 1 Recognized: I can define state space, vector field, trajectory and flow, and give the state of a gene circuit and of an SIR epidemic.
- [ ] 2 Understood: I can explain why trajectories never cross, what this forbids in one and two dimensions, and how a map differs from a flow.
- [ ] 3 Practiced: I can code a vector field, compute trajectories by hand and with `solve_ivp`, and check the flow's composition property.
- [ ] 4 Applied: on a real kinetic model or a single-cell dataset, I identify the state variables, simulate trajectories and interpret velocities without over-reading 2D projections.
- [ ] 5 Explained: I can teach dimension reduction, the local linear picture, the deterministic-stochastic gap and the assumptions behind RNA velocity.

## References

[^strogatz]: [[Nonlinear Dynamics and Chaos (Strogatz)]], 3rd ed. (2024): the two kinds of dynamical systems (differential equations and iterated maps), phase space, trajectories and phase portraits, the existence and uniqueness theorem, the absence of oscillations in one-dimensional flows, the Poincaré-Bendixson theorem, chaos in three dimensions and in one-dimensional maps; chapter numbers not verified.
[^murray]: [[Mathematical Biology (Murray)]], 3rd ed. (2002), Volume I: population and epidemic models written as systems of ODEs.
[^gore]: [[MIT 8.591J - Systems Biology]]: gene networks modeled as small dynamical systems of production and removal terms.
[^lamanno]: [[La Manno 2018 - RNA Velocity of Single Cells]], *Nature* 560:494-498: the unspliced-spliced kinetic model, the 15-25 % unspliced fraction, predictions on a time scale of hours, the chromaffin validation.
