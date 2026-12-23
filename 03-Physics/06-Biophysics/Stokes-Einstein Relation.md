---
aliases:
  - Stokes-Einstein Equation
  - Stokes Radius
  - Hydrodynamic Radius
  - Relation de Stokes-Einstein
  - Rayon hydrodynamique
tags:
  - type/concept
  - domain/physics
  - domain/biology
  - domain/chemistry
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Diffusion]]"
  - "[[Stokes' Law]]"
  - "[[Viscosity]]"
  - "[[Brownian Motion]]"
  - "[[Mole]]"
related:
  - "[[Fick's Law]]"
  - "[[Diffusion-Limited Reaction]]"
  - "[[Centrifugation]]"
  - "[[Equipartition Theorem]]"
  - "[[Protein Structure]]"
  - "[[Protein Quaternary Structure]]"
  - "[[Polarization]]"
  - "[[Nuclear Magnetic Resonance Spectroscopy]]"
  - "[[Freely Jointed Chain]]"
  - "[[Lipid Bilayer]]"
projects: []
sources:
  - "[[Einstein 1905 - On the Motion of Small Particles Suspended in Liquids at Rest]]"
  - "[[Physical Biology of the Cell (Phillips)]]"
  - "[[University Physics (OpenStax)]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
  - "[[Fischer 2004 - Average Protein Density Is a Molecular-Weight-Dependent Function]]"
  - "[[Garcia de la Torre 2000 - Calculation of Hydrodynamic Properties of Globular Proteins from Their Atomic-Level Structure]]"
  - "[[Principles of Fluorescence Spectroscopy (Lakowicz)]]"
  - "[[Biochemistry (Berg)]]"
---

# Stokes-Einstein Relation

> [!abstract]
> The Stokes-Einstein relation $D = k_BT/6\pi\eta r$ predicts how fast a molecule diffuses from its size, the temperature and the viscosity of the solvent; read backwards, a measured diffusion coefficient gives a "hydrodynamic radius", the size of the sphere that would diffuse the same way.

## Definition

The **Stokes-Einstein relation** gives the translational diffusion coefficient of a sphere of radius $r$ in a fluid of viscosity $\eta$ at absolute temperature $T$:

$$D = \frac{k_B T}{6\pi\eta r},$$

with $k_B$ the Boltzmann constant. It combines Einstein's relation $D = k_BT/\zeta$ between diffusion and the friction coefficient $\zeta$ with Stokes' friction on a sphere, $\zeta = 6\pi\eta r$.[^einstein][^pboc] The inverse defines the **hydrodynamic (Stokes) radius** of any particle with measured $D$: $r_h = k_BT/(6\pi\eta D)$.

> [!tip] In plain words
> Heat keeps pushing the sphere around, and the fluid holds it back. The sphere spreads more slowly when it is bigger or when the fluid is thicker: twice the radius gives half the diffusion coefficient.

## Why it matters

