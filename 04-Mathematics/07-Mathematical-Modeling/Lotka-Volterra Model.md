---
aliases:
  - Lotka-Volterra Equations
  - Predator-Prey Model
  - Lotka-Volterra Competition Model
  - Generalized Lotka-Volterra Model
  - gLV
  - Modèle de Lotka-Volterra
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
  - "[[Logistic Growth]]"
  - "[[Ordinary Differential Equation]]"
  - "[[System of Differential Equations]]"
  - "[[Fixed Point]]"
  - "[[Eigenvalues and Eigenvectors]]"
related:
  - "[[Microbial Ecology]]"
  - "[[Microbiome]]"
  - "[[Phase Portrait]]"
  - "[[Linear Stability Analysis]]"
  - "[[Jacobian Matrix]]"
  - "[[Limit Cycle]]"
  - "[[Bifurcation]]"
  - "[[Complex Number]]"
  - "[[Compartmental Model]]"
  - "[[SIR Model]]"
  - "[[Runge-Kutta Method]]"
  - "[[Ridge Regression]]"
  - "[[Model Calibration]]"
  - "[[Parameter Identifiability]]"
projects: []
sources:
  - "[[Mathematical Biology (Murray)]]"
  - "[[Nonlinear Dynamics and Chaos (Strogatz)]]"
  - "[[Stein 2013 - Ecological Modeling from Time-Series Inference - Insight into Dynamics and Stability of Intestinal Microbiota]]"
  - "[[Gloor 2017 - Microbiome Datasets Are Compositional]]"
---

# Lotka-Volterra Model

> [!abstract]
> Lotka-Volterra models couple the growth of interacting populations through products of their sizes: predator and prey cycle around an equilibrium that their time averages never leave, competitors coexist or exclude each other according to how their nullclines cross, and the generalized form with an interaction matrix is fitted to microbiome time series to infer who inhibits whom.

## Definition

The **Lotka-Volterra predator-prey model** describes prey $N(t)$ and predators $P(t)$ by

$$\frac{dN}{dt} = aN - bNP, \qquad \frac{dP}{dt} = cNP - dP,$$

where $a$ is the prey growth rate without predators, $b$ the predation rate per encounter, $c$ the conversion of prey eaten into predator growth and $d$ the predator death rate without prey, all positive.[^murray] The **competition model** replaces predation by mutual inhibition of two logistically growing species ([[Microbial Ecology]]).[^murray] The **generalized Lotka-Volterra (gLV)** model for $S$ species is

$$\frac{dx_i}{dt} = x_i\Big(\mu_i + \sum_{j=1}^{S} a_{ij}x_j\Big), \qquad i = 1, \dots, S,$$

with growth rates $\mu_i$ and an **interaction matrix** $A = (a_{ij})$ whose signs encode competition, predation or mutualism.[^stein]

> [!tip] In plain words
> Prey multiply on their own and are lost in meetings with predators. Predators gain from the same meetings and die off on their own. Meetings are counted by the product $NP$: twice as many prey and twice as many predators mean four times more meetings.
>
> Each species has its own growth rate, corrected by all those present, itself included. For each one, multiply its abundance by its effect, positive if it helps and negative if it harms, and add up. Then multiply by the abundance of the species itself.

## Why it matters

- **Interactions from dynamics.** In microbiome studies, gLV models fitted to time series of abundances estimate which taxa inhibit or promote others, and whether the community returns after a perturbation such as antibiotics.[^stein] Microbial communities contain both competitors and predator-prey pairs such as phages and their hosts ([[Microbial Ecology]]).
- **The template of coupled nonlinear ODEs.** Mass-action products $NP$ reappear in epidemic models (susceptible meets infected, [[SIR Model]]) and in chemical kinetics; the phase-plane tools learned here (nullclines, Jacobians, eigenvalues) are those of every two-variable model ([[Phase Portrait]], [[Linear Stability Analysis]]).
- **A lesson in model fragility.** The classic predator-prey cycles depend on initial conditions and vanish under small changes of the equations, which teaches what a robust oscillation requires ([[Limit Cycle]]).[^murray]
- **Data pitfalls.** Sequencing gives relative abundances, which a gLV model cannot use directly (Frontier).[^gloor]

