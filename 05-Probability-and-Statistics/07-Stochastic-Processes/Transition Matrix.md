---
aliases:
  - Stochastic Matrix
  - Markov Matrix
  - Transition Probability Matrix
  - Chapman-Kolmogorov Equation
  - n-Step Transition Probabilities
  - Matrice de transition
tags:
  - type/concept
  - domain/statistics
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Markov Chain]]"
  - "[[Matrix Multiplication]]"
  - "[[Conditional Probability]]"
  - "[[Law of Total Probability]]"
related:
  - "[[Stationary Distribution]]"
  - "[[Absorbing Markov Chain]]"
  - "[[Eigenvalues and Eigenvectors]]"
  - "[[Diagonalization]]"
  - "[[Substitution Matrix]]"
  - "[[Maximum Likelihood Estimation]]"
  - "[[Higher-Order Markov Chain]]"
  - "[[Continuous-Time Markov Chain]]"
  - "[[Matrix Exponential]]"
  - "[[Hidden Markov Model]]"
  - "[[CpG Island]]"
projects:
  - "[[07-evolution-simulator]]"
  - "[[04-alignment-engine]]"
  - "[[bio-simulation]]"
sources:
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]]"
  - "[[Harvard Stat 110 - Probability]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[Dayhoff 1978 - A Model of Evolutionary Change in Proteins]]"
  - "[[Karlin 1995 - Dinucleotide Relative Abundance Extremes]]"
  - "[[Molecular Evolution (Yang)]]"
---

# Transition Matrix

> [!abstract]
> A transition matrix lists, for every state of a Markov chain, the probabilities of moving to each state in one step; you estimate it by counting observed transitions, and its $n$-th power gives the probabilities over $n$ steps.

## Definition

For a time-homogeneous [[Markov Chain]] on states $1, \dots, k$, the **transition matrix** $P$ has entries $P_{ij} = P(X_{t+1} = j \mid X_t = i)$: row $i$ is the distribution of the next state given the current state $i$. Its entries are non-negative and each row sums to 1 (a **stochastic matrix**). The $n$-step transition probabilities $P(X_{t+n} = j \mid X_t = i)$ are the entries of the matrix power $P^n$, and if the chain starts with distribution $p^{(0)}$ (a row vector), its distribution after $n$ steps is $p^{(0)}P^n$.[^blitz11][^6041] The identity $P^{m+n} = P^mP^n$, which says that an $(m+n)$-step move is an $m$-step move followed by an $n$-step move through some intermediate state, is the **Chapman-Kolmogorov equation**.[^6041]

## Why it matters

- **DNA sequence models.** A first-order Markov model of DNA is a $4 \times 4$ transition matrix estimated from dinucleotide counts. Durbin and colleagues build one matrix from CpG islands and one from the rest of the genome, and score a sequence by the log-ratio of its probabilities under the two: the first step toward the CpG-island [[Hidden Markov Model]].[^durbin3] The same counts give the dinucleotide relative abundances that Karlin and Burge used as a genomic signature.[^karlin]
- **PAM matrices.** Dayhoff's PAM1 is a one-step matrix of amino acid replacement for 1 accepted point mutation per 100 residues; PAM$n$ is its $n$-th power ([[Substitution Matrix]]).[^dayhoff]
- **Population genetics.** The Wright-Fisher model is a $(2N + 1) \times (2N + 1)$ transition matrix on allele counts; its powers give the distribution of the count after $t$ generations, and its structure gives fixation probabilities ([[Absorbing Markov Chain]], [[07-evolution-simulator]]).
- **Every hidden Markov model** carries a transition matrix between its hidden states (gene finders, profile HMMs, chromatin-state segmenters), estimated by the same counting when the states are labelled.[^durbin3]

## Core (L2)

### Reading the matrix

Row = current state, column = next state. For DNA in the order A, C, G, T, the entry in row C, column G is $P(\text{next base} = G \mid \text{current base} = C)$. Two checks catch most errors: every entry is in $[0, 1]$, and every **row** sums to 1 (columns need not). Conventions differ: NumPy code usually writes distributions as row vectors and computes `p @ P`; some textbooks and papers use column-stochastic matrices and write $Pp$, and multiplying on the wrong side silently gives nonsense.

