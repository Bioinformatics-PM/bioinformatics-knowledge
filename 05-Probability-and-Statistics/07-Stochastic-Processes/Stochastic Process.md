---
aliases:
  - Random Process
  - Sample Path
  - Processus stochastique
tags:
  - type/concept
  - domain/statistics
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Random Variable]]"
  - "[[Joint Distribution]]"
  - "[[Independence (Probability)]]"
  - "[[Conditional Probability]]"
  - "[[Expected Value]]"
  - "[[Variance]]"
related:
  - "[[Bernoulli Process]]"
  - "[[Random Walk]]"
  - "[[Markov Chain]]"
  - "[[Poisson Process]]"
  - "[[Brownian Motion]]"
  - "[[Statistical Ensemble]]"
  - "[[Genetic Drift]]"
projects:
  - "[[07-evolution-simulator]]"
  - "[[bio-simulation]]"
sources:
  - "[[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]]"
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[Principles of Population Genetics (Hartl)]]"
  - "[[Molecular Evolution (Yang)]]"
  - "[[Physical Biology of the Cell (Phillips)]]"
---

# Stochastic Process

> [!abstract]
> A stochastic process is a family of random variables indexed by time or position, such as the base at each position of a genome or the count of an allele in each generation: one run of it is a whole path, not a single number.

## Definition

A **stochastic process** is a collection $\{X_t : t \in T\}$ of random variables defined on one probability space. The **index set** $T$ is usually time (generations, seconds) or position (sites along a sequence), and every $X_t$ takes its values in a common **state space** $S$.[^6041][^blitz11] Fixing the outcome of the experiment and letting $t$ vary gives a **sample path** (realization, trajectory). A process is specified by the joint distributions of $(X_{t_1}, \dots, X_{t_k})$ for every finite set of indices, not by the distribution of each $X_t$ alone (Exercise 2).

## Why it matters

- **A sequence is a process along position.** A genome read 5' → 3' is a path $X_1, X_2, \dots, X_n$ with states $\{A, C, G, T\}$. Independent-base models, [[Markov Chain|Markov chains]] and [[Hidden Markov Model|hidden Markov models]] are stochastic processes of this kind, and they supply the null models and annotation models of sequence analysis, from CpG islands to gene structure.[^durbin3]
- **A population is a process along generations.** The number of copies of an allele under [[Genetic Drift|drift]] is a process indexed by generation; the [[Wright-Fisher Model]] specifies it by binomial resampling.[^hartl] It is the engine of [[07-evolution-simulator]].
- **A site evolves along a branch.** In likelihood phylogenetics, the base at one site changes in continuous time along each branch of the tree according to a Markov chain model of substitution ([[Continuous-Time Markov Chain]], [[Nucleotide Substitution Model]]).[^yang]
- **A molecule moves in a cell.** Single-particle tracks are sample paths of a random walk in space ([[Diffusion]], [[Brownian Motion]]).[^pboc]

## Core (L2)

### Index and state: four kinds of process

Two questions classify a process: is the index **discrete** (sites 1, 2, 3, ...; generations 0, 1, 2, ...) or **continuous** (time $t \ge 0$)? Is the state space **discrete** (bases, counts) or **continuous** (a position in space, a real-valued score)?

| | Discrete state | Continuous state |
|---|---|---|
| **Discrete index** | a DNA sequence base by base; an allele count per generation ([[Bernoulli Process]], [[Markov Chain]]) | a running sum of real-valued scores ([[Random Walk]]) |
| **Continuous index** | substitutions accumulating along a branch; the base at a site along a branch ([[Poisson Process]], [[Continuous-Time Markov Chain]]) | the position of a diffusing molecule ([[Brownian Motion]]); an allele frequency in the [[Diffusion Approximation]] |

The Bernoulli process and the Poisson process are the discrete-time and continuous-time versions of "events occurring at random"; Markov chains are the basic model of a system that moves between states.[^6041][^blitz13]

![[stochastic-process-four-types.svg]]

*One simulated sample path of each kind (fixed seed). A: an invented sequence, positions on the x-axis, bases as states. B: steps are real numbers, the index is still discrete. C: the count jumps by 1 at random times. D: a continuous path, here approximated by 1,000 tiny Gaussian steps.*

