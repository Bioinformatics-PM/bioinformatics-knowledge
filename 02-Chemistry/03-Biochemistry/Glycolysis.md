---
aliases:
  - Embden-Meyerhof Pathway
  - Embden-Meyerhof-Parnas Pathway
  - Glycolytic Pathway
  - Glycolyse
tags:
  - type/concept
  - domain/chemistry
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Metabolism]]"
  - "[[Metabolic Pathway]]"
  - "[[ATP]]"
  - "[[Enzyme]]"
  - "[[Carbohydrate]]"
  - "[[Gibbs Free Energy]]"
  - "[[Cofactor]]"
related:
  - "[[Citric Acid Cycle]]"
  - "[[Gluconeogenesis]]"
  - "[[Pentose Phosphate Pathway]]"
  - "[[Oxidative Phosphorylation]]"
  - "[[Allosteric Regulation]]"
  - "[[Michaelis-Menten Kinetics]]"
  - "[[Metabolic Regulation]]"
  - "[[Mitochondrion]]"
  - "[[Isotope]]"
  - "[[Flux Balance Analysis]]"
projects: []
sources:
  - "[[Biochemistry (Berg)]]"
  - "[[Lehninger Principles of Biochemistry (Nelson)]]"
  - "[[Biology 2e (OpenStax)]]"
  - "[[MIT 5.07SC - Biological Chemistry I]]"
  - "[[ExplorEnz]]"
  - "[[KEGG]]"
---

# Glycolysis

> [!abstract]
> Glycolysis splits one glucose (six carbons) into two pyruvates (three carbons each) in ten enzyme steps in the cytosol, paying 2 ATP up front and earning 4 back, with 2 NADH on the side; it works with or without oxygen, as long as the NADH is recycled.

## Definition

**Glycolysis** is the sequence of ten enzyme-catalyzed reactions that converts one molecule of glucose into two molecules of pyruvate, with a net production of 2 ATP and 2 NADH.[^berg][^os-resp] It takes place in the cytosol and does not require oxygen.[^os-resp][^lehninger] Its net equation is[^berg]

$$\text{glucose} + 2\,\mathrm{P_i} + 2\,\mathrm{ADP} + 2\,\mathrm{NAD^+} \rightarrow 2\,\text{pyruvate} + 2\,\mathrm{ATP} + 2\,\mathrm{NADH} + 2\,\mathrm{H^+} + 2\,\mathrm{H_2O}.$$

> [!tip] In plain words
> One six-carbon glucose is split into two three-carbon pyruvates. On the way, two ADP are recharged into two ATP, and electrons taken from the glucose turn two NAD⁺ into two NADH. Oxygen gas appears on neither side.

## Why it matters

- **The reference pathway map.** KEGG's `map00010` (glycolysis and gluconeogenesis) is where most people first read a pathway map and check which of an organism's genes fill each EC box ([[Metabolic Pathway]], [[Gene Annotation]]).[^kegg]
- **Flux models.** Glycolysis is the backbone of central carbon metabolism in every [[Genome-Scale Metabolic Model]]; its ATP and NAD⁺ bookkeeping is exactly what [[Flux Balance Analysis]] enforces (Computational representation).
- **Regulation and disease.** Its control points (hexokinase, phosphofructokinase, pyruvate kinase) are textbook examples of [[Allosteric Regulation]] and isozymes, and the hub that connects sugars to the [[Citric Acid Cycle]], [[Gluconeogenesis]] and the [[Pentose Phosphate Pathway]].

## Core (L2)

### Ten steps in two phases

