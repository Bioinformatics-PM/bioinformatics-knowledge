---
aliases:
  - Lander-Waterman Theory
  - Lander-Waterman Statistics
  - LW Model
  - Modèle de Lander-Waterman
tags:
  - type/concept
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Shotgun Sequencing]]"
  - "[[Sequencing Coverage]]"
  - "[[Poisson Distribution]]"
  - "[[Exponential Distribution]]"
  - "[[Expected Value]]"
related:
  - "[[Genome Assembly]]"
  - "[[Poisson Process]]"
  - "[[Negative Binomial Distribution]]"
  - "[[De Bruijn Graph]]"
  - "[[Overlap-Layout-Consensus]]"
  - "[[K-mer Spectrum]]"
  - "[[Whole-Genome Sequencing]]"
projects: []
sources:
  - "[[Lander 1988 - Genomic Mapping by Fingerprinting Random Clones]]"
  - "[[Venter 2001 - The Sequence of the Human Genome]]"
  - "[[Vurture 2017 - GenomeScope - Fast Reference-Free Genome Profiling from Short Reads]]"
---

# Lander-Waterman Model

> [!abstract]
> The Lander-Waterman model treats shotgun reads as dropped at random on a genome and predicts, from coverage, read length and genome size alone, how much of the genome stays unread and how many contigs and gaps to expect.

## Definition

The **Lander-Waterman model** describes a shotgun experiment in which $N$ fragments of length $L$ start at independent, uniformly random positions of a genome of length $G$, and two fragments are joined when they overlap by at least $T$ bases. It predicts the expected number of **islands** (groups of joined fragments, the contigs of sequencing) and of gaps, as functions of the redundancy (coverage) and of the overlap needed for detection.[^lw] Lander and Waterman derived it in 1988 for physical maps built from fingerprinted random clones; the same mathematics was later applied to sequencing reads.[^lw]

## Why it matters

- **Planning a sequencing run.** It turns "how many reads should I buy?" into a formula: the coverage needed for a target number of gaps or a target contig length ([[Sequencing Coverage]], [[Whole-Genome Sequencing]]).
- **A baseline for assemblies.** It gives the contigs expected from undersampling alone. An assembly with far more contigs than this baseline is fragmented by something else: repeats, uneven coverage or errors ([[Genome Assembly]]).
- **It reappears with k-mers.** In a [[De Bruijn Graph]], two reads are connected only through shared $(k-1)$-mers, which makes the effective overlap threshold $k - 1$: the model then predicts breaks from the k-mer coverage (Advanced).

## Core (L2)

### Parameters

| Symbol | Meaning |
|---|---|
| $G$ | genome length (bp) |
| $N$, $L$ | number of reads, read length |
| $c = NL/G$ | coverage (mean depth) |
| $T$, $\theta = T/L$ | minimum detectable overlap, as bases and as a fraction of $L$ |
| $\sigma = 1 - \theta$ | the fraction of a read in which the next read must start to be joined |

Assumptions: read starts independent and uniform, all reads of length $L$, every overlap of at least $T$ bases detected and no false overlap, a genome without repeats.[^lw]

### Predictions

| Quantity | Expected value |
|---|---|
| Fraction of the genome covered | $1 - e^{-c}$ |
| Number of contigs (islands) | $N e^{-c\sigma}$ |
| Reads per contig | $e^{c\sigma}$ |
| Contig length (bp) | $L\left[\dfrac{e^{c\sigma} - 1}{c} + 1 - \sigma\right]$ |
| Uncovered stretches ("true gaps") | $N e^{-c}$, of mean length $L/c$ |

All follow from one fact, derived below: a read is the last of its contig when no other read starts in the $\sigma L$ positions after its own start, which happens with probability $e^{-c\sigma}$.

![[lander-waterman-contigs-vs-coverage.svg]]

*Expected contigs for an invented 1 Mb genome and 100 bp reads, with the simulation of the code below.*

Three lessons from the figure:

1. **The number of contigs first rises.** At low coverage each new read starts a new island; the count peaks at $c = 1/\sigma$, where it equals $G/(eL\sigma)$, then falls.
2. **Then it falls exponentially.** Each extra unit of coverage divides the number of contigs by about $e^{\sigma}$ (once $c$ is large), and multiplies their mean length by the same factor. Doubling coverage does far more than halve the contigs.
3. **The detection threshold matters.** Requiring 20% overlap ($\theta = 0.2$) multiplies the contig count by $e^{0.2c}$: about 5 at $c = 8$ (26.8 against 132.9 in the code output).

## Advanced (L3)

