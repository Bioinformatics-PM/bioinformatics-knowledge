---
aliases:
  - Super-Resolved Fluorescence Microscopy
  - Nanoscopy
  - Single-Molecule Localization Microscopy
  - SMLM
  - STED
  - PALM
  - STORM
  - Microscopie à super-résolution
tags:
  - type/technique
  - domain/physics
  - domain/biology
  - domain/statistics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Diffraction Limit]]"
  - "[[Fluorescence Microscopy]]"
  - "[[Confocal Microscopy]]"
  - "[[Laser]]"
  - "[[Fluorescence]]"
  - "[[Photon]]"
related:
  - "[[Shot Noise]]"
  - "[[Microscopy]]"
  - "[[Normal Distribution]]"
  - "[[Maximum Likelihood Estimation]]"
  - "[[Fisher Information]]"
  - "[[Nonlinear Least Squares]]"
  - "[[Clustering]]"
  - "[[Kernel Density Estimation]]"
  - "[[Cryo-Electron Microscopy]]"
projects: []
sources:
  - "[[NobelPrize.org]]"
  - "[[Hell 1994 - Breaking the Diffraction Resolution Limit by Stimulated Emission]]"
  - "[[Betzig 2006 - Imaging Intracellular Fluorescent Proteins at Nanometer Resolution]]"
  - "[[Rust 2006 - Sub-Diffraction-Limit Imaging by Stochastic Optical Reconstruction Microscopy]]"
  - "[[Thompson 2002 - Precise Nanometer Localization Analysis for Individual Fluorescent Probes]]"
---

# Super-Resolution Microscopy

> [!abstract]
> Super-resolution fluorescence microscopy separates molecules closer than the diffraction limit by making neighbours emit at different times or in different states. STED switches fluorescence off everywhere except in a spot smaller than the diffraction limit; PALM and STORM switch on a few isolated molecules at a time and locate each one to within nanometres, with a precision that improves as $1/\sqrt{N}$ with the number $N$ of detected photons.

## Purpose

How are proteins arranged at the scale of tens of nanometres: along a filament, in a cluster at the membrane, inside an organelle? Optical microscopy was long held to be unable to resolve details finer than about half the wavelength of light ([[Diffraction Limit]]).[^nobel] Electron microscopy resolves them, but without the specificity of fluorescent labels and never in living cells ([[Microscopy]]). Super-resolution methods keep fluorescent labels and go below the limit; the first PALM images, for instance, showed specific target proteins in thin sections of lysosomes and mitochondria.[^betzig] The 2014 Nobel Prize in Chemistry was awarded to Eric Betzig, Stefan Hell and William Moerner "for the development of super-resolved fluorescence microscopy".[^nobel]

## Why it matters

- **The data are point lists.** Localization microscopy outputs a table of molecule coordinates, not an image. Its analysis is spatial statistics: [[Clustering]] of localizations, [[Kernel Density Estimation]], counting molecules per structure.
- **Localization is statistical estimation.** Each position is a parameter fitted to a few hundred photons ([[Nonlinear Least Squares]], [[Maximum Likelihood Estimation]]); its precision is bounded by [[Fisher Information]] and set by [[Shot Noise]].
- **Nanoscale claims need care.** "Clusters" of proteins can be artifacts of repeated localizations of one molecule, and precision is not resolution (Advanced): reading these papers critically is part of the bioinformatician's job.

## Principle

### Why the limit can be circumvented (L2)

The diffraction limit says that the image of each emitter is a spot about 200 nm wide, the PSF, and that two such spots overlapping in the same image cannot be separated ([[Diffraction Limit]]). It does not say that neighbours must emit at the same time, nor how precisely the centre of an isolated spot can be found. Fluorescent molecules that can be switched between a bright and a dark state make it possible to circumvent the limit.[^nobel] Two strategies:

| | Targeted switching (STED) | Stochastic switching (PALM, STORM) |
|---|---|---|
| Who is bright | only molecules at the centre of a scanned spot; all others are forced dark | a sparse random subset in each camera frame |
| How the image is built | scanning a spot smaller than the PSF | localizing each isolated molecule, then assembling all positions |
| What sets the resolution | the intensity of the depletion beam | photons per molecule and density of labels |

### STED: shrink the spot (L2)

