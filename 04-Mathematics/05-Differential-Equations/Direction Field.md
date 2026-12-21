---
aliases:
  - Slope Field
  - Direction Fields
  - Isocline
  - Integral Curve
  - Champ de directions
  - Champ des pentes
tags:
  - type/concept
  - domain/mathematics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Ordinary Differential Equation]]"
  - "[[Derivative]]"
related:
  - "[[Euler Method]]"
  - "[[Phase Line]]"
  - "[[Fixed Point]]"
  - "[[Nullcline]]"
  - "[[Phase Portrait]]"
  - "[[Separable Differential Equation]]"
  - "[[Linear Differential Equation]]"
  - "[[Logistic Growth]]"
  - "[[Exponential Growth]]"
  - "[[Dynamical System]]"
projects: []
sources:
  - "[[MIT 18.03SC - Differential Equations]]"
  - "[[Calculus (OpenStax)]]"
  - "[[Nonlinear Dynamics and Chaos (Strogatz)]]"
  - "[[Schwanhäusser 2011 - Global Quantification of Mammalian Gene Expression Control]]"
---

# Direction Field

> [!abstract]
> A direction field draws, at every point of the $(t, y)$ plane, the slope that the differential equation $y' = f(t, y)$ prescribes there, so that the shape of every solution can be read before, or instead of, solving the equation.

## Definition

For a first-order equation $y' = f(t, y)$, the **direction field** (or slope field) assigns to each point $(t, y)$ a short segment of slope $f(t, y)$. An **integral curve** is the graph of a solution: at each of its points it is tangent to the segment drawn there. An **isocline** of slope $c$ is the set of points where $f(t, y) = c$; all segments on it are parallel. The isocline $f = 0$ is called the **nullcline**.[^1803][^os4]

## Why it matters

- **Reading a model at a glance.** Where solutions rise or fall, where they level off, and whether they converge to one curve can be read from the field of a growth or decay model, without a formula ([[Exponential Growth]], [[Logistic Growth]]).
- **Equations without a closed form.** For a time-varying input (rhythmic transcription, a drug dosing schedule) or a nonlinear rate law, the field shows the qualitative answer when the formula is messy or does not exist.
- **Checking numerical output.** A simulated trajectory that cuts across the field, or crosses another solution, is a bug or a step size that is too large; [[Euler Method]] is literally "follow the field in short steps".[^os4]
- **The bridge to state space.** For autonomous equations the field collapses to a [[Phase Line]]; for two variables it becomes the vector field of a [[Phase Portrait]], the main tool for gene circuits and epidemics.

## Core (L2)

### Drawing a field with isoclines

Computing slopes point by point is slow. The isocline method is faster: choose a few slopes $c$, draw the curve $f(t, y) = c$ for each (dashed), and put segments of slope $c$ along it. The nullcline comes first: it separates the region where solutions increase from the region where they decrease. Integral curves are then sketched (solid) so that they follow the segments.[^1803]

**Bio: production and decay of an mRNA.** For $m' = k - \gamma m$ the isocline of slope $c$ is $m = (k - c)/\gamma$: a horizontal line. With $k = 20$ molecules/h and $\gamma = 0.1$ h⁻¹ (invented values), the isoclines of slopes $+10$, $0$ and $-10$ are $m = 100$, $200$ and $300$.

![[direction-field-production-degradation.svg]]

Three readings, without solving:

1. Below $m = 200$ the slopes are positive, above they are negative: every solution moves toward 200.
2. The nullcline $m = 200$ has slope-0 segments along a horizontal line, so it is itself a solution: the steady state $k/\gamma$ ([[Fixed Point]]).
3. Slopes shrink as $m$ approaches 200, so solutions approach it gradually rather than arriving at a finite time. The closed form, $m^* + (m_0 - m^*)e^{-\gamma t}$, confirms it ([[Linear Differential Equation]]).

### Rules for reading any field

| What you see | What it means |
|---|---|
| sign of $f$ on each side of the nullcline | where solutions increase or decrease |
| a nullcline that is a horizontal line $y = y^*$ for all $t$ | a constant solution (equilibrium) |
| segments steepening as $y$ grows | accelerating growth (exponential-like) |
| segments flattening near a curve | solutions approach it, never cross it |
| field identical along every horizontal line | autonomous equation: the time origin does not matter |

