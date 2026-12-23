---
aliases:
  - FRET
  - Fluorescence Resonance Energy Transfer
  - Förster Transfer
  - Transfert d'énergie par résonance de type Förster
tags:
  - type/concept
  - domain/chemistry
  - domain/physics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Fluorescence]]"
  - "[[Spectroscopy]]"
  - "[[Beer-Lambert Law]]"
  - "[[Photon]]"
related:
  - "[[Fluorescence Microscopy]]"
  - "[[Polarization]]"
  - "[[Diffraction Limit]]"
  - "[[Super-Resolution Microscopy]]"
  - "[[Protein Structure]]"
  - "[[Protein Folding]]"
  - "[[Protein-Protein Interaction Network]]"
  - "[[Quantitative Polymerase Chain Reaction]]"
  - "[[Molecular Dynamics Simulation]]"
projects: []
sources:
  - "[[Principles of Fluorescence Spectroscopy (Lakowicz)]]"
  - "[[Förster 1948 - Intermolecular Energy Migration and Fluorescence]]"
  - "[[Stryer 1967 - Energy Transfer - A Spectroscopic Ruler]]"
  - "[[NobelPrize.org]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
---

# Förster Resonance Energy Transfer

> [!abstract]
> An excited dye can hand its energy, without emitting light, to a second dye a few nanometers away; because the efficiency falls with the sixth power of the distance, measuring it gives a ruler for distances of 1 to 10 nm, the scale of proteins and their complexes.

## Definition

**Förster resonance energy transfer** (FRET) is the nonradiative transfer of excitation energy from an excited **donor** fluorophore to a nearby **acceptor** through dipole-dipole coupling: no photon is emitted and reabsorbed.[^lak] Its rate constant and efficiency are

$$k_T = \frac{1}{\tau_D}\left(\frac{R_0}{r}\right)^6, \qquad E = \frac{R_0^6}{R_0^6 + r^6},$$

where $r$ is the donor-acceptor distance, $\tau_D$ the donor lifetime without acceptor, and $R_0$ the **Förster distance**, at which half of the excitations are transferred.[^lak] Förster developed the theory in 1948.[^forster]

> [!tip] In plain words
> The sixth power makes the transfer work almost like a switch around $R_0$. At $R_0$, half of the excitations pass to the acceptor; at half that distance, about 98 %; at twice that distance, under 2 %.

## Why it matters

- **A ruler between structure and imaging.** Atomic structures resolve ångströms, light microscopes about half a wavelength;[^nobel] FRET covers the 1-10 nm range in between, where proteins change conformation and bind partners ([[Protein Structure]], [[Protein Folding]]).
- **Interaction versus colocalization.** Two proteins in the same diffraction-limited spot may be 200 nm apart; FRET between their labels requires them to be within a few nanometers, much closer to direct contact ([[Diffraction Limit]], [[Protein-Protein Interaction Network]]).
- **Sensors and probes.** Any binding event or conformational change that moves two dyes turns into a ratio of colors. Hybridization probes in which a quencher sits next to the fluorophore until the probe binds its target exploit the same short-range transfer ([[Quantitative Polymerase Chain Reaction]]).[^lak]
- **Distances for models.** FRET efficiencies converted into distances can test or constrain structural models and simulations, provided their uncertainty is propagated honestly ([[Molecular Dynamics Simulation]]).

## Core (L2)

**Conditions for transfer.** FRET requires (1) overlap between the donor's emission spectrum and the acceptor's absorption spectrum, (2) a short distance, (3) a favorable relative orientation of the two transition dipoles, and (4) a donor that would otherwise fluoresce.[^lak] All four enter $R_0$.

**From rates to efficiency.** From the donor's excited state, transfer ($k_T$) competes with all other decay routes ($1/\tau_D$; see [[Fluorescence#Lifetime and quantum yield]]). The fraction that goes by transfer is

$$E = \frac{k_T}{k_T + 1/\tau_D} = \frac{(R_0/r)^6}{(R_0/r)^6 + 1} = \frac{1}{1 + (r/R_0)^6}.$$

> [!tip] In plain words
> The excited donor has two ways out: pass its energy to the acceptor or lose it by itself. $E$ is the share that takes the first: if transfer is 4 times faster than the rest, 80 %. Dividing top and bottom by $1/\tau_D$ leaves only distances.

![[fret-efficiency-distance.svg]]

The sixth power makes the curve a steep switch: from $E = 0.98$ at $0.5R_0$ to 0.015 at $2R_0$. Distances are measurable between about $0.5R_0$ and $1.5R_0$; outside, $E$ saturates near 1 or 0.

