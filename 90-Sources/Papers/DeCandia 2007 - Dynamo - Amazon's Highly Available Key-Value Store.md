---
aliases:
  - DeCandia 2007
  - Dynamo paper
tags:
  - type/source
  - domain/computer-science
  - level/L3
  - level/M1
kind: paper
tier: A
authors:
  - Giuseppe DeCandia
  - Deniz Hastorun
  - Madan Jampani
  - Gunavardhan Kakulapati
  - Avinash Lakshman
  - Alex Pilchin
  - Swaminathan Sivasubramanian
  - Peter Vosshall
  - Werner Vogels
journal: Proceedings of the 21st ACM Symposium on Operating Systems Principles (SOSP '07)
year: 2007
url: "https://doi.org/10.1145/1294261.1294281"
access: free
---

# DeCandia 2007 - Dynamo - Amazon's Highly Available Key-Value Store

> [!abstract]
> The paper describing Dynamo, the key-value store Amazon built to stay writable through failures by relaxing consistency, and the reference design for later key-value and wide-column systems.

## Why this source

Dynamo combined known distributed-systems techniques (consistent hashing, replication with quorums, object versioning with vector clocks, decentralized synchronization) into one production system and explained each trade-off with real requirements. It is the primary source for eventual consistency and for $N$, $R$, $W$ quorums as used in NoSQL stores.

## Coverage

Citation: DeCandia G, Hastorun D, Jampani M, Kakulapati G, Lakshman A, Pilchin A, Sivasubramanian S, Vosshall P, Vogels W. "Dynamo: Amazon's Highly Available Key-value Store". In *Proceedings of the 21st ACM Symposium on Operating Systems Principles (SOSP '07)*, Stevenson, Washington, October 2007, pp. 205-220. doi:10.1145/1294261.1294281.

| Part | Content | Vault notes |
|---|---|---|
| Requirements and interface | Primary-key-only `get`/`put` with opaque values; always-writeable design; eventual consistency | [[NoSQL Database]] |
| Partitioning and replication | Consistent hashing with virtual nodes; replication on $N$ nodes | [[NoSQL Database]] |
| Versioning and consistency | Vector clocks, application-assisted conflict resolution; quorum-like reads and writes with $R + W > N$; decentralized replica synchronization | [[NoSQL Database]], [[Database Transaction]] |

Cited in [[NoSQL Database]].

## How to use it

- L3: read the system architecture section with [[NoSQL Database]] (partitioning, replication, versioning, quorums).
- M1: read the experiences and lessons for the engineering trade-offs.

## Caveats

- Describes Amazon's internal system of 2007, not the later public DynamoDB service.
- Verified in this pass: authors, venue, date, DOI, and the abstract's claims (consistency sacrificed under some failure scenarios, object versioning, application-assisted conflict resolution, consistent hashing, quorum-like technique); the page range 205-220 is taken from the proceedings' file naming and the ACM record and should be checked before citing pages.
