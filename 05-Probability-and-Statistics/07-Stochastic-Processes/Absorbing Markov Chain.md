---
aliases:
  - Absorbing State
  - Fundamental Matrix
  - Absorption Probability
  - First-Step Analysis
  - Chaîne de Markov absorbante
tags:
  - type/concept
  - domain/statistics
  - domain/mathematics
  - domain/biology
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Markov Chain]]"
  - "[[Transition Matrix]]"
  - "[[Inverse Matrix]]"
  - "[[Expected Value]]"
related:
  - "[[Genetic Drift]]"
  - "[[Wright-Fisher Model]]"
  - "[[Moran Model]]"
  - "[[Fixation Probability]]"
  - "[[Random Walk]]"
  - "[[Stationary Distribution]]"
  - "[[Diffusion Approximation]]"
  - "[[Coalescent Theory]]"
  - "[[Neutral Theory of Molecular Evolution]]"
projects:
  - "[[07-evolution-simulator]]"
  - "[[bio-simulation]]"
sources:
  - "[[Introduction to Probability (Grinstead)]]"
  - "[[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]]"
  - "[[Principles of Population Genetics (Hartl)]]"
  - "[[Kimura 1968 - Evolutionary Rate at the Molecular Level]]"
---

# Absorbing Markov Chain

> [!abstract]
> An absorbing Markov chain has states it can never leave, such as "allele lost" and "allele fixed"; one matrix inverse gives the probability of ending in each of them and the expected time before the chain gets stuck.

## Definition

A state $i$ of a [[Markov Chain]] is **absorbing** if $P_{ii} = 1$. A chain is **absorbing** if it has at least one absorbing state and every state can reach an absorbing state; the other states are **transient**. Ordering transient states first, the [[Transition Matrix]] takes the **canonical form**

$$P = \begin{pmatrix} Q & R \\ 0 & I \end{pmatrix},$$

where $Q$ holds transitions among the $t$ transient states and $R$ transitions from transient to absorbing states. The **fundamental matrix** $N = (I - Q)^{-1}$ exists; $N_{ij}$ is the expected number of visits to transient state $j$ starting from $i$, the expected number of steps before absorption is $\tau = N\mathbf{1}$, and the absorption probabilities are $B = NR$, with $B_{ia}$ the probability of being absorbed in $a$ from $i$.[^gs][^6041]

> [!tip] In plain words
> Read the table in four blocks, each row being the state one starts from. The top row of blocks is for the temporary states. The bottom row says that a final state is never left: chance 0 of going back, chance 1 of staying put.

## Why it matters

- **Fate of an allele.** Under drift without mutation, the number of copies of an allele is a Markov chain absorbed at 0 (lost) and $2N$ (fixed) ([[Wright-Fisher Model]], [[Genetic Drift]]). Absorption probabilities are fixation probabilities; times to absorption are how long polymorphism lasts.[^hartl]
- **The neutral theory in one line.** A neutral allele fixes with probability equal to its current frequency, so a new mutation (one copy among $2N$) fixes with probability $1/2N$; this is the step behind Kimura's argument that the neutral substitution rate equals the mutation rate ([[Neutral Theory of Molecular Evolution]], [[Molecular Clock]]).[^kimura][^hartl]
- **Checking simulators.** Exact absorption probabilities and times from a small chain are reference values against which a stochastic simulation is tested ([[07-evolution-simulator]], [[bio-simulation]]).
- **Any "until" question.** Time until a population goes extinct, until a folding protein reaches its native state, until a random walk hits a boundary ([[Random Walk]]): make the target states absorbing and apply the same algebra.

## Core (L2)

### First-step analysis

Condition on the first move. Let $h_i$ be the probability of eventually reaching a target absorbing state from $i$, and $m_i$ the expected number of steps before absorption. Then[^6041]

$$h_i = \sum_j P_{ij}h_j, \qquad m_i = 1 + \sum_j P_{ij}m_j,$$