> [!warning] Two meanings of "transition"
> In a transition matrix, "transition" means any change of state. In molecular evolution, a transition is a purine-purine or pyrimidine-pyrimidine substitution, as opposed to a transversion ([[Point Mutation]]). Substitution models use both meanings at once (Computational representation).

### $n$-step probabilities: Chapman-Kolmogorov

To go from $i$ to $j$ in $m + n$ steps, the chain must be in some state $k$ at step $m$. Conditioning on that state ([[Law of Total Probability]]) and using the Markov property:

$$P(X_{m+n} = j \mid X_0 = i) = \sum_{k} P(X_m = k \mid X_0 = i)\,P(X_{m+n} = j \mid X_m = k) = \sum_k (P^m)_{ik}(P^n)_{kj}.$$

> [!tip] In plain words
> Cut the trip in two at some state $k$: multiply the chance of getting there by the chance of going on to $j$, then add up all the possible stops (Σ). With two stops: 0.5 × 0.2 + 0.5 × 0.6 = 0.4.

The right-hand side is the $(i, j)$ entry of the product $P^mP^n$ ([[Matrix Multiplication]]).[^6041] Applying it repeatedly with $m = 1$ gives $P^{(n)} = P^n$: matrix powers sum over all intermediate paths at once, instead of listing the $k^{n-1}$ paths one by one.

```mermaid
flowchart LR
    I(("i, step 0")) -- "P^m (i,A)" --> A(("A, step m"))
    I -- "P^m (i,C)" --> C(("C, step m"))
    I -- "P^m (i,G)" --> G(("G, step m"))
    I -- "P^m (i,T)" --> T(("T, step m"))
    A -- "P^n (A,j)" --> J(("j, step m+n"))
    C -- "P^n (C,j)" --> J
    G -- "P^n (G,j)" --> J
    T -- "P^n (T,j)" --> J
```

*Chapman-Kolmogorov: the probability of reaching $j$ is the sum over the four routes through the base at step $m$, each the product of its two legs.*

### Estimating $P$ from data

Given an observed sequence $x_1 \dots x_L$, count the overlapping pairs: $n_{ij}$ = number of positions $t$ with $x_t = i$, $x_{t+1} = j$, and $n_i = \sum_j n_{ij}$. The maximum-likelihood estimate is the row-normalized count matrix,[^durbin3]

$$\hat P_{ij} = \frac{n_{ij}}{n_i}.$$

> [!tip] In plain words
> Of all the times the sequence was in state $i$ and moved on, which share went to $j$? If A is followed by some letter 20 times, and 5 of these times by G, the estimate is 5/20 = 0.25.

Three remarks turn this formula into correct practice:

1. **Dinucleotide frequency is not transition probability.** The frequency of CG among all pairs is $f_{CG} = n_{CG}/(L - 1)$; the transition probability is $\hat P_{CG} = n_{CG}/n_C$, the frequency of G **among pairs that start with C**. A rare dinucleotide may come from a rare first base or from a low transition probability.
2. **Observed over expected.** Comparing $f_{ij}$ with $f_if_j$, the frequency expected if neighbouring bases were independent, gives the relative abundance $\rho_{ij} = f_{ij}/(f_if_j)$ used by Karlin and Burge.[^karlin] In vertebrate DNA, CG is much rarer than expected because methylated cytosines in CG mutate readily to thymine ([[DNA Methylation]]), except in CpG islands, where methylation is suppressed.[^durbin3]
3. **Small counts.** Each row is estimated from $n_i$ transitions only, with standard error about $\sqrt{\hat P_{ij}(1 - \hat P_{ij})/n_i}$ ([[Multinomial Distribution]]). A transition never seen gets probability 0, which then forbids it forever; adding a **pseudocount** to every cell avoids this.[^durbin3]

### PAM: a one-step matrix and its powers

Dayhoff and colleagues estimated, from alignments of closely related proteins (at least 85% identical), a $20 \times 20$ matrix $M$ of replacement probabilities scaled so that 1% of residues change per step (1 PAM). Assuming each replacement independent of earlier ones, a Markov chain, the matrix for $n$ PAM units is $M^n$, and PAM250 is the 250th power used for distant relationships.[^dayhoff] The power is what makes the extrapolation possible: closely related sequences provide reliable one-step counts, and multiplication accounts for the multiple and back substitutions that accumulate over long distances, which no direct count at large distance could separate. How $M^n$ becomes a log-odds score matrix is in [[Substitution Matrix]]; a nucleotide version with transition bias is computed below.

