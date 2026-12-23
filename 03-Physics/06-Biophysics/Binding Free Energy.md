---
aliases:
  - Free Energy of Binding
  - ΔG bind
  - Binding Affinity
  - Énergie libre de liaison
tags:
  - type/concept
  - domain/physics
  - domain/chemistry
  - domain/bioinformatics
  - domain/industry
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Gibbs Free Energy]]"
  - "[[Chemical Equilibrium]]"
  - "[[Ligand Binding]]"
  - "[[Enthalpy]]"
  - "[[Thermodynamic Entropy]]"
  - "[[Boltzmann Distribution]]"
related:
  - "[[Calorimetry]]"
  - "[[Molecular Docking]]"
  - "[[Drug Discovery]]"
  - "[[Partition Function]]"
  - "[[Two-State Model]]"
  - "[[Lennard-Jones Potential]]"
  - "[[Debye Length]]"
  - "[[Hydrophobic Effect]]"
  - "[[Force Field]]"
  - "[[Molecular Dynamics Simulation]]"
  - "[[Free Energy Landscape]]"
projects: []
sources:
  - "[[Molecular Driving Forces (Dill)]]"
  - "[[Physical Biology of the Cell (Phillips)]]"
  - "[[Wiseman 1989 - Rapid Measurement of Binding Constants and Heats of Binding Using a New Titration Calorimeter]]"
  - "[[Chodera 2013 - Entropy-Enthalpy Compensation - Role and Ramifications in Biomolecular Ligand Recognition and Design]]"
  - "[[Hopkins 2004 - Ligand Efficiency - A Useful Metric for Lead Selection]]"
  - "[[Hughes 2011 - Principles of Early Drug Discovery]]"
  - "[[Understanding Molecular Simulation (Frenkel)]]"
  - "[[Chemistry 2e (OpenStax)]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
---

# Binding Free Energy

> [!abstract]
> The binding free energy is the single number that says how tightly a molecule holds its partner; it comes from the dissociation constant, and it splits into a heat term (contacts made and broken) and an entropy term (freedom lost and water released) that can trade off against each other.

## Definition

For the binding reaction $\mathrm{P + L \rightleftharpoons PL}$, the **standard binding free energy** is the standard Gibbs free energy change of complex formation,[^dill27]

$$\Delta G^\circ_\text{bind} = RT\ln\frac{K_d}{c^\circ} = \Delta H^\circ_\text{bind} - T\Delta S^\circ_\text{bind},$$

with $K_d$ the dissociation constant, $c^\circ = 1$ M the standard concentration, $R$ the gas constant and $T$ the temperature.[^nist] The relation to $K_d$, and the rule that each tenfold change of affinity is worth $RT\ln 10 = 5.71$ kJ/mol (1.36 kcal/mol) at 25 °C, are developed in [[Ligand Binding]] and [[Chemical Equilibrium]]. This note is about what lies inside that number: its enthalpy and entropy, its dependence on conventions, and how it is computed. Drug discovery and docking usually report it in kcal/mol, with 1 kcal = 4.184 kJ.[^chem5]

> [!tip] In plain words
> Tight binding means a small $K_d$, hence a very negative $\Delta G^\circ$. The same number splits into a heat part, $\Delta H^\circ$, and a disorder part, $-T\Delta S^\circ$: two ligands can bind equally well for different reasons.

## Why it matters

- **The target of compound optimization.** From hit to lead to optimized lead, medicinal chemistry improves affinity step by step ([[Drug Discovery]]);[^hughes] each step is a $\Delta\Delta G$, and the rule of 1.36 kcal/mol per log unit converts it to fold changes in $K_d$.
- **Calorimetry gives the split.** One isothermal titration measures the binding constant and the heat of binding, hence $\Delta G$, $\Delta H$ and $-T\Delta S$ ([[Calorimetry]]).[^wiseman]
- **Hit selection.** Ligand efficiency, $-\Delta G$ per heavy atom, compares small fragments with large hits.[^hopkins]
- **Prediction.** [[Molecular Docking]] scores, end-point estimates and alchemical free-energy calculations with a [[Force Field]] all try to predict $\Delta G_\text{bind}$; knowing what it contains tells what each method leaves out.[^frenkel]
- **Variants and mutations.** A missense mutation in a binding site acts through a $\Delta\Delta G$ of binding, the quantity stability and affinity predictors estimate ([[Gibbs Free Energy]]).

