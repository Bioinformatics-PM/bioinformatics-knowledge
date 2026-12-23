---
aliases:
  - Pseudorandom Number Generator
  - PRNG
  - RNG
  - Random Seed
  - Génération de nombres aléatoires
tags:
  - type/concept
  - domain/computer-science
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Uniform Distribution]]"
  - "[[Random Variable]]"
  - "[[Integer Representation]]"
  - "[[Floating-Point Arithmetic]]"
  - "[[Vectorization]]"
related:
  - "[[Random Variate Generation]]"
  - "[[Monte Carlo Method]]"
  - "[[Randomized Algorithm]]"
  - "[[Reproducibility]]"
  - "[[Genetic Drift]]"
  - "[[Permutation Test]]"
  - "[[Bootstrap]]"
  - "[[Markov Chain Monte Carlo]]"
  - "[[Gillespie Algorithm]]"
  - "[[Parallel Computing]]"
  - "[[Hash Function]]"
projects:
  - "[[07-evolution-simulator]]"
  - "[[bio-simulation]]"
sources:
  - "[[NumPy Documentation]]"
  - "[[Python Documentation]]"
  - "[[Matsumoto 1998 - Mersenne Twister - A 623-Dimensionally Equidistributed Uniform Pseudo-Random Number Generator]]"
  - "[[Python for Data Analysis (McKinney)]]"
  - "[[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]]"
---

# Random Number Generation

> [!abstract]
> A computer makes "random" numbers with a deterministic algorithm started from a seed: the numbers look independent and uniform, but the same seed replays the same sequence, which is exactly what makes a stochastic simulation reproducible, provided you create one generator, seed it, record the seed, and give each parallel replicate its own independent stream.

## Definition

A **pseudo-random number generator** (PRNG) is a deterministic algorithm that produces a sequence of numbers meant to behave like independent draws from the [[Uniform Distribution]]; they are called pseudo-random because the sequence is entirely determined by the generator's initial state, set by a **seed**.[^mck4] A PRNG holds a finite internal **state**; each call updates the state and maps it to output bits, so the sequence eventually repeats, after the **period**. In NumPy the bit-producing algorithm (a `BitGenerator`, `PCG64` by default) is separated from the `Generator` that turns its bits into floats, integers and draws from distributions; `np.random.default_rng(seed)` builds the pair.[^npgen]

## Why it matters

- **Every stochastic analysis consumes them.** Wright-Fisher replicates in [[07-evolution-simulator]] ([[Genetic Drift]]), Monte Carlo p-values of a [[Permutation Test]], [[Bootstrap]] intervals, [[Markov Chain Monte Carlo]] chains for Bayesian phylogenetics, stochastic gene expression with the [[Gillespie Algorithm]], read subsampling and random train/test splits.
- **Reproducibility.** Noting the random seeds of every analysis that includes randomness is one of the ten rules of reproducible computational research:[^sandve] with the seed and the code, a reviewer gets your exact numbers ([[Reproducibility]]).
- **Silent bugs.** Re-seeding inside a loop makes all replicates identical; seeds `base + i` make different runs share replicates; forked worker processes that copy one generator produce the same "independent" draws. None of these raises an error: the results simply have less information than claimed (Worked example).
- **Validity of the statistics.** A Monte Carlo error bar assumes independent draws ([[Monte Carlo Method]]); correlated streams make it too small.

## Core (L2)

### From a seed to numbers

```mermaid
flowchart LR
    S["seed<br/>integer, or OS entropy"] --> SS["SeedSequence<br/>mixes the seed bits"]
    SS --> X0["state s0"]
    X0 -- "f" --> X1["state s1"] -- "f" --> X2["state s2"] -- "f" --> X3["..."]
    X1 -- "g" --> B1["64 random bits"]
    X2 -- "g" --> B2["64 random bits"]
    B1 --> G["Generator methods<br/>random, integers, binomial, normal"]
    B2 --> G
```

The update $f$ and the output map $g$ are fixed; only the seed varies. Same seed, same code, same library version: same numbers. That determinism is a feature, as long as the output passes for independent uniform draws.

### The generators you will meet in Python

