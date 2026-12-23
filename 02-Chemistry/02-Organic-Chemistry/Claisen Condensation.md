---
aliases:
  - Claisen Reaction
  - Ester Condensation
  - Retro-Claisen Reaction
  - Thiolysis
  - Decarboxylative Claisen Condensation
  - β-Keto Ester
  - β-Keto Thioester
  - Condensation de Claisen
tags:
  - type/concept
  - domain/chemistry
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Carbonyl Group]]"
  - "[[Nucleophilic Acyl Substitution]]"
  - "[[Aldol Reaction]]"
  - "[[Acid-Base Equilibrium]]"
  - "[[Gibbs Free Energy]]"
related:
  - "[[Decarboxylation]]"
  - "[[Fatty Acid Metabolism]]"
  - "[[Citric Acid Cycle]]"
  - "[[Organic Redox Reaction]]"
  - "[[Elimination Reaction]]"
  - "[[Enzyme Catalysis]]"
  - "[[Lipid]]"
  - "[[Metabolic Pathway]]"
  - "[[Enzyme]]"
projects: []
sources:
  - "[[Organic Chemistry (OpenStax)]]"
  - "[[Lehninger Principles of Biochemistry (Nelson)]]"
  - "[[ExplorEnz]]"
---

# Claisen Condensation

> [!abstract]
> The Claisen condensation joins two esters, or two thioesters: the enolate of one attacks the carbonyl of the other, which expels its alkoxide or thiolate, and a β-keto ester forms. It is the aldol reaction of acid derivatives. Thiolase uses it to make and break acetoacetyl-CoA, and fatty acid synthase, driven by the loss of CO₂ from malonyl, uses it to add two carbons per cycle.

## Definition

In a **Claisen condensation**, the enolate of an ester with an α-hydrogen adds to the carbonyl carbon of a second ester molecule; the tetrahedral intermediate expels the alkoxide, and the product is a **β-keto ester** (a ketone on the carbon β to the ester carbonyl).[^os23] The first step is the same as in the [[Aldol Reaction]]; the difference is the acceptor, which carries a leaving group, so the addition is followed by elimination: a [[Nucleophilic Acyl Substitution]] with a carbon nucleophile.[^os23] Thioesters react in the same way and give β-keto thioesters. The reverse cleavage of a β-keto (thio)ester by a nucleophile is a **retro-Claisen** reaction; when the nucleophile is a thiol, it is called **thiolysis**.[^lehninger]

## Why it matters

- **Fatty acid synthesis.** Every two-carbon extension of a fatty acid chain starts with a Claisen condensation between an acyl thioester and malonyl-ACP, a mixed Claisen in which the malonyl unit loses CO₂ ([[Fatty Acid Metabolism]]).[^os2313][^lehninger]
- **β-Oxidation runs it backwards.** Each turn of fatty acid oxidation ends with a thiolysis that releases acetyl-CoA from a β-ketoacyl-CoA.[^lehninger]
- **Ketone bodies and sterols** start from acetoacetyl-CoA, made by thiolase from two acetyl-CoA.[^lehninger]
- **Counting carbons.** The two-carbon logic of these reactions explains why natural fatty acids have mostly even numbers of carbons, and turns pathway stoichiometry (malonyl-CoA, CO₂, NADPH per fatty acid) into simple bookkeeping (Mathematical representation), the kind of constraint a [[Genome-Scale Metabolic Model]] encodes.

## Core (L2)

### Mechanism and driving force

```mermaid
flowchart LR
  E1["ester with α-H<br/>CH₃–CO–OEt"] -->|"EtO⁻ removes α-H"| EN["ester enolate"]
  EN -->|"adds to C=O of<br/>a second ester"| T["tetrahedral<br/>intermediate"]
  T -->|"EtO⁻ leaves"| K["β-keto ester<br/>CH₃–CO–CH₂–CO–OEt"]
  K -->|"EtO⁻ removes the<br/>doubly activated H"| KA["β-keto ester enolate<br/>(drives the equilibrium)"]
```

