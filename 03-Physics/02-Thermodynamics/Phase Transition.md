---
aliases:
  - Phase Change
  - First-Order Transition
  - Latent Heat
  - Cooperative Transition
  - Melting Transition
  - Transition de phase
tags:
  - type/concept
  - domain/physics
  - domain/chemistry
  - domain/biology
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Gibbs Free Energy]]"
  - "[[Thermodynamic Entropy]]"
  - "[[Heat Capacity]]"
  - "[[Enthalpy]]"
  - "[[Helmholtz Free Energy]]"
related:
  - "[[Two-State Model]]"
  - "[[Helix-Coil Transition]]"
  - "[[Ising Model]]"
  - "[[Cooperativity]]"
  - "[[Van 't Hoff Equation]]"
  - "[[Calorimetry]]"
  - "[[Chemical Potential]]"
  - "[[Lipid Bilayer]]"
  - "[[DNA]]"
  - "[[Protein Folding]]"
projects: []
sources:
  - "[[Molecular Driving Forces (Dill)]]"
  - "[[Chemistry 2e (OpenStax)]]"
  - "[[University Physics (OpenStax)]]"
  - "[[Biochemistry (Berg)]]"
  - "[[Zimm 1959 - Theory of the Phase Transition Between Helix and Random Coil in Polypeptide Chains]]"
  - "[[Banani 2017 - Biomolecular Condensates - Organizers of Cellular Biochemistry]]"
---

# Phase Transition

> [!abstract]
> A phase transition is the switch of a system between two states of matter, such as ice and water, at a sharp transition temperature where both have the same free energy; molecules such as membranes, DNA and proteins show smaller, cooperative versions of it, and the size of the cooperative unit sets how sharp their melting is.

## Definition

A **phase transition** is the conversion of a system from one phase (a region with uniform macroscopic properties: solid, liquid, gas, gel, fluid) to another when a control variable such as temperature or pressure crosses a transition value.[^dill25][^chem103] At the transition the two phases coexist, with equal molar Gibbs free energies (equal [[Chemical Potential|chemical potentials]]). In a **first-order** transition, such as melting or boiling, the entropy and volume, first derivatives of $G$, change discontinuously, so the transition absorbs a **latent heat** $L = \Delta H_{\text{trans}} = T_{\text{trans}}\Delta S_{\text{trans}}$ at constant temperature.[^up][^chem103] In a **continuous** transition there is no latent heat; the singularity appears in second derivatives, such as the heat capacity.[^dill25]

## Why it matters

