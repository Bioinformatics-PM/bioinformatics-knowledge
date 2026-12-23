---
aliases:
  - Value Type
  - Immutable Value
  - Domain Value Object
  - Objet valeur
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Object-Oriented Programming]]"
  - "[[Python Object Model]]"
  - "[[Functional Programming]]"
  - "[[Type Hint]]"
  - "[[Genomic Coordinate System]]"
related:
  - "[[Defensive Programming]]"
  - "[[Abstract Data Type]]"
  - "[[Hash Table]]"
  - "[[Property-Based Testing]]"
  - "[[Layered Architecture]]"
  - "[[VCF Format]]"
  - "[[Variant Normalization]]"
  - "[[Genomic Interval Arithmetic]]"
projects:
  - "[[bio-core]]"
  - "[[01-dna-engine]]"
  - "[[03-genome-diff]]"
  - "[[09-genome-browser]]"
sources:
  - "[[Domain-Driven Design (Evans)]]"
  - "[[Python Documentation]]"
  - "[[Tan 2015 - Unified Representation of Genetic Variants]]"
  - "[[GA4GH hts-specs]]"
  - "[[Sequence Ontology GFF3 Specification]]"
---

# Value Object

> [!abstract]
> A value object is a small immutable object defined only by its attributes, like a number: it validates and normalizes itself when created, so an invalid interval or a variant spelled two ways can never exist inside the program, and two equal values are interchangeable.

## Definition

A **value object** describes a characteristic of the domain and has no conceptual identity: two value objects with the same attributes are the same value. It is opposed to an **entity**, whose identity persists while its attributes change.[^evans5] Value objects are treated as immutable, and their operations are side-effect-free functions that return new values.[^evans] In Python the pattern is a `@dataclass(frozen=True)` whose `__post_init__` enforces the invariants; the generated `__eq__` compares fields and, with `eq` and `frozen` both true, a `__hash__` is generated, so values can be set members and dictionary keys.[^dataclasses] This note builds on the frozen, slotted `DNASequence` of [[Object-Oriented Programming]] and adds what makes the pattern useful in genomics: coordinate conversion at the boundary, canonical forms, and kinds of values.

## Why it matters

- **Validate once.** If `Interval` cannot be built with `start > end`, no function receiving one re-checks it, and an error points at the input line, not at a wrong overlap three steps later ([[Defensive Programming]]).
- **One coordinate system inside.** Files disagree (BED 0-based, VCF and GFF 1-based); the domain model does not. Factories convert at input, serializers at output ([[Genomic Coordinate System]]).
- **Comparison is the analysis.** [[03-genome-diff]] intersects variant call sets. The same indel can be written at several positions in a repeat; only a normalized value makes set operations exact ([[Variant Normalization]]).[^tan]
- **Safe sharing.** An immutable value can be cached, put in a set, or passed to a thread without defensive copies ([[Python Object Model]]).
- **Lab convention.** [[bio-core]] is the shared domain model: typed, validated, immutable objects, with tests on their invariants ([[Property-Based Testing]]).

## Core (L2)

### Five properties and their Python mechanism

| Property | Meaning | Python |
|---|---|---|
| Immutable | attributes never change after creation | `frozen=True` (assignment raises `FrozenInstanceError`)[^dataclasses] |
| Value equality | equal attributes, equal values; identity is irrelevant | generated `__eq__` and `__hash__` |
| Self-validating | an invalid value cannot be constructed | checks in `__post_init__`, raising `ValueError` |
| Canonical | one representation per meaning | normalization in `__post_init__` or in a factory |
| Side-effect-free operations | operations return new values | `dataclasses.replace`, `copy.replace` (3.13), new instances[^dataclasses][^copy] |

```mermaid
flowchart LR
    RAW["raw input<br/>BED line, VCF record"] --> F["factory at the boundary<br/>convert coordinates,<br/>check against the reference"]
    F --> C["constructor<br/>validate, normalize"]
    C -->|"invariant holds"| V["value object<br/>immutable, hashable"]
    C -->|"invariant fails"| E["ValueError<br/>naming the record"]
    V --> OPS["pure operations"] --> V
    V --> OUT["serializer at the boundary<br/>1-based, padded VCF"]
```

