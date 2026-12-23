---
aliases:
  - Microscopic Reversibility
  - Reversible Markov Chain
  - Time Reversibility
  - Principle of Detailed Balance
  - Bilan détaillé
tags:
  - type/concept
  - domain/physics
  - domain/statistics
  - domain/computer-science
  - domain/chemistry
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Boltzmann Distribution]]"
  - "[[Partition Function]]"
  - "[[Two-State Model]]"
  - "[[Markov Chain]]"
  - "[[Stationary Distribution]]"
  - "[[Gibbs Free Energy]]"
  - "[[Chemical Equilibrium]]"
related:
  - "[[Metropolis-Hastings Algorithm]]"
  - "[[Markov Chain Monte Carlo]]"
  - "[[Monte Carlo Method]]"
  - "[[Continuous-Time Markov Chain]]"
  - "[[Transition Matrix]]"
  - "[[Nonequilibrium Steady State]]"
  - "[[Statistical Ensemble]]"
  - "[[Langevin Equation]]"
  - "[[Free Energy Landscape]]"
  - "[[Nucleotide Substitution Model]]"
  - "[[Allosteric Regulation]]"
  - "[[Ion Channel]]"
  - "[[Reaction Kinetics]]"
projects: []
sources:
  - "[[Understanding Molecular Simulation (Frenkel)]]"
  - "[[Bayesian Data Analysis (Gelman)]]"
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[Molecular Evolution (Yang)]]"
---

# Detailed Balance

> [!abstract]
> At equilibrium every elementary process runs exactly as often as its reverse: as many molecules go from A to B as from B to A, pair by pair. This one condition ties rate constants to free energies, forbids net circulation around any cycle, and is the design rule of every Metropolis Monte Carlo move.

## Definition

A system jumps between states $i$ with rates $k_{ij}$ (continuous time) or transition probabilities $P_{ij}$ (discrete steps). A distribution $\pi$ satisfies **detailed balance** if, for every pair of states,

$$\pi_i\,k_{ij} = \pi_j\,k_{ji} \qquad (\text{or } \pi_i P_{ij} = \pi_j P_{ji}):$$

the probability flux from $i$ to $j$ equals the flux from $j$ to $i$. Detailed balance implies that $\pi$ is stationary; it is stronger than stationarity, which only requires the total flux into each state to equal the total flux out. A Markov chain whose stationary distribution satisfies it is called **reversible**: its statistics are the same run forward or backward in time.[^blitz] For a physical system at thermal equilibrium, $\pi_i \propto e^{-E_i/k_BT}$, so every pair of rates obeys $k_{ij}/k_{ji} = e^{-(E_j - E_i)/k_BT}$; Monte Carlo methods use this condition to build moves that sample the Boltzmann distribution.[^frenkel]

> [!tip] In plain words
> Picture a crowd moving between rooms. The traffic from room $i$ to room $j$ is the share of people in $i$ times how readily each of them leaves for $j$. Detailed balance says traffic is equal both ways, for each pair of rooms separately.

## Why it matters

- **Designing samplers.** A Monte Carlo move is correct if it satisfies detailed balance with respect to the target; the Metropolis acceptance rule is built that way, for molecular simulation and for Bayesian [[Markov Chain Monte Carlo]] alike ([[Metropolis-Hastings Algorithm]]).[^frenkel][^gelman]
- **Checking kinetic models.** A kinetic scheme fitted to binding, gating or folding data must close its thermodynamic cycles: the product of equilibrium constants around any loop equals 1. A fitted model that violates it implies an energy source that does not exist ([[Ion Channel]], [[Allosteric Regulation]]).
- **Phylogenetics.** The standard nucleotide substitution models are reversible, $\pi_i q_{ij} = \pi_j q_{ji}$, which keeps the number of parameters small and makes the likelihood of a tree independent of where its root is placed ([[Nucleotide Substitution Model]]).[^yang]
- **Diagnosing life.** Living cells break detailed balance by consuming ATP; measured net circulation in a set of states is a signature of driving ([[Nonequilibrium Steady State]]).

## Core (L2)

### Balance pair by pair

