---
aliases:
  - Layers
  - Layered Design
  - Separation of Layers
  - Architecture en couches
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Python Packaging]]"
  - "[[Value Object]]"
  - "[[Type Hint]]"
  - "[[Unit Testing]]"
related:
  - "[[Object-Oriented Programming]]"
  - "[[Functional Programming]]"
  - "[[Command-Line Interface]]"
  - "[[Directed Acyclic Graph]]"
  - "[[Topological Sort]]"
  - "[[Static Analysis]]"
  - "[[Defensive Programming]]"
projects:
  - "[[Bioinformatics Lab]]"
  - "[[biolab-web]]"
  - "[[bio-core]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Domain-Driven Design (Evans)]]"
  - "[[Wilson 2014 - Best Practices for Scientific Computing]]"
  - "[[Python Documentation]]"
---

# Layered Architecture

> [!abstract]
> Split a program into layers that depend only downward (interface, then domain, then algorithms), so that the science lives in tested libraries that a web API, a command line, a notebook or an AI assistant can all call, and none of them contains any of it.

## Definition

A **layered architecture** partitions a program into layers, each cohesive and depending only on the layers below it. Evans's layered architecture has four: **user interface** (presentation), **application** (the jobs the software performs, coordinating domain objects), **domain** (the concepts, rules and state of the subject: the model) and **infrastructure** (technical services such as persistence and messaging). Its central rule is to concentrate the domain code in one layer, isolated from interface and infrastructure code; upper layers call lower ones directly, and a lower layer communicates upward only through indirect mechanisms such as callbacks.[^evans4]

The [[Bioinformatics Lab]] applies this with three layers: **interface** (the FastAPI routes behind [[biolab-web]], command-line tools, notebooks), **domain** ([[bio-core]]: sequences, intervals, variants as [[Value Object|value objects]] with their invariants) and **algorithm** ([[bio-algorithms]], [[bio-simulation]]: pure functions on plain types). The API layer routes requests and contains no scientific logic.

## Why it matters

- **One implementation of the science.** GC content computed in the API route, again in the CLI and again in a notebook is three implementations that will drift apart. Modularizing code rather than copying it and re-using code rather than rewriting it are core practices of scientific computing;[^wilson] layers say *where* the single implementation lives.
- **Testable without the interface.** Domain and algorithm functions are tested with plain pytest calls ([[Unit Testing]], [[Property-Based Testing]]), without starting a web server or parsing command-line arguments.
- **Interfaces are replaceable.** The Lab's last rule puts AI after the ten projects, as an interface over a deterministic scientific engine, never as the engine: that is a layering rule.

## Core (L2)

### The three Lab layers

```mermaid
flowchart TB
    subgraph I["Interface: parse, validate input format, call, format output"]
        API["FastAPI route"]
        CLI["command line"]
        NB["notebook"]
    end
    subgraph D["Domain (bio-core): concepts and invariants"]
        SEQ["DNASequence, Interval, Variant"]
    end
    subgraph A["Algorithm (bio-algorithms): pure functions on plain types"]
        ALG["sliding windows, alignment, k-mers"]
    end
    API --> SEQ
    CLI --> SEQ
    NB --> SEQ
    SEQ --> ALG
```

| Layer | Contains | Must not contain |
|---|---|---|
| Interface | HTTP and CLI parsing, serialization, error translation (exception to HTTP 422 or exit code) | formulas, loops over bases, scientific defaults |
| Domain | value objects, validation of biological invariants, coordinate conventions, use of algorithms | HTTP, files, printing |
| Algorithm | pure functions on `str`, `int`, arrays; complexity guarantees | domain classes, I/O, global state |

### One computation, two interfaces

Each block below is one module; they are shown in dependency order and the cross-package imports appear as comments, so that the blocks also run as one script. The algorithm layer knows nothing about DNA; it computes a sliding fraction in $O(n)$ by updating a count:

