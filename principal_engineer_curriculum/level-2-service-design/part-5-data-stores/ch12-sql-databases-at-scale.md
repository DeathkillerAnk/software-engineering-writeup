# Chapter 12 — SQL Databases at Scale

## Difficulty

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson of this curriculum (a curriculum is a planned sequence of lessons). This is Chapter 12. It leans on earlier chapters, but the boxes in this chapter re-explain every term you need.

**Difficulty rating** — A label telling you how hard the material is, so you can set your expectations before reading.

**Advanced / Expert** — *Advanced* means the topic goes into fine detail that many working programmers do not fully know. *Expert* is one step harder still: the topic involves subtle edge cases where even experienced engineers make mistakes. Do not be discouraged. Every term is explained from scratch in these boxes, and it is normal to read the tricky parts twice.
- *Analogy:* learning to drive is "beginner". Driving a truck down a mountain road in snow is "advanced". Doing that while towing a trailer at night is "expert".

**→ (arrow)** — Here it means "ranging from ... to ...". "Advanced → Expert" says the chapter starts at the advanced level and climbs up to expert level.

</details>

Advanced → Expert

## Importance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Data** — Facts stored in a form a computer can keep and process: names, prices, dates, account balances, photos.

**Database** — A program whose whole job is to store data safely and let other programs ask for it quickly. It is much more careful than saving a plain file: it protects data from getting lost or scrambled, even if the power fails or many people use it at once.
- *Analogy:* a well-run library with a librarian. You do not wander the shelves yourself; you ask the librarian, who finds, lends and files things correctly.

**Table, row, column** — A common way to organise data in a database. A *table* is a grid, like a spreadsheet tab. Each *row* is one record (one customer, one order). Each *column* is one kind of fact about every record (name, email, price).
- *Example:* a table `accounts` with columns `id` and `balance`. The row `id=1, balance=100` says "account number 1 holds 100 dollars".

**Relational database** — A database that stores data as tables which can be linked to each other (an order row points to the customer row who placed it). "Relational" refers to those links, called relations.

**SQL (Structured Query Language)** — The standard language for talking to relational databases. You write short commands like "give me all orders for customer 5", and the database does the work. A *SQL database* is simply a relational database you talk to with SQL.

**Query** — A single request sent to a database, usually "find me this data" or "change that data".

**PostgreSQL and MySQL** — Two very popular, free, open-source relational database products. Both are used by thousands of companies. PostgreSQL (often shortened to "Postgres") is the main example in this chapter.

