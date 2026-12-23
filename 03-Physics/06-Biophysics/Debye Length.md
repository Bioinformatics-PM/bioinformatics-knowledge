---
aliases:
  - Debye Screening Length
  - Screening Length
  - Debye-Hückel Screening
  - Ionic Strength
  - Longueur de Debye
tags:
  - type/concept
  - domain/physics
  - domain/chemistry
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Coulomb's Law]]"
  - "[[Dielectric Constant]]"
  - "[[Boltzmann Distribution]]"
  - "[[Electric Potential]]"
  - "[[Molar Concentration]]"
related:
  - "[[Poisson-Boltzmann Equation]]"
  - "[[Gauss's Law]]"
  - "[[Persistence Length]]"
  - "[[Ligand Binding]]"
  - "[[Binding Free Energy]]"
  - "[[Electrophoretic Mobility]]"
  - "[[Nucleic Acid Hybridization]]"
  - "[[DNA]]"
  - "[[Lennard-Jones Potential]]"
projects: []
sources:
  - "[[Physical Biology of the Cell (Phillips)]]"
  - "[[Intermolecular and Surface Forces (Israelachvili)]]"
  - "[[Molecular Driving Forces (Dill)]]"
  - "[[Honig 1995 - Classical Electrostatics in Biology and Chemistry]]"
  - "[[Record 1976 - Ion Effects on Ligand-Nucleic Acid Interactions]]"
  - "[[Baumann 1997 - Ionic Effects on the Elasticity of Single DNA Molecules]]"
  - "[[Watson 1953 - Molecular Structure of Nucleic Acids]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
---

# Debye Length

> [!abstract]
> In salt water, every charge gathers a cloud of oppositely charged ions that cancels its field at a distance: the Debye length is the size of that cloud, about 0.8 nm in the salt of a cell, and beyond a few of them two charges no longer feel each other.

## Definition

In an electrolyte, mobile ions redistribute around a fixed charge: counter-ions accumulate, co-ions are depleted, and the electrostatic potential falls off faster than Coulomb's $1/r$, as $e^{-r/\lambda_D}/r$. The decay distance is the **Debye length**[^israel][^dill]

$$\lambda_D = \sqrt{\frac{\varepsilon_0\varepsilon_r k_BT}{2e^2 N_A\, I}}, \qquad I = \frac{1}{2}\sum_i c_i z_i^2,$$

where $I$ is the **ionic strength** (in mol/m³ in this formula; $c_i$ and $z_i$ are the concentration and valence of each ion species). For a 1:1 salt in water at 25 °C, $\lambda_D \approx 0.3\ \text{nm}/\sqrt{I}$ with $I$ in mol/L: about 1 nm at 0.1 M.[^israel]

> [!tip] In plain words
> $I$ adds up all the ions, a doubly charged one counting four times as much as a singly charged one. More ions screen better, so a charge is felt less far away: four times more salt halves $\lambda_D$.

## Why it matters

- **Every buffer is an electrostatic parameter.** Binding constants of charged partners, protein-DNA affinities in particular, depend steeply on salt, so a $K_d$ is meaningful only with its buffer ([[Ligand Binding]]).[^record]
- **DNA mechanics.** The repulsion between phosphates stiffens DNA, and salt screens it: the electrostatic part of the [[Persistence Length]] shrinks as ionic strength rises.[^baumann]
- **Continuum electrostatics and simulation.** Ionic strength is an input of the electrostatic calculations used for proteins and nucleic acids in solution ([[Poisson-Boltzmann Equation]]), whose applications include ionic-strength effects on potentials and binding.[^honig]
- **Lab protocols.** Salt is a lever in [[Nucleic Acid Hybridization]] stringency and sets the ion cloud that moves with a molecule in electrophoresis ([[Electrophoretic Mobility]]).

## Core (L2)

### Two screenings, not one

