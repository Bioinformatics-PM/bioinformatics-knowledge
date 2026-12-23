---
aliases:
  - LJ Potential
  - 12-6 Potential
  - Lennard-Jones 12-6 Potential
  - Van der Waals Potential
  - Potentiel de Lennard-Jones
tags:
  - type/concept
  - domain/physics
  - domain/chemistry
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Potential Energy]]"
  - "[[Intermolecular Force]]"
  - "[[Coulomb's Law]]"
  - "[[Atom]]"
related:
  - "[[Force Field]]"
  - "[[Molecular Dynamics Simulation]]"
  - "[[Molecular Docking]]"
  - "[[Binding Free Energy]]"
  - "[[Hydrophobic Effect]]"
  - "[[Protein Structure]]"
  - "[[Protein Folding]]"
  - "[[Free Energy Landscape]]"
  - "[[Gradient Descent]]"
  - "[[Debye Length]]"
projects: []
sources:
  - "[[Intermolecular and Surface Forces (Israelachvili)]]"
  - "[[Cornell 1995 - A Second Generation Force Field for the Simulation of Proteins, Nucleic Acids, and Organic Molecules]]"
  - "[[Understanding Molecular Simulation (Frenkel)]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
---

# Lennard-Jones Potential

> [!abstract]
> The Lennard-Jones potential is the two-term formula that every molecular simulation uses for neutral atoms in contact: a gentle attraction that pulls atoms together and a very steep repulsion that stops them from overlapping, so atoms behave like slightly sticky, slightly soft spheres.

## Definition

The **Lennard-Jones (12-6) potential** gives the energy of two neutral atoms at distance $r$:[^israel]

$$U(r) = 4\varepsilon\left[\left(\frac{\sigma}{r}\right)^{12} - \left(\frac{\sigma}{r}\right)^{6}\right] = \varepsilon\left[\left(\frac{r_m}{r}\right)^{12} - 2\left(\frac{r_m}{r}\right)^{6}\right],$$

