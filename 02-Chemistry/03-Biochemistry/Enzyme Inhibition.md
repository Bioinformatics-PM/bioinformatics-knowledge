---
aliases:
  - Enzyme Inhibitor
  - Competitive Inhibition
  - Uncompetitive Inhibition
  - Mixed Inhibition
  - Noncompetitive Inhibition
  - Inhibition Constant
  - Ki
  - IC50
  - Cheng-Prusoff Equation
  - Inhibition enzymatique
tags:
  - type/concept
  - domain/chemistry
  - domain/biology
  - domain/industry
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Enzyme]]"
  - "[[Michaelis-Menten Kinetics]]"
  - "[[Ligand Binding]]"
related:
  - "[[Allosteric Regulation]]"
  - "[[Enzyme Catalysis]]"
  - "[[Metabolic Pathway]]"
  - "[[Drug Target]]"
  - "[[High-Throughput Screening]]"
  - "[[Hit to Lead]]"
  - "[[Hill Function]]"
  - "[[Nonlinear Least Squares]]"
  - "[[Model Selection]]"
projects: []
sources:
  - "[[Biochemistry (Berg)]]"
  - "[[Lehninger Principles of Biochemistry (Nelson)]]"
  - "[[Cheng 1973 - Relationship Between the Inhibition Constant and the I50 of an Enzymatic Reaction]]"
  - "[[PubChem]]"
---

# Enzyme Inhibition

> [!abstract]
> An inhibitor is a molecule that slows an enzyme, either by occupying the active site, by locking the enzyme-substrate complex, or by destroying the enzyme; the way the rate curve changes with substrate tells which, and that is how most enzyme-targeting drugs are characterized.

## Definition

An **enzyme inhibitor** is a molecule that binds an enzyme and decreases its activity.[^berg] **Irreversible** inhibitors bind covalently or so tightly that they dissociate very slowly; **reversible** inhibitors bind and dissociate rapidly, with an equilibrium **inhibition constant** $K_i$ (the dissociation constant of the enzyme-inhibitor complex).[^berg][^lehninger] Reversible inhibition is classified by which enzyme form the inhibitor binds:[^berg][^lehninger]

