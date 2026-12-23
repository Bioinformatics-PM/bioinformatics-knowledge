---
aliases:
  - Difference Equation
  - Iterated Map
  - Recurrence Model
  - Logistic Map
  - Cobweb Diagram
  - Modèle à temps discret
tags:
  - type/concept
  - domain/mathematics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Mathematical Model]]"
  - "[[Exponential Growth]]"
  - "[[Derivative]]"
  - "[[Recurrence Relation]]"
related:
  - "[[Logistic Growth]]"
  - "[[Fixed Point]]"
  - "[[Linear Stability Analysis]]"
  - "[[Bifurcation]]"
  - "[[Dynamical System]]"
  - "[[Phase Line]]"
  - "[[Euler Method]]"
  - "[[Natural Selection]]"
  - "[[Fitness]]"
  - "[[Allele Frequency]]"
  - "[[Hardy-Weinberg Equilibrium]]"
  - "[[Wright-Fisher Model]]"
  - "[[Matrix Population Model]]"
projects:
  - "[[07-evolution-simulator]]"
sources:
  - "[[Nonlinear Dynamics and Chaos (Strogatz)]]"
  - "[[Mathematical Biology (Murray)]]"
  - "[[May 1976 - Simple Mathematical Models with Very Complicated Dynamics]]"
  - "[[Principles of Population Genetics (Hartl)]]"
---

# Discrete-Time Model

> [!abstract]
> A discrete-time model advances a state one step at a time, $x_{t+1} = f(x_t)$: its equilibria are the points where the graph of $f$ crosses the diagonal, they are stable when $|f'| < 1$ there, a cobweb diagram shows the whole orbit, and the one-line logistic map $x_{t+1} = r x_t (1 - x_t)$ already goes from equilibrium to cycles to chaos.

## Definition

A (first-order, autonomous) **discrete-time model** or **iterated map** is an update rule $x_{t+1} = f(x_t)$, $t = 0, 1, 2, \dots$, where $f$ maps the state space to itself; the sequence $x_0, x_1, x_2, \dots$ is the **orbit** of $x_0$.[^strogatz] A **fixed point** satisfies $x^* = f(x^*)$; a **cycle of period $p$** is a set of points that the map visits in turn, returning after $p$ steps. Such models describe populations whose generations do not overlap, where the state of one generation determines the next.[^murray][^may]

## Why it matters

- **Generations are steps.** Annual plants, many insects and the textbook models of population genetics (one generation of selection and random mating per step) are naturally discrete ([[Natural Selection]], [[Fitness]], [[Hardy-Weinberg Equilibrium]]).[^murray][^hartl]
- **Simulators are maps.** Every computer simulation advances in steps; [[07-evolution-simulator]] iterates an allele-frequency recursion and the [[Wright-Fisher Model]] adds sampling noise to it. A numerical solver such as the [[Euler Method]] is itself a map, which can produce oscillations the underlying ODE does not have (Exercise 6).
- **Erratic data need not be noise.** May showed that a one-line deterministic map can fluctuate in a way that looks random,[^may] a warning for anyone fitting population or expression time series.
- **Stability is a number.** Whether an equilibrium (an allele frequency, a population size) persists after a small disturbance is decided by one derivative, the multiplier $f'(x^*)$.

## Core (L2)

### Fixed points and their stability

A fixed point is where the graph of $f$ crosses the diagonal $x_{t+1} = x_t$. To test it, follow a small deviation $u_t = x_t - x^*$: by a first-order Taylor expansion ([[Derivative]]),

$$u_{t+1} = f(x^* + u_t) - x^* \approx f'(x^*)\,u_t \quad\Longrightarrow\quad u_t \approx \lambda^t u_0, \qquad \lambda = f'(x^*).$$

> [!tip] In plain words
> Each step multiplies a small gap by $\lambda$. With 0.5, a gap of 0.08 becomes 0.04, then 0.02, and dies out; with −0.5 it also changes side each time. With 2 it doubles at every step and runs away.

