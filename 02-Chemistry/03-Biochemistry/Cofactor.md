---
aliases:
  - Cofactors
  - Coenzyme
  - Prosthetic Group
  - Holoenzyme
  - Apoenzyme
  - Activated Carrier
  - Cofacteur
tags:
  - type/concept
  - domain/chemistry
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Enzyme]]"
  - "[[Metabolism]]"
  - "[[ATP]]"
  - "[[Redox Reaction]]"
  - "[[Coordination Complex]]"
related:
  - "[[Enzyme Catalysis]]"
  - "[[Reduction Potential]]"
  - "[[Glycolysis]]"
  - "[[Citric Acid Cycle]]"
  - "[[Oxidative Phosphorylation]]"
  - "[[Fatty Acid Metabolism]]"
  - "[[Amino Acid Metabolism]]"
  - "[[Protein Domain]]"
  - "[[PDB Format]]"
projects: []
sources:
  - "[[Biochemistry (Berg)]]"
  - "[[Lehninger Principles of Biochemistry (Nelson)]]"
  - "[[Biology 2e (OpenStax)]]"
  - "[[UniProt]]"
  - "[[Worldwide Protein Data Bank]]"
---

# Cofactor

> [!abstract]
> Many enzymes cannot work with amino acids alone: they borrow a metal ion or a small organic helper, the coenzyme, that carries electrons or a chemical group from one reaction to the next, and most coenzymes are built from vitamins.

## Definition

A **cofactor** is a non-protein component that an enzyme needs for activity.[^berg][^os6] Cofactors are of two kinds: **metal ions** and small organic molecules called **coenzymes**, often derived from vitamins.[^berg] A coenzyme bound tightly (sometimes covalently) is a **prosthetic group**; one that binds and leaves like a substrate is a **cosubstrate**.[^berg] An enzyme without its cofactor is an **apoenzyme**; with it, the active **holoenzyme**.[^berg]

## Why it matters

- **Annotation.** Curated UniProt entries record the cofactors an enzyme requires,[^uniprot] and cofactors bound in a crystal structure are stored as `HETATM` records (groups other than standard residues) in a [[PDB Format]] file.[^wwpdb] Function prediction, docking and structure analysis must keep them.
- **Fold and sequence signatures.** The NAD⁺-binding domains of many dehydrogenases share one fold, the Rossmann fold,[^berg] so a cofactor-binding [[Protein Domain]] found in a new sequence already suggests a chemistry, often before the substrate is known.
- **Medicine.** Vitamin deficiencies are cofactor deficiencies: thiamine deficiency (beriberi) cripples the enzymes that oxidize pyruvate and α-ketoglutarate.[^berg]

## Core (L2)

### Coenzymes: carriers of electrons and groups

Each coenzyme carries one kind of electrons or group, which is why a handful of them serve hundreds of reactions.[^berg][^lehninger]

| Coenzyme | Carries | Vitamin precursor | Example enzyme |
|---|---|---|---|
| NAD⁺ (and NADP⁺) | hydride ion H⁻ (2 e⁻ + H⁺) | niacin | lactate dehydrogenase |
| FAD (and FMN) | electrons, 1 or 2, as hydrogen atoms | riboflavin (B2) | succinate dehydrogenase |
| Coenzyme A | acyl groups, as thioesters | pantothenate (B5) | citrate synthase (acetyl-CoA) |
| Pyridoxal phosphate (PLP) | groups to and from amino acids (amino groups) | pyridoxine (B6) | aminotransferases |
| Thiamine pyrophosphate (TPP) | activated aldehydes (two-carbon units) | thiamine (B1) | pyruvate dehydrogenase (E1) |
| Biotin | CO₂ (as a carboxyl group) | biotin (B7) | pyruvate carboxylase |
| Lipoamide | acyl groups and electrons | not a vitamin | pyruvate dehydrogenase (E2) |
| Tetrahydrofolate | one-carbon units | folate | thymidylate synthase |

How each works, in one line per coenzyme:[^berg]

