# Chapter 3 — Network Layers, TCP & UDP

## Difficulty

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson in this curriculum (a *curriculum* is a planned sequence of lessons). This is Chapter 3. Every term is explained again here, so you can read it on its own.

**Intermediate / Advanced** — Difficulty labels. *Intermediate* means you need some basics first; *Advanced* means the ideas go into fine detail that even many working programmers only half know. Don't be discouraged: the boxes like this one explain every term from scratch.

**→ (arrow)** — In "Intermediate → Advanced" the arrow means "moving towards". The chapter starts at intermediate level and ends at advanced level.

</details>

Intermediate → Advanced

## Importance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Computer / machine** — A *computer* is a device that stores information and follows precise instructions to change it. Engineers often say *machine* to mean one computer.
- *Analogy:* a very fast clerk who does exactly what the instruction sheet says.

**Network** — A set of computers connected (by cables, Wi-Fi, fibre optics) so they can send each other messages. The Internet is a giant network made of many smaller networks.
- *Analogy:* a postal system between houses: a letter takes time to arrive and sometimes gets lost.

**Packet** — A small chunk of data sent over a network. Big messages are cut into many packets, each travelling separately, like a long letter split across many envelopes.
- *Example:* loading a web page may take hundreds of packets.

**Protocol** — A written-down set of rules two computers follow so they understand each other, just like human etiquette for a phone call ("Hello?" - "Hi, it's Sam" - ...). *Example:* HTTP is the protocol web browsers use.

**Layer** — One level in a stack of responsibilities. Each layer does one job and relies on the layer below it, the way a letter writer does not need to know how trucks and planes deliver mail. Networking is built from layers, and this chapter is about those layers.

**TCP (Transmission Control Protocol)** — The most widely used set of rules for sending data reliably over a network: it makes sure everything arrives, in order, or tells you it failed. This whole chapter is about TCP, its cousin UDP, and the layers around them.

**Service** — A program that other programs call to get something done, for example "the payments service" or "the user-profile service". A *service* runs on a computer and waits for requests.

**Distributed system** — A system made of many computers cooperating over a network so they look like one service. Netflix, Google Search and your bank's app are distributed systems.
- *Why it matters:* the chapter says "every distributed system concept travels over a network", so networks are the foundation.

**Timeout** — A limit on how long you wait for an answer before giving up. *Example:* "if the other service has not replied in 2 seconds, assume something is wrong."

**Retry** — Trying a failed operation again, hoping the problem was temporary (like redialling a busy phone number).

**Circuit breaker** — A safety switch in software. If calls to some service keep failing, the breaker "opens" and stops calling it for a while instead of piling on more load. It is named after the electrical device that cuts power when there is a fault.

**Connection** — An open, agreed communication channel between two programs, like a phone call that stays connected while you talk (as opposed to shouting single messages across a street).

**Connection pool** — A set of connections opened in advance and shared, so each request borrows one instead of opening a fresh connection (which is slow). *Analogy:* a taxi rank with waiting taxis versus building a new taxi for every passenger.