- **Steps.** (1) A base removes an α-hydrogen (ester α-C–H pKa about 25).[^os225] (2) The enolate adds to the carbonyl of a second ester. (3) The tetrahedral intermediate expels the alkoxide. Two molecules of ethyl acetate give ethyl acetoacetate and ethanol.[^os23]
- **Why a full equivalent of base.** The CH₂ between the two carbonyls of the product is much more acidic than the starting ester (compare pKa 9 for a 1,3-diketone, [[Carbonyl Group#α-Hydrogens and enolates]]),[^os225] so the alkoxide deprotonates it. This last, favourable step pulls the whole sequence of equilibria forward, and the base is consumed, not regenerated.[^os23]
- **Aldol versus Claisen.** Same nucleophile (an enolate), different electrophile: an aldehyde or ketone keeps the nucleophile and gives a β-hydroxy carbonyl (addition); an ester or thioester loses its OR or SR and gives a β-keto carbonyl (substitution).[^os23]

### Three enzymes

| Enzyme | Nucleophile (enolate of) | Electrophile | Group that leaves | Driving force |
|---|---|---|---|---|
| Thiolase | acetyl-CoA | acetyl thioester bonded to an active-site Cys | Cys thiolate | reversible; runs as thiolysis in β-oxidation |
| β-Ketoacyl-ACP synthase (fatty acid synthase) | malonyl-ACP, as it loses CO₂ | acyl thioester bonded to an active-site Cys | Cys thiolate (and CO₂) | decarboxylation |
| Citrate synthase | acetyl-CoA | ketone C2 of oxaloacetate | none at that step: the citryl-CoA thioester is then hydrolyzed | thioester hydrolysis |

Mechanisms from Lehninger;[^lehninger] the fatty acid step is the mixed Claisen of McMurry's biological examples.[^os2313]

- **Thiolase** first transfers an acetyl group from acetyl-CoA to its own cysteine (a thioester exchange), then condenses it with the enolate of a second acetyl-CoA, releasing the cysteine: two acetyl-CoA ⇌ acetoacetyl-CoA + CoA–SH, the first step of ketone body and sterol synthesis.[^lehninger] In β-oxidation, the same chemistry runs backwards: the thiolate of CoA (via the enzyme's cysteine) attacks the β-keto carbon of a 3-ketoacyl-CoA, the C2–C3 bond breaks, and acetyl-CoA leaves as an enolate ([[Fatty Acid Metabolism]]).[^lehninger]
- **β-Ketoacyl-ACP synthase**, the condensing activity of fatty acid synthase, holds the growing acyl chain on a cysteine. Malonyl-ACP loses CO₂, and the resulting carbanion (an enolate of the thioester) attacks the acyl thioester, giving a 3-ketoacyl-ACP two carbons longer.[^lehninger][^os2313] Reduction, dehydration and a second reduction then turn the ketone into a CH₂ ([[Organic Redox Reaction]], [[Elimination Reaction]]), and the cycle repeats until palmitate (C16).[^lehninger]
- **Citrate synthase** (EC 2.3.3.1) makes citrate from acetyl-CoA, oxaloacetate and water.[^explorenz] An active-site base removes a proton from the methyl group of acetyl-CoA; the resulting enol(ate) adds to the ketone carbon of oxaloacetate to give citryl-CoA, whose thioester is then hydrolyzed, which makes the overall reaction strongly favourable ([[Citric Acid Cycle]]).[^lehninger] The nucleophile is a thioester enolate, as in a Claisen condensation, but the electrophile is a ketone, as in an aldol: the step is an aldol-type addition followed by a [[Hydrolysis]].

## Advanced (L3)

- **Why malonyl.** Condensing two acetyl thioesters directly is unfavourable. Fatty acid synthesis first spends ATP to carboxylate acetyl-CoA to malonyl-CoA (acetyl-CoA carboxylase, with biotin); losing that CO₂ during the condensation then generates the carbanion without a strong base and makes the condensation favourable.[^lehninger] The energy of ATP is stored in a C–C bond and released as CO₂ ([[Decarboxylation]]).
- **Breaking C–C needs a β-carbonyl.** A retro-Claisen expels a carbanion, which is only possible when a carbonyl stabilizes it as an enolate. β-Oxidation therefore oxidizes the β-carbon to a ketone (dehydrogenation, hydration, dehydrogenation) before thiolase can cut.[^lehninger] Synthesis reverses the logic with distinct enzymes, ACP instead of CoA and NADPH instead of NAD⁺ and FAD, so the two pathways can be regulated separately ([[Metabolic Pathway]]).[^lehninger]
- **Stereospecificity and names.** Citrate synthase adds to one face of the C-2 carbonyl of oxaloacetate; the usual enzyme of animals and plants is citrate (Si)-synthase, and some anaerobes have a citrate (Re)-synthase (EC 2.3.3.3) of opposite stereospecificity ([[Carbonyl Group#Advanced (L3)]]).[^explorenz]
- **Retired EC numbers.** Citrate synthase was created in 1961 as EC 4.1.3.7, a lyase, and transferred in 2002 to EC 2.3.3.1, a transferase.[^explorenz] Annotations made before the transfer can still carry the old number; check EC codes against the current list before comparing genomes ([[Enzyme]]).

## Mathematical representation

**Chain bookkeeping.** Let $n_0$ be the number of carbons of the primer and $n$ that of the product. Each cycle of fatty acid synthesis adds two carbons from one malonyl-CoA, releases one CO₂ and uses two NADPH (one per reduction), so

$$k = \frac{n - n_0}{2}, \qquad \text{malonyl-CoA} = \text{CO}_2 = k, \qquad \text{NADPH} = 2k.$$

> [!tip] In plain words
> Each cycle adds two carbons, so the number of cycles is half the number of carbons added. Every cycle takes in one malonyl-CoA, gives off one carbon dioxide and spends two NADPH. From 2 to 10 carbons: 4 cycles and 8 NADPH.

For palmitate from an acetyl primer, $n_0 = 2$, $n = 16$: $k = 7$, as in the overall equation (acetyl-CoA + 7 malonyl-CoA + 14 NADPH → palmitate + 7 CO₂ + ...).[^lehninger] Conversely, β-oxidation of a saturated acyl-CoA with an even number $n$ of carbons takes $n/2 - 1$ thiolysis steps and yields $n/2$ acetyl-CoA.

**Coupled free energies.** Writing the decarboxylative condensation as condensation + decarboxylation (Hess's law),

$$\Delta G^{\circ\prime}_{\text{KS}} = \Delta G^{\circ\prime}_{\text{condensation}} + \Delta G^{\circ\prime}_{\text{decarboxylation}},$$

a positive first term is outweighed by a negative second term ([[Gibbs Free Energy]]).

> [!tip] In plain words
> Free energies of successive steps add up. With invented numbers, a climb of $+10$ kJ/mol followed by a drop of $-30$ gives $-20$ in all: losing the carbon dioxide pays for making the new bond.

**Reaction center.** A Claisen condensation is three edits on the mapped molecular graph: the bond from the acyl carbon to its leaving group broken, a C–C bond formed to the α-carbon, and an H moved from the α-carbon to the leaving group ([[Nucleophilic Addition#Mathematical representation]]).

## Computational representation

The reaction center of the fatty acid synthase condensation computed from mapped bond lists (atom numbers act as atom maps, as in [[Aldol Reaction#Computational representation]]), then the bookkeeping of a whole fatty acid. Cysteine and ACP are reduced to their sulfur and one carbon.

```python
import re

VALENCE = {"C": 4, "O": 2, "S": 2}


def graph(spec: str):
    el, bonds = {}, {}
    for e1, i, b, e2, j in re.findall(r"([A-Z])(\d+)([-=])([A-Z])(\d+)", spec):
        el[i], el[j] = e1, e2
        bonds[frozenset((i, j))] = 1 if b == "-" else 2
    h = {a: VALENCE[el[a]] - sum(o for p, o in bonds.items() if a in p) for a in el}
    return el, bonds, h


def edits(before: str, after: str):
    """Bond-order changes and hydrogen moves; atom numbers act as atom maps."""
    (el, b0, h0), (_, b1, h1) = graph(before), graph(after)
    bond_edits = [f"{'-'.join(el[x] + x for x in sorted(p, key=int))}: {b0.get(p, 0)}->{b1.get(p, 0)}"
                  for p in set(b0) | set(b1) if b0.get(p, 0) != b1.get(p, 0)]
    h_moves = {el[a] + a: f"{h0[a]}->{h1[a]}" for a in el if h0[a] != h1[a]}
    return sorted(bond_edits), h_moves


# Decarboxylative Claisen of fatty acid synthase (beta-ketoacyl synthase step):
# acetyl-S-Cys(KS)  C1 C2 O3 S4 C5   +   malonyl-S-ACP  O6 C7 O8 C9 C10 O11 S12 C13
before = "C1-C2 C2=O3 C2-S4 S4-C5  O6=C7 C7-O8 C7-C9 C9-C10 C10=O11 C10-S12 S12-C13"
after = "C1-C2 C2=O3 C2-C9 C9-C10 C10=O11 C10-S12 S12-C13  O6=C7 C7=O8  S4-C5"
print(edits(before, after))


def synthesis(target: int, primer: int = 2):
    """Chain lengths of the beta-ketoacyl intermediates and totals for one fatty acid."""
    cycles = (target - primer) // 2
    keto = [primer + 2 * k for k in range(1, cycles + 1)]
    return keto, {"malonyl-CoA": cycles, "CO2": cycles, "NADPH": 2 * cycles}


keto, totals = synthesis(16)
print("3-ketoacyl-ACP lengths:", keto)
print("palmitate (C16):", totals)
print("beta-oxidation of C16: thiolase steps", 16 // 2 - 1, "acetyl-CoA", 16 // 2)
```

```text
(['C2-C9: 0->1', 'C2-S4: 1->0', 'C7-C9: 1->0', 'C7-O8: 1->2'], {'S4': '0->1', 'O8': '1->0'})
3-ketoacyl-ACP lengths: [4, 6, 8, 10, 12, 14, 16]
palmitate (C16): {'malonyl-CoA': 7, 'CO2': 7, 'NADPH': 14}
beta-oxidation of C16: thiolase steps 7 acetyl-CoA 8
```

Four bonds change: the C–S bond to the cysteine and the C–COO bond of malonyl break, the new C–C bond forms, and the carboxyl C–O becomes the second C=O of CO₂. Remove the last two edits and you have a plain Claisen; they are the decarboxylation that drives it. The malonyl CH₂ (atom 9) keeps its two hydrogens: its new bond replaces the bond to CO₂. In reaction SMILES the thiolase condensation reads `[CH3:1][C:2](=[O:3])[S:4][CH3:5].[CH3:6][C:7](=[O:8])[S:9][CH3:10]>>[CH3:1][C:2](=[O:3])[CH2:6][C:7](=[O:8])[S:9][CH3:10].[SH:4][CH3:5]`, with methyl thioesters standing for acetyl-CoA ([[Nucleophilic Addition#Computational representation]]).

## Worked example

> [!example] The last step of a β-oxidation turn
> Substrate: 3-ketohexanoyl-CoA, CH₃–CH₂–CH₂–CO–CH₂–CO–S–CoA (C1 is the thioester carbon, C3 the ketone).
> 1. **Find the β-keto thioester.** C1=O (thioester), C2 (α, doubly activated), C3=O (β-ketone): the product pattern of a Claisen condensation.
> 2. **Retro-Claisen.** The thiolate of thiolase's cysteine adds to the C3 ketone; the tetrahedral intermediate expels C2 with its electrons, as the enolate of acetyl-CoA (stabilized by the C1 thioester), which takes up a proton.[^lehninger]
> 3. **Products.** Acetyl-CoA (C1–C2) and butyryl-S-enzyme (C3–C6 on the cysteine); CoA–SH then attacks that thioester (an acyl substitution) to release butyryl-CoA, two carbons shorter than the substrate.
> 4. **Reverse direction.** Read backwards, steps 3 → 1 are a Claisen condensation between an acyl thioester on the cysteine and the enolate of acetyl-CoA, which is how thiolase makes acetoacetyl-CoA from two acetyl-CoA.[^lehninger]

## Common misconceptions

> [!warning] "Claisen and aldol are the same reaction"
> They share the enolate nucleophile but not the outcome. The aldol acceptor keeps the nucleophile and becomes an alcohol; the Claisen acceptor loses its OR or SR and stays at the carbonyl oxidation level, so the product is a β-keto, not a β-hydroxy, compound.[^os23]

> [!warning] "Fatty acid synthesis adds acetyl units"
> Each cycle adds two carbons that come from malonyl-CoA, a three-carbon unit that loses CO₂ in the condensation; acetyl-CoA only supplies the first two carbons (the primer) and, through acetyl-CoA carboxylase, the carbons of malonyl.[^lehninger]

> [!warning] "Thiolysis is a hydrolysis"
> In thiolysis the nucleophile is the thiol of CoA, not water, and the product is a new thioester (acyl-CoA) that keeps its activation for the next turn of β-oxidation.[^lehninger] A hydrolysis would waste that energy as a carboxylate.

## Exercises

> [!question] Exercise 1 (L2)
> Give the Claisen product of ethyl propanoate, CH₃CH₂–CO–OEt, with sodium ethoxide, and explain why one full equivalent of base is needed.

> [!success]- Solution
> The enolate forms at C2 (CH₃–CH⁻–CO–OEt) and attacks the carbonyl of a second molecule; ethoxide leaves. Product: ethyl 2-methyl-3-oxopentanoate, CH₃CH₂–CO–CH(CH₃)–CO–OEt, + ethanol. Its remaining C2–H, between two carbonyls, is far more acidic than the starting ester; ethoxide removes it, which drives the equilibria forward and consumes the base.[^os23][^os225]

> [!question] Exercise 2 (L2)
> Classify each C–C bond-forming step as aldol-type (enolate + aldehyde or ketone) or Claisen-type (enolate + ester or thioester, with a leaving group): (a) aldolase in gluconeogenesis; (b) thiolase in ketone body synthesis; (c) β-ketoacyl-ACP synthase; (d) citrate synthase; (e) HMG-CoA synthase, which adds the enolate of acetyl-CoA to the ketone of acetoacetyl-CoA.

> [!success]- Solution
> (a) Aldol (DHAP enamine + G3P aldehyde). (b) Claisen (enolate of acetyl-CoA + acetyl thioester on Cys; Cys leaves). (c) Claisen, decarboxylative (malonyl carbanion + acyl thioester on Cys). (d) Aldol-type addition of a thioester enolate to a ketone, then thioester hydrolysis. (e) Aldol-type, like citrate synthase: the acetyl-CoA enolate adds to a ketone, giving a β-hydroxy product (HMG-CoA).[^lehninger]

> [!question] Exercise 3 (L2)
> How many thiolysis steps, and how many acetyl-CoA, does the complete β-oxidation of palmitoyl-CoA (C16) take and give? Why not eight thiolysis steps?

> [!success]- Solution
> $16/2 - 1 = 7$ thiolysis steps, $16/2 = 8$ acetyl-CoA. The last thiolysis cuts a C4 (acetoacetyl-CoA) into two acetyl-CoA at once, so it produces two.

> [!question] Exercise 4 (L3, Python)
> Use `synthesis` to compute the intermediates and totals (a) for stearate (C18), if fatty acid synthase ran one more cycle, and (b) for a C17 chain from a propionyl (C3) primer. In cells, which enzymes make chains longer than C16?

> [!success]- Solution
> ```python
> print(synthesis(18))
> print(synthesis(17, primer=3))
> ```
> Output: `([4, 6, 8, 10, 12, 14, 16, 18], {'malonyl-CoA': 8, 'CO2': 8, 'NADPH': 16})` and `([5, 7, 9, 11, 13, 15, 17], {'malonyl-CoA': 7, 'CO2': 7, 'NADPH': 14})`. An odd primer gives an odd chain with the same two-carbon steps. In cells, fatty acid synthase stops at palmitate, and separate elongation systems lengthen it further.[^lehninger]

> [!question] Exercise 5 (L3, Python)
> Compute with `edits` the reaction center of the thiolase condensation 2 acetyl-CoA → acetoacetyl-CoA + CoA–SH, with methyl thioesters for acetyl-CoA: `C1-C2 C2=O3 C2-S4 S4-C5  C6-C7 C7=O8 C7-S9 S9-C10` → `C1-C2 C2=O3 C2-C6 C6-C7 C7=O8 C7-S9 S9-C10  S4-C5`. Compare with the fatty acid synthase step.

> [!success]- Solution
> ```python
> two_acetyl = "C1-C2 C2=O3 C2-S4 S4-C5  C6-C7 C7=O8 C7-S9 S9-C10"
> acetoacetyl = "C1-C2 C2=O3 C2-C6 C6-C7 C7=O8 C7-S9 S9-C10  S4-C5"
> print(edits(two_acetyl, acetoacetyl))
> ```
> Output: `(['C2-C6: 0->1', 'C2-S4: 1->0'], {'S4': '0->1', 'C6': '3->2'})`. Two bond edits and one hydrogen moved from the α-carbon (C6) to the leaving sulfur: the three edits of a plain Claisen. The fatty acid synthase step has two more bond edits (C–CO₂ broken, CO₂ formed) and takes its hydrogen from the carboxyl instead of the α-carbon.

> [!question] Exercise 6 (L3)
> A bacterium lacks acetyl-CoA carboxylase but has thiolase and the reducing enzymes of β-oxidation. Could it make palmitate by running β-oxidation backwards? Argue from the chemistry.

> [!success]- Solution
> The condensation of two acetyl thioesters is unfavourable, and β-oxidation is driven in the degradative direction; running every step backwards would mean making acetoacetyl-CoA and longer β-ketoacyl-CoAs against their equilibria, with nothing to pull them.[^lehninger] Malonyl solves this: the ATP spent to make it is recovered as the free energy of decarboxylation, which makes each condensation favourable. Without it, the cell would need another coupling (for instance, a strongly favourable step right after the condensation), not just reversed enzymes.

## Mastery checklist

- [ ] 1 Recognized: I can identify a β-keto ester or thioester and the two partners of the Claisen condensation that made it.
- [ ] 2 Understood: I can draw the mechanism, explain the role of the full equivalent of base, and tell a Claisen from an aldol.
- [ ] 3 Practiced: I can compute the reaction center of a Claisen and the carbon, CO₂ and NADPH bookkeeping of a fatty acid.
- [ ] 4 Applied: I can annotate thiolase, β-ketoacyl synthase and citrate synthase steps in a pathway database and check their EC numbers against the current list.
- [ ] 5 Explained: I can explain why fatty acid synthesis uses malonyl, why C–C cleavage needs a β-carbonyl, and the stereospecificity of citrate synthase.

## References

[^os23]: [[Organic Chemistry (OpenStax)]], ch. 23 "Carbonyl Condensation Reactions" (Claisen condensation of esters to β-keto esters, the stoichiometric base and the final deprotonation, comparison with the aldol reaction).
[^os225]: [[Organic Chemistry (OpenStax)]], sec. 22.5 "Acidity of Alpha Hydrogen Atoms: Enolate Ion Formation" (Table 22.1: ester 25, 1,3-diketone 9).
[^os2313]: [[Organic Chemistry (OpenStax)]], sec. 23.13 "Some Biological Carbonyl Condensation Reactions" (fatty acid biosynthesis: mixed Claisen condensation of an acyl thioester with malonyl ACP).
[^lehninger]: [[Lehninger Principles of Biochemistry (Nelson)]], 8th ed. (2021).
[^explorenz]: [[ExplorEnz]], entries EC 2.3.3.1 "citrate (Si)-synthase" (created 1961 as EC 4.1.3.7, transferred 2002; the usual citrate synthase of animals and plants; stereospecificity opposite to that of EC 2.3.3.3, citrate (Re)-synthase, found in some anaerobes).
