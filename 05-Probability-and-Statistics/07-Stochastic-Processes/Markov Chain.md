---
aliases:
  - Discrete-Time Markov Chain
  - DTMC
  - Markov Property
  - Chaîne de Markov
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
  - "[[Conditional Probability]]"
  - "[[Joint Distribution]]"
  - "[[Random Walk]]"
  - "[[Matrix Multiplication]]"
related:
  - "[[Transition Matrix]]"
  - "[[Stationary Distribution]]"
  - "[[Absorbing Markov Chain]]"
  - "[[Higher-Order Markov Chain]]"
  - "[[Hidden Markov Model]]"
  - "[[Continuous-Time Markov Chain]]"
  - "[[Wright-Fisher Model]]"
  - "[[Genetic Drift]]"
  - "[[CpG Island]]"
  - "[[Detailed Balance]]"
  - "[[Markov Chain Monte Carlo]]"
projects:
  - "[[07-evolution-simulator]]"
  - "[[bio-simulation]]"
sources:
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]]"
  - "[[Harvard Stat 110 - Probability]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[MIT 6.047 - Computational Biology]]"
  - "[[Principles of Population Genetics (Hartl)]]"
  - "[[Molecular Evolution (Yang)]]"
  - "[[Bayesian Data Analysis (Gelman)]]"
---

# Markov Chain

> [!abstract]
> A Markov chain is a random sequence of states in which the next state depends only on the current one: a DNA model where each base depends on the previous base, or an allele count where next generation's count depends only on this generation's. The probability of a whole path is then a product of one-step transition probabilities.

## Definition

A (discrete-time) **Markov chain** is a sequence of random variables $X_0, X_1, X_2, \dots$ with values in a finite or countable **state space** $S$ that satisfies the **Markov property**: for every $n$ and all states,
$$P(X_{n+1} = j \mid X_n = i, X_{n-1} = i_{n-1}, \dots, X_0 = i_0) = P(X_{n+1} = j \mid X_n = i).$$

> [!tip] In plain words
> The bar means "given". Knowing the whole history (left) or only the present state (right) gives the same chances. It is like a board game with dice: the next square depends on where the piece is, not on how it got there.

Given the present, the past brings no further information about the future.[^blitz11][^6041] When $p_{ij} = P(X_{n+1} = j \mid X_n = i)$ does not depend on $n$, the chain is **time-homogeneous**, and the $p_{ij}$ form its **transition matrix** $P$, whose rows sum to 1 ([[Transition Matrix]]). A chain is specified by $P$ and the distribution of $X_0$. Andrey Markov introduced these chains in 1906.[^blitz11]

## Why it matters

- **Sequence models.** Modelling each base as dependent on the previous one is the simplest model that captures dinucleotide preferences; two such models, one for CpG islands and one for other DNA, already classify sequences by a log-odds score.[^durbin3] Higher orders give the background models of motif search and the coding models of gene finders ([[Higher-Order Markov Chain]], [[Gene Finding]]).
- **Hidden Markov models.** An HMM is a Markov chain of hidden states (island or not, exon or intron) that emits the observed bases; Viterbi and forward-backward are dynamic programming over that chain ([[Hidden Markov Model]]).[^durbin3][^6047]
- **Population genetics.** The number of copies of an allele in the [[Wright-Fisher Model]] is a Markov chain with absorbing states at loss and fixation; [[07-evolution-simulator]] implements it ([[Genetic Drift]], [[Absorbing Markov Chain]]).[^hartl]
- **Phylogenetics.** Nucleotide, amino-acid and codon substitution models are Markov chains in continuous time along the branches of a tree ([[Continuous-Time Markov Chain]], [[Nucleotide Substitution Model]]).[^yang]

## Core (L2)

### The Markov property

The present **screens off** the past: once $X_n$ is known, earlier states are irrelevant for predicting $X_{n+1}$. This is not independence. In a dinucleotide model, the base after a C depends on that C, and the base two positions later still depends on the C, but only through the base in between. Formally, past and future are **conditionally independent** given the present ([[Independence (Probability)]]).

