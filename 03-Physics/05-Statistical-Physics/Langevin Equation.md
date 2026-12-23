---
aliases:
  - Langevin Dynamics
  - Stochastic Dynamics
  - Brownian Dynamics
  - Fluctuation-Dissipation Relation
  - Ornstein-Uhlenbeck Process
  - Langevin Thermostat
  - Équation de Langevin
tags:
  - type/concept
  - domain/physics
  - domain/computer-science
  - domain/chemistry
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Newton's Laws of Motion]]"
  - "[[Brownian Motion]]"
  - "[[Equipartition Theorem]]"
  - "[[Stokes' Law]]"
  - "[[Normal Distribution]]"
  - "[[Ordinary Differential Equation]]"
related:
  - "[[Diffusion]]"
  - "[[Statistical Ensemble]]"
  - "[[Molecular Dynamics Simulation]]"
  - "[[Free Energy Landscape]]"
  - "[[Optical Tweezers]]"
  - "[[Detailed Balance]]"
  - "[[Stokes-Einstein Relation]]"
  - "[[Euler Method]]"
  - "[[Random Number Generation]]"
  - "[[Reynolds Number]]"
  - "[[Transition State Theory]]"
  - "[[Molecular Motor]]"
projects: []
sources:
  - "[[Langevin 1908 - On the Theory of Brownian Motion]]"
  - "[[Einstein 1905 - On the Motion of Small Particles Suspended in Liquids at Rest]]"
  - "[[Understanding Molecular Simulation (Frenkel)]]"
  - "[[Neuman 2004 - Optical Trapping]]"
  - "[[Purcell 1977 - Life at Low Reynolds Number]]"
  - "[[Svoboda 1994 - Force and Velocity Measured for Single Kinesin Molecules]]"
  - "[[University Physics (OpenStax)]]"
---

# Langevin Equation

> [!abstract]
> The Langevin equation is Newton's law for a particle in a fluid, with the fluid split into two forces: a smooth friction that slows the particle and a random force that kicks it; because both come from the same molecular collisions, their strengths are locked together, and that lock is what makes the particle reach the right temperature.

## Definition

For a particle of mass $m$, position $x$ and velocity $v$, subject to a systematic force $F(x)$ and immersed in a fluid at temperature $T$, the **Langevin equation** is

$$m\,\frac{dv}{dt} = F(x) - \zeta v + \xi(t),$$

