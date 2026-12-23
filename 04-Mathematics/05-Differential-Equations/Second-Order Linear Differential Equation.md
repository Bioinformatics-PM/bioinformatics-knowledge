---
aliases:
  - Second-Order Linear ODE
  - Constant-Coefficient Linear Equation
  - Damped Oscillation
  - Équation différentielle linéaire du second ordre
tags:
  - type/concept
  - domain/mathematics
  - domain/physics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Ordinary Differential Equation]]"
  - "[[Linear Differential Equation]]"
  - "[[Complex Number]]"
  - "[[Exponential Function]]"
  - "[[Harmonic Oscillator]]"
related:
  - "[[System of Differential Equations]]"
  - "[[Phase Portrait]]"
  - "[[Eigenvalues and Eigenvectors]]"
  - "[[Homeostasis]]"
  - "[[Feedback Loop]]"
  - "[[Molecular Dynamics Simulation]]"
  - "[[Langevin Equation]]"
  - "[[Dynamical System]]"
  - "[[Limit Cycle]]"
projects: []
sources:
  - "[[MIT 18.03SC - Differential Equations]]"
  - "[[Verlet 1967 - Computer Experiments on Classical Fluids]]"
  - "[[MIT 8.591J - Systems Biology]]"
  - "[[Schwanhäusser 2011 - Global Quantification of Mammalian Gene Expression Control]]"
---

# Second-Order Linear Differential Equation

> [!abstract]
> The equation $y'' + p\,y' + q\,y = 0$ is solved by trying $y = e^{rt}$: the two roots of $r^2 + pr + q = 0$ decide whether a perturbed system creeps back, returns as fast as possible without overshoot, or rings with a decaying oscillation.

## Definition

A **second-order linear ODE** has the form $y'' + p(t)\,y' + q(t)\,y = g(t)$; it is **homogeneous** when $g \equiv 0$ and has **constant coefficients** when $p$ and $q$ are constants. For constant coefficients, substituting $y = e^{rt}$ into the homogeneous equation gives the **characteristic equation** $r^2 + pr + q = 0$, whose roots give the solutions (the modes); two initial conditions, $y(0)$ and $y'(0)$, select one solution.[^u2]

## Why it matters

- **Return after a perturbation.** Many biological variables are restored through two coupled steps: an error and its accumulated integral, an mRNA and the protein it encodes. Linearized around steady state, such a loop is a second-order equation, and the sign of the discriminant says whether the return overshoots and rings (Worked example, Exercise 6). Repeated overshoot in a perturbation time course points to such a loop; a one-variable model cannot produce it ([[Phase Line]]).
- **Molecular vibrations and integration steps.** Bonds vibrate like springs ([[Harmonic Oscillator]]), and molecular dynamics integrates Newton's equations step by step.[^verlet] The same characteristic-equation method, applied to the integrator's recurrence, gives the largest time step that does not blow up (Advanced).
- **The gateway to linear systems.** A second-order equation and a 2×2 linear system are the same object: $r^2 + pr + q$ is the characteristic polynomial of the system's matrix ([[System of Differential Equations]], [[Phase Portrait]], [[Eigenvalues and Eigenvectors]]).[^u4]
- **Parameters from data.** The period and decay rate of an observed damped oscillation give $p$ and $q$ directly (Exercise 5).

## Core (L2)

### Linearity: a two-dimensional space of solutions

The operator $L[y] = y'' + py' + qy$ is linear: $L[c_1y_1 + c_2y_2] = c_1L[y_1] + c_2L[y_2]$. Sums and multiples of solutions of $L[y] = 0$ are solutions (superposition), and two independent solutions $y_1, y_2$ give all of them as $y = c_1y_1 + c_2y_2$, with $c_1, c_2$ fixed by $y(0)$ and $y'(0)$.[^u2] The constants can be matched for every pair of initial values exactly when $\begin{pmatrix} y_1(0) & y_2(0) \\ y_1'(0) & y_2'(0) \end{pmatrix}$ is invertible; its determinant is the **Wronskian** $W = y_1y_2' - y_1'y_2$ at $t = 0$.

### The characteristic equation and its three cases

$L[e^{rt}] = (r^2 + pr + q)\,e^{rt}$, which vanishes exactly when $r^2 + pr + q = 0$:

