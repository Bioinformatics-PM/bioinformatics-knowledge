---
aliases:
  - LCR
  - Low-Complexity Sequence
  - Compositionally Biased Region
  - Low-Complexity Masking
  - Région de faible complexité
tags:
  - type/concept
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Shannon Entropy]]"
  - "[[K-mer]]"
  - "[[Sequence Alignment]]"
  - "[[Smith-Waterman Algorithm]]"
related:
  - "[[BLAST]]"
  - "[[E-Value]]"
  - "[[Seed and Extend]]"
  - "[[Inverted Index]]"
  - "[[Repeat Masking]]"
  - "[[Transposable Element]]"
  - "[[Random Walk]]"
  - "[[Substitution Matrix]]"
projects:
  - "[[05-sequence-search]]"
sources:
  - "[[Wootton 1993 - Statistics of Local Complexity in Amino Acid Sequences and Sequence Databases]]"
  - "[[NCBI BLAST]]"
  - "[[Karlin 1990 - Methods for Assessing the Statistical Significance of Molecular Sequence Features]]"
  - "[[Shannon 1948 - A Mathematical Theory of Communication]]"
---

# Low-Complexity Region

> [!abstract]
> A low-complexity region is a stretch of sequence built from very few letters or a short repeated unit, such as a poly-Q run or a (CA)n microsatellite; it aligns with any other such stretch with a high score that has nothing to do with shared ancestry, so search tools detect it and mask it before seeding.

## Definition

A **low-complexity region (LCR)** is a segment whose local composition is strongly biased: few distinct residues, or a short motif repeated in tandem. Wootton and Federhen found that protein sequences contain surprisingly many such regions, compared several formal measures of **local compositional complexity**, and built on them the SEG algorithm, which segments a sequence automatically into low- and high-complexity parts.[^wootton] For DNA, the BLAST+ suite ships `dustmasker`, based on the symmetric DUST algorithm, next to the SEG-based `segmasker` for proteins.[^ncbi]

**Masking** a region means hiding it from a search: **hard masking** replaces its letters by `N` (DNA) or `X` (protein), so it cannot score at all; **soft masking** keeps the letters (often written in lowercase) but excludes them from seeding.

## Why it matters

- **Spurious hits.** The significance of a local alignment is computed under a random model in which letters are drawn independently from background frequencies.[^karlin] Two poly-Q runs, or two (CA)n repeats, violate that model completely: they align with high scores and tiny [[E-Value|E-values]] although they share no ancestry. In the toy search below, an unmasked (CA)25 in a query pulls out every database contig that carries a (CA)n, all with E below $10^{-3}$.
- **Defaults to know.** In BLAST+ 2.12.0, `blastn` filters the query with DUST by default (`-dust '20 64 1'`, soft masking on); `blastx`, `tblastn` and `tblastx` filter with SEG (`-seg '12 2.2 2.5'`); `blastp` does not run SEG by default (`-seg no`) but applies composition-based statistics (`-comp_based_stats 2`).[^ncbi] Check `-help` for your version.
- **Index size.** A k-mer index stores every position of every k-mer ([[Inverted Index]]). A few repetitive k-mers such as `CACACACACAC` own posting lists thousands of times longer than average and generate floods of useless seeds ([[Seed and Extend]]). Masking before indexing is a standard step in [[05-sequence-search]] (Exercise 4).
- **Not the same as repeat masking.** Interspersed repeats such as [[Transposable Element]] copies are long and of ordinary composition, so a composition-based filter does not see them; they are hidden by a separate step against a repeat library ([[Repeat Masking]]).

## Core (L2)

### Measuring complexity in a window

Slide a window of length $w$ along the sequence and summarize its composition. The simplest summary is the [[Shannon Entropy]] of the letter counts $c_a$:[^shannon]
$$H = -\sum_{a} \frac{c_a}{w} \log_2 \frac{c_a}{w}.$$

> [!tip] In plain words
> Count each letter of the window, turn the counts into shares, and measure how varied the mix is. A single repeated letter gives 0, and four letters in equal numbers give 2 bits. A low value points to a monotonous stretch.

| Window (12 residues) | Composition | $H$ (bits) |
|---|---|---|
| `QQQQQQQQQQQQ` | one letter | 0.00 |
| `PSPSPSPSPSPS` | two letters, 6 each | 1.00 |
| `QVQQCCDKFNNT` (ordinary) | 9 letters | 2.86 |
| maximum for $w = 12$ | 12 distinct letters | $\log_2 12 = 3.58$ |

The maximum of $\log_2 20 = 4.32$ bits for proteins cannot be reached in a window of 12: the window size caps the measure, so thresholds are always stated together with a window length.

