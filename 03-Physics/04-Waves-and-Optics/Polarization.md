---
aliases:
  - Polarized Light
  - Linear Polarization
  - Circular Polarization
  - Malus's Law
  - Fluorescence Anisotropy
  - Polarisation
tags:
  - type/concept
  - domain/physics
  - domain/chemistry
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Electromagnetic Wave]]"
  - "[[Wave]]"
  - "[[Refraction]]"
  - "[[Complex Number]]"
related:
  - "[[Circular Dichroism]]"
  - "[[Fluorescence]]"
  - "[[Chirality]]"
  - "[[Interference]]"
  - "[[Fluorescence Microscopy]]"
  - "[[Stokes-Einstein Relation]]"
projects: []
sources:
  - "[[University Physics (OpenStax)]]"
  - "[[Organic Chemistry (OpenStax)]]"
  - "[[Lehninger Principles of Biochemistry (Nelson)]]"
  - "[[Principles of Fluorescence Spectroscopy (Lakowicz)]]"
---

# Polarization

> [!abstract]
> The electric field of light oscillates across the direction of travel; polarization is the path its tip follows, a line (linear) or a circle (circular). Polarizers select one direction, chiral molecules treat the two circular senses differently ([[Circular Dichroism]]), and tumbling fluorophores scramble the polarization they were excited with (fluorescence anisotropy).

## Definition

The **polarization** of light is the direction of its electric field $\vec E$, which oscillates perpendicular to the direction of travel ([[Electromagnetic Wave]]); light whose field keeps a fixed direction is **linearly polarized**, while ordinary sources emit **unpolarized** light, a mixture of random directions.[^up17] More generally, at a fixed point the tip of $\vec E$ traces an ellipse once per period: a line (**linear**), a circle (**circular**, two equal perpendicular components a quarter period apart) or an ellipse (**elliptical**). A **polarizer** transmits only the field component along its axis.[^up17]

## Why it matters

- **Protein secondary structure.** Chiral molecules absorb left and right circularly polarized light differently; the far-UV [[Circular Dichroism]] spectrum distinguishes α helix, β sheet and disordered chains, and follows unfolding.[^leh]
- **Binding assays from rotation.** A small fluorescent ligand tumbles fast and loses the polarization of its excitation; bound to a protein it tumbles slowly and keeps it. Measuring fluorescence anisotropy turns binding into a number that can be titrated (worked example, Exercise 5).[^lakowicz]
- **Chirality in the lab.** Enantiomers rotate plane-polarized light by equal angles in opposite directions; a racemic mixture does not rotate it ([[Chirality]]).[^os5]
- **Instruments.** Polarizers and retarders sit inside microscopes and spectrometers (the DIC optics of [[Interference]]), and anisotropy imaging adds a polarization channel to [[Fluorescence Microscopy]].

## Core (L2)

### Linear, circular, elliptical

For a wave travelling along $z$, write the transverse field with complex amplitudes ([[Complex Number]]):

$$\vec E(z, t) = \mathrm{Re}\left[\begin{pmatrix} E_x \\ E_y \end{pmatrix} e^{i(kz - \omega t)}\right].$$

> [!tip] In plain words
> The field swings along $x$ and along $y$ at the same time. The column gives the strength and the shift of each swing, the exponential is the oscillation they share, and Re keeps the real part, which is the actual field.

The pair $(E_x, E_y)$, normalized, is the **Jones vector**; only the ratio of the two amplitudes and their phase difference matter.

![[polarization-states-jones.svg]]

- **Linear**: components in phase, $(\cos\theta, \sin\theta)$: the field swings along a line at angle $\theta$ from $x$.
- **Circular**: equal amplitudes, quarter-period apart: $(1, i)/\sqrt2$ gives $E_x = \cos\omega t$, $E_y = \sin\omega t$ at $z = 0$, a field of constant length turning counterclockwise as seen facing the oncoming wave. $(1, -i)/\sqrt2$ turns the other way. In this note they are called $L$ and $R$. Handedness depends on whether one looks along or against the propagation and on the sign of the time factor, so check a text's definition before comparing signs of CD spectra.
- **Elliptical**: any other amplitude ratio or phase.