with boundary values $h = 1$ at the target, $h = 0$ at the other absorbing states, and $m = 0$ at every absorbing state. These are linear equations, one per transient state.

> [!tip] In plain words
> Look one step ahead. The chance of reaching the target from here is the average of the chances from each possible next state, weighted by how likely each move is. For the time, count the step being made, plus the average time left after it.

```mermaid
flowchart LR
    S0(["0 copies: lost (absorbing)"])
    S1(("1 copy, stay 10/16"))
    S2(("2 copies, stay 8/16"))
    S3(("3 copies, stay 10/16"))
    S4(["4 copies: fixed (absorbing)"])
    S1 -- "3/16" --> S0
    S1 -- "3/16" --> S2
    S2 -- "4/16" --> S1
    S2 -- "4/16" --> S3
    S3 -- "3/16" --> S2
    S3 -- "3/16" --> S4
```

*A Moran-type chain on a population of 4 gene copies: at each step one copy is chosen to reproduce and one to die, both uniformly at random, so the count of an allele moves by at most 1. States 0 and 4 have no way out (Exercise 2).*

### Matrix form

Stack the transient equations. For absorption probabilities: $B = QB + R$, so $(I - Q)B = R$ and $B = NR$. For times: $\tau = \mathbf{1} + Q\tau$, so $\tau = N\mathbf{1}$. The meaning of $N$ comes from expanding $N = I + Q + Q^2 + \cdots$: $(Q^n)_{ij}$ is the probability of being in transient state $j$ at step $n$, and summing over $n$ counts expected visits.[^gs] In practice, solve the linear systems instead of forming the inverse.

### Neutral drift: fixation probability equals initial frequency

In the Wright-Fisher model, $X_{t+1} \mid X_t = i \sim \mathrm{Bin}(2N, i/2N)$ ([[Binomial Distribution]]), so $E[X_{t+1} \mid X_t = i] = i$. Try $h_i = i/2N$ in the first-step equation:

$$\sum_j P_{ij}\frac{j}{2N} = \frac{E[X_{t+1} \mid X_t = i]}{2N} = \frac{i}{2N} = h_i,$$

and the boundary values $h_0 = 0$, $h_{2N} = 1$ hold. Since an absorbing chain's first-step equations have a unique solution ($I - Q$ is invertible), **the fixation probability of a neutral allele is its initial frequency**, $p_0 = i/2N$, and a new mutation fixes with probability $1/2N$.[^hartl][^kimura] The same argument works for any model in which the expected count does not change (Moran included); selection breaks it (Exercise 3).

> [!tip] In plain words
> On average, the next generation has as many copies as this one: chance pushes neither up nor down. So the guess $h_i = i/2N$ passes the one-step test. An allele with 3 copies out of 10 ends up fixed with probability 0.3.

## Advanced (L3)

### How long does it take?

Conditioning on fixation is itself a Markov chain: $P(X_{t+1} = j \mid X_t = i, \text{fixation}) = P_{ij}h_j/h_i$, a new transient matrix $Q^*_{ij} = Q_{ij}h_j/h_i$, and $N^* = (I - Q^*)^{-1}$ gives expected times to fixation given fixation. Exact values for Wright-Fisher (code below):

| $2N$ | $E[T]$ from 1 copy | $E[T]$ from $p_0 = 1/2$ | $E[T \mid \text{fixation}]$ from 1 copy |
|---:|---:|---:|---:|
| 20 | 7.2 | 26.2 ($1.31 \times 2N$) | 37.3 ($1.86 \times 2N$) |
| 100 | 10.5 | 136.6 ($1.37 \times 2N$) | 196.7 ($1.97 \times 2N$) |
| 200 | 11.9 | 275.0 ($1.38 \times 2N$) | 396.5 ($1.98 \times 2N$) |

Two very different clocks run here. A new mutation is absorbed, almost always by loss, within about ten generations, with little dependence on $N$. The rare mutation that does fix takes about $2 \times 2N = 4N$ generations to get there, the classical result.[^hartl] Polymorphism started at intermediate frequency lasts a time proportional to $N$.

