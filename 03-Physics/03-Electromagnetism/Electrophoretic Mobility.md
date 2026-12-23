---
aliases:
  - Mobility (Electrophoresis)
  - Electrophoretic Velocity
  - Drift Velocity
  - Mobilité électrophorétique
tags:
  - type/concept
  - domain/physics
  - domain/biology
  - domain/chemistry
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Electric Field]]"
  - "[[Electric Charge]]"
  - "[[Stokes' Law]]"
  - "[[Viscosity]]"
  - "[[Newton's Laws of Motion]]"
related:
  - "[[Gel Electrophoresis]]"
  - "[[Isoelectric Point]]"
  - "[[Diffusion]]"
  - "[[Stokes-Einstein Relation]]"
  - "[[Debye Length]]"
  - "[[Gauss's Law]]"
  - "[[Sanger Sequencing]]"
  - "[[DNA]]"
projects: []
sources:
  - "[[Biochemistry (Berg)]]"
  - "[[University Physics (OpenStax)]]"
  - "[[Physical Biology of the Cell (Phillips)]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
  - "[[Stellwagen 1997 - The Free Solution Mobility of DNA]]"
  - "[[Lee 2012 - Agarose Gel Electrophoresis for the Separation of DNA Fragments]]"
  - "[[Watson 1953 - Molecular Structure of Nucleic Acids]]"
---

# Electrophoretic Mobility

> [!abstract]
> A charged molecule in a field quickly reaches the speed at which the electric force is balanced by viscous drag, $v = \mu E$; the mobility $\mu$ is charge over friction, and because both grow with length for DNA, DNA fragments separate by size only when a gel adds a size-dependent obstacle.

## Definition

The **electrophoretic mobility** $\mu$ of a particle is its drift velocity per unit field, $v = \mu E$, in m² V⁻¹ s⁻¹ (often quoted in cm² V⁻¹ s⁻¹). For a particle of charge $q$ and frictional coefficient $f$, the electric force $qE$ is balanced by the drag $fv$, so $v = qE/f$ and $\mu = q/f$: the mobility grows with charge and falls with friction, which depends on size and shape.[^berg] Its sign is that of the charge: negative particles such as DNA move toward the anode.

## Why it matters

- **Gels and capillaries.** Every electrophoretic separation (agarose and polyacrylamide gels, capillary sequencers, fragment analyzers) is a mobility measurement; band positions and peak times are converted to sizes through calibration ([[Gel Electrophoresis]], [[Sanger Sequencing]]).
- **Why size separation needs a sieve.** In free solution, DNA fragments from about 400 bp to 48.5 kbp all have the same mobility.[^stellwagen] Size information exists only because the gel or polymer makes mobility depend on length.[^lee]
- **Proteins by charge or by mass.** Native gels and isoelectric focusing use the charge in $\mu = q/f$ ([[Isoelectric Point]]); SDS gels make charge proportional to mass so that only the sieve acts.[^berg]
- **Expected run times.** $v = \mu E$ predicts how long a run takes and how far bands go, which is the first check when a gel or capillary run looks wrong.

```mermaid
flowchart TD
    A["Field E on charge q"] --> B["Electric force qE"]
    C["Viscous drag f v"] --> D["Steady state in picoseconds:<br/>v = (q/f) E = mu E"]
    B --> D
    D --> E{"Medium"}
    E -->|"free solution"| F["DNA: q and f both grow with length<br/>mu constant above ~400 bp"]
    E -->|"sieving gel or polymer"| G["Friction grows faster with length<br/>mu falls with size: separation"]
    E -->|"native protein, pH gradient"| H["q depends on pH<br/>mu = 0 at the isoelectric point"]
```

## Core (L2)

**Force balance.** Newton's second law for a particle of mass $m$: $m\,dv/dt = qE - fv$ ([[Newton's Laws of Motion]], [[Viscosity]]). The velocity relaxes to $v = qE/f$ with the time constant $m/f$. For a 50 kDa protein modelled as a sphere of radius 2 nm in water, $m/f = 2.5 \times 10^{-12}$ s (Computational representation): on any laboratory time scale the molecule moves at constant drift velocity, and only the ratio $q/f$ matters.

**A sphere.** With Stokes' friction $f = 6\pi\eta r$ ([[Stokes' Law]]),[^stokes]
$$\mu = \frac{q}{6\pi\eta r}.$$

