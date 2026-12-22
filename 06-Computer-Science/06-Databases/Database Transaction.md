---
aliases:
  - Transaction (Database)
  - ACID
  - Isolation Level
  - Serializability
  - Lost Update
  - Write Skew
  - Snapshot Isolation
  - Transaction de base de données
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Relational Database]]"
  - "[[SQL]]"
  - "[[Concurrency]]"
  - "[[Graph]]"
related:
  - "[[Database Index]]"
  - "[[Embedded Database]]"
  - "[[Laboratory Information Management System]]"
  - "[[Process (Computing)]]"
  - "[[File System]]"
  - "[[NoSQL Database]]"
  - "[[Query Processing]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Database System Concepts (Silberschatz)]]"
  - "[[Berenson 1995 - A Critique of ANSI SQL Isolation Levels]]"
  - "[[CMU 15-445 - Database Systems]]"
  - "[[SQLite Documentation]]"
  - "[[Python Documentation]]"
---

# Database Transaction

> [!abstract]
> A transaction groups several reads and writes into one unit that either happens completely or not at all, survives crashes once committed, and behaves as if it ran alone, so that two technicians drawing from the same tube cannot both believe there is enough left.

## Definition

A **transaction** is a unit of program execution that accesses and possibly updates data, ended by a **commit** (its effects become permanent) or an **abort** (they are undone, a **rollback**). A database system guarantees four properties, **ACID**: **atomicity** (all of the transaction's operations are reflected in the database, or none), **consistency** (a transaction run alone on a consistent database leaves it consistent), **isolation** (each transaction is unaware of the others running concurrently: the result is as if they ran one after another) and **durability** (after a successful commit, changes persist even if the system fails).[^silb17] Concurrency control enforces isolation, and recovery, built on a log written before the data, enforces atomicity and durability.[^silb18][^silb19][^cmu] SQL lets an application trade isolation for concurrency by choosing an **isolation level**.[^silb17]

## Why it matters

- **Lost updates in a LIMS.** Remaining tube volumes, freezer positions and the next free accession number are read, modified and written back by several users. Without isolation, two concurrent updates can silently overwrite each other ([[Laboratory Information Management System]]).
- **All-or-nothing loads.** Loading a run's calls into a database must not stop halfway: a crash in the middle of a non-transactional load leaves a half-loaded sample that later analyses treat as complete ([[10-genomic-pipeline]]).
- **Parallel pipeline workers.** Several processes recording job status or results in one SQLite file meet `database is locked` errors; knowing the locking model turns them from mysterious failures into retries you design ([[Concurrency]], [[Embedded Database]]).
- **Consistency is your job too.** The database enforces declared constraints and isolation; rules that span rows ("keep at least one aliquot per sample") hold only if transactions and isolation levels are chosen for them.

## Core (L2)

**The lost update.** Two technicians withdraw 30 µL and 50 µL from tube T1 (100 µL, invented). Each session reads the volume, subtracts, writes back:

```mermaid
sequenceDiagram
    participant A as Session A (30 µL)
    participant DB as tube T1
    participant B as Session B (50 µL)
    A->>DB: read volume (100)
    B->>DB: read volume (100)
    A->>DB: write 70
    B->>DB: write 50
    Note over DB: final 50: A's withdrawal is lost (correct: 20)
```

Reproduced with two connections to one SQLite file (3.55.0 here) in write-ahead log (WAL) mode. `autocommit=True` (Python 3.12 and later) tells `sqlite3` never to open transactions implicitly, so the `BEGIN` and `COMMIT` below are the only ones; `timeout=0` makes a busy database fail at once instead of waiting.[^py]

```python
import os, sqlite3, subprocess, sys, tempfile

DB = os.path.join(tempfile.mkdtemp(), "lab.db")

def connect():
    # autocommit=True: sqlite3 never opens transactions by itself; we write BEGIN/COMMIT
    return sqlite3.connect(DB, timeout=0, autocommit=True)

admin = connect()
print(admin.execute("PRAGMA journal_mode = WAL").fetchone())
admin.execute("CREATE TABLE tube (tube_id TEXT PRIMARY KEY, volume_ul INTEGER NOT NULL CHECK (volume_ul >= 0))")
admin.execute("INSERT INTO tube VALUES ('T1', 100)")          # invented tube, 100 uL
a, b = connect(), connect()                                     # two technicians' sessions
read = lambda con: con.execute("SELECT volume_ul FROM tube WHERE tube_id = 'T1'").fetchone()[0]
write = lambda con, v: con.execute("UPDATE tube SET volume_ul = ? WHERE tube_id = 'T1'", (v,))

# 1. read-modify-write, each statement its own transaction
va, vb = read(a), read(b)
write(a, va - 30)
write(b, vb - 50)
print("autocommit:", read(admin))

# 2. the same interleaving inside transactions
admin.execute("UPDATE tube SET volume_ul = 100")
a.execute("BEGIN"); va = read(a)
b.execute("BEGIN"); vb = read(b)
write(a, va - 30); a.execute("COMMIT")
try:
    write(b, vb - 50)
except sqlite3.OperationalError as err:
    print("B:", err)
    b.execute("ROLLBACK")
b.execute("BEGIN"); write(b, read(b) - 50); b.execute("COMMIT")      # retry from a fresh read
print("transactions:", read(admin))

# 3. atomic statement: the database does the read-modify-write
try:
    a.execute("UPDATE tube SET volume_ul = volume_ul - 30 WHERE tube_id = 'T1'")
except sqlite3.IntegrityError as err:
    print("refused:", err)
print(read(admin))
```

```text
('wal',)
autocommit: 50
B: database is locked
transactions: 20
refused: CHECK constraint failed: volume_ul >= 0
20
```

1. Each statement committed separately: the lost update happened (50 instead of 20).
2. Inside transactions, B's write was refused: its snapshot (volume 100) was out of date once A had committed. SQLite has a single writer at a time and, in WAL mode, refuses to turn a read transaction with a stale snapshot into a write transaction; the remedy is to roll back and start again from a fresh read.[^sqlite] The retry gives the correct 20.
3. Best of all, a single `UPDATE ... SET volume_ul = volume_ul - 30` lets the database read and write under one lock, and the `CHECK` constraint refuses to go below zero (consistency).

**Atomicity across a crash.** A child process starts a transaction, inserts a tube, empties T1, then dies before `COMMIT`:

```python
child = f"""
import os, sqlite3
con = sqlite3.connect({DB!r}, autocommit=True)
con.execute("BEGIN")
con.execute("INSERT INTO tube VALUES ('T2', 500)")
con.execute("UPDATE tube SET volume_ul = 0 WHERE tube_id = 'T1'")
os._exit(1)                                   # process dies before COMMIT
"""
print("child exit code:", subprocess.run([sys.executable, "-c", child]).returncode)
print(admin.execute("SELECT * FROM tube").fetchall())
```

```text
child exit code: 1
[('T1', 20)]
```

Neither change is visible: an uncommitted transaction leaves no trace. Recovery uses the log to undo incomplete transactions and to redo committed ones.[^silb19]

**Isolation levels.** The SQL standard defines four levels by the phenomena they allow: a **dirty read** (reading another transaction's uncommitted write), a **non-repeatable read** (re-reading a row and finding it changed by a committed transaction) and a **phantom** (re-running a query and finding new rows that match it).[^berenson][^silb17]

| Level | Dirty read | Non-repeatable read | Phantom |
|---|---|---|---|
| READ UNCOMMITTED | possible | possible | possible |
| READ COMMITTED | prevented | possible | possible |
| REPEATABLE READ | prevented | prevented | possible |
| SERIALIZABLE | prevented | prevented | prevented |

Weaker levels let more transactions run concurrently. Read your engine's documentation for its default and for what each level really does: SQLite provides serializable transactions by serializing writes.[^sqlite]

## Advanced (L3)

**Snapshot isolation and write skew.** Multiversion schemes keep old versions of rows, so that each transaction can read the database as of its start.[^silb18] Berenson and colleagues showed that the ANSI phenomena fail to characterize such levels, and defined **snapshot isolation**, which prevents read skew but permits **write skew**: two transactions read an overlapping set, each checks a rule, and each writes a different row, so that both commits together break the rule that each preserved alone. Snapshot isolation and repeatable read are incomparable: each permits an anomaly the other prevents.[^berenson]

Rule (invented): keep at least one aliquot of each sample. Two technicians each see two aliquots and discard a different one:

```python
admin.execute("CREATE TABLE aliquot (aliquot_id TEXT PRIMARY KEY, sample_id TEXT NOT NULL)")
admin.executemany("INSERT INTO aliquot VALUES (?, 'S1')", [("A1",), ("A2",)])
count = lambda con: con.execute("SELECT count(*) FROM aliquot WHERE sample_id = 'S1'").fetchone()[0]
a.execute("BEGIN"); b.execute("BEGIN")
print("a sees", count(a), "b sees", count(b))
a.execute("DELETE FROM aliquot WHERE aliquot_id = 'A1'"); a.execute("COMMIT")
try:
    b.execute("DELETE FROM aliquot WHERE aliquot_id = 'A2'"); b.execute("COMMIT")
except sqlite3.OperationalError as err:
    print("B:", err); b.execute("ROLLBACK")
b.execute("BEGIN")
print("b retries and sees", count(b)); b.execute("ROLLBACK")
print(admin.execute("SELECT * FROM aliquot").fetchall())
```

```text
a sees 2 b sees 2
B: database is locked
b retries and sees 1
[('A2', 'S1')]
```

Under pure snapshot isolation both deletes touch different rows and both commit: zero aliquots. SQLite's single writer refuses B's stale write; on retry B sees one aliquot and keeps it. On an engine running snapshot isolation, the fixes are the `SERIALIZABLE` level, an explicit lock on the rows read, or turning the rule into a write conflict (both transactions update a shared per-sample counter row).

**How engines provide isolation.** Lock-based concurrency control holds locks under **two-phase locking** (acquire all, then release) and guarantees conflict-serializable schedules; multiversion schemes keep old versions so readers never block writers.[^silb18] Durability and atomicity come from **write-ahead logging**: log records describing a change reach stable storage before the changed data does, so recovery can redo committed and undo uncommitted work.[^silb19]

**Designing for contention.** Keep transactions short (no user input or network calls inside), start write transactions with `BEGIN IMMEDIATE` in SQLite so that conflicts appear at the start, before any work is done (Exercise 3),[^sqlite] retry on busy errors with a bounded back-off, and let one writer process own a SQLite file when many workers produce results.

## Mathematical representation

A transaction $T_i$ is a sequence of operations $r_i(x)$ (read item $x$) and $w_i(x)$ (write $x$), ended by commit. A **schedule** interleaves the operations of several transactions, keeping each one's internal order. Two operations **conflict** if they belong to different transactions, access the same item, and at least one is a write.[^silb17]

- **Conflict serializability.** A schedule is conflict-serializable if swapping adjacent non-conflicting operations turns it into a serial schedule.
- **Precedence graph.** Nodes are transactions; an edge $T_i \to T_j$ exists when an operation of $T_i$ conflicts with and precedes an operation of $T_j$. The schedule is conflict-serializable iff the graph is acyclic, and a topological order of the graph gives an equivalent serial order ([[Graph]]).[^silb17]
- **Lost update.** $S = r_A(x)\, r_B(x)\, w_A(x)\, w_B(x)$ gives $A \to B$ (from $r_A(x)$ before $w_B(x)$) and $B \to A$ (from $r_B(x)$ before $w_A(x)$): a cycle, so $S$ is not serializable.
- **Write skew.** With $P$ the set of S1's aliquots, $S = r_A(P)\, r_B(P)\, w_A(a_1)\, w_B(a_2)$: $r_A(P)$ precedes $w_B(a_2)$ with $a_2 \in P$ ($A \to B$), and $r_B(P)$ precedes $w_A(a_1)$ ($B \to A$): again a cycle, although the two transactions never write the same row.

## Computational representation

| Python `sqlite3` | Behaviour |
|---|---|
| `connect(path)` (default) | legacy transaction control: a transaction is opened implicitly before `INSERT`, `UPDATE`, `DELETE` or `REPLACE`, and stays open until `commit()` or `rollback()` |
| `connect(path, autocommit=True)` | no implicit transactions: each statement commits unless you issue `BEGIN` |
| `connect(path, autocommit=False)` | a transaction is always open; `commit()` and `rollback()` start the next one |
| `with con:` | commits if the block succeeds, rolls back if it raises; does not close the connection |
| `timeout=` | seconds to wait for a lock before raising `OperationalError` (default 5.0) |

The `autocommit` attribute was added in Python 3.12; the legacy behaviour is the default.[^py] The context manager is the safest everyday pattern, used in [[Relational Database]] to roll back a half-registered sample.

## Worked example

> [!example] Registering a run, concurrently
> Two pipeline workers finish sequencing runs at the same time and each must (1) take the next free accession number from a counter row, (2) insert the run under that number, (3) insert its 96 libraries (invented layout).
> 1. **Atomicity**: wrap the three steps in one transaction; if the library insert fails at row 57, nothing of the run remains.
> 2. **Isolation**: both workers reading the counter (say 1041) then writing 1042 would give two runs the same number, a lost update. Start the transaction with `BEGIN IMMEDIATE`, so that the second worker waits or fails before reading the counter, then increment and read it within that transaction.
> 3. **Consistency**: `UNIQUE` on the accession turns any remaining race into an error instead of a duplicate.
> 4. **Durability**: once `COMMIT` returns, the run is in the database file even if the machine loses power a moment later; report success to the user only then.
> 5. **Contention**: with WAL, readers (dashboards) keep reading their snapshot while a worker writes; only writers queue.[^sqlite]

## Common misconceptions

> [!warning] "A transaction locks everything it touches, so concurrent bugs are impossible"
> Only at a sufficient isolation level. Read-modify-write split across transactions (or under weak levels) loses updates; snapshot isolation allows write skew. Know the level you run at.

> [!warning] "Python's sqlite3 commits each statement"
> By default it opens a transaction before the first data-modifying statement and keeps it open: changes are lost if the connection is closed without `commit()` (Exercise 5), and a forgotten open transaction holds the write lock.

> [!warning] "database is locked means the file is corrupted"
> It is SQLite reporting a conflict with another connection (a writer holding the lock, or a stale snapshot). The fix is a retry, a timeout, `BEGIN IMMEDIATE`, or a single writer, not repairing the file.

> [!warning] "Consistency is guaranteed by the database"
> The database preserves the constraints it knows about. A rule that is only in application code ("at least one aliquot") is preserved only if each transaction checks it and the isolation level prevents the interleavings that break it.

## Exercises

> [!question] Exercise 1 (L2)
> Name the ACID property at stake: (a) a loader crashes after inserting half of a sample's variant calls; (b) two users book the same freezer slot; (c) a tube volume goes negative; (d) a "saved" result disappears after a power cut.

> [!success]- Solution
> (a) Atomicity: the load must be one transaction. (b) Isolation: concurrent read-then-write of the slot. (c) Consistency: declare `CHECK (volume_ul >= 0)` so no transaction can commit the violation. (d) Durability: success was reported before the commit reached stable storage, or durability settings were relaxed.

> [!question] Exercise 2 (L2)
> Is $r_A(x)\, w_A(x)\, r_B(x)\, w_B(x)$ conflict-serializable? And $r_A(x)\, r_B(y)\, w_A(y)\, w_B(x)$? Draw the precedence graphs.

> [!success]- Solution
> The first is serial already (A then B): one edge $A \to B$, acyclic. In the second, $r_A(x)$ precedes $w_B(x)$ ($A \to B$) and $r_B(y)$ precedes $w_A(y)$ ($B \to A$): a cycle, not serializable. It is a write skew shape: each transaction reads what the other writes.

> [!question] Exercise 3 (L2, Python)
> On the tube database, start a write transaction in session A with `BEGIN IMMEDIATE`, then try the same in session B. Can B still read? What happens after A commits?

> [!success]- Solution
> ```python
> a.execute("BEGIN IMMEDIATE")
> try:
>     b.execute("BEGIN IMMEDIATE")
> except sqlite3.OperationalError as err:
>     print("B:", err)
> print("B can still read:", read(b))
> a.execute("COMMIT")
> b.execute("BEGIN IMMEDIATE"); print("B got the write lock"); b.execute("COMMIT")
> ```
> ```text
> B: database is locked
> B can still read: 20
> B got the write lock
> ```
> `BEGIN IMMEDIATE` takes the write lock at the start, so B learns of the conflict before reading anything it would act on, and a transaction that obtained it will not later fail on a stale snapshot.[^sqlite] Readers are not blocked in WAL mode. With a nonzero `timeout`, B would wait instead of failing at once.

> [!question] Exercise 4 (L3)
> For the aliquot rule, explain why snapshot isolation lets both deletions commit, and give two ways to make the rule safe on such an engine.

> [!success]- Solution
> Each transaction reads the snapshot (two aliquots), checks the rule, and deletes a different row; snapshot isolation only rejects concurrent writes to the same row, and here the write sets are disjoint. The precedence graph has the cycle $A \to B \to A$ (Mathematical representation), so the schedule is not serializable, but snapshot isolation does not detect read-write cycles of this kind.[^berenson] Fixes: run at `SERIALIZABLE`; or make both transactions write a common row (decrement a per-sample `aliquot_count` with `CHECK (aliquot_count >= 1)`), which turns the skew into a write-write conflict and lets a constraint enforce the rule.

> [!question] Exercise 5 (L3, Python)
> Open a connection with the default settings, update tube T1, check `in_transaction`, read T1 from another connection, then close the first without committing. Explain each result.

> [!success]- Solution
> ```python
> legacy = sqlite3.connect(DB, timeout=0)
> print(legacy.autocommit == sqlite3.LEGACY_TRANSACTION_CONTROL, repr(legacy.isolation_level), legacy.in_transaction)
> legacy.execute("UPDATE tube SET volume_ul = 15 WHERE tube_id = 'T1'")
> print(legacy.in_transaction, read(admin))
> legacy.close()
> print(read(admin))
> ```
> ```text
> True '' False
> True 20
> 20
> ```
> The default is legacy transaction control with `isolation_level` `''` (a deferred `BEGIN`). The `UPDATE` silently opened a transaction (`in_transaction` became `True`); the other connection still sees 20 because the change is uncommitted; closing without `commit()` discarded it.[^py] Use `with con:` around writes, or `autocommit` set explicitly, so that commits are visible in the code.

## Mastery checklist

- [ ] 1 Recognized: I can state the four ACID properties and the four SQL isolation levels.
- [ ] 2 Understood: I can explain a lost update, a dirty read, a phantom and write skew, and which level prevents each.
- [ ] 3 Practiced: I can reproduce a lost update with two SQLite connections, fix it with an atomic statement or `BEGIN IMMEDIATE`, and test serializability with a precedence graph.
- [ ] 4 Applied: [[10-genomic-pipeline]] loads each run in one transaction and handles `database is locked` with retries or a single writer.
- [ ] 5 Explained: I can teach snapshot isolation versus serializability, two-phase locking, write-ahead logging, and the transaction defaults of Python's `sqlite3`.

## References

[^silb17]: [[Database System Concepts (Silberschatz)]], 7th ed. (2019), ch. 17 "Transactions": the transaction concept, ACID properties, schedules, conflict serializability and precedence graphs, isolation levels of SQL.
[^silb18]: [[Database System Concepts (Silberschatz)]], 7th ed., ch. 18 "Concurrency Control": lock-based protocols, two-phase locking, multiversion schemes and snapshot isolation.
[^silb19]: [[Database System Concepts (Silberschatz)]], 7th ed., ch. 19 "Recovery System": log-based recovery, write-ahead logging, undo and redo.
[^berenson]: [[Berenson 1995 - A Critique of ANSI SQL Isolation Levels]], *Proc. ACM SIGMOD 1995*, pp. 1-10: ANSI isolation levels defined by dirty read, non-repeatable read and phantom; definition of snapshot isolation; read skew prevented and write skew permitted under it; incomparability with repeatable read.
[^cmu]: [[CMU 15-445 - Database Systems]], course topics on concurrency control and crash recovery.
[^sqlite]: [[SQLite Documentation]], "Isolation In SQLite": serializable transactions by serializing writes (one writer at a time), snapshot reads in WAL mode, failure of a stale read transaction upgraded to a write transaction (SQLITE_BUSY_SNAPSHOT), `BEGIN IMMEDIATE`.
[^py]: [[Python Documentation]], 3.13, Library Reference, `sqlite3`: transaction control (`autocommit`, added in 3.12, and the legacy default with implicit `BEGIN` before data-modifying statements), the `timeout` parameter, the connection as a context manager, and `close()` not committing pending changes.
