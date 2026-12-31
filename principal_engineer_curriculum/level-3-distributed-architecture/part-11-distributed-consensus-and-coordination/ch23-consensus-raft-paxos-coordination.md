# Chapter 23 — Advanced Consensus: Raft, Paxos, and Distributed Coordination

## Difficulty

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson of this curriculum (a *curriculum* is a planned sequence of lessons). This is Chapter 23. It builds on earlier chapters, but the boxes here re-explain every term so you can read it on its own.

**Difficulty label** — A rating of how hard the material is. It tells you how slowly to read, not whether you are "smart enough".

**Expert** — A level of skill: someone who has worked with a topic for years and knows its sharp edges, not just the basics.

**Principal (Engineer)** — One of the most senior roles in a software company. A Principal Engineer is expected to design large systems, spot problems before they happen, and guide many teams. "Expert → Principal" means: this chapter is hard, and aimed at people growing toward that level.

**Arrow notation (→)** — Here the arrow just means "going up to" — a range from one level to another. (In code and diagrams, arrows usually mean "points to", "sends to" or "becomes".)

**Software engineer / engineering** — A person who designs, writes and maintains the programs (sets of instructions for computers) that run apps and websites. "Engineering" is the craft of doing that carefully and reliably.

</details>

Expert → Principal

## Importance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Computer / machine / server** — A *computer* stores information and follows precise instructions. Engineers often call one computer a *machine*. A *server* is a computer whose job is to answer requests from other computers (for example, the computer that sends you a web page).
- *Analogy:* a server is like a restaurant kitchen that waits for orders and sends out dishes.

**Program / software** — *Software* is the instructions that tell a computer what to do. A *program* is one specific piece of software, such as a web browser or a database.

**Network** — A set of computers connected (by cables, fibre optics or Wi-Fi) so they can send each other messages. The Internet is a giant network of networks.
- *Analogy:* a postal service between houses — letters take time, can arrive late, out of order, or never.

**Node** — One participating computer (or one running program on a computer) in a group of cooperating computers. This chapter says "node" constantly; just read it as "one member of the group".

**Cluster** — A group of nodes working together as a team, usually presented to the outside world as one service.
- *Example:* a "3-node cluster" is three computers cooperating.

**Distributed system** — A system built from many computers that cooperate over a network to behave like one service. Netflix, Google Search and your bank's app are distributed systems.
- *Why it matters:* the whole chapter is about making several computers agree even though they can fail and messages can get lost.

**Failure / crash / fault** — A *crash* is when a computer or program suddenly stops working (power loss, bug, hardware fault). A *failure* or *fault* is any such thing going wrong. In large systems failures are normal and constant, not rare.

**High availability (HA)** — Designing a service so it keeps working even when some parts break. "Highly available" is measured as the percentage of time the service works, e.g. 99.99% means roughly 52 minutes of downtime per year.
- *Analogy:* a hospital with backup generators.

**Infrastructure** — The foundational services and machines that other software is built on top of (storage, networking, coordination). Users never see it, but everything depends on it.
- *Analogy:* the plumbing and electrical wiring of a building.

**Algorithm / protocol** — An *algorithm* is a precise step-by-step recipe for solving a problem. A *protocol* is a recipe for how several computers talk to each other: who says what, in which order, and what to do on each reply.
- *Analogy:* a protocol is like radio etiquette ("over", "roger", "say again").

**Consensus (algorithm)** — A protocol that lets several computers agree on one value or decision (e.g. "who is the boss right now?", "which update came first?") even when some crash and messages go missing. This chapter's subject. Examples are Raft and Paxos.
- *Analogy:* a jury that must reach one verdict even if a few jurors can't attend.

**Leader (election)** — Many clusters pick one node to be the *leader* that makes decisions, while the others are *followers*. A *leader election* is the vote that chooses it, and a new election happens when the leader dies.
- *Analogy:* a group project where one person is chosen as coordinator; if they disappear, the group picks another.

**Authoritative** — Having the final say. An "authoritative leader" is the one whose decisions everyone accepts.

**Key-value store / update** — A *key-value store* is a simple database where you save a value under a name (key) and look it up later, e.g. key `balance_alice` → value `100`. An *update* changes a stored value.
- *Example:* `x = 5` stores the value 5 under the key `x`.

**Linearizable / linearizability** — A strong promise about correctness: every operation appears to happen instantly at one single moment, and everyone sees the operations in the same single order, as if there were only one copy of the data. After a write finishes, any later read must see it.
- *Analogy:* a single-clerk bank counter: once the clerk says "deposited", nobody can be told the old balance afterwards.

**Distributed transaction** — A *transaction* is a group of changes that must all happen or none happen ("take $50 from Alice AND give $50 to Bob"). A *distributed* transaction does this when the data lives on different computers, which is much harder.

**Database shard** — A *database* is organised, durable storage of data. A *shard* is one slice of a big database stored on its own set of machines (e.g. customers A–M on one shard, N–Z on another), so no single machine holds everything.

**Atomic** — "All or nothing, in one indivisible step." An atomic update cannot be seen half-done.
- *Analogy:* a light switch: it is on or off, never half-way.

**Cluster state** — The facts the whole cluster must agree on at a given moment: who is leader, which machines are members, which settings apply.

**Coordination engine / etcd / Consul / ZooKeeper** — Software whose job is to keep a small amount of important shared data (configuration, "who is leader", locks) consistent across a cluster using a consensus protocol. *etcd* (used by Kubernetes, the system that manages thousands of programs across machines), *Consul* (by HashiCorp) and *Apache ZooKeeper* (used by Kafka and Hadoop for years) are the best-known ones.

**CockroachDB / Spanner / TiDB** — Large "distributed SQL" databases (SQL is the standard language for talking to databases). They split data into pieces and use consensus on every piece so the data survives machine failures. *Spanner* is Google's, *CockroachDB* and *TiDB* are open source.

**Mechanical sympathy** — Understanding how something works inside well enough that you can feel what it will do under stress (a term borrowed from race-car driving).

**FLP impossibility theorem** — A famous mathematical proof (named after Fischer, Lynch and Paterson, 1985) showing no consensus algorithm can be perfectly guaranteed to both stay correct and always finish when the network has no timing guarantees and even one computer might crash. Explained in detail in section "1. Theoretical Foundations" below.

**Raft** — A well-known consensus protocol designed to be easy to understand. It is the main topic of this chapter.

**Safety invariant** — An *invariant* is a rule that must be true at all times. A *safety* invariant says "something bad never happens" (e.g. "two leaders never exist in the same term"). Raft has five.

**Asynchronous network** — A network with no promise about how long a message takes. It may arrive in 1 millisecond or after a very long delay, and you can't tell "slow" apart from "lost".

**Multi-Paxos** — An older consensus protocol (Paxos is from 1998), harder to understand than Raft, extended to agree on a whole sequence of decisions. Covered in section 7.

**Round-trip** — One message going to another computer and its reply coming back. Round-trips cost real time because of network distance (e.g. about 1 ms inside a data centre, 100 ms across oceans).

**Steady state** — The normal operating mode, when nothing special (like a leader election) is going on.

**Distributed lock** — A "lock" lets only one worker at a time do something (like one person in a bathroom). A *distributed* lock does this across many computers.

**Fencing token** — A number handed out with each lock that keeps increasing. A storage system uses it to reject writes from an old lock holder who doesn't realise it lost the lock. Explained in section 9.

**Network partition** — A network failure that splits a cluster into groups that cannot talk to each other, though each group's machines are still running. *Asymmetric* means the failure is one-directional or uneven (A can hear B, but B cannot hear A).

**Stale (read)** — Out-of-date. A *stale read* returns an old value after a newer one has already been written.

**Leader reads** — Reading data directly from the leader node. They can become "stale" if that node no longer is the real leader.

**Clock drift** — A computer's clock slowly running faster or slower than real time. Two machines' clocks always disagree by a little.

**Lease** — A permission that is valid only for a limited time (like a library book loan). When the time runs out, the permission disappears unless renewed.

**State corruption / "corrupt state"** — Data ending up wrong or contradictory (e.g. two different balances for one account).

</details>

**Must Know** — Distributed consensus is the foundational bedrock upon which all modern high-availability infrastructure is constructed. Without consensus algorithms, distributed systems cannot elect authoritative leaders, commit linearizable key-value updates, coordinate distributed transactions across database shards, or maintain atomic cluster state. Distributed coordination engines like etcd, Consul, and ZooKeeper, as well as distributed databases like CockroachDB, Spanner, and TiDB, are direct implementations of consensus protocols. A Principal Engineer must possess mechanical sympathy for consensus: understanding why the FLP impossibility theorem limits what is achievable, how Raft enforces five core safety invariants across asynchronous networks, how Multi-Paxos optimizes round-trips in the steady state, why distributed locks without fencing tokens are dangerous, and how real-world edge cases (asymmetric network partitions, stale leader reads, and clock drift on leases) can corrupt state if not defended against.

## Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prerequisites** — Things you should know before starting. The list below points at other chapters; the boxes in this chapter re-explain the needed ideas, so you can still follow along.

**Consistency** — Whether all copies of data (and all users) see the same, correct information. *Strong* consistency means everyone sees the same latest value; *weak* means some may briefly see old values.

**Consensus** — A way for several computers to agree on a single value even when some fail. *(explained fully in "Importance" above)*

**CAP theorem** — A rule about distributed data: when a network partition happens, a system can keep either *Consistency* (answers are always correct, even if it must refuse some requests) or *Availability* (it always answers, even if the answer might be out of date) — but not both. "Trade-off" means exactly this kind of unavoidable choice.

**Linearizability** — The strongest form of consistency: everything behaves as if there were one copy and each operation took effect instantly. *(see "Importance")*

**Paxos** — The classic consensus protocol, from Leslie Lamport (1998). "Paxos basics" means the two-phase idea of proposing a value and getting a majority to accept it. Covered in section 7.

**Failure modes** — The different ways a system can break (crash, slow, lost messages, wrong answers) and what each one looks like.

**Asynchronous network assumptions** — Planning for a network with no guaranteed delay. *(see "Importance")*

**Network partition** — A split of the cluster into groups that cannot talk to each other. *(see "Importance")*

**Crash-recovery model** — A way of reasoning in which a computer may crash and later restart, and then remembers only what it wrote to disk (everything in memory is lost). *Disk* is long-term storage that survives power loss.

**Kubernetes (K8s)** — Popular software that runs and manages many "containers" (packaged programs) across a fleet of machines. It stores all of its cluster facts in etcd.

**Control plane** — The "management brain" part of a system that decides what should run where, as opposed to the "data plane" that does the actual work.
- *Analogy:* air-traffic control versus the planes.

**etcd architecture / quorum mechanics** — How etcd arranges its nodes and how many of them must agree before it accepts a change. That required group is a *quorum*: more than half of the nodes (2 of 3, 3 of 5). Requiring more than half means two different quorums always share at least one node, which is what stops two conflicting decisions. Fully explained in "Mental Model" below.

**Dual-write problem** — The bug that happens when an application must update two separate systems (say a database and a message queue) and one update succeeds while the other fails, leaving them inconsistent.

**Atomic commit** — Making changes on several machines either all take effect or all be cancelled.

**Fencing token** — An always-increasing number that lets a storage system reject stale lock holders. *(see "Importance")*

</details>

- Chapter 08 — Consistency, Consensus, and CAP (Linearizability, Paxos basics, CAP theorem trade-offs)
- Chapter 09 — Distributed Systems Failure Modes (Asynchronous network assumptions, network partitions, crash-recovery model)
- Chapter 16 — Kubernetes: Orchestration at Scale (etcd architecture, quorum mechanics, control plane failure modes)
- Chapter 20 — Distributed Transactions and Idempotency (Dual-write problem, atomic commits, fencing tokens)

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Learning objective** — A statement of what you will be able to do after finishing. Treat the list as a checklist.

**Consensus problem (formal)** — A precise mathematical statement of the agreement task: several nodes each propose a value; they must all decide on the same one, the chosen value must have been proposed by someone, and every working node must eventually decide. *(consensus defined in "Importance")*

**Fischer-Lynch-Paterson (FLP) impossibility theorem** — The 1985 proof that in a network with unbounded delays, no deterministic algorithm can guarantee agreement (always correct) *and* termination (always finishes) if one machine might crash. *(see "Importance"; details in section 1)*
- *Analogy:* if you can't tell whether a friend is late or has vanished, you can never be 100% sure when to stop waiting.

**Asynchronous** — With no promised time limits on message delivery. *(see "Importance")*

**Raft Consensus Protocol** — A consensus protocol designed to be understandable, split into leader election, log replication and safety rules. *(see "Importance")*

**"Down to the wire"** — Slang for "in complete detail, including the exact messages sent over the network".

**Term (Raft)** — A numbered period of leadership: term 1, term 2, term 3 … Each term has at most one leader. It works like a counter that only goes up.

**Logical clock** — A counter used instead of the real time to order events. Real clocks on different computers disagree, but a counter that every node updates to the highest value it sees gives a consistent way to say "this is newer than that".
- *Analogy:* the issue number of a magazine: "Issue 7" is newer than "Issue 6" no matter what date the reader's calendar says.

**Randomized election timeout** — Each follower waits a random amount of time (say 150–300 ms) without hearing from the leader before starting an election. Randomness makes it unlikely two nodes start at once.

**Split vote** — An election where the votes are divided so nobody gets a majority; the election has to be repeated.

**Mitigation** — A measure that reduces a problem.

**RPC (Remote Procedure Call)** — Asking another computer to run a named function and send back the result, as if calling a function in your own program.
- *Example:* `RequestVote(term=3)` means "node, please run your vote-handling function with these inputs and reply".

**`RequestVote` RPC** — The message a candidate sends to ask other nodes for their vote.

**`AppendEntries` RPC** — The message a leader sends to followers to give them new log entries; when it carries no entries it is a *heartbeat*, a "still alive" signal.

**Specification** — The precise written description of what a message or behaviour must look like.

**Safety invariants** — Rules that must always hold. *(see "Importance")* The five Raft ones are listed with meaning in section 6; here is a one-line gloss of each:
- **Election Safety:** at most one leader per term.
- **Leader Append-Only:** a leader only adds to its own record, never edits or deletes it.
- **Log Matching:** if two records agree at one position, they agree on everything before it.
- **Leader Completeness:** a new leader always already has everything that was officially committed.
- **State Machine Safety:** no two nodes ever apply different commands at the same position.

**Log** — An ordered, append-only list of entries (like a ship's logbook or a bank's transaction journal). Each entry has a position number (index).

**"Figure 8" commitment rule** — A subtle rule named after the 8th figure of the Raft paper about when a leader may declare entries from earlier terms "committed". Section 5.

**Commit / committed** — An entry is *committed* when the cluster has made it permanent: it is stored on enough nodes that it can never be lost or undone.

**Cluster membership change** — Adding or removing nodes from a running cluster. *Single-Server* changes add/remove one node at a time; *Joint Consensus* is Raft's method of switching between two configurations safely by temporarily requiring agreement from both.

**Log compaction / snapshot** — A log that grows forever would fill the disk, so the system occasionally saves a *snapshot* (a photograph of the current state) and throws away the old log entries it covers. That shrinking is *compaction*.
- *Analogy:* instead of keeping every receipt, keep a statement of your current balance.

**`InstallSnapshot` RPC** — The message the leader uses to send a snapshot to a follower that is so far behind that the leader has already deleted the entries it needs.

**Multi-Paxos / Proposer / Acceptor / Learner** — In Paxos, *proposers* suggest values, *acceptors* vote on them, *learners* find out the result. In real systems one node often plays all three roles.

**Phase 1 (Prepare/Promise) and Phase 2 (Accept/Accepted)** — The two stages of Paxos. Phase 1: a proposer asks acceptors to promise to ignore older proposals. Phase 2: it asks them to accept a specific value.

**Quorum / majority** — More than half of the nodes (3 of 5, 2 of 3). Any two majorities share at least one member.

**Intersection principle (set notation)** — In the formula, `Q_prepare ∩ Q_accept ≠ ∅`, *Q* is a group of nodes (a quorum), **∩** means "the members that two groups have in common" (the *intersection*), **≠** means "is not equal to" and **∅** is the empty set (no members). So the formula says: the two groups always share at least one node. The dollar signs (`$…$`) are only a typesetting marker for formulas.
- *Example:* {1,2,3} ∩ {3,4,5} = {3}.

**Steady-state optimization / round-trip** — Skipping Phase 1 once a stable leader exists so each write needs only a single message exchange.

**ZAB (ZooKeeper Atomic Broadcast)** — ZooKeeper's own consensus-like protocol.

**Trade-off** — A situation where improving one property (e.g. speed) costs you another (e.g. simplicity). Engineers compare options across such dimensions.

**Performance / operational complexity** — *Performance* is how fast and how much work the system does. *Operational complexity* is how hard it is for humans to run, monitor and repair it.

**Linearizability under partitions / naive leader reads** — A "naive" read just asks the leader's local copy. Section 8 shows that this can return old data.

**ReadIndex / LeaseRead** — Two safe ways to read from a leader. *ReadIndex* first checks with a majority that the leader is still the leader. *LeaseRead* trusts a time-limited permission. Section 8.

**Heartbeat** — A small periodic "I'm alive" message. A *heartbeat round-trip* is sending one and getting replies.

**Clock drift** — A clock running slightly too fast or slow. *(see "Importance")*

**Garbage collection (GC) pause** — Many programming languages (Java, Go, Python…) automatically free memory the program no longer needs; this "garbage collector" occasionally freezes the whole program for milliseconds or even seconds while it works.
- *Why it matters:* a frozen program can't know time has passed, which breaks locks (section 9).

**Thread stall** — A *thread* is one stream of work inside a program; a stall is when it stops making progress for a while.

**Storage-level validation** — Having the storage system itself (not just the client) check a rule, such as "reject tokens older than the newest I've seen".

**Monotonic** — Only ever going up (or only ever forward), never back. A *monotonic fencing token* always increases.

**MVCC (Multi-Version Concurrency Control) revision** — Instead of overwriting data, the store keeps numbered versions; each change creates a new *revision* number, so readers can see consistent older versions.

**Lease / keep-alive** — A *lease* is a time-limited claim; a *keep-alive* is a periodic message that renews it. If keep-alives stop (because the owner died), the lease expires and everything tied to it is released.

**znode / ephemeral node / sequential node** — ZooKeeper stores data in a tree of small items called *znodes* (like files in folders). An *ephemeral* znode automatically disappears when its creator disconnects (useful for "who is alive"). A *sequential* znode gets an automatically increasing number added to its name (useful for queues and locks).

**Diagnose** — Work out the cause of a problem from its symptoms.

**Asymmetric partition / "gray failure"** — A partial, confusing failure where a node is neither fully up nor fully down (e.g. it can send but not receive). *Gray* because it is not clearly black or white. *Pre-Vote* is a Raft extension that prevents the damage; see Deep Dive.

**Disk fsync latency spike** — *fsync* is the operating-system command that forces data from memory onto the physical disk and waits until it is truly saved. *Latency* is how long something takes. A *spike* is a sudden jump. If a disk is slow, fsync blocks the program, which can stall heartbeats.

**Multi-Raft / split-brain / hotspot** — *Multi-Raft* means running many independent Raft groups, one per slice of data. *Split-brain* is two parts of a cluster both believing they are in charge. A *hotspot* is one piece of data or one node receiving a disproportionate share of traffic.

**Distributed SQL engine** — A database speaking SQL whose data and processing are spread over many machines.

</details>

By the end of this chapter you will be able to:

1. State the formal consensus problem and explain the implications of the Fischer-Lynch-Paterson (FLP) Impossibility Theorem in asynchronous networks.
2. Deconstruct the **Raft Consensus Protocol** down to the wire:
   - Term mechanics as logical clocks
   - Randomized election timeouts and split-vote mitigation
   - `RequestVote` and `AppendEntries` RPC specifications
   - The five Raft Safety Invariants (Election Safety, Leader Append-Only, Log Matching, Leader Completeness, State Machine Safety)
   - The subtle "Figure 8" commitment rule for entries from previous terms
   - Cluster membership changes (Single-Server vs. Joint Consensus)
   - Log compaction, snapshotting, and `InstallSnapshot` RPC
3. Explain **Multi-Paxos** from first principles:
   - Proposers, Acceptors, Learners
   - Phase 1 (Prepare/Promise) vs. Phase 2 (Accept/Accepted)
   - Dual-quorum intersection principle ($Q_{\text{prepare}} \cap Q_{\text{accept}} \neq \emptyset$)
   - Steady-state single round-trip optimization (bypassing Phase 1 with a stable leader)
4. Compare Raft, Multi-Paxos, and ZooKeeper Atomic Broadcast (ZAB) across performance, operational complexity, and implementation trade-offs.
5. Implement safe read operations:
   - Why naive leader reads violate linearizability under network partitions
   - ReadIndex protocol (confirming leadership via heartbeat round-trip)
   - LeaseRead protocol (time-bounded leader leases and their vulnerability to clock drift)
