---
aliases:
  - Monoisotopic Peptide Mass
  - Peptide Mass
  - Residue Mass
  - Masse monoisotopique
tags:
  - type/concept
  - domain/bioinformatics
  - domain/chemistry
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Isotope]]"
  - "[[Mole]]"
  - "[[Amino Acid]]"
  - "[[Peptide Bond]]"
  - "[[Binomial Distribution]]"
  - "[[Mass Spectrometry]]"
  - "[[Bottom-Up Proteomics]]"
related:
  - "[[Mass Spectrum]]"
  - "[[Peptide Mass Fingerprinting]]"
  - "[[Theoretical Spectrum]]"
  - "[[Peptide-Spectrum Match]]"
  - "[[Post-Translational Modification]]"
  - "[[Label-Based Quantification]]"
  - "[[Floating-Point Arithmetic]]"
projects: []
sources:
  - "[[NIST Atomic Weights and Isotopic Compositions]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
  - "[[Murray 2013 - Definitions of Terms Relating to Mass Spectrometry]]"
  - "[[Steen 2004 - The ABC's and XYZ's of Peptide Sequencing]]"
  - "[[Biochemistry (Berg)]]"
  - "[[Zhang 2013 - Protein Analysis by Shotgun-Bottom-Up Proteomics]]"
---

# Monoisotopic Mass

> [!abstract]
> The monoisotopic mass of a peptide is the mass of the molecule built only from the lightest, most abundant isotope of each element: the sum of its residue masses plus one water, the number every peptide search compares with the first peak of an isotope cluster.

## Definition

The **monoisotopic mass** of a molecule is its mass calculated with the mass of the most abundant isotope of each element.[^murray] For the elements of peptides (H, C, N, O, S) the most abundant isotope is also the lightest ([[Isotope]]),[^nist-aw] so the monoisotopic molecule is the lightest member of its isotope cluster and gives its first peak.[^steen] For a linear peptide $a_1 \dots a_n$,

$$M = \sum_{i=1}^{n} R(a_i) + m(\mathrm{H_2O}),$$

where the **residue mass** $R(a)$ is the mass of amino acid $a$ minus one water, lost in forming each [[Peptide Bond]].

> [!tip] In plain words
> Add up the masses of the amino acids as they are inside the chain, then add one water: the H and the OH left at the two ends. Forming a chain of $n$ amino acids loses $n - 1$ waters, so one of the $n$ remains.

## Why it matters

- **The first filter of every search.** A [[Peptide-Spectrum Match]] only scores candidates whose computed $M$ falls within a tolerance (a few ppm) of the measured precursor mass ([[Mass Spectrometry]]).
- **Fingerprints and ladders.** [[Peptide Mass Fingerprinting]] compares lists of peptide masses; a [[Theoretical Spectrum]] is a list of partial sums of residue masses.
- **Modifications are mass shifts.** Carbamidomethylation, phosphorylation and heavy-isotope labels are added to $M$ as fixed or variable deltas ([[Post-Translational Modification]], [[Label-Based Quantification]]).
- **Wrong conventions cost whole daltons.** Forgetting the water, mixing average and monoisotopic masses, or taking the wrong isotope peak shifts $M$ by 1 to 18 Da, far outside any ppm tolerance.

## Core (L2)

### Residue masses

Residue formulas follow from the amino acid structures ([[Amino Acid]]) minus H₂O;[^berg] masses follow from the NIST atomic masses of ¹H, ¹²C, ¹⁴N, ¹⁶O and ³²S.[^nist-aw] The average column uses NIST isotopic compositions instead (Computational representation).

