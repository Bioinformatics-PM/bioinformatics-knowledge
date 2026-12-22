---
aliases:
  - Hypothesis (Python library)
  - Hypothesis docs
tags:
  - type/source
  - domain/computer-science
  - level/L2
  - level/L3
kind: tool
tier: C
authors:
  - HypothesisWorks contributors
institution: HypothesisWorks
year:
edition:
url: "https://hypothesis.readthedocs.io"
access: free
---

# Hypothesis Documentation

> [!abstract]
> The official documentation of Hypothesis, the property-based testing library for Python used by the [[Bioinformatics Lab]] with pytest.

## Why this source

The reference for the API: `@given`, strategies, `@example`, `assume`, settings, the example database, stateful and targeted testing. Tier C: it documents a tool; the method is described in [[MacIver 2019 - Hypothesis - A New Approach to Property-Based Testing]].

## Coverage

| Part | Content | Vault notes |
|---|---|---|
| `@given` | Turns a function into a Hypothesis test, the main entry point | [[Property-Based Testing]] |
| Strategies (`hypothesis.strategies`) | `text` draws strings from an `alphabet`; `integers`, `sampled_from`, `composite` for dependent draws; `filter` | [[Property-Based Testing]] |
| `@example`, `assume` | An explicit input always tried before generated ones; `assume` marks a test case as bad instead of failing | [[Property-Based Testing]] |
| Settings | `max_examples` (default 100), `deadline` (default 200 ms), `derandomize`, `database`, profiles | [[Property-Based Testing]] |
| Example database | Failing examples saved in `.hypothesis/examples` and replayed first on the next run | [[Property-Based Testing]] |
| Stateful testing, `target` | `RuleBasedStateMachine` for sequences of operations; `target()` guides the search by maximizing an observation | [[Property-Based Testing]] |

Cited in [[Property-Based Testing]]. Outputs shown in the vault come from Hypothesis 6.177.1 with pytest 9.1.1 and Python 3.13.

## How to use it

Start with the tutorial pages on `@given` and strategies, then the settings reference. Read stateful testing only when a test must exercise a sequence of operations (an index, a cache).

## Caveats

- Hypothesis releases very often; check `hypothesis.__version__` against the documentation, and the changelog when output formats change (recent versions print "Failing test case:" for the shrunk input).
- Verified in this pass: the documentation URL from the package metadata of Hypothesis 6.177.1 (`Project-URL: documentation`), its MPL-2.0 license, and the items listed above from the docstrings and default settings of that installed version.