### The k-mer version

In a [[De Bruijn Graph]] two reads are linked only if they share a $(k-1)$-mer, so the effective threshold is $T = k - 1$ and

$$c\sigma = c\,\frac{L - k + 1}{L} = c_k,$$

the **k-mer coverage**, the mean number of reads containing a given k-mer. Breaks due to undersampling are therefore expected about $N e^{-c_k}$ times: a larger $k$ lowers $c_k$ and multiplies the gaps (Exercise 3), one side of the trade-off in the choice of $k$. The same $c_k$ sets the position of the main peak of the [[K-mer Spectrum]].

> [!tip] In plain words
> A read of $L$ bases contains only $L - k + 1$ k-mers, so coverage counted in k-mers is lower than in bases. With $c = 30$, reads of 100 bases and $k = 51$, half of it is lost: $c_k = 15$.

### Where the model breaks

> [!warning] Model limitations
> - **Coverage is uneven.** Real read depth is overdispersed relative to a Poisson distribution,[^vurture] for example because of GC bias. If the local rate of reads is itself random, gamma-distributed with shape $r$ and mean $c$, the uncovered fraction becomes $(1 + c/r)^{-r}$ instead of $e^{-c}$ (Mathematical representation), much larger for small $r$ (Exercise 5). The depth is then [[Negative Binomial Distribution|negative binomial]].
> - **Repeats.** The model counts breaks due to missing reads only. A real assembly also stops at every repeat longer than the reads (or than $k$), at any coverage ([[Genome Assembly]]).
> - **Errors** hide overlaps, which acts like a larger $\theta$; **ends** of linear chromosomes and variable read lengths shift the counts slightly.
>
> The model is therefore a best case: it tells you when coverage is not the problem.

### Historical use

The formulas were first written for clone-based physical maps and later applied to shotgun sequencing.[^lw] For Celera's whole-genome shotgun of the human genome, 5.11-fold coverage[^venter] leaves an expected $10^5$ contigs (Exercise 4), which is why its paired plasmid-end reads, building scaffolds, were essential.[^venter]

## Mathematical representation

**Read starts as a Poisson process.** With $N$ starts uniform on $[0, G)$ and $N, G$ large, the starts form approximately a [[Poisson Process]] of rate $a = N/G = c/L$ per base: the number of starts in any window of length $w$ is $\mathrm{Pois}(aw)$, and the distance $X$ between consecutive starts is $\mathrm{Exp}(a)$.

**Covered fraction.** A base is covered if a read starts in the $L$ positions before it: $P(\text{uncovered}) = e^{-aL} = e^{-c}$.

**Contigs.** The read starting at $x$ is joined to the next read only if that read starts in $(x, x + \sigma L]$, i.e. overlaps it by at least $L - \sigma L = T$ bases. So each read ends a contig with probability $p = e^{-a\sigma L} = e^{-c\sigma}$. Every contig has exactly one last read, hence

$$\mathbb{E}[\text{contigs}] = N e^{-c\sigma}.$$

> [!tip] In plain words
> Each read has a chance $e^{-c\sigma}$ of being the last of its contig, because no other read starts soon enough after it. Multiply by the number of reads. With 10,000 reads and $c\sigma = 5$, about 67 contigs.

**Reads per contig.** Starting from its first read, a contig continues with probability $1 - p$ at each read, so its read count $J$ is geometric with $\mathbb{E}[J] = 1/p = e^{c\sigma}$.

**Contig length.** The contig spans its $J - 1$ joining steps plus one full read: length $= L + \sum_{i=1}^{J-1} X_i$, where each step is an exponential conditioned on $X \le \sigma L$. With $t = \sigma L$,

$$\mathbb{E}[X \mid X \le t] = \frac{1}{a} - \frac{t e^{-at}}{1 - e^{-at}},$$

and since $\mathbb{E}[J] - 1 = e^{c\sigma} - 1$ and $(e^{c\sigma} - 1)\dfrac{e^{-c\sigma}}{1 - e^{-c\sigma}} = 1$,

$$\mathbb{E}[\text{length}] = L + (e^{c\sigma} - 1)\frac{L}{c} - \sigma L = L\left[\frac{e^{c\sigma} - 1}{c} + 1 - \sigma\right].$$

> [!tip] In plain words
> The average step to the next read, knowing that this step was short enough to join. Without that condition it would be $1/a$. Leaving out the steps that are too long lowers the average, and that is what the subtraction does.
>
> The average number of steps times the average step, plus one full read at the end. The exponential makes contigs grow fast with coverage: with $\sigma = 0.8$, going from $c = 5$ to $c = 10$ takes them from about 11 read lengths to about 298.