## Core (L2)

![[lotka-volterra-predator-prey-cycles.svg]]

### Assumptions of the predator-prey model

Prey grow exponentially without predators ([[Exponential Growth]]); predators die exponentially without prey; prey are eaten at a rate proportional to encounters, $NP$ (mass action); and eaten prey are converted into predators.[^murray] Volterra proposed this model to explain oscillations in fish catches of the Adriatic, and Lotka had derived the same equations independently.[^murray]

### Nullclines and equilibria

- $\dot N = 0$ on $N = 0$ or on the horizontal line $P = a/b$; $\dot P = 0$ on $P = 0$ or on the vertical line $N = d/c$.
- Equilibria: $(0, 0)$ and the coexistence point $(N^*, P^*) = (d/c,\ a/b)$. The prey level at equilibrium is set by the **predator's** parameters, and vice versa.
- **Linearization** ([[Jacobian Matrix]]): at $(0, 0)$ the Jacobian is $\mathrm{diag}(a, -d)$, a saddle (prey alone grow). At $(N^*, P^*)$,

$$J = \begin{pmatrix} 0 & -bd/c \\ ac/b & 0 \end{pmatrix}, \qquad \lambda = \pm i\sqrt{ad},$$

purely imaginary eigenvalues ([[Complex Number]], [[Eigenvalues and Eigenvectors]]): small oscillations with angular frequency $\sqrt{ad}$, period $2\pi/\sqrt{ad}$.

> [!tip] In plain words
> The zeros say that, near the balance point, a small change in one population alters only the speed of the other. More predators push prey down, more prey push predators up. The $i$ in $\lambda$ signals turning in circles, without growth or decay.

### Cycles that never decay

Dividing the two equations, $dP/dN = P(cN - d)/[N(a - bP)]$ separates into

$$H(N, P) = cN - d\ln N + bP - a\ln P = \text{constant}.$$

> [!tip] In plain words
> Compute this number now and again later: it is the same, although both populations have changed. The prey terms are smallest at the balance point and grow on either side, and so do the predator terms, so neither population can drift to zero or infinity.

Every orbit stays on a level curve of $H$, which is a closed curve around $(N^*, P^*)$: the populations oscillate forever, with an amplitude fixed by the starting point (figure, right).[^murray][^strogatz] Three properties follow:

- **Predators lag prey.** Prey increase while $P < a/b$; predators increase while $N > d/c$. Around the cycle, a prey peak is followed by a predator peak about a quarter period later (figure, left).
- **Averages equal the equilibrium.** Since $\frac{d}{dt}\ln N = a - bP$, integrating over one period $T$ gives $0 = aT - b\int_0^T P\,dt$, so the time average of $P$ is $a/b = P^*$; likewise the average of $N$ is $d/c$.
- **Volterra's principle.** Harvesting both species at per-capita rate $\varepsilon$ changes $a$ to $a - \varepsilon$ and $d$ to $d + \varepsilon$: average prey rise to $(d + \varepsilon)/c$, average predators fall to $(a - \varepsilon)/b$ (Exercise 2).

### Competition: four outcomes

For two competitors with logistic growth and competition coefficients $\alpha_{12}$, $\alpha_{21}$ (equations and coexistence equilibrium in [[Microbial Ecology]]), the non-trivial nullclines are the straight lines $N_1 + \alpha_{12}N_2 = K_1$ and $N_2 + \alpha_{21}N_1 = K_2$. How they cross decides the outcome:[^murray]

| Condition | Phase plane | Outcome |
|---|---|---|
| $\alpha_{12} < K_1/K_2$ and $\alpha_{21} < K_2/K_1$ | nullclines cross, interior point stable | stable coexistence |
| $\alpha_{12} < K_1/K_2$ and $\alpha_{21} > K_2/K_1$ | species 1 nullcline above | species 1 excludes species 2 |
| $\alpha_{12} > K_1/K_2$ and $\alpha_{21} < K_2/K_1$ | species 2 nullcline above | species 2 excludes species 1 |
| $\alpha_{12} > K_1/K_2$ and $\alpha_{21} > K_2/K_1$ | nullclines cross, interior point a saddle | exclusion, winner set by initial conditions |

