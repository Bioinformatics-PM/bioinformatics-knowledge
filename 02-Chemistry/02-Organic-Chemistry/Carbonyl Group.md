---
aliases:
  - C=O Group
  - Carbonyl Compound
  - Acyl Group
  - Carboxylic Acid Derivative
  - Acyl Derivative
  - Alpha-Hydrogen
  - α-Hydrogen
  - Enolate
  - Groupe carbonyle
tags:
  - type/concept
  - domain/chemistry
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Functional Group]]"
  - "[[Electronegativity]]"
  - "[[Resonance (Chemistry)]]"
  - "[[Orbital Hybridization]]"
  - "[[Acid-Base Equilibrium]]"
  - "[[Electrophile]]"
  - "[[Tautomer]]"
related:
  - "[[Nucleophilic Addition]]"
  - "[[Nucleophilic Acyl Substitution]]"
  - "[[Aldol Reaction]]"
  - "[[Claisen Condensation]]"
  - "[[Decarboxylation]]"
  - "[[Organic Redox Reaction]]"
  - "[[Nucleophile]]"
  - "[[Henderson-Hasselbalch Equation]]"
  - "[[Enzyme Catalysis]]"
  - "[[Carbohydrate]]"
  - "[[Diastereomer]]"
  - "[[Molecular Representation]]"
projects: []
sources:
  - "[[Organic Chemistry (OpenStax)]]"
  - "[[Biochemistry (Berg)]]"
  - "[[Lehninger Principles of Biochemistry (Nelson)]]"
  - "[[ExplorEnz]]"
  - "[[Daylight Theory Manual]]"
---

# Carbonyl Group

> [!abstract]
> A carbon double-bonded to an oxygen. Its polarity makes the carbon a target for nucleophiles and the C–H bonds next to it weakly acidic. What else sits on the carbonyl carbon decides whether a compound adds nucleophiles (aldehydes, ketones) or exchanges them (acids and their derivatives): these two properties drive most reactions of metabolism.

## Definition

The **carbonyl group** is a C=O double bond. Carbonyl compounds contain an **acyl group**, R–C(=O)–, bonded to a further substituent: carbon, hydrogen, oxygen, halogen, nitrogen or sulfur.[^osprev] They form two families. In **aldehydes** (R–CHO) and **ketones** (R–CO–R′), the carbonyl carbon carries only H or C, which cannot leave. In **carboxylic acids and their derivatives** (esters, thioesters, amides, acid anhydrides, acyl phosphates, acid halides), it carries an electronegative atom that can leave.[^osprev] The carbon bonded to the carbonyl carbon is the **α-carbon**; its hydrogens are the **α-hydrogens**, and they are weakly acidic.[^os225]

## Why it matters

- **Metabolism runs on carbonyl reactions.** Most reactions of carbonyl compounds, in the laboratory and in living organisms, follow one of four mechanisms: nucleophilic addition, nucleophilic acyl substitution, α-substitution and carbonyl condensation.[^osprev] The intermediates of [[Glycolysis]], the [[Citric Acid Cycle]] and [[Fatty Acid Metabolism]] are aldehydes, ketones, carboxylates, thioesters and acyl phosphates.[^lehninger]
- **Reading a pathway map.** The class of a metabolite predicts what can happen to it: an aldehyde can close a ring or form an imine, a thioester can hand over its acyl group, an α-C–H can be removed to make a carbon nucleophile. This is how a pathway stops being a list of names ([[Metabolic Pathway]]).
- **Biomolecules are carbonyl compounds.** Sugars are aldehydes or ketones in their open-chain form ([[Carbohydrate]]), every peptide bond is an amide ([[Peptide Bond]]), fats are esters ([[Lipid]]) and acetyl-CoA is a thioester.[^berg]
- **Cheminformatics.** In a molecular graph, a carbonyl class is a small labelled pattern; finding it and its α-carbons is a substructure search (Computational representation, [[Molecular Representation]]).

## Core (L2)

### Structure and polarity

![[carbonyl-polarity-alpha-acidity.svg]]

