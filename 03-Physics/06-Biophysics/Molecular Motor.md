---
aliases:
  - Motor Protein
  - Molecular Machine
  - Mechanoenzyme
  - Moteur moléculaire
  - Protéine motrice
tags:
  - type/concept
  - domain/physics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[ATP]]"
  - "[[Work (Physics)]]"
  - "[[Kinematics]]"
  - "[[Cytoskeleton]]"
  - "[[Diffusion]]"
  - "[[Gibbs Free Energy]]"
related:
  - "[[Brownian Motion]]"
  - "[[Nonequilibrium Steady State]]"
  - "[[Detailed Balance]]"
  - "[[Brownian Ratchet]]"
  - "[[Oxidative Phosphorylation]]"
  - "[[Optical Tweezers]]"
  - "[[Kinetic Energy]]"
  - "[[Stokes' Law]]"
  - "[[Reynolds Number]]"
  - "[[Transition State Theory]]"
  - "[[DNA Replication]]"
  - "[[Transcription]]"
  - "[[Protein Family]]"
projects: []
sources:
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Biochemistry (Berg)]]"
  - "[[Physical Biology of the Cell (Phillips)]]"
  - "[[Svoboda 1994 - Force and Velocity Measured for Single Kinesin Molecules]]"
  - "[[Schnitzer 1997 - Kinesin Hydrolyses One ATP per 8-nm Step]]"
  - "[[Finer 1994 - Single Myosin Molecule Mechanics - Piconewton Forces and Nanometre Steps]]"
  - "[[Noji 1997 - Direct Observation of the Rotation of F1-ATPase]]"
  - "[[Wang 1998 - Force and Velocity Measured for Single Molecules of RNA Polymerase]]"
  - "[[Watt 2010 - Bioenergetic Cost of Making an Adenosine Triphosphate Molecule in Animal Mitochondria]]"
  - "[[Neuman 2004 - Optical Trapping]]"
  - "[[Biology 2e (OpenStax)]]"
  - "[[University Physics (OpenStax)]]"
  - "[[Watson 1953 - Molecular Structure of Nucleic Acids]]"
  - "[[Blattner 1997 - The Complete Genome Sequence of Escherichia coli K-12]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
---

# Molecular Motor

> [!abstract]
> A molecular motor is a protein machine that turns the free energy of ATP hydrolysis (or of an ion gradient) into directed motion against a load: kinesin walks 8 nm per ATP along microtubules, myosin pulls on actin, ATP synthase rotates, and polymerases move along DNA as they copy it, all with piconewton forces in a world dominated by thermal noise.

## Definition

A **molecular motor** is a protein or protein complex that couples a cycle of chemical reactions, usually ATP hydrolysis, to repeated mechanical displacements, moving along a track or rotating about an axis and doing [[Work (Physics)|work]] against a load.[^alberts16][^pboc] Three families recur:

- **Cytoskeletal motors**: myosins move along actin filaments, kinesins and dyneins along microtubules ([[Cytoskeleton]]).[^alberts16]
- **Rotary motors**: in ATP synthase, protons flowing through F₀ turn a shaft (the γ subunit) inside F₁, which makes ATP; isolated F₁ hydrolyzes ATP and turns the shaft itself.[^berg][^noji]
- **Nucleic-acid motors**: RNA polymerase moves along DNA as it transcribes, and an opposing force slows and stalls it like any other motor.[^wang]

A motor is characterized by its **step** (or angle), **stall force** (or torque), **speed** and **fuel per step**.

## Why it matters

- **Replication and transcription timing.** The time to copy a genome is its length divided by the number of forks times the fork speed; models of replication timing and transcription elongation are motor kinetics ([[DNA Replication]], [[Transcription]], Worked example).
- **Single-molecule data.** Optical-trap and fluorescence recordings of motors are stepping time series; step detection, dwell-time histograms and fluctuation analysis are computational problems ([[Kinematics]], [[Optical Tweezers]]).[^schnitzer][^neuman]
- **Gene families.** Myosins and kinesins each form families whose members share a motor domain and differ in the tails that bind cargo;[^alberts16] genome annotation classifies them by that domain ([[Protein Family]]).
- **Energy budgets.** Work per ATP and coupling ratios turn speeds into ATP consumption, to compare transport, contraction and copying with the cell's ATP supply ([[ATP]], [[Oxidative Phosphorylation]]).