- **Size from motion.** Experiments that measure diffusion, fluorescence correlation spectroscopy among them,[^lakowicz] express the result as a hydrodynamic radius. Comparing $r_h$ with the value predicted from a sequence's mass tells whether a protein is a monomer, an oligomer or unfolded ([[Protein Quaternary Structure]]).
- **From structure files to experiments.** HYDROPRO computes hydrodynamic properties from the atomic coordinates of a structure, such as a PDB entry, by replacing each non-hydrogen atom with a bead, which lets a model be checked against measured diffusion or sedimentation ([[Protein Structure]]).[^hydropro]
- **Parameters for models.** Reaction-diffusion simulations and estimates of encounter rates need a $D$ for each species; when none is measured, Stokes-Einstein from the molecular mass is the standard first guess ([[Fick's Law]], [[Diffusion-Limited Reaction]]).
- **Reading intracellular data.** A $D$ measured in a cell is about tenfold lower than in water for a protein;[^pboc] using the viscosity of water would make the molecule look ten times larger ([[Viscosity#Advanced (L3)]]).

## Core (L2)

### Two ingredients, one formula

[[Brownian Motion]] explains why $D = k_BT/\zeta$: the same solvent collisions cause the random kicks and the drag. [[Stokes' Law]] gives the drag on a sphere at low Reynolds number, $\zeta = 6\pi\eta r$. Their product is the relation above; this note uses it as a predictive tool. Two consequences frame everything below:

- $D \propto T/\eta$: temperature acts mostly through the viscosity of water, which falls from 1.002 mPa·s at 20 °C to 0.6947 mPa·s at 37 °C.[^up]
- $D \propto 1/r$, not $1/r^2$ or $1/r^3$: a sphere twice as large diffuses only twice as slowly.

### From molecular mass to radius

A compact protein of molar mass $M$ and density $\rho$ occupies $V = M/(N_A\rho)$ per molecule, so its equivalent sphere has

$$r = \left(\frac{3M}{4\pi N_A \rho}\right)^{1/3}.$$

> [!tip] In plain words
> Turn the mass into a volume, then find the ball that has this volume. Because of the cube root, the radius grows slowly: at equal density, a protein eight times heavier is only twice as wide.

A density of 1.35 g/cm³ is commonly assumed for all proteins; small proteins are denser, up to about 1.50 g/cm³ near 7 kDa.[^fischer] The cube root damps the uncertainty: 1.50 instead of 1.35 shrinks the radius by only 3.5 %. Hence

$$D = \frac{k_BT}{6\pi\eta}\left(\frac{4\pi N_A\rho}{3M}\right)^{1/3} \propto M^{-1/3}.$$

> [!tip] In plain words
> Heavier proteins diffuse more slowly, but not by much, because the radius grows only as the cube root of the mass. At equal density, a compact protein 1,000 times heavier diffuses 10 times more slowly.

### Hydration and shape

A diffusing protein drags a layer of bound water, so its hydrodynamic radius exceeds the dry radius. A water molecule occupies $18.015 \times 10^{-3}/(1000 \times N_A) = 3.0 \times 10^{-29}$ m³, a cube of side 0.31 nm: one layer of water adds about 0.3 nm to the radius (Computational representation). Elongated or flexible molecules have more friction than a compact sphere of the same mass,[^berg] so their $r_h$ is larger still. The model gives, at 20 °C:

![[stokes-einstein-diffusion-vs-mass.svg]]

| $M$ (kDa) | dry radius (nm) | with 0.31 nm shell (nm) | $D$ with shell (µm²/s) |
|---:|---:|---:|---:|
| 5 | 1.14 | 1.45 | 148 |
| 15 | 1.64 | 1.95 | 110 |
| 50 | 2.45 | 2.76 | 78 |
| 150 | 3.53 | 3.84 | 56 |
| 1000 | 6.65 | 6.96 | 31 |

These values sit around 100 µm²/s, the order of magnitude measured for proteins in water.[^pboc] The shell matters most for small proteins (a 21 % slowdown at 5 kDa, 3 % at 1 MDa), because a fixed 0.31 nm is a larger fraction of a small radius.

### What a measured D can and cannot tell

A hundredfold range of masses changes $D$ only $100^{1/3} \approx 4.6$-fold. A dimer diffuses at $2^{-1/3} = 0.79$ times the monomer's speed, a tetramer at $0.63$: telling them apart needs $D$ to about 10 %, and a hydration or shape uncertainty of the same size can mimic an extra subunit (Exercises 2 and 3).

## Advanced (L3)

### Hydrodynamic radius from a structure

For a uniform sphere of radius $R$, the radius of gyration is $R_g = \sqrt{3/5}\,R$, a quantity computed in one line from atomic coordinates (Computational representation). Turning $R_g$ into $R$ and adding a hydration shell is the crudest structure-to-$D$ predictor. HYDROPRO does it properly: each non-hydrogen atom becomes a spherical element whose fitted radius, close to 3 Å, absorbs the hydration layer, and the hydrodynamic interactions between all elements are solved; the predictions agree with experiment within its error.[^hydropro] Differences between predicted and measured $r_h$ flag a wrong oligomeric state, flexible tails, or a model that is not the solution structure.

### Rotation

A sphere also turns by Brownian motion. Its rotational correlation time, the decay time of the orientation correlation probed by fluorescence anisotropy, is $\tau_c = \eta V/(k_BT)$ for a sphere of volume $V$ (the Perrin relation).[^lakowicz] Since $V \propto r^3$, $\tau_c \propto M$, much steeper than $D \propto M^{-1/3}$: about 12 ns for 25 kDa and 41 ns for 100 kDa in water at 20 °C (Exercise 5). Rotation therefore discriminates sizes better than translation; the same steep scaling bears on solution [[Nuclear Magnetic Resonance Spectroscopy|NMR]] of large proteins, discussed in that note. Anisotropy measurements are explained in [[Polarization]].

### Where the relation fails

- **Small solutes.** Stokes' law treats the solvent as a continuum. For a solute of radius 0.35 nm, barely larger than a water molecule (0.31 nm), that assumption fails and $D$ should be read as an order of magnitude: the formula gives 610 µm²/s at 20 °C, consistent with the ~1000 µm²/s order for small molecules.[^pboc]
- **Crowded cytoplasm.** Macromolecules slow a protein about tenfold.[^pboc] The slowdown depends on the probe's size, so no single "cytoplasmic viscosity" corrects all molecules.
- **Unfolded chains.** A random coil's size grows with chain length as a polymer, not as $M^{1/3}$; the expected size of a disordered chain comes from [[Freely Jointed Chain]] models, and its $r_h$ is far larger than the compact value.
- **Membranes.** A protein in a [[Lipid Bilayer]] diffuses in two dimensions through a viscous sheet coupled to water on both sides; the 3D sphere formula does not apply.

## Mathematical representation

- $D = k_BT/(6\pi\eta r)$; $[D] = \text{m}^2\,\text{s}^{-1}$, $k_B = 1.380\,649 \times 10^{-23}$ J K⁻¹ (exact),[^nist] $\eta$ in Pa·s, $r$ in m.
- Hydrodynamic radius $r_h = k_BT/(6\pi\eta D)$.
- Compact sphere: $r = (3M/4\pi N_A\rho)^{1/3}$, so $D \propto (T/\eta)\,(\rho/M)^{1/3}$; an $n$-mer of identical compact subunits has $D_n/D_1 = n^{-1/3}$.
- Uniform sphere: $R_g^2 = \frac{1}{V}\int_V |\mathbf{x}|^2\,dV = \frac{3}{5}R^2$; from $N$ atom positions, $R_g^2 = \frac{1}{N}\sum_i |\mathbf{x}_i - \bar{\mathbf{x}}|^2$ (unweighted).
- Rotational correlation time of a sphere: $\tau_c = \eta V/(k_BT) = 4\pi\eta r^3/(3k_BT)$.[^lakowicz]

## Computational representation

Diffusion coefficients from mass, a hydrodynamic radius from a measured $D$, and the equivalent sphere of a toy coordinate set. Water viscosities from University Physics,[^up] $k_B$ and $N_A$ exact.[^nist]

```python
import math, random

KB, NA = 1.380649e-23, 6.02214076e23          # J/K, 1/mol (exact SI)
ETA = {20: 1.002e-3, 37: 0.6947e-3}            # Pa s, water
RHO = 1.35e3                                   # kg/m^3, assumed protein density
SHELL = 0.31e-9                                # m, one layer of water (derived below)


def sphere_radius(mass_kda, rho=RHO):
    """Radius (m) of a compact sphere of the given molar mass and density."""
    m = mass_kda * 1e3 * 1e-3 / NA             # kg per molecule (1 Da = 1 g/mol)
    return (3 * m / (4 * math.pi * rho)) ** (1 / 3)


def stokes_einstein(r, temp_c=20):
    """Translational diffusion coefficient (m^2/s) of a sphere of radius r."""
    return KB * (temp_c + 273.15) / (6 * math.pi * ETA[temp_c] * r)


def hydrodynamic_radius(D, temp_c=20):
    return KB * (temp_c + 273.15) / (6 * math.pi * ETA[temp_c] * D)


# water molecule size from the density of water
v_water = 18.015e-3 / (1000 * NA)              # m^3 per molecule
print(f"water: {v_water ** (1 / 3) * 1e9:.2f} nm per molecule (cube root of volume)")

print("M (kDa)  r_dry (nm)  r_h = r_dry + shell (nm)  D_dry  D_hyd (um^2/s, 20 C)")
for M in (5, 15, 50, 150, 500, 1000):
    r = sphere_radius(M)
    print(f"{M:7d}  {r * 1e9:9.2f}  {(r + SHELL) * 1e9:9.2f}  "
          f"{stokes_einstein(r) * 1e12:7.0f}  {stokes_einstein(r + SHELL) * 1e12:7.0f}")

# radius of gyration of an invented uniform 'protein' -> equivalent sphere -> D
rng = random.Random(1)
R_true = 2.4e-9
pts = []
while len(pts) < 5000:
    p = [rng.uniform(-1, 1) for _ in range(3)]
    if sum(x * x for x in p) <= 1:
        pts.append([x * R_true for x in p])
cen = [sum(p[i] for p in pts) / len(pts) for i in range(3)]
rg = math.sqrt(sum(sum((p[i] - cen[i]) ** 2 for i in range(3)) for p in pts) / len(pts))
R_eq = rg / math.sqrt(3 / 5)
print(f"Rg = {rg * 1e9:.3f} nm, sphere radius = {R_eq * 1e9:.3f} nm (true 2.400), "
      f"D_hyd(37 C) = {stokes_einstein(R_eq + SHELL, 37) * 1e12:.0f} um^2/s")
```

```text
water: 0.31 nm per molecule (cube root of volume)
M (kDa)  r_dry (nm)  r_h = r_dry + shell (nm)  D_dry  D_hyd (um^2/s, 20 C)
      5       1.14       1.45      189      148
     15       1.64       1.95      131      110
     50       2.45       2.76       88       78
    150       3.53       3.84       61       56
    500       5.28       5.59       41       38
   1000       6.65       6.96       32       31
Rg = 1.858 nm, sphere radius = 2.399 nm (true 2.400), D_hyd(37 C) = 121 um^2/s
```

With a real structure, `pts` would be the atom coordinates parsed from a PDB or mmCIF file; a uniform-sphere conversion is only a first estimate, since real proteins are neither uniform nor spherical.

## Worked example

> [!example] A 50 kDa protein, from mass to timescale
> 1. **Dry radius** with $\rho = 1.35$ g/cm³: $m = 50\,000 \times 10^{-3}/N_A = 8.30 \times 10^{-23}$ kg, $V = m/\rho = 6.15 \times 10^{-26}$ m³, $r = (3V/4\pi)^{1/3} = 2.45$ nm.
> 2. **Hydrodynamic radius**: add one water layer, $r_h = 2.76$ nm.
> 3. **D in water**: at 20 °C, $D = 1.380649 \times 10^{-23} \times 293.15/(6\pi \times 1.002 \times 10^{-3} \times 2.76 \times 10^{-9}) = 78$ µm²/s; at 37 °C, 119 µm²/s.
> 4. **Timescale**: the 1D root-mean-square time over 1 µm is $x^2/2D = 4.2$ ms at 37 °C in water, about 42 ms with the tenfold cytoplasmic slowdown.[^pboc]
> 5. **Check**: the result is within the ~100 µm²/s order of proteins in water; a value of 10 or 1000 µm²/s would signal a unit error.

## Common misconceptions

> [!warning] "D is inversely proportional to the mass"
> $D \propto 1/r \propto M^{-1/3}$ for compact molecules. A 1 MDa complex diffuses only about 2.5 times more slowly than a 50 kDa protein, not 20 times.

> [!warning] "Diffusion measurements easily distinguish a dimer from a monomer"
> The ratio is $2^{-1/3} = 0.79$. Hydration, shape and measurement error each move $D$ by amounts of this size, so an oligomeric state inferred from $D$ alone is weak evidence; sedimentation, light scattering with mass determination, or structure-based predictions are combined with it.

> [!warning] "A D measured in a cell gives the molecule's size"
> In the crowded cytoplasm a protein diffuses about ten times more slowly than in water,[^pboc] so applying the formula with the viscosity of water overestimates the radius about tenfold.

> [!warning] "The formula is exact for any solute"
> It assumes a sphere much larger than the solvent molecules, in a continuum, without binding. For small solutes it is an order-of-magnitude estimate; for membranes and unfolded chains it is the wrong model.

## Exercises

> [!question] Exercise 1 (L2)
> Estimate $D$ at 37 °C for an antibody of 150 kDa treated as a compact sphere with a 0.31 nm water shell, and the time it needs for a 3D root-mean-square displacement of 10 µm in water. Why is the real antibody slower?

> [!success]- Solution
> $r = 3.53$ nm, $r_h = 3.84$ nm. $D = k_BT/(6\pi\eta r_h)$ at 37 °C: $4.28 \times 10^{-21}/(6\pi \times 0.6947 \times 10^{-3} \times 3.84 \times 10^{-9}) = 8.5 \times 10^{-11}$ m²/s $= 85$ µm²/s. Time $t = r^2/6D = 100/(6 \times 85) = 0.20$ s. An antibody is Y-shaped and flexible, not compact: its friction is larger than that of a sphere of equal mass,[^berg] so its $D$ is lower.

> [!question] Exercise 2 (L2, Python)
> A protein whose sequence gives a 32 kDa monomer has a measured $D = 58$ µm²/s at 20 °C (invented value). Compute $r_h$ and the number of subunits suggested by the compact-sphere model. What alternative explanation must be excluded?

> [!success]- Solution
> ```python
> D_meas = 58e-12
> rh = hydrodynamic_radius(D_meas)
> r_mono = sphere_radius(32) + SHELL
> print(f"r_h = {rh * 1e9:.2f} nm; predicted monomer {r_mono * 1e9:.2f} nm; "
>       f"implied mass ratio = {((rh - SHELL) / (r_mono - SHELL)) ** 3:.2f}")
> ```
> Output: `r_h = 3.69 nm; predicted monomer 2.42 nm; implied mass ratio = 4.13`, suggesting a tetramer (128 kDa). Excluded alternatives: an elongated or partly unfolded monomer, which also has a large $r_h$. A mass-sensitive method (sedimentation equilibrium, light scattering with mass determination) settles it.

> [!question] Exercise 3 (L3)
> Show that $D_n/D_1 = n^{-1/3}$ for an $n$-mer of identical compact subunits (ignoring hydration). If $D$ is measured with a relative error $\epsilon$, what is the relative error on the inferred mass? What precision on $D$ separates a dimer from a trimer at two standard errors?

> [!success]- Solution
> Mass $nM$ at the same density: $r_n = n^{1/3}r_1$, and $D \propto 1/r$. Inverting, $M \propto D^{-3}$, so a relative error $\epsilon$ on $D$ becomes about $3\epsilon$ on the mass. Dimer and trimer differ in $D$ by $2^{-1/3}/3^{-1/3} = 1.145$, i.e. 14.5 %; two standard errors must fit inside, so $\epsilon \lesssim 7$ %, which is why mass-sensitive methods are preferred for stoichiometry.

> [!question] Exercise 4 (L3)
> Prove $R_g = \sqrt{3/5}\,R$ for a uniform sphere, then explain why the code recovers $R = 2.399$ nm from 5000 random points.

> [!success]- Solution
> In spherical shells, $R_g^2 = \frac{\int_0^R r^2\,4\pi r^2\,dr}{\frac{4}{3}\pi R^3} = \frac{4\pi R^5/5}{4\pi R^3/3} = \frac{3}{5}R^2$. The points are uniform in the ball (rejection sampling from the cube), so their mean squared distance to the centroid estimates $R_g^2$ with a relative error of order $1/\sqrt{5000} \approx 1.4\,\%$ on $R_g^2$; this run happens to land within 0.1 %.

> [!question] Exercise 5 (L3, Python)
> Compute the rotational correlation time $\tau_c = 4\pi\eta r_h^3/(3k_BT)$ at 20 °C for compact proteins of 15, 25, 50 and 100 kDa (with the 0.31 nm shell). How does $\tau_c$ scale with mass, and why does this matter for NMR and anisotropy?

> [!success]- Solution
> ```python
> for M in (15, 25, 50, 100):
>     r = sphere_radius(M) + SHELL
>     tau = 4 * math.pi * ETA[20] * r ** 3 / (3 * KB * 293.15)
>     print(f"{M:3d} kDa: tau_c = {tau * 1e9:.1f} ns")
> ```
> Output: 7.7, 11.9, 21.8 and 40.6 ns. Apart from the shell, $\tau_c \propto r^3 \propto M$: doubling the mass doubles the tumbling time, while $D$ drops only by 21 %. Fluorescence anisotropy uses this sensitivity to detect binding of a small labelled ligand to a large partner,[^lakowicz] and the slow tumbling of large proteins matters for solution NMR ([[Nuclear Magnetic Resonance Spectroscopy]]).

## Mastery checklist

- [ ] 1 Recognized: I can write $D = k_BT/6\pi\eta r$, name each symbol and define the hydrodynamic radius.
- [ ] 2 Understood: I can explain why $D \propto T/\eta$ and $D \propto M^{-1/3}$, and what hydration and shape do to $r_h$.
- [ ] 3 Practiced: I can compute $D$ from a mass, $r_h$ from a measured $D$, and an equivalent sphere from coordinates, in SI units.
- [ ] 4 Applied: I compared a predicted $D$ or $r_h$ (from mass, or from a structure with a tool such as HYDROPRO) with a measured value for a real protein and drew a conclusion about its state.
- [ ] 5 Explained: I can teach the limits of the relation (small solutes, crowding, unfolded chains, membranes), why stoichiometry from $D$ is weak, and why rotation scales as $M$.

## References

[^einstein]: [[Einstein 1905 - On the Motion of Small Particles Suspended in Liquids at Rest]], *Annalen der Physik* 17:549-560 (diffusion balanced against friction; with Stokes' friction on a sphere, $D = k_BT/(6\pi\eta a)$ in modern notation).
[^pboc]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), treatment of diffusion: the Einstein relation $D = k_BT/\zeta$, diffusion coefficients of small molecules (about 1000 µm²/s) and proteins (about 100 µm²/s) in water, and protein diffusion about tenfold slower in the cytoplasm.
[^up]: [[University Physics (OpenStax)]], Volume 1, ch. 14 "Fluid Mechanics", §14.7 "Viscosity and Turbulence" (Table 14.4: viscosity of water at 20 °C and 37 °C).
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA: Boltzmann constant $1.380\,649 \times 10^{-23}$ J K⁻¹ and Avogadro constant $6.022\,140\,76 \times 10^{23}$ mol⁻¹, exact since the 2019 SI.
[^fischer]: [[Fischer 2004 - Average Protein Density Is a Molecular-Weight-Dependent Function]], *Protein Science* 13:2825-2828 (1.35 g/cm³ as the commonly assumed average; positive deviation below 20 kDa, up to 1.50 g/cm³ for the smallest proteins, about 7 kDa).
[^hydropro]: [[Garcia de la Torre 2000 - Calculation of Hydrodynamic Properties of Globular Proteins from Their Atomic-Level Structure]], *Biophysical Journal* 78:719-730 (HYDROPRO: non-hydrogen atoms replaced by spherical elements of fitted radius close to 3 Å; agreement with experiment within experimental error).
[^lakowicz]: [[Principles of Fluorescence Spectroscopy (Lakowicz)]], 3rd ed. (2006), treatment of fluorescence anisotropy and rotational diffusion (Perrin equation, rotational correlation time of a sphere); cited at book level.
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of ultracentrifugation (larger frictional coefficient for extended than for compact particles of the same mass).