Water already divides every Coulomb interaction by $\varepsilon_r \approx 80$, at all distances ([[Dielectric Constant]]); the [[Coulomb's Law#Deeper (L2)|Bjerrum length]] $\ell_B = 0.70$ nm is the distance at which two unit charges in water interact with $k_BT$. Salt adds a second, **distance-dependent** screening: within $\lambda_D$ the interaction is almost the dielectric one, beyond it it dies exponentially.[^pboc] Combining both, the pair energy is

$$\frac{U(r)}{k_BT} = z_1 z_2\, \frac{\ell_B}{r}\, e^{-r/\lambda_D}, \qquad \frac{1}{\lambda_D^2} = 8\pi\,\ell_B\, N_A\, I$$

for a symmetric salt, with $I$ in mol/m³ (the second relation is the definition above rewritten with $\ell_B$).

> [!tip] In plain words
> The interaction in water weakens with distance, and salt multiplies it by a fading factor. That factor is about 0.37 at a distance of one $\lambda_D$ and 0.05 at three. Like charges give a positive energy (they repel), opposite charges a negative one.

![[debye-screened-coulomb-energy.svg]]

### Numbers to remember

| Ionic strength (1:1 salt) | $\lambda_D$ in water, 25 °C |
|---:|---:|
| 1 mM | 9.7 nm |
| 10 mM | 3.1 nm |
| 150 mM | 0.79 nm |
| 1 M | 0.31 nm |

Values computed below with $\varepsilon_r = 80$. $\lambda_D \propto 1/\sqrt I$: a hundredfold more salt shortens the screening length only tenfold. At cytoplasmic salt (about 0.15 M), electrostatics reaches less than a nanometre beyond contact: two charged residues 1 nm apart interact with $0.20\ k_BT$ instead of $0.70\ k_BT$ (Worked example), and charges 2 nm apart hardly interact at all.

### Ionic strength weighs valence squared

$I$ counts each ion with $z^2$: 50 mM NaCl gives $I = 0.05$ M, 50 mM MgCl₂ gives $\frac{1}{2}(0.05 \times 4 + 0.10 \times 1) = 0.15$ M, and 50 mM MgSO₄ 0.20 M (Exercise 2). Divalent ions screen much more per mole. The linear theory sees salts only through $I$, but real multivalent ions also bind specifically: at equal ionic strength, monovalent and multivalent salts change DNA elasticity differently.[^baumann]

### Bio: salt weakens binding of charged partners

A protein binding DNA with a positive patch is attracted by the phosphates, and salt weakens that attraction in two ways. Screening shortens the reach of the attraction, and binding releases counter-ions (Na⁺, K⁺) that were held near the DNA: the fewer ions in solution, the more entropy their release gains, so binding is tighter at low salt. The analysis of Record and coworkers predicts a straight line for $\log K_\text{obs}$ against $\log[\text{M}^+]$, whose slope reflects the number of ion pairs formed and whose intercept at 1 M gives the nonelectrostatic part of the binding free energy.[^record] With a slope of −4, doubling the salt from 0.15 to 0.30 M lowers the affinity sixteenfold (Exercise 4): a salt change of the size used in a wash step can turn a tight binder into a weak one ([[Binding Free Energy]]).

### Bio: salt softens DNA

Each base pair carries two phosphate charges, one per strand, every 0.34 nm along the axis,[^watson] so their spacing along the helix, 0.17 nm, is well below $\ell_B$: the backbone is strongly self-repelling, and bending brings phosphates closer. The electrostatic part of the persistence length scales inversely with ionic strength in monovalent salt,[^baumann] that is, as $\lambda_D^2$: going from 150 mM to 10 mM multiplies it by 15. Low-salt DNA is stiffer; high salt leaves the intrinsic, non-electrostatic stiffness ([[Persistence Length]]).

## Advanced (L3)

### Deriving $\lambda_D$: linearized Poisson-Boltzmann

Poisson's equation ([[Gauss's Law]]) links the potential to the charge density, $\nabla^2\phi = -\rho/(\varepsilon_0\varepsilon_r)$. Each ion species follows the [[Boltzmann Distribution]] in the potential, $n_i = n_i^0 e^{-z_ie\phi/k_BT}$, so $\rho = \sum_i z_i e\, n_i^0 e^{-z_ie\phi/k_BT}$: this is the [[Poisson-Boltzmann Equation]]. Where $|z_ie\phi| \ll k_BT$, expand the exponential: the zeroth-order term vanishes by bulk neutrality ($\sum_i z_i n_i^0 = 0$), leaving

$$\nabla^2\phi = \kappa^2\phi, \qquad \kappa^2 = \frac{e^2\sum_i z_i^2 n_i^0}{\varepsilon_0\varepsilon_r k_BT} = \frac{2e^2N_A I}{\varepsilon_0\varepsilon_r k_BT}.$$