| Multiplier $\lambda = f'(x^*)$ | Behaviour near $x^*$ |
|---|---|
| $0 < \lambda < 1$ | stable, monotone approach |
| $-1 < \lambda < 0$ | stable, alternating (overshooting) approach |
| $\lambda > 1$ | unstable, monotone escape |
| $\lambda < -1$ | unstable, alternating escape |
| $\lvert\lambda\rvert = 1$ | linearization inconclusive |

The criterion is $|f'(x^*)| < 1$, **not** the sign test of continuous time, where $\dot x = g(x)$ is stable when $g'(x^*) < 0$ ([[Fixed Point]], [[Phase Line]], [[Linear Stability Analysis]]).[^strogatz] A map can overshoot, so a fixed point with $f'(x^*) = -1.5$ is unstable although the update points the right way.

### Cobweb diagrams

To draw an orbit graphically: start at $x_0$ on the horizontal axis, go vertically to the curve $y = f(x)$ to read $x_1$, go horizontally to the diagonal to move $x_1$ back to the horizontal axis, and repeat.[^strogatz] Staircases mean monotone approach ($0 < f' < 1$), spirals mean alternating approach ($-1 < f' < 0$), and an orbit that settles on a rectangle is a 2-cycle (figure, top).

![[logistic-map-cobweb.svg]]

### Bio: populations with non-overlapping generations

If each generation reproduces and then dies, $N_{t+1} = f(N_t)$. Without crowding, $f(N) = RN$ and the population grows geometrically ([[Exponential Growth]]); crowding makes the per-capita factor $f(N)/N$ fall with $N$.[^murray] Two classic forms:

- **Saturating** (compensating) competition, $N_{t+1} = \dfrac{R N_t}{1 + N_t (R - 1)/K}$: fixed points 0 and $K$, approached monotonically (Exercise 1).
- **Overcompensating** competition, such as the logistic map below or $N_{t+1} = N_t\, e^{r(1 - N_t/K)}$: when the population overshoots $K$, the next generation is pushed far below it, which produces oscillations.[^may][^murray]

### Bio: the selection recursion for allele frequencies