6. Design robust distributed coordination primitives:
   - Explain why distributed locks without fencing tokens fail under garbage collection pauses or thread stalls
   - Implement storage-level validation using monotonic fencing tokens
   - Compare etcd (MVCC revisions, leases, keep-alive) with ZooKeeper (znodes, ephemeral nodes, sequential nodes)
7. Diagnose and fix complex real-world consensus failure modes:
   - Asymmetric network partitions ("gray failure") and the Pre-Vote extension
   - Disk fsync latency spikes stalling Raft heartbeats
   - Multi-Raft split-brain and hotspot mitigation in distributed SQL engines

---

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Distributed database** — A database whose data lives on several computers instead of one, to survive failures and handle more traffic.

**Replica** — One copy of the data (or the machine holding it). "3 replicas" means three machines each hold a full copy.
- *Why it matters:* the copies must always agree; keeping them in agreement is the consensus problem.

**Account balance / ledger** — The amount of money in an account, recorded in a *ledger* (a list of transactions). Any bug that changes a balance wrongly means real lost money.

**Asynchronous network (packets, delayed, reordered, duplicated)** — Computers send data in small chunks called *packets*. In a real network packets may be *delayed* by any amount, arrive *reordered* (the second before the first) or *duplicated* (twice).
- *Analogy:* postcards sent separately from the same city may arrive in any order, and sometimes the post office delivers a copy twice.

**Leader election with a "simple majority ping"** — A naive method: nodes ping (send a "are you there?" message to) each other and, if the leader doesn't answer, pick a new one. The scenario shows why this naive method is unsafe.

**Network partition** — Part of the cluster loses contact with the rest. *(see "Importance")*

**Time out / timeout** — Giving up waiting after a set time. A node that gets no reply for, say, 200 ms *times out* and assumes the other side is dead. It might be wrong: the other side might only be slow or cut off.

**Client / request / write request** — A *client* is a program or user asking the system to do something. A *request* is that ask. A *write* request changes data (e.g. `Deduct $500 from Account 123`); a *read* request just fetches data.

**Process a write locally** — The node applies the change to its own copy without checking with the others.

**Divergent / irreconcilable logs** — *Divergent* means the copies went in different directions; *irreconcilable* means there is no automatic way to merge them back. Here, both sides recorded a different history.

**Debit / debited twice** — To *debit* an account is to subtract money. "Debited twice" means the customer was charged double.

**Split-brain** — Two parts of the cluster both think they are the leader and both accept changes, producing conflicting histories. Named by analogy with a brain whose halves act independently. "Catastrophe" means a very serious disaster.

**Eliminate mathematically** — Raft and Paxos come with proofs that split-brain cannot occur under their rules, not just tests that show it usually doesn't.

**Non-faulty node** — A node that is working correctly (not crashed).

**State machine** — A program that holds some data (its *state*) and changes it only by applying commands one at a time in a fixed order. If every replica starts equal and applies the same commands in the same order, they stay identical.
- *Example:* a bank balance: start 100; apply "deduct 30" → 70; apply "add 10" → 80. Every copy that runs the same list gets 80.

**Linear sequence of transitions** — The commands are applied in one single order, with no branching.

**Dropped (packet)** — Lost in the network and never delivered.

</details>

Consider a distributed database managing account balances across 3 replicas. Replicas communicate over an asynchronous network where packets can be delayed arbitrarily, reordered, or duplicated.

A naive engineering team implements leader election using a simple majority ping:
1. Node A believes it is leader.
2. A network partition isolates Node A from Node B and Node C.
3. Node B and Node C time out, detect that Node A is unreachable, and elect Node B as the new leader.
4. Before Node A discovers it has been partitioned away, a client sends a write request: `Deduct $500 from Account 123`.
5. Node A processes the write locally. Simultaneously, another client connects to Node B: `Deduct $500 from Account 123`. Node B and Node C process the write.
6. When the partition heals, the cluster contains two divergent, irreconcilable logs. Account 123 has been debited twice, or state has been silently overwritten.

This is a **split-brain catastrophe**.

Consensus algorithms (Raft, Paxos) were created to mathematically eliminate split-brain. They guarantee that **no matter what network packets are delayed, dropped, or duplicated, and no matter which nodes crash and recover, the state machine will execute an identical, linear sequence of transitions across all non-faulty nodes.**

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mental model** — A simplified picture in your head of how something works, good enough to predict its behaviour. This quote is the one-paragraph picture of consensus.

**Unreliable, asynchronous network of fallible machines** — Machines that may break (*fallible*) connected by a network that may lose, delay or reorder messages. *(see "Why This Matters" for those words)*

**Fault-tolerant** — Able to keep working correctly even when some components fail.
- *Analogy:* a plane that can still fly with one engine out.

**Logical state machine** — One imaginary, single machine that holds the agreed data and applies commands in a single order, even though in reality it is several machines.

**Quorum / quorum overlap** — A *quorum* is the minimum group needed to make a decision; in consensus it is a *majority*, i.e. more than half the nodes. *Overlap* means any two such groups must share at least one member. Why: with 5 nodes, two groups of 3 together contain 6 seats, but there are only 5 nodes, so at least one node sits in both.

**Cluster of size N** — *N* is just a letter standing for "the number of nodes". With N = 5 a majority is 3.

**Notation `Q₁ ∩ Q₂ ≠ ∅`** — *Q₁* and *Q₂* are two quorums (groups of nodes). **∩** = "members both groups have in common". **≠** = "is not". **∅** = "nothing / empty". Reading it aloud: "the common members of Q₁ and Q₂ are not nothing" — i.e. they overlap.

**Witness** — Here, the node that was in both majorities. It "witnessed" the earlier decision and can tell the later group about it, so the truth is carried forward in time.

**Ballot number** — In Paxos, a unique, ever-increasing number identifying one attempt to get a value chosen. Like Raft terms, it is a counter that lets nodes tell newer attempts from older ones.

**Term** — Raft's numbered leadership period. *(see "Learning Objectives")*

**Distributed logical clock** — A counter that all nodes keep updated to the highest value they have seen, so they can compare "newer vs older" without trusting real clocks.

**Deposed / obsolete leader** — A *deposed* leader has been replaced but may not know it yet; *obsolete* means out of date. Nodes reject its commands when its term number is lower than theirs.

**Commands** — Instructions sent to the state machine, such as "set x to 5".

</details>

> **Consensus is the act of transforming an unreliable, asynchronous network of fallible machines into a single, perfectly ordered, fault-tolerant logical state machine. It achieves this not by preventing failure, but through Quorum Overlap: any two majorities of a cluster of size $N$ must share at least one overlapping node ($Q_1 \cap Q_2 \neq \emptyset$). By forcing all decisions to pass through a majority, the single overlapping node acts as a witness that carries the truth from the past into the future. Terms and ballot numbers act as distributed logical clocks that allow nodes to immediately reject commands from deposed, obsolete leaders.**

---

## Intuition

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Analogy / intuition** — A comparison to something familiar that gives you a feel for an idea before the technical details. This section uses a parliament.

**Parliament = nodes** — Each member of parliament is one node of the cluster.

**Courier / letters = unreliable network** — Messages that may be delayed, lost or stolen, just like network packets.

**Quorum rule (majority)** — A law only passes if more than half of all members sign it. With 5 members that is at least 3. *(quorum defined in "Mental Model")*
- *Example of the overlap:* Law #1 signed by members {1,2,3}; Law #2 signed by {3,4,5}. Member 3 signed both and will notice if Law #2 contradicts Law #1.
- *Arithmetic:* 3 + 3 = 6, which is more than 5, so two groups of 3 cannot be completely separate.

**Commit a log entry** — Make a decision permanent. A *log entry* is one numbered record in the ordered list (log) of decisions. It is *committed* once a majority has recorded it.

**Terms / ballots (epochs)** — Numbered eras. Each era (term) has at most one Prime Minister (leader). *Epoch* is another word for "era" used in computing.

**Discard** — Ignore and throw away. A node that receives a message from an old term replies "your term has expired" and ignores the content.

**Leader (coordinator)** — The single member who proposes new laws in order so nobody argues over everything at once. *Coordinator* means "the one who organizes".

**Log index** — The position number (1, 2, 3 …) of an entry in the log.

**Sequential** — One after another in order.

**Election for Term 5** — If the leader stops communicating, the others start a new numbered term and vote for a new leader.

**Heartbeat (implied)** — The "I'm still here" messages that prove the leader is alive; silence triggers an election.

</details>

Think of consensus like a parliamentary system operating under unreliable postal mail:

**The Parliament (Nodes):**
Imagine 5 members of a parliament located in different cities. They communicate only by sending letters via courier (unreliable network). Couriers can be delayed by snowstorms, kidnapped, or take weeks to arrive.

**The Quorum Rule (Majority):**
To pass any law (commit a log entry), at least 3 members (a majority of 5) must sign the document. Why 3? Because if any 3 members pass Law #1, and later any 3 members pass Law #2, **at least one person signed both laws** ($3 + 3 = 6 > 5$). That single person knows Law #1 already exists and will prevent Law #2 from contradicting it.

**Terms / Ballots (Epochs):**
To prevent chaos where multiple people claim to be Prime Minister, each Prime Minister serves during an explicitly numbered "Term" (e.g., Term 4). If a message arrives from someone claiming to be Prime Minister in Term 3, any parliament member immediately discards it with the response: *"Your term has expired; we are currently in Term 4."*

**The Leader (Coordinator):**
Instead of having all 5 members argue over every law simultaneously, they elect one Prime Minister for that Term. The Prime Minister proposes laws in sequential order (Log Index: 1, 2, 3...). The other members simply verify the sequence and sign off. If the Prime Minister stops communicating, a new election is held for Term 5.

---

## Visual Explanation

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Diagram / ASCII art** — A picture made out of keyboard characters (`│ ─ ┌ ┐ └ ┘ ▲ ▼ ►`). Boxes are components; arrows show which way messages or data flow. Numbered labels (1., 2., 3.) show the order of steps.

**Visual explanation** — A section whose purpose is to show an idea in pictures. Its two diagrams are explained one by one in the next two boxes.

</details>

### The Raft Replicated State Machine Architecture

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture** — The overall plan of the parts of a system and how they connect.

**Client** — The program or user making requests. In the diagram, `[Client]` sends `Write: Set x = 5` — a command meaning "store the value 5 under the name x".

**Leader / Follower / Node** — A *node* is one machine. The *leader* receives client commands and organises everything; *followers* copy what the leader tells them. *(see "Importance")* In the diagram: Node 1 is the leader, Nodes 2 and 3 are followers.

**Term** — The numbered leadership era (here "Term 2"). *(see "Learning Objectives")*

**Consensus module** — The part of the program that runs the Raft rules: it tracks the term, runs elections and sends heartbeats.

**Raft log** — The ordered list of commands the node has received, each tagged with the term in which the leader created it. `[T1: x=1] [T2: x=5]` means: entry 1 created in term 1 saying "x = 1", entry 2 created in term 2 saying "x = 5".

**Uncommitted entry** — A record that has been written to the leader's log but not yet confirmed by a majority, so it might still be lost. Step 1 in the diagram: "Append uncommitted entry" (append = add at the end).

**`AppendEntries` RPC** — The message the leader sends to followers carrying new log entries. *RPC* (Remote Procedure Call) means asking another machine to run a named function. *(see "Learning Objectives")* Step 2: "Replicate" = copy to other machines.

**Acknowledge / Ack** — A reply saying "got it". Step 4: followers answer "Ack Success".

**Apply a committed entry** — Once an entry is committed, each node runs its command on its *state machine*, i.e. actually changes the data. Steps 3 and 5 in the diagram.

**State machine (e.g., KV Store)** — The component that holds the real data and executes the commands in log order. *KV* stands for *key-value*: a store of name → value pairs, here `{ x: 5 }` meaning x currently equals 5. *(state machine defined in "Why This Matters")*

**Replicated state machine** — The whole design: every node keeps the same log and runs the same commands in the same order, so all state machines stay identical.
- *Analogy:* several accountants each keep a copy of the ledger and apply the same entries in the same order; their books always match.

**Numbered flow (1-5)** — Read the diagram in this order: 1) leader appends, 2) leader sends to followers, 3) leader applies once safe, 4) followers store and ack, 5) followers apply.

</details>

```
[Client]
   │ Write: Set x = 5
   ▼
┌───────────────────────────────────────────────────────────────────┐
│ LEADER (Node 1, Term 2)                                           │
│                                                                   │
│  ┌──────────────────────┐                                         │
│  │   Consensus Module   │◀── Manages Term, Election, Heartbeats    │
│  └──────────┬───────────┘                                         │
│             │ 1. Append uncommitted entry                        │
│             ▼                                                     │
│  ┌──────────────────────┐    3. Apply committed entry             │
│  │     Raft Log         │─────────────────────────────┐           │
│  │ [T1: x=1] [T2: x=5]  │                             ▼           │
│  └──────────┬───────────┘                    ┌──────────────────┐ │
│             │                                │  State Machine   │ │
│             │ 2. AppendEntries RPC           │  (e.g., KV Store)│ │
│             │    (Replicate)                 │     { x: 5 }     │ │
│             │                                └──────────────────┘ │
└─────────────┼─────────────────────────────────────────▲───────────┘
              │                                         │
       ┌──────┴───────────────────┐                     │
       │                          │                     │ 5. Apply
       ▼ AppendEntries            ▼ AppendEntries       │
┌─────────────────────────┐  ┌─────────────────────────┐│
│ FOLLOWER (Node 2)       │  │ FOLLOWER (Node 3)       ││
│                         │  │                         ││
│ ┌─────────────────────┐ │  │ ┌─────────────────────┐ ││
│ │      Raft Log       │ │  │ │      Raft Log       │ ││
│ │ [T1: x=1] [T2: x=5] │ │  │ │ [T1: x=1] [T2: x=5] │ ││
│ └──────────┬──────────┘ │  │ └──────────┬──────────┘ ││
│            │ 4. Ack     │  │            │ 4. Ack     ││
│            ▼ Success    │  │            ▼ Success    ││
│ ┌─────────────────────┐ │  │ ┌─────────────────────┐ ││
│ │    State Machine    │ │  │ │    State Machine    │ ││
│ │       { x: 5 }      │ │  │ │       { x: 5 }      │─┘│
│ └─────────────────────┘ │  │ └─────────────────────┘  │
└─────────────────────────┘  └──────────────────────────┘
```

### The Quorum Intersection Principle

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Quorum** — A group of more than half the nodes. For N = 5 nodes, the quorum size is 3. *(explained fully in "Mental Model")*

**Cluster size N = 5** — N is the number of nodes in the cluster: five here.

**Elects Leader A in Term 1** — Quorum 1 is the set of three nodes (1, 2, 3) that voted for a leader in term 1. `VOTED` in the diagram marks who voted.

**Commits a log entry in Term 2** — Quorum 2 is a different set (3, 4, 5) that stored a new entry in term 2, making it permanent.

**Intersection** — The member(s) two groups share. Here Node 3 is in both groups. *(notation `∩` explained in "Mental Model")*

**The Witness** — Node 3. Because it voted in term 1 and also stored the entry in term 2, it holds knowledge of both. A later leader cannot overwrite a committed entry without gathering votes from a quorum, and any quorum includes at least one node that has that entry.

**Overwrite committed entries** — Replacing already-permanent records with something else. Consensus is designed so that this can never happen.

</details>

```
Cluster Size: N = 5 Nodes (Quorum size = 3)

Quorum 1 (Elects Leader A in Term 1):
  [ Node 1 ]   [ Node 2 ]   [ Node 3 ]   [ Node 4 ]   [ Node 5 ]
  (  VOTED )   (  VOTED )   (  VOTED )

Quorum 2 (Commits Log Entry in Term 2):
  [ Node 1 ]   [ Node 2 ]   [ Node 3 ]   [ Node 4 ]   [ Node 5 ]
                            (  VOTED )   (  VOTED )   (  VOTED )

                                ▲
                                │
                    [ Node 3: THE WITNESS ]
               Overlaps between Quorum 1 and Quorum 2!
        Node 3 guarantees that Term 2 leader cannot overwrite
             committed entries from Term 1 without knowing.
```

---

## Core Concepts

### 1. Theoretical Foundations: The FLP Impossibility Theorem

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Theory / theoretical foundations** — The mathematical ground rules that tell us what is possible and impossible, before we write any code.

**Theorem / proof** — A *theorem* is a statement that has been mathematically *proved* to be always true, with no exceptions.

**Impossibility theorem** — A theorem showing that something can never be done, no matter how clever you are. Knowing the limit stops engineers from wasting years on the impossible.
- *Analogy:* a proof that you cannot draw a square circle.

**Fischer, Lynch, and Paterson (FLP)** — Three researchers (Michael Fischer, Nancy Lynch, Mike Paterson) who published the theorem in 1985. The theorem is known by their initials. Their paper title is *"Impossibility of Distributed Consensus with One Unreliable Process"*.

**Process** — In theory papers, one participant in the system (roughly "one node" or "one running program"). *Unreliable process* = one that may crash.

