---
aliases:
  - NumPy docs
  - NumPy Reference
  - numpy.org documentation
tags:
  - type/source
  - domain/computer-science
  - level/L1
  - level/L2
  - level/L3
kind: website
tier: A
authors:
  - NumPy Developers
institution: NumPy project
year:
edition: "2.5"
url: "https://numpy.org/doc/stable/"
access: free
---

# NumPy Documentation

> [!abstract]
> The official documentation of NumPy, written by its maintainers: user guide, API reference for every function and class, and NEPs and release notes, versioned with each release.

## Why this source

It is the normative description of NumPy's API, as the [[Python Documentation]] is for the standard library: what a function returns, which algorithm a class implements, and which behaviour is guaranteed across versions. The paper [[Harris 2020 - Array Programming with NumPy]] explains the array model; this is where API-level claims (the default random generator, stream guarantees, sampler signatures) are checked. The reference pages are generated from the docstrings shipped with the library, so `help()` in an installed NumPy shows the same text for that version.

## Coverage

| Part | Content | Vault notes |
|---|---|---|
| Reference, "Random sampling" (`numpy.random`) | `default_rng` constructs a `Generator` around the default bit generator `PCG64`; a `Generator` turns the bits of a `BitGenerator` into variates of many distributions; the legacy `RandomState` (Mersenne Twister MT19937) is frozen by a compatibility guarantee, algorithmic improvements being reserved for `Generator` | [[Random Number Generation]], [[Random Variate Generation]] |
| "Parallel random number generation" | `SeedSequence.spawn` and `Generator.spawn` create independent child streams, which can themselves spawn; seeds built by adding a worker ID to a root seed can overlap between runs; with millions of streams `PCG64` has shown statistical weaknesses, and `PCG64DXSM` is the planned future default | [[Random Number Generation]] |
| Bit generator pages (`PCG64`, `PCG64DXSM`, `MT19937`, `Philox`, `SeedSequence`) | `PCG64`: O'Neill's permuted congruential generator, period $2^{128}$, arbitrary advancing, $2^{127}$ streams; `SeedSequence`: mixes entropy reproducibly into initial states, 128-bit entropy pool by default, fresh OS entropy when no seed is given | [[Random Number Generation]] |
| `Generator` distribution methods (`binomial`, `multinomial`, `hypergeometric`, `multivariate_hypergeometric`, `choice`) | Samplers used in population-genetic and resampling simulations, with array-valued parameters | [[Random Variate Generation]], [[Monte Carlo Method]] |

Cited in [[Random Number Generation]] and [[Random Variate Generation]].

## How to use it

- L1: the "Absolute beginners" guide and the reference page of each function you call, with [[N-Dimensional Array]].
- L2: the "Random sampling" section, read once from top to bottom before writing a simulation; then "Parallel random number generation" before running replicates on several cores.

## Caveats

- Check the version selector: pages exist per release, and behaviour of `Generator` methods may change between versions (unlike the frozen `RandomState`).
- The PCG64 statistical caveat concerns massively parallel use; the documentation describes the risk for thousands of streams as negligible.
- Verified in this pass: the parallel random number generation page (web search, versioned pages from 1.17 to the development docs), and the docstrings of NumPy 2.5.3 installed locally for `default_rng`, `PCG64`, `PCG64DXSM`, `RandomState`, `SeedSequence`, `Philox` and `Generator.spawn`. Release years of NumPy versions were not checked.