Imagine many copies of the system, a fraction $\pi_i$ in each state. Per unit time, $\pi_i k_{ij}$ of them jump from $i$ to $j$. **Stationarity** (global balance) asks only that each state keeps its population: $\sum_j \pi_i k_{ij} = \sum_j \pi_j k_{ji}$ for every $i$. **Detailed balance** asks that each pair of opposite flows cancel separately. Individual molecules keep jumping; only the net flows vanish. The difference matters when states form a cycle: a steady state can carry a net current around A → B → C → A (Exercise 4); detailed balance forbids it.

### Rates and free energies

For two states the condition is the [[Two-State Model#Kinetics and detailed balance|two-state kinetic relation]]: $k_{AB}/k_{BA} = \pi_B/\pi_A = e^{-\Delta G/k_BT}$. Thermodynamics fixes the **ratio** of forward and backward rates; it says nothing about their **magnitude**, which a catalyst or a barrier can change by orders of magnitude without moving the equilibrium. When states are macrostates (basins of a [[Free Energy Landscape]]), the energies are replaced by basin free energies.

### Closed cycles

When states form a loop, detailed balance on each edge implies a constraint on the whole loop. For the cycle $1 \to 2 \to 3 \to 1$,

$$\frac{k_{12}k_{23}k_{31}}{k_{21}k_{32}k_{13}} = \frac{\pi_2}{\pi_1}\cdot\frac{\pi_3}{\pi_2}\cdot\frac{\pi_1}{\pi_3} = 1.$$

> [!tip] In plain words
> Multiply the rates around the loop one way and divide by the rates the other way. Each population $\pi$ appears once on top and once below, so all cancel and 1 is left. Once five of the rates are known, the sixth is fixed.

The product of rate constants clockwise equals the product counterclockwise; equivalently, the free energy changes around the loop sum to zero, as they must for a state function. Conversely, if every cycle of a connected network balances, the chain is reversible: define $\pi_j$ by multiplying rate ratios along any path from a reference state; balanced cycles make the result independent of the path. A common biological loop is a receptor that changes conformation and binds a ligand:

```mermaid
graph LR
  C["closed C"] <-->|"K_open"| O["open O"]
  C <-->|"ligand, K_d(C)"| CL["closed + ligand CL"]
  O <-->|"ligand, K_d(O)"| OL["open + ligand OL"]
  CL <-->|"K_open'"| OL
```

Going around the loop, $K_{\text{open}}' = K_{\text{open}} \times K_d(C)/K_d(O)$: a ligand that binds the open state more tightly must favor opening by exactly the same factor (Worked example). Three of the four equilibrium constants are free; the fourth is not.

### Designing a Monte Carlo move

To sample $\pi_i \propto e^{-E_i/k_BT}$, split each step into a **proposal** $i \to j$ with probability $q_{ij}$ and an **acceptance** with probability $A_{ij}$, so $P_{ij} = q_{ij}A_{ij}$ for $j \neq i$. With a symmetric proposal ($q_{ij} = q_{ji}$), detailed balance requires

$$\frac{A_{ij}}{A_{ji}} = \frac{\pi_j}{\pi_i} = e^{-(E_j - E_i)/k_BT},$$

and the **Metropolis rule** $A_{ij} = \min\left(1, e^{-(E_j - E_i)/k_BT}\right)$ satisfies it: downhill moves are always accepted, uphill moves with probability $e^{-\Delta E/k_BT}$.[^frenkel] Check: if $E_j > E_i$, $A_{ij} = e^{-\Delta E/k_BT}$ and $A_{ji} = 1$, ratio $e^{-\Delta E/k_BT}$ as required. Two properties make it practical: only energy **differences** enter, so the partition function is never needed ([[Partition Function]]); and any other rule with the same ratio (such as $A_{ij} = 1/(1 + e^{\Delta E/k_BT})$) is equally correct, only less or more efficient (Exercise 3). The chain must also be able to reach every state (irreducible) for its stationary distribution to be unique ([[Stationary Distribution]]).

> [!tip] In plain words
> Moves must be accepted in the same proportion as the states are probable. If state $j$ is 3 times less probable than state $i$, the move from $i$ to $j$ must be accepted 3 times less often than the move back.

## Advanced (L3)

### The proposal matters: the Hastings correction

If proposals are not symmetric, the acceptance must compensate:

$$A_{ij} = \min\left(1, \frac{\pi_j\,q_{ji}}{\pi_i\,q_{ij}}\right),$$

the Metropolis-Hastings rule.[^gelman] Asymmetry creeps in unnoticed. On a ladder of states, "if the proposed move falls off the end, move to the only neighbour instead" makes $q_{0 \to 1} = 1$ but $q_{1 \to 0} = 1/2$. The resulting chain still satisfies detailed balance, but with respect to the **wrong** distribution: in the Computational representation it samples state 0 with probability 0.27 instead of 0.42. Adding the ratio $q_{ji}/q_{ij}$ restores the target exactly. Detailed balance must be checked against the intended $\pi$, not merely verified to hold.

> [!tip] In plain words
> Compare the return trip with the outward one: the probability of the starting state times the chance of proposing the move. If the ratio is 1 or more, always accept; otherwise accept with that probability, 3 times out of 10 for a ratio of 0.3.

### Sufficient, not necessary

A sampler needs only global balance plus convergence. Sweeping through the sites of a lattice in a fixed order, or alternating different move types, produces chains that are stationary for the target without each step being reversible, and a sampler may break detailed balance on purpose as long as global balance holds. Physical systems at equilibrium are not free in this way: each elementary step obeys $k_{ij}/k_{ji} = e^{-(E_j - E_i)/k_BT}$, so every cycle balances (Core), and a net cycle current requires an energy source.

### Reversible chains have real spectra

If $\pi_iP_{ij} = \pi_jP_{ji}$, the matrix $A = D^{1/2}PD^{-1/2}$ with $D = \operatorname{diag}(\pi)$ is symmetric ($A_{ij} = \sqrt{\pi_i/\pi_j}\,P_{ij} = A_{ji}$). $P$ therefore has real eigenvalues and orthogonal modes: relaxation to equilibrium is a sum of decaying exponentials, without oscillation, and the slowest rate (the spectral gap) sets the mixing time of a sampler. Non-reversible chains can have complex eigenvalues and relax while circulating, like the three-state cycle of Exercise 4.

### Reversible substitution models

In a continuous-time substitution model with rate matrix $Q$ ([[Continuous-Time Markov Chain]]), reversibility means $\pi_iq_{ij} = \pi_jq_{ji}$. Writing $q_{ij} = s_{ij}\pi_j$ with symmetric exchangeabilities $s_{ij} = s_{ji}$ gives exactly this, and it is the structure of the general time-reversible (GTR) family and its special cases.[^yang] Exercise 5 checks it numerically.

### Continuous space: zero current

For overdamped Langevin dynamics, detailed balance becomes the vanishing of the probability current, $J = -D(P' + PU'/k_BT) = 0$, which holds exactly for the Boltzmann distribution ([[Langevin Equation#Langevin dynamics samples the Boltzmann distribution]]). A force that is not the gradient of a potential, like a constant torque around a ring, leaves a nonzero current: a nonequilibrium steady state.

## Mathematical representation

- **Discrete time**: transition matrix $P$ (rows sum to 1). Global balance: $\pi P = \pi$, i.e. $\sum_i \pi_iP_{ij} = \pi_j$. Detailed balance: $\pi_iP_{ij} = \pi_jP_{ji}$ for all $i, j$.
- **DB implies stationarity**: $\sum_i \pi_iP_{ij} = \sum_i \pi_jP_{ji} = \pi_j\sum_i P_{ji} = \pi_j$.[^blitz]
- **Continuous time**: rate matrix $Q$ with $q_{ij} \geq 0$ ($i \neq j$), $q_{ii} = -\sum_{j\neq i} q_{ij}$; DB: $\pi_iq_{ij} = \pi_jq_{ji}$; then $\pi Q = 0$.
- **Boltzmann target**: $k_{ij}/k_{ji} = e^{-\beta(E_j - E_i)}$, $\beta = 1/k_BT$.
- **Cycle criterion**: for every cycle $i_1 \to i_2 \to \dots \to i_m \to i_1$, $\prod_k k_{i_ki_{k+1}} = \prod_k k_{i_{k+1}i_k}$.
- **Metropolis-Hastings**: $P_{ij} = q_{ij}\min\left(1, \frac{\pi_jq_{ji}}{\pi_iq_{ij}}\right)$ for $j \neq i$, $P_{ii} = 1 - \sum_{j\neq i}P_{ij}$.
- **Net flux**: $J_{ij} = \pi_iP_{ij} - \pi_jP_{ji}$; DB $\iff J_{ij} = 0$ for all pairs.

## Computational representation

A six-state energy ladder (invented energies, in units of $k_BT$) is sampled by Metropolis Monte Carlo with $\pm 1$ proposals. The exact transition matrices of three variants are then built and their stationary distributions computed by power iteration: the correct sampler, the boundary bug described above, and the bug corrected by the Hastings ratio.

```python
import math
import random

E = [0.0, 1.0, 0.5, 2.0, 1.5, 3.0]               # invented energies of 6 states, in units of kT
n = len(E)
Z = sum(math.exp(-e) for e in E)
boltz = [math.exp(-e) / Z for e in E]


def metropolis_run(steps: int, seed: int = 1) -> list[float]:
    """Propose i -> i +/- 1 with probability 1/2 each; a move off the ladder is rejected (stay)."""
    rng = random.Random(seed)
    i, counts = 0, [0] * n
    for _ in range(steps):
        j = i + (1 if rng.random() < 0.5 else -1)
        if 0 <= j < n and rng.random() < min(1.0, math.exp(-(E[j] - E[i]))):
            i = j
        counts[i] += 1
    return [c / steps for c in counts]


freq = metropolis_run(200_000)
print("state      ", "  ".join(f"{i:6d}" for i in range(n)))
print("Boltzmann  ", "  ".join(f"{p:6.4f}" for p in boltz))
print("Metropolis ", "  ".join(f"{p:6.4f}" for p in freq))


def proposal(i: int, boundary_bug: bool) -> dict[int, float]:
    """Proposal probabilities q(i -> j). Correct: off-ladder proposals stay put (q stays symmetric)."""
    if boundary_bug and i in (0, n - 1):
        return {1 if i == 0 else n - 2: 1.0}          # 'move to the only neighbour': asymmetric
    return {j: 0.5 for j in (i - 1, i + 1) if 0 <= j < n}


def transition_matrix(boundary_bug: bool, hastings: bool) -> list[list[float]]:
    P = [[0.0] * n for _ in range(n)]
    for i in range(n):
        for j, q in proposal(i, boundary_bug).items():
            ratio = math.exp(-(E[j] - E[i]))
            if hastings:
                ratio *= proposal(j, boundary_bug)[i] / q    # q(j -> i) / q(i -> j)
            P[i][j] = q * min(1.0, ratio)
        P[i][i] = 1.0 - sum(P[i])
    return P


def stationary(P: list[list[float]], iters: int = 5000) -> list[float]:
    pi = [1.0 / n] * n
    for _ in range(iters):
        pi = [sum(pi[i] * P[i][j] for i in range(n)) for j in range(n)]
    return pi


for label, bug, hast in (("symmetric proposal", False, False),
                         ("boundary bug", True, False),
                         ("bug + Hastings ratio", True, True)):
    P = transition_matrix(bug, hast)
    pi = stationary(P)
    flux_gap = max(abs(pi[i] * P[i][j] - pi[j] * P[j][i]) for i in range(n) for j in range(n))
    tv = 0.5 * sum(abs(a - b) for a, b in zip(pi, boltz))
    print(f"{label:22s} pi = [{', '.join(f'{p:.4f}' for p in pi)}]  "
          f"max |pi_i P_ij - pi_j P_ji| = {flux_gap:.1e}  distance to Boltzmann = {tv:.4f}")
```

```text
state            0       1       2       3       4       5
Boltzmann   0.4197  0.1544  0.2546  0.0568  0.0936  0.0209
Metropolis  0.4249  0.1535  0.2508  0.0569  0.0930  0.0208
symmetric proposal     pi = [0.4197, 0.1544, 0.2546, 0.0568, 0.0936, 0.0209]  max |pi_i P_ij - pi_j P_ji| = 5.6e-17  distance to Boltzmann = 0.0000
boundary bug           pi = [0.2691, 0.1980, 0.3265, 0.0728, 0.1201, 0.0134]  max |pi_i P_ij - pi_j P_ji| = 5.6e-17  distance to Boltzmann = 0.1581
bug + Hastings ratio   pi = [0.4197, 0.1544, 0.2546, 0.0568, 0.0936, 0.0209]  max |pi_i P_ij - pi_j P_ji| = 4.2e-17  distance to Boltzmann = 0.0000
```

The simulated frequencies match the Boltzmann weights to within sampling noise, without the sampler ever computing $Z$. The boundary bug is instructive: its chain is perfectly reversible (any chain on a line is), yet it samples a distribution 0.16 away from the target in total variation, with state 0 underweighted by a third. Nothing in the trajectory looks wrong; only a comparison with a known answer, or an explicit check of $\pi_iq_{ij}A_{ij} = \pi_jq_{ji}A_{ji}$ for the **target** $\pi$, reveals it.

## Worked example

> [!example] A ligand that favors opening (invented constants)
> A channel opens rarely without ligand: $K_{\text{open}} = [O]/[C] = 0.01$. The ligand binds the closed state with $K_d(C) = 10$ µM and the open state with $K_d(O) = 0.1$ µM.
>
> 1. **Close the cycle.** Going C → O → OL and C → CL → OL must give the same overall equilibrium constant: $K_{\text{open}} \cdot \frac{[L]}{K_d(O)} = \frac{[L]}{K_d(C)} \cdot K_{\text{open}}'$, so $K_{\text{open}}' = K_{\text{open}}\,\frac{K_d(C)}{K_d(O)} = 0.01 \times 100 = 1$.
> 2. **Interpretation.** Binding 100 times more tightly to the open state stabilizes it by $k_BT\ln 100 = 11.9$ kJ/mol at 37 °C, and that free energy necessarily appears as a 100-fold shift of the opening equilibrium of the bound receptor: 1 % open without ligand, 50 % open when saturated.
> 3. **Kinetic check.** Suppose a fit to single-channel data returns rate constants whose cycle product gives $K_{\text{open}}' = 3$ instead of 1. Either the fit is wrong, or the channel consumes energy around the cycle (it is not a passive channel). Fitting with the cycle constraint imposed removes one free parameter and often stabilizes the fit.
> 4. **Link.** This is the logic of the MWC model of [[Allosteric Regulation]] ([[Two-State Model#States within states: the MWC model]]): allosteric effects are bookkeeping on a thermodynamic cycle.

## Common misconceptions

> [!warning] "Stationary means detailed balance"
> A stationary distribution can carry net currents around cycles (Exercise 4). Detailed balance is the stronger, equilibrium condition; living systems are full of stationary states that violate it ([[Nonequilibrium Steady State]]).

> [!warning] "Detailed balance means nothing happens at equilibrium"
> Molecules keep jumping in every direction. Only the net flux between each pair of states is zero.

> [!warning] "Any rule that accepts downhill moves more often samples the Boltzmann distribution"
> The ratio $A_{ij}/A_{ji}$ must equal $\frac{\pi_j\,q_{ji}}{\pi_i\,q_{ij}}$ exactly. Asymmetric proposals, including hidden ones at boundaries or in adaptive step sizes, bias the result unless corrected.

> [!warning] "Thermodynamics fixes the rates"
> It fixes only their ratios. A barrier or an enzyme changes both rates by the same factor; the equilibrium constant is unchanged.

## Exercises

> [!question] Exercise 1 (L2)
> The open state of a channel is 5 kJ/mol higher in free energy than the closed state at 37 °C ($k_BT = 2.58$ kJ/mol). The closing rate is 1000 s⁻¹. What is the opening rate, and the open probability?

> [!success]- Solution
> $k_{CO}/k_{OC} = e^{-5/2.58} = 0.144$, so $k_{CO} = 144$ s⁻¹. $p_O = k_{CO}/(k_{CO} + k_{OC}) = 144/1144 = 0.126$, the same as $1/(1 + e^{5/2.58})$: kinetics and thermodynamics agree because detailed balance links them.

> [!question] Exercise 2 (L2)
> A four-state cycle 1 → 2 → 3 → 4 → 1 has fitted rates (s⁻¹) $k_{12} = 10$, $k_{21} = 1$, $k_{23} = 5$, $k_{32} = 5$, $k_{34} = 2$, $k_{43} = 20$, $k_{41} = 1$. What must $k_{14}$ be for the scheme to be at equilibrium? What would $k_{14} = 0.1$ s⁻¹ imply?

> [!success]- Solution
> Clockwise product $k_{12}k_{23}k_{34}k_{41} = 10 \times 5 \times 2 \times 1 = 100$; counterclockwise $k_{14}k_{43}k_{32}k_{21} = 100\,k_{14}$. Equality requires $k_{14} = 1$ s⁻¹. With $k_{14} = 0.1$, the ratio is 10: the cycle would turn clockwise at steady state, which requires a free energy input of $k_BT\ln 10$ per turn (5.9 kJ/mol at 37 °C), for instance from ATP ([[Nonequilibrium Steady State]]).

> [!question] Exercise 3 (L2)
> Show that the heat-bath (Barker) rule $A_{ij} = 1/(1 + e^{\beta\Delta E})$, $\Delta E = E_j - E_i$, satisfies detailed balance with a symmetric proposal. Compare its acceptance with Metropolis for $\Delta E = +1\,k_BT$ and $-1\,k_BT$.

> [!success]- Solution
> $\frac{A_{ij}}{A_{ji}} = \frac{1 + e^{-\beta\Delta E}}{1 + e^{\beta\Delta E}} = e^{-\beta\Delta E}\,\frac{e^{\beta\Delta E} + 1}{1 + e^{\beta\Delta E}} = e^{-\beta\Delta E}$. Acceptances for $+1\,k_BT$: Metropolis $e^{-1} = 0.37$, Barker $1/(1 + e) = 0.27$; for $-1\,k_BT$: Metropolis 1, Barker 0.73. Both are correct; Metropolis accepts more often and usually mixes faster.

> [!question] Exercise 4 (L3, Python)
> For the transition matrix below, show that the uniform distribution is stationary and compute the net flux on each edge. Is the chain reversible?
> $$P = \begin{pmatrix}0.5 & 0.4 & 0.1\\ 0.1 & 0.5 & 0.4\\ 0.4 & 0.1 & 0.5\end{pmatrix}$$

> [!success]- Solution
> ```python
> P = [[0.5, 0.4, 0.1],
>      [0.1, 0.5, 0.4],
>      [0.4, 0.1, 0.5]]
> pi = [1 / 3] * 3
> print("pi P =", [round(sum(pi[i] * P[i][j] for i in range(3)), 4) for j in range(3)])
> for i, j in ((0, 1), (1, 2), (2, 0)):
>     print(f"flux {i}->{j}: {pi[i] * P[i][j]:.4f}, {j}->{i}: {pi[j] * P[j][i]:.4f}, "
>           f"net {pi[i] * P[i][j] - pi[j] * P[j][i]:+.4f}")
> ```
> ```text
> pi P = [0.3333, 0.3333, 0.3333]
> flux 0->1: 0.1333, 1->0: 0.0333, net +0.1000
> flux 1->2: 0.1333, 2->1: 0.0333, net +0.1000
> flux 2->0: 0.1333, 0->2: 0.0333, net +0.1000
> ```
> The columns sum to 1, so the uniform distribution is stationary, but a net probability current of 0.1 per step circulates 0 → 1 → 2 → 0. The cycle criterion fails ($0.4^3 \neq 0.1^3$): the chain is not reversible. As a physical model, it describes a driven cycle, a motor or a pump, not a system at equilibrium.

> [!question] Exercise 5 (L3, Python)
> Build a GTR-style rate matrix $q_{ij} = s_{ij}\pi_j$ from invented base frequencies and symmetric exchangeabilities, and check reversibility and stationarity.

> [!success]- Solution
> ```python
> bases = "ACGT"
> freq = {"A": 0.3, "C": 0.2, "G": 0.2, "T": 0.3}            # invented equilibrium frequencies
> S = {("A", "C"): 1.0, ("A", "G"): 4.0, ("A", "T"): 0.5,     # invented symmetric exchangeabilities
>      ("C", "G"): 0.8, ("C", "T"): 4.0, ("G", "T"): 1.0}
> s = lambda x, y: S.get((x, y), S.get((y, x)))
> Q = {(x, y): s(x, y) * freq[y] for x in bases for y in bases if x != y}
> for x in bases:
>     Q[(x, x)] = -sum(Q[(x, y)] for y in bases if y != x)
> print("max |pi_i q_ij - pi_j q_ji| =", max(abs(freq[x] * Q[(x, y)] - freq[y] * Q[(y, x)])
>                                        for x in bases for y in bases))
> print("pi Q =", [round(sum(freq[x] * Q[(x, y)] for x in bases), 12) for y in bases])
> ```
> ```text
> max |pi_i q_ij - pi_j q_ji| = 0.0
> pi Q = [-0.0, -0.0, -0.0, -0.0]
> ```
> $\pi_iq_{ij} = \pi_i s_{ij}\pi_j$ is symmetric in $i, j$ by construction, so detailed balance holds and $\pi$ is stationary. The model has 6 exchangeabilities (5 free after fixing the time scale) and 3 free frequencies instead of the 12 rates of a general $Q$.[^yang]

> [!question] Exercise 6 (L3)
> Show that if $P$ is reversible with respect to $\pi > 0$, its eigenvalues are real. Then compute the eigenvalues of the matrix of Exercise 4 and interpret them.

> [!success]- Solution
> $A = D^{1/2}PD^{-1/2}$ is symmetric and similar to $P$, so it has the same, real, eigenvalues. The matrix of Exercise 4 is circulant: its eigenvalues are $0.5 + 0.4\omega + 0.1\omega^2$ for the cube roots of unity $\omega$, that is $1$ and $0.5 - 0.25 \pm 0.15\sqrt{3}\,i = 0.25 \pm 0.26i$. The complex pair means that a perturbation relaxes while rotating around the cycle, impossible for a reversible chain.

## Mastery checklist

- [ ] 1 Recognized: I can state detailed balance, distinguish it from stationarity, and write the Metropolis acceptance rule.
- [ ] 2 Understood: I can explain why thermodynamics fixes rate ratios but not rates, why cycles must balance at equilibrium, and why Metropolis needs no partition function.
- [ ] 3 Practiced: I can build transition matrices, check detailed balance and stationarity numerically, and derive the Hastings correction for an asymmetric proposal.
- [ ] 4 Applied: I checked a real sampler or a fitted kinetic scheme for detailed balance, or used a reversible substitution model knowingly in a phylogenetic analysis.
- [ ] 5 Explained: I can teach the cycle criterion, the spectral consequences of reversibility, when detailed balance is sufficient but not necessary for sampling, and why its violation signals a driven system.

## References

[^frenkel]: [[Understanding Molecular Simulation (Frenkel)]], 2nd ed. (2002), treatment of Monte Carlo simulation: the detailed balance condition and the Metropolis acceptance rule for sampling the canonical distribution.
[^gelman]: [[Bayesian Data Analysis (Gelman)]], treatment of Markov chain simulation: the Metropolis algorithm and the Metropolis-Hastings acceptance ratio for asymmetric jumping distributions.
[^blitz]: [[Introduction to Probability (Blitzstein)]], 2nd ed., treatment of Markov chains: stationary distributions, reversibility, and the proof that reversibility implies stationarity.
[^yang]: [[Molecular Evolution (Yang)]], 2014: Markov chain models of nucleotide substitution (time-reversible models, $\pi_iq_{ij} = \pi_jq_{ji}$, the general time-reversible model, and the independence of the likelihood from the root position under reversibility).