$$r_{1,2} = -\frac{p}{2} \pm \sqrt{\frac{p^2}{4} - q}, \qquad \Delta = p^2 - 4q.$$

> [!tip] In plain words
> These are the two solutions of a quadratic equation: a middle value $-p/2$, and the same distance on each side of it. A positive $\Delta$ gives two real numbers, zero gives a single one, and a negative $\Delta$ gives complex numbers, which means oscillation.

| Discriminant | Roots | General solution | Behaviour when $p > 0$, $q > 0$ |
|---|---|---|---|
| $\Delta > 0$ | real, $r_1 \neq r_2$ | $c_1e^{r_1t} + c_2e^{r_2t}$ | overdamped: decays without oscillating |
| $\Delta = 0$ | double, $r = -p/2$ | $(c_1 + c_2t)\,e^{rt}$ | critically damped: fastest return without oscillation |
| $\Delta < 0$ | $\sigma \pm i\omega$, $\sigma = -p/2$, $\omega = \sqrt{q - p^2/4}$ | $e^{\sigma t}(c_1\cos\omega t + c_2\sin\omega t)$ | underdamped: decaying oscillation of period $2\pi/\omega$ |

[^u2]

**Why $t\,e^{rt}$ for a double root.** $L[t\,e^{rt}] = \big[(r^2 + pr + q)\,t + (2r + p)\big]e^{rt}$, and both brackets vanish when $r = -p/2$ is a double root.

**Why sines and cosines for complex roots.** By Euler's formula, $e^{(\sigma + i\omega)t} = e^{\sigma t}(\cos\omega t + i\sin\omega t)$ ([[Complex Number]]); since $p$ and $q$ are real, the real and imaginary parts of a complex solution are both real solutions.

The [[Harmonic Oscillator]] note gives the physical version ($p = 2\gamma$, $q = \omega_0^2$, the quality factor, the strongly damped limit). Here the coefficients can take any sign, which matters for feedback loops, where "damping" and "stiffness" are combinations of rates.

### The regime map

The roots satisfy $r_1 + r_2 = -p$ and $r_1r_2 = q$. Both have negative real parts, so every solution decays, exactly when $p > 0$ and $q > 0$. If $q < 0$ the roots are real with opposite signs: one mode grows whatever $p$ is (a saddle). If $p < 0 < q$, solutions grow, oscillating or not.

![[second-order-regime-diagram.svg]]

### Matching initial conditions, and what an overshoot means

With distinct roots, $c_1 + c_2 = y_0$ and $r_1c_1 + r_2c_2 = v_0$ give $c_2 = (v_0 - r_1y_0)/(r_2 - r_1)$ and $c_1 = y_0 - c_2$. In the overdamped case $y = 0$ requires $e^{(r_1 - r_2)t} = -c_2/c_1$, which has at most one solution: a non-oscillating solution crosses equilibrium **at most once**. Repeated crossings require complex roots.

### Constant input

For $y'' + py' + qy = g$ with constant $g$ and $q \neq 0$, the constant $y_p = g/q$ is a solution, and every solution is $y_p$ plus a homogeneous solution:[^u2] the system settles at $g/q$ (a [[Fixed Point]]) in the manner set by the roots.

### Bio: integral feedback

[[Homeostasis]] models integral control of an error $e$ with a constant load $d$: $\dot e = d - ke - k_iI$ and $\dot I = e$. Differentiating the first equation ($d$ constant) and substituting the second:

$$\ddot e + k\,\dot e + k_i\,e = 0, \qquad p = k, \quad q = k_i.$$

> [!tip] In plain words
> Two equations become one, about the error alone. It is the equation of a weight on a spring moving through a liquid: $k$ is how thick the liquid is, $k_i$ how stiff the spring is. One dot is a speed, two dots an acceleration.

Proportional gain acts as damping, integral gain as stiffness: the return is smooth if $k^2 > 4k_i$ and rings if $k^2 < 4k_i$. The example in [[Homeostasis]] ($k = 2$, $k_i = 1$) sits exactly at critical damping.

## Advanced (L3)

### The same thing as a 2×2 system

