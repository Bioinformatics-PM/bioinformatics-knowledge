---
aliases:
  - Phosphoester
  - Phosphomonoester
  - Phosphodiester
  - Phosphoanhydride
  - Phosphoryl Transfer
  - Ester phosphorique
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
  - "[[Hydrolysis]]"
  - "[[Nucleophile]]"
  - "[[Electrophile]]"
  - "[[Nucleophilic Substitution]]"
  - "[[Acid-Base Equilibrium]]"
related:
  - "[[ATP]]"
  - "[[Nucleotide]]"
  - "[[DNA]]"
  - "[[Nucleophilic Acyl Substitution]]"
  - "[[Coordination Complex]]"
  - "[[Resonance (Chemistry)]]"
  - "[[Enzyme Catalysis]]"
  - "[[Post-Translational Modification]]"
  - "[[Cell Signaling]]"
  - "[[Modification Site Localization]]"
projects: []
sources:
  - "[[Biochemistry (Berg)]]"
  - "[[Lehninger Principles of Biochemistry (Nelson)]]"
  - "[[Organic Chemistry (OpenStax)]]"
  - "[[Westheimer 1987 - Why Nature Chose Phosphates]]"
  - "[[Schroeder 2006 - The Time Required for Water Attack at the Phosphorus Atom of Simple Phosphodiesters and of DNA]]"
  - "[[Yang 2006 - Making and Breaking Nucleic Acids - Two-Mg2+-Ion Catalysis and Substrate Specificity]]"
  - "[[Manning 2002 - The Protein Kinase Complement of the Human Genome]]"
  - "[[ExplorEnz]]"
  - "[[NIST Atomic Weights and Isotopic Compositions]]"
  - "[[Lee 2012 - Agarose Gel Electrophoresis for the Separation of DNA Fragments]]"
---

# Phosphate Ester

> [!abstract]
> Phosphoric acid links to alcohols (esters) and to other acids (anhydrides). One ester on phosphate tags a metabolite or a protein, two esters make the backbone of DNA, and anhydrides make ATP. Moving a phosphoryl group from one oxygen to another (phosphoryl transfer) is what kinases, phosphatases, polymerases and nucleases do.

## Definition

Phosphoric acid, O=P(OH)₃, can replace each of its OH hydrogens by an organic group. A **phosphomonoester** has one P–O–C link (R–O–PO₃²⁻), a **phosphodiester** two (R–O–PO₂⁻–O–R′), a triester three. A **phosphoanhydride** links two phosphates through a P–O–P bridge, and a **mixed (acyl) anhydride** links a phosphate to a carboxylic acid (R–CO–O–PO₃²⁻).[^lehninger][^berg] **Phosphoryl transfer** moves a phosphoryl group, –PO₃²⁻, from a donor such as ATP to an acceptor oxygen; when the acceptor is water, the transfer is a [[Hydrolysis]].[^berg][^westheimer]

## Why it matters

- **The DNA backbone is a chain of phosphodiesters,** one negative charge per linkage.[^berg] That charge makes DNA move toward the anode in gel electrophoresis, by size, since its charge-to-mass ratio is nearly constant ([[Gel Electrophoresis]]).[^lee]
- **Phosphorylation is the main switch of signaling.** Protein kinases attach a phosphoryl group from ATP to Ser, Thr or Tyr; phosphatases remove it.[^berg] The human genome encodes 518 protein kinases.[^manning] Phosphoproteomics detects the modification as a fixed mass shift (Frontier, [[Post-Translational Modification]]).
- **Enzyme annotation.** Kinases are phosphotransferases (EC 2.7); phosphatases hydrolyze monoesters (EC 3.1.3), phosphodiesterases and many nucleases hydrolyze diesters (EC 3.1.4 and neighbors).[^explorenz]
- **Metabolites are phosphorylated.** Glycolytic intermediates carry phosphate monoesters; glucose 6-phosphate cannot diffuse out of the cell because of its negative charges.[^berg] Metabolite databases and models track these phosphorylated forms as distinct compounds ([[Metabolic Pathway]]).