### Two thresholds

SEG is parameterized by a window and two complexity cut-offs, written `window locut hicut` in BLAST+, with defaults 12, 2.2 and 2.5 in `segmasker`.[^ncbi] The idea of two cut-offs: a window must be clearly low (below the low cut-off) to **trigger** masking, and the mask may then **spread** over neighbouring windows that are only moderately low (below the high cut-off). One threshold would either miss the edges of a repeat or flag random fluctuations. Under a uniform random model, about 1 window of 12 residues in 1,700 has $H \le 2.2$ bits, and 1 in 100 has $H \le 2.5$ (simulation below): the trigger is rare in ordinary sequence, the spreading threshold is not.

### Short-period repeats in DNA

With 4 letters, composition alone is weak: $(\mathrm{ACGT})_n$ uses all four bases equally and has maximal entropy, although it is as repetitive as poly-A. Counting repeated **triplets** in the window exposes it, which is the idea behind DUST-style scores: a window of random DNA has few repeated triplets, a microsatellite has almost nothing else. The [[Shannon Entropy]] note shows the same effect with dinucleotide entropy.

### What masking changes

```mermaid
flowchart LR
    Q["Query"] --> F["LCR filter<br/>DUST or SEG"]
    F -->|"soft mask"| S["Seeding skips<br/>masked positions"]
    S --> E["Extension may<br/>cross masked letters"]
    F -->|"hard mask"| H["Masked letters<br/>become N or X"]
    H --> S2["No seed, no score<br/>in the region"]
    E --> R["Hits ranked by E-value"]
    S2 --> R
```

Soft masking stops an LCR from *starting* an alignment while letting a real homology that runs through it be extended; hard masking is simpler and stricter.

## Advanced (L3)

- **Why the statistics break.** Karlin-Altschul theory needs letters drawn independently with fixed frequencies and a negative expected score.[^karlin] Inside a poly-Q run, the "random" walk of [[Random Walk|alignment scores]] against another poly-Q run has a positive drift: every column is a match. The tail formula $Kmn\,e^{-\lambda S}$ then says nothing about how often such scores occur.
- **Composition-based statistics.** Instead of masking, a search can adjust its score statistics to the composition of each query-subject pair; BLAST+ protein programs do this by default (`-comp_based_stats`).[^ncbi] Masking removes the region; composition adjustment discounts it.
- **Masking the database.** Filtering the query is not enough when the database has its own LCRs; databases can carry precomputed masks, and k-mer indexes are usually built after masking.
- **Masking is a statistical decision.** It says that a region cannot support a homology claim in a search, not that the region lacks a function; a study of the regions themselves keeps them.

## Mathematical representation

- Window $x = x_1 \dots x_w$ over an alphabet of size $N$, with counts $c_a$, $\sum_a c_a = w$.
- **Entropy** of the composition: $H(x) = -\sum_a \frac{c_a}{w}\log_2\frac{c_a}{w}$, with $0 \le H \le \log_2 \min(w, N)$.
- **Multinomial complexity**: the number of sequences with the same composition is $\Omega = \dfrac{w!}{\prod_a c_a!}$. Define $K = \frac{1}{w}\log_N \Omega$. By Stirling's formula, $\log \Omega \approx w\,H_e$ (entropy in nats) for large counts, so $K \to H / \log_2 N$: the counting measure and the entropy agree for long windows and differ for short ones, where $K$ is smaller.

| Counts ($N = 4$) | $K$ | $H/\log_2 4$ |
|---|---|---|
| (6, 6) | 0.410 | 0.500 |
| (60, 60) | 0.484 | 0.500 |
| (600, 600) | 0.498 | 0.500 |
| (11, 1) | 0.149 | 0.207 |
| (110, 10) | 0.195 | 0.207 |

  The table was computed with `lgamma`; it shows why small windows need their own thresholds.
- **Triplet repetition score** (used in the code): with $\ell = w - 2$ overlapping triplets and $c_u$ the count of triplet $u$, $D(x) = \frac{1}{\ell - 1}\sum_u \binom{c_u}{2}$, the number of pairs of identical triplets per triplet. It is near 0 for random DNA and near $\ell / 4$ for a dinucleotide repeat.

## Computational representation

Standard library only: window entropy with a simplified two-threshold mask on an invented protein, and a triplet score on an invented DNA sequence, with a null threshold taken from random windows. The output files are then given to the BLAST+ maskers.

