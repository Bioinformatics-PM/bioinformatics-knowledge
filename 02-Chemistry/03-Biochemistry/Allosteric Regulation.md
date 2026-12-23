---
aliases:
  - Allostery
  - Allosteric Enzyme
  - Allosteric Effector
  - Feedback Inhibition
  - MWC Model
  - KNF Model
  - Concerted Model
  - Sequential Model
  - Régulation allostérique
tags:
  - type/concept
  - domain/chemistry
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Cooperativity]]"
  - "[[Ligand Binding]]"
  - "[[Protein Quaternary Structure]]"
  - "[[Enzyme]]"
  - "[[Metabolic Pathway]]"
related:
  - "[[Two-State Model]]"
  - "[[Ising Model]]"
  - "[[Enzyme Inhibition]]"
  - "[[Michaelis-Menten Kinetics]]"
  - "[[Metabolic Regulation]]"
  - "[[Nucleotide Metabolism]]"
  - "[[Glycolysis]]"
  - "[[Feedback Loop]]"
  - "[[Operon]]"
  - "[[Biochemical Kinetic Model]]"
  - "[[Le Chatelier's Principle]]"
projects: []
sources:
  - "[[Biochemistry (Berg)]]"
  - "[[Monod 1965 - On the Nature of Allosteric Transitions - A Plausible Model]]"
  - "[[Koshland 1966 - Comparison of Experimental Binding Data and Theoretical Models in Proteins Containing Subunits]]"
  - "[[Biology 2e (OpenStax)]]"
  - "[[Jacob 1961 - Genetic Regulatory Mechanisms in the Synthesis of Proteins]]"
  - "[[Physical Biology of the Cell (Phillips)]]"
---

# Allosteric Regulation

> [!abstract]
> An allosteric protein is a switch between two shapes: a regulator binding at one site, away from the active site, tips the balance between a less active and a more active shape, which is how the end product of a pathway can turn off the pathway's first enzyme.

## Definition

**Allosteric regulation** is the control of a protein's activity by a molecule, the **effector**, that binds at a site distinct from the active site (an **allosteric site**) and changes the protein's conformation, and thereby its affinity for its substrate or ligand.[^berg10] Effectors are **activators** or **inhibitors**; the effect is **homotropic** when the regulating ligand is the substrate itself (the source of [[Cooperativity]]) and **heterotropic** when it is another molecule. Allosteric proteins are typically oligomers whose subunits switch between a low-affinity **T** (tense) and a high-affinity **R** (relaxed) state.[^berg10][^monod]

## Why it matters

- **Metabolism is regulated at a few allosteric steps.** End products commonly inhibit the enzyme of the first committed step of their own pathway (**feedback inhibition**),[^os6][^berg10] so supply follows demand without wasting the intermediates ([[Metabolic Pathway]], [[Metabolic Regulation]]). A pathway map without its regulatory arrows cannot predict flux.
- **Kinetic models need effector terms.** A rate law for an allosteric enzyme takes its substrate and its effectors as inputs; Michaelis-Menten alone misses both the sigmoid and the regulation ([[Biochemical Kinetic Model]], [[Michaelis-Menten Kinetics]]).
- **Gene regulation is allosteric too.** In the operon model, small metabolites control whether a repressor acts on its operator: inducers switch genes on, end products switch them off ([[Operon]]).[^jacob]
- **Distance from the active site is not harmlessness.** A missense variant in an allosteric site or at a subunit interface can change activity or regulation while leaving the catalytic residues intact ([[Missense Mutation]], [[Variant Effect Prediction]]).

## Core (L2)

### Two models of one idea

Both classic models explain how binding at one site changes the others through a change of protein shape. They differ in how subunits change.

![[mwc-vs-knf-models.svg]]

