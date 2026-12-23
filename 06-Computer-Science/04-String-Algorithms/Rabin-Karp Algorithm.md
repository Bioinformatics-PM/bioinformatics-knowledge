---
aliases:
  - Rabin-Karp
  - Karp-Rabin Algorithm
  - Karp-Rabin Fingerprint Method
  - Fingerprint String Matching
  - Algorithme de Rabin-Karp
tags:
  - type/algorithm
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Exact Pattern Matching]]"
  - "[[Rolling Hash]]"
  - "[[Hash Function]]"
  - "[[Modular Arithmetic]]"
  - "[[Big O Notation]]"
related:
  - "[[Randomized Algorithm]]"
  - "[[Knuth-Morris-Pratt Algorithm]]"
  - "[[Z-Algorithm]]"
  - "[[Aho-Corasick Algorithm]]"
  - "[[K-mer]]"
  - "[[Inverted Index]]"
  - "[[Minimizer]]"
  - "[[Pigeonhole Principle]]"
projects:
  - "[[05-sequence-search]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Introduction to Algorithms (Cormen)]]"
  - "[[Karp 1987 - Efficient Randomized Pattern-Matching Algorithms]]"
  - "[[Algorithms on Strings, Trees, and Sequences (Gusfield)]]"
  - "[[Nurk 2022 - The Complete Sequence of a Human Genome]]"
---

# Rabin-Karp Algorithm

> [!abstract]
> Rabin-Karp finds a pattern by comparing numbers instead of strings: it computes a fingerprint of the pattern once, slides a [[Rolling Hash|rolling hash]] along the text in $O(1)$ per position, and checks letter by letter only the windows whose fingerprint matches; with a random fingerprint the expected number of false candidates is bounded by $(n - m + 1)(m - 1)/q$, so a 61-bit prime makes them negligible even on a human genome.

## Problem

- **Input**: a text $T$ of length $n$ and a pattern $P$ of length $m$ over an alphabet encoded as integers (DNA: A = 0, C = 1, G = 2, T = 3), a base $B$ and a prime modulus $q$.
- **Output**: every shift $i$ with $T[i..i+m) = P$, overlapping occurrences included, exactly as in [[Exact Pattern Matching]].
- **Biological use**: searching a genome for one pattern or for a **set of patterns of the same length** (primers, barcodes, the $k$-mers of a read) in one pass, by storing their fingerprints in a hash set; the same fingerprint machinery hashes every [[K-mer]] of a sequence for indexes, sketches and [[Minimizer|minimizers]] ([[05-sequence-search]]).

## Intuition

Comparing two strings of length $m$ costs up to $m$ operations; comparing two machine integers costs one. Karp and Rabin represent each string by a short **fingerprint** and compare fingerprints instead.[^karp87] Equal strings always have equal fingerprints, so no occurrence is missed. Different strings can collide, so a fingerprint match is only a **candidate**: verifying it costs $m$ comparisons, and a candidate that fails verification is a **spurious hit**.[^clrs32] The whole design problem is to make spurious hits rare, and the whole trick is that the fingerprint of the next window follows from the current one in constant time ([[Rolling Hash]]).

```mermaid
flowchart LR
    P["Fingerprint of P<br/>(once, O(m))"] --> C{"h(window) = h(P)?"}
    W["Window T[i..i+m)<br/>rolled in O(1)"] --> C
    C -- no --> N["next shift"]
    C -- yes --> V{"T[i..i+m) = P?<br/>(O(m) check)"}
    V -- yes --> R["report i"]
    V -- no --> S["spurious hit:<br/>m comparisons, no output"]
    N --> W
    R --> N
    S --> N
```

## Mathematical formulation

**Fingerprint.** For a string $x = x_0 \dots x_{m-1}$ with letter codes $x_j$,

$$h(x) = \Big(\sum_{j=0}^{m-1} x_j\, B^{\,m-1-j}\Big) \bmod q,$$

the value of $x$ read as a number in base $B$, reduced modulo $q$ ([[Modular Arithmetic]]). Horner's rule computes it in $O(m)$; the window update $h_{i+1} = \big((h_i - T[i]\, B^{m-1}) B + T[i+m]\big) \bmod q$ is derived in [[Rolling Hash]].

