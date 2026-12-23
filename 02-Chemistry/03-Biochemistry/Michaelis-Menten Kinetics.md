---
aliases:
  - Michaelis-Menten Equation
  - Enzyme Kinetics
  - Michaelis Constant
  - KM
  - kcat
  - Specificity Constant
  - Lineweaver-Burk Plot
  - Cinétique michaélienne
tags:
  - type/concept
  - domain/chemistry
  - domain/biology
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Enzyme]]"
  - "[[Rate Law]]"
  - "[[Reaction Kinetics]]"
  - "[[Catalysis]]"
  - "[[Steady-State Approximation]]"
  - "[[Ligand Binding]]"
related:
  - "[[Enzyme Inhibition]]"
  - "[[Enzyme Catalysis]]"
  - "[[Cooperativity]]"
  - "[[Allosteric Regulation]]"
  - "[[Quasi-Steady-State Approximation]]"
  - "[[Hill Function]]"
  - "[[Biochemical Kinetic Model]]"
  - "[[Nonlinear Least Squares]]"
  - "[[Linear Regression]]"
  - "[[Maximum Likelihood Estimation]]"
projects: []
sources:
  - "[[Biochemistry (Berg)]]"
  - "[[Lehninger Principles of Biochemistry (Nelson)]]"
  - "[[MIT 8.591J - Systems Biology]]"
  - "[[Michaelis 1913 - Die Kinetik der Invertinwirkung]]"
  - "[[Briggs 1925 - A Note on the Kinetics of Enzyme Action]]"
---

# Michaelis-Menten Kinetics

> [!abstract]
> An enzyme can only work as fast as substrate finds its active sites: at low substrate the rate grows in proportion to the substrate, at high substrate every site is busy and the rate levels off, and two numbers, $V_{max}$ and $K_M$, describe the whole curve.

## Definition

**Michaelis-Menten kinetics** is the rate law of an enzyme that binds one substrate S, forms a complex ES and releases product P. The initial rate $v_0$ rises hyperbolically with substrate concentration to a maximum $V_{max}$:[^berg][^lehninger]

$$v_0 = \frac{V_{max}\,[S]}{K_M + [S]}, \qquad V_{max} = k_{cat}[E]_T, \qquad K_M = \frac{k_{-1} + k_{cat}}{k_1}.$$

> [!tip] In plain words
> The first part is the speed curve. The second says that top speed is the pace of one enzyme times their number: 3 enzymes at 100 per second make 300. The third compares the two ways ES disappears (top) with the way it forms (bottom).

$K_M$, the **Michaelis constant**, is the substrate concentration at which $v_0 = V_{max}/2$; $k_{cat}$, the **turnover number**, is the number of substrate molecules one active site converts per second when saturated; $k_{cat}/K_M$ is the **specificity constant**.[^berg]

## Why it matters

- **Kinetic models.** Michaelis-Menten terms are the default rate laws of metabolic and signaling models, and with the [[Hill Function]] the input functions of gene-circuit models ([[Biochemical Kinetic Model]], [[Systems Biology]]).[^8591]
- **Fitting a nonlinear model.** Estimating $V_{max}$ and $K_M$ from rate data is the textbook case of [[Nonlinear Least Squares]]: the model is nonlinear in $K_M$, and the classical linearization distorts the errors (Computational representation).
- **Comparing enzymes and variants.** $k_{cat}$ and $k_{cat}/K_M$ quantify what a [[Missense Mutation]] in an active site does, and which of two substrates an enzyme prefers (Exercise 4).
- **Drug assays.** An IC50 depends on the substrate concentration relative to $K_M$, so screening data cannot be compared without this model ([[Enzyme Inhibition]]).

## Core (L2)

### The mechanism and the initial rate

$$\mathrm{E + S} \underset{k_{-1}}{\overset{k_1}{\rightleftharpoons}} \mathrm{ES} \xrightarrow{\;k_{cat}\;} \mathrm{E + P}$$

> [!tip] In plain words
> Enzyme and substrate meet and form a complex, ES. The complex has two exits: fall apart unchanged, or turn the substrate into product and let it go. Either way the enzyme comes out intact and can start again.

