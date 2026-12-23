---
aliases:
  - Separation of Variables
  - Separable Equation
  - Separable ODE
  - Équation à variables séparables
tags:
  - type/concept
  - domain/mathematics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Ordinary Differential Equation]]"
  - "[[Antiderivative]]"
  - "[[Integration by Substitution]]"
  - "[[Logarithm]]"
  - "[[Exponential Function]]"
related:
  - "[[Linear Differential Equation]]"
  - "[[Direction Field]]"
  - "[[Rate Law]]"
  - "[[Radioactive Decay]]"
  - "[[Exponential Growth]]"
  - "[[Logistic Growth]]"
  - "[[Michaelis-Menten Kinetics]]"
  - "[[Fixed Point]]"
  - "[[Phase Line]]"
projects: []
sources:
  - "[[Calculus (OpenStax)]]"
  - "[[Nonlinear Dynamics and Chaos (Strogatz)]]"
  - "[[Schwanhäusser 2011 - Global Quantification of Mammalian Gene Expression Control]]"
---

# Separable Differential Equation

> [!abstract]
> When the rate of change is a function of time multiplied by a function of the state, the two variables can be put on opposite sides of the equation and integrated separately; this solves first-order decay, half-lives and the logistic growth curve in closed form.

## Definition

A first-order ODE is **separable** if it can be written

$$\frac{dy}{dt} = g(t)\,h(y),$$

the product of a function of $t$ alone and a function of $y$ alone. **Separation of variables** solves it: where $h(y) \neq 0$, rewrite it as $\frac{dy}{h(y)} = g(t)\,dt$ and integrate both sides, giving $H(y) = G(t) + C$ with $H' = 1/h$ and $G' = g$; then solve for $y$ if possible and fix $C$ with the initial condition.[^os43] Each zero $y^*$ of $h$ gives a constant solution $y = y^*$, which the division by $h(y)$ removes and which must be added back.

> [!tip] In plain words
> The speed of change is a product of two factors: one depends only on the moment, the other only on the current amount. A plant that grows in proportion to "sunlight today" times "size so far" is of this kind.

## Why it matters

- **Half-lives.** Every first-order decay, of an mRNA after transcription shut-off, a protein after a pulse-chase, an isotope or a drug, is $A' = -kA$, solved by separation; $t_{1/2} = \ln 2/k$ is read off the solution ([[Rate Law]], [[Radioactive Decay]]).
- **Growth curves.** The logistic equation $N' = rN(1 - N/K)$ is separable; its closed form is the S-shaped function fitted to plate-reader curves and population data ([[Logistic Growth]]).
- **Every one-dimensional autonomous model.** $y' = h(y)$ is separable with $g = 1$, so the time to go from one state to another is always an integral, $\int dy/h(y)$, even when $y(t)$ itself has no formula.
- **Fitting.** Knowing the solution is what makes a "log-linear plot" or a nonlinear least-squares fit of a time course possible ([[Model Calibration]]).

## Core (L2)

### Why the method works

Let $y(t)$ be a solution with $h(y(t)) \neq 0$ and let $H$ be an antiderivative of $1/h$. By the chain rule,

