---
aliases:
  - Fluorescence Spectroscopy
  - Fluorophore
  - Jablonski Diagram
  - Stokes Shift
  - Quantum Yield
  - Fluorescence Quenching
tags:
  - type/concept
  - domain/chemistry
  - domain/physics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Spectroscopy]]"
  - "[[Photon]]"
  - "[[Electromagnetic Spectrum]]"
  - "[[Beer-Lambert Law]]"
  - "[[Rate Law]]"
related:
  - "[[Förster Resonance Energy Transfer]]"
  - "[[Fluorescence Microscopy]]"
  - "[[Polarization]]"
  - "[[Quantitative Polymerase Chain Reaction]]"
  - "[[Next-Generation Sequencing]]"
  - "[[Flow Cytometry]]"
  - "[[Confocal Microscopy]]"
  - "[[Super-Resolution Microscopy]]"
  - "[[Shot Noise]]"
  - "[[Exponential Distribution]]"
  - "[[Diffusion-Limited Reaction]]"
  - "[[Protein Folding]]"
projects: []
sources:
  - "[[Principles of Fluorescence Spectroscopy (Lakowicz)]]"
  - "[[FPbase]]"
  - "[[NobelPrize.org]]"
  - "[[Llopis 1998 - Measurement of Cytosolic, Mitochondrial, and Golgi pH in Single Living Cells with Green Fluorescent Proteins]]"
  - "[[Bentley 2008 - Accurate Whole Human Genome Sequencing Using Reversible Terminator Chemistry]]"
  - "[[Waters 2009 - Accuracy and Precision in Quantitative Fluorescence Microscopy]]"
  - "[[Roederer 2001 - Spectral Compensation for Flow Cytometry - Visualization Artifacts, Limitations, and Caveats]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
---

# Fluorescence

> [!abstract]
> A fluorescent molecule absorbs a photon, loses a little energy as heat within picoseconds, and a few nanoseconds later emits a photon of longer wavelength; that delay, that color shift and the fraction of absorbed photons re-emitted are what every qPCR machine, sequencer and fluorescence microscope measures.

## Definition

**Fluorescence** is the emission of light by a molecule returning from its lowest excited singlet state ($S_1$) to the ground state ($S_0$). Because the transition is spin-allowed it is fast, with typical lifetimes near 10 ns; emission from the triplet state ($T_1$), which is spin-forbidden and lasts milliseconds to seconds, is **phosphorescence**.[^lak] A molecule or chemical group that fluoresces is a **fluorophore**.

## Why it matters

- **qPCR reads fluorescence every cycle.** Its curves are fluorescence intensities that grow with the amount of double-stranded product, reported by DNA-binding dyes or by probes that carry a fluorophore and a quencher ([[Quantitative Polymerase Chain Reaction]]).[^lak]
- **Sequencing by synthesis is four-color imaging.** Each cycle adds fluorescent, reversibly terminated nucleotides to clusters on a flow cell, which are imaged and decoded into bases ([[Next-Generation Sequencing]]).[^bentley] Overlapping dye spectra and photon noise end up in the base qualities of every FASTQ file.
- **Genetically encoded labels.** GFP and its variants make proteins fluorescent in living cells ([[Fluorescence Microscopy]]); their discovery and development earned the 2008 Nobel Prize in Chemistry.[^nobel] Variants that respond to their environment become sensors, for example of pH.[^llopis]
- **Quantitative imaging and cytometry are photon counting.** Intensities are counts with Poisson noise ([[Shot Noise]]),[^waters] and multicolor experiments must correct the spillover of each dye into the other channels ([[Flow Cytometry]]).[^roederer]
- **Structure and binding.** Tryptophan fluorescence reports protein folding; quenching, anisotropy ([[Polarization]]) and energy transfer ([[Förster Resonance Energy Transfer]]) turn fluorescence into measurements of accessibility, binding and distance.

## Core (L2)

### The Jablonski diagram

![[jablonski-diagram-fluorescence.svg]]

Electronic states $S_0, S_1, S_2$ each carry a ladder of vibrational levels ([[Spectroscopy]]). Reading the diagram as a sequence of events:[^lak]

