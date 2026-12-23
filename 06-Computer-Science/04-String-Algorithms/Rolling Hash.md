---
aliases:
  - Rolling Hash Function
  - Recursive Hashing
  - Sliding-Window Hash
  - Polynomial Rolling Hash
  - Canonical k-mer Hash
  - Hachage glissant
tags:
  - type/algorithm
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Hash Function]]"
  - "[[Modular Arithmetic]]"
  - "[[K-mer]]"
  - "[[Reverse Complement]]"
related:
  - "[[Rabin-Karp Algorithm]]"
  - "[[Hash Table]]"
  - "[[Inverted Index]]"
  - "[[Minimizer]]"
  - "[[MinHash]]"
  - "[[Bloom Filter]]"
  - "[[GC Content]]"
  - "[[Randomized Algorithm]]"
projects:
  - "[[05-sequence-search]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Introduction to Algorithms (Cormen)]]"
  - "[[Karp 1987 - Efficient Randomized Pattern-Matching Algorithms]]"
  - "[[Mohamadi 2016 - ntHash - Recursive Nucleotide Hashing]]"
  - "[[Roberts 2004 - Reducing Storage Requirements for Biological Sequence Comparison]]"
  - "[[Ondov 2016 - Mash - Fast Genome and Metagenome Distance Estimation Using MinHash]]"
  - "[[Nurk 2022 - The Complete Sequence of a Human Genome]]"
---

# Rolling Hash

> [!abstract]
> A rolling hash computes the hash of every length-$k$ window of a sequence in $O(1)$ per position, by updating the previous window's value with the letter that leaves and the letter that enters, instead of rehashing $k$ letters. Run on DNA with a second, reverse-complement value updated in parallel, it gives a strand-independent (canonical) hash of every k-mer of a genome in $O(n)$.

## Problem

- **Input**: a sequence $s$ of length $n$ over $\{A, C, G, T\}$, a window length $k$, and a hash function $h$ on $k$-letter strings.
- **Output**: $h(s[i..i+k))$ for every $i = 0, \dots, n - k$; for double-stranded DNA, the **canonical** value $H_i$ that is the same for a k-mer and for its [[Reverse Complement]].
- **Cost target**: $O(k)$ for the first window, then $O(1)$ per window, $O(n)$ in total, against $O(nk)$ for hashing each window from scratch.
- **Biological use**: every k-mer-based method hashes all windows of reads or genomes: k-mer counting into a [[Hash Table]] ([[K-mer]]), [[Inverted Index|k-mer indexes]] of a reference ([[05-sequence-search]]), [[Bloom Filter|Bloom filters]], [[Minimizer|minimizers]] and [[MinHash]] sketches; and fingerprint matching in the [[Rabin-Karp Algorithm]], where the rolling update originates.[^clrs32][^karp87]

## Intuition

