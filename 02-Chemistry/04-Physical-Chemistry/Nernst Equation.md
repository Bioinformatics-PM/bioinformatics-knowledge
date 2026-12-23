---
aliases:
  - Nernst Potential
  - Nernst Relation
  - Équation de Nernst
tags:
  - type/concept
  - domain/chemistry
  - domain/physics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Reduction Potential]]"
  - "[[Gibbs Free Energy]]"
  - "[[Chemical Equilibrium]]"
  - "[[Redox Reaction]]"
  - "[[Logarithm]]"
  - "[[Chemical Potential]]"
related:
  - "[[Membrane Potential]]"
  - "[[Goldman-Hodgkin-Katz Equation]]"
  - "[[Henderson-Hasselbalch Equation]]"
  - "[[Electric Potential]]"
  - "[[Oxidative Phosphorylation]]"
  - "[[Mitochondrion]]"
  - "[[Hodgkin-Huxley Model]]"
  - "[[Genome-Scale Metabolic Model]]"
projects: []
sources:
  - "[[Chemistry 2e (OpenStax)]]"
  - "[[Lehninger Principles of Biochemistry (Nelson)]]"
  - "[[Biochemistry (Berg)]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Llopis 1998 - Measurement of Cytosolic, Mitochondrial, and Golgi pH in Single Living Cells with Green Fluorescent Proteins]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
---

# Nernst Equation

> [!abstract]
> The Nernst equation turns concentrations into a voltage: it corrects a standard potential for the actual ratio of oxidized to reduced forms, or of an ion on the two sides of a membrane, at about 60 mV per tenfold change.

## Definition

For a half-reaction written as a reduction, $\mathrm{Ox} + n\,e^- \to \mathrm{Red}$, or for a whole cell reaction with reaction quotient $Q$, the potential away from standard conditions is

$$E = E^\circ - \frac{RT}{nF}\ln Q, \qquad\text{at 298.15 K:}\quad E = E^\circ - \frac{0.0592\ \text{V}}{n}\log_{10} Q.$$

> [!tip] In plain words
> Start from the standard potential and correct it for the actual concentrations. Products lower the potential, reactants raise it. At 25 °C, each tenfold change of $Q$ moves it by 0.0592 V for one electron, and by half that for two.

It follows from combining $\Delta G = \Delta G^\circ + RT\ln Q$ with $\Delta G = -nFE$.[^c174] Here $E^\circ$ is the standard potential ([[Reduction Potential]]), $n$ the number of electrons transferred, $R$ the gas constant, $T$ the absolute temperature and $F$ the Faraday constant, both $R$ and $F$ being exact in the SI.[^nist]

## Why it matters

- **Direction in the cell.** Standard potentials $E^{\circ\prime}$ assume 1 M of everything; cells run at ratios far from 1. Whether NADH or NADPH can reduce a substrate, or which way a membrane transporter runs, is decided by Nernst-corrected potentials ([[Gibbs Free Energy]]).
- **Models of excitable cells.** The equilibrium (reversal) potentials of K⁺, Na⁺, Cl⁻ and Ca²⁺ are parameters of every [[Membrane Potential]], [[Goldman-Hodgkin-Katz Equation]] and [[Hodgkin-Huxley Model]] simulation; they are computed from concentrations with this equation.
- **Bioenergetics as numbers.** The proton-motive force that drives ATP synthesis is the Nernst term for H⁺ plus the membrane voltage ([[Oxidative Phosphorylation]], [[Mitochondrion]]).
- **Thermodynamic constraints on metabolic models.** A redox reaction can carry flux only in the direction of negative $\Delta G$; checking that direction from measured metabolite ratios is a Nernst calculation ([[Genome-Scale Metabolic Model]]).

## Core (L2)

**From free energy to voltage.** Divide $\Delta G = \Delta G^\circ + RT\ln Q$ by $-nF$: since $E = -\Delta G/nF$ and $E^\circ = -\Delta G^\circ/nF$, the free-energy correction $RT\ln Q$ becomes the voltage correction $-(RT/nF)\ln Q$.[^c174] Nothing new is assumed: the Nernst equation is [[Gibbs Free Energy|the ΔG-Q relation]] written in volts.

**A half-reaction.** For $\mathrm{Ox} + n\,e^- \to \mathrm{Red}$, $Q = [\mathrm{Red}]/[\mathrm{Ox}]$, so

$$E = E^\circ + \frac{RT}{nF}\ln\frac{[\mathrm{Ox}]}{[\mathrm{Red}]}.$$

