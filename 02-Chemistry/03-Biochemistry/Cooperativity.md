---
aliases:
  - Cooperative Binding
  - Hill Equation
  - Hill Coefficient
  - Hill Plot
  - Sigmoidal Binding
  - Coopérativité
tags:
  - type/concept
  - domain/chemistry
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Ligand Binding]]"
  - "[[Protein Quaternary Structure]]"
  - "[[Two-State Model]]"
related:
  - "[[Allosteric Regulation]]"
  - "[[Hill Function]]"
  - "[[Ising Model]]"
  - "[[Le Chatelier's Principle]]"
  - "[[Michaelis-Menten Kinetics]]"
  - "[[Gene Regulatory Network]]"
  - "[[Feedback Loop]]"
  - "[[Bistability]]"
  - "[[Transcription Factor]]"
  - "[[Cell Signaling]]"
projects: []
sources:
  - "[[Biochemistry (Berg)]]"
  - "[[Physical Biology of the Cell (Phillips)]]"
  - "[[Molecular Driving Forces (Dill)]]"
  - "[[MIT 8.591J - Systems Biology]]"
  - "[[Ozbudak 2004 - Multistability in the Lactose Utilization Network of Escherichia coli]]"
---

# Cooperativity

> [!abstract]
> Binding is cooperative when each ligand that binds makes the next one bind more easily; the binding curve turns from a hyperbola into an S, a protein like hemoglobin switches from empty to full over a narrow range, and the Hill equation $\theta = [L]^n/(K^n + [L]^n)$ measures how sharp the switch is.

## Definition

Binding to a protein with several sites is **cooperative** when occupying one site changes the affinity of the others. In **positive cooperativity** affinity increases with occupancy and the binding curve is sigmoidal on a linear concentration axis, steeper than the hyperbola of independent sites; in **negative cooperativity** it decreases and the curve is shallower.[^dill28] Oxygen binding to hemoglobin is the classic case of positive cooperativity, summarized by the **Hill coefficient** $n_H$.[^berg10]

## Why it matters

- **It makes oxygen transport work.** Hemoglobin's sigmoidal curve places its steep part between the pressures of the lungs and of working tissues, so it releases most of its oxygen where needed; a hyperbolic carrier would not ([[Le Chatelier's Principle]] computes both).[^berg10]
- **It is the switch of gene-circuit models.** Hill functions are the input functions with which systems biology models write how transcription responds to a regulator,[^8591] and their steepness decides whether a positive feedback loop can store a cellular memory ([[Feedback Loop]], [[Bistability]], Frontier).
- **Every dose-response fit reports a Hill coefficient.** Reporter assays, drug titrations and signaling measurements are fitted with Hill curves; reading $n_H$ correctly (what it does and does not tell about mechanism) is a daily task ([[Hill Function]]).
- **It is one physics across scales.** Cooperative binding is built from coupled two-state units,[^pboc7] the same mathematics as DNA melting and the helix-coil transition ([[Ising Model]], [[Two-State Model]]).

## Core (L2)

### From hyperbola to sigmoid

Myoglobin, with one site, binds oxygen along a hyperbola with $P_{50} = 2$ torr. Hemoglobin, with four sites (one heme per subunit of the $\alpha_2\beta_2$ tetramer), binds along an S-shaped curve with $P_{50} = 26$ torr.[^berg10] At low pressure hemoglobin binds poorly; once some oxygen is bound, the remaining sites bind much more readily.

![[hemoglobin-myoglobin-oxygen-saturation.svg]]

### The Hill equation

Suppose, as a limiting model, that the protein is either empty or full: $\mathrm{P} + n\mathrm{L} \rightleftharpoons \mathrm{PL}_n$ with $K^n = [\mathrm{P}][\mathrm{L}]^n/[\mathrm{PL}_n]$. The same steps as for one site ([[Ligand Binding]]) give

$$\theta = \frac{[\mathrm{L}]^n}{K^n + [\mathrm{L}]^n}, \qquad \log\frac{\theta}{1 - \theta} = n\log[\mathrm{L}] - n\log K.$$

> [!tip] In plain words
> The first part is the fraction of sites filled. The power $n$ makes the rise more abrupt: at twice $K$, the fraction is 67 % with $n = 1$ and 89 % with $n = 3$. The second part redraws the curve as a straight line of slope $n$.

$K$ is the half-saturation concentration ($P_{50}$ for oxygen). Real proteins are not all-or-none, so $n$ is fitted as a free parameter, the **Hill coefficient** $n_H$, read as the slope of the **Hill plot** of $\log[\theta/(1 - \theta)]$ against $\log[\mathrm{L}]$.[^berg10]

