---
aliases:
  - MS/MS
  - Tandem MS
  - MS2
  - Peptide Fragmentation
  - Spectrométrie de masse en tandem
tags:
  - type/concept
  - domain/bioinformatics
  - domain/chemistry
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Mass Spectrometry]]"
  - "[[Peptide Bond]]"
  - "[[Amino Acid]]"
  - "[[Monoisotopic Mass]]"
  - "[[Mass Spectrum]]"
  - "[[Bottom-Up Proteomics]]"
related:
  - "[[Theoretical Spectrum]]"
  - "[[Peptide Mass Fingerprinting]]"
  - "[[Peptide-Spectrum Match]]"
  - "[[De Novo Peptide Sequencing]]"
  - "[[Modification Site Localization]]"
  - "[[Post-Translational Modification]]"
  - "[[Data-Independent Acquisition]]"
projects: []
sources:
  - "[[Steen 2004 - The ABC's and XYZ's of Peptide Sequencing]]"
  - "[[Roepstorff 1984 - Proposal for a Common Nomenclature for Sequence Ions in Mass Spectra of Peptides]]"
  - "[[Aebersold 2003 - Mass Spectrometry-Based Proteomics]]"
  - "[[Eng 1994 - An Approach to Correlate Tandem Mass Spectral Data of Peptides with Amino Acid Sequences in a Protein Database]]"
  - "[[Biochemistry (Berg)]]"
  - "[[NIST Atomic Weights and Isotopic Compositions]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
---

# Tandem Mass Spectrometry

> [!abstract]
> Tandem mass spectrometry selects one peptide ion, breaks it and weighs the pieces; because peptides break mostly at their peptide bonds, the pieces form two ladders, b ions growing from the N-terminus and y ions from the C-terminus, whose steps are residue masses that spell the sequence.

## Definition

**Tandem mass spectrometry (MS/MS)** chains two mass analyses with a fragmentation step between them: ions of one $m/z$, the **precursor**, are isolated, activated (in collision-induced dissociation, CID, by collisions with gas) and broken, and the $m/z$ of the **fragment ions** is recorded in an MS2 spectrum.[^aebersold][^steen] Peptide fragments are named by the nomenclature of Roepstorff and Fohlman: **a, b, c** ions keep the N-terminus, **x, y, z** ions keep the C-terminus, and the subscript counts the residues the fragment contains.[^roepstorff]

## Why it matters

- **Identification in shotgun proteomics is MS2 matching.** Each MS2 spectrum is compared with the fragment masses predicted for candidate database peptides, the approach introduced by SEQUEST ([[Theoretical Spectrum]], [[Peptide-Spectrum Match]]).[^eng]
- **Order, not just composition.** A precursor mass fixes the composition only; `VDSLEGWK` and `VDSLGEWK` weigh the same ([[Peptide Mass Fingerprinting]]). Fragment masses tell them apart.
- **Modifications are localized in fragments.** A mass shift appears in exactly the fragments that contain the modified residue ([[Modification Site Localization]], Exercise 4).
- **Sequences can be read without a database** from the ladders ([[De Novo Peptide Sequencing]]).

## Core (L2)

### Where a peptide breaks

Each residue contributes three backbone bonds: Cα–C, C–N (the [[Peptide Bond]]) and N–Cα. Breaking one splits the ion into an N-terminal and a C-terminal piece; only the piece that keeps a charge is detected. Breaking Cα–C gives a/x pairs, C–N gives b/y, N–Cα gives c/z.[^roepstorff] Low-energy CID breaks mainly the peptide bonds, so CID spectra of peptides are dominated by **b and y ions**.[^steen]

![[peptide-backbone-fragment-ions.svg]]

A spectrum is a population average: it sums the fragments of many copies of the precursor, broken at different bonds, which together cover most positions.[^steen] The b ions form one ladder, the y ions another.

### Masses of b and y ions

For a peptide $a_1 a_2 \dots a_n$ with monoisotopic residue masses $r(a)$ ([[Monoisotopic Mass]]), singly charged fragments weigh[^steen]

$$b_i = \sum_{k=1}^{i} r(a_k) + m_p, \qquad y_j = \sum_{k=n-j+1}^{n} r(a_k) + m_{\mathrm{H_2O}} + m_p,$$

with $m_p = 1.007276$ Da the proton mass[^codata] and $m_{\mathrm{H_2O}} = 18.010565$ Da.[^nist-aw] The y ion carries the C-terminal OH and an extra H on its new amino end, hence the water; the b ion carries only its residues and the charging proton.