```python
# src/bio_algorithms/windows.py
def sliding_fraction(text: str, symbols: str, window: int) -> list[float]:
    """Fraction of characters in `symbols` in each window of `text` (step 1), in O(n)."""
    if not 1 <= window <= len(text):
        raise ValueError("window must be between 1 and len(text)")
    hits = [c in symbols for c in text]
    count = sum(hits[:window])
    out = [count / window]
    for i in range(window, len(text)):
        count += hits[i] - hits[i - window]
        out.append(count / window)
    return out
```

The domain layer gives it a biological meaning and enforces the invariant once:

```python
# src/bio_core/sequence.py
from dataclasses import dataclass

# in the package: from bio_algorithms.windows import sliding_fraction


@dataclass(frozen=True, slots=True)
class DNASequence:
    bases: str

    def __post_init__(self) -> None:
        if not self.bases or set(self.bases) - set("ACGT"):
            raise ValueError("a DNASequence is a non-empty string over A, C, G, T")

    @classmethod
    def parse(cls, text: str) -> "DNASequence":
        return cls(text.strip().upper())


def gc_profile(seq: DNASequence, window: int) -> list[float]:
    return sliding_fraction(seq.bases, "GC", window)
```

The interface layer only translates. A FastAPI route and a CLI call the same function:

```python
# src/biolab_api/app.py
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

# in the package: from bio_core.sequence import DNASequence, gc_profile

app = FastAPI()


class GCRequest(BaseModel):
    sequence: str
    window: int


@app.post("/gc-profile")
def gc_profile_route(req: GCRequest) -> dict[str, list[float]]:
    try:
        return {"gc": gc_profile(DNASequence.parse(req.sequence), req.window)}
    except ValueError as err:
        raise HTTPException(status_code=422, detail=str(err)) from err
```

With FastAPI's test client (FastAPI 0.168.4, Python 3.13), posting `{"sequence": "acgtggccat", "window": 4}` returns status 200 and `{'gc': [0.5, 0.75, 0.75, 0.75, 1.0, 0.75, 0.5]}`; posting `ACGTNN` returns 422 with the domain's message. An `argparse` command calling `gc_profile(DNASequence.parse(args.sequence), args.window)` prints `0.50 0.75 0.75 0.75 1.00 0.75 0.50` for the same input. Neither interface contains a line of science: a bug fixed in `sliding_fraction` is fixed for both.

### The smart UI trap

Writing the loop over bases directly inside the route is faster on day one. Evans calls this the "Smart UI" anti-pattern: productive for simple applications, but the behaviour is not reused and there is no graceful path to richer behaviour.[^evans4] It is acceptable for a throwaway prototype, never in a Lab repository.

## Advanced (L3)

### Enforcing the direction

A rule nobody checks erodes. A test can parse every module with the standard `ast` module[^ast] and reject imports that point upward:

```python
import ast
from pathlib import Path

LAYER = {"biolab_api": 2, "bio_core": 1, "bio_algorithms": 0}   # interface > domain > algorithm


def upward_imports(src: Path) -> list[str]:
    """Imports from a module to a package of a higher layer (forbidden)."""
    problems = []
    for path in sorted(src.rglob("*.py")):
        here = LAYER[path.relative_to(src).parts[0]]
        for node in ast.walk(ast.parse(path.read_text())):
            if isinstance(node, ast.Import):
                names = [alias.name for alias in node.names]
            elif isinstance(node, ast.ImportFrom) and node.module:
                names = [node.module]
            else:
                continue
            for name in names:
                top = name.split(".")[0]
                if top in LAYER and LAYER[top] > here:
                    problems.append(f"{path.relative_to(src)}:{node.lineno} imports {name}")
    return problems
```

It returns `[]` on the package above. After a contributor adds `from bio_core.sequence import DNASequence` at the end of `windows.py`, it returns `['bio_algorithms/windows.py:16 imports bio_core.sequence']`, and `import bio_core.sequence` itself now fails with `ImportError: cannot import name 'DNASequence' from partially initialized module 'bio_core.sequence' (most likely due to a circular import)`. Upward imports create cycles; layers prevent them. When the layers are separate distributions, packaging enforces the rule too: `bio-algorithms` does not declare `bio-core` as a dependency in its `pyproject.toml` ([[Python Packaging]]), so an upward import fails in a clean install.

