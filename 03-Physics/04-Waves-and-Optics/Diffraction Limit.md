---
aliases:
  - Abbe Limit
  - Abbe Diffraction Limit
  - Resolution Limit
  - Point-Spread Function
  - PSF
  - Limite de diffraction
tags:
  - type/concept
  - domain/physics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Diffraction]]"
  - "[[Lens]]"
  - "[[Interference]]"
  - "[[Microscopy]]"
related:
  - "[[Fluorescence Microscopy]]"
  - "[[Confocal Microscopy]]"
  - "[[Super-Resolution Microscopy]]"
  - "[[Shot Noise]]"
  - "[[Fast Fourier Transform]]"
  - "[[Spatial Transcriptomics]]"
projects: []
sources:
  - "[[University Physics (OpenStax)]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Abbe 1873 - Contributions to the Theory of the Microscope and of Microscopic Perception]]"
  - "[[NobelPrize.org]]"
  - "[[Biology 2e (OpenStax)]]"
  - "[[Physical Biology of the Cell (Phillips)]]"
  - "[[FPbase]]"
---

# Diffraction Limit

> [!abstract]
> An objective collects only a cone of the light diffracted by the specimen, so it images every point as a blurred spot, the point-spread function, and cannot separate details closer than about $\lambda/(2\,\mathrm{NA})$, roughly 200 nm for visible light: organelles are resolved, single proteins are not.

## Definition

The **diffraction limit** is the smallest separation that a lens-based optical system can resolve, set by the wavelength $\lambda$ and the numerical aperture $\mathrm{NA} = n\sin\alpha$ of the objective ($n$ the refractive index in front of it, $\alpha$ the half-angle of the cone of light it collects).[^alberts-mic] It has two classic forms:

- **Abbe**: a periodic structure of period $p$ is imaged only if the objective collects at least one of its first diffraction orders, which requires $p \ge \lambda/(2\,\mathrm{NA})$ with oblique or incoherent illumination.[^abbe]
- **Rayleigh**: two point sources are just resolved when the centre of the image of one falls on the first dark ring of the other, at $d = 0.61\,\lambda/\mathrm{NA}$.[^up45][^alberts-mic]

The **point-spread function** (PSF) is the image of a single point source. The image of any self-luminous (incoherent) object, such as a fluorescent cell, is the sum of one PSF per point, weighted by its brightness.

## Why it matters

- **It decides what an image can say.** With the best oil objectives the limit is about 0.2 µm:[^alberts-mic] two labelled molecules closer than that appear as one spot, so overlapping colours in a two-channel image mean "within about 200 nm", not "bound to each other" ([[Fluorescence Microscopy]]; molecular proximity needs [[Förster Resonance Energy Transfer]]).
- **The PSF is the forward model of image analysis.** Spot detection in single-molecule RNA imaging and [[Spatial Transcriptomics]], deconvolution, and the localization step of [[Super-Resolution Microscopy]] all fit or invert the PSF.
- **It sets the pixel size and the data volume.** Sampling finer than the optics resolve adds bytes, not detail ([[Lens]], Exercise 3 there; L3 below).
- **It explains why super-resolution won a Nobel Prize.** Optical microscopy was long held to be limited to half the wavelength of light; fluorescence-based methods circumvent that limit (2014 Nobel Prize in Chemistry).[^nobel]

## Core (L2)

### The point-spread function

A fluorescent molecule much smaller than the wavelength is a point source. The objective is a circular aperture, so its image is the Airy pattern of [[Diffraction]]: a bright disk with faint rings.[^up45] In specimen coordinates, at distance $r$ from the image of the point,

$$\mathrm{PSF}(r) = I_0\left[\frac{2J_1(v)}{v}\right]^2, \qquad v = \frac{2\pi\,\mathrm{NA}\,r}{\lambda},$$