where $\zeta$ is the friction coefficient ($\zeta = 6\pi\eta a$ for a sphere, [[Stokes' Law]]) and $\xi(t)$ is a random force with zero mean, uncorrelated in time, whose strength is fixed by the friction and the temperature:

$$\langle \xi(t)\rangle = 0, \qquad \langle \xi(t)\,\xi(t')\rangle = 2\zeta k_BT\,\delta(t - t').$$

> [!tip] In plain words
> Mass times acceleration equals the total force, which has three parts: the systematic pull $F$, a drag that opposes the motion and grows with the speed, and a random push $\xi$ from the molecules of the fluid.
>
> The random push averages to zero, and the push at one instant says nothing about the next: $\delta$ is zero unless the two times coincide. The factor in front sets how violent the pushes are: more friction or a higher temperature, stronger pushes.

Langevin wrote Newton's law for a Brownian particle with Stokes' viscous resistance and an irregular "complementary" force due to molecular impacts, and recovered Einstein's mean-square displacement from it.[^langevin] The second equation is the **fluctuation-dissipation relation**: the noise (fluctuation) and the friction (dissipation) are not independent parameters (Core).

## Why it matters

- **Thermostats in molecular dynamics.** Applying the equation to every atom, with $F$ from the force field, holds a simulation at temperature $T$: a Langevin thermostat samples the canonical ensemble ([[Statistical Ensemble]], [[Molecular Dynamics Simulation]]).
- **Brownian dynamics.** Dropping inertia and the explicit solvent gives an equation cheap enough to simulate proteins, DNA or vesicles over microseconds to seconds of diffusion and binding.
- **Optical tweezers.** The power spectrum of a trapped bead, predicted by the Langevin equation, calibrates the trap ([[Optical Tweezers]]).[^neuman]
- **Rates on landscapes.** Diffusion in a force $-dF/dq$ is the standard model of barrier crossing on a [[Free Energy Landscape]]: it gives the exponential dependence on the barrier and the prefactor's dependence on friction.
- **Sampling densities.** The overdamped equation with $F = k_BT\,\nabla\ln\pi$ has $\pi$ as its stationary distribution: Langevin dynamics is also a sampler of arbitrary probability densities (Advanced).

## Core (L2)

### Newton's law with a bath

The fluid acts on the particle through billions of collisions per second. Their **average** effect is a drag proportional to the velocity, $-\zeta v$; what remains, the **fluctuating** part $\xi(t)$, has zero mean and forgets itself on the timescale of molecular collisions, which is why it is modeled as uncorrelated in time. Without $\xi$, friction would stop the particle and cool it to absolute zero; without friction, the kicks would heat it forever. A finite temperature requires both.

### Fluctuation-dissipation from equipartition

Take a free particle ($F = 0$) and discretize time in steps $\Delta t$. Over one step the random force delivers a momentum kick $\int \xi\,dt$ of variance $\Gamma\Delta t$ (the definition of the noise strength $\Gamma$), so

$$v_{n+1} = v_n\left(1 - \frac{\zeta\Delta t}{m}\right) + \frac{\sqrt{\Gamma\Delta t}}{m}\,N_n, \qquad N_n \sim \mathcal{N}(0, 1).$$

> [!tip] In plain words
> During each small time step, the particle loses a small share of its velocity, $\zeta\Delta t/m$, to friction, keeps the rest, and receives a random kick drawn from a bell curve centered on zero.

Squaring and averaging (the kick is independent of $v_n$), to first order in $\Delta t$: $\langle v^2\rangle_{n+1} = \langle v^2\rangle_n\left(1 - 2\zeta\Delta t/m\right) + \Gamma\Delta t/m^2$. At steady state, $\langle v^2\rangle = \Gamma/(2\zeta m)$. Equipartition requires $\langle v^2\rangle = k_BT/m$ ([[Equipartition Theorem]]), hence

$$\Gamma = 2\zeta k_BT.$$

> [!tip] In plain words
> Friction takes energy out, kicks put energy in. The particle settles at the temperature of the fluid only if the two balance, and this fixes the strength of the kicks: double the friction, and $\Gamma$ must double too.

The noise strength is dictated by friction and temperature. More friction means stronger kicks, and a particle that loses energy to the bath faster also receives it back faster.

### From velocity memory to diffusion

- **Velocity memory.** Averaging the equation over the noise, $\langle v(t)\rangle = v_0\,e^{-t/\tau}$ with $\tau = m/\zeta$; at equilibrium the velocity autocorrelation is $\langle v(0)v(t)\rangle = (k_BT/m)\,e^{-\lvert t\rvert/\tau}$.
- **Diffusion coefficient.** The displacement is the integral of the velocity, so for $t \gg \tau$, $\langle x^2\rangle \approx 2t\int_0^\infty \langle v(0)v(s)\rangle\,ds = 2t\,(k_BT/m)\,\tau$, which gives $D = k_BT/\zeta$: the Einstein relation of [[Brownian Motion]], now derived from the equation of motion.[^einstein][^langevin]
- **Crossover.** The exact result for an equilibrium particle is
  $$\langle \Delta x^2(t)\rangle = 2D\left[t - \tau\left(1 - e^{-t/\tau}\right)\right],$$
  ballistic, $(k_BT/m)\,t^2$, for $t \ll \tau$ (the particle flies at its thermal velocity), and diffusive, $2Dt$, for $t \gg \tau$ (Exercise 3 reproduces Langevin's own derivation).

![[langevin-msd-crossover.svg]]

### The overdamped limit and Brownian dynamics

For a protein in water $\tau$ is about $10^{-12}$ s ([[Brownian Motion#Many kicks, Gaussian steps]]): every biological observation lies deep in the diffusive regime, where inertia is negligible, as for all motion at low [[Reynolds Number]].[^purcell] Setting $m\,dv/dt = 0$ leaves

$$\zeta\,\frac{dx}{dt} = F(x) + \xi(t),$$

the **overdamped Langevin equation**. Integrated with the simplest scheme (Euler-Maruyama, the stochastic [[Euler Method]]):

$$x_{n+1} = x_n + \frac{D}{k_BT}\,F(x_n)\,\Delta t + \sqrt{2D\,\Delta t}\;N_n,$$

a drift along the force plus a Gaussian Brownian step: this is **Brownian dynamics**. The time step only has to resolve the forces, not the picosecond velocity relaxation.

> [!tip] In plain words
> At each moment, the velocity is the total force, systematic plus random, divided by the friction. Picture a spoon in honey: it moves while it is pushed and stops as soon as the push stops.
>
> The new position is the old one, plus a slide in the direction of the force, plus a random step. With a time step four times longer, the slide is four times larger, but the typical random step only twice.

### Bio: Langevin thermostats and Brownian dynamics simulations

- **Langevin thermostat.** In a molecular dynamics run each atom $i$ obeys $m_i\dot v_i = F_i - m_i\gamma v_i + \xi_i$, with $\gamma$ a collision frequency chosen by the user and the noise set by fluctuation-dissipation, $\langle\xi_i\xi_i\rangle = 2m_i\gamma k_BT\,\delta$. Starting from cold atoms, the kinetic temperature relaxes to $T$ as $1 - e^{-2\gamma t}$ (Computational representation). Deterministic thermostats such as Nosé-Hoover reach the canonical ensemble with an extra dynamical variable instead;[^frenkel6] a stochastic thermostat is simple and robust, but its friction slows the dynamics: diffusion coefficients and rates measured in a strongly coupled run are those of a more viscous solvent.
- **Brownian dynamics.** Leaving out the solvent molecules and keeping only friction and noise makes simulations of diffusive processes, such as two proteins finding each other or a vesicle exploring a cell, many orders of magnitude cheaper than all-atom dynamics. What is lost is everything the solvent did besides friction and noise (hydrodynamic coupling between particles, specific water structure).

## Advanced (L3)

### Langevin dynamics samples the Boltzmann distribution

The density $P(x, t)$ of overdamped particles obeys the Smoluchowski equation

$$\frac{\partial P}{\partial t} = -\frac{\partial J}{\partial x}, \qquad J = \frac{F}{\zeta}P - D\frac{\partial P}{\partial x},$$

drift flux plus diffusive flux, as in Einstein's argument. With $F = -U'$ and $D = k_BT/\zeta$, $J = -D\left(P' + PU'/k_BT\right)$ vanishes for $P \propto e^{-U/k_BT}$: the Boltzmann distribution is stationary, with **zero current** everywhere, the continuous form of [[Detailed Balance]]. Choosing $U = -k_BT\ln\pi$ for any density $\pi$ makes the dynamics sample $\pi$, which is why gradient-plus-noise schemes are also used to sample posterior distributions in statistics.

> [!tip] In plain words
> The first equation is bookkeeping: the density at a point drops when more flows out than in. The second gives the flow $J$: particles drift with the force, and also spread from crowded places toward emptier ones.

### Barrier crossing: exponential in the barrier, linear in the friction

For overdamped motion in $U(x)$, the mean first-passage time from $a$ to $b$ satisfies $D(T'' - T'U'/k_BT) = -1$ (the drift version of the derivation in [[Brownian Motion#First passage: how long to reach a target]]), whose solution with a reflecting boundary far to the left is

$$T(a \to b) = \frac{1}{D}\int_a^b dy\; e^{U(y)/k_BT}\int_{-\infty}^{y} e^{-U(z)/k_BT}\,dz.$$

> [!tip] In plain words
> The average time adds up (∫) a contribution from every point $y$ between $a$ and $b$. A point counts a lot when it is high in energy with a deep valley behind it, because the particle keeps falling back.

Two consequences, both checked by simulation below:

- **Friction.** $D$ factors out: in the overdamped regime every rate is proportional to $1/\zeta$. Halving $D$ doubles the crossing time (17.3 against 8.9 at a 3 $k_BT$ barrier).
- **Barrier.** For high barriers the double integral is dominated by $e^{\Delta U^\ddagger/k_BT}$ times a slowly varying prefactor: the Arrhenius form of [[Activation Energy]], with a prefactor that depends on friction and on the curvatures of the well and the barrier. At low barriers (1 to 4 $k_BT$) the exponential has not yet taken over, a warning against reading barriers from rates in that range.

### A trapped bead: exact update and power spectrum

In a harmonic trap $F = -\kappa x$, the overdamped equation is the **Ornstein-Uhlenbeck process**: $\langle x(0)x(t)\rangle = (k_BT/\kappa)\,e^{-\lvert t\rvert/\tau_c}$ with $\tau_c = \zeta/\kappa$, and it can be integrated exactly at any step, $x_{n+1} = x_n e^{-\Delta t/\tau_c} + \sqrt{(k_BT/\kappa)(1 - e^{-2\Delta t/\tau_c})}\,N_n$ ([[Equipartition Theorem#Computational representation]] uses it). The Fourier transform of the correlation gives the one-sided power spectrum

$$S_x(f) = \frac{k_BT}{\pi^2\zeta\,(f_c^2 + f^2)}, \qquad f_c = \frac{\kappa}{2\pi\zeta},$$

a Lorentzian, flat below the corner frequency $f_c$ and falling as $1/f^2$ above it (free diffusion). Fitting a measured spectrum gives $f_c$, hence $\kappa = 2\pi\zeta f_c$; this power-spectrum calibration complements the equipartition method.[^neuman]

> [!tip] In plain words
> The spectrum tells how much the trapped bead shakes at each rhythm $f$. At $f = f_c$ it is half of its value at slow rhythms. A stiffer trap moves $f_c$ up, more friction moves it down.

### The time step is part of the model

Euler-Maruyama in the harmonic trap gives $x_{n+1} = (1 - a)x_n + \sqrt{2D\Delta t}\,N_n$ with $a = \kappa\Delta t/\zeta$. Its stationary variance is $2D\Delta t/(1 - (1-a)^2) = (k_BT/\kappa)/(1 - a/2)$: the discrete dynamics samples a distribution 5 % too wide at $a = 0.1$ and twice too wide at $a = 1$ (Exercise 4). Stable is not the same as correct; production integrators split the deterministic and stochastic parts more carefully, and their sampling error is checked the same way, against a case with a known answer.

## Mathematical representation

- **Underdamped**: $dx = v\,dt$, $\;m\,dv = \left(F(x) - \zeta v\right)dt + \sqrt{2\zeta k_BT}\;dW$, with $W$ a Wiener process ([[Brownian Motion#Mathematical representation]]).
- **Overdamped**: $dx = \frac{F(x)}{\zeta}\,dt + \sqrt{2D}\;dW$, $D = k_BT/\zeta$.
- **Fluctuation-dissipation**: $\langle\xi(t)\xi(t')\rangle = 2\zeta k_BT\,\delta(t - t')$.
- **Free particle**: $\langle v(0)v(t)\rangle = \frac{k_BT}{m}e^{-\lvert t\rvert/\tau}$, $\tau = m/\zeta$; $D = \int_0^\infty\langle v(0)v(t)\rangle\,dt = k_BT/\zeta$; $\langle\Delta x^2\rangle = 2D[t - \tau(1 - e^{-t/\tau})]$.
- **Smoluchowski**: $\partial_t P = \partial_x\left[D\left(\partial_x P + P\,\partial_x U/k_BT\right)\right]$; stationary solution $P \propto e^{-U/k_BT}$ with zero current.
- **Trap**: $f_c = \kappa/(2\pi\zeta)$, $S_x(f) = k_BT/[\pi^2\zeta(f_c^2 + f^2)]$, $\int_0^\infty S_x\,df = k_BT/\kappa$.

## Computational representation

Part 1 integrates the underdamped equation by hand for 4,000 free particles in reduced units ($m = k_BT = \zeta = 1$, so $\tau = D = 1$), starting from rest, to show the thermostat effect, the velocity memory and the ballistic-to-diffusive crossover. Part 2 uses NumPy arrays for overdamped Brownian dynamics in the double well $U = h(x^2 - 1)^2$ (energies in $k_BT$) and compares mean crossing times with the exact formula. Part 3 computes the worked example.

```python
import math
import random
import statistics

# Part 1: underdamped Langevin, reduced units m = kT = zeta = 1 (tau = m/zeta = 1, D = kT/zeta = 1)
m, kT, zeta, dt = 1.0, 1.0, 1.0, 0.01
tau, D = m / zeta, kT / zeta
kick = math.sqrt(2 * zeta * kT * dt) / m        # velocity kick s.d. per step (fluctuation-dissipation)
rng = random.Random(4)
n = 4000
x = [0.0] * n
v = [0.0] * n                                   # start cold: the bath must heat the particles
lags = (0.02, 0.05, 0.1, 0.2, 0.5, 1, 2, 5, 10, 20)
check_T = {50: 0.5, 100: 1.0, 300: 3.0}
t0_step = 500                                    # t = 5: equilibrated
record = {round(t0_step + lag / dt): lag for lag in lags}
msd, x0, v0, vacf1 = {}, None, None, None
for step in range(1, t0_step + round(20 / dt) + 1):
    for i in range(n):
        v[i] += -zeta / m * v[i] * dt + kick * rng.gauss(0, 1)
        x[i] += v[i] * dt
    if step in check_T:
        print(f"t = {check_T[step]}: <v^2> = {statistics.fmean(u * u for u in v):.3f} "
              f"(theory {kT / m * (1 - math.exp(-2 * check_T[step] / tau)):.3f})")
    if step == t0_step:
        x0, v0 = x[:], v[:]
        print(f"t = 5: <v^2> = {statistics.fmean(u * u for u in v):.3f} (equipartition kT/m = {kT / m})")
    if step == t0_step + round(1 / dt):
        vacf1 = statistics.fmean(a * b for a, b in zip(v0, v))
    if step in record:
        msd[record[step]] = statistics.fmean((a - b) ** 2 for a, b in zip(x, x0))
print(f"<v(0)v(1)> = {vacf1:.3f} (theory (kT/m) e^-1 = {math.exp(-1):.3f})")
for lag in (0.05, 1, 20):
    theory = 2 * D * (lag - tau * (1 - math.exp(-lag / tau)))
    print(f"MSD({lag}) = {msd[lag]:.4g}  theory {theory:.4g}  ballistic (kT/m)t^2 = {kT / m * lag ** 2:.4g}  diffusive 2Dt = {2 * D * lag:.4g}")

# Part 2 (numerical arrays): overdamped Brownian dynamics in U(x) = h (x^2 - 1)^2, energies in kT
import numpy as np


def mfpt_sim(h: float, D: float, dt: float = 1e-3, walkers: int = 2000, seed: int = 1) -> float:
    """Mean time to go from x = -1 to x >= +1, Euler-Maruyama integration."""
    g = np.random.default_rng(seed)
    x = np.full(walkers, -1.0)
    t_hit = np.full(walkers, np.nan)
    active = np.ones(walkers, dtype=bool)
    step, sd = 0, math.sqrt(2 * D * dt)
    while active.any():
        step += 1
        xa = x[active]
        xa += -D * 4 * h * xa * (xa * xa - 1) * dt + sd * g.standard_normal(xa.size)
        x[active] = xa
        done = active & (x >= 1.0)
        t_hit[done] = step * dt
        active &= ~done
    return float(t_hit.mean())


def mfpt_exact(h: float, D: float) -> float:
    """T = (1/D) int_{-1}^{1} dy e^{U(y)} int_{-inf}^{y} e^{-U(z)} dz (U in kT units), by quadrature."""
    z = np.linspace(-3.0, 1.0, 40001)
    U = h * (z * z - 1) ** 2
    inner = np.concatenate(([0.0], np.cumsum((np.exp(-U[1:]) + np.exp(-U[:-1])) / 2 * np.diff(z))))
    mask = z >= -1.0
    f = np.exp(U[mask]) * inner[mask]
    return float(np.sum((f[1:] + f[:-1]) / 2 * np.diff(z[mask])) / D)


for h, Dv in ((1, 1.0), (2, 1.0), (3, 1.0), (4, 1.0), (3, 0.5)):
    print(f"barrier {h} kT, D = {Dv}: simulated MFPT {mfpt_sim(h, Dv):7.2f}, exact {mfpt_exact(h, Dv):7.2f}")

# Part 3: worked example, a 1-um bead in water at 20 C (assumed density 1050 kg/m^3)
KB, T, eta, a = 1.380649e-23, 293.15, 1.002e-3, 0.5e-6
zeta_b = 6 * math.pi * eta * a
mass = 1050 * 4 / 3 * math.pi * a ** 3
print(f"bead: zeta = {zeta_b:.3g} kg/s, m = {mass:.3g} kg, tau_v = {mass / zeta_b:.2g} s, D = {KB * T / zeta_b * 1e12:.3f} um^2/s")
for window in (1e-3, 1e-6):
    print(f"  random force averaged over {window:g} s: {math.sqrt(2 * zeta_b * KB * T / window) * 1e12:.2f} pN rms")
for h in (6, 8, 10):
    print(f"barrier {h} kT, D = 1.0: exact MFPT {mfpt_exact(h, 1.0):9.1f}")
```

```text
t = 0.5: <v^2> = 0.618 (theory 0.632)
t = 1.0: <v^2> = 0.868 (theory 0.865)
t = 3.0: <v^2> = 0.995 (theory 0.998)
t = 5: <v^2> = 1.022 (equipartition kT/m = 1.0)
<v(0)v(1)> = 0.402 (theory (kT/m) e^-1 = 0.368)
MSD(0.05) = 0.0025  theory 0.002459  ballistic (kT/m)t^2 = 0.0025  diffusive 2Dt = 0.1
MSD(1) = 0.7736  theory 0.7358  ballistic (kT/m)t^2 = 1  diffusive 2Dt = 2
MSD(20) = 38.17  theory 38  ballistic (kT/m)t^2 = 400  diffusive 2Dt = 40
barrier 1 kT, D = 1.0: simulated MFPT    3.55, exact    3.57
barrier 2 kT, D = 1.0: simulated MFPT    5.06, exact    5.13
barrier 3 kT, D = 1.0: simulated MFPT    8.92, exact    8.88
barrier 4 kT, D = 1.0: simulated MFPT   17.57, exact   17.32
barrier 3 kT, D = 0.5: simulated MFPT   17.29, exact   17.76
bead: zeta = 9.44e-09 kg/s, m = 5.5e-16 kg, tau_v = 5.8e-08 s, D = 0.429 um^2/s
  random force averaged over 0.001 s: 0.28 pN rms
  random force averaged over 1e-06 s: 8.74 pN rms
barrier 6 kT, D = 1.0: exact MFPT      80.9
barrier 8 kT, D = 1.0: exact MFPT     437.5
barrier 10 kT, D = 1.0: exact MFPT    2552.7
```

- **Thermostat.** Particles started at rest reach $\langle v^2\rangle = k_BT/m$ within a few $\tau$, along $1 - e^{-2t/\tau}$; nothing but friction and matched noise sets the temperature.
- **Statistics.** With 4,000 particles, averages of $v^2$ or $\Delta x^2$ carry a relative error of about $\sqrt{2/4000} \approx 2$ %; the velocity correlation and MSD(1) deviate by about two standard errors in the same direction because they are computed from the same particles. The Euler scheme also inflates $\langle v^2\rangle$ by $1/(1 - \Delta t/2\tau) = 1.005$.
- **Crossing times.** Simulation and exact formula agree; halving $D$ doubles the time. From 6 to 8 to 10 $k_BT$, each extra $2\,k_BT$ multiplies the time by 5.4 then 5.8, approaching $e^2 = 7.4$ only slowly because the prefactor also changes with the barrier.

## Worked example

> [!example] How strong is the random force on a bead in an optical trap?
> A polystyrene bead of radius 0.5 µm (assumed density 1050 kg/m³) in water at 20 °C ($\eta = 1.002$ mPa·s[^up147]).
>
> 1. **Friction.** $\zeta = 6\pi\eta a = 9.44 \times 10^{-9}$ kg/s; $m = 5.5 \times 10^{-16}$ kg; $\tau = m/\zeta = 58$ ns: inertia is invisible at any camera or detector rate below about 10 MHz.
> 2. **Diffusion.** $D = k_BT/\zeta = 0.43$ µm²/s.
> 3. **Noise.** Averaged over a window $\Delta t$, the random force has standard deviation $\sqrt{2\zeta k_BT/\Delta t}$: 0.28 pN over 1 ms, 8.7 pN over 1 µs. White noise has no well-defined "size": it depends on the bandwidth.
> 4. **Compare with a motor.** A single kinesin moves against loads of up to 5 to 6 pN.[^svoboda] Over millisecond windows, thermal forces on the bead are a few percent of that; over microseconds they exceed it. Motor experiments therefore average over time, and the thermal motion that limits their resolution is the same motion that calibrates the trap.[^neuman]

## Common misconceptions

> [!warning] "Friction and random force are two independent parameters"
> They are set by one physical process. Choosing them independently gives a system at the wrong temperature; the fluctuation-dissipation relation $\Gamma = 2\zeta k_BT$ is the only choice compatible with equilibrium.

> [!warning] "A Langevin thermostat only fixes the temperature"
> It also adds friction. Equilibrium averages are unaffected, but diffusion coefficients, rates and correlation times are slowed in proportion to the coupling when it dominates. Use weak coupling, or a deterministic thermostat, when dynamics matter.

> [!warning] "Overdamped means the particle barely moves"
> Overdamped means inertia is negligible, not motion: the overdamped particle diffuses with $D = k_BT/\zeta$, exactly as the underdamped one does on timescales longer than $\tau$.

> [!warning] "If the integration is stable, the time step is fine"
> Euler-Maruyama in a harmonic well is stable up to $a = \kappa\Delta t/\zeta = 2$ yet samples a variance $1/(1 - a/2)$ times too large: twice the true value at $a = 1$.

## Exercises

> [!question] Exercise 1 (L2)
> Compute the velocity relaxation time $\tau = m/\zeta$ for a protein of radius 2.5 nm and for a bead of radius 0.5 µm in water at 20 °C (density 1050 kg/m³ for both, assumed). Which regime does a fluorescence-microscopy experiment with 10 ms frames probe?

> [!success]- Solution
> $\tau = m/\zeta = \frac{4}{3}\pi a^3\rho/(6\pi\eta a) = 2\rho a^2/(9\eta)$. Protein: $2 \times 1050 \times (2.5 \times 10^{-9})^2/(9 \times 1.002 \times 10^{-3}) = 1.5 \times 10^{-12}$ s. Bead: $5.8 \times 10^{-8}$ s. Ten milliseconds is $10^{5}$ to $10^{10}$ times longer: purely diffusive, overdamped motion.

> [!question] Exercise 2 (L2)
> In the discretized equation $v_{n+1} = v_n(1 - \zeta\Delta t/m) + \sqrt{\Gamma\Delta t}\,N_n/m$, a programmer sets $\Gamma = \zeta k_BT$ (forgetting the 2). What temperature does the simulation reach?

> [!success]- Solution
> The stationary $\langle v^2\rangle = \Gamma/(2\zeta m) = k_BT/(2m)$: the kinetic temperature is $T/2$. The thermostat converges, smoothly and stably, to the wrong temperature; checking $\langle v^2\rangle$ against equipartition catches the bug.

> [!question] Exercise 3 (L2)
> Langevin's derivation: for a free particle, multiply $m\ddot x = -\zeta\dot x + \xi$ by $x$, use $x\ddot x = \frac12\frac{d^2}{dt^2}x^2 - \dot x^2$, average with $\langle x\xi\rangle = 0$ and $m\langle\dot x^2\rangle = k_BT$, and show that $\langle x^2\rangle \to 2(k_BT/\zeta)\,t$.

> [!success]- Solution
> Let $u = \frac{d}{dt}\langle x^2\rangle$. Averaging gives $\frac{m}{2}\dot u - m\langle\dot x^2\rangle = -\frac{\zeta}{2}u$, that is $\frac{m}{2}\dot u + \frac{\zeta}{2}u = k_BT$. The solution relaxes in a time $m/\zeta$ to $u = 2k_BT/\zeta$, so $\langle x^2\rangle \approx 2(k_BT/\zeta)\,t$ at long times: Einstein's result with $D = k_BT/\zeta$, obtained without the diffusion equation.[^langevin]

> [!question] Exercise 4 (L3, Python)
> Simulate Euler-Maruyama in a harmonic trap ($k_BT = \kappa = \zeta = 1$) for $a = \kappa\Delta t/\zeta = 0.1, 0.5, 1$ and compare the sampled variance with $1/(1 - a/2)$. Derive the formula.

> [!success]- Solution
> ```python
> import math, random, statistics
> for a in (0.1, 0.5, 1.0):                       # a = kappa * dt / zeta
>     rng = random.Random(8)
>     sd = math.sqrt(2 * a)                       # sqrt(2 D dt) with D = 1, dt = a
>     x, acc = 0.0, []
>     for k in range(200_000):
>         x = (1 - a) * x + sd * rng.gauss(0, 1)
>         if k >= 1000:
>             acc.append(x * x)
>     print(f"a = {a}: sampled variance {statistics.fmean(acc):.3f}, predicted 1/(1 - a/2) = {1 / (1 - a / 2):.3f}")
> ```
> ```text
> a = 0.1: sampled variance 1.058, predicted 1/(1 - a/2) = 1.053
> a = 0.5: sampled variance 1.333, predicted 1/(1 - a/2) = 1.333
> a = 1.0: sampled variance 1.995, predicted 1/(1 - a/2) = 2.000
> ```
> At stationarity $\sigma^2 = (1 - a)^2\sigma^2 + 2a$, so $\sigma^2 = 2a/(2a - a^2) = 1/(1 - a/2)$, exact in units of $k_BT/\kappa$. The exact Ornstein-Uhlenbeck update has no such error; for nonlinear forces, the step must be small compared with $\zeta/\kappa$ for the stiffest motion.

> [!question] Exercise 5 (L3)
> Show that the Boltzmann distribution makes the Smoluchowski current vanish, and that a distribution with zero current must be Boltzmann. Why does a constant nonconservative force on a ring (a particle driven around a circle) have no zero-current steady state?

> [!success]- Solution
> $J = -D(P' + PU'/k_BT) = -D\,e^{-U/k_BT}\,\frac{d}{dx}\!\left(P\,e^{U/k_BT}\right)$. $J = 0$ if and only if $P\,e^{U/k_BT}$ is constant, that is $P \propto e^{-U/k_BT}$. On a ring, a constant force $f$ is not the derivative of any periodic potential ($-fx$ does not return to its value after one turn), so no periodic $P$ makes the current vanish: the steady state carries a constant current around the ring. That is a [[Nonequilibrium Steady State]], the continuous analogue of a driven cycle, and the simplest model of a motor.

> [!question] Exercise 6 (L3)
> A power spectrum of a trapped bead (friction $\zeta = 9.44 \times 10^{-9}$ kg/s) shows a corner frequency $f_c = 500$ Hz. Compute the trap stiffness and the variance of the bead position at 20 °C. What happens to the spectrum if the detector low-pass filters at 1 kHz?

> [!success]- Solution
> $\kappa = 2\pi\zeta f_c = 2\pi \times 9.44 \times 10^{-9} \times 500 = 2.97 \times 10^{-5}$ N/m $= 0.030$ pN/nm. $\langle x^2\rangle = k_BT/\kappa = 4.05 \times 10^{-21}/2.97 \times 10^{-5} = 1.36 \times 10^{-16}$ m², a standard deviation of 12 nm. A 1 kHz filter suppresses the high-frequency tail, which distorts the fitted $f_c$ (and removes variance, biasing the equipartition estimate too); the filter must be included in the fitted model or placed well above $f_c$.[^neuman]

## Mastery checklist

- [ ] 1 Recognized: I can write the Langevin equation, name its three forces and state the fluctuation-dissipation relation.
- [ ] 2 Understood: I can derive $\Gamma = 2\zeta k_BT$ from equipartition, derive $D = k_BT/\zeta$ from the velocity memory, and explain the ballistic-to-diffusive crossover and the overdamped limit.
- [ ] 3 Practiced: I can implement underdamped and overdamped (Brownian dynamics) integrators, check temperature and diffusion, and measure crossing times on a potential.
- [ ] 4 Applied: I chose and justified a thermostat and its coupling for a real simulation, or calibrated a trap from a measured power spectrum.
- [ ] 5 Explained: I can teach why Langevin dynamics samples the Boltzmann distribution, why overdamped rates scale as $1/\zeta$, and how the time step biases what an integrator samples.

## References

[^langevin]: [[Langevin 1908 - On the Theory of Brownian Motion]], *Comptes Rendus* 146:530-533; English translation by Lemons and Gythiel, *American Journal of Physics* 65:1079-1081 (1997) (Newton's law with Stokes friction and a complementary fluctuating force; averaging recovers Einstein's mean-square displacement).
[^einstein]: [[Einstein 1905 - On the Motion of Small Particles Suspended in Liquids at Rest]], *Annalen der Physik* 17:549-560 (the relation between diffusion coefficient, temperature and friction).
[^frenkel6]: [[Understanding Molecular Simulation (Frenkel)]], 2nd ed. (2002), ch. 6 "Molecular Dynamics in Various Ensembles" (constant-temperature molecular dynamics: Andersen and Nosé-Hoover thermostats).
[^neuman]: [[Neuman 2004 - Optical Trapping]], *Review of Scientific Instruments* 75(9):2787-2809 (calibration of trap stiffness from the thermal motion of a trapped bead: equipartition and power spectrum methods).
[^purcell]: [[Purcell 1977 - Life at Low Reynolds Number]], *American Journal of Physics* 45(1):3-11 (inertia is negligible for microorganisms in water).
[^svoboda]: [[Svoboda 1994 - Force and Velocity Measured for Single Kinesin Molecules]], *Cell* 77(5):773-784 (kinesin moves against loads up to 5-6 pN).
[^up147]: [[University Physics (OpenStax)]], Volume 1, ch. 14 "Fluid Mechanics", §14.7 "Viscosity and Turbulence" (Table 14.4: viscosity of water at 20 °C).
