---
aliases:
  - Krebs Cycle
  - Tricarboxylic Acid Cycle
  - TCA Cycle
  - Citrate Cycle
  - Pyruvate Dehydrogenase Complex
  - Cycle de Krebs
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
  - "[[Cofactor]]"
  - "[[Metabolism]]"
  - "[[Metabolic Pathway]]"
  - "[[Mitochondrion]]"
  - "[[Redox Reaction]]"
related:
  - "[[Oxidative Phosphorylation]]"
  - "[[Gluconeogenesis]]"
  - "[[Fatty Acid Metabolism]]"
  - "[[Amino Acid Metabolism]]"
  - "[[Allosteric Regulation]]"
  - "[[Metabolic Regulation]]"
  - "[[Reduction Potential]]"
  - "[[Stoichiometric Matrix]]"
  - "[[Flux Balance Analysis]]"
  - "[[Isotope]]"
projects: []
sources:
  - "[[Biochemistry (Berg)]]"
  - "[[Lehninger Principles of Biochemistry (Nelson)]]"
  - "[[Biology 2e (OpenStax)]]"
  - "[[ExplorEnz]]"
  - "[[KEGG]]"
  - "[[Orth 2010 - What Is Flux Balance Analysis]]"
---

# Citric Acid Cycle

> [!abstract]
> The citric acid cycle burns the two-carbon acetyl group of acetyl-CoA to two CO₂ in the mitochondrion, loading its electrons onto NADH and FADH₂ for ATP synthesis, and its intermediates double as the starting materials for amino acids, fatty acids, heme and glucose.

## Definition

The **citric acid cycle** (Krebs cycle, tricarboxylic acid or TCA cycle) is a cyclic pathway of eight enzymatic steps in which an acetyl group, delivered as acetyl-CoA, condenses with oxaloacetate to form citrate; two decarboxylations and four oxidations then regenerate oxaloacetate.[^berg][^lehninger] Per acetyl-CoA it produces 2 CO₂, 3 NADH, 1 FADH₂ and 1 GTP (or ATP).[^berg][^os-resp] In eukaryotes it runs in the mitochondrial matrix.[^os-resp] The **pyruvate dehydrogenase complex** links it to [[Glycolysis]] by converting pyruvate into acetyl-CoA.[^berg]

## Why it matters

- **Central hub of metabolic networks.** Carbohydrates, fatty acids and amino acids all feed acetyl-CoA or cycle intermediates, and biosynthesis draws from them;[^berg] KEGG draws it as reference map `map00020` (citrate cycle).[^kegg] In a [[Genome-Scale Metabolic Model]] its intermediates must balance at steady state, which is what makes anaplerosis visible in flux solutions ([[Flux Balance Analysis]]).[^orth]
- **Electron supply of respiration.** NADH and FADH₂ from the cycle drive [[Oxidative Phosphorylation]]; succinate dehydrogenase is itself part of the respiratory chain ([[Reduction Potential]]).[^berg]
- **Label tracing.** ¹³C and ¹⁴C labeling experiments, and today's isotope-based flux analysis, are interpreted by following carbon atoms around this cycle (Worked example, [[Isotope]]).

## Core (L2)

### Entry: pyruvate dehydrogenase

In the mitochondrial matrix the pyruvate dehydrogenase complex catalyzes an oxidative decarboxylation:[^berg]

$$\text{pyruvate} + \mathrm{CoA} + \mathrm{NAD^+} \rightarrow \text{acetyl-CoA} + \mathrm{CO_2} + \mathrm{NADH}.$$

> [!tip] In plain words
> Pyruvate has three carbons. One leaves as carbon dioxide; the other two are attached to coenzyme A, which makes acetyl-CoA. The electrons released on the way go to NAD⁺, which becomes NADH.

Three enzymes and five coenzymes do it: **E1** (pyruvate dehydrogenase, TPP), **E2** (dihydrolipoyl transacetylase, lipoamide, CoA) and **E3** (dihydrolipoyl dehydrogenase, FAD, NAD⁺); the carrier-by-carrier mechanism is the worked example of [[Cofactor]].[^berg] The reaction is irreversible: in animals, acetyl-CoA cannot be turned back into pyruvate, so carbon that passes this step cannot become glucose.[^berg]