> [!tip] In plain words
> The electric pull, set by the charge, divided by the friction on the ball: the speed per unit of field. Twice the charge gives twice the mobility; a ball twice as wide gives half. A negative charge moves against the field, hence a negative $\mu$.

For a protein of radius 2 nm carrying $-10e$ in water ($\eta \approx 0.89$ mPa·s near 25 °C, interpolated in [[Viscosity]][^up147]): $\mu = -4.8 \times 10^{-8}$ m² V⁻¹ s⁻¹ $= -4.8 \times 10^{-4}$ cm² V⁻¹ s⁻¹, a speed of 48 µm/s or 17 cm/h in 10 V/cm. This ignores the counterions that surround every charged particle in a buffer (L3), so it is an upper bound on the speed.

**DNA in free solution.** Each base pair carries two phosphates, $-2e$ ([[Gauss's Law]], [[DNA]]).[^watson] Doubling the length doubles the electric force; if each segment also brings its own friction (a "free-draining" coil), the friction doubles too and the mobility does not change:

| Length | Charge | Friction (per bp $f_1$) | $\mu = q/f$ |
|---|---|---|---|
| $N$ bp | $-2Ne$ | $N f_1$ | $-2e/f_1$, independent of $N$ |

Measurement confirms the conclusion: by capillary electrophoresis in TAE buffer at 25 °C, the free-solution mobility is $(3.75 \pm 0.04) \times 10^{-4}$ cm² V⁻¹ s⁻¹, independent of length from about 400 bp to 48.5 kbp, and smaller for shorter fragments; in TBE buffer it is about 20 % larger.[^stellwagen] Without a sieve, a 500 bp and a 20 kbp fragment arrive together.

**Bio: why DNA separates by size only in a sieving gel.** A gel is a network of polymer bundles whose pores slow long molecules more than short ones; long DNA moves by biased reptation, its leading end threading through the pores and pulling the rest.[^lee] The friction then grows faster than the charge, mobility decreases with length, and within the gel's working range the distance travelled falls roughly linearly with the logarithm of size ([[Gel Electrophoresis]]).[^lee] The same logic applies to capillaries: since free-solution mobility is size-independent, a capillary that separates DNA by length must contain a sieving medium. For proteins, SDS coats the denatured chain with negative charge roughly in proportion to its length, removing the dependence on native charge so that the polyacrylamide sieve sorts by mass.[^berg]

**Proteins by charge.** A protein's net charge depends on pH. In a pH gradient it migrates until it reaches the pH where its net charge, hence its mobility, is zero: its isoelectric point (isoelectric focusing).[^berg] ([[Isoelectric Point]])

## Advanced (L3)

**Counterions and the zeta potential.** In a buffer, the charge of a particle is surrounded by a diffuse layer of counterions, about a [[Debye Length]] thick. The field pulls that layer the other way, and it drags fluid with it. When the layer is thin compared with the particle, a one-dimensional calculation along a locally flat surface gives the mobility. Let $y$ be the distance from the surface, $u(y)$ the fluid velocity relative to it, $\rho(y)$ the charge density of the layer and $\psi(y)$ its potential. Viscous stress balances the electric force on the layer, $\eta\,u'' = -\rho E$, and Poisson's equation gives $\varepsilon\,\psi'' = -\rho$ ([[Gauss's Law]]). Then $\eta u'' = \varepsilon E \psi''$; integrating twice with $u = 0$ and $\psi = \zeta$ at the surface (no slip), $u' = \psi' = 0$ and $\psi = 0$ far away:
$$u_\infty = -\frac{\varepsilon\zeta}{\eta}E \quad\Longrightarrow\quad \mu = \frac{\varepsilon_0\varepsilon_r\,\zeta}{\eta}.$$

> [!tip] In plain words
> The field drags the thin charged layer of liquid along the surface. A higher surface potential $\zeta$ makes it slide faster, a more viscous liquid slower. Seen from the liquid, the particle moves the opposite way, which removes the minus sign.

$\zeta$, the **zeta potential**, is the potential at the surface where the fluid stops sliding, relative to the bulk. In this thin-layer limit the mobility depends on $\zeta$ but not on the particle's size or shape. In the opposite limit (layer much thicker than the particle) the Stokes estimate applies; writing it with the potential of an isolated sphere, $\zeta = q/(4\pi\varepsilon a)$, gives $\mu = \frac{2}{3}\,\varepsilon\zeta/\eta$. Between the two limits the mobility at a given $\zeta$ changes only by a factor 3/2; what salt changes strongly is $\zeta$ itself.

