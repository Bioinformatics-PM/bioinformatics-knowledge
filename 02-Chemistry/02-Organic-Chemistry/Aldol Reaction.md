---
aliases:
  - Aldol Addition
  - Aldol Condensation
  - Retro-Aldol Reaction
  - Aldol Cleavage
  - Aldolase Reaction
  - Réaction aldol
  - Aldolisation
tags:
  - type/concept
  - domain/chemistry
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Carbonyl Group]]"
  - "[[Nucleophilic Addition]]"
  - "[[Tautomer]]"
  - "[[Acid-Base Equilibrium]]"
  - "[[Gibbs Free Energy]]"
related:
  - "[[Claisen Condensation]]"
  - "[[Glycolysis]]"
  - "[[Gluconeogenesis]]"
  - "[[Pentose Phosphate Pathway]]"
  - "[[Elimination Reaction]]"
  - "[[Diastereomer]]"
  - "[[Fischer Projection]]"
  - "[[Enzyme Catalysis]]"
  - "[[Carbohydrate]]"
  - "[[Metabolic Pathway]]"
projects: []
sources:
  - "[[Organic Chemistry (OpenStax)]]"
  - "[[Lehninger Principles of Biochemistry (Nelson)]]"
  - "[[Biochemistry (Berg)]]"
  - "[[ExplorEnz]]"
---

# Aldol Reaction

> [!abstract]
> The aldol reaction makes a carbon-carbon bond between two carbonyl compounds: the enolate of one adds to the C=O of the other and gives a β-hydroxy carbonyl compound. Run backwards, it splits such a compound in two. Aldolase uses both directions: it cuts fructose 1,6-bisphosphate into two trioses in glycolysis and joins them again in gluconeogenesis.

## Definition

In an **aldol reaction**, a carbonyl compound with an α-hydrogen (the **donor**) is converted into its enolate, which adds as a nucleophile to the carbonyl carbon of a second aldehyde or ketone (the **acceptor**). The product is a β-hydroxy aldehyde or ketone, an "aldol" (ald-ehyde + alcoh-ol), and the new bond joins the donor's α-carbon to the acceptor's carbonyl carbon. The reaction is reversible; the reverse cleavage is the **retro-aldol** reaction. Dehydration of the aldol product to an α,β-unsaturated carbonyl compound gives the **aldol condensation**.[^os23]

## Why it matters

- **Glycolysis and gluconeogenesis.** Fructose-bisphosphate aldolase (EC 4.1.2.13) interconverts D-fructose 1,6-bisphosphate with glycerone phosphate (dihydroxyacetone phosphate, DHAP) and D-glyceraldehyde 3-phosphate (G3P).[^explorenz] Glycolysis runs it as a cleavage, gluconeogenesis as a condensation, with the same enzyme ([[Glycolysis]], [[Gluconeogenesis]]).[^lehninger]
- **Building and cutting carbon skeletons.** Carbohydrate metabolism moves carbon chains around by aldol and retro-aldol steps, for instance in the transaldolase reaction of the [[Pentose Phosphate Pathway]].[^lehninger][^os2313]
- **Reading a pathway.** A retro-aldol needs a β-hydroxy carbonyl; spotting that pattern in a metabolite predicts where it can be cut, and why pathways rearrange molecules before cleaving them (Worked example, [[Metabolic Pathway]]).
- **Thermodynamics depends on concentration.** One molecule gives two, so the direction of the aldolase step is set by metabolite levels, not by $\Delta G^{\circ\prime}$ alone: a standard exercise in reading metabolomics data against a pathway model (Mathematical representation).

## Core (L2)

### Mechanism

```mermaid
flowchart LR
  D["donor with α-H<br/>R–CH₂–CHO"] -->|"base removes α-H"| E["enolate<br/>carbon nucleophile"]
  E -->|"adds to C=O of the acceptor"| A["alkoxide"]
  A -->|"+ H⁺"| P["β-hydroxy carbonyl<br/>(the aldol)"]
  P -->|"− H₂O (E1cB)"| U["α,β-unsaturated<br/>carbonyl"]
  P -.->|"retro-aldol"| D
```

