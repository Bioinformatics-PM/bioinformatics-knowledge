---
aliases:
  - Finite State Machine
  - FSM
  - Finite Automaton
  - Finite Automata
  - Deterministic Finite Automaton
  - DFA
  - Transition System
  - Invariant Principle
  - Automate fini
  - Machine à états
tags:
  - type/concept
  - domain/mathematics
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Directed Graph]]"
  - "[[Mathematical Induction]]"
  - "[[Function]]"
  - "[[String]]"
  - "[[Modular Arithmetic]]"
related:
  - "[[Knuth-Morris-Pratt Algorithm]]"
  - "[[Exact Pattern Matching]]"
  - "[[Regular Expression]]"
  - "[[Sequence Motif]]"
  - "[[Hidden Markov Model]]"
  - "[[Markov Chain]]"
  - "[[Loop Invariant]]"
  - "[[Aho-Corasick Algorithm]]"
  - "[[Profile Hidden Markov Model]]"
  - "[[Pigeonhole Principle]]"
projects:
  - "[[05-sequence-search]]"
sources:
  - "[[Mathematics for Computer Science (Lehman)]]"
  - "[[MIT 6.042J - Mathematics for Computer Science]]"
  - "[[Introduction to Algorithms (Cormen)]]"
  - "[[PROSITE]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
---

# State Machine

> [!abstract]
> A state machine is a process described by its possible states and the transitions allowed between them; reading a sequence letter by letter while updating a single state is how pattern matchers, motif scanners and hidden Markov models work, and invariants of the transitions are how their correctness is proved.

## Definition

A **state machine** consists of a set of **states** $Q$, a **start state** $q_0 \in Q$ and a **transition relation** $\to\ \subseteq Q \times Q$; $q \to q'$ means that the machine can move from $q$ to $q'$ in one step. An **execution** is a sequence $q_0 \to q_1 \to q_2 \to \cdots$, and a state is **reachable** if some execution contains it.[^lehman][^mcs] The machine is **deterministic** if each state has at most one successor.

A **finite automaton** is a deterministic state machine driven by input symbols: $M = (Q, q_0, A, \Sigma, \delta)$ with a finite state set $Q$, an input alphabet $\Sigma$, a **transition function** $\delta : Q \times \Sigma \to Q$ and a set $A \subseteq Q$ of **accepting** states. It reads a string one symbol at a time, $q_i = \delta(q_{i-1}, a_i)$, and accepts the string if it ends in $A$.[^clrs32]

## Why it matters

- **Pattern matching in linear time.** A string-matching automaton reads a genome once, one base per step, and is in an accepting state exactly at the end of each occurrence of the pattern.[^clrs32] The [[Knuth-Morris-Pratt Algorithm]] is a compact encoding of this automaton ([[Exact Pattern Matching]], [[05-sequence-search]]).
- **Motif patterns.** PROSITE describes protein sites by patterns such as `N-{P}-[ST]-{P}`, the N-glycosylation site;[^prosite] such patterns, like many [[Regular Expression|regular expressions]], compile into automata that scan a proteome in one pass ([[Sequence Motif]]).
- **Hidden Markov models.** An HMM is a state machine whose transitions are chosen at random and whose states emit symbols; its **state diagram** (begin and end states, the inside and outside states of a CpG-island model) is the model.[^durbin3] Gene finders and profile HMMs are designed by drawing this diagram ([[Hidden Markov Model]], [[Profile Hidden Markov Model]]).
- **Correctness proofs.** The invariant principle proves that a property holds in every reachable state; applied to a loop, it is the [[Loop Invariant]] method.[^lehman]

## Core (L2)

### States, transitions and the invariant principle

The transition relation makes a state machine a [[Directed Graph]] on $Q$: executions are walks from $q_0$, reachable states are the vertices reachable from $q_0$. Most properties of interest are statements about **all** reachable states ("the counter is never negative", "the pattern is never missed"), and infinite or huge state sets cannot be explored one by one. The tool is:

