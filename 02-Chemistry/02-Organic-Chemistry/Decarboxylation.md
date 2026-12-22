---
aliases:
  - Decarboxylase
  - Carboxy-Lyase
  - Oxidative Decarboxylation
  - β-Keto Acid Decarboxylation
  - Décarboxylation
tags:
  - type/concept
  - domain/chemistry
  - domain/biology
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Functional Group]]"
  - "[[Reaction Mechanism]]"
  - "[[Resonance (Chemistry)]]"
  - "[[Tautomer]]"
  - "[[Carbonyl Group]]"
related:
  - "[[Claisen Condensation]]"
  - "[[Organic Redox Reaction]]"
  - "[[Cofactor]]"
  - "[[Citric Acid Cycle]]"
  - "[[Glycolysis]]"
  - "[[Gluconeogenesis]]"
  - "[[Fatty Acid Metabolism]]"
  - "[[Amino Acid Metabolism]]"
  - "[[Enzyme Catalysis]]"
projects: []
sources:
  - "[[Organic Chemistry (OpenStax)]]"
  - "[[Biochemistry (Berg)]]"
  - "[[Lehninger Principles of Biochemistry (Nelson)]]"
  - "[[ExplorEnz]]"
  - "[[NIST Atomic Weights and Isotopic Compositions]]"
  - "[[Weininger 1988 - SMILES, a Chemical Language and Information System]]"
  - "[[Radzicka 1995 - A Proficient Enzyme]]"
  - "[[Dang 2009 - Cancer-Associated IDH1 Mutations Produce 2-Hydroxyglutarate]]"
---

# Decarboxylation

> [!abstract]
> Decarboxylation removes a carboxyl group as CO₂. It is easy only when the electron pair left behind has somewhere to go, such as a carbonyl two atoms away (β-keto acids) or a cofactor that enzymes supply (TPP, PLP).

## Definition

**Decarboxylation** is the loss of a carboxyl group as carbon dioxide: $\mathrm{R{-}COOH \to R{-}H + CO_2}$. The bond between the carboxyl carbon and the α carbon breaks heterolytically: CO₂ leaves and the bonding pair stays on the α carbon, which must then be protonated. It is not a general reaction of carboxylic acids. On heating it is limited to acids with a second carbonyl group two atoms from the carboxyl, that is, β-keto acids and substituted malonic acids.[^os227] Enzymes that catalyze it are the carboxy-lyases (EC 4.1.1); when the same enzyme also oxidizes the substrate (oxidative decarboxylation), it is classified as an oxidoreductase.[^explorenz]

## Why it matters

- **Where respiratory CO₂ comes from.** The carbons of pyruvate leave as CO₂ in three oxidative decarboxylations: pyruvate dehydrogenase, isocitrate dehydrogenase and α-ketoglutarate dehydrogenase ([[Citric Acid Cycle]]).[^berg] Carbon-balanced metabolic models ([[Flux Balance Analysis]]) and isotope-tracing analyses must know which carbon is lost at each step.
- **Annotation reads the chemistry.** Glutamate decarboxylase is EC 4.1.1.15, but isocitrate dehydrogenase, which also releases CO₂, is EC 1.1.1.41 (NAD⁺) or 1.1.1.42 (NADP⁺), because its first step is an oxidation.[^explorenz] Predicting the function of an enzyme gene means knowing which of the two it is.
- **Signaling molecules.** Decarboxylation of amino acids makes GABA, histamine, dopamine and serotonin, all by pyridoxal phosphate (PLP) enzymes.[^berg][^lehninger]
- **Cancer genomics.** Recurrent mutations at Arg 132 of the cytosolic isocitrate dehydrogenase IDH1 in gliomas change what the enzyme does to its substrate (Frontier).[^dang]

## Core (L2)

### Why β-keto acids lose CO₂ easily

![[beta-keto-acid-decarboxylation.svg]]

