---
aliases:
  - Acyl Substitution
  - Acyl Transfer
  - Addition-Elimination
  - Tetrahedral Intermediate
  - Group-Transfer Potential
  - Activated Thioester
  - Substitution nucléophile acyle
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
  - "[[Nucleophile]]"
  - "[[Electrophile]]"
  - "[[Hydrolysis]]"
  - "[[Gibbs Free Energy]]"
related:
  - "[[Peptide Bond]]"
  - "[[Translation]]"
  - "[[Ribosome]]"
  - "[[Transfer RNA]]"
  - "[[ATP]]"
  - "[[Enzyme Catalysis]]"
  - "[[Claisen Condensation]]"
  - "[[Phosphate Ester]]"
  - "[[Fatty Acid Metabolism]]"
  - "[[Histone Modification]]"
  - "[[Post-Translational Modification]]"
  - "[[Steady-State Approximation]]"
projects: []
sources:
  - "[[Organic Chemistry (OpenStax)]]"
  - "[[Biochemistry (Berg)]]"
  - "[[Lehninger Principles of Biochemistry (Nelson)]]"
  - "[[Nissen 2000 - The Structural Basis of Ribosome Activity in Peptide Bond Synthesis]]"
  - "[[Daylight Theory Manual]]"
  - "[[NIST Atomic Weights and Isotopic Compositions]]"
---

# Nucleophilic Acyl Substitution

> [!abstract]
> A nucleophile replaces the leaving group of an acid derivative: it adds to the C=O, then the tetrahedral intermediate expels the leaving group and the C=O returns. Thioesters, esters and amides form a reactivity ladder that cells walk down: ATP activates a carboxylate, acetyl-CoA hands over acetyl groups, and the ribosome turns an ester into a peptide bond.

## Definition

In a **nucleophilic acyl substitution**, a nucleophile Nu replaces the group Y bonded to an acyl carbon, R–CO–Y + Nu⁻ → R–CO–Nu + Y⁻. It takes two steps: **addition** of the nucleophile to the carbonyl carbon gives a **tetrahedral intermediate**, then **elimination** of Y regenerates the C=O.[^os212] It is the reaction of carboxylic acids and their derivatives, whose acyl carbon carries a leaving group; aldehydes and ketones, which lack one, stop at the addition ([[Nucleophilic Addition]]).[^osprev] Because the acyl group moves from Y to Nu, biochemists call it **acyl transfer**; with water as nucleophile it is a [[Hydrolysis]].

## Why it matters

- **Every protein is made and degraded by it.** Peptide bonds form when an amine attacks an ester on the ribosome and are cut by proteases ([[Peptide Bond]], [[Translation]]).[^berg]
- **Acetyl-CoA, the hub of metabolism, is an activated thioester.** Its acetyl group is transferred to nitrogen, oxygen and carbon nucleophiles: histone lysines, alcohols, and the enolates of [[Claisen Condensation|Claisen condensations]].[^berg][^lehninger]
- **Predicting products.** Knowing the reactivity order lets you say, from a pathway diagram, which transfers can run directly and which must be paid for with ATP ([[ATP]], [[Metabolic Pathway]]).
- **Proteomics and annotation.** Acyl transfers onto proteins (acetylation, acylation, ubiquitination) are recorded as modifications with fixed mass shifts ([[Post-Translational Modification]], Worked example); reaction databases store them as atom-mapped transformations whose reaction center is two bond edits (Computational representation).[^daylight]

## Core (L2)

### Mechanism and reactivity

```mermaid
flowchart LR
  A["R–CO–Y<br/>acid derivative"] -->|"1. Nu: adds to C=O"| T["tetrahedral intermediate<br/>R–C(O⁻)(Y)(Nu)"]
  T -->|"2. C=O re-forms,<br/>Y⁻ leaves"| P["R–CO–Nu + Y⁻"]
  T -.->|"or Nu⁻ leaves:<br/>back to start"| A
```

