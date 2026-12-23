---
aliases:
  - PPP
  - Hexose Monophosphate Shunt
  - Phosphogluconate Pathway
  - G6PD Deficiency
  - Voie des pentoses phosphates
tags:
  - type/concept
  - domain/chemistry
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Glycolysis]]"
  - "[[Metabolism]]"
  - "[[Carbohydrate]]"
  - "[[Cofactor]]"
  - "[[Redox Reaction]]"
related:
  - "[[Gluconeogenesis]]"
  - "[[Fatty Acid Metabolism]]"
  - "[[Oxidative Phosphorylation]]"
  - "[[Nucleotide]]"
  - "[[Nucleotide Metabolism]]"
  - "[[Sex-Linked Inheritance]]"
  - "[[Balancing Selection]]"
  - "[[Pharmacogenomics]]"
  - "[[Stoichiometric Matrix]]"
  - "[[Flux Balance Analysis]]"
projects: []
sources:
  - "[[Biochemistry (Berg)]]"
  - "[[MIT 5.07SC - Biological Chemistry I]]"
  - "[[Cappellini 2008 - Glucose-6-Phosphate Dehydrogenase Deficiency]]"
  - "[[KEGG]]"
  - "[[Orth 2010 - What Is Flux Balance Analysis]]"
---

# Pentose Phosphate Pathway

> [!abstract]
> The pentose phosphate pathway oxidizes glucose 6-phosphate to make NADPH, the cell's reducing power for biosynthesis and antioxidant defense, and ribose 5-phosphate, the sugar of nucleotides; a reversible carbon-shuffling phase lets the cell make either product alone, in any ratio.

## Definition

The **pentose phosphate pathway** (hexose monophosphate shunt, phosphogluconate pathway) is a cytosolic pathway with two phases:[^berg]

- an **oxidative phase**, irreversible, which converts glucose 6-phosphate into ribulose 5-phosphate and CO₂ and reduces two NADP⁺ to NADPH;
- a **nonoxidative phase**, reversible, in which transketolase and transaldolase interconvert sugar phosphates of three to seven carbons, linking the pathway to [[Glycolysis]].

It produces no ATP: its products are NADPH and five-carbon sugars.[^berg] MIT 5.07SC teaches it with glycolysis and gluconeogenesis, in its carbohydrate module.[^507]

## Why it matters

- **NADPH budget.** NADPH, not NADH, supplies electrons for fatty acid and cholesterol synthesis and keeps glutathione reduced ([[Metabolism]]). Tissues that make lipids or face oxidants run the pathway actively: liver, adipose tissue, adrenal gland, mammary gland, red blood cells.[^berg] A metabolic model balances NADPH and NADH as separate metabolites ($Sv = 0$ for each), so every NADPH it spends needs an explicit source.[^orth]
- **The most common enzyme defect.** Glucose 6-phosphate dehydrogenase (G6PD) deficiency affects more than 400 million people; it is X-linked, about 140 mutations had been described by 2008, and its world distribution follows that of malaria.[^cappellini] Interpreting a *G6PD* variant means reasoning about hemizygous males and mosaic females ([[Sex-Linked Inheritance]]) and about drugs ([[Pharmacogenomics]]).
- **Nucleotides.** Ribose 5-phosphate is the sugar of every [[Nucleotide]] made de novo; dividing cells need it in quantity ([[Nucleotide Metabolism]]).[^berg]
- **Pathway maps.** [[KEGG]] has a reference map "Pentose phosphate pathway"; its nonoxidative steps share intermediates (fructose 6-phosphate, glyceraldehyde 3-phosphate) with the glycolysis map.[^kegg]

## Core (L2)

### Oxidative phase: two NADPH per glucose 6-phosphate

| Step | Enzyme | Reaction |
|---|---|---|
| 1 | Glucose 6-phosphate dehydrogenase (G6PD) | glucose 6-phosphate + NADP⁺ → 6-phosphoglucono-δ-lactone + NADPH + H⁺ |
| 2 | Lactonase | lactone + H₂O → 6-phosphogluconate |
| 3 | 6-Phosphogluconate dehydrogenase | 6-phosphogluconate + NADP⁺ → ribulose 5-phosphate + CO₂ + NADPH |

