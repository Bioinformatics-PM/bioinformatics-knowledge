---
aliases:
  - Lasers
  - Light Amplification by Stimulated Emission of Radiation
  - Stimulated Emission
  - Population Inversion
  - Coherence Length
tags:
  - type/concept
  - domain/physics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Photon]]"
  - "[[Electromagnetic Wave]]"
  - "[[Interference]]"
  - "[[Boltzmann Distribution]]"
related:
  - "[[Fluorescence]]"
  - "[[Fluorescence Microscopy]]"
  - "[[Confocal Microscopy]]"
  - "[[Flow Cytometry]]"
  - "[[Optical Tweezers]]"
  - "[[Next-Generation Sequencing]]"
  - "[[Polarization]]"
  - "[[Shot Noise]]"
projects: []
sources:
  - "[[University Physics (OpenStax)]]"
  - "[[Molecular Driving Forces (Dill)]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Axelrod 1981 - Cell-Substrate Contacts Illuminated by Total Internal Reflection Fluorescence]]"
  - "[[Shendure 2008 - Next-Generation DNA Sequencing]]"
  - "[[Neuman 2004 - Optical Trapping]]"
  - "[[NobelPrize.org]]"
  - "[[FPbase]]"
---

# Laser

> [!abstract]
> A laser amplifies light by stimulated emission, in which an excited atom or molecule emits a copy of the photon that triggers it; with a pumped medium and two mirrors, this gives an intense, narrow, single-colour and coherent beam, the standard excitation source of confocal microscopes, flow cytometers, sequencers and optical tweezers.

## Definition

A **laser** (light amplification by stimulated emission of radiation) has three components: a **gain medium**, a **power source** that pumps it, and a mechanism of **optical feedback**, usually two mirrors facing each other.[^up86] Light is amplified by **stimulated emission**: a photon whose energy matches the gap between two levels makes an excited atom or molecule emit a second photon with the same frequency, phase and direction. Amplification requires a **population inversion**, more particles in the upper level than in the lower one, which is reached through a long-lived (**metastable**) upper level.[^up86]

## Why it matters

- **Excitation of fluorescence.** A confocal microscope scans a focused laser beam point by point across the specimen,[^alberts-mic] a flow cytometer measures the fluorescence and scattering of cells crossing a laser beam one at a time,[^alberts-facs] and TIRF microscopy excites only the molecules near the coverslip with a totally reflected laser beam[^axelrod] ([[Confocal Microscopy]], [[Flow Cytometry]], [[Fluorescence Microscopy]]).
- **Sequencing by imaging.** Fluorescence-based sequencers read each cycle by imaging the fluorescent signal of a dense array of DNA features,[^shendure] the same excitation problem as a microscope ([[Next-Generation Sequencing]]).
- **Forces on single molecules.** A tightly focused laser beam traps a dielectric bead and measures piconewton forces ([[Optical Tweezers]]);[^neuman] Arthur Ashkin received half of the 2018 Nobel Prize in Physics "for the optical tweezers and their application to biological systems".[^nobel]
- **Numbers in a protocol.** Laser line, power and spot size fix which fluorophores are excited, how many photons reach them and how fast they bleach: wavelength from the spectra (a 488 nm line matches the 488 nm excitation maximum of EGFP[^fpbase]), photons from $P\lambda/hc$ ([[Photon]], [[Shot Noise]]).

## Core (L2)

### Three ways light and matter exchange energy

![[laser-emission-processes.svg]]

Take two levels of an atom or molecule, $E_1 < E_2$, and light of frequency $\nu = (E_2 - E_1)/h$ ([[Photon]]).

1. **Absorption**: a photon is used up and the system goes from $E_1$ to $E_2$.
2. **Spontaneous emission**: the excited system returns to $E_1$ on its own, at a random time and in a random direction. This is how lamps, LEDs and [[Fluorescence|fluorophores]] emit.
3. **Stimulated emission**: a photon of energy $E_2 - E_1$ passing an excited system triggers the emission of a second photon identical to it.[^up86] Two photons leave where one arrived: the light is **amplified**.

Absorption and stimulated emission are the same process run in opposite directions, with the same probability per particle. A beam therefore grows if more particles are in $E_2$ than in $E_1$, and is absorbed otherwise:[^up86] the net gain is proportional to $N_2 - N_1$.

### Why inversion does not happen by itself