| | `random` (standard library) | `np.random.*` / `RandomState` (legacy NumPy) | `np.random.default_rng()` (`Generator`) |
|---|---|---|---|
| Algorithm | Mersenne Twister MT19937[^pyrandom] | Mersenne Twister MT19937[^npgen] | PCG64 by default[^npgen] |
| Period | $2^{19937} - 1$[^mt] | $2^{19937} - 1$ | $2^{128}$[^nppcg] |
| Where the state lives | a `random.Random` instance, or a hidden module-level instance behind `random.random()`[^pyrandom] | a hidden global instance, set by `np.random.seed` | the `Generator` object you hold |
| Status | scalars, standard library only | frozen: kept so that old code gives old results[^npgen] | recommended for new code |
| Parallel streams | none built in | none built in | `spawn`[^nppar] |

PCG64 is a permuted congruential generator: a 128-bit linear congruential state update whose output is scrambled by a permutation of the state bits.[^nppcg]

### Four rules for reproducible stochastic code

1. **One generator, created once, passed explicitly.** Create `rng = np.random.default_rng(seed)` at the entry point and pass `rng` to every function that draws. Never re-create a generator inside a function called many times, and never rely on hidden global state.[^mck4]
2. **Record the seed.** If no seed is given, `default_rng()` pulls fresh entropy from the operating system:[^npgen] the run is then not reproducible unless you log it (`np.random.SeedSequence().entropy` gives a fresh 128-bit integer to log, then seed with).
3. **One independent stream per replicate or worker.** `root.spawn(k)` returns $k$ child generators whose streams are independent with very high probability, and children can spawn grandchildren without coordination.[^nppar] Results then do not depend on how replicates are scheduled.
4. **Record versions too.** `RandomState` is frozen, but algorithmic improvements go into `Generator`,[^npgen] so a different NumPy version may change the numbers drawn from the same seed. Log the library versions with the seed.

```mermaid
flowchart TD
    R["root = default_rng(20241221)<br/>seed written in the run log"] --> C0["child 0: replicate 0"]
    R --> C1["child 1: replicate 1"]
    R --> C2["child 2: worker process 2"]
    C2 --> C20["grandchild 2.0"]
    C2 --> C21["grandchild 2.1"]
```

## Advanced (L3)

### What makes a generator good

A long period is necessary, not sufficient. The output must also look independent in several dimensions: consecutive $k$-tuples $(u_i, \dots, u_{i+k-1})$ should fill the unit hypercube evenly. The Mersenne Twister is **623-dimensionally equidistributed** (at 32-bit resolution), a property its authors proved along with the period $2^{19937} - 1$.[^mt] Simple linear congruential generators fail this test badly: with multiplier 65539 and modulus $2^{31}$, every triple of consecutive outputs satisfies $x_{k+2} = 6x_{k+1} - 9x_k \pmod{2^{31}}$, so all points $(x_k, x_{k+1}, x_{k+2})$ fall on just 15 planes of the cube (Exercise 4). A simulation that uses outputs in triples (3-D positions, codons) would inherit that structure.

### Seeding and stream independence

- **Seeds are hashed.** `SeedSequence` mixes the seed into the full state with a 128-bit entropy pool by default, so seeds 0, 1, 2 give unrelated states.[^npss] Seeding a generator directly with small integers, or drawing 32-bit seeds for many replicates, invites collisions (Exercise 2).
- **Child streams versus additive seeds.** NumPy's documentation warns that seeds built as `root_seed + worker_id` can overlap between runs and recommends `spawn`, or seeds that list the varying IDs first, such as `default_rng([worker_id, root_seed])`.[^nppar]
- **Massive parallelism.** With millions of streams, PCG64 has shown statistical weaknesses; `PCG64DXSM` uses a stronger output function and is planned as the future default. For thousands of streams the documentation judges the risk negligible.[^nppar] `PCG64` can also jump ahead by an arbitrary number of steps,[^nppcg] and counter-based generators such as `Philox` exist in NumPy for the same purpose.

### What a PRNG is not