Stimulated emission depletion (STED) was proposed by Hell and Wichmann in 1994: in a scanning fluorescence microscope ([[Confocal Microscopy]]), a second beam inhibits fluorescence by stimulated emission in the outer part of the excitation spot, which they predicted would reach about 35 nm resolution in the far field, in 3D, in translucent specimens.[^hell] STED microscopy was developed by Hell in 2000.[^nobel]

- An excitation beam creates the usual diffraction-limited spot of excited molecules.
- The STED beam is shaped as a doughnut, with zero intensity at its centre. An excited molecule it hits is driven back to its ground state by stimulated emission ([[Laser]]) before it can fluoresce; the stimulated photon has the colour of the STED beam and is filtered out.
- Only molecules near the doughnut's zero still fluoresce. Scanning this narrowed spot over the sample gives the image.

**Why intensity sets the resolution (model).** Let the fraction of molecules that escape depletion be $e^{-I_\text{STED}/I_\text{sat}}$, with $I_\text{sat}$ the intensity that cuts fluorescence to $1/e$. Near its zero the doughnut grows quadratically, $I_\text{STED}(r)/I_\text{sat} \approx c\,r^2$. With a Gaussian excitation spot of full width at half maximum (FWHM) $d$:

$$h_\text{eff}(r) = e^{-4\ln 2\, r^2/d^2}\, e^{-c r^2} = \exp\!\left(-4\ln 2\,\frac{r^2 (1+\zeta)}{d^2}\right), \qquad \zeta = \frac{c\,d^2}{4\ln 2},$$

> [!tip] In plain words
> Two bells multiplied: the chance of being excited, and the chance of escaping the doughnut that switches molecules off. The product is again a bell, but narrower. $\zeta$ says how strong the doughnut is: with $\zeta = 3$, the spot is half as wide.

so $\mathrm{FWHM}_\text{eff} = d/\sqrt{1 + \zeta}$. For a doughnut that peaks at $I_\text{max}$ on a ring of radius $d$, $\zeta = \frac{e}{4\ln 2}\,I_\text{max}/I_\text{sat} \approx 0.98\,I_\text{max}/I_\text{sat}$. Resolution has no floor in principle, but improves only as the square root of the depletion intensity. The full doughnut, not just its quadratic centre, gives nearly the same widths:

```python
import math


def fwhm(profile_fn, hi: float = 400.0) -> float:
    """FWHM of a radial profile with maximum 1 at r = 0, by bisection."""
    lo = 0.0
    for _ in range(60):
        mid = (lo + hi) / 2
        lo, hi = (mid, hi) if profile_fn(mid) > 0.5 else (lo, mid)
    return 2 * lo


D_NM = 250.0                                   # FWHM of the confocal excitation spot (illustrative)


def excitation(r: float) -> float:
    return math.exp(-4 * math.log(2) * r ** 2 / D_NM ** 2)


def doughnut(r: float, r_ring: float = D_NM) -> float:
    """STED intensity in units of its maximum: zero at the centre, peak 1 on a ring of radius r_ring."""
    u = (r / r_ring) ** 2
    return math.e * u * math.exp(-u)


def effective(r: float, saturation: float) -> float:
    """Fluorescence left after depletion: excitation x exp(-I_STED / I_sat)."""
    return excitation(r) * math.exp(-saturation * doughnut(r))


zeta_factor = math.e / (4 * math.log(2))       # curvature of the doughnut at its zero, in this model
for sat in (0, 3, 10, 30, 100, 300):
    print(f"I_max/I_sat = {sat:>3}   FWHM {fwhm(lambda r: effective(r, sat)):6.1f} nm   "
          f"d/sqrt(1+zeta) {D_NM / math.sqrt(1 + zeta_factor * sat):6.1f} nm")
```

```text
I_max/I_sat =   0   FWHM  250.0 nm   d/sqrt(1+zeta)  250.0 nm
I_max/I_sat =   3   FWHM  129.1 nm   d/sqrt(1+zeta)  125.9 nm
I_max/I_sat =  10   FWHM   76.9 nm   d/sqrt(1+zeta)   76.1 nm
I_max/I_sat =  30   FWHM   45.5 nm   d/sqrt(1+zeta)   45.3 nm
I_max/I_sat = 100   FWHM   25.2 nm   d/sqrt(1+zeta)   25.1 nm
I_max/I_sat = 300   FWHM   14.6 nm   d/sqrt(1+zeta)   14.6 nm
```

![[sted-effective-psf.svg]]

### PALM and STORM: one molecule at a time (L2)

Single-molecule localization microscopy (SMLM) builds the image from many frames, each showing only a sparse subset of the labels.

