---
aliases:
  - Hill Input Function
  - Hill Activation Function
  - Hill Repression Function
  - Sigmoid Emax Model
  - Four-Parameter Logistic Curve
  - Fonction de Hill
tags:
  - type/concept
  - domain/mathematics
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Cooperativity]]"
  - "[[Ligand Binding]]"
  - "[[Gene Regulation]]"
  - "[[Transcription Factor]]"
  - "[[Logarithm]]"
  - "[[Ordinary Differential Equation]]"
related:
  - "[[Two-State Model]]"
  - "[[Ising Model]]"
  - "[[Gene Regulatory Network]]"
  - "[[Feedback Loop]]"
  - "[[Bistability]]"
  - "[[Network Motif]]"
  - "[[Boolean Network]]"
  - "[[Operon]]"
  - "[[Michaelis-Menten Kinetics]]"
  - "[[Power Law]]"
  - "[[Logistic Growth]]"
  - "[[Logistic Regression]]"
  - "[[Nonlinear Least Squares]]"
  - "[[Fixed Point]]"
  - "[[Bifurcation]]"
  - "[[Compartmental Model]]"
projects: []
sources:
  - "[[MIT 8.591J - Systems Biology]]"
  - "[[Physical Biology of the Cell (Phillips)]]"
  - "[[Ozbudak 2004 - Multistability in the Lactose Utilization Network of Escherichia coli]]"
  - "[[Rowland and Tozer's Clinical Pharmacokinetics and Pharmacodynamics (Derendorf)]]"
---

# Hill Function

> [!abstract]
> The Hill function $x^n/(K^n + x^n)$ is the standard model of a switch-like response: it is half-maximal at the threshold $K$, its steepness is set by the Hill coefficient $n$, it becomes an on/off step as $n$ grows, and in gene-circuit models it is the input function through which a transcription factor controls a gene, steep enough with $n > 1$ to make a self-activating gene bistable.

## Definition

For an input $x \ge 0$ (a regulator concentration, a dose), the **activating Hill function** and the **repressing Hill function** are

$$f_{\text{act}}(x) = \frac{x^n}{K^n + x^n}, \qquad f_{\text{rep}}(x) = \frac{K^n}{K^n + x^n} = 1 - f_{\text{act}}(x),$$

where $K > 0$ is the input giving half-maximal response (threshold) and $n > 0$ the **Hill coefficient**, which sets the steepness. Systems biology writes the production rate of a gene regulated by $x$ as $\beta f(x)$, its **input function**, with maximal rate $\beta$, often plus a basal (leaky) rate $\beta_0$.[^8591] The same function, with the Hill equation of binding, describes cooperative ligand binding ([[Cooperativity]]), and in pharmacology the concentration-response (sigmoid $E_{\max}$) model.[^pk]

> [!tip] In plain words
> The input $x$ is compared with the threshold $K$; the larger $n$ is, the more the answer looks like an on/off switch. At twice the threshold, the activator gives 67 % of the maximum with $n = 1$, and 94 % with $n = 4$. The repressor mirrors it.

## Why it matters

- **The language of gene-circuit models.** Every node of an ODE model of a [[Gene Regulatory Network]] needs an input function; Hill functions are the default because they capture threshold and steepness with two interpretable parameters.[^8591] They are fitted to reporter measurements of promoter activity against regulator levels ([[Gene Regulation]], [[Transcription Factor]]).
- **Switches and memory.** A steep input function in a positive [[Feedback Loop]] creates two stable expression states, a cellular memory; the lactose network of *E. coli* is the classic bistable example ([[Bistability]], [[Operon]]).[^ozbudak][^8591]
- **Dose-response curves.** Drug titrations, inducer series and signaling assays are summarized by fitting a Hill curve: $EC_{50}$, Hill slope, baseline and maximum.[^pk] Knowing what the fit can and cannot determine is a daily data-analysis skill (Exercise 6).
- **From graded to digital.** As $n \to \infty$ the Hill function becomes a step, the approximation behind logical models of regulation ([[Boolean Network]]).

## Core (L2)

![[hill-function-switch-and-bistability.svg]]

### Shape and parameters

