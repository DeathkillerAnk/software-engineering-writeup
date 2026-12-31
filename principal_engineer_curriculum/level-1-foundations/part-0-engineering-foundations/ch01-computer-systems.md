# Chapter 1 — Computer Systems

## Difficulty

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson of this curriculum (a curriculum is a planned sequence of lessons). This is Chapter 1, the very first one, so it explains the machine that everything later is built on.

**Intermediate / Advanced** — Difficulty labels. "Intermediate" means the ideas need some patience but no special background; "Advanced" means the later parts go into fine detail that even working engineers often don't know.
- *Example:* the first sections (the kitchen analogy, the big picture) are intermediate; the parts about page tables and memory allocators are advanced.

**The arrow `→`** — In this curriculum an arrow means "leads to", "becomes", or "then". Here "Intermediate → Advanced" means "starts intermediate and becomes advanced as you read on". You will see arrows used the same way in many diagrams below (step one → step two).

</details>

Intermediate → Advanced (progresses through the chapter)

## Importance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Computer** — A machine that stores information and follows a list of very precise instructions to transform that information. Phones, laptops, game consoles, and the big machines that run websites are all computers.
- *Analogy:* a tireless, extremely fast clerk who does exactly what a written instruction sheet says — nothing more, nothing less.

**Hardware** — The physical parts of a computer you could (in principle) touch: chips, memory sticks, disks, cables, network cards.

**Software** — The instructions that tell the hardware what to do. Software has no physical form; it is information stored inside the hardware.
- *Analogy:* hardware is a piano; software is the sheet music.

**Program** — One specific piece of software that does a job, e.g. a web browser, a calculator app, or the code behind a shopping website. When a program is started, we say it is *running*.

**Code / source code** — The text that programmers write to create a program, in a *programming language* (a strict, formal language such as Java, Python, or Go that a computer can translate into its own instructions).
- *Example:* the Java line `int total = 2 + 3;` is code meaning "create a whole-number box called total and put 2+3 in it".

**Machine / single machine** — Engineers often say "machine" to mean one computer. "A single machine" means one computer on its own, not connected to others for the purpose being discussed.

**Network** — A set of computers connected (by cables, Wi-Fi, fibre optics) so they can send each other messages. The Internet is a giant network of networks.
- *Analogy:* a postal system between houses; each letter takes time to arrive and can occasionally get lost.

**Server** — A computer (or a program on it) whose job is to wait for requests from other computers and answer them. When you open a website, your phone asks a server for the page.

**Distributed system** — A system made of many computers that cooperate over a network to act like one service. Google Search, Netflix, and your bank's app are all distributed systems.
- *Why it matters:* every one of those computers has the limits this chapter describes, and the network between them adds new problems (delays, lost messages). That is why the text says distributed systems are hard "because of the properties of single machines combined across a network".

**Property (of a system)** — A characteristic of how something behaves, e.g. "memory access takes about 100 nanoseconds" or "a crashed program loses what it hadn't saved". Here it means the built-in physical behaviours of one computer.

**"Must Know"** — The curriculum's highest importance rating: you cannot skip this chapter.

</details>

**Must Know** — Everything in this curriculum rests on understanding what a single machine can and cannot do. Distributed systems are hard precisely *because* of the properties of single machines combined across a network.

## Prerequisites
None — this is the foundation.

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block is long because it introduces the core vocabulary of the whole chapter; later blocks build on it.

**Bit** — The smallest piece of information a computer stores: a single 0 or 1. Physically it is something with two states, like a tiny switch that is off or on.
- *Example:* 3 bits can represent 8 different patterns (000, 001, 010, … 111), i.e. the numbers 0 to 7.

**Byte (B)** — A group of 8 bits. One byte can hold 256 different values (2⁸), enough for one English letter or a number from 0 to 255. Sizes of memory and files are counted in bytes.
- *Example:* the word "cat" stored as plain text takes 3 bytes, one per letter.

**Memory (RAM, Random Access Memory)** — The computer's short-term workspace: a huge row of numbered byte-sized boxes where running programs keep the data they are working on. It is fast but forgets everything when the power goes off. "Random access" means you can jump straight to any box by its number, not just read them in order.
- *Analogy:* a giant wall of numbered post-office boxes.

**Address** — The number of a box in memory. To read or write data, the computer says "give me the byte at address 1,000,000".
- *Analogy:* a house number on a street.

**Instruction** — One tiny command the processor understands, like "add these two numbers", "copy the value at address X", "compare these two", or "jump to step 57". A program, once translated, is a long list of instructions stored in memory.

**CPU (Central Processing Unit) / processor** — The chip that actually carries out instructions, one tiny step at a time but billions of times per second. Everything a computer "does" is ultimately the CPU executing instructions.
- *Analogy:* a cook following a recipe line by line, extremely fast.
- *Example:* when you type 2+3 in a calculator app, somewhere in the CPU an "add" instruction produces 5.

**Executing an instruction (fetch, decode, execute, retire)** — The four stages a CPU goes through for each instruction: *fetch* (get the next instruction from memory), *decode* (work out what it means), *execute* (do it), *retire* (officially record the result and move on to the next instruction). "Trace from fetch to retire" means follow one instruction through all four stages. Explained step by step in "1. The CPU" below.
- *Analogy:* read the next recipe line, understand it, do it, tick it off.

**Register** — A tiny storage slot *inside* the CPU itself, holding one number (typically 8 bytes). It is the fastest storage there is, but a CPU has only a few dozen of them. The CPU does its arithmetic on values in registers.
- *Analogy:* the few things you can hold in your hands while cooking.

**Cache** — A small, very fast memory placed between the CPU and main memory (RAM) that keeps copies of recently used data, so the CPU doesn't have to wait for slow RAM every time. In general computing, "cache" means any fast, small store of copies of something slower to fetch.
- *Analogy:* keeping the salt on the counter instead of fetching it from the pantry every time.

**Memory hierarchy** — The ladder of storage types from tiny-and-fastest to huge-and-slowest: registers → caches → RAM → SSD → hard disk → (other computers over the network). Each step down is bigger and cheaper per byte but slower.
- *Why it matters:* most performance problems come from data sitting too far down this ladder.

**OS (Operating System)** — The master program that starts when the computer boots and manages everything else: it decides which program runs when, gives programs memory, and controls access to disks, screens, and the network. Examples: Linux, Windows, macOS, Android, iOS.
- *Analogy:* the manager of a shared office building who hands out rooms, keys, and meeting slots so tenants don't fight.

**Kernel** — The core, most privileged part of the operating system. It runs with full control of the hardware; ordinary programs do not.
- *Analogy:* the building manager's office with the master keys.

**Process** — A running instance of a program, together with everything the OS gives it: its own private memory, its open files, and permissions. Open two browser windows of separate apps and you have (at least) two processes.
- *Analogy:* a tenant company renting its own sealed office suite.

**Thread** — A single sequence of instructions being executed inside a process. A process can have many threads that all share the process's memory, each doing a different job at the same time.
- *Analogy:* workers inside one office suite; they share the same filing cabinets but each follows their own to-do list.

**"A thread is a lightweight process"** — A common, shallow one-line definition. It's roughly true (threads are cheaper to create than processes) but hides the real differences — what is shared, what is private, what each costs — which this chapter explains.

**System call (syscall)** — A request from a normal program to the kernel to do something privileged on its behalf, such as read a file, send network data, or get more memory. Explained fully in "5. System Calls" below.
- *Analogy:* a tenant phoning the building manager to unlock the storeroom, because tenants aren't given that key.

**Expensive (in computing)** — Takes a lot of time (or memory) compared with simple operations. A system call is "expensive" because it takes hundreds of times longer than an addition.

**Kernel space vs user space** — Two zones the CPU and OS enforce. *Kernel space* is where the kernel runs with full privileges. *User space* is where ordinary programs (your app, the browser) run with restricted privileges. The *boundary* is the controlled doorway (the system call) between them.

**I/O (Input/Output)** — Any movement of data between the CPU/memory and the outside world: reading a file from disk, receiving data from the network, typing on a keyboard, drawing on a screen.

**Blocking I/O vs non-blocking I/O** — With *blocking* I/O, a thread asks for data and is paused ("blocked") until the data arrives. With *non-blocking* I/O, the request returns immediately — either with data or with "nothing yet" — and the thread can do other work meanwhile.
- *Analogy:* blocking = standing at the bakery counter until your bread is ready; non-blocking = taking a ticket, running other errands, and coming back when your number is called.

**Memory allocation** — Reserving a piece of memory for a program to use (and later *freeing* it so it can be reused).

**Stack vs heap** — Two regions of a program's memory. The *stack* is a neat, automatic pile that holds a function's short-lived working data and is cleaned up instantly when the function finishes. The *heap* is a large general-purpose area for data that must live longer or whose size isn't known in advance; managing it takes more work.
- *Analogy:* stack = a pile of plates (add on top, remove from top, instantly); heap = a big warehouse where you must find free space and later clear it out.

**Garbage collection (GC)** — An automatic cleaner, built into languages like Java, Go, and Python, that finds heap data the program can no longer use ("garbage") and frees it, so programmers don't have to free memory by hand.

**CPU scheduling** — The OS deciding which thread gets to run on which CPU at each moment, since there are usually far more threads than CPUs.
- *Analogy:* a referee deciding which player is on the field and for how long.

**Latency** — How long one operation takes from start to finish (the waiting time). Measured in units like nanoseconds or milliseconds.
- *Example:* if a web page takes 0.2 seconds to load after you click, the latency is 200 milliseconds.

**Service / latency-sensitive service** — A *service* is a program running on a server that answers requests from others (e.g. a "payment service"). A *latency-sensitive* service is one where slow answers are a real problem — trading systems, games, search, checkout.

**Latency cost hierarchy** — The memory hierarchy expressed as times: roughly how many nanoseconds each kind of access costs. The table in "Latency Cost Table" below lists the numbers.

**Reason quantitatively** — Reason with actual numbers ("this will take about 0.5 ms × 4 calls = 2 ms") instead of vague words ("this is slow").

</details>

By the end of this chapter you will be able to:

1. Trace a CPU instruction from fetch to retire, including the role of caches, registers, and the memory hierarchy.
2. Explain what a process and a thread are at the OS level — not just "a thread is a lightweight process."
3. Explain what a system call is, why it is expensive, and when it is unavoidable.
4. Distinguish kernel space from user space and explain why the boundary matters.
5. Explain blocking I/O vs non-blocking I/O and describe the costs of each.
6. Explain how memory is allocated on the stack vs the heap, and what garbage collection fundamentally does.
7. Reason about CPU scheduling and its consequences for latency-sensitive services.
8. Use the latency cost hierarchy to reason quantitatively about performance.

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Distributed system** — Many computers cooperating over a network to provide one service. *(explained fully in "Importance" above)*

**Black box** — Something you use without knowing what happens inside: you see inputs and outputs only. The section argues you must *not* treat a computer this way.
- *Analogy:* driving a car without any idea what the engine does — fine until it makes a strange noise.

**Latency** — How long one operation takes. *(explained fully in "Learning Objectives" above)*

**Tail latency** — The latency of the *slowest* small fraction of requests (e.g. the slowest 1 in 100 or 1 in 1,000), as opposed to the typical one. If most requests take 5 ms but 1 in 100 takes 200 ms, the "tail" is 200 ms.
- *Why it matters:* a user loading a page that triggers 100 requests will very likely hit at least one slow one, so the tail often decides what users feel.

**GC pause** — A moment when the garbage collector (the automatic memory cleaner) stops the program's work to clean up memory. During the pause the program answers nothing. Explained in "11. Garbage Collection".

**Thread exhaustion** — When a program has a fixed number of threads (workers) and all of them are busy or stuck waiting, so new work cannot start. Explained in "Scenario 1" below.

**I/O saturation** — When a disk or network link is handling as much data as it physically can; extra requests just queue up and wait.
- *Analogy:* a motorway at full capacity — adding cars only lengthens the traffic jam.

**Cascading failure** — When one part failing or slowing down causes the parts that depend on it to fail, which causes their dependents to fail, like falling dominoes.

**Physical root** — The underlying cause in real hardware behaviour (electricity, distances on a chip, disk motors), as opposed to the symptom you see in software.

**CPU, memory, operating system** — The processor, the computer's working memory, and the managing master program. *(explained fully in "Learning Objectives" above)*

**Principal Engineer** — A very senior engineering role: someone who guides the technical direction of many teams and large systems. This curriculum aims to teach the thinking expected at that level.

**Context switch** — When the CPU stops running one thread and starts running another, which requires saving the first thread's state and loading the second's. It takes time (microseconds). Explained in "4. Context Switching".
- *Analogy:* putting a bookmark in one book, putting it away, and finding your place in another book.

**Threads vs event loops** — Two ways to handle many tasks at once. *Threads:* give each task its own worker. *Event loop:* one worker keeps a list of tasks and repeatedly handles whichever is ready next, never waiting idly. Explained in "9. I/O — Blocking vs Non-Blocking".

**Cache miss** — When the CPU looks for data in its cache and it isn't there, so it must fetch it from slower memory. The opposite is a *cache hit*.

**False sharing** — A hidden slowdown where two threads on different CPU cores change *different* pieces of data that happen to sit in the same small chunk of cache, so the hardware keeps shuffling that chunk back and forth between cores. Explained in "The Cache Hierarchy".

**Throughput** — How much work gets done per unit of time, e.g. "10,000 requests per second". Different from latency (how long *one* item takes).
- *Analogy:* for a motorway, latency is how long your trip takes; throughput is how many cars pass per hour.

**Service** — A program on a server that answers requests from other programs. *(explained fully in "Learning Objectives" above)*

**System call / syscall-heavy code** — A system call is a program's request to the kernel. *(explained fully in "Learning Objectives" above)* "Syscall-heavy" code makes very many of them, paying the crossing cost each time.

**Idle CPU** — A CPU that isn't busy doing useful work. The section's point: code can be slow even when the CPU looks mostly idle, because time is spent crossing into the kernel or waiting.

**Abstraction** — A simplified layer that hides messy details underneath so you can think at a higher level. A "file" is an abstraction over magnetic or electronic storage cells; a "database" is an abstraction over files.
- *Why it matters:* every abstraction in this curriculum (databases, queues, clusters) is built on the physical machine this chapter describes, so its limits leak through.

</details>

You cannot design distributed systems well if you think of a single machine as a black box. Every distributed systems problem — latency, tail latency, GC pauses, thread exhaustion, I/O saturation, cascading failures — has a physical root in how CPUs, memory, and operating systems actually work.

A Principal Engineer who doesn't know what a context switch costs cannot reason about whether to use threads vs event loops. One who doesn't know what a cache miss costs cannot explain why false sharing destroyed their service's throughput. One who doesn't know how system calls work cannot understand why syscall-heavy code is slow even on idle CPUs.

This chapter is your physical model of the machine. Every abstraction in this curriculum lives on top of it.

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mental model** — A simplified picture in your head of how something works, good enough to predict its behaviour.

**CPU / instruction** — The processor and the tiny commands it carries out. *(explained fully in "Learning Objectives" above)*

