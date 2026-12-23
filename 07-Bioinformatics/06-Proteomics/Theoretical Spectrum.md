---
aliases:
  - Predicted Spectrum
  - Theoretical Fragment Spectrum
  - Spectre théorique
tags:
  - type/algorithm
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Tandem Mass Spectrometry]]"
  - "[[Monoisotopic Mass]]"
  - "[[Mass Spectrum]]"
  - "[[Binary Search]]"
  - "[[Binomial Distribution]]"
related:
  - "[[Peptide-Spectrum Match]]"
  - "[[Target-Decoy Approach]]"
  - "[[De Novo Peptide Sequencing]]"
  - "[[Peptide Mass Fingerprinting]]"
  - "[[Modification Site Localization]]"
projects: []
sources:
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Eng 1994 - An Approach to Correlate Tandem Mass Spectral Data of Peptides with Amino Acid Sequences in a Protein Database]]"
  - "[[Steen 2004 - The ABC's and XYZ's of Peptide Sequencing]]"
  - "[[Roepstorff 1984 - Proposal for a Common Nomenclature for Sequence Ions in Mass Spectra of Peptides]]"
  - "[[Biochemistry (Berg)]]"
  - "[[NIST Atomic Weights and Isotopic Compositions]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
---

# Theoretical Spectrum

> [!abstract]
> A theoretical spectrum is the list of fragment masses a peptide should produce in MS/MS; generating it from the sequence and counting how many observed peaks it explains is the elementary step of every database search.

## Problem

- **Input**: a peptide sequence $a_1 \dots a_n$, a table of residue masses, the ion types (here b and y) and fragment charges to consider, optional modifications (position, mass shift); for the comparison, an observed MS2 peak list $O = \{(m/z, I)\}$ and a tolerance $\delta$.
- **Output**: the sorted list of predicted $m/z$ values with their labels ($b_3$, $y_5$); then the observed peaks matched within $\delta$, and a score: the number of shared peaks, or the fraction of observed intensity explained.
- **Biological use**: deciding which database peptide produced an MS2 spectrum ([[Peptide-Spectrum Match]]), checking a de novo sequence ([[De Novo Peptide Sequencing]]), and annotating spectra.

## Why it matters

- **Database search is "generate and compare".** SEQUEST (1994) converts each database sequence into a predicted fragmentation pattern and scores it against the uninterpreted spectrum.[^eng] That loop (candidates by precursor mass, theoretical spectrum, score) is the core of database search ([[Peptide-Spectrum Match]]).
- **It separates what precursor mass cannot.** `VDSLEGWK` and `VDSLGEWK` have the same composition and mass ([[Peptide Mass Fingerprinting]]), but different fragments.
- **The score needs statistics.** Shared-peak counts depend on tolerance, peak density and peptide length, which is why search results are calibrated with decoys ([[Target-Decoy Approach]]).

## Intuition

Fragments are prefixes and suffixes ([[Tandem Mass Spectrometry]]): a b ion is the mass of the first $i$ residues plus a proton, a y ion the mass of the last $j$ residues plus water and a proton.[^steen] With the cumulative masses of the prefixes, every fragment mass is one subtraction away. Comparing with an observed spectrum is then a merge of two sorted lists of numbers, with a tolerance.

Compeau and Pevzner introduce the same idea on idealized spectra of antibiotic peptides: there the theoretical spectrum contains the integer masses of **all** subpeptides (plus 0 and the full mass), and candidate peptides are compared with the experimental spectrum by the masses they share.[^compeau] Real CID spectra of linear peptides contain mostly prefixes and suffixes, the b and y ions,[^steen] which is the version built here (Exercise 2 compares them).

## Mathematical formulation