Coexistence requires each species to limit itself more than it limits the other, the competitive exclusion principle in equation form.[^murray]

## Advanced (L3)

### Structural instability and realistic predators

The neutral cycles above are **structurally unstable**: almost any change to the equations destroys them.[^murray] Give the prey a carrying capacity $K$, $\dot N = aN(1 - N/K) - bNP$: the equilibrium becomes $(d/c,\ (a/b)(1 - d/(cK)))$ and the Jacobian acquires a negative trace, $-aN^*/K$, so the oscillations **decay** in a stable spiral (computed below, Exercise 5). Sustained oscillations of fixed amplitude, as seen in many real predator-prey systems, need a **limit cycle**, which appears when predators saturate (a predation rate that levels off at high prey density) and the prey's carrying capacity is high enough ([[Limit Cycle]], [[Bifurcation]]).[^murray] The fur-trade records of the Hudson's Bay Company for snowshoe hare and lynx are the classic data set discussed with these models.[^murray]

### Many species: the community matrix

For gLV, an interior equilibrium solves $\mu + Ax^* = 0$, i.e. $x^* = -A^{-1}\mu$ when $A$ is invertible, and is feasible only if all $x_i^* > 0$. Its Jacobian is $\mathrm{diag}(x^*)\,A$: the equilibrium is locally stable when all its eigenvalues have negative real parts. Self-limitation ($a_{ii} < 0$) helps stability; strong or numerous interactions can destroy it.

## Frontier (M1)

### Inferring interactions from microbiome time series

Stein and colleagues extended gLV with external perturbations (antibiotic treatment), fitted it to time series of mouse intestinal microbiota, and inferred interactions, including a subnetwork of bacterial groups associated with protection against *Clostridium difficile*; stability analysis suggested that the community is intrinsically stable, which explains why shifts persist after the perturbation ends.[^stein] The inference rests on a simple trick: dividing by $x_i$ and discretizing,

$$\frac{\ln x_i(t_{k+1}) - \ln x_i(t_k)}{t_{k+1} - t_k} \approx \mu_i + \sum_j a_{ij}x_j(t_k) \;\big(+\ \varepsilon_i u(t_k)\big),$$

which is **linear** in the unknowns $\mu_i$, $a_{ij}$ (and the perturbation susceptibility $\varepsilon_i$ for a perturbation $u$). Each taxon gives one regression; with few, noisy time points it is stabilized by Tikhonov (ridge) regularization ([[Ridge Regression]]).[^stein]

> [!tip] In plain words
> On the left is a measured growth rate: the change in log abundance between two samples, per unit of time. On the right, the species' own rate, plus the push or pull of every species present, plus any outside disturbance. Only the coefficients are unknown.

Three conditions decide whether the result means anything:

- **Absolute abundances.** gLV dynamics involve the actual $x_j$. Sequencing reads are compositional, their total set by the instrument rather than by the sample,[^gloor] so relative abundances must be scaled by a total-biomass measurement before fitting. On the invented data of Exercise 6, fitting relative abundances flips the sign of an interaction.
- **Informative designs.** Communities sampled near one equilibrium carry little information about $A$; several initial conditions or perturbations are needed ([[Parameter Identifiability]]).
- **Model adequacy.** Pairwise, additive, instantaneous interactions are an assumption; cross-feeding through metabolites, for example, need not be pairwise.

## Mathematical representation

