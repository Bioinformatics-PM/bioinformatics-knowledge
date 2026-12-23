---
aliases:
  - Spike
  - Nerve Impulse
  - AP
  - Potentiel d'action
tags:
  - type/concept
  - domain/physics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Membrane Potential]]"
  - "[[Goldman-Hodgkin-Katz Equation]]"
  - "[[Ion Channel]]"
  - "[[Capacitance]]"
  - "[[RC Circuit]]"
related:
  - "[[Neuron]]"
  - "[[Hodgkin-Huxley Model]]"
  - "[[Two-State Model]]"
  - "[[Nernst Equation]]"
  - "[[Ordinary Differential Equation]]"
  - "[[Lipid Bilayer]]"
  - "[[Ohm's Law]]"
  - "[[Diffusion]]"
projects: []
sources:
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Anatomy and Physiology 2e (OpenStax)]]"
  - "[[Hodgkin 1949 - The Effect of Sodium Ions on the Electrical Activity of the Giant Axon of the Squid]]"
  - "[[Hodgkin 1952 - A Quantitative Description of Membrane Current and Its Application to Conduction and Excitation in Nerve]]"
  - "[[Theoretical Neuroscience (Dayan)]]"
  - "[[Physical Biology of the Cell (Phillips)]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
---

# Action Potential

> [!abstract]
> An action potential is the electrical pulse that excitable cells fire: once the membrane is pushed past a threshold, sodium channels open and let Na⁺ rush in, which flips the inside positive for about a millisecond, then potassium channels restore the negative resting state; the pulse regenerates itself as it travels along the axon.

## Definition

An **action potential** is a brief, all-or-none reversal of the [[Membrane Potential|membrane potential]] that propagates without loss along an excitable membrane. A depolarization past threshold opens voltage-gated Na⁺ channels; the Na⁺ influx depolarizes the membrane further, opening more of them, until the inside becomes positive. The Na⁺ channels then inactivate and voltage-gated K⁺ channels open, returning the membrane to its resting potential.[^alberts11][^ap]

## Why it matters

- **Electrophysiology data are spike data.** Patch-clamp traces, extracellular recordings and spike trains are records of action potentials or of the currents behind them ([[Neuron]]). The first processing step is spike detection, in its simplest form an upward threshold crossing (`count_spikes` below).
- **Conductance models are fitted to it.** The [[Hodgkin-Huxley Model]] described the squid-axon spike with voltage-dependent Na⁺ and K⁺ conductances,[^hh] and the same template is used for neurons and cardiac cells: model parameters are what a fit to recordings returns.
- **Channels are the molecular handles.** Threshold, spike shape and refractoriness are properties of voltage-gated channels ([[Ion Channel]]), so a drug or a genetic variant that changes one channel's gating or permeability is read through its effect on the action potential.
- **Same physics, other cells.** Muscle cells, including heart cells, also fire action potentials.[^ap]

## Core (L2)

### Phases

Typical values for a neuron:[^ap]

| Phase | Membrane potential | What the channels do |
|---|---|---|
| Rest | about −70 mV | K⁺ leak dominates ([[Goldman-Hodgkin-Katz Equation]]) |
| Threshold | about −55 mV | enough voltage-gated Na⁺ channels open for Na⁺ entry to outrun K⁺ exit |
| Rising phase | up to about +30 mV | Na⁺ channels open in a positive feedback loop |
| Falling phase | back towards rest | Na⁺ channels inactivate; voltage-gated K⁺ channels open |
| Undershoot | below rest, briefly | K⁺ channels close slowly, so $V$ approaches $E_K$ |

```mermaid
flowchart LR
  D["Depolarization"] -->|"fast"| NA["Na⁺ channels open"]
  NA -->|"Na⁺ flows in"| D
  NA -->|"slower: inactivation"| I["Na⁺ channels inactivated"]
  D -->|"slower: delayed opening"| K["K⁺ channels open"]
  K -->|"K⁺ flows out"| RP["Repolarization"]
  I --> RP
  RP -->|"K⁺ channels close, inactivation recovers"| REST["Rest"]
```

### Why the peak approaches $E_\text{Na}$

At rest $P_\text{Na}/P_K$ is small and the GHK potential sits near $E_K$; at the peak the ratio is large and the potential heads for $E_\text{Na}$. Hodgkin and Katz showed that the squid axon's electrical activity depends on external Na⁺,[^hk] as the GHK equation predicts: with an illustrative peak ratio $P_\text{Na}/P_K = 20$ and mammalian concentrations the peak is +57 mV, and halving external Na⁺ lowers it to +39 mV (Exercise 1). The peak stays below $E_\text{Na}$ because K⁺ never stops being permeant.

