---
aliases:
  - Organic Oxidation
  - Organic Reduction
  - Oxidation Level
  - Dehydrogenation
  - Hydride Transfer
  - Oxydoréduction organique
tags:
  - type/concept
  - domain/chemistry
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Redox Reaction]]"
  - "[[Electronegativity]]"
  - "[[Functional Group]]"
  - "[[Reaction Mechanism]]"
  - "[[Carbonyl Group]]"
related:
  - "[[Reduction Potential]]"
  - "[[Nucleophilic Addition]]"
  - "[[Decarboxylation]]"
  - "[[Heterocyclic Compound]]"
  - "[[Cofactor]]"
  - "[[Glycolysis]]"
  - "[[Citric Acid Cycle]]"
  - "[[Fatty Acid Metabolism]]"
  - "[[Enzyme]]"
projects: []
sources:
  - "[[Organic Chemistry (OpenStax)]]"
  - "[[Lehninger Principles of Biochemistry (Nelson)]]"
  - "[[Biochemistry (Berg)]]"
  - "[[ExplorEnz]]"
  - "[[Chemistry 2e (OpenStax)]]"
---

# Organic Redox Reaction

> [!abstract]
> In organic molecules, oxidation means a carbon gains bonds to oxygen (or nitrogen, sulfur) or loses bonds to hydrogen. Cells do it two electrons at a time, by moving a hydride ion from the substrate to NAD⁺ (or a pair of hydrogens to FAD): that is what every dehydrogenase does.

## Definition

An **organic oxidation** decreases the electron density on carbon: a carbon forms a bond to a more electronegative atom (O, N, halogen) or breaks a bond to hydrogen. An **organic reduction** does the reverse.[^os] The per-carbon oxidation state, from −4 in CH₄ to +4 in CO₂, is the **oxidation level** of that carbon.[^lehninger] Biological organic oxidations are mostly **dehydrogenations**: the substrate loses two hydrogens, one as a hydride ion (H⁻, a proton with two electrons) transferred to NAD⁺ or NADP⁺, the other as a proton released to the solvent; flavins (FAD, FMN) take both hydrogens instead.[^lehninger][^berg]

## Why it matters

- **EC numbers encode the oxidized group.** Oxidoreductases (EC 1) are subdivided by the donor group: EC 1.1 acts on CH–OH, 1.2 on aldehydes and oxo groups, 1.3 on CH–CH, 1.4 on CH–NH₂, and the next digit names the acceptor (1 for NAD⁺ or NADP⁺).[^explorenz] Reading an EC annotation in a genome or a pathway map is reading an oxidation level change (Advanced).
- **Cofactor pools must not be mixed.** NAD⁺ serves mainly catabolic oxidations and NADPH reductive biosyntheses, and cells keep the two pools at opposite ratios.[^lehninger][^berg] A [[Genome-Scale Metabolic Model]] that lets an NADH-producing reaction feed an NADPH-consuming one invents reducing power.
- **NAD-linked dehydrogenases are easy to assay.** NADH absorbs at 340 nm and NAD⁺ does not, so the rate of an NAD-linked reaction is read as an absorbance change ([[Beer-Lambert Law]]).[^lehninger]
- **A shared fold.** NAD⁺-binding domains of many dehydrogenases share one architecture, the Rossmann fold, recognizable in sequences and structures ([[Protein Domain]]).[^berg]

## Core (L2)

### Oxidation level of a carbon

Count, for one carbon: **+1 per bond to O, N or S** (×2 for a double bond), **−1 per bond to H**, **0 per bond to C**. This is the oxidation-state rule of [[Redox Reaction]] applied atom by atom (the electrons of each bond go to the more electronegative partner). Sulfur and carbon have almost the same electronegativity,[^c2e72] so counting S like O is a bookkeeping choice; it puts a thioester at the acid level, where its chemistry belongs.