> [!tip] In plain words
> Read the letters as the digits of a number written in base $B$, then keep only the remainder after dividing by $q$. With digits 2, 7, 5, base 10 and $q = 13$: 275 is $21 \times 13 + 2$, so the fingerprint is 2.

**No false negatives.** $T[i..i+m) = P \Rightarrow h_i = h(P)$, so filtering on fingerprints never loses an occurrence.

**Exact fingerprints for short DNA patterns.** With $B = 4$, $h$ before reduction is the 2-bit encoding of the string, an injective map $\Sigma^m \to [0, 4^m)$ ([[K-mer#Mathematical representation]]). If $q > 4^m$, nothing is reduced and there are no collisions at all: with $q = 2^{61} - 1$, every DNA pattern of length $m \le 30$ is matched without a single spurious hit.

**Bounding spurious hits, random base.** Let $q$ be prime and $B$ drawn uniformly from $\mathbb{Z}_q$. For two different strings $x \neq y$ of length $m$,

$$h(x) - h(y) \equiv D(B) = \sum_{j=0}^{m-1} (x_j - y_j)\, B^{\,m-1-j} \pmod q,$$

a nonzero polynomial in $B$ of degree at most $m - 1$ over the field $\mathbb{Z}_q$ (where the strings differ, the coefficient stays nonzero modulo $q$ as soon as $q$ exceeds the alphabet size). It has at most $m - 1$ roots, so $\Pr[h(x) = h(y)] \le (m - 1)/q$ ([[Randomized Algorithm#Monte Carlo: one-sided error and amplification]]). Summing over the at most $n - m + 1$ non-matching windows (linearity of [[Expected Value|expectation]]),

$$\mathbb{E}[\text{spurious hits}] \le \frac{(n - m + 1)(m - 1)}{q}.$$

> [!tip] In plain words
> Subtract the two fingerprints: positions with equal letters cancel, and the others form a polynomial in $B$. The two strings collide only if the $B$ drawn makes it equal to 0 modulo $q$, and few values of $B$ do.
>
> The number of windows that could fool the test, times the largest chance that one of them does. With 1,000 windows, a pattern of 11 letters and $q$ near a million, at most about 0.01 false alarm is expected.

The guarantee holds for **every** text, because the randomness is in $B$, not in the data. Karp and Rabin randomize differently, by choosing the prime modulus at random; the conclusion is the same kind of bound.[^karp87][^gusfield]

**Heuristic bound.** If fingerprints of different windows behaved like independent uniform values, each would collide with probability $1/q$, giving about $(n - m + 1)/q$ spurious hits; CLRS uses this model to obtain an expected matching time of $O(n) + O(m(v + n/q))$ for $v$ valid shifts.[^clrs32] The measurements below follow it closely on random DNA.

**Cost of false positives.** Each spurious hit costs at most $m$ comparisons, so the expected total time is

$$O\big(n + m + m \cdot \mathrm{occ} + m \cdot \mathbb{E}[\text{spurious}]\big),$$

where $\mathrm{occ}$ is the number of true occurrences. Choosing $q \ge nm$ makes the last term $O(m)$: expected time $O(n + m + m \cdot \mathrm{occ})$.

> [!tip] In plain words
> Four costs add up: rolling the fingerprint along the text ($n$), preparing the pattern ($m$), checking each true occurrence letter by letter, and checking each false alarm the same way. A large $q$ makes the last one negligible.

## Algorithm

```text
RABIN-KARP(T, P, B, q)                   // n = |T|, m = |P|, 1 <= m <= n, q prime
1  high = B^(m-1) mod q                  // weight of the leftmost letter of a window
2  hp = ht = 0
3  for j = 0 to m - 1                    // Horner's rule, O(m)
4      hp = (hp * B + P[j]) mod q
5      ht = (ht * B + T[j]) mod q
6  for i = 0 to n - m
7      if ht = hp and T[i .. i+m) = P    // filter, then verify (Las Vegas)
8          report i
9      if i < n - m                      // roll: remove T[i], append T[i+m]
10         ht = ((ht - T[i] * high) * B + T[i + m]) mod q
```

Dropping the verification of line 7 gives a **Monte Carlo** matcher: $O(n + m)$ time in the worst case, but each reported shift is wrong with a probability bounded as above ([[Randomized Algorithm]]).

## Complexity

| | Time | Space |
|---|---|---|
| Rabin-Karp with verification, worst case | $\Theta((n - m + 1)\, m)$[^clrs32] | $O(1)$ beyond the output[^karp87] |
| Rabin-Karp, expected, random fingerprint, $q \ge nm$ | $O(n + m + m \cdot \mathrm{occ})$ | $O(1)$ |
| Monte Carlo (no verification) | $O(n + m)$ worst case, error $\le n(m-1)/q$ | $O(1)$ |
| $r$ patterns of one length, fingerprints in a hash set | $O(n + rm)$ expected, plus verification | $O(r)$ |
| [[Knuth-Morris-Pratt Algorithm]], [[Z-Algorithm]] | $O(n + m)$ worst case, deterministic | $O(m)$ |
| [[Aho-Corasick Algorithm]], patterns of any lengths | $O(n + \text{total length} + \mathrm{occ})$ | $O(\text{total length})$ |

The worst case is reached by output, not by bad luck: in $T = A^n$ with $P = A^m$, every window is an occurrence and must be verified. Without verification, the same input costs $O(n + m)$.

## Implementation

```python
import random

ENC = {"A": 0, "C": 1, "G": 2, "T": 3}
MERSENNE61 = (1 << 61) - 1

def rabin_karp(text, pattern, base=4, q=MERSENNE61, verify=True):
    """Start of every occurrence of pattern in text, found by comparing rolling fingerprints.
    Returns (hits, spurious): with verify=False every fingerprint match is reported (Monte Carlo)."""
    n, m = len(text), len(pattern)
    if m == 0 or m > n:
        return [], 0
    high = pow(base, m - 1, q)                  # weight of the leftmost character of a window
    hp = ht = 0
    for j in range(m):                          # Horner's rule: fingerprints of P and of T[0..m)
        hp = (hp * base + ENC[pattern[j]]) % q
        ht = (ht * base + ENC[text[j]]) % q
    hits, spurious = [], 0
    for i in range(n - m + 1):
        if ht == hp:
            if not verify or text[i:i + m] == pattern:   # verification: O(m) per candidate
                hits.append(i)
            else:
                spurious += 1                   # equal fingerprints, different strings
        if i + m < n:                           # roll the window: drop T[i], append T[i+m]
            ht = ((ht - ENC[text[i]] * high) * base + ENC[text[i + m]]) % q
    return hits, spurious

def naive_matches(text, pattern):
    m = len(pattern)
    return [i for i in range(len(text) - m + 1) if text[i:i + m] == pattern]

# Spurious hits versus modulus on simulated uniform DNA (base 4, so 4^12 < 2^61 - 1)
random.seed(0)
n, m = 200_000, 12
dna = "".join(random.choices("ACGT", k=n))
pat = dna[123_456:123_456 + m]
truth = naive_matches(dna, pat)
for q in (101, 1009, 10007, MERSENNE61):
    hits, spur = rabin_karp(dna, pat, 4, q)
    assert hits == truth
    print(q, len(hits), spur, round((n - m + 1 - len(hits)) / q, 1))

# Pitfall: modulus 2^64 with base 4 keeps only the last 32 bases of a window
m = 40
suffix32 = "".join(random.choices("ACGT", k=32))
P = "A" * 8 + suffix32
repeat = "".join(random.choices("ACGT", k=8)) + suffix32   # same last 32 bases, different start
T = "".join(random.choice([repeat, "".join(random.choices("ACGT", k=40))]) for _ in range(500))
for name, q in (("2^64", 1 << 64), ("2^61-1", MERSENNE61)):
    hits, spur = rabin_karp(T, P, 4, q)
    print(name, len(hits), spur)

# Human scale: G = 3.055e9 windows, m = 100, q = 2^61 - 1
G, mm = 3.055e9, 100
print(f"{G / MERSENNE61:.1e} {G * (mm - 1) / MERSENNE61:.1e}")
```

```text
101 1 1884 1980.1
1009 1 195 198.2
10007 1 18 20.0
2305843009213693951 1 0 0.0
2^64 0 237
2^61-1 0 0
1.3e-09 1.3e-07
```

What the output shows:

- **Spurious hits scale as $1/q$.** On 200,000 simulated bases, $q = 101$ produces 1,884 spurious hits against about 1,980 predicted by the heuristic $(n - m + 1)/q$; each multiplication of $q$ by 10 divides them by about 10. With $q = 2^{61} - 1 > 4^{12}$, fingerprints are exact and there are none. All four runs return the same single occurrence as the naive oracle.
- **A power-of-two modulus is a trap.** Reducing modulo $2^{64}$ (free with unsigned overflow) with $B = 4 = 2^2$ keeps only the low 64 bits, that is, the last 32 bases: the 237 windows that share their last 32 bases with the 40-base pattern all collide. Repeats in genomes create exactly this situation. A prime modulus (or an odd random base) removes it.
- **Human scale.** For the $3.055 \times 10^9$ windows of the T2T-CHM13 genome[^nurk] and $m = 100$, the expected number of spurious hits with $q = 2^{61} - 1$ is $1.3 \times 10^{-9}$ under the heuristic model and at most $1.3 \times 10^{-7}$ under the rigorous random-base bound: verification almost never runs for nothing.

## Worked example

> [!example] One true pair of hits and one spurious hit (invented text)
> $T = $ `CGATACGTAGAT` ($n = 12$), $P = $ `GAT` ($m = 3$), $B = 4$, $q = 11$ (deliberately tiny).
>
> 1. **Pattern fingerprint.** $h(\texttt{GAT}) = (2 \cdot 16 + 0 \cdot 4 + 3) \bmod 11 = 35 \bmod 11 = 2$.
> 2. **First window.** $h(\texttt{CGA}) = (16 + 8 + 0) \bmod 11 = 24 \bmod 11 = 2$.
> 3. **Rolling.** $B^{m-1} \bmod q = 16 \bmod 11 = 5$. From `CGA` to `GAT`: $((2 - 1 \cdot 5) \cdot 4 + 3) \bmod 11 = -9 \bmod 11 = 2$, the same as computing $h(\texttt{GAT})$ directly.
> 4. **All windows.**
>
> | $i$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
> |---|---|---|---|---|---|---|---|---|---|---|
> | window | CGA | GAT | ATA | TAC | ACG | CGT | GTA | TAG | AGA | GAT |
> | $h$ | **2** | **2** | 1 | 5 | 6 | 5 | 0 | 6 | 8 | **2** |
>
> 5. **Verification.** Shifts 0, 1 and 9 are candidates. Shift 0 compares `CGA` with `GAT` and fails at the first letter: a spurious hit. Shifts 1 and 9 are occurrences. Output $\{1, 9\}$, as the naive algorithm gives, after 3 verifications instead of 10 full comparisons.

## Limitations

> [!warning] "Equal fingerprints mean equal strings"
> Only the converse holds. With a Monte Carlo matcher, the error probability must be stated and bounded; with verification, correctness is certain and only the running time depends on luck.

> [!warning] "Any modulus will do"
> A fixed, public pair $(B, q)$ can be attacked: by the [[Pigeonhole Principle]] there are only $q$ fingerprints for $4^m$ strings, and an adversarial or merely repetitive text can be full of collisions (Exercise 4). A power of two shares factors with $B = 4$ and discards the start of each window. Use a large prime and a random base.

- **No worst-case guarantee.** Verification of many true occurrences, or of many collisions, makes the method $\Theta(nm)$; [[Knuth-Morris-Pratt Algorithm]] and [[Z-Algorithm]] are deterministic $O(n + m)$.
- **One length at a time.** A set of patterns of different lengths needs one rolling window per length; [[Aho-Corasick Algorithm]] handles any set in one automaton.
- **Strands.** Reverse-complement matches need the fingerprint of $\mathrm{rc}(P)$ in the set, or canonical fingerprints ([[Rolling Hash]], [[Reverse Complement]]).

## Variants and successors

- **Multi-pattern Rabin-Karp**: store the fingerprints of $r$ same-length patterns in a hash set and roll one window over the text (Exercise 3).
- **Fingerprints of every k-mer**: the same rolling computation feeds [[Inverted Index|k-mer indexes]], [[MinHash]] sketches and [[Minimizer|minimizer]] selection, where no verification is needed because the hash is only used to sample or to bucket.
- **Substring equality in $O(1)$**: storing prefix fingerprints $h(T[0..i))$ lets any two substrings be compared in constant time with high probability, a building block for randomized suffix sorting and [[Longest Common Prefix Array|longest common prefix]] queries.

## Exercises

> [!question] Exercise 1 (L2)
> With $B = 4$, $q = 11$ and the window fingerprints of the worked example, list the candidates, the occurrences and the spurious hits of $P = $ `TAG` in $T = $ `CGATACGTAGAT`.

> [!success]- Solution
> $h(\texttt{TAG}) = (3 \cdot 16 + 0 + 2) \bmod 11 = 50 \bmod 11 = 6$. The table gives $h = 6$ at shifts 4 (`ACG`) and 7 (`TAG`). Verification rejects shift 4 (spurious) and accepts shift 7: output $\{7\}$.

> [!question] Exercise 2 (L2)
> (a) For a random base and prime $q$, how large must $q$ be for the expected number of spurious hits to be at most 1 when searching a 100-base pattern in the $3.055 \times 10^9$-base human genome? Does it fit in 64 bits? (b) Why can a DNA pattern of length 30 never produce a spurious hit with $B = 4$ and $q = 2^{61} - 1$?

> [!success]- Solution
> (a) Need $(n - m + 1)(m - 1)/q \le 1$, so $q \ge 3.055 \times 10^9 \times 99 \approx 3.0 \times 10^{11}$, about $2^{38.2}$: a 39-bit prime suffices, and products of two such residues still fit in 64-bit arithmetic only if $q < 2^{32}$, which is why implementations use 128-bit products or Mersenne-prime tricks for $q = 2^{61} - 1$. (b) $4^{30} = 2^{60} < 2^{61} - 1$: the unreduced fingerprint, the 2-bit encoding of the 30-mer, is already smaller than $q$, so $h$ is injective on 30-mers.

> [!question] Exercise 3 (L2, Python)
> Extend `rabin_karp` to a set of patterns of the same length, then use it to search three invented 20-base primers planted in a simulated 50-kb genome, and check against the naive search.

> [!success]- Solution
> ```python
> def rabin_karp_set(text, patterns, base=4, q=MERSENNE61):
>     """All (shift, pattern) occurrences of same-length patterns, one pass over the text."""
>     m = len(patterns[0]); assert all(len(p) == m for p in patterns)
>     table = {}
>     for p in patterns:
>         h = 0
>         for c in p: h = (h * base + ENC[c]) % q
>         table.setdefault(h, []).append(p)       # several patterns may share a fingerprint
>     high, h, hits = pow(base, m - 1, q), 0, []
>     for j in range(m): h = (h * base + ENC[text[j]]) % q
>     for i in range(len(text) - m + 1):
>         for p in table.get(h, ()):
>             if text[i:i + m] == p:
>                 hits.append((i, p))
>         if i + m < len(text):
>             h = ((h - ENC[text[i]] * high) * base + ENC[text[i + m]]) % q
>     return hits
>
> primers = ["GATTACAGATTACAGGCTTA", "CCGTAGGCTAAGCTTGACCA", "TTGACGGATCCAAGTTCGAT"]  # invented
> genome = list("".join(random.choices("ACGT", k=50_000)))
> for pos, p in [(1000, primers[0]), (20_000, primers[1]), (33_333, primers[0])]:
>     genome[pos:pos + 20] = p
> genome = "".join(genome)
> res = rabin_karp_set(genome, primers)
> print(res == sorted((i, p) for p in primers for i in naive_matches(genome, p)),
>       [(i, primers.index(p)) for i, p in res])
> ```
> Output (run after the Implementation block): `True [(1000, 0), (20000, 1), (33333, 0)]`. One pass finds the three planted sites; the cost per shift is one dictionary lookup whatever the number of primers. Adding `reverse_complement(p)` for each primer to the set searches both strands in the same pass.

> [!question] Exercise 4 (L3, Python)
> With the fixed public parameters $(B, q) = (4, 101)$, find an 8-mer that collides with `ACGTACGT`, build a text of 2,000 copies of it, and count the spurious hits when searching `ACGTACGT`. Then repeat with three random bases. What do you conclude?

> [!success]- Solution
> ```python
> from itertools import product
> def fp(s, B=4, q=101):
>     h = 0
>     for c in s: h = (h * B + ENC[c]) % q
>     return h
> x = "ACGTACGT"
> y = next("".join(t) for t in product("ACGT", repeat=8) if "".join(t) != x and fp("".join(t)) == fp(x))
> adv = y * 2000
> print(y, fp(x), len(adv), rabin_karp(adv, x, 4, 101))
> random.seed(5)
> for _ in range(3):
>     b = random.randrange(2, 100)
>     print(b, rabin_karp(adv, x, b, 101)[1])
> ```
> ```text
> AAAACACT 71 16000 ([], 2000)
> 81 0
> 34 0
> 96 1999
> ```
> With 65,536 8-mers and 101 fingerprints, collisions must exist (pigeonhole), and a fixed function lets anyone, or any repeat, exploit one: all 2,000 aligned copies of `AAAACACT` become spurious hits. A random base changes which strings collide. The text contains only 8 distinct windows (the rotations of `AAAACACT`), and each collides with `ACGTACGT` for at most 7 of the 101 bases, so a random base is safe with probability at least $1 - 8 \cdot 7/101 \approx 0.45$ by the union bound. Bases 81 and 34 give no spurious hit; base 96 makes the rotation `AACACTAA` (offset 2 in each copy) collide, 1,999 windows. Small $q$ makes the guarantee weak; with $q = 2^{61} - 1$ the bound becomes $56/2^{61} \approx 2 \times 10^{-17}$.

> [!question] Exercise 5 (L3, Python)
> For $q = 1009$ and 200 random pairs of distinct 50-mers, count for each pair the bases $B \in \mathbb{Z}_q$ that make the fingerprints collide. Compare the mean and the maximum with the bound $m - 1 = 49$.

> [!success]- Solution
> ```python
> q, m = 1009, 50
> random.seed(3)
> roots = []
> for _ in range(200):
>     X = "".join(random.choices("ACGT", k=m)); Y = "".join(random.choices("ACGT", k=m))
>     if X == Y: continue
>     cnt = 0
>     for b in range(q):
>         hX = hY = 0
>         for cx, cy in zip(X, Y):
>             hX = (hX * b + ENC[cx]) % q; hY = (hY * b + ENC[cy]) % q
>         cnt += hX == hY
>     roots.append(cnt)
> print(len(roots), sum(roots) / len(roots), max(roots))   # 200 1.355 6
> ```
> A difference polynomial of degree 49 has on average about 1.4 roots in $\mathbb{Z}_{1009}$ and at most 6 here, far below 49: the bound $(m-1)/q = 0.049$ is a worst case, while the typical collision probability is close to $1/q \approx 0.001$, which is why the heuristic model matches the measurements. The rigorous bound is what you can promise for every input; the heuristic is what you observe on typical inputs.

## Mastery checklist

- [ ] 1 Recognized: I can state what a fingerprint is, why fingerprint filtering never misses an occurrence, and what a spurious hit is.
- [ ] 2 Understood: I can derive the bound $(n - m + 1)(m - 1)/q$ from the roots of the difference polynomial, and explain why 2-bit fingerprints of DNA k-mers with $k \le 30$ are exact modulo $2^{61} - 1$.
- [ ] 3 Practiced: I can implement Rabin-Karp with and without verification, for one pattern and for a set of same-length patterns, and test it against the naive oracle.
- [ ] 4 Applied: in [[05-sequence-search]], I search primer or barcode sets on both strands of a real genome in one pass and report the number of spurious hits.
- [ ] 5 Explained: I can teach when Rabin-Karp beats deterministic matchers (many same-length patterns, substring fingerprints) and when it does not (worst case, mixed lengths), and why a power-of-two modulus fails on repeats.

## References

[^clrs32]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), ch. 32 "String Matching" (the Rabin-Karp algorithm: fingerprints modulo $q$, spurious hits, worst-case and expected matching time).
[^karp87]: [[Karp 1987 - Efficient Randomized Pattern-Matching Algorithms]], *IBM Journal of Research and Development* 31(2):249-260: fingerprints in place of strings, a constant number of storage locations, essentially real-time operation.
[^gusfield]: [[Algorithms on Strings, Trees, and Sequences (Gusfield)]], treatment of the Karp-Rabin fingerprint method (fingerprints modulo a randomly chosen prime).
[^nurk]: [[Nurk 2022 - The Complete Sequence of a Human Genome]], *Science*: 3.055 Gbp T2T-CHM13 assembly.