- **DNA melting.** Strand separation on heating is the denaturation step of every [[Polymerase Chain Reaction|PCR]] cycle, and melting temperatures set primer design and hybridization stringency ([[Van 't Hoff Equation]], [[Nucleic Acid Hybridization]]).
- **Protein stability.** Small proteins unfold in one cooperative step; a mutation or a ligand that shifts the melting temperature reports a change in stability ([[Two-State Model]], [[Calorimetry]]).
- **Membrane fluidity.** A bilayer is either a rigid gel or a fluid, depending on temperature and lipid composition, and cells tune that composition to keep their membranes fluid ([[Lipid Bilayer]]).[^berg]
- **Organization of the cytoplasm.** Membraneless compartments form by phase separation (Frontier).[^banani]
- **The same mathematics as sequence models.** Cooperative chains are solved with transfer matrices, the dynamic programming of the HMM forward algorithm ([[Ising Model]], [[Helix-Coil Transition]]).

## Core (L2)

### First-order transitions and latent heat

For each phase, $G(T)$ falls with temperature with slope $-S$ ($dG = -S\,dT$ at constant $P$, [[Helmholtz Free Energy#Core (L2)]]). The liquid has the larger entropy, so its line falls faster and crosses the solid's at $T_m$: below $T_m$ the solid has the lower $G$, above it the liquid. With $\Delta S = \Delta H/T_m$ (because $\Delta G = 0$ at $T_m$), near the transition

$$\Delta G(T) = \Delta H - T\Delta S \approx \Delta H\left(1 - \frac{T}{T_m}\right).$$

> [!tip] In plain words
> Melting costs enthalpy and is rewarded by entropy, and the reward $T\Delta S$ grows with temperature until the two cancel at $T_m$. At a temperature 1 % below $T_m$ (in kelvins), melting still costs about 1 % of $\Delta H$; above $T_m$ the sign flips.

At $T_m$ itself, heat added to a macroscopic sample melts more of it instead of warming it: the enthalpy $H(T)$ jumps by $L$, and the heat capacity $C_p = \partial H/\partial T$ becomes an infinitely narrow spike of area $L$ ([[Heat Capacity]]). For ice, $L = 6.01$ kJ/mol,[^chem] so $\Delta S_{\text{fus}} = 6010/273.15 = 22.0$ J mol⁻¹ K⁻¹ ([[Thermodynamic Entropy]]). Pressure shifts transition temperatures in proportion to the volume change, as the Clausius-Clapeyron equation expresses for vaporization.[^chem103]

### Cooperative transitions in molecules

A protein or a short DNA duplex is not a macroscopic phase: it is one small system switching between two states, folded and unfolded, paired and unpaired. Its melted fraction follows the two-state equilibrium $f = 1/(1 + e^{\Delta G/RT})$, which changes smoothly over a temperature range of width about $2\ln 9\,RT_m^2/\Delta H$ ([[Van 't Hoff Equation]]). The larger the enthalpy of the unit that switches as a whole, the sharper the curve.

A simple model makes the link with true phase transitions: let **cooperative units** of $n$ molecules melt all together, each molecule contributing $\Delta h$, so the unit's enthalpy is $n\Delta h$. Per mole of molecules, the excess heat capacity is $C_{\text{ex}} = \Delta h\,df/dT$:

![[phase-transition-cooperative-sharpening.svg]]

| $n$ | Unit enthalpy (kJ/mol) | 10-90 % width (K) | Peak $C_{\text{ex}}$ (kJ mol⁻¹ K⁻¹) |
|---:|---:|---:|---:|
| 1 | 35 | 105.8 | 0.4 |
| 10 | 350 | 10.3 | 3.7 |
| 100 | 3500 | 1.03 | 37.4 |
| 1000 | 35 000 | 0.10 | 373.6 |

(Invented $\Delta h = 35$ kJ/mol and $T_m = 314$ K; code below.) The width falls as $1/n$, the peak grows as $n$, and the area stays $\Delta h$: as $n \to \infty$ the curve becomes the step and the spike of a first-order transition. Conversely, the ratio of the enthalpy deduced from the **shape** of the transition ($\Delta H_{vH} = n\Delta h$) to the enthalpy measured as **heat** ($\Delta H_{\text{cal}} = \Delta h$ per molecule) gives the size of the cooperative unit ([[Calorimetry]], [[Partition Function#Core (L2)]]).

### Bio: membranes, DNA and proteins

```mermaid
flowchart LR
    A["Lipid bilayer<br/>gel ⇌ fluid<br/>many lipids per unit"] --- K["cooperative melting<br/>sharpness ∝ unit enthalpy"]
    B["DNA duplex<br/>paired ⇌ separated strands<br/>two-state (short) or helix-coil (long)"] --- K
    C["Small protein<br/>folded ⇌ unfolded<br/>unit = whole molecule"] --- K
```

- **Lipid membrane melting.** On heating, a bilayer changes from a rigid, ordered gel to a fluid state abruptly around a melting temperature, which is lower for shorter fatty acid chains and for chains with cis double bonds; bacteria such as *E. coli* adjust the proportion of unsaturated chains to their growth temperature, keeping their membranes fluid.[^berg] Many lipids melt together, so the transition is sharp: the worked example estimates its cooperative unit ([[Lipid Bilayer]]).
- **DNA melting.** Heating separates the two strands; the melting is followed by the rise of absorbance at 260 nm, and G-C-rich DNA melts at higher temperature.[^berg] A short duplex melts two-state and, being bimolecular, with a melting temperature that depends on strand concentration ([[Van 't Hoff Equation]]). A long molecule is a chain of coupled base pairs: its helix-coil transition, in the Zimm-Bragg treatment, is sharp but continuous ([[Helix-Coil Transition]]).[^zimm]
- **Two-state protein unfolding.** In a small single-domain protein the whole chain is the cooperative unit: partly unfolded intermediates are not populated, every probe reports the same curve, and the van 't Hoff and calorimetric enthalpies agree ([[Two-State Model]], [[Calorimetry]]). Unlike ice, an unfolding protein has a large heat-capacity change, so its $\Delta G$ curves down and the model predicts unfolding on cooling as well ([[Heat Capacity#Deeper (L2)]]).

## Advanced (L3)

- **Why a molecule has no true phase transition.** A discontinuity requires an infinite system. A one-dimensional chain with nearest-neighbor coupling, however strong, changes continuously at any $T > 0$ ([[Ising Model]]); in the Zimm-Bragg model a small helix-initiation factor makes helices long and the transition sharp, but never discontinuous.[^zimm][^dill26] "Melting" of DNA and proteins is a cooperative transition, borrowed vocabulary.
- **Order parameter and Landau theory.** Describe the state by an order parameter $m$ (fraction ordered, magnetization) and expand the free energy near the transition:[^dill26]
$$F(m) = F_0 + a(T - T_c)\,m^2 + b\,m^4, \qquad a, b > 0.$$
Above $T_c$ the minimum is $m = 0$; below, $m^{*2} = a(T_c - T)/2b$, growing continuously from zero. Then $F_{\min} = F_0 - a^2(T_c - T)^2/4b$: the entropy $S = -\partial F/\partial T$ is continuous at $T_c$ (no latent heat), while $C = -T\,\partial^2F/\partial T^2$ jumps by $T_ca^2/2b$, a continuous transition. A cubic term in $F(m)$ lets the minimum jump discontinuously from $m = 0$ to a finite value: a first-order transition. Minimizing a free energy over an order parameter is the same move as in [[Helmholtz Free Energy#Core (L2)]].
  > [!tip] In plain words
  > Picture the curve of $F$ against $m$. Above $T_c$, both terms rise on each side of $m = 0$: one valley, no order. Below $T_c$, the first term turns negative, the middle becomes a bump, and two valleys appear, one on each side.
- **Real samples.** Mixtures, impurities and small domains melt over a range of temperature: the sharp limit of the table belongs to pure, large systems.

## Frontier (M1)

**Phase separation in the cell.** Many compartments of eukaryotic cells have no membrane: they are **biomolecular condensates**, micron-scale assemblies that concentrate proteins and nucleic acids, behave as phase-separated liquids and are enriched in multivalent molecules, whose many interaction sites let them form networks.[^banani] The thermodynamics is that of a first-order demixing transition in concentration. In the simplest picture of one component in a solvent, above a saturation concentration $c_{\text{sat}}$ the solution splits into a dilute phase at $c_{\text{sat}}$ and a dense phase at $c_{\text{dense}}$, with equal chemical potentials in both ([[Chemical Potential]]). Conservation of molecules gives the **lever rule** for the volume fraction of droplets:

$$\phi = \frac{c_{\text{tot}} - c_{\text{sat}}}{c_{\text{dense}} - c_{\text{sat}}}.$$

> [!tip] In plain words
> Take how far the total concentration is above saturation, and divide by the full gap between the dense and dilute phases. With a total of 3, saturation at 1 and droplets at 101, the droplets fill 2/100, or 2 %, of the volume.

Adding protein grows the droplets but leaves the dilute concentration at $c_{\text{sat}}$: phase separation buffers concentration (Exercise 6). Because multivalency drives condensation, which proteins can form condensates is partly a sequence question (how many interaction modules, how they are spaced), one that sequence analysis can address.

## Mathematical representation

- **Coexistence:** $G_\alpha(T, P) = G_\beta(T, P)$ per mole ($\mu_\alpha = \mu_\beta$) at the transition; $\Delta G(T) \approx \Delta H(1 - T/T_m)$ nearby.
- **Latent heat:** $L = \Delta H_{\text{trans}} = T_m\,\Delta S_{\text{trans}}$.
- **Clausius-Clapeyron:** $dP/dT = \Delta H_{\text{trans}}/(T\,\Delta V_{\text{trans}})$ along the coexistence line.
- **Classification:** first order if $S = -\partial G/\partial T$ or $V = \partial G/\partial P$ jump; continuous if they do not and $C_p = -T\,\partial^2 G/\partial T^2$ is singular.
- **Cooperative unit of $n$ molecules:** $f(T) = \left[1 + e^{(n\Delta h/R)(1/T - 1/T_m)}\right]^{-1}$; $C_{\text{ex}} = \frac{n\Delta h^2}{RT^2}f(1 - f)$; peak $\approx n\Delta h^2/4RT_m^2$; area $\Delta h$; $n = \Delta H_{vH}/\Delta H_{\text{cal}}$.
- **Landau:** $F(m) = F_0 + a(T - T_c)m^2 + bm^4$.
- **Lever rule:** $\phi = (c_{\text{tot}} - c_{\text{sat}})/(c_{\text{dense}} - c_{\text{sat}})$.

## Computational representation

```python
import math

R = 8.314462618  # J/(mol K), CODATA (exact)


def melted_fraction(T: float, Tm: float, dh: float, n: int) -> float:
    """Cooperative-unit model: n molecules melt together, dh = enthalpy per molecule (J/mol)."""
    return 1 / (1 + math.exp(n * dh / R * (1 / T - 1 / Tm)))


def excess_cp(T: float, Tm: float, dh: float, n: int) -> float:
    """Excess heat capacity per mole of molecules: dh * df/dT (J mol-1 K-1)."""
    f = melted_fraction(T, Tm, dh, n)
    return dh * n * dh / (R * T ** 2) * f * (1 - f)


def width_10_90(Tm: float, dh_unit: float) -> float:
    """Temperature range over which f goes from 0.1 to 0.9 (exact, K)."""
    d = R * math.log(9) / dh_unit
    return 1 / (1 / Tm - d) - 1 / (1 / Tm + d)


Tm, dh = 314.0, 35e3          # invented lipid-like transition: 41 C, 35 kJ per mol of molecules
print(" n   dH_unit (kJ/mol)  width 10-90 % (K)  Cp peak (kJ/mol/K)")
for n in (1, 10, 100, 1000):
    print(f"{n:4d}  {n * dh / 1e3:10.0f}  {width_10_90(Tm, n * dh):14.2f}  "
          f"{excess_cp(Tm, Tm, dh, n) / 1e3:14.1f}")

# area under the peak = calorimetric enthalpy per molecule, whatever n
for n in (10, 100):
    Ts = [Tm - 40 + 0.001 * k for k in range(80001)]
    area = sum(excess_cp(t, Tm, dh, n) for t in Ts) * 0.001
    print(f"n = {n}: peak area = {area / 1e3:.2f} kJ/mol")
```

```text
 n   dH_unit (kJ/mol)  width 10-90 % (K)  Cp peak (kJ/mol/K)
   1          35          105.77             0.4
  10         350           10.30             3.7
 100        3500            1.03            37.4
1000       35000            0.10           373.6
n = 10: peak area = 35.00 kJ/mol
n = 100: peak area = 35.00 kJ/mol
```

## Worked example

> [!example] How many lipids melt together? (invented data)
> A suspension of a single synthetic lipid melts at $T_m = 314$ K; the melted fraction goes from 10 % to 90 % over 4.0 K, and calorimetry gives $\Delta H_{\text{cal}} = 35$ kJ per mole of lipid.
>
> 1. **Enthalpy from the shape.** Inverting the width formula: $\Delta H_{vH} = 2\ln 9\,RT_m^2/\Delta T = 2 \times 2.197 \times 8.314 \times 314^2/4.0 = 901$ kJ/mol.
> 2. **Cooperative unit.** $n = \Delta H_{vH}/\Delta H_{\text{cal}} = 901/35 = 25.7$: about 26 lipids switch together.
> 3. **Interpretation.** One lipid alone would melt over about 100 K (table, $n = 1$); the coupling between neighbors in the bilayer makes the transition about 26 times sharper. A two-state protein measured the same way gives $n \approx 1$: the whole molecule is the unit ([[Two-State Model]]).

## Common misconceptions

> [!warning] "Protein unfolding and DNA melting are phase transitions like the melting of ice"
> They are cooperative transitions of finite molecules: smooth, with a width set by the enthalpy of the cooperative unit, and, for a duplex, with a melting temperature that depends on concentration. Only the infinite-size limit has a discontinuity.

> [!warning] "A sample keeps warming while it melts"
> At a first-order transition the heat added goes into latent heat at constant temperature: a stirred ice-water mixture stays at 0 °C until the ice is gone.

> [!warning] "A sharp melting curve means a very stable molecule"
> Sharpness reflects the enthalpy of the cooperative unit; stability at 37 °C is $\Delta G$ at 37 °C. A highly cooperative molecule can melt sharply at a low temperature.

> [!warning] "$T_m$ is the temperature at which everything has melted"
> For a unimolecular transition $T_m$ is the midpoint, where half of the molecules are melted and $\Delta G = 0$; melting is complete only well above it.

## Exercises

> [!question] Exercise 1 (L2)
> How much heat melts 10.0 g of ice at 0 °C, and what is the entropy change of the water? ($L = 6.01$ kJ/mol, $M = 18.015$ g/mol.)

> [!success]- Solution
> $n = 10.0/18.015 = 0.555$ mol; $Q = 0.555 \times 6.01 = 3.34$ kJ, absorbed at constant temperature. $\Delta S = 3336/273.15 = 12.2$ J/K.

> [!question] Exercise 2 (L2)
> For the invented lipid ($\Delta h = 35$ kJ/mol, $T_m = 314$ K), compute $\Delta G$ per lipid at 37 °C and the melted fraction if lipids melted independently ($n = 1$) or in units of 26.

> [!success]- Solution
> $\Delta G = 35(1 - 310.15/314) = 0.429$ kJ/mol, about $0.17\,RT$. Independently: $f = 1/(1 + e^{0.166}) = 0.458$, nearly half melted. In units of 26: $f = 1/(1 + e^{26 \times 0.166}) = 0.013$, almost all gel. Cooperativity turns a small free-energy difference per molecule into an almost all-or-none state ([[Cooperativity]]).

> [!question] Exercise 3 (L2)
> From the table, how do the width and the peak height of $C_{\text{ex}}$ scale with $n$, and why does the peak area not depend on $n$?

> [!success]- Solution
> Width $\propto 1/n$ (it scales as $RT_m^2/n\Delta h$), height $\propto n$ ($n\Delta h^2/4RT_m^2$). The area is $\int\Delta h\,(df/dT)\,dT = \Delta h$: each molecule absorbs $\Delta h$ when it melts, whoever it melts with. The heat measures the molecules, the shape measures the unit.

> [!question] Exercise 4 (L3)
> In the Landau model $F(m) = F_0 + a(T - T_c)m^2 + bm^4$, find $m^*(T)$ and $F_{\min}(T)$ below $T_c$, and show that the entropy is continuous at $T_c$ but the heat capacity jumps.

> [!success]- Solution
> $\partial F/\partial m = 2a(T - T_c)m + 4bm^3 = 0$ gives $m = 0$ or $m^{*2} = a(T_c - T)/2b$ (real only below $T_c$, where it is the minimum). Then $F_{\min} = F_0 - a^2(T_c - T)^2/4b$. $S = -\partial F_{\min}/\partial T = S_0 - a^2(T_c - T)/2b$, which tends to $S_0$ at $T_c$: no jump, no latent heat. $C = T\,\partial S/\partial T$ gains $Ta^2/2b$ below $T_c$: a finite jump of $T_ca^2/2b$ at $T_c$, the signature of a continuous transition.

> [!question] Exercise 5 (L3)
> A DSC scan of an invented lipid suspension shows a peak of height 15 kJ mol⁻¹ K⁻¹ at 314 K and an area of 35 kJ/mol. Estimate the cooperative unit.

> [!success]- Solution
> $\Delta H_{vH} = 4RT_m^2C_{\max}/\Delta H_{\text{cal}} = 4 \times 8.314 \times 314^2 \times 15\,000/35\,000 = 1405$ kJ/mol, so $n = 1405/35 = 40.2$ lipids. The peak height formula comes from $C_{\max} = \Delta H_{vH}\Delta H_{\text{cal}}/4RT_m^2$ at $f = 1/2$.

> [!question] Exercise 6 (M1, Python)
> A protein phase-separates with $c_{\text{sat}} = 2$ µM and $c_{\text{dense}} = 2$ mM (invented). For total concentrations of 1, 10 and 20 µM, compute the droplet volume fraction, the share of molecules in droplets and the dilute-phase concentration.

> [!success]- Solution
> ```python
> c_dil, c_den = 2.0, 2000.0
> for c_tot in (1.0, 10.0, 20.0):
>     if c_tot <= c_dil:
>         print(f"c_tot = {c_tot:4.1f} uM: one phase, no droplets")
>         continue
>     phi = (c_tot - c_dil) / (c_den - c_dil)
>     print(f"c_tot = {c_tot:4.1f} uM: droplet volume fraction {phi:.2%}, "
>           f"molecules in droplets {phi * c_den / c_tot:.0%}, dilute phase {c_dil} uM")
> ```
> ```text
> c_tot =  1.0 uM: one phase, no droplets
> c_tot = 10.0 uM: droplet volume fraction 0.40%, molecules in droplets 80%, dilute phase 2.0 uM
> c_tot = 20.0 uM: droplet volume fraction 0.90%, molecules in droplets 90%, dilute phase 2.0 uM
> ```
> Droplets occupy under 1 % of the volume yet hold most of the protein, and doubling the total concentration leaves the dilute concentration unchanged: overexpression grows condensates rather than raising the free concentration, in this ideal picture.

## Mastery checklist

- [ ] 1 Recognized: I can define a phase transition, latent heat and the difference between first-order and continuous transitions.
- [ ] 2 Understood: I can explain coexistence as equal free energies, why molecules show cooperative rather than true transitions, and what sets the sharpness of a melting curve.
- [ ] 3 Practiced: I compute latent heats and entropies of transition, melting curves of cooperative units, and the cooperative unit from a width or a calorimetric peak.
- [ ] 4 Applied: I interpret a real DNA, protein or lipid melting curve (midpoint, width, two-state test) and relate it to sequence or composition.
- [ ] 5 Explained: I can teach the infinite-size limit, Landau's order-parameter picture, and phase separation as a mechanism of cellular organization.

## References

[^dill25]: [[Molecular Driving Forces (Dill)]], 2nd ed. (2010), ch. 25 "Phase Transitions".
[^dill26]: [[Molecular Driving Forces (Dill)]], 2nd ed. (2010), ch. 26 "Cooperativity: The Helix-Coil, Ising, and Landau Models".
[^chem103]: [[Chemistry 2e (OpenStax)]], ch. 10 "Liquids and Solids", §10.3 "Phase Transitions" (vaporization and condensation, vapor pressure, enthalpy of vaporization, Clausius-Clapeyron equation).
[^chem]: [[Chemistry 2e (OpenStax)]] (enthalpy of fusion of water, 6.01 kJ/mol).
[^up]: [[University Physics (OpenStax)]], Volume 2, thermodynamics part (phase changes and latent heat).
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of DNA denaturation (melting followed by the increase of absorbance at 260 nm; G-C-rich DNA melts at higher temperature) and of membrane fluidity (abrupt gel-to-fluid transition at a melting temperature that depends on fatty acid chain length and unsaturation; adjustment of fatty acid composition to growth temperature in *E. coli*).
[^zimm]: [[Zimm 1959 - Theory of the Phase Transition Between Helix and Random Coil in Polypeptide Chains]], *The Journal of Chemical Physics* 31(2):526 (a sharp but continuous transition between helix and random coil).
[^banani]: [[Banani 2017 - Biomolecular Condensates - Organizers of Cellular Biochemistry]], *Nature Reviews Molecular Cell Biology* 18:285-298 (membraneless compartments concentrating proteins and nucleic acids; phase-separated liquids; enrichment in multivalent molecules).
