---
aliases:
  - Epifluorescence Microscopy
  - Widefield Fluorescence Microscopy
  - Immunofluorescence
  - Fluorescence In Situ Hybridization
  - FISH
  - Microscopie de fluorescence
tags:
  - type/technique
  - domain/physics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Fluorescence]]"
  - "[[Microscopy]]"
  - "[[Diffraction Limit]]"
  - "[[Photon]]"
  - "[[Electromagnetic Spectrum]]"
related:
  - "[[Confocal Microscopy]]"
  - "[[Super-Resolution Microscopy]]"
  - "[[Shot Noise]]"
  - "[[Laser]]"
  - "[[Polarization]]"
  - "[[Förster Resonance Energy Transfer]]"
  - "[[Flow Cytometry]]"
  - "[[Antibody]]"
  - "[[Nucleic Acid Hybridization]]"
  - "[[Spatial Transcriptomics]]"
  - "[[Protein Targeting]]"
projects: []
sources:
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Lichtman 2005 - Fluorescence Microscopy]]"
  - "[[FPbase]]"
  - "[[Chalfie 1994 - Green Fluorescent Protein as a Marker for Gene Expression]]"
  - "[[NobelPrize.org]]"
  - "[[Axelrod 1981 - Cell-Substrate Contacts Illuminated by Total Internal Reflection Fluorescence]]"
  - "[[Waters 2009 - Accuracy and Precision in Quantitative Fluorescence Microscopy]]"
  - "[[Gall 1969 - Formation and Detection of RNA-DNA Hybrid Molecules in Cytological Preparations]]"
  - "[[Principles of Fluorescence Spectroscopy (Lakowicz)]]"
---

# Fluorescence Microscopy

> [!abstract]
> Fluorescence microscopy shows where specific molecules are in cells: labels that absorb light of one colour and emit another (dyes on antibodies, fluorescent proteins, nucleic acid probes) are excited through filters, and only their emission reaches the camera, one channel per colour.

## Purpose

Where is protein X in the cell, does it move, how much of it is there, and is it in the same place as Y? Ordinary light microscopy shows structures by their contrast, not by their identity ([[Microscopy]]). Fluorescence adds **specificity**: only labelled molecules glow, on a dark background, so the image is a map of one molecular species, in living cells when the label is genetically encoded.[^alberts-mic]

## Why it matters