### Threshold and all-or-none

Threshold is an instability, not a fixed voltage stored in the cell. Below it, the extra Na⁺ current from a small depolarization is outweighed by the extra K⁺ and leak current it also drives, and the membrane relaxes back. Above it, Na⁺ wins, the depolarization opens more Na⁺ channels, and the loop runs away. The size of the spike is then set by the channels and the gradients, not by the stimulus: in the model below, a pulse at 0.9 times threshold peaks at −60 mV, while 1.1, 2 and 4 times threshold all give a spike of +38 to +41 mV. Stimulus strength is encoded instead in the **frequency** of spikes ([[Neuron]], Exercise 5).[^ap]

### Refractory periods

Right after a spike, the Na⁺ channels are inactivated and cannot reopen: during this **absolute refractory period** no stimulus, however strong, fires a second spike. As inactivation recovers while K⁺ channels are still open, a second spike is possible but needs a stronger stimulus: the **relative refractory period**.[^ap][^alberts11] The two-pulse test of the code below measures this in the model: a second pulse 6 ms after the first fails even at 20 times the normal threshold; 10 ms after, it needs 3.8 times threshold; after 16 ms the threshold is back to normal.

![[action-potential-conductances.svg]]

### Few ions, large swing

The voltage swing only charges the membrane capacitance, about 1 µF/cm² ([[Capacitance]]).[^pboc] For $\Delta V = 105$ mV the minimum charge is $c_m\Delta V = 1.05 \times 10^{-3}$ C/m², or $c_m\Delta V/e \approx 6600$ Na⁺ ions per µm². For a cylindrical axon of diameter $d$, the internal concentration then rises by $\Delta c = 4c_m\Delta V/(Fd)$: 0.044 mM for $d = 1$ µm (0.4 % of a 10 mM internal Na⁺) and 0.09 µM for $d = 500$ µm. One spike leaves the gradients almost intact, which is why a cell can fire many spikes before the Na⁺-K⁺ pump has to catch up; thin axons are the ones that load up fastest.

### Propagation

A spike at one patch of membrane drives current along the axon that depolarizes the next patch to threshold, where new channels regenerate it. The patch just behind is refractory, so the impulse cannot turn back and travels one way. In myelinated axons the spike is regenerated only at the nodes of Ranvier, where Na⁺ channels are concentrated, and jumps from node to node: **saltatory conduction**, faster than continuous conduction. Wider axons also conduct faster.[^alberts11][^ap]

## Advanced (L3)

### The conductance picture

Hodgkin and Huxley wrote the membrane as a capacitor in parallel with three conductances,[^hh]

$$C_m\frac{dV}{dt} = I_\text{ext} - \bar g_\text{Na}\, m^3 h\,(V - E_\text{Na}) - \bar g_K\, n^4 (V - E_K) - \bar g_L (V - E_L),$$

with maximal conductances 120, 36 and 0.3 mS/cm² and $C_m = 1$ µF/cm².[^hh][^dayan] The gating variables $m$ (fast Na⁺ activation), $h$ (slower Na⁺ inactivation) and $n$ (slow K⁺ activation) each relax towards a voltage-dependent steady state with first-order kinetics; their rate functions, the voltage clamp that measured them and the analysis of the model belong to the [[Hodgkin-Huxley Model]]. Here the model is a tool to see the action potential's properties: in the figure, $g_\text{Na}$ rises and collapses within 2 ms while $g_K$ rises later and decays over about 10 ms.

> [!tip] In plain words
> The voltage moves as long as the currents do not cancel. Each membrane current is a conductance times how far $V$ is from the value where that current stops. The gates $m$, $h$, $n$ (0 to 1) open and close the sodium and potassium paths.

**Energy cost.** In this model at 6.3 °C, 13.5 times more Na⁺ enters than the minimum $c_m\Delta V$ (code below), because the Na⁺ and K⁺ currents overlap in time: charge enters and leaves at once. Every extra ion is work for the Na⁺-K⁺ pump, so the overlap measures the spike's metabolic inefficiency.

### Cable theory and conduction speed

