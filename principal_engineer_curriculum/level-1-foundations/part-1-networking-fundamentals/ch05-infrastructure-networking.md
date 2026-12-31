# Chapter 5 — Infrastructure Networking

## Difficulty

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson of this curriculum (a curriculum is simply a planned sequence of lessons). This is Chapter 5. It builds on Chapters 3 and 4, but the boxes like this one re-explain every term, so you can read it on its own.

**Difficulty level (Intermediate, Advanced)** — A label that tells you how hard the material is. *Intermediate* means "you should be comfortable with the basics first." *Advanced* means "this goes into fine detail that even many working programmers don't fully know." It is normal to read the tricky parts twice.

**The arrow `→` ("Intermediate → Advanced")** — Here an arrow means "goes from ... to ...". The chapter starts at an intermediate level and climbs to advanced by the end.

**Computer** — A machine that stores information and follows very precise instructions to transform it. Phones, laptops, and the big machines that run websites are all computers.
- *Analogy:* a tireless, extremely fast clerk who does exactly what a written instruction sheet says.

**Network** — A group of computers connected by cables, fibre-optic lines, or Wi-Fi so they can send each other messages.
- *Analogy:* a postal system between houses: each letter takes time to arrive and sometimes gets lost.

**Internet** — The giant worldwide network made by joining millions of smaller networks together. When you open a website, your request travels across the Internet to a computer somewhere else.

**Infrastructure** — The "plumbing and wiring" underneath an application: the machines, cables, and helper programs that make it possible for the application to run and be reached, but that are not the application's own features.
- *Analogy:* roads, water pipes and power lines of a city. Nobody visits a city to see the pipes, but nothing works without them.

**Networking** — Everything to do with computers talking to each other over a network: how messages are addressed, delivered, and answered.

**Infrastructure networking** — The title of this chapter. It means the "network plumbing" that sits between a user and your program: the traffic-directing machines (load balancers, proxies, gateways) that every request passes through on its way in and out.

</details>

Intermediate → Advanced

## Importance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Must Know** — A label meaning "every engineer working on large systems needs this; you cannot skip it".

**Computer / program / application (app)** — A *program* is a set of instructions that does a job. An *application* is a program (or a group of programs) that people actually use, like a banking app or an online shop. "Your code" means the application you wrote.

**Client** — The computer or program that *asks* for something. Your phone's browser asking for a web page is a client.

**Server** — A computer or program that *answers* requests and does work for clients. It is called a "server" because it *serves* them, the way a waiter serves a table.
- *Example:* you open a shopping website. Your browser is the client; a computer in a faraway building is the server that sends back the product page.

**Network / Internet** — Computers joined together so they can send messages; the Internet is the worldwide one. *(explained fully in "Difficulty" above)*

**Distributed system** — A service built from many computers that cooperate over a network so that, to the user, it looks like one service. Netflix, Google Search, and your bank's app are distributed systems.
- *Why it matters:* because the parts talk over a network, messages can be slow, lost, or delayed, so the system can fail in many more ways than a program on one computer.

**Reliable (reliability)** — A system is reliable if it keeps working correctly even when parts of it break or get very busy. A "reliable distributed system" is one that keeps serving users despite broken machines or overloaded networks.

**Traffic** — The stream of messages (requests and answers) travelling across a network. "Heavy traffic" means many messages at once, just like cars on a road.

**Traffic spike** — A sudden, sharp jump in the amount of traffic, for example when a celebrity tweets a link to your website and a million people click it in one minute.

**Network appliance** — A dedicated machine or program whose whole job is to handle network traffic in some way (forward it, filter it, translate it) rather than to run an application. The word "appliance" comes from home appliances: a toaster does one job.

**Load balancer** — A traffic director placed in front of several identical servers. When a request arrives, it picks one server to handle it, so that no single server gets overwhelmed.
- *Analogy:* the host at a restaurant who sends each new party to a table with a free waiter.

**Reverse proxy** — A server that sits in front of your application servers. Clients talk to the reverse proxy, and it passes each request on to the right application server and passes the answer back. The client never talks to the application servers directly.
- *Analogy:* a receptionist: visitors only ever deal with the receptionist, never with the staff behind the door.

**NAT gateway (Network Address Translation gateway)** — A machine that lets many computers with private (internal-only) addresses reach the Internet by borrowing one shared public address. It rewrites the "return address" on outgoing messages.
- *Analogy:* a company's mailroom that stamps the company's single street address on every employee's outgoing letters.

**Hop** — One step of a message's journey from one machine to the next. A message that passes through three machines on its way has made three hops. Each hop costs a little time and is one more thing that could break.

**Latency** — The delay between asking for something and starting to get the answer, usually measured in milliseconds (ms; one thousandth of a second, 0.001 s). A blink of an eye is about 100-300 ms.
- *Why it matters:* every hop adds a little latency, and the little delays add up.

**Connection** — An ongoing, agreed-upon channel between two computers over which they exchange messages in order (like a phone call, as opposed to dropping separate letters in a mailbox). Opening one takes some back-and-forth, so it is not free.

**Connection pool** — A set of connections that are opened once and kept alive so they can be *reused* for many requests, instead of opening a new one each time.
- *Analogy:* keeping a few phone lines already dialled and open rather than dialling from scratch for each question.

**Timeout** — A time limit. If an answer has not arrived within the limit (say 30 seconds), the waiting side gives up and treats the request as failed. Every hop has its own timeouts, and mismatched timeouts cause confusing errors.

**Fail / failure** — A part stops working correctly: it crashes, becomes too slow, or loses its network link. Engineers assume that anything can fail and design for it.

**Datacenter** — A large building full of thousands of computers, with power backups, cooling, and fast network links. Companies rent space in them, or build their own.

**Datacenter outage** — A situation where a whole datacenter becomes unavailable (power cut, network cut, fire). Systems that survive one have copies running in other datacenters.

**Prerequisite** — Something you must understand *before* learning something else. The sentence says: first understand how traffic reaches your application, and only then design systems that survive spikes and outages.

</details>

**Must Know** — You cannot build a reliable distributed system if you don't understand how traffic gets to your application. Between a client and your code, there are usually 3 to 5 networking appliances (load balancers, reverse proxies, NAT gateways). Each hop adds latency, manages connection pools, imposes timeouts, and can fail. Understanding this infrastructure is the prerequisite to designing systems that survive traffic spikes and datacenter outages.

## Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prerequisites** — Things you are expected to know before starting. This chapter lists Chapters 3 and 4; the entries below give you the minimum from each, from scratch.

**IP address** — A number that identifies one computer on a network, like a street address for houses. Example: `203.0.113.1` (four numbers from 0 to 255 separated by dots). Private networks use special internal ranges such as `10.x.x.x`.

**Packet** — A small chunk of data sent over a network. A big message is chopped into many packets, each labelled with where it came from and where it is going, like separate postcards.

**Protocol** — An agreed set of rules for how two computers talk, the way "say hello, state your business, say goodbye" are rules for a phone call. TCP, UDP, HTTP and TLS below are all protocols.

**Port** — A number from 0 to 65535 that picks one program on a computer, the way an apartment number picks one flat in a building. The IP address finds the building; the port finds the flat. Web servers usually listen on port 443 (secure) or 80.

**Network layers** — Networking is split into stacked layers, each with one job, so each can be built and replaced independently. Roughly: the bottom layers move bits over wires, the middle layers route packets between machines (IP), the Transport layer manages conversations between programs (TCP/UDP), and the top (Application) layer carries things like web pages (HTTP).
- *Analogy:* sending a parcel: you pack it (top layer), the courier company sorts it (middle), and trucks drive it (bottom).

**TCP (Transmission Control Protocol)** — A protocol that gives a *reliable, ordered* conversation: data arrives complete and in order, and lost packets are re-sent. It must set up a connection first (a "handshake"). Web pages, databases, and email use it.
- *Analogy:* a phone call where you confirm "did you get that?" after each sentence.

**UDP (User Datagram Protocol)** — A lighter protocol that just throws packets at the destination with no connection and no guarantee of arrival or order. Faster, used for video calls and games where speed beats perfection.
- *Analogy:* dropping postcards in a mailbox with no receipt.

**Connection** — A TCP conversation set up between two programs. It is identified by the addresses and ports on both ends. *(explained fully in "Importance" above)*

**NAT (Network Address Translation)** — Rewriting the addresses on packets as they pass through a device, so private internal addresses can share one public address. *(a "NAT gateway" is the machine that does it; explained in "Importance" above)*

**DNS (Domain Name System)** — The Internet's phone book. It turns a human-friendly name like `api.example.com` into the IP address a computer needs. **Resolution** is the act of looking a name up.
- *Example:* you type `example.com`; DNS answers `93.184.216.34`; your browser then connects to that address.

**HTTP (HyperText Transfer Protocol)** — The protocol web browsers and servers use. A client sends a *request* ("give me the page at /home") and the server sends back a *response* (the page, plus a status number such as 200 for OK).

**Multiplexing** — Sending several conversations at the same time over one connection, by interleaving their pieces, like several people sharing one phone line by speaking in short alternating bursts. HTTP/2 does this so one connection can carry many requests.

**TLS (Transport Layer Security)** — The encryption layer that makes `https://` secure. It scrambles the data so that anyone eavesdropping on the network sees only gibberish, and it proves the server is who it claims to be.

**Encryption** — Scrambling information using a secret key so only the intended receiver can read it, like writing in a code only you and your friend know.

</details>

Chapter 3 — Network Layers, TCP & UDP (ports, connections, NAT)
Chapter 4 — DNS, HTTP & TLS (resolution, multiplexing, encryption)

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Learning objective** — A statement of what you will be able to *do* after finishing the chapter. The seven numbered items are the skills this chapter builds.

**Load balancer (LB) / load balancing** — A traffic director in front of several identical servers that picks which server handles each request, so none is overloaded. *Load balancing* is the activity of doing that spreading.

**OSI layers, Layer 4 (L4) and Layer 7 (L7)** — The OSI model is a standard way of splitting networking into seven numbered layers, each with one job. *Layer 4* (Transport) deals with TCP/UDP: addresses and ports. *Layer 7* (Application) deals with the content of the conversation, like an HTTP request for a particular web page.
- *Analogy:* an L4 mail sorter reads only the address on the envelope; an L7 sorter opens the envelope and reads the letter.

**L4 vs L7 load balancing** — An L4 load balancer chooses a server using only addresses and ports. An L7 load balancer reads the request itself (its URL, headers, cookies) and chooses accordingly.

**Performance characteristics / use cases** — *Performance characteristics* means how fast it is, how much CPU it uses, and how much traffic it can handle. A *use case* is a typical situation where the tool is the right choice.

**SNAT / DNAT** — Two flavours of NAT (rewriting addresses on packets). *SNAT* (Source NAT) rewrites the "from" address. *DNAT* (Destination NAT) rewrites the "to" address. A load balancer in proxy mode does both: it changes "to" so the packet reaches a backend, and "from" so the answer comes back to it.

**Direct Server Return (DSR)** — A load balancing trick where the load balancer only handles incoming requests, while servers send their responses straight back to the client, skipping the load balancer.
- *Analogy:* you phone a shop's switchboard to place an order, but the delivery van comes straight to your door instead of going back through the switchboard.

**Reverse proxy** — A server that sits in front of application servers, receives all client requests, and forwards them on. *(explained fully in "Importance" above)*

**API (Application Programming Interface) / API Gateway** — An *API* is a defined way for one program to ask another to do something over a network (for example "get this user's profile"). An *API Gateway* is a special reverse proxy at the entrance to a company's APIs that also handles chores such as checking who is allowed in and limiting how often someone may call.

**Service discovery** — The mechanism by which programs find out the current address of other programs they need to call, because addresses keep changing. *Client-side* means the calling program looks the address up itself; *server-side* means a middle machine does it for the caller.
- *Analogy:* a phone directory that is always up to date.

**Static IP** — An IP address that is fixed and typed into a configuration file by hand. It "was replaced" because in cloud systems, machines come and go and their addresses change constantly, so hardcoded addresses go stale.

**Failure domain** — The group of things that all break together when one thing fails. If one NAT gateway serves your whole cluster, that gateway's problems are the failure domain.
- *Analogy:* all the flats on one circuit breaker lose power together.

**Egress** — Traffic leaving your network to the outside world (the opposite, **ingress**, is traffic coming in).

**Egress proxy** — A machine through which all outbound requests to the outside Internet are funnelled.

**Ephemeral port exhaustion** — *Ephemeral ports* are temporary port numbers a computer picks for its own end of each outgoing connection. There are only tens of thousands of them. *Exhaustion* means they all get used up, so no new outgoing connections can be made.
- *Analogy:* a hotel with only 65,000 room keys: when all are out, new guests are turned away.

**Cloud edge** — The outer boundary of a cloud provider's network, close to users, where traffic first enters. *Cloud* means renting computers from companies like Amazon (AWS), Google (GCP) or Microsoft (Azure) instead of owning them.

**Microservice** — One small program that does one narrow job (e.g. "handle logins"). A large application is built from many microservices that call each other over the network.

**HTTP request** — One message from a client to a server asking for something. *(see "Prerequisites" above for HTTP)*

**Load balancing algorithm** — The rule the load balancer follows to choose a server. Four are named here:
- **Round Robin** — take turns in order: A, B, C, A, B, C...
- **Least Connections** — pick the server currently handling the fewest open connections.
- **EWMA (Exponentially Weighted Moving Average)** — pick based on a smoothed average of recent response speed, where newer measurements count more than older ones.
- **Consistent Hashing** — turn something like the user's ID into a number and use it to always send the same user to the same server.