A chain is drawn as a **state diagram**: one node per state, one arrow per non-zero $p_{ij}$, labelled with its probability; the arrows leaving a node sum to 1. The Wright-Fisher chain for a single diploid individual ($2N = 2$ gene copies) has three states, two of them **absorbing** (once entered, never left):

```mermaid
flowchart LR
    S0(("0 copies")) -->|1| S0
    S1(("1 copy")) -->|1/4| S0
    S1 -->|1/2| S1
    S1 -->|1/4| S2(("2 copies"))
    S2 -->|1| S2
```

From 1 copy, the next generation draws 2 copies, each the allele with probability 1/2: $\mathrm{Bin}(2, 1/2)$ gives 0, 1, 2 copies with probabilities 1/4, 1/2, 1/4.

### The probability of a path

By the chain rule of [[Conditional Probability]] and then the Markov property, the probability of a whole path is the initial probability times the transition probabilities along it:
$$P(X_0 = x_0, X_1 = x_1, \dots, X_n = x_n) = P(X_0 = x_0)\prod_{t=1}^{n} p_{x_{t-1}x_t}.$$

> [!tip] In plain words
> Follow the path and multiply (Π) the chance of the first state by the chance of each move. A start with chance 0.5, then moves with chances 0.2 and 0.9, give 0.5 × 0.2 × 0.9 = 0.09.

For long paths the product underflows floating point, so it is computed as a sum of logarithms. Two consequences used throughout this MOC:

- **Holding times are geometric.** A chain in state $i$ stays there for exactly $k$ steps with probability $p_{ii}^{k-1}(1 - p_{ii})$: a [[Geometric Distribution]] with mean $1/(1 - p_{ii})$, which is why an HMM state imposes geometric lengths on the features it models.[^durbin3]
- **Distributions propagate linearly.** Summing the path formula over intermediate states gives the distribution after $n$ steps as the row vector of $X_0$ multiplied $n$ times by $P$ ([[Transition Matrix]], Chapman-Kolmogorov).[^blitz11]

### DNA as a Markov chain

In the first-order model of Durbin et al., the probability of a sequence $x = x_1 \dots x_L$ is[^durbin3]
$$P(x) = P(x_1)\prod_{i=2}^{L} a_{x_{i-1}x_i}, \qquad a_{st} = P(x_i = t \mid x_{i-1} = s).$$

> [!tip] In plain words
> Read the sequence from left to right and multiply (Π). For CGT: the chance of starting with C, times the chance that G follows C, times the chance that T follows G.

The 16 transition probabilities (12 free, since each row sums to 1) are estimated from training sequences by counting dinucleotides, $\hat a_{st} = c_{st}/\sum_{t'} c_{st'}$ (Exercise 3). Durbin et al. estimate a "+" model from human sequences annotated as [[CpG Island|CpG islands]] and a "−" model from other regions, and score a new sequence by the log-odds ratio
$$S(x) = \log_2 \frac{P(x \mid +)}{P(x \mid -)} = \sum_{i=2}^{L} \log_2 \frac{a^+_{x_{i-1}x_i}}{a^-_{x_{i-1}x_i}},$$
positive values favouring an island.[^durbin3] The first letter drops out because both models are given the same start probabilities. The most informative step is C → G: in the human genome the C of a CG dinucleotide is often methylated and mutates readily to T, so CG is rare outside islands.[^durbin3] A fixed window cannot find island boundaries; letting the model itself switch between "+" and "−" states is what the [[Hidden Markov Model]] does.

> [!tip] In plain words
> Each pair of neighboring letters brings points: how much more likely is it inside an island than outside? The base-2 log makes the scale easy to read: twice as likely is +1, equally likely is 0, half as likely is −1. Add up the points.

### Allele counts as a Markov chain

