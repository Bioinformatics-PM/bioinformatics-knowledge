---
aliases:
  - Basecalling
  - Base Caller
  - Appel de bases
tags:
  - type/concept
  - domain/bioinformatics
  - domain/statistics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Sequencing Read]]"
  - "[[Next-Generation Sequencing]]"
  - "[[Sanger Sequencing]]"
  - "[[Bayes' Theorem]]"
  - "[[Binomial Distribution]]"
related:
  - "[[Phred Quality Score]]"
  - "[[FASTQ Format]]"
  - "[[Long-Read Sequencing]]"
  - "[[Base Quality Score Recalibration]]"
  - "[[Fluorescence]]"
  - "[[Neural Network]]"
  - "[[Model Calibration]]"
  - "[[Measurement Error]]"
  - "[[DNA Methylation]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Ewing 1998 - Base-Calling of Automated Sequencer Traces Using Phred - Error Probabilities]]"
  - "[[Shendure 2008 - Next-Generation DNA Sequencing]]"
  - "[[Bentley 2008 - Accurate Whole Human Genome Sequencing Using Reversible Terminator Chemistry]]"
  - "[[Goodwin 2016 - Coming of Age - Ten Years of Next-Generation Sequencing Technologies]]"
  - "[[Nakamura 2011 - Sequence-Specific Error Profile of Illumina Sequencers]]"
  - "[[Wenger 2019 - Accurate Circular Consensus Long-Read Sequencing Improves Variant Detection and Assembly of a Human Genome]]"
  - "[[Wick 2019 - Performance of Neural Network Basecalling Tools for Oxford Nanopore Sequencing]]"
  - "[[Cock 2010 - The Sanger FASTQ File Format]]"
---

# Base Calling

> [!abstract]
> Base calling turns the raw physical signal of a sequencer (fluorescence images, light pulses, an electric current) into bases, each with an estimated probability of being wrong; how the signal is produced, and above all whether it comes with a clock of one base per step, decides which errors the reads will contain.

## Definition

**Base calling** is the inference of a base sequence from the raw signal recorded by a sequencer, together with an estimate, for each base, of the probability that the call is wrong.[^ewing][^bentley][^wick] The phred program for Sanger traces introduced the second half of the task: it estimated an error probability for every call from parameters computed from the trace, and reported it on a logarithmic scale ([[Phred Quality Score]]).[^ewing] Every platform since outputs bases with qualities, written to [[FASTQ Format|FASTQ]].[^cock]

## Why it matters

- **Qualities are born here.** Every Phred value in a FASTQ file is the base caller's estimate, so trimming, mapping and variant calling inherit its accuracy and its biases ([[Phred Quality Score]], [[Base Quality Score Recalibration]]).
- **The error profile shapes the pipeline.** Substitution-dominated short reads suit mismatch-tolerant mappers and per-base variant models; indel-prone single-molecule reads need gap-tolerant alignment and consensus polishing ([[Long-Read Sequencing]], [[Long-Read Alignment]]).
- **Systematic errors survive depth.** Errors triggered by the sequence context recur in many reads at the same position, so they bias coverage and can mimic variants;[^nakamura] a consensus removes random errors but not systematic ones.[^wick]
- **The base caller is software, and changes.** Different nanopore base callers give different reads from the same signal, and models trained on data from the right organism make fewer errors at methylation motifs.[^wick] Keeping raw signal allows re-calling later.

## Core (L2)

### One pipeline, four signals

```mermaid
flowchart LR
    S["raw signal<br/>images, trace,<br/>pulses, current"] --> N["normalize and correct<br/>background, cross-talk,<br/>phasing"]
    N --> E["segment into<br/>base-sized events"]
    E --> C["classify each event<br/>(most probable base)"]
    C --> P["estimate the error<br/>probability of each call"]
    P --> F["FASTQ: bases +<br/>Phred qualities"]
```