where $\varepsilon$ is the depth of the well, $\sigma$ the distance at which $U = 0$ and $r_m = 2^{1/6}\sigma \approx 1.12\,\sigma$ the position of the minimum. The $r^{-6}$ term models the van der Waals attraction, the $r^{-12}$ term the repulsion of overlapping electron clouds.[^israel] Its curve, the derivation of $r_m$ and its harmonic approximation near the minimum are in [[Potential Energy#Deeper (L2)]]; this note is about what the two terms mean and how force fields use them.

> [!tip] In plain words
> Far apart, the atoms attract each other weakly; too close, they repel violently. Halving the distance multiplies the attraction term by 64 and the repulsion term by 4,096. The energy is lowest at $r_m$, where the two forces balance.

## Why it matters

- **The nonbonded term of force fields.** Molecular mechanics force fields such as AMBER add, for every pair of nonbonded atoms, a term $A_{ij}/r^{12} - B_{ij}/r^6$ to the Coulomb term ([[Force Field]]).[^cornell] Every step of [[Molecular Dynamics Simulation]], every energy minimization, and the van der Waals part of most [[Molecular Docking|docking]] scores evaluate it millions of times.
- **Shape and packing.** The steep wall makes atoms nearly hard spheres of diameter about $\sigma$, which is why structures are described with van der Waals radii and why overlapping atoms (steric clashes) flag an error in a structural model ([[Protein Structure]]).
- **Many weak contacts.** One contact is worth well under $k_BT$, but a folded protein core or a binding interface sums hundreds of them ([[Intermolecular Force]], [[Binding Free Energy]]).[^alberts]
- **The model system of simulation.** Atoms interacting through this potential are the standard test system of simulation methods.[^frenkel]

## Core (L2)

### Two terms, two physical origins

![[lennard-jones-energy-terms.svg]]

- **Attraction, $-r^{-6}$.** Fluctuating electron clouds create instantaneous dipoles that induce dipoles in neighbours: the **dispersion** (London) interaction, present between all atoms and falling as $r^{-6}$. Thermally averaged interactions between permanent and induced dipoles share the same $r^{-6}$ law; together they are the van der Waals interaction.[^israel]
- **Repulsion, $+r^{-12}$.** At short range, electron clouds cannot overlap (Pauli exclusion), and the energy climbs very steeply. The exponent 12 has no deep justification: it is a convenient steep function (the square of $r^{-6}$, cheap to compute); an exponential describes the real repulsion better.[^israel]

The figure shows how the sum behaves: repulsion dominates below $r_m$, attraction above. The table of the code below quantifies the asymmetry. Pushing atoms 10 % inside $\sigma$ costs $+6.6\,\varepsilon$, 20 % inside $+43\,\varepsilon$; pulling them apart to $2\sigma$ leaves $-0.06\,\varepsilon$. Atoms are hard on the inside and barely sticky on the outside.

### Reading the parameters against $k_BT$

For atoms of biomolecules, $\varepsilon$ is a fraction of a kJ/mol: Alberts gives 0.4 kJ/mol per atom for a van der Waals attraction in water, against $RT = 2.48$ kJ/mol at 25 °C.[^alberts] A single contact is therefore about $0.16\ k_BT$ deep and breaks constantly; only many simultaneous contacts make a stable structure. In contrast, the wall is effectively infinite on the thermal scale: at $0.8\,\sigma$ it is $43\,\varepsilon \approx 7\ k_BT$ for that $\varepsilon$, so thermal motion never pushes atoms much inside $\sigma$, and $\sigma$ acts as a contact diameter.

### Parameters per atom type, combined per pair

A force field cannot tabulate every pair; it gives each atom type its own parameters and combines them. In AMBER, each type $i$ has a radius $R^*_i$ and a depth $\varepsilon_i$; for a pair, the minimum lies at $r_{m,ij} = R^*_i + R^*_j$ and the depth is the geometric mean $\varepsilon_{ij} = \sqrt{\varepsilon_i\varepsilon_j}$, giving $A_{ij} = \varepsilon_{ij}\, r_{m,ij}^{12}$ and $B_{ij} = 2\varepsilon_{ij}\, r_{m,ij}^{6}$.[^cornell] The first form of the definition follows with $\sigma_{ij} = (A_{ij}/B_{ij})^{1/6}$ and $\varepsilon_{ij} = B_{ij}^2/(4A_{ij})$. With $N$ atom types, $2N$ numbers generate all $N(N+1)/2$ pair potentials.

### Bio: packing a protein core

Nonpolar side chains buried in a protein core touch many neighbours at once ([[Protein Structure]]). Each contact near $r_m$ contributes about $-\varepsilon$; the steep wall forbids any overlap. The result is a jigsaw: side chains must adopt shapes that fill space without clashing. A gap costs attraction (atoms lost from $r_m$), an overlap costs repulsion, and the repulsive side is far steeper (Worked example). In water, the same atoms made contacts with solvent before folding or binding, so what matters is the **difference** of Lennard-Jones energies between the two states, a point developed in [[Binding Free Energy]] and [[Hydrophobic Effect]].

## Advanced (L3)

### A short-range interaction: cutoffs and tail corrections

For a uniform density $\rho$ of atoms, the energy one atom gets from all partners beyond a distance $r_c$ is $2\pi\rho\int_{r_c}^\infty r^2 U(r)\,dr$ (the factor $\frac{1}{2}$ avoids counting each pair twice). The integrand falls as $r^{-4}$, so the integral converges:

$$u_\text{tail} = \frac{8\pi}{3}\rho\,\varepsilon\sigma^3\left[\frac{1}{3}\left(\frac{\sigma}{r_c}\right)^9 - \left(\frac{\sigma}{r_c}\right)^3\right].$$

> [!tip] In plain words
> Add up the weak attraction of all the atoms beyond the cutoff. The total is finite and shrinks quickly: once $r_c$ is well beyond $\sigma$, doubling it divides the correction by about 8.

Simulations therefore truncate the Lennard-Jones interaction at a cutoff and, when needed, add this analytic correction.[^frenkel] Coulomb's $1/r$ is the opposite case: its shell sum grows with distance, so it cannot be truncated this way ([[Coulomb's Law#Advanced (L3)]], [[Debye Length]]). At $r_c = 2.5\,\sigma$ a single pair is left at $-0.016\,\varepsilon$, yet the tail sums to $-0.43\,\varepsilon$ per atom in a dense liquid (Exercise 4): small pair energies, many partners.

### Many atoms: a rugged energy landscape

A cluster of $N$ atoms has energy $\sum_{i<j} U(r_{ij})$ over $3N$ coordinates. For $N = 4$, all six pairs can sit at $r_m$ (a regular tetrahedron), so the minimum is exactly $-6\,\varepsilon$. From $N = 5$ on, the pairs **cannot** all sit at $r_m$: the best arrangement compromises (frustration), and the number of local minima grows quickly. Minimizing from random starts (code below) finds the lowest known $N = 13$ structure, an icosahedron with one central atom and 42 near contacts, at $-44.33\,\varepsilon$, from only one start in thirty; the others stop in higher local minima. Energy minimization of a protein with a force field meets the same problem on a vastly larger scale: [[Gradient Descent]] finds the nearest minimum, not the lowest ([[Free Energy Landscape]]).

### Limits of the model

- **Pairwise and fixed.** Real dispersion energies are not exactly pairwise additive, and the polarizability of an atom depends on its surroundings;[^israel] force fields absorb these effects into effective parameters fitted for condensed phases.[^cornell]
- **The wrong wall.** The $r^{-12}$ wall is too steep compared with the true exponential repulsion, which matters at high compression, and its divergence at $r \to 0$ is a numerical nuisance whenever atoms are allowed to overlap, as when a ligand is placed by hand or an atom is grown from nothing in a free-energy calculation.
- **No direction.** The potential is spherical: directional interactions such as hydrogen bonds come from the Coulomb term and from the geometry of the partners ([[Hydrogen Bond]]).

## Mathematical representation

- $r$ distance between atoms (m or Å); $\varepsilon$ well depth (J or kJ/mol); $\sigma$ zero crossing; $r_m = 2^{1/6}\sigma$ minimum.
- **Two forms**: $U = 4\varepsilon[(\sigma/r)^{12} - (\sigma/r)^6] = A/r^{12} - B/r^6$, with $A = 4\varepsilon\sigma^{12} = \varepsilon r_m^{12}$, $B = 4\varepsilon\sigma^6 = 2\varepsilon r_m^6$; inversely $\sigma = (A/B)^{1/6}$, $\varepsilon = B^2/4A$.
- **Force** (positive = repulsive): $F(r) = -\dfrac{dU}{dr} = \dfrac{24\varepsilon}{r}\left[2\left(\dfrac{\sigma}{r}\right)^{12} - \left(\dfrac{\sigma}{r}\right)^6\right]$.
- **Combining (AMBER)**: $r_{m,ij} = R^*_i + R^*_j$, $\varepsilon_{ij} = \sqrt{\varepsilon_i\varepsilon_j}$.[^cornell]
- **Many atoms**: $U_\text{tot}(\mathbf r_1, \dots, \mathbf r_N) = \sum_{i<j} U(|\mathbf r_i - \mathbf r_j|)$, $\mathbf F_i = -\nabla_i U_\text{tot}$.
- **Reduced units**: $x = r/\sigma$, $u = U/\varepsilon$: $u(x) = 4(x^{-12} - x^{-6})$, a single parameter-free curve.
- **Tail per atom**: $u_\text{tail} = \frac{8\pi}{3}\rho\varepsilon\sigma^3[\frac{1}{3}(\sigma/r_c)^9 - (\sigma/r_c)^3]$.

## Computational representation

A by-hand pair energy, the AMBER combining rule, then a vectorized cluster energy with its analytic gradient, minimized with SciPy from random starts.

```python
import math
import numpy as np
from scipy.optimize import minimize


def lj(r, eps=1.0, sigma=1.0):
    """12-6 Lennard-Jones pair energy; reduced units by default (r in sigma, energy in eps)."""
    sr6 = (sigma / r) ** 6
    return 4 * eps * (sr6 * sr6 - sr6)


def combine(r_star_i, eps_i, r_star_j, eps_j):
    """AMBER-style pair parameters: r_min = R*_i + R*_j, eps = geometric mean; returns A, B
    of U = A / r**12 - B / r**6."""
    r_min, eps = r_star_i + r_star_j, math.sqrt(eps_i * eps_j)
    return eps * r_min**12, 2 * eps * r_min**6, r_min, eps


def cluster_energy(flat):
    """Total pair energy (units of eps) and its gradient for N atoms, flat = 3N coordinates."""
    x = flat.reshape(-1, 3)
    d = x[:, None, :] - x[None, :, :]
    r2 = (d**2).sum(-1) + np.eye(len(x))           # dummy 1 on the diagonal avoids 0 / 0
    inv6 = np.where(np.eye(len(x), dtype=bool), 0.0, r2**-3)
    energy = 2 * (inv6**2 - inv6).sum()             # 4 eps sum over pairs = 2 eps sum over i != j
    coef = (-48 * inv6**2 + 24 * inv6) / r2         # (dU/dr) / r for each pair
    grad = (coef[:, :, None] * d).sum(1)
    return energy, grad.ravel()


print(" r/sigma   U/eps")
for x in (0.8, 0.9, 1.0, 2 ** (1 / 6), 1.5, 2.0, 2.5):
    print(f"{x:8.3f} {lj(x):+8.3f}")

A, B, r_min, eps = combine(1.9, 0.36, 1.66, 0.88)   # invented C-like and O-like atom types (Å, kJ/mol)
print(f"pair: r_min = {r_min:.2f} Å, eps = {eps:.3f} kJ/mol, A = {A:.3e}, B = {B:.1f}")
print(f"check: U(r_min) = {A / r_min**12 - B / r_min**6:.3f} kJ/mol")

rng = np.random.default_rng(0)
for n in (4, 5, 13):
    runs = [minimize(cluster_energy, rng.uniform(-1.0, 1.0, 3 * n), jac=True, method="BFGS")
            for _ in range(30)]                     # 30 random starts in a cube of side 2 sigma
    best = min(runs, key=lambda res: res.fun)
    x = best.x.reshape(-1, 3)
    dist = np.linalg.norm(x[:, None] - x[None], axis=-1)
    contacts = int(((dist > 0) & (dist < 1.25)).sum() // 2)   # pairs near r_min = 1.122
    hits = sum(abs(res.fun - best.fun) < 1e-3 for res in runs)
    print(f"N = {n:2d}: lowest {best.fun:8.3f} eps, {contacts:2d} contact pairs, found by {hits:2d}/30 starts")
```

```text
 r/sigma   U/eps
   0.800  +42.949
   0.900   +6.636
   1.000   +0.000
   1.122   -1.000
   1.500   -0.320
   2.000   -0.062
   2.500   -0.016
pair: r_min = 3.56 Å, eps = 0.563 kJ/mol, A = 2.332e+06, B = 2291.5
check: U(r_min) = -0.563 kJ/mol
N =  4: lowest   -6.000 eps,  6 contact pairs, found by 23/30 starts
N =  5: lowest   -9.104 eps,  9 contact pairs, found by 19/30 starts
N = 13: lowest  -44.327 eps, 42 contact pairs, found by  1/30 starts
```

The analytic gradient is what simulation codes compute as forces. For $N = 4$ and 5, the starts that miss the minimum end with atoms that drifted out of range, where forces vanish; for $N = 13$ they end in genuine higher minima. Production codes add neighbour lists and cutoffs so that the cost grows as $N$ rather than $N^2$.

## Worked example

> [!example] A buried methyl group (illustrative parameters and geometry)
> Take $\varepsilon = 0.4$ kJ/mol (the per-atom order of magnitude of a van der Waals attraction[^alberts]) and $\sigma = 3.4$ Å, so $r_m = 3.82$ Å. A methyl carbon in a protein core has ten neighbouring atoms at 3.8, 3.9, 4.0, 4.0, 4.1, 4.1, 4.2, 4.2, 4.3 and 4.4 Å (invented).
> 1. **One contact at 3.8 Å** (close to $r_m$): $U = -0.40$ kJ/mol, $0.16\ k_BT$ at 25 °C.
> 2. **All ten**: $\sum U = -3.46$ kJ/mol $\approx -1.4\ k_BT$: each farther neighbour adds less, but together they make a group's worth of stabilization.
> 3. **A clash**: move one neighbour from 3.8 to 3.2 Å, about 6 % inside $\sigma$: its term goes from −0.40 to +1.01 kJ/mol, wiping out 40 % of the group's gain; at 3.0 Å it is +3.79 kJ/mol, more than the whole gain.
> 4. **Reading.** Packing rewards filling space gently and punishes overlap brutally. Swapping a large side chain for a smaller one removes contacts (a small, additive loss per atom), while forcing a larger one into the same space creates clashes (a large, abrupt cost): the asymmetry of the potential.

## Common misconceptions

> [!warning] "The exponent 12 comes from the physics of repulsion"
> Only the 6 does (dispersion). The 12 was chosen because it is steep and cheap; the true repulsion is closer to exponential.[^israel] Different force fields could use other forms with similar results near contact.

> [!warning] "$\sigma$ is the distance at which two atoms sit"
> At $\sigma$ the energy is zero. The preferred distance is the minimum, $r_m = 1.12\,\sigma$. Mixing the two conventions shifts every contact by 12 %, a classic bug when converting force-field parameters ($R^*$ is half of an $r_m$, not a $\sigma$).

> [!warning] "A strongly negative Lennard-Jones energy means strong binding in water"
> The force-field energy of a complex counts contacts made, not contacts lost: before binding, both partners touched water. In solution, what matters is the change, and the free energy adds solvent and entropy terms that the pair potential does not contain ([[Binding Free Energy]], [[Hydrophobic Effect]]).

## Exercises

> [!question] Exercise 1 (L2)
> A force field lists $A = 2.332 \times 10^6$ kJ mol⁻¹ Å¹² and $B = 2291.5$ kJ mol⁻¹ Å⁶ for a pair. Compute $\sigma$, $\varepsilon$ and $r_m$, and check against the `combine` output.

> [!success]- Solution
> $\sigma = (A/B)^{1/6} = (1017.7)^{1/6} = 3.17$ Å; $\varepsilon = B^2/4A = 2291.5^2/(9.328 \times 10^6) = 0.563$ kJ/mol; $r_m = 2^{1/6} \times 3.17 = 3.56$ Å. These are the invented C-like and O-like types combined in the code: $r_m = 1.90 + 1.66$ Å and $\varepsilon = \sqrt{0.36 \times 0.88}$.

> [!question] Exercise 2 (L2)
> At which distance is the attractive force strongest, and how large is it in units of $\varepsilon/\sigma$? What does this number mean for pulling two atoms apart?

> [!success]- Solution
> Set $dF/dr = 0$: $F = \frac{24\varepsilon}{\sigma}(2x^{-13} - x^{-7})$, $dF/dx \propto -26x^{-14} + 7x^{-8} = 0$, so $x^6 = 26/7$ and $r = (26/7)^{1/6}\sigma = 1.244\,\sigma$, where $F = -2.40\,\varepsilon/\sigma$. Any pulling force larger than this separates the pair: beyond $1.244\,\sigma$ the restoring force weakens as the atoms move apart, which is what rupture means.

> [!question] Exercise 3 (L2)
> With $\varepsilon = 0.4$ kJ/mol, how much does the energy rise when a contact is compressed from $r_m$ to $0.9\,\sigma$, and to $0.8\,\sigma$? Express both in $k_BT$ at 25 °C ($RT = 2.48$ kJ/mol) and comment on how far thermal motion can compress a contact.

> [!success]- Solution
> From the table: $6.636 - (-1) = 7.64\,\varepsilon = 3.05$ kJ/mol $= 1.2\ k_BT$; and $42.949 + 1 = 43.9\,\varepsilon = 17.6$ kJ/mol $= 7.1\ k_BT$. Thermal fluctuations of order $k_BT$ reach about $0.9\,\sigma$ but practically never $0.8\,\sigma$ (Boltzmann factor $e^{-7.1} \approx 8 \times 10^{-4}$, [[Boltzmann Distribution]]): contact distances in structures are sharply bounded from below.

> [!question] Exercise 4 (L3)
> Derive $u_\text{tail}$ and evaluate it for $r_c = 2.5\,\sigma$ and a liquid-like density $\rho\sigma^3 = 0.8$ (illustrative). Why can the same calculation not be done for the Coulomb potential?

> [!success]- Solution
> $2\pi\rho\int_{r_c}^\infty r^2 4\varepsilon[\sigma^{12}r^{-12} - \sigma^6 r^{-6}]dr = 8\pi\rho\varepsilon[\frac{\sigma^{12}}{9r_c^9} - \frac{\sigma^6}{3r_c^3}] = \frac{8\pi}{3}\rho\varepsilon\sigma^3[\frac{1}{3}(\sigma/r_c)^9 - (\sigma/r_c)^3]$. Numerically $\frac{8\pi}{3} \times 0.8 \times (8.7 \times 10^{-5} - 0.064) = -0.43\,\varepsilon$ per atom, a modest correction added once. For Coulomb, $\int^\infty r^2 \cdot r^{-1}dr$ diverges: the tail is not small, and only neutrality and screening (Ewald methods, or salt) make the sum converge.

> [!question] Exercise 5 (L3, Python)
> Explain why the $N = 4$ minimum is exactly $-6\,\varepsilon$. Then, with `cluster_energy` and 100 random starts per size, find the lowest energies for $N$ = 5, 6 and 7 and compare each with $-N(N-1)/2$, the value if every pair could sit at $r_m$.

> [!success]- Solution
> Four points can be mutually equidistant (a regular tetrahedron of edge $r_m$), so all six pairs reach $-\varepsilon$ at once. Five or more cannot, in three dimensions.
> ```python
> rng = np.random.default_rng(1)
> for n in (5, 6, 7):
>     best = min((minimize(cluster_energy, rng.uniform(-1.0, 1.0, 3 * n), jac=True, method="BFGS")
>                 for _ in range(100)), key=lambda res: res.fun)
>     pairs = n * (n - 1) // 2
>     print(f"N = {n}: {best.fun:8.3f} eps, bound if every pair sat at r_min: {-pairs}")
> ```
> Output: `-9.104` against −10, `-12.712` against −15, `-16.505` against −21. The gap grows with $N$: geometry frustrates pairwise optima, and the structure is a compromise. With 30 starts instead of 100, $N = 6$ can end at a higher minimum (−12.303 with this seed): searching a rugged landscape needs many starts or smarter global methods, the core difficulty of structure prediction by energy minimization.

## Mastery checklist

- [ ] 1 Recognized: I can write the 12-6 potential in its $\sigma$ and $A/B$ forms and name the meaning of $\varepsilon$, $\sigma$ and $r_m$.
- [ ] 2 Understood: I can explain the physical origin of each term, why atoms behave as soft spheres, and why one contact is weak but packing matters.
- [ ] 3 Practiced: I can convert force-field parameters, apply a combining rule, and compute cluster energies and forces in Python.
- [ ] 4 Applied: I read the nonbonded parameters of a real force field, or computed the van der Waals contacts and clashes of a real structure.
- [ ] 5 Explained: I can teach cutoffs and tail corrections, frustration and rugged landscapes, and why force-field energies in vacuum are not binding free energies.

## References

[^israel]: [[Intermolecular and Surface Forces (Israelachvili)]], 3rd ed. (2011), treatment of van der Waals forces (dispersion and dipole interactions falling as $r^{-6}$), repulsive forces and the Lennard-Jones potential, and nonadditivity of dispersion (cited at book level).
[^cornell]: [[Cornell 1995 - A Second Generation Force Field for the Simulation of Proteins, Nucleic Acids, and Organic Molecules]], *Journal of the American Chemical Society* 117(19):5179-5197 (nonbonded $A/R^{12} - B/R^6$ plus Coulomb terms; per-atom van der Waals radius and well depth; parameters for condensed phases). The combining rule is quoted as implemented in AMBER, checked through secondary sources only.
[^frenkel]: [[Understanding Molecular Simulation (Frenkel)]], 2nd ed. (2002), basics of molecular dynamics and Monte Carlo with the Lennard-Jones system as model, truncation of the potential and tail corrections (cited at book level).
[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), cell chemistry: strengths of noncovalent bonds in water (van der Waals attraction about 0.4 kJ/mol per atom) and stability from many weak bonds.
