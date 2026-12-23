---
aliases:
  - Faraday's Law
  - Faraday's Law of Induction
  - Lenz's Law
  - Induced EMF
  - Nuclear Induction
  - Induction électromagnétique
  - Loi de Faraday
tags:
  - type/concept
  - domain/physics
  - domain/chemistry
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Magnetic Field]]"
  - "[[Electric Potential]]"
  - "[[Electric Current]]"
  - "[[Lorentz Force]]"
  - "[[Integral]]"
related:
  - "[[Nuclear Magnetic Resonance Spectroscopy]]"
  - "[[Spectroscopy]]"
  - "[[Boltzmann Distribution]]"
  - "[[Fast Fourier Transform]]"
  - "[[Ohm's Law]]"
  - "[[RC Circuit]]"
  - "[[Harmonic Oscillator]]"
projects: []
sources:
  - "[[University Physics (OpenStax)]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
  - "[[Bloch 1946 - Nuclear Induction]]"
  - "[[Organic Chemistry (OpenStax)]]"
  - "[[Wikus 2022 - Commercial Gigahertz-Class NMR Magnets]]"
  - "[[Chemistry 2e (OpenStax)]]"
---

# Electromagnetic Induction

> [!abstract]
> A changing magnetic flux through a loop drives a voltage around it (Faraday's law), directed so as to oppose the change (Lenz's law); in an NMR spectrometer, the magnetization of the sample's nuclei precesses after a pulse and induces in a coil the voltage that becomes the spectrum.

## Definition

The **magnetic flux** through a surface $S$ bounded by a loop is $\Phi_B = \int_S \mathbf B \cdot d\mathbf A$, in webers (1 Wb = 1 T m²). **Faraday's law**: when $\Phi_B$ changes, an electromotive force (emf, a voltage around the loop) appears,
$$\mathcal{E} = -\frac{d\Phi_B}{dt}, \qquad \mathcal{E} = -N\frac{d\Phi_B}{dt} \text{ for a coil of } N \text{ turns}.$$

> [!tip] In plain words
> $d\Phi_B/dt$ is how fast the amount of field passing through the loop changes. Change it twice as fast and the voltage doubles. Each turn of a coil adds the same share: a flux falling by 0.01 Wb in 0.1 s gives 0.1 V per turn.

**Lenz's law** fixes the sign: the induced current flows in the direction whose own magnetic field opposes the change of flux.[^upind] A static field, however strong, induces nothing; only change does.

## Why it matters

- **The NMR signal is an induced voltage.** Nuclear magnetization precessing in the magnet produces a radio-frequency voltage in a pickup coil, the principle Bloch called nuclear induction, demonstrated on the protons of water in 1946.[^bloch] The NMR spectra used to solve structures are built from this voltage ([[Nuclear Magnetic Resonance Spectroscopy]]).
- **Why spectrometers chase field strength.** The induced voltage grows as the square of the field (derived below), a gain that adds to the better resolution of high fields ([[Magnetic Field]]).
- **Processing NMR data.** The recorded signal is a sum of decaying oscillations; turning it into a spectrum is a Fourier transform ([[Fast Fourier Transform]]), and its sampling rate and duration set the spectral width and resolution (Exercise 4).
- **Generators and eddy currents.** Rotating coils in magnets generate electrical power, and fast-changing fields induce electric fields and currents in conductors,[^upind] ionic solutions and tissue included (Exercise 5).

## Core (L2)

**Three ways to change a flux.** For a flat loop of area $A$ in a uniform field at angle $\theta$ to its normal, $\Phi_B = BA\cos\theta$. The flux changes if $B$ changes, if $A$ changes, or if the loop rotates.[^upind] A coil of $N$ turns spinning at angular frequency $\omega$ has $\theta = \omega t$, so
$$\mathcal{E}(t) = NBA\omega\sin\omega t:$$
a sinusoidal voltage whose amplitude is proportional to the frequency. 100 turns of 10 cm² at 50 Hz in 0.5 T give 15.7 V (Computational representation).

> [!tip] In plain words
> As the coil turns, the flux through it rises and falls, and the voltage swings from plus to minus. Turns, field, area and speed all multiply the swing. Spinning twice as fast gives twice the voltage and twice as many swings per second.

