# Chapter 2 — Concurrency & Parallelism

## Difficulty

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson of this curriculum (a curriculum is a planned sequence of lessons). This is Chapter 2. It builds on Chapter 1, but every term is explained again here so you can read it on its own.

**Advanced** — A difficulty label meaning the ideas go into fine detail that even many working programmers don't fully know. Don't be discouraged: every term is explained from scratch in these boxes, and it is normal to read the tricky parts twice.

</details>

Advanced

## Importance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Computer** — A machine that stores information and follows a list of very precise instructions to transform that information. Phones, laptops, game consoles, and the big machines that run websites are all computers.
- *Analogy:* a tireless, extremely fast clerk who does exactly what a written instruction sheet says — nothing more, nothing less.

**Hardware / software** — *Hardware* is the physical parts you could touch (chips, memory, disks, cables). *Software* is the instructions that tell the hardware what to do; it has no physical form.
- *Analogy:* hardware is a piano; software is the sheet music.

**Program** — One specific piece of software that does a job, e.g. a web browser or the code behind a shopping website. When a program has been started and is working, we say it is *running*.

**Machine / single machine** — Engineers often say "machine" to mean one computer. "A single machine" means one computer on its own.

**Network** — A set of computers connected (by cables, Wi-Fi, fibre optics) so they can send each other messages. The Internet is a giant network of networks.
- *Analogy:* a postal system between houses: each letter takes time to arrive and occasionally gets lost.

**Distributed system** — A system made of many computers that cooperate over a network to act like one service. Google Search, Netflix, and your bank's app are all distributed systems.
- *Why it matters:* this chapter's ideas are the single-computer version of the hardest problems in distributed systems.

**Concurrency** — Several pieces of work being "in progress" during the same stretch of time, so that their steps can mix together. It does not require them to be running at literally the same instant (that stronger idea is *parallelism*, explained in later sections).
- *Analogy:* one chef cooking three dishes at once: chop for dish A, stir dish B, check dish C, back to A. All three are "in progress" at the same time.
- *Why it matters:* the moment two pieces of work can touch the same data in an unpredictable mixed-up order, bugs appear. That is what this whole chapter is about.

**Simultaneously** — At the same time. In this chapter "multiple things happen simultaneously" covers both truly-at-the-same-instant and "overlapping in time".

**Coordination mechanism** — Any technique that makes several independent workers agree or take turns so they don't trip over each other (like traffic lights for cars).

**Consensus** — A way for several computers to agree on one value or decision (e.g. "who is the leader?", "which update came first?") even if some of them crash or messages get lost. Covered much later in the curriculum.

**Replication** — Keeping copies of the same data on several computers, so if one dies the data survives and the load can be shared.
- *Example:* your photos are stored on three different servers in a cloud service.

**Transaction / distributed transaction** — A *transaction* is a group of changes that must all happen or none happen (e.g. "take $50 from Alice AND give $50 to Bob"). A *distributed transaction* is the same, but the changes live on different computers, which makes "all or none" much harder.

**Exactly-once delivery** — A guarantee that a message sent between computers is processed exactly one time — not lost (zero times) and not duplicated (twice). It is famously hard to achieve over an unreliable network.

**Model (mental model)** — A simplified picture in your head of how something works, good enough to predict its behaviour. "A solid model of concurrency" means a clear picture of what can and cannot happen when work overlaps.

**"Must Know"** — The curriculum's highest importance rating: you should not skip this chapter.

</details>

**Must Know** — Concurrency is the root of distributed systems complexity. Every coordination mechanism in this curriculum — consensus, replication, distributed transactions, exactly-once delivery — exists because multiple things happen simultaneously. You cannot reason about these problems without a solid model of what concurrency means on a single machine first.

## Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prerequisites** — Things you are expected to know before starting. Here it points to Chapter 1, but the boxes in this chapter re-explain everything you need.

**Memory (RAM, Random Access Memory)** — The computer's short-term workspace: a huge row of numbered byte-sized boxes where running programs keep the data they are working on. It is fast but forgets everything when the power goes off.
- *Analogy:* a giant wall of numbered post-office boxes.

**Bit / byte** — A *bit* is a single 0 or 1, the smallest piece of information. A *byte* is 8 bits, enough to store one English letter or a number from 0 to 255.

**CPU (Central Processing Unit) / processor** — The chip that actually carries out a program's instructions, one tiny step at a time ("add these two numbers", "copy this value"), but billions of steps per second.
- *Analogy:* a cook following a recipe line by line, extremely fast.

**Operating system (OS) / kernel** — The *operating system* is the master program (Windows, macOS, Linux, Android) that manages the computer: it decides which program runs when and hands out memory. The *kernel* is its core, most privileged part.
- *Analogy:* the manager of a shared office building who hands out rooms, keys, and meeting slots.

**Process** — A running program together with its own private memory and resources, kept separate from other programs by the OS.
- *Analogy:* a company renting its own sealed office suite.

**Thread** — A single sequence of instructions being carried out inside a process. One process can have many threads, and they all share that process's memory.
- *Analogy:* several workers inside the same office suite, sharing the same filing cabinets, each following their own to-do list.
- *Why it matters:* because threads share memory, two of them can change the same data at the same time — the source of most bugs in this chapter.

**Memory hierarchy** — The ladder of storage types from tiny-and-fastest to huge-and-slowest: registers (inside the CPU) → caches (small fast memory near the CPU) → RAM → disk. Each step down is bigger but slower.

**Context switching** — The OS pausing one thread (saving where it was) and resuming another on the same CPU. It is how one CPU appears to run many things at once, and it costs a little time each switch.
- *Analogy:* a teacher helping several students in turn, bookmarking each one's place before moving to the next.

</details>

Chapter 1 — Computer Systems (processes, threads, memory hierarchy, context switching)

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block is long because it introduces the core vocabulary of the whole chapter; later blocks build on it.

**Thread** — One sequence of instructions running inside a program; a program can have many threads sharing the same memory. *(explained fully in "Prerequisites" above)*

**CPU core** — A modern CPU chip actually contains several independent processors called *cores*. Each core can run one thread at any given instant. A "4-core" laptop can truly run 4 threads at the same moment.
- *Analogy:* a kitchen with 4 chefs instead of 1.

**Concurrency** — Several tasks being in progress during the same period, with their steps possibly mixed together. *(explained fully in "Importance" above)*

**Parallelism** — Several tasks running at literally the same instant, which needs several cores. Concurrency is about *structure* (juggling many tasks); parallelism is about *execution* (many hands working at once).
- *Analogy:* one chef switching between 3 dishes = concurrency without parallelism. Three chefs each cooking one dish at the same moment = parallelism.

**Variable** — A named box in memory that holds a value which can change, like `balance = 1000`.

**Shared state / shared memory** — Data (variables) that more than one thread can read and change.
- *Analogy:* a single whiteboard in an office that everyone can write on.

**Race condition** — A bug where the result depends on the unlucky timing of which thread does its step first, and nobody controls that timing. The threads are "racing", and sometimes the wrong one wins.
- *Example:* two people both read a shared bank balance of $1,000, both subtract $500, both write back $500. One withdrawal vanished.
- *Why it matters:* race conditions produce wrong results only *sometimes*, which makes them very hard to find.

**"At the memory level"** — Looking at the actual reads and writes of individual memory boxes the CPU performs, rather than the high-level idea.

**Lock** — A software tool that lets only one thread at a time into a protected piece of code. A thread must *acquire* (take) the lock before entering and *release* (give back) it when leaving; others wait.
- *Analogy:* a single-occupancy bathroom door lock.

**Mutex (MUTual EXclusion lock)** — The most common kind of lock. "Mutual exclusion" means "if I'm in, you're out" — only one thread holds it at a time.

**Semaphore** — A lock-like tool with a counter that allows up to N threads in at once (not just one). When the counter is used up, newcomers wait.
- *Analogy:* a car park with N spaces and a display of free spaces; when it shows 0, cars queue at the gate.

**Monitor** — A combination of a mutex and a "waiting room": it protects some data so only one thread uses it at a time, and lets threads sleep until some condition becomes true (e.g. "wait until the queue is not empty"). In Java, every object has a built-in monitor.

**Internally** — How something works on the inside, as opposed to how you use it from the outside.

**Compare-and-swap (CAS)** — A special CPU instruction that says, in one unbreakable step: "if this memory box still holds the value I expect, replace it with my new value; otherwise, change nothing and tell me I failed."
- *Analogy:* editing a shared document only if nobody else edited it since you last looked; if they did, you re-read and try again.

**Lock-free programming** — Writing code where threads coordinate using CAS-like instructions instead of locks, so no thread ever has to wait for another to release a lock.

**Progress / progress failure** — *Progress* means the program keeps getting useful work done. A *progress failure* is when it stops doing so, even though it hasn't crashed.

**Deadlock** — Two or more threads each waiting forever for something the other holds. Nobody can move.
- *Analogy:* two cars meeting on a one-lane bridge, each refusing to reverse.

**Livelock** — Threads are busy (not stuck asleep) but keep reacting to each other without achieving anything.
- *Analogy:* two people in a corridor who both step left, then both step right, then both left… forever.

**Starvation** — One thread never gets its turn because others keep being chosen first.
- *Analogy:* a quiet customer at a busy bar who never gets served because louder customers always get noticed first.

**Java** — A very popular programming language (a strict, formal language for writing instructions to a computer), widely used for large business systems and websites. Most code examples in this chapter are in Java.

**JVM (Java Virtual Machine)** — The program that runs Java programs. It translates Java code into instructions for whatever real CPU it's on, and manages memory.

**Java Memory Model (JMM)** — The official rulebook that says when a change one Java thread makes to memory is guaranteed to be seen by another thread. Without these rules, the answer would depend on the hardware and be unpredictable.

**`volatile`** — A Java keyword (a reserved word with a fixed meaning in the language) you put on a variable to say "this is shared between threads; always make writes visible to other threads promptly and don't reorder around it."

**`synchronized`** — A Java keyword that wraps a block of code in a lock, so only one thread at a time can run it, and also makes its changes visible to the next thread that takes the same lock.

**happens-before** — The JMM's central rule: "if step A *happens-before* step B, then B is guaranteed to see everything A wrote." It is a guarantee about visibility and order, not simply about clock time.

**Thread pool** — A fixed team of threads created once and reused for many tasks, instead of creating a new thread for every task.
- *Analogy:* a taxi company with 10 cars that take turns serving customers, rather than building a new car for each ride.

**Event loop** — A single thread that runs in a circle: "wait for something to happen (data arrived, timer fired) → handle it quickly → wait again." It can juggle thousands of conversations without needing a thread for each.
- *Analogy:* a single receptionist answering whichever phone line lights up next.

**Actor model** — A design where the program is made of independent "actors", each with private data and an inbox of messages. Actors never touch each other's data; they only send messages.
- *Analogy:* office workers who never share a desk and only communicate by putting notes in each other's in-trays.

**Component** — One part of a larger system, such as one program or one service.

**Bridge (conceptual bridge)** — Here it means "the link that connects one topic to the next": single-computer concurrency leads naturally into distributed systems.

</details>

By the end of this chapter you will be able to:

1. Precisely define concurrency vs parallelism — and explain why the distinction matters.
2. Describe what a race condition is at the memory level, not just conceptually.
3. Explain what a mutex, semaphore, and monitor are, how they work internally, and how each can fail.
4. Explain compare-and-swap (CAS) and why it is the foundation of lock-free programming.
5. Describe the three forms of progress failure: deadlock, livelock, starvation — and how to prevent each.
6. Explain the Java Memory Model (JMM) and why `volatile`, `synchronized`, and `happens-before` exist.
7. Describe thread pools, event loops, and the actor model — and when to use each.
8. Explain why all these problems become **substantially harder** when the components are on different machines — the conceptual bridge to distributed systems.

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Concurrent programming** — Writing programs where several threads or tasks run at overlapping times. *(concurrency explained fully in "Importance" above; thread in "Prerequisites")*

**Interleave** — To mix the steps of two sequences together, like shuffling two decks of cards into one pile. Thread 1's steps and Thread 2's steps can end up in *any* mixed order.
- *Example:* Thread 1 does steps A1, A2; Thread 2 does B1, B2. Possible orders include A1 A2 B1 B2, A1 B1 A2 B2, B1 A1 B2 A2, and more.

**Memory write / visible** — A *write* puts a new value into a memory box. A write is *visible* to another thread once that thread, reading the same box, would actually get the new value. Surprisingly, this is not always instant (see "6. Memory Visibility & Ordering" below).

**Compiler** — A program that translates human-written code (like Java) into the low-level instructions a CPU executes.
- *Analogy:* a translator turning a recipe written in English into the cook's native language.

**Instruction / reorder instructions** — An *instruction* is one tiny CPU command ("load this value", "add 1"). To go faster, both the compiler and the CPU are allowed to change the order in which independent instructions run, as long as a *single* thread can't tell the difference. Other threads, however, *can* see the difference.
- *Analogy:* a cook who preheats the oven before chopping, even though the recipe lists chopping first — the meal is the same, but someone watching the kitchen sees a different order.

**Distributed programming** — Writing software that runs across many computers connected by a network. *(distributed system and network explained fully in "Importance" above)*

**Process** — A running program with its own private memory. *(explained fully in "Prerequisites" above)*

**Message / message passing** — A *message* is a packet of information one program sends to another over a network. *Message passing* is coordinating purely by sending messages, with no shared memory to look at.
- *Analogy:* coworkers in different cities who can only communicate by letter.

**Lost / delayed / duplicated messages** — Networks are imperfect: a message may never arrive (lost), arrive late (delayed), or arrive twice (duplicated, e.g. because it was resent when its first copy seemed lost).

**Global clock** — One clock that every computer agrees on exactly. It doesn't exist in practice: each computer's clock runs slightly fast or slow, so you can't reliably tell which of two events on different computers happened first.

**Node** — One computer (or one running program) in a distributed system.

**Fail / failure** — A computer or program stopping working: crashing, freezing, losing power, or being cut off from the network.

**Analogue** — Something that plays the same role in a different setting. "Every concept has a distributed analogue" = each single-computer idea has a matching multi-computer version.

**Mutex / distributed lock** — A *mutex* is a lock that lets one thread at a time into protected code. *(explained fully in "Learning Objectives" above)* A *distributed lock* is the same idea across many computers: only one computer at a time may do a certain job.

**Race condition / write-write conflict** — A *race condition* is a timing-dependent bug. *(explained fully in "Learning Objectives" above)* A *write-write conflict* is its distributed cousin: two computers change the same piece of data at about the same time, and the system must decide which change wins.

**Database / replicated database** — A *database* is a program specialised in storing, organising and retrieving data safely (like a super-powered spreadsheet that many programs can use at once). A *replicated database* keeps copies on several computers. *(replication explained fully in "Importance" above)*

**Deadlock / distributed deadlock** — Threads each waiting forever for the other. *(explained fully in "Learning Objectives" above)* A *distributed deadlock* is the same thing between programs on different computers.

**Memory visibility / replication consistency** — *Memory visibility* is the question "when does thread B see what thread A wrote?". *Replication consistency* is the distributed version: "when does copy B of the data reflect a change made to copy A?".

**Actor model** — Independent workers with private data that talk only via messages. *(explained fully in "Learning Objectives" above)*

**Microservices** — A way of building a large application as many small, separate programs ("services"), each doing one job and talking to the others over the network.
- *Example:* an online shop might have separate services for user accounts, product search, payments, and shipping.

</details>

Concurrent programming is hard on one machine because:
- Threads can interleave in any order
- Memory writes by one thread are not instantly visible to others
- Hardware and compilers reorder instructions

Distributed programming is harder still, because:
- Processes can interleave in any order **and** messages can be lost, delayed, or duplicated
- There is no shared memory — only message passing
- There is no global clock
- Any node can fail at any moment

Every concept in this chapter has a distributed analogue. Mutexes become distributed locks. Race conditions become write-write conflicts in replicated databases. Deadlocks become distributed deadlocks. Memory visibility becomes replication consistency. The actor model becomes microservices. 

**This chapter is the conceptual bridge from single-machine to distributed.**

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mental model** — A simplified picture in your head of how something works. *(explained fully in "Importance" above)*

**Concurrency / parallelism** — Dealing with many things at once (interleaved) vs. doing many things at literally the same instant (needs several cores). *(explained fully in "Importance" and "Learning Objectives" above)*

**Single-core CPU / multiple cores** — A processor with only one core can run only one thread at any instant; with several cores, several threads truly run together. *(core explained fully in "Learning Objectives" above)*

**Time-slicing** — How one core fakes running many threads at once: the OS gives each thread a tiny slice of time (a few milliseconds — thousandths of a second), then pauses it and gives the core to another thread, cycling so fast that it looks simultaneous.
- *Analogy:* a chess master playing 20 opponents by walking from board to board making one move at each.

**State / share state correctly** — *State* is the data a program is currently holding (balances, counters, lists). Sharing it *correctly* means that no matter how threads interleave, the data never ends up wrong.

**Memory ordering** — The rules about which order a thread's writes to memory are seen in by other cores. The hardware enforces some guarantees; others you must request explicitly. Explained in detail in "6. Memory Visibility & Ordering" below.

**OS primitives** — Basic building blocks the operating system provides to programs, such as locks and ways to put a thread to sleep and wake it up. "Primitive" means a basic piece that other things are built from.

**Lock** — A tool letting only one thread at a time into protected code. *(explained fully in "Learning Objectives" above)*

**Distributed system** — Many computers cooperating over a network. *(explained fully in "Importance" above)*

**Enforce** — To make a rule actually hold, automatically. On one computer the hardware itself guarantees certain things; between computers no hardware spans them, so every guarantee must be built in software from messages.

</details>

> **Concurrency is about dealing with multiple things at once. Parallelism is about doing multiple things at once. A single-core CPU can be concurrent (via time-slicing) but not parallel. Multiple cores give you both. The hard part is not making things run simultaneously — it is making them share state correctly.**

On a single machine, "shared state correctly" is enforced by hardware (memory ordering) and OS primitives (locks). In a distributed system, there is no hardware enforcing anything across machines — which is why distributed systems are fundamentally harder.

---

## Intuition

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Thread** — One worker following its own list of instructions inside a program, sharing memory with the other workers. Here each bank teller stands for one thread. *(explained fully in "Prerequisites" above)*

**Shared memory** — Data that several threads can read and change; here, the single cash drawer. *(explained fully in "Learning Objectives" above)*

**Coordination** — Making the workers take turns or agree, so their actions don't clash. *(explained fully in "Importance" above)*

**Read / write** — To *read* a value is to look at what's in a memory box without changing it. To *write* is to put a new value into it, replacing the old one.

**How to read the teller timeline** — Each line is one step, in the order they actually happen. Both tellers read $1,000 *before* either has written anything back, so both compute $500 and both write $500 — the second write simply overwrites the first. That is a "lost update".

**Race condition** — A bug where the result depends on uncontrolled timing between threads. *(explained fully in "Learning Objectives" above)*

**Lock / mutex / acquire / release** — A *lock* (the commonest kind is a *mutex*) allows only one thread into a protected area at a time. *Acquire* = take the lock (wait if someone else has it); *release* = give it back so the next thread can take it. *(explained fully in "Learning Objectives" above)*

**✓ (tick mark)** — Means "correct result".

**Distributed system / different machines** — Many computers working together over a network; here, two drawers in two buildings. *(explained fully in "Importance" above)*

**Out of order** — Messages arriving in a different order from the one they were sent in (e.g. "cancel order" arriving before "place order").

**Distributed consensus** — Several computers agreeing on one value or decision despite crashes and lost messages. *(consensus explained fully in "Importance" above)*

**Distributed transaction** — An all-or-nothing group of changes spread over several computers. *(explained fully in "Importance" above)*

**Saga pattern** — A way to do a long multi-step business operation across several services without one big all-or-nothing transaction: each step is done separately, and if a later step fails, earlier steps are undone by "compensating" actions.
- *Example:* booking a trip = book flight, book hotel, charge card. If charging the card fails, the saga cancels the hotel and the flight.

</details>

Imagine two bank tellers (threads) sharing one cash drawer (shared memory).

**Without coordination:**
```
Teller 1 reads balance: $1,000
Teller 2 reads balance: $1,000
Teller 1 withdraws $500, writes $500
Teller 2 withdraws $500, writes $500
Final balance: $500 (should be $0 — one withdrawal was lost)
```

This is a **race condition**. The fix is a lock on the drawer — only one teller can open it at a time.

**With a lock (mutex):**
```
Teller 1 acquires lock, reads $1,000, withdraws $500, writes $500, releases lock
Teller 2 acquires lock, reads $500, withdraws $500, writes $0, releases lock
Final balance: $0 ✓
```

Now imagine the bank has two drawers (distributed system) and the tellers are in different buildings (different machines). There's no shared lock. They can only communicate by message. The problem is now immensely harder — messages can be lost, delayed, or arrive out of order. That is exactly what distributed consensus, distributed transactions, and Saga patterns exist to solve.

---

## Visual Explanation

### Concurrency vs Parallelism

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Concurrency / parallelism** — Many tasks in progress and interleaved vs. many tasks running at the same instant. *(explained fully in "Importance" and "Learning Objectives" above)*

**CPU core** — One independent processor inside the CPU chip; it runs one thread at a time. *(explained fully in "Learning Objectives" above)*

**Time-sliced** — One core takes turns between threads in tiny time slices. *(explained fully in "Mental Model" above)*

**How to read the diagram** — Time flows left to right, like a ruler; `▶` marks the direction of time. `[T1]` means "Thread 1 is running during this stretch", `[T2]` likewise for Thread 2. In the top picture there is one line (one core) and T1/T2 alternate on it. In the bottom picture there are two lines (Core 0 and Core 1), each running one thread, at the same moment. The `━━━` lines are just decoration underlining the title. "Core 0" is the first core: programmers usually start counting at 0.

**Synchronization** — Any technique that controls how threads take turns or see each other's changes (locks, atomic operations, etc.), so shared data stays correct.

**Reproduce (a bug)** — Make the bug happen again on purpose, so you can study and fix it. Timing bugs are hard to reproduce because the exact interleaving rarely repeats.

**Race condition** — A timing-dependent bug. *(explained fully in "Learning Objectives" above)*

</details>

```
CONCURRENCY (1 CPU core, 2 threads — time-sliced)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Timeline:  ──[T1]──[T2]──[T1]──[T2]──[T1]──[T2]──▶
           Threads interleave but never truly simultaneous

PARALLELISM (2 CPU cores, 2 threads — simultaneous)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Core 0:    ──────────[T1]──────────────────────────▶
Core 1:    ──────────[T2]──────────────────────────▶
           Both run at the exact same instant
```

Both create the need for synchronization. Parallelism makes certain bugs — like race conditions — much more likely and harder to reproduce.

### The Race Condition at the Memory Level

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Shared variable** — A named memory box that several threads can read and write. *(variable and shared state explained fully in "Learning Objectives" above)*

**`counter = 0`** — "The variable called *counter* currently holds 0." In code, `=` means "store this value", not "is equal to".

**`counter++`** — Shorthand (in Java, C, JavaScript and others) for "add 1 to counter". It looks like one action but, as the diagram shows, it is really three.

**Compile / compiles to** — Translating human-written code into the CPU's tiny instructions. *(compiler explained fully in "Why This Matters" above)*

**Register** — A tiny storage slot *inside* the CPU core, holding one number. The CPU can only do arithmetic on values in registers, so it must first copy a value in from memory, change it, then copy it back.
- *Analogy:* the few things a cook can hold in their hands; ingredients must be picked up from the shelf (memory) before being used.

**LOAD / ADD / STORE** — Three typical CPU instructions. `LOAD counter → register` copies the value from memory into a register. `ADD register, 1` adds 1 to the register. `STORE register → counter` copies the register's value back into memory. The arrow `→` means "goes into".

**How to read the interleaving table** — Each row is one moment in time, top to bottom. The left column is what Thread 1 does, the middle is Thread 2, the right is what's in memory afterwards. Thread 2 loads 0 *before* Thread 1 stores 1, so both compute 1 and both store 1. Two increments, but the counter only went up by one.

**Interleaving** — The particular mixed-up order in which two threads' steps actually happened. *(explained fully in "Why This Matters" above)*

**Increment** — Increase by one.

**Atomic** — From the Greek for "uncuttable": an *atomic* operation happens as one indivisible step, so no other thread can ever see or sneak in at a halfway point. `counter++` is *not* atomic because another thread can act between its LOAD and its STORE.
- *Analogy:* a bank transfer must be atomic: you never want a moment where the money has left one account but not yet arrived in the other.

