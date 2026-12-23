---
aliases:
  - Compartment Model
  - Mass-Balance Model
  - Pharmacokinetic Model
  - One-Compartment Model
  - Two-Compartment Model
  - Modèle compartimental
tags:
  - type/concept
  - domain/mathematics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Mathematical Model]]"
  - "[[Exponential Growth]]"
  - "[[Ordinary Differential Equation]]"
  - "[[Logarithm]]"
related:
  - "[[SIR Model]]"
  - "[[Basic Reproduction Number]]"
  - "[[System of Differential Equations]]"
  - "[[Linear Differential Equation]]"
  - "[[Eigenvalues and Eigenvectors]]"
  - "[[Rate Law]]"
  - "[[Michaelis-Menten Kinetics]]"
  - "[[Lotka-Volterra Model]]"
  - "[[Quasi-Steady-State Approximation]]"
  - "[[Pharmacogenomics]]"
  - "[[ADMET]]"
  - "[[Model Calibration]]"
  - "[[Parameter Identifiability]]"
  - "[[Hill Function]]"
projects: []
sources:
  - "[[Rowland and Tozer's Clinical Pharmacokinetics and Pharmacodynamics (Derendorf)]]"
  - "[[Mathematical Biology (Murray)]]"
  - "[[Nonlinear Dynamics and Chaos (Strogatz)]]"
  - "[[Kermack 1927 - A Contribution to the Mathematical Theory of Epidemics]]"
  - "[[Relling 2011 - Clinical Pharmacogenetics Implementation Consortium]]"
---

# Compartmental Model

> [!abstract]
> A compartmental model splits a system into well-mixed pools and writes, for each pool, rate of change = what flows in minus what flows out: with first-order flows this gives sums of exponentials, which is how a drug's half-life, clearance and volume are read from plasma concentrations, and with an infection flow it gives the susceptible-infected-recovered model of epidemics.

## Definition

A **compartmental model** represents a system as a set of **compartments**, each a pool assumed homogeneous (well mixed), whose contents $x_i(t)$ change only through **flows** between compartments, into the system and out of it. Each compartment obeys a **mass balance**:

$$\frac{dx_i}{dt} = \underbrace{u_i(t) + \sum_{j \ne i} F_{ij}}_{\text{in}} \;-\; \underbrace{\Big(\sum_{j \ne i} F_{ji} + F_{0i}\Big)}_{\text{out}},$$

where $F_{ij}$ is the flow from compartment $j$ to $i$, $F_{0i}$ the loss from $i$ to outside, and $u_i$ an external input. In **linear** models every flow is first order, $F_{ij} = k_{ij}x_j$, with rate constants $k_{ij} \ge 0$. In pharmacokinetics the body is one or a few such compartments, a kinetic abstraction rather than an anatomical organ;[^pk] in epidemiology the compartments are disease states of individuals.[^kermack][^murray]

> [!tip] In plain words
> A pool changes like a bank balance: what comes in (from outside and from other pools) minus what goes out (to other pools and as losses). With 5 units in and 3 out per hour, it gains 2 per hour.

## Why it matters

- **Dosing from data.** Half-life, clearance and volume of distribution, the numbers that set a dose and a dosing interval, are parameters of a compartmental model fitted to plasma concentrations.[^pk] Drug-development pipelines report them for every candidate ([[ADMET]]).
- **Genotype to dose.** Pharmacogenomic guidelines translate a known genotype into a prescribing action;[^relling] for drugs whose elimination depends on a polymorphic enzyme, the argument is a clearance argument, since steady-state exposure is inversely proportional to clearance (Core) ([[Pharmacogenomics]]).
- **Epidemics.** Susceptible, infected and recovered individuals are compartments; the flows between them give epidemic curves and thresholds ([[SIR Model]], [[Basic Reproduction Number]]).[^kermack][^strogatz]
- **Any pool-and-flux system.** mRNA and protein pools, nuclear and cytoplasmic fractions, labeled and unlabeled metabolites: the mass-balance bookkeeping is the same, and it is the first step in writing any kinetic model ([[Rate Law]], [[System of Differential Equations]]).

## Core (L2)

```mermaid
flowchart LR
    subgraph PK["Pharmacokinetics (oral dose)"]
        G["Gut<br/>amount A_g"] -->|"k_a A_g"| C["Central (plasma)<br/>A_1 = V_1 C"]
        C -->|"k_12 A_1"| P["Peripheral<br/>A_2"]
        P -->|"k_21 A_2"| C
        C -->|"k_10 A_1 = CL · C"| E(("eliminated"))
    end
    subgraph EPI["Epidemic (SIR)"]
        S["Susceptible S"] -->|"β S I / N"| I["Infected I"]
        I -->|"γ I"| R["Recovered R"]
    end
```

