---
aliases:
  - Nucleophilic Addition Reaction
  - Carbonyl Addition
  - Hemiacetal
  - Hemiketal
  - Acetal
  - Imine
  - Schiff Base
  - Carbinolamine
  - Enamine
  - Addition nucléophile
tags:
  - type/concept
  - domain/chemistry
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Carbonyl Group]]"
  - "[[Nucleophile]]"
  - "[[Electrophile]]"
  - "[[Reaction Mechanism]]"
  - "[[Acid-Base Equilibrium]]"
  - "[[Chirality]]"
related:
  - "[[Nucleophilic Acyl Substitution]]"
  - "[[Aldol Reaction]]"
  - "[[Carbohydrate]]"
  - "[[Diastereomer]]"
  - "[[Tautomer]]"
  - "[[Hydrolysis]]"
  - "[[Elimination Reaction]]"
  - "[[Cofactor]]"
  - "[[Amino Acid Metabolism]]"
  - "[[Glycolysis]]"
  - "[[Post-Translational Modification]]"
  - "[[Molecular Representation]]"
projects: []
sources:
  - "[[Organic Chemistry (OpenStax)]]"
  - "[[IUPAC Gold Book]]"
  - "[[Lehninger Principles of Biochemistry (Nelson)]]"
  - "[[Biochemistry (Berg)]]"
  - "[[Daylight Theory Manual]]"
  - "[[NIST Atomic Weights and Isotopic Compositions]]"
---

# Nucleophilic Addition

> [!abstract]
> A nucleophile adds to the carbon of an aldehyde or ketone C=O, which becomes tetrahedral. With an alcohol the product is a hemiacetal, the reaction that closes sugars into rings; with an amine, water is lost and a C=N imine forms, the Schiff base by which lysines and pyridoxal phosphate grip their substrates.

## Definition

In a **nucleophilic addition**, a nucleophile bonds to the electrophilic carbon of an aldehyde or ketone; the C=O π electrons move onto the oxygen, and the trigonal carbon becomes a tetrahedral one. The tetrahedral intermediate then either takes up a proton, giving an addition product with an OH group, or loses its oxygen as water, giving a new double bond between the carbon and the nucleophile.[^os19] The second route is followed by primary amines, which give **imines** (R₂C=NR), and by secondary amines, which give **enamines**.[^os198] An imine whose nitrogen carries a carbon substituent (R₂C=NR′, R′ ≠ H) is a **Schiff base**.[^iupac-s]

## Why it matters

- **Sugars are hemiacetals.** Pentoses and hexoses exist mostly as rings closed by an internal addition of a hydroxyl to the carbonyl. Ring closure creates the anomeric stereocenter, and the glycosidic bonds of every polysaccharide and nucleotide are acetals built on it ([[Carbohydrate]], [[Diastereomer]]).
- **Covalent catalysis.** Class I aldolases bind their substrate as a Schiff base with an active-site lysine ([[Aldol Reaction]]);[^os2313] pyridoxal phosphate (PLP) enzymes hold the cofactor and then the amino acid substrate as Schiff bases ([[Cofactor]], [[Amino Acid Metabolism]]).[^lehninger]
- **Annotating a reaction.** A database reaction is a set of bond changes. Hemiacetal formation, ring closure and imine formation are each two or three edits on the molecular graph, which can be computed from an atom-mapped reaction SMILES (Computational representation, [[Molecular Representation]]).[^daylight]
- **Glycation in proteomics.** Glucose also adds non-enzymatically to protein amino groups; a glycated peptide carries a predictable mass shift (Exercise 5, [[Post-Translational Modification]]).[^lehninger]

## Core (L2)

### Mechanism

```mermaid
flowchart LR
  C["R₂C=O<br/>aldehyde or ketone"] -->|"Nu: adds to C"| T["tetrahedral alkoxide<br/>R₂C(O⁻)Nu"]
  T -->|"+ H⁺"| A["addition product R₂C(OH)Nu<br/>hydrate, hemiacetal"]
  A -->|"Nu = OR′: + R′OH, H⁺, − H₂O"| AC["acetal R₂C(OR′)₂<br/>glycoside"]
  T -->|"Nu = RNH₂: + H⁺"| CA["carbinolamine<br/>R₂C(OH)NHR"]
  CA -->|"H⁺, − H₂O"| IM["imine R₂C=NR<br/>(Schiff base)"]
```