## Core (L2)

### What the enthalpy and the entropy contain

$\Delta H_\text{bind}$ is the heat released by binding: contacts formed between the partners (hydrogen bonds, [[Lennard-Jones Potential|van der Waals contacts]], salt bridges) **minus** the contacts each partner had with water and that binding breaks. $-T\Delta S_\text{bind}$ collects changes in freedom: the ligand loses translational and rotational freedom and often flexibility (unfavourable), while ordered water released from nonpolar surfaces ([[Hydrophobic Effect]]) and counter-ions released from charged surfaces ([[Debye Length]]) gain freedom (favourable).[^dill27] Both terms are therefore differences between two states of a solution, not properties of the complex alone.

![[binding-thermodynamic-signatures.svg]]

The figure shows why the split matters: three ligands with the same $K_d$ (50 nM, $\Delta G = -9.96$ kcal/mol) can bind for opposite reasons. Ligand A pays an entropic price for many good contacts; ligand C makes few new contacts but releases water. The **thermodynamic signature** ($\Delta G$, $\Delta H$, $-T\Delta S$) is invisible in an affinity assay and visible in calorimetry.

### Measuring the split

- **Isothermal titration calorimetry (ITC).** Injecting ligand into protein and measuring the heat of each injection gives, from one experiment, the binding constant and the heat of binding:[^wiseman] $\Delta G$ from $K$, $\Delta H$ directly, then $-T\Delta S = \Delta G - \Delta H$ by subtraction ([[Calorimetry]]).
- **Van 't Hoff analysis.** Measure $K$ at several temperatures. From $\Delta G^\circ = -RT\ln K_a$ and $\Delta G^\circ = \Delta H^\circ - T\Delta S^\circ$, $\ln K_a = -\Delta H^\circ/RT + \Delta S^\circ/R$, so the slope of $\ln K_a$ against $1/T$ is $-\Delta H^\circ/R$ (Exercise 2). If binding changes the heat capacity ($\Delta C_p \neq 0$), $\Delta H(T) = \Delta H(T_0) + \Delta C_p (T - T_0)$ and the plot curves; calorimetric and van 't Hoff enthalpies then disagree unless $\Delta C_p$ is included.

### Enthalpy-entropy compensation

Across series of related ligands, or of mutants, measured $\Delta H$ and $T\Delta S$ often change by large amounts in opposite directions while $\Delta G$ changes little: **enthalpy-entropy compensation**.[^chodera] A tighter contact (more negative $\Delta H$) restricts motion (more negative $\Delta S$), which makes a partial trade-off physically plausible. But the evidence for strong compensation is weak once measurement errors are taken into account:[^chodera] $T\Delta S$ is not measured but computed as $\Delta H - \Delta G$, and $\Delta G$ is usually known more precisely than $\Delta H$, so any error in $\Delta H$ reappears with the opposite sign in $-T\Delta S$. A toy simulation (code below) with **independent** true $\Delta H$ and $-T\Delta S$ produces a measured correlation of −0.71 from noise alone. Practical consequence: optimize $\Delta G$, and treat a single $\Delta H$/$T\Delta S$ split with caution.[^chodera]

### Ligand efficiency and the standard state

**Ligand efficiency** is $\text{LE} = -\Delta G^\circ_\text{bind}/N_\text{heavy}$, the binding free energy per non-hydrogen atom, proposed to compare hits of different sizes.[^hopkins] A 100 µM fragment with 12 heavy atoms ($\Delta G = -5.46$ kcal/mol, LE = 0.45) is more efficient than a 10 nM lead with 38 (−10.91 kcal/mol, LE = 0.29): the fragment is a better starting point per atom added.

The number depends on a convention. $\Delta G^\circ = RT\ln(K_d/c^\circ)$ changes by $RT\ln(c^\circ_1/c^\circ_2)$ when the standard concentration changes, the same amount for every compound, so differences $\Delta\Delta G$ are convention-free but $\Delta G^\circ$ itself is not. A ratio such as LE inherits the convention: with $c^\circ = 1$ mM the same two compounds have LE 0.11 and 0.18, and the ranking flips (code below). Sizes and ratios built on $\Delta G^\circ$ must state $c^\circ$.