With $2N$ gene copies and $X_t$ copies of allele A in generation $t$, the Wright-Fisher model draws the next generation binomially:[^hartl]
$$p_{ij} = P(X_{t+1} = j \mid X_t = i) = \binom{2N}{j}\left(\frac{i}{2N}\right)^{j}\left(1 - \frac{i}{2N}\right)^{2N - j}, \qquad i, j \in \{0, \dots, 2N\}.$$

> [!tip] In plain words
> Each copy of the next generation is drawn at random from the current one, so it is an A with chance $i/2N$, like the toss of a loaded coin. From 2 copies out of 4, the chance of having 2 again is 6/16 = 0.375.

States 0 (loss) and $2N$ (fixation) are absorbing. The chain is Markov because the next generation is sampled from the current allele frequency only; how the population got there is irrelevant. Since $E[X_{t+1} \mid X_t] = X_t$, the expected count never changes, and an allele at initial frequency $p_0$ is eventually fixed with probability $p_0$ (Exercise 5; [[Absorbing Markov Chain]] computes such probabilities exactly).[^hartl]

## Advanced (L3)

- **Higher order by state expansion.** A chain where $X_{n+1}$ depends on $(X_{n-1}, X_n)$ is not Markov on bases, but the pairs $Y_n = (X_{n-1}, X_n)$ form an ordinary Markov chain on 16 states (Exercise 4). Every $k$-th-order model is a first-order chain on $k$-mers, with $4^k \times 3$ free parameters ([[Higher-Order Markov Chain]], [[K-mer]]).
- **A function of a chain is usually not a chain.** Recoding bases as purine/pyrimidine, or observing only the emitted bases of an HMM, generally destroys the Markov property: the hidden state carries memory that the observation does not reveal. This is exactly why HMM inference must sum or maximize over hidden paths.[^durbin3]
- **Classification of states and long-run behaviour.** States are recurrent or transient, chains are irreducible or not, periodic or aperiodic; an irreducible, aperiodic finite chain converges to a unique [[Stationary Distribution]] from any start.[^blitz11] Absorbing chains such as Wright-Fisher are the reducible counterpart.
- **First-step analysis.** Conditioning on the first transition turns hitting probabilities and expected hitting times into linear equations, as in the gambler's ruin of the [[Random Walk]]; [[Absorbing Markov Chain]] solves them in matrix form.
- **Reversibility.** A stationary chain that looks the same run backward satisfies $\pi_ip_{ij} = \pi_jp_{ji}$ ([[Detailed Balance]]).[^blitz11] The general time-reversible family of substitution models, used throughout phylogenetics, consists of reversible continuous-time chains.[^yang]

## Frontier (M1)

- **Designed chains.** Metropolis-type algorithms construct a chain whose stationary distribution is a target posterior, then use the ergodic average of one long path ([[Markov Chain Monte Carlo]], [[Metropolis-Hastings Algorithm]]).[^gelman] Convergence diagnostics are questions about mixing of a Markov chain.
- **From chains to diffusions.** For large populations the Wright-Fisher chain is approximated by a diffusion, which gives fixation probabilities under selection and mean times to fixation in closed form ([[Diffusion Approximation]]).[^hartl]
- **Annotation at genome scale.** Gene finders and profile HMMs are built on hidden Markov chains; MIT 6.047 develops them from HMMs to gene finding ([[Gene Finding]], [[Profile Hidden Markov Model]]).[^6047]

## Mathematical representation