### An interval and a variant (`values.py`)

```python
import copy
from dataclasses import dataclass, replace

DNA = frozenset("ACGTN")

@dataclass(frozen=True, slots=True)
class Interval:
    """0-based, half-open [start, end) on a named sequence."""
    chrom: str
    start: int
    end: int
    def __post_init__(self) -> None:
        if not self.chrom:
            raise ValueError("empty sequence name")
        if not 0 <= self.start <= self.end:
            raise ValueError(f"invalid interval {self.chrom}:{self.start}-{self.end}")
    @classmethod
    def from_one_based(cls, chrom: str, first: int, last: int) -> "Interval":
        """1-based closed [first, last] (GFF, a browser locus) -> [first - 1, last)."""
        return cls(chrom, first - 1, last)
    @property
    def length(self) -> int:
        return self.end - self.start
    def overlaps(self, other: "Interval") -> bool:
        return self.chrom == other.chrom and self.start < other.end and other.start < self.end
    def intersection(self, other: "Interval") -> "Interval | None":
        if not self.overlaps(other):
            return None
        return Interval(self.chrom, max(self.start, other.start), min(self.end, other.end))
    def shift(self, offset: int) -> "Interval":
        return replace(self, start=self.start + offset, end=self.end + offset)

@dataclass(frozen=True, slots=True)
class Variant:
    """Reference bases [pos, pos + len(ref)) replaced by alt; 0-based, parsimonious."""
    chrom: str
    pos: int
    ref: str
    alt: str
    def __post_init__(self) -> None:
        ref, alt, pos = self.ref.upper(), self.alt.upper(), self.pos
        if bad := set(ref + alt) - DNA:
            raise ValueError(f"invalid bases {sorted(bad)}")
        if ref == alt:
            raise ValueError(f"REF equals ALT at {self.chrom}:{pos}: not a variant")
        while ref and alt and ref[-1] == alt[-1]:          # trim the shared suffix
            ref, alt = ref[:-1], alt[:-1]
        while ref and alt and ref[0] == alt[0]:            # then the shared prefix
            ref, alt, pos = ref[1:], alt[1:], pos + 1
        if pos < 0:
            raise ValueError(f"negative position {pos}")
        for name, value in (("ref", ref), ("alt", alt), ("pos", pos)):
            object.__setattr__(self, name, value)
    def left_aligned(self, reference: str) -> "Variant":
        """Shift a pure insertion or deletion to its leftmost equivalent position."""
        if self.ref and self.alt:
            return self
        allele, pos = self.ref or self.alt, self.pos
        while pos > 0 and reference[pos - 1] == allele[-1]:
            allele, pos = reference[pos - 1] + allele[:-1], pos - 1
        return Variant(self.chrom, pos, allele if self.ref else "", "" if self.ref else allele)
    @classmethod
    def from_vcf(cls, chrom: str, pos: int, ref: str, alt: str, reference: str) -> "Variant":
        """VCF fields (1-based POS, padded alleles) -> checked, normalized value."""
        start = pos - 1
        if reference[start:start + len(ref)] != ref.upper():
            raise ValueError(f"REF {ref} does not match the reference at {chrom}:{pos}")
        return cls(chrom, start, ref, alt).left_aligned(reference)
```

Design choices, each deliberate:

- **Internal convention.** Both classes are 0-based half-open, like Python slices; `from_one_based` and `from_vcf` are the only doors for 1-based input, where VCF `POS` is 1-based and indels carry a padding base.[^vcf][^gff]
- **Empty alleles.** Internally an insertion has `ref == ""` and a deletion `alt == ""`: the padding base is a file-format artefact, removed by trimming and added back only when writing VCF (Exercise 3).
- **Context-free versus contextual invariants.** The constructor checks what needs no context (alphabet, `REF != ALT`, `pos >= 0`) and makes the record **parsimonious**. Whether `REF` matches the genome, and the leftmost position of an indel in a repeat, need the reference sequence, so the factory `from_vcf` takes it.
- **`length`, not `__len__`.** With `__len__`, an empty interval would be falsy, and `if iv:` would silently mean "is non-empty" instead of "is not `None`".

