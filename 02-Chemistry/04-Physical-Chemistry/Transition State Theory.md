---
aliases:
  - TST
  - Activated Complex Theory
  - Eyring Equation
  - Eyring-Polanyi Equation
  - Théorie de l'état de transition
tags:
  - type/concept
  - domain/chemistry
  - domain/physics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Activation Energy]]"
  - "[[Gibbs Free Energy]]"
  - "[[Chemical Equilibrium]]"
  - "[[Rate Law]]"
  - "[[Catalysis]]"
  - "[[Boltzmann Distribution]]"
related:
  - "[[Enzyme Catalysis]]"
  - "[[Michaelis-Menten Kinetics]]"
  - "[[Steady-State Approximation]]"
  - "[[Enzyme Inhibition]]"
  - "[[Free Energy Landscape]]"
  - "[[Molecular Dynamics Simulation]]"
  - "[[Diffusion-Limited Reaction]]"
  - "[[Van 't Hoff Equation]]"
  - "[[Enzyme]]"
projects: []
sources:
  - "[[Eyring 1935 - The Activated Complex in Chemical Reactions]]"
  - "[[Chemistry 2e (OpenStax)]]"
  - "[[Biochemistry (Berg)]]"
  - "[[Radzicka 1995 - A Proficient Enzyme]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
---

# Transition State Theory

> [!abstract]
> Transition state theory gives a rate constant from one number, the free energy of the barrier top relative to the reactants: every 5.9 kJ/mol less barrier means a reaction ten times faster at 37 °C, which is how enzymes reach speed-ups of $10^{17}$.

## Definition

**Transition state theory** (TST) computes the rate constant of an elementary step by assuming that reactants are in equilibrium with the **activated complex** (the transition state) at the top of the free-energy barrier, and that each complex decomposes into products at a universal rate. Eyring obtained the probability of the activated state from statistical mechanics and multiplied it by its rate of decomposition (1935).[^eyring] The result is the **Eyring equation**:

$$k = \frac{k_B T}{h}\, e^{-\Delta G^\ddagger/RT},$$

where $k$ is the rate constant (s⁻¹ for a unimolecular step), $k_B$ the Boltzmann constant, $h$ the Planck constant (both exact in the SI),[^nist] $T$ the absolute temperature, $R$ the gas constant and $\Delta G^\ddagger$ the **activation free energy**, the molar free energy of the transition state minus that of the reactants.

> [!tip] In plain words
> The first factor is the pace at which complexes at the top turn into products: about $6 \times 10^{12}$ per second at 25 °C, whatever the reaction. The second says how rare these complexes are: the higher the barrier, the fewer there are.

## Why it matters

- **The quantitative language of enzymes.** A rate enhancement is a free-energy difference: $k_{cat}/k_{uncat} = e^{\Delta\Delta G^\ddagger/RT}$. Enzyme mechanisms, mutant effects and designed enzymes are discussed in kJ/mol of transition-state stabilization ([[Enzyme Catalysis]]).
- **Drug design.** Enzymes bind their transition state more tightly than their substrate, so stable molecules that mimic the transition state are potent inhibitors ([[Enzyme Inhibition]]).[^berg]
- **From simulations to rates.** Simulations and free-energy calculations produce barrier heights ([[Molecular Dynamics Simulation]], [[Free Energy Landscape]]); TST is the bridge that turns a barrier in kJ/mol into a rate in s⁻¹, and a measured rate back into a barrier.
- **Temperature dependence.** Eyring plots of rate against temperature separate the enthalpic and entropic parts of a barrier, for example to compare a mutant with the wild-type enzyme.

## Core (L2)

**The picture.** Along the reaction coordinate, the free energy rises from reactants to a maximum and falls to products ([[Activation Energy]]). The arrangement at the maximum is the activated complex, or transition state:[^chem12] in the full space of atomic coordinates it is a **saddle point**, a maximum along the reaction path and a minimum in every other direction ([[Free Energy Landscape]]). It is not a molecule that can be isolated: it lasts about one vibration.