The model has three assumptions.[^berg][^lehninger] (1) One intermediate ES; its breakdown to E + P is the only catalytic step, with rate constant $k_{cat}$ (also written $k_2$). (2) **Initial rate**: $v_0$ is measured before much substrate is used and before product accumulates, so $[S] \approx [S]_0$ and the reverse reaction E + P → ES is negligible. (3) Enzyme is scarce compared with substrate, so binding to the enzyme does not deplete free substrate.

### Steady-state derivation

Briggs and Haldane assumed that [ES] stays constant while substrate is consumed: it is formed as fast as it breaks down ([[Steady-State Approximation]]).[^briggs][^berg]

1. Rate of change of the complex, written with mass-action terms ([[Rate Law]]):
$$\frac{d[\mathrm{ES}]}{dt} = k_1[\mathrm{E}][\mathrm{S}] - (k_{-1} + k_{cat})[\mathrm{ES}] = 0.$$
   > [!tip] In plain words
   > The complex forms when E meets S, and disappears by falling apart or by making product. Setting the change to zero says that gains and losses balance, like a bathtub whose level stays constant because the tap matches the drain.
2. Free enzyme is not measured; total enzyme is: $[\mathrm{E}] = [\mathrm{E}]_T - [\mathrm{ES}]$. Substitute:
$$k_1([\mathrm{E}]_T - [\mathrm{ES}])[\mathrm{S}] = (k_{-1} + k_{cat})[\mathrm{ES}].$$
   > [!tip] In plain words
   > This is the same balance, gains on the left and losses on the right, with one unknown fewer. The free enzyme has been replaced by the total minus the busy part, so $[\mathrm{ES}]$ is the only concentration left to find.
3. Divide by $k_1$ and name the ratio of rate constants $K_M = (k_{-1} + k_{cat})/k_1$:
$$([\mathrm{E}]_T - [\mathrm{ES}])[\mathrm{S}] = K_M[\mathrm{ES}] \;\Rightarrow\; [\mathrm{ES}] = \frac{[\mathrm{E}]_T[\mathrm{S}]}{K_M + [\mathrm{S}]}.$$
   > [!tip] In plain words
   > The unknown, $[\mathrm{ES}]$, appears on both sides. Gather its terms on one side and divide by what multiplies it. The result is the total enzyme times the busy fraction: with $K_M = 2$ and $[\mathrm{S}] = 6$, three quarters of the enzyme is busy.
4. Product forms from ES only: $v_0 = k_{cat}[\mathrm{ES}]$, hence
$$v_0 = \frac{k_{cat}[\mathrm{E}]_T[\mathrm{S}]}{K_M + [\mathrm{S}]} = \frac{V_{max}[\mathrm{S}]}{K_M + [\mathrm{S}]}.$$
   > [!tip] In plain words
   > The speed is the number of busy enzymes times the pace of each. $V_{max}$ is a short name for the speed if every enzyme were busy. So if 40 % of the enzyme is busy, the speed is 40 % of $V_{max}$.

Step 3 also says that the fraction of occupied sites is $[\mathrm{ES}]/[\mathrm{E}]_T = [\mathrm{S}]/(K_M + [\mathrm{S}])$: the same hyperbola as a binding curve ([[Ligand Binding]]), with $K_M$ in place of $K_d$.

> [!info] History
> Michaelis and Menten (1913) studied invertase, which hydrolyzes sucrose. They measured initial rates to avoid product inhibition and assumed that binding is at **equilibrium**, with the rate proportional to the complex.[^michaelis] Their $K_M$ was therefore a dissociation constant, $k_{-1}/k_1$. Briggs and Haldane (1925) replaced equilibrium by a **steady state** of the intermediate, which gives the general $K_M$ above.[^briggs] A 2011 reanalysis showed that Michaelis and Menten also fitted whole time courses, and that the constant they fitted globally was $V_{max}/K_M$.[^michaelis]

### Reading the curve

![[michaelis-menten-saturation-curve.svg]]