### Selection makes absorption probabilities nonlinear

With selection, the frequency is shifted before sampling, $E[X_{t+1} \mid X_t] \neq X_t$, and $h_i = i/2N$ no longer solves the equations; the matrix method still applies unchanged. For $2N = 100$ (code below), a single copy of an allele with advantage $s = 0.02$ fixes with probability 0.040, four times the neutral $1/2N$; one with $s = -0.01$ still fixes with probability 0.003, a third of the neutral value. Whether selection or drift dominates depends on the product $Ns$, not on $s$ alone ([[Fixation Probability]], [[Natural Selection]]).

### Cost

The Wright-Fisher chain has $2N - 1$ transient states, so a dense solve costs $O(N^3)$: instant for $2N = 200$, impossible for $N = 10^4$. Large populations are handled with the [[Diffusion Approximation]], which turns the first-step equations into differential equations with closed-form solutions, or by simulation.

## Frontier (M1)

- **The coalescent is an absorbing chain run backward.** Follow the ancestors of $n$ sampled gene copies back in time: with $k$ lineages, a pair coalesces in a generation with probability about $\binom{k}{2}/2N$, so the number of lineages is a pure-death chain absorbed at 1, the most recent common ancestor (MRCA). Its expected absorption time is $\sum_{k=2}^{n} 2N/\binom{k}{2} = 4N\left(1 - \tfrac1n\right)$ generations (Exercise 6), and adding mutations along its branches gives [[Coalescent Theory]] and the [[Watterson Estimator]].
- **Mutation removes absorption.** With recurrent mutation in both directions, 0 and $2N$ are no longer absorbing; the chain becomes irreducible and has a [[Stationary Distribution]] of allele frequencies, the mutation-drift balance that population-genetic inference fits to frequency spectra.
- **From visits to frequency spectra.** Row 1 of $N$ is the expected number of generations a new mutation spends at each count $j$ before absorption. If new neutral mutations arise at a constant rate at distinct sites, each contributes independently, so the expected number of sites segregating at count $j$ at any time is that rate times $N_{1j}$: the fundamental matrix gives the expected site frequency spectrum of a small population exactly, a quantity that large-$N$ theory obtains from the diffusion limit.

## Mathematical representation