| # | Reaction | Enzyme (EC) | ATP | NADH |
|---:|---|---|---:|---:|
| 1 | glucose + ATP → glucose 6-phosphate + ADP | hexokinase (2.7.1.1) | −1 | |
| 2 | glucose 6-phosphate ⇌ fructose 6-phosphate | phosphoglucose isomerase (5.3.1.9) | | |
| 3 | fructose 6-phosphate + ATP → fructose 1,6-bisphosphate + ADP | phosphofructokinase (2.7.1.11) | −1 | |
| 4 | fructose 1,6-bisphosphate ⇌ DHAP + glyceraldehyde 3-phosphate | aldolase (4.1.2.13) | | |
| 5 | DHAP ⇌ glyceraldehyde 3-phosphate | triose phosphate isomerase (5.3.1.1) | | |
| 6 | glyceraldehyde 3-phosphate + Pi + NAD⁺ ⇌ 1,3-bisphosphoglycerate + NADH + H⁺ | glyceraldehyde 3-phosphate dehydrogenase (1.2.1.12) | | +1 (×2) |
| 7 | 1,3-bisphosphoglycerate + ADP ⇌ 3-phosphoglycerate + ATP | phosphoglycerate kinase (2.7.2.3) | +1 (×2) | |
| 8 | 3-phosphoglycerate ⇌ 2-phosphoglycerate | phosphoglycerate mutase (5.4.2.11 or 5.4.2.12) | | |
| 9 | 2-phosphoglycerate ⇌ phosphoenolpyruvate + H₂O | enolase (4.2.1.11) | | |
| 10 | phosphoenolpyruvate + ADP → pyruvate + ATP | pyruvate kinase (2.7.1.40) | +1 (×2) | |

Reactions and enzymes follow Berg;[^berg] EC numbers are from the IUBMB list.[^explorenz] DHAP is dihydroxyacetone phosphate. Steps 6 to 10 run twice per glucose, once for each triose.

```mermaid
flowchart TD
  G["glucose (6C)"] -->|"1 hexokinase: -ATP"| G6P["glucose 6-P"]
  G6P -->|"2 isomerase"| F6P["fructose 6-P"]
  F6P -->|"3 phosphofructokinase: -ATP<br/>committed step"| FBP["fructose 1,6-bisP"]
  FBP -->|"4 aldolase"| DHAP["DHAP (3C)"]
  FBP -->|"4 aldolase"| GAP["glyceraldehyde 3-P (3C)"]
  DHAP -->|"5 triose phosphate isomerase"| GAP
  GAP -->|"6 dehydrogenase: +NADH"| BPG["1,3-bisphosphoglycerate"]
  BPG -->|"7 kinase: +ATP"| PG3["3-phosphoglycerate"]
  PG3 -->|"8 mutase"| PG2["2-phosphoglycerate"]
  PG2 -->|"9 enolase"| PEP["phosphoenolpyruvate"]
  PEP -->|"10 pyruvate kinase: +ATP"| PYR["pyruvate (3C)"]
  classDef reg fill:#fde68a,stroke:#b45309,color:#1f2937
  class G6P,FBP,PYR reg
```

Shaded: products of the three regulated, essentially irreversible steps.

1. **Preparatory phase (steps 1 to 5)**: glucose is trapped in the cell by phosphorylation, isomerized, phosphorylated again and split into two interconvertible trioses. Cost: 2 ATP.[^berg][^os-resp]
2. **Payoff phase (steps 6 to 10)**, twice: oxidation of the aldehyde by NAD⁺ is coupled to the formation of an acyl phosphate (1,3-bisphosphoglycerate), whose high phosphoryl-transfer potential makes ATP directly; dehydration by enolase creates phosphoenolpyruvate, the second ATP donor. Gain: 4 ATP and 2 NADH.[^berg] Making ATP from a phosphorylated substrate in this way is **substrate-level phosphorylation**, as opposed to [[Oxidative Phosphorylation]].[^os-resp]

**Yield per glucose: 2 ATP net (4 made − 2 spent) and 2 NADH.**[^berg][^os-resp]

### Regulated steps

Steps 1, 3 and 10 have large negative free-energy changes in cells; they are essentially irreversible and are where the pathway is controlled.[^berg][^507] Gluconeogenesis bypasses exactly these three steps with other enzymes ([[Gluconeogenesis]]).