- **Threshold.** $f(K) = 1/2$ for every $n$: $K$ is where the response is half-maximal (figure, left).
- **Steepness.** For $n = 1$ the curve is a hyperbola, the Michaelis-Menten form ([[Michaelis-Menten Kinetics]]); for $n > 1$ it is sigmoidal on a linear axis. Between $K/2$ and $2K$ the output rises 2-fold for $n = 1$, 4-fold for $n = 2$ and 16-fold for $n = 4$ (Computational representation). The input range for 10 % to 90 % response is $81^{1/n}$ (derived in [[Cooperativity]]).
- **A logistic in log-input.** With $u = \ln x$, $f = 1/(1 + e^{-n(u - \ln K)})$: the logistic function of [[Logistic Growth]] and [[Logistic Regression]], with slope $n$. This is why dose-response curves are plotted against $\log x$, where they are symmetric around $K$.
- **Step limit.** As $n \to \infty$, $f \to 0$ for $x < K$ and $1$ for $x > K$: "the gene is ON when the regulator exceeds $K$".

### Sensitivity: how strongly output follows input

The **logarithmic sensitivity** (response coefficient) measures the percentage change of output per percentage change of input:

$$S(x) = \frac{d\ln f}{d\ln x} = n\,(1 - f(x)) \quad\text{(activator)}, \qquad -n\,f_{\text{act}}(x) \quad\text{(repressor)}.$$

> [!tip] In plain words
> If the input rises by 1 %, the output rises by about $S$ %. An activator with $n = 4$, at a quarter of its maximum, has $S = 3$: 1 % more input gives about 3 % more output. For a repressor $S$ is negative: the output falls.

At low input $S \approx n$: the activator works as a [[Power Law]], $f \approx (x/K)^n$, so doubling a scarce regulator multiplies output by $2^n$. At the threshold $S = n/2$; well above it, $S \to 0$ (saturation). A response with $S > 1$ amplifies relative changes and is called **ultrasensitive**; Hill coefficients above 1 are one source of it.

### The steady state of a regulated gene

A gene whose product $y$ is made at rate $\beta f(x)$ and removed at rate $\alpha y$ (degradation and dilution, a one-compartment balance, [[Compartmental Model]]) follows $\dot y = \beta f(x) - \alpha y$. At constant input,[^8591]

$$y^* = \frac{\beta}{\alpha}f(x),$$

so the steady-state level **inherits the shape of the input function**, scaled by $\beta/\alpha$, and is reached with the response time $\ln 2/\alpha$, independent of $x$. With leakiness, $y^* = (\beta_0 + \beta f(x))/\alpha$, and the dynamic range of the promoter is $(\beta_0 + \beta)/\beta_0$.

> [!tip] In plain words
> The level stops changing when as much is removed as is made, which happens at the production rate divided by the removal rate. Making 10 units per hour and removing 0.2 of the stock per hour leads to a level of 50.

## Advanced (L3)

### Where the Hill form comes from

- **Concerted binding.** If $n$ regulator molecules bind a promoter all at once, $P + nX \rightleftharpoons PX_n$ with dissociation constant $K^n$, the bound fraction is $x^n/(K^n + x^n)$ exactly ([[Two-State Model]]: the promoter is either empty or fully bound). A regulator that binds as a dimer or tetramer, or several sites that bind cooperatively, approach this limit; partial cooperativity gives an effective $n$ smaller than the number of molecules involved ([[Cooperativity]]).[^8591]
- **Statistical-mechanical (thermodynamic) models.** Physical models of transcription compute the probability that RNA polymerase is bound at a promoter from the Boltzmann weights of all promoter states (empty, polymerase bound, regulator bound, both), given concentrations and binding energies.[^pboc] With one regulator site they give a hyperbolic input function; cooperative interactions between bound molecules, as in an [[Ising Model]], steepen it.
- **An effective description.** In cells the measured input function also reflects nonspecific binding, competition between factors, and upstream signaling. A fitted $n$ and $K$ summarize the response, not the molecular count or the dissociation constant.

### Two inputs: logic gates

If two regulators bind independent sites with occupancies $f_1(x_1)$ and $f_2(x_2)$, then the probability that both are bound is $f_1 f_2$ (an **AND** gate) and that at least one is bound is $f_1 + f_2 - f_1 f_2$ (an **OR** gate). Which one applies depends on whether transcription needs both factors or either; with steep $f_i$ these approach the Boolean functions of a logical model ([[Boolean Network]], [[Network Motif]]).