Let $r(a)$ be the monoisotopic residue mass of amino acid $a$ (computed from residue formulas[^berg] and NIST atomic masses[^nist-aw], see [[Monoisotopic Mass]]), $\mu_k$ the mass shift of a modification at position $k$ (0 if none), $m_p = 1.007276$ Da[^codata] and $m_{\mathrm{H_2O}} = 18.010565$ Da.

- **Prefix sums.** $P_0 = 0$, $P_i = P_{i-1} + r(a_i) + \mu_i$, for $i = 1, \dots, n$.
- **Theoretical spectrum** for the charge set $Z$:
$$T = \Big\{ \tfrac{P_i + z\,m_p}{z} \;(b_i) ,\; \tfrac{P_n - P_{n-i} + m_{\mathrm{H_2O}} + z\,m_p}{z} \;(y_i) \;:\; 1 \le i \le n-1,\; z \in Z \Big\},$$
with $|T| = 2(n-1)|Z|$ labelled values.
  > [!tip] In plain words
  > The list of all the expected peaks: for each cutting point, the left piece (b) and the right piece (y), at each possible charge. A charge $z$ adds $z$ protons, then divides the mass by $z$, so one piece can appear at several places.
- **Match.** An observed peak $o$ is explained if $\min_{t \in T} |o - t| \le \delta$.
- **Scores.** Shared peak count $S = |\{o \in O : o \text{ explained}\}|$; explained intensity $F = \sum_{o \text{ explained}} I_o / \sum_{o \in O} I_o$.
- **Null model** (Advanced): if $|T|$ windows of width $2\delta$ lie in an $m/z$ range of width $W$, a random peak is explained with probability $p \approx |T| \cdot 2\delta / W$, and $S$ for $m$ unrelated peaks is $\mathrm{Bin}(m, p)$ ([[Binomial Distribution]]).

## Algorithm

```text
THEORETICAL-SPECTRUM(peptide a[1..n], charges Z, shifts mu)
    P[0] <- 0
    for i <- 1 to n: P[i] <- P[i-1] + r(a[i]) + mu[i]
    T <- empty list
    for z in Z:
        for i <- 1 to n-1:
            append ((P[i] + z*m_p) / z, "b_i")
            append ((P[n] - P[n-i] + m_H2O + z*m_p) / z, "y_i")
    return SORT(T)

SHARED-PEAKS(T sorted, O, delta)
    S <- 0
    for each observed (o, I) in O:
        j <- first index with T[j] >= o          (binary search)
        if min(|T[j-1] - o|, |T[j] - o|) <= delta: S <- S + 1
    return S
```

## Complexity

With $n$ residues, $|Z|$ charges and $m$ observed peaks:

| | Time | Space |
|---|---|---|
| Prefix sums | $O(n)$ | $O(n)$ |
| Generate and sort $T$ | $O(n\lvert Z\rvert \log(n\lvert Z\rvert))$ | $O(n\lvert Z\rvert)$ |
| Match with binary search ([[Binary Search]]) | $O(m \log(n\lvert Z\rvert))$ | $O(1)$ extra |
| Match by merging two sorted lists | $O(m + n\lvert Z\rvert)$ after sorting $O$ | $O(1)$ extra |
| Idealized spectrum of all subpeptides | $O(n^2 \log n)$ ($n(n+1)/2 + 1$ masses) | $O(n^2)$ |

A search repeats this for every candidate peptide within the precursor tolerance, so the per-candidate cost is multiplied by the number of spectra and of candidates per spectrum.

## Implementation

