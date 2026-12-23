---
aliases:
  - Reversibility
  - Irreversible Process
  - Quasi-Static Process
  - Quasistatic Process
  - Transformation réversible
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
  - "[[Laws of Thermodynamics]]"
  - "[[Thermodynamic Entropy]]"
  - "[[Internal Energy]]"
  - "[[Work (Physics)]]"
  - "[[Ideal Gas Law]]"
related:
  - "[[Helmholtz Free Energy]]"
  - "[[Gibbs Free Energy]]"
  - "[[Heat]]"
  - "[[Molecular Motor]]"
  - "[[Nonequilibrium Steady State]]"
  - "[[Calorimetry]]"
  - "[[Optical Tweezers]]"
  - "[[Molecular Dynamics Simulation]]"
projects: []
sources:
  - "[[University Physics (OpenStax)]]"
  - "[[Biology 2e (OpenStax)]]"
  - "[[Schnitzer 1997 - Kinesin Hydrolyses One ATP per 8-nm Step]]"
  - "[[Svoboda 1994 - Force and Velocity Measured for Single Kinesin Molecules]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
  - "[[Jarzynski 1997 - Nonequilibrium Equality for Free Energy Differences]]"
---

# Reversible Process

> [!abstract]
> A reversible process is an idealized, infinitely slow change that can be undone without leaving any trace in the universe; every real process is irreversible, produces entropy and wastes some of the work it could have delivered, which is why motors and pumps release heat.

## Definition

A **quasi-static process** is one that proceeds so slowly that the system passes through a continuous sequence of equilibrium states.[^up34] A **reversible process** is one after which the system and its surroundings can both be returned exactly to their initial states by following the reverse path.[^up41] Being quasi-static is a necessary condition for reversibility, but not a sufficient one: a quasi-static process with friction or another dissipative force is still irreversible.[^up34][^up41] Every other process is **irreversible**, and almost all real processes are.[^up41] The entropy of the universe is unchanged by a reversible process and increases in an irreversible one.[^up46]

## Why it matters