Selection in a large random-mating population is a deterministic map $p_{t+1} = f(p_t)$ for the frequency $p$ of an allele ([[Allele Frequency]]); its derivation is in [[Natural Selection#Deeper (L2)]] (haploid) and [[Fitness#Deeper (L2)]] (diploid, with dominance).[^hartl] The tools of this note answer the long-run questions:

- **Haploid**, $f(p) = \dfrac{p(1 + s)}{1 + sp}$: fixed points $p = 0$ and $p = 1$; $f'(0) = 1 + s$ and $f'(1) = 1/(1 + s)$, so for $s > 0$ a new favourable allele invades and goes to fixation (Exercise 2).
- **Heterozygote advantage** (overdominance), fitnesses $1 - s_1$, $1$, $1 - s_2$ for $AA$, $Aa$, $aa$: an interior fixed point $p^* = s_2/(s_1 + s_2)$ that is stable, a maintained polymorphism.[^hartl] With $s_1 = 0.1$, $s_2 = 0.3$ (invented), $p^* = 0.75$ and the code below finds $f'(p^*) = 0.919$: a slow, monotone approach.

## Advanced (L3)

### The logistic map: from equilibrium to chaos

The **logistic map** $x_{t+1} = r x_t (1 - x_t)$, with $0 \le x \le 1$ and $0 \le r \le 4$, is the simplest overcompensating population model.[^may][^strogatz] Its behaviour as $r$ grows (figure, bottom):

1. $0 \le r \le 1$: extinction, $x^* = 0$ stable.
2. $1 < r < 3$: $x^* = 1 - 1/r$, with multiplier $f'(x^*) = 2 - r$: monotone approach for $r < 2$, alternating for $2 < r < 3$.
3. $r = 3$: $f'(x^*) = -1$, a **period-doubling** (flip) bifurcation: $x^*$ loses stability to a stable 2-cycle ([[Bifurcation]]).
4. The 2-cycle is stable up to $r = 1 + \sqrt 6 \approx 3.449$ (Exercise 4), then gives way to a 4-cycle, an 8-cycle, and so on; the doublings come faster and faster and accumulate at $r_\infty \approx 3.5699$.[^strogatz]
5. Beyond $r_\infty$, most values of $r$ give **chaos**: aperiodic orbits with sensitive dependence on initial conditions, interrupted by periodic windows such as the period-3 window that opens at $r = 1 + \sqrt 8 \approx 3.828$.[^strogatz]

The ratio of successive intervals between doublings tends to $\delta \approx 4.669$, a constant shared by all smooth one-humped maps (Feigenbaum's universality).[^strogatz]

**Measuring chaos.** The **Lyapunov exponent** $\lambda = \lim_{n \to \infty} \frac{1}{n}\sum_{t=0}^{n-1} \ln\lvert f'(x_t)\rvert$ is the average exponential rate at which nearby orbits separate: negative on a stable cycle, positive in chaos.[^strogatz] The code below gives $+0.498$ at $r = 3.9$ and $-0.370$ in the period-3 window at $r = 3.83$.

**May's message.** For population biology, a simple deterministic model with strong density dependence can produce fluctuations that look random; erratic census data therefore do not by themselves demonstrate environmental noise.[^may]

### Discrete and continuous logistic models differ

The logistic ODE ([[Logistic Growth]]) can only approach $K$ monotonically: a one-dimensional flow cannot overshoot.[^strogatz] Its map counterpart can. The two are linked through the [[Euler Method]]: one Euler step of $\dot N = rN(1 - N/K)$ is $N_{k+1} = N_k + hrN_k(1 - N_k/K)$, and with $y = \frac{hr}{(1 + hr)K} N$ this is exactly the logistic map with parameter $1 + hr$. Euler steps therefore converge to $K$ only for $hr < 2$, overshoot for $1 < hr < 2$, and produce cycles or chaos beyond, artifacts of the step size (Exercise 6).

### Beyond one variable

Several interacting quantities give multidimensional maps $\mathbf x_{t+1} = F(\mathbf x_t)$, whose fixed points are stable when all eigenvalues of the Jacobian matrix have modulus below 1 ([[Jacobian Matrix]], [[Eigenvalues and Eigenvectors]]). The linear case, $\mathbf x_{t+1} = L\,\mathbf x_t$ with a Leslie matrix of age-specific survival and fecundity, is the [[Matrix Population Model]].

## Mathematical representation

- **Map**: $x_{t+1} = f(x_t)$; orbit $x_t = f^{t}(x_0)$ ($f$ composed $t$ times).
- **Fixed point**: $f(x^*) = x^*$; **linear stability**: $u_{t+1} = f'(x^*)u_t$, stable iff $|f'(x^*)| < 1$.
- **$p$-cycle**: $p$ distinct points with $f^{p}(x_i) = x_i$; by the chain rule its multiplier is $(f^{p})'(x_1) = \prod_{i=1}^{p} f'(x_i)$, and the cycle is stable iff its modulus is below 1.
- **Logistic map**: $f(x) = rx(1 - x)$, $f'(x) = r(1 - 2x)$; fixed points $0$ and $1 - 1/r$; 2-cycle $x_\pm = \dfrac{r + 1 \pm \sqrt{(r - 3)(r + 1)}}{2r}$ for $r > 3$.
- **Lyapunov exponent**: $\lambda = \lim_{n\to\infty} \frac1n \sum_{t<n} \ln|f'(x_t)|$.
- **Linear maps**: $x_{t+1} = ax_t + c$ has $x^* = c/(1 - a)$ and $x_t - x^* = a^{t}(x_0 - x^*)$ exactly.

## Computational representation

```python
import math


def iterate(f, x0, n):
    """Orbit x0, f(x0), f(f(x0)), ... of length n + 1."""
    xs = [x0]
    for _ in range(n):
        xs.append(f(xs[-1]))
    return xs


def slope(f, x, h=1e-6):
    """Numerical derivative f'(x): the multiplier of a small perturbation per step."""
    return (f(x + h) - f(x - h)) / (2 * h)


def attractor_period(f, x0=0.2, transient=2000, max_period=64, tol=1e-7):
    """Smallest p such that the orbit returns to itself after p steps (None: no short cycle found)."""
    x = iterate(f, x0, transient)[-1]
    orbit = iterate(f, x, max_period)
    for p in range(1, max_period + 1):
        if abs(orbit[p] - x) < tol:
            return p
    return None


def lyapunov(r, x0=0.2, transient=1000, n=100_000):
    """Average of ln|f'(x_t)| along the orbit of the logistic map."""
    x = x0
    for _ in range(transient):
        x = r * x * (1 - x)
    total = 0.0
    for _ in range(n):
        total += math.log(abs(r * (1 - 2 * x)))
        x = r * x * (1 - x)
    return total / n


for r in (0.8, 2.8, 3.2, 3.5, 3.55, 3.83, 3.9):
    f = lambda x, r=r: r * x * (1 - x)
    x_star = max(0.0, 1 - 1 / r)
    print(f"r = {r:<4}: x* = {x_star:.3f}, f'(x*) = {slope(f, x_star):+.2f}, "
          f"attractor period {attractor_period(f)}, Lyapunov {lyapunov(r):+.3f}")


# Selection recursion with heterozygote advantage (diploid, random mating), invented fitnesses
def overdominance(p, s1=0.1, s2=0.3):
    q = 1 - p
    w11, w12, w22 = 1 - s1, 1.0, 1 - s2
    w_bar = p * p * w11 + 2 * p * q * w12 + q * q * w22
    return p * (p * w11 + q * w12) / w_bar


p_star = 0.3 / (0.1 + 0.3)
traj = iterate(overdominance, 0.01, 60)
print("p over generations:", [round(traj[t], 3) for t in (0, 10, 20, 30, 40, 60)])
print(f"p* = {p_star:.2f}, f'(p*) = {slope(overdominance, p_star):.3f}")
```

```text
r = 0.8 : x* = 0.000, f'(x*) = +0.80, attractor period 1, Lyapunov -0.223
r = 2.8 : x* = 0.643, f'(x*) = -0.80, attractor period 1, Lyapunov -0.223
r = 3.2 : x* = 0.688, f'(x*) = -1.20, attractor period 2, Lyapunov -0.916
r = 3.5 : x* = 0.714, f'(x*) = -1.50, attractor period 4, Lyapunov -0.873
r = 3.55: x* = 0.718, f'(x*) = -1.55, attractor period 8, Lyapunov -0.100
r = 3.83: x* = 0.739, f'(x*) = -1.83, attractor period 3, Lyapunov -0.370
r = 3.9 : x* = 0.744, f'(x*) = -1.90, attractor period None, Lyapunov +0.498
p over generations: [0.01, 0.205, 0.568, 0.687, 0.725, 0.746]
p* = 0.75, f'(p*) = 0.919
```

Once $|f'(x^*)| > 1$ the fixed point still exists but the orbit no longer goes there: it settles on a 2-, 4- or 8-cycle, or on no cycle at all. The period finder is a numerical heuristic: a tolerance too loose or a transient too short misclassifies slow convergence near a bifurcation.

## Worked example

> [!example] Logistic map at $r = 2.8$ from $x_0 = 0.1$
> 1. **Fixed points**: $x = 2.8x(1 - x)$ gives $x = 0$ or $x^* = 1 - 1/2.8 = 0.643$.
> 2. **Stability**: $f'(0) = 2.8 > 1$, so extinction is unstable (a small population grows); $f'(x^*) = 2 - 2.8 = -0.8$, so $x^*$ is stable with alternating approach.
> 3. **Iterate**: 0.1, 0.252, 0.528, 0.698, 0.590, 0.677, 0.612, 0.665, 0.624, 0.657, 0.631: after the initial rise, the values alternate above and below 0.643.
> 4. **Rate**: each deviation is multiplied by about $-0.8$: from $0.657 - 0.643 = 0.014$ to $0.631 - 0.643 = -0.012$. Halving the distance takes $\ln 2 / \ln(1/0.8) \approx 3$ generations.
> 5. **Picture**: the cobweb (figure, top left) spirals into the crossing of the parabola and the diagonal.

## Common misconceptions

> [!warning] "A fixed point is stable when the update pushes toward it"
> That is the continuous-time criterion. A map can push in the right direction and still overshoot by more than the original distance: stability needs $|f'(x^*)| < 1$, not just $f'(x^*) < 1$.[^strogatz]

> [!warning] "Chaotic fluctuations require random inputs"
> The logistic map at $r = 3.9$ is fully deterministic, yet its orbit never repeats and nearby starting points diverge (positive Lyapunov exponent).[^may][^strogatz] Conversely, data that look random may come from simple deterministic dynamics.

> [!warning] "A discrete model is just a sampled continuous one"
> Sampling a continuous solution at fixed times gives a map with the same equilibria and the same monotone approach. The logistic map is not such a sampling of the logistic ODE: it oscillates and becomes chaotic, which the ODE cannot do. Choosing discrete or continuous time is a modeling decision about the biology ([[Mathematical Model]]).

## Exercises

> [!question] Exercise 1 (L2)
> For $N_{t+1} = \dfrac{RN_t}{1 + N_t(R - 1)/K}$ with $R > 1$, find the fixed points and their multipliers. Is the approach to $K$ monotone or alternating?

> [!success]- Solution
> $N = 0$, or $1 + N(R-1)/K = R$, i.e. $N = K$. $f'(N) = \dfrac{R}{(1 + N(R-1)/K)^2}$, so $f'(0) = R > 1$ (unstable) and $f'(K) = R/R^2 = 1/R \in (0, 1)$: stable and monotone, whatever $R$. This compensating model never oscillates, unlike the logistic map.

> [!question] Exercise 2 (L2)
> For the haploid selection map $f(p) = p(1 + s)/(1 + sp)$, compute $f'(p)$ and classify the fixed points for $s > 0$ and for $s < 0$.

> [!success]- Solution
> $f'(p) = \dfrac{(1 + s)}{(1 + sp)^2}$. $f'(0) = 1 + s$, $f'(1) = 1/(1 + s)$. For $s > 0$: $p = 0$ unstable, $p = 1$ stable (fixation of the favoured allele). For $-1 < s < 0$: the reverse. Both approaches are monotone because $f' > 0$ everywhere: selection alone never makes allele frequencies oscillate in this model.

> [!question] Exercise 3 (L2)
> Iterate $x_{t+1} = 0.6x_t + 4$ and $x_{t+1} = -0.6x_t + 16$ from $x_0 = 0$ for five steps. Find both fixed points and relate what you see to the multipliers.

> [!success]- Solution
> First map: 4, 6.4, 7.84, 8.70, 9.22, monotone toward $x^* = 4/0.4 = 10$. Second: 16, 6.4, 12.16, 8.70, 10.78, alternating toward $x^* = 16/1.6 = 10$. Both have $|a| = 0.6$, so the distance to 10 shrinks by 0.6 per step; the sign of $a$ decides staircase versus spiral.

> [!question] Exercise 4 (L3)
> Show that the 2-cycle of the logistic map has multiplier $-r^2 + 2r + 4$, and deduce that it is stable for $3 < r < 1 + \sqrt 6$.

> [!success]- Solution
> The 2-cycle points solve $f(f(x)) = x$ without being fixed points: dividing out $x(x - 1 + 1/r)$ leaves $r^2x^2 - r(r + 1)x + (r + 1) = 0$, so $x_+ + x_- = (r + 1)/r$ and $x_+ x_- = (r + 1)/r^2$. The multiplier is $f'(x_+)f'(x_-) = r^2(1 - 2x_+)(1 - 2x_-) = r^2[1 - 2(x_+ + x_-) + 4x_+x_-] = r^2 - 2r(r + 1) + 4(r + 1) = -r^2 + 2r + 4$. It equals $1$ at $r = 3$ (where the cycle is born) and $-1$ when $r^2 - 2r - 5 = 0$, i.e. $r = 1 + \sqrt 6 = 3.449$. Numerically: 0.16 at $r = 3.2$, $-1.25$ at $r = 3.5$ (unstable, hence the 4-cycle found above).

> [!question] Exercise 5 (L3, Python)
> With `lyapunov` from the Computational representation, compute the Lyapunov exponent at $r$ = 2.8, 3.5, 3.83, 3.9 and 4. Interpret the signs and compare the last value with $\ln 2$.

> [!success]- Solution
> ```python
> for r in (2.8, 3.5, 3.83, 3.9, 4.0):
>     print(f"lambda({r}) = {lyapunov(r):+.4f}")
> # lambda(2.8) = -0.2231
> # lambda(3.5) = -0.8725
> # lambda(3.83) = -0.3697
> # lambda(3.9) = +0.4980
> # lambda(4.0) = +0.6932
> ```
> At $r = 2.8$ the orbit sits at $x^*$, so $\lambda = \ln|2 - 2.8| = \ln 0.8 = -0.223$. Stable cycles (period 4 at 3.5, period 3 at 3.83) give negative values; $r = 3.9$ and $r = 4$ are chaotic. At $r = 4$, $\lambda = \ln 2 = 0.6931$: an initial error doubles on average at every step, so a measurement with 6 correct decimal digits predicts only about $6 \log_2 10 \approx 20$ generations.

> [!question] Exercise 6 (L3, Python)
> Integrate $\dot N = N(1 - N/100)$ from $N_0 = 10$ by Euler's method with steps $h$ = 0.1, 1.5 and 2.5 (400 steps) and print the last four values. Explain the results with the logistic map.

> [!success]- Solution
> ```python
> def euler_logistic(n0, r, K, h, steps):
>     n = [n0]
>     for _ in range(steps):
>         n.append(n[-1] + h * r * n[-1] * (1 - n[-1] / K))
>     return n
>
> for h in (0.1, 1.5, 2.5):
>     traj = euler_logistic(10, 1.0, 100, h, 400)
>     print(f"h*r = {h}: last values {[round(v, 1) for v in traj[-4:]]}")
> # h*r = 0.1: last values [100.0, 100.0, 100.0, 100.0]
> # h*r = 1.5: last values [100.0, 100.0, 100.0, 100.0]
> # h*r = 2.5: last values [122.5, 53.6, 115.8, 70.1]
> ```
> Euler's method is the logistic map with parameter $1 + hr$. For $hr = 0.1$ (map parameter 1.1) and $hr = 1.5$ (2.5) the fixed point $K$ is stable, approached monotonically and with overshoots respectively. For $hr = 2.5$ the map parameter is 3.5, beyond 3: a 4-cycle that exceeds the carrying capacity, an artifact of the step size that the ODE never shows.

## Mastery checklist

- [ ] 1 Recognized: I can write a map $x_{t+1} = f(x_t)$ and name biological situations with non-overlapping generations.
- [ ] 2 Understood: I can find fixed points graphically and algebraically, apply $|f'(x^*)| < 1$, and read a cobweb diagram.
- [ ] 3 Practiced: I can iterate maps, classify attractors and compute Lyapunov exponents in Python, and analyze selection recursions.
- [ ] 4 Applied: I used a discrete-time model (allele frequencies in [[07-evolution-simulator]], or a population time series) and checked its equilibria against simulation.
- [ ] 5 Explained: I can teach the period-doubling route to chaos, why discrete and continuous logistic models behave differently, and why Euler steps can create spurious oscillations.

## References

[^strogatz]: [[Nonlinear Dynamics and Chaos (Strogatz)]], 3rd ed. (2024), chapters on one-dimensional maps (fixed points and cobwebs, the logistic map, period doubling, periodic windows, Lyapunov exponent, universality) and on one-dimensional flows.
[^murray]: [[Mathematical Biology (Murray)]], 3rd ed. (2002), Volume I, discrete population models for a single species.
[^may]: [[May 1976 - Simple Mathematical Models with Very Complicated Dynamics]], *Nature* 261:459-467 (first-order difference equations for populations with non-overlapping generations; stable points, cycles and chaos; implications for ecology).
[^hartl]: [[Principles of Population Genetics (Hartl)]], 4th ed. (2006), selection at one locus (haploid and diploid recursions, stable polymorphism with heterozygote advantage).
