---
aliases:
  - GNG
  - Glucose Synthesis
  - Cori Cycle
  - Néoglucogenèse
tags:
  - type/concept
  - domain/chemistry
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Glycolysis]]"
  - "[[Metabolic Pathway]]"
  - "[[ATP]]"
  - "[[Gibbs Free Energy]]"
  - "[[Allosteric Regulation]]"
  - "[[Citric Acid Cycle]]"
related:
  - "[[Metabolism]]"
  - "[[Cofactor]]"
  - "[[Oxidative Phosphorylation]]"
  - "[[Pentose Phosphate Pathway]]"
  - "[[Fatty Acid Metabolism]]"
  - "[[Metabolic Regulation]]"
  - "[[Cell Signaling]]"
  - "[[Endocrine System]]"
  - "[[Stoichiometric Matrix]]"
  - "[[Flux Balance Analysis]]"
projects: []
sources:
  - "[[Biochemistry (Berg)]]"
  - "[[Lehninger Principles of Biochemistry (Nelson)]]"
  - "[[MIT 5.07SC - Biological Chemistry I]]"
  - "[[KEGG]]"
  - "[[ExplorEnz]]"
  - "[[Orth 2010 - What Is Flux Balance Analysis]]"
---

# Gluconeogenesis

> [!abstract]
> Gluconeogenesis makes new glucose from pyruvate and smaller precursors (lactate, amino acids, glycerol). It reuses the seven reversible steps of glycolysis and bypasses the three irreversible ones with different enzymes, so that the liver can feed the brain during fasting and the two opposite pathways can be switched on and off reciprocally.

## Definition

**Gluconeogenesis** is the synthesis of glucose from noncarbohydrate precursors, chiefly lactate, amino acids and glycerol, which enter as pyruvate, oxaloacetate or dihydroxyacetone phosphate.[^berg] It takes place mainly in the liver, with a small contribution from the kidney.[^berg] It is not [[Glycolysis]] run backward: of the ten glycolytic steps, seven are near equilibrium and are shared, while the three strongly exergonic ones (hexokinase, phosphofructokinase, pyruvate kinase) are replaced by **bypass** reactions catalyzed by other enzymes.[^berg][^lehninger]

## Why it matters

- **Glucose supply.** The brain uses about 120 g of glucose a day, most of the roughly 160 g the body needs, while body fluids hold about 20 g and readily available glycogen about 190 g: after about a day of fasting, blood glucose depends on gluconeogenesis.[^berg]
- **One map, two directions.** [[KEGG]] draws glycolysis and gluconeogenesis on one reference map ("Glycolysis / Gluconeogenesis"); the bypass enzymes, with their own EC numbers, are what tell the directions apart when a genome or an expression profile is mapped onto it.[^kegg][^explorenz]
- **Directionality in models.** In constraint-based models, irreversible reactions get a lower flux bound of 0, so gluconeogenic flux must use the bypass reactions; a reconstruction that marks an irreversible glycolytic step reversible can make glucose for free ([[Flux Balance Analysis]]).[^orth]
- **Tissue specificity.** Glucose 6-phosphatase is present in liver and kidney but not in muscle or brain, so only the former release free glucose into the blood.[^berg] Expression data of the bypass enzymes across tissues should reflect this division of labor ([[Gene Expression]]).

## Core (L2)

### The pathway and its three bypasses

```mermaid
flowchart TB
  GLC["Glucose"]
  G6P["Glucose 6-phosphate"]
  F6P["Fructose 6-phosphate"]
  FBP["Fructose 1,6-bisphosphate"]
  TP["2 triose phosphates (GAP, DHAP)"]
  PEP["2 phosphoenolpyruvate"]
  PYR["2 pyruvate"]
  OAA["2 oxaloacetate<br/>(mitochondrial matrix)"]
  GLC -->|"hexokinase (ATP)"| G6P
  G6P -.->|"glucose 6-phosphatase (ER)"| GLC
  G6P <-->|"phosphoglucose isomerase"| F6P
  F6P -->|"PFK-1 (ATP)"| FBP
  FBP -.->|"fructose 1,6-bisphosphatase"| F6P
  FBP <-->|"aldolase, triose phosphate isomerase"| TP
  TP <-->|"GAPDH, PGK, mutase, enolase<br/>(uphill: 2 ATP, 2 NADH)"| PEP
  PEP -->|"pyruvate kinase"| PYR
  PYR -.->|"pyruvate carboxylase (ATP, biotin)"| OAA
  OAA -.->|"exported as malate;<br/>PEPCK (GTP)"| PEP
```

