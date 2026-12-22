---
aliases:
  - PBT
  - Hypothesis Testing Library
  - Generative Testing
  - Test basé sur les propriétés
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Unit Testing]]"
  - "[[Reverse Complement]]"
  - "[[Edit Distance]]"
  - "[[Hamming Distance]]"
related:
  - "[[Numerical Testing]]"
  - "[[Defensive Programming]]"
  - "[[Continuous Integration]]"
  - "[[Distance Metric]]"
  - "[[K-mer]]"
  - "[[DNA]]"
projects:
  - "[[01-dna-engine]]"
  - "[[04-alignment-engine]]"
  - "[[Bioinformatics Lab]]"
sources:
  - "[[MacIver 2019 - Hypothesis - A New Approach to Property-Based Testing]]"
  - "[[Hypothesis Documentation]]"
  - "[[pytest]]"
  - "[[Algorithms on Strings, Trees, and Sequences (Gusfield)]]"
---

# Property-Based Testing

> [!abstract]
> Instead of listing inputs and their expected outputs, state a property that must hold for every input (the reverse complement of the reverse complement is the original sequence; an edit distance is symmetric), let Hypothesis generate hundreds of inputs, and when one fails, read the simplest failing input it shrinks to.

## Definition

A **property-based test** asserts that a property holds for all inputs of a given domain. A library generates the inputs from **strategies** (descriptions of the input space), runs the test on many of them, and when a test fails **shrinks** the failing input to a simpler one that still fails, so that the report shows a minimal counterexample. **Hypothesis** is the property-based testing library for Python; test-case reduction is one of its two research directions, with targeted property-based testing.[^maciver] A Hypothesis test is an ordinary pytest test decorated with `@given`.[^hyp]

## Why it matters

- Example tests ([[Unit Testing]]) check the cases you thought of. Bugs live in the cases you did not: the empty string, a sequence of length 1, a k-mer as long as the read, a prefix that overlaps a suffix.
- Sequence algorithms have strong mathematical properties: [[Reverse Complement]] is an involution, [[Edit Distance]] is a metric, encoding and decoding are inverse. Each property is a test that covers every input at once.
- A fast implementation can be checked against a slow, obviously correct one on thousands of generated inputs: the standard way to optimize [[04-alignment-engine]] without breaking it. The [[Bioinformatics Lab]] uses Hypothesis after the edge-case tests of each project.

## Core (L2)

### From examples to properties

| Example-based | Property-based |
|---|---|
| `rc("ACGt") == "aCGT"` | $\mathrm{rc}(\mathrm{rc}(s)) = s$ for every $s$ over `ACGTNacgtn` |
| `edit_distance("GATTACA", "GCATGCT") == 4` | $d(a, b) = d(b, a)$ and $\lvert\lvert a\rvert - \lvert b\rvert\rvert \le d(a,b) \le \max(\lvert a\rvert, \lvert b\rvert)$ |
| expected value worked out by hand | relation that must hold, whatever the value |

Both are needed: properties are general but can be weak (Advanced), examples are specific but few.

### Anatomy of a Hypothesis test

`@given(strategy, ...)` passes generated values as arguments. By default Hypothesis runs 100 examples per test (`max_examples`) and fails an example that takes longer than 200 ms (`deadline`). A failing example is shrunk, printed, and saved in the example database under `.hypothesis/examples`, which is replayed first on the next run, so a failure does not vanish when the generator moves on. `@example(...)` adds an input that is always tried; `assume(condition)` discards an input instead of failing.[^hyp]

The code under test, a toy `seqs.py` with a translate-table [[Reverse Complement]] and the two-row dynamic programming [[Edit Distance]] (Levenshtein distance: minimal number of substitutions, insertions and deletions[^gusfield]):

```python
_COMP = str.maketrans("ACGTNacgtn", "TGCANtgcan")


def reverse_complement(seq: str) -> str:
    return seq.translate(_COMP)[::-1]


def gc_fraction(seq: str) -> float:
    s = seq.upper()
    return (s.count("G") + s.count("C")) / sum(s.count(b) for b in "ACGT")


def edit_distance(a: str, b: str) -> int:
    """Levenshtein distance by dynamic programming, two rows, O(len(a) * len(b))."""
    prev = list(range(len(b) + 1))
    for i, x in enumerate(a, 1):
        cur = [i]
        for j, y in enumerate(b, 1):
            cur.append(min(prev[j] + 1, cur[j - 1] + 1, prev[j - 1] + (x != y)))
        prev = cur
    return prev[-1]
```

