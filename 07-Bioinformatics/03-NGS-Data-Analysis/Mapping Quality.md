---
aliases:
  - MAPQ
  - Mapping Quality Score
  - Multi-Mapping Read
  - Multimapping Read
  - Qualité de mapping
tags:
  - type/concept
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Read Mapping]]"
  - "[[SAM Format]]"
  - "[[Phred Quality Score]]"
  - "[[Bayes' Theorem]]"
related:
  - "[[Paired-End Read]]"
  - "[[Variant Calling]]"
  - "[[Genotype Likelihood]]"
  - "[[Sequencing Coverage]]"
  - "[[Duplicate Read]]"
  - "[[Reference Genome]]"
  - "[[Transcript Quantification]]"
  - "[[Expectation-Maximization Algorithm]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[GA4GH hts-specs]]"
  - "[[Li 2008 - Mapping Short DNA Sequencing Reads and Calling Variants Using Mapping Quality Scores]]"
  - "[[Langmead 2012 - Fast Gapped-Read Alignment with Bowtie 2]]"
  - "[[Li 2011 - RSEM - Accurate Transcript Quantification from RNA-Seq Data]]"
---

# Mapping Quality

> [!abstract]
> Mapping quality (MAPQ) is the aligner's estimate, on the Phred scale, of the probability that a read has been placed at the wrong position: it is low when the read fits several places of the reference about equally well, whatever the number of mismatches at the chosen place.

## Definition

The `MAPQ` field of a SAM record is $-10 \log_{10} \Pr(\text{mapping position is wrong})$, rounded to the nearest integer; 255 means that no value is available.[^samfields] The concept was introduced with the MAQ aligner as a Phred-scaled confidence that a read truly comes from the position it is aligned to.[^maq] A **multi-mapping read** is a read with several plausible placements; SAM reports one as primary and the others as secondary alignments (FLAG 0x100).[^samterms]

## Why it matters

- **False variants from paralogs.** A read from one copy of a duplicated region placed on the other copy carries the first copy's differences as apparent variants. MAQ was built to keep such reads but weigh them by mapping quality when calling SNPs and indels.[^maq] Pipelines filter or down-weight low-MAPQ reads before [[Variant Calling]].
- **Holes in coverage.** Filtering on MAPQ removes reads from repeats: depth computed after filtering drops to zero in exact duplications, which callers and coverage reports must interpret as "unknown", not "absent" ([[Sequencing Coverage]]).
- **Counting in RNA-seq.** Reads shared by genes or isoforms cannot be filtered away without biasing expression; RSEM instead distributes them with an EM algorithm ([[Transcript Quantification]]).[^rsem]
- **Lab project.** [[10-genomic-pipeline]] filters on MAPQ before calling and must report how many reads that removes.

## Core (L2)

### Reading the scale

| MAPQ | 0 | 3 | 10 | 20 | 30 | 60 |
|---|---:|---:|---:|---:|---:|---:|
| P(wrong) | 1 | 0.5 | 0.1 | 0.01 | 0.001 | $10^{-6}$ |

The scale is the one of base qualities ([[Phred Quality Score]]), applied to the placement instead of a base. MAPQ 3 is a coin flip between two places.

### Where the uncertainty comes from

MAPQ measures how much better the chosen placement is than the alternatives, not how good it is in absolute terms:

- **Repeats**: a read inside an exact two-copy repeat has two perfect placements and a probability 1/2 of being in the wrong one, even with zero mismatches.
- **Near-repeats and the read's errors**: if a second copy is one mismatch worse, the decision rests on that single base; if that base has a low quality, it is weak evidence (Worked example).
- **What was not searched**: only candidates found by the seeds enter the computation ([[Read Mapping]]); unexplored or absent alternatives make MAPQ optimistic.

![[mapq-score-gap-curves.svg]]