**Regulation of the complex.** Its products NADH and acetyl-CoA inhibit it directly. A kinase inactivates E1 by phosphorylation when NADH/NAD⁺, acetyl-CoA/CoA and ATP/ADP are high; a phosphatase reactivates it.[^berg]

### The eight steps

| # | Reaction | Enzyme (EC) | Carriers |
|---:|---|---|---|
| 1 | acetyl-CoA + oxaloacetate + H₂O → citrate + CoA | citrate synthase (2.3.3.1) | |
| 2 | citrate ⇌ isocitrate (via cis-aconitate) | aconitase (4.2.1.3) | |
| 3 | isocitrate + NAD⁺ → α-ketoglutarate + CO₂ + NADH | isocitrate dehydrogenase (1.1.1.41) | NADH, CO₂ |
| 4 | α-ketoglutarate + NAD⁺ + CoA → succinyl-CoA + CO₂ + NADH | α-ketoglutarate dehydrogenase complex | NADH, CO₂ |
| 5 | succinyl-CoA + Pi + GDP ⇌ succinate + GTP + CoA | succinyl-CoA synthetase (6.2.1.4) | GTP |
| 6 | succinate + FAD ⇌ fumarate + FADH₂ | succinate dehydrogenase (1.3.5.1) | FADH₂ |
| 7 | fumarate + H₂O ⇌ L-malate | fumarase (4.2.1.2) | |
| 8 | L-malate + NAD⁺ ⇌ oxaloacetate + NADH + H⁺ | malate dehydrogenase (1.1.1.37) | NADH |

Reactions follow Berg;[^berg] EC numbers are from the IUBMB list, which also has an ADP-forming succinyl-CoA synthetase (6.2.1.5) and an NADP⁺-dependent isocitrate dehydrogenase (1.1.1.42).[^explorenz] The α-ketoglutarate dehydrogenase complex is built like pyruvate dehydrogenase, with the same coenzymes.[^berg]

```mermaid
flowchart LR
  AC["acetyl-CoA (2C)"] --> CS(("1"))
  OAA["oxaloacetate (4C)"] --> CS
  CS --> CIT["citrate (6C)"]
  CIT -->|"2"| ISO["isocitrate (6C)"]
  ISO -->|"3: NADH, CO2"| AKG["α-ketoglutarate (5C)"]
  AKG -->|"4: NADH, CO2"| SCOA["succinyl-CoA (4C)"]
  SCOA -->|"5: GTP"| SUC["succinate (4C)"]
  SUC -->|"6: FADH2"| FUM["fumarate (4C)"]
  FUM -->|"7"| MAL["malate (4C)"]
  MAL -->|"8: NADH"| OAA
```

**Net reaction per turn:**[^berg]

$$\text{acetyl-CoA} + 3\,\mathrm{NAD^+} + \mathrm{FAD} + \mathrm{GDP} + \mathrm{P_i} + 2\,\mathrm{H_2O} \rightarrow 2\,\mathrm{CO_2} + 3\,\mathrm{NADH} + \mathrm{FADH_2} + \mathrm{GTP} + 2\,\mathrm{H^+} + \mathrm{CoA}.$$

> [!tip] In plain words
> Two carbons enter with acetyl-CoA, and two leave as carbon dioxide. What the cell gains is electrons, loaded onto three NADH and one FADH₂, plus one GTP. Coenzyme A is handed back, ready to carry another acetyl group.

Oxaloacetate is regenerated, so it acts catalytically: one molecule can process many acetyl groups.[^berg] With the estimates of [[Oxidative Phosphorylation]] (about 2.5 ATP per NADH and 1.5 per FADH₂), one turn is worth about 10 ATP.[^berg]

**Oxygen.** No step uses O₂, yet the cycle runs only aerobically: NAD⁺ and FAD are regenerated when the respiratory chain passes their electrons to O₂.[^berg][^os-resp]

### Control

Besides pyruvate dehydrogenase, the cycle is controlled at its two decarboxylations, both irreversible:[^berg]

- **isocitrate dehydrogenase**: activated by ADP, inhibited by NADH and ATP;
- **α-ketoglutarate dehydrogenase**: inhibited by its products, succinyl-CoA and NADH, and by a high energy charge.