- The carbonyl carbon is sp²-hybridized: it and its three neighbours lie in one plane at about 120°, and the C=O double bond is one σ bond plus one π bond ([[Orbital Hybridization]]).[^os]
- Oxygen is more electronegative than carbon ([[Electronegativity]]), so the bond is polarized: the carbon is electrophilic, the oxygen nucleophilic and weakly basic, and most carbonyl reactions follow from this polarity.[^osprev] The resonance form C⁺–O⁻ expresses the same idea ([[Resonance (Chemistry)]]).
- Nucleophiles attack the carbon ([[Electrophile]]). An acid that binds the oxygen (a proton, a metal ion such as Mg²⁺ or Zn²⁺ in an active site) increases the positive character of the carbon.[^os][^lehninger] Because the carbon is planar, a nucleophile can approach from either face (Advanced).

### Two families

| Class | Structure | Group on the acyl carbon | Typical reaction | Biological example |
|---|---|---|---|---|
| Aldehyde | R–CHO | H | addition | glyceraldehyde 3-phosphate, open-chain glucose |
| Ketone | R–CO–R′ | C | addition | dihydroxyacetone phosphate, open-chain fructose |
| Carboxylic acid | R–COOH, R–COO⁻ at pH 7 | OH | substitution after activation | fatty acids, citrate |
| Ester | R–CO–OR′ | OR′ | substitution | triacylglycerols, aminoacyl-tRNA |
| Thioester | R–CO–SR′ | SR′ | substitution | acetyl-CoA |
| Amide | R–CO–NR′₂ | NR′₂ | substitution, slow | peptide bond, Asn and Gln side chains |
| Acyl phosphate | R–CO–OPO₃²⁻ | phosphate | substitution | 1,3-bisphosphoglycerate |
| Anhydride, acid halide | R–CO–O–CO–R′, R–CO–Cl | carboxylate, halide | substitution, fast | laboratory reagents |

Families and leaving groups from McMurry;[^osprev] biological examples from Berg and Lehninger.[^berg][^lehninger]

- **The rule.** Aldehydes and ketones have no leaving group: a nucleophile adds and stays ([[Nucleophilic Addition]]). Acids and their derivatives have one: the tetrahedral intermediate expels it and the nucleophile takes its place ([[Nucleophilic Acyl Substitution]]).[^osprev]
- **Carboxylates are the exception.** At pH 7 a carboxylic acid is a carboxylate, negatively charged and without a good leaving group, so it is a poor acyl donor. Cells first activate it with ATP, as an acyl phosphate, an acyl adenylate or a thioester.[^lehninger]
- **Oxidation level.** Count the bonds from the carbonyl carbon to heteroatoms: two for an aldehyde or ketone (the C=O), three for an acid and every derivative. Interconverting derivatives is therefore not a redox reaction, whereas aldehyde → acid is an oxidation ([[Organic Redox Reaction]]).

### α-Hydrogens and enolates