> **Invariant principle.** If a predicate $P$ holds at the start state and is **preserved** by every transition ($P(q)$ and $q \to q'$ imply $P(q')$), then $P$ holds in every reachable state.[^lehman]

The proof is [[Mathematical Induction]] on the number of steps. The classic example is a robot on the integer grid that starts at $(0, 0)$ and moves diagonally, $(x, y) \to (x \pm 1, y \pm 1)$: the predicate "$x + y$ is even" holds at the start and each move changes $x + y$ by $-2$, $0$ or $+2$, so the robot never reaches $(1, 0)$.[^lehman] The predicate is chosen so that it is preserved by every step and excludes the bad states: finding it is the creative part.

A first sequence example: a reading-frame counter with states $\{0, 1, 2\}$, start 0, and $\delta(q, b) = (q + 1) \bmod 3$ for every base $b$. The invariant "state = number of bases read mod 3" holds at the start and is preserved, so the state is always the frame position of the next base ([[Modular Arithmetic]], [[Reading Frame]]). Combined with a codon recognizer (Exercise 6), it gives an in-frame stop-codon detector.

### The string-matching automaton behind KMP

For a pattern $P = p_1 \dots p_m$, the matching automaton has states $0, 1, \dots, m$, start 0, accepting state $m$, and

$$\delta(q, a) = \sigma(p_1 \dots p_q\, a), \qquad \sigma(w) = \max\{k : p_1 \dots p_k \text{ is a suffix of } w\}.$$

> [!tip] In plain words
> After each letter, ask: what is the longest beginning of the pattern that matches the end of what was read? Its length is the new state. After a mismatch, the search falls back only as far as needed, not always to zero.

State $q$ means "the last $q$ letters read are the first $q$ letters of $P$, and no longer prefix fits".[^clrs32]

```mermaid
stateDiagram-v2
  direction LR
  [*] --> q0
  q0 --> q1: A
  q1 --> q1: A
  q1 --> q2: T
  q2 --> q3: A
  q3 --> q1: A
  q3 --> q2: T
```

*Matching automaton for the pattern `ATA` over {A, C, G, T}; every transition not drawn leads to q0. q3 is accepting. From q3, reading T goes to q2, not q0: the final `A` of one occurrence starts the next.*

**Correctness by invariant.** Claim: after reading $t_1 \dots t_i$, the state is $\sigma(t_1 \dots t_i)$. It holds at $i = 0$ (state 0, empty text); if it holds after $i$ letters, the new state $\delta(\sigma(t_{1..i}), t_{i+1})$ equals $\sigma(t_{1..i+1})$, because the longest prefix of $P$ ending at $i + 1$ can only extend a prefix of $P$ ending at $i$, and the longest one ending at $i$ already contains all shorter candidates.[^clrs32] So the machine is in state $m$ exactly when an occurrence ends: no occurrence is missed, overlapping ones included. The scan costs $O(n)$ for a text of length $n$, one table lookup per letter. Building the table naively costs more; KMP replaces it by a failure function computed in $O(m)$, which is the content of [[Knuth-Morris-Pratt Algorithm]].

### Motif patterns as automata

PROSITE patterns are written position by position, separated by `-`: a letter is that amino acid, `x` is any amino acid, `[ST]` lists the accepted residues and `{P}` lists the residues **not** accepted.[^prosite] The N-glycosylation pattern PS00001, `N-{P}-[ST]-{P}`, reads "Asn, any residue but Pro, Ser or Thr, any residue but Pro"; a proline in those positions inhibits glycosylation, and a match does not prove that the site is glycosylated.[^prosite]

To scan a protein, keep the **set** of pattern positions that the residues read so far could have reached: a pattern of $L$ positions gives states that are subsets of $\{0, \dots, L\}$, position 0 always included (a match may start anywhere). Each residue maps a set to a new set deterministically, so this is a finite automaton whose states are sets; only the reachable sets matter, 9 for PS00001 (code below). The same construction handles PROSITE's ranges such as `x(2,3)` by making positions optional (Exercise 4), and is the principle behind compiling regular expressions into automata ([[Regular Expression]]).