with $J_1$ the Bessel function of order 1. **Derivation.** In the Fraunhofer regime the field in the focal plane is the two-dimensional Fourier transform of the field across the pupil ([[Diffraction#Advanced (L3)]]). The objective passes the directions up to $n\sin\alpha$, i.e. spatial frequencies up to $\mathrm{NA}/\lambda$ cycles per unit length in the specimen: the pupil is a disk of radius $\mathrm{NA}/\lambda$ in frequency space. For a disk of radius $a$, the angular integral gives $J_0$ and, with $q = 2\pi r$, $\int_0^a J_0(q\rho)\,\rho\,d\rho = aJ_1(qa)/q$, so the amplitude is proportional to $2J_1(v)/v$ with $v = qa = 2\pi a r$, here $a = \mathrm{NA}/\lambda$. The intensity is its square.

> [!tip] In plain words
> The image of a single bright point. $v$ is the distance from the center, in units set by the microscope, and $J_1$ is a ripple that fades with distance, which draws the rings. A larger NA or a shorter wavelength shrinks the whole pattern.

Three numbers describe the PSF (computed below): its first zero at $r = 0.61\,\lambda/\mathrm{NA}$, its full width at half maximum $\mathrm{FWHM} = 0.51\,\lambda/\mathrm{NA}$, and the fraction of the light inside the first dark ring, 83.8 %.

**Why 1.22 becomes 0.61.** For a lens of diameter $D$ and focal length $f$, the first dark ring lies at the angle $1.22\,\lambda/D$,[^up45] i.e. at radius $1.22\,\lambda f/D$ in the focal plane. The half-angle of the cone satisfies $\sin\alpha \approx (D/2)/f$, so the radius is $0.61\,\lambda/\sin\alpha$. In a medium of index $n$ the wavelength is $\lambda/n$, which gives $0.61\,\lambda/(n\sin\alpha) = 0.61\,\lambda/\mathrm{NA}$: the factor 2 between 1.22 and 0.61 is the diameter turned into a radius.

### Abbe: imaging needs the diffracted orders

Abbe explained the limit with a grating as specimen: the image is formed by the interference of the diffraction orders that the objective collects.[^abbe] A grating of period $p$ lit along the axis sends order $m$ at $n\sin\theta_m = m\lambda/p$ ([[Diffraction#Diffraction grating]]). The 0th order alone carries no information about the stripes: it gives a uniform field. The stripes appear only if a first order also enters the cone, $\lambda/p \le \mathrm{NA}$:

![[abbe-diffraction-orders.svg]]

- **On-axis illumination**: $p_{\min} = \lambda/\mathrm{NA}$.
- **Oblique illumination** through a condenser of aperture $\mathrm{NA}_c$: the 0th order enters at one edge of the cone and the $-1$st can enter at the other, so $p_{\min} = \lambda/(\mathrm{NA} + \mathrm{NA}_c)$, which becomes $\lambda/(2\,\mathrm{NA})$ when the condenser fills the objective's aperture.
- **Fluorescence**: each molecule emits independently in all directions, which plays the role of illumination from every direction, and the same cutoff $\lambda/(2\,\mathrm{NA})$ applies (L3: the transfer function).

### Abbe, FWHM and Rayleigh are three criteria for one blur

| Criterion | Distance | At $\lambda$ = 510 nm, NA 1.4 |
|---|---|---|
| Abbe: finest period transmitted | $0.50\,\lambda/\mathrm{NA}$ | 182 nm |
| FWHM of the PSF | $0.51\,\lambda/\mathrm{NA}$ | 187 nm |
| Rayleigh: centre on first zero | $0.61\,\lambda/\mathrm{NA}$ | 222 nm |

(510 nm is near the 507 nm emission maximum of EGFP.[^fpbase]) The three differ by convention, not by physics; all scale as $\lambda/\mathrm{NA}$. With visible light (0.4 to 0.7 µm)[^alberts-mic] and NA 1.4, Abbe's limit runs from 143 to 250 nm: "about 200 nm", or about half the wavelength, the presumed limit that super-resolution methods later circumvented.[^nobel] Only two knobs move it in a conventional microscope: a shorter wavelength or a larger NA, and NA is capped by the refractive index of the immersion medium (oil: about 1.4).[^alberts-mic]

### Bio: organelles are resolved, single proteins are not

| Structure | Size | Compared with 0.2 µm |
|---|---|---|
| Mitochondrion | 0.5 to 1 µm in diameter[^alberts14] | resolved: shape and position visible |
| Microtubule | 25 nm in diameter[^alberts-cyto] | detected as a line one PSF wide; its width is not resolved |
| Plasma membrane | 5 to 10 nm thick[^os51] | seen only as a boundary |
| Single protein | a few nanometres[^pboc] | a diffraction-limited spot |

**Detecting is not resolving.** A single GFP molecule or a single microtubule can be bright enough to see, but its image has the size of the PSF, not of the object. Objects up to a few tens of nanometres all give the same 185 nm spot at NA 1.4 (Exercise 5).

## Advanced (L3)

### Axial resolution: the PSF is elongated

The 3D PSF is stretched along the optical axis. On the axis the field is a sum over the directions $\theta \le \alpha$ of the cone with phases $knz\cos\theta$ ($k = 2\pi/\lambda$); with equal weights over $\cos\theta$, $\int_{\cos\alpha}^{1} e^{iknzu}\,du$ is a sinc whose first zero is at

$$z_0 = \frac{\lambda}{n(1 - \cos\alpha)} \;\approx\; \frac{2n\lambda}{\mathrm{NA}^2} \quad (\text{small } \alpha, 1 - \cos\alpha \approx \sin^2\alpha/2).$$

> [!tip] In plain words
> The distance to move along the axis before the center of the spot turns dark. The wider the cone of light collected, the shorter this distance. In the short form NA is squared, so doubling NA divides the length by four.

The equal weighting is a scalar estimate (real objectives weight directions differently and light is a vector wave), but the scaling is the point: lateral resolution goes as $1/\mathrm{NA}$, axial as $1/\mathrm{NA}^2$. For NA 1.4 in oil the axial zero is at 0.54 µm against 0.22 µm laterally; for NA 0.75 in air, 1.51 µm against 0.41 µm (computed below). A widefield image of a cell several micrometres thick therefore mixes in-focus and blurred out-of-focus light, which [[Confocal Microscopy]] removes.

### The optical transfer function

Imaging an incoherent object is a convolution, $g = o * \mathrm{PSF}$, so by the convolution theorem each spatial frequency $f$ of the object is multiplied by $\mathrm{OTF}(f)$, the Fourier transform of the PSF ([[Fast Fourier Transform]]). For a circular pupil the OTF is the overlap area of two pupils shifted by $f$, normalized:

$$\mathrm{OTF}(s) = \frac{2}{\pi}\left[\arccos s - s\sqrt{1 - s^2}\right], \qquad s = \frac{f}{f_c}, \quad f_c = \frac{2\,\mathrm{NA}}{\lambda},$$

and zero for $s \ge 1$. The cutoff period $1/f_c = \lambda/(2\,\mathrm{NA})$ is exactly Abbe's limit. Below the cutoff the contrast falls gradually: at NA 1.4 and 510 nm a 400 nm period keeps 44 % of its contrast, 250 nm keeps 16 %, 200 nm 3 %, and 180 nm none (computed below). Whatever falls above $f_c$ is not blurred but **absent** from the data, which is why deconvolution can sharpen an image yet cannot exceed the limit, and why [[Super-Resolution Microscopy]] has to change the physics of emission instead.

> [!tip] In plain words
> The share of contrast kept for a striped pattern: 1 for very wide stripes, 0 once the stripes are as fine as the limit or finer. $s$ says how close the pattern is to that limit. At $s = 0.5$, about 39 % of the contrast is left.

### Sampling the PSF

A camera samples the image on a pixel grid. Since the image contains no frequency above $f_c$, the sampling theorem asks for at least two pixels per cutoff period: pixel size at the specimen $\le \lambda/(4\,\mathrm{NA})$, 91 nm at NA 1.4 and 510 nm. Coarser pixels alias, finer ones only enlarge the data. Fitting a PSF model to an isolated, well-sampled spot locates its centre far more precisely than its width; how precisely depends on the number of photons collected ([[Shot Noise]], [[Super-Resolution Microscopy]]).

## Mathematical representation

- $\mathrm{NA} = n\sin\alpha$; PSF $= [2J_1(v)/v]^2$ with $v = 2\pi\,\mathrm{NA}\,r/\lambda$; first zero $v_0 = 3.8317$, $r_0 = 0.61\,\lambda/\mathrm{NA}$; $\mathrm{FWHM} = 0.51\,\lambda/\mathrm{NA}$; encircled energy $1 - J_0(v)^2 - J_1(v)^2$.
- Abbe: orders $n\sin\theta_m = m\lambda/p$; $p_{\min} = \lambda/(\mathrm{NA} + \mathrm{NA}_c)$, $= \lambda/(2\,\mathrm{NA})$ for $\mathrm{NA}_c = \mathrm{NA}$ or fluorescence.
- Image $g(\mathbf r) = \int o(\mathbf r')\,\mathrm{PSF}(\mathbf r - \mathbf r')\,d\mathbf r'$; $\hat g = \hat o \cdot \mathrm{OTF}$; $\mathrm{OTF}(f) = 0$ for $f \ge f_c = 2\,\mathrm{NA}/\lambda$.
- Axial zero $z_0 = \lambda/[n(1 - \cos\alpha)] \approx 2n\lambda/\mathrm{NA}^2$; Nyquist pixel $\le \lambda/(4\,\mathrm{NA})$.

## Computational representation

The Bessel functions come from Bessel's integral $J_n(x) = \frac1\pi\int_0^\pi\cos(n\tau - x\sin\tau)\,d\tau$, evaluated with the midpoint rule; zeros and half-maxima are found by bisection. Lengths are in µm except where stated.

```python
import math


def bessel_j(n: int, x: float, steps: int = 2000) -> float:
    """J_n(x) from Bessel's integral (1/pi) * int_0^pi cos(n t - x sin t) dt (midpoint rule)."""
    h = math.pi / steps
    return sum(math.cos(n * (k + 0.5) * h - x * math.sin((k + 0.5) * h)) for k in range(steps)) * h / math.pi


def psf(v: float) -> float:
    """Normalized Airy PSF [2 J1(v) / v]^2, with v = 2 pi NA r / wavelength."""
    return 1.0 if v == 0 else (2 * bessel_j(1, v) / v) ** 2


def bisect(f, lo: float, hi: float, tol: float = 1e-10) -> float:
    while hi - lo > tol:
        mid = (lo + hi) / 2
        lo, hi = (mid, hi) if f(lo) * f(mid) > 0 else (lo, mid)
    return (lo + hi) / 2


v0 = bisect(lambda v: bessel_j(1, v), 3.0, 4.5)              # first dark ring
fwhm = 2 * bisect(lambda v: psf(v) - 0.5, 1.0, 2.5) / (2 * math.pi)
ee = 1 - bessel_j(0, v0) ** 2 - bessel_j(1, v0) ** 2         # encircled energy 1 - J0^2 - J1^2
print(f"first zero v0 = {v0:.4f} -> r = {v0 / (2 * math.pi):.4f} lambda/NA")
print(f"FWHM = {fwhm:.4f} lambda/NA; energy inside the first dark ring = {ee:.3f}")

lam = 0.510                                                   # emission wavelength, um (example)
print("NA     Abbe   FWHM  Rayleigh (um)")
for na in (0.25, 0.75, 1.2, 1.4):
    print(f"{na:<5} {lam / (2 * na):6.3f} {fwhm * lam / na:6.3f} {0.61 * lam / na:6.3f}")


def axial_zero(lam: float, na: float, n: float) -> tuple[float, float]:
    """First axial zero (um): scalar estimate lambda / (n (1 - cos a)) and paraxial 2 n lambda / NA^2."""
    cos_a = math.sqrt(1 - (na / n) ** 2)
    return lam / (n * (1 - cos_a)), 2 * n * lam / na ** 2


for na, n in ((0.75, 1.0), (1.2, 1.333), (1.4, 1.515)):
    z, zp = axial_zero(lam, na, n)
    print(f"NA {na} n {n}: axial zero {z:.2f} um (paraxial {zp:.2f}), lateral {0.61 * lam / na:.2f} um")


def otf(f: float, fc: float) -> float:
    """Incoherent OTF of a circular pupil: overlap area of two pupils, zero above fc = 2 NA / lambda."""
    s = f / fc
    return 0.0 if s >= 1 else (2 / math.pi) * (math.acos(s) - s * math.sqrt(1 - s * s))


fc = 2 * 1.4 / 510                                             # cycles per nm, NA 1.4
print(f"cutoff period {1 / fc:.0f} nm; Nyquist pixel {1 / (2 * fc):.0f} nm")
print("grating contrast:", {p: round(otf(1 / p, fc), 3) for p in (1000, 400, 300, 250, 200, 180)})
```

```text
first zero v0 = 3.8317 -> r = 0.6098 lambda/NA
FWHM = 0.5145 lambda/NA; energy inside the first dark ring = 0.838
NA     Abbe   FWHM  Rayleigh (um)
0.25   1.020  1.050  1.244
0.75   0.340  0.350  0.415
1.2    0.213  0.219  0.259
1.4    0.182  0.187  0.222
NA 0.75 n 1.0: axial zero 1.51 um (paraxial 1.81), lateral 0.41 um
NA 1.2 n 1.333: axial zero 0.68 um (paraxial 0.94), lateral 0.26 um
NA 1.4 n 1.515: axial zero 0.54 um (paraxial 0.79), lateral 0.22 um
cutoff period 182 nm; Nyquist pixel 91 nm
grating contrast: {1000: 0.769, 400: 0.441, 300: 0.278, 250: 0.163, 200: 0.032, 180: 0.0}
```

At high NA the paraxial formula overestimates the axial extent by about 45 %: use it for scaling, not for numbers. In image-analysis code the PSF is stored as an array (2D or 3D) sampled at the pixel size, measured from sub-resolution fluorescent beads or computed from a model like the one above.

## Worked example

> [!example] Planning a GFP image of mitochondria (example values)
> EGFP fusion to a mitochondrial protein, emission near 510 nm,[^fpbase] objective 100× NA 1.4 oil ($n$ = 1.515), camera pixels 6.5 µm.
> 1. **Lateral resolution.** Abbe $0.510/2.8 = 0.182$ µm; Rayleigh $0.61 \times 0.510/1.4 = 0.222$ µm. Mitochondria 0.5 to 1 µm across[^alberts14] are resolved: their shape and the gaps between them are real.
> 2. **What is not resolved.** Two complexes 50 nm apart on the inner membrane give a single 185 nm spot; the membranes of one mitochondrion merge into one outline.
> 3. **Axial.** About 0.5 µm (scalar estimate) against 0.2 µm laterally: a mitochondrion above another one in $z$ can blur into it in a single widefield image.
> 4. **Sampling.** Nyquist asks for pixels $\le 0.510/(4 \times 1.4) = 91$ nm at the specimen; $6.5\ \text{µm}/100 = 65$ nm satisfies it, while a 40× objective (163 nm pixels) would undersample even at the same NA.

## Common misconceptions

> [!warning] "Abbe and Rayleigh disagree, so one of them is wrong"
> They answer different questions: the finest period that is transmitted at all ($0.5\,\lambda/\mathrm{NA}$) and a conventional separation at which two points show a visible dip ($0.61\,\lambda/\mathrm{NA}$). Both express one fact: the optics pass no spatial frequency above $2\,\mathrm{NA}/\lambda$.

> [!warning] "The limit is half the wavelength"
> It is $\lambda/(2\,\mathrm{NA})$. With a dry NA 0.5 objective it equals $\lambda$; "half the wavelength" holds for NA near 1, and an oil objective with NA 1.4 does somewhat better, $\lambda/2.8$.

> [!warning] "The spot is 200 nm wide, so the object is 200 nm"
> Any object much smaller than the PSF images as the PSF itself: a 25 nm microtubule and a 5 nm protein give the same width (Exercise 5). Spot width measures the optics, spot brightness measures how many emitters there are.

> [!warning] "Resolution is the same in all three directions"
> Axial resolution scales as $1/\mathrm{NA}^2$ and is 2 to 4 times worse than lateral. A 3D image stack with equal voxel spacing in $x$, $y$ and $z$ wastes planes or undersamples the plane.

## Exercises

> [!question] Exercise 1 (L2)
> Compute Abbe and Rayleigh distances for EGFP (emission 507 nm) with objectives NA 0.75 (air), 1.2 (water) and 1.4 (oil). By what factor does a far-red label emitting at 670 nm (example value) worsen the NA 1.4 numbers?

> [!success]- Solution
> Abbe $\lambda/(2\,\mathrm{NA})$: 338, 211, 181 nm. Rayleigh $0.61\lambda/\mathrm{NA}$: 412, 258, 221 nm. Both scale with $\lambda$: $670/507 = 1.32$, so 239 and 292 nm at NA 1.4. Choosing a redder label costs resolution in proportion to its wavelength.

> [!question] Exercise 2 (L2)
> With a 0.2 µm limit, say whether each is resolved, merely detected, or invisible without a label: (a) two mitochondria 0.8 µm apart; (b) the 25 nm width of one microtubule; (c) two GFP-tagged subunits of one complex, 10 nm apart; (d) two microtubules 150 nm apart in a bundle.

> [!success]- Solution
> (a) Resolved: 0.8 µm is four times the limit. (b) Detected, not resolved: the microtubule appears as a line about one PSF wide. (c) Detected as one spot, twice as bright as one GFP: not resolved. (d) Not resolved with conventional optics: 150 nm is below Abbe's 180 nm, so the two appear as one line; [[Super-Resolution Microscopy]] can separate them.

> [!question] Exercise 3 (L2)
> In transmitted light, an objective of NA 1.4 is used with a condenser closed down to NA 0.5. What is the finest period imaged at 550 nm? Why do microscopists open the condenser for fine detail?

> [!success]- Solution
> $p_{\min} = \lambda/(\mathrm{NA} + \mathrm{NA}_c) = 0.550/1.9 = 0.289$ µm, against $0.550/2.8 = 0.196$ µm with the condenser matched to the objective. Oblique rays let the 0th order enter at one edge of the cone and a first order at the other, doubling the range of periods the objective can capture.

> [!question] Exercise 4 (L3)
> Using the scalar estimate $z_0 = \lambda/[n(1 - \cos\alpha)]$, compare the axial extents at 510 nm of a water objective NA 1.2 and an oil objective NA 1.4, and the ratio axial/lateral for each. Why does the paraxial $2n\lambda/\mathrm{NA}^2$ fail at high NA?

> [!success]- Solution
> NA 1.2 in water: $\sin\alpha = 0.900$, $\cos\alpha = 0.435$, $z_0 = 0.510/(1.333 \times 0.565) = 0.68$ µm; lateral 0.26 µm; ratio 2.6. NA 1.4 in oil: $\sin\alpha = 0.924$, $\cos\alpha = 0.382$, $z_0 = 0.54$ µm, lateral 0.22 µm, ratio 2.5. The paraxial form replaces $1 - \cos\alpha$ by $\sin^2\alpha/2$, valid only for small angles: at $\alpha = 67.5°$ it gives 0.427 instead of 0.618, and overestimates $z_0$ by 45 %.

> [!question] Exercise 5 (L3, Python)
> Model fluorescent disks of diameter 0 (a point), 5, 25, 100, 200, 400 and 800 nm, image them through the NA 1.4 PSF at 510 nm by FFT convolution on a 5 nm grid, and measure the FWHM of each image. From what size does the image start to report the object?

> [!success]- Solution
> ```python
> import numpy as np
> from scipy.special import j1
>
> LAM, NA, PX, N = 510.0, 1.4, 5.0, 512            # nm, objective, pixel (nm), grid size
> y, x = (np.indices((N, N)) - N // 2) * PX
> r = np.hypot(x, y)
> v = 2 * np.pi * NA * r / LAM
> psf = np.where(v == 0, 1.0, (2 * j1(np.where(v == 0, 1, v)) / np.where(v == 0, 1, v)) ** 2)
> otf = np.fft.fft2(np.fft.ifftshift(psf / psf.sum()))
>
>
> def image_fwhm(diameter_nm: float) -> float:
>     """FWHM (nm) along x of the image of a uniform fluorescent disk, by FFT convolution with the PSF."""
>     obj = (r <= diameter_nm / 2).astype(float)
>     if obj.sum() == 0:
>         obj[N // 2, N // 2] = 1.0                  # point object
>     img = np.real(np.fft.ifft2(np.fft.fft2(obj) * otf))
>     line = img[N // 2] / img[N // 2].max()
>     above = np.where(line >= 0.5)[0]
>     return (above[-1] - above[0] + 1) * PX
>
>
> for d in (0, 5, 25, 100, 200, 400, 800):
>     print(f"object {d:4d} nm -> image FWHM {image_fwhm(d):4.0f} nm")
> ```
> ```text
> object    0 nm -> image FWHM  185 nm
> object    5 nm -> image FWHM  185 nm
> object   25 nm -> image FWHM  185 nm
> object  100 nm -> image FWHM  195 nm
> object  200 nm -> image FWHM  215 nm
> object  400 nm -> image FWHM  375 nm
> object  800 nm -> image FWHM  785 nm
> ```
> Up to 25 nm the image is the PSF (185 nm, the $0.51\lambda/\mathrm{NA}$ of the table, to the 5 nm grid). At 100 to 200 nm the width grows only slightly: size is hard to read. From about twice the limit the image width follows the object (slightly below the diameter, because the blurred edge of a uniform disk falls under half maximum inside it). Sizes of sub-resolution objects such as vesicles cannot be read from widths; their brightness or a calibration is needed.

> [!question] Exercise 6 (L3)
> A grating of period 250 nm is imaged at 510 nm with NA 1.4. What fraction of its contrast survives? Image noise is 5 % of the mean signal: can the stripes be detected? Repeat for 190 nm.

> [!success]- Solution
> $f_c = 2.8/510$ nm⁻¹, cutoff period 182 nm. At 250 nm, $s = 182/250 = 0.73$ and $\mathrm{OTF} = 0.163$: a full-contrast grating keeps 16 % modulation, three times the noise, so it is visible. At 190 nm, $s = 0.96$ and $\mathrm{OTF} = (2/\pi)[\arccos s - s\sqrt{1 - s^2}] = 0.010$: 1 %, buried in 5 % noise. Near the cutoff, resolution is limited by noise before the formal limit is reached, which is why photon counts matter ([[Shot Noise]]).

## Mastery checklist

- [ ] 1 Recognized: I can state the Abbe and Rayleigh limits, define NA and the PSF, and give the 200 nm order of magnitude.
- [ ] 2 Understood: I can explain Abbe's diffraction-order argument, why 1.22 becomes 0.61, and why detecting a molecule is not resolving it.
- [ ] 3 Practiced: I can compute lateral and axial limits, the PSF and its FWHM, the OTF contrast of a period and the Nyquist pixel size, by hand and in Python.
- [ ] 4 Applied: I can choose objective, wavelength and pixel size for a real imaging experiment and state what its images can and cannot show.
- [ ] 5 Explained: I can teach imaging as convolution with the PSF, why frequencies above $2\,\mathrm{NA}/\lambda$ are lost rather than blurred, and how super-resolution methods escape the limit.

## References

[^up45]: [[University Physics (OpenStax)]], Volume 3, §4.5 "Circular Apertures and Resolution" (first minimum of a circular aperture at $\theta = 1.22\lambda/D$; Rayleigh criterion: two images just resolvable when the centre of one pattern lies on the first minimum of the other).
[^alberts-mic]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of microscopy (resolution limit $0.61\lambda/(n\sin\theta)$ with the numerical aperture $n\sin\theta$; air or immersion oil, NA 1.4; about 0.2 µm for light microscopes; visible light 0.4 to 0.7 µm).
[^abbe]: [[Abbe 1873 - Contributions to the Theory of the Microscope and of Microscopic Perception]], *Archiv für mikroskopische Anatomie* 9:413 (image formation by the diffracted light admitted by the objective; resolution set by wavelength and aperture).
[^nobel]: [[NobelPrize.org]], press release of the Nobel Prize in Chemistry 2014 (optical microscopy long held to a resolution never better than half the wavelength of light; super-resolved fluorescence microscopy circumvents it).
[^fpbase]: [[FPbase]], EGFP entry (excitation maximum 488 nm, emission maximum 507 nm).
[^alberts14]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), ch. 14 "Energy Conversion: Mitochondria and Chloroplasts" (mitochondria as elongated cylinders 0.5 to 1 µm in diameter).
[^alberts-cyto]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of the cytoskeleton (microtubules as hollow cylinders about 25 nm in diameter).
[^os51]: [[Biology 2e (OpenStax)]], section 5.1 "Components and Structure" (plasma membrane 5 to 10 nm thick).
[^pboc]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), ch. 1 "Why: Biology by the Numbers" (sizes of cells and of their molecular components, proteins measuring nanometres).
