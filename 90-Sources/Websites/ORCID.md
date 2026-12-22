---
aliases:
  - Open Researcher and Contributor ID
  - ORCID iD format
tags:
  - type/source
  - domain/scientific-practice
  - level/L2
kind: website
tier: A
authors: []
institution: ORCID
year: 2026
edition:
url: "https://support.orcid.org/hc/articles/360006897674"
access: free
---

# ORCID

> [!abstract]
> The non-profit registry that gives researchers a persistent identifier, the ORCID iD; its support article "Format of the ORCID iD" specifies the 16-character structure and the ISO/IEC 7064 MOD 11-2 check character.

## Why this source

Names are ambiguous (many "J. Smith", one person under several spellings); an ORCID iD identifies a person across papers, datasets and software, and DataCite and journal submission systems ask for it. The format article is the normative description needed to validate an iD in code.

## Coverage

| Part | Content | Vault notes |
|---|---|---|
| Support article "Format of the ORCID iD" | The iD is a 16-digit identifier expressed as an https URI (`https://orcid.org/...`), compatible with ISO 27729 (ISNI); a hyphen is inserted every 4 digits for readability; the last character is a checksum computed with ISO/IEC 7064:2003 MOD 11-2, a digit `0` to `9` or a capital `X` standing for 10; the article gives a sample check-digit function | [[Persistent Identifier]] |
| Whitepaper "Structure of the ORCID Identifier" (G. Bilder) | Background of the design; its revision history records the 2011 recommendation of ISO 7064 MOD 11-2 checksums | [[Persistent Identifier]] |

Cited in [[Persistent Identifier]].

## How to use it

- L2: read the format article, then implement the check-digit function and test it on iDs you know are valid (Exercise 2 of [[Persistent Identifier]]).

## Caveats

- The check character detects typing errors only; it does not prove that an iD is registered or belongs to the person who wrote it. Only a lookup in the registry does.
- Verified in this pass (web search): the format article (16 digits, https URI, ISNI compatibility, hyphens, MOD 11-2 check character with `X` = 10, presence of a sample function) and the existence and revision note of the whitepaper. The body of the sample function was not displayed in the search results; the algorithm implemented in [[Persistent Identifier]] is the standard MOD 11-2 procedure, checked there against its defining congruence.