> [!tip] In plain words
> Cut the chain at one place. The b ion is the left piece: its residues and one proton. The y ion is the right piece: its residues, one water and one proton. Moving the cut by one place changes the mass by exactly one residue.

- **Ladders.** $b_{i+1} - b_i = r(a_{i+1})$: the b series reads the sequence from N to C. $y_{j+1} - y_j = r(a_{n-j})$: the y series, read by increasing $m/z$, reads it from C to N.
- **Complementarity.** The two pieces of one cleavage together hold the whole peptide and two protons: $b_i + y_{n-i} = [M+H]^+ + m_p$. A pair of peaks summing to this value is a b/y pair, which helps assign peaks to a series.
- **Charges.** An ion carrying $z$ protons appears at $m/z = (\text{neutral fragment mass} + z\,m_p)/z$. A doubly charged precursor shares its two protons between its two pieces, so its fragments are singly charged, or one is doubly charged and its partner neutral and invisible.

### A fragment table

The invented tryptic peptide `VDSLEGWK` (the toy protein P2 of [[Peptide Mass Fingerprinting]]) gives the table below (Computational representation). Row $i$ shows $b_i$ and the y ion that starts at residue $i$.

| $i$ | residue | $b_i$ | $y_{n-i+1}$ |
|---:|:---:|---:|---:|
| 1 | V | 100.0757 | |
| 2 | D | 215.1026 | 834.3992 |
| 3 | S | 302.1347 | 719.3723 |
| 4 | L | 415.2187 | 632.3402 |
| 5 | E | 544.2613 | 519.2562 |
| 6 | G | 601.2828 | 390.2136 |
| 7 | W | 787.3621 | 333.1921 |
| 8 | K | | 147.1128 |

## Advanced (L3)

**Masses that look alike.** Leu and Ile are isomers,[^berg] with identical residue masses, so no fragment mass separates them. Two residues can also mimic one: Gly-Gly has the composition of Asn (C₄H₆N₂O₂) and Ala-Gly that of Gln (C₅H₈N₂O₂), so a missing fragment between two Gly is indistinguishable from an Asn. Lys and Gln differ by only 0.0364 Da: separating them needs fragment masses accurate to tens of ppm (Exercise 5).

**Gaps and other ions.** When fragments are missing, a gap spans two or more residues and only their summed mass is known, in any order. Spectra also contain fragments outside the b and y series and peaks from other molecules.[^steen] An a ion, for example, is a b ion that has lost its carbonyl: $a_i = b_i - m_{\mathrm{CO}}$, 27.9949 Da lighter.[^roepstorff][^nist-aw]

**Modifications shift sub-ladders.** A modification of mass $\delta$ on residue $k$ adds $\delta$ to $b_i$ for $i \ge k$ and to $y_j$ for $j \ge n - k + 1$, and leaves the other fragments unchanged. The boundary between shifted and unshifted fragments locates the modified residue ([[Post-Translational Modification]], [[Modification Site Localization]]).

**From ladders to algorithms.** Two routes turn a spectrum into a sequence. A database search predicts the ladders of every candidate peptide with the right precursor mass and scores them against the spectrum ([[Theoretical Spectrum]], [[Peptide-Spectrum Match]]).[^eng] De novo sequencing links peaks whose differences are residue masses into a spectrum graph and finds the best path ([[De Novo Peptide Sequencing]]). The ladder reading in the worked example is the hand version of the second route.

## Mathematical representation

- **Prefix masses.** $P_0 = 0$, $P_i = \sum_{k \le i} r(a_k)$; the neutral peptide mass is $M = P_n + m_{\mathrm{H_2O}}$.
- **Fragments at charge $z$.** $b_i^{(z)} = (P_i + z\,m_p)/z$ for $i = 1, \dots, n-1$, and $y_j^{(z)} = (P_n - P_{n-j} + m_{\mathrm{H_2O}} + z\,m_p)/z$ for $j = 1, \dots, n-1$: $2(n-1)$ b and y ions per charge state.
- **Complementarity.** $b_i^{(1)} + y_{n-i}^{(1)} = M + 2m_p$ for every $i$.
- **Ladders.** $b_{i+1} - b_i = r(a_{i+1})$ and $y_{j+1} - y_j = r(a_{n-j})$, at charge 1.
- **Modification** $\delta$ at position $k$: $b_i \mapsto b_i + \delta$ iff $i \ge k$; $y_j \mapsto y_j + \delta$ iff $j \ge n-k+1$.