- **NAD⁺** accepts a hydride ion on its nicotinamide ring; NADH donates it back. It is a cosubstrate shuttling between dehydrogenases. NADPH carries the same electrons for biosynthesis; its extra phosphate keeps the two pools apart ([[Metabolism]]).
- **FAD** can take one electron at a time as well as two, which lets flavoproteins connect two-electron substrates with one-electron carriers. It is usually a prosthetic group; in succinate dehydrogenase it is covalently attached.
- **Coenzyme A** forms thioesters with acyl groups; their high free energy of hydrolysis makes acetyl-CoA an activated two-carbon unit ([[Citric Acid Cycle]], [[Fatty Acid Metabolism]]).
- **PLP** forms a Schiff base with the amino group of an amino acid and acts as an electron sink, enabling transamination, decarboxylation and racemization ([[Amino Acid Metabolism]]).
- **TPP** has a thiazolium ring that, deprotonated, attacks carbonyl groups: it decarboxylates α-keto acids such as pyruvate and moves two-carbon units in transketolase ([[Pentose Phosphate Pathway]]).
- **Biotin** is attached to a lysine of its enzyme; it is carboxylated at the expense of ATP and hands the carboxyl group to the substrate (pyruvate → oxaloacetate; acetyl-CoA → malonyl-CoA).

```mermaid
flowchart LR
  subgraph cosub["NAD+ as cosubstrate: leaves the enzyme"]
    D1["glyceraldehyde-3-phosphate<br/>dehydrogenase"] -->|"NADH"| D2["lactate dehydrogenase"]
    D2 -->|"NAD+"| D1
  end
  subgraph prost["FAD as prosthetic group: stays bound"]
    F1["enzyme-FAD"] -->|"substrate gives 2 e-"| F2["enzyme-FADH2"]
    F2 -->|"acceptor takes 2 e-"| F1
  end
```

A cosubstrate must be regenerated by **another** enzyme (in anaerobic [[Glycolysis]], lactate dehydrogenase reoxidizes the NADH made earlier); a prosthetic group is regenerated **within** the same enzyme's cycle.

### Metal ions

Metal ions act as Lewis acids, hold the substrate in place, or transfer electrons ([[Coordination Complex]], [[Enzyme Catalysis]]).[^berg][^lehninger]

| Metal | Role | Example |
|---|---|---|
| Mg²⁺ | binds the phosphates of ATP: the true substrate of kinases is Mg²⁺-ATP | hexokinase |
| Zn²⁺ | Lewis acid that lowers the pKa of a bound water | carbonic anhydrase |
| Fe (heme, Fe-S clusters) | one-electron transfer, O₂ binding | cytochromes, aconitase |
| Mn²⁺, Ni²⁺, Mo | redox and hydrolysis chemistry | superoxide dismutase (Mn²⁺), urease (Ni²⁺), nitrate reductase (Mo) |

### Vitamins as cofactor precursors

The water-soluble B vitamins are precursors of coenzymes, which is why tiny amounts suffice: the coenzyme is recycled, not consumed.[^berg][^os6] Deficiency diseases follow the chemistry: beriberi (thiamine), pellagra (niacin).[^berg] The fat-soluble vitamins A, D, E and K are mostly not coenzymes; they act in vision, calcium metabolism, antioxidant defense and blood clotting.[^berg]

## Advanced (L3)

- **Tuning by the protein.** The same flavin has different reduction potentials in different flavoproteins, because the protein environment stabilizes one redox state over another ([[Reduction Potential]]). Cofactor chemistry is the coenzyme's; selectivity and tuning are the protein's ([[Enzyme Catalysis]]).[^lehninger]

## Mathematical representation

A cofactor pool is a **conserved moiety**: reactions interconvert NAD⁺ and NADH without making or destroying the nucleotide, so $[\mathrm{NAD^+}] + [\mathrm{NADH}] = N_T$ is constant on metabolic time scales ([[Metabolism]]). If NADH is produced at flux $J$, each molecule is reduced and reoxidized $\nu = J/N_T$ times per unit time: a catalytic amount of cofactor supports a large flux only through fast cycling, and a shortage of the pool (vitamin deficiency) limits flux even when enzymes are abundant (Exercise 3).

## Computational representation

Cofactor requirements are a bipartite map enzymes → coenzymes → vitamins. Inverting it answers "which steps fail if a vitamin is missing?". The mapping below follows the table and the worked example.

