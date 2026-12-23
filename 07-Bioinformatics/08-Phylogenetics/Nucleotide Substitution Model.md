---
aliases:
  - Substitution Model
  - DNA Substitution Model
  - Model of Sequence Evolution
  - Modèle de substitution nucléotidique
tags:
  - type/concept
  - domain/bioinformatics
  - domain/statistics
  - domain/mathematics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Markov Chain]]"
  - "[[Transition Matrix]]"
  - "[[Stationary Distribution]]"
  - "[[Exponential Distribution]]"
  - "[[Point Mutation]]"
  - "[[Evolutionary Distance]]"
related:
  - "[[Continuous-Time Markov Chain]]"
  - "[[Matrix Exponential]]"
  - "[[Detailed Balance]]"
  - "[[Eigenvalues and Eigenvectors]]"
  - "[[Jukes-Cantor Model]]"
  - "[[Kimura Two-Parameter Model]]"
  - "[[General Time-Reversible Model]]"
  - "[[Among-Site Rate Variation]]"
  - "[[Maximum Likelihood Phylogenetics]]"
  - "[[Felsenstein Pruning Algorithm]]"
  - "[[Substitution Model Selection]]"
projects:
  - "[[08-phylogenetic-engine]]"
sources:
  - "[[Molecular Evolution (Yang)]]"
  - "[[Inferring Phylogenies (Felsenstein)]]"
  - "[[Felsenstein 1981 - Evolutionary Trees from DNA Sequences]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[Jukes 1969 - Evolution of Protein Molecules]]"
---

# Nucleotide Substitution Model

> [!abstract]
> A nucleotide substitution model describes how the base at one site changes along a branch as a continuous-time Markov chain: a rate matrix $Q$ gives the instantaneous rates of change, the matrix exponential $e^{Qt}$ turns them into probabilities over a branch of length $t$, and the stationary frequencies $\pi$ are the base composition the process settles into.

## Definition

A **nucleotide substitution model** is a continuous-time Markov chain on the states $\{A, C, G, T\}$ that describes the evolution of one site along a lineage. It is specified by a **rate matrix** $Q = (q_{ij})$, with $q_{ij} \ge 0$ the instantaneous rate of substitution from base $i$ to base $j \ne i$ and rows summing to zero. The probability of observing base $j$ after a time $t$ given base $i$ at the start is the entry $P_{ij}(t)$ of $P(t) = e^{Qt}$, and the **stationary frequencies** $\pi$ satisfy $\pi Q = 0$.[^yang][^fels] Standard models further assume that sites evolve independently under the same process on every branch, that the base composition is at equilibrium ($\pi$), and that the process is time-reversible.[^yang][^fels]

## Why it matters

- **Likelihood and Bayesian phylogenetics.** The likelihood of an alignment on a tree is computed from the $P(t)$ of every branch ([[Maximum Likelihood Phylogenetics]], [[Felsenstein Pruning Algorithm]]); choosing the model is a step of every such analysis ([[Substitution Model Selection]]).[^f81][^yang]
- **Corrected distances.** Inverting the model's prediction of the proportion of differences gives distances that account for multiple hits ([[Evolutionary Distance]], [[Jukes-Cantor Model]], [[Kimura Two-Parameter Model]]).[^yang]
- **Units of branch lengths.** Trees from model-based methods are in expected substitutions per site because of how $Q$ is scaled (below).[^yang]
- **Lab use.** [[08-phylogenetic-engine]] needs $P(t)$ for its likelihood step; the same code serves distances and simulation.

## Core (L2)

### From a step matrix to rates

A discrete [[Transition Matrix]] such as a PAM matrix describes one fixed step of evolution, and its powers give whole numbers of steps. Branch lengths are real numbers, so phylogenetic models work in continuous time: in a short interval $\mathrm{d}t$, base $i$ becomes $j$ with probability $q_{ij}\,\mathrm{d}t$, and stays $i$ with probability $1 + q_{ii}\,\mathrm{d}t$, where $q_{ii} = -\sum_{j \neq i} q_{ij}$.[^yang] Two consequences ([[Continuous-Time Markov Chain]]):[^yang]

- the time spent in base $i$ before the next substitution is exponential with rate $-q_{ii}$ ([[Exponential Distribution]]);
- when it leaves $i$, the site moves to $j$ with probability $q_{ij}/(-q_{ii})$.

Entries of $Q$ are **rates**, not probabilities: they can exceed 1, and the diagonal is negative.

