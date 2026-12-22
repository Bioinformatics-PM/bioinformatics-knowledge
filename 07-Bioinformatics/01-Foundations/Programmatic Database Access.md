---
aliases:
  - Programmatic Access
  - Database API
  - Web API Access
  - REST API Access
  - Accès programmatique aux bases de données
tags:
  - type/concept
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Biological Database]]"
  - "[[Accession Number]]"
  - "[[Data Serialization]]"
  - "[[Python Programming]]"
related:
  - "[[Literature Search]]"
  - "[[Identifier Mapping]]"
  - "[[Reproducibility]]"
  - "[[Embedded Database]]"
  - "[[Workflow Provenance]]"
  - "[[Reference Data Management]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[NCBI E-utilities]]"
  - "[[NCBI]]"
  - "[[Ensembl]]"
  - "[[UniProt]]"
  - "[[Python Documentation]]"
  - "[[Biopython]]"
---

# Programmatic Database Access

> [!abstract]
> Programmatic database access means fetching records with HTTP requests written by a program instead of clicks in a browser: NCBI's E-utilities, the Ensembl REST API and the UniProt REST API all answer URLs, and a well-behaved client builds those URLs correctly, respects the published rate limits, retries politely, caches responses with the release they came from, and records what it asked.

## Definition

**Programmatic database access** is the retrieval of database records through a documented web interface (API), by sending HTTP requests built from a base URL, an endpoint and parameters, and parsing the response (JSON, XML, FASTA, TSV). NCBI's interface is the E-utilities, server-side programs reached through URLs that start with `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/`;[^eutils] Ensembl and UniProt expose REST APIs at `rest.ensembl.org` and `rest.uniprot.org`.[^ensembl][^uniprot] Each service publishes usage rules, rate limits above all, that clients must follow.

## Why it matters

- **Reproducibility.** A download made by a script, with its URL, date and database release recorded, can be rerun and audited; a download by hand cannot ([[Reproducibility]]).
- **Scale.** Fetching 10,000 records, or mapping 20,000 identifiers ([[Identifier Mapping]]), is a loop, not an afternoon of clicking.
- **Pipelines.** Reference data and annotations enter [[10-genomic-pipeline]] this way, and NCBI describes the E-utilities as the programming interface to its 31 repositories and knowledgebases.[^ncbi]
- **Being blocked.** Ignoring limits gets requests refused and, at NCBI, keys and IP addresses cut off until the client is registered:[^eutils] a client that does not throttle fails at scale.

## Core (L2)

### One request, five concerns

```mermaid
flowchart LR
  Q[question] --> U[build URL]
  U --> C{in cache for this release?}
  C -- yes --> P[parse]
  C -- no --> L[wait for rate limiter]
  L --> S[send request]
  S -- 200 --> W[store in cache] --> P
  S -- 429 or 5xx --> B[back off: Retry-After or exponential] --> L
  S -- other 4xx --> E[stop: fix the request]
  P --> R[record URL, date, release]
```

1. **Build** the URL with a library that percent-encodes parameters (`urllib.parse.urlencode`), never by string concatenation;[^python] the PubMed version of this step is in [[Literature Search]].
2. **Throttle** to the published rate.
3. **Retry** only what is worth retrying: `429 Too Many Requests` and `5xx` server errors, after a delay; a `4xx` such as `400 Bad Request` or `404 Not Found` will fail again.[^python]
4. **Cache** successful responses, keyed by the request and the database release.
5. **Record** provenance and parse the body ([[Data Serialization]]).

### Three services