Reactions from Berg.[^berg] Net: glucose 6-phosphate + 2 NADP⁺ + H₂O → ribulose 5-phosphate + 2 NADPH + 2 H⁺ + CO₂.[^berg] Step 3 is an oxidative decarboxylation: C-1 of glucose leaves as CO₂.

### Nonoxidative phase: reshuffling carbons

Ribulose 5-phosphate is isomerized to **ribose 5-phosphate** or epimerized to **xylulose 5-phosphate**. Two enzymes then move carbon units from a ketose donor to an aldose acceptor:[^berg]

- **Transketolase** moves a **two-carbon** unit; it needs thiamine pyrophosphate ([[Cofactor]]).
- **Transaldolase** moves a **three-carbon** unit, through a Schiff base with a lysine of the enzyme.

| Reaction | Enzyme | Carbons |
|---|---|---|
| xylulose 5-P + ribose 5-P ⇄ glyceraldehyde 3-P + sedoheptulose 7-P | transketolase | 5 + 5 = 3 + 7 |
| sedoheptulose 7-P + glyceraldehyde 3-P ⇄ erythrose 4-P + fructose 6-P | transaldolase | 7 + 3 = 4 + 6 |
| xylulose 5-P + erythrose 4-P ⇄ glyceraldehyde 3-P + fructose 6-P | transketolase | 5 + 4 = 3 + 6 |

Sum: **3 pentose phosphates ⇄ 2 fructose 6-phosphate + 1 glyceraldehyde 3-phosphate** (15 carbons on each side). All these steps are reversible, so the same enzymes can also make pentoses from glycolytic intermediates.[^berg]

```mermaid
flowchart LR
  G6P["Glucose 6-phosphate"] -->|"G6PD, lactonase, 6PGD<br/>2 NADP+ to 2 NADPH, CO2 out"| RU5P["Ribulose 5-phosphate"]
  RU5P <--> R5P["Ribose 5-phosphate"]
  RU5P <--> XU5P["Xylulose 5-phosphate"]
  R5P --> NUC["PRPP, nucleotides"]
  R5P <-->|"transketolase, transaldolase"| GLY["Fructose 6-phosphate<br/>Glyceraldehyde 3-phosphate"]
  XU5P <-->|"transketolase"| GLY
  GLY <-->|"glycolysis / gluconeogenesis"| G6P
```

### Regulation: NADP⁺ sets the pace

The G6PD reaction is the committed, essentially irreversible step and the main control point; its rate is set by the level of **NADP⁺**, its substrate. When NADPH is consumed (by fatty acid synthesis, say), NADP⁺ rises and the oxidative phase speeds up.[^berg] The nonoxidative phase is controlled mainly by the availability of its substrates.[^berg]

### Four modes, one set of enzymes

Because the nonoxidative phase is reversible, the flux pattern follows the cell's needs:[^berg]

| Mode | Need | What runs | Net (per Berg) |
|---|---|---|---|
| 1 | much more ribose 5-P than NADPH (dividing cells) | glycolysis to F6P and GAP, nonoxidative phase backward; no oxidative phase | 5 G6P + ATP → 6 ribose 5-P + ADP + H⁺ |
| 2 | balanced | oxidative phase only | G6P + 2 NADP⁺ + H₂O → ribose 5-P + 2 NADPH + 2 H⁺ + CO₂ |
| 3 | much more NADPH (adipose tissue) | oxidative phase, nonoxidative forward, F6P and GAP recycled to G6P by gluconeogenesis | G6P + 12 NADP⁺ + 7 H₂O → 6 CO₂ + 12 NADPH + 12 H⁺ + Pᵢ |
| 4 | NADPH and ATP | oxidative phase, nonoxidative forward, F6P and GAP continue to pyruvate | NADPH and ATP, carbons to pyruvate |

The Computational representation derives the fluxes of each mode from the demand, and checks mode 3's net equation.

### NADPH against oxidants: glutathione

The tripeptide **glutathione** (GSH, γ-Glu-Cys-Gly) protects cells from peroxides: glutathione peroxidase reduces H₂O₂ (and organic peroxides) using 2 GSH, which become the disulfide GSSG; **glutathione reductase** regenerates GSH with NADPH.[^berg]