| $n_H$ | Meaning |
|---|---|
| $= 1$ | no cooperativity: independent, identical sites (a hyperbola) |
| $> 1$ | positive cooperativity |
| $< 1$ | negative cooperativity, or a mixture of sites with different affinities |

For hemoglobin, $n_H \approx 2.8$:[^berg10] large, but below its 4 sites. That is a general bound, $n_H \le n$ for $n$ sites, reached only in the all-or-none limit ([[Two-State Model#How steep can binding be?]]).

**Steepness in numbers.** From the Hill equation, $\theta$ goes from 0.1 to 0.9 when $[\mathrm{L}]$ rises by a factor $81^{1/n_H}$. Myoglobin needs 81-fold, from 0.22 to 18 torr; hemoglobin 4.8-fold, from 11.9 to 57 torr.

### Bio: how hemoglobin does it

Hemoglobin exists in two quaternary structures: **T** (tense), predominant without oxygen and of low affinity, and **R** (relaxed), of high affinity.[^berg10] In deoxyhemoglobin the iron lies slightly out of the plane of the porphyrin; binding O₂ draws it into the plane, pulling the proximal histidine and the helix that carries it. The movement is transmitted to the interface between the αβ dimers, which favours the switch of the whole tetramer from T to R and raises the affinity of the sites still empty.[^berg10] The αβ dimers rotate by about 15° in this transition ([[Protein Quaternary Structure]]).

Other ligands tune the switch. **2,3-Bisphosphoglycerate** (BPG) binds in the central cavity of deoxyhemoglobin, stabilizes T and lowers oxygen affinity, which is needed for release in the tissues; fetal hemoglobin binds BPG less tightly, so it has a higher affinity and takes oxygen from the mother's blood.[^berg10] H⁺ and CO₂ act the same way (the Bohr effect, [[Le Chatelier's Principle]]). How a T-to-R switch produces cooperativity, concerted or subunit by subunit, is the subject of [[Allosteric Regulation]].

## Advanced (L3)

### Stepwise binding: the binding polynomial

The general description of $n$ sites lists the statistical weight of each occupancy level. For four sites with **intrinsic** dissociation constants $k_1, \dots, k_4$ (the affinity of one site for the first, second, third and fourth ligand) and $x = [\mathrm{L}]$,

$$\mathcal{P} = 1 + \frac{4x}{k_1} + \frac{6x^2}{k_1k_2} + \frac{4x^3}{k_1k_2k_3} + \frac{x^4}{k_1k_2k_3k_4}, \qquad \theta = \frac{1}{4}\frac{d\ln\mathcal{P}}{d\ln x}.$$

> [!tip] In plain words
> Each term is the weight of one filling level, from 0 to 4 sites taken. The numbers 1, 4, 6, 4, 1 count the ways to choose the filled sites. The relative growth of the total as $x$ grows gives the average fraction filled.

