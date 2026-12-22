---
aliases:
  - Type Annotation
  - Type Hints
  - Static Typing
  - Gradual Typing
  - Annotation de type
tags:
  - type/concept
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Python Programming]]"
  - "[[Python Object Model]]"
  - "[[Object-Oriented Programming]]"
  - "[[Iterator]]"
  - "[[N-Dimensional Array]]"
related:
  - "[[Static Analysis]]"
  - "[[Value Object]]"
  - "[[Defensive Programming]]"
  - "[[Unit Testing]]"
  - "[[Abstract Data Type]]"
  - "[[Genomic Coordinate System]]"
projects:
  - "[[Bioinformatics Lab]]"
  - "[[01-dna-engine]]"
  - "[[bio-core]]"
sources:
  - "[[Python Documentation]]"
---

# Type Hint

> [!abstract]
> A type hint states what a parameter, a return value or a variable may hold; Python ignores it when the code runs, and a type checker such as mypy uses it to prove beforehand that a `None`, a value in the wrong coordinate system or an array of the wrong dtype cannot reach code that does not expect it.

## Definition

A **type hint** (type annotation) is an expression attached to a parameter (`seq: str`), a return value (`-> float`) or a variable (`depths: list[int]`) that names the set of values allowed there. Annotations are stored on the function or class and can be read back with `typing.get_type_hints`; the Python runtime does not enforce them, and they exist for type checkers, IDEs and linters.[^typing] The vocabulary comes from `typing` (`Any`, `Protocol`, `NewType`, `Literal`, `cast`) and from `collections.abc` for abstract container types (`Iterable`, `Sequence`, `Mapping`).[^typing][^abc] Typing is **gradual**: code without annotations, and any value of type `Any`, is not checked, so a codebase can be typed one module at a time.[^typing]

## Why it matters

- **Missing values.** `re.match` and `dict.get` return `None` on failure. Untyped, the crash comes hours later on a malformed record; typed, mypy refuses the code until the `None` branch exists.
- **Coordinates.** A 0-based BED start and a 1-based VCF `POS` are both `int`. `NewType` makes them two types at zero runtime cost, so the classic off-by-one becomes a type error ([[Genomic Coordinate System]]).
- **Interfaces.** A [[bio-core]] function that accepts a `Protocol` takes a Lab record, a library record or a test double alike ([[Unit Testing]]).
- **Arrays.** `NDArray[np.int64]` documents the dtype of a depth vector, and mypy catches a float array; it does not check shapes (Core).
- **Lab rule.** Every [[Bioinformatics Lab]] repository runs `mypy --strict` locally and in CI ([[Static Analysis]]). All outputs below are real runs of mypy 2.3.1 with `--strict` on Python 3.13 and NumPy 2.5.3.

## Core (L2)

### Abstract in, concrete out

| Annotation | Meaning | Bioinformatics example |
|---|---|---|
| `list[str]`, `dict[str, int]`, `set[str]` | built-in generic containers | k-mer counts `dict[str, int]` |
| `tuple[str, int]`, `tuple[int, ...]` | fixed-length record, homogeneous tuple of any length | `(chrom, pos)` |
| `X \| None` | union with `None` (an optional value) | `re.Match[str] \| None` |
| `Iterable[T]`, `Iterator[T]`, `Sequence[T]`, `Mapping[K, V]` | abstract protocols of `collections.abc`[^abc] | accept a list, a generator or an open file |
| `Literal["+", "-"]` | only the listed values[^typing] | strand |
| `Any` | checking switched off | an untyped JSON payload |

Annotate parameters with the most abstract type the body needs (a function that only loops takes `Iterable[FastaRecord]`, so a generator streaming a 50 GB file fits, [[Iterator]]) and return concrete types, so callers get every method.

### Optional values and narrowing

`Pattern.match` returns `None` when the string does not match.[^re] mypy tracks the union and refuses the attribute access:

```python
import re

HEADER = re.compile(r">(\S+)(?:\s+(.*))?")

def parse_header(line: str) -> tuple[str, str]:
    m = HEADER.match(line)
    return m.group(1), m.group(2) or ""
```

`mypy --strict` reports on the `return` line: `error: Item "None" of "Match[str] | None" has no attribute "group"  [union-attr]`.

Inserting `if m is None: raise ValueError(f"not a FASTA header: {line!r}")` before the `return` **narrows** `m` to `Match[str]` on the remaining lines, and mypy then reports no issue. Do not write `assert m is not None` for input data: assertions are removed under `python -O` ([[Defensive Programming]]).[^assert]