- **Why they are acidic.** Removing an α-hydrogen as a proton gives an **enolate ion**, whose negative charge is shared by resonance between the α-carbon and the electronegative oxygen. Acetone (pKa 19.3) is about 10⁴⁰ times more acidic than ethane (pKa about 60).[^os225]
- **How acidic.** Typical α-C–H pKa values are 17 for an aldehyde, 19 for a ketone, 25 for an ester and 9 for a CH between two carbonyls (a 1,3-diketone), where the charge spreads over two oxygens.[^os225] The ester value fits the resonance argument of [[Electrophile]]: the OR′ lone pair already feeds the carbonyl, which then accepts less of the extra charge.
- **Enol and enolate.** The enol is the neutral tautomer ([[Tautomer]]), the enolate its conjugate base; both are nucleophilic at the α-carbon. A carbonyl compound is thus an electrophile at its carbonyl carbon and, once deprotonated, a nucleophile at its α-carbon, the duality behind α-substitution and carbonyl condensations ([[Aldol Reaction]], [[Claisen Condensation]]).[^osprev]
- **Stereochemical cost.** An α-stereocenter becomes sp² and planar in the enol or enolate and can return with either configuration ([[Diastereomer#Advanced (L3)]]).

### The problem enzymes solve

At pH 7, the α-C–H of a ketone is deprotonated in a fraction $10^{7-19.3} \approx 5 \times 10^{-13}$ (Mathematical representation). Enzymes that use enolates stabilize them or make them easier to form:[^lehninger]

- a metal ion bound to the carbonyl oxygen: Mg²⁺ in enolase ([[Elimination Reaction]]), Zn²⁺ in class II aldolases;
- hydrogen bonds or a proton donated to that oxygen by a general acid;
- conversion of the C=O into a protonated imine (Schiff base) with a lysine or with pyridoxal phosphate, a stronger electron sink than the carbonyl itself (class I aldolases, PLP enzymes, see [[Nucleophilic Addition]]).

```mermaid
flowchart TD
  CO["Carbonyl compound"] --> LG{"Leaving group<br/>on the acyl carbon?"}
  LG -->|"no: aldehyde, ketone"| ADD["Nucleophilic addition<br/>sugar rings, imines with Lys"]
  LG -->|"yes: acid derivative"| SUB["Nucleophilic acyl substitution<br/>peptide bond, acetyl transfer"]
  CO --> AH{"α-H present?"}
  AH -->|"yes, base removes it"| EN["Enol or enolate<br/>(carbon nucleophile)"]
  EN -->|"adds to an aldehyde or ketone"| ALD["Aldol reaction<br/>aldolase"]
  EN -->|"attacks an ester or thioester"| CL["Claisen condensation<br/>thiolase, fatty acid synthesis"]
  EN -->|"reprotonated on the other face"| EPI["Epimerization"]
```

## Advanced (L3)

- **Faces of the carbonyl.** When a carbonyl carbon carries two different groups, its two faces are not equivalent (they are labelled Re and Si), and adding a nucleophile to one or the other gives opposite configurations of the new stereocenter. Achiral reagents attack both faces and give racemates; an enzyme exposes one face ([[Chirality]]).[^os] The accepted name of the citric acid cycle enzyme, citrate (Si)-synthase (EC 2.3.3.1), records its stereospecificity at C-2 of oxaloacetate, opposite to that of citrate (Re)-synthase (EC 2.3.3.3) found in some anaerobes ([[Claisen Condensation]]).[^explorenz]
- **Oxyanion holes.** Additions and substitutions pass through a tetrahedral intermediate whose oxygen carries a negative charge; many active sites hold hydrogen-bond donors positioned to stabilize it, as in the serine proteases ([[Hydrolysis#Deeper (L2)]], [[Enzyme Catalysis]]).[^berg]
- **Doubly activated carbons.** A CH₂ between two carbonyls is both far more acidic (pKa 9 versus 19)[^os225] and, when one carbonyl is a carboxylate, the site of easy CO₂ loss from β-keto acids ([[Decarboxylation]]). Oxaloacetate and acetoacetate are such β-keto acids (Exercise 4).
- **Patterns in practice.** Toolkits express carbonyl classes as substructure patterns, written in a pattern language such as Daylight's SMARTS, and match them against the molecular graph.[^daylight] The local rule coded below is the same idea, without the pattern language.

## Mathematical representation

**Graph.** With a molecule as a labelled graph $G = (V, E, \ell, b, h)$ (element $\ell(v)$, bond order $b(e)$, implicit hydrogens $h(v)$, see [[Functional Group#Mathematical representation]]):

- carbonyl carbons $K = \{c \in V : \ell(c) = \mathrm{C},\ \exists\, o,\ \ell(o) = \mathrm{O},\ b(c, o) = 2\}$;
- α-carbons $A = \{v \in V \setminus K : \ell(v) = \mathrm{C},\ N(v) \cap K \neq \emptyset\}$, where $N(v)$ is the set of neighbours of $v$;
- acidic α-hydrogens: $\sum_{v \in A} h(v)$; a carbon with $|N(v) \cap K| = 2$ is doubly activated.

**Enolate fraction.** For an α-C–H of acid constant $pK_a$, the [[Henderson-Hasselbalch Equation]] gives the fraction deprotonated at a given pH:

$$f = \frac{1}{1 + 10^{\,pK_a - \mathrm{pH}}}.$$

> [!tip] In plain words
> Only the gap between the pH and the pKa matters. When they are equal, half of the molecules have lost the proton. When the pH is 3 units below the pKa, only about one molecule in a thousand is an enolate.

**Proton transfer to a base.** For C–H + B ⇌ C⁻ + BH⁺, with $pK_a^{\mathrm{CH}}$ and $pK_a^{\mathrm{BH}}$ the constants of the two acids,

$$K = 10^{\,pK_a^{\mathrm{BH}} - pK_a^{\mathrm{CH}}}, \qquad \Delta G^\circ = -RT \ln K = RT \ln 10\,\big(pK_a^{\mathrm{CH}} - pK_a^{\mathrm{BH}}\big),$$

with $R$ the gas constant and $T$ the temperature: $RT \ln 10 = 5.71$ kJ/mol per pKa unit at 25 °C ([[Gibbs Free Energy]]).

> [!tip] In plain words
> The proton ends up mostly on the partner with the higher pKa, the one that holds it more tightly. Each unit of difference is a factor of 10. If BH⁺ is 2 units above C-H, $K$ is 100 and the transfer is favorable.

## Computational representation

Molecules are written as hydrogen-suppressed bond lists, as in [[Functional Group#Computational representation]] (`C1-C2 C2=O3`: element and atom number, `-` single and `=` double bonds). The code names each carbonyl carbon, finds the α-carbons, then turns the tabulated pKa values into enolate fractions and the cost of deprotonation by a His side chain (pKa 6.0).[^berg]

```python
import math
import re

VALENCE = {"C": 4, "N": 3, "O": 2, "S": 2}


def build(spec: str):
    """'C1-C2 C2=O3' -> (element per atom, {atom: {neighbour: bond order}}, implicit H per atom)."""
    el, adj = {}, {}
    for e1, i, b, e2, j in re.findall(r"([A-Z])(\d+)([-=])([A-Z])(\d+)", spec):
        el[i], el[j] = e1, e2
        adj.setdefault(i, {})[j] = adj.setdefault(j, {})[i] = 1 if b == "-" else 2
    return el, adj, {a: VALENCE[el[a]] - sum(adj[a].values()) for a in el}


def carbonyl_class(el, adj, h, c):
    """Name a carbonyl carbon by what sits on the other side of its C=O."""
    others = [n for n, o in adj[c].items() if not (el[n] == "O" and o == 2)]
    het = [n for n in others if el[n] != "C"]
    if not het:
        return "aldehyde" if h[c] == 1 else "ketone"
    x = het[0]
    return {"N": "amide", "S": "thioester"}.get(el[x], "carboxylic acid" if h[x] == 1 else "ester")


def alpha_carbons(spec: str):
    """Carbonyl classes, and each alpha carbon with its H count and number of adjacent C=O."""
    el, adj, h = build(spec)
    acyl = {a for a in el if el[a] == "C" and any(el[n] == "O" and o == 2 for n, o in adj[a].items())}
    classes = sorted(carbonyl_class(el, adj, h, c) for c in acyl)
    alpha = {n: (h[n], sum(m in acyl for m in adj[n]))
             for c in acyl for n in adj[c] if el[n] == "C" and n not in acyl and h[n] > 0}
    return classes, alpha


MOLECULES = {  # hydrogen-suppressed graphs of real molecules, uncharged forms
    "acetaldehyde": "C1-C2 C2=O3",
    "acetone": "C1-C2 C2=O3 C2-C4",
    "ethyl acetate": "C1-C2 C2=O3 C2-O4 O4-C5 C5-C6",
    "S-methyl thioacetate": "C1-C2 C2=O3 C2-S4 S4-C5",
    "pyruvic acid": "C1-C2 C2=O3 C2-C4 C4=O5 C4-O6",
    "2,4-pentanedione": "C1-C2 C2=O3 C2-C4 C4-C5 C5=O6 C5-C7",
}
for name, spec in MOLECULES.items():
    classes, alpha = alpha_carbons(spec)
    print(f"{name:21} {classes}  alpha C -> (H, C=O neighbours): {alpha}")

print()
PKA = {"1,3-diketone": 9, "aldehyde": 17, "ketone (acetone)": 19.3, "ester": 25}  # alpha C-H
PKA_HIS = 6.0   # His side chain as a general base
RT_LN10 = 8.314 * 298.15 * math.log(10) / 1000   # kJ/mol per pKa unit at 25 C
for name, pka in PKA.items():
    f = 1 / (1 + 10 ** (pka - 7.0))
    k = 10 ** (PKA_HIS - pka)
    print(f"{name:17} pKa {pka:5}  enolate fraction at pH 7: {f:.1e}  "
          f"K with His: {k:.1e}  dG0 = {RT_LN10 * (pka - PKA_HIS):5.1f} kJ/mol")
```

```text
acetaldehyde          ['aldehyde']  alpha C -> (H, C=O neighbours): {'1': (3, 1)}
acetone               ['ketone']  alpha C -> (H, C=O neighbours): {'1': (3, 1), '4': (3, 1)}
ethyl acetate         ['ester']  alpha C -> (H, C=O neighbours): {'1': (3, 1)}
S-methyl thioacetate  ['thioester']  alpha C -> (H, C=O neighbours): {'1': (3, 1)}
pyruvic acid          ['carboxylic acid', 'ketone']  alpha C -> (H, C=O neighbours): {'1': (3, 1)}
2,4-pentanedione      ['ketone', 'ketone']  alpha C -> (H, C=O neighbours): {'4': (2, 2), '7': (3, 1), '1': (3, 1)}

1,3-diketone      pKa     9  enolate fraction at pH 7: 9.9e-03  K with His: 1.0e-03  dG0 =  17.1 kJ/mol
aldehyde          pKa    17  enolate fraction at pH 7: 1.0e-10  K with His: 1.0e-11  dG0 =  62.8 kJ/mol
ketone (acetone)  pKa  19.3  enolate fraction at pH 7: 5.0e-13  K with His: 5.0e-14  dG0 =  75.9 kJ/mol
ester             pKa    25  enolate fraction at pH 7: 1.0e-18  K with His: 1.0e-19  dG0 = 108.4 kJ/mol
```

The ethyl CH₂ of ethyl acetate is not an α-carbon (it is bonded to the ester oxygen, not to the carbonyl carbon), and the aldehyde C–H of acetaldehyde is not counted: it sits on the carbonyl carbon itself. Only C4 of 2,4-pentanedione touches two carbonyls, which is why its pKa is 9. The last column is the price of making an enolate with an ordinary enzyme base: 76 kJ/mol for a ketone, which the stabilizations listed in the Core section must largely pay back.

## Worked example

> [!example] Reading three metabolites of central metabolism
> 1. **Dihydroxyacetone phosphate (DHAP)**, HO–CH₂–CO–CH₂–OPO₃²⁻. C2 has two carbon neighbours: a **ketone**, which reacts by addition, for instance with the lysine of class I aldolase to give a Schiff base. C1 and C3 are α-carbons with two hydrogens each.
> 2. **Acetyl-CoA**, CH₃–CO–S–CoA. The carbonyl carbon carries a sulfur: a **thioester**, an acyl donor by substitution. Its CH₃ is an α-carbon: removing a proton gives the carbon nucleophile used by citrate synthase and thiolase ([[Claisen Condensation]]).
> 3. **Oxaloacetate**, ⁻OOC–CO–CH₂–COO⁻. C2 is a ketone flanked by a carboxylate; C3 is a doubly activated α-carbon (next to the ketone and to the C4 carboxylate), so oxaloacetate is a β-keto acid ([[Decarboxylation]]).
> 4. **Putting them together.** Citrate synthase joins the α-carbon of acetyl-CoA (nucleophile) to the ketone carbon C2 of oxaloacetate (electrophile): the two roles of the carbonyl group in one C–C bond formation.[^lehninger]

## Common misconceptions

> [!warning] "Every C=O reacts the same way"
> The C=O is the same, the substituent is not. Aldehydes and ketones have no leaving group and add nucleophiles; acid derivatives have one and exchange it.[^osprev] Reading what sits on the carbonyl carbon is the first step of predicting any carbonyl reaction.

> [!warning] "The acidic hydrogen of an aldehyde is the CHO hydrogen"
> The acidic hydrogens are on the α-carbon.[^os225] Removing the aldehyde C–H proton would leave a lone pair in an sp² orbital lying in the plane of the C=O, perpendicular to the π system, so the oxygen could not share the charge.

> [!warning] "Carboxylic acids are reactive acyl donors because they are acids"
> At pH 7 they are carboxylates: anionic and without a good leaving group, they are the least reactive acyl compounds. Metabolism activates them with ATP before any acyl transfer.[^lehninger]

> [!warning] "A pKa of 19 means the α-hydrogen never comes off in water"
> It comes off rarely (a fraction near 10⁻¹² at pH 7) but continually, and the enol tautomer is always present at low levels ([[Tautomer]]). Enzymes do not create a new reaction; they raise the fraction and the rate.

## Exercises

> [!question] Exercise 1 (L2)
> Classify each carbonyl group and predict whether it reacts by addition or by substitution: (a) glyceraldehyde 3-phosphate; (b) palmitoyl-CoA; (c) the side chain of glutamine; (d) a triacylglycerol; (e) C1 of 1,3-bisphosphoglycerate; (f) acetoacetate, CH₃–CO–CH₂–COO⁻.

> [!success]- Solution
> (a) Aldehyde: addition. (b) Thioester: substitution (acyl transfer). (c) Amide: substitution, slow without catalysis. (d) Three esters: substitution, hydrolysis by lipases. (e) Acyl phosphate, a mixed anhydride of a carboxylic and a phosphoric acid: a highly reactive acyl compound. (f) A ketone (C3, addition) and a carboxylate (C1, substitution only after activation); C2, between them, is a doubly activated α-carbon, which makes acetoacetate a β-keto acid.

> [!question] Exercise 2 (L2)
> Mark the α-hydrogens of 2,4-pentanedione, CH₃–CO–CH₂–CO–CH₃, and predict which proton a base removes first. Draw the resonance forms of the resulting anion.

> [!success]- Solution
> Eight α-hydrogens: three on each CH₃, two on the central CH₂. The central CH₂ is α to both carbonyls (pKa about 9, versus about 19 for the methyl groups),[^os225] so it is deprotonated first. Three resonance forms: the charge on the central carbon, on the first oxygen, or on the second oxygen.

> [!question] Exercise 3 (L2)
> Using pKa 19.3, compute the fraction of acetone present as enolate at pH 7, then the number of enolate ions in 1 mL of 1 mM acetone at any instant.

> [!success]- Solution
> $f = 1/(1 + 10^{12.3}) \approx 5.0 \times 10^{-13}$. Molecules: $10^{-3}\ \mathrm{mol/L} \times 10^{-3}\ \mathrm{L} \times 6.022 \times 10^{23} = 6.0 \times 10^{17}$; enolates: $6.0 \times 10^{17} \times 5.0 \times 10^{-13} \approx 3 \times 10^{5}$. Tiny as a fraction, not zero as a count.

> [!question] Exercise 4 (L3, Python)
> Run `alpha_carbons` on oxaloacetic acid, `O1-C2 C2=O3 C2-C4 C4=O5 C4-C6 C6-C7 C7=O8 C7-O9`, and on S-methyl acetoacetate (a model of acetoacetyl-CoA), `C1-C2 C2=O3 C2-C4 C4-C5 C5=O6 C5-S7 S7-C8`. Which carbons are doubly activated, and what does that predict?

> [!success]- Solution
> ```python
> for name, spec in {"oxaloacetic acid": "O1-C2 C2=O3 C2-C4 C4=O5 C4-C6 C6-C7 C7=O8 C7-O9",
>                    "S-methyl acetoacetate": "C1-C2 C2=O3 C2-C4 C4-C5 C5=O6 C5-S7 S7-C8"}.items():
>     classes, alpha = alpha_carbons(spec)
>     doubly = [a for a, (nh, nco) in alpha.items() if nco == 2]
>     print(f"{name:22} {classes}  alpha: {alpha}  doubly activated: {doubly}")
> ```
> Output:
> ```text
> oxaloacetic acid       ['carboxylic acid', 'carboxylic acid', 'ketone']  alpha: {'6': (2, 2)}  doubly activated: ['6']
> S-methyl acetoacetate  ['ketone', 'thioester']  alpha: {'1': (3, 1), '4': (2, 2)}  doubly activated: ['4']
> ```
> In oxaloacetate, the CH₂ between the ketone and a carboxyl is doubly activated: the molecule is a β-keto acid, prone to lose CO₂ ([[Decarboxylation]]). In acetoacetyl-CoA, the CH₂ between the ketone and the thioester is the most acidic site; it is also the carbon that thiolase separates from its neighbour when it cleaves the molecule ([[Claisen Condensation]]).

> [!question] Exercise 5 (L3)
> Class I aldolases and PLP enzymes convert a C=O into a protonated imine, C=NH⁺–R, before breaking a bond next to it. Explain why this makes the adjacent C–H or C–C bond easier to break.

> [!success]- Solution
> The negative charge left on the α-carbon must be accepted by the group next to it. A neutral C=O accepts it onto oxygen, giving an enolate. A protonated imine carries a full positive charge, so accepting the electrons gives a **neutral** enamine instead of an anion: the intermediate is much more stable, and the electron sink stronger.[^lehninger] With PLP, the charge can further spread into the conjugated pyridinium ring of the cofactor ([[Nucleophilic Addition#Core (L2)]]).

## Mastery checklist

- [ ] 1 Recognized: I can spot a C=O and name aldehydes, ketones, acids, esters, thioesters, amides and acyl phosphates.
- [ ] 2 Understood: I can explain the polarity of C=O, why acid derivatives substitute while aldehydes and ketones add, and why α-hydrogens are acidic.
- [ ] 3 Practiced: I can rank α-C–H acidities, compute enolate fractions and deprotonation costs, and find α-carbons in a molecular graph in code.
- [ ] 4 Applied: I can annotate every metabolite of glycolysis and the citric acid cycle with its carbonyl classes and α-carbons, and predict its possible reactions.
- [ ] 5 Explained: I can explain how enzymes stabilize enolates (metal ions, oxyanion holes, Schiff bases) and how carbonyl faces determine stereochemistry.

## References

[^osprev]: [[Organic Chemistry (OpenStax)]], "Preview of Carbonyl Chemistry" (unnumbered interchapter after ch. 18: kinds of carbonyl compounds, the acyl group and its substituents, polarity of C=O, the four general carbonyl reactions).
[^os225]: [[Organic Chemistry (OpenStax)]], sec. 22.5 "Acidity of Alpha Hydrogen Atoms: Enolate Ion Formation" (acetone pKa 19.3 versus ethane about 60; Table 22.1: aldehyde 17, ketone 19, ester 25, 1,3-diketone 9).
[^os]: [[Organic Chemistry (OpenStax)]].
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002).
[^lehninger]: [[Lehninger Principles of Biochemistry (Nelson)]], 8th ed. (2021).
[^explorenz]: [[ExplorEnz]], entry EC 2.3.3.1 "citrate (Si)-synthase" (stereospecificity opposite to that of EC 2.3.3.3, citrate (Re)-synthase).
[^daylight]: [[Daylight Theory Manual]], ch. 4 (SMARTS).