- **Canonical form.** Transient set $T$ ($|T| = t$), absorbing set $A$; $P = \begin{pmatrix} Q & R \\ 0 & I \end{pmatrix}$, $Q \in [0, 1]^{t \times t}$, $R \in [0, 1]^{t \times |A|}$.
- **Escape.** From every transient state, absorption is reachable, so $Q^n \to 0$ and $I - Q$ is invertible, with $N = (I - Q)^{-1} = \sum_{n \ge 0}Q^n$.[^gs]
- **Visits, time, absorption.** $N_{ij} = E[\#\{n : X_n = j\} \mid X_0 = i]$; $\tau = N\mathbf{1}$; $B = NR$, and $B\mathbf{1} = \mathbf{1}$ (absorption is certain).[^gs]
- **Uniqueness.** If $(I - Q)h = r$ for a vector $r$, then $h = Nr$: first-step equations have exactly one solution, which is why guessing $h_i = i/2N$ and checking it is a proof.
- **Conditioning on an outcome** ($h$ = probability of absorption in a chosen state): $Q^*_{ij} = Q_{ij}h_j/h_i$ is substochastic with $Q^*$-rows plus the absorption step summing to 1, and $\tau^* = (I - Q^*)^{-1}\mathbf{1}$.

## Computational representation

Exact arithmetic for a tiny population ($2N = 4$), standard library only:

```python
from fractions import Fraction
from math import comb


def wright_fisher(two_n: int):
    """Exact transition matrix of neutral Wright-Fisher on copy counts 0..2N."""
    return [[comb(two_n, j) * Fraction(i, two_n) ** j * Fraction(two_n - i, two_n) ** (two_n - j)
             for j in range(two_n + 1)] for i in range(two_n + 1)]


def inverse(M):
    """Gauss-Jordan inverse with exact fractions."""
    k = len(M)
    A = [row[:] + [Fraction(int(i == j)) for j in range(k)] for i, row in enumerate(M)]
    for c in range(k):
        r = next(r for r in range(c, k) if A[r][c] != 0)
        A[c], A[r] = A[r], A[c]
        A[c] = [x / A[c][c] for x in A[c]]
        for r in range(k):
            if r != c and A[r][c] != 0:
                A[r] = [x - A[r][c] * y for x, y in zip(A[r], A[c])]
    return [row[k:] for row in A]


two_n = 4
P = wright_fisher(two_n)
transient, absorbing = range(1, two_n), [0, two_n]
Q = [[P[i][j] for j in transient] for i in transient]
R = [[P[i][j] for j in absorbing] for i in transient]
N = inverse([[int(i == j) - Q[i][j] for j in range(len(Q))] for i in range(len(Q))])
t = [sum(row) for row in N]                                    # expected generations before absorption
B = [[sum(N[i][k] * R[k][j] for k in range(len(Q))) for j in range(2)] for i in range(len(Q))]
print("row 1 of P:", [str(x) for x in P[1]])
for i, (n_row, ti, b) in enumerate(zip(N, t, B), start=1):
    print(f"start {i}: visits {[str(x) for x in n_row]}  E[T] = {ti} = {float(ti):.3f}  P(lost, fixed) = {[str(x) for x in b]}")
```

```text
row 1 of P: ['81/256', '27/64', '27/128', '3/64', '1/256']
start 1: visits ['316/145', '27/29', '84/145']  E[T] = 107/29 = 3.690  P(lost, fixed) = ['3/4', '1/4']
start 2: visits ['32/29', '68/29', '32/29']  E[T] = 132/29 = 4.552  P(lost, fixed) = ['1/2', '1/2']
start 3: visits ['84/145', '27/29', '316/145']  E[T] = 107/29 = 3.690  P(lost, fixed) = ['1/4', '3/4']
```

Larger populations with NumPy and SciPy, including selection (applied to the frequency before binomial sampling) and the times conditional on fixation:

```python
import numpy as np
from scipy.stats import binom


def wf_numpy(two_n: int, s: float = 0.0):
    p = np.arange(two_n + 1) / two_n
    p_sel = p * (1 + s) / (1 + s * p)                          # selection before sampling (s = 0: neutral)
    return binom.pmf(np.arange(two_n + 1)[None, :], two_n, p_sel[:, None])


for two_n in (20, 100, 200):
    P = wf_numpy(two_n)
    Q, R = P[1:-1, 1:-1], P[1:-1, [0, -1]]
    N = np.linalg.inv(np.eye(two_n - 1) - Q)
    t, B = N.sum(axis=1), N @ R
    h = np.arange(1, two_n) / two_n                            # P(fixation) from each transient state
    t_fix = np.linalg.solve(np.eye(two_n - 1) - Q * h[None, :] / h[:, None], np.ones(two_n - 1))
    print(f"2N={two_n:4d}  P(fix | 1 copy)={B[0, 1]:.4f}  max|B_fix - i/2N|={np.abs(B[:, 1] - h).max():.1e}  "
          f"E[T | 1 copy]={t[0]:6.2f}  E[T | p=1/2]={t[two_n // 2 - 1]:7.2f}  E[T_fix | 1 copy]={t_fix[0]:7.1f}")

for s in (0.0, 0.005, 0.01, 0.02, -0.01):
    P = wf_numpy(100, s)
    B = np.linalg.solve(np.eye(99) - P[1:-1, 1:-1], P[1:-1, [0, -1]])
    print(f"2N=100  s={s:+.3f}  P(fix | 1 copy)={B[0, 1]:.4f}  ratio to neutral={B[0, 1] / 0.01:.2f}")
```

```text
2N=  20  P(fix | 1 copy)=0.0500  max|B_fix - i/2N|=3.1e-15  E[T | 1 copy]=  7.23  E[T | p=1/2]=  26.23  E[T_fix | 1 copy]=   37.3
2N= 100  P(fix | 1 copy)=0.0100  max|B_fix - i/2N|=3.1e-15  E[T | 1 copy]= 10.54  E[T | p=1/2]= 136.60  E[T_fix | 1 copy]=  196.7
2N= 200  P(fix | 1 copy)=0.0050  max|B_fix - i/2N|=8.9e-15  E[T | 1 copy]= 11.94  E[T | p=1/2]= 275.00  E[T_fix | 1 copy]=  396.5
2N=100  s=+0.000  P(fix | 1 copy)=0.0100  ratio to neutral=1.00
2N=100  s=+0.005  P(fix | 1 copy)=0.0157  ratio to neutral=1.57
2N=100  s=+0.010  P(fix | 1 copy)=0.0228  ratio to neutral=2.28
2N=100  s=+0.020  P(fix | 1 copy)=0.0397  ratio to neutral=3.97
2N=100  s=-0.010  P(fix | 1 copy)=0.0031  ratio to neutral=0.31
```

Fixation probabilities match $i/2N$ to rounding error at every starting count. `np.linalg.inv` is used once to read $N$; for absorption probabilities alone, `solve` is cheaper and more accurate.

## Worked example

> [!example] Two diploids, four gene copies
> Wright-Fisher with $2N = 4$, starting from one copy (output above).
> 1. **One-step row.** From 1 copy, $p = 1/4$: $P(0) = (3/4)^4 = 81/256$, and $P(1), P(2), P(3), P(4) = 108, 54, 12, 1$ over 256.
> 2. **Check fixation by first-step analysis.** With $h_j = j/4$: $h_1 = \tfrac{108}{256}\cdot\tfrac14 + \tfrac{54}{256}\cdot\tfrac12 + \tfrac{12}{256}\cdot\tfrac34 + \tfrac{1}{256} = \tfrac{27 + 27 + 9 + 1}{256} = \tfrac{64}{256} = \tfrac14$. ✓ The allele fixes with probability $1/4$, its initial frequency.
> 3. **Read the fundamental matrix.** Row 1 of $N$: $(316/145, 27/29, 84/145) = (2.18, 0.93, 0.58)$. The allele spends on average 2.18 generations at 1 copy (counting the start), 0.93 at 2 copies and 0.58 at 3 before absorption.
> 4. **Time.** $E[T] = 2.18 + 0.93 + 0.58 = 107/29 = 3.69$ generations. Starting from 2 copies it is longer, $132/29 = 4.55$: the middle is farthest from both boundaries.

## Common misconceptions

> [!warning] "A neutral mutation has a 50% chance of spreading, since nothing favours or disfavours it"
> Neutral means the expected frequency does not change, not that both outcomes are equally likely. Starting from one copy among $2N$, fixation has probability $1/2N$: in a population of 500 diploids, 999 new neutral mutations out of 1,000 are lost.

> [!warning] "Absorption takes about $4N$ generations"
> $4N$ is the expected time to fixation **given** fixation, for a new mutation. Unconditionally, a new mutation is absorbed within about ten generations in the table above, because loss is quick and fixation is rare. Always say which expectation is meant.

> [!warning] "The entries of $N$ are probabilities"
> $N_{ij}$ is an expected **number of visits** and can exceed 1 (2.18 in the worked example). Probabilities of the outcomes are the rows of $B = NR$, which sum to 1.

## Exercises

> [!question] Exercise 1 (L2)
> A protein molecule (invented kinetics, one step = 1 ms) is unfolded (U) or in an intermediate (I), and ends either folded (F) or aggregated (X), both absorbing. Rows: U → (U 0.5, I 0.4, F 0, X 0.1); I → (U 0.2, I 0.3, F 0.45, X 0.05). Write $Q$ and $R$, compute $N$, the expected time to absorption from U, and the probability that a molecule starting unfolded folds.

> [!success]- Solution
> $Q = \begin{pmatrix} 0.5 & 0.4 \\ 0.2 & 0.3 \end{pmatrix}$, $R = \begin{pmatrix} 0 & 0.1 \\ 0.45 & 0.05 \end{pmatrix}$ (columns F, X). $I - Q = \begin{pmatrix} 0.5 & -0.4 \\ -0.2 & 0.7 \end{pmatrix}$, determinant $0.35 - 0.08 = 0.27$, so $N = \frac{1}{0.27}\begin{pmatrix} 0.7 & 0.4 \\ 0.2 & 0.5 \end{pmatrix} = \begin{pmatrix} 2.593 & 1.481 \\ 0.741 & 1.852 \end{pmatrix}$. From U: $\tau = 2.593 + 1.481 = 4.07$ ms; $P(F) = 1.481 \times 0.45 = 2/3$, $P(X) = 2.593 \times 0.1 + 1.481 \times 0.05 = 1/3$. From I: $P(F) = 1.852 \times 0.45 = 5/6$.

> [!question] Exercise 2 (L2)
> For the Moran-type chain of the diagram (4 gene copies), verify that $h_i = i/4$ satisfies the first-step equations for fixation, then compute the expected times to absorption $m_1$ and $m_2$.

> [!success]- Solution
> From $i$, up and down have the same probability $u_i$ (3/16, 4/16, 3/16), so $\sum_j P_{ij}h_j = h_i + u_i(h_{i+1} - h_i) + u_i(h_{i-1} - h_i) = h_i$ for $h$ linear in $i$. ✓ Times: $m_i = 1 + u_im_{i-1} + u_im_{i+1} + (1 - 2u_i)m_i$, so $m_i = \frac{1}{2u_i} + \frac{m_{i-1} + m_{i+1}}{2}$. By symmetry $m_1 = m_3$: $m_1 = \tfrac83 + \tfrac{m_2}{2}$ and $m_2 = 2 + m_1$. Hence $m_2 = \tfrac{14}{3} + \tfrac{m_2}{2}$, $m_2 = 28/3 = 9.33$ steps and $m_1 = 22/3 = 7.33$ steps, which the fraction code confirms.

> [!question] Exercise 3 (L2)
> Why does the proof of $h_i = i/2N$ fail when the allele has a selective advantage? Without computing, should its fixation probability from one copy be above or below $1/2N$?

> [!success]- Solution
> The proof needs $E[X_{t+1} \mid X_t = i] = i$. With an advantage, sampling is from a frequency shifted upward, so $E[X_{t+1} \mid X_t = i] > i$ for $0 < i < 2N$, and $i/2N$ no longer satisfies the first-step equations. The count drifts upward on average, so fixation is more likely than $1/2N$: 0.040 versus 0.010 for $s = 0.02$, $2N = 100$ (code above).

> [!question] Exercise 4 (L3, Python)
> Prove that $Q^*_{ij} = Q_{ij}h_j/h_i$, completed by the step to fixation, is a stochastic matrix. Then use it for $2N = 100$ to check the claim that a new neutral mutation that fixes takes about $4N$ generations.

> [!success]- Solution
> Row $i$ of the conditioned chain: $\sum_{j\ \text{transient}}Q_{ij}h_j/h_i + R_{i,\text{fix}}\cdot 1/h_i = \frac{1}{h_i}\sum_jP_{ij}h_j = \frac{h_i}{h_i} = 1$, using first-step analysis and $h = 1$ at fixation, $0$ at loss. The code above gives $E[T \mid \text{fixation}] = 196.7$ generations for $2N = 100$, i.e. $N = 50$ and $4N = 200$: the ratio $1.97 \times 2N$ approaches 2 as $N$ grows (1.86, 1.97, 1.98).

> [!question] Exercise 5 (L3, Python)
> Using `wf_numpy`, find for $2N = 100$ the selection coefficient $s$ at which a new mutation's fixation probability doubles the neutral $1/2N$, and the smallest $s$ (to 0.001) at which it exceeds $5/2N$. What does this say about how small an advantage drift can ignore?

> [!success]- Solution
> ```python
> import numpy as np
> from scipy.stats import binom
>
>
> def wf_numpy(two_n, s=0.0):
>     p = np.arange(two_n + 1) / two_n
>     p_sel = p * (1 + s) / (1 + s * p)
>     return binom.pmf(np.arange(two_n + 1)[None, :], two_n, p_sel[:, None])
>
>
> def fix_one_copy(s, two_n=100):
>     P = wf_numpy(two_n, s)
>     return np.linalg.solve(np.eye(two_n - 1) - P[1:-1, 1:-1], P[1:-1, -1])[0]
>
>
> s_grid = np.arange(0, 0.051, 0.001)
> u = np.array([fix_one_copy(s) for s in s_grid])
> print(round(s_grid[np.argmax(u >= 0.02)], 3), round(s_grid[np.argmax(u > 0.05)], 3))
> ```
> Output: `0.009 0.026`. Doubling needs only $s \approx 0.009$, i.e. $2Ns \approx 0.9$; a fivefold increase needs $s \approx 0.026$. Advantages much smaller than $1/2N = 0.01$ barely change the fate of a new mutation: such alleles behave almost neutrally, while advantages a few times $1/N$ dominate drift ([[Fixation Probability]]).

> [!question] Exercise 6 (M1)
> Model the ancestry of $n$ sampled gene copies as a pure-death chain on the number of lineages $k$, where $k \to k - 1$ with probability $\binom{k}{2}/2N$ per generation. Show that the expected time to absorption at $k = 1$ is $4N(1 - 1/n)$, give it for $n = 10$, and say what fraction comes from the last step $k = 2 \to 1$.

> [!success]- Solution
> The chain stays at $k$ a geometric number of generations with mean $2N/\binom{k}{2} = 4N/(k(k-1))$ ([[Geometric Distribution]]), then moves to $k - 1$. Summing, $\sum_{k=2}^{n}\frac{4N}{k(k-1)} = 4N\sum_{k=2}^{n}\left(\frac{1}{k-1} - \frac1k\right) = 4N\left(1 - \frac1n\right)$ (telescoping). For $n = 10$: $3.6N$ generations (exact sum $18/5 \times N$ in Python). The last step alone has mean $4N/2 = 2N$, more than half: the deep root of a genealogy is dominated by the final two lineages, which is why adding samples barely changes the age of the MRCA ([[Coalescent Theory]]).

## Mastery checklist

- [ ] 1 Recognized: I can identify absorbing and transient states and write a chain in canonical form.
- [ ] 2 Understood: I can derive first-step equations, interpret $N$, $\tau = N\mathbf{1}$ and $B = NR$, and prove that a neutral allele fixes with probability equal to its frequency.
- [ ] 3 Practiced: I can compute absorption probabilities and times by hand for 2-3 transient states and with NumPy for a Wright-Fisher chain, including times conditional on fixation.
- [ ] 4 Applied: I validated the drift simulations of [[07-evolution-simulator]] against exact fixation probabilities and times from the fundamental matrix.
- [ ] 5 Explained: I can explain the two clocks of drift (fast loss, slow fixation), how selection bends the fixation curve, and how the coalescent and mutation-drift balance relate to absorbing chains.

## References

[^gs]: [[Introduction to Probability (Grinstead)]], 2nd ed. (1997), ch. 11 "Markov Chains", section 11.2 "Absorbing Markov Chains" (canonical form, fundamental matrix, absorption probabilities, expected time to absorption).
[^6041]: [[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]], random-processes part: Markov chains (absorption probabilities and expected time to absorption by first-step equations).
[^hartl]: [[Principles of Population Genetics (Hartl)]], 4th ed. (2006), random genetic drift (absorption at loss or fixation, fixation probability equal to the initial frequency, about $4N$ generations for a new neutral mutation to fix).
[^kimura]: [[Kimura 1968 - Evolutionary Rate at the Molecular Level]], *Nature* 217:624-626.
