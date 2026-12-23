---
aliases:
  - Euler's Method
  - Forward Euler Method
  - Explicit Euler Method
  - Méthode d'Euler
tags:
  - type/algorithm
  - domain/mathematics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Ordinary Differential Equation]]"
  - "[[Direction Field]]"
  - "[[Linear Approximation]]"
  - "[[Taylor Series]]"
  - "[[Big O Notation]]"
related:
  - "[[Runge-Kutta Method]]"
  - "[[Stiff Differential Equation]]"
  - "[[Newton's Laws of Motion]]"
  - "[[Molecular Dynamics Simulation]]"
  - "[[Langevin Equation]]"
  - "[[Mathematical Model]]"
  - "[[Linear Differential Equation]]"
  - "[[Gillespie Algorithm]]"
  - "[[Bistability]]"
  - "[[Floating-Point Arithmetic]]"
projects: []
sources:
  - "[[Calculus (OpenStax)]]"
  - "[[MIT 18.03SC - Differential Equations]]"
  - "[[Nonlinear Dynamics and Chaos (Strogatz)]]"
---

# Euler Method

> [!abstract]
> Euler's method approximates the solution of $y' = f(t, y)$ by walking along the direction field in short straight steps, $y_{n+1} = y_n + h\,f(t_n, y_n)$; its error is proportional to the step $h$, so halving the step halves the error and comparing two step sizes estimates it.

## Problem

- **Input**: the right-hand side $f(t, y)$ of a first-order ODE (or system, $y \in \mathbb{R}^d$), an initial state $y_0$ at time $t_0$, a step size $h > 0$ and a number of steps $N$ (or a final time $T = t_0 + Nh$).
- **Output**: approximations $y_n \approx y(t_n)$ at the grid times $t_n = t_0 + nh$, $n = 0, \dots, N$.
- **Biological use**: simulating any kinetic model without a closed form (gene circuits with [[Hill Function|Hill]] repression, epidemics, [[Michaelis-Menten Kinetics|enzyme networks]]), and understanding what library solvers do before trusting them ([[Biochemical Kinetic Model]]).

## Intuition

At the current point $(t_n, y_n)$, the equation gives the slope of the solution through it: the segment of the [[Direction Field]] there. Follow that tangent line for a time $h$ ([[Linear Approximation]]), land at a new point, read the new slope, repeat.[^os42][^1803] Each step makes a small error because the true solution curves away from its tangent; the errors accumulate over the $N = T/h$ steps. On a concave solution (such as the approach to steady state below) the tangent overshoots; on a convex one (exponential growth) it undershoots.

![[euler-method-steps-production-degradation.svg]]

## Mathematical formulation

$$y_{n+1} = y_n + h\,f(t_n, y_n), \qquad t_{n+1} = t_n + h.$$

> [!tip] In plain words
> From the current value, read the slope and walk straight along it for a short time $h$, then start again from the new point. With value 10, slope 3 and a step of 0.1, the next value is 10.3.

**Where it comes from.** For a smooth solution, Taylor's theorem ([[Taylor Series]]) gives

$$y(t_n + h) = y(t_n) + h\,y'(t_n) + \frac{h^2}{2}\,y''(\xi_n) = y(t_n) + h\,f(t_n, y(t_n)) + \frac{h^2}{2}\,y''(\xi_n)$$

for some $\xi_n \in (t_n, t_{n+1})$. Euler keeps the first two terms.

> [!tip] In plain words
> The value one step ahead is the present value, plus slope × step, plus a small correction for the bend of the curve. Euler's method drops that correction. If a small step is halved, the dropped part becomes about four times smaller.

**Two errors.** The **local truncation error**, made in one step starting from the exact value, is $\tau_{n+1} = \frac{h^2}{2}y''(\xi_n) = O(h^2)$. Over a fixed interval $T$ there are $T/h$ steps, so the **global error** $e_n = y_n - y(t_n)$ is $O(h)$: Euler is a **first-order** method.[^strogatz] Two consequences:

- **Estimating the error from the step size.** If $y_h(T) \approx y(T) + Ch$, then $y_{2h}(T) \approx y(T) + 2Ch$, so $y_{2h}(T) - y_h(T) \approx Ch$ is an estimate of the error of $y_h(T)$. Each extra correct digit costs ten times more steps.
- **Richardson extrapolation.** $2y_h(T) - y_{2h}(T)$ cancels the $Ch$ term and is accurate to $O(h^2)$ (Exercise 2).

## Algorithm

```text
EULER(f, t0, y0, h, N):
    t ← t0 ; y ← y0
    path ← [(t, y)]
    for n = 1 .. N:
        s ← f(t, y)            # slope of the field at the current point (one evaluation)
        y ← y + h · s          # follow the tangent for a time h (vector update)
        t ← t + h
        append (t, y) to path
    return path
```

```mermaid
flowchart LR
    A["state (t_n, y_n)"] --> B["slope s = f(t_n, y_n)"]
    B --> C["y_n+1 = y_n + h s<br/>t_n+1 = t_n + h"]
    C --> D{"t_n+1 < T ?"}
    D -->|yes| A
    D -->|no| E["trajectory y_0 ... y_N"]
```

## Complexity

For a system of $d$ equations and $N = T/h$ steps:

| | Time | Space | Steps for global error $\varepsilon$ |
|---|---|---|---|
| Euler (order 1) | $N$ evaluations of $f$, plus $O(Nd)$ arithmetic | $O(d)$, or $O(Nd)$ to keep the trajectory | $N \propto \varepsilon^{-1}$ |
| Classical Runge-Kutta, RK4 (order 4) | $4N$ evaluations of $f$ | same | $N \propto \varepsilon^{-1/4}$ |

The cost of an evaluation of $f$ dominates for large models. Higher-order methods such as fourth-order Runge-Kutta have global error $O(h^4)$ for four evaluations per step,[^strogatz] and adaptive versions choose $h$ automatically from an error estimate of the kind derived above ([[Runge-Kutta Method]]). The toggle-switch run below shows the difference: Euler needs about 2,000 evaluations to get three decimals right, an adaptive Runge-Kutta solver 170 to get four.

## Implementation

```python
import math

def euler(f, t0, y0, h, n):
    """n forward Euler steps of y' = f(t, y) for a state vector y0 (list). Returns [(t, y), ...]."""
    t, y = t0, list(y0)
    path = [(t, y)]
    for _ in range(n):
        slope = f(t, y)                                   # one evaluation of f per step
        y = [yi + h * si for yi, si in zip(y, slope)]     # follow the tangent for a time h
        t += h
        path.append((t, y))
    return path

# 1. Convergence on a model with a closed form: dm/dt = 20 - 0.1 m, m(0) = 0, up to t = 10 h
f = lambda t, y: [20 - 0.1 * y[0]]
exact = 200 * (1 - math.exp(-1.0))
prev = None
for h in (5, 2.5, 1.25, 0.625, 0.3125):
    m = euler(f, 0.0, [0.0], h, round(10 / h))[-1][1][0]
    est = f"{prev - m:+.3f}" if prev is not None else "   n/a"
    print(f"h = {h:<6} m(10) = {m:8.3f}  error = {m - exact:+.3f}  error/h = {(m - exact) / h:.3f}  estimated error m_2h - m_h = {est}")
    prev = m
print(f"exact m(10) = {exact:.3f}")

# 2. A model with no closed form: two genes repressing each other (dimensionless, invented parameters)
a, n_hill = 4.0, 2
toggle = lambda t, y: [a / (1 + y[1] ** n_hill) - y[0], a / (1 + y[0] ** n_hill) - y[1]]
for h in (0.5, 0.1, 0.01, 0.001):
    t_end, (u, v) = euler(toggle, 0.0, [2.0, 0.1], h, round(2 / h))[-1]
    print(f"toggle h = {h:<5} steps = {round(2 / h):4d}  u(2) = {u:.4f}  v(2) = {v:.4f}")

from scipy.integrate import solve_ivp
sol = solve_ivp(toggle, (0, 2), [2.0, 0.1], method="RK45", rtol=1e-8, atol=1e-10)
print(f"solve_ivp RK45:            u(2) = {sol.y[0, -1]:.4f}  v(2) = {sol.y[1, -1]:.4f}  f evaluations = {sol.nfev}")
u, v = euler(toggle, 0.0, [2.0, 0.1], 0.01, 3000)[-1][1]
print(f"after t = 30 (h = 0.01): u = {u:.4f}, v = {v:.4f}; fixed point 2 + sqrt(3) = {2 + 3 ** 0.5:.4f}")
```