Below threshold, current spreading along an axon leaks through the membrane. With specific membrane resistance $R_m$ (Ω cm²), axial resistivity $R_i$ (Ω cm) and diameter $d$, the resistances per unit length are $r_m = R_m/(\pi d)$ and $r_i = 4R_i/(\pi d^2)$, and a steady voltage decays as $e^{-x/\lambda}$ with the **length constant**

$$\lambda = \sqrt{\frac{r_m}{r_i}} = \sqrt{\frac{R_m\, d}{4R_i}}.$$

> [!tip] In plain words
> A signal below threshold travels far when current leaks out with difficulty (large $R_m$) and flows easily along the inside (small $R_i$). A thicker axon helps, but slowly: four times the diameter gives twice the distance.

The membrane charges with the time constant $\tau_m = R_m c_m$, independent of area and typically 10 to 100 ms.[^dayan] With illustrative $R_m = 10^4$ Ω cm² and $R_i = 100$ Ω cm, $\tau_m = 10$ ms and $\lambda = 0.5$ mm for $d = 1$ µm. A spike advances by about $\lambda$ in a time set by the membrane kinetics, which do not depend on $d$, so for unmyelinated axons $v \propto \lambda \propto \sqrt d$: quadrupling the diameter only doubles the speed. Myelin instead thickens the insulating layer between nodes, which raises $R_m$ and lowers $c_m$ (a capacitor with a thicker dielectric, [[Capacitance]]), so the spread between nodes is both farther and faster.

### Other excitable membranes

Cardiac muscle cells fire action potentials with a long plateau, sustained by Ca²⁺ entry through voltage-gated Ca²⁺ channels, which prolongs their refractory period.[^ap] The ingredients are the same (voltage-gated channels, Nernst potentials, membrane capacitance) with different channels and time constants, which is why conductance-based models carry over from neurons to the heart.

## Mathematical representation

- $V$ membrane potential (mV); $C_m$ or $c_m$ specific capacitance (µF/cm²); $\bar g_i$ maximal conductances (mS/cm²); $E_i$ Nernst potentials ([[Nernst Equation]]); $I_\text{ext}$ injected current (µA/cm²).
- **Membrane equation**: $C_m \dfrac{dV}{dt} = I_\text{ext} - \sum_i g_i(V, t)\,(V - E_i)$.
- **Gating**: $\dfrac{dx}{dt} = \alpha_x(V)(1 - x) - \beta_x(V)\,x$ for $x \in \{m, h, n\}$, $g_\text{Na} = \bar g_\text{Na}m^3h$, $g_K = \bar g_K n^4$.
- **Minimum charge per spike**: $Q = c_m\Delta V$ per area; concentration change in a cylinder of diameter $d$: $\Delta c = 4c_m\Delta V/(Fd)$.
- **Passive cable**: $\lambda^2 \dfrac{\partial^2 V}{\partial x^2} = \tau_m\dfrac{\partial V}{\partial t} + (V - V_\text{rest})$, with $\lambda = \sqrt{R_m d/4R_i}$ and $\tau_m = R_m c_m$.
- **Speed scaling** (unmyelinated): $v \sim \lambda/\tau \propto \sqrt d$.

## Computational representation

A patch of squid-axon membrane with the Hodgkin-Huxley conductances, in the modern sign convention (rest near −65 mV) and with the rate functions for 6.3 °C,[^hh][^dayan] integrated by forward Euler with a 0.01 ms step (halving errors were checked: a 0.002 ms step changes the peak by 0.2 mV).