### Depending on abstractions

The domain sometimes needs something only an outer layer can provide: sequences from a FASTA file, a database or a remote archive. Instead of importing that code, the domain declares what it needs as a `typing.Protocol` (structural typing: any class with matching methods conforms),[^typing] and the outer layer passes an implementation in ([[Type Hint]]):

```python
from typing import Protocol


class SequenceSource(Protocol):            # declared by the domain layer
    def fetch(self, name: str) -> DNASequence: ...


def gc_of(source: SequenceSource, name: str, window: int) -> list[float]:
    return gc_profile(source.fetch(name), window)


class InMemorySource:                      # infrastructure, or a test double
    def __init__(self, records: dict[str, str]) -> None:
        self.records = records

    def fetch(self, name: str) -> DNASequence:
        return DNASequence.parse(self.records[name])


print([round(x, 3) for x in gc_of(InMemorySource({"chrT": "GGCCAT"}), "chrT", 3)])
# [1.0, 1.0, 0.667, 0.333]
```

`mypy --strict` accepts `InMemorySource` as a `SequenceSource` without inheritance. Tests pass an in-memory source; production passes a FASTA reader; the domain code is identical.

### Costs

Layers add files, indirection and decisions about where code belongs. A 50-line analysis script needs none of this; a library used by several projects and interfaces needs all of it. Evans's application layer is folded into the Lab's interface layer: the Lab's use cases are thin enough (parse, call one domain function, format) not to need a separate layer.

## Mathematical representation

Let $M$ be the set of modules and $E \subseteq M \times M$ the import relation ($(u, v) \in E$ when $u$ imports $v$). A **layering** is a function $\ell : M \to \{0, 1, \dots, L-1\}$, and the architecture is respected when

$$\forall (u, v) \in E:\quad \ell(u) \ge \ell(v).$$

> [!tip] In plain words
> An import may go down or stay at the same level, never up. Read $\forall$ as "for every". With the interface at level 2 and the storage at level 0, the interface may import the storage, not the other way round.

(A strict variant requires $\ell(u) - \ell(v) \in \{0, 1\}$: no skipping of layers.) **Claim**: if the import graph restricted to each layer is acyclic, the whole graph is acyclic. Proof: along any cycle $u_1 \to u_2 \to \dots \to u_1$, $\ell$ never increases and returns to its start, so it is constant: the cycle lies inside one layer, a contradiction. The import graph is then a [[Directed Acyclic Graph]], and a [[Topological Sort]] of it is a valid initialization order.

## Computational representation

In the Lab, each layer is a package or a distribution: `src/bio_algorithms/`, `src/bio_core/`, then the interface packages of each project and of the API ([[Python Packaging]]). The layer test above runs with the other tests in CI ([[Continuous Integration]]); dedicated import-contract checkers exist, but the 25-line test makes the rule explicit.

## Worked example

> [!example] Moving science out of a route
> A route reads `seq = req.sequence.upper(); gc = (seq.count("G") + seq.count("C")) / len(seq)`, and a notebook computes GC with a different rule for `N`.
> 1. **Find the science**: case folding, the alphabet rule, the formula. It goes down: the alphabet rule into `DNASequence` (domain), the counting into an algorithm function on `str`.
> 2. **Write the domain call**: `gc_profile(DNASequence.parse(text), window)`.
> 3. **Shrink the route** to parse, call, format, and translate `ValueError` into HTTP 422.
> 4. **Replace the notebook code** by the same call: both now agree on `N` (rejected by the domain).
> 5. **Add the layer test**, so the science cannot drift back up.

## Common misconceptions