| Enzyme | Activated by | Inhibited by |
|---|---|---|
| Phosphofructokinase (main control point, committed step) | AMP, fructose 2,6-bisphosphate | ATP (high energy charge), citrate, H⁺ |
| Hexokinase | | its product, glucose 6-phosphate |
| Pyruvate kinase | fructose 1,6-bisphosphate (feedforward) | ATP, alanine; the liver isozyme also by phosphorylation |

Sources: Berg.[^berg] The logic: phosphofructokinase reads the energy state of the cell (ATP high: slow down; AMP high: speed up) and, through citrate, the state of the [[Citric Acid Cycle]]. Its inhibition raises glucose 6-phosphate, which inhibits hexokinase, so control propagates upstream ([[Allosteric Regulation]]).[^berg]

### The fates of pyruvate

Glycolysis consumes NAD⁺ at step 6, and the cell's NAD⁺ pool is small, so NADH must be reoxidized for glycolysis to continue ([[Cofactor]]).[^berg][^os-resp] What happens to pyruvate decides how:

```mermaid
flowchart LR
  P["pyruvate"] -->|"aerobic: pyruvate dehydrogenase<br/>(mitochondrion)"| A["acetyl-CoA + CO2<br/>to the citric acid cycle"]
  P -->|"anaerobic, muscle and many bacteria:<br/>lactate dehydrogenase, NADH to NAD+"| L["lactate"]
  P -->|"anaerobic, yeast: pyruvate decarboxylase,<br/>alcohol dehydrogenase, NADH to NAD+"| E["ethanol + CO2"]
  P -->|"pyruvate carboxylase (biotin)"| O["oxaloacetate<br/>(gluconeogenesis, anaplerosis)"]
  P -->|"transamination (PLP)"| AL["alanine"]
```

- **With oxygen**, NADH electrons go to O₂ through the respiratory chain, and pyruvate enters the mitochondrion, where it is oxidized to acetyl-CoA ([[Citric Acid Cycle]], [[Oxidative Phosphorylation]]).[^berg][^os-resp]
- **Without oxygen**, reduction of pyruvate to lactate, or to ethanol in yeast, regenerates NAD⁺: this is **fermentation**, which yields only the 2 ATP of glycolysis.[^berg][^os-resp]
- Pyruvate is also carboxylated to oxaloacetate and transaminated to alanine, linking glycolysis to [[Gluconeogenesis]] and amino acid metabolism.[^berg]

## Advanced (L3)

- **Isozymes tune control by tissue.** Liver glucokinase, unlike hexokinase, has a much higher $K_M$ for glucose and is not inhibited by glucose 6-phosphate, so the liver takes up glucose in proportion to blood glucose ([[Michaelis-Menten Kinetics]]).[^berg] In the liver, fructose 2,6-bisphosphate, made by a bifunctional kinase-phosphatase under hormonal control, switches between glycolysis and gluconeogenesis ([[Metabolic Regulation]]).[^berg]
- **Near-equilibrium versus regulated steps.** Seven steps operate close to equilibrium and run in both directions in glycolysis and gluconeogenesis; only steps far from equilibrium can serve as valves (Mathematical representation, [[Metabolic Pathway]]).[^berg][^lehninger]
- **Other entry points.** Glycogen enters as glucose 1-phosphate, skipping the hexokinase ATP (Exercise 4); fructose and galactose are converted into glycolytic intermediates.[^berg]
- **Annotation across genomes.** On organism-specific KEGG maps an empty box is a hypothesis (missed annotation, non-homologous enzyme, or true absence), not a fact; phosphoglycerate mutase, with two unrelated enzyme entries, is the classic case ([[Enzyme]]).[^kegg][^explorenz]

## Mathematical representation