### Positive feedback: when steepness creates memory

A gene that activates itself, in units where $K = 1$ and $\beta = 1$:

$$\dot x = s + \frac{x^n}{1 + x^n} - \alpha x,$$

with basal rate $s$ and removal rate $\alpha$. Steady states are the intersections of the production curve with the line $\alpha x$ (figure, right):

- **$n = 1$**: production is concave, so production minus $\alpha x$ is concave and, with $g(0) = s > 0$, crosses zero exactly once for $x > 0$: one steady state, **no switch**, whatever the parameters.
- **$n \ge 2$**: the S-shaped production curve can cross the line three times, two stable states (low and high expression) separated by an unstable one, for a window of $\alpha$ (0.436 to 0.552 when $s = 0.05$, $n = 2$). Outside the window one state remains ([[Bifurcation]], [[Fixed Point]]).

> [!tip] In plain words
> A constant trickle $s$, a self-boost that switches on as $x$ grows, and a removal proportional to $x$. With a sharp boost ($n \ge 2$) and a removal neither too strong nor too weak, the same gene can stay low or high, depending on where it starts.

Inside the bistable window the state depends on history: **hysteresis**. Raising the basal rate switches the gene on at one threshold; lowering it switches it off at a lower one (Exercise 5). Ozbudak and colleagues observed this in the lactose network of *E. coli*: LacY imports the inducer TMG, which induces more LacY, a positive feedback that makes single cells bistable, with a hysteretic response to inducer and glucose that could be converted into a graded one.[^ozbudak] Feedback and bistability are the subject of a dedicated lecture of the MIT systems biology course.[^8591]

## Mathematical representation

- **Definitions**: $f_{\text{act}} = x^n/(K^n + x^n)$, $f_{\text{rep}} = 1 - f_{\text{act}}$; production $\beta_0 + \beta f(x)$.
- **Log-input form**: $f_{\text{act}} = \sigma(n(\ln x - \ln K))$ with $\sigma(z) = 1/(1 + e^{-z})$; inverse: the input giving response $y \in (0, 1)$ is $x_y = K\,(y/(1 - y))^{1/n}$, so $x_{0.9}/x_{0.1} = 81^{1/n}$.
- **Derivatives**: $f' = \dfrac{nK^nx^{n-1}}{(K^n + x^n)^2}$, $f'(K) = n/(4K)$; for $n > 1$ the slope is maximal at $x_m = K\left(\frac{n-1}{n+1}\right)^{1/n}$ (Exercise 4).
- **Sensitivity**: $d\ln f_{\text{act}}/d\ln x = n(1 - f_{\text{act}})$; $d\ln f_{\text{rep}}/d\ln x = -nf_{\text{act}}$.
- **Regulated gene**: $\dot y = \beta_0 + \beta f(x) - \alpha y$, $y^* = (\beta_0 + \beta f(x))/\alpha$.
- **Four-parameter dose-response**: $R(d) = R_{\min} + \dfrac{R_{\max} - R_{\min}}{1 + (EC_{50}/d)^{n}}$.

## Computational representation

```python
import math
import numpy as np
from scipy.optimize import curve_fit


def hill_act(x, K, n):
    """Activating Hill function x^n / (K^n + x^n)."""
    return x ** n / (K ** n + x ** n)


def hill_rep(x, K, n):
    """Repressing Hill function K^n / (K^n + x^n) = 1 - hill_act."""
    return 1.0 - hill_act(x, K, n)


def log_sensitivity(f, x, h=1e-6):
    """d ln f / d ln x by central difference: % change of output per % change of input."""
    return (math.log(f(x * (1 + h))) - math.log(f(x * (1 - h)))) / (math.log(1 + h) - math.log(1 - h))


for n in (1, 2, 4):
    f = lambda x, n=n: hill_act(x, 1.0, n)
    print(f"n = {n}: f(K/2) = {f(0.5):.3f}, f(K) = {f(1.0):.3f}, f(2K) = {f(2.0):.3f}, "
          f"fold change K/2 -> 2K = {f(2.0) / f(0.5):5.2f}, sensitivity at K/10, K, 10K = "
          f"{log_sensitivity(f, 0.1):.2f}, {log_sensitivity(f, 1.0):.2f}, {log_sensitivity(f, 10.0):.2f}")


# Steady states of a self-activating gene: dx/dt = s + x^n/(1 + x^n) - alpha x (units of K and beta)
def steady_states(s, alpha, n, grid=np.linspace(1e-7, 5, 50001)):
    g = s + hill_act(grid, 1.0, n) - alpha * grid
    idx = np.where(g[:-1] * g[1:] < 0)[0]                  # sign changes of the net rate
    return [round(float(grid[i]), 3) for i in idx]


for n in (1, 2):
    counts = {alpha: len(steady_states(0.05, alpha, n)) for alpha in (0.3, 0.45, 0.5, 0.6, 0.8)}
    print(f"n = {n}: number of steady states by degradation rate alpha {counts}")
print("alpha = 0.45, n = 2:", steady_states(0.05, 0.45, 2))
window = [a / 1000 for a in range(300, 700) if len(steady_states(0.05, a / 1000, 2)) == 3]
print(f"bistable for alpha in [{window[0]}, {window[-1]}]")
```