**"Not a language bug"** — The problem isn't a mistake in Java or any programming language; it comes from how CPUs physically work (copy in, change, copy out).

</details>

```
Shared variable: counter = 0
Two threads both execute: counter++

What counter++ actually compiles to (3 instructions):
  LOAD  counter → register
  ADD   register, 1
  STORE register → counter

Interleaving that causes the bug:
────────────────────────────────────────────────────────
Thread 1              Thread 2              counter
────────────────────────────────────────────────────────
LOAD counter → 0                            0
                    LOAD counter → 0        0
ADD 0 + 1 = 1                               0
STORE 1 → counter                           1
                    ADD 0 + 1 = 1           1
                    STORE 1 → counter       1  ← WRONG!
────────────────────────────────────────────────────────
Expected: 2. Actual: 1. One increment was lost.
```

This is not a language bug. It is a physical consequence of the fact that increment is not atomic — it requires three distinct operations that another thread can interleave between.

---

## Core Concepts

### 1. Concurrency vs Parallelism

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Concurrency / parallelism** — Interleaved progress vs. truly simultaneous execution. *(explained fully in "Importance" and "Learning Objectives" above)*

**Task** — One unit of work a program needs to do, such as "answer this web request" or "resize this photo".

**Scheduler / OS time-slicing** — The *scheduler* is the part of the operating system that decides which thread runs on which core and for how long. Time-slicing is it handing out short turns. *(time-slicing explained fully in "Mental Model" above)*

**Event loop** — One thread that repeatedly waits for "something happened" and handles it. *(explained fully in "Learning Objectives" above)*

**Connection** — An open two-way communication line between two programs over a network, e.g. between your browser and a website, which stays open while they talk.

**Web server** — A program (and the computer it runs on) that answers requests from web browsers and apps, e.g. sending back a web page.

**Multi-core / one thread per core** — A CPU with several cores, running exactly one thread on each so they all work in parallel without taking turns.

**Responsiveness** — How quickly a program reacts to you (or to a request), rather than freezing while it does something else.

**Utilization** — How much of the time a resource (like a CPU core) is doing useful work rather than sitting idle. 100% utilization = always busy.

**I/O (Input/Output) / I/O wait** — *I/O* is any communication between the computer's processor and the outside world: reading or writing disk files, sending or receiving network data. These are very slow compared with the CPU. An *I/O wait* is time spent waiting for such an operation to finish.
- *Example:* asking a database on another computer for a record may take 5 ms — enough time for a core to do millions of calculations.

**Speed-up / compute** — *Speed-up* is how many times faster something finishes. *Compute* means calculation work done by the CPU (as opposed to waiting for I/O).

**Deadlock** — Threads waiting on each other forever. *(explained fully in "Learning Objectives" above)*

**Cache / cache coherence overhead** — A *cache* is a small, very fast memory sitting next to each core that keeps copies of recently used data from RAM. When several cores each have their own copy of the same data, the hardware must keep the copies in agreement — *cache coherence*. The extra work and delay this takes is the *overhead* (extra cost).
- *Analogy:* several people each holding a photocopy of the same document; whenever someone edits theirs, everyone else must throw theirs away and fetch a fresh copy.

**Design property vs runtime property** — A *design property* is something true about how the code is written and organised. A *runtime property* is something that depends on what actually happens when the program runs on a particular machine (e.g. how many cores it has).

</details>

| Property | Concurrency | Parallelism |
|----------|------------|-------------|
| Definition | Multiple tasks are in-progress simultaneously (may alternate) | Multiple tasks execute at the exact same instant |
| Requires | A scheduler (OS time-slicing) | Multiple CPU cores |
| Example | Single-core event loop handling 1,000 connections | Multi-core web server with one thread per core |
| Benefit | Responsiveness, utilization during I/O waits | Speed-up via simultaneous compute |
| Risk | Race conditions, deadlocks | Race conditions, cache coherence overhead |

**The critical insight:** Concurrency is a *design property* — you structure your program to handle multiple things. Parallelism is a *runtime property* — the hardware executes things simultaneously. You can have concurrency without parallelism (single-core, time-sliced). You cannot have meaningful parallelism without concurrency.

---

### 2. Threads — A Refresher with Deeper Detail

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Thread / unit of execution / siblings** — A thread is one sequence of instructions running inside a program. *(explained fully in "Prerequisites" above)* "Unit of execution" = the thing that actually gets run. "Siblings" = other threads in the same process, which share its memory.

**Register** — A tiny storage slot inside the CPU core. *(explained fully in "The Race Condition at the Memory Level" above)*

**Stack / stack pointer** — Each thread has its own *stack*: a region of memory where it keeps its local notes — the variables of the function it's currently running and where to return to when that function finishes. The *stack pointer* is a register holding the address (location number) of the top of that stack.
- *Analogy:* a pile of sticky notes: each time you start a sub-task you add a note on top; when it's done you remove it and carry on with the one below.

**Kernel stack / user-space stack** — The *kernel* is the core, privileged part of the operating system. *(explained fully in "Prerequisites" above)* Code running normally is in *user space* (limited permissions); code running inside the kernel is in *kernel space*. Each thread has one stack for each mode.

**Syscall (system call)** — A request from a program to the kernel to do something it isn't allowed to do itself, like read a file, send network data, or create a thread.
- *Analogy:* a hotel guest asking the front desk to open the safe.

**Schedulable entity** — Something the scheduler can choose to run on a core. *(scheduler explained fully in "1. Concurrency vs Parallelism" above)*

**Sequential execution** — Running steps one after another, in order.

**Instruction boundary** — The point between two CPU instructions. A thread can be paused after any instruction, so another thread may run in between any two steps.

**Linux** — A free, widely used operating system that runs most of the world's servers (and, in modified form, Android phones).

**`pthread_create`** — The standard function in C programs on Linux/Unix for creating a new thread ("p" for POSIX, the standard it comes from).

**`≈`** — "Approximately equal to".

**µs (microsecond) / ms (millisecond) / ns (nanosecond)** — A *millisecond* is one thousandth of a second; a *microsecond* is one millionth; a *nanosecond* is one billionth. So 5–10 µs is 0.000005–0.00001 seconds.
- *Analogy for scale:* if 1 ns were 1 second, 1 µs would be about 17 minutes and 1 ms about 11.5 days.

**`clone()`** — The Linux system call that actually creates a new thread (or process) inside the kernel.

**Virtual memory / VA (virtual address) / reserved** — Each process sees its own private, imaginary range of memory addresses (*virtual addresses*); the OS maps them to real RAM only when actually used. *Reserving* 1–8 MB of address space for a stack costs almost no real RAM until the thread uses it.

**MB (megabyte)** — About a million bytes. (KB ≈ a thousand bytes, GB ≈ a billion.)

**TLS (thread-local storage)** — A small area of memory where each thread keeps its own private copy of certain variables, invisible to other threads. (Not to be confused with the web-security "TLS".)

**Scheduler registration** — Telling the OS scheduler that a new thread exists so it can start giving it turns on a core.

**Thread-per-request** — A design where a server creates a brand-new thread for every incoming request and throws it away afterwards.

**Request** — A message asking a server to do something, e.g. "send me this web page".

**RPS (requests per second) / 10K** — How many requests a server handles each second. "K" means thousand, so 10K RPS = 10,000 requests every second.

**`×` and the arithmetic** — `×` means "multiplied by". 5–10 µs per thread × 10,000 threads per second = 50,000–100,000 µs = 50–100 ms of work every second, i.e. 5–10% of one core spent only on creating threads.

**Overhead** — Extra cost spent on housekeeping rather than useful work. *(explained fully in "1. Concurrency vs Parallelism" above)*

**Thread pool** — A team of threads created once and reused. *(explained fully in "Learning Objectives" above)*

</details>

From Chapter 1: a thread is a unit of execution sharing memory with siblings.

**What the CPU sees:** a thread is just a set of registers plus a stack pointer. Switching between threads means saving those registers and loading another set.

**What the OS sees:** a thread is a schedulable entity with a kernel stack (for syscall handling) and a user-space stack (for regular code).

**What the program sees:** a path of sequential execution that can interleave with other threads at any instruction boundary.

**Thread creation cost (Linux):**
```
pthread_create overhead ≈ 5–10 µs
→ kernel clone() syscall
→ stack virtual memory allocation (1–8 MB VA reserved)
→ TLS (thread-local storage) initialization
→ scheduler registration
```

For high-frequency thread creation (e.g., thread-per-request at 10K RPS), this overhead (5–10 µs × 10K = 50–100 ms/sec of pure thread-creation work) is unacceptable. **Thread pools solve this by reusing threads.**

---

### 3. Locks — Mutexes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block covers the three sub-sections below it as well.

**Lock / mutex / acquire / release (hold, lock, unlock)** — A tool that only one thread can hold at a time; take it before touching shared data, give it back after. *(explained fully in "Learning Objectives" and "Intuition" above)*

**Pseudocode** — The first code box isn't real code in any language; it's a simplified sketch ("pseudo" = imitation) showing the idea.

**`struct`** — From the C language: a bundle of several named values kept together as one item. Here a mutex is a bundle of a `state` number and a `waiters` list.

**`atomic_int`** — A whole number (*int* = integer = whole number) that can only be read or changed atomically. *(atomic explained fully in "The Race Condition at the Memory Level" above)*

**`//` comment** — Everything after `//` on a line is a note for humans; the computer ignores it.

**State 0 / 1 / 2** — The mutex's number means: 0 = free, 1 = taken with nobody waiting, 2 = taken and some threads are waiting.

**Queue / wait queue / waiters** — A *queue* is a waiting line: first in, first out. A *wait queue* is the list of threads sleeping until the lock is free; those threads are the *waiters*.

**`lock():` / `unlock():`** — The two operations a mutex offers. The `()` marks them as *functions* (named, reusable sets of instructions you can *call* — i.e. run — by name).

**CAS (compare-and-swap) and `CAS(state, 0 → 1)`** — A single CPU instruction: "if the value is still what I expect, replace it; otherwise fail". *(explained fully in "Learning Objectives" above)* `CAS(state, 0 → 1)` means "if state is 0 (free), set it to 1 (mine)", in one unbreakable step.

**Fast path / slow path** — The *fast path* is the quick route taken in the common, easy case (lock is free). The *slow path* is the expensive route for the harder case.

**Uncontended / contended / contention** — *Contention* is competition: several threads wanting the same lock at the same time. *Uncontended* = nobody else wanted it; *contended* = others were competing.

**Spin / spin briefly** — Instead of going to sleep, the thread loops rapidly re-checking "is it free yet?". Spinning wastes CPU but avoids the cost of sleeping and waking if the wait is very short.
- *Analogy:* standing by the bathroom door and trying the handle every second, instead of going back to your desk.

**futex (Fast Userspace muTEX) / `futex(WAIT)` / `futex(WAKE)`** — A Linux system call used to build locks. `futex(WAIT)` asks the kernel to put this thread to sleep until the lock might be free; `futex(WAKE)` asks it to wake one of the sleepers. Its name comes from the design: free locks are handled without the kernel; the kernel is only involved when a thread must sleep or be woken.

**Suspend / park / wake** — To *suspend* (or *park*) a thread is to put it to sleep so it uses no CPU. To *wake* it is to make it eligible to run again.

**Kernel call / descend into the kernel** — Making a system call: crossing from the program into the OS kernel. It costs far more than an ordinary instruction (hundreds of ns to microseconds). *(syscall explained fully in "2. Threads" above)*

**User space** — Normal program territory, outside the kernel. *(explained fully in "2. Threads" above)*

**ns / µs** — Billionths / millionths of a second. *(explained fully in "2. Threads" above)* So 10–30 ns (free lock) vs. 1–5 µs (sleep and wake) is roughly a 100-fold difference.

**Java** — A popular programming language; its programs run on the JVM. *(explained fully in "Learning Objectives" above)*

**`synchronized` block** — Java's built-in way to lock: `synchronized(x) { ... }` means "take the lock that belongs to object `x`, run the code in the braces, then release it". *(explained fully in "Learning Objectives" above)*

**Object** — In languages like Java, a bundle of data plus the operations that work on it, created from a *class* (a blueprint). Every Java object also secretly carries a built-in lock (its *monitor*).

**`ReentrantLock`** — A Java lock class you create and use explicitly (`lock()` / `unlock()`), with more options than `synchronized`. *Reentrant* means the thread that already holds it can take it again (e.g. when a locked function calls another locked function) without deadlocking itself; it just has to release it the same number of times.

**"From Chapter 1 reference: java/03"** — A pointer to another document in this collection where Java's locking internals are described. You don't need it to follow this chapter.

**Biased locking** — An old Java optimisation that assumed a lock would only ever be used by one thread and made that case almost free. *Note:* it was disabled by default and deprecated in JDK 15 and fully removed in JDK 18; the text's "removed in JDK 15+" is shorthand for that.

**JDK (Java Development Kit) / "JDK 15+"** — The package you install to build and run Java programs. Its versions are numbered; "15+" means version 15 and later.

**Single-threaded** — Used by only one thread.

**Thin / lightweight lock, object header, mark word** — Every Java object starts with a small hidden *header* of bookkeeping data; one part of it, the *mark word*, can record lock information. A *thin* (lightweight) lock is taken by doing a single CAS on that mark word — fast, and fine when there's no competition.

**Inflated / heavyweight lock, ObjectMonitor** — When threads actually compete, the JVM "inflates" the lock into a full *ObjectMonitor*: a separate structure with a wait queue that uses the OS (futex) to put threads to sleep. Slower, but it can handle many waiters.

**Trylock with timeout / `tryLock(timeout)`** — "Try to take the lock, but if I can't get it within this much time, give up and tell me", instead of waiting forever. A *timeout* is a maximum time limit for waiting.

**Interruptible lock acquisition** — While waiting for the lock, another part of the program can *interrupt* (politely cancel) the waiting thread so it stops waiting.

**Fairness / FIFO (First In, First Out)** — A *fair* lock gives itself to waiting threads in arrival order (first come, first served = FIFO). This prevents any thread waiting forever, but is slower overall because the lock can't be handed to whichever thread is ready fastest.

**Starvation** — A thread never getting its turn. *(explained fully in "Learning Objectives" above)*

**Throughput** — How much work gets done per unit of time, e.g. requests per second.
- *Analogy:* how many cars per hour pass through a toll booth.

**Condition variable / `Condition` interface / wait / notify** — A *condition variable* lets a thread holding a lock say "I'll sleep until someone tells me the situation changed" (*wait*), and another thread say "the situation changed, wake up" (*notify* / signal). An *interface* in Java is a named list of operations a class promises to provide.
- *Example:* a consumer thread waits on "queue not empty"; a producer adds an item and signals it.

**Fine-grained / coarse-grained** — Like sand grains: *coarse* = few big pieces, *fine* = many small pieces. Coarse-grained locking uses one lock for everything; fine-grained uses many locks each guarding a small part.

**Lock granularity** — How much data each lock protects (one lock for everything vs. one per small piece).

**Map / `map.get(key)` / `map.put(key, value)`** — A *map* is a data structure (a way of organising data in memory) that stores pairs: a *key* you look up by, and a *value* stored with it — like a dictionary (word → definition). `get(key)` looks up the value; `put(key, value)` stores or replaces it. The `.` means "use this operation of this object".

**`synchronized(this)`** — `this` means "the current object"; so this takes the current object's own lock.

**`{ }` braces / `;` semicolon** — In Java, braces group statements into a block; a semicolon ends a single statement.

**`ConcurrentHashMap`** — Java's built-in map designed to be used by many threads at once. A *hash map* stores items in many *buckets* (slots) chosen by a calculation (a *hash*) on the key, so lookups are very fast.

**Bucket / segment / per-node locking** — A *bucket* is one slot of a hash map. Older versions of `ConcurrentHashMap` split the map into 16 *segments*, each with its own lock; modern versions lock just the individual bucket being changed (and use CAS when possible). Threads touching different buckets don't block each other.

**Lock striping / N** — Dividing data into N parts ("stripes"), each with its own lock. N is just "some number". With N stripes, up to N threads can work at once if they hit different stripes.

**Scales** — Grows smoothly as you add more resources (here: more threads → more work done).

**Database buffer pool** — The area of memory where a database keeps copies of recently used parts of its files, to avoid slow disk reads.

**Message broker / partition table** — A *message broker* is a program that receives messages from senders and stores them until receivers collect them (Kafka is a well-known one). Its data is split into *partitions*, tracked in a table.

</details>

A **mutex** (mutual exclusion lock) ensures only one thread can hold it at a time.

#### How a Mutex Works Internally

```
struct mutex {
    atomic_int state;  // 0 = unlocked, 1 = locked, 2 = locked+waiters
    wait_queue waiters;
};

lock():
  CAS(state, 0 → 1)   // fast path: uncontended
  if CAS fails:
    spin briefly (hope holder releases quickly)
    if still locked:
      futex(WAIT)      // suspend thread in kernel — expensive

unlock():
  CAS(state, 1 → 0)   // fast path: no waiters
  if waiters:
    futex(WAKE)        // wake one waiter — kernel call
```

**Key insight:** The fast path (uncontended lock) is handled entirely in user space with a single CAS instruction — roughly 10–30 ns. Only on contention does the thread descend into the kernel via `futex()` — adding ~1–5 µs. This is why highly contended locks are expensive: every thread must call into the kernel to sleep and be woken.

#### Java's `synchronized` / `ReentrantLock`

Java's `synchronized` block goes through several states (from Chapter 1 reference: java/03):
1. **Biased locking** (removed in JDK 15+): assumes single-threaded use
2. **Thin/lightweight lock:** CAS on object header mark word — fast, uncontended
3. **Inflated/heavyweight:** ObjectMonitor backed by OS futex — slow, contended

`ReentrantLock` gives you:
- Trylock with timeout (`tryLock(timeout)`)
- Interruptible lock acquisition
- Fairness option (FIFO queue — prevents starvation but reduces throughput)
- Condition variables (`Condition` interface) for fine-grained wait/notify

#### Lock Granularity

**Coarse-grained locking:** one lock protects everything. Simple, but limits parallelism.

```java
// Coarse: lock the whole map
synchronized(this) {
    map.get(key);
    map.put(key, value);
}
```

**Fine-grained locking:** multiple locks protect different portions. Higher parallelism, higher complexity, higher risk of deadlock.

```java
// Fine: ConcurrentHashMap uses per-bucket locking (16 segments historically, per-node now)
// Multiple threads can read/write different buckets simultaneously
```

**Lock striping:** `ConcurrentHashMap`'s approach — divide the data structure into N segments, each with its own lock. Parallelism scales with N up to N threads. Used in database buffer pools, message broker partition tables.

---

### 4. Semaphores

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Semaphore** — A lock-like tool with a counter allowing up to N holders at once. *(explained fully in "Learning Objectives" above)*

**Generalization** — A broader version of something. A mutex allows 1 holder; a semaphore allows any chosen number N, so a mutex is the special case N = 1.

**Block / blocked thread** — To *block* is to stop and wait (asleep) until something happens. A blocked thread uses no CPU.

**Counting semaphore / initial value N** — A semaphore that starts with a count of N (the number of available "permits").

**`acquire()` / `release()`, decrement / increment** — `acquire()` takes one permit: *decrement* (subtract 1 from) the counter; if that leaves it below 0, wait. `release()` returns a permit: *increment* (add 1 to) the counter and wake one waiting thread if any.
- *Example:* N = 3. Three threads acquire (count 3 → 0). A fourth calls acquire (count −1) and waits. One of the first three releases (count 0) and the fourth is woken.

**`<`, `>`** — "Less than", "greater than". `N>1` means N is bigger than 1.

**Binary semaphore** — A semaphore with N = 1: one holder at a time, like a mutex. *(mutex explained fully in "Learning Objectives" above)*

**Concurrent holders** — Threads holding a permit at the same time.

**Connection / connection pool / pool size / exhausted** — A *connection* is an open communication line to another program, e.g. to a database. *(explained fully in "1. Concurrency vs Parallelism" above)* Opening one is slow, so programs keep a *pool* of ready-made connections and lend them out. *Pool size* is how many there are; *exhausted* means all are in use.

**Rate limiting** — Restricting how much of something is allowed, e.g. "at most 50 requests being processed at once" or "at most 1,000 per second", to protect a system from overload. "Local" means within one computer.

**Request** — A message asking a server to do something. *(explained fully in "2. Threads" above)*

**Producer-consumer / buffer** — A common pattern: *producer* threads create items and put them into a shared holding area (*buffer*) with a fixed number of slots; *consumer* threads take items out and process them.
- *Analogy:* bakers putting loaves on a shelf with 10 spaces, and shop assistants taking them off to sell. Bakers must stop when the shelf is full; assistants must wait when it's empty.

**`empty = Semaphore(N)` / `full = Semaphore(0)`** — Creates two semaphores: `empty` counts free slots (starts at N, all empty); `full` counts filled slots (starts at 0). The producer takes an empty slot and announces a full one; the consumer does the reverse. The two columns in the code box are the producer's and consumer's steps side by side.

**Ownership** — Who is allowed to give the lock back. A mutex is "owned" by the thread that took it — only that thread may unlock it. A semaphore permit has no owner — any thread can release one, which makes it usable as a signal between threads.

**Signaling** — One thread telling another "something happened, you can go now".

**Critical section** — A piece of code that touches shared data and therefore must be run by only one thread at a time.
- *Example:* the "read balance, subtract, write balance" steps in the bank-teller example.

</details>

A **semaphore** is a generalization of a mutex: a counter that blocks when it reaches zero.

```
Counting semaphore with initial value N:
  acquire():  decrement counter; if < 0, block thread
  release():  increment counter; if waiters exist, wake one

Binary semaphore (N=1): equivalent to a mutex
Counting semaphore (N>1): allows N concurrent holders
```

**Use cases:**
- **Connection pooling:** semaphore initialized to pool size — threads block when pool is exhausted
- **Rate limiting (local):** allow at most N requests simultaneously
- **Producer-consumer:** a full/empty pair of semaphores coordinates buffer access

```
Producer-consumer with semaphores:
  empty = Semaphore(N)    // N empty slots available
  full  = Semaphore(0)    // 0 full slots initially

  producer:               consumer:
    empty.acquire()         full.acquire()
    put item in buffer      take item from buffer
    full.release()          empty.release()
```

**Semaphore vs Mutex:** A mutex has *ownership* — only the thread that locked it can unlock it. A semaphore has no ownership — any thread can `release()`. This makes semaphores useful for signaling between threads (producer signals consumer) and mutexes for protecting critical sections.

---

### 5. Atomic Operations & Compare-and-Swap (CAS)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block also covers "The ABA Problem" below.

**Atomic operation** — An action that happens as one indivisible step; no other thread can see it half-done. *(explained fully in "The Race Condition at the Memory Level" above)*

**Partial state** — A half-finished situation, e.g. a value that has been read but not yet written back.

**Hardware-atomic** — Atomicity guaranteed by the CPU chip itself, via special instructions.

**x86 / x86-64** — The family of CPU designs made by Intel and AMD, used in most desktop PCs, laptops and servers. x86-64 is its modern 64-bit version.

**`LOCK ADD` / `CMPXCHG` / `XCHG`** — Names of x86 instructions (written in *assembly language*, the human-readable form of CPU instructions). `LOCK` is a prefix that makes the following instruction atomic across all cores. `CMPXCHG` = "compare and exchange" (the instruction CAS is built on). `XCHG` = swap a register's value with a memory value atomically.

**CAS (compare-and-swap)** — "If the value is still what I expect, replace it; otherwise fail and tell me the current value", all as one step. *(explained fully in "Learning Objectives" above)*

**Address / `*address`** — An *address* is the number identifying a memory box (like a house number). `*address` (C-style notation) means "the value stored at that address".

**`==`** — "Is equal to?" — a comparison that's either true or false. (Single `=` means "store".)

**`return` / SUCCESS / FAILURE** — `return` ends a function and hands a result back to whoever called it. Here the result says whether the swap happened.

**Lock-free data structure / non-blocking synchronization** — Data structures (lists, queues, counters) that many threads can use safely without any locks — threads never sleep waiting for each other, they just retry with CAS. *(lock-free explained fully in "Learning Objectives" above)*

**`AtomicInteger`** — A Java class holding a whole number that supports atomic operations such as CAS.

