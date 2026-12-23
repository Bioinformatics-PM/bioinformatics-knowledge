---
aliases:
  - Homogeneous Poisson Process
  - Poisson Point Process
  - Inhomogeneous Poisson Process
  - Poisson Splitting and Merging
  - Processus de Poisson
tags:
  - type/concept
  - domain/statistics
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Stochastic Process]]"
  - "[[Bernoulli Process]]"
  - "[[Poisson Distribution]]"
  - "[[Exponential Distribution]]"
related:
  - "[[Gamma Distribution]]"
  - "[[Uniform Distribution]]"
  - "[[Sequencing Coverage]]"
  - "[[Lander-Waterman Model]]"
  - "[[Genetic Linkage]]"
  - "[[Mutation Rate]]"
  - "[[Molecular Clock]]"
  - "[[Jukes-Cantor Model]]"
  - "[[Continuous-Time Markov Chain]]"
  - "[[Gillespie Algorithm]]"
  - "[[Coalescent Theory]]"
  - "[[Watterson Estimator]]"
  - "[[Peak Calling]]"
projects:
  - "[[bio-simulation]]"
  - "[[06-mutation-lab]]"
  - "[[10-genomic-pipeline]]"
sources:
  - "[[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]]"
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[An Introduction to Genetic Analysis (Griffiths)]]"
  - "[[Lander 1988 - Genomic Mapping by Fingerprinting Random Clones]]"
  - "[[Kimura 1968 - Evolutionary Rate at the Molecular Level]]"
  - "[[Lander 2001 - Initial Sequencing and Analysis of the Human Genome]]"
  - "[[Baudat 2010 - PRDM9 Is a Major Determinant of Meiotic Recombination Hotspots in Humans and Mice]]"
  - "[[Zhang 2008 - Model-Based Analysis of ChIP-Seq (MACS)]]"
  - "[[Watterson 1975 - On the Number of Segregating Sites in Genetical Models Without Recombination]]"
---

# Poisson Process

> [!abstract]
> A Poisson process scatters events at random at a constant rate along time or along a genome: counts in separate stretches are independent Poisson variables, gaps between events are exponential, and the process can be split into independent sub-processes or merged with others without losing these properties.

## Definition

A **Poisson process** of rate $\lambda > 0$ is a counting process $\{N(t), t \ge 0\}$, where $N(t)$ is the number of events in $[0, t]$, such that $N(0) = 0$, counts in disjoint intervals are independent, and the count in any interval of length $t$ follows $\mathrm{Pois}(\lambda t)$ ([[Poisson Distribution]]). Equivalently, the gaps between successive events are independent $\mathrm{Exp}(\lambda)$ variables ([[Exponential Distribution]]). It is the continuous limit of a [[Bernoulli Process]] in which each slot of length $\delta$ holds an event with probability $\lambda\delta$, as $\delta \to 0$.[^6041][^blitz13] The index $t$ can be time (mutations along a lineage) or position (read starts along a genome, crossovers along a chromosome).

## Why it matters

- **Read starts along a genome.** Reads placed independently and uniformly on a genome give read starts that form, approximately, a Poisson process along it. This is the model behind coverage planning and the expected numbers of gaps and contigs ([[Sequencing Coverage]], [[Lander-Waterman Model]]).[^lw]
- **Mutations along a lineage.** Substitutions at a site, or new mutations in a genome, accumulate as a Poisson process in time; with a constant neutral rate this is the stochastic [[Molecular Clock]] behind distances and divergence dates ([[Jukes-Cantor Model]], [[Mutation Rate]]).[^kimura]
- **Crossovers along a chromosome.** Crossovers placed as a Poisson process without interference give Haldane's map function, which converts recombination fractions into additive map distances ([[Genetic Linkage]]).[^griffiths]
- **Null models and simulation.** "Events at random at a constant rate" is the default background for asking whether reads, mutations or binding sites cluster ([[Peak Calling]] compares read counts with a statistical model of background counts[^zhang]); drawing exponential gaps is also how simulators place events ([[bio-simulation]], [[Gillespie Algorithm]]).

