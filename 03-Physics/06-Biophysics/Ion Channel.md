---
aliases:
  - Ionic Channel
  - Channel Protein
  - Patch Clamp
  - Single-Channel Recording
  - Canal ionique
tags:
  - type/concept
  - domain/physics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Membrane Potential]]"
  - "[[Membrane Transport]]"
  - "[[Membrane Protein]]"
  - "[[Lipid Bilayer]]"
  - "[[Ohm's Law]]"
  - "[[Electric Current]]"
  - "[[Two-State Model]]"
  - "[[Nernst Equation]]"
related:
  - "[[Goldman-Hodgkin-Katz Equation]]"
  - "[[Action Potential]]"
  - "[[Hodgkin-Huxley Model]]"
  - "[[Neuron]]"
  - "[[Capacitance]]"
  - "[[Diffusion-Limited Reaction]]"
  - "[[Continuous-Time Markov Chain]]"
  - "[[Exponential Distribution]]"
  - "[[Hidden Markov Model]]"
  - "[[Drug Target]]"
  - "[[Genetic Disease]]"
  - "[[Variant Annotation]]"
  - "[[ADMET]]"
projects: []
sources:
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Neher 1976 - Single-Channel Currents Recorded from Membrane of Denervated Frog Muscle Fibres]]"
  - "[[Physical Biology of the Cell (Phillips)]]"
  - "[[Sanguinetti 2006 - hERG Potassium Channels and Cardiac Arrhythmia]]"
  - "[[Basic Principles of Drug Discovery and Development (Blass)]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
---

# Ion Channel

> [!abstract]
> An ion channel is a membrane protein with a gated, water-filled pore: when open, it lets millions of ions per second of one kind flow down their electrochemical gradient, so each channel behaves as a tiny switchable resistor whose current, a few picoamperes, can be recorded molecule by molecule.

## Definition

An **ion channel** is a membrane protein that forms an aqueous pore through which specific inorganic ions cross the membrane passively, down their electrochemical gradient. Channels are **selective** (they discriminate between ions), they **conduct** at very high rates (up to about $10^8$ ions per second through one open channel) and they are **gated**: they switch between open and closed conformations in response to voltage, a ligand or mechanical stress.[^alberts11] Channel versus transporter, and the classes of gating, are introduced in [[Membrane Transport]]; this note treats the physics and the recordings.

## Why it matters

- **Channelopathies and variant interpretation.** Mutations in channel genes cause diseases: inherited mutations in the hERG potassium channel gene cause long QT syndrome,[^sanguinetti] and cystic fibrosis is caused by mutations in CFTR, an ABC-family protein that acts as a Cl⁻ channel.[^alberts11] Interpreting a variant in such a gene means asking which of selectivity, conductance or gating it changes ([[Genetic Disease]], [[Variant Annotation]]).
- **Drug targets and drug safety.** Ion channels are one of the main classes of drug targets;[^blass] many drugs acting on the nervous system act on transmitter-gated channels.[^alberts11] Conversely, block of hERG by a surprisingly diverse set of drugs causes arrhythmia and is a common reason for failure in preclinical safety testing,[^sanguinetti] which makes hERG liability a standard property to predict from chemical structure ([[Drug Target]], [[ADMET]]).
- **Electrophysiology data.** Patch-clamp recordings are time series of picoampere currents. Extracting amplitudes, open probabilities and dwell times is signal processing and statistical modelling ([[Hidden Markov Model]], [[Exponential Distribution]]).
- **Models of excitable cells.** Channel conductances are the parameters of the [[Hodgkin-Huxley Model]] and of every model of the [[Action Potential]] and of the [[Neuron]].

## Core (L2)

### Three properties

| Property | Question | Measured as |
|---|---|---|
| Conductance | How much current flows when open? | single-channel conductance $\gamma$ (pS), from the slope of the single-channel $i$-$V$ relation |
| Selectivity | Which ions pass? | reversal potential, converted into permeability ratios ([[Goldman-Hodgkin-Katz Equation]]) |
| Gating | When is it open? | open probability $P_o$ as a function of voltage, ligand or tension; open and closed dwell times |

### Conductance: a resistor in series with a battery

An open channel passes the current