```python
from bisect import bisect_left

RESIDUE_MASS = {  # monoisotopic residue masses (Da): residue formulas x NIST atomic masses
    "G": 57.02146, "A": 71.03711, "S": 87.03203, "P": 97.05276, "V": 99.06841,
    "T": 101.04768, "C": 103.00918, "L": 113.08406, "I": 113.08406, "N": 114.04293,
    "D": 115.02694, "Q": 128.05858, "K": 128.09496, "E": 129.04259, "M": 131.04049,
    "H": 137.05891, "F": 147.06841, "R": 156.10111, "Y": 163.06333, "W": 186.07931,
}
WATER, PROTON = 18.010565, 1.007276  # Da


def theoretical_spectrum(peptide, charges=(1,), mods=None):
    """Sorted list of (m/z, label) for the b and y ions of `peptide`.

    mods maps a 0-based position to a mass shift (Da), e.g. {5: 15.99491}.
    """
    mods = mods or {}
    prefix = [0.0]                                   # prefix[i] = mass of the first i residues
    for i, aa in enumerate(peptide):
        prefix.append(prefix[-1] + RESIDUE_MASS[aa] + mods.get(i, 0.0))
    n, total = len(peptide), prefix[-1]
    peaks = []
    for z in charges:
        tag = "" if z == 1 else f"({z}+)"
        for i in range(1, n):
            peaks.append(((prefix[i] + z * PROTON) / z, f"b{i}{tag}"))
            peaks.append(((total - prefix[n - i] + WATER + z * PROTON) / z, f"y{i}{tag}"))
    return sorted(peaks)


def match_peaks(theoretical, observed, tol=0.02):
    """Pair each observed (m/z, intensity) with the nearest theoretical m/z within tol (Da)."""
    mzs = [mz for mz, _ in theoretical]
    matches = []
    for mz_obs, intensity in observed:
        j = bisect_left(mzs, mz_obs)
        best = min((k for k in (j - 1, j) if 0 <= k < len(mzs)), key=lambda k: abs(mzs[k] - mz_obs))
        if abs(mzs[best] - mz_obs) <= tol:
            matches.append((mz_obs, intensity, theoretical[best][1]))
    return matches


def scores(peptide, observed, tol=0.02):
    """Shared peak count and fraction of observed intensity explained."""
    matches = match_peaks(theoretical_spectrum(peptide), observed, tol)
    explained = sum(inten for _, inten, _ in matches) / sum(inten for _, inten in observed)
    return len(matches), round(explained, 2)


OBSERVED = [  # invented MS/MS peak list (m/z, relative intensity) for a precursor at m/z 467.237 (2+)
    (147.1131, 38), (175.0920, 9), (215.1019, 22), (302.1354, 31), (333.1915, 64),
    (390.2141, 100), (415.2181, 27), (458.7660, 7), (519.2570, 72), (544.2621, 18),
    (632.3395, 55), (688.4010, 6), (719.3730, 41), (834.3985, 12), (861.0040, 5),
]
print(theoretical_spectrum("VDSLEGWK")[:4])
for candidate in ("VDSLEGWK", "VDSLGEWK", "VDSIEGWK", "SLWGTNQK"):
    print(candidate, scores(candidate, OBSERVED))
```

```text
[(100.075686, 'b1'), (147.112801, 'y1'), (215.102626, 'b2'), (302.134656, 'b3')]
VDSLEGWK (11, 0.95)
VDSLGEWK (9, 0.71)
VDSIEGWK (11, 0.95)
SLWGTNQK (1, 0.07)
```

## Worked example

