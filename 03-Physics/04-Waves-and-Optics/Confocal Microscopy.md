---
aliases:
  - Confocal Laser Scanning Microscopy
  - CLSM
  - Laser Scanning Confocal Microscopy
  - Optical Sectioning
  - Microscopie confocale
tags:
  - type/technique
  - domain/physics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Microscopy]]"
  - "[[Lens]]"
  - "[[Diffraction Limit]]"
  - "[[Laser]]"
  - "[[Fluorescence Microscopy]]"
related:
  - "[[Fluorescence]]"
  - "[[Super-Resolution Microscopy]]"
  - "[[Shot Noise]]"
  - "[[Photon]]"
  - "[[Connected Component]]"
  - "[[Correlation]]"
  - "[[Fast Fourier Transform]]"
projects: []
sources:
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Handbook of Biological Confocal Microscopy (Pawley)]]"
  - "[[Minsky 1988 - Memoir on Inventing the Confocal Scanning Microscope]]"
  - "[[Hell 1994 - Breaking the Diffraction Resolution Limit by Stimulated Emission]]"
---

# Confocal Microscopy

> [!abstract]
> A confocal microscope illuminates one point of a fluorescent specimen with a focused laser and puts a pinhole in front of the detector at the image of that point, so light from above and below the focal plane is blocked. Scanning the point builds a sharp optical section; a stack of sections is a 3D image.

## Purpose

How is a protein or a structure arranged in three dimensions inside a cell, a tissue or an embryo? A conventional (widefield) fluorescence microscope illuminates the whole thickness of the specimen, so the image of the focal plane is overlaid with blurred fluorescence from the planes above and below; in thick specimens this haze hides the in-focus detail.[^alberts-mic] Confocal microscopy rejects most of that out-of-focus light and records thin **optical sections** without cutting the specimen; a series of sections is then combined into a 3D image, of fixed or living samples.[^alberts-mic][^pawley]

## Why it matters

- **3D image data.** One acquisition is an array (z, y, x) per channel, often repeated over time: the volumes that 3D segmentation, cell tracking and colocalization pipelines take as input (Analysis).
- **Every pixel is a small photon count.** The pinhole and the short time spent on each pixel leave few photons per pixel, so confocal images are limited by [[Shot Noise]]; quantification and denoising start from that noise model.
- **The scanning platform of super-resolution.** STED microscopy was proposed as a scanning fluorescence microscope in which a second beam sharpens the scanned spot ([[Super-Resolution Microscopy]]).[^hell]

## Principle

### Point illumination, point detection (L2)

1. A laser beam ([[Laser]]) is reflected by a dichroic mirror into the objective, which focuses it to a diffraction-limited spot in the specimen ([[Diffraction Limit]]).[^alberts-mic][^pawley]
2. The fluorescence emitted there ([[Fluorescence]]), at a longer wavelength, returns through the objective, crosses the dichroic mirror and is focused onto a **pinhole** placed in the image plane of the illuminated spot. Spot and pinhole lie in conjugate planes: they are "con-focal".[^alberts-mic][^pawley]
3. Light emitted at the focal point converges on the pinhole and passes. Light emitted above or below focus comes to a focus in front of or behind the pinhole plane, so it arrives there spread over a disk and mostly hits the opaque screen.[^alberts-mic]
4. A sensitive point detector behind the pinhole, typically a photomultiplier tube, measures the intensity of that one point.[^pawley]
5. The image is built point by point: scanning mirrors move the spot across the field, then the focus is stepped in z for the next section.[^alberts-mic][^pawley]

![[confocal-pinhole-sectioning.svg]]

### Optical sectioning, quantified (L2)

A simple model shows why the pinhole sections and a camera does not. Treat the focused beam as a Gaussian spot whose radius grows away from focus as $w(z) = w_0\sqrt{1 + (z/z_R)^2}$, where $w_0$ is the radius at focus and $z_R$ (the Rayleigh range) the defocus at which the spot area has doubled. Take a thin, uniformly fluorescent plane at defocus $z$. All the excitation light crosses it, so it emits the same total fluorescence whatever $z$, only spread over a larger area.