$$i = \gamma\,(V - E_\text{rev}),$$

with $V$ the membrane potential, $\gamma$ the single-channel conductance and $E_\text{rev}$ the **reversal potential**, where the current changes sign; for a perfectly selective channel $E_\text{rev}$ is the Nernst potential of its ion ([[Nernst Equation]], [[Ohm's Law]]). With $\gamma = 20$ pS and a driving force $V - E_\text{rev} = -100$ mV, $i = -2$ pA (inward, by the convention that outward current is positive), i.e. $2 \times 10^{-12}/1.602 \times 10^{-19} = 1.2 \times 10^7$ monovalent ions per second.[^nist] The maximal rate of $10^8$ ions per second[^alberts11] corresponds to 16 pA, about 160 pS at 100 mV.

> [!tip] In plain words
> The current is proportional to how far the voltage is from the value where nothing flows. A 20 pS channel held 50 mV away from $E_\text{rev}$ passes 1 pA; on the other side of $E_\text{rev}$, the current changes direction.

How fast can ions even reach the pore? Treat the entrance as an absorbing hemisphere of radius 0.5 nm (assumed) in 140 mM K⁺ with $D = 1000$ µm²/s, the order for small solutes:[^pboc] the [[Diffusion-Limited Reaction|diffusion-limited]] supply $2\pi Dac$ is $2.6 \times 10^8$ ions per second, 42 pA. The fastest channels operate within a factor of a few of the rate at which diffusion delivers ions to their mouth: they are nearly perfect conductors at the molecular scale.

### Selectivity: a filter that mimics water

In water, an ion is surrounded by a shell of water molecules; to cross a narrow pore it must shed most of them, which costs a large energy (for a bare ion in a low-dielectric medium, tens of $k_BT$: [[Lipid Bilayer#Permeability: a partition problem]]). In K⁺ channels, the narrowest part of the pore, the **selectivity filter**, is lined with backbone carbonyl oxygens placed so that they replace the water shell of a dehydrated K⁺ ion. Na⁺, although smaller, does not fit these oxygens closely enough to pay back its dehydration energy, so K⁺ channels strongly favour K⁺ over Na⁺.[^alberts11] Selectivity is therefore a matter of precise geometry, not of size exclusion alone. The measured selectivity of a channel is read from its reversal potential ([[Goldman-Hodgkin-Katz Equation#Reversal potentials measure selectivity]]).

### Gating: a two-state switch

A single channel is either open or closed; the probability of being open, $P_o$, is controlled by a stimulus. For a voltage-gated channel whose opening moves an effective gating charge $z e$ across the membrane field, the [[Two-State Model]] gives

$$P_o(V) = \frac{1}{1 + e^{-z e (V - V_{1/2})/k_B T}},$$

with $V_{1/2}$ the voltage of half-activation; ion channels are the textbook two-state systems of physical biology.[^pboc7] A membrane with $N$ identical channels carries the **macroscopic current**

$$I = N\,P_o(V)\,\gamma\,(V - E_\text{rev}).$$

> [!tip] In plain words
> At voltages well below $V_{1/2}$ the channel is almost always closed, well above it almost always open, and at $V_{1/2}$ open half of the time. The larger the gating charge $z$, the fewer millivolts the switch takes.
>
> Multiply step by step: the number of channels, the fraction open at this voltage, and the current through one open channel. With 1,000 channels, 10 % of them open and 1 pA through each, the total is 100 pA.

For $N = 1000$ K⁺-selective channels of 20 pS with $z = 4$ and $V_{1/2} = -30$ mV (illustrative), $I$ is 0.01 nA at −60 mV, 0.59 nA at −30 mV and 1.76 nA at 0 mV (Computational representation): opening probability, not driving force, dominates the voltage dependence. This product is the building block of the [[Hodgkin-Huxley Model]].

### Reading a patch-clamp recording

In a patch-clamp experiment a glass micropipette is sealed onto the membrane so that the current through the channels of the small patch under its tip flows into the pipette and is measured while the voltage is held fixed. Single channels then appear as rectangular pulses of a few picoamperes: they open and close abruptly, all or nothing, at random times.[^alberts11] Neher and Sakmann first resolved such single-channel currents in 1976.[^neher]

![[single-channel-patch-clamp-recording.svg]]

A recording is read in five steps:

1. **Baseline and levels.** The closed level is the baseline; each open channel adds one current step. Simultaneous steps (two, three levels) mean several channels in the patch.
2. **Amplitude.** The amplitude histogram has one peak per level; the distance between peaks is the single-channel current $i$ (here −2.00 pA).
3. **Conductance and selectivity.** Repeating at several holding voltages gives the $i$-$V$ relation: its slope is $\gamma$, its intercept $E_\text{rev}$ (Worked example).
4. **Open probability.** The fraction of time spent at the open level estimates $P_o$ (here 0.256 against a true 0.25).
5. **Kinetics.** Durations of openings and closings (dwell times) are collected after the trace is **idealized** into open and closed segments; their distributions reveal the gating mechanism (Advanced).

## Advanced (L3)

### Gating as a Markov process

The simplest gating scheme is $\mathrm{C} \underset{\beta}{\overset{\alpha}{\rightleftharpoons}} \mathrm{O}$: the channel leaves the closed state at rate $\alpha$ and the open state at rate $\beta$, independently of its history ([[Continuous-Time Markov Chain]]). Then

- dwell times are exponential, with mean open time $1/\beta$ and mean closed time $1/\alpha$ ([[Exponential Distribution]]);
- $P_o = \alpha/(\alpha + \beta)$, the fraction of time open;
- after a voltage step, $P_o$ relaxes exponentially with time constant $\tau = 1/(\alpha + \beta)$;
- detailed balance links rates and equilibrium: $\alpha/\beta = e^{-\Delta G/k_BT}$, the kinetic face of the two-state model ([[Two-State Model#Kinetics and detailed balance]]).

If the closed dwell-time histogram needs two exponentials, there are at least two closed states (for instance $\mathrm{C_1} \rightleftharpoons \mathrm{C_2} \rightleftharpoons \mathrm{O}$): the number of exponential components counts the states of each class. Voltage-gated Na⁺ channels also enter an inactivated state, non-conducting and distinct from closed, which gives the [[Action Potential]] its refractory period;[^alberts11] such schemes need more than two states.

### Idealization is where errors enter

Thresholding at half amplitude is the simplest idealization, but noise crossing the threshold creates spurious brief events. In the simulated record (Computational representation), 457 misclassified samples split the dwells and make the mean open time look like 1.53 ms instead of 2 ms. A three-point median filter removes isolated flips (64 errors left) and gives 2.12 ms, slightly too long because real openings shorter than the filter's resolution are now missed. Every idealization has a **dead time** $t_d$ below which events are lost; for exponential dwells, the memoryless property gives the correction $\hat\tau = \overline{t} - t_d$ for events longer than $t_d$ (Exercise 6). Hidden Markov models avoid the threshold altogether by fitting the gating scheme and the noise to the raw samples ([[Hidden Markov Model]]).

### Counting channels from noise

Without resolving single channels, the macroscopic current still carries their signature. With $N$ independent channels, each open with probability $p$, the number open is binomial: the mean current is $I = Nip$ and its variance $\sigma^2 = Ni^2p(1-p)$. Eliminating $p$,

$$\sigma^2 = iI - \frac{I^2}{N},$$

a parabola from which $i$ and $N$ are fitted by varying $p$ (Exercise 5). This **noise analysis** gives $i$ and $N$ from macroscopic records alone, without resolving a single channel.

> [!tip] In plain words
> When almost no channel is open, or almost all are, the current is steady; in between, channels keep flickering and it is noisy. Where few are open, the variance rises in proportion to $I$, and the slope is $i$, the current of one channel.

### From channel to phenotype

A missense variant in a channel gene can change $\gamma$ (pore residues), $E_\text{rev}$ (filter residues), or $P_o(V)$ and the kinetics (voltage-sensor or gate residues). In the macroscopic current $I = N P_o \gamma (V - E_\text{rev})$, a trafficking defect lowers $N$ instead. The same formula frames drug action: a pore blocker lowers $\gamma$ or $N$ effectively, while a gating modifier shifts $V_{1/2}$. Inherited loss of hERG function and its block by drugs converge on the same clinical phenotype, a prolonged QT interval with a risk of arrhythmia.[^sanguinetti]

## Mathematical representation

- Single channel: $i = \gamma(V - E_\text{rev})$; ions per second $|i|/(ze)$, $e = 1.602\,176\,634 \times 10^{-19}$ C.[^nist]
- Gating: $P_o(V) = [1 + e^{-ze(V - V_{1/2})/k_BT}]^{-1}$; macroscopic $I = N P_o \gamma (V - E_\text{rev})$.
- Two-state kinetics: $\dot P_o = \alpha(1 - P_o) - \beta P_o$; $P_o^\infty = \alpha/(\alpha + \beta)$; $\tau = 1/(\alpha + \beta)$; dwell times $T_\text{open} \sim \mathrm{Exp}(\beta)$, $T_\text{closed} \sim \mathrm{Exp}(\alpha)$.
- Noise: $\sigma^2 = iI - I^2/N$, equivalently $\sigma^2/I = i - I/N$ (linear in $I$).
- Dead-time correction for exponential dwells: $\mathbb{E}[T \mid T > t_d] = t_d + 1/\beta$.

## Computational representation

A two-state channel simulated with exact exponential dwell times, sampled at 20 kHz with Gaussian noise, then read as an experimenter would; an $i$-$V$ fit; ion fluxes; macroscopic currents. `statistics.linear_regression` needs Python 3.10 or later.

```python
import math, random, statistics


def simulate_channel(alpha, beta, i_open, dt, n, noise, seed=0):
    """Two-state channel: closed->open rate alpha, open->closed rate beta (1/ms).
    Sampled every dt ms; returns (true states, noisy current in pA)."""
    rng = random.Random(seed)
    state, t_next = 0, rng.expovariate(alpha)
    states, current = [], []
    for k in range(n):
        while k * dt >= t_next:                  # exact switching times (exponential dwells)
            state = 1 - state
            t_next += rng.expovariate(beta if state else alpha)
        states.append(state)
        current.append(state * i_open + rng.gauss(0, noise))
    return states, current


def idealize(current, i_open):
    """Half-amplitude threshold: 1 = open, 0 = closed."""
    return [1 if x / i_open > 0.5 else 0 for x in current]


def median3(levels):
    """Remove isolated one-sample flips caused by noise crossing the threshold."""
    out = levels[:]
    for k in range(1, len(levels) - 1):
        out[k] = sorted(levels[k - 1:k + 2])[1]
    return out


def dwell_times(levels, dt):
    runs, start = {0: [], 1: []}, 0
    for k in range(1, len(levels) + 1):
        if k == len(levels) or levels[k] != levels[start]:
            runs[levels[start]].append((k - start) * dt)
            start = k
    runs[levels[0]].pop(0)                       # first and last dwells are truncated
    runs[levels[-1]].pop()
    return runs


# 1. a simulated recording: 20 pS at a driving force of -100 mV, 20 kHz for 10 s
alpha, beta = 1 / 6.0, 1 / 2.0                   # mean closed 6 ms, mean open 2 ms
dt, n, i_open = 0.05, 200_000, -2.0
states, current = simulate_channel(alpha, beta, i_open, dt, n, noise=0.35, seed=4)
levels = idealize(current, i_open)
amp = statistics.mean(c for c, l in zip(current, levels) if l) - \
      statistics.mean(c for c, l in zip(current, levels) if not l)
print(f"amplitude {amp:.2f} pA (true -2.00), P_open {sum(levels) / n:.3f} (true {alpha / (alpha + beta):.3f})")
for name, lv in (("threshold only", levels), ("+ median filter", median3(levels))):
    runs = dwell_times(lv, dt)
    wrong = sum(a != b for a, b in zip(states, lv))
    print(f"{name:16s} wrong samples {wrong:3d}, openings {len(runs[1])}, "
          f"mean open {statistics.mean(runs[1]):.2f} ms, mean closed {statistics.mean(runs[0]):.2f} ms")
print(f"true trace: openings {len(dwell_times(states, dt)[1])}")

# 2. single-channel i-V relation (invented measurements)
volts = [-100, -80, -60, -40, -20, 0, 20, 40]                # mV
amps = [-0.31, 0.11, 0.49, 0.92, 1.29, 1.71, 2.09, 2.49]     # pA
fit = statistics.linear_regression(volts, amps)
E_K = 26.73 * math.log(5 / 140)                              # mV, Nernst at 37 C
print(f"gamma = {fit.slope * 1e3:.1f} pS, E_rev = {-fit.intercept / fit.slope:.1f} mV, E_K = {E_K:.1f} mV")

# 3. ions per second, and the diffusion-limited supply to a pore mouth
e, NA = 1.602176634e-19, 6.02214076e23
for i_pA in (2, 16):
    print(f"{i_pA} pA = {i_pA * 1e-12 / e:.1e} monovalent ions/s")
D, a, c = 1000e-12, 0.5e-9, 140 * NA            # m^2/s, m (assumed capture radius), ions/m^3
J = 2 * math.pi * D * a * c                     # hemispherical mouth, one side
print(f"diffusion-limited supply: {J:.1e} ions/s = {J * e * 1e12:.0f} pA")


# 4. macroscopic current I = N P_open(V) gamma (V - E_K)
def p_open(V, z=4, V_half=-30, kT_e=26.73):
    return 1 / (1 + math.exp(-z * (V - V_half) / kT_e))


N, g = 1000, 20e-12
for V in (-60, -30, 0, 30):
    I = N * p_open(V) * g * (V - E_K) * 1e-3
    print(f"V = {V:4d} mV: P_open = {p_open(V):.3f}, I = {I * 1e9:.2f} nA")
```

```text
amplitude -2.00 pA (true -2.00), P_open 0.256 (true 0.250)
threshold only   wrong samples 457, openings 1672, mean open 1.53 ms, mean closed 4.45 ms
+ median filter  wrong samples  64, openings 1198, mean open 2.12 ms, mean closed 6.22 ms
true trace: openings 1228
gamma = 20.0 pS, E_rev = -85.1 mV, E_K = -89.1 mV
2 pA = 1.2e+07 monovalent ions/s
16 pA = 1.0e+08 monovalent ions/s
diffusion-limited supply: 2.6e+08 ions/s = 42 pA
V =  -60 mV: P_open = 0.011, I = 0.01 nA
V =  -30 mV: P_open = 0.500, I = 0.59 nA
V =    0 mV: P_open = 0.989, I = 1.76 nA
V =   30 mV: P_open = 1.000, I = 2.38 nA
```

The amplitude and $P_o$ are robust; the dwell times are not, because they depend on how every single sample is classified. Always report the idealization method and its dead time with kinetic results.

## Worked example

> [!example] What does this channel conduct? (invented recording)
> Single-channel currents measured in mammalian-like gradients (K⁺ 140 mM inside, 5 mM outside; 37 °C):
>
> | $V$ (mV) | −100 | −80 | −60 | −40 | −20 | 0 | 20 | 40 |
> |---|---:|---:|---:|---:|---:|---:|---:|---:|
> | $i$ (pA) | −0.31 | 0.11 | 0.49 | 0.92 | 1.29 | 1.71 | 2.09 | 2.49 |
>
> 1. **Linear fit** (Computational representation): slope 0.020 pA/mV, so $\gamma = 20$ pS; the current reverses at $E_\text{rev} = -85.1$ mV.
> 2. **Compare with Nernst**: $E_K = 26.73 \ln(5/140) = -89.1$ mV; $E_\text{Na}$ is positive. The channel is K⁺-selective, with a small extra permeability that pulls $E_\text{rev}$ 4 mV towards $E_\text{Na}$.
> 3. **Quantify** with the [[Goldman-Hodgkin-Katz Equation]] (Na⁺ 10 mM inside, 145 mM outside): $-85.1 = 26.73 \ln\frac{5 + 145\,r}{140 + 10\,r}$ gives $P_\text{Na}/P_K = r \approx 0.006$.
> 4. **Interpretation**: at the resting potential (about −70 mV) this channel passes outward K⁺ current and holds the membrane near $E_K$: a candidate K⁺ leak channel ([[Membrane Potential]]).

## Common misconceptions

> [!warning] "An open channel lets any small ion through"
> K⁺ channels exclude the smaller Na⁺: selectivity comes from the energy of replacing the water shell with the filter's oxygens, which only fits K⁺ well.[^alberts11]

> [!warning] "A smooth macroscopic current means channels open gradually"
> Single channels open and close abruptly, all or nothing.[^alberts11] The smooth rise of a whole-cell current after a voltage step is the average of many random switching events, i.e. the relaxation of $N P_o(t)$.

> [!warning] "P_o = 0.5 tells how often the channel opens"
> $P_o$ is a fraction of time. The same $P_o$ results from many brief openings or a few long ones; only the dwell times (rates $\alpha$ and $\beta$) tell them apart.

> [!warning] "Channels pump ions"
> Channels are always passive: ions flow down their electrochemical gradient, and the direction reverses at $E_\text{rev}$. Building the gradients is the job of pumps ([[Membrane Transport]]).

## Exercises

> [!question] Exercise 1 (L2)
> A channel passes −3 pA at −80 mV and reverses at 0 mV. Give its conductance, the number of monovalent ions it passes per second, and the current at +40 mV.

> [!success]- Solution
> $\gamma = i/(V - E_\text{rev}) = -3/(-80) = 0.0375$ pA/mV $= 37.5$ pS. Ions per second: $3 \times 10^{-12}/1.602 \times 10^{-19} = 1.9 \times 10^7$. At +40 mV: $37.5 \times 10^{-3} \times 40 = +1.5$ pA (outward). A reversal near 0 mV means a nonselective cation channel, since $E_K$ and $E_\text{Na}$ are far from 0.

> [!question] Exercise 2 (L2)
> With K⁺ 140/5 mM and Na⁺ 10/145 mM (inside/outside) at 37 °C, compute $E_K$ and $E_\text{Na}$. At −60 mV, in which direction do ions flow through an open K⁺ channel and through an open Na⁺ channel?

> [!success]- Solution
> $E_K = 26.73\ln(5/140) = -89.1$ mV; $E_\text{Na} = 26.73\ln(145/10) = +71.5$ mV. At −60 mV, $V - E_K = +29$ mV: outward K⁺ current (K⁺ leaves). $V - E_\text{Na} = -131.5$ mV: inward Na⁺ current, about 4.5 times larger driving force. This asymmetry is why opening Na⁺ channels depolarizes a cell so strongly ([[Action Potential]]).

> [!question] Exercise 3 (L2)
> A cell has 2000 channels of 10 pS with $P_o = 0.3$ at a voltage where the driving force is −70 mV. Compute the macroscopic current. What changes if a mutation halves $N$, or halves $\gamma$, or shifts $V_{1/2}$?

> [!success]- Solution
> $I = 2000 \times 0.3 \times 10 \times 10^{-12} \times (-0.07) = -4.2 \times 10^{-10}$ A $= -0.42$ nA. Halving $N$ (trafficking) or $\gamma$ (pore) halves $I$ at every voltage; shifting $V_{1/2}$ changes $P_o$ and therefore $I$ in a voltage-dependent way. Only single-channel recordings distinguish fewer channels from smaller ones.

> [!question] Exercise 4 (L3)
> A two-state channel has a mean open time of 2 ms and a mean closed time of 8 ms. Give $\alpha$, $\beta$, $P_o$, the relaxation time constant after a perturbation, and the probability that an opening lasts longer than 5 ms.

> [!success]- Solution
> $\beta = 1/2 = 0.5$ ms⁻¹, $\alpha = 1/8 = 0.125$ ms⁻¹. $P_o = 0.125/0.625 = 0.20$. $\tau = 1/(\alpha + \beta) = 1.6$ ms, shorter than either mean dwell time. $P(T_\text{open} > 5) = e^{-5\beta} = e^{-2.5} = 0.082$.

> [!question] Exercise 5 (L3, Python)
> Simulate the macroscopic current of $N = 500$ channels with $i = -1.5$ pA, at open probabilities 0.05 to 0.90, with 400 repeats each and Gaussian background noise of 2 pA. Fit $\sigma^2/I = i - I/N$ (after subtracting the background variance) to recover $i$ and $N$.

> [!success]- Solution
> ```python
> import random, statistics
>
> rng = random.Random(11)
> N_true, i_true = 500, -1.5
> xs, ys = [], []
> for p in [0.05 * k for k in range(1, 19)]:
>     samples = []
>     for _ in range(400):
>         n_open = sum(rng.random() < p for _ in range(N_true))
>         samples.append(n_open * i_true + rng.gauss(0, 2.0))
>     I = statistics.mean(samples)
>     var = statistics.variance(samples) - 2.0**2        # subtract known background noise
>     xs.append(I); ys.append(var / I)
> fit = statistics.linear_regression(xs, ys)
> print(f"i = {fit.intercept:.2f} pA (true -1.5), N = {-1 / fit.slope:.0f} (true 500)")
> ```
> Output: `i = -1.49 pA (true -1.5), N = 499 (true 500)`. Dividing the parabola by $I$ makes it a straight line, so ordinary least squares suffices ([[Linear Regression]]). The method assumes independent, identical channels; cooperative gating or several channel types bias it.

> [!question] Exercise 6 (L3)
> Openings shorter than a dead time $t_d$ are missed. Show that for exponential open times with mean $1/\beta$, the mean of the detected openings is $t_d + 1/\beta$. Apply it to the median-filtered record (mean open 2.12 ms, $t_d \approx 0.1$ ms, two samples). What does the correction not fix?

> [!success]- Solution
> Memorylessness: $P(T > t_d + s \mid T > t_d) = e^{-\beta s}$, so $T - t_d$ given $T > t_d$ is again exponential with mean $1/\beta$ ([[Exponential Distribution]]). Corrected estimate: $2.12 - 0.1 = 2.02$ ms, close to the 2.07 ms mean of the true dwells in this run. It does not fix the closed dwells that were merged: a missed brief closing joins two openings into one long one, which lengthens apparent openings and must be corrected jointly for both classes.

## Mastery checklist

- [ ] 1 Recognized: I can define an ion channel by selectivity, conductance and gating, and give the scale of single-channel currents and ion fluxes.
- [ ] 2 Understood: I can explain the K⁺ selectivity filter, the reversal potential, the two-state open probability and $I = NP_o\gamma(V - E_\text{rev})$.
- [ ] 3 Practiced: I can read an $i$-$V$ relation and an amplitude histogram, simulate a channel and extract $P_o$ and dwell times.
- [ ] 4 Applied: I analysed a real single-channel or whole-cell recording, or interpreted a channel-gene variant or a hERG assay result in terms of $N$, $\gamma$, $E_\text{rev}$ and $P_o$.
- [ ] 5 Explained: I can teach Markov gating schemes, idealization errors and dead time, noise analysis, and how channelopathies and drugs map onto the current equation.

## References

[^alberts11]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), ch. 11 "Membrane Transport of Small Molecules and the Electrical Properties of Membranes", including the section "Ion Channels and the Electrical Properties of Membranes" (selective, gated aqueous pores; up to about $10^8$ ions per second through one open channel; the bacterial K⁺ channel structure and its selectivity filter of carbonyl oxygens; patch-clamp recording and the abrupt, random, all-or-nothing opening of single channels; inactivation of voltage-gated Na⁺ channels; CFTR as an ABC protein acting as a Cl⁻ channel, mutated in cystic fibrosis; transmitter-gated channels as targets of psychoactive drugs).
[^neher]: [[Neher 1976 - Single-Channel Currents Recorded from Membrane of Denervated Frog Muscle Fibres]], *Nature* 260:799-802.
[^pboc]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), treatment of diffusion (diffusion coefficients of small molecules in water, about 1000 µm²/s).
[^pboc7]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), ch. 7 "Two-State Systems: From Ion Channels to Cooperative Binding" (ion channel open probability as a two-state system).
[^sanguinetti]: [[Sanguinetti 2006 - hERG Potassium Channels and Cardiac Arrhythmia]], *Nature* 440:463-469 (inherited HERG mutations cause long QT syndrome; block of hERG by diverse drugs induces arrhythmia and is a common reason for drug failure in preclinical safety trials).
[^blass]: [[Basic Principles of Drug Discovery and Development (Blass)]], 2nd ed. (2021), treatment of drug target classes (cited at book level).
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA: elementary charge $1.602\,176\,634 \times 10^{-19}$ C and Avogadro constant, exact since the 2019 SI.