## Advanced (L3)

- **Computing powers.** $P^n$ by $n - 1$ multiplications costs $O(nk^3)$; repeated squaring ($P^8 = ((P^2)^2)^2$) needs about $2\log_2 n$ products, and an eigendecomposition gives every power at once along with the convergence rate ([[Diagonalization]], [[Eigenvalues and Eigenvectors]]). For a $20 \times 20$ PAM matrix any method is instant; for a Wright-Fisher chain with $2N + 1 = 10^4$ states, a matrix product is already $10^{12}$ operations, and simulation or the [[Diffusion Approximation]] take over.
- **A test of the Markov assumption.** If the sequence really is first-order, the pairs observed at distance $n$ must match $\hat P^n$. A mismatch (pairs two apart more correlated than $\hat P^2$ predicts) means the next base depends on more than the current one: count $(k+1)$-mers and move to a [[Higher-Order Markov Chain]], at the price of $4^k$ rows to estimate (Exercise 5).
- **Discrete steps versus continuous time.** Phylogenetic models use a rate matrix $Q$ and $P(t) = e^{Qt}$ ([[Continuous-Time Markov Chain]], [[Matrix Exponential]]).[^yang] The family satisfies $P(s + t) = P(s)P(t)$, the continuous form of Chapman-Kolmogorov, because $e^{Qs}e^{Qt} = e^{Q(s+t)}$. PAM$n$ $= M^n$ is the discrete analogue, defined only for integer $n$. Going backward, from an observed $P$ to a one-step or rate matrix, is not always possible: a stochastic matrix need not have a stochastic square root or a valid generator (Exercise 6).

## Mathematical representation

- **State space and matrix.** $S = \{1, \dots, k\}$; $P \in [0, 1]^{k \times k}$ with $\sum_j P_{ij} = 1$ for every $i$, i.e. $P\mathbf{1} = \mathbf{1}$ where $\mathbf{1}$ is the all-ones column vector.
- **Closure.** If $P$ and $R$ are stochastic, so is $PR$: entries are non-negative and $PR\mathbf{1} = P\mathbf{1} = \mathbf{1}$. Hence every power $P^n$ is stochastic.
- **Chapman-Kolmogorov.** $P^{(m+n)}_{ij} = \sum_k P^{(m)}_{ik}P^{(n)}_{kj}$, i.e. $P^{(m+n)} = P^{(m)}P^{(n)}$, so $P^{(n)} = P^n$.
- **Marginals.** $p^{(n)}_j = P(X_n = j) = \sum_i p^{(0)}_iP^{(n)}_{ij}$, i.e. $p^{(n)} = p^{(0)}P^n$.
- **Path probability.** $P(X_0 = i_0, \dots, X_n = i_n) = p^{(0)}_{i_0}\prod_{t=1}^{n}P_{i_{t-1}i_t}$ ([[Markov Chain]]).
- **Likelihood and estimator.** Given $x_1 \dots x_L$ (conditioning on $x_1$), $\log \mathcal{L}(P) = \sum_{i,j} n_{ij}\log P_{ij}$. Maximizing each row under $\sum_j P_{ij} = 1$ with a Lagrange multiplier $\lambda_i$: $n_{ij}/P_{ij} = \lambda_i$, so $P_{ij} \propto n_{ij}$ and $\hat P_{ij} = n_{ij}/n_i$ ([[Maximum Likelihood Estimation]]). With pseudocount $\alpha$: $\tilde P_{ij} = (n_{ij} + \alpha)/(n_i + k\alpha)$.

## Computational representation

A matrix is a list of rows; estimation is counting; powers are repeated products. Standard library first, on a sequence simulated from an invented CpG-depleted model:

```python
import random
from collections import Counter

BASES = "ACGT"


def transition_counts(seq: str) -> list[list[int]]:
    """n[i][j] = number of positions where base i is followed by base j (overlapping pairs)."""
    pairs = Counter(zip(seq, seq[1:]))
    return [[pairs[(a, b)] for b in BASES] for a in BASES]


def estimate(counts, pseudo: float = 0.0) -> list[list[float]]:
    """Row-normalized counts (plus an optional pseudocount): the maximum-likelihood matrix."""
    rows = []
    for row in counts:
        total = sum(row) + pseudo * len(row)
        rows.append([(c + pseudo) / total for c in row])
    return rows


def matmul(A, B):
    return [[sum(A[i][k] * B[k][j] for k in range(len(B))) for j in range(len(B[0]))]
            for i in range(len(A))]


def matpow(P, n: int):
    """P^n by repeated squaring: about 2 log2(n) matrix products instead of n."""
    result = [[float(i == j) for j in range(len(P))] for i in range(len(P))]
    while n:
        if n & 1:
            result = matmul(result, P)
        P = matmul(P, P)
        n >>= 1
    return result


TRUE = [[0.30, 0.20, 0.30, 0.20],   # invented first-order DNA model with C -> G depleted
        [0.32, 0.30, 0.08, 0.30],
        [0.25, 0.25, 0.30, 0.20],
        [0.18, 0.24, 0.29, 0.29]]


def simulate(P, n: int, rng: random.Random, start: str = "A") -> str:
    seq = [start]
    for _ in range(n - 1):
        seq.append(rng.choices(BASES, weights=P[BASES.index(seq[-1])])[0])
    return "".join(seq)


rng = random.Random(1)
seq = simulate(TRUE, 20_000, rng)
n = transition_counts(seq)
P_hat = estimate(n)
for b, row, counts in zip(BASES, P_hat, n):
    print(b, [round(x, 3) for x in row], "n_i =", sum(counts))
p_cg, n_c = P_hat[1][2], sum(n[1])
print("C->G:", round(p_cg, 3), "+/-", round((p_cg * (1 - p_cg) / n_c) ** 0.5, 3))
L = len(seq)
f = {b: seq.count(b) / L for b in BASES}
f_cg = n[1][2] / (L - 1)
print("CG observed/expected:", round(f_cg / (f["C"] * f["G"]), 2))
P5 = matpow(P_hat, 5)
P2P3 = matmul(matpow(P_hat, 2), matpow(P_hat, 3))
print("Chapman-Kolmogorov P^5 == P^2 P^3:",
      all(abs(P5[i][j] - P2P3[i][j]) < 1e-12 for i in range(4) for j in range(4)))
print("P(C -> G in 3 steps):", round(matpow(P_hat, 3)[1][2], 3))
```

```text
A [0.301, 0.195, 0.301, 0.202] n_i = 5266
C [0.31, 0.309, 0.077, 0.303] n_i = 4912
G [0.258, 0.249, 0.295, 0.198] n_i = 4852
T [0.181, 0.233, 0.294, 0.292] n_i = 4969
C->G: 0.077 +/- 0.004
CG observed/expected: 0.32
Chapman-Kolmogorov P^5 == P^2 P^3: True
P(C -> G in 3 steps): 0.242
```

About 5,000 transitions per row recover the true probabilities to within $\pm 0.01$; the CG depletion shows up as an observed/expected ratio of 0.32. Three steps after a C, a G is no longer depleted (0.242): the dependence fades with distance, which [[Stationary Distribution]] makes precise. Pairs counted three positions apart in this sequence match $\hat P^3$, as they must for a first-order sequence (Exercise 5 shows a sequence where they do not).

Continuing with NumPy, `np.linalg.matrix_power` replaces `matpow`. A PAM-style nucleotide model (invented rates): per step, a base undergoes its transition with probability 0.008 and each of its two transversions with probability 0.001, so 1% changes per step.

```python
import numpy as np

print("NumPy agrees:", np.allclose(np.linalg.matrix_power(np.array(P_hat), 5), P5))
a, b = 0.008, 0.001                         # order A C G T: A<->G and C<->T are transitions
M = np.array([[1 - a - 2 * b, b, a, b],
              [b, 1 - a - 2 * b, b, a],
              [a, b, 1 - a - 2 * b, b],
              [b, a, b, 1 - a - 2 * b]])
print(" n    same   transition  transversion  ts/tv")
for k in (1, 10, 50, 100, 250, 1000):
    Mk = np.linalg.matrix_power(M, k)
    same, ts, tv = Mk[0, 0], Mk[0, 2], Mk[0, 1] + Mk[0, 3]
    print(f"{k:4d}  {same:.3f}   {ts:.3f}       {tv:.3f}        {ts / tv:.2f}")
```

