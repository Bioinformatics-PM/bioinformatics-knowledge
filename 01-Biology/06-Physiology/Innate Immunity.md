---
aliases:
  - Innate Immune System
  - Innate Immune Response
  - Natural Immunity
  - Immunité innée
tags:
  - type/concept
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Immune System]]"
  - "[[Blood]]"
  - "[[Cell Signaling]]"
  - "[[Hematopoiesis]]"
related:
  - "[[Adaptive Immunity]]"
  - "[[Lymphocyte]]"
  - "[[Antibody]]"
  - "[[Pathogen]]"
  - "[[Bacteria]]"
  - "[[Virus]]"
  - "[[Transcription Factor]]"
  - "[[Feedback Loop]]"
  - "[[Exponential Growth]]"
  - "[[Linear Differential Equation]]"
  - "[[Differential Expression Analysis]]"
projects: []
sources:
  - "[[Janeway's Immunobiology (Murphy)]]"
  - "[[Anatomy and Physiology 2e (OpenStax)]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Abbas 2009 - Deconvolution of Blood Microarray Data Identifies Cellular Activation Patterns in Systemic Lupus Erythematosus]]"
---

# Innate Immunity

> [!abstract]
> Innate immunity is the defense that is ready before any infection: germline-encoded receptors recognize molecules shared by whole groups of microbes, trigger inflammation that brings phagocytes to the site, and switch on complement proteins that tag microbes for destruction, all within minutes to days.

## Definition

**Innate immunity** is the set of host defenses that are present before infection and recognize microbes through a limited number of **germline-encoded pattern recognition receptors**, which detect molecular structures common to groups of pathogens. Its effectors are phagocytes, natural killer cells, the complement system, antimicrobial molecules and inflammation; it acts immediately or within days and also starts and steers the adaptive response.[^jw][^ap]

## Why it matters

- **Interferon signatures in expression data.** Type I interferons induce a large set of interferon-stimulated genes, so innate activation is a strong, recognizable signal in blood transcriptomes; in systemic lupus erythematosus, deconvolution attributed part of the interferon signature to expanded and activated monocytes, NK cells and helper T cells ([[Differential Expression Analysis]]).[^jw][^abbas]
- **Germline versus somatic.** Innate receptor genes are ordinary genes inherited from the parents, read in a reference genome like any other; only lymphocyte receptors are rebuilt in each cell ([[V(D)J Recombination]]). This decides which immune genes standard pipelines handle and which need special tools.
- **Most blood leukocytes are innate cells.** Neutrophils alone are half or more of them, so blood counts and bulk blood profiles are dominated by innate cells ([[Blood]]).[^ap18]
- **Pathways as models.** Receptor-to-transcription-factor cascades (Toll-like receptor to NF-κB) are canonical signaling pathways in pathway databases and in network models of [[Cell Signaling]].[^jw]

## Core (L2)

### Recognition: patterns, not antigens

Innate cells carry **pattern recognition receptors (PRRs)** that bind **pathogen-associated molecular patterns (PAMPs)**, structures essential to microbes and absent from host cells, and also host molecules released by damaged cells.[^jw]

| Receptor | Location | Ligand | Typical source |
|---|---|---|---|
| TLR4 | Cell surface | Lipopolysaccharide (LPS) | Gram-negative bacteria |
| TLR2 (with TLR1 or TLR6) | Cell surface | Lipoproteins and other cell-wall components | Bacteria |
| TLR5 | Cell surface | Flagellin | Flagellated bacteria |
| TLR3 | Endosome | Double-stranded RNA | Viruses |
| TLR7, TLR8 | Endosome | Single-stranded RNA | Viruses |
| TLR9 | Endosome | Unmethylated CpG-rich DNA | Bacteria and viruses |
| NOD1, NOD2 | Cytosol | Fragments of peptidoglycan | Bacteria |
| RIG-I, MDA5 | Cytosol | Viral RNA | Viruses |

Sources for the table: [^jw]. Surface TLRs watch the outside, endosomal TLRs sample what the cell has engulfed, and cytosolic sensors detect microbes that have entered the cytoplasm.