- **Not cryptographic.** The Mersenne Twister is linear and predictable from its outputs; the Python documentation warns that `random` must not be used for security purposes and points to the `secrets` module.[^pyrandom] Simulations need speed and statistical quality; tokens and passwords need unpredictability.
- **Not continuous.** `random()` returns doubles in $[0, 1)$ with 53-bit precision,[^pyrandom] that is multiples of $2^{-53}$ (Exercise 5). `-log(1 - u)` is therefore always finite (at most $53 \ln 2 \approx 36.74$), while `-log(u)` returns infinity when $u = 0$ ([[Random Variate Generation]]).
- **Not reproducible across everything.** Thread scheduling, a different order of calls, a changed array size or a different library version all change which numbers each computation consumes.

## Mathematical representation

A PRNG is a tuple $(\mathcal S, h, f, g)$: a finite state space $\mathcal S$, a seeding map $h$ from seeds to $\mathcal S$, a transition $f : \mathcal S \to \mathcal S$ and an output map $g : \mathcal S \to [0, 1)$. With $s_0 = h(\text{seed})$ and $s_{k} = f(s_{k-1})$, the outputs are

$$u_k = g(s_k), \qquad k = 1, 2, \dots$$

> [!tip] In plain words
> The generator keeps a hidden state. At each draw it moves this state one step, always by the same rule, and shows a number computed from it. The same seed gives the same start, hence exactly the same sequence.

Because $\mathcal S$ is finite, $s_k$ is eventually periodic; the **period** $P$ is the smallest $P > 0$ with $s_{k+P} = s_k$ on the cycle, and $P \le |\mathcal S|$. A **linear congruential generator** has $\mathcal S = \{0, \dots, m - 1\}$, $f(x) = (a x + c) \bmod m$ and $g(x) = x/m$. The requirement is that, for every $k$ up to some dimension, the tuples $(u_i, \dots, u_{i+k-1})$ are indistinguishable by practical tests from i.i.d. uniform vectors.

**Overlap of streams.** If $m$ streams of length $L$ start at independent uniform positions on a cycle of length $P$, two given streams overlap with probability about $2L/P$, so by the union bound

$$P(\text{some overlap}) \lesssim \binom{m}{2}\frac{2L}{P} \approx \frac{m^2 L}{P}.$$

> [!tip] In plain words
> The number of pairs of streams, times the chance that one given pair overlaps. There are about $m^2/2$ pairs, and that half cancels the 2. The result is a ceiling, because several overlaps can happen together and are then counted more than once.

For PCG64 ($P = 2^{128}$), 1,000 workers drawing $2^{40} \approx 10^{12}$ numbers each give $m^2 L / P \approx 3 \times 10^{-21}$.

**Seed collisions** (birthday problem). Drawing $m$ seeds uniformly among $2^b$ values,

$$P(\text{two equal seeds}) = 1 - \prod_{i=1}^{m-1}\left(1 - \frac{i}{2^b}\right) \approx 1 - \exp\!\left(-\frac{m(m-1)}{2^{b+1}}\right).$$

> [!tip] In plain words
> Draw the seeds one after another: each must avoid all the previous ones. Multiply these chances of avoiding (Π) and subtract from 1. With only 256 possible seeds ($b = 8$), 20 draws already give about 53 % chance of a repeat.

## Computational representation

The state is an ordinary object: 624 32-bit words plus a position index for MT19937 (625 integers in `getstate()`), two 128-bit integers for PCG64. Saving it, restoring it and spawning from it are all you need.

```python
import copy
import random

import numpy as np

# 1. Standard library: each Random instance is one Mersenne Twister
a, b = random.Random(2024), random.Random(2024)
print([round(a.random(), 4) for _ in range(3)])
print([round(b.random(), 4) for _ in range(3)])          # same seed, same stream
print("state size:", len(a.getstate()[1]), "integers")

# 2. NumPy: create one Generator, pass it to the code that needs it
rng = np.random.default_rng(2024)
print(type(rng.bit_generator).__name__, rng.random(3).round(4), rng.integers(0, 4, size=8))

# 3. Save the state, replay the stream
saved = rng.bit_generator.state
x = rng.normal(size=3)
rng.bit_generator.state = saved
print("replayed:", np.array_equal(x, rng.normal(size=3)))

# 4. The legacy global seed does not reach Generators
np.random.seed(0)
first = np.random.default_rng().random()                 # unseeded: fresh entropy from the OS
np.random.seed(0)
print("np.random.seed fixes default_rng():", first == np.random.default_rng().random())
print("legacy global stream after seed(0):", round(np.random.random(), 4))

# 5. Independent streams for replicates (or worker processes)
def drift(rng: np.random.Generator, two_n: int = 200, p0: float = 0.5, generations: int = 100) -> float:
    """Allele frequency after Wright-Fisher drift: one replicate."""
    count = round(p0 * two_n)
    for _ in range(generations):
        count = rng.binomial(two_n, count / two_n)
    return count / two_n

children = np.random.default_rng(7).spawn(4)             # one child generator per replicate
forward = [drift(g) for g in children]
backward = [drift(g) for g in reversed(np.random.default_rng(7).spawn(4))][::-1]
print(forward, "same in any order:", forward == backward)

# 6. A copied generator replays the same numbers
g = np.random.default_rng(1)
h = copy.deepcopy(g)
print("copy draws the same value:", g.random() == h.random())
```