## Core (L2)

### The family

```text
monoester        R–O–PO3(2-)          glycerol 3-phosphate, glucose 6-phosphate, phosphoserine
diester          R–O–PO2(-)–O–R'      DNA and RNA backbone, phospholipids, cAMP
anhydride        –P–O–P–              ATP (alpha-beta, beta-gamma), pyrophosphate (PPi)
acyl anhydride   R–C(=O)–O–PO3(2-)    1,3-bisphosphoglycerate, aminoacyl-AMP
enol ester       C=C–O–PO3(2-)        phosphoenolpyruvate
```

At pH 7 a monoester is essentially a dianion (a phosphoryl group adds two negative charges to a protein), and a diester keeps one negative charge.[^berg] In glycerophospholipids, a phosphodiester joins glycerol to a polar head-group alcohol such as choline or serine ([[Lipid]]).[^lehninger] In ATP, the α phosphate is a monoester of the ribose 5'-OH and the α-β and β-γ links are anhydrides ([[ATP]]); NADP⁺ is NAD⁺ with an extra monoester on a ribose 2'-OH ([[Organic Redox Reaction]]).[^berg]

### Why phosphate: a charge that protects

Westheimer's argument for why nature chose phosphates runs as follows.[^westheimer] To link two nucleosides into a chain and still carry a charge, the linker must be an acid with at least three OH groups: two make the esters, the third stays ionized. The charge keeps the molecule in water and inside membranes, and it repels negatively charged nucleophiles, so diesters hydrolyze extremely slowly. Measured at 25 °C, attack of water at the phosphorus of a phosphodiester has a half-life of about 30 million years.[^schroeder] A peptide bond, by comparison, lasts centuries ([[Hydrolysis]]). Anhydrides such as ATP are also kinetically stable, but their hydrolysis releases much more free energy than that of esters; that is the subject of [[ATP]].

### Phosphoryl transfer happens in line

![[phosphoryl-transfer-in-line-inversion.svg]]