The cycle therefore slows when the cell is rich in ATP and NADH, and speeds up when ADP accumulates. Citrate that builds up is exported and inhibits phosphofructokinase, slowing [[Glycolysis]].[^berg]

### A hub for biosynthesis

The cycle is **amphibolic**: it oxidizes fuel and supplies precursors.[^berg][^lehninger]

```mermaid
flowchart LR
  CIT["citrate"] -->|"exported to cytosol"| FA["fatty acids, sterols"]
  AKG["α-ketoglutarate"] --> GLU["glutamate, other amino acids, purines"]
  SCOA["succinyl-CoA"] --> HEME["porphyrins, heme"]
  OAA["oxaloacetate"] --> ASP["aspartate, other amino acids, purines, pyrimidines"]
  OAA --> PEP["phosphoenolpyruvate, glucose"]
  PYR["pyruvate"] -->|"pyruvate carboxylase (biotin),<br/>activated by acetyl-CoA"| OAA
```

Each withdrawal removes a cycle carbon skeleton (**cataplerosis**); since acetyl-CoA only enters and leaves as CO₂, it cannot replace them. **Anaplerotic** reactions refill the cycle, chiefly pyruvate carboxylase, which is activated by acetyl-CoA: abundant acetyl-CoA signals that more oxaloacetate is needed.[^berg] Sources for the exits: Berg.[^berg]

## Advanced (L3)

- **Carbon atoms in, carbon atoms out.** The two CO₂ released in a turn do not come from the acetyl group that entered in that turn; they come from the oxaloacetate part. The acetyl carbons are released in later turns, after symmetric succinate scrambles them (Worked example).[^berg]
- **Glyoxylate cycle.** Plants and bacteria bypass the two decarboxylations with isocitrate lyase and malate synthase, which turn two acetyl-CoA into a four-carbon compound: they can make carbohydrate from fat; vertebrates cannot (Exercise 5).[^berg]
- **Compartments and transport.** Pyruvate enters the matrix; NADH made in the cytosol by glycolysis does not cross the inner membrane and is imported as electrons by shuttles ([[Mitochondrion]], [[Oxidative Phosphorylation]]).[^berg]
- **One pathway, many enzymes per step.** Isozymes (NAD⁺- and NADP⁺-dependent isocitrate dehydrogenases, ADP- and GDP-forming succinyl-CoA synthetases)[^explorenz] mean that the genes behind each KEGG box differ between organisms and compartments; annotation must match the enzyme to the compartment, not only to the EC number ([[Gene Annotation]]).[^kegg]

## Mathematical representation

Let $S$ be the [[Stoichiometric Matrix]] whose columns are the eight steps (plus any exchange reactions) and whose rows are metabolites, and $v$ the flux vector. At steady state every internal metabolite balances: $S_{\text{int}}\,v = 0$.[^orth]

- **Pure cycle.** All eight steps at flux $J$: every intermediate is produced and consumed at rate $J$, and the exchange is the net equation times $J$.
- **Cataplerosis and anaplerosis.** If citrate leaves at rate $w$, steps 2 to 8 carry $J - w$ and oxaloacetate is produced at $J - w$ but consumed at $J$. The balance requires an anaplerotic flux $v_{PC} = w$. In general, at steady state, the sum of anaplerotic fluxes equals the sum of cataplerotic fluxes, counted in four-carbon units.
- **Energy.** ATP equivalents per turn, $3 \times 2.5 + 1.5 + 1 = 10$; per glucose through pyruvate dehydrogenase and the cycle, $2 \times (2.5 + 10) = 25$, on top of glycolysis ([[Oxidative Phosphorylation]] does the full count).

## Computational representation

Reactions as dictionaries (H⁺ and H₂O kept), a flux vector as a dict, and a function that returns the net production of every species. Pyruvate carboxylase and a citrate export reaction are included to test the steady state.