- **$[S] \ll K_M$**: $v_0 \approx (k_{cat}/K_M)[\mathrm{E}]_T[\mathrm{S}]$, first order in substrate; most sites are empty.
- **$[S] = K_M$**: $v_0 = V_{max}/2$, half the sites are occupied.[^berg]
- **$[S] \gg K_M$**: $v_0 \to V_{max}$, zero order in substrate; the enzyme is saturated ([[Rate Law]]). Reaching 90 % of $V_{max}$ takes $[S] = 9K_M$ (Exercise 1): saturation is slow.

### What the parameters mean

| Parameter | Units | Meaning | Depends on $[E]_T$? |
|---|---|---|---|
| $V_{max}$ | concentration / time | rate with every site occupied | yes, $V_{max} = k_{cat}[E]_T$ |
| $k_{cat}$ | s⁻¹ | turnover number: substrate converted per site per second at saturation | no |
| $K_M$ | concentration | substrate concentration at half-maximal rate | no |
| $k_{cat}/K_M$ | M⁻¹ s⁻¹ | second-order rate constant of E + S → E + P at low $[S]$ | no |

- **$K_M$ is not simply affinity.** $K_M = k_{-1}/k_1 + k_{cat}/k_1 = K_d + k_{cat}/k_1$, so $K_M \ge K_d$; it equals the dissociation constant of ES only when $k_{cat} \ll k_{-1}$.[^berg] $K_M$ values of most enzymes lie between $10^{-1}$ and $10^{-7}$ M.[^berg]
- **$k_{cat}$ spans six orders of magnitude**, from about 0.5 s⁻¹ (lysozyme) to 600,000 s⁻¹ (carbonic anhydrase).[^berg]
- **$k_{cat}/K_M$ measures catalytic efficiency.** It cannot exceed the rate at which E and S meet by diffusion, about $10^8$ to $10^9$ M⁻¹ s⁻¹; enzymes that approach it, such as triose phosphate isomerase, have reached kinetic perfection: every encounter is productive.[^berg]
- **Not every enzyme is hyperbolic.** Allosteric enzymes with several interacting sites give sigmoidal curves ([[Cooperativity]], [[Allosteric Regulation]]).[^berg]

## Advanced (L3)

**When the steady state holds.** The derivation needs a short transient during which ES builds up, then a long phase where [ES] follows [S] slowly. This separation of time scales holds when enzyme is scarce relative to substrate; when $[E]_T$ is comparable to $[S]_0 + K_M$, the formula fails (Exercise 3). The general method, which also produces Hill-type input functions, is the [[Quasi-Steady-State Approximation]].

**Progress curves.** Instead of initial rates, one can fit the whole time course. Writing $-d[S]/dt = V_{max}[S]/(K_M + [S])$, separating variables and integrating from $[S]_0$ at $t = 0$ gives the integrated Michaelis-Menten equation

$$K_M \ln\frac{[S]_0}{[S]} + ([S]_0 - [S]) = V_{max}\,t,$$

valid only without product inhibition or enzyme inactivation, which Michaelis and Menten had to model for invertase.[^michaelis]

> [!tip] In plain words
> This gives the time needed for the substrate to fall from $[S]_0$ to $[S]$. The ln term counts most when substrate is scarce, the difference when it is plentiful. With $K_M$ and $V_{max}$ both 1, falling from 10 to 1 takes 2.3 plus 9.

**Competing substrates.** When two substrates A and B share one enzyme, each rate is $v_X = (k_{cat}/K_M)_X\,[\mathrm{E}][\mathrm{X}]$ with the same free enzyme [E], so $v_A/v_B = (k_{cat}/K_M)_A[\mathrm{A}]\,/\,(k_{cat}/K_M)_B[\mathrm{B}]$ at any substrate level. Specificity is decided by $k_{cat}/K_M$, not by $k_{cat}$ or $K_M$ alone (Exercise 4).

**From test tube to model.** In a [[Biochemical Kinetic Model]] each enzymatic step contributes a term $V_{max}[S]/(K_M + [S])$ to an ODE, and gene-regulation models use the same saturating form for transcription-factor input.[^8591] Parameters measured in vitro, at one temperature and pH, are often all a modeler has: treat them as order-of-magnitude priors, not as truths about the cell.

## Mathematical representation