**Distributed consensus** — Getting several computers to agree on one value. *(explained fully in the chapter's "Importance" section)*

**Distributed system** — Many computers cooperating over a network as one service.

**Protocol / deterministic protocol** — A *protocol* is a recipe of messages and replies between computers. *Deterministic* means no randomness: the same inputs and same message timing always produce the same behaviour. (This detail matters: the real-world workaround in this section is to add randomness.)

**Crash failure (unannounced)** — A machine suddenly stops forever, without telling anyone. Other machines only notice because messages stop coming.

**Purely asynchronous system** — A system where there is *no limit* on how long a message may take. A packet (small chunk of network data) might take 1 millisecond (ms, one thousandth of a second) or "10 years". This is a deliberately extreme model.
- *Why it matters:* in such a system you can never tell a *dead* node from a *very slow* one. Any wait-time you pick could be too short.

**Safety** — The guarantee that "nothing bad ever happens": all nodes agree on the same value, there is no split-brain, no two contradictory decisions are committed.
- *Analogy:* a promise "this elevator never moves with its doors open".

**Split-brain** — Two parts of a cluster both believing they are in charge and making conflicting decisions.

**Commit / contradictory commits** — To *commit* is to make a decision permanent and irreversible. Contradictory commits would mean two different values got finalised for the same decision.

**Liveness** — The guarantee that "something good eventually happens": the system keeps making progress and does not hang forever.
- *Analogy:* "the elevator always eventually arrives".
- *Why it matters:* a system could be perfectly safe by doing nothing at all, so we need liveness too. FLP says you can't be *guaranteed* both under pure asynchrony.

**Pragmatic engineering compromise** — A practical choice: give up the unreachable perfect guarantee and keep the part that matters most. Real systems keep safety absolute and let liveness depend on the network behaving reasonably.

**Network partition** — A failure where the cluster is cut into groups that cannot communicate. *(see "Importance")*

**Packet reordering** — Messages arriving in a different order than they were sent.

**Raft and Paxos** — The two best-known consensus protocols, used in real systems (explained in sections 2 and 7).

**Partial synchrony** — A middle-ground model: usually the network and machines are reasonably fast and timely, but *sometimes* they are not. "Raft relies on timing assumptions only for progress, never for correctness" means: if timing goes wrong, Raft may pause and make no progress, but it never makes a wrong decision.

**Progress vs correctness** — *Progress* = the system keeps doing useful work (liveness). *Correctness* = the answers are never wrong (safety).

**The timing inequality** — The formula
`Broadcast Time ≪ Election Timeout ≪ MTBF`
reads: the time to send a message to everyone and get replies (*broadcast time*, usually 0.5–20 ms) must be *much smaller than* (the symbol **≪** means "far less than") the *election timeout* (how long a follower waits before starting an election, e.g. 150–300 ms), which must in turn be *much smaller than* the **MTBF**.
- **MTBF (Mean Time Between Failures)** — the average time before a machine breaks, often months.
- *Example:* if messages take 5 ms and the timeout is 200 ms, a missed heartbeat is a real sign of trouble; if the timeout were 2 ms, healthy nodes would constantly be falsely declared dead.
- The `$$ … $$` around the formula is just a typesetting marker for math (LaTeX); it is not part of the maths.

**Halts writes** — Stops accepting changes. If a permanent total partition occurs (no majority can talk), Raft refuses to accept new data rather than risk two conflicting versions. That sacrifices liveness to preserve safety.

*Note:* "FLP" does not say consensus is impossible in practice; it only says *guarantees for all situations* are impossible under pure asynchrony. Raft and Paxos work well because real networks are usually well-behaved, and randomness (random timeouts) makes the unlucky cases extremely unlikely.

</details>

In 1985, Fischer, Lynch, and Paterson published their landmark paper:
> *"Impossibility of Distributed Consensus with One Unreliable Process"* (FLP Theorem).

#### The Formal Statement:
In a purely asynchronous distributed system, **no deterministic consensus protocol can guarantee both Safety and Liveness if even a single process is subject to unannounced crash failure.**

- **Asynchronous System:** Message delivery delays are unbounded (a packet can take 1 millisecond or 10 years; you cannot distinguish between a dead node and an extremely slow network).
- **Safety:** Nothing bad happens (all nodes agree on the same value, no split-brain, no contradictory commits).
- **Liveness:** Something good eventually happens (the system makes progress and does not hang indefinitely).

#### How Real-World Consensus Bypasses FLP
Because FLP proves you cannot have absolute Safety AND absolute Liveness in an asynchronous system, protocols like Raft and Paxos make a pragmatic engineering compromise:
1. **Safety is NEVER compromised.** Even under infinite message delays, network partitions, and packet reordering, Raft will **never** commit conflicting values. It will never allow split-brain.
2. **Liveness depends on Partial Synchrony.** Raft relies on timing assumptions **only for progress, never for correctness**. Specifically, Raft requires that:
   $$\text{Broadcast Time} \ll \text{Election Timeout} \ll \text{Mean Time Between Failures (MTBF)}$$
   If a network partition is total and permanent, Raft simply halts writes (sacrificing Liveness) to ensure it never corrupts state (preserving Safety).

---

### 2. The Raft Consensus Protocol — Deep Dive

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Deep dive** — A thorough, detailed look at a topic.

**Raft** — A consensus protocol created by Diego Ongaro and John Ousterhout at Stanford University and published in 2014. Their main goal was *understandability*: earlier protocols like Paxos were famously confusing, so many implementations were buggy. Raft is used in etcd, Consul, CockroachDB and TiKV.

**Paxos** — The older consensus protocol (Leslie Lamport, 1998), powerful but notoriously hard to understand and implement. *(details in section 7)*

**Decompose / sub-problem** — To split a big problem into smaller independent parts. Raft splits consensus into:
1. **Leader Election** — choosing one node to be in charge.
2. **Log Replication** — the leader copying its ordered list of commands to the others.
3. **Safety Enforcement** — rules ensuring nothing already decided can ever be undone or contradicted.

**Node / cluster** — One machine in the group / the whole group. *(see "Importance")*

**State / role (Leader, Follower, Candidate)** — At any moment each node is in exactly one of three roles:
- **Leader** — Takes every client request, copies it to followers, and sends periodic *heartbeats*. Exactly one valid leader exists per term.
- **Follower** — Passive: it only answers messages. If it hears nothing from a leader for a while (the *election timeout*) it promotes itself to candidate.
- **Candidate** — A node that is campaigning to become leader: it adds 1 to the term number, votes for itself, and asks everyone else for their vote.
- *Analogy:* a class — the teacher (leader), the students who listen (followers), and a student who stands up and says "the teacher is gone, vote for me" (candidate).

**Heartbeat** — A small periodic "I'm still the leader" message. In Raft it is an `AppendEntries` message carrying no new entries (empty *payload*; the *payload* is the actual data a message carries). Followers reset their countdown timer when it arrives, so no election starts.

**RPC (Remote Procedure Call)** — Asking another machine to run a named operation and send back the answer, as if calling a local function. `AppendEntries` and `RequestVote` are Raft's two main RPCs.

**Election timeout** — The countdown a follower runs; if it reaches zero without hearing from a leader, an election starts.

**Client request** — A command from a user's program asking the cluster to do something (like "set x = 5").

**Replicate / log entries** — *Replicate* = copy to other machines. A *log entry* is one numbered record of a command.

**State-transition diagram** — The ASCII picture shows the three states as boxes and arrows for what makes a node move between them: *Follower → Candidate* (times out, starts election); *Candidate → Leader* (gets votes from a majority); *Candidate/Leader → Follower* (discovers a leader or a higher term).

**Term** — A numbered era of leadership (1, 2, 3, …); at most one leader per term. The numbers only ever go up.

**Discretized** — Cut into separate steps. Here, time is divided into numbered terms instead of being a continuous flow.

**Arbitrarily long** — Terms have no fixed length: a term lasts as long as its leader lives, or until an election fails.

**Lamport logical clock** — A counter named after Leslie Lamport used to order events without trusting wall clocks: whenever a node sees a bigger counter in a message, it raises its own to match. Raft's terms behave this way.

**`currentTerm`** — The name of the variable in which a node stores the highest term number it has seen.

**Persistent storage / disk** — Storage that survives power loss and restarts (a hard drive or SSD), unlike memory (RAM), which is wiped. Raft writes `currentTerm` to disk so a rebooted node never forgets and mistakenly goes back to an older term.

**`term > currentTerm`, `term < currentTerm`** — Comparisons: `>` means "greater than", `<` means "less than". If a message has a *higher* term than the node's own, the node updates its number and immediately becomes a follower. If it is *lower*, the message is from an out-of-date sender and is rejected.
- *Example:* a node is in term 4 and receives a message stamped term 3: it replies "rejected, we are in term 4" and ignores it.

**Step down** — A leader or candidate giving up its role and returning to follower.

**Revert** — Go back to a previous state.

</details>

Raft was designed by Diego Ongaro and John Ousterhout at Stanford (2014) explicitly to be understandable and implementable, addressing the notorious complexity of Paxos.

Raft decomposes consensus into three independent sub-problems:
1. **Leader Election**
2. **Log Replication**
3. **Safety Enforcement**

#### Node Roles & State Transitions

At any given time, every Raft node is in one of three states:
- **Leader:** Handles all client requests, replicates log entries to followers, and sends periodic heartbeats (`AppendEntries` with empty payload) to maintain authority. Exactly one valid leader exists per term.
- **Follower:** Completely passive. Responds to incoming RPCs from leaders and candidates. Does not initiate requests. If it receives no communication within an election timeout, it transitions to Candidate.
- **Candidate:** Used during leader elections. Increments the current term, votes for itself, and broadcasts `RequestVote` RPCs to all peers.

```
                  ┌────────────────────────────────────────┐
                  │                                        │
                  │        Times out, starts election      │
                  ▼                                        │
          ┌───────────────┐                       ┌────────┴──────┐
          │   FOLLOWER    │──────────────────────►│   CANDIDATE   │
          └───────────────┘                       └───────┬───────┘
                  ▲                                       │
                  │       Discovers leader or             │ Receives votes from
                  │       higher term                     │ majority of servers
                  │                                       ▼
                  │                               ┌───────────────┐
                  └───────────────────────────────│    LEADER     │
                     Discovers server with        └───────────────┘
                     higher term
```

#### Term Mechanics as Logical Clocks
Time in Raft is discretized into arbitrarily long numerical **Terms** ($1, 2, 3...$). Terms act as Lamport logical clocks:
- Every node maintains `currentTerm` in persistent storage on disk.
- Whenever nodes communicate, they exchange their `currentTerm`.
- If a node receives an RPC with `term > currentTerm`, it **immediately updates its term to the higher value and reverts to Follower state**.
- If a Leader receives an RPC with `term > currentTerm`, it immediately steps down.
- If a Candidate or Leader receives an RPC with `term < currentTerm`, it **rejects the request immediately**.

---

### 3. Raft Leader Election

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Leader election** — The voting procedure by which the cluster chooses a new leader when there is none. *(explained in "Importance")*

**Central coordination** — A single outside authority deciding who is leader. Raft needs none: the nodes vote among themselves.

**Deadlock** — A stuck situation where nobody can move forward because everyone is waiting for the others.
- *Analogy:* two people meeting in a doorway, each politely waiting for the other to go first, forever.

**Split vote** — Votes spread over several candidates so nobody has a majority (a majority is more than half). The election fails and has to be repeated.

**Election timer / timeout** — Each follower's countdown. Reset every time a valid message from the leader arrives.

**Milliseconds (ms) and ranges like 150–300 ms** — A millisecond is one thousandth of a second. A timeout of 150–300 ms means each node waits somewhere between 0.15 and 0.3 seconds before deciding the leader is gone. The notation `[150 ms, 300 ms]` with square brackets means "any value from 150 up to 300 inclusive".

**Candidate** — The role of a node that has timed out and is asking for votes.

**`currentTerm = currentTerm + 1`** — The `=` in code means "store". This line takes the node's current term number, adds 1, and stores the result back. It means: start a new era.

**`votedFor = self`** — Records who this node voted for in this term. Here the node votes for itself. `self` means "this very node".

**Persist to disk** — Write the values to long-term storage before continuing. If the node crashed and rebooted it could otherwise vote twice in the same term, which could elect two leaders.

**`RequestVote` RPC** — The message a candidate broadcasts (sends to all) to ask for votes. *(RPC explained in section 2)*

**Protobuf / `message` / `int64` / `string` / `bool`** — The code block is written in **Protocol Buffers (protobuf)**, a Google format for describing the exact fields of a network message so different programs can read each other's data.
- `message RequestVoteArgs { ... }` defines a message type named `RequestVoteArgs` ("args" = the inputs of the call).
- `int64` = a whole number stored in 64 bits (very large, up to about 9 quintillion).
- `string` = text. `bool` = a true/false value.
- `= 1`, `= 2` … are field numbers, the ID used to label each field on the wire; they are not values.
- `//` starts a comment: text for humans, ignored by the computer.
- `candidateId` identifies who is asking; `lastLogIndex` and `lastLogTerm` describe the last entry in the candidate's log; `voteGranted` is true if the voter says yes.
- `RequestVoteReply` is the answer: the voter's term (so a stale candidate can learn it is out of date) and whether the vote was granted.

**Log / log index / last log term** — The log is each node's ordered list of commands. An *index* is the position number of an entry; each entry also records the *term* in which it was created.

**Voting rules** — A node says yes *if and only if* ("iff" = both directions, all conditions must hold):
1. `args.term >= currentTerm` — the candidate's term is not older than the node's (`>=` means "greater than or equal to"). `args.term` means "the `term` field of the request".
2. It has not already voted for someone else in this term: `votedFor == null || votedFor == args.candidateId`. `==` means "is equal to" (testing, not storing), `||` means "or", and `null` means "nobody / no value".
3. The candidate's log is at least as up to date as the voter's (next entry).

**Up-to-date log check (Leader Completeness guard)** — A voter refuses candidates whose log is behind its own, so a node missing committed entries can never become leader. How "up to date" is decided: compare the last entries' terms first (higher term wins); if equal, the longer log (higher index) wins.
- *Analogy:* choosing as team captain only someone who has read all the meeting notes the team already approved.

**Python code (the `should_grant_vote` function)** — Python is a popular, readable programming language.
- `def should_grant_vote(a, b, c, d):` defines a reusable function (a named block of instructions) with four inputs (*parameters*).
- `if condition:` runs the next lines only when the condition is true.
- `!=` means "is not equal to"; `>` and `>=` mean greater than / at least.
- `return value` hands the answer back to whoever called the function.
- Lines starting with `#` are comments.
- So the function says: if the last-entry terms differ, vote only if the candidate's is higher; otherwise vote only if the candidate's log is at least as long.
- *Example:* voter's last entry is (term 2, index 5), candidate's is (term 3, index 2): terms differ and 3 > 2, so grant the vote (a higher last term wins even though the log is shorter).

**Split-vote mitigation via randomized timeouts** — Because each node picks a random timeout, one node almost always wakes first, becomes candidate, and collects votes before the others even start. *Mitigation* = a way to reduce a problem.
- *Example from the text:* in a 4-node cluster (a majority needs 3) two simultaneous candidates each get 2 votes and fail. If timeouts are random (say 162 ms vs 240 ms), the first one finishes its election before the second wakes.

**Liveness hazard** — A danger that the system gets stuck and makes no progress (repeating failed elections forever).

**`> 99.9 %`** — "More than 99.9 percent" — i.e. failures to elect in a single round are fewer than 1 in a thousand.

*Note:* the chapter's 4-node example shows why even cluster sizes are a bad idea (see "Production Considerations"): the majority of 4 is 3, which makes split votes more likely than with 3 or 5 nodes.

</details>

How does Raft elect a leader without central coordination or split-vote deadlocks?

#### The Election Algorithm
1. A Follower's randomized election timer expires (typically randomized between **150ms and 300ms**).
2. The Follower transitions to **Candidate**:
   - `currentTerm = currentTerm + 1`
   - `votedFor = self` (votes for itself)
   - Resets election timer
   - Persists state to disk (`currentTerm`, `votedFor`)
3. Candidate broadcasts `RequestVote` RPCs to all other nodes:

```protobuf
message RequestVoteArgs {
  int64 term = 1;          // Candidate's term
  string candidateId = 2;  // Candidate's ID
  int64 lastLogIndex = 3;  // Index of candidate's last log entry
  int64 lastLogTerm = 4;   // Term of candidate's last log entry
}

message RequestVoteReply {
  int64 term = 1;          // currentTerm, for candidate to update itself
  bool voteGranted = 2;    // True means candidate received vote
}
```

#### Voting Rules (The Election Safety Guarantee)
A node grants its vote if and only if **all** of the following conditions are met:
1. `args.term >= currentTerm`
2. The node has not already voted for another candidate in this term (`votedFor == null || votedFor == args.candidateId`).
3. **The Up-to-Date Log Check (Leader Completeness Guard):**
   A voter rejects the vote if the candidate's log is less up-to-date than its own.
   Raft determines which of two logs is more up-to-date by comparing the index and term of the last entries in the logs:
   - If the last entries have **different terms**, the log with the **higher term** is more up-to-date.
   - If the last entries have the **same term**, the log that is **longer (higher index)** is more up-to-date.

```python
def should_grant_vote(voter_last_term, voter_last_index, candidate_last_term, candidate_last_index):
    # Rule 1: Higher last term wins
    if candidate_last_term != voter_last_term:
        return candidate_last_term > voter_last_term
    # Rule 2: Same last term -> longer log wins
    return candidate_last_index >= voter_last_index
```

#### Split-Vote Mitigation via Randomized Timeouts
If two Followers time out simultaneously, both become Candidates for Term 2. Each votes for itself. In a 4-node cluster, each might receive 2 votes. Neither achieves a majority ($3$).
Without randomized timeouts, both would time out simultaneously again, split the vote in Term 3, and repeat indefinitely (liveness hazard).

**Raft's solution:** Election timeouts are chosen randomly from a range (e.g., $[150\text{ms}, 300\text{ms}]$).
One candidate will invariably time out first (e.g., at 162ms vs 240ms), increment its term to 3, broadcast `RequestVote`, and collect votes from its peers before the second candidate's timer expires. Split votes are resolved within a single election cycle in $>99.9\%$ of cases.

---

### 4. Raft Log Replication & Commit Mechanics

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Log replication** — The leader copies its ordered list of commands (the *log*) onto the followers so all nodes hold the same list. *(see sections 2–3)*

**Commit mechanics** — The rules deciding when a log entry becomes permanent.

**Command** — An instruction from a client, e.g. "set x = 5".

**`AppendEntries` RPC (field by field)** — The leader's message to followers, defined in protobuf (a message-description format; `message`, `int64`, `string`, `bool` and `//` comments were explained in section 3):
- `term` — the leader's term.
- `leaderId` — who the leader is, so followers can tell confused clients where to go ("redirect").
- `prevLogIndex` — the position of the entry just *before* the new ones. `prev` = previous.
- `prevLogTerm` — the term of that previous entry. These two together are a consistency check, like saying "my last page was page 41 of edition 3 — do you have that page?".
- `repeated LogEntry entries` — the word `repeated` means "a list of zero or more"; the new entries to store. Empty list = heartbeat.
- `leaderCommit` — the highest position the leader knows is committed, so followers know how much they may safely apply.
- `AppendEntriesReply`: `success` says whether the follower accepted; `matchIndex` is an optimisation (a speed-up) reporting how far the logs match; `term` lets a stale leader learn it is outdated.

**Log Matching Property** — A guarantee with two parts: (1) if two logs have an entry with the same index and term, the entry holds the same command; (2) if so, all earlier entries are identical too. *Property* = a rule that always holds.
- *Analogy:* two people holding notebooks; if page 40 matches in both (same page number, same edition), you can be sure pages 1–39 match too.

**Inductive verification** — Checking step by step: if step *n* matches and every step before it matched, then everything up to *n* matches. Each `AppendEntries` verifies only the single previous entry, and the guarantee builds up one entry at a time.

**`nextIndex[follower]`** — A number the leader keeps per follower: the position of the next entry it plans to send. The square brackets `[follower]` mean "the value for that particular follower" (like looking up in a table).

**Decrement** — Subtract 1. When a follower rejects, the leader lowers `nextIndex` by one and retries, stepping back until it finds the point where the two logs agree.

**Conflicting entries / authoritative** — If a follower has entries that disagree with the leader's, the leader's version wins (it is *authoritative*, the final say) and the follower overwrites its own.
- *Why it's safe:* such conflicting entries were never committed, so no client was ever told they were saved.

**Committed** — An entry is committed when it has been stored on a majority of nodes by the leader of the term in which it was created. After that, Raft guarantees it is *durable* (will not be lost) and every working node will eventually execute it.

**Majority** — More than half of the nodes.

**Durable** — Safely stored so it survives crashes.

**Operational node** — A node that is up and running.

</details>

Once elected, the leader begins accepting commands from clients.

```protobuf
message AppendEntriesArgs {
  int64 term = 1;                  // Leader's term
  string leaderId = 2;             // So followers can redirect clients
  int64 prevLogIndex = 3;          // Index of log entry immediately preceding new ones
  int64 prevLogTerm = 4;           // Term of prevLogIndex entry
  repeated LogEntry entries = 5;   // Log entries to store (empty for heartbeat)
  int64 leaderCommit = 6;          // Leader's commitIndex
}

message AppendEntriesReply {
  int64 term = 1;                  // currentTerm, for leader to update itself
  bool success = 2;                // True if follower contained entry matching prevLogIndex and prevLogTerm
  int64 matchIndex = 3;            // Optimization: index of last matching entry
}
```

#### The Log Matching Property
Raft enforces a fundamental invariant:
- If two entries in different logs have the same index and term, then they store the **same command**.
- If two entries in different logs have the same index and term, then their logs are **identical in all preceding entries**.

How this is enforced:
When a leader sends an `AppendEntries` RPC, it includes `prevLogIndex` and `prevLogTerm`.
When a follower receives this:
1. It checks its own log at `prevLogIndex`.
2. If it does not find an entry with term `prevLogTerm`, it **rejects the RPC (`success = false`)**.
3. If it rejects, the leader decrements `nextIndex[follower]` for that peer and retries `AppendEntries`.
4. The leader backs up along the follower's log until it finds the point of agreement. Once the follower accepts, it overwrites any conflicting entries in its log with the leader's authoritative entries.

#### When is a Log Entry Committed?
A log entry is **committed** once it has been replicated on a **majority of nodes** by the leader of the term in which the entry was created.
Once an entry is committed, Raft guarantees it is **durable forever** and will eventually be executed by every operational node's state machine.

---

### 5. The Dangerous Edge Case: Raft Figure 8

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Edge case** — A rare, unusual situation that ordinary testing seldom triggers but that can break a system.

**Figure 8** — The 8th figure in the original Raft paper (Ongaro and Ousterhout) that illustrates this subtle trap. Engineers refer to the whole problem by that name.

**Previous term vs current term** — Each log entry is stamped with the term in which a leader created it. The problem is about entries stamped with an *older* term than the leader's present term.

**Replica / replicating** — A copy of the data on a node; copying an entry to a node.

**Counting replicas** — Counting on how many nodes an entry is stored. Normally "a majority has it" means "committed". Figure 8 shows this is *not* enough for old-term entries.

**S1 … S5 (servers)** — Five nodes named Server 1 to Server 5.

**Reading the scenario step by step** — Each square `[S1]` shows an entry and *which server* (as leader) created it, placed under its log index (position number) in the log.
- (a) S1 is leader in term 2, writes an entry at index 2, copies it to S2 only, then crashes.
- (b) S5 wins term 3 (votes from S3, S4, S5 — it can, because its log is at least as up to date as theirs), writes a *different* entry at index 2, and crashes before copying it anywhere.
- (c) S1 recovers, becomes leader in term 4, and copies its old term-2 entry to S3. Now it is on three of five nodes: a majority. It *looks* committed. But if S1 crashed now, S5 could win term 5 (its last entry has term 3, which beats the term 2 of S2/S3) and overwrite index 2 everywhere. A "committed" entry would vanish — a safety violation.
- (d) The rule: the leader must instead commit an entry of its *own current term* (term 4, index 3). Once that is on a majority, any node able to win an election must have it — and, by the Log Matching Property, everything before it, including the old entry. That is *indirect commitment*.

**Overwrite** — Replace existing data with different data.

**Log Matching Property** — If two logs share an entry at the same index and term, everything earlier is identical. *(explained fully in section 4)*

**Indirectly committed** — Committed as a side effect: once a later entry is committed, all earlier entries in that log are too.

**Invariant rule** — A rule that must always hold: *a leader commits only by counting replicas of an entry from its own current term.* In practice leaders append a small "no-op" entry (an entry that does nothing) at the start of their term so earlier entries can be committed quickly.

**Mathematically / "can lead to"** — The problem is not a hypothetical: it can really happen in the exact circumstances described.

</details>

One of the subtlest and most critical parts of the Raft specification is illustrated in **Figure 8** of Ongaro and Ousterhout's original paper:

> **A leader cannot determine commitment of an entry from a PREVIOUS term simply by counting replicas.**

```
Log Index:      1     2     3
-----------------------------
(a) Term 1:    [S1]  [S1]
    Term 2:          [S1]  (S1 is leader for Term 2, replicates index 2 to S2, then crashes)

(b) Term 3:    [S1]  [S5]  (S5 elected with votes from S3, S4, S5. Writes index 2 in Term 3, crashes)

(c) Term 4:    S1 elected leader. Replicates its Term 2 entry at index 2 to S3.
               Entry at index 2 is now on a MAJORITY (S1, S2, S3)!
               Can S1 commit entry 2? NO!
               Why? If S1 crashes, S5 can be elected leader for Term 5 (votes from S2, S3, S4)
               because S5's log [T1, T3] has last entry term 3 > S2/S3's last entry term 2.
               S5 would OVERWRITE index 2 on S1, S2, S3 with its Term 3 entry!

(d) The Rule:  S1 CANNOT commit the Term 2 entry directly.
               S1 must replicate an entry from its CURRENT term (Term 4 at index 3) to a majority.
               Once index 3 (Term 4) is committed, all previous entries (index 2) are committed
               INDIRECTLY by the Log Matching Property!
```

#### The Invariant Rule:
**Raft leaders never commit log entries from previous terms by counting replicas. Leaders only commit log entries from their current term by counting replicas.** Once an entry from the current term is committed on a majority, all prior entries are committed indirectly.

---

### 6. The Five Raft Safety Invariants

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Invariant** — A rule that is true at every moment, no matter what happens. Safety invariants are the rules that guarantee nothing bad can occur.

**Markdown table (`| ... |`)** — The text is arranged as a table of rows and columns: *Safety Invariant* (name), *Formal Definition* (precise statement), *Mechanism Enforcing It* (the part of Raft that makes it true). `:---` just left-aligns the column.

**Election Safety** — At most one leader can be elected in any given term. Enforced because each node votes at most once per term and a leader needs a *strict majority*.
- **Strict majority** — more than half. The expression `≥ ⌊N/2⌋ + 1` means: *N* is the number of nodes; `N/2` divides by two; **⌊ ⌋** (floor brackets) mean "round down to the nearest whole number"; `+ 1` adds one; `≥` means "at least". So N = 5 gives ⌊2.5⌋ + 1 = 2 + 1 = 3; N = 4 gives 2 + 1 = 3; N = 6 gives 3 + 1 = 4.
- *Why:* two different candidates cannot both get more than half of the votes, so there can never be two leaders in one term.

**Leader Append-Only** — A leader never overwrites or deletes (*truncates* = cuts off the end of) entries in its own log; it only adds to the end. Followers, in contrast, may be forced to delete conflicting entries by a leader.

**Log Matching** — If two logs have an entry with the same index and term, the logs are identical up to that index. Maintained by the `prevLogIndex`/`prevLogTerm` check in `AppendEntries`.

**Leader Completeness** — If an entry was committed in some term, every leader of any later term has it. Maintained by the vote rule that rejects candidates with a less up-to-date log.

**State Machine Safety** — If one node has applied an entry at index *i* to its state machine (actually run it on its data), no other node will ever apply a *different* entry at index *i*. It follows logically from Leader Completeness and Log Matching.
- *Analogy:* if one accountant has booked "transaction #12 = pay rent", no other accountant will ever book a different transaction #12.

**Formal definition / mechanism** — *Formal* = stated precisely. *Mechanism* = the concrete rule or code that makes it true.

**Enforce** — Make sure a rule is followed.

</details>

| Safety Invariant | Formal Definition | Mechanism Enforcing It |
| :--- | :--- | :--- |
| **Election Safety** | At most one leader can be elected in a given term. | A node votes at most once per term; elections require strict majorities ($\ge \lfloor N/2 \rfloor + 1$). |
| **Leader Append-Only** | A leader never overwrites or truncates its own log; it only appends new entries. | Leaders never delete entries from their logs; followers overwrite conflicting entries. |
| **Log Matching** | If two logs contain an entry with the same index and term, the logs are identical in all entries through the given index. | `AppendEntries` inductive verification using `prevLogIndex` and `prevLogTerm`. |
| **Leader Completeness** | If a log entry is committed in a given term, then that entry will be present in the logs of the leaders for all higher-numbered terms. | `RequestVote` up-to-date check rejects candidates whose logs lack committed entries. |
| **State Machine Safety** | If a server has applied a log entry at a given index to its state machine, no other server will ever apply a different log entry for the same index. | Follows from Leader Completeness and Log Matching invariants. |

---

### 7. Multi-Paxos: The General Consensus Framework

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Paxos** — A consensus protocol created by Leslie Lamport (first described 1989, widely published 1998) for getting a group of computers to agree on a value even when some crash. It is the ancestor of many systems (Google Chubby, Spanner). It is considered hard to understand, so Raft was designed as a simpler alternative.

**Leslie Lamport** — A computer scientist who invented Paxos and logical clocks; Turing Award winner.

**Framework** — A general structure that others build on.

**Single-Decree Paxos** — Paxos deciding exactly *one* value once (a "decree" is an official decision). Think: "what is the date of our meeting?" and nothing else.

**Multi-Paxos** — Running many copies of single-decree Paxos, one per numbered position (*slot*) in a log, so the cluster agrees on a whole ordered list of commands. This yields a replicated log, like Raft's.

**Replicated log** — An ordered list of commands copied on every node. *(see section 4)*

**Roles: Proposer / Acceptor** — A *proposer* suggests a value. *Acceptors* vote on proposals. (A *learner* just finds out the result.)

**Quorum of 3 acceptors** — The "majority" group. If there are 5 acceptors, any 3 form a quorum.

**Ballot number `n`** — A unique, increasing number identifying one proposal attempt (the Paxos twin of a Raft term). Higher ballots beat lower ones.

**Phase 1a: `Prepare(n)`** — The proposer asks acceptors: "I want to use ballot n. Promise to ignore anything older, and tell me what you've already accepted."

**Phase 1b: `Promise(n, v_max)`** — Each acceptor replies: "I promise to reject any proposal with a number below n; the highest-numbered value I have already accepted is `v_max`." (The `_max` is just part of a variable name, a convention for "the maximum one".)

**Phase 2a: `Accept(n, v)`** — The proposer sends a value `v` to be accepted. It must use `v_max` if any acceptor reported one (so it doesn't override a value that might already be chosen), else its own value.

**Phase 2b: `Accepted(n, v)`** — The acceptor says "I accept", provided it has not promised a higher ballot meanwhile.

**Committed (chosen)** — The value is final once a majority of acceptors send `Accepted`.

**Round-trip (RTT)** — A message out and its reply back. Single-Decree Paxos needs 2 round-trips (Phase 1 + Phase 2) per decision.

**Steady state** — Normal operation without leader changes.

**Stable leader / skipping Phase 1** — In Multi-Paxos, a proposer that completes Phase 1 once for all future slots becomes the *stable leader*; later writes go straight to Phase 2, needing only **1 round-trip** — the same cost as Raft's `AppendEntries`.
- *Analogy:* once you have the chairperson's authority for the whole meeting, you needn't re-ask permission before every motion.

**Log slot `i`** — Position number *i* in the log (the italic *i* is just a placeholder for "some index"). The `$i$` is math typesetting.

**Performance / latency** — How fast operations complete. Fewer round-trips = lower latency.

</details>

Before Raft, Leslie Lamport created **Paxos** (1998). While Single-Decree Paxos decides a single value, **Multi-Paxos** chains instances together to build a replicated log.

#### Single-Decree Paxos (Two Phases)

```
Proposer                    Acceptors (Quorum of 3)
   │                                   │
   │─── Phase 1a: Prepare(n) ─────────►│  (n is unique ballot number)
   │                                   │  Acceptor promises: "I will reject
   │                                   │  any proposal < n, and I return the
   │◄── Phase 1b: Promise(n, v_max) ───│  highest ballot value I've accepted so far."
   │                                   │
   │─── Phase 2a: Accept(n, v) ───────►│  (v = v_max if returned, else proposer's choice)
   │                                   │  Acceptor accepts if no promise > n was made.
   │◄── Phase 2b: Accepted(n, v) ──────│
   │                                   │
   ▼                                   ▼
[Value v is COMMITTED when a majority of Acceptors send Phase 2b Accepted]
```

#### Multi-Paxos Steady-State Optimization
In Single-Decree Paxos, committing a value requires **2 full round-trips** (Phase 1 + Phase 2).
In Multi-Paxos, once a Proposer successfully executes Phase 1 for all future log slots, it becomes the **Stable Leader**.
For all subsequent writes, **Phase 1 is completely skipped!**
- Client write arrives at Stable Leader.
- Leader directly issues Phase 2a (`Accept`) with log slot $i$.
- Acceptors respond with Phase 2b (`Accepted`).
- Value committed in **1 network round-trip** (identical performance to Raft's `AppendEntries`).

---

### 8. Linearizable Reads in Consensus Systems

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Read vs write** — A *write* changes data; a *read* fetches it. Consensus is easy to apply to writes (they go through the log), but reads need care.

**Linearizable (reads)** — Every operation appears to take effect at one instant, so after a write completes every later read — from any client — sees it. *(explained in the chapter's "Importance" section)*

**Local state machine / local read** — Each node has its own copy of the data. A *local read* means answering from that copy only, without asking anyone else.

**Partition and deposed leader** — A network partition cuts nodes into groups. The group with a majority elects a new leader (e.g. Node 3, Term 2). The old leader (Node 1), stuck with a minority, does not know it was replaced: it can't hear anyone, so it still thinks it is leader.

**Stale / obsolete value** — Out-of-date data. In the scenario Node 3 committed `x = 10` but old Node 1 still says `x = 5`.

**Heartbeats dropping** — Heartbeats sent by the old leader never arrive because of the partition.

**ReadIndex protocol** — A safe read method:
1. When a read arrives the leader notes its current `commitIndex` (the highest committed log position) as `readIndex`.
2. It sends a heartbeat to the cluster and waits for a majority to reply — proving no newer leader has taken over.
3. It waits until its state machine has *applied* (executed) all entries up to `readIndex`.
4. Then it answers from its local state machine.
- *Cost:* one network round-trip per read (or batch of reads).
- *Note:* the chapter calls the majority acknowledgement "cryptographic proof". That is loose wording: it is a logical proof from the majority's replies, not cryptography (mathematical secret codes).

**`commitIndex`** — The highest log position known to be committed.

**LeaseRead protocol** — A faster, riskier read method. After a successful heartbeat the leader holds a *lease* (a time-limited permission, say 500 ms) during which followers promise not to start an election. Inside the lease the leader answers reads from memory with *zero* network calls (answers in under a millisecond).
- *Analogy:* a library book on loan: until the due date it's yours without asking.

**Time-bounded lease** — A permission with an expiry time.

**Physical clock / clock drift** — A *physical clock* is the machine's ordinary time-of-day clock. *Clock drift* means it runs slightly fast or slow; two machines never agree perfectly.

**NTP (Network Time Protocol)** — The service that keeps computer clocks close to real time by contacting accurate time servers. It sometimes makes a sudden *jump* (a step) to correct the clock.

**Hypervisor pause** — A *hypervisor* is software that runs several "virtual machines" (software-simulated computers) on one real computer. It can freeze a virtual machine for a while (e.g. during migration), and the frozen machine does not notice time passing.

**Why LeaseRead is dangerous** — If the leader's clock is wrong, it may think its lease is still valid after the followers have already elected a new leader, and then serve stale data.

**CockroachDB / Hybrid Logical Clocks (HLC) / clock skew** — *CockroachDB* is a distributed SQL database. An *HLC* combines a physical clock with a logical counter so timestamps are close to real time yet always ordered. *Clock skew* is the difference between two machines' clocks. CockroachDB enforces a maximum allowed skew so lease reads stay safe; a node whose clock is too far off shuts itself down.

**Network round-trip** — One message out and the reply back. *(see section 7)*

</details>

Clients do not just write; they read.
If a client reads from a Raft leader, can the leader simply read its local state machine and return the value?

**NO! Doing so violates linearizability.**

#### The Network Partition Read Hazard:
1. Node 1 is Leader.
2. A network partition occurs: Node 1 is isolated with Node 2. Node 3, 4, 5 elect Node 3 as the new Leader for Term 2.
3. Node 3 commits: `Set x = 10`.
4. Client connects to Node 1 and requests: `Get x`.
5. Node 1 does not know it has been deposed (heartbeats to 3, 4, 5 simply drop).
6. If Node 1 reads from its local state machine, it returns `x = 5`.
7. The client has read a **stale, obsolete value** after a newer write was committed elsewhere.

#### Solution 1: ReadIndex Protocol (Safe, Network Round-Trip)
1. When a read request arrives, the leader records its current `commitIndex` as `readIndex`.
2. The leader sends a heartbeat (`AppendEntries` with no data) to a majority of the cluster.
3. Once a majority acknowledges the heartbeat, the leader has **cryptographic proof** that it was still the legitimate leader at the moment of the request.
4. The leader waits until its state machine has applied all entries up to `readIndex`.
5. The leader executes the read against its state machine and returns the result to the client.

#### Solution 2: LeaseRead Protocol (Sub-Millisecond, Clock-Dependent)
To avoid a network round-trip on every read:
1. When a leader successfully sends heartbeats, it acquires a **time-bounded lease** (e.g., for 500ms).
2. The followers promise not to start an election for at least 500ms.
3. During the lease duration, the leader serves reads directly from its local state machine with zero network calls.

**The Danger of LeaseRead:**
LeaseRead relies on physical clocks! If clock drift occurs (due to NTP jump or hypervisor pause), the leader may believe its lease is valid when followers have already timed out and elected a new leader. **CockroachDB uses Hybrid Logical Clocks (HLC) and bounds maximum clock skew to make lease reads safe.**

---

### 9. Distributed Locks & Fencing Tokens

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Lock / mutual exclusion** — A *lock* lets only one worker at a time use a shared resource (e.g. edit a file); others wait. *Mutual exclusion* ("mutex") is the property "never two at once".
- *Analogy:* a single-occupancy bathroom with a key.

**Distributed lock** — A lock shared between many computers, stored in a consensus store such as etcd, ZooKeeper or Consul (software that keeps small important data consistent across a cluster using consensus).

**Concurrency** — Several tasks in progress at overlapping times, so their steps may interleave unpredictably.

**TTL (Time To Live) / lease** — A *TTL* is how long something stays valid; here "TTL = 10 s" means the lock automatically expires after 10 seconds unless renewed. This ensures a crashed holder doesn't keep the lock forever. A *lease* is this kind of time-limited claim.

**GC (garbage collection) pause / stop-the-world** — Languages such as Java and Go automatically reclaim unused memory. Occasionally the program must freeze entirely — "stop the world" — for milliseconds or even seconds. *VM stall* is the same for a frozen virtual machine (software-simulated computer).
- *Why it matters:* a frozen program cannot know that time passed. When it wakes, it still thinks it holds the lock.

**Race condition** — A bug where the result depends on the unpredictable timing of events.

**Martin Kleppmann** — A researcher and author (*Designing Data-Intensive Applications*) who famously showed that lock leases alone cannot guarantee safety, by describing the scenario in the diagram.

**Reading the sequence diagram** — Vertical lines are participants ([Client 1], [Client 2], the lock service, the storage/database); time flows downward; arrows are messages (`──►` request, `◄──` reply).
1. Client 1 gets the lock (10 s).
2. Client 1 freezes for 15 s; its lease expires.
3. Client 2 gets the lock and writes safely.
4. Client 1 wakes, still believes it holds the lock, and overwrites Client 2's write: corruption.

**Storage / DB** — The place where data is finally kept (a database). *(DB = database)*

**Fencing token** — A number that grows with each lock grant (e.g. 34, then 35). Every write to storage carries the token; storage remembers the highest token seen and rejects anything lower. The lock service cannot stop a paused client, but the *storage* can refuse its late write.
- *Analogy:* numbered tickets at a deli counter — if ticket 34 shows up after 35 was already served, you turn them away.

**Monotonically increasing** — Only ever going up, never back down.

**Application layer vs storage layer** — The *application layer* is the program's own logic (can't be trusted when frozen). The *storage layer* is the database that holds the data (always awake to check).

**`Storage.write(data, token=35)`** — A function call: ask storage to save `data` and tell it the token (`token=35` is a *named argument*, a labelled input).

**`highest_seen_token`** — A variable on the storage side remembering the maximum token received.

**`$34 < 35$`** — Dollar signs are math typesetting; `34 < 35` means 34 is less than 35, so the write is stale.

**HTTP `409 Conflict`** — HTTP is the language web browsers and servers speak; every reply has a numeric *status code*. 409 means "your request conflicts with the current state" — here, a stale token.

**SQL code (PostgreSQL)** — *SQL* is the standard language for databases; *PostgreSQL* is a popular open-source database.
- `-- ...` starts a comment.
- `UPDATE customer_records` — change rows in the table `customer_records` (a *table* is a grid of rows and columns).
- `SET balance = 1500, fencing_token = 35` — set those columns to new values.
- `WHERE customer_id = 'c123' AND fencing_token < 35` — only rows matching both conditions are changed. If a newer token is already stored, no row matches and the update silently does nothing. `;` ends the statement.
- Because the database executes one statement atomically (all-or-nothing), the check-and-update cannot be interleaved with another writer.

**Atomic rejection** — The check and the refusal happen as a single indivisible step.

**Corruption** — Data left wrong or inconsistent.

**Zombie (writer)** — A process that is "dead" from the system's view (its lease expired) but still running and sending writes.

*Note:* distributed locks via consensus stores are still valuable for *efficiency* (avoiding duplicate work), but only fencing makes them safe for *correctness*.

</details>

Engineers frequently use distributed consensus stores (etcd, ZooKeeper, Consul) to implement distributed mutual exclusion (locks).
A common belief is: *"If I acquire the lock in etcd, my operation is safe from concurrency."*

**This belief is dangerously incorrect.**

#### The Martin Kleppmann Storage Race Problem:

```
[Client 1]               [Distributed Lock (etcd)]              [Storage / DB]
    │                               │                               │
    │── 1. Acquire Lock ───────────►│                               │
    │◄── 2. Lock Granted (TTL=10s) ─│                               │
    │                               │                               │
    │   [Long GC Pause / VM Stall]  │                               │
    │   Client 1 freezes for 15s!   │                               │
    │   etcd Lease expires!         │                               │
    │                               │                               │
    │                   [Client 2]  │                               │
    │                       │       │                               │
    │                       │── 3. Acquire Lock ───────────►│       │
    │                       │◄── 4. Lock Granted (TTL=10s) ─│       │
    │                       │                                       │
    │                       │── 5. Write Data (Safe) ──────────────►│
    │                       │                                       │ [Data Updated by C2]
    │                                                               │
    │   [Client 1 Wakes Up]                                         │
    │   Believes it STILL owns the lock!                            │
    │── 6. Write Data (CORRUPTION!) ───────────────────────────────►│
                                                                    ▲
                                                  OVERWRITES CLIENT 2's WRITE!
```

#### The Mechanical Defense: Monotonically Increasing Fencing Tokens
A distributed lock cannot guarantee mutual exclusion at the application layer because of arbitrary thread pauses, network delays, and GC stalls.
**Mutual exclusion MUST be enforced at the storage layer using Fencing Tokens.**

1. When a client acquires a lock from the consensus coordinator, the coordinator returns an incrementing token:
   - Client 1 receives Lock with **Token = 34**
2. Client 1 stalls. Lock expires.
3. Client 2 acquires Lock. Coordinator increments token:
   - Client 2 receives Lock with **Token = 35**
4. Client 2 writes to storage:
   `Storage.write(data, token=35)`
   Storage records: `highest_seen_token = 35`. Write succeeds.
5. Client 1 wakes up and sends its write:
   `Storage.write(data, token=34)`
6. Storage inspects token: $34 < 35$.
   **Storage REJECTS the write: `409 Conflict / Stale Token`.**
   Data corruption mathematically prevented.

```sql
-- PostgreSQL implementation of storage-level fencing token validation
UPDATE customer_records
SET balance = 1500,
    fencing_token = 35
WHERE customer_id = 'c123'
  AND fencing_token < 35; -- Atomic rejection if a newer token has already written!
```

---

## Step-by-Step Execution

### Building a Minimal Raft Node in Python

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Minimal implementation** — A deliberately tiny working version that keeps only the essential logic, to teach the idea. (The chapter itself warns later: do not write your own Raft for production.)

**Python** — A popular programming language known for readable code. A *program* is a text file of instructions the computer follows from top to bottom.

**Raft node** — One cluster member running Raft's rules (roles Follower/Candidate/Leader; terms; log). *(see sections 2–4)*

**State-machine implementation** — Code that keeps variables for the node's state (role, term, log) and changes them in response to messages and timers.

**Comments (`#`)** — Text after a `#` is a note for humans; Python ignores it.

**`import`** — Loads a ready-made toolbox of code.
- `time` — functions about time, e.g. `time.time()` returns the current moment as seconds (a decimal number).
- `random` — random numbers, e.g. `random.uniform(0.15, 0.30)` picks a random decimal between 0.15 s and 0.30 s (150–300 ms) — the *randomized election timeout*.
- `threading` — tools for running several things at once inside one program. A *thread* is one independent stream of work.
- `from typing import List, Dict, Optional` — *type hints*, labels describing what kind of data a variable holds: `List[LogEntry]` is a list of `LogEntry` objects; `Dict[str, int]` is a dictionary (a lookup table) mapping text keys to whole numbers; `Optional[str]` means "text or nothing".

**`class`** — A blueprint for creating objects that bundle data with the functions that work on it.
- *Analogy:* a class is a cookie cutter; each object is one cookie.
- `class LogEntry:` defines a blueprint for one log record; `class RaftNode:` for one node.

**`__init__(self, ...)`** — The *constructor*: the function that runs automatically when an object is created and sets up its starting values. `self` refers to the object itself, so `self.term = term` stores the given value in this object's own field `term`.

**`def`** — Defines a *function* (a named, reusable block of instructions). A function inside a class is called a *method*. `-> tuple[int, bool]` says what it gives back (here a pair: a whole number and a true/false). `: int`, `: str` after a parameter are type hints.

**`__repr__`** — A special method that says how to display the object as text. `f"LogEntry(T{self.term}, ...)"` is an *f-string*: text with `{...}` slots filled in by values. Output example: `LogEntry(T2, I5, 'set x')`.

**`LogEntry` (term, index, command)** — One record: the term when created, its position, and the command text.

**`FOLLOWER = "FOLLOWER"` etc.** — Constants (fixed names) for the three roles, stored as text labels.

**`peers`** — The list of the other nodes' IDs.

**`self.lock = threading.Lock()` and `with self.lock:`** — A *lock* ensures only one thread at a time runs the protected block, so two messages can't modify the node's state at the same moment and corrupt it. `with` acquires the lock at the start of the block and releases it afterwards automatically.

**Persistent vs volatile state** — Raft splits its variables in two groups. *Persistent* (`current_term`, `voted_for`, `log`) must be saved to disk before replying, so they survive a reboot. *Volatile* (`commit_index`, `last_applied`, `state`, and leader-only `next_index`, `match_index`) can be rebuilt after a crash. *(This sample keeps them all in memory; a real system would write the persistent ones to disk.)*

**`current_term`, `voted_for`, `log`** — The term number; who this node voted for this term (`None` = nobody); the list of entries. The log starts with a dummy "ROOT" entry at index 0 so real entries start at index 1 and the "previous entry" check always has something to look at (a *sentinel*).

**`commit_index` / `last_applied`** — The highest position known to be committed / the highest position already run on the state machine.

**`next_index` / `match_index`** — Per-follower numbers the leader tracks: the next position to send; the highest position known to match. `{}` creates an empty dictionary.

**`last_heartbeat`, `election_timeout`, `reset_election_timer()`** — The time when we last heard from a leader, and how long we're willing to wait. Resetting restarts the countdown with a fresh random length.

**`handle_request_vote`** — The method that runs when a `RequestVote` message arrives.
- `if term < self.current_term: return self.current_term, False` — Rule 1: reject candidates from an older term.
- `if term > self.current_term:` — adopt the higher term, become `FOLLOWER`, and forget the old vote.
- `self.log[-1]` — the last item in the list (negative index counts from the end).
- `log_ok = (a > b) or (a == b and c >= d)` — the "up-to-date" check from section 3. `or`/`and` combine conditions; `\` at the end of a line continues the statement on the next line.
- `can_vote = (self.voted_for is None or self.voted_for == candidate_id)` — haven't voted yet, or already voted for this same candidate. `is None` tests for "no value".
- If both are true: record the vote, restart our timer, return `(term, True)` ("vote granted").

**`handle_append_entries`** — Runs when the leader's `AppendEntries` arrives.
- Reject if the leader's term is older.
- Otherwise accept the sender as leader (`self.state = self.FOLLOWER`) and reset the timer.
- `len(self.log) <= prev_log_index or self.log[prev_log_index].term != prev_log_term` — the consistency check: if we don't have the previous entry or its term differs, return `False` so the leader backs up. (`len()` is the number of items; `[...]` picks an item by position; `.term` reads a field.)
- The `for entry in entries:` loop goes through each new entry; if an existing entry at that position has a different term it truncates the log (`self.log[:insert_idx]` keeps everything before that index — *slicing*) and appends the new one. `append` adds to the end.
- `self.commit_index = min(leader_commit, len(self.log) - 1)` — advance commit position, but not past what we actually have (`min` returns the smaller value).
- Returns `(term, True)` on success.

**`start_election`** — Switch to `CANDIDATE`, add 1 to the term, vote for self, reset the timer, then (in a real system) send `RequestVote` messages. Here it just prints; `print(f"...")` shows text on the screen. `votes_received = 1` counts our own vote.

**`return a, b`** — Returns two values at once (a *tuple*).

**Asynchronously over network** — Sending messages without freezing while waiting for the reply.

**`time.time()`** — Wall-clock time; real systems prefer a *monotonic* clock (one that never jumps back) for timers. *(see Failure Scenario 2)*

*Note:* this code is a learning sketch. It has no network, no disk writes, no vote counting and no leader loop, so it cannot run a real cluster.

</details>

Below is a functioning, state-machine implementation of a Raft node demonstrating term progression, election timers, and log-matching RPC verification.

```python
import time
import random
import threading
from typing import List, Dict, Optional

class LogEntry:
    def __init__(self, term: int, index: int, command: str):
        self.term = term
        self.index = index
        self.command = command

    def __repr__(self):
        return f"LogEntry(T{self.term}, I{self.index}, '{self.command}')"

class RaftNode:
    FOLLOWER = "FOLLOWER"
    CANDIDATE = "CANDIDATE"
    LEADER = "LEADER"

    def __init__(self, node_id: str, peers: List[str]):
        self.node_id = node_id
        self.peers = peers
        self.lock = threading.Lock()

        # Persistent state on all servers
        self.current_term = 0
        self.voted_for: Optional[str] = None
        self.log: List[LogEntry] = [LogEntry(term=0, index=0, command="ROOT")]

        # Volatile state on all servers
        self.commit_index = 0
        self.last_applied = 0
        self.state = self.FOLLOWER

        # Volatile state on leaders
        self.next_index: Dict[str, int] = {}
        self.match_index: Dict[str, int] = {}

        # Timing
        self.last_heartbeat = time.time()
        self.election_timeout = random.uniform(0.15, 0.30)

    def reset_election_timer(self):
        self.last_heartbeat = time.time()
        self.election_timeout = random.uniform(0.15, 0.30)

    # --- RPC 1: RequestVote ---
    def handle_request_vote(self, term: int, candidate_id: str, 
                            last_log_index: int, last_log_term: int) -> tuple[int, bool]:
        with self.lock:
            # Rule 1: If term < current_term, reject
            if term < self.current_term:
                return self.current_term, False

            # Update term if higher
            if term > self.current_term:
                self.current_term = term
                self.state = self.FOLLOWER
                self.voted_for = None

            # Rule 2: Check voted_for and log up-to-date
            last_entry = self.log[-1]
            log_ok = (last_log_term > last_entry.term) or \
                     (last_log_term == last_entry.term and last_log_index >= last_entry.index)

            can_vote = (self.voted_for is None or self.voted_for == candidate_id)

            if can_vote and log_ok:
                self.voted_for = candidate_id
                self.reset_election_timer()
                return self.current_term, True

            return self.current_term, False

    # --- RPC 2: AppendEntries ---
    def handle_append_entries(self, term: int, leader_id: str, prev_log_index: int,
                              prev_log_term: int, entries: List[LogEntry],
                              leader_commit: int) -> tuple[int, bool]:
        with self.lock:
            # Rule 1: Reply false if term < current_term
            if term < self.current_term:
                return self.current_term, False

            # Valid leader recognized
            if term > self.current_term:
                self.current_term = term
                self.voted_for = None

            self.state = self.FOLLOWER
            self.reset_election_timer()

            # Rule 2: Reply false if log doesn't contain entry at prev_log_index matching prev_log_term
            if len(self.log) <= prev_log_index or self.log[prev_log_index].term != prev_log_term:
                return self.current_term, False

            # Rule 3 & 4: Insert entries, overwriting conflicts
            insert_idx = prev_log_index + 1
            for entry in entries:
                if insert_idx < len(self.log):
                    if self.log[insert_idx].term != entry.term:
                        self.log = self.log[:insert_idx] # Truncate conflicting log
                        self.log.append(entry)
                else:
                    self.log.append(entry)
                insert_idx += 1

            # Rule 5: Update commit_index
            if leader_commit > self.commit_index:
                self.commit_index = min(leader_commit, len(self.log) - 1)

            return self.current_term, True

    def start_election(self):
        with self.lock:
            self.state = self.CANDIDATE
            self.current_term += 1
            self.voted_for = self.node_id
            self.reset_election_timer()
            votes_received = 1
            term = self.current_term
            last_entry = self.log[-1]

        # In a real system, send RequestVote RPCs asynchronously over network.
        print(f"[{self.node_id}] Started election for Term {term}")
```

---

## Deep Dive

### 1. The Pre-Vote Extension: Defeating Asymmetric Partitions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Extension** — An add-on improvement to the base protocol.

**Pre-Vote** — An addition to Raft: before a node starts a real election (and increases its term), it first asks peers if they *would* vote for it. If most would not, it does nothing.

**Asymmetric (network) partition** — A split where communication works in one direction but not the other, or works for some pairs of nodes and not others. Here Node 4 can send to Nodes 2 and 3 but cannot receive from Leader Node 1.
- *Analogy:* a friend who can hear you but whom you can't hear: you hear silence and think they left; they're fine.

**Topology** — The layout of who can talk to whom.

**Leader / heartbeat / timeout / term** — *(explained in sections 2–3)* A node that stops receiving heartbeats times out, becomes candidate and increments its term.

**Disruptive Server Problem** — In plain Raft, a node that was cut off from the leader keeps raising its term (`Term 2 → Term 3 → Term 4 …`). When its `RequestVote` with the bigger term reaches healthy nodes, the rule "a higher term wins" forces them to step down, so the healthy leader is deposed for no good reason and writes stall during the new election. It repeats.
- The `->` in `Term 2 -> Term 3` means "becomes".

**Step down / revert to Follower / deposed** — Give up the leader role and go back to being a passive follower.

**Pre-Candidate** — A provisional state: the node asks `PreVote` questions *without* changing its term. *"If I were to start an election for Term + 1, would you vote for me?"*

**Grant a PreVote iff** — A peer says yes only if (1) the asker's log is up to date, *and* (2) the peer has *not* heard from a valid leader recently (within the minimum election timeout). `iff` = "if and only if".

**Why it fixes the disaster** — Nodes 2 and 3 are still getting healthy heartbeats from Node 1, so they refuse. Node 4 never increments its term and the cluster carries on.

**Cluster continues uninterrupted** — Normal operation is not disturbed.

</details>

A major operational problem in vanilla Raft is the **Disruptive Server Problem** caused by asymmetric network partitions.

```
Topology: Node 1 (Leader), Node 2, Node 3, Node 4, Node 5
Asymmetric Fault: Node 4 is partitioned such that:
  - Node 4 CANNOT receive heartbeats from Leader (Node 1).
  - Node 4 CAN send messages to Node 2 and Node 3.
```

**The Disaster:**
1. Node 4 times out because it receives no heartbeats from Node 1.
2. Node 4 increments its term: `Term 2 -> Term 3`.
3. Node 4 broadcasts `RequestVote` with `Term 3` to Nodes 2 and 3.
4. When Node 2 and Node 3 receive an RPC with `Term 3 > currentTerm (Term 2)`, the fundamental Raft rule forces them to **immediately step down, revert to Follower, and discard their knowledge of Node 1!**
5. The legitimate leader (Node 1) is deposed. Cluster writes stall while Node 2 and 3 attempt a new election.
6. Once the election resolves, Node 4 times out again, increments to `Term 4`, and repeats the disruption indefinitely.

#### The Pre-Vote Fix
Before a node can increment its `currentTerm`, it must first enter a provisional **Pre-Candidate** state:
1. It sends `PreVote` RPCs asking peers: *"If I were to start an election for Term + 1, would you vote for me?"*
2. A peer grants a `PreVote` if and only if:
   - The candidate's log is up-to-date, **AND**
   - The peer has **not received a heartbeat from a valid leader within the minimum election timeout**.
3. In the scenario above, Nodes 2 and 3 have been receiving healthy heartbeats from Node 1. They reject Node 4's `PreVote`.
4. Node 4 never increments its term. **The cluster continues uninterrupted.**

---

### 2. Multi-Raft: Scaling Consensus Across Thousands of Shards

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Scaling** — Making a system handle more load by adding resources. *Horizontal* scaling = adding more machines; *vertical* = making one machine bigger.

**Bottleneck** — The one part limiting overall speed, like a narrow neck of a bottle.

**Single Raft group** — One cluster running one log under one leader. Every write goes through that leader, so total speed is capped by what the leader can do: here "10,000 to 50,000 writes per second".

**Writes per second** — Throughput: the number of change-requests handled each second.

**Shard** — One slice of a big dataset stored separately. Splitting data into shards spreads the load.

**Distributed SQL engine** — A database using the SQL language whose data is spread over many machines. Examples: CockroachDB and TiDB. *(see "Importance")*

**Multi-Raft** — Instead of one Raft group for the entire database, run *many* independent groups, one per small slice of data. Each group has its own leader, so different slices' writes happen in parallel on different machines. (Don't confuse with Multi-Paxos: that is one log made of many decisions.)
- *Analogy:* instead of one cashier for the whole supermarket, one cashier per aisle.

**Diagram reading** — Three nodes; each row is a Raft group (Group 1, 2, 3) that owns a *key range* such as `[A - G)`. The square bracket `[` means "includes A", the round bracket `)` means "stops before G". On each node, the box says `Lead` (leader) or `Fol` (follower). Arrows show replication from leader to followers. Notice leaders are spread across all three nodes.

**Key space / key range** — All possible keys sorted (like a dictionary); a *range* is a continuous piece of it, e.g. every key starting with A to F.

**64 MB** — 64 megabytes: about 64 million bytes (units of data; one byte stores roughly one letter). Each range is kept small so it can be moved or copied quickly.

**Consensus group** — The set of 3 or 5 nodes holding the replicas of one range and running Raft on them.

**Physical machine** — An actual computer (as opposed to a software object).

**Tens of thousands of groups per machine** — A single computer takes part in very many groups at once because each is tiny.

**Leader balancing** — Spreading leaders evenly so no one machine does all the leader work.

**Heartbeat batching / coalescing** — If two machines share 10,000 groups, sending 10,000 separate heartbeats would flood the network. Instead the transport layer (the code that sends network messages) combines them into one message per time interval.
- *Analogy:* one courier carries all the letters to the same address instead of 10,000 couriers.

**Network packet / aggregated message** — One bundled message.

</details>

A single Raft consensus group is bottlenecked by the capacity of a single leader (typically 10,000 to 50,000 writes per second). Modern distributed SQL engines (CockroachDB, TiDB) scale to millions of writes per second using **Multi-Raft**.

```
Node 1                     Node 2                     Node 3
┌──────────────────────┐   ┌──────────────────────┐   ┌──────────────────────┐
│ [Raft Group 1: Lead] │──►│ [Raft Group 1: Fol]  │──►│ [Raft Group 1: Fol]  │ Range: [A - G)
│                      │   │                      │   │                      │
│ [Raft Group 2: Fol]  │◄──│ [Raft Group 2: Lead] │──►│ [Raft Group 2: Fol]  │ Range: [G - M)
│                      │   │                      │   │                      │
│ [Raft Group 3: Fol]  │◄──│ [Raft Group 3: Fol]  │◄──│ [Raft Group 3: Lead] │ Range: [M - Z)
└──────────────────────┘   └──────────────────────┘   └──────────────────────┘
```

#### Key Mechanics of Multi-Raft:
1. The database key space is split into small continuous ranges (e.g., 64 MB chunks).
2. Each 64 MB range is its own **independent Raft consensus group** running across 3 or 5 nodes.
3. A single physical machine participates in **tens of thousands of concurrent Raft groups**.
4. Leaders are evenly distributed across the cluster so that every physical machine acts as leader for a fraction of ranges.
5. **Heartbeat Batching:** To avoid sending 10,000 individual heartbeat packets per second between two nodes, the transport layer coalesces heartbeats across all co-located Raft groups into a single aggregated network message.

---

## Real-World Example

### CockroachDB: Range Leases and Transaction Execution

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Real-world example** — How a production system uses the chapter's ideas.

**CockroachDB** — An open-source distributed SQL database, named for the idea that it survives anything. It splits data into *ranges* and runs Raft on each range (Multi-Raft). *(see section 2 of Deep Dive)*

**Storage replication** — Keeping copies of data on several machines through the Raft log.

**Read latency** — How long a read takes. If every read needed a Raft log write or a ReadIndex round-trip, reads would be slow.

**ReadIndex** — A safe-read method that checks with a majority that the leader is still the leader. *(explained in section 8)*

**Raft log append** — Adding an entry to the replicated log, which requires a majority to store it.

**Raft leadership vs Range lease** — CockroachDB separates two ideas: Raft leader (the node that orders writes in the log) and *leaseholder* (the node that has been given an exclusive, time-limited right to serve reads and coordinate writes for that range).

**Range leaseholder** — The one node holding the lease for a range, e.g. for 9 seconds, renewed regularly. Because only it can serve reads during the lease, it can answer from its own data without asking anyone (*direct reads*).

**Pebble** — CockroachDB's built-in *storage engine*: the library that organises data on disk on each machine. It is written in Go (a programming language from Google) and inspired by RocksDB.

**Local storage engine** — The part of a database that reads and writes data on one machine's disk.

**Propose / quorum replication / apply** — For a write the leaseholder *proposes* it to the Raft group, waits until a quorum (a majority) has it, *applies* it to its own data, then replies to the client.

**Decoupled roles** — Separate jobs that can live on different nodes. Usually leader and leaseholder are the same node. For speed they can differ: the leaseholder can move near the users while the Raft leader stays elsewhere.

**AWS region** — AWS (Amazon Web Services) is Amazon's cloud-computing service. A *region* is a geographic area where its data centres are (e.g. "us-east-1" in Virginia). Placing the leaseholder in the same region as the clients minimises network delay.

**Colocated** — Located in the same place.

**Client latency** — The delay a user experiences waiting for an answer.

**Transaction** — A group of changes that must all happen or none. *(see "Importance")*

</details>

CockroachDB uses Multi-Raft for storage replication. However, if every read operation required a Raft log append or a `ReadIndex` heartbeat round-trip, read latency would be unacceptable.

CockroachDB separates **Raft Leadership** from **Range Leases**:
- **Range Leaseholder:** A single node is granted an exclusive lease over a range for a period of time (e.g., 9 seconds).
- **Direct Reads:** All read requests are directed straight to the Leaseholder, which serves the read directly from its local Pebble storage engine without touching the Raft log.
- **Raft Log Writes:** When a write occurs, the Leaseholder proposes the write to the Raft group, waits for quorum replication, applies it locally, and returns to the client.
- **Decoupled Roles:** In most cases, the Raft Leader and the Leaseholder are the exact same node. However, if a leaseholder is colocated in the same AWS region as the querying clients, CockroachDB can transfer the Leaseholder to that region while keeping the Raft Leader elsewhere, optimizing client read latency.

---

## Failure Scenarios

### Scenario 1: The Disk fsync Disaster Causing Consensus Collapse

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure scenario** — A walk-through of how a particular failure plays out step by step.

**Disk** — Long-term storage that keeps data when power is off (hard drive or SSD).

**Persist** — Save to disk so it survives crashes.

**`fsync()`** — A *system call* (a request a program makes to the operating system, the software that manages the computer's hardware). `fsync` says: "Push all my recently written data from the fast temporary buffers onto the physical disk and don't return until it is truly saved." Raft calls it before replying, because replying "stored" while the data is only in RAM could lose a committed entry in a crash.
- *Why it matters:* normally takes ~1 ms; when the disk is overloaded it can take over a second, and the program is frozen meanwhile.

**Block (blocked thread)** — The program's thread is paused and cannot do anything else while waiting.

**Kernel** — The core of the operating system. "Blocked inside the kernel" means it is waiting for the operating system to finish the disk operation.

**Cloud VM / EBS / IOPS / throttled** — A *VM* (virtual machine) is a software-simulated computer rented from a cloud company. *EBS* (Elastic Block Store) is Amazon's network-attached virtual disk. *IOPS* (Input/Output Operations Per Second) measures how many reads/writes a disk can perform each second. *Throttled* means the cloud limits the rate, so heavy use makes it slow.

**Latency / ms** — How long an operation takes. 1 ms = one thousandth of a second; 1,200 ms = 1.2 seconds.

**Quorum = 2 of 3** — In a three-node cluster two nodes must agree.

**Heartbeat / election timeout / term** — The leader's "I'm alive" messages; if followers miss them for 200 ms they start an election and increase the term. *(sections 2–3)*

**Leader oscillation / flapping** — Leadership keeps bouncing from node to node because every new leader runs into the same slow disk, misses heartbeats, and loses power. Cluster spends all its time electing and none doing work.

**Fix: Separate consensus-log disk** — Put the Raft *write-ahead log* (WAL: a file where changes are recorded *before* they are applied, so they can be replayed after a crash) on its own fast disk. *NVMe SSD* is a very fast type of solid-state drive. *Snapshot writes* are the periodic big saves of the whole state, which would otherwise compete with log writes for the disk.

**Fix: Asynchronous flushing with a dedicated thread** — *Asynchronous* means "don't wait around". Use a separate thread (stream of work) for heartbeats so a blocked disk call can't stop them.

**I/O (input/output)** — Reading from or writing to a disk or network.

**Append-only** — A file you only add to at the end, never edit in the middle; it is fast to write.

</details>

```
Raft Cluster: 3 Nodes (Quorum = 2)
Hardware: Node 1 runs on a cloud VM where EBS volume IOPS are throttled.
```

**The Cascade:**
1. Node 1 is Leader. Node 1 receives client writes and persists entries to disk via `fsync()`.
2. Cloud storage encounters severe I/O degradation: an `fsync()` system call that normally takes 1ms blocks for **1,200ms**.
3. While the Leader's thread is blocked inside the kernel waiting for disk flush, it **cannot send heartbeats** to Node 2 and Node 3.
4. Node 2 times out after 200ms, starts an election, and is elected Leader for Term 2.
5. Node 1's `fsync` finally finishes. Node 1 attempts to communicate, receives a Term 2 heartbeat from Node 2, and steps down to Follower.
6. Now Node 2 receives a write, attempts an `fsync()`, and hits the same storage degradation!
7. Node 3 times out, starts an election, increments to Term 3.
8. **The Collapse:** The cluster enters continuous leader oscillation. Every time a node becomes leader, disk write latency prevents it from maintaining heartbeats. The cluster spends 100% of its time in elections, rejecting all client traffic.

**The Fix:**
- **Separate Consensus Log Disk from Data Disk:** Store the append-only Raft log on dedicated high-speed NVMe SSDs, completely isolated from state machine snapshot writes.
- **Asynchronous Disk Flushing with Dedicated Thread:** Isolate network heartbeat transmission from disk I/O threads so that heartbeats continue even during slow log flushes.

---

### Scenario 2: Stale Leader Lease Corruption Under Clock Jump

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Stale** — Out of date. A stale leader is one that is no longer the real leader but doesn't know it.

**Lease** — A time-limited permission. Here the leader may serve reads on its own for 5 seconds after each renewal. *(see section 8)*

**LeaseRead optimization** — Serving reads from the leader's local data without a network check, as long as the lease is valid. *(see section 8)*

**Distributed cache** — A fast temporary store of frequently needed data spread across several machines, so programs don't have to ask the slow main database each time.

**Clock jump** — The computer's clock suddenly changes by a big amount, e.g. when time is corrected after a pause.

**Timeline notation `T = 0`, `T = 5.0 s`** — Time measured in seconds from a starting point. The `$...$` signs are math typesetting; `\text{s}` just means the unit "s" (seconds).

**Hypervisor / VM migration / stop-the-world freeze** — A *hypervisor* runs virtual machines. *Migration* moves a running VM to another physical computer, which freezes it for a time. During the freeze the VM's processes don't run and its clock may not advance correctly.

**Local clock** — The time as measured by this machine only.

**NTP resync** — The Network Time Protocol service periodically corrects the clock. After the pause, it hasn't yet done so, so the leader's clock reads 2.5 s instead of the real 7 s.

**Walk-through** — Leader A's lease runs to T=5. At T=1 it freezes for 6 s (real time is now T=7). Meanwhile the others elected Leader B (T=3) who committed `Status = "DEACTIVATED"`. A wakes, reads its stale clock (2.5 s < 5 s), thinks the lease is valid, and serves `Status = "ACTIVE"`: stale data, with real-world damage.

**Wall-clock time (`CLOCK_REALTIME`) vs monotonic clock (`CLOCK_MONOTONIC`)** — These are names of two clocks in Linux (a widely used operating system). *Wall-clock time* is the calendar time of day, which can be changed or jump (by NTP or an administrator). A *monotonic* clock only counts forward from an arbitrary starting point and never jumps back; it is the right tool for measuring durations.

**chrony / NTP / slew vs step** — *chrony* and *ntpd* are programs that keep clocks accurate. *Slewing* means gradually speeding up or slowing the clock to correct an error; *stepping* means jumping it straight to the right time. Stepping can make code think time went backwards or leapt ahead, so slew-only is safer.

**Guard margin / safety margin** — A deliberate buffer: treat the lease as expiring a bit early (e.g. 20 % of the lease length — "20% of lease duration" means 20 out of every 100 time-units; of 5 s that is 1 s) so small clock errors don't cause harm.

*Note:* monotonic clocks and margins reduce but cannot fully remove the risk if a process is *frozen* and doesn't notice the pause (a GC pause or VM freeze doesn't stop the real world's clock). That is why lease reads should be used only with bounded-skew guarantees or with ReadIndex as the safe alternative.

</details>

```
Cluster: Distributed Cache with LeaseRead Optimization.
Lease Duration: 5 seconds.
```

**The Sequence of Destruction:**
1. Leader A renews its lease at $T = 0$. Valid until $T = 5.0\text{s}$.
2. At $T = 1.0\text{s}$, a hypervisor VM migration freezes Leader A for **6.0 seconds** (a "stop-the-world" virtualization freeze).
3. In real physical time, it is now $T = 7.0\text{s}$.
4. The remaining nodes timed out at $T = 3.0\text{s}$ and elected Leader B.
5. Leader B commits a state change: `Set Status = "DEACTIVATED"`.
6. Leader A wakes up from the hypervisor pause. Its local clock has not yet resynchronized via NTP. Leader A inspects its local clock: it reads $T = 2.5\text{s}$.
7. Leader A checks: $2.5\text{s} < 5.0\text{s}$. It believes its lease is valid!
8. A client queries Leader A: `Get Status`.
9. Leader A serves stale data: `Status = "ACTIVE"`.
10. The client takes a safety-critical real-world action based on invalid state.

**The Fix:**
- **Monotonic Clocks with Slew-Only NTP:** Never use wall-clock time (`CLOCK_REALTIME`) for leases. Use monotonic clocks (`CLOCK_MONOTONIC`) and configure chrony/NTP to strictly slew (slowly adjust frequency) rather than stepping (jumping) time.
- **Guard Margins:** Subtract a conservative clock drift safety margin (e.g., 20% of lease duration) from the local lease expiration check.

---

## Performance Considerations

### Raft Pipeline Parallelism & Batching

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Performance** — How fast and how much work a system gets done.

**Throughput** — How many operations are completed per unit of time, e.g. "1,000 writes/sec" means a thousand changes every second.

**Latency** — How long one operation takes from start to finish.

**Network latency / round-trip** — Time for a message to go to another computer and for the reply to come back. At 1 ms per round-trip, a leader that waits for each acknowledgement before sending the next entry can do at most 1 per millisecond.

**The formula** — `Max Throughput = 1 write / 0.001 s = 1,000 writes/sec`. The fraction means "1 write every 0.001 seconds", i.e. 1,000 every second. (`$$ … $$` and `\text{ }`, `\frac{ }{ }` are only math typesetting commands.)

**Naive implementation** — The simplest, unoptimised version.

**Batching** — Gathering many small requests and sending them together in a single message (here: collect requests over a 1 ms window or until 64 KB — kilobytes, about 64 thousand bytes — are ready). Fewer messages, same data.
- *Analogy:* one delivery truck carrying 50 parcels instead of 50 trucks.

**Pipelining** — Sending the next messages without waiting for acknowledgements of earlier ones, up to a *sliding window* (a maximum number of unacknowledged messages in flight, e.g. 64).
- *Analogy:* an assembly line; the next item enters before the previous one is finished.

**In-flight / unacknowledged** — Sent but no reply received yet.

**Parallel disk fsync** — The leader writes to its own disk (`fsync`: force-save to disk) *at the same time as* sending to followers rather than one after the other. *(fsync explained in "Scenario 1")*

**etcd / CockroachDB** — Production systems that use these tricks. *(see "Importance")*

**`AppendEntries`** — The leader-to-follower replication message that can carry many entries at once.

</details>

In a naive Raft implementation, the leader sends an entry, waits for a network round-trip, and then sends the next. At a network latency of 1ms, maximum throughput is constrained to:
$$\text{Max Throughput} = \frac{1 \text{ write}}{0.001 \text{ s}} = 1,000 \text{ writes/sec}$$

**Production Optimizations (etcd / CockroachDB):**
1. **Batching:** Collect incoming client requests over a 1ms window or up to 64KB, and transmit them as a single multi-entry `AppendEntries` RPC.
2. **Pipelining:** Do not wait for an acknowledgment before sending subsequent entries. Maintain in-flight RPCs up to a sliding window (e.g., 64 unacknowledged entries).
3. **Parallel Disk fsync:** The leader writes to its local disk concurrently with sending `AppendEntries` over the network to followers, rather than doing so sequentially.

---

## Trade-offs

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trade-off** — A choice where gaining one benefit costs you something else (like faster delivery costing more). Engineers compare options on such dimensions. The table compares four consensus algorithms.

**Markdown table** — Rows are algorithms; columns are *Strengths*, *Weaknesses*, and *Primary Industry Usage* (who actually uses it).

**Raft** — The understandable consensus protocol of this chapter (formal spec, single leader, built-in log compaction). Used by etcd (stores Kubernetes data), HashiCorp Consul, CockroachDB, TiKV.
- **TiKV** — the distributed key-value storage layer underneath the TiDB database.
- **Kubernetes** — software that manages containers (packaged programs) across many machines.

**Single leader write bottleneck** — Since all writes pass through one leader, its capacity limits throughput (the Multi-Raft idea works around it).

**Log truncation edge cases** — Tricky situations when deleting conflicting parts of the log.

**Native log compaction** — Raft's built-in way of shrinking the log with snapshots (see Learning Objectives).

**Multi-Paxos** — The older protocol agreeing on a log of decisions. *Strengths:* flexible, allows *symmetric* topologies (no required single leader) and *out-of-order* commits. *Weaknesses:* hard to implement correctly; there is no standard way to change membership and no single canonical reference. Used by Google Spanner (Google's globally distributed database), Google Chubby (a lock service), and for Apache Cassandra's *lightweight transactions* (LWT: conditional "compare-and-set" updates).
- **Apache Cassandra** — a distributed NoSQL database (not using the SQL language) designed for huge scale.

**ZAB (ZooKeeper Atomic Broadcast)** — ZooKeeper's own protocol; it delivers updates in the same strict order (*FIFO ordering* — first in, first out) to all replicas. *Strengths:* high throughput for read-heavy, tree-shaped data (*primary-backup*: a primary node is the master copy and backups follow it). *Weakness:* tied to ZooKeeper's data model; its recovery phase is heavy. Used by Apache ZooKeeper and historically Apache Kafka (a system for streaming large volumes of messages), which is now moving to *KRaft* (Kafka's built-in Raft, no ZooKeeper).

**EPaxos (Egalitarian Paxos)** — A Paxos variant with *no fixed leader*: any node can commit a write. If concurrent writes *conflict* (touch the same data), nodes must work out dependencies, which is complicated. *Egalitarian* means "all equal". Mostly academic or niche; *multi-region* means servers in several geographic areas, and *inter-datacenter* means between data centres (buildings full of servers).

**Zero round-trip** — The text means no extra cross-datacenter wait when there is no conflict; this is a loose description.

**Operational complexity** — How hard the system is to run and debug.

</details>

| Consensus Algorithm | Strengths | Weaknesses | Primary Industry Usage |
| :--- | :--- | :--- | :--- |
| **Raft** | Understandable; complete formal specification; single leader simplifies queries; native log compaction. | Single leader write bottleneck; log truncation edge cases can be tricky. | etcd (Kubernetes), HashiCorp Consul, CockroachDB, TiKV. |
| **Multi-Paxos** | Flexible; supports symmetric topologies; allows out-of-order log commitments. | Extremely complex to implement correctly; no standardized membership change protocol; lacks single canonical reference. | Google Spanner, Google Chubby, Apache Cassandra (lightweight transactions). |
| **ZAB (ZooKeeper)** | Optimized for primary-backup read-heavy tree structures; high throughput FIFO ordering. | Tightly coupled to ZooKeeper data model; recovery phase is heavyweight. | Apache ZooKeeper, Apache Kafka (KRaft is replacing it with Raft). |
| **Epaxos (Egalitarian)**| Any node can be leader for any write; zero round-trip inter-datacenter writes if no conflict. | High message complexity when concurrent writes conflict; complex dependency graph resolution. | Academic / specialized edge multi-region systems. |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production** — The live system real users depend on (as opposed to development or testing).

**Fault tolerance** — The number of node failures the cluster survives while still working.

**Odd cluster sizes** — Use 3, 5 or 7 nodes, never an even number.
- *Math:* quorum (majority) = ⌊N/2⌋ + 1 (round down N/2, then add 1). Failures tolerated = N − quorum.
- N=3: quorum 2, tolerates 1. N=4: quorum 3, tolerates 1 (same!). N=5: quorum 3, tolerates 2. N=6: quorum 4, tolerates 2.
- So a 4th node adds cost and more messages but no extra safety.
- `$3 - 2 = 1$` is simple subtraction; the dollar signs are math typesetting.

**Cluster size scaling law** — Bigger clusters make *every write slower* (the leader must gather acknowledgements from more nodes) and don't increase write throughput, so never exceed 7. To scale reads, add **non-voting replicas / learners**: nodes that receive the log and serve reads but do not count toward the quorum.

**Write-ahead log (WAL)** — A file where changes are recorded *before* they are applied, so they can be replayed after a crash.

**Dedicated NVMe disk** — A separate, very fast solid-state disk used only for the log, to avoid being slowed by other activity (database *checkpoints* = periodic big saves; system logs = diagnostic text files).

**fsync latency spike** — A sudden slow disk flush that can freeze a node and trigger needless elections. *(see "Scenario 1")*

**Mounted** — Attached so the operating system can use it at a given folder path.

**Election timeout / RTT / heartbeat interval** — The wait before starting an election; **RTT (round-trip time)** is the time for a message to go out and come back, e.g. 80 ms between continents; the *heartbeat interval* is how often the leader sends heartbeats.

**Rules of thumb (formulas)** — `Heartbeat Interval ≥ 2 × RTT` and `Election Timeout ≥ 10 × Heartbeat Interval`. The symbol `≥` means "at least"; `×` is multiplication. With RTT = 80 ms: heartbeat ≥ 160 ms, election timeout ≥ 1,600 ms. A *rule of thumb* is a practical guideline, not an exact law.

**False election** — An election started because heartbeats were slow, not because the leader died.

**Cross-datacenter / region** — Across buildings or geographic areas, where latency is much higher than inside a building.

</details>

1. **Always Use Odd Cluster Sizes:**
   A 3-node cluster tolerates **1 failure** ($3 - 2 = 1$).
   A 4-node cluster also tolerates **only 1 failure** ($4 - 3 = 1$), but requires 3 votes for a quorum instead of 2. An even number of nodes increases network communication without increasing fault tolerance. Always deploy 3, 5, or 7 nodes.
2. **Cluster Size Scaling Law:**
   Never deploy a consensus cluster larger than 7 nodes. Adding nodes **increases write latency** because the leader must collect a larger quorum of acknowledgments. To scale reads, deploy read-only Non-Voting Replicas (Raft Learners).
3. **Dedicated NVMe Disks for Write-Ahead Logs:**
   Ensure the directory containing the Raft write-ahead log is mounted on a dedicated physical disk. Contention from logging, database checkpoints, or system logs will cause fsync latency spikes that trigger catastrophic leader elections.
4. **Tune Election Timeouts for Cross-Datacenter Latency:**
   If deploying a consensus cluster across regions where ping RTT is 80ms, an election timeout of 150ms will cause continuous false elections. Rule of thumb:
   $$\text{Heartbeat Interval} \ge 2 \times \text{RTT}$$
   $$\text{Election Timeout} \ge 10 \times \text{Heartbeat Interval}$$

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mistake / anti-pattern** — A common wrong approach people fall into.

**Throughput vs fault tolerance** — Consensus makes data *safe* when machines fail, not *faster*. Each write must be copied to a majority and saved to disk (`fsync`), so a 5-node Raft cluster is *slower* at writes than a single database.

**Horizontal write scaling** — Making writes faster by adding more machines.

**PostgreSQL** — A popular open-source SQL database. A "single PostgreSQL instance" is one copy on one machine.

**Atomic commitment protocol / Two-Phase Commit (2PC)** — A protocol for *atomic commitment*: getting several different systems to either all complete or all cancel one transaction. In 2PC a coordinator asks everyone "can you commit?" (Phase 1: vote). If *everyone* says yes, it says "commit" (Phase 2); if anyone says no or is unreachable, everything is aborted. It has little fault tolerance — one failure stops everything, and a coordinator crash at the wrong moment can leave participants stuck.
- *Analogy:* a group dinner reservation that is cancelled if any single person can't come.

**Heterogeneous resources** — Different kinds of systems (e.g. two different databases).

**Replicated log protocol / majority vote** — Consensus keeps *copies of one history* and needs only a majority; losing a minority of nodes is tolerated.

**Crash-recovery / fail-stop model** — Nodes either work correctly or stop (and may restart); they don't behave maliciously. *(see "Prerequisites")*

**Byzantine fault** — A node that behaves arbitrarily or dishonestly: it may send lies, corrupted data or contradicting messages (named after a puzzle about Byzantine generals). **Byzantine fault tolerance (BFT)** is much costlier; algorithms like **PBFT (Practical Byzantine Fault Tolerance)** and **Tendermint** (used in some blockchains) handle it. Raft does not.

**Compromised node** — One that has been hacked or is lying.

**Custom consensus engine** — Writing your own Raft/Paxos. Don't: subtle bugs (like the Figure 8 case) appear only under rare failure timing. Use proven libraries: `etcd/raft` (Go library from etcd), `tikv/raft-rs` (Rust library from TiKV), `hashicorp/raft` (Go library from HashiCorp).
- *Go and Rust* are programming languages.

**Battle-tested** — Used successfully in production for years.

**Microservice** — A small, independently deployed program that does one job in a larger application.

</details>

1. **Assuming Consensus Means High Throughput:**
   Consensus provides fault-tolerant linearizability, not horizontal write scaling. Every write must be recorded on a majority of nodes and persisted to disk via fsync. A 5-node Raft cluster has **lower** write throughput than a single PostgreSQL instance.
2. **Confusing Consensus with Two-Phase Commit (2PC):**
   - 2PC is an **atomic commitment protocol** across heterogeneous resources (everyone must vote YES; 1 failure aborts the transaction). It has zero fault tolerance.
   - Consensus is a **replicated log protocol** where a majority vote wins. It tolerates minority node failures automatically.
3. **Assuming Raft Guarantees Byzantine Fault Tolerance:**
   Standard Raft assumes a **crash-recovery model with non-malicious nodes** (fail-stop). It does not handle Byzantine faults where a compromised node sends corrupted, fraudulent, or lying messages. Byzantine consensus requires algorithms like PBFT or Tendermint.
4. **Writing Custom Consensus Engines:**
   *"I'll write a lightweight Raft implementation for our microservice."* **Never do this.** Consensus edge cases are notoriously brutal to debug. Always use battle-tested implementations (e.g., `etcd/raft`, `tikv/raft-rs`, or `hashicorp/raft`).

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Senior engineer** — An experienced software engineer. This section lists mistakes even experienced people make.

**Distributed lock / etcd lease / GC pause / fencing token** — A lock shared across machines, a time-limited claim in etcd (a cluster coordination store), a freeze of a program while it cleans up memory, and an always-increasing number that storage uses to reject stale writers. The chapter's section 9 explains why lease expiry plus a paused client corrupts data unless storage validates the token. *(explained fully in section 9)*

**Application / storage layer** — Program logic versus the database that holds the data.

**Snapshot** — A saved picture of the current state that replaces old log entries.

**Compaction** — Discarding log entries already covered by a snapshot to free disk space.

**Raft log grows indefinitely** — Without compaction the log fills the disk and, on restart, the node must replay (re-run) every entry: "takes 4 hours to restart". *Replay* means re-executing the log entries to rebuild state.

**Monitoring / threshold** — *Monitoring* means watching metrics (numbers measuring system health); a *threshold* is the limit at which an alert or action triggers (e.g. snapshot every 10,000 entries).

**Leader read without ReadIndex/lease** — Reading directly from the leader's local data can return stale values if it has been partitioned away. *(see section 8)*

**Availability Zone (AZ)** — A separate data-centre building (or group of them) inside a cloud region with its own power and network, so a failure in one doesn't take down the others.

**Even number of AZs / 2-AZ deployment** — If 3 nodes are split 2 + 1 across two AZs and the 2-node AZ goes down, only 1 node is left; a quorum needs 2, so the cluster stops (`$1 < 2$` means 1 is less than 2). Use 3 AZs so losing any one zone leaves a majority.

**Outage** — A period when a service or facility is unavailable.

</details>

1. **Implementing Distributed Locks Without Fencing Tokens:**
   Assuming that an etcd lease gives absolute exclusion. As proven by Kleppmann, an application GC pause or network stall can cause the lease to expire while the worker continues writing, corrupting the storage layer. Fencing tokens validated at the database are mandatory.
2. **Neglecting Snapshot / Compaction Sizing:**
   Allowing the Raft log to grow indefinitely until the node runs out of disk space or takes 4 hours to restart. Automate log compaction and ensure snapshot thresholds are monitored.
3. **Running Leader Reads Without ReadIndex or Lease Controls:**
   Reading directly from the leader's local state machine without issuing a quorum heartbeat check. As demonstrated, partitioned leaders will silently serve stale reads.
4. **Deploying Consensus Clusters Across Even Availability Zones:**
   Deploying a 3-node cluster across 2 AZs (AZ1: 2 nodes, AZ2: 1 node). If AZ1 experiences an outage, 2 nodes vanish simultaneously. The surviving node in AZ2 cannot form a quorum ($1 < 2$). The cluster goes down completely. Deploy across 3 AZs.

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture smell** — A warning sign in a system's design (like a bad smell in a kitchen): not proof of a bug, but a hint something is wrong.

**Dual-master / active-active multi-master database** — A database with two or more nodes that all accept writes at the same time ("masters" = nodes allowed to accept writes; "multi-region" = across geographic areas). Promising *linearizable ACID writes* in that setup without consensus is impossible.
- **ACID** — four database guarantees: *Atomicity* (all-or-nothing), *Consistency* (rules always hold), *Isolation* (concurrent transactions don't interfere), *Durability* (saved data survives crashes).
- **FLP / CAP** — impossibility results explained in section 1 and the "Prerequisites" section: you can't have perfect agreement and perfect availability together under partition.

**Wide-Area Network / public internet** — A *WAN* connects distant locations; the public internet's delays vary wildly (10 ms to 800 ms in the text).

**Fixed quorums** — A defined set of voting members.

**Election flapping** — Repeated, unnecessary leader elections because timeouts are shorter than the network's delay variation. *(flapping = rapidly switching back and forth)*

**Saga pattern** — A way to do a multi-step business operation across several services without locks: each service does its local step and, if a later step fails, earlier steps are undone by *compensating actions* (e.g. "release the reserved stock"). Replaces long-held distributed locks.
- *Analogy:* booking flight, hotel and car separately and cancelling those already booked if one fails.

**Inventory / service** — Stock levels; *service* here means one independent program in a microservice system.

**Business halts** — The whole business process stops (e.g. a lock held by a dead service blocks everything).

**Shared cloud block storage (EBS gp2) / IOPS burst** — Network-attached virtual disks. *gp2* is an Amazon disk type that lets you "burst" (briefly go faster) using credits shared in a pool; when credits run out or a *neighbor VM* (another customer's VM on the same hardware) is busy, your disk may suddenly slow down. *(see "Scenario 1")*

**fsync** — Force data to disk and wait. Slow fsync stalls Raft and triggers elections.

</details>

- **The Dual-Master Database Illusion:** A team claims their active-active multi-master SQL database provides linearizable ACID writes across regions without running a consensus protocol. It is mathematically impossible (violates FLP / CAP).
- **Consensus over Wide-Area Public Internet without Fixed Quorums:** Running Raft across nodes with wildly fluctuating ping times (10ms to 800ms) without tuning timeouts, causing endless election flapping.
- **Microservices Communicating via Distributed Locks instead of Sagas:** Using distributed locks across 10 microservices to coordinate inventory. If one service dies while holding the lock, the entire business halts. Replace with Saga patterns and compensation.
- **Consensus Storage Running on Shared Cloud Block Storage (EBS GP2):** Using standard cloud disks that share IOPS bursts. A neighbor VM's disk spike stalls your Raft fsync, triggering cluster-wide leader elections.

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal Engineer** — A very senior engineer responsible for system-wide design decisions. *(see "Difficulty")*

**Nuclear reactor metaphor** — Very powerful and well understood, but dangerous when its operating limits are ignored.

**Checklist** — A list of questions to answer before a decision.

**Optimistic concurrency control (OCC)** — A cheap alternative to locks: read data along with a *version number*, make your change, and on saving say "only apply if the version is still what I read". If someone else changed it, the save fails and you retry. In PostgreSQL this is typically a `version` column in a table (*column* = one named field in every row of a table).
- *Example:* `UPDATE doc SET text='..', version=8 WHERE id=1 AND version=7`.

**Single-leader database replication** — One primary database copies changes to read-only backups; simpler than consensus when occasional failover is acceptable.

**Idempotent event streams** — *Idempotent* means doing the same thing twice has the same effect as once (e.g. "set status to shipped" is idempotent; "add 1" is not). *Event streams* are ordered feeds of things that happened. Together they make duplicate deliveries harmless.

**Quorum placement / failure domain** — A *failure domain* is a set of things that can fail together (a rack — a metal frame holding servers; a data hall; a power feed; an availability zone). If 3 of your 5 nodes share one, they all die together and so does your quorum: a *single point of failure* (SPOF: one thing whose failure brings everything down).

**Anti-affinity rule** — A setting telling the scheduler "do not place these copies on the same rack/zone/machine".

**Quorum loss / force-reconfigure** — If most nodes are permanently destroyed (3 of 5), no leader can ever be elected and writes stop forever. The operator must run a documented emergency procedure that tells the survivors to form a new smaller cluster, accepting some risk of lost data. *Rehearsed* means practised in advance.

**Disaster** — A major event destroying infrastructure.

**RFC / etcd / CockroachDB** — Used elsewhere; here etcd and CockroachDB are consensus-based systems to adopt only when you really need them. *(see "Importance")*

</details>

Consensus is the nuclear reactor of software architecture: immensely powerful, mathematically proven, but unforgiving if operational boundaries are violated.

**The Principal Architect's Evaluation Checklist:**
1. **Do we actually need consensus?**
   Consensus is expensive. Before introducing etcd or CockroachDB, ask: can this problem be solved with optimistic concurrency control (`version` columns in PostgreSQL), single-leader database replication, or idempotent event streams?
2. **Where does the quorum live?**
   Map physical failure domains. If a 5-node cluster has 3 nodes in one cloud rack or one data hall, that rack is your single point of failure. Enforce anti-affinity rules across failure zones.
3. **What is the operational recovery procedure when quorum is lost?**
   If a catastrophic disaster destroys 3 nodes of a 5-node cluster, the cluster permanently halts all writes. It cannot elect a leader. Does your team have a documented, rehearsed procedure for **force-reconfiguring consensus quorum** from remaining nodes?

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review** — A meeting where engineers inspect a system design and ask hard questions before building or releasing it. The ten questions are a checklist.

**Fault tolerance (Q1)** — How many nodes can fail while the cluster still works: N − (⌊N/2⌋+1). For 5 nodes: 2. *(explained in "Production Considerations")*

**Consensus log on dedicated physical storage / bounded fsync latency (Q2)** — The Raft write-ahead log on its own fast disk, whose "force-save" time has a known upper limit, so a slow disk can't trigger elections.

**Stale read prevention, ReadIndex or LeaseRead (Q3)** — Ways to ensure a partitioned old leader doesn't answer with outdated data. *(section 8)*

**Monotonic fencing tokens (Q4)** — Ever-increasing numbers checked by storage to reject stale lock holders. *(section 9)*

**Membership changes / Joint Consensus / single-server transitions (Q5)** — Adding or removing nodes safely. *Single-server* changes alter the cluster by one node at a time (any two consecutive majorities overlap). *Joint Consensus* is a transitional configuration requiring majorities of *both* the old and new groups, which allows bigger changes at once.

**Election timeout vs 99.9th percentile RTT (Q6)** — A *percentile* says what fraction of observations are at or below a value: the 99.9th percentile (p99.9) is the delay that all but 1 in 1,000 messages beat. Setting the timeout above that stops healthy nodes being declared dead because of ordinary slow messages. *RTT* = round-trip time.

**Pre-Vote (Q7)** — Check "would you vote for me?" before raising the term, to prevent a cut-off node from disrupting a healthy leader.

**Automated snapshot policy / cold replica / `InstallSnapshot` (Q8)** — A *cold replica* is a brand-new or long-offline node with an empty or very old copy of the data; it catches up by receiving the leader's snapshot via the `InstallSnapshot` message, then the recent log entries. The question: how long does this take?

**Multi-AZ distribution (Q9)** — Spreading nodes across several availability zones (independent data-centre buildings) so one facility failing doesn't destroy the quorum.

**Formal methods / chaos validation / Jepsen (Q10)** — *Formal methods* use mathematical tools (like TLA+, a specification language) to prove a design correct. *Chaos testing* deliberately breaks things (kills nodes, cuts networks) to see how the system reacts. *Jepsen* is a well-known testing framework (by Kyle Kingsbury) that checks databases for consistency violations under such faults.

**Quorum** — More than half the nodes; any two overlap in at least one node. *(explained fully in "Mental Model")*

</details>

1. Exactly how many node failures can this consensus cluster tolerate while remaining operational?
2. Is the consensus log stored on dedicated physical storage with guaranteed fsync latency bounds?
3. What mechanism prevents stale reads when a partitioned leader receives a query? (Is ReadIndex or LeaseRead implemented?)
4. If distributed locks are used for resource access, how does the underlying storage validate monotonic fencing tokens?
5. How does the consensus implementation handle membership changes? (Does it use Joint Consensus or single-server transitions?)
6. Are consensus election timeouts configured to exceed the 99.9th percentile network round-trip time between nodes?
7. Is the Pre-Vote protocol enabled to protect the cluster against disruptive, asymmetrically partitioned servers?
8. What is the automated snapshot policy, and what is the maximum time required for a completely cold replica to catch up via `InstallSnapshot`?
9. In a multi-AZ deployment, how are nodes distributed across zones to prevent a single facility failure from destroying quorum?
10. Has the consensus implementation been verified using formal methods or chaos validation (e.g., Jepsen testing)?

---

## Visual / Animation Specification

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Animation specification** — A script describing, step by step, what an animated diagram should show if someone were to turn the ideas into a moving visual.

**Timeline** — A sequence of events annotated with time stamps.

**Two animations** — (1) Raft election with random timeouts, (2) a distributed lock protected by fencing tokens versus a GC pause. Each is explained separately below.

</details>

### Animation 1: Raft Split-Vote Resolution with Randomized Timeouts

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**`T=0ms`, `T=160ms` …** — Time stamps in milliseconds (ms; one thousandth of a second) after the start of the story.

**Follower / Candidate / Leader** — The three Raft roles. *Follower:* passive; *Candidate:* campaigning for votes; *Leader:* in charge. *(see section 2)*

**Timer set to 160 ms / 240 ms / 280 ms** — Each follower's random election timeout. Node A's is shortest, so it wakes up first.

**Term 2 / Term 1** — Numbered eras of leadership. The old leader's era was Term 1; the candidate starts Term 2.

**`RequestVote(Term=2)`** — The "vote for me" message. *(see section 3)*

**Grants vote / resets its own timer** — A node says yes and restarts its countdown, because a legitimate election is in progress and it shouldn't start its own.

**GrantVote response / Majority** — A reply meaning yes. With 3 nodes, 2 votes (its own plus one more) are enough; the story says 3 of 3 because all voted.

**Heartbeat(Term=2)** — A message from the new leader saying "I'm leader for term 2". Followers acknowledge it and stay quiet.

**Zero split votes** — A split vote is when no candidate wins a majority. Because the timers differ by more than the network delay, only one candidate exists at a time.

**Clean election in 190 ms** — From the crash to a new leader in under a fifth of a second.

*Note:* the story's "190ms" and the exact message times are illustrative, not measured values.

</details>

```
T=0ms: Leader Crashes. Followers A, B, C detect timeout.
Follower A: Timer set to 160ms.
Follower B: Timer set to 240ms.
Follower C: Timer set to 280ms.

T=160ms: Node A Times Out First!
Node A transitions to CANDIDATE (Term 2).
Node A votes for itself (Votes: 1).
Node A broadcasts RequestVote(Term=2) to Node B and Node C.

T=175ms: RPCs Arrive at Node B and Node C.
Node B receives RequestVote(Term=2). Term 2 > Term 1.
Node B grants vote to Node A. Resets its own timer!
Node C receives RequestVote(Term=2). Term 2 > Term 1.
Node C grants vote to Node A. Resets its own timer!

T=190ms: Node A receives 2 GrantVote responses.
Votes: 3 out of 3 (Majority achieved!).
Node A transitions to LEADER for Term 2.
Node A immediately broadcasts Heartbeat(Term=2).
Node B and Node C acknowledge Node A as legitimate leader.

Result: Zero split-votes. Clean election in 190ms.
```

### Animation 2: Distributed Lock with Fencing Token vs. GC Pause Race

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Distributed lock** — A lock shared among machines: only one worker may use a resource at a time.

**Fencing token** — A number that increases each time the lock is granted (101, 102…). Storage rejects writes carrying an older token. *(see section 9)*

**Race** — A situation whose outcome depends on which event happens first.

**etcd Lock Manager / PostgreSQL storage** — *etcd* is the consensus-backed store that hands out locks and tokens; *PostgreSQL* is the SQL database where the data is finally written.

**JVM and Stop-The-World GC** — The *JVM (Java Virtual Machine)* is the software that runs Java programs. Its *garbage collector* (GC) automatically frees unused memory and sometimes freezes the whole program ("stop the world") — here for 20 seconds, an extreme case.

**Lease expires after 5 seconds** — The lock's time limit runs out while Client 1 is frozen. The lock service gives the lock to Client 2 with token 102.

**`Max Token = 101`** — The highest token the database has seen.

**Zombie write** — A late write from a process that has lost its permissions but doesn't realise it.

**`409 Conflict`** — The HTTP status code for "this request conflicts with current state"; the database refuses Client 1's write because 101 < 102.

**✅ / 🛡️ symbols** — Emoji used for "success" and "protected".

**Result** — State corruption prevented, because the safety check lives in the storage layer, which is never frozen.

</details>

```
Step 1: Normal Acquisition
Client 1 ──► [etcd Lock Manager] ──► Granted Lock (Fencing Token = 101)
Client 1 ──► [PostgreSQL Storage] ──► Writes Data (Token: 101). DB stores: Max Token = 101. Success! ✅

Step 2: Catastrophic Pause
Client 1 enters 20-second JVM Stop-The-World Garbage Collection.
etcd lease expires after 5 seconds.
Client 2 requests Lock ──► [etcd Lock Manager] ──► Granted Lock (Fencing Token = 102)

Step 3: Safe Second Write
Client 2 ──► [PostgreSQL Storage] ──► Writes Data (Token: 102). DB stores: Max Token = 102. Success! ✅

Step 4: The Delayed Zombie Write Defeated
Client 1 wakes up from GC pause. Completely unaware that time passed!
Client 1 ──► [PostgreSQL Storage] ──► Attempts Write (Token: 101).
Storage checks: Incoming Token (101) < Stored Token (102).
Storage REJECTS write with 409 Conflict! 🛡️
Result: State corruption prevented.
```

---

## Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Exercise** — A practice question. Try each before reading the solution (only two have written solutions here).

**FLP Impossibility Theorem** — A proof that no deterministic consensus algorithm can guarantee both correctness (safety) and eventually finishing (liveness) in a network with unbounded delays when one machine may crash. *Production* means real live use. *(explained in section 1)*

**Atomic commitment protocol (e.g. Two-Phase Commit) vs distributed consensus (e.g. Raft)** — The first makes everyone either commit or abort a transaction, with every participant's "yes" required; the second keeps a replicated log with a majority deciding. *(explained in "Common Beginner Mistakes")*

**Figure 8 edge case** — A leader counting replicas of an *old-term* entry may think it is committed, yet a later leader could overwrite it. *(section 5)*

**Pre-Vote** — The extra "would you vote for me?" check before a node increments its term. *(Deep Dive, section 1)*

**etcd / Redis lock** — *etcd* is a consensus store; *Redis* is a very fast in-memory database often used as a (not consensus-based) lock service. A lock held there can still expire while a paused client keeps going; fencing tokens at the storage layer are needed. *(section 9)*

**Globally distributed key-value store / topology** — A name-to-value database with nodes in New York, London and Tokyo. *Topology* here means where each node and leader are placed. Cross-region latency (the delay between continents; tens to hundreds of ms) is the main constraint: every write needs a majority's acknowledgement.

**Multi-Raft architecture** — Many independent Raft groups, one per data range. *(Deep Dive, section 2)*

**Partitioning strategy / leader balancing / inter-range transaction** — How data is split into ranges (e.g. by key range or by hash of customer ID); how leaders are spread evenly over machines; and how a transaction touching two ranges is committed atomically, normally with a two-phase-commit-style coordination layered over the Raft groups. *100,000 orders/sec* is the throughput target: a hundred thousand new orders each second.

**ReadIndex protocol** — Safe reads: leader notes commit index, confirms leadership with a majority heartbeat, waits to apply up to that point, then reads. *(section 8)*

**Local cache read** — Answering from the node's own memory without verification; it can return stale data.

**Availability zone** — An independent data-centre building within a cloud region.

**Quorum / write availability** — The minimum number of nodes that must be up for writes to be accepted; losing more than the cluster can tolerate stops writes. For N nodes the quorum is ⌊N/2⌋+1.

**RTT (round-trip time)** — The time for a message to go to a node and back. In exercise 10 it is 15 ms.

**Heartbeat interval** — How often the leader sends "I'm alive" messages (40 ms in exercise 10).

**Randomized election timeout range** — The interval from which each node picks its timeout (see exercise 10's solution).

**Show the mathematical rationale** — Show your calculation and explain why it works.

</details>

### Conceptual

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Conceptual question** — A question about ideas, not calculations or design.

**FLP Impossibility Theorem** — No deterministic protocol can *guarantee* both safety (nothing bad) and liveness (eventual progress) in a fully asynchronous system where one machine may crash. Real systems like Raft keep safety unconditionally and rely on reasonable timing for liveness, and add randomness. *(section 1)*

**Atomic commitment (Two-Phase Commit)** — Everyone must vote yes for a transaction to commit; any "no" or failure aborts. **Consensus (Raft)** — a majority agreeing on a replicated log; minority failures are tolerated.

**Figure 8** — Danger in committing previous-term entries by counting replicas: a later leader with a higher last term could still overwrite them. Fix: commit only entries from the current term; older ones commit indirectly. *(section 5)*

**Pre-Vote** — Peers answer "would you vote for me?" without changing terms; a node that can't reach a valid leader is refused if others still hear from one. It prevents a partitioned node from deposing healthy leaders. *(Deep Dive)*

**Etcd/Redis lock and fencing tokens** — A lock service can't stop a frozen client from later writing; the storage must check monotonically increasing tokens. *(section 9)*

</details>

1. State the FLP Impossibility Theorem. Why does it not prevent systems like Raft and Paxos from being used in real-world production?
2. Explain the difference between an atomic commitment protocol (like Two-Phase Commit) and a distributed consensus protocol (like Raft).
3. Why is it dangerous for a Raft leader to commit log entries from a previous term simply by replicating them to a majority? (Explain the Figure 8 edge case).
4. What is the purpose of the Pre-Vote protocol in Raft? What failure mode does it eliminate?
5. Explain why a distributed lock managed by etcd or Redis does not guarantee mutual exclusion at the storage layer without fencing tokens.

### Architecture

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture question** — A design problem: choose the structure of a system and justify it.

**Globally distributed key-value store** — A name → value database whose nodes sit on several continents so users everywhere have nearby data.

**Consensus topology / Raft leader placement** — Where the nodes of the Raft group live and which one is leader. Every write must reach a majority, so latency depends on the distance to the *nearest* majority. With three regions, a leader in one region needs one other region's acknowledgement (e.g. New York ↔ London is roughly 70–80 ms round trip).

**Cross-region write latency** — Delay of a write that crosses ocean links. Ways to reduce it: put the leader where most writes originate, use leases to read locally, or partition data by region (Multi-Raft, one group per region's data).

**Multi-Raft** — Many independent consensus groups, each with its own leader, so load spreads over machines. *(Deep Dive, section 2)*

**E-commerce order management** — A system that stores customers' orders and their status. *100,000 orders per second* means very high throughput that one Raft group cannot handle alone.

**Partitioning (sharding) strategy** — The rule that decides which slice of data goes to which group (e.g. by customer ID or by hash). *Hash* = a function turning any key into a number, spreading keys evenly.

**Leader balancing mechanism** — Automatically moving leadership between nodes so that each machine leads roughly the same number of groups.

**Inter-range transaction** — A transaction touching data in two or more ranges; it needs *atomic commit across groups*, typically via two-phase commit coordinated over multiple Raft groups. *(2PC explained in "Common Beginner Mistakes")*

**ReadIndex** — Confirm leadership via a heartbeat before reading. If a leader answers from its local cache without ReadIndex or a verified lease, a deposed leader could return stale data and linearizability is lost. *(section 8)*

**Verified lease** — A leader's time-limited right to read locally that has been checked against clock-safety rules.

**Local cache** — A copy kept in the node's memory; fast but possibly stale.

</details>

6. You are designing a globally distributed Key-Value store with nodes in New York, London, and Tokyo. Client writes originate in all three regions. Design the consensus topology. Where should the Raft leader reside, and how do you handle cross-region write latency?
7. Design a Multi-Raft architecture for an e-commerce order management system processing 100,000 orders/sec. Detail the partitioning strategy, the leader balancing mechanism, and how inter-range transactions are committed.
8. Explain the ReadIndex protocol step-by-step. What would happen to read consistency if the leader answered reads from its local cache without issuing ReadIndex or holding a verified lease?

### Quantitative

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Quantitative question** — A question solved with numbers and formulas.

**Availability zone (AZ)** — A physically separate data-centre building in a cloud region, with independent power and network.

**Quorum and fault tolerance formulas** — For N nodes: quorum = ⌊N/2⌋ + 1 (⌊ ⌋ means round down), tolerable failures = N − quorum. *(explained in "Production Considerations")*
- *Example:* N = 5 → quorum 3 → survives 2 failures. N = 6 → quorum 4 → survives 2. So the 6th node adds cost but no extra safety.

**Write availability** — Whether the cluster can still accept writes (needs a quorum alive).

**Network RTT (round-trip time) of 15 ms** — A message and its reply together take 15 milliseconds.

**Heartbeat interval of 40 ms** — The leader sends a heartbeat every 40 ms.

**Randomized election timeout** — Each follower waits a random time within a range before campaigning, so they rarely start together.

**Show the mathematical rationale** — Explain why those numbers are suitable. *(see the solution below)*

</details>

9. You are deploying a Raft cluster across multiple availability zones.
   - For a 5-node cluster, how many nodes can fail simultaneously before the cluster loses write availability?
   - If you deploy 6 nodes, how many node failures can it tolerate? Is 6 nodes better than 5?
10. In a Raft cluster, network RTT between the leader and followers is $15\text{ms}$. The leader sends heartbeats every $40\text{ms}$. What is an appropriate range for the randomized election timeout? Show the mathematical rationale.

---

## Solutions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Solution** — The worked answer to an exercise. Try the exercise first.

**Quantitative solution** — An answer worked out with arithmetic.

**Only some exercises solved** — The chapter only gives solutions for Exercises 9 and 10 (the number-based ones).

</details>

### Exercise 9 (Quantitative Solution)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Quorum** — The smallest group that may make a decision: more than half of the nodes. Quorum size formula: ⌊N/2⌋ + 1, where N is the number of nodes.

**Floor function ⌊ ⌋** — Round *down* to the nearest whole number: ⌊5/2⌋ = ⌊2.5⌋ = 2. In the LaTeX text `\lfloor N/2 \rfloor` is just how to type ⌊N/2⌋.

**Worked arithmetic**
- N = 5: ⌊5/2⌋ + 1 = 2 + 1 = **3** nodes needed. Allowed failures = N − quorum = 5 − 3 = **2**.
- N = 6: ⌊6/2⌋ + 1 = 3 + 1 = **4** needed. Failures allowed = 6 − 4 = **2**.
- So 6 nodes tolerate the same 2 failures as 5 nodes but need 4 votes instead of 3.

**Network overhead / split-vote chance / latency** — More nodes means more messages for each write, more chances for elections to split, and the leader waits for a larger group's acknowledgements, so writes are slower, with *zero gain* in fault tolerance.

**`\text{...}`, `\mathbf{...}`, `$...$`** — Math typesetting commands: `\text` writes plain words, `\mathbf` makes bold, and `$...$` marks a formula.

**Simultaneously fail** — Several nodes breaking at the same time.

</details>

**1. 5-node cluster tolerance:**
- Quorum size required: $\lfloor N/2 \rfloor + 1 = \lfloor 5/2 \rfloor + 1 = 3 \text{ nodes}$.
- Allowed failures: $N - \text{Quorum} = 5 - 3 = \mathbf{2 \text{ nodes}}$.

**2. 6-node cluster tolerance:**
- Quorum size required: $\lfloor 6/2 \rfloor + 1 = 3 + 1 = 4 \text{ nodes}$.
- Allowed failures: $6 - 4 = \mathbf{2 \text{ nodes}}$.
- **Is 6 nodes better than 5? NO.** A 6-node cluster tolerates the exact same number of failures ($2$) as a 5-node cluster, but requires $4$ votes instead of $3$ to achieve quorum. It incurs higher network overhead, higher chance of split votes, and higher latency with zero gain in fault tolerance.

---

### Exercise 10 (Quantitative Solution)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**RTT / broadcast time** — *Round-trip time*: how long a message and its reply take. *Broadcast time* is how long it takes to send a message to all nodes and get replies. Here 15 ms.

**Heartbeat interval** — How often the leader announces it is alive: 40 ms.

**Election timeout** — How long a follower waits without hearing from a leader before calling an election.

**Timing requirement `Broadcast ≪ Heartbeat ≪ Election Timeout`** — `≪` means "much smaller than". Messages must be much faster than the heartbeat period, which must be much shorter than the timeout, so that several heartbeats can be lost before a false election starts.

**Rule of thumb** — Election timeout ≈ 5–10 × the heartbeat interval. `×` means multiply, `≥` means "at least".
- Lower bound: 5 × 40 ms = 200 ms. Upper bound: 10 × 40 ms = 400 ms.
- **Recommended range** — pick the timeout at random in **[200 ms, 400 ms]**.

**Spread** — The width of the range: 400 − 200 = 200 ms. It is much bigger than the 15 ms RTT, so two nodes' random timeouts will almost always differ enough for one to win before the other even starts, so split votes resolve quickly.

**Transient network jitter** — Brief random variations in message delay. A *false election* is an election triggered by such a hiccup instead of a real leader failure.

**Heartbeat interval > 2 × RTT** — 40 > 30, so the heartbeat comfortably exceeds the minimum useful spacing.

*Note:* the chapter's rule of thumb in "Production Considerations" says election timeout ≥ 10 × heartbeat, whereas this solution uses 5–10×; both are common guidelines, not exact laws.

</details>

**Raft Timing Requirements:**
$$\text{Broadcast Time (RTT)} \ll \text{Heartbeat Interval} \ll \text{Election Timeout}$$
Given:
- $\text{RTT} = 15\text{ms}$.
- $\text{Heartbeat Interval} = 40\text{ms}$ ($> 2 \times \text{RTT}$, which is safe).

**Election Timeout Calculation:**
The election timeout must be large enough to ensure that multiple consecutive heartbeats could be lost before an election is triggered, preventing false elections under transient network jitter.
Rule of thumb: $\text{Election Timeout} \ge 5 \text{ to } 10 \times \text{Heartbeat Interval}$.
- Lower bound: $5 \times 40\text{ms} = 200\text{ms}$.
- Upper bound: $10 \times 40\text{ms} = 400\text{ms}$.
- **Recommended Range:** Randomly select between **$[200\text{ms}, 400\text{ms}]$**.
The spread of $200\text{ms}$ ($400 - 200$) is vastly larger than the $15\text{ms}$ RTT, guaranteeing that split votes will resolve rapidly.

---

## Interview Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interview question** — A question hiring managers ask to test an engineer's knowledge. The questions are grouped by seniority (Beginner, Senior, Staff, Principal); each group's terms are explained next to its questions.

**Seniority levels** — Beginner → Senior → Staff → Principal: increasing experience and responsibility. *Staff* and *Principal* engineers design systems across many teams.

</details>

### Beginner

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Distributed consensus** — Getting several computers to agree on a value even when some fail or messages are lost.

**Single database primary** — The one main database that accepts writes, with copies following it. If the primary dies, someone must decide which copy becomes the new primary — and two machines could both claim to be the primary (split-brain). Consensus solves that decision safely. *Split-brain* = two parts both thinking they are in charge.

**Raft states** — *Follower* (passive), *Candidate* (asking for votes) and *Leader* (in charge). Transitions: a follower times out → candidate; a candidate gets a majority → leader; a leader or candidate that sees a higher term → follower. *Timeout* = waiting too long without hearing from a leader.

**Odd cluster sizes (3, 5, 7)** — An even size adds a node but not extra fault tolerance (4 nodes tolerate 1 failure, like 3) and makes split votes likelier. *(explained in "Production Considerations")*

</details>

- What is distributed consensus, and why can't a single database primary solve the problem?
- In Raft, what are the three states a node can be in, and what triggers a transition between them?
- Why do consensus clusters almost always have an odd number of nodes (3, 5, 7)?

### Senior

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Leader election process** — A follower whose election timer expires becomes a candidate, adds 1 to its term, votes for itself and sends `RequestVote` to the others. Others vote yes if the term is current, they haven't already voted this term, and the candidate's log is at least as up to date as theirs. A majority makes it leader. *(section 3)*

**Election deadlock / randomized timeouts** — Without randomness every node would time out at the same moment and split the votes forever. Random timeouts mean one almost always goes first and wins.

**Log Matching Property / inductive enforcement** — If two logs agree at one (index, term), they agree on all earlier entries. Each `AppendEntries` checks just the previous entry (`prevLogIndex`, `prevLogTerm`); by induction (proof step by step: if one step holds and each step guarantees the next, all hold) the whole log matches. *(section 4)*

**`AppendEntries` RPC** — The leader's replication message (and heartbeat). *RPC* = a call to run a named function on another machine.

**Single-Decree Paxos vs Multi-Paxos** — *Single-Decree* agrees on one value in two phases (Prepare/Promise, then Accept/Accepted), costing 2 round-trips. *Multi-Paxos* repeats it for each slot of a log; once a stable leader exists it skips Phase 1, so each decision needs only **1 round-trip** (RTT = a message plus its reply). *(section 7)*

</details>

- Walk me through the Raft leader election process. How do randomized election timeouts prevent election deadlocks?
- What is the Log Matching Property in Raft, and how does the `AppendEntries` RPC enforce it inductively?
- Explain the difference between Single-Decree Paxos and Multi-Paxos. How does Multi-Paxos achieve 1 RTT commits in the steady state?

### Staff

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Raft Figure 8 problem** — A leader that replicates an entry from an *older term* to a majority might think it is committed; but a future leader with a higher last-entry term could still be elected and overwrite it. Hence leaders only commit entries of the *current* term by counting replicas; older entries become committed indirectly. *(section 5)*

**Pre-Vote optimization** — A node first asks "would you vote for me?" without raising its term; peers who still hear a healthy leader say no. This stops a node that is cut off in one direction (an *asymmetric partition*) from forcing the whole cluster into new elections. *(Deep Dive, section 1)*

**Asymmetric partition** — Communication works one way or only between some nodes.

**CockroachDB, Multi-Raft, Range Leases** — *CockroachDB* is a distributed SQL database. *Multi-Raft* runs one Raft group per data range (slice), so writes scale across machines. A *range lease* gives one node (the *leaseholder*) the exclusive time-limited right to serve reads for that range without involving the Raft log, so read speed doesn't depend on consensus latency. *(Real-World Example)*

**Latency** — The time an operation takes.

**Read scalability** — The ability to serve more reads by adding capacity.

</details>

- Explain the Raft Figure 8 problem. Why is a leader prohibited from directly committing log entries from previous terms by counting replicas?
- Describe the Pre-Vote optimization in Raft. What specific failure scenario does it prevent in networks with asymmetric partitions?
- How does CockroachDB implement Multi-Raft, and how do Range Leases decouple read scalability from Raft consensus latency?

### Principal

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**RFC (Request For Comments)** — A written design proposal that colleagues review and critique before it is built.

**etcd vs a custom Redis lock** — *etcd* is a consensus-backed store whose locks are tied to leases and give you revision numbers that can be used as fencing tokens. *Redis* is a very fast in-memory database; a lock built on a single Redis server (or the "Redlock" algorithm across several) offers no fencing token by default and can expire while a client is paused, so the review should highlight that risk. *In-memory* means kept in RAM (fast, lost on restart).

**Cluster-wide database migrations** — Changing the structure of a database (adding columns, tables) across all servers; must be done by exactly one worker at a time, so a lock is used.

**Martin Kleppmann's analysis on fencing tokens** — His argument that a lock lease can expire while a client is frozen (GC pause, VM stall); the storage must therefore reject stale tokens. *(section 9)*

**Production failure modes** — Realistic ways a design breaks when live (pauses, clock jumps, partitions).

**Linearizable, geo-distributed consensus store** — A database across continents where each operation appears instantaneous and in one global order. *Geo-distributed* = spread across geographic areas.

**Three regions** — US-East, US-West, EU-West (areas of a cloud provider).

**RTO and RPO** — *Recovery Time Objective*: how long you can be down after a disaster; *Recovery Point Objective*: how much recent data you can afford to lose. **RTO of 0, RPO of 0** means zero downtime and zero data loss, which consensus across regions (every committed write is on a majority of regions) approaches but pays for with cross-region latency.

**Lease management / clock drift vulnerability** — Lease-based reads depend on clocks; drift can make a stale leader believe its lease is valid. *(section 8; Failure Scenario 2)*

**Cross-region latency minimisation** — Reducing waits for distant acknowledgements (leader placement, leader leases, regional data ownership).

**Full regional blackout** — A whole region is offline. With three regions and a majority needing 2, the other two can continue; with only two regions they could not.

</details>

- You are reviewing an architectural RFC proposing to replace etcd with a custom Redis-based distributed lock for cluster-wide database migrations. Critically evaluate this design, cite Martin Kleppmann's analysis on fencing tokens, and present the production failure modes.
- Design a linearizable, geo-distributed consensus store spanning three regions (US-East, US-West, EU-West) with an RTO of 0 and an RPO of 0. Address lease management, clock drift vulnerability, cross-region latency minimization, and disaster recovery under a full regional blackout.

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Consensus objective** — Turn an asynchronous network of crash-prone servers into one fault-tolerant, linearizable state machine.
- *Asynchronous network* — no guaranteed message delay. *Linearizable* — behaves as if there were one copy and each operation happened instantly. *State machine* — a program that changes its data only by applying commands in a fixed order.

**Quorum principle** — Any two majorities share at least one node (`Q₁ ∩ Q₂ ≠ ∅`: the common members of two quorums are not empty), so history survives leadership changes. *(see "Mental Model")*

**Raft simplicity & invariants** — Raft = Leader Election + Log Replication + Safety. *Terms* act as *logical clocks* (counters that order events without trusting real clocks). Leaders *never overwrite their logs*; entries from *previous terms* are never committed by counting replicas.

**Pre-Vote defense** — Protects the cluster from a node that is cut off on one side and keeps raising its term.

**Linearizable reads** — Can't just be read from the leader's memory. *ReadIndex*: confirm with a majority heartbeat that you're still leader. *LeaseRead*: trust a time-limited lease; this needs *monotonic clocks* (clocks that never jump backwards, unlike wall-clock time).

**Fencing tokens** — Always-increasing numbers that storage checks to reject writes from a stalled former lock holder.

**Mutual exclusion** — Only one worker at a time may use something.

**Stale write** — A late write from someone who no longer has the right to write.

</details>

- **The Consensus Objective:** Transforming an asynchronous network of crash-prone servers into a unified, linearizable, fault-tolerant state machine.
- **The Quorum Principle:** Any two majorities intersect by at least one node ($Q_1 \cap Q_2 \neq \emptyset$), guaranteeing that historical commits are preserved across leadership transitions.
- **Raft Simplicity & Invariants:** Raft structures consensus into Leader Election, Log Replication, and Safety. Terms act as logical clocks. Leaders never overwrite their logs. Entries from previous terms are never committed directly by replica counting.
- **Pre-Vote Defense:** Protects clusters from asymmetric partitions where isolated nodes increment terms and repeatedly disrupt healthy leaders.
- **Linearizable Reads:** Cannot be served directly from leader cache without verification. Must use `ReadIndex` (heartbeat round-trip) or `LeaseRead` (time-bounded leases protected by monotonic clocks).
- **Fencing Tokens:** Distributed locks cannot guarantee mutual exclusion alone. Storage engines must validate monotonically increasing fencing tokens to reject stale writes from stalled workers.

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Checklist (✅)** — A list of things you should be able to explain after the chapter; the green tick marks each skill.

**FLP does not prevent practical consensus** — FLP only forbids *guarantees in every possible case* under pure asynchrony. Real systems keep safety always and rely on timeouts (with randomness) for liveness. *(section 1)*

**`RequestVote` and `AppendEntries` RPCs / log matching** — The vote-request and replication/heartbeat messages, and the check that ensures logs agree. *(sections 3–4)*

**Why 6 nodes are no better than 5** — Quorum of 6 is 4, so it tolerates only 2 failures, same as 5 (quorum 3). The sixth node costs more and gains nothing. *(Exercise 9)*

**Figure 8 edge case** — Committing an old-term entry just because a majority holds it can lead to it being overwritten later. *(section 5)*

**Storage-level fencing token checks** — The database rejects any write whose token is lower than the highest it has seen. *(section 9)*

**Split-brain writes / GC pauses** — Two parties both thinking they hold the lock, one of them having been frozen by a *garbage-collection pause* (a program freezing while it cleans up memory).

**Multi-Raft key ranges / horizontal write scalability** — One Raft group per range of keys, so write capacity grows as you add machines (*horizontal scaling* = adding more machines). *(Deep Dive)*

</details>

- ✅ The proof of why FLP does not prevent practical consensus in modern infrastructure
- ✅ The exact flow of `RequestVote` and `AppendEntries` RPCs and how log matching works
- ✅ The mathematical reason why 6 nodes offer zero availability benefit over 5 nodes
- ✅ How the Figure 8 edge case can lead to committed data being overwritten if previous term entries are committed by replica count
- ✅ How to design storage-level fencing token checks that prevent split-brain writes during GC pauses
- ✅ How Multi-Raft partitions key ranges to achieve horizontal write scalability

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter 24** — The next lesson, on distributed caching.

**Persistent consensus vs transient data tier** — *Persistent* data is saved safely on disk and must never be lost. The *transient* tier (a cache) stores temporary copies of data for speed; it can be thrown away and refilled.

**Distributed caching** — A fast shared store, spread over several machines, that keeps frequently used answers close at hand so you don't ask the slow database every time. **Redis** and **Memcached** are two popular cache programs (both keep data in memory).

**Cache invalidation** — Removing or updating cached copies when the real data changes, so the cache doesn't serve outdated values (famously hard).

**Cache topologies** — Different ways of connecting application, cache, and database:
- *Cache-aside*: the application checks the cache first; on a miss, reads the database and fills the cache.
- *Read-through*: the cache itself fetches from the database on a miss.
- *Write-through*: writes go to cache and database together, synchronously.
- *Write-behind*: writes go to the cache first and are saved to the database later (fast but risky).

**Cache stampede / thundering herd** — When a popular cache entry expires, thousands of requests hit the database at once to recompute it, possibly crashing it. **Single-flight** lets only the first request recompute while the others wait for its result. **Probabilistic early expiration (XFetch)** makes entries refresh themselves slightly early, at random, to avoid everybody expiring together.

**Cache penetration / Bloom filter** — Requests for data that does not exist always miss the cache and hit the database. A *Bloom filter* is a compact structure that can say "definitely not present" or "possibly present", quickly rejecting the impossible keys.

**Cache avalanche / TTL jitter** — Many entries expiring at once overloads the database. *TTL* (time to live) is an entry's lifetime; *jitter* adds random variation so expiries are spread out.

**Consistent hashing with virtual nodes** — A way of deciding which cache server stores which key that changes only a small share of keys when servers are added or removed; *virtual nodes* give each server many points on the "ring" to balance load.

**Cache sharding** — Splitting cached data over several cache servers.

**Write concurrency / consistency with databases** — Keeping the cache and the database from disagreeing while many writes arrive at once.

</details>

**Chapter 24 — Distributed Caching Internals & Consistency: Redis, Memcached, and Cache Invalidation at Scale.** Having mastered persistent consensus and linearizable storage, Chapter 24 explores the transient data tier: distributed caching. We will examine cache topologies (cache-aside, read-through, write-through, write-behind), cache stampede / thundering herd mitigation via single-flight and probabilistic early expiration (XFetch), cache penetration with Bloom filters, cache avalanche prevention with TTL jitter, consistent hashing with virtual nodes for cache sharding, and the ultimate distributed systems challenge: keeping caches consistent with relational and NoSQL databases under high write concurrency.
