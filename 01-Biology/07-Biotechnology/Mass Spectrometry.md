---
aliases:
  - MS
  - Mass Spec
  - LC-MS
  - Spectrométrie de masse
tags:
  - type/technique
  - domain/biology
  - domain/chemistry
  - domain/physics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Lorentz Force]]"
  - "[[Electric Potential]]"
  - "[[Kinetic Energy]]"
  - "[[Isotope]]"
  - "[[Amino Acid]]"
  - "[[Peptide Bond]]"
  - "[[Protein]]"
related:
  - "[[Tandem Mass Spectrometry]]"
  - "[[Mass Spectrum]]"
  - "[[Monoisotopic Mass]]"
  - "[[Bottom-Up Proteomics]]"
  - "[[Peptide Mass Fingerprinting]]"
  - "[[Peptide-Spectrum Match]]"
  - "[[Target-Decoy Approach]]"
  - "[[Proteomics]]"
  - "[[Metabolomics]]"
  - "[[Spectroscopy]]"
  - "[[Post-Translational Modification]]"
projects: []
sources:
  - "[[Aebersold 2003 - Mass Spectrometry-Based Proteomics]]"
  - "[[Steen 2004 - The ABC's and XYZ's of Peptide Sequencing]]"
  - "[[Hu 2005 - The Orbitrap - A New Mass Spectrometer]]"
  - "[[NobelPrize.org]]"
  - "[[NIST Atomic Weights and Isotopic Compositions]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
  - "[[Biochemistry (Berg)]]"
---

# Mass Spectrometry

> [!abstract]
> Mass spectrometry weighs molecules by turning them into gas-phase ions, sorting the ions by their mass-to-charge ratio $m/z$ with electric and magnetic fields, and counting them; breaking a selected ion and weighing its fragments (tandem MS) reads enough of a peptide's sequence to identify it.

## Purpose

It answers "which molecules are in this sample, and how much of each?" by measuring masses with high accuracy. Mass spectrometry has become the method of choice for analysing complex protein samples:[^aebersold] proteins are digested into peptides, the peptides are weighed and fragmented, and the spectra are matched to sequences ([[Proteomics]], [[Bottom-Up Proteomics]]).[^steen] The same instruments measure small molecules ([[Metabolomics]]).

## Why it matters

- **Proteomics data are spectra.** Identification compares measured masses and fragment masses with those predicted from protein sequence databases, which come from genomes ([[Peptide-Spectrum Match]], [[UniProt]]).[^aebersold]
- **Modifications are mass shifts.** A phosphorylation adds a phosphoryl group, HPO₃,[^berg] whose mass from atomic masses is $1.00783 + 30.97376 + 3 \times 15.99491 = 79.966$ Da;[^nist-aw] a modified peptide is found by looking for that shift ([[Post-Translational Modification]], [[Modification Site Localization]]).
- **Each step is a computational problem:** finding peaks and charge states in a [[Mass Spectrum]], computing [[Monoisotopic Mass|monoisotopic masses]], scoring matches and controlling false identifications ([[Target-Decoy Approach]]).

## Principle

A mass spectrometer has three parts: an **ion source**, a **mass analyser** that measures the mass-to-charge ratio of the ions, and a **detector** that counts them at each $m/z$.[^aebersold]

1. **Ionization.** Molecules must be charged and in the gas phase. Electrospray ionization (ESI) sprays a solution into charged droplets that shrink as the solvent evaporates, leaving free protein or peptide ions; soft laser desorption lifts molecules out of a solid with a laser pulse. These "soft" methods, which keep large biomolecules intact, earned Fenn (ESI, published 1988) and Tanaka the 2002 Nobel Prize in Chemistry.[^nobel] ESI works from solution and is coupled on line to liquid chromatography; MALDI (matrix-assisted laser desorption/ionization) works from a dry crystalline matrix and suits simpler mixtures.[^aebersold] Peptides are ionized by gaining protons, often more than one in ESI: the ion $[M + zH]^{z+}$ has mass $M + z\,m_p$ and charge $z$.[^steen]
2. **Separation by $m/z$.** Electric and magnetic forces act on an ion through its charge, and its inertia is its mass, so trajectories depend on $m/q$ only ([[Lorentz Force]]). A 1000 Da peptide with two charges behaves like a 500 Da one with one charge: the analyser measures $m/z$, and the charge has to be worked out from the spectrum.
3. **Tandem MS.** A first analyser selects ions of one $m/z$ (the **precursor**), they are fragmented, usually by collisions with gas, and a second analysis measures the fragments. Peptides break mainly along the backbone, so fragment masses differ by residue masses and spell part of the sequence ([[Tandem Mass Spectrometry]]).[^steen][^aebersold]