```mermaid
flowchart LR
  P["PAMP<br/>(LPS, flagellin, viral RNA)"] --> R["Pattern recognition receptor<br/>(TLR, NOD, RIG-I)"]
  R --> S["Signaling cascade<br/>(adaptors such as MyD88, kinases)"]
  S --> NF["NF-κB"]
  S --> IRF["IRF transcription factors"]
  NF --> C["Inflammatory cytokines<br/>TNF-α, IL-1β, IL-6; chemokines"]
  IRF --> IFN["Type I interferons<br/>IFN-α, IFN-β"]
  C --> INF["Inflammation,<br/>recruitment of phagocytes"]
  IFN --> AV["Antiviral state in<br/>neighboring cells"]
  R --> CO["Co-stimulatory molecules<br/>on dendritic cells"]
  CO --> AD["Activation of naive T cells<br/>(adaptive immunity)"]
```

Sources for the diagram: [^jw]. The transcription factors at the end of these cascades ([[Transcription Factor]]) switch on the genes of the response, which is why innate activation is visible in expression data within hours.

### Inflammation

Resident macrophages and mast cells that detect microbes release cytokines, chemokines and vasoactive mediators such as histamine. Local blood vessels dilate and become leaky, which brings fluid, plasma proteins and leukocytes into the tissue.[^jw][^ap] Leukocytes leave the blood in four steps:[^jw]

1. **Rolling**: selectins on the activated endothelium catch passing leukocytes loosely.
2. **Tight adhesion**: chemokines activate leukocyte integrins, which bind the endothelium firmly.
3. **Diapedesis**: the leukocyte squeezes between endothelial cells into the tissue.
4. **Migration**: it follows the chemokine gradient to the site of infection (chemotaxis).

Neutrophils arrive first, monocytes follow and become macrophages. Cytokines that reach the circulation cause fever and make the liver release acute-phase proteins such as C-reactive protein.[^jw]

### Phagocytes

| Cell | Life and location | Role |
|---|---|---|
| Neutrophil | Short-lived; circulates, recruited first | Engulfs and kills bacteria and fungi, then dies |
| Macrophage | Long-lived; resident in tissues, also derived from recruited monocytes | Engulfs microbes and debris; releases cytokines; presents antigen |
| Dendritic cell | Tissues, then lymph nodes | Engulfs antigen, migrates to a lymph node and activates naive T cells |

Sources for the table: [^jw][^ap]. A phagocyte binds a microbe directly through its receptors or through **opsonins** coating it (complement C3b, antibodies), engulfs it into a phagosome, and fuses the phagosome with lysosomes. Killing combines acidification, degradative enzymes, antimicrobial peptides and toxic oxygen species produced by the NADPH oxidase (the **respiratory burst**).[^jw][^alberts]

### Complement

**Complement** is a set of plasma proteins, made mostly by the liver, that are activated by a cascade of proteolytic cleavages on microbial surfaces.[^jw]

```mermaid
flowchart TD
  CL["Classical pathway:<br/>C1q binds antibody on antigen<br/>(or some microbial surfaces)"] --> C3C["C3 convertase<br/>on the microbial surface"]
  LE["Lectin pathway:<br/>mannose-binding lectin, ficolins<br/>bind microbial carbohydrates"] --> C3C
  AL["Alternative pathway:<br/>spontaneous C3 hydrolysis,<br/>amplified on unprotected surfaces"] --> C3C
  C3C --> C3B["C3b: opsonization<br/>(tags microbe for phagocytes)"]
  C3C --> C3A["C3a: inflammation"]
  C3B -->|"amplification loop"| C3C
  C3B --> C5C["C5 convertase"]
  C5C --> C5A["C5a: inflammation,<br/>recruits phagocytes"]
  C5C --> MAC["C5b + C6 to C9:<br/>membrane attack complex (pore)"]
```

Sources for the diagram: [^jw]. Three outcomes follow: **opsonization** by C3b, **inflammation** and recruitment by the small fragments C3a and C5a, and **lysis** of some microbes by the membrane attack complex. Host cells carry regulatory proteins that dismantle C3 convertases (decay-accelerating factor, membrane cofactor protein) or block pore formation (CD59), so the cascade amplifies on microbes but not on self.[^jw]

**Natural killer cells** are the innate lymphocytes: they kill virus-infected and tumor cells without antigen-specific receptors ([[Lymphocyte]]).[^jw]