### From rates to probabilities: $P(t) = e^{Qt}$

Over $[t, t + \mathrm{d}t]$, $P(t + \mathrm{d}t) = P(t)(I + Q\,\mathrm{d}t)$, so $P$ satisfies the Kolmogorov forward equation $P'(t) = P(t)\,Q$ with $P(0) = I$. Its solution is the [[Matrix Exponential]]

$$P(t) = e^{Qt} = \sum_{k \ge 0} \frac{(Qt)^k}{k!}.$$

> [!tip] In plain words
> Apply the tiny step $I + Q\,\mathrm{d}t$ over and over, and the result is the exponential of the matrix. The sum starts with $I$, where nothing has changed, adds $Qt$, then further corrections that end up negligible.

Each $P(t)$ is a stochastic matrix, and $P(s + t) = P(s)P(t)$ (Chapman-Kolmogorov): evolving for $s$ then $t$ is evolving for $s + t$.[^yang] For a short branch $P(t) \approx I + Qt$, but this first-order approximation fails for longer ones (Exercise 3).

### Stationary frequencies

The stationary frequencies solve $\pi Q = 0$ with $\sum_i \pi_i = 1$ ([[Stationary Distribution]]); then $\pi P(t) = \pi$ for every $t$, and every row of $P(t)$ tends to $\pi$ as $t \to \infty$. Models usually assume that the root sequence is drawn from $\pi$, so that the base composition is the same everywhere on the tree (**stationarity**).[^yang]

### Time reversibility

A model is **reversible** if $\pi_i q_{ij} = \pi_j q_{ji}$ for all $i, j$ ([[Detailed Balance]]): at equilibrium, the flow from $i$ to $j$ equals the flow back. Every reversible $Q$ can be written $q_{ij} = s_{ij}\pi_j$ with symmetric **exchangeabilities** $s_{ij} = s_{ji}$.[^yang] Reversibility makes the likelihood independent of the root position, which is why most programs infer unrooted trees ([[Tree Rooting]]).[^f81]

### Scaling: branch lengths in substitutions per site

At equilibrium the expected number of substitutions per unit time is $\mu = -\sum_i \pi_i q_{ii}$. Models fix $\mu = 1$ by dividing $Q$ by it; then a branch of length $t$ carries $t$ expected substitutions per site.[^yang] Rate and time enter only through their product $Qt$: doubling all rates and halving the time gives the same $P$, so sequences alone cannot separate them without calibrations ([[Molecular Clock]]).[^yang]

### The standard family

Models differ in the constraints they put on $Q$. Transitions (A ↔ G, C ↔ T) and transversions are the two chemical classes of [[Point Mutation|point mutations]].

![[transitions-transversions.svg]]

```mermaid
graph TD
  JC["JC69: all rates equal, all pi = 1/4 (0 free parameters)"] --> K80["K80: transition/transversion ratio kappa (1)"]
  JC --> F81["F81: unequal base frequencies pi (3)"]
  K80 --> HKY["HKY85: kappa and pi (4)"]
  F81 --> HKY
  HKY --> GTR["GTR: 6 exchangeabilities and pi (5 + 3 = 8)"]
```

*Arrows go from a model to a more general one; counts exclude branch lengths. Each model is the special case of the next with some parameters fixed.*[^yang][^f81][^jc69]

| Model | Rate $q_{ij}$ ($i \neq j$) | Note |
|---|---|---|
| JC69 | $\alpha$ | [[Jukes-Cantor Model]][^jc69] |
| K80 | $\kappa\beta$ (transition) or $\beta$ (transversion) | [[Kimura Two-Parameter Model]] |
| F81 | $\mu\pi_j$ | Felsenstein's 1981 model[^f81] |
| HKY85 | $\kappa\pi_j$ (transition) or $\pi_j$ (transversion), times a scale | used in the code below |
| GTR | $s_{ij}\pi_j$, $s$ symmetric | [[General Time-Reversible Model]] |

## Advanced (L3)

