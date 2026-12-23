---
aliases:
  - Phred Score
  - Phred Quality
  - Quality Score
  - Base Quality
  - Q Score
  - Score de qualité Phred
tags:
  - type/concept
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[FASTQ Format]]"
  - "[[Logarithm]]"
  - "[[Base Calling]]"
  - "[[Bayes' Theorem]]"
  - "[[Binomial Distribution]]"
related:
  - "[[SAM Format]]"
  - "[[VCF Format]]"
  - "[[Mapping Quality]]"
  - "[[Base Quality Score Recalibration]]"
  - "[[Genotype Likelihood]]"
  - "[[Read Quality Control]]"
  - "[[Read Trimming]]"
  - "[[Model Calibration]]"
  - "[[Expected Value]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Ewing 1998 - Base-Calling of Automated Sequencer Traces Using Phred - Error Probabilities]]"
  - "[[Cock 2010 - The Sanger FASTQ File Format]]"
  - "[[GA4GH hts-specs]]"
  - "[[Wenger 2019 - Accurate Circular Consensus Long-Read Sequencing Improves Variant Detection and Assembly of a Human Genome]]"
  - "[[Nakamura 2011 - Sequence-Specific Error Profile of Illumina Sequencers]]"
  - "[[Galaxy Training Network - Training Material]]"
---

# Phred Quality Score

> [!abstract]
> A Phred score writes a probability of error $p$ on a logarithmic scale, $Q = -10 \log_{10} p$, so that Q10, Q20 and Q30 mean one error in 10, 100 and 1,000; the scale was born for base calls and is now the common currency of uncertainty in sequencing files, valid only as long as the probabilities behind it are calibrated.

## Definition

The **Phred quality** of an event that is wrong with probability $p$ is
$$Q = -10 \log_{10} p \quad \Longleftrightarrow \quad p = 10^{-Q/10}.$$

> [!tip] In plain words
> Count the zeros: one chance of error in 10 gives 10, one in 100 gives 20, one in 10,000 gives 40. Going up by 10 points means 10 times fewer errors; going up by 3 points, about half as many.

It was introduced by the phred base caller, which estimated an error probability for every base call and reported it as a quality value: a call with error probability 1/1000 has quality 30.[^ewing] The SAM specification defines the Phred scale of $p$ as $-10 \log_{10} p$ rounded to the nearest integer.[^sam] The same scale serves for base qualities (FASTQ, SAM `QUAL`, encoded as the character of code $Q + 33$),[^cock][^sam] for mapping quality (`MAPQ`, $-10 \log_{10} \Pr(\text{mapping position is wrong})$)[^sam] and for variant quality (VCF `QUAL`, $-10 \log_{10} \Pr(\text{no variant})$ when an alternate allele is given).[^vcf] Character encodings and their history are in [[FASTQ Format]]; this note is about the numbers.

## Why it matters

- **One scale for every uncertainty.** A pipeline reads base qualities, writes mapping qualities and outputs variant qualities, all on the same scale ([[SAM Format]], [[VCF Format]], [[Mapping Quality]]). Reading any of them requires the same conversion.
- **Thresholds are Phred values.** Trimming at Q20 removes bases with more than 1 % error probability ([[Read Trimming]]);[^gtn] QC reports draw quality per position on this scale ([[Read Quality Control]]).
- **Downstream probabilities multiply them.** Assemblers, consensus tools and variant callers combine base error probabilities across reads;[^ewing] a caller that overstates its qualities makes every downstream probability overconfident. Checking and correcting this is [[Base Quality Score Recalibration]].
- **Errors are not uniform.** Some sequence contexts are miscalled systematically;[^nakamura] a single quality per base can only express this if the base caller knows the context.

## Core (L2)

### Reading the scale

| $Q$ | $p$ (error) | One error in | Accuracy |
|---:|---:|---:|---:|
| 3 | 0.50 | 2 | 50 % |
| 10 | 0.1 | 10 | 90 % |
| 13 | 0.05 | 20 | 95 % |
| 20 | 0.01 | 100 | 99 % |
| 27 | 0.002 | 500 | 99.8 % |
| 30 | 0.001 | 1,000 | 99.9 % |
| 40 | 0.0001 | 10,000 | 99.99 % |

Three rules make mental conversion easy:

- **+10 in $Q$ divides $p$ by 10**; Q40 is not "twice as good" as Q20, it has 100 times fewer errors.
- **+3 in $Q$ roughly halves $p$**, since $10 \log_{10} 2 = 3.01$.
- **One unit of $Q$** multiplies $p$ by $10^{-0.1} = 0.79$: about 21 % fewer errors per unit.

