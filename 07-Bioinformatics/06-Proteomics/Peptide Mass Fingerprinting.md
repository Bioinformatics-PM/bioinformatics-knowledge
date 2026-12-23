---
aliases:
  - PMF
  - Peptide-Mass Fingerprinting
  - Peptide Mass Mapping
  - Empreinte peptidique massique
tags:
  - type/technique
  - domain/bioinformatics
  - domain/chemistry
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Mass Spectrometry]]"
  - "[[Protein]]"
  - "[[Peptide Bond]]"
  - "[[Bottom-Up Proteomics]]"
  - "[[Monoisotopic Mass]]"
  - "[[Mass Spectrum]]"
  - "[[Binomial Distribution]]"
related:
  - "[[Tandem Mass Spectrometry]]"
  - "[[Theoretical Spectrum]]"
  - "[[Peptide-Spectrum Match]]"
  - "[[Target-Decoy Approach]]"
  - "[[Proteome]]"
  - "[[Gel Electrophoresis]]"
  - "[[Post-Translational Modification]]"
projects: []
sources:
  - "[[Pappin 1993 - Rapid Identification of Proteins by Peptide-Mass Fingerprinting]]"
  - "[[Aebersold 2003 - Mass Spectrometry-Based Proteomics]]"
  - "[[Eng 1994 - An Approach to Correlate Tandem Mass Spectral Data of Peptides with Amino Acid Sequences in a Protein Database]]"
  - "[[Biochemistry (Berg)]]"
  - "[[NIST Atomic Weights and Isotopic Compositions]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
  - "[[UniProt]]"
---

# Peptide Mass Fingerprinting

> [!abstract]
> Peptide mass fingerprinting identifies a purified protein by cutting it with a specific protease, weighing the resulting peptides in one mass spectrum, and finding the database protein whose predicted digest explains the most of those masses.

## Purpose

It answers "which protein is this?" for a single protein, such as a band or spot cut out of a gel ([[Gel Electrophoresis]]).[^aebersold] The measured peptide masses are compared with peptide masses computed from a sequence database. In 1993, Pappin and colleagues showed that three or four accurate peptide masses could single out one protein among more than 50,000, faster and with less protein than chemical sequencing.[^pappin] No fragmentation is needed: one survey spectrum suffices.

## Why it matters

- **Database search starts here.** Identification by comparing measured masses with masses predicted from sequences in a database such as [[UniProt]][^uniprot] is the logic of all MS-based protein identification; PMF is its simplest form, with whole peptides instead of fragments ([[Peptide-Spectrum Match]]).
- **Every search parameter appears in it:** the digestion rule, missed cleavages, mass tolerance in ppm, variable modifications, the score and the risk of random matches. Each one later becomes a setting of a database search engine.
- **Its failures explain the field.** PMF breaks on mixtures and on modified or unsequenced proteins; tandem MS of individual peptides, matched to sequence databases, became the way to identify proteins in complex mixtures.[^aebersold][^eng]

## Principle

1. **Specific cleavage.** Trypsin hydrolyzes the peptide bond on the carboxyl side of Lys and Arg,[^berg] so a protein sequence determines its set of peptides ([[Peptide Bond]]; refinements of the rule are in [[Bottom-Up Proteomics]]).
2. **Masses follow from sequence.** A peptide's monoisotopic mass is the sum of its residue masses plus one water ([[Monoisotopic Mass]]); here peptides are listed as singly protonated ions, $[M+H]^+$.
3. **The set of masses is a fingerprint.** Two different proteins rarely share many peptide masses, so a handful of accurate masses can identify one protein in a large database.[^pappin]
4. **Matching, not sequencing.** PMF never reads a sequence: it only checks that observed masses are consistent with a candidate. Its central error is the coincidental match.

## Protocol overview

```mermaid
flowchart LR
    A["Purified protein<br/>(gel band or spot)"] --> B["Trypsin digestion"]
    B --> C["One MS spectrum<br/>of the peptide mixture"]
    C --> D["Peak list:<br/>monoisotopic [M+H]+"]
    E["Protein database"] --> F["In-silico digest<br/>of every entry"]
    D --> G["Match within<br/>tolerance (ppm)"]
    F --> G
    G --> H["Score, rank,<br/>sequence coverage"]
```

## Core (L2)

**In-silico digestion.** Each database protein is cut by the enzyme rule, giving its theoretical peptides and their $[M+H]^+$ masses. Real digests are not ideal ([[Bottom-Up Proteomics]]), so the search also forms peptides spanning $c$ uncut sites (**missed cleavages**), here at most one, and ignores peptides too small to be useful (here below 500 Da).

