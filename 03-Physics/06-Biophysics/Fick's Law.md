---
aliases:
  - Fick's First Law
  - Fick's Second Law
  - Diffusion Equation
  - Diffusive Flux
  - Loi de Fick
  - Équation de diffusion
tags:
  - type/concept
  - domain/physics
  - domain/biology
  - domain/mathematics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Diffusion]]"
  - "[[Molar Concentration]]"
  - "[[Derivative]]"
  - "[[Partial Derivative]]"
  - "[[Exponential Function]]"
related:
  - "[[Stokes-Einstein Relation]]"
  - "[[Diffusion-Limited Reaction]]"
  - "[[Brownian Motion]]"
  - "[[Membrane Transport]]"
  - "[[Cell Membrane]]"
  - "[[Lipid Bilayer]]"
  - "[[Developmental Biology]]"
  - "[[Partial Differential Equation]]"
  - "[[Finite Difference]]"
  - "[[Ohm's Law]]"
  - "[[Reynolds Number]]"
  - "[[Membrane Potential]]"
projects: []
sources:
  - "[[Physical Biology of the Cell (Phillips)]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Gregor 2007 - Stability and Nuclear Dynamics of the Bicoid Morphogen Gradient]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
---

# Fick's Law

> [!abstract]
> Fick's law turns the random walk of single molecules into a rule for populations: molecules flow down a concentration gradient at a rate proportional to its steepness, and combining this flux with conservation of matter gives the diffusion equation, whose solutions in a slab, around a sphere or along an embryo set membrane fluxes, nutrient uptake and morphogen gradients.

## Definition

**Fick's first law** states that the diffusive flux $J$ (amount crossing a unit area per unit time) is proportional to the concentration gradient and points down it:

$$J = -D\,\frac{\partial c}{\partial x} \qquad \big(\mathbf{J} = -D\,\nabla c \text{ in three dimensions}\big),$$

with $D$ the diffusion coefficient of [[Diffusion]]. Combined with conservation of the number of molecules, it gives **Fick's second law**, the diffusion equation $\partial c/\partial t = D\,\partial^2 c/\partial x^2$ ($D\nabla^2 c$ in 3D).[^pboc] Units: with $c$ in mol m⁻³ and $D$ in m² s⁻¹, $J$ is in mol m⁻² s⁻¹.

> [!tip] In plain words
> A concentration that changes twice as steeply drives twice the flow. The minus sign sends the flow downhill: if the concentration rises toward the right, the net flow of molecules goes to the left.

## Why it matters

- **Morphogen gradients.** A protein made at one end of an embryo and degraded everywhere forms a gradient that cells read as position; quantitative imaging of such gradients is fitted with the solutions below ([[Developmental Biology]]).[^alberts-dev]
- **Nutrient uptake and cell size.** Diffusion caps how fast a cell can collect a nutrient, a cap that grows with the radius while demand grows with the volume ([[Bacteria]]).
- **Membranes and drugs.** Passive permeation, $J = P\,\Delta c$, is Fick's law across a thin layer; its permeability coefficient connects to solubility and diffusion inside the bilayer ([[Cell Membrane]], [[Lipid Bilayer]]).
- **Fitting and simulating.** Photobleaching recovery, gradient imaging and reaction-diffusion models of signaling are solved numerically on grids; the stability rule of the simplest scheme (Advanced) is the first bug to avoid ([[Finite Difference]], [[Partial Differential Equation]]).

## Core (L2)

### From random walkers to a flux

