---
aliases:
  - Mass Spectra
  - MS Spectrum
  - MS1 Spectrum
  - Spectre de masse
tags:
  - type/concept
  - domain/bioinformatics
  - domain/chemistry
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Mass Spectrometry]]"
  - "[[Isotope]]"
  - "[[Monoisotopic Mass]]"
  - "[[Normal Distribution]]"
  - "[[Measure of Dispersion]]"
related:
  - "[[Tandem Mass Spectrometry]]"
  - "[[Theoretical Spectrum]]"
  - "[[Peptide-Spectrum Match]]"
  - "[[Peptide Mass Fingerprinting]]"
  - "[[Bottom-Up Proteomics]]"
  - "[[Data-Independent Acquisition]]"
  - "[[Measurement Error]]"
  - "[[Outlier]]"
  - "[[Spectroscopy]]"
projects: []
sources:
  - "[[Murray 2013 - Definitions of Terms Relating to Mass Spectrometry]]"
  - "[[Aebersold 2003 - Mass Spectrometry-Based Proteomics]]"
  - "[[Steen 2004 - The ABC's and XYZ's of Peptide Sequencing]]"
  - "[[Martens 2011 - mzML - A Community Standard for Mass Spectrometry Data]]"
  - "[[NIST Atomic Weights and Isotopic Compositions]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
---

# Mass Spectrum

> [!abstract]
> A mass spectrum is a graph, or a list, of how many ions the instrument detected at each mass-to-charge ratio: reading one means finding the real peaks, grouping them into isotope clusters with a charge, and setting the noise aside.

## Definition

A **mass spectrum** is a plot of the abundance (intensity) of detected ions as a function of their mass-to-charge ratio $m/z$.[^murray] As data, it is a list of pairs $(m/z_i, I_i)$, one spectrum per scan of the instrument ([[Mass Spectrometry]]). The **base peak** is its most intense peak, often set to 100 % so that other intensities are relative, and the **total ion current** is the sum of all its intensities.[^murray]

## Why it matters

- **It is the raw unit of proteomics data.** A run is thousands of spectra, stored with their metadata in an mzML file, the open format of the HUPO Proteomics Standards Initiative.[^martens]
- **Two kinds of spectra, two jobs.** Survey (MS1) spectra show intact peptide ions and give precursor masses; fragment (MS2) spectra, recorded for selected precursors, carry sequence information.[^aebersold] Peptide identification scores MS2 spectra against candidates ([[Peptide-Spectrum Match]], [[Theoretical Spectrum]]).
- **Errors start here.** A missed monoisotopic peak, a wrong charge or a noise peak taken as signal propagates to every later step, in silence.

## Core (L2)

### Axes

- **x: $m/z$.** The instrument separates ions by mass-to-charge ratio, not by mass;[^murray] a peptide of mass $M$ carrying $z$ protons appears at $(M + z\,m_p)/z$, with $m_p = 1.007276$ Da.[^nist]
- **y: intensity**, in arbitrary units of the detector. Different peptides ionize with different efficiencies, so heights compare one peptide across runs, not different peptides within a run.[^aebersold]

### Profile and centroid

The detector samples a continuous signal: a **profile** spectrum keeps every sample, and each ion species gives a bell-shaped peak several points wide. A **centroid** spectrum (a peak list) keeps one $(m/z, I)$ pair per peak, its centre and height. Peak picking turns profiles into centroids (Computational representation).

### What a peak is

A peak has a position (its centroid), a height and a width. The **resolving power** is $R = m/\Delta m$, with $\Delta m$ the peak width, usually measured at half height (full width at half maximum, FWHM).[^murray] At $R = 30{,}000$, a peak at $m/z$ 616 is 0.021 wide; two peaks closer than about that merge into one. Resolution says how close two peaks can be and still be told apart; accuracy says how close a centroid is to the true $m/z$: they are different properties ([[Measurement Error]]).

### Reading the peaks