### Integer qualities, caps and encodings

Qualities are stored as integers, so a stored $Q$ stands for any $p$ between $10^{-(Q + 0.5)/10}$ and $10^{-(Q - 0.5)/10}$, a range of about ±12 % around $10^{-Q/10}$. In Phred+33 FASTQ the largest quality is 93 (`~`),[^cock] so error probabilities below $10^{-9.3}$ cannot be written; a mapper uses 255 for "MAPQ not available".[^sam] Character ↔ $Q$ decoding is in [[FASTQ Format#From character to error probability]].

### A quality is a claim: calibration

A base caller is **calibrated** if, among all bases it reports at quality $Q$, the fraction actually wrong is $10^{-Q/10}$. The check needs bases whose true identity is known (a reference sequence of a well-characterized sample, or a control): count, in each reported-quality bin, the bases and the errors, and compute the **observed** quality $-10 \log_{10}(\text{errors}/\text{bases})$.

![[phred-quality-calibration.svg]]

Points below the diagonal mean an **overconfident** caller (more errors than claimed), points above it an **underconfident** one. Calibration was part of the scale from the start: phred's qualities were error probabilities estimated from the trace, meant to be used as probabilities.[^ewing] Modern data can be well calibrated on average: PacBio HiFi reads had a mean predicted accuracy of Q27 (99.8 %) against a measured read concordance of 99.8 %.[^wenger] Average calibration does not exclude bias in particular cycles or sequence contexts,[^nakamura] which recalibration models with covariates ([[Base Quality Score Recalibration]]).

## Advanced (L3)

### Combining Phred values

Two rules cover most uses; both assume independence.

1. **Either failure is fatal** (an observed base is wrong if the base call is wrong **or** the read is mismapped): $p = 1 - (1 - p_1)(1 - p_2) \approx p_1 + p_2$, so the result is close to the **lower** of the two qualities. A Q30 base in a read with MAPQ 20 is a wrong observation of the locus with probability about $1.1 \times 10^{-2}$: Q19.6. The evidence a base brings to a locus must therefore be weighted by the quality of its alignment as well as its own ([[Genotype Likelihood]]).
2. **Agreeing independent evidence** (two reads show the same base): with a flat prior and an error that produces each of the 3 other bases with probability $p/3$, the posterior error is
$$P(\text{wrong} \mid \text{both show } b) = \frac{p_1 p_2 / 3}{(1 - p_1)(1 - p_2) + p_1 p_2 / 3} \approx \frac{p_1 p_2}{3},$$
so the qualities **add**, plus $10 \log_{10} 3 = 4.8$: two agreeing Q20 bases give about Q44.7. The rule fails when the reads are not independent: PCR duplicates and the overlapping part of the two mates of a pair are one molecule read twice ([[Duplicate Read]], [[Paired-End Read]]).
   > [!tip] In plain words
   > Two explanations for what both reads show: both made the same mistake, or both are right. The first needs two errors that also agree, which is far rarer than one error. The result is its share among the two.

### Phred-scaled likelihoods

The scale also holds quantities that are not error probabilities. VCF stores genotype likelihoods as Phred-scaled integers (`PL`), $-10 \log_{10}$ of each genotype's likelihood, rounded;[^vcf] differences between them are log-likelihood ratios ×10, and [[Genotype Likelihood]] builds them from base qualities.

### How many bases does a calibration check need?

The observed error rate in a bin of $n$ bases is a binomial proportion ([[Binomial Distribution]]), so the precision of an observed $Q$ depends on $n p$, the expected number of errors. High qualities are expensive to verify: a few errors per $10^4$ bases means hundreds of thousands of bases per bin (Exercise 5).

## Mathematical representation

- **Scale.** $Q(p) = -10 \log_{10} p = -\frac{10}{\ln 10} \ln p \approx -4.343 \ln p$; $p(Q) = 10^{-Q/10} = e^{-Q \ln 10 / 10}$. Its derivative $\frac{dp}{dQ} = -\frac{\ln 10}{10} p \approx -0.230\, p$ says that one unit of $Q$ changes $p$ by about 23 % in relative terms (21 % exactly, for a whole unit).
- **Storage.** $Q_{\text{stored}} = \min(Q_{\max}, \mathrm{round}(Q(p)))$; for Phred+33 FASTQ, $Q_{\max} = 93$ and the character is $\mathrm{chr}(Q + 33)$.[^cock][^sam]
- **Calibration.** For reported quality $q$, with $n_q$ bases of which $m_q$ are wrong, the observed quality is $\hat{Q}_q = -10 \log_{10} \hat{p}_q$, here with pseudo-counts $\hat{p}_q = (m_q + 1)/(n_q + 2)$ to avoid $\log 0$. Calibrated means $\hat{Q}_q \approx q$ for all $q$.
- **Precision of $\hat{Q}$.** By the delta method, $\mathrm{SE}(\hat{p}) = \sqrt{p(1-p)/n}$ and $\mathrm{SE}(\hat{Q}) \approx \frac{10}{\ln 10} \cdot \frac{\mathrm{SE}(\hat{p})}{p} = 4.343 \sqrt{\frac{1-p}{np}}$. A 95 % half-width of $h$ quality units needs $n \ge \left(\frac{1.96 \times 4.343}{h}\right)^2 \frac{1-p}{p}$.
- **Combination.** Either-fails: $Q = -10 \log_{10}\big(1 - \prod_i (1 - p_i)\big)$. Agreement of $k$ independent reads: $P(\text{wrong}) \approx 3 \prod_i (p_i / 3)$, i.e. $Q \approx \sum_i Q_i + 10 (k - 1) \log_{10} 3$ for small $p_i$.

## Computational representation

Conversions with rounding and capping, a calibration check of a simulated overconfident caller, and the two combination rules:

```python
import math
import random


def q_from_p(p: float, q_max: int = 93) -> int:
    """Phred value of an error probability, rounded to an integer and capped (93 = '~' in Phred+33)."""
    return q_max if p <= 10 ** (-q_max / 10) else min(q_max, round(-10 * math.log10(p)))


def p_from_q(q: float) -> float:
    return 10 ** (-q / 10)


def char_from_q(q: int, offset: int = 33) -> str:
    return chr(q + offset)


for p in (0.5, 0.25, 0.1, 0.05, 0.01, 0.002, 1e-3, 1e-12):
    q = q_from_p(p)
    print(f"p={p:<7g} Q={q:<3} char={char_from_q(q)!r} back to p={p_from_q(q):.3g}")

# Calibration: an invented caller that reports Q but is wrong twice as often as it claims.
rng = random.Random(11)
reported = rng.choices([10, 20, 30, 40], weights=[1, 3, 6, 10], k=1_000_000)
tally = {}
for q in reported:
    n, m = tally.get(q, (0, 0))
    wrong = rng.random() < 2 * p_from_q(q)
    tally[q] = (n + 1, m + wrong)
for q, (n, m) in sorted(tally.items()):
    empirical = -10 * math.log10((m + 1) / (n + 2))       # pseudo-counts avoid log(0)
    print(f"reported Q{q}: {n:>6} bases, {m:>5} errors, empirical Q = {empirical:.1f}")


def agree_posterior_q(q1, q2):
    """Two independent reads show the same base; error spread evenly over the 3 other bases, flat prior."""
    p1, p2 = p_from_q(q1), p_from_q(q2)
    right = (1 - p1) * (1 - p2)
    wrong = 3 * (p1 / 3) * (p2 / 3)
    return -10 * math.log10(wrong / (right + wrong))


def either_error_q(q1, q2):
    """Q of an event that fails if either of two independent error sources strikes."""
    return -10 * math.log10(1 - (1 - p_from_q(q1)) * (1 - p_from_q(q2)))


print(round(agree_posterior_q(20, 20), 1), round(agree_posterior_q(30, 10), 1))
print(round(either_error_q(30, 20), 1), round(either_error_q(30, 30), 1))
print(round(10 * math.log10(2), 2), round(-(math.log(10) / 10), 4))
```

```text
p=0.5     Q=3   char='$' back to p=0.501
p=0.25    Q=6   char="'" back to p=0.251
p=0.1     Q=10  char='+' back to p=0.1
p=0.05    Q=13  char='.' back to p=0.0501
p=0.01    Q=20  char='5' back to p=0.01
p=0.002   Q=27  char='<' back to p=0.002
p=0.001   Q=30  char='?' back to p=0.001
p=1e-12   Q=93  char='~' back to p=5.01e-10
reported Q10:  49679 bases,  9918 errors, empirical Q = 7.0
reported Q20: 150740 bases,  2970 errors, empirical Q = 17.1
reported Q30: 300307 bases,   578 errors, empirical Q = 27.1
reported Q40: 499274 bases,    95 errors, empirical Q = 37.2
44.7 44.3
19.6 27.0
3.01 -0.2303
```

The round trip loses at most ±12 % of $p$, and $10^{-12}$ is capped at Q93. A caller wrong twice as often as it claims sits 3 units below the diagonal at every level (the figure above plots these four points). Two agreeing reads add their qualities; two independent failure sources, as base error and mapping error, give a quality just below the weaker one, and two equal sources lose 3 units.

## Worked example

> [!example] Reading a calibration table (invented counts)
> A base caller is checked on a sample of known sequence. In the bin of bases reported at Q30 there are 200,000 bases and 400 errors; in the Q20 bin, 50,000 bases and 400 errors.
> 1. **Q30 bin**: $\hat{p} = 400 / 200{,}000 = 0.002$, observed $Q = -10 \log_{10} 0.002 = 27.0$. Twice the claimed error rate: **overconfident** by 3 units.
> 2. **Q20 bin**: $\hat{p} = 400 / 50{,}000 = 0.008$, observed $Q = 21.0$: slightly **underconfident**.
> 3. **Precision**: 400 errors per bin give $\mathrm{SE}(\hat{Q}) \approx 4.343 / \sqrt{400} = 0.22$ units, so both deviations are real, not noise.
> 4. **Consequence**: a variant caller would treat a Q30 mismatch as 1-in-1,000 noise when it is 1-in-500 noise; with many reads, those extra errors accumulate into false evidence. A recalibration table mapping 30 → 27 and 20 → 21 corrects them ([[Base Quality Score Recalibration]]).

## Common misconceptions

> [!warning] "Q30 means 30 % (or 30 per 1,000) errors"
> $Q = 30$ means $p = 10^{-3}$: one error in 1,000.[^ewing] The scale is logarithmic: Q40 has 100 times fewer errors than Q20, not half as many.

> [!warning] "A quality is a measurement of the base"
> It is the base caller's estimate of an error probability, derived from features of the signal.[^ewing] It is right only if the caller is calibrated, which must be checked against known sequence, per cycle and context if possible.[^nakamura]

> [!warning] "The qualities of agreeing reads can always be added"
> Adding qualities assumes independent errors. Duplicate reads and overlapping mates repeat the same molecule, and context-specific errors repeat across reads;[^nakamura] counting them as independent evidence turns one error into false confidence.

> [!warning] "MAPQ, base quality and QUAL measure the same thing"
> They share a scale, not a meaning: a base call being wrong, a placement being wrong, a site having no variant.[^sam][^vcf] A Q40 base in a MAPQ 0 read is worthless evidence for that locus.

## Exercises

> [!question] Exercise 1 (L2)
> Convert Q13, Q17, Q27 and Q35 to error probabilities, and $p = 0.2$ and $p = 0.0005$ to Phred values. How many units of $Q$ divide the error probability by 5?

> [!success]- Solution
> $p = 10^{-Q/10}$: Q13 → 0.0501, Q17 → 0.020, Q27 → 0.002, Q35 → $3.16 \times 10^{-4}$. $Q = -10 \log_{10} p$: 0.2 → 6.99 (stored as 7), 0.0005 → 33.01 (stored as 33). Dividing $p$ by 5 adds $10 \log_{10} 5 = 6.99$ units.

> [!question] Exercise 2 (L2)
> A read of 100 bases is all Q40 except 5 bases at Q10. Which bases dominate its expected number of errors? Use the rules of the scale, not a calculator.

> [!success]- Solution
> The 95 Q40 bases contribute $95 \times 10^{-4} \approx 0.01$; the 5 Q10 bases contribute $5 \times 0.1 = 0.5$, fifty times more. On a log scale a few low qualities dominate the sum of probabilities, which is why reads are summarized by expected errors and not by mean $Q$ ([[FASTQ Format#Advanced (L3)]]).

> [!question] Exercise 3 (L2)
> In the calibration figure, the simulated caller is wrong twice as often as it reports. Without computing, where would a caller wrong half as often as it reports lie? And a caller whose reported Q30 bases are wrong 1 time in 300?

> [!success]- Solution
> Half the errors: 3 units **above** the diagonal (underconfident). Wrong 1 time in 300: $-10 \log_{10}(1/300) = 24.8$, so 5.2 units below the diagonal at Q30, an overconfident caller.

> [!question] Exercise 4 (L3)
> (a) A Q30 base lies in a read mapped with MAPQ 13. Give the probability that this base is a wrong observation of the locus (either error), as $p$ and as $Q$. (b) Two independent reads show the same base at qualities Q20 and Q30. Give the posterior quality of that base. (c) Why would (b) be wrong if the two reads were PCR duplicates?

> [!success]- Solution
> (a) $p = 1 - (1 - 10^{-3})(1 - 10^{-1.3}) = 0.0511$, $Q = 12.9$: the mapping dominates. (b) $\frac{p_1 p_2 / 3}{(1-p_1)(1-p_2) + p_1 p_2/3}$ with $p_1 = 0.01$, $p_2 = 0.001$ gives Q54.7, close to $20 + 30 + 4.8$. (c) Duplicates come from one molecule: a polymerase error made before or during amplification appears in both copies, so they are one observation, not two, and the posterior should stay near the single-read value ([[Duplicate Read]]).

> [!question] Exercise 5 (L3, Python)
> How many bases of known sequence must a calibration check observe in one bin to estimate the observed quality within ±1 unit (95 %) at Q20, Q30 and Q40? Use the delta-method formula.

> [!success]- Solution
> ```python
> import math
>
> def bases_needed(q, half_width=1.0, z=1.96):
>     """Bases to estimate an error rate of quality q within +/- half_width Q units (normal approximation)."""
>     pq = 10 ** (-q / 10)
>     return math.ceil((z * 10 / math.log(10) / half_width) ** 2 * (1 - pq) / pq)
>
> print([(q, bases_needed(q)) for q in (20, 30, 40)])
> # [(20, 7174), (30, 72385), (40, 724499)]
> ```
> Each 10 units of quality costs 10 times more bases: about 72 expected errors are needed in any bin, whatever the quality. Verifying Q40 needs about $7 \times 10^5$ bases of known truth per bin, and a recalibration with many cycle × context bins multiplies that, which is why it runs on whole runs, not on single reads.

> [!question] Exercise 6 (L3)
> A VCF record has `QUAL` 50. What does the value state, and which assumptions about the reads does it inherit?

> [!success]- Solution
> $\Pr(\text{no variant}) = 10^{-5}$ under the caller's model.[^vcf] The model multiplies per-read evidence built from base and mapping qualities, so the value is only as good as their calibration and their independence: overconfident base qualities, duplicates counted as independent reads, or systematic context errors[^nakamura] all inflate `QUAL` ([[Variant Calling]], [[Variant Filtering]]).

## Mastery checklist

- [ ] 1 Recognized: I can state $Q = -10 \log_{10} p$ and say what Q10, Q20, Q30 and Q40 mean.
- [ ] 2 Understood: I can convert mentally with the +10 and +3 rules, and explain what calibration means and why a quality is an estimate.
- [ ] 3 Practiced: I can compute observed qualities from counts, the number of bases a calibration check needs, and the quality of combined evidence, in Python.
- [ ] 4 Applied: in [[10-genomic-pipeline]], I compared reported and observed base qualities on reads of a sample with a known reference, per quality bin.
- [ ] 5 Explained: I can explain how base, mapping and variant qualities share one scale, how they combine, and when independence fails.

## References

[^ewing]: [[Ewing 1998 - Base-Calling of Automated Sequencer Traces Using Phred - Error Probabilities]], *Genome Research* 8(3):186-194 (error probability per base call; quality values as log-transformed error probabilities, 1/1000 → 30; use by phrap and consed).
[^cock]: [[Cock 2010 - The Sanger FASTQ File Format]], *Nucleic Acids Research* 38(6):1767-1771 (Phred+33, range 0 to 93).
[^sam]: [[GA4GH hts-specs]], `SAMv1`: Phred scale definition, and §1.4 "The alignment section: mandatory fields" (MAPQ, 255 when not available; QUAL as Phred+33).
[^vcf]: [[GA4GH hts-specs]], `VCFv4.5`, §1.6.1 "Fixed fields" (QUAL) and the genotype fields (PL, Phred-scaled genotype likelihoods).
[^wenger]: [[Wenger 2019 - Accurate Circular Consensus Long-Read Sequencing Improves Variant Detection and Assembly of a Human Genome]], *Nature Biotechnology* 37:1155-1162 (predicted accuracy median Q30, mean Q27, against 99.8 % read concordance).
[^nakamura]: [[Nakamura 2011 - Sequence-Specific Error Profile of Illumina Sequencers]], *Nucleic Acids Research* 39:e90 (sequence-specific miscalls).
[^gtn]: [[Galaxy Training Network - Training Material]], topic "Sequence analysis", tutorial "Quality Control" (Q20 trimming threshold; quality per position).