- **Computing $e^{Qt}$.** For a reversible $Q$, the matrix $S = \Pi^{1/2} Q\, \Pi^{-1/2}$ (with $\Pi = \operatorname{diag}(\pi)$) is symmetric, so $Q$ has real eigenvalues $0 = \lambda_1 > \lambda_2 \ge \lambda_3 \ge \lambda_4$ and $P(t) = \Pi^{-1/2} U e^{\Lambda t} U^\top \Pi^{1/2}$. One eigendecomposition per model then gives $P(t)$ for every branch length at the cost of a few multiplications, which is what likelihood software does ([[Eigenvalues and Eigenvectors]], Exercise 6).[^yang] The non-zero eigenvalues set how fast each pattern relaxes toward $\pi$.
- **Beyond one $Q$ for all sites.** Real sites evolve at different rates: models multiply $Q$ by a rate drawn from a discrete gamma distribution and may add invariant sites ([[Among-Site Rate Variation]]).[^yang] Codon and amino acid models use the same machinery with 61 or 20 states ([[Codon Substitution Model]], [[Protein Substitution Model]]).
- **Assumptions that real data break.** Base composition can drift between lineages (non-stationarity), and the process can change across the tree (non-homogeneity); both bias trees built under standard models, and models that relax them exist at the cost of more parameters.[^yang][^fels]
- **Choosing a model.** Richer models fit better but estimate more parameters; likelihood ratio tests, AIC or BIC arbitrate ([[Substitution Model Selection]]).[^yang]

## Mathematical representation

- **States**: $\mathcal{S} = \{A, C, G, T\}$. **Rate matrix** $Q \in \mathbb{R}^{4 \times 4}$: $q_{ij} \ge 0$ for $i \ne j$, $q_{ii} = -\sum_{j \ne i} q_{ij}$, so $Q\mathbf{1} = 0$.
- **Transition probabilities**: $P(t) = e^{Qt}$, $P'(t) = P(t)Q = QP(t)$, $P(0) = I$, $P(s + t) = P(s)P(t)$.
- **Stationarity**: $\pi Q = 0$, $\pi \mathbf{1} = 1$, hence $\pi P(t) = \pi$. **Reversibility**: $\Pi Q = (\Pi Q)^\top$.
- **Scaling**: $\mu = -\sum_i \pi_i q_{ii}$; using $Q/\mu$ makes $t$ the expected number of substitutions per site.
- **Two sequences** $x, y$ of length $L$ separated by a path of length $t$, under a reversible stationary model with independent sites:
$$L(t) = \prod_{k=1}^{L} \pi_{x_k} P_{x_k y_k}(t).$$
  > [!tip] In plain words
  > At each site, take the chance of the first base times the chance that it becomes the second after a time $t$; then multiply over all the sites (Π). The $t$ that makes this product largest fits the two sequences best.

## Computational representation

An HKY-type model with invented parameters ($\pi = (0.3, 0.2, 0.2, 0.3)$ for A, C, G, T; $\kappa = 4$): build $Q$, scale it, compute $P(t)$ by hand (scaling and squaring of a Taylor series) and with `scipy.linalg.expm`, and check the properties above.

```python
import numpy as np
from scipy.linalg import expm

BASES = "ACGT"
PI = np.array([0.30, 0.20, 0.20, 0.30])           # invented stationary frequencies
KAPPA = 4.0                                        # invented transition/transversion rate ratio
TRANSITIONS = {("A", "G"), ("G", "A"), ("C", "T"), ("T", "C")}

def hky_rate_matrix(pi: np.ndarray, kappa: float) -> np.ndarray:
    """HKY-type Q: q_ij = kappa*pi_j (transition) or pi_j (transversion), scaled to 1 substitution per unit time."""
    Q = np.zeros((4, 4))
    for i, a in enumerate(BASES):
        for j, b in enumerate(BASES):
            if i != j:
                Q[i, j] = (kappa if (a, b) in TRANSITIONS else 1.0) * pi[j]
    np.fill_diagonal(Q, -Q.sum(axis=1))           # rows sum to 0
    return Q / -(pi @ np.diag(Q))                  # mean rate -sum_i pi_i q_ii = 1

def expm_taylor(A: np.ndarray, terms: int = 20) -> np.ndarray:
    """e^A by scaling and squaring: e^A = (e^(A/2^s))^(2^s), with a Taylor series for the small matrix."""
    s = max(0, int(np.ceil(np.log2(max(np.abs(A).sum(axis=1).max(), 1e-12)))) + 1)
    B, term, result = A / 2 ** s, np.eye(len(A)), np.eye(len(A))
    for k in range(1, terms):
        term = term @ B / k
        result = result + term
    for _ in range(s):
        result = result @ result
    return result

Q = hky_rate_matrix(PI, KAPPA)
np.set_printoptions(precision=4, suppress=True)
print(Q)
print("rows sum to 0:", np.allclose(Q.sum(axis=1), 0), " mean rate:", round(float(-(PI @ np.diag(Q))), 6))
for t in (0.1, 1.0, 20.0):
    P = expm(Q * t)
    print(f"t = {t}: max |Taylor - expm| = {np.abs(expm_taylor(Q * t) - P).max():.1e}")
    print(P)
P1 = expm(Q * 1.0)
print("pi P(1) = pi:", np.allclose(PI @ P1, PI),
      " detailed balance:", np.allclose(np.diag(PI) @ Q, (np.diag(PI) @ Q).T),
      " P(0.4)P(0.6) = P(1):", np.allclose(expm(Q * 0.4) @ expm(Q * 0.6), P1))
```

