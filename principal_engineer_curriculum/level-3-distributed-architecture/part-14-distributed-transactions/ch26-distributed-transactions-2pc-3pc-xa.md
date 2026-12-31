# Chapter 26 — Distributed Transactions: Two-Phase Commit (2PC), Three-Phase Commit (3PC), and XA

## Difficulty

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson in this curriculum (a curriculum is a planned sequence of lessons). This is Chapter 26. It builds on earlier chapters, but the boxes like this one re-explain every term so you can read it on its own.

**Difficulty (label)** — A rating at the top of each chapter telling you how hard the material is, so you know how slowly to read. It is not a judgement of you; it just means "expect to read the tricky parts twice".

**Expert** — A difficulty level meaning the ideas go into fine detail that even many working programmers have never had to learn. Here it means: many moving parts, and you must think about what happens when things break.

**Principal (Engineer)** — One of the most senior job levels for a software engineer. Engineers are often ranked roughly like this: junior, mid-level, senior, staff, principal. A principal engineer makes decisions that affect many teams and many years (which technology to use, which risks are acceptable), so this curriculum teaches the deepest level of understanding.
- *Analogy:* a junior engineer lays bricks well; a principal engineer decides where the building goes and what could make it collapse.

**Arrow (→) in "Expert → Principal"** — The arrow means "a range from here to there". The chapter starts at Expert level and goes up to the level a Principal Engineer is expected to know.

</details>

Expert → Principal

## Importance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Computer / program / server** — A *computer* stores information and follows exact instructions to change it. A *program* is a set of such instructions. A *server* is simply a computer (usually without a screen) whose job is to answer requests from other computers or programs, such as "give me this customer's balance".
- *Analogy:* a server is like a bank teller who sits waiting for customers to walk up with requests.

**Data and database** — *Data* is any stored information (names, balances, orders). A *database* is a program that stores data in an organised way and lets other programs add, find, change and delete it safely. Common database products named in this chapter are PostgreSQL, MySQL and Oracle Database.
- *Analogy:* a giant, very strict filing cabinet with a clerk who guards it.

**Table, row** — Many databases keep data in *tables*, like spreadsheets. Each *row* is one record (one customer, one account); each column is one property (name, balance).
- *Example:* a row in an "accounts" table could be: id = 'A', balance = 500.

**Transaction** — A bundle of database changes that must be treated as ONE unit of work. Either all the changes in the bundle take effect or none of them do.
- *Example:* moving $100 from Alice to Bob is two changes: subtract 100 from Alice, add 100 to Bob. If only one happened, money would vanish or appear from nowhere, so both are wrapped in one transaction.

**Commit / abort (rollback)** — To *commit* a transaction means to make its changes permanent and visible. To *abort* (also called *roll back*) means to cancel it and undo every change as if it never started.
- *Analogy:* committing is pressing "Send" on an email; aborting is closing the draft and throwing it away.

**Atomic / atomicity** — "Atomic" comes from a Greek word meaning "cannot be cut". An *atomic* transaction can never be half-done: it is all-or-nothing. *Atomicity* is the name of that property. An *atomic commitment* protocol is a procedure that makes several computers agree on all-commit or all-abort.

**Node** — One participating computer (or one program instance on a computer) inside a larger system. Engineers say "the cluster has 5 nodes" to mean 5 machines working together.

**Network** — The cables and radio links that connect computers so they can send each other *messages* (small packets of data). Messages can arrive late, arrive twice, or never arrive. That unreliability is the root of almost every problem in this chapter.

**Distributed system** — A system where several nodes, connected by a network, cooperate to look like one system to the user.
- *Analogy:* a restaurant chain where each branch keeps its own notebook of orders but customers expect it to behave like one restaurant.
- *Why it matters:* this entire chapter is about keeping many nodes in agreement.