- **Chain**: $(X_n)_{n \ge 0}$ on $S$, initial distribution $\pi^{(0)}_i = P(X_0 = i)$, transition matrix $P = (p_{ij})$ with $p_{ij} \ge 0$ and $\sum_j p_{ij} = 1$.
- **Path probability**: $P(x_0, \dots, x_n) = \pi^{(0)}_{x_0}\prod_{t=1}^n p_{x_{t-1}x_t}$; log-likelihood $\ell = \log \pi^{(0)}_{x_0} + \sum_{i,j} n_{ij}\log p_{ij}$, where $n_{ij}$ counts the transitions $i \to j$ in the path.
- **Maximum likelihood**: maximizing $\sum_j n_{ij}\log p_{ij}$ under $\sum_j p_{ij} = 1$ gives $\hat p_{ij} = n_{ij}/\sum_{j'} n_{ij'}$ (a Lagrange multiplier per row; [[Maximum Likelihood Estimation]]).[^durbin3]
- **$n$-step behaviour**: $P(X_n = j \mid X_0 = i) = (P^n)_{ij}$ and $\pi^{(n)} = \pi^{(0)}P^n$, from $P^{m+n} = P^mP^n$ (Chapman-Kolmogorov).[^blitz11]
- **Wright-Fisher martingale**: $E[X_{t+1} \mid X_t = i] = 2N \cdot \frac{i}{2N} = i$, so $E[X_t] = X_0$ for all $t$.

## Computational representation

States are indexed by integers (or keys of a dictionary), and $P$ is a list of rows, a dictionary of rows, or a NumPy array. A sequence model and its log-odds score, with the standard library and two **invented** toy matrices that mimic the qualitative pattern of island and background DNA (C → G frequent versus rare):

```python
import math

BASES = "ACGT"
# Invented first-order models: row = current base, entries = P(next base) in ACGT order.
PLUS = {"A": [0.20, 0.30, 0.35, 0.15], "C": [0.15, 0.35, 0.30, 0.20],    # island-like
        "G": [0.15, 0.35, 0.35, 0.15], "T": [0.10, 0.35, 0.35, 0.20]}
MINUS = {"A": [0.30, 0.20, 0.30, 0.20], "C": [0.30, 0.30, 0.10, 0.30],   # background-like
         "G": [0.25, 0.25, 0.30, 0.20], "T": [0.20, 0.25, 0.30, 0.25]}


def log_prob(seq: str, P: dict[str, list[float]], start: float = 0.25) -> float:
    """Natural log of P(x_1) * prod_i P(x_i | x_{i-1}) under a first-order chain."""
    lp = math.log(start)
    for prev, cur in zip(seq, seq[1:]):
        lp += math.log(P[prev][BASES.index(cur)])
    return lp


def log_odds_bits(seq: str) -> float:
    """log2 P(seq | PLUS) / P(seq | MINUS); positive favours the island-like model."""
    return (log_prob(seq, PLUS) - log_prob(seq, MINUS)) / math.log(2)


print(round(log_odds_bits("ACGCG"), 3), round(math.exp(log_prob("ACGCG", PLUS)), 6))
```

```text
4.24 0.002363
```

The score matches the hand calculation of the Worked example; $0.002363 = \frac14 \times 0.00945$ is the probability of the path under "+". Simulating a chain is one weighted draw per step from the current row, `rng.choices(BASES, weights=PLUS[prev])` (Exercise 3). The Wright-Fisher matrix for $2N = 4$, and the distribution of the count after 1 to 3 generations from $X_0 = 2$:

```python
from math import comb


def wright_fisher_matrix(two_n: int) -> list[list[float]]:
    """P[i][j] = P(j copies next generation | i copies now) = Bin(2N, i/2N) at j."""
    return [[comb(two_n, j) * (i / two_n) ** j * (1 - i / two_n) ** (two_n - j)
             for j in range(two_n + 1)] for i in range(two_n + 1)]


def step(dist: list[float], P: list[list[float]]) -> list[float]:
    """Distribution one generation later: the row vector dist times P."""
    return [sum(dist[i] * P[i][j] for i in range(len(P))) for j in range(len(P))]


P = wright_fisher_matrix(4)
for i, row in enumerate(P):
    print(i, [round(x, 4) for x in row])
dist = [0, 0, 1, 0, 0]
for t in (1, 2, 3):
    dist = step(dist, P)
    print("t =", t, [round(x, 4) for x in dist])
```

