---
aliases:
  - Kyte-Doolittle Plot
  - Hydropathy Profile
  - Hydrophobicity Plot
  - Profil d'hydropathie
tags:
  - type/technique
  - domain/bioinformatics
  - domain/chemistry
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Amino Acid]]"
  - "[[Hydrophobic Effect]]"
  - "[[Membrane Protein]]"
  - "[[Protein Secondary Structure]]"
  - "[[GC Content]]"
related:
  - "[[Cell Membrane]]"
  - "[[Protein Targeting]]"
  - "[[Secondary Structure Prediction]]"
  - "[[Hidden Markov Model]]"
  - "[[Low-Complexity Region]]"
  - "[[Solvent Accessible Surface Area]]"
  - "[[Functional Annotation]]"
projects: []
sources:
  - "[[Kyte 1982 - A Simple Method for Displaying the Hydropathic Character of a Protein]]"
  - "[[von Heijne 1992 - Membrane Protein Structure Prediction]]"
  - "[[Krogh 2001 - Predicting Transmembrane Protein Topology with a Hidden Markov Model]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Biochemistry (Berg)]]"
---

# Hydropathy Plot

> [!abstract]
> A hydropathy plot averages a hydrophobicity value per amino acid over a window sliding along a protein sequence, so that long hydrophobic stretches, the candidate membrane-spanning helices, stand out as peaks.

## Purpose

Which parts of a protein sequence are hydrophobic enough to be buried, in particular inside a lipid bilayer? The plot answers from the sequence alone, before any structure exists: it flags candidate transmembrane segments, separates likely membrane proteins from soluble ones, and gives a first map of the inside and outside of a protein.[^kyte]

## Why it matters

- **Proteome annotation.** An estimated 20 to 30 % of the genes of most genomes encode membrane proteins,[^krogh] so every annotation pipeline needs a membrane-segment call ([[Functional Annotation]]).
- **The idea behind topology predictors.** Hydrophobicity analysis plus loop charges gives membrane topology,[^vonheijne] and hidden Markov models learn the same features jointly ([[Membrane Protein]], [[Hidden Markov Model]]).
- **A quick check on constructs and models.** Before expressing a protein or trusting a predicted model, a plot shows whether a "soluble" construct hides a long hydrophobic segment.
- **A template for sequence tracks.** The same sliding-window average turns any per-residue value into a smoothed track, as [[GC Content]] does for DNA.

## Principle

1. **A scale.** Each amino acid gets one hydropathy value; in the Kyte-Doolittle scale, from 4.5 for isoleucine (most hydrophobic) to −4.5 for arginine (most hydrophilic).[^kyte] The physics is the [[Hydrophobic Effect]]: nonpolar side chains avoid water.
2. **A window.** The mean value over a segment of $w$ consecutive residues is computed, the segment is advanced by one residue, and the means are plotted against the window position.[^kyte]
3. **A length matched to the bilayer.** A transmembrane α helix exposes about 20 hydrophobic residues to the lipid tails;[^alberts] at 1.5 Å per residue[^berg] that is about 30 Å of helix. A window of 19 residues matches this length, and windows averaging above 1.6 flag candidate membrane-spanning segments.[^kyte]

## Protocol overview

```mermaid
flowchart LR
    S["protein sequence"] --> V["per-residue values<br/>(hydropathy scale)"]
    V --> W["window mean<br/>(w = 19 for membrane helices)"]
    W --> P["profile plotted<br/>at window centres"]
    P --> T["windows above 1.6<br/>= candidate segments"]
    T --> C["check: signal peptide?<br/>loop charges, topology"]
```

## Core (L2)

### Reading a plot

![[hydropathy-plot-window-comparison.svg]]

- **Axes.** x is the position of the window, best plotted at its **centre** residue; y is the mean hydropathy of the window. A profile of a sequence of length $n$ has $n - w + 1$ points: the first and last $(w-1)/2$ residues have no value of their own.
- **Zero line.** Above 0, the window is on the hydrophobic side of the scale; below 0, on the hydrophilic side.
- **Peaks.** A broad peak staying above 1.6 for many window positions, with window 19, is a candidate transmembrane helix.[^kyte] In the figure the invented 20-residue hydrophobic stretch gives exactly one such peak.

### The window trades resolution against noise

