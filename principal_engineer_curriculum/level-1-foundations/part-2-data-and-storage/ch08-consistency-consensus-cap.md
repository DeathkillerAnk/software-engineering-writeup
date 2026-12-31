# Chapter 8 — Consistency, Consensus, and the CAP Theorem

## Difficulty

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson in this curriculum (a *curriculum* is a planned sequence of lessons). This is Chapter 8. It builds on earlier chapters, but the boxes like this one re-explain every word you need, so you can read it on its own.

**Difficulty label** — A short tag telling you how hard the lesson is. It is not a judgement of you; it is a warning that the ideas need patience.

**Advanced → Expert** — The arrow `→` here means "going up to". So the difficulty ranges from *Advanced* (ideas that even many working programmers only half-know) up to *Expert* (ideas that specialists argue about). Everything is explained step by step in these boxes, and it is perfectly normal to read the tricky parts twice.

</details>

Advanced → Expert

## Importance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Computer** — A machine that stores information and follows very precise written instructions to change that information. Phones, laptops and the big machines that run websites are all computers.
- *Analogy:* a tireless clerk who does exactly what the instruction sheet says.

**Program / software** — A list of instructions a computer follows. A web browser, a banking app, and a database are all programs.

**Data** — Any information a computer stores: your account balance, a photo, a username, a blog post.

**Network** — A set of cables and radio links that lets computers send each other small messages. The internet is the biggest network. Networks are not perfect: a message can be delayed, can be lost, or can arrive twice.
- *Analogy:* a postal system. Letters usually arrive, but sometimes they are late or lost, and you cannot always tell which.

**Server** — A computer whose job is to answer requests that arrive over a network. When you open a shopping app, your phone sends a request to a server, and the server sends back the product list.

**Node / machine** — Engineers call one computer in a group of computers a *node* (or just a *machine*). "A 3-node cluster" means a team of 3 computers working together (a *cluster* is such a team).

**Crash / failure** — A crash is when a computer or program suddenly stops working (power cut, bug, broken hardware). A *failure* is any such breakage. In big systems, something is always failing somewhere, so engineers plan for it.

**Copy (replica) / replication** — A *replica* is an extra copy of the same data kept on another computer. *Replication* is the act of keeping those copies up to date. Why bother? If one computer dies, another still has the data, and more computers can answer questions at once.
- *Example:* your account balance of $500 is stored on three computers at once.

**Distributed system** — A system where several computers cooperate over a network to look like one service. Almost every large website works this way, because one computer is not big or safe enough.
- *Analogy:* a restaurant chain with many branches that must all keep the same menu and prices, communicating only by post.

**Read / write** — A *write* changes stored data ("set balance to $400"). A *read* looks at stored data ("what is the balance?").

**Consistency** — The question "do all copies, and all people looking at them, agree about what the data is?" If you deposit $100 and every computer immediately shows the new balance, the system is very consistent. If some still show the old balance, it is less consistent.
- *Why it matters:* this whole chapter is about the different promises a system can make about this agreement, and what each promise costs.

**Stale data** — Out-of-date data: an old copy that does not yet include the latest change. Like reading yesterday's newspaper and thinking it is today's news.

**Availability** — A system is *available* if it answers every request instead of showing an error. High availability means "it almost always works".

**Theorem** — A statement that has been mathematically *proven* true, not just observed. A theorem tells you what is impossible, however clever you are.

**CAP theorem** — A famous proven result: when the network breaks apart, a distributed system cannot be both perfectly consistent and always available. (The letters stand for Consistency, Availability, Partition tolerance — all explained in "1. The CAP Theorem — Precisely" below.)

**Partition (network partition)** — The network splits so that some computers can no longer talk to others, though each group may still be running fine. *(Explained in detail in the "Prerequisites" and "Learning Objectives" boxes below.)*

**Linearizability** — The strictest consistency promise: the system behaves as if there were only one copy of the data, and every operation happened at one instant. *(Explained fully in "Linearizability (Strict Consistency, External Consistency)" below.)*

**Eventual consistency** — A weaker promise: copies may disagree for a while, but if no new changes arrive they will all end up the same. Think of gossip spreading: not everyone knows at once, but eventually everyone does.

**AP / CP system** — Shorthand for the choice made during a network split. *CP* = keep Consistency, give up Availability (refuse to answer rather than risk a wrong answer). *AP* = keep Availability, give up Consistency (always answer, even if the answer might be out of date).

**Architecture / architectural decision** — The overall design of a software system (which computers, which databases, how they talk). An *architectural decision* is a big design choice that is expensive to change later, such as "use database X".

**Vendor claims** — What a company that sells a product says about it ("our database is strongly consistent!"). Evaluating them means checking what the words really promise.

**Failure mode** — A specific way something can break and what then happens. "If the network is cut, writes are refused" is a failure mode.

**Principal Engineer** — A very senior software engineer who makes the biggest technical decisions across a company. This curriculum aims to teach that level of thinking.

**Must Know** — A label meaning "essential; you will be expected to know this."

</details>

**Must Know** — This is the most theoretically dense chapter in the curriculum, and the most misunderstood topic in distributed systems engineering. The CAP theorem is regularly cited and almost universally misapplied. Linearizability is confused with "strong consistency." Eventual consistency is assumed to mean "sometimes wrong." Engineers choose "AP systems" without understanding what they are actually giving up. A Principal Engineer who cannot precisely define these terms cannot make principled architectural decisions, cannot evaluate vendor claims, and cannot reason about failure modes. This chapter fixes that.

## Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prerequisites** — Things you are expected to know before starting. Here they point to Chapters 7 and 3. The boxes in this chapter re-explain what you need, so you will not be lost.

**Chapter 7 — Storage Engines and Database Internals** — A chapter about how databases store data on disk and keep it safe. A *database* is a program that stores information in an organized way so it can be searched and changed quickly. A *storage engine* is the part of a database that actually writes and reads the bytes on disk. *Internals* just means "how it works inside".

**WAL (Write-Ahead Log)** — A database's diary. Before changing the real data, the database first writes a line in the log describing the change ("balance 500 → 400"). If the power dies mid-change, the database reads the log on restart and finishes or undoes the change safely. The log is *append-only*: new lines are only added at the end, never edited.
- *Analogy:* a shop assistant who writes each sale in a notebook before putting money in the till, so after an interruption you can check the notebook.

**Replication basics** — Keeping several copies of data on different computers in sync. One common method: a *primary* (the computer that accepts changes) sends each log entry to *secondaries* / *replicas* (computers that copy it). *(A fuller explanation of replicas is in the "Importance" box above.)*

**Chapter 3 — Network Layers, TCP & UDP** — A chapter on how computers send messages. *Network layers* are stacked jobs (wiring, addressing, delivery, applications) that each solve one part of the problem.
- **TCP (Transmission Control Protocol)** — A set of rules (a *protocol*) for sending data reliably: it numbers the pieces, checks they arrived, and resends lost ones. Slower to start, but dependable. Web pages and databases use it.
- **UDP (User Datagram Protocol)** — A set of rules that just sends messages without checking they arrived. Faster, with no guarantees. Used for video calls and games where a lost fragment is acceptable.

**Network partition** — The network splits into groups of computers that cannot reach each other. Each group may be healthy; they just cannot talk. This is different from one computer crashing.
- *Analogy:* a snow storm cuts the phone lines between two offices of the same company.

**Timeout** — A rule like "if I hear nothing back in 2 seconds, assume something is wrong." Timeouts are how computers *guess* that another computer is dead or unreachable. They are only guesses: the other computer might just be slow.

</details>

Chapter 7 — Storage Engines and Database Internals (WAL, replication basics)
Chapter 3 — Network Layers, TCP & UDP (network partitions, timeouts)

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Learning objective** — A sentence saying what you will be able to do after the lesson. This list is the chapter's goal checklist.

**CAP theorem** — A proven result about distributed systems: during a network split, you cannot keep both perfect consistency and full availability. *(Explained fully in "Importance" above and in "1. The CAP Theorem — Precisely" below.)*

**Precisely** — With exact, unambiguous wording. In this field, loose wording (for example "consistency") causes real engineering mistakes, so definitions must be exact.

**Partition** — A network split into groups that cannot talk to each other. *(Explained fully in "Prerequisites" above.)*

**Misapplied** — Used in the wrong way, for example quoting a theorem to justify a choice it does not actually support.

**PACELC** — A refinement of CAP, pronounced "pass-elk". It says: if there is a Partition, choose Availability or Consistency; Else (no partition) choose Latency or Consistency. *Latency* means the waiting time for an answer. *(Explained in "3. PACELC — A More Useful Model".)*

**Consistency model** — A written promise about what answers readers may see after data changes. There are many promises, from very strict to very relaxed.

**Spectrum** — A line with a strict end and a relaxed end, with many options in between, like a volume knob.

**Linearizability / eventual consistency** — The strictest and a very relaxed consistency model. *(Both explained in the "Importance" box above.)*

**Consensus** — Getting several computers to agree on one single answer, even though some may crash and messages may be lost. Example: all computers must agree on who the boss is, or on which of two conflicting changes happened first.

**Raft** — A well-known *algorithm* (a step-by-step recipe) for consensus, designed to be easy to understand. It has three parts: *leader election* (choose one boss computer, the *leader*, by voting), *log replication* (the leader copies a list of changes, the *log*, to the others, the *followers*), and *safety* (rules ensuring agreed changes are never lost).

**Safety guarantee** — A promise that something bad will never happen. For Raft: an agreed change will never disappear.

**Paxos** — An older consensus algorithm (invented by Leslie Lamport) that is proven correct but famously hard to understand.

**Distributed transaction** — A single all-or-nothing operation that touches data on several computers, e.g. subtract $100 from an account on computer A and add $100 to an account on computer B; both must happen or neither.

**etcd** — A small database (pronounced "et-see-dee") that stores critical settings for clusters and uses Raft so that its copies always agree. Kubernetes (a popular tool that runs many programs across many computers) uses it as its memory.

**ZooKeeper** — Apache ZooKeeper: another coordination service that many big systems use for agreement tasks like "who is the leader".

**Kafka** — Apache Kafka: software that moves huge streams of messages between programs (like a super-fast, durable postbox). Newer versions use Raft internally (called *KRaft*).

**CockroachDB** — A database that spreads data across many computers and uses Raft to keep copies in agreement.

</details>

By the end of this chapter you will be able to:

1. State the CAP theorem precisely — including what "partition" means and what the theorem actually proves.
2. Explain why the CAP theorem is frequently misapplied and what the PACELC model adds.
3. Define the consistency models on the spectrum from linearizability to eventual consistency — with precise definitions and examples.
4. Explain what "consensus" means in distributed systems and why it is hard.
5. Describe how the Raft consensus algorithm works: leader election, log replication, and safety guarantees.
6. Explain how Paxos differs from Raft conceptually.
7. Connect consensus algorithms to real systems: etcd, ZooKeeper, Kafka, CockroachDB.
8. Explain why you cannot have distributed transactions without consensus.

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Distributed data** — Data stored on several computers rather than one. *(Distributed systems are explained in "Importance" above.)*

**Hidden assumption** — A belief built into a design that nobody wrote down. "Reading right after writing will show my write" is a hidden assumption that is sometimes false.

**Cassandra** — Apache Cassandra: a database designed to spread data across many computers and to keep answering even if some fail. By default it favours availability over strict consistency.

**Eventually consistent** — Copies may disagree for a while but converge. *(Explained fully in "Importance" above.)*

**Payment idempotency** — An *idempotent* operation is one that gives the same result whether you do it once or many times. If a payment request is accidentally sent twice because of a network hiccup, an idempotent design charges only once. To detect duplicates, the system must check "did I already process request #123?" — which requires reading the latest data. With stale reads, the duplicate may slip through.

**PostgreSQL** — A very popular open-source database. Often run with one *primary* (accepts writes) and one or more *secondaries* (copies).

**Primary-secondary setup** — One computer (primary) is the boss for changes; others (secondaries) copy it. If the primary dies, a secondary may be promoted ("failover").

**Commit / commits** — A *commit* is the moment a change is made permanent and official. "The last 3 commits" = the last three finished changes.

**Replicated (to the secondary)** — Copied. The worry in the chapter: the primary finished 3 changes but died before copying them, so the secondary lacks them.

**Linearizable** — Behaving as though there were only one copy of the data. *(Explained in "Importance" above.)*

**Distributed lock** — A "do not disturb" sign shared by many computers: only one of them may hold it at a time, and only the holder may do a certain job (like updating a bank record). Locks need the strictest consistency, because two holders at once defeats the purpose.

**Network partition** — A network split. *(Explained in "Prerequisites" above.)*

**Consensus algorithm** — A recipe by which computers agree on one answer. *(Explained in "Learning Objectives" above.)*

**`acks=all` (Kafka setting)** — When a program sends a message to Kafka, `acks` controls how many copies must confirm receipt before Kafka says "got it". `acks=all` means all *in-sync* replicas (the copies that are keeping up) must confirm. The text asks whether this is the same as consensus. Short answer: not quite.
- *Note:* `acks=all` is a replication rule, not a full consensus algorithm by itself.

**Quorum write vs linearizable write** — A *quorum* is a minimum group of computers (usually a majority) whose agreement makes a decision valid. A quorum write is confirmed once that many copies have it. This does not by itself guarantee linearizability, which also requires a strict ordering of all operations. *(Quorums are explained fully in "7. Quorums — The Mathematics of Distributed Agreement".)*

**Intuition** — A feeling for how something works, as opposed to formal proof. The text says intuition alone cannot answer these questions.

**Vocabulary: serializability, leader election, split-brain** — *Serializability*: concurrent multi-step transactions behave as if they ran one after another. *Leader election*: choosing which computer is the boss. *Split-brain*: after a network split, two computers each believe they are the boss and both accept changes, causing conflicting data. All three are explained in detail later in this chapter.

**First principles** — Starting from basic facts and building up logically instead of memorizing rules of thumb.

</details>

Every architectural decision about distributed data involves a hidden assumption about consistency:

- "We use Cassandra, so it's eventually consistent" — but what does that mean for payment idempotency?
- "We use a primary-secondary PostgreSQL setup" — is it linearizable? What happens if the primary fails and the secondary hasn't replicated the last 3 commits?
- "We use etcd for distributed locks" — what consensus algorithm does it use, and what happens if a network partition splits the etcd cluster?
- "We use Kafka with `acks=all`" — is that the same as consensus? What is the difference between a quorum write and a linearizable write?

These questions cannot be answered by intuition alone. They require a precise vocabulary: linearizability, serializability, quorum, consensus, leader election, split-brain. This chapter builds that vocabulary from first principles.

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mental model** — A simple picture in your head that lets you predict how something behaves. This section is the chapter's one-paragraph summary.

**Single-machine system** — A program that runs entirely on one computer. All its parts live in the same box, so they can easily look at the same data.

**Correctness** — The system does the right thing: balances add up, no change is lost, no one sees nonsense.

**CPU (Central Processing Unit)** — The chip that carries out a computer's instructions one tiny step at a time, billions of steps per second.

**Memory (RAM)** — The computer's fast, short-term workspace where running programs keep their data. *Shared memory* means several parts of a program (or several processors) look at the very same memory, so a change made by one is visible to the others.

**Memory ordering** — Rules inside a CPU about when one processor's changes to memory become visible to the others. On one machine, hardware enforces these rules for you.

**OS (Operating System) / scheduling** — The OS (Windows, macOS, Linux) is the master program that manages the computer. *Scheduling* is the OS deciding which running task gets the CPU next. On one machine the OS can force tasks to take turns safely.

**Global clock** — A single clock that every computer trusts and agrees on. In a distributed system there is none: each computer's clock drifts a little, so you cannot reliably say "event A happened at exactly 10:00:00.003 before event B" across machines.

**No shared memory (in a distributed system)** — Different computers cannot peek into each other's memory. The only way to share information is to send a message over the network.

**Silently drop or delay messages** — The network may lose a message or hold it up, and the sender is not told. All it can do is wait and guess.

**State** — All the data a system currently holds (the "situation right now").

**Consistency models** — Written promises about what answers readers may see. *(Explained in "Learning Objectives" above.)*

**Consensus algorithm** — A recipe for computers to agree on one value despite failures. *(Explained in "Learning Objectives" above.)*

**Stale data (AP) vs refusing to serve (CP)** — *Stale*: out of date. *AP*: always answer, even if the answer might be old. *CP*: refuse to answer unless certain it is correct. *(Explained fully in "Importance" above.)*

**Latency** — The time between asking and receiving the answer, measured in milliseconds (ms, a thousandth of a second). Being "consistent" often means waiting for several computers to confirm, which raises latency.

**Trade latency for consistency** — "Trade" means swapping one good thing for another: to get the correct, up-to-date answer you must accept a slower one.

</details>

> **In a single-machine system, correctness is enforced by the CPU's memory ordering and the OS's scheduling. In a distributed system, there is no global clock, no shared memory, and the network can silently drop or delay messages. Consistency models define what "correct" means when you can no longer see all state simultaneously. Consensus algorithms are the mechanism by which distributed nodes agree on a single value despite failures. The CAP theorem proves that when the network partitions — and it will — you must choose between serving requests with potentially stale data (AP) or refusing to serve until you are certain (CP). PACELC adds: even without partitions, you must still trade latency for consistency.**

---

## Intuition

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

This section tells a story using a bank. Each idea in the story has a technical name.

**Ledger** — A book recording transactions and balances. In the story each teller keeps their own copy. In computers, each copy is a *replica*.

**Replica (a copy of the data on a different computer)** — Here, each branch's ledger is one replica of your balance.

**Balance / deposit / withdraw** — *Balance* is the money in the account. *Deposit* adds money; *withdraw* removes it. Each is a *write* (a change) to the data.

**Synchronization (synchronize)** — Making sure several parties agree and take turns instead of acting at once. The "one shared pencil" in the story is a *lock*: only the pencil-holder can write.
- *Analogy:* a microphone passed around in a meeting; only the one holding it speaks.

**Perfectly consistent (linearizable)** — Every update becomes visible everywhere before the next action starts. Safe but slow, since every action waits for all branches.

**Propagate / propagation** — A change spreading from one copy to the others over time. Like news travelling by mouth.