```python
import math
import random
from collections import Counter


def entropy(window: str) -> float:
    """Shannon entropy (bits) of the letter composition of a window."""
    n = len(window)
    return 0.0 - sum(c / n * math.log2(c / n) for c in Counter(window).values())


def two_threshold_mask(seq: str, w: int = 12, low: float = 2.2, high: float = 2.5):
    """SEG-like rule (simplified): windows with entropy <= low trigger a mask,
    which then spreads over overlapping windows with entropy <= high. Returns 0-based intervals."""
    H = [entropy(seq[i:i + w]) for i in range(len(seq) - w + 1)]
    masked = [False] * len(seq)
    for i, h in enumerate(H):
        if h <= low:                                    # trigger window
            for direction in (range(i, -1, -1), range(i, len(H))):
                for j in direction:                     # spread left, then right
                    if H[j] > high:
                        break
                    for p in range(j, j + w):
                        masked[p] = True
    return intervals(masked)


def triplet_score(window: str) -> float:
    """Pairs of identical overlapping triplets per triplet: high for short-period repeats."""
    trip = Counter(window[i:i + 3] for i in range(len(window) - 2))
    return sum(c * (c - 1) / 2 for c in trip.values()) / (len(window) - 3)


def intervals(flags):
    out, start = [], None
    for i, f in enumerate(flags + [False]):
        if f and start is None:
            start = i
        elif not f and start is not None:
            out.append((start, i - 1)); start = None
    return out


# Invented protein: random flanks, a poly-Q run at 40-64 and a PS repeat at 95-115
protein = ("QVQQCCDKFNNTLGKNMPNKGRWWSTGCHSECCTQTDQWCQQQQQQQQQQQQQQQQQQQQPQQQQILDKHMMPISPSPQHMAHKVK"
           "TNFVESCWRPSPSPSPSPSPSPSPSAPSPSIAFRWTGTDGTRKYSVMSQVRVMAYGRHRA")
print("protein, SEG-like mask:", two_threshold_mask(protein))
for name, win in (("poly-Q", protein[40:52]), ("PSPS", protein[95:107]), ("ordinary", protein[0:12])):
    print(f"  {name:8} {win}  H = {entropy(win):.2f} bits")

# Invented DNA: random flanks around a (CA)25 microsatellite at 150-199
rng = random.Random(17)
dna = "".join(rng.choices("ACGT", k=150)) + "CA" * 25 + "".join(rng.choices("ACGT", k=150))
w = 64
scores = [triplet_score(dna[i:i + w]) for i in range(len(dna) - w + 1)]
null = sorted(triplet_score("".join(rng.choices("ACGT", k=w))) for _ in range(10000))
cut = null[int(0.999 * len(null))]
print(f"DNA: 99.9th percentile of the triplet score in random 64-nt windows = {cut:.2f}")
flags = [False] * len(dna)
for i, sc in enumerate(scores):
    if sc > cut:
        for p in range(i, i + w):
            flags[p] = True
print("  windows above it cover", intervals(flags), "; max score", round(max(scores), 2))

# How often does a random protein window look low-complexity? (uniform letters: an invented null)
AA = "ACDEFGHIKLMNPQRSTVWY"
hs = [entropy("".join(rng.choices(AA, k=12))) for _ in range(100000)]
print(f"random 12-mers: P(H <= 2.2) = {sum(h <= 2.2 for h in hs) / len(hs):.4f}, "
      f"P(H <= 2.5) = {sum(h <= 2.5 for h in hs) / len(hs):.4f}, maximum {math.log2(12):.2f} bits")

with open("lcr_protein.faa", "w") as f:
    f.write(">lcr_protein\n" + protein + "\n")
with open("ca_query.fna", "w") as f:
    f.write(">ca_query\n" + dna + "\n")
```

```text
protein, SEG-like mask: [(30, 69), (90, 119)]
  poly-Q   QQQQQQQQQQQQ  H = 0.00 bits
  PSPS     PSPSPSPSPSPS  H = 1.00 bits
  ordinary QVQQCCDKFNNT  H = 2.86 bits
DNA: 99.9th percentile of the triplet score in random 64-nt windows = 1.03
  windows above it cover [(99, 246)] ; max score 9.08
random 12-mers: P(H <= 2.2) = 0.0006, P(H <= 2.5) = 0.0099, maximum 3.58 bits
```

The same two files through the BLAST+ 2.12.0 maskers (0-based inclusive intervals):

```bash
segmasker -in lcr_protein.faa -outfmt interval
dustmasker -in ca_query.fna -outfmt interval
```

```text
>lcr_protein
40 - 64
95 - 115
>ca_query
150 - 199
```

The toy finds the right regions but masks whole windows, so its intervals overshoot by up to a window on each side (30-69 for a run at 40-64). The real maskers return exactly the planted stretches.

