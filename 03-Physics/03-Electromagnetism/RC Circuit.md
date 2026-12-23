---
aliases:
  - RC Network
  - Resistor-Capacitor Circuit
  - Time Constant
  - Membrane Time Constant
  - Circuit RC
  - Constante de temps
tags:
  - type/concept
  - domain/physics
  - domain/biology
  - domain/mathematics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Capacitance]]"
  - "[[Ohm's Law]]"
  - "[[Electric Current]]"
  - "[[Electric Potential]]"
  - "[[Exponential Function]]"
  - "[[Ordinary Differential Equation]]"
related:
  - "[[Membrane Potential]]"
  - "[[Ion Channel]]"
  - "[[Action Potential]]"
  - "[[Hodgkin-Huxley Model]]"
  - "[[Linear Differential Equation]]"
  - "[[Euler Method]]"
  - "[[Viscosity]]"
  - "[[Harmonic Oscillator]]"
  - "[[Least Squares]]"
projects: []
sources:
  - "[[University Physics (OpenStax)]]"
  - "[[MIT 18.03SC - Differential Equations]]"
  - "[[Phillips 2018 - Membranes by the Numbers]]"
  - "[[Physical Biology of the Cell (Phillips)]]"
  - "[[Theoretical Neuroscience (Dayan)]]"
---

# RC Circuit

> [!abstract]
> A resistor and a capacitor together charge or discharge exponentially with the time constant $\tau = RC$; a patch of membrane is exactly such a circuit, and its time constant, tens of milliseconds, sets how fast a cell's voltage can follow its inputs.

## Definition

An **RC circuit** contains a resistance $R$ and a capacitance $C$. When the voltage applied to it changes abruptly, the capacitor's voltage does not jump: it approaches its new value exponentially, with the **time constant** $\tau = RC$. Charging from 0 toward a source voltage $V_0$, $V_C(t) = V_0\,(1 - e^{-t/\tau})$; discharging from $V_0$ through $R$, $V_C(t) = V_0\, e^{-t/\tau}$.[^uprc] With $R$ in ohms and $C$ in farads, $\tau$ is in seconds.

## Why it matters

- **The passive membrane.** A membrane is a capacitor (the bilayer, about 1 µF/cm²) in parallel with resistors (open [[Ion Channel|ion channels]]),[^phillips][^pboc] so its voltage responds to injected or synaptic current as an RC circuit with the membrane time constant $\tau_m$.[^dayan]
- **Reading electrophysiology data.** Fitting an exponential to the voltage response to a current step gives $\tau_m$, and with the input resistance, the cell's capacitance, hence its membrane area: the basic parameters that describe a recorded cell.
- **Models of excitable cells.** The [[Hodgkin-Huxley Model]] is an RC circuit whose resistors change with voltage and time; numerical neuron simulators integrate the RC equation step by step, so the stability limit of the time step (Exercise 4) is a practical concern.
- **The same mathematics everywhere.** First-order relaxation with a time constant describes a bead reaching terminal velocity ([[Viscosity]]), an overdamped spring ([[Harmonic Oscillator]]) and a first-order reaction.

## Core (L2)

**The equation.** In a loop with a source $V_0$, a resistor and a capacitor in series, the voltages add up to $V_0$ (Kirchhoff's loop rule): $V_0 = IR + q/C$, with $I = dq/dt$ the current that charges the capacitor ([[Ohm's Law]], [[Capacitance]]).[^uprc] Hence the first-order linear [[Ordinary Differential Equation]]
$$R\,\frac{dq}{dt} + \frac{q}{C} = V_0, \qquad \text{or} \qquad \tau\,\frac{dV_C}{dt} = V_0 - V_C.$$

> [!tip] In plain words
> The source's voltage is shared between the resistor, which lets the current through, and the capacitor, which stores the charge. As the capacitor fills, less is left to push the current, so filling slows down, like a tank whose level approaches that of its supply.