- **Predator-prey**: $\dot N = N(a - bP)$, $\dot P = P(cN - d)$; equilibria $(0,0)$ and $(d/c, a/b)$; Jacobian at the latter with eigenvalues $\pm i\sqrt{ad}$.
- **First integral**: $H = cN - d\ln N + bP - a\ln P$, $\dot H = (c - d/N)\dot N + (b - a/P)\dot P = (cN - d)(a - bP) + (bP - a)(cN - d) = 0$.
- **Averages over a period**: $\bar N = d/c$, $\bar P = a/b$.
- **Logistic prey**: $\dot N = aN(1 - N/K) - bNP$; $J^* = \begin{pmatrix} -aN^*/K & -bN^* \\ cP^* & 0\end{pmatrix}$, trace $< 0$, determinant $bcN^*P^* > 0$: stable (spiral when $\mathrm{tr}^2 < 4\det$).
- **gLV**: $\dot{\mathbf x} = \mathrm{diag}(\mathbf x)(\boldsymbol\mu + A\mathbf x)$; $\mathbf x^* = -A^{-1}\boldsymbol\mu$; $J^* = \mathrm{diag}(\mathbf x^*)A$.

## Computational representation

The equations are integrated numerically with a fourth-order Runge-Kutta scheme ([[Runge-Kutta Method]]); the conserved $H$ checks the integrator, and the eigenvalues check the linear analysis.

```python
import math
import numpy as np


def rk4(f, y0, h, steps):
    """Classical Runge-Kutta integration of dy/dt = f(y); returns the list of states."""
    ys = [np.array(y0, dtype=float)]
    for _ in range(steps):
        y = ys[-1]
        k1 = f(y); k2 = f(y + h / 2 * k1); k3 = f(y + h / 2 * k2); k4 = f(y + h * k3)
        ys.append(y + h / 6 * (k1 + 2 * k2 + 2 * k3 + k4))
    return np.array(ys)


a, b, c, d = 1.0, 0.1, 0.02, 0.5                      # invented rates
predator_prey = lambda y: np.array([a * y[0] - b * y[0] * y[1], c * y[0] * y[1] - d * y[1]])
H = lambda N, P: c * N - d * math.log(N) + b * P - a * math.log(P)   # conserved quantity

h = 0.001
traj = rk4(predator_prey, [40.0, 10.0], h, 60_000)
N, P = traj[:, 0], traj[:, 1]
peaks = [i for i in range(1, len(N) - 1) if N[i - 1] < N[i] >= N[i + 1]]
period = (peaks[-1] - peaks[0]) * h / (len(peaks) - 1)
one = slice(peaks[0], peaks[-1])
print(f"equilibrium (d/c, a/b) = ({d / c:.0f}, {a / b:.0f}); period {period:.2f} "
      f"(small-amplitude 2*pi/sqrt(ad) = {2 * math.pi / math.sqrt(a * d):.2f})")
print(f"time averages over whole cycles: N = {N[one].mean():.2f}, P = {P[one].mean():.2f}")
print(f"H drift over 60 time units: {abs(H(N[-1], P[-1]) - H(N[0], P[0])):.1e}")
J = np.array([[0, -b * d / c], [c * a / b, 0]])
print("eigenvalues at (N*, P*):", np.round(np.linalg.eigvals(J), 3))

# Logistic prey (K = 100): the centre becomes a stable spiral
K = 100.0
Ns, Ps = d / c, a / b * (1 - d / (c * K))
J2 = np.array([[-a * Ns / K, -b * Ns], [c * Ps, 0.0]])
print(f"logistic prey: equilibrium ({Ns:.0f}, {Ps:.1f}), eigenvalues {np.round(np.linalg.eigvals(J2), 3)}")
lp = rk4(lambda y: np.array([a * y[0] * (1 - y[0] / K) - b * y[0] * y[1], c * y[0] * y[1] - d * y[1]]), [40.0, 10.0], 0.01, 6000)
print("logistic prey at t = 60:", np.round(lp[-1], 2))
```

```text
equilibrium (d/c, a/b) = (25, 10); period 9.03 (small-amplitude 2*pi/sqrt(ad) = 8.89)
time averages over whole cycles: N = 25.00, P = 10.00
H drift over 60 time units: 4.4e-16
eigenvalues at (N*, P*): [0.+0.707j 0.-0.707j]
logistic prey: equilibrium (25, 7.5), eigenvalues [-0.125+0.599j -0.125-0.599j]
logistic prey at t = 60: [25.01  7.5 ]
```