When CO₂ leaves, the electrons of the broken C–C bond stay on the α carbon. A bare carbanion is too unstable, so the reaction is fast only if that pair can be delocalized onto an electronegative atom: an **electron sink**. In a β-keto acid, R–CO–CH₂–COOH, the ketone sits next to the α carbon, so the pair becomes an enolate (or, in the neutral acid, an enol), whose charge rests largely on oxygen ([[Resonance (Chemistry)]]). The free acid decarboxylates through a cyclic mechanism: the carboxyl H bridges to the ketone oxygen, three electron pairs shift around the six-membered ring, and the products are CO₂ and an enol, which [[Tautomer|tautomerizes]] to the ketone.[^os227] Malonic acids work the same way, the second carboxyl acting as the carbonyl.[^os227]

Acetic acid has no such sink, so it does not lose CO₂ on heating. The rule is structural, which is why a few lines of code can apply it to a metabolite list (Computational representation).

### What enzymes add when the substrate has no sink

Most decarboxylations in metabolism are not of β-keto acids. Enzymes then bind a cofactor that builds the sink ([[Cofactor]]):[^berg][^lehninger]

| Substrate class | Where the pair goes | Helper | Example (EC) |
|---|---|---|---|
| β-keto acid | the β carbonyl, as an enolate | a metal ion on the carbonyl oxygen (Mn²⁺ in isocitrate dehydrogenase) | isocitrate dehydrogenase, via oxalosuccinate (1.1.1.41) |
| malonyl thioester | the thioester carbonyl | none | fatty acid synthase ([[Claisen Condensation]]) |
| α-keto acid | nowhere in the substrate: the carbonyl is on the α carbon itself | thiamine pyrophosphate (TPP), whose thiazolium ring takes the pair | pyruvate decarboxylase (4.1.1.1), pyruvate dehydrogenase (1.2.4.1) |
| α-amino acid | nowhere in the substrate | pyridoxal phosphate (PLP): the amino group forms an imine with PLP, whose pyridine ring takes the pair | glutamate (4.1.1.15), histidine (4.1.1.22), aromatic-L-amino-acid (4.1.1.28) decarboxylases |

EC numbers from ExplorEnz.[^explorenz] TPP is a carbanion (ylide) at C2 of its thiazolium ring; it adds to the ketone carbon of pyruvate, and in this adduct the positively charged ring nitrogen acts as the electron sink that lets CO₂ leave.[^berg] PLP plays the same role for amino acids: once the amino acid is bound as an imine ([[Nucleophilic Addition]]), the electron-poor pyridine ring stabilizes the carbanion formed at the α carbon, which allows decarboxylation, transamination or racemization depending on the enzyme.[^lehninger]

### Bio: three decarboxylations of central metabolism

```mermaid
flowchart LR
  A["isocitrate<br/>(secondary alcohol,<br/>no sink)"] -- "NAD⁺ → NADH<br/>oxidation" --> B["oxalosuccinate<br/>(β-keto acid)"]
  B -- "− CO₂<br/>Mn²⁺ holds the enolate" --> C["α-ketoglutarate"]
  P["pyruvate<br/>(α-keto acid)"] -- "TPP adduct<br/>− CO₂" --> Q["hydroxyethyl-TPP"]
  Q -- "oxidation, CoA" --> R["acetyl-CoA"]
  G["glutamate<br/>(α-amino acid)"] -- "PLP imine<br/>− CO₂" --> H["GABA"]
```

- **Isocitrate dehydrogenase** first oxidizes the secondary alcohol of isocitrate to a ketone ([[Organic Redox Reaction]]). The intermediate, oxalosuccinate, is an unstable β-keto acid that loses CO₂ while still bound, giving α-ketoglutarate.[^berg] A Mn²⁺ ion at the active site binds the carbonyl of oxalosuccinate.[^lehninger] The oxidation is what creates the sink.
- **Pyruvate dehydrogenase** decarboxylates an α-keto acid through TPP, then oxidizes the two-carbon fragment and transfers it to coenzyme A; α-ketoglutarate dehydrogenase repeats the same chemistry one turn of the cycle later.[^berg][^os29]
- **Amino acid decarboxylases** turn glutamate into GABA, histidine into histamine, L-DOPA into dopamine and 5-hydroxytryptophan into serotonin.[^berg][^lehninger]