`tests/test_properties.py` (`gc_fraction` is a short version of the GC function of [[Unit Testing]]):

```python
from hypothesis import example, given, strategies as st

dna = st.text(alphabet="ACGT")
dna_n = st.text(alphabet="ACGTNacgtn")


@given(dna_n)
def test_rc_is_an_involution(s: str) -> None:
    assert reverse_complement(reverse_complement(s)) == s


@given(dna_n, dna_n)
def test_rc_reverses_concatenation(u: str, v: str) -> None:
    assert reverse_complement(u + v) == reverse_complement(v) + reverse_complement(u)


@given(dna.filter(lambda s: len(s) > 0))
def test_rc_preserves_gc(s: str) -> None:
    assert gc_fraction(reverse_complement(s)) == gc_fraction(s)


@given(dna, dna)
def test_edit_distance_symmetric_and_bounded(a: str, b: str) -> None:
    d = edit_distance(a, b)
    assert d == edit_distance(b, a)
    assert abs(len(a) - len(b)) <= d <= max(len(a), len(b))
    assert (d == 0) == (a == b)


@given(dna, dna, dna)
def test_edit_distance_triangle_inequality(a: str, b: str, c: str) -> None:
    assert edit_distance(a, c) <= edit_distance(a, b) + edit_distance(b, c)
```