- **Two roles for the same group.** The donor uses the acidity of its α-hydrogen ([[Carbonyl Group#α-Hydrogens and enolates]]); the acceptor uses the electrophilicity of its carbonyl carbon ([[Nucleophilic Addition]]). In base, an aldehyde with an α-hydrogen is both, and dimerizes: two acetaldehydes give 3-hydroxybutanal.[^os23]
- **Reversibility.** Every step is reversible. For simple aldehydes the equilibrium favours the aldol product; for most ketones it favours the reactants, which is why ketones are poorer aldol acceptors.[^os23]
- **Dehydration.** The aldol's hydroxyl is β to the carbonyl and its α-hydrogen is acidic, so it can lose water by the E1cB mechanism to give a conjugated enone ([[Elimination Reaction]]).[^os23]
- **Mixed aldols.** With two different partners that both have α-hydrogens and both accept, up to four products form (two self, two crossed). In the laboratory a mixed aldol is clean only when one partner cannot be a donor (no α-H) or is a much better one; living systems run mixed aldols cleanly because the enzyme selects donor and acceptor.[^os2313]

### Aldolase

The aldolase reaction is an aldol between DHAP (the donor: its CH₂OH carbon becomes C3 of fructose) and G3P (the acceptor: its aldehyde carbon becomes C4). In the glycolytic direction it is a retro-aldol that breaks the C3–C4 bond.[^lehninger] Its standard free energy change in the cleavage direction is strongly positive, $\Delta G^{\circ\prime} = +23.8$ kJ/mol, yet it proceeds in cells, where the products are kept at low concentrations (figure below).[^lehninger]

Two families of aldolases make the same carbanion by different routes:[^os2313][^lehninger]

| | Class I | Class II |
|---|---|---|
| Found in | animals and plants | fungi and bacteria |
| Electron sink | protonated Schiff base with an active-site lysine | Zn²⁺ bound to the carbonyl oxygen |
| Carbanion intermediate | enamine | enolate |

The class I mechanism, in the glycolytic direction:[^lehninger]

```mermaid
flowchart TD
  S1["F1,6BP: C2 ketone"] -->|"Lys–NH₂ adds, − H₂O"| S2["protonated Schiff base<br/>(iminium at C2)"]
  S2 -->|"base takes the C4–OH proton;<br/>C3–C4 bond breaks"| S3["G3P released<br/>enamine left on the enzyme"]
  S3 -->|"+ H⁺ at C3"| S4["iminium of DHAP"]
  S4 -->|"+ H₂O"| S5["DHAP released<br/>Lys–NH₂ free again"]
```

The iminium plays the role of the C=O of a chemical retro-aldol, as a stronger electron sink: the electrons of the breaking C3–C4 bond go to the positively charged nitrogen and leave a neutral enamine, not an enolate ([[Nucleophilic Addition#Imines and Schiff bases]]).

![[aldolase-free-energy-vs-concentration.svg]]

## Advanced (L3)

- **Why glycolysis isomerizes first.** Glucose 6-phosphate is an aldose: a retro-aldol at its C1 carbonyl would cut C2–C3 and give fragments of two and four carbons. Moving the carbonyl to C2 (fructose 6-phosphate) makes C3–C4 the β-bond, so the cleavage gives two three-carbon units that triose phosphate isomerase can bring to one pathway.[^lehninger] Chemical logic dictates the order of the pathway.
- **Two new stereocenters.** The aldol from DHAP and D-G3P creates stereocenters at C3 and C4 (C5 comes from G3P unchanged), so four diastereomers are possible ([[Diastereomer]]). Fructose-bisphosphate aldolase makes one, D-fructose 1,6-bisphosphate,[^explorenz] because it positions the enamine and the aldehyde so that one face of each reacts ([[Carbonyl Group#Advanced (L3)]]).
- **Near-equilibrium steps.** Because its $\Delta G$ in cells is close to zero, aldolase is written as a reversible reaction in pathway models and shared between glycolysis and gluconeogenesis; the irreversible steps elsewhere in the pathway are bypassed by separate enzymes ([[Gluconeogenesis]], [[Metabolic Pathway]]).[^lehninger]
- **Transaldolase.** In the pentose phosphate pathway, transaldolase forms a Schiff base with a ketose, cleaves off its first three carbons as an enamine bound to the enzyme, and adds that unit to another aldehyde: a retro-aldol and an aldol in one active site.[^lehninger][^berg]

## Mathematical representation

**Concentration dependence.** For a reaction whose stoichiometric coefficients are $\nu_i$ (positive for products, negative for reactants), with concentrations in mol/L relative to the 1 M standard state,

$$\Delta G = \Delta G^{\circ\prime} + RT \ln \prod_i [X_i]^{\nu_i}.$$

> [!tip] In plain words
> Start from the standard value and correct it for the actual mixture. Products multiply the number inside the ln, reactants divide it. So plenty of product raises $\Delta G$ and holds the reaction back, while plenty of reactant lowers it and drives the reaction forward.

If all species share a common concentration $c$, with $\Delta n = \sum_i \nu_i$ (net number of molecules created),

$$\Delta G = \Delta G^{\circ\prime} + \Delta n\, RT \ln c, \qquad c^{*} = e^{-\Delta G^{\circ\prime} / (\Delta n RT)} \text{ M at } \Delta G = 0.$$

> [!tip] In plain words
> When a reaction makes more molecules than it uses, dilution lowers $\Delta G$ and helps it along. The second part gives the tipping point $c^*$, where neither direction is favored: below this concentration the molecule tends to split, above it the pieces tend to join.

For aldolase cleavage, $\Delta n = 1$: $\Delta G$ falls by $RT \ln 10 = 5.94$ kJ/mol per tenfold dilution at 37 °C, and $c^{*} = e^{-23.8/2.579} \approx 9.8 \times 10^{-5}$ M. Below about 0.1 mM, the cleavage is favourable. A reaction with $\Delta n = 0$ does not depend on $c$ at all.

**Mixed aldols.** For a set $S$ of carbonyl compounds and the subset $D \subseteq S$ that have α-hydrogens, the possible (donor, acceptor) pairs number $|D| \times |S|$, and each product can carry up to two new stereocenters.

## Computational representation

The free energy of the aldolase step at several common concentrations, the enumeration of mixed aldol pairs, and the retro-aldol of fructose as a graph edit (bond lists as in [[Carbonyl Group#Computational representation]]; phosphates omitted, so the products are dihydroxyacetone and glyceraldehyde).

```python
import math
import re

R, T = 8.314e-3, 310.15            # kJ/(mol K), K (37 C)
DG0 = 23.8                          # kJ/mol, F1,6BP -> DHAP + G3P


def delta_g(fbp: float, dhap: float, g3p: float) -> float:
    """Actual free energy of the aldolase cleavage; concentrations in M."""
    return DG0 + R * T * math.log(dhap * g3p / fbp)


for c in [1e-2, 1e-3, 1e-4, 1e-5, 1e-6]:          # all three metabolites at the same concentration
    print(f"c = {c:.0e} M   dG = {delta_g(c, c, c):6.1f} kJ/mol")
print(f"break-even common concentration: {math.exp(-DG0 / (R * T)):.1e} M")

# Mixed aldol: every carbonyl compound with an alpha-H can be a donor, every one an acceptor.
HAS_ALPHA_H = {"acetaldehyde": True, "benzaldehyde": False, "DHAP": True, "G3P": True}


def aldol_pairs(names):
    return [(d, a) for d in names if HAS_ALPHA_H[d] for a in names]


print(aldol_pairs(["acetaldehyde", "benzaldehyde"]))
print(len(aldol_pairs(["DHAP", "G3P"])), "possible pairs; aldolase makes only ('DHAP', 'G3P')")

VALENCE = {"C": 4, "O": 2}


def graph(spec: str):
    el, bonds = {}, {}
    for e1, i, b, e2, j in re.findall(r"([A-Z])(\d+)([-=])([A-Z])(\d+)", spec):
        el[i], el[j] = e1, e2
        bonds[frozenset((i, j))] = 1 if b == "-" else 2
    h = {a: VALENCE[el[a]] - sum(o for p, o in bonds.items() if a in p) for a in el}
    return el, bonds, h


def edits(before: str, after: str):
    (el, b0, h0), (_, b1, h1) = graph(before), graph(after)
    bond_edits = [f"{'-'.join(el[x] + x for x in sorted(p, key=int))}: {b0.get(p, 0)}->{b1.get(p, 0)}"
                  for p in set(b0) | set(b1) if b0.get(p, 0) != b1.get(p, 0)]
    h_moves = {el[a] + a: f"{h0[a]}->{h1[a]}" for a in el if h0[a] != h1[a]}
    return sorted(bond_edits), h_moves


# Retro-aldol of fructose (phosphates omitted): C1..C6 carbons, O7..O12 oxygens
fructose = "O7-C1 C1-C2 C2=O8 C2-C3 C3-O9 C3-C4 C4-O10 C4-C5 C5-O11 C5-C6 C6-O12"
dha_plus_glyceraldehyde = "O7-C1 C1-C2 C2=O8 C2-C3 C3-O9 C4=O10 C4-C5 C5-O11 C5-C6 C6-O12"
print(edits(fructose, dha_plus_glyceraldehyde))
```

```text
c = 1e-02 M   dG =   11.9 kJ/mol
c = 1e-03 M   dG =    6.0 kJ/mol
c = 1e-04 M   dG =    0.1 kJ/mol
c = 1e-05 M   dG =   -5.9 kJ/mol
c = 1e-06 M   dG =  -11.8 kJ/mol
break-even common concentration: 9.8e-05 M
[('acetaldehyde', 'acetaldehyde'), ('acetaldehyde', 'benzaldehyde')]
4 possible pairs; aldolase makes only ('DHAP', 'G3P')
(['C3-C4: 1->0', 'C4-O10: 1->2'], {'C3': '1->2', 'O10': '1->0'})
```

The retro-aldol is two bond edits (C3–C4 broken, the C4–O single bond becoming the aldehyde C=O) and one hydrogen moved from O10 to C3. The common-concentration scan is a simplification: real cells hold the three metabolites at different levels (Exercise 4).

## Worked example

> [!example] Where can a sugar phosphate be cut?
> 1. **Find the carbonyl.** In fructose 1,6-bisphosphate (open chain), C2 is a ketone.
> 2. **Find the β-hydroxyl.** C3 is α to the carbonyl; C4 carries an OH and is β. C2=O, C3, C4–OH is the aldol pattern.
> 3. **Cut between α and β.** A retro-aldol breaks C3–C4: C1–C3 leave as DHAP (C2 still a ketone), C4–C6 leave as G3P (the C4 hydroxyl becomes an aldehyde).[^lehninger]
> 4. **Compare glucose 6-phosphate.** The carbonyl is at C1, the β-hydroxyl at C3: a retro-aldol would cut C2–C3 into a two-carbon and a four-carbon fragment. Hence the isomerase step before aldolase in glycolysis.[^lehninger]
> 5. **Check the direction.** At 1 mM each, the cleavage is uphill ($\Delta G = +6.0$ kJ/mol); at 10 µM each, it is downhill ($-5.9$ kJ/mol). The cell's concentrations decide.

## Common misconceptions

> [!warning] "An aldol condensation always loses water"
> The C–C bond is made in the aldol addition, which stops at the β-hydroxy carbonyl. Dehydration to the enone is a separate elimination that follows only under some conditions.[^os23] Aldolase makes no enone: fructose 1,6-bisphosphate keeps both hydroxyls.

> [!warning] "A positive ΔG°′ means glycolysis cannot run through aldolase"
> $\Delta G^{\circ\prime}$ describes 1 M of everything. For a reaction that turns one molecule into two, lowering all concentrations together makes $\Delta G$ more negative (Mathematical representation), and in cells the step runs close to equilibrium in either direction.[^lehninger]

> [!warning] "Any carbonyl compound can be the nucleophile"
> Only a compound with an α-hydrogen can form an enolate.[^os23] Benzaldehyde can accept but never donate, which is what makes it a clean partner in a laboratory mixed aldol.

## Exercises

> [!question] Exercise 1 (L2)
> Write the aldol addition of two molecules of acetaldehyde in base, step by step, then the product of its dehydration.

> [!success]- Solution
> (1) Hydroxide removes an α-H of one acetaldehyde: ⁻CH₂–CHO (enolate). (2) The enolate carbon adds to the carbonyl carbon of a second acetaldehyde: CH₃–CH(O⁻)–CH₂–CHO. (3) Protonation: 3-hydroxybutanal, CH₃–CH(OH)–CH₂–CHO.[^os23] (4) Dehydration (E1cB: α-H removed, then OH⁻ leaves) gives but-2-enal, CH₃–CH=CH–CHO, conjugated with the C=O.

> [!question] Exercise 2 (L2)
> List the possible aldol products of a mixture of acetaldehyde and benzaldehyde (C₆H₅–CHO) in base. Why are there two and not four?

> [!success]- Solution
> Benzaldehyde has no α-hydrogen (its carbonyl carbon is bonded to a ring carbon that bears no H), so it cannot be a donor. The pairs are acetaldehyde→acetaldehyde (3-hydroxybutanal) and acetaldehyde→benzaldehyde (3-hydroxy-3-phenylpropanal), as `aldol_pairs` prints.

> [!question] Exercise 3 (L2)
> Sedoheptulose 7-phosphate is a 2-ketoheptose with hydroxyls on C1 and C3 to C6 and a phosphate on C7. Which bond can a retro-aldol cut, and which fragments form?

> [!success]- Solution
> Carbonyl at C2, α-carbon C3, β-hydroxyl at C4: the C3–C4 bond. C1–C3 form a dihydroxyacetone unit; C4–C7 form erythrose 4-phosphate (C4 becomes an aldehyde). This is the cleavage half of the transaldolase reaction, in which the three-carbon unit stays on the enzyme as an enamine and is added to G3P.[^lehninger]

> [!question] Exercise 4 (L3, Python)
> With invented but plausible concentrations, [F1,6BP] = 30 µM, [DHAP] = 150 µM and [G3P] = 5 µM, compute $\Delta G$ of the cleavage at 37 °C. Then find the [G3P] at which $\Delta G = 0$ with the other two fixed.

> [!success]- Solution
> ```python
> import math
> R, T, DG0 = 8.314e-3, 310.15, 23.8
> fbp, dhap, g3p = 30e-6, 150e-6, 5e-6
> print(round(DG0 + R * T * math.log(dhap * g3p / fbp), 1))
> print(f"{fbp / dhap * math.exp(-DG0 / (R * T)):.1e}")
> ```
> Output: `-3.5` kJ/mol, then `2.0e-05` M. The cleavage is favourable as long as G3P stays below about 20 µM, which the next glycolytic enzymes ensure by consuming it.

> [!question] Exercise 5 (L3)
> Sodium borohydride reduces C=N double bonds (and C=O) to single bonds. Predict what happens to a class I aldolase if borohydride is added while it is turning over its substrate, but not if it is added to the enzyme alone. What would the result show?

> [!success]- Solution
> During turnover, part of the enzyme carries the substrate as a protonated Schiff base on its lysine. Reduction converts the C=N into a C–N single bond: a secondary amine that cannot be hydrolyzed, so the substrate (or DHAP) stays covalently attached and the enzyme is inactivated. The enzyme alone has no Schiff base, so the lysine is untouched. Inactivation only in the presence of substrate, with a reduced substrate fragment found on one lysine, identifies the Schiff-base intermediate and the catalytic residue. A class II aldolase, which uses Zn²⁺ instead, would not be inactivated this way.

> [!question] Exercise 6 (L3)
> How many stereoisomers of the condensation product could form from DHAP and D-glyceraldehyde 3-phosphate, if nothing controlled the stereochemistry? Why does the cell obtain only one?

> [!success]- Solution
> DHAP has no stereocenter; D-G3P has one (its C2, which becomes C5 of the product, unchanged). The new bond creates two stereocenters, C3 and C4: $2^2 = 4$ diastereomers, all D at C5 ([[Diastereomer]]). Fructose-bisphosphate aldolase holds the enamine and the aldehyde in one orientation, so one face of each reacts and only D-fructose 1,6-bisphosphate forms.[^explorenz]

## Mastery checklist

- [ ] 1 Recognized: I can identify an aldol (β-hydroxy carbonyl) and say which partner is the donor and which the acceptor.
- [ ] 2 Understood: I can draw the enolate mechanism, explain reversibility and dehydration, and explain why mixed aldols need control.
- [ ] 3 Practiced: I can locate retro-aldol cleavage sites in sugars and compute the concentration dependence of a 1 → 2 reaction.
- [ ] 4 Applied: I can evaluate the direction of the aldolase step from measured metabolite concentrations in a pathway model.
- [ ] 5 Explained: I can explain class I and class II aldolases, why glycolysis isomerizes before cleaving, and how the enzyme controls two new stereocenters.

## References

[^os23]: [[Organic Chemistry (OpenStax)]], ch. 23 "Carbonyl Condensation Reactions" (aldol reaction, reversibility, dehydration of aldol products, mixed aldols).
[^os2313]: [[Organic Chemistry (OpenStax)]], sec. 23.13 "Some Biological Carbonyl Condensation Reactions" (biological aldols are mixed aldols made clean by enzymes; class I aldolases of animals and plants act through an enamine, class II through a zinc-stabilized enolate).
[^lehninger]: [[Lehninger Principles of Biochemistry (Nelson)]], 8th ed. (2021).
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002).
[^explorenz]: [[ExplorEnz]], entry EC 4.1.2.13 "fructose-bisphosphate aldolase" (D-fructose 1,6-bisphosphate = glycerone phosphate + D-glyceraldehyde 3-phosphate).