> [!tip] In plain words
> The form that wants electrons is divided by the form that already has them. With equal amounts, the potential keeps its standard value. With 100 times more of the oxidized form, two electrons and 25 °C, it rises by about 59 mV.

More oxidized form means a more positive potential: the couple is hungrier for electrons. Each tenfold change of the ratio moves $E$ by $(RT/F)\ln 10/n$, that is 59.2/$n$ mV at 25 °C and 61.5/$n$ mV at 37 °C (Computational representation). Biochemistry textbooks write the same law as $E = E^{\circ\prime} + (RT/nF)\ln([\text{electron acceptor}]/[\text{electron donor}])$.[^leh]

**The midpoint potential.** When $[\mathrm{Ox}] = [\mathrm{Red}]$ the log term vanishes and $E = E^\circ$: the standard potential is the **midpoint** of the couple's titration curve. Solving for the fraction oxidized gives a sigmoid, the redox twin of the [[Henderson-Hasselbalch Equation]]:

![[nernst-redox-titration-curve.svg]]

For a one-electron carrier such as a cytochrome, whose heme iron cycles between Fe³⁺ and Fe²⁺,[^berg] going from 10 % to 90 % oxidized takes about 113 mV; a two-electron couple such as NAD⁺/NADH covers the same range in half the span.

**At equilibrium.** A cell at equilibrium delivers no work: $E_{\text{cell}} = 0$ and $Q = K$, so $E^\circ_{\text{cell}} = (RT/nF)\ln K$, the electrochemical form of $\Delta G^\circ = -RT\ln K$.[^c174] A concentration cell, the same couple at two concentrations, has $E^\circ_{\text{cell}} = 0$ and a potential set only by the concentration ratio.[^c174]

**Protons and $E^{\circ\prime}$.** Many biological couples take up protons: $\mathrm{Ox} + n\,e^- + m\,\mathrm{H}^+ \to \mathrm{Red}$. The $[\mathrm{H}^+]^m$ in $Q$ makes the potential fall by $(m/n) \times 59.2$ mV per pH unit at 25 °C. Moving the proton term into the constant defines the biochemical standard potential at pH 7:

$$E^{\circ\prime} = E^\circ - \frac{m}{n}\,\frac{RT\ln 10}{F}\times 7.$$

> [!tip] In plain words
> At pH 7 protons are scarce, so a couple that needs them takes electrons less readily and its potential drops. At 25 °C, the drop is 0.414 V for one proton per electron, and half that for one proton per two electrons.

For $2\mathrm{H}^+ + 2e^- \to \mathrm{H}_2$ ($m/n = 1$, $E^\circ = 0$), this gives $-0.414$ V, the tabulated $E^{\circ\prime}$ of the hydrogen electrode.[^leh] For $\mathrm{NAD}^+ + \mathrm{H}^+ + 2e^- \to \mathrm{NADH}$, $m/n = 1/2$: 29.6 mV per pH unit.

**An ion across a membrane.** Treat the inside and the outside as two half-cells holding the same ion. Then $E^\circ$ cancels and $n$ becomes the charge $z$:

$$E_{\text{ion}} = \frac{RT}{zF}\ln\frac{c_{\text{out}}}{c_{\text{in}}} \qquad (V_{\text{in}} - V_{\text{out}}).$$

> [!tip] In plain words
> This is the voltage at which the electrical pull exactly balances the concentration difference, so the ion has no net flow. At 37 °C, an ion of charge +1 that is ten times more concentrated outside needs +61.5 mV inside; equal concentrations need none.

[[Membrane Potential]] derives this from the [[Boltzmann Distribution]] and uses it for K⁺, Na⁺ and Cl⁻. Two extensions matter here. First, **divalent ions**: Ca²⁺ is about $10^{-4}$ mM in the cytosol and 1-2 mM outside,[^alberts11] a $10^4$-fold ratio, and $z = 2$ halves the factor: $E_{\text{Ca}} \approx +128$ mV. Second, the **driving force**. The free energy to move one mole of ion into the cell at membrane potential $V_m$ is

$$\Delta G_{\text{in}} = RT\ln\frac{c_{\text{in}}}{c_{\text{out}}} + zFV_m = zF\,(V_m - E_{\text{ion}}),$$

negative when the ion flows in spontaneously. At $V_m = -70$ mV: K⁺ +1.8 kJ/mol (it leaks out), Na⁺ −13.6 kJ/mol, Ca²⁺ −38.3 kJ/mol. Opening a Ca²⁺ channel releases the largest drive of all, which is why a brief Ca²⁺ influx is such an effective intracellular signal.

