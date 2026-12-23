---
aliases:
  - GHK Equation
  - Goldman Equation
  - GHK Voltage Equation
  - Constant-Field Equation
  - Équation de Goldman-Hodgkin-Katz
tags:
  - type/concept
  - domain/physics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Membrane Potential]]"
  - "[[Nernst Equation]]"
  - "[[Diffusion]]"
  - "[[Electric Potential]]"
  - "[[Logarithm]]"
related:
  - "[[Ion Channel]]"
  - "[[Action Potential]]"
  - "[[Hodgkin-Huxley Model]]"
  - "[[Neuron]]"
  - "[[Membrane Transport]]"
  - "[[Ohm's Law]]"
  - "[[Lipid Bilayer]]"
projects: []
sources:
  - "[[Goldman 1943 - Potential, Impedance, and Rectification in Membranes]]"
  - "[[Hodgkin 1949 - The Effect of Sodium Ions on the Electrical Activity of the Giant Axon of the Squid]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
---

# Goldman-Hodgkin-Katz Equation

> [!abstract]
> When a membrane lets several ions through, its resting potential is the voltage at which their currents cancel; the Goldman-Hodgkin-Katz equation computes it from each ion's permeability and its concentrations on both sides.

## Definition

The **Goldman-Hodgkin-Katz (GHK) voltage equation** gives the membrane potential $V = \phi_\text{in} - \phi_\text{out}$ at which the net electric current carried by several permeant ions is zero, from their permeabilities $P_i$ and concentrations. For K⁺, Na⁺ and Cl⁻:

$$V = \frac{k_BT}{e}\,\ln\frac{P_K[\text{K}^+]_\text{out} + P_\text{Na}[\text{Na}^+]_\text{out} + P_\text{Cl}[\text{Cl}^-]_\text{in}}{P_K[\text{K}^+]_\text{in} + P_\text{Na}[\text{Na}^+]_\text{in} + P_\text{Cl}[\text{Cl}^-]_\text{out}}.$$

> [!tip] In plain words
> Each ion pulls the voltage toward its own equilibrium value, and counts in proportion to how easily it crosses the membrane. Chloride is upside down, inside on top, because its charge is negative.

It rests on Goldman's 1943 solution of ion motion through a membrane under a **constant electric field**;[^goldman] Hodgkin and Katz applied it with permeability ratios to the squid giant axon in 1949.[^hk] Its derivation and a first numerical example are in [[Membrane Potential#Advanced (L3)]]; this note uses the equation.

## Why it matters

- **Reading potentials as permeabilities.** A measured resting or reversal potential, plugged into GHK, becomes a permeability ratio. This is how Hodgkin and Katz described the squid membrane at rest and during activity,[^hk] and how patch-clamp studies report the selectivity of an [[Ion Channel]] (Worked example).
- **The resting state of excitable cells.** The [[Action Potential]] starts from the GHK potential of a K⁺-dominated membrane and peaks near the potential of a Na⁺-dominated one.
- **Changing the medium.** Every model of how a cell responds to a new external ion concentration, or to a drug or variant that changes one channel's permeability, recomputes this equation ([[Neuron]], [[Hodgkin-Huxley Model]]).

## Core (L2)

### Only ratios matter