The same biological quantity can be modelled in more than one box. An allele count in a population of $N$ diploids lives in $\{0, 1, \dots, 2N\}$ (discrete state, discrete generations); for large $N$ its frequency is approximated by a continuous-state, continuous-time diffusion, which gives closed-form fixation times.[^hartl] Choosing the box is a modelling decision, made for tractability.

### A process is its joint law

Knowing the distribution of each $X_t$ is not enough. Consider three processes on $\{A, C, G, T\}$, all with the same distribution $f$ of each base:

1. **Independent bases**: $X_1, X_2, \dots$ i.i.d. with distribution $f$ ([[Independence (Probability)]]).
2. **Frozen**: draw $X_1 \sim f$ and copy it: $X_t = X_1$ for every $t$ (a homopolymer of random base).
3. **Markov**: each base depends on the previous one through transition probabilities, as in a dinucleotide model.[^durbin3]

Their marginals coincide; their paths look nothing alike. The probability of a path always factorizes by the chain rule, and each family of processes is a simplification of its conditional factors:

```mermaid
flowchart TD
    SP["Stochastic process<br/>joint law of (X_t1, ..., X_tk)"] --> IID["Independent, identically distributed values<br/>Bernoulli process, i.i.d. bases"]
    IID -->|partial sums| INC["Independent increments<br/>random walk, Poisson process"]
    INC -->|special case of| MK["Markov: the future depends on the present only<br/>Markov chain"]
    MK --> CT["Continuous time<br/>CTMC, Brownian motion"]
    MK --> HMM["States observed through noise<br/>hidden Markov model"]
```

### Mean and variance functions

Summaries of a process are functions of the index: the **mean function** $m(t) = E[X_t]$, the **variance function** $v(t) = \operatorname{Var}(X_t)$ and the **covariance function** $c(s, t) = \operatorname{Cov}(X_s, X_t)$. Under Wright-Fisher drift, the expected allele frequency stays equal to its starting value while its variance grows until the allele is fixed or lost.[^hartl] Drift has no direction, but it is not "nothing happens": $m(t)$ is flat, $v(t)$ is not (Worked example). Theory gives such **ensemble** quantities, averages over many independent paths, while data usually give **one** path (one genome, one population); the two agree only for ergodic processes ([[Statistical Ensemble]], Exercise 4).

## Advanced (L3)

- **Stationarity.** A process is stationary when shifting every index by the same amount leaves all joint distributions unchanged. A Markov chain started from its [[Stationary Distribution]] stays in it at every step, so its marginals never change.[^blitz11] Wright-Fisher counts are not stationary ($v(t)$ grows), and a whole-genome sequence is a poor candidate as well: a model fitted to the whole genome averages over regions of different composition ([[GC Content]]), which is why segmentation models switch between several processes ([[Hidden Markov Model]]).
- **Ergodicity.** For an irreducible, aperiodic Markov chain, long-run time averages along one path equal averages under the stationary distribution; [[Markov Chain Monte Carlo]] relies on this to turn one long simulated path into posterior expectations ([[Statistical Ensemble]], [[Detailed Balance]]). Absorbing chains such as Wright-Fisher are the standard counterexample.
- **Martingales.** A process with $E[X_{t+1} \mid X_0, \dots, X_t] = X_t$ is called a martingale: its mean function is constant. The neutral Wright-Fisher frequency is one, and this conservation of the expected frequency is why a neutral allele fixes with probability equal to its initial frequency ([[Absorbing Markov Chain]], [[Fixation Probability]]).[^hartl]
- **Other index sets.** The index can be multidimensional: positions of molecules in an image form a point process in space, and the [[Poisson Process]] generalizes to several dimensions.[^blitz13]

## Mathematical representation

- A process is a map $X : T \times \Omega \to S$, $(t, \omega) \mapsto X_t(\omega)$, with $\Omega$ the sample space. For fixed $t$, $X_t$ is a [[Random Variable]]; for fixed $\omega$, $t \mapsto X_t(\omega)$ is a sample path.
- **Finite-dimensional distributions**: $P(X_{t_1} \in A_1, \dots, X_{t_k} \in A_k)$ for all $k$, indices $t_1 < \dots < t_k$ and sets $A_i \subseteq S$.
- **Chain rule** for a discrete-index, discrete-state path:
$$P(X_1 = x_1, \dots, X_n = x_n) = P(X_1 = x_1)\prod_{t=2}^{n} P(X_t = x_t \mid X_1 = x_1, \dots, X_{t-1} = x_{t-1}).$$
Independence replaces each factor by $P(X_t = x_t)$; the Markov property by $P(X_t = x_t \mid X_{t-1} = x_{t-1})$.
  > [!tip] In plain words
  > Build the chance of a whole path one value at a time: the chance of the first value, times the chance of each next value given everything before it (Π means "multiply"). This holds for any process, but each factor may need the entire past.
