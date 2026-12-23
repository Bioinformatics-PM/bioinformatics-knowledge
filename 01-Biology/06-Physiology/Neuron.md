---
aliases:
  - Nerve Cell
  - Neurone
  - Cellule nerveuse
  - Synaptic Transmission
tags:
  - type/concept
  - domain/biology
  - domain/physics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Nervous System]]"
  - "[[Membrane Potential]]"
  - "[[Cell Membrane]]"
  - "[[Membrane Transport]]"
  - "[[Cell Signaling]]"
related:
  - "[[Action Potential]]"
  - "[[Ion Channel]]"
  - "[[Goldman-Hodgkin-Katz Equation]]"
  - "[[Hodgkin-Huxley Model]]"
  - "[[Nernst Equation]]"
  - "[[Endomembrane System]]"
  - "[[Tissue]]"
  - "[[Cell Type Annotation]]"
  - "[[Drug Target]]"
  - "[[Binomial Distribution]]"
projects: []
sources:
  - "[[Anatomy and Physiology 2e (OpenStax)]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Biology 2e (OpenStax)]]"
---

# Neuron

> [!abstract]
> A neuron is a cell built to pass on signals: it collects inputs on its dendrites, decides at its trigger zone whether to fire an all-or-none action potential, sends that spike along its axon, and hands the message to the next cell by releasing a neurotransmitter at a synapse.

## Definition

A **neuron** is an electrically excitable cell of nervous tissue that receives, integrates and transmits signals: electrically inside the cell, as graded potentials and action potentials, and, at most synapses, chemically between cells, through the release of a neurotransmitter that binds receptors on the target cell.[^ap][^alberts][^bio7]

## Why it matters

- **Electrophysiology data.** Voltage recordings and spike trains are time series of the membrane potential of neurons; their analysis starts from the physics of [[Membrane Potential]], [[Ion Channel]] and [[Action Potential]], and from integrate-and-fire models like the one below.
- **Drugs act at synapses.** Transmitter-gated channels and the other synaptic proteins are major targets of psychoactive drugs, which makes neuronal genes a large family of [[Drug Target|drug targets]].[^alberts]
- **Cell types in brain data.** A neuron's transmitter, receptors and channels are proteins it expresses, so neuronal subtypes are expression programs: brain single-cell datasets are annotated with these gene families ([[Cell Type Annotation]]), and bulk brain samples mix neurons with glial cells ([[Nervous System]]).[^ap]
- **Same physics, other cells.** Excitability is not exclusive to neurons: muscle cells also fire action potentials, which is why the neuron is the reference case for [[Tissue|excitable tissues]].[^ap]

## Core (L2)

![[neuron-anatomy-chemical-synapse.svg]]

### A cell polarized for one direction of flow

| Part | Role |
|---|---|
| Dendrites | Receive synaptic inputs |
| Cell body (soma) | Nucleus and protein synthesis; sums inputs with the dendrites |
| Axon hillock and initial segment | Trigger zone, where action potentials start |
| Axon | Conducts action potentials, often over long distances; may be wrapped in myelin |
| Axon terminals | Release neurotransmitter at synapses |

Sources for the table: [^ap][^alberts]. Myelin is made by glial cells (oligodendrocytes in the central nervous system, Schwann cells in the peripheral one), which wrap the axon in many layers of membrane, leaving short gaps, the **nodes of Ranvier**.[^ap]

### Inputs are graded, outputs are all-or-none

1. **Postsynaptic potentials are graded.** A transmitter that opens channels letting Na⁺ in depolarizes the membrane: an **excitatory postsynaptic potential (EPSP)**. One that opens Cl⁻ or K⁺ channels holds the membrane near or below rest: an **inhibitory postsynaptic potential (IPSP)**. Their size depends on how much transmitter arrived, and they fade with distance and time.[^ap][^alberts]
2. **Summation.** Inputs from many synapses at once (**spatial summation**) and inputs arriving in quick succession at one synapse (**temporal summation**) add up at the trigger zone.[^ap]
3. **Threshold.** If the trigger zone depolarizes from rest (about −70 mV) to threshold (about −55 mV), an action potential fires; below threshold, nothing propagates.[^ap]
4. **Frequency coding.** Every spike of a given neuron has the same shape and size, so a stronger combined input is encoded as a **higher firing frequency**, not a bigger spike.[^alberts]