### Writing the balance

Draw a box per compartment and an arrow per process, then read off one equation per box: each arrow leaving a box is a minus term there and a plus term in the box it enters. Two checks catch most errors: every term appears twice with opposite signs (or once, for inputs and losses), and with no inputs or losses the total $\sum_i x_i$ is constant. In the SIR scheme above, $\frac{d}{dt}(S + I + R) = 0$: the population is closed. In the drug scheme it is not: the amount in the body falls through elimination.

### One compartment, intravenous bolus

A dose $D$ injected into a single compartment of volume $V$ and eliminated by a first-order process obeys $dA/dt = -kA$, so the concentration $C = A/V$ is[^pk]

$$C(t) = \frac{D}{V}e^{-kt}, \qquad t_{1/2} = \frac{\ln 2}{k}.$$

> [!tip] In plain words
> Spreading the dose over the volume gives the starting concentration; then half of what is left disappears in each half-life. With 100 mg in 50 L and a half-life of 3 hours: 2 mg/L at the start, 1 after 3 hours, 0.5 after 6.

This is exponential decay ([[Exponential Growth]] with negative rate): a straight line of slope $-k$ on a semi-log plot ([[Logarithm]]). The pharmacokinetic parameters are defined on this model:[^pk]

- **Volume of distribution** $V = A/C$: the volume that would contain the amount in the body at the plasma concentration. It is a proportionality constant, not a physical space, and can exceed body volume for drugs concentrated in tissues.
- **Clearance** $CL$: the volume of plasma cleared of drug per unit time, so that the elimination rate is $CL \cdot C$. Hence $k = CL/V$ and $t_{1/2} = \ln 2 \cdot V/CL$.
- **Exposure**: the area under the concentration curve, $\mathrm{AUC} = \int_0^\infty C\,dt = D/CL$.

Half-life depends on two physiological quantities: a drug can have a long half-life because it is cleared slowly or because it is widely distributed.

### Constant-rate infusion and steady state

With an input at rate $R$ (mg/h), $dA/dt = R - kA$, so $C(t) = C_{ss}(1 - e^{-kt})$ with $C_{ss} = R/CL$.[^pk] After $n$ half-lives the fraction of steady state reached is $1 - 2^{-n}$: 50 %, 75 %, 87.5 %, 93.8 %, 96.9 % after 1 to 5. The **time** to approach steady state depends only on $k$; the **level** depends on $R$ and $CL$. Halving the clearance doubles the steady-state concentration at the same dosing rate.

### Oral dose: absorption as a second compartment

Absorption from the gut is a first-order flow from a gut compartment, $dA_g/dt = -k_aA_g$, of which a fraction $F$ (the **bioavailability**) reaches the plasma.[^pk] Solving the linear pair gives

$$C(t) = \frac{F D k_a}{V(k_a - k)}\left(e^{-kt} - e^{-k_at}\right), \qquad t_{\max} = \frac{\ln(k_a/k)}{k_a - k}$$

for $k_a \ne k$: a rise, a peak and a decline that ends parallel to the intravenous curve (Exercise 4).

> [!tip] In plain words
> At time 0 the two exponentials are equal, so there is no drug in the plasma. Then the drug enters faster than it leaves, and the level climbs. The peak comes at the moment when entry and elimination are exactly balanced.

### Epidemic compartments

Kermack and McKendrick treated an epidemic as the course of infection after infected individuals are introduced into a community of susceptible ones.[^kermack] In its textbook form, susceptible individuals become infected at rate $\beta SI/N$ (mass action between the two compartments, as in predator-prey encounters, [[Lotka-Volterra Model]]) and infected ones recover at rate $\gamma I$:[^strogatz][^murray]

$$\dot S = -\beta\frac{SI}{N}, \qquad \dot I = \beta\frac{SI}{N} - \gamma I, \qquad \dot R = \gamma I.$$

> [!tip] In plain words
> The dots mean "how fast it changes". People move from $S$ to $I$ to $R$, and what leaves one group enters the next, so the total never changes. An infection takes one susceptible and one infected person, which is why $S$ and $I$ are multiplied.