## Computational representation

Residue masses are computed from residue formulas[^berg] and NIST atomic masses[^nist-aw] ([[Monoisotopic Mass]]).

```python
RESIDUE_MASS = {  # monoisotopic residue masses (Da): residue formulas x NIST atomic masses
    "G": 57.02146, "A": 71.03711, "S": 87.03203, "P": 97.05276, "V": 99.06841,
    "T": 101.04768, "C": 103.00918, "L": 113.08406, "I": 113.08406, "N": 114.04293,
    "D": 115.02694, "Q": 128.05858, "K": 128.09496, "E": 129.04259, "M": 131.04049,
    "H": 137.05891, "F": 147.06841, "R": 156.10111, "Y": 163.06333, "W": 186.07931,
}
WATER, PROTON = 18.010565, 1.007276  # Da


def b_ion(peptide, i, z=1):
    """m/z of b_i: the first i residues plus z protons."""
    return (sum(RESIDUE_MASS[aa] for aa in peptide[:i]) + z * PROTON) / z


def y_ion(peptide, j, z=1):
    """m/z of y_j: the last j residues plus water plus z protons."""
    return (sum(RESIDUE_MASS[aa] for aa in peptide[-j:]) + WATER + z * PROTON) / z


def precursor_mz(peptide, z):
    return (sum(RESIDUE_MASS[aa] for aa in peptide) + WATER + z * PROTON) / z


peptide = "VDSLEGWK"           # invented tryptic peptide
n = len(peptide)
print(" i  aa       b_i    y_(n-i+1)")
for i, aa in enumerate(peptide, start=1):
    b = f"{b_ion(peptide, i):9.4f}" if i < n else "        -"
    y = f"{y_ion(peptide, n - i + 1):9.4f}" if i > 1 else "        -"
    print(f"{i:2d}  {aa}  {b}  {y}")
precursor = precursor_mz(peptide, 1)
print(f"[M+H]+ {precursor:.4f}  [M+2H]2+ {precursor_mz(peptide, 2):.4f}")
print("b_i + y_(n-i) - [M+H]+ =", {round(b_ion(peptide, i) + y_ion(peptide, n - i) - precursor, 6) for i in range(1, n)})
```

```text
 i  aa       b_i    y_(n-i+1)
 1  V   100.0757          -
 2  D   215.1026   834.3992
 3  S   302.1347   719.3723
 4  L   415.2187   632.3402
 5  E   544.2613   519.2562
 6  G   601.2828   390.2136
 7  W   787.3621   333.1921
 8  K          -   147.1128
[M+H]+ 933.4676  [M+2H]2+ 467.2374
b_i + y_(n-i) - [M+H]+ = {1.007276}
```

Reading a ladder is the reverse operation: name the residue whose mass equals each gap.

```python
def read_ladder(peaks, tol=0.01):
    """Name the residue (or residues of equal mass) matching each gap between consecutive peaks."""
    steps = []
    for low, high in zip(peaks, peaks[1:]):
        gap = high - low
        names = [aa for aa, m in RESIDUE_MASS.items() if abs(m - gap) <= tol]
        steps.append((round(gap, 4), "/".join(names) or "?"))
    return steps


y_peaks = [147.1131, 333.1915, 390.2141, 519.2570, 632.3395, 719.3730, 834.3985]  # invented y ladder
print(read_ladder(y_peaks))
print(f"y1 - H2O - H+ = {y_peaks[0] - WATER - PROTON:.4f}")
b1 = precursor + PROTON - y_peaks[-1]
print(f"b1 = [M+H]+ + H+ - y7 = {b1:.4f}, residue {b1 - PROTON:.4f}")
```

```text
[(186.0784, 'W'), (57.0226, 'G'), (129.0429, 'E'), (113.0825, 'L/I'), (87.0335, 'S'), (115.0255, 'D')]
y1 - H2O - H+ = 128.0953
b1 = [M+H]+ + H+ - y7 = 100.0764, residue 99.0691
```

## Worked example