### The action potential, seen from the neuron

The mechanism belongs to [[Action Potential]] and its quantitative model to the [[Hodgkin-Huxley Model]]; here is what the neuron needs from it.

| Phase | What opens or closes | Membrane potential |
|---|---|---|
| Depolarization | Voltage-gated Na⁺ channels open, Na⁺ rushes in (positive feedback) | from threshold (−55 mV) up to about +30 mV |
| Repolarization | Na⁺ channels inactivate; voltage-gated K⁺ channels open, K⁺ leaves | back towards rest |
| Hyperpolarization | K⁺ channels close slowly | briefly below rest |

Sources for the table: [^ap][^alberts]. During the **absolute refractory period** the inactivated Na⁺ channels cannot reopen, so no second spike is possible; during the **relative refractory period** a stronger stimulus is needed. Refractoriness keeps a spike moving forward, away from the membrane it just crossed, and caps the firing rate.[^ap]

### Propagation and myelin

An action potential spreads because the depolarized patch pushes the next patch to threshold, where new channels regenerate it. In an unmyelinated axon this happens patch after patch (**continuous conduction**). In a myelinated axon, the insulating sheath lets the current spread passively under it and the spike is regenerated only at the nodes of Ranvier, where Na⁺ channels are concentrated: **saltatory conduction**, faster and cheaper in pumped ions. A larger axon diameter also speeds conduction.[^ap][^alberts] In multiple sclerosis, the loss of myelin in the central nervous system disrupts conduction.[^ap]

### Chemical synaptic transmission

```mermaid
flowchart LR
  A["Action potential<br/>reaches the terminal"] --> B["Voltage-gated Ca²⁺<br/>channels open"]
  B --> C["Ca²⁺ entry triggers<br/>vesicle fusion (exocytosis)"]
  C --> D["Transmitter diffuses<br/>across the cleft"]
  D --> E["Binds receptors:<br/>ionotropic (fast)<br/>or G-protein-coupled (slow)"]
  E --> F["EPSP or IPSP<br/>in the target cell"]
  D --> G["Removal: enzyme,<br/>reuptake or diffusion"]
```

- **Calcium couples electricity to secretion.** Ca²⁺ is about 10⁴ times more concentrated outside the cell than in the cytosol ([[Membrane Potential]]), so opening Ca²⁺ channels floods the terminal, and the Ca²⁺ rise triggers the fusion of synaptic vesicles with the plasma membrane ([[Endomembrane System]]).[^alberts]
- **Two receptor classes.** **Transmitter-gated ion channels** (ionotropic receptors) convert the chemical signal directly into an ion current within milliseconds; **G-protein-coupled receptors** (metabotropic) act through second messengers, more slowly and for longer ([[Cell Signaling]]).[^alberts][^alberts15]
- **Termination.** The signal must stop: acetylcholine is hydrolyzed in the cleft by acetylcholinesterase, while many other transmitters are taken back up into the terminal or into glia.[^alberts][^ap]
- **Electrical synapses** also exist: gap junctions let current pass directly between two cells, without a transmitter.[^ap]

| Transmitter | Typical effect | Where |
|---|---|---|
| Acetylcholine | Excitatory on skeletal muscle | Neuromuscular junction; also autonomic and central synapses |
| Glutamate | Excitatory | Main excitatory transmitter of the vertebrate central nervous system |
| GABA | Inhibitory | Main inhibitory transmitter of the brain |
| Glycine | Inhibitory | Spinal cord and brainstem |
| Dopamine, serotonin, noradrenaline | Mostly modulatory, through G-protein-coupled receptors | Central nervous system; noradrenaline also in the sympathetic system |

Sources for the table: [^alberts][^ap].

## Advanced (L3)