```python
COENZYMES = {  # coenzyme: (group or electrons carried, vitamin precursor)
    "NAD+":  ("hydride ion (2 e- + H+)", "niacin"),
    "NADP+": ("hydride ion (2 e- + H+)", "niacin"),
    "FAD":   ("electrons (as H atoms, 1 or 2)", "riboflavin (B2)"),
    "CoA":   ("acyl groups (thioester)", "pantothenate (B5)"),
    "PLP":   ("groups to and from amino acids", "pyridoxine (B6)"),
    "TPP":   ("activated aldehydes", "thiamine (B1)"),
    "biotin": ("CO2 (carboxyl)", "biotin (B7)"),
    "lipoamide": ("acyl groups and electrons", None),
}
ENZYMES = {  # enzyme: coenzymes it needs (sources in the note)
    "pyruvate dehydrogenase complex": ["TPP", "lipoamide", "CoA", "FAD", "NAD+"],
    "alpha-ketoglutarate dehydrogenase complex": ["TPP", "lipoamide", "CoA", "FAD", "NAD+"],
    "pyruvate carboxylase": ["biotin"],
    "aspartate aminotransferase": ["PLP"],
    "lactate dehydrogenase": ["NAD+"],
}

def vitamins_needed(enzymes):
    """Map each vitamin to the enzymes that depend on it."""
    need = {}
    for enz in enzymes:
        for co in ENZYMES[enz]:
            vit = COENZYMES[co][1]
            if vit:
                need.setdefault(vit, []).append(enz)
    return need

for vit, enz in sorted(vitamins_needed(ENZYMES).items()):
    print(f"{vit:18} -> {', '.join(enz)}")
```

```text
biotin (B7)        -> pyruvate carboxylase
niacin             -> pyruvate dehydrogenase complex, alpha-ketoglutarate dehydrogenase complex, lactate dehydrogenase
pantothenate (B5)  -> pyruvate dehydrogenase complex, alpha-ketoglutarate dehydrogenase complex
pyridoxine (B6)    -> aspartate aminotransferase
riboflavin (B2)    -> pyruvate dehydrogenase complex, alpha-ketoglutarate dehydrogenase complex
thiamine (B1)      -> pyruvate dehydrogenase complex, alpha-ketoglutarate dehydrogenase complex
```

## Worked example

> [!example] Five coenzymes for one reaction: pyruvate dehydrogenase
> The pyruvate dehydrogenase complex turns pyruvate + CoA + NAD⁺ into acetyl-CoA + CO₂ + NADH.[^berg] Follow the carriers:
> 1. **E1** uses **TPP** to decarboxylate pyruvate; the remaining two-carbon unit stays on TPP as an activated aldehyde (hydroxyethyl group).
> 2. **E2** moves it onto **lipoamide**, oxidizing it to an acetyl group, then to **CoA**: acetyl-CoA leaves. Lipoamide is left reduced.
> 3. **E3** reoxidizes lipoamide with its **FAD**, and FADH₂ passes the electrons to **NAD⁺**, which leaves as NADH.
>
> Vitamins involved: thiamine, pantothenate, riboflavin, niacin. TPP, lipoamide and FAD are prosthetic groups regenerated within the complex; CoA and NAD⁺ are cosubstrates. This is why thiamine deficiency blocks the entry of glucose carbon into the [[Citric Acid Cycle]], and why the nervous system, which relies on glucose as its fuel, is especially affected.[^berg]

## Common misconceptions

> [!warning] "Coenzyme and cofactor are synonyms"
> Cofactor is the general term; coenzymes are the organic cofactors, metal ions are the others.[^berg]

> [!warning] "NAD⁺ is part of the enzyme"
> In most dehydrogenases NAD⁺ is a cosubstrate: it binds, is reduced, and leaves; another enzyme must reoxidize it. FAD, by contrast, usually stays bound.[^berg]

## Exercises

> [!question] Exercise 1 (L2)
> Name the coenzyme needed in each reaction: (a) glutamate + oxaloacetate ⇌ α-ketoglutarate + aspartate; (b) acetyl-CoA + HCO₃⁻ + ATP → malonyl-CoA + ADP + Pi; (c) lactate + NAD⁺ → pyruvate + NADH + H⁺ (besides NAD⁺, is another coenzyme needed?); (d) succinate → fumarate.