```text
NumPy agrees: True
 n    same   transition  transversion  ts/tv
   1  0.990   0.008       0.002        4.00
  10  0.907   0.073       0.020        3.73
  50  0.656   0.253       0.091        2.79
 100  0.499   0.336       0.165        2.04
 250  0.347   0.336       0.316        1.06
1000  0.255   0.255       0.491        0.52
```

After 100 steps of 1% change, half the sites still show their original base, not zero: back and multiple substitutions accumulate in the powers. The observed transition/transversion ratio falls from the one-step value 4 toward 0.5, because transitions saturate first (each base has one transition partner but two transversion partners). Raw differences between distant sequences therefore understate both divergence and transition bias, which is why phylogenetics corrects them with a model ([[Nucleotide Substitution Model]], [[Kimura Two-Parameter Model]]).

## Worked example

> [!example] Methylation states along a read
> Neighbouring CpG sites on one read are scored methylated (M) or unmethylated (U). Toy data (invented), 16 consecutive sites: `MMMUMMMMUUUMMMMU`.
> 1. **Count the 15 overlapping pairs.** MM 8, MU 3, UM 2, UU 2. So $n_M = 11$, $n_U = 4$.
> 2. **Normalize rows.** $\hat P_{MM} = 8/11 = 0.727$, $\hat P_{MU} = 3/11 = 0.273$; $\hat P_{UM} = 2/4 = 0.5$, $\hat P_{UU} = 0.5$.
> $$\hat P = \begin{pmatrix} 0.727 & 0.273 \\ 0.5 & 0.5 \end{pmatrix}$$
> 3. **Two steps (Chapman-Kolmogorov).** From M, two sites later: $(\hat P^2)_{MU} = \hat P_{MM}\hat P_{MU} + \hat P_{MU}\hat P_{UU} = \tfrac{8}{11}\cdot\tfrac{3}{11} + \tfrac{3}{11}\cdot\tfrac12 = \tfrac{81}{242} = 0.335$, and $(\hat P^2)_{MM} = 1 - 0.335 = 0.665$.
> 4. **Judge the uncertainty.** Row U rests on 4 transitions: its standard error is $\sqrt{0.25/4} = 0.25$. With a pseudocount of 1 per cell, row U stays $(3/6, 3/6)$ and row M becomes $(9/13, 4/13) = (0.692, 0.308)$: small rows move most.

## Common misconceptions

> [!warning] "The probability of CG is the CG entry of the matrix"
> $\hat P_{CG}$ is $P(G \mid C)$, the frequency of G after a C. The frequency of the dinucleotide CG among all pairs is $f_C\hat P_{CG}$. Mixing them up overstates how rare or common a dinucleotide is, and dividing counts by the total number of pairs instead of by the row total does not give a stochastic matrix.

> [!warning] "$P^n$ means raising each entry to the power $n$"
> $(P^n)_{ij}$ is the matrix power, which sums over intermediate states. $(P_{ij})^n$ is the probability of one particular path ($i \to j \to j \to \cdots$ only when $i = j$), and in general it is far smaller. NumPy's `P ** n` is the elementwise power; the matrix power is `np.linalg.matrix_power(P, n)` or `P @ P @ ...`.

> [!warning] "Pairs counted $n$ apart always equal $\hat P^n$"
> Only if the first-order model is right. For a real genome, the lag-$n$ counts are data and $\hat P^n$ is a prediction; comparing them is a check of the model, not an identity (Exercise 5).

## Exercises

> [!question] Exercise 1 (L2)
> Is $A = \begin{pmatrix} 0.5 & 0.5 \\ 0.2 & 0.7 \end{pmatrix}$ a transition matrix? For $P = \begin{pmatrix} 0.9 & 0.1 \\ 0.4 & 0.6 \end{pmatrix}$ (states: gene on, gene off, invented), compute $P^2$ and the probability that a gene on now is on two steps later.