- **Wright-Fisher as a process.** With $X_t$ copies of an allele among $2N$ and $p_t = X_t/2N$, $q_t = 1 - p_t$: $X_{t+1} \mid X_t \sim \mathrm{Bin}(2N, p_t)$.[^hartl] Hence $E[p_{t+1} \mid p_t] = p_t$ and $E[p_{t+1}^2 \mid p_t] = p_t^2 + p_tq_t/2N$, so $E[p_{t+1}q_{t+1} \mid p_t] = p_tq_t\,(1 - \tfrac{1}{2N})$. Taking expectations and iterating:
$$m(t) = E[p_t] = p_0, \qquad v(t) = \operatorname{Var}(p_t) = p_0q_0\left[1 - \left(1 - \tfrac{1}{2N}\right)^t\right] \xrightarrow[t \to \infty]{} p_0q_0,$$
the variance of a variable equal to 1 with probability $p_0$ and 0 otherwise: in the limit, each population has fixed or lost the allele.
  > [!tip] In plain words
  > Averaged over many populations, the allele frequency stays at $p_0$. But the populations drift apart: the variance starts at 0, rises, and levels off at $p_0 q_0$. With $p_0 = 0.5$, that ceiling is 0.25. A small $N$ gets there faster.

## Computational representation

A discrete-index path is a list or array indexed by position (a string, for a sequence); a continuous-time jump process is stored as its list of event times (the state is constant between them); a continuous path is stored on a time grid, which is an approximation. Standard library only:

```python
import random


def iid_sequence(n: int, freqs: dict[str, float], rng: random.Random) -> str:
    """Discrete index, discrete state: n bases drawn independently (a null model of DNA)."""
    return "".join(rng.choices(list(freqs), weights=list(freqs.values()), k=n))


def wright_fisher_path(two_n: int, count: int, generations: int, rng: random.Random) -> list[int]:
    """Discrete index, discrete state: allele count per generation, by binomial resampling."""
    path = [count]
    for _ in range(generations):
        p = path[-1] / two_n
        path.append(sum(rng.random() < p for _ in range(two_n)))
    return path


def poisson_event_times(rate: float, t_max: float, rng: random.Random) -> list[float]:
    """Continuous index, discrete state: N(t) jumps by 1 at each returned time."""
    times, t = [], rng.expovariate(rate)
    while t < t_max:
        times.append(t)
        t += rng.expovariate(rate)
    return times


rng = random.Random(42)
print(iid_sequence(30, {"A": 0.3, "C": 0.2, "G": 0.2, "T": 0.3}, rng))
print(wright_fisher_path(20, 10, 15, rng))
print([round(t, 2) for t in poisson_event_times(0.5, 10.0, rng)])
```

```text
GAAATGTACAAGAAGGAGTATGCATCAATG
[10, 9, 10, 11, 11, 10, 12, 14, 14, 12, 12, 14, 11, 11, 9, 7]
[3.33, 3.95, 7.05, 7.28]
```

Each call returns one sample path; questions about the process (a probability, a mean function) need many paths or an exact calculation.

## Worked example