- **competitive**: free enzyme E only, usually at the active site, so substrate and inhibitor exclude each other;
- **uncompetitive**: the enzyme-substrate complex ES only;
- **mixed**: both E (constant $K_i$) and ES (constant $K_i'$); the special case $K_i = K_i'$ is called **noncompetitive**.

## Why it matters

- **Drugs.** Many drugs and toxic agents act by inhibiting enzymes; methotrexate, for example, is a competitive inhibitor of dihydrofolate reductase.[^berg] Measuring how a compound inhibits its target enzyme is a routine step of [[Drug Discovery]] ([[Drug Target]]).
- **Screening data.** Compound potency is reported as IC50 or $K_i$; PubChem alone aggregates hundreds of millions of bioactivity results.[^pubchem] An IC50 depends on the assay's substrate concentration while $K_i$ does not, so comparing or modeling these data ([[High-Throughput Screening]], [[Quantitative Structure-Activity Relationship]]) requires the conversion below.[^cheng]
- **Physiology.** End products inhibit the first committed enzyme of their pathway (feedback inhibition, [[Metabolic Pathway]], [[Allosteric Regulation]]).

## Core (L2)

### Three ways to slow a Michaelis-Menten enzyme

```mermaid
flowchart LR
  E["E"] <-->|"+ S"| ES["ES"]
  ES -->|"kcat"| P["E + P"]
  E <-->|"+ I, Ki"| EI["EI (inactive)"]
  ES <-->|"+ I, Ki'"| ESI["ESI (inactive)"]
```

Treat the inhibitor equilibria like the substrate in [[Michaelis-Menten Kinetics]]. With $\alpha = 1 + [I]/K_i$ and $\alpha' = 1 + [I]/K_i'$ (a factor is 1 when the corresponding complex does not form), the steady-state rate is[^lehninger]

$$v_0 = \frac{V_{max}[S]}{\alpha K_M + \alpha'[S]} = \frac{(V_{max}/\alpha')\,[S]}{(\alpha/\alpha')K_M + [S]}.$$

> [!tip] In plain words
> Take the usual enzyme curve and add two brakes, both equal to 1 without inhibitor. $\alpha$ slows the enzyme most when substrate is scarce. $\alpha'$ slows it most when substrate is plentiful, because it divides the top speed.

The inhibitor changes the **apparent** constants, and the pattern identifies the mechanism:[^berg][^lehninger]

| Type | Binds | Apparent $V_{max}$ | Apparent $K_M$ | Double-reciprocal plot |
|---|---|---|---|---|
| Competitive | E | unchanged | $\alpha K_M$ (up) | lines meet on the $1/v$ axis |
| Uncompetitive | ES | $V_{max}/\alpha'$ (down) | $K_M/\alpha'$ (down) | parallel lines |
| Mixed | E and ES | $V_{max}/\alpha'$ (down) | $\alpha K_M/\alpha'$ | lines meet left of the $1/v$ axis |
| Noncompetitive ($K_i = K_i'$) | E and ES equally | $V_{max}/\alpha$ (down) | unchanged | lines meet on the $1/[S]$ axis |

![[enzyme-inhibition-lineweaver-burk-patterns.svg]]

**Intuition.** A competitive inhibitor is outcompeted by enough substrate: at saturating $[S]$ the enzyme reaches its normal $V_{max}$, it just needs more substrate to get there. An uncompetitive inhibitor binds only the complex, so it bites hardest when substrate is high; the herbicide glyphosate is an uncompetitive inhibitor of an enzyme of aromatic amino acid synthesis.[^berg] A noncompetitive inhibitor removes a fraction of active enzyme whatever the substrate level, which lowers $V_{max}$ and leaves $K_M$ untouched.

### Irreversible inhibition

Irreversible inhibitors inactivate the enzyme molecules they react with: inhibition grows with time and is not relieved by substrate or dilution. They include group-specific reagents (diisopropyl phosphofluoridate modifies the reactive serine of serine proteases and acetylcholinesterase), substrate analogs (affinity labels), suicide inhibitors that the enzyme itself converts into a reactive group, and penicillin, which irreversibly inactivates an enzyme of bacterial cell-wall synthesis.[^berg]

**Transition-state analogs** bind far more tightly than substrates, because the active site is complementary to the transition state ([[Enzyme Catalysis]]).[^berg]

### IC50 versus $K_i$

The **IC50** is the inhibitor concentration that halves the rate under given assay conditions. Setting $v_0([I])/v_0(0) = 1/2$ in the rate law gives, when free inhibitor is close to total inhibitor (derivation in Mathematical representation):[^cheng]

| Type | IC50 |
|---|---|
| Competitive | $K_i\,(1 + [S]/K_M)$ |
| Uncompetitive | $K_i'\,(1 + K_M/[S])$ |
| Noncompetitive | $K_i$ |
| Mixed | $\dfrac{K_M + [S]}{K_M/K_i + [S]/K_i'}$ |

The first line is the **Cheng-Prusoff equation**. A competitive inhibitor tested at $[S] = 10K_M$ shows an IC50 eleven times its $K_i$: an assay run at high substrate makes competitive compounds look weak and uncompetitive ones look strong.

## Advanced (L3)

- **Diagnose by global fitting, not by eye.** Measure rates over a grid of $[S]$ and $[I]$, fit the competitive, uncompetitive and mixed models to all points at once by [[Nonlinear Least Squares]], and compare them with a penalized criterion such as AIC ([[Model Selection]]). The double-reciprocal plot is for display; it inherits the error distortion described in [[Michaelis-Menten Kinetics]].
- **The type is relative to a substrate.** For two-substrate enzymes an inhibitor can be competitive with one substrate and not with the other; Cheng and Prusoff treated bisubstrate reactions separately.[^cheng]
- **Tight binding.** The table assumes inhibitor is in excess over enzyme. When $K_i$ approaches the enzyme concentration, inhibitor bound to enzyme depletes the free pool: to block half of the enzyme at least about $[E]_T/2$ of inhibitor must be bound, so a measured IC50 cannot fall much below $[E]_T/2$, however potent the compound. Such data need a model that accounts for depletion.
- **Dose-response curves.** For every reversible mechanism above, $v_0([I])/v_0(0) = 1/(1 + [I]/\mathrm{IC50})$ (Mathematical representation): a [[Hill Function]] of slope 1. Fitted slopes far from 1 hint at cooperativity, aggregation, tight binding or several binding sites.

## Mathematical representation

**Rate law.** Rapid equilibria $K_i = [\mathrm{E}][\mathrm{I}]/[\mathrm{EI}]$ and $K_i' = [\mathrm{ES}][\mathrm{I}]/[\mathrm{ESI}]$, steady state of ES with $K_M = [\mathrm{E}][\mathrm{S}]/[\mathrm{ES}]$, and conservation $[\mathrm{E}]_T = [\mathrm{E}] + [\mathrm{ES}] + [\mathrm{EI}] + [\mathrm{ESI}] = [\mathrm{E}]\alpha + [\mathrm{ES}]\alpha'$. Substituting $[\mathrm{E}] = K_M[\mathrm{ES}]/[\mathrm{S}]$:

$$[\mathrm{ES}] = \frac{[\mathrm{E}]_T[\mathrm{S}]}{\alpha K_M + \alpha'[\mathrm{S}]}, \qquad v_0 = k_{cat}[\mathrm{ES}] = \frac{V_{max}[\mathrm{S}]}{\alpha K_M + \alpha'[\mathrm{S}]}.$$

> [!tip] In plain words
> The total enzyme is shared among four forms, and only ES makes product. The first part finds how much ES there is; multiplying by $k_{cat}$, the pace of one enzyme, gives the speed. More inhibitor means larger $\alpha$ or $\alpha'$, so less ES.

**Fractional activity and IC50.** Dividing by the uninhibited rate,

$$\frac{v_0([I])}{v_0(0)} = \frac{K_M + [S]}{\alpha K_M + \alpha'[S]} = \frac{1}{1 + [I]\,\dfrac{K_M/K_i + [S]/K_i'}{K_M + [S]}} = \frac{1}{1 + [I]/\mathrm{IC50}},$$

which defines $\mathrm{IC50} = (K_M + [S])/(K_M/K_i + [S]/K_i')$; the other rows of the table are its limits $K_i' \to \infty$, $K_i \to \infty$ and $K_i = K_i'$.

> [!tip] In plain words
> Divide the speed with inhibitor by the speed without it: this is the share of activity left. It depends only on how many times the IC50 has been added. At one IC50, half is left; at three, a quarter; at nine, a tenth.

**Double-reciprocal form.** $1/v_0 = (\alpha K_M/V_{max})(1/[S]) + \alpha'/V_{max}$: the inhibitor multiplies the slope by $\alpha$ and the intercept by $\alpha'$.

## Computational representation

Diagnosing the mechanism by global fit (SciPy, after the by-hand Michaelis-Menten fit of [[Michaelis-Menten Kinetics]]). The general rate law covers all reversible types; the data are simulated from a competitive inhibitor ($V_{max} = 50$, $K_M = 20$ µM, $K_i = 5$ µM, noise sd 1).

```python
import math
import random
import numpy as np
from scipy.optimize import curve_fit

def inhibited_rate(s, i, vmax, km, ki=float("inf"), ki2=float("inf")):
    """General reversible inhibition: ki for E·I, ki2 for ES·I (inf = no binding)."""
    alpha, alpha2 = 1 + i / ki, 1 + i / ki2
    return vmax * s / (alpha * km + alpha2 * s)

random.seed(3)                              # simulated (invented) data: competitive, Ki = 5 µM
S_levels, I_levels = [5, 10, 20, 40, 80, 160], [0, 5, 15]
data = [(s, i, inhibited_rate(s, i, 50.0, 20.0, ki=5.0) + random.gauss(0, 1.0))
        for i in I_levels for s in S_levels]
S, I, v = (np.array(col, dtype=float) for col in zip(*data))

models = {
    "competitive":   (lambda X, vm, km, a: inhibited_rate(X[0], X[1], vm, km, ki=1 / a), ["Ki"]),
    "uncompetitive": (lambda X, vm, km, b: inhibited_rate(X[0], X[1], vm, km, ki2=1 / b), ["Ki'"]),
    "mixed":         (lambda X, vm, km, a, b: inhibited_rate(X[0], X[1], vm, km, 1 / a, 1 / b), ["Ki", "Ki'"]),
}
n = len(v)
for name, (f, labels) in models.items():
    k = 2 + len(labels)                     # number of parameters
    p0 = [v.max(), 20.0] + [0.1] * len(labels)
    popt, _ = curve_fit(f, (S, I), v, p0=p0, bounds=(1e-9, np.inf))
    rss = float(np.sum((v - f((S, I), *popt)) ** 2))
    aic = n * math.log(rss / n) + 2 * k
    consts = ", ".join(f"{lab} = {1 / x:.3g}" for lab, x in zip(labels, popt[2:]))
    print(f"{name:13} SSE = {rss:6.1f}  AIC = {aic:6.1f}  Vmax = {popt[0]:.1f}, KM = {popt[1]:.1f}, {consts}")
```

```text
competitive   SSE =   12.5  AIC =   -0.5  Vmax = 49.4, KM = 18.6, Ki = 4.46
uncompetitive SSE =  208.2  AIC =   50.1  Vmax = 58.1, KM = 36.0, Ki' = 16.2
mixed         SSE =   11.5  AIC =   -0.1  Vmax = 49.9, KM = 19.2, Ki = 4.88, Ki' = 221
```

Fitting the reciprocal constants $1/K_i$ and $1/K_i'$ with a lower bound near 0 lets a fit "switch off" a binding mode. The uncompetitive model is rejected outright. The mixed model lowers the SSE slightly but its extra parameter does not pay for itself (higher AIC), and its $K_i' = 221$ µM lies far above the inhibitor concentrations tested: the data see no binding to ES. Conclusion: competitive, $K_i \approx 4.5$ µM.

## Worked example

> [!example] Reading apparent constants (invented data)
> Without inhibitor, $V_{max} = 100$ and $K_M = 10$ µM. With 4 µM inhibitor the fit gives $V_{max}^{app} = 50$ and $K_M^{app} = 15$ µM.
> 1. $V_{max}$ halved, so $\alpha' = V_{max}/V_{max}^{app} = 2$: the inhibitor binds ES, with $K_i' = [I]/(\alpha' - 1) = 4$ µM.
> 2. $K_M^{app} = \alpha K_M/\alpha'$, so $\alpha = \alpha' K_M^{app}/K_M = 2 \times 15/10 = 3$: it also binds E, with $K_i = 4/(3 - 1) = 2$ µM.
> 3. Both factors exceed 1 and differ: **mixed** inhibition, binding free enzyme twice as tightly as the complex. In a double-reciprocal plot the lines would meet left of the $1/v$ axis, above the $1/[S]$ axis.
> 4. At $[S] = K_M$, IC50 $= (10 + 10)/(10/2 + 10/4) = 2.67$ µM.

## Common misconceptions

> [!warning] "IC50 is the inhibitor's affinity"
> IC50 is an assay readout that depends on substrate concentration, enzyme concentration and mechanism. $K_i$ is the equilibrium constant. Compare compounds by $K_i$, or by IC50 only within one assay.[^cheng]

> [!warning] "Noncompetitive means any inhibitor that does not bind the active site"
> The kinetic types describe which enzyme forms bind the inhibitor, not where. Strictly, noncompetitive is the case $K_i = K_i'$; most inhibitors that bind both E and ES are mixed. Conversely, an allosteric inhibitor can be kinetically competitive if it blocks substrate binding ([[Allosteric Regulation]]).

> [!warning] "A competitive inhibitor lowers the maximal rate"
> It raises the apparent $K_M$ only. Enough substrate restores the full $V_{max}$, which is why its IC50 rises with $[S]$.

## Exercises

> [!question] Exercise 1 (L2)
> Classify each inhibitor from its effect: (a) $K_M^{app} = 3K_M$, $V_{max}$ unchanged; (b) $K_M$ and $V_{max}$ both divided by 2; (c) $V_{max}$ divided by 2, $K_M$ unchanged; (d) irreversible inhibitor that kills 50 % of the enzyme.

> [!success]- Solution
> (a) Competitive, $\alpha = 3$. (b) Uncompetitive, $\alpha' = 2$ (the ratio $K_M/V_{max}$, the slope of the double-reciprocal plot, is unchanged). (c) Noncompetitive, $\alpha = \alpha' = 2$. (d) It halves the active $[E]_T$, hence $V_{max}$, and leaves $K_M$ unchanged: it looks noncompetitive in a rate plot. Telling (c) from (d) needs a time course or a dilution test: reversible inhibition is relieved by dilution, irreversible inhibition is not.

> [!question] Exercise 2 (L2)
> A competitive inhibitor gives IC50 = 1 µM in an assay at $[S] = K_M$. What is $K_i$? What IC50 would an assay at $[S] = 10K_M$ report?

> [!success]- Solution
> $K_i = \mathrm{IC50}/(1 + [S]/K_M) = 1/2 = 0.5$ µM. At $[S] = 10K_M$: $0.5 \times 11 = 5.5$ µM, an apparent 5.5-fold loss of potency from the assay design alone.

> [!question] Exercise 3 (L3, Python)
> Three competitive inhibitors were measured in different assays (invented records): `("cpd-1", 0.80, 5.0, 10.0)`, `("cpd-2", 1.50, 100.0, 10.0)`, `("cpd-3", 1.00, 10.0, 10.0)` as (name, IC50 µM, [S] µM, $K_M$ µM). Rank them by IC50, then by $K_i$.

> [!success]- Solution
> ```python
> records = [  # invented compounds measured in different assays (competitive inhibitors)
>     ("cpd-1", 0.80, 5.0, 10.0),    # (name, IC50 µM, [S] µM, KM µM)
>     ("cpd-2", 1.50, 100.0, 10.0),
>     ("cpd-3", 1.00, 10.0, 10.0),
> ]
> for name, ic, s, km_ in sorted(records, key=lambda r: r[1]):
>     print(name, "IC50", ic, "-> Ki", round(ic / (1 + s / km_), 3))
> ```
> ```text
> cpd-1 IC50 0.8 -> Ki 0.533
> cpd-3 IC50 1.0 -> Ki 0.5
> cpd-2 IC50 1.5 -> Ki 0.136
> ```
> The IC50 ranking puts cpd-2 last; after correction it is the most potent, about fourfold tighter than the others, because its assay used ten times $K_M$. Merging IC50 values from heterogeneous assays (as in public bioactivity databases) without such metadata produces this kind of error.

> [!question] Exercise 4 (L3)
> An inhibitor with $K_i = 0.1$ nM is tested against 10 nM enzyme, and the measured IC50 is about 5 nM. Explain the discrepancy and how to fix the assay.

> [!success]- Solution
> This is tight binding: the inhibitor is not in excess over enzyme, and nearly every inhibitor molecule added is bound. Half-inhibition requires binding about 5 nM of the 10 nM enzyme, so IC50 ≈ $[E]_T/2$ regardless of $K_i$. Lower the enzyme concentration well below $K_i$ if detection allows, or fit a model that accounts for inhibitor depletion; the simple Cheng-Prusoff relations do not apply.[^cheng]

## Mastery checklist

- [ ] 1 Recognized: I can define reversible and irreversible inhibition and name the competitive, uncompetitive, mixed and noncompetitive types.
- [ ] 2 Understood: I can derive the inhibited rate law with $\alpha$ and $\alpha'$, predict the apparent $V_{max}$ and $K_M$ and the double-reciprocal pattern of each type.
- [ ] 3 Practiced: I can convert IC50 to $K_i$, and diagnose a mechanism by global nonlinear fitting and model comparison in Python.
- [ ] 4 Applied: I took IC50 records for one target from a public bioactivity database, recorded the assay conditions, and converted comparable records to $K_i$.
- [ ] 5 Explained: I can teach why IC50 depends on the assay, when the Cheng-Prusoff relations fail (tight binding, unknown mechanism), and how drugs exploit each inhibition type.

## References

[^berg]: [[Biochemistry (Berg)]], treatment of enzyme inhibition (reversible and irreversible inhibitors; competitive, uncompetitive and noncompetitive inhibition and their kinetic signatures; many drugs and toxic agents act by inhibiting enzymes; methotrexate, a competitive inhibitor of dihydrofolate reductase; glyphosate, an uncompetitive inhibitor of an enzyme of aromatic amino acid synthesis; group-specific reagents, affinity labels and suicide inhibitors; penicillin; transition-state analogs). The vault's source is the free 5th edition (2002); the methotrexate and glyphosate examples were checked in the 8th edition's section "Enzymes Can Be Inhibited by Specific Molecules".
[^lehninger]: [[Lehninger Principles of Biochemistry (Nelson)]], 8th ed. (2021), treatment of reversible inhibition (competitive, uncompetitive and mixed inhibition, the factors $\alpha$ and $\alpha'$, noncompetitive as a special case of mixed) and of irreversible inhibition (chapter number not verified).
[^cheng]: [[Cheng 1973 - Relationship Between the Inhibition Constant and the I50 of an Enzymatic Reaction]], *Biochemical Pharmacology* 22(23):3099-3108.
[^pubchem]: [[PubChem]], "PubChem 2025 update", *Nucleic Acids Research* 53(D1) (295 million bioactivities from more than 1000 data sources).