With $x_1 = y$ and $x_2 = y'$, the equation becomes $\dot{\mathbf x} = A\mathbf x$ with

$$A = \begin{pmatrix} 0 & 1 \\ -q & -p \end{pmatrix}, \qquad \operatorname{tr}A = -p, \quad \det A = q, \quad \det(A - \lambda I) = \lambda^2 + p\lambda + q.$$

> [!tip] In plain words
> One equation with a second derivative becomes two with first derivatives, by following position and speed as a pair. The first row says that the position changes at the current speed, the second how the speed changes. The eigenvalues solve the same quadratic as before.

The characteristic equation is the eigenvalue equation, and the regime map is the trace-determinant plane of [[Phase Portrait]]: underdamped is a stable spiral, overdamped a stable node, $q < 0$ a saddle.[^u4] Conversely, by the Cayley-Hamilton theorem each component of any 2×2 system $\dot{\mathbf x} = A\mathbf x$ satisfies $y'' - (\operatorname{tr}A)\,y' + (\det A)\,y = 0$.

### Negative feedback through mRNA and protein

A protein that represses its own gene, with mRNA as the intermediate:[^gore] $\dot m = F(p) - m$ and $\dot p = \beta(m - p)$, in units where time is measured in mRNA lifetimes, $\beta$ is the ratio of protein to mRNA decay rates and $F$ is a decreasing repression function. Linearizing around the steady state, with loop gain $g = -F'(p^*) > 0$, gives (Exercise 6)

$$\delta\ddot p + (1 + \beta)\,\delta\dot p + \beta(1 + g)\,\delta p = 0.$$

> [!tip] In plain words
> A small deviation $\delta p$ from the steady state behaves like a weight on a spring with friction. The middle term is the friction, and the last one the pull back to zero, stronger when the repression $g$ is stronger.

Both coefficients are positive for every $g$ and $\beta$: this loop always returns to steady state, possibly with damped oscillations but never with sustained ones; self-sustained oscillations need a nonlinear mechanism ([[Limit Cycle]]). It rings when $g > (1 + \beta)^2/(4\beta) - 1$. For equal lifetimes ($\beta = 1$) any feedback makes it ring; for $\beta = 10$ or $0.1$ it takes $g > 2.025$. With the median half-lives measured in mouse fibroblasts, about 9 h for mRNA and 46 h for protein,[^schwan] $\beta \approx 0.2$ and ringing needs $g > 0.83$.

### Discrete second-order equations: the Verlet time step

Verlet's scheme integrates $\ddot x = a(x)$ with $x_{n+1} = 2x_n - x_{n-1} + h^2a(x_n)$.[^verlet] For a bond vibrating at angular frequency $\omega$, $a = -\omega^2x$, and the scheme is a linear recurrence. Trying $x_n = \rho^n$:

$$\rho^2 - (2 - \omega^2h^2)\,\rho + 1 = 0.$$

> [!tip] In plain words
> Guess that each step multiplies the position by a fixed number $\rho$: a quadratic equation for $\rho$ remains. If its two solutions are different and both of size 1, the computed vibration stays bounded. If one has a size above 1, it blows up.

The product of the roots is 1. If $\omega h < 2$, then $\lvert 2 - \omega^2h^2\rvert < 2$, the roots are complex conjugates on the unit circle and $x_n = \cos(n\theta)$ with $\cos\theta = 1 - \omega^2h^2/2$: a bounded oscillation. If $\omega h > 2$, the roots are real, one with $\lvert\rho\rvert > 1$, and the numerical solution explodes. The step must satisfy $h < 2/\omega = T/\pi$. For the C=O stretch, $T = 19.4$ fs ([[Harmonic Oscillator]]), so $h < 6.2$ fs for stability alone; accuracy demands much less, since at $\omega h = 1.9$ the scheme advances $\theta = 2.51$ rad per step instead of the true 1.9 ([[Molecular Dynamics Simulation]]). The fastest vibration of the system sets the step.

### Noise and strong friction

A random force added to the damped equation gives the [[Langevin Equation]]. When $p^2 \gg 4q$, the slow root is $r_+ \approx -q/p$ and dominates after a short transient: the second-order equation behaves like the first-order $\dot y = -(q/p)\,y$, the overdamped limit in which inertia is dropped.