1. **Switchable labels.** PALM (photoactivated localization microscopy) uses photoactivatable fluorescent proteins.[^betzig] STORM (stochastic optical reconstruction microscopy) uses a photoswitchable dye pair: red light excites Cy5 and also switches it to a stable dark state; green light switches it back, at a rate that depends on a nearby Cy3. Such a switch can be cycled hundreds of times before it bleaches.[^rust]
2. **Sparse activation.** A weak activation pulse switches on a few molecules at random, far enough apart that their spots rarely overlap (Exercise 3).
3. **Localize, switch off, repeat.** Each isolated spot is fitted to find its centre; the molecules are then bleached or switched off and a new subset is activated. In the first PALM paper, numerous sparse subsets were activated, localized to about 2 to 25 nm, and bleached; all positions were then assembled into one super-resolution image.[^betzig] In the first STORM paper, DNA-bound switches were localized with a standard deviation of about 8 nm.[^rust]

### Localization precision improves as $1/\sqrt{N}$ (L2)

Fitting the centre of an isolated spot localizes a fluorescent particle about an order of magnitude more precisely than the microscope's resolution.[^thompson] The reason is statistical. Model each of the $N$ detected photons as landing at $x_i = x_0 + \varepsilon_i$, where $x_0$ is the molecule's true position and the $\varepsilon_i$ are independent with mean 0 and standard deviation $s$, the width of the PSF. The centroid $\bar x = \frac{1}{N}\sum_i x_i$ is unbiased and

$$\operatorname{Var}(\bar x) = \frac{s^2}{N}, \qquad \sigma_\text{loc} = \frac{s}{\sqrt N}.$$

> [!tip] In plain words
> Each photon gives a rough position, off by about $s$. In the average of $N$ photons, errors to the left and to the right partly cancel, leaving $s$ divided by the square root of $N$. With 100 nm and 400 photons: 5 nm.

A spot 200 nm wide is located to within a few nanometres with a few thousand photons. Ten times better precision costs a hundred times more photons, the same square-root law as [[Shot Noise]].

```python
import random
import statistics

random.seed(1)
S_NM = 100.0          # standard deviation of the Gaussian PSF in nm (illustrative)


def localize(true_x: float, n_photons: int, s: float = S_NM) -> float:
    """Draw n photon positions around true_x and return their centroid (1D for clarity)."""
    return statistics.fmean(random.gauss(true_x, s) for _ in range(n_photons))


for n in (10, 100, 1000, 10000):
    estimates = [localize(0.0, n) for _ in range(1000)]
    print(f"N = {n:>5}   SD of estimates {statistics.stdev(estimates):6.2f} nm   s/sqrt(N) {S_NM / math.sqrt(n):6.2f} nm")


def gaussian(x: float, centre: float, s: float = S_NM) -> float:
    return math.exp(-(x - centre) ** 2 / (2 * s ** 2))


# two emitters 50 nm apart, seen together: one peak or two?
xs = range(-300, 301, 5)
profile = [gaussian(x, -25) + gaussian(x, 25) for x in xs]
peaks = [x for x, left, mid, right in zip(xs[1:-1], profile, profile[1:], profile[2:]) if mid > left and mid >= right]
print("peaks when both emit together:", peaks)
# seen one at a time, 1000 photons each
print("separate localizations:", round(localize(-25, 1000), 1), round(localize(25, 1000), 1))
```

```text
N =    10   SD of estimates  31.85 nm   s/sqrt(N)  31.62 nm
N =   100   SD of estimates  10.39 nm   s/sqrt(N)  10.00 nm
N =  1000   SD of estimates   3.12 nm   s/sqrt(N)   3.16 nm
N = 10000   SD of estimates   1.01 nm   s/sqrt(N)   1.00 nm
peaks when both emit together: [0]
separate localizations: -31.5 24.6
```

Emitting together, two molecules 50 nm apart give a single peak at their midpoint. Emitting in turn, each is localized within about two standard deviations (2 × 3.2 nm) of its true position, ±25 nm: they are resolved.

## Protocol overview

```mermaid
flowchart TD
  A["label the target: switchable fluorescent protein or dye pair (SMLM), or a STED-compatible dye"] --> B{"strategy"}
  B -->|"STED"| C["scan excitation spot + doughnut depletion beam"]
  C --> D["image with pixels smaller than the narrowed spot"]
  B -->|"PALM / STORM"| E["activate a sparse subset, record a frame, switch off or bleach"]
  E -->|"repeat many frames"| E
  E --> H["detect spots and fit each centre"]
  H --> I["filter, correct drift, merge repeats"]
  I --> J["localization table, rendered image, cluster analysis"]
```