```python
from collections import Counter

REACTIONS = {  # name: {species: coefficient}; negative = consumed
    "PDH":     {"pyruvate": -1, "CoA": -1, "NAD+": -1, "acetyl-CoA": 1, "CO2": 1, "NADH": 1},
    "CS":      {"acetyl-CoA": -1, "oxaloacetate": -1, "H2O": -1, "citrate": 1, "CoA": 1, "H+": 1},
    "ACO":     {"citrate": -1, "isocitrate": 1},
    "IDH":     {"isocitrate": -1, "NAD+": -1, "alpha-KG": 1, "CO2": 1, "NADH": 1},
    "KGDH":    {"alpha-KG": -1, "NAD+": -1, "CoA": -1, "succinyl-CoA": 1, "CO2": 1, "NADH": 1},
    "SCS":     {"succinyl-CoA": -1, "GDP": -1, "Pi": -1, "succinate": 1, "GTP": 1, "CoA": 1},
    "SDH":     {"succinate": -1, "FAD": -1, "fumarate": 1, "FADH2": 1},
    "FUM":     {"fumarate": -1, "H2O": -1, "malate": 1},
    "MDH":     {"malate": -1, "NAD+": -1, "oxaloacetate": 1, "NADH": 1, "H+": 1},
    "export":  {"citrate": -1},                          # citrate leaves for fatty acid synthesis
    "PC":      {"pyruvate": -1, "CO2": -1, "ATP": -1, "H2O": -1, "oxaloacetate": 1, "ADP": 1, "Pi": 1, "H+": 2},
}
INTERNAL = ["citrate", "isocitrate", "alpha-KG", "succinyl-CoA", "succinate", "fumarate", "malate", "oxaloacetate"]


def balance(fluxes):
    """Net production of each species for a flux vector {reaction: rate}."""
    total = Counter()
    for rxn, rate in fluxes.items():
        for sp, c in REACTIONS[rxn].items():
            total[sp] += rate * c
    return total


cycle = ["CS", "ACO", "IDH", "KGDH", "SCS", "SDH", "FUM", "MDH"]
one_turn = balance({r: 1.0 for r in cycle})
print("one turn, intermediates:", {m: one_turn[m] for m in INTERNAL if one_turn[m]})
left = " + ".join(f"{-c:g} {s}" for s, c in sorted(one_turn.items()) if c < 0)
right = " + ".join(f"{c:g} {s}" for s, c in sorted(one_turn.items()) if c > 0)
print("one turn, net:", left, "->", right)

# 30 % of citrate exported (cataplerosis), with and without pyruvate carboxylase (anaplerosis)
drain = {"CS": 1.0, "export": 0.3, **{r: 0.7 for r in cycle[1:]}}
print("export, no refill:  oxaloacetate", round(balance(drain)["oxaloacetate"], 2) + 0.0)
print("export + PC refill: oxaloacetate", round(balance({**drain, "PC": 0.3})["oxaloacetate"], 2) + 0.0)

# ATP equivalents per acetyl-CoA, with the P/O estimates of oxidative phosphorylation
net = one_turn
print("ATP equivalents per turn:", net["NADH"] * 2.5 + net["FADH2"] * 1.5 + net["GTP"])
```

```text
one turn, intermediates: {}
one turn, net: 1 FAD + 1 GDP + 2 H2O + 3 NAD+ + 1 Pi + 1 acetyl-CoA -> 2 CO2 + 1 CoA + 1 FADH2 + 1 GTP + 2 H+ + 3 NADH
export, no refill:  oxaloacetate -0.3
export + PC refill: oxaloacetate 0.0
ATP equivalents per turn: 10.0
```

The intermediates cancel and the net equation matches the textbook one.[^berg] Exporting citrate drains oxaloacetate at exactly the export rate until pyruvate carboxylase supplies it: the same check a flux-balance solver makes on every metabolite.[^orth]

## Worked example

