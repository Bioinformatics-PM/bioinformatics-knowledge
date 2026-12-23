---
aliases:
  - Equilibrium Distribution
  - Invariant Distribution
  - Steady-State Distribution
  - Equilibrium Base Composition
  - Distribution stationnaire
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
  - "[[Transition Matrix]]"
  - "[[Eigenvalues and Eigenvectors]]"
  - "[[System of Linear Equations]]"
related:
  - "[[Diagonalization]]"
  - "[[Detailed Balance]]"
  - "[[Perron-Frobenius Theorem]]"
  - "[[Absorbing Markov Chain]]"
  - "[[Nucleotide Substitution Model]]"
  - "[[Jukes-Cantor Model]]"
  - "[[Continuous-Time Markov Chain]]"
  - "[[Markov Chain Monte Carlo]]"
  - "[[GC Content]]"
  - "[[Law of Large Numbers]]"
projects:
  - "[[08-phylogenetic-engine]]"
  - "[[07-evolution-simulator]]"
  - "[[bio-simulation]]"
sources:
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]]"
  - "[[Harvard Stat 110 - Probability]]"
  - "[[Molecular Evolution (Yang)]]"
  - "[[Felsenstein 1981 - Evolutionary Trees from DNA Sequences]]"
  - "[[An Introduction to Genetic Analysis (Griffiths)]]"
  - "[[Lander 2001 - Initial Sequencing and Analysis of the Human Genome]]"
---

# Stationary Distribution

> [!abstract]
> A stationary distribution is a probability distribution over the states of a Markov chain that one step of the chain leaves unchanged; when the chain can reach every state and does not cycle, it converges to that distribution from any start, which is how a substitution model fixes the equilibrium base composition of a sequence.

## Definition

A **stationary distribution** of a Markov chain with [[Transition Matrix]] $P$ is a row vector $\pi$ with $\pi_i \ge 0$, $\sum_i \pi_i = 1$ and

$$\pi P = \pi, \quad\text{i.e.}\quad \pi_j = \sum_i \pi_i P_{ij} \text{ for every state } j.$$

> [!tip] In plain words
> After one step, the share of each state is the same as before: arrivals make up for departures. The chain itself keeps moving; only the proportions stand still, like a city whose population is steady while people move in and out.

If $X_0 \sim \pi$, then $X_n \sim \pi$ for every $n$. Every chain with finitely many states has at least one stationary distribution. If the chain is **irreducible** (every state can be reached from every other), it is unique; if it is also **aperiodic**, the distribution of $X_n$ converges to $\pi$ whatever the starting state, $\lim_{n\to\infty}(P^n)_{ij} = \pi_j$.[^blitz11][^6041]

## Why it matters

- **Equilibrium base composition.** A nucleotide substitution model is a Markov chain on {A, C, G, T}; its stationary distribution is the base composition that a sequence evolving under the model approaches and then keeps. Models from F81 to GTR take the equilibrium frequencies $\pi_A, \pi_C, \pi_G, \pi_T$ as explicit parameters ([[Nucleotide Substitution Model]]).[^f81][^yang]
- **Root of a phylogeny.** Likelihood calculations on a tree assume that the sequence at the root is drawn from $\pi$, the stationary distribution of the substitution model ([[Maximum Likelihood Phylogenetics]], [[08-phylogenetic-engine]]).[^yang]
- **Background models.** The long-run base or dinucleotide frequencies of a genome are the stationary distribution of its sequence model; they serve as the null model for motifs and scores ([[GC Content]], [[Higher-Order Markov Chain]]).
- **Sampling.** [[Markov Chain Monte Carlo]] reverses the question: it builds a chain whose stationary distribution is a posterior, then reads samples from the long run.[^blitz12]

## Core (L2)

### Solving the balance equations

$\pi P = \pi$ is a linear system: $k$ equations ("probability flowing into $j$ equals $\pi_j$"), one of which is redundant because the rows of $P$ sum to 1. Replace it by $\sum_i \pi_i = 1$ and solve ([[System of Linear Equations]]). Equivalently, $\pi$ is a left eigenvector of $P$ for the eigenvalue 1 ([[Eigenvalues and Eigenvectors]], which also covers the two-state formula and the eigenvector method; this note solves the linear system).

