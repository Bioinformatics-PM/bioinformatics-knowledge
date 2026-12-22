---
aliases:
  - Hybridization
  - Molecular Hybridization
  - Probe Hybridization
  - Hybridation moléculaire
tags:
  - type/concept
  - domain/biology
  - domain/chemistry
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Base Pairing]]"
  - "[[DNA]]"
  - "[[RNA]]"
  - "[[Gel Electrophoresis]]"
  - "[[Restriction Enzyme]]"
  - "[[Van 't Hoff Equation]]"
related:
  - "[[Microarray]]"
  - "[[Polymerase Chain Reaction]]"
  - "[[Quantitative Polymerase Chain Reaction]]"
  - "[[GC Content]]"
  - "[[Reverse Complement]]"
  - "[[Hamming Distance]]"
  - "[[Exome Sequencing]]"
projects: []
sources:
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Biochemistry (Berg)]]"
  - "[[Southern 1975 - Detection of Specific Sequences Among DNA Fragments Separated by Gel Electrophoresis]]"
  - "[[Gall 1969 - Formation and Detection of RNA-DNA Hybrid Molecules in Cytological Preparations]]"
  - "[[SantaLucia 1998 - A Unified View of Polymer, Dumbbell, and Oligonucleotide DNA Nearest-Neighbor Thermodynamics]]"
  - "[[Blattner 1997 - The Complete Genome Sequence of Escherichia coli K-12]]"
  - "[[Nurk 2022 - The Complete Sequence of a Human Genome]]"
  - "[[Untergasser 2012 - Primer3 New Capabilities and Interfaces]]"
---

# Nucleic Acid Hybridization

> [!abstract]
> Hybridization lets a labelled single strand of known sequence, the probe, find its complementary target among millions of other sequences; stringency, set by temperature and salt, decides how perfect the match must be.

## Definition

**Nucleic acid hybridization** is the formation of a double-stranded molecule from two complementary single strands, DNA with DNA, DNA with RNA, or RNA with RNA. In a hybridization **assay**, a **probe** (a labelled nucleic acid of known sequence) is put in contact with denatured **target** nucleic acids; it pairs with the targets that are complementary to it, and its label then reveals where, or how much, target is present. The **stringency** of the conditions, mainly temperature and salt concentration, sets how many mismatches a duplex can carry and still survive.[^alberts]

## Why it matters

