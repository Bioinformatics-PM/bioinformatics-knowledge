---
aliases:
  - ODE
  - ODEs
  - Differential Equation
  - Équation différentielle ordinaire
  - EDO
tags:
  - type/concept
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Derivative]]"
  - "[[Function]]"
  - "[[Exponential Function]]"
  - "[[Mathematical Model]]"
related:
  - "[[Direction Field]]"
  - "[[Separable Differential Equation]]"
  - "[[Linear Differential Equation]]"
  - "[[Euler Method]]"
  - "[[Dynamical System]]"
  - "[[Fixed Point]]"
  - "[[Phase Line]]"
  - "[[Second-Order Linear Differential Equation]]"
  - "[[System of Differential Equations]]"
  - "[[Partial Differential Equation]]"
  - "[[Exponential Growth]]"
  - "[[Logistic Growth]]"
  - "[[Rate Law]]"
  - "[[Messenger RNA]]"
  - "[[Stochastic Gene Expression]]"
projects: []
sources:
  - "[[Calculus (OpenStax)]]"
  - "[[MIT 18.03SC - Differential Equations]]"
  - "[[Nonlinear Dynamics and Chaos (Strogatz)]]"
  - "[[Mathematical Biology (Murray)]]"
  - "[[Schwanhäusser 2011 - Global Quantification of Mammalian Gene Expression Control]]"
  - "[[Gillespie 1977 - Exact Stochastic Simulation of Coupled Chemical Reactions]]"
---

# Ordinary Differential Equation

> [!abstract]
> An ordinary differential equation states how fast a quantity changes as a function of its current value (and possibly of time); solving it means finding every function of time whose derivative obeys that rule.

## Definition

An **ordinary differential equation** (ODE) is an equation that relates an unknown function $y(t)$ of **one** independent variable to its derivatives $y', y'', \dots$. Its **order** is the order of the highest derivative that appears. A **solution** on an interval $I$ is a function, differentiable as often as the equation requires, that makes the equation true at every $t \in I$. The set of all solutions is the **general solution**; fixing the value of $y$ (and of its derivatives, for higher orders) at one time $t_0$ gives an **initial value problem**, whose solution is a **particular solution**.[^os4][^1803] "Ordinary" means a single independent variable; equations with derivatives in several variables (time and space) are [[Partial Differential Equation|partial differential equations]].

## Why it matters

- **Every kinetic statement is an ODE.** "Cells divide at a constant per-capita rate", "this mRNA is transcribed at a constant rate and each molecule is degraded with a fixed probability per hour", "the substrate is consumed at the Michaelis-Menten velocity": each sentence is a statement about a [[Derivative]] ([[Exponential Growth]], [[Messenger RNA]], [[Michaelis-Menten Kinetics]]).
- **Estimating rates from data.** A half-life measured after transcription shut-off, a growth rate from a plate reader, or a degradation rate from a pulse-chase experiment is a parameter of an ODE, obtained by fitting its solution to a time course ([[Rate Law]], [[Model Calibration]]).
- **Simulation code expects one standard form.** Numerical solvers take the right-hand side $f(t, y)$ of $y' = f(t, y)$ and an initial state; writing a model in that form, with a vector $y$ for several species, is the step that turns a biological sketch into a simulation ([[Euler Method]], [[Runge-Kutta Method]], [[Biochemical Kinetic Model]]).
- **Lab.** No Lab project integrates ODEs yet; the natural extension of [[07-evolution-simulator]] compares simulated allele frequencies with the deterministic selection equation $dp/dt = s\,p(1 - p)$.

## Core (L2)

### From a rate statement to an equation

Most biological ODEs are a **balance**: rate of change = what comes in − what goes out, with each term written from a mechanism.

1. **Growth.** If each cell divides at per-capita rate $r$ (h⁻¹), a population of $N$ cells gains $rN$ cells per hour: $\dfrac{dN}{dt} = rN$. With per-capita birth $b$ and death $d$, $r = b - d$.[^murray] Solved in [[Exponential Growth]].
2. **Production and degradation of an mRNA.** Transcription adds molecules at a constant rate $k$ (molecules per hour); each of the $m$ molecules present is degraded with probability rate $\gamma$ (h⁻¹), so $\gamma m$ molecules disappear per hour:

$$\frac{dm}{dt} = k - \gamma m.$$

> [!tip] In plain words
> Picture a sink: the tap adds $k$ per hour, and the drain flows faster the more there is, at $\gamma$ times the level. The level stops moving when both flows are equal. With $k = 20$ and $\gamma = 0.5$, that happens at 40 molecules.

Units check ([[Dimensional Analysis]]): $k$ and $\gamma m$ are both in molecules/h, and $\gamma$ is a per-molecule rate with half-life $t_{1/2} = \ln 2/\gamma$ ([[Rate Law]]). In mouse NIH3T3 fibroblasts, measured median half-lives were about 9 h for mRNAs and 46 h for proteins.[^schwan] The [[Messenger RNA]] note writes the same model with $k_s$ and $k_d$.

The pattern generalizes: per-capita processes give terms proportional to the quantity, constant sources give constant terms, saturable processes give terms such as $V_{\max} S/(K_m + S)$, and a time-varying input (a circadian transcription rate $k(t)$) gives explicit dependence on $t$.

### Three ways to classify an ODE

| Property | Definition | Test |
|---|---|---|
| **Order** | highest derivative present | find the largest $n$ in $y^{(n)}$ |
| **Linear** | $y, y', \dots, y^{(n)}$ appear only to the first power, multiplied by functions of $t$ alone: $a_n(t)y^{(n)} + \dots + a_1(t)y' + a_0(t)y = g(t)$ | no $y^2$, $y\,y'$, $\sqrt{y}$, $1/y$, $\sin y$, $y/(K + y)$... |
| **Autonomous** | $t$ does not appear explicitly: $y' = f(y)$ | rates depend only on the current state |

Linearity is a property of the unknown, not of the coefficients: a first-order linear ODE in standard form is $y' + p(t)y = q(t)$.[^os4] Autonomy concerns the independent variable only.[^strogatz] The two properties are independent:

| Equation | Biology | Order | Linear | Autonomous |
|---|---|---:|:---:|:---:|
| $N' = rN$ | exponential growth | 1 | yes | yes |
| $m' = k - \gamma m$ | mRNA production and decay | 1 | yes | yes |
| $m' = k(t) - \gamma m$ | rhythmic transcription | 1 | yes | no |
| $N' = rN(1 - N/K)$ | [[Logistic Growth]] | 1 | no | yes |
| $S' = -V_{\max}S/(K_m + S)$ | substrate depletion ([[Michaelis-Menten Kinetics]]) | 1 | no | yes |
| $m x'' = -\kappa x$ | a bond as a spring ([[Newton's Laws of Motion]]) | 2 | yes | yes |

```mermaid
flowchart LR
    A["Rate statement<br/>inflow - outflow"] --> B["ODE + initial condition<br/>y' = f(t, y), y(t0) = y0"]
    B --> C{"Classify:<br/>order, linear, autonomous"}
    C -->|"y' = g(t) h(y)"| D["Separable Differential Equation"]
    C -->|"y' + p(t) y = q(t)"| E["Linear Differential Equation"]
    C -->|"no formula"| F["Direction Field, Euler Method"]
    C -->|"autonomous 1D"| G["Fixed Point, Phase Line"]
    C -->|"order 2, linear"| H["Second-Order Linear Differential Equation"]
```

### Solutions, initial conditions and steady states

**A family, then one member.** Every function $m(t) = k/\gamma + Ce^{-\gamma t}$, for any constant $C$, solves $m' = k - \gamma m$: differentiate, $m' = -\gamma C e^{-\gamma t}$, and compare with $k - \gamma m = k - k - \gamma C e^{-\gamma t}$. One first-order equation leaves one free constant; the initial value $m(0) = m_0$ fixes $C = m_0 - k/\gamma$.[^os4] An $n$-th order equation leaves $n$ constants and needs $n$ initial conditions (position and velocity for Newton's law).

**Checking a proposed solution** needs only differentiation: substitute it into both sides, check that they agree for every $t$ in the interval, then check the initial condition. A wrong candidate fails the first test at some $t$; a right formula with the wrong constant fails the second.

**Constant solutions.** Setting $y' = 0$ gives the states where nothing changes: $m^* = k/\gamma$ for the mRNA, $N^* = 0$ and $N^* = K$ for the logistic equation. These steady states are the subject of [[Fixed Point]]; whether nearby solutions approach them is the subject of [[Phase Line]].

## Advanced (L3)

**Existence and uniqueness.** For $y' = f(t, y)$, $y(t_0) = y_0$: if $f$ and $\partial f/\partial y$ are continuous near $(t_0, y_0)$, a solution exists on some interval around $t_0$ and it is unique.[^strogatz] Two consequences matter in modeling:

- *Solution curves never cross*, so in a one-dimensional autonomous model a trajectory cannot overtake an equilibrium or oscillate ([[Phase Line]]).
- *"Some interval" can be short.* $y' = y^2$, $y(0) = 1$ has the solution $y = 1/(1 - t)$, which blows up at $t = 1$, although $f(y) = y^2$ is perfectly smooth. Linear equations never blow up this way ([[Linear Differential Equation]]).

When $\partial f/\partial y$ is unbounded, uniqueness can fail: $y' = 3y^{2/3}$, $y(0) = 0$ is solved by both $y = 0$ and $y = t^3$ (Exercise 4).

**Higher order is first order in disguise.** Introducing $v = x'$ turns $x'' = -\omega^2 x$ into the pair $x' = v$, $v' = -\omega^2 x$. Any $n$-th order ODE becomes a system of $n$ first-order equations for a state vector, the form used by every solver and by the geometric view of [[Dynamical System]] and [[System of Differential Equations]].[^strogatz]

**What the deterministic equation describes.** With tens of mRNA molecules per cell, production and decay are random events. Gillespie contrasted deterministic rate equations with the stochastic description of the same reactions and pointed out that rate equations miss the fluctuations that matter when molecule numbers are small.[^gillespie] For the linear birth-death process, the ODE still describes the **mean** exactly: in a short interval $dt$, one molecule is made with probability $k\,dt$ and one is lost with probability $\gamma m\,dt$, so $\mathbb{E}[dm] = (k - \gamma\,\mathbb{E}[m])\,dt$. For nonlinear rates this exact correspondence breaks down ([[Stochastic Gene Expression]], [[Gillespie Algorithm]]).

## Mathematical representation

- **General form**: $F(t, y, y', \dots, y^{(n)}) = 0$; **explicit form**: $y^{(n)} = f(t, y, y', \dots, y^{(n-1)})$.
- **First-order initial value problem**: $y' = f(t, y)$, $y(t_0) = y_0$, with $f : D \subseteq \mathbb{R} \times \mathbb{R}^d \to \mathbb{R}^d$ for a system of $d$ species.
- **Linearity** as an operator property: with $L[y] = a_n(t)y^{(n)} + \dots + a_0(t)y$, the ODE $L[y] = g$ is linear because $L[c_1y_1 + c_2y_2] = c_1L[y_1] + c_2L[y_2]$. Consequence (superposition): solutions of $L[y] = 0$ form a [[Vector Space]], and the solutions of $L[y] = g$ are one particular solution plus that space.
- **Autonomy** as time-shift invariance: if $y' = f(y)$ and $z(t) = y(t - \tau)$, then $z'(t) = y'(t - \tau) = f(y(t - \tau)) = f(z(t))$. Starting the experiment an hour later shifts the curve by an hour; with a time-dependent input $k(t)$ it does not.

## Computational representation

In code, an ODE is its right-hand side, a function `f(t, y)` returning $dy/dt$, plus an initial condition. Checking a candidate solution numerically means computing its **residual** $y'(t) - f(t, y(t))$, with the derivative from a central difference ([[Derivative]]).

```python
import math

def mrna_rhs(t: float, m: float, k: float = 20.0, gamma: float = math.log(2) / 9.0) -> float:
    """dm/dt = k - gamma * m: transcription k (molecules/h), first-order decay gamma (1/h)."""
    return k - gamma * m

def residual(y, f, t: float, h: float = 1e-5) -> float:
    """How far the candidate y(t) is from satisfying y' = f(t, y) at time t."""
    dydt = (y(t + h) - y(t - h)) / (2 * h)          # central difference for y'(t)
    return dydt - f(t, y(t))

k, gamma, m0 = 20.0, math.log(2) / 9.0, 0.0       # k invented; 9 h median mRNA half-life
candidates = {
    "k/g + (m0 - k/g) exp(-g t)": lambda t: k / gamma + (m0 - k / gamma) * math.exp(-gamma * t),
    "k t exp(-g t)":              lambda t: k * t * math.exp(-gamma * t),
    "k/g (constant)":             lambda t: k / gamma,
}
for name, y in candidates.items():
    worst = max(abs(residual(y, mrna_rhs, t)) for t in (0.5, 5, 10, 20, 40))
    print(f"{name:27s} y(0) = {y(0):6.1f}   max |residual| = {worst:.1e}")
```

Output:

```text
k/g + (m0 - k/g) exp(-g t)  y(0) =    0.0   max |residual| = 1.4e-09
k t exp(-g t)               y(0) =    0.0   max |residual| = 1.9e+01
k/g (constant)              y(0) =  259.7   max |residual| = 0.0e+00
```

The first candidate solves the initial value problem (the residual is finite-difference noise). The second has the right initial value but is not a solution. The third solves the ODE but not the initial condition $m(0) = 0$. SciPy's `solve_ivp` takes a right-hand side of the same form, with `y` an array for systems (run in [[Euler Method#Implementation]]).

## Worked example

> [!example] An induced gene, from sentence to numbers
> A gene is switched on at $t = 0$ in cells that contain none of its mRNA. It is transcribed at $k = 20$ molecules/h (invented value), and its mRNA has the median half-life of 9 h measured in NIH3T3 cells.[^schwan]
>
> 1. **Equation**: $m' = 20 - \gamma m$, $m(0) = 0$, with $\gamma = \ln 2 / 9 = 0.0770$ h⁻¹. First order, linear, autonomous.
> 2. **Steady state**: $m' = 0 \Rightarrow m^* = k/\gamma = 259.7$ molecules.
> 3. **Proposed solution**: $m(t) = m^*(1 - e^{-\gamma t})$. Check: $m' = m^*\gamma e^{-\gamma t} = k e^{-\gamma t}$ and $k - \gamma m = k - k(1 - e^{-\gamma t}) = k e^{-\gamma t}$, equal; $m(0) = 0$. It is the solution (unique, by the theorem above).
> 4. **Numbers**: $m(9\text{ h}) = 129.8$ (half of $m^*$ after one half-life), $m(24\text{ h}) = 218.8$, and 90 % of $m^*$ (233.7) is reached at $t = \ln 10/\gamma = 29.9$ h.
>
> The approach to steady state is timed by the degradation rate alone; $k$ only sets the level. [[Linear Differential Equation]] derives this in general.

## Common misconceptions

> [!warning] "A linear ODE has straight-line solutions"
> Linear refers to how the unknown enters the equation. $N' = rN$ is linear and its solutions are exponentials; $N' = r$ (constant) is the one whose solutions are straight lines.

> [!warning] "Coefficients that depend on time make an equation nonlinear"
> $m' = k(t) - \gamma(t)m$ is linear and non-autonomous; the logistic equation is nonlinear and autonomous. Linearity and autonomy are separate questions.

> [!warning] "The equation determines the curve"
> An ODE determines a family of curves. The model's prediction also needs the initial state, which is a measured quantity with its own error, and fitting a time course usually estimates $y_0$ along with the rates.

> [!warning] "An ODE model counts molecules exactly"
> A deterministic ODE describes concentrations or mean copy numbers. At a few molecules per cell, cell-to-cell variation is part of the biology, and a stochastic description is needed.[^gillespie]

## Exercises

> [!question] Exercise 1 (L2)
> Write an ODE (with units) for each statement and classify it: (a) bacteria exposed to an antibiotic die at per-capita rate $\delta$ = 0.5 h⁻¹; (b) a protein is translated at rate $\beta$ per mRNA molecule from a constant pool of $m$ mRNAs and degraded at rate $\alpha$; (c) a drug is infused into plasma at a constant rate $R$ (mg/h) and eliminated first order with rate constant $k_e$.

> [!success]- Solution
> (a) $N' = -\delta N$, $\delta$ in h⁻¹: first order, linear, autonomous. (b) $p' = \beta m - \alpha p$, with $\beta$ in proteins per mRNA per hour and $\alpha$ in h⁻¹: first order, linear, autonomous ($m$ is a constant here; if $m(t)$ varies, the equation stays linear but becomes non-autonomous). (c) $A' = R - k_e A$ for the amount $A$ (mg): first order, linear, autonomous. (b) and (c) have the same structure as mRNA production and decay; this is the one-compartment case of a [[Compartmental Model]].

> [!question] Exercise 2 (L2)
> Give order, linearity and autonomy: (a) $y' = t^2 y$; (b) $y'' + 3y' + 2y = \cos t$; (c) $y' = y(1 - y)(y - 0.2)$; (d) $y' = \sin y$; (e) $t\,y' + y = e^t$.

> [!success]- Solution
> (a) 1, linear, non-autonomous. (b) 2, linear, non-autonomous (because of $\cos t$). (c) 1, nonlinear (cubic in $y$), autonomous. (d) 1, nonlinear, autonomous. (e) 1, linear, non-autonomous; in standard form $y' + y/t = e^t/t$ for $t \neq 0$.

> [!question] Exercise 3 (L2)
> Show that $m(t) = (k/\gamma)(1 - e^{-\gamma t})$ satisfies $m' = k - \gamma m$ but $m(t) = k\,t\,e^{-\gamma t}$ does not, although both start at 0. What does the second curve do at large $t$, and why is that biologically wrong for constant transcription?

> [!success]- Solution
> The first is checked in the worked example. For the second, $m' = k e^{-\gamma t} - \gamma k t e^{-\gamma t}$, while $k - \gamma m = k - \gamma k t e^{-\gamma t}$; they differ by $k(1 - e^{-\gamma t}) \neq 0$ for $t > 0$. The candidate rises then decays back to 0, as if transcription stopped; with constant $k$ the level must settle at $k/\gamma$. This is the residual of about 19 molecules/h found in the code at $t = 40$ h.

> [!question] Exercise 4 (L3)
> Show that $y' = 3y^{2/3}$, $y(0) = 0$ has the two solutions $y = 0$ and $y = t^3$ (and in fact infinitely many). Which hypothesis of the uniqueness theorem fails? Why should a modeler worry about a rate law of the form $\sqrt{y}$ near $y = 0$?

> [!success]- Solution
> $y = 0$ gives $0 = 0$. For $y = t^3$: $y' = 3t^2$ and $3(t^3)^{2/3} = 3t^2$. For any $c \geq 0$, $y = 0$ for $t \leq c$ and $(t - c)^3$ after is also a solution. Here $\partial f/\partial y = 2y^{-1/3}$ is unbounded at $y = 0$, so the theorem does not apply. A rate law with a fractional power of the state has the same defect: the model does not determine when a quantity leaves (or reaches) zero, and numerical solvers can behave erratically there.

> [!question] Exercise 5 (L3, Python)
> With `residual` from the code above, test (a) the logistic closed form $N(t) = K/(1 + (K/N_0 - 1)e^{-rt})$ for $r = 0.8$ h⁻¹, $K = 1.2$, $N_0 = 0.02$; (b) the sum of two logistic solutions ($N_0 = 0.02$ and $0.1$); (c) the sum of two solutions of $y' = -\gamma y$. Relate the results to linearity.

> [!success]- Solution
> ```python
> r, K = 0.8, 1.2
> def logistic_rhs(t, N): return r * N * (1 - N / K)
> def logistic(N0): return lambda t: K / (1 + (K / N0 - 1) * math.exp(-r * t))
> def decay_rhs(t, y): return -gamma * y
> def decay(y0): return lambda t: y0 * math.exp(-gamma * t)
> tests = {
>     "logistic closed form, N0=0.02": (logistic(0.02), logistic_rhs),
>     "sum of two logistic solutions": (lambda t: logistic(0.02)(t) + logistic(0.1)(t), logistic_rhs),
>     "sum of two decay solutions":    (lambda t: decay(3.0)(t) + decay(5.0)(t), decay_rhs),
> }
> for name, (y, f) in tests.items():
>     worst = max(abs(residual(y, f, t)) for t in (0.5, 2, 5, 8, 12))
>     print(f"{name:31s} max |residual| = {worst:.1e}")
> # logistic closed form, N0=0.02   max |residual| = 1.1e-11
> # sum of two logistic solutions   max |residual| = 1.9e+00
> # sum of two decay solutions      max |residual| = 5.6e-11
> ```
>
> (a) The closed form is a solution (derived in [[Separable Differential Equation]]). (b) The sum of two logistic curves is not: superposition fails for a nonlinear equation (the sum would approach $2K$, not $K$). (c) For the linear decay equation the sum is again a solution, as the operator identity $L[y_1 + y_2] = L[y_1] + L[y_2]$ predicts.

> [!question] Exercise 6 (L3)
> Rewrite the damped oscillator $x'' + c\,x' + \omega^2 x = 0$ as a first-order system, and use the time-shift property to explain why, in an autonomous model, the time to go from one state to another does not depend on when the experiment started.

> [!success]- Solution
> With $v = x'$: $x' = v$, $v' = -\omega^2 x - c\,v$, a linear autonomous system for the state $(x, v)$ ([[Second-Order Linear Differential Equation]]). If $y(t)$ is a solution of an autonomous system, so is $y(t - \tau)$ for every $\tau$ (Mathematical representation), and by uniqueness the solution through a given state is the same curve shifted in time. The travel time between two states along it is therefore independent of the starting clock time. A circadian input $k(t)$ breaks this: the same initial state evolves differently at dawn and at dusk.

## Mastery checklist

- [ ] 1 Recognized: I can say what an ODE, its order, a solution and an initial value problem are.
- [ ] 2 Understood: I can classify an equation by order, linearity and autonomy, and explain why the three are independent.
- [ ] 3 Practiced: I can turn a sentence about rates into an ODE with consistent units, and check a proposed solution by hand and with a residual in Python.
- [ ] 4 Applied: I can write a published kinetic model (mRNA and protein, a pharmacokinetic compartment) in the `f(t, y)` form a solver takes, with parameters and units from the paper.
- [ ] 5 Explained: I can teach existence and uniqueness, blow-up and non-uniqueness, the reduction of order, and when a deterministic ODE is the wrong description of molecules.

## References

[^os4]: [[Calculus (OpenStax)]], Volume 2, ch. 4 "Introduction to Differential Equations" (order, general and particular solutions, initial value problems; 4.5 "First-order Linear Equations" for the standard form).
[^1803]: [[MIT 18.03SC - Differential Equations]], Unit I "First Order Differential Equations" (modeling physical systems with first-order ODEs).
[^strogatz]: [[Nonlinear Dynamics and Chaos (Strogatz)]], 3rd ed. (2024), one-dimensional flows: autonomous equations, the existence and uniqueness theorem, and the rewriting of higher-order equations as first-order systems.
[^murray]: [[Mathematical Biology (Murray)]], 3rd ed. (2002), Volume I: continuous population models written as ODEs from birth and death rates.
[^schwan]: [[Schwanhäusser 2011 - Global Quantification of Mammalian Gene Expression Control]], *Nature* 473:337-342: median half-lives of about 9 h for mRNAs and 46 h for proteins in mouse NIH3T3 cells (one cell line in steady-state culture).
[^gillespie]: [[Gillespie 1977 - Exact Stochastic Simulation of Coupled Chemical Reactions]], *J. Phys. Chem.* 81:2340-2361: deterministic rate equations versus the stochastic description of the same reactions.