```text
0 [1.0, 0.0, 0.0, 0.0, 0.0]
1 [0.3164, 0.4219, 0.2109, 0.0469, 0.0039]
2 [0.0625, 0.25, 0.375, 0.25, 0.0625]
3 [0.0039, 0.0469, 0.2109, 0.4219, 0.3164]
4 [0.0, 0.0, 0.0, 0.0, 1.0]
t = 1 [0.0625, 0.25, 0.375, 0.25, 0.0625]
t = 2 [0.166, 0.2109, 0.2461, 0.2109, 0.166]
t = 3 [0.249, 0.1604, 0.1813, 0.1604, 0.249]
```

Rows 0 and 4 are the absorbing states; probability mass flows into them generation after generation while the distribution stays symmetric around 2.

## Worked example

> [!example] Is `ACGCG` island-like? (toy models above, invented numbers)
> 1. **Transitions.** `ACGCG` contains the steps A→C, C→G, G→C, C→G. With the same start probability 1/4 under both models, the first base cancels in the ratio.
> 2. **Path probabilities.** Under "+": $0.30 \times 0.30 \times 0.35 \times 0.30 = 0.00945$. Under "−": $0.20 \times 0.10 \times 0.25 \times 0.10 = 0.0005$.
> 3. **Log-odds per step.**
>
> | Step | $a^+$ | $a^-$ | $\log_2(a^+/a^-)$ |
> |---|---:|---:|---:|
> | A→C | 0.30 | 0.20 | 0.585 |
> | C→G | 0.30 | 0.10 | 1.585 |
> | G→C | 0.35 | 0.25 | 0.485 |
> | C→G | 0.30 | 0.10 | 1.585 |
> | **Sum** | | | **4.240** |
>
> 4. **Decision.** $S = 4.24$ bits, i.e. the sequence is $2^{4.24} \approx 18.9$ times more probable under "+": classified island-like. The two C→G steps contribute three quarters of the score.
> 5. **Check with the Markov property.** Only consecutive pairs enter the calculation: `ACGCG` and any sequence with the same first base and the same four transitions in another order would get the same score. A first-order model sees dinucleotides, nothing longer.

## Common misconceptions

> [!warning] "Markov means the bases are independent"
> Consecutive states are dependent; the Markov property only says that, given the current state, earlier states add nothing. $X_{n+2}$ still depends on $X_n$, through $X_{n+1}$.

> [!warning] "Markov means the past never matters"
> It matters whenever the present is not observed. In an HMM the observed bases are not Markov: the past of the sequence carries information about the hidden state, and hence about the future.[^durbin3]

> [!warning] "The transition matrix holds dinucleotide frequencies"
> $p_{ij} = P(\text{next} = j \mid \text{current} = i)$ is a conditional probability: each **row** sums to 1. Dinucleotide frequencies $f_{ij}$ sum to 1 over the whole table, and $p_{ij} = f_{ij}/f_{i\cdot}$.

> [!warning] "One chain fitted to a genome describes the genome"
> A single first-order chain averages over islands, genes, repeats and regions of different composition. It is a background model, not a description; heterogeneity needs several chains and a way to switch between them ([[Hidden Markov Model]]).

## Exercises

> [!question] Exercise 1 (L2)
> Which of these are Markov chains? (a) Bases drawn i.i.d. from fixed frequencies. (b) Wright-Fisher allele counts. (c) The running number of G or C bases, $G_n$, along a sequence generated by a first-order chain like `PLUS`. (d) The pair $(G_n, X_n)$, count and current base.

> [!success]- Solution
> (a) Yes, trivially: every row of $P$ is the same frequency vector. (b) Yes: the next count is $\mathrm{Bin}(2N, X_t/2N)$, a function of the present only. (c) Not in general: whether $G_{n+1} = G_n + 1$ depends on the current base, which $G_n$ does not reveal, and the earlier path of $G$ carries information about it. (d) Yes: the next base depends on $X_n$ and then $G_{n+1} = G_n + [X_{n+1} \in \{G, C\}]$. Adding the missing variable to the state restores the Markov property.

