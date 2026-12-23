---
aliases:
  - Relative Permittivity
  - Permittivity
  - Dielectric
  - Born Energy
  - Constante diélectrique
  - Permittivité relative
tags:
  - type/concept
  - domain/physics
  - domain/chemistry
  - domain/biology
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Coulomb's Law]]"
  - "[[Electric Field]]"
  - "[[Electric Potential]]"
  - "[[Capacitance]]"
  - "[[Water]]"
related:
  - "[[Gauss's Law]]"
  - "[[Debye Length]]"
  - "[[Poisson-Boltzmann Equation]]"
  - "[[Intermolecular Force]]"
  - "[[Hydrophobic Effect]]"
  - "[[Protein Tertiary Structure]]"
  - "[[Acid-Base Equilibrium]]"
  - "[[Cell Membrane]]"
  - "[[Ion Channel]]"
projects: []
sources:
  - "[[University Physics (OpenStax)]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
  - "[[Lehninger Principles of Biochemistry (Nelson)]]"
  - "[[Phillips 2018 - Membranes by the Numbers]]"
  - "[[Intermolecular and Surface Forces (Israelachvili)]]"
  - "[[Biochemistry (Berg)]]"
  - "[[Physical Biology of the Cell (Phillips)]]"
  - "[[Honig 1995 - Classical Electrostatics in Biology and Chemistry]]"
  - "[[Schutz 2001 - What Are the Dielectric Constants of Proteins and How to Validate Electrostatic Models]]"
  - "[[Isom 2011 - Large Shifts in pKa Values of Lysine Residues Buried Inside a Protein]]"
---

# Dielectric Constant

> [!abstract]
> An insulating medium weakens the electric field of a charge by the factor $\varepsilon_r$, its dielectric constant: water ($\approx 80$) screens charges strongly, the oily core of a membrane or a protein ($\approx 2$ to a few) hardly at all, so moving a charge from water into such a medium costs tens of $k_BT$.

## Definition