## Worked example

> [!example] One microsatellite, two searches (invented data, BLAST+ 2.12.0 run locally)
> Database: 100 random contigs of 2 kb, 14 of which carry a (CA)n repeat of 15 to 30 units. Query: the 350-nt `ca_query` above, random except for its (CA)25.
> ```bash
> blastn -task blastn -query ca_query.fna -db toynuc -outfmt "6 sseqid pident length qstart qend evalue bitscore"
> blastn -task blastn -query ca_query.fna -db toynuc -dust no -outfmt "6 sseqid pident length qstart qend evalue bitscore"
> ```
> 1. **Default (DUST on)**: 8 HSPs, the best with E = 2.4, e.g. `contig065  100.000  13  208  220  2.4  24.7`. All are short chance matches; nothing reaches $E < 10^{-3}$.
> 2. **`-dust no`**: 68 HSPs in 21 contigs; the top one is `contig049  96.667  60  142  200  4.54e-22  96.9`. Exactly the 14 contigs carrying a (CA)n have hits with $E < 10^{-3}$.
> 3. **Reading it.** Without masking, a search reports 14 "highly significant" matches, each at the query's microsatellite (query positions about 142 to 200). None reflects homology between the flanks: the E-values are computed under a model that a (CA)n violates.

## Common misconceptions

> [!warning] "A tiny E-value proves homology"
> Only if the sequences fit the random model behind it. An alignment of two LCRs gets a tiny E-value without shared ancestry.[^karlin] Before interpreting a hit, look at what is aligned.

> [!warning] "Low-complexity filtering removes all repeats"
> It removes compositionally simple sequence. Copies of transposable elements are complex and need a repeat library ([[Repeat Masking]]).

> [!warning] "High entropy means not repetitive"
> Composition entropy ignores order: $(\mathrm{ACGT})_n$ has the maximal 2 bits per base. Repeated k-mers, not letter counts, reveal it (triplet score above, [[Shannon Entropy]]).

> [!warning] "Masked means deleted"
> Soft masking keeps the letters for extension and for the reported alignment; only seeding ignores them. A hit can therefore run through a masked region, as the extension step sees the real letters.

## Exercises

> [!question] Exercise 1 (L2)
> Compute by hand the entropy of the windows `AAAAAAAATTTT` and `ACGTACGTACGT`. Which one would a composition filter flag, and which one is a repeat?

> [!success]- Solution
> `AAAAAAAATTTT`: $p = (8/12, 4/12)$, $H = -\frac23\log_2\frac23 - \frac13\log_2\frac13 = 0.918$ bits. `ACGTACGTACGT`: four letters, 3 each, $H = 2$ bits, the maximum. A composition filter flags the first; but both are repetitive, and the second is a perfect tandem repeat with period 4, which only a k-mer-based score detects.

> [!question] Exercise 2 (L2)
> Why do two poly-A tracts of 30 nt align with a much smaller E-value than two random 30-nt sequences with 90 % identity, under the same scoring?

> [!success]- Solution
> E-values depend only on the score, the search space and the scoring system ([[E-Value]]). Thirty identical A pairs score like thirty matches, the maximum, while 90 % identity loses points to mismatches. The formula treats both as if letters were random, so it calls the poly-A pair more significant, although the random model makes such a pair likely whenever both sequences contain a poly-A tract.[^karlin]

> [!question] Exercise 3 (L3)
> Under the uniform model of the code, about 0.06 % of random 12-residue windows have $H \le 2.2$ bits. How many trigger windows do you expect by chance in a 300,000-residue proteome slice? What does this suggest about real proteomes, whose composition is not uniform?

> [!success]- Solution
> About $300{,}000 \times 0.0006 \approx 180$ windows, overlapping, hence fewer distinct masked regions. Real amino acid frequencies are unequal, so low-entropy windows are more frequent by chance than under the uniform model, and the masked fraction of a real proteome is larger than this estimate. Thresholds are therefore calibrated on real sequence statistics, which is the point of the complexity statistics of Wootton and Federhen.[^wootton]

> [!question] Exercise 4 (L3, Python)
> Build a random 200-kb toy genome with 15 (CA)n repeats, hard-mask it with the triplet score of the Computational representation (threshold `cut` from random DNA), and compare the most frequent 11-mers before and after masking.

