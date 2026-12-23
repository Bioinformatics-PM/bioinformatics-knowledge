---
aliases:
  - Differential Scanning Calorimetry
  - DSC
  - Isothermal Titration Calorimetry
  - ITC
  - Calorimeter
  - Calorimétrie
tags:
  - type/technique
  - domain/physics
  - domain/chemistry
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Heat]]"
  - "[[Heat Capacity]]"
  - "[[Enthalpy]]"
  - "[[Gibbs Free Energy]]"
  - "[[Phase Transition]]"
  - "[[Reversible Process]]"
related:
  - "[[Two-State Model]]"
  - "[[Van 't Hoff Equation]]"
  - "[[Partition Function]]"
  - "[[Ligand Binding]]"
  - "[[Binding Free Energy]]"
  - "[[Protein Folding]]"
  - "[[Internal Energy]]"
  - "[[Nonlinear Least Squares]]"
projects: []
sources:
  - "[[Chemistry 2e (OpenStax)]]"
  - "[[Johnson 2013 - Differential Scanning Calorimetry as a Tool for Protein Folding and Stability]]"
  - "[[Wiseman 1989 - Rapid Measurement of Binding Constants and Heats of Binding Using a New Titration Calorimeter]]"
  - "[[Myers 1995 - Denaturant m Values and Heat Capacity Changes]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
---

# Calorimetry

> [!abstract]
> Calorimetry measures the heat a sample absorbs or releases; in biophysics, differential scanning calorimetry (DSC) follows the heat capacity of a protein through unfolding to give $T_m$, $\Delta H$ and $\Delta C_p$, and isothermal titration calorimetry (ITC) follows the heat of binding to give $\Delta H$, $K_d$ and the stoichiometry in one experiment.

## Purpose

**The question: how much heat does a process exchange?** At constant pressure that heat is the enthalpy change ([[Enthalpy]]), the one thermodynamic quantity that is measured directly rather than inferred from an equilibrium constant.[^chem5] With a model, calorimetry gives the free energy and the entropy as well.