**Integral curves do not cross.** If $f$ is smooth, two different solutions never meet: this is the intersection principle, a consequence of uniqueness ([[Ordinary Differential Equation#Advanced (L3)]]).[^1803] A solution starting between two others stays between them, which is how a field proves bounds without a formula.

### Bio: growth and decay at a glance

| Model | Isoclines | Reading |
|---|---|---|
| $N' = rN$, $r > 0$ ([[Exponential Growth]]) | horizontal lines $N = c/r$ | slopes grow with $N$: ever-steeper growth; $N = 0$ is a solution |
| $A' = -kA$ (first-order decay, [[Rate Law]]) | horizontal lines $A = -c/k$ | slopes flatten toward 0: decay slows, never reaches 0 in finite time |
| $N' = rN(1 - N/K)$ ([[Logistic Growth]]) | two horizontal lines per slope $c < rK/4$ | flat at $N = 0$ and $N = K$, steepest at $N = K/2$: the inflection of an S-shaped growth curve |

The logistic slope $rN(1 - N/K)$ is a downward parabola in $N$, maximal at $N = K/2$ with value $rK/4$: whatever the starting point below $K/2$, the growth curve is steepest when the culture is half full. The worked example turns this into numbers.

## Advanced (L3)

**Separatrices.** A solution that divides integral curves with different long-term fates is a separatrix.[^1803] For a bistable rate law such as $y' = y(1 - y)(y - a)$ with $0 < a < 1$, the horizontal line $y = a$ is one: solutions above it go to 1, solutions below it go to 0. In a gene that activates its own transcription, such a threshold separates "off" cells from "on" cells ([[Phase Line]], [[Bistability]]).

**Non-autonomous fields.** With a time-varying input, isoclines are no longer horizontal. For rhythmic transcription $m' = k(t) - \gamma m$, the nullcline is the moving curve $m = k(t)/\gamma$. A solution's maxima and minima lie exactly on it ($m' = 0$ there), and the solution crosses it after $k(t)$ has peaked: the mRNA rhythm lags the transcription rhythm, by more for stable mRNAs (Exercise 5).

**From one to two dimensions.** For an autonomous equation $y' = f(y)$, every column of the field is the same, so all information sits on one vertical line: the [[Phase Line]] of Strogatz's "flows on the line".[^strogatz] For two coupled variables $(x, y)$, the analogue of the field is a vector $(\dot x, \dot y)$ at each point of the plane, and the nullclines $\dot x = 0$ and $\dot y = 0$ play the role of the nullcline here ([[Nullcline]], [[Phase Portrait]]).

## Mathematical representation

For $y' = f(t, y)$ on a domain $D \subseteq \mathbb{R}^2$:

- **Field**: the map $(t, y) \mapsto (1, f(t, y))$, often normalized to the unit vector $\frac{(1, f)}{\sqrt{1 + f^2}}$ for drawing.
- **Integral curve**: a differentiable $y(t)$ with $(1, y'(t))$ parallel to $(1, f(t, y(t)))$ for every $t$, i.e. $y'(t) = f(t, y(t))$.
- **Isocline of slope $c$**: $I_c = \{(t, y) \in D : f(t, y) = c\}$. For an autonomous $f(y)$, $I_c$ is a union of horizontal lines $y = y_c$ with $f(y_c) = c$. For a linear $f = a(t) - b(t)\,y$, $I_c$ is the graph $y = (a(t) - c)/b(t)$.
- **Equilibrium**: a horizontal line $y = y^*$ contained in $I_0$, i.e. $f(t, y^*) = 0$ for all $t$.
- **Ordering**: under the uniqueness hypothesis, $y_1(t_0) < y_2(t_0)$ implies $y_1(t) < y_2(t)$ for all $t$ where both exist.

## Computational representation

A field is a grid of slopes. Plotting libraries draw it as arrows (`matplotlib.pyplot.quiver` with $(1, f)$ at each grid point); the minimal version below prints one character per grid point, choosing it from the slope's angle in grid units.

```python
import math

def ascii_field(f, t_range, y_range, cols=11, rows=11):
    """Print a direction field of y' = f(t, y): one character per grid point."""
    (t0, t1), (y0, y1) = t_range, y_range
    dt, dy = (t1 - t0) / (cols - 1), (y1 - y0) / (rows - 1)
    for i in range(rows - 1, -1, -1):                       # top row = largest y
        y = y0 + i * dy
        line = ""
        for j in range(cols):
            angle = math.degrees(math.atan(f(t0 + j * dt, y) * dt / dy))   # slope in grid units
            line += " " + ("-" if abs(angle) < 22.5 else "|" if abs(angle) > 67.5
                           else "/" if angle > 0 else "\\")
        print(f"{y:7.1f} |{line}")
    print(" " * 8 + "+" + "-" * (2 * cols) + f"  t from {t0} to {t1}")

k, gamma = 20.0, 0.1                       # dm/dt = k - gamma m, invented parameters
ascii_field(lambda t, m: k - gamma * m, (0, 40), (0, 400))
```

Output:

```text
  400.0 | \ \ \ \ \ \ \ \ \ \ \
  360.0 | \ \ \ \ \ \ \ \ \ \ \
  320.0 | \ \ \ \ \ \ \ \ \ \ \
  280.0 | \ \ \ \ \ \ \ \ \ \ \
  240.0 | - - - - - - - - - - -
  200.0 | - - - - - - - - - - -
  160.0 | - - - - - - - - - - -
  120.0 | / / / / / / / / / / /
   80.0 | / / / / / / / / / / /
   40.0 | / / / / / / / / / / /
    0.0 | / / / / / / / / / / /
        +----------------------  t from 0 to 40
```

Every row is uniform (the equation is autonomous) and the sign flips across $m = 200$. The three "flat" rows show the price of a coarse grid: slopes of $\pm 4$ molecules/h near the nullcline round to horizontal.

## Worked example

> [!example] Reading a plate-reader growth model from its isoclines
> A culture follows $N' = rN(1 - N/K)$ with $r = 0.8$ h⁻¹ and $K = 1.2$ OD units (invented values).
>
> 1. **Nullcline**: $rN(1 - N/K) = 0$ at $N = 0$ and $N = K = 1.2$: both are constant solutions.
> 2. **Steepest slope**: the parabola peaks at $N = K/2 = 0.6$ with slope $rK/4 = 0.24$ OD/h. No isocline exists for $c > 0.24$.
> 3. **Isocline of slope 0.2**: solve $0.8N(1 - N/1.2) = 0.2$, i.e. $N^2 - 1.2N + 0.3 = 0$: $N = 0.355$ and $N = 0.845$. Between these two lines the culture grows faster than 0.2 OD/h.
> 4. **Above $K$**: slopes are negative, so a culture diluted into spent medium at $N_0 > K$ would decline toward $K$.
>
> ```python
> def isocline_logistic(c, r, K):
>     """Populations N where r N (1 - N/K) = c (0, 1 or 2 values)."""
>     disc = 1 - 4 * c / (r * K)
>     if disc < 0:
>         return []
>     return sorted({K / 2 * (1 - math.sqrt(disc)), K / 2 * (1 + math.sqrt(disc))})
>
> r, K = 0.8, 1.2
> print("max slope", r * K / 4, "at N =", K / 2)
> for c in (0.0, 0.1, 0.2, 0.24, 0.3):
>     print(f"slope {c:4.2f}: N = {[round(n, 3) for n in isocline_logistic(c, r, K)]}")
> ```
>
> ```text
> max slope 0.24 at N = 0.6
> slope 0.00: N = [0.0, 1.2]
> slope 0.10: N = [0.142, 1.058]
> slope 0.20: N = [0.355, 0.845]
> slope 0.24: N = [0.6]
> slope 0.30: N = []
> ```
>
> On real plate-reader curves, the maximal slope and the OD at which it occurs are what growth-curve fitting reports ([[Logistic Growth]], [[Bacterial Growth]]).

## Common misconceptions

> [!warning] "The segments are the solutions"
> Segments are local slopes. A solution is a curve tangent to them everywhere; many solutions pass through the same field, one through each starting point.

> [!warning] "A nullcline is always a solution"
> Only when it is a horizontal line along which $f$ vanishes for all $t$. For $y' = t - y$, the nullcline $y = t$ has slope 1, so solutions cross it (at their minima) instead of following it; it is the isocline of slope 1, $y = t - 1$, that is a solution.

> [!warning] "Solutions reach the equilibrium"
> In a smooth model, a solution approaching $m^* = k/\gamma$ cannot touch it in finite time: two integral curves cannot meet. "Steady state reached" in biology means "within measurement error of it".

## Exercises

> [!question] Exercise 1 (L2)
> Describe the isoclines of $N' = rN$ ($r > 0$) and sketch the field for $N \in [-2, 4]$. What happens to solutions with $N_0 > 0$, $N_0 = 0$, $N_0 < 0$? Which of these is meaningful for a cell population?

> [!success]- Solution
> The isocline of slope $c$ is the horizontal line $N = c/r$. Slopes are positive above 0, zero on $N = 0$, negative below, and their magnitude grows with $|N|$. Solutions with $N_0 > 0$ increase ever faster; $N = 0$ is a solution; solutions with $N_0 < 0$ decrease ever faster. Only $N_0 \geq 0$ is meaningful; the field of the model extends to negative values that the biology never visits.

> [!question] Exercise 2 (L2)
> For $y' = t - y$, find the isoclines, identify the one that is itself a solution, and describe the long-term behavior of all solutions.

> [!success]- Solution
> Isoclines $t - y = c$ are the lines $y = t - c$, all of slope 1. On the isocline $c = 1$, $y = t - 1$, the segments have slope 1, the same as the line: it is a solution (check: $y' = 1$ and $t - (t - 1) = 1$). By the intersection principle, other solutions cannot cross it, and the field pulls them toward it from both sides: every solution approaches $y = t - 1$ as $t \to \infty$ (the closed form $y = t - 1 + Ce^{-t}$ confirms it).

> [!question] Exercise 3 (L2)
> From the field of $m' = k - \gamma m$ alone, explain why a cell with $m_0 < k/\gamma$ never overshoots the steady state, and why a cell with $m_0 = 2k/\gamma$ is above all cells that started lower.

> [!success]- Solution
> The line $m = k/\gamma$ is a solution, and integral curves cannot cross: a solution starting below stays below, and increases because slopes are positive there. Likewise, solutions keep their order at all times: the cell starting at $2k/\gamma$ stays above every solution that started lower, even though all converge to $k/\gamma$.

> [!question] Exercise 4 (L3)
> For $y' = y(1 - y)(y - 0.2)$, find the nullcline, the sign of $y'$ in each region, and the separatrix. Interpret for an autoactivating gene whose normalized expression is $y$.

> [!success]- Solution
> The nullcline is $y \in \{0, 0.2, 1\}$: three horizontal constant solutions. $y' < 0$ for $0 < y < 0.2$, $y' > 0$ for $0.2 < y < 1$, $y' < 0$ for $y > 1$. Solutions starting below 0.2 decay to 0 ("off"), those above 0.2 rise to 1 ("on"): $y = 0.2$ is the separatrix. A transient signal that pushes expression above the threshold switches the cell on permanently, a memory ([[Bistability]]).

> [!question] Exercise 5 (L3, Python)
> Rhythmic transcription: $m' = k(t) - \gamma m$ with $k(t) = 20(1 + 0.5\sin(2\pi t/24))$ molecules/h and the median mRNA half-life of 9 h.[^schwan] Simulate 10 days with small steps, find the time of day of the last maximum of $m$, check that it lies on the nullcline $m = k(t)/\gamma$, and compare the lag with $\arctan(\omega/\gamma)/\omega$, $\omega = 2\pi/24$ h⁻¹ (derived in [[Linear Differential Equation]]).

> [!success]- Solution
> ```python
> k0, gamma = 20.0, math.log(2) / 9.0
> omega = 2 * math.pi / 24
> def k_of_t(t): return k0 * (1 + 0.5 * math.sin(omega * t))
> h, t, m = 0.001, 0.0, k0 / gamma
> traj = []
> while t < 240:                              # 10 days of small Euler steps
>     m_new = m + h * (k_of_t(t) - gamma * m)
>     t += h
>     traj.append((t, m_new)); m = m_new
> last_day = [(t, m) for t, m in traj if 216 <= t < 240]
> t_max, m_max = max(last_day, key=lambda p: p[1])
> print(f"peak of k at t = 6 h; peak of m at t = {t_max % 24:.2f} h; m_max = {m_max:.1f}")
> print(f"zero isocline there: k(t)/gamma = {k_of_t(t_max) / gamma:.1f}")
> print(f"predicted lag atan(omega/gamma)/omega = {math.atan(omega / gamma) / omega:.2f} h")
> # peak of k at t = 6 h; peak of m at t = 10.91 h; m_max = 296.3
> # zero isocline there: k(t)/gamma = 296.3
> # predicted lag atan(omega/gamma)/omega = 4.91 h
> ```
>
> The maximum lies on the moving nullcline, and the mRNA peaks 4.9 h after its transcription rate. A measured mRNA rhythm is therefore a delayed, damped image of the transcriptional rhythm, which matters when circadian phases are inferred from RNA-seq time series.

## Mastery checklist

- [ ] 1 Recognized: I can define a direction field, an integral curve, an isocline and the nullcline.
- [ ] 2 Understood: I can explain why integral curves do not cross and what a horizontal nullcline means.
- [ ] 3 Practiced: I can sketch the field of a growth, decay or logistic model with isoclines, and draw one in Python.
- [ ] 4 Applied: I can read a published kinetic model's field to predict, before simulating, where its solutions go, and use it to check a simulation.
- [ ] 5 Explained: I can teach separatrices, moving nullclines of forced equations, and the passage from direction fields to phase lines and phase portraits.

## References

[^1803]: [[MIT 18.03SC - Differential Equations]], Unit I, session "Geometric Methods" (lecture notes "Direction Fields, Isoclines, Integral Curves": isoclines drawn dashed and integral curves solid, the nullcline, separatrices, the intersection principle).
[^os4]: [[Calculus (OpenStax)]], Volume 2, section 4.2 "Direction Fields and Numerical Methods" (drawing a direction field; Euler's method as a numerical approximation).
[^strogatz]: [[Nonlinear Dynamics and Chaos (Strogatz)]], 3rd ed. (2024), one-dimensional flows: an autonomous first-order equation viewed as a vector field on the line.
[^schwan]: [[Schwanhäusser 2011 - Global Quantification of Mammalian Gene Expression Control]], *Nature* 473:337-342: median mRNA half-life of about 9 h in mouse NIH3T3 cells.