```text
n = 1: f(K/2) = 0.333, f(K) = 0.500, f(2K) = 0.667, fold change K/2 -> 2K =  2.00, sensitivity at K/10, K, 10K = 0.91, 0.50, 0.09
n = 2: f(K/2) = 0.200, f(K) = 0.500, f(2K) = 0.800, fold change K/2 -> 2K =  4.00, sensitivity at K/10, K, 10K = 1.98, 1.00, 0.02
n = 4: f(K/2) = 0.059, f(K) = 0.500, f(2K) = 0.941, fold change K/2 -> 2K = 16.00, sensitivity at K/10, K, 10K = 4.00, 2.00, 0.00
n = 1: number of steady states by degradation rate alpha {0.3: 1, 0.45: 1, 0.5: 1, 0.6: 1, 0.8: 1}
n = 2: number of steady states by degradation rate alpha {0.3: 1, 0.45: 3, 0.5: 3, 0.6: 1, 0.8: 1}
alpha = 0.45, n = 2: [0.184, 0.333, 1.816]
bistable for alpha in [0.436, 0.552]
```

The sensitivities match $n(1 - f)$: $n$ at low input, $n/2$ at $K$, near 0 at saturation. Steady states are found as sign changes of the net rate on a fine grid; the middle one of three is unstable (the net rate goes from negative to positive across it). In models, write Hill functions as $1/(1 + (K/x)^n)$ for large $n$ or large $x$, to avoid overflow of $x^n$.

## Worked example

> [!example] Expression of a target gene from its activator's level (invented parameters)
> An activator with $K = 50$ nM and $n = 2$ drives a gene with $\beta = 10$ nM/min; the product is removed at $\alpha = 0.1$ min⁻¹.
> 1. **Ceiling**: $\beta/\alpha = 100$ nM, reached only at saturating activator.
> 2. **Steady states**: at $x = 20$ nM, $f = 400/(2500 + 400) = 0.138$, $y^* = 13.8$ nM; at $x = 50$ nM, $y^* = 50$ nM; at $x = 100$ nM, $f = 0.8$, $y^* = 80$ nM.
> 3. **Amplification**: from 20 to 50 nM (2.5-fold) the output rises 3.6-fold; from 50 to 100 nM (2-fold) only 1.6-fold. Below $K$ the gene amplifies relative changes ($S$ close to 2), above $K$ it buffers them ($S \to 0$).
> 4. **Timing**: whatever the input, the new steady state is approached with half-time $\ln 2/0.1 = 6.9$ min, set by removal, not by regulation.

## Common misconceptions

> [!warning] "$K$ is the dissociation constant of the transcription factor"
> For concerted binding, $K^n$ is the overall dissociation constant, so $K$ is a geometric mean of stepwise constants. In vivo, the fitted threshold also absorbs nonspecific binding, competition and modifications of the factor; it is an effective parameter of the input function.

> [!warning] "Positive feedback always makes a switch"
> With a hyperbolic input ($n = 1$) a self-activating gene has exactly one steady state (Advanced). Bistability needs a sufficiently steep input function and parameters inside a window: on the invented model it exists only for removal rates between 0.436 and 0.552.