- **Localization data.** GFP fusions and immunofluorescence are the experimental basis of much subcellular localization evidence, the kind of annotation that [[Protein Targeting]] predictors learn from.
- **Counting molecules in place.** Fluorescence in situ hybridization (FISH) locates DNA sequences on chromosomes and RNAs in cells;[^alberts-hyb] spot counting of single RNA molecules and image-based [[Spatial Transcriptomics]] extend it to many genes, and their raw data are fluorescence images.
- **Images are multichannel arrays.** Each label is one channel of a (time, channel, z, y, x) array ([[Microscopy#Data produced]]); bleed-through, background and bleaching must be corrected before intensities are compared (Analysis).

## Principle

### Fluorescence and the Stokes shift

A fluorophore absorbs a photon, loses a little energy, and emits a photon of longer wavelength ([[Fluorescence]]). Filters can therefore pass the emission and block the excitation.[^alberts-mic] EGFP absorbs maximally at 488 nm and emits maximally at 507 nm;[^fpbase] the 19 nm gap between the peaks is small, which is why filter design matters.

### The epifluorescence light path

![[fluorescence-filter-cube-spectra.svg]]

In the standard (epi-illumination) design, the objective both illuminates the sample and collects its light:[^alberts-mic][^lichtman]

1. An **excitation filter** passes a band of short wavelengths from the light source (lamp, LED or [[Laser]]).
2. A **dichroic mirror** reflects that band into the objective, which focuses it on the sample.
3. Fluorophores emit in all directions; the objective collects part of the emission, which returns along the same path.
4. The dichroic mirror **transmits** the longer emission wavelengths (and sends most of the reflected excitation light back toward the source).
5. An **emission filter** blocks the remaining excitation light and passes the emission band to the camera or eyepiece.

The three elements are mounted together as a **filter set** (filter cube), one per colour. Because emission and excitation spectra overlap, the emission filter must leave out the short-wavelength side of the emission: the design trades signal for darkness of the background.

### Labels

| Label | What it marks | Live cells? |
|---|---|---|
| Dye coupled to an **antibody** (immunofluorescence) | a protein or modification recognized by the antibody; a dye-labelled secondary antibody against the primary amplifies the signal[^alberts-mic] | usually fixed and permeabilized cells |
| **Fluorescent protein** fused to the protein of interest | the fusion protein, made by the cell itself from a transfected gene[^alberts-mic] | yes |
| Fluorescent **nucleic acid probe** (FISH) | a DNA sequence on a chromosome, or an RNA in a cell, by base pairing ([[Nucleic Acid Hybridization]])[^alberts-hyb] | fixed cells |

GFP made fluorescence genetically encoded: Chalfie and co-workers showed in 1994 that the cloned *Aequorea victoria* GFP fluoresces in *E. coli* and in *C. elegans* without any added substrate or cofactor, so it can report gene expression and protein localization in living organisms.[^chalfie] Engineered variants such as EGFP (mutations including F64L and S65T) shifted the excitation peak from 395 nm to 488 nm.[^fpbase]

### Multichannel imaging

Several labels with different spectra can be imaged in the same cell, one filter set or laser line per label, and the channels are overlaid in false colour.[^alberts-mic] Two problems follow from spectral overlap:

- **Bleed-through (crosstalk)**: the long-wavelength tail of a green emission spectrum reaches the red channel, so a green label also appears, weakly, in red (computed below).
- **Cross-excitation**: the excitation band of one channel also excites the other fluorophore.

Remedies: labels with well-separated spectra, narrow filters, **sequential acquisition** (one excitation at a time), and correction by linear unmixing (L3).

## Protocol overview

```mermaid
flowchart TD
  A["question: which molecule, where, when?"] --> B{"label"}
  B -->|"live cells"| C["express a fluorescent protein fusion"]
  B -->|"endogenous protein, fixed cells"| D["fix, permeabilize, block; primary antibody, then dye-labelled secondary antibody"]
  B -->|"DNA or RNA sequence"| E["fix, denature, hybridize a fluorescent probe (FISH)"]
  C --> F["mount; choose objective (NA) and one filter set per label"]
  D --> F
  E --> F
  F --> G["controls: unlabelled sample (autofluorescence), single-label samples (bleed-through)"]
  G --> H["acquire channels sequentially; same exposure and power across conditions"]
  H --> I["image stack: time x channel x z x y x x, plus metadata"]
  I --> J["background and flat-field correction, unmixing, segmentation, measurement"]
```

## Data produced

- **Arrays of photon-derived counts.** Integer camera images, one per channel, z-plane and time point. Sizes multiply along each axis ([[Microscopy#Data produced]]).
- **Relative, not absolute, intensities.** A pixel value depends on label concentration, but also on excitation power, exposure, filters, objective and detector gain: compare intensities only between images acquired with identical settings, and keep the acquisition metadata.
- **Error profile.** Errors come from the specimen, the microscope and the detector.[^waters] Photon counting adds Poisson noise with standard deviation $\sqrt{N}$, and cameras add readout and thermal noise ([[Shot Noise]]).[^waters] Fluorophores fade under illumination (**photobleaching**, used on purpose in FRAP to measure diffusion),[^alberts-mem] unlabelled cell molecules fluoresce weakly (**autofluorescence**, from intrinsic fluorophores),[^lakowicz] and in a widefield image every plane contributes blurred out-of-focus light ([[Confocal Microscopy]]).
- **Resolution.** About 0.2 µm laterally and worse axially ([[Diffraction Limit]]).

## Analysis

1. **Background subtraction**: remove camera offset and diffuse background, estimated from cell-free regions or unlabelled controls.
2. **Flat-field correction**: divide by an image of a uniform fluorescent sample to correct uneven illumination.
3. **Bleed-through correction**: measure the spectral mixing matrix from single-label samples and unmix (below).
4. **Segmentation and measurement**: threshold and label objects, as in [[Microscopy#Analysis]] ([[Connected Component]]); count spots (FISH), measure intensities per cell or compartment.
5. **Colocalization**: the [[Correlation|Pearson correlation]] between two channels over pixels. It reports co-occurrence within one resolution element (about 200 nm), not molecular contact ([[Förster Resonance Energy Transfer]] probes distances of nanometres), and bleed-through alone can create it (Exercise 3).

The spectral mixing is linear: the signal in channel $i$ is $s_i = \sum_j M_{ij}\,c_j$, where $c_j$ is the amount of fluorophore $j$ and $M_{ij}$ the fraction of its emission detected in channel $i$. The code builds $M$ from toy spectra (EGFP-like green peak at 507 nm;[^fpbase] invented shapes, red dye and filter bands) and inverts it:

```python
import math

import numpy as np


def band(peak: float, left: float, right: float):
    """Asymmetric Gaussian spectrum (invented shape): width `left` below the peak, `right` above it."""
    return lambda lam: math.exp(-0.5 * ((lam - peak) / (left if lam < peak else right)) ** 2)


# Emission spectra: green peak at 507 nm (EGFP maximum), red peak at 570 nm (invented); long red tails
EMISSION = {"green": band(507, 12, 35), "red": band(570, 14, 30)}
FILTERS = {"green ch": (500, 540), "red ch": (575, 640)}          # emission filter pass bands, nm (example)
WL = range(450, 751)                                               # 1 nm grid


def fraction(spectrum, lo: float, hi: float) -> float:
    """Fraction of the emitted photons that fall inside [lo, hi]."""
    total = sum(spectrum(w) for w in WL)
    return sum(spectrum(w) for w in WL if lo <= w <= hi) / total


M = np.array([[fraction(EMISSION[f], *FILTERS[ch]) for f in EMISSION] for ch in FILTERS])
print("rows = channels, columns = fluorophores\n", M.round(3))
print("green into red channel, relative to green channel:", round(M[1, 0] / M[0, 0], 3))

# A pixel with 1000 green-emitting and 300 red-emitting units of signal (invented)
true = np.array([1000.0, 300.0])
measured = M @ true
print("measured channels:", measured.round(1))
print("naive red/green ratio:", round(measured[1] / measured[0], 3), "true:", round(true[1] / true[0], 3))
print("unmixed:", np.linalg.solve(M, measured).round(1))

print("condition number of M:", round(np.linalg.cond(M), 2))
```

```text
rows = channels, columns = fluorophores
 [[0.612 0.011]
 [0.04  0.588]]
green into red channel, relative to green channel: 0.065
measured channels: [615.5 216.3]
naive red/green ratio: 0.351 true: 0.3
unmixed: [1000.  300.]
condition number of M: 1.1
```

Only 61 % of the green emission reaches the green channel (the filter excludes the rest), and 6.5 % of the green channel's signal also appears in red. With 1000 green to 300 red units, the naive red/green ratio is off by 17 %; unmixing removes the bias exactly, but not the photon noise, which it propagates (Exercise 4).

## Limitations and biases

> [!warning] The diffraction limit sets the scale of every conclusion
> Two labels closer than about 200 nm share a pixel neighbourhood ([[Diffraction Limit]]): "colocalized" means "within the resolution", not "bound". Below that scale use [[Förster Resonance Energy Transfer]] or [[Super-Resolution Microscopy]].

> [!warning] The label is not the molecule
> A fusion tag can change where a protein goes; an antibody can bind other proteins; fixation and permeabilization can move or extract molecules. Each needs its control (untagged protein, knockout or blocking controls, live versus fixed comparison).

> [!warning] Light changes the sample
> Excitation bleaches fluorophores,[^alberts-mem] so intensities fall during a time series and differ between the first and last channel acquired; the same light is absorbed by living cells and can damage them ([[Photon]]). Use the lowest power and exposure that give the needed signal-to-noise ratio ([[Shot Noise]]).[^waters]

> [!warning] Out-of-focus light and background
> A widefield image adds blurred light from planes above and below focus, and autofluorescence adds signal without label. Thick samples need [[Confocal Microscopy]]; unlabelled controls measure autofluorescence.

## History and variants

- **In situ hybridization (1969).** Gall and Pardue hybridized radioactive RNA to the DNA of cytological preparations and detected the hybrids by autoradiography;[^gall] fluorescent probes later made it fluorescence in situ hybridization.[^alberts-hyb]
- **TIRF (1981).** The evanescent wave of a totally internally reflected laser beam excites only fluorophores within about one wavelength of the coverslip, isolating cell-substrate contacts.[^axelrod]
- **GFP (1994).** Genetically encoded fluorescence in living organisms;[^chalfie] Shimomura, Chalfie and Tsien received the 2008 Nobel Prize in Chemistry "for the discovery and development of the green fluorescent protein, GFP".[^nobel]
- **Optical sectioning and beyond.** [[Confocal Microscopy]] rejects out-of-focus light with a pinhole; [[Super-Resolution Microscopy]] circumvents the diffraction limit (2014 Nobel Prize in Chemistry);[^nobel] [[Polarization]] channels measure fluorescence anisotropy, and FRET measures nanometre distances.

## Advanced (L3)

### Unmixing as a linear inverse problem

With $k$ channels and $m$ fluorophores, $\mathbf s = M\mathbf c + \boldsymbol\varepsilon$. For $k = m$, $\hat{\mathbf c} = M^{-1}\mathbf s$; for $k > m$ (more channels than labels), the [[Least Squares]] solution $\hat{\mathbf c} = (M^{\mathsf T}M)^{-1}M^{\mathsf T}\mathbf s$, often constrained to $\mathbf c \ge 0$. Relative noise in $\mathbf s$ is amplified by up to the **condition number** of $M$: 1.1 for the well-separated pair above, over 100 for two dyes whose spectra nearly coincide (Exercise 4). Unmixing therefore cannot rescue a poor choice of labels: spectral separation is designed at the experiment, not in software.

### The photon budget

Each fluorophore emits a limited number of photons before it bleaches,[^alberts-mem] and the objective collects only part of them. That budget is shared between spatial resolution (pixels, z-planes), time resolution (frames) and precision (photons per pixel, $\mathrm{SNR} \approx \sqrt N$, [[Shot Noise]]).[^waters] Every acquisition setting spends it: doubling the number of time points at constant total exposure halves the photons per frame and lowers each frame's SNR by $\sqrt2$. Bleaching during a time series can be corrected by fitting its decay on frames without response (for a single exponential, a straight-line fit of $\log I$ against time), at the cost of assuming that decay law.

## Exercises

> [!question] Exercise 1 (L2)
> Choose a filter set for EGFP (excitation maximum 488 nm, emission maximum 507 nm[^fpbase]): where should the excitation band, the dichroic edge and the emission band lie? Why can the emission filter not be centred on 507 nm with a width of 60 nm?

> [!success]- Solution
> Excitation band below about 490 nm (for example 460 to 490 nm, or a 488 nm laser line), dichroic edge between the two bands (for example 495 nm), emission band above it (for example 500 to 540 nm), as in the figure. A 60 nm band centred on 507 would start at 477 nm and overlap the excitation band: reflected and scattered excitation light, far brighter than the emission, would reach the camera. The price is that the short-wavelength part of the emission is discarded.

> [!question] Exercise 2 (L2)
> For each question, choose GFP fusion, immunofluorescence or FISH, and say whether the cells can be alive: (a) does protein X move to the nucleus within minutes of a stimulus; (b) where is endogenous protein Y in a patient biopsy; (c) how many copies of an mRNA does each cell contain; (d) has a gene been duplicated on another chromosome?

> [!success]- Solution
> (a) GFP fusion, live cells, time-lapse; check that the fusion is functional. (b) Immunofluorescence on fixed tissue: no genetic modification is possible and the endogenous protein is wanted. (c) FISH with probes against the mRNA, fixed cells; individual molecules appear as diffraction-limited spots to count. (d) FISH with a DNA probe on chromosome preparations: an extra signal on another chromosome.

> [!question] Exercise 3 (L3, Python)
> Simulate a green channel with 25 invented labelled structures, and three red channels: the red label on the same structures, on independent structures, and no red label at all; each red channel also receives the 6.5 % bleed-through of green. Add photon noise and compute the Pearson correlation of green with each red channel.

> [!success]- Solution
> ```python
> import numpy as np
>
> rng = np.random.default_rng(1)
> N = 64
> green = np.zeros((N, N))
> for y, x in rng.integers(4, N - 4, size=(25, 2)):                 # 25 invented labelled structures
>     green[y - 2:y + 3, x - 2:x + 3] += 100
> red_same = 0.5 * green                                             # red label on the same structures
> red_indep = np.zeros((N, N))
> for y, x in rng.integers(4, N - 4, size=(25, 2)):                 # red label elsewhere
>     red_indep[y - 2:y + 3, x - 2:x + 3] += 50
> bleed = 0.065                                                      # green-into-red fraction from the spectra above
>
>
> def pearson(a: np.ndarray, b: np.ndarray) -> float:
>     return float(np.corrcoef(a.ravel(), b.ravel())[0, 1])
>
>
> def acquire(img: np.ndarray, background: float = 10.0) -> np.ndarray:
>     return rng.poisson(img + background).astype(float)            # photon noise on signal + background
>
>
> g = acquire(green)
> for name, red in (("same structures", red_same), ("independent", red_indep), ("no red label at all", np.zeros((N, N)))):
>     r = acquire(red + bleed * green)                               # red channel = red label + bleed-through
>     print(f"{name:20s} Pearson r = {pearson(g, r):.2f}")
> ```
> ```text
> same structures      Pearson r = 0.97
> independent          Pearson r = 0.17
> no red label at all  Pearson r = 0.61
> ```
> Without any red label, bleed-through alone gives $r = 0.61$: a convincing "colocalization" that is pure optics. Independent labels still give a positive $r$ because of the same leak. Unmix (or acquire single-label controls) before computing colocalization, and remember that even a true $r$ near 1 only means "within about 200 nm".

> [!question] Exercise 4 (L3, Python)
> Move the invented red emission peak of the main code from 570 nm to 540, 525 and 515 nm (keeping both filters) and print the condition number of $M$. What happens to the unmixed values of a noisy pixel?

> [!success]- Solution
> ```python
> for peak in (570, 540, 525, 515):
>     EMISSION["red"] = band(peak, 14, 30)
>     M = np.array([[fraction(EMISSION[f], *FILTERS[ch]) for f in EMISSION] for ch in FILTERS])
>     noisy = np.random.default_rng(0).poisson(M @ true)
>     print(peak, round(np.linalg.cond(M), 1), np.linalg.solve(M, noisy).round(0))
> ```
> ```text
> 570 1.1 [1017.  235.]
> 540 5.4 [1104.  135.]
> 525 37.5 [1621. -353.]
> 515 131.5 [-945. 2163.]
> ```
> The true amounts are 1000 and 300. As the red spectrum slides under the green filter, $M$ becomes ill-conditioned (condition number 1.1, then 5.4, 37.5 and 131.5) and the same photon noise turns into absurd unmixed amounts, even negative ones. Unmixing two labels that the filters barely distinguish removes the bias but explodes the noise.

## Mastery checklist

- [ ] 1 Recognized: I can name the parts of an epifluorescence microscope and the three main kinds of label.
- [ ] 2 Understood: I can explain the light path through the filter set, the Stokes shift, and the origins of bleed-through, bleaching and out-of-focus background.
- [ ] 3 Practiced: I can design a two-colour filter scheme, compute a mixing matrix, unmix channels and correct bleaching in Python.
- [ ] 4 Applied: I processed a real multichannel image set (background, flat-field, unmixing, segmentation, measurements) with its single-label and unlabelled controls.
- [ ] 5 Explained: I can say what a fluorescence image can and cannot show (diffraction limit, label artefacts, colocalization), and when to switch to confocal, super-resolution or FRET.

## References

[^alberts-mic]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of microscopy (fluorescent molecules absorb at one wavelength and emit at a longer one; fluorescence microscope with an excitation filter, a beam-splitting (dichroic) mirror and a second filter passing only the emitted light; dyes coupled to antibodies, with labelled secondary antibodies; GFP fusion proteins in living cells; several dyes of different colours in one specimen).
[^alberts-hyb]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of nucleic acid hybridization methods (in situ hybridization with fluorescent probes locates specific DNA sequences on chromosomes and RNAs in cells and tissues).
[^alberts-mem]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of membrane structure (fluorescence recovery after photobleaching).
[^lichtman]: [[Lichtman 2005 - Fluorescence Microscopy]], *Nature Methods* 2(12):910-919 (excitation of and emission by fluorophores; how fluorescence microscopes work; optimizing fluorescence).
[^fpbase]: [[FPbase]], avGFP entry (excitation maximum 395 nm, emission maximum 509 nm) and EGFP entry (excitation 488 nm, emission 507 nm; mutations F64L, S65T among others).
[^chalfie]: [[Chalfie 1994 - Green Fluorescent Protein as a Marker for Gene Expression]], *Science* 263(5148):802-805 (GFP cDNA gives a fluorescent product in *E. coli* and *C. elegans* without exogenous substrates or cofactors; GFP can monitor gene expression and protein localization in living organisms).
[^nobel]: [[NobelPrize.org]], Nobel Prize in Chemistry 2008 (Shimomura, Chalfie and Tsien, "for the discovery and development of the green fluorescent protein, GFP") and press release of the Nobel Prize in Chemistry 2014 (super-resolved fluorescence microscopy).
[^axelrod]: [[Axelrod 1981 - Cell-Substrate Contacts Illuminated by Total Internal Reflection Fluorescence]], *Journal of Cell Biology* 89(1):141-145 (evanescent wave of a totally internally reflected laser beam excites only fluorophores within one wavelength or less of the substrate; cell-substrate contacts).
[^waters]: [[Waters 2009 - Accuracy and Precision in Quantitative Fluorescence Microscopy]], *Journal of Cell Biology* 185(7):1135-1148 (errors from specimen, microscope and detector; Poisson noise with standard deviation $\sqrt N$; detector readout and thermal noise; precision limited by the signal-to-noise ratio).
[^gall]: [[Gall 1969 - Formation and Detection of RNA-DNA Hybrid Molecules in Cytological Preparations]], *PNAS* 63(2):378-383 (tritium-labelled RNA hybridized to denatured DNA in cytological preparations, detected by autoradiography).
[^lakowicz]: [[Principles of Fluorescence Spectroscopy (Lakowicz)]], 3rd ed. (2006) (intrinsic fluorophores of biological samples).