**Full mass-action system.** With $s = [\mathrm{S}]$, $c = [\mathrm{ES}]$, $p = [\mathrm{P}]$ and $e = [\mathrm{E}]_T - c$:

$$\frac{ds}{dt} = -k_1 e s + k_{-1} c, \qquad \frac{dc}{dt} = k_1 e s - (k_{-1} + k_{cat})c, \qquad \frac{dp}{dt} = k_{cat} c.$$

> [!tip] In plain words
> Three balance sheets, one per substance; each d/dt says how fast that substance changes. Substrate is taken by binding and returned when the complex falls apart, the complex gains and loses, and product only builds up. A computer can follow all three step by step.

The Michaelis-Menten equation is the reduced model obtained by setting $dc/dt = 0$.

**Lineweaver-Burk (double-reciprocal) form.** Inverting the rate law gives a straight line in $1/[S]$:[^berg]

$$\frac{1}{v_0} = \frac{K_M}{V_{max}}\cdot\frac{1}{[S]} + \frac{1}{V_{max}}.$$

> [!tip] In plain words
> Plot 1 over the speed against 1 over the substrate concentration, and the curve becomes a straight line. It meets the vertical axis at 1 over $V_{max}$, and its slope is $K_M$ over $V_{max}$, so a ruler gives both constants.

**Least squares.** Given $n$ measurements $(s_i, v_i)$, the fit minimizes $\mathrm{SSE}(V_{max}, K_M) = \sum_i \big(v_i - V_{max}s_i/(K_M + s_i)\big)^2$, the maximum-likelihood criterion if errors are independent, Gaussian and of equal variance ([[Maximum Likelihood Estimation]]). For fixed $K_M$ the model is linear in $V_{max}$, with $f_i = s_i/(K_M + s_i)$:

$$\hat V_{max}(K_M) = \frac{\sum_i f_i v_i}{\sum_i f_i^2},$$

which reduces the fit to a one-dimensional search over $K_M$.

> [!tip] In plain words
> Each measurement gives its own estimate of the top speed: the speed divided by $f_i$, the busy fraction expected at that point. The result is a weighted average of these estimates, in which the points closest to saturation count most.

**Why the reciprocal plot misleads.** If $v$ has error $\sigma$, the delta method gives $\operatorname{sd}(1/v) \approx \sigma/v^2$. The slowest rates, measured at the lowest $[S]$, have the largest $1/v$ and the most inflated errors, and they sit at the far right of the plot, where they set the slope. Ordinary least squares on $1/v$ treats them as equally reliable: the estimates are biased and unstable.

## Computational representation

Fit by hand first: closed-form $V_{max}$ for each $K_M$, golden-section search on $\log K_M$ (no derivatives, works for any unimodal one-dimensional function).