> [!warning] "Layers are about performance"
> They are about dependencies and change. The function calls between layers cost nothing measurable next to the scientific computation; what layers buy is that the interface can change without touching the science, and the reverse.

> [!warning] "Validation belongs only in the interface"
> The interface validates the *format* (JSON shape, integer argument); the domain validates the *biology* (alphabet, coordinates, invariants), because the domain is also called from notebooks and other libraries that never pass through the interface ([[Defensive Programming]]).

> [!warning] "The algorithm layer should use the domain classes"
> Then algorithms can only run on domain objects, and the dependency points upward. Algorithms take plain types (`str`, arrays) and stay reusable; the domain adapts its objects to them.

## Exercises

> [!question] Exercise 1 (L2)
> Assign each item to the interface, domain or algorithm layer: (a) converting a 1-based closed interval to 0-based half-open; (b) the Smith-Waterman recurrence; (c) returning HTTP 404 for an unknown accession; (d) rejecting a variant whose reference allele does not match the genome; (e) printing a table of k-mer counts.

> [!success]- Solution
> (a) Domain: coordinate conventions belong with the value objects ([[Value Object]]). (b) Algorithm: a recurrence on strings and a scoring matrix. (c) Interface: translating a domain error into a transport status. (d) Domain: a biological invariant. (e) Interface: formatting output.

> [!question] Exercise 2 (L2)
> Why does the route catch `ValueError` instead of checking the alphabet itself?

> [!success]- Solution
> The alphabet rule is biology: it lives once in `DNASequence`. If the route also checked it, the two checks could diverge (one allowing `N`, the other not). The route's job is translation: a domain error becomes an HTTP 422 with the domain's message.

> [!question] Exercise 3 (L3, Python)
> Extend `upward_imports` into a strict checker that also rejects imports skipping a layer, and say whether the CLI in this note passes it.

> [!success]- Solution
> Replace the condition by `if top in LAYER and not 0 <= here - LAYER[top] <= 1:`, which forbids both upward imports and skips of two or more layers. The CLI and the route import only `bio_core` (one layer down), so the package passes; a route importing `bio_algorithms` directly would now be reported.

> [!question] Exercise 4 (L3)
> In which layer does a FASTA reader belong, and how does the domain get sequences without importing it?

> [!success]- Solution
> Reading files is infrastructure (outer layer, with the interface in the Lab's three-layer scheme): it knows about files and formats. Its output can be domain objects (`DNASequence`). The domain declares a `SequenceSource` protocol; the reader implements it, and the interface passes the reader to the domain function, as in Advanced.

## Mastery checklist

- [ ] 1 Recognized: I can name the Lab's three layers and Evans's four, and state the dependency rule.
- [ ] 2 Understood: I can explain why science out of the interface means one implementation, easier tests and replaceable interfaces.
- [ ] 3 Practiced: I can split a route that computes something into interface, domain and algorithm code, and write an import-direction test.
- [ ] 4 Applied: [[bio-core]], [[bio-algorithms]] and the API behind [[biolab-web]] follow the rule, checked in CI.
- [ ] 5 Explained: I can teach when layering pays off, how protocols invert dependencies, and why upward imports create cycles.

## References

[^evans4]: [[Domain-Driven Design (Evans)]], ch. 4 "Isolating the Domain": sections "Layered Architecture" (user interface, application, domain and infrastructure layers; concentrating the domain code in one layer), "Relating the Layers" (upper layers call lower ones; upward communication through callbacks or observers) and "The Smart UI 'Anti-Pattern'".
[^wilson]: [[Wilson 2014 - Best Practices for Scientific Computing]], "Don't repeat yourself (or others)": modularize code rather than copying and pasting; re-use code instead of rewriting it.
[^ast]: [[Python Documentation]], 3.13, Library Reference, `ast`: parsing source code into an abstract syntax tree, with `Import` and `ImportFrom` nodes.
[^typing]: [[Python Documentation]], 3.13, Library Reference, `typing.Protocol`: base class for protocol classes, used for structural subtyping (static duck typing).