Two decompositions follow from adding Jones vectors, and they are the key to chiral optics:

$$\underbrace{\begin{pmatrix}1\\0\end{pmatrix}}_{\text{linear}} = \frac{1}{\sqrt2}\left[\underbrace{\tfrac{1}{\sqrt2}\begin{pmatrix}1\\ i\end{pmatrix}}_{L} + \underbrace{\tfrac{1}{\sqrt2}\begin{pmatrix}1\\ -i\end{pmatrix}}_{R}\right], \qquad \underbrace{\tfrac{1}{\sqrt2}\begin{pmatrix}1\\ i\end{pmatrix}}_{L} = \tfrac{1}{\sqrt2}\begin{pmatrix}1\\0\end{pmatrix} + \tfrac{i}{\sqrt2}\begin{pmatrix}0\\1\end{pmatrix}.$$

> [!tip] In plain words
> Add the two circular waves entry by entry: the top entries add up, the bottom ones, $i$ and $-i$, cancel, and only light along $x$ is left. The second equality builds circular light from two perpendicular waves; the $i$ is a quarter-period shift.

Linear light is an equal mix of the two circular senses; circular light is two perpendicular linear waves a quarter period apart.

### Polarizers and Malus's law

A polarizing filter transmits the component of $\vec E$ along its axis: an incident linear field of amplitude $E$ at angle $\theta$ to the axis leaves with amplitude $E\cos\theta$, so the intensity (proportional to amplitude squared) is[^up17]