## Protocol overview

```mermaid
flowchart LR
    A["Proteins"] --> B["Trypsin digestion<br/>into peptides"]
    B --> C["Liquid chromatography<br/>(peptides elute over time)"]
    C --> D["ESI: peptide ions<br/>[M + zH]z+"]
    D --> E["MS1 survey scan:<br/>m/z of all ions"]
    E --> F["Select a precursor,<br/>fragment it"]
    F --> G["MS2 scan:<br/>fragment m/z"]
    G --> E
    G --> H["Database search:<br/>peptides, proteins"]
```

## Core (L2)

### From $m/z$ to mass: charge states and isotope peaks

A peptide appears as a cluster of peaks, not one: molecules containing one, two, ... atoms of ¹³C instead of ¹²C are heavier by multiples of $m(^{13}\text{C}) - m(^{12}\text{C}) = 1.003355$ Da, ¹³C making 1.07 % of natural carbon.[^nist-aw] The lightest peak, with only the most abundant isotopes, gives the **monoisotopic mass** ([[Monoisotopic Mass]], [[Isotope]]). On the $m/z$ axis, neighbouring peaks of an ion of charge $z$ are $1.003355/z$ apart, so the spacing reveals the charge, and then

$$M = z\left(\frac{m}{z} - m_p\right),$$

with $m_p = 1.007276$ Da the proton mass.[^nist]

> [!tip] In plain words
> The instrument shows mass divided by charge, and each charge comes from one added proton. Remove the proton's mass, then multiply by the number of charges. A peak at 501 with charge 2 means a molecule of about 1,000 Da.

![[mass-spectrum-isotope-spacing-charge.svg]]

The figure shows one toy peptide at three charge states. Its peak heights also show that for a peptide of about 100 carbons the second peak is taller than the monoisotopic one, a trap for peak-picking (Common misconceptions).

### Separating by $m/z$: time of flight

In a time-of-flight (TOF) analyser, ions accelerated through a potential difference $V$ all receive the same energy per charge, $zeV = \frac12 mv^2$ ([[Kinetic Energy]], [[Electric Potential]]), then drift over a length $L$:

$$t = \frac{L}{v} = L\sqrt{\frac{m}{2zeV}} \;\propto\; \sqrt{m/z}.$$

> [!tip] In plain words
> Ions of the same charge all receive the same energy, so heavier ones fly more slowly and arrive later. The time grows with the square root of $m/z$: an ion 4 times heavier takes twice as long.

Light ions arrive first. Over 1 m after 20 kV, an ion of $m/z$ 1000 takes about 16 µs (Computational representation): a full spectrum every few tens of microseconds. Other analysers separate by other physics (Advanced).

### Identifying a peptide with tandem MS

In a liquid chromatography run, thousands of peptides enter the instrument over time.[^steen] For each survey (MS1) spectrum, the instrument ranks the peptide ions it sees and fragments them one after the other, recording an MS2 spectrum for each: **data-dependent acquisition**.[^aebersold] Each MS2 spectrum is then compared with the fragment masses predicted for candidate peptides of the right precursor mass from a sequence database ([[Theoretical Spectrum]], [[Peptide-Spectrum Match]]).[^aebersold] Two fragments of the same series that differ by 71.037 Da differ by one alanine residue (Exercise 5): fragment ladders encode sequence.[^steen]

## Advanced (L3)

**Mass analysers.** All measure $m/z$, from different physics:[^aebersold][^hu]

| Analyser | What is measured | Dependence on $m/z$ | Physics note |
|---|---|---|---|
| Time of flight (TOF) | arrival time after acceleration | $t \propto \sqrt{m/z}$ | [[Kinetic Energy]] |
| Quadrupole | transmission through oscillating electric fields: a tunable $m/z$ filter | selected window | [[Electric Field]] |
| Ion trap | ions stored, then ejected in order of $m/z$ | scan | [[Electric Field]] |
| FT-ICR | cyclotron frequency in a magnetic field | $f \propto (m/z)^{-1}$ | [[Lorentz Force]] |
| Orbitrap | axial oscillation frequency around a central electrode | $\omega = \sqrt{k/(m/z)}$ | [[Fast Fourier Transform]] |

