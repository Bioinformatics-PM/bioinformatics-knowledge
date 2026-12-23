---
aliases:
  - Steady-State Hypothesis
  - Steady-State Assumption
  - Bodenstein Approximation
  - Approximation de l'état stationnaire
tags:
  - type/concept
  - domain/chemistry
  - domain/mathematics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Reaction Kinetics]]"
  - "[[Rate Law]]"
  - "[[Catalysis]]"
  - "[[Derivative]]"
  - "[[Chemical Equilibrium]]"
related:
  - "[[Michaelis-Menten Kinetics]]"
  - "[[Quasi-Steady-State Approximation]]"
  - "[[Biochemical Kinetic Model]]"
  - "[[Ordinary Differential Equation]]"
  - "[[Stiff Differential Equation]]"
  - "[[Nonequilibrium Steady State]]"
  - "[[Transition State Theory]]"
  - "[[Enzyme]]"
  - "[[Systems Biology]]"
projects: []
sources:
  - "[[Chemistry 2e (OpenStax)]]"
  - "[[Briggs 1925 - A Note on the Kinetics of Enzyme Action]]"
  - "[[Michaelis 1913 - Die Kinetik der Invertinwirkung]]"
  - "[[Biochemistry (Berg)]]"
  - "[[Mathematical Biology (Murray)]]"
  - "[[Schwanhäusser 2011 - Global Quantification of Mammalian Gene Expression Control]]"
---

# Steady-State Approximation

> [!abstract]
> When a reaction passes through a short-lived intermediate, its concentration quickly settles at the level where it is made as fast as it is consumed; setting its rate of change to zero turns a system of differential equations into algebra and yields the rate law of the whole mechanism.

## Definition

A **reaction mechanism** is a sequence of elementary steps; an **intermediate** is a species formed in one step and consumed in a later one, so it does not appear in the overall equation.[^chem12] The **steady-state approximation** (SSA) assumes that, after a brief initial transient, the concentration of each reactive intermediate I changes so slowly compared with its rates of formation and consumption that

$$\frac{d[\mathrm{I}]}{dt} \approx 0.$$

> [!tip] In plain words
> The left side is how fast the amount of intermediate changes. Close to zero does not mean that nothing happens: the intermediate is made and used up at almost the same rate, like a sink with the tap running and the drain open.

The resulting algebraic equation gives [I] in terms of reactants, and substituting it into the rate of product formation gives the rate law of the mechanism. Briggs and Haldane applied it to an enzyme-substrate complex in 1925, the derivation of [[Michaelis-Menten Kinetics]] used today.[^briggs]

## Why it matters

- **Most rate laws of biochemistry are reduced models.** The Michaelis-Menten equation, inhibition laws and many terms in [[Systems Biology]] models are steady-state reductions of elementary mass-action mechanisms ([[Biochemical Kinetic Model]]). Knowing the reduction tells you when the reduced law fails.
- **Fewer, different parameters.** A reduced rate law depends on combinations of rate constants ($K_M$, $V_{max}$), not on each constant. Rate data fitted with it can only identify those combinations, which matters when parameters are estimated from data.
- **Time-scale separation in simulation.** Fast intermediates make the full equations [[Stiff Differential Equation|stiff]]: a solver must resolve milliseconds over a run of minutes. The reduced model removes the fast scale (Computational representation).
- **A template for model reduction.** The same move, a fast variable slaved to slow ones, reduces gene-expression and signaling models; the [[Quasi-Steady-State Approximation]] states it in general.

## Core (L2)

**The recipe.**

1. Write the elementary steps and their mass-action rates ([[Rate Law]]).
2. For each intermediate, write $d[\mathrm{I}]/dt$ = formation − consumption, and set it to 0.
3. Add conservation laws (for example, total enzyme = free + bound).
4. Solve the algebraic equations for the intermediates.
5. Substitute into the rate of product formation.
6. Check the limits: each should reproduce a simpler, known case.

**Two consecutive steps.** For $\mathrm{A} \xrightarrow{k_1} \mathrm{I} \xrightarrow{k_2} \mathrm{P}$, the exact solution (from [A] $= [\mathrm{A}]_0 e^{-k_1 t}$ and $d[\mathrm{I}]/dt = k_1[\mathrm{A}] - k_2[\mathrm{I}]$) is