**`new AtomicInteger(0)`** — `new` creates a fresh object from a class; here an atomic integer starting at 0. `AtomicInteger counter = ...` declares a variable named `counter` of that type and stores the new object in it.

**`int expected, updated;`** — Declares two whole-number variables. `int` is Java's basic whole-number type.

**`do { ... } while (condition);`** — A loop: run the block once, then repeat it as long as the condition is true.

**`counter.get()`** — Reads the current value.

**`counter.compareAndSet(expected, updated)`** — Java's CAS: if `counter` still equals `expected`, set it to `updated` and return true; otherwise return false.

**`!`** — "Not". `while (!counter.compareAndSet(...))` means "keep looping while the CAS did *not* succeed".

**Line by line** — Read the current value; compute value + 1; try to swap it in only if nobody changed it meanwhile; if someone did, start over with the fresh value.

**Syscall** — A request to the OS kernel; costly. *(explained fully in "2. Threads" above)* The CAS loop never makes one.

**Cache line** — Memory moves between RAM and the CPU's caches in fixed chunks of (usually) 64 bytes called *cache lines*. To change any byte, a core must take exclusive ownership of the whole line, pulling it away from other cores. *(cache explained fully in "1. Concurrency vs Parallelism" above)*

**Memory barrier** — A CPU instruction that forces earlier memory operations to complete (or become visible) before later ones; it stops reordering across that point. Explained in detail in "6. Memory Visibility & Ordering" below.

**Contention / high contention** — Many threads competing for the same thing. *(explained fully in "3. Locks — Mutexes" above)* With a CAS loop, high contention means many failed attempts.

**CPU cycle** — One tick of the CPU's internal clock; the basic beat in which it does work (a 3 GHz CPU does 3 billion cycles per second). "Cycles wasted" = CPU time spent retrying instead of doing useful work.

**`LongAdder`** — A Java class for a counter updated by many threads. Internally it keeps several separate sub-counters (*cells*) so threads mostly update different ones, and adds them up when you ask for the total. *Stripes across multiple cells* = spreads the updates over those sub-counters. `long` is Java's 64-bit whole-number type (it can hold much bigger numbers than `int`).

**The ABA problem** — CAS only checks "is the value the same as before?". If another thread changed it from A to B and back to A, the CAS can't tell anything happened and succeeds when it perhaps shouldn't.
- *Analogy:* you leave your coffee on a table; someone drinks it and refills the cup with a different coffee. You come back, see a full cup, and assume nothing changed.

**Stack (data structure)** — A pile of items where you add and remove only at the top (last in, first out), like a stack of plates. (Different from a thread's stack, though built on the same idea.)

**Pointer / node / freed / allocated / relink** — A *pointer* is a variable holding a memory address, "pointing at" some data. A *node* is one item in a linked structure, containing data plus a pointer to the next node. *Allocating* memory = reserving a chunk for new data; *freeing* = giving it back for reuse. A new node can be allocated at the very same address as a freed one, so a pointer comparison sees "the same" A. *Relinking* = changing pointers so the structure connects differently — here, wrongly reconnecting a node that was already thrown away.

**Stamp / version counter / `AtomicStampedReference`** — Fix for ABA: attach a counter (*stamp*) that increases on every change. The CAS must match both the value and the stamp. A→B→A now looks like A(v1)→B(v2)→A(v3), so the stale CAS for A(v1) fails. `AtomicStampedReference` is the Java class that pairs a reference with such a stamp. (A *reference* in Java is essentially a safe pointer to an object.)

**Entity / logical address** — An *entity* is some thing the system tracks (a user, an order, a lock). Its *logical address* is the name or key by which it's found, rather than a physical memory location.

**Fencing token** — In distributed systems: a number that increases every time a lock is granted. Anyone storing data checks the token and rejects requests carrying an older token — the distributed equivalent of the stamp.

</details>

**Atomic operations** are operations guaranteed to complete without interruption — no thread can observe a partial state.

Modern CPUs provide hardware-atomic operations:
- `LOCK ADD` — atomic increment (x86)
- `CMPXCHG` — compare-and-exchange (the basis of CAS)
- `XCHG` — atomic swap

**Compare-and-Swap (CAS):**
```
CAS(address, expected, new_value):
  atomically:
    if *address == expected:
      *address = new_value
      return SUCCESS
    else:
      return FAILURE (current value returned)
```

CAS is the foundation of all lock-free data structures and non-blocking synchronization.

**CAS-based counter (lock-free increment):**
```java
AtomicInteger counter = new AtomicInteger(0);

// increment: no lock, no syscall
int expected, updated;
do {
    expected = counter.get();
    updated  = expected + 1;
} while (!counter.compareAndSet(expected, updated));
// Retry if another thread changed counter between get() and CAS
```

**Cost:** A successful CAS on an uncontended value costs ~10–20 ns (a cache line write + memory barrier). Under high contention, the retry loop spins — CPU cycles wasted. For high-contention counters, use `LongAdder` (Java) which stripes across multiple cells, reducing contention.

#### The ABA Problem

CAS checks if the value equals `expected`. But what if the value was changed from A→B→A by another thread between our `get()` and `CAS()`? Our CAS succeeds (value is still A) but the intermediate B change is invisible.

```
Thread 1 reads counter = A, prepares CAS(A → C)
Thread 2: changes A → B → A
Thread 1: CAS(A → C) succeeds — but the A is "different" logically

In a stack (pointer): if A is a freed node and a new node was
allocated at the same address, CAS incorrectly relinks the freed node.
```

**Fix:** Stamp the pointer. `AtomicStampedReference` in Java pairs the value with a version counter. CAS must match both value and stamp. The ABA problem appears in distributed systems too: an entity at the same logical address after being destroyed and recreated requires fencing tokens (distributed equivalent of stamps).

---

### 6. Memory Visibility & Ordering

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block covers all the sub-sections below it, through "`synchronized`".

**Memory visibility / memory ordering** — *Visibility*: when does one thread's write become readable by another? *Ordering*: in what order do other threads see a thread's writes? *(introduced in "Why This Matters" and "Mental Model" above)*

**Precursor** — Something that comes before and leads to something else.

**Distributed consistency** — Whether all copies of data across many computers agree, and when. *(replication consistency explained fully in "Why This Matters" above)*

**RAM / CPU core / cache** — Main memory; one processor inside the CPU; small fast memory next to each core holding copies of RAM. *(explained fully in "Prerequisites", "Learning Objectives" and "1. Concurrency vs Parallelism" above)*

**Store buffer** — A tiny queue inside each core where its writes ("stores") wait briefly before being put into the cache. This lets the core keep working instead of waiting. While a write sits there, *only that core* can see it.
- *Analogy:* an "outbox" tray on your desk: you've written the letter, but nobody else has received it yet.

**L1 cache** — The smallest, fastest cache, built into each core ("level 1"). Bigger, slower levels L2 and L3 sit behind it.

**Flush** — Push pending data onward (here: from the store buffer into the cache).

**Asynchronously** — In the background, at some later moment, without the program waiting for it to finish.

**Cache coherence protocol / MESI** — The hardware rules that keep the cores' cached copies of the same memory in agreement. MESI is the classic version, named after the four states each cached line can be in: **M**odified (I changed it, only I have it), **E**xclusive (only I have it, unchanged), **S**hared (several cores have identical copies), **I**nvalid (my copy is out of date — don't use it).
- *Analogy:* a library rule that when anyone edits a shared document, everyone else's copy is stamped "VOID".

**Propagate** — Spread from one place to others.

**Stale value** — An out-of-date value: the read returns an older value even though a newer one has been written somewhere.

**`flag = true` / `while (!flag) spin;`** — A *flag* is a true/false variable used as a signal (`boolean` type: only `true` or `false`). Thread 1 sets it to true. Thread 2 loops ("spins") doing nothing while it's not yet true. `!flag` means "flag is false". The worry: Thread 2 may keep seeing false.

**Guarantee** — A promise the system will always keep.

**Architecture (CPU architecture)** — A family of CPU designs sharing the same instruction set and rules, e.g. x86 or ARM.

**x86 / x86-64** — Intel/AMD CPU family used in most PCs and servers. *(explained fully in "5. Atomic Operations & Compare-and-Swap (CAS)" above)*