> [!example] Scoring four candidates against one invented spectrum
> The precursor is at $m/z$ 467.237 with charge 2, i.e. $[M+H]^+ = 933.47$. Four candidates are tested: the true peptide `VDSLEGWK`, its permutation `VDSLGEWK` (same mass), its Leu → Ile variant `VDSIEGWK` (same mass) and `SLWGTNQK`, a peptide only 0.0113 Da heavier, inside a 25 ppm precursor window (the toy database of [[Peptide Mass Fingerprinting]]).
> 1. **Generate.** `VDSLEGWK` has $n = 8$, so 7 b and 7 y ions at charge 1 (14 values).
> 2. **Match** with $\delta = 0.02$ Da:
> ```python
> for mz, inten, label in match_peaks(theoretical_spectrum("VDSLEGWK"), OBSERVED):
>     print(f"{mz:9.4f} {inten:4d} {label}")
> ```
> ```text
>  147.1131   38 y1
>  215.1019   22 b2
>  302.1354   31 b3
>  333.1915   64 y2
>  390.2141  100 y3
>  415.2181   27 b4
>  519.2570   72 y4
>  544.2621   18 b5
>  632.3395   55 y5
>  719.3730   41 y6
>  834.3985   12 y7
> ```
> 3. **Score.** 11 of 15 observed peaks are explained, 95 % of the intensity; $b_1$, $b_6$ and $b_7$ are predicted but absent, and four small observed peaks are unexplained.
> 4. **Compare.** The permutation `VDSLGEWK` loses exactly the fragments that contain one of the swapped residues but not the other ($b_5$ and $y_3$, the tallest peak): 9 peaks, 71 %. `SLWGTNQK` shares only $y_1$ (every tryptic peptide ending in K has $y_1$ at 147.113). `VDSIEGWK` ties with the true peptide: Leu and Ile give identical theoretical spectra.
>
> ![[theoretical-spectrum-mirror-plot.svg]]

## Limitations

> [!warning] What a shared-peak count ignores
> - **Intensities.** Every predicted peak weighs the same, although real fragment peaks differ in intensity; the explained-intensity fraction is a crude correction.
> - **Ion types.** Only b and y ions at the chosen charges are predicted; other fragment types and peaks from other molecules stay unexplained.[^steen]
> - **Double counting.** Two observed peaks may match the same theoretical peak; scoring unique theoretical matches avoids inflating $S$.
> - **Length and density bias.** Longer peptides have more theoretical peaks and denser spectra have more observed peaks, so random matches grow with both (Advanced section): raw counts are not comparable across peptides.
> - **Isobaric candidates.** Leu/Ile variants, and permutations that preserve the observed fragments, tie.

## Variants and successors

- **Idealized spectra of all subpeptides.** For cyclic antibiotic peptides, Compeau and Pevzner's theoretical spectrum lists the masses of every subpeptide, including those that wrap around the cycle, with integer masses.[^compeau]
- **More ion types and charges.** a ions ($b_i - 27.9949$ Da), doubly charged fragments for multiply charged precursors, modification shifts ([[Modification Site Localization]]).[^roepstorff][^nist-aw]
- **Correlation scores.** SEQUEST ranks candidates with a fast preliminary score and then correlates the observed spectrum with the predicted one (XCorr).[^eng]
- **Statistical scores.** Turning counts or correlations into calibrated probabilities is the subject of [[Peptide-Spectrum Match]] and [[Target-Decoy Approach]].

## Advanced (L3)

**How many matches happen by chance.** With $|T| = 14$ theoretical peaks spread over $W = 900$ $m/z$ units, a tolerance of 0.02 Da covers $14 \times 0.04 / 900 = 0.06\,\%$ of the axis: a random peak is explained with $p \approx 6 \times 10^{-4}$, and 11 random matches out of 15 peaks are impossible. At 0.5 Da, $p$ rises to 1.6 %, and a 200-peak spectrum gets about 3 random matches on average (Exercise 4). A score is only meaningful against the distribution it would have under the null hypothesis that the spectrum does not come from this peptide.

**Empirical nulls.** The binomial model assumes uniform, independent peaks, which real spectra violate (isotope peaks come in groups, [[Mass Spectrum]]). Scoring shuffled or reversed versions of the candidate, which share its mass and composition but not its sequence, gives an empirical null for the same spectrum (Exercise 5): the idea behind [[Target-Decoy Approach]].

## Exercises

> [!question] Exercise 1 (L2)
> By hand, list the b and y ions (charge 1) of the invented tripeptide `GAS` (G 57.02146, A 71.03711, S 87.03203 Da).

