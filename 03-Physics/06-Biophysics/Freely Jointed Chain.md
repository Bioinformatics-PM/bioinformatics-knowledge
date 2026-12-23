---
aliases:
  - FJC
  - Freely Jointed Chain Model
  - Ideal Chain
  - Random-Walk Polymer
  - Kuhn Chain
  - Chaîne librement articulée
tags:
  - type/concept
  - domain/physics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Diffusion]]"
  - "[[Random Walk]]"
  - "[[Variance]]"
  - "[[Normal Distribution]]"
  - "[[Microstate]]"
  - "[[Boltzmann Entropy]]"
related:
  - "[[Persistence Length]]"
  - "[[Worm-Like Chain]]"
  - "[[Chromatin]]"
  - "[[Hi-C]]"
  - "[[Protein Folding]]"
  - "[[Hooke's Law]]"
  - "[[Central Limit Theorem]]"
  - "[[Equipartition Theorem]]"
  - "[[Boltzmann Distribution]]"
  - "[[Brownian Motion]]"
projects: []
sources:
  - "[[Physical Biology of the Cell (Phillips)]]"
  - "[[Kohn 2004 - Random-Coil Behavior and the Dimensions of Chemically Unfolded Proteins]]"
  - "[[Lieberman-Aiden 2009 - Comprehensive Mapping of Long-Range Interactions Reveals Folding Principles of the Human Genome]]"
  - "[[Bustamante 1994 - Entropic Elasticity of Lambda-Phage DNA]]"
  - "[[Blattner 1997 - The Complete Genome Sequence of Escherichia coli K-12]]"
  - "[[Watson 1953 - Molecular Structure of Nucleic Acids]]"
  - "[[NIST Reference on Constants, Units, and Uncertainty]]"
---

# Freely Jointed Chain

> [!abstract]
> The freely jointed chain models a polymer as N rigid segments pointing in independent random directions: its shape is a frozen random walk, so its end-to-end distance grows only as √N, and pulling its ends apart meets a purely entropic, spring-like force.

## Definition

The **freely jointed chain** (FJC) is the simplest model of a flexible polymer: $N$ rigid segments of length $b$, joined end to end by joints that turn freely, each segment pointing in a direction uniformly distributed and independent of the others. Segments do not interact and may even overlap: it is an **ideal chain**.[^pboc] Its **contour length** is $L = Nb$; its size is summarized by the **end-to-end vector** $\mathbf{R}$, whose mean square is

$$\langle R^2 \rangle = N b^2 .$$

> [!tip] In plain words
> The segments point in random directions, so most of the contour is spent going back and forth. With 100 segments of length 1, the contour is 100, but the typical distance between the two ends is only 10.

A real polymer is mapped onto an equivalent FJC by choosing the segment length, the **Kuhn length** $b$, so that both have the same contour length and the same $\langle R^2 \rangle$.[^pboc]

## Why it matters