The infection flow is **nonlinear**, which is what makes epidemics take off, peak and stop; its analysis (threshold, final size, herd immunity) is the [[SIR Model]] and [[Basic Reproduction Number]].

## Advanced (L3)

### Two compartments: distribution and elimination

Many drugs first distribute from plasma into tissues, then are eliminated. With a central compartment (volume $V_1$) and a peripheral one,

$$\frac{d}{dt}\begin{pmatrix}A_1\\A_2\end{pmatrix} = \begin{pmatrix}-(k_{10} + k_{12}) & k_{21}\\ k_{12} & -k_{21}\end{pmatrix}\begin{pmatrix}A_1\\A_2\end{pmatrix},$$

a linear system whose solution is a combination of $e^{-\alpha t}$ and $e^{-\beta t}$, where $-\alpha$ and $-\beta$ are the eigenvalues of the matrix ([[Linear Differential Equation]], [[Eigenvalues and Eigenvectors]]). The plasma concentration is **biexponential**:[^pk]

$$C(t) = Ae^{-\alpha t} + Be^{-\beta t}, \qquad \alpha + \beta = k_{10} + k_{12} + k_{21}, \quad \alpha\beta = k_{10}k_{21}.$$

> [!tip] In plain words
> Each row is the balance of one pool, and the matrix writes both at once. The plasma loses drug by elimination and by passing it to the tissues, and gets back what returns. The tissues gain what the plasma sends and lose what goes back.
>
> Two fading curves are added, one quick and one slow. Their speeds $\alpha$ and $\beta$ are not rate constants of single flows but mixtures of all three. The rate constants give their sum and their product, which is enough to find both.

On a semi-log plot it shows a fast **distribution phase** ($\alpha$) and a slow **terminal phase** ($\beta$). The terminal half-life $\ln 2/\beta$ is longer than $\ln 2/k_{10}$, because drug stored in tissues returns slowly to the plasma.

![[two-compartment-pk-biexponential.svg]]

### Why linear compartment models give decaying exponentials

For any linear compartmental system $\dot{\mathbf x} = K\mathbf x$, the off-diagonal entries are the rate constants $k_{ij} \ge 0$ and each diagonal entry is minus the total outflow of its compartment, so every column of $K$ sums to minus the loss to the outside, $\le 0$. By the Gershgorin circle theorem applied to columns, every eigenvalue lies in a disk centred at $K_{jj} \le 0$ with radius $\sum_{i \ne j}K_{ij} \le |K_{jj}|$: eigenvalues have non-positive real parts. Compartment models without inputs therefore never grow; with a loss from every connected group, all eigenvalues have negative real parts and everything decays to zero.

### Repeated doses

Giving dose $D$ every $\tau$ hours in a one-compartment model superposes the decays: just after the $n$-th dose, $C = \frac{D}{V}(1 + e^{-k\tau} + \dots + e^{-(n-1)k\tau})$, a geometric series. At steady state the peak and trough are multiplied by the **accumulation factor** $1/(1 - e^{-k\tau})$ relative to a single dose: 2 when $\tau$ equals the half-life (Exercise 6).[^pk]

### When the model is no longer linear

Saturable elimination, $F_{01} = V_{\max}C/(K_m + C)$ ([[Michaelis-Menten Kinetics]]), makes the half-life grow with the dose and AUC rise more than proportionally; the infection term of the SIR model is bilinear. Linear results (superposition, half-lives independent of dose, sums of exponentials) do not carry over, and models are solved numerically. Compartments with fast exchange can be merged, and fast compartments eliminated, by the [[Quasi-Steady-State Approximation]].

## Mathematical representation

- **Mass balance**: $\dot x_i = u_i + \sum_{j\ne i}k_{ij}x_j - \big(k_{0i} + \sum_{j \ne i}k_{ji}\big)x_i$; in matrix form $\dot{\mathbf x} = K\mathbf x + \mathbf u$.
- **Solution without input**: $\mathbf x(t) = \sum_j c_j\mathbf v_je^{\lambda_jt}$ with $K\mathbf v_j = \lambda_j\mathbf v_j$ and $\mathbf c$ from $\mathbf x(0)$; real eigenvalues for the two-compartment model since $(k_{10} + k_{12} + k_{21})^2 - 4k_{10}k_{21} \ge (k_{10} - k_{21})^2 \ge 0$.
- **One compartment**: $C = (D/V)e^{-kt}$, $k = CL/V$, $t_{1/2} = \ln 2\,V/CL$, $\mathrm{AUC} = D/CL$; infusion $C_{ss} = R/CL$; oral $C(t) = \frac{FDk_a}{V(k_a - k)}(e^{-kt} - e^{-k_at})$, $\mathrm{AUC} = FD/CL$.
- **Two compartments**: $C = Ae^{-\alpha t} + Be^{-\beta t}$ with $A = \frac{D}{V_1}\frac{\alpha - k_{21}}{\alpha - \beta}$, $B = \frac{D}{V_1}\frac{k_{21} - \beta}{\alpha - \beta}$, $A + B = D/V_1$.
- **SIR**: $\dot S = -\beta SI/N$, $\dot I = \beta SI/N - \gamma I$, $\dot R = \gamma I$, $S + I + R = N$.