The phosphorus of a phosphate is an [[Electrophile]]. A [[Nucleophile]] (an alcohol oxygen, the 3'-OH of a primer, water) attacks it from the side opposite the leaving group. In the transition state, phosphorus carries five groups in a trigonal bipyramid, with the entering and leaving groups apical and the three non-bridging oxygens in the equatorial plane. The three oxygens then flip like an umbrella, so the configuration at phosphorus is **inverted**. For the restriction enzyme EcoRV, this was shown with a substrate whose phosphorus was made chiral by replacing one oxygen with sulfur: water attacks directly in line, with no covalent enzyme intermediate.[^berg] The geometry is that of an SN2 reaction at carbon ([[Nucleophilic Substitution]]), with the difference that phosphorus can accommodate five ligands. Compare the tetrahedral intermediate of [[Nucleophilic Acyl Substitution]], where a carbonyl carbon takes the extra group.

### Bio: four enzyme families, one reaction

| Enzyme | Nucleophile | Phosphorus attacked | Leaving group | Product |
|---|---|---|---|---|
| Kinase (EC 2.7)[^explorenz] | Ser/Thr/Tyr or sugar OH | γ-P of Mg²⁺-ATP | ADP | monoester |
| Phosphatase (EC 3.1.3) | water | the monoester P | the alcohol | Pi |
| DNA/RNA polymerase | 3'-OH of the primer | α-P of a (d)NTP | PPi | diester |
| Nuclease, phosphodiesterase (EC 3.1.4 and others) | water | the diester P | an alcohol (sugar O) | monoester |

Kinases and other NTP-using enzymes bind the nucleotide as a Mg²⁺ complex ([[Coordination Complex]]).[^berg] Polymerases and many nucleases hold two Mg²⁺ ions at the active site, coordinated jointly by the nucleic acid and catalytic residues.[^yang] Polymerization pairs a diester formation with an anhydride cleavage, which the hydrolysis of the released PPi makes irreversible ([[Nucleotide]], [[Hydrolysis#Worked example]]).

## Advanced (L3)

- **Counting inversions.** A single in-line displacement inverts phosphorus; two in a row restore the original configuration. Retention therefore points to a **double displacement** through a phosphoenzyme. Phosphoglucomutase works this way: a phosphoserine of the enzyme gives its phosphoryl group to glucose 1-phosphate, forming glucose 1,6-bisphosphate, and takes back the one at C1.[^berg] The sodium-potassium pump forms a phosphorylated enzyme from ATP during its cycle ([[ATP]]).
- **How large the catalysis is.** With $k_{cat} = 95$ s⁻¹ for staphylococcal nuclease, the 30-million-year half-life of an uncatalyzed diester means a rate enhancement of about $10^{17}$ (Exercise 6).[^schroeder] Stability and fast enzymatic cleavage are two sides of the same charge: the enzyme must neutralize the negative charge it is up against, one role of its metal ions.[^yang]
- **Cyclic diesters.** Adenylate cyclase makes cyclic AMP from ATP by attack of the 3'-OH on the α phosphorus, releasing PPi; a 3',5'-cyclic phosphodiesterase hydrolyzes cAMP to AMP and ends the signal ([[Cell Signaling]]).[^berg][^explorenz]
- **RNA cleaves itself.** In RNA, the 2'-OH next to each diester is an internal nucleophile that attacks the phosphorus, which is why RNA is less stable than DNA ([[Hydrolysis#Deeper (L2)]]).

## Frontier (M1)

**Phosphoproteomics.** A kinase transfers a phosphoryl group, so a phosphopeptide is heavier than its unmodified form by HPO₃, 79.96633 u (computed below from NIST masses), not by phosphoric acid.[^nist] Searching spectra for this shift identifies phosphopeptides, but a peptide with several Ser, Thr and Tyr residues has several candidate sites with identical masses: deciding which one carries the phosphate is the [[Modification Site Localization]] problem, solved from fragment ions ([[Tandem Mass Spectrometry]]). Linking each site to the kinase that writes it, among the 518 of the human kinome,[^manning] is how signaling networks are reconstructed from data.

## Mathematical representation

- **Mass.** Phosphorylation adds $\Delta m = m(\mathrm{H}) + m(\mathrm{P}) + 3\,m(\mathrm{O}) = 79.96633$ u per site (a hydrogen of R–OH is replaced by PO₃H₂ in the neutral formula).
- **Site ambiguity.** A peptide with $n$ candidate residues and $k$ phosphates has $\binom{n}{k}$ positional isomers, all with mass $M + k\,\Delta m$: mass alone cannot localize the phosphate.
- **Stereochemistry.** After $d$ successive in-line displacements at the same phosphorus, the configuration is inverted if $d$ is odd and retained if $d$ is even.
- **Kinetics.** First-order hydrolysis: $t_{1/2} = \ln 2 / k_{non}$; rate enhancement $k_{cat}/k_{non}$ (see [[Decarboxylation#Mathematical representation]] for the free-energy form).

## Computational representation

The same toy parser as in [[Decarboxylation#Computational representation]] classifies each phosphorus by what its bridging oxygens connect to, the query a cheminformatics tool would run over metabolite SMILES. Then the phosphoproteomics arithmetic:

```python
import re
from itertools import combinations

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


def phosphate_links(smiles: str) -> list[str]:
    """For each P: what each bridging O connects it to (C-O-P ester, P-O-P or acyl-O-P anhydride)."""
    atoms, bonds = parse(smiles)
    report = []
    for p in (i for i, a in enumerate(atoms) if a == "P"):
        links = []
        for o in bonds[p]:
            partners = [j for j in bonds[o] if j != p]
            if atoms[o] != "O" or not partners:
                continue                                    # P=O or P-OH: not a link
            q = partners[0]
            if atoms[q] == "P":
                links.append("anhydride")
            elif any(atoms[k] == "O" and b == 2 for k, b in bonds[q].items()):
                links.append("acyl anhydride")
            else:
                links.append("ester")
        kind = {0: "", 1: "monoester", 2: "diester", 3: "triester"}[links.count("ester")]
        others = [link for link in links if link != "ester"]
        report.append(" + ".join(x for x in [kind] + others if x) or "free phosphate")
    return report


examples = {
    "glycerol 3-phosphate": "OCC(O)COP(=O)(O)O",
    "phosphoserine": "NC(COP(=O)(O)O)C(=O)O",
    "dimethyl phosphate": "COP(=O)(O)OC",
    "trimethyl phosphate": "COP(=O)(OC)OC",
    "pyrophosphate": "OP(=O)(O)OP(=O)(O)O",
    "acetyl phosphate": "CC(=O)OP(=O)(O)O",
    "methyl triphosphate": "COP(=O)(O)OP(=O)(O)OP(=O)(O)O",
}
for name, smi in examples.items():
    print(f"{name:21} {phosphate_links(smi)}")

MONO = {"H": 1.00782503223, "O": 15.99491461957, "P": 30.97376199842}   # NIST, u
HPO3 = MONO["H"] + MONO["P"] + 3 * MONO["O"]
H3PO4 = 3 * MONO["H"] + MONO["P"] + 4 * MONO["O"]
print(f"HPO3 added by a kinase: {HPO3:.5f} u; H3PO4 (not added): {H3PO4:.5f} u")


def phosphoforms(peptide: str, k: int) -> list[str]:
    """All placements of k phosphates on S, T, Y (lowercase = phosphorylated)."""
    sites = [i for i, aa in enumerate(peptide) if aa in "STY"]
    return ["".join(aa.lower() if i in chosen else aa for i, aa in enumerate(peptide))
            for chosen in combinations(sites, k)]


toy = "GSPTYSEK"                                   # invented peptide
for k in (1, 2):
    forms = phosphoforms(toy, k)
    print(k, len(forms), forms[:4], f"mass shift {k * HPO3:.5f}")
```

```text
glycerol 3-phosphate  ['monoester']
phosphoserine         ['monoester']
dimethyl phosphate    ['diester']
trimethyl phosphate   ['triester']
pyrophosphate         ['anhydride', 'anhydride']
acetyl phosphate      ['acyl anhydride']
methyl triphosphate   ['monoester + anhydride', 'anhydride + anhydride', 'anhydride']
HPO3 added by a kinase: 79.96633 u; H3PO4 (not added): 97.97690 u
1 4 ['GsPTYSEK', 'GSPtYSEK', 'GSPTySEK', 'GSPTYsEK'] mass shift 79.96633
2 6 ['GsPtYSEK', 'GsPTySEK', 'GsPTYsEK', 'GSPtySEK'] mass shift 159.93266
```

Dimethyl phosphate is the smallest model of one DNA linkage; methyl triphosphate models ATP, whose α phosphorus is both an ester and an anhydride. The four singly phosphorylated forms of the toy peptide have the same mass: only fragment spectra can tell them apart.

## Worked example

> [!example] One phosphoryl group through a signaling cycle
> 1. **Kinase.** Ser–OH of a protein attacks the γ phosphorus of Mg²⁺-ATP in line; ADP leaves. Bonds: one anhydride broken, one monoester made. The configuration at that phosphorus is inverted (one displacement).[^berg]
> 2. **What changed on the protein.** +79.96633 u and two negative charges at pH 7 on what was a neutral hydroxyl, enough to alter the conformation or binding of the protein.[^berg][^nist]
> 3. **Phosphatase.** Water attacks the phosphorus of the phosphoserine; the serine oxygen leaves. A monoester is hydrolyzed to Ser–OH + Pi.
> 4. **Net cycle.** $\mathrm{ATP + H_2O \to ADP + P_i}$: each round of phosphorylation and dephosphorylation spends one ATP, the cost of keeping a switch reversible and controllable ([[ATP]], [[Cell Signaling]]).

## Common misconceptions

> [!warning] "Phosphate bonds are high-energy, so DNA is fragile"
> The "energy-rich" bonds are the anhydrides of ATP. The phosphodiester of DNA is one of the most stable bonds in biology: a half-life of about 30 million years for uncatalyzed attack at phosphorus.[^schroeder] Even ATP's anhydrides hydrolyze slowly without an enzyme ([[ATP]]).

> [!warning] "A kinase adds a phosphate (Pi) to the protein"
> It transfers a phosphoryl group from ATP; free phosphate is not the donor. The mass shift is therefore HPO₃ (79.966 u), not H₃PO₄ (97.977 u), a classic error when coding a modification table.

> [!warning] "Phosphatases reverse kinases by giving the phosphate back to ADP"
> A phosphatase transfers the phosphoryl group to water and releases Pi. The kinase and phosphatase reactions are two different transfers, which is why the cycle consumes ATP (Worked example).

## Exercises

> [!question] Exercise 1 (L2)
> Classify the phosphorus linkages in: cAMP, phosphatidylcholine, 1,3-bisphosphoglycerate (both phosphates), phosphoenolpyruvate, the α-β link of ATP, a DNA backbone linkage.

> [!success]- Solution
> cAMP: one phosphorus with two ester links (3' and 5' of the same ribose), a cyclic diester. Phosphatidylcholine: diester (glycerol and choline).[^lehninger] 1,3-Bisphosphoglycerate: C1 phosphate is an acyl anhydride, C3 phosphate a monoester. Phosphoenolpyruvate: an ester of an enol. ATP α-β: anhydride. DNA: diester.

> [!question] Exercise 2 (L2)
> How many negative charges does the backbone of a single-stranded 20-nucleotide DNA with free 5'- and 3'-OH ends carry at pH 7? Why do double-stranded fragments of different lengths separate by size in a gel?

> [!success]- Solution
> 19 phosphodiesters, one charge each: 19.[^berg] A 20-bp duplex carries 38. Charge grows in proportion to length, so the charge-to-mass ratio is nearly constant and the gel matrix separates fragments by size.[^lee]

> [!question] Exercise 3 (L2)
> Using the in-line geometry, explain why the entering and leaving groups of a phosphoryl transfer must be on opposite sides of phosphorus, and compare with SN2 at carbon.

> [!success]- Solution
> The nucleophile approaches the face opposite the leaving group, reaching a trigonal bipyramid with both groups apical; bond formation and breaking happen along one axis, and the three other oxygens invert. SN2 at carbon has the same backside attack and inversion ([[Nucleophilic Substitution]]); phosphorus differs in that a five-coordinate species is accessible.[^berg]

> [!question] Exercise 4 (L3, Python)
> List the doubly phosphorylated forms of the invented peptide `ASTPYSK` and their number; check the count with $\binom{n}{k}$.

> [!success]- Solution
> ```python
> from math import comb
> forms = phosphoforms("ASTPYSK", 2)
> print(len(forms), comb(4, 2), forms)
> ```
> ```text
> 6 6 ['AstPYSK', 'AsTPySK', 'AsTPYsK', 'AStPySK', 'AStPYsK', 'ASTPysK']
> ```
> Four candidate residues (S2, T3, Y5, S6), two phosphates: six isomers with identical precursor mass.

> [!question] Exercise 5 (L3)
> An enzyme transfers a phosphoryl group with **retention** of configuration at phosphorus. What does this imply? Name an example.

> [!success]- Solution
> An even number of in-line displacements, most simply two: the phosphoryl group is first transferred to a group of the enzyme, then from the enzyme to the acceptor. Phosphoglucomutase, with its phosphoserine intermediate, is such a double-displacement enzyme.[^berg]

> [!question] Exercise 6 (M1, Python)
> From a half-life of 30 million years for uncatalyzed attack at a diester phosphorus and $k_{cat} = 95$ s⁻¹ for staphylococcal nuclease,[^schroeder] compute $k_{non}$ and the rate enhancement.

> [!success]- Solution
> ```python
> from math import log
> year = 365.25 * 24 * 3600
> k_diester = log(2) / (30e6 * year)
> print(f"k(P-O diester) = {k_diester:.1e} s^-1; nuclease 95 s^-1 / k = {95 / k_diester:.1e}")
> ```
> ```text
> k(P-O diester) = 7.3e-16 s^-1; nuclease 95 s^-1 / k = 1.3e+17
> ```
> About $10^{17}$, the figure given by Schroeder and colleagues; it rivals the most proficient enzymes known ([[Decarboxylation#Frontier (M1)]]).

## Mastery checklist

- [ ] 1 Recognized: I can tell a phosphomonoester, diester, anhydride and acyl phosphate apart and give a biological example of each.
- [ ] 2 Understood: I can explain why phosphodiesters are so stable (Westheimer's charge argument) and describe in-line phosphoryl transfer with inversion.
- [ ] 3 Practiced: I can classify phosphate linkages from structures or SMILES, compute phosphorylation mass shifts and count positional isomers.
- [ ] 4 Applied: I searched a real phosphoproteomics result or a UniProt entry for phosphosites and checked the mass shifts and candidate residues.
- [ ] 5 Explained: I can explain inversion versus retention, two-metal-ion catalysis, and why kinase-phosphatase cycles cost ATP.

## References

[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of nucleic acids (one negative charge per phosphodiester), of catalytic strategies (restriction enzyme EcoRV: in-line attack of water on phosphorus, pentacoordinate transition state, inversion of configuration shown with a phosphorothioate substrate, no covalent intermediate; Mg²⁺-NTP complexes as substrates of NTP-using enzymes), of covalent modification (protein kinases transfer the γ-phosphoryl of ATP to Ser, Thr, Tyr; protein phosphatases; a phosphoryl group adds two negative charges), of glycolysis (glucose 6-phosphate trapped by its charge; acyl phosphate of 1,3-bisphosphoglycerate), of glycogen metabolism (phosphoglucomutase and its phosphoserine), of activated carriers (NADP⁺ 2'-phosphate), of DNA polymerases (3'-OH attacks the α phosphate, PPi released) and of signal transduction (adenylate cyclase, cAMP phosphodiesterase).
[^lehninger]: [[Lehninger Principles of Biochemistry (Nelson)]], 8th ed. (2021), treatment of nucleotides and nucleic acids (phosphodiester linkages), of lipids (glycerophospholipids: a phosphodiester joins glycerol to a polar head-group alcohol) and of bioenergetics (phosphoryl group transfers; acyl phosphates and phosphoenolpyruvate) (chapter numbers not verified).
[^westheimer]: [[Westheimer 1987 - Why Nature Chose Phosphates]], *Science* 235:1173-1178.
[^schroeder]: [[Schroeder 2006 - The Time Required for Water Attack at the Phosphorus Atom of Simple Phosphodiesters and of DNA]], *PNAS* 103:4052-4055 (P–O cleavage half-life of about 30 million years at 25 °C; staphylococcal nuclease, $k_{cat} = 95$ s⁻¹, enhances the rate about $10^{17}$-fold).
[^yang]: [[Yang 2006 - Making and Breaking Nucleic Acids - Two-Mg2+-Ion Catalysis and Substrate Specificity]], *Molecular Cell* (two Mg²⁺ ions in all DNA and RNA polymerases and many nucleases; their sensitivity to electrostatics).
[^manning]: [[Manning 2002 - The Protein Kinase Complement of the Human Genome]], *Science* 298:1912-1934 (518 protein kinase genes).
[^explorenz]: [[ExplorEnz]], IUBMB Enzyme List: EC 2.7 transferring phosphorus-containing groups; EC 3.1.3 phosphoric-monoester hydrolases; EC 3.1.4 phosphoric-diester hydrolases (3.1.4.17, 3',5'-cyclic-nucleotide phosphodiesterase).
[^nist]: [[NIST Atomic Weights and Isotopic Compositions]], isotopic masses of ¹H, ¹⁶O and ³¹P.
[^lee]: [[Lee 2012 - Agarose Gel Electrophoresis for the Separation of DNA Fragments]], *Journal of Visualized Experiments* (negatively charged phosphate backbone, migration to the anode, separation by size).