**Cassandra, DynamoDB, Redis** — Three well-known databases that are *not* relational. Cassandra and DynamoDB (Amazon's cloud database) are built to spread huge amounts of data over many machines. Redis keeps data in fast memory and is often used as a quick lookup store. They are mentioned to show that even companies using these still keep a relational database for their most important data.

**Server** — A computer, usually in a data centre, whose job is to answer requests from other computers or programs. A database runs on a server.

**Production (production system)** — The real, live version of a service that real customers use, as opposed to a practice copy used for testing. A mistake in production affects real people and real money.

**Workload** — The mix of work a system has to do: how many requests, and of what kind (mostly reading, mostly writing, big reports, tiny lookups).

**Transaction / transactional data** — A *transaction* is a bundle of database steps that must succeed or fail together, such as "take 100 from account A and add 100 to account B". *Transactional data* is the important business data that changes through such bundles: orders, payments, balances.

**Failure mode** — A specific way something can break. Knowing the failure modes of a tool is like knowing the ways a car can break down.

**Scale / "at scale"** — Handling much more than a toy amount: millions of rows, thousands of requests per second, many machines. Many things that work fine for 100 rows break at 100 million.

**Distributed system** — A system made of several computers cooperating over a network to look like one service. They fail in more ways than a single computer, since any machine or any network link can fail independently.

**Concurrent / concurrency** — Many things happening in the same period of time, with their steps interleaved. Here: many users reading and writing the same database at once.

**Isolation level** — A database setting that decides how much one transaction is shielded from the others running at the same time. Stricter shielding is safer but slower. *(Defined in detail later in this chapter.)*

**Data corruption** — Data that has become wrong, inconsistent or unusable (for example, a balance that does not match the payments behind it).

**Index** — An extra lookup structure the database keeps so it can find rows quickly without reading the whole table. Think of the index at the back of a textbook: you jump straight to page 214 instead of reading every page. A *missing index* means a query has to read every row.

**Latency and p99 latency** — *Latency* is how long one request takes. *p99* ("99th percentile") means: sort all request times from fastest to slowest, then look at the time that 99 out of 100 requests beat. p99 is the "slow tail" that your unluckiest 1% of users feel.
- *Example:* if p99 is 40 ms, then 99% of requests finish within 40 ms and 1% take longer.

**ms (millisecond) and spike** — A millisecond is one thousandth of a second. A *spike* is a sudden, sharp rise on a graph, such as latency suddenly jumping from 50 ms to 30 seconds.

**Schema / schema migration** — The *schema* is the blueprint of a database: which tables exist, which columns they have, what types of values they hold. A *schema migration* is a planned change to that blueprint, like adding a column, done on a database that already holds data.

**Lock (table lock)** — A "reserved" sign a transaction puts on data so others cannot change it at the same moment. A *table lock* reserves a whole table. Others must wait their turn.
- *Analogy:* a "toilet occupied" sign: only one person at a time, everyone else queues.

**Outage** — A period when a service is down or unusable for its users.

**Long-running transaction** — A transaction left open for a long time (minutes or hours). It may hold locks the whole time, making others wait.

**Lock cascade** — A chain reaction: one lock makes a request wait, which makes more requests wait behind it, until the whole application is stuck.
- *Analogy:* one stalled car on a single-lane road creates a traffic jam kilometres long.

**Principal Engineer** — A very senior engineer role, expected to guide the technical decisions of a whole organisation. *Perpetually reactive* means "always fixing fires after they start, never preventing them".

**Diagnose** — Work out the real cause of a problem from its symptoms, like a doctor.

**"Must Know"** — A label from this curriculum: this topic is essential and not optional.

</details>

**Must Know** — Relational databases are in every production system. Even companies that use Cassandra, DynamoDB, or Redis for specific workloads almost always have PostgreSQL or MySQL somewhere for transactional data. More importantly: the failure modes of SQL databases at scale are among the most common and most severe in distributed systems. Wrong isolation level → data corruption. Missing index → p99 latency spike. Schema migration with table lock → 2-minute outage. Long-running transaction → lock cascade. A Principal Engineer who cannot diagnose these is perpetually reactive.

## Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prerequisites** — Things you are expected to know before starting. This section lists earlier chapters. You do not need to have read them, because every box in this chapter re-explains the terms you need. Below is the plain-English meaning of the ideas those chapters taught.

**Database / transaction** — A *database* stores data safely for programs. A *transaction* is a bundle of steps that either all happen or none do. *(explained fully in "Importance" above)*

**Storage engine** — The part inside a database that actually decides how data is laid out on disk and how it is read back. It is the "engine room" under the SQL language.

**B-Tree** — A tree-shaped index structure kept sorted so that any value can be found in a handful of steps, even among billions. At each step you pick one branch and skip huge parts of the data.
- *Analogy:* a phone book. You open near the middle, see you are too early in the alphabet, jump forward, and narrow down in a few moves.

**WAL (Write-Ahead Log)** — A diary the database writes to *before* it changes the real data. If the computer crashes halfway through a change, the database re-reads the diary at restart to finish or undo the change.
- *Analogy:* a surgeon writing the plan on a whiteboard first; if interrupted, anyone can see what was in progress.

**MVCC (Multi-Version Concurrency Control)** — A technique where, instead of overwriting data, the database keeps several versions of a row. Each transaction sees the version that was current when it started. Readers therefore do not have to wait for writers.
- *Analogy:* a shared document with version history: you keep reading your version while a colleague saves a new one.

**Buffer pool** — A region of fast memory (RAM) where the database keeps recently used chunks of data so it avoids slow reads from disk.

**Consistency** — Here, the rules about what values different readers are allowed to see at the same time and in what order. *Consensus* is how several computers agree on one answer even if some fail. *Consistency model* is the formal name for a set of such rules. *Isolation levels* are the single-database version of the same idea.

**API Design / idempotency** — An *API* is the set of requests one program accepts from another. *Idempotent* means "doing it twice has the same effect as doing it once". Example: "set balance to 100" is idempotent; "add 10" is not. This matters for transactions because retried requests must not charge a customer twice.

</details>

Chapter 7 — Storage Engines and Database Internals (B-Tree, WAL, MVCC, buffer pool)
Chapter 8 — Consistency, Consensus (isolation levels connect to consistency models)
Chapter 11 — API Design (idempotency connects to transaction design)

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Learning objective** — A concrete statement of what you will be able to do after finishing. Use the list as a checklist.

**Transaction** — A bundle of database steps that all succeed or all fail together (like "move 100 from A to B"). *(explained fully in "Importance" above)*

**ACID** — The four guarantees a good database transaction gives you: *Atomicity* (all or nothing), *Consistency* (the rules of the data are never broken), *Isolation* (simultaneous transactions do not trip over each other) and *Durability* (once confirmed, it survives a crash). The word is just the first letters: A-C-I-D.

**Isolation level** — A setting that chooses how strongly transactions are kept apart. The four standard ones, from weakest to strongest, are *Read Uncommitted*, *Read Committed*, *Repeatable Read* and *Serializable*. Each one forbids more kinds of "weird results" than the one before it.

**Anomaly** — A surprising, wrong-looking result that can happen when several transactions run at once. The six this chapter covers:
- *Dirty read:* you read data another transaction has not yet confirmed, and it may be cancelled afterwards.
- *Non-repeatable read:* you read the same row twice and get different answers.
- *Phantom read:* you run the same search twice and get a different set of rows.
- *Lost update:* two people change the same value and one change silently disappears.
- *Read skew:* you read two related things at slightly different moments and they do not add up.
- *Write skew:* two transactions each check a rule, both see it is safe, and together they break it.
- *Analogy for all of them:* people editing the same shared spreadsheet at the same moment.

**PostgreSQL** — A popular open-source relational database. *(explained fully in "Importance" above)*

**SSI (Serializable Snapshot Isolation)** — The clever method PostgreSQL uses to deliver the strongest isolation level without making everyone wait. It lets transactions run freely on snapshots and cancels one only when it detects a dangerous pattern. *(detailed in section 3 of this chapter)*

**Lock-based serialization** — The older way to get the strongest isolation: lock everything a transaction touches so others must wait. It is safe but slow.

**Zero-downtime schema migration** — Changing a database's blueprint (see "Importance") while the application keeps running with no interruption. Techniques listed:
- *Expand-contract:* first *add* the new thing alongside the old (expand), switch the application over, and only then *remove* the old thing (contract).
- *Online index build:* creating an index without blocking other users.
- *Shadow table:* building a modified copy of a table in the background, then swapping it in.

**Connection pooling** — Keeping a small set of already-open connections to the database and reusing them, because opening a connection is expensive. *(detailed in section 6)*

**Read replica** — A second copy of the database that is kept up to date automatically and used to answer read-only requests, sharing the load.

**Partitioning / horizontal sharding** — Splitting one huge table into smaller pieces. *Sharding* means putting the pieces on different machines.
- *Analogy:* splitting an encyclopedia into volumes, and putting the volumes in different libraries.

**Vertical scaling** — Making one machine bigger (more memory, faster disk). Opposite of *horizontal* scaling, which adds more machines.

**Trade-off** — Getting more of one good thing means giving up some of another. Nothing is free.

**Long-running migration** — A schema or data change that takes minutes or hours to finish because the table is huge.

**Lock-based outage** — An outage caused by a lock that blocks other requests (see "Importance").

**N+1 query problem** — A common performance bug: one query fetches a list of N items, then the program fires N extra queries, one per item, instead of a single combined query. That is N+1 queries in total.
- *Example:* asking the shopkeeper 100 separate times "what does item 1 cost? item 2?..." instead of asking once for the whole price list.

**SQL level** — Working directly with the database's query language rather than a framework hidden on top.

</details>

By the end of this chapter you will be able to:

1. Define the four ACID properties precisely and explain what each guarantees — and what it does NOT guarantee.
2. Explain the four transaction isolation levels (Read Uncommitted, Read Committed, Repeatable Read, Serializable) and the specific anomalies each prevents.
3. Name and describe six read/write anomalies: dirty read, non-repeatable read, phantom read, lost update, read skew, write skew.
4. Explain how PostgreSQL implements Serializable Snapshot Isolation (SSI) and why it is superior to lock-based serialization.
5. Design a zero-downtime schema migration strategy using techniques: expand-contract, online index builds, and shadow tables.
6. Explain the scaling strategies for SQL databases: connection pooling, read replicas, partitioning (horizontal sharding), and vertical scaling — with their specific limits and trade-offs.
7. Describe how to safely run long-running migrations without causing lock-based outages.
8. Apply the N+1 query problem detection and resolution at the SQL level.

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Knight Capital Group** — A US financial trading firm. In 2012, a faulty software release caused its automated trading system to place huge unintended trades, and it lost about $440 million in 45 minutes. It is cited as a famous example of how one bad deployment can wreck a company.

**Deployment** — Putting a new version of software onto the live servers so real users start using it.

**Trading system** — Software that automatically buys and sells financial products such as stocks.

**Incident** — An event where a live service breaks or behaves badly enough that engineers have to respond. *"Not a pure database incident"* means the root cause was not only the database.

**State and load** — *State* is the current contents of the data. *Load* is how much work the system is doing right now. Systems often fail only for one *combination* of the two, which is why they can "work for years" and then fail suddenly.

**Catastrophically** — With extreme, severe damage; the opposite of failing gently.

**Table / row / column / JOIN** — A *table* is a grid of data; a *row* is one record; a *column* is one fact about each record. A *JOIN* is a query that combines rows from two tables by matching a shared value, for example matching each order to the customer who made it. *(table, row, column explained fully in "Importance" above)*

**Foreign key** — A column whose values must match a row in another table. An `orders` table has a `user_id` column pointing to the `users` table; that pointer is a foreign key. The database refuses an order for a user that does not exist.

**Index** — A lookup structure that lets the database find rows without reading the whole table. *(explained fully in "Importance" above)*

**Full table scan** — The database reads every single row of a table to find matches because it has no index to use. Fast for 100 rows, painfully slow for 10 million.
- *Analogy:* finding a name by reading a phone book from page 1 instead of using the alphabetical tabs.

**ms (milliseconds) / 50ms → 30 seconds** — A millisecond is 1/1000 of a second. The text says a query that took 50 ms now takes 30,000 ms as the table grows, which is 600 times slower.

**10 million rows** — Ten followed by six zeros: 10,000,000 records. The size at which the effect of a missing index becomes visible.

**`ALTER TABLE`** — SQL command that changes a table's structure (add a column, remove a column, change a type). *ALTER* means "change"; it is a command, not data.

**`CONCURRENTLY`** — A PostgreSQL keyword placed in certain commands (like building an index) that tells it to work in a gentler way that does not block other users, at the cost of taking longer.

**Table lock / stall** — A lock on a whole table makes every other request wait. *Stall* means the application stops responding while it waits. The text says one migration stalled the entire app for 8 minutes.

**Reads a balance, then updates it** — A very common pattern: look at a number, calculate a new number, write it back. If two programs do it at the same moment, both may read the same old value. *Balance* is the amount of money in an account.

**Concurrent transactions** — Transactions running at the same time.

**Isolation** — Keeping simultaneous transactions from interfering. Without it, two transactions can both see "zero" and both proceed. *(isolation levels explained fully in "Learning Objectives" above)*

**Double-spending** — The same money (or stock, or ticket) being used twice because two requests both believed it was still available.

**Connection** — An open communication channel between an application and the database. Opening one takes time and memory on the server.

**Connection pool** — A set of connections that are reused instead of opened and closed every time. *(explained fully in "Learning Objectives" above)*

**`max_connections`** — A PostgreSQL setting: the maximum number of connections the database will accept at once.

**Traffic spike** — A sudden surge in the number of users or requests.

**"Too many connections"** — The error the database returns when the limit above is reached and a new connection is refused.

**Production** — The live system used by real customers. *(explained fully in "Importance" above)*

**Preventable** — Able to be stopped before it happens, thanks to knowing the pattern.

</details>

In 2012, the Knight Capital Group lost $440 million in 45 minutes due to a software deployment error that affected their trading system. While not a pure database incident, the pattern is familiar: a system that works correctly for years, fails catastrophically under a specific combination of state and load.

Database incidents are less dramatic but equally costly:
- A missing index on a foreign key causes a full table scan on every JOIN — 50ms query becomes 30 seconds as the table grows past 10 million rows.
- A migration that runs `ALTER TABLE` without `CONCURRENTLY` acquires a table lock — entire application stalls for the 8 minutes the migration runs.
- A transaction that reads a balance and then updates it without proper isolation allows two concurrent transactions to both see a zero balance, resulting in double-spending.
- A connection pool misconfiguration causes `max_connections` to be reached during a traffic spike — all new connections fail with "too many connections."

These are not theoretical. They happen monthly in production systems. This chapter makes them preventable.

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mental model** — A simple picture in your head of how something works, good enough to predict its behaviour. This one-paragraph summary is the idea of the whole chapter.

**Transaction** — A bundle of steps that succeed or fail together. *(explained fully in "Importance" above)*

**Commit / rollback** — *Commit* means "make my changes permanent and visible to everyone". *Rollback* means "cancel my changes as if I never did them".
- *Analogy:* commit is pressing "Send" on an email; rollback is closing the draft without sending.

**ACID** — Atomicity, Consistency, Isolation, Durability. Spelled out here:
- *Atomicity (all or nothing):* a transaction cannot be half-done. The word comes from "atom", something indivisible.
- *Consistency (invariants preserved):* an *invariant* is a rule that must always be true (a balance never below zero, every order belongs to a real customer). A transaction must leave the data obeying every rule.
- *Isolation (concurrent transactions do not interfere):* simultaneous transactions behave as though they were not simultaneous.
- *Durability (committed data survives crashes):* once the database says "done", the data is safe even if the machine loses power a moment later.

**Crash** — A sudden failure such as power loss or a software bug that stops the machine or program mid-task.

**Spectrum (not a binary)** — A *binary* has two options (on/off). A *spectrum* has many positions in between. Isolation is a dial with several settings, not a switch.

**Serializable** — The strongest isolation level: the result is guaranteed to equal some one-at-a-time ("serial") ordering of the transactions. *Anomalies* (surprising results, defined in "Learning Objectives") cannot occur.

**Read Committed** — A weaker, very common level: you only ever see data that has been committed, but data can change between your two reads.

**Performance / throughput** — *Performance* is how fast and efficient the system is. *Throughput* is how many operations it completes per second. Stronger isolation usually lowers throughput because transactions wait for each other or get cancelled and retried.

**Application logic** — The code of your own program, as opposed to the database. The point of the model: when the database allows an anomaly, *your code* must be written so it still gives the right answer.

**Principal Engineer** — A senior engineer who sets technical direction. *(explained fully in "Importance" above)*

</details>

> **A SQL database gives you ACID transactions: Atomicity (all or nothing), Consistency (invariants preserved), Isolation (concurrent transactions don't interfere), Durability (committed data survives crashes). The trick is that "Isolation" is a spectrum — not a binary. Full isolation (Serializable) prevents all anomalies but costs performance. Weaker isolation (Read Committed) allows certain anomalies in exchange for higher throughput. Most production databases run at Read Committed — which means you must design your application to handle the anomalies it permits. The Principal Engineer's job is to know exactly which anomalies your isolation level allows and design the application logic to be correct despite them.**

---

## Intuition

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Intuition** — A gut-level, everyday-life picture of an idea before the technical details.

**Concurrent transactions** — Several transactions in progress at the same time. *(explained fully in "Importance" above)*

**Ledger** — The master book where a company's money entries (accounts and balances) are recorded. In the analogy, the ledger is the database and each accountant is a transaction.

**Account / balance / "balance > $1000"** — An *account* is a record that holds money; its *balance* is the current amount. "balance > $1000" is a filter: only the accounts holding more than one thousand dollars.

**Private copy and pasting over the master** — The "no isolation" picture: each person edits a personal copy then overwrites the shared original. If two did that on the same account, the later paste destroys the earlier work. This is the *lost update* problem.

**Read Committed** — Each reader sees only finalised ("committed") entries, never someone's unfinished scribbles. But the numbers can still change between two readings. *("Pencil scratches" = unconfirmed changes; "final entries" = committed ones.)* *(explained fully in "Mental Model" above)*

**Committed / uncommitted** — A change is *committed* once its transaction has confirmed it; before that it is *uncommitted* and might still be cancelled.

**Repeatable Read** — A stronger level: once you have read a value, it appears "frozen" for you for your whole transaction, no matter what others commit. It is like photographing the ledger at the start and working from the photo. This "photo" idea is called a *snapshot*.

**Phantoms** — New rows that suddenly "appear like ghosts" between two identical searches because another transaction added them. Example: you count accounts with balance over $1000 and get 7; another accountant adds an eighth; your second count says 8.

**Serializable** — The strongest level: the system guarantees the outcome is the same as if the accountants took turns, one at a time. They may be forced to wait for each other, and that waiting is the price. *(explained fully in "Mental Model" above)*

**Sequentially** — One after another in order, never overlapping.

</details>

Think of concurrent database transactions as multiple accountants working on the same company's books simultaneously.

**No isolation (chaos):** Each accountant works with their own private copy of the ledger, makes changes, and pastes them over the master ledger whenever they finish. If two accountants both look at the same account and make changes, the second one's paste overwrites the first. Money appears or disappears.

**Read Committed (the most common reality):** Each accountant only reads final, committed entries — they can't see another's pencil scratches. But if accountant A reads an account twice during their session, accountant B might have committed a change in between. A's two reads return different values.

**Repeatable Read (stronger):** Once A reads an account, the value is "frozen" for A's entire session — no matter what B commits. But A might count the number of accounts matching "balance > $1000" twice, and new accounts might have been added in between (phantoms).

**Serializable (strongest):** The system guarantees the result is exactly as if all accountants worked sequentially, one at a time. No anomalies, but they must sometimes wait for each other.

---

## Visual Explanation

### Isolation Levels and Anomalies Matrix

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Matrix** — A grid with rows and columns used to show how two lists relate. Here: rows are isolation levels, columns are anomalies, and each cell says whether that anomaly can occur at that level.

**Transaction** — A bundle of steps that succeed or fail together. *(explained fully in "Importance" above)*

**Isolation level** — A setting controlling how shielded a transaction is from other transactions running at the same moment. *(explained fully in "Learning Objectives" above)*

**Anomaly** — A surprising, wrong-looking result caused by concurrent transactions. *(explained fully in "Learning Objectives" above)* The six columns of the matrix, in more detail:
- **Dirty read** — Reading data another transaction wrote but has not yet committed. It is "dirty" because it may be cancelled and never become real. *Example:* you see a payment of $500 that is later rolled back.
- **Non-repeatable read (Non-Rep Read)** — Reading the same row twice in one transaction and seeing two different values because someone committed a change between your reads.
- **Phantom read** — Running the same search twice and getting different *sets of rows* because someone added or removed matching rows between. (The row itself did not change; rows appeared or disappeared.)
- **Lost update** — Two transactions read the same value, both compute a new value from it, and both write back. The second write overwrites the first, so one update is lost.
- **Read skew** — Reading two related values at slightly different moments so that, together, they do not make sense.
- **Write skew** — Two transactions each read overlapping data, see that a rule is still satisfied, then write to *different* rows; together their writes break the rule.

**Read Uncommitted / Read Committed / Repeatable Read / Serializable** — The four standard isolation levels, weakest to strongest. Read Uncommitted allows even dirty reads; Read Committed forbids dirty reads; Repeatable Read also forbids non-repeatable reads; Serializable forbids everything. *(Read Committed, Repeatable Read, Serializable explained fully in "Intuition" above.)*

**✓ and ✗ symbols; asterisk (`*`)** — In this particular grid, ✓ means "this problem CAN occur" (bad), ✗ means "this problem is PREVENTED" (good). A `*` points to the footnote: the result "varies by implementation", i.e. different database products behave differently at this level. The box-drawing lines (┌ ─ │) are only a text-art frame for the table.

**Default** — The setting used when you do not choose one.

**PostgreSQL / MySQL InnoDB** — *PostgreSQL* and *MySQL* are popular relational databases. *InnoDB* is the default storage engine (the internal data-storage component) of MySQL. *(PostgreSQL and MySQL explained fully in "Importance" above)*

**SSI (Serializable Snapshot Isolation)** — PostgreSQL's method for implementing its Serializable level. *(explained fully in "Learning Objectives" above)*

**Gap locks** — Locks MySQL places not on existing rows but on the *empty gaps* between them, so that nobody can insert a new row into that range. This is MySQL's way of preventing phantoms.
- *Analogy:* roping off the empty seats between two people so nobody can sit there while you count the audience.

*Note:* The text later says PostgreSQL's Repeatable Read "does NOT prevent phantom reads for INSERT". In reality PostgreSQL's Repeatable Read uses a snapshot, so within one transaction repeated searches do *not* see newly inserted rows; the hands-on tutorial at the end of this chapter shows this correctly. The matrix's `✓*` is more accurate for the SQL standard than for PostgreSQL specifically.

</details>

```
                          ┌──────────────────────────────────────────────────────┐
                          │                    ANOMALY                           │
  Isolation Level         │ Dirty  Non-Rep  Phantom  Lost   Read   Write         │
                          │ Read   Read     Read     Update Skew   Skew          │
  ──────────────────────┼─────────────────────────────────────────────────────┤
  Read Uncommitted      │  ✓      ✓        ✓        ✓      ✓      ✓            │
  Read Committed        │  ✗      ✓        ✓        ✓      ✓      ✓            │
  Repeatable Read       │  ✗      ✗        ✓*       ✗      ✗      ✓            │
  Serializable          │  ✗      ✗        ✗        ✗      ✗      ✗            │
  ──────────────────────┴─────────────────────────────────────────────────────┘

  ✓ = CAN OCCUR  ✗ = PREVENTED  * = varies by implementation

  PostgreSQL default: READ COMMITTED
  PostgreSQL with SERIALIZABLE: SSI (Serializable Snapshot Isolation)
  MySQL InnoDB default: REPEATABLE READ (with gap locks for phantoms)
```

### Transaction Timeline Visualization

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Timeline** — A diagram of events in the order they happen, time flowing downward.

**T1, T2** — Short names for "Transaction 1" and "Transaction 2": two programs talking to the database at the same time. *(Transaction explained fully in "Importance" above)*

**SQL statement keywords used in the diagram** — Each line is a small instruction in the SQL language:
- **`BEGIN`** — start a transaction.
- **`SELECT balance FROM accounts WHERE id=1`** — *read*: "from the table `accounts`, pick the column `balance` for the row whose `id` equals 1". `SELECT` chooses columns, `FROM` names the table, `WHERE` filters rows.
- **`UPDATE accounts SET balance=200 WHERE id=1`** — *change*: set the `balance` column to 200 for the row with `id` 1.
- **`COMMIT`** — confirm the transaction; its changes become permanent and visible.
- **`SELECT COUNT(*) ...`** *(used later)* — count rows instead of listing them. `COUNT(*)` means "how many rows match".
- **`;`** — marks the end of a statement. **`→ 100`** shows the result the read returned.

**Balance / account / id** — *Account* = a record of money; *balance* = amount; *id* = a unique number identifying a row.

**Non-repeatable read** — Reading the same row twice in one transaction and getting different values. In the timeline T1 reads 100, T2 commits 200, T1 reads again and sees 200. T1's first decision was based on a value that is no longer true. *(explained fully in "Isolation Levels and Anomalies Matrix" above)*

**Prevented by Repeatable Read and above** — A stronger isolation level would have shown T1 the same value, 100, both times.

**Write skew** — Two transactions read overlapping information, each decides it is safe to act, and each writes to a different row — together breaking a rule. *(explained fully in "Isolation Levels and Anomalies Matrix" above)*

**Constraint** — A rule the data must always follow. Here: "at least one doctor must be on call at all times".

**On-call** — Being the person responsible for responding right now. The doctor example: Alice and Bob are both on call (count = 2). Each checks "someone else is still on call, so I can leave", and each leaves. Nobody is left.

**`{Alice, Bob}`** — Curly braces here denote a *set*: an unordered group of distinct items.

**`on_call=false`** — A column named `on_call` is set to `false`, meaning "no longer on call". `true`/`false` are *boolean* values: yes/no.

**No conflict detected** — Databases normally spot trouble when two transactions write the *same* row. Here they wrote *different* rows, so the usual check sees nothing wrong, even though the combined effect is wrong. That is why the problem is subtle.

**Serializable only** — Only the strongest level prevents write skew. *(Serializable explained fully in "Mental Model" above)*

</details>

```
Read Committed anomaly — Non-Repeatable Read:

T1: BEGIN                                   T2: BEGIN
T1: SELECT balance FROM accounts WHERE id=1 → 100
                                            T2: UPDATE accounts SET balance=200 WHERE id=1
                                            T2: COMMIT
T1: SELECT balance FROM accounts WHERE id=1 → 200 (DIFFERENT VALUE!)
T1: Decision based on first read (100) is now wrong
T1: COMMIT

This is a NON-REPEATABLE READ: T1 reads the same row twice, gets different values.
Prevented by: Repeatable Read and above.

Write Skew anomaly (allowed even at Repeatable Read):

Constraint: At least one doctor must be on-call at all times.
T1 reads: doctors_on_call = {Alice, Bob} → count=2 → Alice can go off-call
T2 reads: doctors_on_call = {Alice, Bob} → count=2 → Bob can go off-call

T1: UPDATE schedules SET on_call=false WHERE doctor='Alice'; COMMIT
T2: UPDATE schedules SET on_call=false WHERE doctor='Bob';  COMMIT

Result: No doctors on call. Constraint violated.
Neither T1 nor T2 wrote to data the other READ — so no conflict detected.
Prevented by: Serializable only.
```

---

## Core Concepts

### 1. ACID — Precisely Defined

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**ACID** — Four properties of a trustworthy database transaction: Atomicity, Consistency, Isolation, Durability. *(each letter explained fully in "Mental Model" above)* This section defines each precisely.

**Operation** — One single step (a read, a write, a delete) inside a transaction.

**Rolled back / rollback** — A cancelled transaction: all its changes are undone. *(explained fully in "Mental Model" above)*

**Partial state** — Data that is "halfway through" a change, e.g. money removed from A but not yet added to B. Atomicity guarantees nobody ever sees this.

**Bank transfer example** — "Debit A, credit B". *Debit* means take money out of an account; *credit* means put money in. Without atomicity a crash between the two steps makes $100 vanish.

**WAL (Write-Ahead Log)** — The database's diary: before changing real data it writes what it is about to do into a log file. After a crash it reads the log: steps belonging to a transaction that never committed are undone, so the money is restored. *(WAL first explained in "Prerequisites" above)*

**Recovery** — What the database does after restarting following a crash: replay the log to get back to a correct state.

**Consistency / invariant** — After every transaction the data must still obey every rule. An *invariant* is such a rule ("balance >= 0").

**Declared invariants: foreign keys, check constraints, unique constraints** — Rules you tell the database to enforce itself:
- *Foreign key:* a value must point to a real row in another table. *(explained fully in "Why This Matters" above)*
- *Check constraint:* any condition on a row, e.g. `balance >= 0`.
- *Unique constraint:* no two rows may share the same value in a column (such as an email address).
- *Application-level invariants:* rules only your code knows about, enforced by your code rather than the database.

**`>=` and `-100 → CONSTRAINT VIOLATION`** — `>=` means "greater than or equal to". The example subtracts 200 from a balance of 100, which gives -100, breaking the rule; the database refuses and rolls the transaction back.

**Trigger** — A small program stored inside the database that runs automatically when data changes. It can enforce extra rules.

**Isolation** — Concurrent transactions behave as if they ran one at a time; intermediate states are hidden. The *degree* depends on the isolation level (see Section 2). *(Isolation levels explained fully in "Learning Objectives" above)*

**Durability** — Once a commit is confirmed, the data survives crashes. It works by making sure the log reaches the disk *before* telling the user "done".

**Disk vs memory** — *Memory* (RAM) is fast but forgets everything when power is lost. A *disk* (hard drive or SSD) is slower but keeps data permanently. Durability means the data has reached the disk.

**`fsync`** — A command that forces the operating system to really write buffered data onto the physical disk and wait until it is done. Without it, data might sit only in memory for a short time. `fsync` is slow (milliseconds) so it is a major cost of every commit.

**ACK (acknowledgment)** — A "got it" reply. The database sends an ACK to the client once the commit is complete.

**`synchronous_commit=on / off`** — A PostgreSQL setting. *On:* wait for the log to reach disk before ACK (safe). *Off:* send the ACK first and write to disk shortly after (faster, but if a crash hits in that tiny window, the last up-to-about-200 ms of committed data can be lost).

**`innodb_flush_log_at_trx_commit=2`** — The MySQL equivalent: write the log to disk only about once a second, so up to roughly 1 second of commits may be lost in a crash.

**Latency** — How long one operation takes; each `fsync` adds some. *(explained fully in "Importance" above)*

**Sacrifice** — To give something up in return for something else. Turning off waiting for disk gains speed but gives up some durability: a trade-off.

*Note:* in the "Consistency" code box the text says the constraint is "balance >= 0". In real PostgreSQL this is declared as `CHECK (balance >= 0)` on the column; the example describes behaviour, not exact syntax.

</details>

**Atomicity:** A transaction's operations are all-or-nothing. Either every operation in the transaction succeeds and is committed, or none of them take effect (they are rolled back). There is no partial state visible.

```
Bank transfer: debit $100 from account A, credit $100 to account B.

Without atomicity:
  Debit A succeeds. System crashes. Credit B never happens.
  $100 vanishes from the system.

With atomicity (WAL + rollback):
  Debit A: WAL record written.
  System crashes before credit B.
  On recovery: WAL shows uncommitted transaction → rollback.
  Account A: $100 restored. Account B: unchanged.
  No money lost.
```

**Consistency:** A transaction brings the database from one valid state to another valid state, preserving all declared invariants (foreign keys, check constraints, unique constraints, application-level invariants enforced in code).

```
Invariant: account balance must be >= 0.

Transaction: debit $200 from account with $100 balance.
  Database check constraint: balance >= 0
  Update: balance = 100 - 200 = -100 → CONSTRAINT VIOLATION
  Transaction: ROLLED BACK. Account balance unchanged.

Note: Consistency requires both the DB enforcing constraints AND
      the application encoding business rules correctly.
      The DB can't enforce "there must always be one on-call doctor"
      without an explicit constraint or trigger — that's application-level consistency.
```

**Isolation:** Concurrent transactions behave as if they were executed sequentially. One transaction's intermediate state is not visible to others. (The specific degree of isolation depends on the isolation level — see Section 2.)

**Durability:** Once a transaction is committed, the changes persist even in the event of a system crash. Implemented via the WAL (Chapter 7): committed data is in the WAL and on disk before the commit acknowledgment returns to the client.

```
Durability caveat:
  PostgreSQL: synchronous_commit=on → WAL fsync before ACK → durable
  PostgreSQL: synchronous_commit=off → ACK before fsync → up to 200ms data loss on crash
  MySQL: innodb_flush_log_at_trx_commit=2 → 1 second data loss possible

Durability is not free — fsync on every commit costs latency.
Configuring it away (for performance) sacrifices durability.
```

### 2. Transaction Anomalies — The Complete Set

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Anomaly** — A wrong-looking result that can appear when transactions overlap in time. This section walks through each one with a small timeline. *(explained fully in "Learning Objectives" above)*

**Transaction / T1 / T2 / COMMIT / ROLLBACK** — A *transaction* is a bundle of steps done together. T1 and T2 are two of them running at once. `COMMIT` makes a transaction's changes permanent; `ROLLBACK` cancels them. *(explained fully in "Mental Model" and "Transaction Timeline Visualization" above)*

**SQL commands used here** — `SELECT` reads, `UPDATE ... SET` changes a value, `WHERE` filters rows, `COUNT(*)` counts rows. New in this section:
- **`INSERT INTO orders (status) VALUES ('pending')`** — adds a new row to the table `orders`, filling the `status` column with the text `'pending'`. Text values go inside single quotes.
- **`status='pending'`** — a filter keeping rows whose `status` column equals the word "pending".
- **`FOR UPDATE`** — an add-on to `SELECT` meaning "read these rows and lock them, because I am about to change them".

**Dirty read** — Reading uncommitted data. Example: T1 sets a balance to 0 but has not committed; T2 reads 0; T1 rolls back, so the balance was never really 0. T2 acted on information that never existed. Read Committed prevents this. PostgreSQL never allows dirty reads, even if you ask for Read Uncommitted; it quietly gives you Read Committed instead.
*(Read Committed explained fully in "Intuition" above)*

**Non-repeatable read** — Same row, read twice, different values, because someone committed in between. Prevented from Repeatable Read upwards.

**MVCC snapshot** — With MVCC (keeping several versions of each row) a transaction can be given a *snapshot*: a frozen view of all data exactly as it was when the transaction began. Later commits by others are simply invisible to it.
- *Analogy:* you take a photograph of the whiteboard at 9:00 and work from the photo all day, even if people keep rewriting the board.

**Phantom read** — Same search, run twice, returns a different *set of rows* because another transaction inserted or deleted matching rows. In the example, `COUNT(*)` of pending orders goes from 5 to 6. Prevented by Serializable; MySQL InnoDB also prevents it at Repeatable Read using *next-key locking* (a combination of a lock on a row plus a lock on the gap just before it, so nobody can insert there).
- *Analogy:* counting people in a room; someone walks in between your two counts.

**Lost update** — Two transactions read the same value (100), each add their own amount (+50, +30), and each write the answer. The second write overwrites the first, so +50 is lost and the balance ends at 130 instead of 180.

**Pessimistic locking** — "Assume a clash will happen, so lock first." `SELECT ... FOR UPDATE` locks the row; anyone else who wants it must wait until you commit. Safe but forces waiting.
- *Analogy:* taking the only key to the meeting room before you plan your meeting.

**Optimistic concurrency / CAS (Compare And Swap)** — "Assume a clash is rare; check at the end." You remember a *version number* when you read the row. When writing, you say "update this row only if the version is still 5". If someone else already changed it, zero rows match, the update does nothing, and you know there was a conflict, so you re-read and retry.
- *Analogy:* editing a shared document and, when saving, being told "someone saved a newer version; reload and redo your edit".
- *Example in the text:* `UPDATE ... SET balance=150, version=6 WHERE id=1 AND version=5` reports "1 row updated" (success) or "0 rows updated" (conflict).

**Version column** — An extra integer column in a row that is increased by 1 on every change, used purely to detect that someone else modified the row.

**Retry** — Run the whole operation again from the start after a conflict.

**Atomic operation** — A single step that the system guarantees cannot be interrupted midway. `UPDATE accounts SET balance = balance + 50 WHERE id=1` lets the database read, add and write in one indivisible step (*read-modify-write*), so no lost update is possible.

**Read skew (snapshot inconsistency)** — You read related values at different moments. Example: checking = 500 read before a transfer, savings = 700 read after it, so the total shows 1200 instead of 1000. Repeatable Read prevents it because both reads come from the same snapshot. *The text's own example contains a muddled "wait..." in the middle; ignore that and follow the "Actually at Read Committed" version below it.*

**Invariant** — A rule that must always hold (checking + savings = total assets).

**Write skew** — Both transactions *read* an overlapping group of rows, each decide it is safe, and each *write* a different row; combined they break the rule. In the doctors example: two doctors both on call, both check "count = 2", both leave, leaving 0. Only Serializable prevents it.

**Constraint** — A rule the database enforces. *(explained fully in "1. ACID — Precisely Defined" above)*

**Anti-dependency / cycle** — If T1 reads something that T2 later changes, T1 "depends on T2 not having changed it". If T1 and T2 each depend on the other in this way they form a *cycle* (A waits on B and B waits on A), which can never be arranged into a one-at-a-time order. PostgreSQL's SSI spots such cycles and cancels one transaction.

**Workaround** — A practical way around a limitation. Here, using `SELECT ... FOR UPDATE` on the rows being counted so the other transaction has to wait.

**Concurrency** — Many things in progress at the same time; locking everything reduces it.

*Note:* the text says PostgreSQL's REPEATABLE READ "does NOT prevent phantom reads for INSERT". In fact, because it uses a snapshot, a PostgreSQL Repeatable Read transaction repeating a search does not see rows inserted later. What it does not prevent is write skew, a related but different problem. Also, in PostgreSQL Repeatable Read, a lost update is prevented by aborting the second writer with an error; in MySQL it is not prevented.

</details>

Understanding exactly which anomalies can occur at each isolation level is the foundation for correct concurrent programming.

#### Dirty Read
Reading uncommitted data from another transaction.
```
T1: UPDATE accounts SET balance=0 WHERE id=1  (not committed)
T2: SELECT balance FROM accounts WHERE id=1 → 0  (T2 reads T1's uncommitted write)
T1: ROLLBACK  (T1 undoes the write → balance is no longer 0)
T2: made a decision based on data that never existed

Prevented by: Read Committed (and above).
PostgreSQL: never allows dirty reads (even at Read Uncommitted, PostgreSQL
            uses Read Committed behavior).
```

#### Non-Repeatable Read
Reading the same row twice in one transaction and getting different values because another transaction committed a change in between.
```
T1: SELECT balance FROM accounts WHERE id=1 → 100
(T2 commits: UPDATE accounts SET balance=200 WHERE id=1)
T1: SELECT balance FROM accounts WHERE id=1 → 200 ← DIFFERENT

Prevented by: Repeatable Read (and above).
How: MVCC snapshot — T1 reads from a snapshot taken at T1's start.
     Even after T2 commits, T1's snapshot still shows balance=100.
```

#### Phantom Read
A query that returns a different set of rows when executed twice, because another transaction inserted or deleted rows matching the WHERE clause.
```
T1: SELECT COUNT(*) FROM orders WHERE status='pending' → 5
(T2 commits: INSERT INTO orders (status) VALUES ('pending'))
T1: SELECT COUNT(*) FROM orders WHERE status='pending' → 6 ← DIFFERENT ROWS

Prevented by: Serializable (and in MySQL InnoDB's REPEATABLE READ via gap locks).
PostgreSQL REPEATABLE READ: Does NOT prevent phantom reads for INSERT (only SSI does).
MySQL REPEATABLE READ: Prevents phantoms via next-key locking (gap locks).
```

#### Lost Update
Two transactions both read a value, compute a new value based on it, and write back — one overwrites the other's update.
```
T1: SELECT balance FROM accounts WHERE id=1 → 100
T2: SELECT balance FROM accounts WHERE id=1 → 100
T1: UPDATE accounts SET balance=100+50=150 WHERE id=1 → COMMIT
T2: UPDATE accounts SET balance=100+30=130 WHERE id=1 → COMMIT

Expected: balance = 180 (100 + 50 + 30)
Actual:   balance = 130 (T1's update is LOST)

Prevention:
  1. SELECT FOR UPDATE (pessimistic lock):
     T1: SELECT balance FROM accounts WHERE id=1 FOR UPDATE  (T2 blocks until T1 commits)
     T1: UPDATE SET balance=150; COMMIT
     T2: SELECT balance FROM accounts WHERE id=1 FOR UPDATE  → now reads 150
     T2: UPDATE SET balance=150+30=180; COMMIT  → CORRECT

  2. Optimistic concurrency (CAS — Compare And Swap):
     T1: SELECT balance, version FROM accounts WHERE id=1 → (100, 5)
     T2: SELECT balance, version FROM accounts WHERE id=1 → (100, 5)
     T1: UPDATE accounts SET balance=150, version=6 WHERE id=1 AND version=5 → 1 row updated (success)
     T2: UPDATE accounts SET balance=130, version=6 WHERE id=1 AND version=5 → 0 rows updated (conflict!)
     T2: Retry from the beginning (read new balance=150, update to 180)

  3. Atomic operations:
     UPDATE accounts SET balance = balance + 50 WHERE id=1  ← read-modify-write in DB atomically
     No application-level read needed. Lost update impossible.
```

#### Read Skew (Snapshot Inconsistency)
Reading related data across multiple queries such that the combination is inconsistent — even though each query was individually correct.
```
Invariant: balance_checking + balance_savings = total_assets (for reporting)

T1: SELECT balance FROM checking WHERE user=1  → 500  (snapshot at T1 start)
(T2: transfers $200 from checking to savings, commits)
T1: SELECT balance FROM savings WHERE user=1   → 700  (snapshot now ALSO at T1 start... wait)

Actually at Read Committed:
T1: SELECT balance FROM checking WHERE user=1  → 500  (before T2 committed)
T2: COMMITS (checking=300, savings=700)
T1: SELECT balance FROM savings WHERE user=1   → 700  (after T2 committed)
T1: total = 500 + 700 = 1200 → WRONG (should be 1000)
T1 sees a mix of states from before and after T2.

Prevented by: Repeatable Read (snapshot at transaction start, consistent view).
```

#### Write Skew
The most subtle anomaly. Two transactions each read overlapping data, determine they can each proceed based on what they saw, then write to different rows — but the combined result violates an invariant.
```
Constraint: at_least_one_doctor_on_call = true

T1: SELECT COUNT(*) FROM shifts WHERE on_call=true → 2 (Alice, Bob)
T2: SELECT COUNT(*) FROM shifts WHERE on_call=true → 2 (Alice, Bob)
T1: UPDATE shifts SET on_call=false WHERE doctor='Alice' → COMMIT
T2: UPDATE shifts SET on_call=false WHERE doctor='Bob'  → COMMIT

Result: 0 doctors on call. Constraint VIOLATED.

T1 and T2 wrote to DIFFERENT ROWS (Alice and Bob).
Neither transaction saw a conflict in what the other wrote.
The constraint was checked at READ time (count=2), not at WRITE time (count=0).

Prevented by: Serializable ONLY.
SSI detection: PostgreSQL detects the anti-dependency (T1's write would change
               T2's read result; T2's write changes T1's read result → cycle → abort one).

Workaround at Repeatable Read: SELECT FOR UPDATE on the rows being checked
  T1: SELECT COUNT(*) FROM shifts WHERE on_call=true FOR UPDATE
  → This locks ALL on-call rows. T2 blocks until T1 commits. No write skew.
  (Correct but reduces concurrency.)
```

### 3. Serializable Snapshot Isolation (SSI)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Serializable** — The strongest isolation level: the result is the same as if transactions ran one at a time. *(explained fully in "Mental Model" above)*

**Lock** — A reservation on data. A *shared lock* lets many readers in but blocks writers; an *exclusive lock* lets only one user in. *(lock explained fully in "Importance" above)*
- *Analogy:* a shared lock is a museum exhibit many people can look at; an exclusive lock is a restoration room only one person may enter.

**2PL (Two-Phase Locking)** — The traditional way to implement Serializable. Phase 1: while working, *acquire* locks (a shared lock on everything you read, an exclusive lock on everything you write). Phase 2: only at commit, *release* them all. Because locks are held until the end, nobody can sneak in, so results are safe — but transactions constantly wait for each other.

**Lock contention** — Many transactions fighting over the same locks and waiting in line. The more contention, the slower everything is.

**Reader / writer** — A *reader* is a transaction that only reads; a *writer* changes data. Under 2PL "long readers block writers" and "long writers block all readers".

**Oracle** — A well-known commercial database product from the Oracle company. Mentioned as a product that offers lock-based serializable behaviour as an option.

**MVCC / snapshot** — Keeping several versions of each row so that each transaction reads from its own frozen view without locking. *(explained fully in "Prerequisites" and "2. Transaction Anomalies" above)*

**SSI (Serializable Snapshot Isolation)** — A newer technique (published by Cahill and colleagues in 2008). Transactions run on snapshots with *no read locks*. In the background PostgreSQL watches for a dangerous pattern; if one appears, it cancels one transaction. So everyone moves quickly and only the rare conflicting transaction pays.
- *Analogy:* instead of making everyone queue at the door (2PL), you let everyone in and a security camera only stops someone when it spots a real problem.

**Cahill et al., 2008** — A citation: the researchers who proposed the method. *"et al."* is Latin for "and others".

**Anti-dependency / rw-dependency** — "Read-write dependency": transaction T1 *read* data that T2 later *writes*. So T1 would have seen something different had it run after T2. *(see "2. Transaction Anomalies" above)*

**Graph / cycle** — A *graph* here is a diagram of dots (transactions) joined by arrows (dependencies). A *cycle* is a loop of arrows that returns to its start (T1 → T2 → T1). A cycle means there is no valid one-at-a-time order, so one transaction must be aborted.

**Abort** — Cancel a transaction and undo its changes (rollback), usually because of a conflict. "The later committer" means whichever transaction tries to commit last.

**`ERROR: could not serialize access due to concurrent update`** — The message PostgreSQL gives to the cancelled transaction. It does *not* mean the database is broken; it is a polite "please try again".

**Overhead** — Extra cost compared with doing nothing special. "10-20% overhead" means about 10-20% extra time. "2× or more" means twice as slow or worse. *(The percentages are the chapter's rough figures; real overhead depends on your workload.)*

**SQL code used here**
- **`BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;`** — start a transaction and pick the Serializable level for it.
- **`--`** — begins a *comment*: text for human readers that the database ignores.
- **`SELECT COUNT(*) FROM shifts WHERE on_call = true;`** — count rows in the table `shifts` where the `on_call` column is true.
- **`UPDATE shifts SET on_call = false WHERE doctor = 'current_user';`** — change that doctor's row so they are no longer on call.
- **`COMMIT;`** — finish and make changes permanent.

**Serialization failure** — The specific error from the cancelled transaction. The application must **catch** it (notice the error with a `catch` block, programming-language syntax meaning "if this specific error happens, run this code") and **retry the whole transaction** from the beginning.
- *Pseudo-code `catch (SerializationFailureException)`* — a Java-style example of such error handling. It is illustrative; the actual exception name depends on your database driver.

**Classic write skew pattern** — Read → decide → write. The decision rests on what you read, and someone else's write makes it stale.

**Throughput** — How many transactions per second can be completed. *(explained fully in "Mental Model" above)*

</details>

PostgreSQL's SERIALIZABLE isolation is implemented via SSI, not traditional lock-based two-phase locking (2PL). This is a significant technical achievement.

**Traditional 2PL (lock-based serializable):**
- Every read acquires a shared lock; every write acquires an exclusive lock.
- Locks held until transaction commits.
- Prevents all anomalies but causes massive lock contention.
- Long readers block writers; long writers block all readers.
- Used by: Oracle (option), older MySQL configurations.

**Serializable Snapshot Isolation (SSI, Cahill et al., 2008):**
- Transactions read from a consistent snapshot (like MVCC Repeatable Read) — NO READ LOCKS.
- SSI tracks "anti-dependencies" — when T1 reads data that T2 later writes (rw-dependency).
- If SSI detects a dangerous cycle in the rw-dependency graph → aborts one transaction.
- Writers do not block readers; readers do not block writers.

```
SSI detecting the doctor write skew:

T1 reads shifts WHERE on_call=true (result: {Alice, Bob})
T2 reads shifts WHERE on_call=true (result: {Alice, Bob})
T1 writes to Alice's row
T2 writes to Bob's row

SSI tracking:
  T2 wrote to data that T1 would have read differently after T2's write
  → T1 rw-depends on T2
  T1 wrote to data that T2 would have read differently after T1's write  
  → T2 rw-depends on T1
  Cycle: T1 → T2 → T1 → ABORT one (the later committer)

Result: T2 gets "ERROR: could not serialize access due to concurrent update"
T2 retries: now reads count=1 (only Bob) → proceeds correctly → count=0 not reached
```

**SSI performance:** 10-20% overhead over MVCC Repeatable Read, vs 2× or more for lock-based 2PL. A huge improvement while providing full serializable guarantees.

**When to use SERIALIZABLE:**
```sql
-- Any transaction involving:
-- 1. Read → decision → write based on read (classic write skew pattern)
-- 2. "Select then insert/update" patterns where the constraint spans rows
-- 3. Financial operations where correctness is more important than throughput

BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
SELECT COUNT(*) FROM shifts WHERE on_call = true;
-- ... if count > 1, proceed with setting self off-call
UPDATE shifts SET on_call = false WHERE doctor = 'current_user';
COMMIT;
-- If another concurrent SERIALIZABLE TX modified the same data: SERIALIZATION FAILURE
-- Application must catch and retry:
-- catch (SerializationFailureException): retry the whole transaction
```

### 4. Locking — Explicit and Implicit

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Explicit vs implicit** — *Explicit* locks are ones you ask for in your SQL (`FOR UPDATE`). *Implicit* locks are ones the database takes for you automatically (an `UPDATE` locks its row on its own).

**Lock** — A reservation on data that makes others wait. *(explained fully in "3. Serializable Snapshot Isolation (SSI)" above)*

**MVCC** — Keeping multiple row versions so readers do not need locks. Even so, writers need locks to avoid two people changing one row at once. *(explained fully in "Prerequisites" above)*

**Row-level lock** — A lock on a single row only, so others can work on other rows of the same table freely.

**Pessimistic locking** — Lock first, then work, assuming clashes are likely. *(explained fully in "2. Transaction Anomalies" above)*

**`SELECT * FROM accounts WHERE id = 1 FOR UPDATE;`** — `*` means "all columns". Reads the row and takes an *exclusive* lock on it until `COMMIT` or `ROLLBACK`. Other transactions that try `FOR UPDATE` on the same row block (wait) until you finish.

**Block / blocking** — To wait without making progress until something is released.

**`FOR SHARE`** — Takes a *shared* lock: others may also read-and-share-lock the row, but nobody may change it. Handy for reports that need rows to stay unchanged while read.

**`FOR UPDATE SKIP LOCKED`** — "Lock the rows you can; silently skip rows someone else has already locked, instead of waiting." `LIMIT 1` means "return at most one row".
- *Use: a job queue.* Many *workers* (programs that each take a job from a to-do list) can run `SELECT ... WHERE status='pending' FOR UPDATE SKIP LOCKED LIMIT 1`. Each worker atomically gets a different task, and none waits for another.
- *Analogy:* people at a buffet taking the next free tray rather than queueing for the one tray someone else is holding.

**Queue** — A line of tasks to be done in order; *task_queue* is a table used as that line.

**Advisory lock** — A lock on a number you choose, not on any real row. The database just keeps track of who "holds" it, and your programs agree to respect it. It is a *mutex* (mutual exclusion: only one holder at a time) offered by the database.
- *Analogy:* a talking stick passed around a meeting; the stick means nothing in itself, but everyone agrees only the holder speaks.

**`pg_try_advisory_lock(1234567890)`** — Function in PostgreSQL that tries to take the lock named by that number and returns `true` if it succeeded or `false` if someone else holds it. `pg_advisory_unlock` releases it. The key must be a 64-bit integer (a whole number up to about 9 quintillion), so `hashtext('name')` turns a readable name into such a number. A *hash* is a function that turns any text into a fixed-size number.

**Critical section** — A stretch of code that only one party may run at a time. **Distributed critical section**: one that applies across several separate application servers, not just one program.

**Maintenance job** — A background task (cleanup, reconciliation) that should not run twice at the same moment.

**Table-level lock modes (lines in the code box)** — Besides row locks, PostgreSQL has eight lock "strengths" on whole tables, listed weakest to strongest. A statement takes one automatically. Two statements can run together only if their lock types do not *conflict*.
- **ACCESS SHARE** — taken by a plain `SELECT`; only clashes with ACCESS EXCLUSIVE.
- **ROW SHARE** — taken by `SELECT FOR SHARE/UPDATE`.
- **ROW EXCLUSIVE** — taken by `UPDATE`, `INSERT`, `DELETE`.
- **SHARE UPDATE EXCLUSIVE** — taken by `VACUUM` and `CREATE INDEX CONCURRENTLY`.
- **SHARE** — taken by plain `CREATE INDEX`; blocks writes.
- **SHARE ROW EXCLUSIVE, EXCLUSIVE** — rarer, mostly manual.
- **ACCESS EXCLUSIVE** — the strongest; conflicts with *everything*, even plain reads.
- *VACUUM* — a PostgreSQL clean-up process that removes obsolete row versions. *CREATE INDEX* builds an index. *(Index explained fully in "Importance" above)*

**DDL (Data Definition Language)** — The family of SQL commands that change structure rather than data: `ALTER TABLE`, `DROP TABLE` (delete a table), `TRUNCATE` (delete all rows quickly). By contrast, DML (data manipulation) means `SELECT/INSERT/UPDATE/DELETE`.

**Lock queue** — When a strong lock is requested, it waits in a line. Crucially, requests that arrive *after* it also queue behind it, even if they would have been compatible with the current holders. So one waiting ALTER TABLE can freeze all later queries.

**Cascade** — A chain reaction where one stuck thing causes others to get stuck.

**Thundering herd** — Many waiting requests all being released at the same instant and slamming the system together. *Analogy:* a shop opens its doors and a thousand shoppers rush in at once.

*Note:* the text's lock table is a simplification. For example `SHARE UPDATE EXCLUSIVE` also conflicts with itself (that is why two `VACUUM`s on one table cannot overlap), and row-level `SELECT FOR UPDATE` takes the table lock ROW SHARE. Check the PostgreSQL documentation page "Explicit Locking" for the exact conflict matrix.

</details>

Even with MVCC, locks are sometimes necessary.

**Row-level locks:**
```sql
-- Pessimistic locking: lock the row before reading + modifying
SELECT * FROM accounts WHERE id = 1 FOR UPDATE;
-- Holds exclusive lock until COMMIT/ROLLBACK
-- Other transactions that try FOR UPDATE on row 1: BLOCK until first releases

-- For reporting (shared lock, allows other reads but not writes):
SELECT * FROM accounts WHERE id = 1 FOR SHARE;

-- Skip locked rows (don't block, skip):
SELECT * FROM task_queue WHERE status='pending' FOR UPDATE SKIP LOCKED LIMIT 1;
-- Used for job queue: each worker picks a different task atomically
```

**Advisory locks (application-level mutex via PostgreSQL):**
```sql
-- Acquire a named lock (for distributed critical sections):
SELECT pg_try_advisory_lock(1234567890);  -- returns true if lock acquired
-- ... critical section ...
SELECT pg_advisory_unlock(1234567890);

-- Use case: prevent concurrent execution of a maintenance job
-- Key must be a 64-bit integer: use hash of the lock name
SELECT pg_try_advisory_lock(hashtext('inventory_reconciliation_job'));
```

**Lock levels in PostgreSQL (from weakest to strongest):**
```
ACCESS SHARE         → acquired by SELECT. Conflicts with: ACCESS EXCLUSIVE only.
ROW SHARE            → acquired by SELECT FOR SHARE. Conflicts with: EXCLUSIVE, ACCESS EXCLUSIVE.
ROW EXCLUSIVE        → acquired by UPDATE/INSERT/DELETE. Conflicts with: SHARE and above.
SHARE UPDATE EXCLUSIVE → acquired by VACUUM, CREATE INDEX CONCURRENTLY. Conflicts with: SHARE and above.
SHARE                → acquired by CREATE INDEX (non-concurrent). Conflicts with: ROW EXCLUSIVE and above.
SHARE ROW EXCLUSIVE  → acquired by manual locking.
EXCLUSIVE            → Conflicts with: ROW SHARE and above (allows only ACCESS SHARE).
ACCESS EXCLUSIVE     → acquired by ALTER TABLE. Conflicts with: EVERYTHING.
                       This is the dangerous one: blocks all queries.
```

**The danger of `ACCESS EXCLUSIVE`:** Every DDL operation (ALTER TABLE, DROP TABLE, TRUNCATE) acquires ACCESS EXCLUSIVE. This blocks ALL concurrent queries — reads and writes. A migration that runs `ALTER TABLE orders ADD COLUMN notes TEXT` on a table with ongoing traffic will cause a lock queue that cascades: all queries to `orders` queue behind the DDL lock. If the DDL takes 60 seconds, all queries queue for 60 seconds — then all release simultaneously → thundering herd.

### 5. Zero-Downtime Schema Migrations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Schema migration** — A planned change to a database's structure (add/rename/remove columns, add indexes) performed on a database that already holds data. *(explained fully in "Importance" above)*

**Downtime / zero-downtime** — Time when users cannot use the service. *Zero-downtime* means doing the change without any such interruption.
- *Analogy:* repainting a road one lane at a time instead of closing the whole road.

**Planned outage** — An outage the team schedules or causes by mistake as part of maintenance. The text says migrations are its most common source.

**Backward compatible** — A change that does not break the older code still running. If the old app version can keep working after the migration runs, you can upgrade servers one at a time.

**Expand-contract pattern (also called parallel change)** — Never change something in place in one step. Instead (1) *Expand*: add the new version next to the old; (2) *Migrate*: switch the application to use the new one; (3) *Contract*: delete the old. At every point both old and new code work. *(The heading says "Blue-Green Migration": blue-green normally means keeping an old and a new environment side by side and switching traffic between them; here it is used loosely for the same side-by-side idea.)*

**Column / `ALTER TABLE users ADD COLUMN full_name TEXT;`** — Add a new column called `full_name` to the table `users`. `TEXT` is a data type meaning "text of any length". Existing rows get `NULL` (see below) in the new column. *(`ALTER TABLE` explained fully in "Why This Matters" above)*

**NULL / `IS NULL` / `IS NOT NULL`** — `NULL` is how SQL represents "no value / unknown". `full_name IS NULL` tests whether it is empty. `NOT NULL` is a rule that a column must always have a value.

**Catalog** — The database's own internal tables that describe its structure (which tables and columns exist). Adding a column "is only a catalog update", meaning PostgreSQL just writes a note and does not touch every existing row. This is why it is instant.

**Table rewrite** — Copying a whole table into a fresh file, which takes long for big tables and blocks others. It is what you try to avoid.

**Backfill** — Filling in a new column for all the rows that already existed. `UPDATE users SET full_name = user_name WHERE full_name IS NULL;` copies the old column's value into the new one.

**Batch / batching / throttle** — Doing a large job in many small chunks (here 1000 rows at a time) with short pauses (*throttling*) so the database stays responsive.
- *Analogy:* emptying a swimming pool with a bucket rather than a firehose that floods the floor.

**The `DO $$ ... END $$;` block** — A way to run a small program written in PostgreSQL's procedural language (PL/pgSQL) directly, without creating a stored function. `$$` are quote marks around the program text. Keywords explained:
- **`DECLARE`** — start of the variable-declaration section; **`batch_size INT := 1000;`** creates a whole-number (INT = integer) variable and gives it 1000 (`:=` means "assign").
- **`last_id BIGINT := 0;`** — `BIGINT` is a bigger integer (up to about 9 quintillion).
- **`BEGIN ... END`** — the body of the program.
- **`LOOP ... END LOOP;`** — repeat the enclosed steps again and again; **`EXIT WHEN NOT FOUND;`** stops the loop once an update affected no rows.
- **`WHERE id IN (SELECT id FROM users WHERE ... ORDER BY id LIMIT batch_size)`** — a *subquery* (a query inside a query) picks the next 1000 un-filled ids; `ORDER BY id` sorts by id; `LIMIT` caps the count; `IN (...)` means "is one of these".
- **`RETURNING id INTO last_id`** — `RETURNING` makes `UPDATE` hand back the changed rows' ids; `INTO` stores them in a variable.
- **`PERFORM pg_sleep(0.01);`** — `PERFORM` runs a function and discards its result; `pg_sleep(0.01)` pauses for 0.01 s = 10 ms.
- `$$`, `DECLARE`, `LOOP` and so on are not SQL itself but this small built-in scripting language.

**Deploy application code** — Release a new version of your program. The steps: first the app writes *both* columns, then reads from the *new* column, finally stops writing the old one. "Fallback" means "if the new value is missing, use the old one".

**`CHECK (...) NOT VALID` and `VALIDATE CONSTRAINT`** — Add a rule that is enforced for *new* writes immediately but is not checked against old rows (`NOT VALID`, instant, no long lock). Later `VALIDATE CONSTRAINT` scans old rows in the background taking only the gentle *SHARE UPDATE EXCLUSIVE* lock, so reads and writes continue. *(lock modes explained fully in "4. Locking — Explicit and Implicit" above)*

**`DROP COLUMN`** — Remove a column. In PostgreSQL it is fast (the column is merely hidden) but takes a very short ACCESS EXCLUSIVE lock, hence "do it in a low-traffic window", a quiet time of day.

**Blast radius / minimize impact** — Keep any possible damage small.

**Index** — A lookup structure for fast searches. *(explained fully in "Importance" above)*

**`CREATE INDEX idx_orders_user_id ON orders(user_id);`** — Build an index named `idx_orders_user_id` on the column `user_id` of table `orders`. Without `CONCURRENTLY` it takes a SHARE lock, so no writes for the whole build (10+ minutes on 100 million rows).

**`CREATE INDEX CONCURRENTLY`** — The gentle version: allows reads and writes during the build by making several passes over the table to catch changes made meanwhile. Same duration or longer, but nothing is blocked. Two caveats: it cannot run inside a transaction block (`BEGIN ... COMMIT`), and if it fails it leaves an *INVALID* index (a half-built one that must be dropped and retried).

**Rows / 100M** — M means million: 100M = 100,000,000.

**Query to find invalid indexes** — `pg_indexes`, `pg_class` and `pg_index` are PostgreSQL's built-in catalog views. `pg_size_pretty(...)` turns a byte count into text like "2 GB"; `AS size` gives a column a nickname; `JOIN ... ON` links two tables by matching values; `NOT pg_index.indisvalid` finds indexes marked invalid. `DROP INDEX CONCURRENTLY` removes one gently. *(JOIN explained fully in "Why This Matters" above)*
- *Note:* as printed, this query would fail in real PostgreSQL because it refers to `pg_index` without listing it in `FROM`. Treat it as a sketch of the idea.

**gh-ost and pt-online-schema-change** — Two tools for changing huge MySQL tables without blocking. They build a *shadow table* (a hidden copy with the new structure), copy rows across in small batches, keep it in sync, then swap names.
- **`CREATE TABLE orders_new LIKE orders;`** — make an empty table with the same structure.
- **`INSERT INTO orders_new SELECT * FROM orders`** — copy every row.
- **Binlog (binary log)** — MySQL's record of every change; gh-ost reads it to replay live changes onto the copy. (`pt-online-schema-change` uses *triggers* for this instead.)
- **`RENAME TABLE orders TO orders_old, orders_new TO orders;`** — swap the two in one instant, atomic step; **cutover** means the moment you switch over.
- **`DROP TABLE orders_old;`** — delete the leftover.
- **`pg_repack`** — a PostgreSQL tool that rebuilds a bloated table in the background; **`VACUUM FULL`** is PostgreSQL's built-in way to do the same but it locks the table for the entire time.

**Flyway / Liquibase** — Tools that run numbered SQL scripts in order and record which have run in a special history table (`flyway_schema_history`). *Version-controlled* means the scripts are saved in a history-tracking system (like Git) so changes are reviewable. A name like `V1__create_users.sql` means "version 1: create users". Applied migrations must never be edited — they are history. *(`.sql` is the file extension for SQL scripts.)*

**Staging environment** — A practice copy of the production system used to test changes. Testing migration duration on "prod-size data" in staging means: a migration that is instant on 100,000 rows may take 20 minutes on 10,000,000.

**Immutable** — Cannot be changed after creation.

*Note:* the backfill loop above has two subtle issues if you copy it. First, a `DO` block runs inside one single transaction, so row locks taken by earlier batches are held until the entire block ends; `pg_sleep` does not release them. For truly lock-friendly backfills, run each batch as its own separate transaction from an application script. Second, `RETURNING ... INTO last_id` stores only the first returned row's id, not the largest.

</details>

Schema migrations are the most common source of planned outages. Done correctly, they are invisible to users.

#### The Expand-Contract Pattern (Blue-Green Migration)

Never change a column in one step. Use three phases:

```
Scenario: Rename column `user_name` to `full_name` in the users table.

PHASE 1 — EXPAND (Backward Compatible Addition):
  Step 1: Add new column (non-blocking):
    ALTER TABLE users ADD COLUMN full_name TEXT;
    -- ADD COLUMN is fast (no table rewrite, just catalog update)
    -- No data yet, column is NULL for existing rows

  Step 2: Backfill new column (online, no lock):
    UPDATE users SET full_name = user_name WHERE full_name IS NULL;
    -- Too dangerous in one UPDATE (table lock for full table duration)
    -- DO THIS INSTEAD (batch update):
    DO $$
    DECLARE
      batch_size INT := 1000;
      last_id BIGINT := 0;
    BEGIN
      LOOP
        UPDATE users SET full_name = user_name
        WHERE id IN (
          SELECT id FROM users
          WHERE full_name IS NULL AND id > last_id
          ORDER BY id LIMIT batch_size
        )
        RETURNING id INTO last_id;
        EXIT WHEN NOT FOUND;
        PERFORM pg_sleep(0.01);  -- 10ms pause between batches (throttle)
      END LOOP;
    END $$;
    -- Backfill 1000 rows at a time, with pauses → no long-held locks

  Step 3: Deploy application code that writes BOTH columns:
    INSERT INTO users (user_name, full_name, ...) VALUES (?, ?, ...)
    -- App writes to both; reads from new column with fallback to old

PHASE 2 — MIGRATE (Read new column):
  Step 4: Deploy application code that reads from new column:
    SELECT full_name FROM users  -- primary read from new column
    -- Both columns kept in sync by app writes

  Step 5: Add NOT NULL constraint (if needed) — carefully:
    ALTER TABLE users ADD CONSTRAINT users_full_name_not_null
      CHECK (full_name IS NOT NULL) NOT VALID;
    -- NOT VALID: doesn't scan existing rows (fast, no lock)
    ALTER TABLE users VALIDATE CONSTRAINT users_full_name_not_null;
    -- VALIDATE: scans rows but only needs SHARE UPDATE EXCLUSIVE lock
    -- (allows concurrent reads and writes — not blocking)

PHASE 3 — CONTRACT (Remove old column):
  Step 6: Deploy application code that no longer writes old column
  Step 7: DROP old column:
    ALTER TABLE users DROP COLUMN user_name;
    -- This is fast (no table rewrite) but takes ACCESS EXCLUSIVE briefly
    -- Do this in a low-traffic window to minimize impact
```

#### Online Index Creation (`CONCURRENTLY`)

```sql
-- DANGEROUS (takes ShareLock — blocks writes):
CREATE INDEX idx_orders_user_id ON orders(user_id);
-- For a 100M row table: takes 10+ minutes, blocks all writes

-- SAFE (online, non-blocking):
CREATE INDEX CONCURRENTLY idx_orders_user_id ON orders(user_id);
-- Takes SHARE UPDATE EXCLUSIVE — allows concurrent reads AND writes
-- Runs multiple passes over the table to catch new writes during build
-- Duration: same 10+ minutes but doesn't block anything
-- Caveat: cannot be run inside a transaction block
-- Caveat: if it fails midway, leaves an INVALID index → must DROP and retry
```

```sql
-- Check for invalid indexes (after failed CONCURRENTLY build):
SELECT indexname, pg_size_pretty(pg_relation_size(indexrelid)) as size
FROM pg_indexes
JOIN pg_class ON indexrelid = pg_class.oid
WHERE pg_class.relname = 'orders' AND NOT pg_index.indisvalid;

-- If found: DROP INDEX CONCURRENTLY idx_orders_user_id;
--           Then: CREATE INDEX CONCURRENTLY again
```

#### gh-ost and pt-online-schema-change

For truly zero-downtime migrations on large tables (MySQL), tools like `gh-ost` use a shadow table approach:

```
gh-ost approach:
  1. Create shadow table: CREATE TABLE orders_new LIKE orders;
  2. Apply DDL change to shadow table: ALTER TABLE orders_new ADD COLUMN notes TEXT;
  3. Async copy: INSERT INTO orders_new SELECT * FROM orders (batched, throttled)
  4. Stream changes: capture binlog → apply to orders_new (keeps shadow in sync)
  5. Cutover: RENAME TABLE orders TO orders_old, orders_new TO orders;
     (atomic rename — very fast, minimal lock window ~1 second)
  6. Drop old table: DROP TABLE orders_old;

Result: Live table is always available; migration happens on shadow; cutover is atomic.
PostgreSQL equivalent: pg_repack (handles table rewrite for VACUUM FULL without locking)
```

#### Migration Tooling Best Practices

```
Flyway / Liquibase:
  - Version-controlled migration scripts
  - Applied in sequence (V1__create_users.sql, V2__add_index.sql)
  - Tracks which migrations have run in flyway_schema_history table
  - NEVER edit applied migrations (they're immutable history)
  
Rules for production-safe migrations:
  1. Every migration must be backward compatible — the old app must still work
     after the migration runs (for zero-downtime deployments)
  2. Never DROP column or table in the same deploy that removes the code
     (deploy without the code first, drop in a follow-up migration)
  3. Always use CONCURRENTLY for index creation
  4. Always use NOT VALID for new constraints, then VALIDATE separately
  5. Batch large data migrations with sleep/throttling
  6. Test migration duration on prod-size data in staging before running prod
```

### 6. Connection Pooling

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Connection** — An open communication line between an application and the database. Before sending any query, the application must open one (like dialling a phone call), and the database must set aside resources to serve it. *(first mentioned in "Why This Matters" above)*

**Process** — A running program with its own private memory. PostgreSQL starts one *backend process* for every connection, so each connection really costs a whole running program.

**MB / GB (megabyte / gigabyte)** — Units of memory size. 1 MB is about one million bytes (a short MP3 song is about 3-5 MB); 1 GB is 1,000 MB. "~5-10 MB per connection" times 200 connections is 1-2 GB (1,000-2,000 MB).

**Overhead** — Cost that does no useful work by itself; here, the memory spent merely keeping connections open.

**Connection pool / connection pooling** — Keep a small number of connections open and *lend* them to requests, taking them back when done, rather than opening and closing one for every request.
- *Analogy:* a taxi rank: a handful of cabs serve hundreds of passengers because not everyone rides at the same moment.

**Connection pooler / PgBouncer** — A *pooler* is a small separate program that sits between your applications and the database. *PgBouncer* is the standard one for PostgreSQL. Thousands of application connections go in; a few dozen real database connections come out.

**Client / session / transaction / statement** — The *client* is whatever connects (your application). A *session* is one connection's whole lifetime. A *transaction* is a bundle of steps. A *statement* is a single SQL command.

**PgBouncer modes** — How long a real database connection stays "lent" to a client:
- *Session mode:* for the entire session. Barely saves anything.
- *Transaction mode (recommended):* only for the duration of one transaction; afterwards it goes back in the pool for someone else.
- *Statement mode:* only for one statement; so multi-step transactions are impossible.
- *Example in the text:* 1,000 app connections, of which on average only 1% (10) are busy at once, so 10 real connections suffice: 10 × 10 MB = 100 MB instead of 10 GB.

**PgBouncer configuration keys** (name = value lines in its settings file):
- `max_client_conn` — how many client connections PgBouncer itself accepts (10,000).
- `default_pool_size` — real database connections per database/user pair (25).
- `max_db_connections` — cap on real connections to one database (100).
- `pool_mode` — which mode above (`transaction`).
- `server_idle_timeout` — close real connections idle longer than this many seconds (600 s = 10 minutes). A *timeout* is a maximum waiting time after which the system gives up or cleans up.

**Caveats of transaction mode** — Features that depend on the *same* connection staying yours across transactions break, because your next transaction may use a different real connection:
- **`SET LOCAL` / `SET SESSION`** — commands that change a setting for the current transaction (`LOCAL`) or the whole session (`SESSION`).
- **`LISTEN/NOTIFY`** — PostgreSQL's built-in messaging: a connection can subscribe (`LISTEN`) to a channel and others can send messages (`NOTIFY`).
- **Prepared statement (named)** — a SQL command parsed once and stored under a name on that connection so it can be re-run cheaply with new values.
- **Advisory locks** — locks tied to one connection. *(explained fully in "4. Locking — Explicit and Implicit" above)*
- **Spring Boot** — a very popular Java framework for building applications. It may need its statement caching switched off to cooperate with PgBouncer.
- *Note:* newer PgBouncer versions (1.21 and later) can handle named prepared statements in transaction mode, so the caveat is weaker than printed.

**HikariCP / Java / JVM** — *Java* is a popular programming language, run by the *JVM (Java Virtual Machine)*, a program that executes Java code. *HikariCP* is the standard library that keeps a pool of database connections inside a Java application. A *library* is ready-made code you plug into your own.

**The Java code lines** — 
- **`HikariConfig config = new HikariConfig();`** — create a new settings object. `HikariConfig` is its type (the kind of thing it is), `config` is a name for it, `new` creates a fresh one, `;` ends the line.
- **`config.setJdbcUrl("jdbc:postgresql://localhost:5432/mydb");`** — a *method call* (an instruction on the object) giving the database's address. *JDBC* is Java's standard way to talk to databases. `localhost` means "this same computer"; `5432` is the *port* (a numbered door on a computer; 5432 is PostgreSQL's usual); `mydb` is the database name.
- **`setMaximumPoolSize(10)`** — never more than 10 database connections from this application instance.
- **`setMinimumIdle(5)`** — keep at least 5 unused-but-open connections ready (*idle* = open and waiting).
- **`setConnectionTimeout(3000)`** — numbers are in *milliseconds*: 3000 ms = 3 seconds to wait for a free connection from the pool before giving up.
- **`setIdleTimeout(600000)`** — close a connection idle for 10 minutes (600,000 ms).
- **`setMaxLifetime(1800000)`** — retire any connection after 30 minutes, which prevents *stale* ones (connections that have gone bad without anyone noticing).
- **`setKeepaliveTime(60000)`** — send a small "are you there?" signal every 60 s to detect dropped network links.
- **`//`** — starts a comment in Java.

**CPU cores / context switching** — A *core* is one independent worker inside a CPU chip; a computer with 8 cores can truly run 8 tasks at once. If there are more active connections than cores, the CPU must keep pausing one task and starting another, called *context switching*, which wastes time. That is why "more connections → slower".

**NVMe / SSD / spindle** — An *SSD* (solid-state drive) is a disk with no moving parts. *NVMe* is a very fast kind of SSD. A *spindle* is the spinning platter of an old hard drive; "effective spindle count" in the formula roughly counts how many independent disk-reading paths there are.

**Pool sizing formula** — `pool_size = (core_count × 2) + effective_spindle_count`. (`×` means multiply.) For a 4-core server with 1 NVMe: (4 × 2) + 1 = 9 connections per application instance. With 10 instances: 10 × 9 = 90 real connections.
- *Why small is better:* a database can only do as much work as it has cores and disks. Extra connections just queue and fight for CPU.
- *Common mistake:* 100 per instance × 10 instances = 1,000, beyond `max_connections = 200`, so new connections are refused. *(`max_connections` explained fully in "Why This Matters" above)*
- *Application instance* — one running copy of your application; companies run many copies for capacity.
- *Note:* in the HikariCP example, the comment's "(8 × 2) + 1 = 17" is the pool size for the whole *database server*, while the code sets 10 for each single application instance; add up all instances to compare with the formula.

</details>

Every connection to PostgreSQL consumes memory (~5-10 MB per connection) and a backend process. At 200 connections, PostgreSQL uses 1-2 GB just for connection overhead.

**PgBouncer — the standard PostgreSQL connection pooler:**

```
Application connections → PgBouncer → PostgreSQL connections

PgBouncer modes:
  Session mode: one PostgreSQL connection per client session (barely helps)
  Transaction mode: one PostgreSQL connection per transaction (RECOMMENDED)
    → 1,000 application connections × avg. 1% active at once = 10 PostgreSQL connections
    → 10 connections × 10 MB = 100 MB (vs 1,000 connections × 10 MB = 10 GB)
  Statement mode: one connection per SQL statement (very restricted — no transactions)

Configuration:
  max_client_conn = 10000   (total app connections PgBouncer accepts)
  default_pool_size = 25    (PostgreSQL connections per database/user pair)
  max_db_connections = 100  (total PostgreSQL connections)
  pool_mode = transaction
  server_idle_timeout = 600 (close idle PostgreSQL connections after 10 min)

Caveats of transaction mode:
  - SET LOCAL, SET SESSION, LISTEN/NOTIFY, prepared statements (named) require session mode
  - Advisory locks (connection-scoped) require session mode
  - Spring Boot default behavior: disable statement caching for PgBouncer compat.
  - Workaround: use SET LOCAL inside transaction, not outside
```

**HikariCP — the standard Java connection pool:**
```java
HikariConfig config = new HikariConfig();
config.setJdbcUrl("jdbc:postgresql://localhost:5432/mydb");
config.setMaximumPoolSize(10);         // Never more than 10 DB connections per JVM
config.setMinimumIdle(5);              // Maintain 5 idle connections
config.setConnectionTimeout(3000);    // 3s to get a connection from pool (not DB connect)
config.setIdleTimeout(600000);        // 10min idle before closing
config.setMaxLifetime(1800000);       // 30min max connection lifetime (prevents stale)
config.setKeepaliveTime(60000);       // Send keepalive every 60s (detect network drops)

// Key insight: pool size should be small!
// Benchmark: Postgres performs best with pool_size = (CPU_cores * 2) + effective_spindle_count
// For an 8-core machine with 1 NVMe: pool_size = 8 * 2 + 1 = 17
// More connections → more context switching → SLOWER
```

**Pool sizing formula (from HikariCP docs):**
```
pool_size = (core_count × 2) + effective_spindle_count
  core_count: CPU cores available to PostgreSQL (not the app server)
  effective_spindle_count: 1 for SSD/NVMe, 0 for pure in-memory

Example: 4-core PostgreSQL server, NVMe SSD:
  pool_size = (4 × 2) + 1 = 9 connections per app instance
  
At 10 app instances: 10 × 9 = 90 PostgreSQL connections (manageable)

Common mistake: setting pool_size=100 per instance × 10 instances = 1,000 PostgreSQL connections
→ PostgreSQL max_connections=200 exceeded → "too many connections" errors on startup
```

### 7. Read Replicas — Scaling Reads

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Replica / replication** — A *replica* is a copy of a database kept automatically up to date. *Replication* is the process of copying every change to it. Replicas can answer read-only questions, taking load off the original.
- *Analogy:* a head chef (the original) writing recipes, and several copies of the cookbook in other kitchens that get updated pages regularly.

**Primary / standby** — The *primary* is the main database that accepts writes. A *standby* (also called a replica or secondary) follows it. The word "read replica" means a standby used to serve reads.

**Reads vs writes / scaling reads** — A *read* looks at data; a *write* changes it. *Scaling reads* means being able to handle more reads by spreading them across several copies. Most applications read far more than they write.

**WAL (Write-Ahead Log) / WAL segments / replay** — The database's diary of changes. In PostgreSQL streaming replication, the primary *streams* (continuously sends) the diary in chunks called *segments* to each standby, which *replays* (re-performs) those steps on its own copy. *(WAL explained fully in "Prerequisites" and "1. ACID" above)*

**HA (High Availability) / failover** — *HA* means the service keeps working even when a machine fails. *Failover* is switching to a standby when the primary dies, which promotes the standby to be the new primary. "Failover candidate" means a standby ready to be promoted.

**Analytics** — Heavy reports that scan lots of data ("total sales per region this year"). Standby 3 is reserved for it because slow reports there do not harm real users; it may lag hours and nobody minds. "Off critical path" means not on the route that real user requests travel.

**Replication lag** — How far behind a standby is. If the primary has done everything up to point X and the standby only up to X minus 10 seconds, the lag is 10 seconds.

**Synchronous replication** — The primary waits for the standby to confirm it has received the change before telling the client "committed". *Zero data loss* (nothing confirmed is lost if the primary dies), but each commit is slower, and if the standby is down the primary cannot commit at all. *ACK (acknowledgment)* means a "got it" reply.

**Asynchronous replication** — The primary commits right away and sends changes to the standby afterwards. Fast, but standby usually lags by 0-100 ms, and if the primary crashes, the newest changes not yet shipped are lost.

**RPO (Recovery Point Objective)** — How much recent data you can afford to lose in a disaster, expressed as time. "Accept a small RPO" means "we tolerate losing a second or two of data".

**Stale / stale OK** — Slightly out of date. A product catalogue read from a standby 100 ms behind is *stale but fine*.

**Routing** — Deciding which database a particular request goes to: writes to the primary; stale-tolerant reads to any standby.

**LSN (Log Sequence Number)** — A position in the WAL, a number that increases as changes are made. Comparing two LSNs tells you how many bytes of changes separate them.

**The monitoring query** — `pg_stat_replication` is a PostgreSQL view that shows each connected standby. Columns: `client_addr` (the standby's network address), `state`, and `sent_lsn`, `write_lsn`, `flush_lsn`, `replay_lsn` (how far the standby has *received*, *written*, *flushed to disk* and *applied* the log). `sent_lsn - replay_lsn AS replay_lag_bytes` subtracts to give how many bytes behind it is; `AS` gives the result a nickname. `now() - reply_time` = time since the standby last reported. Alert thresholds: more than 10 MB behind, or silent for over 30 s.
- *Alert* — an automatic notification to engineers when a number crosses a threshold.

**Read-your-own-writes** — The user should immediately see what they just saved. Problem: the write goes to the primary, the next read goes to a lagging standby, so the user sees the old profile. Fixes: (1) read from the primary for ~1 second after a write, remembering this in *session state* (data stored for that user's current visit); (2) return the write's LSN and only read from a standby that has reached it (`replay_lsn >= LSN`); (3) always read the user's own data from the primary.

</details>

PostgreSQL streaming replication: the primary ships WAL segments to standbys, which replay them.

```
Topology:
  Primary (writes + reads)
    ├── Standby 1 (reads + HA failover candidate)
    ├── Standby 2 (reads)
    └── Standby 3 (analytics — can lag hours, off critical path)

Replication lag:
  Synchronous: standby must confirm WAL write before primary commits
    → Zero data loss, but adds latency (primary waits for standby ACK)
    → Availability risk: if standby is down, primary cannot commit
    
  Asynchronous: primary commits without waiting for standby
    → Low primary latency, but standby lags (usually 0-100ms, can be more under load)
    → Data loss risk: if primary crashes, uncommitted WAL not yet on standby is lost
    → Common: asynchronous replication + HA failover (accept small RPO)

Routing:
  Write → Primary
  Read (user profile, product catalog) → any standby (stale OK)
  Read (user's own data, just written) → primary or replica at same LSN
```

**Replication lag monitoring:**
```sql
-- On primary: check how far behind each standby is
SELECT client_addr,
       state,
       sent_lsn - write_lsn AS write_lag_bytes,
       sent_lsn - flush_lsn AS flush_lag_bytes,
       sent_lsn - replay_lsn AS replay_lag_bytes,
       (now() - reply_time) AS reply_delay
FROM pg_stat_replication;

-- Alert: replay_lag_bytes > 10MB (replica more than 10MB behind)
-- Alert: reply_delay > 30s (replica hasn't reported in 30 seconds)
```

**Read-your-own-writes with replicas:**
```
Problem: User writes profile update → routed to primary.
         User reads profile → routed to standby (may lag 100ms).
         User sees stale profile immediately after their own update. Confusing.

Solution 1: Route reads to primary for 1 second after any write (session state)
Solution 2: Return WAL LSN in write response, route reads to replica where replay_lsn >= LSN
Solution 3: Read from primary for user's own data always (replica for catalog/feed data)
```

### 8. Partitioning (Sharding)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Partitioning** — Splitting one big table into smaller pieces (partitions) according to a rule, so each piece is easier to manage.

**Sharding / shard** — Partitioning where the pieces (*shards*) live on *different machines*. Each machine holds a slice of the data.
- *Analogy:* one giant phone book split into A-F, G-M, N-Z volumes, each held in a different building.

**Instance** — One running copy of the database program.

**Data volume / write rate** — How much data you store and how many changes per second. When one instance cannot cope with either, you split.

**Table partitioning (inside one instance)** — A *child table* (partition) holds each slice but together they behave as one table.
- **`PARTITION BY RANGE (created_at)`** — split rows by ranges of `created_at` (e.g. one month per partition).
- **`CREATE TABLE orders_2024_01 PARTITION OF orders FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');`** — make the January 2024 piece: rows whose date is from Jan 1 up to (but not including) Feb 1.
- **Column types** — `BIGINT` big integer; `TIMESTAMPTZ` a date and time with time zone; `TEXT` text; `NUMERIC` exact decimal numbers.
- **Query pruning** — the database skips partitions that cannot contain matching rows, so `WHERE created_at > '2024-01-01'` reads only relevant pieces.
- **`DROP TABLE orders_2023_01`** — deleting an old month by dropping its partition is instant, whereas deleting millions of rows one by one leaves dead row versions behind for **VACUUM** (PostgreSQL's background clean-up job that reclaims the space of deleted or replaced rows) to tidy later. *(VACUUM explained in detail in "PostgreSQL MVCC and VACUUM Internals" below)*
- **Index per partition** — each piece has its own smaller index, quicker to build and maintain.
- **Parallel query** — several CPU cores scanning different partitions at once.

**Hash partitioning** — Choose the piece by running the key through a *hash function* (a formula that scrambles a value into a number) and taking the remainder, so rows spread evenly. `MODULUS 4, REMAINDER 0` means "rows whose hash divided by 4 leaves remainder 0". Four partitions, remainders 0-3.
- *Note:* the `CREATE TABLE orders PARTITION BY HASH (user_id);` line in the text omits the column list a real statement needs.

**Modulo (`%`)** — The remainder after division. `user_id % 4` is 0, 1, 2 or 3. 10 % 4 = 2 because 10 = 2×4 + 2. `==` means "is equal to" in many programming languages (a single `=` usually means "assign").

**Horizontal sharding** — Spreading rows across several database instances: `Shard 0: user_id % 4 == 0 → instance A`, and so on.

**Application-level routing (the little code box)** — The application itself picks the shard: `shard = user_id % num_shards` (compute remainder), `db_connection = shard_connections[shard]` (an *array/list lookup*: square brackets pick the item at that position), `db_connection.execute(query)` (run the query there).

**Problems of sharding** —
- *Cross-shard query:* a question needing data from many shards must ask every shard and merge the answers.
- *Cross-shard transaction:* debiting one shard and crediting another cannot be a single ACID transaction without **distributed 2PC (Two-Phase Commit)**, a slow protocol where a coordinator asks all participants "can you commit?" and, if all say yes, tells them "commit". *(Chapter 8 covers it.)*
- *Rebalancing:* adding a shard means physically moving data.
- *Migration on all shards:* every schema change must be run on each one.
- *Global sequence:* an *auto-increment ID* (a counter that gives each new row the next number) is separate on each shard, so numbers collide. Fix: **UUID** (Universally Unique Identifier, a 128-bit random-looking ID) or **ULID** (a UUID-like ID that also sorts by time).

**Shard key** — The column used to decide which shard a row goes to. Choose it carefully.
- *Bad:* shard by `order_status` — most new orders are "pending", so one shard receives all the writes.
- *Good:* shard by `user_id` — traffic spreads (if users behave similarly).
- **Hot shard** — one shard getting disproportionate traffic. **Cardinality** — how many distinct values a column has; low cardinality (few values) makes a poor shard key.
- **Consistent hashing / virtual nodes** — A scheme where servers and keys are both placed on an imaginary circle and each key belongs to the next server clockwise; adding a server moves only a small fraction of keys. *Virtual nodes* give each server many positions on the circle so load is even. *Note:* it eases rebalancing, but it does not by itself fix a poor key choice.

**Citus** — An *extension* (add-on module) for PostgreSQL that makes several PostgreSQL machines act like one sharded database. `SELECT create_distributed_table('orders', 'user_id');` tells Citus to spread the `orders` table across nodes using `user_id`; queries are routed automatically and cross-shard queries are gathered and combined.

**Vertical scale first** — Try making one machine bigger and use in-instance partitioning before the much harder step of multiple machines.

</details>

When a single PostgreSQL instance cannot handle the data volume or write rate, partition the data across multiple instances.

#### Table Partitioning (Vertical Scale First)

PostgreSQL native table partitioning — partition one table into child tables on the same instance:

```sql
-- Range partitioning by date:
CREATE TABLE orders (
    id BIGINT,
    user_id BIGINT,
    created_at TIMESTAMPTZ,
    status TEXT,
    total NUMERIC
) PARTITION BY RANGE (created_at);

CREATE TABLE orders_2024_01 PARTITION OF orders
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');
CREATE TABLE orders_2024_02 PARTITION OF orders
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');
-- ... and so on

-- Benefits:
-- Query pruning: WHERE created_at > '2024-01-01' → only scans relevant partitions
-- Dropping old data: DROP TABLE orders_2023_01 (instant, no VACUUM needed)
-- Index per partition: smaller indexes, faster maintenance
-- Parallel query across partitions

-- Hash partitioning (distribute writes evenly):
CREATE TABLE orders PARTITION BY HASH (user_id);
CREATE TABLE orders_0 PARTITION OF orders FOR VALUES WITH (MODULUS 4, REMAINDER 0);
CREATE TABLE orders_1 PARTITION OF orders FOR VALUES WITH (MODULUS 4, REMAINDER 1);
CREATE TABLE orders_2 PARTITION OF orders FOR VALUES WITH (MODULUS 4, REMAINDER 2);
CREATE TABLE orders_3 PARTITION OF orders FOR VALUES WITH (MODULUS 4, REMAINDER 3);
```

#### Horizontal Sharding (Multiple PostgreSQL Instances)

When one instance is genuinely insufficient, shard across multiple databases:

```
Sharding by user_id:
  Shard 0: users where user_id % 4 == 0  → PostgreSQL instance A
  Shard 1: users where user_id % 4 == 1  → PostgreSQL instance B
  Shard 2: users where user_id % 4 == 2  → PostgreSQL instance C
  Shard 3: users where user_id % 4 == 3  → PostgreSQL instance D

Routing (application-level):
  shard = user_id % num_shards
  db_connection = shard_connections[shard]
  db_connection.execute(query)

Problems introduced by sharding:
  1. Cross-shard queries: "show all pending orders" → must query all shards + merge
  2. Cross-shard transactions: debit user on shard 0, credit user on shard 1
     → no ACID without distributed 2PC (see Chapter 8)
  3. Shard rebalancing: adding a 5th shard requires moving data → complex
  4. Schema migrations: must run on all shards in sequence
  5. Global sequences: auto-increment IDs are per-shard → ULIDs or UUID instead

Sharding keys must be chosen wisely:
  BAD: shard by order_status → "pending" shard gets all writes (hot shard)
  GOOD: shard by user_id → writes spread evenly (assuming even user distribution)
  
  Hot shard: one shard receives disproportionate traffic
  → Usually means shard key has low cardinality or hot users
  → Fix: consistent hashing (not modulo) + virtual nodes
```

**Citus — PostgreSQL horizontal scaling:**
Citus is a PostgreSQL extension that provides transparent sharding across multiple PostgreSQL nodes. Queries are routed automatically; cross-shard queries are distributed and merged.

```sql
-- Citus: distribute a table across nodes
SELECT create_distributed_table('orders', 'user_id');
-- Citus: all queries to orders are automatically routed to the right shard
-- Cross-shard queries: Citus distributes and aggregates
```

### 9. Common SQL Performance Anti-Patterns

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Anti-pattern** — A common habit that looks sensible but causes trouble.

**N+1 query problem** — One query fetches N rows; then the code runs N more queries, one per row. 1 + 100 = 101 queries. Each query has a fixed cost (network trip, parsing), so at 10 ms per query it takes about a second instead of one 10 ms query.
- *Code explained:* `users = db.query("SELECT * FROM users LIMIT 100")` stores the first 100 users in a variable `users`. `*` means all columns; `LIMIT 100` caps the rows. `for user in users:` repeats the indented lines once per user. The `?` in `WHERE user_id = ?` is a *placeholder*: a slot filled in with the value `user.id`, safer and faster than pasting text into the query.
- **`LEFT JOIN orders o ON o.user_id = u.id`** — attach each user's orders; `LEFT` keeps users even if they have none. `u` and `o` are short nicknames (*aliases*) for the tables, and `u.*` means "all columns of u". `WHERE u.id IN (SELECT id FROM users LIMIT 100)` limits to those 100 users using a *subquery*.
- **Batch fetch** — one query for all orders at once: `user_ids = [u.id for u in users]` (a *list comprehension*, building a list of ids), `WHERE user_id = ANY(?)` ("matches any id in the list"), then `.group_by(lambda o: o.user_id)` sorts results into buckets per user (`lambda` is a tiny unnamed function). Total: 2 queries regardless of N.
- **ORM (Object-Relational Mapper)** — a library that lets you work with database rows as normal objects in your language; it often hides N+1 problems because it generates the queries for you.

**Foreign key without an index** — `user_id BIGINT REFERENCES users(id)` declares the foreign key. PostgreSQL does *not* automatically index the referencing column. `id BIGINT PRIMARY KEY` is the column that uniquely identifies each row (it *is* indexed automatically). Every JOIN on `orders.user_id` then does a **SeqScan (sequential scan)**, which is the same as a full table scan.
- **Detection query** — it looks in `information_schema` (a standard set of built-in tables describing the database) for foreign keys; `LEFT JOIN pg_indexes ... WHERE pi.indexname IS NULL` keeps only those without a matching index; `LIKE '%' || kcu.column_name || '%'` is a text-pattern match where `%` means "anything" and `||` joins text; `tc`, `kcu`, `pi` are aliases. *(`IS NULL` explained fully in "5. Zero-Downtime Schema Migrations" above)*

**Implicit type conversion** — Data types: BIGINT is a number, TEXT is text. If a query compares a number column with a text value, the database may *convert* each row's value before comparing (a *cast*, written `::text`), and a normal index on the raw number cannot help, so it scans everything. `EXPLAIN` shows the plan; `Filter: ((user_id)::text = '12345'::text)` reveals the hidden conversion. Fix: pass a number (`12345`), e.g. in Java `preparedStatement.setLong(1, userId)` rather than `setString(...)`.
- *Note:* with a plain quoted literal like `'12345'` against a BIGINT column, PostgreSQL normally treats the literal as a number and still uses the index. The problem described mostly appears when the parameter is truly typed as text, or the column is text and you pass a number. The lesson (keep types matching) still holds.

**`SELECT *` in OLTP queries** — *OLTP (Online Transaction Processing)* means many small, fast requests from live users (the opposite of big reports). Using `*` fetches every column (50 here) even if you need three, wasting network, memory and *serialization* (turning rows into a format to send).
- **Covering index** — an index that contains all the columns a query needs, so the database never has to visit the table itself. Written as an index on `(user_id, order_id, status, total)`.
- **Index-only scan / heap fetch** — With a covering index the database answers from the index alone. The *heap* is PostgreSQL's name for the main table storage; a *heap fetch* is the extra trip to it.
- **Projection** — choosing only the columns you need. *Project at the DB level* means list the columns in `SELECT`.

</details>

#### N+1 Queries
```
Code:
  users = db.query("SELECT * FROM users LIMIT 100")
  for user in users:
      orders = db.query("SELECT * FROM orders WHERE user_id = ?", user.id)

SQL executed: 1 (for users) + 100 (one per user) = 101 queries
At 1ms/query: 101ms. At 10ms/query (production): 1,010ms.

Fix: JOIN or subquery:
  SELECT u.*, o.*
  FROM users u
  LEFT JOIN orders o ON o.user_id = u.id
  WHERE u.id IN (SELECT id FROM users LIMIT 100)
  → 1 query, same result, 10ms

Or: batch fetch:
  users = db.query("SELECT * FROM users LIMIT 100")
  user_ids = [u.id for u in users]
  orders_by_user = db.query("SELECT * FROM orders WHERE user_id = ANY(?)", user_ids)
    .group_by(lambda o: o.user_id)
  → 2 queries total regardless of N
```

#### Missing Index on Foreign Key
```sql
-- Every table with a foreign key should have an index on the FK column:
CREATE TABLE orders (
    id BIGINT PRIMARY KEY,
    user_id BIGINT REFERENCES users(id)  -- FK declared...
);
-- BUT: PostgreSQL does NOT automatically create an index on user_id!
-- Every JOIN from orders to users ON orders.user_id = users.id:
--   → SeqScan on orders (no index on user_id)
--   → For 1M orders: 1M rows scanned per lookup

-- Fix:
CREATE INDEX CONCURRENTLY idx_orders_user_id ON orders(user_id);

-- Detect missing FK indexes:
SELECT tc.table_name, kcu.column_name
FROM information_schema.table_constraints tc
JOIN information_schema.key_column_usage kcu
  ON tc.constraint_name = kcu.constraint_name
LEFT JOIN pg_indexes pi
  ON pi.tablename = tc.table_name AND pi.indexdef LIKE '%' || kcu.column_name || '%'
WHERE tc.constraint_type = 'FOREIGN KEY'
  AND pi.indexname IS NULL;
```

#### Implicit Type Conversion Killing Indexes
```sql
-- Schema: user_id is BIGINT
-- Query: WHERE user_id = '12345'  (string literal)

-- PostgreSQL must cast '12345'::TEXT to BIGINT for every row comparison
-- Result: no index can be used → SeqScan

-- EXPLAIN shows: Filter: ((user_id)::text = '12345'::text) -- implicit cast
-- Fix: use the correct type in the query: WHERE user_id = 12345 (no quotes)

-- In ORM: ensure parameter type matches column type
-- Java: preparedStatement.setLong(1, userId)  not  setString(1, userId.toString())
```

#### SELECT * in OLTP Queries
```sql
-- BAD: fetches all 50 columns even though only 3 are used
SELECT * FROM orders WHERE user_id = 123;

-- GOOD: covering index possible, fetches only needed columns
SELECT order_id, status, total FROM orders WHERE user_id = 123;
-- With index (user_id, order_id, status, total): index-only scan, no heap fetch

-- GOOD: projecting at the DB level reduces network transfer + serialization cost
```

---

## Step-by-Step Execution

### Diagnosing a Slow Query in Production

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Symptom / diagnosis** — A *symptom* is what you observe (pages slow). *Diagnosis* is finding the cause.

**p99 latency / ms** — The slowest-1% response time, here 8,000 ms = 8 seconds. *(explained fully in "Importance" above)*

**`GET /orders?userId=789`** — A web request. `GET` is the HTTP method for "fetch data"; `/orders` is the address of the *endpoint* (a named function the server offers); `?userId=789` is a *query string* supplying an input value. The application turns it into the SQL query below.

**`pg_stat_activity`** — A built-in PostgreSQL view listing every connection and what it is doing now. `pid` is the process id, `query_start` is when its current query began, `state` shows `active` or `idle`. `now() - query_start AS duration` computes how long it has been running; `interval '2 seconds'` is a time-span literal; `state != 'idle'` means "not idle" (`!=` is "not equal").

**`ORDER BY created_at DESC LIMIT 25`** — Sort newest first (`DESC` = descending) and return only 25 rows.

**`EXPLAIN ANALYZE`** — A command that shows *how* the database ran a query: its *plan* (the route it chose) and the real timings. `BUFFERS` adds counts of data pages read; `FORMAT TEXT` is just the output style.

**Reading the plan**
- **Seq Scan** — read every row of the table (full table scan).
- **cost=0.00..245832.00** — the planner's guess of work in made-up units; first number = startup, second = total. **rows** = estimated rows returned; **width** = average row size in bytes.
- **Filter / Rows Removed by Filter** — rows read and thrown away because they did not match: 4,999,983 discarded to find 17.
- **Buffers: shared hit=1234 read=97654** — *hit* = pages found in memory (fast); *read* = pages fetched from disk (slow). A *page* is an 8 KB chunk, the unit the database reads. KB = kilobyte = about a thousand bytes.
- **M / 5M** — million: 5,000,000 rows.

**Existing indexes** — `SELECT indexname, indexdef FROM pg_indexes WHERE tablename='orders';` lists indexes. Only the primary key index exists (`idx_orders_pkey`); none on `user_id`.

**The fix** — `CREATE INDEX CONCURRENTLY idx_orders_user_id_created ON orders(user_id, created_at DESC);` builds a *composite* (multi-column) index: sorted by user, then newest first within each user. *(CONCURRENTLY explained fully in "5. Zero-Downtime Schema Migrations" above)*

**Index Scan / Index Cond** — The plan now uses the index, jumping straight to user 789's rows. 4 buffer reads vs 97,654.

**9,864× improvement** — 7,891 ms ÷ 0.8 ms ≈ 9,864 times faster. (`×` after a number means "times".)

</details>

```
Symptom: p99 latency for GET /orders?userId=789 spikes to 8,000ms.

Step 1: Find slow queries
  SELECT pid, now() - pg_stat_activity.query_start AS duration, query
  FROM pg_stat_activity
  WHERE (now() - pg_stat_activity.query_start) > interval '2 seconds'
  AND state != 'idle';
  
  → Query found: SELECT * FROM orders WHERE user_id=789 ORDER BY created_at DESC LIMIT 25
  → Duration: 7,891ms (running)

Step 2: EXPLAIN ANALYZE
  EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
  SELECT * FROM orders WHERE user_id=789 ORDER BY created_at DESC LIMIT 25;
  
  → Seq Scan on orders  (cost=0.00..245832.00 rows=1 width=892)
      Filter: (user_id = 789)
      Rows Removed by Filter: 4,999,983
      Buffers: shared hit=1234 read=97654
  → Total rows: 5,000,000. Filter scanned all 5M rows to find 17 rows.
  
  Diagnosis: FULL TABLE SCAN. No index on user_id.

Step 3: Check existing indexes
  SELECT indexname, indexdef FROM pg_indexes WHERE tablename='orders';
  → Only: idx_orders_pkey (on id). No index on user_id. Confirmed.

Step 4: Create index (online, no downtime)
  CREATE INDEX CONCURRENTLY idx_orders_user_id_created
  ON orders(user_id, created_at DESC);
  
  -- Takes 4 minutes on 5M rows, no blocking.

Step 5: Re-run EXPLAIN ANALYZE
  → Index Scan using idx_orders_user_id_created (cost=0.56..89.23 rows=25 width=892)
      Index Cond: (user_id = 789)
      Buffers: shared hit=4
  → Total: 4 buffer reads (vs 97,654 reads before). 
  → Query time: 0.8ms (vs 7,891ms). 9,864× improvement.
```

---

## Deep Dive

### PostgreSQL MVCC and VACUUM Internals

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Internals** — How something works inside, beyond how you use it.

**MVCC (Multi-Version Concurrency Control)** — Keeping several versions of each row so readers and writers do not block each other. *(explained fully in "Prerequisites" above)*

**Transaction ID (TXID)** — A number PostgreSQL gives to each transaction that writes, increasing over time. It is used to decide which row versions each transaction may see.

**`xmin` / `xmax`** — Hidden columns on every row version: `xmin` = the TXID that created it, `xmax` = the TXID that deleted or replaced it. A transaction compares these with its snapshot to decide visibility.

**Dead tuple** — *Tuple* is the formal word for a row version. A *dead tuple* is an old version nobody can see any more. They pile up and waste space (called *bloat*) until cleaned.

**VACUUM** — The clean-up job: marks dead tuples' space reusable; updates the *free space map* (a note of where room is available) and the *visibility map* (a note of which pages contain only rows visible to everyone, which lets index-only scans skip visiting the table); and *freezes* old rows (see below). **Autovacuum** is the background process that runs VACUUM automatically.

**32-bit / 2^32 / 2^31** — A *bit* is a 0 or 1; a 32-bit number has 32 of them, so it can hold 2³² = 4,294,967,296 different values (about 4 billion). 2³¹ is half of that, about 2.1 billion. (`^` means "to the power of".)

**Modular arithmetic / wraparound** — IDs live on a *circle*: after the maximum comes zero again, like a clock going from 12 to 1. PostgreSQL decides if a row is "in the past" or "in the future" by checking whether it is within half the circle (2³¹ ≈ 2 billion) behind or ahead.

**Frozen** — A special mark on an old row meaning "this is so old it is visible to everyone forever", so its TXID no longer matters. **Reserved IDs 0-2** are special values (invalid, bootstrap, frozen).

**Transaction ID wraparound** — If a database consumes about 2 billion transaction numbers without freezing old rows, the circle comparison flips and every old row looks like it is in the *future*, so becomes invisible. To prevent data loss PostgreSQL stops accepting writes.
- *Analogy:* a ticket machine that resets to 1 while the old tickets are still in people's hands.
- **`VACUUM FREEZE`** — vacuum that freezes rows. **Single-user mode** — starting the database in a special maintenance mode with only one connection, needed for emergency recovery. **Downtime** — the service is unavailable.
- **Sentry** — an error-tracking company; its 2015 outage is covered in the Real-World Example below.

**Monitoring query** — `age(datfrozenxid)` gives how many transactions old the oldest unfrozen data in a database is; `pg_database` lists databases; `current_setting('autovacuum_freeze_max_age')` reads a configuration value; `ORDER BY ... DESC` sorts largest first. Alerts: above 1.5 billion = act now; above 2 billion = emergency.

*Note:* the text says VACUUM "advances `xmin_horizon`". More precisely, VACUUM freezes old rows and advances `relfrozenxid` / `datfrozenxid`, the values that tell PostgreSQL how old its oldest unfrozen data is. Also, only transactions that write consume a TXID; read-only ones do not.

</details>

From Chapter 7: every row has `xmin` (transaction that created it) and `xmax` (transaction that deleted/updated it). Under MVCC, old row versions accumulate as "dead tuples."

**VACUUM's job:** Mark dead tuples as reusable, update the free space map, update visibility map (used for index-only scans), advance `xmin_horizon` so the transaction ID space doesn't wrap around.

**Transaction ID Wraparound — the most dangerous PostgreSQL failure mode:**
```
PostgreSQL uses 32-bit transaction IDs (TXIDs).
Max TXID: 2^32 = 4,294,967,296 (~4 billion)

PostgreSQL reserves IDs 0-2 (frozen) and uses modular arithmetic for age.
A row is "in the future" if its TXID is more than 2^31 (~2B) transactions ahead.

When TXID approaches the max:
  PostgreSQL starts warning: "WARNING: database must be vacuumed within N transactions"
  
  If VACUUM is not run and TXID wraps around:
  ALL existing rows appear to be "in the future" → invisible to queries
  Database enters a "transaction ID exhausted" state
  ONLY recovery: run VACUUM FREEZE in emergency single-user mode
  = FULL DOWNTIME for potentially hours on large databases

This has happened in production (Sentry, 2015: ~12 hours downtime).

Prevention:
  autovacuum: never disable it. Monitor:
  SELECT datname, age(datfrozenxid), current_setting('autovacuum_freeze_max_age')
  FROM pg_database
  ORDER BY age(datfrozenxid) DESC;
  
  Alert: if age > 1.5 billion → run manual VACUUM FREEZE ANALYZE immediately
  Alert: if age > 2 billion → emergency (database will go down soon)
```

### PostgreSQL Configuration for OLTP (Quick Reference)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Configuration** — Settings that control how a program behaves. PostgreSQL reads them from a file called `postgresql.conf`, written as `name = value` lines; `--` starts a comment.

**Tuning** — Adjusting settings to fit your hardware and workload.

**OLTP (Online Transaction Processing)** — Many small, quick transactions from live users. *(explained fully in "9. Common SQL Performance Anti-Patterns" above)*

**RAM / buffer pool / NVMe SSD** — *RAM* is the computer's fast working memory (64 GB here). The *buffer pool* is the part of it the database uses to cache data pages. *NVMe SSD* is a very fast disk. *(explained in "Prerequisites" and "6. Connection Pooling" above)*

**Settings, one by one**
- `shared_buffers = 16GB` — size of the database's own cache; about 25% of RAM is a common rule of thumb.
- `effective_cache_size = 48GB` — a *hint* telling the planner how much total caching (database cache plus the operating system's) is probably available. It reserves nothing; it just influences plan choices.
- `work_mem = 64MB` — memory *per sort or hash operation* in a query. One query can use several; with many connections it multiplies. *(see Performance Considerations below)*
- `maintenance_work_mem = 2GB` — memory for maintenance jobs such as VACUUM and index builds.
- `wal_buffers = 64MB` — memory for log writes before they reach disk.
- `checkpoint_completion_target = 0.9` — a *checkpoint* is when the database flushes all changed memory pages to disk. This setting spreads the work over 90% of the time between checkpoints so there is no I/O storm. (*I/O* = input/output, reading and writing disk.)
- `max_wal_size = 4GB` — how large the log may grow before forcing a checkpoint.
- `max_connections = 200` — hard cap on connections (use PgBouncer in front).
- `effective_io_concurrency = 200` — how many disk requests the database may issue in parallel; NVMe drives handle many.
- `random_page_cost = 1.1` — the planner's cost for a "random" disk read relative to a sequential one. Old spinning disks: 4.0; NVMe: about 1.1. Lower makes the planner choose index scans more readily.
- `autovacuum = on` — never turn it off.
- `autovacuum_vacuum_scale_factor = 0.05` — run VACUUM when 5% of a table is dead rows (default is 20%, which is too lazy for big tables).
- `autovacuum_analyze_scale_factor = 0.02` — refresh planner statistics when 2% of rows changed. *(ANALYZE explained fully in "Query Planning — Why `ANALYZE` Matters" below)*
- `log_min_duration_statement = 200ms` — write any query slower than 200 ms to the log.
- `log_lock_waits = on` — log when a query waits for a lock.
- `track_io_timing = on` — measure disk time so `EXPLAIN ANALYZE` can show it.

**GB / MB** — gigabytes / megabytes of memory.

*Note:* `wal_buffers` is normally auto-set to about 1/32 of `shared_buffers`, capped at 16 MB, so 64 MB is unusually large; treat the numbers as an example, not a recommendation.

</details>

```sql
-- postgresql.conf: tuning for OLTP on a 64GB RAM, NVMe SSD server

shared_buffers = 16GB              -- 25% of RAM (for buffer pool)
effective_cache_size = 48GB        -- hint to planner (shared_buffers + OS page cache)
work_mem = 64MB                    -- memory per sort/hash operation (× connections)
maintenance_work_mem = 2GB         -- memory for VACUUM, CREATE INDEX

wal_buffers = 64MB                 -- WAL buffer (auto-sized to shared_buffers/32)
checkpoint_completion_target = 0.9 -- spread checkpoints over 90% of checkpoint interval
max_wal_size = 4GB                 -- max WAL before forcing a checkpoint

max_connections = 200              -- hard limit (use PgBouncer in front)
effective_io_concurrency = 200     -- for NVMe SSDs (parallel I/O requests)
random_page_cost = 1.1             -- NVMe SSD (vs 4.0 default for HDD)
                                   -- lower value: planner prefers index scans

autovacuum = on                    -- NEVER turn off
autovacuum_vacuum_scale_factor = 0.05  -- VACUUM when 5% of table is dead (not 20%)
autovacuum_analyze_scale_factor = 0.02 -- ANALYZE when 2% of table changed

log_min_duration_statement = 200ms -- log slow queries (>200ms)
log_lock_waits = on                -- log lock wait events
track_io_timing = on               -- I/O timing for EXPLAIN ANALYZE
```

---

## Real-World Example

### The Sentry TXID Wraparound Incident (2015)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Sentry** — A company whose product collects and organises error reports from other companies' software, so developers can see what is crashing. Its service depends heavily on a PostgreSQL database.

**Incident / outage / production** — An *incident* is an event where a live service breaks and engineers must respond; an *outage* is when users cannot use it; *production* is the real live system. *(explained fully in "Importance" and "Why This Matters" above)*

**TXID wraparound** — PostgreSQL numbers its write-transactions with a 32-bit counter. If old rows are not "frozen" in time, the counter effectively laps itself and old data would look like it is in the future, so PostgreSQL stops accepting writes to protect it. *(explained fully in "PostgreSQL MVCC and VACUUM Internals" above)*

**Autovacuum** — The background clean-up and freezing process that PostgreSQL runs automatically. In Sentry's case it was *configured* but too slow for how fast they were writing, so it never caught up. *Write rate* = number of changes per second.

**TXID age** — How many transactions have passed since the oldest unfrozen data was last frozen. It grows constantly and only falls when VACUUM freezes rows. At about 2 billion PostgreSQL refuses new transactions.

**"Database is not accepting commands to avoid wraparound data loss"** — The actual error message PostgreSQL prints when it has reached the safety limit and goes read-only/stops writes.

**Replica serving read-only traffic** — A standby copy (see "7. Read Replicas") continued answering read requests, so the service was partly alive but could not save anything new.

**`VACUUM FREEZE` on all tables** — The repair: freeze every old row. It had to scan all data, which took ~12 hours.

**Root cause** — The deepest underlying reason (not just the visible trigger). Here: *no alert* was set on TXID age.

**Monitoring / alert / on-call** — *Monitoring* means watching metrics continuously. An *alert* pages a human when a metric crosses a threshold. *Oncall* (on-call) is the engineer currently responsible for responding. The warnings were written in logs but not "surfaced" (made visible) to the on-call person, so nobody noticed.

**Alert query** — 
- `datname` = database name; `age(datfrozenxid)` = TXID age; `AS txid_age` nicknames the column.
- `2000000000 - age(datfrozenxid) AS transactions_until_shutdown` = how many transactions are left before the danger point (2,000,000,000 is two billion).
- `WHERE datname NOT IN ('template0', 'template1')` — skips two special template databases PostgreSQL uses to make new databases.
- `ORDER BY ... DESC` — worst first. Alert if the result exceeds 1.5 billion.

**Prevention** — Actions taken beforehand to make the incident impossible: here, monitoring and keeping autovacuum fast enough.

</details>

Sentry (error tracking service) experienced a production outage caused by PostgreSQL transaction ID wraparound.

**Timeline:**
- Autovacuum was configured but running too slowly for their write rate.
- TXID age grew steadily over months.
- At ~2 billion TXID age, PostgreSQL began refusing new transactions: "database is not accepting commands to avoid wraparound data loss."
- Sentry went down. The database was serving read-only traffic from a replica.
- Recovery: VACUUM FREEZE on all tables — took ~12 hours.

**Root cause monitoring failure:** No alert was configured for `age(datfrozenxid)`. The warning logs were present but not surfaced to oncall.

**Prevention:**
```sql
-- Alert query (run in monitoring, alert if result > 1.5 billion):
SELECT datname,
       age(datfrozenxid) AS txid_age,
       2000000000 - age(datfrozenxid) AS transactions_until_shutdown
FROM pg_database
WHERE datname NOT IN ('template0', 'template1')
ORDER BY age(datfrozenxid) DESC;
```

---

## Failure Scenarios

### Scenario 1: Long Transaction Causes Lock Queue Cascade

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure scenario** — A walkthrough of a realistic way a system breaks, so you can recognise and prevent it.

**Timeline with `11:00 AM`** — Times show the order of events. Read them top to bottom.

**DBA (Database Administrator)** — A person responsible for running and looking after databases.

**Data quality check** — A query to verify data is clean; here `SELECT COUNT(*) FROM orders WHERE status='pending';` counts pending orders. `BEGIN;` opened a transaction that the analyst never closed.

**Idle (idle in transaction)** — Connected and holding an open transaction but doing nothing. Dangerous because it still holds its locks. The `SELECT` took a light lock called **ACCESS SHARE** on `orders`, which it keeps until the transaction ends. *(lock modes explained fully in "4. Locking — Explicit and Implicit" above)*

**Migration** — `ALTER TABLE orders ADD COLUMN notes TEXT DEFAULT '';` adds a text column whose default value is an empty string (`''`). *(schema migration explained fully in "Importance" above)* It needs the strongest lock, **ACCESS EXCLUSIVE**, which conflicts with every other lock, even the idle SELECT's ACCESS SHARE. So the migration *waits*.

**Lock queue** — PostgreSQL serves lock requests in order. Because the migration is waiting at the front, every *new* query on `orders`, even a simple read, lines up *behind it*. 500+ connections pile up. This is the cascade.
- *Analogy:* one person at the front of a single checkout line refuses to move; everyone behind them waits too, even if they only wanted to ask a quick question.

**Session ends → rolled back** — When the DBA's terminal closed, the connection dropped and PostgreSQL automatically rolled back the open transaction, releasing the lock.

**Thundering herd** — When the lock freed, the migration ran, then all the queued queries were released at once, hitting the database simultaneously and causing a second failure. *(explained fully in "4. Locking — Explicit and Implicit" above)*

**100× normal** — One hundred times the usual load.

**Root cause** — An idle transaction left open for 15 minutes.

**Prevention settings**
- **`idle_in_transaction_session_timeout = '5 min'`** — PostgreSQL setting that automatically ends any session left idle inside a transaction for more than 5 minutes.
- **`lock_timeout = '5s'`** — a migration will give up (error out) if it cannot get its lock within 5 seconds instead of making everyone else wait. *Fail fast* means to give up quickly and loudly instead of hanging.
- **Monitoring query** — `SELECT * FROM pg_stat_activity WHERE state='idle in transaction'` lists such sessions (`pg_stat_activity` explained in "Diagnosing a Slow Query in Production" above); alert when one has been idle over 2 minutes.

*Note:* the `DEFAULT ''` part of this ALTER TABLE is quick in modern PostgreSQL (version 11 and later) but the statement still needs the brief ACCESS EXCLUSIVE lock, so the queue effect described here is real.

</details>

```
11:00 AM: DBA runs a data quality check:
  BEGIN;
  SELECT COUNT(*) FROM orders WHERE status='pending';
  -- Analyst gets distracted. Transaction left open. Idle.

11:15 AM: Scheduled migration runs:
  ALTER TABLE orders ADD COLUMN notes TEXT DEFAULT '';
  -- Requests ACCESS EXCLUSIVE lock on orders table.
  -- But: DBA's transaction holds ACCESS SHARE lock.
  -- Migration BLOCKS waiting for DBA's lock to release.

11:15 AM onward: Every new query to the orders table:
  "SELECT * FROM orders WHERE..." → blocks (queued behind the ALTER TABLE lock request)
  Even reads block (ACCESS EXCLUSIVE conflicts with ACCESS SHARE).
  500+ connections queue up waiting.

11:20 AM: DBA's terminal is closed (session ends → transaction rolled back).
  Migration proceeds: ALTER TABLE → acquires lock → runs → releases.
  500+ queued queries all release simultaneously → thundering herd.
  Database load spikes to 100× normal. Secondary cascading failure.

Root cause: Idle transaction held lock for 15 minutes.

Prevention:
  1. idle_in_transaction_session_timeout = '5 min' in postgresql.conf
     (automatically terminates sessions idle in transaction > 5 minutes)
  2. lock_timeout = '5s' on migration scripts
     (fail fast if can't acquire lock in 5s, rather than blocking indefinitely)
  3. Monitor: SELECT * FROM pg_stat_activity WHERE state='idle in transaction'
     → alert if any session idle in transaction > 2 minutes
```

### Scenario 2: Write Skew Causing Double Discount

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Write skew** — Two transactions each check a rule using what they read, both see it is fine, and both write, so together they break it. *(explained fully in "2. Transaction Anomalies" above)* Here, it is "a user can use at most one coupon per order".

**Coupon / promotional code** — A code giving a discount. *Double discount* = the customer gets two discounts the business never intended.

**Race condition** — A bug where the result depends on the exact timing of two things happening nearly together. The two requests race, and whoever is faster changes the outcome.
- *Analogy:* two people booking the last seat on a flight at the same instant; both pages say "available".

**Python code** — 
- **`def apply_coupon(user_id, order_id, coupon_code):`** — defines a *function* (a named, reusable piece of code) with three *parameters* (inputs).
- **`#`** — starts a comment in Python.
- **`existing = db.query("SELECT id FROM order_coupons WHERE order_id=?", order_id)`** — runs a query asking for coupons already on this order and stores the result in `existing`. `db` is the database object; `?` is a placeholder filled by `order_id`.
- **`if existing: raise ValueError("Coupon already applied")`** — `if` runs the next line only when the condition is true (a non-empty result counts as true). `raise` throws an *error* (stops normal flow and signals a problem); `ValueError` is a built-in kind of error.
- **`db.execute("INSERT INTO order_coupons (order_id, coupon_code) VALUES (?,?)", ...)`** — adds a row recording the coupon.

**READ COMMITTED, no explicit locking** — Each statement only sees committed data, and the code takes no locks. That leaves a gap between the `SELECT` and the `INSERT`.

**Walk-through** — T1 and T2 both run the SELECT before either commits, both see no coupon, both insert. Result: two rows, "SAVE10" and "SAVE20" for order 123.

**Fix 1 — unique constraint** — `ALTER TABLE order_coupons ADD CONSTRAINT one_coupon_per_order UNIQUE (order_id);` tells the database "no two rows may share an `order_id`". The second insert fails with a *unique violation* error, which the application handles gracefully (shows a friendly message). The *best* fix because the database itself enforces the rule, however many app servers exist.

**Fix 2 — `SELECT ... FOR UPDATE`** — Lock the parent `orders` row first. The second request must wait until the first commits, then sees the coupon. *(explained fully in "4. Locking — Explicit and Implicit" above)*

**Fix 3 — SERIALIZABLE** — Run under the strongest level; SSI detects the conflict and aborts one transaction, which the application retries. *(explained fully in "3. Serializable Snapshot Isolation (SSI)" above)*

**Business loss** — The money the company loses from the mistake.

</details>

```
Constraint: a user can use at most one promotional coupon per order.

Code (READ COMMITTED, no explicit locking):
  def apply_coupon(user_id, order_id, coupon_code):
      # Check if user already has a coupon on this order
      existing = db.query("SELECT id FROM order_coupons WHERE order_id=?", order_id)
      if existing:
          raise ValueError("Coupon already applied")
      # Apply the coupon
      db.execute("INSERT INTO order_coupons (order_id, coupon_code) VALUES (?,?)",
                 order_id, coupon_code)

Two concurrent requests (race condition):
  T1: SELECT → no coupons → INSERT coupon "SAVE10"
  T2: SELECT → no coupons (reads before T1 commits) → INSERT coupon "SAVE20"
  Both commit successfully.
  order_coupons: {order_id=123, coupon="SAVE10"}, {order_id=123, coupon="SAVE20"}
  User gets both discounts. Business loss.

Fix 1: Unique constraint (let DB enforce invariant):
  ALTER TABLE order_coupons ADD CONSTRAINT one_coupon_per_order UNIQUE (order_id);
  → T2's INSERT → unique violation → application handles gracefully.
  
Fix 2: SELECT FOR UPDATE (pessimistic lock):
  existing = db.query(
    "SELECT id FROM orders WHERE id=? FOR UPDATE", order_id)
  -- Locks the order row. T2 blocks on the FOR UPDATE until T1 commits.
  -- T2 then reads and finds the coupon already applied.
  
Fix 3: SERIALIZABLE isolation:
  BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
  -- SSI detects the write skew → aborts one transaction → application retries.
```

---

## Performance Considerations

### Query Planning — Why `ANALYZE` Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Query planner / execution plan** — SQL says *what* you want, not *how* to get it. The *planner* is the part of the database that picks the method (the *plan*), for example "use this index" or "read everything".
- *Analogy:* a GPS choosing a route; it needs correct maps to choose well.

**Statistics** — Summary facts the planner keeps about each table: how many rows, how many distinct values per column, which values are most common, how they are distributed. The planner uses them to *estimate* how many rows a query will return.

**`ANALYZE`** — The command that refreshes those statistics by sampling the table. It also runs automatically as part of *autovacuum*, the background maintenance process. `ANALYZE orders;` does it for one table.

**Seq Scan vs Index Scan** — *Seq(uential) Scan* reads every row; *Index Scan* jumps via an index. The planner picks by comparing estimated costs. If it thinks "1,000 of 5 million rows match" it may judge a scan acceptable; if it knows only 17 match, the index is clearly better.
- *Example:* stale statistics lead to the wrong choice, like a GPS using last year's map.

**5M rows / 0.0003%** — Five million rows. 17 out of 5,000,000 is 0.00034%, a tiny share. (% = per hundred.)

**`pg_statistic` / `pg_stats`** — The internal table where statistics are stored, and a readable view of it. Columns shown: `attname` (column name), `n_distinct` (how many different values), `most_common_vals` (the most frequent values), `correlation`.
- **Histogram** — a summary of how values are spread, split into buckets.
- **Correlation** — how closely the physical order of rows on disk matches the sorted order of the column. 1.0 = perfectly in order, so an index scan reads neighbouring pages (cheap). Near 0 = random, each row may need a different page (costlier).

**Bulk import** — Loading lots of data at once. Statistics are stale until you run `ANALYZE` again, so run it manually afterwards.

</details>

```
PostgreSQL query planner uses statistics to choose execution plans.
Statistics are updated by ANALYZE (run as part of AUTOVACUUM).

Table: orders (5M rows)
  Before ANALYZE:
    Planner estimates: 1,000 rows matching user_id=789
    Chooses: Seq Scan (estimates it's cheaper than index for "1,000 rows out of 5M")
    
  After ANALYZE:
    Actual: user 789 has 17 orders (0.0003% of table)
    Planner estimates: 17 rows
    Chooses: Index Scan (correct choice for 17 rows)

Statistics:
  pg_statistic: per-column statistics (distinct values, most common values, histogram)
  pg_stats: human-readable view of pg_statistic

Forcing ANALYZE after bulk import:
  ANALYZE orders;  -- update statistics for the table

Checking statistics quality:
  SELECT attname, n_distinct, correlation, most_common_vals
  FROM pg_stats
  WHERE tablename='orders' AND attname='user_id';
  
  correlation: 1.0 = perfectly sorted (index scan very cheap)
               0.0 = random order (index scan more expensive per row)
```

### The Cost of Transactions Per Second

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**TPS (Transactions Per Second)** — How many transactions the database completes each second; a measure of throughput. "100,000+ TPS" means a hundred thousand per second.

**Per core** — Per one CPU worker. Throughput usually grows with the number of cores.

**Simple SELECT (from buffer pool)** — A read answered from the database's memory cache, very fast, because no disk is involved. *(buffer pool explained fully in "Prerequisites" above)*

**Simple INSERT with WAL `fsync`** — Adding a row requires writing the log and forcing it to physical disk (`fsync`) before confirming; waiting for the disk is the bottleneck. *(`fsync` and WAL explained fully in "1. ACID — Precisely Defined" above)* **Bottleneck** — the slowest step that limits the speed of everything.

**CPU bound** — Limited by processing power rather than disk or network; a complex query with many joins keeps the CPU busy.

**Group commit** — When many transactions commit at about the same moment, PostgreSQL can flush the log to disk *once* for all of them. That shares the cost, so the throughput rises even though each commit still takes about 1-5 ms.
- *Analogy:* a lift taking everyone waiting on a floor in one trip, rather than one passenger per trip. **Amortized** means the cost is spread across many.

**`work_mem` × connections** — `work_mem` is memory allowed for each sort/hash step inside a query. 64 MB × 200 connections × 2 sorts = 25,600 MB = about 25.6 GB, which can exceed the machine's RAM if all run at once. For live-user traffic use a smaller value (4-16 MB) and raise it only for analytics sessions (big reports).

**Latency vs throughput** — Latency = time per operation; throughput = operations per second. Group commit improves throughput without improving latency.

**Analytics sessions** — Connections that run big reports, which benefit from more memory per operation.

</details>

```
PostgreSQL OLTP throughput limits (per core, NVMe SSD):
  Simple SELECT (from buffer pool): 100,000+ TPS
  Simple INSERT with WAL fsync: 10,000-30,000 TPS (fsync is the bottleneck)
  Complex SELECT with index joins: 5,000-20,000 TPS (CPU bound)
  
With group commit (many concurrent sessions):
  Individual txn latency: 1-5ms (fsync)
  Throughput: 10,000+ TPS (fsync amortized across concurrent commits)
  
Memory: work_mem × max_connections × sort operations per query
  work_mem=64MB × 200 connections × 2 sort operations = 25.6GB
  → Can exceed physical RAM if many concurrent complex queries
  Solution: smaller work_mem for OLTP (4-16MB); larger work_mem for analytics sessions
```

---

## Trade-offs

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trade-off** — Every choice buys one benefit and costs something else. The table lists each decision, what you gain, and what you pay. *(table = a grid with rows and columns; Decision / Benefit / Cost are its three columns)*

**READ COMMITTED (default)** — Weaker isolation, so less waiting and fewer cancelled transactions (higher throughput), but non-repeatable reads and write skew can occur. *(explained fully in "Intuition" and "Mental Model" above)*

**SERIALIZABLE** — No anomalies, but transactions may be cancelled with a *serialization failure* and must be retried, plus ~10-20% overhead. *(explained fully in "3. Serializable Snapshot Isolation (SSI)" above)*

**Pessimistic locking (`FOR UPDATE`)** — Lock first. No retries needed, but others wait (less concurrency) and there is a risk of *deadlocks*: two transactions each holding a lock the other needs, so both wait forever, until the database notices and cancels one.
- *Analogy:* two people in a narrow corridor, each refusing to step back.

**Optimistic locking (version check)** — High concurrency because nobody waits, but the code must handle a conflict by retrying. *(explained fully in "2. Transaction Anomalies" above)*

**Large connection pool** — More simultaneous work *in theory*, but more memory per process and more *context switching* (the CPU repeatedly pausing one task for another), so it can be slower. *(explained fully in "6. Connection Pooling" above)*

**PgBouncer transaction pooling** — About 10× fewer real database connections, but features tied to one connection break: advisory locks, prepared statements, `LISTEN/NOTIFY`. *(explained fully in "6. Connection Pooling" above)*

**Synchronous vs asynchronous replication** — Synchronous: zero data loss, but if the standby fails, commits stall. Asynchronous: faster writes, but a failover can lose the newest changes ("up to seconds"). *(explained fully in "7. Read Replicas — Scaling Reads" above)*

**Horizontal sharding** — Nearly unlimited scale, but cross-shard queries are costly and there is no cross-shard ACID. *(explained fully in "8. Partitioning (Sharding)" above)*

**Table partitioning** — *Pruning* (skipping irrelevant pieces) and instant `DROP` of old data, but queries spanning many partitions are less efficient.

**Throughput / overhead / failover** — Throughput = operations per second; overhead = extra cost; failover = switching to a standby when the primary fails.

</details>

| Decision | Benefit | Cost |
|----------|---------|------|
| READ COMMITTED (default) | Higher throughput, fewer retries | Non-repeatable reads, write skew possible |
| SERIALIZABLE | No anomalies | Serialization failures require retries, ~10-20% overhead |
| Pessimistic locking (FOR UPDATE) | No retries needed | Reduces concurrency, risk of deadlocks |
| Optimistic locking (version check) | High concurrency | Retry logic required on conflict |
| Large connection pool | More concurrent operations | PostgreSQL process overhead, context switching |
| PgBouncer transaction pooling | 10× fewer PostgreSQL connections | Advisory locks, prepared statements, LISTEN/NOTIFY incompatible |
| Synchronous replication | Zero data loss | Standby failure stalls commits |
| Asynchronous replication | Better write throughput | Up to seconds of data loss on failover |
| Horizontal sharding | Unlimited scale | Cross-shard queries, no cross-shard ACID |
| Table partitioning | Pruning, fast DROP | Cross-partition queries less efficient |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production considerations** — Practical rules to follow when running the system for real users.

**`idle_in_transaction_session_timeout`** — Setting that automatically ends a session left idle inside an open transaction too long (5 minutes recommended), so it cannot hold locks forever. *(explained fully in "Scenario 1: Long Transaction Causes Lock Queue Cascade" above)*

**`lock_timeout` / DDL** — `SET lock_timeout = '5s'` before a *DDL* (structure-changing command like `ALTER TABLE`) makes it abort if it cannot get its lock in 5 seconds. Otherwise it queues and blocks everyone behind it. *(explained fully in "Scenario 1" and "4. Locking — Explicit and Implicit" above)*

**TXID age / `VACUUM FREEZE ANALYZE`** — Alert at 1.5 billion. The command freezes old rows *and* refreshes planner statistics. Never disable *autovacuum*. *(explained fully in "PostgreSQL MVCC and VACUUM Internals" above)*

**Pool sizing** — Total connections = `pool_size_per_app × num_app_instances` must be at most `max_connections - 10` (keep 10 slots for administrators). *(explained fully in "6. Connection Pooling" above)*

**Test on production-size data** — Run migrations on a staging copy restored from production. 100K rows (100,000) in 2 seconds → 10M rows (10,000,000) = 100× more, so about 200 seconds (the text says 20 minutes; the effect can be worse than linear because of memory and disk limits).

**`CREATE INDEX CONCURRENTLY` / `DROP INDEX CONCURRENTLY`** — Build or remove an index without blocking writes. *(explained fully in "5. Zero-Downtime Schema Migrations" above)*

**Staging environment** — A practice environment that mimics production. *(explained fully in "5. Zero-Downtime Schema Migrations" above)*

</details>

1. **Always run with `idle_in_transaction_session_timeout`.** Set to 5 minutes. An idle open transaction will block migrations and cause lock cascade failures. This setting automatically terminates them.
2. **Use `lock_timeout` on all migrations.** `SET lock_timeout = '5s'` before any DDL. If the lock can't be acquired in 5 seconds (another transaction is holding it), fail fast. Do not let migrations queue indefinitely while blocking all other queries.
3. **Monitor TXID age.** Alert at 1.5 billion. Run `VACUUM FREEZE ANALYZE` on large tables before age reaches 2 billion. Never disable autovacuum.
4. **Size connection pools conservatively.** Total connections = pool_size_per_app × num_app_instances must be ≤ `max_connections` - 10 (reserve for admin connections). Use PgBouncer to stay well under `max_connections`.
5. **Test migrations on production-size data.** A migration that takes 2 seconds on 100K rows takes 20 minutes on 10M rows. Always test in a staging environment restored from production data.
6. **Create indexes CONCURRENTLY.** Never `CREATE INDEX` without `CONCURRENTLY` on a live table. The same applies to `DROP INDEX CONCURRENTLY`.

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**`SELECT *`** — "Give me every column". It fetches data you may not need, and prevents *index-only scans* (answering from an index without touching the table). It also increases network transfer, serialization (packing data to send) and memory use. *(explained fully in "9. Common SQL Performance Anti-Patterns" above)*

**Foreign key index** — PostgreSQL does not automatically index a foreign key column. Every such column used in JOINs or WHERE filters needs its own index. *(explained fully in "9. Common SQL Performance Anti-Patterns" above)*

**`ALTER TABLE` lock implications** — `ADD COLUMN` without a default is nearly instant (a catalog update). `ADD COLUMN ... DEFAULT 'x'` in *older* PostgreSQL (before version 11) rewrote the whole table while holding ACCESS EXCLUSIVE, which could take hours on huge tables. *(catalog update and table rewrite explained fully in "5. Zero-Downtime Schema Migrations" above)*
- *Note:* in PostgreSQL 11 and newer, adding a column with a constant default is also instant. Still check your version before relying on this.

**Business logic in long transactions** — *Business logic* is the code implementing your product's rules (pricing, discounts). If you do slow things inside `BEGIN...COMMIT` (calling an external service over the network, heavy computation, sleeping), the transaction keeps its locks and connection the whole time, blocking others.

**External call** — A request your program makes to another service over the network; it can be slow or fail unpredictably.

</details>

1. **Using `SELECT *` everywhere.** Returns all columns regardless of need. Prevents index-only scans, increases network transfer, serialization cost, and memory usage.
2. **Not indexing foreign keys.** PostgreSQL does not auto-create FK indexes. Every FK column that is used in JOINs or WHERE clauses needs an explicit index.
3. **Running `ALTER TABLE` without understanding lock implications.** `ALTER TABLE ADD COLUMN` is fast (catalog update). `ALTER TABLE ADD COLUMN DEFAULT 'x'` in older PostgreSQL rewrites the entire table (ACCESS EXCLUSIVE for hours). Know which DDL operations require table rewrites.
4. **Putting business logic in long transactions.** Calling external services, doing complex computation, or sleeping inside a `BEGIN...COMMIT` block holds locks and connection resources for the entire duration.

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Defaulting to SERIALIZABLE "to be safe"** — Serializable can cancel transactions with a *serialization failure exception* (an error object signalling a problem; "exception" is the programming word for an error that interrupts normal flow). If your code does not catch it and retry, users just see random failures. Either write retry logic or use targeted `FOR UPDATE` locks instead. *(explained fully in "3. Serializable Snapshot Isolation (SSI)" above)*

**`work_mem` × connections** — Each sort in a query may use `work_mem`. 64 MB × 200 connections × 3 sorts = 38,400 MB = 38.4 GB, more than the machine's RAM. When RAM runs out the operating system starts **swapping**: moving memory contents to the much slower disk, which makes everything crawl. Use smaller `work_mem` (8-16 MB) for live traffic. *(explained fully in "The Cost of Transactions Per Second" above)*

**Modulo-based sharding** — Choosing the shard as `user_id % 4`. Going from 4 to 5 shards changes `% 4` to `% 5`, and about 80% of rows now belong elsewhere, so you must move them. **Consistent hashing (with virtual nodes)** moves only about 1/N of the data when adding the Nth node. *(explained fully in "8. Partitioning (Sharding)" above)*

**Rebalancing** — Moving data between shards after the number of shards changes.

</details>

1. **Defaulting to SERIALIZABLE for all transactions "to be safe."** SERIALIZABLE requires retry logic in the application (serialization failure exceptions must be caught and retried). Without retry logic, SERIALIZABLE just means "random transaction failures." Implement retry logic or use targeted FOR UPDATE instead.
2. **Not accounting for `work_mem` × connections in memory planning.** `work_mem=64MB` seems reasonable. With 200 connections doing complex queries with 3 sort operations: 64MB × 200 × 3 = 38.4 GB — more than total RAM. PostgreSQL may start swapping. Set `work_mem` smaller for OLTP (8-16 MB).
3. **Using modulo-based sharding without planning for rebalancing.** `user_id % 4 = shard` works until you need 5 shards — then you must move 80% of data. Consistent hashing (virtual nodes) reduces rebalancing to ~1/N of data.

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture** — The overall structure of a system: its parts and how they connect.

**Smell (code/architecture smell)** — A warning sign: not necessarily a bug, but a hint that something deeper is wrong.
- *Analogy:* a faint burning smell in the kitchen.

**No connection pooler in front of PostgreSQL** — Applications connect straight to the database, so a traffic spike can exhaust `max_connections`. *(PgBouncer, pooler and `max_connections` explained fully in "6. Connection Pooling" and "Why This Matters" above)*

**Migration scripts without `CONCURRENTLY`** — Each index creation blocks writes while it builds, so every deploy that adds an index causes a write outage.

**`EXPLAIN ANALYZE` never run in code review** — *Code review* is when colleagues read a change before it is accepted. If nobody checks query plans, a slow query goes unnoticed. **O(N) queries** — "order N": the work grows in direct proportion to the table's size N (double the rows, double the time), so it is fine for 1,000 rows and terrible for 100 million. *(explained fully in "Diagnosing a Slow Query in Production" above for EXPLAIN ANALYZE)*

**Long-running transactions with external calls** — Holding locks while waiting for the network risks a lock cascade.

**Autovacuum disabled or heavily throttled** — On a write-heavy table, dead rows pile up (*table bloat*, wasted space, and "dead index pages" that slow lookups), and TXID wraparound risk grows. *(explained fully in "PostgreSQL MVCC and VACUUM Internals" above)*

**No alert on replication lag** — A standby can fall days behind silently, so users reading from it see very stale data. *(explained fully in "7. Read Replicas — Scaling Reads" above)*

</details>

- **No connection pooler (PgBouncer) in front of PostgreSQL** → application connects directly → `max_connections` exhausted under traffic spike
- **Migration scripts without `CONCURRENTLY`** → every deploy that adds an index causes a write outage
- **`EXPLAIN ANALYZE` never run on queries in code review** → O(N) queries deployed without discovery
- **Long-running transactions with external calls inside** → holding locks while waiting for network → lock cascade risk
- **Autovacuum disabled or heavily throttled on write-heavy tables** → TXID wraparound risk, table bloat, dead index pages
- **No alert on replication lag** → standby silently falls days behind → stale reads nobody notices

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Perspective** — The way a senior person looks at a problem. This section collects the habits of thought of a Principal Engineer. *(role explained fully in "Importance" above)*

**Plug-and-play** — Works without effort or understanding. The text says SQL databases are *not* that.

**Infrastructure** — The underlying systems (servers, databases, networks) that applications run on.

**Application problem vs database problem** — Most slowness is caused by how the application uses the database: wrong *isolation level*, wrong *query*, wrong *index*, wrong *transaction scope* (what a single transaction includes).

**Mental model for SQL at scale** — four habits:
1. Treat the *isolation level as a design decision*. Ask: can non-repeatable reads, write skew or lost updates happen here? *(each explained fully in "2. Transaction Anomalies" above)* Fixes: Repeatable Read, Serializable, `FOR UPDATE`, or an atomic update.
2. *Lock scope and duration* limit scaling: keep transactions short, lock as little as possible, use `SKIP LOCKED` for queues. *(explained fully in "4. Locking — Explicit and Implicit" above)*
3. Treat *migrations as a deployment risk*: review each for lock effects, running time on production-sized data, *rollback path* (how to undo it) and compatibility with old and new application code.
4. *The database is not infinitely scalable*: 100K TPS on one node is about the ceiling. Order of steps: more RAM/faster disk (**vertical scaling**), read replicas (about 10× reads), and finally sharding (about 10× writes). Sharding is "enormously complex", so exhaust the simpler options first. *(TPS, replicas, sharding explained fully in earlier sections)*

**Reading `EXPLAIN ANALYZE` output** — A core skill: it shows whether a query will survive growth. Require its output on staging data in code review for any new query on tables over 100K rows. *(explained fully in "Diagnosing a Slow Query in Production" above)*

**Staging data** — Test data resembling production.

</details>

SQL databases are not plug-and-play infrastructure. They are a complex system that rewards deep understanding and punishes ignorance. Most "database performance problems" are not database problems — they are application problems: wrong isolation level, wrong query, wrong index, wrong transaction scope.

**The Principal Engineer's mental model for SQL at scale:**

1. **Isolation level as a first-class design decision.** Before writing any transaction, ask: what anomalies can occur here? Do I need non-repeatable-read protection (Repeatable Read)? Can write skew occur (need Serializable)? Is a lost update possible (need FOR UPDATE or atomic update)?

2. **Lock scope and duration are the primary scaling constraint.** Long transactions are the enemy. Short transactions, minimal lock scope, `SKIP LOCKED` for queue patterns — these are the tools of a database-aware engineer.

3. **Schema migrations as a deployment risk.** Every migration is a potential production incident. Every migration must be reviewed for: lock implications, duration on production-size data, rollback path, application compatibility during and after the migration.

4. **The database is not infinitely scalable.** Know the scaling ceiling of your PostgreSQL configuration. At 100K TPS on a single node, you're at the limit. Plan for read replicas (10× reads) and eventually sharding (10× writes). But exhaust vertical scaling (more RAM, faster NVMe) before horizontal sharding — sharding is enormously complex.

**Reading `EXPLAIN ANALYZE` output is a core skill** for any engineer who writes SQL that runs in production. If you cannot read a query plan, you cannot know whether your query will work for 1M rows or fall apart at 10M. Require `EXPLAIN ANALYZE` output (on staging data) for any new query touching tables > 100K rows, in code review.

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review** — A meeting where engineers examine a system design for risks before (or after) building it. These ten questions are a checklist.

**Isolation level for each critical transaction** — Do you know which anomalies are possible for each important operation, and did you choose it on purpose? *(explained fully in "Learning Objectives" above)*

**Write skew risk** — The pattern "read a condition, decide, write to a *different* row based on it". Guard with SERIALIZABLE or `FOR UPDATE`. *(explained fully in "2. Transaction Anomalies" above)*

**Connection count at peak load** — Total real database connections when the service is busiest, which must fit under `max_connections`. **PgBouncer** — the connection pooler. *(explained fully in "6. Connection Pooling" above)*

**`idle_in_transaction_session_timeout`** — Auto-terminates sessions idle in a transaction. *(explained fully in "Scenario 1" above)*

**Schema migration procedure** — The written steps for changing the database structure safely, tested on production-sized data. *(explained fully in "5. Zero-Downtime Schema Migrations" above)*

**`CONCURRENTLY`** — Create indexes without blocking writes.

**TXID age / VACUUM FREEZE** — How close you are to wraparound and when old rows were last frozen. *(explained fully in "PostgreSQL MVCC and VACUUM Internals" above)*

**Foreign key columns indexed** — Every foreign key used in joins should have an index. *(explained fully in "9. Common SQL Performance Anti-Patterns" above)*

**Replication lag and alerting** — How far standbys trail the primary, with an alert when it exceeds a threshold. *(explained fully in "7. Read Replicas — Scaling Reads" above)*

</details>

1. What is the isolation level for each critical transaction in the system? Is it intentional?
2. Are there any write skew risks? (Read a condition, make a decision, write to a different row based on the condition.) If so, are they protected by SERIALIZABLE or FOR UPDATE?
3. What is the total PostgreSQL connection count under peak load? Does it fit within `max_connections`?
4. Is PgBouncer (or equivalent) deployed in front of PostgreSQL?
5. Is `idle_in_transaction_session_timeout` configured?
6. What is the procedure for schema migrations? Are they tested on production-size data?
7. Are all new indexes created with `CONCURRENTLY`?
8. What is the TXID age? When was the last full VACUUM FREEZE?
9. Are all foreign key columns indexed?
10. What is the replication lag? Is there an alert when it exceeds a threshold?

---

## Visual / Animation Specification

### Animation 1: Write Skew — The Doctor On-Call Problem

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Animation specification** — A written plan, a script for a designer or developer, describing a moving visual to be built later. Nothing here is code; it says what should appear on screen at each moment.

**Panel** — A rectangular area of the screen. This animation has three: the database's current data, Transaction 1 (Alice) and Transaction 2 (Bob). *(Transaction explained fully in "Importance" above)*

**T=0, T=1 ... (time steps)** — Frames of the animation: T=0 is the start, T=1 the next moment, and so on.

**On-call roster** — The list of who is on duty. `Alice: ON, Bob: ON` means both are on call.

**Write skew** — Both transactions read the same group of rows, each decides it is safe to act, and each writes a different row; together they break the rule. *(explained fully in "2. Transaction Anomalies" above)* In the animation both see "Count = 2" and both go off call, so the database ends with nobody on call (the red alert).

**Commit / green checkmark** — A successful, permanent save, drawn as a checkmark. **Red X** — a failed or cancelled operation.

**Invariant** — A rule that must always hold: here, at least one doctor on call. *(explained fully in "Mental Model" above)*

**Panel 2 — fixed with SERIALIZABLE** — The same story at the strongest isolation level: at T=3 Bob's transaction is rejected with a *serialization failure* ("concurrent modification detected"). It **retries**, now reads `Alice: OFF, Bob: ON` so Count = 1, concludes it cannot go off call, and the rule stays true. *(Serializable, serialization failure and retry explained fully in "3. Serializable Snapshot Isolation (SSI)" above)*

</details>

**Three panels: Database State, Transaction 1 (Alice), Transaction 2 (Bob).**

**T=0:** Database shows on-call roster: `Alice: ON, Bob: ON`. Both TX read roster simultaneously.

**T=1:** Alice's TX: "Count = 2. I can go off-call." Bob's TX: "Count = 2. I can go off-call."

**T=2:** Alice's TX writes: `Alice: OFF`. Commits (green checkmark).

**T=3:** Bob's TX writes: `Bob: OFF`. Commits (green checkmark).

**T=4:** Database shows: `Alice: OFF, Bob: OFF`. Red alert: "NO DOCTORS ON CALL!"

**Panel 2 (Fixed with SERIALIZABLE):**
Same scenario. T=3: Bob's TX gets: "ERROR: serialization failure — concurrent modification detected." Red X.
Bob's TX retries. Reads: `Alice: OFF, Bob: ON`. Count = 1. "Cannot go off-call (only 1 remaining)." Bob stays on-call.
Database: `Alice: OFF, Bob: ON`. Green checkmark. Invariant maintained.

### Animation 2: Zero-Downtime Migration — Expand-Contract

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Timeline view** — A horizontal strip showing time left to right, here divided into three coloured bands, one per phase.

**Expand-contract** — A safe way to change a database: (1) *Expand*: add the new thing beside the old; (2) *Migrate*: switch the application to the new thing; (3) *Contract*: remove the old. *(explained fully in "5. Zero-Downtime Schema Migrations" above)* Green = safe addition, yellow = transition, red = removal (the riskiest step, so red).

**Phase 1 (Expand)**
- `ALTER TABLE users ADD COLUMN full_name TEXT` — adds a new text column to the `users` table. It is instant (about 0.01 s) because only the table's description changes; no existing rows are touched, and no lock is held for long. *(ALTER TABLE explained fully in "Why This Matters" above)*
- **Batched UPDATE** — copies old values into the new column in groups (rows 1-1000, pause, 1001-2000, pause...) so no lock is held for long. *(backfill and batching explained fully in "5. Zero-Downtime Schema Migrations" above)*
- **App code deploys: writes BOTH `user_name` AND `full_name`** — the new application release saves to both columns so old and new stay in sync.

**Phase 2 (Migrate)** — The app now *reads* mainly from `full_name`. Verification: `SELECT COUNT(*) FROM users WHERE full_name IS NULL` should return 0, meaning no row is missing the new value. (`IS NULL` = "has no value".)

**Phase 3 (Contract)** — The app stops writing `user_name`. `ALTER TABLE users DROP COLUMN user_name` removes it, taking a very brief ACCESS EXCLUSIVE lock (under 100 ms, a tenth of a second). *(lock modes explained fully in "4. Locking — Explicit and Implicit" above)*

**Caption: "90-day rename ... vs 2-minute outage"** — Doing the rename carefully across phases may span weeks (90 days is a long, conservative schedule) but users notice nothing. A direct rename in one step would break old code and could cause a 2-minute outage. *Outage* = service unavailable.

</details>

**Timeline view with three phases shown as colored bands.**

**Phase 1 (Green — Expand):**
`ALTER TABLE users ADD COLUMN full_name TEXT` — instant (0.01s, no lock).
Batched UPDATE animates: rows 1-1000 updated, pause, 1001-2000, pause... (no lock held).
App code deploys: writes BOTH user_name AND full_name.

**Phase 2 (Yellow — Migrate):**
App reads from full_name primarily. Both columns populated.
Verify: `SELECT COUNT(*) FROM users WHERE full_name IS NULL → 0`.

**Phase 3 (Red — Contract):**
App code no longer writes user_name.
`ALTER TABLE users DROP COLUMN user_name` — brief ACCESS EXCLUSIVE lock (< 100ms).
Columns: only full_name remains.

**Caption:** "90-day rename with zero downtime. vs 2-minute outage with direct rename."

---

## Hands-On Tutorial

### Query Analysis and Index Optimization

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Hands-on tutorial** — A guided exercise you run yourself. You need PostgreSQL and its text client **`psql`** (a program where you type SQL commands). Run it on a throwaway practice database, never on production.

**Meta-command `\timing on`** — Commands starting with a backslash are for `psql` itself, not SQL. `\timing on` makes psql print how long each command took.

**`CREATE TABLE orders ( ... );`** — Defines a new table with these columns:
- `id BIGSERIAL PRIMARY KEY` — a big integer that auto-increments (1, 2, 3...) and uniquely identifies each row (*primary key*).
- `user_id BIGINT NOT NULL` — a big integer that must always have a value.
- `status TEXT NOT NULL` — text, required.
- `total NUMERIC(10,2)` — an exact decimal with up to 10 digits, 2 after the decimal point (so up to 99,999,999.99); safe for money, unlike approximate floating-point numbers.
- `created_at TIMESTAMPTZ DEFAULT now()` — a date-time with time zone; `DEFAULT now()` fills in the current time if you do not provide one.

**`INSERT INTO ... SELECT ... FROM generate_series(1, 5000000)`** — Create 5 million fake rows. `generate_series(1, 5000000)` produces the numbers 1 to 5,000,000, one row each. For each, the `SELECT` builds values:
- `(random() * 100000)::BIGINT` — `random()` gives a number between 0 and 1; multiply by 100,000 and convert to an integer with the cast operator `::BIGINT` — a random user id.
- `(ARRAY['pending','fulfilled','cancelled'])[ceil(random()*3)]` — an `ARRAY` is an ordered list; square brackets pick one item; `ceil` rounds up, so this picks a random status from the three.
- `(random() * 500)::NUMERIC(10,2)` — random total up to 500.
- `now() - (random() * 365)::INT * interval '1 day'` — a random date within the past year (`interval '1 day'` is a one-day time span).

**`ANALYZE orders;`** — Refresh the planner's statistics after the bulk load. *(explained fully in "Query Planning — Why `ANALYZE` Matters" above)*

**`EXPLAIN (ANALYZE, BUFFERS) SELECT ...`** — Show the plan and the real timings. Before the index you will see a **Seq Scan** discarding millions of rows. *(explained fully in "Diagnosing a Slow Query in Production" above)*

**Covering index with `INCLUDE`** — `CREATE INDEX CONCURRENTLY idx_orders_user_status_date ON orders(user_id, created_at DESC) INCLUDE (status, total);` makes an index searchable on `user_id` and sorted by `created_at` newest first, and also *stores* `status` and `total` in it without making them search keys. A query needing only those columns can be answered from the index alone. *(covering index explained fully in "9. Common SQL Performance Anti-Patterns" above)*

**Index Only Scan** — Answering from the index without visiting the table. It works best after a `VACUUM`, which keeps the visibility map up to date. *(explained fully in "PostgreSQL MVCC and VACUUM Internals" above)*

**Isolation test (step 6)** — Open `BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;` in one session and count `status = 'pending'` rows. In a second session insert a new pending row and commit. Count again in the first session: the number is *unchanged*, because the first transaction works from its snapshot. `COMMIT;` ends it. This shows PostgreSQL's Repeatable Read does not show newly committed inserts. *(session, snapshot explained fully in "2. Transaction Anomalies" above)*

</details>

```sql
-- 1. Enable timing and analysis
\timing on

-- 2. Create a test table with data
CREATE TABLE orders (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL,
    status TEXT NOT NULL,
    total NUMERIC(10,2),
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Insert 5M rows
INSERT INTO orders (user_id, status, total, created_at)
SELECT
    (random() * 100000)::BIGINT,
    (ARRAY['pending','fulfilled','cancelled'])[ceil(random()*3)],
    (random() * 500)::NUMERIC(10,2),
    now() - (random() * 365)::INT * interval '1 day'
FROM generate_series(1, 5000000);

ANALYZE orders;

-- 3. Baseline: query without index
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM orders WHERE user_id = 42345 ORDER BY created_at DESC LIMIT 25;
-- Observe: Seq Scan, millions of rows filtered, slow

-- 4. Create covering index
CREATE INDEX CONCURRENTLY idx_orders_user_status_date
ON orders(user_id, created_at DESC)
INCLUDE (status, total);

-- 5. Re-run with index
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, status, total, created_at
FROM orders WHERE user_id = 42345 ORDER BY created_at DESC LIMIT 25;
-- Observe: Index Only Scan (covers all needed columns), 4 buffer reads, fast

-- 6. Test isolation levels
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;
SELECT COUNT(*) FROM orders WHERE status = 'pending';
-- In another session: INSERT INTO orders (user_id, status, total) VALUES (1,'pending',10);
-- COMMIT in other session.
SELECT COUNT(*) FROM orders WHERE status = 'pending';
-- PostgreSQL RR: same count (snapshot isolation prevents phantom in current TX)
COMMIT;
```

---

## Failure Injection Lab

### Lab: Inducing and Recovering from a Lock Cascade

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure injection / lab** — Deliberately causing a failure in a safe practice environment so you learn how it looks and how to fix it. Run only on a practice database.

**Terminal 1, 2, 3** — Three separate command windows, each with its own database connection (session), so they behave like three users.

**Terminal 1: `BEGIN; SELECT COUNT(*) FROM orders;` and leave it open** — Creates an *idle in transaction* session holding an ACCESS SHARE lock, the "distracted DBA". *(explained fully in "Scenario 1: Long Transaction Causes Lock Queue Cascade" above)*

**Terminal 2: `SET lock_timeout = '3s'; ALTER TABLE orders ADD COLUMN priority INT DEFAULT 0;`** — `SET lock_timeout` makes this session give up waiting for a lock after 3 seconds. `ALTER TABLE ... ADD COLUMN priority INT DEFAULT 0` adds an integer column defaulting to 0, which needs ACCESS EXCLUSIVE and therefore waits for Terminal 1. After 3 seconds you get "ERROR: canceling statement due to lock timeout". Without the timeout it would wait indefinitely and everyone else would queue behind it.

**Terminal 3: observe** — `SELECT pid, wait_event_type, wait_event, query_start, state, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;` lists active sessions. `wait_event_type` / `wait_event` say what each session is waiting for (a lock, for example). You will see Terminal 1's open transaction and Terminal 2's blocked ALTER. *(`pg_stat_activity` explained fully in "Diagnosing a Slow Query in Production" above)*

**`pg_terminate_backend(<pid>)`** — Ends another session by its process id (`pid`). The angle brackets `<pid_of_terminal_1>` are a placeholder: replace them with the real number you saw in the previous query. Ending the session rolls back its transaction and frees the lock.

**`ALTER SYSTEM SET idle_in_transaction_session_timeout = '30s';` and `SELECT pg_reload_conf();`** — `ALTER SYSTEM` writes a setting into PostgreSQL's configuration permanently; `pg_reload_conf()` tells the server to re-read its configuration without restarting. Newly started sessions then get auto-terminated if they sit idle inside a transaction for more than 30 seconds. *(`idle_in_transaction_session_timeout` explained fully in "Scenario 1" above)*

**`--` and `→`** — `--` begins a comment; `→` points to what you should observe.

</details>

```sql
-- Terminal 1: Simulate long idle transaction (the "DBA distraction")
BEGIN;
SELECT COUNT(*) FROM orders;
-- Leave this open (do not COMMIT or ROLLBACK)

-- Terminal 2: Try to run a migration
SET lock_timeout = '3s';
ALTER TABLE orders ADD COLUMN priority INT DEFAULT 0;
-- → Should timeout after 3 seconds: "ERROR: canceling statement due to lock timeout"
-- WITHOUT lock_timeout: this would block indefinitely

-- Terminal 3: Observe the lock queue
SELECT pid, wait_event_type, wait_event, query_start, state, query
FROM pg_stat_activity
WHERE state != 'idle'
ORDER BY query_start;
-- → See Terminal 1's idle transaction holding lock
-- → See Terminal 2's ALTER TABLE waiting

-- Kill the idle transaction (Terminal 1):
SELECT pg_terminate_backend(<pid_of_terminal_1>);
-- → Terminal 2's ALTER TABLE now proceeds (or already timed out)

-- Verify idle_in_transaction_session_timeout would have caught this:
ALTER SYSTEM SET idle_in_transaction_session_timeout = '30s';
SELECT pg_reload_conf();
-- Now, repeat: Terminal 1's transaction will auto-terminate after 30 seconds
```

---

## Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Conceptual / Architecture / Quantitative** — Three categories of question: explaining ideas, designing systems, and doing calculations.

**Atomicity and its mechanism** — All-or-nothing; PostgreSQL achieves it with the WAL plus rollback. *(explained fully in "1. ACID — Precisely Defined" above)*

**Write skew vs Repeatable Read** — Write skew is prevented only by Serializable, because Repeatable Read's snapshot only notices conflicts on rows both transactions *wrote*, not on rows one only *read*. *(explained fully in "2. Transaction Anomalies" above)*

**SSI vs lock-based serializability** — SSI lets transactions run on snapshots and aborts one if it detects a dangerous cycle; lock-based (2PL) makes transactions wait. *(explained fully in "3. Serializable Snapshot Isolation (SSI)" above)*

**`CREATE INDEX` without `CONCURRENTLY`** — Takes a SHARE lock, blocking writes during the build. *(explained fully in "5. Zero-Downtime Schema Migrations" above)*

**Transaction ID wraparound** — A 32-bit counter that can run out; monitor `age(datfrozenxid)`. *(explained fully in "PostgreSQL MVCC and VACUUM Internals" above)*

**Exercise 6: `region TEXT NOT NULL DEFAULT 'us-east-1'` on a 500M-row table** — Add a column that must never be empty and defaults to `'us-east-1'` (the name of an Amazon Web Services data-centre region, i.e. a geographic location of cloud servers). 500M = 500,000,000 rows. You must list each step and its lock. *(Hint: expand-contract, `NOT VALID` constraints and batching explained fully in "5. Zero-Downtime Schema Migrations" above.)*

**Exercise 7: 50 microservices with pools of 20** — A *microservice* is a small independent program that does one job; a system may be made of dozens. 50 × 20 = 1,000 potential connections against `max_connections=200`. When traffic doubles each service opens more connections, so you get "too many connections". The fix involves a connection pooler. *(explained fully in "6. Connection Pooling" above)*

**Exercise 8: sharding 1 billion orders** — "1 billion" = 1,000,000,000. You must choose a *shard key* and describe cross-shard queries. *(explained fully in "8. Partitioning (Sharding)" above)*

**Exercise 9: pages** — A table is stored in **pages** of 8 KB (kilobytes: 1 KB is about 1,000 bytes). The question asks how many pages a full scan reads versus an index scan. **Heap fetch** is a trip to the table storage per matching row. *(explained fully in "9. Common SQL Performance Anti-Patterns" above)*

**Exercise 10: transactions per day / TXID** — At 5,000 TPS you need 5,000 × 86,400 (seconds in a day) transactions per day. Divide the 2-billion limit by that to find how many days you have. `autovacuum_freeze_max_age` is the setting that decides when autovacuum must freeze old rows. *(TPS explained fully in "The Cost of Transactions Per Second" above)*

</details>

**Conceptual:**
1. Explain the ACID guarantee for Atomicity. What mechanism in PostgreSQL implements it?
2. Describe the write skew anomaly. At which isolation level is it prevented? Why is it NOT prevented at Repeatable Read?
3. What is PostgreSQL's SSI (Serializable Snapshot Isolation)? How does it differ from lock-based serializability?
4. Why does `CREATE INDEX` without `CONCURRENTLY` cause an outage on a live table? What lock does it take?
5. What is the danger of transaction ID wraparound? How do you monitor for it?

**Architecture:**
6. Design a zero-downtime migration to add a NOT NULL column `region TEXT NOT NULL DEFAULT 'us-east-1'` to a 500M-row orders table in PostgreSQL. List every step with its lock implications.
7. A system has 50 microservices, each with their own connection pool of 20 connections, all pointing to one PostgreSQL instance with `max_connections=200`. Traffic doubles. Diagnose the problem and propose a solution.
8. Design the sharding strategy for an e-commerce orders database that needs to scale to 1 billion orders. Which shard key would you choose? What are the cross-shard query implications?

**Quantitative:**
9. A PostgreSQL table has 10M rows, 200 bytes per row. No index on `status` column. A query `SELECT * FROM orders WHERE status='pending'` returns 1% of rows. Calculate the number of 8KB pages read for a full table scan. How many pages would an index scan read (assuming 1 index lookup + heap fetch per result row)?
10. Your system commits 5,000 transactions/second. How many transactions per day? How many days until TXID age reaches 2 billion (the danger threshold)? What autovacuum setting prevents this?

---

## Solutions

### Exercise 9

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Page** — The unit of storage the database reads at once: 8 KB (8,192 bytes), holding a few dozen rows. Reading data means reading whole pages.

**Full table scan** — Reading every page of the table. *(explained fully in "Why This Matters" above)*

**Arithmetic used**
- Table size: 10M rows × 200 bytes = 2,000,000,000 bytes = 2 GB. (M = million; GB = gigabyte, about a billion bytes.)
- Pages: 2 GB ÷ 8 KB = about 256,000 pages (the text rounds; exactly, with 1 GB = 1,073,741,824 bytes it is 262,144).
- Matching rows: 1% of 10M = 100,000.
- Rows per page: 8,192 ÷ 200 is about 40.
- `100,000 / 40 = 2,500` pages if all matches were packed together.

**Index scan** — Uses an index to find matching rows and then fetches each row's page (a *heap fetch*). **B-tree depth ~4** — a B-tree (a sorted, branching index structure) with 10 million entries is only about 4 levels deep, so a lookup touches about 4 index pages; the top levels stay in memory (*cached*), so mostly 1-2 pages are really read. *(B-Tree explained fully in "Prerequisites" above)*

**I/O (input/output)** — Actual reads from the disk.

**50-100× improvement** — 256,000 ÷ 2,500-5,000 ≈ 50-100 times fewer pages read. (`×` means "times".)

*Note:* the "2,500 heap pages" assumes the 100,000 matching rows sit next to each other on disk. For a column like `status` with no ordering, matches are scattered across the table, so you would touch roughly 80,000 different pages (or nearly every page), and PostgreSQL would realistically prefer the full scan. This is why indexes help for rare values (`user_id`), not for values matching 1% of rows scattered randomly.

</details>

Table size = 10M rows × 200 bytes = 2 GB.
Pages = 2 GB / 8 KB = **256,000 pages** read in a full table scan.

Index scan: 1% of 10M = 100,000 matching rows.
Each row = 1 index lookup + 1 heap page read (if not covering index).
Heap pages: 100,000 rows, ~40 rows per page → 100,000 / 40 = **2,500 unique heap pages** read.
Index B-tree: depth ~4 for 10M rows → 4 index pages per lookup → but in practice the upper pages are cached → ~1-2 pages per lookup after warmup.
Total: ~2,500 heap reads + ~100,000 index reads (one per row, but mostly cached upper levels) ≈ **2,500–5,000 actual I/Os**.
Full scan: **256,000 pages** vs Index scan: **~2,500-5,000 pages** → 50-100× improvement.

### Exercise 10

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**TPS (transactions per second)** — Throughput measured in transactions per second. *(explained fully in "The Cost of Transactions Per Second" above)*

**Arithmetic**
- Seconds per day: 24 × 60 × 60 = 86,400.
- 5,000 TPS × 86,400 s = 432,000,000 transactions per day.
- 2,000,000,000 ÷ 432,000,000 ≈ 4.6 days until TXID age reaches the danger threshold.
- `autovacuum_freeze_max_age` default 200,000,000 ÷ 5,000 = 40,000 seconds ≈ 11 hours between forced freezes.

**TXID age and the 2-billion limit** — *(explained fully in "PostgreSQL MVCC and VACUUM Internals" above)* Only *write* transactions consume a TXID, so the real figure is the number of *writing* transactions per second, which may be lower than total TPS.

**`autovacuum_freeze_max_age`** — The age at which PostgreSQL forces a freezing vacuum on a table even if autovacuum is otherwise off. Lowering it (to 50,000,000) makes freezing happen more often in smaller pieces.

**VACUUM FREEZE taking 2-4 hours on a 500 GB table** — Freezing must read the whole table, so big tables take hours; it must finish faster than the next one is due.

**Autovacuum workers and cost limits** — *Workers* are the number of parallel autovacuum processes. *Cost limit* is a throttle that makes vacuum pause so it does not starve user queries; raising it lets vacuum work faster.

**Partition by time** — Split a table by date. Old partitions never change, so once they are frozen once they never need vacuuming again. *(table partitioning explained fully in "8. Partitioning (Sharding)" above)*

</details>

Transactions per day = 5,000 TPS × 86,400 s = **432,000,000 transactions/day**.
Days to 2 billion TXID = 2,000,000,000 / 432,000,000 = **~4.6 days** (!).

At 5,000 TPS: autovacuum MUST freeze rows very frequently.
`autovacuum_freeze_max_age` default = 200,000,000 (200M). At 5,000 TPS, reached in 40,000 seconds = **11 hours**.
autovacuum will trigger full-table VACUUM FREEZE for each table roughly every 11 hours.
For a 500GB table: VACUUM FREEZE takes 2-4 hours → must run fast enough.
Solution: Reduce `autovacuum_freeze_max_age` to 50,000,000, increase autovacuum workers and cost limits to keep up with write rate. Also: partition by time — older partitions freeze once and never need vacuuming again.

---

## Interview Questions

### Beginner

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interview question** — The kind of question employers ask engineers; use these to test whether you can explain an idea in your own words. They are grouped by seniority: Beginner, Senior, Staff, Principal.

**ACID** — Atomicity, Consistency, Isolation, Durability. *Atomicity example:* a bank transfer must debit one account and credit another; if the system crashes between the steps, atomicity guarantees both are undone, so money never disappears. *(explained fully in "Mental Model" and "1. ACID — Precisely Defined" above)*

**Database transaction** — A bundle of steps treated as one unit that fully succeeds or fully fails. We need them so that half-finished changes never become visible and concurrent users do not corrupt each other's work.

**Index and its write cost** — An index speeds up reads, like a book's index. The cost: every `INSERT`, `UPDATE` or `DELETE` must also update every index on the table, so each extra index slows writes and uses disk space. *(index explained fully in "Importance" above)*

</details>

- What does ACID stand for? Give a real-world example of why Atomicity matters.
- What is a database transaction? Why do we need them?
- What is an index? What does it cost (in terms of writes)?

### Senior

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Four isolation levels and their anomalies** — Read Uncommitted allows dirty reads; Read Committed forbids them but allows non-repeatable reads; Repeatable Read also forbids those; Serializable forbids all (including write skew). *(explained fully in "Isolation Levels and Anomalies Matrix" above)*

**Lost update** — Two transactions read the same value, each write a new value derived from it, and one overwrites the other. *(explained fully in "2. Transaction Anomalies" above)*
- (a) *Pessimistic locking:* `SELECT ... FOR UPDATE` locks the row so the second transaction waits.
- (b) *Optimistic concurrency:* a `version` column; update only `WHERE version = <old>`; zero rows updated means a conflict, so retry.

**Write skew** — Two transactions read overlapping rows, each concludes it is safe, and each writes different rows; the combined result breaks a rule (two doctors both going off call). Prevented only by Serializable. *(explained fully in "2. Transaction Anomalies" above)*

**Add an index to a 100M-row live table without downtime** — Use `CREATE INDEX CONCURRENTLY` so reads and writes continue; watch for an INVALID index afterwards. *(explained fully in "5. Zero-Downtime Schema Migrations" above)* **100M** = 100,000,000. **Live production table** = one in use by real customers right now.

</details>

- Explain the four isolation levels and the anomalies each prevents.
- What is a lost update? How do you prevent it using (a) pessimistic locking and (b) optimistic concurrency?
- What is write skew? Give an example. What isolation level prevents it?
- How would you run a migration to add an index on a 100M-row live production table without downtime?

### Staff

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Staff (level)** — A senior engineering level between Senior and Principal; these questions ask for design and deep explanations rather than definitions.

**Expand-contract to rename a column** — Directly renaming would instantly break any running application code still using the old name. So add a new column, copy data, deploy code that writes both, then reads the new one, then stop writing the old, then drop it. *(explained fully in "5. Zero-Downtime Schema Migrations" above)*

**SSI detecting write skew without read locks** — It records which transaction read data that another later wrote (*rw-dependencies*), and if two such dependencies form a cycle, it aborts one. Nothing is locked for reading. *(explained fully in "3. Serializable Snapshot Isolation (SSI)" above)*

**Connection pooling for 100 microservice instances × 10-connection pools → 3-node cluster with `max_connections=500` each** — 100 × 10 = 1,000 connections to spread over 3 nodes (up to 1,500 slots in total, but each node only allows 500, and real throughput is limited by CPU cores). A *microservice instance* is one running copy of a small independent program. A *cluster* is a group of cooperating machines; a *node* is one machine in it. The expected answer uses a pooler (PgBouncer) in transaction mode and a small pool sized by the CPU formula. *(explained fully in "6. Connection Pooling" above)*

**TXID wraparound and prevention** — The 32-bit transaction counter laps itself unless old rows are frozen; prevent with healthy autovacuum and alerts on `age(datfrozenxid)`. *(explained fully in "PostgreSQL MVCC and VACUUM Internals" above)*

</details>

- Walk through the expand-contract pattern for renaming a column in PostgreSQL. Why can't you rename it directly?
- Explain PostgreSQL's SSI. How does it detect write skew without taking read locks?
- Design a connection pooling strategy for 100 microservices instances, each with a 10-connection pool, connecting to a 3-node PostgreSQL cluster with `max_connections=500` per node.
- What is TXID wraparound and how do you prevent it?

### Principal

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal (level)** — The most senior level in this ladder; questions are open-ended and span a whole system. *(Principal Engineer explained fully in "Importance" above)*

**Duplicate charges at READ COMMITTED** — A payment service charges a customer twice. Possible causes:
- A *race condition*: two requests check "not yet paid" at the same time and both charge. *(explained fully in "Scenario 2: Write Skew Causing Double Discount" above)*
- *Retry behaviour*: a client or load balancer resends a request after a timeout, and the server processes it again. Fix with **idempotency keys** (a unique id per logical request, remembered so repeats are ignored) and a unique constraint.
- *Distributed-system issues*: a message delivered twice, a timeout hiding a success, two services acting separately. **Distributed system** = several computers cooperating over a network. *(explained fully in "Importance" above)*
- Fixes include unique constraints, `FOR UPDATE`, a higher isolation level, and idempotency.

**Scaling a fintech platform from 100K to 100M users** — *Fintech* = financial technology (payments, banking apps). "ACID requirements for all financial transactions" means no shortcuts on correctness. Expected answer: steps in order — tune queries and indexes, vertical scaling, connection pooling, read replicas, partitioning, then sharding — with the *thresholds* (traffic levels) at which each step becomes necessary. 100K = 100,000; 100M = 100,000,000. *(each step explained fully in "6", "7", "8" above)*

**Sharding migration without downtime** — Introduce sharding while the system runs: for example route writes to both old and new, copy and verify data, then switch reads, then retire the old. Operations that break: cross-shard queries, cross-shard transactions, global unique IDs, schema migrations on every shard. *(explained fully in "8. Partitioning (Sharding)" above)*

</details>

- A payment service is experiencing intermittent duplicate charges. The service uses READ COMMITTED isolation. Identify all possible causes (race conditions, retry behavior, distributed system issues) and propose fixes for each.
- Design the database scaling strategy for a fintech platform growing from 100K to 100M users, with ACID requirements for all financial transactions. What scaling steps would you apply in sequence, and at what thresholds?
- Your team wants to shard the orders database. Walk through the complete migration plan: how to introduce sharding without downtime, which operations break under sharding, and how you would handle them.

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Summary** — A short recap of the chapter's key points. Each bullet is expanded in an earlier section.

**Three disciplines** — *Correctness under concurrency* (isolation: right answers when many users act at once), *performance under load* (indexes, queries, connections), and *change management under constraints* (migrations without downtime).

**ACID mapping** — Atomicity = WAL + rollback; Consistency = constraints + application logic; Isolation = MVCC + isolation levels; Durability = WAL + `fsync`. *(each explained fully in "1. ACID — Precisely Defined" above)*

**Anomalies** — Dirty read (prevented at Read Committed), Non-repeatable read (Repeatable Read), Phantom (Serializable), Lost update (`FOR UPDATE` or atomic update), Write skew (Serializable only). *(each explained fully in "2. Transaction Anomalies" above)*

**SSI** — PostgreSQL's SERIALIZABLE uses snapshots and rw-dependency tracking instead of locks: writers do not block readers, with 10-20% overhead versus roughly 2× for 2PL. *(explained fully in "3. Serializable Snapshot Isolation (SSI)" above)*

**Migrations** — Expand-Contract for zero-downtime change; `CREATE INDEX CONCURRENTLY`; `NOT VALID` then `VALIDATE CONSTRAINT`; batched, throttled backfills; `lock_timeout` on all DDL. *(explained fully in "5. Zero-Downtime Schema Migrations" above)*

**Connection pooling** — PgBouncer in transaction mode reduces 1,000+ application connections to 10-25 database connections; HikariCP pool size = (CPU × 2) + spindles. *(explained fully in "6. Connection Pooling" above)*

**Scaling path** — Vertical scaling → connection pooling → read replicas → table partitioning → horizontal sharding (the last resort, because it is the hardest). The arrow `→` means "then".

**TXID wraparound** — "The silent PostgreSQL time bomb": harmless for months, then sudden downtime. Never disable autovacuum; monitor `age(datfrozenxid)`; alert at 1.5 billion. *(explained fully in "PostgreSQL MVCC and VACUUM Internals" above)*

</details>

SQL databases at scale require mastery of three interconnected disciplines: correctness under concurrency (isolation), performance under load (indexes, queries, connections), and change management under constraints (migrations).

- **ACID:** Atomicity (WAL + rollback), Consistency (constraints + application logic), Isolation (MVCC + isolation levels), Durability (WAL + fsync).
- **Anomalies:** Dirty read (prevented at Read Committed), Non-repeatable read (Repeatable Read), Phantom (Serializable), Lost update (FOR UPDATE or atomic update), Write skew (Serializable only).
- **SSI:** PostgreSQL's SERIALIZABLE uses snapshot + rw-dependency tracking instead of locks — writers don't block readers, 10-20% overhead vs 2PL's 2×.
- **Migrations:** Expand-Contract pattern for zero-downtime changes. `CREATE INDEX CONCURRENTLY`. `NOT VALID` + `VALIDATE CONSTRAINT`. Batch backfills with throttling. `lock_timeout` on all DDL.
- **Connection pooling:** PgBouncer (transaction mode) reduces 1,000+ app connections to 10-25 PostgreSQL connections. HikariCP pool size = (CPU × 2) + spindles.
- **Scaling path:** Vertical → Connection pooling → Read replicas → Table partitioning → Horizontal sharding (last resort).
- **TXID wraparound:** The silent PostgreSQL time bomb. Never disable autovacuum. Monitor `age(datfrozenxid)`. Alert at 1.5 billion.

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Self-check list** — Items to tick off to confirm you understood the chapter. The ✅ symbol is a green check mark meaning "can do".

**Six read/write anomalies and the level that prevents each** — Dirty read, non-repeatable read, phantom read, lost update, read skew, write skew. *(explained fully in "2. Transaction Anomalies" above)*

**Why write skew survives Repeatable Read and why SSI catches it** — Repeatable Read only detects clashes on the same row; write skew writes different rows after reading shared data, which SSI tracks through dependency cycles.

**Renaming a column on a live 500M-row table with no downtime** — The expand-contract pattern with batched backfill. *(explained fully in "5. Zero-Downtime Schema Migrations" above)*

**Small connection pool formula** — (CPU cores × 2) + spindles: a database performs best when few connections work at once. *(explained fully in "6. Connection Pooling" above)*

**TXID wraparound** — The counter-lapping danger and how to monitor it.

**Pessimistic vs optimistic vs serializable concurrency control** — *Pessimistic:* lock first (`FOR UPDATE`). *Optimistic:* check a version at write time and retry on conflict. *Serializable:* let the database detect and cancel conflicting transactions. *Concurrency control* is the general name for methods that keep simultaneous operations correct. *(explained fully in "2." and "3." above)*

</details>

- ✅ The six read/write anomalies and which isolation level prevents each
- ✅ Why write skew is not prevented at Repeatable Read — and why SSI catches it
- ✅ How to rename a column on a live 500M-row table without any downtime
- ✅ Why PostgreSQL performs best with a small connection pool (CPU × 2 formula)
- ✅ The TXID wraparound danger and how to monitor for it
- ✅ When to choose pessimistic vs optimistic vs serializable concurrency control

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter 13 — NoSQL Databases** — *NoSQL* ("not only SQL") is an umbrella term for databases that do not use the relational table model with SQL as their main interface. They come in several families, each designed for a different job.

**Relational schema** — A fixed table structure with defined columns. **Flexible schema** — each record can have different fields.

**Cassandra and its wide-column model** — Cassandra is a database built for enormous volumes of writes spread across many machines. A *wide-column* store organises data by a key into rows that can hold huge numbers of columns, which suits *time-series* data (measurements recorded over time, like sensor readings or logs).

**MongoDB and its document model** — MongoDB stores each record as a *document*: a self-contained, JSON-like structure of fields (similar to a nested form), so different documents can have different fields. That gives flexible schemas. *(JSON, JavaScript Object Notation, is a plain-text format for structured data, like `{"name": "Ada", "age": 36}`.)*

**DynamoDB and single-table design** — DynamoDB is Amazon's managed key-value and document database. *Single-table design* is the practice of keeping several kinds of records in one table, arranged so that the common questions can be answered with one fast lookup.

**Consistency, operational and query trade-offs** — By leaving the relational model you give up something: strong consistency guarantees (how up-to-date and in agreement the data is), simple operations (running and maintaining it), or flexible queries (such as JOINs). *(trade-off and consistency explained fully in "Learning Objectives" and "Prerequisites" above)*

**"Not as 'SQL is bad'"** — The point is balance: different data models fit different problems, and the best engineers know when to leave relational databases.

</details>

**Chapter 13 — NoSQL Databases: Cassandra, MongoDB, and DynamoDB.** You now have deep expertise in SQL databases. Chapter 13 covers the NoSQL landscape: not as "SQL is bad" but as "different data models solve different problems." Cassandra's wide-column model for time-series writes, MongoDB's document model for flexible schemas, DynamoDB's single-table design. When to abandon relational schemas — and the specific consistency, operational, and query trade-offs you accept when you do.
