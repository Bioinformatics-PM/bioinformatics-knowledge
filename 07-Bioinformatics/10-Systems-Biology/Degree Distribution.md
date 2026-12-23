---
aliases:
  - Connectivity Distribution
  - P(k)
  - Degree Sequence
  - In-Degree Distribution
  - Out-Degree Distribution
  - Distribution des degrés
tags:
  - type/concept
  - domain/bioinformatics
  - domain/mathematics
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Biological Network]]"
  - "[[Graph]]"
  - "[[Directed Graph]]"
  - "[[Binomial Distribution]]"
  - "[[Poisson Distribution]]"
related:
  - "[[Network Centrality]]"
  - "[[Random Graph]]"
  - "[[Scale-Free Network]]"
  - "[[Power Law]]"
  - "[[Protein-Protein Interaction Network]]"
  - "[[Gene Regulatory Network]]"
  - "[[Network Motif]]"
projects: []
sources:
  - "[[Networks (Newman)]]"
  - "[[Barabási 2004 - Network Biology]]"
  - "[[Barabási 1999 - Emergence of Scaling in Random Networks]]"
  - "[[Jeong 2001 - Lethality and Centrality in Protein Networks]]"
  - "[[Clauset 2009 - Power-Law Distributions in Empirical Data]]"
  - "[[Broido 2019 - Scale-Free Networks Are Rare]]"
---

# Degree Distribution

> [!abstract]
> The degree distribution $p_k$ is the fraction of nodes that have exactly $k$ links; comparing it with the Poisson distribution of a random graph of the same size shows at a glance whether a biological network has hubs that chance alone would not produce.

## Definition

The **degree** $k_i$ of node $i$ is the number of edges attached to it. The **degree distribution** $p_k$ is the fraction of nodes of degree $k$, equivalently the probability that a node chosen uniformly at random has degree $k$. In a directed network each node has an **in-degree** and an **out-degree**, with one distribution each.[^newman][^barabasi]

## Why it matters