**Lenz's law is energy conservation.** If the induced current reinforced the change, it would increase the flux further and run away, creating energy from nothing. Opposing the change means that work must be done (turning the generator, moving the magnet) to drive the current, and that work becomes the electrical energy dissipated in the circuit ([[Ohm's Law]]).[^upind]

**Bio: how precessing nuclear magnetization produces the NMR signal.**

1. **Magnetization.** A proton in a field $B_0$ has two spin orientations, aligned and opposed, separated in energy by $\Delta E = h\nu_0 = \hbar\gamma B_0$, with $\nu_0 = \gamma B_0/2\pi$ the resonance frequency.[^orgchem] For ¹H, $\gamma/2\pi \approx 42.577$ MHz T⁻¹, so a "600 MHz" magnet is 14.09 T.[^nist] The [[Boltzmann Distribution]] slightly favours the aligned state: the fractional excess is $\tanh(\Delta E/2k_BT) \approx 4.8 \times 10^{-5}$ at 14.09 T and 25 °C (computed below). This tiny excess, summed over the $6.7 \times 10^{28}$ protons per m³ of water,[^c2e] makes a net magnetization $M_0$ along $B_0$.
2. **Precession.** A radio-frequency pulse tips $M$ into the plane perpendicular to $B_0$; there it precesses around $B_0$ at $\omega_0 = \gamma B_0$, like a magnet spinning about the field axis.
3. **Induction.** A coil whose axis lies in that plane sees a flux $\Phi(t) \propto M\cos\omega_0 t$, which oscillates at $\omega_0$: Faraday's law turns it into an emf at the resonance frequency.[^bloch] The rotating magnetization is the generator's rotating coil turned inside out.
4. **Decay.** The spins of a sample gradually fall out of phase and $M$ in the plane shrinks, so the voltage is a decaying oscillation, the **free induction decay** (FID), written with a decay time $T_2$. Nuclei in different chemical environments precess at slightly different frequencies (chemical shifts, in ppm of $\nu_0$);[^orgchem] the FID is their sum, and a Fourier transform separates them into the spectrum (Exercise 4).

![[nmr-induction-precession-fid.svg]]

**Why the signal scales as $B_0^2$.** The magnetization is proportional to the population excess, hence to $B_0$ (for $\Delta E \ll k_BT$); the induced emf is $N\,d\Phi/dt$, proportional to $M_0$ times the precession frequency $\omega_0 \propto B_0$. Doubling the field, from 600 MHz to 1.2 GHz, multiplies the induced voltage by 4. (The signal-to-noise ratio grows less, because noise also changes with frequency; it is not modelled here.)

## Advanced (L3)

**Induced electric fields.** Faraday's law does not need a wire: a changing magnetic field creates an electric field whose circulation around any closed path is $\oint \mathbf E\cdot d\boldsymbol\ell = -d\Phi_B/dt$.[^upind] For a uniform field changing at rate $dB/dt$, symmetry around a circle of radius $r$ gives $E\cdot 2\pi r = \pi r^2\,dB/dt$, so $E = \frac{r}{2}\frac{dB}{dt}$. This field is not the gradient of a potential (its circulation is not zero), which is why "emf" and "voltage" differ for induced fields. In a conductor, including a salty solution or tissue, it drives currents (Exercise 5).

**Size of the NMR emf.** For a coil of $N$ turns and cross-section $A$ tightly wound around a long sample with transverse magnetization $M_0$, the flux per turn is at most about $\mu_0 M_0 A$, so $\mathcal{E}_\text{max} \approx N\omega_0\mu_0 M_0 A$. For water at 600 MHz in an assumed 5-turn coil of radius 2.5 mm, this ideal bound is about 20 mV (computed below); real coils couple less well, the sample of interest is usually a dilute solute rather than water, and the useful signal is far smaller. The physics nonetheless explains the sensitivity problem of NMR in one line: the polarization is $\sim 10^{-5}$.

## Mathematical representation