> [!warning] "The fitted Hill coefficient is a robust property of the data"
> It is determined only by measurements across the transition. On invented data, a fit on all doses gives $n = 1.96 \pm 0.17$; the same fit on doses above $EC_{50}$ gives $n = 1.71 \pm 189$ and an absurd baseline (Exercise 6).

## Exercises

> [!question] Exercise 1 (L2)
> For $n = 1$ and $n = 4$, compute $f_{\text{act}}$ at $K/2$ and $2K$, and the input range (as a fold change) that takes the response from 10 % to 90 %.

> [!success]- Solution
> $n = 1$: 0.333 and 0.667; range $81$-fold. $n = 4$: $1/17 = 0.059$ and $16/17 = 0.941$; range $81^{1/4} = 3$-fold. A fourfold change of input around $K$ moves an $n = 4$ switch from almost off to almost on.

> [!question] Exercise 2 (L2)
> Derive the logarithmic sensitivity $d\ln f/d\ln x$ of the activating and the repressing Hill functions. At what response level is the activator's sensitivity equal to 1 when $n = 2$?

> [!success]- Solution
> $\ln f_{\text{act}} = n\ln x - \ln(K^n + x^n)$, so $\frac{d\ln f}{d\ln x} = n - \frac{nx^n}{K^n + x^n} = n(1 - f_{\text{act}})$. $\ln f_{\text{rep}} = n\ln K - \ln(K^n + x^n)$ gives $-nf_{\text{act}}$. For $n = 2$, $2(1 - f) = 1$ at $f = 0.5$, i.e. at $x = K$: below $K$ the gene amplifies relative changes, above it attenuates them.

> [!question] Exercise 3 (L2)
> A repressor ($K = 50$ nM, $n = 2$) controls a gene with $\beta = 10$ nM/min and $\alpha = 0.1$ min⁻¹, no leak. Compute the steady-state product at repressor levels 0, 50 and 150 nM, and the fold repression at 150 nM.

> [!success]- Solution
> $y^* = 100\,K^2/(K^2 + x^2)$: 100 nM, 50 nM and $100 \times 2500/25000 = 10$ nM. Fold repression 10. With $n = 1$ the same 150 nM would give only $100 \times 50/200 = 25$ nM, a fourfold repression.

> [!question] Exercise 4 (L3)
> Show that for $n > 1$ the slope of $f_{\text{act}}$ is maximal at $x_m = K((n - 1)/(n + 1))^{1/n}$, and compute $x_m$ and the maximal slope for $n = 2$, $K = 1$. Why is there no inflection for $n \le 1$?

> [!success]- Solution
> With $K = 1$, $f' = nx^{n-1}/(1 + x^n)^2$ and $\frac{d}{dx}\ln f' = \frac{n-1}{x} - \frac{2nx^{n-1}}{1 + x^n} = 0$ gives $(n - 1)(1 + x^n) = 2nx^n$, so $x^n = (n - 1)/(n + 1)$. For $n = 2$: $x_m = 1/\sqrt3 = 0.577$, slope $2x_m/(1 + x_m^2)^2 = 0.650$, larger than $f'(K) = n/4 = 0.5$. For $n \le 1$ the equation has no positive solution: the slope is largest at $x = 0$ (for $n = 1$, $f' = 1/(1+x)^2$) and the curve is concave, a hyperbola.

> [!question] Exercise 5 (L3, Python)
> For the self-activating gene with $n = 2$ and $\alpha = 0.52$, slowly raise the basal rate $s$ from 0 to 0.15 and then lower it back, letting the system relax at each step from the previous state. Find the switching thresholds in both directions, using `hill_act` and `steady_states` above.

> [!success]- Solution
> ```python
> def relax(x, s, alpha=0.52, n=2, dt=0.05, steps=4000):
>     for _ in range(steps):
>         x += dt * (s + hill_act(x, 1.0, n) - alpha * x)
>     return x
>
> x, up, down = 0.0, [], []
> levels = [round(0.005 * i, 3) for i in range(31)]          # s from 0 to 0.15
> for s_ in levels:
>     x = relax(x, s_); up.append(x)
> for s_ in reversed(levels):
>     x = relax(x, s_); down.append(x)
> down.reverse()
> on = next(s_ for s_, v in zip(levels, up) if v > 1)
> off = next(s_ for s_, v in zip(levels, down) if v > 1)
> print(f"switches on at s = {on} when s rises; stays on down to s = {off} when s falls")
> print("s = 0.05: up branch", round(up[10], 3), " down branch", round(down[10], 3), " steady states", steady_states(0.05, 0.52, 2))
> # switches on at s = 0.075 when s rises; stays on down to s = 0.02 when s falls
> # s = 0.05: up branch 0.126  down branch 1.314  steady states [0.126, 0.579, 1.314]
> ```
> Between $s = 0.02$ and $0.075$ the same input gives two outcomes depending on history: at $s = 0.05$ a cell coming from low expression sits at 0.126, one coming from high expression at 1.314, and 0.579 is the unstable threshold between them. This is the hysteresis measured in the lactose network.[^ozbudak]