**Tolerance.** An observed mass $o$ matches a theoretical mass $t$ when $|o - t| \le \delta$. Tolerances are given in parts per million, $\delta = \tau \, t \times 10^{-6}$, so the window widens with mass: 25 ppm is ±0.025 Da at 1000 Da and ±0.05 Da at 2000 Da ([[Mass Spectrometry#Advanced (L3)]]).

**Score.** The simplest score is the number of observed peaks explained by a protein; **sequence coverage**, the fraction of its residues inside matched peptides, is reported beside it. Pappin's MOWSE score refined the count: instead of counting all matches equally, it took into account that peptide masses produced by digestion are not uniformly distributed in the database.[^pappin]

## Advanced (L3)

**Random matches.** Model the observed peaks as falling uniformly over a mass range of width $W$. A protein with $k$ candidate masses, each with a window of width $2\delta$, catches a random peak with probability $p \approx k \cdot 2\delta / W$, and its number of random matches among $n$ peaks is binomial ([[Binomial Distribution]]). With the toy numbers of the Computational representation (14 masses, 25 ppm, 10 peaks), one random match is common (about 420 proteins of a 100,000-entry database would get one by chance), two are rare (about 0.8) and seven are impossible by chance ($2.8 \times 10^{-17}$). A single match is therefore never evidence, and the meaning of a score depends on $k$, $\delta$, $n$ and the database size $N$.

**Mass accuracy is the lever.** $p$ is proportional to the tolerance: halving the ppm error halves the random-match rate of every peak, which compounds over several matches. A tolerance tighter than the instrument's real error loses true matches instead (Exercise 3).

**Peptide masses are not uniform.** Residue masses all lie slightly above whole numbers ([[Monoisotopic Mass]]), so at a given nominal mass, peptide masses crowd into a narrow band of decimals: at 1200 to 1300 Da, 95 % of random peptides fall in a band about 0.26 Da wide (Exercise 4). Within each dalton, real peaks compete for a quarter of the axis, and the uniform model underestimates $p$ about fourfold. MOWSE's frequency weighting answered the same non-uniformity.[^pappin]

**Mixtures and modifications.** With two proteins in the sample, each explains only part of the list, scores split and the combinatorics of assigning peaks to proteins explodes. Allowing variable modifications explains more true peaks but multiplies candidate masses, and with them random matches (Exercise 2). Tandem MS sidesteps both by identifying each peptide on its own spectrum ([[Tandem Mass Spectrometry]], [[Theoretical Spectrum]]).[^aebersold][^eng]

## Data produced

- **Input:** one peak list, $(m/z, \text{intensity})$ pairs reduced to monoisotopic masses ([[Mass Spectrum]]).
- **Output:** a ranked list of proteins with their score, matched peptides, ppm errors and sequence coverage, plus the peaks left unexplained.
- **Error profile:** calibration drift (errors of the same sign), wrong monoisotopic peak (about +1.003 Da), missed cleavages, modifications, peaks from contaminating proteins.

## Analysis

Peak picking and monoisotopic assignment ([[Mass Spectrum]], [[Monoisotopic Mass]]), optional recalibration on confidently matched peaks, in-silico digestion of the database, matching, scoring and ranking. Ambiguous results are confirmed by fragmenting one or two peptides ([[Tandem Mass Spectrometry]]). Statistical control of the identification is developed for MS/MS in [[Target-Decoy Approach]].

## Mathematical representation

- **Digest.** For a protein $P$, enzyme rule $e$ and at most $c$ missed cleavages, $D_{e,c}(P)$ is the multiset of $[M+H]^+$ masses of its peptides, $[M+H]^+ = \sum_i r(a_i) + m_{\mathrm{H_2O}} + m_p$, with $r(a)$ the monoisotopic residue mass of amino acid $a$, $m_{\mathrm{H_2O}} = 18.010565$ Da (from NIST atomic masses)[^nist-aw] and $m_p = 1.007276$ Da the proton mass.[^codata]
- **Error and match.** For an observed mass $o$ and a theoretical mass $t$, the error is $\varepsilon = 10^6 (o - t)/t$ ppm; $o$ matches $P$ if $\exists\, t \in D(P)$ with $|\varepsilon| \le \tau$.
- **Score and coverage.** With observed list $O = \{o_1, \dots, o_n\}$, $s(P) = |\{o \in O : o \text{ matches } P\}|$; coverage $= |\bigcup \text{residues of matched peptides}| / |P|$.
- **Random model.** If $P$ has $k$ masses in a range of width $W$ and $\bar\delta$ is the mean half-window, a random peak matches with $p = 1 - (1 - 2\bar\delta/W)^k \approx 2k\bar\delta/W$. Then $S \sim \mathrm{Bin}(n, p)$ and over a database of $N$ proteins the expected number of proteins scoring at least $s$ by chance is
$$E_s = N \cdot P(S \ge s) = N \sum_{j=s}^{n} \binom{n}{j} p^j (1-p)^{n-j}.$$
  > [!tip] In plain words
  > The number of proteins times the chance that a random one reaches the score, that is, at least $s$ matches out of $n$ peaks. If that chance is 1 in 1,000 and the database holds 20,000 proteins, 20 are expected by luck alone.

## Computational representation

Residue masses below are computed from residue formulas (amino acid minus water)[^berg] and NIST atomic masses,[^nist-aw] as derived in [[Monoisotopic Mass]]. The digestion rule is the textbook one; proteins and peaks are invented.

```python
RESIDUE_MASS = {  # monoisotopic residue masses (Da): residue formulas x NIST atomic masses
    "G": 57.02146, "A": 71.03711, "S": 87.03203, "P": 97.05276, "V": 99.06841,
    "T": 101.04768, "C": 103.00918, "L": 113.08406, "I": 113.08406, "N": 114.04293,
    "D": 115.02694, "Q": 128.05858, "K": 128.09496, "E": 129.04259, "M": 131.04049,
    "H": 137.05891, "F": 147.06841, "R": 156.10111, "Y": 163.06333, "W": 186.07931,
}
WATER, PROTON = 18.010565, 1.007276  # Da


def tryptic_peptides(protein, missed=1):
    """Textbook trypsin rule (cut after every K or R), joining up to `missed` adjacent pieces."""
    pieces, start = [], 0
    for i, aa in enumerate(protein):
        if aa in "KR":
            pieces.append(protein[start:i + 1])
            start = i + 1
    if start < len(protein):
        pieces.append(protein[start:])
    return ["".join(pieces[i:i + k + 1]) for k in range(missed + 1) for i in range(len(pieces) - k)]


def mh(peptide):
    """Monoisotopic mass of the singly protonated peptide, [M+H]+."""
    return sum(RESIDUE_MASS[aa] for aa in peptide) + WATER + PROTON


def ppm(observed, theoretical):
    return (observed - theoretical) / theoretical * 1e6


def pmf_search(peaks, database, tol_ppm=25.0, missed=1, min_mass=500.0):
    """Rank proteins by the number of observed peaks explained by their in-silico digest."""
    results = []
    for name, protein in database.items():
        digest = {pep: mh(pep) for pep in tryptic_peptides(protein, missed) if mh(pep) >= min_mass}
        hits = {peak: pep for peak in peaks for pep, m in digest.items() if abs(ppm(peak, m)) <= tol_ppm}
        results.append((len(hits), name, hits))
    return sorted(results, key=lambda r: -r[0])


def coverage(protein, peptides):
    """Fraction of residues covered by the matched peptides (first occurrence of each)."""
    covered = set()
    for pep in peptides:
        start = protein.find(pep)
        covered.update(range(start, start + len(pep)))
    return len(covered) / len(protein)


DATABASE = {  # invented protein sequences
    "P1": "MSTAEQLKGWVDAFPRNETLYGSIKDHAMLPEVRTSGQWFNKAELVDRYGAPSTHMQKLLEGF",
    "P2": "MADKSLWVEGTPYNRVDSLEGWKAFDQTMPHLSRGNYEAVLPQIRTFSDGKAWCEMLHNPYREVSGLK",
    "P3": "MKTFLAGEPRSVYDNQHWLKEGTAMPSIRDFLNGQEYKAVTWHPDSGLRKMEAQFSNVPDLGYKR",
    "P4": "MPEWNGSLKDQRTHAYVGFEMLKPSDNWAGRIQTVLHESYGKFPAEMDRSLWGTNQKVAEYH",
}
PEAKS = [654.3126, 933.4620, 1045.5600, 1259.6629, 1302.6403,   # invented [M+H]+ peak list
         1318.6261, 1321.6641, 1419.6126, 1530.7400, 2217.0912]

for n_hits, name, hits in pmf_search(PEAKS, DATABASE):
    print(name, n_hits, f"coverage {coverage(DATABASE[name], hits.values()):.0%}")
best = pmf_search(PEAKS, DATABASE)[0][2]
for peak, pep in sorted(best.items()):
    print(f"{peak:10.4f} {pep:20s} {ppm(peak, mh(pep)):+6.1f} ppm")
print("unexplained:", [p for p in PEAKS if p not in best])
```

```text
P2 7 coverage 85%
P4 1 coverage 13%
P1 0 coverage 0%
P3 0 coverage 0%
  654.3126 TFSDGK                 +5.0 ppm
  933.4620 VDSLEGWK               -6.0 ppm
 1259.6629 GNYEAVLPQIR            -9.0 ppm
 1302.6403 AFDQTMPHLSR           +11.0 ppm
 1321.6641 SLWVEGTPYNR            +8.0 ppm
 1419.6126 AWCEMLHNPYR           -12.0 ppm
 2217.0912 VDSLEGWKAFDQTMPHLSR    +7.0 ppm
unexplained: [1045.56, 1318.6261, 1530.74]
```

The random-match model of the Advanced section, for protein P2 (14 candidate masses above 500 Da, spread over about 2000 Da, mean mass about 1200 Da):

```python
from math import comb


def random_match_probability(n_masses, tol_ppm, mass, width):
    """P(a peak placed uniformly over `width` Da lands within tolerance of one of n_masses masses)."""
    window = 2 * mass * tol_ppm * 1e-6
    return 1 - (1 - window / width) ** n_masses


def binomial_tail(n, p, s):
    """P(S >= s) for S ~ Binomial(n, p)."""
    return sum(comb(n, k) * p ** k * (1 - p) ** (n - k) for k in range(s, n + 1))


k = len([pep for pep in tryptic_peptides(DATABASE["P2"]) if mh(pep) >= 500])
p = random_match_probability(k, tol_ppm=25, mass=1200, width=2000)
print(f"{k} candidate masses, p = {p:.2e}")
for s in (1, 2, 7):
    tail = binomial_tail(len(PEAKS), p, s)
    print(f"P(S >= {s}) = {tail:.1e}; expected proteins in a 100,000-entry database: {1e5 * tail:.2g}")
```

```text
14 candidate masses, p = 4.20e-04
P(S >= 1) = 4.2e-03; expected proteins in a 100,000-entry database: 4.2e+02
P(S >= 2) = 7.9e-06; expected proteins in a 100,000-entry database: 0.79
P(S >= 7) = 2.8e-22; expected proteins in a 100,000-entry database: 2.8e-17
```

The database size of 100,000 entries is hypothetical, chosen to show the scale. The middle step of the worked example below shows how a missed-cleavage mass follows from its two parts: the joined peptide has one water and one proton, the two ions have two of each.

## Worked example

> [!example] Identifying an invented protein from ten peaks
> 1. **Digest the database.** P2 (68 residues) gives eight tryptic peptides, and seven more with one missed cleavage; 14 of these weigh at least 500 Da.
> 2. **Match.** Seven of the ten peaks fall within 25 ppm of a P2 peptide, with errors between −12 and +11 ppm and no systematic sign: a plausible calibration.
> 3. **A missed cleavage.** 2217.0912 matches `VDSLEGWKAFDQTMPHLSR`, the two peptides `VDSLEGWK` and `AFDQTMPHLSR` joined: $933.4676 + 1302.6259 - 18.0106 - 1.0073 = 2217.0757$, observed +7 ppm away.
> 4. **A coincidence.** P4 also explains one peak: 933.4620 is −18 ppm from its peptide `SLWGTNQK` (933.4789), a different sequence 0.0113 Da heavier than `VDSLEGWK`. One match is what chance predicts (Advanced section).
> 5. **Leftovers.** 1318.6261 is 15.995 Da above `AFDQTMPHLSR`, the mass of one oxygen atom:[^nist-aw] a hypothesis to test (Exercise 2). The other two peaks stay unexplained.
> 6. **Verdict.** P2, 7 of 10 peaks, 85 % coverage, against at most 1 peak for any other entry. The identification holds; the precise sequence of each peptide remains unproven, and MS/MS of `VDSLEGWK` would confirm it ([[Theoretical Spectrum]]).

## Limitations and biases

> [!warning] When a fingerprint cannot identify
> - **Mixtures:** peaks from several proteins dilute every score and there is no way to tell which peak belongs to which protein.
> - **Database dependence:** a protein absent from the database (unsequenced organism, unannotated isoform or variant) can only be matched wrongly or not at all.
> - **Few peptides:** a small protein, or one with few or badly spaced cleavage sites, offers few masses, and few matches are weak evidence.
> - **Size bias:** a large protein has more candidate masses ($k$), hence more random matches; raw counts favour it.
> - **Same composition, same mass:** permuted sequences (`VDSLEGWK` and `VDSLGEWK`) and Leu/Ile swaps weigh exactly the same, so PMF cannot distinguish them.

## Common misconceptions

> [!warning] "The protein with the most matched peaks is the answer"
> Only if the count is far above what chance gives for that protein's number of masses, the tolerance and the database size. One or two matches occur by chance for hundreds of entries of a large database (Advanced section).

> [!warning] "An unexplained peak means the identification is wrong"
> Noise, contaminants, modified peptides ([[Post-Translational Modification]]) and peptides from other proteins all leave peaks that no candidate explains. What matters is how many peaks the best candidate explains compared with the others, and whether its errors are small and consistent.

> [!warning] "PMF sequences the protein"
> It tests whole-peptide masses against candidates. Any peptide with the same composition would give the same mass; only fragmentation ([[Tandem Mass Spectrometry]]) reads the order of residues.

## History and variants

- **1993: MOWSE.** Pappin, Hojrup and Bleasby described identification by peptide-mass fingerprinting against a peptide-mass database derived from more than 50,000 protein sequences, with the MOWSE score.[^pappin]
- **1994 onwards: fragments.** SEQUEST matched uninterpreted MS/MS spectra to database sequences,[^eng] the approach that made identification in complex mixtures routine ([[Peptide-Spectrum Match]]).[^aebersold]

## Exercises

> [!question] Exercise 1 (L2)
> Compute the $[M+H]^+$ of `TFSDGK` by hand from the residue masses (T 101.04768, F 147.06841, S 87.03203, D 115.02694, G 57.02146, K 128.09496), and its error in ppm for the observed peak 654.3126.

> [!success]- Solution
> Residues: $101.04768 + 147.06841 + 87.03203 + 115.02694 + 57.02146 + 128.09496 = 635.29148$. Add water and a proton: $635.29148 + 18.010565 + 1.007276 = 654.30932$. Error: $10^6 \times (654.3126 - 654.30932)/654.30932 = +5.0$ ppm, as in the code output.

> [!question] Exercise 2 (L3, Python)
> Allow a variable modification of +15.99491 Da (one ¹⁶O atom) on each methionine. Re-run the search at 25 ppm. Which peak becomes explained, and how many candidate masses did each protein gain?

> [!success]- Solution
> ```python
> OXIDATION = 15.99491  # Da: one extra 16O atom (NIST)
>
>
> def digest_with_oxidation(protein, missed=1):
>     """Yield (label, [M+H]+) with 0, 1, ... oxidized methionines per peptide."""
>     for pep in tryptic_peptides(protein, missed):
>         for n_ox in range(pep.count("M") + 1):
>             yield pep + "+Ox" * n_ox, mh(pep) + n_ox * OXIDATION
>
>
> for name, protein in DATABASE.items():
>     masses = {label: m for label, m in digest_with_oxidation(protein) if m >= 500}
>     hits = {peak: label for peak in PEAKS for label, m in masses.items() if abs(ppm(peak, m)) <= 25}
>     print(name, len(masses), "masses,", len(hits), "hits", [h for h in hits.values() if "Ox" in h])
> ```
> Output: `P1 23 masses, 0 hits []`, `P2 21 masses, 8 hits ['AFDQTMPHLSR+Ox']`, `P3 21 masses, 0 hits []`, `P4 22 masses, 1 hits []`. Peak 1318.6261 is now explained, but P2 went from 14 to 21 candidate masses: each variable modification raises $k$, and $p$ with it, for every protein. Modifications are added only when expected.

> [!question] Exercise 3 (L3, Python)
> Re-run `pmf_search` at 50, 25, 10 and 4 ppm. Explain each change, and give the tolerance needed to keep `VDSLEGWK` while rejecting `SLWGTNQK` for the peak at 933.4620.

> [!success]- Solution
> ```python
> for tol in (50, 25, 10, 4):
>     ranking = pmf_search(PEAKS, DATABASE, tol_ppm=tol)
>     print(tol, [(name, n_hits) for n_hits, name, _ in ranking if n_hits])
> print(f"{ppm(933.4620, mh('SLWGTNQK')):+.1f} ppm, {mh('SLWGTNQK') - mh('VDSLEGWK'):.4f} Da")
> ```
> Output: `50 [('P2', 7), ('P4', 1)]`, `25 [('P2', 7), ('P4', 1)]`, `10 [('P2', 5)]`, `4 []`, then `-18.1 ppm, 0.0113 Da`. At 10 ppm the random P4 match disappears, but P2 loses its two true peptides at −12 and +11 ppm; at 4 ppm nothing is left, because the invented errors reach 5 ppm and more. Any tolerance between 6 ppm (the true error) and 18 ppm (the impostor) separates the two peptides at 933; the safe choice follows the instrument's measured accuracy, not the wish to exclude one candidate.

> [!question] Exercise 4 (M1, Python)
> Simulate 20,000 random peptides (6 to 20 uniform random residues), keep those with $[M+H]^+$ between 1200 and 1300 Da, and find the 95 % band of their fractional mass $m - \lfloor m \rfloor$. Recompute $p$ for P2 with an effective width $W$ reduced by that band. What does the result mean for the uniform model?

> [!success]- Solution
> ```python
> import math
> import random
>
> random.seed(1)
> AAS = "GASPVTCLINDQKEMHFRYW"
> fractions = []
> for _ in range(20000):
>     pep = "".join(random.choice(AAS) for _ in range(random.randint(6, 20)))
>     m = mh(pep)
>     if 1200 <= m < 1300:
>         fractions.append(m - math.floor(m))
> fractions.sort()
> low, high = fractions[int(0.025 * len(fractions))], fractions[int(0.975 * len(fractions))]
> print(len(fractions), f"fractional mass 95% band: {low:.2f} to {high:.2f} ({high - low:.2f} Da wide)")
> print(f"p with the band: {random_match_probability(k, 25, 1200, 2000 * (high - low)):.2e}")
> ```
> Output: `1089 fractional mass 95% band: 0.47 to 0.73 (0.26 Da wide)`, then `p with the band: 1.62e-03`. Peptide masses near 1250 Da sit about 0.6 Da above the integer, rarely outside a 0.26 Da band, because every residue mass exceeds its nominal mass by a similar small fraction. Real peaks and candidate masses share that band, so the chance of a coincidence is about four times the uniform estimate (1.62e-03 instead of 4.20e-04). Uniform random-match models are optimistic; empirical null distributions, such as decoy databases, avoid the assumption ([[Target-Decoy Approach]]).

## Mastery checklist

- [ ] 1 Recognized: I can say what PMF measures (peptide masses of one digested protein) and what it outputs (a ranked protein list with coverage).
- [ ] 2 Understood: I can explain the digestion rule, missed cleavages, ppm tolerance, the score and why unexplained peaks are expected.
- [ ] 3 Practiced: I can digest sequences in silico, compute $[M+H]^+$, match with a tolerance and compute the random-match probability, by hand and in Python.
- [ ] 4 Applied: I ran a PMF search on a real MALDI peak list against a UniProt proteome and judged the top hit against the second.
- [ ] 5 Explained: I can explain why PMF fails on mixtures and modified proteins, how tolerance, database size and mass defect change random matches, and why MS/MS replaced it.

## References

[^pappin]: [[Pappin 1993 - Rapid Identification of Proteins by Peptide-Mass Fingerprinting]], *Current Biology* 3(6):327-332 (the method and its name, the MOWSE database and score, identification from three or four masses among more than 50,000 proteins).
[^aebersold]: [[Aebersold 2003 - Mass Spectrometry-Based Proteomics]], *Nature* 422:198-207 (gel-separated proteins identified by mass spectrometry, database identification, MS/MS for complex mixtures).
[^eng]: [[Eng 1994 - An Approach to Correlate Tandem Mass Spectral Data of Peptides with Amino Acid Sequences in a Protein Database]], *Journal of the American Society for Mass Spectrometry* 5:976-989 (SEQUEST: uninterpreted MS/MS spectra matched to database sequences).
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002): specificity of trypsin; amino acid structures, from which residue formulas follow.
[^nist-aw]: [[NIST Atomic Weights and Isotopic Compositions]]: relative atomic masses of ¹H, ¹²C, ¹⁴N, ¹⁶O and ³²S.
[^codata]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA: proton mass (1.007 276 u, rounded).
[^uniprot]: [[UniProt]]: protein sequence database.