$$I = I_0\cos^2\theta \qquad \text{(Malus's law)}.$$

> [!tip] In plain words
> The filter keeps the part of the field along its axis, a share $\cos\theta$, and the intensity is the square of that share. At 0° everything passes, at 60° a quarter, at 90° nothing.

Unpolarized light has all directions equally, and the average of $\cos^2\theta$ is $1/2$: a polarizer passes half of it, linearly polarized.[^up17] Two crossed polarizers pass nothing; a third one at 45° between them restores $\frac12 \times \frac14 = \frac18$ of the unpolarized intensity, because each filter projects the field onto a new axis (computed below). A circular wave passes any polarizer at half intensity, whatever its angle.

**Polarization by reflection.** Light reflected from a transparent surface is partly polarized, and completely so at **Brewster's angle**, $\tan\theta_b = n_2/n_1$:[^up17] from air onto glass of index 1.52,[^up13] $\theta_b = 56.7°$. A polarizer oriented across the reflected field removes the glare.

**Retarders.** A wave plate delays the field component along one of its axes relative to the other. A quarter-wave plate (delay $\pi/2$) with its axis at 45° to a linear input produces circular light; a half-wave plate rotates a linear polarization. This is how circular light is made from a linearly polarized source (Exercise 4).

### Bio: circular dichroism and optical rotation

A **chiral** medium interacts differently with $L$ and $R$, the two halves of linear light:

- **Different absorption**, $A_L \neq A_R$: this is **circular dichroism**, $\Delta A = A_L - A_R$. After the sample the two circular parts no longer have equal amplitudes, so the linear input comes out slightly **elliptical**. Proteins give characteristic far-UV CD spectra for α helices and β sheets, which is how CD estimates secondary structure and follows folding.[^leh] Methods and data analysis are in [[Circular Dichroism]].
- **Different speeds**, $n_L \neq n_R$: the two circular parts accumulate different phases, and their sum is still linear but **rotated** by half the phase difference: optical rotation, measured by polarimetry.[^os5]

### Bio: fluorescence anisotropy

Excite a solution of fluorophores with vertically polarized light. A molecule absorbs with a probability proportional to $\cos^2\theta$, $\theta$ the angle between its absorption dipole and the field, so the excited molecules are preferentially aligned with the field (**photoselection**), and their emission is polarized too unless they rotate before emitting.[^lakowicz] With $I_\parallel$ and $I_\perp$ the emission intensities through a polarizer parallel and perpendicular to the excitation, the **anisotropy** is[^lakowicz]

$$r = \frac{I_\parallel - I_\perp}{I_\parallel + 2I_\perp}.$$

> [!tip] In plain words
> The difference between the two brightnesses, divided by the total light emitted. The 2 is there because space has two perpendicular directions for each parallel one. With 3 and 1, the result is 2/5, or 0.4; with equal values, it is 0.

Its maximum for immobile molecules with parallel absorption and emission dipoles is $r_0 = 0.4$ (derived in L3); rotation during the excited-state lifetime $\tau$ lowers it according to the **Perrin equation**[^lakowicz]

$$r = \frac{r_0}{1 + \tau/\theta},$$

where $\theta$ is the rotational correlation time, which grows with molecular volume. Free dye ($\theta \ll \tau$): $r \approx 0$. Dye bound to a protein ($\theta \gtrsim \tau$): $r$ approaches $r_0$. That contrast is the basis of fluorescence polarization binding assays.[^lakowicz]

> [!tip] In plain words
> Compare how long the molecule stays excited, $\tau$, with how long it takes to turn, $\theta$. If they are equal, half of $r_0$ is left. If the molecule stays excited nine times longer than it takes to turn, a tenth is left.

## Advanced (L3)

### Jones calculus

Every linear, non-depolarizing optical element is a $2 \times 2$ complex matrix acting on the Jones vector, and a sequence of elements is the product of their matrices (rightmost first). An ideal polarizer at angle $\theta$ projects on $(\cos\theta, \sin\theta)$:

$$P(\theta) = \begin{pmatrix}\cos^2\theta & \cos\theta\sin\theta \\ \cos\theta\sin\theta & \sin^2\theta\end{pmatrix}, \qquad W(\delta) = \begin{pmatrix} e^{i\delta} & 0 \\ 0 & 1\end{pmatrix} \ \text{(retarder, fast axis along } y\text{)},$$

and a rotated element is $\mathcal R(\phi)\,M\,\mathcal R(-\phi)$. A Jones vector describes one fully polarized wave; light that is a random mixture of states (unpolarized, or fluorescence from many molecules) is described by intensities instead, which is why anisotropy is defined from intensities.

> [!tip] In plain words
> Each table turns the incoming light (its $x$ and $y$ parts) into the outgoing light. The polarizer keeps only the part along its axis. The retarder keeps all the light but delays the $x$ part, by a phase $\delta$, relative to the $y$ part.

In this algebra, optical rotation and CD are one line each (Exercise 2): unequal phases of $L$ and $R$ rotate a linear polarization, unequal amplitudes make it an ellipse with axis ratio $|t_L - t_R|/(t_L + t_R)$.

### Where $r_0 = 0.4$ comes from

For collinear absorption and emission dipoles, the excited population has density $\propto \cos^2\theta$ on the sphere, and a dipole at angle $\theta$ emits $I_\parallel \propto \cos^2\theta$ and, averaged over azimuth, $I_\perp \propto \frac12\sin^2\theta$. Then $r = (3\langle\cos^2\theta\rangle - 1)/2$, and

$$\langle\cos^2\theta\rangle = \frac{\int_0^\pi \cos^4\theta\sin\theta\,d\theta}{\int_0^\pi \cos^2\theta\sin\theta\,d\theta} = \frac{2/5}{2/3} = \frac35 \quad\Rightarrow\quad r_0 = \frac{3 \cdot \frac35 - 1}{2} = 0.4.$$

> [!tip] In plain words
> The average of $\cos^2\theta$ over the excited molecules: add up over all directions (∫), counting the most excited ones more, and divide by the total weight. It gives 3/5. Directions picked at random would give 1/3, hence an anisotropy of 0.

An angle $\beta$ between the two dipoles lowers it, $r_0 = 0.4\,(3\cos^2\beta - 1)/2$,[^lakowicz] so measured values outside $[-0.2, 0.4]$ signal a measurement artefact.

### Rotational correlation time

For a sphere of hydrodynamic volume $V$ in a solvent of viscosity $\eta$, $\theta = \eta V/(k_BT)$,[^lakowicz] the rotational analogue of the [[Stokes-Einstein Relation]]. With example values (water at 25 °C, $\eta = 0.89$ mPa s), a dye of radius 0.5 nm has $\theta \approx 0.1$ ns, a protein of radius 2.5 nm about 14 ns. For a lifetime of 4 ns, anisotropy rises from 0.011 to 0.31 on binding (computed below): a 30-fold signal from rotation alone. Anisotropies of a mixture add, weighted by the fraction of emitted light from each species,[^lakowicz] so the fraction bound can be read from $r$ when bound and free forms are equally bright.

## Mathematical representation

- Jones vector $\mathbf J = (E_x, E_y) \in \mathbb C^2$, $\|\mathbf J\|^2 \propto I$. Linear $(\cos\theta, \sin\theta)$; $L = (1, i)/\sqrt2$, $R = (1, -i)/\sqrt2$; $(1, 0) = (L + R)/\sqrt2$.
- Polarizer $P(\theta) = \mathbf u\mathbf u^{\mathsf T}$, $\mathbf u = (\cos\theta, \sin\theta)$; Malus $I = I_0\cos^2\theta$; unpolarized: $I_0/2$; Brewster $\tan\theta_b = n_2/n_1$; CD $\Delta A = A_L - A_R$; rotation $\Delta = (\phi_L - \phi_R)/2$.
- Anisotropy $r = (I_\parallel - I_\perp)/(I_\parallel + 2I_\perp)$, $r_0 = 0.4$; Perrin $r = r_0/(1 + \tau/\theta)$; $\theta = \eta V/(k_BT)$.

## Computational representation

Jones vectors are pairs of Python complex numbers and elements are $2 \times 2$ nested tuples; intensities are squared moduli.

```python
import cmath
import math

# Jones vectors (Ex, Ey) as complex pairs; matrices as ((a, b), (c, d)).
H = (1, 0)                                   # linear, along x
L = (1 / math.sqrt(2), 1j / math.sqrt(2))    # circular, (1, i)/sqrt 2
R = (1 / math.sqrt(2), -1j / math.sqrt(2))   # circular, opposite sense


def apply(m, v):
    return (m[0][0] * v[0] + m[0][1] * v[1], m[1][0] * v[0] + m[1][1] * v[1])


def intensity(v) -> float:
    return abs(v[0]) ** 2 + abs(v[1]) ** 2


def polarizer(theta_deg: float):
    """Ideal linear polarizer with its transmission axis at theta from x."""
    c, s = math.cos(math.radians(theta_deg)), math.sin(math.radians(theta_deg))
    return ((c * c, c * s), (c * s, s * s))


def wave_plate(retardance: float, axis_deg: float = 0.0):
    """Retarder delaying the field along the axis by `retardance` radians relative to the perpendicular one."""
    c, s = math.cos(math.radians(axis_deg)), math.sin(math.radians(axis_deg))
    e = cmath.exp(1j * retardance)
    return ((c * c * e + s * s, c * s * (e - 1)), (c * s * (e - 1), s * s * e + c * c))


# Malus's law and three polarizers
print("Malus:", [round(intensity(apply(polarizer(t), H)), 3) for t in (0, 30, 45, 60, 90)])
v = apply(polarizer(90), apply(polarizer(45), H))
print("crossed with a 45 deg polarizer between:", round(intensity(v), 3))
# a quarter-wave plate at 45 deg turns linear into circular
q = apply(wave_plate(math.pi / 2, 45), H)
print("QWP output |Ex|, |Ey|, phase difference (deg):",
      round(abs(q[0]), 3), round(abs(q[1]), 3), round(math.degrees(cmath.phase(q[1] / q[0])), 1))
# linear = sum of two circular waves; unequal absorption of L and R gives an ellipse (CD)
print("L + R:", tuple(round(abs(a + b), 3) for a, b in zip(L, R)))
for tl, tr in ((1.0, 1.0), (0.9, 1.0)):                       # amplitude transmissions (example)
    out = tuple(tl * a + tr * b for a, b in zip(L, R))
    ex, ey = abs(out[0]), abs(out[1])
    print(f"tL={tl}, tR={tr}: |Ex|={ex:.3f}, |Ey|={ey:.3f}, ellipticity atan(minor/major)={math.degrees(math.atan(ey / ex)):.2f} deg")


# fluorescence anisotropy and the Perrin equation (example values)
def anisotropy(i_par: float, i_perp: float) -> float:
    return (i_par - i_perp) / (i_par + 2 * i_perp)


def perrin(r0: float, tau_ns: float, theta_ns: float) -> float:
    return r0 / (1 + tau_ns / theta_ns)


def correlation_time_ns(radius_nm: float, eta_pa_s: float = 0.89e-3, temp_k: float = 298.0) -> float:
    """Rotational correlation time eta V / (kB T) of a sphere of hydrodynamic radius r."""
    volume = 4 / 3 * math.pi * (radius_nm * 1e-9) ** 3
    return eta_pa_s * volume / (1.380649e-23 * temp_k) * 1e9


print("r from I_par=1200, I_perp=700:", round(anisotropy(1200, 700), 3))
for name, radius in (("free dye", 0.5), ("dye on a protein", 2.5)):
    theta = correlation_time_ns(radius)
    print(f"{name}: theta = {theta:.2f} ns, r = {perrin(0.4, 4.0, theta):.3f}")
```

```text
Malus: [1.0, 0.75, 0.5, 0.25, 0.0]
crossed with a 45 deg polarizer between: 0.25
QWP output |Ex|, |Ey|, phase difference (deg): 0.707 0.707 90.0
L + R: (1.414, 0.0)
tL=1.0, tR=1.0: |Ex|=1.414, |Ey|=0.000, ellipticity atan(minor/major)=0.00 deg
tL=0.9, tR=1.0: |Ex|=1.344, |Ey|=0.071, ellipticity atan(minor/major)=3.01 deg
r from I_par=1200, I_perp=700: 0.192
free dye: theta = 0.11 ns, r = 0.011
dye on a protein: theta = 14.16 ns, r = 0.312
```

The 0.25 is for an input already polarized along $x$: unpolarized light loses another factor 2 at the first polarizer, hence $1/8$. The 10 % amplitude difference between $L$ and $R$ is exaggerated for visibility (real CD signals are far smaller); it already turns linear light into an ellipse with axes 0.071 and 1.344.

## Worked example

> [!example] A fluorescence polarization binding assay (invented values)
> A fluorescent peptide (lifetime 4 ns, radius about 0.5 nm) binds a protein of radius about 2.5 nm.
> 1. **Free tracer.** $\theta = \eta V/(k_BT) = 0.89 \times 10^{-3} \times \frac43\pi(0.5 \times 10^{-9})^3 / (1.38 \times 10^{-23} \times 298) = 0.11$ ns, so $r = 0.4/(1 + 4/0.11) = 0.011$.
> 2. **Bound tracer.** $\theta = 14$ ns, $r = 0.4/(1 + 4/14) = 0.31$.
> 3. **Measurement.** A well reads $I_\parallel = 1200$, $I_\perp = 700$: $r = 500/2600 = 0.192$.
> 4. **Fraction bound** (equal brightness assumed): $f = (0.192 - 0.011)/(0.312 - 0.011) = 0.60$.
> 5. **Titration.** Repeating step 4 over protein concentrations gives a binding curve, whose midpoint is the dissociation constant (Exercise 5). No separation of bound from free is needed: the readout is a ratio of intensities in the same well.

## Common misconceptions

> [!warning] "Adding a polarizer can only remove light"
> Each polarizer removes light, yet two crossed polarizers pass nothing while three (0°, 45°, 90°) pass one eighth of unpolarized light. A polarizer does not filter a fixed population of "photons of the right angle": it projects the field onto its axis, creating a new polarization state.

> [!warning] "Circular polarization is a different kind of light"
> Circular and linear light are superpositions of each other (Core). That equivalence is why a CD sample turns linear light slightly elliptical: it unbalances the two circular halves.

> [!warning] "Anisotropy measures the size of a molecule"
> It measures rotation **relative to the lifetime**: by Perrin, $r$ depends on $\tau/\theta$. A long-lived dye can show low anisotropy on a large protein, a short-lived one high anisotropy on a small peptide. Flexible linkers that let the dye spin on its own also lower $r$.

## Exercises

> [!question] Exercise 1 (L2)
> Unpolarized light of intensity 100 (arbitrary units) crosses a polarizer, then a second polarizer at 30°, 60° and 90° to the first. Give the transmitted intensities. Then insert a third polarizer at 45° between two crossed ones.

> [!success]- Solution
> After the first: 50, linearly polarized. Malus: $50\cos^2 30° = 37.5$, $50\cos^2 60° = 12.5$, $0$ at 90°. With a 45° polarizer between crossed ones: $50 \times \cos^2 45° \times \cos^2 45° = 12.5$, one eighth of the input.

> [!question] Exercise 2 (L2)
> Using Jones vectors, show that linear light along $x$ is $(L + R)/\sqrt2$. If a sample transmits $L$ with amplitude $t_L$ and $R$ with $t_R$, what comes out? What if both are transmitted fully but delayed by different phases?

> [!success]- Solution
> $L + R = \frac{1}{\sqrt2}(2, 0)$, so $(1, 0) = (L + R)/\sqrt2$. Output: $\frac12(t_L + t_R,\ i(t_L - t_R))$, two perpendicular components a quarter period apart with unequal sizes, an ellipse: circular dichroism. With phases only, $\frac12(e^{i\phi_L} + e^{i\phi_R},\ i(e^{i\phi_L} - e^{i\phi_R})) = e^{i\bar\phi}(\cos\Delta, -\sin\Delta)$, still linear, rotated by $\Delta = (\phi_L - \phi_R)/2$: optical rotation.

> [!question] Exercise 3 (L3)
> A sample gives $I_\parallel = 1200$ and $I_\perp = 700$ with a dye of lifetime 4 ns and $r_0 = 0.4$. Compute $r$, then the rotational correlation time from Perrin, and the hydrodynamic radius in water at 25 °C ($\eta = 0.89$ mPa s, example value).

> [!success]- Solution
> $r = 0.192$. Perrin: $1 + \tau/\theta = r_0/r = 2.08$, so $\theta = 4/1.08 = 3.7$ ns. $V = \theta k_BT/\eta = 3.7 \times 10^{-9} \times 4.11 \times 10^{-21}/0.89 \times 10^{-3} = 1.7 \times 10^{-26}$ m³, radius $(3V/4\pi)^{1/3} = 1.6$ nm. If the sample is a mixture of free and bound tracer, this radius is an average with no physical meaning: interpret $r$ as a fraction bound instead.

> [!question] Exercise 4 (L3, Python)
> With `polarizer` and `wave_plate` from the Computational representation, send linear light along $x$ through a quarter-wave plate at 45°, then through a polarizer at angles 0° to 180° in steps of 30°. Show that the intensity does not depend on the angle, then replace the quarter-wave plate by a half-wave plate ($\delta = \pi$) and find where the light now points.

> [!success]- Solution
> ```python
> q = apply(wave_plate(math.pi / 2, 45), H)
> print([round(intensity(apply(polarizer(t), q)), 3) for t in range(0, 181, 30)])
> h = apply(wave_plate(math.pi, 45), H)
> print([round(intensity(apply(polarizer(t), h)), 3) for t in range(0, 181, 30)])
> ```
> ```text
> [0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5]
> [0.0, 0.25, 0.75, 1.0, 0.75, 0.25, 0.0]
> ```
> After the quarter-wave plate the light is circular: every polarizer angle passes one half. After the half-wave plate the light is linear again (Malus pattern, zero at 0° and 180°) but rotated to 90°: a half-wave plate at 45° flips $x$ into $y$, the reflection of the input across the plate's axis.

> [!question] Exercise 5 (L3, Python)
> Simulate an anisotropy titration: tracer bound fraction $f = P/(K_d + P)$ (protein in excess), $r = f\,r_b + (1 - f)\,r_f$ with $r_f = 0.011$ and $r_b = 0.312$, true $K_d = 50$ nM, Gaussian noise of standard deviation 0.005 (all invented). Fit $K_d$ by least squares on a logarithmic grid.

> [!success]- Solution
> ```python
> import math
> import random
>
> R_FREE, R_BOUND = 0.011, 0.312                        # from the Perrin example above
> random.seed(1)
> protein_nm = [0, 5, 10, 20, 50, 100, 200, 500, 1000]  # invented titration, protein in excess
> true_kd = 50.0                                         # invented
>
>
> def model(p: float, kd: float) -> float:
>     f = p / (kd + p)                                   # fraction of tracer bound
>     return f * R_BOUND + (1 - f) * R_FREE              # anisotropies add, weighted by fraction
>
>
> data = [model(p, true_kd) + random.gauss(0, 0.005) for p in protein_nm]
> grid = [10 ** (k / 200) for k in range(0, 801)]        # Kd from 1 to 10^4 nM, log-spaced
> sse = {kd: sum((r - model(p, kd)) ** 2 for p, r in zip(protein_nm, data)) for kd in grid}
> best = min(sse, key=sse.get)
> print("data:", [round(r, 3) for r in data])
> print(f"fitted Kd = {best:.1f} nM (true {true_kd})")
> ```
> ```text
> data: [0.017, 0.046, 0.061, 0.093, 0.156, 0.212, 0.247, 0.277, 0.299]
> fitted Kd = 52.5 nM (true 50.0)
> ```
> The anisotropy is halfway between $r_f$ and $r_b$ at $P = K_d$, so the curve's midpoint reads $K_d$ directly. A confidence interval for $K_d$ comes from [[Nonlinear Least Squares]]. If bound tracer were brighter than free, the fraction-weighted model would bias $K_d$: correct with the brightness ratio.

## Mastery checklist

- [ ] 1 Recognized: I can define linear, circular and unpolarized light, a polarizer, Malus's law and fluorescence anisotropy.
- [ ] 2 Understood: I can explain why linear light is a sum of two circular waves and how that underlies circular dichroism and optical rotation.
- [ ] 3 Practiced: I can compute polarizer chains, Brewster angles and anisotropies, and propagate Jones vectors through wave plates in Python.
- [ ] 4 Applied: I can analyse a real fluorescence polarization titration and extract a $K_d$, stating the brightness assumption.
- [ ] 5 Explained: I can derive $r_0 = 0.4$, explain the Perrin equation and its limits (mixtures, flexible linkers), and the conventions behind CD signs.

## References

[^up17]: [[University Physics (OpenStax)]], Volume 3, §1.7 "Polarization" (polarization as the direction of the electric field; unpolarized light; polarizing filters transmit the component along their axis, amplitude $E\cos\theta$ and Malus's law $I = I_0\cos^2\theta$; polarization by reflection and Brewster's angle $\tan\theta_b = n_2/n_1$).
[^up13]: [[University Physics (OpenStax)]], Volume 3, §1.3 "Refraction" (indices of refraction: water 1.333, crown glass 1.52).
[^os5]: [[Organic Chemistry (OpenStax)]], ch. 5 "Stereochemistry at Tetrahedral Centers" (optical activity: enantiomers rotate plane-polarized light by equal angles in opposite directions; racemic mixtures do not rotate it).
[^leh]: [[Lehninger Principles of Biochemistry (Nelson)]], 8th ed. (2021), treatment of protein secondary structure (circular dichroism spectroscopy: chiral molecules absorb left- and right-circularly polarized light differently; far-UV spectra of α helix and β conformation; use to follow denaturation) (chapter numbers not verified).
[^lakowicz]: [[Principles of Fluorescence Spectroscopy (Lakowicz)]], 3rd ed. (2006), treatment of fluorescence anisotropy (photoselection, definition of $r$ from parallel and perpendicular intensities, fundamental anisotropy, Perrin equation, rotational correlation time of a sphere, additivity of anisotropies, binding assays).