> [!example] Reading a peptide from its y ladder (invented peaks)
> An MS2 spectrum of a precursor at $m/z$ 467.2374 (2+, so $[M+H]^+ = 2 \times 467.2374 - 1.0073 = 933.4675$) contains the series 147.1131, 333.1915, 390.2141, 519.2570, 632.3395, 719.3730, 834.3985.
> 1. **First peak.** $147.1131 - 18.0106 - 1.0073 = 128.0953$: Lys (128.0950), not Gln (128.0586), so this is $y_1$ of a peptide ending in K, as a tryptic peptide should.
> 2. **Gaps.** 186.078 (W), 57.023 (G), 129.043 (E), 113.083 (L or I), 87.034 (S), 115.026 (D).
> 3. **Orientation.** These are y ions, so the gaps read from the C-terminus: K, W, G, E, L/I, S, D. Reversed: `D S L/I E G W K` from N to C, missing the first residue.
> 4. **The last residue from complementarity.** $b_1 = [M+H]^+ + m_p - y_7 = 100.076$, a residue of 99.069 Da: Val.
> 5. **Result.** `V D S (L/I) E G W K`. Mass spectrometry cannot decide between `VDSLEGWK` and `VDSIEGWK`; a database lookup, or an orthogonal method, can.

## Common misconceptions

> [!warning] "y₁ is the first residue of the peptide"
> Subscripts count residues from the terminus the fragment keeps.[^roepstorff] $y_1$ contains the **last** residue, and the y ladder, read by increasing $m/z$, spells the sequence backwards.

> [!warning] "Each molecule breaks at every peptide bond"
> A b/y pair is the two halves of one broken bond; the ladder is assembled from many copies of the precursor broken at different places.[^steen] That is why some positions have no fragment and the intensities vary along the ladder.

> [!warning] "A mass difference identifies one residue"
> Leu and Ile share one mass, Gly-Gly equals Asn and Ala-Gly equals Gln. Lys and Gln differ by 0.036 Da and are separated only with accurate fragment masses.

> [!warning] "A missing fragment means a residue is missing"
> A missing peak leaves a gap equal to the sum of the residues it spans. The precursor mass still accounts for every residue.

## Exercises

> [!question] Exercise 1 (L2)
> Compute $b_2$ and $y_1$ of `VDSLEGWK` by hand (V 99.06841, D 115.02694, K 128.09496 Da).

> [!success]- Solution
> $b_2 = 99.06841 + 115.02694 + 1.007276 = 215.1026$. $y_1 = 128.09496 + 18.010565 + 1.007276 = 147.1128$. Both agree with the fragment table.

> [!question] Exercise 2 (L2)
> Using complementarity only, predict $y_5$ of `VDSLEGWK` from $b_3 = 302.1347$ and $[M+H]^+ = 933.4676$.

> [!success]- Solution
> $n = 8$, so $b_3$ pairs with $y_5$: $y_5 = 933.4676 + 1.0073 - 302.1347 = 632.3402$, the table value. Pairs of peaks summing to $[M+H]^+ + m_p$ separate b ions from y ions in an unlabelled spectrum.

> [!question] Exercise 3 (L2)
> At which $m/z$ would $y_6$ of `VDSLEGWK` appear with two charges? Why can a fragment of the 2+ precursor not carry three?

> [!success]- Solution
> The neutral $y_6$ fragment weighs $719.3723 - 1.0073 = 718.3650$ Da, so $y_6^{2+}$ is at $(718.3650 + 2 \times 1.0073)/2 = 360.1898$. The precursor carries two protons in all, shared between the two pieces: a fragment can carry at most two.

> [!question] Exercise 4 (L3, Python)
> The phosphoryl group HPO₃ is added to Ser in protein phosphorylation.[^berg] Compute its mass from NIST atomic masses (³¹P = 30.97376199842 Da),[^nist-aw] list the b and y fragments of `VDSLEGWK` that shift when S3 is phosphorylated, and give the shifted $b_3$.

> [!success]- Solution
> ```python
> HPO3 = 1.00782503223 + 30.97376199842 + 3 * 15.99491461957   # NIST atomic masses
> site = 3                                                      # S3, 1-based
>
>
> def is_shifted(series, index, length=len(peptide)):
>     """Does fragment b_index or y_index contain the residue at `site`?"""
>     return index >= site if series == "b" else index >= length - site + 1
>
>
> print(f"HPO3 = {HPO3:.4f} Da")
> print("shifted:", [f"b{i}" for i in range(1, n) if is_shifted("b", i)],
>       [f"y{j}" for j in range(1, n) if is_shifted("y", j)])
> print(f"b3 {b_ion(peptide, 3):.4f} -> {b_ion(peptide, 3) + HPO3:.4f}; y5 unchanged {y_ion(peptide, 5):.4f}")
> ```
> Output: `HPO3 = 79.9663 Da`, then `shifted: ['b3', 'b4', 'b5', 'b6', 'b7'] ['y6', 'y7']`, then `b3 302.1347 -> 382.1010; y5 unchanged 632.3402`. Observing an unshifted $b_2$ and a shifted $b_3$ places the phosphate on residue 3; had it been on D2, $b_2$ would shift too.