- **Widefield.** A camera records all of that light, blurred: the signal of the plane does not depend on $z$. A plane 10 µm out of focus adds as much light as the focal plane, just as haze.
- **Confocal, point pinhole.** The light path is the same in both directions, so the chance that a photon emitted at radius $r$ reaches the pinhole has the same profile as the excitation, $(w_0^2/w^2)\,e^{-2r^2/w^2}$ (1 at the focus). The effective response is the product of the excitation and detection profiles.[^pawley] Integrating over the plane:

$$S(z) = \int_0^\infty \frac{2}{\pi w^2}e^{-2r^2/w^2}\cdot\frac{w_0^2}{w^2}e^{-2r^2/w^2}\,2\pi r\,dr = \frac{w_0^2}{2\,w(z)^2}, \qquad \frac{S(z)}{S(0)} = \frac{1}{1 + (z/z_R)^2}.$$

> [!tip] In plain words
> Add up (∫) the light from every ring of the plane at height $z$. It is filtered twice, on the way in and on the way back, so planes out of focus fade. At $z = z_R$, half the signal is left; at $3z_R$, a tenth.

The plane signal falls as a Lorentzian of full width $2z_R$, with tails in $1/z^2$: that is optical sectioning.

```python
import math


def beam_width(z: float) -> float:
    """Radius w(z) of a focused Gaussian beam at defocus z (w in units of w0, z in units of zR)."""
    return math.sqrt(1 + z ** 2)


def spot(r: float, w: float) -> float:
    """Intensity of a Gaussian spot of radius w, normalized to integrate to 1 over the plane."""
    return 2 / (math.pi * w ** 2) * math.exp(-2 * r ** 2 / w ** 2)


def plane_signal(z: float, confocal: bool, dr: float = 0.002, r_max: float = 40.0) -> float:
    """Light detected from a thin, uniformly fluorescent plane at defocus z."""
    w, total = beam_width(z), 0.0
    for i in range(int(r_max / dr)):
        r = (i + 0.5) * dr
        excitation = spot(r, w)
        # point pinhole: detection efficiency has the same shape as the beam (1 at the focus);
        # camera: every photon emitted by the plane is recorded, wherever it lands
        detection = (math.pi / 2) * spot(r, w) if confocal else 1.0
        total += excitation * detection * 2 * math.pi * r * dr
    return total


ref = plane_signal(0, True)
for z in (0, 0.5, 1, 2, 5, 10):
    print(f"z = {z:>4} zR   widefield {plane_signal(z, False):.3f}   "
          f"confocal {plane_signal(z, True) / ref:.3f}   1/(1+z^2) {1 / (1 + z ** 2):.3f}")


def slab_fraction(thickness: float, confocal: bool) -> float:
    """Share of the signal of a uniform sample (thickness in zR, centred on the focus) from |z| < zR."""
    if confocal:                      # integral of 1/(1+z^2) from -1 to 1 over -T/2 to T/2
        return math.atan(1) / math.atan(thickness / 2)
    return min(1.0, 2 / thickness)    # widefield: every plane contributes equally


for t in (2, 10, 40):
    print(f"T = {t:>2} zR   widefield {slab_fraction(t, False):.2f}   confocal {slab_fraction(t, True):.2f}")
```

```text
z =    0 zR   widefield 1.000   confocal 1.000   1/(1+z^2) 1.000
z =  0.5 zR   widefield 1.000   confocal 0.800   1/(1+z^2) 0.800
z =    1 zR   widefield 1.000   confocal 0.500   1/(1+z^2) 0.500
z =    2 zR   widefield 1.000   confocal 0.200   1/(1+z^2) 0.200
z =    5 zR   widefield 1.000   confocal 0.038   1/(1+z^2) 0.038
z =   10 zR   widefield 1.000   confocal 0.010   1/(1+z^2) 0.010
T =  2 zR   widefield 1.00   confocal 1.00
T = 10 zR   widefield 0.20   confocal 0.57
T = 40 zR   widefield 0.05   confocal 0.52
```