| Bonds to O, N, S | Level | Examples (oxidation state of the carbon) |
|---|---|---|
| 0 | alkane | CH₄ (−4), CH₃– (−3), –CH₂– (−2) |
| 1 | alcohol, amine, thiol, ether | CH₃OH (−2), ethanol C1 (−1) |
| 2 | aldehyde, ketone, imine, hydrate, hemiacetal | HCHO (0), acetaldehyde C1 (+1), acetone C2 (+2) |
| 3 | carboxylic acid, ester, amide, thioester | HCOOH (+2), acetic acid C1 (+3) |
| 4 | CO₂, urea, carbonate | CO₂ (+4) |

Moving up one row is a two-electron oxidation; moving within a row is not redox at all. Hydrating an aldehyde, closing a sugar into a hemiacetal ([[Nucleophilic Addition]]) or hydrolyzing an ester ([[Hydrolysis]]) leaves every carbon at its level. Turning an alkane C–C into an alkene C=C keeps zero heteroatom bonds but removes one H from each carbon: also a two-electron oxidation.

### Alcohol, aldehyde, carboxylic acid

Primary alcohols oxidize to aldehydes and then to carboxylic acids, secondary alcohols to ketones; tertiary alcohols, with no H on the carbinol carbon, resist.[^os177] Ketones resist further oxidation because they lack the H on the carbonyl carbon that aldehydes have.[^os193] An aldehyde is not oxidized directly: water first adds to give a 1,1-diol (hydrate), which behaves like an alcohol and is oxidized in turn.[^os193] The hydrate is at the aldehyde level; it supplies the C–H that the oxidant removes.

Cells use the same ladder. Liver oxidizes ethanol to acetaldehyde with alcohol dehydrogenase (EC 1.1.1.1), then acetaldehyde to acetate with aldehyde dehydrogenase (EC 1.2.1.3).[^berg][^explorenz] Glyceraldehyde 3-phosphate dehydrogenase replaces the hydrate by a **thiohemiacetal**: a cysteine adds to the aldehyde, the adduct gives a hydride to NAD⁺, and the result is a thioester, at the acid level.[^os29][^berg]

### Hydride transfer to NAD⁺

![[nad-hydride-transfer-lactate.svg]]

$$\mathrm{R_2CH{-}OH + NAD^+ \rightleftharpoons R_2C{=}O + NADH + H^+}$$

> [!tip] In plain words
> An alcohol goes in, a carbonyl compound (C=O) comes out. The carbon side loses two hydrogens: one leaves as a bare proton, H⁺, the other takes two electrons along and lands on NAD⁺, making NADH. The double arrow means it can also run backward.

A basic group of the enzyme removes the O–H proton while the C–H bond pair moves, with its hydrogen nucleus, to C4 of the nicotinamide ring. The aromatic pyridinium ring of NAD⁺ ([[Heterocyclic Compound]]) becomes a neutral 1,4-dihydropyridine; NADH has two hydrogens on C4.[^lehninger] Each dehydrogenase delivers the hydride to one particular face of the ring (A or B side): the transfer is stereospecific.[^lehninger] In alcohol dehydrogenase, a Zn²⁺ ion bound to the substrate oxygen polarizes it.[^berg] Read backwards, the same step is a reduction: NADH adds a hydride to a carbonyl carbon, a nucleophilic addition with H⁻ as the nucleophile.

**NAD⁺, NADP⁺, FAD.** NADP⁺ differs from NAD⁺ by a phosphate on the 2'-OH of its adenosine ribose ([[Phosphate Ester]]), a tag that lets enzymes keep the catabolic (NAD⁺) and biosynthetic (NADPH) pools apart.[^berg] FAD takes over when the reaction is too weak to reduce NAD⁺: succinate dehydrogenase oxidizes a CH₂–CH₂ to a CH=CH with FAD because the free-energy change is insufficient for NAD⁺.[^berg] Flavins can accept one or two electrons.[^lehninger] How strongly each carrier pulls electrons is measured by its [[Reduction Potential]].