$$\Phi_B = \int_S \mathbf B\cdot d\mathbf A, \qquad \mathcal{E} = \oint \mathbf E\cdot d\boldsymbol\ell = -N\frac{d\Phi_B}{dt}, \qquad \omega_0 = \gamma B_0,$$
$$M_0 = n\,\frac{\gamma\hbar}{2}\tanh\!\left(\frac{\gamma\hbar B_0}{2k_BT}\right) \approx \frac{n\gamma^2\hbar^2 B_0}{4k_BT}, \qquad s(t) = \mathcal{E}_0\cos(\omega_0 t + \varphi)\,e^{-t/T_2}.$$

> [!tip] In plain words
> The flux adds up (∫) the field crossing every small patch of the surface. ∮ adds up around the closed loop: the voltage along the wire, set by how fast the flux changes. The rate $\omega_0$ at which the spins turn follows the field $B_0$.
>
> $M_0$ measures the slight surplus of spins aligned with the field. tanh first grows in proportion, then levels off at 1; the short form keeps the proportional part, valid when magnetic energy is tiny next to $k_BT$. $s(t)$ is a ringing that fades.

$\mathbf B$: magnetic field (T); $d\mathbf A$: oriented surface element (m²); $N$: number of turns; $\gamma$: gyromagnetic ratio (s⁻¹ T⁻¹); $\hbar = h/2\pi$; $n$: number of spins per volume (m⁻³); $M_0$: equilibrium magnetization (A/m); $s(t)$: FID with amplitude $\mathcal{E}_0$, phase $\varphi$ and decay time $T_2$. The Fourier transform of $e^{i\omega_0 t}e^{-t/T_2}$ is a peak at $\omega_0$ of half-width $1/(\pi T_2)$ in hertz: fast decay, broad line.

## Computational representation

Constants: $h$ and $k_B$ exact, $\mu_0$ and $\gamma_p$ rounded CODATA values;[^nist] water at 1.0 g/mL and 18.015 g/mol.[^c2e]

```python
import math

H = 6.62607015e-34               # J s, Planck constant (exact)
HBAR = H / (2 * math.pi)
K_B = 1.380649e-23               # J K^-1 (exact)
N_A = 6.02214076e23              # mol^-1 (exact)
MU0 = 1.25663706e-6              # N A^-2, vacuum magnetic permeability (CODATA, rounded)
GAMMA_P = 2 * math.pi * 42.577e6 # s^-1 T^-1, proton gyromagnetic ratio (CODATA, rounded)


def generator_emf(n_turns, b, area, freq):
    """Amplitude (V) of the emf of a coil rotating at freq (Hz) in a uniform field b (T)."""
    return n_turns * b * area * 2 * math.pi * freq


print(f"generator: {generator_emf(100, 0.5, 10e-4, 50):.1f} V")

n_h = 2 * 1000 / 18.015 * N_A * 1000          # protons per m^3 in water (1.0 g/mL, M = 18.015 g/mol)
T = 298.15
for nu_mhz in (400, 600, 1200):
    b0 = nu_mhz * 1e6 / (GAMMA_P / (2 * math.pi))
    pol = math.tanh(GAMMA_P * HBAR * b0 / (2 * K_B * T))   # (N_up - N_down) / N for spin 1/2
    m0 = n_h * (GAMMA_P * HBAR / 2) * pol       # A/m
    area = math.pi * (2.5e-3) ** 2              # coil cross-section, assumed
    emf = 5 * GAMMA_P * b0 * MU0 * m0 * area    # 5 turns, ideal coupling (upper bound)
    print(f"{nu_mhz:5d} MHz: B0 = {b0:5.2f} T, polarization = {pol:.2e}, M0 = {m0:.3e} A/m, emf <= {emf * 1e3:.2f} mV")
print(f"n_H = {n_h:.3e} m^-3")
```

```text
generator: 15.7 V
  400 MHz: B0 =  9.39 T, polarization = 3.22e-05, M0 = 3.036e-02 A/m, emf <= 9.41 mV
  600 MHz: B0 = 14.09 T, polarization = 4.83e-05, M0 = 4.554e-02 A/m, emf <= 21.18 mV
 1200 MHz: B0 = 28.18 T, polarization = 9.66e-05, M0 = 9.108e-02 A/m, emf <= 84.72 mV
n_H = 6.686e+28 m^-3
```

From 600 to 1200 MHz the bound grows by $84.72/21.18 = 4.0$: the $B_0^2$ law. The fields agree with the published 23.5 T for 1.0 GHz and 28.2 T for 1.2 GHz magnets.[^wikus]