In a uniformly labelled sample 40 $z_R$ thick, only 5 % of the widefield signal comes from the in-focus slab ($|z| < z_R$), against 52 % with the pinhole. Thin samples (a monolayer of flat cells) gain little; thick tissue gains a lot. The model is paraxial and ignores the Stokes shift: it gives the shape of the effect, not exact section thicknesses.

### Pinhole size: sectioning against photons (L2)

Pinhole diameters are expressed in **Airy units** (AU), the diameter of the Airy disk (up to its first dark ring) imaged on the pinhole plane.[^pawley] From the first dark ring at $0.61\,\lambda/\mathrm{NA}$ ([[Diffraction Limit]]) and a magnification $M$ between specimen and pinhole ([[Lens]]), $1\,\mathrm{AU} = 1.22\,\lambda M/\mathrm{NA}$: 28.5 µm for a 63×/1.4 objective at 520 nm. A smaller pinhole thins the section and sharpens the image slightly but also rejects in-focus photons, so the image gets noisier; a larger one collects more light and sections less, and fully open it gives back a widefield-like image. Pinholes are commonly set near 1 AU as the compromise.[^pawley]

## Protocol overview

```mermaid
flowchart TD
  A["label: fluorescent proteins, dyes, antibodies"] --> B["mount: fixed or living sample; objective and immersion medium"]
  B --> C["set laser lines, dichroic and emission filters per channel"]
  C --> D["set pinhole (about 1 AU), detector gain, laser power"]
  D --> E["set pixel size and z step from the resolution; set pixel dwell time"]
  E --> F["scan one xy section; average lines or frames if needed"]
  F --> G{"last z plane?"}
  G -->|"no: step focus"| F
  G -->|"yes"| H["stack: channel x z x y x x (x time)"]
  H --> I["analysis: projections, deconvolution, 3D segmentation, colocalization"]
```

## Data produced