| | NCBI E-utilities | Ensembl REST | UniProt REST |
|---|---|---|---|
| Base | `eutils.ncbi.nlm.nih.gov/entrez/eutils/` | `rest.ensembl.org` | `rest.uniprot.org` |
| Style | one program per task: ESearch (query → IDs), EFetch (IDs → records), ESummary and others[^eutils] | resource paths, e.g. `/lookup/id/{id}`, `/xrefs/id/{id}`, format chosen by `content-type`[^ensembl] | resources per database, e.g. `/uniprotkb/{accession}`, `/uniprotkb/search` with `field:value` queries, `/uniprotkb/stream` for bulk downloads (up to 10 million entries)[^uniprot] |
| Documented limit | 3 requests/s without key; with an `api_key`, 10/s by default[^eutils] | 55,000 requests per hour, an average of 15/s, reported in `X-RateLimit-*` headers[^ensembl] | see the current documentation |
| Identify yourself | `tool` and `email` parameters, registered with NCBI[^eutils] | | |
| When limited | error message | `Retry-After` header with the delay to wait (status 429 in recent material, 403 in older)[^ensembl] | |

Limits and parameters change: read each service's current documentation before relying on a number, and treat this table as the shape of the problem.

### Rate limits apply to you, not to your loop

A limit counts requests from one IP address or one key. Parallel workers share it: with one API key used on several machines, NCBI counts their sum against 10/s and refuses all of them when it is exceeded.[^eutils] One limiter must therefore sit in front of every worker. The simplest limiter spaces requests by at least $1/r$ seconds; a token bucket allows short bursts, at a cost (Exercise 4).

## Advanced (L3)

- **Batch instead of looping.** Many endpoints take lists: EFetch takes a list of UIDs,[^eutils] and NCBI's History server can keep a result set on the server so that later calls refer to it instead of resending the IDs.[^eutils] UniProt offers paginated search and a stream endpoint for bulk retrieval.[^uniprot] One request for 200 IDs costs one unit of the rate limit; 200 requests cost 200 (Exercise 2).
- **Asynchronous jobs.** UniProt's ID mapping is a job: the client submits it to `/idmapping/run`, then polls for completion and fetches the results.[^uniprot] Polling is itself rate-limited and must back off.
- **Caching is provenance.** A cache keyed only by URL silently serves last year's annotation after a release. Key it by request *and* release (or download date with an expiry), never by credentials, and store the date: the cache then doubles as the record of what the analysis saw ([[Workflow Provenance]], [[Reference Data Management]]). A file-based [[Embedded Database]] such as SQLite is enough.
- **Test offline.** Code that takes its transport, clock and sleep function as parameters can be tested against a fake server with invented responses, deterministically and without hitting the real service (as below). The real transport is then a few lines of `urllib.request`.[^python]
- **Libraries.** `Bio.Entrez` ([[Biopython]]) builds the same E-utilities URLs;[^biopython] a library saves parsing work but does not decide the batch size, the cache or the provenance record for you.

## Mathematical representation

- **Spacing.** A limiter with rate $r$ sends request $i$ at $t_i \ge t_{i-1} + 1/r$, so $N$ requests take at least $(N - 1)/r$ seconds; with a cache hit rate $h$, at least $(N(1 - h) - 1)/r$.
- **Batching.** With batches of $b$ identifiers, $N$ identifiers need $\lceil N / b \rceil$ requests.
- **Backoff.** After the $k$-th consecutive failure ($k = 0, 1, \dots$), wait $d_k = \min(c, \beta \cdot 2^k)$ for base $\beta$ and cap $c$, unless the server sends `Retry-After`. Without the cap, $K$ failures cost $\beta(2^K - 1)$ seconds in total.
- **Token bucket.** Capacity $B$, refill rate $r$: the number of requests in any time window of length $\tau$ is at most $B + r\tau$ (the bucket starts with at most $B$ tokens and gains at most $r\tau$). A spacing limiter is the case $B = 1$.

## Computational representation

Standard library only. URLs for the three services, a canonical cache key, a SQLite cache keyed by release, a spacing rate limiter, and a fetch loop with retries. The network was blocked where this note was written: the real transport is defined but not called, and the demonstration runs against a fake server whose responses are **invented** (simplified shapes, not real API output).