**Stoichiometry.** Write each step $j$ as a vector $s_j$ of stoichiometric coefficients over species (negative for substrates). If step $j$ runs $n_j$ times per glucose, the overall reaction is $\sum_j n_j s_j$, with $n = (1,1,1,1,1,2,2,2,2,2)$. Internal intermediates cancel; what remains is the net equation of the Definition. In a [[Stoichiometric Matrix]] $S$ with one column per step, this is $S n$, and requiring every intermediate to cancel is the steady-state condition of [[Flux Balance Analysis]].

**Thermodynamics.** Free energies add along a pathway. For one step, $\Delta G = \Delta G^{\circ\prime} + RT\ln Q$, where $Q$ is the mass-action ratio, so $Q/K = e^{\Delta G/RT}$ ([[Gibbs Free Energy]], [[Chemical Equilibrium]]). A step with $\Delta G \approx 0$ has $Q \approx K$ and responds to concentrations in both directions; a step with $\Delta G = -25$ kJ/mol at 310 K has $Q/K = e^{-25/(0.008314 \times 310)} \approx 6 \times 10^{-5}$: it is far from equilibrium, effectively one-way, and its flux is set by its enzyme's activity, hence by regulation.

## Computational representation

Reactions as dictionaries, summed with their multiplicities. H⁺ and H₂O are kept so that the result can be compared with the textbook equation.

```python
from collections import Counter

# Each step: (enzyme, {species: stoichiometric coefficient}); negative = consumed. H+ and H2O kept.
STEPS = [
    ("hexokinase",                  {"glucose": -1, "ATP": -1, "G6P": 1, "ADP": 1, "H+": 1}),
    ("phosphoglucose isomerase",    {"G6P": -1, "F6P": 1}),
    ("phosphofructokinase",         {"F6P": -1, "ATP": -1, "F16BP": 1, "ADP": 1, "H+": 1}),
    ("aldolase",                    {"F16BP": -1, "DHAP": 1, "GAP": 1}),
    ("triose phosphate isomerase",  {"DHAP": -1, "GAP": 1}),
    ("GAP dehydrogenase",           {"GAP": -1, "NAD+": -1, "Pi": -1, "BPG13": 1, "NADH": 1, "H+": 1}),
    ("phosphoglycerate kinase",     {"BPG13": -1, "ADP": -1, "PG3": 1, "ATP": 1}),
    ("phosphoglycerate mutase",     {"PG3": -1, "PG2": 1}),
    ("enolase",                     {"PG2": -1, "PEP": 1, "H2O": 1}),
    ("pyruvate kinase",             {"PEP": -1, "ADP": -1, "H+": -1, "pyruvate": 1, "ATP": 1}),
]
LDH = ("lactate dehydrogenase",     {"pyruvate": -1, "NADH": -1, "H+": -1, "lactate": 1, "NAD+": 1})


def net(steps, times):
    """Sum reactions weighted by how many times each runs per glucose."""
    total = Counter()
    for (_, rxn), n in zip(steps, times):
        for species, coef in rxn.items():
            total[species] += n * coef
    return {s: c for s, c in total.items() if c != 0}


def show(balance):
    left = " + ".join(f"{-c} {s}" for s, c in sorted(balance.items()) if c < 0)
    right = " + ".join(f"{c} {s}" for s, c in sorted(balance.items()) if c > 0)
    return f"{left} -> {right}"


times = [1, 1, 1, 1, 1, 2, 2, 2, 2, 2]       # one glucose: the triose half runs twice
print("glycolysis:   ", show(net(STEPS, times)))
print("fermentation: ", show(net(STEPS + [LDH], times + [2])))
```

```text
glycolysis:    2 ADP + 2 NAD+ + 2 Pi + 1 glucose -> 2 ATP + 2 H+ + 2 H2O + 2 NADH + 2 pyruvate
fermentation:  2 ADP + 2 Pi + 1 glucose -> 2 ATP + 2 H2O + 2 lactate
```

All intermediates cancel, and with lactate dehydrogenase NAD⁺ and NADH cancel too: lactic fermentation is redox-neutral, matching the textbook equations.[^berg] A model missing the last line's reaction (or respiration) would accumulate NADH and could not carry glycolytic flux at steady state.

