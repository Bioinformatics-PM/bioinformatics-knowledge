---
aliases:
  - Helmholtz Energy
  - Helmholtz Function
  - Free Energy F
  - Legendre Transform (Thermodynamics)
  - Énergie libre de Helmholtz
tags:
  - type/concept
  - domain/physics
  - domain/chemistry
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Internal Energy]]"
  - "[[Thermodynamic Entropy]]"
  - "[[Laws of Thermodynamics]]"
  - "[[Partial Derivative]]"
  - "[[Reversible Process]]"
related:
  - "[[Gibbs Free Energy]]"
  - "[[Enthalpy]]"
  - "[[Partition Function]]"
  - "[[Statistical Ensemble]]"
  - "[[Boltzmann Distribution]]"
  - "[[Two-State Model]]"
  - "[[Freely Jointed Chain]]"
  - "[[Binding Free Energy]]"
projects: []
sources:
  - "[[IUPAC Gold Book]]"
  - "[[Molecular Driving Forces (Dill)]]"
  - "[[Physical Biology of the Cell (Phillips)]]"
  - "[[Chemistry 2e (OpenStax)]]"
  - "[[Understanding Molecular Simulation (Frenkel)]]"
---

# Helmholtz Free Energy

> [!abstract]
> The Helmholtz free energy $F = U - TS$ is the energy bookkeeping of a system held at fixed temperature and volume: it decreases in every spontaneous change, is minimal at equilibrium, measures the most work the system can deliver, and is exactly what statistical physics computes as $-k_BT\ln Z$.

## Definition