The figure (two candidates, computed from the model below) shows the size of the effect: at Q30 bases, one extra mismatch at the second candidate is worth about 35 MAPQ units; at Q13 bases, about 18.

### Multi-mapping reads in practice

- **Reporting.** MAQ placed a read with several equally good positions at one of them at random, with mapping quality 0.[^maq] SAM marks additional placements as secondary; all but the best usually receive MAPQ below 3, and most variant callers ignore them.[^samterms] Bowtie 2 reports the best alignment found and attaches a MAPQ.[^bowtie2]
- **Aligner-specific values.** The specification defines what MAPQ means, not how to compute it,[^samfields] so each aligner has its own estimates, scale ceiling and conventions for ties (MAQ's 0, the posterior's 3). A threshold chosen for one aligner does not transfer to another.
- **Handling options.** (1) Filter by a threshold: at MAPQ $\ge 20$, each kept read is wrong with probability at most 0.01 (if MAPQ is calibrated), at the price of losing repeats. (2) Keep all reads and let the downstream model use MAPQ as a weight, as MAQ did for calling.[^maq] (3) Distribute multi-mapping reads in proportion to estimated abundances, as RSEM does for RNA-seq.[^rsem] (4) Use the mate: a [[Paired-End Read|pair]] whose second read lies in unique sequence resolves the repeat (Exercise 4).

## Advanced (L3)

- **Calibration is testable.** If MAPQ is a probability, then among reads with MAPQ 20, about 1 % should be misplaced. With simulated reads, where the truth is known, this can be checked bin by bin (Computational representation); it is the natural test of any aligner's MAPQ.
- **The hidden condition.** The posterior below is conditional on the true origin being among the candidates. A read from sequence missing from the reference (an unassembled paralog, a sample-specific duplication) has one candidate and gets the maximum MAPQ while being misplaced (Exercise 5). This failure is invisible from inside the BAM file.
- **Pairs as a joint likelihood.** For a pair, the likelihood of a placement multiplies the two reads' likelihoods and the probability of the implied insert size; a placement implying an insert of 5 kb when the library is $300 \pm 30$ bp is effectively excluded ([[Paired-End Read]]).
- **From filtering to modeling.** Distributing reads by EM ([[Expectation-Maximization Algorithm]]) treats the origin of each multi-mapping read as a latent variable, estimated jointly with abundances,[^rsem] the same idea that genotype likelihoods apply to bases ([[Genotype Likelihood]]).

## Mathematical representation

Let $u_1, \dots, u_m$ be the candidate placements (position and strand) found for a read $r = r_1 \dots r_L$ with base qualities $q_1, \dots, q_L$, and $\varepsilon_i = 10^{-q_i/10}$ the error probability of base $i$. Treating errors as independent and a wrong base as any of the 3 others with equal probability,

$$P(r \mid u) = \prod_{i=1}^{L} \begin{cases} 1 - \varepsilon_i & \text{if } r_i \text{ matches the reference at } u, \\ \varepsilon_i / 3 & \text{otherwise.} \end{cases}$$

> [!tip] In plain words
> Go through the read base by base and multiply the chances (Π): nearly 1 for a match, very small for a mismatch. With an error rate of 1 %, a mismatch makes the read about 300 times less likely than a match does.

With a uniform prior over the candidates, Bayes' theorem gives the posterior of each placement, and the reported one is the most probable, $\hat u$:[^maq]

$$P(u_j \mid r) = \frac{P(r \mid u_j)}{\sum_{k=1}^{m} P(r \mid u_k)}, \qquad \text{MAPQ} = -10 \log_{10}\bigl(1 - P(\hat u \mid r)\bigr).$$

> [!tip] In plain words
> Each candidate place gets a share, in proportion to how well it explains the read. MAPQ measures the doubt left about the best one: with a share of 99 %, the doubt is 1 % and MAPQ is 20.