| Platform | Raw signal | Clock: one base per step? | Main sources of error |
|---|---|---|---|
| Sanger | four-colour fluorescence trace, one peak per base, from a size separation ([[Sanger Sequencing]]) | no: peaks must be located and counted | peak spacing and overlap; phred derives error probabilities from trace parameters[^ewing] |
| Illumina (reversible terminators) | one image per cycle and dye channel; one cluster gives one intensity vector per cycle[^bentley] | **yes**: the 3' block allows one base per cycle | colour confusion, rising along the read through phasing;[^shendure] context-specific miscalls at some motifs[^nakamura] |
| PacBio (single-molecule real-time) | light pulses as a single polymerase incorporates labelled nucleotides[^goodwin] | no: pulses come at the polymerase's own pace | missed or extra pulses; largely independent between passes, so a circular consensus reaches 99.8 %[^wenger] |
| Oxford Nanopore | ionic current as one strand passes through a protein pore[^goodwin] | no: the strand moves at a variable speed | signal shared by neighbouring bases; systematic errors, for example at methylation motifs and in homopolymers[^wick] |

### Why the error profiles differ

The decisive difference is the **clock**. With reversible terminators, the chemistry adds exactly one base per cycle, so the number of bases is known and a homopolymer `AAAA` takes four separate cycles: errors are wrong colours, that is, **substitutions**, and they grow toward the 3' end as the cluster dephases.[^shendure] Without a clock, the base caller must also decide **how many** bases the signal contains. A missed or doubled event becomes a deletion or an insertion, and where consecutive events look alike, as in a homopolymer, their number must be inferred from duration: **indels**, concentrated in homopolymers. Pyrosequencing, which adds unblocked nucleotides, had the same weakness ([[Next-Generation Sequencing]], Exercise 1).[^shendure]

### Random and systematic errors

An error is **random** if it strikes a given position in a few reads independently of each other; it is **systematic** if the same position is miscalled in many reads, because the signal there is itself misleading. Random errors vanish in a majority vote over reads or over passes of one molecule: this is how PacBio circular consensus sequencing turns error-prone passes into accurate HiFi reads.[^wenger] Systematic errors give a wrong consensus whatever the depth: GGC motifs and inverted repeats on early Illumina instruments,[^nakamura] methylation motifs in nanopore reads.[^wick]

### From call to quality

The caller picks the most probable base and reports its probability of being wrong, $p$, as $Q = -10 \log_{10} p$.[^ewing] The value is a model estimate. A base caller trained on data that do not resemble the run, or a noise model that is too optimistic, gives qualities that are systematically off (Worked example): this is why qualities are checked against known sequence ([[Phred Quality Score]], [[Base Quality Score Recalibration]]).

## Advanced (L3)