When an insulator fills the space between the plates of a capacitor, the capacitance is multiplied by a dimensionless factor $\kappa \ge 1$, the **dielectric constant** of the material; at fixed charge, the voltage and the field between the plates are divided by $\kappa$.[^up84] Equivalently, $\kappa = E_0/E$, the ratio of the field in vacuum to the net field inside the material.[^up85] It is also written $\varepsilon_r$ (**relative permittivity**), and $\varepsilon = \varepsilon_r \varepsilon_0$ is the **permittivity** of the medium, with $\varepsilon_0 = 8.854\,187\,8188(14) \times 10^{-12}$ F m⁻¹ (CODATA 2022).[^nist] This note uses $\varepsilon_r$, as [[Coulomb's Law]] does; [[Capacitance]] uses $\kappa$.

## Why it matters

- **Continuum electrostatics.** Poisson-Boltzmann solvers compute electrostatic potentials, pH-dependent properties, salt effects and solvation energies of biomolecules by treating water as a medium of high dielectric constant and the molecule as a region of low dielectric constant ([[Poisson-Boltzmann Equation]], [[Gauss's Law]]).[^honig] The value chosen for the protein changes the results, and there is no unique correct one.[^schutz]
- **Buried charges and pKa.** Burying an ionizable group shifts its pKa, because the charged form loses its screening ([[Acid-Base Equilibrium]]); internal groups with shifted pKa values take part in catalysis and proton transport.[^isom] Assigning protonation states to a structure before docking or simulation means estimating this effect.
- **Why membranes need channels.** The hydrocarbon core of a bilayer has a dielectric constant of about 2,[^phillips] and the Born energy computed below makes a bare ion in it about $10^{-30}$ times less likely than in water: ions cross through [[Ion Channel|channels]] and transporters, not through lipid ([[Cell Membrane]]).
- **Reading structures.** Charged side chains sit mostly at the protein surface;[^berg] a buried charge in a PDB structure is a signal: look for its partner (a salt bridge, hydrogen bonds or a metal ion).

## Core (L2)

**Polarization.** A field shifts the electron cloud of every molecule against its nucleus (induced dipoles) and, in a polar substance such as water, rotates the permanent molecular dipoles toward the field direction.[^up85] Either way the material develops a bound charge on its faces that opposes the applied field, so the net field is $E = E_0 / \varepsilon_r$.[^up85] Polar liquids, whose permanent dipoles reorient, have large $\varepsilon_r$; nonpolar ones only shift electrons and stay near 2 ([[Water]], [[Intermolecular Force]]).

| Medium | $\varepsilon_r$ | Note |
|---|---:|---|
| vacuum | 1 | by definition |
| hydrocarbon core of a lipid bilayer | about 2 | [^phillips] |
| protein interior | no unique value; 4 is a common modelling choice | model-dependent[^schutz]; 4 is assumed in this vault's examples |
| water | about 80 | [^up8][^lehninger] |

**Screening.** Around a point charge $q$ in a uniform dielectric, the field is $E = q/(4\pi\varepsilon_0\varepsilon_r r^2)$: all Coulomb forces and energies are divided by $\varepsilon_r$ (a consequence of [[Gauss's Law]] with the bound charge included). [[Coulomb's Law]] turns this into the Bjerrum length, 0.7 nm in water. This note follows the other consequence: the energy of a single charge depends on its medium.

**The cost of a charge: the Born energy.** Model a charged group as a conducting sphere of radius $a$ carrying $Q = ze$. Outside it, the potential is that of a point charge, so the surface sits at $V = Q/(4\pi\varepsilon_0\varepsilon_r a)$: the sphere is a capacitor with $C = Q/V = 4\pi\varepsilon_0\varepsilon_r a$. Charging it stores ([[Capacitance]])
$$U_\text{Born} = \frac{Q^2}{2C} = \frac{z^2 e^2}{8\pi\varepsilon_0\,\varepsilon_r\,a}.$$

> [!tip] In plain words
> The energy needed to pack a charge onto a small ball. The charge counts squared: doubling it costs four times more. A larger ball, or a medium that screens charges better, lowers the cost, because $a$ and $\varepsilon_r$ sit at the bottom.

This self-energy of an ion in a continuous medium is the Born energy.[^isr] Moving the charge from medium 1 to medium 2 costs
$$\Delta G_{1 \to 2} = \frac{z^2 e^2}{8\pi\varepsilon_0\,a}\left(\frac{1}{\varepsilon_2} - \frac{1}{\varepsilon_1}\right).$$

> [!tip] In plain words
> Take the cost of holding the charge in medium 2 and subtract the cost in medium 1. Moving from a medium that screens well (large $\varepsilon$) to one that screens poorly gives a positive number: energy must be paid, and more for a small ion.

![[dielectric-born-energy-curve.svg]]

**Bio: why burying a charge inside a protein is costly.** For a unit charge with an assumed radius of 0.2 nm, $U_\text{Born}$ is 1.75 $k_BT$ in water and 35 $k_BT$ in a medium of $\varepsilon_r = 4$: burying it costs about 33 $k_BT$, 83 kJ/mol (Computational representation). Every unpaired buried charge adds such a bill to the folded state. Hence the rule visible in structures: charged residues on the surface, nonpolar ones inside ([[Hydrophobic Effect]], [[Protein Tertiary Structure]]).[^berg] When a charge is buried, a partner pays part of the bill: in the same model, an ion pair in contact costs half as much as two separate buried charges (Worked example).

## Advanced (L3)

**The cost shifts pKa.** If the charged form of an ionizable group is destabilized by $\Delta G$ relative to its neutral form, the equilibrium shifts toward the neutral form by $\Delta\text{p}K_a = \Delta G / (RT\ln 10)$ ([[Acid-Base Equilibrium]]): a buried Lys loses its proton more easily (lower pKa), a buried Asp or Glu keeps it (higher pKa). With the uniform $\varepsilon_r = 4$ model, 33 $k_BT$ is a 14.5-unit shift, which would leave a buried Lys neutral at any physiological pH. Engineered proteins with Lys placed at 25 internal positions did show large shifts, but their size varied from position to position, as if the apparent polarizability of the interior changed from place to place; some shifts also depended on interactions with surface carboxylates.[^isom]

**A model parameter, not a material constant.** Inside a protein, $\varepsilon_r$ lumps together electronic polarization, reorientation of polar groups, side-chain and backbone relaxation, and water penetration. Its best value depends on the model that uses it, and the value that reproduces self-energies (such as pKa shifts) is not the one that reproduces charge-charge interactions.[^schutz] Running the Born model backwards (Exercise 4) gives "effective" dielectric constants well above 4 for moderate shifts: they measure the relaxation the uniform model leaves out.

**Heterogeneous media.** A biomolecule in water is a region of low $\varepsilon_r$ in a sea of high $\varepsilon_r$. Gauss's law then takes the form $\nabla \cdot (\varepsilon_0 \varepsilon_r(\mathbf r) \nabla\phi) = -\rho$, and field lines bend at the boundary ([[Gauss's Law#Advanced (L3)]]). Solving this equation, with mobile ions added, is what continuum solvers do.[^honig]

## Frontier (M1)

- **Validation is the hard part.** Benchmarks that only check agreement with a set of measurements cannot tell a physically consistent electrostatic model from an inconsistent one tuned to the same data.[^schutz] Measured pKa values of engineered internal groups[^isom] are used as stringent tests because they probe the self-energy directly.
- **Continuum versus explicit solvent.** Explicit-water simulations ([[Molecular Dynamics Simulation]]) contain the polarization physically and need no $\varepsilon_r$ for the solvent, at far higher cost; continuum models trade that cost for a parameter whose meaning must be checked case by case.

## Mathematical representation

For a linear, isotropic dielectric, the polarization (dipole moment per volume) is proportional to the field, $\mathbf P = \varepsilon_0 \chi_e \mathbf E$, with $\varepsilon_r = 1 + \chi_e$ ($\chi_e$: electric susceptibility). The displacement field $\mathbf D = \varepsilon_0 \mathbf E + \mathbf P = \varepsilon_0\varepsilon_r \mathbf E$ has as its sources only the free charges ([[Gauss's Law]]). Consequences used above:

$$U_{12} = \frac{q_1 q_2}{4\pi\varepsilon_0\varepsilon_r r}, \qquad U_\text{Born} = \frac{z^2 e^2}{8\pi\varepsilon_0\varepsilon_r a}, \qquad \Delta\text{p}K_a = \frac{\Delta G}{RT \ln 10} = \frac{\Delta G_\text{molecule}}{k_BT \ln 10}.$$

> [!tip] In plain words
> First the energy of a pair of charges, then that of one charge alone. The third turns an energy cost into a shift of $\text{p}K_a$: each $RT \ln 10$ moves it by one unit, a factor of ten on $K_a$.

$q_1, q_2$: charges (C); $r$: distance (m); $z$: valence; $e$: elementary charge; $a$: radius of the charged sphere (m); $R$, $k_B$: gas and Boltzmann constants; $T$: temperature (K).

## Computational representation

```python
import math

E_CHARGE = 1.602176634e-19       # C, exact
EPS0 = 8.8541878188e-12          # F m^-1, CODATA 2022
K_B = 1.380649e-23               # J K^-1, exact
N_A = 6.02214076e23              # mol^-1, exact
KT = K_B * 298.15


def born_energy(z, a, eps_r):
    """Self-energy (J) of a sphere of radius a (m) carrying z elementary charges in a medium eps_r."""
    return (z * E_CHARGE) ** 2 / (8 * math.pi * EPS0 * eps_r * a)


def transfer_energy(z, a, eps_from, eps_to):
    """Born free energy (J) of moving the charged sphere from medium eps_from to medium eps_to."""
    return born_energy(z, a, eps_to) - born_energy(z, a, eps_from)


a = 0.2e-9                                       # assumed radius of a charged group
for label, eps in [("vacuum", 1), ("bilayer core", 2), ("protein, assumed", 4), ("water", 80)]:
    u = born_energy(1, a, eps)
    print(f"{label:17s} eps_r = {eps:2d}: U = {u / KT:6.2f} kBT = {u * N_A / 1e3:6.1f} kJ/mol")
for target, eps in [("protein", 4), ("bilayer core", 2)]:
    dg = transfer_energy(1, a, 80, eps)
    print(f"water -> {target:12s}: {dg / KT:5.1f} kBT = {dg * N_A / 1e3:5.1f} kJ/mol"
          f" = {dg / (KT * math.log(10)):4.1f} pK units, Boltzmann factor {math.exp(-dg / KT):.1e}")
```

```text
vacuum            eps_r =  1: U = 140.11 kBT =  347.3 kJ/mol
bilayer core      eps_r =  2: U =  70.06 kBT =  173.7 kJ/mol
protein, assumed  eps_r =  4: U =  35.03 kBT =   86.8 kJ/mol
water             eps_r = 80: U =   1.75 kBT =    4.3 kJ/mol
water -> protein     :  33.3 kBT =  82.5 kJ/mol = 14.5 pK units, Boltzmann factor 3.5e-15
water -> bilayer core:  68.3 kBT = 169.3 kJ/mol = 29.7 pK units, Boltzmann factor 2.2e-30
```

The Boltzmann factor $e^{-\Delta G/k_BT}$ is the ratio of probabilities of finding the charge in the two media at equal concentration ([[Boltzmann Distribution]]).

## Worked example

> [!example] Burying an ion pair (Born plus Coulomb, radius 0.2 nm each, centres 0.4 nm apart)
> 1. **In water** ($\varepsilon_r = 80$): two Born terms $2 \times 1.75 = 3.50\ k_BT$; Coulomb attraction at 0.4 nm $= -140.1/80 = -1.75\ k_BT$ (the vacuum value, 140 $k_BT$, is in [[Coulomb's Law]]). Total $1.75\ k_BT$.
> 2. **In the protein** ($\varepsilon_r = 4$, assumed): Born $2 \times 35.03 = 70.06$; Coulomb $-140.1/4 = -35.03$. Total $35.03\ k_BT$.
> 3. **Cost of burying the pair**: $35.03 - 1.75 = 33.3\ k_BT$, against $2 \times 33.3 = 66.6\ k_BT$ for two separate charges. Pairing halves the cost (here exactly, because the contact distance $2a$ makes the Coulomb term equal to one Born term) but does not cancel it.
> 4. **Reading**: within this crude model, a buried salt bridge is still uphill compared with leaving both partners in water; nature buries charges only where a function (catalysis, proton transport) pays for it.[^isom]

## Common misconceptions

> [!warning] "A high dielectric constant makes electrostatic interactions stronger"
> The reverse: energies scale as $1/\varepsilon_r$. Water ($\approx 80$) weakens them, the membrane core ($\approx 2$) leaves them almost at vacuum strength.

> [!warning] "The dielectric constant of a protein is 4"
> 4 (or 2, or 20) is a modelling choice. The best value depends on the model and on what is computed, self-energies or charge-charge interactions,[^schutz] and the apparent polarizability varies inside one protein.[^isom]

> [!warning] "Dielectric screening and salt screening are the same thing"
> A dielectric divides the interaction by the same factor at all distances. Dissolved ions add a second, distance-dependent screening that cuts interactions off beyond a few nanometres ([[Debye Length]]).[^pboc] Water does the first even without salt.

## Exercises

> [!question] Exercise 1 (L2)
> A parallel-plate capacitor holds a fixed charge. Its gap, first empty, is filled with water ($\varepsilon_r = 80$), then with oil ($\varepsilon_r = 2$). Give the ratio of field, voltage and capacitance relative to vacuum in each case.

> [!success]- Solution
> At fixed charge the field and voltage are divided by $\varepsilon_r$ and the capacitance multiplied by it:[^up84] water: $E/80$, $V/80$, $80\,C_0$; oil: $E/2$, $V/2$, $2\,C_0$. Water reduces the field 40 times more than oil.

> [!question] Exercise 2 (L2)
> With the Born model, compute the cost of moving Na⁺ (assumed radius 0.15 nm) from water to the bilayer core ($\varepsilon_r = 2$), then for a divalent ion of the same radius, then for a monovalent ion of radius 0.30 nm. Which property matters most?

> [!success]- Solution
> $\Delta G \propto z^2/a$. Results: 91.1 $k_BT$ (225.8 kJ/mol), 364.3 $k_BT$ (four times more, $z^2 = 4$), 45.5 $k_BT$ (half, $1/a$). Valence matters most. Even the large monovalent ion faces a Boltzmann factor $e^{-45} \approx 10^{-20}$: the lipid core is a barrier to all bare ions, whence the need for channels.

> [!question] Exercise 3 (L2)
> Using the pK conversion of the Mathematical representation, what pKa shift does the uniform model predict for a buried Lys (unit charge, $a = 0.2$ nm, $\varepsilon_r = 4$)? In which direction, and why is this prediction suspicious?

> [!success]- Solution
> $\Delta G = 33.3\ k_BT$, $\Delta\text{p}K_a = 33.3/\ln 10 = 14.5$ units, downward: the neutral amine is favoured. A Lys pKa near 10.5[^berg] would fall below zero, so the group would never be charged in the protein. The uniform model ignores relaxation of the protein and water around the charge, which measured shifts reveal as an apparent polarizability that varies with position.[^isom]

> [!question] Exercise 4 (L3, Python)
> Invert the Born model: find the uniform $\varepsilon_r$ that reproduces downward pKa shifts of 1, 3 and 5 units for a unit charge of radius 0.2 nm leaving water. Interpret the trend.

> [!success]- Solution
> ```python
> def effective_eps(delta_pka, a, eps_water=80.0, z=1):
>     """Uniform eps_r that makes the Born transfer cost equal |delta_pka| pK units (RT ln 10 each)."""
>     dg = abs(delta_pka) * math.log(10) * KT
>     inv = dg / born_energy(z, a, 1.0) + 1 / eps_water
>     return 1 / inv
>
> for d in (1, 3, 5):
>     print(f"delta pKa = -{d}: effective eps_r = {effective_eps(d, 0.2e-9):4.1f}")
> ```
> Output: 34.6, 16.2, 10.6. Shifts of a few units correspond to effective dielectric constants of 10 to 35, far above the 2 to 4 of a dry hydrocarbon. The number does not describe the material: it summarizes how much the surroundings rearrange around the charge, which is why it differs between sites and between kinds of calculation.[^schutz]

> [!question] Exercise 5 (M1)
> Explain why a single dielectric constant cannot reproduce both the pKa shift of a buried group and the interaction energy between two charges on opposite sides of the same protein.

> [!success]- Solution
> The self-energy is dominated by the immediate surroundings of the charge, which relax when it appears (side chains move, water enters). The field between two distant charges runs largely through the surrounding water, whose high $\varepsilon_r$ screens it. A uniform model must compress both effects into one number, and the number that fits one quantity misfits the other; this is the model dependence shown by Schutz and Warshel.[^schutz] Better models assign different dielectric regions explicitly ([[Gauss's Law#Advanced (L3)]]) or treat relaxation explicitly.

## Mastery checklist

- [ ] 1 Recognized: I can define the dielectric constant and give its value for water and for a membrane core.
- [ ] 2 Understood: I can explain polarization, the $1/\varepsilon_r$ screening and derive the Born energy from the capacitance of a sphere.
- [ ] 3 Practiced: I can compute Born and transfer energies, ion-pair costs and pKa shifts in Python.
- [ ] 4 Applied: I found the buried charged residues of a real structure and identified what compensates each one.
- [ ] 5 Explained: I can teach why the protein dielectric constant is a model parameter and how buried-group pKa measurements test it.

## References

[^up84]: [[University Physics (OpenStax)]], Volume 2, ch. 8 "Capacitance", §8.4 "Capacitor with a Dielectric" (capacitance multiplied by $\kappa$; voltage reduced to $V_0/\kappa$ at fixed charge).
[^up85]: [[University Physics (OpenStax)]], Volume 2, ch. 8, §8.5 "Molecular Model of a Dielectric" (polarization of nonpolar and polar molecules, induced surface charge, $\kappa$ as the ratio of the field in vacuum to the net field in the material).
[^up8]: [[University Physics (OpenStax)]], Volume 2, ch. 8, representative values of dielectric constants (water about 80).
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA 2022: vacuum electric permittivity; elementary charge, Boltzmann and Avogadro constants (exact).
[^lehninger]: [[Lehninger Principles of Biochemistry (Nelson)]], 8th ed. (2021), treatment of water (dielectric constant, screening of dissolved ions).
[^phillips]: [[Phillips 2018 - Membranes by the Numbers]], electrical properties of membranes (dielectric constant of the hydrocarbon core about 2).
[^isr]: [[Intermolecular and Surface Forces (Israelachvili)]], treatment of the self-energy (Born energy) of an ion in a medium and of its transfer between media of different dielectric constants (cited at book level).
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of protein folding (nonpolar side chains buried in the core, charged and polar ones at the surface) and pKa values of ionizable side chains (Lys about 10.5).
[^pboc]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), treatment of electrostatics in salty solutions (screening by salt beyond a few nanometres).
[^honig]: [[Honig 1995 - Classical Electrostatics in Biology and Chemistry]], *Science* 268:1144-1149 (continuum electrostatics for potentials, pH-dependent properties, ionic-strength effects and solvation energies).
[^schutz]: [[Schutz 2001 - What Are the Dielectric Constants of Proteins and How to Validate Electrostatic Models]], *Proteins* 44:400-417 (the protein dielectric constant depends on the model; optimal values differ for self-energies and charge-charge interactions; common benchmarks cannot discriminate consistent from inconsistent models).
[^isom]: [[Isom 2011 - Large Shifts in pKa Values of Lysine Residues Buried Inside a Protein]], *PNAS* 108:5260-5265 (25 internal Lys variants of staphylococcal nuclease; shifted pKa values comparable to those of internal groups in catalysis and H⁺ transport; apparent polarizability varying with position; coupling to surface carboxylates).
