---
aliases:
  - Protein-Ligand Binding
  - Dissociation Constant
  - Kd
  - Fractional Saturation
  - Binding Curve
  - Fixation d'un ligand
tags:
  - type/concept
  - domain/chemistry
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Chemical Equilibrium]]"
  - "[[Gibbs Free Energy]]"
  - "[[Protein Tertiary Structure]]"
  - "[[Enzyme]]"
related:
  - "[[Cooperativity]]"
  - "[[Allosteric Regulation]]"
  - "[[Two-State Model]]"
  - "[[Le Chatelier's Principle]]"
  - "[[Michaelis-Menten Kinetics]]"
  - "[[Enzyme Inhibition]]"
  - "[[Hill Function]]"
  - "[[Transcription Factor]]"
  - "[[Binding Free Energy]]"
  - "[[Molecular Docking]]"
  - "[[Calorimetry]]"
  - "[[Drug Target]]"
projects: []
sources:
  - "[[Biochemistry (Berg)]]"
  - "[[Physical Biology of the Cell (Phillips)]]"
  - "[[Molecular Driving Forces (Dill)]]"
  - "[[Wiseman 1989 - Rapid Measurement of Binding Constants and Heats of Binding Using a New Titration Calorimeter]]"
  - "[[Hughes 2011 - Principles of Early Drug Discovery]]"
  - "[[MIT 8.591J - Systems Biology]]"
---

# Ligand Binding

> [!abstract]
> A protein and a small molecule stick together and fall apart many times per second; the dissociation constant $K_d$ is the ligand concentration at which the site is occupied half of the time, and one hyperbola, $\theta = [L]/(K_d + [L])$, describes how occupancy rises with concentration.

## Definition

**Ligand binding** is the reversible, non-covalent association of a molecule, the **ligand** L, with a specific site on a protein P: $\mathrm{P + L \rightleftharpoons PL}$. At equilibrium the **dissociation constant** is $K_d = [\mathrm{P}][\mathrm{L}]/[\mathrm{PL}]$, a concentration, and the **fractional saturation** $\theta$ (also written $Y$) is the fraction of sites occupied, $[\mathrm{PL}]/([\mathrm{P}] + [\mathrm{PL}])$.[^pboc7][^dill27] Oxygen binding to myoglobin is the textbook case.[^berg10]

## Why it matters

- **Drug discovery.** Early drug discovery screens compounds for activity against a target, then improves the hits chemically (hit to lead, lead optimization).[^hughes] At the molecular level, much of that work lowers $K_d$ for the target and keeps it high for everything else ([[Drug Target]], [[Enzyme Inhibition]]).
- **Structure-based prediction speaks in kJ/mol, assays in nM.** Docking scores and free-energy calculations estimate a binding free energy, and $\Delta G^\circ = RT\ln(K_d/c^\circ)$ is the conversion between the two ([[Molecular Docking]], [[Binding Free Energy]]).
- **Gene regulation models.** The occupancy of a DNA site by a [[Transcription Factor]], $c/(c + K_d)$, is the input function of transcription in gene-circuit models;[^8591] the [[Hill Function]] generalizes it ([[Two-State Model]]).
- **Measurement.** A titration calorimeter measures a binding constant and the heat of binding in one experiment ([[Calorimetry]]).[^wiseman] Every such fit rests on the equations below, and on their assumptions.

## Core (L2)

### The dissociation constant

$K_d$ has units of concentration, and **the smaller $K_d$, the tighter the binding**: it is the concentration of free ligand at which half the sites are occupied (derived below). Its inverse $K_a = 1/K_d$ is the association constant.

Binding is dynamic. With association rate constant $k_{on}$ (M⁻¹ s⁻¹) and dissociation rate constant $k_{off}$ (s⁻¹), equilibrium means equal fluxes, $k_{on}[\mathrm{P}][\mathrm{L}] = k_{off}[\mathrm{PL}]$, so