## Advanced (L3)

- **Why patterns work.** PRRs target structures that microbes need (cell-wall components, flagellin, features of viral nucleic acids), so a pathogen cannot easily mutate them away; the cost is a limited receptor set fixed in the germline, unable to follow fast-evolving surface proteins. Adaptive receptors solve that problem the other way round.[^jw]
- **Innate decides adaptive.** Dendritic cells activated through PRRs raise co-stimulatory molecules and carry antigen to lymph nodes; naive T cells that see antigen without this co-stimulation are not properly activated. The innate system thus signals that an antigen is dangerous ([[Adaptive Immunity]]).[^jw]
- **Inflammation can kill.** The same cytokines that recruit cells locally are dangerous systemically: TNF-α released throughout the body by an infection in the blood causes widespread vessel leakage and can lead to septic shock.[^jw]
- **Deficiencies map the functions.** People lacking the terminal complement components are especially susceptible to *Neisseria* infections, those lacking C3 to recurrent bacterial infections, and a defect in the anchoring of host regulators such as CD59 lets complement lyse the patient's own red cells.[^jw] Each phenotype is predicted by the diagram above (Exercise 2).

## Mathematical representation

**Complement amplification on a surface.** Let $x(t)$ be the number of C3 convertases on a surface. Each convertase deposits C3b that forms new convertases at rate $a$ (the amplification loop); regulators destroy convertases at rate $d$; spontaneous C3 hydrolysis adds them at a constant rate $s$ (tick-over). Then

$$\frac{dx}{dt} = (a - d)\,x + s, \qquad x(0) = x_0,$$

a [[Linear Differential Equation]] with solution, for $r = a - d \neq 0$,

$$x(t) = x_0 e^{rt} + \frac{s}{r}\left(e^{rt} - 1\right).$$

> [!tip] In plain words
> Each convertase creates new ones at rate $a$ and is destroyed at rate $d$, while a slow trickle $s$ adds a few anyway. When creation beats destruction, the number snowballs. When destruction beats creation, it stays in check.
>
> Two groups are added: the descendants of the convertases present at the start, and those of the convertases that arrived through the trickle $s$. Both grow when $r$ is positive. When $r$ is negative, the first group fades away and the second levels off.

- On a **microbe** (no regulators, $d < a$): $r > 0$, positive feedback, and $x$ grows exponentially ([[Exponential Growth]], [[Feedback Loop]]).
- On a **host cell** ($d > a$): $r < 0$, and $x \to s/(d - a)$, a small steady state.
- The switch is the sign of $a - d$: self and non-self are distinguished not by recognition but by the presence of regulators.

## Computational representation

```python
import math


def convertases(t, amplification, decay, tick_over, x0=0.0):
    """Closed form of dx/dt = (a - d) x + s, x(0) = x0: C3 convertases on one surface."""
    r = amplification - decay
    if r == 0:
        return x0 + tick_over * t
    return x0 * math.exp(r * t) + tick_over / r * (math.exp(r * t) - 1)


a, s = 1.0, 0.1                       # invented rates (per minute)
for surface, d in (("microbe (no regulators)", 0.2), ("host cell (regulators)", 5.0)):
    values = [convertases(t, a, d, s) for t in (0, 5, 10, 15)]
    print(surface, [f"{v:.3g}" for v in values])
print("host steady state s/(d - a) =", s / (5.0 - a))

# Euler check of the closed form for the microbe
x, dt = 0.0, 0.001
for _ in range(int(10 / dt)):
    x += dt * ((a - 0.2) * x + s)
print(round(x, 1), round(convertases(10, a, 0.2, s), 1))
```

```text
microbe (no regulators) ['0', '6.7', '372', '2.03e+04']
host cell (regulators) ['0', '0.025', '0.025', '0.025']
host steady state s/(d - a) = 0.025
371.3 372.5
```

With the same tick-over, the unprotected surface accumulates tens of thousands of convertases in 15 minutes while the protected one stays at 0.025. The Euler step slightly underestimates exponential growth, as expected for a first-order method.

## Worked example