## Data produced

- **STED**: images like a confocal microscope's, with finer pixels to sample the narrower spot.
- **SMLM raw data**: a long series of camera frames. With illustrative numbers, 20,000 frames of 256 × 256 pixels at 16 bits make 2.4 GiB per acquisition.
- **SMLM localization table**: one row per localized spot, usually far smaller than the raw frames. Toy rows (invented):

```text
frame   x_nm      y_nm      photons  background  sigma_nm  precision_nm
  12    10412.3   5520.8     1450       12        118        3.9
  12    11890.1   7031.4      620       11        125        7.2
  13    10414.9   5518.2     1210       12        121        4.6
```

- **Error profile**: localization error (precision per row); the same molecule localized in several frames (rows 1 and 3 above are likely one molecule), which inflates counts and creates false clusters; stage drift over minutes of acquisition; labels that are missed or never activated; the offset between a label and its target.

## Analysis

1. **Detect and fit.** Find local maxima above background in each frame; fit a PSF model (often a 2D Gaussian) to each spot by least squares or maximum likelihood ([[Nonlinear Least Squares]], [[Maximum Likelihood Estimation]]); keep spots with plausible width and photon count.
2. **Correct drift.** Track fiducial markers, or align localizations from successive time windows by cross-[[Correlation]].
3. **Merge repeats.** Group localizations close in space and in consecutive frames into one molecule.
4. **Render.** Draw each localization as a Gaussian with its own precision as width, or histogram positions on a fine grid.
5. **Quantify.** Cluster detection ([[Clustering]]), local density ([[Kernel Density Estimation]]), distances between molecules of two colours. Compare with a random (Poisson) arrangement of the same density before calling anything a cluster.

## Advanced (L3)

### Pixels and background: the Thompson formula

Thompson, Larson and Webb gave the localization error of a least-squares Gaussian fit in a pixelated image with background:[^thompson]

$$\sigma_\text{loc}^2 = \frac{s^2 + a^2/12}{N} + \frac{8\pi s^4 b^2}{a^2 N^2},$$

where $s$ is the standard deviation of the PSF, $a$ the pixel size (in the specimen), $N$ the number of photons and $b$ the standard deviation of the background per pixel, in photons. The first term is the $1/\sqrt N$ law, with $a^2/12$ added because a uniform position within a pixel has variance $a^2/12$. The second, from background, falls as $1/N^2$ and dominates for dim molecules.

> [!tip] In plain words
> Two squared errors added. The first is the spread of the photons, slightly widened by the pixel size; doubling the photons halves it. The second comes from the background; doubling the photons divides it by four, so it matters most when photons are few.

```python
def thompson_sigma(n: float, s: float = 100.0, a: float = 100.0, b: float = 0.0) -> float:
    """Localization precision (nm) of a 2D Gaussian fit, Thompson et al. 2002 eq.:
    var = (s^2 + a^2/12)/N + 8 pi s^4 b^2 / (a^2 N^2)."""
    return math.sqrt((s ** 2 + a ** 2 / 12) / n + 8 * math.pi * s ** 4 * b ** 2 / (a ** 2 * n ** 2))


for n in (100, 1000, 10000):
    print(n, [round(thompson_sigma(n, b=b), 1) for b in (0, 2, 5, 10)])
```

```text
100 [10.4, 14.5, 27.1, 51.2]
1000 [3.3, 3.4, 4.1, 6.0]
10000 [1.0, 1.0, 1.1, 1.2]
```

At 100 photons, a background of 10 photons per pixel degrades precision fivefold; at 10,000 photons it hardly matters.

### Precision is not resolution

A map of perfectly localized molecules still shows a structure only if enough of it is labelled. By the sampling theorem, a feature of size $D$ needs labels spaced at most $D/2$: in 2D a density of at least $(2/D)^2$, that is $(1000/10)^2 = 10^4$ localizations per µm² for 20 nm features. Unmerged repeats of the same molecule inflate this density without sampling the structure any better. The size of the label, missing labels and residual drift add to the localization error. Reported resolution should therefore combine precision with labelling density, not quote the best precision alone.

### The STED trade-off