## Worked example

> [!example] Where does carbon 1 of glucose go? (label tracing)
> Feed cells [1-¹³C]glucose ([[Isotope]]). Follow the carbon through the table:
> 1. Steps 1 to 3 keep the numbering: the label is C1 of fructose 1,6-bisphosphate, which carries a phosphate.
> 2. Aldolase (step 4) cuts between C3 and C4: C1 to C3 become DHAP, C4 to C6 become glyceraldehyde 3-phosphate. The label is on DHAP's phosphorylated carbon.
> 3. Triose phosphate isomerase (step 5) keeps the phosphate on the same carbon, which becomes C3 of glyceraldehyde 3-phosphate (the CH₂-O-phosphate carbon).
> 4. Steps 6 to 10 oxidize C1 (aldehyde → carboxyl) and leave C3 as the methyl group of pyruvate.
>
> Result: glucose C1 (and, by the same logic, C6) ends as the **methyl carbon** of pyruvate; C2 and C5 as the carbonyl; C3 and C4 as the carboxyl, the carbon that pyruvate dehydrogenase releases as CO₂ ([[Citric Acid Cycle]]). This bookkeeping is the basis of isotope-labeling studies of metabolic fluxes.

## Common misconceptions

> [!warning] "Glycolysis makes 4 ATP"
> It makes 4 and spends 2: the net yield is 2 ATP per glucose.[^berg][^os-resp]

> [!warning] "Glycolysis is anaerobic, so it stops when oxygen is present"
> Glycolysis runs in all conditions and does not use oxygen itself. Oxygen changes the fate of pyruvate and how NADH is reoxidized.[^os-resp]

> [!warning] "Fermentation produces extra ATP"
> Lactate or ethanol formation produces no ATP; it regenerates NAD⁺ so that the 2 ATP of glycolysis can keep coming.[^berg]

> [!warning] "Every step of glycolysis is a control point"
> Only steps far from equilibrium (hexokinase, phosphofructokinase, pyruvate kinase) are regulated; the others are near equilibrium and shared with gluconeogenesis.[^berg]

## Exercises

> [!question] Exercise 1 (L2)
> From the step table, compute per glucose: ATP spent, ATP made, net ATP, NADH made. Which steps run twice and why?

> [!success]- Solution
> Spent: 2 (steps 1 and 3). Made: 4 (steps 7 and 10, twice each). Net: 2 ATP. NADH: 2 (step 6, twice). Steps 6 to 10 run twice because aldolase produces two trioses and triose phosphate isomerase converts DHAP into a second glyceraldehyde 3-phosphate.

> [!question] Exercise 2 (L2)
> A muscle cell is working hard: ATP falls, AMP rises. Predict the effect on phosphofructokinase and on glycolytic flux. Then predict what high citrate does in a resting cell.

> [!success]- Solution
> AMP relieves the ATP inhibition of phosphofructokinase, so flux through glycolysis rises to restore ATP. High citrate signals that the citric acid cycle is supplied with fuel; it enhances ATP inhibition of phosphofructokinase, glucose 6-phosphate accumulates and inhibits hexokinase, and flux falls.[^berg]

> [!question] Exercise 3 (L2)
> Glucose labeled with ¹⁴C at C4 is fermented by yeast to ethanol and CO₂. Where is the label?

> [!success]- Solution
> From the Worked example, glucose C3 and C4 become the carboxyl carbon of pyruvate. Pyruvate decarboxylase removes exactly that carbon as CO₂, so all the label is in CO₂ and the ethanol is unlabeled.

> [!question] Exercise 4 (L3, Python)
> Glycogen breakdown yields glucose 1-phosphate (glycogen phosphorylase uses Pi, not ATP), converted to glucose 6-phosphate by phosphoglucomutase. Using `STEPS`, `net`, `show` and `times`, compute the net yield per glucose unit from glycogen.