**Service discovery** — The way one service finds the current network address of another (services move around, so you can't hard-code addresses). *Analogy:* a phone directory that is always kept up to date.

**Load balancing** — Spreading incoming requests across several identical servers so none is overwhelmed. *Analogy:* supermarket checkouts: a person at the door directs shoppers to the shortest queue.

**Network behaviour** — How the network actually acts in real life: messages take time, arrive late, arrive out of order, or vanish. Timeouts, retries, circuit breakers and the rest exist because of this.

**Packet travels from one service to another** — Sending a message between two programs means cutting it into packets, passing them through several layers on the sending computer, across cables and routers, and back up through the layers on the receiving computer. Later sections show every step.

</details>

**Must Know** — Every distributed systems concept in this curriculum travels over a network. Timeouts, retries, circuit breakers, connection pools, service discovery, load balancing — all are responses to network behaviour. You cannot reason about why distributed systems fail the way they do without understanding what TCP actually guarantees, what it doesn't, and what happens at each layer when a packet travels from one service to another.

## Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prerequisite** — Something you should already understand before starting. Here, earlier chapters.

**Chapter 1 — Computer Systems** — The chapter about how one computer works inside. Terms from it that this chapter uses:

**Process** — A running program, with its own private memory. *Example:* each open browser window or each server application is at least one process.

**File descriptor** — A small whole number (like 3, 4, 7) the operating system hands your program as a "ticket" for something it has opened: a file, a network connection, a pipe. To read or write, the program says "read from ticket 7".
- *Example:* a network connection is just another ticket number to your program.

**Syscall (system call)** — A request from a program to the operating system's core (the *kernel*) to do something privileged, such as "send these bytes over the network" or "open this file". Programs are not allowed to touch hardware directly, so they ask politely through syscalls.

**Kernel** — The central, most trusted part of the operating system. It manages memory, the CPU, disks and the network on behalf of all programs.

**Blocking I/O** — *I/O* means input/output (reading from or writing to a file, disk or network). *Blocking* means the program stops and waits until the operation finishes. *Analogy:* standing at the counter until your coffee is ready, unable to do anything else.

**Chapter 2 — Concurrency & Parallelism** — The chapter about doing many things at once. *Concurrency* means juggling several tasks so they overlap in time; *parallelism* means literally running several at the same instant on different CPU cores. The note says it is "why we need coordination across machines": when many computers work together they need rules to agree on things, which is what networks and protocols provide.

**Machines** — Plural of *machine* (computer). *Across machines* means between several separate computers.

</details>

Chapter 1 — Computer Systems (processes, file descriptors, syscalls, blocking I/O)
Chapter 2 — Concurrency & Parallelism (why we need coordination across machines)

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Learning objective** — A statement of what you will be able to do after finishing the chapter. It is the chapter's checklist.

**OSI model** — "Open Systems Interconnection": a famous seven-layer diagram that describes the jobs of a network, from cables at the bottom to applications at the top. It is mostly used as a teaching vocabulary.

**TCP/IP model** — The simpler four-layer model that real Internet software follows. Named after its two most important protocols, TCP and IP.

**IP (Internet Protocol)** — The protocol that gives every computer an address and moves packets between them, one best-effort hop at a time.

**Addressing** — Giving every device a unique address so messages know where to go (like a street address).

**Routing** — Deciding which direction to send a packet next, so it gets closer to its destination. *Analogy:* a road signpost at each junction.

**Fragmentation** — Cutting a packet that is too large for a link into smaller pieces, which are put back together at the destination.

**Three-way handshake** — The three messages TCP exchanges to open a connection (like "Hello?" - "Hello, I hear you" - "Great, I hear you too").

**Kernel** — The core of the operating system, which does the real TCP work. *(explained fully in "Prerequisites" above)*

**Sequence numbers / ACKs** — TCP numbers every byte it sends. An *ACK* (acknowledgement) is the receiver's "I got everything up to number N".

**Retransmission** — Sending a piece of data again because it was not acknowledged.

**Flow control** — Stopping a fast sender from drowning a slow receiver.

**Congestion control** — Stopping senders from overloading the network itself (like drivers slowing in traffic).

**Connection teardown** — The orderly closing of a connection when finished.

**TIME_WAIT** — A waiting state a closed connection stays in for a while, for safety. Explained later.

**RST** — A "reset": an abrupt "this connection is dead, stop" message.

**Half-open connection** — A connection that one side believes is open while the other side is gone.

**Connection pool exhaustion** — Every connection in the pool is in use, so new requests have to wait or fail.

**Failure modes** — The specific ways something can go wrong ("modes" = types).

**UDP** — A simpler protocol than TCP with no promises: you just send packets and hope.

**QUIC** — A newer protocol (built on UDP) designed to fix TCP's weaknesses; used by HTTP/3.

**Distributed systems failure modes** — The ways systems made of many networked computers fail; this chapter ties them back to TCP behaviour.

**Internals** — How a thing works inside, not just how to use it.

</details>

By the end of this chapter you will be able to:

1. Describe the OSI and TCP/IP models and explain what each layer does and why the layering exists.
2. Explain what happens at the IP layer: addressing, routing, fragmentation.
3. Describe the TCP three-way handshake step by step — what happens in the kernel at each step.
4. Explain TCP's reliability mechanisms: sequence numbers, ACKs, retransmission, flow control, congestion control.
5. Explain what happens during TCP connection teardown and why TIME_WAIT exists.
6. Describe common TCP failure modes: RST, half-open connections, connection pool exhaustion.
7. Explain why UDP exists and when it is the right choice.
8. Describe QUIC and why it was built.
9. Use the knowledge of TCP internals to reason about distributed systems failure modes.

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**RPC (Remote Procedure Call)** — Calling a function that actually runs on another computer, as if it were local. *Example:* your checkout code calls `charge(card)` and the work happens on the payment server.

**REST** — A popular style of building web services where you use plain web requests (GET to read, POST to create) on URLs like `/users/42`.

**gRPC** — A modern, efficient RPC system from Google that sends compact binary messages over HTTP/2.

**Database query** — A question sent to a database ("give me user 42"). A database is a program dedicated to storing and finding data.

**Service timed out / connection refused / RST packet** — *Timed out* = no answer came before the waiting limit. *Connection refused* = the other computer answered "nobody is listening on that port", which on TCP is a RST packet (a reset message). The chapter says these everyday phrases are really TCP behaviours.

**Connection pool exhausted** — See "Importance" above: all pooled connections are busy.

**Concurrent requests** — Requests being handled at the same time. *Example:* 500 people clicking "buy" in the same second.

**Downstream** — A service that your service calls. *Healthy* means working normally.

**Dropping requests** — Throwing requests away without answering them, usually because there is no capacity.

**Thread** — One independent line of execution inside a program. A program with 100 threads can be doing 100 things in progress at once (taking turns on CPU cores).

**Network partition** — A failure where parts of a network can no longer talk to each other even though every computer is still running. From each side it just looks like the other side went silent.

**Kafka** — A widely used system for passing streams of messages between services.

**Long-polling** — The client asks "anything new?" and the server holds the request open until there is something (or a time limit), instead of the client reconnecting again and again. **Short connections** — connections opened for one quick exchange then closed.

**Trivia vs design questions** — Trivia = facts you could look up; the chapter says these are questions you need to answer when designing and running systems.

**Reliable (systems)** — Keep working correctly despite faults.

</details>

Every remote procedure call — whether REST, gRPC, or a database query — travels over TCP. When engineers say "the service timed out," they are describing a TCP-level phenomenon. When they say "connection refused," that is a TCP RST packet. When they say "connection pool exhausted," they are describing the cost of TCP connection establishment multiplied by the number of concurrent requests.

A Principal Engineer who understands TCP can answer:
- Why does a service under load start dropping requests even when the downstream is healthy?
- Why does a timeout not guarantee the downstream did not process the request?
- Why does adding more threads sometimes make connection pool exhaustion worse, not better?
- Why does a network partition not look like a clean failure — it looks like a timeout?
- Why does Kafka use long-polling instead of short connections?
- Why does gRPC outperform REST under high concurrency?

These are not trivia questions. They are the questions you need to answer to design and operate reliable distributed systems.

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Medium / shared medium** — The physical or logical thing messages travel through (cable, radio waves, the Internet). *Shared* means many conversations use it at the same time, which can cause crowding.

**Unreliable** — Messages may be lost, delayed, duplicated or reordered. It does not mean "broken", just "no promises".

**Byte stream** — A continuous flow of bytes (a *byte* is one small unit of data, a number from 0 to 255, e.g. one letter of English text) with no built-in marks showing where one message ends. *Analogy:* water through a pipe, not separate bottles.

**Ordered / bidirectional** — *Ordered*: bytes come out in the same order they went in. *Bidirectional*: both sides can send at once, like a phone call.

**Acknowledgement (ACK)** — A receipt: "I received it". **Retransmission** — resending data when no receipt came. **Flow control** — stopping a fast sender from overwhelming a slow receiver. *(All explained in "Learning Objectives" above.)*

**Raw medium / guarantees** — *Raw* = with nothing added. *Guarantee* = a promise. UDP gives you the raw network with no promises; TCP adds promises on top.

**Cost** — Each promise costs something: waiting time, extra messages, memory. This is the central lesson of the chapter ("there is no free reliability").

</details>

> **The network is an unreliable, shared medium. TCP is a protocol that builds a reliable, ordered, bidirectional byte stream on top of it — using acknowledgements, retransmission, and flow control. UDP offers the raw medium with no guarantees. Every reliability mechanism in TCP has a cost. Understanding those costs explains why distributed systems behave as they do.**

---

## Intuition

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Analogy used here** — Sending a book chapter by chapter via the postal service. It is only an analogy; the sections below tell you which real thing each part stands for.

**Envelope** — One piece of mail, standing for one network packet (see "Importance").

**Sequence number** — A running number written on each envelope so the receiver can put them in order and spot missing ones. *(TCP numbers bytes rather than envelopes; explained in the TCP section.)*

**Handshake** — A short exchange at the start where both sides confirm they can hear each other. Like "Can you hear me?" "Yes, can you hear me?" "Yes!" before a serious phone conversation.

**Buffer** — A temporary holding area in memory. Here, the recipient keeps chapter 4 aside until chapter 3 arrives. *Analogy:* a tray where you put pages that arrived early.

**Congestion / congestion control** — *Congestion* = too much traffic for the network (like a traffic jam). *Congestion control* = the sender slowing down when it senses it. *Sending rate* = how much data per second.

**Gracefully** — In an orderly, polite way: both sides say goodbye and agree the conversation is over.

**IP layer** — The part that handles addresses and delivery, like the postal service itself. **UDP** — "raw postal service with no extra checking". **TCP** — the numbering-confirmation-resend scheme built on top. *(Each explained fully in the Core Concepts.)*

</details>

Imagine sending a book chapter by chapter through the postal service.

**Without TCP (UDP-like):** You put each chapter in an envelope and send it. The postal service might lose envelope 3. Chapter 4 might arrive before chapter 2. Some envelopes might arrive twice. The recipient gets whatever arrives, in whatever order.

**With TCP:** Before you start, you and the recipient exchange letters confirming you can communicate (the handshake). Every envelope you send has a sequence number. The recipient sends you a confirmation ("I got chapters 1 and 2, send 3 next"). If you don't receive confirmation for chapter 3 within a few minutes, you send it again. The recipient holds chapter 4 in a buffer until chapter 3 arrives, so it can hand you chapters in order. If the postal service is overwhelmed, you slow your sending rate (congestion control). When you're done, you exchange final letters to close the conversation gracefully.

The postal service is the IP layer. The envelope-numbering, confirmation, and retransmission scheme is TCP. The raw postal service without any of that overhead is UDP.

---

## Visual Explanation

### The OSI Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Diagram boxes** — The drawing uses box-drawing characters (┌ ─ │) to form a table; read it row by row. Each row is one layer, numbered 1 (bottom, physical) to 7 (top, closest to the user).

**Protocol** — A shared set of rules. *(See "Importance".)*

**Application layer (7)** — Where programs' own languages live:
- **HTTP** — the protocol web browsers and many services use (requests like "GET /users/42").
- **DNS (Domain Name System)** — the Internet's phone book: turns names like `example.com` into numeric addresses.
- **SMTP** — the protocol for sending email between mail servers.
- **gRPC** — see "Why This Matters".

**Presentation layer (6)** — Concerned with how data is represented.
- **Encoding** — Turning information into bytes in an agreed format.
- **Encryption** — Scrambling data so only the intended reader can read it.
- **TLS (Transport Layer Security)** — The encryption system behind the padlock in your browser (HTTPS).

**Session layer (5)** — Managing long conversations. The chapter says real systems mostly let TCP or the application handle this.

**Transport layer (4)** — Delivers data between two *programs* (not just two computers). **TCP** and **UDP** live here. **Port** — a number that picks the right program on a computer (like an apartment number in a building). **End-to-end** — between the two ends, ignoring the middle. **Reliability** — making sure data arrives.

**Network layer (3)** — Gets packets across multiple networks using **IP** (addresses) — this is "routing".

**Data Link layer (2)** — Gets a frame from one device to the *next device* on the same local link.
- **Ethernet** — the standard wired local network technology. **Wi-Fi** — wireless equivalent.
- **Hop** — one step from one device to the next on the path.
- **MAC address** — a unique hardware address of a network card (like `aa:bb:cc:dd:ee:ff`).

**Physical layer (1)** — The actual signals: cables, radio waves, electricity, or light in fibre.

**"Conceptually" / "mostly absorbed"** — The model is a thinking aid; real systems do not always match its boxes.

</details>

```
┌─────┬──────────────────┬──────────────────────────────────────────────────┐
│ OSI │ Name             │ What it does                                     │
│  7  │ Application      │ HTTP, DNS, SMTP, gRPC, your protocol             │
│  6  │ Presentation     │ Encoding, encryption (TLS lives here conceptually)│
│  5  │ Session          │ Session management (mostly absorbed by TCP/app)  │
│  4  │ Transport        │ TCP, UDP — end-to-end delivery, ports, reliability│
│  3  │ Network          │ IP — addressing, routing across networks          │
│  2  │ Data Link        │ Ethernet, Wi-Fi — hop-to-hop delivery, MAC addrs │
│  1  │ Physical         │ Cables, radio waves, electrical signals           │
└─────┴──────────────────┴──────────────────────────────────────────────────┘
```

### The TCP/IP Model (what engineers actually use)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**TCP/IP model** — The four-layer version used in practice: Application, Transport, Internet, Link.

**Equivalent** — Which OSI layer numbers the same job maps to. *Application = 5, 6, 7* means the top three OSI layers are merged into one.

**ICMP (Internet Control Message Protocol)** — A helper protocol for network diagnostics and error messages (what `ping` uses).

**ARP (Address Resolution Protocol)** — Finds the hardware (MAC) address that goes with an IP address on the local network.

**IPv4 / IPv6** — Version 4 and version 6 of IP (different address sizes). **IP**, **TCP**, **UDP**, **QUIC**, **Ethernet**, **Wi-Fi**, **MAC**, **HTTP**, **DNS**, **TLS**, **gRPC** — as in the OSI block above. *(explained fully in "The OSI Model" above)* **Kafka proto** — Kafka's own protocol for talking to its servers (it is a custom application-layer protocol).

**Layering** — Splitting a big problem into stacked layers, each solving one narrow problem and exposing a simple interface (a set of rules for how to use it) to the layer above.
- *Example:* you can swap Ethernet for Wi-Fi and TCP never notices; you can swap TCP for QUIC and HTTP never notices.
- **Modularity** — building from interchangeable parts, like Lego bricks.

</details>

```
┌──────────────────┬─────────────────────────────────────────────────────┐
│ TCP/IP Layer     │ OSI Equivalent │ Protocols                          │
├──────────────────┼────────────────┼────────────────────────────────────┤
│ Application      │ 5, 6, 7        │ HTTP, DNS, TLS, gRPC, Kafka proto  │
│ Transport        │ 4              │ TCP, UDP, QUIC                      │
│ Internet         │ 3              │ IP (IPv4, IPv6), ICMP, ARP         │
│ Link             │ 1, 2           │ Ethernet, Wi-Fi, MAC               │
└──────────────────┴────────────────┴────────────────────────────────────┘
```

**Why layering?** Each layer solves a specific, well-defined problem and exposes a clean interface to the layer above. This allows you to replace Ethernet with Wi-Fi without changing TCP. Replace TCP with QUIC without changing HTTP. Replace HTTP with gRPC without changing IP routing. Layering creates modularity.

### The Journey of a Packet: One Service Calling Another

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Service A / Service B** — Two programs on two different computers; A calls B. **10.0.0.1 / 10.0.0.2** — their **IP addresses** (four numbers 0-255 separated by dots; explained in IPv4 Addressing).

**Wrapping / encapsulation** — As data goes down the layers, each layer puts it inside its own "envelope" with a label (a *header*) on the outside. *Analogy:* a letter inside an envelope inside a bigger mail sack.
- **Header** — the label attached at the front with addressing and control info. **Payload** — the contents inside.

**HTTP GET /users/42** — A web request: "GET" means "fetch", `/users/42` is the thing wanted (user number 42).

**TCP segment** — The TCP-sized piece of data with a TCP header. **src port / dst port** — *source* and *destination* port numbers; 54321 is a temporary number picked by the sender and 8080 is the number the receiving server listens on.

**IP packet** — The unit IP moves, with the source and destination IP addresses.

**Ethernet frame** — The unit on a local link, with source and destination MAC addresses.

**Physical signals** — Electricity in copper cable or flashes of light (*photons*) in glass fibre.

**Switch / router** — A *switch* connects devices in one local network, forwarding frames by MAC address; a *router* connects different networks and forwards packets by IP address. **Interface** — one network connection point on a device (`eth0` is a typical name). **Forward** — send onward.

**NIC (Network Interface Card)** — The hardware that connects a computer to the network cable or Wi-Fi.

**Unwrapped** — The receiver removes the layers in reverse order. **Listener** — a program waiting for incoming connections on a port. **Handler** — the part of the web server's code that processes a given request. **Web server** — a program that answers web requests.

</details>

```
Service A (10.0.0.1)                           Service B (10.0.0.2)
─────────────────────                          ─────────────────────

Application: HTTP GET /users/42
      ↓
Transport:   Wrap in TCP segment (src port 54321, dst port 8080)
      ↓
Network:     Wrap in IP packet (src 10.0.0.1, dst 10.0.0.2)
      ↓
Link:        Wrap in Ethernet frame (src MAC, dst MAC)
      ↓
Physical:    Electrical signals on cable / photons in fiber
      ↓
[Switch / Router: reads dst IP, forwards to correct interface]
      ↓
Physical:    Signals arrive at Service B's NIC
      ↓
Link:        Ethernet frame unwrapped, MAC checked
      ↓
Network:     IP packet unwrapped, dst IP = me, pass up
      ↓
Transport:   TCP segment unwrapped, dst port 8080, deliver to listener
      ↓
Application: HTTP request delivered to the web server handler
```

---

## Core Concepts

### 1. The IP Layer

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**IP (Internet Protocol)** — The rules for addressing and sending packets from one computer to another across many connected networks.

**Best-effort / unreliable delivery** — IP tries, but promises nothing: a packet may be lost, duplicated, delayed or arrive out of order, and nobody is notified. *Analogy:* dropping a letter in a mailbox without tracking.

**Source / destination** — Where a packet comes from and where it is going.

**Router** — A device that receives packets and decides where to send them next. Packets usually pass through many routers; **intermediate** means "in the middle of the path".

</details>

**IP (Internet Protocol)** provides unreliable, best-effort delivery of packets from source to destination — across any number of intermediate routers.

#### IPv4 Addressing

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Bit** — The smallest piece of data: 0 or 1. **32-bit number** — a number written with 32 such bits.

**IPv4 address** — A 32-bit number that identifies a device on a network, written as four **octets** (an octet = 8 bits = a number from 0 to 255) separated by dots, like `192.168.1.100`.

**Address space / 2³²** — The total count of addresses possible. `2³²` means 2 multiplied by itself 32 times = 4,294,967,296, "~4.3 billion". The `~` means "approximately". It sounds like a lot but the world ran out of spare ones.

**Private addresses (RFC 1918)** — Ranges reserved for home and company internal networks, e.g. `10.x.x.x`, `172.16-31.x.x`, `192.168.x.x`. They are *not routable on the internet*: Internet routers will not forward them. **RFC (Request For Comments)** — a numbered public document defining an Internet standard; RFC 1918 defines these private ranges.

**Slash notation `/8`, `/12`, `/16`, `/24`** — A shorthand for how many of the first bits of the address identify the network. `10.0.0.0/8` means the first 8 bits (the first octet) are fixed, so it covers `10.0.0.0` to `10.255.255.255`.

**Loopback / localhost (`127.0.0.0/8`)** — Addresses that always point back to your own computer. `127.0.0.1` = "me", used to test programs without a network.

**Link-local (`169.254.0.0/16`) / APIPA / DHCP** — *DHCP (Dynamic Host Configuration Protocol)* is the service that automatically hands out IP addresses when you connect. If it fails, many systems give themselves a `169.254.x.x` address (**APIPA**, Automatic Private IP Addressing) that only works on the local link.

**Public / globally routable** — Addresses usable on the open Internet.

**CIDR (Classless Inter-Domain Routing)** — The `/N` notation for describing a block of addresses (a **subnet** = a smaller network carved out of a bigger one). The **network prefix** is the first N bits (shared by all addresses in the block); the remaining bits identify devices.
- *Example:* `10.0.0.0/24` = first 24 bits are fixed, leaving 8 bits (256 combinations): `10.0.0.0` to `10.0.0.255`.
- **Usable: 254** — the first address names the network itself and the last (`.255`) is the **broadcast** address ("send to everybody on this subnet"), so two of 256 cannot be given to devices.
- **Prefix length / subnet mask** — The `/24` is the prefix length; the **subnet mask** `255.255.255.0` is the same idea written as four octets (the 1-bits mark the network part).
- `/16` gives 2¹⁶ − 2 = 65,534 usable addresses. (`2¹⁶ = 65,536`.)
- The `–` between addresses means "through".

</details>

An IPv4 address is a 32-bit number, written as four octets: `192.168.1.100`. Total address space: 2³² = ~4.3 billion addresses.

**Key address ranges:**
- `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` — private (RFC 1918), not routable on the internet
- `127.0.0.0/8` — loopback (localhost)
- `169.254.0.0/16` — link-local (APIPA, used when DHCP fails)
- Everything else — public, globally routable

**CIDR (Classless Inter-Domain Routing):** Notation for subnets. `10.0.0.0/24` means the first 24 bits are the network prefix — addresses `10.0.0.0` through `10.0.0.255` (256 addresses, 254 usable). The `/N` is the **prefix length** (subnet mask).

```
10.0.0.0/24:
  Network:   10.0.0.0
  Broadcast: 10.0.0.255
  Usable:    10.0.0.1 – 10.0.0.254  (254 addresses)
  Subnet mask: 255.255.255.0

10.0.0.0/16:
  Usable: 10.0.0.1 – 10.0.255.254  (65,534 addresses)
```

#### IPv6

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**IPv6** — The newer version of IP with 128-bit addresses (four times as many bits as IPv4's 32, which gives vastly more addresses).

**Hex digits** — *Hexadecimal* is counting in base 16 using 0-9 and a-f. Each hex digit stands for 4 bits. An IPv6 address is eight groups of four hex digits separated by colons; `::` stands for a run of zeros left out to shorten it.
- *Example:* `2001:0db8:85a3::8a2e:0370:7334`.

**2¹²⁸** — 2 multiplied by itself 128 times, about 3.4×10³⁸: unimaginably many.

**Exhaustion** — Running out. IPv4 addresses ran out.

**NAT (Network Address Translation)** — A trick where a router lets many devices with private addresses share one public address by rewriting addresses on packets as they pass (explained fully in the NAT block below). It worked around the shortage but has downsides.

**Peer-to-peer** — Two ordinary computers talking directly to each other with no central server.

**Service discovery** — Finding another service's address. *(See "Importance" earlier.)* **Globally unique** — no two devices in the world share it.

**Transition complexity** — The effort of moving from IPv4 to IPv6, since both must coexist for years.

</details>

128-bit addresses, written as eight groups of 4 hex digits: `2001:0db8:85a3::8a2e:0370:7334`. Total space: 2¹²⁸ — enough for every grain of sand on Earth to have trillions of addresses.

**Why IPv6 matters for distributed systems:** IPv4 exhaustion drove NAT (Network Address Translation), which breaks peer-to-peer connectivity and complicates service discovery. IPv6 gives every device a globally unique address, simplifying networking at the cost of transition complexity.

#### IP Routing

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Routing table** — A router's list of rules: "packets for *this* range of addresses go out *that* interface, via *that* next router".

**Columns in the table:** **Destination** — the address range (a CIDR block). **Gateway** — the next router to hand the packet to (the *next hop*). **Interface** — which of its network connections to send the packet out of (`eth0` and `eth1` are typical Linux names for Ethernet connections).

**Direct delivery** — If the destination is on a network the router is directly attached to, it sends straight to the device.

**Default route (`0.0.0.0/0`)** — The "everything else" rule: "if nothing more specific matches, send it to my provider". `/0` means zero bits must match, so everything matches.

**ISP (Internet Service Provider)** — The company that connects you to the Internet.

**Longest prefix match** — If several rules match, pick the one with the longest prefix (the most specific). `10.0.1.50` fits both `10.0.1.0/24` and `0.0.0.0/0`; `/24` is longer so it wins. *Analogy:* a specific street sign beats "everything else: highway".

**TTL (Time To Live)** — A counter in each IP packet (starting at, say, 64) that every router lowers by 1. When it hits 0 the packet is discarded. This stops packets circling forever in a **routing loop**. **Field** — a named slot in a header. **Decrement** — subtract 1.

**ICMP "Time Exceeded"** — The error message the router sends back when it discards a packet because TTL ran out.

**traceroute** — A command-line tool that sends packets with TTL = 1, 2, 3... so each router in turn replies "time exceeded", revealing the path.

</details>

A **router** receives a packet and decides which interface to forward it out of, based on its **routing table**:

```
Destination     Gateway          Interface
10.0.1.0/24     10.0.0.1         eth0     (local subnet: direct delivery)
10.0.2.0/24     10.0.0.254       eth0     (next hop: forward to router)
0.0.0.0/0       203.0.113.1      eth1     (default route: send to ISP)
```

**Longest prefix match:** the router picks the most specific matching route. `10.0.1.50` matches `10.0.1.0/24` (more specific) rather than `0.0.0.0/0` (default).

**TTL (Time To Live):** Each IP packet carries a TTL field (starts at 64 or 128). Each router decrements it by 1. When TTL hits 0, the router drops the packet and sends an ICMP "Time Exceeded" back. This prevents infinite routing loops. `traceroute` exploits TTL to map network paths.

#### ARP — Address Resolution Protocol

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**MAC address** — A hardware address (six pairs of hex digits like `aa:bb:cc:dd:ee:ff`) burned into a network card, used on the local network. IP addresses say *where* in the world; MAC addresses say *which device* on this local link.

**Frame** — The data unit on a local link, wrapping an IP packet.

**ARP** — The protocol answering "I know the IP address; what's the MAC?" **Next hop** — the next device on the path.

**Broadcast vs unicast** — *Broadcast* = sent to everyone on the local network. *Unicast* = sent to one device. The ARP request shouts to everyone; only the owner replies directly.

**ARP cache** — A memory of recent answers so the question isn't repeated. **Cache** — a quick-access store of recent results.

**ARP cache poisoning / spoofing** — Putting a false or stale entry into the cache, so traffic goes to the wrong device. *Spoofing* = pretending to be someone else; done deliberately it is an attack. **Stale** — out of date.

</details>

IP routing gives you the destination IP. But to actually send the frame on Ethernet, you need the **MAC address** of the next hop.

```
ARP request (broadcast): "Who has IP 10.0.0.2? Tell 10.0.0.1"
ARP reply   (unicast):   "10.0.0.2 is at MAC aa:bb:cc:dd:ee:ff"
```

ARP results are cached (ARP cache, typically 20 minutes). Cache poisoning (malicious or accidental stale entries) can cause traffic to be sent to the wrong host — an ARP spoofing attack.

#### NAT — Network Address Translation

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**NAT** — Lets many private-address devices share a single public IP. The **NAT device** (usually your home or office router) keeps a **translation table** that records which internal address and port maps to which external port.
- *Example:* `10.0.0.1:54321` becomes `203.0.113.1:10001` as it leaves; replies to `…:10001` are rewritten back and forwarded to `10.0.0.1:54321`. The `host:port` notation combines an IP address and port with a colon.

**Port forwarding** — A manual NAT rule: "traffic arriving at public port 8080 goes to this internal machine".

**Inbound / outbound** — *Inbound* connections come in from outside; *outbound* go out from inside. NAT allows outbound easily but blocks unrequested inbound.

**Load balancer** — A device or program that spreads requests across servers. **Kubernetes cluster IP** — Kubernetes is a popular system for running many programs across many machines; a *cluster IP* is a virtual address inside it that is translated (NAT-style) to real program addresses.

**Idle connection / timeout** — An *idle* connection has no data flowing. NAT devices delete table entries that have been idle for a while (say 30 minutes), after which packets are silently dropped, a classic cause of "connection dropped after 30 minutes". **Long-lived connection** — one kept open for hours. *Silent drop* — no error, no message.

</details>

NAT allows many private-IP devices to share a single public IP. The NAT device (router) maintains a translation table:

```
Internal              External (NAT maps to)
10.0.0.1:54321  ───▶  203.0.113.1:10001   ─▶ Server 5.5.5.5:80
10.0.0.2:54322  ───▶  203.0.113.1:10002   ─▶ Server 5.5.5.5:80
```

Responses from `5.5.5.5:80` to `203.0.113.1:10001` are rewritten to `10.0.0.1:54321` and forwarded.

**NAT's impact on distributed systems:**
- Breaks IP-level peer-to-peer (no inbound connections to private IPs without port forwarding)
- Load balancers and Kubernetes cluster IPs often work via NAT
- NAT entries have timeouts — idle connections can have their NAT mapping removed, causing silent drops (the source of many mysterious "connection dropped after 30 minutes" bugs in long-lived TCP connections)

#### Ports

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Port** — A 16-bit number (so 0 to 65,535, since 2¹⁶ = 65,536 values) that picks out which program on a computer should receive the data. *Analogy:* the IP address is the building, the port is the apartment number.

**Process / service on a host** — A *host* is any computer on a network. See "Prerequisites" for process.

**Well-known ports (0-1023)** — Standardised numbers: HTTP = 80, HTTPS (HTTP over TLS) = 443, SSH (secure remote login) = 22, DNS = 53. Using them needs **root** (the all-powerful administrator account on Unix-like systems such as Linux and macOS).

**Registered ports (1024-49151)** — Used by well-known software: Kafka 9092, Redis 6379 (a very fast in-memory data store), PostgreSQL 5432 (a popular database).

**Ephemeral (dynamic) ports (49152-65535)** — Temporary port numbers the operating system chooses for the *client* side of each outgoing connection ("ephemeral" = short-lived). **Socket** — the operating system's handle for one end of a connection (more in section 9).

**5-tuple** — The five values `(protocol, source IP, source port, destination IP, destination port)` that uniquely identify one connection. Many clients can connect to the same server port because their 5-tuples differ in source IP or port.

**Ephemeral port exhaustion** — A machine making lots of outgoing connections to one destination can use up all its usable temporary ports (~28K: roughly 28,000 by default on Linux). New connections then fail. Fixes: widen the allowed range via the setting `ip_local_port_range`, reuse connections (**connection pooling**), or spread over several destination IPs. **Proxy** — a program that makes requests on behalf of others.

</details>

A **port** is a 16-bit number (0–65535) that identifies a specific process or service on a host.

- **0–1023:** Well-known ports (HTTP=80, HTTPS=443, SSH=22, DNS=53). Require root on Unix.
- **1024–49151:** Registered ports (Kafka=9092, Redis=6379, PostgreSQL=5432).
- **49152–65535:** Ephemeral (dynamic) ports — assigned by the OS to client-side sockets.

A **socket** is identified by the 5-tuple: `(protocol, src_IP, src_port, dst_IP, dst_port)`. This is what makes it possible for many clients to simultaneously connect to the same server port — each connection has a different source IP or source port, giving a unique 5-tuple.

**Ephemeral port exhaustion:** A server under high load making many outbound connections (e.g., a proxy) can exhaust the ~28K ephemeral ports to a given destination IP. Fix: increase `ip_local_port_range`, use connection pooling to reuse sockets, distribute across multiple destination IPs.

---

### 2. TCP — The Reliable Stream

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**TCP (Transmission Control Protocol)** — The protocol that turns an unreliable network into a dependable, ordered, two-way stream of bytes.

**Reliable delivery** — Every byte arrives, or you are told it failed.

**Ordered delivery** — Bytes arrive in the sequence sent. **Bidirectional** — Both sides can send at once.

**Flow-controlled / congestion-controlled** — The sender holds back so as not to overwhelm the receiver or the network. *(Explained in sections 5 and 6.)*

**Byte stream / message boundaries** — TCP does not remember where one "message" ended. If you send 100 bytes then 50 bytes, the receiver may read 150 bytes in any chunks. So your program must add **framing** — a rule to mark where each message starts and ends, e.g. a length number up front or a special delimiter character.

**Real-time delivery guarantees** — A promise that data arrives within a fixed time. TCP can't promise that, since lost data must be re-sent, taking longer.

**Multicast** — Sending one message to many receivers at once; TCP connections are strictly one-to-one.

</details>

TCP (Transmission Control Protocol) provides:
- **Reliable delivery:** every byte eventually arrives or an error is reported
- **Ordered delivery:** bytes arrive in the order sent
- **Bidirectional:** both sides can send simultaneously
- **Flow-controlled:** sender doesn't overwhelm receiver
- **Congestion-controlled:** sender doesn't overwhelm the network

**TCP does NOT provide:**
- Message boundaries (it is a byte stream — you must add your own framing)
- Real-time delivery guarantees (there are retransmissions)
- Multicast (one-to-many)

#### The TCP Segment

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Segment** — The unit of data TCP sends: a **header** (control information, 20-60 bytes) followed by the **payload** (the actual data). **Byte** = 8 bits.

**The diagram** — The numbers 0-31 along the top count the 32 bits in each row; each box shows the field that uses those bits.

**Source / Destination Port** — Which program sent it and which should receive it.

**Sequence Number / Acknowledgement Number** — Counters used for ordering and receipts (next block).

**Data Offset** — How long the header is. **Reserve(d)** — bits kept for future use.

**Flags** — Single-bit on/off switches in the header that say what kind of segment this is:
- **SYN** (synchronize) — "let's open a connection and agree starting numbers".
- **ACK** — "the acknowledgement number is valid".
- **FIN** (finish) — "I have no more data to send"; a polite goodbye.
- **RST** (reset) — "abort immediately".
- **PSH** (push) — "deliver this to the application now; don't hold it".
- CWR, ECE — used for congestion signalling; URG — marks urgent data. These are rarely used.

**Window Size** — How many more bytes the receiver is willing to accept (flow control; see section 5).

**Checksum** — A small number computed from the data, used to detect accidental corruption: the receiver recomputes it and drops the segment if it doesn't match.

**Urgent Pointer** — Marks where urgent data ends; almost never used.

</details>

A TCP segment consists of a header (20–60 bytes) + payload:

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
├─────────────────────────┬─────────────────────────────────────────┤
│      Source Port        │         Destination Port                │
├─────────────────────────┴─────────────────────────────────────────┤
│                    Sequence Number                                │
├───────────────────────────────────────────────────────────────────┤
│                 Acknowledgement Number                            │
├─────────┬───────┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬───────────────────────────┤
│Data Off │Reserve│C│E│U│A│P│R│S│F│   Window Size                 │
│         │       │W│C│R│C│S│S│Y│I│                               │
│         │       │R│E│G│K│H│T│N│N│                               │
├─────────────────┴─┴─┴─┴─┴─┴─┴─┴─┴───────────────────────────────┤
│             Checksum           │         Urgent Pointer           │
└───────────────────────────────────────────────────────────────────┘

Key flags:
  SYN: synchronize (open connection, exchange initial sequence numbers)
  ACK: acknowledgement number is valid
  FIN: sender has finished sending data (graceful close)
  RST: reset — abort connection immediately
  PSH: push data to application immediately (don't buffer)
```

#### Sequence Numbers and ACKs

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Sequence number** — TCP gives every byte in the stream a number. The sequence number in a segment is the number of the *first* byte in its payload.

**Acknowledgement number** — "I have received everything below this number; send me this byte next."
- *Example from the chapter:* Client sends `SEQ=100`, "Hello" (5 bytes), which occupy 100-104. Server replies `ACK=105`: "next I need byte 105". Client sends `SEQ=105`, " World" (6 bytes, 105-110); Server replies `ACK=111`.

**ISN (Initial Sequence Number)** — The number a connection starts counting from. It is random (a **32-bit** value, so between 0 and about 4.3 billion) rather than 0, so leftover delayed segments from an *older* connection between the same two programs can't be mistaken for new data.
- **Duplicate segments** — copies of a segment that were delayed in the network and arrive late.

</details>

Every byte in a TCP stream is numbered. The **sequence number** in a segment's header is the byte number of the first byte in its payload. The **acknowledgement number** is "I have received all bytes up to this number, I'm ready for the next."

```
Client sends: SEQ=100, data="Hello" (5 bytes)
  → bytes 100, 101, 102, 103, 104 are "Hello"

Server replies: ACK=105
  → "I received bytes up to 104. Send me byte 105 next."

Client sends: SEQ=105, data=" World" (6 bytes)
  → bytes 105, 106, 107, 108, 109, 110

Server replies: ACK=111
```

**Initial Sequence Number (ISN):** TCP sequence numbers don't start at 0. The ISN is a random 32-bit number chosen at connection start. This prevents old duplicate segments from a previous connection being confused with the current connection.

---

### 3. The TCP Three-Way Handshake

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Handshake** — A short exchange to set up a connection. The TCP **three-way handshake** needs three messages:
1. **SYN** — the client says "I'd like to connect; my starting number is x."
2. **SYN-ACK** — the server says "OK, mine is y, and I got your x."
3. **ACK** — the client says "I got your y." Now both sides know the other can hear them.
- **`SEQ=x`, `ACK=x+1`** — notation for the sequence number and acknowledgement number. The ACK is x+1 because the SYN itself counts as one "byte".

**Client / server** — The *client* starts the conversation (e.g. your browser); the *server* waits for requests.

**State** — Which stage of its life a connection is in: **SYN_SENT** (client has sent SYN), **SYN_RECEIVED** (server got a SYN, replied), **ESTABLISHED** (fully open; data can flow).

**Half-open connection** — Here: the server has recorded the client's SYN but the handshake isn't finished yet. **SYN backlog queue** — the kernel's waiting list of such unfinished connections. **Accept queue** — the waiting list of *finished* connections that the application hasn't yet picked up.

**`accept()`** — The syscall a server program uses to take the next finished connection off the accept queue. **Listening application** — a server program that has said "I'm ready for connections on this port".

**RTT (Round Trip Time)** — The time for a message to go to the other side and the answer to come back. The handshake costs 1 RTT. **Same datacenter** — a datacenter is a building full of servers; inside one, RTT is tiny (~0.5 ms). **ms (millisecond)** — one thousandth of a second. **Cross-region (US ↔ Europe)** — between far-apart datacenters, ~80 ms RTT (light in fibre takes time over such distance). `~` means approximately; `↔` means "both ways".

**Connection pooling / amortize** — Open connections once and reuse them. *Amortize* = spread a one-time cost over many uses.

**Why not two steps?** In two steps the server would never learn that the client received the server's number y, so the server couldn't be sure its messages reach the client.

**Kernel / SYN-ACK retransmission timer** — The kernel keeps a stopwatch: if the final ACK doesn't arrive, it resends SYN-ACK.

**Kernel steps (code-style text in the section):**
- `net.ipv4.tcp_max_syn_backlog` — a Linux kernel setting (written `section.subsection.name`) controlling the SYN queue's size.
- `backlog` parameter to `listen()` — the maximum accept queue size the program requests; **`listen()`** — the syscall that says "start accepting connections".
- **Promotes to full socket / wakes any thread blocked in `accept()`** — A *thread* sleeping in `accept()` is woken as soon as a finished connection is ready. **Returns new file descriptor** — a ticket number for the new connection (see "Prerequisites" earlier in this file).

**SYN flood attack** — A denial-of-service (**DoS**: making a service unusable) attack: send floods of SYN messages from **spoofed** (fake) source addresses so the server fills its waiting list with connections that will never finish. **Mitigation** — a defence. **SYN cookies** — instead of remembering each SYN, the server encodes the needed information cryptographically (using secret maths) into its reply number; it only creates state when a valid ACK comes back with it.

</details>

Before any data is exchanged, TCP requires a **three-way handshake** to establish the connection:

```
Client                                       Server
  │                                            │
  │─────── SYN (SEQ=x) ───────────────────────▶│  Client picks random ISN x
  │        [SYN_SENT]                          │  Server: [SYN_RECEIVED]
  │                                            │
  │◀────── SYN-ACK (SEQ=y, ACK=x+1) ──────────│  Server picks random ISN y
  │                                            │  Acknowledges client's SYN (ACK=x+1)
  │                                            │
  │─────── ACK (ACK=y+1) ─────────────────────▶│  Client acknowledges server's SYN
  │        [ESTABLISHED]                       │  [ESTABLISHED]
  │                                            │
  │═══════ Data can now flow ══════════════════│
```

**Step 1 — SYN:** Client picks a random ISN `x` and sends a segment with SYN flag set and SEQ=x. Client enters `SYN_SENT` state.

**Step 2 — SYN-ACK:** Server receives SYN, picks its own ISN `y`, sends SYN-ACK with SEQ=y, ACK=x+1 (acknowledging the client's SYN). Server enters `SYN_RECEIVED` state. The server's kernel allocates a **half-open connection** (placed on the **SYN backlog queue**).

**Step 3 — ACK:** Client receives SYN-ACK, sends ACK=y+1. Both sides enter `ESTABLISHED`. The kernel moves the connection from the SYN queue to the **accept queue**. The listening application's `accept()` syscall picks it up.

**Why three steps and not two?** You need both sides to confirm each other's ISNs. With only two steps (SYN + SYN-ACK), the client knows the server received its SYN, but the server doesn't know the client received its SYN-ACK (and thus doesn't know the client-to-server direction is reliable). The third ACK confirms the server's SYN was received.

**Cost of the handshake:**
```
Time = 1 RTT (one round trip)
In the same datacenter: ~0.5 ms RTT → 0.5 ms per new connection
Cross-region (US ↔ Europe): ~80 ms RTT → 80 ms per new connection
```

This is why **connection pooling** is essential: amortize the 1 RTT handshake across many requests.

#### What Happens in the Kernel

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Kernel** — the core of the operating system doing the TCP work for your program. *(explained in "Prerequisites" above)*

**Partial connection entry** — A small record the kernel keeps for a connection not yet fully open.

**Arrows `→`** — Read as "then". The text lists, in order, what the kernel does at each event.

</details>

```
Server kernel during connection establishment:

SYN arrives:
  → kernel creates partial connection entry
  → adds to SYN backlog (size: net.ipv4.tcp_max_syn_backlog)
  → sends SYN-ACK
  → starts SYN-ACK retransmission timer

ACK arrives:
  → kernel finds the partial entry
  → promotes to full socket, adds to accept queue (size: backlog param to listen())
  → wakes any thread blocked in accept()

Application calls accept():
  → removes connection from accept queue
  → returns new file descriptor for the established socket
```

**SYN flood attack:** Attacker sends many SYNs with spoofed source IPs. Server allocates half-open connections until SYN backlog fills. Legitimate SYNs are dropped — denial of service. Mitigation: **SYN cookies** — instead of storing state, the server encodes connection info in the ISN cryptographically. The ACK returns the cookie; only then does the server allocate state.

---

### 4. TCP Reliability: Retransmission

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Acknowledgement (ACK)** — A receipt for data received. TCP resends anything not acknowledged in time.

**RTO (Retransmission Timeout)** — How long the sender waits for an ACK before sending the data again.

**RTT** — Round-trip time, the time from sending until the ACK returns.

**Exponentially weighted moving average** — A way to keep a running average where recent measurements count more than old ones. The formulas:
- `SRTT` (smoothed RTT) = `(1 - α) × SRTT + α × RTT_sample`. With α (alpha) = 1/8, each new measurement (the *sample*) nudges the average by one eighth. `×` means multiply; **α, β** are small constants ("weights").
- `RTTVAR` (RTT variance) measures how much the RTT jumps around: `|SRTT - RTT_sample|` is the absolute difference (bars `| |` mean "ignore the sign").
- `RTO = SRTT + 4 × RTTVAR` — wait the typical round trip plus a safety margin that grows with jitter. "min 1 second" means never go below 1 s.

**Exponential backoff** — After each failed attempt, double the wait (1 s, 2 s, 4 s ...) up to a maximum. **`tcp_retries2 = 15`** — a Linux setting: after 15 retransmissions TCP gives up and reports an error to the application. *Why:* resending right away on a congested network makes it worse; waiting longer lets it recover.

**Fast retransmit** — Waiting for RTO (1+ s) is slow, so TCP uses a shortcut. If the receiver is missing segment 2 but receives 3, 4, 5, it keeps sending `ACK=2` again ("still waiting for 2"). These repeated ACKs are **duplicate ACKs**. After **3 duplicate ACKs** the sender resends segment 2 at once.
- **In-order / out-of-order** — arrived in the right sequence or not.

**SACK (Selective Acknowledgement)** — An extension letting the receiver list the pieces it *does* have ("I have 1, 3, 4, 5 but not 2") so the sender resends only the hole. Without it, TCP may resend everything after the gap (**go-back-N**). **Negotiated during the handshake** — both sides agree to use it when connecting. **On by default** — enabled unless you turn it off. **OS (operating system)** — e.g. Linux, Windows.

*Note:* Linux's minimum RTO is actually 200 ms in practice (the chapter's "min 1 second" is the value in the original standard).

</details>

TCP guarantees delivery by requiring acknowledgements for every byte. If an ACK isn't received within the **RTO (Retransmission Timeout)**, TCP retransmits the segment.

#### RTO Calculation

TCP measures **RTT (Round Trip Time)** for each ACK received and uses an exponentially weighted moving average:

```
SRTT (smoothed RTT) = (1 - α) × SRTT + α × RTT_sample   (α = 1/8)
RTTVAR (RTT variance) = (1 - β) × RTTVAR + β × |SRTT - RTT_sample|   (β = 1/4)
RTO = SRTT + 4 × RTTVAR   (min 1 second)
```

On retransmission, RTO **doubles** (exponential backoff) up to a maximum (~60–120 seconds). After enough retransmissions (default: `tcp_retries2 = 15`), TCP gives up and delivers an error to the application.

**Why exponential backoff?** If the network is congested, retransmitting immediately would make it worse. Backoff gives the network time to recover.

#### Fast Retransmit

Waiting for RTO (1+ seconds) is slow. **Fast retransmit** uses duplicate ACKs as a signal:

```
Sender sends: 1, 2, 3, 4, 5
Segment 2 is lost
Receiver gets 1 → ACK=2
Receiver gets 3 → ACK=2 (duplicate: still waiting for 2)
Receiver gets 4 → ACK=2 (duplicate)
Receiver gets 5 → ACK=2 (duplicate)

3 duplicate ACKs → sender retransmits segment 2 immediately (without waiting for RTO)
```

Three duplicate ACKs trigger fast retransmit. This is much faster than waiting for RTO.

#### Selective ACK (SACK)

With basic ACKs, a gap in reception forces retransmission of everything from the gap onward (go-back-N). SACK allows the receiver to say "I have 1, 3, 4, 5 but not 2" — the sender retransmits only the missing segment. SACK is negotiated during the handshake and is on by default on modern OSes.

---

### 5. Flow Control — Receive Window

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Flow control** — A mechanism so a fast sender cannot overwhelm a slow receiver. *Analogy:* a person feeding items to a worker who says "wait, I'm full".

**Receive window (rwnd)** — The amount of free space the receiver advertises in each ACK: how many bytes the sender may send before receiving another ACK.

**In-flight** — Data sent but not yet acknowledged, "on the wire".

**Receive buffer** — Memory the kernel uses to hold arrived data until the application reads it. Sizes use **KB (kilobyte, ~1,000 bytes; 1 KB here)** and **MB (megabyte, ~1 million bytes)**. In the example: buffer 1 MB, 200 KB unread, so `rwnd = 800 KB`; after the app reads 400 KB, the window grows back up to the 1 MB cap.

**`net.core.rmem_max`** — A Linux setting capping receive buffer size.

**Zero window** — The receiver's buffer is full, so rwnd = 0: the sender must stop. It sends periodic **window probes** (tiny segments) to ask whether space has reopened.

**Backpressure** — A slow consumer pushing back on a fast producer so the system doesn't overload. TCP gives you this automatically.

**Buffer sizing / OOM** — Too small a buffer throttles the sender needlessly; too big wastes memory. **OOM (Out Of Memory)** — the machine runs out of RAM; the process is killed or fails. **Auto-tunes** — Linux adjusts sizes itself (`net.ipv4.tcp_moderate_rcvbuf`).

</details>

The **receive window** (rwnd) prevents a fast sender from overwhelming a slow receiver.

Every TCP ACK includes the receiver's current receive window size — how many bytes the sender may have in-flight (sent but not yet ACKed) at any time.

```
Receiver's kernel:
  receive buffer = 1 MB (net.core.rmem_max)
  currently buffered = 200 KB (not yet read by application)
  available = 800 KB

  ACK includes: rwnd = 800 KB
  → sender may have at most 800 KB in-flight

Application reads 400 KB from buffer:
  available = 1,200 KB (but capped at 1 MB)
  ACK includes: rwnd = 1 MB (window opens)
```

**Zero window:** If the receiver's buffer fills (application too slow), rwnd=0. The sender stops sending. It sends periodic **window probes** to check if the window has reopened. This is a natural backpressure mechanism — if your service can't process data fast enough, TCP throttles the sender.

**Receive buffer sizing:** Too small → sender is artificially throttled even with bandwidth available. Too large → OOM under many connections. Linux auto-tunes receive buffers (`net.ipv4.tcp_moderate_rcvbuf`).

---

### 6. Congestion Control

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Congestion control** — Stops senders from putting more data into the network than it can carry (flow control protects the *receiver*; congestion control protects the *network* in between).

**Congestion window (cwnd)** — A second limit, kept by the sender, on bytes in flight, based on its guess of network capacity. **`Effective window = min(rwnd, cwnd)`** — send no more than the *smaller* of the two limits (`min` = minimum).

**MSS (Maximum Segment Size)** — The largest payload in one TCP segment, typically 1,460 bytes on IPv4 Ethernet. cwnd is counted in MSS units.

**Slow start** — A new connection begins with a tiny window (1 MSS) and **doubles** it every RTT (1, 2, 4, 8...). Despite the name, that is exponential (ever faster) growth; "slow" just means it starts small. **`ssthresh` (slow start threshold)** — the window size at which growth switches to the cautious mode.
- *Note:* modern Linux starts at 10 MSS ("initial window"), not 1.

**Congestion avoidance** — Past ssthresh, grow *additively*: about 1 MSS per RTT (a straight-line increase). The formula `cwnd += MSS²/cwnd` per ACK adds up to ~1 MSS per round trip. `+=` means "increase by".

**Packet loss** — A packet that never arrives, usually because a router's queue overflowed — the signal TCP reads as congestion.

**Reno / CUBIC** — Two congestion-control algorithms (named recipes). On 3 duplicate ACKs, **Reno** halves the window (`cwnd/2`); **CUBIC** (the Linux default) cuts to 70% (`× 0.7`) then regrows along a cubic curve. On a **timeout** (worse sign), the window resets to 1 MSS and slow start begins again.

**Sawtooth** — The jagged up-and-down graph of throughput: grows, loses a packet, drops, grows again. **Throughput** — data actually delivered per second.

**BBR (Bottleneck Bandwidth and RTT)** — A newer algorithm from Google that measures the available bandwidth and RTT directly rather than reacting to loss. **Bandwidth** — the maximum data rate of a link. **Bandwidth-delay product** — see section 12. *Loss-based* means "slows down only when packets are lost".

**Correlated latency spike** — Many services getting slow simultaneously for the same cause. **Latency** — time delay for an operation. If the network drops packets, all connections on the path slow down together.

</details>

Flow control prevents receiver overflow. **Congestion control** prevents network overflow — preventing the sender from pumping more data into the network than it can handle.

TCP maintains a **congestion window** (cwnd) — a separate limit on how many bytes can be in-flight, based on inferred network capacity.

```
Effective window = min(rwnd, cwnd)
```

#### Slow Start

Connection begins with cwnd = 1 MSS (Maximum Segment Size, typically 1,460 bytes with IPv4 Ethernet). For every ACK received, cwnd increases by 1 MSS:

```
RTT 1: cwnd=1, send 1 segment, receive 1 ACK
RTT 2: cwnd=2, send 2 segments, receive 2 ACKs
RTT 3: cwnd=4 (doubles)
RTT 4: cwnd=8
...
```

Cwnd grows **exponentially** until it reaches `ssthresh` (slow start threshold — initially large, effectively disabled).

**This is called "slow start" but it's actually exponential growth.** The name refers to starting slow (cwnd=1) rather than immediately using full bandwidth.

#### Congestion Avoidance

Once cwnd reaches ssthresh, the growth becomes **additive** (linear):
- For every ACK: cwnd += MSS²/cwnd (approximately 1 MSS per RTT)

This phase explores bandwidth more cautiously.

#### Congestion Events

**Packet loss (3 duplicate ACKs — mild congestion):**
```
TCP Reno:     ssthresh = cwnd/2, cwnd = ssthresh (halve and continue)
TCP CUBIC:    ssthresh = cwnd × 0.7, cwnd = ssthresh, then cubic growth
```

**Timeout (severe congestion):**
```
ssthresh = cwnd/2
cwnd = 1 MSS (restart slow start from 1)
```

The result: TCP throughput over time looks like a sawtooth wave — growing, then backing off on loss, growing again.

```
cwnd
  │            ╱\         ╱\
  │          ╱   \      ╱   \
  │        ╱     drop ╱     drop
  │      ╱           ╱
  │    ╱           ╱
  │  ╱           ╱
  └─────────────────────────── time
     (slow start)→(congestion avoidance)→(loss detected, cwnd reset)
```

**Modern congestion control (BBR — Bottleneck Bandwidth and RTT):** Rather than reacting to loss (loss-based), BBR actively measures bandwidth and RTT to find the optimal sending rate. Used by Google and others. Achieves higher throughput on high-bandwidth-delay-product links (long-distance, satellite).

**Why this matters for distributed systems:** TCP congestion control means that if your network experiences packet loss, ALL TCP connections through that path back off simultaneously. This can cause a correlated latency spike across many services at once — a common production mystery ("all our services slowed down at the same time").

---

### 7. TCP Connection Teardown

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Teardown** — Closing a connection. TCP uses a **four-way handshake**: each side separately says FIN ("I'm done sending") and the other ACKs it.

**Active close / passive close** — The side that closes first is the *active* closer (client in the drawing); the other side is *passive*.

**States** — FIN_WAIT_1, FIN_WAIT_2 (active side waiting for the other's ACK and then FIN), CLOSE_WAIT (passive side received FIN, may still send data), LAST_ACK (passive side waiting for its final ACK), TIME_WAIT, CLOSED.

**`SEQ=u`, `ACK=u+1`** — Sequence and acknowledgement numbers as before; `u` and `v` are the two sides' numbers.

**TIME_WAIT** — After closing, the active side lingers for **2×MSL** (twice the **Maximum Segment Lifetime**, the longest a segment can survive in the network; 60-240 s as stated). Two reasons:
1. The last ACK might get lost; if the other side re-sends its FIN, the closer must still be around to answer.
2. Old, delayed segments from this connection must die off before the same 5-tuple is reused, otherwise they might be confused with a new connection's data. (**TTL-limited** = packets die after a limited time/hops.)
- *Note:* on Linux TIME_WAIT is fixed at 60 seconds.

**Short-lived connections / HTTP/1.0 / keep-alive** — *Short-lived* connections handle one exchange then close. *HTTP/1.0* is an old web protocol version that closed the connection after every request. *Keep-alive* (HTTP) keeps the connection open for reuse. Without it a server collects thousands of sockets in TIME_WAIT, using kernel memory and port numbers.

**`SO_REUSEADDR`** — A socket option that allows a server to bind to its port even if old TIME_WAIT sockets exist. **`tcp_tw_reuse`** — a Linux setting letting new *outgoing* connections reuse TIME_WAIT sockets (it checks **timestamps** to be safe). **Churn** — a high rate of opening and closing.

</details>

A TCP connection is terminated with a **four-way handshake**:

```
Active Close (Client)                        Passive Close (Server)
      │                                            │
      │─────── FIN (SEQ=u) ───────────────────────▶│
      │        [FIN_WAIT_1]                         │  [CLOSE_WAIT]
      │                                            │
      │◀────── ACK (ACK=u+1) ──────────────────────│
      │        [FIN_WAIT_2]                         │  (Server can still send data)
      │                                            │
      │◀────── FIN (SEQ=v) ────────────────────────│
      │                                            │  [LAST_ACK]
      │                                            │
      │─────── ACK (ACK=v+1) ─────────────────────▶│
      │        [TIME_WAIT]                          │  [CLOSED]
      │
      │ (waits 2×MSL = 60–240 seconds)
      │        [CLOSED]
```

**Why TIME_WAIT?**

TIME_WAIT lasts 2×MSL (Maximum Segment Lifetime, typically 30–120 seconds, so TIME_WAIT = 60–240 seconds). Two reasons:

1. **The final ACK may be lost.** If the server's FIN is not ACKed, it will retransmit. The client in TIME_WAIT will resend its ACK. If the client closed immediately, it couldn't respond, and the server would never fully close.

2. **Old duplicate segments.** Stale segments from this connection could be delayed in the network. TIME_WAIT ensures they expire (TTL-limited) before a new connection with the same 5-tuple is allowed. Without TIME_WAIT, a new connection could receive old data from a previous connection.

**TIME_WAIT in production:** A server that handles many short-lived connections (HTTP/1.0 without keep-alive) will accumulate thousands of sockets in TIME_WAIT. These consume OS resources (kernel memory per socket, port numbers). Solutions:
- `SO_REUSEADDR`: allows binding to a port even if it has TIME_WAIT sockets (safe — different 5-tuples)
- `tcp_tw_reuse`: reuse TIME_WAIT sockets for new connections (client-side, with timestamp check)
- HTTP keep-alive / connection pooling: reduce connection churn

---

### 8. TCP Failure Modes Engineers Encounter

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure mode** — A particular way a system can break. This section lists the common TCP ones.

</details>

#### RST (Reset)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**RST segment** — An abrupt "this connection is invalid, drop it" message with no goodbye. The receiver closes at once and discards data in flight.

**When it is sent:**
- The application calls **`close()`** (the syscall that closes a connection) while unread data is still waiting in the receive buffer, or sets **`SO_LINGER`** (a socket option controlling what `close` does with unsent data) to 0.
- A **firewall** (a gatekeeper that filters network traffic) or load balancer drops a connection it thinks is stale.
- The server process dies; its operating system resets all its connections.
- A packet arrives for a port nobody listens on, so the OS replies with RST (shown as *connection refused*).
- A NAT mapping expired (see the NAT block).

**`Connection reset by peer` / `ECONNRESET`** — The text of the error your program sees: *peer* = the other side; `ECONNRESET` is its error code. **IOException** — Java's name for an input/output error. **Idempotent / safe retry** — an operation you can repeat without bad effects.

</details>

A **RST segment** abruptly terminates a TCP connection — no graceful FIN exchange. The receiving end immediately closes the socket; in-flight data is discarded.

**When RSTs are sent:**
- Application calls `close()` with data still in the receive buffer (`SO_LINGER` with linger=0)
- Firewall or load balancer decides the connection is stale and kills it
- Server process dies and the OS sends RST for all its connections
- Packet arrives for a port that has no listener: OS sends RST
- NAT mapping expired: new packet arrives, NAT has no mapping → RST

**From the application:** RST appears as a `Connection reset by peer` IOException or `ECONNRESET` error. The connection is gone. The application must handle this — reconnect, retry the request if safe, or report the error.

#### Half-Open Connections

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Half-open connection** — One side crashed without saying goodbye; the other side still thinks the connection is alive.

**ESTABLISHED** — a fully open connection. The diagram shows the client thinking so while the server restarted and forgot everything; the client's next send gets an RST.

**TCP keep-alive** — Tiny probe packets sent on idle connections to check the peer is alive. Settings: **`SO_KEEPALIVE`** (turn it on), **`tcp_keepalive_time`** (idle seconds before probing; default 2 hours = 7,200 s), **`tcp_keepalive_intvl`** (75 s between probes), **`tcp_keepalive_probes`** (9 probes). After 9 × 75 s with no reply, the connection is declared dead.

**Heartbeat (PING/PONG)** — A message your own application sends regularly ("are you there?" / "yes") to detect dead peers sooner. **WebSocket** — a protocol keeping a two-way connection open between browser and server for live updates; **gRPC streams** and **database connections** are other long-lived connections.

</details>

A **half-open connection** exists when one side has crashed without sending FIN or RST, and the other side doesn't know.

```
Client ─── ESTABLISHED ─── Server
             (server crashes — no FIN sent)

Client:  thinks connection is ESTABLISHED
Server:  doesn't exist anymore (restarted, no memory of connection)

Client sends data → Server replies with RST
  → connection finally detected as broken

How long until client tries to send? → Could be hours (keep-alive disabled)
```

**TCP keep-alive** sends periodic probes to detect half-open connections:
- `SO_KEEPALIVE` + `tcp_keepalive_time` (default: 2 hours!) + `tcp_keepalive_intvl` (75s) + `tcp_keepalive_probes` (9 probes)
- After 9 × 75 seconds of no response: connection declared dead

**2 hours is too long for most services.** Application-level heartbeats (PING/PONG) or configuring keep-alive at 30–60 seconds is standard for long-lived connections (WebSockets, database connections, gRPC streams).

#### Connection Pool Exhaustion

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Connection pool exhaustion** — A pool of N connections is full: every one is in use. New requests wait; if they wait longer than a **timeout**, an error like "connection pool exhausted" appears.

**Cascading failure** — One component failing causes others to fail, like dominoes: requests pile up, latency "explodes" (grows enormously), memory runs out. **Queue** — a line of waiting requests.

**Root causes** — *Slow downstream*: a query that normally takes 5 ms now takes 5 s holds the connection 1,000x longer. *Connection leak*: code borrows a connection and never returns it. *Pool too small* for the traffic.

**Diagnosis** — Finding the cause. **Metrics** — numbers a system reports over time (e.g. `db.pool.active` = connections in use, `db.pool.pending` = waiting requests, `db.pool.wait_time`). **Thread dump** — a snapshot listing what every thread is doing, here showing threads stuck waiting for a connection. **Logs** — text records of what a program did.

</details>

A connection pool maintains N pre-established TCP connections. When all N are in use, new requests must wait (or fail).

```
DB connection pool: 10 connections
10 requests active, each holding a connection

Request 11 arrives:
  → waits for a connection to become available
  → if wait > timeout → "connection pool exhausted" error

Under sustained overload:
  → all 10 connections busy
  → queue of waiting requests grows
  → latency explodes
  → eventually OOM or cascading failure
```

**Root causes of exhaustion:**
- Slow downstream (DB query takes 5s instead of 5ms → each connection held 1,000× longer)
- Connection leak (borrowed but never returned)
- Pool size too small for traffic level

**Diagnosis:** Metrics: `db.pool.active`, `db.pool.pending`, `db.pool.wait_time`. Thread dumps: threads blocked in pool acquire. Logs: "Timeout waiting for connection from pool."

#### Sliding Window and Buffer Bloat

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Sliding window** — TCP's technique of allowing many unacknowledged segments in flight at once; the permitted range "slides" forward as ACKs arrive. *(Explained fully in section 12 below.)*

**Buffer bloat** — Network equipment with very large queues ("buffers") that hold huge amounts of data instead of dropping it. Packets sit in line, so latency soars when a link is full, but there are no errors to warn you.

**p99 latency** — The delay that 99% of requests beat; only the slowest 1% are slower. It describes the "bad tail" that users notice. **Saturation** — a resource being used to its maximum. **Linearly** — grows steadily in proportion to load.

</details>

Modern networks with large TCP buffers and optimistic bandwidth can be fooled into buffering enormous amounts of data in intermediate network equipment ("buffer bloat"). This causes latency to spike when links are saturated — data is queued in buffers rather than being dropped. From the application's perspective: latency grows linearly with load rather than requests being rejected at the capacity limit.

**Impact:** A service that appears to handle load fine (low error rate) can have p99 latency explode to seconds when approaching saturation — the data is buffered in network queues rather than rejected with RST.

---

### 9. Sockets — The Programming Interface

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Socket** — The operating system's handle for one end of a network conversation. Your program creates a socket, connects it, then reads and writes it like a file. **Abstraction** — a simple interface hiding complicated machinery. **Network I/O** — input/output over a network.

**C code** — The sample uses the C programming language. `//` begins a **comment** (a note for humans, ignored by the computer). Lines end with `;`.

**Server side:**
- `server_fd = socket(AF_INET, SOCK_STREAM, 0);` — create a socket; `AF_INET` = IPv4, `SOCK_STREAM` = TCP-style byte stream, `0` = default protocol. It returns a file descriptor (ticket number) saved in `server_fd`. `=` means "store the result in".
- `bind(server_fd, &addr, sizeof(addr));` — attach the socket to an address and port. `&addr` is "where the address data lives in memory"; `sizeof` gives its size.
- `listen(server_fd, backlog);` — start accepting connections; `backlog` = accept queue size.
- `client_fd = accept(server_fd, &client_addr, &len);` — wait (*block*) until a client connects, returning a new descriptor for that client.
- `read(client_fd, buf, sizeof(buf));` — read incoming bytes into the memory area `buf` (a **buffer**).
- `write(client_fd, response, response_len);` — send bytes. `close(client_fd);` — end the connection.

**Client side:** `connect(client_fd, &server_addr, sizeof(server_addr))` starts the three-way handshake to the server; then it writes the request, reads the reply, and closes.

**Socket options:** `SO_REUSEADDR` (reuse a port with TIME_WAIT sockets), `SO_KEEPALIVE` (keep-alive probes), `TCP_NODELAY` (turn off Nagle), `SO_SNDBUF`/`SO_RCVBUF` (send/receive buffer sizes), `SO_LINGER` (what `close` does with unsent data).

**Nagle's algorithm** — A rule that holds small writes until it can send a full segment or an ACK arrives, to avoid a flood of tiny packets. For request-response traffic (send a small request, wait for reply) it adds delay, so low-latency services turn it off with `TCP_NODELAY`. **Redis**, **PostgreSQL**: a fast in-memory data store and a popular database, both of which do this.

</details>

A **socket** is the OS abstraction for network I/O. Creating a TCP connection:

```c
// Server side:
server_fd = socket(AF_INET, SOCK_STREAM, 0);   // create TCP socket
bind(server_fd, &addr, sizeof(addr));           // bind to port 8080
listen(server_fd, backlog);                     // start listening, backlog = accept queue size
client_fd = accept(server_fd, &client_addr, &len); // block until connection arrives
read(client_fd, buf, sizeof(buf));              // read data from client
write(client_fd, response, response_len);       // send response
close(client_fd);                               // close connection

// Client side:
client_fd = socket(AF_INET, SOCK_STREAM, 0);
connect(client_fd, &server_addr, sizeof(server_addr)); // TCP 3-way handshake
write(client_fd, request, request_len);
read(client_fd, buf, sizeof(buf));
close(client_fd);
```

**Important socket options:**
- `SO_REUSEADDR`: allow binding to port even if TIME_WAIT sockets exist
- `SO_KEEPALIVE`: enable TCP keep-alive
- `TCP_NODELAY`: disable Nagle's algorithm (send segments immediately, not batched)
- `SO_SNDBUF` / `SO_RCVBUF`: override default send/receive buffer sizes
- `SO_LINGER`: control what `close()` does with unsent data

**Nagle's Algorithm:** To reduce network overhead from small packets, Nagle's algorithm holds small data segments until either the segment fills to MSS size or an ACK is received. This is terrible for request-response protocols (adds latency waiting to batch). Always disable with `TCP_NODELAY` for low-latency services. Redis, PostgreSQL, and most HTTP servers do this.

---

### 10. UDP — The Unreliable Datagram

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**UDP (User Datagram Protocol)** — A minimal protocol that sends independent messages (**datagrams**) with no connection, no acknowledgements, no resending, no ordering, no flow control, no congestion control. **Connectionless** — no setup handshake.

**`sendto()` / `recvfrom()`** — Syscalls to send or receive one datagram. The packet may arrive, vanish, be duplicated or arrive out of order; the receiver gets whatever shows up or **blocks** (waits).

**Reasons UDP exists (table):**
- *Lower latency*: no handshake. **DNS queries** are a single small packet each way.
- **Multicast/broadcast** — one-to-many sends; **mDNS** and **SSDP** are protocols for devices finding each other on a local network.
- *Tolerance of loss*: for real-time **audio/video**, a late frame is useless, so resending is pointless.
- *Application-level reliability*: **games** use **client-side prediction** (the player's machine guesses the outcome immediately) and **server reconciliation** (the server later corrects it).
- *Custom protocols*: **QUIC** is built on UDP.

**UDP header (8 bytes)** — Just source port, destination port, length and checksum.

**DNSSEC** — Security additions to DNS that make responses larger, so DNS falls back to TCP for big answers. **RTP (Real-time Transport Protocol)** — the protocol commonly used to carry live audio and video, usually over UDP. **Interpolation** — filling in a missing frame by guessing from neighbours.

</details>

**UDP (User Datagram Protocol)** provides unreliable, unordered, connectionless datagram delivery. No handshake. No acknowledgements. No retransmission. No flow control. No congestion control.

```
Application calls sendto() → UDP header added → IP packet sent
Packet may: arrive, be lost, be duplicated, arrive out of order
Receiver calls recvfrom() → gets whatever arrived, or blocks
```

**Why UDP exists:**

| Reason | Example |
|--------|---------|
| Lower latency (no handshake) | DNS queries (one packet round trip, not 1.5 RTT) |
| Multicast/broadcast | Service discovery (mDNS, SSDP) |
| Tolerance of loss (not of delay) | Real-time audio/video (old frame is useless; retransmit would arrive too late) |
| Application-level reliability | Games (client-side prediction + server reconciliation is better than TCP's delay) |
| Building custom protocols | QUIC (builds reliability over UDP, without TCP's limitations) |

**UDP header (8 bytes):**
```
┌───────────────────────┬───────────────────────┐
│    Source Port        │   Destination Port    │
├───────────────────────┼───────────────────────┤
│      Length           │       Checksum        │
└───────────────────────┴───────────────────────┘
```

**Why DNS uses UDP:** A DNS query is typically a single small packet. The answer is also a single small packet. UDP avoids the 1 RTT handshake overhead. If the response doesn't arrive, DNS retries (application-level retry over UDP). For large responses (DNSSEC), DNS falls back to TCP.

**Why streaming video uses UDP (or RTP over UDP):** A lost video frame is better replaced by interpolation from adjacent frames than by waiting for a TCP retransmit that arrives 100ms later (too late to display in sync). The application handles loss gracefully.

---

### 11. QUIC — The Modern Transport Protocol

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**QUIC** — A transport protocol, created by Google and standardised as RFC 9000, that runs on top of UDP but provides its own reliability and encryption. **HTTP/3** — the newest version of HTTP, which uses QUIC.

**TLS handshake** — The exchange where two sides agree on encryption keys. Over TCP you pay 1 RTT for TCP plus 1 RTT for TLS = 2 RTT before data. QUIC combines both into **1 RTT**, and **0-RTT resumption** lets a client that has connected before send data in its very first message.

**Head-of-line (HOL) blocking** — When one stalled item at the front of a line blocks everyone behind it. In TCP, one lost segment delays all later data even if it belongs to a different request. **Multiplexed streams** — several independent logical conversations sharing one connection; in QUIC a loss in stream 1 does not stall stream 2.

**Connection ID** — An identifier in QUIC's header, so a connection survives changes of IP address or port (e.g. your phone switching from Wi-Fi to mobile data: **mobile roaming**).

**Ossification / kernel vs user space** — TCP lives inside the OS kernel, so improving it requires updating operating systems everywhere ("ossification" = hardening so it can't change). QUIC runs in **user space** (ordinary application code) and can be updated like any program.

**Handshake diagram** — *ClientHello/ServerHello* — the first messages of a TLS handshake; *certs (certificates)* — proofs of the server's identity; *Finished* — the end of the handshake.

**HTTP/2** — The previous HTTP version, which multiplexes streams over a single TCP connection but suffers TCP's head-of-line blocking.

**CDN (Content Delivery Network)** — A worldwide network of servers that cache content close to users. **Cross-region** — between distant datacenters. **Cloudflare** — a company providing CDN and security services. **Sub-ms RTT** — below one millisecond.

</details>

**QUIC** is a transport protocol built by Google, standardized as RFC 9000 (HTTP/3 uses QUIC). It runs over UDP but implements TCP-like reliability with significant improvements.

**Why TCP has limitations that QUIC addresses:**

| TCP limitation | QUIC solution |
|----------------|---------------|
| 1 RTT handshake + 1 RTT TLS = 2 RTT before data | Combined transport + TLS handshake = 1 RTT (0-RTT resumption possible) |
| Head-of-line blocking: one lost packet blocks all streams | Multiplexed streams — a loss in stream 1 doesn't block stream 2 |
| Connection identified by 5-tuple | Connection ID in header — survives IP/port changes (mobile roaming) |
| Cannot update TCP in OS kernel (deployment ossification) | Runs in user space (updateable like any application) |

**QUIC connection setup:**
```
Client                                  Server
  │─── QUIC Initial (ClientHello) ──────▶│
  │◀── QUIC Initial (ServerHello) ───────│
  │◀── QUIC Handshake (TLS certs) ───────│  ← 1 RTT: connection + TLS together
  │─── QUIC Handshake (Finished) ────────▶│
  │═══════ Data streams open ════════════│

0-RTT resumption (subsequent connections):
  │─── 0-RTT data + ClientHello ─────────▶│  ← data before handshake complete!
```

**Stream multiplexing:**
```
One QUIC connection carries multiple logical streams:
  Stream 1: HTTP request A  ─┐
  Stream 2: HTTP request B  ─┼─ all multiplexed over one UDP connection
  Stream 3: HTTP request C  ─┘

Loss of a UDP packet affects only the stream(s) whose data was in that packet.
Other streams continue without blocking.
```

Compare to HTTP/2 over TCP: HTTP/2 multiplexes streams over one TCP connection, but a lost TCP segment blocks ALL streams (TCP head-of-line blocking at the transport layer).

**Where QUIC is deployed:** HTTP/3 (most major websites including Google and Cloudflare), QUIC-based video streaming, internal service communication (gRPC over QUIC is being developed).

**QUIC in distributed systems:** For services with many short-lived requests over long-distance connections (CDN, cross-region), QUIC's 0-RTT and no HOL blocking provide meaningful latency improvements. For local datacenter traffic (sub-ms RTT), the benefits are smaller.

---

### 12. Sliding Windows in Detail

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Sliding window** — Lets TCP keep several segments in flight at once; as ACKs arrive, the window slides forward and more data is sent.

**Stop-and-wait** — The slow alternative: send one segment, wait for its ACK, repeat. **Utilization** — the fraction of the link's capacity actually used. With stop-and-wait it is tiny on high-latency links; with a window it is `min(1, window_size / (bandwidth × RTT))` (never above 100%).

**Bandwidth** — Data rate capacity. **Gbps** — gigabits per second (1 Gbps = 1,000,000,000 bits per second; a **bit** is 0 or 1; 8 bits = 1 byte). **MB/s** — megabytes per second; 1 Gbps = 125 MB/s.

**Bandwidth-delay product (BDP)** — `bandwidth × RTT` = the amount of data that fits "in the pipe" at once. *Example:* 125 MB/s × 0.1 s = 12.5 MB. To keep a link full, the window must be at least this. **Intercontinental** — across continents; RTT 100 ms.

**Default Linux socket buffer 128 KB ← 100x too small** — With 128 KB against a 12.5 MB need, throughput is limited to about 1%. Fix by tuning `net.core.rmem_max` and `net.ipv4.tcp_rmem` (Linux settings for maximum and default receive buffer sizes).

**Window scaling** — TCP's window field is only 16 bits (max 65,535 bytes = ~64 KB). The *Window Scale option*, agreed at the handshake, multiplies it by a power of 2 (up to 2¹⁴), allowing windows up to about 1 GB. **2¹⁴** — 2 multiplied by itself 14 times = 16,384. **Powers of 2** — 2, 4, 8, 16, 32...

</details>

The **sliding window** is the mechanism that allows TCP to have multiple unacknowledged segments in flight simultaneously — achieving high throughput on high-latency links.

```
Without sliding window (stop-and-wait):
  Send 1 segment → wait for ACK → send 1 segment → wait → ...
  Utilization = segment_time / (segment_time + RTT) ≈ tiny on high-latency links

With sliding window (N segments in flight):
  Send N segments → as each ACK comes in, slide window and send more
  Utilization = min(1, window_size / (bandwidth × RTT))
```

**Bandwidth-delay product:** The amount of data that can be "in flight" on a link at any time.

```
Example:
  Bandwidth = 1 Gbps = 125 MB/s
  RTT = 100 ms (intercontinental)

  BDP = 125 MB/s × 0.1 s = 12.5 MB

  → To fully utilize this link, the TCP window must be ≥ 12.5 MB
  → Default Linux socket buffer = 128 KB ← 100× too small!
  → Need to tune: net.core.rmem_max, net.ipv4.tcp_rmem
```

**Window scaling:** TCP's 16-bit window field allows a max of 64 KB. The **Window Scale option** (negotiated in handshake) allows scaling by powers of 2 up to 2¹⁴, enabling windows up to 1 GB.

---

## Step-by-Step Execution

### Complete Trace: One HTTP Request Over a New TCP Connection

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trace** — A step-by-step record of what happens, here in numbered *frames* (steps; not network frames).

**Go / Java / Python** — Three popular programming languages. `http.Get(url)` is a library function that makes a web request.

**DNS lookup / IP literal** — Usually a name is converted to an address by DNS. Here the address is typed directly (an *IP literal*), so no lookup is needed.

**`AF_INET`, `SOCK_STREAM`, `fd=7`** — Create an IPv4 TCP socket; `fd` is its file descriptor.

**`connect(fd, {10.0.0.2, port 8080})`** — start the handshake. The kernel picks an *ephemeral source port* (54321), sends SYN, and the call **blocks** until done. Then SYN-ACK arrives, the kernel sends the ACK, and `connect()` returns 0 (*success* in C conventions).

**HTTP request text** — `GET /api/users HTTP/1.1\r\nHost: …\r\n\r\n` — **`\r\n`** is "carriage return + line feed" (a line break); a blank line ends the **headers** (extra information lines such as `Host:`). **Status line** — the first line of the reply (e.g. "200 OK"); **body** — the actual content.

**Send buffer** — the kernel memory where `write` puts bytes until TCP sends them. **Receive buffer** — where arriving bytes wait for `read`.

**Close sequence (frame 9)** — Client FIN, server ACK + FIN, client ACK, TIME_WAIT (60-240 s).

**Total time** — A new connection costs 1 RTT for the handshake + 1 RTT for the request/response; a reused (**keep-alive**) connection only the latter. **Database queries** in the server — the server application asks its database for data to answer the request.

</details>

```
Frame 1: Your Go/Java/Python code calls http.Get("http://10.0.0.2:8080/api/users")

Frame 2: HTTP library resolves host — no DNS needed (IP literal)
  Creates socket: socket(AF_INET, SOCK_STREAM, 0) → fd=7

Frame 3: connect(fd, {10.0.0.2, port 8080})
  Kernel picks ephemeral source port: 54321
  Sends SYN packet: src=10.0.0.1:54321, dst=10.0.0.2:8080, SEQ=123456, SYN=1
  Socket enters SYN_SENT state
  connect() blocks (kernel)

Frame 4: SYN-ACK arrives from server
  src=10.0.0.2:8080, dst=10.0.0.1:54321, SEQ=789012, ACK=123457, SYN=1, ACK=1
  Kernel sends ACK: SEQ=123457, ACK=789013
  Socket enters ESTABLISHED state
  connect() returns 0 (success)

Frame 5: HTTP library constructs request bytes:
  "GET /api/users HTTP/1.1\r\nHost: 10.0.0.2:8080\r\n\r\n"
  Calls write(fd, request, len)
  Kernel places bytes in send buffer
  TCP sends segment(s) (may be one segment if small enough)

Frame 6: Server receives request data
  TCP delivers bytes to server's socket receive buffer
  Server application reads from socket
  Application processes request (queries database, etc.)
  Application writes HTTP response to socket

Frame 7: Response segments arrive at client
  TCP ACKs each received segment
  Kernel assembles byte stream in receive buffer

Frame 8: Client read() returns response bytes
  HTTP library parses status line, headers, body

Frame 9: Client calls close(fd)
  Kernel sends FIN
  Server receives FIN, sends ACK, processes remaining data if any, sends FIN
  Client receives FIN, sends ACK, enters TIME_WAIT (60-240s)

Total time for new connection: 1 RTT (handshake) + 1 RTT (request-response)
If connection is reused (keep-alive): 1 RTT only for the request-response
```

---

## Deep Dive

### TCP in the Kernel (Linux)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Linux** — A free, open-source operating system that runs most servers in the world.

**The path of an arriving packet:**
- **NIC** — the network card receives the packet. **DMA (Direct Memory Access)** — the card writes it straight into memory without the CPU copying it. **Ring buffer** — a circular queue in memory where arriving packets wait.
- **Hardware interrupt** — a signal that makes the CPU pause and run a handler. **Softirq** — a deferred follow-up job done soon after, to keep the interrupt short.
- `__netif_receive_skb()`, `tcp_v4_rcv()`, `tcp_rcv_established()` — names of functions inside the Linux kernel; you don't need to remember them; they show the order: network core → IP → TCP.
- **Hash table lookup by 5-tuple** — a fast way to find the right socket (a hash table is a data structure that finds entries in nearly constant time).
- **`sk_buff`** — the Linux kernel's structure for holding a packet's data. **Validate sequence numbers** — check the data is the expected part of the stream.
- Then data is placed in the socket's receive buffer, an ACK is sent, and any thread blocked in `read()` is woken.

**Delayed ACK** — Linux waits up to 40 ms before ACKing, hoping to piggy-back the ACK on data the application is about to send. **Piggyback** — ride along with something already being sent. It can add up to 40 ms to request-response exchanges; **`TCP_QUICKACK`** turns it off.

</details>

When a TCP segment arrives:

```
NIC → DMA packet to ring buffer → Hardware interrupt → Softirq handler
  → __netif_receive_skb() → IP layer
  → TCP protocol handler (tcp_v4_rcv())
  → Find socket by 5-tuple lookup (hash table)
  → tcp_rcv_established():
      → Validate sequence numbers
      → Update receive window
      → Place data in socket receive buffer (sk_buff)
      → Send ACK (immediate or delayed by 40ms — delayed ACK)
      → If data available: wake up any thread blocked in read()
```

**Delayed ACKs:** Linux waits up to 40ms to send an ACK, hoping to piggyback it on outgoing data (if the application is about to respond). This can add 40ms latency to request-response protocols. Fix: set `TCP_QUICKACK` socket option for latency-sensitive connections.

### The Accept Queue and the Listen Backlog

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Two queues** — The kernel keeps (1) the **SYN queue** (handshake started but not finished; size `net.ipv4.tcp_max_syn_backlog`, default 1,024) and (2) the **accept queue** (handshake finished, application hasn't called `accept()` yet; size `min(backlog, net.core.somaxconn)`, default 128). `min(a, b)` means the smaller of the two; `somaxconn` = "socket maximum connections".

**Backlog** — Maximum waiting-list size. If the accept queue is full, new connections are dropped silently; clients just see a timeout, not an error.

**`ss -lnt`** — A Linux command listing sockets: `ss` = socket statistics, `-l` listening sockets only, `-n` show numbers not names, `-t` TCP only. **Recv-Q** — for a listening socket, how many connections sit in the accept queue. **Send-Q** — the backlog limit.

**Why the bug is hidden** — The service shows CPU 5%, no errors: it is just not calling `accept()` fast enough. **Fix** — raise `somaxconn` and the program's `backlog`.

</details>

```
Server calls listen(fd, backlog=128):
  Kernel maintains two queues:
    1. SYN queue (incomplete connections): SYN received, SYN-ACK sent, awaiting final ACK
       Size: net.ipv4.tcp_max_syn_backlog (default 1,024)
    2. Accept queue (complete connections): handshake done, awaiting accept()
       Size: min(backlog, net.core.somaxconn) (default 128)

If accept queue is full when a connection completes:
  → The connection is dropped (or SYN-ACK not sent → client retries)
  → Client sees: connection timeout (no RST — just silence)
```

**A common production bug:** A service starts slowly. Connections queue up in the accept queue. Queue fills (128 connections). New connection attempts are dropped. Clients see timeouts — but the service looks healthy (CPU at 5%, no errors in logs). Diagnosis: `ss -lnt` shows `Recv-Q` (accept queue fill) > 0 near the backlog limit. Fix: increase `net.core.somaxconn` and the `backlog` parameter.

---

## Real-World Example

### Why Connection Pooling is Non-Negotiable for Database Clients

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Scenario** — A made-up but realistic situation to illustrate. **Java service** — a program written in Java, a popular language for backend services. **Datacenter RTT 0.3 ms** — messages within the building take 0.3 ms round trip.

**TCP handshake / TLS handshake / PostgreSQL authentication handshake** — Each setup step costs 1-2 RTT: connect, encrypt, log in. **Query RTT** — the actual question and answer. **Teardown** — closing again. **Overhead** — extra work that isn't the real job. Total: ~1.5-2.1 ms before any real work.

**RPS (requests per second)** — How many requests arrive each second. At 10,000 RPS × 2 ms = 20 seconds of connection work per second, which can't fit on a "4-core server" (a CPU with 4 independent processing units). *Note:* much of that time is *waiting* for the network rather than using the CPU, so the real picture is less dramatic than "20 seconds of CPU", but the point stands: the waiting adds up and ties up threads and connections.

**TIME_WAIT accumulation** — 10,000 RPS × 240 s = 2.4 million sockets; at ~4 KB each, 9.6 GB of memory. **GB (gigabyte)** — about a billion bytes.

**With pooling** — 10 persistent connections established once at startup. **Persistent** — kept open. **One-time cost** — paid once.

**Query work per second** — 10,000 × 0.3 ms = 3 s of work per second spread over 10 connections, feasible.

</details>

Scenario: a Java service makes a database call per request. Database is on the same datacenter, RTT = 0.3ms.

**Without connection pooling (new connection per request):**
```
Cost breakdown per request:
  TCP handshake: 1 RTT = 0.3ms
  TLS handshake (if TLS to DB): 1–2 RTT = 0.3–0.6ms
  PostgreSQL auth handshake: 1–2 RTT = 0.3–0.6ms
  Actual query: 1 RTT = 0.3ms
  TCP teardown: 1 RTT = 0.3ms
  Total overhead: ~1.5–2.1ms BEFORE any query work

At 10,000 RPS:
  Connection setup/teardown cost: 10,000 × 2ms = 20 seconds of connection work per second
  With a 4-core server: impossible (20 seconds of work on 4 cores)

Also: TIME_WAIT accumulation
  At 10,000 RPS × 240s TIME_WAIT = 2.4M sockets in TIME_WAIT state
  Each socket: ~4KB kernel memory → 9.6 GB just for TIME_WAIT sockets!
```

**With connection pooling (10 persistent connections):**
```
Connections established once at startup (10 × 2ms = 20ms, one-time cost)
Each request reuses an existing connection: only the query RTT (0.3ms)
10,000 RPS × 0.3ms = 3 seconds of query work per second (achievable)
Zero TIME_WAIT accumulation
```

**This is why every production database client library uses connection pooling.** The numbers make it non-optional.

---

## Failure Scenarios

### Scenario 1: Network Partition Looks Like a Timeout, Not an Error

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Network partition** — Parts of the network cannot reach each other (see "Why This Matters").

**`ESTABLISHED`, half-open, send buffer** — A connection that looks open but whose peer is unreachable; the data waits in the **send buffer** (memory holding bytes not yet acknowledged).

**Retries at 1 s, 2 s, 4 s, 8 s...** — Exponential backoff. After `tcp_retries2` (15) tries, roughly 13-30 minutes, the connection is declared dead and the app gets **`ETIMEDOUT`** (error code for "operation timed out").

**Service B** — Receives nothing, so can't tell the connection is dead until keep-alive (default 2 hours) or an application heartbeat notices.

**Blocked thread / goroutine** — A *thread* waiting; a *goroutine* is Go's lightweight version of a thread. If all threads block waiting, the service stops working (**thread exhaustion / starvation**).

**Fix: application-level timeouts** — *Connect timeout* (how long to wait while opening, 1-3 s), *read timeout* (waiting for response data, 5-30 s), *write timeout* (waiting to send, 5-30 s).

</details>

```
Service A ─────────────── ESTABLISHED ─────────────── Service B
                   (network partition occurs)

Service A tries to send data:
  → data sits in send buffer
  → TCP retransmits (RTO = 1s initially)
  → retries: 1s, 2s, 4s, 8s, 16s, 32s...
  → after tcp_retries2 (15 retries, ~13-30 minutes): connection declared dead
  → Application receives ETIMEDOUT

Service B:
  → receives nothing
  → thinks connection is ESTABLISHED (half-open)
  → will eventually detect via keep-alive (default: 2 hours!) or application heartbeat
```

**The danger:** Without application-level timeouts, Service A waits 13–30 minutes before discovering the partition. During that time, its thread (or goroutine) is blocked. Under load, all threads exhaust. **Network partitions are not clean failures** — they look like extreme latency until the OS gives up.

**Fix:** Set application-level read/write timeouts far shorter than TCP's defaults. A typical microservice should have: connect timeout 1–3s, read timeout 5–30s, write timeout 5–30s.

### Scenario 2: Accept Queue Overflow Under Traffic Spike

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Traffic spike** — A sudden jump in requests. **RPS** — requests per second. **`accept()` loop** — the program's loop that keeps taking new connections.

**What happens** — The kernel finishes the handshake but the accept queue (128 slots) is full, so it drops the connection. The client thinks it's connected (it got the final handshake step), sends its HTTP request, and nobody replies; it hits its **read timeout** and **retries**, hitting the same overloaded server: a **cascade** (failures amplifying each other).

**`Recv-Q` capped at backlog** — The `ss -lnt` signature of this problem. **Correlated with** — happening together with; here no server error appears alongside the symptom.

</details>

```
Service normally handles 1,000 RPS, accept queue backlog = 128

Traffic spike: 5,000 RPS in 1 second
Service's accept() loop can't keep up (processing existing requests)
Accept queue fills: 128 pending connections

Connections #129 onwards:
  → three-way handshake completes in kernel
  → kernel tries to move to accept queue: FULL → DROP
  → client sent ACK, thinks connection established
  → client sends HTTP request → server ignores it (no socket)
  → client waits → read timeout → retry
  → retry hits same overloaded server → cascade
```

**Symptom:** Clients see timeouts that aren't correlated with any server-side error. `ss -lnt` shows `Recv-Q` capped at backlog value.

---

## Performance Considerations

### TCP Tuning Parameters That Matter in Production

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Tuning** — Adjusting settings to improve performance. **Production** — the live system real users use (as opposed to testing).

**`bash` block / `net.core.somaxconn = 65535`** — Lines starting with `#` are comments. Each `name = value` is a Linux **kernel parameter** (set with the `sysctl` tool or a config file).
- `net.core.somaxconn` — max accept queue length.
- `net.ipv4.tcp_max_syn_backlog` — max SYN queue length.
- `net.ipv4.tcp_syncookies = 1` — turn on SYN cookies (protection against SYN floods; `1` = on, `0` = off). **DDoS (Distributed Denial of Service)** — an attack from many machines to knock a service offline.
- `net.ipv4.tcp_tw_reuse = 1` — reuse TIME_WAIT sockets for new outgoing connections.
- `net.ipv4.tcp_fin_timeout = 15` — seconds to wait in FIN-WAIT-2 (waiting for the other side's FIN).
- `net.core.rmem_max`, `net.core.wmem_max` — maximum receive/send buffers; `134217728` bytes = 128 MB (128 × 1,048,576). **MB** — megabyte.
- `net.ipv4.tcp_rmem` / `tcp_wmem` — three numbers: minimum, default and maximum buffer sizes per connection.
- `net.ipv4.tcp_congestion_control = bbr` — switch to BBR.

</details>

```bash
# Increase accept queue max
net.core.somaxconn = 65535

# Increase SYN backlog
net.ipv4.tcp_max_syn_backlog = 65535

# Enable SYN cookies (DDoS protection)
net.ipv4.tcp_syncookies = 1

# Reuse TIME_WAIT sockets (client-side)
net.ipv4.tcp_tw_reuse = 1

# Reduce FIN-WAIT-2 timeout
net.ipv4.tcp_fin_timeout = 15

# Increase socket buffer sizes for high-bandwidth links
net.core.rmem_max = 134217728    # 128 MB
net.core.wmem_max = 134217728
net.ipv4.tcp_rmem = 4096 87380 134217728
net.ipv4.tcp_wmem = 4096 65536  134217728

# Enable TCP BBR congestion control
net.ipv4.tcp_congestion_control = bbr
```

### Throughput vs Latency on TCP

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Throughput vs latency** — *Throughput* = how much data per second; *latency* = how long one request takes. They often pull in opposite directions (a bus carries many people but each trip is slow; a taxi is quicker per person).

**Nagle's algorithm** — Batches small writes for throughput (adds up to ~40 ms). Disable with `TCP_NODELAY`. **Delayed ACKs** — wait ~40 ms to combine ACKs; use `TCP_QUICKACK`. **Large buffers** — allow more in-flight data (more throughput) but use more memory per connection, which matters at **scale** (large numbers of connections).

</details>

- **Nagle's Algorithm:** batches small writes for throughput → adds up to 40ms latency per small message. Disable with `TCP_NODELAY`.
- **Delayed ACKs:** waits 40ms to batch ACKs → adds latency to request-response. Use `TCP_QUICKACK`.
- **Large receive/send buffers:** allow more in-flight data → higher throughput → but more memory per connection at scale.

---

## Trade-offs

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trade-off** — A choice where a gain in one thing costs you something else. The table lists each mechanism's benefit and cost.

**TCP reliability** — benefit: nothing is lost silently; cost: resending adds delay and congestion control lowers speed. **Three-way handshake** — benefit: both sides agree on numbers and it's harder to spoof; cost: 1 RTT per new connection. **TIME_WAIT** — correctness vs *port exhaustion* (running out of port numbers). **Congestion control** — network stability vs sawtooth throughput. **Flow control (rwnd)** — protects slow receivers but can throttle fast senders. **Connection pooling** — avoids handshake cost, but you must manage state and connection limits. **UDP** — no overhead but no reliability, ordering or flow control. **QUIC** — 0-RTT and no HOL blocking, but UDP can be blocked or throttled by some networks (**traversal** problems) and encryption costs **CPU** (the processor's work).

*(Handshake, TIME_WAIT, rwnd, UDP, QUIC, HOL blocking explained fully in the sections above.)*

</details>

| Mechanism | Benefit | Cost |
|-----------|---------|------|
| TCP reliability | Every byte arrives or error detected | Retransmission adds latency; congestion control reduces throughput |
| Three-way handshake | Security (ISN exchange, no spoofing) | 1 RTT overhead per new connection |
| TIME_WAIT | Correctness (no stale segment confusion) | Port exhaustion under high churn |
| Congestion control | Network stability | Reduced throughput, sawtooth pattern |
| Flow control (rwnd) | Protects slow receivers | Can throttle fast senders |
| Connection pooling | Eliminates per-request handshake cost | State management, max connection limits |
| UDP | Zero overhead | No reliability, ordering, or flow control |
| QUIC | 0-RTT, no HOL blocking | UDP traversal complexity, CPU cost of encryption |

---

## Alternatives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Alternative** — Another option for the same need. Table columns: need, option, trade-off.

**WebSockets** — A protocol keeping one long-lived two-way TCP connection between browser and server, good for chat or live data; cost: the server must remember each connection (*state*).

**HTTP/2 vs HTTP/3** — Both multiplex streams on one connection; HTTP/2 uses TCP (HOL blocking), HTTP/3 uses QUIC.

**DPDK (Data Plane Development Kit)** — A toolkit that lets programs read network cards directly, **bypassing** the kernel's TCP stack for extreme speed; very complex and not general-purpose. **Zero-copy** — avoiding copying data between memory areas.

**SCTP (Stream Control Transmission Protocol)** — Another transport protocol, offering message boundaries and multiple streams. **Custom reliability** — building your own resend/ordering rules.

</details>

| Need | Option | Trade-off |
|------|--------|-----------|
| Low latency small messages | UDP | No reliability |
| High-frequency bidirectional | WebSockets (TCP) | Long-lived connection state |
| Multiplexed streams over one connection | HTTP/2 (TCP) or HTTP/3 (QUIC) | HOL blocking on TCP |
| Zero-copy kernel bypass | DPDK (bypasses TCP/kernel entirely) | Extreme complexity, not general-purpose |
| Custom reliability | QUIC or SCTP | Implementation complexity |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production considerations** — Practical advice for running real systems. **Timeouts** — connect (1-3 s), read (5-30 s), write. **Connection pooling** — reuse connections for database and service-to-service calls (**service-to-service** = one internal service calling another). **TCP + TLS cost 2-4 RTTs** per new connection (handshakes).

**`ss -s` / `netstat -s`** — Commands printing statistics: `ss -s` summarises sockets; `netstat -s` prints per-protocol counters (segments retransmitted, failed connection attempts). **ESTABLISHED count growing unbounded** — a sign of **connection leaks**.

**`TCP_NODELAY` for RPC services** — turn off Nagle's algorithm. **`somaxconn`** — raise from the default 128 to 65535. **`TIME_WAIT` is normal** — don't fight it; `SO_REUSEADDR` on servers, `tcp_tw_reuse` on clients. **`tcp_tw_recycle`** — a dangerous old setting that broke clients behind NAT and was removed in Linux 4.12 (2017). **Kernel version** — releases of Linux are numbered (4.12).

*(Other terms explained in "Core Concepts" above.)*

</details>

1. **Always set application-level timeouts.** TCP's defaults (minutes to hours) are too long for distributed services. Set connect timeout (1–3s), read timeout (5–30s), and write timeout.
2. **Use connection pooling for all DB and service-to-service calls.** A new TCP + TLS connection costs 2–4 RTTs. At datacenter RTTs of 0.3ms, that's 1–2ms of overhead per request — unacceptable at scale.
3. **Monitor `ss -s` and `netstat -s` in production.** Look for: segments retransmitted (congestion), failed connection attempts, ESTABLISHED count growing unbounded (connection leaks).
4. **Disable Nagle's algorithm (`TCP_NODELAY`) for RPC services.** Nagle batches small writes — adds latency to request-response protocols. Almost every serious RPC library does this by default; verify yours does too.
5. **Tune `net.core.somaxconn` on servers.** Default 128 is dangerously low for any service handling traffic spikes. Set to 65535.
6. **`TIME_WAIT` is normal — don't fight it.** It is a correctness mechanism. On the server side, `SO_REUSEADDR` handles it. On the client side, `tcp_tw_reuse` is safe. Never set `tcp_tw_recycle` (removed in Linux 4.12 — it broke NAT'd clients).

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mistake** — A common error. **Byte stream** — TCP has no message boundaries, so one `write(100 bytes)` may arrive as two `read(50 bytes)` calls; always add framing (a length prefix or delimiter). **Timeouts on sockets** — Without them a dead server blocks your thread forever.

**New connection per request** — Correct but "catastrophically slow at scale": always pool.

**`ECONNRESET`** — Error code for a RST; means a crash, a firewall, or an expired NAT mapping. It needs reconnect and careful retry logic: was the request processed before the reset? **Idempotent** — safe to repeat.

**TCP timeout vs application timeout** — TCP's timeout is when the OS gives up retransmitting (minutes); an application timeout is when your code stops waiting (seconds). Set both, the application one shorter. **1:1** — one-to-one.

</details>

1. **Assuming `write()` and `read()` correspond 1:1 on TCP.** TCP is a byte stream. One `write(100_bytes)` may be received as two `read(50_bytes)` calls. Always frame your protocol (length prefix, delimiter).
2. **Not setting timeouts on sockets.** Forgetting to set a read timeout means a dead server can cause your client thread to block forever.
3. **Opening a new TCP connection per request.** Correct but catastrophically slow at scale. Always pool connections.
4. **Ignoring `ECONNRESET` as "just noise."** A RST means the connection was abruptly terminated — the server crashed, a firewall killed the connection, or a NAT mapping expired. It requires reconnection and careful retry logic (was the request processed before the reset?).
5. **Confusing a TCP timeout with a request timeout.** TCP's retransmission timeout is when the OS gives up sending. An application-level timeout is when your code gives up waiting. Set both; the application timeout should always be shorter.

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Pool size = thread pool size** — A **thread pool** is a fixed set of worker threads that process tasks. Not every thread needs a database connection at the same moment, so equal sizes waste connections; start with 10-20 and adjust by metrics.

**Keep-alive for long-lived connections** — WebSockets, gRPC streams and database connections behind NAT are silently dropped after 30-60 minutes without heartbeats.

**TIME_WAIT planning** — 10K RPS × 60 s = 600K sockets × 4 KB = 2.4 GB of kernel memory. **K** — thousand; **kernel memory** — RAM used by the OS.

**Treating errors as transient** — *Transient* = temporary. **`ECONNREFUSED`** — nothing listening on that port; retrying is pointless. **`ETIMEDOUT`** on connect — the host may be down; use **exponential backoff** (wait longer after each failure).

</details>

1. **Setting the connection pool size equal to the thread pool size.** This seems logical but wastes connections — not every thread uses a DB connection at the same time. Start with 10–20 connections and scale based on metrics.
2. **Forgetting keep-alive configuration for long-lived connections.** WebSocket connections, gRPC streams, and database connections behind NAT get silently dropped after 30–60 minutes without keep-alive or heartbeats.
3. **Not accounting for `TIME_WAIT` when planning for high connection churn.** 10K RPS × 60s TIME_WAIT = 600K sockets in TIME_WAIT. At 4KB each: 2.4 GB kernel memory just for closed connections.
4. **Treating network errors as always transient.** A `ECONNREFUSED` (RST on connect) means nothing is listening on that port. Retrying blindly is useless. A `ETIMEDOUT` on connect may indicate the host is down — exponential backoff is needed.

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture smell** — A warning sign in a design that suggests a deeper problem (like a bad smell in a kitchen).

**HTTP/1.0 without keep-alive** → connection churn and TIME_WAIT build-up. **Pool of size 1** → requests are serialised (one at a time). **No read timeout** → a slow downstream causes **thread starvation** (all threads stuck waiting). **Connect timeout > 10 s** → failures detected too slowly. **`TCPRetransSegs`** — a counter in `netstat -s`; a high value means packet loss or congestion. **`→`** — "leads to".

</details>

- Services using HTTP/1.0 (no keep-alive) for inter-service calls → connection churn, TIME_WAIT accumulation
- Connection pool sized to 1 (effectively no pooling) → serialized requests, poor concurrency
- No read timeout configured → a slow downstream causes thread starvation
- Connect timeout > 10 seconds → service unavailability takes too long to detect
- High `TCPRetransSegs` in `netstat -s` → network packet loss, congestion

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal Engineer** — A very senior engineer who shapes technical direction across many teams. This section describes how they think. **Perspective** — viewpoint.

**Lease** — Temporary right to use something: a TCP connection is "a lease on a network path" with a setup cost (handshake), a capacity limit (window), reliability (retransmission) and failure modes (timeout, RST, HOL blocking).

**Fixed tax per connection** — Setup costs the same however little data you send, so minimise churn (keep-alive, pooling, long-lived streams).

**Timeout budgets** — Dividing an overall time limit among calls. **Circuit-break** — stop calling a failing service for a while.

**Correlated slowdowns** — See "Congestion Control": congestion makes all TCP connections back off together. **Incident** — a production problem. **Cross-region, internet-facing** — across distant datacenters / exposed to the public Internet. **Lossy links** — links that drop many packets.

**Junior / senior** — Less- and more-experienced engineers. **Packet loss of 1%** — 1 in every 100 packets dropped.

</details>

A Principal Engineer sees TCP as a **lease on a network path** that has a cost (handshake), a capacity limit (window), a reliability guarantee (retransmission), and failure modes (timeout, RST, HOL blocking).

**What junior engineers miss:** They think "I make an HTTP call, I get a response." They don't know a new connection costs 1–2 RTTs, that the network might drop 1% of packets causing retransmissions, or that a 30-second TCP timeout is holding threads when a 5-second application timeout would release them faster.

**What senior engineers miss:** They know TCP details but don't connect them to system design. They don't think about how TCP congestion control's sawtooth throughput affects streaming workloads, or how NAT timeout + no keep-alive causes silent connection drops at 30 minutes.

**Principal insights:**

1. **Connection establishment cost is a fixed tax per connection.** The architecture must minimize connection churn (keep-alive, pooling, long-lived streams) or pay the RTT tax per request.

2. **Network partitions appear as extreme latency, not clean errors.** Design your timeout budgets with this in mind. A service that cannot tell "downstream is slow" from "downstream is partitioned" will make wrong decisions (keep retrying, not circuit-break).

3. **TCP congestion control is collective.** A congested network causes *all* TCP connections to back off simultaneously. This creates correlated latency spikes across services that look like a service-level incident but are a network incident. Distributed systems must be designed to survive correlated slowdowns, not just independent failures.

4. **Head-of-line blocking limits HTTP/2 in lossy networks.** Over low-loss datacenter networks, HTTP/2 multiplexing is excellent. Over lossy links (cross-region, internet-facing), a single packet loss stalls all streams. QUIC (HTTP/3) solves this. Know your network characteristics before choosing a protocol.

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review** — A meeting where engineers examine a design for problems. These are questions to ask in one.

**New TCP connections per second / handshake overhead** — Connection churn × handshake RTT. **Pool size / queued / how long** — whether waiting requests queue and for how long. **Long-lived connections** — WebSocket, gRPC streams, DB connections; need keep-alive or heartbeats. **`somaxconn`** — accept-queue cap. **Partition detection time** — how soon the app discovers a broken link. **`TCP_NODELAY` / p99** — Nagle's effect on slow-tail latency. **RST in-flight requests / retried / idempotent** — whether retrying is safe. **10x traffic spike** — which limit hits first: ephemeral ports, accept queue, or pool.

*(Each term explained fully in earlier sections of this file.)*

</details>

1. How many new TCP connections does this service open per second? What is the cumulative overhead of those handshakes?
2. What is the connection pool size for each downstream dependency? How was that size determined?
3. What happens to requests when the connection pool is exhausted? Are they queued? For how long?
4. What are the configured timeouts for each external dependency? Connect timeout? Read timeout? Write timeout?
5. Does this service have any long-lived connections (WebSocket, gRPC streams, DB connections)? Are keep-alive or heartbeats configured?
6. What is the `net.core.somaxconn` setting on this service's hosts? Is it appropriate for the expected connection rate?
7. If the network between Service A and Service B is partitioned, how long until Service A detects it and reports an error?
8. Does this service use `TCP_NODELAY`? If not, what is the maximum latency impact of Nagle's algorithm on its p99?
9. What happens to in-flight requests if a downstream service crashes (RST is sent)? Are they retried? Is retry safe (idempotent)?
10. Under a 10× traffic spike, which TCP-level resource exhausts first: ephemeral ports, accept queue, connection pool?

---

## Visual / Animation Specification

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Animation specification** — A written description of an animated diagram someone would build to teach this topic, frame by frame. **Frame** — one step of the animation.

</details>

### Animation 1: TCP Three-Way Handshake

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Three-way handshake** — SYN, SYN-ACK, ACK. Client states: `SYN_SENT` then `ESTABLISHED`; server states: `listen()` waiting, `SYN_RECEIVED`, `ESTABLISHED`. **SYN queue / Accept queue** — the kernel's waiting lists. **`accept()` returns** — the app receives the new connection. *(All explained fully in "3. The TCP Three-Way Handshake" above.)*

**Animated arrow** — arrows moving across the screen to show a packet being sent.

</details>

**Frame 1:** Client (left) and Server (right). Server shows `listen()` call. Accept queue shown empty.

**Frame 2:** Client sends SYN packet (animated arrow). Label: SYN, SEQ=x. Client state: `SYN_SENT`.

**Frame 3:** Server receives SYN, adds to SYN queue. Sends SYN-ACK (animated arrow back). Label: SYN-ACK, SEQ=y, ACK=x+1. Server state: `SYN_RECEIVED`.

**Frame 4:** Client receives SYN-ACK. Sends ACK (arrow). Label: ACK, ACK=y+1. Client state: `ESTABLISHED`.

**Frame 5:** Server receives ACK. Moves connection from SYN queue to Accept queue. Server state: `ESTABLISHED`. `accept()` returns.

**Frame 6:** Show data flowing bidirectionally. Sequence numbers incrementing with each segment.

### Animation 2: TCP Retransmission

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Segment dropped (animated X)** — one packet lost in transit. **Duplicate ACKs** — repeated `ACK=2` messages meaning "still waiting for 2". **Fast Retransmit** — 3 duplicate ACKs trigger an immediate resend. After segment 2 arrives, the receiver delivers 2-5 in order and sends `ACK=6` ("send 6 next"). *(Explained fully in "4. TCP Reliability: Retransmission" above.)*

</details>

**Frame 1:** Sender sends segments 1, 2, 3, 4, 5. All en route.

**Frame 2:** Segment 2 is dropped (animated X). Segments 1, 3, 4, 5 arrive at receiver.

**Frame 3:** Receiver sends ACK=2 (got 1). Then ACK=2 again (got 3 out of order). Then ACK=2 (got 4). Then ACK=2 (got 5). Four arrows showing duplicate ACKs.

**Frame 4:** "3 duplicate ACKs → Fast Retransmit!" Sender retransmits segment 2 immediately.

**Frame 5:** Segment 2 arrives. Receiver delivers 2, 3, 4, 5 in order. Sends ACK=6.

---

## Hands-On Tutorial

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Hands-on tutorial** — Practice: commands you can run yourself. These need a Linux machine (or similar) and a terminal.

**Terminal / shell command** — A text window where you type commands for the computer to run. Lines starting with `#` are comments.

</details>

### Observing TCP State with `ss`

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**`ss -tno`** — Show TCP (`-t`) connections, numeric (`-n`), with timer information (`-o`). **`ss -lnt`** — listening TCP sockets; Recv-Q = current accept queue fill, Send-Q = backlog limit. **`watch -n 0.5 'ss -s'`** — `watch` re-runs a command repeatedly (`-n 0.5` = every half a second); `ss -s` prints socket summary statistics; quotes keep it as one command. **`ss -tno state time-wait | wc -l`** — `state time-wait` filters to TIME_WAIT sockets; `|` (pipe) sends that output to `wc -l` which counts lines. **`netstat -s | grep -i retran`** — `netstat -s` prints protocol statistics; `grep -i retran` keeps only lines containing "retran" (any capitalisation).

</details>

```bash
# Show all TCP connections with state
ss -tno

# Show listening sockets and queue depths
ss -lnt
# Recv-Q = current accept queue fill
# Send-Q = backlog limit

# Watch connections accumulate under load
watch -n 0.5 'ss -s'

# See TIME_WAIT count
ss -tno state time-wait | wc -l

# See TCP retransmission statistics
netstat -s | grep -i retran
```

### Simulating TCP Network Issues with `tc`

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**`tc` (traffic control)** — A Linux tool to shape network traffic. **`sudo`** — run the command with administrator rights. **`qdisc` (queueing discipline)** — the rule deciding how packets wait and leave. **`dev eth0`** — the network interface to affect (`eth0`). **`root`** — attach at the top of the interface's queue. **`netem` (network emulator)** — a module that fakes bad conditions: `delay 100ms` (adds 100 ms), `loss 1%` (drops 1% of packets), `delay 50ms 10ms loss 0.5%` (50 ms delay with 10 ms **jitter** — random variation in delay — plus 0.5% loss). `add` creates a rule; `del` removes it.

**Exercise** — Add 1% packet loss between two services, measure p99 latency before and after, and watch retransmission counts rise with `netstat -s`.

**p99** — the delay 99% of requests beat; the slow tail. **Cross-region** — long-distance. **Latency histogram** — a chart of how many requests took each amount of time.

</details>

```bash
# Add 100ms latency to outgoing traffic (simulate cross-region)
sudo tc qdisc add dev eth0 root netem delay 100ms

# Add 1% packet loss
sudo tc qdisc add dev eth0 root netem loss 1%

# Add latency + loss + jitter
sudo tc qdisc add dev eth0 root netem delay 50ms 10ms loss 0.5%

# Remove the rule
sudo tc qdisc del dev eth0 root
```

**Exercise:** Add 1% packet loss between two services. Measure p99 latency before and after. Observe TCP retransmission counts in `netstat -s`. See how congestion control affects throughput.

### Observing Connection Pool Behaviour

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**HikariCP** — A popular Java library that manages database connection pools. **MXBean** — Java's standard way for a program to expose its internal numbers for monitoring.

**Code walkthrough (Java):**
- `HikariPoolMXBean pool = dataSource.getHikariPoolMXBean();` — ask the data source (the object that hands out connections) for its monitoring object and call it `pool`. The first word is the *type*; `=` stores the result.
- `System.out.println("..." + pool.getActiveConnections());` — print a line to the screen; `+` joins text and numbers; `.get…()` calls a method (a named action) that returns a number: connections in use, idle ones, total, and threads waiting for a connection.

**Exercise** — Shrink the pool to 2, send 20 concurrent requests of 100 ms each, watch `ThreadsAwaitingConnection` spike and the latency histogram widen; then use 20 and compare. **Concurrent** — at the same time.

</details>

```java
// HikariCP (common Java DB connection pool) metrics
HikariPoolMXBean pool = dataSource.getHikariPoolMXBean();
System.out.println("Active connections: "    + pool.getActiveConnections());
System.out.println("Idle connections: "      + pool.getIdleConnections());
System.out.println("Total connections: "     + pool.getTotalConnections());
System.out.println("Threads awaiting conn: " + pool.getThreadsAwaitingConnection());
```

**Exercise:** Set pool size to 2. Send 20 concurrent requests each taking 100ms. Observe `ThreadsAwaitingConnection` spike. Measure latency histogram. Then set pool to 20 and repeat.

---

## Failure Injection Lab

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure injection** — Deliberately breaking something in a test environment to see how the system reacts (also called chaos testing). **Lab** — a hands-on exercise.

</details>

### Lab: Network Partition Between Services

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Baseline latency** — Normal response time before trouble (5 ms here).

**`iptables`** — The Linux firewall tool. `sudo iptables -A OUTPUT -d <service_B_IP> -j DROP` — `-A OUTPUT` appends a rule for outgoing packets, `-d` matches a destination address, `-j DROP` means "silently discard". `<service_B_IP>` is a placeholder for B's real address. `-D` later *deletes* the same rule. **Silently discard** — no error message, just silence, imitating a partition.

**Steps** — Observe that A blocks with no error; watch **TCP retransmit** counts climb in `netstat -s`; measure when A's application **read timeout** fires versus when TCP would give up; remove the rule; verify A **recovers and reconnects**; then **fix** by setting a 5-second read timeout and observe detection after exactly 5 s.

</details>

1. Run two services (A calls B). Confirm baseline latency: 5ms.
2. Add iptables rule to drop all packets from A to B:
   ```bash
   sudo iptables -A OUTPUT -d <service_B_IP> -j DROP
   ```
3. Send request from A to B.
4. **Observe:** A blocks. No immediate error. Watch TCP retransmit in `netstat -s`.
5. **Measure:** how long until A's application-level read timeout fires? How long until TCP gives up (if no application timeout set)?
6. **Remove rule:** `sudo iptables -D OUTPUT -d <service_B_IP> -j DROP`
7. **Verify** A recovers and reconnects.
8. **Fix:** ensure A has a 5-second read timeout. Re-inject partition. Measure detection time: exactly 5 seconds now.

---

## Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Conceptual / Architecture / Quantitative** — Three kinds of exercise: explaining ideas, designing systems, doing sums.

**Bandwidth-delay product, 10 Gbps, 50 ms** — See section 12. **gRPC streams over HTTP/2 multiplexing** — many logical streams sharing 100 TCP connections. **0.5% packet loss** — 1 in 200 packets dropped; leads to HOL blocking on TCP. **SLO (Service Level Objective)** — a target, e.g. "99% of requests finish within 200 ms". **p99 < 200 ms** — 99% of requests faster than 200 ms. **Upstream services** — services your service calls (the same as *downstream* in this chapter, depending on viewpoint). **Sequentially** — one after another, so their times add.

**cwnd = 10 MSS (14,600 bytes)** — window size; **Mbps** — megabits per second. **`net.core.somaxconn = 128`** — accept queue cap.

</details>

**Conceptual:**
1. Why does TCP use a three-way handshake instead of a two-way handshake?
2. What is the purpose of TIME_WAIT? Why does it last 2×MSL?
3. Explain why a network partition looks like a timeout rather than an immediate error from the application's perspective.
4. What is the bandwidth-delay product? Calculate it for a 10 Gbps link with 50ms RTT.
5. Why does Nagle's algorithm hurt latency for request-response protocols?

**Architecture:**
6. A service makes 1,000 RPS to a downstream API. The downstream API is on the same datacenter (RTT 0.3ms). The service uses no connection pooling (new connection per request). Estimate the overhead of connection setup/teardown per second in milliseconds of CPU work.
7. Your gRPC service handles 50,000 concurrent streams over 100 TCP connections (HTTP/2 multiplexing). The network between your service and clients has 0.5% packet loss. What problem will you observe? Would HTTP/3 (QUIC) help?
8. Design the timeout strategy for a service that calls three upstream services sequentially, each with p99 latency of 50ms. The overall SLO is p99 < 200ms. How do you set timeouts for each call?

**Quantitative:**
9. A TCP connection has cwnd=10 MSS (14,600 bytes). RTT is 20ms. Bandwidth available is 1 Gbps. What is the effective throughput on this connection?
10. A server has `net.core.somaxconn = 128` and receives 500 connections/second during a spike. Each connection takes 10ms to process. How quickly does the accept queue fill up?

---

## Solutions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Solution** — The worked answer. Each uses math notation: `×` multiply, `≈` approximately equal, `≥` at least, `10⁹` = 1,000,000,000, `**bold**` for final answers.

</details>

### Exercise 4

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**BDP** — bandwidth × RTT. 10 Gbps = 10 × 10⁹ bits/s; × 0.05 s = 500 × 10⁶ bits; ÷ 8 = 62.5 MB (megabytes; 8 bits per byte). The TCP window must be at least that. **Default socket buffers (~128 KB)** — 128 KB ÷ 62.5 MB ≈ 0.2% link utilisation. **Utilisation** — fraction of capacity used. **Tuning** — raising buffer limits.

</details>

BDP = bandwidth × RTT = 10 Gbps × 0.05s = 10 × 10⁹ bits/s × 0.05s = 500 × 10⁶ bits = **62.5 MB**. To fully utilize a 10 Gbps link at 50ms RTT, the TCP window must be at least 62.5 MB. Default Linux socket buffers (~128KB) would achieve only 128KB / 62.5MB ≈ **0.2% link utilization** without tuning.

### Exercise 9

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Throughput = cwnd / RTT** — Each RTT can carry at most one window of data: 14,600 bytes ÷ 0.020 s = 730,000 bytes/s ≈ 730 KB/s ≈ 5.8 Mbps (× 8 bits). The 1 Gbps link is irrelevant: the window is the bottleneck. **Bottleneck** — the part that limits overall speed. To fill 1 Gbps, cwnd = 1 Gbps × 0.020 s ÷ 8 = 2.5 MB.

</details>

Effective throughput = cwnd / RTT = 14,600 bytes / 0.020s = **730 KB/s ≈ 5.8 Mbps**. The 1 Gbps bandwidth is irrelevant — the bottleneck is the window size divided by RTT. To achieve 1 Gbps, cwnd would need to be 1 Gbps × 0.020s / 8 = **2.5 MB**.

### Exercise 10

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Accept queue arithmetic** — 500 connections/s arrive, the app handles 1/10 ms = 100 accepts per second, so the queue grows by 400/s; a 128-slot queue fills in 128 ÷ 400 = 0.32 s. After that, new connections are dropped. **Spike** — sudden surge. *(A simplification: real servers use several threads, so they accept faster.)*

</details>

During the spike, connections arrive at 500/s, each taking 10ms. Connections completing handshake per second = 500. Rate of `accept()` calls the application can handle = 1/10ms = 100/s. Queue accumulates at 500 - 100 = **400 connections/second**. At backlog=128: queue fills in 128/400 = **0.32 seconds**. After that, new connections are dropped.

---

## Interview Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interview questions** — Questions commonly asked in engineering job interviews, graded by level. Beginner, Senior, Staff, Principal are job levels, each expected to know more than the last.

</details>

### Beginner

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**TCP vs UDP** — Reliable stream vs no-promise datagrams. **Port / socket** — a number picking a program; the OS handle for a connection end. **Three-way handshake** — the SYN, SYN-ACK, ACK exchange that opens a TCP connection. *(All explained fully in "Core Concepts" above.)*

</details>

- What is the difference between TCP and UDP?
- What is a port? What is a socket?
- What is the purpose of the TCP three-way handshake?

### Senior

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Congestion control** — slow start (exponential growth), congestion avoidance (linear growth), reaction to packet loss. **TIME_WAIT** — lingering closed sockets, with port exhaustion at high churn. **ECONNRESET** — the error from a RST. **Connection pooling** — reuse of connections. **Production** — live systems. *(All explained fully above.)*

</details>

- Explain TCP congestion control: slow start, congestion avoidance, and what happens on packet loss.
- What is TIME_WAIT and why does it exist? What problems does it cause in production?
- A service has `ECONNRESET` errors in production. What are the possible causes?
- What is connection pooling and why is it necessary for database clients?

### Staff

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Manifests** — Shows up as. A partition looks like a TCP-level timeout vs an application-level timeout. **Bandwidth-delay product** — data in flight needed to fill a link. **HTTP/2 over TCP vs HTTP/3 over QUIC** — HOL blocking difference under loss. **Dependencies** — other services you call. **Latency profile** — typical and worst-case delays of a service. *(Explained fully above.)*

</details>

- Explain how a network partition manifests at the TCP layer vs the application layer.
- What is the bandwidth-delay product? Why does it matter for high-throughput services?
- Compare HTTP/2 over TCP vs HTTP/3 over QUIC for a service with high packet loss. When would you choose QUIC?
- Design the timeout strategy for a microservice that calls five downstream dependencies with varying latency profiles.

### Principal

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cross-region** — between distant datacenters (200 ms vs 2 ms locally). **IoT (Internet of Things)** — everyday devices (sensors, cameras, thermostats) connected to the Internet. **10M concurrent connections** — ten million at once; **endpoint** — the network address clients connect to. **Custom UDP protocol** — building your own rules over UDP. **Scaling constraint** — a limit that stops growth. **Monitoring** — watching metrics. **Resilient** — keeps working despite faults. *(Others explained fully above.)*

</details>

- Your service has p99 latency of 2ms locally but 200ms cross-region. What TCP-level factors contribute to this difference? How would you architect the service to reduce cross-region latency?
- A production incident shows all services slowed down simultaneously for 30 seconds. Monitoring shows no service errors, only latency increases. What TCP-level phenomenon could cause this? How do you investigate?
- You are designing a protocol for 10M concurrent IoT device connections to a single endpoint. Evaluate TCP vs QUIC vs a custom UDP protocol. What TCP-level constraints would prevent TCP from scaling?
- Explain how TCP's congestion control contributes to correlated latency spikes across microservices during network congestion. How would you design a distributed system to be resilient to these correlated events?

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Summary** — A short recap. **Terms:** **IP** (unreliable best-effort routing); **TCP** (reliable ordered stream via the three-way handshake, sequence numbers and ACKs, RTO and fast retransmit, flow control with the receive window, and congestion control "slow start + **AIMD**" — *Additive Increase, Multiplicative Decrease*: grow by a fixed amount, cut by a fraction on loss); **connection cost** (1 RTT, amortised by pooling); **TIME_WAIT**; **common failures** (RST, half-open, accept-queue overflow, pool exhaustion); **partitions look like timeouts**; **UDP**; **QUIC**. **Topology** — the shape of how network devices are connected. **Coordination / medium** — see "Learning Objectives". *(All explained fully in earlier sections.)*

</details>

The network is the physical medium through which all distributed coordination flows:

- **IP** routes packets between hosts — unreliably, best-effort, across any topology
- **TCP** builds a reliable, ordered, bidirectional byte stream over IP via: three-way handshake (1 RTT, ISN exchange), sequence numbers + ACKs, retransmission (RTO + fast retransmit), flow control (receive window), and congestion control (slow start + AIMD)
- **Connection cost:** 1 RTT handshake — non-negotiable, must be amortized via connection pooling
- **TIME_WAIT:** a correctness guarantee that causes operational problems at high connection churn rates
- **Common failures:** RST (abrupt termination), half-open (crash without FIN), accept queue overflow (spike traffic), pool exhaustion (slow downstream)
- **Network partitions look like timeouts** — TCP retries for 13–30 minutes by default, not seconds
- **UDP** offers raw datagram delivery — used when loss is tolerable (DNS, video) or when custom reliability is needed (QUIC)
- **QUIC** combines transport + TLS handshake (1 RTT), eliminates head-of-line blocking, survives IP changes

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**✅** — A check mark: items you should now be able to explain. **Kernel / three-way handshake**, **connection pooling** (saves ~2 ms of overhead per request in a datacenter), **network partition looks like a timeout**, **sequence numbers and ACKs**, **TIME_WAIT**, **UDP vs TCP**, **QUIC on UDP**. *(All explained fully in earlier sections.)*

</details>

- ✅ What happens in the kernel during a TCP three-way handshake
- ✅ Why connection pooling eliminates ~2ms overhead per request in a datacenter
- ✅ Why a network partition doesn't immediately look like an error
- ✅ What sequence numbers and ACKs achieve and how retransmission works
- ✅ Why TIME_WAIT exists and what operational problems it causes
- ✅ When to use UDP over TCP and what you give up
- ✅ What QUIC improves over TCP and why it's built on UDP

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter 4 — DNS, HTTP & TLS** — The next lesson, about the application-layer protocols. **DNS** tells services where to find each other (name to address). **HTTP** defines the request-response structure. **TLS** encrypts the conversation. **Application protocols** — the languages programs speak over TCP. **Handler** — the code processing a request. **Thousands of times per second** — a busy service handles that many requests.

</details>

**Chapter 4 — DNS, HTTP & TLS.** You now understand the transport layer (TCP/UDP). The next layer up is the application protocols your services actually speak. DNS tells your service where to find other services. HTTP defines the request-response structure. TLS encrypts everything between them. Together, these are the complete picture of what happens before your service handler even sees the first byte of a request — a journey your code takes thousands of times per second.