> [!success]- Solution
> $b_1 = 57.02146 + 1.00728 = 58.0287$; $b_2 = 57.02146 + 71.03711 + 1.00728 = 129.0658$; $y_1 = 87.03203 + 18.01057 + 1.00728 = 106.0499$; $y_2 = 71.03711 + 87.03203 + 18.01057 + 1.00728 = 177.0870$. Check: $b_1 + y_2 = b_2 + y_1 = 235.1157 = [M+H]^+ + m_p$.

> [!question] Exercise 2 (L2, Python)
> Write `linear_spectrum` returning the sorted integer masses of all contiguous subpeptides plus 0 (nominal residue masses, rounded from the table). Apply it to `NQEL`, then compare the number of values for `VDSLEGWK` with the b/y spectrum.

> [!success]- Solution
> ```python
> INTEGER_MASS = {aa: round(m) for aa, m in RESIDUE_MASS.items()}
>
>
> def linear_spectrum(peptide):
>     """Integer masses of all contiguous subpeptides, plus 0 (idealized spectrum)."""
>     prefix = [0]
>     for aa in peptide:
>         prefix.append(prefix[-1] + INTEGER_MASS[aa])
>     n = len(peptide)
>     return sorted([0] + [prefix[j] - prefix[i] for i in range(n) for j in range(i + 1, n + 1)])
>
>
> print(linear_spectrum("NQEL"), len(linear_spectrum("NQEL")))
> print(len(linear_spectrum("VDSLEGWK")), len(theoretical_spectrum("VDSLEGWK")))
> ```
> Output: `[0, 113, 114, 128, 129, 242, 242, 257, 370, 371, 484] 11`, then `37 14`. The idealized spectrum has $n(n+1)/2 + 1$ values (internal fragments included) and grows quadratically; the b/y spectrum has $2(n-1)$ and grows linearly. Both use the same prefix-sum trick.

> [!question] Exercise 3 (L3, Python)
> Use the `mods` argument to put +15.99491 Da (one ¹⁶O atom) on the Met of the invented peptide `MASK`. Which fragments shift? How many values does the `VDSLEGWK` spectrum have with charges 1 and 2, and what does that do to random matches?

> [!success]- Solution
> ```python
> ox = theoretical_spectrum("MASK", mods={0: 15.99491})
> print([(round(mz, 4), lab) for mz, lab in ox if lab in ("b1", "b2", "y3")])
> print(len(theoretical_spectrum("VDSLEGWK", charges=(1, 2))))
> ```
> Output: `[(148.0427, 'b1'), (219.0798, 'b2'), (305.1819, 'y3')]`, then `28`. Every b ion contains the Met and shifts by 15.995; $y_3$ (`ASK`) does not. Adding charge 2 doubles $|T|$ from 14 to 28, which doubles $p$: more ion types explain more real peaks and more noise alike.

> [!question] Exercise 4 (L3, Python)
> With the null model $p = |T| \cdot 2\delta/W$ ($|T| = 14$, $W = 900$), compute the expected random matches and $P(S \ge s)$ for: 15 peaks at $\delta = 0.02$ Da ($s = 11$); 15 peaks at 0.5 Da ($s = 3$); 200 peaks at 0.5 Da ($s = 11$).

> [!success]- Solution
> ```python
> from math import comb
>
>
> def tail(n, p, s):
>     return sum(comb(n, k) * p ** k * (1 - p) ** (n - k) for k in range(s, n + 1))
>
>
> n_theo, width = len(theoretical_spectrum("VDSLEGWK")), 900.0
> for tol, n_obs, s in ((0.02, 15, 11), (0.5, 15, 3), (0.5, 200, 11)):
>     p = min(1.0, n_theo * 2 * tol / width)
>     print(f"tol {tol} Da, {n_obs} peaks: p = {p:.4f}, expected random matches {n_obs * p:.2f}, "
>           f"P(S >= {s}) = {tail(n_obs, p, s):.1e}")
> ```
> Output: `tol 0.02 Da, 15 peaks: p = 0.0006, expected random matches 0.01, P(S >= 11) = 7.4e-33`; `tol 0.5 Da, 15 peaks: p = 0.0156, expected random matches 0.23, P(S >= 3) = 1.5e-03`; `tol 0.5 Da, 200 peaks: p = 0.0156, expected random matches 3.11, P(S >= 11) = 3.4e-04`. The same count of 11 is overwhelming in a clean, accurate spectrum and only moderately surprising in a dense, low-accuracy one, before even multiplying by the number of candidates tried.