- **Addition, then protonation.** Strong nucleophiles (hydride, carbanions) add irreversibly; weak, neutral ones (water, alcohols, amines) add reversibly, and acid catalysis helps them by protonating the carbonyl oxygen.[^os19]
- **Aldehydes react faster than ketones.** A ketone carries two carbon groups that crowd the approaching nucleophile and, by donating electrons, reduce the positive character of the carbonyl carbon; an aldehyde has one.[^os19]
- **Reversibility.** Hydrates, hemiacetals and imines form in equilibria; the position depends on the structure, and on removing or supplying water ([[Hydrolysis]]).[^os19]

### Hemiacetals and acetals: rings of sugars

- An alcohol adds to an aldehyde to give a **hemiacetal**, R–CH(OH)–OR′ (from a ketone, a hemiketal). Under acid catalysis, a second alcohol replaces the OH, with loss of water, to give an **acetal**, R–CH(OR′)₂.[^os19]
- When the OH and the carbonyl belong to the same molecule, the addition closes a ring. In D-glucose, the C5 hydroxyl adds to the C1 aldehyde to give the six-membered pyranose ring, and C1 becomes a new stereocenter: the anomeric carbon, with α and β anomers.[^os255] Fructose closes a five-membered ring by addition of its C5 hydroxyl to its C2 ketone.[^lehninger] The details (anomer equilibrium, mutarotation, reducing ends) are in [[Carbohydrate#Core (L1)]] and [[Diastereomer#Epimers and anomers of sugars]].
- A **glycosidic bond** is the acetal: the anomeric OH of the hemiacetal is replaced by the OR of another sugar or of a base. The ring can no longer open, and only acid or an enzyme cleaves it ([[Hydrolysis]]).[^os19][^lehninger]

### Imines and Schiff bases

- A primary amine adds to the carbonyl to give a **carbinolamine**, which loses water to give the imine; the reaction is acid-catalyzed and reversible.[^os198]
- **pH optimum.** Imine formation is fastest in weakly acidic solution, around pH 4 to 5. At low pH the amine is fully protonated and no longer nucleophilic; at high pH there is too little acid to protonate the carbinolamine OH so that it leaves as water.[^os198] A secondary amine cannot lose an N–H after the dehydration, so the iminium ion loses a proton from the α-carbon instead and an enamine forms.[^os198]
- **Lysine Schiff bases in enzymes.**
  - *Class I aldolases* (animals and plants) form a protonated Schiff base between an active-site lysine and the ketone of their substrate, and run the C–C cleavage through an enamine; class II aldolases (fungi and bacteria) use a Zn²⁺ ion instead ([[Aldol Reaction]]).[^os2313][^lehninger]
  - *PLP enzymes*: the aldehyde of pyridoxal phosphate is bound as a Schiff base to an active-site lysine (the internal aldimine). The amino group of the substrate amino acid displaces the lysine (transimination) to form a new Schiff base (the external aldimine), after which the conjugated pyridine ring of PLP acts as an electron sink for transamination, decarboxylation or racemization at the α-carbon ([[Decarboxylation]]).[^lehninger][^berg]
  - *Rhodopsin*: the visual pigment retinal is attached to its protein by a protonated Schiff base with a lysine ([[Cis-Trans Isomerism]]).[^berg]

## Advanced (L3)

- **Faces and anomers.** The carbonyl is planar, so a nucleophile can add to either face. In ring closure, the rest of the sugar is already chiral, so the two faces give diastereomers (α and β), not enantiomers, and in unequal amounts ([[Diastereomer]], [[Carbonyl Group#Advanced (L3)]]).
- **Why rings win.** An intermolecular addition must bring two molecules together, while ring closure only needs the chain to fold. Comparing the two equilibrium constants gives a quantity with units of concentration (Mathematical representation): the hydroxyl tethered five atoms away behaves as if it were present at a high local concentration, which is why sugars of five and six carbons cyclize ([[Conformational Analysis]]).
- **Schiff bases as electron sinks.** A protonated imine, C=NH⁺–R, is more electron-withdrawing than C=O: accepting the electrons of a breaking bond turns it into a neutral enamine instead of an anion. This is the shared logic of class I aldolases and PLP enzymes ([[Carbonyl Group#The problem enzymes solve]]).[^lehninger]
- **Non-enzymatic glycation.** Glucose reacts with protein amino groups to form Schiff bases that rearrange into stable adducts; the glycated fraction of hemoglobin (HbA1c) integrates blood glucose over weeks and is used to monitor diabetes.[^lehninger] In mass spectrometry the modification appears as a fixed mass increment on lysines or N-termini (Exercise 5, [[Mass Spectrometry]]).

## Mathematical representation

**A reaction as a graph edit.** Let the reactants and products share one set of mapped atoms $V$ (atom map: each reactant atom has a numbered partner in the products). Bond orders $b_R, b_P : \binom{V}{2} \to \{0, 1, 2, 3\}$ (0 = no bond) and hydrogen counts $h_R, h_P : V \to \mathbb{N}$ describe the two sides. The **reaction center** is

$$C = \{\{u, v\} : b_R(u, v) \neq b_P(u, v)\},$$

with edits $\Delta b = b_P - b_R$. For an atom whose formal charge is unchanged, the valence $\sum_{u} b(v, u) + h(v)$ is the same on both sides, a check on any mapped reaction.

> [!tip] In plain words
> Compare each pair of atoms before and after the reaction and keep only the pairs whose bond changed: made, broken, or gone from double to single. All the other bonds are scenery. The short list that is left shows where the reaction happens.

- Addition (hemiacetal, ring closure): $\Delta b(\mathrm{C}, \mathrm{O_{carbonyl}}) = -1$, $\Delta b(\mathrm{C}, \mathrm{Nu}) = +1$, and one H moves from the nucleophile to the carbonyl oxygen.
- Imine formation: $\Delta b(\mathrm{C}, \mathrm{O}) = -2$, $\Delta b(\mathrm{C}, \mathrm{N}) = +2$; two H move from N to O, which leaves as water.

**Equilibria.** For an intermolecular addition C=O + NuH ⇌ adduct, $K_{\text{inter}} = \dfrac{[\text{adduct}]}{[\text{C=O}][\text{NuH}]}$ (units M⁻¹). For a ring closure, $K_{\text{ring}} = \dfrac{[\text{ring}]}{[\text{open chain}]}$ is dimensionless. The ratio $K_{\text{ring}} / K_{\text{inter}}$, for the same pair of groups, has units of concentration: the effective concentration of the tethered nucleophile.

## Computational representation

**Reaction SMILES** writes a reaction as `reactants>agents>products`, with molecules separated by `.`; atom maps, written as `:n` inside bracket atoms, pair each reactant atom with its product atom.[^daylight] The parser below reads only bracket atoms with maps (enough for mapped reactions), then computes the reaction center as the set of bonds whose order changes.

```python
import re

TOKEN = re.compile(r"\[([A-Z][a-z]?)(H\d?)?([+-]?):(\d+)\]|([=#-])|(\()|(\))|(\d)|(\.)")


def parse(smiles: str):
    """Atom-mapped SMILES (bracket atoms only) -> ({map: (element, H, charge)}, {frozenset(pair): order})."""
    atoms, bonds, rings, branch = {}, {}, {}, []
    prev, order = None, 1
    for m in TOKEN.finditer(smiles):
        el, hs, charge, amap, bond, open_, close, digit, dot = m.groups()
        if amap:
            a = int(amap)
            atoms[a] = (el, int(hs[1:] or 1) if hs else 0, charge)
            if prev is not None:
                bonds[frozenset((prev, a))] = order
            prev, order = a, 1
        elif bond:
            order = {"-": 1, "=": 2, "#": 3}[bond]
        elif open_:
            branch.append(prev)
        elif close:
            prev = branch.pop()
        elif digit:                       # ring closure: open it, or bond back to its opening atom
            if digit in rings:
                bonds[frozenset((rings.pop(digit), prev))] = 1
            else:
                rings[digit] = prev
        elif dot:                         # '.' separates molecules
            prev = None
    return atoms, bonds


def reaction_edits(rxn: str):
    """Bond-order changes and hydrogen moves between the two sides of 'reactants>agents>products'."""
    reactants, _agents, products = rxn.split(">")
    (ra, rb), (pa, pb) = parse(reactants), parse(products)
    assert set(ra) == set(pa), "every mapped atom must appear on both sides"
    edits = []
    for pair in sorted(set(rb) | set(pb), key=sorted):
        before, after = rb.get(pair, 0), pb.get(pair, 0)
        if before != after:
            i, j = sorted(pair)
            edits.append(f"{ra[i][0]}{i}-{ra[j][0]}{j}: {before}->{after}")
    moved_h = {f"{ra[a][0]}{a}": f"{ra[a][1]}->{pa[a][1]}" for a in ra if ra[a][1] != pa[a][1]}

    def valence(atoms, bonds, a):
        return atoms[a][1] + sum(o for p, o in bonds.items() if a in p)
    conserved = all(valence(ra, rb, a) == valence(pa, pb, a) for a in ra if ra[a][2] == pa[a][2])
    return edits, moved_h, conserved


REACTIONS = {
    "hemiacetal": "[CH3:1][CH:2]=[O:3].[CH3:4][OH:5]>>[CH3:1][CH:2]([OH:3])[O:5][CH3:4]",
    "ring closure": "[O:1]=[CH:2][CH2:3][CH2:4][CH2:5][CH2:6][OH:7]>>[OH:1][CH:2]1[CH2:3][CH2:4][CH2:5][CH2:6][O:7]1",
    "imine": "[CH3:1][C:2](=[O:3])[CH3:4].[CH3:5][NH2:6]>[H+]>[CH3:1][C:2](=[N:6][CH3:5])[CH3:4].[OH2:3]",
}
for name, rxn in REACTIONS.items():
    edits, moved_h, conserved = reaction_edits(rxn)
    print(f"{name:12} bonds {edits}  H {moved_h}  valences conserved: {conserved}")
```

```text
hemiacetal   bonds ['C2-O3: 2->1', 'C2-O5: 0->1']  H {'O3': '0->1', 'O5': '1->0'}  valences conserved: True
ring closure bonds ['O1-C2: 2->1', 'C2-O7: 0->1']  H {'O1': '0->1', 'O7': '1->0'}  valences conserved: True
imine        bonds ['C2-O3: 2->0', 'C2-N6: 0->2']  H {'O3': '0->2', 'N6': '2->0'}  valences conserved: True
```

The three reactions are acetaldehyde + methanol, the ring closure of 5-hydroxypentanal (the minimal model of a pyranose: same atoms in the ring as glucose's C1 to C5 and O5), and acetone + methylamine with acid as agent. The hemiacetal and the ring closure have the **same edit pattern**: intramolecular or not, the chemistry is one addition. The parser is deliberately minimal (no organic-subset atoms, no aromaticity, no stereo marks); real toolkits read full reaction SMILES and can also infer missing atom maps, a harder problem.

## Worked example

> [!example] Following the C1 aldehyde of D-glucose
> 1. **Nucleophile and electrophile.** In open-chain D-glucose, the C1 aldehyde is the electrophile. Five hydroxyls are candidate nucleophiles; the C5-OH reaches C1 through a strain-free six-membered ring (C1 to C5 plus O5).
> 2. **Addition.** A lone pair of O5 adds to C1, the C=O π electrons move to O1, and a proton transfer from O5 to O1 completes the hemiacetal: the same two edits as the ring closure above, `C1=O1: 2->1` and `C1-O5: 0->1`.
> 3. **New stereocenter.** C1 now carries four different groups (H, O1H, O5, C2). Attack on one face of the planar aldehyde gives one anomer, on the other face the other: α and β-D-glucopyranose.[^os255]
> 4. **Glycoside.** In maltose, the O1 of one glucose is replaced by O4 of a second glucose: an acetal. That anomeric carbon can no longer open, so its α configuration is fixed in the bond name, α1→4 ([[Diastereomer]]).
> 5. **Imine instead.** With an amine, such as a protein lysine, the same C1 gives a carbinolamine, then a Schiff base after loss of water: the first step of glycation.[^lehninger]

## Common misconceptions

> [!warning] "A hemiacetal is a stable ether"
> The ring oxygen of a sugar is bonded to a carbon that also carries an OH: together they form a hemiacetal, which reopens in water (mutarotation). Only the acetal of a glycosidic bond is locked ([[Carbohydrate]]).[^os19]

> [!warning] "Imines form fastest in strong acid, since the reaction is acid-catalyzed"
> Strong acid protonates the amine, which then cannot add. The rate peaks around pH 4 to 5, where enough free amine and enough acid coexist.[^os198] Enzymes solve the same trade-off by positioning acids and bases next to the substrate.

> [!warning] "Addition to a carbonyl always makes a racemic mixture"
> Only when the reactants and the environment are achiral. A chiral molecule (the rest of a sugar) or an enzyme makes the two faces inequivalent, and the products are diastereomers in unequal amounts, or a single stereoisomer.

## Exercises

> [!question] Exercise 1 (L2)
> Give the product of: (a) propanal with one equivalent of ethanol; (b) the same with excess ethanol and acid, removing water; (c) cyclohexanone with methylamine at pH 5; (d) acetone with dimethylamine.

> [!success]- Solution
> (a) Hemiacetal: CH₃CH₂CH(OH)OCH₂CH₃, in equilibrium with the reactants. (b) Acetal: CH₃CH₂CH(OCH₂CH₃)₂ + H₂O; removing water pulls the equilibrium. (c) Imine: cyclohexylidene–N–CH₃ + H₂O. (d) A secondary amine cannot form a neutral imine: the iminium ion loses an α-proton to give an enamine, CH₂=C(CH₃)–N(CH₃)₂.[^os198]

> [!question] Exercise 2 (L2)
> Fructose is a ketohexose. Which hydroxyl closes its five-membered ring, which carbon becomes the anomeric carbon, and is the product a hemiacetal or a hemiketal?

> [!success]- Solution
> The C5 hydroxyl adds to the C2 ketone,[^lehninger] giving a ring of five atoms (C2, C3, C4, C5, O5). C2, the former carbonyl carbon, is the anomeric carbon. Addition of an alcohol to a ketone gives a hemiketal.

> [!question] Exercise 3 (L2)
> Using the Henderson-Hasselbalch equation and pKa 10.8 for the lysine side chain,[^berg] compute the fraction of free (nucleophilic) lysine amine at pH 7.0 and pH 9.0. What does this suggest about the active-site lysine of a Schiff-base enzyme?

> [!success]- Solution
> $f = 1/(1 + 10^{10.8 - \mathrm{pH}})$: $1.6 \times 10^{-4}$ at pH 7.0 and $1.6 \times 10^{-2}$ at pH 9.0. With a solution pKa, almost no lysine would be reactive at pH 7, so the enzyme must either lower the pKa of its lysine (for example with a nearby positive charge or a hydrophobic environment) or remove the proton with a general base at the right moment ([[Functional Group#Advanced (L3)]]).

> [!question] Exercise 4 (L3, Python)
> PLP enzymes swap the lysine of the internal aldimine for the substrate amine (transimination). With the functions above, compute the edits of the model reaction `[CH3:1][CH:2]=[N:3][CH3:4].[CH3:5][NH2:6]>>[CH3:1][CH:2]=[N:6][CH3:5].[CH3:4][NH2:3]`, where N3 plays the lysine and N6 the substrate. How many bonds change, and through which intermediate would the reaction pass?

> [!success]- Solution
> ```python
> transimination = "[CH3:1][CH:2]=[N:3][CH3:4].[CH3:5][NH2:6]>>[CH3:1][CH:2]=[N:6][CH3:5].[CH3:4][NH2:3]"
> print(reaction_edits(transimination))
> ```
> Output: `(['C2-N3: 2->0', 'C2-N6: 0->2'], {'N3': '0->2', 'N6': '2->0'}, True)`. Two bonds change and two hydrogens move between the nitrogens. Mechanistically, the substrate amine adds to the C=N (a nucleophilic addition to an imine, the analogue of a carbonyl) to give a tetrahedral intermediate carrying both nitrogens (a gem-diamine), which then expels the lysine. The net edit hides that intermediate: graph edits describe what changes, not how.

> [!question] Exercise 5 (L3, Python)
> A glucose that forms a Schiff base with a lysine adds its own atoms and loses one water. Compute the elemental formula and the monoisotopic mass of the increment, using ¹²C = 12 exactly, ¹H = 1.00782503223 u and ¹⁶O = 15.99491461957 u.[^nist] Compare with the mass of a hexose residue inside a glycan.

> [!success]- Solution
> ```python
> MONO = {"C": 12.0, "H": 1.00782503223, "O": 15.99491461957}
> glucose, water = {"C": 6, "H": 12, "O": 6}, {"H": 2, "O": 1}
> shift = {el: glucose[el] - water.get(el, 0) for el in glucose}
> print(shift, round(sum(MONO[el] * n for el, n in shift.items()), 4))
> ```
> Output: `{'C': 6, 'H': 10, 'O': 5} 162.0528`. The increment is C₆H₁₀O₅, 162.0528 u, identical to a hexose residue in a polysaccharide, since a glycosidic bond also forms with loss of one water. Mass alone cannot tell a glycated lysine from a hexose attached by another chemistry: the site and fragmentation must decide ([[Mass Spectrometry]]).

## Mastery checklist

- [ ] 1 Recognized: I can identify hemiacetals, acetals, imines (Schiff bases) and enamines in a structure.
- [ ] 2 Understood: I can draw the addition mechanism, explain why aldehydes beat ketones, why imine formation peaks near pH 4 to 5, and why sugars close into rings.
- [ ] 3 Practiced: I can predict products with alcohols and amines and compute a reaction center from an atom-mapped reaction SMILES.
- [ ] 4 Applied: I can annotate the Schiff-base steps of aldolase and of a PLP enzyme in a pathway database entry, and the mass shift of glycation in proteomics data.
- [ ] 5 Explained: I can explain Schiff bases as electron sinks, the stereochemistry of ring closure, and what a graph edit leaves out of a mechanism.

## References

[^os19]: [[Organic Chemistry (OpenStax)]], ch. 19 "Aldehydes and Ketones: Nucleophilic Addition Reactions".
[^os198]: [[Organic Chemistry (OpenStax)]], sec. 19.8 "Nucleophilic Addition of Amines: Imine and Enamine Formation" (carbinolamine intermediate, acid catalysis, rate maximum near pH 4 to 5 and its explanation, enamines from secondary amines).
[^os255]: [[Organic Chemistry (OpenStax)]], sec. 25.5 "Cyclic Structures of Monosaccharides: Anomers".
[^os2313]: [[Organic Chemistry (OpenStax)]], sec. 23.13 "Some Biological Carbonyl Condensation Reactions" (class I aldolases of animals and plants act through an enamine; class II aldolases use a zinc-stabilized enolate).
[^iupac-s]: [[IUPAC Gold Book]], entries "Schiff bases" (S05498): imines bearing a hydrocarbyl group on the nitrogen atom, R₂C=NR′ (R′ ≠ H); and "imines" (I02957): compounds RN=CR₂ (R = H, hydrocarbyl).
[^lehninger]: [[Lehninger Principles of Biochemistry (Nelson)]], 8th ed. (2021).
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002).
[^daylight]: [[Daylight Theory Manual]], ch. 3 "SMILES - A Simplified Chemical Language" (reaction SMILES and atom maps).
[^nist]: [[NIST Atomic Weights and Isotopic Compositions]], relative atomic masses of ¹H, ¹²C and ¹⁶O.