**Executes sequentially** — Carries out instructions one after another, in order (from the program's point of view). Modern CPUs secretly overlap work, but the *result* always looks as if it happened in order.

**Fetching from memory** — Reading something (an instruction or data) out of memory into the CPU. Programs themselves live in memory, so the CPU must fetch each instruction before running it.

**Memory / cache** — The computer's working storage and the small fast copy of it near the CPU. *(explained fully in "Learning Objectives" above)*

**"Memory is slow"** — Compared with the CPU, yes: one trip to main memory (~100 nanoseconds) is time enough for the CPU to do hundreds of simple instructions.

**OS (operating system) / process** — The managing master program, and a running program with its own private memory. *(explained fully in "Learning Objectives" above)*

**Illusion of infinite, isolated processes running simultaneously** — The OS makes every process feel as if it has the whole machine: lots of private memory (*infinite* — really just very large), no ability to see or damage other processes (*isolated*), and running at the same time as everything else (*simultaneously* — really, the OS switches between them so fast you can't tell).
- *Analogy:* a juggler with 3 hands keeping 50 balls in the air — each ball seems to be flying continuously.

**System call** — A program's request to the kernel. *(explained fully in "Learning Objectives" above)*

**I/O (Input/Output)** — Moving data to/from things outside the CPU and memory: disks, network, keyboard. *(explained fully in "Learning Objectives" above)* The mental model says I/O is mostly *waiting*, because those devices are far slower than the CPU.

**Optimization** — Changing a program so it runs faster or uses fewer resources, without changing what it does.

**"Touch" memory** — Engineer slang for reading or writing a memory location.

**Overhead** — Extra cost (time, memory) spent on bookkeeping instead of the actual useful work.
- *Analogy:* the time spent driving to the shop is overhead; buying the milk is the useful work.

**User/kernel boundary** — The controlled doorway between ordinary programs (user space) and the privileged kernel. Crossing it (via a system call) costs time. *(explained fully in "Learning Objectives" above)*

</details>

> **A computer is a CPU that executes instructions sequentially, fetching them from memory. Memory is slow. Caches make it faster. The OS gives you the illusion of infinite, isolated processes running simultaneously. System calls are the boundary between your program and the OS. I/O is the act of waiting for something outside the CPU.**

Keep this in your head at all times. Every optimization in this curriculum is about:
- Reducing the number of times you touch slow memory
- Reducing the amount of time you spend waiting (I/O)
- Reducing the overhead of crossing the user/kernel boundary

---

## Intuition

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**CPU** — The processor that executes instructions; the "chef" in this analogy. *(explained fully in "Learning Objectives" above)*

**Registers** — The handful of storage slots inside the CPU; the "cutting board". *(explained fully in "Learning Objectives" above)*

**L1 / L2 / L3 cache** — Three levels of cache. L1 ("level 1") is the smallest and fastest, right next to the CPU's calculating circuits; L2 is bigger and a bit slower; L3 is bigger still, slower, and usually shared by all cores on the chip. The CPU checks L1 first, then L2, then L3, then RAM.
- *Analogy:* L1/L2 = the counter within arm's reach; L3 = a shelf a few steps away.

**RAM (main memory)** — The computer's big working memory. *(explained fully in "Learning Objectives" above)* In the analogy, the pantry.

**Disk** — Long-term storage that keeps data when power is off (a hard disk drive or a solid-state drive). Much bigger than RAM but far slower. In the analogy, a warehouse across town.

**Network** — The connection to other computers. *(explained fully in "Importance" above)* In the analogy, a supplier in another country — the slowest source of all.

**Core** — One independent instruction-executing unit inside a CPU chip. A modern "8-core CPU" is really 8 processors on one chip, each able to run one thread at a time. In the analogy, each chef is a core.

**Thread / OS thread scheduler** — A thread is one sequence of instructions being run. *(explained fully in "Learning Objectives" above)* The *scheduler* is the part of the OS that decides which thread runs on which core and when — the "helper" in the analogy who puts a waiting chef on break and brings in another.

**Block / blocking** — To be stuck waiting for something (like data from disk) and unable to continue. A blocked thread is set aside so a core isn't wasted.

**Context switching** — Swapping which thread is running on a core (saving one's state, loading another's). *(introduced in "Why This Matters" above; explained fully in "4. Context Switching")*

**I/O scheduling** — The OS deciding the order in which waiting disk/network requests are handled, and waking up the right thread when its data arrives.

</details>

Imagine a chef (CPU) working in a kitchen (the computer). The chef has:
- A cutting board in front of them (registers — fast, tiny, expensive)
- A counter within arm's reach (L1/L2 cache — fast, small)
- A pantry a few steps away (L3 cache / RAM — slower, larger)
- A warehouse across town (disk — very slow, large)
- A supplier in another country (network — very slow, external)

The chef can only *work* with ingredients on the cutting board. To get something from the pantry, they must stop working, walk over, and come back. The time they spend walking is wasted productive time.

Now add: the kitchen has one cutting board but many chefs (cores). When a chef needs something from the warehouse, they don't block the kitchen — a helper (OS thread scheduler) puts that chef on break and brings in another to keep the cutting boards busy. This is exactly what the OS does with context switching and I/O scheduling.

---

## Visual Explanation

### The CPU and Memory Hierarchy

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**How to read this diagram** — Each box is a kind of storage. Higher boxes are closer to the CPU: smaller, faster, more expensive per byte. The arrows `▼` show the path to the next, slower level; `◄──` shows data flowing toward the registers. Each box lists *how big* it typically is and *how long* one access takes.

**The `~` symbol** — "Approximately". `~0.3 ns` means "about 0.3 nanoseconds".

**Ranges like `32–64 KB`** — "Somewhere between 32 and 64 KB, depending on the specific chip".

**Units of time: s, ms, µs, ns** — A *second* (s) is split into ever-smaller units:
- **ms (millisecond)** = one thousandth of a second (0.001 s). A blink of an eye is about 100–400 ms.
- **µs (microsecond)** = one millionth of a second (0.000001 s); 1 ms = 1,000 µs. The `µ` is the Greek letter "mu".
- **ns (nanosecond)** = one billionth of a second (0.000000001 s); 1 µs = 1,000 ns. Light travels only about 30 cm (one foot) in 1 ns.
- *Example:* 100 ns (one RAM access) vs 10 ms (one hard-disk access): the disk is 100,000× slower.

**Units of size: B, KB, MB, GB, TB** — Counting bytes:
- **B** = byte (8 bits). **KB (kilobyte)** ≈ a thousand bytes. **MB (megabyte)** ≈ a million bytes. **GB (gigabyte)** ≈ a billion bytes. **TB (terabyte)** ≈ a trillion bytes.
- In memory chips these are usually powers of 2: 1 KB = 1,024 B, 1 MB = 1,024 KB, etc. (sometimes written KiB, MiB). The difference is small (~2–10%) and doesn't change the reasoning here.
- *Example:* a short email ≈ 5 KB; a phone photo ≈ 3 MB; a movie ≈ 4 GB; a big laptop disk ≈ 1 TB.

**`~16 × 8B`** — "About 16 registers, each 8 bytes (64 bits) wide". The `×` means "times" / "of size". So registers hold only ~128 bytes in total.

**CPU core** — One independent instruction-executing unit on the CPU chip. *(explained fully in "Intuition" above)* Registers, L1, and L2 are private to each core; L3 is outside the per-core box because it is shared among cores.

**Registers** — The CPU's tiny built-in slots, fastest of all (~0.3 ns). *(explained fully in "Learning Objectives" above)*

**L1 / L2 / L3 cache** — Increasingly large, increasingly slow caches between the core and RAM. *(explained fully in "Intuition" above)*

**Main memory / DRAM (Dynamic Random Access Memory)** — The technology used for a computer's RAM. Each bit is stored as a tiny electric charge in a capacitor that leaks and must be "refreshed" thousands of times per second (that's the "dynamic"). Holds gigabytes; ~50–100 ns per access.
- *Example:* a laptop with "16 GB of RAM" has 16 GB of DRAM.

**SSD (Solid-State Drive)** — Long-term storage made of flash memory chips (no moving parts). Keeps data with power off. Holds terabytes; an access takes tens of microseconds — around 1,000× slower than RAM but far faster than a spinning disk.

**NVMe (Non-Volatile Memory Express)** — A fast way of connecting an SSD directly to the CPU's high-speed connections, rather than through older, slower disk connectors. "Non-volatile" means it keeps data with power off. NVMe SSDs are the fast end of the "~10–100 µs" range.

**HDD (Hard Disk Drive) / disk** — Older long-term storage: spinning magnetic platters read by a moving arm, like a tiny record player. Because the arm must physically move and the platter rotate to the right spot, each random access takes milliseconds (~5–10 ms) — about 100,000× slower than RAM.
- *Analogy:* finding a song on a vinyl record by moving the needle, versus jumping instantly to a track on your phone.

</details>

```
┌──────────────────────────────────────────────────────────┐
│                    CPU CORE                              │
│                                                          │
│  ┌─────────────┐   ┌─────────────┐   ┌───────────────┐  │
│  │  Registers  │   │  L1 Cache   │   │   L2 Cache    │  │
│  │  ~16 × 8B   │◄──│  32–64 KB   │◄──│  256 KB–1 MB  │  │
│  │   ~0.3 ns   │   │   ~1–4 ns   │   │    ~4–15 ns   │  │
│  └─────────────┘   └─────────────┘   └───────────────┘  │
└────────────────────────────┬─────────────────────────────┘
                             │
                    ┌────────▼────────┐
                    │   L3 Cache      │
                    │   4–64 MB       │
                    │   ~15–50 ns     │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │   Main Memory   │
                    │   (DRAM)        │
                    │   GBs           │
                    │   ~50–100 ns    │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │   SSD / NVMe    │
                    │   TBs           │
                    │   ~10–100 µs    │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │   HDD / Disk    │
                    │   TBs           │
                    │   ~5–10 ms      │
                    └─────────────────┘
```

#### The Multi-Core View — Private vs Shared Caches

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**CPU core** — One independent instruction-executing unit on the CPU chip. A "4-core CPU" is four of these side by side, each able to run its own thread at the same moment. *(explained fully in "Intuition" above)*

**Chip / die** — The physical slab of silicon that contains the cores, the caches and their wiring. "On-chip" means "built into that same slab", which makes it fast to reach.

**Socket** — The physical slot on the motherboard (the main circuit board) that a CPU chip plugs into. "One socket" = one CPU chip. Laptops have one; large servers often have two or more.

**Private vs shared (cache)** — A *private* cache belongs to exactly one core; no other core can read it directly. A *shared* cache is used by all cores on the chip.
- *Analogy:* each chef has their own counter (private L1/L2), but all chefs use the same pantry (shared L3).

**L1i / L1d** — The L1 cache is usually split in two: **L1i** holds *instructions* (the program's steps) and **L1d** holds *data* (the values being worked on). "32K" / "48K" mean 32 and 48 kilobytes.

**L2 / L3 cache, RAM** — The bigger, slower levels below L1. *(explained fully in "Intuition" and the diagram glossary above)* The new point here: L2 is still private to each core, while L3 and RAM are shared.

**Parallelism (true parallelism)** — Several things happening at literally the same instant because there are several cores. Contrast with taking turns quickly on one core, which only *looks* simultaneous.
- *Example:* 4 cores can run 4 threads at once; a 5th thread must wait for a turn.

**Thread** — One independent sequence of instructions within a running program; the thing a core actually runs. *(explained fully in "Learning Objectives" above)*

**Context switching** — The operating system pausing one thread on a core and resuming another so they can share it. *(explained fully in "Learning Objectives" above)*

**Interconnect** — The internal wiring/network on the chip that carries data between the cores, the L3 cache and the memory controller.
- *Analogy:* the corridors connecting all the chefs' stations to the shared pantry.

**Stale copy** — An out-of-date duplicate. If Core 0 changes a value in its private cache, Core 1's private cache may still hold the old value — that copy is "stale".

**Cache coherence / cache-coherence protocol** — The set of rules the hardware follows so all cores agree on the current value of each piece of memory. When one core writes, the protocol makes the other cores throw away (*invalidate*) their stale copies, so their next read fetches the new value.
- *Why it matters:* this is automatic and correct, but not free — each invalidation forces another core to re-fetch data. That cost is the root of "false sharing" below.

**MESI** — The classic cache-coherence protocol. Its name lists the four states a cached block can be in: **M**odified (I changed it; others' copies are invalid), **E**xclusive (only I have it, unchanged), **S**hared (several cores have identical copies), **I**nvalid (my copy is stale — don't use it).

**Invalidate** — Mark a cached copy as no longer valid, so it must be re-fetched before use.

**False sharing** — Two cores slowing each other down by writing to *different* variables that happen to sit in the same 64-byte cache line, so the coherence protocol keeps invalidating each other's copy. *(explained in "1. The CPU" below)*

**Memory controller** — The circuit on the chip that actually talks to the RAM sticks: it turns "read address X" into the electrical signals RAM understands. All cores' memory requests go through it.

**Contended / contention** — When several users compete for one limited resource and must wait for each other. "Shared L3 is contended" means all cores compete for the same L3 space.

**Noisy neighbour** — A program that hogs a shared resource and slows down unrelated programs next to it.
- *Example:* one thread scans 10 GB of data; its data floods the shared L3 and pushes out the small, frequently used data of a thread on another core, making that thread suddenly slower.

**Server** — A computer whose job is to answer requests from other computers; data-centre servers are often big, multi-socket machines. *(explained fully in "Importance" above)*

**NUMA (Non-Uniform Memory Access)** — A design used in multi-socket machines where each socket has its own nearby RAM. Memory access time is "non-uniform": fast for the socket's own (*local*) RAM, slower for the other socket's (*remote*) RAM.
- *Analogy:* two kitchens in one building, each with its own pantry. Grabbing from your own pantry is quick; walking to the other kitchen's pantry takes longer.

**NUMA node** — One socket plus its local RAM, treated as a unit ("node 0", "node 1").

**Local vs remote access** — *Local:* a core reading RAM attached to its own socket. *Remote:* reading RAM attached to another socket, which means crossing the inter-socket link.

**Inter-socket link (UPI / xGMI)** — The high-speed connection between CPU sockets on the same motherboard. **UPI** (Ultra Path Interconnect) is Intel's name for it; **xGMI** (also called Infinity Fabric between sockets) is AMD's.

**`~1.5–3×` slower** — A remote memory access typically takes about one-and-a-half to three times as long as a local one (exact numbers depend on the machine).

**`Cores 0–15`** — Cores are numbered starting from 0. "Cores 0–15" means 16 cores numbered 0 through 15.

**`◄═══►`** — A two-way arrow: data travels in both directions over that link.

</details>

The diagram above zooms in on **one** core. A real CPU chip has several cores (typically 4–128) side by side. Each core has its own registers, L1, and L2. All cores on the chip share one L3 cache and reach main memory through a shared memory controller.

```
┌──────────────────────────── CPU CHIP (one socket) ───────────────────────────────┐
│                                                                                  │
│  ┌──── Core 0 ─────┐ ┌──── Core 1 ─────┐ ┌──── Core 2 ─────┐ ┌──── Core 3 ─────┐ │
│  │ Registers       │ │ Registers       │ │ Registers       │ │ Registers       │ │
│  │ L1i 32K L1d 48K │ │ L1i 32K L1d 48K │ │ L1i 32K L1d 48K │ │ L1i 32K L1d 48K │ │
│  │ L2  1–2 MB      │ │ L2  1–2 MB      │ │ L2  1–2 MB      │ │ L2  1–2 MB      │ │
│  │   (private)     │ │   (private)     │ │   (private)     │ │   (private)     │ │
│  └────────┬────────┘ └────────┬────────┘ └────────┬────────┘ └────────┬────────┘ │
│           │                   │                   │                   │          │
│  ═════════╪═══════════════════╪═══════════════════╪═══════════════════╪══════════│
│           │      On-chip      │  interconnect +   │  cache-coherence  │  (MESI)  │
│  ═════════╪═══════════════════╪═══════════════════╪═══════════════════╪══════════│
│           ▼                   ▼                   ▼                   ▼          │
│  ┌────────────────────────────────────────────────────────────────────────────┐  │
│  │                 L3 cache — SHARED by all cores (e.g. 32 MB)                │  │
│  └─────────────────────────────────────┬──────────────────────────────────────┘  │
│                                        │                                         │
│                              ┌─────────▼─────────┐                               │
│                              │ Memory controller │                               │
│                              └─────────┬─────────┘                               │
└────────────────────────────────────────┼─────────────────────────────────────────┘
                                         │
                               ┌─────────▼─────────┐
                               │ Main memory (RAM) │
                               │  shared, ~100 ns  │
                               └───────────────────┘
```

**What this picture explains:**
- **True parallelism:** 4 cores can run 4 threads at the *same instant*. More threads than cores means they must take turns (context switching).
- **Private caches go stale:** if Core 0 writes a value into its L1, Core 1's L1 may still hold the old copy. The coherence protocol (MESI) fixes this by invalidating the other copies — which is exactly the mechanism behind **false sharing** described below.
- **Shared L3 is contended:** a thread on one core that streams through huge amounts of data can push other cores' data out of L3 (the "noisy neighbour" effect).

**Multi-socket servers (NUMA).** Big servers have two or more CPU chips (sockets), each with its *own* RAM. A core can read the other socket's RAM, but it has to cross a socket-to-socket link, which is slower:

```
┌────────── Socket 0 ──────────┐                   ┌────────── Socket 1 ──────────┐
│  Cores 0–15 + shared L3      │◄═════════════════►│  Cores 16–31 + shared L3     │
│                              │ inter-socket link │                              │
└──────────────┬───────────────┘   (UPI / xGMI)    └──────────────┬───────────────┘
               │ local: ~100 ns                                   │ local: ~100 ns
       ┌───────▼───────┐                                  ┌───────▼───────┐
       │ RAM (node 0)  │                                  │ RAM (node 1)  │
       └───────────────┘                                  └───────────────┘

Core 3 reading RAM on node 1 → must cross the link → ~1.5–3× slower ("remote" access)
```

This is the **NUMA** effect covered in "12. CPU Scheduling": keep a thread and the memory it uses on the same socket.

### Latency Cost Table (The Numbers Every Engineer Must Know)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**How to read this table** — Each row is one kind of operation. "Approximate Time" is how long it takes once. "Relative to L1" says how many times longer it is than a ~0.3 ns CPU cycle (the first row is the 1× baseline, despite the column's name). The numbers are rough, typical values for modern hardware; exact values vary by machine.

**ns / µs / ms** — Nanosecond (billionth of a second), microsecond (millionth), millisecond (thousandth). *(explained fully in "The CPU and Memory Hierarchy" above)*

**`1×`, `333×`, `1,600,000×`** — "times as long as". `333×` means 333 times longer than one CPU cycle.
- *Analogy to make it human:* if one CPU cycle took 1 second, a RAM access would take ~5.5 minutes, an SSD read ~15 hours, a same-data-center network round-trip ~19 days, and a cross-region round-trip ~16 years.

**CPU cycle / clock** — A CPU is driven by a *clock*: an electronic signal that ticks at a steady rate. Each tick is one *cycle*, the basic beat in which the CPU advances its work. Simple operations take about one cycle.

**GHz (gigahertz)** — Billions of cycles per second. "Hertz" means "per second". A 3 GHz CPU ticks 3,000,000,000 times a second, so one cycle lasts 1 ÷ 3,000,000,000 s ≈ 0.33 ns.

**L1 / L2 / L3 cache hit** — A *hit* means the data was found in that cache level. L1 hit ≈ 1 ns, L2 ≈ 4 ns, L3 ≈ 15 ns. *(caches explained fully in "Learning Objectives" and "Intuition" above)*

**Branch** — A point in a program where the next instruction depends on a decision, like "if the balance is below zero, go to the warning step, otherwise continue".
- *Example:* `if (age >= 18) allow(); else deny();` is a branch.

**Branch prediction / branch mispredict** — To stay busy, the CPU *guesses* which way a branch will go and starts working on that path before the decision is known. If the guess was wrong (a *mispredict*), it must throw away that half-finished work and restart on the right path, wasting ~10–20 cycles (~3 ns here).
- *Analogy:* a waiter who starts pouring your "usual" coffee as you walk in; if you order tea instead, the coffee is poured away.

**Mutex (MUTual EXclusion lock) / lock / unlock** — A software "lock" that ensures only one thread at a time can be inside a particular piece of code or touch particular data. A thread *locks* (acquires) it before entering and *unlocks* (releases) it when leaving; others trying to enter must wait.
- *Analogy:* a single-occupancy bathroom with a lock on the door.

**Uncontended** — Nobody else wanted the lock at that moment, so taking it was quick (~17 ns). A *contended* lock (others waiting) can cost far more.

**Main memory (RAM) access** — Fetching data from DRAM because it wasn't in any cache: ~100 ns, i.e. ~300 cycles the CPU spends mostly waiting.

**Syscall overhead (round-trip)** — The fixed cost of asking the kernel for something and getting control back — just the crossing there and back, not counting the actual work: ~200–500 ns. *(system call explained fully in "Learning Objectives" above)* "Round-trip" means there and back again.

**Context switch (thread)** — Swapping which thread runs on a core: ~1–5 µs. *(introduced in "Why This Matters" above; explained fully in "4. Context Switching")*

**SSD random read (4 KB)** — Reading a 4 KB chunk from a random location on an SSD: ~16 µs. *Random* means the location is unrelated to the previous read, so nothing could be prepared in advance (the opposite of *sequential*, reading one location after another).

**4 KB** — About 4,000 bytes (exactly 4,096). This is the standard "page" size computers use to move data in from storage and to manage memory, so it is the natural unit for one disk read.

**Network round-trip** — The time for a message to travel from one computer to another and a reply to come back.

**DC (Data Center)** — A building full of thousands of servers, with power, cooling, and fast networking. "Same DC" means both computers are in the same building, so a round-trip is ~0.5 ms.

**HDD seek + read** — On a spinning hard disk, *seeking* is physically moving the read arm to the right track and waiting for the platter to spin to the right spot; then the data is *read*. ~5–10 ms.

**Region / cross-region** — Cloud providers group data centers into geographic *regions* (e.g. "US East", "Europe West"). *Cross-region* means between distant regions, e.g. Virginia to Ireland. Because light in fibre-optic cable has a speed limit and the distance is thousands of km, a round-trip takes ~100–150 ms no matter how good the software is.

**Database / database call** — A *database* is a program (often on its own server) specialised in storing and retrieving data reliably, e.g. PostgreSQL or MySQL. A *database call* is one request from your service to it, usually over the network.

**Request** — One message asking a service to do something, e.g. "show me order #123". A service handles many requests per second.

**Latency floor / irreducible** — The minimum time something can take; *irreducible* means no amount of cleverness can go below it. If each request needs a same-DC network round-trip, ~0.5 ms is the floor.

**Framework / in-process optimization** — A *framework* is a large reusable library that gives your program its structure (e.g. Spring for Java web services). *In-process optimization* means making your own program's code faster — which cannot shrink time spent waiting on the network or disk.

**"Physics of software"** — These costs come from physical facts (distance, the speed of light and electricity, moving disk parts), so they are like laws of nature for programmers.

</details>

| Operation | Approximate Time | Relative to L1 |
|-----------|-----------------|----------------|
| CPU cycle (3 GHz) | ~0.3 ns | 1× |
| L1 cache hit | ~1 ns | 3× |
| Branch mispredict | ~3 ns | 10× |
| L2 cache hit | ~4 ns | 13× |
| L3 cache hit | ~15 ns | 50× |
| Mutex lock/unlock (uncontended) | ~17 ns | 57× |
| Main memory (RAM) access | ~100 ns | 333× |
| Syscall overhead (round-trip) | ~200–500 ns | 1,000× |
| Context switch (thread) | ~1–5 µs | 5,000× |
| SSD random read (4 KB) | ~16 µs | 50,000× |
| Network round-trip (same DC) | ~0.5 ms | 1,600,000× |
| HDD seek + read | ~5–10 ms | 30,000,000× |
| Network round-trip (cross-region) | ~100–150 ms | 500,000,000× |

> **Principal Insight:** These numbers are the physics of software. They don't change because your framework is clever. A service that makes a database call per request has ~0.5 ms baked in as a minimum latency floor — irreducible by any amount of in-process optimization.

---

## Core Concepts

### 1. The CPU — Fetch, Decode, Execute, Retire

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block covers this section and its two sub-sections, "CPU Registers" and "The Cache Hierarchy".

*Part A — how the CPU runs a program*

**CPU / instruction / program** — The processor, its tiny commands, and a list of those commands that does a job. *(explained fully in "Learning Objectives" and "Importance" above)*

**Bit / byte / memory / address** — A 0-or-1, a group of 8 bits, the computer's big numbered workspace, and a box number in it. *(explained fully in "Learning Objectives" above)*

**Fetch** — Reading the next instruction out of memory into the CPU. Instructions are just numbers stored in memory, like data.

**Instruction cache** — A part of the L1 cache reserved for recently used *instructions* (as opposed to data), so the CPU usually fetches the next instruction quickly instead of from RAM.

**Decode** — Working out what a fetched instruction means: which operation, and which registers or memory addresses it involves.

**Load / store** — A *load* instruction copies a value from memory into a register; a *store* copies a value from a register back to memory. "Load/store units" are the parts of the CPU that do this.

**Branch** — A decision point where the next instruction depends on a condition. *(explained fully in "Latency Cost Table" above)*

**Execute** — Actually performing the operation.

**ALU (Arithmetic Logic Unit)** — The circuit in the CPU that does whole-number arithmetic (add, subtract) and logic (compare, AND/OR).

**FPU (Floating-Point Unit)** — The circuit that does arithmetic on *floating-point* numbers, i.e. numbers with a fractional part like 3.14159.

**Retire / commit** — The final stage: the result is officially written (*committed*) to its register or memory and the instruction counts as done.

**Program counter (PC)** — A special register holding the address of the next instruction to fetch. "Advancing the program counter" means pointing it at the following instruction (or at the branch target).
- *Analogy:* your finger on the current line of the recipe.

**Pipeline** — Overlapping the stages of different instructions, like an assembly line: while instruction 1 is executing, instruction 2 is being decoded and instruction 3 fetched.
- *Analogy:* a laundry with a washer and a dryer — while load 1 dries, load 2 washes.

**Clock cycle** — One tick of the CPU's clock. *(explained fully in "Latency Cost Table" above)*

**Superscalar** — A CPU that can start *several* instructions in the same clock cycle because it has several ALUs, load/store units, etc. "8-wide" means up to 8 instructions per cycle.

**Out-of-order execution** — The CPU may run later instructions before earlier ones if they don't depend on each other (e.g. while waiting for slow memory), then retire them in the original order so the program can't tell.
- *Analogy:* a cook who, while waiting for water to boil, chops vegetables from a later recipe step.

**GHz and "~24 billion instructions/second"** — 3 GHz = 3 billion cycles per second; × 8 instructions per cycle = 24 billion per second, in theory. *(GHz explained fully in "Latency Cost Table" above)*

**Bottleneck** — The slowest part of a process, which limits the speed of the whole.
- *Analogy:* the narrow neck of a bottle limits how fast water pours, however wide the bottle is.

**Memory latency vs raw compute** — *Memory latency* is the time spent waiting for data from memory; *raw compute* is the CPU's calculating speed. The text's point: CPUs usually sit waiting for data, not struggling to calculate.

*Part B — CPU Registers*

**Register** — A tiny storage slot inside the CPU. *(explained fully in "Learning Objectives" above)*

**CPU die** — The actual small square of silicon inside the CPU package on which the circuits are etched. "Physically on the die" means as close to the calculating circuits as possible.

**x86-64** — The most common family of CPU designs in laptops, desktops, and servers (made by Intel and AMD). Each CPU family has its own *instruction set* — its own vocabulary of instructions and registers. (Phones and Apple's newer Macs use a different family, ARM.)

**64-bit** — The CPU's registers and normal arithmetic work on 64-bit (8-byte) numbers, and memory addresses are 64-bit numbers.

**General-purpose registers (RAX, RBX, RCX, RDX, RSP, RBP, RSI, RDI, R8–R15)** — The 16 registers on x86-64 that ordinary instructions use for almost anything. The names are historical labels. A few have conventional jobs: **RSP** is the *stack pointer* (marks the top of the current thread's stack), **RBP** often marks the current function's area of the stack, and **RAX** often holds a function's result. "R8–R15" means R8, R9, … R15.

**SIMD (Single Instruction, Multiple Data)** — One instruction that does the same operation on many numbers at once, e.g. adding 8 pairs of numbers in one go.
- *Example:* brightening every pixel in a photo — the same "add 10" applied to many pixel values.

**XMM / YMM / ZMM registers** — Extra-wide registers (128, 256, and 512 bits) used by SIMD instructions to hold several numbers side by side.

**RIP** — The name of the program counter register on x86-64 ("instruction pointer").

**Flags register / condition codes (zero, carry, overflow)** — A register whose individual bits record facts about the last calculation: *zero* — the result was 0; *carry* — the addition overflowed out of the top bit (like carrying a 1 in long addition); *overflow* — a signed result was too big to fit. Branch instructions check these flags to decide where to go.

**Compiler** — A program that translates source code written by humans (e.g. C, Java, Go) into the CPU's instructions. Part of its job is deciding which values to keep in registers.

**Variable / hot variable** — A *variable* is a named storage spot in a program, like `total` or `count`, whose value can change. A *hot* variable is one used very frequently (in computing, "hot" means "used a lot").

**Function / function call** — A *function* is a named, reusable chunk of code (e.g. `calculateTax(price)`). *Calling* it means jumping to it, running it, and returning with a result.
- *Analogy:* a recipe that says "make the sauce (see page 12)" — you go to page 12, then come back.

**Stack** — The per-thread memory area where functions keep their short-lived data. *(introduced in "Learning Objectives" above; explained further in "Thread Stacks" and "10. Memory Allocation")*

**Caller-save vs callee-save convention** — Agreed rules for who preserves register values across a function call. The *caller* (the function making the call) must save some registers itself if it still needs them; the *callee* (the function being called) must restore others before returning. Either way, values get copied to the stack and back, which costs time.

**Call depth** — How many functions are "in progress" at once (A called B, which called C… = depth 3). Deep chains mean lots of saving and restoring.

*Part C — The Cache Hierarchy*

**DRAM / cache / L1–L3** — Main memory technology and the fast copies near the CPU. *(explained fully in "The CPU and Memory Hierarchy" above)*

**"~300 instructions in that time"** — 100 ns × 3 cycles per ns = 300 cycles, each of which could have executed at least one instruction.

**Accessed data** — Data that has been read or written.

**Locality** — The habit of programs to use data that is "close" to what they recently used — in time or in memory position.

**Temporal locality** — "Close in time": if you used something, you'll probably use it again soon. *Example:* a loop counter used on every repetition.

**Array** — A list of same-sized items stored side by side in memory, numbered 0, 1, 2… Item 5 sits right after item 4.
- *Example:* an array of 4 whole numbers `[7, 2, 9, 4]` occupies 4 consecutive slots.

**Iterating** — Going through items one by one, e.g. "for each item in the array, add it to the total".

**Spatial locality** — "Close in space": if you used address X, you'll probably soon use addresses near X. Iterating an array is the classic example.

**Cache line** — The fixed-size block (64 bytes on x86) in which data moves between RAM and cache. Ask for 1 byte and you get its whole 64-byte neighbourhood.
- *Analogy:* you can't buy one egg; you buy the carton of 12. Great if you need the other 11 soon.

**Pointer** — A value that holds the *address* of some other data in memory — "the thing you want is over there".
- *Analogy:* a note saying "the next clue is in the blue box in the attic".

**Linked list / pointer-chasing** — A *linked list* stores items scattered anywhere in memory, each holding a pointer to the next. *Pointer-chasing* is following these pointers one by one; because each item may be far from the last, each step can be a cache miss and the rest of each fetched 64-byte cache line is wasted.
- *Example:* summing a 1-million-item array uses each loaded cache line fully; summing a 1-million-item linked list may load a fresh line for every item.

**Cache miss** — The data wasn't in the cache, so it had to be fetched from slower memory. *(explained fully in "Why This Matters" above)*

**Compulsory miss** — A miss because this is the first time the data was ever used. Unavoidable.

**Working set** — The set of data a program actively uses over a short period. *Capacity miss:* the working set is bigger than the cache, so data keeps getting pushed out before it's reused.

**Eviction** — Removing an item from a cache to make room for another.

**Associativity / conflict miss** — To be fast to search, a cache only lets each memory address be stored in a few specific slots (*associativity* = how many slots are allowed). If several frequently used addresses compete for the same few slots, they evict each other even though other parts of the cache are empty — a *conflict miss*.
- *Analogy:* a car park where your ticket only allows parking in row C; row C is full while row F is empty.

**Thread / core** — A sequence of instructions being run, and one instruction-running unit on the chip. *(explained fully in "Learning Objectives" and "Intuition" above)*

**Modify / write** — Change a value in memory.

**Cache coherence / coherence protocol** — Each core has its own L1/L2 caches, so the same memory could have copies in several places. *Coherence* is the hardware guarantee that all cores see one consistent value; the *protocol* is the set of rules the cores follow to achieve it.

**MESI** — The classic coherence protocol, named after the four states a cache line can be in: **M**odified (I changed it; others have no copy), **E**xclusive (only I have it, unchanged), **S**hared (several cores have identical copies), **I**nvalid (my copy is out of date; don't use it).

**Invalidate** — Mark another core's copy as out of date, forcing it to re-fetch before using it. Before a core writes a line, all other copies are invalidated.

**True sharing vs false sharing** — *True sharing:* threads genuinely use the same variable, so moving the line between cores is necessary. *False sharing:* threads use *different* variables that happen to sit in the same 64-byte line, so the line bounces between cores for no logical reason.
- *Analogy:* two people writing on different pages of the same notebook, but there's only one notebook, so they must keep passing it back and forth.

**Ping-pong / cache thrashing** — The cache line bounces back and forth between cores (ping-pong). *Thrashing* means a system spending most of its effort moving things around instead of doing useful work.

**Counter (`counter_a`, `counter_b`)** — A variable used to count things, e.g. number of requests served. The diagram shows two counters sitting side by side in one cache line.

**Scalability** — How well performance grows when you add resources (more cores, more machines). False sharing "destroys scalability": adding more threads makes things slower, not faster.

**Padding** — Inserting unused bytes between variables so each lands in its own cache line.

**Java / annotation / `@Contended`** — *Java* is a widely used programming language, very common for server software. An *annotation* is a label starting with `@` attached to code that gives extra instructions to tools. `@Contended` asks the Java runtime to pad a field so it sits on its own cache line. (It is an internal Java feature that needs a special startup setting to take effect in normal programs.)

</details>

A CPU executes a program by repeating a cycle:

1. **Fetch** — read the next instruction from memory (via the instruction cache)
2. **Decode** — interpret what operation it is (add, load, branch, etc.)
3. **Execute** — carry out the operation using the ALU, FPU, or load/store units
4. **Retire** — commit the result to a register or memory, advance the program counter

Modern CPUs do all four stages on different instructions *simultaneously* (pipeline) and execute multiple instructions per clock cycle (superscalar, out-of-order execution). A 3 GHz CPU with an 8-wide superscalar pipeline can theoretically execute ~24 billion instructions/second. **In practice, the bottleneck is almost always memory latency, not raw compute.**

#### CPU Registers

Registers are the fastest memory in the computer. They live physically on the CPU die. A typical x86-64 CPU has:
- 16 general-purpose 64-bit registers (RAX, RBX, RCX, RDX, RSP, RBP, RSI, RDI, R8–R15)
- 16 XMM/YMM/ZMM registers for SIMD operations
- A program counter (RIP) pointing to the next instruction
- A flags register recording condition codes (zero, carry, overflow)

**Why this matters for system design:** Registers are free — they have zero memory access cost. The compiler tries to keep hot variables in registers. When a function call occurs, registers must be saved to the stack (caller-save vs callee-save convention), which is why excessive function call depth has a cost.

#### The Cache Hierarchy — Why It Exists

DRAM (main memory) operates at ~100 ns latency. A CPU running at 3 GHz can execute ~300 instructions in that time. Without caches, the CPU would spend almost all its time idle, waiting for memory.

Caches solve this by storing recently (and likely soon-to-be) accessed data closer to the CPU. They work because of two properties of almost all programs:

- **Temporal locality:** if you accessed address X, you will likely access it again soon
- **Spatial locality:** if you accessed address X, you will likely access addresses near X soon (e.g., iterating an array)

**Cache lines:** Memory is not transferred byte-by-byte between RAM and cache. It moves in blocks called **cache lines** (typically 64 bytes on x86). When you read one byte from memory, the entire 64-byte cache line containing it is loaded into the cache. This is great for arrays (spatial locality) and terrible for pointer-chasing linked lists (cache lines pulled in but mostly wasted).

**Cache miss types:**
- **Compulsory miss:** first access to data, never been in cache
- **Capacity miss:** working set larger than cache size
- **Conflict miss:** cache associativity limitations cause eviction despite space available

**False sharing:** If two threads on different CPU cores modify different variables that happen to live in the *same* 64-byte cache line, the hardware cache coherence protocol (MESI) causes them to invalidate each other's cache lines on every write. Result: the same cache ping-pong overhead as true sharing, with none of the logical sharing. This can destroy scalability.

```
Thread 1 (Core 0)           Thread 2 (Core 1)
modifies counter_a          modifies counter_b

[ counter_a | counter_b ]   ← same 64-byte cache line!

Core 0 writes → invalidates Core 1's copy
Core 1 must re-fetch the line before writing
Core 1 writes → invalidates Core 0's copy
...repeats thousands of times per second → cache thrashing
```

Fix: pad variables to separate cache lines, or use `@Contended` in Java.

---

### 2. Processes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Process / OS / kernel** — A running program with its own resources; the master managing program; its privileged core. *(explained fully in "Learning Objectives" above)*

**Resource ownership** — The OS hands out *resources* (memory, open files, network connections, CPU time) and records which process owns each, so it can clean them up when the process ends.

**Isolation** — Keeping processes walled off so one can't see or damage another.

**Physical memory vs virtual memory** — *Physical memory* is the actual RAM chips with their real addresses. *Virtual memory* is a pretend, private set of addresses the OS gives each process. Every time the process uses a virtual address, the hardware secretly translates it to a real physical one.
- *Analogy:* each hotel guest's key card says "Room 1", and the hotel's system quietly maps each guest's "Room 1" to a different real room.

**Virtual address space** — The full range of virtual addresses a process may use. "0 to 2⁶⁴" means from address zero up to 2 to the power 64 — about 18 quintillion (18 × 10¹⁸) byte addresses, far more than any real RAM. (In practice current x86-64 hardware uses 48 bits of that; see "Virtual Memory and the Page Table".)

**Exponents like 2⁶⁴** — "2 multiplied by itself 64 times". Each extra bit doubles how many values you can represent; 64 bits can represent 2⁶⁴ different numbers.

**64-bit** — The CPU works with 64-bit numbers and addresses. *(explained fully in "1. The CPU" above)*

**Page** — Memory is managed in fixed-size chunks called *pages*, typically 4 KB. The OS maps virtual pages to physical pages one page at a time.

**Page table** — The lookup table (kept by the OS, read by the hardware) recording which virtual page of a process corresponds to which physical page of RAM.
- *Example:* process A's virtual page 10 → physical page 5,321; process B's virtual page 10 → physical page 88. Same virtual address, different real memory.

**File** — A named chunk of stored data, like `photo.jpg` or `notes.txt`.

**Socket** — The program's end of a network connection: an object you can write bytes into to send them to another computer, and read bytes from to receive.
- *Analogy:* a telephone handset — speak into it, listen from it.

**Pipe** — A one-way channel that carries data from one process to another on the same machine.
- *Example:* in a terminal, `ls | sort` "pipes" the output of `ls` (list files) into `sort`.

**File descriptor table** — The per-process list of everything it has open (files, sockets, pipes), each identified by a small number. Explained in "7. File Descriptors".

**Signal / signal handler** — A *signal* is a short notification the OS sends to a process ("you're being asked to stop", "you did something illegal"). A *signal handler* is a function the program registers to run when a particular signal arrives.
- *Example:* pressing Ctrl+C in a terminal sends the signal SIGINT; by default the program stops.

**Thread / main thread** — A sequence of execution inside the process; the *main thread* is the first one, created automatically when the program starts. *(thread explained fully in "Learning Objectives" above)*

**Credentials (UID, GID, capabilities)** — Who the process is acting as, which decides what it is allowed to do. **UID** = User ID (a number for the user account). **GID** = Group ID (a number for a group of users). **Capabilities** = specific extra powers on Linux (e.g. "may use network port 80") that can be granted without full administrator rights.

**MMU (Memory Management Unit)** — Hardware in the CPU that translates virtual addresses to physical ones using the page table on every memory access — and refuses access to pages a process isn't allowed to touch.

**Bug** — A mistake in a program that makes it behave wrongly.

**Segfault (segmentation fault)** — The error when a program touches memory it isn't allowed to (e.g. an address not mapped for it). The MMU detects it, the OS is notified, and the offending process is killed — but only that process.

**Unix / Linux** — *Unix* is an influential operating-system family from the 1970s; *Linux* is a free Unix-like OS that runs the vast majority of the world's servers. macOS is also Unix-based.

**`fork()` / parent and child process** — The Unix system call that creates a new process by cloning the current one. The original is the *parent*; the clone is the *child*. The `()` after a name is how programmers write "this is a function you call".

**Copy-on-write (CoW)** — A laziness trick: after `fork()`, parent and child share the same physical pages, marked read-only. Only when one of them writes to a page does the kernel make a private copy of *that page*.
- *Analogy:* two students share one textbook; only when one wants to scribble on a page does the teacher photocopy that page for them.

**Overhead** — Extra time spent on bookkeeping. *(explained fully in "Mental Model" above)*

**~1 ms** — About one thousandth of a second. *(time units explained fully in "The CPU and Memory Hierarchy" above)* Slow compared with most operations here.

**IPC (Inter-Process Communication)** — Ways for separate processes to exchange data, since they can't see each other's memory: **pipes** (one-way channels), **sockets** (network-style connections, even on one machine), **shared memory** (a region of RAM deliberately mapped into both processes), and **message queues** (an OS-managed mailbox where processes drop and pick up messages).

</details>

A **process** is the OS's unit of resource ownership and isolation. When you run a program, the OS creates a process with:

- **Virtual address space** — a private view of memory, typically 0 to 2⁶⁴ (on 64-bit). The OS maps virtual pages to physical RAM pages using a page table. Two processes can have the same virtual address but different physical backing.
- **File descriptor table** — tracks open files, sockets, pipes
- **Signal handlers**
- **At least one thread** (the initial/main thread)
- **Credentials** (UID, GID, capabilities)

**Process isolation** means a bug in one process cannot corrupt another's memory — the MMU (Memory Management Unit) enforces this via page table boundaries. A segfault kills only the offending process.

**Process creation** (`fork()` on Unix) copies the parent's address space copy-on-write (CoW): the physical memory is shared until either process writes to it, at which point the kernel copies the page. This makes `fork()` faster than full copy but still involves kernel overhead.

**Cost:** Creating a process is expensive (~1 ms on Linux). IPC (inter-process communication) requires deliberate mechanisms: pipes, sockets, shared memory, message queues.

---

### 3. Threads

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block also covers the sub-section "Thread Stacks".

**Thread / process** — A sequence of execution, and the running program that contains it. *(explained fully in "Learning Objectives" above)*

**Unit of execution** — The thing the OS actually schedules onto a CPU core: a thread, not a process.

**Virtual address space** — The private range of memory addresses a process sees. *(explained fully in "2. Processes" above)* All threads in a process share it.

**Heap** — The shared, general-purpose memory area for longer-lived data. *(introduced in "Learning Objectives" above; explained further in "10. Memory Allocation")*

**Global variable** — A variable that is accessible from anywhere in the program (not just inside one function), and lives as long as the program.

**File descriptors** — Small numbers identifying a process's open files and sockets. *(introduced in "2. Processes" above; explained fully in "7. File Descriptors")*

**Code segment** — The part of a process's memory that holds the program's instructions.

**Stack** — Each thread's own neat pile of short-lived function data. *(introduced in "Learning Objectives" above)* Detailed below under "Thread Stacks".

**Virtual vs physically resident** — A thread may *reserve* 1–8 MB of virtual addresses for its stack, but RAM pages are only actually provided (made *resident*) when touched — typically just 8–64 KB.
- *Analogy:* booking an entire restaurant section but only ever sitting at one table; the restaurant only sets the tables you use.

**Registers** — The CPU's tiny internal slots. *(explained fully in "Learning Objectives" above)* Each thread has its own register values; when it's paused they are saved to memory.

**Context switch** — Swapping which thread runs on a core. *(explained fully in "4. Context Switching")*

**TLS (Thread-Local Storage)** — Variables where each thread gets its own separate copy, even though the code names them the same.
- *Example:* a per-thread "current user" variable in a web server so two threads handling different users don't mix them up.

**Kernel scheduling state** — The information the kernel keeps about each thread for scheduling decisions: is it running, ready, or waiting; its priority; how much CPU time it has had.

**`pthread_create` / `new Thread()` / goroutine** — Ways to create a thread in different languages. `pthread_create` is the C function on Unix (POSIX threads). `new Thread()` is Java. A *goroutine* is Go's lightweight thread-like unit (started with the `go` keyword), managed by Go's runtime rather than the kernel. **Go** is a programming language created at Google, popular for servers.

**Kernel call / stack allocation / scheduler registration** — The three costs of creating a thread: a system call into the kernel, reserving memory for the new stack, and telling the scheduler the thread exists.

*Thread Stacks*

**Local variable** — A variable that exists only inside one function call and disappears when the function returns.

**Return address / call chain** — When a function calls another, it records where to come back to: the *return address*. The stack of return addresses is the *call chain* (A called B called C).
- *Analogy:* a trail of breadcrumbs back through each room you entered.

**Saved register values** — Registers copied to the stack during calls so they can be restored. *(see "Caller-save vs callee-save" in "1. The CPU" above)*

**Allocated top-down** — On x86, a stack starts at a high address and grows toward lower addresses as functions are called.

**Nested calls / recursion** — Functions calling functions calling functions. A function that calls itself is *recursive*; a runaway recursion is the usual cause of a stack overflow.

**Stack overflow** — The stack ran out of its reserved space (too many nested calls). The program crashes. (The famous Q&A website is named after this error.)

**SIGSEGV** — The Linux signal for an illegal memory access (a segfault). *(segfault explained fully in "2. Processes" above)* Running past the end of the stack triggers it.

**8 MB × 1,000 threads = 8 GB** — Simple multiplication: each thread reserves 8 MB of *virtual* addresses, so 1,000 threads reserve 8 GB of addresses — mostly not real RAM.

**32-bit system** — An older CPU/OS design whose addresses are 32 bits, so a process can address at most 2³² bytes = 4 GB in total. Reserving 8 GB just for stacks is impossible there.

**JVM (Java Virtual Machine)** — The program that runs Java programs. Java code is compiled into an intermediate form (*bytecode*), and the JVM runs that on whatever real machine it's on, managing memory, threads, and garbage collection.

**Runtime** — The support software that runs alongside a program while it executes (the JVM for Java, the Go runtime for Go), providing services like memory management and scheduling.

**Virtual threads / Project Loom** — *Project Loom* was the effort that added *virtual threads* to Java (finalised in Java 21). A virtual thread is a very cheap thread managed by the JVM instead of the OS. Its stack starts tiny (~200 bytes) and grows as needed, so you can have millions.

**Carrier threads / pool** — The small group (*pool*) of real OS threads on which the JVM runs virtual threads, like a few buses (carriers) carrying many passengers.

**Parking / unparking** — When a virtual thread must wait (e.g. for network data), the JVM *parks* it — sets it aside and frees the carrier thread for other work. When the data arrives it is *unparked* and put back on some carrier.
- *Analogy:* a restaurant pager: you sit down (park) instead of blocking the counter, and the pager buzzes (unpark) when your food is ready.

**I/O completes** — The requested input/output (e.g. a network read) has finished. *(I/O explained fully in "Learning Objectives" above)*

</details>

A **thread** is a unit of execution *within* a process. All threads in a process share:
- Virtual address space (heap, global variables)
- File descriptors
- Code segment

Each thread has its own:
- **Stack** (default 1–8 MB virtual, ~8 KB–64 KB physically resident)
- **Registers** (saved to/from memory on context switch)
- **Thread-local storage (TLS)**
- Kernel scheduling state

**Creating a thread** (`pthread_create`, `new Thread()`, `goroutine`) is cheaper than creating a process, but not free: it requires a kernel call, stack allocation, and scheduler registration.

#### Thread Stacks

Each thread's stack stores:
- Local variables
- Function call return addresses (the call chain)
- Saved register values across function calls

Stack memory is allocated top-down from a fixed virtual address range. Overflow (too many nested calls) causes a **stack overflow** (SIGSEGV on Linux). Default stack size on Linux: 8 MB. With 1,000 threads: 8 GB of *virtual* address space reserved for stacks alone. On a 32-bit system this would be impossible.

**Java virtual threads (Project Loom):** Java's virtual threads use dynamic, growable stacks starting at ~200 bytes, allowing millions per JVM. The JVM runtime schedules them onto a small pool of carrier (OS) threads, parking and unparking as I/O completes.

---

### 4. Context Switching

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block also covers "Voluntary vs Involuntary Context Switches".

**Core / thread / scheduler** — One instruction-running unit; a sequence of execution; the OS part deciding who runs. *(explained fully in "Intuition" and "Learning Objectives" above)*

**Runnable** — A thread that is ready to run and just waiting for a free core (as opposed to *waiting/blocked* for I/O, or *running*).

**Time-slicing / quantum** — The scheduler gives each runnable thread a short slice of time (a *quantum*, ~1–10 ms on Linux) before switching to another, so all of them make progress.
- *Analogy:* kids taking turns on one swing, each getting a few pushes.

**CFS (Completely Fair Scheduler)** — The scheduler Linux used for many years (newer kernels replace it with a successor named EEVDF, built on similar ideas). Explained further in "12. CPU Scheduling".

**Preempt** — Forcibly stop a running thread (without its cooperation) so another can run.

**Context switch** — Saving everything about the running thread (its register values, where it was) and loading another thread's saved state so it continues where it left off. Costs ~1–5 µs.

**Interrupt / timer interrupt** — An *interrupt* is a hardware signal that makes the CPU drop what it's doing and run kernel code. A *timer interrupt* comes from a built-in clock chip at regular intervals, letting the kernel check whether a quantum has expired. Explained in "8. Interrupts".

**Syscall blocks** — A system call (request to the kernel) that has to wait, e.g. a read where data hasn't arrived yet. *(system call explained fully in "Learning Objectives" above)*

**Trap / kernel mode / user mode** — The CPU has two privilege modes. *User mode*: restricted, for ordinary programs. *Kernel mode*: unrestricted, for the kernel. A *trap* is the controlled jump from user mode into kernel mode (caused by an interrupt, an error, or a system call).

**PCB (Process Control Block) / kernel stack** — The kernel's record for each process/thread, where saved registers and other state live. The *kernel stack* is a small stack the kernel uses while working on behalf of that thread.

**TLB (Translation Lookaside Buffer)** — A small cache in the CPU holding recent virtual→physical address translations, so the CPU doesn't have to read the page table every time. *(page table explained fully in "2. Processes" above)* Switching to a different *process* means different translations, so the TLB must be (partly) flushed (emptied) — and refilled slowly afterwards.

**Pipeline flushing** — Throwing away the half-finished instructions in the CPU's assembly line. *(pipeline explained fully in "1. The CPU" above)*

**Cache warmth / cold cache** — A *warm* cache already holds the data the thread needs; a *cold* cache doesn't. After a switch, the new thread finds the caches full of the previous thread's data and suffers many misses at first.

**Block on I/O** — Pause until input/output finishes. *(explained fully in "Intuition" above)*

**Database** — A program specialised in storing and finding data. *(explained fully in "Latency Cost Table" above)*

**OS scheduling jitter** — Unpredictable extra delay caused by the scheduler: the data is ready, but the thread waiting for it isn't put back on a core for a while. *Jitter* means random variation in timing.

*Voluntary vs Involuntary*

**Voluntary context switch** — The thread gives up the core itself because it must wait: calling `read()` (read data — waits if none yet), `sleep()` (pause for a set time), or `mutex_lock()` (take a lock — waits if someone else holds it). *(mutex explained fully in "Latency Cost Table" above)* "Yields the CPU" = hands it over.

**Involuntary context switch** — The scheduler takes the core away because the thread's quantum ran out.

**CPU oversubscription** — More threads want to run than there are cores to run them, so they constantly push each other off.
- *Analogy:* 40 people sharing 8 computers in a library — everyone waits, and a lot of time goes into swapping seats.

</details>

The CPU can only run one thread per core at a time. The OS scheduler time-slices: it gives each runnable thread a **quantum** (typically 1–10 ms on Linux CFS), then preempts it and schedules another.

**What happens during a context switch:**

```
Thread A is running on Core 0
    ↓
Timer interrupt fires (or syscall blocks)
    ↓
CPU traps to kernel mode
    ↓
Kernel saves Thread A's registers to its PCB (kernel stack)
    ↓
Kernel scheduler runs, picks Thread B
    ↓
Kernel restores Thread B's registers from its PCB
    ↓
CPU returns to user mode, executes Thread B
```

**Cost:** ~1–5 µs on modern hardware. This includes:
- Saving/restoring ~30+ registers
- Flushing the TLB if switching between processes (expensive — hundreds of ns)
- Pipeline flushing
- Loss of cache warmth (cold cache lines for the newly scheduled thread)

**Why context switch cost matters:** If a thread blocks on I/O and gets context-switched, and the I/O completes 50 µs later, it may not be scheduled to run for another 1–10 ms (its next quantum). This is the source of **OS scheduling jitter** — even if your database responds in 100 µs, the thread waiting for it may not be woken up for milliseconds.

#### Voluntary vs Involuntary Context Switches

- **Voluntary (blocking):** thread calls `read()`, `sleep()`, `mutex_lock()` — explicitly yields the CPU
- **Involuntary (preemption):** scheduler forcibly removes a thread when its quantum expires

High involuntary context switches indicate CPU oversubscription (too many threads competing for too few cores).

---

### 5. System Calls

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**System call (syscall) / kernel / user space** — A program's request to the privileged kernel, which runs separately from ordinary programs in user space. *(explained fully in "Learning Objectives" above)*

**Privileged access to hardware** — Only the kernel may directly control devices: write to disk, send network packets, hand out physical memory. This protects programs (and users) from each other.

**Network packet** — Data sent over a network is chopped into small pieces called packets (typically up to ~1,500 bytes each), each with addressing information, like envelopes.

**Privilege rings (Ring 0, Ring 3)** — x86 CPUs have privilege levels numbered 0 to 3. The kernel runs in *Ring 0* (all powers); normal programs run in *Ring 3* (restricted). Rings 1 and 2 are mostly unused.
- *Analogy:* security clearance levels in a building.

**x86-64** — The common Intel/AMD CPU family. *(explained fully in "1. The CPU" above)*

**`read(fd, buf, count)`** — The system call for reading data. Its three *arguments* (inputs) are: `fd` — which open file/socket to read from (a file descriptor number, see "7. File Descriptors"); `buf` — the address of a *buffer*, a region of memory to put the data in; `count` — the maximum number of bytes wanted.

**Syscall number** — Every system call has an ID number. On Linux x86-64, `read` is number 0, `write` is 1, and so on. The program puts the number in a register so the kernel knows which service is wanted.

**RAX / RDI / RSI / RDX** — General-purpose registers. *(explained fully in "1. The CPU" above)* By convention RAX carries the syscall number (and later the result), and RDI, RSI, RDX carry the first three arguments.

**SYSCALL / SYSRET instructions** — Special CPU instructions: SYSCALL jumps from Ring 3 into the kernel's entry point in Ring 0; SYSRET returns to Ring 3.

**Kernel mode / user mode** — The CPU's privileged and restricted modes. *(explained fully in "4. Context Switching" above)*

**Address space** — The set of memory a piece of code can see. *(explained fully in "2. Processes" above)*

**CR3 register** — A control register on x86 that holds the location of the current page table. Changing CR3 switches which memory mapping is active.

**Dispatch / `sys_read()`** — The kernel looks up the syscall number and *dispatches* (forwards) the request to the right internal function — for `read`, a kernel function named `sys_read`.

**Return value** — The result a function hands back. For `read`, it's the number of bytes actually read (or a negative error code).

**Speculative execution** — The CPU guessing ahead and doing work before it knows it's needed (as with branch prediction). *(explained fully in "Latency Cost Table" above)*

**Spectre / Meltdown / mitigations** — Security flaws discovered in 2018: malicious code could use speculative execution to peek at memory it shouldn't, including kernel memory. *Mitigations* (defensive fixes) made system calls slower.

**KPTI (Kernel Page-Table Isolation)** — One such mitigation: user programs and the kernel get separate page tables, so every syscall switches page tables (via CR3) and may lose cached TLB translations. *(TLB explained fully in "4. Context Switching" above)*

**Hot loop / tight loop** — A *loop* repeats a piece of code many times. A *hot* or *tight* loop runs extremely often with very little work per repetition, so any cost inside it is multiplied enormously.

**Buffer / batching** — A *buffer* is a chunk of memory used to hold data in transit. *Batching* means doing one big operation instead of many small ones.
- *Example:* reading 64 KB in one `read()` instead of 64,000 one-byte `read()`s — 1 syscall instead of 64,000.
- *Analogy:* one trip to the shop with a full list, not one trip per item.

**`sendfile()` / zero-copy** — A system call that sends a file's contents straight to a network socket inside the kernel, so the data isn't copied out to the program and back in. *Zero-copy* means avoiding these extra memory copies.

**`io_uring`** — A modern Linux mechanism where a program puts many I/O requests into a shared queue (a "ring") and collects results from another, so many operations need few or no syscalls.

**`write`** — Syscall that writes data to a file or socket.

**`send` / `recv`** — Syscalls to send and receive data on a network socket ("recv" = receive).

**`mmap`** — "Memory map": makes a file, or a fresh chunk of memory, appear directly in the process's address space.

**`brk` / heap expansion / `malloc`** — `malloc` is the C library function programs call to get heap memory. When it runs out, it asks the kernel for more using `brk` (move the end of the heap further) or `mmap`. *(heap introduced in "Learning Objectives" above)*

**`futex`** — "Fast user-space mutex": a lock that is handled entirely in user space when uncontended, and only calls the kernel when a thread actually must wait. *(mutex, contention explained fully in "Latency Cost Table" above)*

**`epoll_wait` / fds** — Waits until any of many file descriptors (fds) is ready for reading or writing; the heart of non-blocking I/O. Explained in "9. I/O".

**`clone`** — The Linux syscall that creates a new thread or process.

**`execve`** — Replaces the current process's program with a new one (how a shell launches programs, usually right after a `fork`).

</details>

A **system call** (syscall) is the mechanism by which a user-space program requests a service from the OS kernel.

**Why the boundary exists:** The kernel has privileged access to hardware — it can write to disk, send network packets, allocate physical memory. User-space programs must ask the kernel to do these things. The CPU enforces this via **privilege rings** (Ring 0 = kernel, Ring 3 = user space).

**How a syscall works (x86-64):**

```
User program calls read(fd, buf, count)
    ↓
Loads syscall number into RAX (read = 0 on Linux x86-64)
Loads arguments into RDI, RSI, RDX
    ↓
Executes SYSCALL instruction
    ↓
CPU switches to Ring 0 (kernel mode)
CPU saves user-space registers to kernel stack
CPU switches to kernel's address space via CR3 register
    ↓
Kernel dispatches to sys_read()
sys_read() does the work (or blocks waiting for data)
    ↓
Kernel puts return value in RAX
    ↓
SYSRET instruction
CPU switches back to Ring 3 (user mode)
Restores user-space registers
    ↓
Continues execution
```

**Cost:** ~200–500 ns round-trip. This is because:
- CPU must flush speculative execution (Spectre/Meltdown mitigations made this worse — kernel page-table isolation adds TLB flushes)
- Register save/restore
- Address space switch (if full kernel page-table isolation is active)

**Implication:** Avoid hot loops with syscalls inside. `read()` in a tight loop on a socket is much more expensive than a batched `read()` with a large buffer. This is why `sendfile()` (zero-copy) and `io_uring` exist — they reduce the number of syscalls per I/O operation.

**Common syscalls engineers encounter:**
| Syscall | Purpose |
|---------|---------|
| `read` / `write` | File/socket I/O |
| `send` / `recv` | Socket I/O |
| `mmap` | Map file/memory into address space |
| `brk` / `mmap` | Heap expansion (via malloc) |
| `futex` | Fast user-space mutex (kernel only involved on contention) |
| `epoll_wait` | Wait for events on multiple fds (non-blocking I/O) |
| `clone` | Create thread or process |
| `execve` | Execute a new program |

---

### 6. Kernel vs User Space

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**How to read the diagram** — The top half is *user space* (ordinary programs); the bottom half is *kernel space*. The double line (`═══`) is the system-call boundary; the arrows (`▼`) show programs crossing it. Below everything sits the physical hardware.

**User space / kernel space / system call** — The restricted area for programs, the privileged area for the kernel, and the doorway between them. *(explained fully in "Learning Objectives" above)*

**App (application)** — A program that does something for a user or business, e.g. your web service.

**Library** — A collection of ready-made code that programs reuse instead of writing everything themselves.

**libc / glibc** — *libc* is the standard C library, which nearly every Linux program uses (directly or indirectly) for basics like opening files and allocating memory; it wraps raw system calls in friendlier functions. *glibc* (GNU C Library) is the most common version on Linux.

**JVM** — The Java Virtual Machine, which runs Java programs. *(explained fully in "3. Threads" above)* It lives in user space and uses system calls like any program.

**System Call Interface** — The defined set of system calls the kernel offers — the only official doorway.

**VFS (Virtual File System)** — The kernel layer that gives one uniform way to use files regardless of the actual storage format or device.

**TCP/IP stack** — The kernel code that implements the Internet's networking rules (*protocols*). *IP* (Internet Protocol) gets packets addressed and routed to the right computer; *TCP* (Transmission Control Protocol) builds a reliable, in-order stream of bytes on top of IP, re-sending lost packets. A "stack" here means layers built on top of each other.

**Memory manager / paging** — The kernel part that manages RAM: hands out pages, maintains page tables, and *pages* (moves memory pages between RAM and disk, or loads them on first use). *(pages explained fully in "2. Processes" above)*

**Device drivers** — Kernel code that knows how to talk to a specific piece of hardware (a particular network card, disk, or graphics chip).
- *Analogy:* a translator who speaks that device's language.

**NIC (Network Interface Card)** — The hardware that connects a computer to a network (Ethernet port or Wi-Fi chip).

**PCI (Peripheral Component Interconnect)** — The standard high-speed connection inside a computer that plugs devices (network cards, SSDs, graphics cards) into the system. Modern versions are called PCIe.

**Memory protection** — The hardware rule that code can only touch memory it is allowed to. Kernel code is trusted with everything, so a kernel bug can corrupt anything and crash the whole machine.

**Syscall cost / hot path** — Each crossing costs ~200–500 ns. *(explained fully in "Latency Cost Table" above)* A *hot path* is the code that runs for every request — where small costs add up.

**Zero-copy I/O / `sendfile()`** — Moving data without extra copies through the program. *(explained fully in "5. System Calls" above)*

**User-space bounce** — Data travelling from the kernel up into the program's memory and straight back down into the kernel — two copies for no reason.

**File buffer cache (page cache)** — The kernel keeps recently read file data in spare RAM so later reads don't need the disk.

**Socket buffer** — Kernel memory holding data waiting to be sent on, or just received from, a network connection.

**eBPF (extended Berkeley Packet Filter)** — A Linux feature that lets you load small, safety-checked programs into the kernel to run when certain events happen (a packet arrives, a syscall is made). Used for monitoring and fast networking without the cost of crossing into user space each time.

**Observability / probe** — *Observability* means being able to see what a running system is doing (measurements, logs, traces). A *probe* is a small hook that records information whenever some event occurs.

</details>

```
┌─────────────────────────────────────────────┐
│                USER SPACE                   │
│                                             │
│  ┌─────────────┐  ┌──────────┐  ┌────────┐  │
│  │ Your App    │  │ libc     │  │ JVM    │  │
│  │             │  │ (glibc)  │  │        │  │
│  └──────┬──────┘  └────┬─────┘  └───┬────┘  │
│         │              │             │       │
│  ═══════╪══════════════╪═════════════╪══════ │
│         │    System Call Interface   │       │
│  ═══════╪══════════════╪═════════════╪══════ │
│         ▼              ▼             ▼       │
│                                             │
│               KERNEL SPACE                  │
│                                             │
│  ┌──────────┐ ┌──────────┐ ┌─────────────┐  │
│  │ VFS      │ │ TCP/IP   │ │ Memory Mgr  │  │
│  │ (files)  │ │ Stack    │ │ (paging)    │  │
│  └──────────┘ └──────────┘ └─────────────┘  │
│  ┌──────────────────────────────────────┐    │
│  │            Device Drivers            │    │
│  └──────────────────────────────────────┘    │
└─────────────────────────────────────────────┘
│                  Hardware                   │
│  CPU  |  RAM  |  NIC  |  Disk  |  PCI      │
└─────────────────────────────────────────────┘
```

**User space:** Where your application runs. Limited privileges. Cannot directly access hardware. Must ask the kernel via syscalls.

**Kernel space:** Where the OS kernel runs. Full hardware access. Handles memory management, process scheduling, file systems, networking, device drivers. Code running in kernel space has no memory protection — a bug can crash the entire system.

**Why this matters for engineering:**
- **Syscall cost** — every time your code crosses the boundary, you pay ~200–500 ns. In hot paths, this adds up.
- **Zero-copy I/O** — `sendfile()` avoids the user-space bounce: data moves directly from the file buffer cache to the socket buffer without ever being copied to user space.
- **eBPF** — allows running restricted user-provided code *in kernel space* for observability and networking, eliminating the kernel/user space crossing for high-frequency probes.

---

### 7. File Descriptors

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Integer** — A whole number: 0, 1, 2, 3, -7… (no fractional part).

**File descriptor (fd)** — A small integer the OS gives a process to stand for something it has opened. The program then says "read from fd 3" instead of handing around the actual object.
- *Analogy:* a coat-check ticket number: you hand in "ticket 3", the attendant knows which coat.

**Resource** — Anything the OS manages for a program. *(explained fully in "2. Processes" above)*

**File / socket / pipe** — Stored data with a name; one end of a network connection; a one-way channel between processes. *(explained fully in "2. Processes" above)*

**Timer / event queue** — A *timer* fd fires after a set time. An *event queue* (like an epoll instance) is an fd that collects notifications about other fds.

**stdin / stdout / stderr** — Every process starts with three fds already open: **fd 0 stdin** (standard input — where it reads typed input), **fd 1 stdout** (standard output — normal printed output), **fd 2 stderr** (standard error — error messages). In a terminal, input comes from the keyboard and both outputs appear on the screen.

**Terminal** — A text window where you type commands and see text output (the Terminal app on macOS, a command prompt on Windows).

**Client / connection / server** — A *client* is a program that sends requests (e.g. your browser); a *server* answers them. *(server explained fully in "Importance" above)* A *connection* is an established two-way communication link between them; each one uses a socket fd on the server.

**epoll instance** — An object created by Linux's `epoll` facility to watch many fds at once; it is itself an fd. Explained in "9. I/O".

**Limit / soft limit / configurable** — The OS caps how many fds a process may have open. The *soft limit* is the default cap (often 1,024), which can be raised up to a *hard limit* set by the administrator. *Configurable* means you can change it in settings.

**"Too many open files"** — The error message a program gets when it tries to open more fds than its limit. A common cause is a *leak*: forgetting to close connections when done, so they pile up until the limit is hit.

**Crash** — A program stopping unexpectedly because of an error it can't handle.

**Unix / Linux** — The OS family and its most popular free member. *(explained fully in "2. Processes" above)*

**"Everything is a file"** — Unix's design idea: devices, network connections, pipes, and even system information are all presented as file-like things you read and write with the same calls. *Uniformity* = everything works the same way.

**Device** — A piece of hardware attached to the computer: disk, keyboard, network card.

**`/proc` filesystem** — A pretend folder on Linux whose "files" are generated live by the kernel to show information about the system and running processes.
- *Example:* reading the file `/proc/cpuinfo` prints details about your CPU.

**`/` paths** — On Unix, file locations are written as paths separated by `/`, starting from the top-level folder `/`. `/proc/interrupts` means the file `interrupts` inside the folder `proc`.

**epoll** — Linux's mechanism for waiting on many fds at once. *(explained fully in "9. I/O")*

</details>

A **file descriptor** (fd) is an integer that represents an open resource in the OS — a file, socket, pipe, timer, or event queue.

```
Process fd table:
fd 0 → stdin  (keyboard)
fd 1 → stdout (terminal)
fd 2 → stderr (terminal)
fd 3 → network socket (client connection)
fd 4 → open file on disk
fd 5 → epoll instance
...
```

**File descriptor limits:** Each process has a maximum number of open fds (default: 1,024 soft limit on Linux; up to 1 million+ configurable). A server that opens a connection per client and forgets to close it will hit this limit and crash with "Too many open files."

**Everything is a file:** Unix treats devices, sockets, pipes, and even the `/proc` filesystem as files accessible via read/write. This uniformity lets `epoll` wait on any file descriptor.

---

### 8. Interrupts

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interrupt** — A signal to the CPU that says "stop what you're doing and handle this now". The CPU pauses the current work, jumps into the kernel to run an *interrupt handler* (a small kernel function for that kind of event), then resumes.
- *Analogy:* a doorbell — you put down your book, answer the door, then pick up where you left off.

**Hardware interrupt** — An interrupt raised by a device: the network card, a disk, a timer chip.

**Network card (NIC) / packet** — The network hardware, and a small piece of network data. *(explained fully in "6. Kernel vs User Space" and "5. System Calls" above)*

**Queue** — A waiting line: items are added at the back and taken from the front, first come first served.

**Disk controller** — The chip that manages a disk and tells the CPU when a requested read or write is finished.

**Wakes the waiting thread** — Changes a blocked thread's state back to "runnable" so the scheduler will give it a core again. *(runnable explained fully in "4. Context Switching" above)*

**Timer / quantum / scheduler** — The clock interrupt, a thread's time slice, and the part of the OS choosing who runs. *(explained fully in "4. Context Switching" above)*

**Software interrupt / exception** — An interrupt caused by the running instruction itself rather than a device: either a mistake (dividing by zero, touching forbidden memory) or a deliberate request (a system call).

**Division by zero / SIGFPE** — Dividing an integer by 0 has no answer, so the CPU raises an exception; the kernel sends the process the signal *SIGFPE* ("floating-point exception" — a historical name; it also covers integer errors), which by default kills it. *(signals explained fully in "2. Processes" above)*

**Null pointer / dereference / SIGSEGV** — A *null pointer* is a pointer that deliberately points to nothing (address 0). *Dereferencing* a pointer means going to the address it holds to read or write. Dereferencing null touches an address that's never mapped, so the hardware faults and the kernel sends *SIGSEGV* (segmentation fault). *(pointer explained fully in "1. The CPU" above; segfault in "2. Processes")*

**INT 0x80 / hexadecimal** — `INT 0x80` was the old x86 instruction for "raise software interrupt number 0x80" to make a system call. `0x` marks a *hexadecimal* (base-16) number, which uses digits 0–9 and letters a–f; 0x80 = 8 × 16 = 128 in normal counting. Modern x86-64 uses the faster `SYSCALL` instruction instead. *(explained fully in "5. System Calls" above)*

**Kernel context** — Running inside the kernel, with kernel privileges, rather than as part of a normal program.

**Run queue** — The scheduler's list of runnable threads waiting for a core. Time spent here is added latency beyond the I/O itself.

**Latency** — How long something takes. *(explained fully in "Learning Objectives" above)*

</details>

An **interrupt** is a signal from hardware (or software) to the CPU: "stop what you're doing and handle this."

**Hardware interrupts:**
- Network card: "a packet arrived" → kernel receives and queues it
- Disk controller: "the read you requested is complete" → kernel wakes the waiting thread
- Timer: "your quantum expired" → scheduler runs

**Software interrupts (exceptions):**
- Division by zero → CPU raises exception, kernel sends SIGFPE
- Segmentation fault (null pointer dereference) → kernel sends SIGSEGV
- System call → CPU raises software interrupt (INT 0x80 on older x86, SYSCALL on x86-64)

**Why interrupts matter:** Every piece of I/O your program does results in at least one interrupt when it completes. The interrupt handler runs in kernel context, wakes the waiting thread, and queues it for scheduling. Until scheduled, the thread sits in the run queue — adding latency beyond the physical I/O time.

---

### 9. I/O — Blocking vs Non-Blocking

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block also covers "Blocking I/O", "Non-Blocking I/O + Event Loops", and "I/O Models Comparison".

**I/O / blocking vs non-blocking** — Moving data in and out of the computer; waiting for it vs not waiting. *(explained fully in "Learning Objectives" above)*

**Systems programming** — Writing software that sits close to the OS and hardware: servers, databases, network tools, operating systems themselves.

*Blocking I/O diagram*

**`read(socket_fd, buf, 4096)`** — Read up to 4,096 bytes (4 KB) from the socket identified by `socket_fd` into the memory buffer `buf`. *(`read`, fd, buffer explained fully in "5. System Calls" above)*

**WAITING / RUNNABLE states** — A thread's status as the scheduler sees it: *WAITING* — blocked, not eligible to run until something happens; *RUNNABLE* — ready, waiting in line for a core. *(explained fully in "4. Context Switching" above)*

**Kernel interrupt: data arrived** — The network card raised an interrupt when the packet came in. *(explained fully in "8. Interrupts" above)*

**Linear code** — Code that reads top to bottom in the order things happen ("read request, query database, send reply"), easy to follow.

**Concurrent / concurrency** — Several tasks in progress during the same period (not necessarily executing at the exact same instant). *Concurrency* is how many such tasks are in progress at once.
- *Example:* a server with 500 users mid-request has a concurrency of 500.

**Goroutine** — Go's cheap thread-like unit. *(explained fully in "3. Threads" above)*

**Thread pool** — A fixed set of pre-created threads that take tasks from a shared queue, instead of making a new thread per task. Limits concurrency to the number of threads (and to how much memory their stacks use).
- *Analogy:* a call centre with 20 operators; callers wait on hold if all 20 are busy.

*Non-blocking I/O + event loops*

**select / poll / epoll** — Three generations of Unix system calls that let one thread wait on many fds at once and learn which are ready. `select` and `poll` are older and slow down with many fds; `epoll` (Linux) handles hundreds of thousands efficiently.

**`epoll_wait(epoll_fd, events, max_events, timeout)`** — "Sleep until at least one watched fd is ready, then tell me which." Arguments: `epoll_fd` — which epoll instance; `events` — a buffer to fill with the ready fds; `max_events` — the most to report at once; `timeout` — the longest time to wait before returning even if nothing is ready.

**Readability / writability** — An fd is *readable* when data is waiting to be read without blocking, and *writable* when there's room to send data without blocking.

**N** — A stand-in for "some number". "Watches N file descriptors" = watches however many you registered.

**Event loop / reactor pattern** — A single thread running forever: wait for events (epoll_wait) → handle each ready connection quickly → repeat. The *reactor pattern* is the formal name: the loop "reacts" to events by calling the right handler.
- *Analogy:* one waiter serving 30 tables, going only to tables that raised their hand, never standing still at one table waiting for someone to decide.

**Callback** — A function you hand to a system to be called later when something happens ("when data arrives, run this").

**Fatal flaw** — A weakness that ruins the approach. Here: if the event-loop thread blocks, *every* connection it serves is frozen.

**DB query** — A request to a database. *(database explained fully in "Latency Cost Table" above)*

**Node.js** — A popular runtime that runs JavaScript (the language of web pages) on servers. It uses a single-threaded event loop.

**Netty** — A widely used Java library for building fast network servers using event loops.

**Kotlin coroutines** — *Kotlin* is a programming language that runs on the JVM (and is used heavily for Android apps). *Coroutines* are functions that can pause and resume later; Kotlin uses them so code can be written in simple blocking style while actually waiting without holding an OS thread.

**Java virtual threads** — Cheap JVM-managed threads. *(explained fully in "3. Threads" above)*

**Blocking-style code with non-blocking scheduling underneath** — You write simple top-to-bottom code; when it would block, the runtime parks just that lightweight task and keeps the real OS thread busy with others.

*I/O Models Comparison table*

**Thread-per-request** — Each incoming request gets its own OS thread for its whole lifetime.

**Web server** — A server program that answers web (HTTP) requests, e.g. returning pages or data.

**JDBC (Java DataBase Connectivity)** — Java's standard way to talk to databases; its classic form is blocking, which suits thread-per-request.

**NIO (New I/O)** — Java's non-blocking I/O library, the basis for event-loop servers in Java such as Netty.

**Redis** — A very fast in-memory database (stores data in RAM), often used as a cache. It processes commands on a single main thread with an event loop.

**Java 21+** — Version 21 of Java or later, the versions with virtual threads. "+" means "and newer".

**async/await** — A programming-language feature (in JavaScript, Python, C#, Rust, and others) for writing non-blocking code that reads like blocking code: `await` marks a point where the task may pause until a result is ready.

**Parks only this coroutine** — Only the one waiting task is set aside; the thread under it moves on. *(parking explained fully in "3. Threads" above)*

</details>

This is one of the most consequential distinctions in systems programming.

#### Blocking I/O

```
Thread calls read(socket_fd, buf, 4096)
    ↓
Kernel: no data available yet
    ↓
Thread is moved to WAITING state
    ↓
CPU runs another thread
    ↓
... (time passes, network packet arrives) ...
    ↓
Kernel interrupt: data arrived
    ↓
Kernel copies data to buf
    ↓
Thread moved back to RUNNABLE
    ↓
Scheduler eventually gives thread the CPU
    ↓
read() returns with data
```

**Characteristics:**
- Simple to program — linear code
- Each blocking call requires one thread (or goroutine) per concurrent operation
- Thread pools limit concurrency to thread count × available memory for stacks

#### Non-Blocking I/O + Event Loops (select/poll/epoll)

```
Thread calls epoll_wait(epoll_fd, events, max_events, timeout)
    ↓
Kernel: watches N file descriptors for readability/writability
    ↓
Thread sleeps until any fd is ready
    ↓
epoll_wait returns list of ready fds
    ↓
Thread processes each ready fd (reads data, writes response)
    ↓
Calls epoll_wait again
```

**Characteristics:**
- One thread handles many connections (the event loop / reactor pattern)
- No per-connection thread overhead
- **Fatal flaw:** any blocking call *inside* the event loop blocks all connections it manages

```
Event loop thread:
  fd 3 is readable → read() returns immediately (data in kernel buffer)
  fd 4 is readable → read() starts a DB query... BLOCKS for 50ms
  ← all other 999 connections are frozen for 50ms
```

This is why Node.js and Netty forbid blocking in the event loop, and why Kotlin coroutines, Java virtual threads, and Go goroutines are valuable: they give you blocking-style code with non-blocking I/O scheduling underneath.

#### I/O Models Comparison

| Model | Concurrency Unit | Blocking Call Behaviour | Use Case |
|-------|-----------------|------------------------|----------|
| Thread-per-request | OS thread (1–8 MB stack) | Blocks the thread only | Traditional web servers, JDBC |
| Event loop (NIO) | Single thread + callbacks | Freezes all connections | Node.js, Netty, Redis |
| Coroutines/Virtual Threads | User-space unit (~KB stack) | Parks only this coroutine | Go, Kotlin, Java 21+, async/await |

---

### 10. Memory Allocation

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block also covers "Stack Allocation" and "Heap Allocation".

**Memory allocation / deallocation** — Reserving memory for use, and giving it back (*freeing* it) so it can be reused. *(explained fully in "Learning Objectives" above)*

*Stack allocation*

**Local variable** — A variable that exists only during one function call. *(explained fully in "3. Threads" above)*

**Stack / stack pointer (RSP)** — The stack is the per-thread pile of function data; the *stack pointer* is a register (RSP on x86-64) holding the address of its current top. *(explained fully in "1. The CPU" and "3. Threads" above)*

**Decrement** — Subtract a number from a value. Because the x86 stack grows downward, making room for 32 bytes of locals is just "RSP = RSP − 32": a single, nearly free instruction. Returning from the function adds it back.
- *Analogy:* moving a bookmark — no actual cleaning needed.

**Thread-local / fixed-size** — Each thread has its own stack, and its maximum size is set when the thread is created. *(TLS explained fully in "3. Threads" above)*

**Lifetime** — How long a piece of data needs to exist. Stack data dies when its function returns, so data that must outlive the function can't live on the stack.

*Heap allocation*

**Dynamic memory** — Memory requested while the program runs, in amounts that may not be known in advance (e.g. enough to hold a file the user just chose).

**C / C++** — *C* is an older, very influential low-level language (Linux is written in it) where programmers manage memory by hand. *C++* extends C with more features; it's used for games, browsers, databases.

**`malloc` / `free`** — C's functions to get a block of heap memory ("memory allocate") and to give it back. *(`malloc` introduced in "5. System Calls" above)*

**`new` in Java / object** — An *object* is a bundle of related data (and behaviour) treated as one thing, e.g. an `Order` with an id, items, and a total. In Java, `new Order()` creates one on the heap.

**Object literal (Python)** — Writing a data structure directly in code, e.g. `{"name": "Ada", "age": 36}` in Python, which creates a new object on the heap. *Python* is a popular, beginner-friendly programming language.

**Heap / allocator** — The heap is the general memory area; the *allocator* is the code (e.g. inside `malloc`) that tracks which parts are used and free and hands out blocks.

**Free list** — The allocator's list of currently unused blocks it can hand out.

**Pointer** — A value holding a memory address. *(explained fully in "1. The CPU" above)* `malloc` returns a pointer to the block it reserved.

**Big-O notation: O(1), O(log n)** — A way to describe how the work grows as the amount of data (*n*) grows. *O(1)* ("constant time"): same effort no matter how big n is. *O(log n)* ("logarithmic"): effort grows very slowly — doubling n adds only one extra step.
- *Example:* grabbing the top plate from a pile is O(1); finding a word in a dictionary by repeatedly opening it in the middle is O(log n) — about 17 steps for 100,000 words.

**`brk()` / `mmap()`** — System calls for getting more memory from the kernel. *(explained fully in "5. System Calls" above)* Because they're syscalls, they're expensive.

**Lock / multi-threaded** — A *multi-threaded* program has several threads; if they all use one allocator, it must take a *lock* (mutex) so they don't hand out the same block twice. *(mutex explained fully in "Latency Cost Table" above)*

**Pointer-chasing / cache-unfriendly** — Following pointers to scattered memory locations, causing many cache misses. *(explained fully in "1. The CPU" above)*

**Fragmentation** — Free memory gets broken into many small scattered gaps between used blocks, so a large request may fail or need fresh memory even though plenty is free in total.
- *Analogy:* a car park with lots of single empty spaces scattered around, but nowhere for a bus.

**jemalloc / tcmalloc** — Two popular high-performance allocators (jemalloc originated at FreeBSD and was developed further at Facebook; tcmalloc — "thread-caching malloc" — at Google) that replace the default `malloc`.

**Size-class bins / thread-local caches** — The allocator rounds requests up to a few standard sizes (*size classes*, e.g. 16, 32, 64… bytes) and keeps a separate stock (*bin*) of blocks for each. Each thread keeps its own small stash of ready blocks, so most allocations need no lock at all (*lock-free*).
- *Analogy:* a hardware shop that pre-cuts wood to standard lengths, and each carpenter keeps a few pieces at their bench.

**Java / Go** — Programming languages. *(explained fully in "1. The CPU" and "3. Threads" above)* Their runtimes use similar per-thread tricks, which is why allocation in them is usually fast.

</details>

#### Stack Allocation

Local variables are allocated on the **stack** — just a decrement of the stack pointer register (RSP). Deallocation is free — when a function returns, the stack pointer moves back. Stack allocation is essentially free.

**Stack memory is:**
- Thread-local (each thread has its own stack)
- Fixed-size (default 8 MB on Linux, 512 KB on some systems)
- Automatically freed when the function returns
- Limited to data whose lifetime doesn't outlive the function

#### Heap Allocation

Dynamic memory (`malloc` in C, `new` in Java, object literals in Python) is allocated on the **heap** — a region of memory managed by the allocator.

```
Your code calls:
  malloc(size)  → asks the allocator for 'size' bytes
    ↓
Allocator manages a free list of blocks
    ↓
If sufficient free memory: returns a pointer, O(1)–O(log n)
    ↓
If heap is exhausted: calls brk() or mmap() to expand from OS
    ↓ (syscall! expensive)
```

**Heap allocation is not free:**
- Malloc must maintain free lists, potentially acquiring locks in multi-threaded programs
- Pointer-chasing through heap objects is cache-unfriendly (random memory access)
- Heap fragmentation grows over time

**jemalloc / tcmalloc:** Modern allocators use thread-local caches of size-class bins to make common-case allocation lock-free. This is what makes Java/Go/C++ allocation fast in practice.

---

### 11. Garbage Collection

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Managed memory / garbage collector (GC)** — In *managed* languages, the runtime frees heap memory for you using a *garbage collector*. *(GC explained fully in "Learning Objectives" above)*

**C#** — A programming language from Microsoft, similar to Java, that runs on the .NET runtime with a garbage collector.

**Unreachable object** — An object the program no longer has any way to get to (no variable or other live object points to it). It can never be used again, so it's garbage.
- *Example:* you create a big list, use it, then set the only variable pointing to it to something else — the old list is unreachable.

**Use-after-free / double-free / memory leak** — The classic manual-memory bugs: *use-after-free* — using memory after giving it back (it may now hold someone else's data); *double-free* — giving the same block back twice (corrupts the allocator); *memory leak* — never giving memory back, so usage grows until the program runs out.

**CPU overhead** — CPU time spent on GC work instead of on your program's actual job. *(overhead explained fully in "Mental Model" above)*

**Pause time / stop-the-world (STW)** — Moments when the GC must freeze *all* the program's threads to work safely. During a pause the program does nothing for anyone.
- *Analogy:* a shop closing its doors for a few minutes to do a stock count.

**Memory headroom** — Extra free heap space beyond what the program's live data needs. GC works efficiently only with spare room; with too little it must run constantly.

**Object graph / roots / global references** — Objects point to other objects, forming a web (a *graph*). *Roots* are the starting points the GC knows are definitely in use: variables on thread stacks and global variables (*global references*).

**Mark** — Starting at the roots, follow every pointer and mark every object you can reach as alive.

**Sweep / compact / survivors** — *Sweep:* free every object that wasn't marked. *Compact:* slide the surviving (*survivor*) objects together to remove gaps (reduce fragmentation). *(fragmentation explained fully in "10. Memory Allocation" above)*

**G1, ZGC, Shenandoah, CMS, parallel collectors** — Different garbage collectors available in Java. **G1** ("Garbage-First") is the default in modern Java, balancing throughput and pauses. **ZGC** and **Shenandoah** are designed for very short pauses (well under a millisecond in recent versions) by doing almost all work while the program keeps running (*concurrently*). **CMS** (Concurrent Mark Sweep) is an older, now-removed collector; **Parallel** collectors use many threads but stop the world for each collection.

**`< 1 ms`, `< 200 ms`** — "Less than 1 millisecond", "less than 200 milliseconds". The `<` sign means "less than"; `>` means "greater than".

**Configurable** — Can be changed through settings. *(explained fully in "7. File Descriptors" above)*

**Tail latency** — The latency of the slowest small fraction of requests. *(explained fully in "Why This Matters" above)*

**Percentiles: p50, p99, p999** — Sort all request times from fastest to slowest. *p99* is the time that 99% of requests are faster than (only 1 in 100 is slower). *p999* (99.9th percentile): only 1 in 1,000 is slower. *p50* (the median): half are faster, half slower.
- *Example:* 1,000 requests; 999 take 5 ms, 1 takes 50 ms (it hit a GC pause). Then p50 = 5 ms, p99 = 5 ms, p999 ≈ 50 ms.

**Mean** — The ordinary average: add up all values and divide by how many. In the example above the mean is ≈ 5.05 ms — the 50 ms pause almost disappears, which is why the text says the mean "hides" it.

**Tuning knobs** — Settings you can adjust to change behaviour, like dials.

**`-Xms`, `-Xmx`** — Options passed to the `java` command: `-Xms` sets the heap's starting size, `-Xmx` its maximum. E.g. `-Xmx4g` = maximum 4 GB.

**`-XX:+UseZGC`, `-XX:+UseG1GC`** — Options choosing which garbage collector to use. `-XX:` marks advanced JVM options; `+` turns an option on.

**GC cycle / full GC** — One complete run of the collector. A *full GC* collects the entire heap at once (usually the slowest kind).

**New gen / generations / short-lived objects** — Most objects die young (e.g. temporary data for one request). *Generational* GCs split the heap into a *young (new) generation*, collected often and cheaply, and an *old generation* for objects that survive. More new-gen space lets more short-lived objects die there without ever reaching the old generation.

**JVM / service node** — The Java runtime; and one machine/instance running a copy of a service. *(JVM explained fully in "3. Threads" above)*

**Timeout** — The maximum time a caller will wait for an answer before giving up and treating the request as failed.

**Retry** — Trying a failed request again.

**Load** — The amount of work (requests) a system is being asked to do.

**Feedback loop** — A situation where an effect feeds back into its own cause, amplifying it: GC pause → callers time out → retries → more load → more garbage → more GC.
- *Analogy:* a microphone near its speaker, producing a screech that gets louder and louder.

**Off-heap memory / ByteBuffer** — Memory outside the GC-managed heap, which the GC therefore never scans or pauses for. Java's `ByteBuffer` (in its "direct" form) is a standard way to use it.

**Chronicle Map / RocksDB** — *Chronicle Map* is a Java library offering a fast key–value store kept off-heap. *RocksDB* is an embedded database (from Facebook, written in C++) that stores data on disk and in its own native memory; Java programs use it to keep large data out of the GC heap.

**Data structure** — A particular way of organising data in memory (array, list, map, tree…) to make certain operations efficient. "GC-friendly" ones create few objects for the GC to track.

**Rust** — A modern programming language with no garbage collector: the compiler works out exactly when memory can be freed, so there are no GC pauses yet still strong memory safety.

</details>

Languages with managed memory (Java, Go, Python, C#) use a **garbage collector** to automatically find and free unreachable objects on the heap.

**Why GC exists:** Manual memory management is error-prone (use-after-free, double-free, memory leaks). GC eliminates these classes of bugs at the cost of:
- CPU overhead (scanning/collecting)
- Pause time (stop-the-world events)
- Memory overhead (headroom needed for GC to operate efficiently)

**GC phases:**

1. **Mark:** trace object graph from roots (stack variables, global references), mark all reachable objects
2. **Sweep (or compact):** free unmarked objects; optionally compact survivors to reduce fragmentation

**Stop-the-world (STW) pauses:** During certain GC phases, all application threads must pause. Even modern collectors (G1, ZGC, Shenandoah) have some STW pauses:
- ZGC/Shenandoah target < 1 ms STW
- G1 targets < 200 ms (configurable)
- Old CMS/parallel collectors: 100s of ms in worst case

**GC pauses cause tail latency spikes.** This is why p99/p999 latency is reported separately from mean — a GC pause of 50 ms shows as a p999 spike that the mean hides.

**GC tuning knobs (Java as example):**
- Heap size (`-Xms`, `-Xmx`) — larger heap → fewer GC cycles, longer pauses if compaction needed
- GC algorithm (`-XX:+UseZGC`, `-XX:+UseG1GC`)
- New gen ratio — more new gen space → fewer full GCs for short-lived objects
- GC thread count

**For distributed systems:** GC pauses cause JVM-based service nodes to become temporarily unresponsive, triggering timeouts in callers, triggering retries, increasing load, potentially worsening GC — a feedback loop. This is one reason latency-sensitive systems use:
- Off-heap memory (ByteBuffers, Chronicle Map, RocksDB in Java)
- GC-free (or GC-friendly) data structures
- Go or Rust (explicit, simpler, or no GC)

---

### 12. CPU Scheduling

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Scheduler / thread / core** — The OS part that picks which thread runs on which core. *(explained fully in "Intuition" above)*

**Linux CFS (Completely Fair Scheduler)** — Linux's long-standing scheduler. *(introduced in "4. Context Switching" above)* It aims to share CPU time fairly.

**vruntime (virtual runtime)** — A per-thread score: roughly the CPU time the thread has already received, adjusted for its priority. The thread with the lowest score (the one that has had the least) runs next.
- *Analogy:* at a buffet, whoever has eaten least goes next.

**Priority / nice value** — *Priority* is how important a thread is to the scheduler. On Linux it's set by the *nice value*, from −20 (highest priority) to +19 (lowest) — a "nicer" process gives way to others.

**Runnable / run queue** — Ready to run, and the waiting line of ready threads. *(explained fully in "4. Context Switching" and "8. Interrupts" above)*

**Scheduling latency / wakeup latency** — The delay between a thread becoming runnable (e.g. its data arrived) and it actually running.

**Scheduling period** — The time window in which CFS tries to give every runnable thread at least one turn; it lengthens when there are more threads.

**Socket (CPU socket) / multi-socket server** — Careful: a different meaning of "socket" from a network socket. A *CPU socket* is the physical slot on a motherboard that holds a CPU chip. A *multi-socket* server has 2 or more CPU chips, each with its own cores.

**NUMA (Non-Uniform Memory Access)** — In a multi-socket server, each CPU chip has its own directly attached RAM (*memory banks*). A core reading its own chip's RAM is fast; reading RAM attached to the other chip goes over a link between them and is slower ("non-uniform"). A *NUMA node* = one chip plus its local memory.
- *Analogy:* two kitchens in one restaurant, each with its own pantry; borrowing from the other kitchen's pantry takes longer.

**Throughput** — Work done per unit of time. *(explained fully in "Why This Matters" above)*

**CPU affinity / pinning** — Telling the OS that a thread may only run on certain cores (*pinning* it there), so it keeps its caches warm and isn't moved around.

**`taskset` / `pthread_setaffinity_np`** — `taskset` is a Linux command to run or modify a program with a given core affinity (e.g. `taskset -c 2 myprogram` runs it only on core 2). `pthread_setaffinity_np` is the C function for setting affinity of one thread from inside a program ("np" = non-portable, i.e. Linux-specific).

**Trading platform / game server** — Systems where a few microseconds matter: stock-trading software competing on speed, and servers keeping multiplayer games in sync.

**Jitter / cache eviction** — Random variation in timing; and data being pushed out of a cache. *(explained fully in "4. Context Switching" and "1. The CPU" above)* Sharing a core with other threads causes both.

</details>

The OS scheduler decides which thread runs on which CPU core at any given moment.

**Linux CFS (Completely Fair Scheduler):**
- Tracks virtual runtime (vruntime) per thread — time already given to each thread
- Always runs the thread with lowest vruntime next
- "Fair" in time: each thread gets equal CPU time in proportion to its priority (nice value)

**Scheduling latency:** After a thread becomes runnable (e.g., I/O completes), it doesn't run immediately. It enters the run queue and waits until the scheduler picks it. Default CFS scheduling period: ~6–24 ms (scales with thread count). This is the source of **wakeup latency** — even instant I/O has ~ms scheduling delay before the thread processes results.

**NUMA (Non-Uniform Memory Access):** On multi-socket servers, memory banks are attached to specific CPU sockets. Accessing memory on the "remote" socket is 2–3× slower than local. The scheduler tries to keep threads on the same NUMA node as their memory. Cross-NUMA-node access silently destroys throughput.

**CPU affinity:** You can pin threads to specific cores (`taskset`, `pthread_setaffinity_np`). Used in latency-sensitive systems (trading platforms, game servers) to avoid scheduler jitter and cache eviction from core sharing.

---

## Step-by-Step Execution

### What happens when your web server reads a request from a socket?

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Web server / request / socket** — A program answering web requests, one such request, and the program's end of a network connection. *(explained fully in "9. I/O", "Latency Cost Table", and "2. Processes" above)*

**Frame** — Here just "step" in the numbered sequence (as in frames of an animation).

**TCP / TCP segment** — TCP is the protocol that provides reliable, ordered byte streams over the Internet. *(explained fully in "6. Kernel vs User Space" above)* A *segment* is one chunk of TCP data plus its header, carried inside a network packet.

**NIC (network card)** — The network hardware. *(explained fully in "6. Kernel vs User Space" above)*

**DMA (Direct Memory Access)** — A device copying data straight into RAM by itself, without the CPU moving each byte. The CPU is told only when it's done.
- *Analogy:* a delivery driver who puts groceries directly in your fridge and texts you, rather than handing items to you one by one.

**Hardware interrupt / interrupt handler** — A device's "stop and handle this" signal and the kernel code that responds. *(explained fully in "8. Interrupts" above)*

**Driver** — Kernel code for a specific device. *(explained fully in "6. Kernel vs User Space" above)*

**Ring buffer** — A fixed-size buffer used in a circle: when the writer reaches the end it wraps around to the start. The NIC writes incoming packets into one; the driver reads them out.
- *Analogy:* a revolving sushi belt with a fixed number of plates.

**TCP stack** — The kernel's TCP/IP code. *(explained fully in "6. Kernel vs User Space" above)*

**Checksum** — A small number computed from the data and sent with it; the receiver recomputes it and, if it doesn't match, knows the data was corrupted on the way.
- *Example:* like the last digit of a credit-card number, which is computed from the others to catch typos.

**TCP state machine** — TCP tracks each connection's stage (connecting, established, closing…) and what has been received and acknowledged. A *state machine* is something that is always in one of a set of defined states and moves between them according to rules.

**Payload** — The actual useful content of a message, as opposed to the headers (addressing and control information) wrapped around it.

**Socket receive buffer** — Kernel memory holding received data for a socket until the program reads it. *(socket buffer explained fully in "6. Kernel vs User Space" above)*

**Readable / fd** — Data is waiting, so a read won't block; fd = file descriptor. *(explained fully in "9. I/O" and "7. File Descriptors" above)*

**Blocking I/O path vs epoll path (8a / 8b)** — Two alternatives for step 8: with blocking I/O the kernel wakes the sleeping thread, which then waits for a core; with epoll the event loop learns the fd is ready and reads at once. *(explained fully in "9. I/O" above)*

**Quantum / RUNNABLE** — A time slice; ready-to-run status. *(explained fully in "4. Context Switching" above)*

**Kernel mode (ring 0) / user mode (ring 3)** — The CPU's privileged and restricted modes. *(explained fully in "5. System Calls" above)*

**Mode switch** — Moving between user mode and kernel mode (a syscall needs two: in and out).

**Proportional to payload size** — The bigger the message, the longer the copy; double the data, roughly double the time.

</details>

```
Frame 1: Client TCP segment arrives at NIC (network card)
    ↓
Frame 2: NIC writes packet to memory via DMA (direct memory access)
    ↓
Frame 3: NIC raises hardware interrupt
    ↓
Frame 4: CPU interrupts current thread, runs interrupt handler (kernel)
    ↓
Frame 5: Kernel's NIC driver reads packet from ring buffer
    ↓
Frame 6: Kernel TCP stack processes packet: validates checksum, updates
          TCP state machine, copies payload to socket receive buffer
    ↓
Frame 7: Kernel marks the socket fd as readable
    ↓
Frame 8a (blocking I/O):  Kernel wakes the thread blocked on read()
          → thread enters RUNNABLE, waits for CPU quantum
Frame 8b (epoll):         epoll_wait() returns with this fd in ready list
                          → event loop calls read() immediately
    ↓
Frame 9: Thread calls read(fd, buf, n) → syscall
    ↓
Frame 10: CPU switches to kernel mode (ring 0)
    ↓
Frame 11: Kernel copies data from socket buffer to user-space buf
    ↓
Frame 12: Syscall returns, CPU switches to user mode (ring 3)
    ↓
Frame 13: Your code processes the request data
```

**Hidden costs in this path:**
- DMA + interrupt: ~1–5 µs kernel-side
- TCP stack processing: ~1–10 µs
- Schedule wakeup latency: 0 µs (non-blocking) to ~5 ms (heavily loaded scheduler)
- Two mode switches (user → kernel → user): ~400–1,000 ns
- Data copy from socket buffer to user buf: proportional to payload size

---

## Deep Dive

### Virtual Memory and the Page Table

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Virtual address / physical address / virtual address space** — The pretend per-process address, the real RAM address, and the full range of pretend addresses. *(explained fully in "2. Processes" above)*

**2⁶⁴-1** — 2 to the power 64, minus one: the largest number 64 bits can hold (counting starts at 0, so the top address is one less than the count).

**48-bit virtual address** — Current x86-64 CPUs actually use only 48 of the 64 bits for addresses, giving 2⁴⁸ bytes = 256 TB of virtual space per process — still far more than real RAM.

**Page / 4 KB page** — The fixed-size unit of memory mapping, 4,096 bytes. *(explained fully in "2. Processes" above)*

**Offset (12 bits)** — The position of a byte *within* its 4 KB page. 12 bits can count 2¹² = 4,096 positions — exactly one per byte of the page.

**Multi-level page table: PML4, PDPT, PD, PT (9 bits each)** — Instead of one gigantic table, x86-64 uses a tree of four smaller tables. The address is split into chunks; each 9-bit chunk (2⁹ = 512 possibilities) picks one of 512 entries at that level, which points to the next level's table:
- **PML4** (Page Map Level 4) → **PDPT** (Page Directory Pointer Table) → **PD** (Page Directory) → **PT** (Page Table) → the physical page, and the offset picks the byte.
- *Analogy:* a postal address read as country → city → street → house → apartment number. Most "countries" are never used, so their sub-tables never need to exist, which saves a lot of memory.

**Translate** — Convert a virtual address into the physical one, which the hardware (MMU) does on every memory access. *(MMU explained fully in "2. Processes" above)*

**TLB (Translation Lookaside Buffer)** — The CPU's cache of recent translations. *(explained fully in "4. Context Switching" above)*

**TLB miss / page walk** — When a translation isn't in the TLB, the hardware must "walk" the four levels of the tree: up to 4 extra memory reads before the real read can even begin.

**TLB flush** — Emptying the TLB (e.g. when switching processes, since translations differ), after which many accesses suffer TLB misses.

**Page fault** — The CPU's alarm when a virtual page has no valid physical page behind it yet (or the access isn't allowed). The kernel handles it: often it simply allocates a page, fills in the page table, and lets the program continue as if nothing happened. If the access is truly illegal, it's a segfault instead.

**Lazily allocated** — Memory is only really provided at the last possible moment — on first touch — rather than when requested. *(CoW and mmap explained fully in "2. Processes" and "5. System Calls" above)*
- *Analogy:* a hotel that only makes up a room when a guest actually walks in.

**Huge pages (2 MB / 1 GB)** — Much larger pages than 4 KB. One TLB entry then covers 512× (2 MB) or 262,144× (1 GB) more memory.

**TLB pressure / thrash** — *Pressure:* a program needs more translations than the TLB can hold, causing constant misses. *Thrash:* constantly evicting and re-loading entries. *(thrashing explained fully in "1. The CPU" above)*

**PostgreSQL / Redis** — *PostgreSQL* ("Postgres") is a very popular open-source relational database (data in tables, queried with SQL). *Redis* is an in-memory database. *(Redis explained fully in "9. I/O" above)*

**Memory footprint** — How much memory a program uses in total.

</details>

Every process sees a **virtual address space** — a uniform memory map from address 0 to 2⁶⁴-1. The OS and hardware cooperate to translate virtual addresses to physical addresses on every memory access.

```
Virtual Address (48-bit on x86-64):
┌──────────┬──────────┬──────────┬──────────┬────────────┐
│  PML4    │  PDPT    │   PD     │   PT     │  Offset    │
│ 9 bits   │  9 bits  │  9 bits  │  9 bits  │  12 bits   │
└──────────┴──────────┴──────────┴──────────┴────────────┘
     ↓            ↓          ↓          ↓           ↓
  Page Map    Page Dir   Page Dir   Page      Byte within
  Level 4     Ptr Table  Table      Table     4 KB page
```

**TLB (Translation Lookaside Buffer):** A CPU-side cache of recent virtual→physical translations. A TLB miss means walking the 4-level page table (~4 memory accesses). TLB flushes are expensive — happens on context switches between processes.

**Page faults:** When you access a virtual address with no physical backing yet, the CPU raises a page fault. The OS handler allocates a physical page, updates the page table, and returns. This is how heap memory (CoW, mmap) is lazily allocated — you pay the cost only on first access.

**Huge pages (2 MB / 1 GB):** Using larger pages reduces TLB pressure (fewer entries needed to cover the same virtual address range). Databases (PostgreSQL, Redis) and JVMs use huge pages to reduce TLB thrash for their large memory footprints.

### What a malloc() Actually Does

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**`malloc(200)` / `free()`** — Ask the allocator for 200 bytes of heap memory; later give it back. *(explained fully in "10. Memory Allocation" above)*

**jemalloc** — A high-performance allocator. *(explained fully in "10. Memory Allocation" above)*

**Thread-local cache / size class** — Each thread's private stash of ready blocks, sorted into standard sizes. *(explained fully in "10. Memory Allocation" above)* A 200-byte request is rounded up to the 256-byte class here, so ~56 bytes are unused padding — a small waste in exchange for speed and simplicity. (The exact class sizes vary between allocators and versions.)

**Cache hit (software sense)** — The thread's own stash had a block ready — no lock needed, ~20 ns. The same idea as a CPU cache hit, but implemented in software. *(cache hit explained fully in "Latency Cost Table" above)*

**Lock / bin** — A lock lets only one thread at a time touch something. *(mutex explained fully in "Latency Cost Table" above)* A *bin* is the allocator's shared pool of blocks of one size class; each bin has its own lock so threads wanting different sizes don't block each other.

**Arena / run / slab** — An *arena* is a large region the allocator manages independently (allocators use several so threads don't all fight over one). A *run* or *slab* is a group of pages inside an arena carved into equal-sized blocks of one size class.
- *Analogy:* an arena is a warehouse; a slab is one shelf with identical boxes.

**`mmap()` (~1 µs)** — The system call to get fresh pages from the OS. *(explained fully in "5. System Calls" above)* The slow, rare path.

**Return a pointer** — Hand back the address of the reserved block. *(pointer explained fully in "1. The CPU" above)*

**`System.gc()`** — A Java command asking the JVM to run a full garbage collection right now — usually a bad idea in a service because it can cause a long pause. *(GC explained fully in "11. Garbage Collection" above)*

**Fragmented heap** — A heap with free space broken into many scattered gaps. *(explained fully in "10. Memory Allocation" above)*

**Common pattern / slow path** — The *fast path* is what usually happens (here: grab from the thread's stash); the *slow path* is the rare, more expensive route (locks, syscalls).

</details>

```
Thread calls malloc(200)
    ↓
jemalloc checks thread-local cache for 256-byte size class
    ↓
Cache hit → return pointer from cache (no lock, ~20 ns)
    ↓ (cache miss path:)
    ↓
Lock a bin (per-size-class lock)
    ↓
Allocate from an arena run (slab of pages for this size class)
    ↓
If arena is empty: call mmap() to get more pages from OS (~1 µs)
    ↓
Return pointer
```

`free()` on a size-class block returns it to the thread-local cache if not full, otherwise back to the arena.

**This is why:** Object allocation in Java/Go/C++ is fast for common patterns, but `System.gc()` on the JVM or fragmented heaps with many large, varied-size objects can cause slow allocation paths.

---

## Real-World Example

### Diagnosing a Latency Spike in a Java Service

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Microservice** — A small service focused on one job (e.g. "pricing", "login") that talks to other services over the network. Large systems are often built from hundreds of them.

**Latency spike / p99** — A sudden, temporary jump in response time; p99 is the time 99% of requests beat. *(percentiles explained fully in "11. Garbage Collection" above)*

**Symptom / hypothesis / evidence / diagnosis** — The detective method: the *symptom* is what you observe; a *hypothesis* is a possible explanation; *evidence* is data that supports or refutes it; the *diagnosis* is the conclusion.

**GC pause / Full GC / STW** — The garbage collector freezing the program; a whole-heap collection; stop-the-world. *(explained fully in "11. Garbage Collection" above)*

**GC logs / `-XX:+PrintGCDetails -XX:+PrintGCDateStamps`** — A *log* is a file where a program writes a running record of what happens. These two options (for older Java versions, up to Java 8) make the JVM log each collection with details and timestamps. Newer Java uses `-Xlog:gc*` instead (see "Exercise: Observing GC Pauses").

**Heap / G1 / ZGC** — The GC-managed memory area and two Java collectors. *(explained fully in "11. Garbage Collection" above)*

**OS scheduling jitter** — Random delays from the scheduler. *(explained fully in "4. Context Switching" above)*

**CPU utilization** — The percentage of time CPU cores are busy rather than idle.

**`vmstat` / run queue length** — `vmstat` ("virtual memory statistics") is a Linux command that prints system activity every few seconds. Its run-queue column shows how many threads are ready but waiting for a core. 40 waiting on an 8-core machine means each core has ~5 threads queued — heavy oversubscription. *(run queue explained fully in "8. Interrupts" above)*

**8-core machine** — A computer whose CPU(s) provide 8 cores. *(core explained fully in "Intuition" above)*

**Async I/O / capacity** — *Async* (asynchronous) I/O is non-blocking I/O. *(explained fully in "9. I/O" above)* *Capacity* is how much work a system can handle; "add capacity" = add more machines or cores.

**False sharing / `@Contended` / padding** — Cores fighting over one cache line, and the fixes. *(explained fully in "1. The CPU" above)*

**`perf stat` / cache-misses counter / miss rate** — `perf` is Linux's performance-measurement tool; `perf stat` runs a program and reports counts from the CPU's built-in hardware counters, e.g. how many cache misses happened. *Miss rate* = misses ÷ total cache accesses, as a percentage.

**Shared counter array** — An array of counters updated by several threads — a classic place for false sharing.

**Network interrupt / interrupt affinity / IRQ** — An *IRQ* (Interrupt ReQuest) is a numbered hardware interrupt line. *Interrupt affinity* decides which core handles a device's interrupts; if all network-card interrupts go to Core 0, that core can be overloaded while others idle. *(interrupts explained fully in "8. Interrupts" above; affinity in "12. CPU Scheduling")*

**`/proc/interrupts`** — A live Linux "file" listing how many interrupts of each kind each core has handled. *(`/proc` explained fully in "7. File Descriptors" above)*

**`irqbalance`** — A Linux background program that spreads hardware interrupts across cores automatically.

**100%** — The core is busy all the time; anything else that needs it must wait.

</details>

A Java microservice suddenly shows p99 latency spikes from 5 ms to 200 ms every ~30 seconds. Here is how the computer-systems knowledge maps to the diagnosis:

```
Symptom: Regular 200ms p99 spikes

Hypothesis 1: GC pause
    → Check: GC logs (-XX:+PrintGCDetails -XX:+PrintGCDateStamps)
    → Evidence: Full GC every 30s, 180ms STW
    → Fix: Increase heap, switch to G1 or ZGC

Hypothesis 2: OS scheduling jitter
    → Check: CPU utilization, vmstat, runqueue length
    → Evidence: vmstat shows run queue = 40 on 8-core machine
    → Fix: Reduce thread count, use async I/O, or add capacity

Hypothesis 3: False sharing
    → Check: perf stat (cache-misses counter)
    → Evidence: 30% cache miss rate, code uses shared counter array
    → Fix: @Contended annotation (Java), manual padding

Hypothesis 4: Network interrupt affinity
    → Check: /proc/interrupts, CPU per-core utilization
    → Evidence: All NIC interrupts on Core 0, Core 0 at 100%
    → Fix: irqbalance, or explicit IRQ affinity spreading
```

---

## Failure Scenarios

### Scenario 1: Thread Starvation Under Load

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Web server / thread pool / fixed** — A server answering web requests; a set of pre-made worker threads; "fixed" = the number never changes. *(explained fully in "9. I/O" above)*

**Upstream dependency** — Another system your service relies on to do its job, here a database. (Some teams say "downstream" for the same thing — it depends on which way you draw the arrows.)

**Database query / DB** — A request to a database. *(explained fully in "Latency Cost Table" above)*

**Blocks** — Waits, unable to do anything else. *(explained fully in "Intuition" above)*

**Thread-seconds** — One thread busy for one second. 100 requests each holding a thread for 5 seconds need 500 thread-seconds; with 100 threads that work keeps them all busy for 5 seconds.

**Rejected / queued / queue fills / time out** — When no thread is free a request is either refused (*rejected*) or put in a waiting line (*queued*). The queue has a maximum size; once full, more requests are rejected, and requests that wait too long exceed their *timeout* and fail. *(queue explained fully in "8. Interrupts" above; timeout in "11. Garbage Collection")*

**Root cause** — The deepest underlying reason for a problem, as opposed to its visible effects.

**Linear scaling** — Grows in direct proportion: twice the concurrent requests needs twice the threads.

**Sustained** — Lasting for a long time, not just a brief blip.

**Thread exhaustion / thread pool starvation** — All threads are tied up, so new work is starved of workers. *(introduced in "Why This Matters" above)*

**Shedding (load shedding) / failing fast** — Deliberately rejecting some requests quickly when overloaded, so the system stays healthy for the rest instead of everything getting slow. Counterintuitively, a *smaller* pool fills up sooner and so starts shedding sooner.
- *Analogy:* a full restaurant telling new arrivals "no tables, sorry" right away rather than letting a crowd block the doorway.

**Aggressive timeouts** — Short timeouts, so a slow call gives up quickly and frees its thread.

**Async / virtual threads** — Ways to wait without holding an OS thread. *(explained fully in "9. I/O" and "3. Threads" above)*

**Circuit breaker / circuit-break** — A safety pattern: after many failures calling a dependency, stop calling it for a while and fail immediately, then try again later. Named after the electrical device that cuts power when there's a fault.

</details>

**Setup:** A web server uses a fixed thread pool of 100 threads. An upstream dependency becomes slow (database starts taking 5s per query).

**What happens:**
```
Request arrives → assigned to a thread
Thread calls DB → blocks for 5 seconds
100 requests arrive × 5s each = 500 thread-seconds of work
Thread pool is full within 500/100 = 5 seconds
New requests: "no thread available" → rejected or queued
Queue fills up → requests time out
```

**Root cause:** Thread-per-request model has linear scaling with thread count. Under sustained I/O latency increase, all threads exhaust simultaneously. This is called **thread exhaustion** or **thread pool starvation**.

**Fix options:**
- Reduce thread pool size (counterintuitive — forces faster failure/shedding)
- Set aggressive timeouts on DB calls
- Use async/virtual threads (don't block OS threads on I/O)
- Circuit-break the DB dependency

### Scenario 2: GC Pause Causing Downstream Timeouts

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Service A / Service B** — Two services where A sends requests to B (A is the *caller*, B the *callee*). *(service explained fully in "Learning Objectives" above)*

**Downstream** — Here, the services on the receiving end of calls. "Downstream timeouts" = time-outs seen by the calling side because the called service was slow.

**Timeout (200ms)** — The caller gives up if no answer arrives within 200 milliseconds. *(explained fully in "11. Garbage Collection" above)*

**JVM / GC / stop-the-world pause** — The Java runtime, its garbage collector, and a freeze of all threads. *(explained fully in "3. Threads" and "11. Garbage Collection" above)*

**Unresponsive** — Not answering at all for a while.

**"From A's perspective"** — A cannot see inside B; it only sees that no answer is coming.

**Retries / feedback** — A sends the request again, adding more work to B. *(explained fully in "11. Garbage Collection" above)*

**Note on the numbers** — A request that completes in 170 ms is *within* a 200 ms timeout, so on its own it would not time out; the scenario's point is that the 150 ms pause eats most of the budget, so any extra delay (queueing, a slightly longer pause, the network) pushes requests over the limit and triggers retries.

**"Invisible to the GC'd service"** — While paused, B's own timing code is frozen too, so B's internal measurements may not show the pause — only the callers notice.

**Timeout budget** — How the total time allowed for a request is shared among the steps and calls it makes; it should leave room for known delays like GC pauses.

**Low-pause GC** — A collector like ZGC designed for very short pauses. *(explained fully in "11. Garbage Collection" above)*

</details>

**Setup:** Service A calls Service B with a 200ms timeout. Service B's JVM GC runs a 150ms stop-the-world pause.

**What happens:**
```
Service A sends request to B
Service B receives request, starts processing
GC triggers → all threads paused for 150ms
(From A's perspective, B is unresponsive)
Request completes in 170ms total
Service A sees 170ms > 200ms timeout? → timeout
A retries → B's GC load increases → more frequent GC
```

**Principal insight:** GC pauses are **invisible to the GC'd service** but visible to callers as latency spikes. Set your timeout budgets with GC pause times in mind, or use a low-pause GC (ZGC targets < 1ms).

---

## Performance Considerations

### Key Numbers for Capacity Reasoning

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Capacity reasoning** — Estimating with numbers how much work a system can handle. *(capacity explained fully in "Diagnosing a Latency Spike" above)*

**CPU-bound vs memory-bound** — Work is *CPU-bound* if its speed is limited by calculation; *memory-bound* if limited by how fast data can be moved to and from memory. (Similarly, *I/O-bound* = limited by waiting for disk or network.)

**3 GHz / core** — 3 billion clock cycles per second on one core. *(explained fully in "Latency Cost Table" and "Intuition" above)*

**M / "300M operations/sec"** — "M" = million. 3 billion cycles ÷ ~10 instructions per operation ≈ 300 million operations per second (assuming about one instruction per cycle).

**Branches / cache misses / syscalls** — Decisions the CPU may mispredict, data not found in cache, and kernel requests — all of which waste cycles. *(explained fully in "Latency Cost Table" above)*

**Workload** — The kind and amount of work a system is doing.

**Bandwidth / GB/s** — *Bandwidth* is how much data can be moved per second (a throughput for data). GB/s = gigabytes per second.
- *Analogy:* latency is how long one water drop takes to travel down a pipe; bandwidth is how many litres flow per second.

**`÷`** — Division. "50 GB/s ÷ 10 KB = 5 million" means: if the memory system can move 50 billion bytes per second and each request needs 10 thousand bytes moved, at most 5 million requests per second fit.

**Distinct memory** — Different memory locations, not the same bytes re-read from cache.

**Little's Law** — A simple, always-true rule for any steady system: *average number of items in the system = arrival rate × average time each spends inside*. Written L = λW. Formalised in Chapter 35.
- *Example:* if 10 customers per minute enter a shop and each stays 3 minutes, on average 30 customers are inside.

**req/s / concurrency / concurrent requests** — Requests per second, and how many requests are in progress at the same moment. *(concurrency explained fully in "9. I/O" above)* 10,000 req/s × 0.050 s each = 500 in progress at any instant.

**Queueing theory** — The mathematics of waiting lines, used to predict delays and capacity.

</details>

**CPU-bound work:**
- A single core at 3 GHz with ~10 instructions per request operation: ~300M operations/sec
- In practice, cache misses, branches, and syscalls reduce this to ~10–50M operations/sec for typical workloads

**Memory-bound work:**
- Bandwidth to L3 cache: ~200 GB/s
- Bandwidth to DRAM: ~50 GB/s
- If each request touches 10 KB of distinct memory: 50 GB/s ÷ 10 KB = 5 million requests/sec max throughput on DRAM bandwidth alone

**Concurrency sizing (Little's Law preview):**
> If a service handles 10,000 req/s and each request takes 50ms:
> Concurrency needed = 10,000 × 0.050 = **500 concurrent requests**
> (We'll formalize this in Ch 35 — Performance & Queueing Theory)

---

## Trade-offs

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trade-off** — A choice where gaining one benefit means accepting a cost somewhere else. Engineering is mostly about choosing the right trade-off for the situation.
- *Analogy:* a bigger car carries more people but uses more fuel.

**Concern** — An aspect you care about when designing (here, each row's design choice).

**Threads / concurrency / scheduling overhead** — Workers inside a process, how many tasks run at once, and the time the OS spends switching between threads. *(explained fully in "Learning Objectives", "9. I/O", and "4. Context Switching" above)*

**Cache pressure** — Many threads compete for the same limited caches, pushing out each other's data.

**Larger heap / GC cycles / pauses** — More memory for the GC means it runs less often, but each collection may take longer. *(explained fully in "11. Garbage Collection" above)*

**Blocking vs non-blocking I/O / event loop** — Waiting vs not waiting for data; the single-thread non-blocking design. *(explained fully in "9. I/O" above)*

**Linear thread growth with connections** — One thread per connection: 10,000 connections → 10,000 threads.

**Scalability** — Ability to handle more load by adding resources. *(explained fully in "1. The CPU" above)*

**Huge pages / TLB pressure / fragmentation** — Bigger memory pages, a full translation cache, and memory broken into unusable gaps. *(explained fully in "Virtual Memory and the Page Table" and "10. Memory Allocation" above)* With huge pages, it's harder to find large contiguous free regions.

**CPU affinity / scheduling jitter / load balancing** — Pinning threads to cores; random scheduler delays; the OS spreading work evenly across cores. *(explained fully in "12. CPU Scheduling" and "4. Context Switching" above)* Pinning reduces jitter but stops the OS moving work to an idle core.

</details>

| Concern | Trade-off |
|---------|----------|
| More threads | Higher concurrency but higher memory use, scheduling overhead, cache pressure |
| Larger heap | Fewer GC cycles but longer pauses when GC runs |
| Blocking I/O | Simpler code but linear thread growth with connections |
| Non-blocking I/O | Better scalability but no blocking allowed in event loop |
| Huge pages | Reduced TLB pressure but increased memory fragmentation |
| CPU affinity | Reduced scheduling jitter but reduced load balancing flexibility |

---

## Alternatives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Event loops (epoll + callbacks)** — One thread waiting on many connections with epoll and running a callback function for each event. *(explained fully in "9. I/O" above)*

**Connection count** — How many network connections are open at the same time.

**Coroutines / virtual threads** — Lightweight, pausable tasks managed by a language runtime. *(explained fully in "9. I/O" and "3. Threads" above)*

**Business logic** — The code that implements the actual rules of the business (pricing, discounts, permissions), as opposed to plumbing like networking.

**Thread-per-request** — One OS thread per request. *(explained fully in "9. I/O" above)*

**Latency-sensitive** — Where slow responses are costly. *(explained fully in "Learning Objectives" above)*

**io_uring / Linux 5.1+** — Linux's queue-based I/O interface, added in kernel version 5.1 (2019); "5.1+" = that version or newer. *(io_uring explained fully in "5. System Calls" above)*

**db-per-service I/O / storage engine** — A *storage engine* is the part of a database that actually reads and writes data on disk. "db-per-service" refers to architectures where each service owns its own database, generating lots of I/O.

**DPDK (Data Plane Development Kit) / kernel bypass** — A toolkit that lets a program talk to the network card directly from user space, skipping the kernel's networking code entirely (*kernel bypass*) to avoid syscalls, interrupts, and copies.

**pps (packets per second) / "> 10M pps"** — How many network packets are handled each second; "more than 10 million". *(packet explained fully in "5. System Calls" above)*

**General-purpose** — Suitable for ordinary, everyday use. Kernel bypass is not: it's complex and gives up the kernel's conveniences and protections.

</details>

| Approach | When to use |
|----------|-------------|
| Event loops (epoll + callbacks) | Very high connection counts, simple I/O logic, can avoid blocking |
| Coroutines / virtual threads | High concurrency with blocking-style code, rich business logic |
| Thread-per-request | Low concurrency, latency-sensitive, simple workload |
| io_uring | Linux 5.1+, very high I/O throughput (db-per-service I/O, storage engines) |
| DPDK / kernel bypass | Extreme packet rates (> 10M pps), not general-purpose |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production** — The real, live system used by real customers (as opposed to a developer's laptop or a test environment).

**Monitor** — Continuously measure and watch a system's health (latency, errors, resource use), usually with dashboards and alerts.

**Average latency / p999 / JVM / STW** — The mean, the 99.9th-percentile response time, the Java runtime, stop-the-world GC pauses. *(explained fully in "11. Garbage Collection" and "3. Threads" above)*

**File descriptor limit** — The cap on open files/sockets per process (default soft limit often 1,024). *(explained fully in "7. File Descriptors" above)* "Will bite you" = will cause a nasty surprise.

**`ulimit -n 1000000`** — A shell command that sets the open-file limit for the current shell session and programs started from it; `-n` selects the "number of open files" limit, here 1 million (it can't exceed the hard limit without admin rights).

**`/etc/security/limits.conf`** — A Linux configuration file (in the system folder `/etc`) where administrators set permanent per-user limits such as max open files. (Services started by systemd use a different setting, `LimitNOFILE`.)

**NUMA / NUMA node / numactl** — Memory attached to specific CPU chips, and the chip-plus-memory unit. *(explained fully in "12. CPU Scheduling" above)* `numactl` is a Linux command to run a program bound to a chosen NUMA node's cores and memory.

**Pin** — Restrict to specific cores/nodes. *(explained fully in "12. CPU Scheduling" above)*

**Thread pool sizing / CPU-bound / I/O-bound** — Choosing how many threads a pool has. CPU-bound work is limited by calculation, I/O-bound by waiting. *(explained fully in "9. I/O" and "Key Numbers for Capacity Reasoning" above)*

**`≈` and the sizing formula** — `≈` means "approximately equal to". `num_threads ≈ num_cores × (1 + wait_time / compute_time)` means: if each task waits for I/O 9× as long as it computes, you need about 10 threads per core to keep cores busy.
- *Example:* 8 cores, 90 ms waiting and 10 ms computing → 8 × (1 + 9) = 80 threads.

**Virtual threads / async I/O** — Ways to avoid tying OS threads to waiting. *(explained fully in "3. Threads" and "9. I/O" above)*

**`vmstat -w 1` / `r` column** — Run `vmstat` printing a new line every 1 second, in wide (`-w`) format. The `r` column is the number of runnable threads (running or waiting for a core). *(vmstat explained fully in "Diagnosing a Latency Spike" above)*

**CPU oversubscription** — More runnable threads than cores. *(explained fully in "4. Context Switching" above)*

</details>

1. **Monitor GC pauses, not just average latency.** In any JVM service, `p999` latency is almost always driven by GC STW pauses.
2. **Set file descriptor limits explicitly.** Default 1024 will bite you in production. Use `ulimit -n 1000000` or set in `/etc/security/limits.conf`.
3. **NUMA awareness.** On multi-socket servers, pin your JVM/process to a NUMA node and ensure your memory is allocated locally. Use `numactl`.
4. **Thread pool sizing.** For CPU-bound: `num_threads ≈ num_cores`. For I/O-bound: `num_threads ≈ num_cores × (1 + wait_time / compute_time)`. But in practice: use virtual threads or async I/O and eliminate thread pool sizing as a concern.
5. **Watch `vmstat -w 1` in production.** The `r` column (run queue length) > number of cores means CPU oversubscription — scheduling latency is adding to every request's latency.

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Throughput / threads / cores** — Work per second; workers; independent CPU units. *(explained fully in "Why This Matters", "Learning Objectives", and "Intuition" above)*

**Context switch overhead / cache pressure** — Time wasted swapping threads; threads pushing each other's data out of caches. *(explained fully in "4. Context Switching" and "Trade-offs" above)*

**CPU utilization / headroom** — How busy the CPU is; spare capacity left before hitting a limit. *(utilization explained fully in "Diagnosing a Latency Spike" above)*

**Bottleneck** — The slowest part, limiting the whole. *(explained fully in "1. The CPU" above)*

**Memory bandwidth / disk I/O / network** — How fast memory can move data; how fast the disk can read/write; the network link. *(explained fully in "Key Numbers for Capacity Reasoning", "Learning Objectives", and "Importance" above)*

**Lock contention** — Many threads waiting to take the same lock. *(mutex and contention explained fully in "Latency Cost Table" above)*

**`malloc` / allocation** — Requesting heap memory. *(explained fully in "10. Memory Allocation" above)*

**GC pressure** — Creating lots of garbage quickly, forcing the garbage collector to run often.

**Cache locality** — Keeping data that's used together close together in memory. *(locality explained fully in "1. The CPU" above)*

**Pre-allocation / object pooling / hot path** — *Pre-allocation:* reserve memory once, up front, instead of repeatedly. *Object pooling:* keep finished objects in a "pool" and reuse them instead of creating new ones. *Hot path:* code that runs on every request. *(hot path explained fully in "6. Kernel vs User Space" above)*

**Single-threaded / low-concurrency** — A program with one thread, handling few things at once.

**Concurrent GC / root scanning / ZGC** — A collector that does most of its work while the program keeps running; *root scanning* is finding the starting references (stack variables, globals), which still needs a brief pause; ZGC is Java's low-pause collector. *(explained fully in "11. Garbage Collection" above)*

</details>

1. **"Add more threads to increase throughput."** More threads than CPU cores adds context switch overhead and cache pressure — you can make throughput *worse*.
2. **"Our service uses 10% CPU, it has plenty of headroom."** CPU utilization is not the only bottleneck. Check: memory bandwidth, disk I/O, network, lock contention, GC pauses.
3. **"malloc is free."** Frequent small allocations create GC pressure, heap fragmentation, and poor cache locality. Prefer pre-allocation and object pooling for hot paths.
4. **"Non-blocking I/O is always faster."** Non-blocking is better for scalability under high concurrency. For a single-threaded, low-concurrency program, blocking I/O is simpler and often fast enough.
5. **"GC only pauses during GC."** Modern concurrent GCs still have brief STW phases (root scanning). Even ZGC has ~1ms STW pauses that appear at p999.

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Senior engineer** — An experienced software engineer (typically several years in), trusted to design and own significant systems.

**Tuning / profiling** — *Tuning:* adjusting settings to improve performance. *Profiling:* measuring where a program actually spends its time and memory, using a tool called a *profiler*.

**GC / bottleneck** — Garbage collection; the slowest limiting part. *(explained fully in "Learning Objectives" and "1. The CPU" above)*

**Fixed thread pool / I/O-bound / starvation** — A constant set of worker threads; work dominated by waiting; all workers stuck so new work can't start. *(explained fully in "9. I/O", "Key Numbers", and "Scenario 1" above)*

**Async / virtual threads** — Non-blocking or lightweight waiting. *(explained fully in "9. I/O" and "3. Threads" above)*

**NUMA / multi-socket** — Memory tied to specific CPU chips on servers with several chips. *(explained fully in "12. CPU Scheduling" above)*

**`byte[]` (byte array)** — In Java, an array of bytes — the standard container for raw data such as network messages. `[]` after a type means "array of". Copying one creates a new heap object.

**Heap allocation / GC pressure / cache miss** — Getting heap memory; creating garbage fast; data not in cache. *(explained fully in "10. Memory Allocation", "Common Beginner Mistakes", and "Why This Matters" above)*

**`ByteBuffer` / direct buffers / off-heap memory** — Java's buffer class; the "direct" kind lives outside the GC heap. *(explained fully in "11. Garbage Collection" above)*

**Timeout / GC max pause time / downstream callers** — How long callers wait; the longest GC pause; the services that call you. *(explained fully in "11. Garbage Collection" and "Scenario 2" above)*

**Timeout budget** — How total allowed time is divided among steps. *(explained fully in "Scenario 2" above)*

</details>

1. **Tuning GC before profiling.** Always measure first. GC may not be the bottleneck.
2. **Using a fixed thread pool for I/O-bound work.** Thread pool + blocking DB calls = starvation under load. Use async or virtual threads.
3. **Ignoring NUMA on multi-socket hardware.** This can cause 2–3× throughput loss silently.
4. **Copying byte arrays unnecessarily.** Every `byte[]` copy in Java is a heap allocation + GC pressure + potential cache miss. Use `ByteBuffer`, direct buffers, or off-heap memory for hot I/O paths.
5. **Setting timeout > GC max pause time.** Downstream callers time out during your GC pause. Either reduce GC pause time or ensure timeout budgets account for it.

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture** — The high-level structure of a software system: its major parts and how they connect.

**Smell (code smell / architecture smell)** — A warning sign that something is probably wrong underneath, even if nothing is visibly broken yet.
- *Analogy:* a smell of gas in the kitchen — you haven't seen the leak, but you know to look.

**p50 / p99 / "10–100× higher"** — The median and 99th-percentile response times. *(explained fully in "11. Garbage Collection" above)* If p50 is 5 ms and p99 is 200 ms, p99 is 40× higher.

**GC pauses / scheduling jitter** — Garbage-collector freezes; random scheduler delays. *(explained fully in "11. Garbage Collection" and "4. Context Switching" above)*

**CPU utilization flat / throughput doesn't scale with cores** — Adding cores doesn't raise CPU busy-ness or work done — something other than raw CPU is the limit.

**Shared locks / NUMA issue** — Threads queuing for one lock; memory on the wrong CPU chip. *(explained fully in "Latency Cost Table" and "12. CPU Scheduling" above)*

**Thread-per-request / connection count** — One thread per request; number of open connections. *(explained fully in "9. I/O" and "Alternatives" above)*

**`< 2 × live data set`** — "Less than twice the live data". The *live data set* is the memory occupied by objects still in use. If the heap is less than double that, there's too little headroom. *(headroom explained fully in "11. Garbage Collection" above)*

**Thrash** — Spend most effort on overhead instead of useful work. *(explained fully in "1. The CPU" above)*

</details>

- Service has p99 latency 10–100× higher than p50 → likely GC pauses or scheduling jitter
- CPU utilization flat but throughput doesn't scale with cores → shared locks or NUMA issue
- Thread count grows linearly with connection count → thread-per-request model, will not scale
- Heap size `< 2 × live data set` → GC will thrash constantly

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Junior / senior / Principal engineer** — Career levels: *junior* = early-career; *senior* = experienced, owns systems; *Principal* = very senior, sets technical direction across many teams. *(explained fully in "Why This Matters" and "Common Senior Engineer Mistakes" above)*

**DB call ~1ms** — A database request typically costs around a millisecond including the network. *(explained fully in "Latency Cost Table" above)*

**Physical constraints** — Limits set by hardware and physics (memory speed, distance), not by code quality.

**System design** — Planning the architecture of a whole system: which services, databases, and connections it has and how they handle load.

**Memory working set / L3 / DRAM / cache miss rate** — The data actively in use; the big shared cache; main memory; the fraction of accesses that miss. *(explained fully in "1. The CPU", "The CPU and Memory Hierarchy", and "Diagnosing a Latency Spike" above)*

**Synchronous call** — A call where the caller waits for the answer before continuing (one after another), as opposed to *asynchronous* (doesn't wait).

**Little's Law / RPS** — L = λW: in-progress items = arrival rate × time each spends. *(explained fully in "Key Numbers for Capacity Reasoning" above)* *RPS* = requests per second. 5 calls × 50 ms = 250 ms per request; 1,000 RPS × 0.25 s = 250 requests in progress, so ~250 threads under thread-per-request.

**Will the thread pool size?** — Can the thread pool be big enough for that concurrency?

**Go goroutines / CGo / library** — Go's lightweight tasks. *(explained fully in "3. Threads" above)* *CGo* is Go's mechanism to call code written in C. A *library* is reusable code. *(explained fully in "6. Kernel vs User Space" above)* While a goroutine is inside a blocking C call it ties up a whole OS thread, so lightweight concurrency quietly turns back into thread-per-request.

**Concurrency model** — The overall approach a program uses to handle many tasks at once (threads, event loop, coroutines…).

**32 GB heap / p999** — A heap of 32 gigabytes — a lot for the GC to manage; and the 99.9th-percentile latency. *(explained fully in "11. Garbage Collection" above)*

**Implementation details** — Low-level specifics that (supposedly) don't affect the big design. The section argues these ones do.

**At scale** — When the system handles large volumes of users, data, or requests.

**Margin** — Extra safety allowance beyond the measured value.

**Premature optimization** — Making code more complex for speed before you know it's needed; a famous programming saying calls it "the root of all evil".

**Density (connections per thread)** — How much work you pack into each resource. Non-blocking I/O lets one thread handle many connections; it doesn't make each individual request faster.

</details>

Junior engineers think about computers as "the machine that runs my code." Senior engineers think about latency numbers — they know a DB call costs ~1ms. Principal Engineers think in terms of the **physical constraints** that limit what is possible.

A Principal Engineer sees a system design and immediately asks:
- "What is the memory working set? Will it fit in L3 cache? DRAM? What's the cache miss rate?"
- "This service makes 5 synchronous calls. Each 50ms. Little's Law says it needs 250 concurrent threads at 1,000 RPS. Will the thread pool size?"
- "They're using Go's goroutines but calling a CGo library that blocks the OS thread. Their concurrency model just became thread-per-request."
- "This JVM service has a 32 GB heap. How large are its GC pauses? What's p999 latency?"

**What junior engineers get wrong:** They think OS scheduling, cache behavior, and GC are implementation details that don't affect architecture. They are wrong. These are the constraints that determine whether your architecture works at scale.

**What senior engineers commonly miss:** They know the numbers individually but don't connect them. They know GC pauses exist but don't account for them in timeout budgets. They know context switches cost but still use thread pools with 1,000 threads for I/O workloads.

**What trade-offs matter:**
- Every millisecond of GC pause time must be reflected in your timeout budget (with margin)
- Thread-per-request and blocking I/O are fine at low concurrency — switching to async before you need to is premature optimization
- Non-blocking I/O buys you density (connections per thread), not latency

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review** — A meeting or document where experienced engineers examine a proposed system design and ask probing questions before it is built.

**Thread pool / queued / queue fills** — Fixed worker set; waiting in line; the waiting line reaching its maximum. *(explained fully in "9. I/O" and "Scenario 1" above)*

**GC algorithm / p999 GC pause / timeout to callers** — Which garbage collector is used, how long its rare worst pauses are, and how long callers wait. *(explained fully in "11. Garbage Collection" above)*

**CPU-bound / I/O-bound / "measured (not assumed)"** — Limited by calculation vs by waiting; the review insists on real measurements (e.g. with a profiler) rather than guesses. *(explained fully in "Key Numbers for Capacity Reasoning" and "Common Senior Engineer Mistakes" above)*

**File descriptors / at peak / OS limit** — Open files/sockets; at the busiest time; the per-process cap. *(explained fully in "7. File Descriptors" above)*

**Multi-socket / NUMA-aware** — Servers with several CPU chips, and software arranged so each thread uses memory near its chip. *(explained fully in "12. CPU Scheduling" above)*

**Ratio of blocking I/O waits to compute time** — How long tasks wait compared with how long they calculate — the input to the thread-pool sizing formula. *(explained fully in "Production Considerations" above)*

**Hot path / heap allocation rate / GC overhead** — Per-request code; how many bytes per second of new objects are created; CPU time spent on GC. *(explained fully in "6. Kernel vs User Space", "10. Memory Allocation", and "11. Garbage Collection" above)*

**Downstream callers** — The services that call this one. *(explained fully in "Scenario 2" above)*

**Syscalls batched / eliminated** — Combining many kernel calls into one, or avoiding them. *(explained fully in "5. System Calls" above)*

**CPU at 80% / 90% / 100% utilization** — As a resource gets busier, waiting lines grow sharply rather than gradually: at 50% busy, a new request rarely waits; near 100%, almost every request waits behind others. This is a core result of queueing theory. *(explained fully in "Key Numbers for Capacity Reasoning" above)*
- *Analogy:* a supermarket checkout that's 95% busy has long lines; at 50% busy you walk straight up.

</details>

1. If this service's thread pool is full, what happens to incoming requests? Are they queued? For how long? What happens when the queue fills?
2. What is the GC algorithm in use? What is the expected p999 GC pause? Does our timeout to callers account for it?
3. Is this service CPU-bound or I/O-bound? How was this measured (not assumed)?
4. How many file descriptors does this service use at peak? Have we raised the OS limit?
5. On multi-socket hardware, is this service NUMA-aware? Where is its memory allocated?
6. What is the ratio of blocking I/O waits to compute time? Does the thread pool size reflect it?
7. Does any hot path in this service do heap allocation at high rate? What is the GC overhead?
8. What is the consequence of a 50ms GC pause for downstream callers of this service?
9. Are there any syscalls in the hot path that could be batched or eliminated?
10. What happens to this service's latency when the CPU is at 80% utilization? 90%? 100%?

---

## Visual / Animation Specification

### Animation 1: Cache Hit vs Cache Miss

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Animation specification / frame** — A written plan for an animated diagram; each *frame* is one picture in the sequence.

**CPU core / L1 cache / L2 cache / RAM** — A processing unit and the levels of memory near and far from it. *(explained fully in "Intuition" and "The CPU and Memory Hierarchy" above)*

**Addresses** — The numbers labelling memory locations. *(explained fully in "Learning Objectives" above)*

**Loop iterating array elements sequentially** — Code repeating for each item of an array in order: item 0, then 1, then 2… *(array, iterating explained fully in "1. The CPU" above)*

**Cache hit / cache miss / slow path** — Found in cache vs not found; the long trip down to RAM. *(explained fully in "Latency Cost Table" and "Why This Matters" above)*

**Cache line (64 bytes shown as 8 elements)** — The 64-byte block that moves between RAM and cache. *(explained fully in "1. The CPU" above)* Showing it as 8 elements assumes each element is 8 bytes (e.g. a Java `long`), since 8 × 8 = 64.

**"7 hits = 7 ns"** — After the first miss loads the line, the next 7 elements are already in L1, at about 1 ns each.

**Throughput counter / meter** — An on-screen gauge of work completed per unit time. *(throughput explained fully in "Why This Matters" above)*

**Random address / cold miss penalty** — Jumping to an unrelated location means its line isn't cached (*cold*), so you pay the full trip to RAM (the *penalty*).

**False sharing / cache line bounces** — Two cores fighting over one line, passing it back and forth. *(explained fully in "1. The CPU" above)*

**Plummets** — Drops sharply.

</details>

**Frame 1:** CPU core, L1 cache (empty), L2 cache (empty), RAM labeled with addresses. Show a loop iterating array elements sequentially.

**Frame 2:** First access → L1 miss → L2 miss → RAM fetch (highlight slow path). Cache line loaded (64 bytes shown as 8 elements).

**Frame 3:** Next 7 accesses → L1 hits (fast green path). Throughput counter: "7 hits = 7 ns."

**Frame 4:** Jump to random address → cache miss again. Show the cold miss penalty.

**Frame 5 (False Sharing):** Two cores, each accessing different element of same cache line. Core 0 writes → cache line bounces. Throughput meter plummets.

### Animation 2: Context Switch

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Thread A / Thread B / Core 0** — Two threads and the first core (engineers count from 0). *(explained fully in "Learning Objectives" and "Intuition" above)*

**Register state (`RAX = 42`)** — The current values in the CPU's registers; here register RAX holds the number 42. *(registers explained fully in "1. The CPU" above)*

**`RSP → stack frame`** — The stack-pointer register pointing at the current *stack frame*: the block of stack memory belonging to the currently running function (its local variables, saved registers, return address). *(explained fully in "3. Threads" and "10. Memory Allocation" above)*

**WAITING** — Not eligible to run until something happens. *(explained fully in "9. I/O" above)*

**Timer interrupt / interrupt line** — The clock chip's periodic "stop and check" signal, delivered over a dedicated signal connection to the CPU. *(explained fully in "8. Interrupts" above)*

**PCB (Process Control Block)** — The kernel's saved record of a thread/process. *(explained fully in "4. Context Switching" above)*

**Scheduler** — The OS part choosing which thread runs next. *(explained fully in "Intuition" above)*

**Resumes** — Continues exactly where it left off.

**Timeline / 1–5 µs** — A horizontal time bar; 1 to 5 millionths of a second. *(units explained fully in "The CPU and Memory Hierarchy" above)*

</details>

**Frame 1:** Thread A running on Core 0. Show register state (RAX = 42, RSP → stack frame). Thread B: WAITING.

**Frame 2:** Timer interrupt fires. Arrow from timer → CPU (interrupt line).

**Frame 3:** Kernel saves Thread A's registers to PCB. Stack shown being saved.

**Frame 4:** Scheduler runs, selects Thread B.

**Frame 5:** Kernel restores Thread B's registers. Thread B resumes.

**Frame 6:** Timeline showing total cost: 1–5 µs.

---

## Hands-On Tutorial

### Exercise: Observing Cache Effects in Java

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block walks through every piece of the Java program line by line.

*The big picture*

**Java** — A popular programming language. *(explained fully in "1. The CPU" above)* You write `.java` text files; a compiler turns them into bytecode; the JVM runs it. *(JVM explained fully in "3. Threads" above)*

**What the program does** — It makes a big array of 1,048,576 whole numbers, then adds them all up twice: once going through them in order (sequential), once picking positions at random. It times both and prints the times. The difference shows the cache at work.

*Building blocks of Java syntax*

**Statement and `;`** — A *statement* is one complete instruction in code; in Java each ends with a semicolon `;`, like a full stop ending a sentence.

**Braces `{ }`** — Curly braces group statements into a block, marking where a class or method begins and ends.

**Comments `//`** — Everything after `//` on a line is a note for humans; the computer ignores it. E.g. `// 1M elements` and `// Warm up JIT`.

**Keyword** — A word with a fixed meaning in the language (`public`, `static`, `class`, `for`, `return`…). You can't use keywords as your own names.

**Type** — What kind of value something holds, which decides its size and what you can do with it. Types used here:
- **`int`** — a whole number stored in 4 bytes (32 bits), range about −2.1 billion to +2.1 billion.
- **`long`** — a whole number stored in 8 bytes (64 bits), range about ±9.2 quintillion. Used for sums and nanosecond times, which can exceed `int`'s range.
- **`void`** — "returns nothing".
- **`String`** — a piece of text, like `"hello"`.

**Variable declaration and `=`** — `long sum = 0;` means "create a variable named `sum` of type `long`, and set (*assign*) it to 0". In code `=` means "store this value", not "is equal to".

*The class and its fields*

**`class` / `public class CacheEffectDemo`** — A *class* is a named container for code and data — Java programs are made of classes. `public` means code anywhere may use it. `CacheEffectDemo` is the name the author chose. (By Java's rules, a public class must be in a file of the same name: `CacheEffectDemo.java`.)

**`static`** — Belongs to the class itself, not to individual objects made from the class. That lets the program use `arr`, `SIZE`, and the methods without creating any objects. *(object explained fully in "10. Memory Allocation" above)*

**`final`** — Can be assigned only once, never changed afterwards. `static final int SIZE` is a constant.

**`SIZE = 1024 * 1024`** — `*` means multiply. 1024 × 1024 = 1,048,576, which the comment rounds to "1M elements".

**`int[]` / `new int[SIZE]`** — `int[]` means "array of ints". `new int[SIZE]` creates (*allocates*) on the heap a fresh array with room for `SIZE` ints, all starting at 0. So `arr` is 1,048,576 × 4 bytes = 4 MB of data — larger than L1 and L2, and comparable to or larger than many L3 caches. *(array explained fully in "1. The CPU" above; heap in "10. Memory Allocation")*
- *Note:* because every element is 0, both sums come out as 0. That's fine: the experiment is about *how long* the memory reads take, not the answer.

*The main method*

**Method** — Java's name for a function: a named block of code that can take inputs (*parameters*) and give back a result. *(function explained fully in "1. The CPU" above)*

**`public static void main(String[] args)`** — The special method where every Java program starts. `public` — callable from outside; `static` — belongs to the class; `void` — returns nothing; `main` — the required name; `String[] args` — a parameter: an array of text values holding any extra words typed after the program name on the command line (unused here).

**Calling a method: `sequentialSum();`** — Runs that method. Here the result is thrown away; the point is just to run it once.

**JIT (Just-In-Time compiler) / warm-up** — The JVM starts by interpreting bytecode slowly, watches which methods run often, and then compiles those into fast native CPU instructions while the program is running ("just in time"). Calling each method once first ("warming up") gives the JIT a chance to do this, so the timed runs measure optimized code. (A single warm-up call is a light-touch approach; serious benchmarks use a tool called JMH.)

**`System.nanoTime()`** — A built-in Java method returning the current reading of a high-precision timer, in nanoseconds. The number itself is meaningless; only the *difference* between two readings matters.
- *Example:* `t1 = 1,000,000` and `t2 = 4,500,000` → the code between them took 3,500,000 ns = 3.5 ms.

**`long s1 = sequentialSum();`** — Call the method and store the number it returns in a new variable `s1`.

**`t2 - t1`** — Subtraction: elapsed time of the sequential sum. `t3 - t2` is the elapsed time of the random sum.

**`System.out.printf(...)`** — Prints formatted text to standard output (the terminal). *(stdout explained fully in "7. File Descriptors" above)* The first argument is a *format string* with placeholders that are filled in, in order, by the following arguments:
- **`%d`** — insert a whole number here (*d* for decimal).
- **`%n`** — insert a line break.
- *Example:* `printf("Sequential sum: %d ns (result %d)%n", 3500000, 0)` prints `Sequential sum: 3500000 ns (result 0)`.

**"5–20× faster due to cache prefetching"** — The expected outcome. *Prefetching* is explained below.

*The two summing methods*

**`static long sequentialSum()`** — A method that takes no inputs and returns a `long`.

**`for (int x : arr) sum += x;`** — A *for-each loop*: "for each `int` in `arr`, call it `x`, and run `sum += x`". `+=` means "add to": `sum += x` is shorthand for `sum = sum + x`. This visits elements 0, 1, 2, … in memory order — perfect spatial locality. *(explained fully in "1. The CPU" above)*

**`return sum;`** — End the method and hand back `sum` as its result.

**`java.util.Random rng = new java.util.Random(42);`** — Create a random-number generator object named `rng`. `java.util` is the package (folder of the standard library) where the `Random` class lives. `42` is the *seed*: a starting value that makes the "random" sequence the same on every run, so results are repeatable.

**`for (int i = 0; i < SIZE; i++)`** — A *counting loop* with three parts: start with `i = 0`; keep going while `i < SIZE` ("less than"); after each repetition do `i++` (add 1 to `i`). So the body runs exactly `SIZE` times.

**`arr[rng.nextInt(SIZE)]`** — `rng.nextInt(SIZE)` returns a random whole number from 0 up to `SIZE − 1`. `arr[...]` reads the array element at that position (the *index*). Each read lands somewhere unrelated in the 4 MB array, so it is usually a cache miss.

**`.` (dot)** — "Belongs to / inside of": `System.out.printf` = the `printf` method of the `out` object inside the `System` class; `rng.nextInt` = the `nextInt` method of the `rng` object.

*Why the results differ*

**Hardware prefetcher** — A circuit in the CPU that notices you are reading memory in a regular pattern (e.g. address after address) and starts loading the *next* cache lines before you ask for them. Sequential access lets it hide almost all RAM latency; random access gives it no pattern to follow.
- *Analogy:* a waiter who sees you eating course after course and brings the next one before you ask.

**Cache miss** — The data isn't in cache and must come from RAM (~100 ns). *(explained fully in "Why This Matters" above)* (The random version also does a little extra work generating random numbers, but memory misses dominate.)

</details>

```java
public class CacheEffectDemo {

    static final int SIZE = 1024 * 1024; // 1M elements
    static final int[] arr = new int[SIZE];

    public static void main(String[] args) {
        // Warm up JIT
        sequentialSum();
        randomSum();

        long t1 = System.nanoTime();
        long s1 = sequentialSum();
        long t2 = System.nanoTime();
        long s2 = randomSum();
        long t3 = System.nanoTime();

        System.out.printf("Sequential sum: %d ns (result %d)%n", t2 - t1, s1);
        System.out.printf("Random access:  %d ns (result %d)%n", t3 - t2, s2);
        // Sequential will be 5-20x faster due to cache prefetching
    }

    static long sequentialSum() {
        long sum = 0;
        for (int x : arr) sum += x;
        return sum;
    }

    static long randomSum() {
        long sum = 0;
        java.util.Random rng = new java.util.Random(42);
        for (int i = 0; i < SIZE; i++) sum += arr[rng.nextInt(SIZE)];
        return sum;
    }
}
```

**Expected result:** Sequential is 5–20× faster because the hardware prefetcher loads ahead. Random access pattern defeats the prefetcher — every access is a cache miss.

### Exercise: Observing Context Switch Cost

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Command / command line** — Typing an instruction in a terminal to run a program, often followed by *options* (also called *flags*, usually starting with `-`) and *arguments*. *(terminal explained fully in "7. File Descriptors" above)*

**`perf stat`** — Linux's performance tool, in its "count events while running this program" mode. *(explained fully in "Diagnosing a Latency Spike" above)*

**`-e context-switches,cpu-clock,cache-misses`** — `-e` chooses which *events* to count, separated by commas: number of context switches, CPU time used (`cpu-clock`), and number of cache misses. *(context switch and cache miss explained fully in "4. Context Switching" and "Why This Matters" above)*

**`java MyService`** — The program to measure: start the JVM and run the class named `MyService` (a placeholder for your own service).

**Load-testing** — Sending a large, controlled volume of artificial requests to a service to see how it behaves under pressure.

**Correlate** — Check whether two measurements rise and fall together (here, context-switch rate and p99 latency). *(p99 explained fully in "11. Garbage Collection" above)*

</details>

Use `perf stat -e context-switches,cpu-clock,cache-misses java MyService` while load-testing. Correlate context-switch rate with p99 latency.

### Exercise: Observing GC Pauses

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**bash / shell** — A *shell* is the program inside a terminal that reads the commands you type and runs them; *bash* is one of the most common shells. The ` ```bash ` label marks the code as shell commands.

**`java ... -jar myservice.jar`** — Start the JVM and run the program packaged in the file `myservice.jar`. A *JAR* (Java ARchive) file is a single zip-like file bundling a Java program's compiled code.

**`\` at line end** — Line continuation: "this command continues on the next line". It lets one long command be split for readability.

**`-XX:+UseZGC`** — Use the ZGC garbage collector. *(explained fully in "11. Garbage Collection" above)*

**`-Xms2g -Xmx2g`** — Start the heap at 2 GB and cap it at 2 GB (`g` = gigabytes). Setting both equal avoids the heap resizing while running. *(explained fully in "11. Garbage Collection" above)*

**`-Xlog:gc*:file=gc.log:time,uptime,level,tags`** — Turn on JVM logging in four colon-separated parts: `gc*` — log all garbage-collection-related messages (`*` is a *wildcard* meaning "anything starting with gc"); `file=gc.log` — write them to a file named `gc.log`; `time,uptime,level,tags` — prefix each line with the clock time, the time since the JVM started, the message importance level, and its category tags.

**Log file** — A text file where a program records what it did, line by line. *(explained fully in "Diagnosing a Latency Spike" above)*

**`grep "Pause" gc.log`** — `grep` searches text: print only the lines of `gc.log` containing the word `Pause`.

**`|` (pipe)** — Send the output of the command on the left as input into the command on the right, forming a chain. *(pipe explained fully in "2. Processes" above)*

**`awk '{print $NF}'`** — `awk` is a small text-processing tool that splits each line into fields (words). `$NF` means "the last field" (NF = number of fields). In the ZGC log format, the last word on a pause line is its duration (e.g. `0.045ms`), so this prints just the pause times.

**`sort -n`** — Sort the lines in numeric order (`-n`), smallest first. (It reads the leading number, so `0.045ms` sorts as 0.045.)

**`tail -20`** — Show only the last 20 lines — after sorting, the 20 longest pauses.

**Putting it together** — "Find the pause lines, keep only their durations, sort them, and show the 20 worst." A typical way engineers investigate tail latency.

</details>

```bash
java -XX:+UseZGC \
     -Xms2g -Xmx2g \
     -Xlog:gc*:file=gc.log:time,uptime,level,tags \
     -jar myservice.jar
```

Then: `grep "Pause" gc.log | awk '{print $NF}' | sort -n | tail -20`

---

## Failure Injection Lab

### Lab: Thread Pool Exhaustion

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure injection** — Deliberately causing failures or slowness in a controlled way to see how a system reacts, so you learn before real users are affected.

**Deploy** — Install and start a program somewhere it can run and receive requests.

**HTTP / HTTP service** — *HTTP* (HyperText Transfer Protocol) is the request/response language of the web: a client sends e.g. "GET /orders/123" and the server replies with a status and data. An *HTTP service* answers such requests.

**Thread pool of 10 threads** — Exactly 10 workers. *(thread pool explained fully in "9. I/O" above)*

**Blocking call / slow dependency / simulated** — A call that makes the thread wait; a system you rely on that responds slowly; here faked (*simulated*) rather than real.

**`Thread.sleep(5000)`** — Java method that pauses the current thread for 5,000 milliseconds = 5 seconds, holding its thread the whole time — just like a slow database call would.

**Concurrent requests** — Requests in progress at the same time. *(explained fully in "9. I/O" above)*

**`wrk` / `hey`** — Command-line load-testing tools: they fire many HTTP requests at a service at once and report response times. *(load-testing explained fully in "Exercise: Observing Context Switch Cost" above)*

**Hang** — Appear frozen, giving no response for a while.

**Queue / rejected** — Waiting line for work; refused outright. *(explained fully in "Scenario 1" above)*

**Active threads / queue depth / response time** — How many pool threads are busy; how many requests are waiting in line; how long each request takes to get an answer (its latency).

**Virtual threads / `Executors.newVirtualThreadPerTaskExecutor()`** — Virtual threads are cheap JVM-managed threads. *(explained fully in "3. Threads" above)* An *executor* is Java's object for running tasks on threads; this one starts a brand-new virtual thread for every task, so there's no fixed limit of 10. When a virtual thread sleeps, it's parked and frees its carrier thread.

**I/O-bound workload** — Work dominated by waiting. *(explained fully in "Key Numbers for Capacity Reasoning" above)*

</details>

1. Deploy a simple HTTP service with a thread pool of 10 threads, each making a blocking call to a "slow dependency" (simulated with `Thread.sleep(5000)`).
2. Send 15 concurrent requests with `wrk` or `hey`.
3. **Expected:** first 10 requests hang for 5s. Requests 11–15 either wait in queue or get rejected.
4. **Observe:** active threads, queue depth, response times.
5. **Fix:** switch to virtual threads (`Executors.newVirtualThreadPerTaskExecutor()`), rerun, observe threads 11–15 also complete in 5s without rejection.
6. **Learning:** Thread pools are not the right model for I/O-bound workloads.

---

## Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Conceptual / Architecture / Quantitative** — Three kinds of question: about understanding ideas; about designing systems; about calculating with numbers.

**3 GHz / CPU cycles / 100 ns / cache miss** — 3 billion ticks per second; individual ticks; 100 billionths of a second; data not found in cache. *(explained fully in "Latency Cost Table" above)*

**Allocating objects / GC behaviour** — Creating objects on the heap, and how the garbage collector responds. *(explained fully in "10. Memory Allocation" and "11. Garbage Collection" above)*

**Data structure** — A way of organising data in memory. *(explained fully in "11. Garbage Collection" above)*

**Linked list vs array** — Items scattered with pointers to the next vs items packed side by side. *(explained fully in "1. The CPU" above)*

**Cache-unfriendly** — Causing many cache misses.

**`long[] counters` / `counters[0]`, `counters[1]`** — A Java array of `long` values (8 bytes each) named `counters`; `counters[0]` is its first element, `counters[1]` its second (indexes start at 0). *(long and arrays explained fully in "Exercise: Observing Cache Effects in Java" above)*

**p50 / p999** — Median and 99.9th-percentile latency. *(explained fully in "11. Garbage Collection" above)*

**Diagnose** — Work out the cause of a problem from evidence. *(explained fully in "Diagnosing a Latency Spike" above)*

**WebSocket / concurrent connections** — A *WebSocket* is a long-lived, two-way connection between a browser (or app) and a server, used for chat, live updates, and games. 50,000 concurrent connections = 50,000 kept open at the same time.

**Thread-per-connection vs event-loop** — One OS thread for each connection, or one thread handling many connections via epoll. *(explained fully in "9. I/O" above)*

**Memory cost** — How much RAM each approach needs (e.g. thread stacks × number of threads).

**GC'ing / stop-the-world / timeout** — Running garbage collection; freezing all threads; how long callers wait. *(explained fully in "11. Garbage Collection" above)*

**Database call / RPS / thread pool** — Request to a database; requests per second; fixed worker set. *(explained fully in "Latency Cost Table", "Principal Engineer Perspective", and "9. I/O" above)*

**Little's Law** — Items in system = arrival rate × time in system. *(explained fully in "Key Numbers for Capacity Reasoning" above)*

**`int` elements (4 bytes) / L1 cache lines (64 bytes)** — Whole numbers 4 bytes each; 64-byte blocks moved into the L1 cache. *(explained fully in "Exercise: Observing Cache Effects in Java" and "1. The CPU" above)*

**Sequential iteration** — Going through the array in order. *(explained fully in "1. The CPU" above)*

</details>

**Conceptual:**

1. A CPU core runs at 3 GHz. A memory access takes 100 ns. How many CPU cycles are wasted per cache miss?
2. Why does allocating 1,000 small objects per request cause worse GC behavior than allocating one 1,000-object-equivalent data structure?
3. Explain why a linked list is cache-unfriendly compared to an array, even if they contain the same data.
4. Two threads share a `long[] counters` array where thread 0 updates `counters[0]` and thread 1 updates `counters[1]`. Why might this be slow? How do you fix it?

**Architecture:**

5. A service has p50 latency of 5ms and p999 latency of 500ms. List three computer-systems-level causes and how you would diagnose each.
6. You are designing a new service that needs to handle 50,000 concurrent WebSocket connections. Compare thread-per-connection vs event-loop architectures for this workload. What is the memory cost of each?
7. A Java service is GC'ing every 30 seconds with 200ms stop-the-world pauses. Callers have a 500ms timeout. Is there a problem? What if callers have a 150ms timeout?

**Quantitative:**

8. A service makes one database call per request. The DB takes 10ms. The service also does 5ms of computation. What is the maximum RPS if using a 100-thread pool? (Hint: use Little's Law.)
9. An array has 1 million `int` elements (4 bytes each). How many L1 cache lines (64 bytes each) are needed to store the entire array? If iterating sequentially, how many L1 cache misses do you expect?

---

## Solutions

### Exercise 1

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Scientific notation (10⁹, 10⁻⁹)** — A short way to write huge or tiny numbers using powers of ten. 10⁹ = 1 followed by 9 zeros = 1,000,000,000 (a billion). 10⁻⁹ = 1 divided by a billion = 0.000000001.

**100 ns = 100 × 10⁻⁹ s** — 100 nanoseconds written in seconds. *(ns explained fully in "The CPU and Memory Hierarchy" above)*

**3 GHz = 3 × 10⁹ cycles/s** — 3 billion cycles per second. *(explained fully in "Latency Cost Table" above)* "cycles/s" reads "cycles per second".

**Multiplying units** — Time × rate = count. The 10⁻⁹ and 10⁹ cancel out (multiply to 1), and "seconds × per-second" cancels too, leaving 100 × 3 = 300 cycles.
- *Analogy:* 2 hours × 60 km per hour = 120 km.

**Wasted cycles per cache miss** — Ticks the CPU spends mostly waiting for RAM instead of doing useful work. *(cache miss explained fully in "Why This Matters" above)*

</details>

100 ns × 3 GHz = 100 × 10⁻⁹ s × 3 × 10⁹ cycles/s = **300 cycles wasted per cache miss.**

### Exercise 4

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**`counters[0]` and `counters[1]` "8 bytes apart"** — Neighbouring elements of a `long` array; each `long` is 8 bytes, so they sit right next to each other and nearly always share one 64-byte cache line. *(explained fully in "Exercise: Observing Cache Effects in Java" and "1. The CPU" above)*

**Invalidate / re-fetch** — Mark another core's cached copy out of date; load it again before use. *(explained fully in "1. The CPU" above)*

**False sharing** — Different variables, same cache line, constant bouncing between cores. *(explained fully in "1. The CPU" above)*

**Pad the array / `@Contended`** — Add unused space so each counter has its own cache line, or ask Java to do so. *(explained fully in "1. The CPU" above)*
- *Example:* use `counters[0]` and `counters[8]` instead of `[0]` and `[1]` — 8 longs × 8 bytes = 64 bytes apart.

**Separate `long[]` per thread** — Give each thread its own array, which the JVM will usually place far apart in memory.

**`LongAdder`** — A ready-made Java class (in `java.util.concurrent.atomic`) for a counter updated by many threads. Internally it keeps several padded sub-counters, so threads rarely touch the same cache line, and adds them up when you ask for the total.

</details>

`counters[0]` and `counters[1]` are 8 bytes apart, both within a 64-byte cache line. When thread 0 writes to `counters[0]`, it invalidates the cache line on the other core, causing thread 1 to re-fetch it before writing `counters[1]`. Fix: pad the array — use `@Contended` in Java, or use a separate `long[]` per thread, or use `LongAdder`.

### Exercise 8

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Time per request** — Here the DB wait (10 ms) plus computation (5 ms) = 15 ms during which one thread is busy with the request.

**Little's Law: L = λW** — *L* = average number of requests in the system at once (here, at most the 100 threads); *λ* (the Greek letter "lambda") = arrival rate, i.e. throughput in requests per second; *W* = time each request spends inside (0.015 s). *(explained fully in "Key Numbers for Capacity Reasoning" above)*

**Rearranging: λ = L / W** — Divide both sides by W. 100 ÷ 0.015 ≈ 6,667.

**ms to seconds** — 15 ms = 15 ÷ 1,000 = 0.015 s. *(units explained fully in "The CPU and Memory Hierarchy" above)*

**RPS / max** — Requests per second; the upper limit this thread pool can sustain. *(explained fully in "Principal Engineer Perspective" above)*

</details>

Total time per request = 10ms DB + 5ms compute = 15ms.
By Little's Law: L = λW → λ = L/W = 100 threads / 0.015s = **6,667 RPS max** (for 100 threads).

### Exercise 9

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**1M × 4 bytes = 4 MB** — 1 million `int`s at 4 bytes each = about 4 megabytes. *(int and MB explained fully in "Exercise: Observing Cache Effects in Java" and "The CPU and Memory Hierarchy" above)*

**"1M" can mean two things** — In computing, "1M" sometimes means exactly 1,000,000 and sometimes 2²⁰ = 1,048,576 (the "binary million"). With 1,048,576 ints, the array is 4,194,304 bytes ÷ 64 = exactly 65,536 cache lines; with 1,000,000 ints it's 4,000,000 ÷ 64 = 62,500. The solution uses both versions, which is why both numbers appear — the idea is the same.

**Cache lines = total bytes ÷ 64** — Each 64-byte line holds 64 ÷ 4 = 16 ints. *(cache line explained fully in "1. The CPU" above)*

**"1 miss per 16 ints"** — Going through the array in order, the first int of each line misses (loads the line); the next 15 are hits. So misses ≈ number of ints ÷ 16 = number of cache lines.

**L1 hit / cache miss** — Found in the fastest cache; not found. *(explained fully in "Latency Cost Table" above)* (In reality the hardware prefetcher hides many of these misses. *(explained fully in "Exercise: Observing Cache Effects in Java" above)*)

**`≈`** — Approximately equal. *(explained fully in "Production Considerations" above)*

</details>

1M × 4 bytes = 4 MB. Cache lines = 4 MB / 64 bytes = **65,536 cache lines**. Sequential iteration: after the first access to each cache line (1 miss per 16 ints), subsequent 15 accesses are L1 hits. Total misses ≈ 1M / 16 = **~62,500 cache misses**.

---

## Interview Questions

### Beginner

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. (The "Interview Questions" heading above groups questions by career level: Beginner, Senior, Staff, Principal.)

**Interview question** — A question asked in a job interview to test understanding; these are sorted by the seniority of the role.

**Process vs thread** — A running program with its own private memory, vs a sequence of execution inside a process sharing that memory with sibling threads. *(explained fully in "2. Processes" and "3. Threads" above)*

**Context switch** — Saving one thread's state and loading another's on a core; happens when a thread blocks or its time slice ends. *(explained fully in "4. Context Switching" above)*

**System call** — A program's request to the kernel, e.g. `read`, `write`, `mmap`. *(explained fully in "5. System Calls" above)*

</details>

- What is the difference between a process and a thread?
- What is a context switch? When does it happen?
- What is a system call? Give three examples.

### Senior

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**False sharing / detect / fix** — Threads on different cores bouncing one cache line; detected with tools like `perf` cache-miss counters; fixed with padding. *(explained fully in "1. The CPU" and "Diagnosing a Latency Spike" above)*

**CPU utilization vs throughput** — How busy the CPU is vs how much useful work gets done. High utilization with low throughput means the CPU is busy with overhead (spinning on locks, context switches, GC, cache misses). *(explained fully in "Diagnosing a Latency Spike" and "Why This Matters" above)*

**GC pause** — Garbage-collector freeze of all threads. *(explained fully in "11. Garbage Collection" above)*

**Service-to-service calls** — One service sending requests to another over the network. *(explained fully in "Scenario 2" above)*

**Blocking vs non-blocking I/O** — Wait for data vs don't wait. *(explained fully in "9. I/O" above)*

</details>

- Explain false sharing. How would you detect it and fix it?
- A service has high CPU utilization but low throughput. List possible causes.
- What is a GC pause and how does it affect service-to-service calls?
- Compare blocking I/O and non-blocking I/O. When would you choose each?

### Staff

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Staff engineer** — A level above senior: leads technical work spanning multiple teams. (Principal is typically the next level up.)

**JVM service / p999 / p99** — A Java-based service; 99.9th and 99th percentile latencies. *(explained fully in "3. Threads" and "11. Garbage Collection" above)* A large gap between p99 and p999 points at rare, long events like GC pauses.

**Hypotheses** — Candidate explanations to test. *(explained fully in "Diagnosing a Latency Spike" above)*

**Thread count vs throughput** — More threads than cores can lower throughput through context switches and cache pressure. *(explained fully in "Common Beginner Mistakes" above)*

**NUMA / multi-socket server / database** — Memory attached to specific CPU chips in servers with several chips; a data-storage program. *(explained fully in "12. CPU Scheduling" and "Latency Cost Table" above)*

</details>

- Your JVM service shows p999 latency of 500ms but p99 of 10ms. How do you diagnose this? What are the top 3 hypotheses?
- Explain why increasing thread count can decrease throughput.
- How does NUMA affect a database running on a multi-socket server?

### Principal

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Distributed system** — Many computers cooperating over a network. *(explained fully in "Importance" above)*

**SLO (Service Level Objective)** — A target a team commits to for a service's behaviour, e.g. "p999 latency below 50 ms". *(p999 explained fully in "11. Garbage Collection" above)*

**Call chain** — The sequence of services a request passes through (A calls B, which calls C…). Every hop's delays add up, and the more hops, the more likely one of them is slow.

**G1 GC / max pause time configured to 200ms** — Java's default collector, told to aim for pauses no longer than 200 ms (a goal, not a guarantee). *(explained fully in "11. Garbage Collection" above)* A single such pause is already 4× the 50 ms target.

**Achievable** — Possible to actually meet.

**OS thread limit / 100,000 threads** — The OS caps how many threads can exist; raising it to 100,000 lets you create that many, but each needs stack memory and scheduling. *(explained fully in "3. Threads" and "4. Context Switching" above)*

**Critique / failure modes** — Evaluate the weaknesses; the specific ways the approach would break (memory exhaustion, scheduling overhead, cache thrashing).

**High-frequency event processing / 10 million events/second / `< 1ms p99`** — Handling a huge stream of small messages (events) very fast: 10 million per second, with 99% each completing in under 1 millisecond. At that rate each event gets on average 100 ns of one core's time — about one RAM access. *(units explained fully in "The CPU and Memory Hierarchy" above)*

**Constraints** — The limits that a design must respect. *(physical constraints explained fully in "Principal Engineer Perspective" above)*

</details>

- A distributed system has a p999 latency SLO of 50ms. Every service in the call chain is a JVM service using G1 GC with max pause time configured to 200ms. Is this SLO achievable? Why or why not? What would you change?
- An engineer proposes solving connection handling scalability by increasing the OS thread limit to 100,000 threads. Critique this approach. What are the failure modes?
- You are designing a high-frequency event processing service that must process 10 million events/second with < 1ms p99 latency. What are the computer-systems constraints that govern this design?

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Physical constraints** — Limits set by hardware and physics. *(explained fully in "Principal Engineer Perspective" above)*

**Memory hierarchy: registers → L1 → L2 → L3 → RAM → SSD → disk** — Storage ladder from fastest/smallest to slowest/largest. *(explained fully in "Learning Objectives" and "The CPU and Memory Hierarchy" above)* "3–1000× slower" = each level is between 3 and 1,000 times slower than the one before.

**Cache lines / sequential vs random access / false sharing** — 64-byte blocks of memory; in-order vs scattered reads; threads bouncing a shared line. *(explained fully in "1. The CPU" above)*

**Processes / isolation / threads / concurrency / shared state hazards** — Running programs with private memory; walls between them; workers inside one process; many tasks in progress; the dangers of several threads changing the same data (covered in Chapter 2). *(explained fully in "2. Processes", "3. Threads", and "9. I/O" above)*

**Context switches / cache eviction / voluntary vs involuntary / preemption** — Thread swaps; data pushed out of cache; giving up the core vs having it taken away. *(explained fully in "4. Context Switching" above)*

**System calls / batch / zero-copy** — Kernel requests; doing many in one; avoiding extra data copies. *(explained fully in "5. System Calls" above)*

**Blocking vs non-blocking I/O / event loop** — Waiting vs not waiting; one thread serving many connections. *(explained fully in "9. I/O" above)*

**GC pauses / p99 / p999 / average latency / timeout budgets** — Garbage-collector freezes and how they show up in percentile latencies but not averages; planning timeouts to allow for them. *(explained fully in "11. Garbage Collection" and "Scenario 2" above)*

**CPU scheduling jitter** — Unpredictable delays from the scheduler. *(explained fully in "4. Context Switching" and "12. CPU Scheduling" above)*

</details>

A computer's performance is governed by **physical constraints** that no amount of software cleverness can eliminate:

- **Memory hierarchy:** registers → L1 → L2 → L3 → RAM → SSD → disk, each 3–1000× slower than the previous
- **Cache lines:** 64 bytes of memory move together; sequential access is fast, random is slow, false sharing is invisible
- **Processes** provide isolation; **threads** provide concurrency within a process at the cost of shared state hazards
- **Context switches** cost 1–5 µs and cause cache eviction; they happen both voluntarily (I/O) and involuntarily (preemption)
- **System calls** cost 200–500 ns each; batch where possible, use zero-copy mechanisms
- **Blocking I/O** is simple but scales linearly with threads; **non-blocking I/O** scales connections but forbids blocking in the event loop
- **GC pauses** cause latency spikes at p99/p999 that are invisible to average latency; account for them in timeout budgets
- **CPU scheduling jitter** adds unpredictable latency even when I/O is instant

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**✅** — A tick mark: a checklist of things you should now understand.

**Database call / localhost** — A request to a database. *(explained fully in "Latency Cost Table" above)* *localhost* means "this same computer" — even with no physical network trip, the call still pays syscalls, kernel network-stack processing, context switches, and the database's own work.

**I/O-bound workloads / threads** — Work dominated by waiting; workers. *(explained fully in "Key Numbers for Capacity Reasoning" and "3. Threads" above)*

**Linked list vs array iteration** — Pointer-chasing through scattered memory vs reading packed memory in order. *(explained fully in "1. The CPU" above)*

**Neighbouring array elements on different cores** — The false-sharing situation. *(explained fully in "1. The CPU" above)*

**p999 vs p50** — The rare worst latencies vs the typical one. *(explained fully in "11. Garbage Collection" above)*

**Syscall-heavy hot path / "idle" CPU** — Per-request code making many kernel calls; a CPU that looks underused. *(explained fully in "Why This Matters" and "5. System Calls" above)*

**`read()` on a socket** — The system call that pulls received network data into your program. *(explained fully in "What happens when your web server reads a request from a socket?" above)*

</details>

- ✅ Why a database call takes at minimum ~0.5ms even on localhost
- ✅ Why 1,000 threads is usually worse than 100 threads for I/O-bound workloads
- ✅ Why a linked list iteration is slower than an array iteration of the same data
- ✅ Why two threads on different cores accessing neighboring array elements can be slower than a single thread
- ✅ Why GC pauses appear as p999 spikes but not in p50
- ✅ Why a syscall-heavy hot path is slow even when the CPU is "idle"
- ✅ What happens physically when your code calls `read()` on a socket

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Concurrency vs parallelism** — *Concurrency:* several tasks in progress over the same period (possibly taking turns on one core). *Parallelism:* tasks literally executing at the same instant on different cores. *(concurrency explained fully in "9. I/O" above)*
- *Analogy:* one cook juggling three dishes (concurrency) vs three cooks each making one dish (parallelism).

**Thread / OS level** — A sequence of execution as the operating system sees and manages it. *(explained fully in "3. Threads" above)*

**Shared state** — Data that several threads (or computers) can read and change.

**Race condition** — A bug where the result depends on the unpredictable timing of threads.
- *Example:* two threads each read a counter (5), each add 1, each write 6 — one increment is lost; the answer should be 7.

**Deadlock** — Two or more threads each waiting for a lock the other holds, so none can ever continue.
- *Analogy:* two cars at a narrow bridge, each waiting for the other to back up.

**Java Memory Model** — The official rules defining when a change made by one Java thread is guaranteed to be visible to another thread. Without following them, a thread may see stale values held in caches or reordered by the compiler/CPU.

**Concurrent programming** — Writing programs where multiple threads or tasks run concurrently and must coordinate correctly.

**Distributed computing** — Computing across many machines connected by a network. *(distributed systems explained fully in "Importance" above)*

**Locks / shared memory** — Mechanisms that let threads on one machine coordinate. *(explained fully in "Latency Cost Table" and "2. Processes" above)* Separate machines have neither.

**Unreliable message delivery** — Messages sent over a network can be delayed, duplicated, reordered, or lost, and the sender often can't tell which happened.

</details>

**Chapter 2 — Concurrency & Parallelism** builds directly on this foundation. You now know what a thread is at the OS level — next you'll understand what goes wrong when multiple threads access shared state: race conditions, deadlocks, the Java Memory Model, and why concurrent programming is hard even on a single machine. That understanding is the prerequisite for understanding why distributed computing is *substantially harder* — the same concurrency problems, but now the shared state is across a network with no shared memory, no locks, and unreliable message delivery.