## Core (L2)

### Three equivalent descriptions

1. **Counts.** $N(a, b] \sim \mathrm{Pois}(\lambda(b - a))$, independent for disjoint intervals.
2. **Gaps.** Event positions are $T_n = G_1 + \cdots + G_n$ with $G_i$ independent $\mathrm{Exp}(\lambda)$, mean $1/\lambda$; the position of the $n$-th event follows a [[Gamma Distribution]] with shape $n$ and rate $\lambda$.[^blitz13]
3. **Scatter.** Given that $n$ events fell in $[0, L]$, their positions are $n$ independent [[Uniform Distribution|uniform]] points on $[0, L]$, sorted.[^blitz13] So a process on a segment can be simulated by drawing $N \sim \mathrm{Pois}(\lambda L)$ and then $N$ uniform positions.

The link between 1 and 2 is one line: no event in $[0, t]$ means the first gap exceeds $t$, and $P(N(t) = 0) = e^{-\lambda t} = P(G_1 > t)$ ([[Exponential Distribution#Waiting times in a Poisson process]]).

![[poisson-process-read-starts-split-merge.svg]]

*Simulated read starts (rate 1 per 100 bp). Random does not mean regular: the six 500 bp windows hold 4, 7, 5, 1, 11 and 5 starts, all draws from the same $\mathrm{Pois}(5)$, and the longest gap is 403 bp, four times the mean.*

### Splitting (thinning)

If each event of a rate-$\lambda$ process is independently labelled type 1 with probability $q$ and type 2 otherwise, the type-1 and type-2 events form **two independent** Poisson processes of rates $\lambda q$ and $\lambda(1 - q)$.[^6041][^blitz13] Read starts split by strand, substitutions split into transitions and transversions, mutations split into coding and non-coding: each class is again a Poisson process, and the classes carry no information about each other. Independence is the surprising part: in a window, the number of forward-strand reads tells you nothing about the number of reverse-strand reads (simulated correlation $-0.008$ below).

### Merging (superposition)

Independent Poisson processes of rates $\lambda_1, \dots, \lambda_m$, superposed, form a Poisson process of rate $\lambda_1 + \cdots + \lambda_m$, and each event belongs to process $i$ with probability $\lambda_i/\sum_j\lambda_j$, independently of the others.[^6041][^blitz13] Mutations from the paternal and maternal germlines merge into one process of de novo mutations; reads from several sequencing lanes merge into one; the reaction channels of a cell merge into one clock in the [[Gillespie Algorithm]], which draws the next event time from the total rate and then the channel in proportion to its rate (the race of exponentials, [[Exponential Distribution#Mathematical representation]]).

### Three biological processes

- **Mutations along a lineage.** If substitutions hit a site at rate $\mu$ per unit time, the number on a branch of length $t$ is $\mathrm{Pois}(\mu t)$ and the site is unchanged with probability $e^{-\mu t}$. Two sequences that split a time $t$ ago are separated by two branches; merging gives $\mathrm{Pois}(2\mu t)$ substitutions per site. For neutral sites, Kimura showed that the substitution rate equals the mutation rate, so this clock ticks at $\mu$ whatever the population size.[^kimura] Several hits at one site are invisible in the data, which is why distances need a substitution model ([[Jukes-Cantor Model]]).
- **Read starts along a genome.** $N$ reads with uniform start positions on a genome of length $G$ give starts at rate $N/G$ per base: counts per window are Poisson, and the gap between consecutive read starts is exponential with mean $G/N$. The consequences for coverage, gaps and contigs are worked out in [[Lander-Waterman Model]] and [[Sequencing Coverage]].[^lw]
- **Crossovers along a chromosome.** Measure position in Morgans, so that crossovers on a chromatid occur at rate 1 per Morgan and an interval of map length $d$ holds $\mathrm{Pois}(d)$ crossovers. Two loci are recombinant when an **odd** number of crossovers falls between them. With $K \sim \mathrm{Pois}(d)$,
$$r = P(K \text{ odd}) = \sum_{k\ \text{odd}} e^{-d}\frac{d^k}{k!} = e^{-d}\sinh d = \frac{1 - e^{-2d}}{2},$$
which is **Haldane's map function**; it assumes no interference, i.e. crossovers placed independently as a Poisson process.[^griffiths] Its curve and its use on real crosses are in [[Genetic Linkage#Map functions]].
  > [!tip] In plain words
  > Add up the chances of 1, 3, 5 and so on crossovers, since two crossovers undo each other. At short distance, $r$ is close to $d$: 0.1 gives about 0.091. At long distance, the exponential vanishes and $r$ levels off at one half.

## Advanced (L3)

- **Inhomogeneous processes.** If the rate varies with position, $\lambda(x)$, counts in $[a, b]$ are $\mathrm{Pois}\left(\int_a^b\lambda(x)\,dx\right)$ and stay independent across disjoint intervals. Recombination is the textbook case: its rate varies along human chromosomes,[^lander2001] and crossovers concentrate in narrow hotspots whose positions depend largely on PRDM9.[^baudat] Measuring position by the cumulative rate (the genetic map, in Morgans) turns the process back into a homogeneous one, which is exactly why map distances, not base pairs, enter Haldane's function.
- **Overdispersion.** When the rate itself varies in a way the model ignores (GC-dependent coverage, mutation rate differing between regions), window counts are a mixture of Poissons and their variance exceeds their mean ([[Poisson Distribution#Advanced (L3)]]). The ratio variance/mean of window counts, the index of dispersion, is a first diagnostic: 1 for a Poisson process (0.97 in the simulation below), larger for real coverage.
- **The inspection paradox.** The gap that contains a given base is not a typical gap: long gaps cover more bases, so the covering gap has mean $2/\lambda$, twice the average gap (405 bp versus 200 bp below, Exercise 5). Questions of the form "how far is the nearest read start from this variant?" must account for it.
- **A Markov chain in continuous time.** $N(t)$ is the simplest [[Continuous-Time Markov Chain]]: it jumps from $n$ to $n + 1$ at rate $\lambda$. Letting the rate depend on the state gives the [[Birth-Death Process]]; letting the jump target be random gives substitution models.

## Frontier (M1)

- **Mutations on a genealogy.** In the neutral infinite-sites model, mutations fall on the branches of the sample's genealogy as a Poisson process. Given total branch length $L_{\text{tot}}$ (in generations), the number of segregating sites is $S \mid L_{\text{tot}} \sim \mathrm{Pois}(\mu L_{\text{tot}})$, and averaging over the coalescent gives Watterson's result $E[S] = \theta a_n$, with $a_n = \sum_{i=1}^{n-1} 1/i$ and $\theta = 4N\mu$ ([[Coalescent Theory]], [[Watterson Estimator]], Exercise 6).[^watterson] Because $L_{\text{tot}}$ is random, $S$ is overdispersed: the Poisson process is exact only conditionally on the tree.
- **Marked and spatial processes.** Attaching a random mark to each event (allele effect, read strand, mapping quality) gives a marked Poisson process, and splitting is the special case of a discrete mark. Points scattered in two or three dimensions (molecules in a cell imaged by microscopy, cells in a tissue section) are Poisson point processes in space, the null model of spatial statistics.

## Mathematical representation

- **Definition.** $N(0) = 0$; for $0 \le t_0 < t_1 < \cdots < t_m$, the increments $N(t_i) - N(t_{i-1})$ are independent with $N(t_i) - N(t_{i-1}) \sim \mathrm{Pois}(\lambda(t_i - t_{i-1}))$.
- **Bernoulli limit.** Slots of length $\delta = t/n$ with success probability $\lambda\delta$: the count is $\mathrm{Bin}(n, \lambda t/n) \to \mathrm{Pois}(\lambda t)$, and the gap, geometric in slots, becomes $\mathrm{Exp}(\lambda)$ ([[Geometric Distribution]]).
- **Arrival times.** $T_n = \sum_{i=1}^n G_i \sim \mathrm{Gamma}(n, \lambda)$, density $\lambda^nt^{n-1}e^{-\lambda t}/(n-1)!$.
- **Splitting.** With $N \sim \mathrm{Pois}(\lambda t)$ and $N_1 \mid N \sim \mathrm{Bin}(N, q)$: $P(N_1 = a, N_2 = b) = e^{-\lambda t}\frac{(\lambda t)^{a+b}}{(a+b)!}\binom{a+b}{a}q^a(1-q)^b = e^{-\lambda qt}\frac{(\lambda qt)^a}{a!}\cdot e^{-\lambda(1-q)t}\frac{(\lambda(1-q)t)^b}{b!}$, a product: independent Poissons.
- **Merging.** Sums of independent Poisson increments are Poisson with summed means, and independence of increments is preserved.
- **Haldane.** $P(K \text{ odd}) = \tfrac12\left[1 - E[(-1)^K]\right]$ and $E[(-1)^K] = e^{-d}\sum_k\frac{(-d)^k}{k!} = e^{-2d}$, so $r = \tfrac12(1 - e^{-2d})$ and $d = -\tfrac12\ln(1 - 2r)$.
- **Inspection paradox.** The covering gap has the size-biased density $x f(x)/E[G] = \lambda^2xe^{-\lambda x}$, a $\mathrm{Gamma}(2, \lambda)$ with mean $2/\lambda$.

## Computational representation

Events are a sorted list of positions; simulation adds exponential gaps. Standard library only, on toy read starts (one per 200 bp) and on crossovers:

```python
import math
import random
from statistics import mean, pvariance


def poisson_process(rate: float, length: float, rng: random.Random) -> list[float]:
    """Event positions in [0, length): cumulative sums of Exp(rate) gaps."""
    events, x = [], rng.expovariate(rate)
    while x < length:
        events.append(x)
        x += rng.expovariate(rate)
    return events


rng = random.Random(7)
rate, window, reps = 1 / 200, 10_000, 4_000          # toy: one read start per 200 bp, 10 kb windows
plus_counts, minus_counts, covering = [], [], []
for _ in range(reps):
    starts = poisson_process(rate, window, rng)
    strands = [rng.random() < 0.5 for _ in starts]                    # split: each read + or - with q = 1/2
    plus_counts.append(sum(strands))
    minus_counts.append(len(starts) - sum(strands))
    point = window / 2                                                 # gap that contains the middle base
    left = max([s for s in starts if s <= point], default=None)
    right = min([s for s in starts if s > point], default=None)
    if left is not None and right is not None:
        covering.append(right - left)

chromosome = poisson_process(rate, 2_000_000, rng)                    # one long 2 Mb track for the gaps
gaps = [b - a for a, b in zip(chromosome, chromosome[1:])]
totals = [p + m for p, m in zip(plus_counts, minus_counts)]
print("count per 10 kb: mean", round(mean(totals), 2), " variance", round(pvariance(totals), 2), " (lambda L = 50)")
print(len(gaps), "gaps: mean", round(mean(gaps), 1), " P(gap < mean)", round(sum(g < 200 for g in gaps) / len(gaps), 3),
      " 1 - e^-1 =", round(1 - math.exp(-1), 3))
mp, mm = mean(plus_counts), mean(minus_counts)
cov = mean((p - mp) * (m - mm) for p, m in zip(plus_counts, minus_counts))
print("+ strand mean", round(mp, 2), " - strand mean", round(mm, 2), " correlation",
      round(cov / math.sqrt(pvariance(plus_counts) * pvariance(minus_counts)), 3))
print("mean length of the gap containing a fixed base:", round(mean(covering), 1), " (2/lambda = 400)")


def recombinant_fraction(d: float, trials: int, rng: random.Random) -> float:
    """Crossovers on one chromatid as a Poisson process of rate 1 per Morgan; odd count = recombinant."""
    return sum(len(poisson_process(1.0, d, rng)) % 2 for _ in range(trials)) / trials


print(" d (M)  simulated r   Haldane (1 - e^-2d)/2")
for d in (0.1, 0.5, 1.0, 2.0):
    print(f"{d:5.1f}   {recombinant_fraction(d, 100_000, rng):.4f}       {(1 - math.exp(-2 * d)) / 2:.4f}")
```

```text
count per 10 kb: mean 50.0  variance 48.35  (lambda L = 50)
9807 gaps: mean 203.9  P(gap < mean) 0.627  1 - e^-1 = 0.632
+ strand mean 25.03  - strand mean 24.97  correlation -0.008
mean length of the gap containing a fixed base: 405.1  (2/lambda = 400)
 d (M)  simulated r   Haldane (1 - e^-2d)/2
  0.1   0.0899       0.0906
  0.5   0.3178       0.3161
  1.0   0.4311       0.4323
  2.0   0.4908       0.4908
```

Counts have variance close to their mean, 63% of gaps are shorter than the mean gap (exponential gaps are skewed toward short values), the two strands are uncorrelated, and the gap covering a fixed base is twice the mean gap. Simulated crossovers reproduce Haldane's function, saturating at $r = 1/2$. With NumPy, `rng.poisson(lam * L)` followed by `np.sort(rng.uniform(0, L, n))` uses the scatter description and avoids the Python loop.

## Worked example

> [!example] Recombination between loci 30 cM apart, no interference
> Map length $d = 0.3$ M, so the number of crossovers on a chromatid between the loci is $K \sim \mathrm{Pois}(0.3)$.
> 1. **Terms.** $P(K = 0) = e^{-0.3} = 0.7408$; $P(K = 1) = 0.3 \times 0.7408 = 0.2222$; $P(K = 2) = 0.0333$; $P(K = 3) = 0.0033$; $P(K = 5) \approx 2 \times 10^{-6}$.
> 2. **Recombinant = odd.** $r = 0.2222 + 0.0033 + 0.0000 = 0.2256$.
> 3. **Check with the formula.** $\tfrac12(1 - e^{-0.6}) = \tfrac12(1 - 0.5488) = 0.2256$. ✓
> 4. **What the data miss.** $P(K \ge 2) = 1 - 0.7408 - 0.2222 = 0.0370$: 3.7% of chromatids carry two or more crossovers, and the even ones look non-recombinant. So 30 cM of map distance shows up as only 22.6% recombinants, and the gap widens with distance until $r$ saturates at 1/2.

## Common misconceptions

> [!warning] "Random events are spread evenly"
> Exponential gaps are most often short: 63% of gaps are shorter than the mean, and windows with the same expected count differ widely (1 and 11 in the figure). Clusters and deserts are what a Poisson process looks like; calling them significant needs a test against the Poisson expectation, not an impression.

> [!warning] "The forward- and reverse-strand counts in a window are linked, since they share the total"
> With a Poisson total, the split counts are independent (correlation $-0.008$ in the simulation). They become negatively dependent only when the total is fixed in advance (then they are binomial, [[Multinomial Distribution]]); conditioning on the observed total is a different question.

> [!warning] "The gap around my variant is a typical gap"
> A fixed position falls preferentially in long gaps: the covering gap has twice the mean length (inspection paradox). The same bias affects the length of the read-free stretch, gene or interval "containing" any chosen point.

> [!warning] "Crossovers along real chromosomes are a Poisson process"
> Haldane's model assumes no interference. In many organisms, one crossover reduces the chance of another nearby, which makes crossovers more regularly spaced than Poisson, and their rate varies along chromosomes with hotspots.[^griffiths][^baudat] The Poisson model is the baseline from which interference and hotspots are measured.

## Exercises

> [!question] Exercise 1 (L2)
> Toy run (invented): 300,000 reads of 100 bp on a 5 Mb bacterial genome, start positions uniform. Give the rate of read starts per base, the mean and standard deviation of the number of starts in a 1 kb window, and the probability that a given 50 bp stretch contains no read start.

> [!success]- Solution
> $\lambda = 300{,}000/5{,}000{,}000 = 0.06$ per bp. A 1 kb window: $\mathrm{Pois}(60)$, mean 60, SD $\sqrt{60} = 7.7$. No start in 50 bp: $e^{-0.06 \times 50} = e^{-3} = 0.050$. (The coverage is $c = 0.06 \times 100 = 6$; the fraction of bases covered by no read, $e^{-6}$, is derived in [[Lander-Waterman Model]].)

> [!question] Exercise 2 (L2)
> In the setting of Exercise 1, each read maps to the forward strand with probability 1/2. In one 1 kb window you count 45 forward-strand starts, well above the expected 30. What is the expected number of reverse-strand starts in the same window? What would change if you knew in advance that the window contained exactly 60 reads?

> [!success]- Solution
> By splitting, reverse-strand starts are an independent Poisson process of rate 0.03 per bp: expected 30, whatever the forward count. If the total were fixed at 60, the reverse count would be $60 - 45 = 15$ exactly; and before looking, the two counts would be binomial halves of 60, negatively dependent. Independence is a property of the Poisson total.

> [!question] Exercise 3 (L2)
> Toy model (invented rates): along a child's genome, paternal-origin de novo mutations occur as a Poisson process at 4 times the rate of maternal-origin ones, independently. What is the probability that the first de novo mutation found when scanning a chromosome from its left end is paternal? If 50 de novo mutations are found genome-wide, what is the distribution of the number of paternal ones?

> [!success]- Solution
> The merged process has rate $5\lambda_M$, and each event is paternal with probability $4\lambda_M/5\lambda_M = 0.8$, independently of position: the first is paternal with probability 0.8. Given 50 events in total, the paternal count is $\mathrm{Bin}(50, 0.8)$, mean 40, SD $\sqrt{50 \times 0.8 \times 0.2} = 2.8$.

> [!question] Exercise 4 (L3)
> A two-point cross gives a recombination fraction $r = 0.30$. Convert it to a map distance with Haldane's function, and explain why no recombination fraction above 1/2 can be produced by the Poisson model, however long the interval.

> [!success]- Solution
> $d = -\tfrac12\ln(1 - 2 \times 0.30) = -\tfrac12\ln 0.4 = 0.458$ M = 45.8 cM, well above the 30 cM a naive reading gives. $r = \tfrac12(1 - e^{-2d})$ increases with $d$ and tends to 1/2: for a long interval the parity of a large Poisson count is nearly a fair coin. Unlinked loci show $r = 1/2$ for the same reason, so $r$ cannot distinguish "far on the same chromosome" from "different chromosomes".

> [!question] Exercise 5 (L3)
> Explain the inspection paradox printed by the code: why is the mean length of the gap containing base 5,000 about $2/\lambda = 400$ bp, while the mean gap is 200 bp? Derive the distribution of the covering gap.

> [!success]- Solution
> A point falls in a gap with probability proportional to the gap's length, so gaps of length $x$ are sampled with weight $x$: density $x\,\lambda e^{-\lambda x}/E[G] = \lambda^2xe^{-\lambda x}$, a $\mathrm{Gamma}(2, \lambda)$ with mean $2/\lambda$. Equivalently, by memorylessness, the distance from the point to the next event and to the previous one are independent $\mathrm{Exp}(\lambda)$, so the covering gap is their sum, mean $1/\lambda + 1/\lambda$. The simulation gives 405.1 bp.

> [!question] Exercise 6 (M1)
> In a sample of $n$ sequences, the expected total branch length of the coalescent genealogy is $4N\sum_{i=1}^{n-1}1/i$ generations (diploid population of size $N$). Mutations fall on branches as a Poisson process of rate $\mu$ per sequence per generation, each at a new site. Derive $E[S]$, evaluate it for $n = 10$ and $\theta = 4N\mu = 10$ for the region, and explain why $\operatorname{Var}(S) > E[S]$.

> [!success]- Solution
> $E[S] = E[E[S \mid L_{\text{tot}}]] = \mu E[L_{\text{tot}}] = 4N\mu\sum_{i=1}^{n-1}\frac1i = \theta a_n$, Watterson's result.[^watterson] For $n = 10$: $a_{10} = 1 + \tfrac12 + \cdots + \tfrac19 = 2.829$, so $E[S] = 28.3$. By the law of total variance, $\operatorname{Var}(S) = E[\mu L_{\text{tot}}] + \operatorname{Var}(\mu L_{\text{tot}}) = \theta a_n + \mu^2\operatorname{Var}(L_{\text{tot}})$: the Poisson variance plus the variance of the random tree, which is why the variance of $S$ grows like $\theta^2$ for long regions and why one region gives a noisy estimate of $\theta$.

## Mastery checklist

- [ ] 1 Recognized: I can state the count, gap and scatter descriptions of a Poisson process and name three genomic examples.
- [ ] 2 Understood: I can prove that gaps are exponential, explain splitting and merging, and derive Haldane's map function from odd crossover counts.
- [ ] 3 Practiced: I can simulate a Poisson process two ways, check counts, gaps and splitting numerically, and compute probabilities of empty stretches and recombination fractions.
- [ ] 4 Applied: I compared window counts of read starts from a real BAM file ([[10-genomic-pipeline]]) with the Poisson expectation, or placed simulated mutations in [[06-mutation-lab]] and [[bio-simulation]] with exponential gaps.
- [ ] 5 Explained: I can explain inhomogeneous rates and genetic map coordinates, overdispersion, the inspection paradox and the Poisson process of mutations on a coalescent tree.

## References

[^6041]: [[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]], random-processes part: the Bernoulli and Poisson processes (independent increments, Poisson counts, exponential interarrival times, splitting and merging).
[^blitz13]: [[Introduction to Probability (Blitzstein)]], 2nd ed., ch. 13 "Poisson Processes" (definition, exponential interarrival times and gamma arrival times, conditioning on the number of arrivals, superposition and thinning).
[^griffiths]: [[An Introduction to Genetic Analysis (Griffiths)]], 7th ed. (2000), chromosome mapping: interference and mapping functions.
[^lw]: [[Lander 1988 - Genomic Mapping by Fingerprinting Random Clones]], *Genomics* 2(3):231-239.
[^kimura]: [[Kimura 1968 - Evolutionary Rate at the Molecular Level]], *Nature* 217:624-626.
[^lander2001]: [[Lander 2001 - Initial Sequencing and Analysis of the Human Genome]], *Nature* 409:860-921, recombination rates along the chromosomes.
[^baudat]: [[Baudat 2010 - PRDM9 Is a Major Determinant of Meiotic Recombination Hotspots in Humans and Mice]], *Science* 327:836-840.
[^zhang]: [[Zhang 2008 - Model-Based Analysis of ChIP-Seq (MACS)]], *Genome Biology* 9(9):R137.
[^watterson]: [[Watterson 1975 - On the Number of Segregating Sites in Genetical Models Without Recombination]], *Theoretical Population Biology* 7(2):256-276.