## Core (L2)

### The energy scale: piconewtons, nanometres and kBT

ATP hydrolysis releases about 57 kJ/mol under cellular conditions,[^os64] that is $57\,000 / N_A = 9.47 \times 10^{-20}$ J = 94.7 pN·nm per molecule, about 22 $k_BT$ at 37 °C (code below). Motor forces are piconewtons and steps nanometres, so the work of a step, pN × nm, is of the same order as one ATP and only tens of times the thermal energy. Motors work in the regime of [[Brownian Motion]]: every step is a random event, and the chemistry must bias thermal fluctuations rather than overpower them. The work and efficiency of a single kinesin step are computed in [[Work (Physics)#Worked example]].

### Five motors, one table

| Motor | Track or axis | Direction | Step | Force or torque | Fuel |
|---|---|---|---|---|---|
| Kinesin-1 | microtubule | plus end (outward)[^alberts16] | 8 nm[^schnitzer] | moves against loads up to 5-6 pN[^svoboda] | 1 ATP per step[^schnitzer] |
| Myosin II | actin filament | plus end, like most myosins[^alberts16] | about 11 nm at low load[^finer] | 3-4 pN per molecule[^finer] | 1 ATP per cycle[^alberts16] |
| Cytoplasmic and ciliary dynein | microtubule | minus end (inward)[^alberts16] | not quoted here | not quoted here | ATP[^alberts16] |
| F₁ of ATP synthase | rotary shaft | one direction for synthesis, the other for hydrolysis | 3 ATP per turn, 120° per ATP on average[^berg][^watt] | over 40 pN·nm under high load[^noji] | ATP, or protons through F₀ |
| DNA and RNA polymerases | DNA template | along the template | 1 nucleotide, 0.34 nm[^watson] | force-velocity flat at low load (RNA polymerase)[^wang] | 1 (d)NTP per nucleotide, released as pyrophosphate[^berg] |

**Speed** is step size times cycles per second. A bacterial replication fork adds about 1000 nucleotides per second,[^os14] that is $1000 \times 0.34 = 340$ nm/s ([[Kinematics]]). For kinesin, an illustrative turnover of 100 ATP per second would give $100 \times 8 = 800$ nm/s.

### Processive or not

Kinesin-1 is **processive**: its two heads alternate on the microtubule, and it takes about 100 steps before letting go,[^schnitzer] a run of about 0.8 µm, so a single molecule can haul a vesicle. Myosin II is not: each head lets go of actin after every stroke, because ATP binding releases it,[^alberts16] so one molecule cannot carry cargo. Muscle myosin II works in thick filaments that hold many heads together.[^alberts16] The fraction of its cycle a head spends bound is its **duty ratio**; motors with low duty ratios must work in teams (Exercise 3). The cycle of a myosin head:[^alberts16]

```mermaid
flowchart LR
    A["Bound to actin<br/>no nucleotide"] -->|"ATP binds"| B["Released from actin<br/>ATP"]
    B -->|"ATP hydrolyzed:<br/>head cocked"| C["Cocked head<br/>ADP + Pi"]
    C -->|"binds actin weakly"| D["Weakly bound<br/>ADP + Pi"]
    D -->|"Pi released:<br/>power stroke"| E["Strongly bound<br/>ADP"]
    E -->|"ADP released"| A
```

### Efficiency and the stall-force bound

With tight coupling (one ATP per step of length $d$), the work per step $Fd$ cannot exceed $\Delta g$, the free energy of one ATP, so the stall force obeys $F_s \le \Delta g / d$:

- **Kinesin-1**: $94.7/8 = 11.8$ pN at most; measured stall about 5-6 pN,[^svoboda] so about 50 % of the ATP free energy becomes work at stall.
- **Myosin II**: $94.7/11 = 8.6$ pN at most, against measured forces of 3-4 pN.[^finer] Multiplying the largest force by the largest step (38.5 pN·nm, 41 %) overestimates the work, because the 11 nm step was measured at low load.
- **F₁**: a torque of 40 pN·nm through 120° does $40 \times 2\pi/3 = 84$ pN·nm per ATP, about 89 % of 94.7 pN·nm:[^noji] the rotary motor converts nearly all of its fuel's free energy. It also runs in reverse: driven by ATP hydrolysis, ATP synthase pumps protons instead of making ATP.[^alberts]

### No coasting: life at low Reynolds number

A 1 µm bead carried at 1 µm/s through water at 37 °C ($\eta = 0.6947$ mPa·s[^up147]) feels a drag $6\pi\eta r v = 0.0065$ pN ([[Stokes' Law]]), a thousandth of kinesin's stall force: in vitro, a motor's speed is set by its chemistry and the load, not by viscous drag on the cargo. The [[Kinetic Energy]] of a 100 kDa protein (an assumed mass) at 1 µm/s is $8 \times 10^{-35}$ J, $2 \times 10^{-14}\,k_BT$. Inertia plays no role ([[Reynolds Number]]): when the chemical cycle pauses, the motor and its cargo stop at once, and each step is a conformational change held in place by binding, not a push that coasts. Recordings therefore show flat dwells and sudden 8-nm jumps ([[Kinematics]]).

## Advanced (L3)

### Force-velocity curves and the rate-limiting step

A minimal cycle has a chemical step of rate $k_c$, unaffected by load, followed by a mechanical step whose rate is slowed by the work $F\delta$ added to its activation barrier ([[Transition State Theory]]): $k_m(F) = k_m^0 e^{-F\delta/k_BT}$, with $\delta$ the distance over which the load acts. The speed is

$$v(F) = \frac{d}{1/k_c + 1/k_m(F)} .$$

> [!tip] In plain words
> The time for one cycle is the chemical time plus the mechanical time, and the speed is the step length $d$ divided by this total. The load $F$ lengthens only the mechanical part.

If the mechanical step limits the cycle, even small loads slow the motor: kinesin's speed falls roughly linearly with load.[^svoboda] If chemistry limits it, the speed stays flat until large loads: RNA polymerase's force-velocity curves differ in shape from those of myosin and kinesin, which shows that the steps limiting transcription at low load do not generate movement.[^wang] Power $P = Fv$ peaks well below stall, while the work per ATP, $Fd$, keeps rising up to stall.

![[motor-force-velocity-power.svg]]

### Coupling, and counting fuel with fluctuations

Under load, kinesin might take fewer steps per ATP (loose coupling);[^svoboda] near zero load it takes one 8-nm step per ATP, which Schnitzer and Block inferred from the statistics of step intervals and speed fluctuations.[^schnitzer] The tool is the **randomness parameter** $r = \lim_{t\to\infty} \mathrm{Var}[x(t)] / (d\,\langle x(t) \rangle)$: a cycle with one rate-limiting exponential step gives $r = 1$, a cycle of $n$ equal sequential steps gives $r = 1/n$ (Exercise 4). Measured as a function of ATP concentration, $r$ counts the hidden steps of the cycle.

### Motors are nonequilibrium machines

At fixed ATP, ADP and phosphate concentrations, a motor cycles in one direction forever: a [[Nonequilibrium Steady State]] whose net flux around the cycle breaks [[Detailed Balance]]. Thermal motion alone cannot drive it: rectified fluctuations do work only when free energy is spent ([[Brownian Ratchet]]). As the load approaches the thermodynamic bound $\Delta g/d$, the net flux vanishes; beyond it a tightly coupled motor would run backward and synthesize ATP, which is exactly what ATP synthase does when the proton gradient drives it ([[Oxidative Phosphorylation]]).[^alberts]

## Mathematical representation

- **Fuel**: $\Delta g = \Delta G_m / N_A$, with $\Delta G_m$ in J/mol and $N_A$ the Avogadro constant;[^nist] 1 pN·nm $= 10^{-21}$ J.
- **Efficiency**: linear motor $\eta = Fd/(n\,\Delta g)$ for $n$ fuel molecules per step $d$; rotary motor $\eta = \tau\,\Delta\phi/(n\,\Delta g)$ for torque $\tau$ through angle $\Delta\phi$.
- **Stall bound**: $F_s \le n\,\Delta g/d$; torque $\tau_s \le n\,\Delta g/\Delta\phi$.
- **Speed and power**: $v = d\,k_\text{cycle}$; $P = Fv$; for a linear force-velocity law $v = v_0(1 - F/F_s)$, $P$ is maximal at $F_s/2$ with $P_\text{max} = v_0 F_s/4$.
- **Kinetic model**: $v(F) = d/\left(1/k_c + 1/(k_m^0 e^{-F\delta/k_BT})\right)$.
- **Randomness**: if a cycle is $n$ sequential exponential steps of equal rate, its duration has coefficient of variation $1/\sqrt{n}$, and for a renewal process $\mathrm{Var}[N(t)]/\langle N(t)\rangle \to \mathrm{CV}^2$, so $r = 1/n$.
- **Duty ratio** $f$: the probability that none of $N$ independent heads is bound is $(1 - f)^N$.

## Computational representation

The energy bookkeeping of the table, with ATP's cellular free energy and CODATA constants:

```python
import math

N_A = 6.02214076e23                       # 1/mol
KT = 1.380649e-23 * 310.15 * 1e21         # thermal energy at 37 C, pN nm
DG_ATP = 57e3 / N_A * 1e21                # about 57 kJ/mol in a cell, in pN nm per ATP

print(f"dG_ATP = {DG_ATP:.1f} pN nm = {DG_ATP / KT:.1f} kBT")
work = {                                  # mechanical work per ATP, pN nm
    "kinesin-1: 6 pN x 8 nm": 6 * 8,
    "myosin II: 3.5 pN x 11 nm (upper bound)": 3.5 * 11,
    "F1-ATPase: 40 pN nm x 120 degrees": 40 * 2 * math.pi / 3,
}
for name, w in work.items():
    print(f"{name:40s} W = {w:5.1f} pN nm, efficiency <= {w / DG_ATP:.0%}")
for name, d in (("kinesin-1", 8.0), ("myosin II", 11.0)):
    print(f"{name}: thermodynamic bound on stall force dG/d = {DG_ATP / d:.1f} pN")
```

```text
dG_ATP = 94.7 pN nm = 22.1 kBT
kinesin-1: 6 pN x 8 nm                   W =  48.0 pN nm, efficiency <= 51%
myosin II: 3.5 pN x 11 nm (upper bound)  W =  38.5 pN nm, efficiency <= 41%
F1-ATPase: 40 pN nm x 120 degrees        W =  83.8 pN nm, efficiency <= 89%
kinesin-1: thermodynamic bound on stall force dG/d = 11.8 pN
myosin II: thermodynamic bound on stall force dG/d = 8.6 pN
```

The two-step kinetic model of the Advanced section, with invented rates chosen to mimic a load-sensitive walker and a chemistry-limited polymerase (the curves of the figure):

```python
import math

KT = 4.28                                   # pN nm at 37 C

def speed(f: float, d: float, k_chem: float, k_mech0: float, delta: float) -> float:
    """Speed (nm/s) of a two-step cycle: a load-independent chemical step (rate k_chem)
    then a mechanical step slowed by the load f: k_mech = k_mech0 * exp(-f * delta / kT)."""
    k_mech = k_mech0 * math.exp(-f * delta / KT)
    return d / (1.0 / k_chem + 1.0 / k_mech)

# invented parameters: (step d nm, k_chem 1/s, k_mech0 1/s, load distance delta nm)
mech_limited = (8.0, 100.0, 1000.0, 3.0)    # kinesin-like: the load slows the rate-limiting step
chem_limited = (0.34, 50.0, 1e4, 0.34)      # polymerase-like: chemistry limits at low load
v0m, v0c = speed(0, *mech_limited), speed(0, *chem_limited)
for f in (0, 2, 4, 6, 8, 20):
    vm, vc = speed(f, *mech_limited), speed(f, *chem_limited)
    print(f"F = {f:2d} pN: mech-limited v/v0 = {vm / v0m:.2f} (power {f * vm:5.0f} pN nm/s), "
          f"chem-limited v/v0 = {vc / v0c:.2f}")
best = max((f / 10 for f in range(0, 101)), key=lambda f: f * speed(f, *mech_limited))
print(f"mech-limited: v0 = {v0m:.0f} nm/s, maximum power at F = {best:.1f} pN")
```

```text
F =  0 pN: mech-limited v/v0 = 1.00 (power     0 pN nm/s), chem-limited v/v0 = 1.00
F =  2 pN: mech-limited v/v0 = 0.78 (power  1138 pN nm/s), chem-limited v/v0 = 1.00
F =  4 pN: mech-limited v/v0 = 0.41 (power  1207 pN nm/s), chem-limited v/v0 = 1.00
F =  6 pN: mech-limited v/v0 = 0.14 (power   623 pN nm/s), chem-limited v/v0 = 1.00
F =  8 pN: mech-limited v/v0 = 0.04 (power   227 pN nm/s), chem-limited v/v0 = 1.00
F = 20 pN: mech-limited v/v0 = 0.00 (power     0 pN nm/s), chem-limited v/v0 = 0.98
mech-limited: v0 = 727 nm/s, maximum power at F = 3.1 pN
```

This minimal model has no backward steps, so its speed only approaches zero; a true stall needs reverse transitions, which are what make the thermodynamic bound appear.

## Worked example

> [!example] The energy budget of transport and replication
> 1. **Fuel unit.** One ATP ≈ 94.7 pN·nm in a cell (code above).
> 2. **A trip down an axon.** For an assumed axon of 1 m, a kinesin needs $1\ \text{m} / 8\ \text{nm} = 1.25 \times 10^8$ steps, hence $1.25 \times 10^8$ ATP, about $1.2 \times 10^{-11}$ J. At an illustrative 800 nm/s the trip takes $1.25 \times 10^6$ s, about 14 days, and with about 100 steps per run[^schnitzer] the cargo needs on the order of $10^6$ successive motor runs (rebinding, or teams of motors). By diffusion the same protein would need centuries ([[Diffusion]]).
> 3. **Copying the *E. coli* chromosome.** Its 4,639,221 bp[^blattner] are replicated by two forks moving away from a single origin, each adding about 1000 nucleotides per second:[^os14] $4{,}639{,}221 / (2 \times 1000) \approx 2300$ s, about 39 min.
> 4. **Fuel for copying.** Both strands are synthesized, $2 \times 4{,}639{,}221 \approx 9.3 \times 10^6$ dNTPs; each releases pyrophosphate, whose hydrolysis spends a second phosphoanhydride bond,[^berg] so about $1.9 \times 10^7$ ATP equivalents for polymerization alone (helicase, primers and proofreading come on top).
> 5. **Compare.** One kinesin trip down a 1 m axon spends about 7 times the polymerization cost of copying a bacterial genome. Long-distance transport is expensive, but only motors make it possible at all.

## Common misconceptions

> [!warning] "A motor pushes its cargo forward and the cargo coasts"
> Inertia is negligible at this scale: the kinetic energy of a motor is about $10^{-14}\,k_BT$. Every displacement is produced and held by the chemical cycle; when the cycle pauses, motion stops instantly.

> [!warning] "Motors run on thermal energy"
> Motors use thermal fluctuations, but net work requires spending free energy: without the ATP chemical potential difference, forward and backward steps would balance ([[Detailed Balance]], [[Brownian Ratchet]]). A motor is a device for biasing noise, paid for in ATP.

> [!warning] "Stall force times step size is the efficiency while moving"
> At stall the motor does not move, and the work per ATP is largest there; at the load of maximal power, efficiency is lower. Multiplying the largest force by the largest step, measured under different loads, overestimates the work (the myosin row above).

> [!warning] "Polymerases are enzymes, not motors"
> They are both: an RNA polymerase moving along DNA can be slowed and stalled by an opposing force, and its force-velocity curve is measured like a kinesin's.[^wang]

## Exercises

> [!question] Exercise 1 (L2)
> What is the largest torque F₁ could produce with one ATP (94.7 pN·nm) per 120°? Compare with the measured torque of over 40 pN·nm.[^noji]

> [!success]- Solution
> $\tau_\text{max} = \Delta g/\Delta\phi = 94.7/(2\pi/3) = 45$ pN·nm. The measured torque is within about 10 % of this bound: F₁ works near thermodynamic perfection, unlike kinesin at about 50 %.

> [!question] Exercise 2 (L2)
> A kinesin takes about 100 steps of 8 nm per run.[^schnitzer] With an illustrative turnover of 100 ATP/s, give its speed, run length and run duration. How many runs would carry a vesicle 1 cm along an axon?

> [!success]- Solution
> Speed $8 \times 100 = 800$ nm/s; run length $100 \times 8 = 800$ nm; duration $100/100 = 1$ s. Runs: $10^{-2}\ \text{m} / 8 \times 10^{-7}\ \text{m} = 12{,}500$. Processivity is long on a molecular scale and short on a cellular one: cargoes are handed between motors or carried by several at once.

> [!question] Exercise 3 (L3)
> A non-processive head is bound for a fraction $f = 0.05$ of its cycle (assumed duty ratio). How many independent heads keep at least one bound 95 % of the time? Why does kinesin manage with two?

> [!success]- Solution
> Need $(1 - f)^N \le 0.05$: $N \ge \ln 0.05 / \ln 0.95 = 58.4$, so 59 heads. Kinesin's two heads are not independent: their cycles are coordinated so that one stays bound while the other moves, and each head spends a large fraction of the cycle attached. High duty ratio and coordination make a single molecule processive; a low duty ratio and many heads suit a muscle, which needs fast sliding and large collective force.

> [!question] Exercise 4 (L3, Python)
> Simulate a motor whose 10 ms cycle (8 nm per cycle) is made of $n = 1, 2, 3$ sequential exponential substeps of equal rate, run 2000 trajectories for 1 s, and compute the randomness parameter. How does this let experiments count hidden steps?

> [!success]- Solution
> ```python
> import random
> import statistics
>
>
> def run(n_substeps: int, rate: float, t_end: float, rng: random.Random, d: float = 8.0) -> float:
>     """Position after t_end of a motor whose cycle is n sequential exponential substeps."""
>     t, x = 0.0, 0.0
>     while True:
>         t += sum(rng.expovariate(rate) for _ in range(n_substeps))
>         if t > t_end:
>             return x
>         x += d
>
>
> rng = random.Random(3)
> for n in (1, 2, 3):
>     xs = [run(n, 100.0 * n, 1.0, rng) for _ in range(2000)]   # mean cycle time 10 ms
>     m, v = statistics.fmean(xs), statistics.pvariance(xs)
>     print(f"{n} substep(s): mean {m:6.1f} nm/s, randomness r = var/(d*mean) = {v / (8.0 * m):.2f}")
> ```
> ```text
> 1 substep(s): mean  800.3 nm/s, randomness r = var/(d*mean) = 1.04
> 2 substep(s): mean  796.4 nm/s, randomness r = var/(d*mean) = 0.52
> 3 substep(s): mean  796.7 nm/s, randomness r = var/(d*mean) = 0.35
> ```
> The mean speed is the same in all three cases, but the fluctuations shrink as $1/n$: more substeps make the cycle more regular. Measuring $r$ while varying ATP concentration (which changes the rate of the ATP-binding substep only) reveals how many steps the cycle contains and how many ATP each 8-nm advance uses, the logic of the 1997 kinesin experiment.[^schnitzer]

> [!question] Exercise 5 (L3)
> Model kinesin with a linear force-velocity law, $v_0 = 800$ nm/s (illustrative) and $F_s = 6$ pN. Find the load of maximal power, that power in watts, and the efficiency at that load with one ATP per 8 nm.

> [!success]- Solution
> $P = Fv_0(1 - F/F_s)$ peaks at $F_s/2 = 3$ pN with $v = 400$ nm/s: $P_\text{max} = 1200$ pN·nm/s $= 1.2 \times 10^{-18}$ W. Fuel use: $400/8 = 50$ ATP/s $\times\ 94.7 = 4735$ pN·nm/s, so efficiency $1200/4735 \approx 25$ %, half the 50 % reached at stall, where the power is zero.

## Mastery checklist

- [ ] 1 Recognized: I can name the main motor families, their tracks, directions and fuel.
- [ ] 2 Understood: I can explain step size, stall force, speed, processivity and efficiency, and why motors operate at low Reynolds number near $k_BT$.
- [ ] 3 Practiced: I can compute work per step, efficiency and stall bounds, and simulate stepping to obtain speeds and randomness parameters.
- [ ] 4 Applied: I estimated a real energy or time budget (axonal transport, genome replication) from published step sizes, speeds and coupling ratios.
- [ ] 5 Explained: I can explain force-velocity shapes in terms of rate-limiting steps, tight versus loose coupling, and why motors are nonequilibrium steady states that can run backward.

## References

[^alberts16]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of the cytoskeleton and motor proteins (myosins on actin, kinesins and dyneins on microtubules, their directions, families sharing a motor domain with different tails, the myosin ATPase cycle, thick filaments of muscle) (chapter number not verified in the source note).
[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of energy conversion (ATP synthase run in reverse pumps protons using ATP).
[^pboc]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), treatment of molecular motors (chapter not verified).
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of ATP synthase (F₀ and F₁, rotation of the γ subunit, three ATP per turn) and of DNA polymerase (each added nucleotide releases pyrophosphate, whose hydrolysis drives synthesis).
[^watt]: [[Watt 2010 - Bioenergetic Cost of Making an Adenosine Triphosphate Molecule in Animal Mitochondria]], *PNAS* 107:16823-16827 (one turn of the c ring makes 3 ATP).
[^noji]: [[Noji 1997 - Direct Observation of the Rotation of F1-ATPase]], *Nature* 386:299-302 (rotation of the γ subunit observed directly; torque over 40 pN·nm under high load).
[^svoboda]: [[Svoboda 1994 - Force and Velocity Measured for Single Kinesin Molecules]], *Cell* 77:773-784 (velocity falls linearly with load; motion against loads up to 5-6 pN; possible loose coupling under load).
[^schnitzer]: [[Schnitzer 1997 - Kinesin Hydrolyses One ATP per 8-nm Step]], *Nature* 388:386-390 (8-nm steps, about 100 steps per run, one ATP per step near zero load, from step and speed statistics).
[^finer]: [[Finer 1994 - Single Myosin Molecule Mechanics - Piconewton Forces and Nanometre Steps]], *Nature* 368:113-119 (steps averaging 11 nm at low load; force transients of 3-4 pN).
[^wang]: [[Wang 1998 - Force and Velocity Measured for Single Molecules of RNA Polymerase]], *Science* 282:902-907 (RNA polymerase as a motor; force-velocity curves distinct from myosin and kinesin; rate-limiting steps at low load do not generate movement).
[^neuman]: [[Neuman 2004 - Optical Trapping]], *Review of Scientific Instruments* 75:2787-2809 (optical traps measuring forces and displacements of single molecules).
[^os64]: [[Biology 2e (OpenStax)]], section 6.4 "ATP: Adenosine Triphosphate" (about −57 kJ/mol for ATP hydrolysis in a living cell).
[^os14]: [[Biology 2e (OpenStax)]], ch. 14 "DNA Structure and Function" (replication of the *E. coli* chromosome from a single origin in both directions, about 1000 nucleotides added per second).
[^up147]: [[University Physics (OpenStax)]], Volume 1, ch. 14 "Fluid Mechanics", §14.7 "Viscosity and Turbulence" (Table 14.4: viscosity of water at 37 °C).
[^watson]: [[Watson 1953 - Molecular Structure of Nucleic Acids]], *Nature* (adjacent bases 3.4 Å apart along the helix axis).
[^blattner]: [[Blattner 1997 - The Complete Genome Sequence of Escherichia coli K-12]], *Science* (4,639,221 bp).
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA values of the Avogadro and Boltzmann constants (exact).