## Computational representation

```python
import math
from statistics import linear_regression
import numpy as np

# 1. One-compartment model, IV bolus of 500 mg: invented plasma concentrations (mg/L)
DOSE = 500.0
t = [1, 2, 4, 6, 8, 12]
conc = [10.6, 8.9, 6.2, 4.5, 3.1, 1.6]
slope, intercept = linear_regression(t, [math.log(c) for c in conc])
k, c0 = -slope, math.exp(intercept)
V = DOSE / c0
CL = k * V
print(f"k = {k:.3f}/h, half-life = {math.log(2) / k:.2f} h, C0 = {c0:.2f} mg/L, "
      f"V = {V:.1f} L, CL = {CL:.2f} L/h, AUC = {DOSE / CL:.1f} mg*h/L")

# 2. Two-compartment model: dA/dt = M A, A = (central, peripheral) amounts, invented constants
k10, k12, k21, V1 = 0.2, 0.5, 0.3, 10.0
M = np.array([[-(k10 + k12), k21],
              [k12, -k21]])
lam, vecs = np.linalg.eig(M)
lam, vecs = lam.real, vecs.real                          # real here: see the Mathematical representation
BOLUS = 100.0                                            # mg, into the central compartment
coef = np.linalg.solve(vecs, np.array([BOLUS, 0.0]))


def amounts(time):
    """Exact solution A(t) = sum_j c_j v_j exp(lambda_j t)."""
    return (vecs * coef) @ np.exp(lam * time)


fast, slow = np.argsort(lam)                             # most negative eigenvalue = fast phase
alpha, beta = -lam[fast], -lam[slow]
plasma = vecs[0] * coef / V1                             # C(t) = sum_j plasma_j exp(lambda_j t)
A_, B_ = plasma[fast], plasma[slow]
print(f"alpha = {alpha:.4f}/h, beta = {beta:.4f}/h, C(t) = {A_:.3f} exp(-alpha t) + {B_:.3f} exp(-beta t)")
for time in (0, 1, 6, 24):
    a1, a2 = amounts(time)
    print(f"t = {time:>2} h: central {a1:6.2f} mg, peripheral {a2:6.2f} mg, eliminated {BOLUS - a1 - a2:6.2f} mg")
```

```text
k = 0.172/h, half-life = 4.03 h, C0 = 12.51 mg/L, V = 40.0 L, CL = 6.88 L/h, AUC = 72.7 mg*h/L
alpha = 0.9359/h, beta = 0.0641/h, C(t) = 7.294 exp(-alpha t) + 2.706 exp(-beta t)
t =  0 h: central 100.00 mg, peripheral   0.00 mg, eliminated   0.00 mg
t =  1 h: central  53.99 mg, peripheral  31.30 mg, eliminated  14.72 mg
t =  6 h: central  18.68 mg, peripheral  38.83 mg, eliminated  42.49 mg
t = 24 h: central   5.81 mg, peripheral  12.31 mg, eliminated  81.88 mg
```

The eigen-decomposition gives the exact solution of any linear compartmental model; `scipy.linalg.expm(M * t)` gives the same result as a matrix exponential, and nonlinear models need a numerical ODE solver. The mass-balance check (central + peripheral + eliminated = dose) holds at every time. After 6 h, most of the drug remaining in the body is in the peripheral compartment, which then feeds the slow terminal phase.

## Worked example