> [!example] A Gram-negative bacterium in a wound
> 1. **Recognition**: LPS on the bacterial outer membrane binds TLR4 on resident macrophages.
> 2. **Signaling**: the TLR4 cascade activates NF-κB; the macrophage secretes TNF-α, IL-1β, IL-6 and chemokines.
> 3. **Vessels**: local vessels dilate and leak; the endothelium expresses adhesion molecules.
> 4. **Recruitment**: neutrophils roll, adhere, cross the endothelium and follow the chemokine gradient; complement fragment C5a adds to the attraction.
> 5. **Complement**: the alternative pathway amplifies on the unprotected bacterial surface; C3b coats the bacterium and the membrane attack complex can lyse it.
> 6. **Phagocytosis**: neutrophils and macrophages bind C3b through complement receptors, engulf the bacterium and kill it in phagolysosomes.
> 7. **Hand-over**: dendritic cells that took up bacterial antigen migrate to the lymph node, where the adaptive response starts if the infection persists.
>
> The steps follow the recognition, inflammation and complement mechanisms above.[^jw]

## Common misconceptions

> [!warning] "Innate immunity is non-specific"
> It is specific for molecular patterns through defined receptors (TLR4 for LPS, TLR3 for double-stranded RNA). What it lacks is clonal, antigen-specific receptors generated by recombination.

> [!warning] "Complement needs antibodies"
> Only the classical pathway is usually triggered by antibodies. The lectin and alternative pathways start on microbial surfaces from the first minutes of an infection.[^jw]

> [!warning] "Inflammation is a malfunction to suppress"
> Local inflammation is how fluid, proteins and cells reach the infection. It harms when it becomes systemic or chronic, as in septic shock.[^jw]

## Exercises

> [!question] Exercise 1 (L2)
> Match each pathogen feature to its receptor and location: lipopolysaccharide, flagellin, double-stranded viral RNA in an endosome, unmethylated CpG DNA, viral RNA in the cytosol, peptidoglycan fragments in the cytosol.

> [!success]- Solution
> LPS: TLR4, cell surface. Flagellin: TLR5, cell surface. Double-stranded RNA: TLR3, endosome. CpG DNA: TLR9, endosome. Cytosolic viral RNA: RIG-I or MDA5. Peptidoglycan fragments: NOD1 or NOD2, cytosol.[^jw]

> [!question] Exercise 2 (L2)
> Using the complement diagram, predict the consequences of a deficiency in (a) C3; (b) C9; (c) CD59 on host cells. Compare with the observed phenotypes.

> [!success]- Solution
> (a) Every pathway converges on C3: no opsonization by C3b, no C5 convertase, no membrane attack complex, weaker inflammation: recurrent bacterial infections. (b) Only pore formation fails; opsonization and C5a still work, so only microbes that depend on lysis for their clearance, such as *Neisseria*, become a problem. (c) Host cells can no longer block pores, so complement lyses the patient's own red cells. These are the phenotypes reported for the corresponding deficiencies.[^jw]

> [!question] Exercise 3 (L2)
> Put the steps of leukocyte extravasation in order and give the molecules involved: diapedesis, chemotaxis, rolling, tight adhesion.

> [!success]- Solution
> Rolling (selectins) → tight adhesion (integrins activated by chemokines) → diapedesis (crossing between endothelial cells) → chemotaxis along the chemokine gradient.[^jw]

> [!question] Exercise 4 (L3, Python)
> In the amplification model with $a = 1$ min⁻¹ and $s = 0.1$ min⁻¹: (a) on a microbe with $d = 0.2$, after the first minutes, how long does the convertase number take to grow 1000-fold? (b) Compute $x(30)$ for $d = 0.5, 0.9, 1.0, 1.1, 2.0$ and identify the threshold.

> [!success]- Solution
> (a) Once $e^{rt} \gg 1$, $x \approx (s/r)\,e^{rt}$ grows by a factor 1000 every $\ln(1000)/r = 6.91/0.8 = 8.63$ min.
> (b)
> ```python
> for d in (0.5, 0.9, 1.0, 1.1, 2.0):
>     print(d, f"{convertases(30, 1.0, d, 0.1):.3g}")
> # 0.5 6.54e+05 / 0.9 19.1 / 1.0 3 / 1.1 0.95 / 2.0 0.1
> ```
> The threshold is $d = a$: below it, explosive growth; at it, linear growth $s t = 3$; above it, saturation at $s/(d - a)$. A modest loss of regulator activity near the threshold changes the outcome by orders of magnitude, which is why regulator defects cause disease.