**Eventually consistent** — Copies may disagree for a while, then converge. In the story, you can spend the same money twice if you hit two branches inside the delay window — that danger is a *double spend*. *(Explained fully in "Importance" above.)*

**Reconcile** — Compare disagreeing copies and merge them into one agreed version.

**Split-brain** — After the network is cut in two, each half carries on as if it were in charge. When the halves rejoin, they hold conflicting histories. *(Explained in detail in "Scenario 1: Split-Brain in a 2-Node Database Primary-Secondary Setup" below.)*

**Partition** — Here: the snow storm cutting phone lines. *(Explained in "Prerequisites" above.)*

**Conflicting operations** — Two changes that cannot both be right, e.g. two different withdrawals that together exceed the balance.

**Consensus (Raft)** — Computers agree before confirming anything. *(Explained in "Learning Objectives" above.)*

**Majority / vote / "2 of 3"** — A *majority* is more than half. With 3 tellers, 2 form a majority. A change is only confirmed once a majority has recorded it. Two separate groups can never both be a majority, so two contradicting decisions can never both be confirmed.

**Replay the log** — A *log* is an ordered list of changes. When a cut-off branch reconnects, it reads the others' log from where it stopped and applies each change in order to catch up.

**Availability reduced, correctness preserved** — In the snow storm, branch A refuses to confirm deposits (less available) but nothing wrong is ever recorded (still correct).

</details>

Imagine three bank tellers at different branches of the same bank, each keeping a ledger of your account balance.

**Perfectly consistent (linearizable):** Every time any teller updates your balance, all three tellers instantly see the new balance before the next operation is allowed. If you deposit $100 at Branch A, and then immediately withdraw $100 at Branch B, Branch B will always see your deposit. This requires synchronization on every operation — it is as if all three tellers share one pencil that can only be used by one at a time.

**Eventually consistent:** Tellers can update their own ledgers independently. Changes propagate over time. If you deposit $100 at Branch A, Branch B might not see it for a few minutes. If you try to withdraw at Branch B immediately, it might succeed *and* Branch A's balance is also debited — you've spent the money twice. The ledgers will eventually reconcile, but during the window, they are inconsistent.

**Split-brain (partition without choosing):** A snow storm cuts phone lines between Branch A and Branches B&C. Branch A continues taking deposits. Branches B and C continue taking withdrawals. When the storm clears, both sides discover conflicting operations were applied. There is no single correct answer — the bank must decide which operations to keep and which to reverse. This is what happens without a consensus algorithm.