- It is the first summary of any network file: number of isolated nodes, typical degree, largest degrees. Before interpreting a hub, check whether its degree comes from biology or from how the data were collected ([[Biological Network#A static map of a dynamic system]]).
- It defines the **null model**. Whether a network has surprisingly many triangles, motifs or dense modules is judged against random graphs with the same mean degree or the same degree sequence ([[Random Graph]], [[Network Motif]], [[Network Module]]).
- Hubs are where network biology started: degree was the first network measure related to gene essentiality ([[Network Centrality]]).[^jeong]
- The shape of $p_k$ is the subject of the "scale-free" debate, a case study in testing a distributional claim on real data ([[Scale-Free Network]]).[^barabasi1999][^broido]

## Core (L2)

### From degrees to a distribution

List the degree of every node (the **degree sequence**), count how many nodes have each degree $k$, divide by $n$. By the handshake lemma ([[Graph]]) the mean degree is $\langle k \rangle = 2m/n$ for $m$ undirected edges. The **second moment** $\langle k^2 \rangle$ and the variance $\langle k^2 \rangle - \langle k \rangle^2$ measure how unequal the degrees are. In a directed network every arc has one tail and one head, so the mean in-degree and mean out-degree are both $m/n$, but their distributions can differ completely: in a regulatory network, a few regulators can have many targets while every gene has few regulators (Exercise 1).

### How to look at it

For a narrow distribution, a histogram on linear axes is enough. For a heavy-tailed one, most nodes sit at small $k$ and the tail is made of single nodes, so plot the **complementary cumulative distribution** $P(K \ge k)$ on log-log axes: it needs no binning and decreases smoothly.[^newman] The figure shows both views for two simulated networks.

![[degree-distribution-random-vs-preferential.svg]]

### The random-graph baseline

In the **Erdős-Rényi random graph** $G(n, p)$, each of the $\binom{n}{2}$ pairs is linked independently with probability $p$. A node's degree counts successes among $n - 1$ independent trials, so it is $\text{Binomial}(n-1, p)$; for large $n$ with mean degree $c = (n-1)p$ fixed, this becomes **Poisson** with mean $c$ ([[Binomial Distribution]], [[Poisson Distribution]]).[^newman] Two consequences: the variance equals the mean, and the probability of degrees far above the mean decays faster than exponentially, so hubs are practically absent (Exercise 2).

### What biological networks look like

Many cellular networks were reported to have heavy-tailed degree distributions, close to $p_k \propto k^{-\gamma}$ with $\gamma$ mostly between 2 and 3: most molecules have few partners and a few hubs have very many.[^barabasi] For example, the yeast protein interaction network analysed by Jeong and colleagues had 1,870 proteins and 2,240 interactions, a mean degree of $2 \times 2240 / 1870 = 2.40$, yet it contained proteins with more than 15 partners.[^jeong] A Poisson distribution with mean 2.40 makes such degrees essentially impossible (Exercise 2): the comparison with the random graph is what makes hubs meaningful.

## Advanced (L3)

### Growth and preferential attachment

Barabási and Albert proposed that power-law degree distributions arise from two generic mechanisms: networks **grow** by adding nodes, and new nodes attach **preferentially** to nodes that already have many links.[^barabasi1999] A mean-field calculation gives the exponent. Each new node brings $m_0$ edges, so at time $t$ the total degree is about $2 m_0 t$, and node $i$ gains links at rate
$$\frac{dk_i}{dt} = m_0 \frac{k_i}{2 m_0 t} = \frac{k_i}{2t} \quad\Rightarrow\quad k_i(t) = m_0 \sqrt{t / t_i},$$
where $t_i$ is its arrival time. With arrival times uniform on $[0, t]$, $P(k_i < k) = P(t_i > m_0^2 t / k^2) = 1 - m_0^2/k^2$, so $P(K \ge k) = m_0^2 / k^2$ and $p_k \approx 2 m_0^2 / k^3$: $\gamma = 3$. On log-log axes the complementary cumulative then has slope $-(\gamma - 1) = -2$, roughly what the simulated curve in the figure shows. Older nodes become hubs: in this model, degree records age, not biological function.

> [!tip] In plain words
> A node gains links in proportion to those it already has, out of a total that keeps growing. The result grows like a square root: a node that arrived 4 times earlier has twice as many links.

### Heavy tails change the averages

Pick an edge at random and follow it to one end: a node of degree $k$ is reached with probability $k p_k / \langle k \rangle$, so the mean degree of a **neighbour** is $\langle k^2 \rangle / \langle k \rangle \ge \langle k \rangle$ (equality only when all degrees are equal). For $p_k \propto k^{-\gamma}$ with $\gamma \le 3$, $\langle k^2 \rangle$ keeps growing with network size, so the ratio is dominated by the hubs (Exercise 5). Any procedure that samples nodes through their links, such as starting from a set of bait proteins and following interactions, sees hubs more often than their share of nodes.

### Is it really a power law?

A straight-looking tail on log-log axes is not evidence. Estimate the exponent by maximum likelihood above a cutoff $k_{\min}$, test the fit and compare it with alternatives such as the log-normal ([[Power Law#Advanced (L3)]]).[^clauset] Applying this to nearly 1,000 networks, Broido and Clauset found strongly scale-free structure to be rare: for most networks a log-normal fits as well as or better than a power law, although a handful of biological and technological networks appear strongly scale-free.[^broido] Read "scale-free" claims about a biological network as hypotheses to test ([[Scale-Free Network]]).

### Null models that keep the degrees

Because degrees vary so much, comparing a network with $G(n, p)$ mixes two questions. The **configuration model** generates random graphs with exactly the observed degree sequence;[^newman] in practice, degree-preserving edge swaps randomize an observed network while keeping every degree ([[Graph#Degree distributions and null models]]). A property that survives this comparison is not a mere consequence of the degree distribution.

## Mathematical representation

- $n_k$ nodes of degree $k$ among $n$: $p_k = n_k / n$, $\sum_k p_k = 1$.
- Moments: $\langle k \rangle = \sum_k k\, p_k = 2m/n$, $\langle k^2 \rangle = \sum_k k^2 p_k$, $\sigma^2 = \langle k^2 \rangle - \langle k \rangle^2$.
- Complementary cumulative: $P_k = P(K \ge k) = \sum_{j \ge k} p_j$, non-increasing, $P_0 = 1$.
- **Random graph.** $P(K = k) = \binom{n-1}{k} p^k (1-p)^{n-1-k}$. With $(n-1)p = c$ fixed: $\binom{n-1}{k} p^k \to c^k / k!$ and $(1-p)^{n-1-k} \to e^{-c}$, so $P(K = k) \to e^{-c} c^k / k!$.
- **Power law.** $p_k = C k^{-\gamma}$ for $k \ge k_{\min}$ gives $P_k \approx \frac{C}{\gamma - 1} k^{-(\gamma - 1)}$: on log-log axes, slope $-\gamma$ for $p_k$ and $-(\gamma - 1)$ for $P_k$.
- **Neighbour degree.** $q_k = k\, p_k / \langle k \rangle$ is the degree distribution of a random edge endpoint; its mean is $\langle k^2 \rangle / \langle k \rangle = \langle k \rangle + \sigma^2 / \langle k \rangle$.

## Computational representation

Degrees with a `Counter` over the edge list, then the distribution and its moments. Standard library only; the toy network is invented and reused in [[Network Centrality]].

```python
import math
import random
from collections import Counter

# Invented toy interaction network (not real data): two modules joined through E-F-G
TOY_EDGES = [("A", "B"), ("A", "C"), ("A", "D"), ("A", "E"), ("A", "L"), ("B", "C"),
             ("D", "E"), ("E", "F"), ("F", "G"), ("G", "H"), ("G", "I"), ("G", "J"),
             ("G", "K"), ("H", "I"), ("J", "K")]

def degrees(edges):
    """Degree of every node that appears in the edge list."""
    deg = Counter()
    for u, v in edges:
        deg[u] += 1
        deg[v] += 1
    return deg

def degree_distribution(ks):
    """p_k: fraction of nodes with degree k, from a list of degrees."""
    counts = Counter(ks)
    return {k: counts[k] / len(ks) for k in sorted(counts)}

def summary(ks):
    """Mean, variance and second moment <k^2> of a degree list."""
    mean = sum(ks) / len(ks)
    second = sum(k * k for k in ks) / len(ks)
    return round(mean, 3), round(second - mean ** 2, 3), round(second, 3)

toy_deg = degrees(TOY_EDGES)
toy_ks = list(toy_deg.values())
print(dict(sorted(toy_deg.items())))
print({k: round(p, 3) for k, p in degree_distribution(toy_ks).items()})
print("mean, variance, <k^2>:", summary(toy_ks))
```

```text
{'A': 5, 'B': 2, 'C': 2, 'D': 2, 'E': 3, 'F': 2, 'G': 5, 'H': 2, 'I': 2, 'J': 2, 'K': 2, 'L': 1}
{1: 0.083, 2: 0.667, 3: 0.083, 5: 0.167}
mean, variance, <k^2>: (2.5, 1.417, 7.667)
```

Two simulated networks of the same size and mean degree: a $G(n, p)$ random graph and a preferential-attachment graph (each new node links to 2 existing nodes chosen in proportion to degree, by sampling from the list of edge endpoints). These generated the figure above.

```python
def erdos_renyi(n, p, rng):
    """G(n, p): each of the n(n-1)/2 pairs is an edge independently with probability p."""
    return [(i, j) for i in range(n) for j in range(i + 1, n) if rng.random() < p]

def preferential_attachment(n, m0, rng):
    """Growth + preferential attachment: each new node links to m0 distinct existing nodes,
    chosen with probability proportional to degree (sample from the list of edge endpoints)."""
    edges = [(i, j) for i in range(m0 + 1) for j in range(i + 1, m0 + 1)]   # seed clique
    endpoints = [v for e in edges for v in e]
    for new in range(m0 + 1, n):
        targets = set()
        while len(targets) < m0:
            targets.add(rng.choice(endpoints))
        for t in targets:
            edges.append((new, t))
            endpoints += [new, t]
    return edges

def degree_list(edges, n):
    """Degrees of nodes 0..n-1, isolated nodes included (degree 0)."""
    deg = degrees(edges)
    return [deg.get(v, 0) for v in range(n)]

def ccdf(ks, k):
    """P(K >= k): fraction of nodes with degree at least k."""
    return sum(x >= k for x in ks) / len(ks)

rng = random.Random(1)
n = 2000
nets = {"ER": erdos_renyi(n, 4 / (n - 1), rng), "PA": preferential_attachment(n, 2, rng)}
for name, edges in nets.items():
    ks = degree_list(edges, n)
    print(name, "edges", len(edges), "mean, var, <k^2>", summary(ks), "max", max(ks),
          "P(K>=10, 20, 40)", [round(ccdf(ks, k), 4) for k in (10, 20, 40)])

er_ks = degree_list(nets["ER"], n)
lam = sum(er_ks) / n
observed = Counter(er_ks)
print("k  observed  Poisson")
for k in range(0, 11, 2):
    print(k, observed[k], round(n * math.exp(-lam) * lam ** k / math.factorial(k), 1))
```

```text
ER edges 3995 mean, var, <k^2> (3.995, 4.126, 20.086) max 12 P(K>=10, 20, 40) [0.008, 0.0, 0.0]
PA edges 3997 mean, var, <k^2> (3.997, 25.697, 41.673) max 87 P(K>=10, 20, 40) [0.0555, 0.016, 0.0035]
k  observed  Poisson
0 32 36.8
2 330 293.8
4 333 390.7
6 203 207.9
8 63 59.2
10 9 10.5
```

Same mean degree, very different networks: the random graph has variance ≈ mean and no node above degree 12; the preferential-attachment graph has six times the variance, a maximum of 87, and 1.6 % of its nodes above degree 20. The random graph's counts follow the Poisson prediction up to sampling noise. Generating $G(n, p)$ by testing every pair costs $O(n^2)$; this is fine for $n = 2000$ but not for genome-scale simulations.

## Worked example

> [!example] Degree distribution of the invented toy network (15 edges, 12 proteins)
> 1. **Degrees.** A 5, G 5, E 3, L 1, all eight others 2. Sum $= 30 = 2 \times 15$ (handshake).
> 2. **Distribution.** $p_1 = 1/12$, $p_2 = 8/12$, $p_3 = 1/12$, $p_5 = 2/12$.
> 3. **Moments.** $\langle k \rangle = 30/12 = 2.5$; $\langle k^2 \rangle = (1 + 8 \cdot 4 + 9 + 2 \cdot 25)/12 = 92/12 = 7.667$; variance $7.667 - 6.25 = 1.417$.
> 4. **Poisson baseline** with mean 2.5, expected counts among 12 nodes for $k = 0, \dots, 5$: 0.99, 2.46, 3.08, 2.57, 1.60, 0.80, and 1.31 nodes with $k \ge 5$. Observed: 0, 1, 8, 1, 0, 2.
> 5. **Reading.** The toy has more degree-2 nodes than Poisson and two hubs where 1.3 nodes of degree $\ge 5$ are expected. With 12 nodes no test can separate these distributions: the mechanics are the point. Real comparisons need thousands of nodes and the likelihood methods of [[Power Law]].

## Common misconceptions

> [!warning] "A straight line on a log-log histogram proves a power law"
> Many heavy-tailed distributions look roughly straight over a decade or two, and least-squares fits on binned histograms give biased exponents with no test of fit.[^clauset] Use maximum likelihood and compare alternatives; most networks tested this way are not strongly scale-free.[^broido]

> [!warning] "The mean degree describes a typical node"
> In a heavy-tailed network the mean is pulled up by a few hubs: in the simulated preferential-attachment graph, the mean is 4 while about half the nodes (49 %) have degree 2, the minimum (figure). Report the median and the tail as well.

> [!warning] "Having hubs means the network is scale-free"
> "Hub" is relative to a baseline: a node far above what a Poisson distribution allows. A log-normal or a power law with a cutoff also has hubs. Scale-free is a specific claim about the tail's functional form.[^broido]

> [!warning] "The degree distribution determines the network"
> Many different graphs share one degree sequence: degree-preserving swaps change which nodes are linked while keeping every degree. Modules, motifs and paths are not fixed by $p_k$, which is exactly why degree-preserving random graphs make good null models.

## Exercises

> [!question] Exercise 1 (L2)
> An invented regulatory network has arcs TF1 → g1, TF1 → g2, TF1 → g3, TF1 → TF2, TF2 → g3, TF2 → g4, TF3 → g4. Give the in-degree and out-degree distributions and check that both degree sums equal the number of arcs.

> [!success]- Solution
> Nodes: TF1, TF2, TF3, g1, g2, g3, g4 ($n = 7$, $m = 7$). Out-degrees: TF1 4, TF2 2, TF3 1, genes 0, so $p^{\text{out}}_0 = 4/7$, $p^{\text{out}}_1 = p^{\text{out}}_2 = p^{\text{out}}_4 = 1/7$. In-degrees: TF1 0, TF3 0, TF2 1, g1 1, g2 1, g3 2, g4 2, so $p^{\text{in}}_0 = 2/7$, $p^{\text{in}}_1 = 3/7$, $p^{\text{in}}_2 = 2/7$. Sums: $4 + 2 + 1 = 7$ and $1 + 1 + 1 + 2 + 2 = 7$, each arc counted once as a tail and once as a head. Out-degree is concentrated on one regulator; in-degree is spread.

> [!question] Exercise 2 (L2, Python)
> The yeast network of Jeong and colleagues had 1,870 proteins and 2,240 interactions.[^jeong] Compute its mean degree, then the probability that a node has degree at least 16 under a Poisson distribution with that mean, and the expected number of such proteins among 1,870.

> [!success]- Solution
> ```python
> def poisson_tail(lam, k):
>     """P(K >= k) for K ~ Poisson(lam)."""
>     return 1 - sum(math.exp(-lam) * lam ** j / math.factorial(j) for j in range(k))
>
> n_prot, m_int = 1870, 2240
> mean_k = 2 * m_int / n_prot
> print(round(mean_k, 3), f"{poisson_tail(mean_k, 16):.2e}", f"{n_prot * poisson_tail(mean_k, 16):.2e}")
> ```
> ```text
> 2.396 5.96e-09 1.11e-05
> ```
> A random graph of that size would contain a protein with 16 or more partners about once in 90,000 networks; the paper analyses a whole class of such proteins.[^jeong] The hubs are real features of the data (biological or methodological), not chance.

> [!question] Exercise 3 (L2, Python)
> Measure how fast $\text{Binomial}(n-1, c/(n-1))$ approaches $\text{Poisson}(c)$ for $c = 4$: compute the total variation distance $\frac12 \sum_k |P_{\text{bin}}(k) - P_{\text{Pois}}(k)|$ for $n = 10, 100, 1000, 10000$.

> [!success]- Solution
> ```python
> def tv_binomial_poisson(n, c, kmax=60):
>     """Total variation distance between Binomial(n-1, c/(n-1)) and Poisson(c), over k <= kmax
>     (the mass of both beyond kmax = 60 is negligible for c = 4)."""
>     N, p = n - 1, c / (n - 1)
>     total = 0.0
>     for k in range(kmax + 1):
>         binom = math.comb(N, k) * p ** k * (1 - p) ** (N - k) if k <= N else 0.0
>         total += abs(binom - math.exp(-c) * c ** k / math.factorial(k))
>     return total / 2
>
> for size in (10, 100, 1000, 10000):
>     print(size, round(tv_binomial_poisson(size, 4), 5))
> ```
> ```text
> 10 0.14494
> 100 0.01035
> 1000 0.00101
> 10000 0.0001
> ```
> The distance falls roughly as $1/n$: for networks of thousands of nodes, the Poisson form is exact for all practical purposes.

> [!question] Exercise 4 (L3)
> Interaction screens miss edges. Suppose each true edge is detected independently with probability $q$. Show that a node of true degree $k$ has observed degree $\text{Binomial}(k, q)$, and that if true degrees are $\text{Poisson}(\lambda)$, observed degrees are $\text{Poisson}(q\lambda)$. What does incomplete detection do, and not do, to the shape of $p_k$?

> [!success]- Solution
> Each of the $k$ edges is an independent Bernoulli($q$) trial, hence $\text{Binomial}(k, q)$. With $K \sim \text{Poisson}(\lambda)$: $P(K_{\text{obs}} = j) = \sum_{k \ge j} e^{-\lambda} \frac{\lambda^k}{k!} \binom{k}{j} q^j (1-q)^{k-j} = e^{-\lambda} \frac{(q\lambda)^j}{j!} \sum_{i \ge 0} \frac{((1-q)\lambda)^i}{i!} = e^{-q\lambda} \frac{(q\lambda)^j}{j!}$. Uniform random loss rescales the mean but keeps a Poisson network Poisson; it cannot create hubs. It does change a heavy tail's details and, if detection probability depends on the protein (studied more, easier to express), it can distort the shape, which uniform thinning does not model.

> [!question] Exercise 5 (L3, Python)
> For the two simulated networks, compute the mean degree, the mean degree of a random edge endpoint, and $\langle k^2 \rangle / \langle k \rangle$. Explain the result.

> [!success]- Solution
> ```python
> for name, edges in nets.items():
>     ks = degree_list(edges, n)
>     mean, _, second = summary(ks)
>     deg = degrees(edges)
>     neighbour_mean = sum(deg[u] + deg[v] for u, v in edges) / (2 * len(edges))  # random edge endpoint
>     print(name, "<k> =", mean, "| mean neighbour degree =", round(neighbour_mean, 3),
>           "| <k^2>/<k> =", round(second / mean, 3))
> ```
> ```text
> ER <k> = 3.995 | mean neighbour degree = 5.028 | <k^2>/<k> = 5.028
> PA <k> = 3.997 | mean neighbour degree = 10.426 | <k^2>/<k> = 10.426
> ```
> Summing over edge endpoints counts each node $k$ times, so the endpoint mean is $\sum_i k_i^2 / \sum_i k_i = \langle k^2 \rangle / \langle k \rangle$ exactly. For the random graph it is about $\langle k \rangle + 1$ (variance ≈ mean); with preferential attachment, a random neighbour has on average 2.6 times the mean degree.

## Mastery checklist

- [ ] 1 Recognized: I can define degree, in-degree, out-degree and $p_k$.
- [ ] 2 Understood: I can explain why $G(n, p)$ gives a Poisson degree distribution and why that makes hubs meaningful.
- [ ] 3 Practiced: I can compute $p_k$, its moments and the complementary cumulative in Python and compare them with a Poisson baseline and a simulated null.
- [ ] 4 Applied: I plotted the degree distribution of a real interaction network on log-log axes, fitted its tail by maximum likelihood and compared it with a degree-preserving null.
- [ ] 5 Explained: I can teach the preferential-attachment argument, the friendship-paradox bias and why "scale-free" claims need statistical tests.

## References

[^newman]: [[Networks (Newman)]], 2nd ed. (2018): degree and degree distribution, cumulative distributions, the random graph $G(n, p)$ and its Poisson limit, the configuration model.
[^barabasi]: [[Barabási 2004 - Network Biology]], *Nature Reviews Genetics* 5:101-113 (degree distributions of cellular networks, Poisson versus scale-free, hubs, exponents between 2 and 3).
[^barabasi1999]: [[Barabási 1999 - Emergence of Scaling in Random Networks]], *Science* 286:509-512 (growth and preferential attachment).
[^jeong]: [[Jeong 2001 - Lethality and Centrality in Protein Networks]], *Nature* 411:41-42 (yeast network of 1,870 proteins and 2,240 interactions; proteins with more than 15 links).
[^clauset]: [[Clauset 2009 - Power-Law Distributions in Empirical Data]], *SIAM Review* 51(4):661-703 (maximum-likelihood fitting, failure of least-squares fits, comparison with alternatives).
[^broido]: [[Broido 2019 - Scale-Free Networks Are Rare]], *Nature Communications* 10:1017 (nearly 1,000 networks; strongly scale-free structure rare; log-normal often as good or better).
