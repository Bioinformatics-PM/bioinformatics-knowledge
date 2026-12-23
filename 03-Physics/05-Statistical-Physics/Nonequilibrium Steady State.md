---
aliases:
  - NESS
  - Non-Equilibrium Steady State
  - Driven Steady State
  - État stationnaire hors équilibre
tags:
  - type/concept
  - domain/physics
  - domain/biology
  - domain/chemistry
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Detailed Balance]]"
  - "[[Gibbs Free Energy]]"
  - "[[ATP]]"
  - "[[Chemical Potential]]"
  - "[[Markov Chain]]"
  - "[[Reaction Kinetics]]"
related:
  - "[[Molecular Motor]]"
  - "[[Membrane Transport]]"
  - "[[Brownian Ratchet]]"
  - "[[Translation]]"
  - "[[DNA Replication]]"
  - "[[Flux Balance Analysis]]"
  - "[[Stochastic Gene Expression]]"
  - "[[Gillespie Algorithm]]"
  - "[[Continuous-Time Markov Chain]]"
  - "[[Stationary Distribution]]"
  - "[[Langevin Equation]]"
  - "[[Free Energy Landscape]]"
  - "[[Michaelis-Menten Kinetics]]"
projects: []
sources:
  - "[[Hopfield 1974 - Kinetic Proofreading]]"
  - "[[Schnitzer 1997 - Kinesin Hydrolyses One ATP per 8-nm Step]]"
  - "[[Svoboda 1994 - Force and Velocity Measured for Single Kinesin Molecules]]"
  - "[[Biology 2e (OpenStax)]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Orth 2010 - What Is Flux Balance Analysis]]"
  - "[[Gillespie 1977 - Exact Stochastic Simulation of Coupled Chemical Reactions]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
---

# Nonequilibrium Steady State

> [!abstract]
> A nonequilibrium steady state looks still, with constant concentrations and constant populations, yet something flows through it all the time: fuel in, waste out, and a net current turning around a cycle. Living cells, motors and pumps are such states, and they pay for them by dissipating free energy continuously.

## Definition

A **nonequilibrium steady state** (NESS) is a state of an open system whose probability distribution (or whose concentrations) does not change in time, while nonzero net fluxes flow through it, sustained by a constant free-energy input such as a chemical potential difference between reservoirs. Its stationary distribution satisfies global balance but **not** [[Detailed Balance]]: net currents circulate around cycles of states, and entropy is produced at a constant positive rate. An equilibrium state is the special case with zero currents and no driving.

## Why it matters