```python
import json, sqlite3, time, urllib.error, urllib.request
from urllib.parse import parse_qsl, urlencode, urlsplit

EUTILS = "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/"
ENSEMBL = "https://rest.ensembl.org"
UNIPROT = "https://rest.uniprot.org"
IDENTITY = {"tool": "course-notes-demo", "email": "you@example.org"}   # placeholders: use your own

def eutils(tool, **params):
    return f"{EUTILS}{tool}.fcgi?{urlencode({**params, **IDENTITY})}"

def ensembl(path, **params):
    return f"{ENSEMBL}{path}?{urlencode({'content-type': 'application/json', **params})}"

def uniprot(path, **params):
    return f"{UNIPROT}{path}" + (f"?{urlencode(params)}" if params else "")

URLS = [eutils("esearch", db="gene", term="TP53[sym] AND human[orgn]", retmode="json"),
        ensembl("/lookup/id/ENSG00000141510"),
        uniprot("/uniprotkb/P04637.fasta"),
        uniprot("/uniprotkb/search", query="gene:TP53 AND organism_id:9606 AND reviewed:true",
                fields="accession,gene_names", format="tsv")]
for u in URLS:
    print(u)

def cache_key(url, drop=("api_key", "tool", "email")):
    """Canonical form: parameters sorted, credentials and identity removed."""
    parts = urlsplit(url)
    query = sorted((k, v) for k, v in parse_qsl(parts.query) if k not in drop)
    return f"{parts.scheme}://{parts.netloc}{parts.path}?{urlencode(query)}"

class Cache:
    """Responses in SQLite, keyed by canonical URL, with the time and the release they were fetched for."""
    def __init__(self, path=":memory:"):
        self.db = sqlite3.connect(path)
        self.db.execute("CREATE TABLE IF NOT EXISTS r (key TEXT PRIMARY KEY, fetched REAL, release TEXT, body TEXT)")
    def get(self, url, release):
        row = self.db.execute("SELECT body FROM r WHERE key = ? AND release = ?",
                              (cache_key(url), release)).fetchone()
        return row[0] if row else None
    def put(self, url, release, body, now):
        self.db.execute("INSERT OR REPLACE INTO r VALUES (?, ?, ?, ?)", (cache_key(url), now, release, body))
        self.db.commit()

class RateLimiter:
    """At most `rate` requests per second: requests are spaced by at least 1/rate seconds."""
    def __init__(self, rate, clock=time.monotonic, sleep=time.sleep):
        self.interval, self.clock, self.sleep, self.next_free = 1.0 / rate, clock, sleep, 0.0
    def wait(self):
        now = self.clock()
        if now < self.next_free:
            self.sleep(self.next_free - now)
            now = self.next_free
        self.next_free = now + self.interval

def urllib_transport(url):
    """The real transport (not run here: the network is blocked)."""
    req = urllib.request.Request(url, headers={"User-Agent": "course-notes-demo/0.1"})
    try:
        with urllib.request.urlopen(req, timeout=30) as r:
            return r.status, dict(r.headers), r.read().decode()
    except urllib.error.HTTPError as e:
        return e.code, dict(e.headers), e.read().decode()

def fetch(url, transport, limiter, cache, release, sleep, clock, max_tries=4, base=1.0):
    """Cache first; then rate-limited requests, retrying 429 and 5xx with Retry-After or exponential backoff."""
    body = cache.get(url, release)
    if body is not None:
        return body, "cache"
    for attempt in range(max_tries):
        limiter.wait()
        status, headers, body = transport(url)
        if status == 200:
            cache.put(url, release, body, clock())
            return body, "network"
        if status == 429 or status >= 500:
            sleep(float(headers.get("Retry-After", base * 2 ** attempt)))
            continue
        raise RuntimeError(f"HTTP {status}: {url}")
    raise RuntimeError(f"gave up after {max_tries} tries: {url}")

# ---- offline demonstration: a fake clock and a fake server with INVENTED responses ----
class FakeClock:
    def __init__(self):
        self.t = 0.0
    def now(self):
        return self.t
    def sleep(self, d):
        self.t += d

INVENTED = {  # simplified shapes, invented content: never real API output
    "esearch": json.dumps({"esearchresult": {"count": "1", "idlist": ["7157"]}}),
    "lookup": json.dumps({"id": "ENSG00000141510", "display_name": "TP53", "object_type": "Gene"}),
}
clock, log, refused_once = FakeClock(), [], set()

def fake_transport(url):
    kind = "esearch" if "esearch" in url else "lookup"
    if kind == "lookup" and url not in refused_once:          # the server refuses the first try
        refused_once.add(url)
        log.append((round(clock.now(), 3), kind, 429))
        return 429, {"Retry-After": "2"}, ""
    log.append((round(clock.now(), 3), kind, 200))
    return 200, {}, INVENTED[kind]

limiter, cache = RateLimiter(3, clock.now, clock.sleep), Cache()
plan = [URLS[0], URLS[1], URLS[0] + "&api_key=SECRET", URLS[1], URLS[0]]
for url in plan:
    body, source = fetch(url, fake_transport, limiter, cache, "release-1", clock.sleep, clock.now)
    print(f"t={clock.now():5.3f}  {source:7s} {json.loads(body)}")
print("server calls:", log)
print("cache keys:", [k for (k,) in cache.db.execute("SELECT key FROM r")])
```