Output:

```text
h = 5      m(10) =  150.000  error = +23.576  error/h = 4.715  estimated error m_2h - m_h =    n/a
h = 2.5    m(10) =  136.719  error = +10.295  error/h = 4.118  estimated error m_2h - m_h = +13.281
h = 1.25   m(10) =  131.278  error = +4.854  error/h = 3.883  estimated error m_2h - m_h = +5.441
h = 0.625  m(10) =  128.785  error = +2.361  error/h = 3.778  estimated error m_2h - m_h = +2.493
h = 0.3125 m(10) =  127.589  error = +1.165  error/h = 3.727  estimated error m_2h - m_h = +1.196
exact m(10) = 126.424
toggle h = 0.5   steps =    4  u(2) = 3.3622  v(2) = 0.3695
toggle h = 0.1   steps =   20  u(2) = 3.3896  v(2) = 0.3470
toggle h = 0.01  steps =  200  u(2) = 3.3845  v(2) = 0.3428
toggle h = 0.001 steps = 2000  u(2) = 3.3839  v(2) = 0.3424
solve_ivp RK45:            u(2) = 3.3838  v(2) = 0.3423  f evaluations = 170
after t = 30 (h = 0.01): u = 3.7321, v = 0.2679; fixed point 2 + sqrt(3) = 3.7321
```

Reading the output:

- **First order, measured.** The error divided by $h$ settles near 3.7: halving $h$ halves the error. The step-halving estimate $m_{2h} - m_h$ (1.196) is close to the true error of the finest run (1.165), without knowing the exact answer.
- **No closed form, same check.** For the toggle switch, the digits that stop changing as $h$ shrinks are the trustworthy ones; the coarsest step ($h = 0.5$, four steps) is not yet in the regime where the error is proportional to $h$.
- **Library solvers.** SciPy's `solve_ivp` takes the same `f(t, y)` and, with an adaptive Runge-Kutta method, reaches higher accuracy with 170 evaluations.
- **Long-time behavior.** The trajectory settles at the "gene 1 on" steady state $u = 2 + \sqrt 3$, $v = 2 - \sqrt 3$ (solve $u = 4/(1 + v^2)$, $v = 4/(1 + u^2)$; a [[Fixed Point]] can have a closed form when the trajectory does not). Starting with $v > u$ would end in the mirror state: the circuit is bistable ([[Bistability]]).

## Worked example

> [!example] Three Euler steps by hand
> $m' = 20 - 0.1m$, $m(0) = 0$ (production-degradation with invented $k = 20$ molecules/h, $\gamma = 0.1$ h⁻¹), step $h = 2$ h.
>
> | $n$ | $t_n$ (h) | $m_n$ | slope $20 - 0.1m_n$ | $m_{n+1} = m_n + 2 \cdot$ slope | exact $200(1 - e^{-0.1t})$ |
> |---:|---:|---:|---:|---:|---:|
> | 0 | 0 | 0 | 20 | 40 | 0 |
> | 1 | 2 | 40 | 16 | 72 | 36.25 |
> | 2 | 4 | 72 | 12.8 | 97.6 | 65.94 |
> | 3 | 6 | 97.6 | | | 90.24 |
>
> Euler overshoots at every step (error 7.4 at $t = 6$ h, 8 %) because the solution is concave: its slope decreases along the way, and Euler uses the slope at the start of each step. The steady state is still found exactly: at $m = 200$ the slope is 0 and Euler stays put.