```python
import math

S = [2.5, 5, 10, 20, 40, 80, 160, 320]              # µM (invented data)
v = [5.4, 12.1, 19.5, 32.7, 48.1, 66.2, 82.2, 89.7]  # µM/min

def mm_rate(s, vmax, km):
    return vmax * s / (km + s)

def best_vmax(km, S, v):
    """For a fixed K_M the model is linear in V_max: least-squares V_max in closed form."""
    f = [s / (km + s) for s in S]
    return sum(fi * vi for fi, vi in zip(f, v)) / sum(fi * fi for fi in f)

def sse(km, S, v):
    vmax = best_vmax(km, S, v)
    return sum((vi - mm_rate(s, vmax, km)) ** 2 for s, vi in zip(S, v))

def fit_mm(S, v, tol=1e-10):
    """Least-squares fit of v = Vmax S/(KM+S): golden-section search on log KM."""
    lo, hi = math.log(min(S) / 100), math.log(max(S) * 100)
    g = (math.sqrt(5) - 1) / 2
    a, b = hi - g * (hi - lo), lo + g * (hi - lo)
    fa, fb = sse(math.exp(a), S, v), sse(math.exp(b), S, v)
    while hi - lo > tol:
        if fa < fb:
            hi, b, fb = b, a, fa
            a = hi - g * (hi - lo)
            fa = sse(math.exp(a), S, v)
        else:
            lo, a, fa = a, b, fb
            b = lo + g * (hi - lo)
            fb = sse(math.exp(b), S, v)
    km = math.exp((lo + hi) / 2)
    return best_vmax(km, S, v), km, sse(km, S, v)

def fit_lineweaver_burk(S, v):
    """Ordinary least squares of 1/v on 1/S: intercept 1/Vmax, slope KM/Vmax."""
    x, y = [1 / s for s in S], [1 / vi for vi in v]
    n, mx, my = len(x), sum(x) / len(x), sum(y) / len(y)
    slope = sum((xi - mx) * (yi - my) for xi, yi in zip(x, y)) / sum((xi - mx) ** 2 for xi in x)
    intercept = my - slope * mx
    return 1 / intercept, slope / intercept

vmax, km, rss = fit_mm(S, v)
print(f"nonlinear fit:    Vmax = {vmax:.1f} µM/min, KM = {km:.1f} µM, SSE = {rss:.2f}")
vmax_lb, km_lb = fit_lineweaver_burk(S, v)
print(f"Lineweaver-Burk:  Vmax = {vmax_lb:.1f} µM/min, KM = {km_lb:.1f} µM")

# one low-substrate point off by 1 µM/min
v_bad = [4.4] + v[1:]
print("perturbed, nonlinear: Vmax = {:.1f}, KM = {:.1f}".format(*fit_mm(S, v_bad)[:2]))
print("perturbed, L-B:       Vmax = {:.1f}, KM = {:.1f}".format(*fit_lineweaver_burk(S, v_bad)))
```

```text
nonlinear fit:    Vmax = 102.6 µM/min, KM = 43.2 µM, SSE = 6.43
Lineweaver-Burk:  Vmax = 118.1 µM/min, KM = 50.6 µM
perturbed, nonlinear: Vmax = 102.7, KM = 43.4
perturbed, L-B:       Vmax = 231.1, KM = 120.8
```

The data were simulated from $V_{max} = 100$ µM/min and $K_M = 40$ µM with Gaussian noise (sd 2 µM/min). The nonlinear fit recovers them; the reciprocal fit is off by 18 % already, and an error of 1 µM/min on the slowest point more than doubles its $V_{max}$ while the nonlinear fit barely moves. Use the double-reciprocal plot to **look** at data (and at inhibition patterns), never to **estimate**.

With SciPy, `curve_fit` runs Levenberg-Marquardt ([[Nonlinear Least Squares]]) and returns approximate standard errors from the curvature of the SSE:

```python
import numpy as np
from scipy.optimize import curve_fit

popt, pcov = curve_fit(mm_rate, np.array(S), np.array(v), p0=[max(v), np.median(S)])
perr = np.sqrt(np.diag(pcov))
print(f"Vmax = {popt[0]:.1f} ± {perr[0]:.1f} µM/min, KM = {popt[1]:.1f} ± {perr[1]:.1f} µM")
```

```text
Vmax = 102.6 ± 1.3 µM/min, KM = 43.2 ± 1.6 µM
```

Starting values matter for nonlinear fits: the largest rate for $V_{max}$ and a mid-range $[S]$ for $K_M$ are safe guesses. Design matters too: concentrations should bracket $K_M$ (about $0.2K_M$ to $5K_M$ or wider), spaced geometrically.

## Worked example

> [!example] From a fit to kinetic constants (invented numbers)
> An assay uses $[E]_T = 2$ nM enzyme; a fit gives $V_{max} = 1.2$ µM s⁻¹ and $K_M = 30$ µM.
> 1. **Turnover number**: $k_{cat} = V_{max}/[E]_T = 1.2 \times 10^{-6} / 2 \times 10^{-9} = 600$ s⁻¹.
> 2. **Specificity constant**: $k_{cat}/K_M = 600 / 30 \times 10^{-6} = 2 \times 10^{7}$ M⁻¹ s⁻¹, within a factor of 5 to 50 of the diffusion limit: an efficient enzyme.
> 3. **Rate at 10 µM substrate**: $v_0 = 1.2 \times 10/(30 + 10) = 0.30$ µM s⁻¹; a quarter of the sites are occupied.
> 4. **Check the assumptions**: 2 nM enzyme against micromolar substrate, so enzyme does not deplete substrate; 0.3 µM s⁻¹ consumes 10 % of 10 µM in about 3 s, so the "initial rate" must be measured within the first seconds.