**Equilibrium GC content.** Group the bases into weak (A, T) and strong (G, C). Suppose each step a weak base becomes strong with probability $u$ and a strong base becomes weak with probability $v$. The GC fraction $g_n$ obeys $g_{n+1} = g_n(1 - v) + (1 - g_n)u$, whose fixed point is

$$g^* = \frac{u}{u + v}.$$

> [!tip] In plain words
> At balance, as many bases turn from weak to strong as the other way round. The strong share is then $u$ compared with $u + v$. With $u = 0.001$ and $v = 0.003$, it is 0.25: one base in four is G or C.

Mutational pressure alone sets the long-run GC content: a bias toward A/T ($v > u$) drives any sequence below 50% GC, whatever its starting composition. The gap $g_n - g^*$ is multiplied by $1 - u - v$ at each step, so a sequence relaxes toward equilibrium geometrically. Real genomes differ widely in GC proportion between species, and along human chromosomes around a mean of about 41%;[^griffiths][^lander] a mutation model predicts one equilibrium, so an observed composition is evidence about the forces acting, not a guarantee that equilibrium has been reached.

![[stationary-distribution-convergence.svg]]

*Left: GC fraction under the invented mutation-biased model of the Computational representation ($u = 0.04$, $v = 0.07$), from three starting compositions; all reach $g^* = 0.364$. Right: a periodic two-state chain never converges; an aperiodic one with the same stationary distribution $(\tfrac12, \tfrac12)$ does, with damped oscillation.*

### When does the chain converge to $\pi$?

Two conditions, each with a failure mode:

| Condition | Meaning | What fails without it |
|---|---|---|
| **Irreducible** | every state reachable from every other | several stationary distributions; the limit depends on the start. Extreme case: an [[Absorbing Markov Chain]] such as drift without mutation, where any mix of "fixed" and "lost" is stationary |
| **Aperiodic** | returns to a state are not confined to multiples of some $d > 1$ | $P^n$ oscillates; $\pi$ exists but is not a limit (right panel) |

For a finite chain, both hold if some power $P^m$ has all entries positive; a self-loop ($P_{ii} > 0$) in an irreducible chain already rules out periodicity.[^blitz11][^6041] Substitution models satisfy this trivially, since every base can change into every other and can stay put. How fast convergence happens is set by the second-largest eigenvalue modulus ([[Diagonalization]]).

> [!tip] Stationary is not static
> At stationarity the **distribution** stops changing, not the chain. Individual sites keep substituting; the flows between bases balance. $\pi$ describes a population of sites or a long stretch of time, not a frozen state.

## Advanced (L3)

- **Long-run averages (ergodic theorem).** For an irreducible chain, the fraction of time spent in state $i$ converges to $\pi_i$, even if the chain is periodic, and the mean time to return to $i$, starting from $i$, is $1/\pi_i$.[^blitz11] This is why the base composition of one long sequence estimates $\pi$, and why the time average of a periodic chain converges although $P^n$ does not (Exercise 5). The convergence is slower when successive states are strongly correlated: the effective number of independent observations is smaller than the length, a recurrent issue in MCMC.
- **Continuous time.** For a rate matrix $Q$ ([[Continuous-Time Markov Chain]]), stationarity reads $\pi Q = 0$, and then $\pi e^{Qt} = \pi$ for all $t$. In F81, $q_{ij} = \mu\pi_j$ for $j \neq i$: the rate of substitution toward a base is proportional to its equilibrium frequency, so $\pi$ is stationary by construction (Exercise 4).[^f81][^yang] HKY and GTR multiply $\pi_j$ by exchangeabilities; their stationary distribution is still $\pi$ because they satisfy [[Detailed Balance]], $\pi_iq_{ij} = \pi_jq_{ji}$.[^yang]
- **Several timescales.** A $4 \times 4$ model has three non-unit eigenvalues, and different features of composition relax at different rates. In the invented model below, GC content relaxes at rate $1 - u - v = 0.89$ per step, while an imbalance between complementary bases on one strand (A versus T, C versus G) decays more slowly, at 0.96 per step. A statement such as "the sequence is at equilibrium" should say which feature has equilibrated.
- **Stationarity as an assumption.** If lineages have different mutational biases, their compositions head toward different equilibria and a single stationary model is wrong for the tree; standard models assume the same $\pi$ on every branch.[^yang] Comparing the base composition of the sequences in an alignment is therefore a routine check before fitting such a model.

