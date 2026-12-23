---
aliases:
  - Brownian Movement
  - Wiener Process
  - Einstein Relation
  - Mouvement brownien
tags:
  - type/concept
  - domain/physics
  - domain/biology
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Diffusion]]"
  - "[[Boltzmann Distribution]]"
  - "[[Equipartition Theorem]]"
  - "[[Normal Distribution]]"
  - "[[Variance]]"
  - "[[Stokes' Law]]"
  - "[[Viscosity]]"
related:
  - "[[Langevin Equation]]"
  - "[[Random Walk]]"
  - "[[Stokes-Einstein Relation]]"
  - "[[Fick's Law]]"
  - "[[Central Limit Theorem]]"
  - "[[Reynolds Number]]"
  - "[[Optical Tweezers]]"
  - "[[Molecular Motor]]"
  - "[[Brownian Ratchet]]"
  - "[[Diffusion-Limited Reaction]]"
  - "[[Diffusion Approximation]]"
  - "[[Nonequilibrium Steady State]]"
  - "[[Markov Chain Monte Carlo]]"
projects: []
sources:
  - "[[Einstein 1905 - On the Motion of Small Particles Suspended in Liquids at Rest]]"
  - "[[Molecular Driving Forces (Dill)]]"
  - "[[Physical Biology of the Cell (Phillips)]]"
  - "[[Purcell 1977 - Life at Low Reynolds Number]]"
  - "[[University Physics (OpenStax)]]"
  - "[[Neuman 2004 - Optical Trapping]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
---

# Brownian Motion

> [!abstract]
> Brownian motion is the endless jiggling of a small particle in a fluid, kicked from all sides by solvent molecules: its displacements are Gaussian, independent from one interval to the next and grow as the square root of time, so it has a diffusion coefficient but no speed, and the same collisions that make it jiggle also make it feel friction.

## Definition

**Brownian motion** is the irregular motion of a small particle suspended in a fluid, caused by the unbalanced impacts of the fluid's molecules.[^einstein][^dill] Its mathematical idealization, the **Wiener process**, has three properties: displacements over non-overlapping time intervals are **independent**; the displacement over an interval $\Delta t$ is **Gaussian** with mean 0 and variance $2D\,\Delta t$ along each axis; the path is **continuous**. Hence, in one dimension,

$$\langle x^2(t)\rangle = 2Dt,$$

with $D$ the diffusion coefficient. Einstein related $D$ to the temperature and to the friction coefficient $\zeta$ of the particle, $D = k_BT/\zeta$, and with Stokes' friction on a sphere obtained $D = k_BT/(6\pi\eta a)$.[^einstein][^pboc] [[Diffusion]] derives $\langle x^2\rangle = 2Dt$ from a lattice random walk; this note treats the continuous motion of one particle and what it implies.

> [!tip] In plain words
> Square each displacement and average over many particles (the angle brackets): the result grows in proportion to time. A typical distance therefore grows as the square root of time: going twice as far takes four times longer.

## Why it matters