**Electroosmosis.** The same equation applied to a charged capillary wall says that the buffer itself flows, at $-\varepsilon\zeta_\text{wall}E/\eta$. The observed velocity in a capillary is the sum of the molecule's electrophoretic velocity and this bulk flow.

**Drift against diffusion.** While drifting a distance $L$, a band spreads by diffusion over $\sigma = \sqrt{2Dt}$ ([[Diffusion]]). With the Einstein relation $D = k_BT/f$[^pboc] and $\mu = q/f$, the ratio $\mu/D = q/k_BT$ (the same friction appears in both), and
$$\frac{L}{\sigma} = \sqrt{\frac{qEL}{2k_BT}}.$$

> [!tip] In plain words
> The distance traveled, counted in band widths. It depends on the energy the charge gains by crossing the voltage $EL$, compared with thermal energy. Because of the square root, four times the voltage gives bands only twice as sharp relative to the distance.

Resolution against diffusion depends on the potential drop $EL$ the molecule falls through, compared with $k_BT/q$: a higher voltage sharpens bands (Exercise 4), until heating sets the limit.

## Mathematical representation

$$v = \mu E, \qquad \mu = \frac{q}{f}, \qquad \mu_\text{sphere} = \frac{q}{6\pi\eta r}, \qquad \frac{\mu}{D} = \frac{q}{k_BT}, \qquad \mu_\text{thin layer} = \frac{\varepsilon_0\varepsilon_r\zeta}{\eta}.$$

> [!tip] In plain words
> Mobility is the speed per unit of field, so multiplying it by the field gives the speed. The next forms weigh the charge against friction or thermal agitation. The last one, for a thin ion layer, uses the surface potential $\zeta$ instead.

$v$: drift velocity (m/s); $E$: field (V/m); $q$: charge (C); $f$: frictional coefficient (kg/s); $\eta$: viscosity (Pa·s); $r$: radius (m); $D$: diffusion coefficient (m²/s); $k_B T$: thermal energy (J); $\varepsilon_0\varepsilon_r$: permittivity of the solvent (F/m); $\zeta$: zeta potential (V). Units check: C/(kg/s) = C s/kg = m² V⁻¹ s⁻¹, since 1 V = 1 kg m² s⁻³ A⁻¹.

## Computational representation

Constants from CODATA;[^nist] the viscosity and the DNA mobility as cited above.

```python
import math

E_CHARGE = 1.602176634e-19       # C, exact
K_B = 1.380649e-23               # J K^-1, exact
N_A = 6.02214076e23              # mol^-1, exact
KT = K_B * 298.15
ETA = 0.89e-3                    # Pa s, water near 25 C


def sphere_mobility(z, radius, eta=ETA):
    """Mobility (m^2 V^-1 s^-1) of a sphere with z elementary charges: q / (6 pi eta r), no counterions."""
    return z * E_CHARGE / (6 * math.pi * eta * radius)


mu = sphere_mobility(-10, 2e-9)
f = 6 * math.pi * ETA * 2e-9
m = 50e3 / 1e3 / N_A                        # kg, a 50 kDa protein
print(f"protein: mu = {mu:.2e} m2/(V s) = {mu * 1e4:.2e} cm2/(V s)")
print(f"in 10 V/cm: v = {abs(mu) * 1000 * 1e6:.1f} um/s = {abs(mu) * 1000 * 3600 * 100:.2f} cm/h")
print(f"velocity relaxation time m/f = {m / f:.1e} s")

MU_DNA = 3.75e-4                            # cm2/(V s), free solution, TAE, 25 C
print(f"DNA in free solution at 5 V/cm: {MU_DNA * 5 * 3600:.2f} cm/h")
v_cap = MU_DNA * 300                        # cm/s at an assumed 300 V/cm
print(f"capillary 36 cm at 300 V/cm: v = {v_cap:.4f} cm/s, time = {36 / v_cap:.0f} s, for every fragment above ~400 bp")
```