## Mathematical representation

- **Definition.** $\pi \in \Delta_k = \{x \in \mathbb{R}^k : x_i \ge 0, \sum x_i = 1\}$ with $\pi P = \pi$, equivalently $P^\top\pi^\top = \pi^\top$.
- **Linear system.** $\pi(P - I) = 0$ with $\pi\mathbf{1} = 1$; the $k$ columns of $P - I$ sum to zero (since $P\mathbf{1} = \mathbf{1}$), so one equation is redundant and is replaced by normalization.
- **Classification.** $i$ and $j$ communicate if $(P^m)_{ij} > 0$ and $(P^n)_{ji} > 0$ for some $m, n$; irreducible means one communicating class. Period $d(i) = \gcd\{n \ge 1 : (P^n)_{ii} > 0\}$; aperiodic means $d(i) = 1$.
- **Convergence theorem** (finite, irreducible, aperiodic): $\pi$ is unique and $\lim_n p^{(0)}P^n = \pi$ for every initial $p^{(0)}$.[^blitz11]
- **Ergodic averages** (finite, irreducible): $\frac1n\sum_{t=0}^{n-1}\mathbb{1}[X_t = i] \to \pi_i$ almost surely, and $E[\text{return time to } i \mid X_0 = i] = 1/\pi_i$.[^blitz11]
- **Two-class reduction.** For the weak/strong chain $\begin{pmatrix} 1 - u & u \\ v & 1 - v \end{pmatrix}$: $\pi = \left(\frac{v}{u + v}, \frac{u}{u + v}\right)$ and the second eigenvalue is $1 - u - v$.

## Computational representation

The invented model: per step, A and T mutate to C or G with total probability $u = 0.04$ (transition 0.03, transversion 0.01), C and G to A or T with $v = 0.07$ (transition 0.06, transversion 0.01), and A↔T and C↔G transversions occur at 0.01. Standard library first, solving the linear system by Gaussian elimination, then checking the ergodic theorem by simulation:

```python
import random

BASES = "ACGT"
# invented one-step mutation matrix, biased toward A/T (rows: from A, C, G, T)
P = [[0.95, 0.01, 0.03, 0.01],
     [0.01, 0.92, 0.01, 0.06],
     [0.06, 0.01, 0.92, 0.01],
     [0.01, 0.03, 0.01, 0.95]]


def stationary(P):
    """Solve pi P = pi, sum(pi) = 1 by Gaussian elimination (standard library)."""
    k = len(P)
    # equations: sum_i pi_i (P_ij - [i == j]) = 0 for j < k-1, and sum_i pi_i = 1
    A = [[P[i][j] - (i == j) for i in range(k)] for j in range(k - 1)] + [[1.0] * k]
    b = [0.0] * (k - 1) + [1.0]
    for c in range(k):                                     # forward elimination, partial pivoting
        r = max(range(c, k), key=lambda r: abs(A[r][c]))
        A[c], A[r], b[c], b[r] = A[r], A[c], b[r], b[c]
        for r in range(c + 1, k):
            f = A[r][c] / A[c][c]
            A[r] = [x - f * y for x, y in zip(A[r], A[c])]
            b[r] -= f * b[c]
    pi = [0.0] * k
    for r in reversed(range(k)):                           # back substitution
        pi[r] = (b[r] - sum(A[r][j] * pi[j] for j in range(r + 1, k))) / A[r][r]
    return pi


pi = stationary(P)
print("pi:", [round(x, 4) for x in pi], " GC* =", round(pi[1] + pi[2], 4))
piP = [sum(pi[i] * P[i][j] for i in range(4)) for j in range(4)]
print("pi P == pi:", all(abs(a - b) < 1e-12 for a, b in zip(piP, pi)))

rng = random.Random(3)
state, counts, last_g, returns = 0, [0] * 4, None, []
for t in range(400_000):
    counts[state] += 1
    if state == 2:
        if last_g is not None:
            returns.append(t - last_g)
        last_g = t
    state = rng.choices(range(4), weights=P[state])[0]
print("time average:", [round(c / 400_000, 4) for c in counts])
print("mean return time to G:", round(sum(returns) / len(returns), 2), " 1/pi_G =", round(1 / pi[2], 2))
```