> [!example] Mean and variance functions of drift in a tiny population
> Wright-Fisher model with $2N = 4$ gene copies (two diploids), starting from $X_0 = 2$ copies ($p_0 = 1/2$).
> 1. **Classify.** Index: generations $\{0, 1, 2, \dots\}$; states $\{0, 1, 2, 3, 4\}$: discrete index, discrete state.
> 2. **One generation.** $X_1 \sim \mathrm{Bin}(4, 1/2)$: probabilities $1/16, 4/16, 6/16, 4/16, 1/16$ for 0 to 4 copies; $m(1) = 2$, $v(1) = 4 \cdot \frac12 \cdot \frac12 = 1$.
> 3. **Mean function.** $E[X_{t+1} \mid X_t] = 4 \cdot X_t/4 = X_t$, so $m(t) = 2$ for every $t$.
> 4. **Variance function.** In counts, $v(t) = 16\,p_0q_0[1 - (3/4)^t] = 4[1 - 0.75^t]$: 1 after one generation, 1.75 after two, approaching 4.
> 5. **Absorption.** $P(X_2 \in \{0, 4\}) = \frac{2}{16} + 2 \cdot \frac{4}{16}\left[\left(\tfrac34\right)^4 + \left(\tfrac14\right)^4\right] + \frac{6}{16} \cdot \frac{2}{16} \approx 0.332$.
> 6. **Interpretation.** The limit is 0 or 4 copies with probability 1/2 each, whose variance is $4$: the flat mean hides that every path ends at a boundary.
>
> Propagating the whole distribution numerically, generation by generation (a vector-matrix product, see [[Transition Matrix]]), gives variances 1, 1.75, 3.05 and 3.99 after 1, 2, 5 and 20 generations, as the formula predicts, with absorption probabilities 0.125, 0.332, 0.718 and 0.996.

## Common misconceptions

> [!warning] "A stochastic process is one random variable that changes with time"
> It is a family of random variables, and the content of a model is mostly the **dependence** between them. Independent bases, a frozen homopolymer and a Markov chain can have exactly the same base frequencies at every position (Exercise 2).

> [!warning] "Positions in a sequence are not time, so process models do not apply"
> The index only needs an order. Sequence models are processes along position, read in a conventional direction;[^durbin3] the same mathematics serves generations, branch lengths and seconds.

> [!warning] "The average over replicate populations shows what one population does"
> Under neutral drift the average frequency stays at $p_0$ while every replicate drifts to 0 or 1. Ensemble averages describe the collection, not a typical path, unless the process is ergodic ([[Statistical Ensemble]]).

> [!warning] "A random sequence means a uniform i.i.d. sequence"
> "Random" means generated by a stated stochastic model. A null model for a genome usually keeps its base composition, and often its dinucleotide frequencies, through a [[Markov Chain]]; the choice changes significance values ([[E-Value]]).

## Exercises

> [!question] Exercise 1 (L2)
> Classify each process by index (discrete or continuous) and state (discrete or continuous): (a) Phred quality scores along a sequencing read; (b) the opening and closing of a single ion channel recorded over time; (c) the number of bacteria counted in a culture every hour; (d) the concentration of a morphogen at a fixed point, recorded continuously; (e) the base at one site of a gene along a branch of a phylogeny.

> [!success]- Solution
> (a) Discrete index (position), discrete state (integer scores). (b) Continuous time, discrete state {open, closed}. (c) Discrete index (hourly samples), discrete state (counts), often modelled as continuous when counts are large. (d) Continuous index, continuous state. (e) Continuous time (branch length), discrete state {A, C, G, T}: a [[Continuous-Time Markov Chain]].

> [!question] Exercise 2 (L2)
> Base frequencies are $f_A = f_T = 0.3$, $f_C = f_G = 0.2$. Compute $P(X_1X_2X_3 = \texttt{CGA})$ and $P(X_1X_2X_3 = \texttt{CCC})$ under the i.i.d. model and under the frozen model ($X_t = X_1$ for all $t$). What do the two models share?

> [!success]- Solution
> i.i.d.: $P(\texttt{CGA}) = 0.2 \times 0.2 \times 0.3 = 0.012$ and $P(\texttt{CCC}) = 0.2^3 = 0.008$. Frozen: $P(\texttt{CGA}) = 0$ (the base never changes) and $P(\texttt{CCC}) = P(X_1 = C) = 0.2$. They share every one-dimensional marginal, $P(X_t = b) = f_b$, yet assign different probabilities to paths: a process is defined by its joint distributions.

> [!question] Exercise 3 (L2)
> Sites of an alignment differ independently with probability $p$, and $S_n$ counts the differences among the first $n$ sites ([[Bernoulli Process]]). Find $m(n)$, $v(n)$ and $\operatorname{Cov}(S_m, S_n)$ for $m \le n$, then the correlation of $S_{100}$ and $S_{400}$.

