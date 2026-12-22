---
aliases:
  - Higham
  - Higham 2002
tags:
  - type/source
  - domain/mathematics
  - domain/computer-science
  - level/L3
  - level/M1
kind: book
tier: S
authors:
  - Nicholas J. Higham
institution: SIAM
year: 2002
edition: "2nd"
url: "https://doi.org/10.1137/1.9780898718027"
access: paid
---

# Accuracy and Stability of Numerical Algorithms (Higham)

> [!abstract]
> The reference monograph on how numerical algorithms behave in finite precision arithmetic: rounding error analysis, perturbation theory and the stability of algorithms for summation, polynomials, linear systems, least squares and more.

## Why this source

Where most numerical analysis books treat rounding errors in one chapter, this one is entirely about them. It combines algorithmic derivations, perturbation theory and rounding error analysis, and keeps software practice in view (LAPACK, MATLAB). It is the book to check when a note claims that an algorithm is stable, that a bound holds, or that a "naive" formula loses digits.

## Coverage

Citation: Higham NJ. *Accuracy and Stability of Numerical Algorithms*, 2nd ed. Society for Industrial and Applied Mathematics, Philadelphia (2002). ISBN 0-89871-521-0. doi:10.1137/1.9780898718027.

Coverage is described by topic; chapter numbers and titles beyond chapter 1 were not verified in this pass.

| Part | Content | Vault notes |
|---|---|---|
| Ch. 1 "Principles of Finite Precision Computation" | Relative error and significant digits, backward and forward error, conditioning, cancellation | [[Rounding Error]], [[Numerical Stability]], [[Condition Number]] |
| Floating-point arithmetic and summation (by topic) | Rounding error model, error bounds for recursive, pairwise and compensated summation | [[Floating-Point Arithmetic]], [[Numerical Stability]] |
| Linear systems and least squares (by topic) | Perturbation theory, condition numbers and their estimation, stability of LU, Cholesky and QR | [[Condition Number]], [[LU Decomposition]], [[QR Decomposition]], [[Numerical Linear Algebra]] |
| New in the 2nd edition | Symmetric indefinite and skew-symmetric systems, nonlinear systems and Newton's method | [[Root Finding]] |

## How to use it

- L3: read chapter 1 after [[Rounding Error]] and [[Numerical Stability]]; it is self-contained and full of small examples.
- M1: use the rest as a reference for a specific algorithm (summation, LU, QR) when the accuracy of a computation matters.

## Caveats

- Paid (SIAM). Dense and proof-oriented beyond chapter 1; a reference rather than a course.
- 2002: low-precision formats used in machine learning (bfloat16, float16 on GPUs) and fused multiply-add as a standard feature are treated in later papers, not here.
- Verified in this pass (web search): author, edition, publisher, year, ISBN, DOI, the title of chapter 1, the book's scope (finite precision behaviour, perturbation theory, rounding error analysis, emphasis on LAPACK and MATLAB) and the topics new in the 2nd edition. The topics listed for chapter 1 were not checked section by section, and other chapter titles and numbers were not checked: cite them at book level.