The cycle from $(40, 10)$ is not small, so its period (9.03) exceeds the linear prediction (8.89): nonlinear oscillations slow down with amplitude. Monitoring a conserved quantity is a standard check of an ODE solver; a crude Euler scheme would make $H$ drift and the orbit spiral outward.

## Worked example

> [!example] Analyzing the figure's predator-prey system ($a = 1$, $b = 0.1$, $c = 0.02$, $d = 0.5$, invented)
> 1. **Equilibrium**: $N^* = d/c = 25$ prey, $P^* = a/b = 10$ predators.
> 2. **Stability**: eigenvalues $\pm i\sqrt{0.5} = \pm 0.707i$: neither attracting nor repelling, a center.
> 3. **Period**: $2\pi/0.707 = 8.9$ time units for small oscillations; 9.0 measured for the cycle through $(40, 10)$.
> 4. **Direction**: at $(40, 10)$, $\dot N = 40(1 - 1) = 0$ and $\dot P = 10(0.8 - 0.5) = 3 > 0$: the orbit starts upward, so it runs counterclockwise in the $(N, P)$ plane, prey peak first.
> 5. **Averages**: the simulation gives time averages $N = 25.00$, $P = 10.00$: the equilibrium values, although the system is never there.
> 6. **Harvesting** at $\varepsilon = 0.2$: averages become $N = 0.7/0.02 = 35$ and $P = 0.8/0.1 = 8$. Removing both species helps the prey.

## Common misconceptions

> [!warning] "Predators and prey peak together"
> Predators grow only while prey are abundant, so their peak comes after the prey peak, about a quarter period later near equilibrium (figure, left).

> [!warning] "The Lotka-Volterra cycles explain observed population cycles"
> Their amplitude depends on initial conditions and any perturbation moves the system to another cycle; adding self-limitation of the prey makes them decay.[^murray] Robust cycles need limit cycles from more realistic predation.

> [!warning] "Competitors coexist when competition is weak ($\alpha < 1$)"
> The conditions compare each $\alpha$ with a ratio of carrying capacities: $\alpha_{12} < K_1/K_2$ and $\alpha_{21} < K_2/K_1$. With $K_1 = 2K_2$, species 2 is excluded once $\alpha_{21} > 0.5$, although $\alpha_{21} < 1$.

> [!warning] "gLV can be fitted to relative abundances from 16S sequencing"
> Relative abundances are constrained to sum to 1 and do not follow gLV dynamics;[^gloor] without absolute scaling the inferred interactions can change sign (Exercise 6).

## Exercises

> [!question] Exercise 1 (L2)
> For $a = 0.8$, $b = 0.04$, $c = 0.01$, $d = 0.4$ (invented), find the coexistence equilibrium, the Jacobian there and its eigenvalues, and the period of small oscillations.

> [!success]- Solution
> $N^* = 0.4/0.01 = 40$, $P^* = 0.8/0.04 = 20$. $J = \begin{pmatrix} 0 & -bN^* \\ cP^* & 0\end{pmatrix} = \begin{pmatrix} 0 & -1.6 \\ 0.2 & 0\end{pmatrix}$, $\lambda^2 = -0.32$, $\lambda = \pm 0.566i$. Period $2\pi/0.566 = 11.1$.

> [!question] Exercise 2 (L2)
> An insecticide kills a crop pest (prey) and its natural predator at the same per-capita rate $\varepsilon$. Using the averages over a cycle, predict its long-term effect on the average pest population.

> [!success]- Solution
> The pest's growth rate becomes $a - \varepsilon$ and the predator's death rate $d + \varepsilon$. Average pest $= (d + \varepsilon)/c$: it **increases**. Average predators $(a - \varepsilon)/b$ decrease. This is Volterra's principle; the model predicts that a non-selective pesticide can worsen the pest problem on average.