$$\frac{d}{dt}H(y(t)) = \frac{y'(t)}{h(y(t))} = g(t),$$

so $H(y(t))$ and $G(t)$ have the same derivative and differ by a constant ([[Antiderivative]]). Writing $dy/h(y) = g\,dt$ is shorthand for this argument, which is the substitution rule run backwards ([[Integration by Substitution]]).

> [!tip] In plain words
> The speed of $y$ is $g$ times $h$, so dividing by $h$ leaves $g(t)$ alone. Seen through $H$, the complicated evolution of $y$ becomes a plain accumulation of $g$ over time.

```mermaid
flowchart LR
    A["y' = g(t) h(y)"] --> B["Constant solutions:<br/>solve h(y*) = 0"]
    A --> C["Separate:<br/>dy / h(y) = g(t) dt"]
    C --> D["Integrate both sides:<br/>H(y) = G(t) + C"]
    D --> E["Solve for y<br/>(if possible)"]
    E --> F["Fix C with y(t0) = y0"]
    B --> G["General solution =<br/>family + constant solutions"]
    F --> G
```

### Bio 1: first-order decay and half-life

$A' = -kA$ has $g = -k$ and $h(A) = A$. The constant solution is $A = 0$. Otherwise, $\int dA/A = -k\int dt$ gives $\ln|A| = -kt + C$, so $A = A_0e^{-kt}$, a decaying exponential ([[Exponential Function]]).[^os43] Consequences, each a one-line computation:

- **Half-life**: $A_0e^{-kt_{1/2}} = A_0/2 \Rightarrow t_{1/2} = \ln 2/k$, the same at every stage of the decay.
- **Time to reach any fraction $f$**: $t_f = \ln(1/f)/k$. With the median mRNA half-life of 9 h measured in NIH3T3 cells,[^schwan] $k = 0.077$ h⁻¹ and 1 % of the molecules remain after $\ln 100/k = 6.64\,t_{1/2} \approx 60$ h.
- **Mean lifetime**: $1/k = t_{1/2}/\ln 2 \approx 1.44\,t_{1/2}$ ([[Exponential Distribution]]).

**When the rate varies.** If degradation speeds up over time, $A' = -k(t)A$ is still separable: $A(t) = A_0\exp\left(-\int_0^t k(s)\,ds\right)$. The survival fraction depends only on the accumulated rate $\int k$.

### Bio 2: the closed form of logistic growth

$N' = rN(1 - N/K)$, with $r$ the low-density growth rate and $K$ the carrying capacity. Constant solutions: $N = 0$ and $N = K$. For $0 < N < K$, separate and split the fraction (partial fractions):

$$\frac{1}{N(1 - N/K)} = \frac{1}{N} + \frac{1/K}{1 - N/K}, \qquad \int \frac{dN}{N(1 - N/K)} = \ln N - \ln\left(1 - \frac{N}{K}\right).$$

> [!tip] In plain words
> One awkward fraction is replaced by the sum of two easy ones, and each of them integrates to a logarithm. Check with $K = 10$ and $N = 5$: the left side is 1 / 2.5 = 0.4, the right side 0.2 + 0.2 = 0.4.

Hence $\ln\dfrac{N}{1 - N/K} = rt + C$. Exponentiating and using $N(0) = N_0$:

$$\frac{N}{1 - N/K} = \frac{N_0}{1 - N_0/K}e^{rt} \quad\Longrightarrow\quad N(t) = \frac{K}{1 + \dfrac{K - N_0}{N_0}e^{-rt}}.$$

> [!tip] In plain words
> The left quantity compares the population with the room left, and it grows as a plain exponential. Solved for $N$: as time passes, $e^{-rt}$ fades, the bottom of the fraction tends to 1, and $N$ settles at $K$.

The formula holds for every $N_0 > 0$, including $N_0 > K$ (decline toward $K$).[^os44] Two readings:

- $N \to K$ as $t \to \infty$, and $N \approx N_0e^{rt}$ while $N \ll K$: exponential growth is the early phase ([[Exponential Growth]]).
- The curve's inflection, where growth is fastest, is at $N = K/2$ ([[Direction Field#Bio: growth and decay at a glance]]), reached at $t^* = \frac{1}{r}\ln\frac{K - N_0}{N_0}$.

Fitting this curve to data, its limits, and its use for cultures and tumors belong to [[Logistic Growth]].

## Advanced (L3)

**Lost solutions and finite-time arrival.** Dividing by $h(y)$ hides the constant solutions, and how other solutions approach them depends on how fast $h$ vanishes. For $h(A) = -kA$, $\int dA/A$ diverges as $A \to 0$: first-order decay never reaches zero. For zero-order kinetics, $A' = -c$, the rate does not vanish and $A = 0$ is reached at $t = A_0/c$ ([[Rate Law]]). For $A' = -c\sqrt{A}$, the integral $\int dA/\sqrt{A}$ converges and $A = 0$ is reached at $t = 2\sqrt{A_0}/c$ (Exercise 5). The uniqueness theorem fails at exactly such points ([[Ordinary Differential Equation#Advanced (L3)]]).

**Implicit solutions.** Sometimes $H(y) = G(t) + C$ cannot be solved for $y$ with elementary functions. Substrate depletion at the Michaelis-Menten velocity ([[Michaelis-Menten Kinetics]]),

$$\frac{dS}{dt} = -\frac{V_{\max}S}{K_m + S} \quad\Longrightarrow\quad \int_{S_0}^{S}\left(\frac{K_m}{s} + 1\right)ds = -V_{\max}t \quad\Longrightarrow\quad K_m\ln\frac{S_0}{S} + (S_0 - S) = V_{\max}t,$$

gives $t$ as a function of $S$, not the reverse. Rearranged as $\frac{S}{K_m}e^{S/K_m} = \frac{S_0}{K_m}e^{(S_0 - V_{\max}t)/K_m}$, it is solved by the Lambert $W$ function ($W(x)e^{W(x)} = x$): $S(t) = K_m\,W\!\left(\frac{S_0}{K_m}e^{(S_0 - V_{\max}t)/K_m}\right)$. In practice the implicit equation is solved numerically at each $t$ (Exercise 6). This integrated form lets a full progress curve, rather than initial rates only, constrain $K_m$ and $V_{\max}$.

> [!tip] In plain words
> This gives the time needed to bring the substrate from $S_0$ down to $S$. Two parts add up: the plain difference, which dominates while substrate is abundant, and a logarithm, which dominates once it is scarce. Dividing the total by $V_{\max}$ gives the time.

**Solvable does not mean understood.** Strogatz's opening example of one-dimensional flows is separable and has an exact solution that is hard to read, whereas the graph of $h(y)$ answers the questions immediately; the [[Phase Line]] is that graphical method.[^strogatz]

## Mathematical representation

Let $g$ be continuous on an interval $I \ni t_0$, $h$ continuously differentiable on an interval $J \ni y_0$, with $h(y_0) \neq 0$. Define

$$H(y) = \int_{y_0}^{y}\frac{ds}{h(s)}, \qquad G(t) = \int_{t_0}^{t}g(u)\,du.$$

> [!tip] In plain words
> Two running totals, both zero at the starting point. $G$ adds up the time factor $g$ from $t_0$ to $t$; $H$ adds up $1/h$ from $y_0$ to $y$. The letters $s$ and $u$ are only names for the value moving along the range.

$H$ is strictly monotonic on the interval around $y_0$ where $h \neq 0$, so it is invertible there, and the solution of $y' = g(t)h(y)$, $y(t_0) = y_0$ is

$$y(t) = H^{-1}(G(t))$$

as long as $G(t)$ stays in the range of $H$. If $h(y_0) = 0$, the solution is the constant $y \equiv y_0$ (unique, since $h$ is continuously differentiable). For an autonomous equation ($g \equiv 1$), $t = H(y)$: the **travel time** between two states is $\int_{y_1}^{y_2}dy/h(y)$.

> [!tip] In plain words
> $H^{-1}$ means "undo $H$", not "1 over $H$". Compute how much $G$ has piled up by time $t$, then find the value of $y$ at which $H$ reaches that same amount.

## Computational representation

The closed forms are one-liners; the travel-time integral can be checked by numerical quadrature ([[Integral]]); and a half-life is estimated by a straight-line fit to $\ln A$ against $t$, the linearized form of the separable solution.

```python
import math
from statistics import linear_regression

def logistic(t, N0, r, K):
    """Closed form of N' = r N (1 - N/K), N(0) = N0 (derived above)."""
    return K / (1 + (K - N0) / N0 * math.exp(-r * t))

def travel_time(h, y_start, y_end, n=100_000):
    """Autonomous y' = h(y): time from y_start to y_end = integral of dy / h(y) (midpoint rule)."""
    dy = (y_end - y_start) / n
    return sum(dy / h(y_start + (i + 0.5) * dy) for i in range(n))

r, K, N0 = 0.8, 1.2, 0.02          # invented plate-reader culture (1/h, OD units)
t_star = math.log((K - N0) / N0) / r
print(f"inflection at t = {t_star:.3f} h, N = {logistic(t_star, N0, r, K):.3f}")
t_10_90 = travel_time(lambda N: r * N * (1 - N / K), 0.1 * K, 0.9 * K)
print(f"10 % -> 90 % of K: quadrature {t_10_90:.4f} h, ln(81)/r = {math.log(81) / r:.4f} h")

# Half-life from a transcription shut-off time course (invented data)
t_h = [0, 1, 2, 4, 6, 8]
frac = [1.00, 0.93, 0.85, 0.74, 0.62, 0.55]
slope, intercept = linear_regression(t_h, [math.log(f) for f in frac])
k = -slope
print(f"k = {k:.4f} 1/h, half-life = {math.log(2) / k:.2f} h, 1 % left after {math.log(100) / k:.1f} h")
```

Output:

```text
inflection at t = 5.097 h, N = 0.600
10 % -> 90 % of K: quadrature 5.4931 h, ln(81)/r = 5.4931 h
k = 0.0760 1/h, half-life = 9.12 h, 1 % left after 60.6 h
```

The quadrature agrees with the formula of Exercise 4 to four decimals. The fit uses the log of the fraction remaining, so the intercept should be near 0; a clearly non-zero intercept, or curvature in $\ln A$, signals that the decay is not a single first-order process.

## Worked example

> [!example] A growth curve from its three numbers
> A culture is inoculated at $N_0 = 0.02$ OD units and follows the logistic model with $r = 0.8$ h⁻¹ and $K = 1.2$ (invented values).
>
> 1. **Constant**: $\frac{K - N_0}{N_0} = \frac{1.18}{0.02} = 59$, so $N(t) = \dfrac{1.2}{1 + 59e^{-0.8t}}$.
> 2. **Check**: $N(0) = 1.2/60 = 0.02$; as $t \to \infty$, $N \to 1.2$.
> 3. **Values** (from `logistic`): $N(2) = 0.093$, $N(4) = 0.352$, $N(8) = 1.093$, $N(10) = 1.177$.
> 4. **Inflection**: $t^* = \ln 59/0.8 = 5.10$ h, where $N = K/2 = 0.6$ and the slope is $rK/4 = 0.24$ OD/h.
> 5. **Early phase**: at $t = 2$ h, pure exponential growth predicts $0.02e^{1.6} = 0.099$, 7 % above the logistic value: crowding already slows growth at 8 % of $K$.

## Common misconceptions

> [!warning] "Dividing by h(y) is always allowed"
> It loses the constant solutions where $h(y^*) = 0$. For the logistic equation these are $N = 0$ and $N = K$, the two equilibria, which are the most important solutions of the model.

> [!warning] "ln|A| = −kt + C gives A = −kt + C after exponentiating"
> Exponentiation gives $|A| = e^{C}e^{-kt}$: the additive constant becomes a multiplicative one, $A = A_0e^{-kt}$. Fixing the constant before or after exponentiating must give the same $A_0$.

> [!warning] "Every first-order equation is separable"
> $m' = k - \gamma m$ is (with $g = 1$), but $m' = k(t) - \gamma m$ with a time-varying $k$ is not: the right-hand side is a sum, not a product, of a function of $t$ and a function of $m$. It is linear, and solved with an integrating factor ([[Linear Differential Equation]]).

## Exercises

> [!question] Exercise 1 (L2)
> Solve $A' = -kA$, $A(0) = A_0$ by separation. Show that the half-life does not depend on $A_0$, then compute, for a protein with the median half-life of 46 h measured in NIH3T3 cells,[^schwan] the time until 10 % remains.

> [!success]- Solution
> $\int dA/A = -k\int dt \Rightarrow A = A_0e^{-kt}$ (plus the constant solution $A = 0$, included as $A_0 = 0$). $A = A_0/2 \Leftrightarrow e^{-kt} = 1/2 \Leftrightarrow t = \ln 2/k$: $A_0$ cancels. With $t_{1/2} = 46$ h, $k = 0.01507$ h⁻¹ and $t_{10\%} = \ln 10/k = 3.32 \times 46 = 152.8$ h, more than six days.

> [!question] Exercise 2 (L2)
> Solve $y' = t\,y^2$, $y(0) = 1$. On which interval does the solution exist?

> [!success]- Solution
> $\int dy/y^2 = \int t\,dt \Rightarrow -1/y = t^2/2 + C$; $y(0) = 1$ gives $C = -1$, so $y = \dfrac{2}{2 - t^2}$. It blows up at $t = \pm\sqrt 2$: the solution exists on $(-\sqrt 2, \sqrt 2)$ only ($y(1.4) = 50$, $y(1.414) \approx 3311$). The constant solution $y = 0$ (from $h(y) = y^2 = 0$) is a different initial condition.

> [!question] Exercise 3 (L2)
> A drug's elimination rate constant increases linearly as an enzyme is induced: $A' = -(k_0 + k_1t)A$. Find $A(t)$ and the fraction left at $t = 10$ h for $k_0 = 0.1$ h⁻¹, $k_1 = 0.01$ h⁻² (invented values).

> [!success]- Solution
> $\ln(A/A_0) = -\int_0^t(k_0 + k_1s)\,ds = -k_0t - k_1t^2/2$, so $A = A_0\exp(-k_0t - k_1t^2/2)$. At 10 h: $\exp(-1 - 0.5) = e^{-1.5} = 0.223$, versus $e^{-1} = 0.368$ without induction. The decay is no longer a straight line on a log plot: its slope steepens with time.

> [!question] Exercise 4 (L3)
> For the logistic model, show that the time to go from 10 % to 90 % of $K$ is $\ln 81/r$, independent of $N_0$ and $K$. Give its value for $r = 0.8$ h⁻¹.

> [!success]- Solution
> From $\ln\frac{N}{K - N} = rt + C$ (the same as above, written with $1 - N/K = (K - N)/K$): $rt_{90} - rt_{10} = \ln\frac{0.9}{0.1} - \ln\frac{0.1}{0.9} = \ln 81$. So $t_{90} - t_{10} = \ln 81/r = 4.394/r = 5.49$ h for $r = 0.8$ h⁻¹, which the quadrature in the code confirms. The width of the S-curve measures $r$ alone, which is one way to estimate $r$ without knowing $N_0$.

> [!question] Exercise 5 (L3)
> Solve $A' = -c\sqrt A$, $A(0) = A_0 > 0$. When does $A$ reach 0? Compare with first-order decay, and explain why the solution is not unique once $A = 0$ is reached.

> [!success]- Solution
> $\int A^{-1/2}dA = -c\int dt \Rightarrow 2\sqrt A = 2\sqrt{A_0} - ct \Rightarrow A = (\sqrt{A_0} - ct/2)^2$ for $t \leq 2\sqrt{A_0}/c$, and $A = 0$ afterwards. Zero is reached in finite time because $\int_0 dA/\sqrt A$ converges; first-order decay never reaches zero because $\int_0 dA/A$ diverges. At $A = 0$, $h(A) = -c\sqrt A$ has an infinite derivative, so the uniqueness theorem does not apply: backward in time, the zero solution and the arriving curve both pass through the same state.

> [!question] Exercise 6 (L3, Python)
> For substrate depletion with $S_0 = 100$ µM, $K_m = 20$ µM, $V_{\max} = 10$ µM/min (invented values), compute $S(t)$ at 0, 2, 5, 10 and 15 min by solving the implicit integrated equation with bisection, check against the Lambert $W$ formula (SciPy's `lambertw`), and compare with the zero-order guess $S_0 - V_{\max}t$.

> [!success]- Solution
> ```python
> from scipy.special import lambertw
> S0, Km, Vmax = 100.0, 20.0, 10.0    # invented: uM, uM, uM/min
>
> def implicit(S, t):
>     """Integrated Michaelis-Menten: zero exactly on the solution curve."""
>     return Km * math.log(S0 / S) + (S0 - S) - Vmax * t
>
> def S_bisect(t, lo=1e-12, hi=S0, iters=100):
>     for _ in range(iters):                    # implicit() decreases as S increases
>         mid = (lo + hi) / 2
>         lo, hi = (mid, hi) if implicit(mid, t) > 0 else (lo, mid)
>     return (lo + hi) / 2
>
> def S_lambert(t):
>     return Km * lambertw(S0 / Km * math.exp((S0 - Vmax * t) / Km)).real
>
> for t in (0, 2, 5, 10, 15):
>     print(f"t = {t:2d} min  S = {S_bisect(t):7.3f} (bisection)  {S_lambert(t):7.3f} (Lambert W)  zero-order guess {max(S0 - Vmax * t, 0):5.1f}")
> # t =  0 min  S = 100.000 (bisection)  100.000 (Lambert W)  zero-order guess 100.0
> # t =  2 min  S =  83.586 (bisection)   83.586 (Lambert W)  zero-order guess  80.0
> # t =  5 min  S =  60.162 (bisection)   60.162 (Lambert W)  zero-order guess  50.0
> # t = 10 min  S =  26.534 (bisection)   26.534 (Lambert W)  zero-order guess   0.0
> # t = 15 min  S =   6.062 (bisection)    6.062 (Lambert W)  zero-order guess   0.0
> ```
>
> Both methods agree. Since $S_0 = 5K_m$, the enzyme starts near saturation and the decay starts almost linear (zero order); as $S$ falls below $K_m$ the kinetics become first order and the substrate lingers, so the zero-order guess, which empties the tube at 10 min, fails badly in the second half.

## Mastery checklist

- [ ] 1 Recognized: I can recognize the form $y' = g(t)h(y)$ and name the method.
- [ ] 2 Understood: I can justify separation with the chain rule and explain why constant solutions are lost and must be added back.
- [ ] 3 Practiced: I can solve decay, time-varying decay and the logistic equation by hand, and compute half-lives, inflection times and travel times.
- [ ] 4 Applied: I can estimate a half-life from a real shut-off or pulse-chase time course and judge from the residuals whether one first-order process fits.
- [ ] 5 Explained: I can teach finite-time versus asymptotic arrival, implicit solutions such as the integrated Michaelis-Menten equation, and why a closed form is not always the most useful answer.

## References

[^os43]: [[Calculus (OpenStax)]], Volume 2, section 4.3 "Separable Equations" (equations in product form; separation of variables).
[^os44]: [[Calculus (OpenStax)]], Volume 2, section 4.4 "The Logistic Equation" (solution for any positive growth rate, initial population and carrying capacity).
[^strogatz]: [[Nonlinear Dynamics and Chaos (Strogatz)]], 3rd ed. (2024), one-dimensional flows: a separable equation whose exact solution is harder to interpret than its graphical analysis.
[^schwan]: [[Schwanhäusser 2011 - Global Quantification of Mammalian Gene Expression Control]], *Nature* 473:337-342: median half-lives of about 9 h for mRNAs and 46 h for proteins in mouse NIH3T3 cells.
