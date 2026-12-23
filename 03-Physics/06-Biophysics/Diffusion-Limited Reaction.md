---
aliases:
  - Diffusion-Controlled Reaction
  - Smoluchowski Rate
  - Smoluchowski Limit
  - Diffusion Limit
  - Facilitated Diffusion on DNA
  - Réaction limitée par la diffusion
tags:
  - type/concept
  - domain/physics
  - domain/biology
  - domain/chemistry
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Fick's Law]]"
  - "[[Stokes-Einstein Relation]]"
  - "[[Reaction Kinetics]]"
  - "[[Michaelis-Menten Kinetics]]"
  - "[[Order-of-Magnitude Estimation]]"
related:
  - "[[Diffusion]]"
  - "[[Brownian Motion]]"
  - "[[Enzyme]]"
  - "[[Transcription Factor]]"
  - "[[Ligand Binding]]"
  - "[[Transition State Theory]]"
  - "[[Viscosity]]"
  - "[[ChIP-Seq]]"
  - "[[Operon]]"
  - "[[Ion Channel]]"
  - "[[Binding Free Energy]]"
projects: []
sources:
  - "[[Physical Biology of the Cell (Phillips)]]"
  - "[[Biochemistry (Berg)]]"
  - "[[Berg 1981 - Diffusion-Driven Mechanisms of Protein Translocation on Nucleic Acids]]"
  - "[[Blattner 1997 - The Complete Genome Sequence of Escherichia coli K-12]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
---

# Diffusion-Limited Reaction

> [!abstract]
> Two molecules cannot react faster than they meet: when the chemical step is instantaneous, the rate is set by diffusion alone, $k_D = 4\pi(D_A + D_B)R$, about $10^9$ to $10^{10}$ M⁻¹ s⁻¹ in water. The best enzymes work near this ceiling, and DNA-binding proteins beat its naive version by sliding along DNA.

## Definition

A bimolecular reaction A + B is **diffusion-limited** (diffusion-controlled) when every encounter leads to reaction, so that the rate is set by how fast the partners meet by [[Diffusion]]. Treating B as a perfectly absorbing sphere of reaction radius $R$ that A reaches by relative diffusion with $D = D_A + D_B$, the steady-state rate is $k_D[A][B]$ with the **Smoluchowski rate constant**

$$k_D = 4\pi (D_A + D_B) R,$$

in m³ s⁻¹ per pair, or $k_D N_A \times 10^3$ in M⁻¹ s⁻¹. It is the upper bound on any bimolecular rate constant set by 3D diffusion; the most efficient enzymes reach $k_\text{cat}/K_M$ values of about $10^8$ to $10^9$ M⁻¹ s⁻¹, close to this limit.[^berg]

> [!tip] In plain words
> Partners that move faster or present a larger target meet more often. Both motions count, so a nearly still partner can be found by a fast one. At equal $D$, doubling $R$ doubles the rate, although the surface of the target is four times larger.

## Why it matters

- **Sanity check on kinetic parameters.** An association rate constant fitted from binding data or used in a systems-biology model above about $10^{10}$ M⁻¹ s⁻¹ is either an error or a sign of a special mechanism ([[Order-of-Magnitude Estimation]], [[Ligand Binding]]).
- **Enzyme efficiency.** $k_\text{cat}/K_M$ compared with $k_D$ tells whether evolution could still speed an enzyme up; at the ceiling, only faster diffusion helps ([[Michaelis-Menten Kinetics]]).[^berg]
- **Gene regulation.** How fast a [[Transcription Factor]] finds its site sets how quickly a gene responds; the answer depends on sliding along DNA, the mechanism that explains why the lac repressor binds its operator faster than the diffusion-controlled estimate ([[Operon]]).[^berg1981] The search speed bounds how fast occupancy, measured genome-wide by [[ChIP-Seq]], can change after a signal.
- **Simulation.** Brownian-dynamics and reaction-diffusion simulators need reaction radii and diffusion coefficients; the formulas below are what they reproduce in the simple limit ([[Stokes-Einstein Relation]]).