**Concerted model (Monod, Wyman and Changeux, 1965).** The protein is a symmetric oligomer of identical protomers that exists in two states, T and R, in equilibrium even without ligand. All subunits of a molecule are in the same state, so symmetry is conserved: there are no hybrid molecules.[^monod] Ligand binds R more tightly than T, so each bound ligand pulls the population toward R, where the empty sites have high affinity. With $L = [\mathrm{T_0}]/[\mathrm{R_0}]$ the ratio without ligand, $K_R$ and $K_T$ the dissociation constants of each state, $c = K_R/K_T$ and $x = [\mathrm{S}]/K_R$, the saturation of $n$ sites is ([[Two-State Model#States within states: the MWC model]])

$$\theta = \frac{x(1 + x)^{n-1} + Lcx(1 + cx)^{n-1}}{(1 + x)^n + L(1 + cx)^n}.$$

> [!tip] In plain words
> The bottom adds the weights of all the states: R or T, with any number of sites filled. The top adds the same states again, each multiplied by the share of its sites that are filled. The ratio is the average filled fraction.

**Sequential model (Koshland, Némethy and Filmer, 1966).** A subunit changes shape when it binds; its changed interfaces then alter the affinity of its neighbours.[^koshland][^berg10] Mixed molecules, partly T and partly R, exist; the change propagates subunit by subunit, an [[Ising Model|Ising-like]] coupling.

| | Concerted (MWC) | Sequential (KNF) |
|---|---|---|
| States in one molecule | all T or all R | any mixture |
| Symmetry | conserved | broken in intermediates |
| What binding does | shifts a pre-existing T ⇌ R equilibrium | changes the shape of the subunit that binds |
| Negative cooperativity | impossible ($n_H \ge 1$, Exercise 4) | possible |
| Parameters | $L$, $K_R$, $K_T$ | intrinsic constants and interaction factors |

### Effectors shift the T ⇌ R balance

In the concerted model a heterotropic effector acts through $L$. An inhibitor I that binds only T, at $m$ sites with dissociation constant $K_I$, multiplies every T weight by $(1 + [\mathrm{I}]/K_I)^m$; an activator A that binds only R multiplies every R weight by $(1 + [\mathrm{A}]/K_A)^m$. Both act as an apparent

$$L' = L\,\frac{(1 + [\mathrm{I}]/K_I)^m}{(1 + [\mathrm{A}]/K_A)^m}.$$

> [!tip] In plain words
> $L$ is the balance between T and R. The inhibitor multiplies it, tipping toward T; the activator divides it, tipping toward R. With two sites, an inhibitor concentration equal to $K_I$ and no activator, the factor is 2 squared: $L'$ is four times $L$.

Inhibitors raise $L'$ and move the substrate curve to higher concentrations; activators lower it and move the curve left. Neither touches the active site.

### Bio: feedback inhibition of a pathway

**Aspartate transcarbamoylase** (ATCase) catalyses the condensation of aspartate and carbamoyl phosphate into N-carbamoylaspartate, the committed step of pyrimidine nucleotide synthesis ([[Nucleotide Metabolism]]). CTP, an end product of the pathway, inhibits it; ATP activates it, so the pyrimidine supply rises when purines are abundant.[^berg10] The enzyme has two catalytic trimers and three regulatory dimers: separated, the catalytic subunits remain active but no longer respond to CTP, which shows that the effector binds a separate, regulatory site. Aspartate gives a sigmoidal rate curve; CTP stabilizes T and ATP stabilizes R.[^berg10]

```mermaid
flowchart LR
    S["aspartate +<br/>carbamoyl phosphate"] -->|"ATCase<br/>(committed step)"| C["N-carbamoyl-<br/>aspartate"]
    C --> U["... UMP → UTP"]
    U --> T["CTP"]
    T -. "inhibits (stabilizes T)" .-> S
    A["ATP (purine)"] -. "activates (stabilizes R)" .-> S
```

The same logic regulates other pathways at their committed steps ([[Glycolysis]], [[Metabolic Regulation]]).

## Advanced (L3)

### Linkage: allosteric effects are reciprocal

Let ligands L and E bind different sites of a protein P. Going from P to PLE by binding L first or E first must give the same free energy, because free energy is a state function ([[Gibbs Free Energy]]):

$$K_L \cdot K_{E|L} = K_E \cdot K_{L|E},$$

where $K_{L|E}$ is the dissociation constant of L when E is bound. If E lowers the affinity for L by a factor $f$, then L lowers the affinity for E by exactly the same factor. Hemoglobin shows both directions: H⁺ and CO₂ lower its oxygen affinity, so oxygen binding must release H⁺ (the Bohr effect, [[Le Chatelier's Principle]]); BPG binds deoxyhemoglobin preferentially, so oxygen binding expels BPG ([[Cooperativity]]). No mechanism is needed for the reciprocity, only thermodynamics.

> [!tip] In plain words
> Two roads lead from the bare protein to the protein carrying both ligands: L first or E first. They share start and end, so the products are equal. Three constants fix the fourth: 2 times 6 on one side, 3 times 4 on the other.

### Effectors change steepness as well as position

In the concerted model, cooperativity is largest at an intermediate $L$ ($L = c^{-n/2}$, [[Two-State Model#Exercises]]). An effector that moves $L'$ away from that optimum flattens the curve while shifting it (Worked example). The two classic models are also limiting cases of one scheme in which each subunit can be T or R in any combination: the concerted model keeps only all-T and all-R molecules, the sequential model only the molecules whose R subunits are exactly the bound ones.

### Feedback as a controller

End-product inhibition makes a pathway behave like a thermostat: when consumption rises, the product falls, the first enzyme is released from inhibition and flux rises; when consumption falls, the product accumulates and shuts the entry. The steeper the inhibition (an allosteric, cooperative enzyme), the tighter the product is held near its set point (Exercise 5, [[Feedback Loop]]).

## Mathematical representation

- Concerted model: $\theta(x) = \dfrac{x(1 + x)^{n-1} + Lcx(1 + cx)^{n-1}}{(1 + x)^n + L(1 + cx)^n}$, $x = [\mathrm{S}]/K_R$, $c = K_R/K_T < 1$; the fraction in R is $p_R = (1 + x)^n/[(1 + x)^n + L(1 + cx)^n]$.[^pboc7]
- Exclusive effectors: $L' = L(1 + [\mathrm{I}]/K_I)^m/(1 + [\mathrm{A}]/K_A)^m$.
- Simplest sequential model, a dimer whose second ligand binds $\sigma$ times more strongly than the first: $\mathcal{P} = 1 + 2x + \sigma x^2$, $\theta = (x + \sigma x^2)/\mathcal{P}$. Half saturation is at $x = 1/\sqrt\sigma$, where $n_H = 2\sqrt\sigma/(1 + \sqrt\sigma)$: from 0 ($\sigma \to 0$, negative) through 1 ($\sigma = 1$, independent) to 2 ($\sigma \to \infty$, all-or-none).
- Linkage: $K_L K_{E|L} = K_E K_{L|E}$.

## Computational representation

```python
import math

def mwc(x, L, c, n=4):
    """MWC fractional saturation; x = [S]/K_R, c = K_R/K_T, L = [T0]/[R0]."""
    num = x * (1 + x) ** (n - 1) + L * c * x * (1 + c * x) ** (n - 1)
    return num / ((1 + x) ** n + L * (1 + c * x) ** n)

def L_eff(L, inhibitor=0.0, K_I=1.0, activator=0.0, K_A=1.0, m=4):
    """Apparent L when an inhibitor binds only T and an activator only R (m sites each)."""
    return L * (1 + inhibitor / K_I) ** m / (1 + activator / K_A) ** m

def half_point(f, lo=1e-6, hi=1e6):
    for _ in range(200):
        mid = math.sqrt(lo * hi)
        lo, hi = (mid, hi) if f(mid) < 0.5 else (lo, mid)
    return lo

def hill_slope(f, x, h=1e-5):
    g = lambda u: math.log(f(u) / (1 - f(u)))
    return (g(x * math.exp(h)) - g(x * math.exp(-h))) / (2 * h)

L, c = 1000.0, 0.02          # invented MWC parameters
for label, Lp in (("no effector", L),
                  ("inhibitor = 3 K_I", L_eff(L, inhibitor=3)),
                  ("activator = 3 K_A", L_eff(L, activator=3))):
    f = lambda x, Lp=Lp: mwc(x, Lp, c)
    x50 = half_point(f)
    print(f"{label:18} L' = {Lp:10.3g}  S50 = {x50:6.2f} K_R  n_H(S50) = {hill_slope(f, x50):.2f}"
          f"  theta(5.48 K_R) = {f(5.48):.3f}")
```

Output:

```text
no effector        L' =      1e+03  S50 =   5.48 K_R  n_H(S50) = 2.66  theta(5.48 K_R) = 0.500
inhibitor = 3 K_I  L' =   2.56e+05  S50 =  25.15 K_R  n_H(S50) = 1.92  theta(5.48 K_R) = 0.102
activator = 3 K_A  L' =       3.91  S50 =   1.33 K_R  n_H(S50) = 1.40  theta(5.48 K_R) = 0.843
```

## Worked example

> [!example] An ATCase-like enzyme under its two effectors (invented MWC parameters)
> Four catalytic sites, $L = 1000$, $c = 0.02$; an inhibitor binds only T and an activator only R, each at four sites, both present at three times their dissociation constant.
> 1. **No effector**: half saturation at $[\mathrm{S}] = 5.48\,K_R$, Hill slope 2.66: strongly sigmoidal.
> 2. **Inhibitor** (a CTP-like end product): $L' = 1000 \times 4^4 = 2.56 \times 10^5$. The curve moves to $25.2\,K_R$; at the substrate level where the free enzyme was half saturated, saturation drops to 0.10.
> 3. **Activator** (an ATP-like signal): $L' = 1000/4^4 = 3.9$. Half saturation at $1.33\,K_R$; saturation at $5.48\,K_R$ rises to 0.84.
> 4. **Read it**: at a fixed substrate concentration, the effectors move activity from 10 % to 84 % of maximum without any change of $V_{max}$ or of the active site. Both also flatten the curve ($n_H$ 1.92 and 1.40), because they move $L'$ away from the most cooperative value $c^{-n/2} = 2500$.

## Common misconceptions

> [!warning] "Allosteric inhibitors are noncompetitive inhibitors"
> "Allosteric" describes where and how an effector binds; "noncompetitive" describes a kinetic pattern. In the concerted model above, a T-binding inhibitor raises the apparent $K$ for substrate and leaves $V_{max}$ unchanged, which looks competitive in a kinetic plot ([[Enzyme Inhibition]]).

> [!warning] "Allosteric means cooperative"
> Cooperativity is the homotropic case. Heterotropic regulation needs only two states with different affinities: in the concerted model with $n = 1$ there is no cooperativity at all, yet an effector that shifts $L$ still changes the substrate affinity.

> [!warning] "One of the two models must be the right one"
> They are idealized limits of the same scheme (Advanced). Fits to binding curves often cannot tell them apart; structures of intermediate states and negative cooperativity can.

## Exercises

> [!question] Exercise 1 (L2)
> Classify each effect as homotropic or heterotropic, activating or inhibiting: (a) O₂ on the other O₂ sites of hemoglobin; (b) 2,3-bisphosphoglycerate on hemoglobin's O₂ binding; (c) CTP on ATCase; (d) ATP on ATCase; (e) aspartate on ATCase.

> [!success]- Solution
> (a) Homotropic, activating (positive cooperativity). (b) Heterotropic, inhibiting: it stabilizes T ([[Cooperativity]]). (c) Heterotropic inhibitor, the end product: feedback inhibition. (d) Heterotropic activator. (e) Homotropic, activating: the substrate's sigmoidal kinetics.[^berg10]

> [!question] Exercise 2 (L2)
> Sketch the ATCase rate against aspartate concentration with no effector, with CTP and with ATP. What curve do the isolated catalytic trimers give, and how do they respond to CTP?

> [!success]- Solution
> Sigmoid without effector; CTP moves it right (more aspartate needed for the same rate), ATP moves it left; in the concerted picture all three approach the same maximal rate at very high aspartate. Isolated catalytic trimers are active but insensitive to CTP:[^berg10] the effector site sits on the regulatory subunits, and the switch that transmits its signal belongs to the whole complex.

> [!question] Exercise 3 (L2)
> For the sequential dimer $\mathcal{P} = 1 + 2x + \sigma x^2$, compute $n_H$ at half saturation for $\sigma$ = 0.01, 1, 10 and 100. Which values describe negative cooperativity?

> [!success]- Solution
> $n_H = 2\sqrt\sigma/(1 + \sqrt\sigma)$: 0.18, 1.00, 1.52 and 1.82. $\sigma < 1$ (the second ligand binds more weakly) gives $n_H < 1$: negative cooperativity, which the sequential model allows. Even with $\sigma = 100$ the dimer stays below 2, its number of sites.

> [!question] Exercise 4 (L3, Python)
> Show numerically that the concerted model never gives $n_H < 1$: draw 20,000 random parameter sets ($L$ from $10^{-4}$ to $10^8$, $c$ from $10^{-4}$ to 1, $n$ from 2 to 8, $x$ from $10^{-3}$ to $10^3$, log-uniform) and report the smallest Hill slope. Then explain why, using $n_H = \operatorname{Var}(N)/[n\theta(1 - \theta)]$.

> [!success]- Solution
> ```python
> import random
> random.seed(0)
> worst = min(
>     hill_slope(lambda x, L=L, c=c, n=n: mwc(x, L, c, n), 10 ** random.uniform(-3, 3))
>     for L, c, n in ((10 ** random.uniform(-4, 8), 10 ** random.uniform(-4, 0), random.randint(2, 8))
>                     for _ in range(20000)))
> print(f"min n_H = {worst:.4f}")   # min n_H = 1.0000
> ```
>
> Why: a molecule is in state $s$ (T or R) with probability $p_s$, and within a state its $n$ sites bind independently with saturation $\theta_s$, so $N$ given $s$ is binomial. By the law of total variance, $\operatorname{Var}(N) = \sum_s p_s\,n\theta_s(1 - \theta_s) + n^2\operatorname{Var}_s(\theta_s)$, while $n\theta(1 - \theta) = \sum_s p_s\,n\theta_s(1 - \theta_s) + n\operatorname{Var}_s(\theta_s)$ with $\theta = \sum_s p_s\theta_s$. Since $n^2 \ge n$, $\operatorname{Var}(N) \ge n\theta(1 - \theta)$ and $n_H \ge 1$, with equality only when both states have the same saturation. Mixing two independent-site states can only add variance: negative cooperativity needs interactions within a molecule, as in the sequential model.

> [!question] Exercise 5 (L3, Python)
> A pathway produces P at rate $V_{max}/(1 + (P/K_i)^h)$, the first enzyme being inhibited by P ($V_{max} = 10$, $K_i = 1$, $h = 4$, invented units), and P is consumed at rate $dP$. Find the steady-state $P$ and flux for demand $d$ = 1, 2, 4, with and without feedback (without: production fixed at $V_{max}$).

> [!success]- Solution
> ```python
> def steady_P(d, Vmax=10.0, Ki=1.0, h=4, feedback=True):
>     if not feedback:
>         return Vmax / d
>     lo, hi = 0.0, Vmax / d
>     for _ in range(100):
>         mid = (lo + hi) / 2
>         lo, hi = (mid, hi) if Vmax / (1 + (mid / Ki) ** h) > d * mid else (lo, mid)
>     return lo
>
> for d in (1.0, 2.0, 4.0):
>     p_fb, p_no = steady_P(d), steady_P(d, feedback=False)
>     print(f"d = {d}: feedback P = {p_fb:.3f} (flux {d * p_fb:.2f}); none P = {p_no:.2f} (flux {d * p_no:.0f})")
> # d = 1.0: feedback P = 1.533 (flux 1.53); none P = 10.00 (flux 10)
> # d = 2.0: feedback P = 1.299 (flux 2.60); none P = 5.00 (flux 10)
> # d = 4.0: feedback P = 1.074 (flux 4.29); none P = 2.50 (flux 10)
> ```
>
> With feedback, a fourfold rise in demand changes $P$ by only 30 % while the flux nearly triples: production follows consumption. Without feedback the pathway runs at full speed whatever the demand, and the product level swings fourfold.

## Mastery checklist

- [ ] 1 Recognized: I can define allosteric site, effector, homotropic and heterotropic effects, T and R states, and feedback inhibition.
- [ ] 2 Understood: I can compare the concerted and sequential models and explain ATCase regulation by CTP and ATP.
- [ ] 3 Practiced: I can compute MWC curves with effectors and Hill slopes of simple sequential models in Python.
- [ ] 4 Applied: I can write a rate law with effector terms for a pathway model and predict how a variant at an allosteric site or interface could act.
- [ ] 5 Explained: I can teach linkage reciprocity, why the concerted model cannot give negative cooperativity, and how feedback inhibition matches flux to demand.

## References

[^berg10]: [[Biochemistry (Berg)]], 5th ed. (2002), ch. 10 "Regulatory Strategies: Enzymes and Hemoglobin" (aspartate transcarbamoylase: committed step of pyrimidine synthesis, feedback inhibition by CTP and activation by ATP, catalytic and regulatory subunits, sigmoidal kinetics, T and R states; concerted and sequential models; allosteric proteins and effectors). Chapter number checked by web search for this note.
[^monod]: [[Monod 1965 - On the Nature of Allosteric Transitions - A Plausible Model]], *Journal of Molecular Biology* 12(1):88-118.
[^koshland]: [[Koshland 1966 - Comparison of Experimental Binding Data and Theoretical Models in Proteins Containing Subunits]], *Biochemistry* 5(1):365-385 (cited at article level).
[^os6]: [[Biology 2e (OpenStax)]], ch. 6 "Metabolism" (feedback inhibition).
[^jacob]: [[Jacob 1961 - Genetic Regulatory Mechanisms in the Synthesis of Proteins]], *Journal of Molecular Biology* 3:318-356 (repressor action controlled by small metabolites).
[^pboc7]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), ch. 7 "Two-State Systems: From Ion Channels to Cooperative Binding" (MWC models).