### Sinusoidal forcing and resonance

For $y'' + py' + qy = F\cos\Omega t$, try $y = \operatorname{Re}(Ye^{i\Omega t})$: $Y(q - \Omega^2 + ip\Omega) = F$, so the steady periodic response has amplitude

$$A(\Omega) = \frac{F}{\sqrt{(q - \Omega^2)^2 + p^2\Omega^2}},$$

which, for small $p$, peaks near $\Omega = \sqrt q$ (resonance).[^u2] A weakly damped loop driven by a periodic input responds most to inputs near its own frequency.

> [!tip] In plain words
> The size of the response is the push $F$ divided by the resistance of the system at that rhythm. It is like pushing a swing: with little friction $p$, pushes that come near the natural rhythm meet little resistance and give very large swings.

## Mathematical representation

- **Equation**: $y'' + py' + qy = g(t)$; homogeneous solutions form a 2-dimensional vector space; general solution $y = y_p + c_1y_1 + c_2y_2$.
- **Roots**: $r_{1,2} = -p/2 \pm \sqrt{p^2/4 - q}$, with $r_1 + r_2 = -p$ and $r_1r_2 = q$.
- **Cases**: $c_1e^{r_1t} + c_2e^{r_2t}$; $(c_1 + c_2t)\,e^{-pt/2}$; $e^{\sigma t}(c_1\cos\omega t + c_2\sin\omega t)$ with $\sigma = -p/2$, $\omega = \sqrt{q - p^2/4}$.
- **Decay of successive maxima** of an underdamped solution: ratio $e^{\sigma T}$ per period $T = 2\pi/\omega$; between a maximum and the next minimum, $-e^{\sigma T/2}$.
- **From data**: $p = -2\sigma$, $q = \sigma^2 + \omega^2$.
- **System form**: $A = \begin{pmatrix} 0 & 1 \\ -q & -p \end{pmatrix}$, $\operatorname{tr}A = -p$, $\det A = q$.

## Computational representation

A closed-form solver for any $(p, q)$, applied to integral feedback, checked against the original first-order system, then the Verlet stability limit.

```python
import cmath
import math

def regime(p, q, tol=1e-12):
    """Name the behaviour of y'' + p y' + q y = 0 from its coefficients."""
    if q < 0:
        return "saddle (one growing mode)"
    if p == 0:
        return "undamped oscillation"
    disc = p * p - 4 * q
    kind = "oscillating" if disc < -tol else "critically damped" if abs(disc) <= tol else "non-oscillating"
    return ("decaying, " if p > 0 else "growing, ") + kind

def solve(p, q, y0, v0, tol=1e-12):
    """Closed-form y(t) for y'' + p y' + q y = 0 with y(0) = y0, y'(0) = v0."""
    disc = p * p - 4 * q
    if abs(disc) <= tol:                       # double root: y = (c1 + c2 t) e^{rt}
        r = -p / 2
        c1, c2 = y0, v0 - r * y0
        return lambda t: (c1 + c2 * t) * math.exp(r * t)
    r1, r2 = (-p + cmath.sqrt(disc)) / 2, (-p - cmath.sqrt(disc)) / 2
    c2 = (v0 - r1 * y0) / (r2 - r1)            # solves c1 + c2 = y0, r1 c1 + r2 c2 = v0
    c1 = y0 - c2
    return lambda t: (c1 * cmath.exp(r1 * t) + c2 * cmath.exp(r2 * t)).real

# Integral feedback (Homeostasis): e'' + k e' + ki e = 0; a load d = 1 switched on at t = 0 gives e(0) = 0, e'(0) = 1
k = 2.0
ts = [i * 0.001 for i in range(20001)]                    # 0 to 20 h
for ki in (0.5, 1.0, 5.0):
    e = solve(k, ki, 0.0, 1.0)
    ys = [e(t) for t in ts]
    i_max = max(range(len(ys)), key=ys.__getitem__)
    crossings = sum(1 for a, b in zip(ys[1:], ys[2:]) if a * b < 0)
    print(f"ki = {ki}: {regime(k, ki):27s} peak {ys[i_max]:.4f} at t = {ts[i_max]:.3f} h, zero crossings: {crossings}")

from scipy.integrate import solve_ivp      # check against the original first-order system for (e, I)
sol = solve_ivp(lambda t, z: [1.0 - k * z[0] - 5.0 * z[1], z[0]], (0, 3), [0.0, 0.0], rtol=1e-10, atol=1e-12)
print("solve_ivp e(3) =", round(float(sol.y[0, -1]), 6), " closed form:", round(solve(k, 5.0, 0.0, 1.0)(3.0), 6))

def verlet_max(omega_h, n=1000):
    """Position Verlet for x'' = -omega^2 x: x_{n+1} = 2 x_n - x_{n-1} - (omega h)^2 x_n; return max |x|."""
    x_prev, x = 1.0, 1.0 - omega_h**2 / 2          # x(0) = 1, v(0) = 0
    biggest = 1.0
    for _ in range(n):
        x_prev, x = x, 2 * x - x_prev - omega_h**2 * x
        biggest = max(biggest, abs(x))
    return biggest

for wh in (0.1, 1.9, 2.1):
    print(f"omega*h = {wh}: max |x| over 1000 steps = {verlet_max(wh):.3g}")
```