> [!question] Exercise 3 (L2)
> Two competitors have $K_1 = 100$, $K_2 = 80$. Classify the outcome for (a) $\alpha_{12} = 0.5$, $\alpha_{21} = 0.6$; (b) $\alpha_{12} = 1.5$, $\alpha_{21} = 1.2$. In case (a), compute the equilibrium.

> [!success]- Solution
> $K_1/K_2 = 1.25$, $K_2/K_1 = 0.8$. (a) $0.5 < 1.25$ and $0.6 < 0.8$: stable coexistence, $N_1^* = (100 - 0.5 \times 80)/(1 - 0.3) = 85.7$, $N_2^* = (80 - 0.6 \times 100)/0.7 = 28.6$. (b) $1.5 > 1.25$ and $1.2 > 0.8$: the interior point is a saddle; one species excludes the other depending on the starting densities.

> [!question] Exercise 4 (L3)
> Show that $H(N, P) = cN - d\ln N + bP - a\ln P$ is constant along solutions, and that $H$ has its minimum at $(d/c, a/b)$. Why does this make the orbits closed?

> [!success]- Solution
> $\dot H = (c - d/N)\,N(a - bP) + (b - a/P)\,P(cN - d) = (cN - d)(a - bP) - (a - bP)(cN - d) = 0$. $H$ is a sum of two functions $cN - d\ln N$ and $bP - a\ln P$, each convex with its minimum at $N = d/c$ and $P = a/b$ respectively. Its level sets near the minimum are therefore closed curves around $(N^*, P^*)$; a solution stays on one level set and cannot stop (the only equilibrium inside is the center), so it goes around periodically.

> [!question] Exercise 5 (L3)
> With logistic prey, $\dot N = aN(1 - N/K) - bNP$, find the interior equilibrium, its Jacobian, and the condition on $K$ for it to exist. Show that it is always stable, and check with the parameters of the Computational representation.

> [!success]- Solution
> $\dot P = 0$ gives $N^* = d/c$; $\dot N = 0$ gives $P^* = (a/b)(1 - N^*/K)$, positive iff $K > d/c$ (the prey must be able to sustain predators). $J^* = \begin{pmatrix} -aN^*/K & -bN^* \\ cP^* & 0\end{pmatrix}$: trace $-aN^*/K < 0$, determinant $bcN^*P^* > 0$, so both eigenvalues have negative real parts. With $K = 100$: $(25, 7.5)$, eigenvalues $-0.125 \pm 0.599i$, a stable spiral; the simulation reaches $(25.01, 7.5)$ at $t = 60$.

> [!question] Exercise 6 (M1, Python)
> Simulate the invented 3-taxon gLV community below from three initial conditions, sample every 0.5 time units for 30 time units with 5 % multiplicative noise, and estimate $\mu$ and $A$ by ridge-regularized least squares on log-differences, first from absolute abundances, then from relative abundances. Use `rk4` from the Computational representation.

