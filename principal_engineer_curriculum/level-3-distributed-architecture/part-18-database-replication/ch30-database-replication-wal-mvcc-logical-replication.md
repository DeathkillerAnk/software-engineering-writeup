# Chapter 30 — Database Replication Internals: WAL, Logical Replication, and MVCC at Scale

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson of this curriculum (a curriculum is a planned sequence of lessons). This is Chapter 30. It builds on earlier chapters, but every term is explained again in these boxes so you can read it on its own.

**Data** — Any information a computer stores: names, prices, photos, bank balances, messages. Computers store data as numbers (ultimately as long strings of 0s and 1s).

**Database** — A program whose whole job is to store data safely on disk and let other programs ask for it quickly and in an organised way. Most websites and apps keep their important information (user accounts, orders, payments) in a database.
- *Analogy:* a giant, well-organised filing cabinet with a very fast, very strict clerk who files and fetches papers for you.
- *Example:* an online shop's database holds a list of products and their prices.

**PostgreSQL** — A very popular, free database program (often called "Postgres"). It stores data in *tables* (like spreadsheets with rows and columns) and is queried using a language called SQL. This chapter uses it as the main example of how a database works inside.

**Replication** — Keeping copies of the same data on more than one computer, and continuously updating the copies whenever the original changes. If one computer dies, another still has the data.
- *Analogy:* a teacher photocopying every new page of the class register and handing copies to two other teachers, so the register survives if one copy is lost.
- *Why it matters:* the entire chapter is about *how* a database makes and maintains these copies correctly.

**Internals** — The hidden machinery inside a system (how it really works), as opposed to how you use it from the outside.

**WAL (Write-Ahead Log)** — A file in which the database first writes down a short description of every change *before* it makes the change in its main storage. If the computer crashes, the database reads this log to repair itself. It is also the raw material that replication copies to other computers.
- *Analogy:* a ship captain's logbook: every action is written in the log first, so after a storm you can reconstruct what happened.

**Logical replication** — A style of replication that sends *meaning* ("row 42 in the products table now has price 200") instead of raw low-level bytes. This makes it flexible (it can feed other kinds of systems), as explained in the "Logical Replication" section.

**MVCC (Multi-Version Concurrency Control)** — A technique where the database keeps several versions of a piece of data at once, so people who are reading are not blocked by people who are writing. *Concurrency* means many things happening during the same period of time; *control* means keeping them from corrupting each other.
- *Analogy:* a shared document with version history: you can keep reading yesterday's version while a colleague edits today's.

**"At Scale"** — Engineers' phrase for "when the system is very big": huge amounts of data, thousands of requests every second, many computers. Problems that never show up on a laptop appear at scale.

**Difficulty: Advanced** — A label meaning this chapter goes into fine technical detail, even beyond what many working programmers know. It is normal to read tricky parts twice.

**Importance ★★★★★** — A rating out of five stars; five means the curriculum considers it essential for the target job (a principal engineer, i.e. a very senior engineer who guides the technical direction of many teams).

**Estimated Reading Time: 4.5 hours** — A guess at how long an average attentive reader needs for the chapter, including thinking time. It is only an estimate.

</details>

> **Difficulty:** Advanced | **Importance:** ★★★★★ | **Estimated Reading Time:** 4.5 hours

---

## Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prerequisite** — Something you should already understand before starting. Here the list names earlier chapters of this curriculum. You do not need them to follow these boxes, which re-explain the key ideas.

**Storage engine** — The part of a database that decides exactly how data is laid out on disk and how it is read back and written. Different storage engines make different trade-offs (a *trade-off* means gaining one benefit by accepting a cost somewhere else).
- *Analogy:* the filing system inside the filing cabinet: alphabetical folders, or chronological piles, or something else.

**B-tree** — A very common way of organising data on disk as a tree of sorted pages (a *page* is a fixed-size block of storage). To find something you start at the top and follow signposts down a few levels, like looking up a word using the thumb-index of a dictionary. It makes lookups fast and keeps data sorted.

**LSM (Log-Structured Merge) tree** — A different organisation: new writes are collected in memory and written out in big sorted batches, and the batches are merged together in the background. It is very good at fast writes. Cassandra and RocksDB use it.
- *Analogy:* piling new mail into an in-tray, then sorting a whole pile at once rather than filing each letter the moment it arrives.

**Heap file** — A file where table rows are stored in no particular order, one after another in pages, like a heap (pile) of papers. PostgreSQL keeps each table's rows in heap files.

**fsync** — A command a program gives the operating system (the main control software of a computer, such as Linux) meaning "do not just remember this data in memory, actually push it all the way onto the physical disk and tell me when it is safe." Until fsync finishes, a power cut could erase the data.
- *Analogy:* the difference between putting a letter in your outbox tray and actually seeing the postman take it away.
- *Why it matters:* fsync is slow compared to other operations, and much of this chapter is about how to need fewer of them.

**Consistency** — A promise about what the people using a database are allowed to see, for example "after I save a change, everybody sees the new value" versus "other people may briefly still see the old value."

**CAP theorem** — A famous result: when a network failure splits a group of computers apart, the system must choose between staying *consistent* (all copies agree) and staying *available* (still answering requests). It cannot fully have both during the split.
- *Analogy:* two bank branches whose phone line is cut: either they refuse to serve customers until the line is back (consistent but unavailable) or they keep serving and risk contradicting each other (available but inconsistent).

**Linearizability** — The strongest kind of consistency: the system behaves as if there were only one copy of the data and every operation took effect at a single instant between when it started and when it finished. Once anyone sees a new value, nobody ever sees the older value again.

**SQL (Structured Query Language)** — The standard language for asking a relational database (a database made of tables) to store, change and fetch data, for example `SELECT * FROM products` ("show me everything in the products table").

**Index** — A separate, sorted lookup structure kept next to a table so the database can jump straight to matching rows instead of reading the whole table. Exactly like the index at the back of a book.

**Query plan** — The step-by-step strategy the database chooses to answer a query (for example "use this index, then read these pages"). You can ask the database to show it.

**ACID** — Four guarantees of a good database transaction (a *transaction* is a group of changes that must all happen or none happen): *Atomicity* (all or nothing), *Consistency* (rules such as "balance must not be negative" always hold), *Isolation* (simultaneous transactions don't see each other's half-finished work), *Durability* (once the database says "done", the change survives a crash).

**Distributed consensus** — A method for several computers to agree on one decision (such as "who is the leader?") even if some crash or messages are lost.

**Raft / Paxos** — Two well-known consensus algorithms (an *algorithm* is a precise step-by-step recipe). Raft was designed to be easier to understand; Paxos is the older one. Both make a majority of computers agree.

**Leader election** — The process by which a group of computers picks one of themselves as the leader (the one in charge of accepting writes or giving orders), and picks a new one if the leader dies.

**Caching** — Keeping a quick-to-reach copy of frequently used data so you don't have to fetch it from the slow original every time. Chapter 29 covers this.
- *Analogy:* keeping a few often-used books on your desk instead of walking to the library each time.

**CDC (Change Data Capture)** — Watching a database for every change (insert, update, delete) and forwarding those changes to other systems as a stream of events. This chapter shows that it relies on the WAL.

**Debezium** — A popular free tool that performs CDC: it connects to a database, reads its change log and publishes each change to Kafka (a system that carries streams of messages between programs).

**WAL (Write-Ahead Log)** — A log in which the database writes each change *before* applying it to the main storage, so it can recover after a crash and so other computers can copy it. *(explained fully in the section "Chapter 30 — Database Replication Internals" above; the section "Core Concepts: The Write-Ahead Log" below goes deeper)*

</details>

- Chapter 7 (Storage Engines — B-tree, LSM, heap files, fsync)
- Chapter 8 (Consistency, CAP Theorem, linearizability)
- Chapter 12 (SQL Databases at Scale — indexes, query plans, ACID)
- Chapter 23 (Distributed Consensus — Raft/Paxos, leader election)
- Chapter 29 (Distributed Caching — CDC via Debezium, why WAL exists)

---

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Objective** — A specific skill you should possess after finishing. The list below is the chapter's checklist.

**PostgreSQL** — A popular free database program that stores data in tables and speaks SQL. *(explained fully in "Chapter 30 — Database Replication Internals" above)*

**WAL record** — One entry in the write-ahead log: a short description of one change, such as "in table products, row 42 now has price 200".

**Byte level** — Looking at data at the smallest everyday storage unit. A *byte* is a group of 8 bits; a *bit* is a single 0-or-1 switch. One byte can hold a number from 0 to 255 or one letter. "Describe at the byte level" means "say exactly which bytes mean what".

**Durability** — The promise that once the database says a change is saved ("committed"), it stays saved even if the power fails a millisecond later. It is the *D* in ACID.
- *Analogy:* carving something in stone rather than writing it in the sand.

**Synchronous** — "Wait until it is finished before moving on." A *synchronous heap write* means the database waits for the table file itself to be written to disk before it replies. The opposite, *asynchronous*, means "start it, don't wait."

**Heap** — The main table-storage file(s) where rows really live (see "Prerequisites": heap file).

**Physical replication** — Copying the database by sending the raw low-level change records (bytes) and replaying them exactly, so the copy ends up identical byte for byte.

**Logical replication** — Copying by sending high-level changes ("this row was updated") instead of raw bytes; the receiver replays them as ordinary operations. *(explained fully in "Chapter 30 — Database Replication Internals" above)*

**Row / tuple** — A *row* is one record in a table (one product, one user). PostgreSQL's internal word for a stored version of a row is *tuple*. Because of MVCC, one row can have several tuples (versions).

**Header** — Extra bookkeeping fields stored in front of the actual data, like the address label on a parcel. A *tuple header* holds information such as which transaction created the row version.

**Visibility rules** — The rules deciding whether a particular row version should be seen (visible) by a particular transaction.

**Dead tuple** — An old row version that no running transaction can ever need again, but which still takes up disk space until cleaned.

**VACUUM** — PostgreSQL's cleaning job that finds dead tuples and marks their space reusable.
- *Analogy:* the end-of-day clean-up crew who throw away old paperwork nobody needs.

**Replication lag** — How far a copy is behind the original: "the copy has not yet received the last 3 seconds of changes."

**Root cause** — The deepest underlying reason a problem happens, as opposed to a symptom.

**High availability (HA)** — Designing a system so it keeps working even when a computer fails, usually by having standby copies ready to take over.

**Topology** — The layout of how computers are arranged and connected: who copies from whom.

**Promotion** — Turning a standby (a copy) into the new main database ("primary") after the old one fails. *Zero-downtime promotion* means users barely notice.

**Bounded data loss** — A guarantee that, at worst, you lose no more than a stated small amount (e.g. at most 5 seconds) of recent changes.

**MySQL** — Another very popular free database; PostgreSQL's main rival. It uses a *binlog* (binary log), its own log of changes, for replication.

**Binlog** — MySQL's change log used for replication and recovery (compared with WAL in a later section).

**Replication slot** — A bookmark inside PostgreSQL that remembers how much of the log a particular consumer has read, and forces the database to keep the unread part.

**Slot invalidation** — The database cancelling that bookmark (for example because the consumer fell too far behind), so the consumer must start again from scratch.

**WAL bloat** — The WAL piling up and swelling because nobody has read and released it, eating up disk space.

**Consumer** — Any program that reads a stream of data or changes in order to use it.

**Reconnection** — Automatically connecting again after the link breaks.

**CockroachDB / Spanner** — Two modern "NewSQL" databases (SQL databases built to be spread over many computers worldwide). *Spanner* is Google's internal database offered as a cloud service.

**Multi-master (multi-primary)** — A setup where several computers can each accept writes, rather than a single boss computer.

**Consensus group** — A small group of computers that use a consensus algorithm to agree on every change to a piece of data, so a majority always has the same copy.

</details>

By the end of this chapter, you will be able to:

1. Describe the structure of a PostgreSQL WAL record at the byte level and explain why WAL enables durability without synchronous heap writes
2. Explain the difference between physical and logical replication and when each is appropriate
3. Trace the full lifecycle of a row update through PostgreSQL's MVCC: tuple header fields, visibility rules, dead tuple accumulation, and VACUUM reclamation
4. Calculate replication lag from first principles and identify its three root causes
5. Design a high-availability PostgreSQL topology with zero-downtime promotion and bounded data loss
6. Explain how MySQL binlog-based replication differs from PostgreSQL WAL streaming and the implications for CDC
7. Implement a logical replication slot consumer that handles slot invalidation, WAL bloat, and reconnection
8. Describe how CockroachDB and Google Spanner achieve synchronous multi-master replication using consensus groups

---

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Persistent state** — Information that must still exist after a program stops or a computer restarts, such as a user's account. Information held only in memory is *non-persistent*: it vanishes at power-off.

**Bottoms out** — An English idiom: "if you keep digging, in the end you reach this." So "every system bottoms out at persistent state" means all the layers eventually depend on stored data.

**Redis** — A very fast database that keeps data mostly in memory, commonly used as a cache. It is mentioned because even a cache has a real database behind it.

**Event-driven system** — A design where parts of a system communicate by sending small notifications ("an order was placed") that other parts react to.

**Microservices** — Building one big application out of many small independent programs ("services"), each doing one job, talking over a network.

**CQRS (Command Query Responsibility Segregation)** — A design pattern that uses one model/database for *writing* data (commands) and a separate, often copied, one for *reading* (queries). Replication is what keeps the read copy up to date.

**Source of truth** — The one place whose version of the data is considered the correct one when copies disagree.

**Hardware failure** — A physical part breaking: a disk dying, a power supply failing, a whole server going dark.

**Deployment outage** — Downtime caused by installing a new software version ("deploying") that goes wrong.

**Geographic disaster** — A fire, flood or power failure that takes out a whole data centre (a *data centre* is a building full of servers).

**Committed data** — Changes the database has confirmed as permanently saved. *To commit* means to finalise a transaction.

**Interplay** — How several things interact and influence each other.

**Durability guarantees / concurrency control / consistency models** — Durability = survives crashes (see above). *Concurrency control* = the rules preventing simultaneous users from corrupting data (MVCC is one). *Consistency model* = which values different readers are allowed to see and when.

**Synchronous vs asynchronous replication** — *Synchronous*: the primary waits until a copy confirms it received the change before telling the user "saved". *Asynchronous*: the primary tells the user "saved" immediately and sends the change to the copy afterwards. Safer vs faster.

**Failover** — Automatically (or manually) switching work from a failed computer to a standby one.

**Lag management** — Keeping the delay between the original and the copies small and known.

**Table bloat** — A table taking up far more disk space than its real data needs, because of leftover dead tuples.

**Cross-version / cross-engine migration** — Moving data between different versions of the same database (PostgreSQL 14 to 16) or between entirely different database products.

**Downtime** — A period when the service is unavailable to users.

**TrueTime** — Google Spanner's special clock service backed by atomic clocks and GPS receivers; explained in detail in the section "Google Spanner" below.

**Staff / Principal Engineer** — Job levels above "senior engineer". People at these levels are expected to make decisions affecting whole systems and many teams.

**Data center failure** — The loss of one entire facility, the typical large-scale disaster replication guards against.

**2 AM** — A joke-reference to the fact that failures often happen at night, when you least want to deal with them: the system must protect itself without a human.

</details>

Every distributed system ultimately bottoms out at persistent state. Whether you're caching with Redis (Chapter 29), building event-driven systems (Chapter 27), or designing microservices with CQRS (Chapter 18), the source of truth is a database — and that database must survive hardware failure, deployment outages, and geographic disasters without losing committed data.

Replication is the mechanism that makes databases survivable. But replication is not a simple "copy data from A to B." It is a deeply intricate interplay between durability guarantees (WAL), concurrency control (MVCC), consistency models (synchronous vs asynchronous replication), and operational procedures (failover, promotion, lag management).

The engineers who truly understand replication internals make qualitatively different architectural decisions:
- They know exactly what data loss is possible when a primary fails
- They understand why logical replication enables cross-version, cross-database-engine migration without downtime
- They know why VACUUM exists, what happens when it fails to run, and why table bloat killed production systems at dozens of companies
- They understand why Spanner's TrueTime solves a problem that PostgreSQL streaming replication fundamentally cannot

These are Staff and Principal Engineer concerns — the kind that determine whether your service survives a data center failure or whether you lose 30 seconds of committed transactions at 2 AM.

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mental model** — A simplified picture in your head of how something works, good enough to predict its behaviour.

**Single source of truth** — See "Why This Matters": the one authoritative record. Here the claim is that the log decides what the data is.

**Committed state** — The database contents that have been officially confirmed as saved.

**Heap file** — The file where the actual rows live (a heap, i.e. an unordered pile of pages). *(explained fully in "Prerequisites" above)*

**Performance cache** — A copy that exists only to make things fast and could be rebuilt if lost. The chapter says the heap is like this: the log is the true record, and the heap is a quick-to-read version rebuilt from it.

**Reconstructable** — Able to be rebuilt from something else.

**Replay** — Re-applying recorded changes one by one in order, like replaying a recorded game to reach the same final position.
- *Example:* start from an empty table, replay "insert A", "insert B", "update A" and you get the final table.

**Ship (WAL records)** — Send them over the network to another computer.

**Node** — One computer taking part in a group of computers working together.

**Snapshot** — A frozen, consistent view of the data as it was at one moment in time.

**Lock** — A reservation that stops others from touching a piece of data while you use it, like a toilet door lock. Locks keep data safe but make others wait. MVCC lets readers read without taking locks.

**Dead tuples / VACUUM** — Leftover old row versions, and the cleanup job that removes them. *(explained fully in "Chapter 30 — Database Replication Internals" and "Learning Objectives" above)*

**Failure mode** — A specific way something can break.

**Mechanism** — A working method or machine part that produces an effect.

</details>

***The Write-Ahead Log is the single source of truth for a database's committed state. The heap file (where rows actually live) is a performance cache of the WAL — always reconstructable from the log. Replication is the act of shipping WAL records to other nodes and replaying them. MVCC is the mechanism that lets readers access consistent snapshots of heap data without acquiring locks, at the cost of accumulating dead tuples that VACUUM must periodically reclaim. Every correctness guarantee, every performance characteristic, and every operational failure mode in database replication flows from these three mechanisms.***

---

## Intuition: The Append-Only Ledger

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Ledger** — A book in which a business records every money movement in order. You never erase an entry; you add a correcting one.

**Append-only** — A style of storing data where you only add new entries at the end and never change or erase old ones.
- *Why it matters:* adding at the end is fast and safe, and the old entries are a perfect history.

**Transaction (in the bank sense and database sense)** — A single complete operation such as a transfer: take 50 from A, add 50 to B. Either both parts happen or neither does.

**Deposit / withdrawal / transfer** — Putting money in, taking money out, moving money between accounts. They are the everyday examples used for database changes.

**Durable / committed to disk** — Safely written to the physical storage (disk) that keeps its contents with no power, unlike memory (RAM), which forgets when switched off.

**Balance board** — The analogy for the heap: a quickly readable board of current balances, rebuilt from the ledger if destroyed.

**Derived view** — Information calculated from a more basic record (the current balance is calculated from all the ledger entries).

**Replica / branch office** — A *replica* is one copy of the database. The analogy says each branch office gets copies of the ledger entries and keeps its own balance board.

**Headquarters / promotion** — The original database (primary) is headquarters; if it fails a branch (replica) can be promoted, because it already holds the same ledger.

**Multiple versions simultaneously** — The core idea of MVCC: a report that began at 10:00 AM keeps seeing the 10:00 AM balances while new transactions keep changing the board.

**Transaction that is "ongoing"** — One that has started but not yet finished.

**Reconciliation team** — Accountants who tidy up at the end of the day; the analogy for VACUUM, which discards versions nobody can still see.

</details>

Imagine a bank's accounting system. Every transaction — deposit, withdrawal, transfer — is first written to a permanent, append-only ledger (the Write-Ahead Log). Only after the ledger entry is durable (committed to disk) does the bank update its account balance board (the heap file).

If the bank burns down, the account balance board is destroyed. But the auditors can reconstruct every account's balance by replaying the ledger from beginning to end. The ledger is the truth; the balance board is a derived view.

Replication is like distributing copies of the ledger to branch offices. The branch (replica) replays the ledger entries and maintains its own balance board. If headquarters fails, a branch can be promoted to headquarters — it has the same ledger.

MVCC is like the bank keeping multiple versions of the balance board simultaneously: "what the balance was at 10:00 AM" for a report running since 10:00 AM, while simultaneously updating the board for new transactions. Old versions accumulate (dead tuples) until the end-of-day reconciliation team (VACUUM) discards versions that no ongoing transaction can see.

---

## Visual Explanation: PostgreSQL Write Path

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Write path** — The exact route a change takes inside the database, from the moment a command arrives until it is safely stored and copied.

**UPDATE (SQL command)** — Changes existing rows. `UPDATE products SET price=200 WHERE id=42` means: in the table named products, find the row whose id column equals 42 and set its price column to 200.
- *Table / row / column:* a table is like a spreadsheet; each row is one record; each column is one field (id, price).

**Backend process** — In PostgreSQL, each connected client is served by its own small running program called a backend. *A process is a program that is currently running.*

**Connection** — An open communication channel between a client program and the database. "Per connection" = one for each client.

**Parse + plan** — *Parsing* means reading the SQL text and understanding its structure; *planning* means choosing the best strategy to execute it (the query plan).

**Heap lookup** — Finding the row in the heap file.

**Buffer pool** — A big area of memory (RAM) where PostgreSQL keeps recently used disk pages so it doesn't re-read disk every time. *(RAM = Random Access Memory, the fast temporary memory of a computer that forgets everything when powered off.)*

**Row version / tuple** — Because of MVCC, an UPDATE does not overwrite the old row: it creates a new version.

**xmax** — A hidden field on every row version that says which transaction deleted (or replaced) it. 0 means "not deleted".

**WAL buffer** — A small piece of memory where WAL records wait before being written to disk.

**Shared memory** — Memory that several running programs on the same computer can all read and write.

**WAL writer / flush** — A background process that *flushes* (forces onto disk) the WAL buffer. COMMIT triggers a flush: the commit is only confirmed after the log is safely on disk.

**COMMIT** — The command that says "I'm done, make all my changes permanent."

