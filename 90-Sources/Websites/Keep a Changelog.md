---
aliases:
  - keepachangelog
  - CHANGELOG convention
tags:
  - type/source
  - domain/computer-science
  - level/L2
kind: website
tier: B
authors:
  - Olivier Lacan
institution:
year:
edition: "1.1.0"
url: "https://keepachangelog.com/en/1.1.0/"
access: free
---

# Keep a Changelog

> [!abstract]
> A widely adopted convention for the `CHANGELOG.md` file of a project: a human-written list of notable changes per version, grouped by type.

## Why this source

It gives a changelog a fixed, predictable structure that users can scan before upgrading, and it pairs naturally with [[Semantic Versioning]]: the types of changes listed for a release justify its version number.

## Coverage

| Part | Content | Vault notes |
|---|---|---|
| Types of changes | Added (new features), Changed (changes in existing functionality), Deprecated (soon-to-be removed features), Removed (now removed features), Fixed (bug fixes), Security (vulnerabilities) | [[Software Release]] |
| Unreleased section | Keep an "Unreleased" section at the top to track upcoming changes, moved under a version heading at release time | [[Software Release]] |

Cited in [[Software Release]].

## How to use it

Read the single page once, copy its example structure into `CHANGELOG.md`, and add entries in the same pull request as the change ([[Version Control]]).

## Caveats

- A convention, not a standard body's specification; projects adapt it.
- A changelog is written for people; a dump of commit messages is not one.
- Verified in this pass (web search): the version 1.1.0 page, the six types of changes and the Unreleased section. Its other guiding principles (ordering, dates) were not checked here and are not cited.