For $\theta = 0$, contigs times mean length gives $N e^{-c} \cdot L\frac{e^c - 1}{c} = G(1 - e^{-c})$: exactly the covered length.

**True gaps.** A step $X > L$ leaves an uncovered stretch of length $X - L$; there are about $N e^{-c}$ of them and, by the memoryless property, each has mean length $1/a = L/c$. Their total, $N e^{-c} L / c = G e^{-c}$, matches the uncovered fraction.

**Maximum.** $f(c) = \frac{G}{L} c\, e^{-c\sigma}$ has $f'(c) = \frac{G}{L} e^{-c\sigma}(1 - c\sigma) = 0$ at $c = 1/\sigma$, where $f = G/(eL\sigma)$.

**Overdispersion.** If the local coverage $C$ is gamma-distributed with shape $r$ and mean $c$, then $P(\text{uncovered}) = \mathbb{E}[e^{-C}] = (1 + c/r)^{-r}$, the moment generating function of the gamma at $-1$; it tends to $e^{-c}$ as $r \to \infty$.

## Computational representation

The formulas fit in one function; a simulation that drops reads on a line and chains them checks them.

```python
import math
import random


def lw_expectations(G: float, L: float, N: float, theta: float = 0.0) -> dict[str, float]:
    """Lander-Waterman expectations; theta = minimum detectable overlap as a fraction of L."""
    c, sigma = N * L / G, 1 - theta
    return {
        "coverage": c,
        "covered_fraction": 1 - math.exp(-c),
        "contigs": N * math.exp(-c * sigma),
        "reads_per_contig": math.exp(c * sigma),
        "contig_length": L * ((math.exp(c * sigma) - 1) / c + 1 - sigma),
        "true_gaps": N * math.exp(-c),
    }


def simulate_contigs(G: int, L: int, N: int, theta: float, rng: random.Random):
    """Drop N reads uniformly on a linear genome; chain reads whose overlap is >= theta * L."""
    starts = sorted(rng.randrange(G - L + 1) for _ in range(N))
    max_step = (1 - theta) * L          # next read must start within (1 - theta) L to be joined
    contigs, first, reads_in = [], starts[0], 1
    for prev, nxt in zip(starts, starts[1:]):
        if nxt - prev <= max_step:
            reads_in += 1
        else:
            contigs.append((reads_in, prev + L - first))
            first, reads_in = nxt, 1
    contigs.append((reads_in, starts[-1] + L - first))
    return contigs


G, L, reps = 1_000_000, 100, 10
rng = random.Random(42)
print(" c  theta  contigs(sim)  contigs(LW)  reads/contig(sim, LW)  length(sim, LW)")
for theta in (0.0, 0.2):
    for c in (1, 2, 4, 8):
        N = c * G // L
        runs = [simulate_contigs(G, L, N, theta, rng) for _ in range(reps)]
        n_contigs = sum(len(r) for r in runs) / reps
        reads_pc = sum(n for r in runs for n, _ in r) / sum(len(r) for r in runs)
        length = sum(x for r in runs for _, x in r) / sum(len(r) for r in runs)
        e = lw_expectations(G, L, N, theta)
        print(f"{c:2d}  {theta:4.1f}  {n_contigs:12.1f}  {e['contigs']:11.1f}  "
              f"{reads_pc:8.2f} {e['reads_per_contig']:8.2f}  {length:9.0f} {e['contig_length']:7.0f}")
```

```text
 c  theta  contigs(sim)  contigs(LW)  reads/contig(sim, LW)  length(sim, LW)
 1   0.0        3669.6       3678.8      2.73     2.72        172     172
 2   0.0        2689.3       2706.7      7.44     7.39        321     319
 4   0.0         723.1        732.6     55.32    54.60       1358    1340
 8   0.0          27.5         26.8   2909.09  2980.96      36349   37249
 1   0.2        4456.3       4493.3      2.24     2.23        143     143
 2   0.2        4025.7       4037.9      4.97     4.95        218     218
 4   0.2        1591.2       1630.5     25.14    24.53        623     608
 8   0.2         132.4        132.9    604.23   601.85       7560    7531
```

Simulation and theory agree to within a few percent; the small deviations, in both directions, come from sampling noise, the finite $N$ and the ends of a linear genome, where reads can start only in the first $G - L + 1$ positions.

## Worked example