$$\mathrm{2\,GSH + H_2O_2 \to GSSG + 2\,H_2O}, \qquad \mathrm{GSSG + NADPH + H^+ \to 2\,GSH + NADP^+}$$

> [!tip] In plain words
> In the first reaction, two GSH each give up one hydrogen: the peroxide becomes water, and the two molecules join into GSSG. In the second, NADPH splits GSSG back into two GSH. Overall, removing one peroxide costs one NADPH.

Red blood cells have no mitochondria and depend on the pentose phosphate pathway for their NADPH.[^berg]

### G6PD deficiency

When G6PD activity is low, red cells cannot regenerate enough NADPH under oxidative stress. Oxidant drugs (Berg's example is an antimalarial) or fava beans then deplete GSH, hemoglobin is damaged and precipitates, membranes are oxidized, and the cells are destroyed: acute **hemolytic anemia**.[^berg] Most carriers have no symptoms until such a trigger; the main clinical presentations are neonatal jaundice and acute hemolytic anemia, usually triggered by an exogenous agent, and management consists in avoiding the triggers.[^cappellini] The deficiency also appears to protect against falciparum malaria, which would explain its high frequency where malaria is or was common.[^berg][^cappellini]

## Advanced (L3)

- **Genetics of an X-linked enzyme.** Males carrying a deficient allele are hemizygous and express only that allele; heterozygous females are mosaics of normal and deficient red cells because of X inactivation, so their measured activity can be anywhere between ([[Sex-Linked Inheritance#X inactivation: dosage compensation in mammals]]). A genotype from sequencing and an enzyme assay answer different questions.
- **Balancing selection.** If heterozygotes (or hemizygotes) are protected against malaria while deficiency carries a cost under oxidant stress, both alleles are maintained: the same logic as the sickle-cell allele ([[Balancing Selection]]).[^cappellini]
- **A flux-split problem.** How much glucose 6-phosphate enters the oxidative phase, and in which direction the nonoxidative phase runs, are degrees of freedom of the same stoichiometric matrix; demand for NADPH and for ribose fixes them (Mathematical representation). In flux balance analysis these splits are chosen by the optimization within the constraints $Sv = 0$ ([[Flux Balance Analysis]]).[^orth]

## Mathematical representation

Let $a$ be the demand for NADPH and $r$ the demand for ribose 5-phosphate (per unit time). Let $o$ be the flux through the oxidative phase (G6P → Ru5P + CO₂ + 2 NADPH) and $n$ the flux of the net nonoxidative reaction $3\,\mathrm{C_5} \to 2\,\mathrm{F6P} + \mathrm{GAP}$, counted negative when it runs backward. Balances on NADPH and on pentose phosphates give

$$2o = a, \qquad o - 3n = r \quad\Longrightarrow\quad o = \frac{a}{2}, \qquad n = \frac{a/2 - r}{3}.$$

> [!tip] In plain words
> Each run of the oxidative phase makes two NADPH, so $o$ is half the demand. It also makes one pentose; those not needed as ribose are used three at a time, hence the division by 3. For 12 NADPH and 3 ribose, $o = 6$ and $n = 1$.

- $n < 0$ ($a < 2r$): pentoses are made from F6P and GAP (mode 1 when $a = 0$).
- $n = 0$ ($a = 2r$): mode 2.
- $n > 0$ ($a > 2r$): surplus pentoses return to glycolysis as $2n$ F6P and $n$ GAP (modes 3 and 4).

Carbon is conserved: $6o = 5r + o + (12n + 3n)$, that is, G6P carbon = ribose + CO₂ + F6P and GAP carbon.

## Computational representation

Carbon bookkeeping of transketolase and transaldolase, then the flux of each mode from a demand:

```python
from collections import Counter
from fractions import Fraction as Fr

CARBONS = {"Ru5P": 5, "R5P": 5, "Xu5P": 5, "GAP": 3, "S7P": 7, "E4P": 4, "F6P": 6, "G6P": 6}

def transketolase(ketose: str, aldose: str) -> tuple:
    """Carbon counts after a 2-carbon unit moves from a ketose donor to an aldose acceptor."""
    return CARBONS[ketose] - 2, CARBONS[aldose] + 2

def transaldolase(ketose: str, aldose: str) -> tuple:
    """Carbon counts after a 3-carbon unit moves from a ketose donor to an aldose acceptor."""
    return CARBONS[ketose] - 3, CARBONS[aldose] + 3

print("TK Xu5P + R5P ->", transketolase("Xu5P", "R5P"), "= GAP + S7P")
print("TA S7P + GAP  ->", transaldolase("S7P", "GAP"), "= E4P + F6P")
print("TK Xu5P + E4P ->", transketolase("Xu5P", "E4P"), "= GAP + F6P")

def ppp_fluxes(nadph: float, r5p: float) -> dict:
    """Fluxes meeting a demand for NADPH and ribose 5-phosphate (same time unit).
    oxidative: G6P -> Ru5P + CO2 + 2 NADPH; nonoxidative (net): 3 C5 -> 2 F6P + GAP,
    negative when it runs backward and makes pentoses from F6P and GAP."""
    oxidative = Fr(nadph) / 2
    nonox = (oxidative - Fr(r5p)) / 3
    return {"G6P oxidized": oxidative, "CO2": oxidative, "net nonox": nonox,
            "F6P out": 2 * nonox, "GAP out": nonox}

for label, nadph, r5p in [("mode 1, ribose only", 0, 6), ("mode 2, balanced", 12, 6),
                          ("modes 3-4, NADPH only", 12, 0)]:
    print(f"{label:22s}", {k: str(v) for k, v in ppp_fluxes(nadph, r5p).items()})
```

```text
TK Xu5P + R5P -> (3, 7) = GAP + S7P
TA S7P + GAP  -> (4, 6) = E4P + F6P
TK Xu5P + E4P -> (3, 6) = GAP + F6P
mode 1, ribose only    {'G6P oxidized': '0', 'CO2': '0', 'net nonox': '-2', 'F6P out': '-4', 'GAP out': '-2'}
mode 2, balanced       {'G6P oxidized': '6', 'CO2': '6', 'net nonox': '0', 'F6P out': '0', 'GAP out': '0'}
modes 3-4, NADPH only  {'G6P oxidized': '6', 'CO2': '6', 'net nonox': '2', 'F6P out': '4', 'GAP out': '2'}
```

Mode 3 as a weighted sum of reaction columns (H⁺ omitted), in the style of [[Gluconeogenesis#Computational representation]] (continues the block above):

```python
def combine(*terms):
    net = Counter()
    for mult, rxn in terms:
        for species, coeff in rxn.items():
            net[species] += mult * coeff
    return {s: c for s, c in net.items() if c != 0}

R = {
    "oxidative phase": {"G6P": -1, "NADP+": -2, "H2O": -1, "Ru5P": 1, "CO2": 1, "NADPH": 2},
    "isomerase":       {"Ru5P": -1, "R5P": 1},
    "epimerase":       {"Ru5P": -1, "Xu5P": 1},
    "TK1":             {"Xu5P": -1, "R5P": -1, "GAP": 1, "S7P": 1},
    "TA":              {"S7P": -1, "GAP": -1, "E4P": 1, "F6P": 1},
    "TK2":             {"Xu5P": -1, "E4P": -1, "GAP": 1, "F6P": 1},
    "TPI":             {"GAP": -1, "DHAP": 1},
    "aldolase":        {"GAP": -1, "DHAP": -1, "F1,6BP": 1},
    "FBPase":          {"F1,6BP": -1, "H2O": -1, "F6P": 1, "Pi": 1},
    "PGI":             {"F6P": -1, "G6P": 1},
}
mode3 = combine((6, R["oxidative phase"]), (2, R["isomerase"]), (4, R["epimerase"]),
                (2, R["TK1"]), (2, R["TA"]), (2, R["TK2"]),
                (1, R["TPI"]), (1, R["aldolase"]), (1, R["FBPase"]), (5, R["PGI"]))
print("mode 3 net:", mode3)
```

```text
mode 3 net: {'G6P': -1, 'NADP+': -12, 'H2O': -7, 'CO2': 6, 'NADPH': 12, 'Pi': 1}
```

The sum reproduces Berg's mode 3 equation: six glucose 6-phosphates enter the oxidative phase, five are rebuilt, and the net effect is the complete oxidation of one of them to 6 CO₂ with all its electrons on NADPH.

## Worked example

> [!example] An adipocyte that needs only NADPH (mode 3)
> Fatty acid synthesis needs 14 NADPH per palmitate ([[Fatty Acid Metabolism]]); assume (invented) a demand of 12 NADPH and no ribose.
> 1. **Oxidative phase**: $o = 12/2 = 6$ G6P oxidized, 6 CO₂ released, 6 ribulose 5-P made.
> 2. **Nonoxidative phase forward**: $n = (6 - 0)/3 = 2$: the 6 pentoses (30 C) become 4 F6P (24 C) and 2 GAP (6 C).
> 3. **Recycling by gluconeogenesis**: 2 GAP → 1 fructose 1,6-bisphosphate → 1 F6P (FBPase); 5 F6P → 5 G6P.
> 4. **Net**: 6 G6P in, 5 G6P back: one G6P is completely oxidized, $36 = 30 + 6$ carbons. Each of its 6 carbons ends as CO₂ and its 24 electrons end on 12 NADPH (two each), the same count as in the complete oxidation of glucose by respiration ([[Metabolism#Mathematical representation]]).

## Common misconceptions

> [!warning] "The pentose phosphate pathway is mainly for making ribose"
> Ribose can be made without the oxidative phase, by running the nonoxidative phase backward from glycolytic intermediates (mode 1). In many tissues the main product is NADPH, and the pentoses are recycled (mode 3).[^berg]

> [!warning] "It is an alternative way to make ATP"
> The pathway makes no ATP. Its oxidative phase releases CO₂ and stores the electrons on NADPH, which is used for biosynthesis and antioxidant defense, not for oxidative phosphorylation.[^berg]

> [!warning] "G6PD deficiency is a constant disease"
> Most deficient people have no symptoms; hemolysis occurs when an oxidant trigger (drug, infection, fava beans) exceeds the reduced capacity to regenerate NADPH.[^cappellini][^berg]

## Exercises

> [!question] Exercise 1 (L2)
> Glucose 6-phosphate labeled with ¹⁴C at C-1 is fed to cells running mode 2. Where does the label go? What changes in mode 1?

> [!success]- Solution
> Mode 2: 6-phosphogluconate dehydrogenase removes C-1 as CO₂, so the label leaves as ¹⁴CO₂ and ribose 5-phosphate is unlabeled. Mode 1: there is no oxidative phase; the label goes through glycolytic intermediates into the pentoses made by transketolase and transaldolase, and no labeled CO₂ is released by this pathway. Release of ¹⁴CO₂ from [1-¹⁴C]glucose can therefore serve as a readout of oxidative-phase activity.

> [!question] Exercise 2 (L2)
> Which mode would you expect in (a) a rapidly dividing cell; (b) an adipocyte after a meal; (c) a red blood cell exposed to an oxidant drug? Justify with the products each needs.

> [!success]- Solution
> (a) Mode 1 or 2: ribose 5-phosphate for nucleotides, plus some NADPH. (b) Mode 3: NADPH for fatty acid synthesis, no need for ribose; pentoses are recycled. (c) Mode 3 or 4: NADPH for glutathione reductase; the red cell has no mitochondria, so the recycled carbons end in glycolysis, which also supplies its ATP.

> [!question] Exercise 3 (L2)
> A woman heterozygous for a G6PD-deficient allele and a man with normal G6PD have children. Give the probability that (a) a son is deficient; (b) a daughter is a heterozygous carrier. Why might the daughter's red cells still be partly sensitive to an oxidant drug?

> [!success]- Solution
> The gene is X-linked.[^cappellini] (a) A son receives his single X from his mother: probability 1/2. (b) A daughter receives the father's normal X and one of the mother's two: carrier with probability 1/2. Carrier females are mosaics through X inactivation: in some red cell lineages only the deficient allele is active, and those cells can hemolyze.

> [!question] Exercise 4 (L3, Python)
> With `ppp_fluxes`, compute the fluxes for a cell that needs NADPH and ribose 5-phosphate in a ratio 10:1. In which direction does the nonoxidative phase run, and what fraction of the carbon of the oxidized glucose 6-phosphate leaves as CO₂?

> [!success]- Solution
> ```python
> f = ppp_fluxes(10, 1)
> print({k: str(v) for k, v in f.items()})
> print("fraction of oxidized G6P carbon leaving as CO2:", str(f["CO2"] / (6 * f["G6P oxidized"])))
> ```
> ```text
> {'G6P oxidized': '5', 'CO2': '5', 'net nonox': '4/3', 'F6P out': '8/3', 'GAP out': '4/3'}
> fraction of oxidized G6P carbon leaving as CO2: 1/6
> ```
> $a = 10 > 2r = 2$, so the nonoxidative phase runs forward and returns 8/3 F6P and 4/3 GAP to glycolysis or to recycling. One carbon in six of each oxidized glucose 6-phosphate (C-1) leaves as CO₂; the rest stays in sugars.

> [!question] Exercise 5 (L3, Python)
> Check Berg's mode 1 equation (5 G6P + ATP → 6 ribose 5-phosphate + ADP) with `combine`: run phosphoglucose isomerase, PFK-1, aldolase and triose phosphate isomerase in the glycolytic direction, then the nonoxidative reactions backward. Which multiplicities are needed?

> [!success]- Solution
> 5 G6P → 5 F6P; one F6P is split (PFK-1, aldolase, TPI) into 2 GAP; 4 F6P + 2 GAP run backward through TK2, TA, TK1 (twice each) to give 2 R5P + 4 Xu5P; 4 Xu5P → 4 Ru5P → 4 R5P.
> ```python
> rev = lambda r: {s: -c for s, c in r.items()}
> R["PFK-1"] = {"F6P": -1, "ATP": -1, "F1,6BP": 1, "ADP": 1}
> mode1 = combine((5, rev(R["PGI"])), (1, R["PFK-1"]), (1, rev(R["aldolase"])), (1, rev(R["TPI"])),
>                 (2, rev(R["TK2"])), (2, rev(R["TA"])), (2, rev(R["TK1"])),
>                 (4, rev(R["epimerase"])), (4, R["isomerase"]))
> print("mode 1 net:", mode1)
> ```
> ```text
> mode 1 net: {'G6P': -5, 'ATP': -1, 'ADP': 1, 'R5P': 6}
> ```
> Thirty carbons in, thirty out, no NADPH and no CO₂: the cell can make ribose without oxidizing anything, at the cost of one ATP.

## Mastery checklist

- [ ] 1 Recognized: I can name the two phases, their products and the enzyme that controls the pathway.
- [ ] 2 Understood: I can explain why the nonoxidative phase makes the pathway flexible, and how NADPH protects red cells through glutathione.
- [ ] 3 Practiced: I can do the carbon bookkeeping of transketolase and transaldolase and compute the fluxes of each mode from a demand, by hand and in Python.
- [ ] 4 Applied: I interpreted a *G6PD* variant (from [[ClinVar]] or a sequencing report) taking into account X-linkage, mosaicism and drug triggers.
- [ ] 5 Explained: I can teach the four modes, the logic of G6PD deficiency from enzyme to population genetics, and how a flux model decides the oxidative/nonoxidative split.

## References

[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of the pentose phosphate pathway (oxidative phase and its net equation, ribulose 5-phosphate isomerase and epimerase, transketolase with thiamine pyrophosphate and transaldolase with a Schiff base, reversible link to glycolysis, tissues with high activity, control by the level of NADP⁺, the four modes and their net equations; glutathione, glutathione peroxidase and reductase; red cells' dependence on the pathway; G6PD deficiency, drug-induced hemolysis, favism and protection against malaria), and of nucleotide synthesis from ribose 5-phosphate.
[^cappellini]: [[Cappellini 2008 - Glucose-6-Phosphate Dehydrogenase Deficiency]], *Lancet* 371:64-74 (more than 400 million affected, X-linked, about 140 mutations, distribution similar to malaria, neonatal jaundice and acute hemolytic anemia triggered by exogenous agents, prevention by avoiding oxidative stress).
[^507]: [[MIT 5.07SC - Biological Chemistry I]], module on carbohydrate metabolism (glycolysis, gluconeogenesis, pentose phosphate pathway).
[^kegg]: [[KEGG]], reference pathway maps ("Pentose phosphate pathway"; "Glycolysis / Gluconeogenesis") with enzymes linked to genes per organism.
[^orth]: [[Orth 2010 - What Is Flux Balance Analysis]], *Nature Biotechnology* (stoichiometric matrix, $Sv = 0$, flux distributions chosen by optimization).
