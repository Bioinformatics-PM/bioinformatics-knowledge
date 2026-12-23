---
aliases:
  - Motif Logo
  - Logo
  - Logo de séquence
tags:
  - type/concept
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Shannon Entropy]]"
  - "[[Sequence Motif]]"
  - "[[Multiple Sequence Alignment]]"
  - "[[Logarithm]]"
related:
  - "[[Position Weight Matrix]]"
  - "[[Kullback-Leibler Divergence]]"
  - "[[Transcription Factor]]"
  - "[[Motif Finding]]"
  - "[[Maximum A Posteriori Estimation]]"
projects: []
sources:
  - "[[Schneider 1990 - Sequence Logos - A New Way to Display Consensus Sequences]]"
  - "[[Crooks 2004 - WebLogo - A Sequence Logo Generator]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
---

# Sequence Logo

> [!abstract]
> A sequence logo draws an aligned motif as stacks of letters: each stack is as tall as the information of its position in bits, and each letter as tall as its share of that information, so one picture shows the consensus, the alternatives and how conserved every position is.

## Definition

A **sequence logo** displays a set of aligned sequences (binding sites, an [[Multiple Sequence Alignment|MSA]] of a family) as one stack of letters per position. The total height of the stack at position $\ell$ is its **information content** $R(\ell)$ in bits, the maximum uncertainty minus the observed [[Shannon Entropy|entropy]] (minus a small-sample correction), and each letter's height is its frequency times $R(\ell)$. The most frequent letter is drawn on top.[^schneider] Logos were introduced by Schneider and Stephens in 1990 to show in one graphic the consensus sequence, the relative frequency of each letter and the information content of every position.[^schneider]

## Why it matters

- **The standard face of a motif.** Transcription factor binding preferences and the output of motif discovery are published as logos ([[Transcription Factor]], [[Motif Finding]]).[^compeau]
- **Quality control.** A logo shows at a glance whether a discovered motif has strong positions or is a smear of weak ones, and whether it is palindromic, gapped or shifted.
- **Conservation in families.** A logo of an MSA highlights invariant and variable positions of a protein or RNA family ([[Multiple Sequence Alignment]]).
- **Quantitative.** Summed over positions, $R$ gives the information of a site, which bounds how specific a [[Position Weight Matrix]] built from the same sites can be.

## Core (L2)

### Building a logo

For each position $\ell$ of $n$ aligned sequences:

1. **Frequencies**: $f(b, \ell)$ = share of sequences with letter $b$ at $\ell$.
2. **Entropy**: $H(\ell) = -\sum_b f(b, \ell) \log_2 f(b, \ell)$ bits.
3. **Information**: $R(\ell) = \log_2 |\Sigma| - (H(\ell) + e(n))$, where $\log_2 |\Sigma|$ is 2 bits for DNA and $\log_2 20 \approx 4.32$ bits for proteins, and $e(n)$ is a small-sample correction (below).[^schneider]
4. **Draw**: stack the letters with heights $f(b, \ell)\, R(\ell)$, the most frequent on top.[^schneider]

![[sequence-logo-anatomy.svg]]

Reading the four invented columns: an invariant column is a single letter 2 bits tall; a column split equally between two bases carries 1 bit, shown as two half-height letters; a column dominated by one base (70 %) carries 0.64 bits; a nearly uniform column is almost invisible. A short stack is not a missing position but an unconstrained one.

The toy transcription factor motif, drawn with pseudocounts, looks like this:

![[toy-motif-sequence-logo.svg]]

### Small samples overstate conservation

The entropy computed from observed frequencies (the plug-in estimate) is biased downward: with few sequences, chance makes columns look purer than they are, so information is overestimated. WebLogo applies a small-sample correction by default and notes that the bias is significant when an alignment has fewer than about 20 nucleotide or 40 protein sequences.[^crooks] A first-order approximation of the bias, for a column with $s$ possible letters, is

$$e(n) \approx \frac{s - 1}{2 n \ln 2} \text{ bits},$$

> [!tip] In plain words
> The larger the alphabet and the fewer the sequences, the larger the overestimate. Twice as many sequences halve it. The $\ln 2$, about 0.69, only converts the result into bits.

0.22 bits for 10 DNA sequences, 1.37 bits for 10 protein sequences. The simulation below checks it. Subtracting such a correction can make a logo built from very few sequences flat.[^schneider]

