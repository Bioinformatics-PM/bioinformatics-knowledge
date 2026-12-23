---
aliases:
  - Protein Separation
  - Protein Chromatography
  - SDS-PAGE
  - Purification des protéines
tags:
  - type/technique
  - domain/chemistry
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Protein]]"
  - "[[Amino Acid]]"
  - "[[Isoelectric Point]]"
  - "[[Gel Electrophoresis]]"
  - "[[Centrifugation]]"
related:
  - "[[Protein Quaternary Structure]]"
  - "[[Ligand Binding]]"
  - "[[Osmotic Pressure]]"
  - "[[Beer-Lambert Law]]"
  - "[[Mass Spectrometry]]"
  - "[[Bottom-Up Proteomics]]"
  - "[[Proteomics]]"
  - "[[Hydropathy Plot]]"
projects: []
sources:
  - "[[Biochemistry (Berg)]]"
  - "[[Laemmli 1970 - Cleavage of Structural Proteins During the Assembly of the Head of Bacteriophage T4]]"
  - "[[Aebersold 2003 - Mass Spectrometry-Based Proteomics]]"
  - "[[Steen 2004 - The ABC's and XYZ's of Peptide Sequencing]]"
  - "[[Kyte 1982 - A Simple Method for Displaying the Hydropathic Character of a Protein]]"
---

# Protein Purification

> [!abstract]
> Protein purification isolates one protein from the thousands in a cell extract by exploiting differences in size, charge, solubility and specific binding, and SDS-PAGE checks the result by sorting the denatured chains by mass.

## Purpose

To study a protein's function, structure or binding, it must first be separated from every other protein of the cell while staying active.[^berg4] Two questions run through every protocol: where is my protein (an assay that detects it, usually its activity), and how pure is it now (a gel)?[^berg4]

## Why it matters

- **Every number in a database was measured on a purified sample.** Kinetic constants ([[Michaelis-Menten Kinetics]]), dissociation constants ([[Ligand Binding]]) and experimental structures start from a purified protein.[^berg4] Knowing the steps tells you what can go wrong: a tag, a truncation, a missing subunit.
- **Proteomics is separation plus mass spectrometry.** In LC-MS/MS, proteins are digested into peptides, which a capillary liquid chromatography column feeds into the mass spectrometer over time, so that thousands of them can be measured one after the other ([[Bottom-Up Proteomics]], [[Tandem Mass Spectrometry]]).[^aebersold][^steen] Retention time is a coordinate of every spectrum.
- **Sequence predicts the separation.** Chain mass, [[Isoelectric Point]] and hydrophobicity all follow from a sequence, so a bioinformatician can predict where a protein should run, and flag a sample or an annotation when it does not.

## Principle

Each method turns one physical difference into a difference in position or in time:[^berg4]

| Property | Method | Separates because |
|---|---|---|
| Solubility | salting out (ammonium sulfate) | proteins precipitate at different salt concentrations |
| Size | gel-filtration (size-exclusion) chromatography | small molecules enter the pores of the beads and take longer; large ones elute first |
| Charge | ion-exchange chromatography | a charged protein binds beads of opposite charge; salt competes and elutes it |
| Specific binding | affinity chromatography | only the target binds a ligand fixed to the beads; free ligand releases it |
| Chain mass | SDS-PAGE | SDS-coated chains move through a gel sieve at a speed set by their size |

![[protein-chromatography-modes.svg]]

## Protocol overview

```mermaid
flowchart LR
    C["cells or tissue"] --> H["homogenize"]
    H --> D["differential<br/>centrifugation"]
    D --> X["crude extract"]
    X --> S["salting out<br/>+ dialysis"]
    S --> I["ion exchange"]
    I --> G["gel filtration"]
    G --> A["affinity"]
    A --> P["pure protein"]
    X -. "assay + total protein<br/>at every step" .-> T["purification table"]
    P -. "purity check" .-> E["SDS-PAGE"]
```

The order is a choice: cheap, high-capacity steps first (centrifugation, salting out), high-resolution steps last. Between steps, dialysis through a semipermeable membrane exchanges the buffer, removing the salt of the previous step ([[Osmotic Pressure]]).[^berg4] Fractions are collected as the column runs and each one is assayed.

## Core (L2)

### Assay and purification table

At each step one measures the **total activity** (units of the assay) and the **total protein** (mg). Their ratio, the **specific activity**, rises as contaminants are removed; the total activity falls, because some of the target is lost at every step.[^berg4] A purification table makes the trade-off explicit (Worked example): a good step gains much specific activity for little yield.

### Chromatography