> [!question] Exercise 5 (L3, Python)
> Compute the mass differences between Gly-Gly and Asn, Ala-Gly and Gln, and Lys and Gln. For the last pair, how many ppm apart are two fragments differing by K versus Q at $m/z$ 300 and 1000, and what resolving power $m/\Delta m$ does that require?

> [!success]- Solution
> ```python
> pairs = {"GG vs N": (2 * RESIDUE_MASS["G"], RESIDUE_MASS["N"]),
>          "AG vs Q": (RESIDUE_MASS["A"] + RESIDUE_MASS["G"], RESIDUE_MASS["Q"]),
>          "K vs Q": (RESIDUE_MASS["K"], RESIDUE_MASS["Q"])}
> for name, (m1, m2) in pairs.items():
>     print(f"{name}: difference {abs(m1 - m2):.5f} Da")
> delta = RESIDUE_MASS["K"] - RESIDUE_MASS["Q"]
> for mz in (300, 1000):
>     print(f"m/z {mz}: {delta / mz * 1e6:.0f} ppm apart, resolving power needed ~ {mz / delta:,.0f}")
> ```
> Output: `GG vs N: difference 0.00001 Da`, `AG vs Q: difference 0.00001 Da`, `K vs Q: difference 0.03638 Da`, then `m/z 300: 121 ppm apart, resolving power needed ~ 8,246` and `m/z 1000: 36 ppm apart, resolving power needed ~ 27,488`. The first two differences are rounding of the 5-decimal table: the compositions are identical, so no instrument separates them. Lys (C₆H₁₂N₂O) and Gln (C₅H₈N₂O₂) have different compositions, so separating them is a question of mass accuracy, easier on light fragments than on heavy ones ([[Mass Spectrometry#Advanced (L3)]]).

## Mastery checklist

- [ ] 1 Recognized: I can say what MS/MS does (isolate, fragment, measure) and name the b and y ions.
- [ ] 2 Understood: I can explain which bond gives which ion pair, the b and y mass formulas, complementarity, and why the y ladder reads backwards.
- [ ] 3 Practiced: I can compute a fragment table, read a sequence from a ladder and locate a modification from shifted fragments, by hand and in Python.
- [ ] 4 Applied: I annotated the b and y ions of a real MS2 spectrum from a public dataset with a search result.
- [ ] 5 Explained: I can explain isobaric ambiguities (L/I, GG/N, AG/Q), gaps, other ion types and how ladders feed database search and de novo sequencing.

## References

[^steen]: [[Steen 2004 - The ABC's and XYZ's of Peptide Sequencing]], *Nature Reviews Molecular Cell Biology* 5:699-711 (fragmentation of peptides in tandem MS, b and y ions, reading sequence from fragment spectra).
[^roepstorff]: [[Roepstorff 1984 - Proposal for a Common Nomenclature for Sequence Ions in Mass Spectra of Peptides]], *Biomedical Mass Spectrometry* 11:601 (a, b, c and x, y, z ions; subscripts).
[^aebersold]: [[Aebersold 2003 - Mass Spectrometry-Based Proteomics]], *Nature* 422:198-207 (tandem MS: precursor selection, collision-induced fragmentation, fragment spectra).
[^eng]: [[Eng 1994 - An Approach to Correlate Tandem Mass Spectral Data of Peptides with Amino Acid Sequences in a Protein Database]], *Journal of the American Society for Mass Spectrometry* 5:976-989 (database sequences converted into predicted fragment patterns and matched to MS/MS spectra).
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002): amino acid structures (Leu and Ile as isomers, residue formulas), protein phosphorylation.
[^nist-aw]: [[NIST Atomic Weights and Isotopic Compositions]]: relative atomic masses of ¹H, ¹²C, ¹⁴N, ¹⁶O, ³¹P and ³²S.
[^codata]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA: proton mass (1.007 276 u, rounded).