Hybrid instruments chain them: a quadrupole selects the precursor, a collision cell fragments it and a TOF or Orbitrap measures the fragments.[^aebersold][^hu] Fourier-transform analysers (FT-ICR, Orbitrap) turn a recorded oscillation into frequencies: the longer the record, the finer the frequency, and so $m/z$, resolution (Exercise 3, [[Lorentz Force]]).

**Accuracy in ppm.** Masses are compared in parts per million, $\delta = 10^6 (m_\text{obs} - m_\text{theo})/m_\text{theo}$. A 10 ppm window on a 2250 Da peptide is ±0.0225 Da: tight enough to exclude most candidates, too loose to separate all of them, and blind to a wrongly picked isotope peak, which is off by 446 ppm (Exercise 4).

**Isotope envelopes grow with size.** With $n$ carbons the number of ¹³C atoms is binomial, so the envelope shifts to heavier peaks as $n$ grows: M+1 overtakes M near 100 carbons, M+2 near 200 (Computational representation). Picking the tallest peak as monoisotopic then gives a mass 1 or 2 Da too high.

**Intensity is not abundance across peptides.** Peptides differ in how efficiently they ionize and are detected, so a mass spectrometer is not inherently quantitative; abundances are compared for the same peptide across samples, with or without isotopic labels ([[Label-Free Quantification]], [[Label-Based Quantification]]).[^aebersold] Selecting precursors by intensity also means that low-abundance peptides are fragmented less often, the motivation for [[Data-Independent Acquisition]].

## Data produced

- **Spectra:** each scan is a list of $(m/z, \text{intensity})$ pairs ([[Mass Spectrum]]), with its retention time; an MS2 scan also records its precursor $m/z$ and charge.
- **Scale:** an LC-MS/MS run feeds thousands of peptides into the instrument[^steen] and yields thousands of MS2 spectra, plus the MS1 scans between them.
- **Error profile:** mass error (ppm), noise peaks, unassigned or wrong charge states, isotope-peak mis-assignment, co-isolated precursors giving mixed MS2 spectra, peptides never selected for fragmentation.

## Analysis

Peak detection and charge and monoisotopic assignment, then a database search scoring each MS2 spectrum against candidate peptides ([[Peptide-Spectrum Match]]), false discovery rate control with decoys ([[Target-Decoy Approach]]), assembly of peptides into proteins ([[Protein Inference]]) and quantification. Without a database, spectra can be read directly ([[De Novo Peptide Sequencing]]). A single spectrum's mass list alone can already identify a purified protein ([[Peptide Mass Fingerprinting]]).

## Mathematical representation

- **Protonated ion.** $m/z = (M + z\,m_p)/z$ and $M = z(m/z - m_p)$, with $M$ the neutral monoisotopic mass (Da), $z$ the number of protons, $m_p = 1.007276$ Da.[^nist]
- **Isotope spacing.** $\Delta = 1.003355/z$, so $z = \operatorname{round}(1.003355/\Delta)$.[^nist-aw]
- **Isotope envelope (carbon only).** With $n$ carbons and ¹³C abundance $p = 0.0107$,[^nist-aw] $P(\text{M}+k) = \binom{n}{k} p^k (1-p)^{n-k}$.
- **Time of flight.** $t = L\sqrt{m/(2zeV)}$, with $L$ the drift length (m), $V$ the accelerating voltage (V), $e$ the elementary charge and $m$ in kg ($m = M \times 1.66054 \times 10^{-27}$ kg/Da).[^nist]
- **Frequency analysers.** FT-ICR: $f = zeB/(2\pi m)$ in a field $B$ ([[Lorentz Force]]); Orbitrap: $\omega = \sqrt{k/(m/z)}$, $k$ a constant of the electrostatic field.[^hu]
- **Fragment ladder.** In one fragment series, consecutive ions differ by one residue: $m_{i+1} - m_i = \mathrm{mass}(a_{i+1})$, the residue mass of amino acid $a_{i+1}$ ([[Theoretical Spectrum]]).

## Computational representation