```text
https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=gene&term=TP53%5Bsym%5D+AND+human%5Borgn%5D&retmode=json&tool=course-notes-demo&email=you%40example.org
https://rest.ensembl.org/lookup/id/ENSG00000141510?content-type=application%2Fjson
https://rest.uniprot.org/uniprotkb/P04637.fasta
https://rest.uniprot.org/uniprotkb/search?query=gene%3ATP53+AND+organism_id%3A9606+AND+reviewed%3Atrue&fields=accession%2Cgene_names&format=tsv
t=0.000  network {'esearchresult': {'count': '1', 'idlist': ['7157']}}
t=2.333  network {'id': 'ENSG00000141510', 'display_name': 'TP53', 'object_type': 'Gene'}
t=2.333  cache   {'esearchresult': {'count': '1', 'idlist': ['7157']}}
t=2.333  cache   {'id': 'ENSG00000141510', 'display_name': 'TP53', 'object_type': 'Gene'}
t=2.333  cache   {'esearchresult': {'count': '1', 'idlist': ['7157']}}
server calls: [(0.0, 'esearch', 200), (0.333, 'lookup', 429), (2.333, 'lookup', 200)]
cache keys: ['https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=gene&retmode=json&term=TP53%5Bsym%5D+AND+human%5Borgn%5D', 'https://rest.ensembl.org/lookup/id/ENSG00000141510?content-type=application%2Fjson']
```

The identifiers in the URLs are real (NCBI Gene 7157, `ENSG00000141510` and `P04637` are human *TP53* and its protein, see [[Identifier Mapping]]); the field tags of the search terms follow each service's query syntax and should be checked in its documentation. Swap `fake_transport` for `urllib_transport`, and `FakeClock` for `time.monotonic` and `time.sleep`, to run against the real services; use `Cache("cache.sqlite")` to keep the cache between runs.

## Worked example

