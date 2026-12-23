---
aliases:
  - Gauss Law
  - Gauss's Theorem
  - Poisson Equation
  - Poisson's Equation
  - Laplace Equation
  - Théorème de Gauss
  - Équation de Poisson
tags:
  - type/concept
  - domain/physics
  - domain/mathematics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Electric Charge]]"
  - "[[Electric Field]]"
  - "[[Electric Potential]]"
  - "[[Coulomb's Law]]"
  - "[[Multiple Integral]]"
  - "[[Partial Derivative]]"
  - "[[Gradient]]"
related:
  - "[[Dielectric Constant]]"
  - "[[Capacitance]]"
  - "[[Poisson-Boltzmann Equation]]"
  - "[[Debye Length]]"
  - "[[Boltzmann Distribution]]"
  - "[[Membrane Potential]]"
  - "[[DNA]]"
projects: []
sources:
  - "[[University Physics (OpenStax)]]"
  - "[[MIT 18.02SC - Multivariable Calculus]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
  - "[[Watson 1953 - Molecular Structure of Nucleic Acids]]"
  - "[[Physical Biology of the Cell (Phillips)]]"
  - "[[Honig 1995 - Classical Electrostatics in Biology and Chemistry]]"
---

# Gauss's Law

> [!abstract]
> The total electric field flowing out of any closed surface equals the charge inside divided by $\varepsilon_0$; written point by point, the same law becomes the Poisson equation $\nabla^2\phi = -\rho/\varepsilon_0$, the equation that continuum electrostatics solves around proteins and DNA.

## Definition

The **electric flux** through a surface $S$ is $\Phi_E = \int_S \mathbf E \cdot d\mathbf A$, where $d\mathbf A$ is a surface element of area $dA$ directed along the normal (outward for a closed surface). **Gauss's law**: for any closed surface,
$$\oint_S \mathbf E \cdot d\mathbf A = \frac{Q_\text{enc}}{\varepsilon_0},$$
where $Q_\text{enc}$ is the net charge inside $S$; charges outside contribute zero net flux.[^up6] $\varepsilon_0 = 8.854\,187\,8188(14) \times 10^{-12}$ F m⁻¹ (CODATA 2022).[^nist] Its local form, combined with $\mathbf E = -\nabla\phi$, is the **Poisson equation** $\nabla^2\phi = -\rho/\varepsilon_0$ (derived below).

> [!tip] In plain words
> Wrap a closed surface around some charges and add up the field coming out through every small patch (∮ is that sum). The total depends only on the charge inside. Field lines from a charge outside go in and come out again, so they cancel.

## Why it matters

- **Fields by symmetry.** For spheres, cylinders and planes, Gauss's law gives the field in one line:[^up6] a globular ion, DNA as a charged rod, a membrane as a charged plane. The uniform field inside a capacitor used in [[Capacitance]] comes from it.
- **The basis of continuum electrostatics.** Poisson-Boltzmann solvers compute the potential around a biomolecule by solving the differential form of Gauss's law with a dielectric that varies in space and mobile ions in the solvent; the outputs are electrostatic potentials on molecular surfaces, pH and salt effects, and solvation energies ([[Poisson-Boltzmann Equation]]).[^honig] The coloured surfaces of structure viewers are solutions of this equation.
- **Local instead of pairwise.** Coulomb's law needs a sum over all pairs of charges ([[Coulomb's Law#Advanced (L3)]]); the Poisson equation is local (a derivative at each point), which is what lets grid-based solvers handle a protein in water with salt.

```mermaid
flowchart LR
    A["Coulomb's law<br/>(pairs of charges)"] --> B["Gauss's law<br/>flux = Q_enc / eps0"]
    B -->|"divergence theorem"| C["div E = rho / eps0"]
    C -->|"E = -grad phi"| D["Poisson equation"]
    D -->|"eps varies in space"| E["div(eps grad phi) = -rho"]
    E -->|"mobile ions follow Boltzmann"| F["Poisson-Boltzmann equation"]
    F --> G["Potentials, pKa shifts,<br/>salt effects, solvation"]
```

## Core (L2)