- **Cells are driven.** A living cell keeps ATP far above its equilibrium concentration, so that hydrolysis releases about 57 kJ/mol instead of the standard 30.5 kJ/mol ([[ATP]]).[^os64] Every process powered by it runs in a steady state away from equilibrium.
- **Motors and pumps are driven cycles.** Kinesin advances one 8 nm step per ATP hydrolyzed;[^schnitzer] the Na⁺-K⁺ pump exports 3 Na⁺ and imports 2 K⁺ per ATP.[^alberts11] Their state diagrams are cycles turned in one direction by the fuel ([[Molecular Motor]], [[Membrane Transport]]).
- **Accuracy costs energy.** Translation and replication reach error rates below what equilibrium binding allows by kinetic proofreading, which works only because a step is driven.[^hopfield]
- **Models must know which they describe.** [[Flux Balance Analysis]] assumes a metabolic steady state, $S\mathbf{v} = 0$, with nonzero fluxes:[^orth] a NESS of the network. Thermodynamic models of binding assume equilibrium, so their Boltzmann weights do not apply to a driven process ([[Partition Function#Thermodynamic models of gene regulation]]). Stochastic simulations of gene expression ([[Gillespie Algorithm]], [[Stochastic Gene Expression]]) reach steady states whose synthesis and degradation are different reactions, not one reaction and its reverse.

## Core (L2)

### Equilibrium versus steady state

A **closed** system relaxes to equilibrium: every reaction balanced by its reverse, no net flow anywhere, nothing to harvest. An **open** system can be held at a steady state by supplying reactants and removing products. Concentrations are constant in both cases; what differs is whether net fluxes run through. A bathtub with the tap open and the drain unplugged keeps a constant level, like one with both closed: only the first has water flowing.

### A driven cycle

Model a motor (or a pump, or an enzyme) as three states visited in order: 0 empty, 1 fuel bound, 2 after the chemical step, back to 0 after the products leave.

```mermaid
graph LR
  S0["0: empty"] -->|"k01 (ATP binds)"| S1["1: ATP bound"]
  S1 -->|"k12 (hydrolysis, step)"| S2["2: ADP·Pi"]
  S2 -->|"k20 (release)"| S0
  S1 -.->|"k10"| S0
  S2 -.->|"k21"| S1
  S0 -.->|"k02"| S2
```

Each elementary step still obeys the local form of detailed balance, $k_{ij}/k_{ji} = e^{-\Delta G_{ij}/k_BT}$, with $\Delta G_{ij}$ the free energy change of that step including the fuel and product concentrations. Around the cycle the step free energies add up to the free energy of one ATP hydrolysis, $\Delta\mu$ (a positive number), so

$$\frac{k_{01}\,k_{12}\,k_{20}}{k_{10}\,k_{21}\,k_{02}} = e^{\Delta\mu/k_BT} \equiv e^{A}.$$

> [!tip] In plain words
> Multiply the rates around the cycle in one direction, and divide by the rates in the other. If the fuel gives no free energy, the ratio is 1 and neither direction wins; the more it gives, the more the forward direction is favored.

$A$ is the **cycle affinity**. If $A = 0$ (ATP at equilibrium with ADP and Pi) the cycle balances and the system is at equilibrium. If $A > 0$, no distribution can balance every edge: at steady state the same net flux $J$ runs through each edge, and the cycle turns $J$ times per second, forward on average (Computational representation). In a cell $A = 57/2.58 \approx 22$ (37 °C), and the ratio of forward to backward cycles, $e^{A}$, is about $4 \times 10^9$: such a cycle is, in practice, irreversible.

### What breaking detailed balance looks like

- **Currents.** Net flux around cycles: $\pi_iP_{ij} \neq \pi_jP_{ji}$ on the edges of the loop, although every population is constant.
- **Time asymmetry.** A movie of the state sequence run backward looks different: the cycle turns the wrong way.
- **Populations that are not Boltzmann.** At steady state the populations depend on the rates, not only on state free energies. Converting them into "energies" by $-k_BT\ln p_i$ gives numbers that change when only the speed of one step changes, which an energy would not do.

### Dissipation

Each completed forward cycle converts $\Delta\mu$ of chemical free energy into work and heat. With no load, everything becomes heat: the steady state produces entropy at the rate

$$\sigma = \frac{J\,\Delta\mu}{T} = k_B\,J\,A \;\geq 0,$$

zero only at equilibrium. A NESS is not free: it exists only as long as the fuel supply lasts.

> [!tip] In plain words
> Each turn of the cycle releases $\Delta\mu$ as heat, and $J$ turns happen per second. Multiply the two and divide by the temperature: this is the entropy produced per second. It is never negative, since the cycle turns in the direction that spends the fuel.

### Bio: motors, pumps and metabolism

- **Motors.** Kinesin couples one ATP to one 8 nm step at low load[^schnitzer] and keeps stepping against loads up to 5 to 6 pN;[^svoboda] its efficiency is computed in the Worked example.
- **Pumps.** The Na⁺-K⁺ pump turns a cycle of conformations and phosphorylation, exporting 3 Na⁺ and importing 2 K⁺ per ATP.[^alberts11] The resting cell is a NESS: ions leak back through channels down their gradients and the pumps push them out again, at a constant ATP cost; the energetics are in [[Membrane Transport]].
- **Metabolism.** At steady state each internal metabolite is produced as fast as it is consumed, $S\mathbf{v} = 0$, while nutrients flow in and products flow out ([[Flux Balance Analysis]]).[^orth]

## Advanced (L3)

### Kinetic proofreading

A synthetic machine must pick the right substrate R over a wrong one W that binds less tightly, with a free-energy difference $\Delta\Delta G$. If recognition is a single binding equilibrium followed by a slow, irreversible incorporation, the error fraction is at best $f_0 = e^{-\Delta\Delta G/k_BT}$. Hopfield's scheme inserts an intermediate:[^hopfield]

$$E + S \;\underset{k_{\text{off}}}{\overset{k_{\text{on}}}{\rightleftharpoons}}\; ES \;\xrightarrow{\;m\;(\text{driven, e.g. GTP or ATP hydrolysis})\;}\; ES^* \;\xrightarrow{\;w\;}\; E + P, \qquad ES^* \xrightarrow{\;\ell\;} E + S.$$

> [!tip] In plain words
> Read it as a path with two exits: the substrate binds, and may leave; fuel then pushes it, one way only, into a second waiting state, where it leaves again or becomes product. A wrong substrate thus has two chances to fall off.

The driven step is irreversible and does not discriminate; from $ES^*$, a substrate can still fall off (rate $\ell$) before incorporation. If both dissociation steps discriminate by the same factor ($k_{\text{off}}^W = k_{\text{off}}^R/f_0$, $\ell^W = \ell^R/f_0$) and both forward steps are slow ($m \ll k_{\text{off}}$, $w \ll \ell$), the probability that a binding event ends as product is $\frac{m}{m + k_{\text{off}}}\cdot\frac{w}{w + \ell}$, and the error becomes

$$\frac{\text{wrong products}}{\text{right products}} \approx \frac{k_{\text{off}}^R}{k_{\text{off}}^W}\cdot\frac{\ell^R}{\ell^W} = f_0^2.$$

> [!tip] In plain words
> The wrong substrate falls off more easily at the first checkpoint, and again at the second, so the two error ratios multiply. If each checkpoint alone lets through 1 wrong for 100 right, both together let through 1 for 10,000.

The same discrimination is used twice. The price: many correct substrates are also discarded after activation, each discard costing one fuel molecule ($\ell/w$ per correct product, Exercise 5). At equilibrium (the driven step made reversible) the second check would be undone, and the error would return to $f_0$: accuracy below the equilibrium limit requires dissipation.

### Counting cycles

In a single-cycle network, the numbers of completed forward and backward cycles over a long time satisfy $N_+/N_- \to e^{A}$, independent of the individual rates. The net rate $(N_+ - N_-)/t$ is the steady-state flux $J$, which does depend on them. The Gillespie simulation below checks both.[^gillespie] Counting backward steps of a motor at a known fuel concentration is, in principle, a way to measure its driving free energy.

### Reading populations in a living cell

Applying equilibrium formulas to a NESS is a frequent silent error. Occupancies of a promoter, a channel or a receptor computed with Boltzmann weights assume that binding equilibrates faster than anything driven changes it. When an energy-consuming step is part of the cycle (a remodeling enzyme, a pump, a phosphorylation-dephosphorylation loop), populations depend on rate constants, and free energies inferred from them are not free energies. The test is the one of [[Detailed Balance]]: do the cycles balance?

## Mathematical representation

- **Master equation**: $\frac{dp_j}{dt} = \sum_{i \neq j}\left(p_ik_{ij} - p_jk_{ji}\right)$; steady state $\frac{dp}{dt} = 0$, that is $pQ = 0$ for the rate matrix $Q$ ([[Continuous-Time Markov Chain]]).
- **Net current** on edge $i \to j$: $J_{ij} = p_ik_{ij} - p_jk_{ji}$. Equilibrium: $J_{ij} = 0$ for all edges. NESS: $\sum_j J_{ij} = 0$ for every state $i$, with some $J_{ij} \neq 0$.
- **Cycle affinity**: $A_c = \ln\prod_{\text{edges of } c}\frac{k_{ij}}{k_{ji}}$; for a cycle coupled to one ATP, $A_c = \Delta\mu/k_BT$. Equilibrium is possible if and only if every $A_c = 0$.
- **Entropy production rate**: $\sigma = \frac{k_B}{2}\sum_{i,j}J_{ij}\ln\frac{p_ik_{ij}}{p_jk_{ji}} \geq 0$ (each term has $J_{ij}$ and the logarithm of the same sign); for a single cycle with current $J$, $\sigma = k_BJA$.
- **Proofreading error**: one equilibrium discrimination gives $f_0 = e^{-\Delta\Delta G/k_BT}$; each additional driven discard stage multiplies the best-case error by $f_0$ again (repeating the argument of the Advanced section), so $n$ stages give at best $f_0^{\,n+1}$.

## Computational representation

The script computes the steady state of the invented three-state cycle above for increasing driving $A$, solving $pQ = 0$ by Gaussian elimination, then simulates it at $A = 2$ with the Gillespie algorithm and counts completed cycles; it ends with the worked example. Rate constants are invented; the backward rate $k_{02}$ is set from $A$.

```python
import math
import random


def rates(A: float) -> dict[tuple[int, int], float]:
    """Invented 3-state motor cycle 0 -> 1 -> 2 -> 0 (s^-1); the backward rate k(0, 2) is set so that
    product(forward) / product(backward) = exp(A), A = driving free energy per cycle in kT."""
    k = {(0, 1): 100.0, (1, 0): 50.0, (1, 2): 100.0, (2, 1): 10.0, (2, 0): 100.0}
    k[(0, 2)] = k[(0, 1)] * k[(1, 2)] * k[(2, 0)] / (k[(1, 0)] * k[(2, 1)]) * math.exp(-A)
    return k


def steady_state(k: dict[tuple[int, int], float], n: int = 3) -> list[float]:
    """Solve p Q = 0 with sum(p) = 1 by Gaussian elimination (last balance equation replaced)."""
    M = [[0.0] * n for _ in range(n)]
    for (i, j), r in k.items():
        M[j][i] += r          # inflow to j from i
        M[i][i] -= r          # outflow from i
    M[n - 1] = [1.0] * n
    b = [0.0] * (n - 1) + [1.0]
    for c in range(n):
        piv = max(range(c, n), key=lambda r: abs(M[r][c]))
        M[c], M[piv], b[c], b[piv] = M[piv], M[c], b[piv], b[c]
        for r in range(n):
            if r != c:
                f = M[r][c] / M[c][c]
                M[r] = [x - f * y for x, y in zip(M[r], M[c])]
                b[r] -= f * b[c]
    return [b[i] / M[i][i] for i in range(n)]


print(" A (kT)   p0      p1      p2     J (cycles/s)  entropy production J*A (kB/s)")
for A in (0, 1, 2, 5, 10, 22):
    k = rates(A)
    p = steady_state(k)
    J = p[0] * k[(0, 1)] - p[1] * k[(1, 0)]
    edges = [p[i] * k[(i, j)] - p[j] * k[(j, i)] for i, j in ((0, 1), (1, 2), (2, 0))]
    assert max(edges) - min(edges) < 1e-9          # the same net flux on every edge
    print(f"{A:5.0f}   {p[0]:.4f}  {p[1]:.4f}  {p[2]:.4f}   {J:10.3f}     {J * A:10.2f}")

# Gillespie simulation at A = 2: count completed forward and backward cycles
k = rates(2.0)
rng = random.Random(3)
state, t, winding, fwd, bwd = 0, 0.0, 0, 0, 0
out = {s: [(j, r) for (i, j), r in k.items() if i == s] for s in range(3)}
while t < 2000.0:
    total = sum(r for _, r in out[state])
    t += -math.log(1.0 - rng.random()) / total                   # exponential waiting time
    u, acc = rng.random() * total, 0.0
    for j, r in out[state]:
        acc += r
        if u < acc:
            break
    winding += 1 if j == (state + 1) % 3 else -1
    state = j
    if winding == 3:
        fwd, winding = fwd + 1, 0
    elif winding == -3:
        bwd, winding = bwd + 1, 0
print(f"A = 2: {fwd} forward and {bwd} backward cycles, ratio {fwd / bwd:.2f} (e^A = {math.exp(2):.2f}), "
      f"net rate {(fwd - bwd) / t:.2f} cycles/s (steady state {steady_state(k)[0] * k[(0, 1)] - steady_state(k)[1] * k[(1, 0)]:.2f})")

# worked example: kinesin at stall
NA = 6.02214076e23
dmu = 57e3 / NA                     # J per ATP (about -57 kJ/mol in cells)
work = 6e-12 * 8e-9                 # 6 pN over 8 nm
kT37 = 1.380649e-23 * 310.15
print(f"ATP: {dmu * 1e21:.1f} pN nm = {dmu / kT37:.1f} kT; work per step at 6 pN: {work * 1e21:.0f} pN nm; "
      f"efficiency {work / dmu:.2f}; e^(dmu/kT) = {math.exp(dmu / kT37):.1e}")
```

```text
 A (kT)   p0      p1      p2     J (cycles/s)  entropy production J*A (kB/s)
    0   0.0435  0.0870  0.8696       -0.000          -0.00
    1   0.1005  0.1190  0.7805        4.099           4.10
    2   0.1942  0.1717  0.6340       10.834          21.67
    5   0.4010  0.2880  0.3110       25.695         128.47
   10   0.4245  0.3013  0.2742       27.385         273.85
   22   0.4247  0.3014  0.2740       27.397         602.74
A = 2: 24963 forward and 3385 backward cycles, ratio 7.37 (e^A = 7.39), net rate 10.79 cycles/s (steady state 10.83)
ATP: 94.7 pN nm = 22.1 kT; work per step at 6 pN: 48 pN nm; efficiency 0.51; e^(dmu/kT) = 4.0e+09
```

- **At $A = 0$** the current vanishes and the populations are the equilibrium ones ($p_2$ dominates because state 2 has the lowest free energy).
- **Driving** shifts the populations (state 2 drops from 0.87 to 0.27) and creates a current that **saturates** near 27 cycles/s, limited by the forward rates, while the entropy production keeps growing linearly with $A$: beyond a few $k_BT$, extra driving buys almost no speed and is dissipated as heat.
- **Counting**: backward cycles are frequent at $A = 2$ (one for every 7.4 forward ones) and essentially absent at the cellular $A \approx 22$.

## Worked example

> [!example] The energy budget of a kinesin step
> Kinesin hydrolyzes one ATP per 8 nm step[^schnitzer] and moves against loads up to about 6 pN.[^svoboda] In a cell, hydrolysis releases about 57 kJ/mol.[^os64]
>
> 1. **Free energy per ATP.** $57 \times 10^3 / (6.022 \times 10^{23}) = 9.47 \times 10^{-20}$ J $= 94.7$ pN·nm, that is $22\,k_BT$ at 37 °C ($k_BT = 4.28$ pN·nm, from the exact Boltzmann constant[^nist]).
> 2. **Work per step at 6 pN.** $6 \text{ pN} \times 8 \text{ nm} = 48$ pN·nm.
> 3. **Efficiency.** $48/94.7 \approx 0.5$ near stall; the rest, about 47 pN·nm per step, is dissipated as heat. At zero load all 94.7 pN·nm is dissipated: the motor still produces entropy, $22\,k_B$ per step.
> 4. **Direction.** With $A \approx 22$ per cycle, a cycle that couples each step to exactly one ATP would run backward about once per $e^{22} \approx 4 \times 10^9$ forward turns. Whether each step is tightly coupled to one ATP is precisely what single-molecule experiments addressed: one ATP per step at low load,[^schnitzer] possibly looser coupling under load.[^svoboda]

## Common misconceptions

> [!warning] "Constant concentrations mean equilibrium"
> Constant concentrations mean a steady state. Equilibrium additionally requires every net flux to vanish. A cell, a chemostat and a running motor have constant concentrations and large fluxes.

> [!warning] "Breaking detailed balance violates physics"
> Each elementary step still obeys $k_{ij}/k_{ji} = e^{-\Delta G_{ij}/k_BT}$ with the concentrations of fuel and products included. Detailed balance fails for the system's own states because the reservoirs (ATP versus ADP and Pi) are held away from equilibrium with each other.

> [!warning] "More fuel always means faster motion"
> The current saturates when forward rates become limiting (27 cycles/s in the toy model, whatever the driving beyond about 10 $k_BT$). Extra driving then raises only the dissipation.

> [!warning] "Populations measured in a living cell give free energies"
> Only at equilibrium is $-k_BT\ln(p_i/p_j)$ a free energy difference. In a driven cycle, populations depend on rates, and changing the speed of one step changes them.

## Exercises

> [!question] Exercise 1 (L2)
> Classify as equilibrium or nonequilibrium steady state: (a) a protein solution folding and unfolding in a sealed tube; (b) the Na⁺ and K⁺ gradients of a resting neuron; (c) a metabolite pool in a growing bacterium; (d) a ligand bound to a receptor in a sealed tube.

> [!success]- Solution
> (a) Equilibrium: closed system, folding and unfolding balance. (b) NESS: leaks through channels are balanced by ATP-driven pumping.[^alberts11] (c) NESS: production equals consumption, with net flux through the pool. (d) Equilibrium. The test is not whether concentrations are constant but whether net fluxes run and an energy source sustains them.

> [!question] Exercise 2 (L2)
> For the three-state cycle with ATP at cellular levels ($\Delta\mu = 57$ kJ/mol, 37 °C), what is the product of forward rates divided by the product of backward rates? If ATP, ADP and Pi were allowed to reach equilibrium, what would it become?

> [!success]- Solution
> $e^{\Delta\mu/k_BT} = e^{57/2.58} = e^{22.1} \approx 4 \times 10^9$. At equilibrium $\Delta\mu = 0$, the ratio is 1, the cycle balances and the net current vanishes: the motor stops on average, though it still fluctuates back and forth.

> [!question] Exercise 3 (L2)
> Using the worked example, compute the heat released per second by one kinesin at zero load, assuming 100 steps per second, in watts and in $k_BT$ per second.

> [!success]- Solution
> $100 \times 9.47 \times 10^{-20} \text{ J} = 9.5 \times 10^{-18}$ W, that is $100 \times 22 = 2200\,k_BT$ per second. Tiny per motor; summed over all the ATP turnover of a cell, it is part of its metabolic heat.

> [!question] Exercise 4 (L3)
> Show that if any one step of the cycle is made irreversible ($k_{ji} = 0$ for that edge), the cycle affinity is infinite. Why do kinetic schemes with irreversible steps (such as Michaelis-Menten with product release only) describe nonequilibrium situations?

> [!success]- Solution
> A zero in the backward product makes $\prod k_{ij}/\prod k_{ji}$ infinite, so $A = \infty$: the step can never run backward, which corresponds to products being removed as fast as they form. The irreversible product step of [[Michaelis-Menten Kinetics]] is such a limit: the initial-rate regime, with no product present, is far from equilibrium, and the steady state it describes is a NESS of the enzyme's states.

> [!question] Exercise 5 (L3, Python)
> In the proofreading scheme, take $f_0 = 0.01$, $k_{\text{off}}^R = \ell^R = 100$ s⁻¹, and equal forward rates $m = w \in \{1, 10, 100\}$ s⁻¹. Compute the error, the yield of correct product per binding event, and the number of activated correct substrates discarded per correct product. Compare with direct incorporation without proofreading.

> [!success]- Solution
> ```python
> import math
> f0 = 0.01                                    # equilibrium discrimination factor exp(-ddG/kT)
> def product_yield(k_off, m, l, w):
>     """Fraction of binding events that end as product: commit to ES* (m) then finish (w) before discard (l)."""
>     return m / (m + k_off) * w / (w + l)
> def direct_yield(k_off, w):
>     return w / (w + k_off)
> k_off_R, l_R = 100.0, 100.0
> for m, w in ((1.0, 1.0), (10.0, 10.0), (100.0, 100.0)):
>     R = product_yield(k_off_R, m, l_R, w)
>     W = product_yield(k_off_R / f0, m, l_R / f0, w)
>     print(f"m = w = {m:5.0f}: error {W / R:.2e} (f0^2 = {f0 ** 2:.0e}), right-substrate yield {R:.2e}, "
>           f"activations discarded per correct product {(m / (m + k_off_R)) * (1 - w / (w + l_R)) / R:.1f}")
> w = 1.0
> print(f"no proofreading, w = {w}: error {direct_yield(k_off_R / f0, w) / direct_yield(k_off_R, w):.2e} (f0 = {f0})")
> ```
> ```text
> m = w =     1: error 1.02e-04 (f0^2 = 1e-04), right-substrate yield 9.80e-05, activations discarded per correct product 100.0
> m = w =    10: error 1.21e-04 (f0^2 = 1e-04), right-substrate yield 8.26e-03, activations discarded per correct product 10.0
> m = w =   100: error 3.92e-04 (f0^2 = 1e-04), right-substrate yield 2.50e-01, activations discarded per correct product 1.0
> no proofreading, w = 1.0: error 1.01e-02 (f0 = 0.01)
> ```
> Proofreading reaches about $f_0^2$ only when the forward steps are slow compared with dissociation; then 100 activated correct substrates are thrown away per correct product, each at the cost of one fuel molecule. Faster forward steps cost less and go faster but lose accuracy: a three-way trade-off between speed, accuracy and dissipation, absent at equilibrium where the error is stuck at $f_0$.[^hopfield]

## Mastery checklist

- [ ] 1 Recognized: I can define a nonequilibrium steady state and distinguish it from equilibrium, and name biological examples (motors, pumps, metabolism).
- [ ] 2 Understood: I can explain cycle affinity, why a driven cycle carries a net current, why its populations are not Boltzmann, and why it must dissipate.
- [ ] 3 Practiced: I can compute the steady state, current and entropy production of a kinetic cycle, simulate it with the Gillespie algorithm, and compute a proofreading error.
- [ ] 4 Applied: I checked a real kinetic or regulatory model for broken detailed balance, or estimated the energy budget of a motor, pump or pathway from data.
- [ ] 5 Explained: I can teach why accuracy beyond equilibrium needs dissipation, why current saturates while dissipation keeps growing, and when equilibrium formulas may and may not be applied inside a cell.

## References

[^os64]: [[Biology 2e (OpenStax)]], section 6.4 "ATP: Adenosine Triphosphate" (free-energy change of ATP hydrolysis, −30.5 kJ/mol under standard conditions and about −57 kJ/mol in a living cell).
[^schnitzer]: [[Schnitzer 1997 - Kinesin Hydrolyses One ATP per 8-nm Step]], *Nature* 388:386-390 (one ATP hydrolyzed per 8-nm step at near-zero load).
[^svoboda]: [[Svoboda 1994 - Force and Velocity Measured for Single Kinesin Molecules]], *Cell* 77(5):773-784 (velocity decreases with load; motors move against loads up to 5-6 pN; loose versus tight coupling).
[^alberts11]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), ch. 11 "Membrane Transport of Small Molecules and the Electrical Properties of Membranes" (ATP-driven pumps; the Na⁺-K⁺ pump as a P-type pump with its 3 Na⁺ / 2 K⁺ stoichiometry per ATP).
[^orth]: [[Orth 2010 - What Is Flux Balance Analysis]], *Nature Biotechnology* (steady-state mass balance $S\mathbf{v} = 0$).
[^hopfield]: [[Hopfield 1974 - Kinetic Proofreading]], *PNAS* 71(10):4135-4139 (specificity beyond the free-energy limit through a nonspecifically driven intermediate step; application to protein synthesis and DNA replication).
[^gillespie]: [[Gillespie 1977 - Exact Stochastic Simulation of Coupled Chemical Reactions]], *The Journal of Physical Chemistry* 81(25):2340-2361 (exponential waiting time from the total propensity, reaction chosen in proportion to its propensity).
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA: Boltzmann and Avogadro constants, exact since the 2019 SI.