> [!tip] In plain words
> Two pushes act on the ion, one from the concentration difference and one from the voltage, and the first form adds them. The last form says it in one go: what counts is how far the membrane voltage is from the ion's own balance point.

## Advanced (L3)

**Redox ratios, not tables, set direction.** NAD⁺/NADH ($E^{\circ\prime} = -0.320$ V) and NADP⁺/NADPH ($-0.324$ V) have almost the same standard potential, yet cells keep NAD⁺ mostly oxidized and NADP mostly reduced, so that NAD⁺ accepts electrons in catabolism while NADPH donates them in reductive biosynthesis.[^leh] The Nernst equation converts those ratios into a gap of more than 100 mV between two nearly identical couples (Worked example): the cell stores redox free energy in **ratios**.

**The proton-motive force.** Across the inner mitochondrial membrane the respiratory chain builds both a voltage and a pH difference, and their sum drives ATP synthase.[^alberts-en] Per mole of H⁺ entering the matrix,

$$\Delta G_{\mathrm{H^+}} = F\,\Delta\psi - RT\ln 10\;\Delta\mathrm{pH}, \qquad \Delta\psi = \psi_{\text{in}} - \psi_{\text{out}} < 0,\quad \Delta\mathrm{pH} = \mathrm{pH}_{\text{in}} - \mathrm{pH}_{\text{out}} > 0.$$

> [!tip] In plain words
> A proton has two reasons to enter the matrix: the inside is electrically negative, and it holds fewer free protons (higher pH). Both terms are negative, so they add up. The total is the energy that each mole of protons releases on entering.

Dividing by $-F$ expresses it in millivolts, the proton-motive force $\Delta p$: each pH unit is worth 61.5 mV at 37 °C. Single-cell measurements in HeLa cells gave a matrix pH of 7.98 against 7.34 in the cytosol[^llopis] (Exercise 5 combines this with a voltage).

