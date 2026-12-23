---
aliases:
  - Paired-End Reads
  - Read Pair
  - Mate
  - Paired-End Sequencing
  - Lecture appariée
tags:
  - type/concept
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Sequencing Read]]"
  - "[[Next-Generation Sequencing]]"
  - "[[Sequencing Library Preparation]]"
  - "[[SAM Format]]"
  - "[[Normal Distribution]]"
related:
  - "[[Read Mapping]]"
  - "[[Mapping Quality]]"
  - "[[Duplicate Read]]"
  - "[[Structural Variant]]"
  - "[[Structural Variant Calling]]"
  - "[[Read Trimming]]"
  - "[[Phred Quality Score]]"
  - "[[Median]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Bentley 2008 - Accurate Whole Human Genome Sequencing Using Reversible Terminator Chemistry]]"
  - "[[Head 2014 - Library Construction for Next-Generation Sequencing - Overviews and Challenges]]"
  - "[[GA4GH hts-specs]]"
  - "[[Galaxy Training Network - Training Material]]"
---

# Paired-End Read

> [!abstract]
> A paired-end read is two reads of the same fragment, taken from its two ends on opposite strands; because the fragment size is roughly known, the two mates must map facing each other at a predictable distance, a constraint that places reads in repeats, flags problems and reveals structural variants.

## Definition