> [!example] Reading the trace of the demonstration (invented responses)
> Five planned requests: ESearch, Ensembl lookup, ESearch again with an `api_key`, lookup again, ESearch again.
> 1. **t = 0.000.** ESearch goes out at once and succeeds; the body is cached under the canonical key (parameters sorted, `tool` and `email` removed).
> 2. **t = 0.333.** The lookup waits one interval ($1/r$ with $r = 3$) and gets `429` with `Retry-After: 2`. The client sleeps 2 s instead of retrying at once.
> 3. **t = 2.333.** The retry succeeds. The limiter does not add a further wait: its next free slot (0.667) is already past.
> 4. **Requests 3 to 5** come from the cache: the third differs from the first only by `api_key`, which is excluded from the key, so the secret is neither stored nor needed to find the response.
> 5. **Cost.** Three server calls for five requests, 2.3 s of which 2 s were imposed by the server. Without the cache, five calls; without the limiter, a burst that a real server may punish.

## Common misconceptions

> [!warning] "The rate limit is per program, so parallel workers multiply throughput"
> Limits count requests per IP address or per key. With a shared API key, the sum of all machines' requests is what NCBI checks, and exceeding it causes errors for all of them.[^eutils] Share one limiter, or batch.

> [!warning] "HTTP 200 means the question was answered"
> A search that matches nothing is a successful request with an empty result list. Check counts in the body, compare with the number of identifiers asked for, and log the difference.

> [!warning] "Retry immediately until it works"
> `429` and `5xx` responses mean "slow down" or "server trouble": immediate retries make both worse. Wait for `Retry-After` when given,[^ensembl] otherwise back off exponentially; never retry a `400` or `404`, which will fail the same way.

> [!warning] "A cached response is valid forever"
> Databases release new versions (annotation changes, records merge and split).[^ensembl][^uniprot] Key the cache by release or give entries an expiry, and record the release with every result.

## Exercises

> [!question] Exercise 1 (L2)
> Percent-encode by hand the ESearch term `TP53[sym] AND human[orgn]` as `urlencode` does, and explain why building the URL with an f-string containing the raw term is a bug.

> [!success]- Solution
> `[` → `%5B`, `]` → `%5D`, spaces → `+`: `TP53%5Bsym%5D+AND+human%5Borgn%5D`, as in the first output line. A raw term with spaces, brackets, `&` or `#` produces an invalid URL or silently splits into other parameters (`&` starts a new parameter, `#` ends the query string).

> [!question] Exercise 2 (L2)
> You must fetch 20,000 records. Give the minimum time at 3 requests/s, at 10 requests/s, and at 3 requests/s with batches of 200 identifiers per request.

> [!success]- Solution
> $(N - 1)/r$: $19{,}999/3 \approx 6{,}666$ s (about 1 h 51 min); $19{,}999/10 \approx 2{,}000$ s (33 min); batches: $\lceil 20{,}000/200 \rceil = 100$ requests, $99/3 = 33$ s. Batching changes the order of magnitude; an API key only a factor of 3.3.

> [!question] Exercise 3 (L2, Python)
> Show that `cache_key` gives the same key for two Ensembl URLs that differ only in parameter order, percent-encoding of `/`, and an `api_key`. Why must credentials never be part of a cache key or a log line?

> [!success]- Solution
> With the code above:
> ```python
> a = "https://rest.ensembl.org/lookup/id/ENSG00000141510?content-type=application/json&expand=1"
> b = "https://rest.ensembl.org/lookup/id/ENSG00000141510?expand=1&api_key=SECRET&content-type=application%2Fjson"
> print(cache_key(a) == cache_key(b), cache_key(b))
> ```
> ```text
> True https://rest.ensembl.org/lookup/id/ENSG00000141510?content-type=application%2Fjson&expand=1
> ```
> `parse_qsl` decodes, sorting fixes the order, `urlencode` re-encodes uniformly. A key is not part of the question: including it would split the cache between users and write a secret to disk, where caches and logs end up shared, copied or committed.

> [!question] Exercise 4 (L3)
> A token bucket with refill rate $r = 3$/s starts full with capacity $B$. Requests arrive as fast as the bucket allows. How many are sent during the first second for $B = 5$, $B = 3$ and $B = 1$? Which is compatible with "at most 3 requests per second", and when is a larger $B$ acceptable?

