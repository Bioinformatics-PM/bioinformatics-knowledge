---
aliases:
  - CD
  - CD Spectroscopy
  - Circular Dichroism Spectroscopy
  - Dichroïsme circulaire
tags:
  - type/technique
  - domain/chemistry
  - domain/physics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Chirality]]"
  - "[[Polarization]]"
  - "[[Beer-Lambert Law]]"
  - "[[Spectroscopy]]"
  - "[[Protein Secondary Structure]]"
related:
  - "[[Protein Folding]]"
  - "[[Two-State Model]]"
  - "[[Helix-Coil Transition]]"
  - "[[Van 't Hoff Equation]]"
  - "[[Secondary Structure Assignment]]"
  - "[[Secondary Structure Prediction]]"
  - "[[Protein Structure Prediction]]"
  - "[[Intrinsically Disordered Region]]"
  - "[[Protein Purification]]"
  - "[[Fluorescence]]"
projects: []
sources:
  - "[[Greenfield 2006 - Using Circular Dichroism Spectra to Estimate Protein Secondary Structure]]"
  - "[[Lehninger Principles of Biochemistry (Nelson)]]"
  - "[[Organic Chemistry (OpenStax)]]"
  - "[[Kabsch 1983 - Dictionary of Protein Secondary Structure]]"
---

# Circular Dichroism

> [!abstract]
> Circular dichroism (CD) measures how much more a sample absorbs left- than right-circularly polarized light; for a protein in the far ultraviolet, the shape of that tiny difference reports its proportions of helix, sheet and disordered chain, and its change with temperature follows unfolding.

## Purpose

CD answers global structural questions about a protein in solution, quickly and with little material:

- **Is it folded?** A recombinant, mutant or designed protein either shows the bands of secondary structure or the signature of a disordered chain.[^greenfield]
- **How much helix and sheet?** Spectra are decomposed into fractions of secondary structure,[^greenfield] an experimental check on predicted or modeled structures ([[Secondary Structure Prediction]], [[Protein Structure Prediction]]).
- **How stable is it?** Following the signal while heating or adding denaturant traces unfolding and gives a melting temperature ([[Protein Folding]]).[^leh]
- **Does something change it?** Binding of a ligand or partner, a pH change or a mutation that alters the conformation shows up as a change of spectrum.

It does not say **where** the helices are: CD is a sum over the whole molecule.

## Principle

**Chirality and circular light.** Linearly polarized light is the sum of a left- and a right-circularly polarized wave ([[Polarization]]). A chiral molecule, one not superimposable on its mirror image ([[Chirality]]), interacts differently with the two: different absorption is circular dichroism, different refractive index is the optical rotation measured by polarimetry.[^os5][^greenfield] Proteins are chiral twice over, through their L-amino acids and through their right-handed helices ([[Protein Secondary Structure]]).

**What is measured.** With $A_L$ and $A_R$ the absorbances for the two circular polarizations, the [[Beer-Lambert Law]] applied to each gives

$$\Delta A = A_L - A_R = \Delta\varepsilon\, c\, l, \qquad \Delta\varepsilon = \varepsilon_L - \varepsilon_R,$$

with $c$ the molar concentration, $l$ the path length (cm) and $\Delta\varepsilon$ the molar circular dichroism (M⁻¹ cm⁻¹). $\Delta A$ is a small difference between two much larger absorbances, which is why CD needs dedicated instruments.

> [!tip] In plain words
> Measure the absorbance with left-circular light, then with right-circular light, and subtract. Concentration and path length are the same for both, so only the difference between the two absorption strengths remains. Zero means that the sample absorbs both equally at that wavelength.

**Ellipticity.** Instruments report the **ellipticity** $\theta$ that the differential absorption gives to linearly polarized light. Amplitudes scale as $10^{-A/2}$, so the two circular components leave with amplitudes $E_{L,R} \propto 10^{-A_{L,R}/2}$, and