```text
pi: [0.3182, 0.1818, 0.1818, 0.3182]  GC* = 0.3636
pi P == pi: True
time average: [0.3233, 0.1785, 0.1812, 0.317]
mean return time to G: 5.52  1/pi_G = 5.5
```

$g^* = 4/11 = 0.364$, as the two-class formula predicts with $u = 0.04$, $v = 0.07$. A single trajectory of 400,000 steps reproduces $\pi$ to within 0.005 and the return time $1/\pi_G$. With NumPy, the same system is one least-squares call, and powers of $P$ show the convergence and its rate:

```python
import numpy as np

Pn = np.array(P)
A = np.vstack([Pn.T - np.eye(4), np.ones(4)])          # (P^T - I) pi = 0 and sum(pi) = 1
pi_np = np.linalg.lstsq(A, np.r_[np.zeros(4), 1.0], rcond=None)[0]
print("NumPy pi:", pi_np.round(4))
for n in (5, 20, 50, 100):
    Pk = np.linalg.matrix_power(Pn, n)
    print(n, "max |row - pi| =", f"{np.abs(Pk - pi_np).max():.4f}")
print("eigenvalues:", np.sort(np.linalg.eigvals(Pn).real)[::-1].round(4))
```

```text
NumPy pi: [0.3182 0.1818 0.1818 0.3182]
5 max |row - pi| = 0.4936
20 max |row - pi| = 0.1894
50 max |row - pi| = 0.0473
100 max |row - pi| = 0.0060
eigenvalues: [1.   0.96 0.89 0.89]
```

The worst-case distance from $\pi$ decays like $0.96^n$, the slowest mode; the GC fraction alone decays like $0.89^n$ (left panel of the figure).

## Worked example

> [!example] Equilibrium composition by hand
> Using the invented model above.
> 1. **Symmetry.** Swapping A↔T and C↔G maps the matrix onto itself, so $\pi_A = \pi_T = a$ and $\pi_C = \pi_G = c$, with $2a + 2c = 1$.
> 2. **Two classes.** From A or T, the probability of moving to C or G is $0.01 + 0.03 = 0.04 = u$; from C or G to A or T it is $0.06 + 0.01 = 0.07 = v$. So $2c = g^* = 0.04/0.11 = 4/11$: $c = 2/11 = 0.182$, $a = 7/22 = 0.318$.
> 3. **Check one balance equation**, flow into G: $\pi_A(0.03) + \pi_C(0.01) + \pi_G(0.92) + \pi_T(0.01) = \tfrac{7}{22}(0.04) + \tfrac{4}{22}(0.93) = \tfrac{0.28 + 3.72}{22} = \tfrac{4}{22} = \pi_G$. ✓
> 4. **Relaxation.** A sequence starting at 90% GC has gap $0.9 - 0.364 = 0.536$; after $n$ steps the gap is $0.536 \times 0.89^n$, which falls below 0.01 when $n > \ln(0.01/0.536)/\ln 0.89 = 34.2$, so after 35 steps.

## Common misconceptions

> [!warning] "The stationary distribution is where the chain ends up"
> Only for an irreducible, aperiodic chain. The periodic chain $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ has stationary distribution $(\tfrac12, \tfrac12)$ but $P^n$ alternates between $P$ and $I$ forever; a reducible chain can end up in different places depending on where it starts.

> [!warning] "At equilibrium, sequences stop changing"
> Substitutions continue at full rate; only the composition is stable, because the flow out of each base equals the flow in. Two sequences at equilibrium can be completely diverged while having identical composition.

> [!warning] "Every Markov chain has exactly one stationary distribution"
> A chain without mutation, such as Wright-Fisher drift, has two absorbing states, and every distribution of the form $(\alpha, 0, \dots, 0, 1 - \alpha)$ is stationary ([[Absorbing Markov Chain]]). Irreducibility guarantees uniqueness; two or more closed classes destroy it.