```python
import math

C_M = 1.0                                   # µF/cm^2
G_NA, G_K, G_L = 120.0, 36.0, 0.3           # mS/cm^2, Hodgkin-Huxley 1952
E_NA, E_K, E_L = 50.0, -77.0, -54.387       # mV, modern sign convention (rest near -65 mV)


def vtrap(x, y):
    """x / (1 - exp(-x / y)), with its limit y at x = 0."""
    return y if abs(x) < 1e-7 else x / (1 - math.exp(-x / y))


def rates(V):
    """Opening and closing rates (1/ms) of the gates m, h (Na+) and n (K+) at 6.3 °C."""
    return (0.1 * vtrap(V + 40, 10), 4 * math.exp(-(V + 65) / 18),
            0.07 * math.exp(-(V + 65) / 20), 1 / (1 + math.exp(-(V + 35) / 10)),
            0.01 * vtrap(V + 55, 10), 0.125 * math.exp(-(V + 65) / 80))


def simulate(stim, t_end=30.0, dt=0.01):
    """Forward-Euler integration of a membrane patch; stim(t) in µA/cm^2.
    Returns time (ms), V (mV), g_Na and g_K (mS/cm^2), Na+ charge (nC/cm^2)."""
    V = -65.0
    am, bm, ah, bh, an, bn = rates(V)
    m, h, n = am / (am + bm), ah / (ah + bh), an / (an + bn)    # steady state at rest
    out, q_na = {"t": [], "V": [], "gNa": [], "gK": []}, 0.0
    for i in range(int(t_end / dt)):
        t = i * dt
        g_na, g_k = G_NA * m**3 * h, G_K * n**4
        i_na = g_na * (V - E_NA)
        q_na += -i_na * dt                                        # inward Na+ charge, nC/cm^2
        dV = (stim(t) - i_na - g_k * (V - E_K) - G_L * (V - E_L)) / C_M
        am, bm, ah, bh, an, bn = rates(V)
        m += dt * (am * (1 - m) - bm * m)
        h += dt * (ah * (1 - h) - bh * h)
        n += dt * (an * (1 - n) - bn * n)
        V += dt * dV
        for key, val in zip(out, (t, V, g_na, g_k)):
            out[key].append(val)
    out["qNa"] = q_na
    return out


def pulse(start, width, amp):
    return lambda t: amp if start <= t < start + width else 0.0


def count_spikes(V, level=0.0):
    """Number of upward crossings of `level` (mV): a minimal spike detector."""
    return sum(1 for a, b in zip(V, V[1:]) if a < level <= b)


def threshold(fires, lo=0.0, hi=20.0, steps=25):
    """Smallest amplitude for which fires(amp) is True, by bisection (None if hi fails)."""
    if not fires(hi):
        return None
    for _ in range(steps):
        mid = (lo + hi) / 2
        lo, hi = (lo, mid) if fires(mid) else (mid, hi)
    return hi


thr = threshold(lambda a: count_spikes(simulate(pulse(5.0, 1.0, a))["V"]) > 0)
print(f"threshold of a 1 ms pulse: {thr:.2f} µA/cm^2")
for f in (0.9, 1.1, 2, 4):
    print(f"  {f:3} x threshold -> peak {max(simulate(pulse(5.0, 1.0, f * thr))['V']):+6.1f} mV")

spike = simulate(pulse(5.0, 1.0, 2 * thr))
v = spike["V"]
k = v.index(max(v))
print(f"rest {v[0]:.1f} mV, peak {v[k]:+.1f} mV at {spike['t'][k]:.2f} ms, undershoot {min(v[k:]):.1f} mV")
q_min = C_M * (v[k] - v[0])                                   # nC/cm^2 needed to charge the capacitor
print(f"Na+ charge {spike['qNa']:.0f} nC/cm^2 = {spike['qNa'] / q_min:.1f} x C*dV ({q_min:.0f} nC/cm^2)")

print("gap (ms)  second-pulse threshold / first")
for gap in (6, 8, 10, 12, 14, 16, 20):
    first = pulse(5.0, 1.0, 2 * thr)
    fires = lambda a, g=gap: count_spikes(simulate(lambda t: first(t) + pulse(5.0 + g, 1.0, a)(t),
                                                   t_end=45.0)["V"]) == 2
    t2 = threshold(fires, hi=20 * thr)
    print(f"{gap:8d}  {'> 20' if t2 is None else f'{t2 / thr:.2f}'}")
```

```text
threshold of a 1 ms pulse: 6.91 µA/cm^2
  0.9 x threshold -> peak  -59.7 mV
  1.1 x threshold -> peak  +37.6 mV
    2 x threshold -> peak  +40.2 mV
    4 x threshold -> peak  +41.2 mV
rest -65.0 mV, peak +40.2 mV at 6.92 ms, undershoot -76.2 mV
Na+ charge 1420 nC/cm^2 = 13.5 x C*dV (105 nC/cm^2)
gap (ms)  second-pulse threshold / first
       6  > 20
       8  7.21
      10  3.77
      12  2.24
      14  1.43
      16  1.02
      20  0.85
```

All-or-none, the refractory recovery and the cost in ions come out of one ODE system. The squid rates are for 6.3 °C, hence the slow time course compared with mammalian neurons at body temperature. The value below 1 at 20 ms is a short period of slightly raised excitability in this model, after the undershoot.

## Worked example