**ARM / PowerPC / RISC-V** — Other CPU families. *ARM* powers nearly all phones, Apple Silicon Macs, and many cloud servers (e.g. Amazon's Graviton). *PowerPC* is an older IBM family still used in some servers and embedded devices. *RISC-V* is a newer, open (free to use) design.

**Memory model (hardware)** — The rules a CPU family promises about how reads and writes may be reordered as seen by other cores.

**TSO (Total Store Order)** — x86's memory model: each core's writes are seen by everyone in the order they were made, but a core's write may sit in its store buffer while that same core goes on to read other locations — so a later read can effectively "overtake" an earlier write. Fairly strong, i.e. few surprises.

**Load / store** — CPU words for read from memory (*load*) and write to memory (*store*).

**Weak memory model** — Few guarantees: the CPU may reorder loads and stores freely, and the programmer must insert explicit barriers where order matters.

**Explicit barrier / fence instruction / memory barrier** — An instruction that forbids reordering across it: operations before it must take effect before operations after it. "Fence" and "barrier" mean the same thing.
- *Analogy:* a "everyone must reach this line before anyone continues" rule on a group hike.

**Sequentially consistent (sequential consistency)** — The most intuitive model: all threads' operations appear to happen in a single order that everyone agrees on, and each thread's operations keep their program order in it. Real CPUs don't provide this by default because it's slow.

**`MFENCE` / `SFENCE` / `LFENCE`** — x86 fence instructions: *M*emory (full: no loads or stores cross), *S*tore (no stores cross), *L*oad (no loads cross).

**`dmb` / `dsb` / `isb`** — ARM's barrier instructions: Data Memory Barrier, Data Synchronization Barrier, Instruction Synchronization Barrier.

**Java / JVM** — The programming language and the program that runs it. *(explained fully in "Learning Objectives" above)*

**JMM (Java Memory Model)** — Java's rulebook for when one thread's writes are visible to another. *(explained fully in "Learning Objectives" above)*

**Language-level abstraction** — A set of rules defined by the programming language itself, so programmers don't have to learn each CPU's different rules. *Abstraction* = a simpler view that hides messy details.

**happens-before (HB)** — "If A happens-before B, B is guaranteed to see A's writes." *(explained fully in "Learning Objectives" above)* The numbered list gives the situations Java promises create this link.

**Action** — A single memory-related event in a thread: a read, a write, taking a lock, releasing a lock, starting a thread, etc.

**Program order / source code** — *Source code* is the human-written program text. *Program order* = the order in which actions appear in that text within one thread.

**Monitor / subsequent lock** — Java's built-in lock on each object, used by `synchronized`. *(explained fully in "Learning Objectives" above)* "Unlock HB all subsequent locks of the same monitor" = whatever a thread wrote before releasing the lock is visible to the next thread that takes that same lock.

**Field** — A variable that belongs to an object (part of its data), as opposed to a local variable inside a function.

**`Thread.start()` / `T.join()`** — `start()` launches a new thread. `T.join()` makes the current thread wait until thread `T` has finished. Everything before `start()` is visible to the new thread; everything the finished thread did is visible after `join()` returns.

**Transitivity** — A chain rule: if A comes before B and B before C, then A comes before C.

**Compiler optimization** — Changes the compiler makes to run code faster (like reordering or removing steps) without changing what a *single* thread would observe. *(compiler explained fully in "Why This Matters" above)*

**Cache values in CPU registers** — The compiler may keep a variable's value in a register and reuse it instead of re-reading memory every time — so the thread never notices another thread's change. *(register explained fully in "The Race Condition at the Memory Level" above)*

**`volatile` / `volatile` field** — Java keyword making a field's reads and writes visible across threads and limiting reordering around them. *(explained fully in "Learning Objectives" above)*

**Compound operation** — An operation made of several steps, like `counter++` (read, add, write). `volatile` makes each single read or write visible, but doesn't glue several steps together.

**`volatile long counter; counter++;`** — Declares a shared 64-bit counter as volatile, then increments it. Still a race: two threads can both read the same value before either writes.

**`boolean` / `shutdown = false`** — `boolean` is Java's true/false type. The variable `shutdown` starts as false (keep going).

**`while (!shutdown) { doWork(); }`** — "As long as shutdown is not true, call the function `doWork()`." Thanks to `volatile`, this loop will notice when another thread sets it to true.

**Emit** — Generate (here: the JVM produces fence instructions in the machine code it creates). *Note:* on x86, the HotSpot JVM (the standard one) in practice puts a full fence (a `LOCK`-prefixed instruction or `MFENCE`) after volatile writes and needs no fence for volatile reads, because x86 already keeps loads in order; the text's SFENCE/LFENCE description is a simplification.

**Mutual exclusion** — At most one thread inside the protected code at a time. *(explained fully in "Learning Objectives" above)*

**`synchronized` (visibility)** — Besides mutual exclusion, releasing a `synchronized` lock makes all the thread's earlier writes visible to the next thread that takes the same lock. The text's "flushing caches" is shorthand: the real effect is that store buffers are drained and the compiler can't keep stale copies in registers; hardware caches are already kept in agreement by coherence.

**`class Counter { ... }`** — A *class* is a blueprint for objects. This one has a field `value` and two functions (in Java called *methods*).

**`private int value = 0;`** — A whole-number field starting at 0. `private` means only code inside this class can touch it.

**`public synchronized void increment()`** — A method anyone can call (`public`), that locks the object for its whole duration (`synchronized` on a method = lock on `this`), and that returns nothing (`void`).

**`public synchronized int get()` / `return value;`** — A locked method that hands back (`return`s) the current whole-number value.

**`Atomic*` / `AtomicInteger`** — `Atomic*` means "the family of Java classes whose names start with Atomic" (`AtomicInteger`, `AtomicLong`, …). *(AtomicInteger explained fully in "5. Atomic Operations & Compare-and-Swap (CAS)" above)*

**How to read the comparison table** — Each row is one tool. "Mutual Exclusion" = does it keep others out? "Visibility" = are writes seen by other threads? "Compound Ops" = can it make multi-step operations safe? "Cost" = how expensive it is. "Limited (CAS loop)" = only for things you can express as a retry loop. "possibly futex" = it may need to ask the OS to sleep/wake threads. *(futex explained fully in "3. Locks — Mutexes" above)*

**`ReentrantLock`** — Java's explicit lock class with extra features. *(explained fully in "3. Locks — Mutexes" above)*

</details>

This is the hardest and most important concept in single-machine concurrency — and the direct precursor to distributed consistency.

#### Why Memory Visibility is a Problem

Modern CPUs do not write to RAM immediately. They:
1. Write to a **store buffer** (CPU-local, not yet visible to other cores)
2. Flush the store buffer to L1 cache asynchronously
3. Cache coherence protocol (MESI) propagates writes to other cores' caches — eventually

Between write and propagation: **another core can read a stale value.**

```
Thread 1 (Core 0)        Thread 2 (Core 1)
─────────────────        ─────────────────
flag = true              while (!flag) spin;
                         // sees flag = false still???
```

Without memory ordering guarantees, Thread 2 may never see `flag = true` — or see it much later than expected — because the write sits in Core 0's store buffer.

#### Hardware Memory Models

Different CPU architectures provide different guarantees:

| Architecture | Memory Model | Notes |
|-------------|-------------|-------|
| x86/x86-64 | TSO (Total Store Order) | Stores buffered; loads not reordered past loads; relatively strong |
| ARM/PowerPC | Weak | Stores and loads freely reordered; explicit barriers required |
| RISC-V | Weak (default) | Explicit fence instructions required |

x86 is "strong" but not sequentially consistent — stores can still be delayed from other cores' perspective. ARM is much weaker — virtually any reordering is allowed without explicit fences.

**Memory barriers / fences:** CPU instructions that prevent reordering across the barrier point. Types:
- `MFENCE` (x86): full fence — no load or store crosses it
- `SFENCE` (x86): store fence — no store crosses it
- `LFENCE` (x86): load fence — no load crosses it
- `dmb` / `dsb` / `isb` (ARM)

#### The Java Memory Model (JMM)

Java specifies the JMM to provide a language-level abstraction over different CPU architectures. The JMM defines when writes by one thread become **visible** to another.

**The central concept: happens-before (HB)**

> If action A happens-before action B, then B is guaranteed to see A's effects (writes).

Happens-before relationships in Java:
1. **Program order:** within a single thread, action A before action B in source code → A HB B
2. **Monitor (synchronized):** unlock HB all subsequent locks of the same monitor
3. **volatile:** write to a volatile field HB all subsequent reads of that field
4. **Thread start:** `Thread.start()` HB first action in the new thread
5. **Thread join:** last action in thread T HB return from `T.join()`
6. **Transitivity:** if A HB B and B HB C, then A HB C

**Without happens-before, the JVM can:**
- Reorder instructions (compiler optimization)
- Cache values in CPU registers (reading stale data)
- Reorder CPU operations (hardware optimization)

#### `volatile`

Marking a field `volatile` gives two guarantees:
1. **Visibility:** a write to a volatile field is immediately visible to all threads (no store buffer delay)
2. **Ordering:** writes before a volatile write are not reordered after it; reads after a volatile read are not reordered before it

What `volatile` does NOT give: atomicity on compound operations. `volatile long counter; counter++;` is NOT atomic — it's still LOAD-ADD-STORE with races.

```java
// Safe: single assignment visible across threads
volatile boolean shutdown = false;

// Thread A:
shutdown = true;   // visible to Thread B immediately

// Thread B:
while (!shutdown) { doWork(); }   // will eventually see true
```

**Implementation:** The JVM emits memory fence instructions around volatile reads/writes (MFENCE or equivalent). On x86, writes are fenced with SFENCE, reads with LFENCE.

#### `synchronized`

`synchronized` provides both **mutual exclusion** (at most one thread in the block) and **visibility** (the monitor unlock establishes happens-before with the next lock, flushing caches).

```java
class Counter {
    private int value = 0;
    
    public synchronized void increment() {
        value++;    // safe: only one thread at a time, value flushed on unlock
    }
    
    public synchronized int get() {
        return value;  // safe: sees latest value written by any previous increment
    }
}
```

**`synchronized` vs `volatile` vs `Atomic*`:**

| Tool | Mutual Exclusion | Visibility | Compound Ops | Cost |
|------|-----------------|-----------|--------------|------|
| `volatile` | No | Yes | No | Low (~fence) |
| `synchronized` | Yes | Yes | Yes | Medium (CAS + possibly futex) |
| `AtomicInteger` | No | Yes | Limited (CAS loop) | Low–Medium |
| `ReentrantLock` | Yes | Yes | Yes | Medium (more features) |

---

### 7. Race Conditions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Race condition** — A bug where correctness depends on uncontrolled timing between threads. *(explained fully in "Learning Objectives" above)*

**Concurrent operations / relative order** — Operations by different threads that overlap in time; "relative order" is which one's steps came first.

**Check-then-act** — A pattern where code first *checks* something ("is this key missing?") and then *acts* on the answer ("then insert it"). If another thread changes things between the check and the act, the decision was based on stale information.
- *Analogy:* you look at a car park, see one free space, and drive around to it — but someone else parked there in the meantime.

**TOCTOU (Time-Of-Check to Time-Of-Use)** — The general name for that bug: the world changes between when you checked it and when you used the result.

**Map / key / `map.put(key, ...)`** — A dictionary-like data structure of key → value pairs; `put` stores a value. *(explained fully in "3. Locks — Mutexes" above)*

**`if (...) { ... }`** — Run the code in braces only if the condition in brackets is true.

**`map.containsKey(key)`** — Asks the map "do you have an entry for this key?" — answers true or false. `!` in front means "not".

**`computeValue()`** — A function (named list of instructions) that calculates the value to store; here just a placeholder name.

**`map.putIfAbsent()`** — A map operation that does check-and-insert as one atomic step: "store this only if the key isn't already there". *(atomic explained fully in "The Race Condition at the Memory Level" above)*

**`synchronized` block** — Java's lock-protected block of code. *(explained fully in "3. Locks — Mutexes" above)*

**Read-modify-write** — Read a value, compute a new one from it, write it back — like `counter++`. Only safe if done atomically.

**Initialization / initialization race** — *Initialization* is setting up an object with its starting values before it is used. An *initialization race* is when another thread gets hold of the object before setup is complete.

**Singleton** — A design where a program has exactly one shared instance (object) of some class, created on first use, e.g. one shared configuration object.

**Instance / `instance == null`** — An *instance* is one object made from a class. `null` means "points at nothing (yet)". `instance == null` asks "has it been created yet?".

**`Singleton instance;`** — Declares a variable named `instance` that can refer to a `Singleton` object; initially null.

**`new Singleton()`** — Creates a new object: reserve memory for it (*allocate*), set up its fields (*init fields*), then store its address in `instance` (*assign pointer*). *(pointer and allocate explained fully in "5. Atomic Operations & Compare-and-Swap (CAS)" above)*

**Double-checked locking** — A pattern that checks `instance == null` once without a lock (fast), and only if it's null takes the lock and checks again before creating it. Without `volatile`, the compiler or CPU may store the address *before* the fields are set up, so another thread's first (unlocked) check sees a non-null but half-built object.

**Reorder** — Change the order of steps for speed. *(explained fully in "Why This Matters" above)*

**`volatile`** — Java keyword ensuring visibility and preventing certain reorderings. *(explained fully in "Learning Objectives" above)* Here it guarantees the object is fully built before its address becomes visible.

**Publish (an object)** — Make an object reachable by other threads, e.g. by storing its address in a shared variable.

**Data race** — A specific kind of race: two threads access the same memory location at the same time, at least one of them writes, and there's no synchronization between them. *(synchronization explained fully in "Concurrency vs Parallelism" above)* Not every race condition is a data race (e.g. check-then-act using individually thread-safe operations), and not every data race causes a wrong result — but in Java a data race means you lose the JMM's guarantees.

**JMM** — Java Memory Model, Java's visibility rulebook. *(explained fully in "Learning Objectives" above)*

**Undefined behavior** — The language makes no promises about what will happen; any result is possible. *Note:* Java is stricter than C/C++ here — a Java data race can return surprising, stale or out-of-order values, but cannot, for example, invent values out of thin air or corrupt memory safety.

</details>

A **race condition** occurs when a program's correctness depends on the relative order of concurrent operations, and the order is not controlled.

**Check-then-act race:**
```java
// Non-atomic check + act — classic TOCTOU (time-of-check to time-of-use)
if (!map.containsKey(key)) {       // Thread 1 checks: not present
    // Thread 2 inserts key here!
    map.put(key, computeValue());  // Thread 1 inserts a second time
}
```

Fix: use `map.putIfAbsent()` (atomic) or `synchronized` block.

**Read-modify-write race:** Already shown with `counter++`. The pattern: read, compute new value, write — only safe if atomic.

**Initialization race:**
```java
// Double-checked locking — broken without volatile
Singleton instance;
if (instance == null) {           // Thread 2 sees non-null but incompletely initialized!
    synchronized(this) {
        if (instance == null) {
            instance = new Singleton();  // 3 steps: allocate, init fields, assign pointer
            // compiler may reorder: allocate, assign pointer, init fields
        }
    }
}
```

Fix: `volatile Singleton instance;` — the volatile write ensures fields are initialized before the pointer is published.

**Data races vs race conditions:** A **data race** is a race condition specifically on memory access (concurrent read and write without synchronization). In Java, a data race means the JMM provides no guarantees — the program has undefined behavior for that memory location.

---

### 8. Deadlock

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Deadlock** — Threads each waiting forever for something the others hold. *(explained fully in "Learning Objectives" above)*

**Resource** — Anything a thread needs exclusive use of for a while: a lock, a database connection, a file.

**`lock(A)` / `lock(B)`** — Pseudocode for "take lock A", "take lock B". The `...` means "other work". *(pseudocode explained fully in "3. Locks — Mutexes" above)*

**Coffman conditions** — Four conditions, named after computer scientist Edward Coffman (1971), that must *all* hold for a deadlock to occur. Break any one and deadlock becomes impossible.

**Mutual exclusion / hold and wait / no preemption / circular wait** — *Mutual exclusion*: a resource can only be held by one at a time. *Hold and wait*: a thread keeps what it has while waiting for more. *No preemption*: nobody can forcibly take a resource away (*preempt* = take away by force). *Circular wait*: thread 1 waits for thread 2, which waits for … which waits for thread 1, forming a loop.
- *Analogy:* four cars at a four-way stop, each waiting for the car on its right.

**Prevention strategy** — A design rule that guarantees deadlock can't happen.

**Lock ordering / global order** — Every thread takes locks in the same agreed sequence (always A before B). Then no loop of waiting can form.

**Lock timeout / `tryLock(timeout)`** — Give up waiting after a set time and try again later. *(explained fully in "3. Locks — Mutexes" above)*

**Lock-free design / CAS** — Use compare-and-swap instead of locks, so there's nothing to hold. *(explained fully in "Learning Objectives" and "5. Atomic Operations & Compare-and-Swap (CAS)" above)*

**Resource allocation graph / cycle** — A *graph* here is a diagram of dots (threads, resources) joined by arrows ("holds", "waits for"). A *cycle* is a path of arrows that loops back to where it started — a deadlock. Checking this before every lock is too slow for big systems ("impractical at scale").

**Deadlock detection** — Instead of preventing deadlocks, noticing them after they happen.

**Thread dump** — A snapshot listing every thread in a running program: what it's doing, its state, which lock it holds and which it's waiting for.

**`jstack`** — A command-line tool that comes with Java; you give it a running Java program's process ID and it prints a thread dump.

**`SIGQUIT`** — A *signal* (a small notification the OS can send to a program). Java programs respond to SIGQUIT by printing a thread dump instead of quitting.

**BLOCKED / WAITING (thread states)** — Java's labels for threads that are not running: BLOCKED = waiting to enter a `synchronized` lock; WAITING = waiting indefinitely for another thread to do something (e.g. a signal or for a thread to finish).

**Lock holder** — The thread currently holding a lock.

**Service** — A program running on a server that provides some function to other programs over the network (e.g. a "payments service"). *(microservices explained fully in "Why This Matters" above)*

**Distributed deadlock** — Deadlock among programs on different computers. *(explained fully in "Why This Matters" above)*

**Dependency graph** — A diagram of who is waiting on (or depends on) whom, across many services.

**Timeout** — A maximum waiting time after which you give up. In distributed systems, the practical answer to deadlock: if nobody waits forever, no deadlock lasts forever.

</details>

A **deadlock** occurs when two or more threads are each waiting for a resource held by the other — and none can proceed.

**Classic: two threads, two locks**
```
Thread 1:                    Thread 2:
lock(A)                      lock(B)
  ...                          ...
  lock(B)  ← waiting           lock(A)  ← waiting
```
Thread 1 holds A, waits for B. Thread 2 holds B, waits for A. Neither can proceed — deadlock.

**Coffman's four necessary conditions for deadlock:**
1. **Mutual exclusion:** resources are not shareable (a lock can only be held by one thread)
2. **Hold and wait:** a thread holds at least one resource while waiting for another
3. **No preemption:** resources cannot be forcibly taken from a thread
4. **Circular wait:** there exists a circular chain of threads each waiting for the next

**Prevention strategies (eliminate at least one condition):**

| Strategy | Eliminates Condition | Technique |
|---------|---------------------|-----------|
| Lock ordering | Circular wait | Always acquire locks in global order (A before B, never B before A) |
| Lock timeout | No preemption | `tryLock(timeout)` — give up and retry |
| Lock-free design | Mutual exclusion | CAS-based data structures |
| Resource allocation graph | Circular wait | Detect cycle before acquiring (impractical at scale) |

**Deadlock detection:** Thread dumps (`jstack` in Java, `SIGQUIT` on JVM) show threads in BLOCKED/WAITING state with their lock holders — a blocked cycle is a deadlock.

**Distributed deadlock:** When services wait on each other in a cycle, deadlock can occur across processes (each service holds a resource and waits on another). No single thread dump reveals it. Detection requires distributed dependency graphs — this is why aggressive **timeouts** are the practical solution in distributed systems.

---

### 9. Livelock

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Livelock** — Threads stay busy reacting to each other but never finish. *(explained fully in "Learning Objectives" above)*

**Blocked** — Asleep and waiting. *(explained fully in "4. Semaphores" above)* In a livelock threads are *not* blocked — they're running, just uselessly.

**Yield** — Voluntarily give up your turn so someone else can go first.

**Conflict / backing off** — A *conflict* is when two parties want the same thing at once. *Backing off* = stepping back and waiting before trying again.

**Retry** — Try the same operation again after it failed.

**Randomized exponential backoff** — After each failure, wait a random time before retrying, and let the maximum wait grow exponentially (double it each time: up to 10 ms, then 20, then 40…). The randomness means two parties almost never retry at the same instant again.
- *Analogy:* two people who bumped in a corridor each count silently to a random number before moving — one goes first.

**Symmetry** — Both parties behaving identically; it's what traps them. Randomness breaks it.

**Distributed analogue** — The multi-computer version of the problem. *(explained fully in "Why This Matters" above)*

**Transaction** — An all-or-nothing group of changes. *(explained fully in "Importance" above)*

**Two-phase locking (2PL)** — A database rule for transactions: a transaction first takes all the locks it needs (growing phase), then releases them (shrinking phase), never taking a new lock after releasing any.

**Retry storm** — A flood of simultaneous retries that keeps causing more conflicts, so nothing gets through.

**Leader election** — In a group of computers, choosing one to be the "leader" that makes decisions for the group.

**Raft / election timeout** — *Raft* is a well-known consensus algorithm (a step-by-step method for computers to agree). *(consensus explained fully in "Importance" above)* Each server waits a randomly chosen *election timeout* before trying to become leader, so usually only one tries at a time — randomized backoff in action.

</details>

A **livelock** occurs when threads are active (not blocked) but make no progress — they keep responding to each other without completing their work.

```
Thread 1: I'll wait for Thread 2 to go first.
Thread 2: I'll wait for Thread 1 to go first.
Thread 1: Thread 2 is waiting, so I'll yield again.
Thread 2: Thread 1 is waiting, so I'll yield again.
... (forever)
```

Real example: two processes detecting a conflict and backing off simultaneously, then retrying simultaneously, then backing off simultaneously.

**Fix:** Randomized exponential backoff — each party waits a random amount before retrying, breaking the symmetry.

**Distributed analogue:** Two-phase locking with retry where all transactions retry simultaneously after a conflict — causing a permanent retry storm. Fix: randomized backoff + timeouts (in databases: deadlock detection, in distributed systems: leader election with randomized timeout like Raft's election timeout).

---

### 10. Starvation

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Starvation** — A thread never gets its turn because others always go first. *(explained fully in "Learning Objectives" above)*

**Perpetually** — Forever, or for an indefinitely long time.

**Priority** — A ranking that tells the scheduler which threads are more important and should run first.

**Fair scheduler** — A scheduler that gives everyone turns in rotation. *(scheduler explained fully in "1. Concurrency vs Parallelism" above)*

**FIFO order** — First in, first out — served in arrival order. *(explained fully in "3. Locks — Mutexes" above)*

**Priority inversion** — A situation where a high-priority thread ends up waiting behind lower-priority ones, the opposite of what priorities intend. Step by step: Low holds a lock; High needs the lock and waits; Medium (which doesn't need the lock) keeps getting the CPU over Low; so Low never finishes, never releases the lock, and High waits indefinitely.

**Work queue** — A queue of tasks waiting to be processed. *(queue explained fully in "3. Locks — Mutexes" above)* If new tasks are always processed first, old ones may wait forever.

**Fair lock / `new ReentrantLock(true)`** — Creating a `ReentrantLock` with fairness turned on (`true`), so waiting threads get the lock in arrival order. *(ReentrantLock explained fully in "3. Locks — Mutexes" above)*

**Priority inheritance** — Fix for priority inversion: while a low-priority thread holds a lock that a high-priority thread wants, the OS temporarily raises the holder to high priority so it can finish and release the lock quickly.

**OS-level** — Done by the operating system itself rather than by the program. *(OS explained fully in "Prerequisites" above)*

**NASA Mars Pathfinder (1997)** — A NASA spacecraft that landed a rover on Mars in 1997. Shortly after landing its computer kept resetting itself because of exactly this priority-inversion bug; engineers diagnosed it from Earth and fixed it by turning on priority inheritance remotely.

**System reset** — The computer restarting itself (here, automatically, because a watchdog noticed important work wasn't getting done).

**Task (in an OS)** — In many small operating systems "task" means the same as thread.

**Preempt** — The scheduler forcibly pausing a running thread to run a higher-priority one. *(explained fully in "8. Deadlock" above)*

**VxWorks** — A *real-time operating system* (an OS designed to respond within guaranteed time limits) widely used in spacecraft, aircraft, cars and factory machines; it ran Mars Pathfinder's computer.

</details>

**Starvation** occurs when a thread (or process) is perpetually denied a resource it needs to proceed, because other threads keep getting priority.

```
Fair scheduler:     A gets turn, B gets turn, C gets turn, A, B, C...
Unfair scenario:    A gets turn, A gets turn, A gets turn... B and C starve
```

**Causes:**
- Lock implementations that don't guarantee FIFO order — a thread might be repeatedly passed over
- Priority inversion: a low-priority thread holds a lock needed by a high-priority thread. The high-priority thread waits. Medium-priority threads run (they don't need the lock). Low-priority thread never gets CPU to release the lock.
- Work queues where new work always beats old work

**Fix:** Fair locks (`new ReentrantLock(true)` in Java — FIFO waiting queue), priority inheritance (OS-level: boost low-priority lock holder to high priority temporarily).

**Priority inversion incident:** NASA Mars Pathfinder (1997) experienced system resets caused by priority inversion: a high-priority task was starved while waiting for a mutex held by a low-priority task that couldn't run because medium-priority tasks preempted it. Fixed with priority inheritance in VxWorks.

---

### 11. Thread Pools

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Thread pool** — A reusable team of threads. *(explained fully in "Learning Objectives" above)*

**Thread creation cost (5–10 µs)** — Making a new thread takes about 5–10 millionths of a second. *(explained fully in "2. Threads — A Refresher with Deeper Detail" above)*

**Task / queue / submit** — A *task* is a unit of work. *(explained fully in "1. Concurrency vs Parallelism" above)* A *queue* is a first-in-first-out waiting line. *(explained fully in "3. Locks — Mutexes" above)* To *submit* a task is to hand it to the pool, which puts it in the queue.

**Worker thread / idle** — The pool's threads are called *workers*; each repeatedly takes a task from the queue and runs it. *Idle* = not currently doing anything (waiting for a task).

**How to read the diagram** — The box is the pool. On the left, the task queue holds waiting tasks. On the right, worker threads T1–T4. Lines show tasks being handed to workers; a worker with no task is idle.

**`ThreadPoolExecutor`** — Java's main thread-pool class. "Executor" = something that executes (runs) tasks.

**Configuration / parameters** — The settings you give when creating the pool. Each name inside `new ThreadPoolExecutor(...)` is one setting, separated by commas:
- `corePoolSize` — the minimum number of threads kept alive even when idle.
- `maximumPoolSize` — the most threads it will ever create, under heavy load.
- `keepAliveTime` + `timeUnit` — how long an extra (above-core) thread may sit idle before being shut down, and the unit (seconds, milliseconds…).
- `workQueue` — the queue that holds waiting tasks.
- `rejectionHandler` — what to do when the queue is full *and* the pool is at its maximum.

**Bounded / unbounded queue** — A *bounded* queue has a fixed maximum size; an *unbounded* one can grow without limit (until memory runs out).

**Rejection policy** — The rule for what happens to a task that can't be accepted.

**Exception / throw / `RejectedExecutionException`** — An *exception* is Java's way of signalling an error: the code *throws* it, normal execution stops, and it travels back up to whoever called until some code *catches* (handles) it. `RejectedExecutionException` is the specific error meaning "the pool refused your task".

**Default** — What happens if you don't choose otherwise.

**Calling thread / `CallerRunsPolicy`** — The *calling thread* is the one that tried to submit the task. `CallerRunsPolicy` makes that thread run the task itself, which keeps it busy and so naturally slows down how fast new tasks arrive.

**Backpressure** — A signal flowing back from an overloaded part of a system that makes senders slow down, instead of letting work pile up endlessly.
- *Analogy:* a restaurant that stops seating new guests when the kitchen is full, rather than taking unlimited orders it can't cook.

**`DiscardPolicy` / `DiscardOldestPolicy`** — Silently throw away the new task / throw away the oldest waiting task to make room.

**`LinkedBlockingQueue` / `ArrayBlockingQueue(N)` / `SynchronousQueue`** — Java queue classes. "Blocking" queues make a thread wait if it tries to take from an empty queue (or add to a full one). `LinkedBlockingQueue` is unbounded by default; `ArrayBlockingQueue(N)` holds at most N tasks; `SynchronousQueue` holds none — each hand-off needs a waiting thread ready to receive it at that moment.

**OOM (Out Of Memory)** — The program has used up all the memory it's allowed and crashes (in Java, an `OutOfMemoryError`).

**Sustained overload** — More work arriving than can be processed, for a long time, so the backlog keeps growing.

**Sizing** — Choosing how many threads the pool should have.

**CPU-bound / I/O-bound** — A *CPU-bound* task spends its time calculating (more CPU = faster). An *I/O-bound* task spends most of its time waiting for disks, networks or databases. *(I/O explained fully in "1. Concurrency vs Parallelism" above)*

**Context switch** — The OS swapping which thread runs on a core; costs a few microseconds each time. *(explained fully in "Prerequisites" above)* More threads than cores for CPU-bound work just adds switches.

**`poolSize ≈ numCPUCores × (1 + waitTime/computeTime)`** — A rule of thumb: while one thread waits, others can use the core. `/` means divided by. Worked example: 90% waiting, 10% computing → wait/compute = 90/10 = 9 → 1 + 9 = 10 → 8 cores × 10 = 80 threads.

**DB** — Short for database. *(explained fully in "Why This Matters" above)*

**Virtual threads (Java 21+)** — Very lightweight threads managed by the JVM itself rather than the OS. Millions can exist, because when one waits for I/O the JVM sets it aside and runs another on the same real OS thread. "Java 21+" = Java version 21 and later.

**`Executors.newVirtualThreadPerTaskExecutor()`** — A Java method that creates an executor which starts a new virtual thread for every task — cheap enough that no pool sizing is needed.

</details>

Creating a thread per task is expensive (5–10 µs per creation). A **thread pool** pre-creates N threads and reuses them for tasks submitted to a queue.

```
┌─────────────────────────────────────────────────────┐
│                  Thread Pool                        │
│                                                     │
│   Task Queue              Worker Threads            │
│   ┌────────┐              ┌──────┐ ┌──────┐         │
│   │ task1  │──────────────│ T1   │ │ T2   │         │
│   │ task2  │              │      │ │      │         │
│   │ task3  │──────────────│  (idle)    │         │
│   │ ...    │              └──────┘ └──────┘         │
│   └────────┘              ┌──────┐ ┌──────┐         │
│                           │ T3   │ │ T4   │         │
│                           └──────┘ └──────┘         │
└─────────────────────────────────────────────────────┘
```

**`ThreadPoolExecutor` configuration (Java):**

```java
new ThreadPoolExecutor(
    corePoolSize,        // min threads always kept alive
    maximumPoolSize,     // max threads under load
    keepAliveTime,       // idle time before extra threads die
    timeUnit,
    workQueue,           // bounded or unbounded
    rejectionHandler     // what to do when queue is full + max threads reached
);
```

**Rejection policies:**
- `AbortPolicy`: throw `RejectedExecutionException` (default)
- `CallerRunsPolicy`: run the task in the calling thread (natural backpressure)
- `DiscardPolicy`: silently drop
- `DiscardOldestPolicy`: discard oldest task in queue

**Work queue choices:**
- `LinkedBlockingQueue` (unbounded): never rejects, but OOM under sustained overload
- `ArrayBlockingQueue(N)` (bounded): enables rejection policies, provides backpressure
- `SynchronousQueue`: no queuing — a thread must be available immediately

**Sizing:**
- **CPU-bound:** `poolSize ≈ numCPUCores` (one thread per core, minimize context switches)
- **I/O-bound:** `poolSize ≈ numCPUCores × (1 + waitTime/computeTime)`
  - Example: 8 cores, requests spend 90% time waiting on DB → pool ≈ 8 × 10 = 80 threads
- **With virtual threads (Java 21+):** `Executors.newVirtualThreadPerTaskExecutor()` — forget pool sizing, one virtual thread per task

---

### 12. Event Loops

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Event loop** — A single thread that repeatedly waits for events and handles them. *(explained fully in "Learning Objectives" above)*

**Event / poll / dispatch / handler** — An *event* is "something happened" (data arrived on a connection, a timer went off). To *poll* is to check for events. To *dispatch* is to send each event to the right piece of code. A *handler* is the function that deals with one kind of event.

**`while (running) { ... }`** — A loop that repeats as long as the variable `running` is true.

**`selector.select()`** — Asks the OS "which of my connections have something ready?" and waits (blocks) until at least one does, then returns the list. A *selector* is the Java object for doing this.

**fd (file descriptor)** — A small number the OS gives a program to identify each open file or network connection it is using. "Any fd is ready" = data can now be read from (or written to) one of them without waiting.

**`for (event in events)`** — Loop over each event in the list, one at a time.

**`handlerMap[event.fd]`** — Look up in a map which handler is responsible for this connection's fd. *(map explained fully in "3. Locks — Mutexes" above)*

**`handler.handle(event)` / "must not block!"** — Run the handler. If it ever waits (blocks), the whole loop — and every other connection — waits too.

**Single-threaded** — Using only one thread. *(explained fully in "3. Locks — Mutexes" above)*

**Node.js** — A popular program for running JavaScript (the language of web pages) on servers. It handles all requests on a single event-loop thread.

**Redis** — A very fast in-memory database, often used as a cache (fast store of copies) in front of slower databases. It processes commands on one main event-loop thread.

**Non-blocking I/O / `read()`** — I/O where asking for data never makes the thread wait: `read()` returns immediately with whatever is available (maybe nothing), or the program just registers interest ("tell me when data arrives"). *(I/O explained fully in "1. Concurrency vs Parallelism" above)*

**Synchronous DB query** — Asking a database something and waiting for the answer before doing anything else.

**`Thread.sleep`** — A Java method that pauses the current thread for a given time.

**CPU-heavy loop** — A loop doing lots of calculation; it hogs the thread just like waiting does.

**Multi-threaded event loop / `numCores`** — Running one event loop per CPU core, so all cores are used. *(core explained fully in "Learning Objectives" above)*

**Netty** — A popular Java library (ready-made code you include in your program) for building fast network servers, used inside many big systems.

**Nginx** — A widely used web server and *reverse proxy* (a front door that receives requests and passes them on to other servers), written in C.

**Pinned (connection pinned to a loop)** — Each connection is always handled by the same event loop, so no two loops ever touch the same connection's data and no locks are needed between them.

**Offload** — Hand off to someone else; here, send slow CPU work to a separate thread pool so the event loop stays free. *(thread pool explained fully in "Learning Objectives" above)*

**Boss Group / Worker Group** — Netty's names: the *boss* thread only *accepts* new connections (says "hello, come in"); *worker* threads each run an event loop serving many connections.

**Reactor pattern / canonical** — The standard ("canonical") design behind event loops: code *registers interest* in events; a central *reactor* waits for events and calls the right handler. A *pattern* is a well-known reusable solution to a common design problem.

</details>

An **event loop** is a single thread that repeatedly polls for events and dispatches them to handlers.

```
while (running) {
    events = selector.select();    // block until any fd is ready
    for (event in events) {
        handler = handlerMap[event.fd];
        handler.handle(event);     // must not block!
    }
}
```

**Single-threaded event loop (Node.js, Redis):**
- One thread processes all requests
- I/O is non-blocking — `read()` returns immediately (or registers interest)
- Between I/O calls, the CPU processes ready events
- The event loop can handle tens of thousands of connections on one thread
- **Fatal constraint:** any blocking call (synchronous DB query, `Thread.sleep`, CPU-heavy loop) blocks ALL connections

**Multi-threaded event loop (Netty, Nginx):**
- One event loop thread per CPU core (`numCores` loops)
- Connections are pinned to a loop (no cross-loop sharing needed)
- Each loop operates independently — no locks between loops
- CPU-intensive work is offloaded to a separate thread pool

```
Netty architecture:
Boss Group (1 thread) → accepts connections
Worker Group (N threads) → each an event loop handling its connections

Connection A ──pinned──▶ Worker Loop 1
Connection B ──pinned──▶ Worker Loop 2
Connection C ──pinned──▶ Worker Loop 1
```

**Reactor pattern:** The canonical pattern underlying event loops — components register interest in events; when events fire, the reactor dispatches to the registered handler.

---

### 13. Async Programming & Promises/Futures

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Async (asynchronous) programming** — Writing code that starts a slow operation (like reading a file or calling a database) and moves on without waiting, getting the result later. *(asynchronous explained fully in "6. Memory Visibility & Ordering" above)*
- *Analogy:* ordering at a café, getting a buzzer, and sitting down; you're free until the buzzer goes off.

**Non-blocking I/O** — I/O that never makes the thread wait. *(explained fully in "12. Event Loops" above)*

**Sequential-looking code** — Code that reads top to bottom like ordinary step-by-step instructions, even though underneath it isn't waiting at each step.

**Callback** — A function you hand to another function, saying "call this when you're done". `function(err, data) { ... }` is such a function: `err` holds an error if one happened, `data` holds the result.

**Callback hell / pyramid of doom** — When each step needs the previous step's result, callbacks get nested inside callbacks inside callbacks, drifting right across the screen in a pyramid shape that's hard to read and to handle errors in.

**JavaScript** — The programming language of web browsers, also used on servers via Node.js. *(Node.js explained fully in "12. Event Loops" above)*

**`readFile` / `parseJSON` / `saveToDB` / `sendResponse`** — Made-up example function names: read a file, *parse* (interpret) its text as JSON, save the result to a database, send a reply to the client. *JSON* (JavaScript Object Notation) is a common text format for data, like `{"name": "Ana", "age": 30}`.

**Promise / Future** — An object standing for a result that isn't ready yet — an IOU. You can attach "when it's ready, do this next" steps to it. Called *Promise* in JavaScript, *Future* in Java.

**`CompletableFuture`** — Java's flexible future class that lets you chain steps.

**`.supplyAsync(() -> readFile(path))`** — Run `readFile(path)` in the background (on a thread pool) and give back a future for its result. `() -> ...` is a *lambda*: a tiny unnamed function written inline; `->` separates its inputs (here none, `()`) from what it does.

**`.thenApply(data -> parseJSON(data))`** — When the previous result (`data`) arrives, transform it with `parseJSON`.

**`.thenCompose(...)` / flatMap** — Like `thenApply`, but for a step that itself returns a future (here saving to the database), so you get one flat future rather than a "future of a future". *flatMap* is the general name for this "flattening" chain step in many languages.

**`.thenAccept(...)`** — When the result arrives, use it (here, send the response) without producing a new value.

**`.exceptionally(err -> handleError(err))`** — If any earlier step failed, handle the error here.

**async/await** — Language features that let you write asynchronous code as if it were normal sequential code: `await` (or in Kotlin, simply calling a `suspend` function) means "pause this function here until the result is ready, freeing the thread meanwhile".

**Kotlin / coroutines** — *Kotlin* is a modern programming language that runs on the JVM (popular for Android apps). A *coroutine* is a function that can pause itself in the middle and be resumed later, managed by a *runtime* (library code running alongside your program) rather than the OS.

**Python / asyncio** — *Python* is a very popular, beginner-friendly programming language; *asyncio* is its built-in library for async programming.

**`suspend fun processRequest(): Response`** — Kotlin: `fun` declares a function; `suspend` marks it as able to pause; `: Response` says it returns a value of type `Response`.

**`val`** — Kotlin for "a named value that won't be changed after it's set".

**Suspend vs block** — *Blocking* = the thread sits waiting and can do nothing else. *Suspending* = the coroutine is set aside and the thread goes off to run other coroutines; later the coroutine resumes, perhaps on a different thread.

**Park / carrier thread** — *Parking* the coroutine = setting it aside. The *carrier thread* is the real OS thread that runs coroutines (or virtual threads) one after another.

**Kernel thread / descheduled / kernel object** — A normal OS thread is known to the kernel; when it blocks, the kernel takes it off the CPU (*deschedules* it) but still keeps the kernel's bookkeeping data (*kernel object*) for it.

**~1 MB of stack is pinned** — An OS thread has a large stack reserved for it (often around 1 MB), which stays tied up while it waits. *(stack explained fully in "2. Threads — A Refresher with Deeper Detail" above)*

**Heap / heap object** — The *heap* is the large general memory area where a program stores objects whose lifetime isn't tied to one function call.

**~KB** — Around a kilobyte or a few kilobytes (a kilobyte is about a thousand bytes) — roughly a thousand times smaller than 1 MB.

**Continuation** — The saved "rest of the work" of a paused coroutine: where it was and its local values, so it can pick up exactly where it left off.
- *Analogy:* a bookmark plus a sticky note of what you were thinking.

</details>

Async programming lets you express non-blocking I/O as sequential-looking code without threads for each operation.

**Callback hell (old-style async):**
```javascript
readFile(path, function(err, data) {
    parseJSON(data, function(err, obj) {
        saveToDB(obj, function(err, result) {
            sendResponse(result, function(err) {
                // pyramid of doom
            });
        });
    });
});
```

**Promises / CompletableFuture (Java):**
```java
CompletableFuture
    .supplyAsync(() -> readFile(path))
    .thenApply(data -> parseJSON(data))
    .thenCompose(obj -> saveToDB(obj))   // flatMap for async
    .thenAccept(result -> sendResponse(result))
    .exceptionally(err -> handleError(err));
```

**async/await (Kotlin coroutines, JavaScript, Python asyncio):**
```kotlin
suspend fun processRequest(): Response {
    val data   = readFile(path)         // suspends (not blocks) if not ready
    val obj    = parseJSON(data)
    val result = saveToDB(obj)          // suspends while DB query runs
    return sendResponse(result)
}
```

The `suspend` keyword marks a function that can be suspended — the coroutine runtime parks it (freeing the carrier thread) when it's waiting, and resumes it when the result is ready. The code looks sequential but is non-blocking underneath.

**Key difference between coroutines and threads:**
- OS thread blocked on I/O: the kernel thread is descheduled, a kernel object is held, ~1 MB of stack is pinned
- Coroutine blocked on I/O: only a ~KB heap object (the continuation) is held, the carrier thread is free to run other coroutines

---

### 14. The Actor Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Actor model / actor** — Independent units each with private data and an inbox, talking only via messages. *(explained fully in "Learning Objectives" above)*

**Mailbox** — An actor's inbox: a queue of messages waiting to be handled in order. *(queue explained fully in "3. Locks — Mutexes" above)*

**Message** — A packet of information sent from one actor to another. *(explained fully in "Why This Matters" above)*

**State** — The data an actor holds. *(explained fully in "Mental Model" above)*

**How to read the diagram** — Arrows show messages: Actor A and Actor C each send a message into B's mailbox; B then processes them one after the other.

**Message sequencing** — Putting messages in a line and handling them one by one; this ordering replaces locks.

**Framework** — A large ready-made set of code that gives your program its overall structure; you fill in the pieces.

**Akka / Pekko** — Actor frameworks for the JVM, used with Scala and Java. *Pekko* is a community-run free continuation (a *fork*, i.e. a copy that develops separately) of Akka, created after Akka changed its licence in 2022.

**Scala** — A programming language that runs on the JVM, mixing object-oriented and functional styles.

**Erlang / OTP** — *Erlang* is a programming language built at the telecoms company Ericsson for phone switches that must never go down; it has actors ("processes") built in. *OTP* (Open Telecom Platform) is its standard toolkit, including supervision.

**Microsoft Orleans** — An actor framework from Microsoft for .NET (Microsoft's programming platform), used for example in game back-ends.

**`class Counter extends Actor`** — Defines a class `Counter` that *extends* (builds on, inherits from) Akka's `Actor` class, so it gets actor behaviour.

**`var count = 0`** — Scala: a variable (`var` = can change) named `count`, starting at 0.

**`def receive = { case ... => ... }`** — `def` defines a method. `receive` is the method Akka calls for each message. Each `case X => action` line says "if the message is X, do this action" (*pattern matching*).

**`Increment` / `Get`** — Message types defined elsewhere: "add one" and "tell me the count".

**`count += 1`** — Add 1 to count (short for `count = count + 1`).

**`sender() ! count`** — `sender()` is the actor that sent the current message; `!` means "send this message to it" (here, the current count). Pronounced "tell".

**Scaling / thousands per JVM** — Actors are just small objects, so a single JVM can hold thousands (even millions) of them. *(JVM explained fully in "Learning Objectives" above)*

**Runtime schedules onto a thread pool** — The framework decides which actor runs on which thread, using a shared thread pool. *(thread pool explained fully in "Learning Objectives" above)*

**Supervision hierarchy / fault tolerance** — Actors are arranged in a family tree; a parent (*supervisor*) watches its children and decides what to do if one crashes (restart it, stop it, or report upward). *Fault tolerance* = continuing to work despite parts failing.

**Microservices / service** — Small separate programs that talk over the network. *(explained fully in "Why This Matters" and "8. Deadlock" above)*

**HTTP (HyperText Transfer Protocol)** — The standard set of rules (*protocol*) browsers and services use to send requests and responses over the web.

**Kafka / Kafka queue** — Apache Kafka is a widely used *message broker* that stores streams of messages ("events") so services can send and receive them reliably. *(message broker explained fully in "3. Locks — Mutexes" above)*

**Private state (its own database)** — Each microservice keeps its own data in its own database that other services can't touch directly. *(database explained fully in "Why This Matters" above)*

**Events** — Messages announcing that something happened ("OrderPlaced").

**Message ordering / exactly-once delivery** — Making sure messages are handled in the right order, and exactly once. *(exactly-once explained fully in "Importance" above)*

**Actor failure** — An actor crashing in the middle of its work.

**Dead-letter queue** — A special queue where messages that couldn't be delivered or processed are put aside, so they aren't lost and can be inspected later.
- *Analogy:* the post office's "undeliverable mail" room.

**Idempotency** — An operation is *idempotent* if doing it twice has the same effect as doing it once. This makes duplicate messages harmless.
- *Example:* "set balance to $50" is idempotent; "add $50 to balance" is not.

</details>

The **actor model** structures concurrent programs as a collection of **actors**, where:
- Each actor has a **mailbox** (a queue of messages)
- Each actor processes one message at a time (no concurrent access to its own state)
- Actors communicate **only by sending messages** (no shared state)
- An actor can: send messages to other actors, create new actors, change its own state

```
Actor A ──message──▶ Mailbox of B ──▶ Actor B processes sequentially
Actor C ──message──▶ Mailbox of B         (no locks needed for B's state)
```

**Why no locks:** Because each actor processes one message at a time, its internal state is never accessed concurrently. Synchronization is replaced by message sequencing.

**Frameworks:** Akka (Scala/Java), Erlang/OTP, Microsoft Orleans, Pekko.

**Akka actor example:**
```scala
class Counter extends Actor {
    var count = 0
    def receive = {
        case Increment => count += 1
        case Get       => sender() ! count
    }
}
// No synchronized needed — single-threaded per actor
```

**Scaling:** actors are cheap (thousands per JVM). The runtime (Akka) schedules actor executions onto a thread pool. Actors naturally support supervision hierarchies for fault tolerance.

**The connection to microservices:** Each microservice is, conceptually, an actor:
- It processes requests from its mailbox (HTTP/Kafka queue)
- It has private state (its own database)
- It communicates only by messages (HTTP, events)
- No shared memory between services

The actor model's problems in the large — message ordering, exactly-once delivery, actor failure — are exactly the problems of distributed systems. The solutions (supervision hierarchies, dead-letter queues, idempotency) are the same.

---

### 15. Why It Gets Harder on Different Machines

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Coordinate** — Make several workers agree or take turns. *(explained fully in "Importance" above)*

**Locks, atomic variables, shared queues** — The single-machine tools covered above: locks (one at a time), atomic variables (indivisible updates), queues shared by threads. *(explained fully in "Learning Objectives", "The Race Condition at the Memory Level" and "3. Locks — Mutexes" above)*

**~10–500 ns** — About 10 to 500 billionths of a second. `~` means "approximately". *(ns explained fully in "2. Threads — A Refresher with Deeper Detail" above)*

**Memory barrier** — An instruction that forbids reordering across it. *(explained fully in "6. Memory Visibility & Ordering" above)*

**Network / message** — Connected computers; packets of information sent between them. *(explained fully in "Importance" and "Why This Matters" above)*

**Unreliable network** — A network gives no guarantee that a message arrives, arrives once, or arrives on time.

**Retransmit** — Send again, usually because no confirmation came back. If the original did arrive after all, the receiver now has two copies.

**Clock drift** — Each computer's clock runs very slightly fast or slow, so clocks gradually disagree. *(global clock explained fully in "Why This Matters" above)*

**Fail independently / crash mid-operation** — One machine can die while others keep going, possibly halfway through a change, leaving data partly updated.

**How to read the table** — The left column is the single-machine idea from this chapter; the right is its multi-computer counterpart, which later chapters cover.

**Distributed lock (with fencing tokens)** — A lock across computers, plus increasing numbers that let storage reject a stale lock holder. *(explained fully in "Why This Matters" and "5. Atomic Operations & Compare-and-Swap (CAS)" above)*

**Distributed CAS / etcd transactions** — A compare-and-swap that works across many computers, built on top of consensus. *etcd* is a small, highly reliable key-value database (it stores key → value pairs) that uses consensus; it's the brain of Kubernetes (a system for running programs across many servers). An etcd *transaction* can say "if key X still has version 5, then write Y" — a distributed CAS.

**Write-write conflict / replicated data** — Two copies of data changed differently at the same time. *(explained fully in "Why This Matters" above)*

**Replication consistency** — Whether and when copies agree. *(explained fully in "Why This Matters" above)*

**Causality tracking / Lamport clocks / vector clocks** — *Causality* = which events could have influenced which ("A caused B"). Without a shared clock, computers track it with counters: a *Lamport clock* is a single number each computer bumps on every event and attaches to messages; a *vector clock* keeps one counter per computer, letting you tell "A happened before B" from "A and B happened independently". Named after Leslie Lamport, who introduced the idea.

**Thread pool exhaustion / service overload** — All threads busy so new work can't start; at the service level, a service receiving more requests than it can handle. *(thread pool explained fully in "Learning Objectives" above)*

**Backpressure** — Overloaded parts signalling senders to slow down. *(explained fully in "11. Thread Pools" above)*

**Supervisor tree** — The actor family tree in which parents restart failed children. *(explained fully in "14. The Actor Model" above)*

**Health check** — A small regular test ("are you alive and working?") sent to a service; failed checks remove it from use.

**Circuit breaker** — A safety switch in front of calls to another service: after too many failures it "trips" and fails new calls immediately for a while, instead of letting them pile up waiting for a service that's down.
- *Analogy:* the electrical breaker in your house that cuts power when something goes wrong, to stop a fire.

**Two Generals Problem** — A classic thought experiment: two generals must attack at the same time but can only communicate by messengers who might be captured. No number of confirmations can make both *certain* the other will attack. It proves that perfect agreement over an unreliable channel is impossible.

**Consensus algorithm / Raft / Paxos** — Step-by-step methods that let computers agree despite failures. *Raft* *(explained fully in "9. Livelock" above)* and *Paxos* (the older, famously hard-to-understand original by Leslie Lamport) are the best known.

</details>

This section is the conceptual bridge.

On a single machine, when two threads need to coordinate:
- They share memory → you can use locks, atomic variables, shared queues
- A lock acquisition takes ~10–500 ns
- A thread can observe another's memory (with proper synchronization)
- The OS can enforce ordering via memory barriers

**Across machines:**
- **No shared memory.** Every coordination must be done by sending messages over the network.
- **Messages can be lost.** The network is unreliable. A message you sent may never arrive.
- **Messages can be delayed.** A message you sent may arrive 5 seconds later, after the system state has changed.
- **Messages can be duplicated.** Networks can retransmit. You may process the same message twice.
- **No global clock.** Machines have independent clocks that drift. You cannot tell whose event happened first.
- **Processes fail independently.** A machine may crash mid-operation, leaving state partially modified.

| Single-machine | Distributed |
|----------------|-------------|
| Mutex | Distributed lock (with fencing tokens) |
| Atomic CAS | Distributed CAS (via consensus — e.g., etcd transactions) |
| Race condition | Write-write conflict in replicated data |
| Deadlock | Distributed deadlock (timeouts are the only practical solution) |
| Memory visibility | Replication consistency |
| Happens-before (JMM) | Causality tracking (Lamport clocks, vector clocks) |
| Thread pool exhaustion | Service overload / backpressure |
| Actor model | Microservices |
| Supervisor tree | Service dependency graph + health checks + circuit breakers |

**The hardest difference:** On a single machine, you can always distinguish "the lock holder crashed" from "the lock holder is slow" by checking its memory. On a network, you cannot. You can only wait and eventually timeout — but you don't know whether the remote process crashed or is just slow. This uncertainty is the root of the **Two Generals Problem** and drives the design of consensus algorithms like Raft and Paxos.

---

## Step-by-Step Execution

### What happens when two threads both try to `synchronized(this) { counter++; }` simultaneously?

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**`synchronized(this) { counter++; }`** — Take the current object's built-in lock, add 1 to `counter`, release the lock. *(explained fully in "3. Locks — Mutexes" and "The Race Condition at the Memory Level" above)*

**Core 0 / Core 1** — Two CPU cores, numbered from 0. *(explained fully in "Learning Objectives" above)*

**How to read the diagram** — Two columns, one per thread, with time flowing downward. `↓` means "next step". `→` lines are details of what happens within a step.

**`monitorenter` / `monitorexit`** — The JVM's own low-level instructions (*bytecode*, the instruction set the JVM runs) for entering and leaving a `synchronized` block — i.e. taking and releasing the object's monitor lock. *(monitor explained fully in "Learning Objectives" above)*

**Object header / mark word** — Hidden bookkeeping at the start of every Java object; the mark word records lock state. *(explained fully in "3. Locks — Mutexes" above)*

**CAS** — Compare-and-swap: one unbreakable "swap if unchanged" step. *(explained fully in "Learning Objectives" above)*

**Thread's id** — Each thread has an identifying number or reference; storing it in the mark word records "this thread owns the lock".

**Adaptive spinning** — Spinning (repeatedly re-checking) for a length of time the JVM adjusts based on how quickly this lock was released in the past. *(spin explained fully in "3. Locks — Mutexes" above)*

**LOAD / ADD / STORE / register** — Copy from memory into the CPU, add, copy back. *(explained fully in "The Race Condition at the Memory Level" above)*

**Spin budget exhausted** — The thread has spun as long as it's allowed; time to stop wasting CPU and go to sleep.

**Inflate / heavyweight ObjectMonitor** — Upgrade the lock to a full structure that can manage sleeping waiters. *(explained fully in "3. Locks — Mutexes" above)*

**`futex(WAIT)` / `futex(WAKE)` / parked** — Ask the Linux kernel to sleep this thread / wake a sleeping thread. *(explained fully in "3. Locks — Mutexes" above)*

**Kernel / kernel-mode / enter kernel** — The core of the OS; crossing into it is a system call, costing roughly 1–5 µs here. *(explained fully in "Prerequisites" and "2. Threads — A Refresher with Deeper Detail" above)*

**Waiters / wait list** — Threads sleeping until the lock is free. *(explained fully in "3. Locks — Mutexes" above)*

**Critical section / hot** — Code that must run one thread at a time. *(explained fully in "4. Semaphores" above)* *Hot* = run very often.

**Kernel transitions** — Each switch from program into kernel and back.

**Benchmark / single-threaded benchmark** — A *benchmark* is a test that measures how fast something is. A single-threaded benchmark uses one thread, so locks are never contended and look nearly free.

**Contention / dominant cost** — Competition for the lock. *(explained fully in "3. Locks — Mutexes" above)* *Dominant cost* = the biggest share of total time.

</details>

```
Thread 1 (Core 0):                     Thread 2 (Core 1):

monitorenter (this)                    monitorenter (this)
  ↓                                      ↓
CAS on object header mark word         CAS on object header mark word
  → Thread 1 wins (CAS succeeds)         → Thread 2 fails (CAS returns locked state)
  → mark word stores Thread 1's id       → spin briefly (adaptive spinning)
  ↓                                      ↓
Executes counter++:                    Spinning...
  LOAD counter → register
  ADD register + 1                     Spin budget exhausted:
  STORE register → counter               → inflate lock to heavyweight ObjectMonitor
  ↓                                      → futex(WAIT) — enter kernel, thread parked
  ↓
monitorexit (this)
  → CAS: mark word → unlocked
  → check for waiters: Thread 2!
  → futex(WAKE) — enter kernel, wake Thread 2
  ↓
Thread 2 wakes:
  → enters kernel-mode monitor wait list
  → acquires lock
  → executes counter++
  → releases lock
```

**Hidden cost:** If this critical section is hot (many threads, high frequency), the futex enter/exit (kernel transitions) happen constantly — each ~1–5 µs. A mutex that looks "instant" in single-threaded benchmarks can become the dominant cost under contention.

---

## Deep Dive

### The Java Memory Model: A Formal Look

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**JMM / happens-before (HB) / action** — Java's visibility rulebook; its "B is guaranteed to see A's writes" relation; the memory events it talks about. *(explained fully in "Learning Objectives" and "6. Memory Visibility & Ordering" above)*

**Formal** — Defined precisely, in mathematical terms, rather than loosely.

**Thread start / thread join** — Launching a thread; waiting for a thread to finish. *(explained fully in "6. Memory Visibility & Ordering" above)*

**Partial order** — A way of ordering things where some pairs are ordered ("A before B") but others are simply not comparable (neither before the other). Happens-before is like this: two actions in different threads with no synchronization between them have no HB order at all.
- *Analogy:* in a family tree, you can say a grandparent comes before a grandchild, but two cousins have no "before" relation.

**Sequential consistency** — All threads see all operations in one agreed order. *(explained fully in "6. Memory Visibility & Ordering" above)*

**Memory barrier** — Instruction preventing reordering across it. *(explained fully in "6. Memory Visibility & Ordering" above)*

**Synchronization primitive** — A basic synchronization tool: locks, `volatile`, atomic variables, thread start/join. *(primitive explained fully in "Mental Model" above)*

**Data race / DRF (Data-Race-Free) program** — A *data race* is unsynchronized concurrent access where at least one access is a write. *(explained fully in "7. Race Conditions" above)* A *DRF* program has none; for such programs Java promises they behave as if sequentially consistent.

**Optimization** — Changes the compiler/CPU make to run faster. *(explained fully in "6. Memory Visibility & Ordering" above)*

**`final` field** — A field declared `final` can be set only once, in the constructor, and never changed afterwards.

**Constructor** — The special method that runs when an object is created with `new`, setting up its starting values. In the example, `ImmutablePoint(int x, int y) { this.x = x; this.y = y; }` is a constructor: it copies the inputs `x` and `y` into the object's own fields (`this.x` means "this object's x").

**Object reference** — The address/handle by which code reaches an object. *(reference explained fully in "5. Atomic Operations & Compare-and-Swap (CAS)" above)*

**Immutable object** — An object that can never change after it's created. Safe to share between threads without locks because nobody can ever write to it.

**`final int x, y;`** — Declares two whole-number fields that can't change after construction.

**Publication / safe initialization** — *Publishing* an object makes it reachable by other threads. *(explained fully in "7. Race Conditions" above)* *Safe initialization* means other threads can never see it half-built.

**Singleton / `instance == null` / `new Singleton()`** — The one-shared-object pattern, "not created yet?", "create it". *(explained fully in "7. Race Conditions" above)*

**`Singleton getInstance() { ... }`** — A method named `getInstance` that returns (`return instance;`) the shared `Singleton` object, creating it if needed.

**`synchronized Singleton getInstance()`** — The same method, with the whole method locked: correct, but every call takes the lock.

**`volatile` + double-checked locking** — Check without a lock, then lock and check again; `volatile` makes it safe. *(explained fully in "7. Race Conditions" above)*

**`static` / `static class Holder` / `static final Singleton INSTANCE`** — `static` means "belongs to the class itself, not to any one object" — there's exactly one copy. `Holder` is a small class nested inside another. `INSTANCE` is a static final field created when the `Holder` class is first used.

**Class initialization / JVM spec** — The first time a class is used, the JVM runs its static setup exactly once, with built-in locking. The *JVM spec* (specification) is the official document defining how JVMs must behave. So `Holder.INSTANCE` is created lazily (only when first asked for) and safely, with no extra locks in your code.

</details>

The JMM is defined in terms of **actions** (read, write, lock, unlock, thread start, thread join) and a **happens-before** (HB) partial order over those actions.

**Sequential consistency** would require all threads to see all writes in a single global order. But providing sequential consistency is expensive — it requires memory barriers on every read and write. The JMM provides a **weaker** model: you only get ordering guarantees when you use explicit synchronization primitives.

**Data race free (DRF) programs:** If your program has no data races (all accesses to shared variables are properly synchronized), the JMM guarantees sequentially consistent behavior. The JMM is defined to reward correct programs and allow maximum optimization of incorrect ones.

**The `final` field guarantee:** A `final` field written in a constructor is guaranteed to be visible to any thread that sees the object reference — even without synchronization. This is why immutable objects are safe to share without locks: once constructed, their final fields never change, and their initial values are visible to all threads.

```java
// Safe — no synchronization needed for reading 'value'
class ImmutablePoint {
    final int x, y;
    ImmutablePoint(int x, int y) { this.x = x; this.y = y; }
}
```

**Publication and safe initialization:**
```java
// UNSAFE: non-volatile, non-final, no synchronized
Singleton instance;
Singleton getInstance() {
    if (instance == null) instance = new Singleton(); // race
    return instance;
}

// SAFE option 1: synchronized
synchronized Singleton getInstance() {
    if (instance == null) instance = new Singleton();
    return instance;
}

// SAFE option 2: volatile + double-checked locking
volatile Singleton instance;
Singleton getInstance() {
    if (instance == null) {
        synchronized(this) {
            if (instance == null) instance = new Singleton();
        }
    }
    return instance;
}

// SAFE option 3: initialization-on-demand holder (best for singletons)
static class Holder {
    static final Singleton INSTANCE = new Singleton();
}
Singleton getInstance() { return Holder.INSTANCE; }
// Class initialization is thread-safe by JVM spec
```

### False Sharing in Detail (practical impact)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cache line** — The 64-byte chunk in which memory moves between RAM and the caches; a core must own the whole line to write any part of it. *(explained fully in "5. Atomic Operations & Compare-and-Swap (CAS)" above)*

**False sharing** — Two threads write to *different* variables that happen to sit in the *same* cache line. Even though they don't share data, the hardware makes the cores fight over the line, sending it back and forth ("bouncing") on every write.
- *Analogy:* two people writing in different boxes of the same paper form, but only one can hold the form at a time, so they keep passing it back and forth.

**Array / `long[]` / `new long[2]`** — An *array* is a numbered row of values of the same type, stored side by side in memory. `long[]` is an array of 64-bit whole numbers. `new long[2]` makes one with 2 slots: `counters[0]` and `counters[1]` (numbering starts at 0).

**8 bytes / 64 bytes** — A `long` takes 8 bytes. 8 longs × 8 bytes = 64 bytes = one cache line, so putting counters 8 slots apart (`[0]` and `[8]`) puts them on different lines.

**Throughput collapses** — The amount of work done per second drops sharply. *(throughput explained fully in "3. Locks — Mutexes" above)*

**Padding** — Deliberately leaving unused space between variables so each lands in its own cache line.

**`@Contended` / annotation** — An *annotation* (written with `@`) is a label attached to code that tools or the JVM can read. `@Contended` asks the JVM to add padding around a field or class automatically. *Note:* in Java 8 it lived at `sun.misc.Contended`; from Java 9 at `jdk.internal.vm.annotation.Contended` as shown.

**`-XX:-RestrictContended`** — A JVM startup option (a *flag*, typed on the command line when launching Java). By default `@Contended` only works inside Java's own code; this flag lets your code use it too.

**`class Counter { volatile long value; }`** — A tiny class with one 64-bit volatile field. *(volatile explained fully in "Learning Objectives" above)*

**`LongAdder` / striped cell array** — Java's many-sub-counters counter. *(explained fully in "5. Atomic Operations & Compare-and-Swap (CAS)" above)* `counter.increment()` adds 1.

**`AtomicLong` / true sharing** — The 64-bit version of `AtomicInteger`. With it, all threads genuinely update the *same* variable ("true sharing"), so they contend on it for real. *(AtomicInteger explained fully in "5. Atomic Operations & Compare-and-Swap (CAS)" above)*

**100M increments** — 100 million (M = million) additions of 1.

**ms** — Milliseconds, thousandths of a second. *(explained fully in "2. Threads — A Refresher with Deeper Detail" above)* ~2,800 ms vs ~350 ms means the false-sharing version is about 8× slower.

</details>

```java
// Bad: counter[0] and counter[1] are in the same cache line
long[] counters = new long[2];
// Thread 0 writes counters[0], Thread 1 writes counters[1]
// Cache line bounces between cores — throughput collapses

// Good option 1: manual padding
// 8 longs × 8 bytes = 64 bytes = one cache line per counter
long[] paddedCounters = new long[2 * 8]; // use [0] and [8]

// Good option 2: @Contended (Java 8+, requires -XX:-RestrictContended)
@jdk.internal.vm.annotation.Contended
class Counter { volatile long value; }

// Good option 3: LongAdder (uses striped cell array internally)
LongAdder counter = new LongAdder();
counter.increment(); // low contention, no false sharing
```

**Benchmark (approximate, 2 threads, 100M increments):**
| Approach | Time |
|----------|------|
| Unpadded `long[]` (false sharing) | ~2,800 ms |
| Padded `long[]` | ~350 ms |
| `LongAdder` | ~280 ms |
| `AtomicLong` (true sharing) | ~1,600 ms |

---

## Real-World Example

### The Thundering Herd on Cache Expiry

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cache (software cache) / distributed cache** — In software, a *cache* is a fast store (usually in memory) of copies of data that is slow to get from its original source, like a database. A *distributed cache* is one shared by many servers over the network (e.g. Redis). *(hardware cache explained fully in "1. Concurrency vs Parallelism" above; Redis in "12. Event Loops")*

**Key / `product_catalog`** — Each item in the cache is stored under a name (*key*); here the key `product_catalog` holds the list of products.

**Heavily-read** — Asked for very, very often.

**TTL (Time To Live) / expiry** — How long a cached copy is kept before it's considered too old and removed (*expires*). After that, the next reader must fetch fresh data.

**Thundering herd** — When many waiters are all released at once and all rush to do the same thing, overwhelming something.
- *Analogy:* a shop's doors opening on sale day and the whole crowd stampeding to one counter.

**Concurrent requests / cache miss** — Requests being handled at the same time. A *cache miss* is when the data isn't in the cache, so it must be fetched from the original source. (A *hit* is when it is.)

**DB query** — A question sent to the database ("give me all products"). *(database explained fully in "Why This Matters" above)*

**Overloaded** — Given more work than it can handle, so everything slows down.

**500ms instead of 5ms / timeout storm** — Each query takes 100× longer, so callers give up (*time out*) in large numbers, often retrying and making it worse. *(timeout explained fully in "8. Deadlock" above)*

**Repopulated** — Filled in again.

**Root cause** — The underlying reason a problem happened, rather than its symptoms.

**Check-then-act / race condition** — Checking then acting on stale information; timing-dependent bug. *(explained fully in "7. Race Conditions" and "Learning Objectives" above)*

**Mutex-per-key** — A separate lock for each cache key, so only the first thread to miss rebuilds that key while the others wait for it. *(mutex explained fully in "Learning Objectives" above)*

**Probabilistic early expiration / `∝`** — Each reader, as the expiry time gets close, has a small random chance to refresh the data early; the chance grows as less time remains. `∝` means "proportional to" (grows in step with). The text's "∝ 1/time_remaining" means the chance gets bigger as the remaining time gets smaller. This way usually just one reader refreshes, before the herd forms.

**Staggered TTL / jitter** — Adding a small random amount (*jitter*) to each key's lifetime, so keys don't all expire at the same moment.

**Distributed lock** — A lock across many computers. *(explained fully in "Why This Matters" above)*

**Redis `SET key NX EX 10`** — A Redis command: `SET` stores a value under a key; `NX` ("Not eXists") means "only if the key doesn't already exist" — so only one caller wins; `EX 10` means "automatically delete it after 10 seconds", so a crashed winner can't hold the lock forever. *(Redis explained fully in "12. Event Loops" above)*

**Stale data** — Slightly out-of-date data; here, serving the old catalog for up to 10 seconds is acceptable.

**Failure mode** — A particular way something can go wrong.

**Chapter 25: Consensus** — A later chapter of this curriculum on how computers agree. *(consensus explained fully in "Importance" above)*

</details>

A distributed cache holds a heavily-read key (`product_catalog`). TTL expires.

**Without coordination:**
```
1,000 concurrent requests all get a cache miss simultaneously
All 1,000 fire a DB query for the same data
DB receives 1,000 identical queries → overloaded
Each query takes 500ms instead of 5ms → timeout storm
Cache is repopulated 1,000 times with the same data (wasted work)
```

**Root cause:** Classic race condition across threads (or servers): check-then-act without coordination on who gets to rebuild.

**Fixes (single-machine first, distributed later):**
1. **Mutex-per-key (single-machine):** first thread to miss acquires a per-key lock, others wait for the result
2. **Probabilistic early expiration:** before TTL expires, with probability ∝ 1/time_remaining, one thread regenerates early — spreads the load
3. **Staggered TTL:** add random jitter to TTL so all keys don't expire simultaneously
4. **Distributed lock (multi-machine):** Redis `SET key NX EX 10` — only the winner regenerates, others serve stale data for up to 10s

**The distributed equivalent** of the mutex-per-key (option 1) is a distributed lock — but distributed locks have their own failure modes (Chapter 25: Consensus).

---

## Failure Scenarios

### Scenario 1: Deadlock in a Connection Pool

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Service** — A program providing some function over the network. *(explained fully in "8. Deadlock" above)*

**DB connection pool / `pool_read` / `pool_write` / conns** — A set of ready-made database connections lent out to threads. *(explained fully in "4. Semaphores" above)* Here there are two pools of 10 connections ("conns") each — one used for reading data, one for writing.

**`acquire()`** — Borrow one connection; wait if none is free. *(explained fully in "4. Semaphores" above)*

**Request handler** — The code that handles one incoming request. *(request explained fully in "2. Threads — A Refresher with Deeper Detail" above)*

**`conn_w = ...`** — Store the borrowed write connection in a variable named `conn_w`. `//` starts a human-readable comment.

**Under load / exhausted** — While many requests are arriving; all connections in use. *(exhausted explained fully in "4. Semaphores" above)*

**Code path** — One particular route through the code (e.g. the "update profile" handler vs. the "place order" handler).

**Circular wait / deadlock** — A loop of threads each waiting for the next. *(explained fully in "8. Deadlock" above)*

**Diagnosis / `jstack` / `BLOCKED`** — Working out what's wrong; Java's thread-dump tool; the state of a thread waiting for a lock. *(explained fully in "8. Deadlock" above)* *Note:* threads waiting on a pool's internal queue are often shown as `WAITING` or `TIMED_WAITING` rather than `BLOCKED`, depending on how the pool waits; either way the dump shows them stuck.

**Consistent order** — Always take the pools in the same sequence — lock ordering. *(explained fully in "8. Deadlock" above)*

</details>

```
Service has two DB connection pools: pool_read (10 conns) and pool_write (10 conns)

Request handler:
  conn_w = pool_write.acquire()   // acquires write connection
  conn_r = pool_read.acquire()    // acquires read connection
  // ... use both, then release

Under load:
  10 threads each acquire conn_w (pool_write exhausted)
  All 10 try to acquire conn_r (pool_read not yet exhausted — but suppose 10 other threads did the same in opposite order)
```

Real scenario: one code path acquires write then read; another path acquires read then write → circular wait → deadlock.

**Diagnosis:** `jstack` shows all threads in `BLOCKED` state waiting for pool connections.

**Fix:** always acquire in consistent order (read pool before write pool), or use a single connection that can do both.

### Scenario 2: Memory Visibility Bug in Production

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production** — The real, live system serving real users (as opposed to a developer's laptop or a test environment).

**Memory visibility** — Whether one thread sees another's writes. *(explained fully in "6. Memory Visibility & Ordering" above)*

**`class WorkerThread extends Thread`** — A class that builds on Java's `Thread` class, so each `WorkerThread` object is a thread. *(extends explained fully in "14. The Actor Model" above)*

**`boolean stopped = false;`** — A true/false field, starting as false. Not `volatile`. *(boolean explained fully in "6. Memory Visibility & Ordering" above)*

**`void run()`** — The method a thread executes when it starts. `void` = returns nothing.

**`while (!stopped) { doWork(); }`** — Keep calling `doWork()` as long as `stopped` is false.

**JIT (Just-In-Time compiler)** — The part of the JVM that, while the program is running, translates frequently used Java code into fast native CPU instructions and optimizes it. *(compiler explained fully in "Why This Matters" above)*

**Hoist** — Lift a read out of a loop: since nothing *inside this thread's loop* changes `stopped`, the JIT may read it once before the loop and never again. The comment shows the effect: `if (stopped) { ... } while(true) doWork();` — in effect, loop forever. (`while(true)` = loop with no end.)

**Register / caches old value** — The value may be kept in a CPU register, so the thread never re-reads memory. *(explained fully in "The Race Condition at the Memory Level" and "6. Memory Visibility & Ordering" above)* (The comment's "CPU caches old value" is loose wording; the main culprit is the JIT/register effect, since hardware caches stay coherent.)

**`void stop()`** — A method another thread calls to set `stopped = true`.

**Graceful shutdown** — Stopping a program cleanly: finishing in-progress work and releasing resources before exiting, instead of being cut off.

**Pod / Kubernetes** — *Kubernetes* is a widely used system that runs and manages programs across many servers. A *pod* is its smallest unit: one running copy of a program (in one or more *containers*, i.e. packaged, isolated programs).

**Grace period** — The time Kubernetes gives a pod to shut down on its own after asking it to (30 seconds by default).

**SIGKILL** — A signal that forcibly kills a process immediately; the program gets no chance to clean up. *(signal explained fully in "8. Deadlock" above)*

**In-flight requests** — Requests that have started being processed but haven't finished. Killing the process mid-way loses them.

**`volatile boolean stopped = false;`** — The fix: making the flag volatile forces every loop iteration to really read it and makes the write visible. *(volatile explained fully in "Learning Objectives" above)*

**Node** — One computer in a distributed system. *(explained fully in "Why This Matters" above)*

**Replication / publish-subscribe notification** — Copying data to other machines *(explained fully in "Importance" above)*; *publish-subscribe* ("pub-sub") is a messaging style where senders publish messages to a named topic and everyone who subscribed to that topic receives them.

</details>

```java
class WorkerThread extends Thread {
    boolean stopped = false; // NOT volatile

    void run() {
        while (!stopped) {    // JIT may hoist this into a register
            doWork();         // seen as: if (stopped) { while(true) doWork(); }
        }
    }

    void stop() {
        stopped = true;       // Thread B writes, but Thread A's CPU caches old value
    }
}
```

**In production:** worker thread never terminates after `stop()` is called. Server cannot shut down gracefully. Pods in Kubernetes fail to terminate within grace period → SIGKILL → in-flight requests lost.

**Fix:** `volatile boolean stopped = false;` — ensures Thread A sees Thread B's write.

**This is the exact analogue of a distributed consistency bug:** one node writes a value (stop signal) and another node never observes it — because there is no mechanism propagating the write (no `volatile` in distributed: no replication, no publish-subscribe notification).

---

## Performance Considerations

### Amdahl's Law

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Parallelizable** — Able to be split up and worked on by several cores at the same time. *(parallelism explained fully in "Learning Objectives" above)*

**Speedup (S)** — How many times faster the program finishes with N cores than with one. S = 2 means twice as fast.

**Fraction p / `1 - p`** — *p* is the share of the work that can run in parallel, written as a decimal (0.95 = 95%). `1 - p` is the leftover share that must run one step at a time (*serial*), here 0.05 = 5%.

**N cores** — The number of CPU cores used. *(core explained fully in "Learning Objectives" above)*

**Amdahl's Law: S = 1 / (1 - p + p/N)** — Named after computer architect Gene Amdahl (1967). With N cores, the serial part still takes the same time (1 − p) while the parallel part shrinks to p/N. Add them for the new total time; speedup is 1 divided by that.
- *Worked example:* p = 0.95, N = 16: 1 − 0.95 = 0.05; 0.95 / 16 ≈ 0.059; total ≈ 0.109; S ≈ 1 / 0.109 ≈ 9.1×.

**`×` (as in 1.90×)** — "Times as fast".

**Efficiency (% efficient)** — Speedup divided by number of cores. 9.1× on 16 cores = 9.1/16 ≈ 57% — each core is only "worth" 57% of a full core.

**∞ (infinity)** — "Unlimited". With infinitely many cores, p/N becomes 0, leaving S = 1/0.05 = 20.

**Serial fraction / bottleneck** — The part that can't be parallelized. A *bottleneck* is the narrowest point that limits the whole flow.
- *Analogy:* the neck of a bottle limits how fast you can pour, however big the bottle is.

**Locks and coordination are serial** — While one thread holds a lock, the others wait, so the locked code runs one-at-a-time — it *is* serial work.

**Universal Scalability Law (USL) / coherency penalty / N² term** — An extension of Amdahl's Law by Neil Gunther. Besides the serial part, it adds a cost for cores having to keep each other up to date (*coherency*); since every pair of cores may need to talk, this cost grows roughly with N² (N × N). Result: after some point, adding cores makes throughput go *down*.

**Throughput / peaks** — Work done per second *(explained fully in "3. Locks — Mutexes" above)*; *peaks* = reaches its highest value.

**Cache synchronization overhead** — The cost of the cache coherence traffic between cores. *(explained fully in "1. Concurrency vs Parallelism" above)*

</details>

> If a fraction **p** of your program is parallelizable, the maximum speedup from N cores is: **S = 1 / (1 - p + p/N)**

```
Example: 95% parallelizable (p = 0.95)
  2 cores:  S = 1/(0.05 + 0.475) = 1.90× (90% efficient)
  16 cores: S = 1/(0.05 + 0.059) = 9.1× (57% efficient)
  64 cores: S = 1/(0.05 + 0.015) = 15.4× (24% efficient)
  ∞ cores:  S = 1/0.05 = 20× (maximum possible speedup!)
```

The **serial fraction** is the ultimate bottleneck. If 5% of your code is serial, you can never get more than 20× speedup no matter how many cores you add. Locks and coordination are serial — they are where Amdahl's serial fraction lives.

**Universal Scalability Law (USL):** Extends Amdahl by adding a coherency penalty (N² term) for cache synchronization overhead between cores. Explains why throughput peaks at some core count and then *decreases* as cores are added.

### Lock Contention vs No Contention

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Lock contention / uncontended / contended** — Threads competing for a lock; nobody competing; someone competing. *(explained fully in "3. Locks — Mutexes" above)*

**Mutex** — Lock allowing one thread at a time. *(explained fully in "Learning Objectives" above)*

**ns / µs** — Billionths / millionths of a second. *(explained fully in "2. Threads — A Refresher with Deeper Detail" above)*

**Single CAS** — One compare-and-swap instruction; all a free lock needs. *(explained fully in "Learning Objectives" above)*

**Kernel futex** — The Linux system call used to sleep and wake waiting threads. *(explained fully in "3. Locks — Mutexes" above)*

**Waiter / wake + rescheduling** — A thread waiting for the lock. *(explained fully in "3. Locks — Mutexes" above)* With many waiters, each must be woken and then wait again for the scheduler to give it a core (*rescheduling*). *(scheduler explained fully in "1. Concurrency vs Parallelism" above)*

**Rule of thumb** — A simple practical guideline, not an exact law.

**`>10%` / acquisitions** — More than 10 percent of the times a lock is taken (*acquisitions*).

**Redesign** — Change the structure of the code (e.g. finer locks, `LongAdder`, less shared state) rather than tweaking it.

</details>

```
Uncontended mutex lock: ~10–30 ns (single CAS)
Contended mutex (1 waiter): ~1–5 µs (kernel futex)
Contended mutex (many waiters): ~5–50 µs (wake + rescheduling)

Rule of thumb: if >10% of mutex acquisitions are contended, redesign
```

---

## Trade-offs

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trade-off** — A choice where gaining one benefit means accepting a cost somewhere else. There is rarely a single "best" option, only the best fit for the situation.
- *Analogy:* a sports car is fast but holds few passengers; a minivan is the reverse.

**Pros / cons** — Advantages / disadvantages.

**Coarse-grained / fine-grained locking** — One lock for everything vs. many locks each guarding a small part. *(explained fully in "3. Locks — Mutexes" above)*

**Parallelism / deadlock** — Truly simultaneous work; threads stuck waiting on each other forever. *(explained fully in "Learning Objectives" above)*

**Lock-free (CAS) / ABA problem / spin waste** — Coordinating with compare-and-swap instead of locks; CAS missing an A→B→A change; CPU time burned in retry loops. *(explained fully in "5. Atomic Operations & Compare-and-Swap (CAS)" above)*

**Throughput** — Work done per second. *(explained fully in "3. Locks — Mutexes" above)*

**Immutability / copy-on-write** — *Immutability*: data never changes after creation. *(immutable explained fully in "The Java Memory Model: A Formal Look" above)* *Copy-on-write*: instead of changing shared data, make a modified copy and then switch everyone over to the copy in one atomic step.

**Memory overhead / copy cost** — Extra memory for the copies, and time spent making them.

**Actor model / message passing / mailbox** — Independent workers that only exchange messages through inboxes. *(explained fully in "Learning Objectives" and "14. The Actor Model" above)*

**Isolation** — Parts being separated so they can't interfere with each other.

**Thread-per-request** — A new thread for every request. *(explained fully in "2. Threads — A Refresher with Deeper Detail" above)*

**Event loop / connection density / handler** — One thread juggling many connections; how many connections one thread (or machine) can serve; the function handling one event. *(explained fully in "12. Event Loops" above)*

**Coroutines / virtual threads** — Lightweight pausable tasks managed by a runtime / the JVM, not the OS. *(explained fully in "13. Async Programming & Promises/Futures" and "11. Thread Pools" above)*

**Runtime complexity** — Here: the extra machinery (and its subtle behaviours) the language runtime needs to make coroutines/virtual threads work.

**Pinning edge cases** — Unusual situations where a virtual thread gets stuck to ("pinned" to) its carrier OS thread and can't step aside while waiting, losing its advantage. *(carrier thread explained fully in "13. Async Programming & Promises/Futures" above)* An *edge case* is an unusual situation at the limits of normal use.

</details>

| Approach | Pros | Cons |
|----------|------|------|
| Coarse-grained locking | Simple, less deadlock risk | Poor parallelism |
| Fine-grained locking | High parallelism | Complex, deadlock risk |
| Lock-free (CAS) | No blocking, high throughput | Complex, ABA problem, spin waste under high contention |
| Immutability + copy-on-write | No locks at all | Memory overhead, copy cost |
| Actor model | No shared state, natural isolation | Overhead of message passing, mailbox management |
| Thread-per-request | Simple code | Thread count limits concurrency |
| Event loop | High connection density | No blocking allowed in handlers |
| Coroutines/virtual threads | Best of both worlds | Runtime complexity, pinning edge cases |

---

## Alternatives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**How to read this table** — Left: what you're trying to do. Right: which Java tool (or approach) is usually the best fit.

**`synchronized` / `ReentrantLock`** — Java's built-in lock keyword and its explicit lock class. *(explained fully in "Learning Objectives" and "3. Locks — Mutexes" above)*

**Low concurrency** — Few threads competing at once.

**`LongAdder` (striped)** — Many-sub-counter counter for heavy multi-thread updates. *(explained fully in "5. Atomic Operations & Compare-and-Swap (CAS)" above)*

**Single-writer, multiple-readers** — Data changed by one thread but read by many.

**`ReadWriteLock`** — A Java lock with two modes: many threads may hold the *read* lock together, but the *write* lock is exclusive (nobody else, not even readers).
- *Analogy:* many people may read a noticeboard at once, but when someone is changing it, everyone steps back.

**`StampedLock`** — A faster Java read/write lock that also offers *optimistic reads*: read without locking, then check a "stamp" (version number) to see whether a write happened meanwhile; if so, retry with a real lock.

**Lock-free queue / `ConcurrentLinkedQueue`** — A queue many threads can use without locks; Java's built-in one uses CAS. *(lock-free explained fully in "Learning Objectives" above)*

**Thread-safe map / `ConcurrentHashMap`** — *Thread-safe* means safe to use from many threads at once without extra locking. `ConcurrentHashMap` is Java's thread-safe map. *(explained fully in "3. Locks — Mutexes" above)*

**`ExecutorService` / virtual threads** — `ExecutorService` is Java's general interface for things that run tasks, such as thread pools; virtual threads are JVM-managed lightweight threads. *(explained fully in "11. Thread Pools" above)*

**High I/O concurrency / Java 21+ / coroutines** — Lots of simultaneous waiting on disks/networks; Java version 21 and later; pausable functions. *(explained fully in "11. Thread Pools" and "13. Async Programming & Promises/Futures" above)*

**Akka, Pekko** — Actor frameworks for the JVM. *(explained fully in "14. The Actor Model" above)*

</details>

For different concurrency goals:

| Goal | Recommendation |
|------|---------------|
| Simple shared state, low concurrency | `synchronized` or `ReentrantLock` |
| High-throughput counters | `LongAdder` (striped) |
| Single-writer, multiple-readers | `ReadWriteLock` or `StampedLock` |
| Lock-free queue | `ConcurrentLinkedQueue` |
| Thread-safe map | `ConcurrentHashMap` |
| Task execution | `ExecutorService` / virtual threads |
| High I/O concurrency | Virtual threads (Java 21+) or coroutines |
| Actor-based isolation | Akka, Pekko |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production** — The live system serving real users. *(explained fully in "Scenario 2: Memory Visibility Bug in Production" above)*

**Thread dump** — Snapshot of all threads and what they're waiting for. *(explained fully in "8. Deadlock" above)*

**Command line / shell commands** — The lines in backticks like `jstack <pid>` are commands typed into a *terminal* (a text window where you type instructions to the computer). Words in angle brackets like `<pid>` are placeholders you replace with a real value.

**PID (Process ID)** — The number the OS assigns to each running process, used to refer to it in commands. *(process explained fully in "Prerequisites" above)*

**`kill -3 <pid>`** — Despite its name, `kill` just sends a signal to a process. `-3` is signal number 3, SIGQUIT, which makes a JVM print a thread dump and keep running. *(SIGQUIT explained fully in "8. Deadlock" above)*

**`jstack <pid>`** — Java's tool that prints a thread dump of the process. *(explained fully in "8. Deadlock" above)*

**BLOCKED / contention** — Thread waiting for a lock; competition for a lock. *(explained fully in "8. Deadlock" and "3. Locks — Mutexes" above)*

**Monitor (verb)** — To watch measurements of a system over time.

**`vmstat -w 1`** — A Linux tool that prints system statistics; `-w` uses a wide layout and `1` means "print a new line every 1 second". In its output, column `r` is the number of threads ready to run (waiting for or using a CPU), and `b` is the number blocked waiting for I/O. *(Linux explained fully in "2. Threads — A Refresher with Deeper Detail" above)*

**Run queue / oversubscription** — The *run queue* is the list of threads ready to run but waiting for a core. *Oversubscription* = more runnable threads than cores, so threads wait their turn.

**I/O bottleneck** — Disk or network waiting is the limiting factor. *(I/O explained fully in "1. Concurrency vs Parallelism" above; bottleneck in "Amdahl's Law")*

**GC (Garbage Collection)** — The JVM's automatic memory cleanup: it periodically finds objects the program no longer uses and frees their memory. While it works, it may pause the program briefly.

**Full GC / `FGC` / `FGCT`** — A *full GC* cleans the entire memory area and usually causes the longest pauses. `FGC` is the count of full GCs so far; `FGCT` is the total time spent in them (seconds).

**`jstat -gcutil <pid> 1s`** — A Java tool that prints GC statistics (how full each memory area is, GC counts and times) for a process, every 1 second.

**`perf stat -e lock:* java ...`** — `perf` is a Linux performance-measurement tool; `stat` counts events; `-e lock:*` chooses all events in the "lock" category. *Note:* these are the Linux kernel's own lock events (and need a specially configured kernel), so they show kernel-level locking rather than Java `synchronized` locks directly; Java-level contention is usually measured with JVM tools (e.g. Java Flight Recorder) instead.

**Correlated** — Tending to change together.

**Queue size / unbounded / bounded / `LinkedBlockingQueue` / `CallerRunsPolicy`** — Thread-pool queue settings and the "caller runs it" rejection rule. *(explained fully in "11. Thread Pools" above)*

**Mask overload / latency explodes** — The queue hides the problem by absorbing work, while *latency* — how long each request takes from arrival to answer — grows enormously because requests wait in the ever-longer line.

**OOM / backpressure** — Out of memory; slow-down signals to senders. *(explained fully in "11. Thread Pools" above)*

**`ThreadFactory` / `newThread(Runnable r)`** — A `ThreadFactory` is an object a thread pool asks whenever it needs a new thread. A `Runnable` is any object holding a piece of work to run. The example code, piece by piece:
- `new ThreadFactory() { ... }` creates a factory on the spot (an *anonymous class* — a one-off class with no name).
- `public Thread newThread(Runnable r)` is the method the pool calls; it receives the work `r`.
- `Thread t = new Thread(r);` creates a thread to run that work.
- `t.setName("db-pool-" + counter.getAndIncrement());` gives it a name like "db-pool-0", "db-pool-1"… `+` joins text together; `getAndIncrement()` atomically returns the counter's value and adds 1.
- `return t;` hands the thread back to the pool.

**Metrics** — Numbers a running system records about itself over time (requests per second, thread count, memory used), shown on dashboards.

</details>

1. **Thread dumps are your first tool.** `kill -3 <pid>` (JVM) or `jstack <pid>` shows all threads, their state, and what lock they're waiting for. A set of threads all BLOCKED on the same lock indicates contention.
2. **Monitor `vmstat -w 1`.** `r` (run queue) > cores = oversubscription. `b` (blocked in I/O) > 0 = I/O bottleneck.
3. **`jstat -gcutil <pid> 1s` for GC in production.** Watch `FGC` (full GC count) and `FGCT` (full GC time).
4. **Correlated with lock contention:** `perf stat -e lock:* java ...` shows lock acquisition counts.
5. **Set thread pool queue sizes.** Unbounded queues (the default `LinkedBlockingQueue`) mask overload — the queue grows without bound, latency explodes, OOM eventually. Use bounded queues with `CallerRunsPolicy` for natural backpressure.
6. **Name your threads.** `new ThreadFactory() { public Thread newThread(Runnable r) { Thread t = new Thread(r); t.setName("db-pool-" + counter.getAndIncrement()); return t; } }` — named threads appear in thread dumps and metrics.

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Shared flag / `volatile`** — A true/false signal variable read by several threads; the keyword that keeps it visible. *(explained fully in "6. Memory Visibility & Ordering" and "Learning Objectives" above)*

**JIT / hoist reads into registers** — The JVM's runtime compiler; moving a read out of a loop and keeping the value in a CPU register. *(explained fully in "Scenario 2: Memory Visibility Bug in Production" above)*

**`synchronized(this)` vs `synchronized(otherObj)`** — Each object has its own lock. If method A locks `this` and method B locks some other object, they are using two different locks, so both can run at once — no protection. *(explained fully in "3. Locks — Mutexes" above)*

**Mutual exclusion** — Only one thread inside at a time. *(explained fully in "Learning Objectives" above)*

**`HashMap` / multithreaded / thread-safe** — `HashMap` is Java's ordinary, fast map, not designed for use by several threads at once. *Multithreaded* = using several threads. *Thread-safe* = correct even when used by many threads simultaneously. *(map and hash explained fully in "3. Locks — Mutexes" above)*

**Concurrent modification / rehashing race / infinite loop / Java 7** — When a `HashMap` gets full, it *rehashes*: builds a bigger bucket table and moves everything over. In Java 7, two threads doing this at once could link items into a circle, so later lookups would go round forever (an *infinite loop*). Java 7 is an older version of Java (2011).

**`ConcurrentHashMap`** — Java's thread-safe map. *(explained fully in "3. Locks — Mutexes" above)*

**`InterruptedException` / catch / swallow** — When one thread *interrupts* another (a polite "please stop what you're waiting for"), the waiting method throws `InterruptedException`. *(exception explained fully in "11. Thread Pools" above)* To *catch* it is to handle it; to *swallow* it is to catch it and do nothing, which loses the stop request.

**Re-throw / re-interrupt / `Thread.currentThread().interrupt()`** — Either pass the exception on (*re-throw*), or set the thread's "interrupted" mark again so code higher up notices: `Thread.currentThread()` gets the running thread, `.interrupt()` sets its interrupt mark.

**Unbounded queue / heap exhaustion / OOM / backpressure** — A queue with no size limit; using up all the heap memory; out-of-memory crash; slow-down signals. *(explained fully in "11. Thread Pools" and "13. Async Programming & Promises/Futures" above)*

**Kills the service** — The program crashes and stops serving requests.

</details>

1. **Not marking shared flags `volatile`.** The JIT may hoist reads into registers, making the flag permanently invisible.
2. **Using `synchronized` on different objects for the same data.** `synchronized(this)` in method A and `synchronized(otherObj)` in method B — no mutual exclusion.
3. **Using `HashMap` in a multithreaded context.** `HashMap` is not thread-safe — concurrent modification can cause infinite loops in Java 7 (rehashing race) and incorrect results always. Use `ConcurrentHashMap`.
4. **Catching `InterruptedException` and swallowing it.** Always either re-throw or re-interrupt the thread: `Thread.currentThread().interrupt()`.
5. **Thread pool with unbounded queue.** Under sustained overload, the queue grows to heap exhaustion and OOM kills the service — no backpressure.

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Senior engineer** — An experienced software engineer (typically 5+ years) trusted to design significant parts of a system.

**Over-synchronizing / under-synchronizing** — Using more locking than needed (slow) vs. less than needed (wrong results).

**Global lock / parallelism** — One lock protecting everything, so only one thread works at a time. *(parallelism explained fully in "Learning Objectives" above)*

**Profile (verb)** — Measure where a running program actually spends its time, using a *profiler* tool, before deciding what to change.

**`i++` / `map.put()` / `list.add()`** — Add 1 to `i`; store into a map; append to a *list* (an ordered collection of items). None of these is atomic on ordinary objects. *(atomic explained fully in "The Race Condition at the Memory Level" above)*

**Documented thread-safe** — The official description of a class says it's safe to use from many threads at once. If it doesn't say so, assume it isn't.

**`volatile` for compound operations / `AtomicLong`** — `volatile` doesn't make multi-step updates safe; use an atomic class or a lock. *(explained fully in "6. Memory Visibility & Ordering" and "False Sharing in Detail (practical impact)" above)*

**Hang** — Get stuck and never finish.

**Timeout on DB call** — A maximum waiting time when asking the database. *(timeout explained fully in "8. Deadlock" above)*

**Exhaust (a thread pool)** — All its threads are busy (here, stuck), so no new work can start. *(explained fully in "15. Why It Gets Harder on Different Machines" above)*

**Virtual threads / carrier OS thread / pinned** — Lightweight JVM-managed threads; the real OS thread running them; stuck to it. *(explained fully in "11. Thread Pools", "13. Async Programming & Promises/Futures" and "Trade-offs" above)* Before Java 24, a virtual thread that blocked inside `synchronized` couldn't step off its carrier, so a few such waits could tie up all carriers. *Note:* Java 24 (JEP 491, 2025) removed this pinning for `synchronized`, so the advice mostly applies to Java 21–23.

**Blocking I/O** — I/O where the thread waits for the result. *(explained fully in "12. Event Loops" and "13. Async Programming & Promises/Futures" above)*

**Thread exhaustion** — Running out of available threads. *(see "Exhaust" above)*

</details>

1. **Over-synchronizing: making everything `synchronized`.** Single global lock destroys parallelism. Profile contention before adding locks; remove locks where possible.
2. **Under-synchronizing: assuming an operation is atomic.** `i++`, `map.put()`, `list.add()` are not atomic. Always check whether the class is documented thread-safe.
3. **Using `volatile` for compound operations.** `volatile long counter; counter++;` has a race condition. Use `AtomicLong` or `synchronized`.
4. **Thread pools without timeouts.** A thread pool with tasks that can hang forever (no timeout on DB call) will eventually exhaust — every thread blocked waiting for a DB that will never respond.
5. **Virtual threads + `synchronized` + blocking.** Java virtual threads become pinned to their carrier OS thread when inside a `synchronized` block. With many virtual threads doing blocking I/O inside `synchronized`, you recreate the thread exhaustion problem. Use `ReentrantLock` instead.

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture** — The overall structure of a software system: its main parts and how they connect.

**Smell (architecture smell)** — A warning sign that something may be wrong in the design — not proof of a bug, but a reason to look closer.
- *Analogy:* a burning smell in the kitchen doesn't tell you exactly what's wrong, but you'd better check.

**Throughput / proportional to core count** — Work per second *(explained fully in "3. Locks — Mutexes" above)*; *proportional* = doubling cores should roughly double throughput.

**Serial bottleneck** — A part that runs one-at-a-time and limits everything. *(explained fully in "Amdahl's Law" above)*

**Thread dumps / BLOCKED / lock contention** — Snapshots of threads; waiting for a lock; competition for a lock. *(explained fully in "8. Deadlock" and "3. Locks — Mutexes" above)*

**Latency spikes** — Sudden jumps in how long requests take. *(latency explained fully in "Production Considerations" above)*

**Business hours / under load** — The times of day when real users are most active, so traffic is highest.

**Thread starvation** — Threads not getting their turn (or no thread being free to take new work). *(explained fully in "Learning Objectives" above)*

**Thread leak** — A bug where threads are created but never finished or returned, so the count keeps growing until resources run out.

**p999** — The 99.9th *percentile* latency: sort all request times; p999 is the value that 99.9% of requests are faster than — i.e. the slowest 1 in 1,000. It shows the worst experiences that averages hide.
- *Example:* if p999 = 800 ms, one request in a thousand takes 800 ms or longer.

**GC full collection / allocation rate** — A full garbage collection pass that can pause the program *(explained fully in "Production Considerations" above)*; *allocation rate* = how fast the program creates new objects (more objects → more frequent GC).

**Tune GC** — Adjust the garbage collector's settings (memory sizes, collector type) to reduce pauses.

</details>

- A service's throughput is not proportional to core count → serial bottleneck (likely a lock)
- Thread dumps show many threads BLOCKED on the same lock → lock contention, redesign needed
- Service latency spikes during business hours only → concurrency under load (possibly lock contention or thread starvation)
- Thread count in metrics grows over time without bound → thread leak (threads not returned to pool, or task queue growing)
- p999 spikes correlate with GC full collection events → tune GC or reduce allocation rate

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Junior / senior / principal engineer** — Career levels. *Junior*: early-career, learning. *Senior*: experienced, owns significant features *(explained fully in "Common Senior Engineer Mistakes" above)*. *Principal*: very senior, responsible for technical direction across many teams and systems.

**Concurrency primitives** — Basic tools like locks, atomics, volatile. *(primitive explained fully in "Mental Model" above)*

**System design constraint** — A fact that limits and shapes how the whole system must be designed.

**`synchronized` / throughput / scale** — Java's lock keyword; work per second; grow smoothly with more resources. *(explained fully in "Learning Objectives" and "3. Locks — Mutexes" above)*

**Memory visibility bugs** — Bugs where one thread doesn't see another's writes. *(explained fully in "6. Memory Visibility & Ordering" above)*

**x86 strong vs ARM weak memory model** — x86 CPUs reorder little, so many buggy programs happen to work; ARM CPUs reorder much more, exposing the bugs. *(explained fully in "6. Memory Visibility & Ordering" above)*

**Cloud instance** — A virtual computer rented from a cloud provider (like Amazon Web Services) by the hour. Many are now ARM-based (e.g. AWS Graviton).

**Apple Silicon** — Apple's own ARM-based chips (M1, M2, …) used in modern Macs.

**Contention / serializing force** — Competition for a lock forces threads into single file — it *serializes* them. *(explained fully in "3. Locks — Mutexes" above)*

**Service boundaries** — Where one service's responsibility ends and another's begins.

**Actor model / microservice architecture** — Independent units with private state that only exchange messages; an application built from many small services. *(explained fully in "Learning Objectives" and "Why This Matters" above)*

**Event sourcing** — Storing data as a permanent list of the events that happened ("deposited $50", "withdrew $20") rather than overwriting a current value; the current state is computed by replaying the events. Since events are only appended, never changed, there is less shared mutable state.

**Consensus / CRDTs / sagas** — Agreement among computers *(explained fully in "Importance" above)*; sagas = multi-step operations undone by compensating actions *(explained fully in "Intuition" above)*. A *CRDT* (Conflict-free Replicated Data Type) is a special data structure designed so that copies on different computers can be changed independently and always merge automatically to the same result, without coordination.
- *Example:* a "like" counter where each server counts its own likes and the total is the sum — merging never conflicts.

**USL (Universal Scalability Law)** — Amdahl's Law plus a coordination cost that can make throughput fall as you add cores. *(explained fully in "Amdahl's Law" above)*

**Coordination overhead** — Time and resources spent making parts agree or take turns rather than doing useful work.

</details>

Junior engineers see concurrency primitives as tools to prevent "crashes." Senior engineers use them to prevent incorrect results. Principal Engineers reason about concurrency as a **system design constraint** that shapes architecture.

**What junior engineers get wrong:** They add `synchronized` everywhere to be safe, then wonder why throughput doesn't scale. Or they remove synchronization to improve throughput, then wonder why results are occasionally wrong.

**What senior engineers commonly miss:** Memory visibility bugs. They test on a single machine (x86's strong memory model hides many JMM bugs) and don't realize code is broken on ARM (weak memory model). Bugs manifest in production on ARM-based cloud instances or Apple Silicon.

**What Principal Engineers think about:**
- **Contention is the serializing force.** Every lock is a point where parallelism converges to a serial bottleneck. Design data structures and service boundaries to minimize shared state, not to manage it safely.
- **The actor model's lesson:** if you eliminate shared state, you eliminate the need for most synchronization. Microservice architecture does this at the service level. Event sourcing does this at the data level.
- **Distributed systems inherit all of this.** Every race condition, visibility problem, and deadlock you've seen on a single machine reappears at larger scale across services. The distributed solutions (consensus, CRDTs, sagas) are all solving the same underlying problems — with worse failure modes and no hardware to help.
- **The cost of coordination grows faster than the benefit of parallelism** (USL). The art is knowing when more coordination overhead costs more than the parallelism gained.

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review** — A meeting or process where experienced engineers examine a system's design before (or after) it is built, asking questions like these to find weaknesses.

**Shared state / synchronization mechanism** — Data used by several threads; the tool protecting it. *(explained fully in "Learning Objectives" and "Concurrency vs Parallelism" above)*

**Access pattern** — How data is used: mostly reads or writes, how often, by how many threads.

**Peak load** — The highest amount of traffic the service receives.

**Blocked waiting for I/O / thread pool sized** — Threads waiting on disk/network; choosing the pool's thread count. *(explained fully in "11. Thread Pools" above)*

**Lock acquisition ordering / global lock ordering policy** — The sequence in which code takes locks; a team-wide rule fixing that sequence to prevent deadlock. *(explained fully in "8. Deadlock" above)*

**Tight loop / hot path** — A loop that runs very many times very quickly; a code route executed extremely often.

**Syscall / batched** — A request to the OS kernel *(explained fully in "2. Threads — A Refresher with Deeper Detail" above)*; *batching* = grouping many small requests into one bigger request to pay the fixed cost once.

**Deployed / in-flight requests / graceful shutdown** — *Deploying* = installing a new version of the software (which means stopping the old one). In-flight requests and graceful shutdown *(explained fully in "Scenario 2: Memory Visibility Bug in Production" above)*.

**Long-held lock** — A lock held for a long time, blocking others.

**Shared mutable state / event loop threads** — Data that can change and is used by several threads; the threads each running an event loop. *(explained fully in "12. Event Loops" above)*

**Downstream service / 10× normal latency** — A service this one calls. If it becomes ten times slower, every thread calling it is tied up ten times longer, so the pool can run out. *(latency explained fully in "Production Considerations" above)*

**Exhausts** — Runs out of free threads. *(explained fully in "15. Why It Gets Harder on Different Machines" above)*

**x86 / ARM memory model / `volatile`** — CPU families and their reordering rules; Java's visibility keyword. *(explained fully in "6. Memory Visibility & Ordering" above)*

**Contention level / measured** — How often threads compete for the lock, checked with real measurements rather than guessed. *(contention explained fully in "3. Locks — Mutexes" above)*

**Virtual threads / `synchronized` lock while doing I/O** — The pinning problem. *(explained fully in "Common Senior Engineer Mistakes" above)*

</details>

1. What shared state exists in this service? For each: what synchronization mechanism protects it? Is that mechanism appropriate for the access pattern?
2. Under peak load, how many threads will be active? How many will be blocked waiting for I/O? Is the thread pool sized to accommodate both?
3. Are there any lock acquisition orderings that could cause deadlock? Is there a global lock ordering policy?
4. Do any tight loops in hot paths make syscalls? Could those be batched?
5. What happens to in-flight requests when this service is deployed? Are there any long-held locks that would block graceful shutdown?
6. Is there any shared mutable state between the event loop threads? If so, how is it synchronized?
7. If a downstream service slows to 10× normal latency, what happens to this service's thread pool? How long until it exhausts?
8. Are there any `volatile` variables whose correctness depends on the x86 memory model? Would this service behave correctly on ARM?
9. What is the contention level on the most-acquired lock? Has it been measured?
10. If this service uses virtual threads, does any hot path hold a `synchronized` lock while doing I/O?

---

## Visual / Animation Specification

### Animation 1: Race Condition

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Animation specification / frame** — This section is a plan for an animated illustration. A *frame* is one still picture in the animation; frames shown one after another make it move.

**Race condition** — Timing-dependent bug. *(explained fully in "Learning Objectives" above)*

**`counter = 0` / `counter++`** — The shared counter starts at 0; each thread adds 1 to it. *(explained fully in "The Race Condition at the Memory Level" above)*

**LOAD / ADD / STORE / register** — Copy from memory into the CPU's register, add 1, copy back. *(explained fully in "The Race Condition at the Memory Level" above)*

**Interleaving** — The order in which the two threads' steps actually mix. *(explained fully in "Why This Matters" above)*

</details>

**Frame 1:** Show `counter = 0`. Two threads, side by side. Each about to execute `counter++`.

**Frame 2:** Thread 1: LOAD counter (reads 0). Arrow shows value 0 copied to Thread 1's register.

**Frame 3:** Thread 1: ADD → register = 1. Thread 2: LOAD counter — also reads 0 from memory (Thread 1 hasn't stored yet). Arrow shows 0 to Thread 2's register.

**Frame 4:** Thread 1: STORE 1 → counter. Counter shows 1.

**Frame 5:** Thread 2: ADD → register = 1 (its own copy). STORE 1 → counter. Counter shows 1 — but both threads incremented. Should be 2.

**Frame 6:** Show correct interleaving (Thread 1 completes all 3 steps before Thread 2 starts). Counter reaches 2.

### Animation 2: Deadlock

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Frame** — One still picture in the planned animation. *(explained fully in "Animation 1: Race Condition" above)*

**Lock / holds / requests** — A lock lets one thread in at a time; a thread *holds* a lock after taking it and *requests* one when trying to take it. *(explained fully in "Learning Objectives" above)*

**WAITING** — The thread is stopped, waiting for the lock. *(explained fully in "8. Deadlock" above)*

**Wait cycle / deadlock** — A loop of threads each waiting for the next; nobody can ever move. *(explained fully in "8. Deadlock" above)*

**Lock ordering** — Everyone takes locks in the same agreed order (A before B), so no cycle can form. *(explained fully in "8. Deadlock" above)*

</details>

**Frame 1:** Thread 1 holds Lock A. Thread 2 holds Lock B. Both shown as locked padlocks.

**Frame 2:** Thread 1 requests Lock B. Arrow points from Thread 1 → Lock B (held by Thread 2). Thread 1 shown as "WAITING."

**Frame 3:** Thread 2 requests Lock A. Arrow from Thread 2 → Lock A (held by Thread 1). Thread 2 shown as "WAITING."

**Frame 4:** Circular arrows highlight the wait cycle. Time passes. Neither thread moves. "DEADLOCK" label appears.

**Frame 5:** Resolution — Lock Ordering. Both threads acquire Lock A before Lock B. Thread 1 acquires A then B successfully. Thread 2 waits for A while Thread 1 holds it. Deadlock is impossible.

---

## Hands-On Tutorial

### Observing the Race Condition

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Hands-on tutorial** — A section where you run real code yourself to see the ideas in action. To run Java code you need the JDK installed. *(JDK explained fully in "3. Locks — Mutexes" above)*

**`public class RaceDemo { ... }`** — Defines a class named `RaceDemo` that anyone can use (`public`). In Java, all code lives inside classes. *(class explained fully in "6. Memory Visibility & Ordering" above)*

**`static int counter = 0;`** — One shared whole-number variable belonging to the class (`static` = a single copy shared by everything), starting at 0. Neither `volatile` nor atomic. *(static explained fully in "The Java Memory Model: A Formal Look" above)*

**`public static void main(String[] args)`** — The special method where a Java program starts running. `String[] args` holds any text options typed when starting the program (*String* = a piece of text; `[]` = an array of them).

**`throws InterruptedException`** — Declares that this method may let an `InterruptedException` escape (because it calls `join()`, which can be interrupted). *(explained fully in "Common Beginner Mistakes" above)*

**`int NUM_THREADS = 10;` / `int INCREMENTS = 100_000;`** — Two whole-number settings: 10 threads, each adding 1 a hundred thousand times. The `_` in `100_000` is only for readability; Java ignores it. Names written in CAPITALS conventionally mean "a fixed setting".

**`Thread[] threads = new Thread[NUM_THREADS];`** — Creates an array with 10 empty slots for threads. *(array explained fully in "False Sharing in Detail (practical impact)" above)*

**`for (int i = 0; i < NUM_THREADS; i++)`** — A counting loop: start `i` at 0; while `i` is less than 10, run the body, then add 1 to `i`. So the body runs for i = 0, 1, …, 9.

**`threads[i] = new Thread(() -> { ... });`** — Create a thread whose job is the code inside the lambda (inline unnamed function) and store it in slot `i`. *(lambda explained fully in "13. Async Programming & Promises/Futures" above)*

**`counter++; // ← not atomic`** — The racy increment. *(explained fully in "The Race Condition at the Memory Level" above)*

**`for (Thread t : threads) t.start();`** — "For each thread `t` in the array, start it." Then `t.join()` in the second loop waits for each to finish. *(start/join explained fully in "6. Memory Visibility & Ordering" above)*

**`System.out.println(...)`** — Prints a line of text to the screen. `"Expected: " + (NUM_THREADS * INCREMENTS)` joins the text with the number 10 × 100,000 = 1,000,000 (`*` means multiply in code).

**Lost increments** — Additions that vanished because two threads overwrote each other, so the actual total ends up below 1,000,000.

**`synchronized(RaceDemo.class) { counter++; }`** — Fix 1: lock on the `RaceDemo` class object itself (`RaceDemo.class`), which is one single object shared by all threads, so only one thread at a time increments. *(synchronized explained fully in "3. Locks — Mutexes" above)*

**`AtomicInteger` / `incrementAndGet()`** — Fix 2: an atomic counter; `incrementAndGet()` adds 1 atomically (using CAS) and returns the new value. *(explained fully in "5. Atomic Operations & Compare-and-Swap (CAS)" above)*

**`LongAdder` / `increment()`** — Fix 3: the many-sub-counter counter, fastest when lots of threads update it. *(explained fully in "5. Atomic Operations & Compare-and-Swap (CAS)" above)*

**Contention** — Competition between threads. *(explained fully in "3. Locks — Mutexes" above)*

**Benchmark / throughput / 1M** — Measure speed *(explained fully in "What happens when two threads both try to `synchronized(this) { counter++; }` simultaneously?" above)*; work per second; 1M = one million.

</details>

```java
public class RaceDemo {
    static int counter = 0; // NOT volatile, NOT atomic

    public static void main(String[] args) throws InterruptedException {
        int NUM_THREADS = 10;
        int INCREMENTS  = 100_000;

        Thread[] threads = new Thread[NUM_THREADS];
        for (int i = 0; i < NUM_THREADS; i++) {
            threads[i] = new Thread(() -> {
                for (int j = 0; j < INCREMENTS; j++) {
                    counter++;           // ← not atomic
                }
            });
        }
        for (Thread t : threads) t.start();
        for (Thread t : threads) t.join();

        System.out.println("Expected: " + (NUM_THREADS * INCREMENTS));
        System.out.println("Actual:   " + counter);
        // Actual is almost always less than expected — lost increments
    }
}
```

**Try fixing it three ways:**
1. `synchronized(RaceDemo.class) { counter++; }` — correct but slow
2. `AtomicInteger counter = new AtomicInteger(); counter.incrementAndGet();` — correct and faster
3. `LongAdder counter = new LongAdder(); counter.increment();` — correct and fastest under high contention

**Benchmark all three at 10 threads × 1M increments.** Observe the throughput difference.

### Reproducing a Deadlock

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Reproduce** — Make a bug happen on purpose. *(explained fully in "Concurrency vs Parallelism" above)*

**`Object lockA = new Object();`** — Creates a plain, empty Java object to use only for its built-in lock. *(object explained fully in "3. Locks — Mutexes" above)*

**`Thread t1 = new Thread(() -> { ... });`** — Creates a thread whose job is the code in the lambda. *(explained fully in "Observing the Race Condition" above)*

**`synchronized(lockA) { ... }`** — Take lockA's lock for the duration of the braces. Nested inside it, `synchronized(lockB)` takes lockB while still holding lockA. *(explained fully in "3. Locks — Mutexes" above)*

**`System.out.println`** — Prints a line of text. *(explained fully in "Observing the Race Condition" above)*

**`try { Thread.sleep(100); } catch (InterruptedException e) {}`** — Pause for 100 milliseconds, giving thread 2 time to grab lockB. `try { ... } catch (...) { ... }` means "run this; if this kind of exception happens, run the catch block instead" (here an empty one). *(Thread.sleep explained fully in "12. Event Loops" above; exception in "11. Thread Pools")*

**Opposite order** — t1 takes A then B; t2 takes B then A — exactly the circular-wait recipe for deadlock. *(explained fully in "8. Deadlock" above)*

**Hangs** — The program stops making progress and never finishes. *(explained fully in "Common Senior Engineer Mistakes" above)*

**Thread dump / `jstack <pid>`** — Snapshot of all threads; the tool that prints one for process number `<pid>`. *(explained fully in "8. Deadlock" and "Production Considerations" above)*

**`|` (pipe) / `grep -A 10 "BLOCKED"`** — In a terminal, `|` sends the output of the first command into the second. `grep` is a tool that searches text and prints matching lines; `"BLOCKED"` is what to search for, and `-A 10` also prints the 10 lines *After* each match (which show what lock the thread is waiting for and who holds it). *Note:* the JVM's thread dump also prints a ready-made "Found one Java-level deadlock" section at the end.

</details>

```java
Object lockA = new Object();
Object lockB = new Object();

Thread t1 = new Thread(() -> {
    synchronized(lockA) {
        System.out.println("T1 holds A, waiting for B");
        try { Thread.sleep(100); } catch (InterruptedException e) {}
        synchronized(lockB) { System.out.println("T1 done"); }
    }
});

Thread t2 = new Thread(() -> {
    synchronized(lockB) {
        System.out.println("T2 holds B, waiting for A");
        synchronized(lockA) { System.out.println("T2 done"); }
    }
});

t1.start(); t2.start();
// Program hangs — take a thread dump to observe the deadlock
// jstack <pid> | grep -A 10 "BLOCKED"
```

---

## Failure Injection Lab

### Lab: Observe Lock Contention Under Load

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure injection lab** — An exercise where you deliberately cause a problem (inject a failure) to watch how the system behaves and learn to diagnose it.

**Deploy a service** — Install and start a program that answers requests over the network. *(service explained fully in "8. Deadlock" above; deploy in "Architecture Review Questions")*

**Global `synchronized` counter** — One counter protected by one lock, used by every request. *(explained fully in "Common Senior Engineer Mistakes" and "3. Locks — Mutexes" above)*

**Load test / concurrent clients** — A *load test* sends lots of artificial requests to see how a system performs under pressure. *Clients* are the programs sending requests; *concurrent* clients send at the same time.

**Throughput / plateaus** — Work per second *(explained fully in "3. Locks — Mutexes" above)*; *plateaus* = stops rising and stays flat.

**~2×** — About twice the throughput of a single client.

**Amdahl's serial fraction** — The part that must run one-at-a-time, limiting speedup. *(explained fully in "Amdahl's Law" above)*

**Thread dumps / BLOCKED** — Thread snapshots; waiting for a lock. *(explained fully in "8. Deadlock" above)*

**Peak load** — Highest traffic. *(explained fully in "Architecture Review Questions" above)*

**`LongAdder`** — The striped counter. *(explained fully in "5. Atomic Operations & Compare-and-Swap (CAS)" above)*

**Near-linear scaling** — Throughput growing almost in direct proportion to the number of clients (double clients ≈ double throughput), until some other limit like the number of cores is reached.

**Throughput ceiling** — A maximum that can't be exceeded.

</details>

1. Deploy a service with a global `synchronized` counter incremented per request.
2. Load test with 1, 4, 8, 16, 32 concurrent clients.
3. **Expected:** throughput increases with clients up to ~2×, then plateaus or decreases (Amdahl's serial fraction from the global lock).
4. Capture thread dumps during peak load — see threads piled up in BLOCKED state.
5. **Fix:** replace with `LongAdder`. Re-test. Observe near-linear throughput scaling with client count.
6. **Learning:** a single contended lock is a throughput ceiling that no amount of hardware can overcome.

---

## Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Race condition vs data race** — Any timing-dependent bug vs. specifically unsynchronized simultaneous memory access with at least one write. *(explained fully in "Learning Objectives" and "7. Race Conditions" above)*

**`volatile` / `counter++` / thread-safe** — Visibility keyword; three-step increment; safe under many threads. *(explained fully in "6. Memory Visibility & Ordering", "The Race Condition at the Memory Level" and "Common Beginner Mistakes" above)*

**Double-checked locking / instance field** — The check–lock–check-again singleton pattern; the field holding the single object. *(explained fully in "7. Race Conditions" above)*

**`x = 1` then `flag = true`** — Thread A stores 1 into `x`, then sets a volatile signal `flag`. The question is about happens-before. *(explained fully in "6. Memory Visibility & Ordering" above)*

**Actor model** — Message-only workers with private state. *(explained fully in "14. The Actor Model" above)*

**Timing out / thread dumps / BLOCKED** — Requests giving up after a time limit; thread snapshots; waiting for a lock. *(explained fully in "8. Deadlock" above)*

**`UserSession.invalidate()`** — A made-up method name: the `invalidate` method of a `UserSession` class, presumably ending a user's login session. Many threads stuck there suggests it holds a heavily contended lock.

**Root cause** — The underlying reason. *(explained fully in "The Thundering Herd on Cache Expiry" above)*

**ARM / AWS Graviton / x86** — *AWS* (Amazon Web Services) is Amazon's cloud-computing business, renting computers over the internet. *Graviton* is its own ARM-based server chip. ARM's weak memory model exposes visibility bugs that x86 hides. *(ARM and x86 explained fully in "6. Memory Visibility & Ordering" above)*

**Rate limiter / requests/sec / 1,000 / 10K RPS** — A component limiting how many requests are allowed per second *(rate limiting explained fully in "4. Semaphores" above)*; RPS = requests per second; 10K = 10,000. *(explained fully in "2. Threads — A Refresher with Deeper Detail" above)*

**`AtomicLong` with CAS / `LongAdder`** — Atomic 64-bit counter; striped counter. *(explained fully in "False Sharing in Detail (practical impact)" and "5. Atomic Operations & Compare-and-Swap (CAS)" above)*

**Token bucket** — A classic rate-limiting method: a bucket fills with "tokens" at a steady rate (e.g. 1,000 per second) up to a maximum; each request must take a token; if the bucket is empty the request is refused or delayed.
- *Analogy:* a ticket dispenser that prints one ticket per millisecond; no ticket, no entry.

**Notification service / Kafka topic / duplicate notifications** — A service that sends messages to users (emails, phone alerts). A Kafka *topic* is a named stream of messages *(Kafka explained fully in "14. The Actor Model" above)*. *Duplicates* = the same notification sent twice, e.g. because a message was processed twice.

**Global lock held for 1 ms / 1/lock_hold_time / 100% saturation** — If every request must hold the same lock for 1 millisecond, at most 1 ÷ 0.001 s = 1,000 requests can pass per second. *Saturation* = the lock is busy 100% of the time.

</details>

**Conceptual:**

1. What is the difference between a race condition and a data race? Can you have one without the other?
2. Why does `volatile` not make `counter++` thread-safe?
3. Explain why the double-checked locking pattern is broken without `volatile` on the instance field.
4. Thread A writes `x = 1` then `flag = true` (flag is volatile). Thread B reads `flag` then reads `x`. Is Thread B guaranteed to see `x = 1`? Why?
5. How does the actor model eliminate the need for most synchronization? What does it sacrifice?

**Debugging:**

6. A service under load starts timing out. Thread dumps show 200 threads all BLOCKED on the same lock in `UserSession.invalidate()`. What is the likely root cause? How do you fix it?
7. A Java service on ARM (AWS Graviton) shows occasional wrong results that don't appear on x86. What class of bug is likely? What should you look for?

**Architecture:**

8. You are designing a rate limiter for a single-machine service. It must allow at most 1,000 requests/sec. Compare: (a) `synchronized` on a counter, (b) `AtomicLong` with CAS, (c) token bucket with `LongAdder`. Which would you choose for 10K RPS with 100 threads?
9. You are designing a distributed notification service. Multiple threads process events from a Kafka topic and must not send duplicate notifications. What single-machine concurrency mechanism maps to this, and why is the distributed version harder?

**Quantitative:**

10. A service has a single global lock held for 1 ms per request. At 1,000 RPS, what is the maximum throughput this service can achieve? (Hint: at 100% lock saturation, throughput = 1/lock_hold_time.)

---

## Solutions

### Exercise 4

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Volatile write / volatile read** — Storing to, and reading from, a `volatile` variable. *(explained fully in "6. Memory Visibility & Ordering" above)*

**happens-before (HB)** — If A HB B, B sees A's writes. *(explained fully in "Learning Objectives" and "6. Memory Visibility & Ordering" above)*

**Program order / transitivity** — Within one thread, earlier code HB later code; and if A HB B and B HB C then A HB C. *(explained fully in "6. Memory Visibility & Ordering" above)*

**The reasoning, as a chain** — (1) `x = 1` HB the volatile write to `flag` (same thread, program order). (2) That volatile write HB Thread B's volatile read of `flag` (volatile rule), *provided B actually reads `true`*. (3) That read HB B's read of `x` (program order in B). By transitivity, `x = 1` HB B's read of `x`, so B sees 1.

**Publication pattern** — Prepare data, then set a volatile flag to announce "ready"; readers check the flag first, then read the data. *(publish explained fully in "7. Race Conditions" above)*

</details>

Yes — Thread B is guaranteed to see `x = 1`. The volatile write to `flag` establishes a happens-before with the volatile read of `flag`. By the transitivity of HB, the write to `x = 1` (which HB the volatile write, by program order) also HB Thread B's read of `x`. This is exactly why the publication pattern (set data, then set volatile flag) works correctly.

### Exercise 10

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**1 ms = 0.001 s / `1/0.001`** — A millisecond is a thousandth of a second, so 1 ÷ 0.001 = 1,000: the lock can be passed from request to request at most 1,000 times per second. *(ms explained fully in "2. Threads — A Refresher with Deeper Detail" above)*

**Throughput / RPS** — Work per second; requests per second. *(explained fully in "3. Locks — Mutexes" and "2. Threads — A Refresher with Deeper Detail" above)*

**Amdahl's Law / serial section** — The part that runs one-at-a-time caps the total speed. *(explained fully in "Amdahl's Law" above)*

**Throughput ceiling** — An upper limit no extra threads or hardware can lift. *(explained fully in "Lab: Observe Lock Contention Under Load" above)*

</details>

The lock is held for 1 ms per request. This means the lock can be acquired at most 1/0.001 = **1,000 times/sec** — no matter how many threads are trying. Maximum throughput = **1,000 RPS**, regardless of adding more threads. (This is Amdahl's Law: the serial section — the locked region — is the throughput ceiling.)

---

## Interview Questions

### Beginner

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interview questions** — Typical questions asked in job interviews for software engineers, grouped by seniority level (beginner → principal).

**Race condition** — Timing-dependent bug. *(explained fully in "Learning Objectives" above)*

**Deadlock / necessary conditions** — Threads stuck waiting for each other; Coffman's four conditions that must all hold. *(explained fully in "8. Deadlock" above)*

**Mutex vs semaphore** — One holder with an owner vs. up to N holders with no owner. *(explained fully in "Learning Objectives" and "4. Semaphores" above)*

</details>

- What is a race condition? Give an example.
- What is a deadlock? What conditions are necessary?
- What is the difference between a mutex and a semaphore?

### Senior

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Java Memory Model / `volatile`** — Java's visibility rulebook; the keyword giving visibility and ordering but not atomicity. *(explained fully in "6. Memory Visibility & Ordering" above)*

**Compare-and-swap / lock-free counter** — The atomic "swap if unchanged" instruction; a counter built with a CAS retry loop. *(explained fully in "5. Atomic Operations & Compare-and-Swap (CAS)" above)*

**Thread pool / BLOCKED / diagnose** — Reusable threads; waiting for a lock; work out the cause. *(explained fully in "11. Thread Pools" and "8. Deadlock" above)*

**False sharing** — Separate variables in one cache line causing cores to fight over it. *(explained fully in "False Sharing in Detail (practical impact)" above)*

</details>

- Explain the Java Memory Model and what `volatile` provides.
- What is compare-and-swap? How is it used to build a lock-free counter?
- A thread pool of 100 threads is all BLOCKED. What are the possible causes? How do you diagnose?
- What is false sharing and how do you fix it?

### Staff

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Staff engineer** — A level above senior: an engineer who leads technical work spanning several teams.

**Amdahl's Law / multi-threaded service throughput** — The serial part limits speedup; how much work a service using many threads can do per second. *(explained fully in "Amdahl's Law" above)*

**JVM / double-checked locking / `volatile`** — Java's runtime; check–lock–check singleton; the keyword that makes it safe. *(explained fully in "Learning Objectives" and "7. Race Conditions" above)*

**Before Java 5** — Java 5 (2004) introduced a revised Java Memory Model that gave `volatile` its current, stronger ordering guarantees. Under the old model even a volatile field didn't make double-checked locking safe.

**`ConcurrentHashMap` still not thread-safe** — Each single operation is safe, but a *sequence* of them (check then put, get then put) is not atomic as a whole — the check-then-act problem. *(explained fully in "3. Locks — Mutexes" and "7. Race Conditions" above)*

**Priority inversion / priority inheritance** — A high-priority thread stuck behind a low-priority lock holder; temporarily boosting the holder. *(explained fully in "10. Starvation" above)*

</details>

- Explain Amdahl's Law and its implications for multi-threaded service throughput.
- How does the JVM's double-checked locking pattern work with `volatile`? Why was it broken before Java 5?
- Your service uses `ConcurrentHashMap` everywhere. Under what conditions is this still not thread-safe?
- Explain priority inversion. How does priority inheritance fix it?

### Principal

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal engineer** — A very senior engineer setting technical direction. *(explained fully in "Principal Engineer Perspective" above)*

**Thread-safe, high-throughput counter / metrics system / 10M events/sec** — A counter that's correct under many threads and very fast; a system that records measurements *(metrics explained fully in "Production Considerations" above)*; ten million events every second.

**Concurrent writes / multiple services** — Several services changing the same data at the same time. *(service explained fully in "8. Deadlock" above)*

**Distributed primitive / consensus / CRDT / distributed lock** — Basic multi-computer coordination tools. *(explained fully in "Importance", "Principal Engineer Perspective" and "Why This Matters" above)*

**Actor model / microservices / single-actor-system** — Message-only workers; small networked services. *(explained fully in "14. The Actor Model" above)* A "single actor system" means all actors running inside one program on one machine.

**Virtual threads (Java 21) / HTTP requests / `synchronized` / 10,000 concurrent requests / failure mode** — Lightweight JVM threads; web-style requests; Java's lock keyword; ten thousand requests in progress at once; the way it breaks (here, pinning exhausting the carrier threads). *(explained fully in "11. Thread Pools", "14. The Actor Model" and "Common Senior Engineer Mistakes" above)*

</details>

- Design a thread-safe, high-throughput counter for a metrics system processing 10M events/sec. Walk through your design choices.
- Your distributed system has a correctness bug that only appears under concurrent writes from multiple services. Draw the analogy to single-machine concurrency and explain which distributed primitive (consensus, CRDT, distributed lock) maps to which single-machine mechanism.
- Explain how the actor model's properties (single-threaded per actor, message passing only) map to microservices. What distributed systems problems arise that don't exist in a single-actor-system?
- A service uses virtual threads (Java 21) for handling HTTP requests. Each request handler acquires a `synchronized` lock to access a shared resource. Under load with 10,000 concurrent requests, what failure mode can occur? How do you fix it?

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Concurrency / parallelism / synchronization** — Interleaved progress; truly simultaneous execution; tools controlling how threads take turns and see changes. *(explained fully in "Importance", "Learning Objectives" and "Concurrency vs Parallelism" above)*

**Race condition / non-atomic operation / shared state** — Timing bug; an operation another thread can interrupt halfway; data many threads use. *(explained fully in "Learning Objectives" and "The Race Condition at the Memory Level" above)*

**Mutex / mutual exclusion / uncontended CAS / contended futex** — One-at-a-time lock; its guarantee; the ~10 ns fast path; the ~µs sleep-and-wake slow path. *(explained fully in "3. Locks — Mutexes" above)*

**CAS / lock-free algorithms / ABA problem** — Atomic swap-if-unchanged; lock-free methods built on it; its A→B→A blind spot. *(explained fully in "5. Atomic Operations & Compare-and-Swap (CAS)" above)*

**Algorithm** — A precise step-by-step method for solving a problem, like a recipe.

**Memory visibility / propagate / JMM / happens-before** — When writes become seen; spreading of writes between cores; Java's rulebook; its key guarantee. *(explained fully in "6. Memory Visibility & Ordering" above)*

**`volatile` vs `synchronized`** — Visibility + ordering only vs. visibility + ordering + mutual exclusion (so compound operations are safe). *(explained fully in "6. Memory Visibility & Ordering" above)*

**Deadlock / four conditions / timeouts** — Stuck waiting cycle; Coffman's conditions; giving up after a time limit. *(explained fully in "8. Deadlock" above)*

**Thread pools / amortize / CPU-bound vs I/O-bound** — Reused threads; *amortize* = spread a one-time cost over many uses; computing-heavy vs. waiting-heavy work. *(explained fully in "11. Thread Pools" above)*

**Event loops / connection density** — One thread juggling many connections. *(explained fully in "12. Event Loops" above)*

**Actor model / microservices** — Message-only workers; small networked services. *(explained fully in "14. The Actor Model" above)*

**Unreliable networks / independent failures** — Messages can be lost, delayed or duplicated; machines crash separately. *(explained fully in "15. Why It Gets Harder on Different Machines" above)*

**At scale** — With very large numbers of users, machines, or data.

</details>

Concurrency is the art of managing multiple things that happen simultaneously:

- **Concurrency** (interleaved) vs **parallelism** (simultaneous) — both require synchronization
- **Race conditions** occur when correctness depends on operation ordering without enforcing that order — root cause is non-atomic operations on shared state
- **Mutexes** provide mutual exclusion; their cost scales from ~10 ns (uncontended CAS) to ~5 µs (contended futex)
- **CAS** is the hardware primitive underlying all lock-free algorithms; its failure mode is the ABA problem
- **Memory visibility** is a real problem: writes don't instantly propagate; the JMM's happens-before relation is the formal guarantee
- **`volatile`** provides visibility + ordering but not atomicity; `synchronized` provides all three
- **Deadlock** requires four conditions — eliminating any one prevents it; timeouts are the practical solution
- **Thread pools** amortize thread creation cost; size them for the work type (CPU-bound vs I/O-bound)
- **Event loops** achieve high connection density with one thread; the price is no blocking allowed
- **The actor model** eliminates shared state by making communication explicit; this is the conceptual foundation of microservices

**The bridge:** Every single-machine concurrency problem reappears in distributed systems — amplified by the absence of shared memory, unreliable networks, and independent failures. The rest of this curriculum is solving these problems at scale.

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**✅** — A checklist tick: something you should now be able to explain in your own words.

**`counter++` / thread-safe / atomic** — Three-step increment; safe under many threads; indivisible. *(explained fully in "The Race Condition at the Memory Level" and "Common Beginner Mistakes" above)*

**Mutex: three-step mechanism / uncontended vs contended** — Try a CAS, spin briefly, then sleep in the kernel via futex; cheap when free, expensive when competed for. *(explained fully in "3. Locks — Mutexes" above)*

**`volatile`** — Java visibility keyword. *(explained fully in "6. Memory Visibility & Ordering" above)*

**Deadlock prevention strategies** — Lock ordering, timeouts, lock-free design. *(explained fully in "8. Deadlock" above)*

**Global lock / Amdahl's Law** — One lock for everything; the serial part caps speedup. *(explained fully in "Amdahl's Law" above)*

**Mutex vs semaphore vs atomic vs thread pool vs event loop vs actor model** — The chapter's main tools. *(explained fully in "Learning Objectives" above)*

</details>

- ✅ Why `counter++` is not thread-safe and what makes an operation atomic
- ✅ The three-step mechanism of a mutex and why uncontended is fast, contended is expensive
- ✅ What `volatile` guarantees in Java and what it doesn't
- ✅ Why deadlocks happen and three strategies to prevent them
- ✅ Why a global lock limits throughput regardless of hardware (Amdahl's Law)
- ✅ When to use: mutex vs semaphore vs atomic vs thread pool vs event loop vs actor model
- ✅ Why all of this becomes harder when components are on different machines

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Network layers** — Networking is organised as a stack of *layers*, each handling one job and relying on the one below: physical signals on wires, delivering packets between machines, reliable conversations between programs, and finally applications like the web.
- *Analogy:* sending a parcel: you pack it (application), the courier labels and routes it (transport/network), trucks and planes physically carry it (physical).

**Packet** — A small chunk of data sent over a network; big messages are split into many packets.

**TCP (Transmission Control Protocol)** — The rules most internet programs use to get a *reliable*, in-order stream of data between two programs: lost packets are resent, duplicates dropped, order restored. Web pages, email and most service-to-service calls use it.

**UDP (User Datagram Protocol)** — A simpler, faster alternative: send individual packets with no guarantee of arrival or order. Used where speed matters more than completeness, e.g. video calls and online games.

**Three-way handshake** — How TCP opens a connection: three messages — "SYN" (I'd like to talk), "SYN-ACK" (OK, I'd like to too), "ACK" (great) — so both sides know the other is ready.
- *Analogy:* "Can you hear me?" — "Yes, can you hear me?" — "Yes."

**Flow control** — The receiver telling the sender how much data it can accept, so a fast sender doesn't overwhelm a slow receiver (a form of backpressure). *(backpressure explained fully in "11. Thread Pools" above)*

**Retransmission** — Resending data that seems to have been lost. *(explained fully in "15. Why It Gets Harder on Different Machines" above)*

**Connection lifecycle** — The stages of a connection's life: opening, transferring data, closing (and the in-between states). *(connection explained fully in "1. Concurrency vs Parallelism" above)*

**Service-to-service calls** — One service sending a request to another and waiting for a response. *(service explained fully in "8. Deadlock" above)*

**Network partition** — A failure where the network splits into groups of machines that can talk within their group but not to the other group(s); each side may think the other has crashed.
- *Analogy:* a storm cuts the only bridge between two halves of a town; both halves keep living, but can't coordinate.

**Distributed coordination** — Making many computers agree or take turns. *(coordination explained fully in "Importance" above)*

</details>

**Chapter 3 — Network Layers, TCP & UDP.** You now understand what happens inside one machine when multiple things run simultaneously. The next question is: what happens when those machines need to communicate? Networking is the physical medium through which all distributed coordination flows. Understanding TCP — its three-way handshake, flow control, retransmission, and connection lifecycle — is the prerequisite for understanding why service-to-service calls fail in the ways they do, and why network partitions are the hardest class of failure in distributed systems.