> [!warning] "The base composition of a genome is the equilibrium of its mutation process"
> Only if the sequence has had time to equilibrate under constant forces. A recent change in mutational bias, selection on composition or horizontally acquired segments all create compositions away from the current equilibrium; the observed composition is data, the equilibrium is a model prediction.

## Exercises

> [!question] Exercise 1 (L2)
> Find the stationary distribution of $P = \begin{pmatrix} 0.8 & 0.1 & 0.1 \\ 0.2 & 0.7 & 0.1 \\ 0.1 & 0.2 & 0.7 \end{pmatrix}$ (three chromatin states of a locus per cell cycle, invented) by solving the balance equations.

> [!success]- Solution
> Flow into state 3: $\pi_3 = 0.1\pi_1 + 0.1\pi_2 + 0.7\pi_3$, so $0.3\pi_3 = 0.1(\pi_1 + \pi_2) = 0.1(1 - \pi_3)$, giving $\pi_3 = 1/4$. Flow into state 1: $0.2\pi_1 = 0.2\pi_2 + 0.1\pi_3$, so $\pi_1 = \pi_2 + 1/8$. With $\pi_1 + \pi_2 = 3/4$: $\pi_2 = 5/16$, $\pi_1 = 7/16$. So $\pi = (0.4375, 0.3125, 0.25)$, which `np.linalg.lstsq` confirms.

> [!question] Exercise 2 (L2)
> For each chain, say whether it is irreducible and aperiodic, whether $P^n$ converges, and give its stationary distribution(s): (a) $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$; (b) $\begin{pmatrix} 1 & 0 \\ 0.3 & 0.7 \end{pmatrix}$; (c) $\begin{pmatrix} 0.5 & 0.5 & 0 \\ 0 & 0 & 1 \\ 1 & 0 & 0 \end{pmatrix}$.

> [!success]- Solution
> (a) Irreducible, period 2: no convergence; $\pi = (\tfrac12, \tfrac12)$ is stationary. (b) Reducible: state 1 is absorbing and state 2 leaks into it; $P^n \to \begin{pmatrix} 1 & 0 \\ 1 & 0 \end{pmatrix}$, unique $\pi = (1, 0)$ (uniqueness here because only one class is closed). (c) Irreducible ($1 \to 2 \to 3 \to 1$), and the self-loop at state 1 makes it aperiodic: converges. Balance: $\pi_2 = 0.5\pi_1$, $\pi_3 = \pi_2$, so $\pi = (\tfrac12, \tfrac14, \tfrac14)$.

> [!question] Exercise 3 (L2)
> In the weak/strong model with $u = 0.04$ and $v = 0.07$, a lineage's bias toward A/T doubles ($v = 0.14$). Give the new equilibrium GC and compare the number of steps needed to halve the distance to equilibrium before and after the change.

> [!success]- Solution
> $g^* = 0.04/0.18 = 0.222$ (from 0.364). Halving time: $\ln 2 / (-\ln(1 - u - v))$: before, $0.693/0.1165 = 5.9$ steps; after, $0.693/0.1985 = 3.5$ steps. A stronger bias moves the equilibrium and also makes the approach faster, because $1 - u - v$ is smaller.

> [!question] Exercise 4 (L3)
> In F81, $q_{ij} = \mu\pi_j$ for $j \neq i$ and $q_{ii} = -\mu(1 - \pi_i)$. Prove that $\pi Q = 0$ and that F81 satisfies detailed balance. Write $Q$ for $\mu = 1$, $\pi = (0.3, 0.2, 0.2, 0.3)$.

> [!success]- Solution
> $(\pi Q)_j = \sum_{i \neq j}\pi_i\mu\pi_j - \pi_j\mu(1 - \pi_j) = \mu\pi_j(1 - \pi_j) - \mu\pi_j(1 - \pi_j) = 0$. Detailed balance: $\pi_iq_{ij} = \mu\pi_i\pi_j = \pi_jq_{ji}$, symmetric in $i, j$. Numerically, rows A to T: $(-0.7, 0.2, 0.2, 0.3)$, $(0.3, -0.8, 0.2, 0.3)$, $(0.3, 0.2, -0.8, 0.3)$, $(0.3, 0.2, 0.2, -0.7)$, and `pi @ Q` returns zeros. Every row has the same off-diagonal pattern $\mu\pi$: the target base is drawn from $\pi$ whatever the current base.[^f81]