```text
protein: mu = -4.78e-08 m2/(V s) = -4.78e-04 cm2/(V s)
in 10 V/cm: v = 47.8 um/s = 17.19 cm/h
velocity relaxation time m/f = 2.5e-12 s
DNA in free solution at 5 V/cm: 6.75 cm/h
capillary 36 cm at 300 V/cm: v = 0.1125 cm/s, time = 320 s, for every fragment above ~400 bp
```

## Worked example

> [!example] An open capillary cannot size DNA (assumed run conditions)
> A 36 cm capillary is filled with TAE buffer only; 300 V/cm is applied (assumed values). Fragments of 500 bp, 2 kbp and 20 kbp are injected. Electroosmotic flow is ignored.
> 1. **Mobility**: all three are above 400 bp, so all have $\mu = 3.75 \times 10^{-4}$ cm² V⁻¹ s⁻¹.[^stellwagen]
> 2. **Velocity**: $v = \mu E = 3.75 \times 10^{-4} \times 300 = 0.1125$ cm/s.
> 3. **Time to the detector**: $36/0.1125 = 320$ s for every fragment: a single peak.
> 4. **With a sieving polymer** the mobility becomes size-dependent and the peaks spread out in time, which is how capillary sequencers read fragment lengths ([[Sanger Sequencing]]).
> 5. **In TBE** the common peak would come about 20 % earlier,[^stellwagen] a reminder that mobilities are quoted for a buffer and a temperature.

## Common misconceptions

> [!warning] "Long DNA is slower because it is heavier"
> Mass does not enter the steady drift velocity (the inertial time is picoseconds), and in free solution long and short fragments above about 400 bp move at the same speed.[^stellwagen] The gel, not the mass, slows long DNA.[^lee]

> [!warning] "A molecule's mobility is a fixed property"
> It depends on the buffer (TBE versus TAE, about 20 % for DNA[^stellwagen]), on temperature through viscosity ([[Viscosity]]), on ionic strength through the counterion layer, and on the gel. Compare mobilities only under the same conditions.

> [!warning] "The net charge from the sequence gives the mobility"
> The counterion layer moves the other way and drags fluid; for strongly charged polymers like DNA the bare charge overestimates the driving force. The zeta potential, not the formal charge, is what the thin-layer formula uses.

## Exercises

> [!question] Exercise 1 (L2)
> Compute the mobility of a small protein (radius 1.5 nm, net charge $+4e$) in water at 25 °C with the Stokes model, and its distance travelled in 30 min at 8 V/cm. Toward which electrode does it move?

> [!success]- Solution
> $\mu = 4 \times 1.602 \times 10^{-19}/(6\pi \times 0.89 \times 10^{-3} \times 1.5 \times 10^{-9}) = 2.55 \times 10^{-8}$ m² V⁻¹ s⁻¹. $v = 2.55 \times 10^{-8} \times 800 = 2.04 \times 10^{-5}$ m/s; in 1800 s, 3.7 cm, toward the cathode (positive charge). An upper bound, since counterions are ignored.

> [!question] Exercise 2 (L2)
> Using the measured free-solution mobility, compute how far a 1 kbp and a 10 kbp fragment travel in 1 h at 5 V/cm without a gel. What does an agarose gel change?

> [!success]- Solution
> Both: $3.75 \times 10^{-4} \times 5 \times 3600 = 6.75$ cm.[^stellwagen] In agarose, both are slower and the 10 kbp fragment much more so: biased reptation through the pores makes the mobility fall with size, and distance becomes roughly linear in $\log(\text{size})$ within the gel's range.[^lee]

> [!question] Exercise 3 (L2)
> Explain with $\mu = q/f$ why proteins must be treated with SDS before a gel can estimate their mass, while DNA does not need such a treatment.

> [!success]- Solution
> Native proteins have net charges that depend on their sequence and on pH, unrelated to their mass, so $q/f$ mixes charge and size. DNA already has a uniform charge per base pair. SDS gives denatured proteins a charge roughly proportional to their length,[^berg] so that, as for DNA, the sieve alone sorts them by size.

> [!question] Exercise 4 (L3, Python)
> For the Stokes protein of the code ($-10e$, radius 2 nm), compute the diffusion coefficient, the time to travel 5 cm at 10 V/cm, the diffusive spread, and $L/\sigma$ at 5, 10 and 20 V/cm. What sets the resolution against diffusion?