- **Gel filtration.** Beads with pores of a defined size: proteins too large to enter run in the volume between the beads and come out first, smaller ones spend time inside and come out later.[^berg4] It also reports the size of the **native** protein, so with SDS-PAGE it reveals subunits ([[Protein Quaternary Structure]]).
- **Ion exchange.** A protein that is positive at the working pH binds a negatively charged (cation-exchange) resin, a negative one binds a positively charged (anion-exchange) resin; bound proteins are eluted by raising the salt concentration (or changing the pH).[^berg4] The sign of the charge follows from the pI ([[Isoelectric Point]]).
- **Affinity.** Beads carry a molecule that the target binds specifically; everything else flows through, and adding the free molecule releases the target. Concanavalin A, a glucose-binding protein, is purified on glucose-bearing beads and eluted with glucose.[^berg4] Selectivity is a dissociation constant ([[Ligand Binding]]; Advanced).
- **HPLC.** Finely divided column material under high pressure gives sharper peaks and faster runs; the same principles apply.[^berg4]

### SDS-PAGE

The protein is boiled in sodium dodecyl sulfate, which unfolds it and binds about one SDS anion per two amino acid residues, so every chain carries a large negative charge roughly proportional to its mass; mercaptoethanol reduces the disulfide bonds. In the polyacrylamide gel, which acts as a molecular sieve, small chains move fastest, and the mobility of most chains is linear in the logarithm of their mass.[^berg4] A ladder of known masses calibrates the gel; bands are revealed with a stain such as Coomassie blue.[^berg4] The discontinuous SDS gel system in standard use traces back to Laemmli's 1970 study of phage T4 head proteins.[^laemmli]

What it measures is the **mass of each denatured, reduced chain**: a native dimer of two 40 kDa chains gives one band at 40 kDa. Isoelectric focusing followed by SDS-PAGE at right angles (two-dimensional electrophoresis) separates by pI and mass at once.[^berg4]

### Bio: the LC in LC-MS/MS

In bottom-up proteomics the separation moves from proteins to peptides. Proteins are digested, typically with trypsin, which cuts after Lys and Arg;[^berg4] peptides are easier to handle and sequence than whole proteins.[^steen] An on-line capillary chromatography column then releases the peptides gradually into the electrospray source of the mass spectrometer.[^aebersold][^steen] The column spreads a mixture that the instrument could not resolve at once over tens of minutes, and each spectrum is labelled by the time at which it was acquired.

## Advanced (L3)

**A column is a series of binding equilibria.** Let a molecule spend a fraction $f$ of its time bound to the stationary phase, immobile, and move at the speed of the solvent otherwise. Its average speed is $(1 - f)$ times the solvent's, so its retention time is

$$t_R = \frac{t_0}{1 - f} = t_0\,(1 + k), \qquad k = \frac{f}{1 - f} = \frac{n_{\text{bound}}}{n_{\text{free}}},$$

where $t_0$ is the time of an unretained molecule and $k$ the **retention factor**. Every mode is a way of setting $k$: pore volume accessible (gel filtration), charge pairs screened by salt (ion exchange), or a binding equilibrium. For affinity, with immobilized ligand $B$ at concentration $[B]$ in excess and dissociation constant $K_d$, the definition $K_d = [P][B]/[PB]$ gives $k = [B]/K_d$: a 1 mM ligand and a 10 µM binder give $k = 100$, a molecule held almost permanently (Exercise 5).

> [!tip] In plain words
> A molecule that is bound three quarters of the time moves only one quarter of the time, so it takes four times as long to come out. In that case $k$ is 3: at any moment, three molecules are bound for each free one.

**Resolution grows only as the square root of length.** Two species with retention factors $k_1 \ne k_2$ drift apart at a constant rate, so their separation grows as the column length $\ell$. Each molecule's alternation between bound and free is a [[Random Walk]] around the mean, so a band's width grows as $\sqrt{\ell}$. Separation over width, the resolution, therefore scales as $\sqrt{\ell}$: doubling the column buys a factor 1.41 at twice the time and dilution. Changing $k$ (a better chemistry) is usually worth more than a longer column.

## Data produced

- **Chromatogram**: absorbance at 280 nm (from tryptophan and tyrosine, [[Beer-Lambert Law]]) against elution volume or time,[^berg] with the activity of each fraction alongside.
- **Purification table**: total protein, total activity, specific activity, yield and fold purification per step.[^berg4]
- **Gel image**: lanes of bands; the analysed quantities are the migration distance of each band relative to the dye front ($R_f$) and its intensity.
- **LC-MS/MS run**: thousands of spectra, each with its retention time ([[Mass Spectrum]]).[^steen]