**The derivation in three lines.** (1) Treat the activated complex $\mathrm{X}^\ddagger$ as in equilibrium with the reactants: $[\mathrm{X}^\ddagger] = K^\ddagger[\mathrm{A}]$, with $K^\ddagger = e^{-\Delta G^\ddagger/RT}$ ([[Chemical Equilibrium]]). (2) Every complex that reaches the top crosses to products, at a frequency $k_BT/h$ for the motion along the reaction coordinate.[^eyring] (3) Rate $= (k_BT/h)[\mathrm{X}^\ddagger] = (k_BT/h)\,e^{-\Delta G^\ddagger/RT}[\mathrm{A}]$. The assumptions are explicit: equilibrium with the top, no recrossing, classical motion over the barrier.

**Numbers to remember** (computed below). $k_BT/h = 6.2 \times 10^{12}$ s⁻¹ at 25 °C and $6.5 \times 10^{12}$ s⁻¹ at 37 °C: the fastest a single chemical step can go. A factor 10 in rate is $RT\ln 10 = 5.94$ kJ/mol at 37 °C.

| $\Delta G^\ddagger$ (kJ/mol), 37 °C | $k$ (s⁻¹) | half-life |
|---:|---:|---|
| 40 | $1.2 \times 10^6$ | 0.6 µs |
| 60 | $5.1 \times 10^2$ | 1.4 ms |
| 80 | 0.22 | 3.2 s |
| 100 | $9.3 \times 10^{-5}$ | 2 h |
| 120 | $4 \times 10^{-8}$ | 200 days |

A 20 kJ/mol change in barrier moves a reaction from seconds to hours.

**Enthalpy, entropy and Arrhenius.** Writing $\Delta G^\ddagger = \Delta H^\ddagger - T\Delta S^\ddagger$:

$$\ln\frac{k}{T} = \ln\frac{k_B}{h} + \frac{\Delta S^\ddagger}{R} - \frac{\Delta H^\ddagger}{R}\,\frac{1}{T}.$$

> [!tip] In plain words
> Taking the ln turns the product into a sum and splits the barrier in two. Plotted against $1/T$, the points fall on a straight line: its steepness gives the heat part of the barrier, and its starting height gives the entropy part.

An **Eyring plot** of $\ln(k/T)$ against $1/T$ is a line of slope $-\Delta H^\ddagger/R$ and intercept $\ln(k_B/h) + \Delta S^\ddagger/R$. Comparing with the empirical Arrhenius law $k = Ae^{-E_a/RT}$:[^chem12] $E_a = RT^2\,d\ln k/dT = \Delta H^\ddagger + RT$, and $A = (e\,k_BT/h)\,e^{\Delta S^\ddagger/R}$. Arrhenius's $E_a$ is essentially the activation enthalpy (they differ by $RT = 2.6$ kJ/mol at 37 °C); the pre-exponential factor hides the activation entropy. A negative $\Delta S^\ddagger$ means an ordered transition state, for example two molecules that must meet in a precise orientation.

**Bio: enzymes stabilize the transition state.** A catalyst lowers $\Delta G^\ddagger$ without changing the free energies of reactants and products ([[Catalysis]]). For enzymes, the central idea is that the active site binds the transition state more tightly than the substrate; catalytic strategies such as acid-base, covalent and metal-ion catalysis are ways of achieving that preferential binding.[^berg] A thermodynamic cycle makes it quantitative:

```mermaid
flowchart LR
  F["E + S"] -->|"bind substrate: K_S"| C["ES"]
  F -->|"uncatalyzed step: k_uncat"| T1["E + S‡"]
  C -->|"catalyzed step: k_cat"| T2["ES‡"]
  T1 -->|"bind transition state: K_T"| T2
```

Both paths from E + S to ES‡ must cost the same free energy. With dissociation constants $K_S$ and $K_T$ and Eyring's $k = (k_BT/h)K^\ddagger$ for each step, this gives

$$K_T = K_S\,\frac{k_{uncat}}{k_{cat}}.$$

> [!tip] In plain words
> Take the grip on the substrate and tighten it by the speed-up. With $K_S = 1$ mM and a reaction made one million times faster, $K_T$ is 1 nM: a smaller dissociation constant means a tighter grip.

An enzyme that accelerates a reaction $10^{12}$-fold must bind the transition state $10^{12}$ times more tightly than it binds the substrate.