```python
gene = Interval.from_one_based("chr7", 101, 300)          # a GFF feature, invented
probe = Interval("chr7", 250, 400)
print(gene, gene.length)
print(gene.intersection(probe), gene.shift(1000))
print(gene == Interval("chr7", 100, 300), gene is Interval("chr7", 100, 300))
print(copy.replace(gene, end=400))
for change in (lambda: replace(gene, start=500), lambda: setattr(gene, "start", 0)):
    try:
        change()
    except (ValueError, AttributeError) as e:
        print(type(e).__name__, e)
```

```text
Interval(chrom='chr7', start=100, end=300) 200
Interval(chrom='chr7', start=250, end=300) Interval(chrom='chr7', start=1100, end=1300)
True False
Interval(chrom='chr7', start=100, end=400)
ValueError invalid interval chr7:500-300
FrozenInstanceError cannot assign to field 'start'
```

`replace` builds the new object through `__init__`, so `__post_init__` runs again and the invariant cannot be bypassed by "editing" a value.[^dataclasses] `==` is true, `is` is false: two objects, one value.

## Advanced (L3)

### Value or entity?

| Thing | Model | Why |
|---|---|---|
| Interval, variant, codon, k-mer, sequence | value | defined entirely by its attributes; two equal ones are interchangeable |
| Sample, patient, sequencing run | entity | identified by an accession while its metadata, files and status change[^evans5] |
| Genotype call of one sample at one variant | value inside an entity | the call is a fact (immutable record); the sample it belongs to is tracked by identity |

The test is whether you would track the thing through changes. An entity holds values (a sample has intervals and calls); a value never holds a mutable entity, or it stops being a value.

### Kinds of values: a closed union with exhaustive matching

When kinds differ in fields, use one class per kind and a union type instead of a `kind` string, and let mypy check that every function handles every kind. The `type` statement (3.12) names the union; `assert_never` makes a missing case a type error.[^typestmt][^typing]

```python
from dataclasses import dataclass
from typing import assert_never

@dataclass(frozen=True, slots=True)
class Snv:                # chrom omitted for brevity
    pos: int
    ref: str
    alt: str

@dataclass(frozen=True, slots=True)
class Insertion:
    pos: int              # inserted before this 0-based position
    inserted: str

@dataclass(frozen=True, slots=True)
class Deletion:
    pos: int
    deleted: str

type Change = Snv | Insertion | Deletion

def length_change(c: Change) -> int:
    match c:
        case Snv():
            return 0
        case Insertion(inserted=s):
            return len(s)
        case Deletion(deleted=s):
            return -len(s)
        case _:
            assert_never(c)

print([length_change(c) for c in (Snv(10, "T", "C"), Deletion(2, "CA"))])
```

```text
[0, -2]
```

`mypy --strict` accepts this file. Adding an `Mnv` class to the union without a new `case` is reported at the `assert_never` line (Exercise 4). Class patterns match on the type and bind fields by keyword.[^match]

### Cost at scale

Validation and frozen assignment are not free: building 100,000 `Interval` objects took 41 ms against 11 ms for plain tuples on the machine used for this note (CPython 3.13, mean of 5 runs, about 4×). Per-object memory is in [[Python Object Model]]. Value objects belong at API boundaries, in parsers and in tests, and for thousands to a few million records; for tens of millions, keep columns of arrays ([[Data Frame]]) and convert one row into a value object when a function needs its invariants.

## Mathematical representation

**A value type as a refined product.** With field types $T_1, \dots, T_n$ and an invariant predicate $P$, the type is

$$V = \{\, x \in T_1 \times \dots \times T_n \mid P(x) \,\}, \qquad c(x) = \begin{cases} x & P(x) \\ \text{error} & \neg P(x) \end{cases}$$

and the constructor $c$ is the only way in. For `Interval`, $P(\text{chrom}, s, e) \iff \text{chrom} \neq \varepsilon \wedge 0 \le s \le e$, length $e - s$, and

$$[s, e) \cap [s', e') = [\max(s, s'),\ \min(e, e')) \quad \text{if } \max(s, s') < \min(e, e').$$