At thermal equilibrium, populations follow the Boltzmann distribution, $N_2/N_1 = e^{-(E_2 - E_1)/k_BT}$ ([[Boltzmann Distribution]]).[^dill] For a visible transition this is astronomically small: at 488 nm, $E_2 - E_1 = 2.54$ eV against $k_BT = 0.026$ eV at 300 K, so $N_2/N_1 \approx 2 \times 10^{-43}$ (computed below). Matter at room temperature absorbs visible light; it never amplifies it.

Pumping two levels with light does not help either: the pump light stimulates emission as much as absorption, and the best it can do is equalize the populations (L3). Lasers therefore use more levels: a **pump** (light, an electric discharge or a current) lifts particles to a high level, they drop quickly to a **long-lived** upper laser level, and the lower laser level empties quickly. The upper level accumulates while the lower stays nearly empty: a population inversion.[^up86]

### The cavity

A gain medium alone amplifies whatever spontaneous emission happens to cross it. Two mirrors around it send the light back and forth, so that light travelling along the axis passes the gain many times and builds up, while light in other directions leaves; one mirror transmits a few percent, which is the output beam.[^up86] Only waves that fit a whole number of half wavelengths between the mirrors survive (standing waves, [[Wave]]): $L = q\lambda/2$, so the allowed frequencies, the **longitudinal modes**, are spaced by

$$\Delta\nu_{\text{mode}} = \frac{c}{2L},$$

> [!tip] In plain words
> The allowed waves are like the notes of a string held at both ends, one for each number of half waves that fits. Their frequencies are evenly spaced, and a cavity half as long spaces them twice as far apart.

500 MHz for a 30 cm cavity. The gain medium amplifies only within its own bandwidth, so a laser emits one or a few of these narrow modes.

### What makes laser light different

| Property | Origin | Consequence in the lab |
|---|---|---|
| **Monochromatic** | gain only on one transition, emission only on cavity modes | one excitation wavelength; a filter can block it cleanly from the fluorescence ([[Fluorescence Microscopy]]) |
| **Coherent** | stimulated photons copy the phase of the field | stable [[Interference]] over long path differences; speckle in scattered laser light |
| **Directional** | only light along the cavity axis builds up | a narrow beam that a lens focuses to a diffraction-limited spot ([[Diffraction Limit]]) |
| **Intense** | all the power in one beam, one wavelength | high photon flux at the sample, and the risk of bleaching and photodamage |

**Coherence length.** A wave train whose spectrum has width $\Delta\nu$ keeps a stable phase only for a time of order $1/\Delta\nu$ (a Fourier property: a train of duration $\tau$ has a spectrum about $1/\tau$ wide). Over that time light travels the coherence length

$$\ell_c \approx \frac{c}{\Delta\nu} = \frac{\lambda^2}{\Delta\lambda}.$$

> [!tip] In plain words
> The distance over which the wave stays in step with itself. The purer the color (a small $\Delta\nu$ or $\Delta\lambda$), the longer it is: at the same wavelength, a spectrum ten times narrower gives a coherence length ten times longer.

With example widths at 520 nm, an LED ($\Delta\lambda$ = 30 nm) gives 9 µm, a filtered lamp (1 nm) 0.27 mm, a single-mode laser ($10^{-6}$ nm) hundreds of metres. Interference experiments with path differences beyond $\ell_c$ show no fringes ([[Interference]]).

### Bio: one source, many instruments

| Instrument | What the laser does |
|---|---|
| [[Confocal Microscopy\|Confocal microscope]] | a focused beam scanned point by point; a pinhole keeps only in-focus light[^alberts-mic] |
| [[Flow Cytometry\|Flow cytometer, FACS]] | cells in single file cross the beam; their fluorescence and scatter are measured, and can be used to sort them[^alberts-facs] |
| TIRF microscope | a beam totally reflected at the coverslip; its evanescent field excites only molecules within about one wavelength of the surface[^axelrod] ([[Refraction]]) |
| Fluorescence sequencer | the array is imaged after each sequencing cycle[^shendure] |
| [[Optical Tweezers]] | a focused beam holds a bead near its focus; displacements measure forces[^neuman] |

In every case the laser supplies what a lamp cannot: a lot of power at one wavelength, in a beam that can be focused to the diffraction limit.

## Advanced (L3)

### Rate equations: why two levels cannot invert