## Advanced (L3)

- **Decarboxylation as a driving force.** Losing CO₂ makes a reaction strongly favorable, and metabolism uses this. Fatty acid synthesis condenses acetyl units from **malonyl**-ACP rather than acetyl-ACP: condensing two acetyl units is unfavorable, but releasing the CO₂ that acetyl-CoA carboxylase added at the cost of ATP drives the condensation.[^berg] In [[Gluconeogenesis]], pyruvate is carboxylated to oxaloacetate and phosphoenolpyruvate carboxykinase then removes the same CO₂ while phosphorylating it; Berg notes that decarboxylations often drive reactions that would otherwise be highly endergonic.[^berg] Carboxylation followed by decarboxylation is a way of storing ATP energy in a carboxyl group and spending it on a C–C or C–O–P bond.
- **Oxaloacetate is both α- and β-keto.** Its C4 carboxyl is β to the C2 ketone, the one removed by phosphoenolpyruvate carboxykinase; its C1 carboxyl is α to the same ketone (code output below).
- **Ketone bodies.** Acetoacetate, a β-keto acid made by the liver, is decarboxylated to acetone, spontaneously or enzymatically.[^lehninger]
- **Simple versus oxidative.** A simple decarboxylation does not change the oxidation level of the molecule; pyruvate dehydrogenase and isocitrate dehydrogenase couple it to the removal of two electrons, which is why they reduce NAD⁺ (Mathematical representation, Exercise 3).

## Frontier (M1)

- **The most proficient enzyme known.** Orotidine 5'-monophosphate decarboxylase (EC 4.1.1.23)[^explorenz] makes UMP in pyrimidine synthesis ([[Nucleotide Metabolism]]).[^berg] Its substrate's carboxyl sits on a ring carbon with no adjacent carbonyl. Radzicka and Wolfenden estimated the uncatalyzed decarboxylation of orotic acid in neutral water at room temperature at a half-time of 78 million years; the enzyme accelerates the reaction by a factor of about $10^{17}$.[^radzicka] Exercise 6 turns these numbers into free energies of transition-state stabilization ([[Transition State Theory]], [[Enzyme Catalysis]]).
- **A cancer mutation that breaks a decarboxylation.** Dang and colleagues showed that IDH1 mutated at Arg 132 loses its normal ability to oxidatively decarboxylate isocitrate and gains a new activity: NADPH-dependent reduction of α-ketoglutarate to R(−)-2-hydroxyglutarate, which accumulates in gliomas carrying the mutation.[^dang] A recurrent point mutation in tumors ([[Somatic Mutation]]) thus turned out to be a change of reaction chemistry, and 2-hydroxyglutarate became a metabolite marker of the genotype ([[Metabolomics]]).

## Mathematical representation