## Common misconceptions

> [!warning] "$K_M$ is the dissociation constant of the substrate"
> Only when $k_{cat} \ll k_{-1}$. In general $K_M = K_d + k_{cat}/k_1$; a fast enzyme can have a $K_M$ much larger than its $K_d$.[^berg]

> [!warning] "The Lineweaver-Burk plot is how you get $K_M$ and $V_{max}$"
> It is a useful picture, but a poor estimator: reciprocals inflate the errors of the slowest rates. Fit the hyperbola directly by nonlinear least squares.

> [!warning] "The enzyme with the higher $k_{cat}$ (or lower $K_M$) is the better catalyst"
> At substrate concentrations below $K_M$, which is where specificity between competing substrates is decided, the relevant constant is $k_{cat}/K_M$.

## Exercises

> [!question] Exercise 1 (L2)
> Compute $v_0/V_{max}$ at $[S] = K_M/10$, $K_M$ and $10K_M$. Then find the substrate concentration needed for 90 % of $V_{max}$.

> [!success]- Solution
> $v_0/V_{max} = x/(1 + x)$ with $x = [S]/K_M$: 0.091, 0.5 and 0.909. Solving $f = x/(1 + x)$ gives $x = f/(1 - f)$; for $f = 0.9$, $[S] = 9K_M$ (and $99K_M$ for 99 %). Doubling $[S]$ near saturation barely changes the rate: this is why the zero-order regime buffers flux against substrate fluctuations.

> [!question] Exercise 2 (L2)
> A wild-type enzyme has $k_{cat} = 100$ s⁻¹ and $K_M = 50$ µM; a variant has the same $k_{cat}$ and $K_M = 500$ µM. Compare their rates (per enzyme) at 5 µM and at 5 mM substrate.

> [!success]- Solution
> $v/[E]_T = k_{cat}[S]/(K_M + [S])$. At 5 µM: wild type $100 \times 5/55 = 9.09$ s⁻¹, variant $100 \times 5/505 = 0.99$ s⁻¹, a 9.2-fold loss. At 5 mM: $100 \times 5000/5050 = 99.0$ s⁻¹ versus $100 \times 5000/5500 = 90.9$ s⁻¹, only 1.09-fold. The same mutation is serious or nearly silent depending on the physiological substrate concentration; $k_{cat}/K_M$ (tenfold lower) predicts the low-substrate effect.

> [!question] Exercise 3 (L3, Python)
> Integrate the full mass-action system (Euler steps) with $k_1 = 1$ µM⁻¹ s⁻¹, $k_{-1} = k_{cat} = 1$ s⁻¹ (so $K_M = 2$ µM), $[S]_0 = 10$ µM, for $[E]_T = 0.01$ µM and $[E]_T = 5$ µM. Compare [ES] with its steady-state value $[E]_T[S]/(K_M + [S])$ at $t = 1$ and 5 s.

> [!success]- Solution
> ```python
> def simulate(E0, S0, k1, km1, k2, t_end, dt):
>     """Euler integration of E + S <-> ES -> E + P. Returns list of (t, S, ES, P)."""
>     s, es, p, t, out = S0, 0.0, 0.0, 0.0, []
>     while t <= t_end + 1e-12:
>         out.append((t, s, es, p))
>         e = E0 - es
>         bind, unbind, cat = k1 * e * s, km1 * es, k2 * es
>         s += dt * (unbind - bind)
>         es += dt * (bind - unbind - cat)
>         p += dt * cat
>         t += dt
>     return out
>
> k1, km1, k2 = 1.0, 1.0, 1.0          # µM^-1 s^-1, s^-1, s^-1  ->  KM = 2 µM
> KM = (km1 + k2) / k1
> for E0 in (0.01, 5.0):
>     traj = simulate(E0, 10.0, k1, km1, k2, t_end=20.0, dt=1e-4)
>     for t_check in (1.0, 5.0):
>         i = round(t_check / 1e-4)
>         t, s, es, p = traj[i]
>         es_qss = E0 * s / (KM + s)
>         print(f"E0={E0:5.2f} t={t:4.1f}  ES={es:.4f}  ES_steady-state={es_qss:.4f}  ratio={es/es_qss:.3f}")
> ```
> ```text
> E0= 0.01 t= 1.0  ES=0.0083  ES_steady-state=0.0083  ratio=1.000
> E0= 0.01 t= 5.0  ES=0.0083  ES_steady-state=0.0083  ratio=1.000
> E0= 5.00 t= 1.0  ES=3.2985  ES_steady-state=3.1645  ratio=1.042
> E0= 5.00 t= 5.0  ES=0.3364  ES_steady-state=0.2114  ratio=1.591
> ```
> With scarce enzyme the steady state is exact to the printed precision; with enzyme comparable to substrate the complex lags behind the falling substrate and the formula is off by 59 % at 5 s. Rule: check $[E]_T \ll [S]_0 + K_M$ before using the reduced model ([[Quasi-Steady-State Approximation]]).