| Residue | Formula | Monoisotopic (Da) | Average (Da) |
|---|---|---:|---:|
| G Gly | C₂H₃NO | 57.02146 | 57.0514 |
| A Ala | C₃H₅NO | 71.03711 | 71.0780 |
| S Ser | C₃H₅NO₂ | 87.03203 | 87.0774 |
| P Pro | C₅H₇NO | 97.05276 | 97.1154 |
| V Val | C₅H₉NO | 99.06841 | 99.1313 |
| T Thr | C₄H₇NO₂ | 101.04768 | 101.1040 |
| C Cys | C₃H₅NOS | 103.00918 | 103.1428 |
| L Leu, I Ile | C₆H₁₁NO | 113.08406 | 113.1579 |
| N Asn | C₄H₆N₂O₂ | 114.04293 | 114.1028 |
| D Asp | C₄H₅NO₃ | 115.02694 | 115.0876 |
| Q Gln | C₅H₈N₂O₂ | 128.05858 | 128.1294 |
| K Lys | C₆H₁₂N₂O | 128.09496 | 128.1725 |
| E Glu | C₅H₇NO₃ | 129.04259 | 129.1142 |
| M Met | C₅H₉NOS | 131.04049 | 131.1960 |
| H His | C₆H₇N₃O | 137.05891 | 137.1395 |
| F Phe | C₉H₉NO | 147.06841 | 147.1742 |
| R Arg | C₆H₁₂N₄O | 156.10111 | 156.1859 |
| Y Tyr | C₉H₉NO₂ | 163.06333 | 163.1736 |
| W Trp | C₁₁H₁₀N₂O | 186.07931 | 186.2103 |

Water: 18.010565 Da monoisotopic. The termini of a peptide add one H (N-terminus) and one OH (C-terminus): together, one water.

### Four masses of one molecule

| Mass | Definition | `LEDAVK` | `GQSLFDNYRPEVTAAGLK` |
|---|---|---:|---:|
| Nominal | sum of integer mass numbers of the lightest isotopes | 673 | 1964 |
| Monoisotopic | every atom its lightest isotope | 673.3647 | 1964.9956 |
| Average | every atom its abundance-weighted mean mass | 673.7567 | 1966.1582 |
| Most abundant | the tallest peak of the cluster | M | M+1 |