> [!example] Planning coverage for a bacterial genome (invented numbers)
> Genome $G = 2$ Mb, reads $L = 250$ bp, overlaps detected from $T = 25$ bp ($\theta = 0.1$, $\sigma = 0.9$). Goal: fewer than 10 expected contigs.
> 1. **Contigs as a function of $c$.** $N = cG/L = 8{,}000\,c$, so $\mathbb{E}[\text{contigs}] = 8{,}000\,c\,e^{-0.9c}$.
> 2. **Solve.** At $c = 8$: $64{,}000\,e^{-7.2} = 47.8$. At $c = 10$: $80{,}000\,e^{-9} = 9.9$. At $c = 12$: $96{,}000\,e^{-10.8} = 2.0$. The smallest coverage on a 0.1 grid giving fewer than 10 is $c = 10$, i.e. $N = 80{,}000$ reads.
> 3. **Contig length at $c = 10$.** $250\,[(e^{9} - 1)/10 + 0.1] \approx 202{,}600$ bp, about 203 kb (42 kb at $c = 8$, 1,021 kb at $c = 12$).
> 4. **Truly unread bases.** $G e^{-c} = 2 \times 10^6 \times e^{-10} \approx 91$ bases, in about $N e^{-c} = 3.6$ uncovered stretches. The other $\approx 6$ breaks are overlaps shorter than 25 bp, not missing sequence.
> 5. **Reality check.** These are undersampling breaks only. If the genome holds several identical copies of any sequence longer than 250 bp, the assembly will also break at each copy, whatever the coverage ([[Genome Assembly]]).

## Common misconceptions

> [!warning] "Doubling the coverage halves the number of contigs"
> The dependence is exponential: from $c = 4$ to $c = 8$ the simulated contigs drop from 723 to 27.5, a factor 26. Conversely, going from $c = 30$ to $60$ buys almost nothing once undersampling breaks are negligible.

> [!warning] "More reads always mean fewer contigs"
> Below $c = 1/\sigma$ more reads mean **more** contigs: each new read is likely to start a new island.

> [!warning] "The model predicts the contigs of my assembly"
> It predicts the breaks caused by chance alone, under uniform coverage, perfect overlap detection and no repeats. Real assemblies have more contigs, mostly at repeats.

## Exercises

> [!question] Exercise 1 (L2)
> An invented 12 Mb genome is sequenced with 150 bp reads at $c = 8$, any overlap detected ($\theta = 0$). Compute $N$, the expected contigs, their mean length and the expected unread bases. Check that contigs × mean length equals the covered length.

> [!success]- Solution
> $N = 8 \times 12 \times 10^6 / 150 = 640{,}000$. Contigs $= 640{,}000\, e^{-8} \approx 214.7$. With $\sigma = 1$ the length formula is $L(e^c - 1)/c = 150 \times 2{,}979.96/8 \approx 55{,}874$ bp. Unread bases $G e^{-8} \approx 4{,}026$. Check: $214.7 \times 55{,}874 \approx 1.1996 \times 10^7 = G(1 - e^{-8})$, as proved in the Mathematical representation.

> [!question] Exercise 2 (L2)
> Show that the expected number of contigs is maximal at $c = 1/\sigma$, give the maximum for $\theta = 0$, $G = 1$ Mb and $L = 100$, and read it on the figure.

> [!success]- Solution
> See the derivation: $f'(c) \propto e^{-c\sigma}(1 - c\sigma)$ vanishes at $c = 1/\sigma$, where $f = G/(eL\sigma)$. For $\theta = 0$: $10^6/(e \times 100) \approx 3{,}679$ contigs at $c = 1$, the top of the blue curve (the simulation gives 3,669.6).

> [!question] Exercise 3 (L2)
> 1,476 error-free reads of 100 bp cover an invented 4,920 bp genome at $c = 30$. Using the k-mer version of the model, estimate the undersampling breaks of a de Bruijn assembly with $k = 31$ and with $k = 95$.

> [!success]- Solution
> $c_k = c(L - k + 1)/L$. For $k = 31$: $c_k = 21$, $N e^{-21} \approx 1{,}476 \times 7.6 \times 10^{-10} \approx 10^{-6}$: none. For $k = 95$: $c_k = 30 \times 6/100 = 1.8$, $N e^{-1.8} \approx 244$ breaks. The simulation on such data in [[De Bruijn Graph]] finds 202 unitigs at $k = 95$: the model gives the right order of magnitude for why very large $k$ shatters an assembly.

> [!question] Exercise 4 (L3)
> Celera's human data had 5.11-fold coverage with reads of about 543 bp on about 2.9 Gb (from its 27,271,853 reads and 14.8 Gb).[^venter] Estimate the number of contigs and their mean length for $T = 0$ and for $T = 40$ bp. What does it imply for the assembly strategy?