## Analysis

- Specific activity, yield and fold purification from the table (Mathematical representation).
- Mass of an unknown band from a ladder: a straight-line fit of $\log_{10} M$ against $R_f$ ([[Linear Regression]]).
- Native size from a calibrated gel-filtration column, compared with the SDS-PAGE chain mass to count subunits.
- In proteomics, retention time, precursor mass and fragment spectra are combined to identify peptides ([[Peptide-Spectrum Match]]).

## Mathematical representation

For step $i$ with total protein $P_i$ (mg) and total activity $A_i$ (units):

$$SA_i = \frac{A_i}{P_i}, \qquad \text{yield}_i = \frac{A_i}{A_0}, \qquad \text{fold}_i = \frac{SA_i}{SA_0},$$

with $i = 0$ the crude extract. A pure protein has a constant, maximal $SA$; a further step that does not raise $SA$ only loses material.

> [!tip] In plain words
> Three ratios follow a purification: activity per milligram of protein, share of the starting activity still there, and how many times purer the sample is. From 1,000 units in 100 mg to 600 units in 2 mg, the yield is 60 % and the purification 30-fold.

SDS-PAGE calibration: with $R_f$ the band's migration divided by that of the dye front and $M$ the chain mass, $\log_{10} M = a + b\,R_f$ with $b < 0$, fitted on the ladder by least squares and valid only within the ladder's range.[^berg4] Retention: $t_R = t_0(1 + k)$ (Advanced).

## Computational representation

```python
import math

STEPS = [  # (step, total protein in mg, total activity in units); invented data
    ("crude extract", 12000, 96000),
    ("ammonium sulfate", 3000, 84000),
    ("ion exchange", 450, 72000),
    ("gel filtration", 40, 56000),
    ("affinity", 1.2, 36000),
]

def purification_table(steps):
    """Yield (step, specific activity in U/mg, yield in %, fold purification)."""
    p0, a0 = steps[0][1], steps[0][2]
    for name, protein, activity in steps:
        sa = activity / protein
        yield name, sa, 100 * activity / a0, sa / (a0 / p0)

print(f"{'step':18}{'SA (U/mg)':>11}{'yield %':>9}{'fold':>8}")
for name, sa, y, fold in purification_table(STEPS):
    print(f"{name:18}{sa:11.0f}{y:9.1f}{fold:8.1f}")

# SDS-PAGE calibration: log10(M) = a + b * Rf, invented ladder (kDa, relative mobility)
LADDER = [(200, 0.06), (116, 0.23), (97, 0.30), (66, 0.43),
          (45, 0.55), (31, 0.68), (21.5, 0.80), (14.4, 0.92)]

def fit_line(xs, ys):
    """Ordinary least squares y = a + b x."""
    n = len(xs)
    mx, my = sum(xs) / n, sum(ys) / n
    b = sum((x - mx) * (y - my) for x, y in zip(xs, ys)) / sum((x - mx) ** 2 for x in xs)
    return my - b * mx, b

a, b = fit_line([rf for _, rf in LADDER], [math.log10(m) for m, _ in LADDER])
print(f"log10(M / kDa) = {a:.3f} {b:+.3f} * Rf")
for rf in (0.36, 0.62):
    print(f"band at Rf {rf:.2f}: {10 ** (a + b * rf):.0f} kDa")
```

Output:

```text
step                SA (U/mg)  yield %    fold
crude extract               8    100.0     1.0
ammonium sulfate           28     87.5     3.5
ion exchange              160     75.0    20.0
gel filtration           1400     58.3   175.0
affinity                30000     37.5  3750.0
log10(M / kDa) = 2.378 -1.315 * Rf
band at Rf 0.36: 80 kDa
band at Rf 0.62: 37 kDa
```

`numpy.polyfit(rf, numpy.log10(masses), 1)` returns the same coefficients, `[-1.315, 2.378]`.

## Worked example

> [!example] Reading a purification table (invented data, table above)
> 1. **Specific activity** goes from 8 to 30,000 U/mg: the final protein is 3,750 times purer than the extract, and 37.5 % of the starting activity survives.
> 2. **Best step**: affinity multiplies $SA$ by $30000/1400 = 21$ while keeping $36000/56000 = 64$ % of the activity; gel filtration multiplies it by 8.75 for 78 %. Ammonium sulfate gives only 3.5-fold but removes three quarters of the protein mass cheaply, which makes the later columns smaller.
> 3. **Is it pure?** The table cannot say: $SA$ stops rising at purity, but also when a step inactivates the protein. A single band on SDS-PAGE (here at $R_f$ 0.62, about 37 kDa from the ladder) is the independent check.
> 4. **Overall cost**: to obtain 1 mg of pure protein, about 10 g of crude-extract protein had to be processed ($12000/1.2$).