> [!example] Following the acetyl carbons (label tracing)
> Acetyl-CoA labeled on its carbonyl carbon (call it C*) enters the cycle.
> 1. **Citrate synthase** joins C* to oxaloacetate: in citrate, the acetyl-derived carbons form one terminal CH₂-COO⁻ arm.
> 2. **Aconitase** moves the hydroxyl onto the oxaloacetate-derived part of the molecule (the enzyme distinguishes citrate's two arms), so the two decarboxylations (steps 3 and 4) remove carboxyl groups that came from **oxaloacetate**: no label is lost in this turn.[^berg]
> 3. **Succinate** is symmetric: from this point the cycle cannot tell which end carries C*, so the label is spread over both carboxyl carbons of succinate, then fumarate, malate and oxaloacetate.
> 4. In the **next turn**, these oxaloacetate carboxyls are the carbons removed as CO₂: the acetyl carbons leave in later turns, not in the turn they enter.
>
> This is why a pulse of label in acetyl-CoA appears in CO₂ with a delay, and why labeling patterns in glutamate (made from α-ketoglutarate) report on cycle activity.

## Common misconceptions

> [!warning] "The citric acid cycle makes most of the cell's ATP"
> It makes one GTP (or ATP) per turn. Its main product is reduced carriers (3 NADH and 1 FADH₂), whose electrons make ATP by [[Oxidative Phosphorylation]].[^berg][^os-resp]

> [!warning] "The cycle is anaerobic because it does not use oxygen"
> It stops without O₂, because NAD⁺ and FAD are regenerated only by the respiratory chain.[^berg]

> [!warning] "Animals can make glucose from fat through the cycle"
> Acetyl-CoA carbons enter as two and leave as two CO₂, so there is no net conversion into oxaloacetate, and pyruvate dehydrogenase is irreversible. Only organisms with the glyoxylate cycle make net carbohydrate from acetyl-CoA.[^berg]

> [!warning] "The two CO₂ of a turn are the two carbons of the acetyl group"
> Chemically equivalent, but not the same atoms: they come from the oxaloacetate part (Worked example).[^berg]

## Exercises

> [!question] Exercise 1 (L2)
> Starting from two pyruvates (one glucose), count the NADH, FADH₂, GTP and CO₂ produced by pyruvate dehydrogenase and the cycle. Where are all six carbons of glucose now?

> [!success]- Solution
> Pyruvate dehydrogenase: 2 NADH, 2 CO₂. Cycle, two turns: 6 NADH, 2 FADH₂, 2 GTP, 4 CO₂. Total: 8 NADH, 2 FADH₂, 2 GTP, 6 CO₂: all six carbons of glucose have been oxidized to CO₂ (plus the 2 NADH of [[Glycolysis]]).

> [!question] Exercise 2 (L2)
> A resting muscle cell has high ATP and NADH. Predict the activity of pyruvate dehydrogenase, isocitrate dehydrogenase and α-ketoglutarate dehydrogenase, and the effect on glycolysis.

> [!success]- Solution
> The PDH kinase is activated by high NADH/NAD⁺ and ATP/ADP and phosphorylates E1: the complex is off. Isocitrate dehydrogenase is inhibited by NADH and ATP and loses its ADP activation; α-ketoglutarate dehydrogenase is inhibited by NADH. Citrate accumulates, is exported and inhibits phosphofructokinase: glycolysis slows too.[^berg]

> [!question] Exercise 3 (L2)
> Why can a small, constant amount of oxaloacetate oxidize a large amount of acetyl-CoA? What happens if α-ketoglutarate is continuously withdrawn for glutamate synthesis?

> [!success]- Solution
> Oxaloacetate is regenerated each turn: it behaves catalytically. Withdrawing α-ketoglutarate removes a five-carbon skeleton per molecule; the downstream steps then make less oxaloacetate than citrate synthase consumes, and the cycle slows unless an anaplerotic reaction (pyruvate carboxylase) adds oxaloacetate at the withdrawal rate.

> [!question] Exercise 4 (L3, Python)
> With `REACTIONS`, `balance` and `cycle`, compute the fluxes when 20 % of α-ketoglutarate is withdrawn (add a reaction `"akg_out": {"alpha-KG": -1}`), and find the pyruvate carboxylase flux that rebalances oxaloacetate.

> [!success]- Solution
> ```python
> REACTIONS["akg_out"] = {"alpha-KG": -1}
> fl = {"CS": 1.0, "ACO": 1.0, "IDH": 1.0, "akg_out": 0.2, **{r: 0.8 for r in cycle[3:]}}
> deficit = balance(fl)["oxaloacetate"]
> print(round(deficit, 2), round(balance({**fl, "PC": -deficit})["oxaloacetate"], 2) + 0.0)
> ```
> ```text
> -0.2 0.0
> ```
> Pyruvate carboxylase must run at 0.2 per acetyl-CoA: anaplerosis equals cataplerosis.

> [!question] Exercise 5 (L3, Python)
> Add the glyoxylate shunt: isocitrate lyase (isocitrate → succinate + glyoxylate) and malate synthase (glyoxylate + acetyl-CoA + H₂O → malate + CoA + H⁺). With citrate synthase and aconitase at 1, isocitrate lyase and malate synthase at 1, succinate to malate at 1 and malate dehydrogenase at 2, what is the net production of oxaloacetate? Why does this matter for plants and bacteria?

> [!success]- Solution
> ```python
> REACTIONS["ICL"] = {"isocitrate": -1, "succinate": 1, "glyoxylate": 1}
> REACTIONS["MS"] = {"glyoxylate": -1, "acetyl-CoA": -1, "H2O": -1, "malate": 1, "CoA": 1, "H+": 1}
> shunt = {"CS": 1, "ACO": 1, "ICL": 1, "MS": 1, "SDH": 1, "FUM": 1, "MDH": 2}
> b = balance(shunt)
> print({s: c for s, c in sorted(b.items()) if c})
> ```
> ```text
> {'CoA': 2, 'FAD': -1, 'FADH2': 1, 'H+': 4, 'H2O': -3, 'NAD+': -2, 'NADH': 2, 'acetyl-CoA': -2, 'oxaloacetate': 1}
> ```
> Two acetyl-CoA give one net oxaloacetate, because the two decarboxylation steps are skipped. Oxaloacetate can feed [[Gluconeogenesis]]: plants and bacteria with this shunt make sugar from fatty acids; vertebrates, which lack it, cannot.[^berg]

## Mastery checklist

- [ ] 1 Recognized: I can state where the cycle runs, what enters, and what one turn produces.
- [ ] 2 Understood: I can name the eight steps and their enzymes, explain the pyruvate dehydrogenase complex and its regulation, and why the cycle needs oxygen without using it.
- [ ] 3 Practiced: I can count yields from glucose, trace labeled carbons, and check cycle balance with a stoichiometric model in code.
- [ ] 4 Applied: I read KEGG `map00020` for human and for a bacterium, and identified the isozymes and compartments behind each step.
- [ ] 5 Explained: I can teach the cycle as a hub: anaplerosis and cataplerosis, why animals cannot make glucose from fat, and what the glyoxylate cycle changes.

## References

[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of the citric acid cycle (pyruvate dehydrogenase complex: reaction, enzymes E1 to E3 and coenzymes, irreversibility, regulation by products and by phosphorylation; the eight reactions and net equation; oxaloacetate regenerated; aerobic requirement; control at isocitrate dehydrogenase and α-ketoglutarate dehydrogenase; amphibolic role, biosynthetic exits and anaplerosis by pyruvate carboxylase activated by acetyl-CoA; fate of the acetyl carbons; glyoxylate cycle), of glycolysis regulation (citrate and phosphofructokinase), and of oxidative phosphorylation (succinate dehydrogenase in the respiratory chain, cytosolic NADH shuttles, about 2.5 ATP per NADH and 1.5 per FADH₂).
[^lehninger]: [[Lehninger Principles of Biochemistry (Nelson)]], 8th ed. (2021), treatment of the citric acid cycle (reactions, amphibolic nature) (chapter number not verified).
[^os-resp]: [[Biology 2e (OpenStax)]], chapter "Cellular Respiration" (oxidation of pyruvate and the citric acid cycle in the mitochondrial matrix, their products per acetyl group and per glucose).
[^explorenz]: [[ExplorEnz]], IUBMB Enzyme List entries for the citric acid cycle enzymes (EC numbers in the table, and the isozyme entries 1.1.1.42 and 6.2.1.5).
[^kegg]: [[KEGG]], reference map `map00020` (citrate cycle, TCA cycle) and organism-specific maps generated from annotated genes.
[^orth]: [[Orth 2010 - What Is Flux Balance Analysis]], *Nature Biotechnology* (stoichiometric matrix, steady-state mass balance $Sv = 0$).