**Two candidates.** If the second candidate has $\Delta$ more mismatches, all at bases with the same $\varepsilon$, the common factors cancel and, with $\rho = \frac{\varepsilon/3}{1 - \varepsilon}$,

$$P(\text{wrong}) = \frac{\rho^{\Delta}}{1 + \rho^{\Delta}}, \qquad \text{MAPQ} = 10 \log_{10}\bigl(1 + \rho^{-\Delta}\bigr) \approx 10\,\Delta \log_{10}(1/\rho).$$

> [!tip] In plain words
> Each extra mismatch in the second candidate divides its chances by the same factor, so MAPQ rises by about the same amount each time. With $\varepsilon = 0.01$, that is about 25 points per mismatch.

**$n$ identical copies.** $P(\hat u \mid r) = 1/n$, so $\text{MAPQ} = 10 \log_{10} \frac{n}{n-1}$: 3.0 for $n = 2$, 1.8 for $n = 3$, 0.5 for $n = 10$. An exact repeat can never exceed MAPQ 3, which is why "MAPQ below 3" works as a multi-mapping flag.

## Computational representation

The model above, then a calibration check: an invented 20.4 kb genome with four copies of a 400 bp element (0, 1, 2 and 4 % diverged, invented), 20 000 reads of 100 bp with qualities uniform in Q20-Q40 and errors drawn accordingly, candidates found by 4 exact 25 bp seeds, ties broken at random. This toy caps MAPQ at 60.

```python
import math
import random

def log10_likelihood(read: str, quals: list[int], ref_seg: str) -> float:
    """log10 P(read | it came from ref_seg): a base is right with prob 1 - e, a given wrong base with e/3."""
    total = 0.0
    for b, q, r in zip(read, quals, ref_seg):
        e = 10 ** (-q / 10)
        total += math.log10(1 - e) if b == r else math.log10(e / 3)
    return total

def mapq(log_likes: list[float], cap: int = 60) -> tuple[int, float]:
    """Uniform prior over the candidates found: P(best is wrong) = sum(others) / sum(all); MAPQ = -10 log10 of it."""
    best = max(log_likes)
    rel = [10 ** (x - best) for x in log_likes]          # rescaled to avoid underflow
    p_wrong = (sum(rel) - 1) / sum(rel)
    q = cap if p_wrong <= 10 ** (-cap / 10) else min(cap, round(-10 * math.log10(p_wrong)))
    return q, p_wrong

# toy read of 50 bases at Q30 against candidate loci that differ from it at chosen positions
read, quals = "A" * 50, [30] * 50
def locus(mismatch_positions): return "".join("C" if i in mismatch_positions else "A" for i in range(50))
cases = {
    "unique hit":             [locus(set())],
    "2 identical copies":     [locus(set()), locus(set())],
    "3 identical copies":     [locus(set())] * 3,
    "2nd copy +1 mismatch":   [locus(set()), locus({7})],
    "2nd copy +2 mismatches": [locus(set()), locus({7, 30})],
    "2nd copy +3 mismatches": [locus(set()), locus({7, 30, 44})],
}
for name, loci in cases.items():
    q, p = mapq([log10_likelihood(read, quals, s) for s in loci])
    print(f"{name:<24} MAPQ {q:2d}  P(wrong) {p:.2e}")
low = [30] * 50
low[7] = 5                                                # the distinguishing base has quality 5
q, p = mapq([log10_likelihood(read, low, s) for s in (locus(set()), locus({7}))])
print(f"{'+1 mismatch at a Q5 base':<24} MAPQ {q:2d}  P(wrong) {p:.2e}")

# ---- calibration on an invented genome with a diverged repeat family ----
rng = random.Random(5)
def dna(n): return "".join(rng.choice("ACGT") for _ in range(n))
def mutate(s, rate):
    return "".join(rng.choice([x for x in "ACGT" if x != b]) if rng.random() < rate else b for b in s)
element = dna(400)
parts = []
for divergence in (0.0, 0.01, 0.02, 0.04):                # 4 copies, 0 to 4 % diverged (invented)
    parts += [dna(4000), mutate(element, divergence)]
ref = "".join(parts) + dna(4000)
L, SEED = 100, 25
kmers = {}
for p in range(len(ref) - SEED + 1):
    kmers.setdefault(ref[p:p + SEED], []).append(p)

bins = [(0, 2), (3, 9), (10, 19), (20, 29), (30, 59), (60, 60)]
table = {b: [0, 0, 0.0] for b in bins}                     # reads, wrong, sum of P(wrong)
for _ in range(20000):
    pos = rng.randrange(len(ref) - L + 1)
    quals = [rng.randint(20, 40) for _ in range(L)]
    read = "".join(rng.choice([x for x in "ACGT" if x != b]) if rng.random() < 10 ** (-q / 10) else b
                   for b, q in zip(ref[pos:pos + L], quals))
    cands = {p - j * SEED for j in range(L // SEED) for p in kmers.get(read[j * SEED:(j + 1) * SEED], [])}
    cands = sorted(c for c in cands if 0 <= c <= len(ref) - L)
    if not cands:
        continue
    lls = [log10_likelihood(read, quals, ref[c:c + L]) for c in cands]
    q, p_wrong = mapq(lls)
    top = max(lls)
    chosen = rng.choice([c for c, x in zip(cands, lls) if x == top])   # ties broken at random
    for b in bins:
        if b[0] <= q <= b[1]:
            table[b][0] += 1
            table[b][1] += chosen != pos
            table[b][2] += p_wrong
print("MAPQ bin   reads  wrong  expected wrong")
for (a, z), (n, w, e) in table.items():
    print(f"{a:>2}-{z:<2}   {n:6d} {w:6d} {e:12.1f}")
```