> [!question] Exercise 4 (L3)
> Substrate A: $k_{cat} = 100$ s⁻¹, $K_M = 1$ mM. Substrate B: $k_{cat} = 10$ s⁻¹, $K_M = 10$ µM. Both compete for one enzyme at equal concentrations. Derive the ratio of their rates and compute it.

> [!success]- Solution
> With both present, $v_A = k_{cat,A}[\mathrm{EA}]$ and, from the steady state of EA, $[\mathrm{EA}] = [\mathrm{E}][\mathrm{A}]/K_{M,A}$ (same for B, with the same free [E]). So $v_A/v_B = (k_{cat}/K_M)_A[\mathrm{A}] / (k_{cat}/K_M)_B[\mathrm{B}]$. Here $(k_{cat}/K_M)_A = 10^5$ and $(k_{cat}/K_M)_B = 10^6$ M⁻¹ s⁻¹, so $v_A/v_B = 0.1$: B wins tenfold despite its tenfold lower $k_{cat}$.

## Mastery checklist

- [ ] 1 Recognized: I can write the Michaelis-Menten equation and say what $V_{max}$, $K_M$, $k_{cat}$ and $k_{cat}/K_M$ mean.
- [ ] 2 Understood: I can derive the equation from the steady-state assumption, state its three assumptions, and explain why $K_M$ is not in general a dissociation constant.
- [ ] 3 Practiced: I can fit $V_{max}$ and $K_M$ by nonlinear least squares by hand and with SciPy, and show why the Lineweaver-Burk fit is biased.
- [ ] 4 Applied: I fitted real enzyme rate data (a published table or a course problem set) and reported $k_{cat}$, $K_M$ and $k_{cat}/K_M$ with uncertainties.
- [ ] 5 Explained: I can teach when the steady-state approximation fails, why $k_{cat}/K_M$ decides specificity, and how in-vitro constants enter kinetic models.

## References

[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of enzyme kinetics (the Michaelis-Menten model and its steady-state derivation, $K_M = (k_{-1} + k_2)/k_1$ and its meaning, range of $K_M$ values, $V_{max} = k_2[E]_T$, turnover numbers from lysozyme to carbonic anhydrase, $k_{cat}/K_M$ and the diffusion limit, kinetic perfection of triose phosphate isomerase, the double-reciprocal plot, sigmoidal kinetics of allosteric enzymes).
[^lehninger]: [[Lehninger Principles of Biochemistry (Nelson)]], 8th ed. (2021), treatment of enzyme kinetics (initial rates, the steady-state assumption, $k_{cat}$ and the specificity constant) (chapter number not verified).
[^michaelis]: [[Michaelis 1913 - Die Kinetik der Invertinwirkung]], *Biochemische Zeitschrift* 49:333-369, read in the translation and reanalysis by Johnson and Goody, *Biochemistry* 50:8264-8269 (2011).
[^briggs]: [[Briggs 1925 - A Note on the Kinetics of Enzyme Action]], *Biochemical Journal* 19(2):338-339.
[^8591]: [[MIT 8.591J - Systems Biology]], lecture "Input Function, Michaelis-Menten Kinetics, and Cooperativity".