> [!example] How much Na⁺ does one spike move? (illustrative geometry)
> A spherical cell body of radius 10 µm, with 10 mM Na⁺ inside, fires one spike of amplitude 105 mV.
> 1. **Charge per area**: $c_m\Delta V = 10^{-2}\ \text{F/m}^2 \times 0.105\ \text{V} = 1.05 \times 10^{-3}$ C/m², i.e. $6.6 \times 10^{15}$ ions/m² or 6600 per µm².[^pboc][^nist]
> 2. **Area**: $4\pi r^2 = 1257$ µm², so about $8.2 \times 10^6$ Na⁺ ions at minimum.
> 3. **Ions inside**: volume $\frac{4}{3}\pi r^3 = 4.19 \times 10^{-15}$ m³; $10\ \text{mol/m}^3 \times 4.19 \times 10^{-15} \times N_A = 2.5 \times 10^{10}$ Na⁺.
> 4. **Fraction**: $8.2 \times 10^6 / 2.5 \times 10^{10} = 3.3 \times 10^{-4}$. With the model's 13.5-fold overlap, $4.4 \times 10^{-3}$: still under half a percent per spike.
> 5. **Reading.** A spike changes the voltage completely and the concentrations hardly at all; the Nernst and GHK potentials therefore stay valid from one spike to the next, and the pump works on a slow timescale.

## Common misconceptions

> [!warning] "During a spike, Na⁺ floods the cell and equalizes the concentrations"
> Only a tiny fraction of the cell's Na⁺ crosses the membrane (Worked example). The voltage reverses because the membrane capacitance needs little charge, not because the gradients collapse.

> [!warning] "The Na⁺-K⁺ pump repolarizes the membrane"
> Repolarization is passive: Na⁺ channels inactivate and voltage-gated K⁺ channels let K⁺ flow out down its gradient.[^alberts11] The pump restores the small concentration changes over many spikes.

> [!warning] "A stronger stimulus makes a bigger spike"
> Above threshold the amplitude barely changes (+38 to +41 mV in the model for 1.1 to 4 times threshold). Intensity is coded by spike frequency.[^ap]

> [!warning] "The spike flows down the axon like current in a wire"
> Passive current decays over the length constant $\lambda$, a fraction of a millimetre in thin axons. The spike travels because channels regenerate it at each patch or node, which is also why it does not shrink with distance.

## Exercises

> [!question] Exercise 1 (L2)
> With the GHK equation at 37 °C, mammalian concentrations (K⁺ 140 in, 5 out; Na⁺ 10 in, 145 out) and an illustrative peak ratio $P_\text{Na}/P_K = 20$, compute the peak potential. Recompute with external Na⁺ halved, and compare both with $E_\text{Na}$.

> [!success]- Solution
> $26.73 \ln\frac{5 + 20 \times 145}{140 + 20 \times 10} = +57.3$ mV against $E_\text{Na} = +71.5$ mV. With 72.5 mM outside: $26.73 \ln\frac{5 + 1450}{340} = +38.9$ mV against $E_\text{Na} = 26.73 \ln 7.25 = +52.9$ mV. The peak drops by 18 mV, tracking $E_\text{Na}$: the logic of the Hodgkin-Katz experiment.[^hk]

> [!question] Exercise 2 (L2)
> Name the state of the voltage-gated Na⁺ and K⁺ channels at rest, at the peak, during the falling phase and during the undershoot. Use it to explain why an action potential in the middle of an axon travels only forward.

> [!success]- Solution
> Rest: Na⁺ closed (ready), K⁺ closed. Peak: Na⁺ open, K⁺ opening. Falling phase: Na⁺ inactivated, K⁺ open. Undershoot: Na⁺ recovering from inactivation, K⁺ still partly open. A spike started at one end (or arriving from upstream) leaves inactivated Na⁺ channels behind it, so only the membrane ahead can be brought to threshold. A spike started artificially in the middle of an axon would, in fact, travel both ways: direction comes from the history of the membrane, not from its structure.

> [!question] Exercise 3 (L2)
> In the model, no second spike can be fired within about 6 ms of the first. What is the highest firing rate this allows? Why do real neurons at body temperature fire faster than this estimate suggests?

> [!success]- Solution
> One spike per 6 ms is at most about 170 Hz, and in practice less, because during the relative refractory period the next spike needs a stronger drive. The model's rates are for a squid axon at 6.3 °C; channel kinetics are faster at higher temperature, which shortens every phase, refractory periods included.