1. **Isotope clusters.** One peptide gives a series of peaks spaced by $1.003355/z$, the ¹³C-¹²C mass difference divided by the charge.[^nist-aw][^steen] The spacing gives $z$: 1.003 for 1+, 0.502 for 2+, 0.334 for 3+.
2. **Monoisotopic peak.** The first peak of the cluster gives the [[Monoisotopic Mass]], $M = z(m/z - m_p)$; it is not always the tallest.
3. **Charge states.** The same peptide can appear at several charges in one scan, at different $m/z$ ([[Mass Spectrometry#Core (L2)]]).
4. **Noise.** Everything that is not analyte signal: a fluctuating baseline and small peaks without isotope partners. A peak is kept if its height above the baseline is several times the noise level, its **signal-to-noise ratio** (S/N).

![[ms1-spectrum-peaks-noise.svg]]

The invented spectrum contains the 2+ ion of `DGSWIEQHMK`, the 3+ ion of `GQSLFDNYRPEVTAAGLK` and the 1+ ion of `LEDAVK`, peptides of the toy protein of [[Bottom-Up Proteomics]], with isotope heights computed in [[Monoisotopic Mass]], plus noise. Panel B shows the profile points of one cluster: spacing, width and threshold.

### MS1 and MS2

In data-dependent acquisition, the instrument records an MS1 spectrum, picks precursor ions from it and records an MS2 spectrum for each.[^aebersold] An MS2 spectrum has the same axes, but its peaks are fragments of one precursor, whose $m/z$ is stored with it; reading them is the subject of [[Tandem Mass Spectrometry]].

## Advanced (L3)

**Peak picking is estimation.** The noise level must be estimated from the spectrum itself. The standard deviation of all points is useless, because peaks inflate it sevenfold here (Exercise 3); the median absolute deviation, scaled by 1.4826, ignores them ([[Measure of Dispersion]], [[Outlier]]). The threshold then trades sensitivity for false peaks (Exercise 2), and the centroid of a noisy profile wanders by a fraction of the peak width: this, plus calibration, limits mass accuracy.

**Deisotoping and charge assignment.** Grouping peaks into clusters is ambiguous: in a 3+ cluster, peaks M and M+3 are 1.003 apart, exactly like a 1+ pair. Testing high charges first avoids splitting clusters into false 1+ pairs (Exercise 4). Overlapping clusters of co-eluting peptides, and isotopic fine structure at very high resolution ([[Isotope]]), complicate the picture further.

**Dynamic range within a scan.** An ion is seen only if it clears the noise of its own scan, while the most intense ions set the scale; combined with data-dependent selection of the most intense precursors,[^aebersold] this is why low-abundance peptides are identified irregularly ([[Data-Independent Acquisition]]).

**Comparing spectra.** One way to compare two spectra is to treat them as vectors of intensities on a common $m/z$ grid, matching peaks within a tolerance window rather than at exact positions; scoring a spectrum against a candidate peptide is the subject of [[Peptide-Spectrum Match]].

## Mathematical representation

- **Spectrum.** A finite set $S = \{(x_i, y_i)\}_{i=1}^{N}$ with $x_i$ the $m/z$ values (increasing) and $y_i \ge 0$ the intensities. Base peak: $\arg\max_i y_i$; relative intensity $100\, y_i / \max_j y_j$; total ion current $\sum_i y_i$.
- **Peak model.** A Gaussian $y(x) = A \exp\!\big(-\tfrac{(x - \mu)^2}{2\sigma^2}\big)$ with $\mathrm{FWHM} = 2\sqrt{2 \ln 2}\,\sigma \approx 2.3548\,\sigma$ ([[Normal Distribution]]). Resolving power $R = \mu/\mathrm{FWHM}$.
- **Separation.** The sum of two equal Gaussians $\Delta$ apart has a dip between them only if $\Delta > 2\sigma \approx 0.85\,\mathrm{FWHM}$: peaks closer than about one width merge.
- **Centroid.** $\hat\mu = \sum_{i \in P} x_i (y_i - b) / \sum_{i \in P} (y_i - b)$ over the points $P$ of the peak, with baseline $b$.
- **Noise and S/N.** $b = \operatorname{median}(y)$, $\hat\sigma = 1.4826 \cdot \operatorname{median}_i |y_i - b|$, where $1.4826 = 1/\Phi^{-1}(3/4)$ makes the median absolute deviation estimate $\sigma$ for normal noise. $\mathrm{S/N} = (y_{\text{apex}} - b)/\hat\sigma$.
- **Isotope cluster.** Peaks $x_0 < x_1 < \dots$ belong to one cluster of charge $z$ if $|x_{k+1} - x_k - 1.003355/z| \le \tau$ for a tolerance $\tau$; then $M = z(x_0 - m_p)$.

## Computational representation

The invented profile spectrum of the figure, then peak picking (local maxima above S/N 5, centroids, widths) and greedy isotope clustering. The [[Python Programming|Python]] standard library suffices.

```python
import math
import random
import statistics

C13 = 1.003355          # Da, 13C - 12C
PROTON = 1.007276       # Da
random.seed(7)

# Invented MS1 scan: three peptide ions (isotope heights from Monoisotopic Mass), noise, resolving power 30,000
SPECIES = [  # (monoisotopic m/z, charge, scale, relative isotope heights)
    (615.7822, 2, 1.00, [1.0, 0.651, 0.289, 0.096]),
    (656.0058, 3, 0.45, [0.948, 1.0, 0.577, 0.238]),
    (674.3719, 1, 0.25, [1.0, 0.349, 0.082]),
]
SPIKES = [(612.4, 0.03), (628.9, 0.012), (641.2, 0.05), (663.7, 0.02)]   # invented chemical-noise peaks
R = 30_000


def profile(mz_grid):
    y = []
    for x in mz_grid:
        v = 0.01 + random.gauss(0, 0.003)                      # baseline + electronic noise
        for mono, z, scale, heights in SPECIES:
            for k, h in enumerate(heights):
                mu = mono + k * C13 / z
                sigma = mu / R / 2.3548                          # FWHM = m / R
                v += scale * h * math.exp(-0.5 * ((x - mu) / sigma) ** 2)
        for mu, h in SPIKES:
            sigma = mu / R / 2.3548
            v += h * math.exp(-0.5 * ((x - mu) / sigma) ** 2)
        y.append(max(v, 0.0))
    return y


def pick_peaks(x, y, snr_min=5.0):
    """Local maxima above baseline + snr_min * noise: centroid, height, S/N and FWHM of each."""
    base = statistics.median(y)
    noise = 1.4826 * statistics.median(abs(v - base) for v in y)   # robust sigma (MAD)
    peaks, i = [], 1
    while i < len(y) - 1:
        if y[i] > y[i - 1] and y[i] >= y[i + 1] and (y[i] - base) / noise >= snr_min:
            lo = hi = i
            while lo > 0 and y[lo - 1] > base + (y[i] - base) / 4:      # walk down both flanks
                lo -= 1
            while hi < len(y) - 1 and y[hi + 1] > base + (y[i] - base) / 4:
                hi += 1
            apex = max(range(lo, hi + 1), key=y.__getitem__)
            height = y[apex] - base
            half = base + height / 2
            a, b = apex, apex
            while y[a - 1] > half:
                a -= 1
            while y[b + 1] > half:
                b += 1
            left = x[a - 1] + (half - y[a - 1]) / (y[a] - y[a - 1]) * (x[a] - x[a - 1])   # interpolate
            right = x[b] + (y[b] - half) / (y[b] - y[b + 1]) * (x[b + 1] - x[b])
            w = [y[j] - half for j in range(a, b + 1)]
            centroid = sum(x[j] * wj for j, wj in zip(range(a, b + 1), w)) / sum(w)
            peaks.append((centroid, height, height / noise, right - left))
            i = hi + 1                                                    # one peak per region
        else:
            i += 1
    return peaks, base, noise


def isotope_clusters(peaks, tol=0.01, charges=(3, 2, 1)):
    """Greedy grouping: from the lightest free peak, follow spacings of 1.003355 / z."""
    free = sorted(peaks)
    clusters = []
    while free:
        start = free[0]
        best = [start], None
        for z in charges:
            chain = [start]
            while True:
                target = chain[-1][0] + C13 / z
                nxt = [p for p in free if abs(p[0] - target) <= tol]
                if not nxt:
                    break
                chain.append(nxt[0])
            if len(chain) >= 2:
                best = chain, z
                break
        clusters.append(best)
        free = [p for p in free if p not in best[0]]
    return clusters


step = 0.002
grid = [610 + i * step for i in range(int(70 / step))]
y = profile(grid)
peaks, base, noise = pick_peaks(grid, y)
top = max(p[1] for p in peaks)
print(f"{len(grid)} profile points, baseline {base:.4f}, noise sigma {noise:.4f}, {len(peaks)} centroids")
for c, h, snr, fwhm in peaks:
    print(f"m/z {c:9.4f}  rel {100 * h / top:5.1f} %  S/N {snr:6.0f}  FWHM {fwhm:.4f}  R {c / fwhm:,.0f}")
for chain, z in isotope_clusters(peaks):
    if z is None:
        print(f"single peak at {chain[0][0]:.4f}: no isotope partner (noise or too weak)")
    else:
        mono = chain[0][0]
        print(f"z = {z}: {len(chain)} peaks, monoisotopic m/z {mono:.4f}, M = {z * (mono - PROTON):.4f} Da")
```

```text
35000 profile points, baseline 0.0100, noise sigma 0.0030, 14 centroids
m/z  612.4004  rel   3.6 %  S/N     12  FWHM 0.0149  R 40,964
m/z  615.7823  rel 100.0 %  S/N    329  FWHM 0.0207  R 29,790
m/z  616.2839  rel  65.2 %  S/N    215  FWHM 0.0206  R 29,897
m/z  616.7856  rel  29.1 %  S/N     96  FWHM 0.0208  R 29,636
m/z  617.2870  rel  10.1 %  S/N     33  FWHM 0.0203  R 30,393
m/z  641.1995  rel   5.2 %  S/N     17  FWHM 0.0217  R 29,606
m/z  656.0058  rel  42.8 %  S/N    141  FWHM 0.0219  R 30,002
m/z  656.3403  rel  45.4 %  S/N    149  FWHM 0.0216  R 30,336
m/z  656.6747  rel  25.8 %  S/N     85  FWHM 0.0223  R 29,384
m/z  657.0090  rel  11.1 %  S/N     36  FWHM 0.0218  R 30,127
m/z  663.7009  rel   2.3 %  S/N      8  FWHM 0.0231  R 28,727
m/z  674.3719  rel  25.0 %  S/N     82  FWHM 0.0226  R 29,895
m/z  675.3752  rel   9.2 %  S/N     30  FWHM 0.0221  R 30,542
m/z  676.3799  rel   2.0 %  S/N      7  FWHM 0.0195  R 34,601
single peak at 612.4004: no isotope partner (noise or too weak)
z = 2: 4 peaks, monoisotopic m/z 615.7823, M = 1229.5499 Da
single peak at 641.1995: no isotope partner (noise or too weak)
z = 3: 4 peaks, monoisotopic m/z 656.0058, M = 1964.9954 Da
single peak at 663.7009: no isotope partner (noise or too weak)
z = 1: 3 peaks, monoisotopic m/z 674.3719, M = 673.3647 Da
```

Three of the four noise spikes pass the threshold but stay single; the one at 628.9 (S/N about 4) is missed. The measured widths match the simulated resolving power except for the weakest peaks, whose width noise distorts. Real tools add smoothing, baseline correction and model-based fits, but the sequence of decisions is the same.

## Worked example

> [!example] Reading the centroid list above
> 1. **Base peak**: $m/z$ 615.7823 (100 %, S/N 329).
> 2. **Its cluster**: next peaks at 616.2839, 616.7856, 617.2870; spacing $0.5016 \approx 1.003355/2$, so $z = 2$. No peak at $615.7823 - 0.5017$, so 615.7823 is monoisotopic.
> 3. **Mass**: $M = 2 \times (615.7823 - 1.007276) = 1229.5500$ Da. The computed mass of `DGSWIEQHMK` is 1229.5499 Da ([[Monoisotopic Mass]]): an error of $+0.1$ ppm.
> 4. **Second cluster**: 656.0058, 656.3403, ...: spacing 0.3345, $z = 3$; the code gives $M = 1964.9954$ Da, matching `GQSLFDNYRPEVTAAGLK` (1964.9956 Da) at $-0.1$ ppm. Here the second peak (45.4 %) is taller than the first (42.8 %), as expected for a 2 kDa peptide; taking the tallest peak as monoisotopic would give a mass 1.003 Da too high.
> 5. **Third cluster**: spacing 1.0033, $z = 1$, $M = 673.3647$ Da: `LEDAVK`.
> 6. **Singles**: 612.40, 641.20 and 663.70 have no isotope partner. A peptide ion at 641.20 with S/N 17 would show an M+1 peak of roughly a third of its height (1+) or more (2+), above the threshold: these are noise, not peptides.

## Common misconceptions

> [!warning] "The y-axis measures amounts"
> Intensities depend on how well each ion forms and is detected; compare a peptide with itself across runs, not peptides with each other.[^aebersold]

> [!warning] "Higher resolution means a more accurate mass"
> Resolving power is about separating neighbouring peaks; accuracy is about the centroid's distance from the true value, which also depends on calibration and on noise ([[Measurement Error]]). A well-resolved peak can still be off by several ppm.

> [!warning] "Every peak above the threshold is real"
> At S/N 5, isolated noise spikes still pass (612.40, 641.20, 663.70 above). Isotope partners, charge states and retention time across scans are the checks.

## Exercises

> [!question] Exercise 1 (L2)
> Two peptides of the same composition except one Gln replaced by Lys (0.03639 Da heavier) are both seen as 2+ ions near $m/z$ 700. What resolving power is needed to see them as separate peaks?

> [!success]- Solution
> On the $m/z$ axis they are $0.03639/2 = 0.0182$ apart. Peaks merge when closer than about one FWHM, so $\mathrm{FWHM} \lesssim 0.0182$ and $R \gtrsim 700/0.0182 \approx 38{,}000$. The scan above ($R = 30{,}000$) would merge them into one broadened peak.

> [!question] Exercise 2 (L3, Python)
> Rerun `pick_peaks` on the same profile with S/N thresholds of 3, 5 and 10. Explain the counts.

> [!success]- Solution
> ```python
> for t in (3, 5, 10):
>     print("snr_min", t, len(pick_peaks(grid, y, snr_min=t)[0]), "centroids")
> ```
>
> ```text
> snr_min 3 50 centroids
> snr_min 5 14 centroids
> snr_min 10 12 centroids
> ```
>
> At S/N 3, baseline fluctuations pass: normal noise exceeds 3σ in about 0.1 % of points, and 35,000 points give dozens of maxima. At 10, the weakest real peak (the M+2 of `LEDAVK`, S/N 7) is lost along with the 663.70 spike. No threshold separates signal from noise perfectly; isotope partners do the rest.

> [!question] Exercise 3 (L3, Python)
> Derive the constant 1.4826 and compare the noise estimated by the standard deviation of all points with the MAD estimate (the simulated noise has σ = 0.003).

> [!success]- Solution
> For normal noise, $P(|X - \mu| \le c\sigma) = 1/2$ at $c = \Phi^{-1}(3/4)$, so the MAD equals $c\sigma$ and $\sigma = \mathrm{MAD}/c$.
>
> ```python
> from statistics import NormalDist, pstdev
>
> print("MAD factor", round(1 / NormalDist().inv_cdf(0.75), 4))
> print("noise sigma by SD of all points", round(pstdev(y), 4), "by MAD", round(noise, 4))
> ```
>
> ```text
> MAD factor 1.4826
> noise sigma by SD of all points 0.0217 by MAD 0.003
> ```
>
> The standard deviation is dominated by the peaks (seven times too large); the MAD, a robust statistic, recovers the true 0.003 because peaks occupy a small fraction of the points.

> [!question] Exercise 4 (L3, Python)
> Run `isotope_clusters` testing charges in the order (1, 2, 3) instead of (3, 2, 1). What goes wrong, and why?

> [!success]- Solution
> ```python
> for chain, z in isotope_clusters(peaks, charges=(1, 2, 3)):
>     if z:
>         print(f"order (1,2,3): z = {z}, {[round(p[0], 4) for p in chain]}")
> ```
>
> ```text
> order (1,2,3): z = 1, [615.7823, 616.7856]
> order (1,2,3): z = 1, [616.2839, 617.287]
> order (1,2,3): z = 1, [656.0058, 657.009]
> order (1,2,3): z = 3, [656.3403, 656.6747]
> order (1,2,3): z = 1, [674.3719, 675.3752, 676.3799]
> ```
>
> In a cluster of charge $z$, peaks $k$ and $k + z$ are $1.003355$ apart, exactly the 1+ spacing. Testing 1+ first pairs M with M+2 (2+) or M+3 (3+) and splits real clusters into false singly charged ions, with masses off by a factor $z$. Testing high charges first, and requiring the intermediate peaks, avoids it.

## Mastery checklist

- [ ] 1 Recognized: I can name the axes of a mass spectrum, the base peak and the total ion current.
- [ ] 2 Understood: I can explain profile versus centroid data, resolving power, isotope clusters, charge states and noise.
- [ ] 3 Practiced: I can pick peaks with a robust noise estimate, compute S/N and FWHM, and group peaks into clusters with a charge in Python.
- [ ] 4 Applied: I opened a public mzML run, plotted an MS1 and an MS2 spectrum and assigned charge and monoisotopic mass to precursors.
- [ ] 5 Explained: I can teach why thresholds, deisotoping order and resolution decide what a spectrum "contains", and why heights are not abundances.

## References

[^murray]: [[Murray 2013 - Definitions of Terms Relating to Mass Spectrometry]], *Pure and Applied Chemistry* 85:1515-1609 (IUPAC terms: mass spectrum, mass-to-charge ratio, base peak, total ion current, resolving power).
[^aebersold]: [[Aebersold 2003 - Mass Spectrometry-Based Proteomics]], *Nature* 422:198-207 (data-dependent MS/MS; intensities and limits of quantification).
[^steen]: [[Steen 2004 - The ABC's and XYZ's of Peptide Sequencing]], *Nature Reviews Molecular Cell Biology* 5:699-711 (peptide ions and isotope distributions).
[^martens]: [[Martens 2011 - mzML - A Community Standard for Mass Spectrometry Data]], *Molecular & Cellular Proteomics* 10:R110.000133.
[^nist-aw]: [[NIST Atomic Weights and Isotopic Compositions]]: masses of ¹²C and ¹³C.
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA: proton mass (1.007 276 u, rounded).
