---
aliases:
  - Adelson-Velsky 1962
  - Adel'son-Vel'skii and Landis 1962
  - AVL paper
tags:
  - type/source
  - domain/computer-science
  - level/L2
kind: paper
tier: S
authors:
  - G. M. Adel'son-Vel'skii
  - E. M. Landis
journal: Doklady Akademii Nauk SSSR
year: 1962
url: "https://www.mathnet.ru/eng/dan26964"
access: free
---

# Adelson-Velsky 1962 - An Algorithm for the Organization of Information

> [!abstract]
> The paper by Adel'son-Vel'skii and Landis that introduced the first self-balancing binary search tree, now called the AVL tree after their initials.

## Why this source

It is the origin of height-balanced search trees: a binary search tree in which the heights of the two subtrees of every node differ by at most one, restored by local rearrangements after each insertion, so that search and insertion take logarithmic time. Cite it for the history of [[Balanced Binary Search Tree|balanced search trees]]; learn the analysis from a textbook or course.

## Coverage

Citation: Adel'son-Vel'skii GM, Landis EM. "An algorithm for organization of information". *Doklady Akademii Nauk SSSR* 146(2):263-266 (1962), in Russian; English translation by M. J. Ricci in *Soviet Mathematics Doklady* 3:1259-1263 (1962).

| Part | Content | Vault notes |
|---|---|---|
| Height-balanced trees | Balance condition, rebalancing after insertion, logarithmic height | [[Balanced Binary Search Tree]], [[Binary Search Tree]] |

## How to use it

- L2 to L3: historical reference after [[MIT 6.006 - Introduction to Algorithms]] lecture 7 "Binary Trees, Part 2: AVL"; the course notes give the modern proofs.

## Caveats

- The original is in Russian; the English translation is in *Soviet Mathematics Doklady*. Catalogs vary in the title wording ("organization" or "the organization").
- Verified in this pass: authors, journal, volume, issue and pages of the Russian original (Math-Net.Ru record) and the volume and pages of the English translation. Details of the text (proofs, treatment of deletion) were not checked.
