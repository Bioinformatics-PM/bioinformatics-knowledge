---
aliases:
  - DataCite Metadata Kernel
  - DataCite Schema
tags:
  - type/source
  - domain/scientific-practice
  - level/L2
  - level/L3
kind: website
tier: A
authors:
  - DataCite Metadata Working Group
institution: DataCite
year: 2024
edition: "4.6"
url: "https://datacite-metadata-schema.readthedocs.io/en/4.6/properties/overview/"
access: free
---

# DataCite Metadata Schema

> [!abstract]
> The metadata schema that DataCite, the DOI registration agency for research data, requires for every DOI it registers: a small set of mandatory properties (identifier, creator, title, publisher, publication year, resource type) plus recommended and optional ones.

## Why this source

When a dataset or a software release receives a DOI from a repository such as Zenodo, this is the record that goes with it. It is a compact, real-world answer to "what is the minimum description of a dataset?", with controlled lists for its coded values, which makes it a good model for writing and validating metadata records in code.

## Coverage

Version 4.6 was released on 5 December 2024; documentation for a version 4.7 (2026) also exists.

| Part | Content | Vault notes |
|---|---|---|
| Properties overview | Six mandatory properties, required for every DOI registration: Identifier (with a mandatory identifier type), Creator (name, with optional name identifier and affiliation), Title, Publisher, PublicationYear, ResourceType (with a mandatory general type) | [[Metadata]], [[Persistent Identifier]] |
| Appendix 1, `resourceTypeGeneral` | Controlled list of general resource types, for example `Audiovisual`, `Dataset` (data encoded in a defined structure), `Software` (software supporting scholarly research), `ComputationalNotebook`, `Text`; version 4.6 added `Award` and `Project` | [[Metadata]], [[Data Repository]] |

Cited in [[Metadata]] and [[Persistent Identifier]].

## How to use it

- L2: write the six mandatory properties for a dataset of your own, then compare with the record a repository generates when you deposit it ([[Data Repository]]).
- L3: read the recommended properties (related identifiers in particular) before linking a dataset to its paper and its software.

## Caveats

- Property names differ between the XML schema and the JSON of the DataCite REST API; check which serialization a tool expects.
- The schema evolves (4.6, then 4.7): cite the version used.
- Verified in this pass (web search): the six mandatory properties and their mandatory sub-properties (from the v4.4 mandatory-properties table and a Dublin Core summary of the schema), the 4.6 release date and changes, and the `resourceTypeGeneral` values listed above (4.5 and 4.6 appendix). The name-identifier schemes (such as ORCID) were not checked.