> [!tip] In plain words
> Read $\nabla^2$ as the curvature of the potential, in all directions. Here the curvature is proportional to the potential itself, which adds an exponential fading as one moves away from a charge. More ions make $\kappa$ larger and the fading faster.

In spherical symmetry, $\frac{1}{r^2}\frac{d}{dr}\left(r^2\frac{d\phi}{dr}\right) = \kappa^2\phi$ has the decaying solution $\phi = A\,e^{-\kappa r}/r$; matching the bare Coulomb potential at $r \to 0$ gives $\phi = \frac{q}{4\pi\varepsilon_0\varepsilon_r}\frac{e^{-r/\lambda_D}}{r}$ with $\lambda_D = 1/\kappa$.[^dill] Integrating the ion-cloud charge $-\varepsilon_0\varepsilon_r\kappa^2\phi$ over all space returns exactly $-q$: the cloud neutralizes the charge.

### Where the linear theory fails

The expansion needs $|e\phi| < k_BT$, that is $\ell_B e^{-r/\lambda_D}/r < 1$ around a unit charge: it fails within about $\ell_B$ of every charge, and badly near DNA, where charges sit every 0.17 nm, four times closer than $\ell_B$. There the full nonlinear equation, or explicit ions in a simulation, is required ([[Poisson-Boltzmann Equation]]).[^honig] The theory also treats ions as points in a uniform dielectric, so it degrades at high salt, where $\lambda_D$ approaches ionic sizes (0.3 nm at 1 M).

### Activity coefficients

The ion cloud lowers each ion's free energy by $-z^2 k_BT\,\ell_B/(2\lambda_D)$ (the energy of a charge in its own screened atmosphere), so a salt behaves as if less concentrated: the **Debye-Hückel limiting law** $\ln\gamma_\pm = -|z_+z_-|\,\ell_B/(2\lambda_D)$.[^dill] For NaCl it gives $\gamma_\pm$ = 0.965, 0.892 and 0.697 at 1, 10 and 100 mM (code below); the last value is already outside the law's range, since $\lambda_D$ (1 nm) is then only a few ionic radii. This is one reason why equilibrium constants measured in different buffers differ even without specific binding.

## Mathematical representation

- $\varepsilon_0$ vacuum permittivity, $\varepsilon_r$ dielectric constant, $k_B$ Boltzmann constant, $T$ temperature, $e$ elementary charge, $N_A$ Avogadro constant.[^nist]
- **Ionic strength**: $I = \frac{1}{2}\sum_i c_i z_i^2$.
- **Debye length**: $\lambda_D = \kappa^{-1} = \sqrt{\varepsilon_0\varepsilon_r k_BT/(2e^2N_A I)}$ ($I$ in mol/m³) $= (8\pi\ell_B N_A I)^{-1/2}$.
- **Screened Coulomb (Debye-Hückel) potential** of a charge $q$: $\phi(r) = \dfrac{q}{4\pi\varepsilon_0\varepsilon_r}\dfrac{e^{-r/\lambda_D}}{r}$; pair energy $U/k_BT = z_1z_2\ell_B e^{-r/\lambda_D}/r$.
- **Linearized Poisson-Boltzmann**: $\nabla^2\phi = \kappa^2\phi$, valid for $|z_ie\phi| \ll k_BT$.
- **Limiting law**: $\ln\gamma_\pm = -|z_+z_-|\,\ell_B\kappa/2$.
- **Salt dependence of binding**: $\log K_\text{obs}$ linear in $\log[\text{M}^+]$ (Record analysis).[^record]

## Computational representation