- **The receptor decides the sign.** The same transmitter can excite one cell and inhibit another: acetylcholine makes skeletal muscle cells contract through a transmitter-gated channel but slows the heart through a G-protein-coupled receptor.[^alberts15] Annotating a synapse as "excitatory" is a statement about the receptor, not about the molecule.
- **A neuron as a threshold unit.** Weighted summation of graded inputs, a threshold, an all-or-none output and frequency coding make the neuron a nonlinear integrator; the leaky integrate-and-fire model below keeps exactly these features and drops the channel dynamics of the [[Hodgkin-Huxley Model]].
- **Plasticity.** Synaptic strength changes with use. In long-term potentiation at glutamatergic synapses, NMDA receptor channels open only when glutamate binds **and** the postsynaptic membrane is depolarized; the Ca²⁺ they admit triggers a lasting increase in the synapse's response, a cellular basis for learning and memory.[^alberts]
- **Pharmacology.** Many drugs used against insomnia, anxiety, depression and schizophrenia act on transmitter-gated channels or on transmitter reuptake, so the gene families of channels, receptors and transporters are where neurology meets [[Drug Discovery]].[^alberts]

## Mathematical representation

**Leaky integrate-and-fire (LIF).** Below threshold, the membrane behaves as a capacitor $C_m$ in parallel with a leak resistance $R_m$ ([[Membrane Potential#Mathematical representation]]):

$$\tau_m \frac{dV}{dt} = -(V - V_\text{rest}) + R_m I(t), \qquad \tau_m = R_m C_m,$$

with the rule: if $V \ge V_\text{th}$, record a spike and reset $V \leftarrow V_\text{reset}$. $V$ is the membrane potential, $I(t)$ the synaptic current, $\tau_m$ the membrane time constant.

> [!tip] In plain words
> The membrane is like a leaky bucket: the current fills it, and the leak pulls the voltage back toward rest, harder the farther away it is. $\tau_m$ says how slowly it reacts. A constant current holds it $R_m I$ above rest, unless it fires first.

**Summation.** Model each EPSP as an instantaneous jump $\Delta V$ at time $t_k$. The equation is linear below threshold, so

$$V(t) = V_\text{rest} + \sum_{t_k \le t} \Delta V\, e^{-(t - t_k)/\tau_m}.$$

> [!tip] In plain words
> Each input gives a small jump that then fades away. The voltage is the resting value plus what is left of all past jumps. Inputs close together pile up; inputs far apart have faded before the next one arrives.

$n$ EPSPs spaced $\delta$ apart reach $\Delta V \sum_{j=0}^{n-1} e^{-j\delta/\tau_m}$ just after the last one, which never exceeds $\Delta V / (1 - e^{-\delta/\tau_m})$: input frequency, not only input number, decides whether threshold is reached.

**Rate coding.** With a constant drive $R_m I > \theta = V_\text{th} - V_\text{rest}$ and reset to rest, the time to threshold is $T = \tau_m \ln \frac{R_m I}{R_m I - \theta}$, so the firing rate is $f = 1/(T + t_\text{ref})$ with refractory time $t_\text{ref}$, and $f = 0$ when $R_m I \le \theta$.

**Quantal release.** Model a terminal as $n$ independent release sites, each releasing one vesicle with probability $p$ per spike. The number released is $K \sim \text{Binomial}(n, p)$ ([[Binomial Distribution]]), with mean $m = np$ and failure probability $P(K = 0) = (1 - p)^n$.

## Computational representation

An Euler simulation of the LIF neuron, with illustrative parameters ($\tau_m = 10$ ms, rest −70 mV, threshold −55 mV, EPSPs of 7 mV).

```python
import math


def lif_spikes(input_times_ms, dv_mv=7.0, tau_ms=10.0, v_rest=-70.0, v_th=-55.0,
               v_reset=-70.0, t_end_ms=60.0, dt_ms=0.01):
    """Leaky integrate-and-fire neuron driven by instantaneous EPSPs of size dv_mv.
    Returns (spike times, peak voltage)."""
    inputs = sorted(round(t / dt_ms) for t in input_times_ms)
    v, peak, spikes = v_rest, v_rest, []
    for step in range(round(t_end_ms / dt_ms)):
        v += dt_ms * (-(v - v_rest) / tau_ms)          # leak towards rest (Euler step)
        v += dv_mv * inputs.count(step)                  # synaptic inputs arriving now
        peak = max(peak, v)
        if v >= v_th:                                    # threshold rule replaces the spike dynamics
            spikes.append(round(step * dt_ms, 2))
            v = v_reset
    return spikes, peak


for label, times in (("3 EPSPs, 2 ms apart", [5, 7, 9]), ("3 EPSPs, 20 ms apart", [5, 25, 45])):
    spikes, peak = lif_spikes(times)
    print(f"{label}: spikes at {spikes} ms, peak {peak:.1f} mV")

# Analytic check: peak after n EPSPs spaced dt (no spike) = dv * sum_k exp(-k dt / tau)
for dt in (2, 20):
    print(dt, round(-70 + 7 * sum(math.exp(-k * dt / 10) for k in range(3)), 2))


def release_failure(n_sites, p):
    """Binomial model: probability that no vesicle is released."""
    return (1 - p) ** n_sites


print(round(release_failure(5, 0.3), 3))
```

```text
3 EPSPs, 2 ms apart: spikes at [9.0] ms, peak -52.6 mV
3 EPSPs, 20 ms apart: spikes at [] ms, peak -61.9 mV
2 -52.58
20 -61.92
0.168
```

The same three inputs fire the cell when they arrive within a few membrane time constants and fail when spread out: temporal summation. A synapse with 5 sites at $p = 0.3$ transmits nothing on about 1 spike in 6.

## Worked example

> [!example] Will the trigger zone fire?
> A neuron at −70 mV (threshold −55 mV) receives, at the same moment, two EPSPs of +8 and +9 mV and one IPSP of −5 mV, as measured at the trigger zone (invented values).
> 1. **Spatial summation** (linear approximation): $-70 + 8 + 9 - 5 = -58$ mV. Below threshold: no action potential.
> 2. **Without the inhibitory input**: $-70 + 17 = -53$ mV, above threshold: the neuron fires.
> 3. **Where inhibition acts matters**: an IPSP generated close to the trigger zone loses less amplitude on the way than a distant EPSP, which is why inhibitory synapses on or near the soma are effective vetoes.
> 4. **Downstream**: the spike runs along the myelinated axon from node to node, and each terminal releases transmitter whatever the size of the input that triggered it.

## Common misconceptions

> [!warning] "A stronger stimulus makes a bigger action potential"
> Spikes are all-or-none. Intensity is coded by firing frequency (and by how many neurons are recruited), as the rate formula shows.

> [!warning] "A transmitter is excitatory or inhibitory by nature"
> The postsynaptic receptor decides: acetylcholine excites skeletal muscle and slows the heart.[^alberts15]

> [!warning] "The spike flows down the axon like current in a wire"
> Passive current fades within a short distance; the spike travels because channels regenerate it patch by patch, or node by node in myelinated axons.[^ap]

> [!warning] "Neurons pass electricity directly to each other"
> Electrical synapses exist, but at chemical synapses a cleft separates the cells and the electrical signal is converted into transmitter release and back.[^ap]

## Exercises

> [!question] Exercise 1 (L2)
> Put in order: transmitter binds receptors; voltage-gated Ca²⁺ channels open; vesicles fuse with the membrane; action potential reaches the terminal; postsynaptic potential; transmitter removed from the cleft.

> [!success]- Solution
> Action potential reaches the terminal → Ca²⁺ channels open → vesicles fuse (Ca²⁺-triggered exocytosis) → transmitter binds receptors → postsynaptic potential → removal. Removal starts as soon as transmitter is in the cleft; it sets how long the signal lasts.

> [!question] Exercise 2 (L2)
> Predict the effect on transmission at a neuromuscular junction of: (a) a drug that blocks voltage-gated Na⁺ channels in the axon; (b) removing Ca²⁺ from the extracellular fluid; (c) an acetylcholinesterase inhibitor.

> [!success]- Solution
> (a) No action potential reaches the terminal: no release, no contraction. (b) Spikes reach the terminal but no Ca²⁺ enters, so vesicles do not fuse: no release. (c) Acetylcholine is not hydrolyzed and stays in the cleft, so receptors are stimulated longer than normal.

> [!question] Exercise 3 (L2)
> With $\tau_m = 10$ ms, what depolarization do two EPSPs of 6 mV give when 5 ms apart? How many EPSPs spaced 5 ms apart are needed to reach 15 mV above rest, and why could no number of EPSPs reach 16 mV?

> [!success]- Solution
> Two EPSPs: $6(1 + e^{-0.5}) = 9.64$ mV. The sum $6 \sum_j e^{-0.5 j}$ reaches 14.96 mV after 8 EPSPs and 15.08 mV after 9, so **9** are needed. The geometric series is bounded by $6/(1 - e^{-0.5}) = 15.25$ mV: at this input rate, the leak removes charge as fast as it arrives, and 16 mV is out of reach. Only a higher input rate (or larger EPSPs) gets there.

> [!question] Exercise 4 (L3, Python)
> Using the rate formula, compute the firing rate of the LIF neuron ($\theta = 15$ mV, $\tau_m = 10$ ms, $t_\text{ref} = 2$ ms) for drives $R_m I$ of 10, 15, 16, 20, 30 and 60 mV. Describe the shape of the curve.

> [!success]- Solution
> ```python
> import math
>
> def lif_rate(ri_mv, theta_mv=15.0, tau_ms=10.0, t_ref_ms=2.0):
>     """Firing rate (Hz) for a constant drive R*I (mV) with reset to rest."""
>     if ri_mv <= theta_mv:
>         return 0.0
>     t_isi = tau_ms * math.log(ri_mv / (ri_mv - theta_mv)) + t_ref_ms
>     return 1000.0 / t_isi
>
> for ri in (10, 15, 16, 20, 30, 60):
>     print(ri, round(lif_rate(ri), 1))
> # 10 0.0 / 15 0.0 / 16 33.6 / 20 63.0 / 30 112.0 / 60 205.1
> ```
> Zero below the threshold drive (15 mV), then a steep rise and a slower, nearly linear increase, bounded by $1/t_\text{ref} = 500$ Hz. Input strength is converted into frequency: the neuron's output code.

> [!question] Exercise 5 (L3)
> A terminal has $n = 10$ release sites. Compare the failure probability for $p = 0.2$ and $p = 0.4$ with the binomial model and with its Poisson approximation $e^{-m}$. Raising extracellular Ca²⁺ increases $p$: what does it do to failures?

> [!success]- Solution
> $p = 0.2$: $m = 2$, $(0.8)^{10} = 0.107$, Poisson $e^{-2} = 0.135$. $p = 0.4$: $m = 4$, $(0.6)^{10} = 0.006$, Poisson $e^{-4} = 0.018$. The Poisson approximation needs small $p$ and overestimates failures here. More Ca²⁺ raises $p$, and failures drop steeply: release depends on Ca²⁺ entry, as in the synapse sequence.

## Mastery checklist

- [ ] 1 Recognized: I can name the parts of a neuron and the steps of chemical synaptic transmission.
- [ ] 2 Understood: I can explain graded versus all-or-none potentials, summation, refractoriness, saltatory conduction and why the receptor sets the sign of a synapse.
- [ ] 3 Practiced: I can compute summed EPSPs, LIF firing rates and binomial release failures, and simulate an LIF neuron.
- [ ] 4 Applied: I can read a spike train or a brain single-cell dataset in terms of neuron excitability, transmitter identity and receptor genes.
- [ ] 5 Explained: I can teach how a neuron converts graded inputs into a frequency code and where the simplifications of integrate-and-fire models break down.

## References

[^ap]: [[Anatomy and Physiology 2e (OpenStax)]], nervous tissue chapter: neuron structure (dendrites, cell body, axon hillock and initial segment, axon, terminals), glial cells and myelin, nodes of Ranvier, resting potential (about −70 mV), threshold (about −55 mV) and action potential peak (about +30 mV), refractory periods, continuous and saltatory conduction, multiple sclerosis, graded potentials and summation, chemical and electrical synapses, neurotransmitter removal; muscle as excitable tissue.
[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of ion channels and the electrical properties of membranes: voltage-gated Na⁺ and K⁺ channels, myelination and saltatory conduction, Ca²⁺-triggered transmitter release, transmitter-gated channels, excitatory and inhibitory transmitters, acetylcholinesterase, summation and frequency coding at the axon hillock, psychoactive drugs acting at synapses, NMDA receptors and long-term potentiation.
[^alberts15]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), ch. 15 "Cell Communication" (synaptic signaling; G-protein-coupled receptors; acetylcholine contracting skeletal muscle but slowing heart muscle).
[^bio7]: [[Biology 2e (OpenStax)]], Unit 7 "Animal Structure and Function".