### The state diagram of a hidden Markov model

```mermaid
stateDiagram-v2
  direction LR
  [*] --> L: 0.5
  [*] --> H: 0.5
  L --> L: 0.9
  L --> H: 0.1
  H --> H: 0.8
  H --> L: 0.2
```

| Emission | A | C | G | T |
|---|---|---|---|---|
| L (low GC) | 0.30 | 0.20 | 0.20 | 0.30 |
| H (high GC) | 0.15 | 0.35 | 0.35 | 0.15 |

*Invented two-state model of AT-rich and GC-rich regions.*

An HMM has states $k$ with **transition probabilities** $a_{kl}$ and **emission probabilities** $e_k(b)$: at each step the current state emits a symbol, then moves to the next state at random. We see the symbols $x = x_1 \dots x_L$, not the state path $\pi = \pi_1 \dots \pi_L$, which is hidden. The probability of a path and a sequence together is

$$P(x, \pi) = a_{0\,\pi_1} \prod_{i=1}^{L} e_{\pi_i}(x_i)\, a_{\pi_i \pi_{i+1}},$$

with $a_{0k}$ the probability of starting in $k$ (the last transition omitted, or to an end state).[^durbin3] Durbin et al. build their CpG-island model this way, with eight states (A, C, G, T inside and outside islands).[^durbin3] The diagram is a state machine; the probabilities make it a [[Markov Chain]] on states, and the hidden path makes it a [[Hidden Markov Model]], decoded by the [[Viterbi Algorithm]].

> [!tip] In plain words
> Walk along the path and multiply (Π) every chance met on the way: the chance of starting in the first state, then, at each position, the chance of emitting the letter seen and the chance of moving to the next state.

## Advanced (L3)

### What finite memory cannot do

A finite automaton remembers only its state. **No finite automaton accepts exactly the words $A^n U^n$** ($n \ge 0$), the skeleton of a hairpin whose stem pairs every A with a U. Suppose $M$ had $s$ states. Among the $s + 1$ prefixes $A^0, A^1, \dots, A^s$, two lead to the same state ([[Pigeonhole Principle]]), say $A^i$ and $A^j$ with $i < j$. Then $A^i U^i$ and $A^j U^i$ end in the same state, but only the first should be accepted. Nested base pairs need unbounded memory (a stack), which is why RNA structure is modelled with the next level of formal grammars rather than with automata or HMMs ([[Stochastic Context-Free Grammar]], [[RNA Secondary Structure]]).[^durbin9]

### Building machines from machines

- **Product.** Running $M_1$ and $M_2$ side by side on the same input, with states $(q_1, q_2)$ and $\delta((q_1, q_2), a) = (\delta_1(q_1, a), \delta_2(q_2, a))$, recognizes strings accepted by both: a motif **and** a reading frame, a pattern on one strand **and** a GC constraint. The state count multiplies.
- **Partial correctness and termination.** An invariant shows that the result is right **if** the machine stops; a quantity that strictly decreases at every step shows that it stops. The two together prove an algorithm correct.[^lehman]

## Mathematical representation

- State machine $(Q, q_0, \to)$; reachable set $R$ = smallest set containing $q_0$ and closed under $\to$. **Invariant principle**: $P(q_0) \wedge \forall q \to q' : (P(q) \Rightarrow P(q')) \implies \forall q \in R : P(q)$.
- Finite automaton $(Q, q_0, A, \Sigma, \delta)$; extended transition $\delta^*(q, \varepsilon) = q$, $\delta^*(q, wa) = \delta(\delta^*(q, w), a)$; language $\mathcal{L}(M) = \{w \in \Sigma^* : \delta^*(q_0, w) \in A\}$.
- **Matching automaton** of $P$: $Q = \{0, \dots, m\}$, $A = \{m\}$, $\delta(q, a) = \sigma(P_q a)$; invariant $\delta^*(0, T_i) = \sigma(T_i)$ for every prefix $T_i$ of the text.
- **Set automaton** of a position pattern $(S_1, \dots, S_L)$, $S_j \subseteq \Sigma$: states $D \subseteq \{0, \dots, L\}$, $\delta(D, a) = \{0\} \cup \{j + 1 : j \in D,\ j < L,\ a \in S_{j+1}\}$, accepting iff $L \in D$.
- **HMM**: states $1..K$, $a_{kl} = P(\pi_{i+1} = l \mid \pi_i = k)$, $e_k(b) = P(x_i = b \mid \pi_i = k)$, $\sum_l a_{kl} = 1$, $\sum_b e_k(b) = 1$; $P(x, \pi)$ as above; $K^L$ possible paths for a sequence of length $L$.