> [!success]- Solution
> ```python
> mu = np.array([0.8, 0.6, 0.5])
> A = np.array([[-1.0, -0.4, 0.2],
>               [-0.3, -0.9, -0.2],
>               [0.3, -0.5, -0.8]])
> glv = lambda x: x * (mu + A @ x)
> x_star = -np.linalg.solve(A, mu)
> print("gLV equilibrium", np.round(x_star, 3), "Jacobian eigenvalues", np.round(np.linalg.eigvals(np.diag(x_star) @ A), 3))
>
> rng = np.random.default_rng(1)
> dt, every = 0.01, 50                                     # sample every 0.5 time units
> rows, targets, rows_rel, targets_rel = [], [], [], []
> for x0 in ([0.05, 0.6, 0.1], [0.6, 0.05, 0.3], [0.2, 0.2, 0.9]):
>     obs = rk4(glv, x0, dt, 3000)[::every] * np.exp(rng.normal(0, 0.05, (61, 3)))   # 5 % noise
>     rel = obs / obs.sum(axis=1, keepdims=True)                                          # relative abundances
>     for X, R, T in ((obs, rows, targets), (rel, rows_rel, targets_rel)):
>         dlog = np.diff(np.log(X), axis=0) / (every * dt)       # (ln x_{k+1} - ln x_k) / Delta t
>         R.append(np.hstack([np.ones((len(X) - 1, 1)), X[:-1]]))
>         T.append(dlog)
>
> def fit_glv(rows, targets, ridge=0.0):
>     """Least squares (optionally ridge) for each taxon i: dlog_i = mu_i + sum_j A_ij x_j."""
>     Xd, Y = np.vstack(rows), np.vstack(targets)
>     coef = np.linalg.solve(Xd.T @ Xd + ridge * np.eye(Xd.shape[1]), Xd.T @ Y)
>     return coef[0], coef[1:].T                                # mu_hat, A_hat
>
> for label, (R, T) in (("absolute", (rows, targets)), ("relative", (rows_rel, targets_rel))):
>     mu_hat, A_hat = fit_glv(R, T, ridge=0.01)
>     print(f"{label}: mu_hat {np.round(mu_hat, 2)}, max |A_hat - A| = {np.abs(A_hat - A).max():.2f}")
>     print(np.round(A_hat, 2))
> ```
> ```text
> gLV equilibrium [0.899 0.178 0.851] Jacobian eigenvalues [-1.034+0.j -0.617+0.j -0.089+0.j]
> absolute: mu_hat [0.78 0.6  0.64], max |A_hat - A| = 0.18
> [[-1.04 -0.38  0.25]
>  [-0.31 -0.94 -0.18]
>  [ 0.3  -0.68 -0.94]]
> relative: mu_hat [ 0.12 -0.04  0.  ], max |A_hat - A| = 0.81
> [[-1.02  0.41  0.73]
>  [-0.18 -0.18  0.32]
>  [ 0.68  0.07 -0.75]]
> ```
> The community has a feasible, stable equilibrium. From absolute abundances, all signs of $A$ are recovered and errors stay below 0.2 despite noise and the forward-difference approximation. From relative abundances, the inhibition of taxon 1 by taxon 2 ($-0.4$) is estimated as $+0.41$ and the growth rates collapse toward 0: the model is fitted to quantities that do not obey it. Three initial conditions were needed; from one trajectory near equilibrium the regression would be nearly singular.

## Mastery checklist

- [ ] 1 Recognized: I can write the predator-prey, competition and gLV equations and state what each parameter means.
- [ ] 2 Understood: I can find nullclines and equilibria, explain why predators lag prey and why cycle averages equal the equilibrium, and classify the four competition outcomes.
- [ ] 3 Practiced: I can compute Jacobians and eigenvalues, prove the conservation of $H$, and integrate the models in Python with a conserved-quantity check.
- [ ] 4 Applied: I fitted a gLV model to a real microbiome time series after converting it to absolute abundances, and assessed the stability of the inferred community.
- [ ] 5 Explained: I can teach structural instability of the classic cycles, what limit cycles add, and the conditions under which inferred microbial interactions are meaningful.

## References

[^murray]: [[Mathematical Biology (Murray)]], 3rd ed. (2002), Volume I, models for interacting populations (Lotka-Volterra predator-prey model and its history, realistic predator-prey models and limit cycles, competition and competitive exclusion, the hare-lynx fur-trade data).
[^strogatz]: [[Nonlinear Dynamics and Chaos (Strogatz)]], 3rd ed. (2024), two-dimensional flows (phase plane, conservative systems with closed orbits, competition models).
[^stein]: [[Stein 2013 - Ecological Modeling from Time-Series Inference - Insight into Dynamics and Stability of Intestinal Microbiota]], *PLoS Computational Biology*, e1003388 (gLV with external perturbations, discretized equations solved with Tikhonov regularization, intrinsic stability, protective subnetwork against *C. difficile*).
[^gloor]: [[Gloor 2017 - Microbiome Datasets Are Compositional]], *Frontiers in Microbiology* 8:2224 (sequencing totals are set by the instrument, not the sample; analyses that ignore compositionality mislead).