- **State functions are computed on reversible paths.** The entropy and free-energy changes of a real, irreversible process are obtained along an imagined reversible path between the same end states ([[Thermodynamic Entropy]]). Free-energy calculations in molecular simulation use the same trick: an artificial, slow path between two states ([[Helmholtz Free Energy]], [[Molecular Dynamics Simulation]]).
- **An upper bound on work.** The free energy released by ATP hydrolysis bounds the work a motor or pump can deliver per cycle; motor efficiencies are fractions of this reversible limit ([[Molecular Motor]]).
- **Equilibrium analysis needs reversible data.** Fitting a melting curve or a calorimetry trace with an equilibrium model ([[Van 't Hoff Equation]], [[Two-State Model]]) is valid only if the transition is reversible on the time scale of the experiment ([[Calorimetry]]).
- **Speed costs heat.** A cell runs every process at a finite rate, so it produces entropy continuously and exports heat ([[Nonequilibrium Steady State]]).

## Core (L2)

### Three kinds of process

| Process | Condition | Examples |
|---|---|---|
| Quasi-static | the system is at equilibrium at every instant, so the path can be drawn on a $P$-$V$ diagram | a piston moved very slowly |
| Reversible | quasi-static **and** no dissipation: no friction, no heat flow across a finite temperature difference | frictionless, infinitely slow isothermal compression; ice melting at 0 °C in surroundings at 0 °C |
| Irreversible | anything else | free expansion of a gas into vacuum,[^up41] heat flowing from a hot tube to a cold bench, mixing, friction, a reaction relaxing toward equilibrium |

```mermaid
flowchart TD
    A["A process"] --> B{"Is the system at equilibrium<br/>at every instant?"}
    B -->|no| I["irreversible<br/>(free expansion, fast mixing)"]
    B -->|yes: quasi-static| C{"Any dissipation?<br/>friction, heat across finite ΔT"}
    C -->|yes| J["quasi-static but irreversible"]
    C -->|no| R["reversible: ΔS_univ = 0"]
```

The test is always the entropy of the universe: $\Delta S_{\text{univ}} = 0$ for a reversible process, $> 0$ for an irreversible one.[^up46] Equivalently, the Clausius inequality $dS \geq \delta Q/T$ becomes an equality only on reversible paths ([[Laws of Thermodynamics#Deeper (L2)]]).

### Reversibility gives the maximum work

Take $n$ moles of ideal gas in contact with a bath at temperature $T$, and let it expand from $V_1$ to $V_2$. The work done **by** the gas is the area under the external pressure ([[Work (Physics)]], [[Ideal Gas Law]]); this vault's first law counts work done **on** the system, $W = -W_{\text{by}}$ ([[Laws of Thermodynamics]]).

- **Reversible:** $P_{\text{ext}}$ stays equal to the gas pressure $nRT/V$, so $W_{\text{by}}^{\text{rev}} = nRT\ln(V_2/V_1)$.
- **One stage:** $P_{\text{ext}}$ drops at once to the final pressure $P_2 = nRT/V_2$, so $W_{\text{by}} = P_2(V_2 - V_1) = nRT(1 - V_1/V_2)$.

![[reversible-isothermal-expansion-work.svg]]

For 1 mol at 37 °C doubling its volume, the reversible path yields 1787.4 J, one stage 1289.4 J, four stages 1641.1 J (code below). Where does the missing work go? The gas ends in the same state in every case, so $\Delta U = 0$ and the gas takes from the bath exactly the heat it delivers as work: $Q = W_{\text{by}}$. Its entropy change is a state function, $\Delta S_{\text{sys}} = nR\ln(V_2/V_1) = W_{\text{by}}^{\text{rev}}/T$, while the bath loses $Q/T$. Hence

$$\Delta S_{\text{univ}} = \frac{W_{\text{by}}^{\text{rev}} - W_{\text{by}}}{T} \geq 0 \quad\Longrightarrow\quad W_{\text{by}} \leq W_{\text{by}}^{\text{rev}}, \qquad W_{\text{lost}} = T\,\Delta S_{\text{univ}}.$$

> [!tip] In plain words
> Entropy produced is the missing work divided by the temperature. It cannot be negative, so no path beats the reversible one. If the best possible is 1000 J and only 700 J are obtained at 300 K, 1 J/K of entropy is produced.

The work not obtained is exactly $T$ times the entropy produced: 498.1 J and 1.606 J/K for one stage. Run in reverse, the reversible path is also the compression that costs the **least** work.

**The general statement.** For any process of a closed system in contact with a bath at $T$, the Clausius inequality gives $Q \leq T\Delta S$, and the first law $\Delta U = Q + W$ gives

$$W_{\text{by}} = Q - \Delta U \leq T\Delta S - \Delta U = -\Delta(U - TS) = -\Delta F,$$

with equality only for a reversible process: the decrease of the [[Helmholtz Free Energy]] is the maximum work at constant temperature. At constant temperature and pressure, the same argument bounds the work other than expansion work by $-\Delta G$ ([[Gibbs Free Energy]]).

> [!tip] In plain words
> The work delivered is the heat taken in, minus what the system keeps. The second law caps the heat at $T\Delta S$, so the work is capped too. That cap, regrouped, is the drop in $F = U - TS$.

### Bio: why motors and pumps dissipate heat

A molecular motor turns chemical free energy into mechanical work at the constant temperature of the cell. It is not a heat engine: no cyclic device can convert heat from a single reservoir entirely into work (Kelvin statement of the second law),[^up4] so the Carnot efficiency, which needs two temperatures, is irrelevant. The bound is the free energy of the fuel, and per cycle

$$-\Delta G_{\text{fuel}} = W_{\text{mech}} + Q_{\text{diss}}, \qquad Q_{\text{diss}} = T\,\Delta S_{\text{univ}} \geq 0.$$

> [!tip] In plain words
> The free energy given by the fuel splits into useful mechanical work and dissipated energy. The second part can be small but never negative, so the work never exceeds what the fuel provides. With 100 units of fuel and 60 of work, 40 are dissipated.

**Kinesin.** It advances in 8-nm steps along a microtubule and hydrolyzes one ATP per step;[^schnitzer] single molecules move against loads up to 5 to 6 pN.[^svoboda] In a living cell ATP hydrolysis releases about 57 kJ/mol,[^os64] that is $57\,000/N_A = 9.47 \times 10^{-20}$ J $= 94.7$ pN nm per molecule, or 22.1 $k_BT$ at 37 °C ($N_A$ and $k_B$ exact[^nist]; code below). Against a load $f$, each step does $8f$ pN nm of work:

| Load | Work per step | Heat per step | Fraction of ATP free energy turned into work |
|---:|---:|---:|---:|
| 0 pN | 0 | ≥ 94.7 pN nm | 0 % |
| 3 pN | 24 pN nm | ≥ 70.7 pN nm | ≤ 25 % |
| 6 pN | 48 pN nm | ≥ 46.7 pN nm | ≤ 51 % |

A reversible motor would stop only when the work per step equals the free energy per ATP, at $94.7/8 = 11.8$ pN. Real kinesin stops near half that load, so it never operates close to reversibility, and an unloaded motor turns all of its fuel into heat. (If, under load, a step were sometimes missed per ATP, as Svoboda and Block suggested,[^svoboda] the efficiency would be lower still.)

**Pumps.** The sodium-potassium pump is driven by ATP hydrolysis.[^os64] Per cycle, the heat released is $-\Delta G_{\text{ATP}} - \Delta G_{\text{transport}} \geq 0$, where $\Delta G_{\text{transport}}$ is the free energy stored in the ion gradients. The pump approaches reversibility only when the stored free energy approaches that of ATP, which is exactly where its net turnover stops. A pump that pumps dissipates, and at steady state the heat released per second is the turnover rate times $-\Delta G_{\text{cycle}}$.

## Advanced (L3)

- **Dissipation falls in proportion to slowness.** In the staged expansion, the lost work times the number of stages tends to a constant, $nRT(\ln 2)^2/2 = 619.5$ J (table below, and Exercise 4): halving the speed halves the waste. Reversibility is the limit of zero speed, where the power delivered is also zero, so a real motor or pump trades efficiency against speed.
- **Reversible on the time scale of the measurement.** A melting transition can be treated as reversible when molecules relax much faster than the temperature changes: heating and cooling curves superimpose, and a second calorimetric scan reproduces the first. Hysteresis between heating and cooling, or a peak that disappears on rescan (aggregation after unfolding), means equilibrium models do not apply ([[Calorimetry]], [[Van 't Hoff Equation]]).
- **Two meanings of "reversible reaction".** A chemist calls $\mathrm{A \rightleftharpoons B}$ reversible because it runs both ways. Thermodynamically, it proceeds reversibly only infinitely close to equilibrium, where $\Delta G \to 0$. Relaxing from far away at constant $T$ and $P$, it produces $\Delta S_{\text{univ}} = -\Delta G/T > 0$ ([[Laws of Thermodynamics#Deeper (L2)]]): the free energy is released as heat unless coupled to another process ([[Chemical Equilibrium]]).

## Frontier (M1)

**Work fluctuates.** Pulling a single RNA hairpin or protein open with [[Optical Tweezers]], or pulling a ligand out of a pocket in a steered simulation, gives a different work $W$ at each repetition. Started from equilibrium, the second law holds on average: $\langle W\rangle \geq \Delta F$, with equality only for infinitely slow pulling. Jarzynski showed that an exponential average recovers the equilibrium free energy from finite-time, irreversible repetitions:[^jarzynski]

$$\left\langle e^{-W/k_BT}\right\rangle = e^{-\Delta F/k_BT}.$$

> [!tip] In plain words
> Turn each measured work $W$ into $e^{-W/k_BT}$, average over the repetitions (the angle brackets), then convert that average back into an energy: it is $\Delta F$. Low values of $W$ weigh much more than high ones, which offsets the work wasted along the way.

The catch is statistical: the average is dominated by rare repetitions with low work. If $W$ is Gaussian with standard deviation $\sigma$, the equality gives $\Delta F = \langle W\rangle - \sigma^2/2k_BT$, so the mean dissipated work is $\sigma^2/2k_BT$; when it is many $k_BT$, few repetitions give a biased estimate (Exercise 6). Free-energy methods for simulation therefore either stay close to reversible (slow, equilibrium sampling) or use many fast repetitions.

## Mathematical representation

- **Second law:** $dS \geq \delta Q/T$; $\Delta S_{\text{univ}} \geq 0$, with $= 0$ if and only if the process is reversible.
- **Quasi-static criterion** (order of magnitude): the time over which conditions change, $\tau_{\text{process}}$, is much longer than the relaxation time of the system, $\tau_{\text{relax}}$.
- **Isothermal ideal gas, $V_1 \to V_2$:** $W_{\text{by}}^{\text{rev}} = nRT\ln(V_2/V_1)$; $N$ stages with equal volume ratios, each against the final pressure of the stage: $W_{\text{by}}^{(N)} = N\,nRT\left[1 - (V_1/V_2)^{1/N}\right] \to W_{\text{by}}^{\text{rev}}$.
- **Lost work:** $W_{\text{lost}} = W_{\text{by}}^{\text{rev}} - W_{\text{by}} = T\Delta S_{\text{univ}}$.
- **Maximum work:** $W_{\text{by}} \leq -\Delta F$ (constant $T$); $W_{\text{other,by}} \leq -\Delta G$ (constant $T$ and $P$).
- **Free-energy transducer:** $-\Delta G_{\text{fuel}} = W + Q_{\text{diss}}$, efficiency $\eta = W/(-\Delta G_{\text{fuel}}) \leq 1$; thermodynamic stall force $f_{\text{stall}} = -\Delta G_{\text{fuel}}/d$ for step $d$.
- **Jarzynski:** $\langle e^{-\beta W}\rangle = e^{-\beta\Delta F}$, $\beta = 1/k_BT$; by Jensen's inequality it implies $\langle W\rangle \geq \Delta F$.

## Computational representation

```python
import math

R = 8.314462618  # J/(mol K), CODATA (exact)


def reversible_work(n: float, T: float, V1: float, V2: float) -> float:
    """Work done BY an ideal gas in a reversible isothermal expansion from V1 to V2."""
    return n * R * T * math.log(V2 / V1)


def staged_work(n: float, T: float, V1: float, V2: float, stages: int) -> float:
    """Work done BY the gas when the external pressure drops in `stages` sudden steps,
    each time to the final pressure of the stage (equal volume ratios per stage)."""
    volumes = [V1 * (V2 / V1) ** (k / stages) for k in range(stages + 1)]
    return sum(n * R * T / b * (b - a) for a, b in zip(volumes, volumes[1:]))


n, T, V1, V2 = 1.0, 310.15, 1.0, 2.0           # 1 mol at 37 C, volume doubled
w_rev = reversible_work(n, T, V1, V2)
print(f"reversible: W_by = {w_rev:.1f} J")
for stages in (1, 2, 4, 10, 100, 1000):
    w = staged_work(n, T, V1, V2, stages)
    lost = w_rev - w                           # = T * dS_universe
    print(f"{stages:5d} stages: W_by = {w:7.1f} J, lost = {lost:6.1f} J, "
          f"dS_univ = {lost / T:6.3f} J/K, stages x lost = {stages * lost:6.1f} J")

# kinesin: free energy per ATP versus work per 8-nm step
NA, kB = 6.02214076e23, 1.380649e-23           # exact SI values
dG_atp = 57e3                                  # J/mol released by ATP hydrolysis in a cell
per_atp = dG_atp / NA * 1e21                   # J -> pN nm (1 pN nm = 1e-21 J)
kT = kB * 310.15 * 1e21
step = 8.0                                     # nm per ATP
print(f"\nper ATP: {per_atp:.1f} pN nm = {per_atp / kT:.1f} kT; "
      f"stall force if reversible: {per_atp / step:.1f} pN")
for load in (0.0, 3.0, 6.0):
    work = load * step
    print(f"load {load:.0f} pN: work {work:4.0f} pN nm, heat >= {per_atp - work:4.1f} pN nm, "
          f"efficiency <= {work / per_atp:.0%}")
```

```text
reversible: W_by = 1787.4 J
    1 stages: W_by =  1289.4 J, lost =  498.1 J, dS_univ =  1.606 J/K, stages x lost =  498.1 J
    2 stages: W_by =  1510.6 J, lost =  276.9 J, dS_univ =  0.893 J/K, stages x lost =  553.7 J
    4 stages: W_by =  1641.1 J, lost =  146.3 J, dS_univ =  0.472 J/K, stages x lost =  585.2 J
   10 stages: W_by =  1726.9 J, lost =   60.5 J, dS_univ =  0.195 J/K, stages x lost =  605.4 J
  100 stages: W_by =  1781.3 J, lost =    6.2 J, dS_univ =  0.020 J/K, stages x lost =  618.1 J
 1000 stages: W_by =  1786.8 J, lost =    0.6 J, dS_univ =  0.002 J/K, stages x lost =  619.3 J

per ATP: 94.7 pN nm = 22.1 kT; stall force if reversible: 11.8 pN
load 0 pN: work    0 pN nm, heat >= 94.7 pN nm, efficiency <= 0%
load 3 pN: work   24 pN nm, heat >= 70.7 pN nm, efficiency <= 25%
load 6 pN: work   48 pN nm, heat >= 46.7 pN nm, efficiency <= 51%
```

## Worked example

> [!example] There and back again: an irreversible cycle leaves a trace
> 1 mol of ideal gas at 37 °C expands from $V$ to $2V$ in one stage, then is pushed back to $V$ in one stage.
>
> 1. **Expansion** against $P_2 = RT/2V$: $W_{\text{by}} = P_2 \cdot V = RT/2 = 1289.4$ J ($RT = 2578.7$ J).
> 2. **Compression** against $P_1 = RT/V$ (the external pressure must reach the final pressure): work done on the gas $= P_1 \cdot V = RT = 2578.7$ J.
> 3. **Balance.** The gas is back in its initial state ($\Delta U = 0$, $\Delta S_{\text{sys}} = 0$), but the surroundings supplied a net 1289.4 J of work and the bath received 1289.4 J of heat: $\Delta S_{\text{univ}} = 1289.4/310.15 = 4.157$ J/K $= R/2$.
> 4. **Reversible comparison.** Along the reversible path, expansion yields $RT\ln 2$ and compression costs exactly $RT\ln 2$: net work zero, net heat zero, no trace. Only the reversible cycle can be undone.

## Common misconceptions

> [!warning] "Quasi-static means reversible"
> A slow process can still dissipate: a piston that rubs converts work into heat at any speed. Quasi-static is necessary for reversibility, not sufficient.[^up34]

> [!warning] "A reversible reaction is a reversible process"
> Chemical reversibility means the reaction can run both ways. Thermodynamic reversibility means no entropy is produced, which happens only at equilibrium ($\Delta G \to 0$). A reaction relaxing toward equilibrium is irreversible even though it is "reversible" in the chemist's sense.

> [!warning] "In an irreversible process the entropy of the system increases"
> The entropy of the **universe** increases. The system's own entropy may fall: a gas compressed irreversibly while in contact with a bath ends with lower entropy, and the bath gains more.

> [!warning] "Molecular motors are limited by the Carnot efficiency"
> Carnot's limit concerns engines working between two temperatures. A motor at constant temperature converts free energy, not heat; its bound is $-\Delta G$ per cycle, reached only in the reversible, zero-speed limit.

## Exercises

> [!question] Exercise 1 (L2)
> Reversible, quasi-static but irreversible, or irreversible? (a) A gas compressed infinitely slowly by a frictionless piston in contact with a bath at its own temperature. (b) The same with a piston that rubs. (c) A 95 °C PCR tube cooling on a 20 °C bench. (d) Ice melting at 0 °C in a room at 0 °C. (e) A DNA duplex melting during a slow calorimetric scan whose cooling curve and rescan both superimpose on the first heating.

> [!success]- Solution
> (a) Reversible. (b) Quasi-static but irreversible: friction dissipates work. (c) Irreversible: heat flows across a finite temperature difference. (d) The reversible limit: $\Delta S_{\text{univ}} = 0$ ([[Thermodynamic Entropy]]), but it takes infinitely long. (e) Reversible for practical purposes: the molecules stay at equilibrium on the time scale of the scan, so equilibrium analysis is justified.

> [!question] Exercise 2 (L2)
> 2 mol of ideal gas at 25 °C expand isothermally from 10 L to 30 L. Compute the work done by the gas reversibly and in one stage against the final pressure, the lost work and $\Delta S_{\text{univ}}$.

> [!success]- Solution
> $nRT = 2 \times 8.314 \times 298.15 = 4957.9$ J. Reversible: $4957.9\ln 3 = 5446.8$ J. One stage: $nRT(1 - 10/30) = 3305.3$ J. Lost work $= 2141.5$ J, so $\Delta S_{\text{univ}} = 2141.5/298.15 = 7.18$ J/K. (`reversible_work(2, 298.15, 10, 30)` and `staged_work(2, 298.15, 10, 30, 1)` give the same numbers.)

> [!question] Exercise 3 (L2)
> With the convention $\Delta U = Q + W$ ($W$ done on the system), derive $W_{\text{by}} \leq -\Delta F$ for a closed system exchanging heat with a bath at $T$. When does equality hold?

> [!success]- Solution
> Clausius: $\Delta S \geq Q/T$, so $Q \leq T\Delta S$. The first law gives $W_{\text{by}} = -W = Q - \Delta U \leq T\Delta S - \Delta U$. At constant $T$, $T\Delta S - \Delta U = -\Delta(U - TS) = -\Delta F$. Equality requires $\Delta S = Q/T$, a reversible process. The free energy is "free" in this sense: the most work that can be extracted at constant temperature.

> [!question] Exercise 4 (L3, Python)
> Show that for $N$ stages the lost work behaves as $nRT(\ln 2)^2/2N$ when doubling the volume, and check it with `staged_work`.

> [!success]- Solution
> With $a = \ln 2$, $W^{(N)} = N\,nRT(1 - e^{-a/N}) = nRT\left(a - \frac{a^2}{2N} + O(N^{-2})\right)$, so $W_{\text{lost}} = nRT\,a^2/2N + O(N^{-2})$. Numerically $RT(\ln 2)^2/2 = 619.5$ J at 310.15 K, and the column "stages x lost" of the table climbs to 619.3 J at 1000 stages. Dissipation is inversely proportional to the number of stages, that is to the duration of the process.

> [!question] Exercise 5 (L3)
> Using the kinesin numbers above, (a) at what load would a perfectly reversible kinesin stall? (b) How much heat does it release per step at 3 pN, in $k_BT$? (c) If under load the motor advanced on average only 4 nm per ATP, what would its maximal efficiency at 6 pN become?

> [!success]- Solution
> (a) $94.7/8 = 11.8$ pN. (b) At least $70.7$ pN nm, that is $70.7/4.28 = 16.5\ k_BT$ ($k_BT = 4.28$ pN nm at 37 °C). (c) Work per ATP $= 6 \times 4 = 24$ pN nm, so $\eta \leq 24/94.7 = 25$ %: loose coupling halves the efficiency at the same load, and the extra free energy is released as heat.

> [!question] Exercise 6 (M1, Python)
> Draw invented work values from a Gaussian with $\Delta F = 10\ k_BT$ and $\sigma = 3\ k_BT$ (mean $\Delta F + \sigma^2/2$). Estimate $\Delta F$ from $N$ = 10, 100, 1000 and 100 000 repetitions with the Jarzynski average and compare with the mean work.

> [!success]- Solution
> ```python
> import math, random
>
> random.seed(7)
> dF, sigma = 10.0, 3.0
> mean_w = dF + sigma ** 2 / 2          # Gaussian work: <W> = dF + sigma^2/2 (beta = 1)
> for N in (10, 100, 1000, 100000):
>     ws = [random.gauss(mean_w, sigma) for _ in range(N)]
>     wmin = min(ws)
>     jar = wmin - math.log(sum(math.exp(-(w - wmin)) for w in ws) / N)
>     print(f"N = {N:6d}: mean W = {sum(ws) / N:5.2f} kT, Jarzynski dF = {jar:5.2f} kT")
> ```
> ```text
> N =     10: mean W = 14.92 kT, Jarzynski dF = 13.55 kT
> N =    100: mean W = 14.35 kT, Jarzynski dF = 10.61 kT
> N =   1000: mean W = 14.60 kT, Jarzynski dF = 10.07 kT
> N = 100000: mean W = 14.51 kT, Jarzynski dF = 10.14 kT
> ```
> The mean work overestimates $\Delta F$ by the dissipated 4.5 $k_BT$ whatever $N$. The Jarzynski estimate converges to 10 $k_BT$ but is biased upward when $N$ is small, because the rare low-work repetitions that dominate the exponential average have not been sampled yet. (Subtracting `wmin` before exponentiating avoids overflow without changing the result.)

## Mastery checklist

- [ ] 1 Recognized: I can define quasi-static, reversible and irreversible processes and give an example of each.
- [ ] 2 Understood: I can explain why reversible work is maximal, why lost work equals $T\Delta S_{\text{univ}}$, and why quasi-static is not enough.
- [ ] 3 Practiced: I compute reversible and staged work for an ideal gas, the entropy produced, and the efficiency bound of a motor from its step and fuel.
- [ ] 4 Applied: I check whether a melting or calorimetry dataset is reversible (rescan, heating versus cooling) before fitting an equilibrium model.
- [ ] 5 Explained: I can teach why motors and pumps must dissipate, the speed-efficiency trade-off, and how the Jarzynski equality extracts free energies from irreversible work.

## References

[^up34]: [[University Physics (OpenStax)]], Volume 2, ch. 3, §3.4 "Thermodynamic Processes" (quasi-static process: so slow that the system is always in equilibrium; a quasi-static process is not necessarily reversible, because dissipative forces may be involved).
[^up41]: [[University Physics (OpenStax)]], Volume 2, ch. 4, §4.1 "Reversible and Irreversible Processes" (reversible process; the quasi-static requirement; free expansion as an irreversible process; almost all real processes are irreversible).
[^up46]: [[University Physics (OpenStax)]], Volume 2, ch. 4, §4.6 "Entropy" (entropy change of the universe zero in reversible and positive in irreversible processes).
[^up4]: [[University Physics (OpenStax)]], Volume 2, ch. 4 (second law: Clausius and Kelvin statements).
[^schnitzer]: [[Schnitzer 1997 - Kinesin Hydrolyses One ATP per 8-nm Step]], *Nature* 388:386-390 (8-nm steps; one ATP hydrolyzed per step at near-zero load).
[^svoboda]: [[Svoboda 1994 - Force and Velocity Measured for Single Kinesin Molecules]], *Cell* 77(5):773-784 (velocity decreases linearly with load; movement against loads up to 5-6 pN; possible loose coupling under load).
[^os64]: [[Biology 2e (OpenStax)]], section 6.4 "ATP: Adenosine Triphosphate" ($\Delta G$ of ATP hydrolysis about −57 kJ/mol in a living cell; the sodium-potassium pump driven by ATP hydrolysis).
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA values of the Boltzmann and Avogadro constants (exact since the 2019 SI revision), $R = N_A k$.
[^jarzynski]: [[Jarzynski 1997 - Nonequilibrium Equality for Free Energy Differences]], *Physical Review Letters* 78:2690 (free energy difference from an exponential average of finite-time work).