1. **Absorption** (about $10^{-15}$ s) lifts the molecule to a vibrational level of $S_1$ or $S_2$.
2. **Vibrational relaxation and internal conversion** ($10^{-12}$ s or less) drain the excess energy as heat and bring the molecule to the lowest level of $S_1$.
3. From there, three routes compete: **fluorescence** (a photon, on the nanosecond scale), **nonradiative decay** to $S_0$ (heat), and **intersystem crossing** to $T_1$, the start of phosphorescence or of photochemistry.

Because relaxation is so much faster than emission, molecules emit from the lowest level of $S_1$ whatever wavelength excited them (Kasha's rule): the emission spectrum does not depend on the excitation wavelength, and it is often a mirror image of the $S_0 \to S_1$ absorption band.[^lak]

### Stokes shift

Emission lies at longer wavelength than absorption: the **Stokes shift**. Its causes are the vibrational relaxation above, emission into excited vibrational levels of $S_0$, and reorganization of the solvent around the excited molecule.[^lak] EGFP absorbs at 488 nm and emits at 507 nm;[^fpbase] in energy, $E = hcN_A/\lambda$ ([[Photon]]), 245.1 kJ/mol in and 235.9 out, 9.2 kJ/mol lost per mole of photons (Computational representation). The shift is what makes fluorescence detection sensitive: a filter that blocks the excitation wavelength and passes the emission leaves labeled molecules glowing on a dark background ([[Fluorescence Microscopy]]).

### Lifetime and quantum yield

From the lowest level of $S_1$, emission (rate constant $k_r$) and all nonradiative routes (total $k_{nr}$) are first-order processes in parallel ([[Rate Law]]). Hence[^lak]

$$\tau = \frac{1}{k_r + k_{nr}}, \qquad \Phi = \frac{k_r}{k_r + k_{nr}} = k_r\,\tau .$$

> [!tip] In plain words
> An excited molecule has two ways down: emit light ($k_r$) or lose its energy without light ($k_{nr}$). The share that emits is $k_r$ over the sum. With 3 and 1 per nanosecond, 75 % emit, after a mean wait of 1 over 4, or 0.25 nanosecond.

The **lifetime** $\tau$ is the mean time spent in the excited state; the **quantum yield** $\Phi$ is the fraction of excited molecules that emit, the number of photons emitted per photon absorbed. Anything that opens a new nonradiative route shortens $\tau$ and lowers $\Phi$ together.

**Brightness.** What a detector sees per molecule is proportional to how strongly it absorbs times how efficiently it emits: brightness $= \varepsilon \times \Phi$, with $\varepsilon$ the molar absorption coefficient of the [[Beer-Lambert Law]]. For EGFP, $\varepsilon = 55\,900$ M⁻¹ cm⁻¹ and $\Phi = 0.60$, a brightness of 33 540 M⁻¹ cm⁻¹.[^fpbase]

### Quenching

**Quenching** is any process that lowers the fluorescence intensity of a sample.[^lak]

- **Dynamic (collisional) quenching.** A quencher Q (molecular oxygen, iodide, acrylamide) collides with the excited fluorophore and deactivates it. It adds a nonradiative rate $k_q[\mathrm{Q}]$, which gives the **Stern-Volmer equation**:
$$\frac{F_0}{F} = \frac{\tau_0}{\tau} = 1 + k_q\tau_0[\mathrm{Q}] = 1 + K_{SV}[\mathrm{Q}],$$
with $F_0, \tau_0$ the intensity and lifetime without quencher. For a freely accessible fluorophore, diffusion-limited quenching gives $k_q$ near $10^{10}$ M⁻¹ s⁻¹ ([[Diffusion-Limited Reaction]]).[^lak]
  > [!tip] In plain words
  > The quencher opens one more way to lose energy, so brightness and lifetime are divided by the same number. That number starts at 1 and rises in a straight line with the quencher: if $K_{SV}$ is 5 per M, 0.2 M of quencher halves both.
- **Static quenching.** Quencher and fluorophore form a nonfluorescent complex in the ground state. Intensity falls, but the molecules that still emit have the normal lifetime: $\tau_0/\tau = 1$. Lifetimes therefore tell the two mechanisms apart.[^lak]
- **Energy transfer** to a nearby acceptor is a distance-dependent quenching ([[Förster Resonance Energy Transfer]]); **photobleaching** is the irreversible photochemical destruction of the fluorophore under illumination.[^lak]

### Bio: fluorophores at work

- **Intrinsic protein fluorescence.** Tryptophan emission is sensitive to the polarity of its surroundings, so its spectrum shifts when a protein unfolds and exposes buried tryptophans to water: a label-free probe of [[Protein Folding]].[^lak]
- **Fluorescent proteins.** GFP, from the jellyfish *Aequorea victoria*, was first seen glowing under ultraviolet light in 1962;[^nobel] wild-type GFP absorbs at 395 nm, EGFP at 488 nm.[^fpbase] GFP variants whose fluorescence depends on pH, targeted to organelles, measured a mitochondrial matrix pH of 7.98 in HeLa cells.[^llopis]
- **Nucleic acid detection.** DNA dyes whose fluorescence increases on binding, and hybridization probes in which a quencher held near the fluorophore suppresses emission until the probe binds its target, are the two families used in real-time PCR and hybridization assays.[^lak]

## Advanced (L3)

**Lifetime as a measurement.** Intensity depends on concentration, path length and excitation power; the lifetime does not. Measuring the decay after a short pulse (time-domain methods) or the phase shift under modulated light (frequency-domain methods) gives $\tau$, and fluorescence-lifetime imaging (FLIM) maps it pixel by pixel, for example to read out quenching or energy transfer independently of how much probe a cell contains.[^lak]

**Photons are random.** The delay between excitation and emission of a single molecule is exponentially distributed with mean $\tau$ ([[Exponential Distribution]]), and the number of photons collected in a time window is Poisson distributed with a standard deviation equal to the square root of the count.[^waters] Estimating $\tau$ from $N$ photons therefore has a standard error of about $\tau/\sqrt{N}$ (Computational representation), and every intensity carries $\sqrt{N}$ noise: the precision limits of [[Super-Resolution Microscopy]] and of low-expression measurements start here ([[Shot Noise]]).

**Overlapping spectra are a linear inverse problem.** Emission bands are broad, so each detector channel receives light from several dyes. If $M_{ij}$ is the fraction of dye $j$'s signal recorded in channel $i$, the measured signals are $\mathbf{s} = M\mathbf{a}$ for dye amounts $\mathbf{a}$, and the amounts are recovered by solving the linear system. Flow cytometry calls this compensation,[^roederer] microscopy spectral unmixing, and base calling must undo the same mixing ([[Next-Generation Sequencing]]). The more the spectra overlap, the worse conditioned $M$ and the more the noise is amplified (Exercise 5).

**Environment-sensitive probes.** Because $k_{nr}$ and the Stokes shift depend on the surroundings, fluorophores become sensors: of polarity (tryptophan), of pH (GFP variants),[^llopis] of rotation (anisotropy, [[Polarization]]) and of distance (FRET). Designing and calibrating such sensors is fitting a photophysical model to intensity or lifetime data.

## Mathematical representation

| Quantity | Formula | Symbols |
|---|---|---|
| Photon energy | $E = hc/\lambda$, per mole $hcN_A/\lambda$ | $h$ Planck, $c$ speed of light, $N_A$ Avogadro (exact)[^nist] |
| Stokes shift | $\Delta\tilde\nu = 1/\lambda_{ex} - 1/\lambda_{em}$ | in cm⁻¹ with $\lambda$ in cm |
| Lifetime | $\tau = 1/(k_r + k_{nr})$ | $k_r$ radiative, $k_{nr}$ nonradiative rate |
| Quantum yield | $\Phi = k_r/(k_r + k_{nr}) = k_r\tau$ | photons out per photon in |
| Decay | $I(t) = I_0\,e^{-t/\tau}$ | intensity after a pulse |
| Brightness | $\varepsilon\,\Phi$ | $\varepsilon$ molar absorption coefficient |
| Stern-Volmer | $F_0/F = 1 + k_q\tau_0[\mathrm{Q}]$ | dynamic quenching; $\tau_0/\tau$ the same |
| Unmixing | $\mathbf{s} = M\mathbf{a} \Rightarrow \mathbf{a} = M^{-1}\mathbf{s}$ | $M$ crosstalk matrix |

## Computational representation

```python
import math
import random
import statistics

H, C, N_A = 6.62607015e-34, 299792458.0, 6.02214076e23   # exact SI values


def photon_energy_kJ(nm: float) -> float:
    """Energy of one mole of photons of wavelength nm (kJ/mol)."""
    return H * C * N_A / (nm * 1e-9) / 1000


def stokes_shift(ex_nm: float, em_nm: float) -> tuple[float, float]:
    """Stokes shift as a wavenumber (cm^-1) and as an energy (kJ/mol)."""
    return 1e7 / ex_nm - 1e7 / em_nm, photon_energy_kJ(ex_nm) - photon_energy_kJ(em_nm)


def lifetime_and_yield(k_r: float, k_nr: float) -> tuple[float, float]:
    """Excited-state lifetime (s) and quantum yield from radiative and nonradiative rates (s^-1)."""
    tau = 1 / (k_r + k_nr)
    return tau, k_r * tau


for name, ex, em in (("EGFP", 488, 507), ("avGFP", 395, 509)):
    nu, dE = stokes_shift(ex, em)
    print(f"{name}: Stokes shift {nu:.0f} cm^-1 = {dE:.1f} kJ/mol")
print(f"EGFP brightness = {55_900 * 0.60:.0f} M^-1 cm^-1")
tau, phi = lifetime_and_yield(k_r=2.5e8, k_nr=1.5e8)
print(f"tau = {tau * 1e9:.2f} ns, quantum yield = {phi:.3f}")

random.seed(1)
arrivals = [random.expovariate(1 / tau) for _ in range(2000)]   # simulated photon delays
est = statistics.fmean(arrivals)
print(f"lifetime from 2000 photons: {est * 1e9:.2f} ns (standard error ~ {tau / math.sqrt(2000) * 1e9:.2f} ns)")
```

```text
EGFP: Stokes shift 768 cm^-1 = 9.2 kJ/mol
avGFP: Stokes shift 5670 cm^-1 = 67.8 kJ/mol
EGFP brightness = 33540 M^-1 cm^-1
tau = 2.50 ns, quantum yield = 0.625
lifetime from 2000 photons: 2.51 ns (standard error ~ 0.06 ns)
```

The mean of exponential delays is the maximum-likelihood estimate of $\tau$; real instruments add the width of the excitation pulse and detector response, removed by deconvolution. Wavelengths come from FPbase; the rate constants are illustrative.

## Worked example

> [!example] Is a tryptophan exposed? A Stern-Volmer analysis
> Invented data: a protein's tryptophan fluorescence with the collisional quencher acrylamide.
>
> | [Q] (M) | 0 | 0.05 | 0.10 | 0.20 | 0.30 |
> |---|---|---|---|---|---|
> | $F$ (a.u.) | 100 | 77 | 63 | 46 | 36 |
> | $F_0/F$ | 1.00 | 1.30 | 1.59 | 2.17 | 2.78 |
>
> 1. $F_0/F$ rises linearly with [Q]: consistent with a single quenching mechanism.
> 2. Least-squares slope through the origin of $F_0/F - 1$ against [Q]: $K_{SV} = 5.91$ M⁻¹.
> 3. With a measured unquenched lifetime $\tau_0 = 3$ ns (assumed), $k_q = K_{SV}/\tau_0 = 2.0 \times 10^9$ M⁻¹ s⁻¹.
> 4. That is about a fifth of the diffusion-limited value of about $10^{10}$ M⁻¹ s⁻¹ for a fully exposed fluorophore:[^lak] the quencher reaches this tryptophan less often than it would in solution, so it is partly shielded by the protein.
> 5. Confirm the mechanism with lifetimes: if $\tau_0/\tau$ follows the same line, quenching is dynamic; if $\tau$ stays at 3 ns, it is static (Exercise 4).

## Common misconceptions

> [!warning] "Fluorescence is reflected light of another color"
> The emitted photon is a new photon, produced nanoseconds after absorption from a relaxed excited state. Its color does not depend on the excitation wavelength (Kasha's rule), and its polarization and timing carry information about what happened in between.[^lak]

> [!warning] "A higher quantum yield means a brighter label"
> Brightness is $\varepsilon \times \Phi$. A dye with $\Phi = 0.9$ but weak absorption can be dimmer than one with $\Phi = 0.3$ and strong absorption, and in cells maturation, photostability and pH sensitivity matter as well.

> [!warning] "Less fluorescence means less fluorophore"
> Intensity also falls with quenching, photobleaching, environment (pH, polarity) and energy transfer. Comparing intensities between conditions assumes $\Phi$ did not change; lifetimes or ratiometric measurements remove that assumption.

> [!warning] "Every intensity drop with added quencher is collisional"
> Static quenching gives the same intensity plot. Only lifetimes, or the temperature dependence, distinguish them: collisions speed up with temperature, complexes tend to fall apart.[^lak]

## Exercises

> [!question] Exercise 1 (L2)
> Compute the Stokes shift of wild-type GFP (absorbs at 395 nm, emits at 509 nm) in cm⁻¹ and kJ/mol, and compare with EGFP (488/507 nm). Which is easier to separate with filters?

> [!success]- Solution
> avGFP: $10^7/395 - 10^7/509 = 25\,316 - 19\,646 = 5\,670$ cm⁻¹, 67.8 kJ/mol. EGFP: 768 cm⁻¹, 9.2 kJ/mol. The wild type's large shift separates excitation and emission easily; EGFP's 19 nm shift needs steep filters, the price of moving excitation from the violet to the blue.

> [!question] Exercise 2 (L2)
> A fluorophore has $k_r = 2.5 \times 10^8$ s⁻¹ and $k_{nr} = 1.5 \times 10^8$ s⁻¹. Compute $\tau$ and $\Phi$. Adding 50 mM of a quencher shortens $\tau$ to 1.25 ns: what are $k_q$ and the new $\Phi$?

> [!success]- Solution
> $\tau = 1/(4 \times 10^8) = 2.5$ ns, $\Phi = 0.625$. With quencher, $1/\tau = 8 \times 10^8$ s⁻¹, so $k_q[\mathrm{Q}] = 4 \times 10^8$ s⁻¹ and $k_q = 4 \times 10^8/0.05 = 8 \times 10^9$ M⁻¹ s⁻¹, close to the diffusion limit: nearly every encounter quenches. $\Phi = k_r\tau = 2.5 \times 10^8 \times 1.25 \times 10^{-9} = 0.31$, halved like the lifetime.

> [!question] Exercise 3 (L2)
> Dye X has $\varepsilon = 80\,000$ M⁻¹ cm⁻¹ and $\Phi = 0.10$; EGFP has 55 900 M⁻¹ cm⁻¹ and 0.60. Which is brighter, and by how much?

> [!success]- Solution
> X: $8\,000$; EGFP: $33\,540$ M⁻¹ cm⁻¹. EGFP is about 4.2 times brighter despite absorbing less: brightness is the product.

> [!question] Exercise 4 (L3)
> Two quenchers are tested on the same fluorophore ($\tau_0 = 4$ ns). With quencher A at 0.1 M: $F_0/F = 1.8$ and $\tau_0/\tau = 1.8$. With quencher B at 0.1 M: $F_0/F = 1.8$ and $\tau_0/\tau = 1.0$. Identify each mechanism and compute the constant.

> [!success]- Solution
> A: intensity and lifetime fall together, dynamic quenching, $K_{SV} = 0.8/0.1 = 8$ M⁻¹ and $k_q = 8/(4 \times 10^{-9}) = 2 \times 10^9$ M⁻¹ s⁻¹. B: lifetime unchanged, static quenching by a ground-state complex with association constant $K_S = 8$ M⁻¹; a "$k_q$" computed for B would be meaningless.

> [!question] Exercise 5 (L3, Python)
> Two dyes are read in two channels. Channel 1 receives dye A fully and 25 % of dye B; channel 2 receives 10 % of dye A and dye B fully (invented crosstalk). The channels read 520 and 230. Recover the dye amounts, quantify the error of reading each channel as one dye, and compare the condition number with that of a strongly overlapping pair (crosstalk 0.9 and 0.8).

> [!success]- Solution
> ```python
> import numpy as np
>
> # Columns: how much of each dye's emission lands in each detector channel (invented)
> M = np.array([[1.00, 0.25],     # channel 1 sees dye A fully and 25 % of dye B
>               [0.10, 1.00]])    # channel 2 sees 10 % of dye A and dye B fully
> signal = np.array([520.0, 230.0])            # measured channel intensities (a.u.)
> dyes = np.linalg.solve(M, signal)
> print("dye amounts:", dyes.round(1))
> print("naive reading (channel = dye):", signal, " overestimate:", (signal / dyes - 1).round(2))
> print("condition number of M:", round(np.linalg.cond(M), 2))
> M_bad = np.array([[1.0, 0.9], [0.8, 1.0]])
> print("condition number with strong overlap:", round(np.linalg.cond(M_bad), 1))
> ```
> ```text
> dye amounts: [474.4 182.6]
> naive reading (channel = dye): [520. 230.]  overestimate: [0.1  0.26]
> condition number of M: 1.42
> condition number with strong overlap: 12.2
> ```
> Ignoring spillover overestimates A by 10 % and B by 26 %, and makes the two signals look correlated. With strong overlap the condition number grows to 12: relative noise in the channels can be amplified up to twelvefold in the unmixed amounts, which is why dye sets are chosen with well-separated spectra.

## Mastery checklist

- [ ] 1 Recognized: I can draw the Jablonski diagram and define Stokes shift, lifetime, quantum yield and quenching.
- [ ] 2 Understood: I can explain Kasha's rule, why emission is red-shifted, why $\tau$ and $\Phi$ change together, and how static and dynamic quenching differ.
- [ ] 3 Practiced: I can compute shifts, yields, brightness and Stern-Volmer constants, and unmix overlapping channels in Python.
- [ ] 4 Applied: I analyzed real fluorescence data (qPCR curves, imaging intensities, cytometry channels or a quenching titration) with these models.
- [ ] 5 Explained: I can teach the photophysics behind sequencing, qPCR and imaging, including photon noise, spectral crosstalk and the limits of intensity-based quantification.

## References

[^lak]: [[Principles of Fluorescence Spectroscopy (Lakowicz)]], 3rd ed. (2006), treatment of the Jablonski diagram and its timescales, Kasha's rule and the mirror-image rule, Stokes shifts and solvent relaxation, lifetimes and quantum yields, collisional and static quenching (Stern-Volmer equation, diffusion-controlled $k_q$ near $10^{10}$ M⁻¹ s⁻¹, oxygen, iodide and acrylamide as quenchers, temperature dependence), photobleaching, time- and frequency-domain lifetime measurements and FLIM, tryptophan fluorescence of proteins, and fluorescent DNA dyes and hybridization probes.
[^fpbase]: [[FPbase]], avGFP entry (excitation maximum 395 nm, emission maximum 509 nm) and EGFP entry (excitation 488 nm, emission 507 nm, extinction coefficient 55 900 M⁻¹ cm⁻¹, quantum yield 0.60, brightness defined as their product, 33.54 mM⁻¹ cm⁻¹).
[^nobel]: [[NobelPrize.org]], Nobel Prize in Chemistry 2008 (Shimomura, Chalfie and Tsien, "for the discovery and development of the green fluorescent protein, GFP"; Shimomura isolated GFP in 1962 and found that it glowed green under ultraviolet light).
[^llopis]: [[Llopis 1998 - Measurement of Cytosolic, Mitochondrial, and Golgi pH in Single Living Cells with Green Fluorescent Proteins]], *PNAS* 95:6803-6808 (enhanced GFP variants with pH-dependent fluorescence targeted to compartments; resting matrix pH 7.98 in HeLa cells).
[^bentley]: [[Bentley 2008 - Accurate Whole Human Genome Sequencing Using Reversible Terminator Chemistry]], *Nature* 456:53-59 (clonal clusters on a flat surface sequenced by synthesis with fluorescent reversible terminator nucleotides; images analysed into sequence).
[^waters]: [[Waters 2009 - Accuracy and Precision in Quantitative Fluorescence Microscopy]], *Journal of Cell Biology* 185:1135-1148 (Poisson noise of photon counting, with a standard deviation equal to the square root of the number of detected photons).
[^roederer]: [[Roederer 2001 - Spectral Compensation for Flow Cytometry - Visualization Artifacts, Limitations, and Caveats]], *Cytometry* 45:194-205 (correcting the spillover of each dye's emission into other detectors).
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA: $h = 6.626\,070\,15 \times 10^{-34}$ J s, $c = 299\,792\,458$ m s⁻¹ and $N_A = 6.022\,140\,76 \times 10^{23}$ mol⁻¹, exact in the SI.
