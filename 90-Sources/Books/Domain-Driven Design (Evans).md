---
aliases:
  - DDD
  - Domain-Driven Design - Tackling Complexity in the Heart of Software
  - Blue Book
tags:
  - type/source
  - domain/computer-science
  - level/L2
  - level/L3
kind: book
tier: B
authors:
  - Eric Evans
institution: Addison-Wesley
year: 2003
edition: "1st"
url: "https://www.informit.com/store/domain-driven-design-tackling-complexity-in-the-heart-9780321125217"
access: paid
---

# Domain-Driven Design (Evans)

> [!abstract]
> The book that named the building blocks of a domain model (entities, value objects, services, aggregates) and argued that software should be organized around a model of its domain, shared with the domain experts.

## Why this source

It is the original source of the **entity versus value object** distinction that the [[Bioinformatics Lab]] uses for its domain model ([[bio-core]]): an entity is defined by an identity that persists through changes, a value object only by its attributes. Later books and blog posts restate these patterns; this is where they are defined, with the reasoning behind them. It is a design book by a recognized practitioner, not a course, hence tier B.

## Coverage

Citation: Evans E. *Domain-Driven Design: Tackling Complexity in the Heart of Software*. Addison-Wesley (2003). ISBN 0-321-12521-5.

| Part | Content | Vault notes |
|---|---|---|
| Ch. 5 "A Model Expressed in Software" | Associations; Entities (also called reference objects), modeling them and designing the identity operation; Value Objects; Services; Modules | [[Value Object]], [[Object-Oriented Programming]] |
| Supple design (later part, chapter not verified) | Side-effect-free functions, assertions, closure of operations | [[Value Object]], [[Functional Programming]] |
| Layered architecture and model-driven design | Isolating the domain from interface and infrastructure code | [[Layered Architecture]] |

## How to use it

- L2: read chapter 5 (entities and value objects) when writing the first typed domain objects of [[01-dna-engine]] and [[bio-core]]; it is short and language-agnostic.
- L3: the supple-design patterns, when a domain library grows and its API must stay small and predictable.
- Skip the long case studies on a first read; they are enterprise examples (shipping, finance).

## Caveats

- Examples are in Java and assume class-based object orientation; translate them to frozen dataclasses and protocols ([[Value Object]], [[Type Hint]]).
- Enterprise-oriented: aggregates, repositories and bounded contexts matter less for scientific libraries than entities and values.
- Verified in this pass: title, author, publisher, ISBN, and the title and sections of chapter 5 (Entities from p. 89, Value Objects from p. 97). Other chapter numbers and titles were not verified.