The average mass describes the population of molecules, not any molecule; the monoisotopic and most-abundant masses are masses of real molecules ([[Isotope#Monoisotopic and average mass]]). Peptides of the invented protein of [[Bottom-Up Proteomics]], computed below.

### Isotope patterns

The cluster above the monoisotopic peak comes from molecules carrying heavy isotopes: ¹³C dominates, which gives the binomial picture of [[Isotope]], but ²H, ¹⁵N, ¹⁷O, ¹⁸O and ³⁴S contribute too. Convolving the isotope distributions of all atoms gives the full pattern (Computational representation). Sulfur stands out: ³⁴S (4.25 %) sits 2 Da above ³²S,[^nist-aw] so a Met or Cys raises the M+2 peak (0.140 for `DGSWIEQHMK` versus 0.124 for the sulfur-free `DGSWIEQHLK`). The peak spacing on the $m/z$ axis, $1.003355/z$, gives the charge, and $M = z(m/z - m_p)$ gives back the neutral mass, with $m_p = 1.007276$ Da[^nist] ([[Mass Spectrometry#Core (L2)]]). For `LEDAVK`: $m/z$ 674.3719 (1+), 337.6896 (2+), 225.4622 (3+).

![[peptide-protein-isotope-masses.svg]]

Panel A: by about 2 kDa the M+1 peak of a peptide is already taller than the monoisotopic peak. Panel B: for a 32.6 kDa protein (invented) the monoisotopic peak is about $10^{-8}$ of the tallest one, invisible: intact proteins are characterized by their average or most-abundant mass.

## Advanced (L3)

**Mass defect.** Isotopic masses are not integers ([[Isotope]]): ¹H weighs 1.00783 (+0.0078), ¹⁴N +0.0031, ¹⁶O −0.0051, ³²S −0.0279, ¹²C exactly 12.[^nist-aw] Peptides contain many hydrogens, so their monoisotopic mass exceeds the nominal mass by about $5 \times 10^{-4}$ of the mass (Exercise 3): +0.36 for `LEDAVK`, +1.00 for `GQSLFDNYRPEVTAAGLK`. Rounding a monoisotopic mass therefore gives the wrong nominal mass above about 1 kDa.

**Mass coincidences.** Mass cannot separate everything. Leu and Ile have the same formula; Gly-Gly has exactly the formula of Asn (C₄H₆N₂O₂), and Ala-Gly that of Gln (Exercise 2). Gln and Lys differ by 0.0364 Da: 18 ppm of a 2 kDa precursor, which a 5 ppm measurement separates and a 20 ppm one does not. Any permutation of a sequence has the same mass. Precursor mass narrows candidates; fragments decide ([[Tandem Mass Spectrometry]]).

**Fixed and variable modifications.** If cysteines are alkylated with iodoacetamide (ICH₂CONH₂) during sample preparation,[^zhang] the thiol hydrogen is replaced by CH₂CONH₂, a net gain of C₂H₃NO: +57.02146 Da, exactly the formula of a glycine residue. A fixed modification is added to every residue of its type; a variable one, such as phosphorylation (+79.96633 Da, HPO₃),[^berg] is tried with and without at each site, multiplying candidates ([[Modification Site Localization]]).

**Isotope errors.** If the instrument picks M+1 as the precursor, the computed mass is 1.00336 Da too high, hundreds of ppm off; searches can test $M - 1.00336$ Da as well ([[Mass Spectrometry#Advanced (L3)]]).

## Mathematical representation

- **Masses of a formula.** For a molecule with $n_e$ atoms of element $e$, isotopes $k$ of mass $m_{e,k}$ and abundance $a_{e,k}$ (lightest isotope $k = 0$): monoisotopic $M = \sum_e n_e m_{e,0}$; average $\bar M = \sum_e n_e \sum_k a_{e,k} m_{e,k}$; nominal $M_{\mathrm{nom}} = \sum_e n_e A_{e,0}$, with $A_{e,0}$ the mass number (integer) of the lightest isotope.
- **Peptide.** $M(a_1 \dots a_n) = \sum_i R(a_i) + m(\mathrm{H_2O})$, with $R(a) = M(\text{amino acid } a) - m(\mathrm{H_2O})$. A modification of formula change $\Delta$ adds $M(\Delta)$ (negative for losses).
- **Ion.** $m/z = (M + z\,m_p)/z$, inverted as $M = z(m/z - m_p)$.
- **Isotope pattern.** With $\nu_{e,k}$ the number of extra neutrons of isotope $k$, the generating function
$$G(x) = \prod_e \Big(\sum_k a_{e,k}\, x^{\nu_{e,k}}\Big)^{n_e}$$
has $P(\mathrm{M}{+}j)$ as the coefficient of $x^j$: each multiplication of polynomials is a convolution. For carbon alone it reduces to the [[Binomial Distribution]].
  > [!tip] In plain words
  > Each atom is a bracket that lists its possible isotopes with their chances. Multiplying all the brackets goes through every combination, and the power of $x$ counts the extra neutrons: the number in front of $x^2$ is the chance of 2 extra neutrons.
- **Mass defect.** $\delta = M - M_{\mathrm{nom}}$; for the peptides here $\delta / M \approx 4.5$ to $5.2 \times 10^{-4}$.

## Computational representation

Element tables are (mass, abundance) pairs from NIST,[^nist-aw] residue formulas are tuples, and masses are sums. The isotope pattern is computed by repeated convolution, truncated at M+$k_{\max}$ (cost $O(N k_{\max}^2)$ for $N$ atoms, enough for peptides).

```python
from collections import Counter

# NIST: (relative atomic mass, isotopic composition), lightest isotope first
ISOTOPES = {
    "H": [(1.00782503223, 0.999885), (2.01410177812, 0.000115)],
    "C": [(12.0, 0.9893), (13.00335483507, 0.0107)],
    "N": [(14.00307400443, 0.99636), (15.00010889888, 0.00364)],
    "O": [(15.99491461957, 0.99757), (16.99913175650, 0.00038), (17.99915961286, 0.00205)],
    "S": [(31.9720711744, 0.9499), (32.9714589098, 0.0075), (33.967867004, 0.0425), (35.96708071, 0.0001)],
}
PROTON = 1.007276   # Da (CODATA, rounded)

# Residue = amino acid minus H2O, as numbers of (C, H, N, O, S)
RESIDUE_FORMULA = {
    "G": (2, 3, 1, 1, 0), "A": (3, 5, 1, 1, 0), "S": (3, 5, 1, 2, 0), "P": (5, 7, 1, 1, 0),
    "V": (5, 9, 1, 1, 0), "T": (4, 7, 1, 2, 0), "C": (3, 5, 1, 1, 1), "L": (6, 11, 1, 1, 0),
    "I": (6, 11, 1, 1, 0), "N": (4, 6, 2, 2, 0), "D": (4, 5, 1, 3, 0), "Q": (5, 8, 2, 2, 0),
    "K": (6, 12, 2, 1, 0), "E": (5, 7, 1, 3, 0), "M": (5, 9, 1, 1, 1), "H": (6, 7, 3, 1, 0),
    "F": (9, 9, 1, 1, 0), "R": (6, 12, 4, 1, 0), "Y": (9, 9, 1, 2, 0), "W": (11, 10, 2, 1, 0),
}
WATER = Counter({"H": 2, "O": 1})


def formula(peptide: str) -> Counter:
    """Elemental formula of a linear peptide: its residues plus one water."""
    f = Counter(WATER)
    for aa in peptide:
        f.update(dict(zip("CHNOS", RESIDUE_FORMULA[aa])))
    return +f   # drop zero counts


def mono_mass(f: Counter) -> float:
    return sum(n * ISOTOPES[el][0][0] for el, n in f.items())


def avg_mass(f: Counter) -> float:
    return sum(n * sum(m * a for m, a in ISOTOPES[el]) for el, n in f.items())


def nominal_mass(f: Counter) -> int:
    return sum(n * round(ISOTOPES[el][0][0]) for el, n in f.items())


def mz(mass: float, z: int) -> float:
    """m/z of the protonated ion [M + zH]z+."""
    return (mass + z * PROTON) / z


def isotope_pattern(f: Counter, kmax: int = 6) -> list[float]:
    """P(M+k), k = 0..kmax: convolve the isotope distribution of every atom (nominal resolution)."""
    total = [1.0] + [0.0] * kmax
    for el, n in f.items():
        m0 = ISOTOPES[el][0][0]
        atom = [0.0] * (kmax + 1)
        for m, a in ISOTOPES[el]:
            if round(m - m0) <= kmax:
                atom[round(m - m0)] += a
        for _ in range(n):
            total = [sum(total[i] * atom[k - i] for i in range(k + 1)) for k in range(kmax + 1)]
    return total


RES_MONO = {aa: mono_mass(Counter(dict(zip("CHNOS", f)))) for aa, f in RESIDUE_FORMULA.items()}
print({aa: round(m, 5) for aa, m in RES_MONO.items()})
for pep in ("LEDAVK", "DGSWIEQHMK", "GQSLFDNYRPEVTAAGLK"):
    f = formula(pep)
    pat = isotope_pattern(f, 4)
    print(pep, "".join(f"{el}{f[el]}" for el in "CHNOS" if f[el]),
          f"nominal {nominal_mass(f)}  mono {mono_mass(f):.4f}  avg {avg_mass(f):.4f}",
          "| m/z z=1..3", [round(mz(mono_mass(f), z), 4) for z in (1, 2, 3)],
          "| isotopes", [round(p / max(pat), 3) for p in pat])
for pep in ("DGSWIEQHMK", "DGSWIEQHLK"):                 # with and without sulfur
    print(pep, "P(M+k):", [round(p, 3) for p in isotope_pattern(formula(pep), 3)])
```

```text
{'G': 57.02146, 'A': 71.03711, 'S': 87.03203, 'P': 97.05276, 'V': 99.06841, 'T': 101.04768, 'C': 103.00918, 'L': 113.08406, 'I': 113.08406, 'N': 114.04293, 'D': 115.02694, 'Q': 128.05858, 'K': 128.09496, 'E': 129.04259, 'M': 131.04049, 'H': 137.05891, 'F': 147.06841, 'R': 156.10111, 'Y': 163.06333, 'W': 186.07931}
LEDAVK C29H51N7O11 nominal 673  mono 673.3647  avg 673.7567 | m/z z=1..3 [674.3719, 337.6896, 225.4622] | isotopes [1.0, 0.349, 0.082, 0.014, 0.002]
DGSWIEQHMK C53H79N15O17S1 nominal 1229  mono 1229.5499  avg 1230.3515 | m/z z=1..3 [1230.5572, 615.7822, 410.8572] | isotopes [1.0, 0.651, 0.289, 0.096, 0.025]
GQSLFDNYRPEVTAAGLK C87H136N24O28 nominal 1964  mono 1964.9956  avg 1966.1582 | m/z z=1..3 [1966.0029, 983.5051, 656.0058] | isotopes [0.948, 1.0, 0.577, 0.238, 0.078]
DGSWIEQHMK P(M+k): [0.484, 0.315, 0.14, 0.046]
DGSWIEQHLK P(M+k): [0.503, 0.33, 0.124, 0.034]
```

Residue masses are computed once and then summed for every candidate peptide; the atom-by-atom convolution is fine for peptides but slow for whole proteins. Production tools ship their own element tables, and representative isotopic compositions vary in nature,[^nist-aw] so average masses may differ between tools in the fourth decimal.

## Worked example

> [!example] The mass of `LEDAVK` by hand
> 1. **Residues** (table): L 113.08406 + E 129.04259 + D 115.02694 + A 71.03711 + V 99.06841 + K 128.09496 = 655.35407 Da.
> 2. **Termini**: + 18.01056 (water) gives $M = 673.36463$ Da (the code, with unrounded residue masses, gives 673.36466: rounding each term to 5 decimals costs a few $10^{-5}$ Da).
> 3. **Nominal mass**: $C_{29}H_{51}N_7O_{11}$ gives $29 \times 12 + 51 \times 1 + 7 \times 14 + 11 \times 16 = 673$; the defect is +0.365 Da, from 51 hydrogens ($51 \times 0.00783 = 0.399$) partly offset by 11 oxygens ($11 \times -0.00509 = -0.056$) and 7 nitrogens (+0.022).
> 4. **Ions and pattern**: the 2+ ion appears at $(673.36466 + 2 \times 1.007276)/2 = 337.6896$, with isotope peaks $1.003355/2 = 0.5017$ apart and heights 1 : 0.35 : 0.08 (monoisotopic tallest, as expected for 29 carbons).

## Common misconceptions

> [!warning] "A peptide's mass is the sum of its residue masses"
> Residues are amino acids minus water; the chain still carries one H at the N-terminus and one OH at the C-terminus. Forgetting them puts every mass 18.011 Da too low (Exercise 1).

> [!warning] "The monoisotopic peak is the tallest peak"
> Only for small peptides. Around 2 kDa the M+1 peak overtakes it, and for proteins the monoisotopic peak vanishes (figure).

> [!warning] "An exact mass identifies a peptide"
> All permutations of a sequence, Leu/Ile swaps, GG for N and AG for Q give identical masses (Exercise 2). Mass narrows the candidates; fragmentation decides.

## Exercises

> [!question] Exercise 1 (L2)
> Compute the monoisotopic mass of the tetrapeptide `GASP` from the residue table, then the value you would get by forgetting the termini.

> [!success]- Solution
> $57.02146 + 71.03711 + 87.03203 + 97.05276 = 312.14336$; plus water, $M = 330.15393$ Da. Without the water the mass is 18.011 Da too low.
>
> ```python
> print("GASP", round(mono_mass(formula("GASP")), 4), round(sum(RES_MONO[a] for a in "GASP"), 4))
> ```
>
> ```text
> GASP 330.1539 312.1434
> ```

> [!question] Exercise 2 (L3, Python)
> Find every pair of residues whose combined formula equals the formula of a single residue. Compute the Gln-Lys mass difference and the ppm accuracy needed to separate them in a 2,000 Da peptide.

> [!success]- Solution
> ```python
> by_formula = {}
> for aa, fml in RESIDUE_FORMULA.items():
>     by_formula.setdefault(fml, []).append(aa)
> pairs = set()
> for a in RESIDUE_FORMULA:
>     for b in RESIDUE_FORMULA:
>         fml = tuple(x + y for x, y in zip(RESIDUE_FORMULA[a], RESIDUE_FORMULA[b]))
>         if fml in by_formula:
>             pairs.add(("".join(sorted(a + b)), tuple(by_formula[fml])))
> print(sorted(pairs), "K - Q:", round(RES_MONO["K"] - RES_MONO["Q"], 5))
> ```
>
> ```text
> [('AG', ('Q',)), ('GG', ('N',))] K - Q: 0.03639
> ```
>
> Gly-Gly is isobaric with Asn and Ala-Gly (or Gly-Ala) with Gln: exactly, not approximately, so no accuracy separates them; only fragments that break between the two residues do. Gln and Lys differ by 0.03639 Da, that is $10^6 \times 0.03639/2000 = 18$ ppm at 2,000 Da: a 5 ppm measurement separates them, a 20 ppm one does not.

> [!question] Exercise 3 (L3, Python)
> Using the invented protein of [[Bottom-Up Proteomics]], compute the monoisotopic and nominal masses of its N-terminal fragments of 5 to 57 residues. From which mass does rounding the monoisotopic mass give the wrong nominal mass?

> [!success]- Solution
> ```python
> PROT = "MSGRLEDAVKTWCHEMPKGQSLFDNYRPEVTAAGLKDGSWIEQHMKKFLNECPTVAR"   # invented
> for n in (5, 10, 15, 18, 20, 30, 57):
>     fml = formula(PROT[:n])
>     mass = mono_mass(fml)
>     print(n, round(mass, 4), nominal_mass(fml), round(mass) - nominal_mass(fml), f"defect/mass {(mass - nominal_mass(fml)) / mass * 1e4:.2f} x 1e-4")
> ```
>
> ```text
> 5 562.2897 562 0 defect/mass 5.15 x 1e-4
> 10 1104.5597 1104 1 defect/mass 5.07 x 1e-4
> 15 1760.7974 1760 1 defect/mass 4.53 x 1e-4
> 18 2116.9856 2116 1 defect/mass 4.66 x 1e-4
> 20 2302.0657 2301 1 defect/mass 4.63 x 1e-4
> 30 3522.6483 3521 2 defect/mass 4.68 x 1e-4
> 57 6534.1592 6531 3 defect/mass 4.83 x 1e-4
> ```
>
> With a defect of about $5 \times 10^{-4}$ per dalton, the defect passes 0.5 Da near 1,000 Da: from there, rounding is off by one, by two near 3,000 Da. Nominal masses must be computed from formulas, never by rounding. Conversely, the narrow range of $\delta/M$ is a check: a "peptide" whose mass defect is far outside it is probably not a peptide.

> [!question] Exercise 4 (L3, Python)
> For N-terminal fragments of the invented protein, find the shortest one whose M+1 peak is taller than its monoisotopic peak. Compare its carbon count with the carbon-only estimate of [[Isotope]] (93 carbons).

> [!success]- Solution
> ```python
> for n in range(5, 30):
>     iso = isotope_pattern(formula(PROT[:n]), 2)
>     if iso[1] > iso[0]:
>         fml = formula(PROT[:n])
>         print("first n with M+1 > M:", n, "carbons", fml["C"], "mass", round(mono_mass(fml), 1))
>         break
> ```
>
> ```text
> first n with M+1 > M: 17 carbons 84 mass 1988.9
> ```
>
> With all elements counted, M+1 overtakes M at 84 carbons, earlier than the 93 of the carbon-only binomial: ¹⁵N, ²H and ¹⁷O add to M+1. For this protein's fragments the crossover lies near 2 kDa, as in panel A of the figure.

## Mastery checklist

- [ ] 1 Recognized: I can define monoisotopic, average, nominal and most-abundant mass, and residue mass.
- [ ] 2 Understood: I can explain why a peptide mass adds one water, why the cluster has several peaks, and why the monoisotopic peak fades with size.
- [ ] 3 Practiced: I can compute residue and peptide masses from NIST atomic masses, isotope patterns by convolution and $m/z$ values, by hand and in Python.
- [ ] 4 Applied: I checked the precursor masses of identified peptides from a public search result against my own computation, including fixed carbamidomethylation.
- [ ] 5 Explained: I can teach mass defects, isobaric residue combinations, isotope errors and why mass alone never identifies a peptide.

## References

[^murray]: [[Murray 2013 - Definitions of Terms Relating to Mass Spectrometry]], *Pure and Applied Chemistry* 85:1515-1609 (IUPAC definition of monoisotopic mass).
[^nist-aw]: [[NIST Atomic Weights and Isotopic Compositions]]: relative atomic masses and isotopic compositions of H, C, N, O and S isotopes; representative compositions vary in nature.
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA: proton mass (1.007 276 u, rounded).
[^steen]: [[Steen 2004 - The ABC's and XYZ's of Peptide Sequencing]], *Nature Reviews Molecular Cell Biology* 5:699-711 (monoisotopic mass and isotope distributions of peptides).
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), amino acid structures, formation of the peptide bond, and protein phosphorylation (transfer of a phosphoryl group).
[^zhang]: [[Zhang 2013 - Protein Analysis by Shotgun-Bottom-Up Proteomics]], *Chemical Reviews* 113:2343-2394 (reduction and alkylation of cysteines in sample preparation).