Let $W$ be the pump rate per particle (absorption, equal to stimulated emission per particle) and $A$ the spontaneous decay rate. For two levels with $N_1 + N_2 = 1$:

$$\frac{dN_2}{dt} = W(N_1 - N_2) - AN_2 \quad\Rightarrow\quad \frac{N_2}{N_1}\bigg|_{\text{steady}} = \frac{W}{W + A} < 1.$$

> [!tip] In plain words
> $dN_2/dt$ is how fast the upper level fills. The pump lifts and lowers particles at the same rate, and some also fall by themselves, so once things settle the upper level holds fewer. With $W = 9$ and $A = 1$, the ratio is 0.9.

However strong the pump, $N_2/N_1 \to 1$, never above (computed below). In a four-level scheme the pump fills level 3, which decays at rate $k_{32}$ to level 2 (decay rate $k_{21}$), which decays to level 1 (emptied at rate $k_{10}$). In the steady state $N_2 = WN_0/k_{21}$ and $N_1 = WN_0/k_{10}$, so

$$\frac{N_2}{N_1} = \frac{k_{10}}{k_{21}},$$

larger than 1 for any pump as soon as the lower laser level empties faster than the upper one decays (Exercise 5).

> [!tip] In plain words
> A level that empties slowly holds more particles. In the steady state the same flow passes through both levels, so the pump cancels. If the lower level empties 100 times faster than the upper one, it holds 100 times fewer particles.

### Threshold

Lasing starts when the round-trip gain beats the round-trip losses. With an intensity gain coefficient $g$ (per metre, proportional to $N_2 - N_1$), mirror reflectivities $R_1, R_2$ and cavity length $L$, the light returns after one round trip multiplied by $R_1R_2e^{2gL}$, so

$$g_{\text{th}} = -\frac{\ln(R_1R_2)}{2L},$$

> [!tip] In plain words
> The gain that exactly repays the losses of one round trip. The ln of a number below 1 is negative, so the minus sign makes the result positive. Better mirrors or a longer cavity lower the gain needed per meter; perfect mirrors would need none.

0.034 m⁻¹ for $R_1 = 1$, $R_2 = 0.98$ and $L$ = 30 cm. Above threshold, stimulated emission consumes the inversion as fast as the pump creates it, the gain stays clamped at $g_{\text{th}}$, and extra pump power goes into the beam.

### Pulsed lasers

A laser can also release its energy in short pulses. Average power $\bar P$, repetition rate $f$ and pulse duration $\tau$ give a peak power $\bar P/(f\tau)$: 1 W in 100 fs pulses at 80 MHz (example values) is 125 kW at the peak. A process whose rate grows as the square of intensity gets $1/(f\tau) \approx 10^5$ times more events than with the same average power in a continuous beam, which is why nonlinear (multiphoton) excitation uses pulsed lasers. Gérard Mourou and Donna Strickland shared the other half of the 2018 Nobel Prize in Physics for a method of generating high-intensity, ultra-short optical pulses.[^nobel]

## Mathematical representation

- Transition: $h\nu = E_2 - E_1$. Thermal populations $N_2/N_1 = e^{-(E_2 - E_1)/k_BT}$; net gain $\propto N_2 - N_1$.
- Two levels: $N_2/N_1 = W/(W + A) < 1$. Four levels: $N_2/N_1 = k_{10}/k_{21}$.
- Cavity: $L = q\lambda/2$, mode spacing $c/2L$; threshold $g_{\text{th}} = -\ln(R_1R_2)/(2L)$.
- Coherence length $\ell_c \approx c/\Delta\nu = \lambda^2/\Delta\lambda$; photon flux $\Phi = P\lambda/(hc)$; peak power $\bar P/(f\tau)$.

## Computational representation

Constants are the exact SI values;[^nist] laser and cavity parameters are example values.