> [!success]- Solution
> $A$ is not: its second row sums to 0.9. For $P$: $(P^2)_{\text{on,on}} = 0.9 \cdot 0.9 + 0.1 \cdot 0.4 = 0.85$, $(P^2)_{\text{on,off}} = 0.9 \cdot 0.1 + 0.1 \cdot 0.6 = 0.15$, $(P^2)_{\text{off,on}} = 0.4 \cdot 0.9 + 0.6 \cdot 0.4 = 0.60$, $(P^2)_{\text{off,off}} = 0.40$. Answer 0.85: the direct route on-on-on (0.81) plus the detour on-off-on (0.04).

> [!question] Exercise 2 (L2)
> In a toy sequence (invented), the pairs starting with C are: CA 120, CC 95, CG 15, CT 110. The sequence has 1,000 overlapping pairs, with $f_C = 0.34$ and $f_G = 0.20$. Give the C row of $\hat P$, the frequency $f_{CG}$, and the observed/expected ratio $\rho_{CG}$.

> [!success]- Solution
> $n_C = 340$, so the C row is $(120, 95, 15, 110)/340 = (0.353, 0.279, 0.044, 0.324)$. $f_{CG} = 15/1000 = 0.015$, while independence predicts $f_Cf_G = 0.068$: $\rho_{CG} = 0.015/0.068 = 0.22$, a strong CG depletion of the kind seen in vertebrate DNA. Note $f_C\hat P_{CG} = 0.34 \times 0.044 = 0.015 = f_{CG}$.

> [!question] Exercise 3 (L2)
> Prove that the product of two stochastic matrices is stochastic, and deduce from Chapman-Kolmogorov that $P^{(3)} = P^3$. Why does Dayhoff's PAM250 need the Markov assumption?

> [!success]- Solution
> Entries of $PR$ are sums of products of non-negative numbers, and $PR\mathbf{1} = P(R\mathbf{1}) = P\mathbf{1} = \mathbf{1}$. Chapman-Kolmogorov with $m = 2, n = 1$ gives $P^{(3)} = P^{(2)}P^{(1)}$, and with $m = n = 1$, $P^{(2)} = P^2$, so $P^{(3)} = P^3$. The Chapman-Kolmogorov step uses the Markov property: the replacement probabilities after step 1 must not depend on the residues that came before. Without it, the 250-step probabilities cannot be computed from one-step counts, which is exactly what PAM250 does.[^dayhoff]

> [!question] Exercise 4 (L3, Python)
> With the PAM-style nucleotide matrix of the Computational representation, find the smallest $n$ for which fewer than 75% of sites keep their base, and the identity at $n = 250$. Compare with the "1% per step" naive prediction $1 - 0.01n$.

> [!success]- Solution
> ```python
> import numpy as np
>
> a, b = 0.008, 0.001
> M = np.array([[1 - a - 2 * b, b, a, b], [b, 1 - a - 2 * b, b, a],
>               [a, b, 1 - a - 2 * b, b], [b, a, b, 1 - a - 2 * b]])
> n = 1
> while np.linalg.matrix_power(M, n)[0, 0] >= 0.75:
>     n += 1
> print(n, round(np.linalg.matrix_power(M, n)[0, 0], 4), round(np.linalg.matrix_power(M, 250)[0, 0], 3))
> ```
> Output: `32 0.7495 0.347`. Identity falls below 75% after 32 steps (naive: 25), and at 250 steps it is still 0.347, whereas the naive line would be negative. The gap is the multiple and back substitutions that the powers count and the naive line ignores.

> [!question] Exercise 5 (L3, Python)
> Simulate 50,000 bases where each base copies the base two positions back with probability 0.7 and is otherwise uniform. Estimate $\hat P$ from adjacent pairs and compare $(\hat P^2)_{AA}$ with the frequency of A two positions after an A. Conclude about the order of the chain.