> [!example] One-compartment analysis of an intravenous dose (invented data)
> A 500 mg dose is injected; plasma concentrations at 1, 2, 4, 6, 8, 12 h are 10.6, 8.9, 6.2, 4.5, 3.1, 1.6 mg/L.
> 1. **Check the model**: $\ln C$ against $t$ is close to a straight line, so one compartment with first-order elimination is adequate over this window.
> 2. **Fit**: slope $-0.172$ h⁻¹, so $k = 0.172$ h⁻¹ and $t_{1/2} = 0.693/0.172 = 4.03$ h; intercept $C_0 = 12.5$ mg/L.
> 3. **Volume**: $V = D/C_0 = 500/12.5 = 40$ L, more than plasma volume: the drug distributes into tissues.
> 4. **Clearance and exposure**: $CL = kV = 6.88$ L/h; $\mathrm{AUC} = D/CL = 72.7$ mg·h/L.
> 5. **Dosing**: to maintain 5 mg/L by infusion, $R = CL \times C_{ss} = 34$ mg/h; about $3.3$ half-lives (13 h) are needed to reach 90 % of it.

## Common misconceptions

> [!warning] "A compartment is an organ"
> A compartment is a pool that behaves kinetically as one, possibly spread over several tissues; the volume of distribution is a proportionality constant, not an anatomical volume.[^pk] The 40 L of the worked example is not a place in the body.

> [!warning] "A higher infusion rate reaches steady state faster"
> The approach to steady state, $1 - e^{-kt}$, depends only on the elimination rate constant. A higher rate reaches a **higher** level in the same time; a loading dose, not a faster infusion, shortens the wait.[^pk]

> [!warning] "Half-life measures how well the body clears a drug"
> $t_{1/2} = \ln 2\,V/CL$ mixes clearance and distribution. Two drugs with equal clearance can have very different half-lives, and a change in volume (for example in fluid retention) changes the half-life without any change in elimination capacity.[^pk]

> [!warning] "Mass balance means the total is conserved"
> Only in a closed system. The SIR population is constant; a drug in the body is not, because elimination is a flow to the outside. Writing the outside as an extra compartment ("eliminated") restores a conserved total and is a useful check.

## Exercises

> [!question] Exercise 1 (L2)
> A drug has $V = 70$ L and $CL = 7$ L/h. Compute $k$, the half-life, the AUC after a 350 mg intravenous dose, and the infusion rate that maintains 2 mg/L.

> [!success]- Solution
> $k = 7/70 = 0.1$ h⁻¹, $t_{1/2} = 6.9$ h, $\mathrm{AUC} = 350/7 = 50$ mg·h/L, $R = 7 \times 2 = 14$ mg/h.

> [!question] Exercise 2 (L2)
> How many half-lives does an infusion need to reach 90 % and 99 % of steady state? A genotype halves the drug's clearance without changing its volume: what happens to the steady-state level and to the time needed to reach it?

> [!success]- Solution
> $1 - 2^{-n} = 0.9$ gives $n = \log_2 10 = 3.32$; for 99 %, $n = \log_2 100 = 6.64$. Halving $CL$ doubles $C_{ss} = R/CL$ and doubles the half-life ($t_{1/2} = \ln 2\,V/CL$), so steady state is twice as high and takes twice as long to reach: a delayed toxicity that a dose adjustment by genotype avoids.

> [!question] Exercise 3 (L2)
> Write the mass-balance equations for a three-compartment chain: an mRNA pool $m$ produced at constant rate $s$ in the nucleus, exported at rate $e\,m$ to a cytoplasmic pool $c$, which is degraded at rate $\delta c$. Find the steady state and check the balance.

> [!success]- Solution
> $\dot m = s - em$, $\dot c = em - \delta c$. Steady state: $m^* = s/e$, $c^* = em^*/\delta = s/\delta$. Check: at steady state the input $s$ equals the only loss to the outside, $\delta c^* = s$. The cytoplasmic level depends on production and degradation, not on the export rate, which only sets the nuclear pool.

> [!question] Exercise 4 (L3)
> For the oral one-compartment model, derive $t_{\max} = \ln(k_a/k)/(k_a - k)$, compute it for $k_a = 1$ h⁻¹ and $k = 0.2$ h⁻¹, and show that $\mathrm{AUC} = FD/CL$.

> [!success]- Solution
> $dC/dt \propto -ke^{-kt} + k_ae^{-k_at} = 0$ gives $e^{(k_a - k)t} = k_a/k$, so $t_{\max} = \ln(k_a/k)/(k_a - k) = \ln 5/0.8 = 2.01$ h. $\int_0^\infty (e^{-kt} - e^{-k_at})dt = 1/k - 1/k_a = (k_a - k)/(kk_a)$, so $\mathrm{AUC} = \frac{FDk_a}{V(k_a - k)}\cdot\frac{k_a - k}{kk_a} = \frac{FD}{Vk} = \frac{FD}{CL}$: exposure does not depend on the absorption rate.