```python
import math

PROTON = 1.007276            # Da, proton mass (CODATA, rounded)
C13_SHIFT = 1.003355         # Da, mass of 13C minus 12C (NIST)
E, M_U = 1.602176634e-19, 1.66053906892e-27   # C; kg per Da


def mz(neutral_mass, z):
    """m/z of the protonated ion [M + zH]z+."""
    return (neutral_mass + z * PROTON) / z


def neutral_mass(mz_value, z):
    return z * (mz_value - PROTON)


def charge_from_spacing(spacing):
    """Isotope peaks of an ion with charge z are 1.003355 / z apart on the m/z axis."""
    return round(C13_SHIFT / spacing)


def flight_time(mz_value, length_m, volts):
    """Time of flight (s) after acceleration through `volts`: t = L * sqrt(m / (2 q V))."""
    return length_m * math.sqrt(mz_value * M_U / E / (2 * volts))


M = 2250.0                                         # toy neutral monoisotopic mass (Da)
for z in (1, 2, 3):
    print(f"z = {z}: m/z {mz(M, z):.4f}, isotope spacing {C13_SHIFT / z:.4f}")
peaks = [round(mz(M, 3) + k * C13_SHIFT / 3, 4) for k in range(3)]
z = charge_from_spacing(peaks[1] - peaks[0])
print(peaks, "-> z =", z, "M =", round(neutral_mass(peaks[0], z), 4))
for value in (500, 1000, 2000):
    print(f"m/z {value}: {flight_time(value, 1.0, 20_000) * 1e6:.2f} us")
```

```text
z = 1: m/z 2251.0073, isotope spacing 1.0034
z = 2: m/z 1126.0073, isotope spacing 0.5017
z = 3: m/z 751.0073, isotope spacing 0.3345
[751.0073, 751.3417, 751.6762] -> z = 3 M = 2250.0001
m/z 500: 11.38 us
m/z 1000: 16.10 us
m/z 2000: 22.76 us
```

Rounding the peaks to four decimals costs 0.0001 Da on $M$ after multiplying by $z$: errors in $m/z$ grow with the charge. The envelope shape, counting ¹³C only:

```python
from math import comb


def carbon_envelope(n_carbon, p13=0.0107, peaks=5):
    """Relative heights of M, M+1, ... when only 13C (abundance 1.07 %) is counted."""
    probs = [comb(n_carbon, k) * p13 ** k * (1 - p13) ** (n_carbon - k) for k in range(peaks)]
    top = max(probs)
    return [round(p / top, 2) for p in probs]


for n in (25, 50, 100, 200):
    print(n, carbon_envelope(n))
```

```text
25 [1.0, 0.27, 0.04, 0.0, 0.0]
50 [1.0, 0.54, 0.14, 0.02, 0.0]
100 [0.92, 1.0, 0.54, 0.19, 0.05]
200 [0.43, 0.93, 1.0, 0.71, 0.38]
```

## Worked example

> [!example] Reading an isotope cluster
> A survey scan shows three peaks at $m/z$ 751.0073, 751.3417 and 751.6762 (the toy peptide of the figure).
> 1. **Spacing:** $751.3417 - 751.0073 = 0.3344$; $1.003355/0.3344 = 3.00$, so $z = 3$.
> 2. **Monoisotopic peak:** the first peak of the cluster, 751.0073, provided the spectrum shows no peak at $751.0073 - 0.3345$ (otherwise it could be the M+1 of the same envelope).
> 3. **Neutral mass:** $M = 3 \times (751.0073 - 1.007276) = 2250.0001$ Da.
> 4. **Same molecule, other charges:** $[M + 2H]^{2+}$ at $(2250.0001 + 2.014552)/2 = 1126.0073$; look for it in the same scan to confirm.
> 5. **Candidate check:** a database peptide of 2249.9893 Da is $10^6 \times (2250.0001 - 2249.9893)/2249.9893 = +4.8$ ppm away, inside a 10 ppm window: a candidate, to be confirmed by its MS2 spectrum.

## Limitations and biases

> [!warning] What a mass spectrometer does not tell you directly
> - **Isomers have the same mass.** Leucine and isoleucine are isomers,[^berg] so their residues weigh the same (113.084 Da) and mass alone cannot tell them apart (Exercise 5).
> - **Quantification is relative:** ionization efficiency varies between peptides, so intensities compare the same peptide across samples, not different peptides.[^aebersold]
> - **Undersampling:** data-dependent acquisition fragments the ions it ranks first,[^aebersold] so low-abundance peptides can be missed, differently from run to run.
> - **Database dependence:** a search identifies only sequences present in the database, with the modifications that were searched for.