**The Förster distance.** $R_0$ is computed from spectra:[^lak]

$$R_0 = 0.0211\,\big(\kappa^2\, n^{-4}\, \Phi_D\, J\big)^{1/6}\ \text{nm}, \qquad J = \int F_D(\lambda)\,\varepsilon_A(\lambda)\,\lambda^4\,d\lambda,$$

with $\kappa^2$ the orientation factor (2/3 for dyes that tumble rapidly and randomly), $n$ the refractive index of the medium, $\Phi_D$ the donor quantum yield, $F_D$ the donor emission spectrum normalized to unit area, $\varepsilon_A$ the acceptor molar absorption coefficient in M⁻¹ cm⁻¹ ([[Beer-Lambert Law]]) and $\lambda$ in nm, so that $J$ is in M⁻¹ cm⁻¹ nm⁴. The constant 0.0211 nm collects $9000\ln 10/(128\pi^5 N_A)$ and unit conversions (checked in the code below). Förster distances are typically 2 to 9 nm,[^lak] the size of proteins; Förster's own estimates were about 5 nm for fluorescein and 8 nm for chlorophyll a.[^forster]

> [!tip] In plain words
> $J$ adds up, over all wavelengths (∫), how well the donor's emission matches what the acceptor absorbs. A better match, a brighter donor or a better orientation lengthens $R_0$, but the sixth root dampens it all: 64 times more $J$ only doubles the distance.

**Measuring $E$.** Transfer quenches the donor and lights up the acceptor, so three readouts give the efficiency:[^lak]

