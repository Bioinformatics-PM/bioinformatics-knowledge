---
aliases:
  - Grinstead and Snell
  - Grinstead & Snell
tags:
  - type/source
  - domain/statistics
  - domain/mathematics
  - level/L2
kind: book
tier: A
authors:
  - Charles M. Grinstead
  - J. Laurie Snell
institution: American Mathematical Society
year: 1997
edition: "2nd"
url: "https://chance.dartmouth.edu/teaching_aids/books_articles/probability_book/book.html"
access: free
---

# Introduction to Probability (Grinstead)

> [!abstract]
> A free undergraduate probability textbook (Grinstead and Snell, 2nd edition, American Mathematical Society, 1997), distributed under the GNU Free Documentation License, whose Markov chain chapter is a classic treatment of absorbing and ergodic chains with matrix methods.

## Why this source

Its Markov chain chapter works with matrices from the start: canonical form of an absorbing chain, fundamental matrix, absorption probabilities and expected times, all with small worked examples and exercises. It complements [[Introduction to Probability (Blitzstein)]], which is stronger on intuition and conditioning, and it is free to download and redistribute.

## Coverage

| Part | Content | Vault notes |
|---|---|---|
| Ch. 11 "Markov Chains" | Transition matrices and $n$-step probabilities | [[Markov Chain]], [[Transition Matrix]] |
| Section 11.2 "Absorbing Markov Chains" | Canonical form, fundamental matrix, absorption probabilities, expected time to absorption | [[Absorbing Markov Chain]] |
| Later sections of ch. 11 | Ergodic chains and their long-run behaviour (not checked in this pass) | [[Stationary Distribution]] |

## How to use it

Read section 11.2 after [[Transition Matrix]]: it is the shortest route to computing absorption probabilities and times with one matrix inverse. Do its exercises by hand on small chains, then with NumPy on a Wright-Fisher chain ([[Genetic Drift]]).

## Caveats

- Verified in this pass (web search): authors, publisher (American Mathematical Society), second edition published in 1997, free availability (Dartmouth CHANCE site, AIM open textbook list) and the GNU Free Documentation License; chapter 11 "Markov Chains" with section 11.2 "Absorbing Markov Chains" covering the canonical form and absorption (LibreTexts copy of the book). A redistributed PDF carries a 2003 copyright notice for the GFDL release; the year above is the AMS edition.
- Numbering of sections after 11.2 and of individual theorems not checked.