## Common misconceptions

> [!warning] "A mass spectrometer measures mass"
> It measures $m/z$ ([[Lorentz Force]]). An ion at $m/z$ 751.007 is a 750 Da molecule with one charge or a 2250 Da molecule with three: the isotope spacing decides.

> [!warning] "The tallest peak of a cluster is the monoisotopic mass"
> Only for small molecules. With about 100 carbons M+1 is already taller, with 200 M+2 is (Computational representation); assigning the wrong peak shifts the mass by about 1 Da.

> [!warning] "A bigger peak means more of that peptide"
> Not across different peptides, which ionize with different efficiencies.[^aebersold] Compare a peptide with itself across samples.

## History and variants

- **Soft ionization (late 1980s).** Electrospray (Fenn, published 1988) and soft laser desorption (Tanaka) made intact proteins and peptides measurable; Nobel Prize in Chemistry 2002, shared with Wüthrich for NMR.[^nobel]
- **Proteomics (2000s).** LC-ESI-MS/MS of digested proteins with database search became the standard way to identify proteins in complex mixtures.[^aebersold][^steen]
- **Orbitrap.** An electrostatic trap with Fourier-transform detection joined FT-ICR as a high-resolution analyser.[^hu]

## Exercises

> [!question] Exercise 1 (L2)
> A peptide has neutral monoisotopic mass 1800.000 Da (toy value). Give the $m/z$ of $[M + zH]^{z+}$ for $z = 1$ to 4. Which ions fall in a survey window of $m/z$ 400 to 1600?

> [!success]- Solution
> $(1800 + 1.007276\,z)/z$: 1801.0073, 901.0073, 601.0073, 451.0073. The 2+, 3+ and 4+ ions are inside the window; the 1+ ion is not. Multiple charging brings large molecules into the range of the analyser.

> [!question] Exercise 2 (L2)
> An isotope cluster has peaks 0.2509 apart and its first peak at $m/z$ 563.2601. Find $z$ and the neutral monoisotopic mass.

> [!success]- Solution
> $1.003355/0.2509 = 3.999$, so $z = 4$. $M = 4 \times (563.2601 - 1.007276) = 2249.0113$ Da.

> [!question] Exercise 3 (L3)
> An $m/z$ changes by 1 ppm. By how many ppm does the measured frequency change in an FT-ICR ($f \propto (m/z)^{-1}$) and in an Orbitrap ($\omega \propto (m/z)^{-1/2}$)? What does this imply for the recording time needed?

> [!success]- Solution
> Take logarithms: $\mathrm{d}\ln f = -\mathrm{d}\ln(m/z)$ and $\mathrm{d}\ln\omega = -\frac12\,\mathrm{d}\ln(m/z)$. The FT-ICR frequency changes by 1 ppm, the Orbitrap frequency by 0.5 ppm. Resolving a frequency difference $\Delta f$ needs a record of about $1/\Delta f$ ([[Fast Fourier Transform]]), so at equal base frequency the Orbitrap needs about twice as long a record for the same $m/z$ resolution.

> [!question] Exercise 4 (L3, Python)
> The worked example gives $M = 2250.0001$ Da. Compute its error in ppm against four candidate peptides (invented masses) and keep those within 10 ppm. One candidate is off by about 1.003 Da: what went wrong if it is the true peptide? What does the result say about identification by precursor mass alone?

> [!success]- Solution
> ```python
> CANDIDATES = {"pep1": 2249.9893, "pep2": 2250.0009, "pep3": 2250.0420, "pep4": 2248.9967}  # invented
>
>
> def ppm(observed, theoretical):
>     return (observed - theoretical) / theoretical * 1e6
>
>
> observed = 2250.0001
> for name, mass in CANDIDATES.items():
>     err = ppm(observed, mass)
>     print(name, f"{err:+.1f} ppm", "match" if abs(err) <= 10 else "")
> ```
> Output: `pep1 +4.8 ppm match`, `pep2 -0.4 ppm match`, `pep3 -18.6 ppm`, `pep4 +446.2 ppm`. Two candidates fit the precursor mass, so an MS2 spectrum is needed to decide. `pep4` is lighter by 1.0034 Da: if it is the true peptide, the M+1 peak was taken as monoisotopic (an isotope error); a search can test $M - 1.003$ Da as well to recover it.