The capacitor voltage moves toward $V_0$ at a speed proportional to the remaining gap.

**Solutions.** With $V_C(0) = 0$, separating variables gives $\ln\!\big(1 - V_C/V_0\big) = -t/\tau$ ([[Exponential Function]]):
$$V_C(t) = V_0\big(1 - e^{-t/\tau}\big), \qquad I(t) = \frac{V_0}{R}\, e^{-t/\tau}.$$

> [!tip] In plain words
> The exponential is the part of the gap still to fill. After one $\tau$, the capacitor is at 63 % of $V_0$; after three $\tau$, at 95 %. The current fades along the same curve, because the remaining gap is what drives it.

The current is largest at the start, when the empty capacitor offers no opposing voltage, and dies out as it fills. Removing the source and closing the loop through $R$ discharges it: $V_C(t) = V_0\,e^{-t/\tau}$.[^uprc]

| $t$ | 0.5 $\tau$ | $\tau$ | $2\tau$ | $3\tau$ | $5\tau$ |
|---|---:|---:|---:|---:|---:|
| fraction charged | 0.393 | 0.632 | 0.865 | 0.950 | 0.993 |
| fraction left when discharging | 0.607 | 0.368 | 0.135 | 0.050 | 0.007 |

The half-time is $\tau\ln 2 = 0.693\,\tau$. Only $R$ and $C$ set the speed; the final voltage is $V_0$ whatever $R$.