- donor intensity: $E = 1 - F_{DA}/F_D$, with and without acceptor;
- donor lifetime: $E = 1 - \tau_{DA}/\tau_D$, independent of concentration;
- sensitized acceptor emission when only the donor is excited, after correcting for spectral spillover ([[Fluorescence#Advanced (L3)]]).

The distance then follows from $r = R_0\,(1/E - 1)^{1/6}$.

**The ruler is real.** Stryer and Haugland placed a naphthyl donor and a dansyl acceptor at the two ends of polyproline oligomers of increasing length, treated as rigid rods, and found that the efficiency fell with the inverse sixth power of the distance, as Förster's theory predicts; they proposed energy transfer as a "spectroscopic ruler".[^stryer]

**Bio: two kinds of experiment.**

- **Intramolecular.** Label one protein or nucleic acid at two sites; a conformational change (folding, a hinge closing, a ligand-induced switch) changes $r$ and therefore $E$.
- **Intermolecular.** Put the donor on one partner and the acceptor on the other; transfer appears only when they are bound. Fusing donor and acceptor fluorescent proteins to two candidate partners extends this to living cells ([[Fluorescence Microscopy]]).

## Advanced (L3)

**The orientation factor.** $\kappa^2$ ranges from 0 (perpendicular dipoles) to 4 (collinear); 2/3 assumes fast isotropic averaging during the donor lifetime.[^lak] The sixth root softens the error: the full range 2/3 → 4 changes $R_0$ by a factor $6^{1/6} = 1.35$, and a realistic error (true $\kappa^2 = 1$) by 7 %. Anisotropy measurements of the two dyes ([[Polarization]]) test whether the free-rotation assumption holds.

**Distance distributions.** Dyes sit on flexible linkers and biopolymers fluctuate, so an ensemble measures an average $\langle E \rangle$ over a distribution of $r$, and time-resolved donor decays can recover that distribution.[^lak] Because $E(r)$ is nonlinear, $\langle E \rangle \neq E(\langle r \rangle)$: inverting an average efficiency gives a biased "apparent distance" (Exercise 6). Converting $E$ into a single distance is a model choice, and the rigid-rod picture of the original ruler is itself an approximation (see the caveats of [[Stryer 1967 - Energy Transfer - A Spectroscopic Ruler]]).

**Single-molecule FRET.** Measuring $E$ one molecule at a time turns an average into a histogram: subpopulations (folded and unfolded, open and closed) appear as separate peaks, and time traces of one molecule show transitions between them.[^lak] The data analysis is a mixture-model and hidden-state inference problem, the same mathematics as in sequence analysis ([[Mixture Model]], [[Hidden Markov Model]]).

**Corrections in practice.** Measured channel intensities include acceptor emission excited directly by the donor laser and donor emission leaking into the acceptor channel; detection efficiencies and quantum yields differ between the two dyes. Each correction is a linear operation on the channel intensities, calibrated with donor-only and acceptor-only samples; neglecting them biases $E$ systematically, which more photons cannot fix.

## Mathematical representation

| Quantity | Formula |
|---|---|
| Transfer rate | $k_T = \tau_D^{-1}(R_0/r)^6$ |
| Efficiency | $E = 1/(1 + (r/R_0)^6)$ |
| Inverse | $r = R_0\,(1/E - 1)^{1/6}$ |
| Sensitivity | $dE/dr = -\dfrac{6}{R_0}\,\dfrac{(r/R_0)^5}{(1 + (r/R_0)^6)^2}$, equal to $-1.5/R_0$ at $r = R_0$ |
| Overlap integral | $J = \int F_D(\lambda)\,\varepsilon_A(\lambda)\,\lambda^4\,d\lambda$, $\int F_D\,d\lambda = 1$ |
| Förster distance | $R_0^6 = \dfrac{9000\ln 10\;\kappa^2\,\Phi_D\,J}{128\,\pi^5\,N_A\,n^4}$ |
| Measured $E$ | $1 - F_{DA}/F_D = 1 - \tau_{DA}/\tau_D$ |

Symbols as in the Core section; $N_A$ is the Avogadro constant (exact).[^nist] Near $R_0 = 5$ nm the slope is 0.3 per nm: an error of 0.02 in $E$ is only 0.07 nm in distance, but near $E = 0$ or 1 the same error spans more than a nanometer.

## Computational representation

```python
import math

N_A = 6.02214076e23   # mol^-1, exact


def efficiency(r: float, R0: float) -> float:
    """FRET efficiency at donor-acceptor distance r (same unit as R0)."""
    return 1 / (1 + (r / R0) ** 6)


def distance(E: float, R0: float) -> float:
    """Distance from a measured efficiency, inverting the Foerster law."""
    return R0 * (1 / E - 1) ** (1 / 6)


R0 = 5.0  # nm
for r in (2.5, 4.0, 5.0, 6.0, 7.5, 10.0):
    print(f"r = {r:4.1f} nm  E = {efficiency(r, R0):.3f}")
for E in (0.98, 0.50, 0.02):
    print(f"E = {E:.2f} +/- 0.01 -> r = {distance(E, R0):.2f} nm "
          f"(range {distance(E + 0.01, R0):.2f} to {distance(E - 0.01, R0):.2f})")
# prefactor of R0 = c (kappa^2 n^-4 Phi_D J)^(1/6), J in M^-1 cm^-1 nm^4, R0 in nm
c = 1e7 * (9000 * math.log(10) / (128 * math.pi ** 5 * N_A) * 1e-28) ** (1 / 6)
print(f"prefactor c = {c:.4f} nm")
```

```text
r =  2.5 nm  E = 0.985
r =  4.0 nm  E = 0.792
r =  5.0 nm  E = 0.500
r =  6.0 nm  E = 0.251
r =  7.5 nm  E = 0.081
r = 10.0 nm  E = 0.015
E = 0.98 +/- 0.01 -> r = 2.61 nm (range 2.32 to 2.80)
E = 0.50 +/- 0.01 -> r = 5.00 nm (range 4.97 to 5.03)
E = 0.02 +/- 0.01 -> r = 9.56 nm (range 8.92 to 10.75)
prefactor c = 0.0211 nm
```

The same error of ±0.01 in $E$ gives ±0.03 nm at $R_0$ but a 1.8 nm window at $E = 0.02$: choose a dye pair whose $R_0$ is close to the expected distance. In the prefactor, $10^{-28}$ converts nm⁴ to cm⁴ and $10^7$ converts cm to nm.

## Worked example

> [!example] Does a hinge close on ligand binding?
> A protein is labeled at two sites with a pair of $R_0 = 5.0$ nm. Donor intensity (invented data): 1000 without acceptor, 800 with acceptor and no ligand, 300 with acceptor and ligand.
> 1. Efficiencies: $E_{apo} = 1 - 800/1000 = 0.20$, $E_{ligand} = 1 - 300/1000 = 0.70$.
> 2. Distances: $r_{apo} = 5.0 \times (1/0.20 - 1)^{1/6} = 5.0 \times 4^{1/6} = 6.30$ nm; $r_{ligand} = 5.0 \times (0.4286)^{1/6} = 4.34$ nm.
> 3. Conclusion: the labeled sites approach by about 2 nm on binding, a hinge closure.
> 4. Robustness: if $\kappa^2$ were 1 rather than 2/3, $R_0$ and both distances would be 7 % larger (6.74 and 4.64 nm), but the **change** remains about 2 nm and its direction is certain. FRET is most reliable for relative changes measured with the same dye pair.

## Common misconceptions

> [!warning] "The donor emits a photon that the acceptor absorbs"
> FRET is nonradiative: the energy passes through near-field dipole coupling, and its rate goes as the square of the dipole-dipole interaction energy, which falls as $r^{-3}$: hence $r^{-6}$. Trivial reabsorption exists but is a different, concentration-dependent artifact.[^lak]

> [!warning] "FRET measures distance directly and absolutely"
> It measures an efficiency; turning it into a distance assumes $R_0$, hence $\kappa^2$, $n$ and $\Phi_D$, and a single distance rather than a distribution. Absolute distances carry errors of several percent at best; changes are more robust (Worked example).

> [!warning] "No FRET means no interaction"
> Two bound partners can hold their labels farther apart than $1.5R_0$, or in an unfavorable orientation. A negative FRET result excludes proximity of the labels, not binding of the proteins.

> [!warning] "FRET works at any distance if the signal is strong enough"
> Beyond about $2R_0$ the efficiency is a few percent at most and indistinguishable from spillover and noise; below $0.5R_0$ it saturates near 1. The useful window is fixed by $R_0$, not by detector sensitivity.

## Exercises

> [!question] Exercise 1 (L2)
> With $R_0 = 5$ nm, compute $E$ at 3, 5 and 7.5 nm. By what factor does $E/(1 - E)$ change when the distance doubles?

> [!success]- Solution
> $E(3) = 1/(1 + 0.6^6) = 1/1.0467 = 0.955$; $E(5) = 0.500$; $E(7.5) = 1/(1 + 1.5^6) = 1/12.39 = 0.081$. Since $E/(1 - E) = (R_0/r)^6$, doubling $r$ divides it by $2^6 = 64$.

> [!question] Exercise 2 (L2)
> A donor's lifetime is 3.0 ns alone and 1.2 ns in the labeled complex. With $R_0 = 5.5$ nm, compute $E$ and $r$. Why are lifetimes often preferred to intensities?

> [!success]- Solution
> $E = 1 - 1.2/3.0 = 0.60$; $r = 5.5 \times (1/0.6 - 1)^{1/6} = 5.5 \times 0.667^{1/6} = 5.5 \times 0.935 = 5.14$ nm. A lifetime does not depend on how many molecules are in the beam, so it needs no matched donor-only sample at the same concentration.

> [!question] Exercise 3 (L2)
> Two proteins tagged with different colors appear in the same pixel of a confocal image. Why does that not show that they bind, and what would FRET add?

> [!success]- Solution
> A light microscope cannot separate objects closer than about half a wavelength,[^nobel] so colocalized labels can be hundreds of nanometers apart. FRET requires the labels to be within about $1.5R_0$, a few nanometers, comparable to the size of the proteins: a positive FRET signal implies proximity at the scale of a complex.

> [!question] Exercise 4 (L3)
> An analysis assumed $\kappa^2 = 2/3$. What relative error in distance results if the true value is 1? If it is 4? If it is 0.2?

> [!success]- Solution
> $R_0 \propto (\kappa^2)^{1/6}$ and $r \propto R_0$ at fixed $E$: factors $(1.5)^{1/6} = 1.07$, $6^{1/6} = 1.35$ and $(0.3)^{1/6} = 0.82$. Errors of +7 %, +35 % and −18 %: tolerable for typical cases, serious for rigidly held dyes, which is why anisotropy controls matter.

> [!question] Exercise 5 (L3, Python)
> Compute the overlap integral and $R_0$ for invented Gaussian spectra: donor emission centered at 520 nm (σ = 15 nm), acceptor absorption at 550 nm (σ = 20 nm, peak 80 000 M⁻¹ cm⁻¹), with $\kappa^2 = 2/3$, $n = 1.4$, $\Phi_D = 0.6$. Repeat with the donor emitting at 470 nm.

> [!success]- Solution
> ```python
> import numpy as np
>
> lam = np.arange(400.0, 700.0, 0.5)                          # nm
>
> # Invented spectra: donor emission and acceptor absorption as Gaussian bands
> donor = np.exp(-0.5 * ((lam - 520) / 15) ** 2)
> donor /= np.trapezoid(donor, lam)                           # normalized: area 1 per nm
> eps_acc = 80_000 * np.exp(-0.5 * ((lam - 550) / 20) ** 2)    # M^-1 cm^-1
>
> J = np.trapezoid(donor * eps_acc * lam ** 4, lam)           # M^-1 cm^-1 nm^4
> kappa2, n, phi_D = 2 / 3, 1.4, 0.6
> R0 = 0.02108 * (kappa2 * n ** -4 * phi_D * J) ** (1 / 6)    # nm
> print(f"J = {J:.3g} M^-1 cm^-1 nm^4, R0 = {R0:.2f} nm")
> shifted = np.exp(-0.5 * ((lam - 470) / 15) ** 2)
> shifted /= np.trapezoid(shifted, lam)
> J2 = np.trapezoid(shifted * eps_acc * lam ** 4, lam)
> print(f"donor emitting at 470 nm: J = {J2:.3g}, R0 = {0.02108 * (kappa2 * n ** -4 * phi_D * J2) ** (1 / 6):.2f} nm")
> ```
> Output: `J = 2.48e+15 M^-1 cm^-1 nm^4, R0 = 5.32 nm`, then `donor emitting at 470 nm: J = 2.38e+13, R0 = 2.45 nm`. Moving the donor 50 nm away cuts the overlap a hundredfold but $R_0$ only by half, through the sixth root. Real spectra are tabulated, for example in [[FPbase]] for fluorescent proteins; the integration is the same.

> [!question] Exercise 6 (L3, Python)
> Suppose the dye-to-dye distance fluctuates as a normal distribution with mean 6.5 nm and standard deviation 1.5 nm ($R_0 = 5$ nm, toy values). Compare $E(\langle r \rangle)$, $\langle E \rangle$ and the apparent distance obtained by inverting $\langle E \rangle$.

> [!success]- Solution
> ```python
> import numpy as np
>
> rng = np.random.default_rng(0)
> R0 = 5.0
> r = rng.normal(6.5, 1.5, 200_000)                           # nm, flexible linkers (toy)
> r = r[r > 0]
> E_mean = np.mean(1 / (1 + (r / R0) ** 6))
> r_apparent = R0 * (1 / E_mean - 1) ** (1 / 6)
> print(f"mean r = {r.mean():.2f} nm, E(mean r) = {1 / (1 + (r.mean() / R0) ** 6):.3f}, "
>       f"mean E = {E_mean:.3f}, apparent r = {r_apparent:.2f} nm")
> ```
> Output: `mean r = 6.50 nm, E(mean r) = 0.172, mean E = 0.257, apparent r = 5.97 nm`. The close-approach tail transfers very efficiently and dominates the average, so the apparent distance is 0.5 nm shorter than the mean. Reporting "the distance" from an ensemble efficiency hides this bias; single-molecule histograms or lifetime analyses expose it.

## Mastery checklist

- [ ] 1 Recognized: I can define FRET, $R_0$ and the efficiency law, and say why it is called a molecular ruler.
- [ ] 2 Understood: I can derive $E$ from competing rates, list what sets $R_0$, and explain the useful window of 0.5 to 1.5 $R_0$.
- [ ] 3 Practiced: I can convert intensities or lifetimes into efficiencies and distances, and compute $J$ and $R_0$ from spectra in Python.
- [ ] 4 Applied: I analyzed real FRET data (ensemble, imaging or single-molecule) and reported distances with their uncertainty.
- [ ] 5 Explained: I can teach the $\kappa^2$ problem, the bias from distance distributions, and why FRET demonstrates proximity where colocalization cannot.

## References

[^lak]: [[Principles of Fluorescence Spectroscopy (Lakowicz)]], 3rd ed. (2006), treatment of energy transfer (nonradiative dipole-dipole transfer; rate and efficiency laws; the Förster distance from the overlap integral, orientation factor, refractive index and donor quantum yield, with the 0.211 Å prefactor for $J$ in M⁻¹ cm⁻¹ nm⁴; typical Förster distances of 20 to 90 Å; $\kappa^2$ from 0 to 4 and 2/3 for dynamic averaging; efficiency from donor intensities and lifetimes; distance distributions from time-resolved transfer), of fluorescent DNA hybridization probes with quenchers, and of single-molecule detection.
[^forster]: [[Förster 1948 - Intermolecular Energy Migration and Fluorescence]], *Annalen der Physik* 437:55-75 (quantum-mechanical theory of intermolecular energy transfer; critical distances of about 50 Å for fluorescein and 80 Å for chlorophyll a).
[^stryer]: [[Stryer 1967 - Energy Transfer - A Spectroscopic Ruler]], *PNAS* 58:719-726 (naphthyl donor and dansyl acceptor separated by polyproline oligomers; efficiency proportional to the inverse sixth power of distance; the spectroscopic ruler).
[^nobel]: [[NobelPrize.org]], Nobel Prize in Chemistry 2014, press release (optical microscopy limited to about half the wavelength of light).
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA: Avogadro constant $N_A = 6.022\,140\,76 \times 10^{23}$ mol⁻¹, exact since the 2019 SI.