$$K_d = \frac{k_{off}}{k_{on}}.$$

> [!tip] In plain words
> Divide how fast the pair falls apart by how readily it forms. A pair that forms readily and separates slowly has a small $K_d$, that is, tight binding. With $k_{off} = 0.01$ per second and $k_{on} = 10^6$, $K_d$ is $10^{-8}$ M.

A complex lives on average $1/k_{off}$ before falling apart. Two ligands with the same $K_d$ can differ a thousandfold in how fast they bind and leave.

### The hyperbolic binding curve

Conservation of protein gives $P_t = [\mathrm{P}] + [\mathrm{PL}]$, and the definition of $K_d$ gives $[\mathrm{P}] = K_d[\mathrm{PL}]/[\mathrm{L}]$. Substituting,

$$\theta = \frac{[\mathrm{PL}]}{P_t} = \frac{[\mathrm{L}]}{K_d + [\mathrm{L}]},$$

where $[\mathrm{L}]$ is the **free** ligand concentration. When ligand is in large excess over protein, free and total ligand are nearly equal; when it is not, see Advanced. Three readings of the curve:

- $\theta = 1/2$ exactly when $[\mathrm{L}] = K_d$.
- At low concentration $\theta \approx [\mathrm{L}]/K_d$: occupancy is proportional to concentration.
- Saturation is slow: $\theta = 0.9$ needs $9K_d$ and $\theta = 0.99$ needs $99K_d$. Going from 10 % to 90 % takes an 81-fold change of concentration, whatever the affinity ([[Two-State Model]]).

> [!tip] In plain words
> This is the share of protein that carries a ligand. Adding ligand always helps, but less and less, because fewer sites are empty. With $K_d = 10$, a free concentration of 10 fills 50 % of the sites, 30 fills 75 % and 70 fills 87.5 %.

![[ligand-binding-hyperbola-linear-log.svg]]

On a logarithmic concentration axis the same function is a symmetric sigmoid centred on $K_d$. That shape alone is not cooperativity ([[Cooperativity]]).

### Bio: myoglobin and oxygen

Myoglobin, the single-chain oxygen-storage protein of muscle, carries one heme and binds one O₂. Its binding curve is hyperbolic, $Y = p\mathrm{O_2}/(p\mathrm{O_2} + P_{50})$, with $P_{50} = 2$ torr; for a gas, the partial pressure plays the role of the concentration.[^berg10] At 0.5, 2, 5 and 10 torr, $Y$ = 0.20, 0.50, 0.71 and 0.83. Hemoglobin's curve is sigmoidal instead, and the difference is the subject of [[Cooperativity]]; why a hyperbolic carrier would deliver little oxygen to tissues is computed in [[Le Chatelier's Principle]].

### Bio: drug-target affinity

From $\Delta G^\circ = -RT\ln K_a$ ([[Chemical Equilibrium]]) with standard concentration $c^\circ = 1$ M,

$$\Delta G^\circ_{\text{bind}} = RT\ln\frac{K_d}{c^\circ}.$$

> [!tip] In plain words
> Tight binding means a small $K_d$. When it is below 1 M, the ratio is less than 1 and its ln is negative, and so is the free energy: binding is favorable under standard conditions. The smaller $K_d$, the more negative the energy.

At 25 °C every tenfold gain in affinity is worth $RT\ln 10 = 5.71$ kJ/mol, and $K_d$ of 1 mM, 1 µM and 1 nM correspond to −17.1, −34.2 and −51.4 kJ/mol (Computational representation). Two consequences guide compound design:

- **Selectivity is a ratio.** A compound with $K_d$ 2 nM on its target and 200 nM on a related protein occupies 91 % and 9 % of them at 20 nM free concentration (Worked example).
- **Small energies matter.** The 100-fold selectivity above is worth only 11.4 kJ/mol; a few weak contacts gained or lost decide it ([[Intermolecular Force]]).

## Advanced (L3)

### Ligand depletion and the titration regime