- **Protein stability (DSC).** One temperature scan gives the melting temperature $T_m$, the calorimetric enthalpy $\Delta H_{\text{cal}}$ and the heat-capacity change $\Delta C_p$ of unfolding,[^johnson] hence the whole stability curve $\Delta G_u(T)$ ([[Heat Capacity#Deeper (L2)]]), and a test of two-state behavior ([[Two-State Model]]).
- **Binding (ITC).** One titration gives the binding constant and the heat of binding,[^wiseman] plus the number of sites $n$; $\Delta G = RT\ln K_d$ and $T\Delta S = \Delta H - \Delta G$ complete the thermodynamic signature of a ligand ([[Ligand Binding]], [[Binding Free Energy]]).
- **No label, no optical signal.** Any process that exchanges heat can be measured, which is nearly every process.

For a bioinformatician, calorimetric $\Delta H$, $\Delta C_p$, $T_m$ and $K_d$ values are reference data: the measurements against which predicted stabilities of mutants and computed binding affinities are tested ([[Protein Folding]], [[Binding Free Energy]]).

## Principle

**First law.** The heat exchanged at constant pressure is $\Delta H$; at constant volume, as in a sealed bomb calorimeter, it is $\Delta U$ ([[Internal Energy#Deeper (L2)]]). Classic calorimeters infer the heat from the temperature change of a body of known heat capacity, $Q = C\,\Delta T$.[^chem5]

**DSC: heat capacity by comparison.** A sample cell (protein in buffer) and a reference cell (the same buffer) are heated at the same constant rate $\beta = dT/dt$. Heat flows into each cell at a rate $P = C\,\beta$, so the difference in heat flow between the cells, divided by $\beta$, is the difference in heat capacity: the protein's contribution. Unfolding absorbs heat, which appears as a peak of excess heat capacity whose area is the unfolding enthalpy, since $C_p = (\partial H/\partial T)_P$ ([[Heat Capacity#Advanced (L3)]]); the step between the baselines before and after the peak is $\Delta C_p$.[^johnson]

**ITC: heat of binding, injection by injection.** The macromolecule sits in a cell at constant temperature; the ligand is added in small injections. Each injection binds some ligand and releases (or absorbs) heat $q_i = V\,\Delta H\,\Delta[\text{complex}]_i$, which appears as a peak of heat flow that returns to baseline when the reaction is over. Early injections bind almost completely and give large heats; as the sites fill, the heats fall to the background of dilution. The curve of heat against molar ratio contains $\Delta H$ (its amplitude), $n$ (the position of its midpoint) and $K$ (its steepness).[^wiseman]

## Protocol overview

```mermaid
flowchart LR
    S["Sample and ligand<br/>in identical buffer<br/>(dialysis), degassed"] --> D1
    S --> I1
    subgraph DSC
    D1["Load protein and<br/>buffer cells"] --> D2["Scan T at constant rate"] --> D3["Rescan:<br/>reversible?"] --> D4["Subtract buffer-buffer scan,<br/>divide by moles → Cp(T)"]
    end
    subgraph ITC
    I1["Macromolecule in cell,<br/>ligand in syringe, constant T"] --> I2["Inject aliquots,<br/>record heat-flow peaks"] --> I3["Integrate peaks,<br/>subtract ligand-into-buffer control"] --> I4["Heat per mol injectant<br/>vs molar ratio"]
    end
```

## Data produced

| | DSC | ITC |
|---|---|---|
| Raw signal | heat flow difference against temperature | heat flow against time, one peak per injection |
| Processed | molar heat capacity $C_p(T)$ (kJ mol⁻¹ K⁻¹), hundreds to thousands of points | one heat per injection, normalized per mole of injectant, against molar ratio: a few tens of numbers |
| Controls | buffer-buffer scan; second scan of the same sample | ligand into buffer (heats of dilution and mixing) |
| Parameters | $T_m$, $\Delta H_{\text{cal}}$, $\Delta H_{vH}$, $\Delta C_p$ | $n$, $K$ (or $K_d$), $\Delta H$; then $\Delta G$, $T\Delta S$ |

Instrument software stores its own file formats; analysis works from exported tables of (temperature, heat capacity) or (injection, heat). The signals are small: a titration of 1 mL of 20 µM protein with a binding enthalpy of 40 kJ/mol releases $10^{-3} \times 20 \times 10^{-6} \times 40 \times 10^{3} = 0.8$ mJ **in total** (invented but realistic orders of magnitude), spread over all injections. Baseline drift and concentration errors, not counting statistics, dominate the error budget.

## Analysis

### DSC: fit a two-state model with a heat-capacity change

After subtracting the buffer scan and dividing by the moles of protein, the trace is modeled as a native baseline, a "progress" baseline that moves from native to unfolded heat capacity as the fraction unfolded $f$ rises, and an excess peak. Letting the **shape** of the peak be governed by $\Delta H_{vH}$ and its **area** by $\Delta H_{\text{cal}}$ tests the two-state model: their ratio is 1 if the whole molecule unfolds as one unit ([[Van 't Hoff Equation]], [[Phase Transition#Core (L2)]]).

### ITC: fit the single-site isotherm

For $n$ identical, independent sites per macromolecule at total concentration $[M]$, and total ligand $[X]$, mass action gives the complex concentration $[ML]$ as the root of a quadratic ([[Ligand Binding]]):

$$[ML] = \frac{s - \sqrt{s^2 - 4n[M][X]}}{2}, \qquad s = n[M] + [X] + K_d.$$

> [!tip] In plain words
> This gives the amount of complex once binding has settled. With 1 unit of sites ($n[M]$), 1 of ligand and $K_d = 0.5$, it is 0.5: half the sites are filled. With very tight binding, it equals the scarcer of the two, sites or ligand.

The heat of injection $i$, per mole of ligand injected, is $\Delta H\,([ML]_i - [ML]_{i-1})/\Delta[X]$, the Wiseman isotherm representation.[^wiseman] The shape depends on one dimensionless number, $c = n[M]/K_d$:

![[itc-binding-isotherm-c-value.svg]]

### Code: simulate and fit both experiments (invented data)

```python
import numpy as np
from scipy.optimize import curve_fit

R = 8.314462618e-3            # kJ/(mol K), CODATA (exact)
rng = np.random.default_rng(1)

# ---------- DSC: simulate an invented two-state protein, then analyze it ----------
Tm, dHm, dCp = 333.15, 300.0, 8.0                      # K, kJ/mol, kJ/(mol K)
T = np.arange(293.15, 383.15, 0.1)
dH = dHm + dCp * (T - Tm)
dG = dHm * (1 - T / Tm) + dCp * (T - Tm - T * np.log(T / Tm))
fU = 1 / (1 + np.exp(dG / (R * T)))
cp_native = 20.0 + 0.05 * (T - 298.15)                 # invented native baseline
cp = cp_native + fU * dCp + dH ** 2 / (R * T ** 2) * fU * (1 - fU)
cp += rng.normal(0, 0.3, T.size)                       # invented noise, kJ/(mol K)


def dsc_model(T, Tm, dH_vH, ratio, a0, a1, dCp):
    """Native baseline + progress baseline + excess peak. The shape (width, height) is set by
    the van 't Hoff enthalpy, the area by ratio * dH_vH = dH_cal; two-state means ratio = 1."""
    dHT = dH_vH + dCp * (T - Tm)
    dG = dH_vH * (1 - T / Tm) + dCp * (T - Tm - T * np.log(T / Tm))
    f = 1 / (1 + np.exp(dG / (R * T)))
    return a0 + a1 * (T - 298.15) + f * dCp + ratio * dHT ** 2 / (R * T ** 2) * f * (1 - f)


p, cov = curve_fit(dsc_model, T, cp, p0=(330, 250, 1.0, 20, 0, 5))
(tm, dh_vh, ratio, _, _, dcp), se = p, np.sqrt(np.diag(cov))
print(f"DSC fit: Tm = {tm:.2f} +/- {se[0]:.2f} K, dH_vH = {dh_vh:.1f} +/- {se[1]:.1f} kJ/mol, "
      f"dH_cal/dH_vH = {ratio:.3f} +/- {se[2]:.3f}, dCp = {dcp:.2f} +/- {se[5]:.2f} kJ/(mol K)")

# ---------- ITC: Wiseman-type single-site model and a least-squares fit ----------
M = 20e-6                                              # macromolecule in the cell, M (invented)
dX = 1.6e-6                                            # ligand added per injection, M (invented)
X = dX * np.arange(1, 26)                              # total ligand after each injection


def bound(X, n, Kd):
    """Complex concentration for n identical independent sites (exact quadratic)."""
    s = n * M + X + Kd
    return (s - np.sqrt(s ** 2 - 4 * n * M * X)) / 2


def heat_per_injection(X, n, log10_Kd, dH):
    """Heat of each injection per mole of injected ligand (kJ/mol); dilution of the cell ignored."""
    b = bound(X, n, 10 ** log10_Kd)
    return dH * np.diff(np.concatenate([[0.0], b])) / dX


def fit_itc(Kd_true, dH_true=-40.0, n_true=1.0, noise=0.3):
    """Simulate noisy injection heats (invented noise, kJ/mol) and fit n, log10 Kd, dH."""
    q = heat_per_injection(X, n_true, np.log10(Kd_true), dH_true) + rng.normal(0, noise, X.size)
    p, cov = curve_fit(heat_per_injection, X, q, p0=(0.8, -6.0, -30.0), maxfev=20000)
    return p, np.sqrt(np.diag(cov))


T_itc = 298.15
for Kd in (5e-7, 5e-10, 5e-5):
    (n, lk, dh), (sn, slk, sdh) = fit_itc(Kd)
    c = 1.0 * M / Kd
    dg = R * T_itc * np.log(10 ** lk)                     # dG = RT ln(Kd / 1 M)
    print(f"c = {c:7.1f}: n = {n:.2f} +/- {sn:.2f}, Kd = {10 ** lk:.2e} M "
          f"(log10 +/- {slk:.2f}), dH = {dh:.1f} +/- {sdh:.1f}, dG = {dg:.1f}, -TdS = {dg - dh:.1f} kJ/mol")
```

```text
DSC fit: Tm = 333.16 +/- 0.02 K, dH_vH = 299.2 +/- 0.8 kJ/mol, dH_cal/dH_vH = 1.007 +/- 0.004, dCp = 7.99 +/- 0.08 kJ/(mol K)
c =    40.0: n = 1.00 +/- 0.00, Kd = 5.11e-07 M (log10 +/- 0.01), dH = -40.1 +/- 0.2, dG = -35.9, -TdS = 4.2 kJ/mol
c = 40000.0: n = 1.00 +/- 0.00, Kd = 2.71e-10 M (log10 +/- 0.79), dH = -40.0 +/- 0.1, dG = -54.6, -TdS = -14.6 kJ/mol
c =     0.4: n = 0.02 +/- 0.93, Kd = 8.25e-05 M (log10 +/- 0.15), dH = -2589.7 +/- 128808.4, dG = -23.3, -TdS = 2566.4 kJ/mol
```

Reading the output:

- **DSC.** The fit recovers the invented protein ($T_m = 333.15$ K, $\Delta H = 300$ kJ/mol, $\Delta C_p = 8$ kJ mol⁻¹ K⁻¹), and $\Delta H_{\text{cal}}/\Delta H_{vH} = 1.007$ confirms two-state unfolding. With these three numbers, [[Heat Capacity#Computational representation]] extrapolates $\Delta G_u$ to 37 °C.
- **ITC at $c = 40$:** all three parameters are well determined.
- **ITC at $c = 40\,000$:** the isotherm is a step. $n$ and $\Delta H$ are still precise, but $K_d$ is off by a factor of about two with an uncertainty of a factor of about 6 (±0.79 in $\log_{10}$): binding is too tight for the curvature to be resolved, and only a bound on $K_d$ is meaningful.
- **ITC at $c = 0.4$:** the curve is shallow, the sites never saturate, and $n$ and $\Delta H$ trade off against each other (the fit returns nonsense with huge errors). Fixing $n$ from independent knowledge, or raising the concentrations, is required.

The concentration of macromolecule is therefore a design choice: it must put $c$ in an informative window, roughly between 1 and a few thousand for these invented noise levels.

## Advanced (L3)

- **Heat capacity of binding.** Repeating ITC at several temperatures gives $\Delta H_{\text{bind}}(T)$, whose slope is $\Delta C_{p,\text{bind}}$ (Kirchhoff, [[Heat Capacity]]). For unfolding, $\Delta C_p$ tracks the surface exposed to solvent;[^myers] by the same logic a binding $\Delta C_p$ is read as a signature of the surface buried at the interface.
- **Ligands shift the melting temperature.** If a ligand binds only the native protein with dissociation constant $K_d$, the apparent unfolding free energy becomes $\Delta G_u(T) + RT\ln(1 + [L]/K_d)$, so $T_m$ rises with ligand concentration (Exercise 5). DSC and other melting assays use this to rank ligands; converting a $T_m$ shift into a $K_d$ requires $\Delta H$, $\Delta C_p$ and the temperature dependence of $K_d$.
- **Correlated errors in $\Delta H$ and $T\Delta S$.** ITC measures $\Delta H$ and $K_d$; $T\Delta S = \Delta H - \Delta G$ is computed. An error in $\Delta H$ (a concentration error, a protonation heat) passes with the same sign into $T\Delta S$, so plots of $T\Delta S$ against $\Delta H$ across ligands are correlated even when no physical compensation exists ([[Binding Free Energy]]).

## Limitations and biases

> [!warning] Equilibrium models need reversible transitions
> Many proteins aggregate after unfolding. If a second scan does not reproduce the peak, or $T_m$ moves with the scan rate, the transition is not at equilibrium and two-state fits do not apply ([[Reversible Process#Advanced (L3)]]).

> [!warning] A calorimeter measures every heat
> Mismatched buffers give heats of mixing; ligand dilution gives heat at every injection (hence the ligand-into-buffer control). If binding releases or takes up protons, the buffer's own protonation heat adds to the observed $\Delta H$, which then depends on the buffer: repeating the titration in buffers with different ionization enthalpies separates the two contributions.

> [!warning] Concentrations enter every parameter
> The fitted $n$ absorbs errors in the active macromolecule concentration (a 20 % inactive fraction gives $n = 0.8$), and $\Delta H$ is per mole of the species whose concentration was used. $K_d$ is reliable only inside the $c$ window.

> [!warning] Model-free versus model-based numbers
> The area of a DSC peak ($\Delta H_{\text{cal}}$) and the plateau of an ITC isotherm ($\Delta H$) are nearly model-free. $T_m$ as a free-energy zero, $\Delta H_{vH}$, $K_d$ and $n$ come from a model (two states; one set of independent sites); multiple site classes or intermediates need other models.

> [!warning] Sample-hungry
> The heats are fractions of a millijoule (Data produced) and scale with concentration: halving the sample concentration halves every heat. Calorimetry therefore needs concentrated, well-behaved samples, which aggregation-prone proteins may not tolerate.

## History and variants

- **Bomb and coffee-cup calorimeters.** A bomb calorimeter burns a sample at constant volume and measures $\Delta U$ (the origin of nutritional calories); an insulated cup at constant pressure measures $\Delta H$ of reactions in solution.[^chem5]
- **DSC of proteins.** A standard tool for folding and stability; it also estimates folding barrier heights of fast-folding proteins and characterizes complex mixtures such as human plasma.[^johnson]
- **ITC.** Wiseman, Williston, Brandts and Lin described in 1989 the titration calorimeter that made binding constants and heats measurable in one experiment, tested on cytidine 2'-monophosphate binding to ribonuclease A (binding constants of the order of $10^6$ M⁻¹, heat of binding about −16 kcal/mol, i.e. −67 kJ/mol).[^wiseman]
- **Non-calorimetric melting.** Circular dichroism, fluorescence or absorbance melting curves give $T_m$ and a van 't Hoff enthalpy from the shape, but not $\Delta H_{\text{cal}}$: they cannot test two-state behavior on their own ([[Van 't Hoff Equation]], [[Circular Dichroism]]).

## Exercises

> [!question] Exercise 1 (L2)
> In a constant-pressure calorimeter, a reaction warms 100 g of water by 1.20 K. What is the heat of reaction ($c_{\text{water}} = 4.184$ J g⁻¹ K⁻¹), and is it $\Delta H$ or $\Delta U$?

> [!success]- Solution
> The water gains $Q = mc\Delta T = 100 \times 4.184 \times 1.20 = 502$ J, so the reaction releases 502 J: $q_{\text{reaction}} = -502$ J. At constant pressure this heat is $\Delta H$ ([[Enthalpy]]); in a bomb calorimeter it would be $\Delta U$.

> [!question] Exercise 2 (L2)
> An ITC experiment at 25 °C gives $K_d = 100$ nM and $\Delta H = -50$ kJ/mol. Compute $\Delta G$ and $T\Delta S$, and say what drives the binding.

> [!success]- Solution
> $\Delta G = RT\ln(K_d/1\text{ M}) = 2.479 \times \ln(10^{-7}) = -39.96$ kJ/mol ($R$ exact[^nist]). $T\Delta S = \Delta H - \Delta G = -50 + 39.96 = -10.0$ kJ/mol. Binding is enthalpy-driven; the entropy change opposes it (for example, loss of flexibility), and the favorable enthalpy pays for it.

> [!question] Exercise 3 (L2)
> A DSC trace shows $T_m = 60$ °C, an excess peak of area 400 kJ/mol and maximum excess heat capacity 30 kJ mol⁻¹ K⁻¹. Is unfolding two-state?

> [!success]- Solution
> $\Delta H_{vH} = 4RT_m^2C_{\max}/\Delta H_{\text{cal}} = 4 \times 0.0083145 \times 333.15^2 \times 30/400 = 277$ kJ/mol ([[Partition Function#Core (L2)]]). The ratio $\Delta H_{vH}/\Delta H_{\text{cal}} = 0.69 < 1$: the transition is broader than a two-state transition of the same total enthalpy. Intermediates, or domains that unfold independently, are likely.

> [!question] Exercise 4 (L3, Python)
> Using `fit_itc`, explain why the $c = 40\,000$ fit gives a precise $n$ and $\Delta H$ but not $K_d$, and why the $c = 0.4$ fit fails. For a ligand with $K_d \approx 0.5$ nM, what would you change?

> [!success]- Solution
> At high $c$ every injection before equivalence binds completely: the heats sit on the $\Delta H$ plateau (giving $\Delta H$) and drop abruptly at molar ratio $n$ (giving $n$), but the few points in the transition carry little information on its curvature, which is what $K_d$ controls. At low $c$ no plateau is reached: amplitude ($\Delta H$) and midpoint ($n$) cannot be separated. For $K_d = 0.5$ nM, lowering $[M]$ to 0.2 µM would give $c = 400$, but the heats would shrink 100-fold below detection; direct titration then gives only $n$, $\Delta H$ and a bound on $K_d$, which must come from another method.

> [!question] Exercise 5 (L3, Python)
> For the invented protein of the DSC example, compute $T_m$ in the presence of 1 µM to 1 mM of a ligand that binds only the native state with $K_d = 1$ µM (taken as independent of temperature).

> [!success]- Solution
> ```python
> def dG_unfold(T):
>     return dHm * (1 - T / Tm) + dCp * (T - Tm - T * np.log(T / Tm))
>
>
> def tm_with_ligand(L, Kd, lo=300.0, hi=400.0):
>     """Root of dG_unfold(T) + RT ln(1 + L/Kd) = 0 by bisection (Kd taken as temperature-independent)."""
>     g = lambda t: dG_unfold(t) + R * t * np.log(1 + L / Kd)
>     for _ in range(60):
>         mid = (lo + hi) / 2
>         lo, hi = (mid, hi) if g(mid) > 0 else (lo, mid)
>     return (lo + hi) / 2
>
>
> for L in (0.0, 1e-6, 1e-5, 1e-4, 1e-3):
>     print(f"L = {L:.0e} M: Tm = {tm_with_ligand(L, 1e-6):.2f} K")
> ```
> ```text
> L = 0e+00 M: Tm = 333.15 K
> L = 1e-06 M: Tm = 335.24 K
> L = 1e-05 M: Tm = 340.05 K
> L = 1e-04 M: Tm = 345.78 K
> L = 1e-03 M: Tm = 351.26 K
> ```
> Each tenfold increase in ligand above $K_d$ adds a similar increment, about 5 to 6 K here, because the stabilization grows as $RT\ln([L]/K_d)$. The shift depends on $\Delta H$ and $\Delta C_p$ of unfolding as much as on $K_d$, which is why $T_m$ shifts rank ligands but do not measure affinities by themselves.

> [!question] Exercise 6 (L3)
> An ITC titration overestimates $|\Delta H|$ by 5 kJ/mol because of an uncorrected protonation heat. How are $\Delta G$ and $T\Delta S$ affected?

> [!success]- Solution
> $\Delta G$ comes from $K_d$, which depends on the shape of the curve, not its amplitude: essentially unchanged. $T\Delta S = \Delta H - \Delta G$ becomes 5 kJ/mol more negative, the same error as $\Delta H$. Across a series of ligands measured with such errors, $\Delta H$ and $T\Delta S$ move together, an artifact that mimics enthalpy-entropy compensation.

## Mastery checklist

- [ ] 1 Recognized: I can name what DSC and ITC measure and the parameters each returns.
- [ ] 2 Understood: I can explain why a heat-capacity peak gives $\Delta H_{\text{cal}}$, why its shape gives $\Delta H_{vH}$, and how the ITC isotherm encodes $n$, $K_d$ and $\Delta H$.
- [ ] 3 Practiced: I fit a two-state DSC model and a single-site ITC model to data, and derive $\Delta G$ and $T\Delta S$.
- [ ] 4 Applied: I analyze a real thermogram or titration, with buffer controls, a reversibility check and a $c$-value check, and compare the results with predicted stabilities or affinities.
- [ ] 5 Explained: I can explain the limits of calorimetry (reversibility, buffer heats, concentration errors, model dependence) and when a spectroscopic or other binding method is the better choice.

## References

[^chem5]: [[Chemistry 2e (OpenStax)]], ch. 5 "Thermochemistry" (heat, specific heat of water 4.184 J g⁻¹ °C⁻¹, $q = mc\Delta T$, calorimetry and nutritional calories, constant-volume bomb calorimetry and constant-pressure calorimetry, enthalpy as heat at constant pressure).
[^johnson]: [[Johnson 2013 - Differential Scanning Calorimetry as a Tool for Protein Folding and Stability]], *Archives of Biochemistry and Biophysics* 531:100-109 (DSC for protein folding and stability; barrier heights of fast-folding proteins; complex mixtures such as human plasma).
[^wiseman]: [[Wiseman 1989 - Rapid Measurement of Binding Constants and Heats of Binding Using a New Titration Calorimeter]], *Analytical Biochemistry* 179(1):131-137 (titration calorimeter measuring binding constants and heats of binding; cytidine 2'-monophosphate and ribonuclease A).
[^myers]: [[Myers 1995 - Denaturant m Values and Heat Capacity Changes]], *Protein Science* 4(10):2138-2148 ($\Delta C_p$ of unfolding correlates with the surface area exposed on unfolding).
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA value of the molar gas constant, $R = 8.314\,462\,618\ldots$ J mol⁻¹ K⁻¹ (exact).