## Limitations

> [!warning] Slow convergence
> The global error is only $O(h)$. Ten times more accuracy costs ten times more steps, which is why production solvers use higher-order, adaptive methods ([[Runge-Kutta Method]]).

> [!warning] Conditional stability, negative concentrations
> For decay $y' = -\gamma y$, Euler gives $y_{n+1} = (1 - h\gamma)y_n$. With $h > 1/\gamma$ the factor is negative and concentrations alternate in sign; with $h > 2/\gamma$ they explode (Exercise 3). A model with one fast reaction (a quick binding step next to slow transcription) forces a tiny $h$ on the whole simulation: that is stiffness, handled by implicit solvers ([[Stiff Differential Equation]]).

> [!warning] Energy drift in oscillators
> For an undamped oscillator Euler multiplies the energy by $1 + h^2\omega^2$ at every step (Exercise 5), so simulated vibrations grow. Molecular dynamics uses the Verlet integrator instead, compared with Euler in [[Newton's Laws of Motion#Deeper (L2)]].

> [!warning] Deterministic only
> With a few molecules per cell, an ODE, however accurately integrated, misses the fluctuations; exact stochastic simulation uses the [[Gillespie Algorithm]].

## Variants and successors

- **Backward (implicit) Euler**: $y_{n+1} = y_n + h\,f(t_{n+1}, y_{n+1})$, an equation to solve at each step. For decay it gives $y_{n+1} = y_n/(1 + h\gamma)$, positive and stable for every $h$: the prototype of stiff solvers ([[Stiff Differential Equation]]).
- **Improved Euler (Heun)**: average the slopes at the start and at the Euler-predicted end of the step; second order for two evaluations.[^strogatz]
- **Runge-Kutta methods**: several slope evaluations per step combined to cancel error terms; RK4 is fourth order, and embedded pairs give adaptive step control ([[Runge-Kutta Method]]).[^strogatz]
- **Semi-implicit Euler and Verlet**: update velocity then position with the new velocity; they preserve the long-time energy behavior of mechanical systems ([[Newton's Laws of Motion]], [[Molecular Dynamics Simulation]]).
- **Euler-Maruyama**: the stochastic Euler step for equations with noise, used for the [[Langevin Equation]].

## Advanced (L3)

**Proof of first order.** Let $f$ be Lipschitz in $y$ with constant $L$ ($|f(t, y) - f(t, z)| \leq L|y - z|$) and $|y''| \leq M$. Subtracting the Taylor expansion of the exact solution from the Euler step,

$$e_{n+1} = e_n + h\big[f(t_n, y_n) - f(t_n, y(t_n))\big] - \tau_{n+1} \;\Rightarrow\; |e_{n+1}| \leq (1 + hL)|e_n| + \frac{Mh^2}{2}.$$

> [!tip] In plain words
> The new error has two sources. The old error is slightly amplified, because the slope was read at a slightly wrong point. A fresh error is added, because the curve bends while the step is straight. The bars mean "size without the sign".

Iterating from $e_0 = 0$ and using $(1 + hL)^n \leq e^{nhL}$:

$$|e_n| \leq \frac{Mh}{2L}\left(e^{L(t_n - t_0)} - 1\right).$$

> [!tip] In plain words
> This is a ceiling: the error may be far smaller, but not larger. Halving the step halves the ceiling. A longer time makes it grow exponentially, because each step can amplify the errors made before.

The bound is proportional to $h$ (first order) and grows exponentially with the time horizon: long simulations of models with strong sensitivity ($L$ large) need much smaller steps than short ones.

**Stability region.** On the test equation $y' = \lambda y$ ($\lambda \in \mathbb{C}$, the local behavior of any linearized model), Euler gives $y_{n+1} = (1 + h\lambda)y_n$. The numerical solution decays only if $|1 + h\lambda| < 1$: $h\lambda$ must lie in the disk of radius 1 centered at $-1$. Real decay rates ($\lambda = -\gamma$) need $h < 2/\gamma$; purely oscillatory modes ($\lambda = \pm i\omega$) give $|1 + ih\omega| > 1$ for every $h$, which is the energy drift above. The eigenvalues of the [[Jacobian Matrix]] of a kinetic model therefore set the largest usable step ([[Linear Stability Analysis]]).

**Floating point.** Shrinking $h$ reduces truncation error but increases the number of additions; at extremely small steps rounding error ([[Floating-Point Arithmetic]]) stops the improvement, as for finite differences in [[Derivative]].

## Exercises

> [!question] Exercise 1 (L2)
> Apply two Euler steps with $h = 1$ h to exponential growth $N' = 0.5N$, $N(0) = 100$. Compare with the exact $N(2) = 100e$, and explain the sign of the error from the shape of the solution.

> [!success]- Solution
> $N_1 = 100 + 1 \cdot 50 = 150$; $N_2 = 150 + 75 = 225$. Exact: $100e^{1} = 271.8$. Euler underestimates by 46.8 (17 %): the solution is convex (its slope increases), and each step uses the slope at its start, which is the smallest slope on the step. In general Euler gives $N_n = N_0(1 + rh)^n$, which tends to $N_0e^{rt}$ as $h \to 0$ ([[Exponential Function]]).

> [!question] Exercise 2 (L2)
> For $y' = y$, $y(0) = 1$, Euler gives $y(1) \approx (1 + h)^{1/h}$: 2.59374 with $h = 0.1$ and 2.65330 with $h = 0.05$. Without using $e$, estimate the error of the second value and give a Richardson-extrapolated estimate. Then compare with $e = 2.71828$.

> [!success]- Solution
> Estimated error of $y_{0.05}$: $y_{0.05} - y_{0.1} = 0.05956$ (the error is about the difference, because it is proportional to $h$). True error: $e - 2.65330 = 0.06498$, so the estimate has the right size. Richardson: $2(2.65330) - 2.59374 = 2.71285$, error 0.0054, twelve times smaller than either Euler result, at no extra cost.

> [!question] Exercise 3 (L3)
> An unstable mRNA has $\gamma = 2$ h⁻¹ (half-life about 21 min). Apply six Euler steps to $m' = -\gamma m$, $m(0) = 1$, with $h = 0.25$, $0.75$ and $1.25$ h. Describe each result, and give the largest step that keeps the solution positive and the largest that keeps it bounded.

> [!success]- Solution
> The factor per step is $1 - 2h$: 0.5, −0.5, −1.5.
>
> ```python
> g = 2.0
> for h in (0.25, 0.75, 1.25):
>     ys = [round(y[0], 4) for _, y in euler(lambda t, y: [-g * y[0]], 0.0, [1.0], h, 6)]
>     print(h, 1 - h * g, ys)
> # 0.25 0.5 [1.0, 0.5, 0.25, 0.125, 0.0625, 0.0312, 0.0156]
> # 0.75 -0.5 [1.0, -0.5, 0.25, -0.125, 0.0625, -0.0312, 0.0156]
> # 1.25 -1.5 [1.0, -1.5, 2.25, -3.375, 5.0625, -7.5938, 11.3906]
> ```
>
> $h = 0.25$: monotone decay with the right shape, but too fast: at $t = 1.5$ h Euler gives 0.0156 against the exact $e^{-3} = 0.050$. $h = 0.75$: the size decays but the sign alternates, negative molecule numbers. $h = 1.25$: oscillating explosion. Positivity requires $h \leq 1/\gamma = 0.5$ h; boundedness $h < 2/\gamma = 1$ h. In a model that also contains this fast step, every other variable is stuck with the same small step.

> [!question] Exercise 4 (L3, Python)
> With `euler` and `toggle` from the implementation, start from $(u, v) = (0.1, 2)$ and from $(1, 1.01)$, integrate to $t = 30$ with $h = 0.01$, and report the final states. Then explain, from the symmetry of the model, what happens from $(1, 1)$ exactly.

> [!success]- Solution
> ```python
> for start in ([0.1, 2.0], [1.0, 1.01], [1.0, 1.0]):
>     u, v = euler(toggle, 0.0, start, 0.01, 3000)[-1][1]
>     print(start, round(u, 4), round(v, 4))
> # [0.1, 2.0] 0.2679 3.7321
> # [1.0, 1.01] 0.2688 3.7288
> # [1.0, 1.0] 1.3788 1.3788
> ```
>
> Both asymmetric starts head for the mirror state where gene 2 is on ($v = 2 + \sqrt 3$); the start at $(1, 1.01)$ is still slightly short of it at $t = 30$ because it first lingers near the diagonal. The model is symmetric under swapping $u$ and $v$, so a trajectory starting on the diagonal $u = v$ stays on it and goes to the symmetric fixed point $u = v = 1.3788$ (where $u^3 + u = 4$). That point is a saddle (Jacobian eigenvalues $-2.31$ and $+0.31$): a 1 % asymmetry decides the fate. In a simulation, rounding errors can play that role, so results near a separatrix must be checked with several step sizes and starting points ([[Bistability]], [[Linear Stability Analysis]]).

> [!question] Exercise 5 (L3)
> For the oscillator $x' = v$, $v' = -\omega^2x$, show that one Euler step multiplies $E = v^2 + \omega^2x^2$ by exactly $1 + h^2\omega^2$. By what factor does the energy grow over one period when $h\omega = 0.1$?

> [!success]- Solution
> $x_{n+1} = x + hv$, $v_{n+1} = v - h\omega^2x$. Then $v_{n+1}^2 + \omega^2x_{n+1}^2 = v^2 - 2h\omega^2xv + h^2\omega^4x^2 + \omega^2x^2 + 2h\omega^2xv + h^2\omega^2v^2 = (1 + h^2\omega^2)(v^2 + \omega^2x^2)$. One period is $2\pi/(h\omega) = 62.8$ steps for $h\omega = 0.1$, so the energy grows by $(1.01)^{62.8} = 1.87$ per period: it nearly doubles every oscillation, whatever the initial condition. This is the drift seen numerically in [[Newton's Laws of Motion#Computational representation]].

## Mastery checklist

- [ ] 1 Recognized: I can state the Euler update and what problem it solves.
- [ ] 2 Understood: I can derive it from the tangent line or Taylor's theorem and explain why the local error is $O(h^2)$ and the global error $O(h)$.
- [ ] 3 Practiced: I can implement it for systems, measure its order, and estimate its error by halving the step.
- [ ] 4 Applied: I can simulate a published kinetic model, check convergence in $h$, and compare with `solve_ivp`.
- [ ] 5 Explained: I can teach the stability limit $h < 2/\gamma$, stiffness, energy drift, and when to switch to implicit, Runge-Kutta, Verlet or stochastic methods.

## References

[^os42]: [[Calculus (OpenStax)]], Volume 2, section 4.2 "Direction Fields and Numerical Methods" (Euler's method as a numerical approximation of the solution of an initial value problem).
[^1803]: [[MIT 18.03SC - Differential Equations]], Unit I "First Order Differential Equations" (Euler's method).
[^strogatz]: [[Nonlinear Dynamics and Chaos (Strogatz)]], 3rd ed. (2024), one-dimensional flows, the numerical solution of differential equations: Euler's method, the improved Euler method and the fourth-order Runge-Kutta method, with global errors proportional to $\Delta t$, $\Delta t^2$ and $\Delta t^4$.