**Workload** — The kind and amount of work a system is given, e.g. "many tiny requests" versus "few huge video downloads". Different workloads suit different algorithms.

</details>

By the end of this chapter you will be able to:

1. Differentiate between Layer 4 (L4) and Layer 7 (L7) load balancing, including their performance characteristics and use cases.
2. Explain the mechanisms of L4 load balancing: SNAT/DNAT mode vs Direct Server Return (DSR).
3. Describe the role of a Reverse Proxy and an API Gateway, and how they differ from a simple load balancer.
4. Explain how Service Discovery works (Client-side vs Server-side) and why it replaced static IPs.
5. Identify the failure domains introduced by NAT gateways and egress proxies (e.g., ephemeral port exhaustion).
6. Trace the complete path of an HTTP request from a user's device through the cloud edge, load balancers, and into a microservice.
7. Choose appropriate load balancing algorithms (Round Robin, Least Connections, EWMA, Consistent Hashing) based on workload characteristics.

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**P1 incident** — An *incident* is an unplanned problem in a live system that affects users. "P1" means Priority 1, the most urgent level: drop everything and fix it.

**Metrics** — Numbers a system records about itself over time (how many requests it got, how many failed, how long they took), shown on dashboards so engineers can see what is happening.

**Service metrics vs client metrics** — *Service metrics* are what the server program itself records. *Client metrics* are what the callers experience. If a request never reaches the service (dropped on the way), the service sees nothing wrong but the client sees an error.
- *Example:* the service says "100% of the requests I received succeeded", while clients say "half of my requests failed". The missing requests died *between* them.

**Success rate / error rate; "100%" and "50%"** — A *percentage* is a part out of 100. If 50 of every 100 requests fail, the error rate is 50%. Success rate is the remainder.

**Infrastructure networking layer** — The traffic-directing machines between client and service (see the chapter introduction). The question "where is the problem?" is answered: probably in there.

**CPU utilization** — The percentage of time the processor (the chip that runs instructions) is busy. 20% means it is mostly idle. A system can drop connections while its CPU is idle if it runs out of some *other* resource, like ports.

**Port exhaustion / SNAT limits** — Running out of temporary port numbers (see "Learning Objectives"), which caps how many connections a load balancer or NAT gateway can keep open to one destination, whatever the CPU is doing.

**Autoscaling** — Automatically adding more servers when load rises and removing them when it falls.

**Health check** — A small automatic test a load balancer runs against a server to see whether it is working ("are you alive and ready?"). A *slow* health check means traffic may be sent to a server that is not ready, or that a recovered server is not noticed in time.

**Cold cache** — A *cache* is a small, fast store holding recently used answers so they need not be recomputed. *Cold* means it is empty, e.g. on a fresh server, so everything is slow until it fills up. *(compare "warm" = already filled)*
- *Why it matters:* newly added servers during autoscaling start cold, so they are slow at first, and errors briefly spike.

**Terminate TLS** — To *terminate* encryption means to decrypt incoming traffic at some machine. "At the edge, at the ingress controller, or at the pod" asks *which* machine in the chain should do the decrypting.
- *Why it matters:* the machine that decrypts needs CPU and can read the content; the machines after it may receive plain or re-encrypted traffic.

**Edge** — The outermost machines, nearest to users, where traffic first enters the system.

**Ingress controller** — A reverse proxy that is the front door of a Kubernetes cluster: it receives outside traffic and routes it to the right program inside.

**Kubernetes and pod** — *Kubernetes* is a popular system for running and managing many programs across many machines. A *pod* is its smallest unit: one running copy of a program (in a "container", a sealed package holding the program and what it needs). People often say "pod" to mean "one running instance of a service".

**API Gateway** — A reverse proxy at the entrance of APIs that also checks identity and limits call rates. *(explained in "Learning Objectives" above)*

**Downstream service** — A service that your service calls to get something done (e.g. the payment service calls the bank service; the bank service is downstream). If it is slow, the caller waits and piles up work, which can make the caller crash too.

**Crash** — A program suddenly stops running because of an error or because it ran out of resources.

**Vacuum / gauntlet (figures of speech)** — "Doesn't run in a vacuum" means it does not run in isolation: it is affected by everything around it. A *gauntlet* is a series of obstacles you must pass through, here the chain of network appliances.

</details>

When a P1 incident occurs and your service metrics show 100% success, but the client metrics show 50% errors, where is the problem? It is in the infrastructure networking layer. 

A Principal Engineer needs to understand this layer to answer:
- Why are we dropping connections even though CPU utilization is at 20%? (LB port exhaustion or SNAT limits)
- Why does autoscaling up cause a temporary spike in error rates? (Slow health checks, cold caches)
- Should we terminate TLS at the edge, at the ingress controller, or at the pod?
- Why did one slow downstream service cause our API Gateway to crash?

Software doesn't run in a vacuum. It runs behind a gauntlet of network appliances that dictate its reliability.

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mental model** — A simple picture in your head that helps you reason about something complicated. This one is "traffic cops".

**Traffic cop (analogy)** — A person at a junction who inspects vehicles and decides which road each takes. Each machine in this chapter plays that role for network messages: inspect, route, throttle (slow down or limit), and secure.

**Decouple** — To separate two things so that each can change without breaking the other.
- *Example:* you call "Pizza Palace" (the name) without caring which kitchen cooks your pizza. If one kitchen closes, the name still works.

**Identity vs physical location** — The *identity* of a service is its stable name or virtual address ("billing"). Its *physical location* is the exact machine currently running it, which changes. The traffic cops hide the second behind the first.

**Virtual IP (VIP)** — An IP address that does not belong to one specific machine but stands for a whole group; whoever answers it passes work to a real machine in that group.

**Server / pod** — The real computer (or running program copy) that does the work. *(Pod explained in "Why This Matters" above)*

**Inspect, route, throttle, secure** — *Inspect*: read the message. *Route*: decide where it goes. *Throttle*: limit how fast/how much is allowed. *Secure*: block bad traffic and encrypt/verify.

**Bottleneck** — The narrowest point in a pipeline that limits how much can flow through, like the neck of a bottle.
- *Why it matters:* every traffic cop is a bottleneck in waiting, because it has limits.

**State** — Information a machine has to remember about ongoing conversations (e.g. "connection #482 is going to server B"). Machines that remember state use memory, and if they lose it, connections break.

**CPU / memory** — The processor (does the work) and RAM (short-term workspace); both are finite on each appliance.

**Timeout configuration** — The settings that say how long to wait before giving up. *(see "Importance" above)*

**Network ports** — Numbered "doors" on a machine (see "Prerequisites" above). Each connection uses one, and there are only about 65,000 per address, which is why they can run out.

</details>

> **Infrastructure networking is a series of intelligent traffic cops. They decouple the identity of a service (its name or virtual IP) from its physical location (the specific server/pod). They inspect, route, throttle, and secure traffic. But every traffic cop is also a bottleneck: they maintain state, require CPU/memory, have timeout configurations, and consume network ports.**

---

## Intuition

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Analogy** — Explaining a hard idea using a familiar one. Here: a call centre (a company department where staff answer customer phone calls).

**Static routing (no load balancer)** — Customers know the direct phone number of each agent, like clients that have the exact address of each server written down. If an agent is away, their calls just ring forever; adding agents means re-sending every customer a new directory.