Solid arrows: glycolysis only; dashed: gluconeogenesis only; double arrows: shared.

| Glycolytic step | Bypass enzyme (EC) | Location | Cost per glucose |
|---|---|---|---|
| Pyruvate kinase (2.7.1.40) | Pyruvate carboxylase (6.4.1.1), then PEP carboxykinase, PEPCK (4.1.1.32) | mitochondrial matrix, then cytosol | 2 ATP + 2 GTP |
| Phosphofructokinase-1 (2.7.1.11) | Fructose 1,6-bisphosphatase (3.1.3.11) | cytosol | none (hydrolysis) |
| Hexokinase (2.7.1.1) | Glucose 6-phosphatase (3.1.3.9) | lumen of the endoplasmic reticulum | none (hydrolysis) |

EC numbers from the IUBMB list;[^explorenz] enzymes and locations from Berg.[^berg]

1. **Pyruvate → phosphoenolpyruvate** takes two steps and two high-energy phosphates. **Pyruvate carboxylase**, a biotin enzyme ([[Cofactor]]), carboxylates pyruvate to oxaloacetate in the matrix at the cost of one ATP; it is active only when **acetyl-CoA** is present, which signals that the cell has fuel to spare.[^berg] Oxaloacetate cannot cross the inner mitochondrial membrane, so it is reduced to malate, exported, and reoxidized in the cytosol, which also delivers NADH where the glyceraldehyde 3-phosphate dehydrogenase step needs it.[^berg] **PEPCK** then decarboxylates and phosphorylates oxaloacetate with GTP.[^berg] The carboxylation followed by decarboxylation is how the cell activates pyruvate: CO₂ goes in and comes back out.
2. **Fructose 1,6-bisphosphate → fructose 6-phosphate**: a simple hydrolysis of the 1-phosphate, the main control point.[^berg]
3. **Glucose 6-phosphate → glucose**: hydrolysis inside the endoplasmic reticulum, after which glucose leaves the cell.[^berg]

### Stoichiometry and energetics

Summing the reactions (Computational representation):[^berg]

$$\mathrm{2\,pyruvate + 4\,ATP + 2\,GTP + 2\,NADH + 6\,H_2O \to glucose + 4\,ADP + 2\,GDP + 6\,P_i + 2\,NAD^+ + 2\,H^+}$$

with $\Delta G^{\circ\prime} = -38$ kJ/mol, while the simple reversal of glycolysis, which would consume only 2 ATP, has $\Delta G^{\circ\prime} = +84$ kJ/mol.[^berg] The four extra high-energy phosphates make the difference (Worked example). Making one glucose from pyruvate costs 6 ATP equivalents plus 2 NADH; glycolysis gives back only 2 ATP.

> [!tip] In plain words
> Two pyruvates of three carbons are joined into one glucose of six. The price is six high-energy phosphates (four from ATP, two from GTP), which come out as six free phosphates, and two NADH, which supply electrons.

### Precursors

- **Lactate**, made by active muscle and red blood cells, returns to the liver, is oxidized to pyruvate and becomes glucose, which returns to the muscle: the **Cori cycle**.[^berg]
- **Amino acids** (mainly alanine, from muscle protein) give pyruvate or citric acid cycle intermediates, which become oxaloacetate ([[Amino Acid Metabolism]]).[^berg]
- **Glycerol**, released by the hydrolysis of triacylglycerols, enters as dihydroxyacetone phosphate (Exercise 4).[^berg]
- **Not even-chain fatty acids** in animals: their carbons enter the citric acid cycle as acetyl-CoA, and pyruvate dehydrogenase is irreversible, so there is no net route from acetyl-CoA to oxaloacetate ([[Fatty Acid Metabolism]]).[^berg]

### Reciprocal regulation

Glycolysis and gluconeogenesis are regulated so that, at each bypass, when one direction is active the other is mostly off.[^berg]