Output:

```text
unique hit               MAPQ 60  P(wrong) 0.00e+00
2 identical copies       MAPQ  3  P(wrong) 5.00e-01
3 identical copies       MAPQ  2  P(wrong) 6.67e-01
2nd copy +1 mismatch     MAPQ 35  P(wrong) 3.34e-04
2nd copy +2 mismatches   MAPQ 60  P(wrong) 1.11e-07
2nd copy +3 mismatches   MAPQ 60  P(wrong) 3.71e-11
+1 mismatch at a Q5 base MAPQ  9  P(wrong) 1.34e-01
MAPQ bin   reads  wrong  expected wrong
 0-2       136    100         90.7
 3-9        94     44         47.0
10-19        0      0          0.0
20-29       99      0          0.2
30-59      280      0          0.1
60-60    19391      0          0.0
```

In this toy, MAPQ is **calibrated**: the misplaced reads (144) sit in the two lowest bins, where the model expected 138, and no read above MAPQ 20 is wrong (0.3 expected). A unique hit gets P(wrong) = 0 because no alternative was found: the cap at 60 is a convention of the tool, not a measured probability. Most reads from the 1 % and 2 % copies still get high MAPQ, because 4 to 8 differences per 400 bp usually leave a 100 bp read with at least one distinguishing base.

## Worked example

> [!example] MAPQ of one read, by hand
> A 50 bp read, all bases Q30 ($\varepsilon = 0.001$), aligns perfectly at locus A and with one mismatch at locus B.
>
> 1. **Likelihoods.** $P(r \mid A) = (1 - \varepsilon)^{50}$, $P(r \mid B) = (1 - \varepsilon)^{49} \cdot \varepsilon/3$. Their ratio is $\rho = \frac{0.001/3}{0.999} = 3.34 \times 10^{-4}$.
> 2. **Posterior.** $P(\text{wrong}) = P(B \mid r) = \frac{\rho}{1 + \rho} = 3.34 \times 10^{-4}$.
> 3. **MAPQ** $= -10 \log_{10}(3.34 \times 10^{-4}) = 34.8 \to 35$.
> 4. **Same read, but the distinguishing base has Q5** ($\varepsilon = 0.316$): $\rho = \frac{0.105}{0.684} = 0.154$, $P(\text{wrong}) = 0.134$, MAPQ 9. The read and both loci are unchanged; only the evidence at the one base that separates them got weaker.
> 5. **A third locus C identical to A** (Q30 case): A and C tie, $P(\text{wrong}) = \frac{1 + \rho}{2 + \rho} \approx 0.5$, MAPQ 3, although the read matches A perfectly.