$$[\mathrm{I}](t) = [\mathrm{A}]_0\,\frac{k_1}{k_2 - k_1}\left(e^{-k_1 t} - e^{-k_2 t}\right).$$

> [!tip] In plain words
> The amount of I is a difference between two fading curves, both starting at 1, so it starts at zero. It rises while A supplies it, reaches a peak, then dies away as the supply runs out. A faster second step keeps the peak low.

The SSA gives $k_1[\mathrm{A}] = k_2[\mathrm{I}]$, so $[\mathrm{I}]_{ss} = k_1[\mathrm{A}]/k_2$ and $d[\mathrm{P}]/dt = k_1[\mathrm{A}]$: the product forms at the rate of the first step. Dividing the two expressions, $[\mathrm{I}]/[\mathrm{I}]_{ss} = \frac{k_2}{k_2 - k_1}\big(1 - e^{-(k_2 - k_1)t}\big)$: after a transient of a few $1/k_2$, the ratio settles at $1 + k_1/(k_2 - k_1)$. The approximation needs $k_2 \gg k_1$, an intermediate destroyed much faster than it is made, hence present at low concentration.

![[steady-state-intermediate-transient.svg]]

**A reversible first step.** For $\mathrm{A} + \mathrm{B} \underset{k_{-1}}{\overset{k_1}{\rightleftharpoons}} \mathrm{I} \xrightarrow{k_2} \mathrm{P}$, setting $k_1[\mathrm{A}][\mathrm{B}] - (k_{-1} + k_2)[\mathrm{I}] = 0$ gives

$$v = k_2[\mathrm{I}] = \frac{k_1 k_2}{k_{-1} + k_2}\,[\mathrm{A}][\mathrm{B}].$$

> [!tip] In plain words
> I forms at a rate set by $k_1$, then either falls back or goes on to P. The fraction contains the share that goes on, $k_2$ over the sum: with $k_2 = 1$ and $k_{-1} = 9$, one in ten. The rest returns to A and B.

Its two limits are the shortcuts taught in general chemistry:[^chem12]

| Limit | Rate law | Name |
|---|---|---|
| $k_2 \gg k_{-1}$ | $v = k_1[\mathrm{A}][\mathrm{B}]$ | first step rate-determining: every I goes on to P |
| $k_{-1} \gg k_2$ | $v = \dfrac{k_1}{k_{-1}}\,k_2[\mathrm{A}][\mathrm{B}] = K\,k_2[\mathrm{A}][\mathrm{B}]$ | pre-equilibrium: I is in equilibrium with A + B ($K = k_1/k_{-1}$) |

The steady-state law contains both and interpolates between them, so it is the safer default.