**Nernst is the zero-flux condition.** In the Nernst-Planck description of an ion moving by diffusion and drift, the flux vanishes exactly when the concentration ratio equals the Boltzmann factor of the voltage; the [[Goldman-Hodgkin-Katz Equation]] generalizes this zero-current condition to several permeant ions ([[Membrane Potential#Advanced (L3)]]). A measured resting potential equal to one ion's Nernst potential is therefore evidence that only that ion is permeant.

**Concentrations versus activities.** $Q$ is properly built from activities ([[Chemical Potential]]). In a membrane problem, similar ionic environments on the two sides make the activity corrections largely cancel in the ratio; for absolute redox potentials in concentrated or charged environments they do not.

## Mathematical representation

| Situation | Equation | Symbols |
|---|---|---|
| Cell or half-cell | $E = E^\circ - \dfrac{RT}{nF}\ln Q$ | $Q$ reaction quotient, $n$ electrons |
| Half-reaction Ox + $n$e⁻ → Red | $E = E^\circ + \dfrac{RT}{nF}\ln\dfrac{[\mathrm{Ox}]}{[\mathrm{Red}]}$ | $E^\circ$ = midpoint $E_m$ |
| Fraction oxidized | $f_{\text{ox}} = \dfrac{1}{1 + e^{-nF(E - E_m)/RT}}$ | logistic in $E$ |
| Proton-coupled couple | $E^{\circ\prime} = E^\circ - \dfrac{m}{n}\dfrac{RT\ln 10}{F}\,\mathrm{pH}$ | $m$ protons taken up |
| Equilibrium | $E^\circ_{\text{cell}} = \dfrac{RT}{nF}\ln K$ | $K$ equilibrium constant |
| Ion of charge $z$ | $E_{\text{ion}} = \dfrac{RT}{zF}\ln\dfrac{c_{\text{out}}}{c_{\text{in}}}$ | $V_{\text{in}} - V_{\text{out}}$ |
| Driving force | $\Delta G_{\text{in}} = zF(V_m - E_{\text{ion}})$ | per mole moved inwards |

The fraction oxidized is the half-reaction solved for $[\mathrm{Ox}]/([\mathrm{Ox}] + [\mathrm{Red}])$: with $x = nF(E - E_m)/RT$, $[\mathrm{Ox}]/[\mathrm{Red}] = e^{x}$, hence $f_{\text{ox}} = e^x/(1 + e^x)$.

## Computational representation

Constants are exact SI values;[^nist] only concentration ratios enter.

```python
import math

R = 8.314462618   # J mol^-1 K^-1, exact (CODATA)
F = 96485.33212   # C mol^-1, exact (CODATA)


def slope(T: float) -> float:
    """RT/F in volts."""
    return R * T / F


def half_cell(E0: float, n: int, ox: float, red: float, T: float = 298.15) -> float:
    """Potential (V) of Ox + n e- -> Red for the given amounts of Ox and Red."""
    return E0 + slope(T) / n * math.log(ox / red)


def shift_to_ph(E0: float, n: int, m: int, pH: float, T: float = 298.15) -> float:
    """Potential at a given pH, from E0 at pH 0, for a couple taking up m protons."""
    return E0 - (m / n) * slope(T) * math.log(10) * pH


def fraction_oxidized(E: float, Em: float, n: int, T: float = 298.15) -> float:
    return 1 / (1 + math.exp(-n * (E - Em) / slope(T)))


def ion_potential(z: int, c_in: float, c_out: float, T: float = 310.15) -> float:
    """Equilibrium potential V_in - V_out (mV) of an ion of charge z."""
    return 1000 * slope(T) / z * math.log(c_out / c_in)


def inward_dG(z: int, c_in: float, c_out: float, Vm: float, T: float = 310.15) -> float:
    """kJ/mol to move one mole of the ion into the cell at membrane potential Vm (mV)."""
    return z * F * (Vm - ion_potential(z, c_in, c_out, T)) / 1e6


for T in (298.15, 310.15):
    print(f"{T} K: RT/F = {1000 * slope(T):.2f} mV, per decade {1000 * slope(T) * math.log(10):.2f} mV")
print(f"H+/H2 at pH 7: {shift_to_ph(0.0, n=2, m=2, pH=7):.3f} V")
print("fraction oxidized at Em + 59.2 mV:",
      round(fraction_oxidized(0.0592, 0, 1), 3), "(n = 1)", round(fraction_oxidized(0.0592, 0, 2), 3), "(n = 2)")
ions = {"K+": (1, 140, 5), "Na+": (1, 10, 145), "Cl-": (-1, 10, 110), "Ca2+": (2, 1e-4, 1.5)}  # mM
for name, (z, c_in, c_out) in ions.items():
    print(f"{name:4} E = {ion_potential(z, c_in, c_out):+6.1f} mV, "
          f"inward dG at -70 mV = {inward_dG(z, c_in, c_out, -70):+5.1f} kJ/mol")
```

```text
298.15 K: RT/F = 25.69 mV, per decade 59.16 mV
310.15 K: RT/F = 26.73 mV, per decade 61.54 mV
H+/H2 at pH 7: -0.414 V
fraction oxidized at Em + 59.2 mV: 0.909 (n = 1) 0.99 (n = 2)
K+   E =  -89.1 mV, inward dG at -70 mV =  +1.8 kJ/mol
Na+  E =  +71.5 mV, inward dG at -70 mV = -13.6 kJ/mol
Cl-  E =  -64.1 mV, inward dG at -70 mV =  +0.6 kJ/mol
Ca2+ E = +128.5 mV, inward dG at -70 mV = -38.3 kJ/mol
```

Concentrations follow a typical mammalian cell, taking the middle of the tabulated ranges (10 mM for Na⁺ and Cl⁻ inside, 1.5 mM for Ca²⁺ outside).[^alberts11] Keep units explicit: `ion_potential` returns millivolts, `half_cell` volts.

## Worked example

> [!example] NADH versus NADPH in the same cytosol
> Standard potentials at pH 7: NAD⁺/NADH $-0.320$ V, NADP⁺/NADPH $-0.324$ V.[^leh] Assume, for illustration, $[\mathrm{NAD}^+]/[\mathrm{NADH}] = 1000$ and $[\mathrm{NADP}^+]/[\mathrm{NADPH}] = 0.01$ (the direction of both ratios is the textbook one;[^leh] the values are chosen round). At 37 °C, $RT/2F = 13.4$ mV.
> 1. NAD: $E = -0.320 + 0.0134 \ln 1000 = -0.320 + 0.092 = -0.228$ V.
> 2. NADP: $E = -0.324 + 0.0134 \ln 0.01 = -0.324 - 0.062 = -0.386$ V.
> 3. Gap: 158 mV, with NADPH the stronger reductant although the standard potentials differ by only 4 mV.
> 4. Free energy of $\mathrm{NADPH} + \mathrm{NAD}^+ \to \mathrm{NADP}^+ + \mathrm{NADH}$: $\Delta G = -nF\,(E_{\text{acceptor}} - E_{\text{donor}}) = -2 \times 96\,485 \times 0.158 = -30.5$ kJ/mol, against $-0.8$ kJ/mol under standard conditions.
>
> Lesson: two pools with near-identical $E^{\circ\prime}$ can serve opposite roles because the cell holds them at different ratios. A model that uses $E^{\circ\prime}$ alone would call this reaction neutral.

## Common misconceptions

> [!warning] "The standard potential tells which way electrons flow in the cell"
> $E^\circ$ or $E^{\circ\prime}$ describes 1 M of every species. Electrons flow toward the couple with the higher **actual** potential, and the Nernst term can move a couple by more than 100 mV (Worked example).

> [!warning] "Doubling the concentration ratio doubles the potential"
> The dependence is logarithmic: a tenfold change shifts $E$ by 59.2/$n$ mV at 25 °C, a doubling by only 17.8/$n$ mV. Huge gradients are needed for large voltages, which is why ion ratios of 10 to $10^4$ give potentials of tens to about a hundred millivolts.

> [!warning] "59 mV is a constant of nature"
> It is $(RT/F)\ln 10$ at 25 °C; it grows with absolute temperature (61.5 mV at 37 °C) and is divided by $n$ or $z$. A Ca²⁺ gradient is worth only half as many millivolts per decade as a K⁺ gradient.

> [!warning] "The Nernst potential is the resting potential"
> Only if a single ion is permeant. Real resting potentials are weighted averages of several Nernst potentials ([[Goldman-Hodgkin-Katz Equation]]); the Nernst potential of each ion is where its own net flux would stop.

## Exercises

> [!question] Exercise 1 (L2)
> A one-electron heme protein has $E^{\circ\prime} = +0.25$ V. Compute its potential at 25 °C when $[\mathrm{Ox}]/[\mathrm{Red}] = 10$, when it is $0.1$, and when it is 10 % oxidized.

> [!success]- Solution
> $E = 0.25 + 0.0592\log_{10}(\text{ratio})$: 0.309 V for 10, 0.191 V for 0.1. At 10 % oxidized the ratio is $1/9$: $0.25 - 0.0592 \times 0.954 = 0.194$ V. Checked with `half_cell(0.25, 1, 1, 9)`.

> [!question] Exercise 2 (L2)
> By how many millivolts per pH unit does the potential of fumarate + 2H⁺ + 2e⁻ → succinate change at 25 °C? And that of NAD⁺ + H⁺ + 2e⁻ → NADH?

> [!success]- Solution
> The slope is $-(m/n) \times 59.2$ mV per pH unit. Fumarate: $m = n = 2$, so $-59.2$ mV/pH. NAD⁺: $m = 1$, $n = 2$, so $-29.6$ mV/pH. A couple without protons ($m = 0$), like a cytochrome, does not depend on pH in this model.

> [!question] Exercise 3 (L2)
> With 100 nM free Ca²⁺ in the cytosol and 1.5 mM outside, compute $E_{\text{Ca}}$ at 37 °C and the free energy of Ca²⁺ entry at $V_m = -70$ mV. Which way does Ca²⁺ move when channels open?

> [!success]- Solution
> $E_{\text{Ca}} = (26.73/2)\ln(1.5/10^{-4}) = 13.37 \times 9.62 = +128.5$ mV. $\Delta G_{\text{in}} = 2F(V_m - E_{\text{Ca}}) = 2 \times 96\,485 \times (-0.1985) = -38.3$ kJ/mol: entry is strongly downhill, both the voltage and the concentration push Ca²⁺ in.

> [!question] Exercise 4 (L3, Python)
> An invented redox titration of a heme protein at 25 °C gives the fraction oxidized $f$ = 0.03, 0.11, 0.39, 0.74, 0.94 at $E$ = 170, 210, 250, 290, 330 mV. Linearize the Nernst equation, fit $n$ and $E_m$, and say whether the protein is a one- or two-electron carrier.

> [!success]- Solution
> $\log_{10}\frac{f}{1-f} = \frac{n}{59.16\ \text{mV}}(E - E_m)$ is a line in $E$ with slope $n/59.16$ and intercept $-nE_m/59.16$ ([[Linear Regression]]).
> ```python
> import math
> import statistics
>
> E_mV = [170, 210, 250, 290, 330]          # invented titration
> f_ox = [0.03, 0.11, 0.39, 0.74, 0.94]
> y = [math.log10(f / (1 - f)) for f in f_ox]
> fit = statistics.linear_regression(E_mV, y)
> n = fit.slope * 59.16
> Em = -fit.intercept / fit.slope
> print(f"n = {n:.2f}, Em = {Em:.0f} mV")
> ```
> Output: `n = 1.00, Em = 261 mV`. A slope of one decade per 59 mV identifies a one-electron carrier; $n = 2$ would give one decade per 30 mV. The extreme points carry the most noise, since $\log(f/(1-f))$ diverges near 0 and 1.

> [!question] Exercise 5 (L3)
> Take the HeLa matrix and cytosolic pH values (7.98 and 7.34), assume the intermembrane space is at cytosolic pH and $\Delta\psi = -150$ mV (inside negative, assumed). Compute $\Delta G$ per mole of H⁺ entering the matrix at 37 °C and the proton-motive force. If making one ATP in the matrix costs +50 kJ/mol (assumed), how many protons must enter per ATP at least?

> [!success]- Solution
> $\Delta G = F\Delta\psi - RT\ln 10\,\Delta\mathrm{pH} = 96\,485 \times (-0.150) - 5.938 \times 10^3 \times 0.64 = -14.5 - 3.8 = -18.3$ kJ/mol, so $\Delta p = 18.3 \times 10^3/F = 189$ mV. Protons: $50/18.3 = 2.74$, so at least 3 per ATP. The voltage contributes about four fifths of the force.

## Mastery checklist

- [ ] 1 Recognized: I can write the Nernst equation and say what $E^\circ$, $n$ and $Q$ are.
- [ ] 2 Understood: I can derive it from $\Delta G = \Delta G^\circ + RT\ln Q$, explain the midpoint potential and why the slope is 59.2/$n$ mV per decade at 25 °C.
- [ ] 3 Practiced: I can compute half-cell, pH-corrected and ionic equilibrium potentials and driving forces, and fit a redox titration in Python.
- [ ] 4 Applied: I used measured metabolite or ion concentrations to decide the direction of a redox reaction or transport step in a model.
- [ ] 5 Explained: I can teach why ratios rather than standard potentials set redox roles (NADH versus NADPH), how the proton-motive force combines voltage and pH, and when activities matter.

## References

[^c174]: [[Chemistry 2e (OpenStax)]], ch. 17, §17.4 "Potential, Free Energy, and Equilibrium" (the Nernst equation from $\Delta G = \Delta G^\circ + RT\ln Q$ and $\Delta G = -nFE$; the 0.0592 V/$n$ form at 298.15 K; relation between $E^\circ_{\text{cell}}$ and $K$; concentration cells).
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA: molar gas constant $R = 8.314\,462\,618\ldots$ J mol⁻¹ K⁻¹ and Faraday constant $F = N_A e = 96\,485.332\,12\ldots$ C mol⁻¹, both exact since the 2019 SI.
[^leh]: [[Lehninger Principles of Biochemistry (Nelson)]], 8th ed. (2021), treatment of biological oxidation-reduction reactions ($E = E^{\circ\prime} + (RT/nF)\ln([\text{electron acceptor}]/[\text{electron donor}])$; standard reduction potentials at pH 7, including $2\mathrm{H}^+/\mathrm{H}_2$ −0.414 V, NAD⁺/NADH −0.320 V and NADP⁺/NADPH −0.324 V; high NAD⁺/NADH and high NADPH/NADP⁺ ratios in cells, NAD⁺ serving catabolic oxidations and NADPH reductive biosynthesis).
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of oxidative phosphorylation (cytochromes as one-electron carriers whose heme iron cycles between Fe³⁺ and Fe²⁺).
[^alberts11]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), ch. 11, Table 11-1 (ion concentrations inside and outside a typical mammalian cell: K⁺ 140 and 5 mM, Na⁺ 5-15 and 145 mM, Cl⁻ 5-15 and 110 mM, Ca²⁺ about $10^{-4}$ and 1-2 mM).
[^alberts-en]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of energy conversion (the proton-motive force across the inner mitochondrial membrane combines a membrane potential and a pH gradient and drives ATP synthase).
[^llopis]: [[Llopis 1998 - Measurement of Cytosolic, Mitochondrial, and Golgi pH in Single Living Cells with Green Fluorescent Proteins]], *PNAS* 95:6803-6808 (resting matrix pH 7.98 and cytosolic pH 7.34 in HeLa cells).