Output (Python 3.13, NumPy 2.5):

```text
[0.4701, 0.7283, 0.3038]
[0.4701, 0.7283, 0.3038]
state size: 625 integers
PCG64 [0.6758 0.2143 0.3095] [3 3 3 3 0 0 3 0]
replayed: True
np.random.seed fixes default_rng(): False
legacy global stream after seed(0): 0.5488
[0.04, 0.31, 0.18, 0.0] same in any order: True
copy draws the same value: True
```

Point 6 is the mechanism behind the forked-worker bug: a process started by `fork` gets a copy of its parent's generator, hence the same numbers. Passing each worker its own spawned child avoids it. The binomial draw in `drift` is the subject of [[Random Variate Generation]].

## Worked example

> [!example] Three ways to seed replicates of a drift simulation
> Each replicate runs 100 Wright-Fisher generations with $2N = 200$ from $p_0 = 0.5$ (`drift` above).
>
> ```python
> buggy = [drift(np.random.default_rng(42)) for _ in range(3)]          # re-seeded each time
> run_a = [drift(np.random.default_rng(42 + i)) for i in range(3)]      # seeds 42, 43, 44
> run_b = [drift(np.random.default_rng(43 + i)) for i in range(3)]      # seeds 43, 44, 45
> spawn_a = [drift(g) for g in np.random.default_rng(42).spawn(3)]
> spawn_b = [drift(g) for g in np.random.default_rng(43).spawn(3)]
> print("buggy  ", buggy)
> print("run A  ", run_a)
> print("run B  ", run_b, "shared with A:", sorted(set(run_a) & set(run_b)))
> print("spawn A", spawn_a)
> print("spawn B", spawn_b, "shared with A:", sorted(set(spawn_a) & set(spawn_b)))
> ```
>
> ```text
> buggy   [0.37, 0.37, 0.37]
> run A   [0.37, 0.42, 0.325]
> run B   [0.42, 0.325, 0.92] shared with A: [0.325, 0.42]
> spawn A [1.0, 0.0, 0.155]
> spawn B [0.655, 0.99, 0.425] shared with A: []
> ```
>
> 1. **Re-seeding inside the loop** gives three copies of one replicate: the among-replicate variance is 0, and any test built on it is meaningless.
> 2. **Seeds `42 + i`** look fine within one run, but a second run with base 43 reuses two of the three replicates. Pooling the runs would count them twice: 6 replicates reported, 4 actually independent.
> 3. **Spawning** from roots 42 and 43 gives unrelated streams, and the root seed alone reproduces the whole run.

## Common misconceptions

> [!warning] "A fixed seed makes the result right"
> It makes it reproducible. The estimate still carries Monte Carlo error, and a conclusion that holds for seed 42 but not for seed 43 is noise. Report the variability across replicates, not a lucky seed ([[Monte Carlo Method]]).

> [!warning] "`np.random.seed(0)` seeds everything"
> It seeds only the legacy global `RandomState`. Generators from `default_rng()` ignore it (point 4 above), and so do the standard library's `random` and other libraries' own generators.

> [!warning] "Re-seeding more often makes numbers more random"
> Re-seeding restarts the sequence. Seeding from the clock in a fast loop gives repeated or correlated seeds; seeding from a constant gives identical draws. Seed once, then draw.