```python
import math

H, C, KB, E = 6.62607015e-34, 299792458, 1.380649e-23, 1.602176634e-19   # exact SI constants

# 1. Thermal population of an optical upper level (Boltzmann factor)
for lam_nm in (488, 633, 1064):
    de = H * C / (lam_nm * 1e-9)
    print(f"{lam_nm} nm: dE = {de / E:.2f} eV, N2/N1 at 300 K = {math.exp(-de / (KB * 300)):.1e}")

# 2. Two-level system under optical pumping: N2/N1 = W / (W + A) < 1 for any pump rate W
A = 1e8                                        # spontaneous decay rate, s^-1 (example: 10 ns lifetime)
print("two-level N2/N1:", [round(w / (w + A), 3) for w in (1e6, 1e8, 1e10, 1e12)])

# 3. Cavity modes and coherence length (example values)
L = 0.30                                       # cavity length, m
print(f"mode spacing c/2L = {C / (2 * L) / 1e6:.0f} MHz")
for name, lam, dlam in (("LED", 520e-9, 30e-9), ("filtered lamp", 520e-9, 1e-9), ("single-mode laser", 520e-9, 1e-15)):
    print(f"{name}: coherence length lambda^2/dlambda = {lam ** 2 / dlam:.3g} m")

# 4. Photon flux of a 20 mW, 488 nm laser and photons per 1 us pixel dwell
flux = 20e-3 * 488e-9 / (H * C)
print(f"20 mW at 488 nm: {flux:.2e} photons/s, {flux * 1e-6:.2e} per microsecond")

# 5. Threshold gain for a 30 cm cavity with mirrors R1 = 1.0 and R2 = 0.98
print(f"threshold gain g_th = {-math.log(1.0 * 0.98) / (2 * L):.4f} per m")

# 6. Pulsed laser: same average power, much higher peak (example values)
p_avg, rate, width = 1.0, 80e6, 100e-15        # W, pulses per s, s
print(f"peak power {p_avg / (rate * width):.3g} W; duty cycle {rate * width:.1e}")
```

```text
488 nm: dE = 2.54 eV, N2/N1 at 300 K = 2.1e-43
633 nm: dE = 1.96 eV, N2/N1 at 300 K = 1.2e-33
1064 nm: dE = 1.17 eV, N2/N1 at 300 K = 2.7e-20
two-level N2/N1: [0.01, 0.5, 0.99, 1.0]
mode spacing c/2L = 500 MHz
LED: coherence length lambda^2/dlambda = 9.01e-06 m
filtered lamp: coherence length lambda^2/dlambda = 0.00027 m
single-mode laser: coherence length lambda^2/dlambda = 270 m
20 mW at 488 nm: 4.91e+16 photons/s, 4.91e+10 per microsecond
threshold gain g_th = 0.0337 per m
peak power 1.25e+05 W; duty cycle 8.0e-06
```

An acquisition protocol describes each laser by its line (nm) and power (mW, or % of the maximum) per channel; both belong in the methods of any quantitative imaging analysis, since signal and bleaching scale with them.

## Worked example

> [!example] How many photons does a confocal pixel get? (example values)
> A 488 nm laser delivers 20 mW at the laser head; assume 10 % reaches the sample, and a pixel dwell time of 1 µs.
> 1. **Photon flux at the head.** $\Phi = P\lambda/hc = 0.020 \times 488 \times 10^{-9}/(6.626 \times 10^{-34} \times 2.998 \times 10^8) = 4.9 \times 10^{16}$ s⁻¹.
> 2. **At the sample.** $4.9 \times 10^{15}$ s⁻¹, i.e. $4.9 \times 10^{9}$ photons in 1 µs, focused into a spot about 0.2 µm across ([[Diffraction Limit]]).
> 3. **Detected fluorescence.** Only a tiny fraction becomes detected emission: absorption by the few fluorophores in the spot, their quantum yield, collection by the objective and detector efficiency each take a factor. If that chain keeps 1 photon in $10^8$ (illustrative), the pixel records about 50 photons, with a relative noise $1/\sqrt{50} = 14$ % ([[Shot Noise]]), although the laser sent billions.
> 4. **Lesson.** Raising laser power increases signal linearly but also bleaching and photodamage; a longer dwell or averaging gives the same photon count at lower intensity.

## Common misconceptions

> [!warning] "A laser makes photons more energetic"
> Photon energy is set by the transition, $h\nu = E_2 - E_1$. Laser power multiplies the number of photons, not their energy: a 488 nm laser cannot do what one 260 nm photon does ([[Photon]]).

> [!warning] "Stimulated emission is a stronger kind of fluorescence"
> Fluorescence is spontaneous emission: random time, direction and phase ([[Fluorescence]]). Stimulated emission is triggered by a passing photon and copies it. A fluorescence image is lamp-like light excited by a laser, not laser light.

> [!warning] "More pumping always inverts a two-level system"
> Pump light stimulates emission as much as absorption; two levels saturate at $N_2 = N_1$ (L3). Inversion needs extra levels and the right lifetimes.