$$\tan\theta = \frac{E_R - E_L}{E_R + E_L} = \tanh\!\Big(\frac{\ln 10}{4}\,\Delta A\Big) \approx \frac{\ln 10}{4}\,\Delta A \ \text{rad} \quad\Rightarrow\quad \theta(\text{deg}) = 32.98\,\Delta A .$$

> [!tip] In plain words
> The two circular parts of the light come out slightly unequal, and $\theta$ measures the imbalance: their difference divided by their sum. For small differences, this angle is in proportion to $\Delta A$, at about 33 degrees per unit of absorbance.

**Normalizing per residue.** To compare proteins, divide by the molar concentration of peptide units. With $\theta$ in degrees, $l$ in cm and $c_{res}$ in mol of residues per liter, the **mean residue ellipticity** is

$$[\theta]_{MR} = \frac{100\,\theta}{c_{res}\, l}\quad \text{(deg cm}^2\text{ dmol}^{-1}), \qquad c_{res} = \frac{c\ (\text{g/L})}{\text{MRW}},$$

where MRW, the mean residue weight, is the molar mass divided by the number of peptide bonds (110 g/mol in the examples below). The factor 100 converts deg L mol⁻¹ cm⁻¹ into deg cm² dmol⁻¹; combining with the line above, $[\theta] = 3298\,\Delta\varepsilon$.

> [!tip] In plain words
> Divide the measured angle by the number of residues the light has met: concentration times path length. Proteins of different lengths and concentrations can then be compared. Grams per liter divided by the average mass of one residue gives the concentration in residues.

**Why the far UV reports secondary structure.** The peptide bonds absorb in the far ultraviolet, and their regular arrangement in a helix or a sheet couples their transitions into characteristic CD bands:[^greenfield]

![[circular-dichroism-reference-spectra.svg]]

| Structure | Far-UV CD signature |
|---|---|
| α helix | negative bands at 222 and 208 nm, positive band at 193 nm |
| antiparallel β sheet | negative band at 218 nm, positive band at 195 nm |
| disordered | very low ellipticity above 210 nm, negative band near 195 nm |

A protein's spectrum is, to a first approximation, the sum of these contributions weighted by the fraction of residues in each structure. That linearity is what the analysis exploits.

## Protocol overview

```mermaid
flowchart LR
  A["Purified protein,<br/>buffer transparent<br/>in the far UV"] --> B["Measure the<br/>concentration<br/>accurately"]
  B --> C["Record spectra,<br/>about 260 to 190 nm,<br/>sample and buffer"]
  C --> D["Subtract the buffer,<br/>convert mdeg to<br/>mean residue ellipticity"]
  D --> E["Deconvolve:<br/>helix, sheet,<br/>other fractions"]
  D --> F["Thermal melt at 222 nm:<br/>Tm and van 't Hoff ΔH"]
```

Greenfield's protocol details each step of collecting and interpreting the data.[^greenfield] Two constraints shape it. Everything in the beam absorbs in the far UV (buffer salts, additives, the protein itself), so total absorbance must stay low enough for light to reach the detector, which favors short path lengths and dilute samples. And every derived number scales with $1/c$, so the concentration must be known accurately (Limitations).

## Data produced

- **A spectrum**: one ellipticity value (mdeg) per wavelength, for example 190 to 260 nm in 1 nm steps, about 70 numbers, exported as a text table, plus the buffer baseline. A thermal melt is a table of $\theta_{222}$ against temperature.
- **Size**: kilobytes. The difficulty is not volume but conditioning: a few broad, overlapping bands must support several estimated fractions.
- **Error profile**: random noise grows toward short wavelengths, where the sample and buffer absorb most and few photons reach the detector; concentration and path-length errors are systematic and scale the whole spectrum; an imperfect baseline adds a smooth offset.

## Analysis

**1. Convert units.** From mdeg to $[\theta]_{MR}$ with the formula above.

**2. Deconvolve.** Model the spectrum as $\mathbf{s} = B\mathbf{f}$, where column $k$ of $B$ is the reference spectrum of structure type $k$ and $\mathbf{f}$ the fractions, with $\mathbf{f} \geq 0$. Real methods build $B$ from the spectra of proteins of known structure;[^greenfield] the code below uses the schematic band shapes of the figure, which are invented, to show the computation, solved by non-negative least squares.