> [!question] Exercise 2 (L2)
> For Wright-Fisher with $2N = 4$, starting from $X_0 = 2$: (a) give the probability of the path $2 \to 3 \to 4$; (b) give the row of $P$ for state 3; (c) compute the probability that the allele is lost or fixed by generation 2.

> [!success]- Solution
> (a) $p_{23}p_{34} = \binom43 0.5^4 \times 0.75^4 = 0.25 \times 0.3164 \approx 0.0791$. (b) $\mathrm{Bin}(4, 0.75)$: $(0.0039, 0.0469, 0.2109, 0.4219, 0.3164)$ for 0 to 4 copies. (c) Absorbed at generation 1 with probability $2/16$; from 1 or 3 copies (probability $4/16$ each), absorption in one step has probability $0.75^4 + 0.25^4 = 82/256$; from 2 copies, $2/16$. Total $\frac{2}{16} + 2 \cdot \frac{4}{16} \cdot \frac{82}{256} + \frac{6}{16} \cdot \frac{2}{16} \approx 0.332$, the sum of the end entries of the $t = 2$ distribution above.

> [!question] Exercise 3 (L3, Python)
> Simulate 5,000 bases from `PLUS`, estimate the transition matrix by counting, and compare the maximized log-likelihood of the first-order chain with that of an i.i.d. model with the observed base frequencies (both conditioning on the first base). How many extra parameters does the chain use?

> [!success]- Solution
> ```python
> import math
> import random
>
> BASES = "ACGT"
> PLUS = {"A": [0.20, 0.30, 0.35, 0.15], "C": [0.15, 0.35, 0.30, 0.20],
>         "G": [0.15, 0.35, 0.35, 0.15], "T": [0.10, 0.35, 0.35, 0.20]}
>
> rng = random.Random(3)
> seq = ["A"]
> for _ in range(4999):
>     seq.append(rng.choices(BASES, weights=PLUS[seq[-1]])[0])
> seq = "".join(seq)
>
> counts = {a: {b: 0 for b in BASES} for a in BASES}
> for prev, cur in zip(seq, seq[1:]):
>     counts[prev][cur] += 1
> est = {a: {b: counts[a][b] / sum(counts[a].values()) for b in BASES} for a in BASES}
> print("C row:", {b: round(est["C"][b], 3) for b in BASES})
>
> freq = {b: seq.count(b) / len(seq) for b in BASES}
> ll_markov = sum(math.log(est[p][c]) for p, c in zip(seq, seq[1:]))
> ll_iid = sum(math.log(freq[c]) for c in seq[1:])
> print(round(ll_markov, 1), round(ll_iid, 1), "LR statistic:", round(2 * (ll_markov - ll_iid), 1))
> ```
>
> ```text
> C row: {'A': 0.144, 'C': 0.352, 'G': 0.301, 'T': 0.203}
> -6551.3 -6583.8 LR statistic: 65.1
> ```
>
> The estimated C row is close to the true $(0.15, 0.35, 0.30, 0.20)$. The chain has $12$ free parameters against $3$ for the i.i.d. model, 9 more; a likelihood-ratio statistic of 65 is far above what 9 extra parameters gain on data without dependence, so the dinucleotide structure is real ([[Likelihood Ratio Test]]).

> [!question] Exercise 4 (L3)
> In a second-order model, $P(X_{n+1} = c \mid X_{n-1} = a, X_n = b) = q_{ab,c}$. Show that $Y_n = (X_{n-1}, X_n)$ is a first-order Markov chain. How many states and non-zero transitions does it have, and how many free parameters?

> [!success]- Solution
> $Y_{n+1} = (X_n, X_{n+1})$ is determined by $Y_n = (a, b)$ and the new base $c$, whose distribution depends only on $(a, b)$; earlier $Y$'s add nothing. So $P(Y_{n+1} = (b', c) \mid Y_n = (a, b)) = q_{ab,c}$ if $b' = b$ and 0 otherwise. States: $4^2 = 16$; each row has 4 non-zero entries (the first letter of the new pair is forced), so 64 non-zero entries out of 256; free parameters $16 \times 3 = 48$. The same construction turns any $k$-th-order chain into a first-order chain on $4^k$ states ([[Higher-Order Markov Chain]]).