## Core (L2)

### The rate of encounter

[[Fick's Law#Three steady states worth knowing]] solved the absorbing sphere: around a sink of radius $R$ in a solution of A at concentration $c_\infty$, the steady profile is $c(r) = c_\infty(1 - R/r)$ and the inward current is $I = 4\pi D R c_\infty$. Two facts turn this into a rate constant:

1. **Both partners move.** In the frame of B, A diffuses with the relative coefficient $D_A + D_B$ (the difference of two independent Brownian displacements has the sum of their variances).
2. **Many targets.** Each B captures $4\pi(D_A + D_B) R\,[A]$ molecules of A per unit time, so the reaction rate per volume is $k_D[A][B]$.

![[facilitated-diffusion-target-search.svg]]

The profile has an equivalent probabilistic reading: a molecule released at distance $r$ from the sphere ever hits it with probability $R/r$ (Computational representation checks this by simulation). Nearby molecules almost surely react; distant ones mostly wander off, and the steady flux balances both.

### Orders of magnitude

With diffusion coefficients typical of water, about 1000 µm²/s for small molecules and 100 µm²/s for proteins, and about tenfold lower in cytoplasm for proteins:[^pboc]

| Partners | $D_A + D_B$ (µm²/s) | $R$ (nm, assumed) | $k_D$ (M⁻¹ s⁻¹) |
|---|---:|---:|---:|
| enzyme + small substrate, water | 1100 | 1 | $8.3 \times 10^9$ |
| protein + protein, water | 200 | 4 | $6.1 \times 10^9$ |
| protein + protein, cytoplasm | 20 | 4 | $6.1 \times 10^8$ |

The ceiling is $10^9$ to $10^{10}$ M⁻¹ s⁻¹ in water. It depends only weakly on size: by [[Stokes-Einstein Relation|Stokes-Einstein]], $D \propto 1/r$, so for two equal spheres of radius $r$, $R = 2r$ and $D_A + D_B = 2k_BT/6\pi\eta r$, giving $k_D = 8k_BT/3\eta$, independent of $r$.

### Diffusion and chemistry in series

Real encounters do not always react: the right faces must touch and the chemical step takes time. If the reactive surface converts the molecules that reach it with an intrinsic rate constant $k_\text{chem}$, the two steps act as resistances in series (the same algebra as [[Fick's Law#Resistances in series]]):

$$\frac{1}{k_\text{obs}} = \frac{1}{k_D} + \frac{1}{k_\text{chem}}.$$

> [!tip] In plain words
> Rate constants do not add here; their inverses do, like waiting times. The slower step decides most of the result: with 10 for meeting and 1 for the chemical step, the observed constant is 0.91.

- $k_\text{chem} \ll k_D$: **reaction-limited**, $k_\text{obs} \approx k_\text{chem}$; diffusion is irrelevant.
- $k_\text{chem} \gg k_D$: **diffusion-limited**, $k_\text{obs} \approx k_D \propto T/\eta$.

**A viscosity test follows.** Since $k_D \propto 1/\eta$, a diffusion-limited reaction slows in proportion when the solvent is made more viscous, while a reaction-limited one does not ([[Viscosity]]). With $k_D = 8.3 \times 10^9$ M⁻¹ s⁻¹, doubling $\eta$ changes $k_\text{obs}$ from $7.7 \times 10^9$ to $4.0 \times 10^9$ if $k_\text{chem} = 10^{11}$, but only from $1.00 \times 10^7$ to $0.998 \times 10^7$ if $k_\text{chem} = 10^7$ M⁻¹ s⁻¹ (Computational representation).

### Bio: enzymes at the ceiling

For a Michaelis-Menten enzyme, $k_\text{cat}/K_M = k_1 k_2/(k_{-1} + k_2) \le k_1$: the specificity constant can never exceed the rate constant of substrate binding, itself bounded by $k_D$. The most efficient enzymes reach $k_\text{cat}/K_M$ of $10^8$ to $10^9$ M⁻¹ s⁻¹; triose phosphate isomerase is the classic example of such **kinetic perfection**, where almost every encounter leads to catalysis.[^berg] This is about tenfold below the 3D estimate of the table because only a small part of the enzyme surface, the active site, is reactive, and the substrate must arrive in the right orientation.

## Advanced (L3)

### Faster than diffusion: sliding on DNA

The lac repressor binds its operator faster than a diffusion-controlled 3D estimate allows. Berg, Winter and von Hippel explained such rates by **facilitated diffusion**: the protein binds DNA nonspecifically anywhere, then moves along it by **sliding** (1D diffusion while bound), **hopping** (brief dissociation and rebinding nearby) or **intersegment transfer** (moving between DNA segments close in space). For the lac repressor, the data are modelled as a two-step process in which sliding dominates, and changing the salt concentration, which changes how long nonspecific binding lasts, changes the time needed to find the target.[^berg1981]

**Antenna view (in vitro).** A protein that lands within the sliding length $\ell$ of the site will slide onto it, so the target's effective capture size grows from a few base pairs to about $\ell$: the Smoluchowski rate with $R$ of a few nanometres is replaced by a much larger effective size, and the measured rate can exceed the naive limit without violating physics.

**Search-time view (in a cell).** Model the search as rounds: a 3D excursion of mean duration $\tau_3$, then a sliding phase of duration $\tau_1$ that scans $\ell \approx \sqrt{4D_1\tau_1}$ base pairs ($D_1$ the 1D diffusion coefficient in bp² s⁻¹; the numerical factor is a model choice). Landing sites are random on a genome of $M$ bp, so about $M/\ell$ rounds are needed:

$$T(\tau_1) \approx \frac{M}{\sqrt{4D_1\tau_1}}\,(\tau_1 + \tau_3).$$

> [!tip] In plain words
> Multiply the number of rounds by the duration of one round. Longer slides scan more DNA, so fewer rounds are needed, but each round takes longer. Between too short and too long, one sliding time makes the search fastest.

Setting $dT/d\tau_1 = 0$: $\frac{d}{d\tau_1}\big[(\tau_1 + \tau_3)\tau_1^{-1/2}\big] = \tfrac{1}{2}\tau_1^{-3/2}(\tau_1 - \tau_3) = 0$, so the search is fastest when **$\tau_1 = \tau_3$**: the protein should spend half its time bound to DNA, and $T_\text{opt} = M\sqrt{\tau_3/D_1}$. With illustrative values ($M = 4.6 \times 10^6$ bp, the size of the *E. coli* genome,[^blattner] $D_1 = 0.05$ µm²/s, $\tau_3 = 0.5$ ms), $\ell \approx 29$ bp and $T_\text{opt} \approx 160$ s, about 30 times faster than binding without sliding (Exercise 4). Both too little and too much sliding are worse: at $\tau_1 = 0.1\,\tau_3$ or $10\,\tau_3$ the time rises to 270 s.

### When is the steady-state rate valid?

$k_D$ assumes the depleted zone around each target has formed. Solving the diffusion equation from a uniform start gives the time-dependent rate

$$k(t) = 4\pi D R\left(1 + \frac{R}{\sqrt{\pi D t}}\right),$$

which exceeds $k_D$ only for $t \lesssim R^2/D$. For $R = 1$ nm and $D = 1100$ µm²/s the correction is 54 % at 1 ns, 17 % at 10 ns and 1.7 % at 1 µs: on biochemical timescales the steady rate holds, and the transient matters only for processes on nanosecond timescales.

> [!tip] In plain words
> At first, molecules that happen to start close to the target react quickly, so the rate is higher than its final value. The extra part fades as 1 over the square root of time: 100 times later, it is 10 times smaller.

### Beyond the sphere

Reactive patches, orientation constraints and electrostatics change the prefactor: a small reactive patch lowers the rate (the enzyme case), while attraction between opposite charges raises it, an effect screened by salt ([[Debye Length]]). In cells, crowding lowers $D$ about tenfold ([[Stokes-Einstein Relation#Where the relation fails]]), and binding to membranes reduces the search to two dimensions. Bimolecular association rate constants feed the kinetic half of the [[Binding Free Energy]]: $K_d = k_\text{off}/k_\text{on}$, so a diffusion-limited $k_\text{on}$ fixes how slow $k_\text{off}$ must be for a given affinity.

## Mathematical representation

- Relative diffusion coefficient $D = D_A + D_B$; reaction radius $R$ (center-to-center distance at contact).
- Steady absorbing-sphere solution: $c(r) = c_\infty(1 - R/r)$, current $I = 4\pi DRc_\infty$; hitting probability from distance $r$: $P_\text{hit}(r) = R/r$, or $\frac{1/r - 1/r_\text{out}}{1/R - 1/r_\text{out}}$ with an escape sphere at $r_\text{out}$ (the harmonic function equal to 1 on the target and 0 at $r_\text{out}$).
- $k_D = 4\pi DR$ per pair; in molar units $k_D = 4\pi DR\,N_A \times 10^3$ L mol⁻¹ s⁻¹, $N_A = 6.022\,140\,76 \times 10^{23}$ mol⁻¹.[^nist]
- Partially reactive target: $k_\text{obs}^{-1} = k_D^{-1} + k_\text{chem}^{-1}$.
- Pseudo-first-order waiting time with B in excess: $\tau = 1/(k[B])$.
- Facilitated search: $T(\tau_1) = \dfrac{M}{\sqrt{4D_1\tau_1}}(\tau_1 + \tau_3)$, minimum at $\tau_1 = \tau_3$, $T_\text{opt} = M\sqrt{\tau_3/D_1}$.
- Time-dependent rate: $k(t) = 4\pi DR\,\big(1 + R/\sqrt{\pi Dt}\big)$.

## Computational representation

Rate constants in molar units, the series formula, and a walk-on-spheres simulation of the hitting probability: from any point, a Brownian path first leaves the largest sphere centred there that fits between the boundaries at a uniformly distributed point of its surface, so the walker can jump there directly.

```python
import math, random

NA = 6.02214076e23


def k_smoluchowski(DA_um2_s, DB_um2_s, R_nm):
    """Diffusion-limited rate constant 4 pi (DA + DB) R, in M^-1 s^-1."""
    k_m3_s = 4 * math.pi * (DA_um2_s + DB_um2_s) * 1e-12 * R_nm * 1e-9   # m^3/s per pair
    return k_m3_s * NA * 1e3                                              # L mol^-1 s^-1


def k_observed(k_diff, k_chem):
    """Diffusion and reaction in series (partially reactive target)."""
    return 1 / (1 / k_diff + 1 / k_chem)


cases = {"enzyme + small substrate, water": (100, 1000, 1.0),
         "protein + protein, water": (100, 100, 4.0),
         "protein + protein, cytoplasm": (10, 10, 4.0)}
for name, (da, db, R) in cases.items():
    print(f"{name:34s} k_D = {k_smoluchowski(da, db, R):.1e} M^-1 s^-1")

kD = k_smoluchowski(100, 1000, 1.0)
for kc in (1e7, 1e9, 1e11):
    print(f"k_chem = {kc:.0e}: k_obs = {k_observed(kD, kc):.2e}, "
          f"after doubling viscosity: {k_observed(kD / 2, kc):.2e}")


# Probability that a walker starting at distance r0 ever hits an absorbing sphere of radius R
# before reaching r_out: walk-on-spheres Monte Carlo against the exact harmonic solution.
def hit_probability(r0, R=1.0, r_out=50.0, n=20000, eps=1e-3, seed=1):
    rng = random.Random(seed)
    hits = 0
    for _ in range(n):
        x = [r0, 0.0, 0.0]
        while True:
            r = math.sqrt(sum(c * c for c in x))
            d = min(r - R, r_out - r)
            if d < eps:
                hits += r - R < eps
                break
            u = [rng.gauss(0, 1) for _ in range(3)]          # uniform direction
            norm = math.sqrt(sum(c * c for c in u))
            x = [c + d * v / norm for c, v in zip(x, u)]
    return hits / n


for r0 in (1.5, 2.0, 4.0):
    exact = (1 / r0 - 1 / 50) / (1 / 1.0 - 1 / 50)
    print(f"r0 = {r0}: simulated {hit_probability(r0):.3f}, exact {exact:.3f}, R/r0 = {1 / r0:.3f}")

# time-dependent correction k(t) = k_D (1 + R / sqrt(pi D t))
D, R = 1100e-12, 1e-9
for t in (1e-9, 1e-8, 1e-6):
    print(f"t = {t:.0e} s: k(t)/k_D = {1 + R / math.sqrt(math.pi * D * t):.3f}")
```

```text
enzyme + small substrate, water    k_D = 8.3e+09 M^-1 s^-1
protein + protein, water           k_D = 6.1e+09 M^-1 s^-1
protein + protein, cytoplasm       k_D = 6.1e+08 M^-1 s^-1
k_chem = 1e+07: k_obs = 9.99e+06, after doubling viscosity: 9.98e+06
k_chem = 1e+09: k_obs = 8.93e+08, after doubling viscosity: 8.06e+08
k_chem = 1e+11: k_obs = 7.68e+09, after doubling viscosity: 4.00e+09
r0 = 1.5: simulated 0.658, exact 0.660, R/r0 = 0.667
r0 = 2.0: simulated 0.496, exact 0.490, R/r0 = 0.500
r0 = 4.0: simulated 0.236, exact 0.235, R/r0 = 0.250
t = 1e-09 s: k(t)/k_D = 1.538
t = 1e-08 s: k(t)/k_D = 1.170
t = 1e-06 s: k(t)/k_D = 1.017
```

The simulated probabilities agree with the exact values within the Monte Carlo error ($\sqrt{p(1-p)/n} \approx 0.004$) and approach $R/r_0$ as the escape sphere recedes. The walk-on-spheres trick works because hitting probabilities depend only on where a path exits each sphere, not on how long it takes; it cannot give times.

## Worked example

> [!example] Is this enzyme diffusion-limited? (invented data)
> An enzyme (D = 100 µm²/s) acts on a small substrate (D = 1000 µm²/s); its measured $k_\text{cat}/K_M$ is $10^8$ M⁻¹ s⁻¹.
> 1. **Ceiling**: with an assumed reaction radius of 1 nm, $k_D = 4\pi \times 1.1 \times 10^{-9} \times 10^{-9} \times 6.022 \times 10^{26} = 8.3 \times 10^9$ M⁻¹ s⁻¹.
> 2. **Ratio**: $10^8/8.3 \times 10^9 = 1.2\,\%$ of the whole-sphere limit. The series formula gives $k_\text{chem} = (1/10^8 - 1/8.3 \times 10^9)^{-1} = 1.01 \times 10^8$ M⁻¹ s⁻¹: by this measure the reaction is far from diffusion-limited.
> 3. **But** the active site is a small patch; if only about 1 % of encounters have a usable orientation, the effective diffusion limit is near $10^8$ and the enzyme could be at it. The number alone cannot decide.
> 4. **Decisive test**: double the viscosity with an inert viscogen. If $k_\text{cat}/K_M$ falls about twofold, diffusion limits it; if it barely changes, chemistry does.

## Common misconceptions

> [!warning] "Diffusion-limited means slow"
> It means the opposite: the chemistry is so fast that only transport limits the rate. These are the fastest bimolecular reactions in solution.

> [!warning] "No association can exceed the Smoluchowski limit"
> The limit holds for 3D encounters with a target of size $R$. Reducing dimensionality (sliding along DNA) or long-range electrostatic attraction changes the problem; the lac repressor binds its operator faster than the diffusion-controlled estimate.[^berg1981]

> [!warning] "More sliding always speeds up the search"
> In the simple model the search is fastest when the time bound to DNA equals the time in 3D. Proteins that slide too long waste time re-scanning the same DNA, because 1D diffusion revisits sites.

> [!warning] "A rate constant belongs to the molecules"
> A diffusion-limited rate constant depends on the solvent: it scales as $T/\eta$, and it is about tenfold lower in cytoplasm than in a test tube. In vitro values cannot be copied into cellular models without checking which regime applies.

## Exercises

> [!question] Exercise 1 (L2)
> Two proteins, each with $D = 100$ µm²/s in water, react on contact at $R = 4$ nm. Compute $k_D$ in M⁻¹ s⁻¹, then in cytoplasm where each $D$ is ten times lower. Show that for two equal spheres $k_D = 8k_BT/3\eta$ and evaluate it for water at 20 °C ($\eta = 1.002$ mPa·s).

> [!success]- Solution
> $k_D = 4\pi \times 200 \times 10^{-12} \times 4 \times 10^{-9} \times 6.022 \times 10^{26} = 6.1 \times 10^9$ M⁻¹ s⁻¹ in water, $6.1 \times 10^8$ in cytoplasm. Equal spheres: $R = 2r$, $D_A + D_B = 2k_BT/(6\pi\eta r)$, so $k_D = 4\pi \cdot \frac{2k_BT}{6\pi\eta r} \cdot 2r = \frac{8k_BT}{3\eta} = \frac{8 \times 4.05 \times 10^{-21}}{3 \times 1.002 \times 10^{-3}} = 1.08 \times 10^{-17}$ m³/s, i.e. $6.5 \times 10^9$ M⁻¹ s⁻¹, whatever the size.

> [!question] Exercise 2 (L2)
> In an *E. coli* cell, 1 nM is about one molecule.[^pboc1] A protein binds its partner with $k = 10^9$ M⁻¹ s⁻¹. What is the mean waiting time before binding when the partner is at 1 nM, and at 1 µM?

> [!success]- Solution
> Pseudo-first-order: $\tau = 1/(k[B])$. At 1 nM, $1/(10^9 \times 10^{-9}) = 1$ s; at 1 µM, 1 ms. A single copy of a partner in a bacterium is found in about a second even at the diffusion limit, which sets the fastest response time of regulation that depends on rare molecules.

> [!question] Exercise 3 (L2)
> An enzyme has $k_\text{cat}/K_M = 2 \times 10^9$ M⁻¹ s⁻¹ with $k_D = 8.3 \times 10^9$ M⁻¹ s⁻¹. Compute $k_\text{chem}$ and predict $k_\text{cat}/K_M$ when the viscosity doubles.

> [!success]- Solution
> $k_\text{chem} = (1/(2 \times 10^9) - 1/(8.3 \times 10^9))^{-1} = 2.6 \times 10^9$ M⁻¹ s⁻¹. With $k_D/2 = 4.15 \times 10^9$: $k_\text{obs} = (1/(4.15 \times 10^9) + 1/(2.6 \times 10^9))^{-1} = 1.6 \times 10^9$, a 20 % drop: partly diffusion-limited, since the two resistances are comparable.

> [!question] Exercise 4 (L3)
> Derive $\tau_1 = \tau_3$ and $T_\text{opt} = M\sqrt{\tau_3/D_1}$ from the round model. With $M = 4.6 \times 10^6$ bp, $D_1 = 0.05$ µm²/s and $\tau_3 = 0.5$ ms, compute $D_1$ in bp²/s, the sliding length, $T_\text{opt}$ and the speed-up over binding without sliding (each binding event lasting $\tau_3$ and testing a single site).

> [!success]- Solution
> The derivation is in the Advanced section; at the optimum $T = \frac{M}{\sqrt{4D_1\tau_3}} 2\tau_3 = M\sqrt{\tau_3/D_1}$. One bp is 0.34 nm, so $D_1 = 0.05 \times 10^{-12}/(0.34 \times 10^{-9})^2 = 4.3 \times 10^5$ bp²/s; $\ell = \sqrt{4 \times 4.3 \times 10^5 \times 5 \times 10^{-4}} = 29$ bp; $T_\text{opt} = 4.6 \times 10^6 \times \sqrt{5 \times 10^{-4}/4.3 \times 10^5} = 156$ s. Without sliding, $M$ rounds of $2\tau_3$: $4.6 \times 10^6 \times 10^{-3} = 4600$ s, so sliding gains about 29-fold, the sliding length in bp.

> [!question] Exercise 5 (L3, Python)
> Scan $\tau_1$ from $10^{-3}\tau_3$ to $10^3\tau_3$ on a log grid with the parameters of Exercise 4 and confirm the optimum numerically. How sensitive is $T$ to a tenfold error in $\tau_1$?

> [!success]- Solution
> ```python
> import math
>
> M = 4.6e6                              # bp, E. coli genome
> bp = 0.34e-9
> D1 = 0.05e-12 / bp**2                  # bp^2/s (assumed 0.05 um^2/s)
> tau3 = 0.5e-3                          # s, assumed 3D excursion time
>
>
> def search_time(tau1):
>     ell = max(1.0, math.sqrt(4 * D1 * tau1))
>     return M / ell * (tau1 + tau3)
>
>
> grid = [tau3 * 10 ** (i / 20) for i in range(-60, 61)]
> best = min(grid, key=search_time)
> print(f"optimum tau1 = {best * 1e3:.2f} ms, sliding length {math.sqrt(4 * D1 * best):.0f} bp, "
>       f"T = {search_time(best):.0f} s")
> for f in (0.1, 1, 10):
>     print(f"tau1 = {f} x tau3: T = {search_time(f * tau3):.0f} s")
> ```
> Output: `optimum tau1 = 0.50 ms, sliding length 29 bp, T = 156 s`, then 272, 156 and 272 s. The minimum is flat: with $x = \tau_1/\tau_3$, $T(x)/T(1) = (x + 1)/(2\sqrt{x})$, which is symmetric under $x \to 1/x$ and equals 1.74 for $x = 10$ or $0.1$.

## Mastery checklist

- [ ] 1 Recognized: I can state $k_D = 4\pi(D_A + D_B)R$ and its order of magnitude in M⁻¹ s⁻¹.
- [ ] 2 Understood: I can derive it from the absorbing sphere, explain the series formula with chemistry and why enzymes at the limit are "perfect".
- [ ] 3 Practiced: I can convert units, compute waiting times, apply the viscosity test and simulate hitting probabilities.
- [ ] 4 Applied: I checked fitted association constants of a real dataset or model against the diffusion limit, or interpreted a measured search time with the facilitated-diffusion model.
- [ ] 5 Explained: I can teach facilitated diffusion (sliding, hopping, intersegment transfer), the $\tau_1 = \tau_3$ optimum and the limits of the sphere model.

## References

[^pboc]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), treatment of diffusion: diffusion coefficients of small molecules (about 1000 µm²/s) and proteins (about 100 µm²/s) in water, and protein diffusion about tenfold slower in the cytoplasm.
[^pboc1]: [[Physical Biology of the Cell (Phillips)]], 2nd ed., ch. 1 "Why: Biology by the Numbers" (in an *E. coli* cell, 1 nM is about one molecule).
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of enzyme kinetics ($k_\text{cat}/K_M$, the diffusion-controlled limit of about $10^8$ to $10^9$ M⁻¹ s⁻¹, kinetic perfection of triose phosphate isomerase).
[^berg1981]: [[Berg 1981 - Diffusion-Driven Mechanisms of Protein Translocation on Nucleic Acids]], *Biochemistry* 20:6929-6948 (sliding, hopping and intersegment transfer; the faster-than-diffusion-controlled lac repressor-operator association modelled as a two-step process dominated by sliding, with salt-dependent search times, in the companion experimental papers).
[^blattner]: [[Blattner 1997 - The Complete Genome Sequence of Escherichia coli K-12]], *Science* (4,639,221 bp).
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA: Avogadro constant $6.022\,140\,76 \times 10^{23}$ mol⁻¹, exact since the 2019 SI.