The binomial coefficients are the statistical factors of [[Ligand Binding#Several sites]]; equal $k_i$ give $\mathcal{P} = (1 + x/k)^4$ and a hyperbola.[^dill28] Cooperativity means intrinsic constants that **fall** with occupancy (affinity rising).

### The shape of a real Hill plot

At very low $x$ only the first binding step matters, $\theta/(1 - \theta) \approx x/k_1$; at very high $x$ only the last, $\theta/(1 - \theta) \approx x/k_4$. A real Hill plot therefore has **slope 1 at both ends** and reaches its maximal slope near half saturation, moving between two parallel asymptotes. Their separation, $\log_{10}(k_1/k_4)$ on either axis, measures the total interaction: the fourth ligand binds better than the first by $\Delta G_{\text{int}} = RT\ln(k_1/k_4)$.

![[hill-plot-cooperative-binding.svg]]

With the invented, hemoglobin-like constants of the figure (120, 90, 60 and 0.5 torr), $P_{50} = 25.8$ torr, the slope at $P_{50}$ is 2.82, and $\Delta G_{\text{int}} = RT\ln 240 = 13.6$ kJ/mol at 25 °C. Most of the cooperativity sits in the last step here, a choice of the example, not a measured fact about hemoglobin.

### What a Hill coefficient is

$n_H$ is a local slope, $d\ln[\theta/(1 - \theta)]/d\ln[\mathrm{L}]$, and it varies along the curve; a straight line through data from 10 to 90 % saturation averages it (Worked example). It summarizes steepness. It does not count sites, and the same $n_H$ arises from different mechanisms (concerted switches, sequential changes, chains of independent steps in a cascade, [[Cell Signaling]]).

## Frontier (M1)

**Hill functions in gene-regulation models.** Systems biology writes the production rate of a gene as a function of the active concentration $x$ of its regulator, its input function: $\beta x^n/(K^n + x^n)$ for an activator, $\beta K^n/(K^n + x^n)$ for a repressor.[^8591] Here $n$ is an effective cooperativity (regulators that act as multimers, several binding sites), fitted rather than derived ([[Hill Function]], [[Gene Regulatory Network]]).

**Steepness creates memory.** A gene that activates itself, $dx/dt = a_0 + x^n/(K^n + x^n) - x$ (production with a basal rate $a_0$, minus dilution and degradation), has a single steady state when $n = 1$. With $n \ge 2$ and suitable parameters it has two stable states, low and high, separated by an unstable one (Exercise 5): the cell remembers a transient signal. Autoregulation, feedback and bistability form a lecture topic of 8.591J,[^8591b] and the lactose network of *E. coli*, whose positive feedback runs through the uptake of an inducer, is bistable in single-cell measurements.[^ozbudak] In this model, positive feedback without cooperativity gives no switch.

## Mathematical representation

- Hill equation: $\theta = [\mathrm{L}]^{n_H}/(K^{n_H} + [\mathrm{L}]^{n_H})$; Hill plot $\log[\theta/(1-\theta)] = n_H\log[\mathrm{L}] - n_H\log K$.
- Local Hill coefficient: $n_H([\mathrm{L}]) = \dfrac{d\ln[\theta/(1 - \theta)]}{d\ln[\mathrm{L}]}$; with $N$ the number of ligands bound to an $n$-site molecule, $n_H = \operatorname{Var}(N)/[n\theta(1 - \theta)] \le n$ ([[Two-State Model]]).
- From two points: $n_H = \log 81/\log([\mathrm{L}]_{0.9}/[\mathrm{L}]_{0.1})$.
- Binding polynomial $\mathcal{P}(x) = \sum_{j=0}^{n} \binom{n}{j} x^j / \prod_{i \le j} k_i$, $\theta = \frac{1}{n}\,d\ln\mathcal{P}/d\ln x$; asymptotes $\log[\theta/(1-\theta)] \to \log(x/k_1)$ and $\log(x/k_n)$.

## Computational representation

```python
import math

def hill(x, K, n):
    """Hill equation: fractional saturation x^n / (K^n + x^n)."""
    return x ** n / (K ** n + x ** n)

def adair4(x, k):
    """Fractional saturation of 4 sites with intrinsic dissociation constants k1..k4."""
    k1, k2, k3, k4 = k
    w = [1, 4 * x / k1, 6 * x**2 / (k1 * k2), 4 * x**3 / (k1 * k2 * k3), x**4 / (k1 * k2 * k3 * k4)]
    return sum(i * wi for i, wi in enumerate(w)) / (4 * sum(w))

def hill_slope(f, x, h=1e-4):
    """Local Hill coefficient d ln[Y/(1-Y)] / d ln x, by central difference."""
    logit = lambda u: math.log(f(u) / (1 - f(u)))
    return (logit(x * math.exp(h)) - logit(x * math.exp(-h))) / (2 * h)

K_INV = (120, 90, 60, 0.5)   # invented intrinsic constants (torr), hemoglobin-like
f = lambda x: adair4(x, K_INV)
for x in (0.01, 1, 10, 26, 60, 1000, 1e5):
    print(f"pO2 = {x:>8} torr: n_H = {hill_slope(f, x):.2f}")
print("independent sites (all k = 26):", round(hill_slope(lambda x: adair4(x, (26,) * 4), 26), 3))
```

Output:

```text
pO2 =     0.01 torr: n_H = 1.00
pO2 =        1 torr: n_H = 1.01
pO2 =       10 torr: n_H = 1.64
pO2 =       26 torr: n_H = 2.82
pO2 =       60 torr: n_H = 2.72
pO2 =   1000 torr: n_H = 1.18
pO2 = 100000.0 torr: n_H = 1.00
independent sites (all k = 26): 1.0
```

The slope is 1 at both ends and peaks near half saturation; with equal constants it is 1 everywhere.

## Worked example

> [!example] Reading a Hill plot (invented data from the four-site model above)
> | $p\mathrm{O_2}$ (torr) | 5 | 10 | 15 | 20 | 30 | 40 | 60 | 80 |
> |---|---|---|---|---|---|---|---|---|
> | $Y$ | 0.043 | 0.103 | 0.199 | 0.332 | 0.605 | 0.779 | 0.917 | 0.959 |
>
> 1. **Transform**: $\log_{10}p$ and $\log_{10}[Y/(1 - Y)]$; for example at 20 torr, $\log_{10}(0.332/0.668) = -0.304$; at 30 torr, $+0.185$.
> 2. **Select** the points between 10 and 90 % saturation (10 to 40 torr): the Hill plot is not straight outside this range.
> 3. **Fit** a line to these five points: slope 2.50, intercept giving $\log_{10}P_{50} = 1.40$, so $P_{50} = 25.2$ torr.
> 4. **Interpret**: strong positive cooperativity, $n_H \approx 2.5$, below 4 sites. The true maximal slope of this model is 2.82: a chord through 10 to 90 % underestimates the peak, because the slope still rises at 10 % and already falls at 90 %.

## Common misconceptions

> [!warning] "The Hill coefficient is the number of binding sites"
> It is a measure of steepness, at most equal to the number of interacting sites. Hemoglobin has 4 sites and $n_H \approx 2.8$; a value of 1.5 does not mean "one and a half sites".

> [!warning] "A sigmoidal binding curve proves cooperativity"
> Only on a linear concentration axis. On a log axis every binding curve, hyperbolic ones included, is sigmoidal ([[Ligand Binding]]); cooperativity is a Hill slope above 1.

> [!warning] "Cooperative ligands help each other directly"
> The oxygen molecules in hemoglobin bind at separate hemes on different subunits. The coupling runs through the protein: binding at one heme moves the iron, the helix and the subunit interface, and changes the others' affinity.

> [!warning] "A fitted Hill function reveals the mechanism"
> Concerted, sequential and cascade mechanisms can give the same $n_H$. In gene-circuit models $n$ is an effective parameter; a value of 2 does not prove that two regulators bind.

## Exercises

> [!question] Exercise 1 (L2)
> With the Hill model of hemoglobin ($P_{50} = 26$ torr, $n_H = 2.8$), compute $Y$ at 10, 26 and 40 torr. Over what range of pressure does hemoglobin go from 10 % to 90 % saturation, and myoglobin ($P_{50} = 2$ torr, $n_H = 1$)?

> [!success]- Solution
> $Y = p^{2.8}/(26^{2.8} + p^{2.8})$: 0.064 at 10 torr, 0.500 at 26 torr, 0.770 at 40 torr. 10 to 90 %: $26 \times 9^{\mp 1/2.8}$ = 11.9 to 57.0 torr for hemoglobin (4.8-fold); $2/9$ to $2 \times 9$ = 0.22 to 18 torr for myoglobin (81-fold). Hemoglobin's whole transition fits between tissue and lung pressures; myoglobin is nearly saturated across that range.

> [!question] Exercise 2 (L2)
> A protein is 10 % saturated at 12 µM and 90 % saturated at 55 µM ligand (invented). Estimate $n_H$ and the half-saturation concentration, assuming the Hill equation holds.

> [!success]- Solution
> $n_H = \log 81/\log(55/12) = 1.908/0.661 = 2.89$. The Hill equation is symmetric in $\log[\mathrm{L}]$ around $K$, so $K = \sqrt{12 \times 55} = 25.7$ µM. Positive cooperativity, compatible with three or more interacting sites.

> [!question] Exercise 3 (L2)
> (a) Suppose red blood cells lose their BPG. How does their oxygen-binding curve shift, and what does that do to oxygen delivery? (b) Why does fetal hemoglobin's weaker BPG binding help the fetus?

> [!success]- Solution
> (a) BPG stabilizes the T state and lowers oxygen affinity.[^berg10] Without it, more molecules are in R: the curve shifts left ($P_{50}$ falls), so the cells still load oxygen in the lungs but release less of it in the tissues. (b) Binding BPG less tightly, fetal hemoglobin keeps a higher affinity than the mother's hemoglobin in the same BPG-containing environment, so oxygen moves from maternal to fetal blood across the placenta.[^berg10]

> [!question] Exercise 4 (L3, Python)
> With `adair4` and `hill_slope` from the code above, compare three invented sets of intrinsic constants: (30, 30, 30, 30), (120, 90, 60, 0.5) and (0.5, 60, 90, 120) torr. For each, compute $P_{50}$ (by bisection) and the slope there. What does the third set describe?

> [!success]- Solution
> ```python
> def p50(k, lo=1e-3, hi=1e4):
>     for _ in range(100):
>         mid = math.sqrt(lo * hi)
>         lo, hi = (mid, hi) if adair4(mid, k) < 0.5 else (lo, mid)
>     return lo
>
> for k in ((30, 30, 30, 30), (120, 90, 60, 0.5), (0.5, 60, 90, 120)):
>     x50 = p50(k)
>     print(k, round(x50, 1), round(hill_slope(lambda x: adair4(x, k), x50), 2))
> # (30, 30, 30, 30) 30.0 1.0
> # (120, 90, 60, 0.5) 25.8 2.82
> # (0.5, 60, 90, 120) 65.3 0.63
> ```
>
> Equal constants give a hyperbola ($n_H = 1$). Falling constants give positive cooperativity. Rising constants (the first ligand binds tightly, later ones weakly) give $n_H < 1$: negative cooperativity, a shallow curve that responds over a very wide concentration range.

> [!question] Exercise 5 (M1, Python)
> For the self-activating gene $dx/dt = a_0 + x^n/(K^n + x^n) - x$ with $a_0 = 0.02$ and $K = 0.5$, find all steady states and their stability for $n = 1, 2, 4$.

> [!success]- Solution
> ```python
> def steady_states(n, a0=0.02, K=0.5):
>     g = lambda x: a0 + x ** n / (K ** n + x ** n) - x
>     xs = [i / 10000 for i in range(0, 20001)]
>     roots = []
>     for u, v in zip(xs, xs[1:]):
>         if g(u) == 0 or g(u) * g(v) < 0:
>             lo, hi = u, v
>             for _ in range(60):
>                 m = (lo + hi) / 2
>                 lo, hi = (m, hi) if g(lo) * g(m) > 0 else (lo, m)
>             slope = (g(lo + 1e-6) - g(lo - 1e-6)) / 2e-6
>             roots.append((round(lo, 3), "stable" if slope < 0 else "unstable"))
>     return roots
>
> for n in (1, 2, 4):
>     print(f"n = {n}: {steady_states(n)}")
> # n = 1: [(0.539, 'stable')]
> # n = 2: [(0.022, 'stable'), (0.354, 'unstable'), (0.644, 'stable')]
> # n = 4: [(0.02, 'stable'), (0.481, 'unstable'), (0.948, 'stable')]
> ```
>
> A steady state is stable when $dx/dt$ decreases through zero there. With $n = 1$ the production curve is concave and crosses the degradation line once: one state. With $n \ge 2$ it is sigmoidal and crosses three times: a low (off) and a high (on) stable state separated by a threshold. Higher $n$ separates them further. This is how cooperativity turns positive feedback into a switch with memory ([[Bistability]]).

## Mastery checklist

- [ ] 1 Recognized: I can define cooperativity and the Hill coefficient, and contrast hemoglobin's curve with myoglobin's.
- [ ] 2 Understood: I can derive the Hill equation from an all-or-none model, read a Hill plot, and explain the T-to-R mechanism and the effect of BPG.
- [ ] 3 Practiced: I can estimate $n_H$ and $P_{50}$ from data and compute local Hill slopes from a binding polynomial in Python.
- [ ] 4 Applied: I can interpret Hill coefficients fitted to dose-response or reporter data, and use Hill input functions in a gene-circuit model.
- [ ] 5 Explained: I can teach why $n_H \le n$, why Hill plots have slope 1 at both ends, and why cooperativity is needed for bistable positive feedback.

## References

[^berg10]: [[Biochemistry (Berg)]], 5th ed. (2002), ch. 10 "Regulatory Strategies: Enzymes and Hemoglobin" (myoglobin's hyperbolic and hemoglobin's sigmoidal oxygen binding, $P_{50}$ of 2 and 26 torr, the Hill plot and a Hill coefficient of 2.8; the T and R quaternary states; movement of the iron into the porphyrin plane on oxygen binding, transmitted through the proximal histidine and its helix to the αβ interface; 2,3-bisphosphoglycerate binding to deoxyhemoglobin; fetal hemoglobin). Chapter number checked by web search for this note.
[^dill28]: [[Molecular Driving Forces (Dill)]], 2nd ed. (2010), ch. 28 "Multi-site and Cooperative Ligand Binding" (binding polynomials; cooperative binding). Chapter number and title checked by web search for this note.
[^pboc7]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), ch. 7 "Two-State Systems: From Ion Channels to Cooperative Binding".
[^8591]: [[MIT 8.591J - Systems Biology]], lecture "Input Function, Michaelis-Menten Kinetics, and Cooperativity".
[^8591b]: [[MIT 8.591J - Systems Biology]], lecture "Autoregulation, Feedback and Bistability".
[^ozbudak]: [[Ozbudak 2004 - Multistability in the Lactose Utilization Network of Escherichia coli]], *Nature* 427:737-740 (positive feedback through inducer uptake; bistable phase diagram).
