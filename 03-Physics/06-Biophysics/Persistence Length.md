---
aliases:
  - Bending Persistence Length
  - Lp
  - Longueur de persistance
tags:
  - type/concept
  - domain/physics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Freely Jointed Chain]]"
  - "[[Hooke's Law]]"
  - "[[Boltzmann Distribution]]"
  - "[[Equipartition Theorem]]"
  - "[[DNA]]"
  - "[[Cytoskeleton]]"
related:
  - "[[Worm-Like Chain]]"
  - "[[Chromatin]]"
  - "[[Enhancer]]"
  - "[[Gene Regulation]]"
  - "[[Debye Length]]"
  - "[[Optical Tweezers]]"
  - "[[Hi-C]]"
  - "[[Microstate]]"
projects: []
sources:
  - "[[Physical Biology of the Cell (Phillips)]]"
  - "[[Bustamante 1994 - Entropic Elasticity of Lambda-Phage DNA]]"
  - "[[Gittes 1993 - Flexural Rigidity of Microtubules and Actin Filaments Measured from Thermal Fluctuations in Shape]]"
  - "[[Shore 1981 - DNA Flexibility Studied by Covalent Closure of Short Fragments into Circles]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Watson 1953 - Molecular Structure of Nucleic Acids]]"
  - "[[Biology 2e (OpenStax)]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
---

# Persistence Length

> [!abstract]
> The persistence length is a filament's bending stiffness written as a length: the distance over which thermal motion makes it forget its direction, about 50 nm for double-stranded DNA, 18 µm for actin filaments and 5 mm for microtubules.

## Definition

For a filament whose bending energy is

$$E = \frac{\kappa}{2} \int_0^L \left| \frac{d\mathbf{t}}{ds} \right|^2 ds ,$$

where $\mathbf{t}(s)$ is the unit tangent at arc length $s$ and $\kappa$ the **bending stiffness** (the flexural rigidity $EI$ of an elastic beam, in N·m²), thermal fluctuations make the correlation between tangents decay exponentially along the chain,

$$\langle \mathbf{t}(s) \cdot \mathbf{t}(0) \rangle = e^{-s/\xi_p}, \qquad \xi_p = \frac{\kappa}{k_B T},$$

which defines the **persistence length** $\xi_p$ (also written $L_p$).[^pboc] Measured values: about 53 nm for double-stranded DNA in 10 mM Na⁺,[^bustamante] 17.7 µm for actin filaments and 5.2 mm for microtubules.[^gittes]

> [!tip] In plain words
> Walk along the filament and watch how fast its direction turns. Square this rate, add it up over the whole length (∫), and multiply by half the stiffness. At equal length, twice the curvature costs four times the energy.
>
> Compare the direction of the filament at two points: 1 means the same direction, 0 means no relation on average. The agreement fades with the distance $s$ along the filament, down to 37 % after one persistence length.

## Why it matters

- **DNA looping.** A transcription factor bound at one site contacts a protein at another site by looping the DNA between them; whether a loop of a given length is cheap or prohibitive is set by $\xi_p$ ([[Gene Regulation]], [[Enhancer]]).
- **Packaging.** A nucleosome wraps about one persistence length of DNA into less than two tight turns ([[Chromatin]]); the bending cost computed below explains why histones must bind DNA so strongly.
- **Polymer models of chromosomes.** $\xi_p$ fixes the scale below which DNA is a rod and above which it is a random coil, and the Kuhn length $2\xi_p$ of [[Freely Jointed Chain]] models used to interpret contact maps ([[Hi-C]]).
- **Fitted parameter.** Force-extension curves from [[Optical Tweezers]] are fitted with the [[Worm-Like Chain]], whose parameter is $\xi_p$;[^bustamante] images of fluctuating cytoskeletal filaments give their rigidity the same way.[^gittes]

## Core (L2)

### Bending energy and its thermal scale