Output:

```text
[[-0.8904  0.137   0.5479  0.2055]
 [ 0.2055 -1.1644  0.137   0.8219]
 [ 0.8219  0.137  -1.1644  0.2055]
 [ 0.2055  0.5479  0.137  -0.8904]]
rows sum to 0: True  mean rate: 1.0
t = 0.1: max |Taylor - expm| = 1.4e-17
[[0.9172 0.0132 0.0497 0.0199]
 [0.0199 0.8923 0.0132 0.0746]
 [0.0746 0.0132 0.8923 0.0199]
 [0.0199 0.0497 0.0132 0.9172]]
t = 1.0: max |Taylor - expm| = 5.6e-16
[[0.5234 0.0992 0.2286 0.1488]
 [0.1488 0.4091 0.0992 0.343 ]
 [0.343  0.0992 0.4091 0.1488]
 [0.1488 0.2286 0.0992 0.5234]]
t = 20.0: max |Taylor - expm| = 3.9e-16
[[0.3 0.2 0.2 0.3]
 [0.3 0.2 0.2 0.3]
 [0.3 0.2 0.2 0.3]
 [0.3 0.2 0.2 0.3]]
pi P(1) = pi: True  detailed balance: True  P(0.4)P(0.6) = P(1): True
```

Recovering $\pi$ from $Q$ alone, by solving $\pi Q = 0$ together with $\sum_i \pi_i = 1$:

```python
A = np.vstack([Q.T, np.ones(4)])
rhs = np.array([0, 0, 0, 0, 1.0])
pi_hat = np.linalg.lstsq(A, rhs, rcond=None)[0]
print("pi from Q:", pi_hat)
```

Output:

```text
pi from Q: [0.3 0.2 0.2 0.3]
```

Simulating the chain itself (exponential waiting times, then a jump chosen in proportion to the rates) along a very long lineage: the time spent in each base approaches $\pi$, and the substitution count per unit time approaches the scaled rate 1.

```python
import random
random.seed(3)

def simulate_lineage(Q: np.ndarray, start: int, total_time: float) -> tuple:
    """Gillespie simulation: exponential waiting time with rate -q_ii, then jump to j with prob q_ij/(-q_ii)."""
    state, t, time_in = start, 0.0, np.zeros(4)
    jumps = 0
    while True:
        rate = -Q[state, state]
        wait = random.expovariate(rate)
        if t + wait > total_time:
            time_in[state] += total_time - t
            return time_in / total_time, jumps
        time_in[state] += wait
        t += wait
        weights = [Q[state, j] if j != state else 0.0 for j in range(4)]
        state = random.choices(range(4), weights=weights)[0]
        jumps += 1

freqs, jumps = simulate_lineage(Q, start=0, total_time=20_000)
print("time fractions:", freqs.round(3), " substitutions per unit time:", round(jumps / 20_000, 3))
```

Output:

```text
time fractions: [0.296 0.203 0.2   0.3  ]  substitutions per unit time: 1.004
```

## Worked example

> [!example] Reading $P(t)$ for the invented HKY-type model
> 1. **Rates.** From A, the rate to G (a transition) is 0.548, against 0.137 and 0.205 to C and T: the ratio $0.548/0.137 = 4 = \kappa$ for targets with equal frequency. The total rate out of A is 0.890 and out of C 1.164: A's transition partner G is rare (0.2), C's partner T is common (0.3). Weighted by $\pi$, $2(0.3 \times 0.890) + 2(0.2 \times 1.164) = 1$: the scaled mean rate.
> 2. **Short branch, $t = 0.1$.** A stays A with probability 0.917; the 0.083 chance of change is below $t = 0.1$, because some of the 0.1 expected substitutions are hidden by multiple hits. The change is mostly to G (0.050).
> 3. **Long branch, $t = 1$.** A stays A with probability only 0.52, and G is the most likely other base (0.23).
> 4. **Saturation, $t = 20$.** Every row equals $\pi = (0.3, 0.2, 0.2, 0.3)$: the starting base is forgotten.
> 5. **One alignment column** with A in one sequence and G in the other, at $t = 0.1$, contributes $\pi_A P_{AG}(0.1) = 0.3 \times 0.0497 = 0.0149$ to the likelihood; an A/A site contributes $0.3 \times 0.917 = 0.275$.