> [!success]- Solution
> ```python
> GLYCOGEN = [("glycogen phosphorylase", {"glycogen unit": -1, "Pi": -1, "G1P": 1}),
>             ("phosphoglucomutase",     {"G1P": -1, "G6P": 1})]
> print(show(net(GLYCOGEN + STEPS[1:], [1, 1] + times[1:])))
> ```
> ```text
> 3 ADP + 2 NAD+ + 3 Pi + 1 glycogen unit -> 3 ATP + 1 H+ + 2 H2O + 2 NADH + 2 pyruvate
> ```
> 3 ATP instead of 2: phosphorolysis puts the phosphate on glucose without spending ATP at the hexokinase step.

> [!question] Exercise 5 (L3)
> Using $Q/K = e^{\Delta G/RT}$, compare a step with $\Delta G = -1$ kJ/mol and one with $\Delta G = -30$ kJ/mol at 310 K. Which can serve as a regulatory valve, and why does the cell need different enzymes to reverse the second?

> [!success]- Solution
> $-1$ kJ/mol: $Q/K = e^{-0.39} = 0.68$, close to equilibrium; a small rise in product concentration reverses the net flux, so the enzyme just follows concentrations. $-30$ kJ/mol: $Q/K = e^{-11.6} \approx 9 \times 10^{-6}$; reversing it would require changing concentration ratios by about $10^5$, so another reaction coupled to an energy source (gluconeogenic bypass enzymes) is needed. Only such far-from-equilibrium steps are effective valves.

## Mastery checklist

- [ ] 1 Recognized: I can state the input, outputs, location and net yield of glycolysis.
- [ ] 2 Understood: I can name the ten steps in order with their enzymes, explain the preparatory and payoff phases, substrate-level phosphorylation, and why NAD⁺ must be regenerated.
- [ ] 3 Practiced: I can compute yields for different entry points, trace isotope labels to pyruvate, and derive the net equation in code.
- [ ] 4 Applied: I read KEGG `map00010` for human and for a bacterium, mapped each step to its genes, and explained any empty box.
- [ ] 5 Explained: I can teach how phosphofructokinase, hexokinase and pyruvate kinase control flux, why those three steps and not the others, and how the fate of pyruvate depends on oxygen and tissue.

## References

[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of glycolysis and gluconeogenesis (the ten reactions and their enzymes, net equation, preparatory and payoff stages, 1,3-bisphosphoglycerate and phosphoenolpyruvate as phosphoryl donors, NAD⁺ regeneration and fermentation to lactate or ethanol, fates of pyruvate, entry of glycogen, fructose and galactose, irreversible steps and their control: phosphofructokinase, hexokinase, pyruvate kinase, fructose 2,6-bisphosphate, glucokinase, liver pyruvate kinase phosphorylation, reciprocal regulation with gluconeogenesis).
[^lehninger]: [[Lehninger Principles of Biochemistry (Nelson)]], 8th ed. (2021), treatment of glycolysis (cytosolic, oxygen-independent pathway; near-equilibrium and far-from-equilibrium steps) (chapter number not verified).
[^os-resp]: [[Biology 2e (OpenStax)]], chapter "Cellular Respiration" (glycolysis in the cytosol without oxygen, first half consuming 2 ATP and second half producing 4 ATP and 2 NADH, substrate-level phosphorylation, fate of pyruvate with and without oxygen, fermentation regenerating NAD⁺).
[^507]: [[MIT 5.07SC - Biological Chemistry I]], carbohydrate metabolism module (glycolysis and its regulation).
[^explorenz]: [[ExplorEnz]], IUBMB Enzyme List entries for the ten glycolytic enzymes (EC numbers in the table), including the two phosphoglycerate mutases, EC 5.4.2.11 and 5.4.2.12.
[^kegg]: [[KEGG]], reference map `map00010` (glycolysis and gluconeogenesis) and organism-specific maps generated from annotated genes.