### Generics: one function, any element type

Since Python 3.12, a function or class declares type parameters in brackets; `[T: Sized]` bounds `T` to types that have `len`.[^typeparams] `reveal_type` asks mypy what it inferred:

```python
from collections.abc import Iterable, Iterator, Sized

def batched_records[T](records: Iterable[T], size: int) -> Iterator[list[T]]:
    batch: list[T] = []
    for record in records:
        batch.append(record)
        if len(batch) == size:
            yield batch
            batch = []
    if batch:
        yield batch

def longest[T: Sized](items: Iterable[T]) -> T:
    return max(items, key=len)

reveal_type(batched_records(["r1", "r2", "r3"], 2))
reveal_type(batched_records([(1, 5), (8, 9)], 2))
reveal_type(longest([b"ACGT", b"GG"]))
longest([3, 1, 2])
```

```text
generics.py:16: note: Revealed type is "typing.Iterator[list[str]]"
generics.py:17: note: Revealed type is "typing.Iterator[list[tuple[int, int]]]"
generics.py:18: note: Revealed type is "bytes"
generics.py:19: error: Value of type variable "T" of "longest" cannot be "int"  [type-var]
```

`T` is solved at each call: batches of read names stay `list[str]`, batches of intervals stay `list[tuple[int, int]]`. With `-> Iterator[list[object]]` instead, every caller would have to cast. (The standard library's `itertools.batched`, added in 3.12, yields tuples.[^itertools])

### Protocols checked before running

[[Object-Oriented Programming]] introduced `Protocol` as a structural interface. Its main payoff is static: mypy checks every call site against it without any class inheriting from it.[^typing]

```python
from collections.abc import Iterable, Sequence
from dataclasses import dataclass
from typing import Protocol

class HasSequence(Protocol):
    @property
    def sequence(self) -> str: ...

@dataclass(frozen=True)
class FastaRecord:
    name: str
    sequence: str

@dataclass(frozen=True)
class Contig:
    name: str
    length: int

def gc_counts(items: Iterable[HasSequence]) -> list[int]:
    return [x.sequence.count("G") + x.sequence.count("C") for x in items]

def report_list(items: list[HasSequence]) -> None: ...
def report_seq(items: Sequence[HasSequence]) -> None: ...

records: list[FastaRecord] = [FastaRecord("r1", "GGCA")]
gc_counts(records)
gc_counts([Contig("c1", 5000)])
report_list(records)
report_seq(records)
```

```text
protocols.py:27: error: List item 0 has incompatible type "Contig"; expected "HasSequence"  [list-item]
protocols.py:28: error: Argument 1 to "report_list" has incompatible type "list[FastaRecord]"; expected "list[HasSequence]"  [arg-type]
protocols.py:28: note: "list" is invariant -- see https://mypy.readthedocs.io/en/stable/common_issues.html#variance
protocols.py:28: note: Consider using "Sequence" instead, which is covariant
```

Line 27 is the expected catch: a `Contig` has no sequence. Line 28 is subtler (variance, Advanced): the same records pass as `Iterable` or `Sequence` (lines 26 and 29) but not as `list`.

### NewType and Literal: finer than `int` and `str`

```python
from typing import Literal, NewType

ZeroBased = NewType("ZeroBased", int)   # BED-style start
OneBased = NewType("OneBased", int)     # VCF POS, SAM POS
Strand = Literal["+", "-"]

def to_one_based(start: ZeroBased) -> OneBased:
    return OneBased(start + 1)

def to_zero_based(pos: OneBased) -> ZeroBased:
    return ZeroBased(pos - 1)

def flip(strand: Strand) -> Strand:
    return "-" if strand == "+" else "+"

pos = to_one_based(ZeroBased(99))
to_zero_based(pos)
to_one_based(pos)
to_one_based(100)
flip(".")
```

```text
coords.py:18: error: Argument 1 to "to_one_based" has incompatible type "OneBased"; expected "ZeroBased"  [arg-type]
coords.py:19: error: Argument 1 to "to_one_based" has incompatible type "int"; expected "ZeroBased"  [arg-type]
coords.py:20: error: Argument 1 to "flip" has incompatible type "Literal['.']"; expected "Literal['+', '-']"  [arg-type]
```

Converting twice (line 18) and passing a bare integer (line 19) are both refused; the only way in is an explicit `ZeroBased(...)` at the parser that knows the convention. At runtime `NewType` returns its argument unchanged, so the safety costs nothing.[^typing]

### Arrays: what `numpy.typing` checks

```python
import numpy as np
from numpy.typing import NDArray

def mean_depth(depth: NDArray[np.int64]) -> float:
    return float(depth.mean())

reveal_type(np.zeros((3, 4)))
reveal_type(np.array([10, 12, 0]))
mean_depth(np.zeros(3))
mean_depth(np.zeros((3, 4), dtype=np.int64))
```

```text
arrays.py:7: note: Revealed type is "numpy.ndarray[tuple[Literal[3]?, Literal[4]?], numpy.dtype[numpy.float64]]"
arrays.py:8: note: Revealed type is "numpy.ndarray[tuple[Any, ...], numpy.dtype[Any]]"
arrays.py:9: error: Argument 1 to "mean_depth" has incompatible type "ndarray[tuple[int], dtype[float64]]"; expected "ndarray[tuple[Any, ...], dtype[signedinteger[_64Bit]]]"  [arg-type]
```

Three lessons. A known dtype mismatch is caught (line 9). `NDArray[...]` means "any shape", so a 2-D matrix passes where a 1-D depth vector was meant (line 10, no error). An array built from a Python list has dtype `Any` (line 8) and passes everything. Shapes and dtypes of data read from files are therefore checked at runtime (`if depth.ndim != 1: raise ValueError(...)`), and the annotation documents the intent ([[N-Dimensional Array]], [[Defensive Programming]]).

## Advanced (L3)

### Variance

```mermaid
flowchart BT
    FR["FastaRecord"] -->|"matches structurally"| HS["HasSequence (Protocol)"]
    SFR["Sequence[FastaRecord]"] -->|"subtype: Sequence is covariant"| SHS["Sequence[HasSequence]"]
    LFR["list[FastaRecord]"] -. "NOT a subtype: list is invariant" .-> LHS["list[HasSequence]"]
```

A generic container `F` is **covariant** when $S <: T$ implies $F[S] <: F[T]$, **invariant** when no such implication holds. Read-only containers (`Sequence`, `Iterable`) are covariant; mutable ones (`list`, `dict`) are invariant, because a function receiving `list[HasSequence]` may append any `HasSequence`, for example a `Read`, to what the caller still believes is a `list[FastaRecord]`. The same rule surprises with numbers: given `def mean(values: list[float]) -> float`, the literal call `mean([10, 12, 0])` passes (mypy infers the literal as `list[float]` from the expected type), but `mean(depths)` with `depths: list[int]` is refused with the same `"list" is invariant` note. Parameters typed `Sequence[float]` accept both. Function types are the mirror image: a callback parameter is **contravariant**, so a filter written for any `HasSequence` can be passed where a `Callable[[FastaRecord], bool]` is expected, but a filter that needs a `FastqRecord` cannot (Exercise 4).

### Read-only versus settable protocol members

Declare the protocol member as a plain attribute (`sequence: str`, which means *settable*), keep the frozen `FastaRecord` of protocols.py, and call `first_base(item: HasSequence) -> str` on a record (line 19 of settable.py):

```text
settable.py:19: error: Argument 1 to "first_base" has incompatible type "FastaRecord"; expected "HasSequence"  [arg-type]
settable.py:19: note: Protocol member HasSequence.sequence expected settable variable, got read-only attribute
```

A frozen dataclass (a [[Value Object]]) cannot satisfy a protocol that may assign its attribute. Declare read-only members as `@property` in the protocol, as in `protocols.py`, and immutable records fit.

### Escape hatches, used at one boundary

`Any` turns checking off in both directions; `typing.cast(T, x)` returns `x` unchanged and only tells the checker to believe it;[^typing] `# type: ignore[code]` silences one error code on one line. Each is a claim nobody verifies, so confine them to the I/O boundary (JSON, a C extension, an untyped library) and convert there into typed values: parse once into a [[Value Object]], then let types carry the guarantees inward.

## Mathematical representation

A type $T$ denotes a set of values $[\![T]\!]$. **Subtyping** $S <: T$ means a value of $S$ can be used wherever a $T$ is expected; for classes it follows inheritance (nominal), for a protocol $P$ it holds when $S$ has every member of $P$ with compatible types (structural).

- **Union and narrowing.** $[\![A \mid B]\!] = [\![A]\!] \cup [\![B]\!]$. After the test `if m is None: raise`, the type of `m` is $(\texttt{Match} \mid \texttt{None}) \setminus \texttt{None} = \texttt{Match}$.
- **Functions.** $(A \to B) <: (A' \to B')$ iff $A' <: A$ (parameters contravariant) and $B <: B'$ (results covariant).
- **Variance of a generic $F$.** Covariant: $S <: T \Rightarrow F[S] <: F[T]$. Contravariant: $S <: T \Rightarrow F[T] <: F[S]$. Invariant: neither. A mutable container has both a "read" side (covariant) and a "write" side (a method taking an element, contravariant), so it must be invariant.
- **NewType.** `N = NewType("N", int)` adds $N <: \texttt{int}$ but not $\texttt{int} <: N$: an `N` works as an `int`, so `start + 1` is an `int`, while an `int` is refused where an `N` is expected.
- **Gradual typing.** `Any` is not a top type: `object` is a supertype of everything and allows no operation, whereas `Any` is *consistent* with every type in both directions and allows every operation unchecked.

## Computational representation

Annotations are ordinary objects evaluated when the `def` runs and kept on the function; nothing checks them at call time:[^typing]

```python
from typing import NewType, get_type_hints

ZeroBased = NewType("ZeroBased", int)

def to_one_based(start: ZeroBased) -> int:
    return start + 1

p = ZeroBased(99)
print(p, type(p).__name__, p == 99)
print(get_type_hints(to_one_based))
print(to_one_based(99.5))          # not enforced at runtime
```

```text
99 int True
{'start': __main__.ZeroBased, 'return': <class 'int'>}
100.5
```

The checker is a separate program: mypy parses the modules, infers a type for every expression, and compares it with the annotations. In the Lab it runs as `uv run mypy src` with `strict = true` in `pyproject.toml` ([[Static Analysis]]); `reveal_type(expr)` is the debugging tool.

## Worked example

> [!example] Encoding the empty case in the type
> 1. An untyped helper averages GC content over records of at least `min_len` bases: `sum(values) / len(values)`. On a sample where no contig reaches the threshold it raises `ZeroDivisionError`.
> 2. Typing it honestly: `def mean_gc(records: Iterable[HasSequence], min_len: int = 0) -> float | None`, returning `None` when no record passes. The type now states the edge case.
> 3. mypy propagates it to every caller. A report written as `f"mean GC {round(mean_gc(records, min_len=100), 3)}"` is refused:
>    ```text
>    mean_gc.py:21: error: Argument 1 to "round" has incompatible type "float | None"; expected "_SupportsRound2[float]"  [arg-type]
>    ```
> 4. The fix forces a decision: `m = mean_gc(records, min_len=100)`, then `"no contig >= 100 bp" if m is None else f"mean GC {m:.3f}"`.
> 5. What mypy cannot see: a record of length 0 still divides by zero inside `gc`. Types remove the `None` class of bugs; values still need tests ([[Unit Testing]]).

## Common misconceptions

> [!warning] "Annotations are checked when the function is called"
> `to_one_based(99.5)` returns `100.5` above. Only a static checker (or a library that reads `get_type_hints` and validates at runtime) uses annotations; plain Python never does.

> [!warning] "`Any` is the same as `object`"
> `x: object` permits no method call without narrowing; `x: Any` permits every call and checks none. Prefer `object` for "anything" and keep `Any` for unchecked boundaries.

> [!warning] "If an `int` fits a `float`, a `list[int]` fits a `list[float]`"
> `list` is invariant (Advanced). Accept `Sequence[float]` when the function only reads.

> [!warning] "`NDArray[np.float64]` checks the shape"
> It checks the dtype when known and accepts any shape (arrays.py, line 10). Validate `ndim` and `shape` at runtime.

## Exercises

> [!question] Exercise 1 (L2)
> Write signatures for: (a) a function that streams FASTA records and yields `(name, length)` pairs; (b) a function returning the first open reading frame as `(start, end)`, or nothing; (c) an index from chromosome name to sorted interval starts.

> [!success]- Solution
> (a) `def lengths(records: Iterable[FastaRecord]) -> Iterator[tuple[str, int]]`: abstract input (any iterable, including a generator), precise output. (b) `def first_orf(seq: str) -> tuple[int, int] | None`: the absence is part of the type, so callers must handle it. (c) `dict[str, list[int]]` for the built object; a function that only reads it should accept `Mapping[str, Sequence[int]]`.

> [!question] Exercise 2 (L2, Python + mypy)
> With `ZeroBased` and `OneBased` as above, write `bed_to_closed(start, end)` converting a 0-based half-open interval to 1-based closed coordinates, fully typed, and check it with `mypy --strict`.

> [!success]- Solution
> ```python
> def bed_to_closed(start: ZeroBased, end: ZeroBased) -> tuple[OneBased, OneBased]:
>     """[start, end) 0-based half-open -> [start + 1, end] 1-based closed."""
>     return OneBased(start + 1), OneBased(end)
>
> print(bed_to_closed(ZeroBased(0), ZeroBased(100)))   # (1, 100)
> ```
> mypy reports `Success: no issues found`. Note the asymmetry: the start shifts by one, the end keeps its integer but changes meaning ([[Genomic Coordinate System]]). Writing `OneBased(end)` explicitly is the point: the type forces you to state that the conversion was intended.

> [!question] Exercise 3 (L3)
> Show with a three-line function why accepting `list[FastaRecord]` where `list[HasSequence]` is expected would be unsound, and give the annotation that makes `report` accept both.

> [!success]- Solution
> `def add_read(items: list[HasSequence]) -> None: items.append(Read("r9", "ACGT", "IIII"))` is well typed, since a `Read` has a `sequence`. If `list[FastaRecord]` were accepted, the caller's "list of FASTA records" would now contain a `Read`, and code using `.name` or other `FastaRecord`-only attributes would fail. Mutation is the problem; `Sequence[HasSequence]` has no `append`, is covariant, and accepts both lists.

> [!question] Exercise 4 (L3, mypy)
> `keep(records: list[FastaRecord], pred: Callable[[FastaRecord], bool])` filters records. `FastqRecord` subclasses `FastaRecord`. Which of `is_long(r: HasSequence) -> bool` and `is_high_quality(r: FastqRecord) -> bool` can be passed as `pred`? Predict, then check.

> [!success]- Solution
> `is_long` is accepted: it works on anything with a sequence, so it certainly works on every `FastaRecord` (parameters are contravariant). `is_high_quality` is refused, because `keep` may call it on a plain `FastaRecord` without qualities:
> ```text
> callables.py:35: error: Argument 2 to "keep" has incompatible type "Callable[[FastqRecord], bool]"; expected "Callable[[FastaRecord], bool]"  [arg-type]
> ```

## Mastery checklist

- [ ] 1 Recognized: I can read `Iterable[str]`, `dict[str, int]`, `X | None`, `Protocol` and `NewType` in a signature and say what each allows.
- [ ] 2 Understood: I can explain why annotations are not enforced at runtime, how narrowing works, and the difference between `Any` and `object`.
- [ ] 3 Practiced: I can type a module with generics, a protocol and coordinate `NewType`s until `mypy --strict` passes, and interpret each error code.
- [ ] 4 Applied: in [[01-dna-engine]] or [[bio-core]], the public API passes `mypy --strict` in CI, with `Any` confined to the I/O boundary and array shapes checked at runtime.
- [ ] 5 Explained: I can teach variance (list versus `Sequence`, callbacks), read-only protocol members, and what `numpy.typing` can and cannot check.

## References

[^typing]: [[Python Documentation]], 3.13, Library Reference, `typing`: the runtime does not enforce annotations; `Any`, `Literal`, `NewType` (returns its argument at runtime), `Protocol` (structural subtyping), `cast` (returns the value unchanged), `get_type_hints`, generics.
[^abc]: [[Python Documentation]], 3.13, Library Reference, `collections.abc`: abstract base classes for containers (`Iterable`, `Iterator`, `Sized`, `Sequence`, `Mapping`).
[^re]: [[Python Documentation]], 3.13, Library Reference, `re`: `Pattern.match` returns `None` if the string does not match the pattern.
[^assert]: [[Python Documentation]], 3.13, Language Reference, "The assert statement": no code is emitted for `assert` when optimization is requested (`-O`).
[^typeparams]: [[Python Documentation]], 3.13, Language Reference, "Compound statements", type parameter lists: generic functions and classes declared with `[T]`, with optional bounds, new in 3.12.
[^itertools]: [[Python Documentation]], 3.13, Library Reference, `itertools.batched` (added in 3.12): batches as tuples.
