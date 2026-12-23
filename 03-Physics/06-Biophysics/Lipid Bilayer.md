---
aliases:
  - Phospholipid Bilayer
  - Lipid Membrane
  - Biological Membrane
  - Liposome
  - Bicouche lipidique
tags:
  - type/concept
  - domain/physics
  - domain/biology
  - domain/chemistry
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Lipid]]"
  - "[[Cell Membrane]]"
  - "[[Hydrophobic Effect]]"
  - "[[Dielectric Constant]]"
  - "[[Fick's Law]]"
  - "[[Hooke's Law]]"
related:
  - "[[Membrane Protein]]"
  - "[[Membrane Transport]]"
  - "[[Ion Channel]]"
  - "[[Capacitance]]"
  - "[[Membrane Potential]]"
  - "[[Phase Transition]]"
  - "[[Molecular Dynamics Simulation]]"
  - "[[Diffusion]]"
  - "[[Stokes-Einstein Relation]]"
  - "[[Persistence Length]]"
projects: []
sources:
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Biochemistry (Berg)]]"
  - "[[Physical Biology of the Cell (Phillips)]]"
  - "[[Phillips 2018 - Membranes by the Numbers]]"
  - "[[Rawicz 2000 - Effect of Chain Length and Unsaturation on Elasticity of Lipid Bilayers]]"
  - "[[Intermolecular and Surface Forces (Israelachvili)]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
---

# Lipid Bilayer

> [!abstract]
> A lipid bilayer is a self-assembled film two molecules thick, about 5 nm, with an oily core 3 nm across: fluid in its plane, easy to bend but hard to stretch, nearly impassable for ions, and the physical environment that every membrane protein must fit.

## Definition

A **lipid bilayer** is a sheet of amphipathic lipids arranged in two layers (leaflets), polar heads facing the water on both sides and hydrocarbon tails forming a hydrophobic core. It forms spontaneously in water, is about 5 nm thick, and closes on itself into sealed compartments.[^alberts-mem][^berg-lip] Closed bilayer vesicles made in the laboratory are **liposomes**.[^berg-lip] This note treats the bilayer as a physical object; the biological membrane built on it is in [[Cell Membrane]], and the molecules that make it in [[Lipid]].

## Why it matters

