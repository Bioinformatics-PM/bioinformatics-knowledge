---
aliases:
  - Antibacterial Drug
  - Antibiotic Class
  - Antibiotique
tags:
  - type/concept
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Bacteria]]"
  - "[[Ribosome]]"
  - "[[Transcription]]"
  - "[[DNA Replication]]"
  - "[[Microbial Metabolism]]"
related:
  - "[[Antimicrobial Resistance]]"
  - "[[Pathogen]]"
  - "[[Plasmid]]"
  - "[[Horizontal Gene Transfer]]"
  - "[[Translation]]"
  - "[[Bacterial Growth]]"
  - "[[Drug Discovery]]"
  - "[[Microbiome]]"
  - "[[Functional Annotation]]"
projects: []
sources:
  - "[[Microbiology (OpenStax)]]"
  - "[[Kohanski 2010 - How Antibiotics Kill Bacteria]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Biochemistry (Berg)]]"
---

# Antibiotic

> [!abstract]
> An antibiotic works because bacteria build things human cells do not: a peptidoglycan wall, a 70S ribosome, their own folate, their own topoisomerases. Each major class is named by the structure it attacks.

## Definition

An **antibiotic** is a substance that kills bacteria or inhibits their growth, originally one produced by a microorganism, now including semisynthetic and fully synthetic antibacterial drugs. Its usefulness rests on **selective toxicity**: the drug must damage the microbe much more than the host, which is possible when the target is absent from human cells (peptidoglycan, the folate synthesis pathway) or different enough to be bound preferentially (the 70S ribosome, bacterial topoisomerases, bacterial RNA polymerase).[^m14][^m143]

## Why it matters

- **Resistance analysis starts from the target.** Detecting resistance genes in a genome ([[Antimicrobial Resistance]], [[Functional Annotation]]) is interpretable only if you know which class each gene protects against and what it does to the target.
- **Class and mechanism predict cross-resistance.** A mutation in the 50S subunit affects all drugs binding there; an enzyme that cleaves the β-lactam ring affects none of them. Class structure is the backbone of resistance databases.
- **The target set explains intrinsic resistance.** A bacterium without peptidoglycan cannot be hit by a wall-synthesis inhibitor, whatever its resistance genes: species-level susceptibility patterns follow from cell biology ([[Bacteria]]).
- **It is the clearest example of a drug target in the curriculum.** Structure, mechanism and pharmacodynamics meet here ([[Drug Discovery]], [[Ribosome]]).

## Core (L2)

### Each class, its target

![[antibiotic-targets-bacterial-cell.svg]]

OpenStax groups antibacterial drugs by the process they inhibit:[^m143]

| Process inhibited | Molecular target | Classes |
|---|---|---|
| Cell wall biosynthesis | penicillin-binding proteins, peptidoglycan precursors | β-lactams (penicillins, cephalosporins, monobactams, carbapenems), glycopeptides, bacitracin |
| Protein synthesis | 30S ribosomal subunit | aminoglycosides, tetracyclines |
| Protein synthesis | 50S ribosomal subunit | macrolides, lincosamides, chloramphenicol, oxazolidinones |
| Membrane integrity | lipopolysaccharide, inner and outer membranes | polymyxin B, colistin, daptomycin |
| Nucleic acid synthesis | bacterial RNA polymerase | rifamycins |
| Nucleic acid synthesis | DNA gyrase and topoisomerase IV | fluoroquinolones |
| Metabolism (antimetabolites) | folic acid synthesis enzymes | sulfonamides, trimethoprim |
| Metabolism (antimetabolites) | mycolic acid synthesis | isoniazid (mycobacteria) |

Two mechanisms are worth stating precisely, because the rest of the curriculum touches them:

- **Wall synthesis.** β-lactams bind penicillin-binding proteins, the enzymes that cross-link peptidoglycan; the wall weakens and the cell becomes prone to osmotic lysis.[^m143] Chemically, penicillin acylates a serine in the active site of the bacterial transpeptidase, an irreversible covalent inhibition.[^berg]
- **Translation.** Bacterial and eukaryotic ribosomes differ, and the drugs exploit the difference: tetracycline prevents aminoacyl-tRNA binding to the A site, chloramphenicol blocks the peptidyl transferase reaction, while cycloheximide blocks eukaryotic ribosomes instead ([[Translation#Advanced (L3)]]).[^alberts]

### Selective toxicity, concretely

Human cells have no peptidoglycan, no bacterial-type folate synthesis pathway (they take up folate from the diet), no 70S cytosolic ribosome and no bacterial gyrase. That is why a list of targets is also a list of reasons the drug spares the patient, and why the exceptions matter: mitochondrial ribosomes resemble bacterial ones, which contributes to the toxicity of some protein synthesis inhibitors ([[Ribosome]]).[^alberts]

### Killing versus stopping

Drugs are described as **bactericidal** (they kill) or **bacteriostatic** (they stop growth, leaving clearance to the immune system). The distinction is not purely a property of the molecule: it depends on concentration, species and growth state, and the mechanism of killing involves cellular responses beyond the inhibited target itself.[^kohanski]

## Advanced (L3)

- **Quinolones turn an enzyme into a weapon.** They trap topoisomerases on DNA as stable drug-enzyme-DNA complexes, which introduce DNA breaks and arrest replication forks; the primary target is topoisomerase IV in Gram-positive bacteria and DNA gyrase in Gram-negative bacteria such as *E. coli*.[^kohanski] A single target change can therefore raise resistance in one group and not the other ([[Antimicrobial Resistance]]).
- **One target, several routes to failure.** Resistance appears by modifying the target (ribosomal methylation, gyrase mutations), destroying the drug (β-lactamases), pumping it out (efflux) or bypassing the step (alternative enzyme). Which route is available depends on the target, so mechanism predicts the resistance genes worth searching for ([[Antimicrobial Resistance]]).
- **Reaching the target is half the problem.** The Gram-negative outer membrane excludes many compounds, so a drug can be potent in vitro against a purified target and useless against an intact cell. Intrinsic resistance of whole species often reduces to permeability and efflux rather than to the target itself ([[Bacteria]]).
- **Pharmacodynamics decides dosing.** The relevant quantity is not "does it bind" but the net growth rate of the population at the concentration achieved in the patient: see the model below. Dose regimens differ between classes whose killing depends on peak concentration and those whose killing depends on time above the MIC.
- **Where new classes come from.** Most classes in the table were discovered from soil microorganisms producing them against competitors ([[Microbial Ecology]]); the difficulty of culturing their producers is one reason the discovery pipeline slowed ([[Microbial Ecology#Core (L2)]], [[Drug Discovery]]).

## Mathematical representation

A standard pharmacodynamic model writes the net growth rate of a bacterial population as growth minus drug-induced killing, with a Hill-shaped concentration response:

$$\psi(c) = \mu - k_{\max} \frac{c^{h}}{\mathrm{EC}_{50}^{h} + c^{h}},$$

where $\mu$ is the drug-free growth rate (per hour), $k_{\max}$ the maximal kill rate, $\mathrm{EC}_{50}$ the concentration at half-maximal effect, $h$ the Hill coefficient and $c$ the drug concentration. The population grows while $\psi > 0$ and declines while $\psi < 0$, so the **minimum inhibitory concentration** is the root of $\psi$:

$$\psi(\mathrm{MIC}) = 0 \iff \mathrm{MIC} = \mathrm{EC}_{50}\left(\frac{\mu}{k_{\max} - \mu}\right)^{1/h},$$

which exists only if $k_{\max} > \mu$: a drug whose maximal kill rate is below the growth rate has no MIC, and fast-growing populations are harder to suppress. Over a time $t$ the population size follows $N(t) = N_0 e^{\psi(c) t}$.

> [!tip] In plain words
> Growth minus killing. Without drug, only growth is left. As the concentration rises, killing climbs, reaches half its maximum at $\mathrm{EC}_{50}$, then levels off at $k_{\max}$: beyond that, more drug hardly kills any faster.
>
> The concentration at which killing exactly balances growth. If the drug can kill at twice the growth rate, the fraction is 1 and the MIC equals $\mathrm{EC}_{50}$. A higher maximal kill rate lowers the MIC; faster growth raises it.

Measured MICs are reported on a two-fold dilution grid ($0.125, 0.25, 0.5, 1, 2, \dots$ µg/mL), so an observed MIC is the smallest grid point above the true root, and a "four-fold increase" means two dilution steps. Resistance is quantified in these steps: $\log_2(\mathrm{MIC}_{\text{mutant}} / \mathrm{MIC}_{\text{wild type}})$.

## Computational representation

Two small computations: map each class to the cellular feature its target needs (which is what makes intrinsic resistance predictable), and turn the pharmacodynamic model into an MIC.

```python
import math

TARGETS = {
    "beta-lactams":       ("penicillin-binding proteins (cell wall)", "peptidoglycan"),
    "glycopeptides":      ("peptidoglycan synthesis", "peptidoglycan"),
    "aminoglycosides":    ("30S ribosomal subunit", "70S ribosome"),
    "tetracyclines":      ("30S ribosomal subunit", "70S ribosome"),
    "macrolides":         ("50S ribosomal subunit", "70S ribosome"),
    "chloramphenicol":    ("50S ribosomal subunit", "70S ribosome"),
    "polymyxins":         ("lipopolysaccharide and membranes", "outer membrane"),
    "rifamycins":         ("RNA polymerase", "bacterial RNA polymerase"),
    "fluoroquinolones":   ("DNA gyrase / topoisomerase IV", "bacterial type II topoisomerases"),
    "sulfonamides":       ("folic acid synthesis", "folate synthesis"),
    "isoniazid":          ("mycolic acid synthesis", "mycolic acid"),
}

CELLS = {  # simplified feature sets (illustrative)
    "Gram-negative rod": {"peptidoglycan", "outer membrane", "70S ribosome",
                          "bacterial RNA polymerase", "bacterial type II topoisomerases",
                          "folate synthesis"},
    "wall-less bacterium": {"70S ribosome", "bacterial RNA polymerase",
                            "bacterial type II topoisomerases", "folate synthesis"},
    "mycobacterium": {"peptidoglycan", "mycolic acid", "70S ribosome", "bacterial RNA polymerase",
                      "bacterial type II topoisomerases", "folate synthesis"},
    "human cell": set(),   # none of the bacterial targets above
}


def target_present(cell: str) -> list[str]:
    """Classes whose target exists in the cell (necessary, not sufficient, for activity)."""
    return [cls for cls, (_, feature) in TARGETS.items() if feature in CELLS[cell]]


for cell in CELLS:
    hits = target_present(cell)
    missing = sorted(set(TARGETS) - set(hits))
    detail = ", ".join(missing) if len(missing) <= 4 else f"all {len(missing)} classes"
    print(f"{cell}: {len(hits)}/{len(TARGETS)} classes have a target here; none for {detail}")


def net_rate(c: float, mu=1.0, kmax=3.0, ec50=2.0, h=2.0) -> float:
    """Growth rate minus drug-induced kill rate (per hour), Hill-shaped kill."""
    return mu - kmax * c**h / (ec50**h + c**h)


def model_mic(mu=1.0, kmax=3.0, ec50=2.0, h=2.0) -> float:
    return ec50 * (mu / (kmax - mu)) ** (1 / h)


c_star = model_mic()
print(round(c_star, 3), round(net_rate(c_star), 10) + 0.0)
dilutions = [0.125 * 2**k for k in range(10)]            # 0.125 ... 64 µg/mL
print(min(c for c in dilutions if net_rate(c) <= 0))     # MIC reported on the two-fold grid
```

```text
Gram-negative rod: 10/11 classes have a target here; none for isoniazid
wall-less bacterium: 7/11 classes have a target here; none for beta-lactams, glycopeptides, isoniazid, polymyxins
mycobacterium: 10/11 classes have a target here; none for polymyxins
human cell: 0/11 classes have a target here; none for all 11 classes
1.414 0.0
2.0
```

The human-cell row is selective toxicity restated as data: not one of the eleven targets exists there. The wall-less row is intrinsic resistance: no peptidoglycan means no β-lactam or glycopeptide activity, whatever the strain's genes.[^m143] The model MIC is 1.414 µg/mL but would be **reported** as 2 µg/mL, the first point of the dilution grid at or above it.

## Worked example

> [!example] Reading an MIC and a resistant mutant (invented data)
> A broth dilution series shows growth at 0.25, 0.5 and 1 µg/mL and no growth at 2, 4, 8 and 16 µg/mL. A mutant from the same experiment grows up to 8 and is inhibited at 16.
>
> 1. **MICs.** Wild type 2 µg/mL (first concentration without growth), mutant 16 µg/mL.
> 2. **Fold change.** $\log_2(16/2) = 3$: three doubling dilutions, an eight-fold increase. Resistance is reported in these steps because the assay only resolves factors of two.
> 3. **In the model.** With $\mu = 1$, $k_{\max} = 3$, $h = 2$, raising $\mathrm{EC}_{50}$ from 2 to 16 µg/mL moves the true MIC from 1.41 to 11.3 µg/mL, which the grid reports as 2 and 16: an unchanged $k_{\max}$ with a weaker binding is enough to explain the data, no change in killing capacity is needed.
> 4. **Growth consequences.** At $c = 4$ µg/mL, $\psi = -1.4$ per hour for the wild type: starting from $10^6$ cells, $10^6 e^{-1.4 \times 6} \approx 225$ cells after six hours. At the MIC exactly, $\psi = 0$ and the population is unchanged, which is why the MIC marks inhibition, not killing.
> 5. **What the number is not.** The MIC is measured in vitro, on a growing culture, at a fixed inoculum. It does not include drug penetration into tissue, protein binding or the immune system.

## Common misconceptions

> [!warning] "Antibiotics kill germs, so they work on viruses too"
> Every target in the table belongs to a bacterial cell: wall, ribosome, bacterial polymerases, bacterial metabolic pathways.[^m143] Viruses have none of them ([[Virus]]), so antibacterial drugs cannot act on a viral infection.

> [!warning] "A drug that binds the target in vitro will work on the cell"
> It must also reach the target. The Gram-negative outer membrane and efflux pumps exclude many compounds, which is why whole species are intrinsically resistant to drugs that inhibit their purified enzymes.

> [!warning] "Bactericidal is always better than bacteriostatic"
> The classification depends on concentration, species and growth state, and killing involves more than the inhibited target.[^kohanski] Clinical outcome depends on the site of infection and the host's immune system as much as on the label.

> [!warning] "Resistance means the bacterium destroys the antibiotic"
> That is one route among several: modifying the target, pumping the drug out and bypassing the inhibited step are equally common, and which is possible depends on the class ([[Antimicrobial Resistance]]).

## Exercises

> [!question] Exercise 1 (L2)
> For each target, say why hitting it spares human cells: peptidoglycan cross-linking, the 70S ribosome, folate synthesis, DNA gyrase.

> [!success]- Solution
> Human cells have no peptidoglycan, so no cross-linking enzymes to inhibit.[^m143] The cytosolic human ribosome is 80S and differs in structure from the bacterial 70S, so drugs can bind one and not the other, although mitochondrial ribosomes resemble the bacterial type and set a limit.[^alberts] Humans do not synthesize folate, they absorb it, so blocking the synthesis enzymes affects only the bacterium.[^m143] Human topoisomerases differ from bacterial gyrase and topoisomerase IV.[^kohanski]

> [!question] Exercise 2 (L2)
> A strain with no cell wall is tested against penicillin, erythromycin (a macrolide) and ciprofloxacin (a fluoroquinolone). Predict the outcomes and name the principle.

> [!success]- Solution
> Penicillin: no effect, the target structure does not exist (intrinsic resistance).[^m143] Erythromycin and ciprofloxacin: active in principle, since the 50S subunit and the type II topoisomerases are present. The principle is that a target must exist before a drug can act; a genome with no resistance gene can still be fully resistant to a class.

> [!question] Exercise 3 (L2)
> Classify each drug by process inhibited and molecular target: rifampicin, tetracycline, vancomycin (a glycopeptide), trimethoprim, colistin.

> [!success]- Solution
> Rifampicin: nucleic acid synthesis, bacterial RNA polymerase. Tetracycline: protein synthesis, 30S subunit (it prevents aminoacyl-tRNA binding to the A site).[^m143][^alberts] Vancomycin: cell wall biosynthesis, peptidoglycan synthesis.[^m143] Trimethoprim: antimetabolite, folic acid synthesis.[^m143] Colistin: membrane integrity, lipopolysaccharide and membranes.[^m143]

> [!question] Exercise 4 (L3, Python)
> Using `net_rate` above, compute the net growth rate and the population after 6 h starting from $10^6$ cells, at $c = 0$, at the MIC, and at $c = 4$ µg/mL. Interpret the three regimes.

> [!success]- Solution
> ```python
> for c in (0.0, model_mic(), 4.0):
>     r = net_rate(c)
>     print(round(c, 3), round(r, 3) + 0.0, f"{1e6 * math.exp(r * 6):.3g}")
> ```
> Output: `0.0 1.0 4.03e+08`, `1.414 0.0 1e+06`, `4.0 -1.4 225`. Without drug the population grows a hundredfold in six hours; at the MIC it is exactly stationary, which is what "inhibitory" means; above it the population declines exponentially. The MIC is a threshold on the net rate, not a measure of killing speed: that is $\psi(c)$ itself.

> [!question] Exercise 5 (L3)
> Two isolates have MICs of 2 and 16 µg/mL for the same drug. Give three distinct genetic mechanisms that could produce the difference, and say for each which part of the pharmacodynamic model it changes.

> [!success]- Solution
> (1) Target modification (a gyrase mutation, ribosomal methylation): the drug binds less well, so $\mathrm{EC}_{50}$ rises. (2) Enzymatic inactivation (a β-lactamase): the effective concentration at the target falls, equivalent to scaling $c$ down, which also shows as a higher apparent $\mathrm{EC}_{50}$. (3) Efflux or reduced permeability: same effect through transport. A fourth, bypass (an alternative enzyme insensitive to the drug), lowers $k_{\max}$ instead, since even saturating drug no longer blocks the pathway. Distinguishing them needs the genome, not the MIC ([[Antimicrobial Resistance]]).

> [!question] Exercise 6 (L3)
> You annotate a clinical assembly and find a gene annotated "ribosomal RNA methyltransferase". Which classes would you expect to be affected, which not, and what else would you check before reporting a resistance phenotype?

> [!success]- Solution
> Methylation of the rRNA at the drug binding site affects the classes that bind there, so a 50S-site methyltransferase is expected to affect macrolides, lincosamides and related 50S binders, and not β-lactams, quinolones, rifamycins or antimetabolites, whose targets are elsewhere.[^m143] Before reporting: check the identity to a characterized resistance determinant rather than to a generic methyltransferase family (housekeeping rRNA methyltransferases exist and are not resistance genes), check the subunit and site, check whether the gene sits on a mobile element, which affects its spread ([[Plasmid]], [[Horizontal Gene Transfer]]), and remember that gene presence is not expression: phenotypic confirmation by an MIC measurement is the standard ([[Antimicrobial Resistance]]).

## Mastery checklist

- [ ] 1 Recognized: I can name the main antibiotic classes and say that each inhibits a specific bacterial structure or pathway.
- [ ] 2 Understood: I can map each class to its target and explain selective toxicity for each target.
- [ ] 3 Practiced: I can compute an MIC from a pharmacodynamic model, read a dilution series and express resistance in doubling dilutions.
- [ ] 4 Applied: I interpreted resistance determinants found in a real genome in terms of class and target.
- [ ] 5 Explained: I can teach why intrinsic resistance follows from cell biology, why reaching the target matters as much as binding it, and what the bactericidal-bacteriostatic distinction does and does not mean.

## References

[^m14]: [[Microbiology (OpenStax)]], ch. 14 "Antimicrobial Drugs" (antimicrobial drugs and selective toxicity; drugs acting on cell wall synthesis).
[^m143]: [[Microbiology (OpenStax)]], section 14.3 "Mechanisms of Antibacterial Drugs" (cell wall synthesis inhibitors: β-lactams targeting penicillin-binding proteins, glycopeptides, bacitracin, and osmotic lysis; 30S binders: aminoglycosides, tetracyclines; 50S binders: macrolides, lincosamides, chloramphenicol, oxazolidinones; membrane disruptors: polymyxin B, colistin, daptomycin; nucleic acid synthesis: rifamycins for RNA, fluoroquinolones for DNA; antimetabolites: sulfonamides and trimethoprim on folic acid synthesis, isoniazid on mycolic acid synthesis in mycobacteria).
[^kohanski]: [[Kohanski 2010 - How Antibiotics Kill Bacteria]], *Nature Reviews Microbiology* 8(6):423-435 (bactericidal action through target inhibition and cellular responses; quinolones trapping topoisomerases in drug-enzyme-DNA complexes, with DNA breaks and replication fork arrest; topoisomerase IV as primary target in Gram-positive bacteria and gyrase in Gram-negative bacteria).
[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), inhibitors of protein synthesis (tetracycline at the A site, chloramphenicol on peptidyl transferase, cycloheximide on eukaryotic ribosomes) and mitochondrial ribosomes.
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), penicillin acylating a serine of the bacterial transpeptidase.