**1-800 number** — A single, public, toll-free phone number for a company. It plays the role of a single public address (for example a load balancer's address) that hides all the individual desks behind it.

**Switchboard operator (Layer 4 load balancer)** — Connects each caller to the next free line without listening to the conversation. Very fast because it does no thinking, but it cannot, for instance, notice that the caller needs Spanish.

**Concierge (Layer 7 load balancer / reverse proxy)** — Answers the call, listens to what the caller wants, then calls the right specialist and links the two calls. Slower, but the routing is smart.
- *Terms:* *Layer 4 / Layer 7* and *reverse proxy* were explained in "Learning Objectives" and "Importance" above.

**On hold; linking the calls** — The concierge keeps the caller waiting while it makes a *second* call to the agent, then joins them. In networking this means a layer 7 proxy keeps one connection to the client and opens a *separate* connection to the server.

**Service discovery (the roster)** — A shared up-to-date list of who is currently at their desk, so the switchboard and concierge know who can take calls. In real systems it is a registry of which servers are alive and their addresses.

**Clock in / clock out** — Servers announcing "I'm now available" and "I'm going away" to the registry.

</details>

Imagine you run a massive call center.

**Static Routing (No LB):** Customers have the direct desk phone numbers of your agents. If an agent goes to lunch or their phone breaks, the customer just hears ringing. To add an agent, you have to mail out new phone directories. 

**Layer 4 Load Balancer (The Switchboard):** Customers call one main 1-800 number. A fast switchboard operator blindly routes the call to the next available desk phone. They don't listen to the conversation; they just connect the wires. It's incredibly fast, but if the customer needs Spanish support, the operator doesn't know — they just connect the line.

**Layer 7 Load Balancer / Reverse Proxy (The Concierge):** Customers call the 1-800 number. The concierge picks up, says "Hello," and asks what the customer wants. Based on the answer ("I need billing support in Spanish"), the concierge puts the customer on hold, calls the specific bilingual billing agent, and links the calls. This takes more time, but routing is perfect.

**Service Discovery (The Roster):** How do the switchboard and concierge know who is currently at their desk? Agents clock in and out on a central roster. The operators constantly check this roster to know who is available.

---

## Visual Explanation

### The Request Journey (Internet to Microservice)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Request journey** — The path one message takes, step by step, from the user's device to the program that answers it, and back. The diagram is drawn in plain text characters (ASCII art): `│` and `▼` are the arrows showing direction downward, `←` points to a note about that box, and each `[ ... ]` is one machine or piece of software.

**User device / client** — The phone or laptop the person is holding, which starts the request. *(Client explained in "Importance" above.)*

**Public Internet** — The open worldwide network anyone can reach, as opposed to a private internal network.

**CDN (Content Delivery Network)** — A worldwide fleet of servers that keep copies of popular files (images, videos, scripts) close to users, so they load quickly from a nearby machine instead of from your faraway server.
- *Example:* a user in Paris gets your logo image from a CDN machine in Paris, not from your server in Virginia.

**Static assets / caching** — *Static assets* are files that do not change per user (images, style sheets). *Caching* means keeping a saved copy to hand out again instead of recomputing it.

**WAF (Web Application Firewall)** — A filter in front of a website that inspects requests and blocks attacks. A "firewall" is any security barrier that decides which traffic may pass.

**DDoS (Distributed Denial of Service)** — An attack where huge numbers of computers flood a site with requests so that real users cannot get through.

**SQLi (SQL injection)** — An attack where a hacker types database commands into a form field, hoping your program will run them. SQL is the language used to talk to many databases. The WAF looks for this kind of poisoned input.

**L7** — Layer 7, the Application layer: the machine understands the actual content of requests. *(explained in "Learning Objectives" above)*

**Cloud provider L4 LB; AWS NLB; GCP TCP LB** — A load balancer that works at Layer 4 (addresses and ports only), rented from a cloud company. *AWS NLB* is Amazon Web Services' Network Load Balancer; *GCP TCP LB* is Google Cloud Platform's equivalent. "Routes by IP/Port" means it chooses using only those, which makes it fast.

**VPC (Virtual Private Cloud)** — Your own private, walled-off section of a cloud provider's network. Machines inside can talk to each other, and outsiders can only enter through doors you open.

**Ingress controller** — The reverse proxy that is the front door of a Kubernetes cluster. *(explained in "Why This Matters" above)*

**Reverse proxy; Nginx; Envoy; ALB** — *Reverse proxy*: forwards client requests to the right backend. *Nginx* (say "engine-x") is a very popular free web server and proxy. *Envoy* is a modern proxy built for microservices. *ALB* is Amazon's Application Load Balancer, a Layer 7 load balancer.

**Terminate TLS; reads the HTTP path** — To *terminate TLS* is to decrypt incoming encrypted traffic at this point. The *HTTP path* is the part of a web address after the site name, e.g. `/login` in `example.com/login`. Once decrypted, the proxy can read it and route accordingly.

**Kubernetes cluster / internal network** — A *cluster* is a group of machines managed together by Kubernetes. The *internal network* is the private network among them.

**Service A, Service B; downstream dependency** — Two microservices. Service A calls Service B to get something done, so B is A's *downstream dependency* (something A depends on and calls onward).

**Service mesh sidecar** — A helper proxy that runs right next to every application copy and handles its network calls. *(covered fully in "7. Service Discovery" below)*

**Connection, timeouts, state** — The caption says every box keeps its own TCP connections, its own time limits, and its own memory of ongoing conversations. That is why each box is a place things can go wrong.

</details>

```
User Device (Client)
      │
      ▼  (Public Internet)
[ CDN / WAF Edge ]       ← Caches static assets, blocks DDoS/SQLi (L7)
      │
      ▼
[ Cloud Provider L4 LB ] ← AWS NLB / GCP TCP LB. Routes by IP/Port. Fast.
      │
      ▼  (Virtual Private Cloud)
[ Ingress Controller ]   ← L7 Reverse Proxy (Nginx, Envoy, ALB). Terminates TLS, reads HTTP path.
      │
      ▼  (Kubernetes Cluster / Internal Network)
[ Service A ]            ← Your application code
      │
      ▼
[ Internal L4/L7 LB ]    ← Or Service Mesh sidecar
      │
      ▼
[ Service B ]            ← Downstream dependency
```

Each `[ ]` is a distinct piece of infrastructure maintaining its own TCP connections, timeouts, and state.

---

## Core Concepts

### 1. Load Balancing Fundamentals

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Load Balancer (LB)** — A machine or program that spreads incoming requests across several servers. *(introduced in "Importance" above)*

**Network traffic; incoming** — Messages arriving from outside. "Incoming" traffic flows toward your servers.

**Backend server / the pool** — A *backend server* is one of the real servers that does the actual work. The *pool* is the group of them behind the load balancer.
- *Analogy:* a pool of taxi drivers waiting for a dispatcher to assign rides.

**Availability** — The fraction of time a service is up and answering. The LB improves it by not sending traffic to dead servers.

**Scalability** — The ability to handle more load by adding more machines. The LB makes it possible by spreading work evenly across them.

**Health check** — A recurring test the LB runs to see which backends are alive and ready. Two styles:

**Active health check** — The LB deliberately sends a *probe* (a small test request) to each backend on a schedule. Example: `GET /health` every 5 seconds.
- `GET` is the HTTP verb meaning "please give me this". `/health` is a path (address) that the backend's program deliberately answers with "I'm fine" or an error. This is called a *health endpoint* (an *endpoint* is a specific address a program answers).
- "If N consecutive probes fail, marked down; if M succeed, marked up": N and M are just placeholders for numbers you choose, such as 3 failures in a row. Requiring several in a row avoids reacting to one random blip.

**Passive health check / outlier detection** — Instead of sending test probes, the LB just watches the real user requests. A backend that keeps misbehaving (an *outlier*, one that stands out from the rest) is *ejected*, i.e. temporarily removed from the pool.
- *5xx errors:* HTTP responses carry a three-digit status code. Codes starting with 5 (500, 502, 503...) mean "the server had a problem". Codes starting with 4 mean "the client asked wrongly" (e.g. 404 Not Found).
- *Connection timeout:* the backend did not even accept the connection in time.
- *Trade-off:* no extra traffic, but some real users must hit the failure first.

</details>

A Load Balancer (LB) distributes incoming network traffic across a group of backend servers (the pool). Its primary goals are availability (don't send traffic to dead servers) and scalability (distribute work evenly).

**Health Checks:**
- **Active:** The LB periodically sends a probe (e.g., `GET /health` every 5 seconds). If N consecutive probes fail, the backend is marked down. If M probes succeed, it is marked up.
- **Passive (Outlier Detection):** The LB observes real traffic. If a backend returns 5xx errors or connection timeouts for real user requests, it is temporarily ejected from the pool.

### 2. Layer 4 (L4) Load Balancing

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Layer 4 / Transport Layer / OSI** — Layer 4 of the seven-layer OSI model is called the Transport Layer; it handles TCP and UDP, meaning addresses, ports, and connections. An *L4 load balancer* only looks at this information. *(OSI explained in "Learning Objectives" above)*

**Routing decision** — Choosing which backend gets a given packet or connection.

**5-tuple** — A *tuple* is just an ordered list of values. The 5-tuple is the five facts that uniquely identify one connection: (Source IP, Source Port, Dest IP, Dest Port, Protocol).
- *Source IP / Source Port:* the sender's address and the program door it sends from.
- *Dest(ination) IP / Dest Port:* the receiver's address and door.
- *Protocol:* TCP or UDP.
- *Example:* `(203.0.113.1, 51514, 198.51.100.1, 443, TCP)` means "that client, from port 51514, to this server's port 443, using TCP".
- *Why it matters:* the LB treats every distinct 5-tuple as one connection and sends all of its packets to the same backend.

**Terminate the TCP connection** — To be the machine at the end of a connection (the one that actually "answers the phone"), as opposed to just passing packets along. The text says some L4 modes do not terminate, while others keep two separate connections (client to LB, LB to backend). In every case the L4 LB never reads the *HTTP payload*.

**Payload** — The actual content inside a packet or message (the letter inside the envelope), as opposed to the header addressing information (the outside of the envelope).

**Throughput** — How much work or data passes through per second (for instance millions of connections, or gigabits of data per second). Contrast with latency (delay).

**Ultra-low latency / low CPU usage** — L4 does very little work per packet, so it adds almost no delay and uses little processor time.

**Millions of connections** — An L4 LB can keep track of millions of open connections at once because each one is just a small table entry.

**Use cases** — *Database load balancing* (spreading database traffic); *raw TCP/UDP streams* (traffic that is not web pages, such as game or custom protocols); *front door for L7 load balancers* (L4 sits first, handing connections to a fleet of smarter L7 proxies behind it). *AWS Network Load Balancer* is Amazon's L4 service.

**Limitations: URL path, cookies, sticky sessions, decrypted payload** — Because it never reads the content:
- It cannot route by *URL path* (e.g. `/api` to one group of servers, `/web` to another).
- It cannot read *cookies* (small labels a website stores in your browser) and so cannot do *sticky sessions* (always sending the same user to the same server by using a cookie).
- It cannot decide based on content that is encrypted, because only an L7 machine that terminates TLS can see the decrypted text.

</details>

Operates at the Transport Layer (OSI Layer 4). It makes routing decisions based entirely on the TCP/UDP 5-tuple: `(Source IP, Source Port, Dest IP, Dest Port, Protocol)`.

- **How it works:** It does not terminate the TCP connection (in some modes) or it maintains two separate TCP connections, but it **never looks at the HTTP payload**.
- **Performance:** Extremely high throughput, ultra-low latency, low CPU usage. Can handle millions of connections.
- **Use cases:** Database load balancing, raw TCP/UDP streams, acting as the front-door for L7 load balancers (e.g., AWS Network Load Balancer).
- **Limitations:** Cannot route based on URL path (`/api` vs `/web`), cannot look at cookies for sticky sessions, cannot terminate TLS and make decisions based on the decrypted payload.

### 3. Layer 7 (L7) Load Balancing

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Layer 7 / Application Layer** — The top layer, where the real meaning of the conversation lives (web pages, API calls). An L7 LB understands that content. *(explained in "Learning Objectives" above)*

**HTTP, gRPC, Redis, database protocols** — Different "languages" programs speak. *HTTP* is the web's language. *gRPC* is a fast modern way for services to call each other, built on HTTP/2. *Redis* is a very fast in-memory database/cache with its own protocol. Databases (MySQL, PostgreSQL) also have their own protocols. An L7 LB must understand the one it is balancing.

**Terminate TCP and TLS** — Be the endpoint of the client's connection and decrypt the encryption. It *must* do so because it cannot read encrypted traffic otherwise. *(terminate explained in "Why This Matters" above)*

**Decrypts; parses; HTTP headers** — *Decrypt*: unscramble. *Parse*: read a text and split it into meaningful pieces. *Headers* are labelled lines at the top of an HTTP message carrying extra information (e.g. `Host: api.example.com`, the type of content, login tokens).

**New TCP/TLS connection to the backend** — After deciding, the LB opens its *own* connection to the chosen server, so the request travels over two separate connections. *(See "The Request Journey" above.)*

**Path-based routing** — Choosing the destination by the URL path. Example: `/billing` goes to the Billing Service; `/users` goes to the User Service.

**Header-based routing; `x-version: v2`; canary pods** — Choosing based on a header. A custom header named `x-version` with value `v2` may mean "this request is from a tester". A *canary* is a small test deployment of a new version that gets only a trickle of traffic first (like canaries once used in mines to detect danger early). The LB sends requests with that header to the canary *pods*.

**Rate limiting** — Refusing or slowing callers who send too many requests per second, to protect the servers.

**Authentication validation** — Checking that the caller is who they claim to be (e.g. a valid login token) before forwarding.

**Header injection** — Adding extra headers to a message as it passes through (e.g. recording the caller's real IP address).

**Performance: CPU for parsing and TLS** — Decrypting and reading text for every request costs real processor time, so L7 is slower than L4.

**Nginx, HAProxy, Envoy, AWS ALB, Traefik** — Well-known products that act as L7 load balancers/proxies. Nginx and HAProxy are veterans (HAProxy can also do L4); Envoy is popular in microservice setups; ALB is Amazon's managed service; Traefik is a proxy that configures itself automatically in container environments.

</details>

Operates at the Application Layer (OSI Layer 7). It understands HTTP, gRPC, Redis, or database protocols.

- **How it works:** It **must** terminate the TCP connection and TLS session from the client. It decrypts the payload, parses the HTTP headers, makes a routing decision, and establishes a *new* TCP/TLS connection to the backend.
- **Capabilities:**
  - Path-based routing (send `/billing` to Billing Service, `/users` to User Service).
  - Header-based routing (send `x-version: v2` to canary pods).
  - Rate limiting, authentication validation, header injection.
- **Performance:** Slower than L4. Parsing HTTP and terminating TLS uses significant CPU.
- **Examples:** Nginx, HAProxy (can do both L4/L7), Envoy, AWS Application Load Balancer (ALB), Traefik.

### 4. Reverse Proxies & API Gateways

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Proxy** — A middleman that passes messages on behalf of someone else.

**Reverse Proxy** — A middleman standing in front of *servers*, representing them to clients. It forwards requests to servers, gives *anonymity* to the backend (outsiders never see the real servers' addresses), does *TLS termination*, and may do *caching* (remember popular answers).

**Forward Proxy** — The opposite: a middleman standing in front of *clients*, representing them to the Internet. A company's *corporate proxy* is a forward proxy: employees' web requests go through it so the company can allow or block sites.
- *Remember:* forward proxy protects/controls the clients; reverse proxy protects/serves the servers.

**All L7 load balancers act as reverse proxies** — Because they take the request, then make a second request to a backend on the client's behalf.

**API Gateway** — A reverse proxy with extra developer-oriented features, placed at the entrance of a company's APIs. It handles *cross-cutting concerns*, chores needed by every service so that no service has to implement them itself:
- *Rate limiting per API key:* an *API key* is a secret string identifying a calling customer; each key gets a per-second call allowance.
- *JWT validation:* a *JWT (JSON Web Token)* is a signed digital pass that proves who the caller is; the gateway checks that the signature is genuine and not expired.
- *Request/response transformation (XML to JSON):* converting data between formats. XML and JSON are two text formats for structured data; JSON is the modern favourite.
- *Billing integration:* counting usage per customer so they can be charged.

**Kong, Apigee, AWS API Gateway** — Real API gateway products: Kong (open-source), Apigee (Google), and Amazon's managed gateway.

</details>

- **Reverse Proxy:** A server that sits in front of web servers and forwards client requests to them. All L7 load balancers act as reverse proxies. They provide anonymity for the backend, TLS termination, and caching. (Contrast with a *Forward Proxy*, which sits in front of clients to control outbound internet access, like a corporate proxy).
- **API Gateway:** A reverse proxy with added developer-focused features. It handles "cross-cutting concerns": rate limiting per API key, JWT validation, request/response transformation (e.g., XML to JSON), and billing integration. Examples: Kong, Apigee, AWS API Gateway.

### 5. Load Balancing Algorithms

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Algorithm** — A step-by-step recipe for solving a problem. Here: how to pick a server.

**Healthy backend** — A server that currently passes its health checks.

**Round Robin** — Go through the servers in order, one request each: A, B, C, A, B, C, ...
- *Works best for:* *homogeneous* servers (all equally powerful) and requests that cost about the same.
- *Fails when:* costs differ. If some requests take 10 ms (milliseconds, thousandths of a second) and others take 5 s (seconds), a server may be handed several slow requests in a row while another sits idle.

**Least Connections** — Send the next request to the server that currently has the fewest active connections (conversations still open).
- *Best for:* *long-lived connections*, those that stay open a long time, like WebSockets (a connection kept open so both sides can send messages whenever they like, as in chat apps) and database connections, and for requests of varied cost.
- *Failure mode: "Thundering Herd"* — a freshly restarted, empty server looks like the best choice, so it is suddenly hit by all the new traffic at once, like a stampede. Fully explained in "Scenario 1" below.

**EWMA (Exponentially Weighted Moving Average)** — A way to track a number (here, response time) as a smoothed average where the *latest* measurements matter more than old ones. The LB combines this with the number of active connections, so it prefers servers that are both lightly loaded and fast right now.
- *Example:* if a server's last responses were 5 ms, 6 ms, 200 ms, the EWMA rises quickly and the LB sends it less traffic.
- *Envoy default:* Envoy's usual setting uses this approach. *Failure mode:* it has several settings and can be difficult to *tune* (adjust to work well).

**Consistent Hashing** — A *hash* is a function that turns any input (such as a user ID) into a number. Using that number to pick the server means the same key always goes to the same server, and when a server is added or removed, only a small share of keys move.
- *Best for:* *caches* (such as Redis and Memcached, fast in-memory stores) and *stateful workloads* (servers that keep per-user data in memory and so need the same user each time).
- *Failure mode:* a *hotspot*. If one user generates 90% of the traffic, the single server that owns that user is overwhelmed.

**Table columns** — "How it works", "Best for", "Failure Mode" describe each algorithm's method, ideal situation and main weakness.

</details>

How does the LB choose which healthy backend gets the next request?

| Algorithm | How it works | Best for | Failure Mode |
|-----------|--------------|----------|--------------|
| **Round Robin** | Sequential (A, B, C, A, B, C) | Homogeneous servers, requests of equal cost | Uneven load if some requests take 10ms and others take 5s |
| **Least Connections** | Sends to the backend with fewest active connections | Long-lived connections (WebSockets, DBs), varied request costs | "Thundering Herd" on a newly restarted, empty server |
| **EWMA (Exponentially Weighted Moving Average)** | Factors in both active connections and recent response latency | Modern microservices (Envoy default) | Can be complex to tune |
| **Consistent Hashing** | Hashes a key (e.g., User ID, IP) to map to a specific server | Caches (Redis/Memcached), Stateful workloads | Hotspots if one user generates 90% of traffic |

### 6. NAT and Egress Gateways

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Inbound (ingress) vs outbound (egress)** — *Ingress* is traffic entering your network. *Egress* is traffic leaving it. Egress is the focus here.

**Private IP address (`10.0.1.50`)** — An address that only works inside a private network and cannot be reached from the public Internet. Ranges beginning with `10.` are reserved for this.

**Public API (Stripe, Twilio)** — Services run by other companies that your program calls over the Internet. *Stripe* processes payments; *Twilio* sends text messages and phone calls.

**NAT Gateway (Network Address Translation)** — The machine through which private servers reach the Internet. Because they have no public address, it uses its own.

**SNAT (Source NAT)** — The gateway rewrites the *source* (the "from" address) of outgoing packets: the private IP is replaced by the gateway's public IP, and the source port is changed too. When the reply returns, the gateway looks up which private machine it belongs to and passes it back.
- *Analogy:* a mailroom that puts the company's address on employees' letters and keeps a list of who sent which, so replies reach the right desk.

**Ephemeral port** — A temporary port number picked automatically for the sender's side of one connection. It is freed once the connection ends.

**5-tuple recap** — Connection identity = (source IP, source port, destination IP, destination port, protocol). *(explained fully in "2. Layer 4 (L4) Load Balancing" above)*

**The Ephemeral Port Exhaustion Problem** — All your private machines share the gateway's single public IP. For connections to the same destination (`stripe.com:443`; the part after the colon is the port, 443 being the standard secure-web port), the destination IP, destination port and protocol are identical. The only thing left to vary is the source port, and a port number is limited to 16 bits (0-65535, about 65,000 values). So roughly 65,000 simultaneous connections to that one destination is the ceiling for your *entire cluster*.
- *Concurrent* means "at the same time".
- *Bad retry loop:* a piece of code that, when something fails, immediately tries again over and over, opening many connections. It can use up all the ports, and then *every* service sharing the gateway loses Internet access.
- *Note:* in practice an operating system only uses part of the 0-65535 range for ephemeral ports (Linux by default uses about 28,000: 32768-60999), so the real limit can be lower than "~65,000" unless it is widened.

</details>

Infrastructure networking isn't just about inbound traffic (Ingress); it's also about outbound traffic (Egress).

When private microservices (e.g., `10.0.1.50`) need to call a public API (e.g., Stripe, Twilio), they cannot route directly to the internet. Traffic goes through a **NAT Gateway** (Network Address Translation).

**SNAT (Source NAT):** The NAT Gateway rewrites the Source IP of the packet from the private IP to the NAT Gateway's public IP, and changes the Source Port.

**The Ephemeral Port Exhaustion Problem:**
A NAT Gateway has 1 public IP. A TCP connection is defined by the 5-tuple. When connecting to `stripe.com:443`, the Dest IP, Dest Port, and Protocol are fixed. Therefore, the NAT Gateway can only support ~65,000 concurrent connections to `stripe.com` across your *entire* cluster, because it only has 65,000 source ports available on its single public IP. If a bad retry loop in one service consumes all ports, *all* services lose internet access.

### 7. Service Discovery

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Service discovery** — How programs find each other's current addresses. *(introduced in "Learning Objectives" above)*

**Cloud environment; ephemeral servers** — In the cloud, servers are created and destroyed automatically all the time. *Ephemeral* means short-lived, so their IP addresses change constantly. *Pods* and *EC2 instances* (Amazon's rentable virtual servers) are examples.

**Fixed Load Balancer IP/DNS** — A stable address (an IP or a DNS name) that never changes, even though the servers behind it do.

**Server-Side Discovery** — The caller just calls the load balancer's stable address; the LB itself finds out the real backends.
- The LB asks a *registry* (a directory listing live servers and their addresses) or the *Kubernetes API* (the control interface of Kubernetes, which knows every pod).
- *Pros:* the client stays simple: just make an HTTP call.
- *Cons:* an *extra network hop* (one more machine the message passes through), and the LB can become a *bottleneck* (a congested choke point).

**Client-Side Discovery** — The caller itself asks the registry for the list of server IPs for `service-b` and picks one with its own balancing logic, then connects directly.
- *Service Registry examples:* *Netflix Eureka*, *Consul* (by HashiCorp), and *Zookeeper* (an Apache coordination service).
- *Client library:* a bundle of ready-made code your program includes. *Ribbon* is Netflix's old one; a *gRPC resolver* is the equivalent in gRPC.
- *Pros:* no extra hop; the client can make smart choices.
- *Cons:* every language your company uses (Java, Go, Python...) needs such a library, which is heavy to maintain.

**Service Mesh** — A layer of small proxies that handle all service-to-service communication, so the application code stays simple.
- *Sidecar:* a helper proxy deployed next to each application copy (like a motorbike's sidecar). *Envoy* is the usual sidecar.
- *`localhost:8080`:* `localhost` always means "this same machine", and `8080` is a port. So the application just calls its own sidecar, which forwards the call across the network.
- *Intercepts transparently:* grabs the traffic without the application knowing.
- *Control plane (Istio):* the "brain" program that tells all sidecars where everything is and what rules to follow. The sidecars that move the actual traffic are called the *data plane*. *Istio* is a widely used service mesh.
- *Pros:* no extra hop to a central LB, and no complex logic in your own code.

</details>

In a cloud environment, servers (pods/EC2 instances) are ephemeral. IPs change constantly. How do services find each other?

**Server-Side Discovery:**
- Client calls a fixed Load Balancer IP/DNS.
- The Load Balancer queries a registry (or Kubernetes API) to know the backend IPs.
- **Pros:** Client is simple (just make an HTTP call).
- **Cons:** Extra network hop. LB becomes a bottleneck.

**Client-Side Discovery:**
- Client queries a Service Registry (e.g., Netflix Eureka, Consul, Zookeeper) to get a list of IPs for `service-b`.
- Client library (e.g., Ribbon, gRPC resolver) picks an IP using its own load balancing logic and connects directly.
- **Pros:** No extra network hop. Client can make smart routing decisions.
- **Cons:** Requires complex client libraries in every language your company uses (Java, Go, Python).

**Service Mesh (The Modern Compromise):**
- A local proxy (sidecar, e.g., Envoy) is deployed alongside every instance of your app.
- Your app makes a simple call to `localhost:8080`.
- The sidecar transparently intercepts it, handles the discovery (via a control plane like Istio), and routes it directly to the destination sidecar.
- **Pros:** No extra hop across the network, no complex logic in the application code.

---

## Deep Dive

### How L4 Load Balancing Actually Works: Proxy vs DSR

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Packet** — A small labelled chunk of data on a network. *(explained in "Prerequisites" above)* "Hits the LB" means arrives at the load balancer.

**Backend** — The real server that does the work behind the LB.

**Proxy Mode (SNAT + DNAT)** — The LB acts as a middleman and rewrites both addresses on packets.
- *Example addresses:* client `203.0.113.1`, LB `198.51.100.1`, backend `10.0.0.5`. These are special documentation-example addresses, not real machines.
- *Terminates TCP / opens a new connection:* the client's connection ends at the LB; the LB starts a second, separate one to the backend.
- *DNAT (Destination NAT):* rewrite where the packet is *going* (LB's address to the backend's). *SNAT:* rewrite where it is *coming from* (client's address to the LB's). *(both defined in "Learning Objectives" above)*
- *Problem 1:* the backend sees only the LB's address as the sender, so it loses the original client IP. *Workaround: the PROXY protocol*, a small agreed format in which HAProxy (a popular load balancer) prefixes each connection with a line stating the real client address.
- *Problem 2:* *Response traffic* (answers) usually is much larger than requests (a tiny request for a movie, a huge video back), and in this mode all of it flows back through the LB. Its *outbound bandwidth* (the volume of data it can send per second) becomes the *bottleneck*.

**Direct Server Return (DSR)** — The LB handles only the incoming request; the backend answers the client directly.
- *VIP (Virtual IP):* the shared public address representing the whole group. *(explained in "Mental Model" above)*
- *MAC address:* a unique hardware ID burned into each network card, used for delivery *within a single local network*, like a flat number within one building. IP addresses are for long-distance addressing; MAC addresses for the last local leg. In DSR the LB changes only the MAC (the delivery slot), leaving the destination IP as the VIP.
- *Loopback interface:* a virtual network connection that a machine has to itself. The backend is set up so that it accepts packets addressed to the VIP *on that loopback*, without announcing the VIP to the network, so it treats the packets as its own.
- *The Magic:* the reply is stamped as coming from the VIP, which is exactly the address the client expects, and is sent *directly* to the client, bypassing the LB.
- *Result:* massive scalability. The LB only sees tiny requests while huge responses flow straight to the Internet.
- *Maglev (Google) and GLB (GitHub's Load Balancer):* real large-scale software load balancers that use these ideas.
- *Trade-off (not in the chapter):* because the LB never sees the replies, it cannot read or modify them, which is why DSR is an L4-only technique.

</details>

When a packet hits an L4 LB, how does it reach the backend?

**1. Proxy Mode (SNAT + DNAT):**
- Client `203.0.113.1` connects to LB `198.51.100.1`.
- LB terminates TCP. Opens a new TCP connection to Backend `10.0.0.5`.
- LB must rewrite both Destination IP (DNAT) and Source IP (SNAT).
- **Problem:** Backend sees the LB's IP as the source. It loses the original Client IP. (Workaround: HAProxy PROXY protocol).
- **Problem:** All response traffic (which is usually much larger than request traffic, e.g., video streaming) must flow back through the LB, bottlenecking the LB's outbound bandwidth.

**2. Direct Server Return (DSR):**
- Client connects to LB Virtual IP (VIP).
- LB changes the Destination MAC address to the backend's MAC address, but leaves the Destination IP as the VIP.
- The backend server is configured to accept traffic for the VIP on a loopback interface.
- **The Magic:** When the backend responds, it bypasses the LB entirely and sends packets directly to the Client.
- **Result:** Massive scalability. The LB only processes tiny incoming requests, while massive outgoing responses flow directly to the internet. Used heavily by Google (Maglev) and GitHub (GLB).

### Connection Pooling Between Proxies

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Connection pool** — A set of connections kept open and reused. *(explained fully in "Importance" above)*

**Ingress (Nginx) -> Service A** — The arrow `->` reads "sends requests to". Nginx, the front proxy, forwards to Service A.

**TCP/TLS handshake tax** — Before data flows, TCP needs a few message round trips to set up a connection, and TLS needs more to agree on encryption keys. This "setup cost" is paid on every *new* connection, hence reusing them saves time.

**Keep-alive** — A setting that keeps a connection open after a request finishes, so the next request can use it. A connection sitting unused is *idle*; the *idle timeout* is how long it may sit before being closed.

**Race condition** — A bug that appears when two things happen at nearly the same moment and the result depends on who wins by a hair. Here: the proxy decides to reuse the connection at nearly the exact moment the server decides to close it.

**The timeline** — *T=59.9s* means 59.9 seconds after the connection last became idle. The proxy sends a request just before the server's 60-second timer rings; the request is still *in flight* (travelling, not yet arrived) when the server closes.
- *Same timeouts (60 s and 60 s):* both sides use the same limit, so a collision is only a matter of timing.

**TCP RST / FIN** — Two ways of closing a TCP connection. *FIN* is a polite "I'm done". *RST* (reset) is an abrupt "forget this connection".

**Socket** — One end of a network connection as seen by a program (like one handset of a phone call). A *closed socket* cannot accept data.

**502 Bad Gateway** — An HTTP error status code meaning "I'm a proxy and I got a bad or no answer from the server behind me".

**Downstream / upstream** — Direction words for the call chain. *Note:* this chapter uses "downstream server" for the backend that the proxy calls. Many tools (including Nginx's own configuration) say "upstream" for that same backend, so be careful when reading other documentation: the words depend on which way "stream" is thought to flow.

**The Rule** — The backend's idle timeout must be *longer* than the proxy's (e.g. proxy 60 s, backend 65 s). Then the proxy always gives up on an idle connection first, and never reuses one that the backend is about to close.

</details>

Consider the architecture: `Ingress (Nginx) -> Service A`.
Nginx maintains a connection pool to Service A to avoid the TCP/TLS handshake tax (as learned in Chapter 4).

**The Race Condition (HTTP/1.1 Keep-Alive Drop):**
- Nginx has an idle connection to Service A.
- Service A's keep-alive timeout is configured to 60 seconds. Nginx's timeout is configured to 60 seconds.
- At T=59.9s, Nginx decides to reuse the connection and sends an HTTP request.
- At T=60.0s, the packet is in flight. Service A's timer expires, and it sends a TCP RST (or FIN) to close the connection.
- The request arrives at Service A on a closed socket and is dropped. Nginx returns a `502 Bad Gateway`.
- **The Rule:** The downstream server (Service A) must *always* have a longer idle timeout than the upstream proxy (Nginx). e.g., Nginx=60s, Service A=65s.

---

## Real-World Example

### Tracing a Request through the Cloud Edge

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trace (tracing a request)** — Following one request step by step through every machine it touches.

**`POST https://api.example.com/login`** — A request in HTTP form. `POST` is the verb meaning "send this data to the server" (here the username and password). `https://` means HTTP with TLS encryption. `api.example.com` is the host name. `/login` is the path.

**Microservices app / cloud edge** — An application built from many small services, with a CDN/edge in front. *(microservice and cloud edge explained in "Learning Objectives" above)*

**DNS** — The phone book that turns names into IP addresses. **Route53** is Amazon's DNS service. *(DNS explained in "Prerequisites" above)*

**Anycast** — A trick in which the same IP address is announced from many locations around the world; the Internet automatically delivers each user's packets to the nearest one.
- *Analogy:* the same emergency number 911 reaching your nearest call centre wherever you are.
- *Note:* strictly, anycast is used by Amazon's DNS servers and edge network; which edge location a user is sent to is decided through that anycast plus DNS routing, so "Route53 uses Anycast to route the user" is a simplification.

**AWS Edge location** — One of Amazon's many small sites around the world close to users, e.g. London.

**CloudFront** — Amazon's CDN. **WAF** — filter that blocks attacks. *(both explained in "The Request Journey" above)*

**SQL injection** — Poisoned input meant to trick a database. *(explained in "The Request Journey" above)*

**Forwards it over AWS's internal backbone** — Instead of going across the messy public Internet, the traffic uses Amazon's own private fast cables ("backbone" = main high-capacity network).

**Regional ALB; Host header; routes** — Amazon's L7 load balancer in one geographic *region*. The *Host header* is the HTTP header naming which site was requested, so a single machine can serve many sites. The LB reads it and the path to choose a destination.

**Terminates TLS *again*** — Each hop that reads HTTP must decrypt and then usually re-encrypt, so TLS is terminated several times, each costing CPU.

**Kubernetes Ingress NodePort** — A *node* is one machine in a Kubernetes cluster. A *NodePort* is a port opened on every node so outside traffic can enter the cluster; the Ingress controller listens behind it.

**Ingress Controller (Nginx)** — Does L7 routing inside the cluster. It uses *Kubernetes Endpoints* (Kubernetes' live list of addresses of the pods behind a service) to pick a specific *pod IP* for `auth-service` (the microservice that handles logins).

**kube-proxy (L4, via iptables/eBPF)** — A Kubernetes component on every node that directs traffic for a service to the right pod, using kernel features: *iptables* (Linux's built-in packet-rewriting rules) or *eBPF* (a way of running small safe programs inside the Linux kernel; see "Performance Considerations" below). *Kernel* means the core of the operating system. A *worker node* is a machine that actually runs application pods.

**Istio Sidecar (Envoy, L7)** — The helper proxy in the pod. It *intercepts* the traffic, records *metrics* (numbers about requests), checks *authorization policies* (rules about who may call whom), then hands it to the *application container* over `localhost`. *(service mesh explained in "7. Service Discovery" above)*

**TCP connection termination and creation** — Each hop ends one connection and opens another, so a single user call may pass through about four. If any hop has wrong *timeouts, buffer sizes* (the memory set aside to hold in-transit data), or *connection limits*, the request fails.

</details>

Let's trace a user logging into a modern microservices app: `POST https://api.example.com/login`

1. **DNS & Anycast:** The user resolves `api.example.com`. Route53 uses Anycast to route the user to the nearest AWS Edge location (e.g., London).
2. **CloudFront / WAF (L7 Edge):** The TCP/TLS connection terminates in London. The WAF inspects the payload for SQL injection. It realizes `/login` is an API call, not a cached image. It forwards it over AWS's internal backbone.
3. **AWS Application Load Balancer (ALB, L7):** The request hits the regional ALB. The ALB terminates TLS *again*. It reads the Host header and path, and routes traffic to the Kubernetes Ingress NodePort.
4. **Ingress Controller (e.g., Nginx, L7):** Nginx inside Kubernetes terminates TLS *again*. It looks at the path `/login` and uses its internal knowledge of Kubernetes Endpoints to select a specific pod IP for the `auth-service`.
5. **kube-proxy (L4, via iptables/eBPF):** Transparently ensures the packet reaches the correct physical worker node.
6. **Istio Sidecar (Envoy, L7):** Inside the pod, Envoy intercepts the traffic, records metrics, checks authorization policies, and finally forwards it to the application container via `localhost`.

**The takeaway:** A single API call might undergo 4 distinct TCP connection terminations and creations before hitting your code. If any link in this chain has misconfigured timeouts, buffer sizes, or connection limits, the request fails.

---

## Failure Scenarios

### Scenario 1: The Thundering Herd on Restart

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure scenario** — A written-out story of how a system breaks: *Setup* (the starting situation), *Event* (the trigger), *Mechanism* (step-by-step what goes wrong), *Fix* (the cure).

**`payment-service` / instance** — A made-up service that handles payments. An *instance* is one running copy. Ten instances share the work.

**Least Connections** — Routing to whichever server has the fewest open connections. *(explained in "5. Load Balancing Algorithms" above)*

**Restarted by Kubernetes** — Kubernetes automatically starts a replacement if a program crashes.

**Active connections: 0 vs 500** — The fresh instance has none; the others have 500 each. To the "fewest connections" rule, the empty one looks like an ideal target.

**Thundering Herd** — Many requests all rushing at one resource at the same moment, like a stampede through a single door.

**Cold caches** — Empty fast stores. *(explained in "Why This Matters" above)* **DB connection pool** — The set of already-open connections to the *database* (the program that stores data permanently) that the service reuses; at start it is empty, so every request must first open a connection, which is slow.

**Health check fails, crashes again** — Overwhelmed, the instance answers its health check too slowly, is declared unhealthy, and restarts, then the cycle repeats.

**Slow Start** — An LB feature that gives a new server only a small *weight* (share of traffic) and raises it gradually. **Weight** is a number saying how big a share a server gets.

**Use EWMA instead** — EWMA also takes response speed into account, so a cold, slow server naturally gets less. *(explained in "5. Load Balancing Algorithms" above)*

</details>

**Setup:** You have 10 instances of `payment-service`. The LB uses "Least Connections" routing.
**Event:** Instance #4 crashes and is restarted by Kubernetes.
**Mechanism:** 
1. Instance #4 comes up clean. It has 0 active connections. The other 9 instances have 500 connections each.
2. The LB sees #4 is healthy and has the "Least Connections".
3. The LB routes 100% of new traffic to Instance #4 to balance the cluster.
4. Instance #4's caches are cold. Its DB connection pool is empty. It is immediately crushed by load, times out, fails its health check, and crashes again.
**Fix:** Use "Slow Start" algorithms in the LB (gradually increase weight for new servers) or use EWMA instead of raw connection counts.

### Scenario 2: The Health Check Storm

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**API Gateway** — A reverse proxy that checks and routes API calls. *(explained in "4. Reverse Proxies & API Gateways" above)* A "cluster of 50" means 50 copies working together.

**Backend microservice instances** — The 1,000 real servers behind the gateways. *(microservice explained in "Learning Objectives" above)*

**Active health check `GET /health` every 1 second** — Each gateway probes every backend each second to detect failures quickly. *(explained in "1. Load Balancing Fundamentals" above)*

**The arithmetic: 50 × 1,000 × 1 = 50,000** — The `*` sign means multiplication. 50 gateways, each checking 1,000 backends, once per second, is 50,000 checks per second.
- *Requests per second (RPS):* the usual unit for how busy a service is. 50,000 RPS of nothing but health checks is a lot.

**Full mesh** — A pattern where every machine connects to every other machine, so the number of links explodes (50 × 1,000 here).

**CPU spent on checks** — The backends use processor time answering checks, leaving less for real users. It amounts to the gateways accidentally attacking their own backends.

**Passive health checking / Consul agents** — Passive = judge by real traffic. *Consul agents* are small programs on each machine that check *locally* and share the result via the registry, so the checks do not scale as gateways × backends. *(Consul explained in "7. Service Discovery" above)*

</details>

**Setup:** You have a cluster of 50 API Gateways routing traffic to 1,000 backend microservice instances.
**Event:** To ensure fast failover, you configure active health checks: `GET /health` every 1 second.
**Mechanism:**
1. Every API Gateway independently checks every backend instance.
2. Load = 50 Gateways * 1,000 instances * 1 check/sec = 50,000 requests per second.
3. The backend instances spend all their CPU answering health checks instead of serving user traffic.
**Fix:** Use passive health checking (outlier detection) and decouple active health checks (e.g., Consul agents check locally, not a full mesh of proxies).

### Scenario 3: L4 SNAT Port Exhaustion

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Batch processing job** — A program that works through a large pile of tasks in the background rather than answering a live user, e.g. processing a million records overnight.

**Scales up to 500 pods; queue** — It adds more copies to finish faster. A *queue* is a waiting line of tasks stored for workers to pick up one by one.

**External vendor API over the internet via a single NAT Gateway** — The pods call another company's service, with all outbound traffic leaving through one gateway with one public IP. *(NAT gateway explained in "Importance" above; SNAT in "6. NAT and Egress Gateways" above)*

**The arithmetic** — 500 pods × 150 concurrent requests = 75,000 simultaneous connections to `api.vendor.com:443`. The gateway has only 65,535 ports (the biggest number a 16-bit port can hold) for that single IP.

**Port 65,536 attempts... dropped silently or RST** — The 65,536th connection has no free port, so the gateway either ignores it (the pod waits until timeout) or answers with a reset (TCP RST; see "Connection Pooling Between Proxies"). The pods see mass *timeouts*.

**Fix: multiple NAT gateways / multiple public IPs** — Each extra public IP supplies another full set of ports.

**HTTP Keep-Alive connection pooling; multiplex** — Reuse a few hundred connections and send many requests over them in an interleaved fashion, so 75,000 requests do not need 75,000 connections. *(multiplexing explained in "Prerequisites" above)*

</details>

**Setup:** A batch processing job scales up to 500 pods to process a queue. They all make API calls to an external vendor API over the internet via a single NAT Gateway.
**Mechanism:**
1. 500 pods * 150 concurrent requests each = 75,000 concurrent connections to `api.vendor.com:443`.
2. The NAT Gateway only has 65,535 ephemeral ports for its single public IP.
3. Port 65,536 attempts to open a connection. The NAT Gateway drops it silently (or sends RST).
4. The pods experience massive timeouts.
**Fix:** Provision multiple NAT Gateways (or assign multiple public IPs to the NAT gateway) and ensure the application uses HTTP Keep-Alive connection pooling so 75,000 requests multiplex over a few hundred TCP connections.

---

## Performance Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Performance** — How fast and how efficiently a system works.

**Latency overhead; `< 0.1ms`; `0.5ms - 2ms`** — *Overhead* is extra time added by a component. `<` means "less than". `ms` is a millisecond (0.001 s), so L4 adds under a tenth of a thousandth of a second; L7 adds half to two thousandths. *Service mesh adds this twice* since two sidecars (client-side and server-side) handle each call. *(latency explained in "Importance" above)*

**Parsing; TLS termination** — Reading and understanding HTTP text, and decrypting. Both cost CPU time.

**Buffer** — A temporary holding area in memory for data in transit. *Buffer bloat* in this chapter means proxies holding huge amounts of data in memory. *Note:* "bufferbloat" more commonly refers to a different problem of oversized queues in network devices causing delay, so the term is used loosely here.

**Fast client, slow backend** — If data arrives faster than it can be delivered, the proxy stores the surplus in memory. Under load, memory fills.

**Slowloris attack** — A denial-of-service attack in which the attacker opens many connections and sends data extremely slowly, keeping them occupied and exhausting the server's capacity (connections and memory).

**eBPF (Extended Berkeley Packet Filter)** — A technology that lets small, safety-checked programs run *inside* the Linux kernel, so packets can be handled without leaving it.
- *Cilium:* a Kubernetes networking tool built on eBPF.
- *Linux kernel:* the core of the Linux operating system.
- *TCP/IP stack:* the operating system's complete set of code for TCP and IP handling.
- *User space:* the normal area where ordinary programs (such as Nginx) run, as opposed to the kernel. Crossing between the two costs time, which eBPF avoids.

</details>

- **Latency Overhead:** A highly optimized L4 LB adds < 0.1ms. An L7 proxy adds 0.5ms - 2ms due to HTTP parsing and TLS termination. A service mesh adds this *twice* (client sidecar + server sidecar).
- **Buffer Bloat in Proxies:** If an LB reads data from a fast client and writes to a slow backend, it buffers the data in memory. Under a slowloris attack or heavy load, proxy memory exhausts.
- **eBPF (Extended Berkeley Packet Filter):** Modern infrastructure networking (like Cilium in Kubernetes) uses eBPF to route packets directly in the Linux kernel, bypassing the heavy TCP/IP stack in user-space proxies, dramatically lowering latency.

---

## Trade-offs

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trade-off** — A choice where gaining something means giving up something else. Every row of the table pairs the benefit (Pros) of an option with its cost (Cons).

**L4 vs L7 LB** — L4: cheaper and faster, handles *massive scale* (huge numbers of connections), but is "blind": it cannot route by URL or support *sticky sessions*. *(explained in "2. Layer 4 (L4) Load Balancing" above)*

**Active vs Passive Health Checks** — Active detects failures before a user is hurt, but creates **O(N*M)** traffic. *Big-O notation* describes how work grows with size: O(N*M) means work grows in proportion to N times M (number of checkers times number of targets), so doubling both quadruples it. Passive needs no extra traffic but some real users must fail first.

**Edge TLS termination vs End-to-end TLS** — *Edge termination:* decrypt at the front door and send plain traffic inside; simpler, and takes load off the backends (*offload* = move the work elsewhere). *End-to-end:* keep encryption all the way to the backend. It is required by strict compliance rules and by the *Zero Trust* idea ("never trust traffic just because it is inside your network").
- *Compliance (PCI/HIPAA):* legal/industry rules. PCI-DSS covers payment card data; HIPAA covers US health records.
- *mTLS (mutual TLS):* both sides present certificates (digital IDs) to prove who they are, not just the server. It needs lots of certificates to be issued and rotated, which is the complexity mentioned.

**Server-Side vs Client-Side Discovery** — Server-side keeps clients "dumb" (simple) and *language-agnostic* (works with any programming language); client-side removes a hop and the LB bottleneck. *(explained in "7. Service Discovery" above)*

</details>

| Decision | Pros | Cons |
|----------|------|------|
| **L4 vs L7 LB** | L4 is cheaper, faster, handles massive scale. | L4 is blind. Cannot route by URL, cannot do sticky sessions. |
| **Active vs Passive Health Checks** | Active detects failures before a user is impacted. | Active creates O(N*M) traffic. Passive requires some users to fail first to detect the outlier. |
| **Edge TLS Termination vs End-to-End TLS** | Edge is vastly simpler to manage; offloads CPU from backends. | End-to-end (Zero Trust) is required for strict compliance (PCI/HIPAA) but requires complex mTLS management. |
| **Server-Side vs Client-Side Discovery** | Server-side keeps clients dumb and language-agnostic. | Client-side removes a network hop and LB bottleneck. |

---

## Alternatives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Alternative** — A different way to do the same job. The table compares *Traditional* with *Modern Cloud Native* (designed from the start for cloud and container environments).

**Ingress** — Entry point for inbound traffic. *(explained in "6. NAT and Egress Gateways" above)* Traditional: **F5 Big-IP**, an expensive *hardware appliance* (a physical box) load balancer. Modern: software options — Envoy, *Nginx Ingress* (Nginx run as a Kubernetes ingress controller) and Traefik.

**Service Discovery** — Traditional: *static IPs in config files* (addresses typed by hand into text files that configure programs). Modern: *Consul*, and *Kubernetes DNS (CoreDNS)*, where *CoreDNS* is the name server in Kubernetes that turns service names into addresses.

**L4 Load Balancing** — Traditional: hardware appliances. Modern: *IPVS* (IP Virtual Server, a load balancing feature built into the Linux kernel) and cloud-native L4 LBs like AWS NLB.

**Service-to-Service** — Traditional: an *internal hardware LB* sitting between internal services. Modern: a *service mesh* such as *Istio* or *Linkerd* (a lighter mesh project). *(service mesh explained in "7. Service Discovery" above)*

</details>

| Component | Traditional | Modern Cloud Native |
|-----------|-------------|---------------------|
| **Ingress** | Hardware F5 Big-IP | Software Envoy, Nginx Ingress, Traefik |
| **Service Discovery** | Static IPs in config files | Consul, Kubernetes DNS (CoreDNS) |
| **L4 Load Balancing** | Hardware Appliances | IPVS, cloud native L4 LBs (AWS NLB) |
| **Service-to-Service** | Internal hardware LB | Service Mesh (Istio/Linkerd) |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production** — The live environment real users use (as opposed to test environments).

**Timeout alignment** — Setting the time limits at each layer in a deliberate order so they do not conflict: *Client > Edge LB > Internal Proxy > Application*. Where ">" means "longer than". The deepest layer (the application) gives up first, so it can close things cleanly and report an error; if the edge gave up first, it would cut the line while the backend keeps doing expensive work for nobody. *(timeout explained in "Importance" above)*

**Graceful / gracefully** — Doing something in an orderly way that lets work finish, instead of an abrupt cut-off.

**`X-Forwarded-For` (XFF)** — A header proxies add to record the original client's IP address, because the backend otherwise only sees the proxy's. Each proxy *appends* (adds to the end of) the list as it forwards.
- *Security note — spoofing:* a client can send a fake XFF header. Only believe entries added by your own trusted edge proxy, otherwise attackers can pretend to be someone else's IP address (*spoof* = fake).

**Retries at multiple layers; retry storm** — A *retry* is trying again after a failure. If the client, the API gateway and the mesh each retry 3 times, the multiplication gives roughly 3 × 3 × 3 = 27 requests from one original (strictly, 3 retries means 4 tries per layer, so up to 4 × 4 × 4 = 64). That flood of repeated calls hitting an already struggling backend is a *retry storm*. Policy: retry at only one layer.

**Connection Draining / Deregistration Delay** — The correct shutdown sequence: remove the pod from the LB's list, wait so no new traffic arrives, let current connections finish (this wait is called *draining*; the delay setting is the *deregistration delay*), and only then stop the pod.

**Deploy / scaling down** — *Deploying* means releasing a new version. *Scaling down* means removing servers when load is low. Both stop servers, so they need draining.

**In-flight requests** — Requests that have been received but not yet answered.

</details>

1. **Timeout Alignment is Critical:** Review timeouts across the entire chain. Client Timeout > Edge LB Timeout > Internal Proxy Timeout > Application Timeout. If the Application times out first, it can gracefully close connections. If the Edge times out first, it cuts the connection blindly while the backend is still doing expensive work.
2. **Always Forward `X-Forwarded-For`:** Because L7 proxies terminate TCP, the backend sees the Proxy's IP, not the User's IP. Ensure your edge proxy injects `X-Forwarded-For` (XFF) and downstream proxies append to it. Security note: only trust XFF values added by *your* trusted edge, otherwise clients can spoof their IP.
3. **Beware Retries at Multiple Layers:** If the client retries 3 times, the API Gateway retries 3 times, and the Service Mesh retries 3 times, a single failed request to a backend turns into 27 requests (a retry storm). Define a strict policy: only retry at one layer (usually the layer closest to the client).
4. **Drain Connections Gracefully:** When scaling down or deploying, you cannot just kill a pod. You must remove it from the LB, wait for the LB to stop sending new traffic, wait for existing connections to finish (Connection Draining / Deregistration Delay), and *then* kill the pod.

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mistake** — A common error people make at this level. Each item names the error and its consequence.

**Internal networks are instantaneous and reliable** — Newcomers assume that talking to another machine inside your own company is as fast and safe as calling a function in the same program. It is not: messages take time, get lost and arrive out of order.

**The 1st Fallacy of Distributed Computing** — A *fallacy* is a believable but wrong idea. "The Fallacies of Distributed Computing" is a famous list of eight false assumptions engineers make. Number one is "the network is reliable".

**Not configuring HTTP Connection Pools** — Without pooling, every request opens a brand new connection, burning ephemeral ports and time. *(connection pool and ephemeral ports explained in "Importance" and "Learning Objectives" above)*

**Round Robin for variable-latency workloads** — *Variable latency* means request times differ widely. If a heavy report takes 10 s (seconds) and fetching a user takes 10 ms (milliseconds, one thousandth of a second), simple turn-taking can pile all the heavy ones on one unlucky server. *(Round Robin explained in "5. Load Balancing Algorithms" above)*

</details>

1. **Assuming internal networks are instantaneous and reliable.** (The 1st Fallacy of Distributed Computing).
2. **Not configuring HTTP Connection Pools.** Leading to ephemeral port exhaustion on the NAT gateway or proxy.
3. **Using Round Robin for variable-latency workloads.** If rendering a heavy report takes 10s and fetching a user takes 10ms, Round Robin will quickly pile up heavy reports on one unfortunate server.

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Senior engineer** — An experienced engineer. Even experts fall for these subtle traps.

**Misaligned keep-alive timeouts; intermittent 502 Bad Gateway; low-traffic periods** — When the backend's idle timeout is not longer than the proxy's, the race condition happens. It occurs *intermittently* (now and then) and mostly when traffic is low, because that is when connections sit idle long enough to hit the timeout. *(race condition explained in "Connection Pooling Between Proxies" above)*

**TCP backlog** — A waiting list the operating system keeps for connections that have arrived but have not yet been picked up by the program. If the list is full, new connection attempts are refused or dropped.

**Proxy connection limits; `worker_connections 1024`** — Nginx has a setting called `worker_connections`, the maximum number of simultaneous connections each of its *worker processes* (the helper processes that do the real work) can handle. Set to 1024, it caps Nginx well below what the application can take.
- *10,000 RPS:* requests per second. The application could cope with this rate, but the setting makes the proxy the *bottleneck*. *(bottleneck explained in "Mental Model" above)*

**Active health checks at high frequency; DDoS-ing their own services** — Checking too often in a big system floods your own backends with probe traffic. *DDoS* normally means an attack by many machines; here it describes the same effect created by accident. *(see "Scenario 2: The Health Check Storm" above)*

</details>

1. **Misaligned Keep-Alive Timeouts.** Leading to intermittent `502 Bad Gateway` errors during low-traffic periods when connections go idle.
2. **Ignoring TCP backlog and proxy connection limits.** The app can handle 10,000 RPS, but the Nginx ingress is configured with `worker_connections 1024`, causing the LB to become the bottleneck.
3. **Blindly enabling active health checks at high frequencies** in large microservice architectures, inadvertently DDoS-ing their own services.

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture smell** — A sign in a design that is not necessarily a bug today, but strongly suggests trouble ahead, the way a funny smell in the kitchen hints at something wrong before you see it.

**Hairpinning (NAT loopback)** — Service A calls Service B using B's *public* domain name. The traffic goes out of your network through the NAT gateway to the Internet, to the external load balancer, and then back *in* to B, like walking out the front door and round the block to visit your next-door neighbour. It wastes money (cloud providers charge for data leaving, called *egress costs*) and adds latency.
- *Fix:* *split-horizon DNS* (the same name resolves to an internal address for internal callers and a public one for outsiders) or proper *internal service discovery*. *(service discovery explained in "Learning Objectives" above)*

**Megabytes of HTTP headers** — Stuffing large amounts of data into headers (such as huge JWTs or session state; a *session* is the remembered information about one logged-in user). Each proxy in the chain must parse the headers on every request, and parsing costs CPU. *(JWT explained in "4. Reverse Proxies & API Gateways" above)*

**API Gateway as an ESB (Enterprise Service Bus)** — An ESB was an older, heavy system that put business rules, data conversion and workflow into a central middleman. Doing that inside the gateway's configuration is a smell: *business logic* (the company-specific rules of the application), *data transformation* and *orchestration* (coordinating several services into one result) belong in services. Gateways should route and protect, "not calculate".

</details>

- **Hairpinning (NAT Loopback):** Service A (internal) calls Service B (internal) by resolving B's *public* domain name, routing traffic out through the NAT gateway to the public internet, hitting the external LB, and coming back in. Wastes money (egress costs) and adds massive latency. Fix: Split-horizon DNS or internal service discovery.
- **Megabytes of HTTP Headers:** Passing massive JWTs or session state in headers through 5 layers of L7 proxies. Proxy header parsing is CPU intensive.
- **Using an API Gateway as an ESB (Enterprise Service Bus):** Putting business logic (data transformation, orchestration) inside the API Gateway configuration. Gateways should route and protect, not calculate.

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal Engineer** — One of the most senior technical roles, responsible for the design and reliability of entire systems across teams.

**Desired state vs physical reality** — *Desired state* is the architecture on the whiteboard and in configuration files. *Physical reality* is what actually happens in the datacenter: cables fail, servers crash, packets are lost. Networking components are where the two meet.

**Blast radius isolator** — *Blast radius* is how much damage a failure can cause around it, like the area affected by an explosion. A good load balancer layer isolates failures so that one sick dependency does not take everything down.

**Cascading failure** — A chain reaction in which one component failing overloads the next, which fails, and so on, like dominoes. *(downstream explained in "Why This Matters" above)*

**Observability** — How well you can see what a system is doing from the outside, using logs, metrics and traces. *Observability at the edges* means measuring at every point where a request crosses from one machine to another.
- *Metrics:* numbers recorded over time. *Logging:* writing a record line for each event. *Tracing spans:* a trace follows one request through many services, and a *span* is the timed record of one step within it.

**Latency delta** — The difference between the delay the LB measured and the delay the application measured. The gap is the time spent in the network and queues. It reveals *network congestion* (too much traffic for the links), *garbage collection pauses* (moments when a program, such as one written in Java, freezes briefly to clean unused memory) and *kernel queue depths* (how many items are waiting in the operating system's internal waiting lines).

</details>

Infrastructure networking represents the boundary between the *desired state* of the architecture and the *physical reality* of the datacenter. 

Principal Engineers treat load balancers not just as traffic routers, but as **blast radius isolators**. A properly configured LB layer prevents a cascading failure in a downstream dependency from taking down the edge. 

Furthermore, Principal Engineers obsess over **observability at the edges**. When a request crosses a network boundary (from LB to service), that is the most critical place to log metrics, generate tracing spans, and measure latency. The delta between the latency reported by the LB and the latency reported by the application represents the truth about network congestion, garbage collection pauses, and kernel queue depths.

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review** — A meeting where engineers examine a design and ask hard questions to find weaknesses before it goes live.

**TCP terminations** — How many times a connection is ended and a fresh one started along the path. *(explained in "Tracing a Request through the Cloud Edge" above)*

**Strictly increasing keep-alive timeouts (Backend < Proxy < Edge)** — The question asks whether the idle (keep-alive) timeouts get longer as you move toward the edge, so the backend closes first. *Note:* this conflicts with the chapter's own rule in "Connection Pooling Between Proxies" above, which says the backend's idle timeout must be *longer* than the proxy's (e.g. Nginx 60 s, Service A 65 s) so that the proxy never reuses a connection the backend is about to close. For idle keep-alive timeouts the rule in the Deep Dive is the one commonly recommended; the "Backend < Proxy < Edge" ordering fits *request* time limits (see "Production Considerations" above).

**Warm up / know not to send traffic** — A service may need 30 seconds to start and fill caches. A *readiness check* (a health check that only passes when the service is truly ready) lets the LB wait. *(cold caches in "Why This Matters" above)*

**Scale down; in-flight requests** — Removing servers without dropping requests that are mid-way. *(connection draining explained in "Production Considerations" above)*

**SNAT; peak connection rate per destination IP; at risk of ephemeral port exhaustion** — The highest rate at which you open connections to one external address, which determines whether the ~65,000-port ceiling could be reached. *(explained in "6. NAT and Egress Gateways" above)*

**Retries; idempotent HTTP methods (GET, PUT, DELETE)** — An *idempotent* operation gives the same result no matter how many times it is done once or repeatedly. Reading a page (GET), setting a value (PUT) and deleting an item (DELETE) are idempotent. A POST that "charges a card" is not, so retrying could charge twice. Only idempotent requests are safe to retry automatically.

**Network partition** — A failure in which part of the network is cut off from the rest, so machines that are running fine cannot reach each other.

**50% nodes offline; survivors; Least Connections** — If half the servers vanish and then return empty, a *Least Connections* balancer may overload the survivors, or flood the returning ones. *(see "Scenario 1: The Thundering Herd on Restart" above)*

</details>

1. Trace the exact path of a request from a user to Service X. How many TCP terminations occur? 
2. Are the keep-alive timeouts strictly increasing as you move closer to the edge? (Backend < Proxy < Edge).
3. If Service X takes 30 seconds to start up and warm its caches, how does the load balancer know not to send traffic to it immediately?
4. When Service X scales down, what is the exact sequence of events that prevents in-flight requests from being dropped?
5. Do we rely on SNAT for outbound traffic? If so, what is our peak connection rate per destination IP, and are we at risk of ephemeral port exhaustion?
6. Are retries configured at the proxy layer? Are they restricted to idempotent HTTP methods (GET, PUT, DELETE) only?
7. If we experience a network partition and 50% of the nodes go offline, will our "Least Connections" load balancer overwhelm the surviving nodes when they return?

---

## Visual / Animation Specification

### Animation 1: Proxy vs DSR (Direct Server Return)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Animation specification** — A written description, frame by frame, of an animation that could be drawn to teach an idea. A *frame* is one still picture in the sequence.

**Client / LB VIP** — The caller and the load balancer's virtual (shared) IP address. *(VIP explained in "Mental Model" above)*

**Proxy Mode vs DSR Mode** — In proxy mode, the answer returns through the LB; in DSR mode the backend sends it direct. *(explained in "How L4 Load Balancing Actually Works: Proxy vs DSR" above)*

**50MB video response** — 50 megabytes. A *byte* is one character's worth of data, a *megabyte (MB)* is about a million bytes. Compared with a request of a few hundred bytes, the response is hundreds of thousands of times bigger. Hence the asymmetry.

**CPU/Bandwidth meter; red/green** — *Bandwidth* is how much data a link can carry per second. The picture shows the LB's load meter going red (overloaded) in proxy mode and staying green in DSR mode.

**MAC address** — A network card's local hardware address; the LB rewrites it to hand the packet to a backend. *(explained in "How L4 Load Balancing Actually Works: Proxy vs DSR" above)*

</details>

**Frame 1:** Client sends a large request to LB VIP.
**Frame 2:** (Proxy Mode) LB opens connection to Backend. Backend processes. Backend sends 50MB video response *back through the LB*. LB CPU/Bandwidth meter spikes to red.
**Frame 3:** (DSR Mode) Client sends request to LB VIP. LB changes MAC address, forwards to Backend.
**Frame 4:** Backend processes. Backend sends 50MB video response *directly* to the Client (arrow bypasses LB). LB CPU/Bandwidth meter stays green.

### Animation 2: The Keep-Alive Race Condition

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Idle TCP connection** — A connection that is open but unused. *(explained in "Connection Pooling Between Proxies" above)*

**Clock `0s`, `59.9s`, `60.0s`** — Times since the connection became idle. At 59.9 s, the proxy sends a request; at 60.0 s, the service's idle timer fires.

**Nginx (Proxy) and Service (Backend)** — The proxy reuses the connection; the backend is the server behind it.

**TCP FIN/RST** — The backend closes the connection politely (FIN) or abruptly (RST).

**Packet arrives, socket closed, rejected; 502 to user** — The request reaches a connection that has just been closed, so it is refused. Nginx tells the user `502 Bad Gateway`. *(502 and sockets explained in "Connection Pooling Between Proxies" above)*

</details>

**Frame 1:** Nginx (Proxy) and Service (Backend) linked by an idle TCP connection. Clock starts ticking: `0s`.
**Frame 2:** Clock hits `59.9s`. Nginx sends a new HTTP request down the pipe.
**Frame 3:** Packet is in transit. Clock hits `60.0s`.
**Frame 4:** Service's idle timeout triggers. Service sends TCP FIN/RST.
**Frame 5:** Packet arrives at Service. Socket is closed. Packet is rejected. Nginx returns 502 to user.

---

## Hands-On Tutorial

### Simulating L4 and L7 Load Balancing with HAProxy

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Tutorial; simulating** — A hands-on exercise where you build a small imitation on your own computer to see the ideas working.

**Terminal / command line / shell** — A text window in which you type commands and the computer answers with text. The lines in the code block starting with `#` are *comments*: notes for humans that the computer ignores. `# Terminal 1` and `# Terminal 2` tell you to use two separate windows.

**Python / `python3 -m http.server 8001`** — *Python* is a popular programming language. The command runs `python3` (version 3 of it) with `-m http.server`, meaning "run the module (ready-made program) named `http.server`", which is a tiny web server that shares the files in the current folder. `8001` is the port it listens on. Running it twice with ports 8001 and 8002 gives two separate backend servers.

**Backend** — The real servers behind the load balancer. *(explained in "1. Load Balancing Fundamentals" above)*

**HAProxy** — A free, very fast load balancer program used by large websites. It can work in L4 (`mode tcp`) or L7 (`mode http`). *(explained in "3. Layer 7 (L7) Load Balancing" above)*

**Configuration file (`haproxy-l4.cfg`)** — A text file of settings that tells the program how to behave. `.cfg` just means "config". HAProxy's sections are:
- `global` — settings for the whole program. `log stdout format raw local0` means "write log lines (a *log* is a running record of events) to the screen in plain form".
- `defaults` — settings inherited by the sections below. `log global` uses the global logging. `mode tcp` selects L4 (it treats traffic as raw TCP, not understanding HTTP). `timeout connect 5000ms` = wait up to 5,000 milliseconds (5 seconds) to open a connection to a backend; `timeout client 50000ms` = how long to wait on an idle client (50 s); `timeout server 50000ms` = how long to wait on an idle backend. *(timeouts explained in "Importance" above)*
- `frontend my_l4_frontend` — the *front door*: where clients connect. `bind *:8080` means "listen on port 8080 on all of this machine's addresses" (`*` means "all"). `default_backend my_backends` means "send everything to the group called my_backends".
- `backend my_backends` — the *group* of real servers. `balance roundrobin` picks Round Robin. `server srv1 127.0.0.1:8001 check` declares a server named `srv1` at address `127.0.0.1` port `8001`, and `check` turns on active health checks for it. `127.0.0.1` is the loopback address meaning "this same computer".

**`haproxy -f haproxy-l4.cfg`** — Runs HAProxy; `-f` means "use this configuration file".

**`curl http://localhost:8080`** — `curl` is a command-line tool that makes web requests. `localhost` means this machine and `8080` is the port HAProxy listens on. Each time you run it, you hit the next server, so the two Python windows show requests taking turns (Round Robin).

**Step 3: `mode http`, header injection** — Switching to HTTP mode makes HAProxy an L7 balancer. `http-request add-header X-Forwarded-For %[src]` adds a header named `X-Forwarded-For` whose value `%[src]` is HAProxy's placeholder for the client's source IP address. This shows HAProxy must understand HTTP to modify it. *(X-Forwarded-For explained in "Production Considerations" above)*
- *Note:* when you switch the frontend to `mode http`, the `backend` must be in HTTP mode too (change the `defaults` section's `mode tcp` to `mode http`, as the text says). Otherwise HAProxy will complain that the frontend and backend modes do not match.

</details>

**Step 1: Start two simple python web servers (backends)**
```bash
# Terminal 1
python3 -m http.server 8001
# Terminal 2
python3 -m http.server 8002
```

**Step 2: Configure HAProxy as an L4 Load Balancer (TCP mode)**
Create `haproxy-l4.cfg`:
```haproxy
global
    log stdout format raw local0

defaults
    log global
    mode tcp
    timeout connect 5000ms
    timeout client 50000ms
    timeout server 50000ms

frontend my_l4_frontend
    bind *:8080
    default_backend my_backends

backend my_backends
    balance roundrobin
    server srv1 127.0.0.1:8001 check
    server srv2 127.0.0.1:8002 check
```
Run it: `haproxy -f haproxy-l4.cfg`
Test it: `curl http://localhost:8080`. Notice the logs of the python servers alternate (Round Robin).

**Step 3: Configure HAProxy as an L7 Load Balancer (HTTP mode)**
Change `mode tcp` to `mode http`. Add a header injection:
```haproxy
frontend my_l7_frontend
    bind *:8080
    mode http
    http-request add-header X-Forwarded-For %[src]
    default_backend my_backends
```
Notice that HAProxy now *must* understand HTTP to inject the header.

---

## Failure Injection Lab

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure injection (chaos testing)** — Deliberately causing a failure in a safe environment to see how the system behaves, like a fire drill.

**Lab** — A practical exercise.

</details>

### Lab: Ephemeral Port Exhaustion

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Ephemeral port exhaustion** — Running out of the temporary port numbers used for outgoing connections. *(explained in "Learning Objectives" above and "6. NAT and Egress Gateways" above)*

**Script / spawn** — A *script* is a short program. To *spawn* is to start copies of it. A loop is a repeated instruction ("do this 70,000 times").

**Open a TCP connection but do not close it** — Each open connection occupies one local port until closed, so keeping them open uses the ports up.

**OS (operating system)** — The master program managing the computer (Windows, macOS, Linux). *(explained in "Prerequisites" above)* In the experiment it is the OS that refuses once ports run out.

**`Cannot assign requested address` (EADDRNOTAVAIL)** — The error message (and its code name, a short ID used in programs) meaning "I could not find a free port or address for you". It is what a program sees when ephemeral ports are exhausted.
- *Note:* on Linux the default ephemeral range is about 28,000 ports, so the error often appears near that number, not ~65,000. Also, starting 70,000 programs would first hit other limits, such as the maximum open files per process (`ulimit -n`).

**Leak** — Opening connections and never closing them, so they pile up (like leaving taps running).

**Connection pooling (reuse the socket) / explicitly close** — The two fixes: reuse a few connections, or close each when done. *(explained in "Importance" and "Connection Pooling Between Proxies" above)*

**Relate to NAT gateway** — The same limit applies to the whole fleet behind a gateway. *(explained in "6. NAT and Egress Gateways" above)*

</details>

1. **Setup:** Create a tiny script that opens a TCP connection to an external site (e.g., `google.com:443`) but does *not* close it.
2. **Execute:** Run a loop to spawn 70,000 instances of this script.
3. **Observe:** Around ~65,000 connections, the OS will throw `Cannot assign requested address` (EADDRNOTAVAIL).
4. **Relate:** This is exactly what happens to a NAT Gateway when your microservices leak connections or experience a retry storm to a single third-party API.
5. **Fix:** Modify the script to use connection pooling (reuse the socket) or explicitly close the connection.

---

## Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Exercise** — A question for you to practise on. The numbers continue across groups (1-7); solutions for some are given below.

**Conceptual / Architecture / Quantitative** — The three types: understanding the ideas, designing a system, and doing a calculation.

**CPU intensive** — Requires a lot of processor work. *(L7 vs L4 in "3. Layer 7 (L7) Load Balancing" above)*

**Thundering Herd; Least Connections** — *(explained in "Scenario 1: The Thundering Herd on Restart" above)*

**Keep-alive timeout** — How long an idle connection is kept open. *(explained in "Connection Pooling Between Proxies" above)*

**SNAT; private subnet** — A *subnet* is a slice of a network. A *private subnet* is a slice whose machines have only private addresses, so they need SNAT through a NAT gateway to reach the Internet. *(SNAT explained in "6. NAT and Egress Gateways" above)*

**Video streaming platform; outbound bandwidth** — A service like Netflix that sends large video files. The data going *out* is far bigger than the requests coming *in*. *(see DSR in "How L4 Load Balancing Actually Works: Proxy vs DSR" above)*

**Proxy mode L4, L7 reverse proxy, DSR L4** — The three options to compare. *(each explained above)*

**3rd-party API; 100 concurrent connections per client IP; 500 pods** — A *third-party* API belongs to another company. The vendor limits each client IP to 100 open connections at once. A *pod* is one running copy of your service; with 500 of them, naive direct connections might exceed the cap.

**Theoretical maximum; webhook endpoint** — The best possible number in principle. A *webhook* is a URL on someone's server that other services call to notify them of events (here `https://webhook.thirdparty.com/events`). *(5-tuple explained in "2. Layer 4 (L4) Load Balancing" above)*

</details>

**Conceptual:**
1. Why is an L7 load balancer significantly more CPU intensive than an L4 load balancer?
2. Explain the "Thundering Herd" problem in the context of a Least Connections load balancing algorithm.
3. Why must the backend's keep-alive timeout be strictly greater than the proxy's keep-alive timeout?
4. What is SNAT, and why is it necessary for a private subnet to access the internet?

**Architecture:**
5. You are designing a video streaming platform. Delivering video chunks requires massive outbound bandwidth. Would you choose a standard Proxy mode L4 LB, an L7 Reverse Proxy, or a DSR L4 LB? Justify your choice.
6. Your microservice cluster needs to consume a 3rd-party API (`api.vendor.com`). The vendor imposes a strict limit of 100 concurrent connections per client IP. Your cluster has 500 pods. How do you architect the egress networking to respect this limit?

**Quantitative:**
7. A NAT Gateway has a single public IP. It tracks TCP connections using the 5-tuple. If all internal traffic is destined for a single third-party webhook endpoint (`https://webhook.thirdparty.com/events`), what is the theoretical maximum number of concurrent connections the NAT Gateway can support?

---

## Solutions

### Exercise 5

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Asymmetric (traffic)** — Unequal in the two directions: a tiny request in, a massive response out.

**DSR L4 LB** — The load balancer technique where responses skip the LB. *(explained in "How L4 Load Balancing Actually Works: Proxy vs DSR" above)*

**Bottleneck; bandwidth** — The LB's outbound bandwidth limits everything if all video must flow through it. *(explained in "Mental Model" and "Animation 1" above)*

**Expensive** — High-capacity networking equipment costs a lot, so removing the need for it saves money.

</details>

**DSR L4 LB.** Video streaming is heavily asymmetric (tiny requests in, massive data out). If you use Proxy mode or L7, the outbound video bandwidth must flow through the Load Balancer, making the LB a massive, expensive bottleneck. With DSR, the backend video servers stream the massive payloads directly back to the clients, bypassing the LB entirely.

### Exercise 6

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Egress Proxy (Envoy or Squid)** — A middleman for outbound traffic: all pods send requests to it, and it talks to the vendor. *Envoy* was explained earlier; *Squid* is an older, well-known caching/forward proxy program. *(egress and forward proxy explained in "Learning Objectives" and "4. Reverse Proxies & API Gateways" above)*

**HTTP/2 connection pool; `max_connections=100`** — *HTTP/2* is the newer version of HTTP that can carry many requests at once over one connection (multiplexing; *explained in "Prerequisites" above*). `max_connections=100` is a configuration key (a setting name followed by its value) limiting the pool to 100 connections, which equals the vendor's limit.

**Queue or reject internally; saturated** — When all 100 connections are busy (*saturated* = completely full), the proxy makes extra requests wait in line (*queue*) or answers them with an error immediately, rather than opening a 101st connection.

**Why direct NAT fails** — The text argues that each of 500 pods using even one connection exceeds 100 connections, and a NAT gateway does not limit by itself; the proxy provides the central point of control.

</details>

You cannot let the 500 pods connect directly via a standard NAT Gateway, because 500 pods * 1 connection = 500 connections (exceeding the 100 limit). You must introduce an **Egress Proxy** (like Envoy or Squid) centrally. All 500 pods send their requests to the internal Egress Proxy. The Egress Proxy maintains a strict HTTP/2 connection pool to the vendor with `max_connections=100`. The proxy queues or rejects requests internally if the pool is saturated.

### Exercise 7

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**5-tuple** — (Source IP, Source Port, Dest IP, Dest Port, Protocol); the five values identifying a connection. *(explained fully in "2. Layer 4 (L4) Load Balancing" above)*

**Fixed vs variable fields** — With one destination and one gateway IP, the only value that can change is the source port.

**16-bit integer; 0-65535** — A *bit* is a single 0 or 1; *16 bits* can form 2¹⁶ = 65,536 different values, which is the numbers 0 to 65,535 (the small raised number in 2¹⁶ means "multiply 2 by itself that many times", so 2¹⁶ = 2 × 2 × ... sixteen 2s in all).

**Reserving well-known ports; ~64,000** — Ports below 1024 are *well-known ports* reserved for standard services (web 80/443, etc.), leaving roughly 64,000 for ephemeral use. The chapter's figure is an upper bound, and actual limits depend on the operating system's configured range (see the note in "Lab: Ephemeral Port Exhaustion" above).

**`~` and `≈`** — "approximately".

**Theoretical maximum** — The best case in principle, ignoring real-world limits like OS settings.

</details>

The 5-tuple is (Source IP, Source Port, Dest IP, Dest Port, Protocol).
- Dest IP is fixed (webhook.thirdparty.com).
- Dest Port is fixed (443).
- Protocol is fixed (TCP).
- Source IP is fixed (the single NAT Gateway public IP).
The only variable is the **Source Port**, which is a 16-bit integer (0-65535). Reserving well-known ports, there are roughly **~64,000** ephemeral ports available. Therefore, the absolute theoretical maximum is ~64,000 concurrent connections.

---

## Interview Questions

### Beginner

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interview question** — A question asked when hiring for an engineering job. They are grouped by seniority level; this group is the starting level.

**Load balancer vs reverse proxy** — A load balancer spreads requests over several servers; a reverse proxy sits in front of servers and forwards requests (also providing TLS, caching, security). They overlap: L7 load balancers are reverse proxies. *(both explained in "Importance" and "4. Reverse Proxies & API Gateways" above)*

**Round Robin** — Take turns in order. *(explained in "5. Load Balancing Algorithms" above)*

**Health check** — A routine test that tells the LB whether a server is working. *(explained in "1. Load Balancing Fundamentals" above)*

</details>

- What is the difference between a load balancer and a reverse proxy?
- What is Round Robin load balancing?
- What is the purpose of a health check?

### Senior

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**L4 vs L7** — Layer 4 uses addresses and ports; Layer 7 reads content. *(explained in "2. Layer 4 (L4) Load Balancing" and "3. Layer 7 (L7) Load Balancing" above)*

**`X-Forwarded-For` and security risks** — The header recording the original IP; the risk is that anyone can fake it. *(explained in "Production Considerations" above)*

**Ephemeral port exhaustion on a NAT Gateway** — The gateway runs out of source ports for one destination. *(explained in "6. NAT and Egress Gateways" above)*

**Client-side service discovery vs server-side load balancing** — The caller chooses the server itself versus a middle LB choosing. *(explained in "7. Service Discovery" above)*

</details>

- Explain the difference between L4 and L7 load balancing. When would you use each?
- Why do we inject the `X-Forwarded-For` header, and what security risks are associated with it?
- Describe the ephemeral port exhaustion problem on a NAT Gateway.
- Compare client-side service discovery with server-side load balancing.

### Staff

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Staff (engineer)** — A senior engineering level above "senior": someone who leads technical work across several teams.

**Race condition causing 502s** — Proxy and backend disagree about when an idle connection closes. *(explained in "Connection Pooling Between Proxies" above)*

**Ingress controller** — *(explained in "Why This Matters" above)*

**DSR "at the packet level"** — Explaining how the LB changes the MAC address while the destination IP stays the VIP. *(explained in "How L4 Load Balancing Actually Works: Proxy vs DSR" above)*

**Empty caches; crushing with traffic** — Preventing a thundering herd on a restarted server. *(explained in "Scenario 1: The Thundering Herd on Restart" above)*

</details>

- Walk me through the race condition that causes intermittent `502 Bad Gateway` errors between an Ingress controller and a backend service due to keep-alive timeouts.
- How does Direct Server Return (DSR) work at the packet level?
- If a service goes down and comes back up with empty caches, how do you prevent the load balancer from crushing it with traffic?

### Principal

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal (engineer)** — The top individual-contributor level; answers must cover whole-system design and risk.

**Mobile client to a pod in Kubernetes** — The full chain from a phone to one program copy, drawn out. *(chain shown in "The Request Journey (Internet to Microservice)" above)*

**NAT translation, TLS termination, TCP connection establishment** — The three things that happen at each hop: addresses rewritten, encryption decrypted, a new connection opened.

**Single points of failure (SPOF)** — A component whose failure alone takes the whole system down. The mitigation is to run several copies (*redundancy*).

**Monolithic vs distributed database** — A *monolithic* database runs on one big machine; a *distributed* database spreads data over many machines that cooperate. A *legacy* system is an old one still in use.

**Topology-aware client driver / smart client** — A *driver* is a library your program uses to talk to a database. *Topology* is the layout of the cluster (which node holds what). A topology-aware client knows this layout and sends each query straight to the right node itself, instead of going through an LB.

**Failure domain** — The set of things that fail together. The question asks you to compare the failure domains of "LB in front" versus "smart client". *(explained in "Learning Objectives" above)*

</details>

- Draw the complete network path from a mobile client to a pod in Kubernetes, detailing every NAT translation, TLS termination, and TCP connection establishment. Where are the single points of failure, and how do you mitigate them?
- We are migrating a legacy monolithic database to a distributed database. The legacy DB sat behind a standard L4 LB. The new distributed DB requires client drivers to be topology-aware. Contrast the failure domains of L4 LB database routing vs Smart Client (topology-aware) routing.

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Tissue (metaphor)** — Connective material holding parts together. Infrastructure networking holds a distributed system together.

**L4 load balancers / L7 reverse proxies** — Fast blind routers versus smart CPU-heavy ones. *(explained in "2. Layer 4 (L4) Load Balancing" and "3. Layer 7 (L7) Load Balancing" above)*

**Gateways, `HTTP/gRPC`** — *(explained in "4. Reverse Proxies & API Gateways" and "3. Layer 7 (L7) Load Balancing" above)*

**Handshake taxes; connection pools** — The setup cost of each new connection, avoided by reusing connections. *(explained in "Connection Pooling Between Proxies" above)*

**~64k ephemeral port limit per destination IP** — The ceiling of about 64,000 simultaneous connections per destination for a NAT gateway. *(explained in "6. NAT and Egress Gateways" above)*

**Service discovery evolution; Service Meshes** — From hardcoded IPs, to DNS, to server-side LBs, to client libraries, to sidecars. *(explained in "7. Service Discovery" above)*

**Blast radius** — How far a failure spreads. *(explained in "Principal Engineer Perspective" above)*

**Traffic spikes; dead backends** — Sudden surges, and servers that no longer answer. The LB protects against both. *(explained in "Importance" and "1. Load Balancing Fundamentals" above)*

</details>

Infrastructure networking is the tissue that connects distributed systems:

- **L4 Load Balancers:** Fast, blind routers operating on IPs and Ports. Excellent for extreme scale (especially via DSR) but lack application awareness.
- **L7 Reverse Proxies:** Smart, CPU-intensive routers that understand HTTP/gRPC. Essential for path routing, TLS termination, and cross-cutting concerns (API Gateways).
- **Timeouts & Connection Pools:** The source of most infrastructure networking bugs. Timeouts must increase from backend to edge. Proxies must pool connections to avoid TCP/TLS handshake taxes.
- **NAT Gateways:** Necessary for egress, but introduce a rigid bottleneck: the ~64k ephemeral port limit per destination IP.
- **Service Discovery:** Evolved from hardcoded IPs to DNS, to server-side LBs, to client-side smart libraries, and finally to Service Meshes (decoupling discovery from application code).
- **Blast Radius:** The primary goal of these components is not just routing, but isolating failures. A properly configured LB protects the backend from sudden traffic spikes, and protects the client from hitting dead backends.

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**✅ (check mark)** — Marks a skill you should now have.

**CDN caching and asymmetric workloads** — A CDN stores copies of big files near users and sends them out: tiny requests, huge responses, the ideal case for DSR. *(CDN explained in "The Request Journey (Internet to Microservice)" above; DSR in "How L4 Load Balancing Actually Works: Proxy vs DSR" above)*

**NAT gateways and runaway retry loops** — *(explained in "6. NAT and Egress Gateways" above)*

**Misaligned keep-alive timeouts; sporadic 502s** — *(explained in "Connection Pooling Between Proxies" above)*

**Service Mesh sidecars; static LBs** — *(explained in "7. Service Discovery" above)*

**Sporadic** — Occurring now and then, with no regular pattern.

</details>

- ✅ The distinct capabilities and performance profiles of L4 vs L7 load balancing.
- ✅ Why Direct Server Return (DSR) is critical for asymmetric workloads like CDN caching.
- ✅ How NAT gateways work and why a runaway retry loop can exhaust their ports.
- ✅ Why misaligned keep-alive timeouts between a proxy and a backend cause sporadic 502s.
- ✅ The evolution of service discovery from static LBs to Service Mesh sidecars.

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter 6 — Message Queues and Event Streams** — The next lesson in the curriculum.

**Synchronous vs asynchronous communication** — *Synchronous* means the caller sends a request and *waits* for the answer (like a phone call). *Asynchronous* means the sender drops off a message and carries on; the receiver handles it later (like email). *(HTTP and LBs, covered so far, are synchronous and point-to-point, i.e. from one machine directly to one other.)*

**Decouple in time** — Let the sender and receiver not need to be running at the same moment: the message waits safely until the receiver is ready.

**Broker** — A middleman program that receives, stores and delivers messages between others, like a post office.

**Message queue** — A waiting line of messages in the broker; each message is handled by one worker, then removed. **RabbitMQ** and **SQS** (Amazon Simple Queue Service) are well-known queue products.

**Event stream; Kafka** — A permanent, ordered log of things that happened, which many readers can read and re-read at their own pace. *Kafka* (Apache Kafka) is the best-known product.

**Physics of disk-based messaging** — Why storing messages on disk (long-lasting, but slower than memory) can still be very fast when done in large sequential writes. The next chapter explains it.

**Consumer groups** — A set of workers that share the messages of a stream between them so each message is processed once per group.

**Exactly-once processing guarantees** — The promise that every message is handled once and only once, not lost and not duplicated; a hard problem, explored next.

</details>

**Chapter 6 — Message Queues and Event Streams.** You now understand synchronous, point-to-point communication (TCP, HTTP, LBs). The next major paradigm in distributed systems is asynchronous communication. How do we decouple services in time? We introduce brokers. We will explore message queues (RabbitMQ, SQS) vs event streams (Kafka), the physics of disk-based messaging, consumer groups, and exactly-once processing guarantees.