> [!question] Exercise 6 (L3, Python)
> Fit the four-parameter dose-response model to invented triplicate data (9 doses from 0.01 to 100 µM; true $EC_{50} = 1.5$ µM, $n = 2.2$), first on all doses, then only on doses $\ge 3$ µM. Compare the estimates and their standard errors.

> [!success]- Solution
> ```python
> def hill4(dose, bottom, top, log_ec50, n):
>     return bottom + (top - bottom) / (1 + (10 ** log_ec50 / dose) ** n)
>
> rng = np.random.default_rng(2)
> dose = np.repeat(10 ** np.linspace(-2, 2, 9), 3)                       # micromolar
> resp = hill4(dose, 0.05, 1.0, math.log10(1.5), 2.2) * np.exp(rng.normal(0, 0.05, dose.size)) \
>     + rng.normal(0, 0.02, dose.size)
> for label, keep in (("all doses", dose > 0), ("doses >= 3 uM only", dose >= 3)):
>     p, cov = curve_fit(hill4, dose[keep], resp[keep], p0=(0, 1, 0, 1), maxfev=20000)
>     se = np.sqrt(np.diag(cov))
>     print(f"{label}: EC50 = {10 ** p[2]:.2f} uM, n = {p[3]:.2f} +/- {se[3]:.3g}, "
>           f"bottom = {p[0]:.3g} +/- {se[0]:.3g}, top = {p[1]:.3f}")
> # all doses: EC50 = 1.57 uM, n = 1.96 +/- 0.174, bottom = 0.0439 +/- 0.0134, top = 1.026
> # doses >= 3 uM only: EC50 = 0.06 uM, n = 1.71 +/- 189, bottom = -173 +/- 3.67e+07, top = 1.027
> ```
> With the full range, $EC_{50}$ and $n$ are recovered within noise (fitting $\log EC_{50}$ keeps the search on a sensible scale). Without the lower half of the curve, baseline, threshold and steepness trade off against each other and the fit converges to meaningless values with enormous standard errors: the parameters are not identifiable from those doses ([[Nonlinear Least Squares]]). Design dose series that span the whole transition, on a log scale.

## Mastery checklist

- [ ] 1 Recognized: I can write activating and repressing Hill functions and say what $K$ and $n$ control.
- [ ] 2 Understood: I can explain the step limit, the logistic form in $\ln x$, the logarithmic sensitivity $n(1 - f)$, and why a regulated gene's steady state inherits its input function.
- [ ] 3 Practiced: I can derive the Hill form from concerted binding, find steady states of feedback circuits, and fit dose-response curves in Python.
- [ ] 4 Applied: I fitted input functions or dose-response data from real reporter or drug assays and reported which parameters the data determine.
- [ ] 5 Explained: I can teach why bistability needs $n > 1$, what hysteresis means for cell memory, and why fitted Hill parameters are effective rather than molecular.

## References

[^8591]: [[MIT 8.591J - Systems Biology]], lectures "Input Function, Michaelis-Menten Kinetics, and Cooperativity" and "Autoregulation, Feedback and Bistability".
[^pboc]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), statistical-mechanical models of transcriptional regulation; chapter not verified.
[^ozbudak]: [[Ozbudak 2004 - Multistability in the Lactose Utilization Network of Escherichia coli]], *Nature* 427:737-740 (positive feedback through LacY and TMG uptake, bistability and hysteresis in single cells, conversion to a graded response).
[^pk]: [[Rowland and Tozer's Clinical Pharmacokinetics and Pharmacodynamics (Derendorf)]], 5th ed. (2019), concentration-response relationships (pharmacodynamics); chapter not verified.