## Advanced (L3)

- **Information is relative to a background.** $R = \log_2 |\Sigma| - H$ is the relative entropy of the column against a **uniform** background ([[Kullback-Leibler Divergence]]). In a genome with biased composition, a conserved G is stronger evidence than a conserved A; logos computed against the genome's composition change heights position by position, and should say so.
- **Corrections differ between tools.** The original correction subtracts an expected bias;[^schneider] later WebLogo versions add pseudocounts proportional to the background, which smooth small samples and vanish for large ones.[^crooks] Pseudocounts are a prior ([[Maximum A Posteriori Estimation]]): the toy logo above (pseudocount 0.5) and the plug-in values of the code below differ by 0.2 to 0.74 bits per column for the same ten sites.
- **What a logo cannot show.** Each column is summarized separately, so dependencies between positions (AT or TA but never AA or TT) are invisible, exactly as in a [[Position Weight Matrix]]. A logo also hides the number of sequences behind it unless error bars are drawn; WebLogo can draw bars of twice the correction.[^crooks]
- **Total information and search.** The sum of $R(\ell)$ over a site is the information needed to pick sites out of random sequence: a site carrying $R$ bits is expected by chance about once every $2^R$ positions under the uniform model, which is why short motifs match genomes so often ([[Transcription Factor#Advanced (L3)]]).

## Mathematical representation

Let $\Sigma$ be the alphabet ($s = |\Sigma|$), $n$ the number of aligned sequences, $n_{b,\ell}$ the count of letter $b$ at position $\ell$ and $f(b,\ell) = n_{b,\ell}/n$.

$$H(\ell) = -\sum_{b \in \Sigma} f(b,\ell) \log_2 f(b,\ell), \qquad R(\ell) = \log_2 s - \big(H(\ell) + e(n)\big), \qquad h(b,\ell) = f(b,\ell)\, R(\ell).$$

> [!tip] In plain words
> Measure how mixed the column is ($H$), then subtract it, with the correction, from the maximum possible: this is the height $R$ of the stack. Each letter takes a part equal to its frequency. Uncorrected, an all-A DNA column is an A of 2 bits.

$0 \le H(\ell) \le \log_2 s$, so without correction $0 \le R(\ell) \le \log_2 s$. The information of a site of width $w$ is $R_{\text{site}} = \sum_{\ell=1}^{w} R(\ell)$.

**Bias of the plug-in entropy.** A second-order expansion of $-\sum_b \hat f_b \log_2 \hat f_b$ around the true frequencies, with $\operatorname{Var}(\hat f_b) = f_b(1 - f_b)/n$, gives $E[\hat H] \approx H - \frac{s' - 1}{2n \ln 2}$, where $s'$ is the number of letters with non-zero probability; using $s' = s$ gives the correction $e(n)$ above, valid for $n$ large compared with $s$.

## Computational representation

A logo is a list of stacks, each a list of (letter, height) pairs from bottom to top; drawing libraries take exactly this, or a frequency matrix from which they compute it. The code computes the stacks of the toy sites with and without correction, then measures the bias by simulation.

```python
import math
import random
from collections import Counter

SITES = ["ATGACGTA", "ATGACGTC", "GTGACGTA", "ATGACGCA", "ATGACTTA",   # invented sites of the
         "CTGACGTA", "ATGACGTA", "ATTACGTA", "TTGACGTG", "ATGACGTA"]   # Transcription Factor note
BASES = "ACGT"


def entropy(freqs) -> float:
    return -sum(f * math.log2(f) for f in freqs if f > 0)


def small_sample_correction(n: int, s: int = 4) -> float:
    """First-order bias of the plug-in entropy, (s - 1) / (2 n ln 2) bits (large-n approximation)."""
    return (s - 1) / (2 * n * math.log(2))


def logo_stacks(sites: list[str], correct: bool = True):
    """For each column: stack height R and letter heights f(b) * R, smallest letter first."""
    n, stacks = len(sites), []
    for column in zip(*sites):
        f = {b: column.count(b) / n for b in BASES}
        e = small_sample_correction(n) if correct else 0.0
        R = max(0.0, math.log2(len(BASES)) - (entropy(f.values()) + e))
        letters = sorted(((b, f[b] * R) for b in BASES if f[b] > 0), key=lambda x: x[1])
        stacks.append((R, letters))
    return stacks


for correct in (False, True):
    stacks = logo_stacks(SITES, correct)
    print("corrected" if correct else "plug-in  ", [round(R, 2) for R, _ in stacks],
          "total", round(sum(R for R, _ in stacks), 2))
R, letters = logo_stacks(SITES, correct=False)[0]
print("column 1 letters (bottom to top):", [(b, round(h, 3)) for b, h in letters])
print("e(10) =", round(small_sample_correction(10), 3), "bits; protein e(10) =",
      round(small_sample_correction(10, 20), 3))

# bias of the plug-in information content: a column with true frequencies (0.7, 0.1, 0.1, 0.1)
random.seed(1)
true_p = {"A": 0.7, "C": 0.1, "G": 0.1, "T": 0.1}
true_R = 2 - entropy(true_p.values())
print(f"true R = {true_R:.3f} bits")
for n in (5, 10, 20, 50, 200):
    reps = 20000
    total = 0.0
    for _ in range(reps):
        sample = Counter(random.choices(BASES, weights=[true_p[b] for b in BASES], k=n))
        total += 2 - entropy(c / n for c in sample.values())
    print(f"n = {n:>3}: mean plug-in R = {total / reps:.3f}, excess {total / reps - true_R:.3f}, "
          f"approximation {small_sample_correction(n):.3f}")
```

Output:

```text
plug-in   [0.64, 2.0, 1.53, 2.0, 2.0, 1.53, 1.53, 1.08] total 12.31
corrected [0.43, 1.78, 1.31, 1.78, 1.78, 1.31, 1.31, 0.86] total 10.58
column 1 letters (bottom to top): [('C', 0.064), ('G', 0.064), ('T', 0.064), ('A', 0.45)]
e(10) = 0.216 bits; protein e(10) = 1.371
true R = 0.643 bits
n =   5: mean plug-in R = 1.104, excess 0.460, approximation 0.433
n =  10: mean plug-in R = 0.892, excess 0.249, approximation 0.216
n =  20: mean plug-in R = 0.766, excess 0.122, approximation 0.108
n =  50: mean plug-in R = 0.691, excess 0.048, approximation 0.043
n = 200: mean plug-in R = 0.655, excess 0.012, approximation 0.011
```

The approximation tracks the true excess closely from $n = 20$ on and underestimates it slightly for very small samples, where higher-order terms matter.

## Worked example

> [!example] Three logos of the same ten sites
> 1. **Plug-in.** Positions 2, 4 and 5 are invariant (2 bits each); positions 3, 6 and 7 have one deviant base out of ten, $R = 2 - H(0.9, 0.1) = 2 - 0.469 = 1.53$ bits; position 1 (A 7, C 1, G 1, T 1) carries 0.64 bits. Total 12.31 bits.
> 2. **Corrected.** Subtracting $e(10) = 0.216$ bits from every column lowers the total to 10.58 bits; invariant columns now show 1.78 bits, because ten agreeing sites are not proof of absolute conservation.
> 3. **Pseudocounts.** The toy logo of [[Transcription Factor]] adds 0.5 to every count: an invariant column becomes $(10.5, 0.5, 0.5, 0.5)/12$, with $R = 1.26$ bits. Same data, three honest pictures: the caption must state the method.
> 4. **Column 1, letter by letter.** $f(A) = 0.7$ and $R = 0.643$: the A is $0.7 \times 0.643 = 0.45$ bits tall, each of C, G and T $0.064$ bits, too thin to read but present.

## Common misconceptions

> [!warning] "The tallest letter is the most frequent base"
> Height is frequency times information. An A at 70 % in a weak column (0.45 bits) is drawn shorter than a G at 50 % in a column split with A (0.5 bits). Compare frequencies within a column, heights across columns.

> [!warning] "A logo shows the motif's absolute information"
> The standard $2 - H$ assumes equiprobable bases. In an AT-rich genome the same sites carry more information at G/C positions and less at A/T positions ([[Kullback-Leibler Divergence]]).

> [!warning] "A logo from five sequences shows a well-conserved motif"
> Small samples overestimate information by about $e(n)$ per column (0.43 bits at $n = 5$ for DNA), and much more for proteins.[^crooks] Check $n$ and the correction before reading conservation.

> [!warning] "The logo contains everything the data say"
> It summarizes each column independently. Correlations between positions, the number of sites and their genomic context are not in the picture.

## Exercises

> [!question] Exercise 1 (L2)
> A DNA column of ten sites has A 5 and C 5. Compute $H$, $R$ (no correction) and the height of each letter. Same for A 10.

> [!success]- Solution
> A 5, C 5: $H = 1$ bit, $R = 1$ bit, A and C each 0.5 bits tall. A 10: $H = 0$, $R = 2$ bits, a single A 2 bits tall.

> [!question] Exercise 2 (L2)
> A protein alignment column contains four amino acids in equal proportions. What is its information content? A DNA column with four bases in equal proportions? Why do they differ?

> [!success]- Solution
> Protein: $H = \log_2 4 = 2$ bits, $R = \log_2 20 - 2 = 2.32$ bits. DNA: $H = 2$, $R = 0$. Restricting a protein position to 4 of 20 residues is informative; four of four bases is no restriction at all ([[Shannon Entropy]]).

> [!question] Exercise 3 (L2)
> In the anatomy figure, column 3 has A 7, C 1, G 1, T 1. Verify its entropy and information, and the height of its A. Which column would become tallest if every column were computed from 1,000 sequences with the same frequencies?

> [!success]- Solution
> $H = -(0.7 \log_2 0.7 + 3 \times 0.1 \log_2 0.1) = 0.360 + 0.997 = 1.357$ bits, $R = 0.643$, A height $0.7 \times 0.643 = 0.45$ bits. Frequencies, not sample size, determine the plug-in heights, so column 1 (invariant) stays tallest; with 1,000 sequences the correction (0.002 bits) is negligible and the plug-in values can be trusted.

> [!question] Exercise 4 (L3, Python)
> Using `small_sample_correction`, find the smallest $n$ for which the correction is below 0.05 bits for DNA and for proteins. Compare with WebLogo's statement that the bias matters below about 20 nucleotide or 40 protein sequences.

> [!success]- Solution
> ```python
> print(math.ceil(3 / (2 * 0.05 * math.log(2))), math.ceil(19 / (2 * 0.05 * math.log(2))))  # 44 275
> ```
> DNA needs 44 sequences and proteins 275 for the bias to fall below 0.05 bits per column; at WebLogo's limits (20 and 40) it is still about 0.11 and 0.34 bits. "Significant" depends on the precision you need: 20 is a minimum for a readable logo, not the point where the bias vanishes.[^crooks]

> [!question] Exercise 5 (L3)
> Compute $e(1)$ and $e(5)$ for DNA. What does a corrected logo of a single sequence look like, and the invariant columns of a logo of five identical sequences? Relate this to Schneider and Stephens' remark on flat logos.

> [!success]- Solution
> $e(1) = 3/(2 \ln 2) = 2.16$ bits, more than the 2-bit maximum: every column gets $R \le 0$, drawn as 0, a flat logo. With five identical sequences, $e(5) = 0.43$ and invariant columns show $2 - 0.43 = 1.57$ bits. The correction expresses that one sequence says nothing about which positions are conserved, and five say little; hence the remark that a logo built from a single sequence can be flat.[^schneider]

## Mastery checklist

- [ ] 1 Recognized: I can say what stack height and letter height represent in a logo.
- [ ] 2 Understood: I can compute $R = \log_2 |\Sigma| - H$ for a column and explain why few sequences inflate it.
- [ ] 3 Practiced: I can compute logo stacks in Python, with and without correction, and check the bias by simulation.
- [ ] 4 Applied: I drew logos of real binding sites or a protein family with a standard tool and reported $n$, the background and the correction used.
- [ ] 5 Explained: I can teach what a logo hides (background, sample size, dependencies) and how corrections and pseudocounts change it.

## References

[^schneider]: [[Schneider 1990 - Sequence Logos - A New Way to Display Consensus Sequences]], *Nucleic Acids Research* 18(20):6097-6100 (purpose and construction of logos, information content per position, sampling correction and flat logos from very few sequences).
[^crooks]: [[Crooks 2004 - WebLogo - A Sequence Logo Generator]], *Genome Research* 14(6):1188-1190 (small-sample bias and default correction, error bars).
[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "Which DNA Patterns Play the Role of Molecular Clocks?" (entropy of a motif, motif logos).