**pg_wal/** — The directory (folder) on disk where PostgreSQL stores WAL files. The name `pg_wal` means "PostgreSQL write-ahead log".

**Segment (16 MB)** — The WAL is cut into fixed-size files called segments. *MB (megabyte)* = about one million bytes. 000000010000000000000001 is a segment's file name.

**Streaming replication** — Continuously sending WAL records over the network to a standby, in near real time.

**Standby node** — A copy of the database that follows the main one and stands ready to take over. Also called a *replica* or *secondary*.

**WAL receiver** — The standby's program that receives the WAL stream.

**Logical decoding** — Translating raw WAL bytes into readable row-change events ("row 42 price 100 -> 200").

**pgoutput plugin** — PostgreSQL's built-in translator for logical decoding; a *plugin* is an add-on component plugged into a bigger program.

**Replication slot / Debezium** — A bookmark that remembers how far a consumer has read; Debezium is a tool that uses such a slot to capture changes. *(explained fully in "Prerequisites" and "Learning Objectives" above)*

**8KB page** — The standard unit in which PostgreSQL reads and writes table data: a block of 8 KB (kilobytes; 1 KB = 1,024 bytes), so 8,192 bytes.

**Page Header (24 bytes)** — Bookkeeping at the start of the page, 24 bytes long.

**ItemId array** — A list at the start of the page of small 4-byte "pointers", each saying where one row version sits inside the page.

**Free space** — The unused gap in the middle of a page into which new row versions are placed.

**xmin / xmax** — Hidden fields saying which transaction *created* a row version (xmin) and which transaction *deleted/replaced* it (xmax). A transaction ID (XID) is a number PostgreSQL hands out in order to every transaction.

**ctid** — A row version's physical address: (page number, slot number). Example `(0,47)` = page 0, slot 47.

**xid / lsn** — `xid` = transaction ID. `lsn` (Log Sequence Number) = a position in the WAL, like a page number in the logbook, written in hexadecimal such as `0/1A3F9800`. *(Hexadecimal = a number system using digits 0-9 and letters A-F; it is just a compact way of writing big numbers.)*

**Box-drawing diagram** — The boxes and arrows are text art; arrows show the order in which data flows, numbers 1-5 show the order of steps.

</details>

```
PostgreSQL Write Path (UPDATE products SET price=200 WHERE id=42)
─────────────────────────────────────────────────────────────────

                    ┌────────────────────────────────────────────┐
                    │         Backend Process (per connection)   │
                    │                                            │
                    │  1. Parse + Plan query                     │
                    │  2. Find existing row (heap lookup)        │
                    │  3. Create new row version in buffer pool  │
                    │  4. Write WAL record to WAL buffer         │
                    │  5. Mark old row as deleted (xmax field)   │
                    └──────────────┬─────────────────────────────┘
                                   │
                    ┌──────────────▼─────────────────────────────┐
                    │            WAL Buffer (shared memory)      │
                    │                                            │
                    │  [WAL record: UPDATE products id=42        │
                    │   old_ctid=(0,1) new_ctid=(0,47)           │
                    │   xid=7291 lsn=0/1A3F9800]                │
                    └──────────────┬─────────────────────────────┘
                                   │ WAL writer flushes at COMMIT
                    ┌──────────────▼─────────────────────────────┐
                    │         WAL Files (pg_wal/)                │
                    │  000000010000000000000001  (16 MB segment) │
                    └──────────────┬─────────────────────────────┘
                                   │                    │
                     Streaming     │              Logical│ decoding
                     replication   │              (pgoutput plugin)
                    ┌──────────────▼───┐      ┌─────────▼────────────┐
                    │   Standby Node   │      │  Logical Replication  │
                    │  (WAL receiver)  │      │  Slot / Debezium      │
                    └──────────────────┘      └───────────────────────┘

Heap File layout (one 8KB page):
  ┌────────────────────────────────────────────────────────────┐
  │ Page Header (24 bytes)                                     │
  │ ItemId array (4 bytes per slot)                           │
  │ Free space (middle)                                        │
  │ Tuple: (xmin=7290, xmax=7291, price=100) ← dead          │
  │ Tuple: (xmin=7291, xmax=0,    price=200) ← live          │
  └────────────────────────────────────────────────────────────┘
```

---

## Core Concepts

### 1. The Write-Ahead Log (WAL): Structure and Purpose

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Log (in computing)** — A file that records events in the order they happened, normally by adding to the end. Not to be confused with the logarithm of mathematics.

**Write-Ahead Log (WAL)** — The database's rule: *before* any change is written into the main table files, a short record describing the change must first be written to a log file and safely stored. "Ahead" means the log is always the same as, or ahead of, the table files. After a crash the database re-reads the log and repairs everything.
- *Analogy:* an accountant who writes each entry in a permanent journal first and only afterwards updates the big balance sheet.

**Durability** — The promise that a saved ("committed") change survives crashes and power cuts. *(explained fully in "Learning Objectives" above)*

**Heap (files)** — The files holding the table rows themselves, stored in 8 KB pages. In this chapter "heap writes" means writing those table pages to disk. *(explained fully in "Prerequisites" above)*

**Byte, KB, MB** — A *byte* is the basic unit of storage (it holds one letter or a number 0-255). 1 KB (kilobyte) is about a thousand bytes (exactly 1,024); 1 MB (megabyte) is about a million bytes; 1 GB (gigabyte) about a billion; 1 TB (terabyte) about a trillion.

**8KB heap page** — PostgreSQL reads and writes table data in blocks of 8 KB called pages. Changing one tiny value still means rewriting the whole 8 KB page.

**fsync** — Forces data from memory onto the physical disk and waits until it is truly stored. *(explained fully in "Prerequisites" above)*

**Acknowledge (ACK)** — The reply "got it, it's done". When the database acknowledges a commit it promises the change is saved.

**Microsecond (µs)** — One millionth of a second (0.000001 s). "100µs per fsync" means each flush to disk takes a ten-thousandth of a second.

**NVMe** — A very fast kind of solid-state storage drive (like a flash drive but for servers) that plugs straight into the computer's main data connection.

**Throughput** — How much work is completed per unit of time. Here "~10,000 writes/second" is throughput. The reasoning: if each commit needs its own 100 µs fsync, then 1 second / 100 µs = 10,000 commits per second at most.
- *Analogy:* a checkout till that can serve 10 customers a minute, however long the queue.

**Concurrency benefit** — Gaining speed by letting many things run in an overlapping way. "Zero concurrency benefit" means serving one customer after another with no sharing of work.

**Sequential write** — Writing data one piece after another at the end of a file. Disks and SSDs are far faster at this than at jumping around ("random writes").
- *Analogy:* writing continuously in a notebook versus flipping to a random page for each word.

**Group commit** — Combining the commits of many transactions that arrive at the same moment into one single fsync, so the cost of that slow flush is *amortized* (split) across all of them.
- *Example:* 100 people want to cross a river; one boat trip carries all of them instead of 100 trips.

**Amortized** — Spreading one big cost across many items so each item's share is small.

**Transaction** — A group of changes that must all succeed or all fail together.

**Background writer** — A helper process that quietly writes modified pages from memory to the table files while the main work continues, so commits don't have to wait for it. "Updated lazily" means done later, not immediately.

**Segment / 16 MB** — The WAL is stored as a series of 16 MB files. 16 MB divided by an average record of 200 bytes is about 80,000 records, so one fsync of a segment can cover very many transactions.

**Record structure / binary format** — Records are not stored as readable text but as compact packed bytes laid out in a fixed pattern (that is what "binary format" means).

**XLogRecordHeader** — The fixed-size label at the start of every WAL record. Its fields: `xl_tot_len` (total length of the record in bytes), `xl_xid` (the transaction number that made the change), `xl_prev` (the log position of the previous record, so the records form a chain called a *linked list*), `xl_crc` (a checksum), `xl_info` (flag bits), `xl_rmid` (which component, called a *resource manager*, owns this record: Heap = table data, Btree = indexes, XLOG = the log system itself).

**Checksum / CRC32** — A small number calculated from the data. If the data is later damaged, recalculating gives a different number and the damage is detected. CRC32 is a specific popular formula producing 32 bits.
- *Analogy:* adding up the digits of a number and writing the sum beside it to check you copied it right.

**Block reference** — The part of a record saying exactly *which page* was changed: `spcOid` (tablespace OID — a tablespace is a folder location for data files), `dbOid` (which database), `relOid` (which table/index; "relation" is PostgreSQL's word for table or index), `block_id` (page number within that file), `forknum` (which "fork" of the file: 0 = main data, 1 = FSM free-space map, 2 = VM visibility map), `bimg_len` (length of a full-page image if included). *OID = Object Identifier, a unique number PostgreSQL gives every object.*

**Data payload** — The actual content of the change; its format depends on the kind of change. For a heap UPDATE: the old tuple's position, the old tuple's xmax, and the new tuple's data.

**LSN (Log Sequence Number)** — A position in the WAL, counted in bytes from the very beginning. It only ever grows (*monotonically increasing*) and is unique in the whole cluster (a *cluster* is one PostgreSQL installation with all its databases). It is written as two hexadecimal parts, e.g. `0/1A3F9800` (hexadecimal = base-16 numbers using 0-9 and A-F).
- *Analogy:* a page-and-line number in a never-ending diary.

**Full-page image (FPI)** — After a checkpoint, the first time a page is changed, PostgreSQL copies the whole 8 KB page into the WAL. A *checkpoint* is a periodic moment when the database makes sure all modified pages in memory are written to the table files.
- *Why:* to protect against a **torn write**, when the operating system crashes in the middle of writing a page and leaves half old, half new data. The saved full copy lets recovery restore the page.

**full_page_writes** — The setting that controls FPIs. `full_page_writes = off` skips them: the WAL is 30-50% smaller but a crash can corrupt data unless the hardware guarantees that a sector (the smallest disk write unit) is written all-or-nothing (*atomic sector writes*).

**OS (operating system)** — The main software (Linux, Windows, macOS) that manages the computer; an "OS crash" means that whole layer fails.

**HOT (Heap-Only Tuple) update** — An optimisation: if the new row version fits on the same page and no *indexed* column changed, PostgreSQL doesn't touch the indexes. The old version's `ctid` simply points to the new one on the same page. *(An index is a lookup structure explained in "Prerequisites" above; `ctid` is a row version's address, page and slot.)*
- *Why it matters:* far less WAL data and less index clutter ("bloat").

**WAL file naming** — Files live in `PGDATA/pg_wal/`. *PGDATA* is the folder holding the database's files. Names such as `000000010000000000000001` hold three 8-character hexadecimal parts: timeline, log id, segment id. A **timeline** is a numbered "branch of history" of the database; it increases after a standby is promoted, so the new primary's WAL cannot be confused with the old one.

**initdb** — The command that creates a brand-new PostgreSQL database cluster; the segment size is fixed at this moment.

**Recycle (segments)** — Reusing old, no-longer-needed WAL files by renaming them instead of deleting and recreating.

**restart_lsn** — For a replication slot, the oldest WAL position that the consumer might still need. WAL from this point onwards must be kept, which is how WAL bloat arises when a consumer stalls.

**Retained** — Kept on disk rather than deleted.

</details>

WAL is PostgreSQL's durability mechanism. Before any change is reflected in the heap files, a WAL record describing the change must be flushed to disk. This is the "write-ahead" guarantee: the log is always ahead of, or equal to, the heap.

#### Why WAL Enables Durability Without Synchronous Heap Writes

Without WAL, guaranteeing durability requires fsyncing the entire 8KB heap page before acknowledging every commit. At 100µs per fsync on NVMe, that limits throughput to ~10,000 writes/second with zero concurrency benefit.

With WAL:
1. Append a small WAL record (50–200 bytes) to the WAL file — sequential write
2. fsync the WAL file — one fsync amortized across hundreds of concurrent transactions via group commit
3. Acknowledge the commit
4. The heap file is updated lazily by the background writer

At a WAL segment size of 16 MB and 200-byte average record size, a single fsync covers ~80,000 transactions. This is the performance multiplier that makes databases fast.

#### WAL Record Structure

```
WAL Record (binary format):
┌──────────────────────────────────────────────────────────────────┐
│  XLogRecordHeader (24 bytes)                                     │
│    xl_tot_len   (4 bytes) — total record length                  │
│    xl_xid       (4 bytes) — transaction ID                       │
│    xl_prev      (8 bytes) — LSN of previous record (linked list) │
│    xl_crc       (4 bytes) — CRC32 checksum                       │
│    xl_info      (1 byte)  — resource manager flags               │
│    xl_rmid      (1 byte)  — resource manager (Heap, Btree, XLOG) │
│                                                                  │
│  Block Reference (per modified data page):                       │
│    rnode.spcOid   — tablespace OID                               │
│    rnode.dbOid    — database OID                                 │
│    rnode.relOid   — relation OID                                 │
│    block_id       — page number in relation file                 │
│    forknum        — main=0, FSM=1, VM=2                          │
│    bimg_len       — full-page image length (if FPI)              │
│                                                                  │
│  Data Payload (resource-manager-specific):                       │
│  For HEAP UPDATE:                                                │
│    old tuple offset, xmax of old tuple                           │
│    new tuple data (full or HOT-updated columns only)             │
└──────────────────────────────────────────────────────────────────┘

LSN (Log Sequence Number): 8-byte absolute byte offset from WAL origin
  Format: segment/offset (e.g., 0/1A3F9800)
  Monotonically increasing, globally unique within a cluster
```

**Full-page images (FPI):** On the first modification of a heap page after a checkpoint, PostgreSQL writes the entire 8KB page into the WAL record. This protects against torn writes (partial page writes on OS crash). After `full_page_writes = off` — dangerous unless the hardware guarantees atomic sector writes — FPI are omitted, reducing WAL size 30–50% but risking data corruption.

**HOT (Heap-Only Tuple) updates:** If the updated row fits on the same heap page AND no indexed columns changed, PostgreSQL performs a HOT update: no new index entry is written, and the old tuple's `ctid` points to the new tuple on the same page. This dramatically reduces WAL volume and index bloat for in-place updates of non-indexed columns.

#### WAL File Naming and Rotation

```
WAL files: PGDATA/pg_wal/
  000000010000000000000001   (timeline=1, segment=1)
  000000010000000000000002   (timeline=1, segment=2)
  000000020000000000000003   (timeline=2 — after promotion)

Name breakdown: [8-char timeline][8-char logid][8-char segid]
Default segment size: 16 MB (set at initdb time)

PostgreSQL recycles old segments after checkpoint.
Segments needed by replication slots are RETAINED until
the slot consumer advances its restart_lsn past them.
This is the WAL bloat risk.
```

---

### 2. MVCC: Multi-Version Concurrency Control

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**MVCC** — The technique of storing multiple versions of each row. A writer creates a new version instead of overwriting; a reader looks at the version that was current when its transaction began. Readers never block writers and writers never block readers. *(explained fully in "Chapter 30 — Database Replication Internals" above)*

**Row lock** — A lock on a single row that prevents two writers changing the same row simultaneously. MVCC removes the need for *read* locks.

**Snapshot** — A frozen picture of "which transactions had finished when I started". The database uses it to decide which versions you may see.
- *Analogy:* taking a photograph of a whiteboard; later changes to the board don't affect your photo.

**Transaction ID (XID)** — A counter number assigned to each transaction in the order they begin (100, 200, 300 ...). It is the way MVCC decides "who came first".

**Tuple** — PostgreSQL's word for one stored version of a row.

**Struct / `typedef struct`** — The code block is in the *C language*, a low-level programming language used to write PostgreSQL itself. A `struct` is a named bundle of fields stored together, like a form with several boxes. `typedef` gives the bundle a short name, here `HeapTupleHeaderData`.

**Comments `//`** — In C, text after `//` on a line is a note for humans and is ignored by the computer.

**Data types `TransactionId`, `CommandId`, `ItemPointerData`, `uint16`, `uint8`** — Each field declares the kind of value it holds. `uint16` = *unsigned integer, 16 bits*: a whole number from 0 to 65,535 (unsigned = never negative); `uint8` = unsigned 8-bit, 0 to 255. `TransactionId` is a number holding an XID; `CommandId` numbers the commands inside one transaction; `ItemPointerData` holds a (page, offset) address.

**Tuple header fields** — `t_xmin`: the transaction that inserted this version. `t_xmax`: the transaction that deleted it (0 = still alive). `t_cid`: command number within the transaction. `t_ctid`: location of this version or of its newer version. `t_infomask`/`t_infomask2`: bundles of flag bits (such as hint bits). `t_hoff`: where the user's data begins after the header. After the header come a *null bitmap* (a bit per column saying "this value is empty") and the row's actual data.

**Hint bits** — Flags stored in the tuple saying "the transaction that created/deleted me is known to have committed". The first reader that checks the *commit log* (called CLOG, now `pg_xact`, a record of which transactions committed or aborted) writes the answer into the tuple, so later readers don't have to look it up again.
- *Analogy:* sticking a note on a file saying "already verified".

**Commit log (CLOG / pg_xact)** — A compact table with two bits per transaction recording whether it committed, aborted, or is still in progress.

**Visibility check** — The test "may my transaction see this row version?". In the example: a version is visible if its creator committed before the snapshot and its deleter either doesn't exist or hadn't committed before the snapshot. That is why transaction 200 still sees price = 100.

**Snapshot Isolation** — A guarantee that a transaction sees a consistent frozen picture of the data for its whole duration, unaffected by other transactions committing meanwhile. It is the *Isolation* part ("I") of ACID, in a strong form. *Note:* PostgreSQL's default level (*Read Committed*) takes a fresh snapshot for every statement; the whole-transaction frozen snapshot described here is what you get with the *Repeatable Read* level.

**Dead tuple accumulation** — Each UPDATE leaves a dead old version behind. Problems: disk space grows with the update rate; sequential scans (reading a whole table from start to end) must step over them; indexes accumulate entries pointing to dead rows (*index bloat*); and the `oldest_xmin` horizon (the oldest transaction number that might still need old versions) can't advance, which blocks XID freezing (explained below).

**Autovacuum** — A background PostgreSQL helper that automatically runs VACUUM and ANALYZE (which refreshes the statistics the query planner uses) when enough rows have changed. The default trigger is about 20% of the rows being dead (`autovacuum_vacuum_scale_factor = 0.2`).

**The arithmetic in the code block** — 1 million rows with 10 updates per row per day gives 10 million dead tuples per day. At 100 bytes each that is 10,000,000 × 100 = 1 GB per day. The 20% trigger on 1M rows = 200,000 dead rows ≈ 200 MB waiting before autovacuum starts. The `×` sign means multiply. Space is marked *reusable* inside the file but not returned to the operating system.

**VACUUM** — The command that cleans out dead tuples. *VERBOSE* means "print detailed progress messages". In the sample output, "removed 15,234 dead row versions in 18 pages" shows how many dead versions it removed and in how many 8 KB pages; "nonremovable" versions are those some transaction may still need.

**What VACUUM does** — Marks dead slots reusable; removes index entries pointing at them; updates the **Free Space Map (FSM)** (a record of where each page has spare room) and the **Visibility Map (VM)**; and advances `relfrozenxid` (the table's "oldest unfrozen transaction number") by *freezing* old tuples.

**VACUUM FULL** — A heavy variant that rewrites the whole table into a new compact file, finally returning space to the operating system, but it takes an *exclusive lock* (nobody else can use the table meanwhile).

**Visibility Map** — A bitmap (a row of 1-bit on/off flags) with one bit per page. A set bit means every row on the page is visible to everyone, so VACUUM can skip it and **index-only scans** (answering a query from the index alone, without visiting the heap) can skip reading the heap page.

**XID wraparound** — The XID is stored in 32 bits, so only about 4.3 billion distinct values exist and the counter eventually starts over. XIDs are compared *modulo 2^32* (counting on a circle, like a clock). Notation 2³² = 4,294,967,296 and 2³¹ ≈ 2.1 billion. A transaction number more than 2³¹ steps in the past is wrongly read as "in the future", so its rows become invisible. The chapter calls it *the most catastrophic failure* because data seems to vanish with no hardware fault. *Note:* modern PostgreSQL also has a safety net: about a million XIDs before the limit it stops accepting new write transactions and demands a manual vacuum, so in practice you meet a forced outage before you meet silently invisible data.
- *Analogy:* a car odometer rolling over from 999,999 to 000,000: afterwards a "newer" number looks older.

**FrozenTransactionId (XID 2)** — A special marker. VACUUM *freezes* old tuples by labelling them with it, meaning "older than every transaction, always visible", which prevents wraparound problems.

**SQL in the monitoring query** — `SELECT` chooses columns to show; `FROM pg_database` names the table (a PostgreSQL system table listing databases); `AS xid_age` gives the result column a nickname; `age(datfrozenxid)` calculates how many transactions old the database's oldest unfrozen XID is; `round(x, 1)` rounds to one decimal; `::numeric` converts a value to a decimal number so division doesn't drop fractions; `/ 2100000000 * 100` turns it into a percentage of the danger limit; `ORDER BY ... DESC` sorts largest first; `LIMIT 20` shows only 20 rows; `WHERE relkind = 'r'` keeps only ordinary tables; `pg_class` is the system table listing tables and indexes; `--` starts a comment line. The thresholds: alert above 1 billion (about 48%), critical above 1.8 billion (about 86%).

**ALTER TABLE ... SET (...)** — Changes settings for a single table. Here: `autovacuum_vacuum_scale_factor = 0.01` runs vacuum at 1% dead rows instead of 20%; `autovacuum_vacuum_threshold = 100` is a minimum count of dead rows; `autovacuum_freeze_max_age = 500000000` forces freezing at 500 million transactions rather than the default 200 million. "High-churn table" means one whose rows change very often.

</details>

MVCC allows readers to access consistent historical snapshots without acquiring row locks, by maintaining multiple versions of each row. Writers create new versions; readers consult the version visible at their transaction's start time.

#### Tuple Header Fields

```c
// src/include/access/htup_details.h (simplified)
typedef struct HeapTupleHeaderData {
    TransactionId t_xmin;     // XID of the inserting transaction
    TransactionId t_xmax;     // XID of the deleting transaction (0 = alive)
    CommandId     t_cid;      // Command ID within transaction
    ItemPointerData t_ctid;   // (page, offset) of this or newer version
    uint16        t_infomask;  // Hint bits (XMIN_COMMITTED, XMAX_COMMITTED, etc.)
    uint8         t_infomask2;
    uint8         t_hoff;      // Offset to user data
    // Null bitmap + row data follows
} HeapTupleHeaderData;
```

**Hint bits** cache visibility results: once PostgreSQL checks the commit status of `t_xmin` or `t_xmax` in the commit log (CLOG/pg_xact), it sets a hint bit in the tuple header so future lookups skip the CLOG. This is a minor but important performance optimization for hot rows.

#### MVCC Visibility Example

```
Transaction history:
  XID 100: INSERT product(id=42, price=100)  → COMMIT
  XID 200: BEGIN (snapshot: committed up to XID 199)
  XID 300: UPDATE product SET price=200      → COMMIT

Heap after XID 300 commits:
  Slot 1: (t_xmin=100, t_xmax=300, price=100, ctid→slot2)  ← old version
  Slot 2: (t_xmin=300, t_xmax=0,   price=200, ctid→self)   ← new version

XID 200 visibility check:
  Slot 1: t_xmin=100 committed before XID 200 started? YES → created before snapshot
           t_xmax=300 committed before XID 200 started? NO  → not yet deleted at snapshot
           Result: VISIBLE to XID 200 → price = 100

  Slot 2: t_xmin=300 committed before XID 200 started? NO → created after snapshot
           Result: NOT VISIBLE to XID 200

XID 200 sees price=100 even though price=200 is committed.
This is Snapshot Isolation — the "I" in ACID.
```

#### Dead Tuple Accumulation

Every UPDATE creates a new tuple version and marks the old with `t_xmax`. Dead tuples:
1. Consume disk space proportional to the update rate
2. Slow sequential scans (dead tuples are traversed and skipped)
3. Bloat indexes (entries pointing to dead tuples accumulate)
4. Block the `oldest_xmin` horizon from advancing (preventing XID freezing)

```
Table: 1 million rows, 10 updates/row/day = 10 million dead tuples/day
Each dead tuple: 100 bytes
Daily dead tuple storage: 10M × 100 = 1 GB/day

Between autovacuum runs (default: triggered when 20% of rows are dead):
  Threshold: 1M rows × 20% = 200,000 dead rows = 200 MB before vacuum fires
  After vacuum: dead tuples marked reusable (space NOT returned to OS)
```

#### VACUUM: Dead Tuple Reclamation

```sql
VACUUM VERBOSE products;
-- INFO: scanned index "products_pkey" to remove 15,234 row versions
-- INFO: "products": removed 15,234 dead row versions in 18 pages
-- INFO: found 15,234 removable, 84,523 nonremovable row versions
--       in 567 out of 2,849 pages
```

**What VACUUM does:**
- Marks dead tuple slots as reusable (no OS disk space returned)
- Removes index entries pointing to dead tuples
- Updates the Free Space Map (FSM) and Visibility Map (VM)
- Advances `relfrozenxid` (freezes old tuples to prevent wraparound)

**What VACUUM does NOT do:**
- Return disk space to the OS (only `VACUUM FULL` does, with an exclusive table lock)
- Run as a single operation atomically (it releases locks between pages for concurrent access)

**Visibility Map:** 1-bit-per-page bitmap. If bit is set, ALL tuples on that page are visible to all active transactions — no dead tuples, VACUUM can skip it. Used by Index-Only Scans to skip heap fetches.

#### XID Wraparound: The Most Catastrophic PostgreSQL Failure

PostgreSQL XID is a 32-bit integer. XIDs are compared modulo $2^{32}$. After $2^{31} \approx 2.1$ billion transactions past a tuple's `t_xmin`, the database considers that XID to be in the "future" — and the tuple becomes invisible. Every row in affected tables returns 0 results. **Total logical data loss without any hardware failure.**

```sql
-- Critical monitoring: XID age across all databases
SELECT datname, age(datfrozenxid) AS xid_age,
       round(age(datfrozenxid)::numeric / 2100000000 * 100, 1) AS pct_of_limit
FROM pg_database
ORDER BY xid_age DESC;

-- Alert at > 1 billion (48% of limit)
-- CRITICAL at > 1.8 billion (86% of limit)

-- Per-table monitoring:
SELECT schemaname, relname, age(relfrozenxid) AS xid_age
FROM pg_class
WHERE relkind = 'r'
ORDER BY age(relfrozenxid) DESC
LIMIT 20;
```

**Prevention:** VACUUM freezes old tuples by replacing `t_xmin` with `FrozenTransactionId` (XID 2), which is always considered "in the past." Configure per-table aggressive vacuum for high-churn tables:

```sql
ALTER TABLE high_churn_events SET (
    autovacuum_vacuum_scale_factor = 0.01,  -- Vacuum at 1% dead (not 20% default)
    autovacuum_vacuum_threshold = 100,
    autovacuum_freeze_max_age = 500000000   -- Force freeze at 500M (not 200M default)
);
```

---

### 3. Physical (Streaming) Replication

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Physical replication** — The primary sends its raw WAL bytes to standbys, which replay them to keep identical (byte-for-byte) copies of the table files. *(explained fully in "Learning Objectives" above)*

**Primary / standby** — The *primary* is the one main database that accepts writes. A *standby* is a read-only follower that continuously replays the primary's log and can take over if the primary dies.

**Process** — A running program instance. A database runs several cooperating processes at once.

**TCP streaming** — TCP (Transmission Control Protocol) is the reliable, in-order way computers send data over a network. The WAL flows over a TCP connection continuously.

**Background processes** — *WAL writer* flushes the WAL buffer to disk; *WAL sender* ships WAL to each standby; *Checkpointer* writes dirty buffers (modified pages in memory) and records a checkpoint; *Background writer* trickles dirty pages to disk between checkpoints; *Autovacuum* runs VACUUM/ANALYZE. On the standby: *WAL receiver* gets the stream and stores it in the standby's `pg_wal/`; the *Startup* process replays the records onto the standby's heap, which is called *recovery mode*.

**Synchronous replication** — The primary does not confirm a commit to the client until at least one standby confirms it has the WAL. Zero loss of confirmed transactions, but slower, and if the standby disappears the primary can stall.
- *Analogy:* a courier who must get a signature before leaving.

**Asynchronous replication** — The primary confirms first and ships the WAL afterwards. Faster and always available, but if the primary crashes after confirming and before shipping, those changes are lost.
- *Analogy:* dropping a letter in a postbox and trusting it will arrive.

**RPO (Recovery Point Objective)** — How much recent data you can afford to lose, measured in time. "RPO: 0-30 seconds" means up to 30 seconds of changes may be lost; RPO 0 means none.

**RTT (round-trip time)** — The time for a message to travel to another computer and for the reply to return. "+RTT to standby" means every commit pays this extra wait. Same data centre (DC): about 1 ms; across data centres: 50-150 ms. *(ms = millisecond, one thousandth of a second)*

**synchronous_commit** — The setting for how safe a commit must be before the client is told "done". `off`: do not even wait for the local fsync (an operating-system crash can lose the last few commits, though the database stays consistent). `local`: wait for fsync on the primary only. `on`: fsync plus a synchronous standby's confirmation (this is PostgreSQL's real default; it behaves like `local` unless `synchronous_standby_names` lists a standby, so the chapter's "default-like" remark for `local` is loose). `remote_write`: the standby has received it into its memory but not necessarily flushed it to disk. `remote_apply`: the standby has replayed it so a read there will see it (strongest, slowest).

**synchronous_standby_names = 'ANY 1 (standby1, standby2)'** — Lists which standbys count as synchronous; `ANY 1` means "any one of these two is enough". This avoids a *single point of failure* (one component whose failure stops everything).

**Replication lag** — The delay between the primary and a standby. *(explained fully in "Learning Objectives" above)* The chapter lists three causes.

**Network bandwidth / Gbps / MB/s** — Bandwidth is how much data a connection can carry per second. 1 Gbps (gigabit per second) = 125 MB/s (megabytes per second), because 8 bits make a byte. Example from the chapter: 100 MB/s of WAL on a 125 MB/s link leaves 25 MB/s spare. If WAL bursts to 150 MB/s for 10 seconds the backlog grows 50 MB/s × 10 s = 500 MB, and it takes 500 / 25 = 20 s to catch up. *Saturation* means the link is completely full.

**wal_compression = lz4** — Shrinks WAL on the way out (LZ4 is a very fast compression method that makes data smaller) by 30-50%. **NIC** = network interface card, the hardware that connects a computer to a network; a *dedicated replication NIC* means a separate connection just for this traffic.

**Replay bottleneck** — A *bottleneck* is the slowest step that limits the whole flow. The standby's Startup process replays WAL one record after another in a single thread (a *thread* is one line of execution inside a program) in PostgreSQL 15 and earlier, so many tiny transactions can use up its CPU (central processing unit, the chip that executes instructions). `max_parallel_apply_workers_per_subscription = 8` (PostgreSQL 16+) lets several workers apply changes in parallel, but it applies only to logical replication subscriptions. *Note:* replay on a physical standby is still done by a single process in current PostgreSQL versions, so the "Mitigation (PostgreSQL 16+)" label in the chapter does not fix physical replay.

**Standby query conflict** — A long-running read query on the standby uses an old snapshot. If the primary vacuumed away rows that snapshot still needs, replaying that WAL would break the query. PostgreSQL either cancels the query or pauses replay. `max_standby_streaming_delay = 30s` = how long replay may wait before cancelling. `hot_standby_feedback = on` = the standby tells the primary its oldest needed XID so the primary's autovacuum keeps those rows, at the price of more bloat on the primary.

**HA standby vs analytics replica** — An *HA standby* is kept clean and quick for failover. An *analytics replica* serves heavy, long reports and tolerates lag. The chapter recommends different settings for each.

**Measuring lag (SQL)** — `pg_stat_replication` is a system view with one row per connected standby. `write_lag`, `flush_lag`, `replay_lag` are time delays at each stage. `pg_wal_lsn_diff(a, b)` subtracts two WAL positions to give bytes; `pg_current_wal_lsn()` is the primary's current position; `replay_lsn` is how far the standby has replayed; `pg_size_pretty()` formats bytes as KB/MB/GB; `pg_last_xact_replay_timestamp()` is when the standby last replayed a commit, so `now() - that` is lag in time; `client_addr`, `state`, `sync_state` show the standby's address, status and whether it is sync or async.

**Patroni** — A tool that manages a PostgreSQL cluster's high availability: it watches the primary, elects a new one when it fails and promotes it automatically. Companies such as Zalando and GitLab use it.

**YAML (patroni.yml)** — A simple human-readable configuration file format using `key: value` lines and indentation. `#` starts a comment. Keys explained: `scope` = cluster name; `name` = this node; `etcd.hosts` = addresses of the etcd servers, written `host:port` (2379 is etcd's port, a numbered "door" on a machine); `ttl: 30` = the leader's claim expires after 30 s unless renewed; `loop_wait: 10` = check every 10 s; `retry_timeout: 30` = give up on the coordination store after 30 s; `maximum_lag_on_failover: 10485760` = a standby more than 10 MB behind (10 × 1,024 × 1,024 bytes) may not be promoted; `use_pg_rewind` = allow quick rejoin; `wal_level: replica` = log enough detail for physical replication; `listen: 0.0.0.0:5432` = accept connections on all network addresses on PostgreSQL's usual port 5432; `data_dir` = where the data files live.

**etcd / DCS (Distributed Configuration Store)** — etcd is a small, reliable, replicated key-value store (it stores name-to-value pairs, like a shared phone book) that uses Raft consensus. Patroni uses it as a DCS to agree on who the leader is. **Consul** is a similar product. **TTL (time to live)** = how long a record remains valid without renewal.

**Leader key / CAS** — The "leader key" is a record in etcd saying who is primary. *CAS (compare-and-set)* means "write this only if the current value is still what I expect", so when two standbys race, exactly one succeeds.

**Heartbeat** — A regular "I'm alive" signal; if it stops, others assume the sender died.

**pg_promote() / timeline** — The function that turns a standby into a primary; afterwards the timeline number increases by one.

**HAProxy / PgBouncer / REST API (:8008)** — *HAProxy* is a load balancer (a program that spreads incoming connections across servers) and can route to the current primary. *PgBouncer* is a connection pooler (it lets thousands of clients share a few real database connections). *Patroni's REST API* is a small web interface on port 8008 that reports which node is primary.

**The failover timeline (T+0:00 ... T+0:36)** — Reads as "time since the crash, in minutes:seconds"; total about 36 seconds. Data loss is zero with synchronous replication, or up to the lag at the moment of crash with asynchronous.

**pg_rewind** — A tool that repairs the old primary so it can rejoin as a standby by copying only the blocks that changed, instead of a full copy. *(explained fully in "7. pg_rewind" below)*

</details>

Physical replication ships raw WAL byte streams to standbys, which replay them to maintain byte-identical heap files.

#### Architecture and Processes

```
Primary                              Standby(s)
───────                              ──────────
WAL writer → pg_wal/                 WAL receiver process
                 │                          │
                 └──────────────────────────┘
                      TCP streaming (real-time)

Primary background processes:
  WAL writer    — flushes WAL buffer to pg_wal files
  WAL sender    — streams WAL records to connected standbys
  Checkpointer  — flushes dirty buffers, writes checkpoint record
  Background writer — gradually flushes dirty pages between checkpoints
  Autovacuum    — runs VACUUM/ANALYZE as needed

Standby processes:
  WAL receiver  — receives WAL stream, writes to standby pg_wal/
  Startup       — replays WAL records on standby's heap (recovery mode)
```

#### Synchronous vs Asynchronous Replication

```
Asynchronous (default):
  Client → Primary commits + WAL flushed → ACK to client
  Primary WAL sender ships WAL to standby AFTER ACK (background)
  Risk: Primary crash after ACK but before WAL shipped = DATA LOSS
  RPO: 0 - 30 seconds (bounded by replication lag at failure time)

Synchronous (synchronous_commit = on):
  Client → Primary → WAL flushed AND standby acknowledges receipt → ACK
  Zero data loss for committed transactions
  Risk: Sync standby unavailable → primary blocks ALL writes indefinitely
  Write latency increase: +RTT to standby (same DC: +1ms, cross-DC: +50-150ms)

synchronous_standby_names = 'ANY 1 (standby1, standby2)'
  → Wait for ANY 1 of listed standbys (not ALL — avoids single point of block)

synchronous_commit settings:
  off           → No fsync before ACK (data loss on OS crash, not just DB crash)
  local         → fsync on primary only (default-like behavior)
  on            → fsync + sync standby ack
  remote_write  → Standby received (buffered) but not necessarily fsynced
  remote_apply  → Standby has replayed (highest consistency guarantee, highest lag)
```

#### Three Root Causes of Replication Lag

**Cause 1: Network bandwidth saturation**

```
WAL generation at 100 MB/s on a 1 Gbps (125 MB/s) link:
  Available headroom: 25 MB/s
  Burst to 150 MB/s for 10 seconds: lag grows at 50 MB/s × 10s = 500 MB lag
  Recovery time: 500 MB / 25 MB/s = 20 seconds to drain lag

Mitigation:
  wal_compression = lz4    (reduces WAL bandwidth 30-50%)
  Dedicated replication NIC
  Cross-region: 10 Gbps dedicated circuits
```

**Cause 2: Standby replay bottleneck**

The Startup process replays WAL serially (single-threaded in PostgreSQL ≤15). High-frequency small-transaction workloads saturate replay CPU.

```
Mitigation (PostgreSQL 16+):
  max_parallel_apply_workers_per_subscription = 8
  (Previously limited to logical replication subscriptions)
  
For physical replication prior to PG16:
  Use larger transactions to batch WAL records per fsync
  Reduce index count on standby tables (fewer index updates to replay)
```

**Cause 3: Long-running queries on standby block WAL replay**

A query on the standby holds a snapshot that conflicts with VACUUM-related WAL records from the primary. PostgreSQL must either cancel the standby query or pause WAL replay.

```
max_standby_streaming_delay = 30s  → Cancel conflicting standby queries after 30s
hot_standby_feedback = on          → Standby sends oldest XID to primary;
                                     primary's autovacuum skips rows the standby needs
                                     RISK: causes primary table bloat on high-write loads

Best practice:
  hot_standby_feedback=on for analytics replicas with long queries
  hot_standby_feedback=off for HA standbys (clean failover priority)
  max_standby_streaming_delay=30s on analytics replicas
```

#### Measuring Replication Lag

```sql
-- On primary: lag per connected standby
SELECT client_addr, state, sync_state,
       write_lag, flush_lag, replay_lag,
       pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS lag_bytes,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn)) AS lag_pretty
FROM pg_stat_replication;

-- On standby: time-based lag (most useful for SLA monitoring)
SELECT now() - pg_last_xact_replay_timestamp() AS replication_lag_time;
```

#### Patroni: Production PostgreSQL HA

Patroni is the industry-standard HA solution (used by Zalando, GitLab, Timescale, AWS internally).

```yaml
# patroni.yml (simplified)
scope: pg-cluster
name: postgres-01

etcd:
  hosts: etcd1:2379,etcd2:2379,etcd3:2379

bootstrap:
  dcs:
    ttl: 30                               # Leader TTL in DCS
    loop_wait: 10                         # Heartbeat interval
    retry_timeout: 30                     # DCS operation timeout
    maximum_lag_on_failover: 10485760     # 10 MB: max lag on promoted standby
    postgresql:
      use_pg_rewind: true
      parameters:
        wal_level: replica
        synchronous_commit: "on"
        synchronous_standby_names: "ANY 1 (postgres-02,postgres-03)"

postgresql:
  listen: 0.0.0.0:5432
  data_dir: /data/postgres
```

**Patroni failover sequence:**

```
T+0:00  Primary (postgres-01) crashes
T+0:10  Heartbeat missed. Standbys watch etcd.
T+0:30  TTL expires. Leader key removed from etcd.
T+0:31  postgres-02 and postgres-03 race to acquire leader key.
         etcd CAS ensures exactly ONE winner.
T+0:31  postgres-02 wins. Writes leader key (new TTL=30s).
T+0:32  postgres-02 calls pg_promote().
T+0:33  Startup process finishes WAL replay. postgres-02 opens for writes.
T+0:34  postgres-03 detects new leader, reconnects as standby to postgres-02.
T+0:35  HAProxy/PgBouncer detect new primary via Patroni REST API (:8008).
T+0:36  Application write connections routed to postgres-02.

Total failover: ~36 seconds
Data loss: 0 seconds (sync replication) or up to lag at T+0:00 (async)

When postgres-01 returns:
  pg_rewind runs: rewinds WAL to timeline branch point, only copies changed blocks
  postgres-01 rejoins as standby to postgres-02
  pg_rewind time: seconds to minutes (vs hours for full base backup)
```

---

### 4. Logical Replication

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Logical replication** — Sends decoded, readable row changes (INSERT/UPDATE/DELETE with column values) instead of raw bytes. *(explained fully in "Chapter 30 — Database Replication Internals" above)*

**INSERT / UPDATE / DELETE** — The three SQL commands that add, change and remove rows.

**Major version** — A big release such as PostgreSQL 14 versus 16 (as opposed to small bug-fix releases). Physical replication needs identical major versions because raw bytes change between them; logical doesn't.

**Cross-engine** — Between different kinds of software: the chapter lists Kafka, Redis and Elasticsearch (a search engine database).

**Publication / filter** — Choosing only some tables, or only some rows by a `WHERE` condition (a rule such as "only rows where country = 'US'"), from PostgreSQL 15 onward.

**Logical decoding** — Translating WAL bytes into row events using the **system catalog** (the database's own internal tables, such as `pg_class` for tables and `pg_attribute` for columns, that describe what tables and columns exist). `pgoutput` is the standard decoder plugin. The example output shows a `relation` (table name), the operation, and `old` and `new` column values.

**PUBLICATION / SUBSCRIPTION** — On the sending (primary) side, `CREATE PUBLICATION products_pub FOR TABLE products, orders;` defines what to offer. On the receiving (subscriber) side, `CREATE SUBSCRIPTION products_sub CONNECTION '...' PUBLICATION products_pub;` says where to connect and what to receive. The `CONNECTION 'host=primary ...'` text is a connection string: key=value pairs for host, port, user and so on.

**Replication slot internals** — The slot (a named bookmark kept by the primary) is visible in `pg_replication_slots` with: `slot_name`, `plugin` (the decoder), `restart_lsn` (WAL must be kept from here onward) and `confirmed_flush_lsn` (the consumer has confirmed receipt up to here). If the consumer stalls, WAL piles up in `pg_wal/` without limit; when the disk fills PostgreSQL stops accepting writes: a complete outage.

**max_slot_wal_keep_size** — Setting (PostgreSQL 13+) that caps WAL kept for a slot, e.g. `ALTER SYSTEM SET max_slot_wal_keep_size = '20GB'`. `ALTER SYSTEM SET` writes a server-wide setting. A slot that falls further behind is invalidated; the consumer must resync (copy everything again) but the primary survives.

**Monitoring query** — Lists each slot with `active` (is a consumer connected?) and the retained WAL size as `current position - restart_lsn`.

**Go (Golang)** — A programming language made by Google, popular for network services. The next block of code is Go. Line-by-line vocabulary: `package replication` names the file's group of code; `import (...)` pulls in outside libraries (`context`, `fmt` for formatting text, `log`, and the PostgreSQL libraries `pgx`/`pgconn` and `pglogrepl`); `type ChangeHandler func(...) error` defines a *function type* (a recipe that takes inputs and might return an error); `type Consumer struct { ... }` defines a record type with named fields; `*pgconn.PgConn` means "a pointer (reference) to a connection object"; `map[string]ChangeHandler` is a dictionary from text keys to handlers; `[]string` is a list of strings; `interface{}` means "any type of value"; `uint32` is an unsigned 32-bit number.

**Go constructs used** — `func (c *Consumer) Run(...) error` defines a *method* (a function attached to Consumer) that returns an error value; `ctx context.Context` is a carrier for cancellation and timeouts; `err := ...` declares a variable and `:=` assigns; `if err != nil { return ... }` is Go's standard "if something went wrong, stop and report"; `fmt.Errorf("...: %w", err)` builds an error that wraps the original; `for { ... }` loops forever; `switch msg := msg.(type) { case *X: ... }` chooses code according to the actual type of a message (a *type switch*); `continue` skips to the next loop round; `nil` means "nothing/no value"; `log.Printf` writes a log line; `make(map...)` creates an empty dictionary; `range` walks over a list; `string(tc.Data)` converts raw bytes to text; `//` starts a comment. `ok` in `h, ok := c.handlers[relation]` tells whether the key was found.

**What the consumer does** — It starts replication from an LSN, then receives messages. A `RelationMessage` describes a table's columns (cached so later rows can be decoded); `Insert/Update/DeleteMessage` carry changed rows; `CommitMessage` marks a finished transaction. At commit it sends `StandbyStatusUpdate` back (WAL write/flush/apply positions) so the primary may advance the slot and free old WAL, then saves the position (`persistLSN`) durably so it can resume after a restart. `decodeColumns` turns a row's raw columns into a name-to-value map: data type `'n'` = NULL (no value) and `'t'` = text. **pglogrepl** is a Go library that speaks PostgreSQL's logical replication protocol.

</details>

Physical replication ships raw WAL bytes. Logical replication decodes WAL into high-level row-change events (INSERT/UPDATE/DELETE with column values), enabling:

- Cross-major-version replication (PG14 primary → PG16 subscriber)
- Cross-engine replication (PostgreSQL → Kafka, Redis, Elasticsearch)
- Per-table replication (subset of tables, not entire cluster)
- Row-filtered replication (WHERE clause on publication in PG15+)

#### How Logical Decoding Works

```
WAL record (raw binary):
  {HEAP_UPDATE, block=5, offset=47, new_tuple_data=...}

pgoutput plugin decodes using system catalog (pg_attribute, pg_class):
  → {relation="public.products", op="UPDATE",
     old={id=42, price=100}, new={id=42, price=200}}

PostgreSQL 10+ native logical replication:
  Primary side: PUBLICATION (what to expose)
  Subscriber side: SUBSCRIPTION (where to apply)
  
  CREATE PUBLICATION products_pub FOR TABLE products, orders;
  -- On subscriber:
  CREATE SUBSCRIPTION products_sub
      CONNECTION 'host=primary ...'
      PUBLICATION products_pub;
```

#### Replication Slot Internals and WAL Bloat

```
Slot state in pg_replication_slots:
  slot_name:             my_slot
  plugin:                pgoutput
  restart_lsn:           0/3A2F0000   ← WAL retained FROM here
  confirmed_flush_lsn:   0/3A2F0000   ← Consumer confirmed receipt THROUGH here

Primary MUST retain ALL WAL from restart_lsn forward.
If consumer stalls or disconnects:
  WAL accumulates in pg_wal/ without bound.
  Disk fills → PostgreSQL halts all writes → TOTAL OUTAGE.

Safeguard (PostgreSQL 13+):
  ALTER SYSTEM SET max_slot_wal_keep_size = '20GB';
  → Slot auto-invalidated if lag exceeds limit
  → Consumer must resync from scratch, but primary stays alive

Monitoring:
SELECT slot_name, active,
       pg_size_pretty(pg_wal_lsn_diff(
           pg_current_wal_lsn(), restart_lsn)) AS wal_retained
FROM pg_replication_slots
ORDER BY pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) DESC;
```

#### Logical Replication Consumer (Go)

```go
// Simplified logical replication consumer using pglogrepl
package replication

import (
    "context"
    "fmt"
    "log"

    "github.com/jackc/pgx/v5/pgconn"
    "github.com/jackc/pglogrepl"
)

type ChangeHandler func(op string, relation string,
    old, new map[string]interface{}) error

type Consumer struct {
    conn      *pgconn.PgConn
    slotName  string
    pubName   string
    handlers  map[string]ChangeHandler
    relations map[uint32]*pglogrepl.RelationMessage
}

func (c *Consumer) Run(ctx context.Context, startLSN pglogrepl.LSN) error {
    err := pglogrepl.StartReplication(ctx, c.conn, c.slotName, startLSN,
        pglogrepl.StartReplicationOptions{
            PluginArgs: []string{
                "proto_version '1'",
                fmt.Sprintf("publication_names '%s'", c.pubName),
            },
        })
    if err != nil {
        return fmt.Errorf("start replication: %w", err)
    }

    currentLSN := startLSN

    for {
        msg, err := c.conn.ReceiveMessage(ctx)
        if err != nil {
            return err
        }

        switch msg := msg.(type) {
        case *pglogrepl.XLogData:
            logicalMsg, err := pglogrepl.Parse(msg.WALData)
            if err != nil {
                log.Printf("parse error: %v", err)
                continue
            }

            switch m := logicalMsg.(type) {
            case *pglogrepl.RelationMessage:
                // Cache schema for column decoding
                c.relations[m.RelationID] = m

            case *pglogrepl.InsertMessage:
                rel := c.relations[m.RelationID]
                newRow := decodeColumns(rel, m.Tuple)
                c.dispatch("INSERT", rel.RelationName, nil, newRow)

            case *pglogrepl.UpdateMessage:
                rel := c.relations[m.RelationID]
                var oldRow map[string]interface{}
                if m.OldTuple != nil {
                    oldRow = decodeColumns(rel, m.OldTuple)
                }
                newRow := decodeColumns(rel, m.NewTuple)
                c.dispatch("UPDATE", rel.RelationName, oldRow, newRow)

            case *pglogrepl.DeleteMessage:
                rel := c.relations[m.RelationID]
                var oldRow map[string]interface{}
                if m.OldTuple != nil {
                    oldRow = decodeColumns(rel, m.OldTuple)
                }
                c.dispatch("DELETE", rel.RelationName, oldRow, nil)

            case *pglogrepl.CommitMessage:
                currentLSN = msg.ServerWALEnd
                // Acknowledge LSN to primary (allows slot to advance)
                pglogrepl.SendStandbyStatusUpdate(ctx, c.conn,
                    pglogrepl.StandbyStatusUpdate{
                        WALWritePosition: currentLSN,
                        WALFlushPosition: currentLSN,
                        WALApplyPosition: currentLSN,
                    })
                // Persist currentLSN durably for restart recovery
                persistLSN(currentLSN)
            }
        }
    }
}

func (c *Consumer) dispatch(op, relation string,
    old, new map[string]interface{}) {
    if h, ok := c.handlers[relation]; ok {
        if err := h(op, relation, old, new); err != nil {
            log.Printf("handler error for %s.%s: %v", relation, op, err)
        }
    }
}

func decodeColumns(rel *pglogrepl.RelationMessage,
    tuple *pglogrepl.TupleData) map[string]interface{} {
    row := make(map[string]interface{})
    for i, col := range rel.Columns {
        if i < len(tuple.Columns) {
            tc := tuple.Columns[i]
            switch tc.DataType {
            case 'n':
                row[col.Name] = nil
            case 't':
                row[col.Name] = string(tc.Data)
            }
        }
    }
    return row
}

func persistLSN(lsn pglogrepl.LSN) {
    // Write to application DB: UPDATE replication_state SET lsn = $1
    // Used on restart to resume from last committed position
}
```

---

### 5. MySQL Binlog vs PostgreSQL WAL

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**MySQL** — A popular open-source relational database, main rival of PostgreSQL.

**Binary log (binlog)** — MySQL's file of changes used for replication and recovery. It is separate from **InnoDB's redo log**. *InnoDB* is MySQL's default storage engine; its *redo log* is its crash-recovery log, equivalent to PostgreSQL's WAL. So MySQL keeps two logs, PostgreSQL one.

**Two-phase commit (2PC) / XA** — A protocol for making two separate parties either both commit or both abort: first ask everyone "can you commit?", and only if all say yes, tell them to commit. *XA* is the standard for this. MySQL uses it internally between its two logs.
- *Analogy:* a wedding: both say "I do" in turn; only then are they married.

**Phantom transaction** — A transaction that exists in one log but not the other because the internal commit went wrong, leaving the logs disagreeing.

**binlog_format** — How the binlog records changes. `STATEMENT` stores the SQL text, so a function like `NOW()` (the current time) runs again on the replica and gives a different value, causing *silent divergence* (the copies differ and nobody is told). `ROW` stores the actual changed values (verbose but exact and deterministic = the same result every time). `MIXED` chooses automatically, which the chapter calls risky for *stored procedures* (SQL programs saved inside the database).

**Debezium MySQL configuration (JSON)** — JSON is a text format of `"key": value` pairs inside braces. `connector.class` picks the Debezium connector for MySQL; `database.server.id` is a unique number the connector uses to appear to MySQL as a replica; `database.include.list`/`table.include.list` choose which databases/tables to capture; `schema.history.internal.kafka.topic` and `...bootstrap.servers` say where to store history of table-structure changes in Kafka (`kafka:9092` = host kafka, port 9092). **Kafka** is a system for carrying streams of messages; a *topic* is a named stream.

**Replication coordinates / GTID** — MySQL's original way to say where a replica is: `(binlog_file, position)` such as file mysql-bin.000012, byte 4,512. After failover another server has different file names, so it is fragile. **GTID (Global Transaction ID)**, from MySQL 5.6, labels each transaction `source_uuid:transaction_id` (UUID = a globally unique identifier) so it means the same thing on any server, making failover and re-pointing replicas easy.

</details>

MySQL uses a **binary log (binlog)** separate from InnoDB's redo log. Both must be written at COMMIT, requiring an internal XA-style two-phase commit between the two logs.

```
MySQL Write Path:
  1. Transaction executes (InnoDB redo log — crash recovery)
  2. COMMIT: write binlog + InnoDB redo log (2PC between them)
  3. Flush both to disk
  4. ACK to client

PostgreSQL Write Path:
  1. WAL record written (single log: crash recovery + replication)
  2. COMMIT: flush WAL
  3. ACK to client

MySQL dual-log implications:
  Phantom transactions if 2PC between binlog/InnoDB fails
  binlog_format MUST be ROW for CDC correctness:

  STATEMENT format: replicates SQL text
    UPDATE products SET updated_at = NOW()
    → NOW() differs on primary vs replica → SILENT DIVERGENCE

  ROW format: replicates actual row values
    {id=42, updated_at='2024-01-15 10:30:00.123456'}
    → Correct, deterministic, verbose

  MIXED: heuristic — risky for complex stored procedures
```

**Debezium MySQL configuration:**

```json
{
  "connector.class": "io.debezium.connector.mysql.MySqlConnector",
  "database.server.id": "184054",
  "database.include.list": "product_db",
  "table.include.list": "product_db.products",
  "schema.history.internal.kafka.topic": "schema-changes.product_db",
  "schema.history.internal.kafka.bootstrap.servers": "kafka:9092"
}
```

**Key structural difference:** MySQL uses `(binlog_file, position)` for replication coordinates — fragile across failover. MySQL 5.6+ GTID (Global Transaction ID) solved this: `source_uuid:transaction_id` is portable across topology changes, enabling cleaner failover and replication chain restructuring.

---

### 6. NewSQL: Consensus-Based Multi-Primary Replication

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**NewSQL** — A category of newer databases that keep SQL and ACID transactions but spread data across many computers, like NoSQL systems do.

**Multi-primary** — Many nodes accept writes, each in charge of a different slice of the data.

**CockroachDB** — An open-source distributed SQL database, named for supposedly surviving anything.

**Range** — A slice of the data (default 512 MB) that CockroachDB manages as a unit. Partitioning (dividing data into parts) spreads ranges over many machines.

**Raft group** — The 3 or 5 copies of one range, which use the Raft consensus algorithm to agree on every write. One copy is the **leader**; the others are **followers**. **AppendEntries** is Raft's message by which the leader sends new log entries to followers.

**Majority / quorum** — More than half of the copies (2 of 3). A write is safe once a majority has recorded it.

**RocksDB** — A fast embedded storage library (LSM-based) used by CockroachDB to store data on disk.

**Properties listed** — RPO = 0 because a majority has every acknowledged write. "No single primary" = different nodes lead different ranges. Cross-region consensus costs 30-150 ms extra per write; the same DC only 1-5 ms. The comparison with PostgreSQL sync replication: in PostgreSQL every write funnels through the single primary's WAL sender (one possible bottleneck), while in CockroachDB the load is spread across all ranges.

**Google Spanner** — Google's globally distributed SQL database, also sold as a cloud service. It spreads data over data centres worldwide while keeping strong consistency.

**Clock / wall clock / clock drift** — A computer's clock is an ordinary quartz timer that runs very slightly fast or slow; the *wall clock* is the normal date-and-time. Two computers' clocks slowly drift apart (*clock drift*), possibly by tens of milliseconds. Therefore you cannot reliably tell which of two events on different machines happened first by comparing their timestamps.
- *Analogy:* two wristwatches that disagree by half a minute.

**Causal order** — If event A could have influenced event B (you posted, then someone replied), every observer must see A before B. *Causality* = cause and effect.

**TrueTime** — An interface in Google data centres backed by GPS receivers and atomic clocks. `TT.now()` returns not one time but an *interval* `[t_earliest, t_latest]` guaranteeing the real time is inside it. The width ε (epsilon, the Greek letter used for "a small quantity") is the *uncertainty*, typically about 4 ms (range 1-7 ms). The symbol ∈ means "is a member of". `TT.after(ts)` becomes true only when ts is surely in the past.

**Commit wait (Spanner's commit protocol)** — Spanner acquires **Paxos locks** (locks coordinated by the Paxos consensus algorithm) on every shard involved (a *shard* is one slice of a database held by one group of machines), picks the commit timestamp `ts = TT.now().latest`, then deliberately *waits* about ε until `TT.after(ts)` is true, then applies changes, releases locks and replies. After the wait every later transaction's earliest possible time exceeds ts, so everyone sees this write as being in the past and in the right order.
- *Analogy:* waiting a moment after stamping a form so that nobody anywhere can possibly stamp an earlier time afterwards.

**External consistency** — Spanner's name for linearizability across the whole world: if transaction A finishes before B starts (in real time), then A's timestamp is lower than B's, everywhere. It needs no central coordinator that every transaction must visit.

**Why PostgreSQL cannot replicate TrueTime** — PostgreSQL uses ordinary software clocks (`clock_gettime`, a system call that asks the OS for the time) accurate to about 1 ms with no proven upper bound on error, so ordering commits by clock time can produce wrong causal order. Also its XID counter has meaning only inside one cluster.

**Hybrid Logical Clock (HLC)** — CockroachDB's cheaper substitute: a timestamp = `max(physical clock, highest timestamp seen so far) + logical counter` (a small number added to break ties). It preserves cause-and-effect order without GPS hardware, but cannot prove how far in the past a timestamp is, so CockroachDB uses *uncertainty intervals* and may **restart a transaction** (retry from the beginning) when uncertainty overlaps a conflicting write.

</details>

#### CockroachDB

CockroachDB partitions data into "ranges" (default 512 MB). Each range is a 3- or 5-node Raft group. Every write is synchronously replicated to a majority before acknowledgment.

```
Write to CockroachDB:
  1. Client → range's Raft leader node
  2. Leader appends to Raft log, sends AppendEntries to followers
  3. Majority (2/3) acknowledge log append
  4. Leader commits, applies to RocksDB storage
  5. Leader ACKs client

Properties:
  RPO = 0 (synchronous majority replication by definition)
  No single primary — different nodes lead different ranges
  Cross-region Raft: +30-150ms per write (consensus RTT)
  Same-DC Raft: +1-5ms per write

vs PostgreSQL sync replication:
  Both add RTT overhead to writes
  CockroachDB: distributed across all data, no single bottleneck
  PostgreSQL: all writes go through single primary WAL sender
```

#### Google Spanner: TrueTime and External Consistency

PostgreSQL orders transactions with XIDs — a 32-bit counter that only has meaning within one cluster. Across distributed nodes, there's no shared counter and no shared clock, making distributed MVCC require coordination.

Spanner solves this with **TrueTime**: an API backed by GPS receivers and atomic clocks in every Google data center:

```
TrueTime API:
  TT.now()    → interval [t_earliest, t_latest]
                actual_time ∈ [t_earliest, t_latest]
  Uncertainty ε = t_latest - t_earliest ≈ 1–7 ms (typically 4 ms)

Spanner commit protocol:
  1. Acquire Paxos locks on all participant shards
  2. Choose commit timestamp: ts = TT.now().latest
  3. WAIT until TT.after(ts) is true (wait ε ≈ 4ms)
     Guarantee: any future TT.now().earliest > ts
     → Future transactions observe ts as "in the past"
  4. Apply changes, release locks
  5. ACK to client

Why waiting works:
  After waiting ε, any future transaction's TT.now() lower bound > ts
  → All future readers see this write in the correct causal order
  → External Consistency = linearizability across global replicas
  → No centralized coordinator needed
```

**Why PostgreSQL cannot replicate TrueTime:** PostgreSQL uses software clocks (`clock_gettime`) with ~1ms accuracy and no bounded uncertainty guarantee. Two PostgreSQL nodes' clocks can drift by tens of milliseconds. Ordering commits by wall clock without bounded uncertainty produces incorrect causal ordering. TrueTime's GPS/atomic clock infrastructure is the prerequisite.

CockroachDB approximates TrueTime with **Hybrid Logical Clocks (HLC)**: `max(physical_clock, max_observed_timestamp) + logical_counter`. HLC provides causality without GPS, but cannot prove a timestamp is in the absolute past across nodes — CockroachDB uses uncertainty intervals and restarts transactions when clock uncertainty spans a conflict.

---

### 7. pg_rewind: Safely Rejoining a Failed Primary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Divergence / timeline branch point** — After failover, the old primary may have written changes the new primary never received, while the new primary has made new changes. The two histories have split like a fork in a road; the LSN where they split is the *divergence point* or *branch point*. They are different timelines.

**pg_rewind** — A tool that takes the old primary back to the branch point by finding the pages it changed after that point and copying just those pages from the new primary. Result: seconds to minutes instead of the hours a full base backup takes on a multi-terabyte database.

**Base backup / pg_basebackup** — A complete copy of the whole database's files, used to create a new standby. Slow for big databases.

**pg_control** — A small file at the heart of a cluster recording the latest checkpoint and timeline; pg_rewind reads it from both nodes to find the divergence LSN.

**rsync-like** — Like the tool *rsync*, which synchronises two folders by copying only the parts that differ.

**Timeline history file** — A small text file recording where each timeline branched off.

**wal_log_hints / data checksums** — Settings that make PostgreSQL log extra information (or store checksums on pages) so pg_rewind can tell which pages changed. One of them must be on, and `wal_log_hints` needs a restart to change.

**Network access** — pg_rewind must be able to connect to the new primary over the network.

</details>

After promotion, the old primary's WAL diverges from the new primary's timeline. `pg_rewind` identifies the divergence LSN, then copies only the changed heap blocks from the new primary — without a full base backup.

```
Before pg_rewind:
  Old primary (timeline 1):  WAL_BEFORE_CRASH → DIVERGENT_WRITES
  New primary (timeline 2):  WAL_BEFORE_CRASH → POST_PROMOTION_WRITES

pg_rewind steps:
  1. Read pg_control from both nodes to find divergence LSN
  2. Walk through old primary's WAL backward from divergence
     to find all heap blocks modified after the branch point
  3. Copy those blocks from new primary (rsync-like, only changed blocks)
  4. Copy timeline history file
  5. Old primary configured as standby to new primary

Time: seconds to minutes for small divergence
      (vs hours for full base backup on TB-scale databases)

Requirements:
  wal_log_hints = on   (OR data checksums enabled)
  pg_rewind has network access to new primary
```

---

## Step-by-Step Execution: Full UPDATE Traced Through WAL, MVCC, Replication, and VACUUM

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trace** — To follow one operation through every internal stage, in order, to see what happens at each step.

**Query** — A request sent to a database, written in SQL. `UPDATE products SET price = 200 WHERE id = 42` means "in the table products, set the price to 200 for the row whose id is 42".

**Client / backend process** — The *client* is the program asking (for example a website's code). The *backend process* is the PostgreSQL program instance dedicated to serving that client's connection.

**Parse and plan / IndexScan on products_pkey** — The database reads the SQL (*parse*) and picks a strategy (*plan*). An **IndexScan** means "use an index to jump to the matching row instead of reading the whole table". `products_pkey` is the automatically created index on the table's *primary key* (the column, here `id`, that uniquely identifies each row).

**Buffer pool** — The in-memory cache of 8 KB disk pages. If the needed page isn't there, it is loaded from disk first.

**Tuple fields in the trace** — `t_xmin=100` (created by transaction 100), `t_xmax=0` (not deleted), `price=100`, `ctid=(5,3)` (page 5, slot 3). *(all explained fully in "2. MVCC" above)*

**Row-level lock** — Setting `t_xmax=7291` (the current transaction number) on the old version both marks it as being deleted/replaced and acts as a lock: another transaction trying to update the same row has to wait for 7291 to finish.

**Chain of versions** — The old version's ctid is updated to point at the new version `(5,47)`, so the versions form a chain from oldest to newest. The new version goes on the same page when there is room (page 5, slot 47), else on a new page.

**WAL record to the WAL buffer** — `{HEAP_UPDATE, page=5, old_off=3, new_off=47, ...}` says "a table update on page 5 moved slot 3's row to slot 47". `off` = offset = slot number. The record is first stored in the in-memory WAL buffer.

**COMMIT** — Writes a small COMMIT record to the log, then the WAL writer flushes the segment with fsync. That moment is the **durability point**: from here the change cannot be lost. Then the **CLOG** (commit log) entry for XID 7291 becomes COMMITTED, and the client gets the reply `UPDATE 1` (one row updated).

**WAL sender / WAL receiver** — The primary's WAL sender streams the records from LSN `0/3A4F0200` to `0/3A4F0280` to the standby's WAL receiver.

**Standby replay** — The Startup process reads the same page on the standby, marks the old tuple's `t_xmax`, and inserts the new tuple, so the standby's table page becomes identical.

**Checkpoint / background writer** — Periodically, modified in-memory pages are written to the table files. This lazy flushing keeps write speed from being tied to slow disk bursts.

**Autovacuum step** — When enough dead rows pile up, autovacuum scans page 5 and finds the old tuple: its deleter (7291) is committed, and no running transaction has a snapshot old enough to still need it, so it is *dead*. Its slot is marked reusable and the FSM and Visibility Map are updated, so the next INSERT can reuse the space.

**Steps 1-11 and the arrow symbols** — `→` means "leads to / results in".

</details>

```
Query: UPDATE products SET price = 200 WHERE id = 42

Step 1: Client sends query to a PostgreSQL backend process

Step 2: Backend parses + plans → chooses IndexScan on products_pkey

Step 3: Locate row in buffer pool (load 8KB page from disk if not cached)
        Heap page contains: Tuple(t_xmin=100, t_xmax=0, price=100, ctid=(5,3))

Step 4: Obtain row-level lock: set t_xmax=7291 (current XID) on old tuple
        Old tuple now: (t_xmin=100, t_xmax=7291, price=100, ctid=(5,3))

Step 5: Insert new tuple version on same page (or new page if no space):
        New tuple: (t_xmin=7291, t_xmax=0, price=200, ctid=(5,47))
        Update old tuple's ctid → (5,47) to chain versions

Step 6: Write WAL record to WAL buffer:
        {HEAP_UPDATE, page=5, old_off=3, new_off=47,
         old_t_xmax=7291, new_tuple=..., xid=7291, lsn=0/3A4F0200}

Step 7: COMMIT:
        Write COMMIT record: {xid=7291, lsn=0/3A4F0280}
        WAL writer fsyncs WAL segment → DURABILITY POINT
        CLOG updated: XID 7291 = COMMITTED
        ACK to client: "UPDATE 1"

Step 8: WAL sender streams records (0/3A4F0200 → 0/3A4F0280) to standby's WAL receiver

Step 9: Standby Startup process replays WAL records:
        Reads page 5 from standby heap
        Sets old tuple t_xmax=7291 (marking deletion)
        Inserts new tuple (price=200)
        Standby heap now identical to primary heap for this row

Step 10: Checkpoint (background, periodic):
         Background writer flushes buffer pool page 5 to heap file on disk
         This lazy flush decouples write throughput from disk I/O spikes

Step 11: Autovacuum fires (when dead tuple % exceeds threshold):
         Scans page 5
         Finds old tuple (t_xmin=100, t_xmax=7291):
           XID 7291 committed? YES
           Is any active transaction's snapshot older than XID 7291's commit? NO
           → Dead tuple: mark slot as reusable
         Updates FSM and Visibility Map for page 5
         Next INSERT into products can reuse the freed slot
```

---

## Real-World Example: GitLab's PostgreSQL Architecture

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Real-world example** — A case study from an actual company, to show the ideas working in practice.

**GitLab** — A company and product for storing and collaborating on program source code (like GitHub). GitLab.com is a huge public service, so its database is large and busy.

**Open-source** — Software whose source code is published for anyone to read and use, often free.

**Deployment** — A running installation of a system.

**TB (terabyte)** — About a trillion bytes; "50 TB" is roughly 50,000 gigabytes: far more than a laptop holds.

**QPS (queries per second)** — How many requests the database handles each second. "~100,000 QPS peak" means it handled about 100,000 requests per second at its busiest.

**Engineering blog posts** — Articles companies publish describing how their technology works.

</details>

GitLab operates one of the largest open-source PostgreSQL deployments (~50 TB data, ~100,000 QPS peak). Their architecture is extensively documented in public engineering blog posts.

### Current Architecture

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Database tier** — The group of servers that hold and serve the database, as a layer of a bigger system.

**96-core / 768 GB RAM** — A *core* is one independent processing unit inside a CPU; 96 cores can do 96 things at the same moment. *RAM* is working memory: 768 GB is about 96 times a typical 8 GB laptop.

**NVMe SSD** — Very fast solid-state storage drives (see "NVMe" in the explanation of section 1).

**AWS r6i.32xlarge** — AWS (Amazon Web Services) is Amazon's cloud, where you rent servers. `r6i.32xlarge` is the name of a large "memory-optimised" server type.

**Read replicas** — Standby copies used to answer read-only queries, to share the load. The four listed serve *analytics* (heavy reporting queries), *Geo*, *HA hot standby* (ready for failover and also readable), and *archival* (kept for long-term records).

**HA with Patroni + Consul** — Patroni manages automatic failover; Consul (a store like etcd) with 3 nodes keeps the agreement on who is primary. Three nodes are needed so a majority (2) still works if one fails.

**PgBouncer in transaction mode** — A connection pooler. In *transaction mode* a real database connection is lent to a client only for the length of one transaction and then returned to the pool, so 1,000 server connections can serve many thousands of clients.

**HAProxy** — A *load balancer*: a program that receives incoming connections and forwards each to one of several servers. Chain: application → HAProxy → PgBouncer → PostgreSQL.

**Logical replication use cases** — *GitLab Geo*: copies of the data in other regions so people there read from a nearby server. *Zero-downtime schema migrations*: changing a table's structure (a **schema** is the definition of tables and columns) while the service stays up, by replicating to a new copy. *Analytics ETL*: **ETL** = Extract, Transform, Load, moving data into another system for analysis; **Snowflake** is a cloud data warehouse (a database built for analysis) and **Fivetran** is a service that copies data into it.

**Regional reads / strong consistency** — Users near a Geo site read locally, but every write is sent to the primary region so there is one version of the truth.

**Replication lag target < 60 seconds** — The goal that regional copies are never more than a minute behind.

</details>

```
GitLab.com Database Tier:
  Primary: 96-core, 768 GB RAM, NVMe SSDs (AWS r6i.32xlarge)
  Read replicas: 4 (analytics, Geo, HA hot standby, archival)
  HA: Patroni + Consul (3-node Consul cluster for DCS)
  Connection pooling: PgBouncer (transaction mode, 1,000 server connections)
  Load balancing: HAProxy → PgBouncer → PostgreSQL

Logical replication use cases at GitLab:
  1. GitLab Geo: secondary sites replicate project data for regional reads
  2. Zero-downtime schema migrations (add column with logical replication)
  3. Analytics ETL to Snowflake (via Fivetran logical replication)

GitLab Geo:
  Each Geo secondary is an independent PostgreSQL cluster
  Primary region → logical replication → Geo secondary
  Geo secondaries serve reads for users in that region
  Writes always route to primary region (strong consistency)
  Replication lag target: < 60 seconds for metadata
```

### The 2017 Database Incident

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Incident** — A serious unplanned event, usually an outage or data loss. This one is GitLab's best-known.

**DBA (database administrator)** — The person responsible for running and maintaining databases.

**`rm -rf`** — A Linux command: `rm` = remove files, `-r` = recursively (include everything inside folders), `-f` = force (don't ask). It deletes permanently, with no recycle bin. Run on the wrong folder it destroys the data.

**Production** — The live system real users depend on, as opposed to test systems.

**Replication is not a backup** — Because standbys copy every change instantly, a deletion is copied to them too, within moments. Backups are separate, older snapshots you can return to.
- *Analogy:* photocopies that are updated automatically will faithfully copy the page you accidentally tore up.

**On call** — Being the engineer responsible for answering emergencies out of hours. **UTC** is the world time standard (Coordinated Universal Time), used to avoid timezone confusion.

**Ad-hoc manual backup** — A one-off copy made by hand without being scheduled. Luckily one existed, six hours old, so six hours of data were lost.

**Restore test / runbook / RTO** — A *restore test* proves a backup really works by rebuilding a database from it. A *runbook* is a written step-by-step procedure for handling an incident. **RTO (Recovery Time Objective)** is how long recovery may take.

**WAL archiving / pgBackRest / S3** — *WAL archiving* means copying each completed WAL segment to safe storage. **pgBackRest** is a popular backup tool for PostgreSQL (full, incremental = only changes since last time, and WAL). **S3** is Amazon's cloud file storage ("object storage"; GCS is Google's equivalent).

**PITR (Point-In-Time Recovery)** — Restoring a base backup and then replaying archived WAL up to a chosen moment, e.g. the minute before the accidental deletion.

**Logical error** — A mistake in the *data* (wrong DELETE, dropped table) rather than a hardware fault. Replication cannot protect against it; PITR can.

**The shell snippet (bash)** — Bash is the Linux command-line language; lines starting `#` are comments. `archive_mode = on` turns on WAL archiving. `archive_command = 'pgbackrest --stanza=main archive-push %p'` is the command PostgreSQL runs for each finished segment: `%p` is replaced by the path to the file; `--stanza=main` names the backup configuration "main"; `archive-push` uploads it. `pgbackrest --stanza=main --delta restore` restores only files that differ (`--delta`). `restore_command` fetches an archived segment back (`%f` = its file name); `recovery_target_time = '2024-01-15 14:30:00 UTC'` tells recovery where to stop; `recovery_target_action = 'promote'` makes the server a normal primary when it gets there. `recovery.conf` was the old file for these settings; since PostgreSQL 12 they go in `postgresql.conf`, as the comment notes.

</details>

GitLab's most famous incident: a senior DBA accidentally ran `rm -rf` on the production database directory while trying to fix a replication issue. They discovered:

1. **Replication ≠ backup:** All standbys replicated the deletion immediately
2. **Backups hadn't been working:** Their automated backup system had silently failed for months
3. **Only one person on call:** When the incident occurred at ~00:00 UTC, one engineer was available

**Recovery:** One DBA had taken an ad-hoc manual backup 6 hours prior. They restored from that, losing 6 hours of production data.

**What was implemented afterward:**
- Weekly automated restore tests (restore to a test instance, verify data integrity)
- WAL archiving to S3 with pgBackRest (point-in-time recovery capability)
- Multiple backup strategies at different frequencies (pgBackRest full + incremental + WAL streaming)
- Documented restore runbooks with RTO estimates per scenario

**The architectural lesson:** Replication protects against hardware failure. WAL archiving + PITR protects against logical errors. Both are mandatory. Testing restores is as important as taking backups.

```bash
# WAL archiving with pgBackRest (industry standard)
# postgresql.conf:
archive_mode = on
archive_command = 'pgbackrest --stanza=main archive-push %p'

# PITR recovery example:
# Restore base backup, then replay WAL to target time:
pgbackrest --stanza=main --delta restore
# recovery.conf / postgresql.conf:
restore_command = 'pgbackrest --stanza=main archive-get %f "%p"'
recovery_target_time = '2024-01-15 14:30:00 UTC'
recovery_target_action = 'promote'
```

---

## Failure Scenarios

### Scenario 1: Logical Replication Slot WAL Bloat Disk Exhaustion

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure scenario** — A written story of how something broke in production, used to learn from it.

**SaaS (Software as a Service)** — Software that customers use online by subscription instead of installing it.

**Maintenance / dependency upgrade** — *Maintenance* is planned work on a system. A *dependency* is outside software your software relies on; upgrading it unexpectedly took far longer than planned.

**Debezium connector / Kafka** — Debezium reads the WAL via a replication slot and publishes each change into Kafka. While it was offline nobody read the slot. *(explained fully in "Prerequisites" above)*

**Retained WAL** — With the consumer stopped, the slot made PostgreSQL keep every WAL segment since it stopped reading, adding up to hundreds of gigabytes.

**Partition (disk)** — A section of a physical disk with its own file system. When the `/var/lib/postgresql` partition (500 GB) became 100% full, PostgreSQL could not write and halted writes.

**Root cause list** — No `max_slot_wal_keep_size`, so retention was *unbounded*; alerting only on lag time, not lag in bytes; and a disk alert at 95% fired too late.

**Arithmetic check** — 5.5 MB/s for 36 hours is about 5.5 × 3,600 × 36 ≈ 713,000 MB ≈ 700 GB, not 200 GB; the chapter's figures are not fully consistent, though the lesson is unaffected. *Note:* 200 GB would correspond to roughly 1.5 MB/s.

**SQL fix** — `SELECT pg_drop_replication_slot('debezium_slot');` removes the stuck slot, freeing the WAL (Debezium then takes a fresh snapshot). `ALTER SYSTEM SET max_slot_wal_keep_size = '20GB';` sets the cap; `SELECT pg_reload_conf();` tells PostgreSQL to re-read its settings without restarting. The alert query shows slots whose retained WAL exceeds 10,737,418,240 bytes (10 GiB = 10 × 1,024³; GiB means gibibyte, the exact binary meaning of "GB").

**Prometheus alerting rule (YAML)** — **Prometheus** is a monitoring system that collects numeric metrics over time and raises alerts. In the rule: `alert:` is its name; `expr:` is the condition (here the lag metric is above 10 GiB); `for: 5m` = the condition must hold for 5 minutes before firing, to avoid false alarms; `labels: severity: critical` tags its importance; `annotations: summary:` is the message, where `{{ $labels.slot_name }}` is a template placeholder replaced by the slot's name. *Note:* the metric name `pg_replication_slots_wal_status_lag_bytes` depends on the exporter you use (the program that exposes database numbers to Prometheus); you may need to define your own query for it.

</details>

**Context:** SaaS platform, 2 TB PostgreSQL database using Debezium CDC into Kafka.

**What Happened:**

The Debezium connector went offline for maintenance. An unexpected dependency upgrade extended the maintenance from 4 hours to 36 hours. During those 36 hours:
- Primary generated ~200 GB of WAL at ~5.5 MB/s
- The logical slot retained all 200 GB (consumer must catch up)
- The `/var/lib/postgresql` partition: 500 GB total
- At hour 28: partition hit 100% → PostgreSQL halted all writes
- All write traffic returned errors for 4 hours until space was manually freed

**Root Cause:**
1. No `max_slot_wal_keep_size` configured — unbounded WAL retention
2. No monitoring alert on slot lag bytes (only on slot lag time)
3. Disk usage alert threshold: 95% (too late — disk filled in minutes after 90%)

**Fix:**

```sql
-- Immediate: drop stale slot (Debezium will resync from scratch)
SELECT pg_drop_replication_slot('debezium_slot');

-- Long-term: limit WAL retention per slot
ALTER SYSTEM SET max_slot_wal_keep_size = '20GB';
SELECT pg_reload_conf();

-- Alert at 10 GB (50% of limit):
SELECT slot_name,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS lag
FROM pg_replication_slots
WHERE pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) > 10737418240; -- 10 GB
```

```yaml
# Prometheus alerting rule
- alert: ReplicationSlotWALBloat
  expr: pg_replication_slots_wal_status_lag_bytes > 10737418240
  for: 5m
  labels:
    severity: critical
  annotations:
    summary: "Slot {{ $labels.slot_name }} retaining >10GB WAL — disk exhaustion risk"
```

---

### Scenario 2: XID Wraparound — Invisible Tables at Sentry (2015)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Sentry** — A company whose product records errors from other companies' applications; a very write-heavy workload.

**Multi-tenant** — One system serving many separate customers ("tenants") at once.

**High write load / events table** — A table receiving millions of new rows per day.

**Autovacuum defaults and under-resourced** — Default settings (a 20% dead-row trigger, few workers) on slow HDDs (hard disk drives, mechanical and much slower than SSDs) meant vacuum couldn't keep up.

**Emergency / anti-wraparound autovacuum** — When a table's oldest unfrozen XID gets too old, PostgreSQL forces an urgent vacuum (even if autovacuum is turned off). Here, scanning a 300 GB table with hundreds of millions of dead tuples took 72+ hours, slower than transactions were consuming XIDs.

**Invisible rows** — Past the 2³¹ distance, old rows looked as if created "in the future", so SELECT returned 0 rows and fresh INSERTs vanished immediately. *Note:* modern PostgreSQL adds a safety net: it refuses new write transactions about a million XIDs before the limit, so what you more often see today is a forced shutdown that needs a long single-user vacuum, rather than silently invisible data. Either way, it is a severe outage.

**VACUUM FREEZE** — A forced vacuum that freezes every eligible tuple regardless of age. *(freezing explained in "2. MVCC" above)*

**Prevention SQL** — `autovacuum_vacuum_scale_factor = 0.005` = vacuum at 0.5% dead rows; `autovacuum_vacuum_threshold = 1000`; `autovacuum_freeze_max_age = 200000000` = force freeze at 200 million. In `postgresql.conf` (the main settings file): `autovacuum_max_workers = 6` (more parallel vacuum workers; default 3), `autovacuum_vacuum_cost_delay = 2ms` (the pause vacuum takes after each batch of work, to be gentle on the disks) and `autovacuum_vacuum_cost_limit = 800` (the "work budget" before pausing, default 200: a higher number means a bigger I/O budget, I/O = input/output, reading and writing disk).

**Monitoring query** — `max(age(relfrozenxid))` = the age of the oldest unfrozen XID across all tables. Alert above 1,000,000,000; critical above 1,800,000,000.

</details>

**Company:** Sentry (publicly disclosed in their engineering blog).

**What Happened:**

Sentry operated a multi-tenant PostgreSQL 9.3 database under extremely high write load. The `events` table received millions of inserts per day. Autovacuum was configured with default settings (`autovacuum_vacuum_scale_factor = 0.2`) and was severely under-resourced (one vacuum worker, slow HDD storage).

PostgreSQL's automatic wraparound protection triggered emergency autovacuum on the events table. However, the sequential scan of a 300 GB table with hundreds of millions of dead tuples took 72+ hours. The transaction counter advanced faster than VACUUM could freeze tuples. When the XID crossed the $2^{31}$ boundary past `relfrozenxid`, all rows in the events table became invisible.

SELECT queries returned 0 rows. INSERT created rows that were immediately invisible. Sentry's core functionality — recording errors — stopped working entirely.

**Recovery:** Multi-day process. Emergency VACUUM FREEZE on affected tables (run with dedicated resources, temporarily reducing write load). Partial restoration from backups for the interval that became invisible.

**Prevention:**

```sql
-- Aggressive per-table autovacuum for high-churn tables
ALTER TABLE events SET (
    autovacuum_vacuum_scale_factor = 0.005,  -- Vacuum when 0.5% rows are dead
    autovacuum_vacuum_threshold = 1000,
    autovacuum_freeze_max_age = 200000000    -- Force freeze at 200M transactions
);

-- Increase autovacuum workers (postgresql.conf):
autovacuum_max_workers = 6  -- (default: 3)
autovacuum_vacuum_cost_delay = 2ms  -- (default: 2ms — already low)
autovacuum_vacuum_cost_limit = 800  -- (default: 200 — increase I/O budget)
```

```sql
-- Monitoring: alert when XID age exceeds 1 billion transactions
SELECT max(age(relfrozenxid)) AS max_table_xid_age
FROM pg_class
WHERE relkind = 'r';
-- Alert threshold: > 1,000,000,000
-- Critical threshold: > 1,800,000,000
```

---

## Performance Considerations

### WAL Write Throughput by Configuration

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Performance considerations** — How fast and how efficiently a system runs under load, and what settings change that.

**TPS (transactions per second)** — How many transactions (complete groups of changes) the database can finish every second; a standard speed measure. "100,000+" means a hundred thousand or more.

**synchronous_commit modes in the table** — `off` = reply before the log is flushed (fastest, can lose recent commits on a crash); `local` = flush on the primary only; `on` with a same-data-centre standby = also wait for a nearby standby (+1 ms RTT); `on` with a cross-data-centre standby = wait for a distant standby (+50 ms or more). *(each explained fully in "3. Physical (Streaming) Replication" above)* Notice how each additional wait lowers throughput.

**fsync per transaction vs group commit** — Without grouping, every transaction pays its own fsync, so speed is capped by how many fsyncs the disk can do per second: 50,000 per second on NVMe means at most 50,000 TPS. With group commit, one fsync covers 100 concurrent transactions, so the theoretical ceiling becomes 50,000 × 100 = 5,000,000 TPS, but in reality other limits (CPU, locks, network) bite long before. *Note:* earlier the chapter used 100 µs per fsync (10,000 per second); both figures are rough, since real NVMe flush times vary a lot between devices.

**Baseline** — A reference measurement to compare against.

</details>

```
synchronous_commit mode   Throughput (TPS)    Notes
─────────────────────────────────────────────────────────────────
off                       100,000+            No fsync guarantee
local                     10,000–30,000       Group commit on primary
on (same DC standby)      5,000–15,000        +1ms RTT to standby
on (cross-DC standby)     500–2,000           +50ms+ RTT to standby

Hardware baseline (NVMe, no group commit):
  1 fsync / transaction: 50,000 fsyncs/s NVMe → 50,000 TPS max
  With group commit (100 concurrent transactions):
    1 fsync covers 100 transactions → effective 5,000,000 TPS
    (limited by other factors well before this point)
```

### Checkpoint Tuning

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Checkpoint** — A moment when PostgreSQL forces every modified in-memory page to be written to the table files and writes a marker into the WAL. After a crash, recovery only needs to replay WAL from the last checkpoint. *(first explained in "1. The Write-Ahead Log (WAL)" above)*

**Write amplification** — Writing more bytes to disk than the application really changed. Frequent checkpoints cause it twice: pages are rewritten again and again, and each first change after a checkpoint writes a full 8 KB image (FPI) into the WAL, enlarging the log and the replication traffic.

**I/O (input/output)** — Reading from and writing to disks or networks.

**checkpoint_timeout** — The maximum time between checkpoints (default 5 minutes; the chapter suggests 15).

**max_wal_size** — The amount of WAL that, if produced since the last checkpoint, triggers an extra checkpoint (default 1 GB; suggested 4 GB).

**checkpoint_completion_target = 0.9** — Spread the checkpoint's writing over 90% of the interval so the disk load is smooth instead of a sudden burst. With a 15-minute interval: 15 × 0.9 = 13.5 minutes.

**Crash recovery time** — After a crash the database replays all WAL written since the last checkpoint. With up to 4 GB of WAL replayed at 500 MB/s, that is 4,096 / 500 ≈ 8 seconds. The trade-off: larger checkpoints mean faster normal operation but longer recovery.

**pg_stat_bgwriter query** — `pg_stat_bgwriter` is a system view of checkpoint and background-writer statistics. `checkpoints_timed` counts checkpoints triggered by the timer; `checkpoints_req` counts those requested because WAL filled up; `checkpoint_write_time` and `checkpoint_sync_time` are milliseconds spent writing and syncing, divided by 1000 to give seconds. If `checkpoints_req` is much greater than `checkpoints_timed`, raise `max_wal_size`. *Note:* in PostgreSQL 17 and later these columns moved to the view `pg_stat_checkpointer`.

</details>

```
Problem: Frequent checkpoints → constant I/O → high write amplification
         More FPI (full-page images) → larger WAL → more replication bandwidth

Production tuning:
  checkpoint_timeout = 15min       (default: 5min)
  max_wal_size = 4GB               (default: 1GB)
  checkpoint_completion_target = 0.9

Effect: Fewer, larger checkpoints; writes spread evenly over 13.5 minutes
        Tradeoff: Longer crash recovery time (replay more WAL)
        At 4GB WAL, 500 MB/s replay rate: crash recovery ≈ 8 seconds (acceptable)

Monitoring checkpoint frequency:
SELECT checkpoints_timed, checkpoints_req,
       checkpoint_write_time / 1000 AS write_secs,
       checkpoint_sync_time / 1000 AS sync_secs
FROM pg_stat_bgwriter;
-- checkpoints_req >> checkpoints_timed → increase max_wal_size
```

### Replication Bandwidth Calculation

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Bandwidth calculation** — Estimating how much network capacity replication needs.

**WAL generation rate** — The number of WAL bytes produced per second. 10,000 TPS × 500 bytes per transaction = 5,000,000 bytes/s = 5 MB/s.

**Compression** — Making data smaller by encoding repeated patterns more compactly. With `wal_compression = lz4` giving 40% compression, 5 MB/s becomes 3 MB/s on the wire.

**Bulk COPY** — `COPY` is PostgreSQL's fast command for loading many rows at once. Loading a million rows can emit 200-500 MB/s of WAL in a burst, so the standby temporarily falls behind: expected and normal.

**AZ (Availability Zone)** — A cloud provider's separate data centre (or group of them) inside a region, with independent power and network. *Region* = a geographic area containing several AZs, such as "US East".

**RTT and lag floor** — The round trip time between places sets the minimum lag you can ever have: you cannot beat the speed of light. Examples: same AZ 0.1 ms, same region 2 ms, US to Europe 100 ms.

**Latency** — The time one operation takes from start to finish. Synchronous replication adds the RTT to every commit: 1 ms becomes 101 ms, "100x" slower. That is only acceptable where losing no data is worth that price, such as financial systems.

</details>

```
WAL generation rate:
  10,000 TPS × 500 bytes/transaction = 5 MB/s WAL
  With wal_compression=lz4 (40% compression): 3 MB/s replication bandwidth
  
  Bulk COPY 1M rows: 200–500 MB/s burst WAL
  → Standby lag spikes during bulk loads are expected and normal

Cross-region replication timing:
  Same AZ:     RTT 0.1ms,  lag floor: 1–10ms
  Same region: RTT 2ms,    lag floor: 5–50ms
  US→EU:       RTT 100ms,  lag floor: 150–300ms
  
  Synchronous cross-region adds RTT to EVERY commit.
  For 100ms RTT: commit latency 1ms → 101ms (100x regression).
  Synchronous cross-region is only acceptable for financial systems
  where zero data loss justifies the latency cost.
```

---

## Trade-offs

### Physical vs Logical Replication

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trade-off** — Getting one benefit by accepting a cost somewhere else. The table compares two options along several dimensions.

**Granularity** — How fine-grained the unit of copying is: physical copies the whole cluster; logical can copy single tables and, with row filters (PostgreSQL 15+), selected rows.

**Version compatibility** — Whether the copy may run a different software version. Physical needs the same major version.

**DDL (Data Definition Language)** — SQL commands that change the *structure* (`CREATE TABLE`, `ALTER TABLE`, `DROP TABLE`), as opposed to commands that change the *data*. Physical replication copies DDL automatically because it copies every byte; logical does not, so you must run DDL yourself on both sides.

**Initial sync** — The first full copy needed to start a new replica. Physical uses `pg_basebackup` (hours for terabytes). Logical copies each table with a `COPY` snapshot, and tables can be copied in parallel.

**wal_level** — How much detail PostgreSQL writes in the WAL. `replica` is enough for physical replication; `logical` adds the extra information needed to decode row changes (roughly 10% more WAL).

**WAL bloat risk** — Described earlier: a stalled logical consumer makes WAL pile up. For physical replication the standby usually keeps pace, so the risk is low.

**Use case** — The job a technique is best for: HA and read scaling (physical); migration, CDC and partial replication (logical).

</details>

| Dimension | Physical (Streaming) | Logical |
|---|---|---|
| Granularity | Entire cluster | Per-table, per-row filters (PG15+) |
| Version compatibility | Same major version only | Cross-major-version, cross-engine |
| DDL replication | Automatic | Not supported — must apply manually |
| Initial sync | pg_basebackup (hours for TB) | Per-table COPY snapshot (parallel) |
| WAL overhead | Low (`replica` level) | Higher (`logical` level, +~10%) |
| WAL bloat risk | Low (slot advances quickly) | HIGH (stalled consumer = unbounded WAL) |
| Use case | HA, read scaling | Migration, CDC, partial replication |

### PostgreSQL vs CockroachDB vs Spanner

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Strong consistency** — Every read sees the latest committed write. PostgreSQL has it because there is a single primary; CockroachDB through Raft majorities; Spanner offers the even stronger *external consistency* (explained in "6. NewSQL" above).

**Horizontal scaling** — Handling more load by adding more computers, as opposed to *vertical scaling* (buying one bigger computer). A single PostgreSQL primary can only scale writes vertically.

**Per-range / per-shard leaders** — Each slice of data has its own leader, so writes to different slices go to different machines and the load spreads.

**Sync cross-region write latency** — The extra time to confirm a write copied across regions: RTT 50-150 ms for PostgreSQL; consensus RTT for CockroachDB; Spanner adds the commit wait ε (4-7 ms) plus RTT.

**RPO on primary failure** — Data lost if the primary dies: seconds (async) or zero (sync) for PostgreSQL; zero by design for the others.

**Operational complexity** — How much effort is needed to run it. *Managed* means the cloud vendor runs it for you.

**Open source / enterprise / proprietary** — *Open source* = free code anyone can read. *Enterprise* = a paid edition with extra features. *Proprietary* = owned by one company and not open.

**PostgreSQL wire compatibility** — Whether it "speaks" PostgreSQL's network protocol so existing PostgreSQL tools and drivers work unchanged. CockroachDB speaks it mostly; Spanner offers a partial compatibility layer.

</details>

| Dimension | PostgreSQL + Patroni | CockroachDB | Google Spanner |
|---|---|---|---|
| Consistency | Strong (single primary) | Strong (Raft majority) | External consistency (TrueTime) |
| Multi-primary writes | No | Yes (per-range leaders) | Yes (per-shard leaders) |
| Horizontal write scaling | No (single primary) | Yes | Yes |
| Sync cross-region write latency | +RTT (50–150ms) | +RTT (Raft consensus) | +ε wait (4–7ms) + RTT |
| RPO on primary failure | Seconds (async) / Zero (sync) | Zero by design | Zero by design |
| Operational complexity | Medium (Patroni/etcd) | Medium | Very low (managed) |
| Cost | Open source | Open source / enterprise | High (proprietary managed) |
| PostgreSQL wire compatibility | Full | High | Partial |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production considerations** — Practical advice for running the system for real, where mistakes cost money.

**Object storage (S3/GCS)** — Cloud services for storing huge numbers of files cheaply and durably.

**`archive_command`** — PostgreSQL's setting for how finished WAL segments are shipped to an archive. *(explained fully in "The 2017 Database Incident" above)*

**Logical errors vs hardware failure** — Replication copies mistakes; only an archive plus point-in-time recovery lets you rewind. "Test restore quarterly" means practise a full recovery every three months, because an untested backup is only a hope.

**XID age / P1 incident** — How many transactions old the oldest unfrozen XID is (the closer to 2 billion, the nearer disaster). **P1** is the highest priority level for incidents: drop everything and fix it.

**Maintenance window** — A pre-announced period when engineers do risky or disruptive work, usually at a quiet time.

**VACUUM FREEZE** — A forced vacuum that freezes every eligible old tuple (labels it "older than everything") so the XID counter can safely wrap around; run it in a maintenance window if autovacuum is falling behind. *(explained fully in "Scenario 2" above)*

**max_slot_wal_keep_size** — The cap on WAL retained by a slot. "There is no safe default of unlimited." Alert when lag reaches 50% of the cap, so you have time to react.

**PgBouncer / transaction pooling** — A pooler that lets many application connections share a few database backends. Each PostgreSQL backend is a separate OS process using 10-40 MB of **RSS** (resident set size, the memory a process actually occupies). 1,000 connections × 40 MB = 40 GB wasted; pooling needs only tens of backends. *Multiplex* = carry many conversations over a few channels.

**Autovacuum scale factor** — The fraction of dead rows that triggers vacuum. At 0.2 a 100-million-row table accumulates 20 million dead rows first; high-write tables need 0.01 or less.

**wal_log_hints** — Must be switched on *before* you need `pg_rewind`, and changing it needs a restart. Without it (or data checksums) pg_rewind refuses to run, forcing a full base backup.

**Analytics standby / hot_standby_feedback** — Long queries on an HA standby conflict with WAL replay; a dedicated async standby with `hot_standby_feedback=on` and `max_standby_streaming_delay=300s` (wait up to 300 s before cancelling) should serve analytics.

**Wall-clock vs bytes lag** — Lag in bytes does not tell users how stale their data is; lag in time does. `pg_last_xact_replay_timestamp()` supplies it, and can be used in an **SLA** (Service Level Agreement, a promise about service quality such as "data at most 30 seconds old").

**Logical replication DDL sequencing** — Because DDL is not replicated, order matters. Adding a column: add it to the subscriber first, then to the primary with a `DEFAULT` value (the value given to rows that don't specify one). Dropping a column: drop from the primary first, then the subscriber. Wrong order breaks replication.

**Post-failover procedure** — After automatic promotion, people must still: verify the application is connected; check for **split-brain** (two nodes both believing they are primary and accepting writes, which causes conflicting data); run pg_rewind on the old primary; point WAL archiving at the new primary; update dashboards. **Rehearse** = practise on purpose, before a real emergency.

</details>

1. **WAL archiving to object storage is not optional.** `archive_command` shipping to S3/GCS is the only protection against logical errors (accidental DELETE, DROP TABLE, schema corruption). Configure it from day one. Test restore quarterly.

2. **Monitor XID age as a top-tier health metric.** Alert at 1 billion transactions, treat it as a P1 incident. If autovacuum is failing to keep pace, `VACUUM FREEZE` during a maintenance window. The alternative is a multi-day outage.

3. **Set `max_slot_wal_keep_size` on all logical replication slots.** There is no safe default of "unlimited." Set a value your disk can tolerate (e.g., `20GB`) and alert when lag reaches 50% of that value.

4. **Use PgBouncer in transaction pooling mode.** PostgreSQL backends cost 10–40 MB RSS each. Without pooling, 1,000 application connections = 1,000 backends = 40 GB RAM wasted. PgBouncer multiplexes thousands of application connections onto tens of backend processes.

5. **Tune autovacuum per-table for high-churn workloads.** The global default (`autovacuum_vacuum_scale_factor = 0.2`) means autovacuum runs when 20% of rows are dead. For a 100M-row table, that's 20M dead tuples before VACUUM fires. High-write tables need `scale_factor = 0.01` or lower.

6. **Configure `wal_log_hints = on` before you need `pg_rewind`.** Changing it requires a restart. Without it (or data checksums), `pg_rewind` will refuse to run, forcing a full base backup after failover.

7. **Never route analytics queries to HA standbys.** Long-running analytics queries holding old snapshots conflict with WAL replay (requiring standby query cancellation or replay pause). Use a dedicated async standby for analytics with `hot_standby_feedback=on` and `max_standby_streaming_delay=300s`.

8. **Measure replication lag in wall-clock time, not bytes.** `pg_last_xact_replay_timestamp()` gives the transaction replay time directly usable in SLAs. Byte lag alone doesn't reflect the time dimension of staleness.

9. **Logical replication DDL requires careful sequencing.** Adding a column: add to subscriber FIRST, then add to primary with DEFAULT. Dropping a column: drop from primary FIRST, then from subscriber. Out-of-order DDL breaks replication silently or with cryptic errors.

10. **Plan for and rehearse the post-failover procedure.** Patroni handles promotion automatically, but someone must: verify application connectivity, check for split-brain (old primary must not be accepting writes), run `pg_rewind` on the old primary, verify WAL archiving is now targeting the new primary, and update monitoring/alerting dashboards. Document and rehearse this quarterly.

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mistake** — Something people commonly get wrong when new to the topic.

**Replication as a backup** — Standbys faithfully copy even `DROP TABLE` (delete a whole table), `DELETE FROM orders` (delete every order) and `UPDATE products SET price = 0 WHERE 1=1` (set every price to zero; `1=1` is always true, so the `WHERE` filter selects all rows). Replication gives HA; WAL archiving gives PITR; only both give real **disaster recovery** (the ability to restore service after a catastrophe).

**Stale data** — Data that is out of date, as when you read from a lagging standby. Monitor with `now() - pg_last_xact_replay_timestamp()`; alert at 30 seconds for operational standbys and 5 minutes for analytics standbys.

**Synchronous cross-region** — Setting `synchronous_commit = on` with a standby on another continent adds 100 ms or more to every commit. Test with a realistic workload first.

**Slots without active consumers** — Any slot keeps WAL from `restart_lsn` forever. A slot made "for future use" and ignored for two weeks keeps two weeks of WAL, potentially hundreds of GB. **Active consumer** = a program currently connected and reading.

</details>

1. **Treating replication as a backup.** Standbys replicate all writes — including `DROP TABLE`, `DELETE FROM orders`, and `UPDATE products SET price = 0 WHERE 1=1`. Replication provides HA; WAL archiving provides PITR; only both together provide true disaster recovery.

2. **Not monitoring replication lag.** Routing reads to standbys without monitoring lag means users occasionally see stale data. The engineering team has no visibility into how stale the data is. Monitor `now() - pg_last_xact_replay_timestamp()` and alert at 30 seconds for operational standbys, 5 minutes for analytics standbys.

3. **Setting `synchronous_commit = on` with a cross-region standby.** Adding 100ms+ to every write commit for a US→EU configuration without understanding the performance impact. Test synchronous replication latency with realistic write workloads before enabling in production.

4. **Creating logical replication slots without active consumers.** Every slot retains WAL from `restart_lsn` indefinitely. A slot created "for future use" and left without a consumer for 2 weeks retains 2 weeks of WAL — potentially hundreds of GB. Never create a slot without an immediately active consumer.

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**hot_standby_feedback globally** — Keeps standby queries from being cancelled, but the standby's old snapshots delay vacuum on the primary, causing bloat over days or weeks. Measure `n_dead_tup` (the number of dead tuples in a table) before and after.

**Autofailover** — Automatic failover. Over-reliance means the humans never practise the follow-up steps. *Patroni* promotes; but `pg_rewind`, application reconnection, **WAF** (web application firewall, a filter that blocks malicious web requests) or HAProxy reconfiguration, and **DCS** (the coordination store, e.g. etcd) health must all be checked.

**Checkpoint write amplification in sizing** — A benchmark on an empty database has no checkpoint I/O; a real 500 GB table adds continuous background writing, cutting write throughput by 20-40%. **Benchmark** = a test measuring speed under controlled conditions. **Sizing** = deciding how big the hardware must be.

**Schema migration WAL volume** — `ALTER TABLE ... ADD COLUMN DEFAULT ...` on a "50B-row" table (50 billion rows) rewrote every row in PostgreSQL before version 11, writing the whole table into WAL (potentially terabytes) and swamping standbys. From version 11 a constant default is stored without a rewrite. **Migration** = changing a database's structure or moving it.

</details>

1. **Enabling `hot_standby_feedback = on` globally without measuring primary bloat.** This prevents standby query cancellations but allows the standby's old snapshot to delay VACUUM on the primary. On a primary with high update rates, this can cause significant table bloat over days or weeks. Measure `n_dead_tup` before and after enabling; disable it if bloat accelerates.

2. **Over-relying on autofailover without testing recovery procedures.** Patroni handles the promotion automatically. But `pg_rewind`, application reconnection, WAF/HAProxy reconfiguration, and DCS health must all be verified. Teams that have never practiced a failover during a real incident under pressure make expensive mistakes.

3. **Ignoring checkpoint write amplification in production sizing.** Benchmarking on an empty development database shows optimistic write throughput (no checkpoint I/O competing with writes). Production databases with 500 GB tables have continuous checkpoint I/O that reduces write throughput 20–40% compared to benchmark results.

4. **Not accounting for WAL volume growth during schema migrations.** `ALTER TABLE ... ADD COLUMN DEFAULT ...` on a 50B-row table rewrites every row in PostgreSQL < 11 (writing the entire table as WAL). This can generate terabytes of WAL, overwhelming standby replay capacity. Always test large schema migrations for WAL generation volume before running in production.

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture smell** — A warning sign in a design: not necessarily a bug, but a hint that trouble is coming.

**No WAL archiving** — Standbys but no PITR: any logical mistake can only be repaired from the last manual backup, hours or days old.

**Single synchronous standby** — `synchronous_standby_names = 'standby1'` means that if standby1 goes down the primary blocks *all* writes. `ANY 1 (standby1, standby2)` keeps the guarantee without that single point of failure.

**One standby for HA and analytics** — Heavy analytics with `hot_standby_feedback=on` bloats the primary and slows replay on the very node needed for failover. Use separate standbys.

**Unmonitored slots** — A slot with no lag alert is a "disk exhaustion bomb". The alert threshold must be lower than `max_slot_wal_keep_size`.

**Untuned autovacuum_vacuum_scale_factor** — Default 0.2 suits cold tables; for hot tables (events, audit logs, queues) it lets hundreds of millions of dead tuples accumulate, so vacuum runs for hours and competes with production I/O. An **audit log** is a table recording who did what; a **queue table** holds jobs waiting to be processed.

</details>

- **No WAL archiving configured:** The cluster has physical standbys but no PITR capability. Any logical error (incorrect DELETE, schema accident) requires restoring from the most recent manual backup — potentially hours or days old.
- **Single synchronous standby with no `ANY N (...)` syntax:** `synchronous_standby_names = 'standby1'` means primary blocks ALL writes if standby1 goes down. Use `ANY 1 (standby1, standby2)` to maintain synchronous guarantees without single-standby blocking.
- **Standby for both HA and analytics on same node:** Analytics queries with `hot_standby_feedback=on` cause primary bloat. HA standbys need clean WAL replay without long-running query interference. These must be separate standbys with different configurations.
- **Logical replication slots with no lag monitoring:** Any unmonitored slot is a potential disk exhaustion bomb. Every slot must have a lag alert with a threshold lower than `max_slot_wal_keep_size`.
- **`autovacuum_vacuum_scale_factor` not tuned per table:** The global default (0.2 = 20% dead rows) is appropriate for cold tables with few writes. For high-churn tables (events, audit logs, queues), this allows hundreds of millions of dead tuples to accumulate before VACUUM fires, causing multi-hour VACUUM runs that compete with production I/O.

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Perspective** — How a very senior engineer thinks about the trade-offs and the business behind them.

**RPO/RTO as a business decision** — RPO (how much data can be lost) and **RTO** (how long recovery may take) have costs: synchronous replication gives RPO = 0 but adds write delay and can stall when the sync standby is down; asynchronous gives sub-second RPO with no delay. **OLTP (Online Transaction Processing)** means everyday systems made of many short transactions (shopping, banking). The principal asks "what does losing 5 seconds of transactions cost the business?" and sizes the design accordingly. A **financial ledger** is the exception.

**MVCC cost scales with write volume** — A 10 GB table with 100 million updates a day leaves 100 million dead tuples a day, so vacuum becomes the main I/O consumer. The architectural fix is **time-based partitioning**: split a table into pieces by date, each stored as its own table. `DROP PARTITION` (really `DROP TABLE` on a partition or `ALTER TABLE ... DETACH PARTITION`) throws away a whole old piece instantly, with no dead tuples left to vacuum, whereas `DELETE` would leave dead tuples behind.

**Zero-downtime migration via logical replication** — Steps: (1) replicate old to new, (2) let it fully catch up, (3) switch traffic over in the short window when lag is near zero. This allows major version upgrades, schema redesigns and engine changes (PostgreSQL to CockroachDB). **Cutover** = the moment you switch users to the new system.

**Failure domain** — A set of things that fail together: the same rack (a server cabinet), building, availability zone, region. A standby in the same rack dies with a rack power loss. Pick the topology for the failure you are bound by your SLA to survive, not the theoretical maximum. **Geopolitical** = relating to politics between countries.

</details>

**The RPO/RTO decision is a business decision disguised as a technical one.**  
Synchronous replication achieves RPO=0 at the cost of write latency and availability when the sync standby is down. Asynchronous replication achieves sub-second RPO with no latency impact and full availability. Most OLTP systems can tolerate 1–5 seconds of data loss at 2 AM — the cost savings (lower write latency, simpler topology) justify it. Financial ledger operations where every transaction must be durably replicated are the exception. The principal engineer asks the business: "What is the cost of losing 5 seconds of committed transactions?" and sizes the topology accordingly.

**MVCC cost scales with write volume, not data size — and this changes architecture.**  
A 10 GB table with 100 million updates/day accumulates 100 million dead tuples daily. VACUUM must process them. At some write volume, VACUUM becomes the dominant I/O consumer, competing with production write traffic and causing periodic latency spikes. The solution is architectural: time-based table partitioning with `DROP PARTITION` instead of `DELETE` (dropping a partition discards dead tuples instantly, no VACUUM needed). This is not an optimization — it is the only viable strategy for event/log/audit tables at scale.

**Logical replication is the most powerful zero-downtime migration tool available.**  
Major version upgrades, schema redesigns, engine migrations (PostgreSQL → CockroachDB) — all of these can be performed with near-zero downtime using logical replication. The pattern: (1) set up logical replication from old to new, (2) let it fully catch up, (3) cut traffic over during the brief replication lag window. The skill is in orchestrating the DDL sequence, monitoring lag, and timing the cutover. This is a capability that takes engineers months to develop and is worth investing in before you need it urgently.

**Replication topology is determined by failure domains, not data center count.**  
A standby in the same server rack fails on rack-level power loss. Same building: building-level power. Same AZ: AZ-level failure (rare but real — AWS us-east-1a has had AZ-level failures). Same region: regional failure. Different regions: geopolitical/catastrophic failure. Size the topology to the failure scenario you are SLA-bound to survive. Most SLAs require single-server survivability; few require AZ-level; almost none require regional-level. Build to your actual requirements, not to theoretical maximums.

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review** — A meeting in which engineers examine a design and ask hard questions before it is built.

**Replication topology / synchronous vs asynchronous standby** — The layout of primary and standbys, and which must acknowledge. In question 1, a same-DC standby can be synchronous (cheap RTT) and a cross-region one asynchronous. **RPO per scenario** = the data loss in each failure: primary crash, standby failure, or remote standby failure. **MB/s** = megabytes per second (50 MB/s of WAL).

**XID wraparound / 1.8 billion / 50 TB** — Question 2: what monitoring prevents it and what emergency steps (such as a big vacuum with write traffic reduced) apply when XID age is near the limit on a huge table. **Emergency procedure** = steps to follow when something is going badly wrong.

**Migration PostgreSQL 14 to 16 / maintenance window of 5 minutes read-only** — Question 3: a plan with at most 5 minutes during which users can read but not write. **Failure points** = places where the plan is most likely to go wrong.

**Consistency guarantees under network failure** — Question 4 asks when each system may break its promise, e.g. during a **network partition** (a network failure that splits nodes into groups unable to talk to each other).

**Consumer offline 48 hours / 500 MB/s / 100 GB** — Question 5: 48 h × 3,600 s × 500 MB/s is about 86 TB of WAL, vastly more than the 100 GB cap, so the slot is invalidated; the consumer must do a fresh full resync. **Resync** = re-copy everything from scratch.

**Etcd quorum and cluster size** — Question 6: a *quorum* is the majority needed to decide (2 of 3, 3 of 5). Minimum 3 nodes tolerates one failure. **In-flight writes** = writes sent but not yet confirmed when the failure happens.

**Dead tuple growth / 50 billion rows / 200 million updates** — Question 7: partitioning avoids vacuum entirely by dropping old partitions, instead of tuning vacuum.

**synchronous_commit = off on payments** — Question 8: TPS rises from 8,000 to 40,000 but the last moments of committed payments can be lost on an OS crash; a **payments database** stores money movements, where loss is costly.

**pg_rewind vs pg_basebackup for 2 TB** — Question 9: seconds-to-minutes versus hours.

**Read-your-writes consistency** — A guarantee that after you save something you immediately see your own change when you read. **Eventual consistency** — copies may disagree briefly but will converge. Question 10 asks for a design that provides the first within each region and the second between regions. **APAC** = Asia-Pacific; **EU** = European Union region.

</details>

1. A PostgreSQL primary generates 50 MB/s of WAL. One synchronous standby is in the same DC, one async standby is in a different region. Describe the full replication topology, the RPO for each failure scenario (primary crash, same-DC standby failure, cross-region standby failure), and the write latency impact.

2. Explain what happens to MVCC visibility if XID wraparound occurs and VACUUM has not frozen old tuples. What monitoring prevents this? What is the emergency procedure if XID age exceeds 1.8 billion transactions on a 50 TB table?

3. A team proposes using logical replication to migrate from PostgreSQL 14 to 16 with a maintenance window of no more than 5 minutes of read-only traffic. What is the step-by-step migration procedure? What are the three most likely failure points?

4. Compare the consistency guarantees of PostgreSQL synchronous streaming replication, CockroachDB Raft-based replication, and Google Spanner TrueTime-based replication. Under what network failure scenario does each system potentially violate its consistency guarantees?

5. A logical replication consumer goes offline for 48 hours. The primary generates 500 MB/s of WAL. `max_slot_wal_keep_size = 100GB`. What happens? How does the consumer recover? What data (if any) is lost?

6. Describe the Patroni failover sequence in detail. What role does the etcd quorum play? What is the minimum etcd cluster size for correctness, and why? What happens to in-flight writes during the failover window?

7. A high-churn events table with 50 billion rows receives 200 million updates/day. Autovacuum cannot keep pace — dead tuple count grows faster than VACUUM cleans it. What architectural changes would you make? How does time-based partitioning solve this differently from tuning autovacuum?

8. A DBA proposes `synchronous_commit = off` on a payments database to increase throughput from 8,000 to 40,000 TPS. What scenarios does this risk? What monitoring would detect data loss after an OS crash? Under what conditions would you approve this change?

9. Explain what `pg_rewind` does and when it is used. What configuration must be in place before you need it? How long does it take compared to `pg_basebackup` for a 2 TB database with 30 seconds of divergence?

10. A global application has users in US, EU, and APAC. They require read-your-writes consistency within each region and eventual consistency across regions. Design the PostgreSQL topology (or alternative database selection), replication strategy, and application-layer consistency enforcement.

---

## Visual/Animation Specification

### Animation 1: MVCC Tuple Version Lifecycle

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Animation specification** — A written description of an interactive picture that someone could build to teach an idea: what appears on screen, what the user can click, and what moves.

**Interactive visualization** — A diagram that reacts to the user's clicks and sliders, so you can experiment instead of only reading.

**Heap page with 8 tuple slots** — A simplified 8-box version of the 8 KB page: each box holds one row version. *(explained fully in "2. MVCC" above)*

**Slider "Current Transaction XID"** — A draggable control that changes the pretend transaction number from 100 to 10,000. As you drag it, each box recolours according to whether that transaction would see that row version.

**t_xmin / t_xmax / price** — The created-by, deleted-by and data fields shown in each slot.

**Colour legend** — Green = visible to the current XID; red = created after it, so invisible; gray = already deleted before it, so invisible; yellow = being checked right now.

**"Run UPDATE" / "Run VACUUM" buttons** — The first animates the old version getting its `t_xmax` and a new version being inserted; the second animates dead versions being cleared and their slots freed.

**Page utilisation percentage** — The share of the page's space currently in use; it rises as dead tuples pile up and falls after VACUUM.

</details>

Interactive heap page visualization:
- Shows a single heap page with 8 tuple slots
- Slider at top: "Current Transaction XID" (draggable from 100 to 10,000)
- Each tuple slot shows: `t_xmin`, `t_xmax`, `price` value, and a color:
  - Green = visible to current XID
  - Red = created after current XID (not visible)
  - Gray = deleted before current XID (not visible)
  - Yellow = currently being checked
- "Run UPDATE" button: animates old tuple getting t_xmax set, new tuple inserted
- "Run VACUUM" button: animates gray/dead tuples being cleared, slots marked free
- Dead tuple count and page utilization percentage displayed in real-time

### Animation 2: WAL Streaming and Failover

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Split-screen** — A display divided into panels showing different things side by side.

**Three nodes** — Primary, Standby-1 (synchronous) and Standby-2 (asynchronous). *(sync/async explained fully in "3. Physical (Streaming) Replication" above)*

**WAL records as coloured blocks flowing** — A visual metaphor: each change is a small block travelling along an arrow from the primary to the standbys.

**Lag meter** — A gauge showing how far a standby is behind.

**"Kill Primary" button** — Simulates a crash by making the primary disappear.

**Patroni election / etcd quorum / CAS** — The standbys race to claim the leader key in etcd, and etcd's majority agreement plus compare-and-set means exactly one wins. *(explained fully in "3. Physical (Streaming) Replication" above)*

**pg_promote() and the timeline label 1 to 2** — The winning standby becomes a primary and the timeline counter increases, marking a new branch of history.

**Reconnect** — Standby-2 repoints at the new primary and continues replication.

**RPO counter / RTO clock** — The RPO counter shows how many transactions the async standby never received; the RTO clock shows how many seconds passed until the new primary accepted writes. *(RPO and RTO explained fully in "3. Physical (Streaming) Replication" above, and "Principal Engineer Perspective")*

</details>

Split-screen with three nodes (Primary, Standby-1 Sync, Standby-2 Async):
- WAL records visualized as colored blocks flowing from Primary's WAL buffer
- To Standby-1: block flows and Primary waits for ack before returning to client (synchronous)
- To Standby-2: block flows independently, lag meter shows growing delay
- "Kill Primary" button: Primary disappears
  - Patroni election: etcd quorum animation with CAS acquire on leader key
  - Standby-1 wins: pg_promote() animation, timeline 1→2 label appears
  - Standby-2 reconnects to Standby-1 (new primary)
- RPO counter: shows "X transactions not replicated" for async standby at failure time
- Clock shows RTO: total seconds from failure to new primary accepting writes

---

## Hands-On Tutorial: Streaming Replication + Failover

### Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Hands-on tutorial** — A guided exercise where you type commands and watch the results, to learn by doing.

**Docker** — A tool for running software in *containers*: lightweight, isolated mini-computers inside your own computer, each with its own files and programs. Because everything the software needs is packaged inside, it behaves the same on any machine, which makes it perfect for labs.
- *Analogy:* a shipping container: whatever is inside is sealed and standardised, so it can be put down anywhere.

**Self-contained lab** — An experiment setup that doesn't need anything installed on your computer besides Docker.

**Terminal / shell / command** — A text window where you type instructions (*commands*) to the computer. Lines starting with `#` are comments for you to read, not commands.

**`docker network create pg-demo`** — Creates a private virtual network called `pg-demo` so the containers can find each other by name (for example `pg-primary`).

**`docker run -d --name pg-primary --network pg-demo -e POSTGRES_PASSWORD=secret -p 5432:5432 postgres:16`** — Starts a new container. `-d` = *detached* (runs in the background); `--name` = gives it a name; `--network` = connects it to the network above; `-e POSTGRES_PASSWORD=secret` = sets an *environment variable* (a named setting passed to a program), here the database's admin password; `-p 5432:5432` = *port mapping* (a *port* is a numbered doorway on a computer: "traffic arriving at my computer's port 5432 goes to the container's port 5432"); `postgres:16` = the *image* (a ready-made package of software) for PostgreSQL version 16. The backslash `\` at the end of a line simply means "the command continues on the next line".

**Standby container** — The second `docker run` maps the standby's port 5432 to your computer's 5433 (`-p 5433:5432`) to avoid a clash, and uses `--entrypoint /bin/bash ... -c "sleep infinity"` to override what normally starts, running the shell `bash` (a command interpreter) with `-c` (run this command), which is `sleep infinity` (just wait forever), so that you can set up the data directory by hand before PostgreSQL starts.

</details>

```bash
# Use Docker for a self-contained lab
docker network create pg-demo

# Primary
docker run -d --name pg-primary \
  --network pg-demo \
  -e POSTGRES_PASSWORD=secret \
  -p 5432:5432 \
  postgres:16

# Standby (will be configured via pg_basebackup)
docker run -d --name pg-standby \
  --network pg-demo \
  -e POSTGRES_PASSWORD=secret \
  -p 5433:5432 \
  --entrypoint /bin/bash \
  postgres:16 -c "sleep infinity"
```

### Configure Primary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Primary** — The main database that accepts writes.

**`docker exec -it pg-primary psql -U postgres`** — Runs a command inside a running container. `-i` keeps input open, `-t` gives a terminal; `psql` is PostgreSQL's command-line client and `-U postgres` logs in as the user named postgres (the admin).

**Heredoc `<< 'SQL' ... SQL`** — A shell feature: everything between the markers is fed to the command as if typed in. The quotes around `'SQL'` mean the text is passed exactly as written.

**CREATE USER replicator REPLICATION LOGIN ENCRYPTED PASSWORD '...'** — Creates a database account named replicator that may connect (`LOGIN`), may perform replication (`REPLICATION`) and has a stored, hashed (scrambled one-way) password.

**CREATE TABLE ...** — Defines a new table. `id SERIAL PRIMARY KEY` = an automatically counting whole number that uniquely identifies each row; `value TEXT` = a text column; `created_at TIMESTAMPTZ DEFAULT NOW()` = a date-and-time with time zone, filled in automatically with the current time if not given.

**INSERT INTO ... SELECT ... FROM generate_series(1, 100) i** — Adds many rows at once: `generate_series(1,100)` produces the numbers 1 to 100, `i` is each number, and `'initial_row_' || i` joins ("concatenates") text and number, giving initial_row_1 ... initial_row_100. `--` starts an SQL comment.

**pg_hba.conf** — PostgreSQL's "host-based authentication" file listing who may connect from where. The line `host replication replicator pg-standby/32 trust` means: allow user replicator to make a replication connection from the host pg-standby with no password (`trust` — acceptable only in a throwaway lab). *Note:* `/32` is an IP-address mask (CIDR notation) and normally goes with a numeric address such as `172.18.0.3/32`; PostgreSQL may reject a host name with a mask, so use the standby's actual IP address.

**`echo '...' >> file`** — Appends a line of text to the end of a file. `cat >> file << 'EOF' ... EOF` does the same for many lines. `bash -c "..."` runs the quoted command in a shell inside the container.

**postgresql.conf settings** — `wal_level = replica` (log enough for replication), `max_wal_senders = 3` (how many standbys can stream at once), `wal_keep_size = 64MB` (always keep at least 64 MB of recent WAL so a briefly disconnected standby can catch up), `hot_standby = on` (allow read-only queries on the standby), `wal_log_hints = on` (needed for pg_rewind). *Note:* `SELECT pg_reload_conf();` only reloads settings that can change live; `wal_level`, `max_wal_senders` and `wal_log_hints` need a full restart, though PostgreSQL 16's defaults (`wal_level = replica`, 10 senders) already suffice here.

</details>

```bash
docker exec -it pg-primary psql -U postgres << 'SQL'
-- Create replication user
CREATE USER replicator REPLICATION LOGIN ENCRYPTED PASSWORD 'replsecret';

-- Create test table
CREATE TABLE replication_demo (
    id SERIAL PRIMARY KEY,
    value TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
INSERT INTO replication_demo (value)
SELECT 'initial_row_' || i FROM generate_series(1, 100) i;
SQL

# Enable WAL streaming in pg_hba.conf
docker exec -it pg-primary bash -c \
  "echo 'host replication replicator pg-standby/32 trust' >> /var/lib/postgresql/data/pg_hba.conf"

# Configure WAL settings
docker exec -it pg-primary bash -c "cat >> /var/lib/postgresql/data/postgresql.conf << 'EOF'
wal_level = replica
max_wal_senders = 3
wal_keep_size = 64MB
hot_standby = on
wal_log_hints = on
EOF"

docker exec -it pg-primary psql -U postgres -c "SELECT pg_reload_conf();"
```

### Set Up Standby via pg_basebackup

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Base backup** — A full copy of the primary's data files used to create a standby.

**`rm -rf /var/lib/postgresql/data`** — Deletes the standby container's empty data folder so the backup can fill it. *(rm -rf is explained in "The 2017 Database Incident" above)*

**`PGPASSWORD=replsecret pg_basebackup ...`** — Sets the password for this single command through an environment variable, then runs `pg_basebackup` with: `-h pg-primary` (host to copy from), `-U replicator` (user), `-D /var/lib/postgresql/data` (destination directory), `-P` (show progress), `--wal-method=stream` (also stream WAL while copying so the copy is consistent), and `-R` (write the standby configuration automatically: it creates a file `standby.signal` that makes PostgreSQL start as a standby, and puts `primary_conninfo`, the connection details of the primary, into the settings).

**`chown -R postgres:postgres ...`** — Changes ownership of a folder and everything inside it (`-R` = recursively) to the `postgres` user, since PostgreSQL refuses to run on files owned by someone else.

**`su postgres -c "pg_ctl start -D ..."`** — Runs a command as the `postgres` user (`su` = switch user). `pg_ctl` is PostgreSQL's start/stop tool; `start` launches the server using the data directory `-D`.

</details>

```bash
# Take base backup from primary → standby data directory
docker exec -it pg-standby bash -c "
  rm -rf /var/lib/postgresql/data
  PGPASSWORD=replsecret pg_basebackup \
    -h pg-primary \
    -U replicator \
    -D /var/lib/postgresql/data \
    -P \
    --wal-method=stream \
    -R
  # -R creates standby.signal + primary_conninfo automatically
  chown -R postgres:postgres /var/lib/postgresql/data
"

# Start PostgreSQL on standby
docker exec -it pg-standby su postgres -c "pg_ctl start -D /var/lib/postgresql/data"
```

### Verify Replication

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Verify** — Check that something really works.

**`pg_stat_replication` query** — On the primary: `sent_lsn` is how far WAL has been sent, `replay_lsn` how far it was replayed, and their difference is the lag. `state` should read `streaming`.

**`SELECT COUNT(*) FROM replication_demo;`** — Counts the rows in the table; it should be 100 on the standby.

**`pg_is_in_recovery()`** — Returns `t` (true) if this server is a standby and `f` (false) if it is a primary. "Recovery" is PostgreSQL's word for the mode of continuously replaying WAL.

**`ORDER BY id DESC LIMIT 3`** — Show the three newest rows (sorted by id from highest to lowest).

**Write to primary, observe on standby** — The classic test: insert on the primary and read it on the standby.

</details>

```bash
# Check replication status on primary
docker exec -it pg-primary psql -U postgres -c "
SELECT client_addr, state, sync_state,
       pg_size_pretty(pg_wal_lsn_diff(sent_lsn, replay_lsn)) AS lag
FROM pg_stat_replication;"

# Verify data on standby
docker exec -it pg-standby psql -U postgres -c "
SELECT COUNT(*) FROM replication_demo;
-- Should be 100

SELECT pg_is_in_recovery();  -- Should be 't' (still a standby)

SELECT now() - pg_last_xact_replay_timestamp() AS lag;"

# Write to primary, observe on standby
docker exec -it pg-primary psql -U postgres -c "
INSERT INTO replication_demo (value) VALUES ('new_row_after_setup');"

docker exec -it pg-standby psql -U postgres -c "
SELECT * FROM replication_demo ORDER BY id DESC LIMIT 3;"
# Should show the new row
```

### Simulate Failover

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Simulate** — To imitate a failure on purpose to see how the system reacts.

**`docker stop pg-primary`** — Stops the primary container, imitating a crash.

**`SELECT pg_promote();`** — Turns the standby into a primary.

**Verification queries** — `pg_is_in_recovery()` is now `f`; `SELECT timeline_id FROM pg_control_checkpoint();` shows the timeline, now 2, because promotion starts a new timeline.

**Write to the new primary** — Proves the promoted server accepts writes. The comments `-- Should be 'f'` are expected results written next to the commands.

</details>

```bash
# Stop primary (simulate crash)
docker stop pg-primary

# Promote standby to primary
docker exec -it pg-standby psql -U postgres -c "SELECT pg_promote();"

# Verify promotion
docker exec -it pg-standby psql -U postgres -c "
SELECT pg_is_in_recovery();   -- Should be 'f' (now a primary)
SELECT timeline_id FROM pg_control_checkpoint();  -- Should be 2"

# Write to new primary
docker exec -it pg-standby psql -U postgres -c "
INSERT INTO replication_demo (value) VALUES ('written_on_new_primary');
SELECT COUNT(*) FROM replication_demo;"
```

### Monitor Key Metrics

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Metric** — A number you track over time to judge health (lag, dead tuples, XID age).

**pg_stat_replication** — Per-standby connection, state and `write_lag`, `flush_lag`, `replay_lag`. *(explained fully in "3. Physical (Streaming) Replication" above)*

**pg_stat_user_tables** — A system view with one row per user table. `n_live_tup` and `n_dead_tup` estimate live and dead rows; `last_autovacuum` shows when autovacuum last ran. `round(n_dead_tup::numeric / NULLIF(n_live_tup + n_dead_tup, 0) * 100, 2)` computes the dead-row percentage to two decimals; `NULLIF(x, 0)` turns a zero into NULL (nothing) so the division doesn't fail with "divide by zero".

**XID age / pg_database** — `age(datfrozenxid)` per database for wraparound risk. *(explained fully in "2. MVCC" above)*

**pg_stat_bgwriter** — Checkpoint counts and timings. `round(x / 1000.0, 2)` converts milliseconds to seconds with two decimals. *(explained fully in "Checkpoint Tuning" above)*

**WAL generation rate** — `pg_current_wal_lsn()` is the current WAL position; `pg_wal_lsn_diff(pos, '0/0')` gives bytes since the very beginning; dividing by 1024 twice converts bytes to MB. Run it twice a few seconds apart and subtract to get MB/s.

</details>

```sql
-- Connect to active primary and run:

-- 1. Replication connections and lag
SELECT pid, client_addr, state, sync_state,
       write_lag, flush_lag, replay_lag
FROM pg_stat_replication;

-- 2. Dead tuple accumulation (run repeatedly to watch growth)
SELECT relname, n_dead_tup, n_live_tup,
       round(n_dead_tup::numeric / NULLIF(n_live_tup + n_dead_tup, 0) * 100, 2) AS dead_pct,
       last_autovacuum
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC
LIMIT 5;

-- 3. XID wraparound risk
SELECT datname, age(datfrozenxid) AS xid_age
FROM pg_database
ORDER BY age(datfrozenxid) DESC;

-- 4. Checkpoint statistics
SELECT checkpoints_timed, checkpoints_req,
       round(checkpoint_write_time / 1000.0, 2) AS write_time_s,
       round(checkpoint_sync_time / 1000.0, 2) AS sync_time_s
FROM pg_stat_bgwriter;

-- 5. WAL generation rate
SELECT pg_current_wal_lsn(),
       pg_wal_lsn_diff(pg_current_wal_lsn(), '0/0') / 1024 / 1024 AS total_wal_mb;
```

---

## Exercises

### Conceptual Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Exercise** — A question for you to work through to test your understanding.

**Conceptual** — About ideas and reasoning rather than calculation.

**OS crash vs hardware failure** — Question 1: an OS crash stops the software but leaves everything already on disk intact. With `synchronous_commit = local` each commit is fsynced before reply, so no acknowledged commit is lost (data loss is at most the transactions that had not yet been acknowledged). With `off`, the reply comes before the fsync, so the last fraction of a second of acknowledged commits (the WAL writer's delay, bounded by about three times `wal_writer_delay`, up to roughly 0.6 s by default) may be lost, though the database itself stays consistent.

**Snapshot and concurrent update** — Question 2: transaction A (XID 1000) and B (XID 1001). A's snapshot was taken before B committed, so under snapshot isolation A keeps seeing the old version, explained by the old tuple's `t_xmax = 1001` not being visible-as-committed to A. *Note:* in PostgreSQL's default isolation level, Read Committed, each new statement takes a fresh snapshot and would see B's change; "A keeps seeing the old value" holds for Repeatable Read and Serializable.

**Isolation level** — The setting that controls how much one transaction is shielded from others running at the same time. *Read Committed* (PostgreSQL's default): every statement sees everything committed before that statement began. *Repeatable Read*: the whole transaction sees one frozen snapshot. *Serializable*: strictest, behaves as if transactions ran one at a time.

**XID consumption arithmetic** — Question 3: 5 years × 365 days × 24 h × 3,600 s × 500 transactions/s ≈ 78.8 billion transactions, many times the 4.3-billion capacity of a 32-bit counter, so the counter wraps repeatedly; safe only because vacuum freezing keeps the *XID age* (distance from the oldest unfrozen XID to now) below about 2 billion. (Only transactions that write consume an XID.)

**Dead tuples and autovacuum threshold** — Question 4: 10 million rows × 0.2 = 2 million dead rows are needed to trigger vacuum (plus the small base threshold). At 100,000 updates per second, 2 million dead tuples appear in about 20 seconds; at ~100 bytes each that is 200 MB. **Uniformly** = spread evenly over all rows.

**DDL ordering with logical replication** — Question 5: renaming a column is DDL, which logical replication doesn't copy, so the order of changes on the two sides must keep both sides compatible during the change (for example add the new column on both, copy data, then drop the old one). **Rename** = `ALTER TABLE ... RENAME COLUMN ...`.

</details>

1. **WAL durability:** `synchronous_commit = local` is configured. The OS crashes (not hardware failure — all disk contents survive). What is the maximum data loss? If `synchronous_commit = off`, what changes? Why?

2. **MVCC snapshot:** Transaction A (XID 1000) reads a row. Concurrently, transaction B (XID 1001) updates the same row. B commits before A finishes. What does A see on its next read of that row? What tuple header field values explain this?

3. **XID wraparound math:** A database has been running for 5 years at 500 transactions/second continuously. How many XIDs have been consumed? Is there wraparound risk? What is the XID age?

4. **Dead tuple accumulation:** A table has 10 million rows with `autovacuum_vacuum_scale_factor = 0.2`. Updates occur at 100,000/second uniformly across all rows. How long until autovacuum fires? How many dead tuples accumulate in that time? What is the disk space consumed by dead tuples?

5. **Logical replication DDL order:** You need to rename column `product_name` to `name` on a table with an active logical replication subscription. Logical replication does not replicate DDL. What is the correct sequence of steps on primary and subscriber to perform this rename without breaking replication?

### Architecture Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture exercise** — An open-ended design task with trade-offs, with no single right answer.

**Fintech** — A company in financial technology (digital banking and payments), where data loss is expensive.

**RPO = 0 / RPO ≤ 5 s / RTO ≤ 60 s** — Allowed data loss and recovery time. The symbol ≤ means "less than or equal to". *(RPO and RTO explained fully in "3. Physical (Streaming) Replication" and "Principal Engineer Perspective" above)*

**Read capacity 5x write capacity** — The system must serve five times as many reads as writes, so you need several read replicas.

**Instance type** — The size and kind of cloud server chosen (CPU, memory, disk).

**DCS choice / connection routing** — Which coordination store (etcd, Consul) and how applications find the current primary (HAProxy, PgBouncer, DNS).

**Point of no return** — In a migration, the moment after which you can no longer easily go back to the old system, such as when writes start going to the new database only.

**8 TB database upgrade 13 to 16 in 10 minutes** — Pg_upgrade or a dump would take too long; the logical replication approach keeps both versions in sync until cutover.

**Partition lifecycle** — When to create each day's partition (before it is needed) and when to drop it (after the retention period). **Retention** = how long data is kept.

**500 million rows/day with 50 million UPDATEs/day** — The workload for exercise 3; partitioning by day keeps each piece small, and dropping old days avoids needing VACUUM on the whole table. *(partitioning explained in "Principal Engineer Perspective" above)*

</details>

1. **HA topology design:** Design a PostgreSQL HA topology for a fintech company with requirements: RPO = 0 for single-server failure, RPO ≤ 5 seconds for AZ failure, RTO ≤ 60 seconds for either scenario, read capacity = 5x write capacity. Specify: node count, instance type considerations, replication modes, DCS choice, and connection routing.

2. **Migration planning:** A team must upgrade PostgreSQL from version 13 to 16 with a maintenance window of at most 10 minutes total downtime. The database is 8 TB. Design the migration strategy using logical replication. Detail the exact sequence of steps and identify the point of no return.

3. **VACUUM strategy:** An audit log table grows at 500 million rows/day and receives 50 million UPDATEs/day. The table is partitioned by day. Describe the optimal autovacuum strategy, the partition lifecycle (when to create, when to drop), and how you would avoid ever running VACUUM on this table while keeping dead tuple counts bounded.

### Quantitative Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Quantitative** — Involving numbers and calculation.

**TPS, KB, wal_compression, wal_keep_size** — 12,000 transactions per second, 1.5 KB of WAL each; lz4 compression removes 45%; `wal_keep_size` is the minimum amount of old WAL retained on the primary, here 30 minutes' worth.

**Drain a lag** — To "drain" a backlog is to catch up: you must process faster than new work arrives.

**Checkpoint math** — `checkpoint_timeout = 10min`, `checkpoint_completion_target = 0.9`, `max_wal_size = 2GB`, 30 MB/s of WAL. Which condition (time or WAL size) triggers a checkpoint first, how long does each checkpoint's writing take, and what is crash recovery time? *(all terms explained fully in "Checkpoint Tuning" above)*

</details>

1. **Replication bandwidth:** A PostgreSQL database handles 12,000 TPS. Average WAL per transaction: 1.5 KB. `wal_compression = lz4` achieves 45% compression. Calculate: (a) raw WAL generation rate, (b) compressed replication bandwidth per standby, (c) disk space for `wal_keep_size = 30min`, (d) time to drain a 5 GB lag at normal WAL generation rate.

2. **Checkpoint math:** `checkpoint_timeout = 10min`, `checkpoint_completion_target = 0.9`, `max_wal_size = 2GB`, WAL rate = 30 MB/s. What triggers each checkpoint (timeout or WAL size)? How long does each active checkpoint take? What is crash recovery time?

### Solutions to Quantitative Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Solution** — The worked-out answer to an exercise.

**Exercise 1 calculation** — (a) 12,000 × 1.5 KB = 18,000 KB ≈ 18 MB/s of WAL. (b) After 45% compression: 18 × (1 − 0.45) = 9.9 MB/s per standby. (c) 30 minutes = 1,800 s; 18 MB/s × 1,800 s = 32,400 MB = 32.4 GB. (d) If the standby can replay at 36 MB/s (twice the arrival rate), it gains 36 − 18 = 18 MB/s on the backlog; 5 GB = 5,000 MB; 5,000 / 18 ≈ 278 s ≈ 4.6 minutes. The "×" sign is multiplication and "≈" means "approximately equal".

**Exercise 2 calculation** — 2 GB = 2,048 MB; 2,048 / 30 ≈ 68 s to fill `max_wal_size`. Since 68 s is far less than the 600 s timeout, WAL size triggers each checkpoint (the symbol `<<` means "much smaller than"). Writes are spread over 0.9 × 68 ≈ 61 s. At worst 2 GB of WAL must be replayed after a crash, at about 60 MB/s (the speed of reading the disk in order, *sequentially*): 2,048 / 60 ≈ 34 s. *Note:* PostgreSQL actually triggers checkpoints slightly earlier than `max_wal_size` to leave room for the spread-out writes, so the true interval is somewhat shorter; the estimate is for teaching.

</details>

**Exercise 1:**
- (a) Raw WAL: 12,000 × 1.5 KB = **18 MB/s**
- (b) Compressed: 18 × (1 - 0.45) = **9.9 MB/s** per standby
- (c) `wal_keep_size` for 30 min: 18 MB/s × 1800s = **32.4 GB** (uncompressed WAL files on disk)
- (d) Drain 5 GB lag: WAL is generated at 18 MB/s, standby replays at ~18 MB/s (same rate in steady state). To drain 5 GB lag, standby must replay WAL faster than it arrives. If replay capacity = 36 MB/s (2x generation): drain rate = 36 - 18 = 18 MB/s excess. Time = 5 GB / 18 MB/s ≈ **278 seconds (4.6 minutes)**.

**Exercise 2:**
- WAL accumulation rate: 30 MB/s. Time to reach `max_wal_size = 2 GB`: 2048 MB / 30 MB/s ≈ 68 seconds.
- `checkpoint_timeout = 10min = 600s`. Since 68s << 600s: **WAL size triggers checkpoints** (roughly every 68 seconds).
- Checkpoint duration: `completion_target = 0.9 × 68s ≈ 61 seconds` of spread writes.
- WAL to replay on crash = WAL generated since last checkpoint ≤ 2 GB. At replay rate ≈ 60 MB/s (disk sequential read): **2 GB / 60 MB/s ≈ 34 seconds** crash recovery.

---

## Interview Questions

### Beginner Level

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interview questions** — Typical questions companies ask candidates, listed by seniority to show the expected depth.

**Write-Ahead Log / MVCC / replication lag / VACUUM** — The four central ideas of the chapter. *(each explained fully above: WAL in "1. The Write-Ahead Log", MVCC in "2. MVCC", lag in "3. Physical (Streaming) Replication", and VACUUM in "2. MVCC")*

**Logical vs physical replication slot** — A *slot* is the primary's bookmark for a reader of the WAL. A **physical slot** serves a standby that streams raw WAL (keeps WAL it still needs); a **logical slot** is tied to one database and a decoder plugin and hands out decoded row changes.

**Why VACUUM is needed if rows are already deleted** — A "deleted" row isn't physically erased; it is only marked with `t_xmax`. Its space becomes reusable only after VACUUM confirms no snapshot can still need it.

</details>

1. What is the Write-Ahead Log and why does it exist?
2. What is MVCC and why can readers and writers operate concurrently without blocking?
3. What is replication lag and how do you measure it on a PostgreSQL standby?
4. What does VACUUM do, and why is it necessary if rows are already deleted?
5. What is the difference between a logical and physical replication slot?

### Senior Level

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Senior level** — Questions for engineers with several years' experience, asking for deeper mechanisms.

**Visibility question** — Tuple with `t_xmin=500`, `t_xmax=700`, read by a transaction that started when XID 600 was the latest committed: the creator (500) committed before the snapshot, so the row exists for the reader; the deleter (700) is *after* the snapshot, so as far as the reader is concerned the delete hasn't happened. The tuple is visible. *(rules explained fully in "2. MVCC" above)*

**XID wraparound / WAL bloat / Patroni** — The questions revisit wraparound consequences and monitoring, the slot WAL-bloat problem with `max_slot_wal_keep_size` (and its trade-off: a slow consumer is invalidated and must resync), and Patroni's step-by-step failover. *(all explained fully above)*

**Operational procedures** — Tasks that humans must do: monitoring slots, handling DDL ordering manually, resyncing consumers.

</details>

1. Explain PostgreSQL's tuple header fields `t_xmin` and `t_xmax`. Given a tuple with `t_xmin=500, t_xmax=700`, is it visible to a transaction that started when XID 600 was the latest committed transaction?
2. What is the XID wraparound problem? What is the consequence if VACUUM cannot keep pace? How do you monitor for it?
3. When would you choose logical replication over physical replication? What operational procedures does logical replication require that physical replication does not?
4. Explain the WAL bloat risk of logical replication slots. What configuration prevents disk exhaustion? What are the trade-offs?
5. What does Patroni do during a primary failure, step by step?

### Staff Level

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Staff level** — Questions for engineers who lead designs across teams, expecting end-to-end reasoning and justified trade-offs.

**Trace an UPDATE end to end** — Go through acknowledgement, WAL, heap tuple header changes, physical replication and eventual VACUUM. *(this is walked through in "Step-by-Step Execution" above)*

**Topology with different RPO for different failures** — RPO = 0 for same-DC loss (a synchronous standby there) and RPO = 30 s for cross-DC loss (an asynchronous standby elsewhere).

**Zero-downtime migration of 10 TB** — Logical replication from version 14 to 16 with careful DDL ordering and cutover. *(explained fully in "Principal Engineer Perspective" above)*

**hot_standby_feedback harm** — It delays vacuum on the primary, causing bloat. *(explained fully in "3. Physical (Streaming) Replication" above)*

</details>

1. Trace a PostgreSQL UPDATE from client acknowledgment through WAL, heap, physical replication, and eventual VACUUM. Include the exact tuple header changes at each stage.
2. Design a PostgreSQL HA topology that achieves RPO=0 for same-DC failure and RPO=30s for cross-DC failure. Explain the configuration trade-offs.
3. A team must perform a zero-downtime migration from PostgreSQL 14 to 16. The database is 10 TB. Describe the step-by-step procedure using logical replication, including how to handle the DDL sequencing and traffic cutover.
4. Explain `hot_standby_feedback`. Under what circumstances does enabling it cause harm on the primary? How do you decide whether to enable it?

### Principal Level

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal level** — The top question tier: system-wide judgement and the ability to compare entire approaches.

**Comparing PostgreSQL, CockroachDB and Spanner** — Strong consistency through a single primary versus Raft majorities versus TrueTime; each can fail its guarantee in a different network-failure scenario. *(explained fully in "6. NewSQL" and "PostgreSQL vs CockroachDB vs Spanner" above)*

**TrueTime and commit wait** — Waiting out the clock uncertainty ε so timestamps are globally ordered. PostgreSQL lacks bounded-uncertainty clocks; CockroachDB uses hybrid logical clocks.

**Audit log at 50 billion rows** — Time-based partitioning avoids running VACUUM on the main table.

**CQRS with logical replication and read-your-writes** — The read copy lags up to 1 second, so a user who just updated their profile still sees old data. **CQRS** splits write and read models. Strategies include: route that user's reads to the primary for a short time after a write, carry the write's LSN or a version number with the session and read only from a replica that has reached it, or have the client show its own change optimistically. **Optimistic** = assume it will succeed and show the result immediately. **Synchronous cross-service dependency** = one service having to wait for another to confirm before continuing.

</details>

1. Compare the consistency guarantees of PostgreSQL sync streaming replication, CockroachDB Raft replication, and Google Spanner TrueTime replication. For what failure scenario does each system's guarantee break down?
2. Explain TrueTime and the Spanner commit wait mechanism. Why can't PostgreSQL achieve external consistency without equivalent infrastructure? What does CockroachDB use instead, and how does it differ?
3. An audit log table at 50 billion rows receives 500 million UPDATEs/day. Autovacuum cannot keep pace with dead tuple accumulation; VACUUM runs compete with production I/O and cause periodic latency spikes. Design an architectural solution that eliminates this problem without requiring VACUUM to run on the main table.
4. A CQRS system uses PostgreSQL logical replication to populate read replicas. Read replicas lag by up to 1 second. Users are experiencing read-your-writes violations: they update their profile and immediately see the old data. Design the application-layer strategy to prevent this without adding synchronous cross-service dependencies.

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Summary** — A short recap of the chapter's main points.

**Interlocking mechanisms** — Parts that depend on each other: the WAL as durable truth, MVCC for concurrent readers and writers, and the replication protocol that ships WAL to standbys.

**Physical vs logical** — Physical is fast and transparent but tied to the same major version; logical decodes changes into row events, so it works across versions, engines and per-table, but carries WAL-bloat risk from stalled consumers.

**Hidden cost of MVCC** — Dead tuples build up on write-heavy tables. VACUUM prevents bloat, freezes XIDs against wraparound and keeps the Visibility Map current; so tune autovacuum per table and monitor XID age.

**Single-primary model** — One node accepts all writes: strong consistency and low write latency within a region. CockroachDB and Spanner replicate synchronously with consensus, giving multi-region writes at 30-150 ms per cross-region commit.

**TrueTime** — Clock hardware with bounded uncertainty that lets Spanner order transactions globally without a central coordinator; ordinary PostgreSQL software cannot replicate it. *(all explained fully in the sections above)*

</details>

Database replication is built on three interlocking mechanisms: the Write-Ahead Log as the durable, append-only source of truth; MVCC as the concurrency model that lets readers access consistent historical snapshots without blocking writers; and the replication protocol that ships WAL to standbys for replay.

Physical replication streams raw WAL bytes — fast, transparent, version-specific. Logical replication decodes WAL into row-change events — flexible (cross-version, cross-engine, per-table), with WAL bloat risk from stalled consumers.

MVCC's dead tuple accumulation is the hidden cost of high-write PostgreSQL. VACUUM is not optional maintenance — it is the mechanism preventing table bloat, enabling XID freezing (preventing the XID wraparound catastrophe), and keeping the Visibility Map current. Tuning autovacuum per-table and monitoring XID age are Staff Engineer-level operational responsibilities.

PostgreSQL's single-primary model delivers strong consistency within a region at low write latency. CockroachDB and Spanner trade write latency for synchronous multi-primary replication enabling geographic write distribution — at 30–150ms committed write latency for cross-region operations. TrueTime's GPS/atomic clock infrastructure is what enables Spanner's external consistency without a central coordinator — an architectural capability PostgreSQL cannot replicate in software alone.

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Self-check list** — A checklist to test whether you really understood each major idea.

**WAL durability** — Appending a small sequential WAL record and fsyncing it is much cheaper than fsyncing an 8 KB heap page for each commit, and the heap can be rebuilt from WAL because it is only a performance cache. **Orders of magnitude** = factors of ten: "two orders of magnitude faster" means 100 times faster.

**MVCC visibility rules** — Given `t_xmin`, `t_xmax` and a snapshot you can decide visibility; this allows unlimited concurrent reading without locks at the price of dead tuples.

**XID wraparound** — 32-bit XIDs impose a hard limit near 2.1 billion transactions of distance; breaching it makes tables invisible; freezing by VACUUM prevents it.

**Physical vs logical trade-offs** — Version compatibility, DDL handling, WAL bloat risk and when each is right.

**Patroni failover mechanics** — etcd/Consul quorum; the ~30 s TTL detection window; `pg_promote()`; timeline increment; `pg_rewind` to rejoin.

**TrueTime and external consistency** — GPS-backed uncertainty bounds plus waiting ε after choosing a commit timestamp give linearizability across global replicas. *(all explained fully above)*

</details>

- **WAL durability:** Why appending a small sequential WAL record and fsyncing it is orders of magnitude faster than fsyncing an 8KB heap page, and why the heap file is a performance cache reconstructable from WAL
- **MVCC visibility rules:** Given `t_xmin`, `t_xmax`, and a transaction's snapshot, determine visibility — and why this allows unlimited read concurrency without locks at the cost of dead tuple accumulation
- **XID wraparound:** Why 32-bit XIDs cause a hard limit at 2.1 billion transactions, what happens when it's breached (invisible tables), and why VACUUM freezing is the prevention mechanism
- **Physical vs logical replication trade-offs:** Version compatibility, DDL handling, WAL bloat risk, and the specific scenarios where each is the correct choice
- **Patroni failover mechanics:** The role of etcd/Consul quorum, the ~30-second TTL-based detection window, pg_promote(), timeline increment, and pg_rewind for rejoining
- **TrueTime and external consistency:** How GPS-backed clock uncertainty bounds enable Spanner to achieve linearizability across global replicas by waiting ε milliseconds after commit timestamp selection

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**What to learn next** — A pointer to the following chapter and what it covers. Chapter 31 moves to the *edge* of your system, where user traffic first arrives.

**Edge** — The outer boundary of a system, the first machines that incoming traffic reaches, often spread near users around the world.

**Load balancer** — A device or program that spreads incoming requests across several servers. **L4 vs L7** — "Layers" 4 and 7 of the OSI network model: L4 balances using only network-level information (IP addresses and ports, i.e. TCP connections) and is fast; L7 understands application-level content such as web addresses and headers (HTTP) and can route more cleverly.

**Health checking (active vs passive probes)** — Detecting whether a server is working. *Active*: the balancer sends test requests regularly. *Passive*: it watches real traffic for errors.

**Connection draining** — Letting a server finish its current requests before taking it out of service, so users aren't cut off.

**Reverse proxy** — A server that receives requests on behalf of other servers and forwards them. **Nginx** and **HAProxy** are widely used examples.

**API gateway** — A front door for an application's programming interfaces (APIs: the ways programs call one another), handling login checks, routing and limits. **Kong** and **AWS API Gateway** are examples.

**Service mesh / ingress (Istio Ingress Gateway)** — A service mesh is infrastructure that manages communication between many small services; *Istio* is a well-known one, and its *ingress gateway* is where outside traffic enters it.

**Routing algorithms** — **Round robin**: take servers in turn. **Least connections**: pick the server with the fewest active connections. **Consistent hashing**: use a formula on the request's key so the same key reaches the same server, and adding servers moves little traffic. **EWMA (Exponentially Weighted Moving Average)**: a running average that gives recent measurements more weight, used here to prefer servers answering quickly.

**Global load balancers / Anycast** — Services such as AWS Global Accelerator and Cloudflare steer users to the nearest healthy region. *Anycast* gives many servers the same IP address so the network sends each user to the closest one.

**TLS termination / certificates / mTLS** — TLS is the encryption used by `https`. *Termination* means decrypting at the edge. A *certificate* is a digital identity document proving a server is who it claims. *mTLS (mutual TLS)* makes both sides present certificates, to prove identity inside the mesh.

**Rate limiting / WAF / DDoS** — *Rate limiting* caps how many requests a client may send. *WAF (Web Application Firewall)* blocks malicious requests. *DDoS (Distributed Denial of Service)* is an attack that floods a service with traffic from many machines.

**Cloudflare Railgun / Netflix Zuul2 adaptive concurrency limiter** — Real-world examples: Railgun is a Cloudflare technology that speeds up traffic between its edge and the customer's server; Zuul2 is Netflix's gateway, with a limiter that adjusts how many requests are allowed at once to match the backend's current capacity.

</details>

**Chapter 31 — API Gateways, Load Balancers, and Edge Architecture at Scale**

Having mastered data persistence (storage engines, replication, caching), Chapter 31 moves to the edge of your distributed system: how traffic arrives, how it is routed, and how it is protected. We will examine L4 vs L7 load balancing, health checking semantics (active vs passive probes), connection draining, and the architectural distinction between a reverse proxy (Nginx, HAProxy), an API gateway (Kong, AWS API Gateway), and a service mesh ingress (Istio Ingress Gateway). We will study request routing algorithms — round robin, least connections, consistent hashing, and EWMA (exponentially weighted moving average of response latency for adaptive load balancing). We will analyze how global load balancers (AWS Global Accelerator, Cloudflare, Anycast routing) steer traffic across geographic regions, how TLS termination at the edge affects certificate management and mTLS propagation into the service mesh, and how rate limiting, WAF rules, and DDoS mitigation integrate at the API gateway layer — with production examples from Cloudflare's Railgun architecture and Netflix's Zuul2 adaptive concurrency limiter.
