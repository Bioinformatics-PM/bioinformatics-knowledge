---
aliases:
  - Phase Line Analysis
  - One-Dimensional Flow
  - Ligne de phase
tags:
  - type/concept
  - domain/mathematics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Ordinary Differential Equation]]"
  - "[[Dynamical System]]"
  - "[[Fixed Point]]"
  - "[[Linear Approximation]]"
related:
  - "[[Direction Field]]"
  - "[[Logistic Growth]]"
  - "[[Bistability]]"
  - "[[Feedback Loop]]"
  - "[[Hill Function]]"
  - "[[Bifurcation]]"
  - "[[Linear Stability Analysis]]"
  - "[[Phase Portrait]]"
  - "[[Operon]]"
  - "[[Cell Differentiation]]"
projects: []
sources:
  - "[[Nonlinear Dynamics and Chaos (Strogatz)]]"
  - "[[MIT 8.591J - Systems Biology]]"
  - "[[Ozbudak 2004 - Multistability in the Lactose Utilization Network of Escherichia coli]]"
---

# Phase Line

> [!abstract]
> For a one-variable autonomous equation $\dot x = f(x)$, the phase line is the $x$ axis marked with the fixed points and with arrows showing which way $x$ moves; it classifies every steady state as stable or unstable and gives the long-term fate of any initial value without solving the equation.

## Definition

For $\dot x = f(x)$, the **phase line** is the line of states on which each fixed point ($f(x^*) = 0$) is marked and each interval between fixed points carries an arrow: to the right where $f > 0$, to the left where $f < 0$.[^strogatz] A fixed point is **stable** (attracting) if the arrows on both sides point toward it, **unstable** (repelling) if both point away, and **half-stable** if one points toward it and the other away.[^strogatz]

## Why it matters

- **Fate of a population or a culture.** Which steady state a growth model reaches from a given starting density is read off the phase line ([[Logistic Growth]]).
- **Switches and memory in gene circuits.** Cooperative positive autoregulation can produce two stable states separated by an unstable threshold;[^gore] the phase line shows the threshold, the two basins, and why a transient signal can be remembered ([[Bistability]], [[Feedback Loop]]). In *E. coli*, the lactose utilization network behaves as such a switch: the permease LacY imports an inducer that induces more LacY, and the network is bistable and hysteretic.[^ozbudak]
- **Checking a simulation before running it.** The phase line predicts where every trajectory must end; a simulation that disagrees has a bug or too large a step ([[Euler Method]]).
- **Relaxation times.** The slope $f'(x^*)$ at a stable state sets how fast the system returns after a small perturbation, the quantity a perturbation experiment measures.

## Core (L2)

### Reading the sign of f

The recipe:[^strogatz]

1. Plot $f(x)$ against $x$ (a [[Direction Field]] shows the same information spread over time).
2. Its zeros are the fixed points ([[Fixed Point]]).
3. Draw arrows from the sign of $f$ on each interval.
4. Classify each fixed point from the arrows on its two sides.
5. Sketch $x(t)$: from any start, $x$ moves in the direction of the arrow until it reaches the next fixed point.

![[phase-line-logistic-autoactivation.svg]]

Think of the state as a particle on the line moving with velocity $f(x)$. At each $x$ the velocity is a single number, so $x(t)$ is monotone: it approaches a fixed point or runs off to infinity, and it never overshoots or oscillates.[^strogatz]

### The linear stability test

Let $\eta = x - x^*$. A Taylor expansion ([[Linear Approximation]]) gives $\dot\eta = f'(x^*)\,\eta + O(\eta^2)$, so small deviations evolve as $\eta(t) \approx \eta_0\, e^{f'(x^*) t}$:[^strogatz]

- $f'(x^*) < 0$: stable; deviations shrink with time scale $\tau = 1/|f'(x^*)|$;
- $f'(x^*) > 0$: unstable; deviations grow with the same time scale;
- $f'(x^*) = 0$: the test is silent, and the higher-order terms decide.