**Why it holds.** A point charge $q$ at the centre of a sphere of radius $r$ produces a radial field $q/(4\pi\varepsilon_0 r^2)$ over an area $4\pi r^2$: the flux is $q/\varepsilon_0$ whatever $r$, because the area grows exactly as the field decays. Deforming the surface does not change the count of field lines crossing it, a charge outside sends as many lines in as out, and superposition adds the contributions of several charges.[^up6] The surface used, the **Gaussian surface**, is imaginary: it is chosen for convenience.

**Using symmetry.** The law always holds but gives $E$ directly only when symmetry makes $E$ constant and normal over the surface.[^up6] Three cases cover most of biology (derivations: choose a sphere, a coaxial cylinder of length $L$, a "pillbox" straddling the plane):

| Charge distribution | Gaussian surface | Field |
|---|---|---|
| sphere of total charge $Q$ (outside it) | concentric sphere | $E = \dfrac{Q}{4\pi\varepsilon_0 r^2}$, as a point charge |
| infinite line, charge $\lambda$ per length | coaxial cylinder | $E = \dfrac{\lambda}{2\pi\varepsilon_0 r}$ |
| infinite plane, charge $\sigma$ per area | pillbox | $E = \dfrac{\sigma}{2\varepsilon_0}$ on each side |

Two opposite planes ($\pm\sigma$) add their fields between them and cancel outside: $E = \sigma/\varepsilon_0$, the capacitor field ([[Capacitance]]).

**In a dielectric.** In a uniform medium the polarization charge reduces the field by $\varepsilon_r$ ([[Dielectric Constant]]), so the law reads $\oint \varepsilon_0\varepsilon_r \mathbf E \cdot d\mathbf A = Q_\text{free}$: only the free charges need to be counted.