| Control point | Glycolytic enzyme | Gluconeogenic enzyme |
|---|---|---|
| F6P ⇄ F1,6BP | PFK-1: activated by AMP and fructose 2,6-bisphosphate; inhibited by ATP, citrate, H⁺ | FBPase-1: inhibited by AMP and fructose 2,6-bisphosphate; activated by citrate |
| PEP ⇄ pyruvate | Pyruvate kinase: activated by fructose 1,6-bisphosphate; inhibited by ATP and alanine; inactivated by phosphorylation in liver | Pyruvate carboxylase: activated by acetyl-CoA. PEPCK: inhibited by ADP |

Effectors from Berg.[^berg] The logic: AMP (low energy) and fructose 2,6-bisphosphate push toward glycolysis; citrate and acetyl-CoA (abundant fuel and biosynthetic precursors) push toward gluconeogenesis.

**Hormones through fructose 2,6-bisphosphate.** In liver, the level of fructose 2,6-bisphosphate is set by a bifunctional enzyme with a kinase domain (PFK-2, which makes it) and a phosphatase domain (FBPase-2, which destroys it). In fasting, glucagon raises cAMP, protein kinase A phosphorylates the enzyme, the phosphatase becomes active and the kinase inactive: fructose 2,6-bisphosphate falls, PFK-1 slows and FBPase-1 is released. Insulin, after a meal, does the opposite.[^berg] The same phosphorylation inactivates liver pyruvate kinase ([[Cell Signaling]], [[Endocrine System]]).[^berg] Over hours, hormones also change the amounts of the enzymes by acting on transcription, for example of PEPCK.[^berg]

## Advanced (L3)

- **Substrate cycles.** If PFK-1 and FBPase-1 were both fully active, their sum would only hydrolyze ATP (Computational representation). Such cycles run at low rates; they amplify regulatory signals and can generate heat.[^berg] The Mathematical representation quantifies the amplification.
- **Muscle versus liver.** Muscle lacks glucose 6-phosphatase: its glycogen fuels its own glycolysis, and it exports lactate and alanine, not glucose. Liver turns them back into glucose. The Cori cycle thus moves part of the metabolic burden of muscle to the liver, at a net cost of 4 ATP equivalents per turn (Exercise 2).[^berg]
- **Plants and bacteria can use fat.** The glyoxylate cycle bypasses the two decarboxylations of the citric acid cycle and converts two acetyl-CoA into one four-carbon unit, so these organisms make glucose from fatty acids.[^berg] It depends on two enzymes that animals lack, isocitrate lyase and malate synthase;[^berg] finding their genes in a genome suggests that the organism can grow on acetate or fat ([[Microbial Metabolism]]).
- **Integration.** Which organ makes glucose, and when, is the subject of [[Metabolic Regulation]].[^507]

## Mathematical representation

**Net reaction.** For reactions $j$ with stoichiometric column $s_j$ (consumed negative, produced positive) used $m_j$ times, the pathway's net reaction is $\sum_j m_j s_j$; internal intermediates cancel ([[Stoichiometric Matrix]]). Free energies add the same way: $\Delta G^{\circ\prime}_{\text{net}} = \sum_j m_j \Delta G^{\circ\prime}_j$ ([[Gibbs Free Energy]]).

**Substrate cycle amplification.** Let $v_f$ (for example PFK-1) and $v_b$ (FBPase-1) be the opposing rates, $J = v_f - v_b$ the net flux. If a signal changes $v_f$ by $+x$ and $v_b$ by $-x$ (relative), the new net flux is $v_f(1+x) - v_b(1-x) = J + x(v_f + v_b)$, a relative change of

$$\frac{\Delta J}{J} = x\,\frac{v_f + v_b}{v_f - v_b}.$$

> [!tip] In plain words
> The net flow is a small difference between two large opposite flows, so small changes in each weigh heavily on it. With flows of 100 and 90, the net is 10 and the sum 190: a 1 % signal becomes a 19 % change.

Without cycling ($v_b = 0$), the factor is 1. With $v_b$ close to $v_f$, a small signal produces a large change of net flux; the price is ATP hydrolyzed at rate $v_b$.

## Computational representation

Pathways as lists of reactions, each a dictionary of coefficients; the net reaction is a weighted sum:

```python
from collections import Counter

def combine(*terms):
    """Net reaction of a pathway: sum of (multiplicity, reaction) pairs.
    A reaction is a dict species -> coefficient (consumed < 0, produced > 0)."""
    net = Counter()
    for mult, rxn in terms:
        for species, coeff in rxn.items():
            net[species] += mult * coeff
    return {s: c for s, c in net.items() if c != 0}

def show(net):
    fmt = lambda s, c: s if c == 1 else f"{c:g} {s}"
    left = " + ".join(fmt(s, -c) for s, c in net.items() if c < 0)
    right = " + ".join(fmt(s, c) for s, c in net.items() if c > 0)
    return f"{left} -> {right}"

R = {  # H+ omitted; gluconeogenic direction
    "pyruvate carboxylase": {"pyruvate": -1, "CO2": -1, "ATP": -1, "H2O": -1, "OAA": 1, "ADP": 1, "Pi": 1},
    "PEPCK":               {"OAA": -1, "GTP": -1, "PEP": 1, "GDP": 1, "CO2": 1},
    "enolase (reverse)":   {"PEP": -1, "H2O": -1, "2PG": 1},
    "PGM (reverse)":       {"2PG": -1, "3PG": 1},
    "PGK (reverse)":       {"3PG": -1, "ATP": -1, "1,3BPG": 1, "ADP": 1},
    "GAPDH (reverse)":     {"1,3BPG": -1, "NADH": -1, "GAP": 1, "NAD+": 1, "Pi": 1},
    "TPI (reverse)":       {"GAP": -1, "DHAP": 1},
    "aldolase (reverse)":  {"GAP": -1, "DHAP": -1, "F1,6BP": 1},
    "FBPase":              {"F1,6BP": -1, "H2O": -1, "F6P": 1, "Pi": 1},
    "PGI (reverse)":       {"F6P": -1, "G6P": 1},
    "G6Pase":              {"G6P": -1, "H2O": -1, "glucose": 1, "Pi": 1},
    "PFK-1":               {"F6P": -1, "ATP": -1, "F1,6BP": 1, "ADP": 1},
}
TWICE = ["pyruvate carboxylase", "PEPCK", "enolase (reverse)", "PGM (reverse)",
         "PGK (reverse)", "GAPDH (reverse)"]
ONCE = ["TPI (reverse)", "aldolase (reverse)", "FBPase", "PGI (reverse)", "G6Pase"]
gng = combine(*[(2, R[r]) for r in TWICE], *[(1, R[r]) for r in ONCE])
print(show(gng))
print("futile cycle:", show(combine((1, R["PFK-1"]), (1, R["FBPase"]))))
print("dG0' (kJ/mol):", 84 - 4 * 30.5)

def amplification(v_forward, v_backward):
    """Fold change of the net flux when v_forward and v_backward change by +x and -x (relative)."""
    return (v_forward + v_backward) / (v_forward - v_backward)

for vf, vb in [(10, 0), (10, 5), (10, 9)]:
    print(f"vf={vf}, vb={vb}: net {vf - vb}, 1 % signal -> {amplification(vf, vb):.0f} % change in net flux")
```

```text
2 pyruvate + 4 ATP + 6 H2O + 2 GTP + 2 NADH -> 4 ADP + 6 Pi + 2 GDP + 2 NAD+ + glucose
futile cycle: ATP + H2O -> ADP + Pi
dG0' (kJ/mol): -38.0
vf=10, vb=0: net 10, 1 % signal -> 1 % change in net flux
vf=10, vb=5: net 5, 1 % signal -> 3 % change in net flux
vf=10, vb=9: net 1, 1 % signal -> 19 % change in net flux
```

The computed net reaction reproduces the textbook equation (H⁺ omitted), and every intermediate cancels. The rates in the last loop are invented. In a model, `R` would be columns of $S$ and the multiplicities a flux vector $v$ ([[Flux Balance Analysis]]).

## Worked example

> [!example] Why gluconeogenesis is favorable and reversed glycolysis is not
> 1. **Reversed glycolysis**: 2 pyruvate + 2 ATP + 2 NADH + 2 H₂O → glucose + 2 ADP + 2 Pᵢ + 2 NAD⁺, $\Delta G^{\circ\prime} = +84$ kJ/mol.[^berg]
> 2. **Gluconeogenesis** uses 4 ATP + 2 GTP = 6 nucleoside triphosphates per glucose, against 2 ATP for the reversal: it hydrolyzes 4 more phosphoanhydride bonds, the price of going around pyruvate kinase through pyruvate carboxylase (2 ATP) and PEPCK (2 GTP).
> 3. Each hydrolysis contributes about −30.5 kJ/mol ([[ATP]]): $84 - 4 \times 30.5 = -38$ kJ/mol, the value given by Berg.[^berg]
> 4. **Lesson**: the bypasses do not change the overall chemistry (pyruvate to glucose); they add ATP hydrolysis to the sum, which turns an uphill path into a downhill one.