> [!success]- Solution
> ```python
> def peak_to_width(z, field, distance):
>     """Distance travelled over the diffusive spread sqrt(2 D t) after drifting `distance` (m) in `field` (V/m)."""
>     return math.sqrt(abs(z) * E_CHARGE * field * distance / (2 * KT))
>
> D = KT / f
> t = 0.05 / (abs(mu) * 1000)
> print(f"D = {D * 1e12:.0f} um2/s, t = {t / 3600:.1f} h, spread = {math.sqrt(2 * D * t) * 1e3:.2f} mm")
> for field in (500, 1000, 2000):
>     print(f"E = {field / 100:4.0f} V/cm: L/sigma = {peak_to_width(-10, field, 0.05):.0f}")
> ```
> Output: `D = 123 um2/s, t = 0.3 h, spread = 0.51 mm`, then `L/sigma` = 70, 99, 140. $L/\sigma = \sqrt{qEL/2k_BT}$: only the potential drop $EL$ the molecule falls through matters, not the time. Doubling the field shortens the run and improves the ratio by $\sqrt 2$; real bands are wider than this diffusion limit because of the injection width, heating and the gel.

> [!question] Exercise 5 (L3)
> Starting from $\eta u'' = -\rho E$ and $\varepsilon\psi'' = -\rho$, derive $\eta u(y) = \varepsilon E\,(\psi(y) - \zeta)$ and the thin-layer mobility. Why does it not depend on the particle's radius?

> [!success]- Solution
> Eliminating $\rho$: $\eta u'' = \varepsilon E\psi''$. Integrate once: $\eta u' = \varepsilon E\psi' + c_1$; far away both derivatives vanish, so $c_1 = 0$. Integrate again: $\eta u = \varepsilon E\psi + c_2$; at the surface $u = 0$ and $\psi = \zeta$, so $c_2 = -\varepsilon E\zeta$. Far away $\psi = 0$: $u_\infty = -\varepsilon\zeta E/\eta$, the fluid velocity relative to the particle; the particle moves at $+\varepsilon\zeta E/\eta$ relative to the fluid. The calculation lives entirely within the thin layer, where the surface looks flat: the radius never enters, as long as it is much larger than the [[Debye Length]].

## Mastery checklist

- [ ] 1 Recognized: I can define mobility through $v = \mu E$ and give its unit.
- [ ] 2 Understood: I can derive $\mu = q/f$ from a force balance and explain why DNA mobility is size-independent in free solution.
- [ ] 3 Practiced: I can compute mobilities, run times and diffusive band widths in Python.
- [ ] 4 Applied: I predicted the run time of a real gel or capillary run from the field and checked it against the observed band or peak positions.
- [ ] 5 Explained: I can teach the role of counterions and the zeta potential, electroosmosis, and why resolution depends on the voltage drop.

## References

[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of gel electrophoresis and isoelectric focusing of proteins (velocity $v = Ez/f$, SDS binding to denatured proteins giving a charge roughly proportional to mass, separation by mass in polyacrylamide, migration to the isoelectric point).
[^stokes]: [[University Physics (OpenStax)]], Volume 1, ch. 6 "Applications of Newton's Laws", §6.4 "Drag Force and Terminal Speed" and the chapter's key equations (Stokes' law $F_s = 6\pi r\eta v$).
[^up147]: [[University Physics (OpenStax)]], Volume 1, ch. 14 "Fluid Mechanics", §14.7 "Viscosity and Turbulence" (Table 14.4, viscosity of water at several temperatures).
[^pboc]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), treatment of diffusion (the Einstein relation $D = k_B T/\zeta$, with $\zeta$ the friction coefficient).
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA: elementary charge, Boltzmann and Avogadro constants (exact since the 2019 SI).
[^stellwagen]: [[Stellwagen 1997 - The Free Solution Mobility of DNA]], *Biopolymers* (free-solution mobility $(3.75 \pm 0.04) \times 10^{-4}$ cm² V⁻¹ s⁻¹ in TAE at 25 °C by capillary electrophoresis; independent of size from about 400 bp to 48.5 kbp, decreasing for smaller fragments; about 20 % larger in TBE).
[^lee]: [[Lee 2012 - Agarose Gel Electrophoresis for the Separation of DNA Fragments]], *Journal of Visualized Experiments* (uniform charge per mass, sieving by the gel's pores, biased reptation, distance versus log size).
[^watson]: [[Watson 1953 - Molecular Structure of Nucleic Acids]], *Nature* (two phosphate-sugar chains, one phosphate per residue on each).
