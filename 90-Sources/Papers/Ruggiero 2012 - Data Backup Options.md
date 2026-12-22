---
aliases:
  - Data Backup Options
  - US-CERT Data Backup Options
tags:
  - type/source
  - domain/scientific-practice
  - domain/computer-science
  - level/L2
kind: paper
tier: A
authors:
  - Paul Ruggiero
  - Matthew A. Heckathorn
institution: Carnegie Mellon University, for US-CERT
year: 2012
edition:
url: "https://www.yorkcounty.gov/DocumentCenter/View/11337/Data-Backup-Options"
access: free
---

# Ruggiero 2012 - Data Backup Options

> [!abstract]
> A short technical paper produced by Carnegie Mellon University for US-CERT (the US government's computer emergency readiness team) that compares backup options and recommends the 3-2-1 rule: three copies, on two different media, one of them off site.

## Why this source

The 3-2-1 rule is quoted everywhere, usually without a source. This paper is a government-commissioned statement of it, and CISA, the US cybersecurity agency, still lists "follow the 3-2-1 backup rule" as a basic step of its current backup guidance for businesses and for government bodies. It is written for non-specialists, which matches the L2 need: a rule a student can apply to a laptop, an external drive and an institutional server.

## Coverage

Citation: Ruggiero P, Heckathorn MA. "Data Backup Options". Carnegie Mellon University, produced for US-CERT (2012).

| Part | Content | Vault notes |
|---|---|---|
| 3-2-1 rule | Keep at least three copies of the data, on two different storage media, with one copy off site | [[Data Backup]] |
| Backup options | Comparison of storage options for backup copies (local media, remote and cloud storage) | [[Data Backup]] |
| CISA pages "Back up business data" (`https://www.cisa.gov/back-business-data`) and "Back up government data" (`https://www.cisa.gov/back-government-data`) | Current guidance: identify the data you cannot work without, then follow the 3-2-1 rule, described as a trusted guideline | [[Data Backup]] |

Cited in [[Data Backup]].

## How to use it

- L2: read the 3-2-1 section, then list every copy of one of your projects with its medium and its site, as in [[Data Backup]] Exercise 2.

## Caveats

- Written in 2012 for home and small-business users: it does not discuss versioned snapshots, ransomware or research-specific needs (raw data, archives), which [[Data Backup]] adds from other sources.
- The `url` is a copy of the PDF reposted by a county government; the original US-CERT address was not verified in this pass.
- Verified in this pass (web search): authors, year, Carnegie Mellon authorship for US-CERT, the recommendation of the 3-2-1 rule, and the two CISA pages. The full text could not be opened, so the wording of the rule is taken from search excerpts and from CISA's description, and the backup options are described by topic only.