If the protein concentration is not small compared with $K_d$, bound ligand depletes the free pool. With totals $P_t$ and $L_t$, conservation and the definition of $K_d$ give a quadratic whose physical root is

$$[\mathrm{PL}] = \frac{s - \sqrt{s^2 - 4P_tL_t}}{2}, \qquad s = P_t + L_t + K_d.$$

> [!tip] In plain words
> This gives the exact amount of complex from the totals, with no need to know the free ligand. With totals of 2 and 3 and $K_d = 2$, $s$ is 7 and the square root is 5, so 1 complex forms: half the protein is bound.

At half saturation the free ligand is $K_d$ and the bound ligand is $P_t/2$, so the **total** ligand needed is $L_{t,1/2} = K_d + P_t/2$. When $P_t \gg K_d$ the curve no longer reports $K_d$ at all: it is a stoichiometric titration whose midpoint measures $P_t$. With 1 µM protein and $K_d = 10$ nM, half saturation needs 0.51 µM total ligand, and the naive formula applied to total ligand predicts 98 % occupancy there. To measure a $K_d$, the protein concentration must be at or below it. Dilution artefacts in pull-down assays are the same equilibrium shifting ([[Le Chatelier's Principle]]).

### Fitting $K_d$

Fit $\theta$ against free $[\mathrm{L}]$ by nonlinear least squares. Older practice linearized the hyperbola, for example the Scatchard form $\theta/[\mathrm{L}] = (1 - \theta)/K_d$, a straight line of slope $-1/K_d$ against $\theta$. The algebra is exact but the noise is not: dividing by small $[\mathrm{L}]$ inflates the errors of the low-concentration points, which then dominate the line (Exercise 4).

### Several sites

A protein with $n$ identical, **independent** sites has the binding polynomial $\mathcal{P} = (1 + [\mathrm{L}]/K_d)^n$, the sum of the statistical weights of all occupancy states, and binds on average $\bar\nu = d\ln\mathcal{P}/d\ln[\mathrm{L}] = n[\mathrm{L}]/(K_d + [\mathrm{L}])$ ligands: the same hyperbola per site.[^dill28] The **macroscopic** stepwise constants differ from the intrinsic one by statistical factors: for two sites, the first ligand can bind two empty sites and the second can leave from two occupied ones, so $K_1 = K_d/2$ and $K_2 = 2K_d$. Successive constants that look "weaker then stronger" are therefore not evidence of interaction until these factors are removed. When the intrinsic affinity of the sites does change with occupancy, binding is cooperative ([[Cooperativity]]).

## Mathematical representation

- Equilibrium: $K_d = [\mathrm{P}][\mathrm{L}]/[\mathrm{PL}] = k_{off}/k_{on}$; $\theta = [\mathrm{L}]/(K_d + [\mathrm{L}])$, with $[\mathrm{L}]$ free.
- Log-odds form: $\ln\dfrac{\theta}{1 - \theta} = \ln[\mathrm{L}] - \ln K_d$, a line of slope 1 in $\ln[\mathrm{L}]$ (the Hill plot of a single site, [[Cooperativity]]); this is [[Logistic Regression|logistic]] in $\ln[\mathrm{L}]$.
- Free energy: $\Delta G^\circ = RT\ln(K_d/c^\circ)$, $R = 8.314$ J mol⁻¹ K⁻¹, $T$ in K.
- Depletion: $[\mathrm{PL}]^2 - (P_t + L_t + K_d)[\mathrm{PL}] + P_tL_t = 0$; $L_{t,1/2} = K_d + P_t/2$.
- $n$ independent sites: $\mathcal{P} = (1 + [\mathrm{L}]/K_d)^n$, $\bar\nu = d\ln\mathcal{P}/d\ln[\mathrm{L}]$.

## Computational representation

```python
import math

R = 8.314  # J mol^-1 K^-1

def fraction_bound(L, Kd):
    """Fractional saturation theta = [L] / (Kd + [L]); [L] is the FREE ligand concentration."""
    return L / (Kd + L)

def dg0_kj(Kd_molar, T=298.15):
    """Standard binding free energy in kJ/mol (standard state 1 M): RT ln(Kd / 1 M)."""
    return R * T * math.log(Kd_molar) / 1000

def exact_bound(Pt, Lt, Kd):
    """[PL] with ligand depletion: smaller root of x^2 - (Pt + Lt + Kd) x + Pt Lt = 0."""
    s = Pt + Lt + Kd
    return (s - math.sqrt(s * s - 4 * Pt * Lt)) / 2

print("myoglobin, P50 = 2 torr")
for p in (0.5, 2, 5, 10):
    print(f"  pO2 {p:>4} torr: Y = {fraction_bound(p, 2):.3f}")
print("free energies at 25 C")
for Kd in (1e-3, 1e-6, 1e-9):
    print(f"  Kd = {Kd:.0e} M: dG0 = {dg0_kj(Kd):.1f} kJ/mol")
print("depletion: Pt = 1 uM, Kd = 0.01 uM")
for Lt in (0.25, 0.51, 1.0, 2.0):
    naive = fraction_bound(Lt, 0.01)
    exact = exact_bound(1.0, Lt, 0.01) / 1.0
    print(f"  Lt = {Lt:4.2f} uM: naive {naive:.3f}  exact {exact:.3f}")
```

Output:

```text
myoglobin, P50 = 2 torr
  pO2  0.5 torr: Y = 0.200
  pO2    2 torr: Y = 0.500
  pO2    5 torr: Y = 0.714
  pO2   10 torr: Y = 0.833
free energies at 25 C
  Kd = 1e-03 M: dG0 = -17.1 kJ/mol
  Kd = 1e-06 M: dG0 = -34.2 kJ/mol
  Kd = 1e-09 M: dG0 = -51.4 kJ/mol
depletion: Pt = 1 uM, Kd = 0.01 uM
  Lt = 0.25 uM: naive 0.962  exact 0.247
  Lt = 0.51 uM: naive 0.981  exact 0.500
  Lt = 1.00 uM: naive 0.990  exact 0.905
  Lt = 2.00 uM: naive 0.995  exact 0.990
```

With 1 µM protein and a 10 nM binder, every ligand molecule added below 1 µM is bound: the exact occupancy is simply $L_t/P_t$, the titration regime.

## Worked example

> [!example] Selectivity of a drug candidate (invented numbers)
> A compound binds its target with $K_d = 2$ nM and a related off-target protein with $K_d = 200$ nM; its free concentration in the cell is 20 nM.
> 1. **Target occupancy**: $\theta = 20/(2 + 20) = 0.909$.
> 2. **Off-target occupancy**: $\theta = 20/(200 + 20) = 0.091$.
> 3. **Energy of selectivity**: $\Delta\Delta G^\circ = RT\ln(200/2) = 8.314 \times 298.15 \times \ln 100 = 11.4$ kJ/mol at 25 °C.
> 4. **Dose matters**: at 200 nM, occupancies become 0.990 and 0.500. Selectivity in $K_d$ is fixed; selectivity in occupancy depends on the concentration reached.
> 5. **Kinetics**: if $k_{on} = 10^6$ M⁻¹ s⁻¹ and $k_{off} = 10^{-3}$ s⁻¹, then $K_d = 10^{-9}$ M and the complex lives on average $1/k_{off} = 1000$ s, with a half-life of $\ln 2/k_{off} = 693$ s.

## Common misconceptions

> [!warning] "A larger $K_d$ means stronger binding"
> $K_d$ is a dissociation constant: large means the complex falls apart easily. A nanomolar binder is a thousand times tighter than a micromolar one.

> [!warning] "Use the total ligand concentration in the hyperbola"
> The formula needs the free concentration. When the protein concentration approaches $K_d$, most added ligand is bound and the naive formula overestimates occupancy, sometimes absurdly (Advanced).

> [!warning] "$K_d$ says how fast a ligand binds"
> $K_d$ is an equilibrium ratio, $k_{off}/k_{on}$. Fast-on, fast-off and slow-on, slow-off ligands can share the same $K_d$ and behave very differently in time.

> [!warning] "An IC50 is a $K_d$"
> An IC50 is the inhibitor concentration that halves an activity under given assay conditions; for a competitive inhibitor it rises with substrate concentration. Its relation to the inhibition constant is derived in [[Enzyme Inhibition]].

## Exercises

> [!question] Exercise 1 (L2)
> A protein is 25 % saturated at 3 µM free ligand. Find $K_d$ and the saturation at 27 µM.

> [!success]- Solution
> $[\mathrm{L}]/(K_d + [\mathrm{L}]) = 1/4$ gives $K_d = 3[\mathrm{L}] = 9$ µM. At 27 µM: $27/36 = 0.75$. Concentration ninefold up, saturation from 25 to 75 %: the hyperbola is symmetric on a log axis around $K_d$ (3 = 9/3 and 27 = 9 × 3).

> [!question] Exercise 2 (L2)
> An antibody fragment has $k_{on} = 2 \times 10^7$ M⁻¹ s⁻¹ and $k_{off} = 0.02$ s⁻¹ (invented). Compute $K_d$ and the mean lifetime of the complex. A mutation raises $k_{off}$ a hundredfold: new $K_d$, and the change in binding free energy at 25 °C?

> [!success]- Solution
> $K_d = 0.02/(2 \times 10^7) = 10^{-9}$ M = 1 nM; lifetime $1/k_{off} = 50$ s. After the mutation, $K_d = 100$ nM and $\Delta\Delta G^\circ = RT\ln 100 = +11.4$ kJ/mol: binding is weaker by the same energy as in the Worked example, here caused entirely by faster dissociation.

> [!question] Exercise 3 (L2)
> A designed hydrogen bond stabilizes the complex by 5 kJ/mol at 25 °C (invented value). By what factor does $K_d$ fall? How many kJ/mol separate a 1 mM fragment from a 1 nM drug?

> [!success]- Solution
> $K_d$ is divided by $e^{5000/(8.314 \times 298.15)} = e^{2.02} = 7.5$. From 1 mM to 1 nM is a factor $10^6$: $6 \times 5.71 = 34.2$ kJ/mol, the difference between −17.1 and −51.4 kJ/mol. Affinity is exponential in free energy, so modest energies produce large concentration changes.

> [!question] Exercise 4 (L3, Python)
> Simulate a titration (invented): true $K_d = 3$ µM, free ligand at 0.3, 0.6, 1, 2, 4, 8, 16, 32 µM, Gaussian noise of standard deviation 0.02 on $\theta$ (`random.seed(1)`). Estimate $K_d$ by a grid search on the sum of squared errors, by `scipy.optimize.curve_fit`, and by a straight-line fit of the Scatchard plot. Explain the difference.

> [!success]- Solution
> ```python
> import math, random
> from scipy.optimize import curve_fit
>
> def fraction_bound(L, Kd):
>     return L / (Kd + L)
>
> random.seed(1)
> conc = [0.3, 0.6, 1, 2, 4, 8, 16, 32]
> data = [fraction_bound(c, 3.0) + random.gauss(0, 0.02) for c in conc]
> sse = lambda K: sum((y - fraction_bound(c, K)) ** 2 for c, y in zip(conc, data))
> print(f"grid search Kd = {min((k / 100 for k in range(50, 1001)), key=sse):.2f} uM")
> popt, pcov = curve_fit(fraction_bound, conc, data, p0=[1.0])
> print(f"curve_fit Kd = {popt[0]:.2f} +/- {math.sqrt(pcov[0][0]):.2f} uM")
> xs, ys = data, [y / c for c, y in zip(conc, data)]      # Scatchard: theta/[L] versus theta
> mx, my = sum(xs) / len(xs), sum(ys) / len(ys)
> slope = sum((x - mx) * (y - my) for x, y in zip(xs, ys)) / sum((x - mx) ** 2 for x in xs)
> print(f"Scatchard Kd = {-1 / slope:.2f} uM")
> # grid search Kd = 3.10 uM
> # curve_fit Kd = 3.10 +/- 0.14 uM
> # Scatchard Kd = 2.33 uM
> ```
>
> The two least-squares fits agree with each other and, within their uncertainty, with the true value. The Scatchard line is off by about 25 %: $\theta/[\mathrm{L}]$ divides the noise of the 0.3 µM point by 0.3, so that point, the noisiest after transformation, pulls the slope. Linear plots are for seeing, not for estimating.

> [!question] Exercise 5 (L3)
> You want to measure a $K_d$ of about 10 nM by titrating ligand into a protein at 1 µM. Using $L_{t,1/2} = K_d + P_t/2$, explain what the experiment will report. What protein concentration would you choose?

> [!success]- Solution
> $L_{t,1/2} = 0.01 + 0.5 = 0.51$ µM: the midpoint is set by the protein concentration, not by $K_d$. Every ligand molecule binds until the protein is nearly full (exact occupancy 0.247 at 0.25 µM total ligand, i.e. $L_t/P_t$), so any $K_d$ below about 0.1 µM gives almost the same curve. Lower the protein to about $K_d$ or below (10 nM or less), which needs a sensitive signal; or measure the rates and take $k_{off}/k_{on}$.

## Mastery checklist

- [ ] 1 Recognized: I can define $K_d$, fractional saturation and the hyperbolic binding curve, with myoglobin as example.
- [ ] 2 Understood: I can derive $\theta = [\mathrm{L}]/(K_d + [\mathrm{L}])$, relate $K_d$ to $k_{off}/k_{on}$ and to $\Delta G^\circ$, and say why half saturation occurs at $K_d$.
- [ ] 3 Practiced: I can fit $K_d$ to titration data in Python and handle ligand depletion with the quadratic.
- [ ] 4 Applied: I can read affinities reported for drugs or transcription factors and turn them into occupancies, selectivities and free energies.
- [ ] 5 Explained: I can teach the titration regime, why linearizations bias estimates, and how statistical factors differ from cooperativity.

## References

[^berg10]: [[Biochemistry (Berg)]], 5th ed. (2002), ch. 10 "Regulatory Strategies: Enzymes and Hemoglobin" (myoglobin as the single-chain oxygen-storage protein of muscle, with one heme that binds one O₂; its hyperbolic oxygen-binding curve, fractional saturation $Y$ and $P_{50}$ of 2 torr; oxygen measured by its partial pressure; hemoglobin's sigmoidal curve). Chapter number checked by web search for this note.
[^pboc7]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), ch. 7 "Two-State Systems: From Ion Channels to Cooperative Binding" (ligand-receptor binding, probability of the bound state and the dissociation constant).
[^dill27]: [[Molecular Driving Forces (Dill)]], 2nd ed. (2010), ch. 27 "Adsorption, Binding, and Catalysis" (binding equilibria and binding isotherms).
[^dill28]: [[Molecular Driving Forces (Dill)]], 2nd ed. (2010), ch. 28 "Multi-site and Cooperative Ligand Binding" (binding polynomials). Chapter number and title checked by web search for this note.
[^wiseman]: [[Wiseman 1989 - Rapid Measurement of Binding Constants and Heats of Binding Using a New Titration Calorimeter]], *Analytical Biochemistry* 179(1):131-137.
[^hughes]: [[Hughes 2011 - Principles of Early Drug Discovery]], *British Journal of Pharmacology* 162(6):1239-1249 (screening for hits, hit to lead, lead optimization).
[^8591]: [[MIT 8.591J - Systems Biology]], lecture "Input Function, Michaelis-Menten Kinetics, and Cooperativity".