> [!question] Exercise 5 (L3, Python)
> From the biexponential parameters $A, \alpha, B, \beta$ alone, recover $k_{21}$, $k_{10}$, $k_{12}$ and $V_1$. Derive the formulas, then check them on the output of the Computational representation.

> [!success]- Solution
> At $t = 0$, $A + B = D/V_1$. The initial slope is $-(A\alpha + B\beta) = -(k_{10} + k_{12})D/V_1$. Using $\alpha + \beta = k_{10} + k_{12} + k_{21}$: $k_{21} = \alpha + \beta - (A\alpha + B\beta)/(A + B) = (A\beta + B\alpha)/(A + B)$. Then $k_{10} = \alpha\beta/k_{21}$ and $k_{12} = \alpha + \beta - k_{21} - k_{10}$.
> ```python
> k21_hat = (A_ * beta + B_ * alpha) / (A_ + B_)
> k10_hat = alpha * beta / k21_hat
> k12_hat = alpha + beta - k21_hat - k10_hat
> print(f"recovered: k21 = {k21_hat:.3f}, k10 = {k10_hat:.3f}, k12 = {k12_hat:.3f}, V1 = {BOLUS / (A_ + B_):.1f} L")
> # recovered: k21 = 0.300, k10 = 0.200, k12 = 0.500, V1 = 10.0 L
> ```
> Four curve parameters determine four model parameters: the model is structurally identifiable from plasma data after a bolus ([[Parameter Identifiability]]). In practice, noisy early samples make $A$ and $\alpha$ uncertain, and with them $k_{12}$.

> [!question] Exercise 6 (L3)
> A drug with half-life 4 h ($k = 0.173$ h⁻¹) is given every $\tau$ hours. Derive the accumulation factor and evaluate it for $\tau$ = 4, 8 and 12 h.

> [!success]- Solution
> Just after the $n$-th dose, $C = \frac DV\sum_{m=0}^{n-1}e^{-mk\tau} = \frac DV\frac{1 - e^{-nk\tau}}{1 - e^{-k\tau}} \to \frac DV\frac{1}{1 - e^{-k\tau}}$. Factor $1/(1 - e^{-k\tau})$: 2.00 at $\tau = 4$ h (one half-life), 1.33 at 8 h, 1.14 at 12 h. Frequent dosing relative to the half-life accumulates drug; the average steady-state concentration, $D/(CL\,\tau)$, depends only on the dosing rate $D/\tau$.

## Mastery checklist

- [ ] 1 Recognized: I can draw compartments and flows and write one mass-balance equation per compartment.
- [ ] 2 Understood: I can define volume of distribution, clearance, half-life and AUC, and explain steady state, bioavailability and the SIR compartments.
- [ ] 3 Practiced: I can fit a one-compartment model on a semi-log scale, solve linear compartment systems with eigenvalues in Python, and recover two-compartment constants.
- [ ] 4 Applied: I analyzed real concentration-time or epidemic data with a compartmental model and justified the number of compartments.
- [ ] 5 Explained: I can teach why linear compartment models give sums of decaying exponentials, why half-life mixes clearance and distribution, and when nonlinear flows break these results.

## References

[^pk]: [[Rowland and Tozer's Clinical Pharmacokinetics and Pharmacodynamics (Derendorf)]], 5th ed. (2019): clearance, volume of distribution, half-life and AUC after an intravenous dose; constant-rate infusion and steady state; extravascular absorption and bioavailability; multiple dosing and accumulation; multiexponential distribution kinetics. Chapter numbers not verified.
[^kermack]: [[Kermack 1927 - A Contribution to the Mathematical Theory of Epidemics]], *Proceedings of the Royal Society A* 115:700-721 (infected individuals introduced into a community of susceptible ones; foundation of compartmental epidemic models).
[^strogatz]: [[Nonlinear Dynamics and Chaos (Strogatz)]], 3rd ed. (2024), biological examples (the updated SIR epidemic model).
[^murray]: [[Mathematical Biology (Murray)]], 3rd ed. (2002), Volume I, epidemic models.
[^relling]: [[Relling 2011 - Clinical Pharmacogenetics Implementation Consortium]], *Clinical Pharmacology and Therapeutics* 89(3):464-467 (guidelines that translate a known genotype into prescribing actions).