> [!success]- Solution
> ```python
> import random
> from collections import Counter
>
> import numpy as np
>
> B = "ACGT"
> rng = random.Random(2)
> s = [rng.choice(B), rng.choice(B)]
> for _ in range(50_000 - 2):
>     s.append(s[-2] if rng.random() < 0.7 else rng.choice(B))
> s = "".join(s)
> pairs = Counter(zip(s, s[1:]))
> P = np.array([[pairs[(x, y)] for y in B] for x in B], dtype=float)
> P /= P.sum(axis=1, keepdims=True)
> lag2 = Counter(zip(s, s[2:]))
> print(P[0].round(3), round(np.linalg.matrix_power(P, 2)[0, 0], 3),
>       round(lag2[("A", "A")] / sum(lag2[("A", y)] for y in B), 3))
> ```
> Output: `[0.261 0.245 0.248 0.245] 0.253 0.779`. Adjacent bases look independent (each row is close to uniform), so the first-order model predicts 0.253, but A follows A two positions later 77.9% of the time ($0.7 + 0.3/4 = 0.775$ in theory). The dependence skips a position: a first-order chain cannot represent it, a second-order one can ([[Higher-Order Markov Chain]]).

> [!question] Exercise 6 (L3)
> Show that $P = \begin{pmatrix} 0.2 & 0.8 \\ 0.6 & 0.4 \end{pmatrix}$ has no real square root (no real $S$ with $S^2 = P$), hence no "half-step" matrix, and no rate matrix $Q$ with $e^{Qt} = P$. What does this imply for converting an observed $P$ into a continuous-time model?

> [!success]- Solution
> The eigenvalues of $P$ are 1 and $\operatorname{tr}P - 1 = -0.4$ ([[Eigenvalues and Eigenvectors]]). If $S^2 = P$, each eigenvalue of $S$ squares to an eigenvalue of $P$, so $S$ has eigenvalues $\pm 1$ and $\pm i\sqrt{0.4}$. A real $2 \times 2$ matrix has either two real eigenvalues or a complex-conjugate pair, never one real and one non-real: no real $S$ exists. A two-state rate matrix $Q = \begin{pmatrix} -\alpha & \alpha \\ \beta & -\beta \end{pmatrix}$ gives $e^{Qt}$ with eigenvalues 1 and $e^{-(\alpha + \beta)t} > 0$, never $-0.4$. An observed one-step matrix with a negative eigenvalue (a chain that tends to alternate) is therefore incompatible with any continuous-time Markov model: estimating $Q$ from $P$ needs a check, not just a matrix logarithm.

## Mastery checklist

- [ ] 1 Recognized: I can say what $P_{ij}$ means, check that a matrix is stochastic, and state that $P^n$ gives $n$-step probabilities.
- [ ] 2 Understood: I can derive Chapman-Kolmogorov from the law of total probability, compute $P^2$ by hand, and explain the difference between a dinucleotide frequency and a transition probability.
- [ ] 3 Practiced: I can estimate $\hat P$ from a sequence with pseudocounts and standard errors, compute powers by repeated squaring, and reproduce the PAM-style saturation table.
- [ ] 4 Applied: I estimated a dinucleotide transition matrix from a real genome FASTA, measured its CG depletion, and built the Wright-Fisher transition matrix in [[07-evolution-simulator]].
- [ ] 5 Explained: I can explain why PAM250 is a matrix power, when the first-order assumption fails, and why not every observed matrix comes from a continuous-time model.

## References

[^blitz11]: [[Introduction to Probability (Blitzstein)]], 2nd ed., ch. 11 "Markov Chains" (transition matrix, $n$-step transition probabilities as matrix powers, marginal distribution of $X_n$).
[^6041]: [[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]], random-processes part: Markov chains ($n$-step transition probabilities and the Chapman-Kolmogorov equation). See also [[Harvard Stat 110 - Probability]], Markov chains part.
[^durbin3]: [[Biological Sequence Analysis (Durbin)]], ch. 3 "Markov chains and hidden Markov models" (CpG islands and CG depletion, transition probabilities estimated from counts, log-odds discrimination of two Markov models, pseudocounts).
[^dayhoff]: [[Dayhoff 1978 - A Model of Evolutionary Change in Proteins]], *Atlas of Protein Sequence and Structure* 5(3):345-352.
[^karlin]: [[Karlin 1995 - Dinucleotide Relative Abundance Extremes]], *Trends in Genetics* 11(7):283-290.
[^yang]: [[Molecular Evolution (Yang)]], models of sequence evolution (transition probability matrices $P(t) = e^{Qt}$).