**Bio: DNA as a charged rod.** B-DNA carries two phosphates (charge $-e$ each) per base pair, with a rise of 0.34 nm per base pair,[^watson] so $\lambda = -2e/0.34\ \text{nm} = -9.4 \times 10^{-10}$ C/m. At 1 nm from the axis in water ($\varepsilon_r = 80$), $|E| = 2.1 \times 10^8$ V/m, fifteen times the field across a membrane at rest ([[Capacitance]]). The potential of a line grows **logarithmically**, $\phi(r) = -\frac{\lambda}{2\pi\varepsilon_0\varepsilon_r}\ln r + \text{const}$: from 1 nm to 2 nm it changes by 147 mV, more than five times $k_BT/e$ ([[Electric Potential]]). This is the field-level view of a result found by summing pairs in [[Coulomb's Law]] (energy growing as $\ln n$ with strand length): a long rod's potential never settles, and dissolved counterions crowd around it until salt screens it ([[Debye Length]], [[Poisson-Boltzmann Equation]]).[^pboc]

**The differential form.** For any volume $V$ bounded by $S$, the divergence theorem converts the flux into a volume integral of the **divergence** $\nabla \cdot \mathbf E = \partial E_x/\partial x + \partial E_y/\partial y + \partial E_z/\partial z$ ([[Partial Derivative]]):[^mit]
$$\oint_S \mathbf E \cdot d\mathbf A = \int_V \nabla \cdot \mathbf E \, dV = \frac{1}{\varepsilon_0}\int_V \rho \, dV.$$

> [!tip] In plain words
> Two ways to count the same thing: at the skin, by adding what flows out through every patch, or inside, by adding what springs up at every point. It is like measuring the water leaving a garden by adding up all the taps in it.

Since this holds for every volume, the integrands are equal: $\nabla \cdot \mathbf E = \rho/\varepsilon_0$, with $\rho$ the charge density (C/m³). The divergence measures how much field "springs out" of a point: it is non-zero only where there is charge. With $\mathbf E = -\nabla\phi$ ([[Gradient]], [[Electric Potential]]):
$$\nabla^2 \phi = \frac{\partial^2\phi}{\partial x^2} + \frac{\partial^2\phi}{\partial y^2} + \frac{\partial^2\phi}{\partial z^2} = -\frac{\rho}{\varepsilon_0} \quad \text{(Poisson)}, \qquad \nabla^2\phi = 0 \text{ where } \rho = 0 \quad \text{(Laplace)}.$$

> [!tip] In plain words
> Each ∂² term says how much the potential curves along one direction, and the charge at that point sets their sum. Without charge, an upward curve along one direction is offset by a downward curve along another, so there is no peak and no hollow.

In a uniform dielectric, $\varepsilon_0$ becomes $\varepsilon_0\varepsilon_r$. In one dimension, $\phi'' = -\rho/(\varepsilon_0\varepsilon_r)$: a region without charge has a straight-line potential (constant field).

## Advanced (L3)

**Space-dependent dielectric.** A protein ($\varepsilon_r$ low) in water ($\varepsilon_r \approx 80$), or a membrane core in water, makes $\varepsilon_r$ a function of position. The law for free charges, $\nabla\cdot(\varepsilon_0\varepsilon_r \mathbf E) = \rho_\text{free}$, becomes
$$\nabla \cdot \big(\varepsilon_0\,\varepsilon_r(\mathbf r)\,\nabla\phi\big) = -\rho_\text{free}(\mathbf r).$$

> [!tip] In plain words
> Read it from the inside out. $\nabla\phi$ is the slope of the potential; multiply it by how well the medium screens at that place; then $\nabla\cdot$ measures what springs out of each point. It must equal minus the free charge density there.

**Interface condition.** A thin pillbox across a charge-free boundary gives $\varepsilon_1 E_{1,\perp} = \varepsilon_2 E_{2,\perp}$: the normal field jumps by the ratio of dielectric constants. Across a membrane in water, the field in the core is $80/2 = 40$ times the field in water, so almost the whole membrane potential drops across the hydrocarbon core (Computational representation). This is the field-level version of capacitors in series ([[Capacitance]]).

**Adding mobile ions.** In salt water, ions of valence $z_i$ and bulk concentration $c_i$ arrange themselves in the potential following the [[Boltzmann Distribution]], $c_i(\mathbf r) = c_i\,e^{-z_i e\phi/k_BT}$. Inserting their charge into the Poisson equation gives the Poisson-Boltzmann equation
$$\nabla \cdot \big(\varepsilon_0\varepsilon_r\nabla\phi\big) = -\rho_\text{fixed} - \sum_i z_i e\, c_i\, e^{-z_i e \phi / k_B T},$$
nonlinear in $\phi$; its linearized form yields exponential screening over the [[Debye Length]]. Solving it for a real structure (atomic charges, a dielectric boundary drawn at the molecular surface, salt) is the continuum model of biomolecular electrostatics ([[Poisson-Boltzmann Equation]]).[^honig] Numerical solvers discretize it, for example on a grid with finite differences, as the code below does in one dimension.

> [!tip] In plain words
> Two sorts of charge shape the potential: the fixed ones and the mobile ions, added up over each type (Σ). The ions gather where their energy is low, which changes the potential, which moves the ions. The solution makes the two agree.

## Mathematical representation

| Form | Statement | Use |
|---|---|---|
| integral | $\oint_S \mathbf E\cdot d\mathbf A = Q_\text{enc}/\varepsilon_0$ | symmetric distributions |
| differential | $\nabla\cdot\mathbf E = \rho/\varepsilon_0$ | local, numerical |
| Poisson | $\nabla^2\phi = -\rho/(\varepsilon_0\varepsilon_r)$ | uniform medium |
| generalized | $\nabla\cdot(\varepsilon_0\varepsilon_r(\mathbf r)\nabla\phi) = -\rho_\text{free}$ | proteins, membranes |

$\mathbf E$: electric field (V/m); $d\mathbf A$: oriented surface element (m²); $Q_\text{enc}$: enclosed charge (C); $\rho$: charge density (C/m³); $\phi$: potential (V); $\varepsilon_r$: dielectric constant; $\lambda$, $\sigma$: charge per length (C/m), per area (C/m²).

## Computational representation

Two checks: the flux through a cube around a phosphate does not depend on where the charge sits inside, and is zero if it sits outside; and a finite-difference solution of $\frac{d}{dx}\big(\varepsilon_r \frac{d\phi}{dx}\big) = 0$ across layered media (invented thicknesses; ions ignored) matches the series formula.

```python
import math
import numpy as np

E_CHARGE = 1.602176634e-19       # C, exact
EPS0 = 8.8541878188e-12          # F m^-1, CODATA 2022


def point_field(q, src, p):
    """Field (V/m) at point p of a point charge q (C) at src, in vacuum."""
    d = [p[i] - src[i] for i in range(3)]
    r = math.sqrt(sum(c * c for c in d))
    k = q / (4 * math.pi * EPS0 * r**3)
    return [k * c for c in d]


def flux_through_cube(q, src, half=1e-9, n=200):
    """Outward flux of E through the surface of the cube [-half, half]^3 (midpoint rule, n x n per face)."""
    h = 2 * half / n
    total = 0.0
    for axis in range(3):
        for sign in (-1, 1):
            for i in range(n):
                for j in range(n):
                    p = [0.0, 0.0, 0.0]
                    p[axis] = sign * half
                    p[(axis + 1) % 3], p[(axis + 2) % 3] = -half + (i + 0.5) * h, -half + (j + 0.5) * h
                    total += sign * point_field(q, src, p)[axis] * h * h
    return total


q = -E_CHARGE                                    # one phosphate
for label, src in [("centre", (0, 0, 0)), ("off-centre", (0.6e-9, -0.3e-9, 0.2e-9)), ("outside", (1.5e-9, 0, 0))]:
    phi = flux_through_cube(q, src)
    print(f"charge {label:10s}: flux = {phi:.4e} V m, flux * eps0 / q = {phi * EPS0 / q:.4f}")


def solve_layers(layers, v_total=0.070, n_per_nm=50):
    """Finite differences for d/dx(eps dphi/dx) = 0 with phi(0) = 0, phi(L) = v_total.
    layers: list of (thickness_nm, eps_r). Returns node positions (nm) and potentials (V)."""
    eps = np.concatenate([np.full(int(t * n_per_nm), e, dtype=float) for t, e in layers])
    m = len(eps)                                  # cells; nodes 0..m, interior nodes 1..m-1
    A, b = np.zeros((m - 1, m - 1)), np.zeros(m - 1)
    for i in range(1, m):                         # flux balance at node i (grid step cancels)
        A[i - 1, i - 1] = -(eps[i - 1] + eps[i])
        if i > 1:
            A[i - 1, i - 2] = eps[i - 1]
        if i < m - 1:
            A[i - 1, i] = eps[i]
        else:
            b[i - 1] = -eps[i] * v_total
    phi = np.concatenate([[0.0], np.linalg.solve(A, b), [v_total]])
    return np.arange(m + 1) / n_per_nm, phi


cases = {"water|core eps 2|water": ([(1, 80), (3, 2), (1, 80)], 1),
         "water|core eps 4|water": ([(1, 80), (3, 4), (1, 80)], 1),
         "water|heads 20|core 2|heads 20|water": ([(1, 80), (1, 20), (3, 2), (1, 20), (1, 80)], 2)}
for name, (layers, c) in cases.items():
    x, phi = solve_layers(layers)
    start = sum(t for t, _ in layers[:c])
    i0, i1 = round(start * 50), round((start + layers[c][0]) * 50)
    w = [t / e for t, e in layers]
    e_core = (phi[i1] - phi[i0]) / (layers[c][0] * 1e-9)
    print(f"{name:38s} fraction across core: numeric {(phi[i1] - phi[i0]) / phi[-1]:.4f}, "
          f"analytic {w[c] / sum(w):.4f}, E_core = {e_core:.2e} V/m")
```

```text
charge centre    : flux = -1.8095e-08 V m, flux * eps0 / q = 1.0000
charge off-centre: flux = -1.8095e-08 V m, flux * eps0 / q = 1.0000
charge outside   : flux = 3.5895e-14 V m, flux * eps0 / q = -0.0000
water|core eps 2|water                 fraction across core: numeric 0.9836, analytic 0.9836, E_core = 2.30e+07 V/m
water|core eps 4|water                 fraction across core: numeric 0.9677, analytic 0.9677, E_core = 2.26e+07 V/m
water|heads 20|core 2|heads 20|water   fraction across core: numeric 0.9231, analytic 0.9231, E_core = 2.15e+07 V/m
```

The flux with the charge outside is not exactly zero only because of the quadrature error ($10^{-6}$ of the inside value).

## Worked example

> [!example] The field and potential around DNA, by Gauss's law
> 1. **Charge per length**: $\lambda = -2 \times 1.602 \times 10^{-19}/(0.34 \times 10^{-9}) = -9.42 \times 10^{-10}$ C/m.[^watson]
> 2. **Gaussian surface**: a cylinder of radius $r$ and length $L$ coaxial with the helix (DNA idealized as a long uniform rod). By symmetry $\mathbf E$ is radial and uniform on the side; the end caps carry no flux. $E \cdot 2\pi r L = \lambda L/(\varepsilon_0\varepsilon_r)$.
> 3. **At $r = 1$ nm in water**: $E = 9.42 \times 10^{-10}/(2\pi \times 8.854 \times 10^{-12} \times 80 \times 10^{-9}) = 2.12 \times 10^8$ V/m, pointing toward the axis. In vacuum it would be 80 times larger, $1.7 \times 10^{10}$ V/m.
> 4. **Potential difference** between 1 and 2 nm: $\frac{|\lambda|}{2\pi\varepsilon_0\varepsilon_r}\ln 2 = 0.212 \times 0.693 = 0.147$ V, the potential being lower (more negative) closer to the axis. A cation gains $0.147\ \text{eV} \approx 5.7\ k_BT$ moving in by 1 nm, so cations accumulate near DNA.

## Common misconceptions

> [!warning] "Gauss's law only applies to symmetric charge distributions"
> It holds for every closed surface and every distribution.[^up6] Symmetry is only needed to extract $E$ from the integral by hand; numerical solvers use the differential form without any symmetry.

> [!warning] "Zero flux means zero field on the surface"
> A charge outside the surface creates a field everywhere on it; its lines enter and leave, so the net flux vanishes (the "outside" line of the code). Zero net flux means zero enclosed charge, nothing more.

> [!warning] "The Poisson equation is a different law from Coulomb's"
> For charges in a uniform medium they are equivalent: the Coulomb potential of a point charge solves the Poisson equation. The local form is what generalizes to a dielectric that varies in space and to mobile ions.

## Exercises

> [!question] Exercise 1 (L2)
> A closed surface encloses one Mg²⁺ ion and three phosphates (charge $-e$ each); a fourth phosphate is just outside. Give the flux through the surface in units of $e/\varepsilon_0$, then in V m.

> [!success]- Solution
> $Q_\text{enc} = +2e - 3e = -e$; the outside phosphate does not count. $\Phi = -e/\varepsilon_0 = -1.602 \times 10^{-19}/8.854 \times 10^{-12} = -1.81 \times 10^{-8}$ V m, the value printed by the code.

> [!question] Exercise 2 (L2)
> A membrane surface carries an assumed charge density $\sigma = -0.02$ C/m² (invented value) and is treated as an infinite plane in water ($\varepsilon_r = 80$, ions ignored). Compute the field on the water side if all field lines leave into the water (the low-dielectric interior carries almost none), and compare with the symmetric-plane formula.

> [!success]- Solution
> Pillbox with one face in water: $\varepsilon_0\varepsilon_r E A = |\sigma| A$, so $E = 0.02/(8.854 \times 10^{-12} \times 80) = 2.8 \times 10^7$ V/m, directed toward the surface. The symmetric formula $\sigma/(2\varepsilon_0\varepsilon_r)$ gives half of that, $1.4 \times 10^7$ V/m: which applies depends on where the field lines can go, which is set by the dielectric on each side.

> [!question] Exercise 3 (L2)
> A slab $-d/2 < x < d/2$ carries a uniform charge density $\rho$ in a medium $\varepsilon_r$. Solve $\phi'' = -\rho/(\varepsilon_0\varepsilon_r)$ with $\phi'(0) = 0$ (symmetry) and give the field at the faces. Check it with Gauss's law.

> [!success]- Solution
> Integrating twice: $\phi'(x) = -\rho x/(\varepsilon_0\varepsilon_r)$, $\phi(x) = \phi(0) - \rho x^2/(2\varepsilon_0\varepsilon_r)$, a parabola. $E = -\phi' = \rho x/(\varepsilon_0\varepsilon_r)$, so at the faces $E = \rho d/(2\varepsilon_0\varepsilon_r)$. Gauss: a pillbox of area $A$ from $-d/2$ to $d/2$ encloses $\rho A d$ and has two faces: $2EA\varepsilon_0\varepsilon_r = \rho A d$, the same result.

> [!question] Exercise 4 (L3, Python)
> With `solve_layers`, compute the fraction of a 70 mV potential that drops across a 3 nm core of $\varepsilon_r = 2$ when each water layer is made 0.2, 1 and 5 nm thick. Why is the answer almost insensitive to the water thickness?

> [!success]- Solution
> ```python
> for t in (0.2, 1, 5):
>     layers = [(t, 80), (3, 2), (t, 80)]
>     x, phi = solve_layers(layers)
>     i0, i1 = round(t * 50), round((t + 3) * 50)
>     print(t, round((phi[i1] - phi[i0]) / phi[-1], 4))
> ```
> Output: `0.2 0.9967`, `1 0.9836`, `5 0.9231`. Each layer counts as $d/\varepsilon_r$: 3 nm of core weighs 1.5 nm, a 1 nm water layer only 0.0125 nm. The voltage drops where $d/\varepsilon_r$ is large. (Real water contains ions, which carry most of the remaining potential in thin diffuse layers: [[Poisson-Boltzmann Equation]].)

> [!question] Exercise 5 (L3)
> Derive the interface condition $\varepsilon_1 E_{1,\perp} = \varepsilon_2 E_{2,\perp}$ for a boundary carrying no free charge, and use it to explain why field lines from a charge in water tend to avoid entering a protein.

> [!success]- Solution
> Take a pillbox of face area $A$ straddling the boundary, with negligible height. The free charge inside is zero, so the flux of $\varepsilon_0\varepsilon_r\mathbf E$ through it vanishes: $\varepsilon_2 E_{2,\perp} A - \varepsilon_1 E_{1,\perp} A = 0$. Inside a low-$\varepsilon_r$ protein, the normal field must be larger for the same flux of $\varepsilon\mathbf E$; equivalently, crossing into the protein costs field energy ($\propto \varepsilon E^2$ per volume, rising as $1/\varepsilon$ for fixed $\varepsilon E$), so the field of a charge in water is pushed away from the protein, which is the field-level picture of the Born penalty in [[Dielectric Constant]].

## Mastery checklist

- [ ] 1 Recognized: I can state Gauss's law in integral form and the Poisson equation.
- [ ] 2 Understood: I can explain why the flux does not depend on the surface, and derive the fields of a sphere, a line and a plane.
- [ ] 3 Practiced: I can compute the field and potential around DNA and solve a 1D Poisson problem by finite differences in Python.
- [ ] 4 Applied: I ran a Poisson-Boltzmann solver on a real structure and can say which dielectric constants, charges and salt concentration it used.
- [ ] 5 Explained: I can teach how Coulomb's law becomes the Poisson and Poisson-Boltzmann equations, and why the membrane potential drops across the hydrocarbon core.

## References

[^up6]: [[University Physics (OpenStax)]], Volume 2, ch. 6 "Gauss's Law" (electric flux, Gauss's law, application to charge distributions with spatial symmetry).
[^mit]: [[MIT 18.02SC - Multivariable Calculus]], vector calculus (flux, surface integrals and the divergence theorem).
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA 2022: vacuum electric permittivity; elementary charge (exact).
[^watson]: [[Watson 1953 - Molecular Structure of Nucleic Acids]], *Nature* (3.4 Å rise per residue; two chains, hence two phosphates per base pair).
[^pboc]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), treatment of electrostatics in salty solutions (counterions around charged macromolecules, screening by salt).
[^honig]: [[Honig 1995 - Classical Electrostatics in Biology and Chemistry]], *Science* 268:1144-1149 (continuum electrostatics of molecules in aqueous solution: potentials, pH-dependent properties, ionic-strength effects, solvation energies).