- **The environment of membrane proteins.** A transmembrane helix must span the 3 nm core, which is why topology predictors look for windows of about 20 hydrophobic residues; a mismatch between protein and bilayer thickness costs energy ([[Membrane Protein]], Advanced).[^alberts-mem]
- **Permeability and drugs.** Whether a molecule crosses passively is decided by its partition into the core, which is why lipophilicity enters drug-likeness rules ([[Cell Membrane#Advanced (L3)]], [[Fick's Law#Membrane permeation as Fick's law]]).
- **Electrical properties.** The thin, low-dielectric core makes the membrane a capacitor and an insulator, the basis of [[Membrane Potential]] and of every [[Ion Channel]] recording.
- **Simulation and model membranes.** Membrane proteins are simulated embedded in bilayers, and simulated thickness, area per lipid and elastic moduli are checked against measurements such as those below ([[Molecular Dynamics Simulation]]). Liposomes serve as model membranes and as carriers of drugs.[^berg-lip]

## Core (L2)

![[lipid-bilayer-dimensions-energy-barrier.svg]]

### Self-assembly: why a bilayer, why closed

The [[Hydrophobic Effect]] drives tails out of water; two-tailed lipids are roughly cylindrical and pack into flat sheets rather than spherical micelles ([[Lipid#Amphipathic self-assembly]]).[^berg-lip] A flat sheet still has an edge where tails would touch water, so a bilayer fragment closes into a vesicle and a torn bilayer reseals.[^berg-lip] The trade-off is quantitative (Advanced): closing costs bending energy, while an open edge costs energy in proportion to its length.

### Dimensions

| Quantity | Value | How it is known |
|---|---|---|
| Bilayer thickness | about 5 nm | measured[^alberts-mem] |
| Hydrophobic core | about 3 nm | span of a helix of 20 residues at 0.15 nm per residue[^alberts-mem][^berg-prot] |
| Lipid density | about $5 \times 10^6$ lipids per µm² of bilayer | measured[^alberts-mem] |
| Area per lipid | about 0.4 nm² per molecule in each leaflet | $10^6$ nm² / $2.5 \times 10^6$ (computed) |
| Dielectric constant of the core | about 2 | estimate[^phillips] |

A 100 nm liposome therefore contains about $4\pi(0.05\ \text{µm})^2 \times 5 \times 10^6 \approx 1.6 \times 10^5$ lipids.

### A two-dimensional fluid

Above its melting temperature a bilayer is a 2D liquid: lipids exchange places with neighbours constantly and diffuse laterally with $D \approx 1$ µm²/s, while flip-flop between leaflets is rare, less than once a month for a given phospholipid.[^alberts-mem] Shorter and unsaturated chains keep the bilayer fluid at lower temperature; cholesterol buffers fluidity ([[Cell Membrane#A two-dimensional fluid]], [[Phase Transition]]). Fluidity is what lets membrane proteins diffuse and assemble, and what lets the membrane heal.

### Permeability: a partition problem

In the solubility-diffusion picture, a solute crosses by dissolving in the core and diffusing through it: $P = K D_m/d$, with $K$ the partition coefficient between core and water, $D_m$ the diffusion coefficient inside and $d$ the core thickness ([[Fick's Law#Membrane permeation as Fick's law]]). Since $K$ varies over many orders of magnitude, small and hydrophobic molecules cross fast, while ions are essentially excluded.[^alberts-tr]

**Why ions cannot dissolve in the core.** A charge $ze$ on a sphere of radius $a$ in a medium of dielectric constant $\varepsilon$ has a self-energy $z^2e^2/(8\pi\varepsilon_0\varepsilon a)$ (Born energy).[^israelachvili] Moving it from water ($\varepsilon \approx 80$) into the core ($\varepsilon \approx 2$)[^phillips] costs

$$\Delta G_\text{Born} = \frac{z^2 e^2}{8\pi\varepsilon_0 a}\left(\frac{1}{2} - \frac{1}{80}\right),$$

which is 66 $k_BT$ at 37 °C for a monovalent ion of radius 0.2 nm and 44 $k_BT$ for 0.3 nm (Computational representation; the electrostatics is in [[Dielectric Constant]]). The partition coefficient $K \sim e^{-\Delta G/k_BT}$ is then below $10^{-19}$. A water molecule, larger than a bare Na⁺ ion but neutral, crosses far faster: the barrier is electrical, not steric. The exact numbers are overestimates (the field of an ion in a 3 nm film reaches into the water on both sides), but the conclusion stands, and it is why cells need [[Ion Channel|ion channels]].

> [!tip] In plain words
> The bracket compares the cost of a charge in oil, 1/2, with its cost in water, 1/80, which is 40 times smaller. The price of the move grows as the square of the charge, and falls when the ion is bigger.

### Mechanics: soft to bend, hard to stretch

Two elastic constants describe a fluid bilayer. Bending a sheet into curvature $C = 1/R$ (radius $R$) costs an energy per area $\frac{\kappa}{2}(C_1 + C_2)^2$, with $C_1, C_2$ the two principal curvatures and $\kappa$ the **bending modulus**; stretching its area by a fraction $\alpha$ costs $\frac{K_A}{2}\alpha^2$ per area, with $K_A$ the **area stretch modulus** ([[Hooke's Law]] in two dimensions).[^pboc]

Measured on giant vesicles of phosphatidylcholines, $\kappa$ ranges from about $0.56 \times 10^{-19}$ J to $1.2 \times 10^{-19}$ J as chains lengthen, dropping to about $0.4 \times 10^{-19}$ J when chains carry two or more cis double bonds; $K_A$ stays near 243 mN/m whatever the chains.[^rawicz] In thermal units, $\kappa \approx 10$ to 30 $k_BT$: stiff enough to stay a sheet, soft enough to ripple under thermal kicks and to be curved by proteins. A tension of 5 mN/m stretches the area by only 2 %.

For a sphere, $C_1 = C_2 = 1/R$, so the bending energy is $\frac{\kappa}{2}\frac{4}{R^2} \times 4\pi R^2 = 8\pi\kappa$, **independent of the radius**: about 500 $k_BT$ for $\kappa = 20\ k_BT$. Making a vesicle costs the same whether it is 50 nm or 50 µm across.

### Liposomes

Liposomes form when suitable lipids are dispersed in water; they enclose the solution present when they close and are used to measure permeability and to deliver drugs.[^berg-lip] Their composition is chosen by the experimenter, which makes them clean model membranes. Their slow ion leakage follows from the permeation estimate: with $\tau = r/(3P)$ ([[Cell Membrane#Mathematical representation]]), a 100 nm liposome equilibrates in milliseconds for a solute with $P = 10^{-3}$ cm/s but in about 19 days for one with $P = 10^{-12}$ cm/s (illustrative permeabilities, Exercise 2): a liposome holds an ion gradient for days.

## Advanced (L3)

### Why bending and stretching are linked

Treat the hydrophobic core as a uniform elastic sheet of thickness $h$ whose area modulus is $K_A$. Bending to curvature $C$ stretches the material at height $z$ above the mid-plane by the strain $zC$ and compresses it below. The energy per area is $\int_{-h/2}^{h/2} \frac{K_A}{2h}(zC)^2 dz = \frac{K_A h^2}{24}C^2 = \frac{\kappa}{2}C^2$, so

$$\kappa \approx \frac{K_A h^2}{12}.$$

> [!tip] In plain words
> Bending a sheet stretches one face and compresses the other, and the faces of a thick sheet are farther from the middle, so they are strained more. At equal $K_A$, a sheet twice as thick is four times harder to bend.

With $K_A = 0.243$ N/m and $h = 2.5$ to 3 nm, $\kappa \approx 1.3$ to $1.8 \times 10^{-19}$ J, the right order of magnitude and within a factor of 2 to 3 of measured values.[^rawicz] The model explains why thicker bilayers (longer chains) are stiffer; real leaflets are softer than a uniform sheet because they can slide over each other and their chains are disordered.

### Closing a disk into a vesicle

A flat disk of radius $R_d$ has an open edge of energy $2\pi R_d\gamma$, with $\gamma$ the line tension of the exposed edge. Closing it into a sphere removes the edge and costs $8\pi\kappa$ (Core). Closure pays when $2\pi R_d\gamma > 8\pi\kappa$, i.e. $R_d > 4\kappa/\gamma$. With $\kappa = 0.8 \times 10^{-19}$ J and an assumed $\gamma = 10$ pN, $R_d^* = 32$ nm; conserving area ($\pi R_d^2 = 4\pi R_s^2$) gives a vesicle radius of 16 nm: bilayer fragments larger than a few tens of nanometres close spontaneously (Exercise 5).

### Hydrophobic mismatch

If the hydrophobic belt of a membrane protein is longer or shorter than the core, nearby lipids must stretch or compress their chains. A rough estimate: a thickness strain $\epsilon = \Delta h/h$ in an annulus of area $A$ around the protein costs about $\frac{1}{2}K_A\epsilon^2 A$ (volume conservation turns thickness strain into an equal area strain). For $\Delta h = 0.3$ nm, $h = 3$ nm and $A = 20$ nm² (assumed), that is 5.7 $k_BT$ at 37 °C: mismatches of a few ångströms cost several $k_BT$, enough to bias where proteins sit, how they tilt and whether they cluster (Exercise 6). The estimate is consistent with transmembrane helices clustering around 20 residues, the length that matches the core ([[Membrane Protein]]).

### The membrane as a capacitor

A parallel-plate capacitor with $\varepsilon = 2$ and a 3 to 5 nm gap gives 0.35 to 0.6 µF/cm², against a measured value of about 1 µF/cm²; the estimate in the literature is about 0.4 µF/cm².[^phillips] The factor of 2 to 3 reminds that the dielectric is not a uniform slab: the head-group region is more polar than the core ([[Capacitance]]).

### What bilayer physics leaves out

Real membranes mix hundreds of lipid species, are asymmetric between leaflets, contain about as much protein as lipid by mass and are attached to a cytoskeleton ([[Cell Membrane]]).[^alberts-mem] The moduli above are for single-lipid model bilayers;[^rawicz] cell-membrane values must be measured, not assumed.

## Mathematical representation

- Geometry: thickness $d_\text{tot} \approx 5$ nm, core $h \approx 3$ nm, area per lipid $a_L = 2/n$ for a bilayer density $n$ (lipids per area).
- Permeability (solubility-diffusion): $P = K D_m/h$, flux $J = P\,\Delta c$.
- Born transfer energy: $\Delta G = \dfrac{z^2e^2}{8\pi\varepsilon_0 a}\left(\dfrac{1}{\varepsilon_m} - \dfrac{1}{\varepsilon_w}\right)$, partition $K \approx e^{-\Delta G/k_BT}$; constants $e$, $\varepsilon_0$, $k_B$ from CODATA.[^nist]
- Elastic energy of a fluid bilayer (per area): $f = \dfrac{\kappa}{2}(C_1 + C_2)^2 + \dfrac{K_A}{2}\alpha^2$; sphere: $E_\text{bend} = 8\pi\kappa$.
- Uniform-sheet estimate: $\kappa \approx K_A h^2/12$.
- Closure criterion: $R_d^* = 4\kappa/\gamma$; mismatch cost $E \approx \frac{1}{2}K_A(\Delta h/h)^2 A$.

## Computational representation

The numbers of this note from a few inputs: the lipid density,[^alberts-mem] the dielectric constants,[^phillips] the measured moduli[^rawicz] and exact constants.[^nist]

```python
import math

KB, NA = 1.380649e-23, 6.02214076e23
E, EPS0 = 1.602176634e-19, 8.8541878188e-12


def kT(temp_c):
    return KB * (temp_c + 273.15)


# 1. geometry from "about 5e6 lipids per um^2 of bilayer"
per_leaflet = 5e6 / 2
print(f"area per lipid: {1e6 / per_leaflet:.2f} nm^2 per leaflet molecule")
r_lipo = 0.05                                       # um, 100 nm liposome
print(f"lipids in a 100 nm liposome: {4 * math.pi * r_lipo**2 * 5e6:.1e}")
print(f"hydrophobic span of a 20-residue helix: {20 * 0.15:.1f} nm")


# 2. Born cost of moving an ion from water (80) into the hydrocarbon core (2)
def born_transfer(z, a_nm, eps_in=2.0, eps_out=80.0):
    return z**2 * E**2 / (8 * math.pi * EPS0 * a_nm * 1e-9) * (1 / eps_in - 1 / eps_out)


for z, a in ((1, 0.2), (1, 0.3), (2, 0.2)):
    g = born_transfer(z, a) / kT(37)
    print(f"z = {z}, a = {a} nm: dG = {g:.0f} kBT, Boltzmann factor {math.exp(-g):.1e}")

# 3. bending moduli (Rawicz 2000) in kBT, and a uniform-sheet estimate kappa = K_A h^2 / 12
for kc in (0.4e-19, 0.56e-19, 1.2e-19):
    print(f"kappa = {kc:.2e} J = {kc / kT(20):.0f} kBT (20 C), {kc / kT(37):.0f} kBT (37 C)")
KA = 0.243                                          # N/m
for h in (2.5e-9, 3.0e-9):
    print(f"sheet estimate h = {h * 1e9:.1f} nm: kappa = {KA * h**2 / 12:.2e} J")
print(f"vesicle bending energy 8 pi kappa (kappa = 20 kBT) = {8 * math.pi * 20:.0f} kBT, any radius")

# 4. stretching: area strain under tension
for tension in (0.5e-3, 5e-3):
    print(f"tension {tension * 1e3:.1f} mN/m -> area strain {tension / KA * 100:.2f} %")
```

```text
area per lipid: 0.40 nm^2 per leaflet molecule
lipids in a 100 nm liposome: 1.6e+05
hydrophobic span of a 20-residue helix: 3.0 nm
z = 1, a = 0.2 nm: dG = 66 kBT, Boltzmann factor 3.0e-29
z = 1, a = 0.3 nm: dG = 44 kBT, Boltzmann factor 9.7e-20
z = 2, a = 0.2 nm: dG = 263 kBT, Boltzmann factor 8.5e-115
kappa = 4.00e-20 J = 10 kBT (20 C), 9 kBT (37 C)
kappa = 5.60e-20 J = 14 kBT (20 C), 13 kBT (37 C)
kappa = 1.20e-19 J = 30 kBT (20 C), 28 kBT (37 C)
sheet estimate h = 2.5 nm: kappa = 1.27e-19 J
sheet estimate h = 3.0 nm: kappa = 1.82e-19 J
vesicle bending energy 8 pi kappa (kappa = 20 kBT) = 503 kBT, any radius
tension 0.5 mN/m -> area strain 0.21 %
tension 5.0 mN/m -> area strain 2.06 %
```

The Boltzmann factors are not meant literally (no ion waits $10^{29}$ attempts); they say that the passive route through the core is closed and that ion transport needs proteins.

## Worked example

> [!example] Why a liposome keeps its ions but not its water
> A 100 nm liposome (radius $r = 50$ nm) is loaded with KCl and placed in a KCl-free buffer.
> 1. **Ions.** Born transfer of K⁺ (radius taken as 0.2 nm) into the core: 66 $k_BT$, so its partition coefficient is about $10^{-29}$; even with image effects lowering the barrier, an illustrative ion permeability of $10^{-12}$ cm/s gives $\tau = r/3P = 5 \times 10^{-6}/(3 \times 10^{-12}) = 1.7 \times 10^6$ s, about 19 days.
> 2. **Water.** Neutral and small, with an illustrative $P = 10^{-3}$ cm/s: $\tau = 1.7$ ms. If the outside is made hypertonic, water leaves in milliseconds and the liposome shrinks long before any ion moves.
> 3. **Mechanics.** The swelling or shrinking that follows is resisted weakly by bending (8πκ, a few hundred $k_BT$ in total) but strongly by stretching: 5 mN/m of tension extends the area by only 2 %, so an osmotically swelling liposome soon becomes taut.
> 4. **Conclusion.** Bilayers are selective by physics alone: water and small neutral molecules pass, ions do not, and the membrane tolerates shape changes but hardly any stretch.

## Common misconceptions

> [!warning] "Ions are blocked because they are too big for the membrane"
> A bare Na⁺ is smaller than a water molecule, which crosses readily. Ions are blocked because moving a charge into a medium of dielectric constant about 2 costs tens of $k_BT$; their charge, not their size, is the problem.

> [!warning] "A bilayer is a rigid wall"
> Its bending modulus, 10 to 30 $k_BT$, lets it ripple thermally and be curved by proteins, while its stretch modulus makes it nearly inextensible. Soft to bend, hard to stretch.

> [!warning] "Chain unsaturation only changes fluidity"
> It also changes mechanics: two or more cis double bonds per chain drop the bending modulus to about $0.4 \times 10^{-19}$ J, while the stretch modulus barely moves.[^rawicz]

> [!warning] "Liposomes are model cells"
> They have the lipid barrier without the proteins, asymmetry and cytoskeleton of a cell membrane; their permeabilities and mechanics describe the bilayer, not the cell.

## Exercises

> [!question] Exercise 1 (L2)
> From a density of $5 \times 10^6$ lipids per µm² of bilayer, compute the area per lipid in one leaflet and the number of lipids in a spherical liposome of diameter 200 nm.

> [!success]- Solution
> Each leaflet holds $2.5 \times 10^6$ lipids per $10^6$ nm², i.e. 0.40 nm² per lipid. Liposome area $4\pi(0.1\ \text{µm})^2 = 0.126$ µm², times $5 \times 10^6$: about $6.3 \times 10^5$ lipids (four times the 100 nm value, as area scales with $r^2$).

> [!question] Exercise 2 (L2)
> Using $\tau = r/(3P)$, compute the equilibration time of a 100 nm liposome for illustrative permeabilities $10^{-3}$, $10^{-7}$ and $10^{-12}$ cm/s.

> [!success]- Solution
> $r = 5 \times 10^{-6}$ cm. $\tau = 5 \times 10^{-6}/(3P)$: $1.7 \times 10^{-3}$ s, 17 s and $1.7 \times 10^6$ s (19 days). Nine orders of magnitude in $P$ map directly onto nine orders of magnitude in time, which is why permeability is plotted on a log scale.

> [!question] Exercise 3 (L2)
> Compare the Born transfer energies of a monovalent and a divalent ion of the same radius. What does the result predict for Ca²⁺ crossing a bare bilayer?

> [!success]- Solution
> $\Delta G \propto z^2$: four times larger for $z = 2$, 263 instead of 66 $k_BT$ at $a = 0.2$ nm. Divalent ions are even more strictly excluded, so the large Ca²⁺ gradient across cell membranes ([[Membrane Potential]]) can only be relaxed through dedicated channels.

> [!question] Exercise 4 (L3)
> Derive $\kappa = K_A h^2/12$ for a uniform sheet and evaluate it for $h = 3$ nm and $K_A = 0.243$ N/m. Convert the measured range of $\kappa$ into $k_BT$ at 20 °C and discuss the discrepancy.

> [!success]- Solution
> Strain at height $z$: $zC$. Each slice of thickness $dz$ has area modulus $K_A\,dz/h$, so $f = \int_{-h/2}^{h/2}\frac{K_A}{2h}z^2C^2\,dz = \frac{K_A h^2}{24}C^2$; matching $\frac{\kappa}{2}C^2$ gives $\kappa = K_A h^2/12 = 1.8 \times 10^{-19}$ J. Measured: 0.4 to $1.2 \times 10^{-19}$ J, i.e. 10 to 30 $k_BT$ at 20 °C.[^rawicz] The estimate is 1.5 to 4 times too high because the two leaflets are not glued into one solid slab: they can slide and their disordered chains are softer near the mid-plane.

> [!question] Exercise 5 (L3)
> Show that the bending energy of a sphere is $8\pi\kappa$ whatever its radius, then find the smallest disk that closes into a vesicle for $\kappa = 0.8 \times 10^{-19}$ J and an assumed edge tension $\gamma = 10$ pN, and the radius of the resulting vesicle.

> [!success]- Solution
> $f = \frac{\kappa}{2}(2/R)^2 = 2\kappa/R^2$, times $4\pi R^2$: $8\pi\kappa$. Closure when $2\pi R_d\gamma > 8\pi\kappa$: $R_d^* = 4\kappa/\gamma = 4 \times 0.8 \times 10^{-19}/10^{-11} = 32$ nm. Same area: $\pi R_d^2 = 4\pi R_s^2$, so $R_s = R_d/2 = 16$ nm. A larger $\gamma$ (a more costly edge) makes even smaller fragments close.

> [!question] Exercise 6 (L3, Python)
> With the mismatch estimate $E = \frac{1}{2}K_A(\Delta h/h)^2A$ ($K_A = 0.243$ N/m, $h = 3$ nm, $A = 20$ nm²), find the mismatch $\Delta h$ that costs 1 $k_BT$ and 5 $k_BT$ at 37 °C. Compare with the rise of one helix turn (0.54 nm, 3.6 residues at 0.15 nm).[^berg-prot]

> [!success]- Solution
> ```python
> import math
>
> KB = 1.380649e-23
> kT = KB * 310.15
> KA, h, A = 0.243, 3e-9, 20e-18
> for n in (1, 5):
>     dh = h * math.sqrt(2 * n * kT / (KA * A))
>     print(f"{n} kBT: delta h = {dh * 1e9:.2f} nm")
> ```
> Output: `1 kBT: delta h = 0.13 nm`, `5 kBT: delta h = 0.28 nm`. A mismatch of half a helix turn already costs several $k_BT$: bilayer thickness exerts a real energetic constraint on the length of transmembrane segments and on the tilt they adopt.

## Mastery checklist

- [ ] 1 Recognized: I can give the thickness of a bilayer and of its core, the lateral diffusion coefficient of lipids, and say what a liposome is.
- [ ] 2 Understood: I can explain self-assembly and closure, why ions are excluded (Born energy) and what $\kappa$ and $K_A$ measure.
- [ ] 3 Practiced: I can compute areas per lipid, Born barriers, leakage times, bending energies and mismatch costs.
- [ ] 4 Applied: I compared the thickness or area per lipid of a simulated or measured membrane with these values, or used them to choose a bilayer for reconstituting a membrane protein.
- [ ] 5 Explained: I can teach the bending-stretching link, the limits of the Born and uniform-sheet models, and the difference between a model bilayer and a cell membrane.

## References

[^alberts-mem]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of membrane structure (spontaneous bilayer formation by amphipathic lipids, bilayer thickness about 5 nm, about $5 \times 10^6$ lipids per µm², lateral diffusion and flip-flop less than once a month, transmembrane α helices of about 20 hydrophobic amino acids, proteins as about half of the membrane mass).
[^alberts-tr]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), ch. 11 "Membrane Transport of Small Molecules and the Electrical Properties of Membranes" (smaller and more hydrophobic molecules diffuse faster across protein-free bilayers; bilayers are essentially impermeable to ions).
[^berg-lip]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of membrane lipids (micelles and bilayers, self-sealing of bilayers, lipid vesicles or liposomes used to study permeability and to deliver drugs).
[^berg-prot]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of protein structure (α helix: 3.6 residues per turn, rise of 1.5 Å per residue).
[^pboc]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), treatment of biological membranes (elastic energy of bending and stretching).
[^phillips]: [[Phillips 2018 - Membranes by the Numbers]], electrical properties of membranes (dielectric constant of the hydrocarbon core about 2; parallel-plate estimate about 0.4 µF/cm² against a measured value of about 1 µF/cm²).
[^rawicz]: [[Rawicz 2000 - Effect of Chain Length and Unsaturation on Elasticity of Lipid Bilayers]], *Biophysical Journal* 79:328-339 (bending moduli 0.56 to $1.2 \times 10^{-19}$ J rising with chain length, about $0.4 \times 10^{-19}$ J with two or more cis double bonds; area stretch modulus about 243 mN/m; giant vesicles, micropipette pressurization).
[^israelachvili]: [[Intermolecular and Surface Forces (Israelachvili)]], treatment of the self-energy (Born energy) of an ion in a medium and of its transfer between media of different dielectric constants (cited at book level).
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA: elementary charge, vacuum electric permittivity, Boltzmann and Avogadro constants.