> [!question] Exercise 5 (M1, Python)
> Argue that a neutral allele with $X_0$ copies among $2N$ is fixed with probability $X_0/2N$, then check by simulation for $2N = 20$, $X_0 = 4$.

> [!success]- Solution
> $E[X_{t+1} \mid X_t] = X_t$, so $E[X_t] = X_0$ for every $t$. The chain is absorbed with probability 1 (from any interior state there is a positive probability of jumping straight to 0), and at absorption $X_\infty \in \{0, 2N\}$, so $X_0 = E[X_\infty] = 2N \cdot P(\text{fixation})$, giving $P(\text{fixation}) = X_0/2N$. (Exchanging limit and expectation is justified because $X_t$ is bounded; this is the optional stopping argument for martingales.)
>
> ```python
> import random
>
> rng = random.Random(6)
> two_n, start, reps = 20, 4, 20_000
> fixed = 0
> for _ in range(reps):
>     x = start
>     while 0 < x < two_n:
>         x = sum(rng.random() < x / two_n for _ in range(two_n))
>     fixed += x == two_n
> print(fixed / reps, start / two_n)
> ```
>
> ```text
> 0.2028 0.2
> ```
>
> The simulated fraction agrees with $p_0 = 0.2$ within sampling error (standard error $\sqrt{0.2 \times 0.8/20000} \approx 0.003$).

## Mastery checklist

- [ ] 1 Recognized: I can state the Markov property, name the transition matrix and draw a state diagram.
- [ ] 2 Understood: I can explain why Markov is not independence, compute path probabilities and log-odds scores, and write the Wright-Fisher transition probabilities.
- [ ] 3 Practiced: I can estimate a transition matrix by counting, simulate a chain, propagate distributions and expand a higher-order chain into a first-order one.
- [ ] 4 Applied: in [[07-evolution-simulator]] and [[bio-simulation]], I implemented Wright-Fisher as a Markov chain and checked fixation probabilities; on real DNA, I trained "+" and "−" dinucleotide models and scored sequences.
- [ ] 5 Explained: I can teach when the Markov property holds or fails (hidden states, functions of chains, heterogeneous genomes) and how the same object underlies HMMs, substitution models and MCMC.

## References

[^blitz11]: [[Introduction to Probability (Blitzstein)]], 2nd ed., ch. 11 "Markov Chains" (Markov's 1906 introduction; Markov property and transition matrix, $n$-step transition probabilities, classification of states, stationary distribution, reversibility).
[^6041]: [[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]], Fall 2013, lectures 16 to 18 on Markov chains (finite-state probabilistic dynamical systems, transient and long-term behaviour). See also [[Harvard Stat 110 - Probability]], Markov chains part.
[^durbin3]: [[Biological Sequence Analysis (Durbin)]], ch. 3 "Markov chains and hidden Markov models" (first-order DNA models, transition probabilities estimated from counts, the CpG island "+" and "−" models and log-odds discrimination, methylation and CpG depletion, geometric state lengths, hidden Markov models).
[^6047]: [[MIT 6.047 - Computational Biology]], genomes part (hidden Markov models, gene finding).
[^hartl]: [[Principles of Population Genetics (Hartl)]], 4th ed. (2006), treatment of random genetic drift (Wright-Fisher binomial sampling, absorption by fixation or loss, fixation probability equal to the initial frequency, diffusion approximation).
[^yang]: [[Molecular Evolution (Yang)]], 2014: Markov chain models of nucleotide, amino-acid and codon substitution, time-reversible models.
[^gelman]: [[Bayesian Data Analysis (Gelman)]], 3rd ed. (2013), treatment of Markov chain simulation (the Metropolis algorithm and convergence to the target distribution).