> [!question] Exercise 5 (L3, Python)
> Residue formulas (amino acid minus water, [[Peptide Bond]]): Gly C₂H₃NO, Ala C₃H₅NO, Ser C₃H₅NO₂, Leu and Ile C₆H₁₁NO.[^berg] Compute their monoisotopic residue masses from the atomic masses of ¹H, ¹²C, ¹⁴N and ¹⁶O,[^nist-aw] then read the sequence step encoded by the invented fragment series 589.3194, 660.3565, 773.4406, 860.4726.

> [!success]- Solution
> ```python
> MASS = {"C": 12.0, "H": 1.00782503223, "N": 14.00307400443, "O": 15.99491461957}   # NIST
> RESIDUES = {"G": {"C": 2, "H": 3, "N": 1, "O": 1}, "A": {"C": 3, "H": 5, "N": 1, "O": 1},
>             "S": {"C": 3, "H": 5, "N": 1, "O": 2}, "L/I": {"C": 6, "H": 11, "N": 1, "O": 1}}
> residue_mass = {r: sum(MASS[el] * n for el, n in f.items()) for r, f in RESIDUES.items()}
> print({r: round(m, 4) for r, m in residue_mass.items()})
> fragments = [589.3194, 660.3565, 773.4406, 860.4726]           # invented fragment series
> for a, b in zip(fragments, fragments[1:]):
>     d = b - a
>     best = min(residue_mass, key=lambda r: abs(residue_mass[r] - d))
>     print(f"{d:.4f} -> {best}")
> ```
> Output: `{'G': 57.0215, 'A': 71.0371, 'S': 87.032, 'L/I': 113.0841}`, then `71.0371 -> A`, `113.0841 -> L/I`, `87.0320 -> S`. The ladder reads A, then Leu or Ile, then S, in the direction of the series. The middle residue stays ambiguous: Leu and Ile have the same formula, so no mass difference separates them ([[Tandem Mass Spectrometry]] covers which end each series reads from).

## Mastery checklist

- [ ] 1 Recognized: I can name the three parts of a mass spectrometer and say that it measures $m/z$.
- [ ] 2 Understood: I can explain ESI and MALDI, the time-of-flight relation, charge states, isotope spacing and the MS1 to MS2 cycle of tandem MS.
- [ ] 3 Practiced: I can deduce charge and neutral mass from an isotope cluster, compute flight times, ppm errors and residue ladders, by hand and in Python.
- [ ] 4 Applied: I opened a public LC-MS/MS run, found a precursor's charge states and matched one MS2 spectrum to a peptide.
- [ ] 5 Explained: I can explain why intensities are not abundances, what undersampling and isotope errors do, and how analysers trade speed for resolution.

## References

[^aebersold]: [[Aebersold 2003 - Mass Spectrometry-Based Proteomics]], *Nature* 422:198-207 (parts of a mass spectrometer, ESI and MALDI, mass analysers and hybrid instruments, data-dependent MS/MS and database identification, limits of quantification).
[^steen]: [[Steen 2004 - The ABC's and XYZ's of Peptide Sequencing]], *Nature Reviews Molecular Cell Biology* 5:699-711 (digestion and on-line chromatography, peptide ions, fragmentation in tandem MS).
[^hu]: [[Hu 2005 - The Orbitrap - A New Mass Spectrometer]], *Journal of Mass Spectrometry* 40(4):430-443 (principle and frequency relation of the Orbitrap).
[^nobel]: [[NobelPrize.org]], Nobel Prize in Chemistry 2002, press release: Fenn and Tanaka "for their development of soft desorption ionisation methods for mass spectrometric analyses of biological macromolecules" (electrospray, 1988; soft laser desorption); other half to Wüthrich (NMR).
[^nist-aw]: [[NIST Atomic Weights and Isotopic Compositions]]: relative atomic masses of ¹H, ¹²C, ¹³C, ¹⁴N, ¹⁶O and ³¹P; ¹³C abundance 0.0107.
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA: proton mass (1.007 276 u, rounded), atomic mass constant and elementary charge.
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002): amino acid structures (leucine and isoleucine as isomers), protein phosphorylation.