## Common misconceptions

> [!warning] "Gluconeogenesis is glycolysis in reverse"
> Seven steps are shared, but the three irreversible steps are bypassed by different enzymes, in part in other compartments (mitochondrion, endoplasmic reticulum). That is what makes both directions favorable and separately controllable.[^berg]

> [!warning] "Fat can be turned into glucose"
> In animals only the glycerol part of a triacylglycerol (and the propionyl end of odd-chain fatty acids) gives net glucose. Acetyl-CoA from even-chain fatty acids cannot, because pyruvate dehydrogenase is irreversible and the citric acid cycle releases two CO₂ for each acetyl group that enters.[^berg]

> [!warning] "Muscle glycogen keeps blood glucose up"
> Muscle has no glucose 6-phosphatase, so its glycogen serves only the muscle; blood glucose comes from the liver (and kidney).[^berg]

## Exercises

> [!question] Exercise 1 (L2)
> List the three bypasses, the enzyme(s) of each, their compartment and the nucleotide they consume. Why does oxaloacetate leave the mitochondrion as malate?

> [!success]- Solution
> Pyruvate → oxaloacetate (pyruvate carboxylase, matrix, ATP) → PEP (PEPCK, cytosol, GTP); fructose 1,6-bisphosphate → fructose 6-phosphate (FBPase-1, cytosol, none); glucose 6-phosphate → glucose (glucose 6-phosphatase, endoplasmic reticulum, none). The inner membrane has no oxaloacetate carrier; malate can cross, and reoxidizing it in the cytosol produces the NADH needed by the reversed glyceraldehyde 3-phosphate dehydrogenase step.

> [!question] Exercise 2 (L2)
> One turn of the Cori cycle takes one glucose to 2 lactate in muscle and 2 lactate back to glucose in liver. What is its net cost in ATP equivalents, and who pays?

> [!success]- Solution
> Muscle: glycolysis to lactate gains 2 ATP (the NADH is recycled by lactate dehydrogenase). Liver: lactate → pyruvate makes 2 NADH, which pay for the GAPDH step; gluconeogenesis spends 4 ATP + 2 GTP = 6. Net: 6 − 2 = 4 ATP equivalents per turn, paid by the liver, whose ATP comes from oxidizing other fuels (largely fatty acids).

> [!question] Exercise 3 (L2)
> A person has fasted overnight and glucagon rises. Predict, in the liver: cAMP; the activity of PFK-2 and FBPase-2; fructose 2,6-bisphosphate; PFK-1; FBPase-1; pyruvate kinase; and the net direction of flux.

> [!success]- Solution
> cAMP up; protein kinase A phosphorylates the bifunctional enzyme: PFK-2 down, FBPase-2 up; fructose 2,6-bisphosphate falls; PFK-1 loses its main activator and slows, FBPase-1 loses its inhibitor and speeds up; liver pyruvate kinase is phosphorylated and less active, so PEP is not wasted to pyruvate. Net: gluconeogenesis, glucose exported to the blood.

> [!question] Exercise 4 (L3, Python)
> Glycerol enters gluconeogenesis through glycerol kinase (glycerol + ATP → glycerol 3-phosphate + ADP) and glycerol 3-phosphate dehydrogenase (glycerol 3-phosphate + NAD⁺ → DHAP + NADH). With `combine`, compute the net reaction for glucose from 2 glycerol and compare its cost with glucose from 2 pyruvate.