**Consensus (Raft):** Before any deposit is confirmed, at least 2 of the 3 tellers must write it in their ledger. If the snow storm cuts Branch A off from B and C, then Branch A can no longer confirm any deposits (it can't get 2 of 3 votes). Branches B and C form a majority and continue operating. When Branch A reconnects, it replays the log from Branches B and C. No split-brain. Availability is reduced (A lost) but correctness is preserved.

---

## Visual Explanation

### The Consistency Spectrum

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Spectrum** — A line from strongest guarantee (left) to weakest (right). The diagram is an ASCII drawing (made of plain typed characters) of that line. The arrows `◄───▶` just mean "from this end to that end".

**Strongest / weakest consistency** — Stronger promises mean readers see more predictable, more up-to-date data; they cost more speed and availability. Weaker promises are faster and more available, but readers may see old or out-of-order data.

**Linearizability ("single copy semantics", real-time ordering)** — Behaves as if there were one copy only. *Semantics* means "meaning/behaviour". *Real-time ordering*: if operation A finishes before B starts (by a stopwatch), everyone sees A before B. *(Explained fully in "Linearizability (Strict Consistency, External Consistency)" below.)*

**Serializability** — Groups of operations called *transactions* behave as if run one at a time, though in reality they overlap. It does not care about wall-clock time. *(Explained in "Serializability (ACID Transactions)" below.)*

**Transaction** — A bundle of reads and writes treated as one unit: all happen or none do. Example: move $100 between two accounts.

**Causal consistency** — If one event could have *caused* another (a comment depends on the post it replies to), everyone sees them in that order; unrelated events can show up in any order. *"Happens-before"* is the formal name for this cause-and-effect order.

**Eventual consistency** — Copies converge sometime later. *(Explained in "Importance" above.)*

**Example systems named in the diagram:**
- **etcd, ZK (ZooKeeper)** — Coordination stores that give the strictest promise. *(See "Learning Objectives".)*
- **CockroachDB (strict mode)** — A database that aims for very strong guarantees across many computers.
- **PostgreSQL, MySQL** — Two very popular traditional databases with transaction support.
- **DynamoDB** — Amazon's managed cloud database; in many setups it offers weaker consistency options.
- **Cosmos DB** — Microsoft's cloud database that offers a menu of consistency levels, including "session" and "causal"-like ones.
- **Cassandra (default)** — A database whose normal setting is the weak, fast end.

*Note:* The picture orders the models as one straight line, which is a useful simplification. Strictly, linearizability and serializability are different kinds of promise (single operations vs. transactions); a system that has both is called *strict serializable*. The book returns to this below.

</details>

```
Strongest                                                        Weakest
◄──────────────────────────────────────────────────────────────────────▶

Linearizability   Serializability   Causal Consistency   Eventual Consistency
      │                  │                  │                    │
      │         "Transactions          "Causally           "Converge
  "Single copy    execute as if        related ops           eventually,
   semantics"     sequential,          respect             no ordering
   Real-time      but not             happens-before         guarantee"
   ordering       real-time"          relationship"
      │                  │                  │                    │
   etcd, ZK        PostgreSQL           DynamoDB             Cassandra
   CockroachDB      MySQL              (certain configs)    (default)
   (strict mode)                       Cosmos DB
```

### CAP Theorem Venn Diagram — The Real Version

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Venn diagram / triangle** — A picture showing three options and which combinations can overlap. This one is drawn with typed characters as a triangle with C, A and P at its corners.

**C, A, P** — *Consistency* (everyone sees the latest data or an error), *Availability* (every request gets a non-error answer), *Partition tolerance* (the system keeps working even if the network splits). *(Defined precisely in "1. The CAP Theorem — Precisely" below.)*

**CP / AP / CA** — The two corners you can be: CP, AP — or the claim of CA (consistent and available but not coping with partitions). The diagram's "critical note" says CA is only possible when partitions cannot happen at all, which in practice means a single machine.

**Single node** — One computer by itself. With no network between parts, no partition can occur, so it can be both consistent and available — until that one computer itself dies.

**No distribution** — Everything lives in one place; nothing is spread over several computers.

**Fully synchronous distributed system** — A made-up ideal system where every message always arrives within a known, short time. Real networks are not like that.

**Example systems in the diagram:**
- **HBase** — A big-data database from the Hadoop family that favours consistency.
- **ZooKeeper, Consul** — Coordination tools that favour consistency; Consul (by HashiCorp) is used for service discovery (finding which computers run which service) and configuration.
- **PostgreSQL (single node)** — The popular database running on just one computer.
- **Cassandra, CouchDB, DynamoDB** — Databases that stay available during splits and accept possible stale reads.
- **DNS (Domain Name System)** — The internet's phone book that turns names like `example.com` into numeric addresses. Its answers are copied around the world and may be a bit out of date, which is fine for it, so it is AP.

**Real choice: CP vs AP** — Because networks do break, the actual decision is what to do during a partition: refuse requests (CP) or serve possibly old data (AP).

*Note:* Many experts consider "CA systems" a misleading category; it simply means "not distributed". The chapter says the same thing in its critical note.

</details>

```
               ┌─────────────────────────────────┐
               │  CAP Triangle                   │
               │                                 │
               │         Consistency             │
               │              /\                 │
               │             /  \                │
               │            /    \               │
               │           / CP   \              │
               │          / (HBase,\             │
               │         /  ZooKeep \            │
               │        /   Consul)  \           │
               │       /──────────────\          │
               │      /      CA        \         │
               │     /   (Single node   \        │
               │    /    PostgreSQL,      \       │
               │   /    no distribution)  \      │
               │  /──────────────────────  \     │
               │ /  AP (Cassandra, CouchDB, \    │
               │/    DynamoDB, DNS)          \   │
               └─────────────────────────────────┘
              Availability ─────────────── Partition Tolerance

CRITICAL NOTE: CA (Consistent + Available, no partition tolerance) only
applies to single-node or fully synchronous distributed systems.
In any real network, partitions WILL occur → CA is not a viable option.
Real choice: CP (refuse requests during partitions) vs AP (serve stale data).
```

---

## Core Concepts

### 1. The CAP Theorem — Precisely

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Distributed data store** — A system that stores data across several computers and lets programs read and write it. *(Distributed systems and replicas are explained in "Importance" above.)* Examples: Cassandra, etcd.

**Brewer, Gilbert & Lynch** — Eric Brewer stated the CAP idea in 2000 as a conjecture (an educated guess). Seth Gilbert and Nancy Lynch proved it mathematically in 2002, which is why it is now a *theorem*. The years in parentheses simply date those events.

**Guarantee** — A promise the system always keeps, no matter what.

**C — Consistency (in CAP)** — "Every read receives the most recent write, or an error." Imagine writing "x = 5"; any read after that must either return 5 or fail; it may never return the old value. The text warns that CAP's "consistency" means *linearizability* (the one-copy illusion), which is **not** the same as the "C" in ACID.
- **ACID** — The four classic promises of database transactions: Atomicity (all or nothing), Consistency (rules like "balance never negative" stay true), Isolation (simultaneous transactions don't trip over each other), Durability (once confirmed, never lost). The "C" there is about keeping data rules true, a different idea.

**A — Availability (in CAP)** — Every request that reaches a working computer gets a real answer (not an error). The answer might be out of date.

**P — Partition tolerance** — The system keeps running even when the network drops or delays messages between some computers. An "arbitrary number" means any amount, up to all of them.

**Network partition (precisely)** — Messages between some nodes are lost or delayed for an *unbounded* time (no upper limit you can rely on). *(Basics in "Prerequisites" above.)*

**Node crash vs partition** — If a node *crashes*, it stops, and eventually others can tell. In a partition, from my side I only see "no reply from them", and I cannot tell whether they died or the wire is cut — they might be alive and serving other people.
- *Analogy:* you call a friend and get no answer. Are they asleep, or did your phone lose signal?

**Real distributed system (partitions are not optional)** — Cables break, switches fail, software misbehaves. Since no network is perfect, you cannot choose "never have partitions". So the real choice is only between C and A when one occurs.

**Sacrifice** — Give up. During a partition you give up Consistency (AP) or Availability (CP).

**✗ marks (cross)** — The list of "what CAP does NOT say" uses ✗ to mean "this is a common misunderstanding".

**Choose once and forever** — CAP does not mean you pick a label for your system for life. A system can behave one way during a partition and another way normally.

**Convergence time** — How long copies take to agree again. "1 ms" and "24 hours" are very different for users, though both are called "AP".

**Single-machine systems** — On one computer there is no network between parts, so CAP does not apply.

**Blockquote (the `>` text)** — Just an indented highlight of the key question.

</details>

**Theorem (Brewer, 2000; Gilbert & Lynch formal proof, 2002):**

A distributed data store cannot simultaneously guarantee all three of:
- **C — Consistency:** Every read receives the most recent write or an error. (Note: CAP uses "consistency" to mean linearizability, not the C in ACID.)
- **A — Availability:** Every request receives a non-error response (but the response may not be the most recent data).
- **P — Partition Tolerance:** The system continues operating even when an arbitrary number of messages are dropped or delayed by the network.

**The key insight:** In any real distributed system, network partitions are not optional. Networks fail. You cannot choose "no P." The real choice is:

> **When a partition occurs, do you sacrifice Consistency (AP) or Availability (CP)?**

**What "partition" means precisely:** A network partition is an event where messages between some nodes are lost or arbitrarily delayed for an unbounded period. It is NOT the same as a node crash. A node crash is detectable (eventually). A partition is not — from the perspective of either side, it could be the other side that crashed.

**What CAP does NOT say:**
- ✗ It does not say you choose once and forever. A system can be CP under partitions and CA during normal operation.
- ✗ It does not provide guidance on *how much* to sacrifice. Eventual consistency with 1ms convergence and eventual consistency with 24-hour convergence are both "AP" — but wildly different in practice.
- ✗ It does not apply to single-machine systems. CAP is about distributed systems with network communication between nodes.

### 2. Why CAP Is Misapplied

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Misapplied** — Used wrongly. The common error: labelling a whole product "CP" or "AP" once and forgetting that many products let you choose per request.

**Binary choice** — A choice between exactly two options (here CP or AP), as opposed to a dial with many settings.

**Design time** — When engineers first plan a system, as opposed to "run time" (while it is operating).

**Tunable** — Adjustable. Many databases let you decide, request by request, how many copies must answer.

**Cassandra consistency levels** — Cassandra lets each read or write say how many replicas must respond:
- `ONE` — one replica is enough. Fastest, but may see or store stale data (AP-like).
- `QUORUM` — a majority of replicas must respond (more consistent, CP-like). *(A quorum is a majority; fully explained in "7. Quorums — The Mathematics of Distributed Agreement".)*
- `ALL` — every replica must respond. Strictest; fails if any one is down.
- *Durability* — how safely stored the data is. A write confirmed by more copies is less likely to be lost.

**DynamoDB strongly consistent vs eventually consistent reads** — DynamoDB (Amazon's cloud database) lets you ask per read: "give me the latest value" (strong, slower, may fail during problems) or "any recent value is fine" (eventual, faster).

**MongoDB write concern `w:1` vs `w:majority`** — MongoDB (a popular document database) uses a "write concern" setting: `w:1` means one node's confirmation is enough (fast, may lose data if that node dies); `w:majority` means most nodes must confirm (safer, slower).

**Per operation / per read / per write** — Decided individually for each action instead of globally.

**Failure scenario** — A specific imagined breakage, such as "the link between two data centres goes down". The text recommends asking what the system does in *that* case for *that* operation.

</details>

The most common misapplication: treating CAP as a binary choice that must be made at system design time, applied uniformly to all operations.

**Reality:** Most distributed systems are *tunable*:
- Cassandra: `ONE` consistency level (AP) vs `QUORUM` (CP) vs `ALL` (CP, maximum durability) — chosen per operation
- DynamoDB: Strongly consistent reads (CP) vs eventually consistent reads (AP) — chosen per read
- MongoDB: Write concern `w:1` (AP) vs `w:majority` (CP) — chosen per write

**The better question is not "is this system CP or AP?"** It is: **"For this specific operation, under this specific failure scenario, what is the system's behavior?"**

### 3. PACELC — A More Useful Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**PACELC (Abadi, 2012)** — A model by Daniel Abadi that extends CAP. Read it as an if/else sentence: **If** Partition (P) → choose Availability (A) or Consistency (C). **Else** (E) → choose Latency (L) or Consistency (C). It adds the observation that consistency costs speed even when nothing is broken.

**Latency** — Waiting time for an answer, e.g. 2 ms.

**Notation `PA/EL`, `PC/EC`** — Two-part labels. First half = behaviour during a partition (PA = pick availability, PC = pick consistency). Second half = behaviour otherwise (EL = pick low latency, EC = pick consistency). So `PA/EL` = fast and always-up but possibly stale; `PC/EC` = always-correct but slower and sometimes refuses.

**`n/a/EL`** — "Not applicable during partitions" because there is only one node, then "Else: low latency".

**The table's systems:**
- **DynamoDB, Cassandra** — Eventually consistent databases tuned for speed; tunable.
- **CockroachDB** — A database spreading data over many nodes with strong consistency.
- **PostgreSQL (single)** — One PostgreSQL computer, with no network inside it to split.
- **Spanner (Google)** — Google's globally distributed database. *External consistency* is its name for linearizability across the whole world (it uses very precise clocks).
- **etcd** — The Raft-based settings store. It refuses writes when it cannot reach a majority. *(Majority = quorum; explained in "7. Quorums — The Mathematics of Distributed Agreement".)*

**Linearizable reads / quorum / network round trip** — To be sure it holds the newest value, a node may have to ask a majority (the *quorum*) of nodes. Each such ask-and-answer is one *round trip* (a message there and back), costing time, e.g. 0.5–50 ms depending on distance.

**Serializable transactions** — Concurrent transactions that behave as though run one after another. *(See "Serializability (ACID Transactions)" below.)* To achieve that the database uses *locks* (a "reserved" sign on data other transactions must wait for) or *validation* (checking afterwards for conflicts and retrying). Both add *coordination overhead* — extra work purely to keep everyone in step.

**CP during partitions / EC in normal operation** — Systems that are careful during splits are usually also careful (and therefore slower) when healthy.

</details>

The PACELC model (Abadi, 2012) extends CAP:

> **If there is a Partition (P): choose Availability (A) vs Consistency (C). Else (E): when the system is running normally, choose Latency (L) vs Consistency (C).**

```
System              PA/EL?  PA/EC?  PC/EL?  PC/EC?
────────────────────────────────────────────────────
DynamoDB             PA/EL   (eventual consistency, low latency normal ops)
Cassandra            PA/EL   (tunable, but defaults to AP/low latency)
CockroachDB          PC/EC   (linearizable, accepts latency cost)
PostgreSQL (single)  n/a/EL  (single node, no partition; low latency)
Spanner (Google)     PC/EC   (external consistency = linearizability globally)
etcd                 PC/EC   (Raft consensus, refuses writes during quorum loss)
```

**Why PACELC matters:** Even when there's no partition, consistency costs latency. To provide linearizable reads, you may need to contact a quorum of nodes (adding an extra network round trip). To provide serializable transactions, you need locks or validation (adding coordination overhead). Systems that claim "we are CP" during partitions often pay an EC (higher latency) cost during normal operation.

### 4. Consistency Models — From Strong to Weak

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block is long because it introduces the vocabulary for six consistency models; later blocks recap it.

**Consistency model** — A precise promise about which results a reader may see when data is being changed by many people at once. The text says these have "precise mathematical definitions": each is written so that you can check, step by step, whether a system keeps the promise.

**Client** — A program (or user) that asks a system to do something. "Client 1" and "Client 2" are two separate users or programs.

**Operation** — One action on data: a read or a write. In the examples, `write(x, 1)` means "set the variable x to 1" and `read(x)` means "ask for the value of x". A *variable* is a named storage slot, like a labelled box holding a value.

**Atomic / atomically** — Happening as one indivisible step: nobody can observe it half-done.
- *Analogy:* flipping a light switch: it is on or off, never "half on".

**Order / global order** — A single list saying which operation came first, second, third. A system "appears" to follow one global order even if the real events overlapped.

**Real-time ordering** — Using a stopwatch as the judge: if operation A *finished* before B *started*, A must come first in the global order.

**ACK (acknowledgement)** — A reply meaning "I received and stored it". In the timeline, "completes (ACK received)" is when the writer is told it succeeded.

**Concurrent operations** — Operations whose time spans overlap (one starts before the other finishes). The system may order them either way, as long as it stays consistent afterwards.

**Timeline notation `T=5ms`** — "At time 5 milliseconds". A millisecond is a thousandth of a second. The timelines show what happens when.

**Linearizability** — All operations behave as if they happened one at a time at a single instant, in an order that respects real time. After a write completes, every later read must see it. In the first example the read begins (6 ms) after the write finishes (5 ms), so it **must** return 1. In the second, the read overlaps the write, so returning 0 *or* 1 is allowed — but once any reader has seen 1, nobody may later see 0 again ("no going back").
- Also called **strict consistency** or **external consistency**.
- *Etcd (Raft), ZooKeeper (ZAB), Spanner, CockroachDB* — systems offering it. ZAB is ZooKeeper's agreement protocol.
- **The cost** — each read may need to ask a *quorum* (a majority) of nodes whether its value is the newest. During a partition, writes (and maybe reads) are refused: CP behaviour.

**Sequential consistency** — Weaker. Every observer sees the same single order of operations, and each client's own operations keep their own order (client 1's `x=1` comes before its `y=2`), but the order need not match real time. In the example, "Order A" and "Order B" are two valid *interleavings* (ways of weaving two sequences together like shuffling two decks); both are fine as long as everyone sees the same one.

**Serializability** — Applies to *transactions* (bundles of operations). The result is the same as running the transactions in some one-after-another order, ignoring real time. It forbids half-way interleavings.
- *The SQL in the example:* `BEGIN` starts a transaction, `UPDATE balance WHERE user=42` changes a stored amount for user 42, `COMMIT` makes it official. (SQL is the language used to talk to databases like PostgreSQL.) `T1` and `T2` are two such transactions.
- *"The 'C' in ACID"* — the chapter calls serializability this; strictly, serializability belongs to ACID's **I** (Isolation). See the *Note* below.

**Serializability ≠ Linearizability** — The symbol `≠` means "is not equal to". Serializability = multi-operation transactions appear sequential. Linearizability = single operations obey real time. A serializable system might show an old (but internally consistent) snapshot.

**Strict serializability** — Both promises at once. *SSI (Serializable Snapshot Isolation)* is PostgreSQL's technique: each transaction works on a frozen snapshot of the data, and the database aborts any transaction that would break the sequential illusion.

**Causal consistency** — Respects *happens-before*: if A could have influenced B (B read what A wrote), everyone sees A before B. Unrelated events may appear in any order. In the example, a comment must never appear before the blog post it comments on, but an unrelated photo upload may appear before or after.
- **Lamport clocks** — A way (invented by Leslie Lamport) to number events with counters, instead of real clock time, so that cause always has a smaller number than effect. The text refers to Chapter 2 for this.
- **Vector clocks / version vectors** — Lists of counters, one per node, that let a system tell whether two versions are in a cause-and-effect order or happened independently (conflict).
- *Systems:* **DynamoDB**, **MongoDB** (causally consistent sessions), **COPS** (an academic research system), **Cosmos DB** (Microsoft cloud database offering "session consistency").

**Read-your-own-writes (RYOW), monotonic reads, session consistency** — A practical promise for people-facing apps: after *you* change something, you always see your own change. *Monotonic reads*: you never see data go backwards in time. *Session*: this holds for one user's visit.
- *Example:* you post a tweet, refresh, hit an out-of-date replica, and your tweet vanishes — confusing. RYOW prevents this.
- **Lagging replica** — a copy that is a little behind the primary.
- **LSN (Log Sequence Number)** — The position number of an entry in the database's write-ahead log. The method: after a write, the system tells the client its LSN; the client sends it back on reads; the system routes the read to a replica that has caught up to that position. A *header* is an extra labelled field attached to a request. *Routing* means choosing which computer handles the request.
- **WAL** — Write-ahead log, the database's diary of changes. *(Explained in "Prerequisites" above.)*

**Eventual consistency** — If writes stop, all copies will eventually become identical. It does *not* say when, to which value, in what order readers see things, or that you see your own writes. *Converge* = become equal.
- *Cassandra example:* write x=1 to node A, read from node B and still see 0; 500 ms later B shows 1.
- **Anti-entropy** — background comparison of copies to fix differences. *Entropy* means disorder.
- **Read-repair** — when a read finds copies that disagree, the system fixes the stale one.
- **Hinted handoff** — if a node is down, another node writes a note ("hint") of the missed change and delivers it when the node comes back.

**Conflict resolution** — When two nodes independently change the same value, you must decide which wins:
- **Last-Writer-Wins (LWW)** — the change with the newer timestamp wins. Simple, but the loser is silently thrown away (data loss).
- **Multi-value (siblings)** — keep both versions and hand both to the application to merge; *Amazon's Dynamo* (the original 2007 design paper) did this.
- **CRDT (Conflict-free Replicated Data Type)** — data structures built so that merging in any order always gives the same result, e.g. a counter where each node tracks its own increments, or a set where items are only added.
- **Vector clocks** — track cause and effect to detect true conflicts precisely.

*Note:* (1) Serializability is the strongest **isolation** level, not ACID's "C". (2) The chapter says PostgreSQL's SERIALIZABLE gives strict serializability here but, later in "Common Senior Engineer Mistakes", says it is not linearizable; the later statement is the accurate one. (3) DynamoDB (the managed service) does not expose vector clocks; they come from the older Dynamo paper design.

</details>

These are not fuzzy marketing terms. They have precise mathematical definitions.

#### Linearizability (Strict Consistency, External Consistency)

**Definition:** All operations appear to execute atomically, in some order that respects real-time ordering. If operation A completes before operation B begins, A appears before B in the global order.

```
Timeline:
  T=0ms: Client 1: write(x, 1) starts
  T=5ms: Client 1: write(x, 1) completes (ACK received)
  T=6ms: Client 2: read(x) starts

  Linearizability guarantees: Client 2 MUST read x=1.
  The write completed before the read began → real-time ordering preserved.

Non-linearizable (violates):
  Client 2 reads x=0 (old value) → NOT linearizable
  
Even more subtle:
  T=0ms: Client 1: write(x, 1) starts
  T=3ms: Client 2: read(x) starts   ← OVERLAPPING with write
  T=5ms: Client 1: write completes
  T=7ms: Client 2: read returns x=0

  This is linearizable! The read started before write completed (concurrent).
  The system can choose any order for concurrent operations.
  But: if read(x) returns x=1 for a concurrent operation,
  all subsequent operations must see x=1 (no "going back").
```

**Systems providing linearizability:** etcd (Raft), ZooKeeper (ZAB protocol), Google Spanner, CockroachDB (strict serializable), single-node databases.

**The cost:** Every read may require contacting a quorum of nodes to verify it has the latest value. Under network partition, writes (and potentially reads) are rejected. This is CP in CAP terms.

#### Sequential Consistency

Weaker than linearizability. All operations appear in the same order to all observers — but that order doesn't have to respect real-time.

```
Client 1: write(x, 1) then write(y, 2)
Client 2: write(x, 3) then write(y, 4)

Sequential consistency allows ALL observers to see:
  Order A: x=1, x=3, y=2, y=4  (both clients' internal orders preserved)
  Order B: x=3, x=1, y=4, y=2  (different interleaving, but consistent)

It does NOT require that if write(x,1) completed before write(x,3) started,
then x=1 appears before x=3. That's linearizability.
```

#### Serializability (ACID Transactions)

The "C" in ACID. Applies to *transactions*, not individual operations.

**Definition:** The effect of executing transactions concurrently is equivalent to executing them in some sequential order. The sequential order doesn't have to respect real-time.

```
T1: BEGIN; read(accounts where user=42); UPDATE balance WHERE user=42; COMMIT;
T2: BEGIN; read(accounts where user=42); UPDATE balance WHERE user=42; COMMIT;

Serializability: T1 and T2 execute as if they ran one after the other.
No partial interleaving of operations from T1 and T2.

Allows: T1 fully before T2, OR T2 fully before T1.
Does NOT allow: T1 reads, T2 reads (seeing T1's partial state), T1 writes, T2 writes (conflict).
```

**Serializability ≠ Linearizability:**
- Serializability applies to multi-operation transactions; linearizability applies to single operations.
- A serializable system might allow a transaction to read stale data if the stale read is "consistent" within a valid serial order.
- **Strict serializability = Serializability + Linearizability.** PostgreSQL's SERIALIZABLE isolation achieves this (via SSI — Serializable Snapshot Isolation).

#### Causal Consistency

Preserves the "happens-before" relationship (from Chapter 2: Lamport clocks). If event A causally precedes event B (A caused B, e.g., A wrote a value that B read), then all processes observe A before B.

Events that are causally independent may be observed in any order.

```
Client 1: post("Alice published a blog post")  → event A
Client 2: reads event A, then post("Comment on Alice's post")  → event B
           (B causally depends on A)

Causal consistency guarantees:
  All clients see A before B (because B depends on A)

Client 3: post("Bob uploaded a photo")  → event C (independent of A and B)
  A client might see: A, C, B (allowed — C is causally independent)
  Or: C, A, B (allowed)
  But NOT: B, A (not allowed — B depends on A)
```

**Systems:** DynamoDB (with vector clocks/version vectors), MongoDB (causal consistency sessions), COPS (academic), Cosmos DB (session consistency).

#### Read-Your-Own-Writes (Monotonic Read, Session Consistency)

Practical consistency model for user-facing applications. A user always sees the effects of their own writes, even from a replica that may lag.

```
User posts a tweet (write goes to primary):
  Without RYOW: User refreshes, hits a lagging replica → tweet not visible → confusing
  With RYOW: System ensures user reads from primary (or a replica at or ahead of their write LSN)

Implementation:
  After write, return the WAL position (LSN) to the client.
  On subsequent reads, client includes LSN in request header.
  System routes to a replica that has caught up to that LSN.
```

#### Eventual Consistency

The weakest model with a useful guarantee.

**Definition:** If no new updates are made, all replicas will eventually converge to the same value.

**What it does NOT guarantee:**
- When they will converge (could be milliseconds, could be hours)
- What value they will converge to (Last-Writer-Wins? application merge logic?)
- Any ordering of operations observed by different clients
- That a reader will see their own writes

```
Cassandra with consistency level ONE:
  Write to node A: x=1
  Immediately read from node B: x=0 (hasn't received update yet)
  Read again from node B 500ms later: x=1 (eventually consistent)

  No guarantee that x=1 will be seen before x=0.
  No guarantee when "eventually" is.
  
  But: the system will NOT run forever with x=1 on A and x=0 on B.
  Eventually (via anti-entropy, read-repair, hinted handoff): they converge.
```

**Conflict resolution in eventual consistency:**
When two nodes independently update the same value, there's a conflict. Resolution strategies:
- **Last-Writer-Wins (LWW):** Higher timestamp wins. Simple but can lose data (the "lower-timestamp" write is silently discarded).
- **Multi-value (siblings):** Store all conflicting versions; return them all to the client. Client (or application) resolves the conflict. Amazon's Dynamo does this.
- **CRDTs (Conflict-free Replicated Data Types):** Data structures designed to merge automatically without conflicts (e.g., counters, sets with add-only semantics).
- **Vector clocks:** Track causality to detect conflicts precisely; merge or escalate to the application.

### 5. The Consensus Problem

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Consensus** — Several computers must agree on one single value (for example "who is the leader?" or "is this transaction committed?"), even though some may crash and messages may get lost.
- *Analogy:* a group of friends in different cities trying to pick one restaurant using only text messages, while some phones may be off.

**N nodes** — "N" stands for "some number of". Here it means a group of N computers, each starting with its own proposed value.

**Non-faulty node** — A node that is working correctly (has not crashed). "Faulty" = broken.

**The three requirements:**
- **Agreement** — Every working node ends up deciding the same value.
- **Validity** — The decided value was actually proposed by someone. The group may not invent an answer from thin air.
- **Termination** — Every working node eventually reaches a decision; the process does not go on forever.

**Synchronous vs asynchronous system** — *Synchronous*: messages always arrive within a known time limit. *Asynchronous*: no time limit at all; a message might take a second or a year. A slow computer then looks exactly like a dead one.

**FLP Impossibility Theorem (Fischer, Lynch, Paterson, 1985)** — A famous proof that in a fully asynchronous system no recipe can *guarantee* consensus if even a single node might crash. The reason: you can never tell "dead" from "very slow".

**Timeout** — "If no reply within X ms, assume trouble." Using timeouts means assuming messages *eventually* arrive in reasonable time.

**Partially synchronous system** — A realistic middle ground: the network is usually well-behaved but sometimes slow. Raft and Paxos are built for this world. They stay *safe* always (never decide wrongly), and make *progress* when the network behaves for long enough.

**Why we aren't stuck** — Real systems use timeouts, so FLP's worst-case does not stop them.

**What requires consensus:**
- **Leader election** — choosing which computer is the boss (e.g. the primary database).
- **Distributed locks** — deciding who currently owns an exclusive "do not disturb" sign.
- **Atomic commit of distributed transactions** — everyone agrees all-or-nothing whether to finalize a change.
- **Configuration management / cluster membership** — agreeing on the current settings and which computers are members.
- **Sequence number generation** — handing out the next unique number (such as an order ID) without duplicates.

</details>

**Definition:** N nodes, each starting with a value. They must agree on one value such that:
1. **Agreement:** All non-faulty nodes decide on the same value.
2. **Validity:** The decided value must have been proposed by some node.
3. **Termination:** All non-faulty nodes eventually decide.

**FLP Impossibility Theorem (Fischer, Lynch, Paterson, 1985):**
> In a fully asynchronous system (no bounds on message delay), it is impossible to achieve distributed consensus even if only one node can fail.

**Why this matters and why we aren't stuck:** Real systems are not "fully asynchronous." They use timeouts — a practical bound on how long to wait for a message. By assuming "messages eventually arrive" rather than "messages may take forever," we break the FLP impossibility. Raft and Paxos work in *partially synchronous* systems (timeouts exist) — which is the real world.

**What requires consensus in distributed systems:**
- Leader election (who is the primary database node?)
- Distributed locks (who owns the lock right now?)
- Atomic commit of distributed transactions
- Configuration management (what is the current cluster membership?)
- Sequence number generation (what is the next global ID?)

### 6. Raft — Consensus by Understanding

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block is long because Raft has many moving parts; the later blocks recap it.

**Raft** — A consensus recipe (*algorithm*) designed so humans can understand it. Used by etcd, CockroachDB, TiKV (a distributed key-value database), and newer Kafka versions (*KRaft*). *(Systems explained in "Learning Objectives" above.)* It splits the job into three: leader election, log replication, safety.

**Roles: follower, candidate, leader** — Each node is always in one of three roles. *Followers* passively accept orders. A *candidate* is a follower asking for votes to become boss. The *leader* is the one boss who receives client requests and tells the others what to do.
- *Analogy:* a classroom where everyone follows the teacher; if the teacher leaves, someone stands for election.

**Log** — An ordered list of commands. Each *entry* has an *index* (its position number: 1, 2, 3…) and a *term* (explained next). Replaying the same commands in the same order on every node gives every node the same data.

**Term** — Raft divides time into numbered periods called terms (1, 2, 3, …) that only ever increase ("monotonically increasing integer": a whole number that never goes down). Each term begins with an election. At most one leader exists per term. Terms work like a version stamp: a node that sees a bigger term knows its information is outdated.

**Election timeout** — A stopwatch each follower keeps. If it hears nothing from a leader for that long (here randomly chosen between 150 and 300 ms; *ms* = millisecond = 1/1000 s), it assumes the leader is gone and stands for election.

**Heartbeat** — A tiny regular "I'm still alive and in charge" message from the leader. Receiving one resets the follower's stopwatch.

**RPC (Remote Procedure Call)** — A request that one computer sends to another to run a named operation, as if calling a function across the network. `RequestVote` and `AppendEntries` are Raft's two RPCs.

**`RequestVote` and its fields** — A candidate's "vote for me" message. Fields: `term` (the new term number), `candidateId` (who is asking), `lastLogIndex` (position of the candidate's last log entry) and `lastLogTerm` (the term of that last entry). Curly braces `{ }` with `name: value` lines is just a way to list the fields of a message.

**Voting rules** — A follower grants its vote only if: (1) the candidate's term is at least as high as its own, (2) it hasn't already voted this term (one vote per term), (3) the candidate's log is *at least as up-to-date* as its own — so a node missing agreed entries can never win.

**Majority `⌊N/2⌋ + 1`** — The symbols `⌊ ⌋` mean "round down to a whole number". For N=3: 3/2=1.5, rounded down 1, plus 1 = 2. For N=5: 2+1 = 3. So a majority is the smallest number that is more than half. Winning needs a majority of votes.

**Split vote** — If several candidates appear at once, no one gets a majority. Everyone waits (a random time) and tries again in a new term.

**Why randomized timeouts?** If all followers used the same timeout they would all become candidates together and vote for themselves; no one wins. Random timeouts mean one usually moves first and collects votes.

**Up-to-date check** — A log is *more up-to-date* if its last entry has a higher term, or the same term and a longer log. This ensures a new leader already holds every agreed entry: the **safety guarantee**.

**Log replication** — The leader appends a client's command to its own log, then sends it to followers with `AppendEntries`. Fields: `leaderId`, `prevLogIndex`/`prevLogTerm` (position and term of the entry just before the new one — the follower checks it has the same, otherwise it refuses), `entries` (new items), `leaderCommit` (highest index the leader knows is committed). An `AppendEntries` with no entries doubles as a heartbeat.
- **`SET x = 42`** — an example command: set the variable `x` to 42.
- **Committed vs uncommitted** — An entry is *committed* once a majority of nodes have it in their logs: it is now permanent and will never be erased. Before that it is *uncommitted* and may be thrown away.
- **State machine** — The actual data store at each node, which changes only by applying committed commands in order (`SET x=42` makes x equal 42). `commitIndex` = the highest log index known to be committed. The leader replies "success" to the client only after committing.
- **Majority acknowledgements** — In the 3-node example: leader B and node A confirm (2 of 3), C is cut off. 2 of 3 is a majority, so the entry commits even though C is unreachable.

**Log Matching Property / invariant** — An *invariant* is a rule that always stays true. This one: if two logs have an entry with the same index and term, they hold the same command, and all entries before it are identical. The `prevLogIndex` check makes it hold.

**Safety guarantee** — "A committed entry is never lost." Why: a committed entry sits on a majority; any new leader needs votes from a majority; any two majorities share at least one node (**quorum intersection**); that node has the entry, and the up-to-date check means it will outrank nodes lacking it.
- *Example (5 nodes A–E):* entry on A, B, C; new leader chosen by C, D, E; C is in both groups, so the new leader has it.

**Paxos** — An older consensus algorithm (Leslie Lamport, 1989). Correct but notoriously hard to implement. **Multi-Paxos** repeats it for each entry in a log.
- *Roles:* a *proposer* suggests a value; *acceptors* vote on it; *learners* find out the result.
- **Phase 1 (Prepare/Promise):** the proposer sends `Prepare(n)` where `n` is a proposal number. Acceptors promise to ignore any lower numbers and report what they already accepted.
- **Phase 2 (Accept):** the proposer sends `Accept(n, v)` with value `v`. Acceptors accept unless they promised a higher number.
- **Phase 3 (Learn):** once a majority accepted, the value is *chosen* and learners are told.
- **Chubby** — Google's internal lock service built on Paxos. **ZAB** — ZooKeeper's agreement protocol (see "ZooKeeper and ZAB (Zookeeper Atomic Broadcast)" below).

**The comparison table** — Compares Raft and Paxos: explicit leader per term vs implicit; understandability; real implementations; performance similar.

*Note:* Two details in the chapter are simplified. (1) The "Raft vs Paxos" table calls ZooKeeper's ZAB a "Paxos variant"; ZAB is a related but distinct protocol (the Deep Dive says "not Raft or Paxos, though similar"). (2) Raft only treats an old-term entry as committed once a new-term entry on top of it is replicated to a majority; the text omits this subtlety.

</details>

Raft was designed to be understandable. It is the consensus algorithm used by etcd, CockroachDB, TiKV, and newer Kafka versions (KRaft).

Raft decomposes consensus into three sub-problems:
1. **Leader Election:** Select exactly one leader at a time.
2. **Log Replication:** Leader accepts client requests, replicates them to followers.
3. **Safety:** Ensure that if a log entry is committed, it will be present in all future leaders' logs.

#### Raft Term and Leader Election

**Terms:** Raft divides time into terms, each identified by a monotonically increasing integer. Each term begins with an election.

```
Timeline of terms:
  Term 1: Leader = Node A (elected, serves requests)
  Term 2: Node A crashes → election → Leader = Node B
  Term 3: Network partition → inconclusive election → no leader elected
  Term 4: Partition heals → election → Leader = Node C
```

**Election process:**

```
Initial state: All nodes are FOLLOWERS.
                                          
Follower timeouts (election_timeout, randomized 150-300ms):
  If no heartbeat from leader received within timeout:
  → Convert to CANDIDATE
  → Increment current_term
  → Vote for self
  → Send RequestVote RPCs to all other nodes:
      RequestVote {
        term: 4,
        candidateId: "Node B",
        lastLogIndex: 100,
        lastLogTerm: 3
      }

Follower receives RequestVote:
  Grant vote IF:
    1. candidate's term >= my current term
    2. I haven't voted for anyone else this term
    3. candidate's log is AT LEAST as up-to-date as mine
       (prevents election of a node missing committed entries)

CANDIDATE wins if it receives votes from a majority (⌊N/2⌋ + 1 of N nodes):
  3-node cluster: needs 2 votes (majority)
  5-node cluster: needs 3 votes
  
CANDIDATE → LEADER:
  Immediately sends heartbeat AppendEntries RPCs to all followers
  (empty AppendEntries = heartbeat, resets election timeout)

If no majority achieved (split vote):
  Wait for election_timeout (randomized!) → try again in new term
  Randomization prevents repeated split votes
```

**Why randomized timeouts?** If all nodes have the same election timeout, they all become candidates simultaneously → all vote for themselves → nobody wins. With randomized timeouts (150-300ms), one node becomes a candidate slightly before others and wins the election before the others time out.

**Log up-to-date check:** A candidate's log must be at least as up-to-date as the voter's log. "More up-to-date" = higher last log term, or equal term and at least as long. This ensures only nodes with all committed entries can be elected — **the safety guarantee.**

#### Raft Log Replication

```
Client sends write request to leader:
  "SET x = 42"

Leader:
  1. Appends entry to its local log:
     Log index 101: {term: 4, command: "SET x = 42"}
     (Entry is UNCOMMITTED — not yet durable)

  2. Sends AppendEntries RPC to all followers concurrently:
     AppendEntries {
       term: 4,
       leaderId: "Node B",
       prevLogIndex: 100,
       prevLogTerm: 4,    ← follower uses this to verify log consistency
       entries: [{term:4, cmd:"SET x=42"}],
       leaderCommit: 100  ← highest committed index leader knows of
     }

  3. Waits for majority to acknowledge (writes to their logs):
     Node A: acknowledged ✓
     Node B: (self) ✓
     Node C: no response (partitioned)
     → 2 of 3 = majority → COMMIT

  4. Leader commits the entry (advances commitIndex to 101)
     Leader applies "SET x=42" to state machine
     Leader returns success to client

  5. Next AppendEntries (heartbeat or new entry) tells followers
     that index 101 is now committed → followers apply it too

The entry is COMMITTED once a majority of nodes have it in their log.
A committed entry will NEVER be overwritten, even if the leader changes.
```

**Log consistency invariant (Raft's Log Matching Property):**
If two log entries have the same index and term, they contain the same command. The `prevLogIndex` and `prevLogTerm` in AppendEntries enforce this: a follower rejects the entry if its log doesn't match the leader's expectation at `prevLogIndex`. This cascading check ensures all committed entries are consistent across nodes.

#### Raft Safety Guarantee

**A committed entry is never lost.** This follows from:
1. A leader only commits an entry when a majority has written it to their logs.
2. A new leader is only elected if it has won a majority of votes.
3. A follower only votes for a candidate with at least as up-to-date a log.
4. Therefore: any majority that could elect a new leader MUST include at least one node that has every committed entry.

This is the quorum intersection property: any two majorities of N nodes share at least one node. That shared node has all committed entries → the new leader will have all committed entries.

```
5-node cluster example:
  Nodes: A, B, C, D, E
  Entry X committed by majority: A, B, C (3 of 5)
  New leader elected by majority: C, D, E (3 of 5)
  Intersection: C (has entry X)
  → New leader will have entry X (C's log is as up-to-date as any voter's)
```

#### Raft vs Paxos

**Paxos** (Lamport, 1989) was the first practical consensus algorithm. It is provably correct but famously difficult to understand and implement correctly. Multi-Paxos (for log replication) requires many optimizations to be practical.

| Aspect | Raft | Paxos |
|--------|------|-------|
| Leader election | Explicit leader per term | Implicit (any node can propose) |
| Log replication | Leader-only writes | Any node can initiate with prepare/promise/accept phases |
| Understandability | Designed for clarity | Notoriously difficult to understand |
| Real implementations | etcd, CockroachDB, TiKV | Chubby (Google), Apache ZooKeeper (ZAB, Paxos variant) |
| Safety proof | Explicit in the paper | Implicit, proven separately |
| Performance | Similar | Similar, but more complex to optimize |

**Multi-Paxos phases (simplified):**
```
Phase 1 (Prepare):
  Proposer sends Prepare(n) to acceptors (n = proposal number)
  Acceptors promise not to accept proposals numbered < n
  Acceptors return any value they previously accepted

Phase 2 (Accept):
  If proposer receives majority promises:
    Proposer sends Accept(n, v) to acceptors
    (v = value from highest-numbered previous accepted proposal, or proposer's own value)
  Acceptors accept if no promise for higher n was made

Phase 3 (Learn):
  If majority accepts: value v is chosen
  Proposer sends Learn to all learners

Multi-Paxos: Phase 1 done once per leader; Phase 2 runs for each log entry.
This is similar to Raft's leader election (Phase 1) + log replication (Phase 2).
```

### 7. Quorums — The Mathematics of Distributed Agreement

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Quorum** — The minimum number of computers whose agreement makes a decision valid. Usually a *majority* (more than half). Same idea as a meeting needing a minimum number of people present to vote.

**Cluster of N nodes** — A group of N computers, with N standing for the group size.

**`Q = ⌊N/2⌋ + 1`** — The majority formula. `⌊ ⌋` means "round down". N=3 → Q=2; N=5 → Q=3; N=7 → Q=4. *(Same formula explained in "6. Raft — Consensus by Understanding" above.)*

**Fault tolerance (`tolerance = ⌊(N-1)/2⌋`)** — How many nodes can die while the cluster still works. N=5: (5-1)/2 = 2, so 2 can fail and 3 still form a majority.

**Intersection property** — Any two majorities of the same group share at least one member. (With 5 nodes, two groups of 3 must overlap, since 3+3=6 > 5.) That shared node carries information from one decision to the next, which is why this makes consensus possible.

**Read quorum R, write quorum W** — For databases that keep N copies of each item: a write is *successful* once W copies confirm it; a read asks R copies and takes the newest value. If **W + R > N**, the sets of nodes written and read must overlap, so a read always meets at least one up-to-date copy. Example: N=5, W=3, R=3: 6 > 5 ✓.
- `W=1, R=5` — fastest writes, slow reads. `W=5, R=1` — slow writes, fastest reads. `W=3, R=3` — balanced (*QUORUM*). `W=1, R=1` — fast but no guarantee (*ONE*, eventual consistency).
- *Analogy:* if 3 of 5 librarians record every new rule and you always ask 3 librarians, at least one of them knows the newest rule.

**Cassandra QUORUM / ONE** — Cassandra's per-request settings for how many replicas must answer. *(See "2. Why CAP Is Misapplied" above.)*

**Strong consistency** — Readers always see the most recent write.

**Dynamo-style / sloppy quorum** — Used by Cassandra and DynamoDB, inspired by Amazon's Dynamo. A *strict* quorum requires specific designated replicas. A *sloppy* quorum, when a designated node is down, accepts the write at *another* node temporarily, which keeps the system available but breaks the overlap guarantee.
- **Hinted handoff** — the stand-in node keeps a note ("hint") and passes the write to the real owner when it comes back.
- This is AP: it favours availability over consistency.

</details>

A **quorum** is a subset of nodes sufficient to make decisions. For a cluster of N nodes:

```
Majority quorum: Q = ⌊N/2⌋ + 1

N=3: Q=2  (tolerates 1 failure)
N=5: Q=3  (tolerates 2 failures)
N=7: Q=4  (tolerates 3 failures)

Formula: tolerance = ⌊(N-1)/2⌋

Why majority? Two majorities always intersect (share at least one node).
This is the intersection property that makes consensus possible.
```

**Write quorum + Read quorum = Consistency:**

```
In a 5-node cluster:
  Write quorum (W) = 3: Write succeeds when 3 nodes confirm
  Read quorum (R) = 3: Read contacts 3 nodes and takes latest value

  W + R = 6 > N = 5 → W and R always overlap by at least 1 node
  That overlapping node has the latest write → reads always see latest write

  This is Cassandra's QUORUM consistency level.

If W=1, R=5: Fastest writes, slow reads
If W=5, R=1: Slow writes (must wait for all), fastest reads
If W=3, R=3: Balanced (QUORUM)
If W=1, R=1: Fast but not consistent (eventual consistency: ONE)

Condition for strong consistency: W + R > N
```

**Dynamo-style quorums (sloppy quorum):** Cassandra and DynamoDB don't use strict quorums. If a primary node is down, they use "sloppy quorum" — they write to the next available node and use "hinted handoff" to deliver the write when the primary recovers. This is AP behavior: availability at the cost of consistency.

### 8. Distributed Transactions and Two-Phase Commit

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block is long because it covers three related protocols.

**Transaction** — A bundle of reads and writes that must succeed or fail as one unit. Example: move $100 from account 1 to account 2.

**Distributed transaction** — A transaction whose changes touch data on several nodes (e.g. debit on node A, credit on node B).

**Atomicity / atomic** — "All or nothing": it is never left half done. Without it, money could leave A but never arrive at B.

**Coordinator and participants** — In two-phase commit, a *coordinator* (the organizer) runs the vote; *participants* (here A and B) hold the data. The tree drawing with `├──` and `└──` just shows who reports to whom.

**Two-Phase Commit (2PC)** — The classic recipe for an all-or-nothing change across several nodes.
- **Phase 1 — Prepare:** the coordinator asks each participant "can you commit?". Each *acquires locks* (reserves the affected data so no one else changes it), writes the change to its WAL (diary) and replies YES, promising it can commit later. Any NO (or silence) means abort.
- **Phase 2 — Commit:** if all said YES, the coordinator orders COMMIT; participants finalize the change, write COMMIT in their WAL, and *release locks*. If anyone said NO, the coordinator orders ABORT and everyone undoes the change.
- *Analogy:* a wedding officiant asks both partners "do you?"; only if both say yes does the officiant say "I now pronounce you…".

**Lock** — A reservation sign on data: while held, others must wait. *Release* = remove it.

**WAL (Write-Ahead Log)** — The database's crash-safe diary. *(Explained in "Prerequisites" above.)*

**Blocking protocol** — One that can freeze waiting for something that may never come. In 2PC, if the coordinator crashes after participants said YES, they cannot decide alone (they might choose differently and break atomicity), so they hold their locks and wait; other transactions needing that data are blocked too.

**Failure modes table** — Lists what goes wrong: participant crash after PREPARE, coordinator crash between phases, network partition during Phase 2. In each, locks may be held for a long time.

**Coordinator HA (High Availability)** — Making the coordinator itself fault-tolerant so one crash doesn't stop the system, for instance by electing a replacement with Raft.

**Three-Phase Commit (3PC)** — A 2PC variant with an extra *pre-commit* step so participants can finish on their own if the coordinator dies. It still fails under network partitions, so it is rarely used.

**Saga pattern** — Instead of one big locked transaction, break the job into a series of small local transactions (each inside one service). If a later step fails, run *compensating transactions* that undo earlier steps in a business sense.
- *Example:* an order saga: reserve inventory → charge payment → schedule delivery. If payment fails, run "release the inventory reservation".
- **Service** — an independent program with one job (inventory-service, payment-service). **Local TX** = a transaction inside one service.
- **Semantic undo vs physical undo** — You cannot rewind the database, so you perform a new action with the opposite business meaning (a refund).
- **Eventually consistent (not ACID)** — in between steps, the system is temporarily inconsistent. No blocking, but the programmer must write compensation logic.

</details>

When a transaction spans multiple nodes (e.g., debit account on Node A, credit account on Node B), you need **atomicity** across nodes.

#### Two-Phase Commit (2PC)

The classic protocol for distributed transactions:

```
Coordinator (e.g., application server or distributed DB coordinator)
  │
  ├── Participant A (Bank account debit)
  └── Participant B (Bank account credit)

Phase 1 — Prepare:
  Coordinator → A: PREPARE (can you commit the debit?)
  Coordinator → B: PREPARE (can you commit the credit?)
  
  A: acquire locks, write WAL record for the debit, respond YES (prepared)
  B: acquire locks, write WAL record for the credit, respond YES (prepared)
  
Phase 2 — Commit:
  (Both said YES)
  Coordinator → A: COMMIT
  Coordinator → B: COMMIT
  
  A: write COMMIT to WAL, release locks
  B: write COMMIT to WAL, release locks
  Coordinator: write COMMIT to its own log

If either says NO (or doesn't respond) in Phase 1:
  Coordinator → A: ABORT
  Coordinator → B: ABORT
```

**2PC Failure Modes:**

| Failure | When | Effect |
|---------|------|--------|
| Participant crashes after PREPARE | Phase 2 | On recovery, participant checks coordinator — it has a lock held indefinitely until coordinator responds |
| Coordinator crashes after PREPARE but before COMMIT | Between phases | All participants are stuck holding locks, waiting for coordinator. **Blocking protocol.** |
| Network partition between coordinator and participant | Phase 2 | Participant can't receive COMMIT → lock held forever → other transactions blocked |

**2PC is a blocking protocol:** If the coordinator crashes after Phase 1, participants must wait until the coordinator recovers — they cannot decide independently (they might decide differently and violate atomicity). This is why 2PC is rarely used without some form of coordinator HA (leader election using Raft to elect a new coordinator).

#### Three-Phase Commit (3PC)

Adds a `pre-commit` phase to avoid the blocking issue. Rarely used in practice because it doesn't solve the problem under network partitions, just under node failures.

#### Saga Pattern (Alternative to 2PC)

Break a distributed transaction into a sequence of local transactions with compensating transactions for rollback:

```
Order Saga:
  Step 1: Reserve inventory  (local TX on inventory-service)
  Step 2: Process payment    (local TX on payment-service)
  Step 3: Schedule delivery  (local TX on delivery-service)

If Step 2 fails:
  Compensate Step 1: Release inventory reservation (local TX)
  Return failure to user

Sagas are eventually consistent, not ACID-consistent.
They tolerate partial failures gracefully (no blocking).
Business logic must handle compensation (semantic undo, not physical undo).
```

---

## Step-by-Step Execution

### Raft Leader Failover — What Actually Happens

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failover** — Automatically handing the boss role to another computer when the current boss fails.

**Leader / follower / candidate** — The three Raft roles: the boss, the obedient copies, and a follower campaigning to become boss. *(Explained fully in "6. Raft — Consensus by Understanding" above.)*

**Log entries 1–100 committed; entry 101** — The log is a numbered list of changes. "Committed" means a majority has stored it, so it is permanent. Entry 101 was written by A and copied only to B before A crashed; 1 of 3 nodes is not a majority, so it is uncommitted.

**Crash at T=0** — T stands for time; T=0 is the moment the story begins. `T=150ms` means 150 milliseconds later (a millisecond is a thousandth of a second).

**Election timeout fires** — A follower's countdown ran out without a heartbeat, so it starts an election. Randomized, so C's fires first.

**`term=2`, `RequestVote`, `lastLogIndex`, `lastLogTerm`** — The new election number; the "vote for me" message; and the position/term of a node's most recent log entry, which voters compare. *(Explained in "6. Raft — Consensus by Understanding" above.)*

**Majority of 3** — 2 nodes (self-vote plus B's).

**Overwritten entry** — A follower's uncommitted entry that conflicts with the new leader's log is deleted and replaced. Safe only because it was never committed or acknowledged to a client.

**`prevLogIndex` / `prevLogTerm`** — The `AppendEntries` fields naming the entry just before the new ones, so the follower can verify its log matches the leader's.

**Retry** — The client, not having received an acknowledgement, must send the request again. This is why operations should be *idempotent* (safe to repeat: doing it twice has the same effect as once).

*Note:* In this walk-through, B holds entry 101 but C does not, so C's `lastLogIndex` would really be 100, not 101. Under Raft's up-to-date rule B would then **refuse** its vote to C (B's log is longer). Realistically B would win the election instead, and entry 101 would survive and eventually commit. The scenario's *conclusion* (uncommitted entries may be lost; committed ones never are) is still correct in general: an uncommitted entry survives only if the elected leader happens to have it.

</details>

```
Cluster: Node A (leader), Node B (follower), Node C (follower)
Log state: A, B, C all have entries 1-100 committed.
Entry 101: A wrote it locally, sent to B and C, but only B acknowledged before crash.

Node A crashes at T=0.

T=0 to T=150ms: B and C are followers waiting for heartbeat from A.
T=150ms: Node C's election timeout fires first (randomized):
  C: converts to CANDIDATE, term=2, sends RequestVote to A and B.

B receives RequestVote from C:
  B's log: has entry 101 (from A before crash) [lastLogIndex=101, lastLogTerm=1]
  C's RequestVote: [lastLogIndex=101, lastLogTerm=1]
  C's log is as up-to-date as B's → B grants vote.

A is down: no response.
C gets 2 votes (self + B) = majority of 3 → C becomes LEADER for term=2.

BUT WAIT: Does C have entry 101?
  C did not acknowledge 101 before A crashed.
  Entry 101 is in B's log but NOT in C's log.
  Entry 101 was NOT committed (only 1 of 3 nodes = no majority).
  
C as new leader:
  C sends AppendEntries to B: prevLogIndex=100, prevLogTerm=1
  B's log has 101 after index 100 — this doesn't match C's expectation.
  B's entry 101 is OVERWRITTEN to match the new leader C's log.
  Entry 101 is lost (it was never committed → safe to lose).

Client that sent the request for entry 101:
  Received no acknowledgement (A crashed before committing).
  Client must retry → new leader C will commit a new entry.

This is correct Raft behavior:
  Committed entries (1-100): never lost.
  Uncommitted entries (101): may be lost on leader failure.
```

---

## Deep Dive

### ZooKeeper and ZAB (Zookeeper Atomic Broadcast)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block is long because ZooKeeper has its own small vocabulary.

**ZooKeeper** — Apache ZooKeeper: a small, highly reliable service that other programs use to agree on shared facts (who is leader, what are the settings, who is alive). A "coordination service". Several ZooKeeper computers keep the same data using a majority-vote protocol.

**ZAB (ZooKeeper Atomic Broadcast)** — ZooKeeper's agreement protocol, similar in spirit to Raft and Paxos: a leader orders all changes and a majority must confirm each. *Atomic broadcast* means every node receives the same messages in the same order.

**Hadoop, HBase, Kafka** — Big-data tools that relied on ZooKeeper. *Hadoop*: software for processing huge datasets on many computers. *HBase*: a big-data database on top of Hadoop. *Kafka*: a message-streaming system; *pre-KRaft* means older versions before Kafka had its own Raft-based replacement for ZooKeeper.

**Hierarchical namespace / znode** — ZooKeeper stores data in a tree of small named nodes called *znodes*, like folders and files (`/kafka/brokers/ids/1`). A *namespace* is just a naming system; *hierarchical* means tree-shaped.

**Persistent / ephemeral / sequential znodes**
- *Persistent* — stays until deleted, surviving restarts.
- *Ephemeral* — automatically deleted when the program that created it disconnects or dies. Perfect for "I'm alive" markers.
- *Sequential* — ZooKeeper adds an ever-increasing number to the name (`candidate_0000001`, `…2`), handy for lining up in order.

**Session** — The connection between a client and ZooKeeper, kept alive by *heartbeats* (regular "still here" signals). If heartbeats stop, the session *times out* and its ephemeral znodes disappear.

**Broker / controller (Kafka)** — A *broker* is one Kafka server. The *controller* is the one broker in charge of administration; the ephemeral `/controller` znode records which one.

**Watch / watcher** — A request "tell me when this znode changes or disappears". ZooKeeper sends a notification, so clients don't need to keep polling (repeatedly asking).

**Leader election recipe** — Each candidate creates a sequential ephemeral znode. The lowest number is leader. Each other candidate watches only the one just before it. If the leader dies, its znode vanishes, the next candidate is notified and becomes leader. Watching only the predecessor avoids a stampede of everyone waking at once (the *herd effect*).
- *Analogy:* people in a queue with numbered tickets; when the person ahead of you leaves, you step forward.

**Automatic failure detection / service discovery / distributed lock** — Ephemeral znodes automatically reveal who has died. *Service discovery* = finding which computers currently offer a service. A *distributed lock* = an exclusive sign shared by many computers.

</details>

ZooKeeper uses ZAB (not Raft or Paxos, though similar). It is the coordination service for Hadoop, Kafka (pre-KRaft), HBase, and many others.

**ZooKeeper data model:**
- A hierarchical namespace of **znodes** (like a filesystem)
- Persistent znodes (survive restart) and ephemeral znodes (deleted when creator session dies)
- Sequential znodes (auto-increment suffix — used for distributed locks and leader election)

```
ZooKeeper namespace:
  /kafka/
    /brokers/
      /ids/
        /1  (ephemeral — broker 1 is alive)
        /2  (ephemeral — broker 2 is alive)
    /controller (ephemeral — current Kafka controller broker)
  /election/
    /candidate_0000001 (sequential ephemeral — first candidate)
    /candidate_0000002 (sequential ephemeral — second candidate)
```

**Distributed leader election using ZooKeeper:**
```
All candidates create sequential ephemeral znodes under /election/
  Candidate A creates /election/candidate_0000001
  Candidate B creates /election/candidate_0000002
  Candidate C creates /election/candidate_0000003

Each candidate reads all children of /election/ and watches the predecessor:
  A: has smallest number → A is the leader
  B: watches /candidate_0000001 (A's znode)
  C: watches /candidate_0000002 (B's znode)

If A (leader) crashes:
  A's ephemeral znode /candidate_0000001 is automatically deleted
  B receives watch notification → B now has the smallest number → B is leader
  C watches B's znode now
```

**Ephemeral znodes = automatic failure detection.** When a node's session times out (ZooKeeper heartbeat missed), all its ephemeral znodes are deleted, triggering watchers. This is the primitive for service discovery and distributed locks.

### etcd and Raft in Production

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block is long because it explains Kubernetes pieces the section relies on.

**etcd** — A small, reliable key-value store (a database that stores `key → value` pairs, like a dictionary) that uses Raft to keep all copies identical. *(Raft explained in "6. Raft — Consensus by Understanding" above.)*

**Kubernetes** — A popular system that runs and manages many programs across many computers: it starts them, restarts them when they crash, and spreads the load. Its whole record of what *should* be running lives in etcd.
- **Pod** — the smallest unit Kubernetes runs (one or more programs bundled together).
- **Service** — a stable address for a group of pods. **Deployment** — a description like "run 3 copies of this program".
- **Secrets and ConfigMaps** — stored passwords/keys and configuration settings.
- **Lease objects** — records used as time-limited locks so only one copy of a controller (a Kubernetes management program) acts at a time. A *lease* is a lock that expires automatically unless renewed.
- **API server** — the front door of Kubernetes; all reads and writes of cluster state pass through it to etcd.
- **Kubelet** — the agent on each machine that starts the pods assigned to it.
- **Control plane** — Kubernetes's brain (API server, controllers, etcd), as opposed to the workloads it runs.
- **Workloads** — the actual applications running in pods.

**Quorum loss** — Fewer than a majority of nodes are alive, so the cluster cannot decide anything. With 3 nodes you need 2; if 2 die, the cluster stops accepting reads and writes. The error text `etcdserver: no leader` or `leader changed` is how etcd reports that.

**CP behaviour** — It chooses correctness over availability: refuses service rather than risk an out-of-date answer.

**Recovery** — Bring back at least one failed node so a majority exists, or restore from a **snapshot** (a saved copy of all data at one moment). **PITR (Point-In-Time Recovery)** — restoring data to how it was at a chosen moment.

*Note:* Already-running pods keep running because the kubelets don't need etcd to keep existing processes alive; only changes are blocked.

</details>

etcd (the backing store of Kubernetes) uses Raft. It stores:
- Kubernetes object definitions (pods, services, deployments)
- Secrets and ConfigMaps
- Lease objects (distributed locks for Kubernetes controllers)

**etcd quorum loss:**
```
etcd cluster: 3 nodes (A, B, C)
2 nodes fail simultaneously → no quorum (need 2 of 3)

etcd behavior:
  ALL reads and writes FAIL with "etcdserver: leader changed" or "etcdserver: no leader"
  Kubernetes API server: cannot read/write cluster state
  Kubelet: cannot register new pods; cannot update pod status
  Workloads already running: CONTINUE (pods don't stop just because etcd is down)
  But: new deployments, config changes, secret updates → all fail

Recovery:
  1. Restore at least 1 failed node → quorum restored → etcd resumes
  2. Or: restore from etcd snapshot (PITR)

This is CP behavior: refuses service rather than returning potentially stale data.
```

---

## Real-World Example

### How Cassandra Handles a Node Failure (AP Trade-off)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block is long because Cassandra has several special ideas.

**Cassandra** — A distributed database that spreads data over many equal nodes (no single boss) and favours staying available. *(Introduced in "Why This Matters" above.)*

**Replication factor (RF)** — How many copies of each piece of data exist. RF=3 means 3 nodes each hold a copy.

**Consistency level (QUORUM)** — How many of those copies must answer a request. QUORUM = a majority, so 2 of 3. *(Explained in "2. Why CAP Is Misapplied" above.)*

**Ring / consistent hash ring** — Nodes are arranged in a conceptual circle. A *hash function* (a recipe turning any key like `"user:123"` into a seemingly random number) decides where on the circle the data lives. *Consistent hashing* means that when nodes are added or removed, only a small portion of the data moves. A *token range* is the slice of the circle a node owns.
- *Primary vs replicas* — the node owning that spot (B) plus the next nodes around the ring (C, D) hold the copies.

**Coordinator** — Whichever node the client contacted; it forwards the request to the replicas and gathers their answers.

**Acknowledged / timeout** — A replica says "done" (acknowledges), or 150 ms passes with no reply and the coordinator treats it as failed.

**Latency ~2–5 ms** — The normal waiting time. *ms* = millisecond.

**Why the write still succeeds with C down** — 2 of 3 replicas answered, which satisfies QUORUM. This is the AP-leaning behaviour: keep working. But C is now missing that write.

**Ways C catches up:**
- **Read repair** — when a read notices replicas disagreeing, it updates the stale one.
- **Anti-entropy with Merkle trees** — background comparison of replicas. A *Merkle tree* is a tree of fingerprints (hashes) of data chunks, so two nodes can quickly find which chunks differ by comparing a few fingerprints instead of all the data.
- **Hinted handoff** — another node stores a "hint" about the missed write and delivers it when C returns.

**Two nodes down** — With C and D down only B answers (1 of 3), below QUORUM, so the write **fails** with "Not enough replicas available".
- Level `ONE` would succeed but with only one copy, so a crash of B would lose data. Level `ALL` fails whenever any replica is down.

</details>

**Setup:** 6-node Cassandra cluster, replication factor=3, consistency level=QUORUM.

```
Ring: Nodes A, B, C, D, E, F arranged in a consistent hash ring.
Token range for key "user:123": primary=B, replicas=C, D.

Normal operation (QUORUM write):
  Write user:123 → B, C, D must acknowledge.
  Coordinator picks B, C, D. Waits for 2 of 3 (QUORUM).
  Latency: ~2-5ms.

Node C fails:
  QUORUM write to B, C, D:
    B: ✓ acknowledged
    C: ✗ timeout (150ms) — C is down
    D: ✓ acknowledged
    2 of 3 = QUORUM met → write SUCCEEDS
  Cassandra CONTINUES serving writes. (AP behavior)

  But C is now missing the write.
  When C recovers:
    Read repair: next read to C will detect the missing write → repair it
    Anti-entropy (Merkle tree comparison): periodic background sync
    Hinted handoff: if C was only temporarily down, coordinator may have held a "hint" and delivers when C reconnects.

Node C and D fail simultaneously:
  QUORUM write: only B acknowledges → 1 of 3 < QUORUM
  Write FAILS with "Not enough replicas available"
  
  If consistency level=ONE: write succeeds (only 1 needed) → data at risk
  If consistency level=ALL: write always fails if any replica is down
```

---

## Failure Scenarios

### Scenario 1: Split-Brain in a 2-Node Database Primary-Secondary Setup

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Split-brain** — A network split leaves two computers each believing it is the boss. Both accept changes, their data diverges, and one side's work must later be thrown away.
- *Analogy:* two captains each steering the same ship in a different direction.

**Primary / secondary** — The primary accepts writes; the secondary copies from it. *(Explained in "Why This Matters" above.)*

**PostgreSQL streaming replication** — PostgreSQL's built-in method of sending the primary's write-ahead log to secondaries continuously ("streaming") so they stay up to date.

**WAL position** — The numbered spot in the log (here 101, 102, 103). Two computers writing *different* changes at the same position cannot be merged automatically.

**Read replica** — A secondary used only to answer reads, spreading load.

**Promote / failover** — Turning a secondary into the new primary. **Automatic failover** does this without human involvement; **manual** needs a person.

**Patroni** — A tool that manages PostgreSQL high availability: it uses a consensus store (like etcd) to decide which node is primary.

**T=0, 10 minutes** — A timeline; "partition heals" = the network repair.

**One side's data is LOST** — With no way to merge both histories, one must be discarded. This is what makes split-brain dangerous.

**Fencing (fences itself)** — Deliberately cutting off an old boss so it cannot do harm: here the old primary stops accepting writes when it can't confirm with etcd that it is still the leader.

**3-node cluster for consensus** — With 3 nodes a majority is 2, so only one side of any split can hold it, which prevents two bosses. *(Quorums explained in "7. Quorums — The Mathematics of Distributed Agreement".)*

**AP in this context** — Both halves kept serving requests (availability), but at the price of conflicting data.

</details>

```
PostgreSQL streaming replication: Primary (A), Secondary (B).
No automatic failover (manual only).

Network partition at T=0:
  A and B can no longer communicate.
  
A: still receives writes from application clients.
   A doesn't know if B is down or if A is partitioned.
   A continues accepting writes: X=1, Y=2, Z=3 (WAL positions 101, 102, 103)

B: still receives reads (read replicas).
   B promotes itself to primary (if automated failover is configured, e.g., Patroni).
   B accepts new writes: X=5 (WAL position 101 on B — same index, different content!)
   
Partition heals at T=10 minutes:
  A's WAL: ...98, 99, 100, 101(X=1), 102(Y=2), 103(Z=3)
  B's WAL: ...98, 99, 100, 101(X=5)
  
  CONFLICT: WAL position 101 has different content on A and B.
  There is no automatic resolution — one side's data is LOST.
  
This is SPLIT-BRAIN. The system appeared to be AP (both sides served requests)
but the data is now inconsistent in an unrecoverable way without human intervention.

Fix: Use a 3-node cluster (Patroni + etcd for consensus on leader identity).
Patroni queries etcd (Raft-based) to determine who should be primary.
If A can't communicate with etcd (or loses quorum), A FENCES itself
(voluntarily stops accepting writes). B (which can talk to etcd) becomes primary.
No split-brain possible: etcd's Raft consensus is the single source of truth.
```

### Scenario 2: Network Partition in a Raft Cluster

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**5-node Raft cluster** — Five computers running Raft. A majority is 3. *(Raft: "6. Raft — Consensus by Understanding" above.)*

**Partition `{A, B}` vs `{C, D, E}`** — The curly braces list the members of each group after the network splits.

**Leader / followers / term** — The boss, the copies, and the numbered election period. The old leader A is in term 1; the new election makes term 2. *(Explained in "6. Raft — Consensus by Understanding" above.)*

**`AppendEntries`** — The leader's message carrying new log entries (or acting as a heartbeat). *(Explained in "6. Raft" above.)*

**Cannot commit** — Needing 3 of 5 acknowledgements but only 2 nodes reachable ({A, B}), so writes cannot be confirmed; A returns errors. This is CP behaviour (refuse rather than risk divergence).

**Election timeout / candidate** — On the side without a leader, a follower's countdown ends and it asks for votes.

**Wins election** — C gets votes from D, E and itself = 3 of 5 = a majority.

**Reject a stale term** — Nodes in term 2 reject messages from term 1 and tell the sender about the higher term, so A and B step down to follower.

**Replay C's log; uncommitted entries discarded** — After the network heals, A and B copy C's log. Anything A had written that was not committed is deleted. Correct because A never told clients "success" for them.

**No split-brain** — At most one side can hold a majority, so only one leader is effective.

</details>

```
5-node Raft cluster: Leader=A, Followers=B, C, D, E.
Partition splits cluster: {A, B} vs {C, D, E}.

{A, B} side:
  A tries to commit writes. Sends AppendEntries to B, C, D, E.
  Only B responds. 2 of 5 < majority (3). Writes CANNOT be committed.
  A keeps receiving client requests but cannot commit → returns errors.
  (CP behavior: refuses to serve rather than potentially diverge)

{C, D, E} side:
  C's election timeout fires. C becomes CANDIDATE for term=2.
  C wins election from D and E (2 votes + self = 3 = majority of 5).
  C becomes new leader.
  C can now commit writes (majority of C, D, E).

{A, B} side (still thinks A is leader, term=1):
  A sends AppendEntries with term=1.
  C, D, E reject with "term 2 > your term 1" → A and B learn of higher term.
  A and B revert to FOLLOWER status.

Partition heals:
  A and B learn of C's leadership (term=2).
  A and B replay C's log → any uncommitted entries on A are discarded.
  Cluster reconverges. No split-brain. Data that couldn't commit on A is lost
  (but it was never acknowledged to clients → correct).
```

---

## Performance Considerations

### Consistency Level vs Latency in Cassandra

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Latency** — Waiting time for an answer, in milliseconds (ms, one thousandth of a second).

**RF=3 (Replication Factor)** — Every piece of data is stored on 3 nodes. *(Explained in "How Cassandra Handles a Node Failure (AP Trade-off)" above.)*

**Datacenter (DC)** — A building full of servers. Companies often run two or more in different cities so one disaster cannot take everything down. `DC1`, `DC2` are two of them.

**RTT (Round-Trip Time)** — The time for a message to go to another computer and the reply to return. Here 0.5 ms within a datacenter vs 50 ms between datacenters (light and cables are limited by distance: that is why far-away copies are slower).

**Cassandra consistency levels:**
- `ONE` — one replica answers. Fastest, AP, risk of data loss if that one node crashes before copying.
- `QUORUM` — a majority (2 of 3) across all datacenters. Strong overlap guarantee.
- `LOCAL_QUORUM` — a majority only among the replicas in the caller's own datacenter. Fast and fairly safe.
- `ALL` — all 3 replicas must answer; slowest, fails if any is down.
- `EACH_QUORUM` — a majority in *every* datacenter; strongest across sites, ~50 ms.

**Best practice recommendations** — Use `LOCAL_QUORUM` for normal reads/writes (fast, survives one node failure), and `QUORUM` for critical data (survives losing a whole datacenter, but pays the ~50 ms cross-site cost).

**CP(ish)** — "Roughly consistency-leaning but not perfectly".

*Note:* Where replicas sit decides the real latency; if a QUORUM must include replicas from both datacenters it will pay the ~50 ms RTT, not 0.5 ms.

</details>

```
Cassandra cluster: 5 nodes, RF=3, cross-datacenter (DC1 and DC2)
Each DC has local RTT of 0.5ms, cross-DC RTT of 50ms

Consistency level performance:
  ONE:        Write to 1 node, 0.5ms latency, AP (data loss if node crashes)
  QUORUM:     Write to 2 of 3 replicas, 0.5ms latency (both in same DC), CP(ish)
  LOCAL_QUORUM: Quorum within local DC only, 0.5ms latency, balance
  ALL:        Write to all 3 replicas (may be cross-DC), 50ms+ latency, strictest
  EACH_QUORUM: Quorum in each DC, 50ms latency, highest cross-DC consistency

Best practice:
  Writes: LOCAL_QUORUM (fast, survives 1 node failure in local DC)
  Reads:  LOCAL_QUORUM (consistent within DC)
  Critical data: QUORUM (cross-DC, 50ms penalty, survives DC failure)
```

### Raft Write Latency

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Write latency** — The time from a client sending a write to getting the success reply.

**Availability Zone (AZ)** — A separate data-centre building within one cloud region (a geographic area), with its own power and network. Names like `us-east-1a`, `us-east-1b`, `us-east-1c` are three AZs in Amazon's US-East region. Spreading nodes across AZs survives the loss of one building.

**5-node Raft cluster, 3 AZs** — Leader plus one follower in AZ1, two followers in AZ2, one in AZ3. A majority is 3 of 5.

**ACK (acknowledgement)** — A "got it" reply. The leader needs 3 (counting itself).

**RTT** — Round-trip time: 0.3 ms inside an AZ, 1–2 ms across AZs.

**`max(0ms, 0.3ms, 1ms) = 1ms`** — The leader waits for the *slowest of the three needed* acknowledgements: itself (0 ms), the AZ1 follower (0.3), and the fastest AZ2 follower (1). `max` means "take the biggest", so the write takes about 1 ms.

**NVMe SSD** — A very fast kind of storage drive. Raft nodes must write each entry durably before acknowledging, so drive speed matters.

**p50 / p99 / p99.9** — Percentile measurements: p50 (the median) means half of writes were faster than 2 ms; p99 means 99% were faster than 8 ms (only 1 in 100 slower); p99.9 = 20 ms means 999 in 1000 were faster. They show the "slow tail" that averages hide.

**Redis** — A very fast in-memory database, often used as a cache. A single Redis node doesn't coordinate with others, so writes take ~0.1 ms but offer fewer guarantees.

**20× latency difference** — 2 ms vs 0.1 ms: `×` means "times". That 20-times slowdown is the price of the linearizable guarantee.

</details>

```
5-node Raft cluster across 3 availability zones:
  AZ1 (us-east-1a): Leader + 1 follower
  AZ2 (us-east-1b): 2 followers
  AZ3 (us-east-1c): 1 follower

Write latency = Time for leader to receive ACK from majority (3 of 5 nodes):
  AZ1 → AZ1 follower: 0.3ms RTT (same AZ)
  AZ1 → AZ2 followers: 1-2ms RTT (cross-AZ)
  
  Leader needs 3 ACKs: self + AZ1 follower + fastest AZ2 follower
  Latency = max(0ms, 0.3ms, 1ms) = 1ms (dominated by first AZ2 ACK)
  
etcd write latency benchmark (NVMe SSD, co-located AZs):
  p50: 2ms, p99: 8ms, p99.9: 20ms

This is the overhead of linearizability.
Compare: Redis single-node write: 0.1ms (no consensus, no replication guarantee)
The 20× latency difference is the cost of the linearizable guarantee.
```

---

## Trade-offs

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trade-off** — Getting something good costs something else; you cannot have everything. The table lists each model with its benefit and price.

**Table columns** — *Guarantee* (what you get), *Cost* (what you pay), *When to Use* (typical uses).

**Linearizability** — One-copy behaviour; costs quorum reads/writes and high latency. Used for distributed locks, leader election and financial balances.

**Serializability** — Transactions appear one after another; costs locking or SSI overhead. Used in ACID databases. *(SSI = Serializable Snapshot Isolation; see "4. Consistency Models — From Strong to Weak".)*

**Causal consistency** — Cause precedes effect; costs vector-clock bookkeeping (lists of counters). Used in social feeds, collaborative editing (several people editing one document).

**Read-your-writes** — You see your own changes; costs session tracking and routing reads to the primary. Used for profiles and shopping carts.

**Eventual consistency** — Copies converge; no coordination, maximum availability. Used for DNS, **CDN** caching (Content Delivery Network: servers around the world holding copies of files near users) and analytics counters.

**2PC distributed TX** — Atomic commit across nodes; blocking and the coordinator is a **SPOF** (Single Point Of Failure: one component whose failure stops everything).

**Saga** — Eventual atomicity with compensation; costs complex rollback logic. Used for long-running business processes (order fulfilment).

</details>

| Consistency Model | Guarantee | Cost | When to Use |
|-------------------|-----------|------|------------|
| Linearizability | Single-copy semantics, real-time ordering | Quorum reads/writes, high latency | Distributed locks, leader election, financial balances |
| Serializability | Transactions appear sequential | Locking/SSI overhead | ACID databases, complex multi-row transactions |
| Causal consistency | Causally related ops ordered | Vector clock overhead | Social feeds, collaborative editing |
| Read-your-writes | User sees own writes | Session tracking, primary routing | User profile updates, shopping cart |
| Eventual consistency | Convergence eventually | No coordination, maximum availability | DNS, CDN caching, analytics counters |
| 2PC distributed TX | Atomic multi-node commit | Blocking, coordinator SPOF | Cross-service financial transactions |
| Saga | Eventual atomicity with compensation | Complex rollback logic | Long-running business processes |

---

## Alternatives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Alternatives** — Other tools that solve the same problem. "Traditional" = older, "Modern" = newer.

**Distributed coordination** — Letting many computers agree on shared facts (leader, locks, settings). Traditional: ZooKeeper (ZAB). Modern: etcd (Raft), **Consul** (HashiCorp's tool for service discovery and configuration, which also uses Raft).

**Distributed transactions** — Traditional: 2PC. Modern: Saga, or CockroachDB/Spanner which combine Raft (to keep each data shard's copies in agreement) with 2PC (to coordinate across shards).

**Consistent key-value store** — A database of `key → value` pairs that is strongly consistent. ZooKeeper znodes, etcd and Consul K/V are examples.

**Globally consistent DB** — A database spread across the world that still acts like one. **Google Spanner** uses *TrueTime* (clocks synchronized with atomic clocks and GPS, which report a small uncertainty window) together with Paxos; CockroachDB is a similar open-source design. The "—" (dash) under "Traditional" means there was no real traditional option.

*(ZooKeeper, ZAB, etcd, Raft, 2PC, Saga, Paxos are explained in the earlier sections of this chapter.)*

</details>

| Need | Traditional | Modern |
|------|-------------|--------|
| Distributed coordination | ZooKeeper (ZAB) | etcd (Raft), Consul |
| Distributed transactions | 2PC | Saga, CockroachDB/Spanner (Raft + 2PC combined) |
| Consistent key-value | ZooKeeper znodes | etcd, Consul K/V |
| Globally consistent DB | — | Google Spanner (TrueTime + Paxos), CockroachDB |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production** — The live system real customers use, as opposed to a test setup. A mistake in production affects real people and money.

**Mutual exclusion / distributed lock** — Making sure only one computer does a certain job at once. *Mutual exclusion* is the formal name. A *distributed lock* provides it across computers. *(Explained in "Why This Matters" above.)* Building one on an AP system like Cassandra is unsafe: during a partition two clients can both think they hold it.

**Default consistency level** — The setting used when you don't choose. Cassandra's default `ONE` is AP-like. **Async replication** (asynchronous): the primary confirms writes without waiting for the copy to arrive, so a replica may lag and the setup is not linearizable. **Semi-sync replication** (semi-synchronous): the primary waits until at least one replica has received the change. **`gtid_mode=ON`** (MySQL): turns on Global Transaction Identifiers, a unique number for every transaction that makes replication tracking easier. *Note:* GTIDs identify transactions; the durability benefit comes from semi-sync, not from GTID alone.

**MySQL** — Another very popular database, owned by Oracle.

**Financial data** — Money-related records. A balance read as $0 during a partition is worse than a 500 ms outage, so prefer CP databases (CockroachDB, Spanner, etcd).

**Leader election and single-leader invariant** — Always have exactly one boss; use Raft-based systems (etcd, Consul) to enforce it, preventing split-brain.

**Odd-sized clusters** — Majority = ⌊N/2⌋ + 1. N=3 tolerates 1 failure; N=5, 2; N=7, 3; N=4 still needs 3, so tolerates only 1, no better than N=3 and costing more.

</details>

1. **Never build distributed locks on top of AP systems.** A distributed lock built on Cassandra (AP) can be held by two clients simultaneously during a partition. Use etcd or ZooKeeper (CP) for anything requiring mutual exclusion.
2. **Understand your database's default consistency level.** Cassandra's default is `ONE` (AP). PostgreSQL with async replication is not linearizable. MySQL with `gtid_mode=ON` and semi-sync replication approaches CP. Know what you have.
3. **Prefer CP for financial data.** A $100 balance that can be read as $0 during a partition and debited is worse than a 500ms service interruption. CP databases (CockroachDB, Spanner, etcd) are appropriate for account balances.
4. **For leader election, always use a CP system.** If two nodes both believe they are the primary database, both accept writes → split-brain. Always use Raft (etcd/Consul) to enforce single-leader invariant.
5. **Size etcd clusters at odd numbers.** N=3 tolerates 1 failure. N=5 tolerates 2. N=7 tolerates 3. Even-numbered clusters offer no additional fault tolerance (N=4 still needs a majority of 3 — same as N=3).

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**"Eventually consistent" is not "sometimes wrong"** — Eventual-consistency systems are not random: copies disagree for a short window, then agree. The real question is whether your application can tolerate that window. *(Eventual consistency explained in "Importance" above.)*

**Convergence window** — The time during which copies still disagree.

**DNS TTL** — DNS is the internet's phone book (names → numeric addresses). *TTL (Time To Live)* is how long a copy of an answer may be reused before refreshing, e.g. 5 minutes. During that time different people may see an old address — an everyday example of eventual consistency that works fine.

**CAP is about partitions** — CAP only describes what happens *during* a network split. Most of the time there is no split and you get both consistency and availability. *(CAP explained in "1. The CAP Theorem — Precisely" above.)*

**Choose two at design time** — The misleading slogan "pick any two of C, A, P".

**Cassandra `QUORUM` is not linearizable** — QUORUM makes reads and writes overlap (W + R > N), but Cassandra's sloppy quorums and last-writer-wins timestamps mean concurrent writes to the same key with equal timestamps can still produce odd results. *Anomaly* = a result that no one-copy system could produce. *(W + R > N, sloppy quorum, LWW explained in "7. Quorums" and "4. Consistency Models" above.)*

</details>

1. **Treating "eventually consistent" as "sometimes wrong."** EC systems are not random. They converge. The question is: can your application tolerate the convergence window? DNS TTL-based consistency is "eventual" — it works fine for most use cases.
2. **Thinking CAP means "choose two properties at design time."** CAP is about what happens *during a partition*. Most of the time there's no partition and you get both C and A.
3. **Using `QUORUM` in Cassandra and assuming it's linearizable.** QUORUM satisfies W + R > N for consistency, but it is NOT linearizable because of how Cassandra's sloppy quorum and last-writer-wins work. Concurrent writes to the same key with the same timestamp can still produce anomalies.

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Stale read from a deposed leader** — A Raft leader cut off from the others may not know it has been replaced; if it answers reads from its own data, those answers may be out of date even though Raft is strongly consistent for writes.

**`ReadIndex`** — A Raft technique for linearizable reads: before answering, the leader records the current commit position, confirms with a majority that it is still the leader, then waits until it has applied entries up to that position and only then answers. Alternative: send the read through the log like a write (slower).

**Two-phase commit without coordinator HA** — The coordinator is a **SPOF** (Single Point Of Failure). If it dies after Phase 1, participants hold locks indefinitely. **HA** = High Availability: running backups so one failure doesn't stop service. *(2PC explained in "8. Distributed Transactions and Two-Phase Commit" above.)*

**Serializability vs linearizability** — Different promises: transactions-as-if-sequential vs single-copy behaviour in real time. PostgreSQL's SERIALIZABLE isolation level is serializable but not linearizable, since a transaction may read a snapshot that doesn't include a very recent commit. *(Explained in "4. Consistency Models — From Strong to Weak" above.)*

**Isolation level** — A database setting for how strictly concurrent transactions are kept apart.

**Synchronous replication** — The primary waits for replicas to confirm before telling the client "done". Slower but safer.

</details>

1. **Assuming Raft gives you strong consistency without understanding `ReadIndex`.** A Raft leader can serve stale reads if it's been partitioned from the rest of the cluster and doesn't know it's been replaced. True linearizable reads require `ReadIndex` (leader confirms it still leads before serving the read) or routing reads through the log.
2. **Using 2PC without coordinator HA.** A single coordinator node in 2PC is a SPOF. If it crashes after Phase 1, all participants block. Always pair 2PC with Raft-based coordinator election.
3. **Conflating serializability with linearizability.** PostgreSQL's SERIALIZABLE isolation is serializable but NOT linearizable — a transaction can read stale data if it was started before a recent commit. PostgreSQL with synchronous replication is needed for linearizability across primary and replicas.

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture smell** — A warning sign in a design that doesn't prove a bug, but suggests trouble, like a funny smell in a kitchen.

**Redis lock without `WAIT`** — Redis is a fast in-memory database. Redis's `WAIT` command makes the primary wait until a given number of replicas have received a write. Without it, a lock may exist only on a node that then crashes, and *clock skew* (two computers' clocks disagreeing slightly) can make the lock's expiry fire at the wrong time. So the lock isn't durable or safe.

**5-node etcd across 5 AZs** — AZ = Availability Zone, a separate data-centre building. A 5-node cluster needs 3 alive. If 3 AZs fail simultaneously, quorum is lost. The text suggests 3 nodes across 3 AZs: simpler, tolerates 1 failure. *(Quorum explained in "7. Quorums — The Mathematics of Distributed Agreement" above.)*

**Cassandra assumed consistent without setting QUORUM** — The default level is `ONE`, so readers can see stale data in production: a "surprise eventual consistency".

**No fencing token** — A *lock lease* is a lock that expires after a set time. A slow client (for example paused by a long garbage-collection freeze, when a program stops to tidy memory) may not know its lease expired and keeps working while the new holder works too. A **fencing token** is an ever-increasing number given with each lock grant; the protected resource rejects any request carrying a smaller number than one it has already seen, so the stale holder is shut out. *Critical section* = the guarded piece of work.

</details>

- **Distributed lock implemented in Redis without `WAIT`** → Redis single-node or async replica → lock not durable; clock skew invalidates expiry
- **5-node etcd cluster across 5 AZs** → if 3 AZs go down simultaneously, etcd loses quorum (needs 3 of 5). Better: 3 nodes across 3 AZs (tolerates 1 failure, simpler)
- **Application treats Cassandra as consistent without explicitly setting QUORUM** → surprise eventual consistency in production
- **No fencing token on distributed lock** → a slow client holding a lock doesn't know its lease expired; both old and new lock holder execute critical section simultaneously

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal Engineer** — A very senior engineer who guides big technical decisions. *(Explained in "Importance" above.)*

**"Pick two" level vs failure-scenario level** — Beginners remember CAP as "choose 2 of 3". Experts ask: what exactly happens, step by step, in each failure?

**In-flight writes** — Writes the system has received but not yet finished confirming. During a leader failover, uncommitted ones may vanish.

**Idempotent operations** — Safe to repeat: doing them twice equals doing them once (e.g. "set status = paid" rather than "add $10"). Needed because clients must retry when unsure whether a write succeeded.

**Maximum staleness window** — The longest time a reader might see old data. For eventual consistency it ranges from milliseconds (with hinted handoff) to hours (anti-entropy only). Know the number, not just the label.

**Fencing tokens and Raft-based locks** — A distributed lock made safe by an increasing number attached to each grant. *(Explained in "Architecture Smells" above.)*

**Losing quorum** — Too few nodes alive to form a majority. For a 3-node etcd cluster, losing 2 stops the Kubernetes API server from accepting changes, on purpose, to avoid split-brain. Running workloads keep going.

**Cassandra levels `QUORUM`, `LOCAL_QUORUM`, `ONE` in the example** — Payments use `QUORUM`, inventory reads `LOCAL_QUORUM`, analytics `ONE`: stricter for money, looser for statistics. *DC2* is a second datacenter.

**Backups, restore procedures, health alerts** — A safety net: saved copies, tested steps to bring data back, and automatic warnings when something looks wrong.

**Source of truth** — The one place whose answer is final. Consensus provides this for coordination data (leader, config, locks).

</details>

Most engineers understand CAP at the level of "pick two." Principal Engineers understand it at the level of failure scenarios.

**The questions Principal Engineers ask:**

1. **What happens to in-flight writes during a leader failover?** (Raft: uncommitted writes may be lost → clients must retry → operations must be idempotent)

2. **What is the maximum staleness window?** (Eventual consistency: from milliseconds with hinted handoff to hours with anti-entropy. Know the number, not just the model.)

3. **Can two clients simultaneously believe they hold the same lock?** (If yes: your critical section is not actually protected. Use Raft-based locks with fencing tokens.)

4. **What is the failure mode of your consensus cluster losing quorum?** (etcd cluster with 3 nodes: if 2 die, Kubernetes API server stops accepting writes. This is intentional — the alternative is split-brain. Is this acceptable? Plan your node count and topology accordingly.)

**The mental model upgrade from "CAP" to "Failure Scenarios":**
- "We use Cassandra (AP)" → "During a network partition that isolates DC2, writes accepted by DC2 will not be visible to DC1 for up to X seconds. Payment writes must use QUORUM. Inventory reads can use LOCAL_QUORUM. Analytics reads can use ONE."
- "We use etcd (CP)" → "If we lose 2 of 3 etcd nodes, all Kubernetes control plane operations fail. We must have etcd backups, restore procedures, and health alerts. The workloads already running will not stop."

**Consensus is the foundation of coordination.** Every distributed system that needs a single source of truth — who is the leader, what is the configuration, who holds the lock — needs consensus underneath. If you cannot name the consensus algorithm powering your coordination service, you cannot reason about its failure modes.

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review** — A meeting where engineers examine a design and ask hard questions before it goes live.

**Consistency level** — The setting controlling how many copies must answer. *(Explained in "2. Why CAP Is Misapplied" above.)*

**Network partition behaviour** — What each component does when the network splits.

**Distributed locks: Redis vs etcd vs ZooKeeper, is it CP?** — Lock service options; CP ones (etcd, ZooKeeper) refuse to grant locks they can't guarantee. Redis (single node or async replication) is not CP.

**Split-brain / leader election enforcement** — Whether two primaries can ever exist; how a consensus system picks exactly one.

**RPO (Recovery Point Objective)** — The maximum amount of data (measured in time) you are willing to lose if a failure happens. "RPO of 5 seconds" = at worst lose the last 5 seconds of writes. RPO of 0 means no loss.

**Strong consistency (e.g. payment deduplication, locking)** — Cases where stale reads cause real harm. *Deduplication* = detecting and discarding repeated requests.

**etcd cluster size / full availability zone failure** — With 3 nodes spread across 3 AZs, losing one AZ leaves a majority. If the nodes are crowded in one AZ, losing it stops everything. *(AZ explained in "Raft Write Latency" above.)*

**2PC vs Saga / coordinator highly available** — Two methods for multi-node transactions; is the coordinator protected against failing? *(Both explained in "8. Distributed Transactions and Two-Phase Commit" above.)*

**Linearizability requirement** — Whether any operation needs "one-copy" behaviour; if so, the storage system must support it.

**Quorum loss / fencing tokens** — Behaviour when a majority is unavailable; and the increasing-number safeguard for locks.

</details>

1. For each database in the system: what consistency level is configured? What is the behavior during a network partition?
2. Does the system use distributed locks? If yes, what system provides them (Redis? etcd? ZooKeeper?) and is it CP?
3. Is there any possibility of split-brain in the primary database setup? How is leader election enforced?
4. What is the maximum data loss (RPO) if the primary database crashes right now? Is that acceptable?
5. Does any service rely on Cassandra or DynamoDB for operations that require strong consistency (e.g., payment deduplication, distributed locking)? If so, is the consistency level set appropriately (QUORUM or better)?
6. What is the etcd cluster size? Can it survive the failure of a full availability zone?
7. Are distributed transactions used? If so, are they 2PC or Saga? Is the coordinator highly available?
8. Is there a linearizability requirement for any operation? If so, is the storage system capable of providing it?
9. What happens to the service if the consensus cluster (etcd/ZooKeeper) loses quorum?
10. Are all distributed lock holders using fencing tokens to prevent stale lease holders from executing critical sections?

---

## Visual / Animation Specification

### Animation 1: Raft Leader Election

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Animation specification** — A written description of an animated diagram, frame by frame (a *frame* is one still picture in the sequence). The section is instructions for someone drawing it.

**Nodes A–E** — Five computers in a Raft cluster, labelled with letters.

**Follower / candidate / leader** — The three Raft roles: obedient copy, campaigner for the boss job, and the boss. *(Explained in "6. Raft — Consensus by Understanding" above.)*

**Election timeout countdown bars** — Each follower's randomized stopwatch, drawn as a shrinking bar. The first to empty starts an election.

**Term counter** — The election number, which goes up (here to 2) at each election.

**`RequestVote` arrows** — Messages asking for votes.

**YES/NO votes; longer log** — A node says no if the candidate's log is less up-to-date than its own, which protects committed entries.

**Majority** — 3 of 5 here (C plus B and D).

**`AppendEntries` heartbeats** — The leader's regular "I'm in charge" messages; they reset every follower's timer. *(Explained in "6. Raft — Consensus by Understanding" above.)*

**Write request → logged → majority acks → committed** — A client's write is appended to the leader's log, copied to a majority, and then permanent.

*Note:* A and E may legitimately have longer logs if their extra entries were never committed; Raft only guarantees that a winner holds every *committed* entry. Read the frames as an illustration, not an exact trace.

</details>

**Frame 1:** 5 nodes (A–E), all FOLLOWERS. All have individual election timeout countdown bars (randomized lengths).

**Frame 2:** Node C's bar empties first. C becomes CANDIDATE (highlighted). Term counter increments to 2. C sends RequestVote arrows to A, B, D, E.

**Frame 3:** B and D respond YES (green checkmarks). A and E respond NO (they have more up-to-date logs — show log length indicator). C has 3 votes (self + B + D) = majority → C becomes LEADER.

**Frame 4:** C sends AppendEntries heartbeats to A, B, D, E (green pulses). All nodes show "FOLLOWER" status. Election timers reset.

**Frame 5:** Counter shows: "Term 2, Leader: Node C." New write request arrives → C logs it → majority acks → committed.

### Animation 2: CAP Theorem — The Partition Choice

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Animation / frame** — A step-by-step picture sequence. *(Explained in "Animation 1: Raft Leader Election" above.)*

**Nodes A, B, C; A is the primary** — Three computers; A accepts writes and copies them to B and C. *(Primary/replica explained in "Why This Matters" above.)*

**`x=1`, `x=2`** — A variable named x holding a value, then changed to 2.

**Network partition (lightning bolt / red X)** — The links between {A} and {B, C} are cut. *(Explained in "Prerequisites" above.)*

**CP choice: error 503 "No quorum"** — A refuses the write because it cannot reach a majority. **HTTP status code 503** means "Service Unavailable": the server is telling the caller it cannot handle the request now. (HTTP is the language web programs use to talk; every reply begins with a three-digit status such as 200 = OK, 503 = unavailable.) Data stays safe and consistent, but the client sees an error.

**AP choice: `200 OK`** — A accepts and says success. B and C still say x=1. Another client reading from B sees x=1, so the system is available but inconsistent.

**Partition heals** — The network is repaired. In CP, A copies x=2 to B and C and all agree. In AP there is a **conflict**: A has x=2, the others x=1 (or even different writes). **LWW (Last-Writer-Wins)** picks the version with the newer timestamp, which may silently lose data. *(Explained in "4. Consistency Models — From Strong to Weak" above.)*

</details>

**Frame 1:** 3 nodes (A, B, C). A is the primary. Network is healthy. Client writes x=1 to A → replicates to B and C (arrows). All nodes show x=1.

**Frame 2:** Lightning bolt animation: network partition cuts {A} from {B, C}. Red X across the network links.

**Frame 3 (CP Choice):** Client sends write x=2 to A. A cannot replicate (no quorum). A REFUSES: returns error "503 No quorum." Client sees an error. Data is safe (still x=1 on all nodes). Side label: "CP: Consistent but unavailable during partition."

**Frame 4 (AP Choice):** Same partition. Client sends write x=2 to A. A accepts: "200 OK" (returns success). B and C still show x=1. Another client reads from B: sees x=1. A has x=2. Side label: "AP: Available but inconsistent during partition."

**Frame 5:** Partition heals. CP: A replicates x=2 to B and C. Consistent state. AP: Conflict! A has x=2, B and C have x=1. LWW resolution: x=2 wins (or conflict flagged). Potential data loss shown.

---

## Hands-On Tutorial

### Observing Raft in etcd

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block is long because it explains the command-line tools used.

**Hands-on tutorial** — Steps you type yourself to see an idea working.

**Terminal / command line / shell** — A text window where you type commands to the computer. `bash` is the common *shell* (the program that reads what you type). The code snippets are marked as `bash`.

**`#` comment lines** — In shell scripts, a line starting with `#` is a note to humans and is ignored.

**Cluster for testing** — Three etcd nodes run on your own computer. *Docker* is a tool that runs programs in isolated lightweight boxes (*containers*), handy for making several nodes on one machine. *etcd-play* is a small tool for experimenting with etcd.

**`etcdctl`** — etcd's command-line client (*ctl* = "control"). Each line below starts with it.
- `etcdctl put /config/feature-flag "enabled"` — stores the key `/config/feature-flag` with value `enabled`. A *feature flag* is an on/off setting that switches a feature. `put` = write.
- `etcdctl get /config/feature-flag` — reads the value. By default etcd reads are **linearizable**: the node checks with a majority before answering, so you always see the latest.
- `etcdctl get ... --consistency=s` — `--consistency` is a *flag* (an option) and `s` means **serializable** here (etcd's name for "answer from the local node's own data without checking with the group"): faster but possibly stale. *(Note: this is etcd's own meaning of "serializable"; it is not the transaction concept.)*
- `etcdctl watch /config/feature-flag` — stays open and prints each change as it happens (*streaming*).
- `etcdctl endpoint health --cluster` — asks every member whether it is healthy. *Endpoint* = the network address of a node.
- `etcdctl endpoint status --cluster --write-out=table` — shows each node's role (leader or follower), term and log position, formatted as a table.

**Simulate leader failure / election <500 ms** — Stop the leader's process; the followers' timeouts fire, a new leader is elected, and writes resume. `<500ms` means "under 500 milliseconds". `→` arrows show the sequence.

**`curl http://localhost:2381/metrics | grep etcd_server`** — `curl` downloads a web address. `localhost` = your own computer. `:2381` = the port, a numbered doorway on a computer where a program listens. `/metrics` is a page of numbers about etcd's health. The pipe `|` hands that output to `grep etcd_server`, which keeps only lines containing the text `etcd_server`. *Raft metrics* = counters like how many elections have occurred.
- *Note:* etcd serves metrics on its client port (2379) by default; port 2381 only exists if you configure a separate metrics address.

</details>

```bash
# 3-node etcd cluster (local for testing with etcd-play or Docker)
# Write a key
etcdctl put /config/feature-flag "enabled"

# Read with linearizable guarantee (default in etcd)
etcdctl get /config/feature-flag

# Read with potentially stale data (serializable - faster, no quorum contact)
etcdctl get /config/feature-flag --consistency=s

# Watch for changes (streaming)
etcdctl watch /config/feature-flag

# Check cluster health
etcdctl endpoint health --cluster

# Check leader
etcdctl endpoint status --cluster --write-out=table

# Simulate leader failure: kill the leader node
# → Watch election happen (etcdctl endpoint status shows new leader)
# → Writes fail briefly during election (<500ms with default timeouts)
# → New leader elected → writes resume

# Check etcd raft metrics
curl http://localhost:2381/metrics | grep etcd_server
```

### Testing Cassandra Consistency Levels

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block is long because it explains a database language.

**`cqlsh`** — Cassandra's interactive command-line program. CQL = *Cassandra Query Language*, similar to SQL (the language of relational databases: tables of rows and columns). `cqlsh localhost` connects to the Cassandra on your own computer.

**Keyspace** — Cassandra's word for a database: a named container for tables.
- `CREATE KEYSPACE test_consistency WITH replication = {'class': 'SimpleStrategy', 'replication_factor': 3};` — creates one whose data is stored on 3 nodes. The braces `{...}` hold named settings. `SimpleStrategy` is the simplest placement rule (good for experiments; production multi-datacenter clusters use `NetworkTopologyStrategy`).

**`USE test_consistency;`** — Switch to that keyspace.

**`CREATE TABLE accounts (user_id UUID PRIMARY KEY, balance DECIMAL);`** — Makes a table named `accounts` with two columns. `UUID` = Universally Unique Identifier, a long random ID such as `3f2b…` that is practically never repeated. `PRIMARY KEY` = the column that uniquely identifies each row. `DECIMAL` = an exact number with a decimal point (right for money, unlike approximate numbers).

**`CONSISTENCY QUORUM;`** — A `cqlsh` command setting how many replicas must answer later requests: a majority (2 of 3). `CONSISTENCY ONE;` = one is enough; `ALL` = all of them.

**`INSERT INTO accounts (user_id, balance) VALUES (uuid(), 1000.00);`** — Adds a row: `uuid()` generates a fresh ID, balance is 1000.00.

**Kill one node, try levels** — QUORUM succeeds if 2 of 3 are up; `ALL` fails if any is down; `ONE` succeeds with just one.

*Note:* In real `cqlsh`, comments start with `--` or `//`, not `#`; the `#` lines would produce errors if pasted. They are meant as explanations here.

</details>

```bash
# Connect to Cassandra
cqlsh localhost

# Create keyspace with replication factor 3
CREATE KEYSPACE test_consistency
  WITH replication = {'class': 'SimpleStrategy', 'replication_factor': 3};

USE test_consistency;
CREATE TABLE accounts (user_id UUID PRIMARY KEY, balance DECIMAL);

# Write with QUORUM (consistent, tolerates 1 node failure)
CONSISTENCY QUORUM;
INSERT INTO accounts (user_id, balance) VALUES (uuid(), 1000.00);

# Write with ONE (fastest, least durable)
CONSISTENCY ONE;
INSERT INTO accounts (user_id, balance) VALUES (uuid(), 500.00);

# Kill one Cassandra node, then try QUORUM vs ONE reads:
# QUORUM: succeeds if 2 of 3 nodes available
# ALL: fails if any node is down
# ONE: succeeds as long as 1 node is available
```

---

## Failure Injection Lab

### Lab: Raft Split-Brain Prevention

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure injection** — Deliberately breaking things in a safe test setup to see how the system copes. Best learned in a lab, not in production.

**Lab** — A guided experiment.

**3-node etcd cluster; verify leader** — `etcdctl endpoint status --cluster` lists nodes and shows which is leader. *(etcd and `etcdctl` explained in "Observing Raft in etcd" above.)*

**`etcdctl lock my-lock`** — Takes a distributed lock named `my-lock` and holds it while the command runs; simulates a program that owns an exclusive right. *(Distributed lock explained in "Why This Matters" above.)*

**Simulate partition with iptables** — `iptables` is the Linux firewall tool. `sudo` = run with administrator rights. `-A INPUT` = append a rule to the incoming-traffic list; `-A OUTPUT` = the outgoing list; `-s <leader_ip>` = from that source address; `-d <leader_ip>` = to that destination; `-j DROP` = silently discard. Replace `<leader_ip>` with the leader's network (IP) address. Dropping both directions cuts that node off, simulating a partition. *Warning:* this blocks real traffic; do it only on a lab machine.

**Observe / elect new leader** — The other 2 nodes (a majority) elect a leader. Poll (check repeatedly) every second.

**Old leader refuses writes** — `etcdctl put test-key value` to the isolated node fails because it cannot reach a majority; etcd leaders step down after losing contact with a majority (a check called *CheckQuorum*).

**TTL / lease** — The lock's holder session expires after its Time To Live without renewal and the lock is freed.

**Heal** — Remove the iptables rules (`-D` deletes them). The old node rejoins and copies the new leader's log. *(Log replay explained in "6. Raft" above.)*

</details>

1. **Setup:** 3-node etcd cluster. Verify leader: `etcdctl endpoint status --cluster`.
2. **Acquire a lock:** Use `etcdctl lock my-lock` in a terminal (simulates a distributed lock holder).
3. **Simulate partition:** Block network to the leader node using iptables:
   ```bash
   sudo iptables -A INPUT -s <leader_ip> -j DROP
   sudo iptables -A OUTPUT -d <leader_ip> -j DROP
   ```
4. **Observe:** The 2 remaining nodes elect a new leader (watch election with `etcdctl endpoint status --cluster` polled every second).
5. **Old leader:** Try to write to the old leader: `etcdctl put test-key value`. Observe: the isolated node refuses writes after losing quorum (it steps down after not hearing from peers).
6. **Verify:** No split-brain — only the new majority leader accepts writes. The lock holder on the old leader's session expires (etcd TTL) and the lock is released.
7. **Heal:** Remove iptables rules. Old node rejoins, replays log from new leader.

---

## Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Exercise** — A practice question. Try it yourself before reading the Solutions section.

**Conceptual / Architecture / Quantitative** — Question types: ideas, system design, and calculations.

**CAP theorem, partition tolerance** — During a network split you cannot have both consistency and availability. Partition tolerance = still working despite the split. *(Explained in "1. The CAP Theorem — Precisely".)*

**FLP impossibility** — Proof that guaranteed consensus is impossible in a fully asynchronous system; real systems escape via timeouts. *(Explained in "5. The Consensus Problem".)*

**Linearizability vs serializability** — Single-operation real-time one-copy behaviour versus transactions-appear-sequential. *(Explained in "4. Consistency Models — From Strong to Weak".)*

**5-node Raft cluster, committed entry, leader crash** — A write is committed when 3 of 5 nodes have it. Question 4 asks whether it survives a leader change. *(Raft explained in "6. Raft — Consensus by Understanding".)*

**Fencing token** — An increasing number issued with each lock grant so stale holders are rejected. *(Explained in "Architecture Smells".)*

**Global counter / concurrent signups** — A number that rises by one for every new user, even if many sign up at the same moment. It needs linearizable (strict) behaviour, since "causal" consistency isn't enough to prevent duplicates. *(The chapter's "Casual" is a typo for "Causal".)*

**Fintech / `LOCAL_QUORUM` / datacenter partition** — A financial-technology company. `LOCAL_QUORUM` counts only replicas in the local datacenter, so an isolated datacenter keeps accepting payments that the other datacenter never sees: risk of conflicts or double spending. A cross-datacenter `QUORUM` is safer. *(Levels explained in "Consistency Level vs Latency in Cassandra".)*

**Throughput / writes per second** — How many operations finish per second, e.g. 10,000/s. *Quantitative* = numeric.

**`{4-node}` / `{3-node}` partition** — Groups of nodes after a split.

**N=9, RF=3, `W + R > RF`** — N = total nodes (9). RF = copies per item (3). For QUORUM W=2 and R=2, so 2 + 2 = 4 > 3: the written and read replicas overlap. The question asks what happens when 4 nodes are isolated. *(Explained in "7. Quorums".)*

</details>

**Conceptual:**
1. State the CAP theorem precisely. What does "partition tolerance" actually mean?
2. Why does the FLP impossibility theorem not prevent Raft and Paxos from working in practice?
3. Explain the difference between linearizability and serializability. Can a system be serializable but not linearizable?
4. In a 5-node Raft cluster, a leader commits an entry once 3 nodes have written it to their logs. The leader then crashes before notifying the other 2 nodes. Will the committed entry survive the leader change? Why?
5. What is a "fencing token" and why is it necessary even when using a Raft-based distributed lock?

**Architecture:**
6. You need to implement a global counter that increments with every user signup. The counter must never return the same value twice, even under concurrent signups. Casual consistency is NOT sufficient. Design the architecture. What consistency guarantee is required?
7. A fintech startup uses Cassandra with consistency level `LOCAL_QUORUM` for its payment processing. During a datacenter network partition, the isolated datacenter continues processing payments. What is the risk? How should the consistency level be changed for payment operations?

**Quantitative:**
8. A 7-node Raft cluster processes 10,000 writes/second. Each write requires a majority quorum. The cluster is split into a {4-node} partition and a {3-node} partition. What is the write throughput of each partition? How long does the 3-node partition operate?
9. A Cassandra cluster has N=9 nodes and RF=3. With consistency level QUORUM (W=2, R=2), verify that reads always see the latest write (W + R > RF). Now a network partition isolates 4 nodes. Can QUORUM writes succeed? Can QUORUM reads succeed?

---

## Solutions

### Exercise 4

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Committed entry** — A log entry stored by a majority (here 3 of 5). Permanent. *(Explained in "6. Raft — Consensus by Understanding".)*

**Majority / votes** — Winning an election needs 3 of 5 votes.

**Quorum intersection** — Any two majorities share a node. The voters who can elect a new leader (3) must overlap with the nodes holding the entry (3) in at least one node, since 3+3=6 > 5. *(Explained in "7. Quorums".)*

**"At least as up-to-date"** — Raft's voting rule: a candidate's log must be as complete as the voter's. The overlapping node holds the entry, so it won't vote for anyone lacking it, and the new leader must have it.

**Safety guarantee** — A committed entry is never lost, even if the leader crashes right after committing.

</details>

Yes, the committed entry survives. The entry was committed because 3 of 5 nodes wrote it to their logs. To elect a new leader, a candidate needs a majority (3 of 5 votes). Any majority of 3 must include at least 1 of the 3 nodes that have the committed entry (quorum intersection). That node's log is "at least as up-to-date" as any voter's → it will win the election (or the candidate already has the entry). The new leader will have the committed entry. **Committed entries in Raft are never lost** — this is Raft's fundamental safety guarantee.

### Exercise 8

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**7-node cluster; majority 4** — Majority = ⌊7/2⌋ + 1 = 3 + 1 = 4 (⌊ ⌋ rounds down). *(Explained in "7. Quorums — The Mathematics of Distributed Agreement".)*

**Partition `{4-node}` vs `{3-node}`** — The 4-node side holds a majority (4 ≥ 4) so it can elect a leader and commit writes. The 3-node side (3 < 4) cannot.

**Write throughput** — Writes completed per second: 10,000/sec for the majority side; **0 writes/sec** for the minority side.

**≥ and <** — "greater than or equal to" and "less than".

**CP behaviour / read-only or error mode** — The minority side refuses writes rather than risk a conflicting history, until the network heals.

</details>

**{4-node partition}:** Has a majority of 7 (needs 4). 4 ≥ 4 → this partition can elect a leader and process writes. Write throughput: continues at 10,000/sec.

**{3-node partition}:** Needs 4 of 7 for a majority. 3 < 4 → cannot elect a leader → refuses all writes (CP behavior). Write throughput: **0 writes/sec**. This partition enters a read-only or error mode until the partition heals.

### Exercise 9

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cassandra, QUORUM, RF** — Cassandra is a distributed database; RF=3 means 3 copies of each item; QUORUM means 2 of those 3 must answer. *(Explained in "2. Why CAP Is Misapplied" and "How Cassandra Handles a Node Failure (AP Trade-off)".)*

**`W + R > RF`** — Written copies plus read copies exceed total copies, so they must overlap: 2 + 2 = 4 > 3 ✓ (the check mark means "verified").

**Isolating 4 of 9 nodes** — 5 nodes remain reachable. Each key lives on 3 specific nodes, so success depends on whether at least 2 of *that key's* 3 replicas are on the reachable side.

**Per-key behaviour** — Unlike Raft, which has one global group of nodes, Cassandra decides separately for each key.

**`≥`/`>`, `✓`** — Greater-or-equal, greater-than, checkmark.

</details>

**W + R > RF:** 2 + 2 = 4 > 3 ✓ → QUORUM is consistent under normal operation.

**Under partition isolating 4 nodes:** 9 - 4 = 5 nodes available. RF=3 replicas. With QUORUM (W=2), can we write? Need to write to 2 of the 3 replicas for a given key. If both replicas are in the available 5-node partition → write succeeds. If 2 of 3 replicas are in the isolated partition → write fails. For most keys: 2 replicas in available partition → writes succeed. **QUORUM reads:** same logic — reads contact 2 of 3 replicas → succeed if 2 are in available partition. Cassandra's QUORUM is not the same as Raft — it is per-key, and whether it succeeds depends on which nodes hold which replicas.

---

## Interview Questions

### Beginner

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interview questions** — Questions companies ask when hiring engineers. Use them to test yourself.

**CAP theorem** — During a network split a distributed system can't be both fully consistent and fully available. *(Explained in "1. The CAP Theorem — Precisely".)*

**Consistency vs availability** — Consistency = readers see the latest data; availability = every request gets a (non-error) answer.

**Raft leader crash** — The followers' timers fire, one becomes candidate and wins a majority vote, then continues the log; committed entries are safe. *(Explained in "6. Raft — Consensus by Understanding".)*

</details>

- What is the CAP theorem?
- What is the difference between consistency and availability in the context of distributed systems?
- What happens if a Raft leader crashes?

### Senior

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Senior** — An experienced engineer level (several years' experience). Questions are deeper.

**Raft leader election and single leader** — Followers whose timer expires become candidates; one vote per node per term, and a majority is needed, so two leaders in one term are impossible. *(Explained in "6. Raft — Consensus by Understanding".)*

**Linearizability vs eventual consistency** — One-copy behaviour (e.g. a bank balance, a lock) vs copies that converge later (e.g. DNS, a "likes" counter). *(Explained in "Importance" and "4. Consistency Models".)*

**2-phase commit and its blocking failure mode** — A coordinator asks participants to prepare, then commit; if the coordinator crashes in between, participants hold locks and wait. *(Explained in "8. Distributed Transactions and Two-Phase Commit".)*

**Cassandra QUORUM vs ONE** — QUORUM needs a majority of replicas (consistent, slower); ONE needs just one (fast, may be stale). *(Explained in "2. Why CAP Is Misapplied".)*

</details>

- Explain Raft leader election. How does it guarantee only one leader at a time?
- What is the difference between linearizability and eventual consistency? Give a real-world example of each.
- What is 2-phase commit and what is its blocking failure mode?
- How does Cassandra achieve consistency with QUORUM vs ONE?

### Staff

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Staff** — A level above Senior, an engineer who leads work across several teams.

**Network partition in a 3-node Raft cluster** — The side with 2 nodes (a majority) can elect a leader and serve writes; the 1-node side cannot. *(Raft: "6. Raft — Consensus by Understanding".)*

**Quorum intersection property** — Any two majorities share a node, so decisions can't contradict each other; the shared node carries committed entries forward. *(Explained in "7. Quorums — The Mathematics of Distributed Agreement".)*

**PACELC** — CAP extended: during Partition choose Availability or Consistency; Else choose Latency or Consistency. More useful than CAP alone because it also covers normal operation. *(Explained in "3. PACELC — A More Useful Model".)*

**Saga vs 2PC** — Saga: a chain of local steps with compensations (non-blocking, eventually consistent). 2PC: all-or-nothing with locks (blocking). Choose Saga for long business processes, 2PC when strict atomicity is essential and the participants are few and reliable. *(Explained in "8. Distributed Transactions and Two-Phase Commit".)*

</details>

- Walk through what happens during a network partition in a 3-node Raft cluster. Which side can serve writes? Why?
- Explain the quorum intersection property and why it is central to consensus safety.
- What is the PACELC model and why is it more useful than CAP alone?
- Compare Saga and 2PC for distributed transactions. When would you choose each?

### Principal

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal** — The most senior individual-contributor level. *(Explained in "Importance" above.)*

**Global payment system; 1M transactions/second; 3 datacenters** — "1M" = one million. Transactions per second measures load. A datacenter is a building of servers; three in different regions. Cross-datacenter coordination costs tens of milliseconds, since messages must travel far. *(Datacenter and RTT explained in "Consistency Level vs Latency in Cassandra".)*

**Consistency guarantee per operation** — Different actions need different strictness (a balance debit needs strong; a "recent activity" list can be weaker).

**Kafka at-least-once** — Kafka delivers every message *at least* once, possibly more, if a failure causes a retry. So consumers can see duplicates. *Consumer* = a program that reads messages. *(Kafka explained in "Learning Objectives".)*

**DynamoDB `ONE`** — Writing with a minimal consistency setting; a duplicate check may miss existing data. (The text says DynamoDB; `ONE` is strictly a Cassandra term.)

**Duplicate charge pipeline** — Trace every step (producer retries, consumer re-reads, stale idempotency checks) where the same payment could be processed twice. Prevent with *idempotency keys*: a unique ID per payment so the second attempt is recognized and ignored.

**Redis lock with 30-second TTL** — TTL (Time To Live) is the lock's automatic expiry. If the holder pauses longer than 30 s, the lock expires, a second worker takes it, and both run. Redesign with etcd (Raft-based) plus **fencing tokens**. *(Explained in "Architecture Smells".)*

**Order processing / concurrent processing** — Preventing two workers from handling the same customer order at once.

</details>

- Design the consistency architecture for a global payment system that processes 1M transactions/second across 3 datacenters. What consistency guarantee does each operation require? What is the latency cost of that guarantee cross-datacenter?
- A customer reports that they were charged twice for one purchase. Your payment service uses Kafka (at-least-once) → consumer writes to DynamoDB (consistency level: ONE). Walk through every place in the pipeline where a duplicate could have been introduced and how you would prevent each.
- Your company wants to use distributed locks to prevent concurrent processing of the same order. The team proposes implementing this in Redis with a 30-second TTL. What are the failure modes? How would you redesign it using etcd with fencing tokens?

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block is a recap: each item points back to its full explanation.

**Global shared memory / global clock / instantaneous message delivery** — Things a single computer has but a group of computers lacks: one memory everyone sees, one clock everyone trusts, and messages that arrive immediately. *(Explained in "Mental Model".)*

**Fundamental trade-offs** — Compromises forced by physics and logic, not by poor engineering.

**CAP Theorem** — Under a partition, choose consistency (CP: refuse requests) or availability (AP: serve possibly stale data). CA is not viable for distributed systems. *(Explained in "1. The CAP Theorem — Precisely".)*

**PACELC** — Even without partitions, consistency costs latency; linearizability is never free. *(Explained in "3. PACELC".)*

**Consistency spectrum** — Linearizability → Serializability → Causal Consistency → Read-Your-Writes → Eventual Consistency: progressively weaker, cheaper, more available. *(Explained in "4. Consistency Models".)*

**Consensus; FLP; partially synchronous** — Agreement on one value despite failures; FLP proves it's impossible in a fully asynchronous system; Raft and Paxos work in the realistic "mostly well-behaved" setting. *(Explained in "5. The Consensus Problem".)*

**Raft** — Leader election by majority vote with a log-recency check (safety) plus randomized timeouts (so elections eventually succeed: *liveness* means "something good eventually happens"). Log replication via majority acknowledgement. Committed entries are never lost. *(Explained in "6. Raft".)*

**Quorums; `W + R > N`; `⌊N/2⌋ + 1`; quorum intersection** — Overlapping groups guarantee that readers meet the latest write, and that new leaders have all committed entries. *(Explained in "7. Quorums".)*

**2PC** — Atomic commit across nodes, but blocking; needs a highly available coordinator (with consensus). **Saga** — Compensating transactions; not ACID but scalable and failure-tolerant. *(Explained in "8. Distributed Transactions and Two-Phase Commit".)*

</details>

Distributed systems cannot have global shared memory, a global clock, or instantaneous message delivery. These constraints create fundamental trade-offs that no engineering effort can eliminate:

- **CAP Theorem:** Under network partition, choose between Consistency (CP: refuse requests) or Availability (AP: serve potentially stale data). CA is not a viable distributed option.
- **PACELC:** Even without partitions, consistency costs latency. There is no free linearizability.
- **Consistency spectrum:** Linearizability → Serializability → Causal Consistency → Read-Your-Writes → Eventual Consistency. Each is progressively weaker, cheaper, and more available.
- **Consensus:** The mechanism by which distributed nodes agree on a single value. FLP proves it's impossible in fully async systems; Raft and Paxos solve it in practical partially-synchronous systems.
- **Raft:** Leader election via majority vote with log-recency check (safety) + randomized timeouts (liveness). Log replication via majority quorum. Committed entries are never lost, even across leader changes.
- **Quorums:** W + R > N guarantees consistency. Majority quorum (⌊N/2⌋ + 1) is the minimum for consensus. Quorum intersection ensures committed writes survive leader changes.
- **2PC:** Achieves distributed atomic commit but is blocking. Requires consensus on the coordinator for HA.
- **Saga:** Eventual atomicity via compensating transactions. Not ACID but tolerant of failures and scalable.

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Checklist (✅)** — A self-test list. Each ✅ is something you should be able to explain in your own words.

**Real CAP choice: CP vs AP** — The theorem is not "pick two of three": the real decision is what to do during a partition. *(Explained in "1. The CAP Theorem — Precisely".)*

**Linearizability vs serializability** — One-copy single operations in real time vs transactions appearing sequential. *(Explained in "4. Consistency Models".)*

**Raft election, replication, committed entries never lost** — Majority voting, copying logs, and the intersection argument. *(Explained in "6. Raft".)*

**Quorum intersection and safety** — Any two majorities share a node, so a new leader has every committed entry. *(Explained in "7. Quorums".)*

**Distributed locks need CP systems; fencing tokens still needed** — Use etcd (Raft) rather than Redis; even then add increasing tokens because a slow holder may not realize its lease expired. *(Explained in "Architecture Smells".)*

**Eventual consistency is "converges, window is the risk"** — Not random errors: the risk is the length of the disagreement window. *(Explained in "Common Beginner Mistakes".)*

**2PC vs Saga** — Blocking atomic commit versus compensating steps. *(Explained in "8. Distributed Transactions and Two-Phase Commit".)*

</details>

- ✅ Why the real CAP choice is CP vs AP (not "pick two from three")
- ✅ The precise definition of linearizability and how it differs from serializability
- ✅ Raft leader election, log replication, and why committed entries are never lost
- ✅ How quorum intersection guarantees Raft's safety
- ✅ Why distributed locks must use CP systems (etcd, not Redis) and why fencing tokens are still needed
- ✅ Why eventual consistency is not "sometimes wrong" — it's "converges, window is the risk"
- ✅ When to use 2PC vs Saga for distributed transactions

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter 9 — Distributed Systems Failure Modes** — The next lesson, applying this chapter's theory to real breakages.

**Failure modes** — Specific ways things break and what happens. *(Explained in "Importance" above.)*

**Partial failure** — Some parts of a system fail while others keep working. Harder than total failure, because you must handle a mix.

**Cascading failure** — One failure overloads or breaks other parts, which break more, like falling dominoes.

**Timeout misconfiguration** — Wrong waiting limits: too short causes false alarms; too long makes the system hang.

**Thundering herd** — Many clients all retry or request the same thing at the same instant (e.g. after a cache expires) and swamp a server, like everyone rushing through a door when it opens.

**Degrade gracefully** — Keep working in a reduced way (fewer features, slower) rather than collapsing completely.

**Theory meets the 3 AM production incident** — A phrase meaning real failures happen at inconvenient times and you need these ideas to respond calmly. *(Production explained in "Production Considerations".)*

</details>

**Chapter 9 — Distributed Systems Failure Modes.** You now have the theoretical foundation — CAP, consistency models, consensus. The next chapter applies this theory to real failure modes: partial failures, cascading failures, timeout misconfiguration, thundering herds, and how to build systems that degrade gracefully rather than fail catastrophically. This is where theory meets the 3 AM production incident.