Consecutive windows share $k - 1$ letters. If the hash is built so that the contribution of each letter can be removed and the others re-weighted cheaply, the next value follows from the current one in a few arithmetic operations. A running sum (the G+C count of a window, [[GC Content#Deeper (L2)]]) is the simplest example: subtract the leaving letter, add the entering one. A polynomial hash adds one twist, the weights shift by one power of the base at each step, and a reverse-complement hash rolls in the opposite direction, because on the other strand the new letter enters at the 5' end.

```mermaid
flowchart LR
  W["window i: F_i and R_i"] --> X["leaving letter x = s[i]<br/>entering letter y = s[i+k]"]
  X --> F["F_(i+1) = (F_i - x B^(k-1)) B + y"]
  X --> R["R_(i+1) = (R_i - comp x) B^(-1) + (comp y) B^(k-1)"]
  F --> H["H_(i+1) = min(F_(i+1), R_(i+1))"]
  R --> H
```

*One step of a canonical polynomial rolling hash (all operations modulo a prime $p$): the forward value gains the new letter at its low end, the reverse-complement value gains the complement of the new letter at its high end.*

## Mathematical formulation

**Encoding.** Letters are coded $c(A) = 0, c(C) = 1, c(G) = 2, c(T) = 3$, so the complement of code $x$ is $\bar{x} = 3 - x$ ([[Reverse Complement#Advanced (L3)]]).

**Forward polynomial hash.** For a window $w = w_0 \dots w_{k-1}$, a prime $p$ and a base $B \in \{2, \dots, p - 1\}$,

$$F(w) = \Big(\sum_{j=0}^{k-1} c(w_j)\, B^{\,k-1-j}\Big) \bmod p .$$

> [!tip] In plain words
> Each letter has a number code, and its weight depends on its place: the last letter counts once, the one before it $B$ times, the one before that $B^2$ times. Add up, and keep the remainder after dividing by $p$, so the value stays small.

Sliding from $w = s[i..i+k)$ to $s[i+1..i+k+1)$, with leaving code $x = c(s_i)$ and entering code $y = c(s_{i+k})$:

$$F_{i+1} = \big((F_i - x\,B^{k-1})\,B + y\big) \bmod p ,$$

valid because reduction modulo $p$ commutes with $+$, $-$ and $\times$ (derivation in [[Modular Arithmetic#Rolling hashes of k-mers]]). $B^{k-1} \bmod p$ is computed once.[^clrs32]

> [!tip] In plain words
> Take out the first letter with its weight, shift the rest one place left by multiplying by $B$, and add the new letter. In base 10, sliding from 275 to 759 along 2759: $(275 - 200) \times 10 + 9 = 759$. The work is the same for any $k$.

**Reverse-complement hash.** The reverse complement of $w$ is $\bar{w}_{k-1} \dots \bar{w}_0$; its forward hash, rewritten with $j$ indexing $w$, is

$$R(w) = F(\mathrm{rc}(w)) = \Big(\sum_{j=0}^{k-1} \overline{c(w_j)}\, B^{\,j}\Big) \bmod p ,$$

ascending powers. Sliding removes the term of weight $B^0$, divides the others by $B$ and adds the new complement with weight $B^{k-1}$:

$$R_{i+1} = \big((R_i - \bar{x})\, B^{-1} + \bar{y}\, B^{k-1}\big) \bmod p ,$$

where $B^{-1}$ is the inverse of $B$ modulo the prime $p$ ([[Modular Arithmetic#Greatest common divisor and inverses]]).

> [!tip] In plain words
> Read backward, the window has its weights the other way round: the first letter counts once, the next $B$ times, and so on. The bar means the code of the complementary base. The window is never actually reversed.
>
> The mirror image of the previous update. Take out the old first letter, whose weight is 1, shift the rest one place right by dividing by $B$, and add the new letter at the heavy end. Modulo $p$, dividing means multiplying by $B^{-1}$.

**Strand symmetry.** Since $\mathrm{rc}(\mathrm{rc}(w)) = w$, $R(\mathrm{rc}(w)) = F(w)$ and $F(\mathrm{rc}(w)) = R(w)$: the pair $\{F, R\}$ is the same for a k-mer and its reverse complement. Any symmetric combination is therefore strand-independent; the usual one is the **canonical hash** $H(w) = \min(F(w), R(w))$.

**Collisions, two different questions.**
- *Is this window equal to that pattern?* For a fixed pair of different k-mers and a random base $B$, $\Pr[F(u) = F(v)] \le (k - 1)/p$: the bound that [[Rabin-Karp Algorithm#Mathematical formulation]] sums over the windows of a text.
- *Are all these k-mers distinct?* With $D$ distinct k-mers hashed into $p$ values, the number of colliding pairs is about $\binom{D}{2}/p$ if values behave uniformly (the birthday computation of [[Hash Function#Advanced (L3)]]). The minimum of two values is **not** uniform: if $F$ and $R$ were independent and uniform on $[0, 1)$, $\min$ would have density $2(1 - u)$, and two such values coincide with probability $\int_0^1 4(1 - u)^2\,du = 4/3$ times the uniform rate. Measured below on a simulated genome: 302 lost k-mers against 310 predicted.

**Exact codes when $k \le 32$.** With $B = 4$ and no reduction, $F$ is the 2-bit packing of the k-mer: injective, $2k \le 64$ bits, updated with a shift and a mask ([[Modular Arithmetic]], [[Reverse Complement#Exercises]]). Collisions are then impossible; a hash is still applied when the packed values must be spread uniformly over table slots (Advanced section).

## Algorithm

```text
CANONICAL-ROLLING-HASH(s, k, B, p)
1  top = B^(k-1) mod p; inv = B^(-1) mod p            // precomputed once
2  F = R = 0
3  for j = 0 to k - 1                                   // first window, O(k)
4      F = (F * B + c(s[j])) mod p
5      R = (R + (3 - c(s[j])) * B^j) mod p
6  output min(F, R)
7  for i = 1 to n - k                                   // every later window, O(1)
8      x = c(s[i-1]); y = c(s[i+k-1])
9      F = ((F - x * top) * B + y) mod p
10     R = ((R - (3 - x)) * inv + (3 - y) * top) mod p
11     output min(F, R)
```

## Complexity

| | Time | Space |
|---|---|---|
| Rolling hash of all windows | $O(k)$ + $O(1)$ per window, $O(n)$ total | $O(1)$ beyond the output |
| Rehashing each window | $O(nk)$ | $O(1)$ |
| Canonical rolling hash | twice the forward cost, still $O(n)$ | $O(1)$ |
| String slicing of each k-mer (`s[i:i+k]`) | $O(nk)$, plus a new string per window | $O(k)$ per window |

## Implementation

```python
import random

CODE = {"A": 0, "C": 1, "G": 2, "T": 3}            # complement of code x is 3 - x
P = (1 << 61) - 1                                  # Mersenne prime modulus

def poly_hash(s: str, B: int, p: int = P) -> int:
    """Horner: sum of code(s[j]) * B**(k-1-j), mod p."""
    h = 0
    for c in s:
        h = (h * B + CODE[c]) % p
    return h

def rc(s: str) -> str:
    return s.translate(str.maketrans("ACGT", "TGCA"))[::-1]

def rolling_canonical(seq: str, k: int, B: int, p: int = P):
    """Yield (i, forward, reverse, canonical) hashes of every k-mer, O(1) per step after the first."""
    top = pow(B, k - 1, p)                         # B^(k-1): weight of the oldest letter
    inv_B = pow(B, -1, p)                          # B^(-1) mod p (p prime)
    f = r = 0
    for j, c in enumerate(seq[:k]):
        f = (f * B + CODE[c]) % p                  # forward: Horner
        r = (r + (3 - CODE[c]) * pow(B, j, p)) % p # reverse complement: ascending powers
    yield 0, f, r, min(f, r)
    for i in range(1, len(seq) - k + 1):
        out, new = CODE[seq[i - 1]], CODE[seq[i + k - 1]]
        f = ((f - out * top) * B + new) % p        # drop the oldest letter, shift, append
        r = ((r - (3 - out)) * inv_B + (3 - new) * top) % p   # drop lowest term, unshift, prepend
        yield i, f, r, min(f, r)

random.seed(16)
B = random.randrange(256, P - 1)                   # random base: the collision bound needs it
seq = "GATTACAGATTACCGATTACA"                      # invented
k = 7
rows = list(rolling_canonical(seq, k, B))
ok = all(f == poly_hash(seq[i:i + k], B) and r == poly_hash(rc(seq[i:i + k]), B) for i, f, r, _ in rows)
print(len(rows), ok)
canon_fwd = sorted(c for *_, c in rows)
canon_rev = sorted(c for *_, c in rolling_canonical(rc(seq), k, B))
print(canon_fwd == canon_rev)

random.seed(17)
genome = "".join(random.choices("ACGT", k=1_000_000))   # simulated, uniform i.i.d.
k = 21
exact = {min(genome[i:i + k], rc(genome[i:i + k])) for i in range(len(genome) - k + 1)}
D = len(exact)
for p in (P, (1 << 31) - 1):
    hashes = {c for *_, c in rolling_canonical(genome, k, B % p, p)}
    print(f"p = 2^{p.bit_length()}-1: {D} distinct canonical 21-mers, {len(hashes)} distinct hashes,"
          f" lost {D - len(hashes)}; uniform model {D * (D - 1) / 2 / p:.0f}, min model {D * (D - 1) / 2 / p * 4 / 3:.0f}")
```

```text
15 True
True
p = 2^61-1: 999980 distinct canonical 21-mers, 999980 distinct hashes, lost 0; uniform model 0, min model 0
p = 2^31-1: 999980 distinct canonical 21-mers, 999678 distinct hashes, lost 302; uniform model 233, min model 310
```

What the output shows:

- **The rolling values are exact.** All 15 forward and reverse values equal the hashes recomputed from scratch on the slice and on its reverse complement.
- **Strand independence.** The multiset of canonical hashes of the sequence equals that of its reverse complement: a read from either strand produces the same canonical k-mers.
- **Collisions are a modulus choice.** On a simulated 1-Mb genome, a 61-bit modulus keeps all 999,980 distinct canonical 21-mers apart. A 31-bit modulus merges 302 of them, matching the $4/3$ correction for the minimum (310), not the uniform model (233). For counting, a merged pair means two k-mers silently share one counter.

## Worked example

> [!example] Canonical hashes of the 3-mers of `GATTACA` by hand ($B = 4$, $p = 13$, toy parameters)
> $B^{k-1} = 16 \equiv 3$ and $B^{-1} \equiv 10 \pmod{13}$ since $4 \times 10 = 40 = 3 \times 13 + 1$.
>
> 1. **First window** `GAT` = codes $(2, 0, 3)$: $F = 2 \cdot 16 + 0 \cdot 4 + 3 = 35 \equiv 9$. Its reverse complement is `ATC`: $R = \bar{2} \cdot 1 + \bar{0} \cdot 4 + \bar{3} \cdot 16 = 1 + 12 + 0 = 13 \equiv 0$. Canonical $H_0 = 0$.
> 2. **Roll to `ATT`**: leaving $x = 2$ (`G`), entering $y = 3$ (`T`). $F_1 = ((9 - 2 \cdot 3) \cdot 4 + 3) \bmod 13 = 15 \bmod 13 = 2$. $R_1 = ((0 - \bar{2}) \cdot 10 + \bar{3} \cdot 3) \bmod 13 = (-10 + 0) \bmod 13 = 3$, the hash of `AAT` $= \mathrm{rc}(\texttt{ATT})$: $0 + 0 + 3 = 3$. $H_1 = 2$.
> 3. **The rest**, rolled the same way (checked with `rolling_canonical(s, 3, 4, 13)`):
>
> | $i$ | k-mer | $F$ | rc | $R$ | $H$ |
> |---:|---|---:|---|---:|---:|
> | 0 | `GAT` | 9 | `ATC` | 0 | 0 |
> | 1 | `ATT` | 2 | `AAT` | 3 | 2 |
> | 2 | `TTA` | 8 | `TAA` | 9 | 8 |
> | 3 | `TAC` | 10 | `GTA` | 5 | 5 |
> | 4 | `ACA` | 4 | `TGT` | 7 | 4 |
>
> With $p = 13$ there are only 13 possible values for 64 possible 3-mers: collisions are certain (`GAT` and `TAA` both give 9). Real parameters use $p = 2^{61} - 1$ and a random $B$.

## Limitations

> [!warning] "The canonical hash is the hash of the canonical k-mer"
> $\min(F(w), R(w))$ picks the smaller **number**, which is in general not the hash of the lexicographically smaller **string** $\min(w, \mathrm{rc}(w))$: they differ for 493 of 1000 random 11-mers (Exercise 2). Both are strand-independent, which is all a counter or an index needs, but two tools, or two versions of one tool, that mix the conventions will not agree on which k-mers are "the same", and sketches built with different conventions cannot be compared.

> [!warning] "A 64-bit hash means no collisions"
> Collisions among many keys follow the birthday bound: with $D$ distinct k-mers, about $D^2/(2M)$ colliding pairs for $M$ possible values. At human-genome scale a 32-bit hash is useless and a 61-bit one still expects a couple of merged pairs (Exercise 4). Exact 2-bit codes ($k \le 32$) avoid the question; otherwise store the k-mer itself (or a second hash) where an error would matter.

- **Letters outside ACGT.** An `N` or an IUPAC code has no 2-bit code and no meaningful complement in this scheme. Windows containing it are skipped: the rolling state is reset and restarted $k$ letters after the ambiguous symbol ([[K-mer]], [[IUPAC Nucleotide Code]]). Soft-masked lowercase letters must be upper-cased first.
- **Not a cryptographic or a universal guarantee.** A fixed, public $B$ can be attacked or can resonate with structured data; draw $B$ at random per run (and record it if results must be reproduced, [[Hash Function#Advanced (L3)]]).
- **Python's built-in `hash`** of a `str` is salted per process and costs $O(k)$ per window: neither reproducible nor rolling ([[Hash Function#Core (L1)]]).

## Advanced (L3)

- **Cyclic polynomial (rotate-XOR) hashing.** Replace multiplication by $B$ with a bit rotation and addition with XOR: $f(w) = \bigoplus_j \mathrm{rot}^{\,k-1-j}\big(\tau(w_j)\big)$ for random 64-bit words $\tau(A), \dots, \tau(T)$. The update $f' = \mathrm{rot}(f) \oplus \mathrm{rot}^{k}(\tau(x)) \oplus \tau(y)$ needs no multiplication and no modulus, and the reverse-complement value rolls with a right rotation (Exercise 5). ntHash is a rolling hash of this recursive kind, tuned for nucleotide sequences and faster than general-purpose hashes on consecutive k-mers.[^nthash]
- **Packed codes plus an invertible mixer.** For $k \le 32$, roll the exact 2-bit codes and apply a bijection of 64-bit words to spread them: multiplication by an odd constant modulo $2^{64}$ is invertible, and so is $v \mapsto v \oplus (v \gg s)$ for $s \ge 1$. A composition of such steps scrambles the bits without ever merging two k-mers.
- **Symmetric combinations other than min.** $(F + R) \bmod p$ is also strand-independent and avoids the bias of the minimum; $F \oplus R$ is not a good choice, because it maps every reverse palindrome ($w = \mathrm{rc}(w)$, so $F = R$) to 0.
- **Choosing $p$.** $p = 2^{61} - 1$ allows products of two residues in 122 bits and a reduction by shifts and additions; in pure Python, integer arithmetic is exact at any size, so the choice only affects speed.

## Frontier (M1)

Rolling hashes are the first stage of the sampling schemes that make genome-scale k-mer analysis possible. **Minimizers** keep, in each window of $w$ consecutive k-mers, the one with the smallest value under an ordering; with hash values as the order, this is a sliding-window minimum over a rolling hash ([[Minimizer]]).[^roberts] **MinHash** sketches keep the smallest hash values of a genome's k-mer set and estimate Jaccard similarity from them, as in Mash ([[MinHash]]).[^ondov] Both inherit the properties studied here: the hash must be strand-independent when reads come from both strands, uniform enough for the order to be random-like (the min bias above matters for density analyses), and fixed across runs so that sketches from different machines compare. Specialized nucleotide hashes such as ntHash exist precisely because hashing every k-mer of large read sets dominates the running time of these pipelines.[^nthash]

## Variants and successors

- [[Rabin-Karp Algorithm]]: compares rolling fingerprints with a pattern's fingerprint and verifies candidates.
- [[Inverted Index]]: maps each (canonical) k-mer hash to its positions.
- [[Minimizer]] and [[MinHash]]: sample k-mers by their hash values.
- [[Bloom Filter]]: tests k-mer membership with several hash values per k-mer.

## Exercises

> [!question] Exercise 1 (L2)
> Continue the worked example by hand: roll $F$ and $R$ from `ATT` to `TTA` and from `TTA` to `TAC` with $B = 4$, $p = 13$, and check against the table.

> [!success]- Solution
> `ATT` → `TTA`: $x = 0$ (`A`), $y = 0$ (`A`). $F = ((2 - 0) \cdot 4 + 0) \bmod 13 = 8$. $R = ((3 - \bar{0}) \cdot 10 + \bar{0} \cdot 3) \bmod 13 = (0 + 9) \bmod 13 = 9$. `TTA` → `TAC`: $x = 3$, $y = 1$. $F = ((8 - 3 \cdot 3) \cdot 4 + 1) \bmod 13 = (-4 + 1) \bmod 13 = 10$. $R = ((9 - \bar{3}) \cdot 10 + \bar{1} \cdot 3) \bmod 13 = (90 + 6) \bmod 13 = 96 \bmod 13 = 5$. Both rows match ($F = 8, R = 9$ and $F = 10, R = 5$). Negative intermediate values are reduced to $[0, p)$.

> [!question] Exercise 2 (L2, Python)
> Prove that $F(\mathrm{rc}(w)) = R(w)$, deduce that $\min(F, R)$ is strand-independent, and measure how often it differs from the hash of the lexicographically smaller strand.

> [!success]- Solution
> $\mathrm{rc}(w)_t = \overline{w_{k-1-t}}$, so $F(\mathrm{rc}(w)) = \sum_t \overline{c(w_{k-1-t})} B^{k-1-t} = \sum_j \overline{c(w_j)} B^{j} = R(w)$ (substituting $j = k - 1 - t$, all mod $p$). Applying it to $\mathrm{rc}(w)$ gives $R(\mathrm{rc}(w)) = F(w)$: the unordered pair, hence its minimum, is the same for both strands.
> ```python
> random.seed(18)
> Bx = random.randrange(256, P - 1)
> cnt = 0
> for _ in range(1000):
>     x = "".join(random.choices("ACGT", k=11))
>     hmin = min(poly_hash(x, Bx), poly_hash(rc(x), Bx))
>     cnt += hmin != poly_hash(min(x, rc(x)), Bx)
> print(cnt, "of 1000 random 11-mers: min of the two hashes != hash of the lexicographically smaller strand")
> ```
> ```text
> 493 of 1000 random 11-mers: min of the two hashes != hash of the lexicographically smaller strand
> ```
> About half, as expected: whether the smaller string has the smaller hash is a coin flip for a random-like hash.

> [!question] Exercise 3 (L2, Python)
> Using `rolling_canonical`, count the distinct canonical 21-mers of a simulated sequence and of its reverse complement, and explain why the two counts must be equal. What changes if you count forward hashes only?

> [!success]- Solution
> The k-mers of $\mathrm{rc}(s)$ are the reverse complements of those of $s$ (same windows, read from the other strand), and $H$ is identical for a k-mer and its reverse complement, so the two sets of canonical values are the same; the implementation above checks the stronger multiset equality on the toy sequence. With forward hashes only, the set for $\mathrm{rc}(s)$ is the set of $R$ values of $s$, which differs: a read sequenced from the minus strand would share almost no k-mers with the reference, which is why k-mer counters and indexes for unstranded data work with canonical k-mers ([[K-mer]]).

> [!question] Exercise 4 (L3)
> A human genome has about $3.055 \times 10^9$ bp.[^nurk] Taking that as an upper bound on the number of distinct k-mers, estimate the expected number of colliding pairs for a uniform 32-bit, 61-bit and 64-bit hash, and the guaranteed bound for a random-base polynomial hash modulo $2^{61} - 1$ with $k = 31$. What would you use to count 31-mers exactly?

> [!success]- Solution
> Expected pairs $\approx D^2/(2M)$ with $D = 3.055 \times 10^9$:
>
> | hash | $M$ | expected colliding pairs |
> |---|---|---:|
> | uniform 32-bit | $2^{32}$ | $\approx 1.09 \times 10^9$ |
> | uniform 61-bit | $2^{61} - 1$ | $\approx 2.0$ |
> | uniform 64-bit | $2^{64}$ | $\approx 0.25$ |
>
> With a random base, each pair collides with probability at most $(k - 1)/p$, so the guaranteed bound is $30 \times 2.0 \approx 61$ pairs; the canonical minimum adds the factor $4/3$ to the uniform estimate. For exact counting of 31-mers, use the 2-bit code ($62 \le 64$ bits, injective) as the key, and hash it only to choose a slot.

> [!question] Exercise 5 (L3, Python)
> Implement a canonical cyclic (rotate-XOR) rolling hash and check, for $k = 5, 21, 64$ and $100$, that the rolled values equal direct computation and that the hash is strand-independent. Derive the reverse update first.

> [!success]- Solution
> With $r(w) = f(\mathrm{rc}(w)) = \bigoplus_j \mathrm{rot}^{\,j}(\tau(\bar{w}_j))$, removing the leaving letter $x$ (term $j = 0$), shifting every other term down by one rotation, and adding $\bar{y}$ at $j = k - 1$ gives $r' = \mathrm{rot}^{-1}(r \oplus \tau(\bar{x})) \oplus \mathrm{rot}^{\,k-1}(\tau(\bar{y}))$.
> ```python
> W = 64
> MASK = (1 << W) - 1
> def rotl(x, s):
>     s %= W
>     return ((x << s) | (x >> (W - s))) & MASK
> def rotr(x, s):
>     return rotl(x, W - s % W)
> random.seed(19)
> TAU = [random.getrandbits(W) for _ in range(4)]    # one random 64-bit word per base code
> def cyclic_hash(s: str) -> int:
>     """XOR over j of rotl(tau(s[j]), k - 1 - j): no multiplication, no modulus."""
>     h, k = 0, len(s)
>     for j, c in enumerate(s):
>         h ^= rotl(TAU[CODE[c]], k - 1 - j)
>     return h
> def rolling_cyclic_canonical(seq: str, k: int):
>     f = cyclic_hash(seq[:k])
>     r = cyclic_hash(rc(seq[:k]))
>     yield min(f, r)
>     for i in range(1, len(seq) - k + 1):
>         out, new = CODE[seq[i - 1]], CODE[seq[i + k - 1]]
>         f = rotl(f, 1) ^ rotl(TAU[out], k) ^ TAU[new]
>         r = rotr(r ^ TAU[3 - out], 1) ^ rotl(TAU[3 - new], k - 1)
>         yield min(f, r)
> random.seed(20)
> dna = "".join(random.choices("ACGT", k=5000))
> for k in (5, 21, 64, 100):
>     got = list(rolling_cyclic_canonical(dna, k))
>     want = [min(cyclic_hash(dna[i:i + k]), cyclic_hash(rc(dna[i:i + k]))) for i in range(len(dna) - k + 1)]
>     sym = sorted(got) == sorted(rolling_cyclic_canonical(rc(dna), k))
>     print(k, got == want, sym)
> ```
> ```text
> 5 True True
> 21 True True
> 64 True True
> 100 True True
> ```
> The update works for any $k$, including $k \ge 64$ where rotations wrap around. A caveat of this family: with only four seed words, rotations of the same word recur every 64 positions, so the hash is weaker than a polynomial hash modulo a large prime for very long windows; measure collisions before relying on it.

## Mastery checklist

- [ ] 1 Recognized: I can say what a rolling hash computes and why it costs $O(1)$ per window.
- [ ] 2 Understood: I can derive the forward and reverse-complement updates and prove that $\min(F, R)$ is strand-independent.
- [ ] 3 Practiced: I can implement canonical polynomial and rotate-XOR rolling hashes, verified against direct computation and on both strands.
- [ ] 4 Applied: I can hash every canonical k-mer of a real genome in [[05-sequence-search]], handle `N`, and measure collisions against the birthday estimate.
- [ ] 5 Explained: I can explain the choice between exact 2-bit codes and hashes, the bias of the minimum, and how rolling hashes feed minimizers, sketches and Bloom filters.

## References

[^clrs32]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), ch. 32 "String Matching" (the Rabin-Karp algorithm: each window's value modulo $q$ computed from the previous one in constant time).
[^karp87]: [[Karp 1987 - Efficient Randomized Pattern-Matching Algorithms]]: strings represented by short fingerprints, manipulated with a constant number of storage locations in essentially real time.
[^nthash]: [[Mohamadi 2016 - ntHash - Recursive Nucleotide Hashing]]: a recursive (rolling) hash for consecutive k-mers of DNA and RNA, faster than the alternatives tested for adjacent k-mers.
[^roberts]: [[Roberts 2004 - Reducing Storage Requirements for Biological Sequence Comparison]]: minimizers, the minimal k-mer of each window of consecutive k-mers, stored instead of every seed.
[^ondov]: [[Ondov 2016 - Mash - Fast Genome and Metagenome Distance Estimation Using MinHash]]: MinHash sketches of k-mer sets and Jaccard estimates from them.
[^nurk]: [[Nurk 2022 - The Complete Sequence of a Human Genome]]: T2T-CHM13, about $3.055 \times 10^9$ bp.