> [!success]- Solution
> ```python
> R["glycerol kinase"] = {"glycerol": -1, "ATP": -1, "G3P": 1, "ADP": 1}
> R["G3P dehydrogenase"] = {"G3P": -1, "NAD+": -1, "DHAP": 1, "NADH": 1}
> R["TPI (forward)"] = {"DHAP": -1, "GAP": 1}
> from_glycerol = combine((2, R["glycerol kinase"]), (2, R["G3P dehydrogenase"]), (1, R["TPI (forward)"]),
>                         (1, R["aldolase (reverse)"]), (1, R["FBPase"]), (1, R["PGI (reverse)"]),
>                         (1, R["G6Pase"]))
> print(show(from_glycerol))
> ```
> ```text
> 2 glycerol + 2 ATP + 2 NAD+ + 2 H2O -> 2 ADP + 2 NADH + 2 Pi + glucose
> ```
> Glycerol is more reduced than pyruvate: it enters above the GAPDH step, costs 2 ATP instead of 6 NTP, and yields 2 NADH instead of consuming 2. Only the hexose bypasses (FBPase-1, glucose 6-phosphatase) are needed.

> [!question] Exercise 5 (L3, Python)
> PFK-1 runs at 10 and FBPase-1 at 9 (arbitrary units, invented). A signal raises PFK-1 and lowers FBPase-1 by the same fraction $x$. Compute the new net flux for $x$ = 1 % and 10 %, and the rate of ATP hydrolysis by the cycle. What does the cell gain and lose?

> [!success]- Solution
> ```python
> vf, vb = 10, 9
> for x in (0.01, 0.10):
>     new = vf * (1 + x) - vb * (1 - x)
>     print(f"signal {x:.0%}: net flux {vf - vb} -> {new:.2f} ({new / (vf - vb):.2f}x), ATP burned {vb * (1 - x):.1f}")
> ```
> ```text
> signal 1%: net flux 1 -> 1.19 (1.19x), ATP burned 8.9
> signal 10%: net flux 1 -> 2.90 (2.90x), ATP burned 8.1
> ```
> A 10 % signal nearly triples the net glycolytic flux (amplification factor $(10 + 9)/(10 - 9) = 19$), a sensitivity no single enzyme with ordinary kinetics provides. The cost is about 9 ATP hydrolyzed per unit time for a net flux of 1, released as heat.

## Mastery checklist

- [ ] 1 Recognized: I can define gluconeogenesis, name its precursors and its three bypasses.
- [ ] 2 Understood: I can explain why the bypasses are needed thermodynamically and how fructose 2,6-bisphosphate and glucagon switch the liver between glycolysis and gluconeogenesis.
- [ ] 3 Practiced: I can derive the net equation and its energy cost, by hand and with a stoichiometric sum in Python.
- [ ] 4 Applied: I located the bypass enzymes on the KEGG glycolysis/gluconeogenesis map for two organisms, or checked their reversibility bounds in a metabolic model.
- [ ] 5 Explained: I can teach reciprocal regulation, substrate cycles and why animals cannot make glucose from even-chain fatty acids.

## References

[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of glycolysis and gluconeogenesis (precursors, liver and kidney as sites, the brain's glucose requirement and body glucose reserves; pyruvate carboxylase with biotin and its activation by acetyl-CoA, export of oxaloacetate as malate, PEPCK with GTP, fructose 1,6-bisphosphatase, glucose 6-phosphatase in the endoplasmic reticulum and its absence from muscle and brain; net equation and $\Delta G^{\circ\prime}$ of −38 versus +84 kJ/mol; reciprocal regulation by AMP, citrate, fructose 2,6-bisphosphate, ATP, alanine, acetyl-CoA and ADP; the bifunctional PFK-2/FBPase-2 controlled by glucagon and insulin; phosphorylation of liver pyruvate kinase; hormonal control of enzyme amounts; substrate cycles; the Cori cycle), of amino acid degradation and of fatty acid metabolism (no net glucose from even-chain fatty acids in animals; glycerol), and of the glyoxylate cycle.
[^lehninger]: [[Lehninger Principles of Biochemistry (Nelson)]], 8th ed. (2021), treatment of gluconeogenesis as a pathway that shares the reversible steps of glycolysis and bypasses the irreversible ones (chapter number not verified).
[^507]: [[MIT 5.07SC - Biological Chemistry I]], modules on carbohydrate metabolism (gluconeogenesis) and on regulation.
[^kegg]: [[KEGG]], reference pathway maps (glycolysis and gluconeogenesis on one map) with enzymes linked to genes per organism.
[^explorenz]: [[ExplorEnz]], the IUBMB Enzyme List: EC numbers of the glycolytic and gluconeogenic enzymes.
[^orth]: [[Orth 2010 - What Is Flux Balance Analysis]], *Nature Biotechnology* (stoichiometric matrix, $Sv = 0$, flux bounds).