From $\mathrm{FWHM} = d/\sqrt{1+\zeta}$, a fivefold gain needs $\zeta = 24$ and a tenfold gain $\zeta = 99$. The predicted 35 nm from a 250 nm spot corresponds to $\zeta \approx 50$. Every gain in resolution is paid in depletion light delivered to the sample, and finer pixels mean fewer photons per pixel ([[Shot Noise]]).

## Frontier (M1)

### Localization as estimation

In the idealized model above, with photon positions drawn independently from $\mathcal N(x_0, s^2)$ ([[Normal Distribution]]), the centroid is the maximum-likelihood estimate and the [[Fisher Information]] is $N/s^2$: the Cramér-Rao bound $s^2/N$ is reached, so $s/\sqrt N$ is the best any unbiased estimator can do with $N$ photons (Exercise 5).

Real data are pixel counts. With expected count $\mu_k(\theta) = N\,\mathrm{PSF}_k(x_0, y_0) + b_k$ in pixel $k$ and Poisson noise, the log-likelihood is

$$\ell(\theta) = \sum_k \left[n_k \log \mu_k(\theta) - \mu_k(\theta) - \log n_k!\right],$$

maximized numerically over $\theta = (x_0, y_0, N, b)$. Its Fisher information, computed from the same model, gives the attainable precision for a given camera, pixel size and background; least-squares fitting of a Gaussian, the setting of the Thompson formula, ignores the Poisson weighting of the pixels.

> [!tip] In plain words
> Guess a position, a brightness and a background, and compute the count $\mu_k$ that each pixel should then show. Score how well the real count $n_k$ agrees with it, and add the scores of all pixels (Σ). The best guess has the highest total.

## Limitations and biases

> [!warning] Light dose (STED)
> Resolution improves only as the square root of the depletion intensity, so high resolution means intense light on the sample, with more photobleaching and photodamage.

> [!warning] Speed (SMLM)
> One image needs many frames of sparse activation; anything that moves during acquisition is blurred or duplicated.

> [!warning] False clusters
> One molecule that blinks several times gives several nearby localizations, which look like a cluster of molecules. Merge repeats and compare with a random arrangement before interpreting nanoscale clustering.

## History and variants

| Year | Event |
|---|---|
| 1994 | Hell and Wichmann propose STED and predict about 35 nm far-field resolution[^hell] |
| 2000 | STED microscopy developed by Hell[^nobel] |
| 2002 | Thompson, Larson and Webb analyse single-particle localization precision[^thompson] |
| 2006 | PALM with photoactivatable fluorescent proteins[^betzig]; STORM with photoswitchable dye pairs[^rust] |
| 2014 | Nobel Prize in Chemistry to Betzig, Hell and Moerner; single-molecule microscopy was developed separately by Betzig and Moerner[^nobel] |

## Exercises

> [!question] Exercise 1 (L2)
> The PSF of a microscope has a standard deviation $s = 100$ nm. How many photons are needed to localize a molecule with a precision of 10 nm? Of 1 nm? Ignore pixels and background.

> [!success]- Solution
> $\sigma = s/\sqrt N$ gives $N = (s/\sigma)^2$: 100 photons for 10 nm, 10,000 for 1 nm. Tenfold precision costs a hundredfold photons, which is why bright, photostable labels matter as much as optics.

> [!question] Exercise 2 (L2)
> A confocal spot has a FWHM of 250 nm. With $\mathrm{FWHM} = d/\sqrt{1+\zeta}$, what $\zeta$ gives 50 nm? Which $\zeta$ corresponds to the 35 nm predicted in 1994?

> [!success]- Solution
> $1 + \zeta = (250/50)^2 = 25$, so $\zeta = 24$. For 35 nm, $1 + \zeta = (250/35)^2 = 51$, so $\zeta \approx 50$: the depletion beam must reach about 50 times the saturation intensity near the ring (in this model, $I_\text{max}/I_\text{sat} \approx 51$).

> [!question] Exercise 3 (L2)
> Active molecules are scattered at random (a Poisson process, [[Poisson Process]]) with density $\rho$ per µm². A molecule is usable if no other active molecule lies within 0.25 µm of it. What fraction is usable for $\rho$ = 0.5, 1, 5 and 20 µm⁻²? Why must activation be sparse?