## Common misconceptions

> [!warning] "The entries of $Q$ are probabilities"
> They are rates per unit branch length: $q_{AG} = 0.548$ does not mean a 55 % chance of anything. Probabilities over a branch come only from $P(t) = e^{Qt}$, and $P(t) \neq I + Qt$ except for very short branches (Exercise 3).

> [!warning] "Branch length is time"
> It is the expected number of substitutions per site, the product of rate and time, because $Q$ is scaled to one substitution per unit.[^yang] Converting to time needs a clock and calibrations ([[Molecular Clock]]).

> [!warning] "A transition in the transition matrix is a transition mutation"
> In Markov-chain language, any change of state is a transition; in molecular evolution, a transition is a purine ↔ purine or pyrimidine ↔ pyrimidine change ([[Transition Matrix]]). In HKY, the entries labelled transitions are the A ↔ G and C ↔ T ones.

> [!warning] "The most general model is always the best"
> Every extra parameter must be estimated from finite data. A richer model reduces bias but increases variance; model selection compares fits penalized by parameter count ([[Substitution Model Selection]]).[^yang]

## Exercises

> [!question] Exercise 1 (L2)
> Lump bases into purines (R) and pyrimidines (Y), with rates $a$ from R to Y and $b$ from Y to R. Write $Q$, find $\pi$, and show that $P_{RR}(t) = \pi_R + \pi_Y e^{-(a + b)t}$.

> [!success]- Solution
> $Q = \begin{pmatrix} -a & a \\ b & -b \end{pmatrix}$. From $\pi Q = 0$: $-a\pi_R + b\pi_Y = 0$, so $\pi = \left(\frac{b}{a+b}, \frac{a}{a+b}\right)$. The forward equation gives $P_{RR}' = -aP_{RR} + b(1 - P_{RR}) = b - (a + b)P_{RR}$, a linear ODE with fixed point $b/(a + b) = \pi_R$; with $P_{RR}(0) = 1$, $P_{RR}(t) = \pi_R + (1 - \pi_R)e^{-(a+b)t} = \pi_R + \pi_Y e^{-(a+b)t}$. The rate of approach to equilibrium is $a + b$, the non-zero eigenvalue of $-Q$.

> [!question] Exercise 2 (L2)
> An unscaled model has $\pi = (1/4, 1/4, 1/4, 1/4)$ and $q_{ij} = 0.5$ for all $i \neq j$. What is its mean substitution rate, and what is the scaled matrix? A branch has length 0.2 in the scaled model: how long is it in the unscaled time unit?

> [!success]- Solution
> $q_{ii} = -1.5$, so $\mu = -\sum_i \pi_i q_{ii} = 1.5$. The scaled matrix has $q_{ij} = 1/3$ and $q_{ii} = -1$ (this is JC69). A length of 0.2 substitutions per site corresponds to $0.2/1.5 = 0.133$ unscaled time units: same $P$, different units.

> [!question] Exercise 3 (L2, Python)
> Compute $I + Qt$ for the invented model at $t = 1$ and compare with $e^{Qt}$. Why does the approximation break down?

> [!success]- Solution
> ```python
> naive = np.eye(4) + Q * 1.0
> print(naive.round(3))
> # [[ 0.11   0.137  0.548  0.205]
> #  [ 0.205 -0.164  0.137  0.822]
> #  [ 0.822  0.137 -0.164  0.205]
> #  [ 0.205  0.548  0.137  0.11 ]]
> ```
>
> Two entries are negative: not a probability matrix. $I + Qt$ is the first-order term of the series, valid when $|q_{ii}| t \ll 1$; at $t = 1$ the higher powers (multiple substitutions on the branch) matter, and only $e^{Qt}$ accounts for them.

> [!question] Exercise 4 (L3, Python)
> Show numerically that the rate matrix $2Q$ with time $0.25$ gives the same $P$ as $Q$ with time $0.5$. What can and cannot be estimated from two present-day sequences?