## Advanced (L3)

### Where the standard-state term comes from

The lattice model of ligand-receptor binding ([[Boltzmann Distribution#Core (L1)]], [[Two-State Model]]) divides the solution into sites of volume $v$, so that $c_0 = 1/v$ is the concentration of one ligand per site. The bound probability is $p = (c/c_0)e^{-\Delta\varepsilon/k_BT}/[1 + (c/c_0)e^{-\Delta\varepsilon/k_BT}]$, where $\Delta\varepsilon$ is the energy of the ligand in the site minus its energy in solution.[^pboc7] Half occupancy gives $K_d = c_0\, e^{\Delta\varepsilon/k_BT}$, so per mole

$$\Delta G^\circ_\text{bind} = N_A\Delta\varepsilon + RT\ln\frac{c_0}{c^\circ}.$$

> [!tip] In plain words
> The first term is how well the ligand sticks to the site. The second is the price of pinning it there: the smaller the volume of the site, the larger $c_0$, and the higher the price.

The first term is the binding energy proper; the second is the **translational entropy** the ligand loses by being confined to one site instead of a volume $1/c^\circ$. With $v = 1$ nm³ (illustrative), $c_0 = 1.66$ M and the second term is only +0.30 kcal/mol, but it is the term that makes $K_d$ depend on how the solution is counted. In the full statistical treatment, $K_a$ is a ratio of configurational integrals of complex and free partners ([[Partition Function]]), and the standard concentration enters through the volume in which the free ligand moves.

### Thermodynamic cycles and $\Delta\Delta G$

Free energy is a state function, so around any closed cycle the changes sum to zero ([[Gibbs Free Energy]]). For two ligands A and B:

```mermaid
flowchart LR
  PA["P + A (solution)"] -->|"ΔG_bind(A)"| CA["P·A"]
  PB["P + B (solution)"] -->|"ΔG_bind(B)"| CB["P·B"]
  PA -->|"ΔG_mut, solvent: A → B"| PB
  CA -->|"ΔG_mut, complex: A → B"| CB
```

$$\Delta\Delta G_\text{bind} = \Delta G_\text{bind}(B) - \Delta G_\text{bind}(A) = \Delta G_\text{mut}^\text{complex} - \Delta G_\text{mut}^\text{solvent}.$$

> [!tip] In plain words
> A change in free energy depends only on the start and the end, not on the path. So the difference between two bindings can be reached by another route: turn A into B inside the complex, turn A into B in water, and subtract.

The vertical legs are physical binding events, slow to simulate; the horizontal legs turn A into B in the computer ("alchemically"), once in water and once in the site. The same cycle relates a protein mutation's effect on binding to its effect on the free and bound protein.

### Why a docking score is not $\Delta G$

A docking score evaluates one pose with interaction terms such as Lennard-Jones, Coulomb and hydrogen-bond terms, plus approximations for desolvation ([[Molecular Docking]]). It describes the energy of a single structure, mostly the "contacts made" half of $\Delta H$. It omits, or only approximates, the contacts each partner had with water, the averaging over all the states of the complex and of the free partners, and the entropy terms above. Scores are therefore built to rank poses and compounds quickly, not to reproduce $\Delta G_\text{bind}$ to the kcal/mol.

## Frontier (M1)

### Free-energy perturbation

Alchemical legs are computed by **free-energy perturbation** (Zwanzig): for two states A and B of a system with potential energies $U_A$ and $U_B$,[^frenkel]

$$\Delta G_{A\to B} = -k_BT\ln\left\langle e^{-(U_B - U_A)/k_BT}\right\rangle_A,$$

an average over configurations sampled in state A. The exponential average is dominated by rare configurations where $U_B - U_A$ is low. If $\Delta U$ is Gaussian with mean $\mu$ and standard deviation $s$ (in $k_BT$), the exact answer is $\mu - s^2/2$ (Exercise 6); with $\mu = s = 2\ k_BT$, 100 samples give +0.96 $k_BT$ instead of 0, and it takes about $10^4$ to converge (code below). Practical calculations therefore split A → B into many small steps with overlapping distributions and run the cycle above for relative binding free energies between close analogues,[^frenkel] exactly the comparisons made during lead optimization ([[Drug Discovery]]).

> [!tip] In plain words
> Run the simulation in state A. For each snapshot, ask what the energy would be in state B, turn the difference into a weight, and average the weights. The logarithm of the average, times $-k_BT$, is the free energy of the change.

### Absolute versus relative

Relative calculations ($\Delta\Delta G$ between analogues) let errors cancel along the cycle. Absolute binding free energies require decoupling the whole ligand from its surroundings, and the confinement of the ligand brings back the $RT\ln(c_0/c^\circ)$ term of the lattice model in a continuous form. In both cases the accuracy is limited by the force field and by how well protein and water motions are sampled; computed values are best compared with experiment as free energies, which are measured more reliably than their enthalpy-entropy split.[^chodera]

## Mathematical representation

- $K_d$ (M), $K_a = 1/K_d$; $c^\circ$ standard concentration (1 M); $R = N_Ak_B$; $T$ (K).
- **Definition**: $\Delta G^\circ_\text{bind} = RT\ln(K_d/c^\circ) = -RT\ln(K_ac^\circ) = \Delta H^\circ - T\Delta S^\circ$.
- **Van 't Hoff**: $\dfrac{d\ln K_a}{d(1/T)} = -\dfrac{\Delta H^\circ}{R}$; with $\Delta C_p$: $\Delta H(T) = \Delta H(T_0) + \Delta C_p(T - T_0)$, $\Delta S(T) = \Delta S(T_0) + \Delta C_p\ln(T/T_0)$.
- **Change of standard state**: $\Delta G^\circ_{c_2} = \Delta G^\circ_{c_1} + RT\ln(c_1/c_2)$.
- **Ligand efficiency**: $\text{LE} = -\Delta G^\circ_\text{bind}/N_\text{heavy}$.
- **Lattice model**: $K_d = c_0e^{\Delta\varepsilon/k_BT}$, $c_0 = 1/v$.
- **Cycle**: $\Delta\Delta G_\text{bind} = \Delta G^\text{complex}_\text{mut} - \Delta G^\text{solvent}_\text{mut}$.
- **Zwanzig**: $\Delta G = -k_BT\ln\langle e^{-\Delta U/k_BT}\rangle_A$; Gaussian $\Delta U$: $\Delta G = \mu - s^2/2k_BT$.

## Computational representation

```python
import math
import numpy as np

R = 8.314462618e-3        # kJ/(mol K)
KCAL = 4.184              # kJ per thermochemical kcal


def dg_bind(kd, T=298.15, c0=1.0):
    """Standard binding free energy (kcal/mol) from Kd (M) at standard concentration c0 (M)."""
    return R * T * math.log(kd / c0) / KCAL


def signature(kd, dh, T=298.15):
    """ITC result (Kd in M, dH in kcal/mol) -> dG, dH, -T dS in kcal/mol."""
    dg = dg_bind(kd, T)
    return dg, dh, dg - dh


def ligand_efficiency(kd, heavy_atoms, c0=1.0):
    """-dG per heavy (non-hydrogen) atom, kcal/mol."""
    return -dg_bind(kd, c0=c0) / heavy_atoms


for name, kd, dh in (("A", 50e-9, -14.0), ("B", 50e-9, -8.0), ("C", 50e-9, -2.0)):   # invented ITC data
    dg, dh, mtds = signature(kd, dh)
    print(f"ligand {name}: dG = {dg:6.2f}, dH = {dh:6.2f}, -TdS = {mtds:+6.2f} kcal/mol")

for name, kd, n in (("fragment", 100e-6, 12), ("lead", 10e-9, 38)):                   # invented
    print(f"{name:8}: dG = {dg_bind(kd):6.2f} kcal/mol, LE = {ligand_efficiency(kd, n):.2f} (c0 = 1 M), "
          f"{ligand_efficiency(kd, n, c0=1e-3):.2f} (c0 = 1 mM)")

# Compensation from measurement error alone (toy): true dH and -TdS independent
rng = np.random.default_rng(0)
n = 200
dh_true = rng.normal(-8, 1, n)
mtds_true = rng.normal(-2, 1, n)
dg_meas = dh_true + mtds_true + rng.normal(0, 0.1, n)   # dG from the affinity: precise
dh_meas = dh_true + rng.normal(0, 1.5, n)                # dH from the heat: noisier (assumed)
mtds_meas = dg_meas - dh_meas                            # -TdS is computed, not measured
print(f"corr(dH, -TdS): true {np.corrcoef(dh_true, mtds_true)[0, 1]:+.2f}, "
      f"measured {np.corrcoef(dh_meas, mtds_meas)[0, 1]:+.2f}; "
      f"spread of dG {dg_meas.std():.2f} vs dH {dh_meas.std():.2f} kcal/mol")

# Zwanzig free energy perturbation on a toy Gaussian energy gap (units of kT)
mu, s = 2.0, 2.0                                         # exact answer: mu - s^2 / 2 = 0
for m in (100, 10_000, 1_000_000):
    du = rng.normal(mu, s, m)
    print(f"FEP with {m:>9,} samples: dG = {-np.log(np.mean(np.exp(-du))):+.2f} kT (exact 0.00)")
```

```text
ligand A: dG =  -9.96, dH = -14.00, -TdS =  +4.04 kcal/mol
ligand B: dG =  -9.96, dH =  -8.00, -TdS =  -1.96 kcal/mol
ligand C: dG =  -9.96, dH =  -2.00, -TdS =  -7.96 kcal/mol
fragment: dG =  -5.46 kcal/mol, LE = 0.45 (c0 = 1 M), 0.11 (c0 = 1 mM)
lead    : dG = -10.91 kcal/mol, LE = 0.29 (c0 = 1 M), 0.18 (c0 = 1 mM)
corr(dH, -TdS): true -0.06, measured -0.71; spread of dG 1.37 vs dH 1.84 kcal/mol
FEP with       100 samples: dG = +0.96 kT (exact 0.00)
FEP with    10,000 samples: dG = +0.03 kT (exact 0.00)
FEP with 1,000,000 samples: dG = -0.00 kT (exact 0.00)
```

The error magnitudes of the compensation toy are assumptions chosen to show the mechanism, not measured ITC uncertainties.

## Worked example

> [!example] Reading an ITC result (invented data)
> A kinase inhibitor titrated at 25 °C gives $K_d = 50$ nM and $\Delta H = -14.0$ kcal/mol.
> 1. **Free energy**: $RT = 0.5925$ kcal/mol; $\Delta G = 0.5925 \times \ln(5 \times 10^{-8}) = 0.5925 \times (-16.81) = -9.96$ kcal/mol.
> 2. **Entropy term**: $-T\Delta S = \Delta G - \Delta H = -9.96 + 14.0 = +4.04$ kcal/mol: binding costs entropy and is enthalpy-driven (ligand A of the figure).
> 3. **Per log unit**: $9.96/1.364 = 7.3$ log units of affinity relative to 1 M, i.e. $K_d = 10^{-7.3}$ M, consistent.
> 4. **An analogue** with an extra methyl gains a factor of 5 in affinity: $\Delta\Delta G = -RT\ln 5 = -0.95$ kcal/mol. If its measured $\Delta H$ is −11.5 kcal/mol, $-T\Delta S$ goes from +4.04 to +0.59: an apparent "entropy gain" of 3.4 kcal/mol. If each $\Delta H$ were uncertain by 1 kcal/mol (an assumption for the example), that split would hardly be established, while the $\Delta\Delta G$ from the two affinities is solid.[^chodera]

## Common misconceptions

> [!warning] "A more negative $\Delta H$ means tighter binding"
> Affinity is set by $\Delta G$ alone. Ligands A and C of the figure differ by 12 kcal/mol in $\Delta H$ and bind equally well.

> [!warning] "$\Delta G^\circ_\text{bind}$ is an absolute property of the complex"
> It depends on the standard concentration: changing $c^\circ$ from 1 M to 1 mM shifts every value by $RT\ln 1000 = 4.09$ kcal/mol. Differences between compounds are convention-free; ratios such as ligand efficiency are not.

> [!warning] "A straight line of $\Delta H$ against $T\Delta S$ proves compensation"
> $T\Delta S$ is computed from $\Delta H$, so their errors are correlated; with a narrow range of $\Delta G$ any data set falls near a line of slope 1.[^chodera] The toy simulation gives a strong correlation from independent true values.

> [!warning] "The docking score is the binding free energy in kcal/mol"
> It is a fast estimate built from single-pose interaction energies and approximate solvation; it ranks poses, it does not average over states or count entropy properly ([[Molecular Docking]]).

## Exercises

> [!question] Exercise 1 (L2)
> ITC at 25 °C: $K_d = 2$ µM, $\Delta H = -3.0$ kcal/mol. Compute $\Delta G$ and $-T\Delta S$, and say what drives binding.

> [!success]- Solution
> $\Delta G = 0.5925 \ln(2 \times 10^{-6}) = -7.77$ kcal/mol; $-T\Delta S = -7.77 + 3.0 = -4.77$ kcal/mol. Both terms favour binding, the entropic one more: the pattern expected when binding buries nonpolar surface and releases water ([[Hydrophobic Effect]]).

> [!question] Exercise 2 (L2)
> A complex has $K_d = 20$ nM at 15 °C and 80 nM at 35 °C. Assuming constant $\Delta H$, compute it by van 't Hoff. Is binding exothermic?

> [!success]- Solution
> $\Delta H = -R\,\dfrac{\ln(K_{a,2}/K_{a,1})}{1/T_2 - 1/T_1} = -8.314 \times 10^{-3} \times \dfrac{\ln(1/4)}{1/308.15 - 1/288.15} = -51.2$ kJ/mol $= -12.2$ kcal/mol. Exothermic: binding weakens on heating ([[Le Chatelier's Principle]]). With $\Delta C_p \neq 0$, two temperatures give only an average over the interval.

> [!question] Exercise 3 (L2)
> Compound X: $K_d = 1$ µM, 20 heavy atoms. Compound Y: $K_d = 1$ nM, 35 heavy atoms. Compute their ligand efficiencies with $c^\circ = 1$ M and with $c^\circ = 1$ mM. Which is "more efficient"?

> [!success]- Solution
> $c^\circ = 1$ M: X: $8.18/20 = 0.41$; Y: $12.27/35 = 0.35$ kcal/mol per heavy atom, X wins. $c^\circ = 1$ mM: X: $4.09/20 = 0.20$; Y: $8.18/35 = 0.23$, Y wins. The ranking depends on an arbitrary unit, because subtracting the same $RT\ln 1000$ from both $\Delta G$ values and then dividing by different atom counts is not a uniform rescaling. LE is a useful heuristic at a fixed convention (1 M), not a physical quantity.[^hopkins]

> [!question] Exercise 4 (L3)
> An alchemical calculation turns ligand A into B: +3.2 kcal/mol in the binding site, +1.8 kcal/mol in water (invented). Compute $\Delta\Delta G_\text{bind}$ and the ratio $K_d(B)/K_d(A)$ at 25 °C.

> [!success]- Solution
> $\Delta\Delta G = 3.2 - 1.8 = +1.4$ kcal/mol: B binds more weakly. $K_d(B)/K_d(A) = e^{1.4/0.5925} = 10.6$. Neither leg is a binding process, yet their difference is the change in binding free energy: the cycle closes.

> [!question] Exercise 5 (L3, Python)
> Repeat the compensation toy with $\Delta H$ errors of 0.3, 1.5 and 3.0 kcal/mol (same true values, $\Delta G$ error 0.1). How does the apparent correlation between $\Delta H$ and $-T\Delta S$ change?

> [!success]- Solution
> ```python
> import numpy as np
>
> rng = np.random.default_rng(0)
> n = 200
> dh_true = rng.normal(-8, 1, n)
> mtds_true = rng.normal(-2, 1, n)
> for err in (0.3, 1.5, 3.0):
>     dg_meas = dh_true + mtds_true + rng.normal(0, 0.1, n)
>     dh_meas = dh_true + rng.normal(0, err, n)
>     print(f"dH error {err} kcal/mol: corr(dH, -TdS) = {np.corrcoef(dh_meas, dg_meas - dh_meas)[0, 1]:+.2f}")
> ```
> Output: −0.13, −0.70, −0.90. The true quantities are independent; the anticorrelation grows with the $\Delta H$ error, because the same error enters $-T\Delta S = \Delta G - \Delta H$ with the opposite sign. Before calling a trend "compensation", compare it with this null model.[^chodera]

> [!question] Exercise 6 (M1)
> Show that if $\Delta U$ is Gaussian with mean $\mu$ and variance $s^2$ (energies in $k_BT$), the Zwanzig formula gives $\Delta G = \mu - s^2/2$. Why does a finite sample overestimate $\Delta G$ when $s$ is large?

> [!success]- Solution
> $\langle e^{-\Delta U}\rangle = \int \frac{e^{-(x - \mu)^2/2s^2}}{\sqrt{2\pi}s}e^{-x}dx = e^{-\mu + s^2/2}$ (complete the square), so $\Delta G = -\ln\langle e^{-\Delta U}\rangle = \mu - s^2/2$. The average is dominated by values near $x = \mu - s^2$, that is $s$ standard deviations below the mean; for $s = 2$ these occur with probability about 2 %, and a small sample under-represents them, so the average of $e^{-\Delta U}$ is too small and $\Delta G$ too high (+0.96 instead of 0 with 100 samples). Hence the many small steps of practical FEP.

## Mastery checklist

- [ ] 1 Recognized: I can write $\Delta G^\circ_\text{bind} = RT\ln(K_d/c^\circ) = \Delta H - T\Delta S$ and convert between kJ/mol, kcal/mol and $K_d$.
- [ ] 2 Understood: I can explain what enthalpy and entropy of binding contain, how ITC and van 't Hoff measure them, and why the standard state matters.
- [ ] 3 Practiced: I can compute thermodynamic signatures, ligand efficiencies and cycle $\Delta\Delta G$ values, and reproduce the compensation null model in Python.
- [ ] 4 Applied: I analysed real ITC data or published affinities of a compound series, or compared docking scores with measured $\Delta G$ values.
- [ ] 5 Explained: I can teach the lattice-model origin of the standard-state term, the logic of alchemical cycles and FEP, and the pitfalls of enthalpy-entropy compensation.

## References

[^dill27]: [[Molecular Driving Forces (Dill)]], 2nd ed. (2010), ch. 27 "Adsorption, Binding, and Catalysis" (binding equilibria, binding free energies and their thermodynamic components).
[^pboc7]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), ch. 7 "Two-State Systems: From Ion Channels to Cooperative Binding" (lattice model of ligand-receptor binding: probability of the bound state from the energy difference and the concentration relative to a reference concentration).
[^wiseman]: [[Wiseman 1989 - Rapid Measurement of Binding Constants and Heats of Binding Using a New Titration Calorimeter]], *Analytical Biochemistry* 179(1):131-137 (binding constant and heat of binding from one titration).
[^chodera]: [[Chodera 2013 - Entropy-Enthalpy Compensation - Role and Ramifications in Biomolecular Ligand Recognition and Design]], *Annual Review of Biophysics* 42:121-142 (opposite variation of $\Delta H$ and $T\Delta S$ with little change in $\Delta G$; weak evidence for severe compensation given correlated measurement errors; advice to focus on free energies).
[^hopkins]: [[Hopkins 2004 - Ligand Efficiency - A Useful Metric for Lead Selection]], *Drug Discovery Today* 9(10):430-431 (binding free energy per heavy atom to prioritize hits).
[^hughes]: [[Hughes 2011 - Principles of Early Drug Discovery]], *British Journal of Pharmacology* 162(6):1239-1249 (hit to lead and lead optimization).
[^frenkel]: [[Understanding Molecular Simulation (Frenkel)]], 2nd ed. (2002), treatment of free energy calculations (perturbation formula and staged transformations) (cited at book level; chapter not verified).
[^chem5]: [[Chemistry 2e (OpenStax)]], ch. 5 "Thermochemistry" (the calorie, 1 cal = 4.184 J).
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA: molar gas constant $R = 8.314\,462\,618$ J mol⁻¹ K⁻¹.
