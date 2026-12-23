---
aliases:
  - Energy Landscape
  - Free Energy Surface
  - Free Energy Profile
  - Potential of Mean Force
  - PMF
  - Folding Funnel
  - Paysage d'énergie libre
tags:
  - type/concept
  - domain/physics
  - domain/chemistry
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Boltzmann Distribution]]"
  - "[[Partition Function]]"
  - "[[Statistical Ensemble]]"
  - "[[Two-State Model]]"
  - "[[Potential Energy]]"
  - "[[Helmholtz Free Energy]]"
  - "[[Activation Energy]]"
related:
  - "[[Protein Folding]]"
  - "[[Molecular Dynamics Simulation]]"
  - "[[Langevin Equation]]"
  - "[[Brownian Motion]]"
  - "[[Detailed Balance]]"
  - "[[Transition State Theory]]"
  - "[[Allosteric Regulation]]"
  - "[[Conformational Analysis]]"
  - "[[Binding Free Energy]]"
  - "[[Markov Chain]]"
  - "[[Helix-Coil Transition]]"
  - "[[Monte Carlo Method]]"
projects: []
sources:
  - "[[Understanding Molecular Simulation (Frenkel)]]"
  - "[[Dill 1997 - From Levinthal to Pathways to Funnels]]"
  - "[[Lehninger Principles of Biochemistry (Nelson)]]"
  - "[[Chemistry 2e (OpenStax)]]"
---

# Free Energy Landscape

> [!abstract]
> A free energy landscape turns "how often is the molecule found here?" into a height: valleys (basins) are the states a protein actually occupies, mountain passes (barriers) set how rarely it switches between them, and the whole map changes when a ligand binds, a residue mutates or the temperature moves.

## Definition

Choose one or a few functions of the atomic coordinates, called **reaction coordinates** or collective variables $q$ (a distance, an angle, the fraction of native contacts). At equilibrium $q$ has a probability density $P(q)$, and the **free energy profile** (or surface, in two or more dimensions) is

$$F(q) = -k_BT \ln P(q) + \text{const},$$

the [[Boltzmann Distribution]] read backwards: $F(q)$ is the energy that would produce the observed distribution of $q$. When $q$ is the distance between two molecules, the profile is called the **potential of mean force**.[^frenkel] A **free energy landscape** is this function viewed as terrain: **basins** around minima, **barriers** between them, a **transition state** at the top of the lowest pass.

> [!tip] In plain words
> Common values of $q$ get a low free energy, rare ones a high one. Each time a value becomes ten times rarer, $F$ climbs by the same step, about 2.3 $k_BT$: the valleys mark where the molecule spends its time.

## Why it matters

- **Reading simulations.** A [[Molecular Dynamics Simulation]] produces millions of frames; projected on one or two coordinates, they become a free energy surface whose basins are the conformational states and whose barriers say how hard it is to switch.
- **Free energy calculations.** Biased-sampling methods return a potential of mean force along a chosen coordinate, for example a ligand pulled out of its pocket ([[Binding Free Energy]]).[^frenkel]
- **Folding and conformational change.** The funnel picture explains why proteins fold fast despite Levinthal's count, and why a mutation can change a folding rate, a stability, or both ([[Protein Folding]]).[^dillchan][^lehninger]
- **Kinetic models.** Once basins and barriers are known, the dynamics reduces to jumps between a few states, a [[Markov Chain]] whose rates must respect the basin populations ([[Detailed Balance]]).

## Core (L2)

### From a histogram to a free energy

Count how often each value of $q$ occurs in an equilibrium sample, normalize, take $-k_BT\ln$: that is the whole recipe (Computational representation). Each factor of 10 in probability is $k_BT\ln 10 = 5.7$ kJ/mol at 300 K (5.9 kJ/mol at 37 °C), so a landscape drawn over 30 kJ/mol spans five orders of magnitude of probability.

![[free-energy-profile-two-basins.svg]]

### Basins, barriers and rates