These five tests run about 100 generated cases each and pass in under half a second (Hypothesis 6.177.1, pytest 9.1.1, Python 3.13). The properties are theorems: the involution and $\mathrm{rc}(uv) = \mathrm{rc}(v)\,\mathrm{rc}(u)$ are proved in [[DNA#Mathematical representation]], the metric axioms and bounds in the Mathematical representation below.

### A catalog of properties

| Kind | Bioinformatics instance |
|---|---|
| Involution, inverse | $\mathrm{rc}(\mathrm{rc}(s)) = s$; `decode(encode(kmer)) == kmer` for 2-bit [[K-mer]] codes; `read_fasta(write_fasta(records)) == records` |
| Invariant | length and GC fraction preserved by rc; $0 \le \mathrm{GC} \le 1$ |
| Algebraic law | $\mathrm{rc}(uv) = \mathrm{rc}(v)\,\mathrm{rc}(u)$; metric axioms of a distance |
| Bound | $d_{\text{edit}} \le d_{\text{Hamming}}$ on equal lengths ([[Hamming Distance]]) |
| Oracle | fast implementation equals the slow reference |
| Metamorphic | $\mathrm{GC}(ss) = \mathrm{GC}(s)$; appending one base changes the edit distance by at most 1 |

### Shrinking at work

A faster `edit_distance_fast` first strips the common prefix and suffix, a valid optimization, then calls the dynamic program on what remains. It passes the textbook example (`GATTACA`, `GCATGCT`: 4 and 4). The oracle property finds what the example missed:

```python
def edit_distance_fast(a: str, b: str) -> int:
    """Same, after stripping the common prefix and suffix (contains a bug)."""
    p = 0
    while p < min(len(a), len(b)) and a[p] == b[p]:
        p += 1
    s = 0
    while s < min(len(a), len(b)) and a[-1 - s] == b[-1 - s]:
        s += 1
    return edit_distance(a[p:len(a) - s], b[p:len(b) - s])


@given(dna, dna)
@example("GATTACA", "GCATGCT")
def test_fast_matches_reference(a: str, b: str) -> None:
    assert edit_distance_fast(a, b) == edit_distance(a, b)
```

```text
E       AssertionError: assert 0 == 1
E        +  where 0 = edit_distance_fast('A', 'AA')
E        +  and   1 = edit_distance('A', 'AA')
E       Failing test case: test_fast_matches_reference(
E           a='A',
E           b='AA',
E       )
1 failed, 5 passed in 0.44s
```

The counterexample is minimal and explains itself: the prefix `A` and the suffix `A` of `AA` are the same character of the shorter string, counted twice. The fix bounds the suffix scan by `min(len(a), len(b)) - p`; the property then passes.

## Advanced (L3)

- **Weak properties.** The identity function passes $\mathrm{rc}(\mathrm{rc}(s)) = s$ (checked). A property characterizes a function only together with others (complement of each single base, reversal of concatenation) and a few examples. Ask of every property: which wrong implementation would still pass it?
- **The input space is a design decision.** `st.text(alphabet="ACGT")` never produces `N`, lowercase or `U`; if the function accepts them, the strategy must too. Dependent inputs, such as a k-mer length at most the sequence length, are drawn with `@st.composite` rather than filtered, so that few draws are wasted (Exercise 4).[^hyp]
- **Stateful testing.** For objects that change over operations (a k-mer index with `add`, `remove`, `count`), a `RuleBasedStateMachine` generates *sequences* of operations and compares the object with a simple model such as a `dict`.[^hyp]
- **Targeted search.** `target(value)` asks Hypothesis to maximize an observation, such as the difference between two implementations' scores, in addition to its usual heuristics; this is the targeted property-based testing of the Hypothesis paper.[^maciver][^hyp]
- **In CI.** Generation is random unless `derandomize` is set; a profile with more examples (`max_examples`) can run in a nightly job of [[Continuous Integration]], and failures found there land in the example database like any other.[^hyp]

## Mathematical representation

A property is a predicate $P : X \to \{\text{true}, \text{false}\}$ on an input space $X$ described by a strategy. A run draws $x_1, \dots, x_n \in X$ ($n = 100$ by default) and reports success if $P(x_i)$ holds for all $i$: evidence for $\forall x \in X,\ P(x)$, not a proof. On failure, shrinking searches for a counterexample that is smaller in a simplicity order on $X$ (for strings, roughly shorter first, then simpler characters).

For the Levenshtein distance $d$ on $\Sigma^*$, the tested properties are: $d(a,b) = 0 \iff a = b$; $d(a,b) = d(b,a)$, because reversing every operation of an edit script turns $b$ back into $a$ at the same cost; $d(a,c) \le d(a,b) + d(b,c)$, because concatenating the two scripts edits $a$ into $c$; $\lvert |a| - |b| \rvert \le d(a,b)$, because each operation changes the length by at most 1; $d(a,b) \le \max(|a|,|b|)$, by substituting $\min(|a|,|b|)$ positions and inserting or deleting the rest; and for $|a| = |b|$, $d(a,b) \le d_H(a,b)$, because the Hamming mismatches form an edit script of substitutions only.

## Computational representation

Property tests live in `tests/` beside the example tests and run under `uv run pytest`. Add the `.hypothesis/` directory to `.gitignore`: it is a local cache of examples ([[Version Control]]). A shared strategy module (`tests/strategies.py`) keeps the definitions of "a DNA sequence", "a valid interval" or "a FASTA record" in one place, consistent with the domain rules of [[Defensive Programming]].

## Worked example

> [!example] From a failing property to a regression test
> 1. The oracle test fails; Hypothesis prints `a='A', b='AA'`.
> 2. By hand: the common prefix is `A` ($p = 1$); scanning suffixes on the full strings also finds `A` ($s = 1$); both strip the only character of `a`, leaving `''` and `''`, distance 0 instead of 1.
> 3. Fix: `while s < min(len(a), len(b)) - p and a[-1 - s] == b[-1 - s]`.
> 4. Keep the shrunk case as `@example("A", "AA")` so that the regression is tested on every run, even with a fresh database.
> 5. Rerun: the property passes on the generated cases and on both explicit examples.

## Common misconceptions

> [!warning] "Property tests replace example tests"
> A property can be satisfied by wrong functions (the identity for the involution, a constant 0 for symmetry). Hand-checked examples pin the actual values; properties generalize them.

> [!warning] "100 passing examples prove the property"
> They sample the strategy's input space, nothing more. A strategy that cannot produce `N`, lowercase, or long sequences cannot find bugs there.

> [!warning] "Random tests are flaky"
> A correct property does not fail on any input. When a Hypothesis test fails, the input is a real counterexample, saved in the database and replayed; the randomness changes which bugs are found first, not whether a failure is real.

## Exercises

> [!question] Exercise 1 (L2)
> List four properties of `gc_fraction(s)` on non-empty strings over ACGT.

> [!success]- Solution
> $0 \le \mathrm{GC}(s) \le 1$; $\mathrm{GC}(\mathrm{rc}(s)) = \mathrm{GC}(s)$; $\mathrm{GC}(ss) = \mathrm{GC}(s)$; $\mathrm{GC}(s) = 1$ iff $s$ contains only G and C. A fifth, as an identity: $\mathrm{GC}(uv) = (|u|\,\mathrm{GC}(u) + |v|\,\mathrm{GC}(v)) / (|u| + |v|)$, compared with a tolerance ([[Numerical Testing]]).

> [!question] Exercise 2 (L2)
> Give two wrong implementations of `reverse_complement` that pass the involution test, and the property or example that rejects each.

> [!success]- Solution
> The identity `lambda s: s` and plain reversal `lambda s: s[::-1]` are both involutions. The example `rc("A") == "T"` rejects both; so does the property "no base of $s$ is equal to the base at the mirrored position of $\mathrm{rc}(s)$" restricted to ACGT.

> [!question] Exercise 3 (L2, Python)
> Write `encode(kmer)` (2 bits per base, A=0, C=1, G=2, T=3) and `decode(value, k)`, and a property test of the round trip for k-mers of length 1 to 32.

> [!success]- Solution
> ```python
> CODE = {"A": 0, "C": 1, "G": 2, "T": 3}
>
> def encode(kmer: str) -> int:
>     value = 0
>     for base in kmer:
>         value = 4 * value + CODE[base]
>     return value
>
> def decode(value: int, k: int) -> str:
>     return "".join("ACGT"[(value >> 2 * (k - 1 - i)) & 3] for i in range(k))
>
> @given(st.text(alphabet="ACGT", min_size=1, max_size=32))
> def test_two_bit_round_trip(kmer: str) -> None:
>     assert decode(encode(kmer), len(kmer)) == kmer
> ```
>
> It passes. `decode` needs `k` because leading A's encode as zeros: `encode("AAC") == encode("C") == 1`.

> [!question] Exercise 4 (L3, Python)
> Write a strategy producing pairs `(seq, k)` with `1 <= k <= len(seq)`, without `filter`, and test that a sequence of length $n$ has $n - k + 1$ k-mers.

> [!success]- Solution
> ```python
> @st.composite
> def seq_and_k(draw):
>     seq = draw(st.text(alphabet="ACGT", min_size=1))
>     k = draw(st.integers(min_value=1, max_value=len(seq)))
>     return seq, k
>
> @given(seq_and_k())
> def test_number_of_kmers(pair) -> None:
>     seq, k = pair
>     assert len([seq[i:i + k] for i in range(len(seq) - k + 1)]) == len(seq) - k + 1
> ```
>
> It passes. Drawing `k` after `seq` makes every draw valid, whereas filtering independent draws of `seq` and `k` would reject most pairs.

> [!question] Exercise 5 (L3, Python)
> Write a property test of the bound $d_{\text{edit}}(a, b) \le d_H(a, b)$, generating two strings of independent lengths. Why can it not be stated without equal lengths?

> [!success]- Solution
> Truncate both strings to the shorter length inside the test:
>
> ```python
> @given(st.text(alphabet="ACGT", min_size=1), st.text(alphabet="ACGT", min_size=1))
> def test_hamming_bound(a: str, b: str) -> None:
>     n = min(len(a), len(b))
>     a, b = a[:n], b[:n]
>     assert edit_distance(a, b) <= sum(x != y for x, y in zip(a, b))
> ```
>
> It passes. Hamming distance is defined only for strings of equal length ([[Hamming Distance]]); the bound may be strict, e.g. `ACGT` and `CGTA` have Hamming distance 4 but edit distance 2 (delete the first A, append an A).

## Mastery checklist

- [ ] 1 Recognized: I can define a property, a strategy and shrinking, and name Hypothesis's `@given`, `@example` and `assume`.
- [ ] 2 Understood: I can explain why the reverse complement involution and the metric axioms are good properties, and why a property alone may be too weak.
- [ ] 3 Practiced: I can write property tests with custom and composite strategies and turn a shrunk counterexample into a regression example.
- [ ] 4 Applied: [[01-dna-engine]] and [[04-alignment-engine]] test every optimized function against a slow reference with Hypothesis in CI.
- [ ] 5 Explained: I can teach how to choose properties that characterize a function, how to design the input space, and when to use stateful or targeted testing.

## References

[^maciver]: [[MacIver 2019 - Hypothesis - A New Approach to Property-Based Testing]], *Journal of Open Source Software* 4(43):1891: Hypothesis as a property-based testing library for Python; test-case reduction and targeted property-based testing.
[^hyp]: [[Hypothesis Documentation]], for Hypothesis 6.177.1: `@given`, strategies (`text`, `integers`, `composite`, `filter`), `@example`, `assume`, settings (`max_examples` 100, `deadline` 200 ms, `derandomize`), the example database in `.hypothesis/examples`, `RuleBasedStateMachine` and `target`.
[^gusfield]: [[Algorithms on Strings, Trees, and Sequences (Gusfield)]], edit distance as the minimum number of insertions, deletions and substitutions transforming one string into another; chapter not verified.