## Limitations and biases

> [!warning]
> - Every step loses material; yields multiply, so long protocols end with little protein.[^berg4]
> - Mobility in SDS-PAGE follows mass only for chains that bind SDS in the usual proportion, the assumption behind the method;[^berg4] a chain that binds more or less SDS, or carries non-protein groups such as sugars, runs at an apparent mass that differs from the sequence prediction.
> - A single band shows one chain mass, not one protein: two proteins of similar mass co-migrate. A second dimension (pI) or mass spectrometry is needed to be sure.[^berg4]
> - Activity assays can be blind to an inactive but present protein, and purification conditions (salt, pH, dilution) can strip cofactors or dissociate subunits ([[Le Chatelier's Principle]]).

## Common misconceptions

> [!warning] "In gel filtration, small molecules come out first"
> The opposite: small molecules explore the pores and travel a longer path. Gel filtration is not a sieve that holds back large molecules; SDS-PAGE is.

> [!warning] "SDS-PAGE gives the mass of the protein"
> It gives the mass of each reduced, denatured chain. Quaternary structure is lost: compare with gel filtration (native size) to count subunits, and run without reducing agent to detect disulfide-linked chains.

> [!warning] "Ion exchange separates proteins by their pI"
> It separates by net charge at the working pH. The pI decides only the sign; how strongly a protein binds depends on how much charge it carries and where.

## History and variants

- **SDS-PAGE**: the discontinuous gel system of Laemmli (1970) became the standard.[^laemmli] Two-dimensional electrophoresis combines isoelectric focusing and SDS-PAGE.[^berg4]
- **HPLC** replaced gravity columns for analytical and high-resolution work.[^berg4]
- **LC-MS/MS**: liquid chromatography coupled on-line to electrospray mass spectrometry made shotgun proteomics possible.[^aebersold][^steen]

## Exercises

> [!question] Exercise 1 (L2)
> Three proteins (invented): A, 150 kDa, pI 5.0; B, 30 kDa, pI 9.5; C, 60 kDa, pI 6.0. (a) In which order do they leave a gel-filtration column? (b) At pH 7.0, which bind a cation exchanger, and how are they eluted?

> [!success]- Solution
> (a) A, then C, then B: the largest explores the least pore volume. (b) At pH 7.0, only B (pI 9.5, below which it is positive) is positive and binds the negatively charged resin; A and C are negative and flow through. B is eluted by raising the salt concentration, whose cations compete for the resin's charges.

> [!question] Exercise 2 (L2)
> After the affinity step of the worked example (1.2 mg, 36,000 U), a sixth step gives 1.0 mg and 24,000 U. Compute its specific activity, yield and fold purification. Keep or drop it?

> [!success]- Solution
> $SA = 24000/1.0 = 24000$ U/mg, below 30,000: the step lost activity faster than protein, so it inactivated part of the enzyme (or removed nothing but the target). Yield $24000/96000 = 25$ %; fold $24000/8 = 3000$, lower than before. Drop it: a step that does not raise specific activity only costs material.

> [!question] Exercise 3 (L2, Python)
> With the calibration of the Computational representation, a protein gives one band at $R_f$ 0.36 under reducing SDS-PAGE and elutes from a calibrated gel-filtration column at about 160 kDa. Without reducing agent, the SDS-PAGE band moves to about 160 kDa. Interpret.

> [!success]- Solution
> `10 ** (a + b * 0.36)` gives 80 kDa per chain. Native size 160 kDa = two chains: a dimer. Because the band stays at 160 kDa without mercaptoethanol, the two chains are held by a disulfide bond (SDS alone separates non-covalently bound subunits). Had the non-reduced gel shown 80 kDa, the dimer would be non-covalent ([[Protein Quaternary Structure]]).

> [!question] Exercise 4 (L3, Python)
> Toy model of peptide LC: suppose a column retains peptides more the higher their mean Kyte-Doolittle hydropathy (a modelling assumption here, not a law). Digest the invented sequence `MSTLAGKVDEWRAPLIVFGKQNTSELRYCAAMIK` by cutting after every K and R, and predict the elution order.

> [!success]- Solution
> ```python
> KD = {"I": 4.5, "V": 4.2, "L": 3.8, "F": 2.8, "C": 2.5, "M": 1.9, "A": 1.8,
>       "G": -0.4, "T": -0.7, "S": -0.8, "W": -0.9, "Y": -1.3, "P": -1.6,
>       "H": -3.2, "E": -3.5, "Q": -3.5, "D": -3.5, "N": -3.5, "K": -3.9, "R": -4.5}
>
> def trypsin_digest(seq):
>     """Cut after every K or R (simplified rule)."""
>     peptides, start = [], 0
>     for i, aa in enumerate(seq):
>         if aa in "KR":
>             peptides.append(seq[start:i + 1]); start = i + 1
>     if start < len(seq):
>         peptides.append(seq[start:])
>     return peptides
>
> for p in sorted(trypsin_digest("MSTLAGKVDEWRAPLIVFGKQNTSELRYCAAMIK"),
>                 key=lambda p: sum(KD[a] for a in p) / len(p)):
>     print(f"{p:10} mean hydropathy {sum(KD[a] for a in p) / len(p):+.2f}")
> # QNTSELR    mean hydropathy -1.81
> # VDEWR      mean hydropathy -1.64
> # MSTLAGK    mean hydropathy +0.24
> # YCAAMIK    mean hydropathy +1.04
> # APLIVFGK   mean hydropathy +1.40
> ```
>
> Predicted order: QNTSELR first, APLIVFGK last. The scale values are from Kyte and Doolittle;[^kyte] the retention rule is a toy. Real retention depends on more than mean hydropathy; the exercise only shows how a property computed from sequence becomes a predicted elution order, a constraint that can be checked against each identified spectrum ([[Peptide-Spectrum Match]]).

> [!question] Exercise 5 (L3)
> An affinity column carries 1 mM immobilized ligand that the target binds with $K_d = 10$ µM. (a) What is the retention factor? (b) Free competitor at 100 mM, binding the same site with $K_d = 1$ mM, is added to the buffer. What is $k$ now? (c) Why are washes with the same buffer harmless before elution?

> [!success]- Solution
> (a) $k = [B]/K_d = 10^{-3}/10^{-5} = 100$: the target is bound 99 % of the time and barely moves. (b) The free site fraction drops by $1 + [F]/K_F = 1 + 100 = 101$, so $k = 100/101 \approx 0.99$: the target now moves at half the solvent speed and elutes within a few column volumes. (c) With $k = 100$, the target needs about 101 column volumes of buffer to elute, while unbound contaminants ($k \approx 0$) leave in about one. Elution needs a competitor, a pH change or a denaturant, not more buffer.

## Mastery checklist

- [ ] 1 Recognized: I can name the separation principle of salting out, gel filtration, ion exchange, affinity chromatography and SDS-PAGE.
- [ ] 2 Understood: I can explain elution orders, why SDS-PAGE reports chain mass, and what specific activity and yield measure.
- [ ] 3 Practiced: I can compute a purification table and estimate a chain mass from a ladder in Python.
- [ ] 4 Applied: I can compare an observed band or elution volume with the mass and pI predicted from a sequence, and explain the LC step of a real LC-MS/MS run.
- [ ] 5 Explained: I can teach retention as a binding equilibrium, the square-root law of resolution, and when a single band does not mean a pure protein.

## References

[^berg4]: [[Biochemistry (Berg)]], 5th ed. (2002), ch. 4 "Exploring Proteins" (assay and specific activity; homogenization and differential centrifugation; salting out and dialysis; gel-filtration, ion-exchange and affinity chromatography, including concanavalin A on glucose-bearing beads; HPLC; the purification table; SDS-PAGE with about one SDS per two residues, reduction by mercaptoethanol, mobility linear in log mass, Coomassie staining; isoelectric focusing and two-dimensional electrophoresis; trypsin cleavage after Lys and Arg). Chapter number checked by web search for this note.
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of protein composition (aromatic amino acids absorb near 280 nm).
[^laemmli]: [[Laemmli 1970 - Cleavage of Structural Proteins During the Assembly of the Head of Bacteriophage T4]], *Nature* 227:680-685.
[^aebersold]: [[Aebersold 2003 - Mass Spectrometry-Based Proteomics]], *Nature* 422:198-207 (cited at article level).
[^steen]: [[Steen 2004 - The ABC's and XYZ's of Peptide Sequencing]], *Nature Reviews Molecular Cell Biology* 5:699-711 (digestion of proteins into peptides; on-line capillary chromatography feeding thousands of peptides into the mass spectrometer).
[^kyte]: [[Kyte 1982 - A Simple Method for Displaying the Hydropathic Character of a Protein]], *Journal of Molecular Biology* 157(1):105-132 (hydropathy scale).