> [!warning] "A huge period means a good generator"
> The period only bounds how long the sequence lasts. Linear congruential generators with poor multipliers have long enough periods and still place their triples on a few planes (Exercise 4); quality is about equidistribution and statistical tests.

## Exercises

> [!question] Exercise 1 (L2)
> A function `bootstrap_ci(values)` starts with `rng = np.random.default_rng(0)` and is called for each of 500 genes, all with 12 samples. What is wrong with the 500 intervals, and how do you fix it?

> [!success]- Solution
> Every call replays the same stream, so every gene is resampled with exactly the same index sets. The intervals are individually valid, but their Monte Carlo errors are perfectly correlated across genes: if those index sets happen to be unbalanced, all 500 intervals shift together, and comparisons between genes are not independent. Fix: create one generator at the entry point and pass it in, or give gene $j$ the child `rng.spawn(500)[j]`, which also keeps each gene's result independent of the order of computation.

> [!question] Exercise 2 (L2)
> You launch $10^5$ replicates, each seeded with an integer drawn uniformly from 32-bit values. What is the probability that two replicates share a seed? And with 128-bit seeds?

> [!success]- Solution
> Birthday approximation $1 - \exp(-m(m-1)/2^{b+1})$ with $m = 10^5$:
>
> ```python
> import math
> for bits in (32, 128):
>     m = 100_000
>     print(bits, -math.expm1(-m * (m - 1) / 2 / 2.0**bits))
> # 32 0.687809461338744
> # 128 1.469353244848474e-29
> ```
>
> With 32-bit seeds a duplicate replicate is more likely than not (0.69); with the 128-bit entropy of a `SeedSequence` it is negligible. `expm1` avoids the cancellation of `1 - exp(-x)` for tiny $x$ ([[Rounding Error]]).

> [!question] Exercise 3 (L2, Python)
> A long simulation must be resumable after a crash. Checkpoint the generator with its results, then show that a resumed run draws exactly what the uninterrupted run would have drawn.

> [!success]- Solution
> The state of a bit generator is a dictionary of integers, so it serializes to JSON:
>
> ```python
> import json
> import numpy as np
>
> rng = np.random.default_rng(99)
> rng.random(1000)                                   # a long run, interrupted here
> checkpoint = json.dumps(rng.bit_generator.state)   # saved to disk with the partial results
> expected = rng.random(3)
> resumed = np.random.default_rng()                  # any PCG64 Generator
> resumed.bit_generator.state = json.loads(checkpoint)
> print("resumed run identical:", np.array_equal(expected, resumed.random(3)))
> # resumed run identical: True
> ```
>
> Restoring the seed instead would restart from the beginning; the state is what encodes "where we are" in the stream.

> [!question] Exercise 4 (L3, Python)
> Consider the generator $x_{k+1} = 65539\, x_k \bmod 2^{31}$. Prove that $x_{k+2} - 6x_{k+1} + 9x_k \equiv 0 \pmod{2^{31}}$, check it on $10^5$ triples, and deduce that the points $(x_k, x_{k+1}, x_{k+2})/2^{31}$ lie on at most 15 parallel planes.

> [!success]- Solution
> $65539 = 2^{16} + 3$, so $65539^2 = 2^{32} + 6 \cdot 2^{16} + 9 \equiv 6(2^{16} + 3) - 9 \pmod{2^{31}}$, since $2^{32} \equiv 0$ and $6 \cdot 3 - 9 = 9$. Hence $x_{k+2} = 65539^2 x_k \equiv 6 \cdot 65539\, x_k - 9 x_k = 6x_{k+1} - 9x_k$.
>
> ```python
> M = 2**31
> x = [1]
> for _ in range(100_001):
>     x.append(65539 * x[-1] % M)
> triples = list(zip(x, x[1:], x[2:]))
> print(all((c - 6 * b + 9 * a) % M == 0 for a, b, c in triples))
> print(sorted({(c - 6 * b + 9 * a) // M for a, b, c in triples}))
> # True
> # [-5, -4, -3, -2, -1, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
> ```
>
> With $u = x/2^{31} \in [0, 1)$, $9u_k - 6u_{k+1} + u_{k+2} = j$ is an integer; on the cube this expression lies in $(-6, 10)$, so $j \in \{-5, \dots, 9\}$: 15 planes, all observed. Uniform-looking marginals hide a strongly structured 3-D distribution.