> [!success]- Solution
> The full bucket releases $B$ requests at $t = 0$, then one per refilled token at $t = 1/3$ and $2/3$ inside $[0, 1)$: $B + 2$ requests, i.e. 7, 5 and 3, within the bound $B + r\tau$ of the Mathematical representation. Only $B = 1$, which is the spacing limiter, keeps every 1-second window at 3. A larger bucket suits a provider whose documented limit is an average over a longer period, such as Ensembl's hourly quota,[^ensembl] and even then per-second bursts can be refused: when the documented limit is per second, space the requests.

> [!question] Exercise 5 (L3)
> Design the client for a UniProt ID mapping job of 50,000 identifiers: list its steps, where the rate limiter and the cache sit, and what the provenance record must contain.

> [!success]- Solution
> Steps: validate and deduplicate the identifiers ([[Identifier Mapping]]); submit the job to `/idmapping/run`,[^uniprot] storing the job identifier; poll its status through the rate limiter with backoff; fetch the results page by page (or by streaming) through the same limiter; parse and report mapped, unmapped and one-to-many identifiers. Cache: key the final result by a hash of the sorted input list, the source and target namespaces and the UniProt release, so a rerun with the same inputs costs nothing and a new release triggers a new job. Provenance: the URLs and parameters, the job identifier, dates, the release, the counts per mapping class, and the code version.

## Mastery checklist

- [ ] 1 Recognized: I can name the E-utilities, the Ensembl REST API and the UniProt REST API, and what kind of request each takes.
- [ ] 2 Understood: I can explain rate limits, identification, retryable versus final errors, and why caches need a release in the key.
- [ ] 3 Practiced: I built encoded URLs, a rate limiter, a release-aware cache and a retrying fetch loop, and tested them offline with a fake transport and clock.
- [ ] 4 Applied: I downloaded real records or mappings for a Lab pipeline ([[10-genomic-pipeline]]) under the documented limits, with a provenance record.
- [ ] 5 Explained: I can explain batching and asynchronous jobs, why shared keys and parallel workers need one limiter, and the burst bound of a token bucket.

## References

[^eutils]: [[NCBI E-utilities]], "A General Introduction to the E-utilities" (NBK25497): server-side programs reached by URLs from the base `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/`; ESearch and EFetch; above 3 requests per second from one IP address an `api_key` is required, which allows 10 per second by default, counted across all machines sharing the key; `tool` and `email` parameters encouraged and registered with NCBI; storing results on the History server.
[^ncbi]: [[NCBI]], "Database resources of the National Center for Biotechnology Information in 2025", *Nucleic Acids Research* 53(D1): 31 repositories and knowledgebases, E-utilities as the programming interface.
[^ensembl]: [[Ensembl]], REST API documentation (`rest.ensembl.org`, endpoint list) and the ensembl-rest wiki page "Rate Limits": 55,000 requests per hour, an average of 15 per second; `X-RateLimit-Limit`, `-Period`, `-Remaining` and `-Reset` headers; `Retry-After` when limited (429 in recent material, 403 in older documentation); releases versioned.
[^uniprot]: [[UniProt]], REST API documentation (`rest.uniprot.org`) and "The UniProt website API: facilitating programmatic access to protein knowledge", *Nucleic Acids Research* 53(W1) (2025): the API behind the website, covering UniProtKB, UniRef, UniParc, proteomes and ID mapping; `field:value` queries; stream endpoint for up to 10 million entries; ID mapping jobs submitted to `/idmapping/run`.
[^python]: [[Python Documentation]], Library Reference: `urllib.parse` (`urlencode`, `parse_qsl`, `urlsplit`), `urllib.request`, `sqlite3`, `time.monotonic`, and `http.HTTPStatus` (status codes such as 400, 404, 429 and the 5xx class).
[^biopython]: [[Biopython]], Tutorial and Cookbook, chapter on `Bio.Entrez` (access to NCBI databases).