**Bio: the membrane time constant.** A membrane patch of area $A$ has capacitance $C_m = c_m A$ and resistance $R_m = r_m/A$, where $c_m$ (F/m²) and $r_m$ (Ω m²) are the specific capacitance and resistance (conductances in parallel add with area, [[Ohm's Law]]). The leak branch also contains a battery, the resting potential $E_L$ (figure). Injecting a current $I$ into the cell: the current either charges the capacitor or leaks through the channels,
$$C_m\,\frac{dV}{dt} = -\frac{V - E_L}{R_m} + I \quad\Longrightarrow\quad V(t) = E_L + I R_m\big(1 - e^{-t/\tau_m}\big), \qquad \tau_m = R_m C_m = r_m c_m.$$

> [!tip] In plain words
> The injected current splits: part charges the membrane, part leaks out. At the start all of it charges; at the end all of it leaks, and the voltage settles $I R_m$ away from its resting value. After one $\tau_m$, 63 % of the way is done.

The area cancels: $\tau_m$ is a property of the membrane, independent of cell size; it typically lies between 10 and 100 ms.[^dayan] With $c_m = 1\ \mu\text{F/cm}^2$,[^phillips] that range means $r_m$ between $10^4$ and $10^5\ \Omega\,\text{cm}^2$ (derived: $r_m = \tau_m/c_m$).

![[rc-circuit-membrane-step-response.svg]]

## Advanced (L3)

**A membrane is a low-pass filter.** For a sinusoidal input current at angular frequency $\omega$, try $V = \text{Re}\,(\hat V e^{i\omega t})$ in $\tau\,dV/dt + V = R\,I$: $\hat V = R\hat I/(1 + i\omega\tau)$, so the voltage amplitude is reduced by $1/\sqrt{1 + (\omega\tau)^2}$ and lags behind. Inputs slower than the cutoff $f_c = 1/(2\pi\tau)$ pass, faster ones are smoothed: with $\tau_m = 20$ ms, $f_c = 8$ Hz, and a 100 Hz input keeps 8 % of its amplitude (Exercise 5). The same property makes the membrane **integrate**: inputs arriving within about $\tau_m$ of each other add up (temporal summation), while inputs separated by several $\tau_m$ do not.

**Response to any input.** Because the equation is linear ([[Linear Differential Equation]]), the response to an arbitrary current is a sum of responses to brief pulses: $V(t) - E_L = \int_0^t \frac{1}{C_m}\,e^{-(t-s)/\tau_m}\, I(s)\,ds$, the input filtered by an exponential kernel.

**Beyond the passive cell.** Two assumptions break in real neurons. Conductances depend on voltage and time, which makes the equation nonlinear and produces the [[Action Potential]] ([[Hodgkin-Huxley Model]]); and a long dendrite is not a single compartment: current leaks out along its length, so a model must split it into many RC patches joined by axial resistances (cable theory).

## Mathematical representation

$$\tau\,\frac{dV}{dt} = V_\infty - V, \qquad V(t) = V_\infty + \big(V(0) - V_\infty\big)\,e^{-t/\tau}, \qquad \tau = RC.$$

> [!tip] In plain words
> The voltage always heads for $V_\infty$, at a rate proportional to the distance left. From 0 toward 10 mV, it reaches 6.3 mV after one $\tau$ and 8.6 mV after two. A larger resistance or capacitance slows the trip.

$V$: capacitor (membrane) voltage (V); $V_\infty$: the voltage it relaxes to ($V_0$ when charging, 0 when discharging, $E_L + IR_m$ for a current step); $R$: resistance (Ω); $C$: capacitance (F); $I$: current (A); $c_m$, $r_m$: specific capacitance (F/m²) and resistance (Ω m²). One general formula covers every case: start, target, and $\tau$.

**Recovering $\tau$ from data.** $\ln\big(1 - (V - V(0))/(V_\infty - V(0))\big) = -t/\tau$: a straight line in $t$ with slope $-1/\tau$ ([[Least Squares]]).

## Computational representation

The membrane of an illustrative spherical cell of radius 10 µm (12.6 pF, as in [[Capacitance]]) with an input resistance of 1 GΩ (the value found in [[Ohm's Law]]), and a fit of $\tau$ to an invented noisy trace.

```python
import math
import random


def charging(t, v0, tau):
    """Capacitor voltage while charging from 0 toward v0 through R (tau = R C)."""
    return v0 * (1 - math.exp(-t / tau))


C = 1e-2 * 4 * math.pi * (10e-6) ** 2      # F, c_m = 1 uF/cm^2 = 1e-2 F/m^2, sphere of radius 10 um
R = 1e9                                     # Ohm, input resistance
tau = R * C
I = 10e-12                                  # A, current step
dv_inf = I * R
print(f"C = {C * 1e12:.1f} pF, tau = {tau * 1e3:.1f} ms, final shift = {dv_inf * 1e3:.1f} mV")
print(f"shift at 5 ms = {charging(5e-3, dv_inf, tau) * 1e3:.2f} mV, time to 90 % = {tau * math.log(10) * 1e3:.1f} ms")

# recover tau from a noisy current-step trace (invented data: 0.1 mV Gaussian noise)
random.seed(1)
ts = [i * 0.5e-3 for i in range(0, 61)]     # 0 to 30 ms
trace = [charging(t, dv_inf, tau) + random.gauss(0, 0.1e-3) for t in ts]
pts = [(t, math.log(1 - v / dv_inf)) for t, v in zip(ts, trace) if 0 < t <= 2 * tau]
n = len(pts)
mt, my = sum(t for t, _ in pts) / n, sum(y for _, y in pts) / n
slope = sum((t - mt) * (y - my) for t, y in pts) / sum((t - mt) ** 2 for t, _ in pts)
print(f"fitted tau = {-1 / slope * 1e3:.1f} ms from {n} points (true {tau * 1e3:.1f} ms)")
print(f"capacitance from tau / R: {-1 / slope / R * 1e12:.1f} pF")
```

```text
C = 12.6 pF, tau = 12.6 ms, final shift = 10.0 mV
shift at 5 ms = 3.28 mV, time to 90 % = 28.9 ms
fitted tau = 12.6 ms from 50 points (true 12.6 ms)
capacitance from tau / R: 12.6 pF
```

The fit uses only $t \le 2\tau$: near the plateau, $1 - V/V_\infty$ is comparable to the noise and its logarithm becomes meaningless.

## Worked example

> [!example] A current step into a small cell (illustrative values)
> A spherical cell of radius 10 µm has $C_m = 12.6$ pF ([[Capacitance]]) and an input resistance $R_m = 1$ GΩ. A 10 pA current step is injected.
> 1. **Time constant**: $\tau_m = R_m C_m = 10^9 \times 1.26 \times 10^{-11} = 12.6$ ms.
> 2. **Final shift**: $IR_m = 10^{-11} \times 10^9 = 10$ mV (picoamperes give millivolts because $R_m$ is in gigaohms).
> 3. **At 5 ms**: $10\,(1 - e^{-5/12.6}) = 3.28$ mV: the voltage has covered a third of its way.
> 4. **90 % of the shift**: $e^{-t/\tau} = 0.1$, $t = \tau\ln 10 = 28.9$ ms.
> 5. **Step off at 60 ms**: the voltage relaxes back with the same $\tau$; after 12.6 ms, 37 % of the shift remains (figure).
> 6. **A cell twice as large** (area $\times 4$): $C_m \times 4$, $R_m / 4$, same $\tau_m$, but the same current now gives only a 2.5 mV shift.

## Common misconceptions

> [!warning] "The capacitor is charged after one time constant"
> After $\tau$ it has covered 63 % of the way; 95 % takes $3\tau$, and an exponential never strictly finishes. "Fully charged" in practice means $5\tau$ (99.3 %).

> [!warning] "Bigger cells have longer time constants"
> $\tau_m = r_m c_m$: capacitance grows with area while resistance falls with it, and area cancels.[^dayan] Cell size changes the input resistance, hence the voltage produced by a given current, not the speed.

> [!warning] "A larger resistance gives a smaller final voltage when charging"
> In the series charging circuit the final voltage is $V_0$, whatever $R$; $R$ only slows the approach. (For the membrane driven by a current, the final shift $IR_m$ does depend on $R_m$: check which quantity is imposed, voltage or current.)

## Exercises

> [!question] Exercise 1 (L2)
> A 10 µF capacitor is charged through 100 kΩ from a 5.0 V source. Find $\tau$, the voltage at $t = \tau$ and $t = 3\tau$, the half-time, and the initial current.

> [!success]- Solution
> $\tau = 10^5 \times 10^{-5} = 1.0$ s. $V(\tau) = 5.0 \times 0.632 = 3.16$ V; $V(3\tau) = 5.0 \times 0.950 = 4.75$ V. Half-time $0.693$ s. $I(0) = V_0/R = 50$ µA.

> [!question] Exercise 2 (L2)
> A membrane has $c_m = 1\ \mu\text{F/cm}^2$ and $r_m = 2 \times 10^4\ \Omega\,\text{cm}^2$ (assumed). Compute $\tau_m$, then $R_m$ and $C_m$ for cells of membrane area 1000 µm² and 4000 µm².

> [!success]- Solution
> $\tau_m = r_m c_m = 2 \times 10^4 \times 10^{-6} = 20$ ms for both. 1000 µm² $= 10^{-5}$ cm²: $C_m = 10$ pF, $R_m = 2 \times 10^4/10^{-5} = 2$ GΩ. 4000 µm²: $C_m = 40$ pF, $R_m = 0.5$ GΩ. Products: 20 ms in both cases.

> [!question] Exercise 3 (L2)
> In the worked example, when does the voltage shift reach 5 mV? What current would be needed to reach a 15 mV shift at steady state, and is the charging speed then different?

> [!success]- Solution
> $10(1 - e^{-t/12.6}) = 5$ gives $t = 12.6\ln 2 = 8.7$ ms. A 15 mV plateau needs $I = 15\ \text{mV}/1\ \text{G}\Omega = 15$ pA. The speed is unchanged: $\tau_m$ depends on $R_m$ and $C_m$ only, so every shift reaches half its plateau after 8.7 ms.

> [!question] Exercise 4 (L3, Python)
> Integrate $\tau\,dV/dt = 1 - V$ from $V(0) = 0$ with the forward [[Euler Method]], $V_{k+1} = V_k + (\Delta t/\tau)(1 - V_k)$, for $\Delta t = 0.1\tau$, $\tau$ and $2.5\tau$. Compare with the exact solution at $t = 5\tau$ and explain what happens at $2.5\tau$.

> [!success]- Solution
> ```python
> def euler_charging(v0, tau, dt, t_end):
>     v, t = 0.0, 0.0
>     while t < t_end - 1e-12:
>         v += dt * (v0 - v) / tau
>         t += dt
>     return v
>
> for ratio in (0.1, 1.0, 2.5):
>     print(ratio, round(euler_charging(1.0, 1.0, ratio, 5.0), 4))
> # 0.1 0.9948 / 1.0 1.0 / 2.5 -1.25   (exact 0.9933)
> ```
> The gap to the target is multiplied by $(1 - \Delta t/\tau)$ at each step (Euler's method).[^ode] For $\Delta t = 0.1\tau$ the factor is 0.9 (close to $e^{-0.1} = 0.905$): accurate. For $\Delta t = \tau$ it is 0: the target is reached in one step, qualitatively wrong. For $\Delta t > 2\tau$ the factor is below $-1$: the solution oscillates with growing amplitude (2.5, −1.25, 4.38, −4.06, ...). Simulators of neurons with fast conductances (small $\tau$) need small steps or implicit methods.

> [!question] Exercise 5 (L3)
> A membrane with $\tau_m = 20$ ms receives sinusoidal currents of 1, 10 and 100 Hz with equal amplitude. Compute the relative voltage amplitudes and the cutoff frequency.

> [!success]- Solution
> Gain $1/\sqrt{1 + (2\pi f\tau)^2}$: 0.992 at 1 Hz, 0.623 at 10 Hz, 0.079 at 100 Hz. Cutoff $f_c = 1/(2\pi \times 0.020) = 8.0$ Hz. Slow inputs pass almost unchanged; fast fluctuations are averaged out, which is why the membrane voltage looks smooth even when inputs arrive as brief pulses.

## Mastery checklist

- [ ] 1 Recognized: I can write $\tau = RC$ and the charging and discharging exponentials.
- [ ] 2 Understood: I can derive the RC equation from Kirchhoff's loop rule and explain why the membrane time constant does not depend on cell size.
- [ ] 3 Practiced: I can compute responses to current steps, fit $\tau$ from a trace, and integrate the equation numerically with a stable time step.
- [ ] 4 Applied: I extracted $\tau_m$, input resistance and capacitance from a real current-clamp recording.
- [ ] 5 Explained: I can teach the membrane as a low-pass filter and integrator, and what the passive model leaves out (active conductances, dendrites).

## References

[^uprc]: [[University Physics (OpenStax)]], Volume 2, treatment of direct-current circuits: Kirchhoff's rules and RC circuits (charging and discharging, time constant $\tau = RC$) (chapter number not verified).
[^ode]: [[MIT 18.03SC - Differential Equations]], Unit I "First Order Differential Equations" (first-order constant-coefficient linear equations, Euler's method).
[^phillips]: [[Phillips 2018 - Membranes by the Numbers]], electrical properties of membranes (measured capacitance about 1 µF/cm²).
[^pboc]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), treatment of biological electricity (the membrane as a circuit: channel conductances in parallel with the membrane capacitance).
[^dayan]: [[Theoretical Neuroscience (Dayan)]], ch. 5 "Model Neurons I: Neuroelectronics" (membrane capacitance and resistance, $\tau_m = r_m c_m$ independent of area and typically 10 to 100 ms, single-compartment description of a neuron).