> [!success]- Solution
> The number of neighbours within radius $R$ is Poisson with mean $\rho\pi R^2$, so the isolated fraction is $e^{-\rho\pi R^2}$.
> ```python
> import math
> for density in (0.5, 1, 5, 20):
>     print(f"{density:>4} active per um^2: isolated fraction {math.exp(-density * math.pi * 0.25 ** 2):.3f}")
> #  0.5 active per um^2: isolated fraction 0.906
> #    1 active per um^2: isolated fraction 0.822
> #    5 active per um^2: isolated fraction 0.375
> #   20 active per um^2: isolated fraction 0.020
> ```
> Two overlapping spots fitted as one give a position between the two molecules: a wrong localization, not a noisy one. Sparse activation keeps most spots isolated, at the price of more frames.

> [!question] Exercise 4 (L3, Python)
> With the Thompson formula ($s = a = 100$ nm), find the photon number at which the background term equals the shot-noise term, for $b$ = 2, 5 and 10 photons per pixel.

> [!success]- Solution
> Setting $\frac{8\pi s^4 b^2}{a^2 N^2} = \frac{s^2 + a^2/12}{N}$ gives $N = \frac{8\pi s^4 b^2}{a^2 (s^2 + a^2/12)}$.
> ```python
> for b in (2, 5, 10):
>     n_eq = 8 * math.pi * 100 ** 4 * b ** 2 / (100 ** 2 * (100 ** 2 + 100 ** 2 / 12))
>     print(f"b = {b:>2}: background term = shot term at N = {n_eq:.0f}")
> # b =  2: background term = shot term at N = 93
> # b =  5: background term = shot term at N = 580
> # b = 10: background term = shot term at N = 2320
> ```
> Below these counts background dominates the error. The crossover grows as $b^2$: halving the background (better sectioning, TIRF illumination, less autofluorescence) lowers it fourfold.

> [!question] Exercise 5 (M1)
> Show that the centroid is the maximum-likelihood estimator of $x_0$ for $N$ independent $\mathcal N(x_0, s^2)$ photon positions, compute the Fisher information, and conclude that no unbiased estimator beats $s/\sqrt N$. What breaks this argument in a real camera image?

> [!success]- Solution
> $\ell(x_0) = -\sum_i (x_i - x_0)^2/(2s^2) + c$; $\ell'(x_0) = \sum_i (x_i - x_0)/s^2 = 0$ gives $\hat x_0 = \bar x$. $\ell''(x_0) = -N/s^2$, so $\mathcal I = N/s^2$ and the Cramér-Rao bound is $s^2/N$, attained by $\bar x$ (variance $s^2/N$). In a camera image the positions are binned into pixels, background adds photons that carry no information on $x_0$, $N$ itself is random, and the detector adds its own noise: the information per photon drops, so the attainable precision is worse than $s/\sqrt N$ (Thompson's pixel and background terms describe part of this loss).

## Mastery checklist

- [ ] 1 Recognized: I can name STED, PALM and STORM and say what each switches.
- [ ] 2 Understood: I can explain why sparse switching or a depletion doughnut circumvents the diffraction limit, and derive $s/\sqrt N$.
- [ ] 3 Practiced: I can simulate localization, compute the STED square-root law and the Thompson formula, and size photon and labelling requirements.
- [ ] 4 Applied: I analysed a real localization table (drift, merging, clustering against a random baseline) and reported precision and labelling density.
- [ ] 5 Explained: I can teach the estimation theory of localization, the light-dose trade-off of STED, and the artifacts that create false nanoscale clusters.

## References

[^nobel]: [[NobelPrize.org]], press release of the Nobel Prize in Chemistry 2014 (laureates and motivation; the presumed limit of half the wavelength of light; fluorescent molecules used to circumvent it; STED developed by Hell in 2000; single-molecule microscopy developed separately by Betzig and Moerner).
[^hell]: [[Hell 1994 - Breaking the Diffraction Resolution Limit by Stimulated Emission]], Hell SW, Wichmann J, *Optics Letters* 19(11):780-782.
[^betzig]: [[Betzig 2006 - Imaging Intracellular Fluorescent Proteins at Nanometer Resolution]], Betzig E et al., *Science* 313:1642-1645.
[^rust]: [[Rust 2006 - Sub-Diffraction-Limit Imaging by Stochastic Optical Reconstruction Microscopy]], Rust MJ, Bates M, Zhuang X, *Nature Methods* 3(10):793.
[^thompson]: [[Thompson 2002 - Precise Nanometer Localization Analysis for Individual Fluorescent Probes]], Thompson RE, Larson DR, Webb WW, *Biophysical Journal* 82(5):2775-2783.