> [!question] Exercise 5 (L3, Python)
> Show that `random.random()` and NumPy's `Generator.random()` return multiples of $2^{-53}$. What is the largest value an exponential sampler `-log(1 - u)` can return, and what probability mass of $\mathrm{Exp}(1)$ lies beyond it?

> [!success]- Solution
> ```python
> import math, random
> import numpy as np
> r = random.Random(3)
> print(all((r.random() * 2**53).is_integer() for _ in range(100_000)))
> g = np.random.default_rng(3)
> print(bool(np.all(np.mod(g.random(100_000) * 2.0**53, 1) == 0)))
> print(round(-math.log(2.0**-53), 4), 2.0**-53)
> # True
> # True
> # 36.7368 1.1102230246251565e-16
> ```
>
> Both draw a 53-bit integer $k$ and return $k \cdot 2^{-53}$, which fills the significand of a double ([[Floating-Point Arithmetic]]). Then $1 - u \ge 2^{-53}$, so $-\ln(1 - u) \le 53 \ln 2 \approx 36.74$: the sampler truncates the tail at a point of probability $e^{-36.74} = 2^{-53} \approx 1.1 \times 10^{-16}$. Harmless for ordinary simulation, but a reminder that the extreme tail is not sampled at all; rare-event estimation uses importance sampling instead ([[Monte Carlo Method]]).

## Mastery checklist

- [ ] 1 Recognized: I can say what a seed, a state and a period are, and why pseudo-random numbers are reproducible.
- [ ] 2 Understood: I can explain the difference between `random`, legacy `np.random.seed` and `default_rng`, and why replicates need independent streams.
- [ ] 3 Practiced: I can seed, checkpoint, restore and spawn generators in Python, and demonstrate the re-seeding and `seed + i` bugs.
- [ ] 4 Applied: in [[07-evolution-simulator]], every run logs its root seed and library versions, replicates use spawned streams, and rerunning reproduces the figures exactly.
- [ ] 5 Explained: I can teach equidistribution with the 15-planes example, the birthday bound on seeds, the PCG64 parallel caveat and why simulation generators are not for cryptography.

## References

[^mck4]: [[Python for Data Analysis (McKinney)]], 3rd ed. (2022), ch. 4 "NumPy Basics: Arrays and Vectorized Computation", pseudorandom number generation: numbers produced by a deterministic algorithm from the generator's seed, `np.random.default_rng(seed)`, a generator object isolated from other code.
[^npgen]: [[NumPy Documentation]], 2.5, "Random sampling" (`numpy.random`): `default_rng` builds a `Generator` with the default bit generator `PCG64`, fresh OS entropy when no seed is given; `RandomState` (MT19937) and its compatibility guarantee, with algorithmic improvements reserved for `Generator`.
[^nppar]: [[NumPy Documentation]], "Parallel random number generation": `SeedSequence.spawn` and `Generator.spawn`, the warning about `root_seed + worker_id`, and the PCG64 weakness with millions of streams (`PCG64DXSM`).
[^nppcg]: [[NumPy Documentation]], `PCG64` and `PCG64DXSM` reference pages: O'Neill's permuted congruential generator with a 128-bit LCG state, period $2^{128}$, arbitrary advancing, $2^{127}$ streams.
[^npss]: [[NumPy Documentation]], `SeedSequence` reference page: reproducible mixing of entropy into initial states, spawn keys, 128-bit entropy pool by default.
[^pyrandom]: [[Python Documentation]], 3.13, Library Reference, `random`: the Mersenne Twister core generator (53-bit precision floats, period $2^{19937} - 1$), module functions as bound methods of a hidden `Random` instance, `getstate`/`setstate`, and the warning against security use (see `secrets`).
[^mt]: [[Matsumoto 1998 - Mersenne Twister - A 623-Dimensionally Equidistributed Uniform Pseudo-Random Number Generator]], *ACM Transactions on Modeling and Computer Simulation* 8(1):3-30: MT19937, period $2^{19937} - 1$, 623-dimensional equidistribution.
[^sandve]: [[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]], *PLoS Computational Biology* 9(10):e1003285, rule 6 (note the random seeds of analyses that include randomness).