- **Mass and formula.** For $\mathrm{R{-}COOH \to R{-}H + CO_2}$, the formula vector loses $f(\mathrm{CO_2}) = (\mathrm{C}{:}1, \mathrm{O}{:}2)$ and the monoisotopic mass drops by $m(^{12}\mathrm{C}) + 2\,m(^{16}\mathrm{O}) = 43.98983$ u.[^nist] In a stoichiometric matrix $S$, a decarboxylation is a column with $+1$ in the CO₂ row.
- **Electrons.** With per-carbon oxidation states $x_i$ ([[Organic Redox Reaction#Mathematical representation]]), the carboxyl carbon goes from $+3$ to $+4$ in CO₂, and the α carbon, which trades a bond to carbon for a bond to hydrogen, goes down by $1$. So $\sum_i x_i$ is unchanged: a simple decarboxylation is redox-neutral. An oxidative decarboxylation raises $\sum_i x_i$ by $2$, the two electrons taken by NAD⁺.
- **Kinetics.** A first-order reaction with rate constant $k$ has half-life $t_{1/2} = \ln 2 / k$. An enzyme's rate enhancement is $k_{cat}/k_{non}$, and by [[Transition State Theory]] it corresponds to a lowering of the activation free energy $\Delta\Delta G^{\ddagger} = RT \ln (k_{cat}/k_{non})$, about $5.7$ kJ/mol per factor of 10 at 25 °C.

## Computational representation

Metabolites are stored in databases as SMILES strings, a linear notation for molecular graphs.[^weininger] The sink rule is a graph query: find each carboxyl carbon, step to its α carbon, and look at the neighbors. A toy parser for open-chain, uncharged SMILES is enough to show it (real work uses a cheminformatics toolkit and its substructure patterns):

```python
import re

TOKEN = re.compile(r"[CNOSP]|\(|\)|=")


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


def is_carbonyl(i, atoms, bonds):
    return atoms[i] == "C" and any(atoms[j] == "O" and b == 2 for j, b in bonds[i].items())


def carboxyl_carbons(atoms, bonds):
    """C with a C=O and an O-H (an O bonded to nothing else)."""
    for c in range(len(atoms)):
        if is_carbonyl(c, atoms, bonds) and any(
                atoms[j] == "O" and b == 1 and len(bonds[j]) == 1 for j, b in bonds[c].items()):
            yield c


def sink(smiles: str) -> list[str]:
    """For each carboxyl: where would the electron pair go if CO2 left?"""
    atoms, bonds = parse(smiles)
    verdicts = []
    for c in carboxyl_carbons(atoms, bonds):
        a = next(j for j in bonds[c] if atoms[j] == "C")          # the alpha carbon
        if is_carbonyl(a, atoms, bonds):
            verdicts.append("alpha-keto: needs TPP")
        elif any(is_carbonyl(j, atoms, bonds) for j in bonds[a] if j != c):
            verdicts.append("beta-carbonyl: built-in sink")
        elif any(atoms[j] == "N" for j in bonds[a]):
            verdicts.append("alpha-amino: needs PLP")
        else:
            verdicts.append("no sink")
    return verdicts


molecules = {                     # neutral, open-chain forms
    "acetic acid": "CC(=O)O",
    "acetoacetic acid": "CC(=O)CC(=O)O",
    "malonic acid": "OC(=O)CC(=O)O",
    "pyruvic acid": "CC(=O)C(=O)O",
    "oxaloacetic acid": "OC(=O)C(=O)CC(=O)O",
    "isocitric acid": "OC(=O)C(O)C(C(=O)O)CC(=O)O",
    "oxalosuccinic acid": "OC(=O)C(=O)C(C(=O)O)CC(=O)O",
    "glutamic acid": "NC(CCC(=O)O)C(=O)O",
}
for name, smi in molecules.items():
    print(f"{name:19} {sink(smi)}")
```

```text
acetic acid         ['no sink']
acetoacetic acid    ['beta-carbonyl: built-in sink']
malonic acid        ['beta-carbonyl: built-in sink', 'beta-carbonyl: built-in sink']
pyruvic acid        ['alpha-keto: needs TPP']
oxaloacetic acid    ['alpha-keto: needs TPP', 'beta-carbonyl: built-in sink']
isocitric acid      ['no sink', 'no sink', 'no sink']
oxalosuccinic acid  ['alpha-keto: needs TPP', 'beta-carbonyl: built-in sink', 'no sink']
glutamic acid       ['no sink', 'alpha-amino: needs PLP']
```

Verdicts are listed per carboxyl in SMILES order. Isocitrate has no sink; oxalosuccinate has one, on the carboxyl that isocitrate dehydrogenase removes. The rule is the textbook logic, not a predictor: it ignores rings, charges, and what an enzyme's active site actually does.

## Worked example

> [!example] Why isocitrate dehydrogenase oxidizes before it decarboxylates
> Carbons numbered from the carboxyl of isocitrate next to the alcohol: C1 (COOH), C2 (CH–OH), C3 (CH bearing a COOH), C4 (CH₂), C5 (COOH).
> 1. **No sink yet.** Every carboxyl of isocitrate has a "no sink" verdict: C3's α neighbors are C2 (an alcohol) and C4.
> 2. **Build the sink.** The enzyme transfers a hydride from C2 to NAD⁺: C2 becomes a ketone, and the carboxyl on C3 is now β to it. Oxalosuccinate is a β-keto acid.[^berg]
> 3. **Lose CO₂.** The C3 carboxyl leaves as CO₂; the pair goes into the C2=O group as an enolate, held by Mn²⁺.[^lehninger]
> 4. **Protonate.** The enolate takes a proton on C3 and becomes the ketone α-ketoglutarate ([[Tautomer]]).
> 5. **Books.** $\mathrm{C_6H_8O_7}$ (isocitric acid) $\to \mathrm{C_5H_6O_5}$ (α-ketoglutaric acid) $+ \mathrm{CO_2} + 2\,\mathrm{H}$: the two hydrogens are the hydride on NADH and a proton. The decarboxylation itself is redox-neutral; the electrons come from step 2.

## Common misconceptions

> [!warning] "Carboxylic acids lose CO₂ when heated"
> Only β-keto acids and malonic acids do so readily, because only they have a carbonyl two atoms away to take the electron pair.[^os227] Every other decarboxylation in the cell needs an enzyme-built sink.

> [!warning] "Pyruvate is a β-keto acid"
> Pyruvate is an α-keto acid: its ketone is on the α carbon itself, so the departing pair would land on the carbonyl carbon with no delocalization. That is why pyruvate decarboxylase and pyruvate dehydrogenase need TPP.[^berg]

> [!warning] "Decarboxylation is an oxidation"
> Removing CO₂ leaves the total oxidation level unchanged (Mathematical representation). Only oxidative decarboxylations, which couple it to a dehydrogenation, reduce NAD⁺.

## Exercises

> [!question] Exercise 1 (L2)
> Which of these lose CO₂ without a cofactor, and why: acetoacetic acid, 3-hydroxybutyric acid, pyruvic acid, malonic acid, alanine? For oxaloacetic acid, say which carboxyl.

> [!success]- Solution
> Acetoacetic acid (β-ketone) and malonic acid (the second carboxyl acts as the carbonyl) do. 3-Hydroxybutyric acid has an alcohol, not a carbonyl, in the β position: no sink. Pyruvic acid needs TPP and alanine needs PLP. In oxaloacetic acid, the C4 carboxyl (β to the C2 ketone) can leave; the C1 carboxyl is α-keto. Exercise 4 checks this with code.

> [!question] Exercise 2 (L2)
> Draw the cyclic mechanism for acetoacetic acid. What is the first organic product, and how does it become acetone? Why can acetone appear in the breath of a person whose liver makes large amounts of ketone bodies?

> [!success]- Solution
> Three arrows around the six-membered ring (figure): the C2–C1 bond becomes the C2=C3 double bond, the C3=O π pair takes the carboxyl H, and the O–H pair becomes the second C=O of CO₂. The first product is propen-2-ol, an enol, which tautomerizes to acetone.[^os227] Acetoacetate is a β-keto acid, so part of it decarboxylates to volatile acetone.[^lehninger]

> [!question] Exercise 3 (L2)
> Compare pyruvate decarboxylase (pyruvate → acetaldehyde + CO₂) with pyruvate dehydrogenase (pyruvate + CoA → acetyl-CoA + CO₂, with NAD⁺ reduced). Use per-carbon oxidation states, counting S as more electronegative than C.

> [!success]- Solution
> Pyruvate: C1 (COO) $+3$, C2 (C=O) $+2$, C3 (CH₃) $-3$; sum $+2$. Acetaldehyde: CHO $+1$, CH₃ $-3$, plus CO₂ $+4$; sum $+2$: no redox. Acetyl-CoA: thioester carbon $+3$ (two bonds to O, one to S), CH₃ $-3$, plus CO₂ $+4$; sum $+4$. The carbons lost two electrons, which NAD⁺ takes as a hydride ([[Organic Redox Reaction]]).

> [!question] Exercise 4 (L3, Python)
> Run `sink` on α-ketoglutaric acid `OC(=O)C(=O)CCC(=O)O`, citric acid `OC(=O)CC(O)(CC(=O)O)C(=O)O`, 3-hydroxybutyric acid `CC(O)CC(=O)O` and alanine `CC(N)C(=O)O`. What does the result say about the enzymes that act on α-ketoglutarate and citrate?

> [!success]- Solution
> ```python
> for name, smi in {"alpha-ketoglutaric acid": "OC(=O)C(=O)CCC(=O)O",
>                   "citric acid": "OC(=O)CC(O)(CC(=O)O)C(=O)O",
>                   "3-hydroxybutyric acid": "CC(O)CC(=O)O",
>                   "alanine": "CC(N)C(=O)O"}.items():
>     print(f"{name:23} {sink(smi)}")
> ```
> ```text
> alpha-ketoglutaric acid ['alpha-keto: needs TPP', 'no sink']
> citric acid             ['no sink', 'no sink', 'no sink']
> 3-hydroxybutyric acid   ['no sink']
> alanine                 ['alpha-amino: needs PLP']
> ```
> α-Ketoglutarate is an α-keto acid like pyruvate, so its dehydrogenase is a TPP complex that resembles pyruvate dehydrogenase.[^berg] Citrate has no sink at all: the cycle must first move its hydroxyl (aconitase, [[Elimination Reaction]]) and oxidize it to a ketone before CO₂ can leave.

> [!question] Exercise 5 (L3)
> Fatty acid synthase could in principle condense two acetyl groups. Why does the cell first spend ATP to carboxylate acetyl-CoA to malonyl-CoA, only to lose that CO₂ in the next step?

> [!success]- Solution
> Condensing two acetyl units is unfavorable. Malonyl is a β-carboxy thioester: its decarboxylation is favorable and generates, at the same moment, the enolate that attacks the other acyl group ([[Claisen Condensation]]). The ATP spent on carboxylation is recovered as driving force for C–C bond formation.[^berg]

> [!question] Exercise 6 (M1, Python)
> From the half-time of 78 million years for uncatalyzed decarboxylation and a rate enhancement of $10^{17}$,[^radzicka] compute $k_{non}$, the half-time at the active site, and $\Delta\Delta G^{\ddagger}$ at 25 °C.

> [!success]- Solution
> ```python
> from math import log
> year = 365.25 * 24 * 3600
> k_non = log(2) / (78e6 * year)
> print(f"k_non = {k_non:.2e} s^-1")
> print(f"t1/2 enzyme at 1e17 enhancement: {78e6*year/1e17*1000:.0f} ms")
> R, T = 8.314462618e-3, 298.15          # kJ/(mol K), K
> print(f"ddG = RT ln(1e17) = {R*T*log(1e17):.1f} kJ/mol")
> ```
> ```text
> k_non = 2.82e-16 s^-1
> t1/2 enzyme at 1e17 enhancement: 25 ms
> ddG = RT ln(1e17) = 97.0 kJ/mol
> ```
> The enzyme lowers the barrier by about 97 kJ/mol, and the substrate offers no built-in electron sink: the stabilization must come from the protein itself.

## Mastery checklist

- [ ] 1 Recognized: I can write a decarboxylation and name the carboxy-lyase class (EC 4.1.1).
- [ ] 2 Understood: I can explain the electron-sink rule, the cyclic mechanism of β-keto acids, and why TPP and PLP are needed for α-keto and α-amino acids.
- [ ] 3 Practiced: I can classify metabolites by sink type, by hand and with a graph query on SMILES, and do the oxidation-state bookkeeping of simple versus oxidative decarboxylations.
- [ ] 4 Applied: I traced which carbons leave as CO₂ through the citric acid cycle in a real pathway database entry or metabolic model.
- [ ] 5 Explained: I can explain decarboxylation as a driving force (malonyl-CoA, PEP carboxykinase), the proficiency of OMP decarboxylase, and the neomorphic IDH1 mutation.

## References

[^os227]: [[Organic Chemistry (OpenStax)]], sec. 22.7 "Alkylation of Enolate Ions" (malonic ester and acetoacetic ester syntheses: hydrolysis then loss of CO₂ on heating; decarboxylation is not a general reaction of carboxylic acids and requires a second carbonyl group two atoms away; cyclic mechanism through an enol).
[^os29]: [[Organic Chemistry (OpenStax)]], ch. 29 "The Organic Chemistry of Metabolic Pathways" (conversion of pyruvate to acetyl CoA through thiamin diphosphate).
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of the citric acid cycle (the three CO₂-releasing dehydrogenases; TPP carbanion and its ring nitrogen as electron sink in pyruvate dehydrogenase; oxalosuccinate, an unstable β-keto acid that loses CO₂ while bound to isocitrate dehydrogenase; α-ketoglutarate dehydrogenase resembles pyruvate dehydrogenase), of glycolysis (pyruvate decarboxylase), of gluconeogenesis (phosphoenolpyruvate carboxykinase; decarboxylations drive otherwise endergonic reactions), of fatty acid synthesis (condensation driven by decarboxylation of malonyl-ACP), of amino acid-derived molecules (decarboxylations giving GABA, histamine, dopamine and serotonin) and of pyrimidine synthesis (orotidylate decarboxylated to UMP).
[^lehninger]: [[Lehninger Principles of Biochemistry (Nelson)]], 8th ed. (2021), treatment of the citric acid cycle (Mn²⁺ at the isocitrate dehydrogenase active site interacts with the carbonyl of oxalosuccinate), of amino acid oxidation (PLP reactions at the α carbon: transamination, racemization, decarboxylation; the pyridine ring as electron sink), of amine neurotransmitter synthesis and of ketone bodies (acetoacetate decarboxylated to acetone) (chapter numbers not verified).
[^explorenz]: [[ExplorEnz]], IUBMB Enzyme List: EC 4.1.1 carboxy-lyases (4.1.1.1 pyruvate decarboxylase, 4.1.1.15 glutamate decarboxylase, 4.1.1.22 histidine decarboxylase, 4.1.1.23 orotidine-5'-phosphate decarboxylase, 4.1.1.28 aromatic-L-amino-acid decarboxylase); EC 1.1.1.41 and 1.1.1.42 isocitrate dehydrogenase (NAD⁺, NADP⁺); EC 1.2.4.1 pyruvate dehydrogenase (acetyl-transferring).
[^nist]: [[NIST Atomic Weights and Isotopic Compositions]], isotopic masses of ¹²C and ¹⁶O.
[^weininger]: [[Weininger 1988 - SMILES, a Chemical Language and Information System]], *Journal of Chemical Information and Computer Sciences*.
[^radzicka]: [[Radzicka 1995 - A Proficient Enzyme]], *Science* 267:90-93.
[^dang]: [[Dang 2009 - Cancer-Associated IDH1 Mutations Produce 2-Hydroxyglutarate]], *Nature* 462:739-744.
