---
aliases:
  - Kleinberg impossibility theorem
tags:
  - type/source
  - domain/computer-science
  - domain/statistics
  - level/M1
kind: paper
tier: S
authors:
  - Jon Kleinberg
journal: "Advances in Neural Information Processing Systems 15 (NIPS 2002)"
year: 2002
url: "https://papers.nips.cc/paper_files/paper/2002/hash/43e4e6a6f341e00671e123714de019a8-Abstract.html"
access: free
---

# Kleinberg 2002 - An Impossibility Theorem for Clustering

> [!abstract]
> An axiomatic view of clustering: no clustering function can be scale-invariant, rich and consistent at the same time, so every method gives up at least one natural property.

## Why this source

A short, readable theorem that explains why there is no single best clustering method, with single linkage as the running example.

## Coverage

Citation: Kleinberg J. "An impossibility theorem for clustering". *Advances in Neural Information Processing Systems 15* (NIPS 2002), pp. 463-470.

| Part | Content | Vault notes |
|---|---|---|
| Setting | A clustering function maps a distance function on $n \ge 2$ points to a partition | [[Clustering]], [[Distance Metric]] |
| Properties | Scale-invariance (no built-in length scale), richness (every partition is achievable), consistency (shrinking within-cluster and stretching between-cluster distances keeps the partition) | [[Clustering]] |
| Theorem | No clustering function satisfies all three; single linkage with suitable stopping conditions satisfies any two | [[Clustering]], [[Hierarchical Clustering]] |

Cited in [[Clustering]].

## How to use it

- M1: read after [[Clustering]] and [[Hierarchical Clustering]]; the proof is a few pages.

## Caveats

- Verified in this pass: author, title, proceedings, year, pages, the proceedings record (whose identifier forms the `url`), and the three properties and main theorem. The statement about single linkage satisfying each pair is recalled from the paper and was not re-read in this pass.
- Later work proposes alternative axioms (for example for hierarchical clustering) under which possibility results hold.