- **A basin is a macrostate.** Its probability is the integral of $P(q)$ over the basin, a partial partition function ([[Partition Function#Macrostates have partial partition functions]]):
  $$p_A = \frac{\int_A e^{-F(q)/k_BT}\,dq}{\int e^{-F(q)/k_BT}\,dq}, \qquad \Delta F_{AB} = F_B - F_A = -k_BT\ln\frac{p_B}{p_A}.$$
  In the figure the two minima differ by 6.0 kJ/mol but the basins by 5.7 kJ/mol: basin A is slightly wider, so it holds more configurations than its depth alone suggests.
- **The transition state** is the least probable point between two basins. Its probability relative to the basin bottom is $e^{-\Delta F^\ddagger/k_BT}$: with $\Delta F^\ddagger = 9.1$ kJ/mol at 300 K, about 1 in 40.
- **Rates.** Escape from a basin follows the Arrhenius form, a rate proportional to $e^{-\Delta F^\ddagger/k_BT}$ ([[Activation Energy]]),[^chem12] with a prefactor set by the dynamics along $q$ ([[Langevin Equation]], [[Transition State Theory]]). The ratio of the two rates, however, is fixed by thermodynamics alone: $k_{A\to B}/k_{B\to A} = p_B/p_A = e^{-\Delta F_{AB}/k_BT}$ ([[Two-State Model#Kinetics and detailed balance]]). A profile gives populations exactly and rates only up to that prefactor.

### Free energy is not potential energy

The potential energy $U(\mathbf{x})$ belongs to one configuration of all $3N$ coordinates. $F(q)$ belongs to the set of all configurations that share the value $q$: it adds the energy of each and the number of them,

$$F(q) = \langle U \rangle_q - T\,S(q),$$

where $\langle U\rangle_q$ is the average energy at fixed $q$ and $S(q)$ the entropy of the configurations compatible with $q$. A broad, shallow basin can outweigh a deep, narrow one. An unfolded chain has a higher energy than the native one but vastly more conformations, which is why unfolding wins at high temperature. Because $T$ multiplies $S$, the landscape changes shape with temperature, and with solvent, pH or ligand concentration: it is a property of the molecule in given conditions, not of the molecule alone.

> [!tip] In plain words
> Two things lower the free energy of a value of $q$: a low average energy, and many different ways for the molecule to have that value. The second counts more as the temperature $T$ rises.

### The potential of mean force

For the distance $r$ between two molecules, the potential of mean force is $W(r) = -k_BT\ln g(r)$, where $g(r)$ is the pair distribution function: the probability of finding the pair at distance $r$ relative to that of non-interacting molecules at the same density.[^frenkel] Its slope is the **mean force** between the two molecules held at distance $r$, averaged over every configuration of the solvent and of the other atoms (Mathematical representation). $W$ therefore includes what the solvent does; a model that omits the solvent can use $W$ as an effective interaction.

### Bio: the folding funnel and conformational change

**Funnels.** [[Protein Folding]] introduces Levinthal's paradox and the funnel. The landscape view (the "new view") treats folding as an ensemble of chains descending by many routes rather than one chain following one pathway. A flat landscape with a single hole, Levinthal's "golf course", would require a blind search; a funnel slopes toward the native state from everywhere, so partial progress is kept.[^dillchan] Depressions on its walls are trapped intermediates that slow folding.[^lehninger] Projected on the fraction of native contacts, a funnel can still show two basins, unfolded and native, separated by a barrier: the energy falls as native contacts form, but the entropy falls too, and their sum has a maximum. That free energy barrier is what makes small proteins fold in a two-state way ([[Two-State Model]]).

**Conformational change.** A receptor, a channel or an enzyme with two functional states (inactive and active, closed and open) has two basins. A ligand that binds only one of them lowers that basin's free energy by $k_BT\ln(1 + c/K_d)$ (Exercise 2), and a mutation or a phosphorylation reshapes it: populations shift without any new structure being created. This "population shift" language is how [[Allosteric Regulation]] is described on a landscape.

## Advanced (L3)

### The coordinate decides the picture

- **Hidden barriers.** If the slow motion happens along a coordinate orthogonal to $q$, the profile looks flat while the dynamics is slow; if two different structures share the same $q$ (two folds at the same RMSD from a reference), they fall in one basin. A good coordinate puts the barrier top where a trajectory started there goes to either basin with probability 1/2 (the committor criterion).
- **Coordinates carry entropy.** For the distance $r$ between two non-interacting particles in 3D, the shell of radius $r$ has volume $4\pi r^2\,dr$, so $P(r) \propto r^2$ and $F(r) = -2k_BT\ln r + C$: an apparent repulsion at short distance with no force at all (Exercise 4). The pair distribution $g(r)$ divides this factor out, which is why the potential of mean force is defined from $g(r)$. More generally, under a change of coordinate $q' = f(q)$, $F'(q') = F(q) + k_BT\ln\lvert f'(q)\rvert$: barrier heights depend on the coordinate, basin free energy differences (integrals of probability) do not.

### Landscapes from simulations

A histogram is an estimate. A bin holding $n$ independent samples has a relative error of about $1/\sqrt{n}$, hence an error of about $k_BT/\sqrt{n}$ in $F$: barriers, by definition rarely visited, are the worst-estimated part of any landscape. The histogram also requires ergodic sampling, each barrier crossed many times ([[Statistical Ensemble#Time averages, ensemble averages and ergodicity]]). **Umbrella sampling** adds a bias $w(q)$, usually harmonic, that holds the system near a chosen $q_0$ (the barrier, for instance) and removes it exactly afterward, $F(q) = -k_BT\ln P_{\text{biased}}(q) - w(q) + C$; windows along $q$ are then joined by matching their constants.[^frenkel] Exercise 5 reconstructs a barrier top this way.

### Kinetics on a landscape

The motion along $q$ can be modeled as diffusion in the force $-dF/dq$ ([[Langevin Equation]]): escape times grow exponentially with the barrier, and the prefactor depends on the friction along $q$. Cutting the coordinate into basins and counting transitions between them gives a kinetic model on a few states; its stationary distribution must reproduce the basin populations of the landscape ([[Detailed Balance]], [[Markov Chain]]).

## Mathematical representation

- Configuration $\mathbf{x} \in \mathbb{R}^{3N}$, potential energy $U(\mathbf{x})$, $\beta = 1/k_BT$, reaction coordinate $q = \xi(\mathbf{x})$.
- Density of $q$: $P(q) = \frac{1}{Z}\int \delta(\xi(\mathbf{x}) - q)\,e^{-\beta U(\mathbf{x})}\,d\mathbf{x}$, with $Z = \int e^{-\beta U}\,d\mathbf{x}$.
- Profile: $F(q) = -k_BT\ln P(q) + C$. Basin free energy: $F_A = -k_BT\ln\int_A e^{-\beta F(q)}\,dq$.
- Harmonic basins: if $F(q) \approx F_A + \frac12\kappa_A(q - q_A)^2$, then $p_A \propto e^{-\beta F_A}\sqrt{2\pi k_BT/\kappa_A}$, so $\Delta F_{AB} = (F_B - F_A) - \frac{k_BT}{2}\ln\frac{\kappa_A}{\kappa_B}$: a softer basin (smaller $\kappa$) gains free energy.
- Mean force: with $\mathbf{r}_1, \mathbf{r}_2$ fixed at distance $r$ and the other coordinates $\mathbf{y}$ free, $g(r) \propto \int e^{-\beta U(r, \mathbf{y})}\,d\mathbf{y}$, so
  $$-\frac{dW}{dr} = k_BT\,\frac{d\ln g}{dr} = \frac{\int \left(-\partial U/\partial r\right) e^{-\beta U}\,d\mathbf{y}}{\int e^{-\beta U}\,d\mathbf{y}} = \left\langle -\frac{\partial U}{\partial r}\right\rangle_r.$$
- Bias: if $P_b(q) \propto P(q)\,e^{-\beta w(q)}$, then $F(q) = -k_BT\ln P_b(q) - w(q) + C$.
- Kinetics: $k_{A\to B} \approx \nu\, e^{-\beta\,\Delta F^\ddagger_A}$, with $\nu$ a dynamical prefactor; $k_{A\to B}/k_{B\to A} = e^{-\beta\,\Delta F_{AB}}$.

## Computational representation

The script draws equilibrium samples from an invented profile $F(q) = 12(q^2-1)^2 - 3q$ kJ/mol at 300 K (the one in the figure) by inverse-CDF sampling on a grid, then estimates the profile back from histograms of 1,000 and 100,000 samples.

```python
import bisect
import math
import random

KT = 8.314e-3 * 300            # kJ/mol at 300 K


def F_true(q: float) -> float:
    """Invented double-well free energy profile (kJ/mol): basin A near q = -1, basin B near q = +1."""
    return 12 * (q * q - 1) ** 2 - 3 * q


grid = [-2 + 4 * i / 8000 for i in range(8001)]
weights = [math.exp(-F_true(q) / KT) for q in grid]
cdf, s = [], 0.0
for w in weights:
    s += w
    cdf.append(s)


def sample(n: int, seed: int = 1) -> list[float]:
    """Draw n equilibrium values of q, P(q) proportional to exp(-F/kT), by inverse CDF on a grid."""
    rng = random.Random(seed)
    return [grid[bisect.bisect_left(cdf, rng.random() * cdf[-1])] for _ in range(n)]


def free_energy_profile(qs: list[float], lo: float = -2, hi: float = 2, width: float = 0.1):
    """Histogram estimate F(q) = -kT ln P(q), shifted so that its minimum is 0; empty bins are skipped."""
    nb = round((hi - lo) / width)
    counts = [0] * nb
    for q in qs:
        counts[min(nb - 1, int((q - lo) / width))] += 1
    prof = {round(lo + (k + 0.5) * width, 2): -KT * math.log(c) for k, c in enumerate(counts) if c}
    fmin = min(prof.values())
    return {q: f - fmin for q, f in prof.items()}, counts


# exact basin populations, split at the barrier top
i_top = max((i for i, q in enumerate(grid) if -0.5 < q < 0.5), key=lambda i: F_true(grid[i]))
q_top = grid[i_top]
pA = sum(weights[: i_top]) / sum(weights)
dF_exact = -KT * math.log((1 - pA) / pA)
fA = min(F_true(q) for q in grid if q < q_top)
print(f"barrier top q = {q_top:.3f}; exact: p_A = {pA:.4f}, F_B - F_A = {dF_exact:.2f} kJ/mol, "
      f"barrier from A = {F_true(q_top) - fA:.2f} kJ/mol")

for n in (1_000, 100_000):
    qs = sample(n)
    prof, counts = free_energy_profile(qs)
    nA = sum(q < q_top for q in qs)
    dF = -KT * math.log((n - nA) / nA)
    left = {q: f for q, f in prof.items() if q < q_top}
    barrier_bin = min(prof, key=lambda q: abs(q - q_top))      # nearest non-empty bin
    print(f"n = {n:>7}: F_B - F_A = {dF:.2f} kJ/mol, barrier bin q = {barrier_bin} holds "
          f"{counts[int((barrier_bin + 2) / 0.1)]} samples, F(barrier) - min F_A = "
          f"{prof[barrier_bin] - min(left.values()):.2f} kJ/mol")

# worked example (invented MD counts)
for a, b, label in ((9000, 900, "basins"), (2000, 2, "peak bin / barrier bin")):
    print(f"{label}: kT ln({a}/{b}) = {KT * math.log(a / b):.2f} kJ/mol")
print(f"kT = {KT:.3f} kJ/mol; one decade of probability = {KT * math.log(10):.2f} kJ/mol")
```

```text
barrier top q = -0.062; exact: p_A = 0.0929, F_B - F_A = -5.68 kJ/mol, barrier from A = 9.14 kJ/mol
n =    1000: F_B - F_A = -5.77 kJ/mol, barrier bin q = -0.25 holds 1 samples, F(barrier) - min F_A = 8.03 kJ/mol
n =  100000: F_B - F_A = -5.70 kJ/mol, barrier bin q = -0.05 holds 52 samples, F(barrier) - min F_A = 8.99 kJ/mol
basins: kT ln(9000/900) = 5.74 kJ/mol
peak bin / barrier bin: kT ln(2000/2) = 17.23 kJ/mol
kT = 2.494 kJ/mol; one decade of probability = 5.74 kJ/mol
```

The basin free energy difference is already good with 1,000 samples, because it rests on the hundreds of samples in each basin. The barrier is not: with 1,000 samples the bin at the top is empty, the nearest filled bin ($q = -0.25$, one sample) is not the top, and the "barrier" comes out 1.1 kJ/mol too low. With 100,000 samples the top bin holds 52 samples and the estimate (8.99) is close to the exact 9.14 kJ/mol; the small remaining gap is the averaging of $P$ over a bin 0.1 wide, which shaves the peak.

## Worked example

> [!example] A free energy profile from a simulation (invented counts)
> A simulation of a small peptide at 300 K saves 10,000 frames, projected on the fraction of native contacts. 9,000 frames fall in the folded basin and 900 in the unfolded one; the most populated bin of the folded basin holds 2,000 frames and the least populated bin between the basins holds 2.
>
> 1. **Stability.** $\Delta F = F_U - F_N = k_BT\ln(9000/900) = 2.494 \times \ln 10 = 5.74$ kJ/mol: one decade of probability.
> 2. **Barrier from the folded side.** $\Delta F^\ddagger \approx k_BT\ln(2000/2) = 17.2$ kJ/mol, three decades.
> 3. **Error on the barrier.** A bin with $n = 2$ has a relative error of about $1/\sqrt{2} \approx 0.7$, so $\pm 0.7\,k_BT \approx \pm 1.8$ kJ/mol, and more, since successive frames are correlated and the effective $n$ is smaller.
> 4. **Ergodicity check.** The populations mean something only if the peptide folded and unfolded many times during the run. If the trajectory crossed the barrier twice, the 9:1 ratio reflects where it started as much as the landscape ([[Statistical Ensemble]]).
> 5. **Lesson.** Report the basin free energy difference with confidence, the barrier with error bars, and the number of transitions observed.

## Common misconceptions

> [!warning] "A free energy landscape is the potential energy surface"
> $U(\mathbf{x})$ is a function of all coordinates; $F(q)$ averages over everything except $q$ and includes entropy. The unfolded state sits higher in energy than the native one, yet can be lower in free energy at high temperature.

> [!warning] "The deepest minimum is the most populated state"
> Populations are integrals over basins. A broad basin can hold more probability than a deeper, narrower one; compare $\Delta F$ between basins, not the depths of their minima.

> [!warning] "The barrier height on a profile gives the rate"
> It gives the exponential factor only. The prefactor depends on the dynamics along $q$, and the height itself depends on the coordinate chosen (and can hide a slower motion orthogonal to it). Equilibrium populations, by contrast, are exact.

> [!warning] "A folding funnel means a single, smooth pathway"
> The funnel describes an ensemble descending by many routes; its walls are rugged, with traps that slow folding.[^dillchan][^lehninger]

## Exercises

> [!question] Exercise 1 (L2)
> A loop of a protein is found in conformation A 75 % of the time and in B 25 % of the time at 37 °C ($k_BT = 2.58$ kJ/mol). What is $\Delta F = F_B - F_A$? Which $\Delta F$ would give a 99:1 split?

> [!success]- Solution
> $\Delta F = k_BT\ln(0.75/0.25) = 2.58 \ln 3 = 2.83$ kJ/mol. For 99:1, $\Delta F = 2.58\ln 99 = 11.9$ kJ/mol. Free energy differences of a few kJ/mol already make a state minor; about 12 kJ/mol makes it a 1 % species.

> [!question] Exercise 2 (L2)
> A receptor has a closed basin C and an open basin O, with $F_O - F_C = 8$ kJ/mol at 37 °C. A ligand binds only the open state, with dissociation constant $K_d$. Show that at concentration $c$ the open basin is lowered by $k_BT\ln(1 + c/K_d)$, and compute the open probability without ligand and at $c = 10\,K_d$.

> [!success]- Solution
> The open macrostate now has two sub-states, empty and bound, with relative weights $1$ and $c/K_d$ ([[Two-State Model]]): its partial partition function is multiplied by $1 + c/K_d$, so $F_O$ drops by $k_BT\ln(1 + c/K_d)$. Without ligand, $p_O = 1/(1 + e^{8/2.58}) = 1/(1 + 22.2) = 0.043$. At $c = 10K_d$, the shift is $2.58\ln 11 = 6.2$ kJ/mol, $F_O - F_C = 1.8$ kJ/mol, $p_O = 1/(1 + e^{1.8/2.58}) = 1/(1 + 2.01) = 0.33$. The ligand creates no new structure; it shifts populations between existing basins.

> [!question] Exercise 3 (L2)
> A mutation lowers the free energy of the native basin by 3 kJ/mol and leaves the unfolded basin and the transition state unchanged (300 K). How do the folding rate, the unfolding rate and the equilibrium constant change?

> [!success]- Solution
> Folding: the barrier from U is unchanged, so the folding rate is unchanged (same prefactor assumed). Unfolding: the barrier from N grows by 3 kJ/mol, so the unfolding rate falls by $e^{3/2.494} = 3.3$. The equilibrium constant $K = k_f/k_u$ grows 3.3-fold, consistent with $e^{\Delta\Delta F/k_BT}$. Comparing how a mutation changes the rates with how it changes the stability tells whether the mutated residue already has its native interactions in the transition state.

> [!question] Exercise 4 (L3, Python)
> Place particle B uniformly in a sphere of radius 1 around particle A (no interaction). Histogram the distance $r$, compute $F(r) = -k_BT\ln P(r)$ at 300 K, and show that it is not flat. What should you plot instead?

> [!success]- Solution
> ```python
> import math, random
> KT = 8.314e-3 * 300
> rng = random.Random(3)
> rs = []
> while len(rs) < 200_000:
>     x, y, z = (rng.uniform(-1, 1) for _ in range(3))
>     r = math.sqrt(x * x + y * y + z * z)
>     if r < 1:
>         rs.append(r)
> width = 0.05
> counts = [0] * 20
> for r in rs:
>     counts[int(r / width)] += 1
> F = {round((k + 0.5) * width, 3): -KT * math.log(c / (len(rs) * width)) for k, c in enumerate(counts)}
> for r in (0.225, 0.475, 0.825):
>     print(f"r = {r}: F(r) = {F[r]:6.2f}   F(r) + 2kT ln r = {F[r] + 2 * KT * math.log(r):5.2f} kJ/mol")
> xs = [math.log(r) for r in F if r > 0.1]
> ys = [F[r] for r in F if r > 0.1]
> mx, my = sum(xs) / len(xs), sum(ys) / len(ys)
> slope = sum((a - mx) * (b - my) for a, b in zip(xs, ys)) / sum((a - mx) ** 2 for a in xs)
> print(f"slope dF/dln r = {slope:.2f} kJ/mol (-2kT = {-2 * KT:.2f})")
> ```
> ```text
> r = 0.225: F(r) =   4.74   F(r) + 2kT ln r = -2.71 kJ/mol
> r = 0.475: F(r) =   1.00   F(r) + 2kT ln r = -2.72 kJ/mol
> r = 0.825: F(r) =  -1.78   F(r) + 2kT ln r = -2.74 kJ/mol
> slope dF/dln r = -4.98 kJ/mol (-2kT = -4.99)
> ```
> $F(r)$ falls by 6.5 kJ/mol from $r = 0.225$ to $0.825$ although nothing pulls the particles apart: it is the $-2k_BT\ln r$ of the shell volume. Adding $2k_BT\ln r$ (equivalently, using $g(r)$ and the potential of mean force $W(r)$) gives a flat profile, the correct answer for non-interacting particles. Distances, angles and RMSDs all carry such volume factors.

> [!question] Exercise 5 (L3, Python)
> With the profile of the Computational representation, sample 20,000 points from the biased density $\propto e^{-(F + w)/k_BT}$ with $w(q) = \frac12 \times 200\,(q + 0.06)^2$ kJ/mol, then unbias the histogram to reconstruct $F$ around the barrier top. Compare with the exact profile.

> [!success]- Solution
> ```python
> import bisect, math, random
> KT = 8.314e-3 * 300
> def F_true(q): return 12 * (q * q - 1) ** 2 - 3 * q
> grid = [-2 + 4 * i / 8000 for i in range(8001)]
> q0, k_bias = -0.06, 200.0                      # kJ/mol per unit q^2
> def w(q): return 0.5 * k_bias * (q - q0) ** 2
> cdf, s = [], 0.0
> for q in grid:
>     s += math.exp(-(F_true(q) + w(q)) / KT)
>     cdf.append(s)
> rng = random.Random(5)
> qs = [grid[bisect.bisect_left(cdf, rng.random() * cdf[-1])] for _ in range(20_000)]
> width, lo = 0.02, -0.30
> nb = 30
> counts = [0] * nb
> for q in qs:
>     k = math.floor((q - lo) / width)
>     if 0 <= k < nb:
>         counts[k] += 1
> centers = [lo + (k + 0.5) * width for k in range(nb)]
> est = {c: -KT * math.log(n) - w(c) for c, n in zip(centers, counts) if n >= 50}
> c_ref = min(est, key=lambda c: abs(c - q0))
> for c in sorted(est)[::5]:
>     print(f"q = {c:+.2f}: unbiased window estimate {est[c] - est[c_ref]:+.2f}, "
>           f"true {F_true(c) - F_true(c_ref):+.2f} kJ/mol")
> print("samples within the window:", sum(counts), "of", len(qs))
> ```
> ```text
> q = -0.29: unbiased window estimate -1.27, true -1.16 kJ/mol
> q = -0.19: unbiased window estimate -0.37, true -0.37 kJ/mol
> q = -0.09: unbiased window estimate +0.12, true -0.02 kJ/mol
> q = +0.01: unbiased window estimate -0.13, true -0.13 kJ/mol
> q = +0.11: unbiased window estimate -0.66, true -0.71 kJ/mol
> q = +0.21: unbiased window estimate -1.74, true -1.76 kJ/mol
> samples within the window: 19400 of 20000
> ```
> The window puts 97 % of the samples on the barrier region, which unbiased sampling visits 52 times in 100,000 (Computational representation), and recovers the shape to about 0.1 kJ/mol. One window gives $F$ only up to a constant; covering a whole coordinate takes overlapping windows whose constants are matched. Note `math.floor`: `int()` truncates toward zero and would merge the bin just below `lo` into the first bin.

## Mastery checklist

- [ ] 1 Recognized: I can define a reaction coordinate, a free energy profile, a basin, a barrier and a potential of mean force.
- [ ] 2 Understood: I can explain why $F(q) = -k_BT\ln P(q)$, why basins are compared by integrals rather than minima, why a profile gives populations exactly but rates only up to a prefactor, and what the folding funnel adds to Levinthal's count.
- [ ] 3 Practiced: I can build a profile from samples, estimate its errors, compute population shifts caused by a ligand, and unbias an umbrella window in Python.
- [ ] 4 Applied: I computed a free energy surface from a real simulation (for example along an RMSD or a distance), counted the transitions behind it and reported the barrier with error bars.
- [ ] 5 Explained: I can teach how the choice of coordinate changes barriers but not basin free energies, how volume factors such as $-2k_BT\ln r$ arise, and how a landscape connects to a kinetic model.

## References

[^frenkel]: [[Understanding Molecular Simulation (Frenkel)]], 2nd ed. (2002), treatment of free energy calculations: free energy as a function of an order parameter, the pair distribution function, umbrella sampling.
[^dillchan]: [[Dill 1997 - From Levinthal to Pathways to Funnels]], Dill KA, Chan HS, *Nature Structural Biology* 4(1):10-19 (the "new view": ensembles and multiple routes, energy landscapes and funnels, Levinthal's search problem).
[^lehninger]: [[Lehninger Principles of Biochemistry (Nelson)]], 8th ed. (2021), treatment of protein folding: the free-energy funnel and semistable intermediates on its walls.
[^chem12]: [[Chemistry 2e (OpenStax)]], ch. 12 "Kinetics" (activation energy and the activated complex, the Arrhenius equation).