> [!tip] In plain words
> Among all the possible combinations of field values, keep only those that respect the rule $P$. The constructor $c$ is the guard at the door: a valid combination passes unchanged, an invalid one raises an error.
>
> Two stretches share what lies between the later of the two starts and the earlier of the two ends. For $[10, 50)$ and $[30, 80)$, that is $[30, 50)$, 20 bases. If the later start is not before the earlier end, they share nothing.

Coordinates map as $[a, b]_{\text{1-based closed}} \mapsto [a - 1, b)$ and VCF $\text{POS} = p \mapsto p - 1$.

**Canonical forms.** Let $R$ be raw representations and $\sim$ "means the same". A normalization $\nu : R \to R$ is **canonical** if $\nu(\nu(r)) = \nu(r)$ (idempotent) and $r \sim r' \iff \nu(r) = \nu(r')$. Then structural equality on normalized values *is* semantic equality, and hashing partitions $R$ into its equivalence classes: deduplicating a set is exact.

**Variants.** On a reference $G$, $(p, r, a)$ with $G[p : p + |r|] = r$ denotes the haplotype $h = G[0:p] \cdot a \cdot G[p + |r| :]$, and two variants are equivalent iff they give the same $h$. Trimming shared first and last bases yields a parsimonious record; shifting an indel left while $G[p-1]$ equals the allele's last base yields the leftmost one. Tan et al. call a record that is both left-aligned and parsimonious **normalized**.[^tan] Exercise 5 tests the canonical-form property on deletions in repeats.

## Computational representation

The two call sets below are invented on the invented reference `GGCACACACATT` (the repeat example of [[VCF Format]]). Comparing raw VCF tuples finds nothing in common; comparing values finds two shared variants:

```python
REF = "GGCACACACATT"                                       # invented reference, chr1
calls_a = [("chr1", 2, "GCA", "G"), ("chr1", 11, "T", "C")]
calls_b = [("chr1", 8, "ACA", "A"), ("chr1", 10, "AT", "AC"), ("chr1", 12, "T", "G")]
print("as tuples:", len(set(calls_a) & set(calls_b)), len(set(calls_a) | set(calls_b)))
va = {Variant.from_vcf(*c, reference=REF) for c in calls_a}
vb = {Variant.from_vcf(*c, reference=REF) for c in calls_b}
print("as values:", len(va & vb), len(va | vb))
for v in sorted(va | vb, key=lambda v: (v.chrom, v.pos)):
    print(v)
print(Variant("chr1", 7, "ACA", "A"))                       # trimmed, not left-aligned
try:
    Variant.from_vcf("chr1", 3, "GCA", "G", REF)            # REF shifted by one
except ValueError as e:
    print("ValueError:", e)
```

```text
as tuples: 0 5
as values: 2 3
Variant(chrom='chr1', pos=2, ref='CA', alt='')
Variant(chrom='chr1', pos=10, ref='T', alt='C')
Variant(chrom='chr1', pos=11, ref='T', alt='G')
Variant(chrom='chr1', pos=7, ref='AC', alt='')
ValueError: REF GCA does not match the reference at chr1:3
```

## Worked example

> [!example] Two spellings, one value
> 1. Call set A reports the deletion as `POS=2 REF=GCA ALT=G`, call set B as `POS=8 REF=ACA ALT=A`. Both delete one `CA` unit of the repeat `CACACACA`.
> 2. `from_vcf` subtracts 1 from `POS` and checks `REF` against the reference (`GCA` at 0-based 1, `ACA` at 7: both match).
> 3. The constructor trims: A becomes `pos=2, ref="CA", alt=""` (shared first base `G`); B becomes `pos=7, ref="AC", alt=""` (shared last base `A`). Equal meaning, different values: parsimony alone is not canonical.
> 4. `left_aligned` shifts B while the base before it equals the allele's last base: `AC`@7 → `CA`@6 → `AC`@5 → `CA`@4 → `AC`@3 → `CA`@2, where `G` stops it. Now A and B are the same value with the same hash.
> 5. The SNV spelled `POS=10 REF=AT ALT=AC` trims to `pos=10, T>C`, equal to A's `POS=11 T>C`. Result: 2 shared variants, 3 distinct, where raw tuples gave 0 and 5.