The **Helmholtz energy** (Helmholtz function, IUPAC symbol $A$, often written $F$) is the internal energy minus the product of the thermodynamic temperature and the entropy, $F = U - TS$; it was formerly called simply "free energy".[^iupac] Combined with the fundamental relation $dU = T\,dS - P\,dV$ ([[Internal Energy#Deeper (L2)]]),

$$dF = -S\,dT - P\,dV,$$

so its natural variables are temperature and volume. For a closed system at constant $T$ and $V$, $F$ decreases in every spontaneous process and is minimal at equilibrium; at constant $T$ the work a system can deliver is at most $-\Delta F$ ([[Reversible Process]]).[^dill]

> [!tip] In plain words
> How $F$ moves when an equilibrium system is nudged. Warming it by a small $dT$ lowers $F$ by the entropy times $dT$; letting it expand by a small $dV$ lowers $F$ by the pressure times $dV$.

## Why it matters

- **Statistical physics computes $F$.** For any model with states of energy $E_i$, $F = -k_BT\ln Z$ ([[Partition Function]]). Two-state folding, the [[Ising Model]], the [[Helix-Coil Transition]] and RNA structure ensembles are all free-energy calculations in this sense.
- **Simulations at fixed volume.** A molecular dynamics run with a thermostat samples the canonical ensemble, whose free energy is $F$ ([[Statistical Ensemble]]); binding and mutation free energies are computed as differences of $F$ along artificial paths ([[Binding Free Energy]], [[Molecular Dynamics Simulation]]).[^frenkel]
- **$F$ and $G$ agree in solution.** $\Delta G = \Delta F + P\Delta V$ at constant $P$. For a reaction in water with $\Delta V$ = 10 cm³/mol (an invented but generous value) at 1 bar, $P\Delta V = 10^5 \times 10^{-5} = 1$ J/mol, negligible against folding or binding free energies of tens of kJ/mol: biophysicists use the two interchangeably, while tables report $\Delta G$ because experiments run at constant pressure ([[Gibbs Free Energy]]).
- **Forces on molecules are free-energy slopes.** Stretching a DNA molecule or an unfolded protein costs free energy, mostly entropy, and the measured force is $\partial F/\partial x$ (Advanced, [[Freely Jointed Chain]], [[Optical Tweezers]]).

## Core (L2)

### A minimum at constant temperature and volume

Put a closed system in contact with a bath at temperature $T$, at fixed volume and with no other work. The heat it takes is $\delta Q = dU$, and the Clausius inequality $dS \geq \delta Q/T$ ([[Laws of Thermodynamics#Deeper (L2)]]) gives

$$dU - T\,dS \leq 0 \quad\Longrightarrow\quad dF \leq 0 \quad (T, V \text{ constant}).$$

> [!tip] In plain words
> Picture a ball in a valley: $F$ can go down, never back up by itself, and it rests at the bottom. A lower energy $U$ helps to go down, and so does a higher entropy $S$. The temperature sets how much the entropy counts.

$F$ can only decrease; equilibrium is reached at its minimum, as free-energy minimization is used throughout to find equilibria in the cell.[^pboc5] The second law, which speaks of the entropy of the universe, has been rewritten with system variables only, the same move that produces $G$ at constant pressure ([[Laws of Thermodynamics#Deeper (L2)]]). The minus sign in $U - TS$ states the compromise: at low $T$ the energy term wins and the system seeks low $U$ (ordered, bonded states); at high $T$ the entropy term wins (disordered, unfolded, mixed states).

### Minimizing F gives the Boltzmann distribution

A molecule has two states, the upper one $\varepsilon$ above the lower (per mole). Constrain the fraction in the upper state to $p$: the energy is $p\varepsilon$ and the entropy of mixing the two states is $-R[p\ln p + (1-p)\ln(1-p)]$ ([[Thermodynamic Entropy#Deeper (L2)]]), so

$$F(p) = p\,\varepsilon + RT\left[p\ln p + (1-p)\ln(1-p)\right].$$

> [!tip] In plain words
> The first term is the energy cost of a share $p$ of molecules in the upper state. The second, negative and lowest at half and half, rewards disorder. The best share is a compromise, below one half when $\varepsilon$ is positive.

Setting $dF/dp = \varepsilon + RT\ln\frac{p}{1-p} = 0$ gives $\frac{p}{1-p} = e^{-\varepsilon/RT}$: the [[Boltzmann Distribution]]. Substituting back, $F_{\min} = -RT\ln\left(1 + e^{-\varepsilon/RT}\right) = -RT\ln Z$. For $\varepsilon = 5$ kJ/mol at 37 °C: $p = 0.126$ and $F_{\min} = -346.6$ J/mol (code below). The equilibrium populations are those that minimize $F$, and the minimum value is the logarithm of the partition function.

### Legendre transforms: from U to F, H and G

$U(S, V)$ is the natural description of an isolated system, with $T = (\partial U/\partial S)_V$. A laboratory controls $T$, not $S$. The **Legendre transform** trades a variable for the slope it controls:

$$F(T, V) = \min_S\,\big[U(S, V) - TS\big],$$

the minimum being reached at the entropy $S^*$ where $\partial U/\partial S = T$, so $F = U(S^*) - TS^*$. Geometrically, $F(T)$ is the intercept on the energy axis of the tangent to $U(S)$ whose slope is $T$.

> [!tip] In plain words
> At a given temperature, try every possible entropy $S$, compute the energy minus $TS$ each time, and keep the lowest result. More entropy is rewarded by $TS$ but costs energy $U$: $F$ is the best compromise.

![[legendre-transform-free-energy.svg]]

The extremum is a minimum because $U(S)$ is convex: $\partial^2 U/\partial S^2 = (\partial T/\partial S)_V = T/C_V > 0$ for a positive [[Heat Capacity]]. Repeating the move with $P = -(\partial U/\partial V)_S$ in place of $V$ builds the other potentials:[^dill][^chem16]

| Potential | Definition | Natural variables | Differential | Minimal at equilibrium when |
|---|---|---|---|---|
| Internal energy | $U$ | $S, V$ | $dU = T\,dS - P\,dV$ | $S, V$ fixed |
| [[Enthalpy]] | $H = U + PV$ | $S, P$ | $dH = T\,dS + V\,dP$ | $S, P$ fixed |
| Helmholtz | $F = U - TS$ | $T, V$ | $dF = -S\,dT - P\,dV$ | $T, V$ fixed |
| [[Gibbs Free Energy]] | $G = U - TS + PV$ | $T, P$ | $dG = -S\,dT + V\,dP$ | $T, P$ fixed |

Reading the differentials: $(\partial F/\partial T)_V = -S$ and $(\partial F/\partial V)_T = -P$. No information is lost: $S$ is recovered from $F(T)$ as $-\partial F/\partial T$, and $U = F + TS$.

### Bio: the bridge to F = −k_BT ln Z

Statistical physics starts from microstates, not from $U(S)$, and lands on the same function: $F = \langle E\rangle - TS = -k_BT\ln Z$ ([[Partition Function]]).[^pboc6][^dillsm] Everything above follows:

- $S = -\partial F/\partial T$ recovers $S = -k_B\sum_i p_i\ln p_i$ (checked numerically below: both give 3.1450 J mol⁻¹ K⁻¹ for the two-level molecule);
- $U = F + TS = -\partial\ln Z/\partial\beta$, with $\beta = 1/k_BT$, is the average energy;
- grouping microstates into macrostates (folded, unfolded, bound) gives one free energy per macrostate, $F_A = -k_BT\ln Z_A$, and populations $p_A/p_B = e^{-(F_A - F_B)/k_BT}$. A protein's stability, $\Delta G_u$, is such a difference ([[Two-State Model]]).

## Advanced (L3)

**Fixed extension or fixed force.** A polymer whose ends are held a distance $x$ apart has a free energy $F(x)$, and the force needed to hold it is $f = \partial F/\partial x$. For an ideal chain of $N$ segments of length $b$, the end-to-end distance is Gaussian, so $F(x) = F_0 + \frac{3k_BT}{2Nb^2}x^2$ and

$$f = \frac{3k_BT}{Nb^2}\,x,$$

a spring whose stiffness grows with temperature: the restoring force is entropic, not energetic ([[Freely Jointed Chain]]).[^pbocpoly] For an invented chain with $N = 100$, $b = 1$ nm at 25 °C, holding $x = 10$ nm takes 1.23 pN and costs 1.5 $k_BT$ (Exercise 5). If an optical trap instead clamps the **force**, the controlled variable is $f$ and the relevant potential is the Legendre transform $G(f) = \min_x[F(x) - fx]$, exactly the move from $U(S)$ to $F(T)$: the two experimental modes measure the same molecule in different ensembles ([[Optical Tweezers]], [[Statistical Ensemble]]).

> [!tip] In plain words
> It pulls like a spring: twice the distance, twice the force. A longer chain is softer, a warmer one pulls harder. The chain resists because it has fewer possible shapes when stretched, not because its bonds are strained.

**Free-energy differences by computation.** If the energy depends on a parameter $\lambda$ (switching a ligand off, mutating a residue), differentiating $F = -k_BT\ln Z(\lambda)$ gives

$$\frac{\partial F}{\partial\lambda} = \left\langle\frac{\partial E}{\partial\lambda}\right\rangle_\lambda \;\Longrightarrow\; \Delta F = \int_0^1 \left\langle\frac{\partial E}{\partial\lambda}\right\rangle_\lambda d\lambda,$$

thermodynamic integration; and writing $Z_1/Z_0$ as an average over state 0 gives free-energy perturbation, $\Delta F = -k_BT\ln\langle e^{-\beta(E_1 - E_0)}\rangle_0$. Both are standard routes to binding free energies in molecular simulation.[^frenkel] Each average must be sampled at equilibrium for every $\lambda$: a quasi-static path in computer time ([[Reversible Process]]).

> [!tip] In plain words
> Turn a dial $\lambda$ from 0 to 1 to change one system gradually into another. At each setting, average how strongly the energy responds to the dial (angle brackets mean an average). Adding up these averages over the whole turn gives the free-energy difference.

## Mathematical representation

- $F = U - TS$; $dF = -S\,dT - P\,dV$; $S = -(\partial F/\partial T)_V$, $P = -(\partial F/\partial V)_T$.
- Minimum principle: $dF \leq 0$ at constant $T$, $V$ and no other work; maximum work $W_{\text{by}} \leq -\Delta F$ at constant $T$.
- Legendre transform: $F(T) = \min_S[U(S) - TS]$ and back, $U(S) = \max_T[F(T) + TS]$ (both at fixed $V$).
- Gibbs-Helmholtz form: $U = \partial(F/T)/\partial(1/T)$.
- Statistical: $F = -k_BT\ln Z$, $Z = \sum_i e^{-E_i/k_BT}$; per mole, $F = -RT\ln Z$ with molar energies.
- Relation to $G$: $G = F + PV$, so $\Delta G = \Delta F + P\Delta V$ at constant $P$.

## Computational representation

The code checks three statements numerically: the Legendre transform of an ideal gas's $U(S)$, the Boltzmann distribution as the minimum of $F(p)$, and $S = -\partial F/\partial T$.

```python
import numpy as np

R = 8.314462618  # J/(mol K), CODATA (exact)

# 1. Legendre transform done by brute force: F(T) = min over S of [U(S) - T S]
#    Monatomic ideal gas at fixed volume, per mole; invented reference entropy S0 at T0
T0, S0 = 298.15, 100.0                               # K, J/(mol K)
U0 = 1.5 * R * T0                                    # U at the reference state


def U_of_S(S):
    """U(S) at fixed V: inverting S = S0 + (3R/2) ln(U/U0) gives U = U0 exp(2(S - S0)/3R)."""
    return U0 * np.exp(2 * (S - S0) / (3 * R))


S = np.linspace(40.0, 160.0, 1_200_001)              # J/(mol K)
for T in (250.0, 298.15, 350.0):
    G = U_of_S(S) - T * S                            # the function minimized over S
    i = G.argmin()
    F_exact = 1.5 * R * T - T * (S0 + 1.5 * R * np.log(T / T0))
    print(f"T = {T:6.2f} K: S* = {S[i]:6.3f} J/(mol K), F = {G[i]:8.2f} J/mol, exact {F_exact:8.2f}")

# 2. Minimizing a constrained free energy gives the Boltzmann distribution
eps, T = 5000.0, 310.15                              # J/mol: invented energy gap
p = np.linspace(1e-9, 1 - 1e-9, 2_000_001)           # fraction in the upper state
F_p = p * eps + R * T * (p * np.log(p) + (1 - p) * np.log(1 - p))
print(f"\nargmin F(p) = {p[F_p.argmin()]:.5f}, Boltzmann = {1 / (1 + np.exp(eps / (R * T))):.5f}")
print(f"min F(p) = {F_p.min():.2f} J/mol, -RT ln Z = {-R * T * np.log(1 + np.exp(-eps / (R * T))):.2f} J/mol")

# 3. S = -dF/dT from F = -RT ln Z, checked by finite differences
def F_two_level(T):
    return -R * T * np.log(1 + np.exp(-eps / (R * T)))


h = 1e-3
S_num = -(F_two_level(T + h) - F_two_level(T - h)) / (2 * h)
pu = 1 / (1 + np.exp(eps / (R * T)))
S_mix = -R * (pu * np.log(pu) + (1 - pu) * np.log(1 - pu))
print(f"S from -dF/dT = {S_num:.4f}, from -R sum p ln p = {S_mix:.4f} J/(mol K)")
```

```text
T = 250.00 K: S* = 97.803 J/(mol K), F = -21332.90 J/mol, exact -21332.90
T = 298.15 K: S* = 100.000 J/(mol K), F = -26096.56 J/mol, exact -26096.56
T = 350.00 K: S* = 102.000 J/(mol K), F = -31334.79 J/mol, exact -31334.79

argmin F(p) = 0.12576, Boltzmann = 0.12576
min F(p) = -346.60 J/mol, -RT ln Z = -346.60 J/mol
S from -dF/dT = 3.1450, from -R sum p ln p = 3.1450 J/(mol K)
```

In practice $F$ is never obtained by minimizing over a grid of entropies: it comes from $\ln Z$ of a model, or from differences computed by simulation (Advanced).

## Worked example

> [!example] The Legendre transform of an ideal gas, by hand
> One mole of monatomic ideal gas at fixed volume has $U = U_0\, e^{2(S - S_0)/3R}$ (invented reference $S_0 = 100$ J mol⁻¹ K⁻¹ at $T_0 = 298.15$ K, $U_0 = \frac{3}{2}RT_0$).
>
> 1. **Slope.** $T = \partial U/\partial S = \frac{2}{3R}U$, so $U = \frac{3}{2}RT$: the equipartition result ([[Equipartition Theorem]]).
> 2. **Contact point.** Inverting, $S^*(T) = S_0 + \frac{3}{2}R\ln(T/T_0)$. At 350 K: $100 + 12.472 \times 0.16034 = 101.9997$ J mol⁻¹ K⁻¹.
> 3. **Intercept.** $F = U - TS^* = \frac{3}{2}R(350) - 350 \times 101.9997 = 4365.1 - 35\,699.9 = -31\,334.8$ J/mol, the value the brute-force minimization finds.
> 4. **Check.** $\partial F/\partial T = \frac{3}{2}R - S^* - T\cdot\frac{3R}{2T} = -S^*$, as $dF = -S\,dT$ requires. Higher temperature, larger $S^*$, lower $F$: the tangent slides down the curve.

## Common misconceptions

> [!warning] "Free energy is the energy released as heat"
> The heat released is $-\Delta U$ at constant volume or $-\Delta H$ at constant pressure. The free energy is the maximum **work** obtainable at constant temperature; the rest of the energy change is the heat $T\Delta S$ exchanged with the bath.

> [!warning] "Systems go to their state of minimum energy"
> Only at $T = 0$. At constant temperature they minimize $U - TS$; entropy is why proteins unfold on heating and why solutes mix.

> [!warning] "F and G are the same thing"
> Their differences agree only when $P\Delta V$ is negligible, as for reactions in water at ordinary pressure. They differ for gases and at high pressure, and a simulation at fixed volume returns $\Delta F$ while an experiment at fixed pressure measures $\Delta G$.

> [!warning] "At the minimum of F the molecule sits in one state"
> The minimum is taken over macroscopic or constrained variables (here the population $p$). Individual molecules keep visiting every state with Boltzmann weights; two macrostates whose free energies differ by a few $k_BT$ are both populated.

## Exercises

> [!question] Exercise 1 (L2)
> At 300 K and constant volume, a process has $\Delta U = +40$ kJ/mol and $\Delta S = +150$ J mol⁻¹ K⁻¹. Is it spontaneous? Below which temperature does it stop being so (assume $\Delta U$ and $\Delta S$ constant)?

> [!success]- Solution
> $\Delta F = 40 - 300 \times 0.150 = -5$ kJ/mol: spontaneous, driven by entropy. $\Delta F = 0$ at $T = 40\,000/150 = 266.7$ K; below it the energy cost wins.

> [!question] Exercise 2 (L2)
> Derive $dF = -S\,dT - P\,dV$ from $dU = T\,dS - P\,dV$. For an ideal gas, $F(T, V) = -nRT\ln V + g(T)$; recover the ideal gas law.

> [!success]- Solution
> $dF = dU - T\,dS - S\,dT = -S\,dT - P\,dV$. Hence $P = -(\partial F/\partial V)_T = nRT/V$ ([[Ideal Gas Law]]). The pressure of an ideal gas is entirely entropic: its $U$ does not depend on $V$.

> [!question] Exercise 3 (L2)
> For the two-state molecule of Core, show that $F(p)$ is minimal (not maximal) at the Boltzmann value, and compute $p$ and $F_{\min}$ for $\varepsilon = 5$ kJ/mol at 37 °C.

> [!success]- Solution
> $d^2F/dp^2 = RT\left[\frac{1}{p} + \frac{1}{1-p}\right] > 0$: convex, so the stationary point is a minimum. $\varepsilon/RT = 5000/2578.7 = 1.939$, $p = 1/(1 + e^{1.939}) = 0.126$, $F_{\min} = -2578.7\ln(1 + e^{-1.939}) = -346.6$ J/mol.

> [!question] Exercise 4 (L3, Python)
> With the brute-force transform, check $(\partial F/\partial T)_V = -S^*$ at 298.15 K by a centered finite difference.

> [!success]- Solution
> ```python
> def F_numeric(T):
>     G = U_of_S(S) - T * S
>     i = G.argmin()
>     return G[i], S[i]
>
>
> Fp, _ = F_numeric(298.65)
> Fm, _ = F_numeric(297.65)
> _, s_star = F_numeric(298.15)
> print(f"-(dF/dT) = {-(Fp - Fm) / 1.0:.3f} J/(mol K), S* = {s_star:.3f} J/(mol K)")
> # -(dF/dT) = 100.000 J/(mol K), S* = 100.000 J/(mol K)
> ```
> The slope of the transformed function is minus the variable that was eliminated: no information is lost by the transform.

> [!question] Exercise 5 (L3)
> For the ideal chain of Advanced ($N = 100$, $b = 1$ nm, 25 °C, $k_BT = 4.12$ pN nm), compute the force and the free-energy cost at $x$ = 5, 10 and 20 nm. How does the force at 10 nm change if the temperature rises from 298.15 to 328 K?

> [!success]- Solution
> $f = 3k_BTx/Nb^2$ and $F - F_0 = 3k_BTx^2/2Nb^2$: 0.62 pN and 0.38 $k_BT$ at 5 nm; 1.23 pN and 1.50 $k_BT$ at 10 nm; 2.47 pN and 6.00 $k_BT$ at 20 nm. The force is proportional to $T$: at 328 K it is $1.235 \times 328/298.15 = 1.36$ pN, 10 % stiffer. A metal spring would soften slightly on heating; an entropic spring stiffens.

> [!question] Exercise 6 (L3, Python)
> A two-level system has its upper level at $\lambda\varepsilon$ ($\varepsilon = 5$ kJ/mol, 37 °C). Compute $\Delta F$ between $\lambda = 0$ and $\lambda = 1$ by thermodynamic integration and compare with the exact value.

> [!success]- Solution
> $\langle\partial E/\partial\lambda\rangle_\lambda = \varepsilon\,p_{\text{up}}(\lambda)$ with $p_{\text{up}} = e^{-\lambda\varepsilon/RT}/(1 + e^{-\lambda\varepsilon/RT})$; exactly, $\Delta F = -RT\ln\frac{1 + e^{-\varepsilon/RT}}{2}$.
> ```python
> lam = np.linspace(0.0, 1.0, 1001)
> w = np.exp(-lam * eps / (R * T))
> mean_dE = eps * w / (1 + w)                          # <dE/dlambda>_lambda
> dF_TI = float(np.sum((mean_dE[1:] + mean_dE[:-1]) / 2 * np.diff(lam)))
> dF_exact = -R * T * np.log((1 + np.exp(-eps / (R * T))) / 2)
> print(f"thermodynamic integration: {dF_TI:.2f} J/mol, exact: {dF_exact:.2f} J/mol")
> # thermodynamic integration: 1440.84 J/mol, exact: 1440.84 J/mol
> ```
> In a real simulation, each $\langle\partial E/\partial\lambda\rangle_\lambda$ is an average over an equilibrium trajectory at that $\lambda$, and the integral is taken over a dozen or so windows.

## Mastery checklist

- [ ] 1 Recognized: I can write $F = U - TS$, its natural variables and $dF = -S\,dT - P\,dV$.
- [ ] 2 Understood: I can explain why $F$ is minimal at constant $T$ and $V$, why $-\Delta F$ is the maximum work, and how a Legendre transform builds $F$, $H$ and $G$ from $U$.
- [ ] 3 Practiced: I derive the Boltzmann distribution by minimizing $F$, compute $F$ from $\ln Z$, and check $S = -\partial F/\partial T$ numerically.
- [ ] 4 Applied: I interpret a free-energy difference from a simulation (fixed volume) against a measured $\Delta G$, and a force-extension curve as a free-energy slope.
- [ ] 5 Explained: I can teach the bridge $F = -k_BT\ln Z$, the fixed-force versus fixed-extension ensembles, and how thermodynamic integration and perturbation compute $\Delta F$.

## References

[^iupac]: [[IUPAC Gold Book]], entry "Helmholtz energy (function), $A$" (H02772): internal energy minus the product of thermodynamic temperature and entropy; formerly called free energy.
[^dill]: [[Molecular Driving Forces (Dill)]], 2nd ed. (2010), treatment of free energies (Helmholtz and Gibbs free energies, extremum principles at constant temperature, Legendre transforms).
[^dillsm]: [[Molecular Driving Forces (Dill)]], 2nd ed. (2010), treatment of the Boltzmann law and partition functions.
[^chem16]: [[Chemistry 2e (OpenStax)]], ch. 16 "Thermodynamics", §16.4 "Free Energy" ($G = H - TS$).
[^pboc5]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), ch. 5 "Mechanical and Chemical Equilibrium in the Living Cell" (free energy minimization as the principle of equilibrium).
[^pboc6]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), ch. 6 "Entropy Rules!" (Boltzmann distribution, partition function and free energy).
[^pbocpoly]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), treatment of random-walk models of polymers (entropic elasticity of an ideal chain).
[^frenkel]: [[Understanding Molecular Simulation (Frenkel)]], 2nd ed. (2002), treatment of free energy calculations.