Output:

```text
ki = 0.5: decaying, non-oscillating   peak 0.4066 at t = 1.246 h, zero crossings: 0
ki = 1.0: decaying, critically damped peak 0.3679 at t = 1.000 h, zero crossings: 0
ki = 5.0: decaying, oscillating       peak 0.2571 at t = 0.554 h, zero crossings: 12
solve_ivp e(3) = -0.006956  closed form: -0.006956
omega*h = 0.1: max |x| over 1000 steps = 1
omega*h = 1.9: max |x| over 1000 steps = 1
omega*h = 2.1: max |x| over 1000 steps = 3.26e+273
```

Stronger integral action lowers the peak error but makes it ring: 12 zero crossings in 20 h, two per period of $\pi$ h. The Verlet recurrence stays bounded just below $\omega h = 2$ and explodes just above, as the root analysis predicts.

## Worked example

> [!example] Integral feedback that rings ($k = 2$ h⁻¹, $k_i = 5$ h⁻², invented)
> A constant load $d = 1$ (in error units per hour) is switched on at $t = 0$, with $e(0) = 0$ and $I(0) = 0$.
>
> 1. **Equation**: $\ddot e + 2\dot e + 5e = 0$. Initial slope: $\dot e(0) = d - k\cdot 0 - k_i\cdot 0 = 1$.
> 2. **Roots**: $r^2 + 2r + 5 = 0$, $\Delta = 4 - 20 = -16$, $r = -1 \pm 2i$: underdamped, $\sigma = -1$ h⁻¹, $\omega = 2$ rad/h, period $\pi \approx 3.14$ h.
> 3. **Constants**: $e = e^{-t}(c_1\cos 2t + c_2\sin 2t)$; $e(0) = 0$ gives $c_1 = 0$, and $\dot e(0) = 2c_2 = 1$ gives $e(t) = \tfrac12 e^{-t}\sin 2t$.
> 4. **Peak**: $\dot e = \tfrac12 e^{-t}(2\cos 2t - \sin 2t) = 0$ when $\tan 2t = 2$: $t = 0.554$ h, $e = 0.257$. Proportional control alone would leave a permanent offset $d/k = 0.5$ ([[Homeostasis]]).
> 5. **Undershoot**: half a period later, $t = 2.124$ h, $e = -0.053$. The ratio of successive extrema is $-e^{-\pi/2} = -0.208$.
> 6. **Reading**: integral action removes the offset at the price of ringing. At critical damping ($k_i = 1$) the error peaks higher, $e = te^{-t}$ reaching $0.368$ at $t = 1$ h, but never undershoots.

## Common misconceptions

> [!warning] "An overshoot proves the system oscillates"
> An overdamped solution can cross equilibrium once (Exercise 4). Only repeated crossings, or a measured period, indicate complex roots.

> [!warning] "Negative stiffness is just very weak stiffness"
> For $q < 0$ the roots are real with opposite signs: one mode grows whatever the damping. The behaviour changes in kind at $q = 0$, not in degree.

> [!warning] "Complex roots give complex-valued solutions"
> With real coefficients, the real and imaginary parts of $e^{(\sigma + i\omega)t}$ are real solutions; physical solutions stay real.