Dividing numerator and denominator by $P_K$ shows that the potential depends on $\alpha = P_\text{Na}/P_K$ and $\beta = P_\text{Cl}/P_K$, not on absolute permeabilities. For the squid axon at rest Hodgkin and Katz found $P_K : P_\text{Na}$ of about $1 : 0.04$, and they showed that its electrical activity depends on external sodium: during a spike the Na⁺ term takes over.[^hk] With the mammalian concentrations of [[Membrane Potential#Core (L1)]] (K⁺ 140 mM in, 5 out; Na⁺ 10 in, 145 out),[^alberts11] Cl⁻ left out and $\alpha = 0.04$, at 37 °C ($k_BT/e = 26.73$ mV):[^nist]

$$V = 26.73\ \text{mV} \times \ln\frac{5 + 0.04 \times 145}{140 + 0.04 \times 10} = 26.73 \times \ln\frac{10.8}{140.4} = -68.6\ \text{mV}.$$

> [!tip] In plain words
> Sodium outside counts for only 4 % of its concentration, yet this gives 5.8, more than the 5 of potassium. That small leak moves the voltage from −89 mV, the value for potassium alone, to about −69 mV.

### A logarithm of averaged concentrations, not an average of potentials

GHK averages **concentrations** with permeability weights, then takes one logarithm. The conductance model of [[Membrane Potential#Deeper (L2)]] averages **Nernst potentials** with conductance weights. They are different formulas: with the same ratio 0.04 used as a conductance ratio, the weighted average gives $(-89.1 + 0.04 \times 71.5)/1.04 = -82.9$ mV, not −68.6 mV. A permeability is a property of the pathway; a conductance also depends on how many ions are available to carry current, hence on concentrations and voltage (Advanced).

### External potassium sets the resting potential

![[ghk-external-potassium.svg]]

Raising $[\text{K}^+]_\text{out}$ depolarizes the cell. At high $[\text{K}^+]_\text{out}$ the K⁺ terms dominate both sums and GHK joins the Nernst line, 61.5 mV per tenfold change; at low $[\text{K}^+]_\text{out}$ the small Na⁺ terms are no longer negligible and the curve flattens. The larger $\alpha$, the earlier it departs from $E_K$. A slope below 61.5 mV per decade in such an experiment is the signature of a second permeant ion, and fitting the curve gives $\alpha$.

### Reversal potentials measure selectivity

For a channel studied in isolation, GHK predicts the voltage at which its current reverses. In a **bi-ionic** experiment, with only K⁺ inside and only Na⁺ outside, the equation collapses to

$$V_\text{rev} = \frac{k_BT}{e}\ln\frac{P_\text{Na}[\text{Na}^+]_\text{out}}{P_K[\text{K}^+]_\text{in}} \quad\Longrightarrow\quad \frac{P_\text{Na}}{P_K} = \frac{[\text{K}^+]_\text{in}}{[\text{Na}^+]_\text{out}}\, e^{eV_\text{rev}/k_BT}.$$

> [!tip] In plain words
> The voltage at which the current stops tells which ion crosses more easily. With equal concentrations on the two sides, 0 mV means equal permeabilities, and each extra 26.7 mV (at 37 °C) multiplies the sodium to potassium ratio by about 2.7.

Likewise, replacing external Na⁺ by another cation X at the same concentration shifts the reversal potential by $\Delta V$, and $P_X/P_\text{Na} = e^{e\Delta V/k_BT}$. A nonselective cation channel ($P_\text{Na} = P_K$) in the mammalian gradients reverses near 0 mV, because $10 + 140 = 145 + 5$ (Computational representation).

## Advanced (L3)

### The current equation and rectification

The same constant-field flux gives the **GHK current equation** for one ion of valence $z_i$ (outward positive):

$$I_i = P_i\, z_i^2 \frac{F^2 V}{RT}\, \frac{[i]_\text{in} - [i]_\text{out}\, e^{-z_iFV/RT}}{1 - e^{-z_iFV/RT}}.$$

> [!tip] In plain words
> The fraction compares the ions inside with those outside, the latter weighted by the effect of the voltage. The current is zero when the two terms balance, which happens at the equilibrium voltage of that ion.

It is not [[Ohm's Law|Ohmic]]. With K⁺ at 140 mM inside and 5 mM outside, the outward current 40 mV above $E_K$ is twice the inward current 40 mV below it (Exercise 4): a pathway of fixed permeability conducts better in the direction where more ions are available. Goldman's title names this effect: rectification in asymmetric systems.[^goldman] Measured current-voltage curves are therefore compared with GHK, not with a straight line, before concluding that a channel's gating depends on voltage ([[Ion Channel]]).

### Divalent ions: no closed form

The logarithmic voltage equation requires all ions to share $|z| = 1$, so that every current carries the same factor $u/(1 - e^{-u})$. With Ca²⁺ or Mg²⁺ present, write $\sum_i I_i(V) = 0$ with the current equation and solve it numerically (bisection in the code below). A channel permeable to Ca²⁺ reverses at more positive potentials than one permeable only to monovalent cations, because $E_\text{Ca}$ is above +120 mV ([[Membrane Potential#Exercises]]).

### The electrogenic pump

The Na⁺-K⁺ pump exports 3 Na⁺ and imports 2 K⁺ per cycle.[^alberts11] At steady state the passive fluxes must replace what it moves: passive Na⁺ influx is 3/2 times passive K⁺ efflux. Writing both with the GHK flux (same prefactor for two cations) and setting $P_\text{Na}([\text{Na}]_\text{in} - [\text{Na}]_\text{out} w) = -\tfrac{3}{2} P_K([\text{K}]_\text{in} - [\text{K}]_\text{out} w)$, with $w = e^{-eV/k_BT}$, gives

$$V = \frac{k_BT}{e}\ln\frac{r P_K [\text{K}^+]_\text{out} + P_\text{Na}[\text{Na}^+]_\text{out}}{r P_K [\text{K}^+]_\text{in} + P_\text{Na}[\text{Na}^+]_\text{in}}, \qquad r = \tfrac{3}{2}.$$

> [!tip] In plain words
> It is the same recipe as without the pump, except that each potassium term counts 1.5 times as much, because 3 sodium ions are exchanged for 2 potassium ions. This pulls the voltage a little closer to potassium's own value.

The pump's net outward charge adds −5 mV to the example above (−73.8 instead of −68.6 mV): a real but modest contribution, consistent with the pump maintaining the gradients rather than making the potential ([[Membrane Potential#Common misconceptions]]).

### When the assumptions fail

The constant field, ions crossing independently of each other and permeabilities independent of concentration are modelling choices. Permeabilities fitted with GHK are then **effective** parameters of a given set of conditions: when a fit requires them to change with concentration, the independence assumption has failed, and the channel needs a model with binding sites in its pore.

## Mathematical representation

- $V = \phi_\text{in} - \phi_\text{out}$; $P_i$ permeability (m/s); $[i]$ concentration; $z_i$ valence; $k_B$, $e$, $T$, $R = N_Ak_B$, $F = N_Ae$ as in [[Membrane Potential]].
- **Voltage equation** (monovalent): $V = \dfrac{k_BT}{e}\ln\dfrac{\sum_\text{cations} P_c[c]_\text{out} + \sum_\text{anions} P_a[a]_\text{in}}{\sum_\text{cations} P_c[c]_\text{in} + \sum_\text{anions} P_a[a]_\text{out}}$.
- **Current equation**: $I_i(V) = P_i z_i^2 \dfrac{F^2V}{RT}\dfrac{[i]_\text{in} - [i]_\text{out}e^{-u_i}}{1 - e^{-u_i}}$, $u_i = \dfrac{z_iFV}{RT}$; $I_i(0) = P_i z_i F([i]_\text{in} - [i]_\text{out})$.
- **Zero current**: $\sum_i I_i(V_\text{rev}) = 0$; for monovalent ions it reduces to the voltage equation.
- **Bi-ionic ratio**: $P_X/P_Y = \dfrac{[Y]_\text{in}}{[X]_\text{out}}\,e^{eV_\text{rev}/k_BT}$.
- **Pump-corrected**: K⁺ terms multiplied by $r$, the ratio of Na⁺ to K⁺ moved per cycle.

## Computational representation

Concentrations in mM equal mol/m³, so the currents come out in A/m² for a permeability in m/s; the permeability scale cancels in every potential.

```python
import math

K_B = 1.380649e-23        # J/K (exact)
E = 1.602176634e-19       # C (exact)
N_A = 6.02214076e23       # 1/mol (exact)
F, R = N_A * E, N_A * K_B


def ghk_current(z, P, c_in, c_out, V_mV, T=310.15):
    """GHK current density (A/m^2, outward positive) of one ion species.
    P in m/s, concentrations in mol/m^3 (= mM), V = V_in - V_out in mV."""
    u = z * F * (V_mV / 1000) / (R * T)
    if abs(u) < 1e-9:                                  # limit V -> 0
        return P * z * F * (c_in - c_out)
    return P * z * F * u * (c_in - c_out * math.exp(-u)) / (1 - math.exp(-u))


def reversal_potential(ions, T=310.15, lo=-200.0, hi=200.0):
    """Zero total current (mV) by bisection; ions = [(z, P, c_in, c_out), ...]."""
    total = lambda v: sum(ghk_current(z, P, ci, co, v, T) for z, P, ci, co in ions)
    for _ in range(60):
        mid = (lo + hi) / 2
        lo, hi = (lo, mid) if total(lo) * total(mid) <= 0 else (mid, hi)
    return (lo + hi) / 2


def ghk_k_na(a, k_in, k_out, na_in, na_out, T=310.15, r=1.0):
    """Closed-form GHK voltage (mV) for K+ and Na+, a = P_Na / P_K.
    r = 3/2 adds an electrogenic pump moving 3 Na+ out per 2 K+ in."""
    vt = 1000 * K_B * T / E
    return vt * math.log((r * k_out + a * na_out) / (r * k_in + a * na_in))


P = 1e-8                                               # m/s; an arbitrary scale, only ratios matter
rest = [(1, P, 140, 5), (1, 0.04 * P, 10, 145)]        # K+, Na+ (mM, Alberts table)
print(f"K+ and Na+, bisection   : {reversal_potential(rest):+6.1f} mV")
print(f"K+ and Na+, closed form : {ghk_k_na(0.04, 140, 5, 10, 145):+6.1f} mV")
print(f"... with the 3:2 pump   : {ghk_k_na(0.04, 140, 5, 10, 145, r=1.5):+6.1f} mV")
cation = [(1, P, 10, 145), (1, P, 140, 5)]             # nonselective channel, P_Na = P_K (invented)
print(f"P_Na = P_K              : {reversal_potential(cation):+6.1f} mV")
print(f"... plus Ca2+, P_Ca = 10: {reversal_potential(cation + [(2, 10 * P, 1e-4, 1.5)]):+6.1f} mV")
print("K_out (mM)   E_K (mV)   GHK (mV)")
vt = 1000 * K_B * 310.15 / E
for ko in (1, 2.5, 5, 10, 20, 50, 100):
    print(f"{ko:10.1f} {vt * math.log(ko / 140):+10.1f} {ghk_k_na(0.04, 140, ko, 10, 145):+10.1f}")
```

```text
K+ and Na+, bisection   :  -68.6 mV
K+ and Na+, closed form :  -68.6 mV
... with the 3:2 pump   :  -73.8 mV
P_Na = P_K              :   -0.0 mV
... plus Ca2+, P_Ca = 10:   +4.5 mV
K_out (mM)   E_K (mV)   GHK (mV)
       1.0     -132.1      -80.9
       2.5     -107.6      -75.6
       5.0      -89.1      -68.6
      10.0      -70.5      -58.4
      20.0      -52.0      -45.3
      50.0      -27.5      -24.7
     100.0       -9.0       -7.6
```

The numerical root agrees with the closed form for monovalent ions, and the same solver handles Ca²⁺, where no closed form exists. The table is the data of the figure.

## Worked example

> [!example] Selectivity of a channel from one reversal potential (invented recording)
> A patch at 22 °C has 150 mM K⁺ on the cytoplasmic side and 150 mM Na⁺ on the external side, no other permeant ion. The channel's current reverses at $V_\text{rev} = -60$ mV.
> 1. **Thermal voltage** at 295.15 K: $k_BT/e = 25.43$ mV.
> 2. **Bi-ionic GHK**: $P_\text{Na}/P_K = \dfrac{150}{150}\,e^{-60/25.43} = e^{-2.36} = 0.094$.
> 3. **Reading.** The channel passes K⁺ about ten times more readily than Na⁺: K⁺-preferring, but far less selective than the resting squid membrane (0.04).[^hk]
> 4. **Prediction.** In the mammalian gradients at 37 °C, a membrane dominated by this channel would rest at $26.73 \ln\frac{5 + 0.094 \times 145}{140 + 0.094 \times 10} = -54.1$ mV, about 15 mV above a membrane with $\alpha = 0.04$: selectivity sets how negative a cell can be.

## Common misconceptions

> [!warning] "GHK is the conductance-weighted average of Nernst potentials"
> The weighted average averages potentials; GHK averages concentrations inside one logarithm. With the same ratio 0.04 they give −82.9 and −68.6 mV. Each is exact for its own model (ohmic channels or constant-field diffusion); a permeability ratio is not a conductance ratio.

> [!warning] "The resting potential always moves 61.5 mV per tenfold change of external K⁺"
> Only when K⁺ dominates both sums, at high $[\text{K}^+]_\text{out}$. Near physiological values the slope is much smaller (Exercise 2), because Na⁺ terms weigh in.

> [!warning] "A channel with constant permeability is a fixed resistor"
> Its current-voltage curve bends whenever the concentrations differ on the two sides (rectification). Curvature alone does not prove voltage-dependent gating.

> [!warning] "GHK needs absolute permeabilities"
> Only ratios enter. A paper quoting $P_\text{Na}/P_K$ gives everything the voltage equation needs; absolute values matter only for currents.

## Exercises

> [!question] Exercise 1 (L2)
> With the mammalian concentrations above, compute the GHK potential at 37 °C for $P_\text{Na}/P_K = 0.04$ and for $P_\text{Na}/P_K = 20$ (an illustrative spike value), Cl⁻ ignored. Compare the second with $E_\text{Na} = +71.5$ mV.

> [!success]- Solution
> $26.73 \ln\frac{5 + 5.8}{140 + 0.4} = -68.6$ mV and $26.73 \ln\frac{5 + 20 \times 145}{140 + 20 \times 10} = 26.73 \ln\frac{2905}{340} = +57.3$ mV. A 500-fold change of the ratio swings the potential by 126 mV and reverses its sign. The peak stays 14 mV below $E_\text{Na}$ because K⁺ is still permeant: no real membrane reaches a pure Nernst potential.

> [!question] Exercise 2 (L2)
> Using the table of the Computational representation, compute the change of the GHK potential per doubling of $[\text{K}^+]_\text{out}$ from 2.5 to 5 mM and from 50 to 100 mM, and compare with the Nernst value per doubling, $26.73 \ln 2$.

> [!success]- Solution
> $-68.6 - (-75.6) = 7.0$ mV, then $-7.6 - (-24.7) = 17.1$ mV, against $26.73 \times 0.693 = 18.5$ mV. Around physiological K⁺ the cell is only partly a "K⁺ electrode"; at high K⁺ it behaves almost like one. Fitting the whole curve, not a single point, is what pins down $\alpha$.

> [!question] Exercise 3 (L2)
> Derive the bi-ionic formula $P_\text{Na}/P_K = ([\text{K}^+]_\text{in}/[\text{Na}^+]_\text{out})\,e^{eV_\text{rev}/k_BT}$ from the voltage equation. Which assumption makes it usable with a single measurement?

> [!success]- Solution
> With no Na⁺ inside and no K⁺ outside, the numerator keeps only $P_\text{Na}[\text{Na}^+]_\text{out}$ and the denominator only $P_K[\text{K}^+]_\text{in}$. Exponentiate $V_\text{rev} = \frac{k_BT}{e}\ln\frac{P_\text{Na}[\text{Na}^+]_\text{out}}{P_K[\text{K}^+]_\text{in}}$ and solve for the ratio. One number suffices because GHK assumes the permeabilities do not depend on concentrations; repeating the measurement at other concentrations tests that assumption.

> [!question] Exercise 4 (L3, Python)
> With `ghk_current`, compute the K⁺ current (140 mM in, 5 mM out, 37 °C) at $E_K + 40$ mV and $E_K - 40$ mV. Compute the ratio of outward to inward current and the two chord conductances $I/(V - E_K)$.

> [!success]- Solution
> ```python
> P = 1e-8
> ek = 1000 * K_B * 310.15 / E * math.log(5 / 140)
> out = ghk_current(1, P, 140, 5, ek + 40)
> inw = ghk_current(1, P, 140, 5, ek - 40)
> print(f"E_K = {ek:.1f} mV, ratio = {out / -inw:.2f}, chords = {out / 40:.2e} and {inw / -40:.2e} S/m^2")
> ```
> Output: `E_K = -89.1 mV, ratio = 2.00, chords = 9.13e-04 and 4.56e-04 S/m^2`. The same permeability gives twice the conductance for outward current, because 28 times more K⁺ is available inside. An ohmic model with a single $g_K$ cannot reproduce this.

> [!question] Exercise 5 (L3)
> Derive the pump-corrected equation of the Advanced section, then evaluate it with and without the pump ($r = 3/2$ or 1) for $P_\text{Na}/P_K$ = 0.01, 0.04 and 0.1. When does the pump matter most?

> [!success]- Solution
> From $P_\text{Na}([\text{Na}]_\text{in} - [\text{Na}]_\text{out}w) = -r P_K([\text{K}]_\text{in} - [\text{K}]_\text{out}w)$, collect the $w$ terms: $w = \frac{rP_K[\text{K}]_\text{in} + P_\text{Na}[\text{Na}]_\text{in}}{rP_K[\text{K}]_\text{out} + P_\text{Na}[\text{Na}]_\text{out}}$, and $V = -\frac{k_BT}{e}\ln w$. With `ghk_k_na`: −82.3 → −84.3 mV, −68.6 → −73.8 mV and −52.9 → −60.4 mV. The pump's direct effect grows with the Na⁺ leak it must balance: 2 mV for a tight membrane, 7.5 mV for a leaky one.

## Mastery checklist

- [ ] 1 Recognized: I can write the GHK voltage equation for K⁺, Na⁺ and Cl⁻ and say what each term means.
- [ ] 2 Understood: I can explain why only permeability ratios matter, why GHK differs from the conductance-weighted average, and why the curve against external K⁺ bends.
- [ ] 3 Practiced: I can compute resting and reversal potentials, permeability ratios from reversal potentials, and GHK currents in Python, including divalent ions.
- [ ] 4 Applied: I extracted a permeability ratio from a real recording or published reversal potentials and checked it against the GHK prediction.
- [ ] 5 Explained: I can teach the constant-field assumptions, rectification, the pump correction, and what a concentration-dependent permeability reveals about a channel.

## References

[^goldman]: [[Goldman 1943 - Potential, Impedance, and Rectification in Membranes]], *Journal of General Physiology* 27(1):37-60 (constant-field solution of ion motion; rectification in asymmetric systems, increasing with membrane potential; application to the squid giant axon).
[^hk]: [[Hodgkin 1949 - The Effect of Sodium Ions on the Electrical Activity of the Giant Axon of the Squid]], *Journal of Physiology* 108(1):37-77 (dependence of the axon's electrical activity on external sodium; resting $P_K/P_\text{Na}$ of about 25, i.e. about 1 : 0.04).
[^alberts11]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), ch. 11, Table 11-1 (ion concentrations of a typical mammalian cell) and the Na⁺-K⁺ pump (3 Na⁺ out, 2 K⁺ in per cycle).
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA: Boltzmann constant, elementary charge and Avogadro constant, exact since the 2019 SI.