- **Chromosome contact maps.** [[Hi-C]] counts how often two loci touch as a function of their genomic distance $s$. The ideal chain predicts a decay as $s^{-3/2}$; the measured decay is closer to $s^{-1}$ at the megabase scale, which tells how chromatin is *not* folded ([[Chromatin]]).[^lieberman] Contact maps are divided by the expected count at each distance before compartments are called ([[Chromatin#Frontier (M1)]]).
- **Unfolded and disordered proteins.** The radius of gyration of a denatured protein, compared with random-coil predictions, tells whether an ensemble is a featureless coil ([[Protein Folding]]).[^kohn]
- **Single-molecule force spectroscopy.** Pulling on DNA or an unfolded protein with [[Optical Tweezers]] first meets entropic elasticity; the FJC and its refinement, the [[Worm-Like Chain]], are the models fitted to force-extension curves.[^bustamante]
- **Polymer simulations.** Coarse-grained models of chromatin and unfolded chains are beads joined by segments; the exact ideal-chain results below are their first correctness check (Computational representation).

## Core (L2)

### The √N law

Write the chain as segment vectors $\mathbf{b}_1, \dots, \mathbf{b}_N$, so $\mathbf{R} = \sum_i \mathbf{b}_i$. Each has length $b$, so $\mathbf{b}_i \cdot \mathbf{b}_i = b^2$; directions are independent and isotropic, so $\langle \mathbf{b}_i \cdot \mathbf{b}_j \rangle = \langle \mathbf{b}_i \rangle \cdot \langle \mathbf{b}_j \rangle = 0$ for $i \ne j$. Then

$$\langle R^2 \rangle = \sum_{i}\sum_{j} \langle \mathbf{b}_i \cdot \mathbf{b}_j \rangle = N b^2 .$$

> [!tip] In plain words
> Every segment is compared with every other. Two different segments point in unrelated directions, so their products average to zero. Only the $N$ products of a segment with itself survive, each worth $b^2$.

This is the algebra of a diffusing molecule ([[Diffusion#Core (L1)]], [[Random Walk]]) with time replaced by the segment index: a polymer conformation is a frozen random-walk trajectory. Consequences:

- $R_\text{rms} = b\sqrt{N}$ while $L = Nb$, so $R_\text{rms}/L = 1/\sqrt{N}$: a chain of $10^4$ segments spans 1 % of its contour.
- The **radius of gyration** (root-mean-square distance of the segments from their centre of mass), the size that scattering and simulations report, is $R_g = R_\text{rms}/\sqrt{6}$ for a long chain (Mathematical representation).

![[freely-jointed-chain-sqrt-n.svg]]

### Why the chain is crumpled: entropy

Each component of $\mathbf{R}$ is a sum of $N$ independent contributions of variance $b^2/3$, so for large $N$ it is Gaussian ([[Central Limit Theorem]], [[Normal Distribution]]):

$$P(\mathbf{R}) = \left(\frac{3}{2\pi N b^2}\right)^{3/2} \exp\!\left(-\frac{3R^2}{2Nb^2}\right).$$

> [!tip] In plain words
> Put one end of the chain at the center. The density for the other end is highest right there and falls off like a bell in every direction. It must be multiplied by a small volume to give a probability.

$P(\mathbf{R})$ is proportional to the number of conformations ([[Microstate|microstates]]) with that end-to-end vector, so the entropy is $S(\mathbf{R}) = k_B \ln P(\mathbf{R}) + \text{const}$ ([[Boltzmann Entropy]]). Straight conformations are a vanishing fraction of all conformations ([[Microstate#Bio: the conformations of a chain]]). The ideal chain has no energy, so its free energy is purely entropic:

$$F(R) = -TS = F_0 + \frac{3 k_B T}{2 N b^2} R^2 \quad\Longrightarrow\quad f = \frac{dF}{dR} = \frac{3 k_B T}{N b^2}\, R .$$

> [!tip] In plain words
> Pulling the ends apart leaves the chain fewer shapes to choose from, and this costs free energy. The cost grows as the square of the distance $R$, and its slope is the force: twice the distance, twice the pull.

Holding the ends apart takes a force proportional to their separation: [[Hooke's Law]] with stiffness $k = 3k_BT/(Nb^2)$, an **entropic spring**. It softens as the chain gets longer and stiffens when heated, because the force comes from the loss of conformations, not from stretched bonds. Check with [[Equipartition Theorem|equipartition]]: $\tfrac{1}{2} k \langle x^2 \rangle = \tfrac{1}{2} k_B T$ gives $\langle x^2 \rangle = Nb^2/3$, the variance of one component.

### The Kuhn length: mapping a real polymer

Real chains have fixed bond angles and bending stiffness, so neighbouring segments are correlated. Correlations die out along the chain, however, so for a long chain $\langle R^2 \rangle$ is still proportional to $L$ (Exercise 4 shows it for fixed bond angles). Defining $b = \langle R^2 \rangle / L$ and $N = L/b$ turns any such chain into an equivalent FJC.[^pboc] For double-stranded DNA the Kuhn length is twice the [[Persistence Length]]: with a persistence length of about 50 nm,[^bustamante] $b \approx 100$ nm, about 300 bp at 0.34 nm per base pair.[^watson] DNA behaves as a freely jointed chain only on scales of hundreds of base pairs and more.

### Bio: unfolded proteins

A chemically denatured protein is a chain of residues. Over 26 of 28 unfolded proteins of 16 to 549 residues, the radius of gyration follows $R_g \propto N^{\nu}$ with $\nu = 0.598 \pm 0.028$, close to the 0.588 predicted for a random coil with excluded volume rather than the ideal 1/2.[^kohn] The power law of the ideal chain survives; its exponent is raised by the fact that residues cannot overlap (Advanced). Across that range of lengths, the difference matters: $(549/16)^{0.598} \approx 8.3$ against $(549/16)^{0.5} \approx 5.9$.

### Bio: chromatin at large scales

Two monomers $s$ segments apart are the ends of an ideal subchain of $s$ segments. The probability that they lie within a capture radius $a \ll b\sqrt{s}$ is the Gaussian density near zero times the capture volume:

$$P_c(s) \approx \frac{4\pi a^3}{3} \left(\frac{3}{2\pi s b^2}\right)^{3/2} \propto s^{-3/2}.$$

> [!tip] In plain words
> The first factor is the volume of the small sphere in which two points count as touching. The second makes contacts rarer as the stretch of chain between the points gets longer: four times longer, eight times rarer.

The first genome-wide Hi-C maps measured an average contact probability decaying as about $s^{-1.08}$ between 0.5 and 7 Mb, close to the slope of about $-1$ of a fractal globule and not the $-3/2$ of an equilibrium globule.[^lieberman] At the megabase scale, chromatin is not an equilibrium ideal coil: contacts fall off more slowly with distance than a random walk allows (Exercise 6).

## Advanced (L3)

### Excluded volume and solvent quality

Real segments cannot overlap, which swells the chain ([[Microstate#Advanced (L3)]] counts the effect exactly on a lattice). A mean-field estimate captures the exponent. A chain of size $R$ pays the entropic term $3k_BT R^2/(2Nb^2)$ and a repulsion of about $k_BT\, v N^2 / R^3$ ($N^2/2$ pairs of segments, each overlapping with probability of order $v/R^3$, where $v$ is the excluded volume of a segment). Minimizing over $R$:

$$\frac{3R}{Nb^2} = \frac{3 v N^2}{R^4} \quad\Longrightarrow\quad R = (v b^2)^{1/5} N^{3/5}.$$

> [!tip] In plain words
> Two tendencies compete: entropy pulls the chain back together, and segments that cannot overlap push it apart. The preferred size is where the two forces balance. It grows faster with $N$ than the square root found for an ideal chain.

The estimate $\nu = 3/5$ is close to the 0.588 of more exact theory.[^kohn] In a poor solvent, attraction between segments collapses the chain into a compact globule of constant density: its volume grows as $N$, so $R \propto N^{1/3}$. The exponent therefore reads the regime: 1/3 (globule), 1/2 (ideal), about 0.59 (swollen coil), 1 (rod).

### Stretching beyond the linear regime

Under a force $f$ along $z$, each segment gains the energy $-fb\cos\theta$, and segments stay independent, so each has the Boltzmann weight $e^{fb\cos\theta/k_BT}$ ([[Boltzmann Distribution]]). Averaging over directions gives the extension

$$\frac{\langle x \rangle}{L} = \langle \cos\theta \rangle = \coth u - \frac{1}{u}, \qquad u = \frac{fb}{k_BT}$$

(the Langevin function). At small force it reduces to $u/3$, the entropic spring above; at large force it saturates at full extension. For DNA the linear regime ends below 0.1 pN (Exercise 5). Bending in DNA is continuous rather than concentrated at free joints, and the model fitted to DNA stretching data is the [[Worm-Like Chain]], which gave a persistence length of about 53 nm in 10 mM Na⁺.[^bustamante]

> [!tip] In plain words
> Heat turns each segment at random, while the force lines them up; $u$ compares the pull with the heat. At $u = 1$ the chain reaches about 31 % of its full length, at $u = 10$ about 90 %.

## Mathematical representation

- **Chain**: segment vectors $\mathbf{b}_i \in \mathbb{R}^3$, $i = 1, \dots, N$, independent and uniform on the sphere of radius $b$; joint positions $\mathbf{r}_k = \sum_{i \le k} \mathbf{b}_i$ ($\mathbf{r}_0 = \mathbf{0}$); $\mathbf{R} = \mathbf{r}_N$; $L = Nb$.
- **Moments**: $\langle \mathbf{R} \rangle = \mathbf{0}$, $\langle R^2 \rangle = Nb^2$; by isotropy $\langle R_x^2 \rangle = Nb^2/3$.
- **Distribution** (large $N$): $R_x, R_y, R_z$ independent, each $\mathcal{N}(0, Nb^2/3)$, giving $P(\mathbf{R})$ above.
- **Radius of gyration** of the $N+1$ joints: $R_g^2 = \frac{1}{(N+1)^2} \sum_{k<l} |\mathbf{r}_k - \mathbf{r}_l|^2$. Since $\langle |\mathbf{r}_k - \mathbf{r}_l|^2 \rangle = |k - l|\, b^2$ and $\sum_{0 \le k < l \le N} (l - k) = N(N+1)(N+2)/6$,
$$\langle R_g^2 \rangle = \frac{N(N+2)}{6(N+1)}\, b^2 \;\longrightarrow\; \frac{Nb^2}{6}.$$
  > [!tip] In plain words
  > $R_g$ is the typical distance between a joint and the center of mass of the chain. For a long chain, its square is one sixth of the mean squared end-to-end distance: 10 between the ends gives an $R_g$ of about 4.1.
- **Free energy and force**: $F(R) = F_0 + 3k_BT R^2/(2Nb^2)$; $f = 3k_BT R/(Nb^2)$.
- **Force-extension**: $\langle x \rangle / L = \coth u - 1/u$, $u = fb/k_BT$.
- **Contact probability**: $P_c(s) \approx \frac{4\pi a^3}{3}\left(\frac{3}{2\pi s b^2}\right)^{3/2}$ for $a \ll b\sqrt{s}$.
- **Kuhn mapping**: $b = \langle R^2 \rangle / L$, $N = L^2/\langle R^2 \rangle$. **Scaling**: $R \propto N^{\nu}$.

## Computational representation

A chain is an array of joint positions. A uniform direction on the sphere is obtained by drawing $z$ uniformly in $[-1, 1]$ and the azimuth uniformly in $[0, 2\pi)$ (equal areas of a sphere project onto equal lengths of its axis).

```python
import math
import random


def unit_vector(rng: random.Random) -> tuple[float, float, float]:
    """Direction uniform on the sphere: z uniform in [-1, 1], azimuth uniform."""
    z = rng.uniform(-1.0, 1.0)
    phi = rng.uniform(0.0, 2.0 * math.pi)
    s = math.sqrt(1.0 - z * z)
    return s * math.cos(phi), s * math.sin(phi), z


def freely_jointed_chain(n: int, b: float, rng: random.Random) -> list[tuple[float, float, float]]:
    """Positions of the n + 1 joints of a chain of n segments of length b."""
    x = y = z = 0.0
    joints = [(x, y, z)]
    for _ in range(n):
        ux, uy, uz = unit_vector(rng)
        x, y, z = x + b * ux, y + b * uy, z + b * uz
        joints.append((x, y, z))
    return joints


def end_to_end_sq(joints) -> float:
    return sum((e - s) ** 2 for s, e in zip(joints[0], joints[-1]))


def gyration_sq(joints) -> float:
    m = len(joints)
    centre = [sum(p[k] for p in joints) / m for k in range(3)]
    return sum((p[k] - centre[k]) ** 2 for p in joints for k in range(3)) / m


rng = random.Random(42)
for n in (10, 100, 1000):
    chains = [freely_jointed_chain(n, 1.0, rng) for _ in range(2000)]
    r2 = sum(map(end_to_end_sq, chains)) / len(chains)
    rg2 = sum(map(gyration_sq, chains)) / len(chains)
    print(f"N = {n:4d}: <R^2>/(N b^2) = {r2 / n:.3f}, "
          f"<Rg^2>/<R^2> = {rg2 / r2:.3f} (exact {(n + 2) / (6 * (n + 1)):.3f})")
```

```text
N =   10: <R^2>/(N b^2) = 1.012, <Rg^2>/<R^2> = 0.181 (exact 0.182)
N =  100: <R^2>/(N b^2) = 1.016, <Rg^2>/<R^2> = 0.168 (exact 0.168)
N = 1000: <R^2>/(N b^2) = 1.001, <Rg^2>/<R^2> = 0.169 (exact 0.167)
```

Deviations of 1 to 2 % are sampling noise from 2000 chains. For contact probabilities, many chains and all pairs at a given separation are needed, which is an array computation (NumPy):

```python
import numpy as np

rng = np.random.default_rng(7)
n_chains, n_seg, a = 4000, 400, 1.0               # capture radius a, in units of b
v = rng.normal(size=(n_chains, n_seg, 3))
v /= np.linalg.norm(v, axis=2, keepdims=True)    # unit bond vectors (b = 1)
pos = np.concatenate([np.zeros((n_chains, 1, 3)), np.cumsum(v, axis=1)], axis=1)
seps = np.array([10, 20, 40, 80, 160])
p = [np.mean(np.linalg.norm(pos[:, s:] - pos[:, :-s], axis=2) < a) for s in seps]
for s, ps in zip(seps, p):
    print(f"s = {s:3d}: P(contact) = {ps:.2e}")
print(f"log-log slope {np.polyfit(np.log(seps), np.log(p), 1)[0]:.2f} (ideal chain: -1.5)")
```

```text
s =  10: P(contact) = 3.71e-02
s =  20: P(contact) = 1.42e-02
s =  40: P(contact) = 5.24e-03
s =  80: P(contact) = 1.94e-03
s = 160: P(contact) = 6.80e-04
log-log slope -1.44 (ideal chain: -1.5)
```

The slope approaches $-3/2$ as $s$ grows, because the approximation needs $a \ll b\sqrt{s}$. Normalizing a normal vector draw (`rng.normal`, then divide by the norm) is the other standard way to get uniform directions.

## Worked example

> [!example] Could the *E. coli* chromosome be a free ideal coil inside the cell?
> 1. **Contour length.** 4,639,221 bp[^blattner] × 0.34 nm per bp[^watson] = $1.58 \times 10^6$ nm = 1.58 mm.
> 2. **Kuhn segments.** With $b \approx 100$ nm (twice the persistence length of about 50 nm[^bustamante]), $N = 1.58 \times 10^6 / 100 \approx 1.58 \times 10^4$.
> 3. **Coil size.** $R_\text{rms} = b\sqrt{N} = 100 \times 126 \approx 12.6$ µm; $R_g = R_\text{rms}/\sqrt{6} \approx 5.1$ µm.
> 4. **Compare with the cell.** *E. coli* is a rod about 2 µm long and 1 µm in diameter.[^pboc1] A free ideal coil would be several times larger than the cell, and excluded volume ($\nu > 1/2$) would make it larger still.
> 5. **Conclusion.** The chromosome must be confined and compacted against the entropy of the coil, which pushes it to spread: a $\sqrt{N}$ estimate that takes four lines already shows that a bacterial chromosome needs organization.

## Common misconceptions

> [!warning] "A polymer is about as big as it is long"
> Length is the contour $L = Nb$; size is $R \approx b\sqrt{N}$. For the *E. coli* chromosome, 1.58 mm of contour gives a coil of about 13 µm. The two differ by the factor $\sqrt{N}$, which is large for any real polymer.

> [!warning] "The Kuhn segment is a monomer"
> It is a statistical length fitted so that $\langle R^2 \rangle = bL$. For flexible synthetic chains it spans a few monomers; for stiff DNA it is about 100 nm, some 300 base pairs. A Kuhn segment is defined by the chain's statistics, not by its chemistry.

> [!warning] "The restoring force of a stretched chain is stored in stretched bonds"
> FJC segments are rigid and the model has no energy at all: the force comes from the loss of conformations, $f = T\,\partial(-S)/\partial R$, and is proportional to $T$. Real polymers add bond stretching only at high force.

> [!warning] "A matching exponent identifies the structure"
> A slope close to $-1$ in a Hi-C decay curve is consistent with a fractal globule, the 2009 interpretation,[^lieberman] but does not prove it: an exponent is one number, and several structures share it. What a mismatch does prove is that the ideal-coil model fails at that scale; polymer models of chromatin are fitted to whole contact maps ([[Hi-C]]).

## Exercises

> [!question] Exercise 1 (L2)
> A polymer is modeled as an FJC of 400 segments with $b = 0.5$ nm (invented numbers). Give its contour length, $R_\text{rms}$ and $R_g$. How many segments would triple $R_\text{rms}$?

> [!success]- Solution
> $L = 400 \times 0.5 = 200$ nm. $R_\text{rms} = 0.5\sqrt{400} = 10$ nm, 5 % of the contour. $R_g = 10/\sqrt{6} \approx 4.1$ nm. Tripling $R_\text{rms}$ needs $\sqrt{N}$ three times larger, so $N = 9 \times 400 = 3600$ segments: size grows nine times more slowly than mass.

> [!question] Exercise 2 (L2)
> Expand $\langle |\mathbf{b}_1 + \mathbf{b}_2 + \mathbf{b}_3|^2 \rangle$ for an FJC and show that it equals $3b^2$. Which assumption kills the cross terms, and what would change if the segments tended to point the same way?

> [!success]- Solution
> $|\mathbf{b}_1 + \mathbf{b}_2 + \mathbf{b}_3|^2 = 3b^2 + 2(\mathbf{b}_1\cdot\mathbf{b}_2 + \mathbf{b}_1\cdot\mathbf{b}_3 + \mathbf{b}_2\cdot\mathbf{b}_3)$. Independence and isotropy give $\langle \mathbf{b}_i \cdot \mathbf{b}_j \rangle = \langle \mathbf{b}_i \rangle \cdot \langle \mathbf{b}_j \rangle = 0$, so the mean is $3b^2$. Positive correlations ($\langle \mathbf{b}_i \cdot \mathbf{b}_j \rangle > 0$, as in a stiff chain) add positive cross terms: the chain is larger than $b\sqrt{N}$, which is what a persistence length measures ([[Persistence Length]]).

> [!question] Exercise 3 (L2)
> Treat a 10 kbp DNA molecule (assumed length) as an FJC with $b = 100$ nm at 25 °C ($k_BT = 4.116$ pN·nm[^nist]). Compute its entropic stiffness, the root-mean-square thermal fluctuation of its end-to-end distance along one axis, and the force needed to hold the ends 100 nm apart along that axis.

> [!success]- Solution
> $L = 10^4 \times 0.34 = 3400$ nm, so $N = 34$ and $Nb^2 = 3.4 \times 10^5$ nm². Stiffness $k = 3k_BT/(Nb^2) = 3 \times 4.116 / 3.4 \times 10^5 = 3.6 \times 10^{-5}$ pN/nm. Fluctuation: $\sqrt{k_BT/k} = \sqrt{Nb^2/3} \approx 337$ nm (equipartition). Force: $k \times 100 = 3.6 \times 10^{-3}$ pN, a few femtonewtons: a free DNA coil is an extremely soft spring at small extension.

> [!question] Exercise 4 (L3)
> In a **freely rotating chain**, consecutive segments make a fixed angle $\theta$ but rotate freely around the previous segment. Show that $\langle \mathbf{b}_i \cdot \mathbf{b}_{i+k} \rangle = b^2 \cos^k\theta$ and that for large $N$, $\langle R^2 \rangle \to Nb^2\, \frac{1 + \cos\theta}{1 - \cos\theta}$. Evaluate for $\cos\theta = 1/3$ (the angle between successive bond directions of a tetrahedral carbon chain, $180° - 109.47°$) and give the Kuhn length.

> [!success]- Solution
> Decompose $\mathbf{b}_{i+k}$ into its component along $\mathbf{b}_{i+k-1}$, of length $b\cos\theta$, and a perpendicular part whose direction is uniform around $\mathbf{b}_{i+k-1}$ and averages to zero. Hence $\langle \mathbf{b}_i \cdot \mathbf{b}_{i+k} \rangle = \cos\theta\, \langle \mathbf{b}_i \cdot \mathbf{b}_{i+k-1} \rangle$, and by induction $b^2 \cos^k\theta$. Summing, with $c = \cos\theta$: $\langle R^2 \rangle = Nb^2 + 2b^2 \sum_{i<j} c^{\,j-i} \approx Nb^2\left(1 + \frac{2c}{1-c}\right) = Nb^2 \frac{1+c}{1-c}$, the end effects being negligible for large $N$. With $c = 1/3$: $\langle R^2 \rangle = 2Nb^2$, still proportional to $N$. Kuhn length $\langle R^2 \rangle / L = 2b$: correlations only rescale the segment.

> [!question] Exercise 5 (L3, Python)
> With the Langevin force-extension law and $b = 100$ nm for DNA, compute the fractional extension at 0.01, 0.1, 1 and 10 pN, and compare with the linear entropic spring $x/L = fb/(3k_BT)$. Where does the linear law fail?

> [!success]- Solution
> ```python
> import math
>
> KT = 4.116    # thermal energy at 25 C, pN nm
> B = 100.0     # Kuhn length of double-stranded DNA, nm
>
>
> def fjc_extension(f: float) -> float:
>     """Fractional extension x/L of a freely jointed chain pulled with force f (pN)."""
>     u = f * B / KT
>     return 1.0 / math.tanh(u) - 1.0 / u
>
>
> for f in (0.01, 0.1, 1.0, 10.0):
>     print(f"f = {f:5.2f} pN: x/L = {fjc_extension(f):.3f}, linear law {f * B / (3 * KT):.3f}")
> ```
> ```text
> f =  0.01 pN: x/L = 0.081, linear law 0.081
> f =  0.10 pN: x/L = 0.604, linear law 0.810
> f =  1.00 pN: x/L = 0.959, linear law 8.098
> f = 10.00 pN: x/L = 0.996, linear law 80.985
> ```
> The linear law is exact at 0.01 pN, already 34 % too high at 0.1 pN, and absurd beyond (extension larger than the contour). Because $b$ is large, DNA is nearly straightened by about 1 pN, far below the forces of [[Molecular Motor|molecular motors]]: they work against a nearly taut tether. How the approach to full extension depends on continuous bending is what the [[Worm-Like Chain]] describes better.

> [!question] Exercise 6 (L3)
> (a) For an ideal chain, by what factor does the contact probability fall between loci 1 Mb and 5 Mb apart? And with the measured exponent of about 1.08?[^lieberman] (b) In the ideal-chain formula, what happens to $P_c$ if the capture radius $a$ doubles, and why does that make the absolute contact frequency less informative than its slope?

> [!success]- Solution
> (a) Ideal: $5^{3/2} \approx 11.2$. Measured: $5^{1.08} \approx 5.7$, so distant loci touch about twice as often as an ideal coil predicts. (b) $P_c \propto a^3$, so it rises 8-fold. The capture radius depends on the crosslinking chemistry and is poorly known, so it sets an unknown prefactor; the exponent does not depend on it, which is why the slope of the decay curve is the quantity compared with polymer models.

## Mastery checklist

- [ ] 1 Recognized: I can state the FJC assumptions and $\langle R^2 \rangle = Nb^2$.
- [ ] 2 Understood: I can derive the √N law, the Gaussian end-to-end distribution, the entropic spring constant and $R_g^2 = Nb^2/6$, and explain the Kuhn length.
- [ ] 3 Practiced: I can simulate ideal chains, check $\langle R^2 \rangle$, $R_g$ and the $s^{-3/2}$ contact law numerically, and compute FJC force-extension curves.
- [ ] 4 Applied: I estimated the coil size of a real chromosome or protein and compared a measured scaling exponent (unfolded proteins, Hi-C decay curve) with the ideal-chain value.
- [ ] 5 Explained: I can explain how excluded volume and solvent quality change $\nu$, why the FJC underestimates the stiffness effects seen in DNA stretching, and what a scaling exponent can and cannot establish.

## References

[^pboc]: [[Physical Biology of the Cell (Phillips)]], 2nd ed. (2012), treatment of random-walk models of polymers (freely jointed chain, Kuhn length, entropic elasticity) (chapter not verified).
[^pboc1]: [[Physical Biology of the Cell (Phillips)]], 2nd ed., ch. 1 "Why: Biology by the Numbers" (*E. coli* about 2 µm long and 1 µm in diameter).
[^kohn]: [[Kohn 2004 - Random-Coil Behavior and the Dimensions of Chemically Unfolded Proteins]], *PNAS* 101:12491-12496 (radii of gyration of 26 of 28 chemically unfolded proteins, 16 to 549 residues, scale with exponent 0.598 ± 0.028; 0.588 predicted for an excluded-volume random coil).
[^lieberman]: [[Lieberman-Aiden 2009 - Comprehensive Mapping of Long-Range Interactions Reveals Folding Principles of the Human Genome]], *Science* 326:289-293 (average contact probability decaying as about $s^{-1.08}$ between 0.5 and 7 Mb; fractal globule slope about $-1$, equilibrium globule $-3/2$).
[^bustamante]: [[Bustamante 1994 - Entropic Elasticity of Lambda-Phage DNA]], *Science* 265:1599-1600 (worm-like chain fitted to the stretching of single λ-phage DNA molecules; persistence length about 53 nm in 10 mM Na⁺).
[^blattner]: [[Blattner 1997 - The Complete Genome Sequence of Escherichia coli K-12]], *Science* (4,639,221 bp).
[^watson]: [[Watson 1953 - Molecular Structure of Nucleic Acids]], *Nature* (adjacent bases 3.4 Å apart along the helix axis).
[^nist]: [[NIST Reference on Constants, Units, and Uncertainty]], CODATA value of the Boltzmann constant (exact).