## Common misconceptions

> [!warning] "A frozen dataclass checks its field types"
> `Interval("chr7", 10.0, 20.5)` is accepted at runtime (floats compare fine with `0 <=`). Annotations are not enforced; mypy rejects the call (`Argument 2 to "Interval" has incompatible type "float"; expected "int"`), and a parser converting with `int(...)` closes the gap ([[Type Hint]]).

> [!warning] "Immutability means expensive copying"
> Because a value never changes, it is shared, never copied defensively. An "update" builds one small new object; the cost that matters is per-object overhead at millions of records (Advanced).

> [!warning] "Validating in the constructor is enough for variants"
> Context-free checks cannot see that `REF` disagrees with the genome or that an indel can move left. Those invariants need the reference, so they belong in a factory that receives it, and a raw constructor call can still create a valid but non-canonical value.

> [!warning] "Equal means identical"
> `gene == Interval("chr7", 100, 300)` is true and `is` is false. Compare values with `==`; identity matters only for entities.

## Exercises

> [!question] Exercise 1 (L2)
> Value or entity: a genomic interval, a biobank participant, a codon, an allele frequency estimated in one cohort, a sequencing flow cell, a k-mer count table being filled during a scan.

> [!success]- Solution
> Values: interval, codon (defined by their attributes), allele frequency (a measured number with its cohort and method as attributes; a new estimate is a new value). Entities: participant and flow cell (tracked by an identifier while their data change). The count table being filled is mutable working state, neither: freeze it (for example into a `Mapping` snapshot) once the scan ends, if it must be shared.

> [!question] Exercise 2 (L2)
> Why is `replace(gene, start=500)` safe while `object.__setattr__(gene, "start", 500)` outside `__post_init__` is not?

> [!success]- Solution
> `replace` creates a new object by calling `__init__`, so `__post_init__` runs and raises `ValueError: invalid interval chr7:500-300`.[^dataclasses] `object.__setattr__` bypasses the frozen guard and the validation: it mutates an object that others may share, may have used as a dictionary key (its hash changes, [[Hash Table]]), and leaves `start > end`. Reserve it for normalization inside `__post_init__`.

> [!question] Exercise 3 (L3, Python)
> Normalize the insertion `POS=10 REF=A ALT=ACA` on `GGCACACACATT`, write it back as a VCF record, and verify that both spellings give the same haplotype.

> [!success]- Solution
> ```python
> def to_vcf(v: Variant, reference: str) -> tuple[str, int, str, str]:
>     if v.ref and v.alt:
>         return v.chrom, v.pos + 1, v.ref, v.alt
>     pad = reference[v.pos - 1]          # requires pos > 0
>     return v.chrom, v.pos, pad + v.ref, pad + v.alt
>
> ins = Variant.from_vcf("chr1", 10, "A", "ACA", reference=REF)
> print(ins, to_vcf(ins, REF))
> # Variant(chrom='chr1', pos=2, ref='', alt='CA') ('chr1', 2, 'G', 'GCA')
> h1 = REF[:9] + "ACA" + REF[10:]          # apply the VCF record as written
> h2 = REF[:ins.pos] + ins.alt + REF[ins.pos:]
> print(h1, h2, h1 == h2)
> # GGCACACACACATT GGCACACACACATT True
> ```
> Trimming the shared `A` gives an insertion of `AC` before 0-based 9; left-alignment rotates it to `CA` before 2. VCF needs the padding base `G` (1-based `POS=2`).[^vcf] An insertion at position 0 has no preceding base: VCF then pads with the base after the event, a case this sketch does not handle.

> [!question] Exercise 4 (L3, mypy)
> Add `@dataclass(frozen=True, slots=True) class Mnv` (fields `pos, ref, alt`) to the `Change` union without touching `length_change`. What does `mypy --strict` report, and why is this better than a `kind: str` field?

> [!success]- Solution
> ```text
> kinds_mnv.py:37: error: Argument 1 to "assert_never" has incompatible type "Mnv"; expected "Never"  [arg-type]
> ```
> After the three cases, the only type left for `c` is `Mnv`, not `Never`, so the unhandled kind is reported at the exact function, before any data is processed. With `kind: str`, a new kind falls silently into a default branch.