- **Base calling is classification under uncertainty.** For each event, the caller computes a posterior distribution over the four bases, $P(b \mid \text{signal})$, from a model of how each base produces signal ([[Bayes' Theorem]]). The Illumina case is a linear unmixing problem (dye cross-talk across channels, phasing across cycles) followed by a choice ([[Next-Generation Sequencing#Advanced (L3)]]); the nanopore case is a sequence-to-sequence translation of a current trace into bases, solved with [[Neural Network|neural networks]] trained on reads of known sequence.[^wick]
- **Training data and model size are choices.** Larger networks gave more accurate reads and consensus but called more slowly; training on data of the same taxon reduced errors at its methylation motifs.[^wick] Errors at methylation motifs are systematic: a modified base changes the signal in every read of the motif, so a model that has not learnt it miscalls it every time, and only consensus accuracy reveals it.[^wick]
- **Read accuracy and consensus accuracy measure different things.** One nanopore base caller version had lower read accuracy (Q8.9) but higher consensus accuracy (Q22.8) than its predecessors:[^wick] it traded random errors, which the consensus removes, for fewer systematic ones, which it cannot. Choose the base caller by the accuracy that matters downstream.
- **Consensus as error correction.** If each of $n$ passes is wrong with probability $e$, independently, a majority vote is wrong with a binomial tail probability that falls geometrically with $n$ (computed below); the same logic underlies polishing of assemblies and the use of depth by variant callers ([[Variant Calling]]).

## Mathematical representation

- **Posterior and quality.** For a signal $x$ and bases $b \in \{A, C, G, T\}$ with prior $\pi_b$ and likelihood $f(x \mid b)$:
$$P(b \mid x) = \frac{\pi_b f(x \mid b)}{\sum_{b'} \pi_{b'} f(x \mid b')}, \qquad \hat{b} = \arg\max_b P(b \mid x), \qquad Q = -10 \log_{10}\big(1 - P(\hat{b} \mid x)\big).$$
  > [!tip] In plain words
  > For each base, multiply how likely it was beforehand by how well it explains the signal, then divide by the total so that the four results add up to 1. Keep the base with the largest share, and turn the remaining doubt into a quality.
- **Toy four-channel model.** If $x \in \mathbb{R}^4$ and $x \mid b \sim \mathcal{N}(\mu e_b, \sigma^2 I)$, with $e_b$ the unit vector of channel $b$ and a uniform prior, then $\lVert x - \mu e_b \rVert^2 = \lVert x \rVert^2 - 2\mu x_b + \mu^2$, and the terms that do not depend on $b$ cancel:
$$P(b \mid x) = \frac{\exp(\mu x_b / \sigma^2)}{\sum_{b'} \exp(\mu x_{b'} / \sigma^2)},$$
a softmax of the intensities. The quality depends on the gaps between channels **scaled by** $\mu / \sigma^2$: the same intensities give a high or a low $Q$ depending on the assumed noise $\sigma$.
  > [!tip] In plain words
  > Each base gets a share that grows very fast with the brightness of its channel, and the four shares add up to 1. Four equally bright channels give 25 % each. The smaller the noise $\sigma$, the more a given gap in brightness settles the matter.
- **Counting without a clock (toy model, an assumption of this note).** Suppose the signal level depends only on the $k$ bases inside the pore and each position produces one event of random duration with mean $m$. A run of $n \ge k$ identical bases yields $j = n - k + 1$ events with the same level, so their number must be estimated from their total duration $T$: $\hat{j} = \mathrm{round}(T / m)$. With independent durations of standard deviation $v$, $\mathrm{sd}(T) = v\sqrt{j}$ grows with the run, so long homopolymers are miscounted more often.
- **Majority consensus.** With $n$ passes, independent errors of probability $e$, and an error counted whenever at least half the passes are wrong:
$$P_{\text{cons}} = \sum_{w = \lceil n/2 \rceil}^{n} \binom{n}{w} e^w (1 - e)^{n - w}.$$
A systematic error with probability $s$ per position is the same in all passes, so the consensus keeps error probability $s$.
  > [!tip] In plain words
  > Add up the chances of all the cases where at least half of the $n$ passes are wrong. With 3 passes and 10 % of errors, that means 2 or 3 wrong passes: 2.8 % instead of 10 %.

## Computational representation

The three models above, on invented numbers: posterior and quality for two Illumina-like cycles under two noise levels, the homopolymer counting problem, and the majority consensus of $n$ passes.

```python
import math
import random

BASES = "ACGT"


def posterior(intensity, mu=0.9, sigma=0.2):
    """P(base | four-channel intensity) for the toy model x ~ N(mu * e_b, sigma^2 I), uniform prior."""
    loglik = [-sum((x - (mu if i == j else 0.0)) ** 2 for i, x in enumerate(intensity)) / (2 * sigma ** 2)
              for j in range(4)]
    top = max(loglik)
    w = [math.exp(v - top) for v in loglik]
    return [v / sum(w) for v in w]


def call(intensity, **model):
    post = posterior(intensity, **model)
    b = max(range(4), key=post.__getitem__)
    p_error = max(1 - post[b], 1e-4)                 # cap at Q40
    return BASES[b], round(-10 * math.log10(p_error))


for cycle in ([0.08, 0.80, 0.10, 0.03], [0.20, 0.38, 0.30, 0.10]):   # invented intensities
    print(cycle, call(cycle), call(cycle, sigma=0.1))


# Toy nanopore: the current level is set by the k = 3 bases in the pore; a run of identical
# bases gives identical consecutive levels, so the caller must count bases from the time spent.
def homopolymer_length_estimate(n, k=3, mean_dwell=8.0, shape=3.0, rng=None):
    """Estimate run length n from the total dwell of its n - k + 1 indistinguishable events."""
    events = n - k + 1
    total = sum(rng.gammavariate(shape, mean_dwell / shape) for _ in range(events))
    return round(total / mean_dwell) + k - 1


rng = random.Random(3)
for n in range(3, 10):
    hits = sum(homopolymer_length_estimate(n, rng=rng) == n for _ in range(20_000))
    print(n, round(hits / 20_000, 3))


def majority_error(e, passes):
    """P(at least half of the passes are wrong), errors independent across passes."""
    return sum(math.comb(passes, w) * e ** w * (1 - e) ** (passes - w)
               for w in range(math.ceil(passes / 2), passes + 1))


for n in (1, 3, 5, 7, 9):
    p = majority_error(0.10, n)
    print(n, f"{p:.2e}", round(-10 * math.log10(p), 1))
```

```text
[0.08, 0.8, 0.1, 0.03] ('C', 40) ('C', 40)
[0.2, 0.38, 0.3, 0.1] ('C', 8) ('C', 31)
3 0.636
4 0.458
5 0.383
6 0.33
7 0.299
8 0.275
9 0.262
1 1.00e-01 10.0
3 2.80e-02 15.5
5 8.56e-03 20.7
7 2.73e-03 25.6
9 8.91e-04 30.5
```

Three lessons. The ambiguous cycle gets Q8 or Q31 depending only on the assumed noise: qualities need calibration. In the clockless toy, the chance of counting a homopolymer correctly falls from 0.64 (3 bases) to 0.26 (9 bases), while runs shorter than $k$ are counted exactly because their events differ. Nine independent passes at an invented 10 % error per pass reach Q30, the logic of circular consensus;[^wenger] the dwell-time distribution and error rates here are invented, not those of any instrument.

## Worked example

> [!example] Posterior and quality of one ambiguous cycle (invented intensities)
> Intensities (A, C, G, T) = (0.20, 0.38, 0.30, 0.10), model $\mu = 0.9$, $\sigma = 0.2$, so $\mu/\sigma^2 = 22.5$.
> 1. **Scores** $\mu x_b / \sigma^2$: A 4.50, C 8.55, G 6.75, T 2.25.
> 2. **Relative weights** $e^{\text{score} - 8.55}$: C 1, G $e^{-1.80} = 0.165$, A $e^{-4.05} = 0.017$, T $e^{-6.30} = 0.002$; sum 1.184.
> 3. **Posterior** of C: $1 / 1.184 = 0.844$; error probability $p = 0.156$; $Q = -10 \log_{10} 0.156 = 8.1$, reported as 8.
> 4. **Same cycle, $\sigma = 0.1$**: $\mu/\sigma^2 = 90$, the C-G gap becomes $0.08 \times 90 = 7.2$, $p \approx e^{-7.2} = 7.5 \times 10^{-4}$, Q31.
> 5. **Interpretation**: the call (C) is the same, its quality is not. If the cycle's real noise is 0.2, a caller assuming 0.1 claims Q31 for a base that is wrong about 16 % of the time. Only a comparison with known sequence tells which quality is right ([[Phred Quality Score#Core (L2)]]).

## Common misconceptions

> [!warning] "The sequencer reads the bases directly"
> It records light or current; bases and qualities are inferred by software from a model of that signal.[^ewing][^wick] Two base callers can give two different reads from the same raw data.[^wick]

> [!warning] "More depth corrects any sequencing error"
> Depth and consensus remove random errors only. Context-specific errors recur at the same positions in many reads[^nakamura] and give a wrong consensus at any depth.[^wick]

> [!warning] "Long reads are inaccurate"
> Single passes are less accurate than short reads,[^goodwin] but circular consensus reads reached 99.8 %, comparable to short reads,[^wenger] and nanopore consensus accuracy is far above read accuracy.[^wick] What matters is which errors remain, random or systematic.

> [!warning] "Short reads have no indels because the chemistry is accurate"
> Reversible-terminator reads rarely contain indels because of the clock of one base per cycle, not because each call is better; their errors are substitutions instead.[^shendure]

## Exercises

> [!question] Exercise 1 (L2)
> Three invented reads are aligned to the same true sequence `ACGTTTTTGCA`: read 1 `ACGTTTTGCA`, read 2 `ACGTTTTTGTA`, read 3 `ACGTTTTTTGCA`. Name the error in each, and say which platform family each error is typical of, with the reason.

> [!success]- Solution
> Read 1 lost one T of the homopolymer (deletion); read 3 gained one (insertion); read 2 has C → T at position 10 (substitution). The indels in the homopolymer are typical of clockless platforms (single-molecule real-time, nanopore, and pyrosequencing), which must count identical events; the substitution is typical of reversible-terminator reads, where the number of bases is fixed by the cycles and only the colour can be wrong.[^shendure]

> [!question] Exercise 2 (L2)
> With the toy model ($\mu = 0.9$, $\sigma = 0.2$), call the cycle (A, C, G, T) = (0.05, 0.10, 0.75, 0.70) and give its quality. What could produce two bright channels in one cluster?

> [!success]- Solution
> Scores: G $22.5 \times 0.75 = 16.875$, T $15.75$; weight of T relative to G $e^{-1.125} = 0.325$, A and C negligible. $P(G) = 1/1.325 = 0.755$, $p = 0.245$, $Q = 6$; the code prints `('G', 6)` and posterior `[0.0, 0.0, 0.755, 0.245]`. Two bright channels mean two signals in one cluster: strong phasing (the next or previous base shines too), or a mixed cluster grown from two different molecules ([[Next-Generation Sequencing]]).

> [!question] Exercise 3 (L2, Python)
> With `majority_error`, find the smallest odd number of independent passes that brings a majority consensus to Q30 or better when the per-pass error is 10 %, then 15 %.

> [!success]- Solution
> ```python
> for e in (0.10, 0.15):
>     n = next(n for n in range(1, 60, 2) if majority_error(e, n) <= 1e-3)
>     print(e, n, f"{majority_error(e, n):.2e}")
> ```
> Output: `0.1 9 8.91e-04` and `0.15 15 6.10e-04`. A 50 % higher per-pass error requires 15 passes instead of 9, so molecules must be shorter (more passes around the circle) or reads longer: a trade-off between read length and accuracy that only exists because the errors are independent between passes.

> [!question] Exercise 4 (L3, Python)
> At one position covered by 40 reads, 12 show the same non-reference base. Compute the probability of 12 or more such reads if errors are random at 0.5 % per read, and if a systematic error makes 30 % of reads miscall that position. What does this mean for a variant caller?

> [!success]- Solution
> ```python
> import math
>
> def tail(n, k, p):
>     return sum(math.comb(n, w) * p ** w * (1 - p) ** (n - w) for w in range(k, n + 1))
>
> print(f"{tail(40, 12, 0.005):.1e}", f"{tail(40, 12, 0.30):.2f}")
> ```
> Output: `1.2e-18 0.56`. Under random errors, 12 of 40 is impossible to explain by error and looks like a heterozygous variant. Under a 30 % systematic error, it is the expected outcome. A caller that assumes independent errors will call a false variant at such motifs,[^nakamura] which is why callers and filters also look at sequence context and strand balance ([[Variant Calling]], [[Variant Filtering]]).

> [!question] Exercise 5 (L3, Python)
> In the homopolymer toy, rerun the counting for runs of 3, 5, 7 and 9 bases with dwell-time shape 3 (variable) and 30 (regular). Explain the result, and name two ways a real platform or base caller could reduce homopolymer errors.

> [!success]- Solution
> ```python
> rng = random.Random(3)
> for shape in (3.0, 30.0):
>     print(shape, [round(sum(homopolymer_length_estimate(n, shape=shape, rng=rng) == n
>                              for _ in range(20_000)) / 20_000, 3) for n in (3, 5, 7, 9)])
> ```
> Output: `3.0 [0.636, 0.377, 0.296, 0.256]`, then `30.0 [0.991, 0.886, 0.784, 0.702]`. The coefficient of variation of a gamma duration is $1/\sqrt{\text{shape}}$, so regular durations make $T/m$ a good event counter; even then the error grows with run length, since $\mathrm{sd}(T) \propto \sqrt{j}$. Remedies: make the signal change inside a run (a pore whose signal depends on more positions, or a second reading of the strand), or model durations explicitly in the base caller; adding a transducer to a nanopore base caller's network improved its homopolymer calls.[^wick]

## Mastery checklist

- [ ] 1 Recognized: I can say what a base caller takes as input and what it outputs.
- [ ] 2 Understood: I can explain, platform by platform, why short reads have substitutions and clockless single-molecule reads have indels, and the difference between random and systematic errors.
- [ ] 3 Practiced: I can compute a posterior and a quality from intensities, and the error of a majority consensus, by hand and in Python.
- [ ] 4 Applied: in [[10-genomic-pipeline]], I compared the error types of a real short-read and a real long-read dataset after mapping (mismatches versus indels, homopolymers).
- [ ] 5 Explained: I can explain why base-caller qualities need calibration, why read accuracy and consensus accuracy differ, and when re-calling raw data is worth it.

## References

[^ewing]: [[Ewing 1998 - Base-Calling of Automated Sequencer Traces Using Phred - Error Probabilities]], *Genome Research* 8(3):186-194 (error probability for each call from trace parameters; quality values on a log scale).
[^shendure]: [[Shendure 2008 - Next-Generation DNA Sequencing]], *Nature Biotechnology* 26(10):1135-1145 (reversible terminators versus pyrosequencing; substitution versus homopolymer errors; dephasing).
[^bentley]: [[Bentley 2008 - Accurate Whole Human Genome Sequencing Using Reversible Terminator Chemistry]], *Nature* 456:53-59 (images of clusters analysed into sequence).
[^goodwin]: [[Goodwin 2016 - Coming of Age - Ten Years of Next-Generation Sequencing Technologies]], *Nature Reviews Genetics* 17:333-351 (single-molecule real-time and nanopore sequencing; long reads less accurate per base).
[^nakamura]: [[Nakamura 2011 - Sequence-Specific Error Profile of Illumina Sequencers]], *Nucleic Acids Research* 39:e90 (miscalls at inverted repeats and GGC motifs; coverage bias).
[^wenger]: [[Wenger 2019 - Accurate Circular Consensus Long-Read Sequencing Improves Variant Detection and Assembly of a Human Genome]], *Nature Biotechnology* 37:1155-1162 (circular consensus, HiFi reads at 99.8 %).
[^wick]: [[Wick 2019 - Performance of Neural Network Basecalling Tools for Oxford Nanopore Sequencing]], *Genome Biology* 20:129 (neural-network base callers; read versus consensus accuracy; systematic errors at methylation motifs; training data and model size; homopolymer calls).
[^cock]: [[Cock 2010 - The Sanger FASTQ File Format]], *Nucleic Acids Research* 38(6):1767-1771 (bases with per-base qualities in FASTQ).