> [!question] Exercise 5 (L3, Python)
> Invented log2 expression of five interferon-stimulated genes (generic names) in three controls and three patients is given in the code. Compute an interferon score per sample as the mean, over genes, of the z-score relative to the controls. Which patients have an interferon signature, and what limits this score?

> [!success]- Solution
> ```python
> samples = ["ctrl1", "ctrl2", "ctrl3", "pat1", "pat2", "pat3"]
> expr = {   # invented log2 expression of five interferon-stimulated genes (generic names)
>     "isg_a": [5.0, 5.2, 4.9, 8.1, 5.3, 7.9],
>     "isg_b": [3.1, 2.9, 3.0, 6.0, 3.2, 5.5],
>     "isg_c": [7.0, 7.1, 6.8, 9.5, 7.2, 9.9],
>     "isg_d": [2.0, 2.2, 2.1, 4.8, 2.0, 4.1],
>     "isg_e": [6.1, 6.0, 6.2, 8.0, 6.3, 8.4],
> }
> ctrl = [0, 1, 2]
>
> def score(expr, ctrl):
>     """Mean over genes of (x - control mean) / control sd, per sample."""
>     out = [0.0] * len(samples)
>     for values in expr.values():
>         mu = sum(values[i] for i in ctrl) / len(ctrl)
>         sd = (sum((values[i] - mu) ** 2 for i in ctrl) / (len(ctrl) - 1)) ** 0.5
>         for j, v in enumerate(values):
>             out[j] += (v - mu) / sd / len(expr)
>     return out
>
> for name, sc in zip(samples, score(expr, ctrl)):
>     print(name, round(sc, 1) + 0.0)   # + 0.0 turns -0.0 into 0.0
> # ctrl1 0.0 / ctrl2 0.2 / ctrl3 -0.2 / pat1 22.5 / pat2 1.3 / pat3 21.2
> ```
> Patients 1 and 3 have a strong signature, patient 2 does not. Limits: a standard deviation from three controls is unstable (hence the inflated z-scores); and a bulk score mixes a change in cell composition with a change in activation per cell, the ambiguity that deconvolution addresses.[^abbas]

## Mastery checklist

- [ ] 1 Recognized: I can name the main pattern recognition receptors, phagocytes and complement pathways.
- [ ] 2 Understood: I can explain how pattern recognition leads to inflammation and type I interferons, how leukocytes leave the blood, how phagocytes kill and how complement distinguishes microbes from host cells.
- [ ] 3 Practiced: I can solve and simulate the complement amplification model and compute an interferon score.
- [ ] 4 Applied: I can recognize innate activation (interferon and inflammatory signatures, neutrophil and monocyte shifts) in real blood expression data and separate it from composition effects.
- [ ] 5 Explained: I can teach why germline pattern recognition and somatic adaptive receptors complement each other, and how innate signals gate adaptive responses.

## References

[^jw]: [[Janeway's Immunobiology (Murphy)]], 10th ed. (2022), innate immunity: pattern recognition receptors (Toll-like receptors and their ligands, NOD-like and RIG-I-like receptors), signaling to NF-κB and IRFs, inflammatory cytokines and type I interferons, interferon-induced genes, leukocyte extravasation, acute-phase response, phagocytes and their killing mechanisms, the three complement pathways, convertases, opsonization, anaphylatoxins, the membrane attack complex and host regulatory proteins, complement deficiencies, septic shock, natural killer cells, co-stimulation of naive T cells by activated dendritic cells.
[^ap]: [[Anatomy and Physiology 2e (OpenStax)]], lymphatic and immune system chapter: barrier defenses and the innate immune response, phagocytes, inflammation.
[^ap18]: [[Anatomy and Physiology 2e (OpenStax)]], ch. 18 "The Cardiovascular System: Blood" (neutrophils, 50 to 70 % of leukocytes).
[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of innate immunity and phagocytosis (killing of engulfed microbes, respiratory burst).
[^abbas]: [[Abbas 2009 - Deconvolution of Blood Microarray Data Identifies Cellular Activation Patterns in Systemic Lupus Erythematosus]], *PLoS ONE* 4(7):e6098.