> [!success]- Solution
> (a) PLP: an amino group moves between amino acids (transamination). (b) Biotin: an ATP-dependent carboxylation. (c) None: NAD⁺ itself is the coenzyme (a cosubstrate). (d) FAD: two hydrogens are removed from a C-C bond (succinate dehydrogenase, covalent FAD).[^berg]

> [!question] Exercise 2 (L3, Python)
> Extend `ENZYMES` with transketolase (TPP) and glycogen phosphorylase (PLP), then list the enzymes affected by thiamine deficiency. Which pathways do they belong to?

> [!success]- Solution
> ```python
> ENZYMES["transketolase"] = ["TPP"]
> ENZYMES["glycogen phosphorylase"] = ["PLP"]
> print(vitamins_needed(ENZYMES)["thiamine (B1)"])
> ```
> ```text
> ['pyruvate dehydrogenase complex', 'alpha-ketoglutarate dehydrogenase complex', 'transketolase']
> ```
> Entry into and turning of the [[Citric Acid Cycle]], plus the non-oxidative [[Pentose Phosphate Pathway]]. Glycogen phosphorylase uses PLP, a reminder that PLP is not limited to amino acid chemistry.[^berg]

> [!question] Exercise 3 (L3)
> A cell keeps 0.5 mM total NAD(H) (invented) and its glycolysis produces NADH at 1 mM/s. If NADH reoxidation stops, how long until glycolysis halts, and what does this imply for a model that tracks only carbon?

> [!success]- Solution
> The whole pool is reduced in about $0.5/1 = 0.5$ s, after which glyceraldehyde-3-phosphate dehydrogenase has no NAD⁺ and the flux stops. A carbon-only model would let glycolysis run forever: cofactor pools must be balanced as conserved moieties ([[Glycolysis]], [[Metabolism]]).

## Mastery checklist

- [ ] 1 Recognized: I can define cofactor, coenzyme, prosthetic group, apoenzyme and holoenzyme.
- [ ] 2 Understood: I can state what NAD⁺, FAD, CoA, PLP, TPP and biotin each carry, their vitamin precursors, and the roles of Mg²⁺, Zn²⁺ and Fe.
- [ ] 3 Practiced: I can name the coenzyme of a reaction from its chemistry and query an enzyme-cofactor-vitamin map in code.
- [ ] 4 Applied: I read the cofactor annotations of real enzymes in UniProt and found the bound cofactor in a PDB entry.
- [ ] 5 Explained: I can teach why cosubstrates and prosthetic groups are regenerated differently, why vitamins are needed in small amounts, and how cofactor pools constrain metabolic models.

## References

[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of enzymes (cofactors: metals and coenzymes, prosthetic groups, apoenzyme and holoenzyme, enzyme-cofactor table), of metabolism basic concepts (activated carriers and the groups they carry, vitamins as coenzyme precursors, water-soluble and fat-soluble vitamins, deficiency diseases), of glycolysis (NAD⁺-binding domains of dehydrogenases, the Rossmann fold), of the citric acid cycle (the pyruvate dehydrogenase complex and its five coenzymes, aconitase as an iron-sulfur protein, covalent FAD of succinate dehydrogenase, beriberi), of oxidative phosphorylation (heme of cytochromes), of the pentose phosphate pathway (TPP in transketolase), and of catalytic strategies (metal-ion catalysis, carbonic anhydrase Zn²⁺, Mg²⁺-ATP).
[^lehninger]: [[Lehninger Principles of Biochemistry (Nelson)]], 8th ed. (2021), treatment of enzymes (cofactors and coenzymes; metal ions) and of biological oxidation-reduction reactions (nicotinamide and flavin nucleotides, flavoproteins) (chapter numbers not verified).
[^os6]: [[Biology 2e (OpenStax)]], ch. 6 "Metabolism" (cofactors and coenzymes; vitamins as coenzymes).
[^uniprot]: [[UniProt]], curated (Swiss-Prot) entries and their function annotations.
[^wwpdb]: [[Worldwide Protein Data Bank]], PDB format guide version 3.3, coordinate section: `HETATM` records for groups other than standard residues, such as ligands.