**Partition / shard (of a database)** — Splitting one huge database into smaller pieces, each stored on a different machine, so that no single machine has to hold everything. Each piece is called a *partition* or a *shard*.
- *Example:* customers A–M live on machine 1 and customers N–Z on machine 2. A transfer from "Alice" to "Zoe" then touches two partitions.
- *(Don't confuse with a "network partition", explained below — that is a different meaning of the same word.)*

**Storage engine / heterogeneous** — A *storage engine* is the internal part of a database that actually writes data to disk. *Heterogeneous* means "made of different kinds" — for example, one company running both Oracle and PostgreSQL, which do not share internal designs.

**Ledger / financial ledger** — A record of every money movement (who paid whom, how much). Ledgers must never be wrong, so they are the classic place where all-or-nothing transactions matter.

**SQL and distributed SQL** — *SQL* (Structured Query Language, said "sequel") is the standard language for asking a relational database to read or change data. A *distributed SQL database* is one that speaks SQL but spreads its data over many machines and still offers full transactions.

**Google Spanner, CockroachDB, YugabyteDB** — Three distributed SQL database products. *Spanner* is Google's, built to span the planet. *CockroachDB* (named because cockroaches are hard to kill) and *YugabyteDB* are open-source databases inspired by Spanner. They are mentioned because they solve the exact problem of this chapter in a modern way.

**Serializability** — A guarantee that when many transactions run at the same time, the final result is the same as if they had run one after another in some order. It stops two transactions from tangling each other's changes.
- *Analogy:* customers at a bank who might be served by many tellers at once, yet the result is as if they queued in a single line.

**Linearizability** — A guarantee that the system behaves as if there were only one copy of the data, and each operation takes effect at a single instant between when you asked and when you got the reply. Once a write finishes, every later read sees it.

**Eventual consistency** — A weaker promise: different copies may disagree for a short time, but if you wait long enough with no new changes they all become the same.
- *Analogy:* news spreading through a town; for a while some people know and others do not, but eventually everyone does.

**Microservices** — A way of building a large application as many small separate programs (services), each owning one job (orders, payments, inventory) and talking to the others over the network.

**Saga** — A way to achieve a multi-step business operation across several services WITHOUT one big locked transaction. Each step commits on its own; if a later step fails, earlier steps are undone by running "compensating" steps (like issuing a refund). It trades instant consistency for flexibility. This is the main alternative to the protocols in this chapter.

**Protocol** — An agreed-upon set of rules for a conversation between computers: who speaks first, what messages exist, what to do on silence.
- *Analogy:* the etiquette of a phone call: "Hello?" ... "Hi, it's me" ... "Goodbye".

**Two-Phase Commit (2PC)** — The classic protocol for making several nodes agree on all-commit or all-abort. It has two phases: first ask everybody "can you do it?", then, if all said yes, tell everybody "do it".
**Coordinator and participant** — The *coordinator* is the node that runs the conversation and makes the final decision; the *participants* are the other nodes that do the actual work and vote.
- *Analogy:* a wedding officiant (coordinator) asking two partners (participants) for their "I do".
- *Why "canonical" in the text:* it means "the standard, textbook example".

**Synchronous / blocking protocol** — *Synchronous* means each step waits for a reply before moving on. A *blocking* protocol is one where, if something goes wrong, nodes can be forced to wait and do nothing useful until it is fixed.
- *Analogy:* standing at a locked door with no key, waiting for the one person who has it.

**Lock / row lock / exclusive lock** — A *lock* is a "reserved" sign a database puts on data so nobody else changes it while a transaction is working on it. A *row lock* reserves one row. An *exclusive* lock lets only its owner touch the row (even reading may wait).
- *Example:* while Alice's balance is being changed, nobody else can change it, otherwise two changes could overwrite each other.

**Crash / critical window** — A *crash* is a sudden failure (power loss, software bug) that stops a node mid-task. The *critical commit window* is the short stretch of time during 2PC when a crash is most harmful: after everyone voted yes but before the final decision arrives.

**Indefinitely** — Without any end point; waiting "forever" or until a human steps in.

**Connection and connection pool** — A *connection* is an open line between a program and a database; opening one is slow, and each database allows only a limited number at once. A *connection pool* is a ready-made set of reusable connections shared by the program's threads. When the pool is *exhausted* (all connections in use, all waiting on locks), new requests cannot talk to the database at all.

**Cascading failure** — A chain reaction: one failure causes the next part to overload and fail, which causes the next, until a whole platform is down.
- *Analogy:* dominoes.

**Three-Phase Commit (3PC)** — A 1981 attempt to improve 2PC by adding a third phase so nodes never get stuck. It works only on perfect networks and fails on real ones (explained in this chapter).

**Network partition** — A failure where the network splits into groups of nodes that are each still alive but cannot talk to each other. Each group may wrongly think the other has died.

**X/Open XA** — An industry standard (a published agreement) that defines how a transaction manager program and different databases should speak 2PC to each other, so that products from different companies can take part in one transaction.

**Consensus algorithms (Paxos, Raft)** — Procedures that let a group of nodes agree on one value (such as "who is the leader" or "what is the next log entry") even when some nodes crash, as long as a majority is alive. Paxos is the older, famously hard one; Raft was designed to be easier to understand.
- *Why it matters:* modern databases put 2PC on top of them so no single crash can freeze the system.

**Mission-critical / "Must Know" / exhaustive** — *Mission-critical* means the business stops or loses serious money if it fails (banking, payments). "Must Know" is the curriculum's importance label for topics every engineer at this level is expected to know. *Exhaustive* means complete, leaving nothing out.

**Heterogeneous storage engines, enterprise banking** — *Enterprise* means large-company software. Banks often run many different database products from different decades; atomic transactions across all of them are hard, which is why this chapter exists.

</details>

**Must Know** — While eventually consistent patterns like Sagas dominate modern loosely-coupled microservices, atomic transactions spanning multiple distinct database partitions, financial ledgers, or heterogeneous storage engines remain an absolute requirement in mission-critical systems. Distributed SQL databases (Google Spanner, CockroachDB, YugabyteDB) and enterprise banking systems rely on distributed atomic commitment protocols to guarantee serializability and linearizability. Two-Phase Commit (2PC) is the canonical protocol that guarantees that a transaction across multiple nodes either commits everywhere or aborts everywhere. However, 2PC is notoriously perilous: it is a **synchronous, blocking protocol**. If the transaction coordinator crashes during the critical commit window, participants hold exclusive database row locks indefinitely, exhausting connection pools and causing platform-wide cascading failure. A Principal Engineer must possess exhaustive knowledge of 2PC failure mechanics, understand why Three-Phase Commit (3PC) fails in partitioned networks, navigate the X/Open XA standard, master how modern distributed SQL engines make 2PC non-blocking by layering it over consensus algorithms (Paxos/Raft), and definitively decide when to use 2PC versus Sagas.

## Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prerequisites** — Things you are expected to know before starting. This list points to other chapters. The boxes in this chapter re-explain the ideas you need, so you can still follow along if you have not read them.

**Chapter numbers (Chapter 07, 08, 12, 18, 20, 23)** — Cross-references to other lessons of the curriculum, such as "Chapter 07 — Storage Engines and Database Internals".

**Database / transaction / commit** — A *database* is a program that stores and protects data; a *transaction* is a group of changes treated as all-or-nothing; to *commit* is to make them permanent. *(explained fully in "Importance" above)*

**Storage engine** — The part of a database that writes data to disk and reads it back. *(explained fully in "Importance" above)*

**Write-Ahead Logging (WAL)** — A safety rule: before a database changes its real data, it first writes a note describing the change into an append-only file (the *log*) on disk. If the machine crashes, on restart the database reads the log to finish or undo what was in progress.
- *Analogy:* a chef who writes "about to fry the fish" on a notepad before starting, so a replacement chef knows exactly where things stand.
- *Why it matters:* 2PC depends on logs to remember votes and decisions after a crash.

**ACID** — The four promises of a good database transaction: *Atomicity* (all-or-nothing), *Consistency* (rules such as "balance cannot be negative" always hold), *Isolation* (simultaneous transactions don't see each other's half-finished work), and *Durability* (once committed, it survives a crash).
- *Example:* after "Transfer succeeded" is shown, a power cut must not bring the old balance back.

**Consistency (in these chapters)** — Depending on context it means "rules always hold" (the C in ACID) or "all copies of data agree". Chapter 08 is about the second meaning.

**Linearizability** — The behaviour of a distributed system that acts like a single copy of the data where each operation happens at one instant. *(explained fully in "Importance" above)*

**Consensus** — Getting several nodes to agree on one value despite crashes. *(explained fully in "Importance" above; Paxos and Raft are examples)*

**CAP theorem** — A famous result: when a network partition happens, a distributed data system must choose between staying *consistent* (all copies agree) and staying *available* (still answering requests); it cannot have both at that moment.

**FLP Impossibility** — A mathematical proof (by Fischer, Lynch and Paterson, 1985) that in a fully *asynchronous* network (where message delay has no upper limit) no algorithm can guarantee agreement if even one node might crash. Real systems get around it using timeouts and randomness.
- *Analogy:* you cannot tell the difference between a friend who is very slow to reply and a friend who has vanished.

**Two-Phase Locking (2PL)** — A way to make transactions safe: a transaction first *grows* by collecting all the locks it needs and only then *shrinks* by releasing them, never taking a new lock after it has released one. (This is a different thing from Two-Phase Commit, even though the names sound alike.)

**Isolation levels** — Dials that control how strongly simultaneous transactions are separated from each other. Stronger levels (like *serializable*) are safest but slower; weaker ones are faster but allow odd effects. *Serializability* means the result equals running transactions one at a time.

**Compensating transaction / Saga** — An action that semantically undoes an earlier committed step (a refund compensates for a charge). A *Saga* is a chain of local transactions with compensations as the undo mechanism. *(explained fully in "Importance" above)*

**Dual-write problem** — The bug that appears when a program must update two separate systems (say a database and a message queue) and has no shared transaction: one write may succeed and the other fail, leaving them disagreeing.

**Fencing token** — A number that keeps increasing; a resource refuses any request carrying a smaller number than one it has already seen. It stops a "zombie" (an old, slow node that thinks it is still in charge) from doing damage.

**Idempotency** — An operation is *idempotent* if doing it twice has the same effect as doing it once (setting a value to 5 is idempotent; adding 1 is not). It makes retrying safe.

**Raft / Paxos** — Two consensus algorithms. *(explained fully in "Importance" above)*

</details>

- Chapter 07 — Storage Engines and Database Internals (Write-Ahead Logging, ACID transactions)
- Chapter 08 — Consistency, Consensus, and CAP (Linearizability, FLP Impossibility)
- Chapter 12 — SQL Databases at Scale (Two-Phase Locking, isolation levels, serializability)
- Chapter 18 — Saga, CQRS, and Event Sourcing (Compensating transactions vs. ACID transactions)
- Chapter 20 — Distributed Transactions and Idempotency (Dual-write problem, fencing tokens)
- Chapter 23 — Advanced Consensus: Raft, Paxos, and Distributed Coordination (Consensus vs. Atomic Commitment)

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Learning objective** — A sentence stating what you will be able to do after finishing. Use the list as a checklist.

**Differentiate mathematically and operationally** — "Tell apart" in two ways: *mathematically* (using precise definitions and proofs) and *operationally* (by describing what the machines actually do, step by step).

**Consensus Problem** — The task of getting a group of nodes to agree on ONE value, where a majority is enough and a few failures are tolerated. Example: "who is the leader?"

**Atomic Commitment Problem** — The task of getting a group of nodes to agree on all-commit or all-abort for one transaction. Here EVERY node must say yes; a single "no" cancels everything. *(Atomic = all-or-nothing, as explained in the section "Importance" above.)*

**Two-Phase Commit (2PC), Prepare phase, Commit/Abort phase** — The protocol where *phase 1 (Prepare)* asks every participant "can you commit?", and *phase 2 (Commit/Abort)* tells them the final verdict. *(explained fully in "Importance" above)*
- *Example:* prepare = "Are you all ready to sign?"; commit = "Everyone sign now."

**Coordinator and participant** — The node that leads the protocol, and the nodes that vote and do the work. *(explained fully in "Importance" above)*

**Write-Ahead Logging (WAL) rules** — Specific rules about what each node must write into its log, and when, so that after a crash it can find out how far it had got. *(WAL explained fully in "Prerequisites" above)*

**Indefinite Blocking Problem** — The flaw in 2PC where, if the coordinator crashes at the wrong moment, participants must wait without any time limit while holding locks.

**Crash failure / crash-stop assumption** — A model in which a broken node simply stops (it does not lie or send garbage), and may or may not come back. "Under crash-stop assumptions" means "if the only failures are nodes stopping".

**Network partition and split-brain** — A *network partition* splits nodes into groups that cannot hear each other. *Split-brain* is the disaster that follows when each group makes a different decision, e.g. one group commits and the other aborts. *(Partition explained fully in "Importance" above)*
- *Analogy:* two halves of a company each decide independently to fire and hire the same person.

**Prove** — Here it means a logical argument showing the claim must be true, not just an example.

**X/Open XA** — The industry standard for running 2PC across different databases. *(explained fully in "Importance" above)*

**PostgreSQL and MySQL** — Two widely used free, open-source relational databases (databases that store data in tables). Big companies and startups use them. Both support XA-style two-phase commit with their own commands.

**Native syntax / `PREPARE TRANSACTION` / `COMMIT PREPARED`** — *Native syntax* means the commands built into the database itself. In PostgreSQL, `PREPARE TRANSACTION 'name'` performs phase 1 (do the work, take the locks, save everything to disk, but do not finish) and `COMMIT PREPARED 'name'` performs phase 2 (finish and make it permanent). Both are SQL commands, written in capital letters by convention.
- *Analogy:* `PREPARE TRANSACTION` is putting a signed contract in an envelope and sealing it; `COMMIT PREPARED` is posting it.

**Consensus-Backed 2PC** — A modern variant: you still run 2PC, but each participant and the coordinator's decision record are stored on a group of machines kept in sync by a consensus algorithm (Raft/Paxos), so a single crash cannot freeze things.

**Google Spanner / CockroachDB** — Distributed SQL databases that use that pattern. *(explained fully in "Importance" above)*

**Non-blocking and fault-tolerant** — *Non-blocking* = nobody has to wait forever; *fault-tolerant* = the system keeps working correctly despite failures.

**Distributed deadlock** — A standoff across several machines in which transaction 1 holds a lock that transaction 2 needs, while transaction 2 holds one that transaction 1 needs, so neither can ever continue.
- *Analogy:* two cars each blocking the other at a narrow bridge.

**Wound-Wait and Wait-Die** — Two simple rules that use transaction age (a timestamp, i.e. the time it started) to decide who waits and who is cancelled when two transactions want the same lock, so deadlocks cannot form. *(details in "7. Distributed Deadlocks: Wound-Wait vs. Wait-Die" later)*

**Timestamp ordering** — Ranking transactions by when they started so that older transactions get priority.

**Decision framework** — A checklist of questions that leads you to a choice. Here it helps you choose between 2PC, consensus-backed 2PC, and Sagas.

</details>

By the end of this chapter you will be able to:

1. Differentiate mathematically and operationally between the **Consensus Problem** and the **Atomic Commitment Problem**.
2. Deconstruct the **Two-Phase Commit (2PC)** protocol:
   - Prepare Phase vs. Commit/Abort Phase
   - Write-Ahead Logging (WAL) rules for Coordinator and Participants
   - The **Indefinite Blocking Problem** under coordinator crash failure
3. Analyze **Three-Phase Commit (3PC)** and prove why it eliminates blocking under crash-stop assumptions but causes catastrophic split-brain under network partitions.
4. Implement and manage **X/Open XA** transactions using PostgreSQL and MySQL native syntax (`PREPARE TRANSACTION`, `COMMIT PREPARED`).
5. Design modern **Consensus-Backed 2PC** (the Google Spanner / CockroachDB pattern) to make distributed atomic transactions non-blocking and fault-tolerant.
6. Resolve distributed deadlocks using **Wound-Wait** and **Wait-Die** timestamp ordering algorithms.
7. Formulate a definitive decision framework choosing between 2PC, Consensus-Backed 2PC, and Sagas.

---

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Core banking system** — The central software a bank uses to keep every customer's account balance and process money movements. If it is wrong, real money is lost.

**Oracle Database / PostgreSQL** — Two relational database products: Oracle is a commercial product common in large enterprises; PostgreSQL ("Postgres") is free and open source. The story picks two different ones to stress that the two databases know nothing about each other.

**SQL statement: `UPDATE accounts SET balance = balance - 10000000 WHERE id = 'A'`** — A command in SQL, the database language. Word by word:
- `UPDATE accounts` — change existing rows in the table named *accounts*.
- `SET balance = balance - 10000000` — set the *balance* column to its current value minus ten million.
- `WHERE id = 'A'` — only for the row whose *id* is 'A'. Without WHERE, every row would change.
- *Note:* the backslash in `\$10,000,000` is only there to display a dollar sign in Markdown.

**Transatlantic fiber cable** — The glass-fibre cables on the ocean floor that carry internet traffic between America and Europe. If one is cut, the two banks cannot talk.

**Constraint violation** — Breaking a rule the database enforces (for example "balance cannot go below zero"). The database then refuses (aborts) the change.

**Local ACID transaction** — A transaction handled by a single database. *Local* means one database engine; it can guarantee all-or-nothing only for its own data. *(ACID, commit, abort explained fully in "Prerequisites" and "Importance" above)*

**WAL (Write-Ahead Log)** — The on-disk notebook where a database records what it is about to do so it can recover after a crash. *(explained fully in "Prerequisites" above)*

**Lock manager** — The part of a database that hands out and tracks locks. *(Lock explained fully in "Importance" above)* Each database has its own, and they cannot see each other's locks.

**Deployment (naive deployment)** — Putting software into real use. *Naive* means done in the simplest way without thinking about failure cases.

**Payment gateway** — The service that connects a shop's checkout to banks and card companies to charge money.

**Shard** — One slice of a split-up database, stored on its own machine. *(explained fully in "Importance" above, under "Partition / shard")*

**Black Friday / concurrent transactions** — Black Friday is the huge shopping day when traffic spikes. *Concurrent* means happening at the same time: "10,000 concurrent transactions" are 10,000 purchases in flight simultaneously.

**Transaction Coordinator / `PREPARE` / `VOTE_COMMIT`** — The coordinator is the node leading the protocol. `PREPARE` is the message "get ready, and tell me if you can commit". `VOTE_COMMIT` is a participant's "yes, I can; I promise I will commit if told to". *(2PC explained fully in "Importance" above)*

**Kernel panic** — A fatal error in the operating system's core (the *kernel*) that makes the whole machine stop instantly. The operating system is the master program (Windows, Linux, macOS) that runs everything else.

**`PREPARED` state** — The in-between state of a participant that has voted yes: it holds its locks and has saved its work, but does not yet know the verdict.

**Unilaterally** — Acting on your own, without agreement from others. Participants "cannot unilaterally commit or abort", because that could contradict the others.

**Thread** — One strand of work inside a running program. A web server uses many threads to handle many customers at once. A thread that is *blocked* is paused, waiting for something (like a lock) and doing nothing else.

**Connection pool / exhaust** — A shared stock of database connections; when they are all taken, nobody else can get one. *(explained fully in "Importance" above)*

**Restored from the WAL** — After a restart, the database re-reads its log and reconstructs the locks and transactions that were in progress. That is why a restart does NOT free prepared transactions.

**Operator** — A human responsible for running the system in production (often on call).

**`ROLLBACK PREPARED`** — The PostgreSQL command that cancels a prepared transaction and frees its locks. A human must often run it by hand in this disaster.

**Mission-critical / atomic commitment / blocking nature** — Systems that cannot be allowed to fail; the all-or-nothing agreement across machines; and the tendency of 2PC to leave nodes stuck waiting. *(explained fully in "Importance" above)*

</details>

Imagine a core banking system transferring \$10,000,000 from an account in Bank A (running Oracle Database in New York) to Bank B (running PostgreSQL in London).
- The operation requires two writes:
  1. `UPDATE accounts SET balance = balance - 10000000 WHERE id = 'A'` (Bank A)
  2. `UPDATE accounts SET balance = balance + 10000000 WHERE id = 'B'` (Bank B)
- If Bank A commits its update and the transatlantic fiber cable is severed before Bank B commits, **\$10,000,000 has vanished into thin air**.
- If Bank B commits and Bank A rolls back due to a constraint violation, **\$10,000,000 has been illegally created out of nothing**.

Local database ACID transactions cannot help: each database engine has its own local WAL, its own lock manager, and zero knowledge of the other database.

Now consider the naive deployment of Two-Phase Commit (2PC):
- A financial payment gateway deploys 2PC across 4 database shards to process high-value purchases.
- During Black Friday, with 10,000 concurrent transactions holding row locks, the **Transaction Coordinator server suffers a sudden kernel panic** immediately after issuing `PREPARE` commands.
- The 4 database shards have voted `VOTE_COMMIT`. Because the coordinator is dead, **the database shards cannot unilaterally commit and cannot unilaterally abort**.
- They must remain in the `PREPARED` state, **holding exclusive row locks on thousands of customer records**.
- Incoming customer requests attempt to access those locked rows. Threads block. Connection pools exhaust. Within 45 seconds, all 4 database shards run out of connections and crash.
- Even when database nodes are restarted, **the locks are restored from the WAL in the `PREPARED` state**, immediately re-freezing the database until an operator manually inspects the system logs and executes `ROLLBACK PREPARED`.

Understanding how distributed atomic commitment works, where it breaks, and how to engineer around its blocking nature is essential for building mission-critical transactional platforms.

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mental model** — A simplified picture in your head that lets you predict how something behaves without knowing every detail. A good mental model is like a map: not the territory, but good enough to navigate.

**Consensus (Raft/Paxos)** — Getting a group of nodes to agree on one value; success needs only a *majority*. *(explained fully in "Importance" above)*

**Majority rules; minority can be ignored** — With 5 nodes, 3 agreeing is enough. The 2 others can be crashed, slow or disagree and the system still moves on. This is called having a *quorum* (the minimum number of votes needed to make a decision).

**Atomic Commitment (2PC)** — All-or-nothing agreement across nodes: every participant must say yes. *(explained fully in "Importance" above)*

**Universal veto power** — "Veto" is the right to block a decision alone. Here, any single participant can cancel the whole transaction by voting no.
- *Analogy:* a jury that must be unanimous: one dissenter stops the verdict.

**Polar opposites** — The text uses this phrase to stress that the two problems have opposite rules (majority vs. everyone). *Note:* in theory the two problems are actually closely related (a consensus algorithm can be used to build a reliable atomic-commit protocol, which is exactly what Spanner does later in this chapter). So read "opposite" as "very different in their voting rules", not "unrelated".

**Autonomy** — A participant's freedom to decide for itself. In 2PC each participant gives it up after voting yes.

**Participant / coordinator / locks** — The voters and the decision-maker, and the "reserved" signs on data. *(explained fully in "Importance" above)*

**Phase 1 and the YES vote** — The first round of 2PC where each participant answers "can you commit?". Saying yes is a binding promise.

**Hostage state** — A figure of speech for the `PREPARED` state: the participant has promised to commit if told to, so it cannot back out, and it must keep its locks until the coordinator speaks.

**Verdict** — The final decision (commit or abort) delivered by the coordinator.

</details>

> **Consensus and Atomic Commitment are polar opposites in distributed systems theory: Consensus (Raft/Paxos) is about *agreement among equals where a majority rules and minorities can be ignored*. Atomic Commitment (2PC) is about *universal veto power: every participant must say YES, and a single failure forces complete rollback*. In 2PC, every participant surrenders its autonomy: once a node votes YES in Phase 1, it enters a hostage state where it cannot unilaterally release its locks until the coordinator delivers the final verdict.**

---

## Intuition

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Intuition** — A gut-level, everyday-life explanation that comes before the technical details.

**Analogy** — Explaining something unfamiliar by comparing it with something familiar. The wedding scene below is an analogy for 2PC; it is not literally how computers work.

**Multi-party contract signing** — A situation where several people must all sign for a deal to be valid; if one refuses, no one is bound. That is exactly what a distributed transaction is.

**Participants / coordinator (here: the partners and the Officiant)** — Participants are the voters; the coordinator (the officiant) runs the ceremony and announces the result. *(explained fully in "Importance" above)*

**Phase 1 (Prepare)** — The part where each participant is asked if they are ready, and each answer is a promise.

**`VOTE_COMMIT`** — The yes-vote message in 2PC. *(explained fully in "Importance" above)* Here it is the "I do".

**`GLOBAL_COMMIT`** — The coordinator's final message to everyone meaning "the transaction is officially committed; apply your changes". Here it is "I now pronounce you married".

**Acquire exclusive locks** — Take "reserved" signs that nobody else may override. In the analogy: while engaged to one person, you may not marry another. *(Locks explained fully in "Importance" above)*

**Coordinator crash** — The coordinator suddenly stops working. In the analogy, the Officiant faints before speaking the final words.

**Limbo** — A state of being stuck with no way forward or back. Participants in `PREPARED` state with a dead coordinator are in limbo.

**Authorized surrogate / check the notes** — A replacement coordinator (or a restarted one) who reads the original coordinator's saved log to learn what was decided. This is the real fix for limbo in 2PC: someone must read the coordinator's disk log.

**Indefinitely** — Without any limit. The partners could be stuck "indefinitely" because nothing in the basic protocol times out safely. *(explained fully in "Importance" above)*

</details>

Think of distributed transactions like a real-world multi-party contract signing ceremony:

**The Wedding Ceremony Analogy (Two-Phase Commit):**
- **Participants:** Partner 1 and Partner 2.
- **Coordinator:** The Officiant.
- **Phase 1 (Prepare):** The Officiant asks Partner 1: *"Do you take...?"* Partner 1 says *"I do"* (VOTE_COMMIT). The Officiant asks Partner 2: *"Do you take...?"* Partner 2 says *"I do"* (VOTE_COMMIT).
  - *The Catch:* By saying *"I do"*, each partner promises they will not leave the room or marry someone else (they acquire exclusive locks on their marital status).
- **Phase 2 (Commit):** The Officiant declares: *"By the power vested in me, I now pronounce you married"* (GLOBAL_COMMIT). Both are legally wed.
- **The Coordinator Crash Disaster:**
  What if both partners say *"I do"*, and right before the Officiant speaks the final words, the Officiant **collapses unconscious from a heart attack**?
  - Partner 1 cannot say: *"Well, I guess the wedding is off, I'm going to marry someone else."* (Partner 2 might have heard the Officiant whisper *"married"* before fainting).
  - Partner 2 cannot assume they are married.
  - **Both partners are stuck in limbo.** They cannot leave, they cannot marry anyone else, and they cannot undo their vows. They must stand at the altar indefinitely until the Officiant wakes up or an authorized surrogate arrives to check the Officiant's notes.

---

## Visual Explanation

### 1. Two-Phase Commit (2PC) Execution Flow

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Sequence diagram (how to read the picture)** — The drawing shows three vertical lines, one per machine, with time flowing from top to bottom. Arrows (`──►` and `◄──`) are messages going from one machine to another. Text in square brackets, like `[Acquire Row Locks]`, is something a machine does by itself without sending a message. The `▼` at the bottom marks the end of time.

**Coordinator** — The machine that runs the whole protocol and makes the final decision. Here it is the leftmost line.

**Participant (DB 1, DB 2)** — A machine that holds some of the data, does its part of the work, and votes. Here each participant is a database ("DB" = database): participant 1 holds Alice's balance, participant 2 holds Bob's.

**WAL (Write-Ahead Log)** — A file on disk where a machine writes a note of what it is about to do or has decided, *before* doing it. If it crashes, it re-reads the file on restart to know where it stood. Writing "to its WAL" is how a node makes a promise survive a power cut.
- *Analogy:* a ship's logbook: whatever happens, the captain writes it down first.

**`START_2PC`** — A log entry written by the coordinator saying "I have begun transaction X". "2PC" = Two-Phase Commit, the protocol being drawn.

**`PREPARE` (message)** — The first-phase message: "Please make yourself ready to commit transaction X and tell me whether you can." Sent to both participants (the two arrows labelled step 2).

**Execute query locally** — Each participant runs its piece of the transaction (e.g. subtract 500 from Alice) on its own data, without making it permanent yet. A *query* is any command sent to a database.

**Row lock** — A reservation on one row so nobody else can change it meanwhile. *(Lock: a "reserved" sign; row = one record in a table)* The participants take these in step "Acquire Row Locks".

**UNDO/REDO log records** — Two kinds of notes in the WAL. The *undo* record stores the OLD value (so the change can be cancelled); the *redo* record stores the NEW value (so the change can be re-applied after a crash). Saving both lets the participant finish the job either way, no matter what happens.

**`VOTE_COMMIT`** — The participant's "yes, I am able to commit". It writes this to its WAL first, then sends it. After that, it has promised it can still commit later, even if it reboots.

**Reply / vote** — The answer message sent back to the coordinator. The coordinator counts the votes.

**`GLOBAL_COMMIT`** — The coordinator's decision "everybody voted yes, so commit". It is written to the coordinator's WAL *before* being sent, so even if the coordinator crashes the next moment, the decision is not lost.

**Apply changes permanently / release row locks** — Once a participant hears `GLOBAL_COMMIT`, it makes its change visible to everybody and removes its "reserved" signs so other transactions may proceed.

**`COMMITTED` (log entry)** — The participant's note "I have finished committing".

**`ACK` (acknowledgement)** — A tiny reply meaning "I received your message and acted on it." The coordinator collects ACKs to know every participant is finished.

**`END_TRANSACTION`** — The coordinator's last log entry: "everyone has confirmed; I can forget this transaction." Until it is written, the coordinator must remember the transaction in case it must resend the decision.

**Numbered steps 1–7** — The order things happen. Notice the two parallel arrows with the same number: the coordinator sends to both participants at about the same time.

</details>

```
COORDINATOR                          PARTICIPANT 1 (DB 1)             PARTICIPANT 2 (DB 2)
    │                                         │                                │
    │ 1. Write "START_2PC" to WAL             │                                │
    │─── 2. Send "PREPARE" ──────────────────►│                                │
    │─── 2. Send "PREPARE" ───────────────────────────────────────────────────►│
    │                                         │                                │
    │                                         │ [Execute query locally]        │ [Execute query locally]
    │                                         │ [Acquire Row Locks]            │ [Acquire Row Locks]
    │                                         │ [Write UNDO/REDO to WAL]       │ [Write UNDO/REDO to WAL]
    │                                         │ [Write "VOTE_COMMIT" to WAL]   │ [Write "VOTE_COMMIT" to WAL]
    │◄── 3. Reply "VOTE_COMMIT" ──────────────│                                │
    │◄── 3. Reply "VOTE_COMMIT" ───────────────────────────────────────────────│
    │                                         │                                │
    │ 4. All Voted YES:                       │                                │
    │    Write "GLOBAL_COMMIT" to WAL         │                                │
    │─── 5. Send "GLOBAL_COMMIT" ────────────►│                                │
    │─── 5. Send "GLOBAL_COMMIT" ─────────────────────────────────────────────►│
    │                                         │                                │
    │                                         │ [Apply changes permanently]    │ [Apply changes permanently]
    │                                         │ [Release Row Locks]            │ [Release Row Locks]
    │                                         │ [Write "COMMITTED" to WAL]     │ [Write "COMMITTED" to WAL]
    │◄── 6. Send "ACK" ───────────────────────│                                │
    │◄── 6. Send "ACK" ────────────────────────────────────────────────────────│
    │                                         │                                │
    │ 7. Write "END_TRANSACTION" to WAL       │                                │
    ▼                                         ▼                                ▼
[Transaction Complete]                   [Locks Released]                 [Locks Released]
```

### 2. The Fatal Indefinite Blocking State

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Fatal** — Deadly for the system; here it means a flaw that can bring the whole thing down.

**Indefinite blocking** — A participant that must wait with no time limit because the thing it waits for (the coordinator's verdict) may never come. *(Blocking: forced waiting, nothing useful happens.)*

**Coordinator hardware crash** — The machine running the coordinator suddenly dies (the large `X` in the picture marks the dead line). Compare with a software crash: hardware crashes can mean the machine is gone for minutes or hours.

**`PREPARE` / `VOTE_COMMIT`** — The first-phase question and the "yes" answer. *(explained fully in "1. Two-Phase Commit (2PC) Execution Flow" above)*

**`PREPARED` status** — The state of a participant after it has voted yes but before it learns the verdict. It holds its locks and has promised it can commit.

**Locks held (Row 42, Row 99)** — Each participant holds a lock on the row it changed (row numbers 42 and 99 are examples). Nobody else can touch those rows.

**Cannot commit / cannot abort** — The dilemma. Participant 1 cannot commit because the coordinator may have decided to abort (maybe participant 2 voted no). Participant 2 cannot abort because the coordinator may have decided to commit and already told participant 1. Any guess could break the all-or-nothing rule.

**Connection pools saturate** — Meanwhile new customer requests arrive and wait for the locked rows; each waiting request keeps a database connection open, until every connection is in use. *(A connection pool is a shared set of reusable links to the database; "saturate" = completely full.)*

**Lock contention** — Many transactions fighting over the same locks. When locks are never released, contention becomes a traffic jam, and the system "crashes under lock contention".

**Box-drawing symbols (`│ ▼ └ ┬ ┘`)** — Just lines and arrows drawn with text characters to form the picture.

</details>

```
COORDINATOR                          PARTICIPANT 1                    PARTICIPANT 2
    │                                         │                                │
    │─── 1. PREPARE ─────────────────────────►│                                │
    │─── 1. PREPARE ──────────────────────────────────────────────────────────►│
    │                                         │                                │
    │◄── 2. VOTE_COMMIT ──────────────────────│                                │
    │◄── 2. VOTE_COMMIT ───────────────────────────────────────────────────────│
    │                                         │                                │
    │ 3. [COORDINATOR HARDWARE CRASHES!]      │                                │
    X                                         │                                │
                                              │                                │
                                       [STATUS: PREPARED]               [STATUS: PREPARED]
                                       Locks Held: Row 42               Locks Held: Row 99
                                              │                                │
                                              ▼                                ▼
                                       CANNOT COMMIT!                   CANNOT ABORT!
                                  (Did Coordinator abort?)         (Did Coordinator commit?)
                                              │                                │
                                              └───────────────┬────────────────┘
                                                              ▼
                                                   BLOCKED INDEFINITELY!
                                             Connection pools saturate...
                                             System crashes under lock contention.
```

---

## Core Concepts

### 1. Consensus vs. Atomic Commitment

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Consensus** — A group of machines agreeing on ONE value (who is the leader, what is the next log entry, what is the stored value) even when some machines fail. It is satisfied once a majority agrees.
- *Analogy:* a committee that decides by majority vote; absent members do not stop the vote.

**Atomic commitment** — A group of machines agreeing to do something all together or not at all. It is satisfied only when everyone says yes.
- *Analogy:* a group trip that is cancelled if even one person pulls out.

**Distributed consensus examples: Raft, Paxos** — Two well-known consensus algorithms (precise step-by-step recipes). *Raft* picks a leader that copies a log (a list of changes) to followers; *Paxos* reaches the same goal with a different, harder-to-follow design. They are mentioned because modern databases use them for high availability.

**Atomic commitment examples: 2PC, 3PC** — Two-Phase Commit and Three-Phase Commit: the protocols that give atomic commitment. *(explained fully in sections 2 and 4 below)*

**Value / state transition** — A *value* is a piece of data (like "leader = node 3"). A *state transition* is one step that moves a system from one situation to the next (e.g. balance 500 → 400). Consensus picks a value; atomic commitment decides whether a transition may happen on all machines.

**Leader** — The one node in a group that is in charge for a period of time; the others follow.

**Quorum** — The smallest number of votes that is enough to decide. For consensus the quorum is a majority.

**Majority and the notation ⌊N/2⌋ + 1** — *N* is the number of nodes. `N/2` is half of them. The brackets `⌊ ⌋` mean "round down to a whole number" (called the *floor*). So with 5 nodes: ⌊5/2⌋ = ⌊2.5⌋ = 2, and 2 + 1 = 3. A majority of 5 is 3. With 4 nodes: ⌊4/2⌋ + 1 = 3 as well.
- *Why +1:* "more than half" must be strictly above half, so that two different majorities always overlap.

**`>50%`, `≤` (symbols)** — `>` means "more than"; `≤` means "less than or equal to". `>50%` means more than half.

**Unanimity (N out of N)** — Every single node must agree. With 5 participants, all 5 must vote yes.

**Fault tolerance and the formula ≤ ⌊(N−1)/2⌋** — *Fault tolerance* is how many nodes can fail while the system keeps working. For consensus with N = 5, ⌊(5−1)/2⌋ = 2 failures are tolerated, because 3 nodes remain for a majority. For atomic commitment, a failed participant during phase 1 simply means the transaction aborts.

**Minority node crashes / remains available** — As long as a majority of nodes are alive, a consensus system continues to answer requests. *(Available = still responding.)*

**Autonomy** — A node's right to decide by itself. A participant that has voted yes gives it up until the verdict arrives.

**`PREPARED` state** — Voted yes, now waiting for the verdict, holding locks.

**Linearizable metadata** — *Metadata* is "data about data" (e.g. which node is the leader, where a table lives). *Linearizable* means every reader always sees the latest value, as if there were one copy. *(Linearizability: as in the earlier chapters, it means the system acts like a single copy.)*

**Replicating logs** — Copying a list of changes to several machines in the same order so they all end up with identical data.

**Cross-partition database writes** — One transaction that changes data stored in more than one *partition* (slice) of a database. This needs atomic commitment.

**Heterogeneous resource coordination** — Making different kinds of systems (e.g. an Oracle database and a message broker) take part in one all-or-nothing action.

**Table (the one in this section)** — A comparison grid; columns line up the two problems so you can see the difference in the rules. The symbol `:---` is only formatting.

</details>

Many engineers confuse Consensus with Atomic Commitment. They solve fundamentally different problems with opposing mathematical constraints:

| Dimension | Distributed Consensus (Raft, Paxos) | Atomic Commitment (2PC, 3PC) |
| :--- | :--- | :--- |
| **Fundamental Question** | *"Which single value or leader should we agree on?"* | *"Can EVERY participant execute this state transition?"* |
| **Quorum Rule** | **Majority ($\lfloor N/2 \rfloor + 1$):** Agreement requires only $>50\%$ of nodes. | **Unanimity ($N$ out of $N$):** Every participant must vote YES. |
| **Fault Tolerance** | Tolerates minority node crashes ($\le \lfloor (N-1)/2 \rfloor$). Remains available. | **Zero crash tolerance in Phase 1.** If 1 participant dies, transaction aborts. |
| **Autonomy** | Nodes can reject or adopt values based on majority terms. | **Loss of autonomy.** A participant in the `PREPARED` state cannot unilaterally act. |
| **Primary Use Case** | Electing leaders, replicating logs, linearizable metadata. | Cross-partition database writes, heterogeneous resource coordination. |

---

### 2. Two-Phase Commit Protocol Specification

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Specification** — A precise written description of how something must work, detailed enough that two different teams could implement it and have their programs work together.

**Transaction Coordinator (TC)** — The node that leads the transaction. "TC" is just its abbreviation. *(Coordinator: the leader and decision maker)*

**Resource Manager (RM) / participant, P₁ … P_N** — A *resource manager* is a program that controls some data and can take part in a transaction (usually a database). The notation P₁, P₂, …, P_N means "participant 1, participant 2, up to participant number N". The small lowered numbers are *subscripts*, just labels; N is how many there are.

**Disk and persistent storage** — A *disk* (hard drive or SSD) keeps data even when the power is off ("persistent"), unlike memory (RAM), which forgets. A database writes important records to disk so they survive crashes.

**Write-Ahead Log (WAL)** — A file where the node records what it is about to do before doing it, so it can recover after a crash.

**`TransactionID`** — A unique label (like "tx_1001") for one transaction so that all messages and log entries can refer to it without confusion. Like a parcel tracking number.

**Message `PREPARE`** — The first-phase request: "Can you commit this? Get ready and answer."

**Constraints, foreign keys** — Rules the database enforces. A *constraint* is a rule like "balance must be at least 0". A *foreign key* is a rule that a value must refer to an existing row in another table (an order's customer must exist).

**Account balance check** — The participant verifies the business rule (e.g. enough money in the account).

**Exclusive write locks and Two-Phase Locking** — An *exclusive lock* stops anyone else from reading or changing the row. *Two-Phase Locking* is the rule "take all locks first, release only at the end", which protects transactions from interfering with each other. Notice that the locks are held until phase 2 of the commit protocol.

**Redo logs (new values) and undo logs (old values)** — Notes saved to disk so the change can be either re-applied or cancelled after a crash.

**`fsync()`** — A command to the operating system: "really write this data onto the physical disk now, and don't answer until it is safe." Normally a computer keeps data waiting in memory for speed and writes it later; if the power fails, it is lost. `fsync()` forces the safe write, but it is slow (milliseconds). Parentheses `()` mean it is a function (an action you can call).
- *Analogy:* not just putting a letter in the outbox, but walking to the post office and getting a signed receipt.
- *Why it matters:* the safety of 2PC relies on `fsync`, and its slowness limits speed.

**`VOTE_COMMIT` / `VOTE_ABORT`** — The two possible votes. Yes (I can commit, and I promise to if told) and No (I cannot, and I have already cancelled my work).

**Critical Contract / surrender the right to abort** — The binding promise made with a yes vote. After voting yes, the participant may no longer decide to abort by itself. It must be able to commit even after a power cut and restart, which is why everything was `fsync`ed first.

**`GLOBAL_COMMIT` / `GLOBAL_ABORT`** — The coordinator's final decisions for all participants: "commit everywhere" or "abort everywhere". Written to the coordinator's disk with `fsync()` before being sent, so a restart cannot forget it.

**Universal agreement (Case A)** — Every participant voted yes. Then the decision is commit.

**Dissent or timeout (Case B)** — *Dissent* means someone said no. A *timeout* is a time limit: if votes do not arrive within a set time, the coordinator gives up waiting and treats it as a no. Both lead to abort.

**Broadcast** — Sending the same message to everyone in the group.

**Application of the decision** — Each participant writes `COMMITTED` or `ABORTED` in its log, makes or cancels the changes, and releases its locks.

**`ACK` and `END_TRANSACTION`** — An *ACK* is "message received and done". When all ACKs are in, the coordinator writes `END_TRANSACTION` meaning "this transaction is fully finished and I can forget it".

**Phase 1 / Phase 2 (headings)** — Phase 1 = collecting votes (Prepare). Phase 2 = delivering the decision (Commit/Abort).

</details>

#### Phase 1: The Prepare Phase
1. The Transaction Coordinator (TC) writes a `START_2PC` record with a unique `TransactionID` to its local disk Write-Ahead Log (WAL).
2. TC dispatches a `PREPARE` message to all Resource Managers (participants $P_1, P_2, \dots, P_N$).
3. Each participant receives `PREPARE`:
   - It checks whether it can guarantee the transaction can commit: verifies table constraints, checks foreign keys, checks account balance.
   - It acquires **exclusive write locks** (Two-Phase Locking) on all affected rows.
   - It writes all redo logs (new values) and undo logs (old values) to persistent storage via `fsync()`.
   - **If successful:** It writes `VOTE_COMMIT` to its disk WAL and replies `VOTE_COMMIT` to the TC.
     *Critical Contract:* Once a participant votes `VOTE_COMMIT`, it **surrenders the right to abort**. It must guarantee it can commit even if power is cut and restored!
   - **If unsuccessful:** It writes `VOTE_ABORT` to its WAL, releases all locks, and replies `VOTE_ABORT` to the TC.

#### Phase 2: The Commit / Abort Phase
1. **The Decision:**
   - **Case A (Universal Agreement):** If the TC receives `VOTE_COMMIT` from **every single participant**, it writes a `GLOBAL_COMMIT` record to its WAL via `fsync()`.
   - **Case B (Dissent or Timeout):** If any participant votes `VOTE_ABORT`, or if the TC's timeout expires while waiting for votes, the TC writes a `GLOBAL_ABORT` record to its WAL via `fsync()`.
2. **The Broadcast:**
   - The TC broadcasts the decision (`GLOBAL_COMMIT` or `GLOBAL_ABORT`) to all participants.
3. **The Application:**
   - Each participant receives the decision, writes `COMMITTED` or `ABORTED` to its WAL, commits/rollbacks the local transaction, **releases all database locks**, and replies with an `ACK` to the TC.
4. **Cleanup:**
   - Once all `ACK` messages are received, the TC writes an `END_TRANSACTION` record to its WAL. The transaction is closed.

---

### 3. The 2PC Crash Recovery Protocol

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Crash recovery** — The steps a machine takes after it restarts following a crash, to get back to a correct state. The only thing it can trust is what it wrote to disk before the crash, because memory was wiped.

**Reboot** — Restarting a machine. After a reboot, all memory is empty, but files on disk remain.

**Write-Ahead Log (WAL)** — A file on disk where each node writes what it decides or promises *before* acting. After a reboot, the last entry tells it how far it got. *(explained fully in "1. Two-Phase Commit (2PC) Execution Flow" above)*

**"Last Log Entry" rules (the tables)** — Each row of the two box-drawn tables says: "if the last thing written in my log is X, then do Y". It is like a flowchart of one question: what did I last record?

**Coordinator recovery rules** —
- *No record or only `START_2PC`* — The coordinator never made a decision, so it is safe to cancel: broadcast `GLOBAL_ABORT`. (It never told anyone to commit.)
- *`GLOBAL_COMMIT` without `END_TRANSACTION`* — The decision to commit was made but it may not have reached everyone, so resend it.
- *`GLOBAL_ABORT` without `END_TRANSACTION`* — Same, but resend the abort.
- *`END_TRANSACTION`* — Everything was finished; nothing to do. *(Broadcast = send to everybody.)*

**Participant recovery rules** —
- *No record / unprepared local queries* — It never promised anything, so it can roll back (undo) and free its locks.
- *`VOTE_ABORT`* — It had already said no, so roll back.
- *`COMMITTED` / `ABORTED`* — Already finished correctly.
- *`VOTE_COMMIT` (the Prepared State)* — The dangerous case: it promised to commit but does not know the verdict, so it must contact the coordinator and keep every lock until told. *(Rollback = undo all changes of the transaction.)*

**Unilateral** — "On its own". A participant in the prepared state cannot decide alone.

**The warning symbol ⚠️ and `BLOCKED`** — A flag marking the one state where the participant is stuck.

**High-availability systems and SLAs** — *High availability* means designed to stay up almost all of the time. An *SLA* (Service Level Agreement) is a promise to customers about uptime or speed (e.g. "99.99% available"). A protocol that can freeze indefinitely cannot satisfy such promises.

**Atomicity violation** — Breaking the all-or-nothing rule: some nodes commit and others abort the same transaction. *(Atomicity explained fully in "Importance" above)*

**Blocking protocol** — A protocol in which a failure can leave participants unable to make progress. *(explained fully in "Importance" above)*

**Paralyzed** — Here: unable to decide in either direction.

</details>

What happens when nodes crash and recover? The exact behavior is governed by the Write-Ahead Log on disk.

```
COORDINATOR RECOVERY RULES (On Reboot):
┌────────────────────────────────────────┬────────────────────────────────────────┐
│ Last Log Entry in Coordinator WAL      │ Recovery Action                         │
├────────────────────────────────────────┼────────────────────────────────────────┤
│ No record or only "START_2PC"          │ Broadcast GLOBAL_ABORT to all nodes.   │
├────────────────────────────────────────┼────────────────────────────────────────┤
│ "GLOBAL_COMMIT" (No "END_TRANSACTION") │ Re-broadcast GLOBAL_COMMIT to all.     │
├────────────────────────────────────────┼────────────────────────────────────────┤
│ "GLOBAL_ABORT"  (No "END_TRANSACTION") │ Re-broadcast GLOBAL_ABORT to all.      │
├────────────────────────────────────────┼────────────────────────────────────────┤
│ "END_TRANSACTION"                      │ Clean. Nothing to do.                  │
└────────────────────────────────────────┴────────────────────────────────────────┘

PARTICIPANT RECOVERY RULES (On Reboot):
┌────────────────────────────────────────┬────────────────────────────────────────┐
│ Last Log Entry in Participant WAL      │ Recovery Action                         │
├────────────────────────────────────────┼────────────────────────────────────────┤
│ No record / Unprepared local queries   │ Rollback locally. Release locks.       │
├────────────────────────────────────────┼────────────────────────────────────────┤
│ "VOTE_ABORT"                           │ Rollback locally. Release locks.       │
├────────────────────────────────────────┼────────────────────────────────────────┤
│ "COMMITTED" / "ABORTED"                │ Clean. Local state already finalized.  │
├────────────────────────────────────────┼────────────────────────────────────────┤
│ "VOTE_COMMIT" (The Prepared State)     │ ⚠️ BLOCKED! Must contact Coordinator   │
│                                        │ to discover the global decision.       │
│                                        │ MUST KEEP LOCKS HELD until told!       │
└────────────────────────────────────────┴────────────────────────────────────────┘
```

#### The Fundamental Flaw of 2PC: Why It Is a Blocking Protocol
If a participant recovers and finds its last WAL entry is `VOTE_COMMIT`, but the coordinator is dead or unreachable:
- Can the participant decide to abort? **NO.** The coordinator might have written `GLOBAL_COMMIT` to its disk and sent it to other participants before crashing. Unilateral abort violates Atomicity.
- Can the participant decide to commit? **NO.** Another participant might have voted `VOTE_ABORT`, causing the coordinator to abort. Unilateral commit violates Atomicity.
- **The participant is paralyzed.** It must hold its locks indefinitely until the coordinator recovers. This single characteristic makes naive 2PC unacceptable for high-availability systems with strict SLAs.

---

### 4. Three-Phase Commit (3PC): Skeen's Protocol and Why It Fails

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Three-Phase Commit (3PC)** — A variation of Two-Phase Commit with an extra middle step. The goal was to remove the "everyone stuck forever" flaw of 2PC. It is almost never used in real systems, and this section explains why.

**Dale Skeen (1981)** — The computer scientist who published the protocol. Hence "Skeen's protocol".

**Blocking problem** — Participants being stuck waiting, with locks held, because the coordinator died. *(explained fully in "2. The Fatal Indefinite Blocking State" above)*

**Node crashes** — A node stopping suddenly (power loss, bug).

**Phase 1: Can-Commit?** — The coordinator asks everyone "can you commit?". Participants answer YES or NO. It is the same as the Prepare phase in 2PC. *(`CanCommit` in the diagram is the message.)*

**Phase 2: Pre-Commit** — If everyone voted YES, the coordinator sends `PRE_COMMIT`, meaning "everyone said yes; get ready to commit". Participants enter the `PreCommit` state: they acknowledge, but have not yet applied the change permanently. This extra step makes everyone *know* that everyone said yes.

**Phase 3: Do-Commit** — Once everyone has acknowledged `PRE_COMMIT`, the coordinator sends `DO_COMMIT`. Participants commit and release locks.

**State, state machine diagram** — A *state* is a named situation a node can be in (START, UNCERTAIN, PRE-COMMIT, COMMITTED, ABORTED). The diagram shows the boxes and the arrows that move a node from one state to the next. Each arrow is labelled by the event that causes it (e.g. "All vote YES").

**Uncertain state** — The participant has voted yes but does not yet know if the others agreed. It cannot assume anything.

**Timeout** — A time limit after which a node gives up waiting and takes a default action. 3PC uses timeouts to decide: in `Uncertain`, time out → abort; in `PreCommit`, time out → commit.

**Why it can time out safely (under crashes)** — Being in `PreCommit` proves that all participants voted yes, so committing is safe. Being `Uncertain` means no one has yet been told to commit, so aborting is safe.

**Fail-stop model** — A theoretical assumption that nodes fail only by stopping cleanly, and that every other node can reliably tell that a node has stopped.

**Synchronous network** — A theoretical network where every message arrives within a known maximum time. This lets a timeout reliably mean "the other node has died". Real networks are *asynchronous*: delays have no guaranteed limit, so a timeout might just mean "slow".

**Network partition** — The network splitting into groups that cannot talk to each other. *(explained fully in "Importance" above)*

**Split-brain** — The disaster where two groups, each unable to hear the other, make opposite decisions. In the picture, the left side commits, the right side aborts, and atomicity is destroyed.
- *Analogy:* two sides of a company, cut off from one another, each signing a contradictory contract.

**Partition Left / Partition Right** — Names for the two isolated groups.

**Data committed / data rolled back** — Opposite outcomes of the same transaction on different nodes, the worst result.

**Production infrastructure** — The real systems that serve real customers, as opposed to demos or research. The text says 3PC is "almost never used" there.

</details>

In 1981, Dale Skeen designed **Three-Phase Commit (3PC)** to eliminate the blocking problem of 2PC under node crashes.

#### How 3PC Works:
3PC splits Phase 2 into two sub-phases, creating three sequential barriers:
1. **Phase 1: Can-Commit?** (Coordinator asks: Can you commit? Participants vote YES/NO).
2. **Phase 2: Pre-Commit.** If all vote YES, coordinator sends `PRE_COMMIT`.
   - Participants enter `PreCommit` state: they acknowledge they are ready to commit, but have not applied changes permanently.
3. **Phase 3: Do-Commit.** Once all acknowledge `PRE_COMMIT`, coordinator sends `DO_COMMIT`. Participants commit and release locks.

```
                  ┌────────────────────────────────────────┐
                  │                 START                  │
                  └───────────────────┬────────────────────┘
                                      │ Send CanCommit
                                      ▼
                  ┌────────────────────────────────────────┐
                  │              UNCERTAIN                 │
                  └──────────┬─────────────────┬───────────┘
                             │ All Vote YES    │ Any Vote NO
                             ▼                 ▼
          ┌─────────────────────┐   ┌─────────────────────┐
          │     PRE-COMMIT      │   │       ABORTED       │
          └──────────┬──────────┘   └─────────────────────┘
                     │ All Ack PreCommit
                     ▼
          ┌─────────────────────┐
          │      COMMITTED      │
          └─────────────────────┘
```

#### The Timeout Non-Blocking Property of 3PC:
- If a participant is in `PreCommit` and the coordinator crashes, the participant **can safely time out and commit**. Why? Because entering `PreCommit` guarantees that every participant voted YES in Phase 1! No node could have voted NO.
- If a participant is in `Uncertain` and times out, it **can safely time out and abort**.

#### The Fatal Flaw of 3PC: The Network Partition Failure
Skeen's 3PC proof assumes a **fail-stop model with synchronous networks and ZERO network partitions**.
In the real world, network partitions happen constantly.

```
SCENARIO: Network Partition Splits 3PC Cluster into Partition Left and Partition Right.

[PARTITION LEFT: Coordinator + Node 1]         [PARTITION RIGHT: Node 2 + Node 3]
                   │                                              │
Coordinator receives all CanCommit votes.                         │
Coordinator sends PreCommit to Node 1.                            │
                   │                                              │
                   ▼                                              ▼
[NETWORK PARTITION SEVERS COMMUNICATION BETWEEN LEFT AND RIGHT!]
                   │                                              │
Node 1 enters PRE-COMMIT.                                  Node 2 & 3 never receive PreCommit!
Coordinator sends DoCommit to Node 1.                      Node 2 & 3 time out waiting in Uncertain.
Node 1 COMMITS locally!                                    Node 2 & 3 TIMEOUT AND ABORT!
                   │                                              │
                   ▼                                              ▼
          [DATA COMMITTED]                               [DATA ROLLED BACK]
```

**Result: Catastrophic Split-Brain.**
One side committed; the other side rolled back. Atomicity is destroyed.
Because real-world distributed networks cannot guarantee zero network partitions, **Three-Phase Commit is almost never used in production infrastructure**.

---

### 5. The X/Open XA Standard

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Standard** — A published agreement on how things should work so that products from different companies are compatible. Think of the shape of a power plug.

**X/Open** — A former consortium (group of companies) that defined technical standards; it later merged into The Open Group. Its "Distributed Transaction Processing" (DTP) model from 1991 is the blueprint for running transactions over several databases.

**XA** — The name of the interface (set of commands) between the transaction manager and the databases in that model.

**Application Program (AP)** — Your own program (e.g. a shop's checkout code). It decides when a transaction starts and ends and which queries to run.

**Transaction Manager (TM)** — The software acting as the coordinator. Examples named in the diagram: *Atomikos*, *Narayana* and *Bitronix* (Java libraries that provide it) and *JTA* (the Java Transaction API: the standard Java interface to such managers).
- *Java* is a popular programming language; an *API* (Application Programming Interface) is a menu of commands one program offers to another.

**Resource Manager (RM)** — The software that holds the data and joins the transaction: PostgreSQL, MySQL, Oracle, IBM DB2 (all databases).

**XA RPCs** — *RPC* (Remote Procedure Call) means one program asking another program, possibly on another machine, to run a named function. The names listed are the XA commands: `xa_open` (connect), `xa_start` (begin work on a transaction), `xa_end` (stop doing work), `xa_prepare` (phase 1), `xa_commit` and `xa_rollback` (phase 2).

**SQL code in the example (PostgreSQL)** —
- `BEGIN;` — start a transaction.
- `UPDATE accounts SET balance = balance - 500 WHERE id = 'alice';` — decrease Alice's balance by 500. (UPDATE changes rows, SET gives the new value, WHERE picks which row.)
- `PREPARE TRANSACTION 'tx_global_9988_db1';` — perform phase 1 and give the transaction a name (a *global transaction id*). The database saves the work to disk, keeps the locks, and detaches the transaction from your connection. It is now `PREPARED`.
- `COMMIT PREPARED '...';` — perform phase 2: make the prepared transaction permanent.
- `-- text` — a comment: ignored by the database, only for people.
- Semicolons `;` end each command.

**Why "Node A / Node B"** — Two separate databases that do not know each other. The coordinator (you or the TM) must drive both.

**Session, client disconnects** — A *session* is the lifetime of one connection from a program to a database. Normally, if the client disconnects, its unfinished transaction is rolled back. Prepared transactions are different: they survive.

**`pg_twophase/`** — A folder on disk where PostgreSQL stores the saved state of prepared transactions so they survive restarts.

**Orphaned / lingering prepared transaction** — One whose owner (coordinator) has disappeared and which nobody will finish. It stays forever and keeps its locks.

**Vacuum, dead tuples, table bloat** — When a database updates or deletes a row, the old version (a *dead tuple*) stays on disk because other transactions may still need to see it. *Vacuum* is the cleanup job that eventually removes dead tuples. A very old open transaction (including a prepared one) means vacuum cannot remove anything newer, so *bloat* (wasted, growing space) builds up and queries slow down.

**`pg_prepared_xacts`** — A built-in PostgreSQL "view" (a read-only table made by the database itself) that lists all currently prepared transactions.

**`SELECT gid, prepared, owner, database FROM pg_prepared_xacts;`** — `SELECT` asks to *read* data. It names four columns: `gid` (the global transaction name), `prepared` (when it was prepared), `owner` (which user), `database`. `FROM` names the table to read.

**`ROLLBACK PREPARED '...'`** — Cancel a prepared transaction by name and release its locks. The "emergency manual intervention".

**Note on accuracy** — *Note:* PostgreSQL refuses `PREPARE TRANSACTION` unless the setting `max_prepared_transactions` is set above 0 (the default is 0). MySQL's version of the same idea uses different commands: `XA START`, `XA END`, `XA PREPARE`, `XA COMMIT`, `XA ROLLBACK`.

</details>

The X/Open Distributed Transaction Processing (DTP) model (1991) defines the standardized industry architecture for multi-database 2PC.

```
┌─────────────────────────────────────────────────────────────┐
│                 APPLICATION PROGRAM (AP)                    │
│           Defines transaction boundaries and queries        │
└──────────────┬───────────────────────────────┬──────────────┘
               │                               │
        1. Start/Commit                 2. SQL Queries
               │                               │
               ▼                               ▼
┌──────────────────────────────┐ ┌─────────────────────────────┐
│  TRANSACTION MANAGER (TM)    │ │   RESOURCE MANAGER (RM)     │
│   (Coordinator, e.g. Atomikos│ │ (Database, e.g. PostgreSQL, │
│    Narayana, Bitronix, JTA)  │ │  MySQL, Oracle, IBM DB2)    │
└──────────────┬───────────────┘ └─────────────┬───────────────┘
               │                               │
               └─────────── 3. XA RPCs ────────┘
                    xa_open, xa_start, xa_end,
                   xa_prepare, xa_commit, xa_rollback
```

#### Native Database XA Execution (PostgreSQL Example)

A developer or transaction manager coordinates two independent PostgreSQL databases:

```sql
-- Step 1: On Database 1 (Node A)
BEGIN;
UPDATE accounts SET balance = balance - 500 WHERE id = 'alice';
PREPARE TRANSACTION 'tx_global_9988_db1';
-- Node A returns successfully! The locks on 'alice' remain held.

-- Step 2: On Database 2 (Node B)
BEGIN;
UPDATE accounts SET balance = balance + 500 WHERE id = 'bob';
PREPARE TRANSACTION 'tx_global_9988_db2';
-- Node B returns successfully! The locks on 'bob' remain held.

-- Step 3: Coordinator decides GLOBAL COMMIT and executes:
-- On Database 1:
COMMIT PREPARED 'tx_global_9988_db1';
-- On Database 2:
COMMIT PREPARED 'tx_global_9988_db2';
```

#### The Production Danger of `PREPARE TRANSACTION`
When PostgreSQL executes `PREPARE TRANSACTION`:
- The transaction state is detached from the client session and written to the `pg_twophase/` directory on disk.
- **The locks persist even if the client disconnects, and even if the database is restarted!**
- If an application coordinator crashes and forgets the transaction ID, the locks will be held **forever**.
- Furthermore, lingering prepared transactions **prevent PostgreSQL vacuum from reclaiming dead tuples**, causing catastrophic table bloat.

To inspect lingering prepared transactions:
```sql
SELECT gid, prepared, owner, database FROM pg_prepared_xacts;

-- Emergency manual intervention:
ROLLBACK PREPARED 'tx_global_9988_db1';
```

---

### 6. Modern Distributed SQL: Consensus-Backed 2PC (Google Spanner & CockroachDB)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Distributed SQL database** — A database speaking SQL (the standard data language) whose data is spread over many machines yet still offers full all-or-nothing transactions. Named here: Google Spanner, CockroachDB, YugabyteDB. *(also explained in "Importance" above)*

**Shard** — One slice of the data, stored on its own set of machines. A big database may have "hundreds of shards".

**Replica / replication** — A *replica* is an identical copy of data kept on another machine. *Replication* is the act of keeping copies in sync, so if one machine dies another has the data.

**Availability zone (AZ)** — A physically separate data center (or group of them) within a cloud region, with independent power and network. Spreading replicas across zones means one building failing does not lose data.

**Consensus group / Raft or Paxos group** — A small set of replicas (3 or 5) of one shard that use a consensus algorithm to stay identical and elect a leader. *(Consensus: agreement on one value despite failures — a majority is enough)*

**Leader and follower** — In a group, one replica is the *leader* (it takes writes and tells the others) and the rest are *followers* (they copy it). The diagram labels them "Leader Pod A", "Fol B", "Fol C".

**Pod** — A term from Kubernetes (a system that runs programs in small isolated packages on many machines). A *pod* is one such running package; here it just means "one replica process".

**Replicated state machine** — A program whose state (data) is copied on several machines which all apply the same operations in the same order, so they always agree. A participant built this way does not die with a single machine.

**Replicated log / Raft log** — The ordered list of operations that the group agrees on. Because it is copied to a majority, an entry in it survives the leader's death.

**Transaction record** — A small stored note that says whether a transaction is `PENDING`, `COMMITTED` or `ABORTED`. In consensus-backed 2PC this note is stored in a consensus group, not on one disk, so it cannot be lost with one machine. It is the source of truth for the decision.

**Leader election** — When the leader crashes, the followers choose a new leader by vote, typically in a fraction of a second.

**`< 1 second` (notation `$< 1\text{ second}$`)** — The dollar-sign text is mathematical formatting for "less than 1 second".

**PREPARED entry** — A log record "this participant voted yes for transaction X". Since it is in the replicated log, the new leader finds it and continues.

**Quorum** — A majority of the group. The transaction only stalls if the group loses its quorum (e.g. 2 of 3 replicas die).

**Coordinator role** — Not a special machine: any node can play it, because all information it needs is in the replicated transaction record.

**Mathematically eliminated** — *Note:* this is a slight overstatement. Blocking caused by one machine failing is eliminated, but a transaction can still stall if a whole consensus group becomes unavailable (as the text itself says in the next line).

</details>

How do modern distributed databases (Google Spanner, CockroachDB, YugabyteDB) execute ACID transactions across hundreds of shards without suffering from 2PC indefinite blocking?

**The Master Stroke: Layering 2PC Over Consensus Groups.**

```
               [ DISTRIBUTED TRANSACTION COORDINATOR ]
                                  │
                  ┌───────────────┴───────────────┐
                  ▼                               ▼
       ┌─────────────────────┐         ┌─────────────────────┐
       │     SHARD 1         │         │     SHARD 2         │
       │  (Raft / Paxos)     │         │  (Raft / Paxos)     │
       │                     │         │                     │
       │ ┌─────────────────┐ │         │ ┌─────────────────┐ │
       │ │ Leader Pod A    │ │         │ │ Leader Pod X    │ │
       │ └────────┬────────┘ │         │ └────────┬────────┘ │
       │          │          │         │          │          │
       │     ┌────┴────┐     │         │     ┌────┴────┐     │
       │     ▼         ▼     │         │     ▼         ▼     │
       │ [Fol B]     [Fol C] │         │ [Fol Y]     [Fol Z] │
       └─────────────────────┘         └─────────────────────┘
```

#### The Mechanism:
1. **Participants are Replicated State Machines:**
   Instead of each participant being a single server, each shard is a **replicated Raft or Paxos group** (e.g., 3 or 5 replicas across availability zones).
2. **Replicated Transaction Record:**
   The Coordinator does not store its decision on a single local disk. It writes the transaction state (`PENDING`, `COMMITTED`, `ABORTED`) to a dedicated consensus group.
3. **Solving the Participant Crash:**
   If the leader of Shard 1 crashes after voting `VOTE_COMMIT`, the Raft group on Shard 1 immediately elects a new leader in $< 1\text{ second}$. The new leader reads the replicated Raft log, finds the `PREPARED` entry, and continues the transaction without blocking!
4. **Solving the Coordinator Crash:**
   If the node running the Coordinator role dies, any replacement node can query the replicated Transaction Record consensus group. If the record says `COMMITTED`, the replacement coordinator commands all participants to commit. If the record is missing or `PENDING`, it commands an abort.

**Result: Indefinite blocking is mathematically eliminated.** The transaction only stalls if an entire consensus group loses a quorum of its physical machines.

---

### 7. Distributed Deadlocks: Wound-Wait vs. Wait-Die

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Lock** — A "reserved" sign on data that only one transaction at a time may hold. *(explained fully in "Importance" above)*

**Deadlock** — A standoff where each transaction waits for a lock that another holds, forming a circle, so none can ever proceed.
- *Example:* T1 holds the lock on Shard A and wants Shard B; T2 holds Shard B and wants Shard A. Neither will let go.
- *Analogy:* two people in a narrow corridor, each refusing to step back.

**Distributed deadlock** — The same standoff, but the locks live on different machines, so no single machine can see the whole circle.

**Wait-for graph** — A map of who is waiting for whom (an arrow from T1 to T2 means "T1 waits for T2"). A cycle in the map means a deadlock. Detecting cycles across machines requires every machine to share its arrows, hence the "expensive background gossiping" (machines constantly telling each other what they know).

**Cycle** — A path that returns to its start: T1 → T2 → T1.

**Timestamp** — A number recording when something happened (a clock value or a counter).

**Monotonically increasing** — Always going up, never going down or repeating: 1, 2, 3, 4...

**Physical vs. logical timestamp** — *Physical*: a reading of a real clock. *Logical*: a counter that merely orders events (no clock needed).

**Older / younger transaction** — The transaction with the smaller timestamp started earlier. It is "older" and gets higher priority. (Priority = whose needs go first.)

**Timestamp Ordering Preemption** — Using these priorities to prevent deadlocks rather than to detect them. *Preemption* means forcibly taking something away (here: a lock) from someone.

**Restart with the same timestamp** — An aborted transaction retries but keeps its original age, so it grows relatively older and eventually wins.

**Wait-Die (non-preemptive)** — If an *older* transaction wants a lock held by a younger one, the older one waits. If a *younger* wants a lock held by an older one, the younger one "dies": it aborts and retries. Non-preemptive: nobody's lock is forcibly taken; only the requester may give up.

**Wound-Wait (preemptive)** — If an *older* transaction wants a lock held by a younger one, it "wounds" the younger: the younger is forced to abort and gives up its lock. If a *younger* wants a lock held by an older one, it waits. Used by Google Spanner.

**Why these rules prevent deadlock** — In both, waiting is only allowed in one direction (by age), so a circle of waiters can never form.

**Starvation** — A transaction that is aborted again and again and never finishes. In Wound-Wait a transaction that keeps its timestamp becomes the oldest, so it can no longer be wounded and will complete.

**"Hot knife through butter"** — A figure of speech meaning "effortlessly".

**Pseudo-code lines such as `T_old`, `T_young`** — Plain-English algorithm descriptions; `T_old` is just a name (underscore joins words) for the older transaction.

</details>

When multiple distributed transactions concurrently acquire row locks across different shards, distributed deadlocks are inevitable:
- Transaction 1 holds Lock on Shard A, waiting for Lock on Shard B.
- Transaction 2 holds Lock on Shard B, waiting for Lock on Shard A.

Detecting cycles in a distributed wait-for graph requires expensive background gossiping. Modern distributed SQL engines avoid deadlocks entirely using **Timestamp Ordering Preemption**:

Each transaction is assigned a monotonically increasing physical/logical timestamp $T$ on startup. Older transactions have smaller timestamps (higher priority).

```
TRANSACTION ORDERING:
Older Transaction T_old (Timestamp = 10, Higher Priority)
Younger Transaction T_young (Timestamp = 50, Lower Priority)

ALGORITHM 1: WAIT-DIE (Non-Preemptive)
----------------------------------------------------------------------
- If T_old requests a lock held by T_young:
  T_old is allowed to WAIT. (Old waits for young).
- If T_young requests a lock held by T_old:
  T_young DIES (aborts and restarts with same timestamp).

ALGORITHM 2: WOUND-WAIT (Preemptive - Used by Google Spanner)
----------------------------------------------------------------------
- If T_old requests a lock held by T_young:
  T_old WOUNDS T_young!
  T_young is forced to ABORT immediately and surrender its lock to T_old.
- If T_young requests a lock held by T_old:
  T_young is allowed to WAIT.
```

**Why Spanner prefers Wound-Wait:**
In Wound-Wait, older transactions slice through younger transactions like a hot knife through butter. As a transaction gets older, it is wounded less frequently and is guaranteed to complete without being aborted, preventing starvation.

---

## Step-by-Step Execution

### Production Python Implementation of a 2PC Engine with Persistent WAL

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Implementation / simulation** — An *implementation* is a working program that does what a design describes. A *simulation* imitates the real thing on one computer: here, "databases" are just Python objects, and "crashing" is a flag. It teaches the logic without needing real machines.

**Python** — A popular, readable programming language. Programs are written as lines of text that Python executes top to bottom.

**Two-Phase Commit engine** — The code that carries out the 2PC protocol: a coordinator object and participant objects.

**Persistent WAL / write-ahead log** — A log file on disk that survives restarts. In the code it is a text file with one JSON record per line. *(WAL explained fully earlier in the chapter, "1. Two-Phase Commit (2PC) Execution Flow")*

**Runnable** — You can copy it, run it, and see output.

**Import statements** — `import os` / `import json` / `import time` load ready-made toolkits ("modules") that come with Python: `os` talks to the operating system (files, folders); `json` converts data to and from a text format; `time` handles clocks (imported but unused here). `from typing import List, Dict` loads *type hints*, labels that document what kind of data a variable holds. *(Operating system: the master program that runs all other programs.)*

**JSON** — A plain-text way to write structured data, like `{"tx_id": "tx_1001", "action": "VOTE_COMMIT"}`. Curly braces hold *key: value* pairs. Easy for both people and programs to read.

**`class Participant:`** — A *class* is a blueprint for making objects, bundles of data plus actions. `Participant` is the blueprint for one database taking part in the transaction. `Coordinator` is the blueprint for the leader.
- *Analogy:* a class is a cookie cutter; each object is one cookie.

**`def __init__(self, name: str, wal_dir: str):`** — `def` defines a function (a named action). `__init__` is the special function that runs when a new object is created, setting it up. `self` means "this very object", so `self.name = name` stores the name inside the object. `name: str` means "name is text (a string)".

**`self.wal_path = os.path.join(wal_dir, f"{self.name}.wal")`** — Builds the file path of this participant's log. `os.path.join` glues folder and file name correctly; the `f"..."` is an *f-string*: text where `{self.name}` is replaced by the value. For "DB_NewYork" the file is `DB_NewYork.wal`.

**`self.state = "IDLE"`** — A variable remembering the participant's stage. The comment after `#` lists the possible values: `IDLE`, `PREPARED`, `COMMITTED`, `ABORTED`. A `#` starts a *comment*, a note for humans that Python ignores.

**`self.locked_resources: Dict[str, str] = {}`** — A *dictionary* (`dict`): a lookup table of key → value pairs. `Dict[str, str]` says both keys and values are text. `{}` means empty. This represents rows that are locked and values staged (prepared but not applied). `self.data` is the real, committed data.

**`def _log(self, record: dict):`** — A helper (the leading underscore says "internal use") that appends one record to the log file:
- `with open(self.wal_path, "a") as f:` — open the file for *appending* (`"a"`), and automatically close it afterwards (`with`).
- `f.write(json.dumps(record) + "\n")` — convert the record to JSON text and write it plus a line break (`\n`). `dumps` = "dump to string".
- `f.flush()` — push Python's buffered text to the operating system.
- `os.fsync(f.fileno())` — ask the operating system to force it onto the physical disk. `fileno()` gives the file's number. This is the durable write that makes the vote survive a crash. *(fsync explained fully in "2. Two-Phase Commit Protocol Specification" above)*

**`def prepare(self, tx_id, key, value, force_vote_no: bool = False) -> bool:`** — Phase 1 for the participant. `bool` is a True/False value; `= False` is a *default*: if not given, it is False. `-> bool` says the function returns True or False.
- `if force_vote_no:` — an *if* checks a condition. When it is True, the participant logs `VOTE_ABORT`, sets state to `"ABORTED"` and `return False` (answers "no"). `return` hands a value back to the caller.
- Otherwise it stores `self.locked_resources[key] = value` (acquires the lock and stages the write), sets state to `"PREPARED"`, logs `VOTE_COMMIT` including the key and value, and returns True (yes).

**`def commit(self, tx_id):`** — Phase 2 (commit). `for k, v in self.locked_resources.items():` loops through every staged key and value; `self.data[k] = v` applies each change permanently. `.clear()` empties the lock table (releasing the locks). Then state becomes `"COMMITTED"` and `GLOBAL_COMMIT` is logged.

**`def abort(self, tx_id):`** — Phase 2 (abort): clears staged data without applying it, sets `"ABORTED"`, logs `GLOBAL_ABORT`.

**`class Coordinator`, `__init__`, `participants: List[Participant]`** — Stores the log file path and the *list* of participants (`List[...]` is an ordered collection). The coordinator's state starts `"IDLE"`.

**`def execute_transaction(self, tx_id, writes: Dict[Participant, tuple[str, str]], simulate_coordinator_crash: bool = False) -> bool:`** — Runs a whole transaction. `writes` maps each participant to a pair (a *tuple*) of (key, value) to write. `tuple[str, str]` needs a modern Python (3.9 or newer).

**`print(f"...")`** — Shows text on the screen. `\n` at the start inserts a blank line.

**Phase 1 loop** — `votes = {}` creates an empty dictionary. `for p, (key, val) in writes.items():` goes through each participant and unpacks its (key, value) pair. `vote = p.prepare(...)` asks the participant to prepare; the result is saved in `votes[p.name]`. `{'YES' if vote else 'NO'}` is a one-line condition: show YES when vote is True, else NO.

**`all_yes = all(votes.values())`** — `all()` is True only if every item is True: the "unanimity" check. `.values()` lists just the votes.

**`if simulate_coordinator_crash:`** — Imitates the disaster: the coordinator "dies" after collecting votes but before writing a decision. The code prints each participant's state (still `PREPARED`) and the locks it holds, then returns False early. 🔥 is only an emoji for effect.

**Phase 2 branches** — If `all_yes`, log `GLOBAL_COMMIT` *first*, set state, and tell every participant to `commit`. Otherwise log `GLOBAL_ABORT` and tell them to `abort`. Then log `END_TRANSACTION`. Logging before telling is the write-ahead rule.

**`if __name__ == "__main__":`** — Python's idiom meaning "run the following only when this file is run directly, not when imported by another file".

**`shutil.rmtree`, `os.makedirs`, `os.path.exists`** — Delete the demo folder if it exists, then create a fresh one, so each run starts clean. `/tmp/2pc_wal_demo` is a temporary folder.

**Creating objects** — `Participant("DB_NewYork", WAL_DIR)` makes a participant named for New York; same for London; `Coordinator(WAL_DIR, [db_ny, db_lon])` makes the leader that knows both. `coord.execute_transaction("tx_1001", {db_ny: (...), db_lon: (...)})` runs a transaction writing Alice's and Bob's balances.

**Run 1 and Run 2** — Run 1 succeeds: both vote yes, both commit. Run 2 passes `simulate_coordinator_crash=True`: both participants end up stuck in `PREPARED` holding locks, which is the blocking problem made visible.

**Accuracy note** — *Note:* this is a teaching simulation. A real system would also need timeouts, retries, handling of participants that crash, and recovery code that reads the logs on restart; the abort path here also calls `abort` on participants that may not have been prepared, which is harmless in this toy but would need care in real code.

</details>

Below is a complete, runnable simulation of a Two-Phase Commit system featuring a **Transaction Coordinator**, **Resource Managers**, **Write-Ahead Logging to disk**, and **crash-recovery simulation**.

```python
import os
import json
import time
from typing import List, Dict

class Participant:
    def __init__(self, name: str, wal_dir: str):
        self.name = name
        self.wal_path = os.path.join(wal_dir, f"{self.name}.wal")
        self.state = "IDLE" # IDLE, PREPARED, COMMITTED, ABORTED
        self.locked_resources: Dict[str, str] = {}
        self.data: Dict[str, str] = {}

    def _log(self, record: dict):
        with open(self.wal_path, "a") as f:
            f.write(json.dumps(record) + "\n")
            f.flush()
            os.fsync(f.fileno())

    def prepare(self, tx_id: str, key: str, value: str, force_vote_no: bool = False) -> bool:
        if force_vote_no:
            self._log({"tx_id": tx_id, "action": "VOTE_ABORT"})
            self.state = "ABORTED"
            return False

        # Acquire lock and stage write
        self.locked_resources[key] = value
        self.state = "PREPARED"
        self._log({"tx_id": tx_id, "action": "VOTE_COMMIT", "key": key, "val": value})
        return True

    def commit(self, tx_id: str):
        # Apply staged writes
        for k, v in self.locked_resources.items():
            self.data[k] = v
        self.locked_resources.clear()
        self.state = "COMMITTED"
        self._log({"tx_id": tx_id, "action": "GLOBAL_COMMIT"})

    def abort(self, tx_id: str):
        self.locked_resources.clear()
        self.state = "ABORTED"
        self._log({"tx_id": tx_id, "action": "GLOBAL_ABORT"})


class Coordinator:
    def __init__(self, wal_dir: str, participants: List[Participant]):
        self.wal_path = os.path.join(wal_dir, "coordinator.wal")
        self.participants = participants
        self.state = "IDLE"

    def _log(self, record: dict):
        with open(self.wal_path, "a") as f:
            f.write(json.dumps(record) + "\n")
            f.flush()
            os.fsync(f.fileno())

    def execute_transaction(self, tx_id: str, writes: Dict[Participant, tuple[str, str]], 
                            simulate_coordinator_crash: bool = False) -> bool:
        print(f"\n--- Starting 2PC Transaction: {tx_id} ---")
        self._log({"tx_id": tx_id, "action": "START_2PC"})
        self.state = "PREPARING"

        # PHASE 1: PREPARE
        votes = {}
        for p, (key, val) in writes.items():
            vote = p.prepare(tx_id, key, val)
            votes[p.name] = vote
            print(f"Participant {p.name} voted: {'YES' if vote else 'NO'}")

        # Check votes
        all_yes = all(votes.values())

        if simulate_coordinator_crash:
            print("\n🔥 CRITICAL FAILURE: Coordinator crashed before writing decision to disk!")
            # Coordinator dies! Participants are left in PREPARED state!
            for p in self.participants:
                print(f"[{p.name}] Locked in state: {p.state}. Holds locks: {p.locked_resources}")
            return False

        # PHASE 2: COMMIT / ABORT
        if all_yes:
            self._log({"tx_id": tx_id, "action": "GLOBAL_COMMIT"})
            self.state = "COMMITTED"
            print("Coordinator decided: GLOBAL_COMMIT")
            for p in self.participants:
                p.commit(tx_id)
        else:
            self._log({"tx_id": tx_id, "action": "GLOBAL_ABORT"})
            self.state = "ABORTED"
            print("Coordinator decided: GLOBAL_ABORT")
            for p in self.participants:
                p.abort(tx_id)

        self._log({"tx_id": tx_id, "action": "END_TRANSACTION"})
        print(f"--- Transaction {tx_id} Completed: {self.state} ---")
        return all_yes


# --- EXECUTION WALKTHROUGH ---
if __name__ == "__main__":
    import shutil
    WAL_DIR = "/tmp/2pc_wal_demo"
    if os.path.exists(WAL_DIR):
        shutil.rmtree(WAL_DIR)
    os.makedirs(WAL_DIR)

    db_ny = Participant("DB_NewYork", WAL_DIR)
    db_lon = Participant("DB_London", WAL_DIR)
    coord = Coordinator(WAL_DIR, [db_ny, db_lon])

    # Run 1: Successful Atomic Commit
    coord.execute_transaction("tx_1001", {
        db_ny: ("account_alice", "$90,000"),
        db_lon: ("account_bob", "$10,000")
    })
    print("New York DB State:", db_ny.data)
    print("London DB State:", db_lon.data)

    # Run 2: Simulation of Coordinator Crash Leading to Indefinite Lock Blocking
    coord.execute_transaction("tx_1002", {
        db_ny: ("account_alice", "$80,000"),
        db_lon: ("account_bob", "$20,000")
    }, simulate_coordinator_crash=True)
```

---

## Deep Dive

### The Mathematical Latency Penalty of 2PC

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Latency** — The time something takes from start to finish (here: how long one transaction takes). Lower is better.
- *Example:* if a payment takes 220 milliseconds, its latency is 220 ms.

**Penalty** — The extra cost you pay. Here: extra waiting time caused by using 2PC.

**Millisecond (ms)** — One thousandth of a second (0.001 s). Blinking takes about 100–400 ms.

**Network round-trip time (R)** — The time for a message to go to another machine and for the reply to return. About 10 ms between buildings in the same area; about 50–80 ms across continents (light in fibre is limited by physics).

**Intra-datacenter vs cross-region** — *Intra-datacenter*: machines inside the same data center building. *Cross-region*: machines in faraway cities or countries.

**Disk flush time (D) and `fsync()`** — The time needed to force data onto the physical disk so it survives power loss. *(fsync explained fully in "2. Two-Phase Commit Protocol Specification" above)*

**SSD / NVMe / EBS** — *SSD* (solid-state drive): a fast disk with no moving parts. *NVMe*: an especially fast way of connecting an SSD. *EBS* (Elastic Block Store): Amazon's network-attached disks, which are slower (several ms) because the data crosses a network.
- *Example:* D ≈ 1 ms on a local SSD, ≈ 10 ms on EBS.

**≈** — "Approximately equal to".

**N (number of participants)** — How many databases take part. Because they work in parallel (at the same time), N does not multiply the delay in this formula.

**In parallel** — At the same moment, rather than one after another.

**The step list** — Eight steps, each costing one disk write (`× D`) or one network trip (`× R`). Disk writes: coordinator logs START, participants flush prepare, coordinator logs decision, participants flush commit. Network trips: PREPARE out, votes back, decision out, ACKs back.

**Formula $T_{\text{tx}} = 4R + 4D$** — The dollar signs mean mathematical formatting. *T* with the small word "tx" below (subscript, short for "transaction") is the total time. `4R` = four times R. So the formula adds four network delays and four disk flushes.

**Worked numbers: R = 50 ms, D = 5 ms** — (4 × 50) + (4 × 5) = 200 + 20 = 220 ms. The `×` sign means multiply. The `\mathbf{...}` just makes the answer bold.

**Note on accuracy** — *Note:* strictly, "round-trip time" already includes the trip there and back, so the four message steps are really four one-way trips (about two round trips). The textbook formula treats R as one message delay; the conclusion (several network delays plus several disk flushes per transaction) is unchanged.

**Lock hold time** — How long a transaction keeps its locks. In 2PC each row stays locked from the prepare phase until the final commit message, at least this 220 ms.

**Throughput** — How many operations the system completes per second. Longer lock time means lower throughput for rows that many people want.

**Collapse** — A sudden large drop.

**Little's Law (L = λW)** — A rule from queueing theory: on average, the number of items inside a system (*L*) equals their arrival rate (*λ*, the Greek letter lambda, items per second) times the average time each spends inside (*W*). Example: if 10 customers arrive per second and each stays 3 seconds, there are about 30 customers inside at any moment.

**Concurrency** — How many things are happening at once (1,000 concurrent updates = 1,000 at the same time).

**Lock queue / queuing delay** — Requests waiting in line for a lock; *queuing delay* is the waiting time. If 1,000 updates want the same rows and each holds them 0.22 s one at a time, the last waits about 1000 × 0.22 s = 220 s.
- *Note:* the section applies a simplified version of Little's Law to get this number; the exact lesson is "rows that are locked for a long time become a one-at-a-time bottleneck".

**Lock queue explosion** — The waiting line grows without bound because requests arrive faster than locks are released.

**WAN (Wide Area Network)** — A network that links faraway places (cities, countries), with high delay, as opposed to a LAN (Local Area Network) inside one building.

**High-frequency write paths** — Code that changes data many times per second.

**Anti-pattern** — A commonly used approach that tends to cause harm.

</details>

Why is 2PC considered an anti-pattern for internet-facing web microservices?

Let:
- $R$: Average network round-trip time between nodes (e.g., $R = 10\text{ms}$ intra-datacenter, or $R = 80\text{ms}$ cross-region).
- $D$: Time required to flush log buffers to NVMe disk via `fsync()` (typically $D \approx 1\text{ms}$ on modern SSDs, or $D \approx 10\text{ms}$ on EBS block storage).
- $N$: Number of participants.

#### Total Transaction Latency ($T_{\text{tx}}$):
For a 2PC transaction:
1. Coordinator writes `START_2PC` to disk: $1 \times D$
2. Coordinator dispatches `PREPARE` to participants: $1 \times R$
3. All $N$ participants execute query and flush WAL in parallel: $1 \times D$
4. Participants return votes: $1 \times R$
5. Coordinator writes `GLOBAL_COMMIT` to disk: $1 \times D$
6. Coordinator sends `GLOBAL_COMMIT` to participants: $1 \times R$
7. Participants flush commit to disk: $1 \times D$
8. Participants return `ACK`: $1 \times R$

$$T_{\text{tx}} = 4R + 4D$$

If cross-region network latency is $R = 50\text{ms}$ and disk flush is $D = 5\text{ms}$:
$$T_{\text{tx}} = (4 \times 50\text{ms}) + (4 \times 5\text{ms}) = 200\text{ms} + 20\text{ms} = \mathbf{220\text{ms}}$$

#### The Throughput Collapse (Little's Law):
Every row involved in this transaction is locked for **at least 220 milliseconds**.
By Little's Law ($L = \lambda W$), if the system attempts to process 1,000 concurrent updates on related rows:
$$\text{Average Lock Queuing Delay} \approx \text{Concurrency} \times \text{Hold Time} = 1000 \times 0.22\text{s} = \mathbf{220 \text{ seconds!}}$$
The entire database grinds to a complete halt due to **lock queue explosion**. This is why 2PC must never be used across high-latency wide-area networks (WANs) for high-frequency write paths.

---

## Real-World Example

### Google Spanner: TrueTime, Paxos, and 2PC

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Google Spanner** — Google's globally distributed SQL database. It keeps data in many data centers around the world, yet still gives full transactions. It is the best-known example of 2PC done safely. *(also explained in "Importance" above)*

**Global scale** — Across the whole planet, not one city.

**Single point of failure** — One component whose failure stops the whole system. A lone coordinator in plain 2PC is one.

**Unsynchronized clocks** — Computers' clocks drift apart by milliseconds or more. If machines do not agree on the time, it is hard to say which event came first.

**Client** — The program that asks the database to do work.

**Paxos group** — A set of replicas that use the Paxos consensus algorithm to agree on every change. If the leader fails, the group elects a new one. *(Consensus and replicas explained fully in "6. Modern Distributed SQL: Consensus-Backed 2PC" above)*

**Leader of Paxos Group 1 as coordinator** — In Spanner, the transaction's coordinator role is played by the leader of one of the participating groups, so the coordinator is itself replicated and survives machine failures.

**Replicates the vote across 3 continents** — The participant's yes-vote is copied to replicas in several faraway places, so it cannot be lost. *Note:* actual deployments choose their own replica placement; "3 continents" is an illustrative extreme.

**Elects a new leader in milliseconds** — After a crash, followers vote for a replacement quickly, then the new leader reads the replicated log to learn what was decided.

**Read locks / S-locks (shared locks)** — A *shared lock* lets many readers look at a row together but blocks writers. In classic 2PC, reading takes shared locks, which slows down writers.

**TrueTime API** — Google's clock service that returns not a single time but a time interval: "now is between A and B". The width of the interval is the *uncertainty* (ε, the Greek letter epsilon). Spanner can then wait out the uncertainty to be sure of the order of events.

**GPS receivers and atomic (rubidium) clocks** — Each Google data center has GPS receivers and atomic clocks, very precise devices used as the reference time.

**ε < 7 ms** — Clock uncertainty stays below seven milliseconds. `<` means "less than".

**Globally ordered time** — Because timestamps are trustworthy, every transaction can be placed in one agreed order.

**Historical snapshot timestamp** — A read can be answered "as the database looked at time T" using old versions of data that the database keeps side by side (this technique is called MVCC, explained in "Two-Phase Locking (2PL) vs. Serializable Snapshot Isolation (SSI)" below). Reading a past version needs no locks and does not interfere with writers.

**Read transactions need no 2PC** — Only transactions that write to several shards pay for 2PC.

**Multi-shard writes** — A write spanning more than one shard (slice of data).

**Accuracy note** — *Note:* the text says 2PC is dangerous only with single points of failure; more exactly, replication removes the "machine death blocks forever" problem, but 2PC across shards still adds delay and can stall while a group has no quorum.

</details>

Google Spanner is arguably the most famous implementation of distributed transactions at global scale.
Many engineers wonder: *"If 2PC is so dangerous, why does Spanner use it?"*

Spanner's breakthrough was recognizing that **2PC is only dangerous when coordinators and participants are single points of failure running over unsynchronized clocks**.

```
[Client]
   │
   ▼
[Transaction Coordinator: Leader of Paxos Group 1]
   │
   ├─────── 2PC Prepare ────────► [Participant: Paxos Group 2 Leader]
   │                                   (Replicates vote across 3 continents)
   │
   └─────── 2PC Prepare ────────► [Participant: Paxos Group 3 Leader]
                                       (Replicates vote across 3 continents)
```

**How Spanner Solves the 2PC Traps:**
1. **Paxos Eliminates the Coordinator Crash Block:**
   Every Paxos leader acts as the coordinator. If that physical machine blows up, Paxos elects a new leader in milliseconds. The new leader inspects the replicated Paxos log, sees the commit decision, and completes Phase 2.
2. **TrueTime Eliminates Read Locks:**
   In traditional 2PC, read transactions must acquire shared read locks (S-Locks), blocking writers.
   Spanner equips its datacenters with **GPS receivers and atomic rubidium clocks** (`TrueTime API`), bounding clock uncertainty to $\epsilon < 7\text{ms}$.
   Because time is globally ordered, **read transactions execute at a historical snapshot timestamp with zero locks and zero 2PC involvement**! Only multi-shard writes incur the 2PC cost.

---

## Failure Scenarios

### Scenario 1: The Orphaned Prepared Transaction Memory Leak

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Incident / root cause** — An *incident* is a real-world failure of a production system. The *root cause* is the original reason, found by working backwards from symptoms.

**Production (system)** — The live system serving real customers.

**PostgreSQL primary** — The main database server that accepts writes (as opposed to read-only copies). "Exhausts connections" means all its allowed connections are in use.

**Spring Boot / Atomikos / JTA** — *Spring Boot* is a very popular Java framework (a ready-made toolkit) for building services. *Atomikos* is a Java library that acts as the XA transaction manager (coordinator). *JTA* is the standard Java interface for such managers. *(XA explained fully in "5. The X/Open XA Standard" above)*

**Crashed mid-2PC** — The program died between phase 1 and phase 2.

**Microservice, XA transaction, active MQ broker** — A *microservice* is one small program doing one job. An *XA transaction* spans several systems using 2PC. An *MQ broker* is a message-queue server: software that holds messages sent between programs. *ActiveMQ* is a well-known one (the text writes "an active MQ broker"). Brokers can also vote in XA transactions.

**`PREPARE TRANSACTION 'tx_order_8812'`** — The PostgreSQL command that performs phase 1 for the transaction named `tx_order_8812` and keeps its locks. *(explained fully in "5. The X/Open XA Standard" above)*

**Kubernetes pod / OOM kill** — A *pod* is the running package that holds your program inside Kubernetes (a system that starts, stops and restarts programs across many machines). *OOM* = Out Of Memory: when a program uses more memory than allowed, the system forcibly kills it ("ungraceful") without letting it clean up.

**`COMMIT PREPARED`** — The command to finish phase 2. The crashed program never sent it.

**Detaches / "locks in the kernel"** — The database disconnects the prepared transaction from the dead connection and keeps it alive. *Note:* the locks are held inside PostgreSQL's own shared memory and on-disk state, not literally "in the kernel" (the operating system's core).

**System catalog (`pg_prepared_xacts`)** — The database's own built-in tables describing itself; `pg_prepared_xacts` lists prepared transactions. *(explained fully in "5. The X/Open XA Standard" above)*

**Autovacuum daemon** — A background program ("daemon") that PostgreSQL runs automatically to remove dead row versions. *(Vacuum, dead tuples, bloat: explained fully in "5. The X/Open XA Standard" above)*

**Transaction horizon (OldestXID)** — Every transaction has an ID number (an *XID*). The *horizon* is the oldest transaction still open; vacuum may only remove row versions older than it. A forgotten prepared transaction keeps the horizon stuck in the past, so vacuum can remove nothing new.

**Table bloat 200 MB → 45 GB** — MB (megabyte) is a million bytes; GB (gigabyte) is a billion. The table swelled to over 200 times its size with dead rows.

**Queries scanning dead rows / CPU 100%** — Reading through mountains of useless data makes each query slower and uses all processor power. *(CPU = the chip that executes instructions)*

**`max_connections = 500`** — A database setting: the most simultaneous connections allowed. Once reached, new connections are refused with the error `FATAL: remaining connection slots are reserved...` (only reserved admin connections are left).

**SQL diagnostic** —
- `SELECT gid, prepared, owner, age(transaction) FROM pg_prepared_xacts WHERE prepared < NOW() - INTERVAL '1 hour';` — read these columns from the list of prepared transactions, but only those prepared more than one hour ago. `age(transaction)` gives how old the transaction is; `NOW()` is the current time; `INTERVAL '1 hour'` is a duration; `<` means "earlier than"; `WHERE` filters rows.
- `ROLLBACK PREPARED 'tx_order_8812';` — cancel the orphan and free its locks.
- Lines starting `--` are comments.

**Monitoring probe / alert** — A small check run on a schedule that raises an alarm when something looks wrong (here: any prepared transaction older than 5 minutes).

**Architectural prevention** — Changing the design or operations so the problem cannot silently recur.

</details>

```
Incident: Production PostgreSQL Primary Exhausts Connections and Rejects All Traffic.
Root Cause: An application using Spring Boot / Atomikos JTA crashed mid-2PC.
```

**The Breakdown:**
1. A microservice executes an XA transaction across PostgreSQL and an active MQ broker.
2. The service issues `PREPARE TRANSACTION 'tx_order_8812'` to PostgreSQL.
3. The Kubernetes pod running the microservice suffers an ungraceful OOM kill before it can issue `COMMIT PREPARED`.
4. The database connection terminates. **PostgreSQL detaches the prepared transaction and holds all row locks in the kernel.**
5. Three days pass. The application pod restarted and began processing new orders.
6. **The Cascade:**
   - Because `tx_order_8812` is still technically active in the `pg_prepared_xacts` system catalog, PostgreSQL's **Autovacuum daemon cannot advance the transaction horizon (OldestXID)**.
   - Autovacuum stops cleaning dead tuples on the `orders` table.
   - Table bloat surges from 200 MB to **45 GB**.
   - Queries begin scanning gigabytes of dead rows. Database CPU hits 100%.
   - Connection pool reaches `max_connections = 500`. All services fail with `FATAL: remaining connection slots are reserved`.

**The Diagnostic & Fix:**
```sql
-- Step 1: Detect lingering prepared transactions
SELECT gid, prepared, owner, age(transaction) 
FROM pg_prepared_xacts 
WHERE prepared < NOW() - INTERVAL '1 hour';

-- Step 2: Manually abort the orphaned transaction
ROLLBACK PREPARED 'tx_order_8812';

-- Step 3: Architectural Prevention
-- Add an automated monitoring probe that alerts if any transaction in 
-- pg_prepared_xacts is older than 5 minutes!
```

---

### Scenario 2: Network Partition Split-Brain in a 3PC Implementation

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Inventory cluster / negative stock** — An *inventory* system counts how many items are in stock; a *cluster* is a group of machines working together. *Negative stock* (-500) is an impossible number that signals a bug: more items sold than existed.

**Three-Phase Commit (3PC)** — An extension of 2PC with a pre-commit step, designed to avoid blocking but unsafe when the network splits. *(explained fully in "4. Three-Phase Commit (3PC): Skeen's Protocol and Why It Fails" above)*

**AWS / Availability Zones (AZ) / data center** — *AWS* (Amazon Web Services) is Amazon's cloud: rented computers in many buildings. An *Availability Zone* is one isolated group of such buildings. "AZ-1, AZ-2, AZ-3" are three of them in one region. *(AZ also explained in "6. Modern Distributed SQL" above)*

**Network partition** — A split of the network so that AZ-1 cannot talk to AZ-2 and AZ-3, though all are running. *(explained fully in "Importance" above)*

**`PRE_COMMIT` / `DO_COMMIT` / `PreCommit` / `Uncertain`** — The 3PC messages and states. Participants in `Uncertain` have voted yes but have not received `PRE_COMMIT`; those in `PreCommit` know everyone voted yes. By Skeen's rules an `Uncertain` node that times out aborts. A `PreCommit` node that times out commits.

**Timeout timer expires** — The participant waited the allowed time, heard nothing and acted by its default rule.

**Reservation / release inventory back into the pool** — In a shop, "reserving" 500 consoles removes them from what others can buy; an abort releases them back as available stock.

**Gaming consoles example** — Node 1 committed a sale of 500; the other side aborted and re-offered the same 500; another customer bought them. Thus 1,000 were sold from a stock of 500: an oversell.

**Financial and legal liability** — Money owed to customers and potential legal trouble because of promises the company could not keep.

**Sagas with semantic locking** — A *Saga* is a multi-step operation with compensations (undo steps). *Semantic locking* is an application-level "flag" (e.g. a row's status = RESERVED) that tells others "this item is being handled", instead of a database lock held across services. *(Saga explained fully in "Importance" above)*

**Consensus-Backed 2PC** — 2PC whose participants and decision record are kept on Raft/Paxos groups; it stays correct under partitions because only the side holding a majority can proceed. *(explained fully in "6. Modern Distributed SQL" above)*

**Mathematically prevents split-brain** — Because two different majorities of the same group always overlap, two sides cannot both make conflicting decisions.

</details>

```
Incident: Distributed Inventory Cluster Records Negative Stock (-500 items).
Root Cause: Deploying Three-Phase Commit across AWS Availability Zones.
```

**The Breakdown:**
1. An engineering team implements 3PC across 3 AWS data centers to avoid 2PC blocking.
2. A network partition isolates AZ-1 from AZ-2 and AZ-3.
3. Coordinator in AZ-1 receives votes, sends `PRE_COMMIT` to local Node 1, but packets to AZ-2 and AZ-3 drop.
4. Coordinator and Node 1 enter `PreCommit` state. Coordinator issues `DO_COMMIT`. Node 1 commits the purchase of 500 gaming consoles.
5. In AZ-2 and AZ-3, participants are in the `Uncertain` state. Their timeout timers expire. According to Skeen's 3PC rules, **nodes in the Uncertain state must abort on timeout**.
6. AZ-2 and AZ-3 roll back the reservation and release inventory back into the pool.
7. Another customer in AZ-2 immediately buys those same 500 consoles.
8. **Result: 1,000 consoles sold when only 500 existed.** Severe financial and legal liability.

**The Fix:**
- Remove 3PC immediately.
- Transition to **Sagas with semantic locking** or **Consensus-Backed 2PC (CockroachDB/Spanner)** that mathematically prevents split-brain under network partitions.

---

## Performance Considerations

### Two-Phase Locking (2PL) vs. Serializable Snapshot Isolation (SSI)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Performance** — How fast and how much work a system does under load: latency (delay per operation) and throughput (operations per second).

**Concurrency control** — The rules a database uses to let many transactions run at once without corrupting each other's work. Two big families: *pessimistic* (use locks to prevent conflicts, 2PL) and *optimistic* (let everyone proceed and check for conflicts at the end, SSI).

**Concurrency model** — One particular set of concurrency-control rules.

**Two-Phase Locking (2PL)** — Transactions take locks as they work and release them all only at the end. This keeps results *serializable* (equal to running one at a time). *(Locking and serializability explained fully in "Importance" above)* It is not the same as Two-Phase Commit.

**Shared lock (S-lock) / exclusive lock (X-lock)** — A *shared* lock allows many readers but no writer. An *exclusive* lock allows exactly one holder (the writer) and blocks everyone else, even readers.
- *Analogy:* a library book: many people may read the display copy together (shared), but the librarian who is rewriting a page needs it all to herself (exclusive).

**Deadlock risk** — The chance that transactions wait on each other in a circle. 2PL has it, so it needs Wound-Wait or deadlock detection. *(Deadlock and Wound-Wait explained fully in "7. Distributed Deadlocks" above)*

**MVCC (Multi-Version Concurrency Control)** — A technique where the database keeps several versions of each row rather than overwriting. Readers see an older, consistent version (a *snapshot*) while writers create a new one, so readers and writers do not block each other.
- *Analogy:* wiki page history: you can read yesterday's version while someone edits today's.

**Snapshot** — A frozen consistent view of the database as of one moment in time.

**Serializable Snapshot Isolation (SSI)** — An optimistic method on top of snapshots: transactions run without read locks; at commit time the database checks whether the pattern of read/write dependencies could produce a non-serializable result, and if so aborts one of them.

**Lock-free reads** — Reads that never wait for locks and never block others.

**Buffer in memory** — Writes are held temporarily in RAM (the computer's fast working memory) until commit.

**Read-write conflict graph** — A diagram of which transaction read something another one wrote; dangerous patterns of arrows trigger an abort.

**Abort rate, > 20%** — The share of transactions cancelled by the database. If more than one in five is aborted because of conflicts, throughput suffers since aborted work must be redone.

**Distributed overhead** — Extra cost caused by coordination across machines. Under 2PL, long-held locks on read-heavy workloads are expensive; under SSI, high contention causes many aborts.

**Contention** — Many transactions touching the same data at once.

**Accuracy note** — *Note:* "zero deadlock risk" is correct (nothing waits on locks), but SSI can still make transactions abort and retry, which is the cost paid instead.

</details>

In distributed transactions, concurrency control dictates performance:

| Concurrency Model | Read Behavior | Write Behavior | Deadlock Risk | Distributed Overhead |
| :--- | :--- | :--- | :--- | :--- |
| **Two-Phase Locking (2PL)** | Acquires Shared Locks (S-Locks). Blocks writers. | Acquires Exclusive Locks (X-Locks). Blocks readers and writers. | **High.** Requires Wound-Wait or deadlock detection. | Extreme under read-heavy workloads. |
| **Serializable Snapshot Isolation (SSI)** | Lock-free reads from MVCC historical snapshot. | Writes buffer in memory, validate read-write conflict graph on commit. | **Zero.** Never deadlocks. | If contention is high, commit abort rate surges ($>20\%$). |

---

## Trade-offs

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trade-off** — A situation where improving one quality costs you another, so you must choose what matters most. Faster delivery may cost more; stronger safety may cost speed.
- *Analogy:* a bigger car is safer but uses more fuel.

**Transaction pattern** — A named way of getting all-or-nothing behaviour: local database transaction, classic 2PC (XA), 3PC, consensus-backed 2PC, or a Saga. The table compares five.

**Consistency** — Here: how strongly the system guarantees that everyone sees correct, agreeing data. *Strong* means no surprises; *eventual* means temporary disagreements are allowed.

**Strict serializability** — The strongest common guarantee: transactions behave as if executed one at a time, AND that order respects real time (if A finished before B started, A is ordered before B). *(Serializability and linearizability explained fully in the "Importance" section above)*

**External consistency** — Spanner's name for the same real-time ordering guarantee: transactions are ordered the way an outside observer's clock would order them.

**Availability** — The share of time the system answers requests correctly. *High* availability means it keeps working through failures. 2PC's availability is "poor" because a coordinator crash can freeze rows.

**Latency ($4R + 4D$, $6R + 6D$)** — How long a transaction takes. R = one network delay, D = one disk flush (explained fully in "The Mathematical Latency Penalty of 2PC" above). 2PC needs about four of each; 3PC adds a phase so about six of each.

**Sub-millisecond** — Faster than one thousandth of a second. Possible when everything happens inside one local database.

**Complexity** — How hard the solution is to build, understand and operate.

**Local DB ACID** — A normal single-database transaction. Cheap, fast, and always the preferred choice when all the data fits in one database. *(ACID explained fully in "Prerequisites" above)*

**Monolithic database / single shard** — All data in one database instance / one slice. No distributed protocol needed.

**Replica** — A copy of the database on another machine, used for backup and failover.

**Classic 2PC (XA)** — Two-Phase Commit following the X/Open XA standard; used for legacy enterprise integration.

**Legacy enterprise integration** — *Legacy* means old systems that are still in use; *integration* means connecting separate systems. Example: a 20-year-old Oracle database that must be updated together with IBM DB2.

**Oracle and IBM DB2** — Commercial database products from Oracle Corporation and IBM, common in banks and other large organisations.

**Heterogeneous databases** — Different database products from different vendors.

**Split-brain** — Two parts of a system reaching contradictory decisions after a network split. 3PC is "broken" because of this. *(explained fully in "4. Three-Phase Commit (3PC)" above)*

**Asynchronous network** — A network without a guaranteed maximum delay, which describes the real internet. *(explained fully in section 4 above)*

**Consensus 2PC (Spanner)** — 2PC over Raft/Paxos groups. *(explained fully in "6. Modern Distributed SQL" above)*

**Distributed SQL / multi-region financial ledger** — A database spread across many machines that speaks SQL; *multi-region* means its replicas sit in several geographic areas; a *ledger* is the money-movement record.

**Sagas (orchestrated)** — A Saga where a central *orchestrator* program tells each service what to do next and triggers compensations on failure. (The alternative, *choreography*, has services react to each other's events.) *(Saga explained fully in "Importance" above)*

**BASE** — A joke-name opposed to ACID: *Basically Available, Soft state, Eventually consistent*. It describes systems that stay up and accept temporary inconsistency.

**Eventual (consistency)** — Copies will agree after a delay.

**Asynchronous (low latency)** — Steps do not wait for each other; each service proceeds and others catch up later. User-facing latency is low because no cross-service locks are held.

**E-commerce checkout / high-volume** — The step in an online shop where an order is paid for; "high-volume" means very many per second.

**Column "When to Choose"** — The recommended situation for each pattern.

</details>

| Transaction Pattern | Consistency | Availability | Latency | Complexity | When to Choose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Local DB ACID** | Strong (Strict Serializability) | High (Single node/replica) | Sub-millisecond | Lowest | Monolithic database, single shard. Always prefer when possible. |
| **Classic 2PC (XA)** | Strong | **Poor (Blocks on failure)** | High ($4R + 4D$) | Medium | Legacy enterprise integration, heterogenous DBs (Oracle + DB2). |
| **3PC** | Broken (Split-brain under partition) | High | High ($6R + 6D$) | High | **Never use in real-world asynchronous networks.** |
| **Consensus 2PC (Spanner)**| Strong (External Consistency) | **High (Raft/Paxos auto-recovery)** | Medium-High | Very High | Distributed SQL, multi-region financial ledgers. |
| **Sagas (Orchestrated)**| Eventual (BASE) | **Maximum** | Low (Asynchronous) | Medium-High | Microservices, high-volume e-commerce checkout. |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production** — The live environment where real customers use the software. "Production considerations" are things you must think about before running something live.

**Microscopic transactions** — Extremely short ones. Locks are held while a 2PC transaction is open, so the shorter it is, the smaller the traffic jam.

**HTTP API calls** — *HTTP* (HyperText Transfer Protocol) is the language web programs use to talk over the network. An *API call* is one request to another service (like "charge this card"). Such calls may take seconds or never return, so they must never run while locks are held.

**File uploads / complex business logic** — Slow operations (sending big files, long calculations) that also must stay outside a transaction.

**Single-digit milliseconds** — 1 to 9 ms. *(Millisecond: one thousandth of a second)*

**Timeout** — A limit on how long to wait before giving up. *(explained fully in "2. Two-Phase Commit Protocol Specification" above)*

**`statement_timeout`** — A PostgreSQL setting: any single SQL command running longer than this limit is cancelled automatically.

**`SET statement_timeout = '2000ms';`** — `SET` changes a setting for the current session; `'2000ms'` means 2000 milliseconds = 2 seconds. Semicolon ends the command.

**Lock wait** — Time spent waiting for another transaction's lock. Never allow it to be endless, otherwise waiting requests pile up and hold connections.

**Monitor `pg_prepared_xacts`** — Regularly check PostgreSQL's built-in list of prepared transactions. *(explained fully in "5. The X/Open XA Standard" above)*

**Production incident / page on-call** — An *incident* is a real failure. To *page* is to send an urgent alert (phone/SMS) to the *on-call* engineer, the person responsible for responding outside office hours.

**Condition "count > 0 for > 2 minutes"** — Raise the alarm if even one prepared transaction exists continuously for over two minutes. Normally prepared transactions live only a few milliseconds. Symbols: `>` means "greater than".

**Saga for user-facing paths** — *User-facing* means directly seen by customers (checkout page). Sagas avoid holding locks across services. *(Saga explained fully in "Importance" above)*

**Microservices owned by different teams / decouple release lifecycles** — Each team can deploy ("release") its service when it likes. *Decoupling* means one team's schedule or outage does not force another's. A shared XA transaction would tie their databases and releases together.

**Shared database lock contention** — Teams fighting over locks in a database they share.

</details>

1. **Keep 2PC Transactions Microscopic:** Never execute external HTTP API calls, file uploads, or complex business logic inside a 2PC transaction. The transaction hold time must be measured in **single-digit milliseconds**.
2. **Enforce Transaction Timeouts:** Every participant must configure a strict statement timeout:
   `SET statement_timeout = '2000ms';`
   Never allow a distributed query to wait indefinitely for a lock.
3. **Monitor `pg_prepared_xacts` Continuously:** Any prepared transaction older than 60 seconds is a production incident. Page on-call if count $> 0$ for $> 2\text{ minutes}$.
4. **Prefer Sagas for User-Facing Paths:** If your transaction involves microservices owned by different engineering teams, reject 2PC. Sagas decouple release lifecycles and eliminate shared database lock contention.

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mistake / anti-pattern** — A common wrong approach. Studying them helps you avoid them.

**Microservices (Order Service, Payment Service, Inventory Service)** — Small separate programs: one records orders, one takes payments, one tracks stock. *(Microservice explained fully in "Importance" above)*

**XA transaction across services** — Making all three services' databases join one 2PC transaction. Wrong because one slow service stalls all.

**Payment gateway** — The external service that talks to card networks and banks; it can be slow (3 seconds in the example). While it thinks, locks stay held in all databases.

**Locked rows** — Rows reserved by a transaction, forcing others to wait. *(Locks explained fully in "Importance" above)*

**Saga** — The recommended alternative: each step commits locally, with compensating steps on failure.

**`PREPARE` writes to persistent disk** — In 2PC a "prepare" is not a mere in-memory check. The participant must save redo/undo records permanently before answering yes.

**`fsync` (undo/redo records)** — Forcing data to physical disk. Undo = old values, redo = new values. *(explained fully in "2. Two-Phase Commit Protocol Specification" above)*

**Disk I/O latency** — *I/O* = Input/Output: reading and writing. Latency = delay. Since every transaction must wait for a disk flush, the speed of the disk limits how many 2PC transactions per second are possible.

**Strictly bounded** — Cannot exceed; here, throughput cannot exceed what disk flush time allows.

**Orphan sweepers** — A background job that finds orphaned (abandoned) prepared transactions and finishes or cancels them. *(Orphaned prepared transaction explained fully in "5. The X/Open XA Standard" above)*

**Reconciliation cron** — *Reconciliation* = comparing two sets of records and fixing differences. *Cron* is a scheduler (originally from Unix) that runs a task at regular times, e.g. "every minute". Together: a scheduled job that compares what databases hold with what the coordinator believes and resolves leftovers.

**XA coordinator restarts** — After a coordinator process restarts it forgets what it was doing unless it reads its log; the sweeper cleans up whatever it missed.

</details>

1. **Assuming Microservices Should Share an XA Transaction:** Attempting to run a distributed XA transaction across Order Service, Payment Service, and Inventory Service. If the payment gateway takes 3 seconds, all database rows in Order and Inventory are locked for 3 seconds. Use a Saga.
2. **Forgetting that `PREPARE` Writes to Persistent Disk:** Thinking that `PREPARE` is just an in-memory check. A participant must `fsync` all undo/redo records to disk before replying YES. 2PC write throughput is strictly bounded by disk I/O latency.
3. **Not Configuring Orphan Sweepers:** Deploying an XA coordinator without a background reconciliation cron that inspects databases for orphaned transactions after coordinator restarts.

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Senior engineer** — An experienced engineer who owns designs. Even experts make mistakes, usually from applying a good idea in the wrong setting.

**3PC and cloud environments (Kubernetes, AWS)** — *Cloud* = rented computers over the internet. *AWS* is Amazon's cloud; *Kubernetes* is a system that runs and restarts your programs across many machines. In such networks, partitions and long pauses are normal, which is exactly where 3PC breaks. *(3PC, split-brain and network partition explained fully in "4. Three-Phase Commit (3PC)" above)*

**Mathematically proven** — Backed by a formal argument rather than opinion.

**Trades blocking for split-brain** — 3PC removes one problem (waiting forever) by introducing a worse one (inconsistent data).

**Autovacuum starvation** — PostgreSQL's automatic cleanup cannot do its job because a forgotten prepared transaction holds the "oldest transaction" marker back. *(Autovacuum, dead tuples, bloat explained fully in "Scenario 1: The Orphaned Prepared Transaction Memory Leak" and section 5 above)*

**Garbage collection (here: vacuum)** — Automatic removal of data that nobody needs any more.

**Database-wide disk bloat** — Disk space filling up with dead data.

**Deadlock trap** — Two transactions locking the same two accounts in opposite order: T1 locks A then wants B; T2 locks B then wants A; each waits forever. *(Deadlock explained fully in "7. Distributed Deadlocks: Wound-Wait vs. Wait-Die" above)*

**Global locking order / lexicographical order** — A rule that every transaction takes locks in the same sequence. *Lexicographical* means dictionary (alphabetical) order. If both transactions lock "A" before "B", a circle cannot form.

**`sort([id_A, id_B])`** — A line of code that sorts the two account ids so the smaller one is locked first. `sort(...)` arranges a list in order; the square brackets `[ ]` make a list; `id_A` and `id_B` are variable names for the two ids. Whichever transaction arrives first, both lock in the same order.

**Across all services** — The ordering rule must be applied everywhere, otherwise one violator can still cause deadlock.

</details>

1. **Thinking 3PC Solves 2PC's Problems in Cloud Environments:** Proposing Three-Phase Commit to eliminate blocking in Kubernetes or AWS. As mathematically proven, 3PC trades blocking for split-brain under network partitions—the absolute worst outcome for transactional data.
2. **Ignoring Autovacuum Starvation in PostgreSQL XA:** Allowing prepared transactions to linger for days, completely blinding the database's garbage collection mechanism and causing database-wide disk bloat.
3. **Failing to Order Lock Acquisition (Deadlock Trap):** Allowing Transaction 1 to lock Account A then Account B, while Transaction 2 locks Account B then Account A. Always enforce a global lexicographical locking order (e.g., `sort([id_A, id_B])`) across all services.

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture** — The big-picture design of a system: its parts and how they connect.

**Smell (code or architecture smell)** — A warning sign: not necessarily a bug, but a hint that something deeper may be wrong, like a strange odour in a kitchen.

**Distributed lock** — A lock shared across many machines, usually stored in a coordination service, so only one machine at a time does a task. *(Lock: a "reserved" sign; explained fully in "Importance" above)*

**etcd / Redis** — *etcd* is a small, reliable store used by systems such as Kubernetes to keep shared settings and locks; it uses Raft. *Redis* is a very fast in-memory data store often used for caching and simple locks. Wrapping a 2PC transaction in one of these locks adds a *second* system that can fail and lengthens the time locks are held.

**Cross-service database foreign keys** — A *foreign key* is a database rule that a value must match a row in another table. If service A's table references service B's table, every insert needs a transaction spanning both databases. *(Microservice, foreign key explained earlier in "Importance" and "2. Two-Phase Commit Protocol Specification")*

**Optimistic concurrency** — A strategy where transactions proceed without locks and are checked for conflicts at commit; if conflicting, one is aborted and must retry. *(SSI explained fully in "Two-Phase Locking (2PL) vs. Serializable Snapshot Isolation (SSI)" above)*

**Serialization conflict / failure** — The database's error "this transaction cannot be applied in a serial order; try again".

**Abort rate > 15%** — More than 15 of every 100 transactions fail due to conflicts: a sign of heavy contention.

**Hot key** — A single row or key that many transactions update simultaneously (e.g. a global counter or a very popular product). Everything lines up behind it.

**Batching** — Combining many small updates into one larger operation, reducing the number of times the hot row is touched.

**Pipelining** — Sending the next request before the previous one has been answered, to keep the network and disk busy and reduce waiting.

</details>

- **Distributed Locks Surrounding a 2PC Transaction:** Wrapping an XA transaction inside an etcd or Redis distributed lock. This adds double latency and introduces multiple failure modes.
- **Cross-Service Database Foreign Keys:** Microservice A has a foreign key referencing a table in Microservice B's database, forcing distributed transactions on every insert.
- **High Abort Rates Under Optimistic Concurrency:** A distributed database where $> 15\%$ of transactions fail with serialization conflicts, indicating hot keys are being updated concurrently without batching or pipelining.

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Perspective** — The viewpoint of someone senior, who weighs cost, risk and the business as well as technology. *(Principal Engineer explained fully in "Difficulty" above)*

**Strict ACID serializability** — The strongest transaction guarantee (all four ACID promises, plus equivalence to one-at-a-time execution). *(ACID and serializability explained fully in "Prerequisites" and "Importance" above)*

**Same shard / same bounded context** — A *shard* is one slice of data on one set of machines. A *bounded context* is a term from Domain-Driven Design (DDD), a way of structuring software around business areas. Each context (e.g. "Billing", "Shipping") has its own vocabulary and its own data. If two pieces of data must change atomically, keep them together in one context and one database, avoiding distributed transactions.

**Domain / domain-driven** — The business area the software is about (banking, retail).

**Business compensation vs. technical atomicity** — In the real world, mistakes are fixed after the fact with corrective entries (a refund) rather than by locking everything beforehand. Technical atomicity means the database enforces all-or-nothing.

**SWIFT / ACH / Fedwire** — Real-world money-transfer networks. *SWIFT* is the international messaging system banks use for cross-border payments. *ACH* (Automated Clearing House) is the US system for batched electronic transfers (payroll, bill payments). *Fedwire* is the US central bank's real-time large-value transfer system. They use messages and later reconciliation, not 2PC.

**Asynchronous messaging** — Sending a message and carrying on without waiting; the receiver processes it later.

**Reconciliation and compensating adjustments** — *Reconciliation*: comparing records of two parties and finding differences. *Compensating adjustment*: a new entry that corrects an earlier error.

**Eventual consistency** — Parties disagree briefly and then converge. *(explained fully in "Importance" above)*

**Consensus-Backed 2PC as the sole production choice** — If you truly need cross-partition ACID, use a database that already has this built and tested.

**CockroachDB, TiDB, Spanner** — Distributed SQL databases that build 2PC over Raft/Paxos. *TiDB* (from PingCAP) is another open-source one, compatible with MySQL. *(CockroachDB and Spanner explained fully in "Importance" above)*

**Custom 2PC coordinator** — Writing your own. Extremely error-prone: recovery, timeouts and crash cases are subtle, so rely on proven systems.

**Mandate** — To require as a rule.

**Non-negotiable** — Cannot be bargained away.

**Strategic rules** — Principles guiding decisions over years.

</details>

A Principal Engineer understands that the best distributed transaction is the one you never had to execute.

**The Principal Architect's Strategic Rules:**
1. **Domain-Driven Boundary Defense:** If two entities must be updated with strict ACID serializability, they belong in the **same database shard and the same bounded context**. If they belong to different domains, question whether strict consistency is genuinely required by the business or just laziness in product design.
2. **Embrace Business Compensation Over Technical Atomicity:** In the physical world, banks do not use 2PC for money transfers between different institutions. They use asynchronous messaging (SWIFT, ACH, Fedwire) with **reconciliation and compensating adjustments**. If global banking scales on eventual consistency and compensation, your e-commerce checkout can too.
3. **Consensus-Backed 2PC as the Sole Production Choice:** If strict multi-partition ACID is non-negotiable (e.g., in a globally distributed SQL ledger), mandate CockroachDB, TiDB, or Spanner where 2PC is backed by Raft/Paxos. Never write your own custom 2PC coordinator.

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review** — A meeting where engineers examine a proposed design and ask hard questions before it is built, to find weaknesses early. The list gives the questions a reviewer should ask about any 2PC-based system.

**Business invariant** — A rule about the business that must always be true (e.g. "money is never created or destroyed in a transfer", "stock never goes negative"). Asking "what invariant needs this?" checks whether strong atomicity is really needed or a Saga would do. *(Saga explained fully in "Importance" above)*

**Distinct databases / eventual consistency via a Saga** — Separate databases; and the weaker, "settle later" alternative. *(explained fully in "Importance" above)*

**Exclusive row locks during Phase 1** — Participants hold locks from prepare until the final verdict; the question asks for the worst-case duration. *(Locks and phases explained fully in "2. Two-Phase Commit Protocol Specification" above)*

**Orphaned locks** — Locks held by a prepared transaction whose coordinator vanished. *(explained fully in "5. The X/Open XA Standard" above)* An automated mechanism (sweeper, recovery job) should resolve them.

**p99 latency** — The delay that 99 out of every 100 requests are faster than; only the slowest 1% are slower. It shows "bad but not extreme" experience (the average hides it). If p99 = 500 ms, 1 request in 100 takes 500 ms or more.

**Network latency and fsync overhead** — Delay of messages between machines, and delay of forcing data to disk. *(explained fully in "The Mathematical Latency Penalty of 2PC" above)*

**Distributed deadlocks / global lock order / Wound-Wait** — Standoffs across machines and the ways to prevent them. *(explained fully in sections 7 above and "Common Senior Engineer Mistakes")*

**Statement and transaction timeouts** — Limits on how long one command or a whole transaction may run. *(Timeout explained fully in "Production Considerations" above)*

**Connection pool exhaustion** — All allowed connections taken, new requests refused. *(explained fully in "Importance" above)*

**Network partition between coordinator and participants** — The two can't communicate. Question 7 asks: does the system freeze (2PC blocks) or fail in a controlled way?

**Fail gracefully** — Fall back to a safe, understandable behaviour (e.g. return an error and abort) rather than hanging.

**System catalogs (`pg_prepared_xacts`) / Prometheus alerts** — The database's built-in description tables. *Prometheus* is a popular open-source monitoring tool that collects numbers (metrics) from systems over time and triggers alerts when a number crosses a threshold (e.g. "prepared transaction older than 5 min").

**PostgreSQL / MySQL** — Two widely used open-source databases. *(explained fully in "Learning Objectives" above)*

</details>

1. Exactly what business invariant requires strict ACID atomicity across these distinct databases rather than eventual consistency via a Saga?
2. What is the maximum duration a participant can hold exclusive row locks during Phase 1?
3. If the Transaction Coordinator crashes after issuing `PREPARE`, what automated mechanism detects and resolves the orphaned locks on participants?
4. What is the measured p99 network latency and disk fsync overhead across all participants in the 2PC path?
5. How does the architecture prevent distributed deadlocks? Is a global lock acquisition order or a Wound-Wait algorithm enforced?
6. Are participant databases configured with strict statement and transaction timeouts to prevent connection pool exhaustion?
7. In the event of a network partition between the coordinator and participants, does the system block (2PC) or fail gracefully?
8. Has the team verified that PostgreSQL/MySQL system catalogs (`pg_prepared_xacts`) are actively monitored by Prometheus alerts?

---

## Visual / Animation Specification

### Animation 1: Two-Phase Commit with Coordinator Failure in Limbo

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Animation specification** — A written description of an animated picture that could be built later: a timeline of what happens when. The heading "Visual / Animation Specification" means the section describes visuals, not code.

**Timeline notation `T=0ms`** — `T` means "time since the start", `ms` is milliseconds (thousandths of a second). `T=15ms` is 15 milliseconds after the beginning.

**Bank A and Bank B** — Two participants: two separate databases.

**Dispatch `PREPARE`** — The coordinator sends the phase-1 message to both banks.

**Executes query, acquires row lock, writes to WAL, votes YES** — Each bank does its part, reserves the row ("Alice" or "Bob"), logs its promise to disk, and answers `VOTE_COMMIT`. *(Row lock, WAL and votes explained fully in "1. Two-Phase Commit (2PC) Execution Flow" above)*

**Writes `GLOBAL_COMMIT` to its WAL** — The coordinator records the decision to commit before telling anybody.

**Power outage / crashes instantly** — The coordinator machine loses power before sending the decision. The packets (small chunks of data on the network) are never sent.

**State = PREPARED, row locked** — Both banks wait for a verdict while holding locks.

**Lock barriers** — Incoming queries hit rows that are locked and must wait.

**Connection pool graph 100% (500/500)** — A progress bar showing every one of the allowed 500 database connections is in use: the database can accept no more work. The block characters `█` just draw the bar.

**System status: BLOCKED** — The platform is stuck.

**Coordinator reboots at T=30,000ms (30 s)** — After restart it reads its WAL, finds `GLOBAL_COMMIT` without `END_TRANSACTION`, and re-sends the decision, then the banks finish and free the locks. *(Recovery rules explained fully in "3. The 2PC Crash Recovery Protocol" above)*
- *Note:* this timeline shows the *lucky* case where the coordinator recovers and its log survives. If the coordinator machine is gone for good, the banks stay blocked until a human acts.

</details>

```
Timeline of Events:
T=0ms: Coordinator dispatches PREPARE to Bank A and Bank B.
T=15ms: Bank A executes query, acquires row lock on "Alice", writes to WAL. Votes YES.
T=20ms: Bank B executes query, acquires row lock on "Bob", writes to WAL. Votes YES.
T=35ms: Coordinator receives both YES votes. Writes GLOBAL_COMMIT to its WAL.

T=36ms: 🔥 POWER OUTAGE! Coordinator crashes instantly!
Packets containing GLOBAL_COMMIT are NEVER sent.

T=50ms to T=10,000ms:
Bank A: State = PREPARED. Row "Alice" locked!
Bank B: State = PREPARED. Row "Bob" locked!
Incoming queries to "Alice" and "Bob" hit lock barriers.
Database connection pool graph: [████████████████████] 100% (500/500 connections).
System status: BLOCKED.

T=30,000ms: Coordinator reboots.
Coordinator reads its WAL on disk: Finds "GLOBAL_COMMIT" without "END_TRANSACTION".
Coordinator re-sends GLOBAL_COMMIT to Bank A and Bank B.
Bank A and Bank B commit and RELEASE LOCKS!
System recovers.
```

### Animation 2: Consensus-Backed 2PC (Non-Blocking)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Consensus-backed 2PC** — 2PC where the coordinator's decision record and each participant's state are kept on groups of replicated machines that agree through Raft or Paxos. *(explained fully in "6. Modern Distributed SQL" above)*

**Coordinator Paxos Group** — The set of replicas that stores the transaction's decision record, so the coordinator role does not die with one machine.

**Leader Pod 1 crashes → Paxos elects Leader Pod 2 in 400 ms** — A *pod* is one running replica process (a Kubernetes term). When the current leader dies, the others vote for a new leader. 400 ms = 0.4 s. The arrow `──►` means "leads to".

**Replicated transaction log: Status = PENDING** — The new leader reads the shared log and sees the transaction was started but not decided yet.

**Immediately resumes Phase 2** — The new leader carries on the protocol from where the old one stopped.

**Participant Shard 1 (Raft group)** — The participant is itself a group of replicas using the Raft algorithm.

**`VOTE_COMMIT` entry present** — The new shard leader finds, in the replicated log, the record that it had voted yes, so it knows to keep the locks and await the coordinator's instruction.

**Maintains lock state** — The lock information is part of the replicated data, so it survives the leader's death.

**Zero human intervention / zero connection pool exhaustion / sub-second self-healing** — Nobody has to log in to fix it; connections do not pile up; the system repairs itself in under a second. *(Connection pool exhaustion explained fully in "Importance" above)*

</details>

```
[Coordinator Paxos Group]
Leader Pod 1 crashes! ──► Paxos elects Leader Pod 2 in 400ms!
Leader Pod 2 reads replicated transaction log: "Status = PENDING".
Leader Pod 2 immediately resumes Phase 2!

[Participant Shard 1 (Raft Group)]
Leader Pod A crashes! ──► Raft elects Leader Pod B in 300ms!
Leader Pod B inspects replicated Raft log: "VOTE_COMMIT entry present".
Leader Pod B maintains lock state and awaits Coordinator instructions.

Result: Zero human intervention. Zero connection pool exhaustion. Sub-second self-healing.
```

---

## Exercises

### Conceptual

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Exercise** — A question to test whether you understood the chapter. Try each before reading answers or looking back.

**Conceptual (question type)** — Asks you to explain ideas in words rather than calculate.

**Distributed Consensus (e.g., Raft)** — Agreement among nodes on one value, needing only a majority. *(explained fully in "1. Consensus vs. Atomic Commitment" above)*

**Distributed Atomic Commitment (e.g., 2PC)** — Agreement that all nodes will commit or all will abort; needs everyone. *(explained fully in "1. Consensus vs. Atomic Commitment" above)*

**Blocking protocol / state in which a participant is blocked** — A protocol where failures can leave nodes waiting forever; the blocked state is `PREPARED` (voted yes, no verdict). *(explained fully in "3. The 2PC Crash Recovery Protocol" above)*

**Skeen's 3PC and network partitions** — An extension of 2PC with a PreCommit step that avoids blocking if only crashes happen, but that causes split-brain when the network partitions. *(explained fully in "4. Three-Phase Commit (3PC)" above)*

**`PREPARE TRANSACTION` and disconnecting clients** — Question 4 asks about PostgreSQL's phase-1 command: what happens to locks after the connection disappears (answer in section 5: they persist). *(explained fully in "5. The X/Open XA Standard" above)*

**Wound-Wait and starvation** — A deadlock-prevention rule based on transaction age; *starvation* means a transaction that is aborted repeatedly and never finishes. *(explained fully in "7. Distributed Deadlocks: Wound-Wait vs. Wait-Die" above)*

</details>

1. Explain the fundamental theoretical difference between Distributed Consensus (e.g., Raft) and Distributed Atomic Commitment (e.g., 2PC).
2. Why is Two-Phase Commit classified as a "blocking" protocol? Describe the exact state a participant must be in to become blocked.
3. How does Skeen's Three-Phase Commit (3PC) eliminate the blocking problem of 2PC, and why does it fail under network partitions?
4. In PostgreSQL, what happens to row locks held by a transaction when `PREPARE TRANSACTION` is executed and the client connection disconnects?
5. Explain the Wound-Wait distributed deadlock prevention algorithm. How does it guarantee that transactions cannot starve?

### Architecture

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture (question type)** — Asks you to design or choose a solution and justify it, rather than recall facts.

**Global financial trading platform** — A system where investors buy and sell stocks worldwide. A trade must update both the cash balance and the shares owned.

**Investor's cash balance / stock holdings** — Two different records: money in the account and number of shares owned.

**PostgreSQL in New York and Oracle in London** — Two different database products in two cities, a heterogeneous, high-latency setup (about 70+ ms apart). *(PostgreSQL, Oracle, heterogeneous explained fully in "Learning Objectives" and "Importance" above)*

**XA 2PC / Saga with compensation / Consensus-Backed 2PC** — The three options to compare. *XA 2PC*: classic two-phase commit across databases. *Saga with compensation*: independent steps with undo steps. *Consensus-Backed 2PC*: 2PC over Raft/Paxos-replicated groups. *(each explained fully above)*

**Failure modes** — The ways something can break. A good design lists them and what happens in each (e.g. "coordinator dies after prepare").

**Background reconciliation and recovery worker** — A program running constantly in the background that finds unfinished prepared transactions and resolves them. It must:
- discover orphans, by reading `pg_prepared_xacts` and the transaction manager's log;
- check whether the coordinator decided commit (`GLOBAL_COMMIT` in its log) or abort;
- then run `COMMIT PREPARED` or `ROLLBACK PREPARED` accordingly, and never guess when the decision is unknown.
*(WAL and `pg_prepared_xacts` explained fully above)*

**Orphaned transactions** — Prepared transactions whose coordinator vanished. *(explained fully in "5. The X/Open XA Standard" above)*

**Google Spanner combining 2PC with Paxos groups** — Each participant and the coordinator are Paxos groups; thus no single point of failure. *(explained fully in "Google Spanner: TrueTime, Paxos, and 2PC" above)*

**Single point of failure** — One component whose death stops the whole system. *(explained fully in "Google Spanner: TrueTime, Paxos, and 2PC" above)*

</details>

6. You are designing a global financial trading platform. A trade updates an investor's cash balance in a PostgreSQL database in New York and their stock holdings in an Oracle database in London. Evaluate whether you should use XA 2PC, a Saga with compensation, or Consensus-Backed 2PC. Detail the failure modes of your chosen approach.
7. Design a background reconciliation and recovery worker for a system using PostgreSQL `PREPARE TRANSACTION`. Detail how it discovers orphaned transactions, verifies whether the coordinator committed, and cleans up `pg_prepared_xacts` safely.
8. Explain how Google Spanner combines Two-Phase Commit with Paxos consensus groups to eliminate the single point of failure in distributed transactions.

### Quantitative

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Quantitative (question type)** — Asks you to calculate using numbers and formulas.

**Participants located in different availability zones** — The three databases sit in physically separate data centers within one cloud region, so messages take a few milliseconds. *(Availability zone explained fully in "6. Modern Distributed SQL" above)*

**Network RTT (Round-Trip Time) = 12 ms** — Time for a message to travel to a machine and back is 12 milliseconds. (1 ms = 0.001 second.) *(explained fully in "The Mathematical Latency Penalty of 2PC" above)*

**Disk `fsync()` on SSD = 2 ms** — Forcing a write onto a solid-state drive takes 2 ms. *(explained fully in "2. Two-Phase Commit Protocol Specification" and "The Mathematical Latency Penalty of 2PC" above)*

**Total minimum latency** — The shortest possible time of one transaction: use the chapter's formula `T = 4R + 4D`.

**Concurrent transactions per second** — The number of transactions updating the same row each second (50 per second here).

**Average queuing time per transaction** — How long, on average, a transaction waits in line for the row lock. For a single hot row, each transaction holds it for the lock-hold time; if arrivals are faster than service, the line grows. *(Little's Law and lock queue explained fully in "The Mathematical Latency Penalty of 2PC" above)*

**`max_connections = 200`** — A PostgreSQL setting: at most 200 simultaneous connections. *(explained fully in "Scenario 1" above)*

**Shards** — Slices of the database. Here the transaction spans 4.

**Network partition isolates the coordinator** — The coordinator is cut off after participants executed `PREPARE`, so they remain `PREPARED` and keep locks. *(explained fully in "Importance" and sections above)*

**15 new transactions per second touching locked rows** — Each such request blocks and holds one connection. The question asks how long until all 200 connections are used: roughly 200 / 15 seconds.

**Exhausted** — Used up completely. *(Connection exhaustion explained fully in "Importance" above)*

</details>

9. A 2PC transaction spans 3 database participants located in different availability zones.
   - Network RTT between coordinator and participants is $12\text{ms}$.
   - Disk `fsync()` write time on SSD is $2\text{ms}$.
   - Calculate the total minimum latency of the transaction.
   - If an account row is updated by 50 concurrent transactions per second using 2PC, calculate the average queuing time per transaction.
10. A PostgreSQL database has `max_connections = 200`. A microservice executes 2PC across 4 shards. A network partition isolates the coordinator after participants execute `PREPARE`. If the application generates 15 new transactions per second touching the locked rows, how many seconds until all database connections are exhausted?

---

## Solutions

### Exercise 9 (Quantitative Solution)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Solution** — The worked answer to the exercise.

**Formula $T_{\text{tx}} = 4R + 4D$** — The total time of 2PC: four network delays (R) plus four disk flushes (D). *(explained fully in "The Mathematical Latency Penalty of 2PC" above)*

**Worked arithmetic** — With R = 12 ms and D = 2 ms: network = 4 × 12 = 48 ms; disk = 4 × 2 = 8 ms; total = 48 + 8 = 56 ms. `×` means multiply; `\mathbf{}` is just bold formatting; ms = millisecond.

**Lock hold duration W** — How long the row stays locked: W = 56 ms = 0.056 s (divide milliseconds by 1000 to get seconds).

**Arrival rate λ (lambda)** — How many transactions show up per second: λ = 50 tx/s. "tx" = transaction.

**Utilization ρ (rho)** — The fraction of time a resource is busy: ρ = λ × W = 50 × 0.056 = 2.8. A value of 1.0 means busy 100% of the time. 2.8 means demand is 2.8 times what the row can handle.

**Capacity** — How many transactions per second the row can serve one at a time: 1 / 0.056 ≈ 17.85 per second (1 divided by 0.056).

**M/M/1 queueing theory** — A mathematical model of a single line with a single server. The letters describe the arrival pattern, the service-time pattern, and the number of servers (1). Its key result: if utilization ρ is above 1, the line grows without limit; if below 1, it stays stable. *Queue* = waiting line.

**Unstable and grows infinitely** — Because 50 arrive per second but only about 17.85 can be served, about 50 − 17.85 = 32.15 extra transactions pile up each second.

**Wait time exceeds 30 seconds / upstream HTTP timeouts** — After roughly 10 seconds of build-up, a new arrival would wait over 30 seconds. *Upstream* means the callers earlier in the chain (the web server, the mobile app); their HTTP requests give up after a time limit (a *timeout*), so users see errors.
- *Note:* the answer is a simplified estimate. Real systems differ (the model assumes random arrivals and service times), but the lesson stands: a hot row locked for 56 ms cannot sustain 50 transactions a second.

</details>

**1. Minimum 2PC Transaction Latency ($T_{\text{tx}}$):**
$$T_{\text{tx}} = 4R + 4D$$
Given $R = 12\text{ms}$ and $D = 2\text{ms}$:
- Network time = $4 \times 12\text{ms} = 48\text{ms}$
- Disk fsync time = $4 \times 2\text{ms} = 8\text{ms}$
$$T_{\text{tx}} = 48\text{ms} + 8\text{ms} = \mathbf{56\text{ms}}.$$

**2. Lock Queuing Delay Calculation:**
- Lock hold duration $W = 56\text{ms} = 0.056\text{s}$.
- Transaction arrival rate $\lambda = 50 \text{ tx/s}$.
- Utilization of the locked row $\rho = \lambda \times W = 50 \times 0.056 = 2.8$.
Since $\rho > 1.0$, the arrival rate exceeds the capacity of the locked row!
Under $M/M/1$ queueing theory, the queue is **unstable and grows infinitely**.
Every second, $50 - (1 / 0.056) = 50 - 17.85 = 32.15 \text{ transactions}$ accumulate in the wait queue.
Within 10 seconds, the wait time exceeds **30 seconds**, exhausting upstream HTTP timeouts.

---

### Exercise 10 (Quantitative Solution)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Connection pool exhaustion timeline** — A calculation of how quickly all database connections become taken after the failure begins.

**Total connections available: 200** — The `max_connections` limit. *(explained fully in "Scenario 1" above)*

**Blocked transactions rate: 15 requests/sec** — New requests per second that touch the locked rows and wait. Each waiting request keeps its connection open and never returns it.

**Formula: Time to Exhaustion = Total Connections ÷ Arrival Rate** — The fraction bar means divide: 200 ÷ 15 ≈ 13.33 seconds. `≈` means "approximately".

**Saturated** — Completely full.

**Taking down unrelated services** — A database's connections are shared; once they are all used, even services that never touch the locked rows can't get a connection. This is a *blast radius* problem (how far a failure spreads).

**Note** — The calculation ignores connections already in use and the four prepared transactions' own connections, so the true figure is somewhat shorter; the main point is that it takes only seconds.

</details>

**Connection Pool Exhaustion Timeline:**
- Total connections available: 200.
- Incoming blocked transactions rate: $15 \text{ requests/sec}$.
- Each incoming query attempts to read or write the locked rows and blocks, holding its client connection open.

$$\text{Time to Exhaustion} = \frac{\text{Total Connections}}{\text{Arrival Rate}} = \frac{200}{15} \approx \mathbf{13.33 \text{ seconds}}.$$
In just **13.3 seconds**, all 200 database connections are completely saturated, taking down the entire database instance for all other unrelated services.

---

## Interview Questions

### Beginner

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interview question** — A question commonly asked when hiring engineers, here grouped by level. They test whether you can explain, not just recite.

**Two-Phase Commit (2PC)** — The protocol that makes several nodes either all commit or all abort a transaction. *(explained fully in "Importance" above)*

**The two phases** — Phase 1 Prepare: the coordinator asks "can you commit?"; each participant locks its data, saves its work and replies yes or no. Phase 2 Commit/Abort: if all said yes the coordinator orders commit, otherwise abort; participants obey and release locks.

**Problem it solves** — Keeping data correct when one logical operation touches several databases, so money is never lost or created.

**Local database transaction** — A transaction inside a single database, handled entirely by that database's own log and locks.

**Distributed transaction** — A transaction whose changes span several databases or machines, needing a protocol like 2PC. *(Transaction, distributed system explained fully in "Importance" above)*

</details>

- What does Two-Phase Commit (2PC) do, and what problem does it solve?
- What are the two phases of 2PC, and what happens in each phase?
- What is the difference between a local database transaction and a distributed transaction?

### Senior

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Blocking protocol; coordinator crash after all vote YES** — If the coordinator dies after everyone voted yes, participants are `PREPARED` and cannot decide; they hold locks until the coordinator returns. *(explained fully in "2. The Fatal Indefinite Blocking State" and "3. The 2PC Crash Recovery Protocol" above)*

**X/Open XA standard** — The industry standard for running 2PC across different databases using a transaction manager. *(explained fully in "5. The X/Open XA Standard" above)*

**`PREPARE TRANSACTION`** — PostgreSQL's built-in way to do XA phase 1: detach a transaction, persist it, and keep its locks until `COMMIT PREPARED` or `ROLLBACK PREPARED`. *(explained fully in "5. The X/Open XA Standard" above)*

**Sagas vs. 2PC** — A *Saga* does steps one by one as independent local transactions with undo steps (compensations). It avoids long locks and works well across services, but gives up *isolation* and strong consistency: other people may briefly see half-finished state, and undoing is business-level, not automatic. 2PC gives strong atomic, isolated results but locks everything and blocks on failures. *(Saga, eventual consistency explained fully in "Importance" above)*

**Consistency guarantee** — Which promise about what readers see a design offers. Sagas sacrifice strict, immediate consistency and isolation.

</details>

- Why is 2PC considered a blocking protocol? What happens if the coordinator crashes after all participants vote YES?
- Explain the X/Open XA standard. How does PostgreSQL implement XA using `PREPARE TRANSACTION`?
- Compare 2PC with Sagas. When is a Saga preferred over 2PC, and what consistency guarantee does a Saga sacrifice?

### Staff

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Staff (level)** — A senior-plus engineering level, above "senior" and below "principal"; leads designs across a team or several teams. *(Principal Engineer explained fully in "Difficulty" above)*

**Skeen's Three-Phase Commit** — 2PC plus a `PreCommit` phase; under crashes alone participants can time out safely, but under partitions the two sides decide differently. *(explained fully in "4. Three-Phase Commit (3PC)" above)*

**Node failure vs. network partition** — A *node failure* is one machine stopping. A *network partition* is the network splitting while machines stay alive. 3PC copes with the first, not the second.

**Distributed SQL databases (CockroachDB, Google Spanner)** — Databases offering SQL across many machines. *(explained fully in "Importance" above)*

**Coordinator single point of failure** — The weakness of plain 2PC. They avoid it by replicating the coordinator's decision record via consensus. *(explained fully in "6. Modern Distributed SQL" above)*

**Wound-Wait vs. Wait-Die** — The two timestamp-based deadlock-prevention rules. *(explained fully in "7. Distributed Deadlocks" above)* Wound-wait forces younger holders to abort when an older transaction arrives, while wait-die lets younger requesters abort themselves. Wait-die tends to abort more often because a younger transaction may die repeatedly even though the older one it was waiting for might have finished soon.

**Abort rate / high contention** — Share of cancelled transactions; contention = many transactions fighting for the same data. *(explained fully in "Architecture Smells" above)*

</details>

- Walk me through Skeen's Three-Phase Commit (3PC). How does it avoid blocking under node failure, and why does it fail under network partitions?
- How do modern distributed SQL databases like CockroachDB and Google Spanner implement 2PC without suffering from the coordinator single-point-of-failure?
- Explain the Wound-Wait deadlock prevention algorithm. Why does it produce lower abort rates than Wait-Die under high contention?

### Principal

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chief Architect / fintech** — A *Chief Architect* is the person responsible for the overall technical design of a company. *Fintech* (financial technology) is a company that provides financial services using software.

**Multi-currency cross-border payments** — Moving money between countries and in different currencies (dollars, euros, yen). Each hop involves different banks and legal systems.

**Strict serializable ACID consistency** — The strongest guarantee: transactions behave as if executed one at a time, in real-time order, and are fully durable. *(explained fully in "Trade-offs" and "Prerequisites" above)*

**Five independent banking entities with distinct relational databases** — Five separate organisations, each with its own database, that cannot be forced to run the same software or share locks.

**Feasibility** — Whether something is practically possible.

**Systemic risks** — Dangers that affect the whole system: *lock hold times* (how long rows stay reserved), *network partitions*, and *MTTR*.

**MTTR (Mean Time To Recovery/Repair)** — The average time to restore service after a failure. A long MTTR on a blocking protocol means long outages.

**Outbox pattern** — A technique: instead of writing to a database and sending a message separately (which can half-fail), you write the message into an "outbox" table in the same local transaction as the business data. A separate process then reads the outbox and delivers the messages reliably. It solves the dual-write problem. *(Dual-write explained fully in "Prerequisites" above)*

**Sagas with semantic locks** — Multi-step operations with compensations plus application-level "pending" flags instead of database locks. *(explained fully in "Scenario 2" and "Importance" above)*

**Automated ledger reconciliation** — Software that automatically compares the records of all parties and flags or corrects mismatches. *(Ledger and reconciliation explained fully above)*

**Automated disaster recovery system** — A system that restores correct operation after a major failure without humans doing it by hand.

**Mission-critical distributed database cluster** — A group of database machines the business cannot afford to lose. *(explained fully in "Importance" above)*

**Orphaned prepared transactions across PostgreSQL shards** — Leftover prepared transactions on several database slices after a crash. A safe automatic fix reads the coordinator's durable decision record: commit if it says commit, abort if it says abort or has no record (the presumed-abort rule), and otherwise waits.

**Without human intervention while guaranteeing zero split-brain** — Fully automatic, never making conflicting decisions. *(Split-brain explained fully in "4. Three-Phase Commit (3PC)" above)*

</details>

- You are the Chief Architect of a global fintech firm handling multi-currency cross-border payments. The business demands strict serializable ACID consistency across 5 independent banking entities with distinct relational databases. Evaluate the feasibility of 2PC, detail the systemic risks (lock hold times, network partitions, MTTR), and present an alternative architecture based on Outbox patterns, Sagas with semantic locks, and automated ledger reconciliation.
- Design an automated disaster recovery system for a mission-critical distributed database cluster that suffers a network partition during an XA 2PC commit. How do you resolve orphaned prepared transactions across PostgreSQL shards without human intervention while mathematically guaranteeing zero split-brain?

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Summary** — A short list recalling the chapter's main points. Each bullet below is a recap with the term explained.

**Atomic Commitment vs. Consensus** — Consensus needs a *majority* (⌊N/2⌋ + 1 of N nodes, i.e. more than half, rounded down then plus one) to agree. Atomic commitment needs *unanimity* (all N) so a single no or failure aborts. *(explained fully in "1. Consensus vs. Atomic Commitment" above)*

**2PC mechanics** — Phase 1 (Prepare): take locks, save the work and a vote in the write-ahead log, reply. Phase 2: coordinator broadcasts the global decision, participants commit or roll back, release locks, and acknowledge. The arrow `$\to$` means "leads to". *(explained fully in "2. Two-Phase Commit Protocol Specification" above)*

**Indefinite blocking hazard** — After voting `VOTE_COMMIT` a participant is `PREPARED`; if the coordinator crashes before sending its decision, it must keep locks until the coordinator recovers. *(explained fully in "2. The Fatal Indefinite Blocking State" above)*

**3PC partition failure** — Three-Phase Commit adds `PreCommit` so that timeouts are safe under crash-stop failures, but a network partition makes two groups decide differently (split-brain). *(explained fully in "4. Three-Phase Commit (3PC)" above)*

**XA in relational databases** — `PREPARE TRANSACTION` and `COMMIT PREPARED` implement the XA phases. Forgotten prepared transactions stop vacuum from reclaiming dead tuples (old row versions) and can exhaust connections. *(explained fully in "5. The X/Open XA Standard" above)*

**Consensus-Backed 2PC** — Spanner and CockroachDB replace single nodes with Paxos/Raft groups and keep transaction records in *replicated state machines* so a machine failure cannot block. *(explained fully in "6. Modern Distributed SQL" above)*

**Deadlock management** — Using timestamps to prevent deadlock cycles: Wound-Wait (preemptive: old forces young to abort; used by Spanner) and Wait-Die (non-preemptive: young aborts itself). *(explained fully in "7. Distributed Deadlocks" above)*

</details>

- **Atomic Commitment vs. Consensus:** Consensus requires majority agreement ($\lfloor N/2 \rfloor + 1$); atomic commitment requires universal unanimity ($N$ out of $N$). A single failure aborts a 2PC transaction.
- **2PC Protocol Mechanics:** Phase 1 (Prepare, lock acquisition, persistent WAL logging, voting) $\to$ Phase 2 (Global Decision broadcast, local commit/rollback, lock release, ACK).
- **The Indefinite Blocking Hazard:** Once a participant votes `VOTE_COMMIT`, it enters the `PREPARED` state. If the coordinator crashes before delivering the decision, the participant must hold exclusive database locks indefinitely until the coordinator recovers.
- **3PC Partition Failure:** 3PC introduces a `PreCommit` phase to allow non-blocking timeouts under crash-stop assumptions, but causes catastrophic split-brain under real-world network partitions.
- **X/Open XA in Relational Databases:** Implemented via `PREPARE TRANSACTION` and `COMMIT PREPARED`. Lingering prepared transactions prevent vacuum tuple reclamation and exhaust connection pools.
- **Consensus-Backed 2PC:** Google Spanner and CockroachDB eliminate 2PC blocking by replacing single nodes with Paxos/Raft consensus groups and writing transaction records to replicated state machines.
- **Deadlock Management:** Distributed transactions avoid deadlock cycles using timestamp ordering algorithms: Wound-Wait (preemptive, favored by Spanner) and Wait-Die (non-preemptive).

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Self-check list** — Each item is a skill. If you cannot explain one in your own words, re-read that section.

**✅** — A tick meaning "you should be able to do this".

**Mathematical difference between Consensus and Atomic Commitment** — Majority (⌊N/2⌋ + 1) vs. unanimity (N of N). *(explained fully in "1. Consensus vs. Atomic Commitment" above)*

**Exact sequence of `fsync()` writes in the 2PC WAL protocol** — The disk writes that must be forced in order: coordinator's start record, each participant's prepare/vote record, coordinator's decision record, each participant's commit record. *(`fsync` and WAL explained fully above)*

**Why `PREPARED` participants cannot unilaterally decide** — Because either choice might contradict the coordinator's decision, breaking atomicity. *(explained fully in "3. The 2PC Crash Recovery Protocol" above)*

**3PC split-brain in partitioned cloud networks** — Two groups time out into different decisions. *(explained fully in "4. Three-Phase Commit (3PC)" above)*

**Detect and clear orphaned prepared transactions with `pg_prepared_xacts`** — Query that list, find old entries, and run `ROLLBACK PREPARED` or `COMMIT PREPARED` as appropriate. *(explained fully in "5. The X/Open XA Standard" above)*

**Spanner and CockroachDB combining 2PC with Paxos/Raft** — Replicated groups make each participant and coordinator durable. *(explained fully in "6. Modern Distributed SQL" above)*

</details>

- ✅ The mathematical difference between Consensus and Atomic Commitment
- ✅ The exact sequence of disk `fsync()` writes required by the 2PC WAL protocol
- ✅ Why participants in the `PREPARED` state cannot unilaterally abort or commit on coordinator timeout
- ✅ Why Three-Phase Commit produces split-brain in partitioned cloud networks
- ✅ How to detect and clear orphaned prepared transactions in PostgreSQL using `pg_prepared_xacts`
- ✅ How Spanner and CockroachDB combine 2PC with Paxos/Raft to achieve non-blocking distributed transactions

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter 27 — Messaging & Event-Driven Systems** — The next lesson, about systems where programs communicate by sending messages through an intermediary rather than calling each other directly and waiting.

**Synchronous vs. asynchronous** — *Synchronous* (this chapter): the caller waits for the answer (like a phone call). *Asynchronous* (next chapter): the caller sends a message and carries on; the reply or action happens later (like a letter). *(Synchronous explained fully in "Importance" above)*

**Event-driven** — A design where programs react to *events* (facts such as "order placed") that others publish, instead of being called directly.

**Message queue / broker** — A *message* is a small packet of data one program sends to another. A *queue* holds messages in order until the receiver is ready. A *broker* is the server software that stores and delivers them. Producers (senders) and consumers (receivers) don't need to be online at the same time.
- *Analogy:* a post office holding letters until the recipient collects them.

**Log-based vs. queue-based brokers** — A *log-based* broker (Apache Kafka) appends every message to a durable, ordered log that consumers read at their own pace and can re-read. An *index/queue-based* broker (RabbitMQ) typically removes messages once delivered. *Apache Pulsar* is another broker that separates storage and serving. *(Apache Kafka, RabbitMQ and Pulsar are popular open-source message systems.)*

**Zero-copy disk I/O (`sendfile`)** — Normally data read from disk is copied several times through memory before being sent over the network. *Zero-copy* means the operating system sends it straight from disk cache to network card without extra copies, saving CPU. `sendfile` is the Linux system call that does this. *(I/O = Input/Output: reading and writing)*

**OS page cache** — The operating system's reserve of recently used disk data kept in fast memory (RAM). Reading from it is much faster than going to disk. "Page cache dominance" means Kafka-style brokers rely on it heavily.

**Partition offset management** — A *partition* is one ordered stream within a topic (a named channel of messages); an *offset* is the position number of a message within it. Consumers record the offset to remember where they stopped reading.

**Consumer group rebalancing (Eager vs. Cooperative Sticky)** — A *consumer group* is a set of programs that share the reading of a topic, each taking some partitions. *Rebalancing* means redistributing partitions when members join or leave. *Eager* rebalancing stops everyone and reassigns from scratch; *Cooperative Sticky* moves only the partitions that must move and keeps the others reading.

**Message ordering guarantees** — Promises about the order in which messages are delivered (e.g. in order within one partition).

**Poison pill / dead-letter queue (DLQ)** — A *poison pill* is a malformed message that makes the consumer fail every time it tries to process it. A *dead-letter queue* is a side queue where such messages are moved after failures so the main flow is not blocked.

**Asynchronous distributed architecture** — A system of many machines connected through messages rather than waiting calls.

</details>

**Chapter 27 — Messaging & Event-Driven Systems: Inside the Broker.** Having deconstructed synchronous distributed transactions, Chapter 27 dives into the heart of asynchronous distributed architecture: messaging systems. We will explore message queue internals (log-based brokers like Apache Kafka vs. index/queue-based brokers like RabbitMQ and Apache Pulsar), zero-copy disk I/O (`sendfile`), OS page cache dominance, partition offset management, consumer group rebalancing algorithms (Eager vs. Cooperative Sticky), message ordering guarantees, and poison-pill / dead-letter queue architectures.