> [!success]- Solution
> ```python
> Gv, Lv, cv = 2.9e9, 543, 5.11
> Nv = cv * Gv / Lv
> ev = lw_expectations(Gv, Lv, Nv, 0.0)
> ev40 = lw_expectations(Gv, Lv, Nv, 40 / 543)
> print(f"venter: N = {Nv:.3e}, contigs(theta=0) = {ev['contigs']:,.0f}, mean contig {ev['contig_length']:,.0f} bp, "
>       f"contigs(T=40) = {ev40['contigs']:,.0f}, mean contig {ev40['contig_length']:,.0f} bp")
> ```
> Output: `venter: N = 2.729e+07, contigs(theta=0) = 164,731, mean contig 17,498 bp, contigs(T=40) = 240,024, mean contig 12,016 bp`. Even before repeats, a 5x shotgun leaves $10^5$ contigs of about 10 to 20 kb: the reads alone cannot give chromosome-scale sequence, and the paired reads from both ends of each clone are what ordered contigs into scaffolds of 100 kb and more.[^venter]

> [!question] Exercise 5 (L3, Python)
> Coverage is rarely uniform. Simulate a 1 Mb genome in 1,000 blocks whose local coverage is gamma-distributed with mean $c = 5$ and shape $r = 2$ or $10$ (read starts a Poisson process inside each block, $L = 100$). Compare the uncovered fraction with $(1 + c/r)^{-r}$ and with $e^{-c}$.

> [!success]- Solution
> ```python
> c, Lx, Gx = 5, 100, 1_000_000
> for shape in (2.0, 10.0):
>     uncovered, blocks = 0, 1000
>     block = Gx // blocks
>     rng = random.Random(1)
>     for _ in range(blocks):
>         local_c = rng.gammavariate(shape, c / shape)
>         depth = [0] * (block + 1)
>         s = -Lx + rng.expovariate(local_c / Lx)      # Poisson process of read starts, rate c/L per base
>         while s < block:                              # reads may start up to L bases before the block
>             depth[max(0, int(s))] += 1
>             depth[min(block, int(s) + Lx)] -= 1
>             s += rng.expovariate(local_c / Lx)
>         run = 0
>         for d in depth[:-1]:
>             run += d
>             uncovered += run == 0
>     print(f"shape {shape:4.1f}: uncovered sim {uncovered / Gx:.4f}, gamma-Poisson {(1 + c / shape) ** -shape:.4f}, "
>           f"Poisson {math.exp(-c):.4f}")
> ```
> Output:
> ```text
> shape  2.0: uncovered sim 0.0894, gamma-Poisson 0.0816, Poisson 0.0067
> shape 10.0: uncovered sim 0.0182, gamma-Poisson 0.0173, Poisson 0.0067
> ```
> At the same mean coverage, strong heterogeneity ($r = 2$) leaves 12 to 13 times more of the genome unread than the Poisson model predicts; the gamma-Poisson formula follows the simulation (the residual difference at $r = 2$ is sampling noise over only 1,000 blocks). Planning with $e^{-c}$ is optimistic whenever coverage is biased.

## Mastery checklist

- [ ] 1 Recognized: I can state what the model predicts (covered fraction, contigs, gaps) and from which parameters.
- [ ] 2 Understood: I can derive $N e^{-c\sigma}$ from the Poisson process of read starts and explain why the contig count first rises then falls.
- [ ] 3 Practiced: I can compute coverage plans by hand and in Python and check them by simulation, including the k-mer coverage $c_k$.
- [ ] 4 Applied: for a real assembly with its read data, I compared the observed number of contigs with the model's baseline and attributed the excess to repeats or coverage bias.
- [ ] 5 Explained: I can teach the assumptions, the overdispersed (gamma-Poisson) correction, and why coverage cannot fix repeat-induced breaks.

## References

[^lw]: [[Lander 1988 - Genomic Mapping by Fingerprinting Random Clones]], Lander ES, Waterman MS, *Genomics* 2(3):231-239 (random clones, redundancy, islands and gaps as functions of coverage and detectable overlap).
[^venter]: [[Venter 2001 - The Sequence of the Human Genome]], *Science* 291:1304-1351 (reads, coverage, paired plasmid ends, scaffolds).
[^vurture]: [[Vurture 2017 - GenomeScope - Fast Reference-Free Genome Profiling from Short Reads]], *Bioinformatics* 33(14):2202-2204 (overdispersion of real sequencing data relative to Poisson).