## Common misconceptions

> [!warning] "MAPQ measures how well the read matches"
> It measures how much better the chosen place is than the alternatives. A perfect match in an exact repeat has MAPQ at most 3; a read with 3 mismatches in unique sequence can have the maximum. Match quality is in the alignment score and `NM`.

> [!warning] "MAPQ 30 means the same in every BAM file"
> The meaning is fixed by the specification, the computation is not:[^samfields] aligners differ in ceilings, approximations and tie conventions. Choose thresholds per aligner, and check them with simulated reads.

> [!warning] "High MAPQ guarantees the read comes from there"
> Only among the candidates the aligner found, in the reference it was given. Sequence missing from the reference produces confidently misplaced reads (Exercise 5).

> [!warning] "Dropping MAPQ 0 reads is a harmless clean-up"
> It removes every read from exact repeats, leaving zero depth over them: variants there become invisible, and gene families or RNA isoforms lose counts. Decide per analysis, and report what was removed.

## Exercises

> [!question] Exercise 1 (L2)
> Convert MAPQ 10, 20, 30 and 60 to probabilities. A BAM file has $10^6$ reads at MAPQ 20 and $5 \times 10^7$ at MAPQ 60 (assume calibration). How many misplaced reads do you expect in each group?

> [!success]- Solution
> $P = 10^{-\text{MAPQ}/10}$: 0.1, 0.01, 0.001, $10^{-6}$. Expected misplaced: $10^6 \times 0.01 = 10\,000$ at MAPQ 20, and $5 \times 10^7 \times 10^{-6} = 50$ at MAPQ 60. A small low-MAPQ group can contain far more errors than the large high-MAPQ one, and they concentrate in the same repeats, where they can stack into false variants.

> [!question] Exercise 2 (L2)
> Why does a read in an exact two-copy repeat get MAPQ about 3 from one aligner and 0 from MAQ? What do the two conventions have in common?

> [!success]- Solution
> The posterior of each copy is 1/2, so $-10 \log_{10}(1/2) = 3.01$. MAQ chose one copy at random and reported mapping quality 0 for equally good placements.[^maq] Both say "no information about the placement": 3 is the exact value for two copies, 0 a conservative flag that also covers three or more copies ($n = 3$ gives 1.8). Treat anything below 3 as multi-mapping.

> [!question] Exercise 3 (L2, Python)
> Using `log10_likelihood` and `mapq`, compute the MAPQ of the 50 bp toy read when the second locus has one extra mismatch at a base of quality 2, 10, 20 and 40. Explain the trend.

> [!success]- Solution
> ```python
> toy = "A" * 50                       # `read` was reused by the calibration loop
> for q_base in (2, 10, 20, 40):
>     qs = [30] * 50
>     qs[7] = q_base
>     q, p = mapq([log10_likelihood(toy, qs, s) for s in (locus(set()), locus({7}))])
>     print(q_base, q, f"{p:.3g}")
> # 2 4 0.363
> # 10 14 0.0357
> # 20 25 0.00336
> # 40 45 3.33e-05
> ```
>
> The values follow $10 \log_{10}(1 + 1/\rho)$ with $\rho = \frac{\varepsilon/3}{1 - \varepsilon}$ at that single base. At Q2 ($\varepsilon = 0.63$) the mismatch is nearly uninformative and MAPQ is 4, barely above a tie; at Q40 it is 45, roughly the base quality plus $10 \log_{10} 3$. The placement is only as reliable as the bases that discriminate between the candidates.