In **paired-end sequencing**, each library fragment is read twice: read 1 from one end, then read 2 from the other end, on the opposite strand.[^bentley] The two reads are **mates**; the fragment between the adapters is the **insert**, whose size is set by library preparation.[^head] The reads come as two FASTQ files whose records are in the same order (R1 and R2).[^gtn] In a SAM file the fragment is a *template* with two *segments*: flag 0x1 marks paired data, 0x40 and 0x80 read 1 and read 2, `RNEXT`, `PNEXT` and flag 0x20 describe the mate, and `TLEN` the observed template length.[^sam] The geometry of a pair (overlap, inner distance) is drawn in [[Next-Generation Sequencing#Paired-end reads]].

## Why it matters

- **Mapping in repeats.** A read inside a repeat has several equally good placements; if its mate is unique, the insert size selects one ([[Read Mapping]]). The constraint is how pairs raise the fraction of the genome that can be resolved with short reads.
- **Quality control for free.** The distribution of insert sizes and the fraction of properly paired reads measure the library and the mapping ([[Read Quality Control]], [[Sequencing Library Preparation]]).
- **Structural variants.** Pairs that map too far apart, in the wrong orientation or on different chromosomes are evidence of rearrangements: the first human genome sequenced with paired short reads reported about four hundred thousand structural variants ([[Structural Variant Calling]]).[^bentley]
- **Molecule identity.** Two reads per molecule give two outer coordinates, which mark PCR copies better than one ([[Duplicate Read]]).

## Core (L2)

### The expected configuration

Take a fragment covering reference positions $[a, a + I)$. Whichever strand it was captured on, one mate copies the `+` strand starting at the left end, the other copies the `-` strand starting at the right end ([[Sequencing Read#Mathematical representation]]). On the reference:

- the **forward** mate is the **leftmost**, the **reverse** mate the **rightmost**;
- they point toward each other: the **FR** orientation, drawn → ←;
- the **outer span**, from the leftmost base of the forward mate to the rightmost base of the reverse mate, equals the insert size $I$.

Which mate is read 1 is random in an unstranded library: read 1 can be the forward or the reverse mate. The SAM flags record both facts separately: 0x40/0x80 say which read, 0x10/0x20 which strand.[^sam]

### Insert-size distribution

Inserts are not all the same size: fragmentation produces a spread that size selection narrows.[^head] The distribution is estimated from pairs whose mates both map uniquely, and every pair is then judged against it. The SAM flag 0x2 ("each segment properly aligned") is set by the aligner according to its own criteria,[^sam] typically:

1. both mates mapped to the same reference sequence;
2. orientation FR;
3. outer span within a range around the typical insert size.

A pair that fails one of them is **discordant**. Estimate the distribution with robust statistics (median, median absolute deviation): a few chimeric pairs spanning kilobases are enough to wreck a mean and a standard deviation (Computational representation).

### Using the constraint: mate rescue

![[paired-end-mate-rescue.svg]]

When one mate is unique and the other matches several copies of a repeat, each candidate placement implies a span. Weighting each candidate by the insert-size density at its span turns the choice into a probability: the candidate at a typical span wins, a candidate far away is discordant and excluded, and the confidence of the choice can be written on the Phred scale ([[Phred Quality Score]], [[Mapping Quality]]). With a narrow distribution the rescue is decisive; with a broad one it is not (Exercise 5).

### What `TLEN` holds

`TLEN` is signed: positive for the leftmost mate, negative for the rightmost, 0 when unknown or on different references. Two definitions have coexisted (from 5' end to 5' end, or from leftmost to rightmost mapped base); they differ for overlapping mates, and the exact choice is left to the implementation.[^sam] Soft-clipped ends also change it ([[SAM Format]]). Compare insert sizes from one tool only.

## Advanced (L3)

- **Discordant signatures.** Span too long in FR orientation, outward-facing (RF) mates, mates on the same strand, mates on two chromosomes: each pattern points to a class of rearrangement (deletion, tandem duplication, inversion, translocation), developed with a figure in [[Structural Variant#Core (L2)]]. A single discordant pair is weak evidence (chimeric molecules and mapping errors make them too); callers require several pairs with the same signature ([[Structural Variant Calling]]).
- **Overlapping mates are one molecule.** When $I < 2L$, the two mates read the same bases of the insert twice. Those two observations are not independent: an error made on the molecule before sequencing appears in both. Counting both inflates the support for a base ([[Phred Quality Score#Combining Phred values]]); variant callers and depth tools must count the overlap once. When $I < L$, each mate also reads into the adapter and must be trimmed ([[Read Trimming]]).
- **Pairs as a statistical constraint.** Mate rescue is a likelihood calculation: the joint score of a placement of the pair is the product of the two alignment likelihoods and the insert-size density, so the insert-size model acts as a prior on joint placements. Scoring pairs this way, rather than mates one by one, is how the constraint enters [[Read Mapping]] and [[Mapping Quality]].
- **Order of records.** Many tools assume that R1 and R2 are in the same order; a file sorted or filtered on one side only loses the pairing silently. Check that read names match line by line.

## Mathematical representation

- **Mate alignment.** $m = (c, x, s, \ell)$: reference $c$, leftmost 1-based position $x$, strand $s \in \{+, -\}$, aligned length $\ell$. For two mates on the same reference, with $m_L$ the leftmost and $m_R$ the other:
$$\text{span} = \max(x_L + \ell_L,\; x_R + \ell_R) - x_L, \qquad \text{orientation} = \begin{cases} \text{FR} & s_L = +,\ s_R = - \\ \text{RF} & s_L = -,\ s_R = + \\ \text{same strand} & s_L = s_R \end{cases}$$
  > [!tip] In plain words
  > The span goes from the leftmost base of the pair to the rightmost one. The orientation compares the strands: FR means that the left mate points right and the right mate points left, so they face each other.
- **Proper pair** (one common rule): same reference, FR, and $\text{span} \in [\tilde{\mu} - k\hat{\sigma},\ \tilde{\mu} + k\hat{\sigma}]$, with the median $\tilde{\mu}$ of spans of unique pairs and the robust scale $\hat{\sigma} = 1.4826 \times \mathrm{median}(|\text{span}_i - \tilde{\mu}|)$, which equals the standard deviation for normal data ([[Median]]).
- **Mate rescue.** For candidates $j$ of the ambiguous mate with spans $d_j$, equally good alignments and a normal insert model:
$$P(j \mid \text{data}) = \frac{\phi\big((d_j - \tilde{\mu})/\hat{\sigma}\big)\, \mathbb{1}[\text{FR}_j]}{\sum_{j'} \phi\big((d_{j'} - \tilde{\mu})/\hat{\sigma}\big)\, \mathbb{1}[\text{FR}_{j'}]}, \qquad Q = -10 \log_{10}\big(1 - \max_j P(j \mid \text{data})\big),$$
with $\phi$ the standard normal density ([[Normal Distribution]]).
  > [!tip] In plain words
  > Each candidate place implies a fragment length. The closer it is to the usual length, the larger its share; a place with the wrong orientation gets 0 (that is what $\mathbb{1}$ does). Then the doubt left about the best place becomes a quality.
- **Overlap.** Mates of length $L$ overlap over $\max(0, 2L - I)$ bases; the inner distance is $I - 2L$ when positive.

## Computational representation

Pair classification, a robust insert-size estimate on invented spans, and mate rescue:

```python
import math
import statistics


def pair_layout(m1, m2):
    """m = (chrom, leftmost 1-based position, strand, aligned length).
    Returns orientation (FR = pointing inward) and the outer span, leftmost to rightmost base."""
    if m1[0] != m2[0]:
        return "different chromosomes", None
    left, right = sorted((m1, m2), key=lambda m: m[1])
    span = max(left[1] + left[3], right[1] + right[3]) - left[1]
    strands = left[2] + right[2]
    orientation = {"+-": "FR", "-+": "RF"}.get(strands, "same strand")
    return orientation, span


def classify(m1, m2, lo, hi):
    orientation, span = pair_layout(m1, m2)
    if orientation == "FR" and lo <= span <= hi:
        return "proper pair", span
    return f"discordant ({orientation})", span


# Outer spans of confidently mapped pairs (invented): mostly ~300 bp, plus a few chimeric outliers.
spans = [291, 305, 288, 312, 297, 301, 279, 318, 296, 303, 309, 285, 300, 294, 2_950, 41_000]
mean, sd = statistics.mean(spans), statistics.stdev(spans)
med = statistics.median(spans)
mad = 1.4826 * statistics.median(abs(s - med) for s in spans)    # robust estimate of sigma
print(f"mean {mean:.0f} sd {sd:.0f} | median {med:.1f} robust sd {mad:.1f}")
lo, hi = med - 4 * mad, med + 4 * mad

pairs = {
    "a": (("chr1", 10_001, "+", 100), ("chr1", 10_201, "-", 100)),
    "b": (("chr1", 10_201, "-", 100), ("chr1", 10_001, "+", 100)),
    "c": (("chr1", 10_001, "-", 100), ("chr1", 10_201, "+", 100)),
    "d": (("chr1", 10_001, "+", 100), ("chr1", 15_001, "-", 100)),
    "e": (("chr1", 10_001, "+", 100), ("chr1", 10_101, "+", 100)),
    "f": (("chr1", 10_001, "+", 100), ("chr7", 500, "-", 100)),
}
for name, (m1, m2) in pairs.items():
    print(name, classify(m1, m2, lo, hi))


def rescue(anchor, candidates, mu, sigma):
    """Score each candidate placement of the mate by the normal density of the implied span."""
    scores = []
    for cand in candidates:
        orientation, span = pair_layout(anchor, cand)
        ok = orientation == "FR"
        scores.append(math.exp(-0.5 * ((span - mu) / sigma) ** 2) if ok else 0.0)
    total = sum(scores)
    return [round(s / total, 6) if total else 0.0 for s in scores]


anchor = ("chr1", 10_001, "+", 100)                       # read 1, unique
candidates = [("chr1", 10_196, "-", 100),                 # read 2: three equally good copies of a repeat
              ("chr1", 10_240, "-", 100),
              ("chr1", 52_000, "-", 100)]
post = rescue(anchor, candidates, med, mad)
print(post, [pair_layout(anchor, c)[1] for c in candidates])
best = max(post)
print(round(-10 * math.log10(1 - best), 1))
```

```text
mean 3008 sd 10153 | median 300.5 robust sd 13.3
a ('proper pair', 300)
b ('proper pair', 300)
c ('discordant (RF)', 300)
d ('discordant (FR)', 5100)
e ('discordant (same strand)', 200)
f ('discordant (different chromosomes)', None)
[0.983334, 0.016666, 0.0] [295, 339, 42099]
17.8
```

Pairs `a` and `b` are the same pair listed in two orders: the classification must not depend on which mate is read 1. Two chimeric spans push the mean to 3,008 and the standard deviation to 10,153, which would accept nearly any pair; the median and the robust scale ignore them. The rescue keeps the candidate at span 295 with probability 0.983, a placement quality of 17.8, and excludes the copy 42 kb away.

## Worked example

> [!example] Reading a pair from its SAM fields (invented pair)
> Two lines of one template, read length 100, mapped to `chr1`:
>
> ```text
> frag7  99  chr1  10001  60  100M  =  10201  300  ...
> frag7  147 chr1  10201  60  100M  =  10001  -300 ...
> ```
>
> 1. **Flags.** $99 = 64 + 32 + 2 + 1$: paired, proper pair, mate reverse-complemented, first segment (read 1), itself forward. $147 = 128 + 16 + 2 + 1$: paired, proper, reverse-complemented, last segment (read 2).[^sam]
> 2. **Orientation.** Read 1 is forward at 10,001, read 2 reverse at 10,201: the forward mate is leftmost, FR, as expected.
> 3. **Span.** The reverse mate ends at $10{,}201 + 100 - 1 = 10{,}300$; outer span $10{,}300 - 10{,}001 + 1 = 300$, matching `TLEN` = 300 on the leftmost mate and −300 on the other.
> 4. **Inner distance.** $300 - 2 \times 100 = 100$ unread bases between the mates.
> 5. **Mirror case.** Flags 83 and 163 describe the same geometry with read 1 reverse (rightmost) and read 2 forward (leftmost): which mate is read 1 changes, the FR layout does not.

## Common misconceptions

> [!warning] "Read 1 maps to the `+` strand and read 2 to the `-` strand"
> In an unstranded library either mate can be the forward one; only their relative layout is fixed (FR). The flags record read number (0x40, 0x80) and strand (0x10, 0x20) independently.[^sam]

> [!warning] "`TLEN` is the insert size"
> It is the observed template length on the reference, signed, defined in two ways that differ for overlapping mates, and affected by clipping and by indels.[^sam] A deletion between the mates lengthens the span on the reference while the molecule kept its size: exactly what discordant-pair callers exploit.

> [!warning] "Both mates covering a base are two independent observations"
> They are two reads of one molecule. An error made before sequencing shows in both; counting the overlap twice doubles false support.

> [!warning] "A discordant pair is a structural variant"
> Chimeric fragments formed during library preparation and reads mismapped in repeats also give discordant pairs. Evidence comes from clusters of pairs with the same signature, ideally with split reads and depth ([[Structural Variant Calling]]).

## Exercises

> [!question] Exercise 1 (L2)
> Decode the flags 83 and 163 of a proper pair. Which mate is read 1, which strand is each mate on, and which mate is leftmost on the reference?

> [!success]- Solution
> $83 = 64 + 16 + 2 + 1$: read 1, reverse, proper, paired. $163 = 128 + 32 + 2 + 1$: read 2, mate reverse, proper, paired (itself forward). In an FR pair the forward mate is leftmost, so read 2 is leftmost (positive `TLEN`) and read 1 rightmost.[^sam]

> [!question] Exercise 2 (L2)
> Using the rules of the Core section, classify by hand pairs `c` and `e` of the code (read length 100), and give the span of each. What could cause each pattern?

> [!success]- Solution
> `c`: leftmost mate at 10,001 is reverse, the other forward at 10,201: RF (pointing outward), span 300. A tandem duplication, or a different library type, or a mapping artifact. `e`: both forward, span 200: same strand, the signature of an inversion breakpoint between them, or of a chimeric fragment. Neither is "proper" even though the spans look normal: orientation is part of the test.

> [!question] Exercise 3 (L2)
> The invented spans include 2,950 and 41,000 among values near 300. Explain why the mean and standard deviation are useless for the proper-pair test, and give the range accepted with the median ± 4 robust standard deviations.

> [!success]- Solution
> Two outliers pull the mean to 3,008 and the standard deviation to 10,153, so mean ± 4 sd would accept spans from negative values to about 43,600 and nothing would be discordant. Median 300.5 and robust sd 13.3 give about [247, 354], which keeps all normal pairs and flags both outliers. The median ignores up to half the data being outliers; the mean does not ([[Median]]).

> [!question] Exercise 4 (L3)
> A library has inserts around 200 bp and is sequenced 2 × 150. How many bases do the mates share? At one of those positions, read 1 shows A at Q30 and read 2 shows G at Q20. How should a depth or variant tool count this position, and which base should it trust?

> [!success]- Solution
> Overlap $2 \times 150 - 200 = 100$ bases. The position is one molecule, so depth is 1, not 2. The mates disagree, so at least one is wrong; with independent sequencing errors, A at Q30 ($p = 0.001$) is far more likely right than G at Q20 ($p = 0.01$), but the disagreement itself lowers confidence: a tool can keep A with a reduced quality, or mask the base. Treating A and G as two reads of a heterozygous site would be an error.

> [!question] Exercise 5 (L3, Python)
> Rerun the rescue of the code with the robust scale replaced by $\sigma = 40$ (a library with a broad size distribution). Compare the posterior and the Phred value. What does this mean for choosing a size-selection protocol?

> [!success]- Solution
> ```python
> print(rescue(anchor, candidates, 300.5, 40))
> # [0.61153, 0.38847, 0.0]
> ```
> The posterior of the best candidate falls from 0.983 to 0.612, a Phred value of 4.1 instead of 17.8: the pair no longer decides between the two nearby offsets, and the read would be reported with a low mapping quality ([[Mapping Quality]]). A tight insert-size distribution, obtained by careful size selection,[^head] makes the pair constraint informative; the far copy is excluded in both cases.

## Mastery checklist

- [ ] 1 Recognized: I can define mates, insert, outer span, inner distance and the FR orientation.
- [ ] 2 Understood: I can explain why the forward mate is leftmost in a normal pair, what makes a pair proper or discordant, and why `TLEN` is not the insert size.
- [ ] 3 Practiced: I can decode pair flags, compute spans, estimate a robust insert-size distribution and rescue a mate in Python.
- [ ] 4 Applied: in [[10-genomic-pipeline]], I measured the insert-size distribution and the proper-pair rate of a real BAM file and related them to the library.
- [ ] 5 Explained: I can explain how pairs constrain mapping, why overlapping mates must be counted once, and how discordant pairs reveal rearrangements.

## References

[^bentley]: [[Bentley 2008 - Accurate Whole Human Genome Sequencing Using Reversible Terminator Chemistry]], *Nature* 456:53-59 (paired reads from both ends of fragments; >30× human genome from paired 35-base reads; about four hundred thousand structural variants).
[^head]: [[Head 2014 - Library Construction for Next-Generation Sequencing - Overviews and Challenges]], *BioTechniques* 56(2):61-77 (insert defined as the part between adapters; size set by fragmentation and size selection).
[^sam]: [[GA4GH hts-specs]], `SAMv1`, §1.4 "The alignment section: mandatory fields" (FLAG bits 0x1, 0x2, 0x10, 0x20, 0x40, 0x80; RNEXT, PNEXT; TLEN, its sign and its two historical definitions).
[^gtn]: [[Galaxy Training Network - Training Material]], topic "Sequence analysis", tutorial "Quality Control" (paired-end data as two FASTQ files).