## Worked example

> [!example] The protons of water in a 600 MHz spectrometer (25 °C)
> 1. **Field**: $B_0 = 600 \times 10^6/42.577 \times 10^6 = 14.09$ T.
> 2. **Energy gap versus thermal energy**: $\Delta E = h\nu_0 = 6.626 \times 10^{-34} \times 6 \times 10^8 = 3.98 \times 10^{-25}$ J; $k_BT = 4.12 \times 10^{-21}$ J. Ratio $9.7 \times 10^{-5}$: the spins are almost randomly oriented.
> 3. **Excess**: $\tanh(\Delta E/2k_BT) \approx 4.8 \times 10^{-5}$, about 5 protons in 100,000.
> 4. **Magnetization**: $M_0 = n\,(\gamma\hbar/2) \times 4.8 \times 10^{-5}$ with $n = 6.69 \times 10^{28}$ m⁻³ and $\gamma\hbar/2 = 1.41 \times 10^{-26}$ J/T: $M_0 = 0.046$ A/m. For comparison, a field of 14 T corresponds to $B_0/\mu_0 \approx 1.1 \times 10^7$ A/m: the sample's magnetization is a few parts per billion of it.
> 5. **Signal**: after a 90° pulse, $M_0$ precesses at 600 MHz; through Faraday's law, the coil voltage oscillates at 600 MHz with an amplitude proportional to $\omega_0 M_0$, and decays as the spins dephase.

## Common misconceptions

> [!warning] "A strong magnet induces a voltage in the coil"
> A constant flux induces nothing, however large. The NMR coil sees a signal only while the magnetization rotates in the transverse plane, after a pulse.

> [!warning] "Most nuclear spins align with the NMR field"
> At 14 T and room temperature the excess is about $5 \times 10^{-5}$ (Worked example). NMR detects the small net magnetization of an almost random population, which is why it needs concentrated samples and signal averaging.