## Computational representation

A deterministic machine is a dictionary from (state, symbol) to state. The first block runs the frame counter and the matching automaton, and checks the invariant at every step with an assertion against the brute-force definition.

```python
def run(delta, start, word):
    """Deterministic state machine: the sequence of states visited while reading word."""
    states = [start]
    for symbol in word:
        states.append(delta[states[-1], symbol])
    return states

# Reading-frame counter: state = number of bases read, modulo 3.
FRAME = {(q, b): (q + 1) % 3 for q in range(3) for b in "ACGT"}
states = run(FRAME, 0, "ATGGCGTGCAT")
print(states, all(q == i % 3 for i, q in enumerate(states)))   # the invariant, checked

def matching_automaton(pattern, alphabet="ACGT"):
    """delta[q, a] = length of the longest prefix of pattern that is a suffix of pattern[:q] + a."""
    m = len(pattern)
    delta = {}
    for q in range(m + 1):
        for a in alphabet:
            s, k = pattern[:q] + a, min(m, q + 1)
            while k > 0 and not s.endswith(pattern[:k]):
                k -= 1
            delta[q, a] = k
    return delta

def find_all(text, pattern):
    delta = matching_automaton(pattern)
    q, hits = 0, []
    for i, a in enumerate(text, start=1):
        q = delta[q, a]
        # invariant: q is the longest prefix of pattern that is a suffix of text[:i]
        assert q == max(k for k in range(len(pattern) + 1) if text[:i].endswith(pattern[:k]))
        if q == len(pattern):
            hits.append(i - len(pattern) + 1)                  # 1-based start
    return hits

d = matching_automaton("ATA")
print({q: {a: d[q, a] for a in "ACGT" if d[q, a]} for q in range(4)})
print(find_all("GATATACATAT", "ATA"))
```

```text
[0, 1, 2, 0, 1, 2, 0, 1, 2, 0, 1, 2] True
{0: {'A': 1}, 1: {'A': 1, 'T': 2}, 2: {'A': 3}, 3: {'A': 1, 'T': 2}}
[2, 4, 8]
```

The non-zero transitions are those of the diagram, and the overlapping occurrences at 2 and 4 are both found. The second block compiles PROSITE patterns into the set automaton, scans an invented peptide, cross-checks with Python's `re`, and counts the reachable states:

```python
import re

AMINO = "ACDEFGHIKLMNPQRSTVWY"

def parse_prosite(pattern):
    """PROSITE pattern -> list of (allowed residues, optional?) positions."""
    positions = []
    for element in pattern.rstrip(".").split("-"):
        m = re.fullmatch(r"(x|[A-Z]|\[[A-Z]+\]|\{[A-Z]+\})(?:\((\d+)(?:,(\d+))?\))?", element)
        core, lo, hi = m.group(1), int(m.group(2) or 1), int(m.group(3) or m.group(2) or 1)
        if core == "x":
            allowed = set(AMINO)
        elif core[0] == "[":
            allowed = set(core[1:-1])
        elif core[0] == "{":
            allowed = set(AMINO) - set(core[1:-1])
        else:
            allowed = {core}
        positions += [(allowed, False)] * lo + [(allowed, True)] * (hi - lo)
    return positions

def closure(active, positions):
    """Optional positions may be skipped (an epsilon move of the automaton)."""
    out, stack = set(active), list(active)
    while stack:
        j = stack.pop()
        if j < len(positions) and positions[j][1] and j + 1 not in out:
            out.add(j + 1)
            stack.append(j + 1)
    return frozenset(out)

def step(active, residue, positions):
    moved = {j + 1 for j in active if j < len(positions) and residue in positions[j][0]}
    return closure(moved | {0}, positions)        # state 0 stays active: search anywhere

def scan(protein, pattern):
    """1-based end positions of matches: a deterministic machine whose states are sets."""
    positions = parse_prosite(pattern)
    active, ends = closure({0}, positions), []
    for i, residue in enumerate(protein, start=1):
        active = step(active, residue, positions)
        if len(positions) in active:
            ends.append(i)
    return ends

def dfa_size(pattern):
    """Number of reachable states of the equivalent deterministic automaton."""
    positions = parse_prosite(pattern)
    start = closure({0}, positions)
    seen, todo = {start}, [start]
    while todo:
        s = todo.pop()
        for a in AMINO:
            t = step(s, a, positions)
            if t not in seen:
                seen.add(t)
                todo.append(t)
    return len(seen)

peptide = "MANGSWNPTANVSAQ"                      # invented
print(scan(peptide, "N-{P}-[ST]-{P}"))
print([m.start() + 4 for m in re.finditer(r"(?=N[^P][ST][^P])", peptide)])
print(dfa_size("N-{P}-[ST]-{P}"), len(parse_prosite("N-{P}-[ST]-{P}")) + 1)
```

```text
[6, 14]
[6, 14]
9 5
```

The sites NGSW (positions 3-6) and NVSA (11-14) match; NPTA is rejected by `{P}`. The deterministic machine has 9 states against 5 pattern positions: sets of positions are the price of determinism. The third block evaluates $P(x, \pi)$ in the invented HMM:

```python
TRANS = {"L": {"L": 0.9, "H": 0.1}, "H": {"H": 0.8, "L": 0.2}}            # invented
EMIT = {"L": {"A": 0.3, "T": 0.3, "C": 0.2, "G": 0.2},
        "H": {"A": 0.15, "T": 0.15, "C": 0.35, "G": 0.35}}
START = {"L": 0.5, "H": 0.5}

def joint_probability(path, seq):
    p = START[path[0]] * EMIT[path[0]][seq[0]]
    for (k, l), b in zip(zip(path, path[1:]), seq[1:]):
        p *= TRANS[k][l] * EMIT[l][b]
    return p

print(round(joint_probability("HHL", "GCA"), 6), round(joint_probability("LLL", "GCA"), 6))
```

```text
0.00294 0.00486
```

For `GCA`, the path HHL gives $0.5 \times 0.35 \times 0.8 \times 0.35 \times 0.2 \times 0.3 = 0.00294$ and LLL gives 0.00486: the same sequence is explained by every path, with different probabilities, and decoding means finding the most probable one.

## Worked example

> [!example] Running the `ATA` automaton on `GATATACATAT` (invented)
> 1. **Table** (non-zero entries): $\delta(0, A) = 1$; $\delta(1, A) = 1$, $\delta(1, T) = 2$; $\delta(2, A) = 3$; $\delta(3, A) = 1$, $\delta(3, T) = 2$. For example $\delta(3, T)$: after `ATA` + `T` = `ATAT`, the longest prefix of `ATA` that is a suffix is `AT`, so 2.
> 2. **Run**: states after each letter G, A, T, A, T, A, C, A, T, A, T: 0, 1, 2, **3**, 2, **3**, 0, 1, 2, **3**, 2.
> 3. **Matches**: state 3 is reached after letters 4, 6 and 10, so occurrences start at 2, 4 and 8. The occurrences at 2 and 4 overlap on the A at position 4, found because $\delta(3, T) = 2$ instead of 0.
> 4. **Invariant check**: after letter 5 (`GATAT`), the state is 2 and indeed `AT` is the longest prefix of `ATA` ending there. After letter 7 (`C`), no prefix fits: state 0.
> 5. **Cost**: 11 letters, 11 lookups; a naive matcher would compare the pattern at each of 9 offsets.