- **It is the readout of a whole family of assays.** Blots, in situ hybridization, [[Microarray|microarrays]], hydrolysis probes in [[Quantitative Polymerase Chain Reaction|qPCR]] and the capture of exons before [[Exome Sequencing]] all rest on probe-target pairing; their signals inherit its biases (cross-hybridization, GC-dependent stability, saturation).
- **Probe design is a search problem.** A probe pairs with a site when the site is close to its [[Reverse Complement]]; checking that a probe hits only its intended target means searching a genome for near-matches on both strands ([[Base Pairing#Mathematical representation]], [[Hamming Distance]], [[Approximate Pattern Matching]]).
- **Stability is computable.** Nearest-neighbor thermodynamics predicts the melting temperature of a probe from its sequence ([[Van 't Hoff Equation]]); probe and primer design tools such as Primer3 use such thermodynamic models.[^santalucia][^primer3]

## Core (L2)

### Probe and target

Hybridization needs single strands: double-stranded DNA is first **denatured**, by heat or by alkali, and the strands pair again when conditions allow ([[DNA#Deeper (L2)]]).[^berg][^gall] The probe can be DNA, RNA or a short synthetic oligonucleotide; it carries a label, radioactive in the founding experiments (radioactive RNA for Southern, tritium-labelled RNA for Gall and Pardue) and often fluorescent or chemical today.[^southern][^gall][^alberts] Unpaired probe is washed away, so the remaining label marks the targets.

Which strand is the target matters for RNA: a probe detects an mRNA only if it is complementary to it, i.e. if it has the sequence of the template strand ([[Transcription]]). A probe with the mRNA sequence itself (a "sense" probe) does not pair with the mRNA and serves as a negative control.

### Stringency

A probe pairs most stably with its perfect complement, less with a target carrying mismatches. Raising the temperature or lowering the salt concentration destabilizes all duplexes; under **high stringency** only near-perfect duplexes survive, under **low stringency** related sequences also pair.[^alberts] The choice depends on the question:

- **High stringency**: detect one sequence and not its relatives (one member of a gene family, one allele).
- **Low stringency**: find related sequences on purpose, such as the homologous gene of another species or the paralogs of a gene ([[Sequence Homology]]).

How much a mismatch costs depends on probe length: in a 15-mer one mismatch removes a large share of the pairing energy, in a 500-base probe almost none (Computational representation). Short oligonucleotide probes can therefore tell alleles apart that differ by a single base ([[Single Nucleotide Polymorphism]]), which long probes cannot.

### Blots

In a **Southern blot**, DNA is digested with a [[Restriction Enzyme]], the fragments are separated by size by [[Gel Electrophoresis]], then transferred to a membrane that keeps their positions, and the membrane is hybridized with a labelled probe. Southern introduced the transfer, onto a cellulose nitrate sheet, in 1975.[^southern] The result shows the **sizes of the fragments that carry the probe sequence**: it reveals deletions, rearrangements, copy number and restriction-site polymorphisms. The **Northern blot** applies the same steps to RNA, giving the size and relative abundance of a transcript in each sample.[^alberts]

```mermaid
flowchart LR
    A["Digest DNA<br/>(restriction enzyme)"] --> B["Separate by size<br/>(agarose gel)"]
    B --> C["Denature and transfer<br/>to a membrane"]
    C --> D["Hybridize with<br/>labelled probe"]
    D --> E["Wash at chosen<br/>stringency"]
    E --> F["Detect label:<br/>bands = fragments<br/>carrying the sequence"]
```

### In situ hybridization

In **in situ hybridization** (ISH), the probe is applied to fixed cells, tissue sections or chromosome spreads, so the signal shows **where** the target is. Gall and Pardue denatured the DNA of cells held under a thin agar layer, hybridized tritium-labelled RNA and detected the hybrids by autoradiography.[^gall] With fluorescent probes (FISH), ISH maps a sequence to a chromosome or shows which cells of a tissue express an mRNA.[^alberts] A blot gives size and amount but no position; ISH gives position but no size.

## Advanced (L3)

- **Specificity against sensitivity.** Raising stringency increases the ratio of perfect-match to mismatch signal, but lowers the perfect-match signal too (figure below): at 70 °C the toy 20-mer discriminates 22-fold, yet keeps under 5 % of its target. Assay design picks a temperature in the window between the two melting temperatures, not the highest possible one.
- **Washes are kinetic.** The equilibrium model below describes hybridization with probe in excess. During a wash the free probe is removed, so duplexes only dissociate, mismatched ones faster; the stringency of a blot depends on wash time as well as temperature.
- **Reassociation kinetics and genome complexity.** In solution, two complementary strands of a sequence meet in a second-order reaction, so a sequence present at low concentration reassociates slowly. In a genome of $N$ bp of unique sequence, each sequence is diluted $N$-fold: a large genome reassociates slowly, and a repeat present in many copies reassociates fast (Mathematical representation, Exercise 5). A probe containing a dispersed repeat therefore lights up the whole genome; probe design masks repeats first.
- **Thermodynamics beyond perfect duplexes.** The unified nearest-neighbor parameters describe Watson-Crick duplexes in 1 M NaCl; mismatches, dangling ends and other salt conditions need further parameter sets.[^santalucia] The crude mismatch model used here (two lost stacks) is for teaching only.
- **Genome-scale probe sets.** [[Microarray|Microarrays]] and the hybrid capture of [[Exome Sequencing]] use thousands to millions of probes at once, under one condition: no single temperature suits every probe, so their data carry probe-specific affinities, cross-hybridization and GC-dependent efficiency that the analysis must model.

## Mathematical representation

Let $P$ be the probe, at concentration $c$ (M) in large excess over its target $T$, and $D$ the duplex: $P + T \rightleftharpoons D$, with $K = \dfrac{[D]}{[P][T]}$ and $K = e^{-\Delta G^\circ/RT}$, $\Delta G^\circ = \Delta H^\circ - T\Delta S^\circ$ ([[Van 't Hoff Equation]]), where $R$ is the gas constant and $T$ the absolute temperature (context tells it apart from the target).

- **Fraction of target hybridized.** $\theta = \dfrac{[D]}{[D] + [T]} = \dfrac{Kc}{1 + Kc}$.
- **Melting temperature.** $\theta = 1/2$ when $Kc = 1$: $T_m = \dfrac{\Delta H^\circ}{\Delta S^\circ + R\ln c}$ (the case $x = 1$ of [[Van 't Hoff Equation#Mathematical representation]]). $\Delta H^\circ$ and $\Delta S^\circ$ are sums of nearest-neighbor terms.[^santalucia]
- **Discrimination.** For a perfect match (PM) and a mismatched target (MM), $D(T) = \theta_{PM}/\theta_{MM}$. At low temperature both $\theta \to 1$ and $D \to 1$. At high temperature $Kc \ll 1$, $\theta \approx Kc$ and $D \to K_{PM}/K_{MM} = e^{-\Delta\Delta G^\circ/RT}$ with $\Delta\Delta G^\circ = \Delta G^\circ_{PM} - \Delta G^\circ_{MM} < 0$, while $\theta_{PM} \to 0$. The difference $\theta_{PM} - \theta_{MM}$ peaks between the two melting temperatures: that interval is the **stringency window**.
- **Mismatch count.** A probe $p$ on a target site $t$ (both written 5' → 3') forms $m = d_H(t, \mathrm{rc}(p))$ mismatches ([[Base Pairing#Mathematical representation]]).
- **Second-order reassociation.** For one sequence at single-strand concentration $s$, $\dfrac{ds}{dt} = -k s^2$, so $\dfrac{s}{s_0} = \dfrac{1}{1 + k s_0 t}$ and half of it is paired at $t_{1/2} = 1/(k s_0)$. With total DNA concentration $C_0$ and $N$ bp of unique sequence, $s_0 \propto C_0/N$, so $C_0 t_{1/2} \propto N$; a sequence repeated $r$ times has $s_0$ multiplied by $r$ and reassociates $r$ times faster.

## Computational representation

The two-state model with the unified nearest-neighbor table ([[Van 't Hoff Equation#Computational representation]]) computes $\theta$ for a perfect and a mismatched target. Standard library only:

```python
import math
import random

R, CAL = 8.314462618, 4.184
# Unified nearest-neighbor parameters, 1 M NaCl (SantaLucia 1998): dH kcal/mol, dS cal/(mol K)
NN = {"AA": (-7.9, -22.2), "AT": (-7.2, -20.4), "TA": (-7.2, -21.3), "CA": (-8.5, -22.7),
      "GT": (-8.4, -22.4), "CT": (-7.8, -21.0), "GA": (-8.2, -22.2), "CG": (-10.6, -27.2),
      "GC": (-9.8, -24.4), "GG": (-8.0, -19.9)}
INIT = {"G": (0.1, -2.8), "C": (0.1, -2.8), "A": (2.3, 4.1), "T": (2.3, 4.1)}
COMPLEMENT = str.maketrans("ACGT", "TGCA")


def rc(s: str) -> str:
    return s.translate(COMPLEMENT)[::-1]


def thermo(probe: str, mismatch_at: int | None = None) -> tuple[float, float]:
    """dH (J/mol) and dS (J/(mol K)) of probe on its target. A mismatch at index i is
    modeled crudely as the loss of the two stacks containing it (no term for the pair itself)."""
    dh = ds = 0.0
    for i in range(len(probe) - 1):
        if mismatch_at is not None and i in (mismatch_at - 1, mismatch_at):
            continue
        h, s = NN.get(probe[i:i + 2]) or NN[rc(probe[i:i + 2])]
        dh, ds = dh + h, ds + s
    for end in (probe[0], probe[-1]):
        dh, ds = dh + INIT[end][0], ds + INIT[end][1]
    return dh * 1000 * CAL, ds * CAL


def bound(dh: float, ds: float, t_c: float, c: float) -> float:
    """Fraction of target in duplex with probe in excess at c (M): Kc / (1 + Kc)."""
    t = t_c + 273.15
    kc = math.exp(-(dh - t * ds) / (R * t)) * c
    return kc / (1 + kc)


def tm(dh: float, ds: float, c: float) -> float:
    """Temperature (C) where Kc = 1, i.e. half of the target is bound."""
    return dh / (ds + R * math.log(c)) - 273.15


probe, c = "GATCCGTTAGCATGCAAGTC", 1e-8              # invented 20-mer, 10 nM
pm, mm = thermo(probe), thermo(probe, mismatch_at=10)
print(f"Tm perfect {tm(*pm, c):.1f} C, one central mismatch {tm(*mm, c):.1f} C")
for t in (50, 60, 63, 65, 70):
    a, b = bound(*pm, t, c), bound(*mm, t, c)
    print(f"{t} C: perfect {a:.3f}  mismatch {b:.3f}  ratio {a / b:5.1f}")

rng = random.Random(1)                               # random invented probes
for n in (15, 20, 30, 50):
    d = [tm(*thermo(s, n // 2), c) - tm(*thermo(s), c)
         for s in ("".join(rng.choice("ACGT") for _ in range(n)) for _ in range(200))]
    print(f"length {n}: mean Tm shift of one central mismatch {sum(d) / len(d):+.1f} C")
```

```text
Tm perfect 65.6 C, one central mismatch 60.0 C
50 C: perfect 1.000  mismatch 0.999  ratio   1.0
60 C: perfect 0.981  mismatch 0.503  ratio   2.0
63 C: perfect 0.861  mismatch 0.134  ratio   6.4
65 C: perfect 0.605  mismatch 0.043  ratio  14.1
70 C: perfect 0.048  mismatch 0.002  ratio  21.9
length 15: mean Tm shift of one central mismatch -6.6 C
length 20: mean Tm shift of one central mismatch -3.6 C
length 30: mean Tm shift of one central mismatch -1.7 C
length 50: mean Tm shift of one central mismatch -0.7 C
```

![[hybridization-stringency-window.svg]]

At 50 °C the probe cannot tell the targets apart; at 63 °C it keeps 86 % of the perfect target and 13 % of the mismatched one; at 70 °C it discriminates best but has lost the signal. The shift caused by one mismatch shrinks with probe length, which is why allele-specific probes are short. All values are at 1 M NaCl, without salt correction, and the mismatch model is crude: use measured mismatch parameters for real design.[^santalucia]

## Worked example

> [!example] Reading a Southern blot (invented locus)
> A 12 kb region has EcoRI sites at 1,500, 4,600 and 9,800 bp. The probe covers 4,200-4,900, across the site at 4,600. A second allele has lost that site.
> 1. **Fragments of allele 1.** Cuts at 1,500, 4,600, 9,800 give 0-1,500, 1,500-4,600, 4,600-9,800 and 9,800-12,000, i.e. 1.5, 3.1, 5.2 and 2.2 kb.
> 2. **Which fragments carry the probe?** The probe overlaps 1,500-4,600 (its left part) and 4,600-9,800 (its right part): **two bands, 3.1 and 5.2 kb**. The other fragments are on the gel but invisible.
> 3. **Allele 2.** Without the site at 4,600, the fragment 1,500-9,800 (8.3 kb) carries the whole probe: **one band, 8.3 kb**.
> 4. **Genotypes.** Homozygote 1: 3.1 + 5.2; homozygote 2: 8.3; heterozygote: all three bands, the 8.3 kb band at about half the intensity of a homozygote's.
> 5. **Check in code.**
> ```python
> def southern_bands(sites, length, probe_span):
>     """Sizes of restriction fragments that overlap the probe (all coordinates in bp)."""
>     cuts = [0] + sorted(sites) + [length]
>     return [b - a for a, b in zip(cuts, cuts[1:]) if a < probe_span[1] and probe_span[0] < b]
>
> print(southern_bands([1500, 4600, 9800], 12000, (4200, 4900)),
>       southern_bands([1500, 9800], 12000, (4200, 4900)),
>       southern_bands([1500, 4600, 9800], 12000, (6000, 6500)))
> ```
> Output: `[3100, 5200] [8300] [5200]`. A probe that does not span the variable site (6,000-6,500) shows one band per allele, 5.2 or 8.3 kb, which also distinguishes them; a probe outside both fragments would not.

## Common misconceptions

> [!warning] "A band means a perfect match"
> Under low stringency, a probe also pairs with targets carrying several mismatches: paralogs, pseudogenes, homologs. A band shows sufficient complementarity under the conditions used, not identity.[^alberts] Report the hybridization and wash conditions with the result.

> [!warning] "The higher the stringency, the better"
> Discrimination grows with temperature, but the perfect-match signal falls to zero (Computational representation). The useful temperature lies in the window between the melting temperatures of the perfect and mismatched duplexes.

> [!warning] "A longer probe is more specific"
> A longer probe pairs more stably and gives a stronger signal, but one mismatch changes its stability less: the 50-mers above shift by under 1 °C, the 15-mers by about 7 °C. Long probes tolerate divergence; single-base discrimination needs short probes.

> [!warning] "The melting temperature is a property of the probe"
> $T_m$ depends on the probe sequence and on its target, the salt and the probe concentration ($R\ln c$ term, Exercise 4).[^santalucia] A $T_m$ quoted without conditions cannot be compared.

## Exercises

> [!question] Exercise 1 (L2)
> Which hybridization method answers each question? (a) Is a gene deleted, on one or both copies, in a patient's genomic DNA? (b) How long is the mRNA of a gene in liver and in muscle, and is it more abundant in one? (c) Which cells of a brain section express the gene? (d) On which chromosome does a cloned sequence lie?

> [!success]- Solution
> (a) Southern blot of digested genomic DNA: fragment sizes and band intensity reveal deletions and copy number.[^southern] (b) Northern blot: size and relative abundance of the transcript per sample.[^alberts] (c) In situ hybridization on the section, with an antisense probe and a sense control.[^gall] (d) Fluorescent in situ hybridization on chromosome spreads.[^alberts] For many genes at once, use a [[Microarray]] or [[RNA Sequencing]]; for precise quantification of a few, [[Quantitative Polymerase Chain Reaction|RT-qPCR]].

> [!question] Exercise 2 (L2)
> In the worked example, a third allele carries a 1.2 kb insertion between 5,000 and 9,800, with no new EcoRI site. Which bands does the probe at 4,200-4,900 detect in a person carrying alleles 1 and 3? And with the probe at 6,000-6,500?

> [!success]- Solution
> Allele 3 has the fragments of allele 1 but 4,600-9,800 grows to 6.4 kb. Probe 4,200-4,900: allele 1 gives 3.1 and 5.2, allele 3 gives 3.1 and 6.4, so the blot shows 3.1 (double intensity), 5.2 and 6.4 kb. Probe 6,000-6,500 (in the original coordinates) lies in the same fragment: 5.2 and 6.4 kb. Both probes reveal the insertion because it changes the size of a fragment they detect.

> [!question] Exercise 3 (L2)
> A Northern blot washed at room temperature in high salt shows the expected 2.1 kb band and three fainter bands; after a wash at higher temperature in low salt, only the 2.1 kb band remains. Interpret. When would you deliberately keep the first condition?

> [!success]- Solution
> The faint bands are transcripts partly complementary to the probe (relatives of the gene, or shared domains) whose imperfect duplexes survive low stringency and melt at high stringency.[^alberts] Low stringency is useful to find the homolog of the gene in another species, or its paralogs, with a probe from a known gene ([[Sequence Homology]]).

> [!question] Exercise 4 (L3, Python)
> With the functions of the Computational representation, compute the melting temperatures of the perfect and mismatched duplexes and the best discriminating temperature for probe concentrations of 1 nM, 10 nM and 1 µM. Explain the trend from the formula for $T_m$.

> [!success]- Solution
> ```python
> for conc in (1e-9, 1e-8, 1e-6):
>     best = max(range(30, 90), key=lambda t: bound(*pm, t, conc) - bound(*mm, t, conc))
>     print(f"probe {conc:.0e} M: Tm {tm(*pm, conc):.1f} / {tm(*mm, conc):.1f} C, best wash {best} C, "
>           f"bound {bound(*pm, best, conc):.2f} vs {bound(*mm, best, conc):.2f}")
> ```
> ```text
> probe 1e-09 M: Tm 62.3 / 56.4 C, best wash 59 C, bound 0.91 vs 0.16
> probe 1e-08 M: Tm 65.6 / 60.0 C, best wash 63 C, bound 0.86 vs 0.13
> probe 1e-06 M: Tm 72.4 / 67.5 C, best wash 70 C, bound 0.83 vs 0.18
> ```
> In $T_m = \Delta H^\circ/(\Delta S^\circ + R\ln c)$, both $\Delta H^\circ$ and $\Delta S^\circ$ are negative; a larger $c$ makes $R\ln c$ less negative, so the denominator shrinks in magnitude and $T_m$ rises: more probe drives the equilibrium toward the duplex. The window moves with it, so a protocol's temperature is only valid at its probe concentration.

> [!question] Exercise 5 (L3)
> Using second-order reassociation, how much longer does it take to half-reassociate denatured human DNA than *E. coli* DNA at the same total DNA concentration, if the genomes were all unique sequence? Use 4,639,221 bp for *E. coli* K-12 and $3.055 \times 10^9$ bp for the human genome.[^blattner][^nurk] What happens to a sequence present in $10^5$ copies?

> [!success]- Solution
> $t_{1/2} = 1/(k s_0)$ with $s_0 \propto C_0/N$, so the ratio is $N_{\text{human}}/N_{E.\,coli} = 3.055 \times 10^9 / 4\,639\,221 \approx 659$ (`round(3.055e9 / 4_639_221)`): about 660 times longer, almost three orders of magnitude. A sequence in $10^5$ copies has $10^5$ times the concentration of a unique one and reassociates $10^5$ times faster, long before the unique fraction. The human genome is not all unique sequence, so its real curve is a sum of such components; this is why a probe containing a repeat hybridizes everywhere and why repeats are masked before probe design.

## Mastery checklist

- [ ] 1 Recognized: I can define probe, target, hybridization and stringency, and name Southern, Northern and in situ hybridization.
- [ ] 2 Understood: I can explain how temperature, salt, probe length and probe concentration change which duplexes survive, and what each blot or ISH reveals.
- [ ] 3 Practiced: I can predict Southern blot bands from a restriction map and compute $\theta$, $T_m$ and the stringency window with nearest-neighbor parameters.
- [ ] 4 Applied: I designed a probe for a real gene, checked its uniqueness against the genome on both strands and justified a hybridization temperature.
- [ ] 5 Explained: I can explain the specificity-sensitivity trade-off, why washes are kinetic, why repeats must be masked, and how these effects appear in microarray and capture data.

## References

[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), methods for manipulating DNA and RNA (hybridization, stringency, Southern and Northern blots, in situ hybridization).
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of DNA structure (strand separation on heating and reassociation).
[^southern]: [[Southern 1975 - Detection of Specific Sequences Among DNA Fragments Separated by Gel Electrophoresis]], *Journal of Molecular Biology* 98(3):503-517 (transfer from agarose to cellulose nitrate, hybridization with radioactive RNA).
[^gall]: [[Gall 1969 - Formation and Detection of RNA-DNA Hybrid Molecules in Cytological Preparations]], *PNAS* 63(2):378-383 (alkali denaturation in cytological preparations, tritium-labelled RNA, autoradiography).
[^santalucia]: [[SantaLucia 1998 - A Unified View of Polymer, Dumbbell, and Oligonucleotide DNA Nearest-Neighbor Thermodynamics]], *PNAS* 95(4):1460-1465 (unified Watson-Crick nearest-neighbor parameters in 1 M NaCl; salt dependence).
[^primer3]: [[Untergasser 2012 - Primer3 New Capabilities and Interfaces]], *Nucleic Acids Research* 40(15):e115 (thermodynamic models for melting temperature, hairpins and primer dimers).
[^blattner]: [[Blattner 1997 - The Complete Genome Sequence of Escherichia coli K-12]], *Science*.
[^nurk]: [[Nurk 2022 - The Complete Sequence of a Human Genome]], *Science*.