> [!success]- Solution
> ```python
> print(np.allclose(expm((2 * Q) * 0.25), expm(Q * 0.5)))   # True
> ```
>
> $P$ depends on $Qt$ only. From two sequences one can estimate the branch length in substitutions per site and the relative rates inside $Q$ (such as $\kappa$), not the absolute rate or the time separately. Dating needs an external calibration ([[Molecular Clock]]).

> [!question] Exercise 5 (L3)
> Prove that a model satisfying detailed balance $\pi_i q_{ij} = \pi_j q_{ji}$ has $\pi$ as stationary distribution.

> [!success]- Solution
> For each $j$: $(\pi Q)_j = \sum_i \pi_i q_{ij} = \pi_j q_{jj} + \sum_{i \neq j} \pi_j q_{ji} = \pi_j\left(q_{jj} + \sum_{i \neq j} q_{ji}\right) = 0$, since row $j$ of $Q$ sums to zero. The converse is false: a model can have $\pi$ stationary without being reversible (the cyclic model in [[Tree Rooting]], Exercise 5).

> [!question] Exercise 6 (L3, Python)
> Compute $P(t)$ for the invented model through the symmetric matrix $S = \Pi^{1/2} Q \Pi^{-1/2}$ and `numpy.linalg.eigh`, check it against `expm` at $t = 0.7$, and interpret the eigenvalues.

> [!success]- Solution
> ```python
> D_half, D_inv_half = np.diag(np.sqrt(PI)), np.diag(1 / np.sqrt(PI))
> S = D_half @ Q @ D_inv_half
> lam, U = np.linalg.eigh(S)
> print("eigenvalues:", lam.round(4), " symmetric:", np.allclose(S, S.T))
>
> def p_matrix_eigen(t: float) -> np.ndarray:
>     return D_inv_half @ U @ np.diag(np.exp(lam * t)) @ U.T @ D_half
>
> print(np.abs(p_matrix_eigen(0.7) - expm(Q * 0.7)).max() < 1e-12)
> # eigenvalues: [-1.7123 -1.7123 -0.6849  0.    ]  symmetric: True
> # True
> ```
>
> Since $Q = \Pi^{-1/2} S\, \Pi^{1/2}$ and $S = U\Lambda U^\top$, $e^{Qt} = \Pi^{-1/2} U e^{\Lambda t} U^\top \Pi^{1/2}$. The eigenvalue 0 carries the stationary distribution; the others give the relaxation rates. Here $-0.685$ is the slow purine/pyrimidine exchange (only transversions change it) and $-1.712$ (double because $\pi_R = \pi_Y = 0.5$ here) the fast transitions within each class, at rates raised by $\kappa$.

## Mastery checklist

- [ ] 1 Recognized: I can say what $Q$, $P(t)$ and $\pi$ are and name JC69, K80, F81, HKY85 and GTR.
- [ ] 2 Understood: I can explain rates versus probabilities, $P(t) = e^{Qt}$, stationarity, reversibility and why branch lengths are in substitutions per site.
- [ ] 3 Practiced: I can build and scale a rate matrix, compute $P(t)$ by hand and with `expm`, find $\pi$ and simulate the chain.
- [ ] 4 Applied: in [[08-phylogenetic-engine]], I compute the likelihood of two real aligned sequences as a function of $t$ under JC69 and HKY85 and compare the estimates.
- [ ] 5 Explained: I can teach the hierarchy of models, the eigendecomposition used by likelihood software, and which assumptions (stationarity, homogeneity, equal rates across sites) real data violate.

## References

[^yang]: [[Molecular Evolution (Yang)]], models of nucleotide substitution: Markov chain formulation, rate matrix, transition probabilities, stationarity and reversibility, scaling of branch lengths, the JC69 to GTR family, eigendecomposition, rate variation and model selection.
[^fels]: [[Inferring Phylogenies (Felsenstein)]], models of DNA evolution and their assumptions; chapter numbers not verified.
[^f81]: [[Felsenstein 1981 - Evolutionary Trees from DNA Sequences]], *J Mol Evol* 17(6):368-376 (the F81 model, likelihood on a tree and the root-independence of reversible models).
[^jc69]: [[Jukes 1969 - Evolution of Protein Molecules]], in *Mammalian Protein Metabolism*, vol. III, Academic Press, pp. 21-132.