- **Reactivity order.** Toward nucleophiles: acid chloride > acid anhydride > thioester > ester > amide.[^os212] Two effects combine. A substituent that donates its lone pair into the C=O by resonance makes the carbonyl carbon less electrophilic: strongly for the amide nitrogen, weakly for the thioester sulfur ([[Electrophile]]). And the weaker the base Y⁻, the better it leaves from the tetrahedral intermediate.[^os212]
- **Carboxylates** sit below amides: at pH 7 they are anions, which repel nucleophiles, and they have no leaving group (O²⁻ cannot leave) ([[Carbonyl Group#Two families]]).
- **The downhill rule.** A more reactive derivative can be converted directly into a less reactive one, not the reverse.[^os212] Thioester → ester → amide → carboxylate are allowed; the reverse steps need an activation, which in cells means ATP. "Direct" says nothing about speed: amides are hydrolyzed only on heating in acid or base, or by enzymes.[^os217]

### Predicting the product

| Nucleophile | Reaction | Product from R–CO–Y |
|---|---|---|
| H₂O | hydrolysis | R–COOH (R–COO⁻ at pH 7) + HY |
| R′OH | alcoholysis | ester R–CO–OR′ |
| R′SH | thiolysis | thioester R–CO–SR′ |
| R′NH₂ | aminolysis | amide R–CO–NHR′ |
| HPO₄²⁻ | phosphorolysis | acyl phosphate R–CO–OPO₃²⁻ |

Find the acyl group, the leaving group and the nucleophile; the product joins the acyl group to the nucleophile, and the leaving group takes the proton. Then check the direction with the reactivity order.

### Acyl transfer in cells

```mermaid
flowchart LR
  A["R–COO⁻<br/>carboxylate"] -->|"+ ATP, − PPi"| B["R–CO–AMP<br/>acyl adenylate"]
  B -->|"+ CoA–SH, − AMP"| C["R–CO–S–CoA<br/>thioester"]
  B -->|"+ tRNA, − AMP"| D["aminoacyl–tRNA<br/>ester"]
  D -->|"+ amine of the next<br/>aminoacyl-tRNA (ribosome)"| E["peptide bond<br/>amide"]
  C -->|"+ Lys–NH₂"| F["N⁶-acyllysine<br/>amide"]
  E -->|"+ H₂O (protease)"| A
```

- **Activation by ATP.** Fatty acids are converted into fatty acyl-CoA in two steps: the carboxylate attacks ATP to give an acyl adenylate (a mixed anhydride) and pyrophosphate, then CoA's thiol displaces AMP.[^lehninger] Aminoacyl-tRNA synthetases use the same two steps, with the 2′- or 3′-hydroxyl of the tRNA's terminal adenosine as the final nucleophile, which gives an ester ([[Transfer RNA]]).[^berg] In both cases the pyrophosphate released is hydrolyzed, which pulls the activation forward.[^lehninger]
- **Acetyl-CoA, an activated thioester.** Its hydrolysis has $\Delta G^{\circ\prime} = -31.4$ kJ/mol, close to that of ATP.[^berg] Thioesters are less stabilized by resonance than oxygen esters, so they are higher in free energy relative to their hydrolysis products, and their acyl groups are transferred readily.[^berg] Histone acetyltransferases, for example, transfer the acetyl group of acetyl-CoA to lysine side chains ([[Histone Modification]], Worked example).[^lehninger]
- **Peptide bond formation.** On the ribosome, the α-amino group of the aminoacyl-tRNA in the A site attacks the ester carbonyl of the peptidyl-tRNA in the P site; the tetrahedral intermediate expels the P-site tRNA, and the chain, one residue longer, now hangs on the A-site tRNA ([[Ribosome]]).[^berg] Ester → amide is downhill, so no extra energy is spent at this step: it was paid when the synthetase made the ester. The catalytic site is made of RNA only.[^nissen]
- **Proteolysis.** A serine protease cuts a peptide bond by two acyl transfers: the active-site serine attacks the amide and becomes an acyl-enzyme (an ester), then water hydrolyzes that ester ([[Hydrolysis#Deeper (L2)]]).[^berg]

## Advanced (L3)

- **Running the ladder backwards.** The first step of a serine protease converts an amide into an ester, against the reactivity order. The enzyme pays for it: a histidine removes the serine proton as it attacks, an **oxyanion hole** donates hydrogen bonds to the negatively charged oxygen of the tetrahedral intermediate, and the histidine then protonates the leaving nitrogen so that it departs as a neutral amine rather than as an amide anion.[^berg]
- **Making a thioester by oxidation.** Glyceraldehyde 3-phosphate dehydrogenase adds an active-site cysteine to the aldehyde of its substrate (a thiohemiacetal), oxidizes it with NAD⁺ to a thioester, then lets phosphate attack that thioester to release the acyl phosphate 1,3-bisphosphoglycerate. The energy of the oxidation is captured in an acyl group of high transfer potential ([[Glycolysis]], [[Organic Redox Reaction]]).[^lehninger]
- **Partitioning of the tetrahedral intermediate.** Whether a substitution goes forward depends on which group leaves from the intermediate: the nucleophile (back to the start) or Y (product). Leaving-group ability tracks the weakness of the departing base;[^os212] the kinetics are in the Mathematical representation.
- **Transfer rules as data.** A template-based reaction predictor stores "move an acyl group from S to N" as a generic transformation in a reaction language such as SMIRKS, then applies it to any matching molecule.[^daylight-smirks] The `predict` function below is that idea reduced to the reactivity order.

## Mathematical representation

**Group-transfer potential.** Let $\Delta G^{\circ\prime}_{\mathrm{hyd}}(\mathrm{A{-}X})$ be the standard free energy of hydrolysis of an acyl compound A–X ([[Gibbs Free Energy]]). For the transfer A–X + H–Y ⇌ A–Y + H–X, which is the hydrolysis of A–X minus the hydrolysis of A–Y (Hess's law),

$$\Delta G^{\circ\prime}_{\mathrm{transfer}} = \Delta G^{\circ\prime}_{\mathrm{hyd}}(\mathrm{A{-}X}) - \Delta G^{\circ\prime}_{\mathrm{hyd}}(\mathrm{A{-}Y}), \qquad K' = e^{-\Delta G^{\circ\prime}_{\mathrm{transfer}}/RT},$$

with $R$ the gas constant and $T$ the temperature. A donor transfers favourably to an acceptor whose adduct has a less negative free energy of hydrolysis: this is the thermodynamic form of the downhill rule.

> [!tip] In plain words
> The transfer breaks one bond and makes another, so compare what each releases with water. If hydrolysis of A-X gives $-40$ kJ/mol and that of A-Y gives $-25$ (invented numbers), the transfer gives $-15$: it is downhill, and $K'$ is above 1.

**Kinetics of the two steps.** For R–CO–Y + Nu ⇌ T (rate constants $k_1$, $k_{-1}$), then T → R–CO–Nu + Y ($k_2$), the steady state of the tetrahedral intermediate T ([[Steady-State Approximation]]) gives

$$v = \frac{k_1 k_2}{k_{-1} + k_2}\,[\mathrm{RCOY}][\mathrm{Nu}], \qquad p_{\text{forward}} = \frac{k_2}{k_{-1} + k_2},$$

where $p_{\text{forward}}$ is the probability that T expels Y rather than Nu. If Nu is a much better leaving group than Y ($k_{-1} \gg k_2$), almost every intermediate reverts: methoxide adding to an amide falls back off.

> [!tip] In plain words
> The intermediate stands at a fork: go back ($k_{-1}$) or go on ($k_2$). With $k_2 = 3$ and $k_{-1} = 1$, three out of four go on. The speed is the rate of reaching the fork times that share.

**Reaction center.** With mapped atoms, an acyl transfer from Y to Nu is two edits: $\Delta b(\mathrm{C_{acyl}}, \mathrm{Y}) = -1$ and $\Delta b(\mathrm{C_{acyl}}, \mathrm{Nu}) = +1$ ([[Nucleophilic Addition#Mathematical representation]]).

## Computational representation

The reactivity order as a list, a product predictor that applies the downhill rule, and the reaction center of peptide bond formation computed from mapped bond lists (atom numbers act as atom maps, as in [[Carbonyl Group#Computational representation]]). The same reaction written as an atom-mapped reaction SMILES is `[CH3:1][C:2](=[O:3])[O:4][CH3:5].[CH3:7][NH2:6]>>[CH3:1][C:2](=[O:3])[NH:6][CH3:7].[CH3:5][OH:4]`.[^daylight]

```python
import re

# Reactivity of acyl donors toward nucleophiles, most reactive first.
ORDER = ["acid chloride", "acid anhydride", "thioester", "ester", "amide", "carboxylate"]
PRODUCT = {"H2O": "carboxylate", "R'SH": "thioester", "R'OH": "ester", "R'NH2": "amide"}


def predict(donor: str, nucleophile: str):
    """Product class of R-CO-Y + Nu-H, and whether the transfer goes directly."""
    product = PRODUCT[nucleophile]
    gap = ORDER.index(product) - ORDER.index(donor)
    verdict = "direct" if gap > 0 else "exchange" if gap == 0 else "needs activation"
    return product, verdict


for donor in ["thioester", "ester", "amide"]:
    row = [f"{nu}->{p} ({v})" for nu in PRODUCT for p, v in [predict(donor, nu)]]
    print(f"{donor:9} | " + " | ".join(row))


def bonds(spec: str) -> dict:
    """'C1-C2 C2=O3' -> {frozenset({1, 2}): 1, ...}; atom numbers act as atom maps."""
    return {frozenset((int(i), int(j))): 1 if b == "-" else 2
            for _, i, b, _, j in re.findall(r"([A-Z])(\d+)([-=])([A-Z])(\d+)", spec)}


def edits(before: str, after: str) -> list:
    b0, b1 = bonds(before), bonds(after)
    return [f"{sorted(p)}: {b0.get(p, 0)}->{b1.get(p, 0)}"
            for p in sorted(set(b0) | set(b1), key=sorted) if b0.get(p, 0) != b1.get(p, 0)]


# Peptide bond formation modelled as aminolysis of an ester (the peptidyl-tRNA ester):
# methyl acetate (C1 C2 O3 O4 C5) + methylamine (N6 C7) -> N-methylacetamide + methanol
print(edits("C1-C2 C2=O3 C2-O4 O4-C5 N6-C7", "C1-C2 C2=O3 C2-N6 N6-C7 O4-C5"))

# Lysine acetylation: the acetyl group (C2H3O) replaces one H on the side-chain nitrogen.
MONO = {"C": 12.0, "H": 1.00782503223, "O": 15.99491461957}
shift = {"C": 2, "H": 3 - 1, "O": 1}
print(shift, round(sum(MONO[el] * n for el, n in shift.items()), 4), "u")
```

```text
thioester | H2O->carboxylate (direct) | R'SH->thioester (exchange) | R'OH->ester (direct) | R'NH2->amide (direct)
ester     | H2O->carboxylate (direct) | R'SH->thioester (needs activation) | R'OH->ester (exchange) | R'NH2->amide (direct)
amide     | H2O->carboxylate (direct) | R'SH->thioester (needs activation) | R'OH->ester (needs activation) | R'NH2->amide (exchange)
['[2, 4]: 1->0', '[2, 6]: 0->1']
{'C': 2, 'H': 2, 'O': 1} 42.0106 u
```

The table reproduces the ladder: a thioester can go anywhere below it, an amide only to the carboxylate (and slowly). The reaction center of peptide bond formation is exactly two edits, the C–O bond to the leaving alcohol broken and the C–N bond formed; the C=O (atoms 2 and 3) is unchanged between start and end, although it was transiently a single bond in the tetrahedral intermediate. Monoisotopic masses are from NIST.[^nist]

## Worked example

> [!example] Acetylation of a histone lysine
> 1. **Identify the partners.** Acetyl-CoA, CH₃–CO–S–CoA, is the acyl donor: a thioester. The nucleophile is the ε-amino group of a lysine side chain, –CH₂–NH₂ (its free, deprotonated form).[^lehninger]
> 2. **Mechanism.** The nitrogen lone pair adds to the thioester carbonyl → tetrahedral intermediate → the C=O re-forms and expels CoA–S⁻, the better leaving group (a thiolate, far weaker as a base than an amide anion).[^os212]
> 3. **Direction.** Thioester → amide is two steps down the reactivity order: direct, and favourable (`predict("thioester", "R'NH2")` gives `('amide', 'direct')`).
> 4. **Product.** N⁶-acetyllysine + CoA–SH. The side chain loses its positive charge: an amide nitrogen is not basic, which is why acetylation weakens the binding of histone tails to DNA ([[Histone Modification]]).[^lehninger]
> 5. **What a mass spectrometer sees.** The lysine gains C₂H₂O, +42.0106 u (code above), the signature searched for in acetylome data ([[Post-Translational Modification]]).

## Common misconceptions

> [!warning] "Acyl substitution is a one-step displacement, like SN2"
> At a trigonal acyl carbon the nucleophile adds first, to a tetrahedral intermediate, and the leaving group departs in a second step.[^os212] This is why carbonyl reactivity (how electrophilic the C=O is) matters as much as leaving-group ability, unlike in [[Nucleophilic Substitution]] at an sp³ carbon.

> [!warning] "Thioesters are reactive because the C–S bond is weak"
> The key is resonance: the sulfur lone pair overlaps poorly with the carbonyl π system, so a thioester is less stabilized than an oxygen ester while its hydrolysis products are just as stable. The difference in free energy is what makes acetyl-CoA an activated carrier.[^berg]

> [!warning] "The ribosome uses GTP or ATP to make each peptide bond"
> Peptidyl transfer itself is an ester → amide aminolysis that runs downhill; the energy was invested earlier, when the aminoacyl-tRNA synthetase used ATP to make the aminoacyl ester.[^berg] GTP hydrolysis by translation factors pays for other steps (delivery, translocation; [[Translation]]).[^berg]

> [!warning] "Downhill means fast"
> The order says which transfers are possible without activation, not how fast they go: amide hydrolysis is favourable but takes heat with strong acid or base, or an enzyme.[^os217]

## Exercises

> [!question] Exercise 1 (L2)
> Predict the products and say whether each reaction is direct or needs activation: (a) acetyl-CoA + H₂O; (b) methyl acetate + methylamine; (c) N-methylacetamide + methanol; (d) palmitoyl-CoA + the hydroxyl of glycerol 3-phosphate; (e) acetate + CoA–SH.

> [!success]- Solution
> (a) Acetate + CoA–SH: direct (hydrolysis of a thioester). (b) N-methylacetamide + methanol: direct (ester → amide). (c) Methyl acetate + methylamine would be the products, but amide → ester is uphill: needs activation, no reaction alone. (d) An acylglycerol phosphate (ester) + CoA–SH: direct, thioester → ester, the first acylation of membrane lipid synthesis.[^lehninger] (e) Acetyl-CoA: uphill from a carboxylate; it needs ATP (via an acyl adenylate).

> [!question] Exercise 2 (L2)
> For peptidyl transfer on the ribosome, name the nucleophile, the electrophilic carbon, the tetrahedral intermediate and the leaving group, and explain why the reaction can proceed without an energy source at that step.

> [!success]- Solution
> Nucleophile: the α-amino group of the A-site aminoacyl-tRNA. Electrophile: the ester carbonyl carbon linking the peptide to the P-site tRNA. Intermediate: a tetrahedral carbon bonded to the chain, O⁻ (or OH), the incoming N and the tRNA's 3′-O. Leaving group: the 3′-oxygen of the P-site tRNA (as an alkoxide, protonated as it leaves).[^berg] Ester → amide is downhill in the reactivity order, so it proceeds once the groups are positioned.

> [!question] Exercise 3 (L2)
> Activating an amino acid converts ATP into AMP and pyrophosphate, which is then hydrolyzed. Write the two steps, classify each as an acyl or a phosphoryl transfer, and explain why pyrophosphate hydrolysis matters.

> [!success]- Solution
> Step 1: the carboxylate oxygen attacks the α-phosphorus of ATP: aminoacyl-AMP + PPi. This is a phosphoryl transfer (nucleophile at P; [[Phosphate Ester]]). Step 2: the tRNA hydroxyl attacks the acyl carbon of the aminoacyl-AMP: aminoacyl-tRNA + AMP, an acyl substitution (anhydride → ester, downhill).[^berg] Hydrolysis of PPi removes a product of step 1 and makes the overall activation strongly favourable.[^lehninger]

> [!question] Exercise 4 (L3, Python)
> Using $\Delta G^{\circ\prime}_{\mathrm{hyd}} = -31.4$ kJ/mol for acetyl-CoA[^berg] and an invented round value of −20.0 kJ/mol for the hydrolysis of an acetyl ester, compute $\Delta G^{\circ\prime}$ and $K'$ at 310.15 K for acetyl transfer from CoA to the alcohol.

> [!success]- Solution
> ```python
> import math
> R, T = 8.314e-3, 310.15                      # kJ/(mol K), K
> dg = -31.4 - (-20.0)                         # hydrolysis of donor minus hydrolysis of product
> print(round(dg, 1), f"{math.exp(-dg / (R * T)):.0f}")
> ```
> Output: `-11.4 83`. $\Delta G^{\circ\prime} = -11.4$ kJ/mol and $K' \approx 83$: the transfer runs forward, by a factor set by the gap in hydrolysis free energies, the quantitative form of the downhill rule.

> [!question] Exercise 5 (L3, Python)
> For the tetrahedral intermediate, compute $p_{\text{forward}} = 1/(1 + k_{-1}/k_2)$ for $k_{-1}/k_2 = 10^{-3}, 1, 10^{3}, 10^{6}$ (illustrative ratios). Which case describes methoxide attacking an amide?

> [!success]- Solution
> ```python
> for ratio in [1e-3, 1, 1e3, 1e6]:
>     print(ratio, f"{1 / (1 + ratio):.2e}")
> ```
> Output: 9.99e-01, 5.00e-01, 9.99e-04, 1.00e-06. Methoxide is a far better leaving group than the amide nitrogen anion,[^os212] so $k_{-1} \gg k_2$ (the last rows): nearly every intermediate expels methoxide again, and no ester forms.

> [!question] Exercise 6 (L3)
> The first step of a serine protease converts an amide into an ester, against the reactivity order. List what the active site provides that free serine in water does not, and relate each to a term of $p_{\text{forward}}$.

> [!success]- Solution
> (1) A histidine that removes the serine proton as it attacks: a stronger nucleophile, larger $k_1$. (2) An oxyanion hole that hydrogen-bonds the O⁻ of the tetrahedral intermediate: a lower barrier on both sides. (3) The same histidine, now protonated, donates its proton to the leaving nitrogen, which departs as a neutral amine instead of an amide anion: a much larger $k_2$.[^berg] (4) Binding that holds the peptide in place. Raising $k_2$ relative to $k_{-1}$ (expulsion of serine) is what turns the uphill step into a working one; the second step, ester hydrolysis, is downhill.

## Mastery checklist

- [ ] 1 Recognized: I can identify the acyl group, the leaving group and the nucleophile in an acyl substitution.
- [ ] 2 Understood: I can draw the addition-elimination mechanism and explain the order thioester > ester > amide by resonance and leaving-group ability.
- [ ] 3 Practiced: I can predict products and directions, compute group-transfer equilibria, and compute a reaction center from mapped bonds.
- [ ] 4 Applied: I can annotate the acyl transfers of a pathway (activation, transfer, hydrolysis) and the mass shifts of acylations in proteomics data.
- [ ] 5 Explained: I can explain why cells activate carboxylates with ATP, why acetyl-CoA is an activated carrier, and how proteases and the ribosome manage the tetrahedral intermediate.

## References

[^os212]: [[Organic Chemistry (OpenStax)]], sec. 21.2 "Nucleophilic Acyl Substitution Reactions".
[^os217]: [[Organic Chemistry (OpenStax)]], sec. 21.7 "Chemistry of Amides".
[^osprev]: [[Organic Chemistry (OpenStax)]], "Preview of Carbonyl Chemistry" (unnumbered interchapter after ch. 18: aldehydes and ketones lack the leaving group that acid derivatives have).
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002).
[^lehninger]: [[Lehninger Principles of Biochemistry (Nelson)]], 8th ed. (2021).
[^nissen]: [[Nissen 2000 - The Structural Basis of Ribosome Activity in Peptide Bond Synthesis]], *Science* 289:920-930 (only conserved 23S rRNA nucleotides surround the peptidyl transferase site).
[^daylight]: [[Daylight Theory Manual]], ch. 3 "SMILES - A Simplified Chemical Language" (reaction SMILES and atom maps).
[^daylight-smirks]: [[Daylight Theory Manual]], ch. 5 "SMIRKS - A Reaction Transform Language".
[^nist]: [[NIST Atomic Weights and Isotopic Compositions]], relative atomic masses of ¹H, ¹²C and ¹⁶O.
