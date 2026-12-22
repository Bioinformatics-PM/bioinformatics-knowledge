---
aliases:
  - Chen 1976
  - Entity-relationship model paper
tags:
  - type/source
  - domain/computer-science
  - level/L2
kind: paper
tier: A
authors:
  - Peter Pin-Shan Chen
journal: ACM Transactions on Database Systems
year: 1976
url: "https://doi.org/10.1145/320434.320440"
access: free
---

# Chen 1976 - The Entity-Relationship Model - Toward a Unified View of Data

> [!abstract]
> The paper that proposed the entity-relationship model: a description of the real world as entities and relationships among them, with a diagramming technique for database design, presented as a unified view of the network, relational and entity set models.

## Why this source

Schema design starts from the things a domain talks about and how they are linked, before any table exists. Chen gave that step a model and a diagram notation, written at MIT and published in the first issue of *ACM Transactions on Database Systems*. It is the primary source for the origin and intent of the model.

## Coverage

Citation: Chen PP. "The Entity-Relationship Model: Toward a Unified View of Data". *ACM Transactions on Database Systems* 1(1):9-36, March 1976. doi:10.1145/320434.320440.

| Part | Content | Vault notes |
|---|---|---|
| Model | Entities, relationships, entity sets and relationship sets, attributes and values | [[Entity-Relationship Model]] |
| Diagram | The entity-relationship diagram as a database design technique | [[Entity-Relationship Model]] |
| Unified view | Derivation of relational, network and entity set views from the E-R description | [[Entity-Relationship Model]], [[Relational Database]] |

## How to use it

- L2: read the introduction and the sections presenting the model and the diagram, with [[Entity-Relationship Model]]; the comparison with the network model can be skipped.

## Caveats

- Notation differs from modern tools (diamonds for relationships, rectangles for entities); textbooks such as [[Database System Concepts (Silberschatz)]] give the current conventions and mapping rules.
- Verified in this pass: author, title, journal, volume, issue, pages, March 1976, DOI, MIT affiliation, the abstract's claims (unified view of network, relational and entity set models; diagramming technique); free copies are hosted by several universities.