> [!question] Exercise 5 (L3, Python)
> For the periodic chain $P = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$, compute $P^{100}$, $P^{101}$ and the average $\frac{1}{101}\sum_{t=0}^{100}P^t$. Relate the result to the ergodic theorem.

> [!success]- Solution
> ```python
> import numpy as np
>
> P = np.array([[0, 1], [1, 0]])
> avg = sum(np.linalg.matrix_power(P, t) for t in range(101)) / 101
> print(np.linalg.matrix_power(P, 100).tolist(), np.linalg.matrix_power(P, 101).tolist(), avg.round(3).tolist())
> ```
> Output: `[[1, 0], [0, 1]] [[0, 1], [1, 0]] [[0.505, 0.495], [0.495, 0.505]]`. The powers never settle, but the time average tends to $(\tfrac12, \tfrac12) = \pi$ (51 even and 50 odd terms here). Irreducibility alone gives long-run frequencies; aperiodicity is what upgrades them to a limit of $P^n$.

> [!question] Exercise 6 (L3)
> In the invented model, the mean return time to G is $1/\pi_G = 5.5$ steps, yet a G stays G with probability 0.92 per step. Reconcile these numbers: what is the expected length of an excursion away from G, counted from the step that leaves G?

> [!success]- Solution
> A return happens after 1 step with probability 0.92 (the base stays G). Otherwise the chain leaves, and the return takes some time $R$. So $5.5 = 0.92 \times 1 + 0.08\,E[R]$, giving $E[R] = 4.58/0.08 = 57.3$ steps. Most returns are trivial; the rare excursions are long, because once a site becomes weak it tends to stay weak ($\pi_A + \pi_T = 0.64$). The mean return time averages over both.

## Mastery checklist

- [ ] 1 Recognized: I can state $\pi P = \pi$, say what stationarity means for a population of sites, and name the two conditions for convergence.
- [ ] 2 Understood: I can solve balance equations by hand, derive $g^* = u/(u + v)$, and give a counterexample for each missing condition.
- [ ] 3 Practiced: I can compute $\pi$ by linear algebra and by simulation, check $\pi Q = 0$ for a rate matrix, and estimate the relaxation rate from the eigenvalues.
- [ ] 4 Applied: I computed the equilibrium composition of a fitted substitution model in [[08-phylogenetic-engine]] and compared it with the observed composition of the sequences.
- [ ] 5 Explained: I can explain the difference between stationary, limiting and time-averaged behaviour, the role of $\pi$ at the root of a tree, and why stationarity is an assumption to check.

## References

[^blitz11]: [[Introduction to Probability (Blitzstein)]], 2nd ed., ch. 11 "Markov Chains" (stationary distribution, irreducibility and period, existence and uniqueness, convergence theorem, expected return time $1/\pi_i$, reversibility). See also [[Harvard Stat 110 - Probability]], Markov chains part.
[^blitz12]: [[Introduction to Probability (Blitzstein)]], 2nd ed., ch. 12 "Markov Chain Monte Carlo".
[^6041]: [[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]], random-processes part: Markov chains (steady-state probabilities as the solution of the balance equations, recurrent classes, periodicity).
[^yang]: [[Molecular Evolution (Yang)]], models of sequence evolution (equilibrium base frequencies, F81, HKY and GTR, time reversibility) and likelihood calculation on a tree.
[^f81]: [[Felsenstein 1981 - Evolutionary Trees from DNA Sequences]], *J Mol Evol* 17(6):368-376 (the substitution model with unequal base frequencies, F81).
[^griffiths]: [[An Introduction to Genetic Analysis (Griffiths)]], 7th ed. (2000): the G+C proportion of DNA varies between species.
[^lander]: [[Lander 2001 - Initial Sequencing and Analysis of the Human Genome]], *Nature* 409:860-921, genome landscape (GC content).