- **Single-particle tracking.** Tracks of proteins, mRNAs and vesicles are compared with pure Brownian motion: it has no velocity, its $D$ is estimated from increments, and departures from it reveal binding, confinement or transport ([[Diffusion#Advanced (L3)]]).
- **Sizes from motion.** The Einstein relation turns a measured $D$ into a friction, hence a hydrodynamic radius ([[Stokes-Einstein Relation]]).
- **Forces from motion.** The Brownian motion of a trapped bead calibrates optical tweezers, which then measure the piconewton forces of motors and unfolding proteins ([[Optical Tweezers]], [[Equipartition Theorem]]).[^neuman]
- **Simulation and sampling.** Brownian dynamics integrates the same Gaussian increments with forces added ([[Langevin Equation]]); a Gaussian random-walk proposal in [[Markov Chain Monte Carlo]] is a discretized Brownian motion.

## Core (L2)

### Many kicks, Gaussian steps

A protein of radius 2.5 nm in water forgets its velocity in about $2 \times 10^{-12}$ s ($m/\zeta$, Computational representation). Any displacement we can observe, over a microsecond or a second, is the sum of an enormous number of tiny, nearly independent contributions: by the [[Central Limit Theorem]] it is Gaussian, it does not depend on the past, and its variance is proportional to the interval. Two consequences shape everything else:

- **Self-similarity.** Stretching time by a factor $c$ and space by $\sqrt{c}$ leaves the statistics unchanged: a Brownian path looks equally rough at every magnification.
- **Inertia is irrelevant.** A vesicle of radius 50 nm coasts less than 0.1 nm before friction stops it (Computational representation). At this scale motion stops as soon as the force stops: there is no coasting at low [[Reynolds Number]].[^purcell]

### No velocity, only D

Over an interval $\Delta t$ the typical step is $\sqrt{2D\Delta t}$ per axis, so the apparent speed, step divided by $\Delta t$, scales as $1/\sqrt{\Delta t}$. In two dimensions the mean step length is $\sqrt{\pi D\Delta t}$ (Mathematical representation), and the apparent speed is $\sqrt{\pi D/\Delta t}$: imaging ten times faster gives a "speed" $\sqrt{10} \approx 3.2$ times higher.

![[brownian-track-frame-rate.svg]]

The same 2-second track measures 113 µm when sampled every millisecond and 10 µm when sampled every 100 ms. A speed computed from a diffusing particle measures the frame rate of the camera; what is invariant is $D$, from the mean *square* displacement $\langle \Delta r^2\rangle = 4D\Delta t$ in 2D. (The physical molecule does have an instantaneous thermal velocity, of meters per second, but it is randomized within picoseconds; see [[Diffusion#Thermal speed versus net progress]].)

### Einstein's argument: why D = k_BT/ζ

Consider many identical particles of buoyant mass $m_b$ in a fluid at temperature $T$, under gravity along $z$.

1. **Drift.** Gravity pulls each particle down at the terminal speed $v_s = m_b g/\zeta$ ([[Stokes' Law]]), a downward flux $c\,v_s$, where $c(z)$ is the concentration.
2. **Diffusion.** The concentration gradient produces an upward diffusive flux $-D\,dc/dz$ ([[Fick's Law]]).
3. **Equilibrium.** The fluxes cancel: $D\,dc/dz = -c\,v_s$, so $c(z) = c(0)\,e^{-z v_s/D}$.
4. **Boltzmann.** Equilibrium also requires $c(z) \propto e^{-m_b g z/k_BT}$ ([[Boltzmann Distribution]]). The two exponents must agree: $v_s/D = m_b g/k_BT$, that is
   $$D = \frac{k_BT}{\zeta}.$$

Nothing in the result depends on gravity: any force would give the same relation. Einstein made this argument with the osmotic pressure of the suspended particles, inserted Stokes' friction, and proposed to measure the displacements of such particles to determine Avogadro's number.[^einstein] The relation says that friction (the fluid resisting motion) and diffusion (the fluid causing motion) are two faces of the same molecular collisions: the fluctuation-dissipation idea developed in [[Langevin Equation]].

### Bio: proteins and vesicles in the cytoplasm

With the Stokes-Einstein relation in water at 37 °C ($\eta = 0.6947$ mPa·s[^up147]; radii are assumed values):

| Object (assumed radius) | D in water (µm²/s) | Time to 1 µm (3D rms) | Time to 10 µm |
|---|---:|---:|---:|
| Protein (2.5 nm) | 131 | 1.3 ms | 0.13 s |
| Vesicle (50 nm) | 6.5 | 25 ms | 2.5 s |

Times use $\langle r^2\rangle = 6Dt$. In the crowded cytoplasm, proteins diffuse about ten times more slowly than in water.[^pboc] That factor was measured for proteins and cannot simply be carried over to a particle twenty times larger: a vesicle's $D$ in a cell must be measured, by tracking. Since $D \propto 1/a$, large cargoes are the first to need active transport over cellular distances ([[Molecular Motor]], [[Diffusion#Diffusion versus directed transport]]); a cargo pulled by a motor no longer moves by Brownian motion alone, and its track shows a drift ([[Nonequilibrium Steady State]]).

## Advanced (L3)

### Estimating D from a track

For pure Brownian motion sampled without noise, the maximum-likelihood estimate from $n$ increments in $d$ dimensions is

$$\hat D = \frac{1}{2dn\,\Delta t}\sum_{k=1}^{n} \lvert\Delta \mathbf{r}_k\rvert^2,$$

unbiased, with a relative standard deviation $\sqrt{2/(dn)}$ (each of the $dn$ components contributes an independent squared Gaussian): $1/\sqrt{n}$ in 2D. A 2D track of 100 frames gives $D$ to ±10 %, and 5 % needs 400 frames (Exercise 4). Differences of $D$ between particles are meaningful only beyond this spread. Localization error, drift and the long-lag problem of time-averaged mean-square displacements are treated in [[Diffusion#Measuring D from trajectories]].

> [!tip] In plain words
> Square the length of each of the $n$ jumps, average them, then divide by $2d\,\Delta t$, which is four time steps for a track in 2D. The hat on $\hat D$ marks an estimate made from the data, not the exact value.

### First passage: how long to reach a target

The time to *first* reach a point is not $x^2/2D$. Start a particle at a reflecting wall at $x = 0$ with an absorbing target at $x = L$. The mean first-passage time $T(x)$ from position $x$ satisfies $T(x) = \Delta t + \langle T(x + \Delta x)\rangle$; expanding with $\langle\Delta x\rangle = 0$ and $\langle\Delta x^2\rangle = 2D\Delta t$ gives $D\,T''(x) = -1$, with $T'(0) = 0$ (wall) and $T(L) = 0$ (target), so

$$T(x) = \frac{L^2 - x^2}{2D}, \qquad T(0) = \frac{L^2}{2D}.$$

> [!tip] In plain words
> The average time to touch the target for the first time. From the wall, it grows with the square of the distance: ten times farther takes a hundred times longer. Starting right next to the target ($x$ close to $L$) brings it near zero.

Without the wall the picture changes completely: in free 1D space the target is reached with probability 1, but the mean time is infinite, because the reflection principle gives $P(T_L \le t) = 2P(x(t) \ge L) = \operatorname{erfc}\!\big(L/\sqrt{4Dt}\big)$, whose tail decays only as $t^{-1/2}$. Search times depend on boundaries and geometry, not on $D$ alone ([[Diffusion-Limited Reaction]]).

### When the motion is not Brownian

Three tests on a track, each checking one defining property:

- **Linearity.** The mean-square displacement must grow linearly with the lag; slopes above or below 1 on log-log axes indicate transport or confinement ([[Diffusion#Reading a mean squared displacement curve]]).
- **Independence.** Successive increments must be uncorrelated. Negative correlation signals confinement or an elastic medium, positive correlation directed motion.
- **Gaussianity.** Displacements pooled over a population of particles with different $D$ are not Gaussian: a mixture has kurtosis $3\langle D^2\rangle/\langle D\rangle^2 > 3$ (Exercise 5). Heavy tails in pooled data often mean heterogeneity rather than exotic physics.

Brownian motion is an equilibrium phenomenon: it needs no energy source, and no net work can be extracted from it at a single temperature ([[Brownian Ratchet]]). Motion that is rectified, as by a motor, consumes free energy ([[Nonequilibrium Steady State]]).

## Mathematical representation

- **Wiener process** $W(t)$: $W(0) = 0$; for $s < t$, $W(t) - W(s) \sim \mathcal{N}(0, t - s)$, independent of the path before $s$; continuous paths.
- **Brownian particle**: $x(t) = x(0) + \sqrt{2D}\,W(t)$, so $\langle (x(t) - x(0))^2\rangle = 2Dt$; in $d$ dimensions, independent coordinates and $\langle r^2\rangle = 2dDt$. Its transition density is the Gaussian solution of the diffusion equation ([[Diffusion#The diffusion equation and its Gaussian solution]]).
- **Scaling**: $\{x(ct)\}_t$ has the same law as $\{\sqrt{c}\,x(t)\}_t$.
- **Roughness**: over a partition of $[0, t]$ into steps $\Delta t$, $\sum_k (\Delta x_k)^2 \to 2Dt$ as $\Delta t \to 0$ (quadratic variation), while the path length $\sum_k \lvert\Delta x_k\rvert \approx \sqrt{4D/(\pi\Delta t)}\;t \to \infty$.
- **2D step length**: $\lvert\Delta\mathbf{r}\rvert$ is Rayleigh-distributed with $\sigma^2 = 2D\Delta t$, mean $\sigma\sqrt{\pi/2} = \sqrt{\pi D\Delta t}$.
- **Einstein relation**: $D = k_BT/\zeta$ ($k_B$ Boltzmann constant, $T$ absolute temperature, $\zeta$ friction coefficient in kg/s); for a sphere of radius $a$ in a fluid of viscosity $\eta$, $\zeta = 6\pi\eta a$ and $D = k_BT/(6\pi\eta a)$.[^einstein]
- **With a force** $F(x)$: $dx = \frac{F}{\zeta}\,dt + \sqrt{2D}\,dW$, the overdamped [[Langevin Equation]].

## Computational representation

The script computes $D$ and timescales for a protein and a vesicle, simulates Brownian motion as Gaussian increments, checks its variance and Gaussianity, measures the apparent speed of one track at three frame intervals, and works out the sedimentation example below. $k_B$ is exact in the SI;[^nist] viscosities are from the University Physics table;[^up147] radii and densities are assumptions.

```python
import math
import random
import statistics

KB = 1.380649e-23                       # J/K (exact)


def stokes_einstein(r_m: float, eta: float, T: float) -> float:
    """D = kT / (6 pi eta r), in m^2/s."""
    return KB * T / (6 * math.pi * eta * r_m)


# 1. proteins and vesicles in water at 37 C (eta = 0.6947 mPa s); radii are assumptions
T37, ETA37 = 310.15, 0.6947e-3
for name, r in (("protein, r = 2.5 nm", 2.5e-9), ("vesicle, r = 50 nm", 50e-9)):
    D = stokes_einstein(r, ETA37, T37)
    m = 1050 * 4 / 3 * math.pi * r ** 3                 # assumed density 1050 kg/m^3
    tau = m / (6 * math.pi * ETA37 * r)                 # velocity relaxation time m / zeta
    coast = math.sqrt(KB * T37 / m) * tau               # thermal speed x relaxation time
    print(f"{name}: D = {D * 1e12:6.1f} um^2/s, 3D time to 1 um {1e-12 / (6 * D):.2g} s, "
          f"to 10 um {1e-10 / (6 * D):.2g} s; tau_v = {tau:.1e} s, coasting {coast * 1e9:.2g} nm")

# 2. Brownian motion as Gaussian increments (D = 1 um^2/s, dt = 1 ms)
rng = random.Random(11)
D, dt, n_part, n_steps = 1.0, 1e-3, 2000, 1000
sd = math.sqrt(2 * D * dt)
x_01, x_1 = [], []
for _ in range(n_part):
    x = 0.0
    for k in range(1, n_steps + 1):
        x += rng.gauss(0.0, sd)
        if k == 100:
            x_01.append(x)
    x_1.append(x)
for t, xs in ((0.1, x_01), (1.0, x_1)):
    var = statistics.fmean(v * v for v in xs)
    kurt = statistics.fmean(v ** 4 for v in xs) / var ** 2
    print(f"t = {t} s: <x^2> = {var:.3f} um^2 (2Dt = {2 * D * t:.3f}), kurtosis {kurt:.2f} (Gaussian: 3)")

# apparent speed of one 2D track sampled at different frame intervals
rng = random.Random(5)
path = [(0.0, 0.0)]
for _ in range(10_000):                         # 10 s at 1 ms
    x, y = path[-1]
    path.append((x + rng.gauss(0, sd), y + rng.gauss(0, sd)))
for every in (1, 10, 100):
    frames = path[::every]
    step = [math.dist(a, b) for a, b in zip(frames, frames[1:])]
    dts = every * dt
    print(f"frame interval {dts * 1e3:5.0f} ms: apparent speed {statistics.fmean(step) / dts:6.2f} um/s "
          f"(theory sqrt(pi D / dt) = {math.sqrt(math.pi * D / dts):6.2f})")

# 3. worked example: sedimentation equilibrium of a 1-um bead at 20 C (assumed density difference 50 kg/m^3)
T20, ETA20, g = 293.15, 1.002e-3, 9.81
r = 0.5e-6
zeta = 6 * math.pi * ETA20 * r
mb = 50 * 4 / 3 * math.pi * r ** 3
D_b, v_s = KB * T20 / zeta, mb * g / zeta
print(f"bead: zeta = {zeta:.3g} kg/s, D = {D_b * 1e12:.3f} um^2/s, v_s = {v_s * 1e6:.4f} um/s, "
      f"D/v_s = {D_b / v_s * 1e6:.1f} um, kT/(m_b g) = {KB * T20 / (mb * g) * 1e6:.1f} um")
m_prot = 50e3 * 1.66053907e-27 * (1 - 0.73 * 0.998)  # 50 kDa, assumed partial specific volume 0.73 mL/g
print(f"50 kDa protein: kT/(m_b g) = {KB * T20 / (m_prot * g):.1f} m")
```

```text
protein, r = 2.5 nm: D =  130.8 um^2/s, 3D time to 1 um 0.0013 s, to 10 um 0.13 s; tau_v = 2.1e-12 s, coasting 0.017 nm
vesicle, r = 50 nm: D =    6.5 um^2/s, 3D time to 1 um 0.025 s, to 10 um 2.5 s; tau_v = 8.4e-10 s, coasting 0.074 nm
t = 0.1 s: <x^2> = 0.202 um^2 (2Dt = 0.200), kurtosis 2.79 (Gaussian: 3)
t = 1.0 s: <x^2> = 2.037 um^2 (2Dt = 2.000), kurtosis 3.14 (Gaussian: 3)
frame interval     1 ms: apparent speed  55.86 um/s (theory sqrt(pi D / dt) =  56.05)
frame interval    10 ms: apparent speed  17.41 um/s (theory sqrt(pi D / dt) =  17.72)
frame interval   100 ms: apparent speed   5.46 um/s (theory sqrt(pi D / dt) =   5.60)
bead: zeta = 9.44e-09 kg/s, D = 0.429 um^2/s, v_s = 0.0272 um/s, D/v_s = 15.8 um, kT/(m_b g) = 15.8 um
50 kDa protein: kT/(m_b g) = 18.3 m
```

With 2,000 particles, the kurtosis of a Gaussian sample has a standard error of about $\sqrt{24/2000} \approx 0.11$, so 2.79 and 3.14 are both compatible with 3. The apparent speed falls by $\sqrt{10}$ for each tenfold longer frame interval, as predicted.

## Worked example

> [!example] Einstein's relation in a test tube: sedimentation equilibrium
> Beads of radius 0.5 µm, 50 kg/m³ denser than water (assumed), settle in water at 20 °C ($\eta = 1.002$ mPa·s[^up147]).
>
> 1. **Friction.** $\zeta = 6\pi\eta a = 9.44 \times 10^{-9}$ kg/s.
> 2. **Diffusion.** $D = k_BT/\zeta = 4.05 \times 10^{-21}/9.44 \times 10^{-9} = 4.29 \times 10^{-13}$ m²/s $= 0.43$ µm²/s.
> 3. **Sedimentation.** Buoyant mass $m_b = 50 \times \frac43\pi a^3 = 2.6 \times 10^{-17}$ kg, so $v_s = m_b g/\zeta = 0.027$ µm/s.
> 4. **Equilibrium profile.** $c(z) \propto e^{-z/\ell}$ with $\ell = D/v_s = 15.8$ µm, identical to $k_BT/(m_b g)$: the bead layer is a few tens of micrometers thick, visible under a microscope.
> 5. **A protein.** For a 50 kDa protein (assumed partial specific volume 0.73 mL/g), $\ell \approx 18$ m: gravity is negligible against Brownian motion, and sedimenting proteins requires the much larger accelerations of a centrifuge.
>
> Measuring $\ell$ for beads of known $m_b$ gives $k_BT$, hence $k_B$ and, with the gas constant, Avogadro's number; Einstein proposed the same determination from the displacements themselves.[^einstein]

## Common misconceptions

> [!warning] "Tracking a diffusing vesicle gives its speed"
> The apparent speed scales as $1/\sqrt{\Delta t}$ and reports the frame rate. Report $D$ from mean-square displacements, and call a particle "moving at a speed" only when its displacement grows linearly with time (drift).

> [!warning] "Big particles do not undergo Brownian motion"
> Every particle holds $\frac12 k_BT$ of kinetic energy per axis whatever its size ([[Equipartition Theorem]]). Larger particles diffuse more slowly ($D \propto 1/a$) and, if dense, sediment, which hides the motion; but a 1 µm bead visibly jiggles.

> [!warning] "Jiggling inside a cell is a sign of active transport"
> Brownian motion is thermal and needs no energy. Activity shows as drift, superdiffusive mean-square displacement, or dependence on ATP ([[Nonequilibrium Steady State]]); jiggling alone proves nothing.

> [!warning] "Each step of a simulated Brownian track is one molecular collision"
> A Gaussian step of variance $2D\Delta t$ summarizes the effect of a huge number of collisions. Its size is set by the chosen $\Delta t$, not by any molecular distance.

## Exercises

> [!question] Exercise 1 (L2)
> A vesicle of radius 100 nm diffuses in water at 37 °C ($\eta = 0.6947$ mPa·s). Compute $D$ and the time for its 3D root-mean-square displacement to reach 5 µm. Why is this an underestimate of the time in a cell?

> [!success]- Solution
> $D = k_BT/(6\pi\eta a) = 4.28 \times 10^{-21}/(6\pi \times 0.6947 \times 10^{-3} \times 10^{-7}) = 3.27 \times 10^{-12}$ m²/s $= 3.3$ µm²/s (half the 50 nm value). $t = r^2/6D = 25/(6 \times 3.27) = 1.3$ s. Stokes-Einstein with the viscosity of water gives the fastest case. In the crowded cytoplasm, where even proteins diffuse about ten times more slowly than in water,[^pboc] the vesicle's $D$ must be measured.

> [!question] Exercise 2 (L2)
> Generalize Einstein's argument: particles in a potential $U(x)$ feel the force $-U'(x)$ and drift at $-U'/\zeta$. Show that zero total flux together with the Boltzmann distribution requires $D = k_BT/\zeta$.

> [!success]- Solution
> Flux $J = -c\,U'/\zeta - D\,c'$. At equilibrium $J = 0$ and $c \propto e^{-U/k_BT}$, so $c' = -c\,U'/k_BT$. Then $J = -cU'/\zeta + D\,cU'/k_BT = cU'\left(D/k_BT - 1/\zeta\right) = 0$ for every $x$ where $U' \neq 0$, hence $D = k_BT/\zeta$. Any other $D$ would make the equilibrium distribution non-Boltzmann.

> [!question] Exercise 3 (L2)
> A protein with $D = 10$ µm²/s in the cytoplasm is tracked in 2D at frame intervals of 10 ms and 100 ms. Compute the apparent speeds and the mean-square displacements per frame. Which quantity is a property of the protein?

> [!success]- Solution
> Apparent speed $\sqrt{\pi D/\Delta t}$: $\sqrt{\pi \times 10/0.01} = 56$ µm/s and $\sqrt{\pi \times 10/0.1} = 17.7$ µm/s. Mean-square displacement $4D\Delta t$: 0.4 µm² and 4 µm²; both give $D = 10$ µm²/s. $D$ is the protein's property; the speed is the frame interval's.

> [!question] Exercise 4 (L3, Python)
> Simulate 1,000 2D tracks of 100 frames ($D = 0.1$ µm²/s, $\Delta t = 50$ ms), estimate $D$ for each with the maximum-likelihood formula and report the mean and relative spread. How many frames give 5 % precision?

> [!success]- Solution
> ```python
> import math, random, statistics
> rng = random.Random(2)
> D, dt, n = 0.1, 0.05, 100                         # um^2/s, s, steps per track
> sd = math.sqrt(2 * D * dt)
> est = []
> for _ in range(1000):
>     ss = sum(rng.gauss(0, sd) ** 2 + rng.gauss(0, sd) ** 2 for _ in range(n))
>     est.append(ss / (4 * n * dt))
> m, s = statistics.fmean(est), statistics.stdev(est)
> print(f"D_hat: mean {m:.4f}, relative SD {s / m:.3f} (1/sqrt(n) = {1 / math.sqrt(n):.3f})")
> print("steps for 5 % precision:", math.ceil(1 / 0.05 ** 2))
> ```
> ```text
> D_hat: mean 0.0996, relative SD 0.103 (1/sqrt(n) = 0.100)
> steps for 5 % precision: 400
> ```
> The estimator is unbiased and its spread matches $1/\sqrt{n}$. Two vesicles whose $D$ differ by 15 % cannot be told apart from 100-frame tracks; a histogram of single-track $D$ values is broadened by this noise even for identical particles.

> [!question] Exercise 5 (L3)
> Half of the tracked particles have $D_1 = 1$ µm²/s and half $D_2 = 0.1$ µm²/s. Show that pooled 1D displacements over $\Delta t$ have kurtosis $3\langle D^2\rangle/\langle D\rangle^2$ and compute it.

> [!success]- Solution
> For one particle, $\Delta x \sim \mathcal N(0, \sigma^2)$ with $\sigma^2 = 2D\Delta t$, so $\langle\Delta x^2\rangle = \sigma^2$ and $\langle\Delta x^4\rangle = 3\sigma^4$. Pooling averages over $D$: $\langle\Delta x^2\rangle = 2\Delta t\langle D\rangle$, $\langle\Delta x^4\rangle = 12\Delta t^2\langle D^2\rangle$, so kurtosis $= 3\langle D^2\rangle/\langle D\rangle^2$. Here $\langle D\rangle = 0.55$, $\langle D^2\rangle = 0.505$: kurtosis $= 3 \times 0.505/0.3025 = 5.0$. Heavy tails come from mixing two Brownian populations, not from non-Brownian motion of any particle.

> [!question] Exercise 6 (L3, Python)
> Check $T(0) = L^2/2D$ by simulation ($L = D = 1$, reflecting wall at 0), with time steps of $10^{-3}$ and $10^{-4}$. Explain the small discrepancy.

> [!success]- Solution
> ```python
> import math, random, statistics
> rng = random.Random(9)
> L, D = 1.0, 1.0
> for dt in (1e-3, 1e-4):
>     sd = math.sqrt(2 * D * dt)
>     times = []
>     for _ in range(1000):
>         x, t = 0.0, 0.0
>         while x < L:
>             x = abs(x + rng.gauss(0, sd))       # reflection at 0
>             t += dt
>         times.append(t)
>     print(f"dt = {dt:g}: mean first-passage time {statistics.fmean(times):.3f} (L^2/2D = {L * L / (2 * D)})")
> ```
> ```text
> dt = 0.001: mean first-passage time 0.537 (L^2/2D = 0.5)
> dt = 0.0001: mean first-passage time 0.529 (L^2/2D = 0.5)
> ```
> The simulation checks for the target only at multiples of $\Delta t$, so it misses excursions past $L$ between two checks and detects the passage late; this bias shrinks as $\sqrt{\Delta t}$. The rest is statistical: with 1,000 walkers the standard error is about 0.013. A Brownian path crosses a level infinitely often just after its first passage, which is why first-passage problems need small steps or exact boundary corrections.

## Mastery checklist

- [ ] 1 Recognized: I can define Brownian motion, state the three properties of the Wiener process and write $\langle x^2\rangle = 2Dt$ and $D = k_BT/\zeta$.
- [ ] 2 Understood: I can explain why displacements are Gaussian, why a diffusing particle has no speed, and derive the Einstein relation from sedimentation equilibrium.
- [ ] 3 Practiced: I can simulate Brownian tracks, estimate $D$ by maximum likelihood with its uncertainty, and compute first-passage times.
- [ ] 4 Applied: I analyzed real tracks of proteins or vesicles, reported $D$ rather than speeds, and tested linearity, independence and Gaussianity.
- [ ] 5 Explained: I can teach the fluctuation-dissipation meaning of $D = k_BT/\zeta$, the scaling properties of Brownian paths, and how heterogeneity, confinement and active transport show up in tracking data.

## References

[^einstein]: [[Einstein 1905 - On the Motion of Small Particles Suspended in Liquids at Rest]], *Annalen der Physik* 17:549-560 (diffusion of suspended particles balanced against a force; $D = k_BT/(6\pi\eta a)$ with Stokes' friction; mean-square displacement $2Dt$; displacements as a way to determine Avogadro's number).
[^dill]: [[Molecular Driving Forces (Dill)]], 2nd ed. (2010), treatment of microscopic dynamics (random walks, diffusion and Brownian motion).
[^pboc]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), treatment of diffusion: the Einstein relation $D = k_BT/\zeta$, and protein diffusion about tenfold slower in the cytoplasm than in water.
[^purcell]: [[Purcell 1977 - Life at Low Reynolds Number]], *American Journal of Physics* 45(1):3-11 (inertia is negligible for microorganisms in water: motion stops when the force stops).
[^up147]: [[University Physics (OpenStax)]], Volume 1, ch. 14 "Fluid Mechanics", §14.7 "Viscosity and Turbulence" (Table 14.4: viscosity of water at 20 °C and 37 °C).
[^neuman]: [[Neuman 2004 - Optical Trapping]], *Review of Scientific Instruments* 75(9):2787-2809 (calibration of trap stiffness from the thermal motion of a trapped bead).
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA: Boltzmann constant $1.380\,649 \times 10^{-23}$ J K⁻¹, exact since the 2019 SI.