## Common misconceptions

> [!warning] "A state machine must have finitely many states"
> Finite automata do; state machines in general do not. The grid robot has infinitely many states, and the invariant principle is precisely the tool that works without listing them.[^lehman]

> [!warning] "The automaton restarts at state 0 after a mismatch or a match"
> Restarting loses overlapping occurrences: after `ATA`, the final A is already a prefix of the next match. The transition function records how much of the pattern is still matched; dropping to 0 on every mismatch is the bug of naive streaming matchers.

> [!warning] "A PROSITE match is a functional site"
> A pattern describes a necessary sequence context, not sufficient evidence: PS00001 matches very often by chance, and folding also controls glycosylation.[^prosite] Treat hits as candidates, and see [[Sequence Motif]] for expected chance occurrences.

> [!warning] "The states of an HMM are observed"
> Only the emitted symbols are observed; the state path is hidden and must be inferred, which is why the same sequence has many possible paths with different probabilities.[^durbin3]

## Exercises

> [!question] Exercise 1 (L2)
> A machine starts at $(0, 0)$ and moves $(x, y) \to (x + 1, y + 2)$ or $(x, y) \to (x + 2, y + 1)$. Can it reach $(5, 5)$? $(4, 5)$? Prove your answers with an invariant.

> [!success]- Solution
> Each move adds 3 to $x + y$, so "$x + y \equiv 0 \pmod 3$" holds at the start and is preserved: it holds in every reachable state. $(5, 5)$ has $x + y = 10 \equiv 1$: unreachable. $(4, 5)$ has $9 \equiv 0$, so the invariant does not exclude it, and indeed $(0,0) \to (1,2) \to (2,4) \to (4,5)$ reaches it. An invariant proves impossibility; reachability needs an explicit execution.

> [!question] Exercise 2 (L2)
> Build the matching automaton for the pattern `GAG` over {A, C, G, T} by hand (non-zero transitions only), then run it on `GAGAGTGAG` and list the match start positions.

> [!success]- Solution
> $\delta(0, G) = 1$; $\delta(1, A) = 2$, $\delta(1, G) = 1$; $\delta(2, G) = 3$; $\delta(3, A) = 2$ (`GAGA` ends with `GA`), $\delta(3, G) = 1$. Run: G 1, A 2, G **3**, A 2, G **3**, T 0, G 1, A 2, G **3**. Matches end at 3, 5 and 9, so they start at 1, 3 and 7; the first two overlap. `find_all("GAGAGTGAG", "GAG")` returns `[1, 3, 7]`.

> [!question] Exercise 3 (L2)
> Translate PS00001, `N-{P}-[ST]-{P}`, into a Python regular expression and decide by hand which of these invented peptides contain a match: `NGTA`, `NPTA`, `NASP`, `QNSSL`.

> [!success]- Solution
> `N[^P][ST][^P]`. `NGTA`: N, G (not P), T, A (not P): match. `NPTA`: P in position 2: no. `NASP`: P in position 4: no. `QNSSL`: the window `NSSL` matches (N, S, S, L). Use a lookahead, `(?=N[^P][ST][^P])`, to report overlapping sites with `re.finditer`.

> [!question] Exercise 4 (L3, Python)
> Using the PROSITE functions above, scan the invented peptide `MKCAACHHCPPPC` for the variable-length pattern `C-x(2,3)-C`. Compare with `re` and count the states of the deterministic automaton.

> [!success]- Solution
> ```python
> print(scan("MKCAACHHCPPPC", "C-x(2,3)-C"))
> print([m.start() for m in re.finditer(r"(?=C.{2,3}C)", "MKCAACHHCPPPC")])
> print(dfa_size("C-x(2,3)-C"))
> ```
> Output: `[6, 9, 13]`, `[2, 5, 8]`, `16`. The automaton reports end positions (6, 9, 13), `re` reports 0-based starts (2, 5, 8, i.e. cysteines 3, 6, 9): the same three sites C3-C6, C6-C9 and C9-C13, the last with a gap of 3. The optional position adds states: 16 sets for 5 positions.