> [!question] Exercise 4 (L3)
> With $R_m = 10^4$ Ω cm² and $R_i = 100$ Ω cm (illustrative), compute $\lambda$ for $d$ = 1, 4 and 500 µm, and $\tau_m$ for $c_m = 1$ µF/cm². By how much does the conduction speed of an unmyelinated axon change from 1 to 4 µm?

> [!success]- Solution
> $\lambda = \sqrt{R_m d/4R_i}$ with $d$ in cm: $\sqrt{10^4 \times 10^{-4}/400} = 0.05$ cm = 0.5 mm; 1.0 mm for 4 µm; 11.2 mm for 500 µm. $\tau_m = 10^4 \times 10^{-6} = 10^{-2}$ s = 10 ms. Speed scales as $\lambda/\tau_m \propto \sqrt d$: four times the diameter, twice the speed. Getting a hundred times faster by width alone needs ten thousand times the diameter, which is why vertebrates rely on myelin.

> [!question] Exercise 5 (L3, Python)
> Using `simulate` and `count_spikes`, inject a constant current of 5, 10 and 20 µA/cm² from $t = 5$ ms for 100 ms and count spikes. What do the results say about how the model codes stimulus intensity?

> [!success]- Solution
> ```python
> for amp in (5.0, 10.0, 20.0):
>     trace = simulate(lambda t, a=amp: a if t >= 5.0 else 0.0, t_end=105.0)
>     print(f"{amp:4.0f} µA/cm^2 for 100 ms -> {count_spikes(trace['V'])} spikes")
> ```
> Output: `5 ... -> 1 spikes`, `10 ... -> 7 spikes`, `20 ... -> 9 spikes`. A weak steady drive gives a single onset spike, stronger drives give repetitive firing whose rate grows with intensity: amplitude stays fixed, frequency carries the message. The jump from 1 spike to sustained firing is a property of this model's channel kinetics, not of all neurons.

## Mastery checklist

- [ ] 1 Recognized: I can sketch an action potential with its phases and typical voltages, and name the channels behind each phase.
- [ ] 2 Understood: I can explain threshold as a positive feedback instability, all-or-none behaviour, the two refractory periods and one-way propagation.
- [ ] 3 Practiced: I can compute ions per spike, length constants and speed scaling, and simulate a spike with the conductance model in Python.
- [ ] 4 Applied: I detected spikes in a real recording, or fitted or perturbed a conductance model to reproduce a recorded spike.
- [ ] 5 Explained: I can teach why the peak tracks $E_\text{Na}$, why spikes cost energy, how myelin speeds conduction, and what changes in cardiac cells.

## References

[^alberts11]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), ch. 11, treatment of ion channels and the electrical properties of membranes (voltage-gated Na⁺ channels, their inactivation, voltage-gated K⁺ channels and repolarization, myelination and saltatory conduction at the nodes of Ranvier).
[^ap]: [[Anatomy and Physiology 2e (OpenStax)]], chapters on nervous tissue (resting potential about −70 mV, threshold about −55 mV, peak about +30 mV, absolute and relative refractory periods, all-or-none firing and frequency coding, saltatory conduction, effect of axon diameter; muscle cells as excitable cells) and on the heart (cardiac action potential plateau sustained by Ca²⁺ channels).
[^hk]: [[Hodgkin 1949 - The Effect of Sodium Ions on the Electrical Activity of the Giant Axon of the Squid]], *Journal of Physiology* 108(1):37-77 (dependence of the axon's electrical activity on external sodium).
[^hh]: [[Hodgkin 1952 - A Quantitative Description of Membrane Current and Its Application to Conduction and Excitation in Nerve]], *Journal of Physiology* 117(4):500-544 (membrane capacity in parallel with Na⁺, K⁺ and leak conductances with gating kinetics; maximal conductances 120, 36 and 0.3 mS/cm²; squid axon at 6.3 °C; computed action potentials, threshold and refractoriness).
[^dayan]: [[Theoretical Neuroscience (Dayan)]], ch. 5 "Model Neurons I: Neuroelectronics" (single-compartment conductance models, the Hodgkin-Huxley model in the modern sign convention; membrane time constant $\tau_m = r_m c_m$, independent of area, typically 10 to 100 ms).
[^pboc]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), treatment of biological electricity (membrane capacitance of about 1 µF/cm²).
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA: elementary charge and Avogadro constant, exact since the 2019 SI.