## Advanced (L3)

**Multistep mechanisms: the highest transition state rules.** For $\mathrm{A} \rightleftharpoons \mathrm{I} \to \mathrm{P}$, the [[Steady-State Approximation]] gives $k_{obs} = k_1k_2/(k_{-1} + k_2)$. Writing each constant with the Eyring equation, if the second transition state is the higher one ($k_{-1} \gg k_2$), then $k_{obs} = k_1k_2/k_{-1} = (k_BT/h)\,e^{-(G_{\mathrm{TS2}} - G_{\mathrm{A}})/RT}$: the intermediate's own free energy cancels. If the first is higher, $k_{obs} \approx k_1$. Either way the rate is set by the **highest transition state relative to the reactants**, not by the largest single-step barrier (Exercise 5).

**Why enzymes should not bind substrates too tightly.** Apply the same reasoning to [[Michaelis-Menten Kinetics]]. At saturation, $k_{cat}$ is measured from the ES complex, so its barrier runs from $G_{\mathrm{ES}}$ to the highest transition state. At low substrate, $k_{cat}/K_M$ has the steady-state form above and its barrier runs from $G_{\mathrm{E+S}}$, free enzyme and substrate. Lowering $G_{\mathrm{ES}}$ (tighter substrate binding) leaves $k_{cat}/K_M$ unchanged but raises the barrier of $k_{cat}$: binding energy must be spent on the transition state, not on the ground state. Consistent with this, the $k_{cat}/K_M$ values of very different enzymes fall in a narrow range (about 600-fold in Radzicka and Wolfenden's comparison), much narrower than the spread of the uncatalyzed rates of their reactions.[^radzicka]

**Limits of the theory.** Each assumption of the derivation fails somewhere: the complex can recross the top (dynamic effects), light particles such as protons can tunnel through the barrier, and for slow, friction-dominated motions of large molecules the crossing is not a single vibration. These corrections change the prefactor; the exponential dependence on the barrier, which drives most biological comparisons, survives. Comparisons of $\Delta\Delta G^\ddagger$ between related reactions (a mutant against the wild type, catalyzed against uncatalyzed) are therefore more robust than absolute rates predicted from a computed $\Delta G^\ddagger$.

## Mathematical representation

- **Eyring**: $k = \dfrac{k_BT}{h}\,e^{-\Delta G^\ddagger/RT}$, inverse $\Delta G^\ddagger = RT\ln\dfrac{k_BT}{hk}$.
- **Linear form**: $\ln(k/T) = \ln(k_B/h) + \Delta S^\ddagger/R - \Delta H^\ddagger/(RT)$.
- **Arrhenius link**: $E_a = \Delta H^\ddagger + RT$, $A = (e\,k_BT/h)\,e^{\Delta S^\ddagger/R}$.
- **Rate enhancement**: $k_{cat}/k_{uncat} = e^{\Delta\Delta G^\ddagger/RT}$ with $\Delta\Delta G^\ddagger = \Delta G^\ddagger_{uncat} - \Delta G^\ddagger_{cat}$.
- **Transition-state binding**: $K_T = K_S\,k_{uncat}/k_{cat}$ ($K$ = dissociation constants).
- **Two steps**: $k_{obs} = \dfrac{k_1k_2}{k_{-1} + k_2} \approx \dfrac{k_BT}{h}\,e^{-(\max G_{\mathrm{TS}} - G_{\mathrm{A}})/RT}$.

Symbols: $k_B$ Boltzmann constant, $h$ Planck constant, $R$ gas constant, $T$ temperature, $\Delta G^\ddagger, \Delta H^\ddagger, \Delta S^\ddagger$ activation free energy, enthalpy and entropy, $E_a$ and $A$ Arrhenius parameters.

## Computational representation

```python
import math

KB = 1.380649e-23      # J/K, Boltzmann constant (exact)
H = 6.62607015e-34     # J s, Planck constant (exact)
R = 8.314462618        # J/(mol K), gas constant (exact)


def eyring_k(dG_kJ: float, T: float = 310.15) -> float:
    """Rate constant (s^-1) of a unimolecular step from its activation free energy (kJ/mol)."""
    return KB * T / H * math.exp(-dG_kJ * 1000 / (R * T))


def activation_free_energy(k: float, T: float = 310.15) -> float:
    """Inverse: activation free energy (kJ/mol) from a first-order rate constant (s^-1)."""
    return R * T * math.log(KB * T / (H * k)) / 1000


print(f"kB*T/h = {KB * 298.15 / H:.3g} s^-1 at 25 C, {KB * 310.15 / H:.3g} s^-1 at 37 C")
print(f"tenfold per {R * 310.15 * math.log(10) / 1000:.2f} kJ/mol at 37 C")
for dG in (40, 60, 80, 100, 120):
    k = eyring_k(dG)
    print(f"dG = {dG:3} kJ/mol: k = {k:8.2g} s^-1, half-life = {math.log(2) / k:8.2g} s")
print(f"k = 100 s^-1 -> dG = {activation_free_energy(100):.1f} kJ/mol")
```

```text
kB*T/h = 6.21e+12 s^-1 at 25 C, 6.46e+12 s^-1 at 37 C
tenfold per 5.94 kJ/mol at 37 C
dG =  40 kJ/mol: k =  1.2e+06 s^-1, half-life =  5.8e-07 s
dG =  60 kJ/mol: k =  5.1e+02 s^-1, half-life =   0.0014 s
dG =  80 kJ/mol: k =     0.22 s^-1, half-life =      3.2 s
dG = 100 kJ/mol: k =  9.3e-05 s^-1, half-life =  7.4e+03 s
dG = 120 kJ/mol: k =    4e-08 s^-1, half-life =  1.7e+07 s
k = 100 s^-1 -> dG = 64.2 kJ/mol
```

A turnover of 100 s⁻¹ corresponds to a barrier of 64 kJ/mol at 37 °C. Work in log space (`activation_free_energy`) when rates span many orders of magnitude.

## Worked example

> [!example] What does a $10^{17}$-fold speed-up mean in kJ/mol?
> Without enzyme, the decarboxylation of orotic acid in neutral water at room temperature has a half-time of about 78 million years; orotidine 5'-monophosphate decarboxylase accelerates its reaction about $10^{17}$-fold.[^radzicka]
> 1. Uncatalyzed rate constant: $k = \ln 2/(78 \times 10^6 \times 3.156 \times 10^7\ \text{s}) = 2.8 \times 10^{-16}$ s⁻¹.
> 2. Its barrier at 25 °C: $\Delta G^\ddagger = RT\ln(k_BT/hk) = 2.479 \times \ln(6.21 \times 10^{12}/2.8 \times 10^{-16}) = 162$ kJ/mol.
> 3. Stabilization by the enzyme: $\Delta\Delta G^\ddagger = RT\ln 10^{17} = 2.479 \times 39.1 = 97$ kJ/mol.
> 4. Catalyzed barrier: $162 - 97 = 65$ kJ/mol, hence $k_{cat} \approx 28$ s⁻¹ by the Eyring equation: from geological time to tens of reactions per second.
> 5. Transition-state binding: with an assumed $K_S = 10$ µM, $K_T = 10^{-5} \times 10^{-17} = 10^{-22}$ M. No real ligand binds that tightly, which is why a stable mimic of the transition state can be an exceptionally tight inhibitor.[^berg]

## Common misconceptions

> [!warning] "The transition state is an intermediate"
> An intermediate sits in a free-energy well and can accumulate and sometimes be isolated; the transition state is the top of the barrier and exists for about one vibration. A mechanism with one intermediate has two transition states.

> [!warning] "Enzymes work by binding their substrate tightly"
> Tight substrate binding lowers ES and **raises** the barrier from ES to the transition state. What accelerates catalysis is binding the transition state more tightly than the substrate.[^berg]

> [!warning] "$E_a$ and $\Delta G^\ddagger$ are the same thing"
> $E_a \approx \Delta H^\ddagger + RT$ is an enthalpy; $\Delta G^\ddagger$ also contains $-T\Delta S^\ddagger$. Two reactions with the same $E_a$ can differ by orders of magnitude in rate through their activation entropy.

> [!warning] "The step with the largest barrier is rate-limiting"
> The overall rate is set by the highest transition state relative to the starting state, not by the largest individual climb (Advanced section, Exercise 5).

## Exercises

> [!question] Exercise 1 (L2)
> A conformational step has $\Delta G^\ddagger = 90$ kJ/mol. Compute its rate constant and half-life at 37 °C.

> [!success]- Solution
> $k = 6.46 \times 10^{12} \times e^{-90\,000/(8.314 \times 310.15)} = 4.5 \times 10^{-3}$ s⁻¹; $t_{1/2} = \ln 2/k = 154$ s, about 2.6 min. Checked with `eyring_k(90)`.

> [!question] Exercise 2 (L2)
> How much transition-state stabilization (kJ/mol) does a $10^6$-fold acceleration require at 37 °C? Express it in "factors of ten per 5.94 kJ/mol".

> [!success]- Solution
> $RT\ln 10^6 = 2.579 \times 13.8 = 35.6$ kJ/mol, that is $6 \times 5.94$: six factors of ten.

> [!question] Exercise 3 (L2)
> An Arrhenius analysis of an enzyme gives $E_a = 50$ kJ/mol near 37 °C. What is $\Delta H^\ddagger$? If $k = 20$ s⁻¹ at 37 °C, what are $\Delta G^\ddagger$ and $\Delta S^\ddagger$?

> [!success]- Solution
> $\Delta H^\ddagger = E_a - RT = 50 - 2.58 = 47.4$ kJ/mol. $\Delta G^\ddagger = RT\ln(k_BT/hk) = 2.579 \times \ln(6.46 \times 10^{12}/20) = 2.579 \times 26.5 = 68.4$ kJ/mol. $\Delta S^\ddagger = (\Delta H^\ddagger - \Delta G^\ddagger)/T = (47.4 - 68.4) \times 1000/310.15 = -68$ J mol⁻¹ K⁻¹: an ordered transition state.

> [!question] Exercise 4 (L3, Python)
> Invented rate constants of an enzymatic step: $k$ = 0.66, 1.00, 1.57, 2.33, 3.55, 5.20 s⁻¹ at 15, 20, 25, 30, 35 and 40 °C. Fit an Eyring plot and report $\Delta H^\ddagger$, $\Delta S^\ddagger$ and $\Delta G^\ddagger$ at 37 °C.

> [!success]- Solution
> ```python
> import math
> import statistics
>
> KB, H, R = 1.380649e-23, 6.62607015e-34, 8.314462618
>
> T = [288.15, 293.15, 298.15, 303.15, 308.15, 313.15]   # K
> k = [0.66, 1.00, 1.57, 2.33, 3.55, 5.20]               # s^-1, invented measurements
> x = [1 / t for t in T]
> y = [math.log(ki / t) for ki, t in zip(k, T)]
> fit = statistics.linear_regression(x, y)
> dH = -fit.slope * R / 1000                              # kJ/mol
> dS = (fit.intercept - math.log(KB / H)) * R             # J/(mol K)
> print(f"dH = {dH:.1f} kJ/mol, dS = {dS:.0f} J/(mol K), dG(310 K) = {dH - 310.15 * dS / 1000:.1f} kJ/mol")
> ```
> Output: `dH = 59.7 kJ/mol, dS = -41 J/(mol K), dG(310 K) = 72.4 kJ/mol` (the data were generated from 60 kJ/mol and −40 J mol⁻¹ K⁻¹ with rounding noise). $\Delta S^\ddagger$ comes from an intercept at $1/T = 0$, far outside the data: a small error in the slope shifts it a lot, so report it with its uncertainty ([[Linear Regression]]).

> [!question] Exercise 5 (L3, Python)
> A two-step reaction A ⇌ I → P has the toy free-energy profile A = 0, TS1 = 70, I = 20, TS2 = 80 kJ/mol. Compute $k_1$, $k_{-1}$ and $k_2$ with the Eyring equation at 37 °C, then $k_{obs}$ by the steady-state approximation. Compare with the rate predicted from the highest transition state and from the largest single-step barrier.

> [!success]- Solution
> ```python
> import math
>
> KB, H, R, T = 1.380649e-23, 6.62607015e-34, 8.314462618, 310.15
> nu = KB * T / H
>
>
> def k_from(barrier_kJ):
>     return nu * math.exp(-barrier_kJ * 1000 / (R * T))
>
>
> G = {"A": 0, "TS1": 70, "I": 20, "TS2": 80}             # kJ/mol, toy profile
> k1 = k_from(G["TS1"] - G["A"])
> km1 = k_from(G["TS1"] - G["I"])
> k2 = k_from(G["TS2"] - G["I"])
> k_obs = k1 * k2 / (km1 + k2)
> print(f"k1 = {k1:.3g}, k-1 = {km1:.3g}, k2 = {k2:.3g} s^-1")
> print(f"steady state k_obs = {k_obs:.3g} s^-1; highest TS from A: {k_from(G['TS2'] - G['A']):.3g} s^-1; "
>       f"largest single barrier (70): {k_from(70):.3g} s^-1")
> ```
> Output: `k1 = 10.5, k-1 = 2.45e+04, k2 = 508 s^-1`, then `steady state k_obs = 0.213 s^-1; highest TS from A: 0.217 s^-1; largest single barrier (70): 10.5 s^-1`. The individual climbs are 70 (A → TS1) and 60 kJ/mol (I → TS2), yet the observed rate matches the 80 kJ/mol span from A to TS2; trusting the largest single climb overestimates the rate 50-fold.

> [!question] Exercise 6 (L3)
> A mutation lowers the free energy of the ES complex by 10 kJ/mol without changing the transition state or free E + S. Predict the effect on $K_M$, $k_{cat}$ and $k_{cat}/K_M$ at 37 °C, assuming $K_M$ behaves as a dissociation constant.

> [!success]- Solution
> $K_M$ falls by $e^{10/2.579} = 48$-fold (tighter binding). $k_{cat}$ is measured from ES, whose barrier grows by 10 kJ/mol: it also falls 48-fold. $k_{cat}/K_M$ depends only on the transition state relative to E + S: unchanged. The mutant looks "better" by $K_M$ and is slower at saturation: binding energy spent on the ground state is wasted.

## Mastery checklist

- [ ] 1 Recognized: I can write the Eyring equation and define the transition state as a saddle point.
- [ ] 2 Understood: I can derive the equation from equilibrium with the activated complex, relate it to Arrhenius, and explain transition-state stabilization with the thermodynamic cycle.
- [ ] 3 Practiced: I can convert between rates and barriers, fit an Eyring plot and compute rate enhancements in kJ/mol.
- [ ] 4 Applied: I analyzed real temperature-dependent kinetic data, or turned a computed barrier from a simulation into a rate.
- [ ] 5 Explained: I can teach why the highest transition state controls multistep rates, why tight substrate binding slows $k_{cat}$, and where the assumptions of the theory fail.

## References

[^eyring]: [[Eyring 1935 - The Activated Complex in Chemical Reactions]], *The Journal of Chemical Physics* 3:107-115 (probability of the activated state from statistical mechanics, multiplied by its rate of decomposition).
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA: Boltzmann constant $k = 1.380\,649 \times 10^{-23}$ J K⁻¹ and Planck constant $h = 6.626\,070\,15 \times 10^{-34}$ J s, exact since the 2019 SI; $R = 8.314\,462\,618\ldots$ J mol⁻¹ K⁻¹.
[^chem12]: [[Chemistry 2e (OpenStax)]], ch. 12 "Kinetics" (collision theory, activation energy and the activated complex, the Arrhenius equation).
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of enzymes (enzymes bind the transition state more tightly than the substrate; catalytic strategies: acid-base, covalent and metal-ion catalysis; transition-state analogs as potent inhibitors).
[^radzicka]: [[Radzicka 1995 - A Proficient Enzyme]], *Science* 267:90-93 (half-time of about 78 million years for the uncatalyzed decarboxylation of orotic acid at room temperature; rate enhancement of about $10^{17}$ by orotidine 5'-monophosphate decarboxylase; $k_{cat}/K_m$ of enzymes spanning a much narrower range, about 600-fold, than the uncatalyzed rates of their reactions).