> [!question] Exercise 5 (L3)
> Adapt the pigeonhole argument to show that no finite automaton over {A, C, G, U} accepts exactly the strings $w\, \overline{w}$, where $\overline{w}$ is the reverse complement of $w$ (perfect hairpin stems without loop).

> [!success]- Solution
> Suppose $M$ has $s$ states. Among the $4^{s}$ strings $w$ of length $s$ (more than $s$ of them), two different ones, $w_1 \ne w_2$, lead $M$ to the same state. Then $w_1 \overline{w_1}$ and $w_2 \overline{w_1}$ end in the same state; the first is in the language, the second is not (its second half is not the reverse complement of its first half, since $\overline{\cdot}$ is a bijection and $w_1 \ne w_2$). So $M$ accepts both or rejects both: contradiction. Hairpins need a stack, hence context-free grammars.[^durbin9]

> [!question] Exercise 6 (L3)
> Design, as a product of two machines, an automaton that reads DNA from position 1 and enters an accepting state exactly when a stop codon (`TAA`, `TAG`, `TGA`) ends at a position $\equiv 0 \pmod 3$, i.e. in frame 1. How many states does the product need? For the HMM above, how many state paths does a sequence of length 30 have, and why does that call for dynamic programming?

> [!success]- Solution
> Machine 1 is the frame counter (3 states). Machine 2 remembers the last two bases read (16 states, plus states for the first one or two letters). The product state $(f, xy)$ accepts when reading base $z$ in frame state $f = 2$ (the third base of a codon) with $xyz$ a stop codon; at most $3 \times 21 = 63$ states, fewer if one only stores what matters (T, TA, TG). For the two-state HMM, a sequence of length 30 has $2^{30} \approx 1.07 \times 10^9$ paths, each with its own $P(x, \pi)$ (e.g. 0.00294 for HHL against 0.00486 for LLL on `GCA`). Enumerating them is hopeless for real lengths; the [[Viterbi Algorithm]] finds the best path in $O(LK^2)$ by dynamic programming over the state diagram.

## Mastery checklist

- [ ] 1 Recognized: I can define a state machine, an execution, a finite automaton and an HMM state diagram.
- [ ] 2 Understood: I can state and prove the invariant principle and use it to prove unreachability, and explain the matching-automaton invariant.
- [ ] 3 Practiced: I can build matching automata and PROSITE pattern automata in Python and verify them against brute force or `re`.
- [ ] 4 Applied: I scanned a real proteome with a PROSITE pattern or a genome with a matching automaton in [[05-sequence-search]] and compared the run time with naive matching.
- [ ] 5 Explained: I can explain the link between automata, KMP and regular expressions, what finite memory cannot recognize (RNA stems), and how an HMM state diagram encodes a biological model.

## References

[^lehman]: [[Mathematics for Computer Science (Lehman)]], 2017 revision, state machines: states and transitions, executions and reachable states, the invariant principle (the diagonally moving robot), partial correctness and termination.
[^mcs]: [[MIT 6.042J - Mathematics for Computer Science]], state machines in the discrete structures third.
[^clrs32]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), ch. 32 "String Matching": finite automata, the string-matching automaton and its suffix function, linear-time scanning, and the Knuth-Morris-Pratt prefix function.
[^prosite]: [[PROSITE]], user manual and ScanProsite documentation (pattern syntax), entry PS00001 ASN_GLYCOSYLATION and its documentation PDOC00001.
[^durbin3]: [[Biological Sequence Analysis (Durbin)]], ch. 3 "Markov chains and hidden Markov models" (states, transition and emission probabilities, the hidden state path, the joint probability of a sequence and a path, the CpG-island model).
[^durbin9]: [[Biological Sequence Analysis (Durbin)]], ch. 9 "Transformational grammars" and ch. 10 "RNA structure analysis" (grammars beyond regular languages for RNA base pairing).