### Logistic growth

For $f(N) = rN(1 - N/K)$, $f'(N) = r(1 - 2N/K)$: $f'(0) = r > 0$, so extinction $N^* = 0$ is unstable, and $f'(K) = -r < 0$, so the carrying capacity is stable.[^strogatz] Every positive population goes to $K$, and near $K$ deviations relax with time scale $1/r$. The shape of $N(t)$ also comes from the phase line: by the chain rule $\ddot N = f'(N)\,f(N)$, so $N(t)$ is convex while $f$ increases and concave after, with its inflection at the maximum of $f$, $N = K/2$. The closed form is in [[Logistic Growth]] and [[Separable Differential Equation]]; the phase line gives the S shape without it.

### A bistable autoactivating gene

A protein that activates its own gene cooperatively, with removal at rate $\gamma$: $\dot x = \dfrac{x^2}{1 + x^2} - 0.4x$ (dimensionless, invented; fixed points $0$, $0.5$, $2$ from [[Fixed Point]]). With $f'(x) = \dfrac{2x}{(1 + x^2)^2} - 0.4$:

| $x^*$ | $f'(x^*)$ | Type | $\tau = 1/\lvert f'\rvert$ |
|---:|---:|---|---:|
| 0 | −0.40 | stable ("off") | 2.5 |
| 0.5 | +0.24 | unstable (threshold) | 4.2 |
| 2 | −0.24 | stable ("on") | 4.2 |

The basins are $[0, 0.5)$ for "off" and $(0.5, \infty)$ for "on". A transient signal that pushes $x$ above 0.5 leaves the gene on after the signal is gone: the circuit remembers (Exercise 4). Positive autoregulation with cooperativity is the classic route to this behaviour in gene circuits;[^gore] the two-gene version, a toggle switch, is analysed in the plane in [[Cell Differentiation]].

### The potential picture

Every one-dimensional flow can be written as $\dot x = -\dfrac{dV}{dx}$ with the potential $V(x) = -\int f(x)\,dx$.[^strogatz] Along any trajectory $\dot V = V'(x)\,\dot x = -f(x)^2 \le 0$: the state slides downhill, stable fixed points are the minima of $V$ and unstable ones its maxima. The particle has no inertia: it does not roll past the bottom of a valley, it creeps into it, like a strongly overdamped oscillator ([[Second-Order Linear Differential Equation]]).

## Advanced (L3)

### Half-stable points and structural fragility

For $\dot x = x^2$, $x^* = 0$ has $f'(0) = 0$ and arrows pointing right on both sides: it attracts from the left and repels to the right. A tiny change destroys this picture: $\dot x = x^2 + \varepsilon$ has no fixed point for $\varepsilon > 0$ and a stable-unstable pair at $\mp\sqrt{-\varepsilon}$ for $\varepsilon < 0$.[^strogatz] Half-stable points therefore mark parameter values where the number of fixed points changes, a saddle-node [[Bifurcation]] (Stage 3), not states a robust system sits in.

### Inputs, irreversibility and hysteresis

Add an inducer that raises production by a constant $s$: $\dot x = s + \dfrac{x^2}{1 + x^2} - 0.4x$. As $s$ increases, the "off" state rises, the threshold falls, and the two merge and vanish: for $s = 0.1$ only the "on" state remains, so every cell switches on (Exercise 4). Removing the inducer does not switch it back: at $s = 0$ the "on" state still exists. With these parameters the switch is irreversible; with weaker feedback it switches off again, but at a lower input than the one that switched it on, so the state depends on history (hysteresis). Ozbudak and colleagues measured this kind of hysteretic, bistable response in single *E. coli* cells as a function of the gratuitous inducer TMG and of glucose, and showed that the same network could be made to respond in a graded way instead.[^ozbudak] Tracking the fixed points as $s$ varies is the subject of [[Bifurcation]] and [[Bistability]].