### Bio: oxidize, hydrate, oxidize

```mermaid
flowchart LR
  S["succinate<br/>CH₂–CH₂"] -- "FAD → FADH₂<br/>(EC 1.3)" --> F["fumarate<br/>CH=CH"]
  F -- "+ H₂O<br/>(not redox)" --> M["malate<br/>CH₂–CH(OH)"]
  M -- "NAD⁺ → NADH<br/>(EC 1.1)" --> O["oxaloacetate<br/>CH₂–C(=O)"]
```

The end of the [[Citric Acid Cycle]] climbs two oxidation levels on one carbon: a C–C dehydrogenation, a hydration ([[Elimination Reaction]], reversed), then an alcohol oxidation. The same three-step sequence turns a CH₂–CH₂ into a CH₂–C=O in each round of fatty acid β-oxidation ([[Fatty Acid Metabolism]]).[^berg] The Worked example does the bookkeeping.

## Advanced (L3)

- **EC numbers as oxidation-level changes.**[^explorenz]

| Enzyme | EC | Donor group oxidized | Acceptor |
|---|---|---|---|
| Alcohol dehydrogenase | 1.1.1.1 | CH–OH → C=O | NAD⁺ |
| L-lactate dehydrogenase | 1.1.1.27 | CH–OH → C=O | NAD⁺ |
| Glyceraldehyde-3-phosphate dehydrogenase (phosphorylating) | 1.2.1.12 | aldehyde → acyl phosphate | NAD⁺ |
| Pyruvate dehydrogenase (acetyl-transferring) | 1.2.4.1 | oxo acid → acyl group | a disulfide (lipoamide) |
| Succinate dehydrogenase (quinone) | 1.3.5.1 | CH–CH → C=C | a quinone (via FAD) |
| Glutamate dehydrogenase | 1.4.1.2, 1.4.1.3, 1.4.1.4 | CH–NH₂ → C=NH | NAD⁺, NAD(P)⁺, NADP⁺ |

- **Oxidizing nitrogen-bearing carbons.** Glutamate dehydrogenase removes a hydride from the α carbon of glutamate, giving an imine (Schiff base) that water hydrolyzes to α-ketoglutarate and ammonium.[^berg] Only the first step is redox; the hydrolysis stays at the same level (Exercise 4).
- **Internal redox.** Isomerases and lyases can shift oxidation level between carbons with no net change: triose phosphate isomerase turns an aldehyde carbon (+1) into a CH₂OH (−1) while the neighboring CHOH (0) becomes a ketone (+2), through an enediol ([[Tautomer]]); a simple [[Decarboxylation]] raises the carboxyl carbon by one and lowers the α carbon by one. Average oxidation states hide these moves; per-carbon states show them.
- **Capturing the energy of an oxidation.** Oxidizing an aldehyde to an acid is strongly favorable, while making an acyl phosphate from an acid and phosphate is not. Glyceraldehyde 3-phosphate dehydrogenase couples the two through its thioester intermediate, which phosphate then cleaves to give 1,3-bisphosphoglycerate ([[Glycolysis]]).[^berg] The redox step pays for the phosphorylation.

## Mathematical representation

- **Per-carbon state.** For carbon $i$ with neighbors $j$, bond orders $b_{ij}$, $h_i$ attached hydrogens and formal charge $q_i$:
$$x_i = \sum_{j \neq \mathrm{C}} b_{ij}\,\sigma_j \;-\; h_i \;+\; q_i, \qquad \sigma_j = 1 \text{ for } j \in \{\mathrm{N, O, S}\},$$
with C–C bonds contributing 0. For a neutral carbon, $\sum_j b_{ij} + h_i = 4$.
  > [!tip] In plain words
  > Score each carbon: plus one for every bond to nitrogen, oxygen or sulfur (a double bond counts twice), minus one for every hydrogen, plus its own charge. A neutral carbon with one bond to O and two hydrogens scores 1 minus 2, or $-1$.