```python
import math
import numpy as np
from scipy.optimize import nnls

print(f"theta per unit dA: {math.degrees(math.log(10) / 4):.2f} deg")


def mean_residue_ellipticity(theta_mdeg, conc_mg_ml, path_cm, mrw):
    """[theta] in deg cm^2 dmol^-1 from an observed ellipticity (mdeg).
    mrw: mean residue weight (g/mol) = protein mass / number of peptide bonds."""
    c_res = conc_mg_ml / mrw                 # mol of residues per litre (mg/mL = g/L)
    return 100 * (theta_mdeg / 1000) / (c_res * path_cm)


print(f"{mean_residue_ellipticity(-20.0, 0.2, 0.1, 110):.0f} deg cm^2 dmol^-1")

# Schematic basis spectra (band positions from the literature, shapes and amplitudes invented)
lam = np.arange(190.0, 241.0, 1.0)


def g(l0, w):
    return np.exp(-0.5 * ((lam - l0) / w) ** 2)


basis = np.column_stack([70 * g(192, 6) - 35 * g(208, 4.5) - 33 * g(222, 6),   # helix
                         30 * g(196, 6) - 20 * g(217, 8),                     # sheet
                         -40 * g(198, 6)])                                    # disordered
rng = np.random.default_rng(42)
true = np.array([0.45, 0.25, 0.30])
measured = basis @ true + rng.normal(0, 0.8, lam.size)     # simulated spectrum, 10^3 units
frac, resid = nnls(basis, measured)
print("estimated fractions (helix, sheet, other):", (frac / frac.sum()).round(3),
      "sum before normalizing:", round(frac.sum(), 3))
print("condition number of the basis:", round(np.linalg.cond(basis), 1))
```

```text
theta per unit dA: 32.98 deg
-11000 deg cm^2 dmol^-1
estimated fractions (helix, sheet, other): [0.454 0.246 0.3  ] sum before normalizing: 0.988
condition number of the basis: 8.5
```

On simulated data with known fractions (0.45, 0.25, 0.30) the fit recovers them; a sum of fractions far from 1 before normalizing is a warning sign of a concentration error.