Bending a filament of length $L$ into an arc of constant radius $R$ (curvature $1/R$) costs $E = \kappa L/(2R^2)$. Writing the bend angle $\theta = L/R$, $E = \kappa\theta^2/(2L)$: a quadratic energy, like a [[Hooke's Law|spring]]. By [[Equipartition Theorem|equipartition]] each of the two perpendicular bending directions holds $\tfrac{1}{2}k_BT$ on average, so

$$\langle \theta^2 \rangle = 2 \times \frac{L\,k_BT}{\kappa} = \frac{2L}{\xi_p} \qquad (L \ll \xi_p).$$

> [!tip] In plain words
> Heat keeps bending the filament, and the longer the piece, the larger the typical angle. For a piece one fiftieth of $\xi_p$ long, the mean squared angle is 0.04: a typical bend of 0.2 radian, about 11 degrees.

The persistence length is the length over which thermal energy alone bends the filament by about a radian. Conversely, $\kappa = \xi_p k_B T$ turns a measured length back into a stiffness.

### Exponential loss of directional memory

Each piece of filament bends relative to the direction of the previous piece, independently of earlier bends, so correlations multiply along the chain: $\langle \mathbf{t}(s_1 + s_2)\cdot\mathbf{t}(0)\rangle = \langle \mathbf{t}(s_1)\cdot\mathbf{t}(0)\rangle \langle \mathbf{t}(s_2)\cdot\mathbf{t}(0)\rangle$, and only an exponential does that. For a short piece, $\langle \cos\theta \rangle \approx 1 - \langle\theta^2\rangle/2 = 1 - s/\xi_p$, which fixes the decay length: $e^{-s/\xi_p}$.

![[persistence-length-stiffness-correlation.svg]]

### Rod or coil: compare the persistence length with the length

Integrating the correlation over the contour (Mathematical representation) gives the mean square end-to-end distance of a semiflexible chain:

$$\langle R^2 \rangle = 2\xi_p L - 2\xi_p^2 \left(1 - e^{-L/\xi_p}\right).$$

> [!tip] In plain words
> When the contour is exactly one persistence length, the typical distance between the ends is 86 % of the contour: nearly straight. At 100 persistence lengths, it is only 14 %: a loose coil.

For $L \ll \xi_p$ it reduces to $L^2$: a rod. For $L \gg \xi_p$ it becomes $2\xi_p L$, the $\langle R^2 \rangle = bL$ of a [[Freely Jointed Chain]] with Kuhn length $b = 2\xi_p$. The same molecule is a rod or a coil depending on the scale at which it is looked at:

| Filament | $\xi_p$ | Lengths in a cell | Behaviour |
|---|---|---|---|
| Double-stranded DNA | ≈ 50 nm (53 nm in 10 mM Na⁺),[^bustamante] ≈ 150 bp[^shore] | genes (kb) to chromosomes (Mb, mm of contour) | a coil beyond a few hundred bp |
| Actin filament | 17.7 µm[^gittes] | comparable to a cell | semiflexible; usually cross-linked into bundles in cells[^gittes] |
| Microtubule | 5.2 mm[^gittes] | far shorter than $\xi_p$ | rigid over cellular dimensions[^gittes] |

With 0.34 nm per base pair,[^watson] 50 nm is 147 bp.

### Bio: wrapping DNA in a nucleosome

A nucleosome core wraps 146 bp of DNA in 1.65 turns around the histone octamer.[^alberts] That is $146 \times 0.34 = 49.6$ nm of DNA, about one persistence length; laid on a flat superhelix with that contour, the radius is $49.6 / (1.65 \times 2\pi) \approx 4.8$ nm, a tenth of $\xi_p$. The bending energy is

$$E = \frac{\xi_p L}{2R^2}\, k_BT = \frac{50 \times 49.6}{2 \times 4.8^2}\, k_BT \approx 54\, k_BT,$$

far beyond thermal fluctuations: the histone-DNA contacts must supply more binding free energy than this, and the stored bending energy favors unwrapping wherever contacts break (code below).

> [!tip] In plain words
> The length counts once, but the radius counts squared. Wrapped around a spool twice as wide, the same piece of DNA would cost about 13 $k_BT$ instead of 54.

### Bio: looping DNA between two binding sites

For sites $L$ apart to meet, the DNA between them must close a loop.

- **Short loops cost bending energy.** The minimal shape is a circle, $R = L/2\pi$, so $E = 2\pi^2 \xi_p k_BT / L$: 23 $k_BT$ for 126 bp, 12 $k_BT$ for 242 bp, 5.8 $k_BT$ for 500 bp, under 1 $k_BT$ for 4.4 kb (code below).
- **Long loops cost entropy.** Far above $\xi_p$ the DNA is a random coil, and the probability that its ends meet falls as $L^{-3/2}$ ([[Freely Jointed Chain#Bio: chromatin at large scales]]).

Looping is therefore easiest at intermediate lengths. Cyclization experiments measure exactly this: the ring-closure probability ($j$ factor) of DNA fragments changes by less than 10-fold between 242 and 4361 bp, but drops by more than 100-fold between 242 and 126 bp, as the length approaches the persistence length.[^shore] A regulatory loop much shorter than about 150 bp must be paid for by protein binding energy; enhancer-promoter loops spanning many kilobases are in the entropic regime, where bending is no longer the cost ([[Enhancer]]).

## Advanced (L3)

### Measuring a persistence length

- **Shape fluctuations.** Image filaments fluctuating in a plane and analyze their shapes; this gave the flexural rigidities of microtubules ($2.2 \times 10^{-23}$ N·m²) and actin ($7.3 \times 10^{-26}$ N·m²).[^gittes] Beware the dimension: a filament equilibrated in 2D has one bending direction, so $\langle \cos\theta(s) \rangle = e^{-s/(2\xi_p)}$; fitting the 3D formula to 2D data doubles $\xi_p$ (Exercise 4).
- **Stretching.** Pull single molecules and fit the force-extension curve with the [[Worm-Like Chain]].[^bustamante]
- **Cyclization.** Measure the $j$ factor of fragments of increasing length.[^shore]

### Beam theory and cross-section

For an elastic rod, $\kappa = EI$, with $E$ the Young's modulus of the material and $I$ the second moment of area of the cross-section; for a solid cylinder of radius $r$, $I = \pi r^4/4$.[^pboc10] The fourth power makes thickness dominate: the larger cross-section of a microtubule is the main reason it is stiffer than an actin filament.[^gittes] Exercise 5 checks how far the cross-section alone goes.

### The value depends on conditions

$\xi_p = \kappa/k_BT$ depends on temperature through $k_BT$, and $\kappa$ itself depends on the environment. DNA carries a charged phosphate per nucleotide, and the repulsion between them is screened by salt ([[Debye Length]], [[Poisson-Boltzmann Equation]]); the 53 nm value was measured in 10 mM Na⁺.[^bustamante] A persistence length is quoted with its buffer, and models of chromatin in the nucleus use the stiffness of the fibre, not of naked DNA.

## Mathematical representation

- **Filament**: a curve $\mathbf{r}(s)$, $s \in [0, L]$, unit tangent $\mathbf{t} = d\mathbf{r}/ds$, curvature $|d\mathbf{t}/ds|$; end-to-end vector $\mathbf{R} = \int_0^L \mathbf{t}\, ds$.
- **Energy**: $E = \frac{\kappa}{2}\int_0^L |d\mathbf{t}/ds|^2 ds$; an arc of radius $R$: $E = \kappa L/(2R^2)$; a closed circle: $E = 2\pi^2\kappa/L$.
- **Persistence length**: $\xi_p = \kappa/(k_BT)$; correlation $\langle \mathbf{t}(s)\cdot\mathbf{t}(s')\rangle = e^{-|s - s'|/\xi_p}$ in 3D, $e^{-|s - s'|/(2\xi_p)}$ in 2D.
- **Size**:
$$\langle R^2 \rangle = \int_0^L\!\!\int_0^L e^{-|s-s'|/\xi_p} ds\, ds' = 2\int_0^L \xi_p\left(1 - e^{-s/\xi_p}\right) ds = 2\xi_p L - 2\xi_p^2\left(1 - e^{-L/\xi_p}\right).$$
  > [!tip] In plain words
  > The squared end-to-end distance adds up, over every pair of points, how well the filament's directions agree there. Close points agree and count fully, distant ones hardly count. The rest carries out the two sums (∫), one after the other.
- **Limits**: $L \ll \xi_p$: $\langle R^2\rangle \to L^2$; $L \gg \xi_p$: $\langle R^2\rangle \to 2\xi_p L$, Kuhn length $b = 2\xi_p$.
- **Discretization**: segments of length $\Delta s$; a joint bending by a small angle vector $\boldsymbol{\theta}$ (two components) costs $\kappa\theta^2/(2\Delta s)$, so each component is Gaussian with variance $\Delta s/\xi_p$ and $\langle\cos\theta\rangle \approx 1 - \Delta s/\xi_p \approx e^{-\Delta s/\xi_p}$.

## Computational representation

A discretized chain is a list of unit tangents; each step adds a Gaussian kick drawn from the Boltzmann weight of the bending energy ([[Boltzmann Distribution]]).

```python
import math
import random


def wlc_tangents(n: int, ds: float, xi: float, rng: random.Random) -> list[tuple[float, ...]]:
    """Unit tangents of a semiflexible chain of n segments of length ds, in 3D.
    Each joint adds a Gaussian kick of variance ds/xi per axis, so the bend angle
    follows the Boltzmann weight of the bending energy with kappa = xi * kBT."""
    t = (0.0, 0.0, 1.0)
    sd = math.sqrt(ds / xi)
    tangents = [t]
    for _ in range(n - 1):
        v = [c + rng.gauss(0.0, sd) for c in t]
        norm = math.sqrt(sum(c * c for c in v))
        t = tuple(c / norm for c in v)
        tangents.append(t)
    return tangents


XI, DS, N = 50.0, 1.0, 400        # nm: DNA-like persistence length, segment, 400 segments
L = N * DS
rng = random.Random(1)
chains = [wlc_tangents(N, DS, XI, rng) for _ in range(1000)]

for s in (25, 50, 100, 200):      # tangent correlation, averaged over chains and start points
    k = int(s / DS)
    pairs = [sum(a * b for a, b in zip(c[i], c[i + k])) for c in chains for i in range(0, N - k, 10)]
    print(f"s = {s:3d} nm: <t(0).t(s)> = {sum(pairs) / len(pairs):.3f}, exp(-s/xi) = {math.exp(-s / XI):.3f}")

r2 = sum(sum(sum(t[i] for t in c) ** 2 for i in range(3)) for c in chains) / len(chains) * DS ** 2
print(f"<R^2> = {r2:.0f} nm^2; formula {2 * XI * L - 2 * XI ** 2 * (1 - math.exp(-L / XI)):.0f}; "
      f"rod L^2 = {L ** 2:.0f}; coil 2*xi*L = {2 * XI * L:.0f}")
```

```text
s =  25 nm: <t(0).t(s)> = 0.604, exp(-s/xi) = 0.607
s =  50 nm: <t(0).t(s)> = 0.369, exp(-s/xi) = 0.368
s = 100 nm: <t(0).t(s)> = 0.137, exp(-s/xi) = 0.135
s = 200 nm: <t(0).t(s)> = 0.013, exp(-s/xi) = 0.018
<R^2> = 34744 nm^2; formula 35002; rod L^2 = 160000; coil 2*xi*L = 40000
```

At $L = 8\xi_p$ the chain is already much closer to the coil limit than to the rod. Bending energies of DNA, used in the two Bio sections:

```python
import math

XI = 50.0      # persistence length of double-stranded DNA, nm
RISE = 0.34    # nm per base pair


def bending_energy_kT(length: float, radius: float, xi: float = XI) -> float:
    """Energy, in units of kBT, to bend a length (nm) into an arc of constant radius (nm)."""
    return xi * length / (2.0 * radius ** 2)


L = 146 * RISE                              # nucleosome: 146 bp in 1.65 turns
R = L / (1.65 * 2 * math.pi)                # radius of a flat superhelix with that contour
print(f"nucleosome: L = {L:.1f} nm, R = {R:.1f} nm, E = {bending_energy_kT(L, R):.0f} kBT")

for n_bp in (126, 242, 500, 1000, 4361):    # closing a DNA into a circle: R = L / (2 pi)
    L = n_bp * RISE
    print(f"circle of {n_bp:4d} bp: E = {bending_energy_kT(L, L / (2 * math.pi)):5.1f} kBT")
```

```text
nucleosome: L = 49.6 nm, R = 4.8 nm, E = 54 kBT
circle of  126 bp: E =  23.0 kBT
circle of  242 bp: E =  12.0 kBT
circle of  500 bp: E =   5.8 kBT
circle of 1000 bp: E =   2.9 kBT
circle of 4361 bp: E =   0.7 kBT
```

## Worked example

> [!example] Rod or coil? DNA at three scales ($\xi_p = 50$ nm, 0.34 nm per bp)
> 1. **150 bp, a nucleosome's worth.** $L = 51$ nm, $L/\xi_p = 1.02$. $\langle R^2\rangle = 2(50)(51) - 2(50)^2(1 - e^{-1.02}) = 5100 - 3197 = 1903$ nm², $R_\text{rms} = 43.6$ nm $= 0.86\,L$: still nearly straight.
> 2. **500 bp.** $L = 170$ nm, $L/\xi_p = 3.4$, $R_\text{rms} = 110$ nm $= 0.65\,L$: semiflexible, neither limit applies.
> 3. **5 kbp, a gene.** $L = 1700$ nm, $L/\xi_p = 34$, $R_\text{rms} = 406$ nm $= 0.24\,L$, within 2 % of the coil value $\sqrt{2\xi_p L} = 412$ nm: a [[Freely Jointed Chain]] with 100 nm segments is now an excellent model.
> 4. **Reading.** The crossover sits at a few hundred base pairs, which is why short loops and nucleosome wrapping are questions of bending energy, and gene-scale and chromosome-scale folding are questions of coil statistics.

## Common misconceptions

> [!warning] "A persistence length is a rigid piece of the filament"
> Nothing in the model is rigid: bending is continuous, and correlations decay smoothly as $e^{-s/\xi_p}$. At $s = \xi_p$ the correlation is $1/e$, not zero. The rigid segments of the equivalent freely jointed chain are a statistical construct of length $2\xi_p$.

> [!warning] "Kuhn length and persistence length are the same thing"
> For a semiflexible chain the Kuhn length is $2\xi_p$: about 100 nm for DNA, not 50. Mixing them up doubles or halves every derived size.

> [!warning] "A persistence length is a fixed property of the molecule"
> $\xi_p = \kappa/k_BT$ depends on temperature, $\kappa$ depends on salt for a charged polymer, and fitting 3D formulas to filaments confined to 2D doubles the apparent value. Report the conditions and the dimension of the measurement.

> [!warning] "DNA is flexible, so any two nearby sites can loop"
> Below about 150 bp, closing a loop costs tens of $k_BT$ and ring closure drops by more than 100-fold between 242 and 126 bp.[^shore] DNA is flexible only on scales well above its persistence length.

## Exercises

> [!question] Exercise 1 (L2)
> Express the persistence length of DNA (50 nm) in base pairs. How many persistence lengths and how many Kuhn segments does the 4,639,221 bp *E. coli* chromosome contain? Rod or coil?

> [!success]- Solution
> $50/0.34 \approx 147$ bp. $4{,}639{,}221/147 \approx 3.2 \times 10^4$ persistence lengths, so about $1.6 \times 10^4$ Kuhn segments of 100 nm: overwhelmingly a coil, whose size is computed in [[Freely Jointed Chain#Worked example]].

> [!question] Exercise 2 (L2)
> Compute the energy needed to bend a 10 nm piece of DNA ($\xi_p = 50$ nm) and a 10 nm piece of actin filament ($\xi_p = 17.7$ µm) by 90°. Compare with $k_BT$.

> [!success]- Solution
> $E = \xi_p k_BT\,\theta^2/(2L)$ with $\theta = \pi/2$, $\theta^2 = 2.47$. DNA: $50 \times 2.47 / 20 = 6.2\,k_BT$, reachable with modest protein binding energy. Actin: $17{,}700 \times 2.47 / 20 \approx 2200\,k_BT$: an actin filament is never sharply bent over 10 nm; it bends gently over micrometres.

> [!question] Exercise 3 (L2)
> Evaluate $\langle R^2 \rangle / \xi_p^2$ for $L = \xi_p$ and $L = 10\,\xi_p$, and compare with the rod ($L^2$) and coil ($2\xi_p L$) limits.

> [!success]- Solution
> With $x = L/\xi_p$, $\langle R^2\rangle/\xi_p^2 = 2x - 2(1 - e^{-x})$. $x = 1$: 0.74 (rod 1, coil 2): closer to the rod. $x = 10$: 18.0 (rod 100, coil 20): within 10 % of the coil. The coil limit is approached slowly, as $1 - 1/x$.

> [!question] Exercise 4 (L3)
> Filaments adsorbed on a surface fluctuate in 2D. Show that their tangent correlation decays as $e^{-s/(2\xi_p)}$. A microscopist fits $e^{-s/\ell}$ to 2D images of actin and finds $\ell = 36$ µm: what is $\xi_p$?

> [!success]- Solution
> In 2D there is a single bending angle; its increments over a length $s$ are Gaussian with variance $s\,k_BT/\kappa = s/\xi_p$ (one quadratic degree of freedom). For a Gaussian $\theta$, $\langle\cos\theta\rangle = e^{-\langle\theta^2\rangle/2} = e^{-s/(2\xi_p)}$. In 3D the two bending directions each contribute, giving $e^{-s/\xi_p}$. So $\ell = 2\xi_p$ and $\xi_p = 18$ µm, consistent with the measured 17.7 µm.[^gittes]

> [!question] Exercise 5 (L3, Python)
> Convert the measured flexural rigidities of microtubules ($2.2 \times 10^{-23}$ N·m²) and actin ($7.3 \times 10^{-26}$ N·m²)[^gittes] into persistence lengths at 25 °C. Then, treating both as solid rods of diameters 25 nm and 7 nm,[^os45] compare the cross-section factor $(r_1/r_2)^4$ with the measured rigidity ratio.

> [!success]- Solution
> ```python
> KT = 1.380649e-23 * 298.15                  # J at 25 C
> for name, ei in (("microtubule", 2.2e-23), ("actin", 7.3e-26)):   # flexural rigidity, N m^2
>     print(f"{name:11s}: xi = EI / kBT = {ei / KT * 1e6:8.1f} um")
> print(f"(25/7)^4 = {(25 / 7) ** 4:.0f}; measured rigidity ratio = {2.2e-23 / 7.3e-26:.0f}")
> ```
> ```text
> microtubule: xi = EI / kBT =   5344.5 um
> actin      : xi = EI / kBT =     17.7 um
> (25/7)^4 = 163; measured rigidity ratio = 301
> ```
> About 5.3 mm and 17.7 µm, matching the reported values ($k_B$ from CODATA[^nist]; the microtubule rigidity is rounded to two digits). The $r^4$ factor accounts for a factor of about 160 of the 300: cross-section dominates, as the authors concluded,[^gittes] and the remaining factor of about 2 must come from the material and the actual shape of the cross-section (a microtubule is a hollow tube, which a solid-rod model does not describe).

> [!question] Exercise 6 (L3)
> Using the circle energy, by what factor should the Boltzmann weight of a closed loop fall between 242 and 126 bp? Compare with the cyclization data, and say why the minimal-energy estimate is only a rough guide.

> [!success]- Solution
> $\Delta E = 23.0 - 12.0 = 11\,k_BT$, a factor $e^{11} \approx 6 \times 10^4$. The data show a drop of more than 100-fold over that range,[^shore] consistent in direction and order. The estimate keeps only the single lowest-energy shape: it ignores the thermal fluctuations around the circle, the entropy of the open chain, and, for covalent closure, the need for the two ends to match in twist. The [[Worm-Like Chain]] treats the full ensemble.

## Mastery checklist

- [ ] 1 Recognized: I can define the persistence length and quote it for DNA, actin and microtubules.
- [ ] 2 Understood: I can derive $\xi_p = \kappa/k_BT$ from equipartition, explain the exponential decay of tangent correlations and the rod and coil limits of $\langle R^2\rangle$.
- [ ] 3 Practiced: I can simulate a semiflexible chain, recover $\xi_p$ from its tangents and compute bending energies of loops and wrapped DNA.
- [ ] 4 Applied: I used $\xi_p$ to judge whether a regulatory loop, a nucleosome or a chromatin model is in the bending or the entropic regime.
- [ ] 5 Explained: I can explain how $\xi_p$ is measured, why it depends on salt, temperature and dimension, and why the Kuhn length is $2\xi_p$.

## References

[^pboc]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), treatment of filament bending and the persistence length (chapter not verified).
[^pboc10]: [[Physical Biology of the Cell (Phillips)]], 2nd ed., ch. 10 "Beam Theory: Architecture for Cells and Skeletons" (mechanics of filaments as elastic beams).
[^bustamante]: [[Bustamante 1994 - Entropic Elasticity of Lambda-Phage DNA]], *Science* 265:1599-1600 (worm-like chain fit to single λ-DNA stretching; persistence length about 53 nm in 10 mM Na⁺).
[^gittes]: [[Gittes 1993 - Flexural Rigidity of Microtubules and Actin Filaments Measured from Thermal Fluctuations in Shape]], *Journal of Cell Biology* 120:923-934 (rigidities $2.2 \times 10^{-23}$ and $7.3 \times 10^{-26}$ N·m², persistence lengths 5.2 mm and 17.7 µm; microtubules rigid over cellular dimensions; actin usually bundled in cells; larger cross-section explains most of the difference).
[^shore]: [[Shore 1981 - DNA Flexibility Studied by Covalent Closure of Short Fragments into Circles]], *PNAS* 78:4833-4837 ($j$ factor of fragments from 126 to 4361 bp; persistence length about 150 bp).
[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of the nucleosome core particle (146 nucleotide pairs in 1.65 turns).
[^watson]: [[Watson 1953 - Molecular Structure of Nucleic Acids]], *Nature* (adjacent bases 3.4 Å apart along the helix axis).
[^os45]: [[Biology 2e (OpenStax)]], section 4.5 "The Cytoskeleton" (diameters of microtubules and microfilaments).
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA value of the Boltzmann constant (exact).