> [!question] Exercise 5 (L3, Python + Hypothesis)
> State and test the canonical-form property: deleting any copy of a repeated unit, then left-aligning, gives one and the same value, and left-aligning twice changes nothing.

> [!success]- Solution
> ```python
> from hypothesis import given, strategies as st
> # Variant: the class of values.py above (same session, or save it as values.py and import it)
>
> UNIT = st.text(alphabet="ACGT", min_size=1, max_size=3)
>
> @given(unit=UNIT, copies=st.integers(2, 6), k=st.integers(0, 5),
>        left=st.text(alphabet="ACGT", max_size=4), right=st.text(alphabet="ACGT", max_size=4))
> def test_deletions_in_a_repeat_normalize_to_one_value(unit, copies, k, left, right):
>     reference = left + unit * copies + right
>     k = k % copies                                  # which copy of the unit is deleted
>     start = len(left) + k * len(unit)
>     v = Variant("chr1", start, unit, "").left_aligned(reference)
>     first = Variant("chr1", len(left), unit, "").left_aligned(reference)
>     assert v == first                               # every spelling, one value
>     assert v.left_aligned(reference) == v           # normalization is idempotent
>     haplotype = reference[:v.pos] + reference[v.pos + len(v.ref):]
>     assert haplotype == reference[:start] + reference[start + len(unit):]
>
> test_deletions_in_a_repeat_normalize_to_one_value()
> print("property held on all generated examples")
> ```
> It passes (Hypothesis 6.177). The third assertion is essential: without it, a `left_aligned` that moved deletions to position 0 would satisfy the first two. Equality, idempotence and preserved meaning together are the definition of a canonical form ([[Property-Based Testing]]).

## Mastery checklist

- [ ] 1 Recognized: I can define a value object, contrast it with an entity, and name the five properties.
- [ ] 2 Understood: I can explain why validation, normalization and coordinate conversion belong at construction and at the boundary, and why equality then matches meaning.
- [ ] 3 Practiced: I can write frozen, slotted, validated `Interval` and `Variant` classes with factories, `replace`-based operations and a closed union checked by mypy.
- [ ] 4 Applied: in [[bio-core]] and [[03-genome-diff]], call sets are compared as sets of normalized values, with property-based tests on the invariants.
- [ ] 5 Explained: I can teach context-free versus contextual invariants, canonical forms, and when to drop objects for columns.

## References

[^evans5]: [[Domain-Driven Design (Evans)]], ch. 5 "A Model Expressed in Software", sections "Entities (a.k.a. Reference Objects)" and "Value Objects": entities defined by a continuous identity, value objects by their attributes, with no conceptual identity.
[^evans]: [[Domain-Driven Design (Evans)]]: value objects treated as immutable; side-effect-free functions (chapter not verified).
[^dataclasses]: [[Python Documentation]], 3.13, Library Reference, `dataclasses`: generated `__eq__`, `__hash__` with `eq` and `frozen`, `FrozenInstanceError`, `__post_init__`, `object.__setattr__` in frozen classes, `replace` creating a new object through `__init__`.
[^copy]: [[Python Documentation]], 3.13, Library Reference, `copy.replace` (added in 3.13).
[^typing]: [[Python Documentation]], 3.13, Library Reference, `typing.assert_never`: a call the type checker must prove unreachable.
[^typestmt]: [[Python Documentation]], 3.13, Language Reference, "Simple statements", the `type` statement (type aliases, new in 3.12).
[^match]: [[Python Documentation]], 3.13, Language Reference, "Compound statements", the `match` statement: class patterns with keyword sub-patterns.
[^vcf]: [[GA4GH hts-specs]], `VCFv4.5`, fixed fields: `POS` is 1-based; REF and ALT of insertions and deletions include the preceding base (or the following one at position 1).
[^gff]: [[Sequence Ontology GFF3 Specification]], version 1.26, columns 4-5: 1-based start and end, start ≤ end.
[^tan]: [[Tan 2015 - Unified Representation of Genetic Variants]], *Bioinformatics* 31(13):2202-2204: inconsistent representations of the same variant; a normalized entry is left-aligned and parsimonious.