- **Electrons transferred.** Holding the heteroatoms at fixed states, a reaction transfers $\Delta e = \sum_i x_i^{\text{products}} - \sum_i x_i^{\text{reactants}}$ electrons out of the carbon skeleton ($\Delta e > 0$: oxidation). A dehydrogenation has $\Delta e = 2$: one hydride, $\mathrm{H^- = H^+ + 2\,e^-}$, plus one proton.
- **Average versus per-carbon.** The average state $\bar{x} = \frac{1}{c}\sum_i x_i$ of [[Redox Reaction#Mathematical representation]] gives $\Delta e$ but not where the change happened; two reactions with the same $\Delta e$ can oxidize different carbons.
- **Energetics.** $\Delta G^{\circ\prime} = -nF\Delta E^{\circ\prime}$ with $n = 2$ for a hydride transfer ([[Reduction Potential]]).

## Computational representation

The rule is a pass over a molecular graph. The same toy SMILES parser as in [[Decarboxylation#Computational representation]] (open-chain, uncharged molecules only) adds implicit hydrogens from the valence of carbon:

```python
import re

TOKEN = re.compile(r"[CNOSP]|\(|\)|=")
VALENCE = {"C": 4, "N": 3, "O": 2, "S": 2, "P": 5}
COUNTED_AS_MORE_ELECTRONEGATIVE = {"N", "O", "S"}


def parse(smiles: str):
    """Acyclic, uncharged SMILES with C, N, O, S, P -> (atoms, bonds); bonds[i] = {j: order}."""
    atoms, bonds, stack, prev, order = [], [], [], None, 1
    for tok in TOKEN.findall(smiles):
        if tok == "(":
            stack.append(prev)
        elif tok == ")":
            prev = stack.pop()
        elif tok == "=":
            order = 2
        else:
            atoms.append(tok)
            bonds.append({})
            i = len(atoms) - 1
            if prev is not None:
                bonds[i][prev] = bonds[prev][i] = order
            prev, order = i, 1
    return atoms, bonds


def carbon_states(smiles: str) -> list[int]:
    """Oxidation state of each carbon: +1 per bond to N/O/S (times bond order), -1 per H, 0 per C."""
    atoms, bonds = parse(smiles)
    states = []
    for i, a in enumerate(atoms):
        if a != "C":
            continue
        hydrogens = VALENCE["C"] - sum(bonds[i].values())
        hetero = sum(b for j, b in bonds[i].items() if atoms[j] in COUNTED_AS_MORE_ELECTRONEGATIVE)
        states.append(hetero - hydrogens)
    return states


def step(a: str, b: str) -> str:
    d = sum(carbon_states(b)) - sum(carbon_states(a))
    return "not redox" if d == 0 else f"{'oxidation' if d > 0 else 'reduction'} ({abs(d)} e-)"


ladder = {"methane": "C", "methanol": "CO", "formaldehyde": "C=O",
          "formic acid": "OC=O", "carbon dioxide": "O=C=O"}
for name, smi in ladder.items():
    print(f"{name:15} {carbon_states(smi)}")

series = [("ethanol", "CCO"), ("acetaldehyde", "CC=O"), ("acetaldehyde hydrate", "CC(O)O"),
          ("acetic acid", "CC(=O)O")]
for (n1, s1), (n2, s2) in zip(series, series[1:]):
    print(f"{n1} -> {n2}: {carbon_states(s1)} -> {carbon_states(s2)}  {step(s1, s2)}")
```

```text
methane         [-4]
methanol        [-2]
formaldehyde    [0]
formic acid     [2]
carbon dioxide  [4]
ethanol -> acetaldehyde: [-3, -1] -> [-3, 1]  oxidation (2 e-)
acetaldehyde -> acetaldehyde hydrate: [-3, 1] -> [-3, 1]  not redox
acetaldehyde hydrate -> acetic acid: [-3, 1] -> [-3, 3]  oxidation (2 e-)
```

The hydrate sits exactly at the aldehyde's level, as the table predicted. Pathway databases store reactions as substrate and product structures, so the same pass can flag which reactions of a model are redox steps that must consume or produce a carrier.

## Worked example

> [!example] Two oxidation levels on one carbon: succinate to oxaloacetate
> Carbons C1 to C4 (acid forms, C1 and C4 the carboxyls):
>
> | Compound | C1 | C2 | C3 | C4 | $\sum x_i$ | Step |
> |---|---:|---:|---:|---:|---:|---|
> | succinate | +3 | −2 | −2 | +3 | +2 | |
> | fumarate | +3 | −1 | −1 | +3 | +4 | +2: oxidation, FAD |
> | malate | +3 | −2 | 0 | +3 | +4 | 0: hydration, no carrier |
> | oxaloacetate | +3 | −2 | +2 | +3 | +6 | +2: oxidation, NAD⁺ |
>
> 1. **Dehydrogenation of C2–C3.** Each carbon loses one H: both go from −2 to −1. No heteroatom is involved, so there is no O–H to deprotonate and no hydride donor of the alcohol type; the reaction is too weak for NAD⁺ and uses FAD.[^berg]
> 2. **Hydration.** Water adds across C2=C3: C3 gains an OH (+1) and C2 gains an H (−1). The sum is unchanged: adding oxygen was not an oxidation.
> 3. **Alcohol oxidation.** C3 loses its H as a hydride to NAD⁺ and its O–H proton to a base: 0 → +2.
> 4. **Net.** $+4$ in total, four electrons: one FADH₂ and one NADH, the yield of these steps in the cycle.[^berg]

## Common misconceptions

> [!warning] "Adding oxygen to a molecule oxidizes it"
> Only if a carbon gains a bond to O without losing one elsewhere. Hydration of fumarate or of an aldehyde adds a whole water: in fumarate one carbon goes up by one and its neighbor down by one; in an aldehyde the same carbon trades its C=O for two C–O single bonds. The per-carbon sum is unchanged (Worked example, step 2).

> [!warning] "NADH carries two hydrogen atoms"
> NAD⁺ accepts one hydride, a hydrogen nucleus with two electrons; the substrate's second hydrogen is released as a proton, hence "NADH + H⁺".[^lehninger] FADH₂, by contrast, does carry both.

> [!warning] "A redox-neutral reaction leaves every carbon unchanged"
> Isomerizations and decarboxylations move oxidation level between carbons with a zero net change (Advanced). Per-carbon bookkeeping is needed to see where the chemistry happens.

> [!warning] "Ketones oxidize to acids like aldehydes"
> A ketone has no H on its carbonyl carbon, so it resists oxidation;[^os193] cells break ketone C–C bonds by other routes, such as thiolysis or decarboxylation.

## Exercises

> [!question] Exercise 1 (L2)
> Give the oxidation state of each carbon in acetone, urea and glycerol.

> [!success]- Solution
> Acetone: CH₃ −3, C=O +2, CH₃ −3. Urea: one carbon with C=O (+2) and two C–N (+2): +4, the CO₂ level, with nothing left to oxidize. Glycerol: CH₂OH −1, CHOH 0, CH₂OH −1.

> [!question] Exercise 2 (L2)
> Classify as oxidation, reduction or neither: (a) fumarate + H₂O → malate; (b) malate + NAD⁺ → oxaloacetate + NADH + H⁺; (c) glyceraldehyde → dihydroxyacetone; (d) acetaldehyde + H₂O → its hydrate.

> [!success]- Solution
> (a) neither; (b) oxidation by two electrons; (c) neither overall, although C1 goes from +1 to −1 and C2 from 0 to +2; (d) neither. With `step` from the Computational representation: `step("OC(=O)C=CC(=O)O", "OC(=O)CC(O)C(=O)O")` prints `not redox`, `step("OC(=O)CC(O)C(=O)O", "OC(=O)CC(=O)C(=O)O")` prints `oxidation (2 e-)`, and `carbon_states("OCC(O)C=O")`, `carbon_states("OCC(=O)CO")` give `[-1, 0, 1]` and `[-1, 2, -1]`.

> [!question] Exercise 3 (L2)
> Why does malate dehydrogenase use NAD⁺ but succinate dehydrogenase FAD? Why can no NAD-linked dehydrogenase oxidize oxaloacetate's ketone carbon further?

> [!success]- Solution
> An alcohol C–H next to an O–H gives up a hydride readily, and the alcohol/ketone step is strong enough to reduce NAD⁺; the CH₂–CH₂ dehydrogenation is not, so it uses FAD.[^berg] A ketone carbon has no H left to give as a hydride.[^os193]

> [!question] Exercise 4 (L3, Python)
> Classify the steps of one round of β-oxidation, using acids as models (butyric → crotonic → 3-hydroxybutyric → acetoacetic acid), and the two steps of glutamate dehydrogenase (glutamate → imine → α-ketoglutarate).

> [!success]- Solution
> ```python
> beta_ox = [("butyric acid", "CCCC(=O)O"), ("crotonic acid", "CC=CC(=O)O"),
>            ("3-hydroxybutyric acid", "CC(O)CC(=O)O"), ("acetoacetic acid", "CC(=O)CC(=O)O")]
> for (n1, s1), (n2, s2) in zip(beta_ox, beta_ox[1:]):
>     print(f"{n1:21} -> {n2:21} {step(s1, s2)}")
> glu, imino, akg = "NC(CCC(=O)O)C(=O)O", "N=C(CCC(=O)O)C(=O)O", "O=C(CCC(=O)O)C(=O)O"
> print("glutamate -> imine:", step(glu, imino), "| imine -> 2-oxoglutarate:", step(imino, akg))
> ```
> ```text
> butyric acid          -> crotonic acid         oxidation (2 e-)
> crotonic acid         -> 3-hydroxybutyric acid not redox
> 3-hydroxybutyric acid -> acetoacetic acid      oxidation (2 e-)
> glutamate -> imine: oxidation (2 e-) | imine -> 2-oxoglutarate: not redox
> ```
> β-oxidation repeats the succinate pattern: FAD, water, NAD⁺.[^berg] In glutamate dehydrogenase, the hydride transfer makes the imine; hydrolysis to the ketone and ammonium is not redox.

> [!question] Exercise 5 (L3)
> Write the glyceraldehyde 3-phosphate dehydrogenase reaction as steps with the oxidation level of C1, and explain what the cysteine adds.

> [!success]- Solution
> Aldehyde (+1) → thiohemiacetal with the active-site Cys (+1, two heteroatom bonds: not redox) → thioester after hydride transfer to NAD⁺ (+3) → acyl phosphate after attack of phosphate (+3, an acyl substitution).[^os29][^berg] The cysteine plays the role of water in the hydrate route: it creates a tetrahedral carbon still bearing an H. Unlike a hydrate, it yields a thioester, an activated acid whose energy is kept as the acyl phosphate of 1,3-bisphosphoglycerate.

> [!question] Exercise 6 (L3)
> For each enzyme, give the group oxidized and the acceptor from its EC number: EC 1.1.1.37 (malate dehydrogenase), EC 1.2.1.3, EC 1.3.5.1, EC 1.4.1.3.

> [!success]- Solution
> 1.1.1.37: CH–OH, NAD⁺ or NADP⁺ class (malate dehydrogenase uses NAD⁺). 1.2.1.3: aldehyde, NAD⁺ (aldehyde dehydrogenase). 1.3.5.1: CH–CH, a quinone (succinate dehydrogenase). 1.4.1.3: CH–NH₂, NAD⁺ or NADP⁺ (glutamate dehydrogenase).[^explorenz]

## Mastery checklist

- [ ] 1 Recognized: I can rank alcohol, aldehyde, carboxylic acid and CO₂ by oxidation level and name NAD⁺ and FAD as carriers.
- [ ] 2 Understood: I can explain hydride transfer to C4 of NAD⁺, why hydration is not redox, and when FAD replaces NAD⁺.
- [ ] 3 Practiced: I can compute per-carbon oxidation states by hand and in code and classify the steps of a pathway.
- [ ] 4 Applied: I checked the redox steps and carrier balance of a real pathway (KEGG map or metabolic model) and read the EC numbers of its dehydrogenases.
- [ ] 5 Explained: I can explain internal redox, NAD⁺ versus NADP⁺ pools, and how glyceraldehyde 3-phosphate dehydrogenase captures the energy of an oxidation.

## References

[^os]: [[Organic Chemistry (OpenStax)]], treatment of oxidation and reduction in organic chemistry (oxidation as formation of bonds between carbon and O, N or halogen, or breaking of C–H bonds) (section not verified).
[^os177]: [[Organic Chemistry (OpenStax)]], sec. 17.7 "Oxidation of Alcohols" (primary alcohols to aldehydes or carboxylic acids, secondary to ketones, tertiary alcohols unreactive; laboratory oxidants).
[^os193]: [[Organic Chemistry (OpenStax)]], sec. 19.3 "Oxidation of Aldehydes and Ketones" (aldehydes are easily oxidized and ketones resist because they lack the –CHO hydrogen; aldehyde oxidation proceeds through 1,1-diols, the hydrates).
[^os29]: [[Organic Chemistry (OpenStax)]], ch. 29 "The Organic Chemistry of Metabolic Pathways" (glycolysis step 6: cysteine adds to glyceraldehyde 3-phosphate, the adduct is oxidized by NAD⁺ to a thioester, then phosphate gives the acyl phosphate).
[^lehninger]: [[Lehninger Principles of Biochemistry (Nelson)]], 8th ed. (2021), treatment of biological oxidation-reduction reactions (oxidation states of carbon in the biosphere; dehydrogenation; NAD⁺ and NADP⁺ accept a hydride ion at C4 of the nicotinamide ring, the other hydrogen released as H⁺; stereospecific transfer to the A or B side; NADH absorbs at 340 nm; high [NAD⁺]/[NADH] and [NADPH]/[NADP⁺] ratios; flavin nucleotides accept one or two electrons) (chapter numbers not verified).
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of activated carriers (NAD⁺, NADP⁺ and its 2'-phosphate, NADPH in reductive biosynthesis; FAD), of glycolysis and fermentation (glyceraldehyde 3-phosphate dehydrogenase thioester intermediate coupling oxidation to acyl-phosphate formation; alcohol dehydrogenase and its zinc; the NAD⁺-binding Rossmann fold of dehydrogenases), of the citric acid cycle (succinate dehydrogenase uses FAD because the free-energy change is insufficient to reduce NAD⁺; malate dehydrogenase; NADH and FADH₂ yield), of fatty acid oxidation (oxidation, hydration, oxidation), of amino acid degradation (glutamate dehydrogenase: oxidative deamination through a Schiff base) and of ethanol metabolism in the liver (alcohol and aldehyde dehydrogenases).
[^explorenz]: [[ExplorEnz]], IUBMB Enzyme List: EC 1.1 (CH–OH donors), 1.2 (aldehyde or oxo donors), 1.3 (CH–CH donors), 1.4 (CH–NH₂ donors); acceptor sub-subclasses 1.x.1 (NAD⁺ or NADP⁺), 1.2.4 (disulfide), 1.3.5 (quinone); entries 1.1.1.1, 1.1.1.27, 1.1.1.37, 1.2.1.3, 1.2.1.12, 1.2.4.1, 1.3.5.1, 1.4.1.2, 1.4.1.3, 1.4.1.4.
[^c2e72]: [[Chemistry 2e (OpenStax)]], ch. 7, §7.2 "Covalent Bonding" (Pauling electronegativity values: C and S both 2.5).