> [!warning] "Laser light is perfectly parallel"
> A beam of finite width diffracts like any aperture, spreading at an angle of order $\lambda/D$ ([[Diffraction]]); a lens focuses it to a spot set by the [[Diffraction Limit]], not to a point.

## Exercises

> [!question] Exercise 1 (L2)
> A flow cytometer uses a 20 mW, 488 nm laser (example values). How many photons per second does it emit? A cell crosses the beam in 10 µs: how many photons pass through the beam during that time?

> [!success]- Solution
> $\Phi = P\lambda/hc = 4.9 \times 10^{16}$ s⁻¹ (computed above); in 10 µs, $4.9 \times 10^{11}$ photons. Only a small fraction is absorbed by the cell's fluorophores, and a smaller one detected, which is why detector sensitivity and [[Shot Noise]] matter for dim markers.

> [!question] Exercise 2 (L2)
> Compute $N_2/N_1$ at 300 K for transitions at 1064 nm and at 10 µm (example). What does the comparison suggest about where thermal populations of the upper level become noticeable?

> [!success]- Solution
> 1064 nm: $\Delta E = 1.17$ eV, $N_2/N_1 = 2.7 \times 10^{-20}$ (computed above). 10 µm: $\Delta E = 0.124$ eV, $\Delta E/k_BT = 4.8$, $N_2/N_1 = e^{-4.8} = 8 \times 10^{-3}$. Only for infrared energies comparable to $k_BT$ does the upper level hold a noticeable population; visible transitions are thermally empty.

> [!question] Exercise 3 (L2)
> A laser cavity is 15 cm long and its gain medium amplifies over 1.5 GHz (example values). What is the mode spacing, and how many longitudinal modes can lase? Compare its coherence length with that of a single-mode laser of 1 MHz linewidth.

> [!success]- Solution
> $c/2L = 3 \times 10^8/0.30 = 1.0$ GHz: one or two modes fit in 1.5 GHz. With both lasing, $\Delta\nu \approx 1$ GHz and $\ell_c \approx c/\Delta\nu = 0.3$ m; single mode at 1 MHz gives 300 m. Several lasing modes shorten the coherence length a thousandfold.

> [!question] Exercise 4 (L3)
> Derive the two-level steady state $N_2/N_1 = W/(W + A)$ from the rate equation, and the four-level ratio $N_2/N_1 = k_{10}/k_{21}$. Which property of the lower laser level matters most?

> [!success]- Solution
> Two levels: $0 = W(N_1 - N_2) - AN_2$ gives $WN_1 = (W + A)N_2$. Four levels in steady state: $k_{32}N_3 = WN_0$, $k_{21}N_2 = k_{32}N_3$, $k_{10}N_1 = k_{21}N_2$, so $N_2 = WN_0/k_{21}$, $N_1 = WN_0/k_{10}$ and the ratio is $k_{10}/k_{21}$. The lower level must empty faster ($k_{10}$) than the upper level decays ($k_{21}$): a short-lived lower level and a long-lived (metastable) upper one.

> [!question] Exercise 5 (L3, Python)
> Integrate the four-level rate equations with Euler steps for invented rates $k_{32} = 10^9$, $k_{21} = 10^6$, $k_{10} = 10^8$ s⁻¹ and pump rates $10^5$, $10^6$, $10^7$ s⁻¹, starting with all particles in level 0. Compare $N_2$ and $N_1$ with the analytic steady state and with a two-level system of decay rate $10^6$ s⁻¹.