> [!success]- Solution
> $S_n$ is a sum of $n$ independent Bernoulli($p$) variables: $m(n) = np$, $v(n) = np(1-p)$ ([[Binomial Distribution]]). For $m \le n$, $S_n = S_m + (S_n - S_m)$ with the increment independent of $S_m$, so $\operatorname{Cov}(S_m, S_n) = \operatorname{Var}(S_m) = mp(1-p)$. Correlation: $\frac{mp(1-p)}{\sqrt{mp(1-p)\,np(1-p)}} = \sqrt{m/n} = \sqrt{100/400} = 0.5$, whatever $p$. Counts over nested windows are correlated because they share sites.

> [!question] Exercise 4 (L3, Python)
> Simulate 2,000 Wright-Fisher populations with $2N = 20$ and $p_0 = 0.5$ for 200 generations. Compare the ensemble mean of $p_{200}$ with the time averages $\frac{1}{200}\sum_{t=1}^{200} p_t$ of single paths. Is the process ergodic?

> [!success]- Solution
> ```python
> import random
>
>
> def wf_run(two_n: int, count: int, generations: int, rng: random.Random) -> tuple[float, float]:
>     """Return (final frequency, time-averaged frequency) of one Wright-Fisher path."""
>     total = 0.0
>     for _ in range(generations):
>         p = count / two_n
>         count = sum(rng.random() < p for _ in range(two_n))
>         total += count / two_n
>     return count / two_n, total / generations
>
>
> rng = random.Random(1)
> runs = [wf_run(20, 10, 200, rng) for _ in range(2000)]
> print("ensemble mean of p at t = 200:", round(sum(f for f, _ in runs) / len(runs), 3))
> print("fraction of paths absorbed:", sum(f in (0.0, 1.0) for f, _ in runs) / len(runs))
> print("time averages of 6 paths:", [round(a, 2) for _, a in runs[:6]])
> ```
>
> ```text
> ensemble mean of p at t = 200: 0.488
> fraction of paths absorbed: 1.0
> time averages of 6 paths: [0.11, 0.0, 0.95, 0.89, 0.98, 0.94]
> ```
>
> The ensemble mean stays near $p_0 = 0.5$ (the martingale property), but every path is absorbed and each time average is close to 0 or 1, set by where that path ended. Time averages differ from path to path and from the ensemble mean: the process is not ergodic, because 0 and 20 are absorbing states.

## Mastery checklist

- [ ] 1 Recognized: I can define a stochastic process, its index set, state space and sample paths.
- [ ] 2 Understood: I can place a sequence, an allele count, a substitution history and a molecular track in the four index-state classes and explain why marginals do not define a process.
- [ ] 3 Practiced: I can derive mean, variance and covariance functions (Wright-Fisher, counting processes) and simulate sample paths with a seeded generator.
- [ ] 4 Applied: in [[07-evolution-simulator]] or [[bio-simulation]], I summarized many simulated paths into ensemble quantities and compared them with theory.
- [ ] 5 Explained: I can explain stationarity, ergodicity and the martingale property with biological examples, and why one observed path may not reveal ensemble behaviour.

## References

[^6041]: [[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]], Fall 2013, random-processes unit (Bernoulli and Poisson processes, Markov chains as models of probabilistic dynamical systems); verified lectures: 13 "Bernoulli Process" and 16 to 18 on Markov chains.
[^blitz11]: [[Introduction to Probability (Blitzstein)]], 2nd ed., ch. 11 "Markov Chains" (Markov property and transition matrix, classification of states, stationary distribution, reversibility).
[^blitz13]: [[Introduction to Probability (Blitzstein)]], 2nd ed., ch. 13 "Poisson Processes" (Poisson processes in one dimension, conditioning, superposition, thinning, Poisson processes in multiple dimensions).
[^durbin3]: [[Biological Sequence Analysis (Durbin)]], ch. 3 "Markov chains and hidden Markov models" (sequences as Markov chains, the CpG island example, hidden Markov models).
[^hartl]: [[Principles of Population Genetics (Hartl)]], 4th ed. (2006), treatment of random genetic drift (Wright-Fisher binomial sampling, conservation of the expected allele frequency, fixation and loss, diffusion approximation).
[^yang]: [[Molecular Evolution (Yang)]], 2014: Markov chain models of nucleotide substitution along the branches of a tree.
[^pboc]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), treatment of diffusion: random walks and the mean squared displacement.