Use the lattice walk of [[Diffusion#Thermal motion as a random walk]]: every $\tau$, each molecule steps $\pm a$ with probability 1/2. Count the molecules in two neighbouring slabs of width $a$ and area $A$, one on each side of a plane: $N_\text{left} = c(x)\,aA$ and $N_\text{right} = c(x + a)\,aA$. In one step, half of each crosses the plane, so the net flux is

$$J = \frac{\tfrac{1}{2}N_\text{left} - \tfrac{1}{2}N_\text{right}}{A\,\tau} = -\frac{a^2}{2\tau}\,\frac{c(x + a) - c(x)}{a} \;\longrightarrow\; -D\,\frac{\partial c}{\partial x}, \qquad D = \frac{a^2}{2\tau}.$$

> [!tip] In plain words
> Half of the left slab steps right, half of the right slab steps left, and the net flow is the difference. With 100 molecules on the left and 80 on the right, 50 cross one way and 40 the other: 10 net.

No force pushes the molecules: the flux comes from unequal numbers of unbiased walkers on the two sides, the population version of the statistical argument in [[Diffusion]].[^pboc] When the concentration is uniform, the flux vanishes even though every molecule keeps moving.

### Conservation gives the second law

For a thin slab between $x$ and $x + dx$, molecules in minus molecules out per unit time change the content: $\partial_t c\,dx = J(x) - J(x + dx)$, so $\partial_t c = -\partial_x J$ (the **continuity equation**). Substituting the first law:

$$\frac{\partial c}{\partial t} = D\,\frac{\partial^2 c}{\partial x^2}.$$

> [!tip] In plain words
> Compare the concentration at a point with the average of its two close neighbors. If it is lower, it rises; if higher, it falls. If it is exactly halfway, as on a straight slope, it stays the same even though molecules keep flowing through.

A concentration rises where the profile is curved upward (a local dip fills in) and falls at a peak. A **steady state** needs $\partial_x^2 c = 0$ in 1D, $\nabla^2 c = 0$ in 3D, plus whatever sources and sinks the problem has.

### Three steady states worth knowing

![[fick-law-steady-geometries.svg]]

| Geometry | Equation | Profile | Flux |
|---|---|---|---|
| Slab of thickness $L$, concentrations $c_1$, $c_2$ on its faces | $c'' = 0$ | linear | $J = D(c_1 - c_2)/L$ |
| Perfectly absorbing sphere of radius $a$, $c \to c_\infty$ far away | $\frac{1}{r^2}\frac{d}{dr}\!\big(r^2 \frac{dc}{dr}\big) = 0$ | $c = c_\infty(1 - a/r)$ | total current $I = 4\pi D a\, c_\infty$ |
| Source at $x = 0$, uniform degradation at rate $k$ | $D c'' - k c = 0$ | $c = c_0\, e^{-x/\lambda}$ | decay length $\lambda = \sqrt{D/k}$ |

The sphere result: the general radial solution is $c = A + B/r$; $c(a) = 0$ and $c(\infty) = c_\infty$ give $A = c_\infty$, $B = -a c_\infty$, and the inward current through any sphere is $I = 4\pi r^2 D\, dc/dr = 4\pi D a c_\infty$. It is the basis of [[Diffusion-Limited Reaction|diffusion-limited reaction rates]].

### Bio: a morphogen gradient

A **morphogen** is a signal whose concentration gradient gives cells different fates according to their position; in the early *Drosophila* embryo, Bicoid protein made at the anterior end forms such a gradient along the head-to-tail axis.[^alberts-dev] The simplest model, synthesis-diffusion-degradation, is the third row of the table: molecules enter at $x = 0$, diffuse, and are destroyed with rate $k$, so a molecule lives on average $1/k$ and wanders about $\sqrt{D/k}$ before it disappears. A target gene switched on above a threshold $c_T$ is expressed up to

$$x_T = \lambda \ln\frac{c_0}{c_T}.$$

> [!tip] In plain words
> The concentration is divided by about 2.7 over each length $\lambda$. The logarithm counts how many such lengths it takes to go down to the threshold: if the source is 100 times the threshold, the boundary sits 4.6 lengths away.

Every threshold sits at a distance set by $\lambda$, and doubling the source moves **every** boundary by the same $\lambda \ln 2$ (Worked example): an exponential gradient converts fold changes of the source into shifts of position.

### Bio: how fast can a cell eat?

A cell that captures every nutrient molecule reaching its surface is the absorbing sphere: its maximal uptake is $I = 4\pi D a c_\infty$. With $D = 1000$ µm²/s, the order of magnitude for a small molecule in water,[^pboc] and $c_\infty = 1$ µM, a cell of radius 1 µm can collect at most $7.6 \times 10^6$ molecules per second (Computational representation). Uptake grows as $a$ but volume as $a^3$, so uptake **per unit volume** falls as $1/a^2$: a cell ten times larger gets a hundred times less per µm³. Diffusive supply favours small cells in dilute environments.

## Advanced (L3)

### Time-dependent solutions

Two solutions cover most transient problems ([[Diffusion#The diffusion equation and its Gaussian solution]] gives the first):

- **Point release** of $n_0$ molecules per unit area: the Gaussian $c = \frac{n_0}{\sqrt{4\pi Dt}}\, e^{-x^2/4Dt}$.
- **Concentration held at $c_0$ on the plane $x = 0$** of an initially empty half-space: $c(x, t) = c_0\,\operatorname{erfc}\!\big(x/\sqrt{4Dt}\big)$, which one checks by substitution. The front advances as $\sqrt{4Dt}$. For a small molecule ($D = 1000$ µm²/s), half the boundary concentration reaches 10 µm in about 0.1 s and 50 µm in a few seconds.

The approach to the morphogen steady state is slower than either: each point equilibrates on the timescale of the degradation, $1/k$, and points farther from the source take longer (simulated in the Computational representation, where $1/k \approx 2.8$ h).

### Membrane permeation as Fick's law

Inside a membrane of thickness $d$, a solute with partition coefficient $K$ between oil and water and diffusion coefficient $D_m$ in the hydrocarbon has edge concentrations $K c_1$ and $K c_2$. The slab formula then gives $J = (K D_m/d)(c_1 - c_2)$, which identifies the **permeability coefficient** $P = K D_m/d$ of $J = P\,\Delta c$. Since $K$ varies over many orders of magnitude, it dominates: smaller and more hydrophobic molecules cross faster, as observed for protein-free bilayers.[^alberts-tr] The physics of $K$ for ions is in [[Lipid Bilayer]].

### Resistances in series

Fick's law has the form of [[Ohm's Law]]: a concentration difference drives a current through a resistance. Around a sphere, the diffusive resistance is $R_D = 1/(4\pi D a)$; a membrane of permeability $P$ adds $R_P = 1/(4\pi a^2 P)$. If the cytoplasm consumes the solute at once, the uptake is

$$I = \frac{c_\infty}{R_D + R_P} = \frac{c_\infty}{\dfrac{1}{4\pi D a} + \dfrac{1}{4\pi a^2 P}}.$$

> [!tip] In plain words
> The concentration far away drives the molecules in, and two obstacles in a row slow them: the trip through the medium, then the crossing of the membrane. Obstacles in a row add up, and the larger one decides most of the result.

The membrane limits uptake when $R_P > R_D$, i.e. $a < D/P$; diffusion in the medium limits it when $a > D/P$ (Exercise 4). The same additivity reappears for partially reactive targets in [[Diffusion-Limited Reaction]].

### Does swimming help?

Moving at speed $v$ adds advection; its importance relative to diffusion is the Péclet number $\mathrm{Pe} = va/D$, built like the [[Reynolds Number]]. For a bacterium of radius 1 µm swimming at an assumed 30 µm/s in a small-molecule solution ($D = 1000$ µm²/s), $\mathrm{Pe} = 0.03$: the depleted zone around the cell is barely disturbed, so swimming does not raise uptake at a given place; it pays by moving the cell to a richer place.

## Frontier (M1)

- **Is diffusion fast enough?** For Bicoid, photobleaching and indirect estimates gave diffusion constants of at most about 1 µm²/s.[^gregor] The time to build a gradient by diffusion scales as $\lambda^2/D$; with an assumed $\lambda = 100$ µm this is at least $10^4$ s, about 2.8 h, to compare with the developmental time available. Such order-of-magnitude checks are how quantitative imaging tests the textbook model (Exercise 6 fits $\lambda$ from data).
- **Reaction-diffusion systems.** Adding nonlinear reaction terms to $\partial_t c = D\nabla^2 c$ gives coupled reaction-diffusion equations, treated with their boundary conditions in [[Partial Differential Equation]] at M1; numerical solutions on grids start from the scheme below.
- **Precision.** A nucleus reads the gradient by counting molecules; if the count is Poisson with mean $N$, its relative error is $1/\sqrt{N}$ ([[Poisson Distribution]]), and through $x_T = \lambda\ln(c_0/c_T)$ a relative concentration error $\delta$ becomes a position error of about $\lambda\delta$. With $\lambda = 100$ µm, locating a boundary to within 5 µm needs $\delta \approx 0.05$, hence $N \approx 400$ molecules counted: a physical limit any reading mechanism must beat.

## Mathematical representation

- Concentration $c(\mathbf{r}, t)$ (molecules or moles per volume), flux $\mathbf{J}(\mathbf{r}, t)$ (per area per time), diffusion coefficient $D$ (m² s⁻¹).
- **First law**: $\mathbf{J} = -D\nabla c$. **Continuity**: $\partial_t c + \nabla \cdot \mathbf{J} = s(\mathbf{r}, t)$, with $s$ the net local production. **Second law** with first-order degradation: $\partial_t c = D\nabla^2 c - k c + s$.
- **Steady states**: slab $c(x) = c_1 + (c_2 - c_1)x/L$; sphere $c(r) = c_\infty(1 - a/r)$, $I = 4\pi D a c_\infty$; source-degradation $c(x) = c_0 e^{-x/\lambda}$, $\lambda = \sqrt{D/k}$, with $c_0 = j_0\lambda/D$ for an influx $j_0$ at $x = 0$.
- **Half-space with fixed boundary concentration**: $c(x, t) = c_0\operatorname{erfc}(x/\sqrt{4Dt})$, $\operatorname{erfc}(z) = \frac{2}{\sqrt\pi}\int_z^\infty e^{-u^2}du$.
- **Explicit finite differences** (FTCS) on a grid $x_i = i\,\Delta x$, $t_n = n\,\Delta t$: $c_i^{n+1} = c_i^n + r\,(c_{i+1}^n - 2c_i^n + c_{i-1}^n)$, $r = D\Delta t/\Delta x^2$. A Fourier mode $e^{iq x_i}$ is multiplied each step by $1 - 4r\sin^2(q\Delta x/2)$, whose magnitude stays $\le 1$ for all $q$ only if $r \le 1/2$: the stability condition.

## Computational representation

The morphogen model solved by finite differences with the standard library (influx through a ghost node at $x = 0$, a reflecting wall at $x = L$), then the erfc profile and the uptake cap. $N_A$ is exact.[^nist]

```python
import math


def ftcs_sdd(D, k, j0, L, nx, t_end, r=0.4):
    """Explicit finite differences for dc/dt = D c'' - k c on [0, L].
    Influx j0 at x = 0 (molecules per area per time), no flux at x = L."""
    dx = L / (nx - 1)
    dt = r * dx * dx / D                      # stable if D dt / dx^2 <= 1/2
    c = [0.0] * nx
    for _ in range(round(t_end / dt)):
        lap = [0.0] * nx
        lap[0] = 2 * (c[1] - c[0]) / dx**2 + 2 * j0 / (D * dx)   # ghost node carries the influx
        lap[-1] = 2 * (c[-2] - c[-1]) / dx**2                    # reflecting wall
        for i in range(1, nx - 1):
            lap[i] = (c[i + 1] - 2 * c[i] + c[i - 1]) / dx**2
        c = [ci + dt * (D * li - k * ci) for ci, li in zip(c, lap)]
    return c, dx


D, k = 1.0, 1e-4                 # um^2/s and 1/s (illustrative morphogen)
lam = math.sqrt(D / k)           # decay length, um
j0 = D / lam                     # chosen so that the steady c(0) = j0*lam/D = 1
L, nx = 500.0, 101
print(f"lambda = {lam:.0f} um")
for hours in (1, 3, 10, 30):
    c, dx = ftcs_sdd(D, k, j0, L, nx, hours * 3600)
    row = "  ".join(f"x={x:3d}: {c[int(x / dx)]:.3f}" for x in (0, 100, 200, 300))
    print(f"t = {hours:2d} h  {row}")
print("steady  ", "  ".join(f"x={x:3d}: {math.exp(-x / lam):.3f}" for x in (0, 100, 200, 300)))

# constant concentration held at x = 0 (semi-infinite medium): c = c0 erfc(x / sqrt(4 D t))
Dsm = 1000.0                     # um^2/s, small molecule in water
for t in (0.01, 0.1, 1.0):
    print(f"t = {t:4.2f} s: c/c0 at 10 um = {math.erfc(10 / math.sqrt(4 * Dsm * t)):.3f}, "
          f"at 50 um = {math.erfc(50 / math.sqrt(4 * Dsm * t)):.3f}")

# maximal diffusive uptake by a perfectly absorbing sphere: I = 4 pi D a c_inf
NA = 6.02214076e23


def uptake_per_s(D_um2_s, a_um, c_molar):
    c_per_m3 = c_molar * 1e3 * NA
    return 4 * math.pi * D_um2_s * 1e-12 * a_um * 1e-6 * c_per_m3


for a in (1, 10):
    I = uptake_per_s(1000, a, 1e-6)
    vol = 4 / 3 * math.pi * a**3
    print(f"a = {a:2d} um: I = {I:.2e} molecules/s, per um^3 of cell = {I / vol:.2e}")
```

```text
lambda = 100 um
t =  1 h  x=  0: 0.604  x=100: 0.078  x=200: 0.004  x=300: 0.000
t =  3 h  x=  0: 0.858  x=100: 0.246  x=200: 0.056  x=300: 0.010
t = 10 h  x=  0: 0.992  x=100: 0.361  x=200: 0.130  x=300: 0.046
t = 30 h  x=  0: 1.000  x=100: 0.368  x=200: 0.136  x=300: 0.051
steady   x=  0: 1.000  x=100: 0.368  x=200: 0.135  x=300: 0.050
t = 0.01 s: c/c0 at 10 um = 0.025, at 50 um = 0.000
t = 0.10 s: c/c0 at 10 um = 0.480, at 50 um = 0.000
t = 1.00 s: c/c0 at 10 um = 0.823, at 50 um = 0.264
a =  1 um: I = 7.57e+06 molecules/s, per um^3 of cell = 1.81e+06
a = 10 um: I = 7.57e+07 molecules/s, per um^3 of cell = 1.81e+04
```

After 3 h ($\approx 1/k$) the source region is near steady state but $x = 300$ µm is at a fifth of its final value: far points equilibrate last. The grid uses $r = 0.4$; Exercise 5 shows what $r > 1/2$ does.

## Worked example

> [!example] Reading positions from an exponential gradient (invented numbers)
> A morphogen has $\lambda = 100$ µm and $c_0 = 1$ (relative units). Three target genes switch on above $c_T = 0.5$, $0.2$ and $0.05$.
> 1. **Boundaries**: $x_T = \lambda\ln(c_0/c_T)$ gives $100\ln 2 = 69$ µm, $100\ln 5 = 161$ µm and $100\ln 20 = 300$ µm.
> 2. **Double the source** ($c_0 = 2$): the boundaries move to 139, 230 and 369 µm, all by $\lambda\ln 2 = 69$ µm.
> 3. **Interpretation**: a twofold dosage change of the source gene shifts every boundary by the same distance, about 0.7 $\lambda$. Measuring such shifts in embryos with extra or fewer copies of the source gene would test whether the gradient is exponential and estimate $\lambda$ without knowing absolute concentrations.

## Common misconceptions

> [!warning] "Flux is proportional to concentration"
> It is proportional to the concentration **gradient**. A uniform 1 M solution has zero net flux; a gentle gradient in a dilute solution has a net flux.

> [!warning] "Molecules diffuse towards low concentration because something pushes them"
> Each molecule moves randomly; the net flow is the difference between two unbiased streams (Core). This is why Fick's law needs no force, and why adding a real force (an electric field on an ion) adds a separate drift term ([[Membrane Potential#Deriving GHK under a constant field]]).

> [!warning] "A bigger cell takes up proportionally more nutrient"
> Diffusive uptake grows with the radius, not with the area or the volume: per unit volume it falls as $1/a^2$.

> [!warning] "A gradient's length scale grows forever"
> Without degradation, a spreading profile keeps widening as $\sqrt{Dt}$. With degradation it stops at $\lambda = \sqrt{D/k}$: the steady gradient length is set by how far a molecule travels during its lifetime.

## Exercises

> [!question] Exercise 1 (L2)
> Oxygen ($D = 2000$ µm²/s, illustrative) crosses a 10 µm layer of tissue with a concentration difference of 0.1 mM between its faces. Compute the steady flux in mol m⁻² s⁻¹.

> [!success]- Solution
> SI units: $D = 2 \times 10^{-9}$ m²/s, $\Delta c = 0.1$ mol/m³, $L = 10^{-5}$ m. $J = D\Delta c/L = 2 \times 10^{-9} \times 0.1 / 10^{-5} = 2.0 \times 10^{-5}$ mol m⁻² s⁻¹. Halving the thickness doubles the flux: thin barriers are why lungs and capillaries are thin.

> [!question] Exercise 2 (L2)
> A morphogen has a lifetime $1/k = 30$ min. Compute $\lambda$ for $D = 1$ µm²/s and for $D = 10$ µm²/s, and the boundary shift caused by doubling the source in each case.

> [!success]- Solution
> $k = 1/1800$ s⁻¹. $\lambda = \sqrt{D/k}$: $\sqrt{1800} = 42$ µm and $\sqrt{18000} = 134$ µm. Shifts $\lambda\ln 2$: 29 µm and 93 µm. A tenfold larger $D$ lengthens the gradient only $\sqrt{10} \approx 3.2$-fold.

> [!question] Exercise 3 (L2)
> Show that the maximal uptake per unit volume of a spherical absorber is $3Dc_\infty/a^2$. With $D = 1000$ µm²/s and $c_\infty = 1$ µM, compare $a = 1$ µm with $a = 10$ µm.

> [!success]- Solution
> $I/V = 4\pi D a c_\infty/(\frac{4}{3}\pi a^3) = 3Dc_\infty/a^2$. With $c_\infty = 1$ µM $= 6.02 \times 10^{17}$ molecules/L $= 602$ molecules/µm³ (1 L $= 10^{15}$ µm³): $I/V = 3 \times 1000 \times 602/a^2 = 1.8 \times 10^6/a^2$ molecules per µm³ of cell per second ($a$ in µm), that is $1.8 \times 10^6$ s⁻¹ at 1 µm and $1.8 \times 10^4$ s⁻¹ at 10 µm, as in the code output: a hundredfold less for the larger cell.

> [!question] Exercise 4 (L3)
> Derive the series formula $I = c_\infty/(R_D + R_P)$ by writing the uptake both as diffusion to a sphere whose surface concentration is $c_s$ and as permeation $4\pi a^2 P c_s$. For $D = 1000$ µm²/s, find the radius above which diffusion in the medium, not the membrane, limits uptake, for $P = 10^{-2}$, $10^{-4}$ and $10^{-6}$ cm/s.

> [!success]- Solution
> Outside, the steady profile with $c(a) = c_s$ is $c = c_\infty - (c_\infty - c_s)a/r$, carrying $I = 4\pi D a (c_\infty - c_s)$. Through the membrane, $I = 4\pi a^2 P c_s$. Eliminating $c_s$: $I(1/(4\pi Da) + 1/(4\pi a^2 P)) = c_\infty$. Diffusion limits when $R_D > R_P$, i.e. $a > D/P$: with $D = 10^{-5}$ cm²/s, $D/P = 10$ µm, 1 mm and 10 cm. Only a membrane packed with transporters (large effective $P$) lets a micrometre-sized cell reach the diffusive cap; for slowly permeating solutes the membrane is the bottleneck.

> [!question] Exercise 5 (L3, Python)
> Solve the half-space problem ($c = 1$ held at $x = 0$, $c = 0$ initially, $D = 1$, $\Delta x = 1$, 61 nodes, $t = 200$) with the FTCS scheme for $r = 0.4$, 0.5 and 0.6, and compare with $\operatorname{erfc}(x/\sqrt{4Dt})$.

> [!success]- Solution
> ```python
> import math
>
>
> def ftcs_step_problem(r, nx=61, L=60.0, D=1.0, t_end=200.0):
>     dx = L / (nx - 1); dt = r * dx * dx / D
>     c = [1.0] + [0.0] * (nx - 1)
>     steps = round(t_end / dt)
>     for _ in range(steps):
>         new = c[:]
>         for i in range(1, nx - 1):
>             new[i] = c[i] + r * (c[i + 1] - 2 * c[i] + c[i - 1])
>         new[0], new[-1] = 1.0, 0.0
>         c = new
>     t = steps * dt
>     err = max(abs(c[i] - math.erfc(i * dx / math.sqrt(4 * D * t))) for i in range(nx))
>     return t, err
>
>
> for r in (0.4, 0.5, 0.6):
>     t, err = ftcs_step_problem(r)
>     print(f"r = {r}: t = {t:.0f}, max |error| = {err:.3g}")
> ```
> Output: `r = 0.4: t = 200, max |error| = 0.0027`, `r = 0.5: t = 200, max |error| = 0.0027`, `r = 0.6: t = 200, max |error| = 1.94e+45`. Above $r = 1/2$ the shortest-wavelength mode is amplified by $|1 - 4r| > 1$ each step and grows until it swamps the solution. Halving $\Delta x$ forces a 4× smaller $\Delta t$: explicit schemes get expensive on fine grids, which is why implicit schemes exist ([[Finite Difference]]).

> [!question] Exercise 6 (M1, Python)
> Fit $\lambda$ to an invented gradient: $c(x) = e^{-x/90}$ sampled every 25 µm from 0 to 400 µm with 10 % multiplicative log-normal noise (seed 3). Assuming $D = 1$ µm²/s, infer $k$ and the lifetime. Why fit $\ln c$ rather than $c$?

> [!success]- Solution
> ```python
> import math, random, statistics
>
> rng = random.Random(3)
> xs = list(range(0, 401, 25))
> cs = [math.exp(-x / 90) * math.exp(rng.gauss(0, 0.1)) for x in xs]
> fit = statistics.linear_regression(xs, [math.log(c) for c in cs])
> lam_hat = -1 / fit.slope
> print(f"fitted lambda = {lam_hat:.1f} um (true 90); k for D = 1 um^2/s: {1 / lam_hat**2:.2e} 1/s, "
>       f"lifetime {lam_hat**2 / 3600:.1f} h")
> ```
> Output: `fitted lambda = 87.9 um (true 90); k for D = 1 um^2/s: 1.29e-04 1/s, lifetime 2.1 h`. Multiplicative noise becomes additive and constant on the log scale, so ordinary least squares on $\ln c$ weights every point fairly ([[Linear Regression]]); fitting $c$ directly would let the bright anterior points dominate. $\lambda$ alone gives only the ratio $D/k$: one of the two must be measured independently, the situation the Bicoid measurements addressed.[^gregor]

## Mastery checklist

- [ ] 1 Recognized: I can write Fick's first and second laws with units and say what each symbol means.
- [ ] 2 Understood: I can derive the flux from a random walk, the diffusion equation from conservation, and explain the exponential morphogen gradient and the $1/a^2$ uptake penalty.
- [ ] 3 Practiced: I can solve the slab, sphere and source-degradation steady states and implement a stable finite-difference solver.
- [ ] 4 Applied: I fitted a decay length to a real gradient image or estimated the uptake limit of a real organism from measured $D$, size and concentration.
- [ ] 5 Explained: I can teach membrane permeation and series resistances, the Péclet argument against "swimming to eat", and what $\lambda$ can and cannot tell about $D$ and $k$.

## References

[^pboc]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), treatment of diffusion: net flux down a concentration gradient (Fick's first law), the diffusion equation, typical diffusion coefficients of small molecules in water (about 1000 µm²/s).
[^alberts-dev]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of development: morphogens and their concentration gradients, the Bicoid gradient along the anteroposterior axis of the *Drosophila* embryo.
[^alberts-tr]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), ch. 11 "Membrane Transport of Small Molecules and the Electrical Properties of Membranes" (the smaller and the more hydrophobic a molecule, the faster it diffuses across a protein-free bilayer).
[^gregor]: [[Gregor 2007 - Stability and Nuclear Dynamics of the Bicoid Morphogen Gradient]], *Cell* 130:141-152 (photobleaching and indirect estimates of Bicoid-eGFP diffusion constants, $D \le 1$ µm²/s).
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA: Avogadro constant $6.022\,140\,76 \times 10^{23}$ mol⁻¹, exact since the 2019 SI.