> [!warning] "The minus sign in Faraday's law is a convention"
> It encodes energy conservation (Lenz's law): an induced current that reinforced its cause would create energy from nothing.

## Exercises

> [!question] Exercise 1 (L2)
> A conducting loop of 10 cm² lies perpendicular to the field of a magnet that is ramped from 0 to 1.5 T in 10 s. Compute the emf. In which direction does the current flow relative to the magnet's own current?

> [!success]- Solution
> $\mathcal{E} = A\,\Delta B/\Delta t = 10^{-3} \times 1.5/10 = 1.5 \times 10^{-4}$ V $= 0.15$ mV. By Lenz's law the induced current makes a field opposing the increase, so it circulates opposite to the magnet's winding current.

> [!question] Exercise 2 (L2)
> A generator coil has 100 turns of 10 cm² and rotates at 50 Hz in 0.5 T. Give the emf amplitude, and what happens to it if the rotation speed doubles.

> [!success]- Solution
> $\mathcal{E}_0 = NBA\omega = 100 \times 0.5 \times 10^{-3} \times 2\pi \times 50 = 15.7$ V. Doubling $\omega$ doubles both the frequency and the amplitude (31.4 V), because $d\Phi/dt$ is proportional to the speed of change.

> [!question] Exercise 3 (L2)
> Compare a 400 MHz and a 1.2 GHz spectrometer: ratio of fields, of polarizations, and of induced emf for the same sample and coil. Check with the printed output.

> [!success]- Solution
> Fields 9.39 T and 28.18 T: ratio 3. Polarization $\propto B_0$: ratio 3 ($9.66 \times 10^{-5}/3.22 \times 10^{-5}$). Emf $\propto M_0\,\omega_0 \propto B_0^2$: ratio 9 ($84.72/9.41 = 9.0$).

> [!question] Exercise 4 (L3, Python)
> Simulate an FID (invented data) containing two proton signals at 120 Hz and 300 Hz from the reference frequency, amplitudes 1 and 0.5, $T_2 = 0.5$ s, sampled at 2000 Hz for 2 s. Recover the frequencies with a Fourier transform and convert them to ppm at 600 MHz. What sets the line width and the frequency resolution?

> [!success]- Solution
> ```python
> import numpy as np
>
> fs, t_acq = 2000.0, 2.0
> t = np.arange(0, t_acq, 1 / fs)
> offsets, amps, t2 = (120.0, 300.0), (1.0, 0.5), 0.5
> fid = sum(a * np.exp(2j * np.pi * f * t) for a, f in zip(amps, offsets)) * np.exp(-t / t2)
> spectrum = np.abs(np.fft.fft(fid))
> freqs = np.fft.fftfreq(len(t), 1 / fs)
> peaks = []
> for i in np.argsort(spectrum)[::-1]:
>     if all(abs(freqs[i] - p) > 10 for p in peaks):
>         peaks.append(freqs[i])
>     if len(peaks) == 2:
>         break
> for p in sorted(peaks):
>     print(f"peak at {p:.1f} Hz = {p / 600:.3f} ppm at 600 MHz")
> print(f"linewidth 1/(pi T2) = {1 / (np.pi * t2):.2f} Hz, FFT grid = {1 / t_acq:.1f} Hz")
> ```
> Output: peaks at 120.0 Hz (0.200 ppm) and 300.0 Hz (0.500 ppm); line width 0.64 Hz; grid 0.5 Hz. Offsets in hertz divided by the spectrometer frequency in MHz give ppm,[^orgchem] the same at any field. The line width is set by $T_2$ (faster decay, broader peak); the grid spacing by the acquisition time $1/t_\text{acq}$; the spectral width by the sampling rate ($\pm f_s/2$ for this complex signal). The simulation works directly with offsets from the reference frequency, as if the 600 MHz carrier had been removed.

> [!question] Exercise 5 (L3)
> During fast imaging, the field in a scanner changes at an assumed 20 T/s, uniform over the body. Estimate the induced electric field around a loop of tissue of radius 10 cm, and explain why it is a circulating field rather than a potential difference.

> [!success]- Solution
> $E = \frac{r}{2}\frac{dB}{dt} = 0.05 \times 20 = 1.0$ V/m, along circles around the field axis. Its circulation, $E \cdot 2\pi r = \pi r^2\, dB/dt$, is not zero, so it cannot be written as $-\nabla\phi$: going once around the loop gains energy, which is what drives eddy currents in tissue and metal.[^upind]

## Mastery checklist

- [ ] 1 Recognized: I can state Faraday's and Lenz's laws and define magnetic flux.
- [ ] 2 Understood: I can explain the three ways to change a flux and why the minus sign expresses energy conservation.
- [ ] 3 Practiced: I can compute emfs of loops and generators, the polarization and magnetization of a proton sample, and Fourier-transform a simulated FID.
- [ ] 4 Applied: I processed a real NMR FID (from a public deposition) into a spectrum and read its acquisition parameters.
- [ ] 5 Explained: I can teach how a precessing magnetization becomes an induced voltage, why the signal scales as $B_0^2$, and why NMR is insensitive.

## References

[^upind]: [[University Physics (OpenStax)]], Volume 2, treatment of electromagnetic induction (magnetic flux, Faraday's law, Lenz's law, motional emf, induced electric fields, eddy currents, electric generators) (chapter number not verified).
[^bloch]: [[Bloch 1946 - Nuclear Induction]], *Physical Review* 70:460-474 (precessing nuclear moments induce a radio-frequency voltage in a pickup coil; first detection on the protons of water in 1946 with Hansen and Packard).
[^orgchem]: [[Organic Chemistry (OpenStax)]], treatment of nuclear magnetic resonance spectroscopy (nuclear spins aligned with or against an applied field, energy difference proportional to the field, chemical shifts in ppm of the spectrometer frequency) (chapter numbers not verified).
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA: Planck and Boltzmann constants (exact since the 2019 SI), vacuum magnetic permeability, proton gyromagnetic ratio ($\gamma_p/2\pi \approx 42.577$ MHz T⁻¹).
[^wikus]: [[Wikus 2022 - Commercial Gigahertz-Class NMR Magnets]], *Superconductor Science and Technology* 35:033001 (1.0 GHz at 23.5 T, 1.2 GHz at 28.2 T).
[^c2e]: [[Chemistry 2e (OpenStax)]], density of water (about 1.0 g/mL) and standard atomic weights (H 1.008, O 15.999).