> [!warning] "A stable time step is an accurate one"
> Verlet at $\omega h = 1.9$ stays bounded but oscillates with the wrong phase advance per step (2.51 rad instead of 1.9). Stability is a necessary condition, not a guarantee of accuracy.

## Exercises

> [!question] Exercise 1 (L2)
> Solve $y'' + 5y' + 6y = 0$ with $y(0) = 1$, $y'(0) = 0$.

> [!success]- Solution
> $r^2 + 5r + 6 = (r + 2)(r + 3)$: roots $-2, -3$, overdamped. $c_1 + c_2 = 1$ and $-2c_1 - 3c_2 = 0$ give $c_1 = 3$, $c_2 = -2$: $y = 3e^{-2t} - 2e^{-3t}$, so $y(1) = 0.3064$ (the code's `solve(5, 6, 1, 0)(1.0)` gives the same).

> [!question] Exercise 2 (L2)
> With $y(0) = 1$, $y'(0) = 0$, solve (a) $y'' + 4y' + 4y = 0$ and (b) $y'' + 2y' + 10y = 0$, and evaluate each at $t = 1$.

> [!success]- Solution
> (a) Double root $-2$: $y = (c_1 + c_2t)e^{-2t}$ with $c_1 = 1$ and $c_2 - 2c_1 = 0$, so $y = (1 + 2t)e^{-2t}$ and $y(1) = 3e^{-2} = 0.4060$. (b) Roots $-1 \pm 3i$: $y = e^{-t}(c_1\cos 3t + c_2\sin 3t)$ with $c_1 = 1$ and $-c_1 + 3c_2 = 0$, so $y = e^{-t}(\cos 3t + \tfrac13\sin 3t)$ and $y(1) = -0.3469$: already past equilibrium.

> [!question] Exercise 3 (L2)
> Classify with the regime map: $(p, q) = (3, 1)$, $(1, 3)$, $(-1, 3)$, $(2, -1)$, $(0, 4)$.

> [!success]- Solution
> $(3, 1)$: $\Delta = 5 > 0$, decaying without oscillation. $(1, 3)$: $\Delta = -11$, decaying oscillation. $(-1, 3)$: growing oscillation. $(2, -1)$: $q < 0$, saddle with one growing mode. $(0, 4)$: undamped oscillation of period $\pi$. The code's `regime` returns the same five labels.

> [!question] Exercise 4 (L3)
> Show that a solution of an overdamped equation crosses zero at most once. Then find initial conditions for $y'' + 3y' + 2y = 0$ with $y(0) = 1$ that make it cross once, and give the crossing time.

> [!success]- Solution
> $c_1e^{r_1t} + c_2e^{r_2t} = 0$ requires $e^{(r_1 - r_2)t} = -c_2/c_1$; the left side is strictly monotone in $t$, so there is at most one solution, and none unless $c_1$ and $c_2$ have opposite signs. Roots here: $-1, -2$. Take $y'(0) = -3$: $c_1 + c_2 = 1$ and $-c_1 - 2c_2 = -3$ give $c_2 = 2$, $c_1 = -1$, so $y = e^{-t}(2e^{-t} - 1)$, which crosses zero at $t = \ln 2$ and then returns to 0 from below without crossing again. A strong initial push overshoots even without oscillation.

> [!question] Exercise 5 (L3, Python)
> After a perturbation, a measured variable shows successive maxima above its steady state at $t$ = 1.0, 4.1, 7.2 h with heights 0.80, 0.37, 0.17 (invented). Estimate $\sigma$, $\omega$, and the coefficients $p$ and $q$ of the underlying linear second-order model.

> [!success]- Solution
> ```python
> import math
>
> t_peaks = [1.0, 4.1, 7.2]          # invented: times (h) of successive maxima after a perturbation
> y_peaks = [0.80, 0.37, 0.17]       # invented: their heights above the steady state
> n = len(t_peaks)
> lny = [math.log(y) for y in y_peaks]
> tm, lm = sum(t_peaks) / n, sum(lny) / n
> sigma = sum((t - tm) * (l - lm) for t, l in zip(t_peaks, lny)) / sum((t - tm) ** 2 for t in t_peaks)
> period = (t_peaks[-1] - t_peaks[0]) / (n - 1)
> omega = 2 * math.pi / period
> print(f"sigma = {sigma:.3f} /h, period = {period:.2f} h, omega = {omega:.3f} rad/h")
> print(f"p = {-2 * sigma:.3f} /h, q = {sigma**2 + omega**2:.3f} /h^2")
> # sigma = -0.250 /h, period = 3.10 h, omega = 2.027 rad/h
> # p = 0.500 /h, q = 4.170 /h^2
> ```
>
> The maxima of $e^{\sigma t}\cos(\omega t + \varphi)$ are one period apart and decay by $e^{\sigma T}$, so a straight-line fit of $\ln y$ against peak time gives $\sigma$. Then $p = -2\sigma$ and $q = \sigma^2 + \omega^2$. Three peaks give a rough estimate; noise in the peak heights enters through a logarithm, so fitting the whole time course is more robust ([[Model Calibration]]).

> [!question] Exercise 6 (L3)
> For $\dot m = F(p) - m$, $\dot p = \beta(m - p)$ with $F$ decreasing, set $g = -F'(p^*)$ and derive the linearized equation for $\delta p$. Find the condition for ringing, evaluate it for $\beta = 1$, $10$, $0.1$ and $9/46$, and explain why this loop cannot oscillate forever.

> [!success]- Solution
> Linearizing: $\delta\dot m = -g\,\delta p - \delta m$ and $\delta\dot p = \beta(\delta m - \delta p)$. Differentiate the second and substitute the first, then eliminate $\delta m = \delta\dot p/\beta + \delta p$:
>
> $$\delta\ddot p = \beta(-g\,\delta p - \delta m - \delta\dot p) \;\Longrightarrow\; \delta\ddot p + (1 + \beta)\,\delta\dot p + \beta(1 + g)\,\delta p = 0.$$
>
> Ringing needs $(1 + \beta)^2 < 4\beta(1 + g)$, that is $g > (1 + \beta)^2/(4\beta) - 1$: thresholds 0 ($\beta = 1$), 2.025 ($\beta = 10$ and $0.1$, the expression is symmetric under $\beta \to 1/\beta$) and 0.827 ($\beta = 9/46$, the ratio of median mRNA to protein half-lives[^schwan]). Since $p = 1 + \beta > 0$ and $q = \beta(1 + g) > 0$, the steady state is always stable: deviations always die out, so there is no sustained oscillation in this two-variable loop near its steady state.

## Mastery checklist

- [ ] 1 Recognized: I can write the characteristic equation of $y'' + py' + qy = 0$ and name the overdamped, critically damped and underdamped regimes.
- [ ] 2 Understood: I can explain superposition, why $te^{rt}$ appears for a double root, why complex roots give sines and cosines, and the regime map for any signs of $p$ and $q$.
- [ ] 3 Practiced: I can solve initial value problems by hand and in Python, and check a closed form against `solve_ivp`.
- [ ] 4 Applied: from a perturbation time course, I can decide whether a second-order model is needed and estimate $p$ and $q$ from period and decay.
- [ ] 5 Explained: I can teach the equivalence with 2×2 systems, why two-step negative feedback rings but cannot oscillate forever, and how the Verlet time step follows from a characteristic equation.

## References

[^u2]: [[MIT 18.03SC - Differential Equations]], Unit II "Second Order Constant Coefficient Linear Equations": the characteristic equation and modes, damped regimes, superposition and initial conditions, responses to constant and sinusoidal inputs.
[^u4]: [[MIT 18.03SC - Differential Equations]], Unit IV "First Order Systems": 2x2 linear systems and their phase portraits.
[^verlet]: [[Verlet 1967 - Computer Experiments on Classical Fluids]], *Physical Review* 159:98-103: step-by-step integration of Newton's equations for interacting particles.
[^gore]: [[MIT 8.591J - Systems Biology]], lecture "Autoregulation, Feedback and Bistability".
[^schwan]: [[Schwanhäusser 2011 - Global Quantification of Mammalian Gene Expression Control]], *Nature* 473:337-342: median half-lives of about 9 h for mRNAs and 46 h for proteins in mouse NIH3T3 fibroblasts.