**Bio: enzymes.** Apply the recipe to $\mathrm{E} + \mathrm{S} \rightleftharpoons \mathrm{ES} \to \mathrm{E} + \mathrm{P}$ with total enzyme $[\mathrm{E}]_T = [\mathrm{E}] + [\mathrm{ES}]$; the algebra is laid out step by step in [[Michaelis-Menten Kinetics#Steady-state derivation]]. The result is the case above with free enzyme playing B:

$$v_0 = \frac{k_{cat}[\mathrm{E}]_T[\mathrm{S}]}{K_M + [\mathrm{S}]}, \qquad K_M = \frac{k_{-1} + k_{cat}}{k_1}.$$

> [!tip] In plain words
> The speed is the total enzyme, times its pace $k_{cat}$, times the share that is busy. $K_M$ compares the ways out of the complex (top) with the way in (bottom): the larger it is, the more substrate it takes to keep the enzyme busy.

Michaelis and Menten (1913) had instead assumed that ES is in rapid equilibrium with E and S;[^mm1913] Briggs and Haldane (1925) replaced this with the steady state of the complex.[^briggs][^berg] The two agree when $k_{cat} \ll k_{-1}$, the pre-equilibrium limit, where $K_M$ reduces to the dissociation constant $K_S = k_{-1}/k_1$. In general $K_M = K_S + k_{cat}/k_1 \geq K_S$: reading $K_M$ as an affinity is only safe in that limit.

## Advanced (L3)

**Why it works: separated time scales.** In the enzyme mechanism, [ES] relaxes toward its steady value at rate $k_1([\mathrm{S}] + K_M)$, so on a time $t_c \approx 1/\big(k_1([\mathrm{S}]_0 + K_M)\big)$. Substrate is consumed on a time $t_s \approx ([\mathrm{S}]_0 + K_M)/(k_{cat}[\mathrm{E}]_T)$, the substrate pool divided by the initial rate. Their ratio is

$$\frac{t_c}{t_s} = \frac{k_{cat}[\mathrm{E}]_T}{k_1([\mathrm{S}]_0 + K_M)^2} \leq \frac{[\mathrm{E}]_T}{[\mathrm{S}]_0 + K_M},$$

using $k_{cat} \leq k_1 K_M$ (from the definition of $K_M$). The SSA is accurate when $[\mathrm{E}]_T \ll [\mathrm{S}]_0 + K_M$: enzyme scarce compared with the substrate, or at least with $K_M$. Murray treats the same problem as a singular perturbation in the small parameter $\varepsilon = e_0/s_0$, initial enzyme over initial substrate, with a fast inner solution (the transient) matched to a slow outer one (the steady state).[^murray] The numerical test below shows the reduction failing when the criterion is violated.

> [!tip] In plain words
> Two clocks are compared: how long the complex takes to settle, and how long the substrate lasts. If the first is much shorter, the approximation is good. With 1 of enzyme for 100 of $[\mathrm{S}]_0 + K_M$, the ratio is at most 1 %.

**Steady state is not equilibrium.** At equilibrium every step has zero net flux ([[Chemical Equilibrium]]). In a steady state the intermediate's concentration is constant **because** a nonzero net flux passes through it, in from A and out to P. Living cells are full of such states ([[Nonequilibrium Steady State]]).

**Bio: gene expression.** A minimal model of one gene is $d m/dt = \alpha - \delta_m m$ for mRNA and $dp/dt = \beta m - \delta_p p$ for protein. Setting $dm/dt = 0$ gives $m = \alpha/\delta_m$ and a one-variable protein model. It is justified only if mRNA turns over much faster than protein. In mouse NIH3T3 cells the median half-lives are about 9 h for mRNA and 46 h for protein,[^schwan] a separation of only about 5: the reduced model overestimates early protein accumulation severalfold (Exercise 5). Reductions of network models must be checked against these numbers, gene by gene, rather than assumed ([[Quasi-Steady-State Approximation]]).

## Mathematical representation

A model with slow variables $\mathbf{x}$ and fast variables $\mathbf{y}$ (the intermediates):

$$\frac{d\mathbf{x}}{dt} = \mathbf{f}(\mathbf{x}, \mathbf{y}), \qquad \frac{d\mathbf{y}}{dt} = \mathbf{g}(\mathbf{x}, \mathbf{y}),$$

where $\mathbf{y}$ relaxes much faster than $\mathbf{x}$ changes. The SSA solves $\mathbf{g}(\mathbf{x}, \mathbf{y}) = \mathbf{0}$ for $\mathbf{y} = \mathbf{h}(\mathbf{x})$ (the slow manifold) and keeps the reduced system $d\mathbf{x}/dt = \mathbf{f}(\mathbf{x}, \mathbf{h}(\mathbf{x}))$: fewer variables, no fast time scale.

> [!tip] In plain words
> Slow quantities $\mathbf{x}$ and fast ones $\mathbf{y}$ each change at a speed that depends on both. Picture a person walking a lively dog: wherever the person is, the dog quickly settles into place around them, so following the person is enough to describe both.

| Mechanism | Steady-state rate law |
|---|---|
| A → I → P | $v = k_1[\mathrm{A}]$ |
| A + B ⇌ I → P | $v = \dfrac{k_1k_2}{k_{-1} + k_2}[\mathrm{A}][\mathrm{B}]$ |
| E + S ⇌ ES → E + P | $v = \dfrac{k_{cat}[\mathrm{E}]_T[\mathrm{S}]}{K_M + [\mathrm{S}]}$, $K_M = \dfrac{k_{-1} + k_{cat}}{k_1}$ |

Validity (enzyme case): $[\mathrm{E}]_T / ([\mathrm{S}]_0 + K_M) \ll 1$.

## Computational representation

Integrate the full mass-action mechanism and the reduced Michaelis-Menten model, and compare the product formed. The full model is stiff, so the integrator must cope with millisecond and minute time scales at once (`LSODA`). Rate constants are toy values in µM and s.

```python
import numpy as np
from scipy.integrate import solve_ivp

k1, km1, k2 = 1.0, 100.0, 10.0      # uM^-1 s^-1, s^-1, s^-1 (toy values)
KM = (km1 + k2) / k1                 # 110 uM
S0 = 500.0                           # uM


def mass_action(t, y, E0):
    """Full mechanism E + S <-> ES -> E + P; free enzyme from conservation."""
    S, ES, P = y
    net_binding = k1 * (E0 - ES) * S - km1 * ES
    return [-net_binding, net_binding - k2 * ES, k2 * ES]


def steady_state(t, y, E0):
    """Reduced model: d[ES]/dt = 0 gives the Michaelis-Menten rate."""
    return [-k2 * E0 * y[0] / (KM + y[0])]


t = np.linspace(0, 40, 401)
for E0 in (1.0, 250.0):
    full = solve_ivp(mass_action, (0, 40), [S0, 0, 0], args=(E0,), method="LSODA",
                     t_eval=t, rtol=1e-8, atol=1e-10)
    red = solve_ivp(steady_state, (0, 40), [S0], args=(E0,), method="LSODA",
                    t_eval=t, rtol=1e-8, atol=1e-10)
    err = np.max(np.abs(full.y[2] - (S0 - red.y[0]))) / S0
    print(f"E0 = {E0:5} uM, E0/(S0 + KM) = {E0 / (S0 + KM):.3f}, max error in [P]/S0 = {err:.4f}")
```

```text
E0 =   1.0 uM, E0/(S0 + KM) = 0.002, max error in [P]/S0 = 0.0003
E0 =  250.0 uM, E0/(S0 + KM) = 0.410, max error in [P]/S0 = 0.1420
```

With scarce enzyme the reduction is exact to 0.03 % of the substrate. With enzyme comparable to substrate, up to 14 % of the substrate is misplaced: much of it sits in the complex, which the reduced model ignores.

## Worked example

> [!example] Is the steady state justified for this enzyme assay?
> Toy constants: $k_1 = 10^6$ M⁻¹ s⁻¹, $k_{-1} = 100$ s⁻¹, $k_{cat} = 10$ s⁻¹; $[\mathrm{E}]_T = 1$ µM, $[\mathrm{S}]_0 = 500$ µM.
> 1. $K_M = (100 + 10)/10^6$ M $= 110$ µM, against $K_S = k_{-1}/k_1 = 100$ µM: here rapid equilibrium would be a fair approximation, since $k_{cat} \ll k_{-1}$.
> 2. Initial rate: $v_0 = 10 \times 1 \times 500/(110 + 500) = 8.2$ µM/s.
> 3. Fast time: $t_c = 1/(10^6 \times 610 \times 10^{-6}) = 1.6$ ms, the duration of the pre-steady-state burst.
> 4. Slow time: $t_s = 610/(10 \times 1) = 61$ s.
> 5. Ratio $t_c/t_s = 2.7 \times 10^{-5}$, and $[\mathrm{E}]_T/([\mathrm{S}]_0 + K_M) = 0.002$: the SSA is excellent, and any rate measured after a few milliseconds is a steady-state rate. To see ES form and decay you need rapid-mixing methods on the millisecond scale.

## Common misconceptions

> [!warning] "Steady state means the intermediate's concentration is constant"
> It means its rate of change is **small** compared with its rates of formation and consumption. [I] still decays as the reactants are used up (the figure above), and it is not at steady state during the initial transient.

> [!warning] "Steady state and equilibrium are the same"
> At equilibrium net fluxes vanish; at steady state a constant net flux runs through the intermediate. An enzyme at steady state converts substrate continuously.

> [!warning] "Steady state, pre-equilibrium and rate-determining step are rival methods"
> The last two are limits of the first (Core table). If you are unsure which applies, use the steady state and take limits afterwards.

> [!warning] "A fast intermediate is enough"
> The condition is on the ratio of time scales, which for enzymes reduces to $[\mathrm{E}]_T \ll [\mathrm{S}]_0 + K_M$. Fast binding does not save the approximation when the enzyme sequesters a sizeable share of the substrate (Computational representation, second case).

## Exercises

> [!question] Exercise 1 (L2)
> Derive the steady-state rate law of $\mathrm{A} + \mathrm{B} \rightleftharpoons \mathrm{I} \to \mathrm{P}$ and show that both limits in the Core table follow from it.

> [!success]- Solution
> $d[\mathrm{I}]/dt = k_1[\mathrm{A}][\mathrm{B}] - k_{-1}[\mathrm{I}] - k_2[\mathrm{I}] = 0$ gives $[\mathrm{I}] = k_1[\mathrm{A}][\mathrm{B}]/(k_{-1} + k_2)$ and $v = k_2[\mathrm{I}]$. If $k_2 \gg k_{-1}$, the denominator is $\approx k_2$ and $v = k_1[\mathrm{A}][\mathrm{B}]$. If $k_{-1} \gg k_2$, it is $\approx k_{-1}$ and $v = (k_1/k_{-1})k_2[\mathrm{A}][\mathrm{B}]$.

> [!question] Exercise 2 (L2)
> An enzyme has $k_1 = 10^8$ M⁻¹ s⁻¹, $k_{-1} = 10^3$ s⁻¹ and $k_{cat} = 10^4$ s⁻¹. Compute $K_S$ and $K_M$. Is $K_M$ a good measure of affinity here?

> [!success]- Solution
> $K_S = 10^3/10^8 = 10$ µM; $K_M = (10^3 + 10^4)/10^8 = 110$ µM. Bound substrate goes on to product ten times more often than it dissociates, so $K_M$ is eleven times $K_S$: reading $K_M$ as a dissociation constant would underestimate the affinity elevenfold.

> [!question] Exercise 3 (L3)
> Apply the SSA to $\mathrm{E} + \mathrm{S} \underset{k_{-1}}{\overset{k_1}{\rightleftharpoons}} \mathrm{ES} \xrightarrow{k_2} \mathrm{EP} \xrightarrow{k_3} \mathrm{E} + \mathrm{P}$, with $[\mathrm{E}]_T = [\mathrm{E}] + [\mathrm{ES}] + [\mathrm{EP}]$. Show that the rate keeps the Michaelis-Menten form and give $k_{cat}$ and $K_M$.

> [!success]- Solution
> $d[\mathrm{EP}]/dt = 0$ gives $[\mathrm{EP}] = (k_2/k_3)[\mathrm{ES}]$; $d[\mathrm{ES}]/dt = 0$ gives $[\mathrm{E}] = (k_{-1} + k_2)[\mathrm{ES}]/(k_1[\mathrm{S}])$. Conservation: $[\mathrm{E}]_T = [\mathrm{ES}]\big(\frac{k_{-1} + k_2}{k_1[\mathrm{S}]} + \frac{k_2 + k_3}{k_3}\big)$. With $v = k_3[\mathrm{EP}] = k_2[\mathrm{ES}]$:
> $$v = \frac{k_{cat}[\mathrm{E}]_T[\mathrm{S}]}{K_M + [\mathrm{S}]}, \quad k_{cat} = \frac{k_2k_3}{k_2 + k_3}, \quad K_M = \frac{(k_{-1} + k_2)\,k_3}{k_1(k_2 + k_3)}.$$
> The hyperbola survives, but $k_{cat}$ now mixes two steps and is limited by the slower one: kinetics alone cannot reveal how many intermediates lie behind a Michaelis-Menten curve.

> [!question] Exercise 4 (L3)
> For the constants of the Worked example, what enzyme concentration makes $[\mathrm{E}]_T/([\mathrm{S}]_0 + K_M) = 0.1$? Would you trust the SSA there, given the Computational representation?

> [!success]- Solution
> $[\mathrm{E}]_T = 0.1 \times 610 = 61$ µM. Rerunning the code with `E0 = 61.0` gives a maximum error of 0.0355, that is 3.6 % of the substrate (1.8 % at a ratio of 0.05): the error grows roughly in proportion to the ratio, and it sits in the early phase, when a tenth of the substrate is bound. Acceptable for a rough fit, not for estimating rate constants: integrate the full model instead.

> [!question] Exercise 5 (L3, Python)
> Using the median half-lives of mRNA (9 h) and protein (46 h) in NIH3T3 cells, compare the protein level after switching on transcription at $t = 0$ in the full two-step model and in the model with mRNA at steady state, as a fraction of the final protein level.

> [!success]- Solution
> With $\delta = \ln 2/t_{1/2}$, solving the linear model from $m = p = 0$ gives the two curves below ([[Ordinary Differential Equation]]).
> ```python
> import math
>
> d_m = math.log(2) / 9     # mRNA degradation rate (1/h), median half-life 9 h
> d_p = math.log(2) / 46    # protein degradation rate (1/h), median half-life 46 h
>
>
> def protein_full(t):
>     """p(t)/p_ss after switching on transcription at t = 0, full two-step model."""
>     return 1 - (d_m * math.exp(-d_p * t) - d_p * math.exp(-d_m * t)) / (d_m - d_p)
>
>
> def protein_reduced(t):
>     """Same, with mRNA set to its steady state at once (d[m]/dt = 0)."""
>     return 1 - math.exp(-d_p * t)
>
>
> print(f"d_m / d_p = {d_m / d_p:.1f}")
> for t in (6, 24, 48, 96):
>     f, r = protein_full(t), protein_reduced(t)
>     print(f"t = {t:3} h  full {f:.3f}  reduced {r:.3f}  relative error {(r - f) / f:+.2f}")
> ```
> ```text
> d_m / d_p = 5.1
> t =   6 h  full 0.017  reduced 0.086  relative error +3.95
> t =  24 h  full 0.172  reduced 0.303  relative error +0.76
> t =  48 h  full 0.403  reduced 0.515  relative error +0.28
> t =  96 h  full 0.708  reduced 0.765  relative error +0.08
> ```
> With only a fivefold separation, the reduced model is five times too high at 6 h and still 28 % too high after two days. The steady state of mRNA is a long-time approximation here; for dynamics, keep both variables.

## Mastery checklist

- [ ] 1 Recognized: I can state the SSA as $d[\mathrm{I}]/dt \approx 0$ for an intermediate and name the Michaelis-Menten equation as its classic product.
- [ ] 2 Understood: I can explain the transient, the condition $k_2 \gg k_1$, and why pre-equilibrium and rate-determining step are limits of the steady state.
- [ ] 3 Practiced: I can derive steady-state rate laws for multistep mechanisms and compare full and reduced models numerically.
- [ ] 4 Applied: I checked the time-scale separation before reducing a network or enzyme model built from real parameters.
- [ ] 5 Explained: I can teach the time-scale argument and the validity criterion $[\mathrm{E}]_T \ll [\mathrm{S}]_0 + K_M$, the difference from equilibrium, and the link to the general quasi-steady-state method.

## References

[^chem12]: [[Chemistry 2e (OpenStax)]], ch. 12 "Kinetics" (reaction mechanisms as sequences of elementary steps, intermediates, the rate-determining step and mechanisms with a fast reversible first step).
[^briggs]: [[Briggs 1925 - A Note on the Kinetics of Enzyme Action]], *Biochemical Journal* 19(2):338-339 (steady state of a single enzyme-substrate intermediate).
[^mm1913]: [[Michaelis 1913 - Die Kinetik der Invertinwirkung]], *Biochemische Zeitschrift* 49:333-369 (rate proportional to the enzyme-substrate complex, binding in rapid equilibrium).
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of enzyme kinetics (the Michaelis-Menten model derived with the steady-state assumption; $K_M = (k_{-1} + k_2)/k_1$; $K_M$ equals the dissociation constant of ES when $k_2 \ll k_{-1}$).
[^murray]: [[Mathematical Biology (Murray)]], 3rd ed., Volume I (2002), treatment of enzyme kinetics (Michaelis-Menten kinetics by the quasi-steady-state approximation; nondimensionalization with the small parameter $\varepsilon = e_0/s_0$ and singular perturbation analysis).
[^schwan]: [[Schwanhäusser 2011 - Global Quantification of Mammalian Gene Expression Control]], *Nature* 473:337-342 (mRNA and protein half-lives for more than 5,000 genes in NIH3T3 cells; typical half-lives of about 9 h for mRNAs and 46 h for proteins).