### What a phase line cannot show

- **Noise.** The phase line is deterministic: it cannot say how often random fluctuations carry a cell across the threshold. That needs a stochastic model ([[Stochastic Gene Expression]], [[Langevin Equation]]); the barrier heights of $V$ give a first intuition (Exercise 5).
- **Oscillation and overshoot.** A one-variable autonomous model cannot produce them; they need a second variable or a delay ([[Phase Portrait]], [[Limit Cycle]]).

## Mathematical representation

- **System**: $\dot x = f(x)$ with $f : I \subseteq \mathbb R \to \mathbb R$ continuously differentiable.
- **Classification by signs** of $f$ just left and right of an isolated $x^*$: $(+, -)$ stable; $(-, +)$ unstable; $(+, +)$ or $(-, -)$ half-stable.
- **Linearization**: $\eta(t) \approx \eta_0\, e^{f'(x^*)t}$, time scale $\tau = 1/\lvert f'(x^*)\rvert$.
- **Monotonicity**: every solution is monotone; a bounded solution converges to a fixed point.[^strogatz]
- **Curvature**: $\ddot x = f'(x)\,f(x)$; inflection points of $x(t)$ lie where $f'(x) = 0$.
- **Potential**: $V(x) = -\int^x f(u)\,du$, $\dot x = -V'(x)$, $\dot V = -f^2 \le 0$.

## Computational representation

Classifying fixed points numerically, drawing the phase line as text, and checking the basins by simulation.

```python
def f(x, s=0.0):
    """Autoactivating gene of Fixed Point (alpha = K = 1, gamma = 0.4), plus an optional inducer input s."""
    return s + x**2 / (1 + x**2) - 0.4 * x

def slope(g, x, h=1e-6):
    return (g(x + h) - g(x - h)) / (2 * h)

def phase_line(g, fixed, lo, hi):
    """Draw the phase line as text: arrows from the sign of g, filled dot = stable, open dot = unstable."""
    pieces = []
    for a, b in zip([lo] + fixed, fixed + [hi]):
        pieces.append(" >>> " if g((a + b) / 2) > 0 else " <<< ")
        if b != hi:
            pieces.append("●" if slope(g, b) < 0 else "○")
    return "".join(pieces)

fixed = [0.0, 0.5, 2.0]                      # from Fixed Point
for x in fixed:
    d = slope(f, x)
    kind = "stable" if d < 0 else "unstable" if d > 0 else "inconclusive"
    print(f"x* = {x}: f'(x*) = {d:+.2f}, {kind}, time scale 1/|f'| = {1 / abs(d):.2f}")
print("phase line on [-0.5, 3]:", phase_line(f, fixed, -0.5, 3.0))

def run(x, t_end, s=0.0, dt=1e-3):
    """Euler integration of dx/dt = f(x, s) from x up to time t_end."""
    for _ in range(round(t_end / dt)):
        x += f(x, s) * dt
    return x

for x0 in (0.45, 0.55, 3.0):
    print(f"x0 = {x0}: x(60) = {run(x0, 60.0):.4f}")
```

Output:

```text
x* = 0.0: f'(x*) = -0.40, stable, time scale 1/|f'| = 2.50
x* = 0.5: f'(x*) = +0.24, unstable, time scale 1/|f'| = 4.17
x* = 2.0: f'(x*) = -0.24, stable, time scale 1/|f'| = 4.17
phase line on [-0.5, 3]:  >>> ● <<< ○ >>> ● <<< 
x0 = 0.45: x(60) = 0.0000
x0 = 0.55: x(60) = 2.0000
x0 = 3.0: x(60) = 2.0000
```

Two starts 0.1 apart, on either side of the threshold, end in different states. The classification uses only the sign of a numerical derivative; when it is close to zero (a half-stable point), compare the signs of $f$ on both sides instead.

## Worked example

> [!example] A population that cannot grow when too sparse (invented model)
> $\dot N = rN\left(\dfrac{N}{A} - 1\right)\left(1 - \dfrac{N}{K}\right)$ with $r = 1$ per day, $A = 10$ and $K = 100$ cells per mL: per-capita growth is negative below the critical density $A$.
>
> 1. **Fixed points**: $N^* = 0$, $A = 10$, $K = 100$.
> 2. **Signs**: for $0 < N < 10$, $(N/A - 1) < 0$ and $(1 - N/K) > 0$, so $f < 0$; for $10 < N < 100$, $f > 0$; for $N > 100$, $f < 0$. Phase line: `● <<< ○ >>> ● <<<` on $0, 10, 100$.
> 3. **Slopes**: $f'(0) = -r = -1$ (stable); $f'(A) = r(1 - A/K) = 0.9$ (unstable); $f'(K) = -r(K/A - 1) = -9$ (stable, $\tau = 1/9$ day).
> 4. **Reading**: an inoculum below 10 cells per mL dies out, one above it grows to 100. The unstable point is an inoculum threshold, and near capacity the culture returns to $K$ nine times faster than it decays to zero near extinction.

## Common misconceptions

> [!warning] "f'(x*) = 0 means the fixed point is stable"
> The linear test is silent there. $\dot x = -x^3$ (stable), $\dot x = x^3$ (unstable) and $\dot x = x^2$ (half-stable) all have $f'(0) = 0$; look at the signs of $f$ on both sides.

> [!warning] "A stable fixed point attracts every initial state"
> Only those in its basin. In the logistic model, $N_0 = 0$ stays at 0; in the bistable gene, starting at 0.45 instead of 0.55 changes the final state.

> [!warning] "A one-variable model can fit an overshoot"
> Solutions of $\dot x = f(x)$ are monotone. If a time course overshoots its final value or rings, the system has at least two interacting variables or a delay ([[Second-Order Linear Differential Equation]], [[Dynamical System]]).

> [!warning] "The unstable fixed point is irrelevant because it is never seen"
> It is the boundary between basins: the threshold dose of an inducer, the critical inoculum, the epidemic threshold.

## Exercises

> [!question] Exercise 1 (L2)
> Draw the phase line of $\dot x = x - x^3$, classify its fixed points with $f'$, and give the basins.

> [!success]- Solution
> $f(x) = x(1 - x)(1 + x)$: fixed points $-1, 0, 1$. $f'(x) = 1 - 3x^2$: $f'(0) = 1$ (unstable), $f'(\pm 1) = -2$ (stable, $\tau = 0.5$). Phase line `>>> ● <<< ○ >>> ● <<<`; basins $(-\infty, 0)$ for $-1$ and $(0, \infty)$ for $+1$.

> [!question] Exercise 2 (L2)
> A culture follows logistic growth with $r = 0.7$ h⁻¹ (invented). Give the relaxation time near $K$, the time for a 10 % deviation from $K$ to shrink to 1 % (linear approximation), and the density at which growth is fastest.

> [!success]- Solution
> $f'(K) = -r$, so $\tau = 1/0.7 = 1.43$ h. Deviations decay as $e^{-rt}$: shrinking tenfold takes $\ln 10 / r = 3.29$ h. Growth $f(N)$ is maximal where $f'(N) = 0$, at $N = K/2$, which is also the inflection point of $N(t)$.

> [!question] Exercise 3 (L2)
> For $\dot x = (x - 1)^2$, classify $x^* = 1$ and describe the fates of $x_0 = 0.9$ and $x_0 = 1.1$.

> [!success]- Solution
> $f \ge 0$ everywhere, so arrows point right on both sides: half-stable. From 0.9, $x$ increases toward 1 and approaches it forever. From 1.1, $x$ increases away from 1; solving the separable equation, $x - 1 = 1/(10 - t)$, which blows up at $t = 10$.

> [!question] Exercise 4 (L3, Python)
> The "off" gene ($x = 0$) receives an inducer pulse: $s = 0.1$ for a time $T$, then $s = 0$. Find the shortest pulse that switches the gene on for good, by an integral and by simulation. What happens with a long pulse of $s = 0.02$?

> [!success]- Solution
> The pulse must carry $x$ past the threshold 0.5. With $s = 0.1$, $f > 0$ on $[0, 0.5]$, and the time to climb is $T_{\min} = \int_0^{0.5} dx / f(x)$.
>
> ```python
> from scipy.integrate import quad
>
> T_min, _ = quad(lambda x: 1 / f(x, s=0.1), 0.0, 0.5)     # time to climb from 0 to the threshold
> print("minimal pulse:", round(T_min, 3))
> for T in (7.03, 7.13):
>     x = run(0.0, T, s=0.1)
>     print(f"pulse of {T}: x at its end = {x:.3f}, 60 later = {run(x, 60.0):.3f}")
> x = run(0.0, 100.0, s=0.02)
> print("s = 0.02 for 100:", round(x, 4), "-> after removal:", round(run(x, 60.0), 4))
> # minimal pulse: 7.076
> # pulse of 7.03: x at its end = 0.495, 60 later = 0.000
> # pulse of 7.13: x at its end = 0.505, 60 later = 2.000
> # s = 0.02 for 100: 0.0585 -> after removal: 0.0
> ```
>
> A pulse slightly shorter than 7.08 time units leaves $x$ just below 0.5 and the gene relaxes back off; slightly longer and it switches on permanently. With $s = 0.02$ a low stable state persists at 0.0585 (the same equation as basal expression in [[Fixed Point]]), so no pulse duration is enough: the input must be strong enough to remove the "off" state, not merely long.

> [!question] Exercise 5 (L3)
> Compute the potential $V$ of the bistable gene, its values at the three fixed points, and the barrier to leave each stable state. What does this suggest about noise-induced switching?

> [!success]- Solution
> $\int \dfrac{x^2}{1 + x^2}dx = x - \arctan x$, so $V(x) = -(x - \arctan x) + 0.2x^2$. Then $V(0) = 0$, $V(0.5) = 0.0136$, $V(2) = -0.0929$. Barriers: 0.0136 to leave "off", 0.1065 to leave "on". The "on" valley is about eight times deeper: in a model with weak noise, spontaneous off-to-on switching is expected to be far more frequent than the reverse. How frequent requires a stochastic model ([[Langevin Equation]]); the deterministic phase line only ranks the barriers.

## Mastery checklist

- [ ] 1 Recognized: I can draw a phase line for $\dot x = f(x)$ and name stable, unstable and half-stable fixed points.
- [ ] 2 Understood: I can explain why one-dimensional solutions are monotone, the linear stability test and its silent case, and the potential picture.
- [ ] 3 Practiced: I can classify fixed points by hand and in Python, find basins, and compute a switching threshold for a pulse.
- [ ] 4 Applied: I can use a phase line to predict the fate of a growth or gene-circuit model before simulating it, and check the simulation against it.
- [ ] 5 Explained: I can teach bistability and memory in an autoactivating gene, irreversibility and hysteresis under an input, and what noise adds that a phase line cannot show.

## References

[^strogatz]: [[Nonlinear Dynamics and Chaos (Strogatz)]], 3rd ed. (2024), one-dimensional flows: flows on the line, fixed points and their stability, linear stability analysis, the logistic equation, potentials, the half-stable fixed point of $\dot x = x^2$ and the saddle-node bifurcation; chapter numbers not verified.
[^gore]: [[MIT 8.591J - Systems Biology]], lecture "Autoregulation, Feedback and Bistability".
[^ozbudak]: [[Ozbudak 2004 - Multistability in the Lactose Utilization Network of Escherichia coli]], *Nature* 427:737-740: LacY-mediated positive feedback, bistability and hysteresis as functions of TMG and glucose, conversion to a graded response.