- **Volumes.** One stack per channel, (z, y, x), with time as a fifth axis for live imaging: the layout of [[Microscopy#Data produced]], with z now holding real optical sections.
- **Time.** A point scanner visits pixels one after another: at an illustrative 1 µs per pixel, a 1024 × 1024 frame takes 1.05 s and a 3-channel stack of 61 planes about 3 minutes (Exercise 3). Fast events are missed or blurred.
- **Size.** That stack holds 192 million 16-bit values, 366 MiB; a time-lapse multiplies it.
- **Error profile.** Shot noise from small photon counts ([[Shot Noise]]); fading of the signal along the stack by photobleaching; depth-dependent loss of signal and focus shift; bleed-through between channels whose emission spectra overlap.[^pawley] Voxels are anisotropic: the z step is usually larger than the xy pixel, and the optical section thicker than the lateral resolution (Advanced).

## Analysis

- **Views.** Orthogonal sections (xy, xz, yz), 3D rendering, and the **maximum-intensity projection**, which keeps for each (y, x) the brightest value along z: a 2D summary that discards depth.
- **Deconvolution.** The recorded volume is the object convolved with the 3D PSF ([[Diffraction Limit]]); iterative deconvolution with a measured or modelled PSF, computed through [[Fast Fourier Transform|Fourier transforms]], restores contrast up to, but not beyond, the optical cutoff.
- **3D segmentation.** Threshold, then group voxels into objects with a [[Connected Component]] search in 3D (6 or 26 neighbours); volume is the voxel count times the voxel volume, with the real z step.
- **Colocalization.** Whether two labelled molecules occupy the same structures is quantified by the [[Correlation]] of the two channels' intensities over the voxels, or by the overlap of segmented objects. Overlap within one resolution volume (a few hundred nanometres across, more along z) is not proof of molecular contact ([[Super-Resolution Microscopy]]).

## Advanced (L3)

### The confocal PSF is a product

With an infinitely small pinhole, the image of a point is the product of the excitation PSF and the detection PSF.[^pawley] With equal wavelengths, the Airy profile is squared, which narrows its full width at half maximum (FWHM) by a factor 1.39:

```python
def bessel_j1(x: float, terms: int = 40) -> float:
    """Bessel function J1 from its power series."""
    return sum((-1) ** m / (math.factorial(m) * math.factorial(m + 1)) * (x / 2) ** (2 * m + 1)
               for m in range(terms))


def airy(v: float) -> float:
    """Normalized Airy intensity [2 J1(v)/v]^2, v = 2 pi NA r / wavelength."""
    return 1.0 if v == 0 else (2 * bessel_j1(v) / v) ** 2


def fwhm_nm(psf, wavelength_nm: float, na: float) -> float:
    """Full width at half maximum of a radial profile psf(v), by bisection, converted to nm."""
    lo, hi = 0.0, 3.8317                      # half maximum lies before the first zero
    for _ in range(60):
        mid = (lo + hi) / 2
        lo, hi = (mid, hi) if psf(mid) > 0.5 else (lo, mid)
    return 2 * lo * wavelength_nm / (2 * math.pi * na)


wide = fwhm_nm(airy, 520, 1.4)
conf = fwhm_nm(lambda v: airy(v) ** 2, 520, 1.4)
print(f"widefield FWHM {wide:.0f} nm, confocal (point pinhole) {conf:.0f} nm, ratio {wide / conf:.2f}")
```

```text
widefield FWHM 191 nm, confocal (point pinhole) 137 nm, ratio 1.39
```

Three consequences:

1. **The lateral gain is modest and fragile.** It needs a pinhole much smaller than 1 AU, which costs most of the photons; at about 1 AU most of it is lost and the main benefit of the pinhole is sectioning.[^pawley]
2. **The frequency cutoff doubles.** A product of PSFs is a convolution of their transfer functions, so the support of the optical transfer function extends to $4\,\mathrm{NA}/\lambda$ instead of $2\,\mathrm{NA}/\lambda$ ([[Diffraction Limit]]). With a nearly closed pinhole, Nyquist sampling asks for pixels half as large as in widefield.
3. **The 3D PSF stays elongated.** Both factors are longer along z than across ([[Diffraction Limit]]), so the axial resolution of a confocal microscope remains several times worse than its lateral resolution.[^pawley]

### Depth and photon budget

Every scan of one point excites fluorophores throughout the double cone of light above and below the focus, although their emission is then rejected: recording one section bleaches the whole stack a little, and phototoxicity accumulates in living samples.[^pawley] Deeper in tissue, scattering removes signal, and a mismatch between the refractive index of the immersion medium and of the sample (oil objective, aqueous sample) introduces spherical aberration and distorts distances along z.[^pawley] A confocal experiment is therefore a budget: laser power, dwell time, pinhole and number of sections share a finite number of photons per fluorophore ([[Shot Noise]]).

## Limitations and biases

> [!warning] Sectioning is not super-resolution
> The lateral resolution stays near the diffraction limit, about 0.2 µm with the usual pinhole. Structures closer than that still merge ([[Super-Resolution Microscopy]]).

> [!warning] Slow and photon-hungry
> Point scanning is slow, and the pinhole discards photons. Dim samples give noisy images; turning up the laser speeds up bleaching and phototoxicity.[^pawley]

> [!warning] Intensities depend on settings
> Gray values depend on laser power, pinhole, detector gain and depth. Compare intensities only between images taken with identical settings, at similar depths.

> [!warning] Anisotropic voxels
> Treating a voxel of 0.1 × 0.1 × 0.5 µm as a cube distorts shapes, distances and volumes in 3D analysis.

## History and variants

- **1955: the invention.** Marvin Minsky invented the confocal scanning microscope in 1955 and published it only as a patent (filed 1957, granted 1961); the idea drew little attention for decades.[^minsky]
- **Laser scanning confocal microscopes** are the common form today: a laser spot scanned by mirrors, a pinhole and photomultiplier detectors.[^alberts-mic][^pawley]
- **Disk-scanning (spinning-disk) confocal.** A rotating disk carrying many pinholes scans many points in parallel and images them on a camera: faster, and gentler on living cells.[^pawley]
- **Multiphoton excitation.** A fluorophore that absorbs two photons at once is excited at a rate proportional to the square of the intensity, so excitation is confined to the focus: sectioning without a pinhole, and less bleaching outside the focal plane.[^pawley]
- **STED** adds a depletion beam to a scanning confocal microscope to shrink the effective spot below the diffraction limit ([[Super-Resolution Microscopy]]).[^hell]

## Exercises

> [!question] Exercise 1 (L2)
> (a) Why does a confocal microscope with its pinhole fully open lose its optical sectioning? (b) What happens to the in-focus signal and to the noise if the pinhole is closed from 1 AU to 0.2 AU?

> [!success]- Solution
> (a) Sectioning comes from the pinhole blocking light that is defocused in its plane. Fully open, all light from every plane reaches the detector, as on a camera: in the model, the detection profile becomes 1 everywhere and $S(z)$ becomes constant. (b) The pinhole now cuts into the in-focus Airy disk too, so far fewer photons are detected. The section gets thinner and the lateral resolution slightly better, but with fewer photons the relative [[Shot Noise]] grows as $1/\sqrt{N}$: the image is sharper in principle and noisier in practice.

> [!question] Exercise 2 (L2)
> A 40×/1.3 oil objective images a red dye emitting at 600 nm, with a magnification of 40 between specimen and pinhole. How large is 1 AU at the pinhole, and what diameter does it correspond to in the specimen?

> [!success]- Solution
> $1\,\mathrm{AU} = 1.22\,\lambda M/\mathrm{NA} = 1.22 \times 0.600 \times 40 / 1.3 = 22.5$ µm at the pinhole, which is $1.22 \times 0.600/1.3 = 0.56$ µm in the specimen: the Airy disk itself. The same pinhole is a different number of AU for each wavelength and objective, which is why software sets it per channel.

> [!question] Exercise 3 (L2, Python)
> Green emission (520 nm), NA 1.4. Use the widefield Nyquist pixel $\lambda/(4\,\mathrm{NA})$ from [[Diffraction Limit]]. How wide is a 1024 × 1024 field at that pixel size? At 1 µs per pixel, how long do 3 channels of 61 planes take, and how large is the stack at 16 bits?

> [!success]- Solution
> ```python
> pixel_um = 0.520 / (4 * 1.4)                      # Nyquist pixel for the widefield cutoff
> field_um = 1024 * pixel_um
> planes, channels, dwell_us = 61, 3, 1.0
> frame_s = 1024 * 1024 * dwell_us * 1e-6
> print(f"pixel {pixel_um * 1000:.0f} nm, field {field_um:.0f} um, frame {frame_s:.2f} s, "
>       f"stack {planes * channels * frame_s / 60:.1f} min, {planes * channels * 1024 * 1024 * 2 / 2 ** 20:.0f} MiB")
> # pixel 93 nm, field 95 um, frame 1.05 s, stack 3.2 min, 366 MiB
> ```
> Three minutes per stack rules out following fast events in 3D; the usual trades are fewer planes, a smaller field, a shorter dwell (fewer photons, more noise), or a spinning-disk instrument.

> [!question] Exercise 4 (L3, Python)
> A sample 40 $z_R$ thick has a background label everywhere and a layer 1 $z_R$ thick, centred on the focus, labelled 10 times more brightly. Using the plane response of the model, compute the ratio of the layer's signal to the rest of the sample's, for widefield and for confocal.

> [!success]- Solution
> ```python
> def section_response(z: float) -> float:
>     """Confocal signal of a thin plane at defocus z (units of zR), 1 at focus."""
>     return 1 / (1 + z ** 2)
>
>
> def layer_contrast(confocal: bool, total: float = 40.0, layer: float = 1.0,
>                    ratio: float = 10.0, dz: float = 0.001) -> float:
>     """Signal from a labelled layer (centred on focus) divided by signal from the rest of the sample."""
>     inside = outside = 0.0
>     for i in range(int(total / dz)):
>         z = -total / 2 + (i + 0.5) * dz
>         weight = section_response(z) if confocal else 1.0
>         if abs(z) < layer / 2:
>             inside += ratio * weight * dz
>         else:
>             outside += weight * dz
>     return inside / outside
>
>
> print(f"widefield {layer_contrast(False):.3f}   confocal {layer_contrast(True):.3f}")
> # widefield 0.256   confocal 4.386
> ```
> Widefield: $10 \times 1 / 39 = 0.26$, the layer is buried under four times more background light. Confocal: the layer gives 4.4 times more signal than the whole rest of the sample. Same sample, same labels: the gain is entirely the rejection of out-of-focus light.

> [!question] Exercise 5 (L3, Python)
> Excitation is at 488 nm and emission at 520 nm. With `airy` and `fwhm_nm` from the Advanced section, compute the FWHM of the point-pinhole confocal PSF $\mathrm{PSF}_{488}(r)\,\mathrm{PSF}_{520}(r)$ at NA 1.4, and compare with each factor alone.

> [!success]- Solution
> ```python
> exc = lambda v: airy(v)                                  # excitation at 488 nm
> em_scale = 488 / 520                                     # same r gives smaller v at 520 nm
> product = lambda v: airy(v) * airy(v * em_scale)        # v measured at 488 nm
> print(f"product PSF FWHM {fwhm_nm(product, 488, 1.4):.0f} nm; "
>       f"excitation alone {fwhm_nm(exc, 488, 1.4):.0f} nm; emission alone {fwhm_nm(airy, 520, 1.4):.0f} nm")
> # product PSF FWHM 133 nm; excitation alone 179 nm; emission alone 191 nm
> ```
> The product is narrower than either factor (133 nm against 179 and 191 nm). The shorter excitation wavelength helps; a larger Stokes shift would lengthen the emission factor and erode the gain. In practice the 1 AU pinhole widens the detection factor and most of this gain disappears.

## Mastery checklist

- [ ] 1 Recognized: I can say what the pinhole does and what an optical section is.
- [ ] 2 Understood: I can explain, with the light path, why out-of-focus light misses the pinhole and why a widefield camera cannot reject it.
- [ ] 3 Practiced: I can compute the plane response of the model, Airy units, Nyquist pixel size, stack time and size.
- [ ] 4 Applied: I acquired or analysed a real confocal z-stack, with correct anisotropic voxel sizes, and justified my pinhole, pixel and laser settings.
- [ ] 5 Explained: I can teach the trade-offs between sectioning, resolution, photons and bleaching, and when to choose spinning-disk, multiphoton or super-resolution instead.

## References

[^alberts-mic]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of microscopy (blur of thick specimens by out-of-focus light in conventional fluorescence microscopy; confocal microscopy: laser point illumination, a pinhole that excludes out-of-focus light, scanning, optical sections and 3D reconstruction).
[^pawley]: [[Handbook of Biological Confocal Microscopy (Pawley)]], 3rd ed. (2006).
[^minsky]: [[Minsky 1988 - Memoir on Inventing the Confocal Scanning Microscope]], *Scanning* 10:128-138.
[^hell]: [[Hell 1994 - Breaking the Diffraction Resolution Limit by Stimulated Emission]], *Optics Letters* 19(11):780-782.