A short window follows single residues: the green curve (window 9) shows the short hydrophobic N-terminus as a second peak above 1.6, and more noise. A long window averages it away: the blue curve (window 19) only keeps segments long enough to cross a membrane. Kyte and Doolittle chose 19 for membrane-spanning segments;[^kyte] a shorter window is a choice for spotting shorter features (buried strands, surface loops), and then the 1.6 threshold, calibrated for 19, no longer applies.

### One number for a whole protein

The mean over the whole sequence summarizes its overall character; Kyte and Doolittle compared profiles with the grand average of sequenced proteins,[^kyte] and the whole-sequence mean is commonly reported as GRAVY (grand average of hydropathy). It is a weak membrane indicator: a single transmembrane helix in a large soluble protein barely moves it (Exercise 2).

## Data produced

- A **profile**: $n - w + 1$ real numbers, usually a plot or a per-residue track, one per window centre.
- **Candidate segments**: intervals of residues covered by windows above the threshold, with their peak values.
- No experimental error: the output is deterministic given the scale, window and threshold, so those three parameters must be reported with any result.

## Analysis

1. **Call segments.** Group windows above the threshold; report where they lie (Computational representation).
2. **Check the N-terminus.** A hydrophobic segment near the start may be a cleavable signal peptide rather than a membrane anchor ([[Protein Targeting]]); signal peptides also lower the accuracy of topology predictors.[^krogh]
3. **Orient.** Count Lys and Arg in the loops between segments; the more positive side faces the cytoplasm (positive-inside rule). Combined with hydrophobicity analysis, this predicted the topology of 23 of 24 bacterial inner-membrane proteins.[^vonheijne] The orientation step is implemented in [[Membrane Protein#Computational representation]].
4. **Compare with a statistical predictor.** Hidden Markov models such as TMHMM score loops, helix cores and lengths together and predicted 97 to 98 % of transmembrane helices correctly.[^krogh]

## Mathematical representation

- **Scale and sequence.** $h : \mathcal{A} \to \mathbb{R}$ assigns a value to each of the 20 amino acids; $a_1 \dots a_n$ is the sequence.
- **Window mean** with odd width $w = 2m + 1$, indexed by the centre residue $c$, for $m + 1 \le c \le n - m$:
$$H_c = \frac{1}{w} \sum_{k = -m}^{m} h(a_{c + k}).$$
This is a convolution of the per-residue values with a box of height $1/w$: a low-pass filter.
  > [!tip] In plain words
  > Center a window of $w$ amino acids on position $c$, take the average of their values, then slide by one. Averaging smooths out isolated residues, so a long hydrophobic stretch stands out like a hill.
- **Candidate region.** $R = \bigcup_{c : H_c > \theta} [c - m, c + m]$, split into maximal runs of consecutive residues; $\theta = 1.6$ for $w = 19$.[^kyte]
- **Noise.** If residues were independent with mean $\mu$ and standard deviation $s$ of $h$, then $\mathbb{E}[H_c] = \mu$ and $\mathrm{SD}(H_c) = s/\sqrt{w}$. Quadrupling $w$ halves the noise but blurs any feature shorter than $w$.
- **Whole-sequence mean.** $\bar h = \frac{1}{n}\sum_{i=1}^n h(a_i)$; adding a segment of $\ell$ residues with mean $h_s$ to a protein of $n$ residues with mean $h_p$ gives $\frac{n h_p + \ell h_s}{n + \ell}$, a shift of only $\frac{\ell (h_s - h_p)}{n + \ell}$.

## Computational representation

The scale is the Kyte-Doolittle index.[^kyte] The sequence is **invented**: a hydrophobic N-terminus (residues 1-19), a polar domain, a 20-residue hydrophobic stretch (47-66) and a basic tail.

```python
KD = {  # Kyte-Doolittle hydropathy index (Kyte and Doolittle 1982)
    "I": 4.5, "V": 4.2, "L": 3.8, "F": 2.8, "C": 2.5, "M": 1.9, "A": 1.8,
    "G": -0.4, "T": -0.7, "S": -0.8, "W": -0.9, "Y": -1.3, "P": -1.6,
    "H": -3.2, "E": -3.5, "Q": -3.5, "D": -3.5, "N": -3.5, "K": -3.9, "R": -4.5,
}


def hydropathy_profile(seq: str, window: int = 19) -> list[tuple[int, float]]:
    """(centre residue, 1-based; mean hydropathy) for every full window; window must be odd."""
    half = window // 2
    return [(i + half + 1, sum(KD[a] for a in seq[i:i + window]) / window)
            for i in range(len(seq) - window + 1)]


def hydrophobic_regions(seq: str, window: int = 19, threshold: float = 1.6) -> list[tuple[int, int, float]]:
    """Maximal runs of residues covered by a window whose mean exceeds threshold: (start, end, peak), 1-based."""
    half, covered = window // 2, {}
    for centre, h in hydropathy_profile(seq, window):
        if h > threshold:
            for r in range(centre - half, centre + half + 1):
                covered[r] = max(covered.get(r, h), h)
    runs: list[list[int]] = []
    for r in sorted(covered):
        if runs and r == runs[-1][-1] + 1:
            runs[-1].append(r)
        else:
            runs.append([r])
    return [(run[0], run[-1], round(max(covered[r] for r in run), 2)) for run in runs]


def gravy(seq: str) -> float:
    """Grand average of hydropathy: mean over the whole sequence."""
    return sum(KD[a] for a in seq) / len(seq)


SEQ = ("MKKLLPTAILLAGAVLSQA" "DTSNEQPEGQDYSGETWEDNQSQPEGT"      # invented: hydrophobic N-terminus, polar domain,
       "LIVAFLGLLVAIIGAVLWVL" "RRKKSEGNQDTPKRSE")               # a 20-residue hydrophobic stretch, basic tail
print(len(SEQ), "residues, GRAVY", round(gravy(SEQ), 2))
for w in (19, 9):
    prof = hydropathy_profile(SEQ, w)
    print(f"window {w:2d}: {len(prof)} values, regions above 1.6 {hydrophobic_regions(SEQ, w)}")
```

```text
82 residues, GRAVY -0.31
window 19: 64 values, regions above 1.6 [(41, 69, 2.94)]
window  9: 74 values, regions above 1.6 [(3, 18, 2.79), (44, 67, 3.2)]
```

The same box filter in NumPy, as one convolution:

```python
import numpy as np

values = np.array([KD[a] for a in SEQ])
smooth = np.convolve(values, np.ones(19) / 19, mode="valid")       # same box filter, vectorized
print(np.allclose(smooth, [h for _, h in hydropathy_profile(SEQ, 19)]), round(float(smooth.max()), 2),
      int(smooth.argmax()) + 10)
```

```text
True 2.94 56
```

`mode="valid"` keeps only full windows, so index 0 is centred on residue 10: the peak, 2.94, is centred on residue 56, in the middle of the designed stretch 47-66. The region reported for window 19 (41-69) is wider than the stretch itself, because windows that only partly overlap it still average above 1.6: boundaries from a window method are approximate by a few residues.

## Worked example

> [!example] Reading the profile of the invented protein
> 1. **Window 19.** One region, residues 41-69, peak 2.94 centred on residue 56: one candidate transmembrane helix. Its core, 47-66, is 20 residues, the length expected for a membrane-spanning helix.[^alberts]
> 2. **Window 9.** Two regions: 44-67 (the same helix, now with a sharper peak, 3.2) and 3-18 (peak 2.79). The N-terminal segment is about 10 hydrophobic residues after two lysines: too short for window 19 to keep above 1.6, and placed where a signal peptide would be. Decide with a signal-peptide predictor, not with the hydropathy plot ([[Protein Targeting]]).[^krogh]
> 3. **Orientation.** The 16-residue tail after the helix carries 6 Lys + Arg (RRKK...KR), the 46 residues before it only 2 (K2, K3): positive-inside places the C-terminal tail in the cytoplasm and the polar domain outside, a single-pass protein with its N-terminal domain outside.[^vonheijne]
> 4. **GRAVY.** −0.31 overall: negative despite the helix, because 62 of the 82 residues belong to polar regions. The whole-sequence mean would not have revealed the membrane anchor.

## Limitations and biases

> [!warning] What a window average cannot see
> - **Signal peptides and buried segments.** Any long hydrophobic stretch peaks: N-terminal signal peptides, buried helices of soluble proteins. Signal peptides are a known source of errors for topology predictors.[^krogh]
> - **Amphipathic helices.** A helix with one hydrophobic and one polar face averages near zero; its periodic pattern needs the hydrophobic moment ([[Hydrophobic Effect#Advanced (L3)]]).
> - **β barrels.** Membrane β strands alternate lipid-facing and pore-facing residues, so their window average stays modest ([[Membrane Protein#Advanced (L3)]]).
> - **Close helices merge.** Two hydrophobic helices joined by a short loop give one long peak at window 19 (Exercise 4).
> - **Parameters are conventions.** Scale, window and threshold change the calls; the 1.6 threshold belongs to the Kyte-Doolittle scale with window 19.[^kyte]

## Common misconceptions

> [!warning] "Every peak above 1.6 is a transmembrane helix"
> It is a candidate. Signal peptides and buried hydrophobic segments of soluble proteins peak too,[^krogh] and random sequences cross the threshold more often than intuition suggests (Exercise 5).

> [!warning] "The plot gives the topology"
> It gives segments, not sides. The orientation comes from the charges of the loops (positive-inside rule), applied after the hydropathy analysis.[^vonheijne]

> [!warning] "A negative GRAVY means a soluble protein"
> One 20-residue helix in a 400-residue protein shifts the mean by a fraction of a unit (Exercise 2). Use the profile, not the average, to look for membrane segments.

## History and variants

- **1982, Kyte and Doolittle.** The scale and the moving-window plot, with window 19 and threshold 1.6 for membrane-spanning segments.[^kyte]
- **1992, von Heijne.** Hydrophobicity analysis combined with the positive-inside rule to generate and rank all candidate topologies: correct for 23 of 24 bacterial inner-membrane proteins, with 135 transmembrane segments found and one overprediction.[^vonheijne]
- **2001, TMHMM.** A [[Hidden Markov Model]] learns hydrophobic cores, loops and lengths jointly; 97 to 98 % of transmembrane helices predicted correctly, better than 99 % sensitivity and specificity in separating membrane from soluble proteins.[^krogh]

## Advanced (L3)

**A filter view.** The box average multiplies the Fourier component of period $T$ residues by $\frac{\sin(\pi w / T)}{w \sin(\pi / T)}$. With $w = 19$, the period-3.6 signal of an amphipathic helix and the period-2 alternation of a β strand are strongly attenuated, while a hydrophobic block of about 20 residues passes: the window is tuned to exactly one structural feature, and blind to the others by design.

**Calibrating a threshold.** The threshold controls false positives. Under a null model of random sequences, the fraction of proteins with at least one window above $\theta$ can be simulated (Exercise 5); with real proteins, the same calibration uses soluble proteins of known structure. This is the step from a heuristic to a statistical predictor, completed by HMMs that compare the likelihood of membrane and soluble models.[^krogh]

## Exercises

> [!question] Exercise 1 (L2)
> Compute the mean Kyte-Doolittle hydropathy of the windows `LIVAG` and `KDENR` (window 5), and the value plotted at the centre of each. Which residue is each value plotted at in a sequence where `LIVAG` occupies residues 31-35?

> [!success]- Solution
> `LIVAG`: $(3.8 + 4.5 + 4.2 + 1.8 - 0.4)/5 = 13.9/5 = 2.78$. `KDENR`: $(-3.9 - 3.5 - 3.5 - 3.5 - 4.5)/5 = -18.9/5 = -3.78$. Values from the scale.[^kyte] Plotted at the centre: residue 33 (the V).

> [!question] Exercise 2 (L2)
> A soluble protein of 380 residues has a mean hydropathy of −0.5. A 20-residue transmembrane helix with mean 2.5 is added. What is the new whole-sequence mean? What does this say about using GRAVY to find membrane proteins?

> [!success]- Solution
> $\frac{380 \times (-0.5) + 20 \times 2.5}{400} = \frac{-190 + 50}{400} = -0.35$. The mean stays negative and moves by only 0.15: the protein looks "soluble" by its average, yet it is a single-pass membrane protein. The window profile, which shows a peak near 2.5, is the right tool.

> [!question] Exercise 3 (L2)
> Why is the window 19 residues long and not 7 or 41? Use the length of a membrane-spanning helix and the rise of the α helix.

> [!success]- Solution
> A membrane-spanning helix has about 20 hydrophobic residues[^alberts] at 1.5 Å per residue,[^berg] about 30 Å. A window of about the same length gives the highest mean exactly when it covers one such helix. With 7, short hydrophobic patches of soluble proteins reach the same height (more false peaks); with 41, the helix is averaged with polar loops and its peak drops below the threshold. Kyte and Doolittle's choice of 19 matches the helix.[^kyte]

> [!question] Exercise 4 (L3, Python)
> With `hydrophobic_regions`, analyse an invented hairpin of two 19-residue hydrophobic helices joined by a 4-residue loop, with window 19 and with window 9. Explain the difference.

> [!success]- Solution
> ```python
> two = "KDE" + "LLAVIGLFAVLIVAFLAGV" + "NGRD" + "IVALFLGVAIILPFWAVLA" + "KRE"   # invented hairpin, 4-residue loop
> print(hydrophobic_regions(two, 19), hydrophobic_regions(two, 9))
> ```
> ```text
> [(1, 47, 2.99)] [(2, 23, 3.3), (26, 45, 3.2)]
> ```
> Window 19 cannot resolve a 4-residue polar loop between two hydrophobic blocks: every window across the loop still averages above 1.6, and the two helices merge into one 47-residue region. Window 9 separates them (2-23 and 26-45). A 40-residue "helix" is a warning sign: it is more likely two helices than one ([[Membrane Protein#Worked example]]).

> [!question] Exercise 5 (L3, Python)
> Generate 2,000 random sequences of 300 residues with all 20 amino acids equally likely (an invented null model) and count the fraction with at least one window-19 region above 1.6. What does it imply for a genome-wide scan?

> [!success]- Solution
> ```python
> import random
>
> rng = random.Random(1)
> AA = "".join(KD)
> hits = sum(bool(hydrophobic_regions("".join(rng.choice(AA) for _ in range(300)))) for _ in range(2000))
> print("random 300-residue sequences with a region above 1.6:", hits / 2000)
> ```
> ```text
> random 300-residue sequences with a region above 1.6: 0.0865
> ```
> Under this null model, about 9 % of random 300-residue sequences contain a candidate "transmembrane helix". Scanning thousands of soluble proteins with the raw rule therefore produces hundreds of false calls, more for longer proteins (more windows). The uniform composition is a simplification: real proteome composition changes the number, which is why thresholds are calibrated on real soluble proteins, or replaced by likelihood-based models.[^krogh]

## Mastery checklist

- [ ] 1 Recognized: I can say what a hydropathy plot shows and why its peaks suggest membrane segments.
- [ ] 2 Understood: I can explain the scale, the window centring, the window length (19 for membrane helices) and the 1.6 threshold, and what GRAVY does and does not measure.
- [ ] 3 Practiced: I implemented the profile, its NumPy convolution and a region caller, and compared windows on invented sequences.
- [ ] 4 Applied: I plotted real membrane and soluble proteins from UniProt and compared the calls with their annotated transmembrane segments and with a topology predictor.
- [ ] 5 Explained: I can teach the biases (signal peptides, amphipathic helices, β barrels, merged helices), the filter view of the window and how thresholds are calibrated.

## References

[^kyte]: [[Kyte 1982 - A Simple Method for Displaying the Hydropathic Character of a Protein]], Kyte J, Doolittle RF, *Journal of Molecular Biology* 157:105-132: the hydropathy scale, the moving-window average, the comparison with a grand average of sequenced proteins, the 19-residue window and the 1.6 threshold for membrane-spanning segments.
[^vonheijne]: [[von Heijne 1992 - Membrane Protein Structure Prediction]], von Heijne G, *Journal of Molecular Biology* 225:487-494: hydrophobicity analysis and the positive-inside rule; 23 of 24 topologies correct, 135 segments with one overprediction.
[^krogh]: [[Krogh 2001 - Predicting Transmembrane Protein Topology with a Hidden Markov Model]], Krogh A, Larsson B, von Heijne G, Sonnhammer ELL, *Journal of Molecular Biology* 305:567-580: TMHMM accuracy, the effect of signal peptides, 20 to 30 % of genes encoding membrane proteins.
[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of membrane proteins: about 20 hydrophobic residues per transmembrane helix.
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of secondary structure: rise of 1.5 Å per residue in the α helix.