> [!success]- Solution
> ```python
> K32, K21, K10 = 1e9, 1e6, 1e8      # decay rates (s^-1), invented: 3->2 fast, 2->1 slow, 1->0 fast
>
>
> def four_level(pump: float, t_end: float = 1e-5, dt: float = 1e-10) -> tuple[float, float]:
>     """Euler integration of the four-level rate equations (fractions of atoms, no stimulated emission)."""
>     n0, n1, n2, n3 = 1.0, 0.0, 0.0, 0.0
>     for _ in range(int(t_end / dt)):
>         d0 = -pump * n0 + K10 * n1
>         d1 = K21 * n2 - K10 * n1
>         d2 = K32 * n3 - K21 * n2
>         d3 = pump * n0 - K32 * n3
>         n0, n1, n2, n3 = n0 + d0 * dt, n1 + d1 * dt, n2 + d2 * dt, n3 + d3 * dt
>     return n2, n1
>
>
> for pump in (1e5, 1e6, 1e7):
>     n2, n1 = four_level(pump)
>     n0 = 1 / (1 + pump / K32 + pump / K21 + pump / K10)        # analytic steady state
>     print(f"pump {pump:.0e}/s: N2 = {n2:.4f}, N1 = {n1:.5f} (steady state {pump * n0 / K21:.4f}, {pump * n0 / K10:.5f})")
> print("two-level, same pumps, A = 1e6/s:", [round(w / (w + 1e6), 3) for w in (1e5, 1e6, 1e7)])
> ```
> ```text
> pump 1e+05/s: N2 = 0.0908, N1 = 0.00091 (steady state 0.0908, 0.00091)
> pump 1e+06/s: N2 = 0.4973, N1 = 0.00497 (steady state 0.4973, 0.00497)
> pump 1e+07/s: N2 = 0.9001, N1 = 0.00900 (steady state 0.9001, 0.00900)
> two-level, same pumps, A = 1e6/s: [0.091, 0.5, 0.909]
> ```
> After 10 µs the simulation has reached the steady state. In the four-level system $N_2/N_1 = 100 = k_{10}/k_{21}$ at every pump rate, an inversion even at weak pumping; the two-level ratio $N_2/N_1$ approaches 1 but never exceeds it. The time step must be small compared with the fastest process ($1/k_{32}$ = 1 ns): $k_{32}\,dt = 0.1$ here, a stiff system that real codes integrate with implicit methods.

## Mastery checklist

- [ ] 1 Recognized: I can name the three parts of a laser and the three radiative processes, and define population inversion.
- [ ] 2 Understood: I can explain why thermal equilibrium and two-level pumping give no gain, and why lasers are monochromatic, coherent and directional.
- [ ] 3 Practiced: I can compute Boltzmann ratios, mode spacings, coherence lengths, photon fluxes and threshold gains, and integrate rate equations in Python.
- [ ] 4 Applied: I can read the laser settings of a real imaging or cytometry experiment and estimate the photon budget per pixel or per cell.
- [ ] 5 Explained: I can teach the rate-equation argument for inversion, the cavity and threshold, and why each biological instrument uses a laser rather than a lamp.

## References

[^up86]: [[University Physics (OpenStax)]], Volume 3, §8.6 "Lasers" (gain medium, power source and optical feedback; stimulated emission; metastable states and population inversion; amplification when stimulated emission exceeds absorption).
[^dill]: [[Molecular Driving Forces (Dill)]], 2nd ed., treatment of the Boltzmann distribution law (chapter numbers not verified).
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA values, exact in the SI: $h = 6.626\,070\,15 \times 10^{-34}$ J s, $c = 299\,792\,458$ m s⁻¹, $k = 1.380\,649 \times 10^{-23}$ J K⁻¹, $e = 1.602\,176\,634 \times 10^{-19}$ C.
[^alberts-mic]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of microscopy (confocal microscope: the specimen is illuminated point by point with a focused laser beam and a pinhole rejects out-of-focus light).
[^alberts-facs]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of cell separation (fluorescence-activated cell sorter: labelled cells pass one at a time through a laser beam, their fluorescence is measured and cells are sorted).
[^axelrod]: [[Axelrod 1981 - Cell-Substrate Contacts Illuminated by Total Internal Reflection Fluorescence]], *Journal of Cell Biology* 89(1):141-145 (evanescent wave of a totally internally reflected laser beam excites only fluorophores within one wavelength or less of the substrate).
[^shendure]: [[Shendure 2008 - Next-Generation DNA Sequencing]], *Nature Biotechnology* (cyclic-array sequencing: iterative cycles of enzymatic extension and imaging of a dense array of DNA features).
[^neuman]: [[Neuman 2004 - Optical Trapping]], *Review of Scientific Instruments* (optical trapping instruments: a focused laser beam traps a dielectric bead; calibration of trap stiffness and force).
[^nobel]: [[NobelPrize.org]], press release of the Nobel Prize in Physics 2018 (one half to Arthur Ashkin "for the optical tweezers and their application to biological systems", the other half jointly to Gérard Mourou and Donna Strickland for their method of generating high-intensity, ultra-short optical pulses).
[^fpbase]: [[FPbase]], EGFP entry (excitation maximum 488 nm, emission maximum 507 nm).