**3. Melts.** $\theta_{222}$ against temperature, fitted with a [[Two-State Model]] whose equilibrium constant follows the [[Van 't Hoff Equation]], gives the midpoint $T_m$ and a van 't Hoff enthalpy (Exercise 5). Helical peptides need the cooperative [[Helix-Coil Transition]] model instead.

**4. Compare with structure.** Fractions from a structure file come from a hydrogen-bond assignment such as DSSP, whose states distinguish α helices (H), 3₁₀ helices (G) and extended strands (E) among others ([[Secondary Structure Assignment]]).[^dssp] Group the states the same way as the CD method's categories before comparing.

## Limitations and biases

> [!warning] Concentration errors scale every number
> $[\theta]$ is inversely proportional to the concentration used. A 10 % error in protein concentration is a 10 % error in every band and, through the fit, in the helix fraction. Unconstrained fits whose fractions do not sum to about 1 often reveal it.

> [!warning] An average over the molecule
> A spectrum with 30 % helix cannot say which residues are helical, nor distinguish one long helix from several short ones. CD constrains models; it does not build them.

> [!warning] Reference sets and categories
> Deconvolution is only as good as the reference spectra and the categories behind them. Short or distorted helices, 3₁₀ helices, twisted sheets and turns do not match the idealized bases, and weaker, overlapping sheet bands make the sheet fraction harder to pin down than the helix fraction (see the condition number in Analysis).

> [!warning] Other chromophores and the buffer
> Anything that absorbs in the far UV adds noise or signal: buffer components restrict the usable wavelength range, and non-peptide chromophores (cofactors, aromatic side chains, bound ligands) can add bands that the backbone references do not contain.

## Advanced (L3)

**Deconvolution is an inverse problem.** The reference spectra are broad and overlapping, so $B$ is moderately ill-conditioned: noise in $\mathbf{s}$ is amplified in $\mathbf{f}$ roughly in proportion to the condition number. Constraints ($\mathbf{f} \geq 0$, $\sum f_k = 1$), a wavelength range extending below 200 nm where the bands differ most, and reference sets built from many proteins all serve to regularize it. Reporting fractions to three decimals from a spectrum that stops at 200 nm overstates what the data support.

**Thermodynamics from a melt.** The two-state fit gives $\Delta H_{vH}$ from the steepness of the transition and $T_m$ from its midpoint. If calorimetry on the same protein gives a larger enthalpy than the van 't Hoff value, the unfolding is not two-state. A melt measured at one wavelength assumes the same structural change dominates throughout; full spectra at each temperature test that assumption.

**CD as a check on prediction.** Predicted structures, including models of designed proteins and of proteins with predicted disordered regions ([[Intrinsically Disordered Region]]), make a testable claim about secondary-structure content. Computing the content from the model with DSSP[^dssp] and comparing with the CD estimate is a cheap experimental validation, provided the comparison accounts for the uncertainty of both.

## History and variants

- **Optical activity** of chiral molecules, measured as the rotation of linearly polarized light by polarimetry, is the older, related phenomenon ([[Chirality]], [[Polarization]]).[^os5]
- **Far-UV CD** of the peptide backbone, the subject of this note, estimates secondary structure; spectra recorded against temperature or denaturant concentration follow unfolding.[^greenfield][^leh]
- **Other chromophores** (nucleic acid bases, aromatic side chains, bound cofactors) give their own CD in other spectral regions; the same principles apply with different reference spectra.

## Exercises

> [!question] Exercise 1 (L2)
> A sample gives $\Delta A = 3.0 \times 10^{-4}$ at 222 nm. What ellipticity in millidegrees does the instrument report?

> [!success]- Solution
> $\theta = 32.98 \times 3.0 \times 10^{-4} = 9.9 \times 10^{-3}$ deg $= 9.9$ mdeg. Ten millidegrees from a difference of $3 \times 10^{-4}$ absorbance units: the measurement is a small difference between two large signals.

> [!question] Exercise 2 (L2)
> A protein at 0.2 mg/mL in a 0.1 cm cell, mean residue weight 110 g/mol, gives $\theta_{222} = -20$ mdeg. Compute $[\theta]_{MR}$. What does it become if the true concentration was 0.25 mg/mL?

> [!success]- Solution
> $c_{res} = 0.2/110 = 1.82 \times 10^{-3}$ M; $[\theta] = 100 \times (-0.020)/(1.82 \times 10^{-3} \times 0.1) = -11\,000$ deg cm² dmol⁻¹ (as printed by the code). With 0.25 mg/mL it is $-8\,800$: a 25 % concentration error is a 20 % error in the signal used to estimate helix content.

> [!question] Exercise 3 (L2)
> Three spectra: (a) minima at 208 and 222 nm, maximum near 193 nm; (b) single minimum near 218 nm, maximum near 195 nm; (c) almost no signal above 210 nm, strong minimum near 195 nm. Assign a dominant structure to each and give one biological case for (c).

> [!success]- Solution
> (a) α helix, (b) β sheet, (c) disordered.[^greenfield] An intrinsically disordered protein or region, or a protein unfolded by heat or denaturant, gives (c); if a domain predicted to be folded gives (c), the construct or the prediction is wrong.

> [!question] Exercise 4 (L3)
> A protein's model contains 140 residues, of which DSSP assigns 52 to H, 8 to G and 30 to E. CD deconvolution estimates 33 % helix and 25 % strand. Discuss the agreement.

> [!success]- Solution
> From the model: H alone 52/140 = 37 %, H + G 60/140 = 43 %, E 30/140 = 21 %. CD's 33 % helix is closer to H alone, consistent with 3₁₀ helices and helix ends contributing weakly to the α-helix bands; 25 % strand against 21 % is within the usual uncertainty of sheet estimates. Before concluding, check the concentration (it scales the helix estimate) and state how the method's categories map onto DSSP states.[^dssp]

> [!question] Exercise 5 (L3, Python)
> Simulate a thermal melt at 222 nm (two-state, folded baseline −30, unfolded −4, in 10³ deg cm² dmol⁻¹, $T_m = 333$ K, $\Delta H = 300$ kJ/mol, noise 0.4), fit it, and compute the unfolded fraction at 37 °C.

> [!success]- Solution
> ```python
> import numpy as np
> from scipy.optimize import curve_fit
>
> R = 8.314462618e-3                                   # kJ/(mol K)
>
>
> def two_state(T, theta_F, theta_U, Tm, dH):
>     """Ellipticity at 222 nm for a two-state unfolding with constant dH (no dCp)."""
>     K = np.exp(-dH / R * (1 / T - 1 / Tm))           # unfolding equilibrium constant
>     return theta_F + (theta_U - theta_F) * K / (1 + K)
>
>
> rng = np.random.default_rng(7)
> T = np.arange(293.15, 364.0, 2.0)                    # K
> data = two_state(T, -30.0, -4.0, 333.0, 300.0) + rng.normal(0, 0.4, T.size)  # simulated melt
> p, cov = curve_fit(two_state, T, data, p0=(-28, -5, 330, 200))
> err = np.sqrt(np.diag(cov))
> print(f"Tm = {p[2] - 273.15:.1f} +/- {err[2]:.1f} C, dH_vH = {p[3]:.0f} +/- {err[3]:.0f} kJ/mol")
> f_U_37 = 1 / (1 + 1 / np.exp(-p[3] / R * (1 / 310.15 - 1 / p[2])))
> print(f"fraction unfolded at 37 C: {f_U_37:.1e}")
> ```
> Output: `Tm = 60.0 +/- 0.1 C, dH_vH = 312 +/- 8 kJ/mol`, then `fraction unfolded at 37 C: 2.3e-04`. $T_m$ is precise, $\Delta H$ less so (the true 300 lies 1.5 standard errors away), and extrapolating to 37 °C assumes no heat-capacity change ([[Van 't Hoff Equation]]): treat the last number as an order of magnitude.

## Mastery checklist

- [ ] 1 Recognized: I can say what CD measures and recognize helix, sheet and disordered spectra.
- [ ] 2 Understood: I can explain why chiral molecules give CD, derive $\theta = 32.98\,\Delta A$ and compute mean residue ellipticity.
- [ ] 3 Practiced: I can convert raw spectra, deconvolve them with a reference basis and fit a thermal melt in Python.
- [ ] 4 Applied: I analyzed a real CD dataset and compared its secondary-structure estimate with a structure or prediction.
- [ ] 5 Explained: I can explain the concentration sensitivity, the conditioning of deconvolution and the two-state assumption, and when to choose another technique.

## References

[^greenfield]: [[Greenfield 2006 - Using Circular Dichroism Spectra to Estimate Protein Secondary Structure]], *Nature Protocols* 1(6):2876 (definition of CD as unequal absorption of left- and right-handed circularly polarized light; band positions of α-helical, β-sheet and disordered proteins; steps of data collection and interpretation; estimation of secondary-structure composition from spectra).
[^leh]: [[Lehninger Principles of Biochemistry (Nelson)]], 8th ed. (2021), treatment of protein secondary structure (circular dichroism spectroscopy: chiral molecules absorb left- and right-circularly polarized light differently; far-UV spectra of α helix and β conformation; use to follow denaturation).
[^os5]: [[Organic Chemistry (OpenStax)]], ch. 5 "Stereochemistry at Tetrahedral Centers" (chirality, enantiomers, optical activity).
[^dssp]: [[Kabsch 1983 - Dictionary of Protein Secondary Structure]], *Biopolymers* 22:2577-2637 (secondary-structure states from backbone hydrogen bonds: H α helix, G 3₁₀ helix, E extended strand, among others).