> [!question] Exercise 5 (M1, Python)
> Build an empirical null: shuffle the first seven residues of `VDSLEGWK` 1000 times (keeping the C-terminal K so that every decoy still looks tryptic), score each decoy against `OBSERVED`, and compare with the true score of 11.

> [!success]- Solution
> ```python
> import random
> from collections import Counter
>
> random.seed(7)
> decoy_scores = []
> for _ in range(1000):
>     core = list("VDSLEGW")
>     random.shuffle(core)
>     decoy_scores.append(scores("".join(core) + "K", OBSERVED)[0])
> print(max(decoy_scores), sum(s >= 11 for s in decoy_scores))
> print(sorted(Counter(decoy_scores).items()))
> ```
> Output: `9 0`, then `[(1, 670), (2, 200), (3, 50), (4, 52), (5, 13), (6, 9), (7, 3), (8, 2), (9, 1)]`. Most decoys share only $y_1$ (the K), but a few reach 7 to 9 because they keep long runs of the true order. No decoy reaches 11, so the target score lies beyond the whole null sample (empirical $p < 1/1000$). Decoys of the same composition are a fairer null than the uniform model, which is the reasoning of [[Target-Decoy Approach]] applied to one spectrum.

## Mastery checklist

- [ ] 1 Recognized: I can say what a theoretical spectrum contains (b and y ion $m/z$ values) and what it is compared with.
- [ ] 2 Understood: I can derive b and y masses from prefix sums, explain the match tolerance and the shared-peak score, and its biases.
- [ ] 3 Practiced: I can implement generation and matching with prefix sums and binary search, with modifications and charges, and test it on toy spectra.
- [ ] 4 Applied: I scored real MS2 spectra from a public run against candidate peptides from a FASTA database and compared my best match with a search engine's.
- [ ] 5 Explained: I can explain why raw shared-peak counts need a null distribution, how tolerance and spectrum density change it, and how decoys provide it.

## References

[^compeau]: [[Bioinformatics Algorithms (Compeau)]], 3rd ed. (2018), treatment of antibiotic (cyclopeptide) sequencing: theoretical spectra of linear and cyclic peptides from subpeptide masses, comparison with experimental spectra.
[^eng]: [[Eng 1994 - An Approach to Correlate Tandem Mass Spectral Data of Peptides with Amino Acid Sequences in a Protein Database]], *Journal of the American Society for Mass Spectrometry* 5:976-989 (SEQUEST: predicted fragmentation patterns of database sequences matched to uninterpreted MS/MS spectra; preliminary score and cross-correlation).
[^steen]: [[Steen 2004 - The ABC's and XYZ's of Peptide Sequencing]], *Nature Reviews Molecular Cell Biology* 5:699-711 (b and y fragment ions, other fragment types).
[^roepstorff]: [[Roepstorff 1984 - Proposal for a Common Nomenclature for Sequence Ions in Mass Spectra of Peptides]], *Biomedical Mass Spectrometry* 11:601 (a, b and y ion nomenclature).
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002): amino acid structures, from which residue formulas follow.
[^nist-aw]: [[NIST Atomic Weights and Isotopic Compositions]]: relative atomic masses of ¹H, ¹²C, ¹⁴N, ¹⁶O and ³²S.
[^codata]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA: proton mass (1.007 276 u, rounded).