> [!question] Exercise 4 (L3)
> Read 1 lies in an exact two-copy repeat (copies A and B). Its mate maps uniquely, at a distance implying an insert of 310 bp if read 1 is at A and 5 200 bp if it is at B. Inserts follow a normal distribution of mean 300 and standard deviation 30. Compute the pair's MAPQ for read 1.

> [!success]- Solution
> The read likelihoods are equal; the insert likelihoods differ. Ratio $\frac{\varphi((5200 - 300)/30)}{\varphi((310 - 300)/30)} = \exp\!\bigl(-\tfrac{163.3^2 - 0.33^2}{2}\bigr) \approx e^{-13\,339}$, numerically 0. $P(\text{wrong}) \approx 0$: read 1 gets the aligner's maximum MAPQ, instead of 3 as a single read. Pairs rescue repeats shorter than the insert size; repeats longer than the insert remain ambiguous for both mates ([[Paired-End Read]]).

> [!question] Exercise 5 (L3)
> A sample carries a duplicated gene copy that is absent from the reference and differs from the reference copy at 2 positions within a 100 bp window. Reads from the missing copy map to the reference copy with 2 mismatches and no other candidate. What MAPQ do they get, and what does the variant caller see? How could you detect the problem?

> [!success]- Solution
> With a single candidate, $P(\text{wrong}) = 0$ in the model: maximum MAPQ. The caller sees two "variants" supported by about half the reads (if both copies are equally represented), with high base and mapping qualities: convincing false heterozygous SNPs. Clues: depth about 1.5 times the genome average at that locus ([[Sequencing Coverage]]), apparent heterozygous sites that appear together in many samples, and the same pair of variants always in phase. The fix is in the reference (adding the missing copy or a decoy sequence), not in the MAPQ threshold.

## Mastery checklist

- [ ] 1 Recognized: I can say what MAPQ is, where it sits in a SAM record and what 0, 3, 20, 60 and 255 mean.
- [ ] 2 Understood: I can explain why MAPQ depends on alternative placements and on base qualities, and how multi-mapping reads are reported (primary, secondary, random choice).
- [ ] 3 Practiced: I can compute a MAPQ by hand from two candidates, implement the posterior in Python and check calibration on simulated reads.
- [ ] 4 Applied: in [[10-genomic-pipeline]], I choose and justify a MAPQ filter for variant calling, and quantify the reads and regions it removes.
- [ ] 5 Explained: I can teach the hidden condition (true origin among the candidates), aligner-specific scales, and when to filter, weight or distribute multi-mapping reads.

## References

[^samfields]: [[GA4GH hts-specs]], `SAMv1`, §1.4 "The alignment section: mandatory fields" (MAPQ $= -10 \log_{10}$ Pr(mapping position is wrong), rounded; 255 unavailable).
[^samterms]: [[GA4GH hts-specs]], `SAMv1`, §1.2 "Terminologies and Concepts" (multiple mapping: primary and secondary alignments; all but the best usually receive MAPQ below 3 and are ignored by most variant callers).
[^maq]: [[Li 2008 - Mapping Short DNA Sequencing Reads and Calling Variants Using Mapping Quality Scores]], *Genome Research* 18(11):1851-1858 (mapping quality as Phred-scaled confidence from the probability of the read given each candidate position; repetitive reads kept; random placement with quality 0 for equally good hits; calling with mapping qualities).
[^bowtie2]: [[Langmead 2012 - Fast Gapped-Read Alignment with Bowtie 2]], Bowtie 2 manual (best alignment reported with a MAPQ).
[^rsem]: [[Li 2011 - RSEM - Accurate Transcript Quantification from RNA-Seq Data]], *BMC Bioinformatics* 12:323 (reads mapping to several genes or isoforms; EM estimation of abundances).
