---
aliases:
  - Brent 1973
tags:
  - type/source
  - domain/computer-science
  - domain/mathematics
  - level/L3
  - level/M1
kind: book
tier: A
authors:
  - Richard P. Brent
institution: Prentice-Hall
year: 1973
edition: "1st (Dover reprint 2002, ISBN 0-486-41998-3)"
url: "https://maths-people.anu.edu.au/~brent/pub/pub011.html"
access: free
---

# Algorithms for Minimization without Derivatives (Brent)

> [!abstract]
> The book that introduced Brent's method: derivative-free algorithms for finding a zero of a function of one variable with guaranteed convergence, and for minimizing functions of one or several variables.

## Why this source

The original description of the zero-finder behind SciPy's `brentq` and of the one-dimensional minimizer behind `minimize_scalar(method="brent")`. It gives the theory (convergence of interpolation methods) and the algorithms with their safeguards, which is what a user needs to trust a bracketing solver.

## Coverage

Brent RP. *Algorithms for Minimization without Derivatives*. Prentice-Hall, Englewood Cliffs NJ (1973), Prentice-Hall Series in Automatic Computation, 195 pp., ISBN 0-13-022335-2. Reprinted unaltered by Dover (2002, ISBN 0-486-41998-3; 2013 reissue with a new preface). The author's publication page offers a scanned copy.

| Part | Content | Vault notes |
|---|---|---|
| Theory | Convergence of successive interpolation methods, the basis of the zero-finding and minimization algorithms | [[Root Finding]] |
| Zero finding | An algorithm with guaranteed convergence for finding a zero of a function on an interval where it changes sign | [[Root Finding]] |
| Minimization | Minimization of functions without computing derivatives | [[Optimization Problem]] |

## How to use it

- L3: read the zero-finding part after [[Root Finding]], to see how a bracketing method is made fast without losing its guarantee.
- M1: the minimization chapters, with [[Optimization]].

## Caveats

- 1973 text with ALGOL 60 and Fortran code; modern implementations (SciPy) differ in details and stopping rules.
- Verified in this pass (web search): author, publisher, year, series, page count, ISBNs of the original and Dover editions, the author's page for the book, and a contents summary that lists the theory chapter and the guaranteed-convergence zero-finder. Chapter numbers were not verified, so rows are by topic.