SI units inside the functions; $\varepsilon_r = 80$ for water, as in [[Coulomb's Law]].

```python
import math

K_B = 1.380649e-23        # J/K (exact)
E = 1.602176634e-19       # C (exact)
N_A = 6.02214076e23       # 1/mol (exact)
EPS0 = 8.8541878188e-12   # F/m (CODATA 2022)


def bjerrum_length(T=298.15, eps_r=80.0):
    """Distance (m) at which two elementary charges interact with energy k_B T."""
    return E**2 / (4 * math.pi * EPS0 * eps_r * K_B * T)


def ionic_strength(ions):
    """I = 1/2 sum c_i z_i^2 (mol/L); ions = [(concentration in mol/L, valence), ...]."""
    return 0.5 * sum(c * z * z for c, z in ions)


def debye_length(I, T=298.15, eps_r=80.0):
    """Screening length (m): kappa^2 = 8 pi l_B N_A (1000 I), I in mol/L."""
    return 1 / math.sqrt(8 * math.pi * bjerrum_length(T, eps_r) * N_A * 1000 * I)


def screened_energy(r, z1, z2, I, T=298.15, eps_r=80.0):
    """Debye-Hueckel pair energy in units of k_B T at distance r (m)."""
    lb = bjerrum_length(T, eps_r)
    damping = math.exp(-r / debye_length(I, T, eps_r)) if I > 0 else 1.0
    return z1 * z2 * lb / r * damping


print(f"Bjerrum length: {bjerrum_length() * 1e9:.2f} nm")
for I in (0.001, 0.01, 0.15, 1.0):
    print(f"I = {I:6.3f} M -> Debye length {debye_length(I) * 1e9:5.2f} nm")
buffer = [(0.150, +1), (0.150, -1), (0.002, +2), (0.004, -1)]   # 150 mM NaCl + 2 mM MgCl2 (invented)
I_buf = ionic_strength(buffer)
print(f"buffer: I = {I_buf:.3f} M, Debye length {debye_length(I_buf) * 1e9:.2f} nm")
for r_nm in (0.5, 1.0, 2.0):
    r = r_nm * 1e-9
    print(f"+1/-1 pair at {r_nm} nm: water {screened_energy(r, 1, -1, 0):+.2f}, "
          f"10 mM {screened_energy(r, 1, -1, 0.01):+.2f}, 150 mM {screened_energy(r, 1, -1, 0.15):+.2f} kBT")
for c in (0.001, 0.01, 0.1):                 # Debye-Hueckel limiting law, 1:1 salt
    gamma = math.exp(-bjerrum_length() / (2 * debye_length(c)))
    print(f"NaCl {c * 1000:5.0f} mM: activity coefficient {gamma:.3f}")
```

```text
Bjerrum length: 0.70 nm
I =  0.001 M -> Debye length  9.71 nm
I =  0.010 M -> Debye length  3.07 nm
I =  0.150 M -> Debye length  0.79 nm
I =  1.000 M -> Debye length  0.31 nm
buffer: I = 0.156 M, Debye length 0.78 nm
+1/-1 pair at 0.5 nm: water -1.40, 10 mM -1.19, 150 mM -0.75 kBT
+1/-1 pair at 1.0 nm: water -0.70, 10 mM -0.51, 150 mM -0.20 kBT
+1/-1 pair at 2.0 nm: water -0.35, 10 mM -0.18, 150 mM -0.03 kBT
NaCl     1 mM: activity coefficient 0.965
NaCl    10 mM: activity coefficient 0.892
NaCl   100 mM: activity coefficient 0.697
```

Continuum solvers take the same two inputs, a dielectric constant and an ionic strength, and solve the (nonlinear) Poisson-Boltzmann equation on a grid around the real molecular shape.

## Worked example

> [!example] A salt bridge in a physiological buffer (invented buffer)
> Buffer: 150 mM NaCl and 2 mM MgCl₂, 25 °C.
> 1. **Ionic strength**: $\frac{1}{2}(0.150 \times 1 + 0.150 \times 1 + 0.002 \times 4 + 0.004 \times 1) = 0.156$ M. The 2 mM of Mg²⁺ adds as much as 6 mM of NaCl.
> 2. **Debye length**: $\lambda_D = 0.79\ \text{nm} \times \sqrt{0.150/0.156} = 0.78$ nm.
> 3. **Lys⁺ and Glu⁻ charges 1 nm apart** (side chains near each other on a protein surface, treated as point charges in water): unscreened $U = -\ell_B/r = -0.70\ k_BT$; screened $-0.70\, e^{-1/0.78} = -0.20\ k_BT$.
> 4. **At 0.5 nm**: $-1.40$ versus $-0.75\ k_BT$.
> 5. **Reading.** Even in contact, a surface salt bridge in physiological salt is worth about one $k_BT$, and it fades within a nanometre: long-range electrostatic steering in cells acts only through many charges at once, as along DNA or across a charged binding interface.

## Common misconceptions

> [!warning] "Beyond the Debye length there is no interaction"
> The decay is exponential, not a cutoff: at $r = \lambda_D$ the interaction keeps $e^{-1} = 37\%$ of its dielectric value, at $3\lambda_D$ 5 %. Many weak charges at a few $\lambda_D$ can still add up.

> [!warning] "The dielectric constant of water already accounts for salt"
> $\varepsilon_r$ describes the orientation of water dipoles and screens equally at all distances; salt screening comes from mobile ions and depends on distance ([[Dielectric Constant]]). Pure water has $\varepsilon_r \approx 80$ and an infinite Debye length.

> [!warning] "Only ionic strength matters"
> Within linear Debye-Hückel theory yes; in reality divalent cations bind phosphates and can even condense DNA, so monovalent and multivalent salts at equal ionic strength act differently.[^baumann]

> [!warning] "More salt always weakens binding"
> Salt weakens interactions driven by opposite charges. Interactions between like charges, or between nonpolar surfaces, can be strengthened by screening; and an affinity driven mostly by nonelectrostatic contacts barely changes (a small slope in the log-log plot).[^record]

## Exercises

> [!question] Exercise 1 (L2)
> Compute $\lambda_D$ for 1 mM and 100 mM NaCl at 25 °C, using $\lambda_D = 0.307\ \text{nm}/\sqrt{I}$ (the value of the code at 1 M). What happens to the range of electrostatics when a protein is moved from a low-salt to a physiological buffer?

> [!success]- Solution
> $0.307/\sqrt{0.001} = 9.7$ nm and $0.307/\sqrt{0.1} = 0.97$ nm. A hundredfold change in salt changes the range tenfold. In low salt, charges interact across a whole protein (a few nm); in physiological salt, only neighbours within about a nanometre do.

> [!question] Exercise 2 (L2)
> Compute the ionic strength and Debye length of 50 mM NaCl, 50 mM MgCl₂ and 50 mM MgSO₄.

> [!success]- Solution
> NaCl: $I = \frac{1}{2}(0.05 + 0.05) = 0.05$ M, $\lambda_D = 1.37$ nm. MgCl₂: $\frac{1}{2}(0.05 \times 4 + 0.10) = 0.15$ M, 0.79 nm. MgSO₄: $\frac{1}{2}(0.05 \times 4 + 0.05 \times 4) = 0.20$ M, 0.69 nm. Same molarity, fourfold range of $I$: always state salts by ionic strength, and remember that divalent ions also bind specifically.

> [!question] Exercise 3 (L2)
> Two unit charges of the same sign are 0.7 nm apart in water. Compute their interaction energy without salt, at 10 mM and at 150 mM. Then do the same for opposite charges at 2 nm.

> [!success]- Solution
> Like charges at $r = \ell_B$: $+1.00$, $+1.00\,e^{-0.7/3.07} = +0.80$ and $+1.00\,e^{-0.7/0.79} = +0.41\ k_BT$. Opposite charges at 2 nm: $-0.35$, $-0.18$ and $-0.03\ k_BT$. Salt cuts repulsions as well as attractions, and at 2 nm in physiological salt the interaction is gone.

> [!question] Exercise 4 (L3, Python)
> A DNA-binding protein has observed association constants $K_\text{obs}$ = 1.5 × 10⁹, 1.1 × 10⁸, 6.0 × 10⁶ and 4.1 × 10⁵ M⁻¹ at [Na⁺] = 0.05, 0.10, 0.20 and 0.40 M (invented data). Fit $\log K_\text{obs}$ against $\log[\text{Na}^+]$, report the slope and the extrapolated $\log K$ at 1 M, and predict the affinity loss from 0.15 to 0.30 M.

> [!success]- Solution
> ```python
> import math
>
> salt = [0.05, 0.10, 0.20, 0.40]          # [Na+] (M), invented titration
> K = [1.5e9, 1.1e8, 6.0e6, 4.1e5]         # observed association constants (1/M), invented
> x = [math.log10(s) for s in salt]
> y = [math.log10(k) for k in K]
> mx, my = sum(x) / len(x), sum(y) / len(y)
> slope = sum((a - mx) * (b - my) for a, b in zip(x, y)) / sum((a - mx) ** 2 for a in x)
> print(f"slope {slope:.2f}, log10 K at 1 M {my - slope * mx:.2f}, K(0.15)/K(0.30) = {2 ** (-slope):.1f}")
> ```
> Output: `slope -3.97, log10 K at 1 M 4.03, K(0.15)/K(0.30) = 15.7`. A slope of about −4 means roughly four ion pairs (counter-ions released) in the Record analysis;[^record] at 1 M the affinity left, $10^4$ M⁻¹, is the nonelectrostatic part. Doubling salt costs a factor $2^4 \approx 16$, that is $RT\ln 16 = 6.9$ kJ/mol at 25 °C.

> [!question] Exercise 5 (L3)
> Starting from $\nabla^2\phi = \kappa^2\phi$, check that $\phi = A e^{-\kappa r}/r$ solves it in spherical symmetry, and show that the total charge of the ion cloud, $\int_0^\infty \rho\, 4\pi r^2 dr$ with $\rho = -\varepsilon_0\varepsilon_r\kappa^2\phi$, equals $-q$ when $A = q/(4\pi\varepsilon_0\varepsilon_r)$.

> [!success]- Solution
> With $u = r\phi = Ae^{-\kappa r}$, the radial Laplacian is $\frac{1}{r}\frac{d^2u}{dr^2} = \frac{\kappa^2 A e^{-\kappa r}}{r} = \kappa^2\phi$. Charge: $-\varepsilon_0\varepsilon_r\kappa^2 A \int_0^\infty \frac{e^{-\kappa r}}{r} 4\pi r^2 dr = -4\pi\varepsilon_0\varepsilon_r\kappa^2 A \cdot \frac{1}{\kappa^2} = -4\pi\varepsilon_0\varepsilon_r A = -q$. The cloud carries exactly the opposite of the central charge, which is why the far field vanishes.

## Mastery checklist

- [ ] 1 Recognized: I can define the Debye length and ionic strength and quote $\lambda_D \approx 0.8$ nm at physiological salt.
- [ ] 2 Understood: I can explain the difference between dielectric and ionic screening, why $\lambda_D \propto 1/\sqrt I$, and why salt weakens protein-DNA binding and softens DNA.
- [ ] 3 Practiced: I can compute ionic strengths, Debye lengths and screened energies, and fit a log-log salt dependence in Python.
- [ ] 4 Applied: I interpreted the salt dependence of a real binding or stiffness measurement, or set the ionic strength of an electrostatics calculation deliberately.
- [ ] 5 Explained: I can derive $\lambda_D$ from linearized Poisson-Boltzmann, state where the linearization fails (DNA, high salt) and explain the limiting law.

## References

[^israel]: [[Intermolecular and Surface Forces (Israelachvili)]], 3rd ed. (2011), treatment of electrolyte solutions and double-layer forces (Debye length, ionic strength, about 0.3 nm divided by the square root of the molar ionic strength for 1:1 salts in water at 25 °C) (cited at book level).
[^dill]: [[Molecular Driving Forces (Dill)]], 2nd ed. (2010), treatment of salt screening of charged objects in solution (Debye-Hückel theory, linearized Poisson-Boltzmann equation, activity coefficients) (cited at book level; chapter number not verified).
[^pboc]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), treatment of electrostatics in salty solutions (Bjerrum length of about 0.7 nm in water, screening by salt beyond a few nanometres).
[^honig]: [[Honig 1995 - Classical Electrostatics in Biology and Chemistry]], *Science* 268:1144-1149 (continuum electrostatics of charged molecules in solution, including ionic-strength effects).
[^record]: [[Record 1976 - Ion Effects on Ligand-Nucleic Acid Interactions]], *Journal of Molecular Biology* 107(2):145-158 (counter-ion release; slope of $\log K_\text{obs}$ against $\log[\text{M}^+]$ indicating the number of ion pairs; intercept at 1 M giving the nonelectrostatic binding free energy).
[^baumann]: [[Baumann 1997 - Ionic Effects on the Elasticity of Single DNA Molecules]], *PNAS* 94(12):6185-6190 (electrostatic persistence length inversely proportional to ionic strength in monovalent salt; different effects of multivalent ions at equal ionic strength).
[^watson]: [[Watson 1953 - Molecular Structure of Nucleic Acids]], *Nature* (3.4 Å between adjacent base pairs along the axis).
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA 2022: vacuum electric permittivity; elementary charge, Boltzmann and Avogadro constants (exact).