> [!success]- Solution
> ```python
> rng = random.Random(4)
> genome = {f"contig{i:03d}": "".join(rng.choices("ACGT", k=2000)) for i in range(100)}
> for i in range(0, 100, 7):                                   # 15 contigs get a (CA)n, n = 15..30
>     name, n, p = f"contig{i:03d}", rng.randint(15, 30), rng.randint(100, 1800)
>     genome[name] = genome[name][:p] + "CA" * n + genome[name][p + 2 * n:]
>
>
> def triplet_mask(seq: str, w: int = 64, threshold: float = cut):
>     """Hard-mask (N) every window whose triplet score exceeds the random-DNA threshold."""
>     flags = [False] * len(seq)
>     for i in range(len(seq) - w + 1):
>         if triplet_score(seq[i:i + w]) > threshold:
>             flags[i:i + w] = [True] * w
>     return "".join("N" if f else b for f, b in zip(flags, seq))
>
>
> def kmer_counts(records, k=11):
>     c = Counter()
>     for s in records.values():
>         c.update(s[i:i + k] for i in range(len(s) - k + 1) if "N" not in s[i:i + k])
>     return c
>
>
> hard = {name: triplet_mask(s) for name, s in genome.items()}
> before, after = kmer_counts(genome), kmer_counts(hard)
> print("masked bases:", sum(s.count("N") for s in hard.values()), "of", 200_000)
> print("before:", before.most_common(3))
> print("after: ", after.most_common(3))
> print("expected count of one 11-mer at random:", round(200_000 / 4 ** 11, 3))
> ```
> ```text
> masked bases: 4049 of 200000
> before: [('CACACACACAC', 287), ('ACACACACACA', 286), ('CACACACACAA', 6)]
> after:  [('AAAAGGGAGCC', 3), ('ACGACTGCGTG', 3), ('CGATTAGTCCT', 3)]
> expected count of one 11-mer at random: 0.048
> ```
> Masking 2 % of the bases removes the two posting lists of about 290 entries each, against 0.05 expected for a random 11-mer: in an [[Inverted Index]], a query containing `CACACACACAC` would otherwise trigger hundreds of seed extensions. After masking, the top counts (3) are what chance gives among 4 million possible 11-mers. The toy masks whole 64-nt windows, so it hides about 4,000 bases; `dustmasker -in toy_genome.fna -outfmt interval`, with its tighter intervals, gives the same top counts after masking far fewer bases.

> [!question] Exercise 5 (L3)
> Soft or hard masking for each case, and why? (a) Building a k-mer index of a reference genome. (b) A blastn search whose hit may legitimately span a short microsatellite inside a gene. (c) Estimating the identity of a reported alignment.

> [!success]- Solution
> (a) Excluding masked k-mers from the index is enough, so either works; hard masking is simplest. (b) Soft: the microsatellite cannot start a hit, but an alignment seeded in the flanks can be extended through it, which is BLAST+'s blastn default.[^ncbi] (c) Neither should change the letters used for the identity: with soft masking the reported alignment keeps the real letters; hard masking would turn them into mismatches against `N`.

## Mastery checklist

- [ ] 1 Recognized: I can give examples of low-complexity regions in DNA and proteins and say why they cause false hits.
- [ ] 2 Understood: I can compute window entropy, explain the two SEG thresholds and the difference between soft and hard masking, and name the BLAST+ defaults.
- [ ] 3 Practiced: I implemented a window-based mask and compared it with `segmasker` and `dustmasker` on test sequences.
- [ ] 4 Applied: in [[05-sequence-search]], I masked a real reference before indexing and measured the effect on posting-list sizes and on the number of spurious hits.
- [ ] 5 Explained: I can explain why LCRs break the random model of E-values, when composition-based statistics replace masking, and how LCR filtering differs from repeat masking.

## References

[^wootton]: [[Wootton 1993 - Statistics of Local Complexity in Amino Acid Sequences and Sequence Databases]], *Computers & Chemistry* 17(2):149-163: many low-complexity regions in proteins, formal measures of local complexity, the SEG algorithm.
[^ncbi]: [[NCBI BLAST]], BLAST+ 2.12.0 command-line programs, run locally: `-help` of blastn, blastp, blastx, tblastn, tblastx (defaults of `-dust`, `-seg`, `-soft_masking`, `-comp_based_stats`), of segmasker (SEG window 12, locut 2.2, hicut 2.5) and of dustmasker (symmetric DUST, window 64, level 20, linker 1).
[^karlin]: [[Karlin 1990 - Methods for Assessing the Statistical Significance of Molecular Sequence Features]], *PNAS* 87(6):2264-2268: random sequence model with independent letters drawn from background frequencies, negative expected score.
[^shannon]: [[Shannon 1948 - A Mathematical Theory of Communication]], *Bell System Technical Journal* 27:379-423 and 623-656 (entropy of a discrete source).
